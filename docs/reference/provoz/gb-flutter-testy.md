# Jak gb.ps1 vyhodnocuje Flutter testy

[Testování](../../vyvoj/testovani.md) · [Provoz](../../provoz/README.md) · [Reference](../README.md) · [Evidence vydání](../../zmeny/vydani.md)

Tato úzká reference popisuje `SpustFlutterTest`, jeho současné přímé volání a odmítnutí příkazu `push`. Skript ani Flutter se při této revizi dokumentace nespustily. Ostatní funkce `gb.ps1` zde nejsou vydávány za úplně přezkoumaný modul.

## Co znamená „0 prošlo, 0 padlo“

Od aktuální změny skript při nulových počtech započítaných úspěchů i neúspěchů vrací chybu 1, ještě než by mohl vypsat zelený výsledek. Přeskočené události mají vlastní čítač a tuto podmínku nezmění: sada se samými skipped je také chyba 1. I při `done.success=true` tedy samotné 0/0 není zelená sada.

Jde o interpretaci načteného výstupu. Handler nepočítá hidden události, přeskakuje neplatné JSON a řádky nezačínající přímo `{`. Chybová věta „nespustil se žádný test“ proto není nezávislým důkazem, že se při libovolném vadném logu nic fyzicky nevykonalo.

| Situace při normálním čtení | Řízený návrat | Co znamená |
|---|---|---|
| Runner byl ukončen hlídáním ticha | 2 | NEVÍME; tato větev má přednost před čtením událostí. |
| Stdout soubor chybí nebo je prázdný | 2 | NEVÍME; stderr může vysvětlit problém. |
| Neprázdný log, ok 0/fail 0, libovolný počet skipped | 1 | CHYBA; žádný započítaný úspěch ani neúspěch. |
| Aspoň jeden započítaný úspěch, fail 0, done.success=true | 0 | OK podle událostí tohoto handleru. |
| Fail>0, nebo při nenulových počtech chybí/selže done.success | 1 | CHYBA; i text „0 padlo z 1“ může znamenat chybějící dokončení. |

Handler při tomto rozhodnutí nepoužívá nativní `vysl.Kod`, přestože jej obecný runner vrací. `error` událost uchovává text, sama nezvyšuje fail čítač. Nehidden a neskipped testDone s jiným výsledkem než success fail čítač zvýší. Opakované testDone se počítají opakovaně; poslední done přepíše předchozí. Souhrn proto není nezávislé ověření počtu unikátních testů nebo konzistence všech událostí.

## Volání a čtení logů

Ve vlastním připraveném vývojovém prostředí jsou vstupy `./scripts/gb.ps1 test` a `./scripts/gb.ps1 mobil`. Druhý nejprve spustí analýzu a testy vyvolá jen při jejím výsledku 0. Tato dokumentace tyto příkazy nevykonala. Obal spouští procesy a zapisuje logy; současný caller OneDrive neovládá. Nejde o čtecí kontrolu běžící aplikace.

Plný stdout je `logs/<datum>/<čas>-<Co>-raw.jsonl`, stderr má suffix `-stderr.txt`. Nalezené testové chyby mají `-chyby.txt`, filtrovaná varování `-varovani.txt`. Závěrečný souhrn se po normálním dispatch zapisuje do `logs/POSLEDNI-SOUHRN.txt`; samotná existence staršího souhrnu nedokládá dnešní běh.

Při 0/0 nejprve porovnejte datum, příkaz a skutečný raw/stderr soubor. Zjistěte, zda obsahuje dokončení a započítatelné testDone, nebo jen skipped/hidden/špatně čitelné řádky. Otázka na zamčenou `mobile/build/unit_test_assets` je návrh příčiny, nikoli provedená diagnostika. Průběžné měřidlo může ukazovat počet událostí nebo velikost logu; tento text není konečný verdikt.

`MaxChyb` má default 12 a omezuje jen délku výpisu pádů. `StropTicha` má default 20 minut bez změny velikosti stdout/stderr, nikoli 20 minut celkového běhu; nekladná hodnota jej vypíná. Zelená větev nevyžaduje konkrétní historické minimum testů. Parametr pro obejití 0/0 guardu zde není.

<a id="odmitnuty-prikaz-push"></a>
## Odmítnutý příkaz push

`gb.ps1 push` zůstává rozpoznanou hodnotou parametru `Co`, ale funkce `SpustPush` vypíše odmítnutí a vrátí 2 před původním stagingem, commitem i push. Zpráva `Message` tuto větev neodemkne. Staré Git příkazy uložené za bezpodmínečným návratem nejsou dosažitelným postupem.

Odmítnutí neznamená běh bez zápisu na disk: skript nejprve připravuje adresář logů a při normálním dokončení dispatch zapíše `logs/POSLEDNI-SOUHRN.txt`. Žádný Git příkaz této odmítnuté funkce se přitom neprovede. Pro případný commit musí správce předem odsouhlasit konkrétní rozsah a jmenovitý seznam souborů; automatické přidání celého pracovního stromu není náhradou tohoto rozhodnutí.

Toto omezení se týká `scripts/gb.ps1` v repozitáři aplikace. Samostatný obal informačního webu má odlišnou implementaci a vlastní důsledky.

## Co se skutečně ověřilo

Následující rozlišení je podstatné i při čtení [plné backendové brány](../../provoz/plna-brana.md). Projektové záznamy s 3 902 prošlými mobilními testy a 7 381 backendovými testy jsou samostatná, časovaná evidence konkrétní komponenty a zdrojového stavu. Nejsou výsledkem tohoto statického přezkumu, neplynou z níže uvedených ručních příkladů a nepřenášejí se na jinou verzi zdroje. Zkušebna Z7b a pozdější potvrzenka G5 jsou samostatné záznamy i tehdy, mají-li stejné počty. Současný stav patří do [evidence vydání](../../zmeny/vydani.md).

Ruční příklady předpokládají běžné JSON booleany a neprázdný stdout; nebyly předány PowerShellu ani Flutteru:

| Události | Odvozený závěr |
|---|---|
| Jedna skipped testDone a done=true | ok 0/fail 0/skip 1 → návrat 1. |
| Jedna hidden success testDone a done=true | hidden se nepočítá → návrat 1. |
| Jedna běžná success testDone a done=true | ok 1/fail 0 → návrat 0. |
| Jedna success a jedna skipped, done=true | ok 1/fail 0/skip 1 → návrat 0. |
| Jedna success, ale bez done | návrat 1, i když fail 0. |
| Dvě stejné success testDone a done=true | ok 2; handler je nededuplikuje. |
| Jedna success, samostatná error událost a done=true | error sama nemění fail čítač; handler může vrátit 0. |

Výjimka při spouštění procesu, čtení či zápisu není zárukou jednoho z řízených 0/1/2. `exit $kod` se vykonává až po normálním průchodu a závěrečném zápisu souhrnu; před ním se může nezachycená výjimka projevit jiným ukončením. Současný dispatch nemá dřívější obal pro návrat OneDrive.

<a id="symbol-3a95ce712da16b80"></a>
## SpustFlutterTest

Identita `SYMBOL-3a95ce712da16b80`. Umístění `scripts/gb.ps1`, funkce `SpustFlutterTest`; skutečná funkce je top-level. Historická raw kvalifikace se zachovává pouze pro stabilitu ID.

```powershell
function SpustFlutterTest { ... }
```

**Účel.** Spustí sledovaný Flutter test runner a z jeho strojových událostí sestaví krátký výsledek pro člověka. Nová podmínka brání zelenému závěru při nulovém počtu započítaných úspěchů i neúspěchů.

**Vstupy a předpoklady.** Bez parametrů funkce; používá globals RepoRoot, Zaklad, Dnes, Cas, Co, MaxChyb a pomocné funkce. Runner dostane flutter test --machine v mobile, stdout do raw.jsonl a stderr zvlášť. Očekává řádkové JSON události Flutter protokolu, ale jejich úplné schéma a enumy nevaliduje. MaxChyb default 12 omezuje jen výpis neúspěchů, StropTicha default 20 min působí v runneru.

**Výstup.** Při normálním dokončení vrací 2 pro Zabito nebo chybějící/prázdný stdout;1 pro 0/0, započítaný neúspěch nebo nepravdivé/chybějící done.success;0 jen pro alespoň jeden započítaný úspěch, žádný započítaný neúspěch a hotovo=true. To jsou řízené návraty této funkce, nikoli úplný seznam možných ukončení při výjimce.

**Postup a pravidla.** Nejprve vyvolá SpustSledovane s diagnostickým Mera scriptblockem. Zabito i prázdný log mají přednost a vrací 2. V neprázdném souboru čte jen řádky začínající přímo znakem {; neplatný JSON přeskočí. testStart sbírá název/místo mimo loading názvy; error ukládá text; print přidává zprávy. U testDone hidden ignoruje, skipped zvyšuje pouze poctyPreskoc, success poctyOk, jiný result poctyPadlo. Každé done přepíše hotovo=e.success. Zapíše seznam chyb a nalezená varování. Ještě před zelenou větví kontroluje poctyOk==0 a poctyPadlo==0; takový stav vrací 1 i při samých skipped nebo done.success=true. Jinak bez fail a s hotovo=true vrátí 0, ostatní případy 1.

**Vedlejší účinky.** Při běžném použití spouští Flutter/Dart, vytváří stdout/stderr logy a případně soubory chyby/varovani; přidává souhrnné řádky do script:Radky. Caller po normálním dispatch zapisuje POSLEDNI-SOUHRN.txt; OneDrive neovládá. Dokumentační práce tyto účinky neprovedla. Samotný text varování nezvyšuje poctyPadlo.

**Chyby a meze.** JSON parse catch kryje jednotlivý řádek; není celkový catch procesu, čtení souboru, zápisu ani helperů. Vysl.Kod nativního procesu se při tomto verdiktu vůbec nečte. Error událost sama nezvyšuje fail čítač, nehidden nesuccess testDone ano; události se nededuplikují a opakovaná done přepisuje předchozí. 0/0 tedy znamená žádný započítaný success/fail, nikoli nezávislý důkaz, že fyzicky nebyl vykonán jediný test. Otázka na zamčenou unit_test_assets není diagnosticky potvrzená příčina.

**Skuteční volající.** Dispatch Co=test volá funkci přímo, bez obalu pro správu OneDrive. Co=mobil nejprve volá analyze a test spustí jen při výsledku 0; při jiném výsledku převezme kód analyze. Po normálním dispatch se volá VypisSouhrn a až potom exit kod. To není samostatná backendová G5 brána ani build-apk test wrapper. Pokrokový scriptblock Mera je průběžná diagnostika, nikoli konečný verdikt.

**Čas a souběh.** StropTicha hlídá změnu velikosti stdout/stderr, ne celkové trvání; kladná hodnota se násobí 60, nekladná limit vypíná. Počty vznikají až po návratu runneru novým čtením raw logu, nikoli přenesením průběžného měřidla. Není zde ověření unikátních testID, porovnání commitu, minimální historický počet 3 902 nebo kontrola backendové potvrzenky. Zelený skriptový výsledek dokládá interpretaci konkrétních událostí, ne plnou kvalitu jiné verze aplikace.
