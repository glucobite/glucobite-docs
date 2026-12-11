# Jak dohled pozná, které zdroje se mají hlásit

**Výpočtová identita:** `CALC-PATIENT-SOURCES` — Očekávání a čerstvost zdrojů jednoho pacienta včetně HC upozornění.

[Technika](README.md) · [Návod Pacienti](../dohled/pacienti.md) · [Reference všech funkcí](../reference/backend/pacientske-zdroje.md) · [Platnost vydání](../zmeny/vydani.md)

**TECH-PATIENT-SOURCES.** Vlastník: backend a provozní dohled. Tato část vysvětluje inventář Oury, Garminu, Dexcomu, Libre a Health Connectu na stránce Pacienti. Odpovídá na dvě odlišné otázky: zda se konkrétní zdroj u člověka očekává a zda pro něj server nalezl dostatečně čerstvý podklad. Zelená jiného účtu v platformním přehledu nedokládá přenos tohoto pacienta.

## Odkud blok vzniká a co mění

Backend nejprve vybere aktivní pacientské účty podle [pravidel pacientského dohledu](../reference/backend/dohled-pacientu.md). Pro každý účet ověří účel souhlasu third_party_integrations. Při chybějícím souhlasu pošle pouze consent=missing, při chybě jeho zjištění consent=unknown. V obou případech jsou items=None a seznam neočekávaných zdrojů prázdný. Nečte potom ani záměry uživatele nebo kotvy dat pro tento blok.

Po uděleném souhlasu načte uložené záměry a postupně vyhodnotí pět zdrojů. Každá sonda má vlastní databázový savepoint. Chyba jedné sondy vytvoří pro daný zdroj unknown/probe_failed a nezastaví zbývající zdroje. Selhání celého sestavení zachytí vyšší pacientská služba a skryje celý blok jako neznámý. Seznam záměrů má navíc ve své vlastní službě záchyt chyby: nedostupná tabulka znamená prázdnou mapu, tedy rozhodování podle dosavadních skutečností.

Výstup obsahuje klíče, časy, celé sekundy, stavy a poznámky. Neobsahuje glykémie, tepové hodnoty, dávky ani identifikátor účtu. Samotný inventář nespravuje připojení, nespouští synchronizaci a nemění alarmy. Jedna návaznost existuje: odvozené očekávání Health Connectu určuje, zda chybějící oprávnění smí zhoršit provozní stav pacienta.

## Přednost záměru před detekcí

V nastavení zdrojů může člověk říci, že zdroj používá, nepoužívá nebo dočasně přerušil používání. Pro inventář se dont_use a pause chovají stejně: zdroj se nečeká. Use znamená, že se očekává i bez tokenu či dosavadních dat. Žádný uložený záměr je jiný případ než explicitní use: teprve potom rozhodují níže uvedené skutečnosti.

Neznámý text záměru současný převodník bere jako očekávání, aby zdroj tiše neumlčel. Platné ukládání záměru má vlastní kontrolu vstupu; tato náhradní větev neříká, že mobil libovolné texty běžně nabízí. Záměr se uplatní až po načtení kotvy. Pauza tedy zdroj barevně umlčí, ale neznamená zákaz všech databázových čtení v této sondě.

| Zdroj | Důkaz očekávání bez výslovného záměru | Použitá kotva |
|---|---|---|
| Oura | Výsledek detekce připojení v registru; detekce token. | Registr vybírá čas tepu či konce spánku; případnou náhradu vložením přizná anchor=inserted. |
| Garmin | Výsledek detekce spárovaného zařízení; detekce device_token. | Metrika rozhodující o nejhorším známém stavu. |
| Dexcom | Nejdříve aktivní serverové spojení, potom přesně oznámený zdroj telefonu. Bez obou rozhodují nedávná data. | Nejvyšší timestamp zdrojů dexcom_share a dexcom_g7 pro účet. |
| Libre | Stejná přednost spojení a telefonu. Samotná absence serverového spojení nevylučuje BLE. | Nejvyšší timestamp libre_api, libre2, libre3 a libre_ble pro účet. |
| Health Connect | Výslovné True/False oprávnění v hlášení telefonu, jinak nedávná data. | Novější z času tepu a konce dne denního záznamu s aspoň jednou naměřenou hodnotou. |

Telefonní název CGM se porovnává přesně. Například dexcom_g7 je známý, libovolný název začínající dexcom_g7 není automaticky stejný zdroj. U Oury a Garminu může detekce vrátit False; v takovém případě se zdroj nečeká ani při zachovaných historických datech. U CGM absence detekce znamená neznámé očekávání, protože existují telefonní cesty bez serverového spojení.

## Pět stavů a jejich hranice

| Stav | Přesný význam |
|---|---|
| not_expected | Výslovně se nečeká, nebo jediná dostupná data bez pozitivní detekce jsou starší než okno očekávání. |
| unknown | Chybí důkaz očekávání i kotva, nebo sonda selhala. Původ rozlišuje detection. |
| no_data | Zdroj se očekává, ale použitá sonda nenašla kotvu. Není to univerzální důkaz, že v celé historii nikdy žádný záznam nebyl. |
| ok | Známá kotva ještě není za příslušným prahem; u Garminu rozhodují jeho metriky. |
| stale | Zdroj se očekává a známý podklad je za prahem. |

Při neznámém očekávání mohou data nejvýše 30 dní stará vytvořit detekci data. Starší podklad vede na data_old a not_expected. Explicitní očekávání tento třicetidenní ústup nepoužívá: připojený nebo záměrem vyžadovaný zdroj může zůstat stale i po delší době.

Základní práh je 30 minut pro obě rodiny CGM, 3 hodiny pro Garmin a 72 hodin pro Ouru i Health Connect. Stale vzniká až při přísném překročení. Před porovnáním se rozdíl převádí na celé sekundy a omezí zdola nulou. Přesně 30 minut i 30 minut + 0,9 sekundy proto ještě nejsou stale; 30 minut + 1 sekunda už ano. Stejné odříznutí platí pro 30 dní očekávání. Budoucí kotva má stáří nula a její skutečný čas se zachová ve výstupu.

Pole expected zůstává původní True, False nebo None. Řádek s expected=None a detection=data tak může být ok či stale. Není správné z nepřítomného booleanu samotného vyvozovat, že se zdroj nečeká. Pro výklad jsou potřebná pole společně.

## Proč čas CGM nemusí odpovídat hlavní kartě pacienta

Tato sonda hledá pouze maximum podle účtu a rodiny zdroje. Nevyřazuje smazané řádky, kalibrace, označení kvality ani čas v budoucnosti. Hlavní pacientský noční souhrn má jiné filtry. Oba údaje tedy mohou ukazovat odlišný poslední čas, aniž by jeden z nich byl právě živou kontrolou senzoru.

Izolovaný původní dotaz vybral syntetický řádek Dexcomu označený is_deleted=True s časem minutu do budoucnosti. Klasifikace by jej ukázala jako čerstvý se stářím nula. Jde o doloženou vlastnost výběru, nikoli zjištění takového záznamu u skutečného člověka. Při rozdílu časů proto nejprve určete, který blok a který výběr čtete; nepoužívejte inventář jako klinický filtr měření.

## Druhé CGM: vysvětlená absence a skutečná chyba

Člověk s Dexcomem může mít Libre bez spojení, hlášení i dat. Pokud druhý řádek nic neví a má detection=none, inventář jej označí jako not_expected/other_cgm a uvede poznámku, že používaným CGM je Dexcom. Platí i opačný směr. Používaný první zdroj může být právě no_data nebo stale; pozitivní očekávání stále dokládá, ke které rodině se problém vztahuje.

Toto vysvětlení nepřepíše probe_failed, explicitní záměr, spojení ani známá data. Dvě neznámé rodiny se navzájem nevysvětlí. Nejde o změnu nastavení senzoru ani jeho automatické přepnutí.

## Garmin: nejhorší metrika a odpovídající čas

[Garmin pomocná služba](garmin-dohledove-metriky.md) posuzuje 11 metrik. Průběžné metriky mají hranice 90 a 180 minut, SpO₂ 36 a 72 hodin. Neznámé metriky nezhoršují souhrn známých a jejich absence znamená pouze nedohledáno v rozsahu sondy. Například staré osiřelé zařízení bez současného tokenu či nedávného přenosu nemusí vstoupit do hledání.

Pacientský řádek rozlišuje jen ok a stale, takže mezistav degraded pomocné metriky se zde složí do ok. Srdeční tep starý 100 minut proto může být v metrickém přehledu zhoršený, ale pacientský zdroj stále ok. SpO₂ stará jeden den může být ok přesto, že přenesené obecné stale_after_seconds pro Garmin zůstává 10800 sekund. O stavu v tomto případě rozhoduje denní práh metriky, ne samotné obecné pole.

Pokud všechny známé metriky jsou ok, kotvou je nejnovější z nich. Při degraded nebo stale se použije nejstarší čas pouze mezi metrikami nejhorší závažnosti. Nové kroky tak neschovají starý tep, ale ještě starší metrika mírnější závažnosti nepřebije skutečně horší stav. Seznam stale_metrics obsahuje jen stale metriky, nikoli degraded nebo neznámé. Pauza zůstává not_expected i s vypsanými starými metrikami.

## Health Connect: datum dne, hodiny a upozornění

Sonda vždy čte poslední tep i poslední denní datum. Denní řádek zastupuje konec příslušného dne v UTC, nejvýše okamžik kontroly. Pokud je denní kotva novější než tep, má anchor=date; při rovnosti vyhrává tep s anchor=data. Nejde o konec dne podle osobního časového pásma. Žádná z těchto kotev nepotvrzuje úplnost všech jednotlivých denních metrik. V současném kódu repozitáře (N19, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../zmeny/vydani.md)) se denní datum bere jen z řádku s aspoň jednou naměřenou hodnotou; řádek se samými null, typický pro telefon bez oprávnění, kotvu nevytvoří.

Volající sonda předává ostatním klasifikacím společný čas snímku. _hc_anchor však volá bez tohoto času a denní strop použije skutečné hodiny procesu. Při historickém či jinak posunutém snímku se proto mohou oba okamžiky lišit. Strop navíc platí pouze pro denní datum; budoucí tep omezen není. Budoucí denní datum se může omezit na právě teď, což samo chybu data neodhalí. Tyto větve byly ověřeny synteticky, ne na skutečném telefonu.

Očekávání pro kontrolu oprávnění se od barevného řádku liší. Příklad: telefon hlásí oprávnění False, uživatel nemá explicitní záměr a včera přišla HC data. Inventář označí zdroj za not_expected kvůli hlášení telefonu. Pro otázku „má chybějící oprávnění zhoršit pacienta?“ však recentní data dokazují používání, takže výsledek je True. Jinak by se chybějící oprávnění samo vymluvilo z kontroly. Denní řádek se samými null se podle současného kódu repozitáře za recentní data nepovažuje; účet, který posílal jen takové řádky, bez záměru a bez tepu v této otázce dostane False.

Výslovná pauza nebo dont_use má přednost i v této druhé otázce. Bez souhlasu, chybějícím řádku nebo selhané sondě je výsledek None a tento konkrétní nález se nehlásí. Helper použije již sestavený blok a nedělá nový databázový dotaz. Pevná poznámka inventáře o otevření aplikace či ručním potažení je text rozhraní; skutečné možnosti přenosu vysvětluje [návod zdravotních zdrojů](../uzivatel/zdravi-a-zdroje.md).

## Historie a ověření

Historie souboru dokládá vznik 23. 9. 2026, úpravy kotev 26. 9., následné změny B6 a B7 dne 30. 9. Poslední větev B7 odděluje volitelnost HC od samotného chybějícího oprávnění. Dne 16. 10. byl ověřen současný obsah, nikoli obnovováno historické chování. Obecná rada vždy očekávat HC proto není platným popisem této verze.

Celý modul má 20 popsaných symbolů. Původní kód prošel 211 izolovanými kontrolami; původní SQL běželo výhradně nad syntetickým SQLite v paměti. Souhlas, připojení a externí výsledky registru byly řízené náhrady. PostgreSQL dotazy byly pouze zkompilovány. Ověření nedokládá skutečné nastavení souhlasu, stav výrobce, doručení dat, chování telefonu ani produkční izolaci transakcí. Aplikační kód nebyl změněn.
