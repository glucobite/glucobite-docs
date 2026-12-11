# Jak číst říjnové porovnání historie a B+

[Provozní příručka](README.md) · [Rozpad a výpočty nanečisto](../medicina/rozpad-historicke-davky.md) · [Párování korekce](../technika/korekce-a-pero.md) · [Reference SQL](../reference/backend/diagnostika-historie.md)

Tato diagnostika porovnává uložené srovnávací výpočty se skutečně použitou větví. Nic nezapíná, nepřepočítává návrh dávky a nemění zdravotní záznamy. Je určena správci a posuzovateli měření. Výsledky z historických podání nelze číst jako důkaz výsledku jiné, nepodané dávky.

Vlastník oblasti: správce měření a odborný posuzovatel. Platnost: aktuální zdroje k9.říjnu2026, po M-F3. Nový základ historie i B+ zůstávají podle současného kódu údaji nanečisto; [výpočtová kapitola](../medicina/rozpad-historicke-davky.md) vysvětluje jejich vztah k aktivní dávce.

## Které soubory tvoří jeden celek

Všechny jsou ve zdrojovém adresáři `docs/audit-medicinsky-2026-10/sql/`.

| Soubor | Účel |
|---|---|
| dotaz8_nanecisto_zaklad.sql | Původní zmrazené měření rozpadu, srovnání historických základů a skupin IOB. |
| dotaz8b_citlivost_u2_4.sql | Doprovodná citlivost na dřívější nesprávnou vazbu korekčního návrhu; očištěné porovnání a kontrola zpětných zápisů. |
| dotaz10_atribuce_iob_nanecisto.sql | Původní zmrazené měření alternativního odečtu IOB B+. |
| dotaz10b_citlivost_u2_4.sql | Doprovodné porovnání po vyloučení návrhů korekce a rozdělení období podle instalace opravy. |

Soubory 8b/10b původní měření nenahrazují. Vyhodnocují se páry 8+8b a10+10b. Projektový plán určuje 10+10b na 30.října2026 po 14:22 a8+8b na 31.října. Jde o plán konkrétního sledování, nikoli již provedené konečné vyhodnocení nebo obecný termín pro cizí instalaci.

Hodnota `t_apk='2026-10-07 21:16+02'` je doložený čas instalace APK1.25.0 konkrétní sledované sestavy. Na jiném účtu nebo zařízení se nesmí bez ověření převzít jako jeho čas opravy. Samotné SQL verzi zařízení nezjišťuje.

## Před spuštěním a zacházení s výstupem

1. Určete přesný snímek schématu a zdrojů. Původní audit popisuje syntetické ověření proti schématu0102. Tato dokumentační revize SQL na databázi nespustila.
2. Použijte správné prostředí a oprávnění k jeho datům. Skripty jsou pro **psql**, nikoli pro libovolné pole „SQL“: obsahují jeho příkazy `\set`, `\pset` a `\gset`.
3. Ověřte výběr uživatele. Automaticky se vybírá účet s největším počtem řádků meal_protocols, nikoli přihlášený uživatel. Při shodném počtu není doplněno druhé pořadí. První výpis jména je kontrolní krok, není potvrzovací otázka, která by další příkazy pozastavila.
4. Zachovejte začátek `BEGIN TRANSACTION READ ONLY` a konec `ROLLBACK`. Je to ochrana konkrétní transakce, ne anonymizace výstupu. Chyba převodu, chybějící proměnná nebo schéma může běh přerušit; neinterpretujte nedokončený výstup jako nuly.
5. Výstup před předáním zkontrolujte a zkraťte na nezbytné souhrny. Přes komentář „jen souhrny“ vypisují všechny čtyři soubory jméno účtu; část 2 dotazů 8/8b vypisuje až 30 znaků názvu jídla. Tyto údaje nepatří do veřejné dokumentace ani nezkontrolovaného sdílení. ČástZ naopak vypisuje pouze počty.

Aktuální návod SPUSTENI-BFU.md obsahuje všech 13SQL bloků shodných se samostatnými soubory. Jejich shoda byla v této dokumentační revizi znovu ověřena bajt po bajtu. Tím se nepotvrzuje připravenost živé databáze, právo k jejím datům ani bezpečnost libovolně upraveného příkazu.

## Co je v této diagnostice „kontaminace“

Dotaz 8b hledá nejnovější protokol každé nesmazané jídelní události. K ní načte první vlastní dávku včetně obou mezí **−90 až+240minut od jídla**, pouze rapid a se striktním is_deleted=false a is_prime=false. Řadí podle času a potom ID.

Za kontaminovaný považuje protokol pouze tehdy, když současně platí:

- uložený split_source je navrh;
- první vybraná dávka nyní odkazuje na vlastní návrh s druh=korekce.

Je to konkrétní detekční podmínka, nikoli obecný lékařský význam slova. Protokol typu dopocet se stejnou vazbou se tímto filtrem nevyřadí. Chybějící první dávka nebo chybějící druh může dát SQL NULL; podmínka `IS NOT TRUE` takový protokol ponechá.

Kontrola čte současnou vazbu dávky a dříve uložený rozpad. Jestliže se vazba později změnila bez přestavby protokolu, nemusí zachycovat stav při vzniku rozpadu. Sloupec nesouladu je podnět k revizi; sám záznam neopraví.

## Rozdílné časové osy

| Výstup | Podle čeho vybírá nebo rozděluje |
|---|---|
|8/část1 a4;8b/část0,1,4b| Celá dostupná historie nejnovějších protokolů; není zde všeobecné 28denní okno. |
|8/část2 a3;8b/část2 a3| Návrhy vytvořené během posledních 28 dní. |
|8b/část0 před/po| Čas jídla proti t_apk. |
|8b/část3 před/po| Čas vytvoření návrhu proti t_apk. |
|10/část1–3|28 dní; podle položky čas návrhu nebo dávky. |
|10b/část0 před/po| Čas dávky, který může předcházet pozdějšímu skenu. |
|10b/část3 před/po| Čas návrhu; ne čas skenu ani potvrzení. |
|8b/Z| Čas přijetí jídla serverem od 2.října2026 14:22+02 a zpoždění striktně přes 24 hodin. Čas jídla může být mnohem starší. |
|10b/Z| Čas jídla v posledních 28dnech a zpoždění přes 24hodin; dávka musí být také ve svém 28denním okně. |

Rovnost s t_apk patří do „po“. Rovnost přesně 24 hodin zpětného zápisu doZ nepatří. Na hranici 28 dní se může počet jídel a dávek lišit. Procenta před/po navíc neizolují vliv opravy: liší se časy událostí, skenů, počty i další podmínky.

## Jak číst jednotlivá porovnání

V8/část2 se už jednou uložené midi_avg a midi_avg_new agregují **mediánem napříč návrhy**. Popisek „dnes průměr celých dávek“ pojmenovává význam původního midi_avg, nikoli použití aritmetického průměru v této tabulce. Skupina je podle názvu katalogového jídla; stejný název u více ID může výsledky sloučit.

8b/část2 nedokáže odečíst jeden chybný protokol z už uloženého midi_avg_new. Proto vyřadí všechny návrhy katalogového jídla, které má alespoň jeden detekovaný kontaminovaný protokol, a návrhy korekce. Část 2a ukáže rozsah tohoto širšího vyřazení. Naproti tomu části 1 a4b vyřazují jednotlivé protokoly.

8/část3 a8b/část3 dělí rozdíl nového a starého základu na ≤−0,5U, vnitřek intervalu a ≥+0,5U. K návrhu vybírají nejnovější **vyhodnocený** dostupný protokol přes dávku. To není nutně nejnovější protokol bez ohledu na stav. Sloupec „jídel“ zde počítá vybrané návrhy, ne obecně všechny odlišné jídelní události.

Část 4/4b přepočítává uloženou jídelní složku podle poměru katalogové a protokolové porce, jsou-li obě kladné. Bez nich ponechá část beze změny. Zobrazuje medián podle skupiny IOB a původu rozpadu; vedlejší průměr rekonstruované celé dávky je z týchž protokolů, ale bez přepočtu celé dávky na katalogovou porci. Tento SQL přehled neopakuje výběr úspěšné historie ani odstranění odlehlých částí z runtime helperu.

V10/část2 se „stejné“ určuje rozdílem B+−dnes **striktně menším než 0,05U**, nikoli absolutní vzdáleností od nuly. Proto sem spadají i záporné rozdíly; samostatný varovný počet sleduje B+<dnes−0,05U. Přesně−0,05U tento varovný počet nezvýší. Podcílovou skupinu určí current_cgm<target_used s náhradou correction_dose<0. Pokud obojí chybí, SQL CASE může použít větev s podcílovým popiskem; samotný popisek pak nedokládá známou nízkou glykémii.

Varianta „s pojistkou“ použije dnešní suggested_dose jen při correction_dose<0; jinak davka_bplus. Jde o odlišnou podmínku od klasifikace podle current_cgm. Jejich shodu nelze předpokládat pro libovolný neúplný nebo nekonzistentní historický snímek.

## Omezení výsledků glykémie

10/část3 a10b/část3 čtou senzorová data od času návrhu v intervalu 0 až méně než 4 hodiny. Vyřazují smazané, kalibrační, manual a mock řádky. Zdejší SQL ale nemá kompletní runtime výběr prioritního senzoru, quality flagů ani minimálního pokrytí.

Každému čtení přiřadí čas do dalšího, nejvýše 15minut; poslední má váhu 0. „Hypo≥15minut“ znamená **součet** minut pod 3,9v celém okně, nikoli nutně souvislou epizodu. Pro čas nad10do3hodin se filtruje začátek intervalu; váha se na tříhodinové hranici dále nezkrátí. Nejnižší hodnota je minimum z dostupných bodů, tedy i posledního bodu s nulovou vahou.

Jediný dostupný bod proto může dát minimum, nulový vážený čas a přesto vstoupit do počtu „jídel s CGM“. Chybějící či slabé pokrytí se nesmí přeložit jako jistota, že nenastala nízká hodnota. Výsledky pocházejí z původně použité dávky; srovnávací číslo B+ neprokazuje, jak by stejná situace dopadla po jeho skutečném podání.

## Co bylo skutečně ověřeno

V této revizi byly přečteny celé čtyři SQL soubory, oba záznamy oprav a obě kontroly M-F2/M-F3. Nová kontrola potvrdila 13/13shod návod–soubor, neměnnost zmrazených8/10/10b mezi příslušnými commity a komentářový charakter následné změny 8b vM-F3. **Nový běh SQL na PostgreSQL neproběhl.**

Kontrola M-F2 z8.října samostatně uvádí vykonání dotazů na syntetických datech ve schématu0102 včetně zachování protokolu sNULLkontaminací a výběru starého jídla nově zapsaného do 8b/Z. Je to převzatý záznam auditu. Výsledky sledování 30./31.října, jejich medicínská interpretace a rozhodnutí o aktivaci srovnávacích výpočtů nejsou tímto dokumentem dokončené.
