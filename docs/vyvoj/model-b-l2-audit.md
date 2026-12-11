# Model B: audit dostupnosti bezpečnostních L2 dat

[Vývoj](README.md) · [B průzkumné varianty](../medicina/model-b-explorace.md) · [Kontrakt C](../medicina/model-c-kontrakt.md) · [Externí kohorty](externi-vyzkumna-data.md) · [Reference 36 symbolů](../reference/backend/model-b-l2-audit.md)

ID: `WORKFLOW-MODEL-B-L2-AUDIT`. Platnost podle [snímku V1](../zmeny/vydani.md). Skript `backend/scripts/model_b_l2_safety_audit.py` zjišťuje, kolik nezávislých pozorovaných nízkých CGM epizod lze získat mimo samotná jídelní okna a kolik z nich časově souvisí s dřívějším rychlým inzulinem. Jde o offline výzkumný audit. Nemění uživatelskou dávku, alarm, zmrazený outcome B ani schválení modelu.

## Čtyři různé počty

| Měřená věc | Význam |
|---|---|
| Nízký bod | Jedna hodnota CGM pod 3,0 mmol/l. |
| Potvrzený běh | Souvislá řada pod 3,0 trvající alespoň 15 minut, bez příliš dlouhé interní mezery. |
| Unikátní epizoda | V osobní větvi komponenta překrývajících se nebo dotýkajících se potvrzených senzorových běhů; veřejná větev již používá jednu deduplikovanou řadu. |
| Pozitivní dávkové okno | Jedna dávka s potvrzeným budoucím během uvnitř svého výsledkového okna podle labelu C. Více dávek může odkazovat ke stejné epizodě. |

Počet nízkých dnů ani pozitivních dávkových oken nenahrazuje počet unikátních epizod. Tyto operacionální definice jsou součástí implementace. Jejich medicínský význam a oddělení události od predikce vysvětluje [kontrakt C](../medicina/model-c-kontrakt.md); samotný audit není důkaz, že dávka hypoglykémii způsobila nebo že jiná dávka by měla lepší výsledek.

## Veřejná řada: filtrace, duplicity a mezery

Veřejné CGM se řadí podle času, vyřadí se neplatný čas, nekonečné číslo a hodnoty mimo inkluzivní rozsah 9–720 mg/dl. Výpočty nízké glykemie používají převod dělením 18. V duplicitním čase se ponechá **minimum** CGM. Rozdíl nejvyšší a nejnižší hodnoty větší než 18 mg/dl, tedy 1 mmol/l, se označí jako konflikt; přesná rovnost konflikt není.

Toto minimum není senzorový průměr ani poslední přijatá hodnota. Vytváří konzervativně nízkou křivku pro dohled nad událostmi a konflikt se hodnotí zvlášť. Veřejné kladné konečné bolusy ve stejném čase se naopak **sčítají**. Zdroj musí vysvětlit, zda více řádků představuje různé dodávky, nebo kopie stejného bolusu.

L2 detektor veřejné větve dovolí maximální interní mezeru 10 minut. Chybějící či neplatné body se před detekcí filtrují; zbývající mezery určuje vzdálenost skutečných zachovaných bodů. Potvrzený běh u začátku/konce dostupné řady zůstává potvrzený, ale má `boundary_truncated`. Mohl začít dříve nebo skončit později. Krátké nízké fragmenty se do potvrzených epizod nezapočítají; zvlášť se evidují ty u mezery nebo hranice.

`entry_gap_suspicious` znamená chybějící předchozí odstup nebo odstup větší než 1,5násobek očekávané kadence. Veřejná kadence je pro tento příznak pevně 5 min, tedy hranice 7,5 min. Tento příznak ani boundary_truncated samy nevylučují kandidáta; nesmějí se vydávat za přísnější filtr, než kód provádí.

## Veřejný kandidát s předchozím inzulinem

U potvrzené epizody se hledá bolus v intervalu [začátek−240 min, začátek), včetně levé a bez pravé hranice. Pro odhad aktivního inzulinu se používají dávky ostře mezi začátkem−300 min a začátkem. Dávka přesně na začátku epizody ani přesně 300 min před ní do IOB nevstupuje.

Veřejné IOB používá globální parametry NovoRapid a fyzické časy, bez individuálního nastavení účtu, bazálního sloupce nebo kontroly dobového přijetí každé dávky. Součet se zaokrouhluje na šest míst. Vypočítá se jen tehdy, sahá-li rozsah CGM aspoň pět hodin před začátek epizody. **Délka CGM řady však nedokládá úplnost inzulinového feedu**; ta zůstává podmínkou původu dat. Bez dostatečného rozsahu je IOB None, při úplném předpokládaném feedu bez bolusu 0.

Kandidát pro dose-relevant podporu má předchozí bolus, známé IOB ostře větší než 0,1 U a žádný zjištěný konfliktní duplicitní CGM čas uvnitř epizody. Citlivostní počet používá ostře >0,5 U. Sacharidy nejsou povinné. Nejde o doplnění chybějících sacharidů do jídelního kontraktu B: ten stále odmítá neplatné sacharidy před běžným vyhodnocením.

Samostatně se počítají čistá dávková okna [modelu C](../medicina/model-c-kontrakt.md). Mají vlastní požadavky na příznaky, pětihodinové pokrytí před dávkou, výsledek a další dávky. Proto může být unikátní epizoda kandidátem tohoto auditu, ale některé její dávkové okno nemusí být čistým příkladem C.

## Současný label „dávka má L2“

Pro každou dávku se vyberou pouze body uvnitř uzavřeného [t,t+240 min]. Potvrzený běh musí začít **ostře po dávce** a alespoň 15 minut jeho trvání musí ležet uvnitř tohoto okna. Přesný identifikátor labelu je `l2-below3-15m-complete-within240-v2`.

- Nízké body +225, +230, +235 a +240 min potvrdí 15 minut uvnitř okna.
- Body +230, +235, +240 a +245 min si nesmějí půjčit potvrzení z +245; tato posloupnost pozitivní label nevytvoří.
- Běh začínající přesně v čase dávky se nepočítá jako nový budoucí běh.

Tato pravidla byla synteticky ověřena na původním detektoru. Součet pozitivních oken se může překrývat, proto zůstává oddělený od unikátních epizod.

## Osobní větev: zachování hranice a slučování senzorů

Hlavní funkce nejprve vyžaduje [osobní exportní hlavičku](osobni-vyzkumny-export.md). Audit převezme M0 časovou hranici a vyžaduje, aby se nezměnila. CGM, dávky a jídla pro základní development audit končí ostře před prvním holdout rozhodnutím minus 30 minut. Samotný osobní helper hlavičku znovu neověřuje.

Potvrzené běhy vznikají po senzorových relacích s maximální mezerou z CGM kontraktu dané rodiny. Očekávaná kadence pro diagnostiku vstupní mezery je 15 min u Libre a 5 min u ostatních. Běhy se pak slučují, pokud se jejich intervaly překrývají nebo dotýkají. Délka je od nejdřívějšího začátku k nejpozdnějšímu konci, minimum je minimum všech složek. Počty bodů se sčítají, a proto u více senzorů nejsou počtem jedinečných časů.

Souhrn rozlišuje libovolné jídlo během předchozích 240 min, předchozí rychlou dávku, dávku bez vazby na jídlo, aktivitu a noc. Úplné flagy se mohou překrývat. Jediný primární kontext se volí v pořadí:

1. jídlo v intervalu [start−240,start];
2. předchozí rychlá dávka bez vazby na jídlo;
3. alespoň 500 kroků v předchozích 120 min;
4. místní hodina od 23:00 do před 06:00;
5. jiný mezijídelní kontext.

Nepropojená dávka se tímto pravidlem označuje jako korekční kontext; chybějící vazba sama nedokládá skutečný úmysl člověka. Počty dnů s nízkým bodem a začátkem potvrzené epizody se berou z normalizovaných UTC dat, zatímco noc používá osobní časové pásmo.

Osobní audit filtruje kladné dávky bez prostřiku a smazání, vyloučí zdroj mock a přijímá insulin_type rapid, short nebo prázdné. Odhad IOB zde používá **vždy globální Fiasp**, bez čtení subtype každého řádku. Povolí se podle začátku prvního coverage intervalu; tento helper znovu nekontroluje všechny mezery či pozdější dostupnost dávek. Jde o specifický výzkumný předpoklad, nikoli o popis provozního [osobního IOB](../medicina/iob.md).

Garmin realtime CSV se v tomto auditu čte přímo a je očekávaným souborem i bez aktivity. Proxy kroků používá včetně hran posledních 120 min, dostupnost do začátku epizody a alespoň dva čítače. Sčítá jen nezáporné přírůstky; reset čítače nevytvoří zápornou aktivitu. Neodděluje jednotlivé zdroje a nenahrazuje strukturovaný workout. Souhrn citlivosti používá 250, 500 a 1 000 kroků.

## Rozpor senzorů a neznámá shoda

Osobní kontrola porovnává všechny různé rodiny senzorů v okolí epizody ±10 min, pokud jsou dva body nejvýše 5 min od sebe. Zahrne i druhý senzor, který zůstal v normálním pásmu a sám nízký běh nepotvrdil. Největší rozdíl ostře >1 mmol/l je konflikt.

Při jediném senzoru nebo bez vhodné dvojice vrací `(False, None)`: nebyl zjištěn konflikt, ale shoda je **neznámá**. Počet těchto případů je v `source_delta_unknown_episode_count`. Současná kandidátní podmínka používá jen `not conflict`, takže neznámá větev může zůstat kandidátem. Příručka ji proto neoznačuje za potvrzenou shodu dvou senzorů.

Kontrola konfliktu dostává celý CGM kontrakt, nikoli pouze zkrácenou development řadu. U epizody blízko konce development může okno ±10 min sáhnout za její základní cutoff. To je omezení auditní hranice pro tento konkrétní pomocný výpočet; neznamená to, že celý trénink nebo všechny holdout outcomes byly otevřeny. Základní detekce běhů používá dříve popsané časové omezení.

## Výběr veřejných osob a zpracování souborů

Audit používá přímý AZT1D development výběr z prioru a pět studií MetaboNet: DCLP3, DCLP5, Flair, IOBP2 a Loop. MetaboNet role vytvoří z ID, názvu studie, verze splitu a SHA zdroje. Skóre z prvních osmi bajtů hashe je v [0,1); <0,20 znamená holdout, ostatní development. Každá studie musí mít obě části neprázdné. Podíl není přesně 20 % a změna source SHA může změnit role, protože tento helper nepřebírá starý MetaboNet prior.

Inventář rolí čte jen sloupce source_file a id. Nepřebírá původní `is_test` rozdělení; nemá jej mezi vstupními sloupci. Výpočtu výsledků pak předává jen vybrané identity. Širší čtecí batch alternativního scanneru může fyzicky obsahovat také nevybrané řádky, ty však do výpočtu epizod nevstoupí.

Hlavní scanner zpracovává po 32 osobách v jediném worker procesu a po každé dávce úloh vytvoří nový proces, aby se uvolnila paměť Arrow na Windows. Není to paralelní učení. Řádky jedné osoby musí být v načtené posloupnosti souvislé; návrat již dokončeného ID nebo chybějící požadované ID způsobí chybu. Jedna osoba se ve workeru může načíst celá do paměti.

Přímý AZT scanner používá jen požadované CSV osob a sloupce CGM, TotalBolusInsulinDelivered a CarbSize. Nezpracovává bazální sloupec a v tomto místě neověřuje obsah CSV proti archivu. Hash archivu v manifestu tedy sám nepotvrzuje shodu načtených tabulkových souborů. Podmínky zdrojů, formální přístup a odlišení metadata od oprávnění popisují [externí výzkumná data](externi-vyzkumna-data.md).

## Podpora po studiích a kontrola duplicit

IOBP2 má zvláštní pravidlo: sloupec bolus není v této reprezentaci oddělený od ostatního inzulinu. Audit uchová původní počet, ale dose-relevant S2 kandidáty této studie nastaví na nulu do normalizace významu dávek. Surveillance L2 a další C inventurní počty tím automaticky nevynuluje. Toto pravidlo nelze přenášet na libovolný jiný dataset bez znalosti jeho sloupců.

Kladný příznak podpory vzniká, pokud má alespoň jedna jednotlivá studie nejméně 20 kandidátů. Součet napříč studiemi se uvádí jen jako inventář, nepoužívá se jako společná brána. Počet osob ani potvrzených běhů není důkaz obecné klinické účinnosti.

Audit dnů hashne relativní celé sekundy od prvního bodu a hodnoty v mg/dl na šest desetinných míst. Datum a absolutní časový počátek v hashi nejsou; tento helper nemá minimum bodů, takže hash vytvoří i pro jediný bod. To je odlišné od samostatného externího adaptéru, jehož day fingerprint vyžaduje 100 bodů.

Mezistudijní shody se porovnávají s prvním původem daného hashe a deduplikují po digestu a dvojici tokenů osob, nikoli po všech dnech a všech možných párech. Výstup ukáže nejvýše 100 kolizí. Nula kolizí nedokládá odlišné identity; kolize velmi krátké či konstantní řady nemusí dokazovat, že jde o stejného člověka. Studie proto zůstávají oddělené.

## Výstupy a hranice použití

Vstupy se volí personal-export-dir, offline-carbs, prior-split, azt1d-root, azt1d-archive a metabonet. Výchozí MetaboNet je v kořenovém dm1-public, AZT v data/dm1-public. Čtyři cíle report-json/report-md/split-manifest/manifest standardně míří do repo/docs. Režim personal-only vypíše osobní report na standardní výstup a skončí před veřejným auditem; obsahuje i detailní časy epizod, není tedy obecně vhodným veřejným logem.

Plný běh ukládá JSON report, Markdown, split a manifest jednotlivě atomicky. Celá sada není jedna transakce. Manifest zachycuje osobní source_fingerprint, archiv AZT, Parquet, prior split a offline sacharidy a hashe tří výstupů. Garmin aktivity nejsou samostatně obsahově hashované v tomto manifestu. Reportové datum je pevně 2026-07-20; potřebný skutečný čas běhu musí zachytit provozní evidence.

Pole `current_f1_report_personal_action_l2_labels=7` je pevné historické srovnání, nikoli aktuálně vypočtený počet. Pro aktuální podporu čtěte vypočtené `current_segmented_l2_action_count` a unikátní epizody. Procesní kód 0 znamená úspěšný výstup, nikoli změnu gate. Návrh S1/S2 v Markdownu neaktivuje model ani uživatelskou funkci.

## Ověření dokumentace

Celý skript byl přečten. 62 kontrol prošlo nad původními helpery, kontraktem C v2, malým skutečným Parquet souborem a umělými CSV. Obě varianty scanneru byly porovnány v jediném hlídaném procesu. Osobní audit běžel s náhradním objektem místo skutečného exportu a s původním helperem pro zachování M0 hranice. Skutečné kohorty, celý main, víceprocesový provoz, trénink a klinické posouzení nebyly provedeny.
