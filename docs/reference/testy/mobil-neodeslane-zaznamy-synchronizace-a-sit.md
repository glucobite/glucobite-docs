# Testy mobilu: neodeslané záznamy, synchronizace a síťová vrstva

[Reference](../README.md) · [Neodeslané záznamy a přenos](../mobile/neodeslane-prenos.md) · [Synchronizační služba](../mobile/synchronizacni-sluzba.md) · [Fronta synchronizace](../mobile/fronta-synchronizace.md) · [Párování Garminu](../mobile/garmin-parovani-api-klient.md) · [Vydané odkazy](../mobile/vydane-odkazy.md)

Sedmnáct testových modulů hlídá cestu záznamů mezi telefonem a serverem. Neodeslané záznamy nesmějí zmizet potichu: při změně serveru nebo účtu se nejdřív odešlou, exportují do ověřeného souboru, přesunou do karantény pro nový server, nebo se po opsání slova výslovně zahodí; identita účtu je dvojice „server + id“. Síťová vrstva neodhlásí uživatele kvůli dočasné chybě sítě, opožděná obnova přihlášení ani pozdní odpověď nepřepíší data jiného účtu a chyba čtení tokenu nevyprázdní bezpečné úložiště. Synchronizace odesílá frontu s opakováním, stahuje změny feedem verze 2 včetně smazání ze serveru a nevydává neúplnou historii za úplnou. Další moduly hlídají párování hodinek Garmin, stav spojení s Ourou, očekávané duplikáty HTTP 409 v chybové telemetrii, důvod odmítnutí nastavení aktivního inzulínu, souhlasy, lhůtu obnovení souhlasu a vydané odkazy na report. Testy pracují s paměťovou databází, náhradními klienty a úložišti; skutečný server se nepoužívá. Testy dávek a stropů jen popisují převzetí příznaků; výpočty nehodnotí.

Mobilní kód na HEAD je shodný s APK 1.47.0+63. Všech sedmnáct testových souborů je shodných s APK 1.46.2+62; z modulů, které testy importují nebo čtou jako text, se mezi 1.46.2+62 a 1.47.0+63 změnily jen lokalizace (texty, které testy hlídají, zůstaly), text jednoho oznámení ve službě synchronizace a karta návrhu dávky mimo hlídaný zápis.

Stránka popisuje 310 definic: pomocné třídy a funkce, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty a proměnné souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.

## Soubor `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart`

Soubor má 963 řádků (SHA-256 obsahu v LF `1eaf60ceed26f91820eed596d8ba2d7dd321a7473eb597e376a1f6a56906c1fa`). Přidal ho commit `ba073e2e5` (26. 10. 2026). Vznikl spolu s exportem, importem a karanténou neodeslaných záznamů a se schématem místní databáze 15. Konstanty `_serverA` a `_serverB` jsou syntetické adresy dvou serverů na vyhrazené doméně `.example`. Definic: 33. Testy celkem: 23 případů.

**Platnost:** Testový kód repozitáře od `ba073e2e5` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-2f3cebd2443eed9c"></a>
### `_FalesneUlozeni`

**ID:** `SYMBOL-2f3cebd2443eed9c` · **Druh:** třída · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:44–60`

```dart
class _FalesneUlozeni implements UlozeniSouboruJson {
```

**Účel:** Náhrada dialogu „Uložit jako“ pro export neodeslaných záznamů.

**Vstupy:** Funkce `zpet`, která k uloženým bajtům vrátí, co se „přečte zpět z disku“ (`null` = uložení zrušeno).

**Výstup:** Třída implementující `UlozeniSouboruJson`; seznam `ulozene` uchová všechna uložení.

**Postup:** Nic nezapisuje na disk; chování určuje funkce předaná v konstruktoru.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetový test dialogu exportu.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-dde23bcff0ff9725"></a>
### `_FalesneUlozeni.new`

**ID:** `SYMBOL-dde23bcff0ff9725` · **Druh:** konstruktor · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:45–45`

```dart
_FalesneUlozeni(this.zpet);
```

**Účel:** Konstruktor náhradního uložení.

**Vstupy:** `zpet` (funkce bajty → bajty nebo `null`).

**Výstup:** Instance `_FalesneUlozeni`.

**Postup:** Přiřadí pole.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Lokální funkce `otevri` ve widgetovém testu dialogu.

**Čas a souběh:** Synchronní.

<a id="symbol-d18ffe27a110431b"></a>
### `_FalesneUlozeni.ulozit`

**ID:** `SYMBOL-d18ffe27a110431b` · **Druh:** metoda · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:52–59`

```dart
Future<VybranySoubor?> ulozit({
```

**Účel:** Předstírá uložení souboru a jeho zpětné přečtení.

**Vstupy:** Pojmenované `nazev` a `bajty`.

**Výstup:** `Future<VybranySoubor?>`: `null` při zrušení, jinak soubor s bajty z funkce `zpet`.

**Postup:** Bajty přidá do `ulozene`, zavolá `zpet` a podle výsledku vrátí `null` nebo `VybranySoubor` se stejným názvem.

**Vedlejší účinky:** Zápis do seznamu `ulozene`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `ExportNeodeslanychDialog` po klepnutí na uložení.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-6cb6f5f30ae4c6f2"></a>
### `_app`

**ID:** `SYMBOL-6cb6f5f30ae4c6f2` · **Druh:** funkce · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:62–67`

```dart
Widget _app(Widget domov) => MaterialApp(locale: const Locale('cs'), localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: Scaffold(body: domov));
```

**Účel:** Obalí testovaný widget do české aplikace s lokalizacemi.

**Vstupy:** `domov` (`Widget`).

**Výstup:** `MaterialApp` se `Scaffold`.

**Postup:** Nastaví `Locale('cs')`, delegáty a podporované jazyky `AppLocalizations`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-e0726ff060bd5188"></a>
### `main`

**ID:** `SYMBOL-e0726ff060bd5188` · **Druh:** funkce · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:69–963`

```dart
void main() {
```

**Účel:** Registrační kořen testů exportu, importu a karantény neodeslaných záznamů z 26. 10. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 skupin; celkem 23 případů.

**Postup:** Inicializuje testovací vazbu a vypne varování Driftu o více databázích. Lokální funkce `pocet` počítá řádky tabulky dotazem SQL, `naplnVsechnyDruhy` vloží po jednom neodeslaném záznamu sedmi druhů (glykémie, dávka s vazbou na serverové jídlo, jídlo s položkou fronty, léčba hypa, tlak, HbA1c, váha) a jednu odeslanou glykémii, `davka` vloží dávku s daným klíčem, časem a stavem. `setUp` nastaví náhradní `SharedPreferences` s aktivním účtem 1 na serveru A, `ServerConfig.nastavProTest` a čerstvou paměťovou databázi; `tearDown` konfiguraci vrátí a databázi zavře. Konstanta `zdrojA` je zdroj „server A, účet 1“. Zaregistruje pět skupin: migraci schématu, export, import, karanténu a smazání účtu.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění náhradní úložiště, testovací konfiguraci serveru a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8cf36687519d5d5f"></a>
### `main.@group:1`

**ID:** `SYMBOL-8cf36687519d5d5f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:232–298`

```dart
group('O-6 — Drift v14 ⇒ v15 (karanténa = samostatná tabulka)', () {
```

**Účel:** Skupina migrace databáze ze schématu 14 na 15, kde přibyla samostatná tabulka karantény.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0709e6323d54066f"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-0709e6323d54066f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:233–293`

```dart
test('drift_migrace_v14_v15_karantena_bez_ztraty_dat_2026_10_27', () async {
```

**Účel:** Hlídá, že migrace na schéma 15 nepřijde o žádná data.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V dočasné složce založí souborovou databázi, naplní ji všemi druhy, zapamatuje si počty řádků osmi živých tabulek a stavy synchronizace dávek, tabulku karantény smaže a nastaví `user_version` 14. Po novém otevření je `user_version` i `schemaVersion` 15, počty a stavy živých tabulek jsou stejné a tabulka karantény existuje prázdná.

**Vedlejší účinky:** Soubor databáze v dočasné složce; `addTearDown` ho smaže.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-74400cdd93cc2bd0"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-74400cdd93cc2bd0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:295–297`

```dart
test('čerstvá DB má karanténu hned (onCreate)', () async {
```

**Účel:** Hlídá, že čerstvá databáze má tabulku karantény hned při vytvoření.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Počet řádků `kTabulkaKaranteny` je 0 (tabulka existuje).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8b668bedd68aec25"></a>
### `main.@group:2`

**ID:** `SYMBOL-8b668bedd68aec25` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:301–512`

```dart
group('§3.7 c1 — export (trvalá kopie, limit 1 MiB)', () {
```

**Účel:** Skupina exportu neodeslaných záznamů: trvalá kopie a limit velikosti souboru 1 MiB.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje pět testů a jeden widgetový test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e383cbb0d5a89381"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-e383cbb0d5a89381` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:302–324`

```dart
test('sběr: 7 druhů přenositelných, fotky a úpravy jen počtem (O-3 c)', () async {
```

**Účel:** Hlídá sběr neodeslaných záznamů a počty toho, co se nepřenáší.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní úložiště obsahuje jednu fotku jídla; k sedmi druhům přidá neodeslanou úpravu dávky, kterou server už zná. `seberNeodeslane` vrátí sedm záznamů všech druhů `kDruhyNeodeslanych`; fotky a úpravy jsou jen v počtu (po jedné) a položka fronty „založit jídlo“ přenášeného jídla se do nepřenesených operací nepočítá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-adebf2bd0334f9e8"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-adebf2bd0334f9e8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:326–343`

```dart
test('export_neodeslanych_overi_pocet_a_uvolni_zmenu_2026_10_27 — ' 'soubor nese verzi formátu, otisk zdroje a klíče', () async {
```

**Účel:** Hlídá obsah souboru exportu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `sestavExport` vrátí jeden soubor; JSON nese `format`, `verze`, otisk serveru (`otiskOriginu`) a otisk dvojice server a účet. `parsujBalik` z něj přečte klíče záznamů a `overTrvalouKopii` uzná zpětně přečtený stejný obsah.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f9079029ec8fd033"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-f9079029ec8fd033` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:345–363`

```dart
test('export_uvolni_zmenu_az_po_overeni_trvale_kopie_2026_10_27 — ' 'bez zpětného čtení / jiný obsah ⇒ NEověřeno', () async {
```

**Účel:** Hlídá, že bez ověřené trvalé kopie se změna serveru neuvolní.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `overTrvalouKopii` vrátí `false`, když nic nebylo přečteno zpět (zrušené sdílení), když je zpětně přečtená jen polovina souboru a když jde o jiný export se stejnými záznamy (jiné id exportu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-032e5598da40a248"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-032e5598da40a248` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:365–420`

```dart
test('export_nad_limit_rozdeli_nebo_odmitne_2026_10_27', () {
```

**Účel:** Hlídá rozdělení exportu nad limit a odmítnutí nepoužitelného souboru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Šedesát syntetických glykémií s limitem 3 000 bajtů rozdělí na víc částí; každá je pod limitem, nese pořadí a celkový počet částí a dohromady obsahují všechny klíče v původním pořadí. Jediný záznam větší než limit vyhodí `ExportNadLimit`; soubor nad `kLimitSouboruNeodeslanych` vyhodí `ChybaBaliku` ještě před čtením.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cb267849c1178aab"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-cb267849c1178aab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:422–501`

```dart
testWidgets('dialog: „Uvolnit" se objeví JEN po ověřené trvalé kopii', (tester) async {
```

**Účel:** Hlídá, že tlačítko „Uvolnit“ v dialogu exportu se objeví jen po ověřené trvalé kopii.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lokální funkce `otevri` vyčistí strom a otevře `ExportNeodeslanychDialog` s připraveným souborem, počtem přenositelných a třemi nepřenesenými fotkami. Tři průchody: zrušené uložení (počet fotek je vidět, „Uvolnit“ chybí), zpětně přečtený jiný obsah (chybí) a stejný obsah („Uvolnit“ je vidět a klepnutí zavolá uvolnění právě jednou).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-7a1615b3674a4a69"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-7a1615b3674a4a69` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:503–511`

```dart
test('uvolnění po exportu: mezitím přibylo ⇒ ⛔ smazat (stejnyPocet)', () async {
```

**Účel:** Hlídá, že když mezitím přibyl další záznam, uvolnění po exportu neprojde.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `stejnyPocet` je pravdivé pro tentýž počet a nepravdivé po přidání nové dávky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d254608014b5761e"></a>
### `main.@group:3`

**ID:** `SYMBOL-d254608014b5761e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:515–687`

```dart
group('§3.7 c2 — import (náhled, duplicity, idempotence)', () {
```

**Účel:** Skupina importu neodeslaných záznamů: náhled, duplicity a idempotence.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ac0c2e5cbfb05853"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-ac0c2e5cbfb05853` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:516–587`

```dart
test('import_neodeslanych_nahled_potvrzeni_bez_zdvojeni_2026_10_27 — ' 'tentýž soubor 2× ⇒ každý záznam jednou', () async {
```

**Účel:** Hlídá import na nový server bez zdvojení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Export sedmi druhů, smazání zdravotních dat a import na server B pod účet 2. Náhled hlásí sedm nových a cizí zdroj; po importu jsou všechny záznamy neodeslané pod účtem 2 s původním klíčem, léčba hypa čeká, fronta jídla má položku, vazba dávky na serverové jídlo starého serveru zmizela a množství i výživa jsou beze změny. Druhý import téhož souboru nic nevloží (sedm existujících) a každá tabulka druhu má jeden řádek.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e62f56e36ca0705b"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-e62f56e36ca0705b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:589–630`

```dart
test('import_duplicit_oznaci_moznou_duplicitu_2026_10_27 — dávka 4 U ' 'zadaná ručně o 2 min později s jiným klíčem', () async {
```

**Účel:** Hlídá označení možné duplicity.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V databázi je ručně zadaná dávka o 2 minuty pozdější s jiným klíčem, než má importovaná. Náhled najde jednu duplicitu a zdroj není cizí (stejný server i účet). Výchozí import ji vynechá; s `vynechatDuplicity: false` ji vloží.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1063b1a6d42e7ed1"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-1063b1a6d42e7ed1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:632–668`

```dart
test('import z budoucnosti / mimo rozsah ⇒ neplatný, ⛔ do DB', () async {
```

**Účel:** Hlídá odmítnutí záznamů z budoucnosti a mimo rozsah.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Glykémie o tři hodiny v budoucnosti a nereálně velká dávka jsou v náhledu neplatné; import nic nevloží a neplatné klíče nepovažuje za vyřízené.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-2cde9a80e4741190"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-2cde9a80e4741190` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:670–686`

```dart
test('poškozený / cizí soubor ⇒ ChybaBaliku (⛔ pád, ⛔ zápis)', () {
```

**Účel:** Hlídá poškozený a cizí soubor.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text, který není JSON, soubor jiného formátu a soubor neznámé verze vyhodí `ChybaBaliku`; u verze je kód chyby `version`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ff58069056fc4711"></a>
### `main.@group:4`

**ID:** `SYMBOL-ff58069056fc4711` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:690–884`

```dart
group('§3.7 c3 — karanténa „odeslat až na nový server"', () {
```

**Účel:** Skupina karantény „odeslat až na nový server“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 9 testů; celkem 9 případů.

**Postup:** Lokální funkce `doKaranteny` naplní všechny druhy a přesune je do karantény pro server B. Zaregistruje pět testů a čtyři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-029f5338cab5fdd7"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-029f5338cab5fdd7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:697–706`

```dart
test('presun do karantény: živé neodeslané 0, karanténa přežije wipe ' 'i úklid', () async {
```

**Účel:** Hlídá přesun do karantény a její odolnost vůči úklidu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Karanténa má sedm řádků, živé neodeslané nic neblokují a sběr je prázdný. Po `wipeAllHealthData` a `zahodNeodeslane` karanténa stále má sedm řádků.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-43518d064d569686"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-43518d064d569686` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:708–719`

```dart
test('odeslat_na_novy_server_bez_potvrzeni_nic_neodesle_2026_10_27 — ' 'karanténa není v živých tabulkách (sync ji nevidí)', () async {
```

**Účel:** Hlídá, že synchronizace karanténu nevidí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Žádná živá tabulka druhu nemá čekající záznam a fronta synchronizace je prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7be8bd2531085535"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-7be8bd2531085535` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:721–756`

```dart
testWidgets('odeslat_na_novy_server_bez_potvrzeni_nic_neodesle_2026_10_27 ' '— „Nepatří mně" ⇒ nic do živých, karanténa zůstává', (tester) async {
```

**Účel:** Hlídá odmítnutí přenosu karantény („Nepatří mně“).

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po přihlášení účtem 2 na serveru B otevře `nabidnoutPrenosKaranteny`; objeví se otázka a test klepne na „ne“. Živé dávky zůstanou prázdné, karanténa má sedm řádků a pro tento účet už přenést nejde (zbývá export nebo zahození).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-47725a74677e4362"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-47725a74677e4362` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:758–807`

```dart
testWidgets('přenos jen po náhledu a opsání MOJE (= kód importu)', (tester) async {
```

**Účel:** Hlídá, že přenos karantény proběhne až po náhledu a opsání slova MOJE.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po souhlasu se ukáže náhled; tlačítko importu je bez opsaného slova vypnuté. Po zadání „moje“ a klepnutí je jedna čekající dávka pod účtem 2 a karanténa je prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-9ce62c4aa27cca41"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-9ce62c4aa27cca41` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:809–827`

```dart
test('karantena_jiny_ucet_po_zmene_nic_neodesle_2026_10_27 — přenos ' 'nabídne jen PRVNÍ účet po změně serveru', () async {
```

**Účel:** Hlídá, že karanténu si zamluví jen první účet po změně serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po přiřazení účtu 2 a pak účtu 3 na serveru B lze přenést jen účtu 2; účtu 3 ani jinému serveru ne. Živé dávky zůstanou prázdné.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-89e505d775737751"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-89e505d775737751` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:829–846`

```dart
test('karantena_davka_mladsi_6h_varovani_na_karte_davky_2026_10_27 — ' 'pocetDavekVKaranteneMladsich (vstup pro kartu dávky, agent S)', () async {
```

**Účel:** Hlídá počet dávek v karanténě mladších než zadaná doba (vstup varování na kartě dávky).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dávky z doby před 2 a 8 hodinami přesune do karantény; `pocetDavekVKaranteneMladsich` vrátí 1 pro 6 hodin a 2 pro 12 hodin. Živá tabulka dávek je prázdná, karanténa ji nemění.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-407ef7209d512d84"></a>
### `main.@group:4.@testWidgets:3`

**ID:** `SYMBOL-407ef7209d512d84` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:848–869`

```dart
testWidgets('karantena_nezmizi_potichu_pruh_davky_2026_10_27', (tester) async {
```

**Účel:** Hlídá, že karanténa nezmizí potichu: pruh na obrazovce.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `KarantenaPruh` s karanténou ukazuje pruh, řádek o dávkách s větou, že IOB je nemusí obsahovat, a tlačítka uložit a zahodit.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-6b6e302a6b5597f7"></a>
### `main.@group:4.@testWidgets:4`

**ID:** `SYMBOL-6b6e302a6b5597f7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:871–877`

```dart
testWidgets('bez karantény se pruh neukáže', (tester) async {
```

**Účel:** Hlídá, že bez karantény se pruh neukáže.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nad prázdnou databází `KarantenaPruh` nic nevykreslí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-c35488fa84a54cf9"></a>
### `main.@group:4.@test:5`

**ID:** `SYMBOL-c35488fa84a54cf9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:879–883`

```dart
test('slovo MOJE', () {
```

**Účel:** Hlídá kontrolu opsaného slova MOJE.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `slovoMojeOpsano` odmítne prázdný text a „moj“ a přijme „ moje “ s mezerami.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-412a076e9a3eea71"></a>
### `main.@group:5`

**ID:** `SYMBOL-412a076e9a3eea71` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:887–962`

```dart
group('O-3 (d) — smazání účtu s karanténou', () {
```

**Účel:** Skupina smazání účtu s karanténou.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ef002ccb892f6a63"></a>
### `main.@group:5.@testWidgets:1`

**ID:** `SYMBOL-ef002ccb892f6a63` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:888–935`

```dart
testWidgets('smazani_uctu_s_karantenou_nabidne_export_2026_10_27', (tester) async {
```

**Účel:** Hlídá nabídku exportu karantény před smazáním účtu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S jednou dávkou v karanténě `nabidnoutExportKarantenyPredSmazanim` ukáže dialog s tlačítkem exportu; po „pokračovat“ vrátí `true` a karanténa má stále jeden řádek (nezmizela potichu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-92ce64a9fdad9fbe"></a>
### `main.@group:5.@testWidgets:2`

**ID:** `SYMBOL-92ce64a9fdad9fbe` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_prenos_2026_10_27_test.dart:937–961`

```dart
testWidgets('prázdná karanténa ⇒ smazání účtu beze změny (bez dialogu)', (tester) async {
```

**Účel:** Hlídá smazání účtu s prázdnou karanténou.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dialog se neukáže a funkce vrátí `true`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart`

Soubor má 427 řádků (SHA-256 obsahu v LF `49082e3958013276a6c8b7a74fd2160d52b505911b75d168158178b32722ceee`). Přidal ho commit `e3a717d7d` (26. 10. 2026). Commit `700456a50` (19. 11. 2026) nahradil smyšlené e-mailové adresy v testech adresami na vyhrazené doméně `example.com`; tvrzení testů se nezměnila. Vznikl spolu s pojistkou neodeslaných záznamů při změně serveru nebo účtu a s identitou účtu „server + id“. Konstanty `_serverA` a `_serverB` jsou syntetické adresy dvou serverů na vyhrazené doméně `.example`. Definic: 24. Testy celkem: 15 případů.

**Platnost:** Testový kód repozitáře od `e3a717d7d` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-9ccef9bab79c4aad"></a>
### `_MockAuthApi`

**ID:** `SYMBOL-9ccef9bab79c4aad` · **Druh:** třída · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:43–43`

```dart
class _MockAuthApi extends Mock implements AuthApi {}
```

**Účel:** Náhrada klienta přihlašovacího API (`AuthApi`) pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy přihlášení.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-0cb801309a694df8"></a>
### `_MockAuthStorage`

**ID:** `SYMBOL-0cb801309a694df8` · **Druh:** třída · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:45–45`

```dart
class _MockAuthStorage extends Mock implements AuthStorage {}
```

**Účel:** Náhrada úložiště tokenů (`AuthStorage`) pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy přihlášení.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-46ef230d9dfe61d5"></a>
### `_MockCookieJar`

**ID:** `SYMBOL-46ef230d9dfe61d5` · **Druh:** třída · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:47–47`

```dart
class _MockCookieJar extends Mock implements PersistCookieJar {}
```

**Účel:** Náhrada úložiště cookies (`PersistCookieJar`) pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-fbd8ac369e169201"></a>
### `_jwt`

**ID:** `SYMBOL-fbd8ac369e169201` · **Druh:** funkce · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:50–54`

```dart
String _jwt(int sub) {
```

**Účel:** Sestaví syntetický token JWT s nárokem `sub`.

**Vstupy:** `sub` (`int`, id uživatele).

**Výstup:** Řetězec tří částí v base64url bez výplně; podpis je pevný text, aplikace ho neověřuje a čte jen id.

**Postup:** Lokální funkce `b64` zakóduje mapu jako JSON v base64url a odstraní `=`; hlavička nese `HS256`, tělo `sub` jako řetězec.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Náhradní odpovědi `login` a `refresh`.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-ada941788531c4ad"></a>
### `main`

**ID:** `SYMBOL-ada941788531c4ad` · **Druh:** funkce · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:59–427`

```dart
void main() {
```

**Účel:** Registrační kořen testů pojistky neodeslaných záznamů a identity účtu „server + id“ z 26. 10. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 15 případů.

**Postup:** Lokální funkce `jidlo` vloží jídlo s daným stavem synchronizace, `pocetJidel` spočítá řádky `meal_events` a `pripravUcet` nastaví náhradní `SharedPreferences` s uloženým id účtu (a případně serverem), načte `AccountScope` a sestaví `AuthRepositoryImpl` s náhradami. `setUp` vyprázdní náhradní bezpečné úložiště, otevře paměťovou databázi, připraví náhrady (uložení tokenu, smazání, cookies) a nastaví server A; `setUpAll` registruje záložní hodnoty pro mocktail; `tearDown` vrátí konfiguraci a zavře databázi. Zaregistruje čtyři skupiny: počty neodeslaných, přihlášení jiného účtu nebo serveru, změnu serveru a dialog odhlášení. Úvodní komentář popisuje dřívější stav: přihlášení uložilo token nového účtu dřív, než poznalo jiný účet, a neodeslaná data předchozího účtu potichu smazalo; identita byla jen id z tokenu.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění náhradní úložiště, konfiguraci serveru a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1cd5f72ea6530b68"></a>
### `main.@group:1`

**ID:** `SYMBOL-1cd5f72ea6530b68` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:135–171`

```dart
group('O-3 — pocetNeodeslanych: všechny zdroje', () {
```

**Účel:** Skupina `pocetNeodeslanych`: všechny zdroje neodeslaných dat.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0bf53d5661348443"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-0bf53d5661348443` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:136–156`

```dart
test('pocet_neodeslanych_vsechny_zdroje_2026_10_27 — fotka ve frontě ' 'blokuje, telemetrie zvlášť a neblokuje', () async {
```

**Účel:** Hlídá, že počet neodeslaných zahrne jídla, frontu i fotky a telemetrii vede zvlášť.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S jednou fotkou jídla v náhradním úložišti, jedním čekajícím a jedním odeslaným jídlem a položkou fronty `insulin_link` je jedno jídlo podle druhu, jedna položka fronty, jedna fotka, telemetrie 0 a blokujících 3; `blokuje` je pravdivé a český popis obsahuje „1 fotka“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-03e3df4c2421e414"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-03e3df4c2421e414` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:158–170`

```dart
test('telemetrie sama nic neblokuje (O-3 b)', () async {
```

**Účel:** Hlídá, že čekající telemetrie sama nic neblokuje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jeden čekající řádek `app_event_logs` dá telemetrii 1 a `blokuje` nepravdivé.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a400cedcbdc10194"></a>
### `main.@group:2`

**ID:** `SYMBOL-a400cedcbdc10194` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:173–279`

```dart
group('O-1 / Q3 + d — přihlášení jiného účtu nebo serveru', () {
```

**Účel:** Skupina přihlášení jiného účtu nebo serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c9b60bcd722cc8c5"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-c9b60bcd722cc8c5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:174–197`

```dart
test('odmitnuti_jiny_ucet_token_neulozen_nic_neodeslano_2026_10_27', () async {
```

**Účel:** Hlídá odmítnutí přihlášení jiného účtu na stejném serveru, dokud leží neodeslané záznamy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S neodeslaným jídlem účtu 1 vrátí náhradní přihlášení token účtu 2. `login` vyhodí `NeodeslaneZaznamyException` s `jinyServer` nepravdivým, token se neuloží (ani pro pozadí), jídlo zůstane, počet neodeslaných se nezmění a uložený účet je dál 1.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ec54d0d8303da0b1"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-ec54d0d8303da0b1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:199–209`

```dart
test('neodeslany_zaznam_prepnuti_uctu_stejny_server_odmitnuto_2026_10_27 ' '— ani obnova (auto-login) token cizího účtu neuloží', () async {
```

**Účel:** Hlídá, že ani automatická obnova přihlášení neuloží token cizího účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova vrátí token účtu 2; `tryAutoLogin` vrátí `false`, token se neuloží a jídlo zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-91edeb8e31158c36"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-91edeb8e31158c36` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:211–229`

```dart
test('stejné id, JINÝ server + neodeslané ⇒ odmítnuto (jinyServer)', () async {
```

**Účel:** Hlídá odmítnutí stejného id na jiném serveru s neodeslanými záznamy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po přepnutí konfigurace na server B s tokenem účtu 1 vyhodí `login` výjimku s `jinyServer` pravdivým a `puvodniServer` rovným serveru A; token se neuloží a jídlo zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0eb3a8c24a37f0ba"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-0eb3a8c24a37f0ba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:231–248`

```dart
test('zmena_serveru_stejne_id_smaze_data_2026_10_27 (audit B4) — ' 'bez neodeslaných ⇒ úklid jako čerstvý telefon', () async {
```

**Účel:** Hlídá, že změna serveru při stejném id bez neodeslaných záznamů uklidí data jako na čerstvém telefonu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S jedním odeslaným jídlem a přihlášením na server B se jídla smažou a klíč účtu pro pozadí i uložený server jsou nově „server B | 1“ a server B.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c3dd1094e0ddeae8"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-c3dd1094e0ddeae8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:250–264`

```dart
test('aktualizace_z_1_36_bez_wipu_2026_10_27 (Q2) — chybí uložený server ' '⇒ stejný účet, data zůstanou', () async {
```

**Účel:** Hlídá aktualizaci ze starší verze bez uloženého serveru: stejný účet, data zůstanou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez uloženého serveru a s přihlášením stejného id zůstanou obě jídla (odeslané i čekající), token se uloží jednou a klíč účtu je „server A | 1“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1c462ceb309a9f41"></a>
### `main.@group:2.@test:6`

**ID:** `SYMBOL-1c462ceb309a9f41` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:266–278`

```dart
test('jePrepnutiUctu — čistá pravidla identity server + id', () {
```

**Účel:** Hlídá čistá pravidla identity účtu (server + id) ve funkci `jePrepnutiUctu`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lokální zkratka `f` předá čtyři hodnoty. Bez uloženého účtu (první běh), se stejným id i serverem a se stejným id bez uloženého serveru (před migrací) nejde o přepnutí; jiné id nebo jiný server přepnutí je.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7429eb4f14adc94c"></a>
### `main.@group:3`

**ID:** `SYMBOL-7429eb4f14adc94c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:281–368`

```dart
group('§3.7 — změna serveru a zahození', () {
```

**Účel:** Skupina změny serveru a zahození neodeslaných.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-289ecc3a2261dd5f"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-289ecc3a2261dd5f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:282–305`

```dart
test('neodeslany_zaznam_zmena_serveru_odmitnuta_nic_nesmazano_2026_10_27', () async {
```

**Účel:** Hlídá, že změna serveru s neodeslanými záznamy se odmítne dřív, než aplikace jde na síť.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `zmenServer` na server B vrátí stav `neodeslane` s jedním jídlem; ověřovací funkce se nezavolá, uložený i aktivní server zůstane A a jídlo v databázi zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-28cee70b3d6d63f9"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-28cee70b3d6d63f9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:307–320`

```dart
test('bez neodeslaných: ověření ⇒ uložení + zrcadlo izolátu', () async {
```

**Účel:** Hlídá změnu serveru bez neodeslaných.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa s koncovým lomítkem projde ověřením; stav je `ok`, adresa pro pozadí je server B bez lomítka a klíč účtu „server B |“ bez id.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-942aafc594c06d6d"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-942aafc594c06d6d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:322–336`

```dart
test('na adrese neběží GlucoBite ⇒ nic se neuloží', () async {
```

**Účel:** Hlídá, že na adrese, kde neběží GlucoBite, se nic neuloží.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ověření vrátí `neniGlucoBite`; stav změny je týž a uložený server zůstane prázdný.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d943a68d62a60880"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-d943a68d62a60880` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:338–352`

```dart
test('zahodit_neodeslane_jen_po_opsani_slova_2026_10_27', () async {
```

**Účel:** Hlídá zahození neodeslaných jen po opsání slova „zahodit“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `slovoZahoditOpsano` odmítne prázdný text a „zahod“ a přijme „ zahodit “. `zahodNeodeslane` s jednou fotkou a jedním čekajícím jídlem zahodí dvě blokující položky; odeslané jídlo zůstane a nic dalšího neblokuje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-378f00443aa13ee2"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-378f00443aa13ee2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:354–367`

```dart
test('VV-B11: registrace podle serveru, starší server jako dřív', () {
```

**Účel:** Hlídá zobrazení registrace podle serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ukazatRegistraci` se zapnutým příznakem buildu a serverem, který o registraci nic neřekl (starší server), vrátí `true`; server s vypnutou registrací nebo vypnutý příznak buildu dá `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-dd3f018ea8032dea"></a>
### `main.@group:4`

**ID:** `SYMBOL-dd3f018ea8032dea` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:370–426`

```dart
group('§3.7 (a) — dialog odhlášení', () {
```

**Účel:** Skupina dialogu odhlášení s neodeslanými záznamy.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8a6eb953931c4e03"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-8a6eb953931c4e03` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:371–409`

```dart
testWidgets('odhlaseni_s_neodeslanymi_nabidne_odeslani_2026_10_27', (tester) async {
```

**Účel:** Hlídá, že dialog odhlášení s neodeslanými nabídne nejdřív odeslání.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `LogoutConfirmDialog` se dvěma jídly ukazuje blok neodeslaných a text „2 jídla“. Klepnutí na „nejdřív odeslat“ zavolá odeslání jednou; potom je vidět zpráva o odeslání a blok neodeslaných zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-1af5b7dd1f638dc1"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-1af5b7dd1f638dc1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/neodeslane_zaznamy_zmena_serveru_2026_10_27_test.dart:411–425`

```dart
testWidgets('bez neodeslaných vypadá dialog jako dřív', (tester) async {
```

**Účel:** Hlídá, že bez neodeslaných vypadá dialog odhlášení jako dřív.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Blok neodeslaných ani tlačítko „nejdřív odeslat“ nejsou ve stromu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/data/r8_c5_upravena_neodeslana_rucni_prenos_2026_11_06_test.dart`

Soubor má 82 řádků (SHA-256 obsahu v LF `374bf7f59ec3aaa9c6a4d802d281cd5b5ac01c3dd809308cef42ec29c626174e`). Přidal ho commit `79406ec7a` (5. 11. 2026). Vznikl spolu s přenosem upravené neodeslané ruční glykémie. Definic: 3. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `79406ec7a` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-6d1f1f16f4eaa53b"></a>
### `main`

**ID:** `SYMBOL-6d1f1f16f4eaa53b` · **Druh:** funkce · **Zdroj:** `mobile/test/data/r8_c5_upravena_neodeslana_rucni_prenos_2026_11_06_test.dart:19–82`

```dart
void main() {
```

**Účel:** Registrační kořen testů přenosu upravené neodeslané ruční glykémie z 5. 11. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** `setUp` vyprázdní náhradní `SharedPreferences` a otevře paměťovou databázi, `tearDown` ji zavře. Zaregistruje dva testy. Úvodní komentář uvádí, že sběr dřív bral jen stav `pending`, takže upravená neodeslaná hodnota v exportu chyběla a jen blokovala přepnutí účtu.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění náhradní úložiště a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3b95df710571515f"></a>
### `main.@test:1`

**ID:** `SYMBOL-3b95df710571515f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/r8_c5_upravena_neodeslana_rucni_prenos_2026_11_06_test.dart:34–60`

```dart
test('upravená neodeslaná ruční glykémie se přenese s aktuální hodnotou', () async {
```

**Účel:** Hlídá, že ruční glykémie upravená před odesláním se přenese s aktuální hodnotou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vloží ruční glykémii a upraví ji přes `glucoseReadingDao.upravitRucni`. `seberNeodeslane` vrátí právě jednu glykémii se stejným klíčem a s upravenou hodnotou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0448ee706c56019b"></a>
### `main.@test:2`

**ID:** `SYMBOL-0448ee706c56019b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/r8_c5_upravena_neodeslana_rucni_prenos_2026_11_06_test.dart:62–81`

```dart
test('smazaná neodeslaná ruční se dál NEpřenáší', () async {
```

**Účel:** Hlídá, že smazaná neodeslaná ruční glykémie se nepřenáší.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam s `isDeleted` ve sběru není.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/remote/garmin_pair_api_client_test.dart`

Soubor má 323 řádků (SHA-256 obsahu v LF `1f277999f4dfa37162760c62af69d35540d5c5b144968ac2916595c3257f5cef`). Přidal ho commit `c103cb56a` (27. 8. 2026) a naposledy ho změnil `c66a8438e` (30. 9. 2026). Vznikl spolu s párováním hodinek obráceným směrem (kód ukazují hodinky). Konstanty `_lookupPath` a `_confirmPath` jsou cesty vyhledání a potvrzení párování. Definic: 26. Testy celkem: 18 případů.

**Platnost:** Testový kód repozitáře od `c103cb56a` (27. 8. 2026), naposledy změněný v `c66a8438e` (30. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-da2737cded712d9b"></a>
### `MockDio`

**ID:** `SYMBOL-da2737cded712d9b` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:20–20`

```dart
class MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada HTTP klienta `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupiny `lookupPairCode` a `confirmPairCode`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-bc3c29e8ed20f5e1"></a>
### `main`

**ID:** `SYMBOL-bc3c29e8ed20f5e1` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:25–323`

```dart
void main() {
```

**Účel:** Registrační kořen testů klienta párování hodinek Garmin (kód z hodinek, vyhledání a potvrzení párování).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 skupin a 1 test; celkem 18 případů.

**Postup:** Konstanty `_lookupPath` a `_confirmPath` jsou cesty `/api/v1/garmin-ciq/pair-lookup` a `/pair-confirm`. Zaregistruje skupiny abecedy kódu, očištění a formátu kódu, názvu modelu, vyhledání a potvrzení a jeden samostatný test názvu zařízení. Úvodní komentář uvádí smlouvu se serverem: abeceda kódu se nesmí rozejít se serverovou, kód se posílá očištěný, `pairing_id` se přenáší beze změny a neznámý model zůstává syrový.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-495eefd9bdf38175"></a>
### `main.@group:1`

**ID:** `SYMBOL-495eefd9bdf38175` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:28–44`

```dart
group('abeceda kódu', () {
```

**Účel:** Skupina abecedy párovacího kódu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6c03909e320706e6"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-6c03909e320706e6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:29–35`

```dart
test('sedí na serverovou CODE_ALPHABET', () {
```

**Účel:** Hlídá shodu abecedy kódu se serverovou `CODE_ALPHABET`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `kGarminPairAlphabet` je přesně daný řetězec 31 znaků a `kGarminPairCodeLength` je 8.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-613e2c5b970468f9"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-613e2c5b970468f9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:37–43`

```dart
test('neobsahuje ANI JEDEN znak z matoucích dvojic', () {
```

**Účel:** Hlídá, že abeceda nemá znaky z matoucích dvojic.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `0`, `O`, `1`, `I`, `L` ověří, že v abecedě nejsou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-152d2b28e0efc7a5"></a>
### `main.@group:2`

**ID:** `SYMBOL-152d2b28e0efc7a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:46–70`

```dart
group('sanitizeGarminPairCode', () {
```

**Účel:** Skupina `sanitizeGarminPairCode`: očištění opsaného kódu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f60648bb6d8fed39"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-f60648bb6d8fed39` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:47–51`

```dart
test('velká písmena, bez pomlček a mezer', () {
```

**Účel:** Hlídá převod na velká písmena a odstranění pomlček a mezer.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Malá písmena s pomlčkou, kód s mezerou i s okrajovými mezerami dají stejný osmiznakový kód.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8cc376188ce1ca40"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-8cc376188ce1ca40` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:53–59`

```dart
test('znaky mimo abecedu vypadnou', () {
```

**Účel:** Hlídá, že znaky mimo abecedu vypadnou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Matoucí znaky, interpunkce i písmena s diakritikou z kódu zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5543f127e6ebfeb5"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-5543f127e6ebfeb5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:61–64`

```dart
test('nikdy nevrátí víc než osm znaků', () {
```

**Účel:** Hlídá, že výsledek nemá víc než osm znaků.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dvanáct platných znaků zkrátí na prvních osm.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0c119d2e4c3ee351"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-0c119d2e4c3ee351` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:66–69`

```dart
test('prázdný vstup projde bez pádu', () {
```

**Účel:** Hlídá prázdný vstup.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdný řetězec i samé pomlčky vrátí prázdný řetězec bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5aa2d41d9aa5adb2"></a>
### `main.@group:3`

**ID:** `SYMBOL-5aa2d41d9aa5adb2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:72–80`

```dart
group('formatGarminPairCode', () {
```

**Účel:** Skupina `formatGarminPairCode`: zobrazení kódu s pomlčkou.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-45841456949a18f4"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-45841456949a18f4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:73–79`

```dart
test('vloží pomlčku až od pátého znaku', () {
```

**Účel:** Hlídá, že pomlčka se vloží až od pátého znaku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čtyři znaky zůstanou bez pomlčky, pět a osm znaků dostanou pomlčku za čtvrtým. Komentář uvádí, že pomlčka hned po čtvrtém znaku by se přetahovala s mazáním.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8801bd25c4b192e7"></a>
### `main.@group:4`

**ID:** `SYMBOL-8801bd25c4b192e7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:84–104`

```dart
group('garminModelLabel', () {
```

**Účel:** Skupina `garminModelLabel`: čitelný název modelu hodinek.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-08946c1b73944411"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-08946c1b73944411` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:85–89`

```dart
test('známé Connect IQ product id → marketingový název', () {
```

**Účel:** Hlídá převod známého id produktu Connect IQ na obchodní název.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `venusq2` (i velkými písmeny) dá „Venu Sq 2“ a `fenix8` dá „fēnix 8“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3b0ff758ef53384a"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-3b0ff758ef53384a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:91–98`

```dart
test('neznámý model zůstane SYROVÝ', () {
```

**Účel:** Hlídá, že neznámý model zůstane syrový.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Neznámé číslo dílu i text `unknown` se vrátí beze změny; nikdy nevznikne „neznámé zařízení“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-87c6bb04a123848b"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-87c6bb04a123848b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:100–103`

```dart
test('chybějící model → null (volající to musí ošetřit)', () {
```

**Účel:** Hlídá chybějící model.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `null` a samé mezery vrátí `null`; ošetření je na volajícím.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0ca8debee2365a85"></a>
### `main.@test:1`

**ID:** `SYMBOL-0ca8debee2365a85` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:106–118`

```dart
test('GarminDevice.title používá stejnou mapu názvů jako dialog', () {
```

**Účel:** Hlídá, že `GarminDevice.title` používá stejnou mapu názvů jako dialog párování.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zařízení s modelem `venusq2` má titulek „Garmin Venu Sq 2“, zařízení bez modelu „Hodinky Garmin“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-427810c4d7a2020b"></a>
### `main.@group:5`

**ID:** `SYMBOL-427810c4d7a2020b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:122–234`

```dart
group('lookupPairCode', () {
```

**Účel:** Skupina `lookupPairCode`: vyhledání párování podle kódu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Lokální funkce `ok` sestaví odpověď 200 s daným tělem; `setUp` vytvoří náhradní `Dio` a klienta. Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace; `setUp` vytvoří náhrady.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9b81e62ad5aa8f0b"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-9b81e62ad5aa8f0b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:138–170`

```dart
test('jde na /pair-lookup a posílá OČIŠTĚNÝ osmiznakový kód', () async {
```

**Účel:** Hlídá cestu a očištěný kód požadavku vyhledání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní odpověď nese model, platnost a `pairing_id`. Z opsaného kódu s pomlčkou a malými písmeny klient vrátí model, čitelný název, platnost i `pairing_id` a na cestu vyhledání pošle jen `{code: …}` s očištěným osmiznakovým kódem (zachycený argument `data`).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-65b4a50ba976ee58"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-65b4a50ba976ee58` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:172–185`

```dart
test('chybějící device_model → null, ne prázdný řetězec', () async {
```

**Účel:** Hlídá, že chybějící model je `null`, ne prázdný řetězec.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď s `device_model: null` dá `deviceModel` i `modelLabel` `null`; komentář uvádí, že `null` je pro obrazovku signál k varování.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-059be8a47990de39"></a>
### `main.@group:5.@test:3`

**ID:** `SYMBOL-059be8a47990de39` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:187–201`

```dart
test('prázdné tělo odpovědi neshodí klienta', () async {
```

**Účel:** Hlídá prázdné tělo odpovědi vyhledání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo `null` dá model `null`, prázdné `pairingId` a platnost 0 bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ee8410db4d6d4c08"></a>
### `main.@group:5.@test:4`

**ID:** `SYMBOL-ee8410db4d6d4c08` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:203–233`

```dart
test('400 invalid_code propadne volajícímu jako DioException', () async {
```

**Účel:** Hlídá, že chyba 400 `invalid_code` propadne volajícímu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní `post` vyhodí `DioException` se stavem 400; klient ji nepřekládá a volající dostane `DioException` se stavem 400.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6a5d362664e84209"></a>
### `main.@group:6`

**ID:** `SYMBOL-6a5d362664e84209` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:238–322`

```dart
group('confirmPairCode', () {
```

**Účel:** Skupina `confirmPairCode`: potvrzení párování.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Lokální funkce `ok` a `setUp` jako u vyhledání. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace; `setUp` vytvoří náhrady.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8c872ed5ac335034"></a>
### `main.@group:6.@test:1`

**ID:** `SYMBOL-8c872ed5ac335034` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:254–277`

```dart
test('jde na /pair-confirm a přenáší pairing_id BEZE ZMĚNY', () async {
```

**Účel:** Hlídá cestu potvrzení a přenos `pairing_id` beze změny.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Klient vrátí model a název a na cestu potvrzení pošle očištěný kód a `pairing_id` přesně v podobě z vyhledání (včetně znaků s diakritikou).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-89136c3cc5474f00"></a>
### `main.@group:6.@test:2`

**ID:** `SYMBOL-89136c3cc5474f00` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:279–290`

```dart
test('prázdné tělo odpovědi neshodí klienta', () async {
```

**Účel:** Hlídá prázdné tělo odpovědi potvrzení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Model i název jsou `null` bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f5960b9d5eb063f6"></a>
### `main.@group:6.@test:3`

**ID:** `SYMBOL-f5960b9d5eb063f6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/garmin_pair_api_client_test.dart:292–321`

```dart
test('400 (vypršelo mezi lookupem a confirmem) propadne volajícímu', () async {
```

**Účel:** Hlídá, že chyba 400 mezi vyhledáním a potvrzením propadne volajícímu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Volající dostane `DioException` se stavem 400.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart`

Soubor má 223 řádků (SHA-256 obsahu v LF `6a06cd26c66074bf16391494060e3dbcfea334d690dffdc4fb15662c1d6c0316`). Přidal ho commit `429de4b11` (14. 9. 2026) a naposledy ho změnil `d73b404c2` (14. 9. 2026). Vznikl spolu s rozlišením dočasné chyby sítě a odmítnutí serverem při obnově přihlášení v `AuthInterceptor`. Definic: 23. Testy celkem: 13 případů.

**Platnost:** Testový kód repozitáře od `429de4b11` (14. 9. 2026), naposledy změněný v `d73b404c2` (14. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-ff1a11b28bbe9f9a"></a>
### `_MockAuthStorage`

**ID:** `SYMBOL-ff1a11b28bbe9f9a` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:37–37`

```dart
class _MockAuthStorage extends Mock implements AuthStorage {}
```

**Účel:** Náhrada úložiště tokenů (`AuthStorage`) pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-1e8bdea8b3acf8ae"></a>
### `_Odhlaseni`

**ID:** `SYMBOL-1e8bdea8b3acf8ae` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:40–43`

```dart
class _Odhlaseni {
```

**Účel:** Počítadlo požadavků na vynucené odhlášení.

**Vstupy:** Pole `pocet` (začíná na 0).

**Výstup:** Třída s metodou `zavolej`.

**Postup:** Předává se interceptoru jako `onLogout`.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `spust` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-624f2b0a6f50e111"></a>
### `_Odhlaseni.zavolej`

**ID:** `SYMBOL-624f2b0a6f50e111` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:42–42`

```dart
Future<void> zavolej() async => pocet++;
```

**Účel:** Zaznamená jedno vynucené odhlášení.

**Vstupy:** Žádné.

**Výstup:** `Future<void>`.

**Postup:** Zvýší `pocet`.

**Vedlejší účinky:** Změna pole `pocet`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor` při odhlášení.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-44a04f23a76ff2c9"></a>
### `_Handler`

**ID:** `SYMBOL-44a04f23a76ff2c9` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:47–56`

```dart
class _Handler extends ErrorInterceptorHandler {
```

**Účel:** Minimální obsluha chyby interceptoru.

**Vstupy:** Pole `nextZavolan` a `resolveZavolan`.

**Výstup:** Podtřída `ErrorInterceptorHandler`.

**Postup:** Zaznamená, zda chyba propadla volajícímu (`next`), nebo se požadavek povedlo zopakovat (`resolve`).

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `spust`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-27142c2608997dbb"></a>
### `_Handler.next`

**ID:** `SYMBOL-27142c2608997dbb` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:52–52`

```dart
void next(DioException err) => nextZavolan = true;
```

**Účel:** Zaznamená propuštění chyby volajícímu.

**Vstupy:** `err` (`DioException`).

**Výstup:** void.

**Postup:** Nastaví `nextZavolan`.

**Vedlejší účinky:** Změna pole.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor.onError`.

**Čas a souběh:** Synchronní.

<a id="symbol-4bdfc4f8500ede64"></a>
### `_Handler.resolve`

**ID:** `SYMBOL-4bdfc4f8500ede64` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:55–55`

```dart
void resolve(Response<dynamic> response) => resolveZavolan = true;
```

**Účel:** Zaznamená úspěšné zopakování požadavku.

**Vstupy:** `response`.

**Výstup:** void.

**Postup:** Nastaví `resolveZavolan`.

**Vedlejší účinky:** Změna pole.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor.onError`.

**Čas a souběh:** Synchronní.

<a id="symbol-ce72e5ad507c4778"></a>
### `_chyba401`

**ID:** `SYMBOL-ce72e5ad507c4778` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:58–65`

```dart
DioException _chyba401() => DioException(requestOptions: RequestOptions(path: '/api/v1/profile'), response: Response<dynamic>(requestOptions: RequestOptions(path: '/api/v1/profile'), statusCode: 401),
```

**Účel:** Sestaví chybu 401 běžného požadavku na profil.

**Vstupy:** Žádné.

**Výstup:** `DioException` typu `badResponse` se stavem 401.

**Postup:** Požadavek i odpověď na cestu `/api/v1/profile`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `spust`.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-cfe3c5f573a6d95e"></a>
### `_sit`

**ID:** `SYMBOL-cfe3c5f573a6d95e` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:67–70`

```dart
DioException _sit(DioExceptionType typ) => DioException(requestOptions: RequestOptions(path: '/api/v1/auth/refresh'), type: typ);
```

**Účel:** Sestaví síťovou chybu obnovy přihlášení.

**Vstupy:** `typ` (`DioExceptionType`).

**Výstup:** `DioException` bez odpovědi na cestě obnovy.

**Postup:** Jen typ chyby, žádná odpověď serveru.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy dočasných chyb a pojistek.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-dedeb0446f30d85d"></a>
### `_odpoved`

**ID:** `SYMBOL-dedeb0446f30d85d` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:72–79`

```dart
DioException _odpoved(int kod) => DioException(requestOptions: RequestOptions(path: '/api/v1/auth/refresh'), response: Response<dynamic>(requestOptions: RequestOptions(path: '/api/v1/auth/refresh'), statusCode: kod),
```

**Účel:** Sestaví odpověď serveru s daným stavem na obnovu přihlášení.

**Vstupy:** `kod` (stavový kód HTTP).

**Výstup:** `DioException` typu `badResponse`.

**Postup:** Odpověď na cestě `/api/v1/auth/refresh` s daným stavem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy chyb serveru a odmítnutí.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-346cbcc0a7ff55d7"></a>
### `main`

**ID:** `SYMBOL-346cbcc0a7ff55d7` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:81–223`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že dočasná chyba sítě při obnově přihlášení neodhlásí uživatele (14. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 13 případů.

**Postup:** `setUp` vytvoří náhradní úložiště, které má token (aby interceptor obnovu opravdu spustil) a umí uložit nový, a počítadlo odhlášení. Lokální funkce `spust` sestaví `AuthInterceptor` s danou obnovou a počítadlem, předá mu chybu 401 a vrátí obsluhu. Zaregistruje čtyři skupiny. Úvodní komentář vysvětluje, že vynucené odhlášení v aplikaci zastaví i sběr dat a vyhodnocování alarmů na pozadí, a proto se nejistá chyba bere jako dočasná; test hlídá jen rozhodnutí „odhlásit / neodhlásit“, nativní služby nespouští.

**Vedlejší účinky:** Registrace; `setUp` připraví náhrady.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-2362aaac2b17fc11"></a>
### `main.@group:1`

**ID:** `SYMBOL-2362aaac2b17fc11` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:105–147`

```dart
group('⛔ DOČASNÁ chyba NESMÍ odhlásit', () {
```

**Účel:** Skupina „dočasná chyba nesmí odhlásit“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 8 případů.

**Postup:** V cyklu přes pět typů síťové chyby zaregistruje test a k tomu tři samostatné testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0d42f3aa3f070b17"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-0d42f3aa3f070b17` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:113–125`

```dart
test('🔴 $typ ⇒ žádné odhlášení', () async {
```

**Účel:** Hlídá, že síťová chyba obnovy neodhlásí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova vyhodí síťovou chybu daného typu (chyba spojení, vypršení spojení, příjmu, odeslání, neznámá). Odhlášení se nezavolá a chyba propadne volajícímu. Registruje se v cyklu (5 případů).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ede45ac82ea7bbee"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-ede45ac82ea7bbee` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:128–133`

```dart
test('🔴 server 500 na obnově ⇒ žádné odhlášení', () async {
```

**Účel:** Hlídá, že chyba serveru 500 na obnově neodhlásí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odhlášení 0 a chyba propadne volajícímu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-71bd9d761c070f70"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-71bd9d761c070f70` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:135–139`

```dart
test('🔴 429 (rate limit) ⇒ žádné odhlášení', () async {
```

**Účel:** Hlídá, že omezení provozu 429 neodhlásí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odhlášení 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-25373ca6b8baa7ac"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-25373ca6b8baa7ac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:141–146`

```dart
test('⭐ neznámá výjimka (⛔ ne od Dia) ⇒ taky žádné odhlášení', () async {
```

**Účel:** Hlídá, že neznámá výjimka mimo `Dio` neodhlásí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova vyhodí `StateError`; odhlášení 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-975a3d478873486f"></a>
### `main.@group:2`

**ID:** `SYMBOL-975a3d478873486f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:149–171`

```dart
group('✅ PROKAZATELNÉ odmítnutí odhlásit MÁ', () {
```

**Účel:** Skupina „prokazatelné odmítnutí odhlásit má“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4cec96a5a28ee081"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-4cec96a5a28ee081` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:150–165`

```dart
test('✅ 401 na obnově (2× po sobě) ⇒ odhlášení', () async {
```

**Účel:** Hlídá odhlášení po dvou odpovědích 401 na obnovu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova se zkusí dvakrát a obě vrátí 401; odhlášení proběhne právě jednou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-35766b31324cfb3f"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-35766b31324cfb3f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:167–170`

```dart
test('✅ 403 na obnově ⇒ odhlášení', () async {
```

**Účel:** Hlídá odhlášení po odpovědi 403 na obnovu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odhlášení proběhne jednou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-afef12b2858af7f4"></a>
### `main.@group:3`

**ID:** `SYMBOL-afef12b2858af7f4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:173–188`

```dart
group('🪤 selhání ZOPAKOVANÉHO požadavku ⛔ není selhání obnovy', () {
```

**Účel:** Skupina „selhání zopakovaného požadavku není selhání obnovy“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d7540c7a8cf3da15"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-d7540c7a8cf3da15` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:174–187`

```dart
test('obnova projde, retry spadne na síti ⇒ žádné odhlášení', () async {
```

**Účel:** Hlídá, že když obnova projde a jen zopakovaný požadavek spadne, uživatel se neodhlásí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova vrátí nový token; ten se uloží právě jednou, odhlášení se nezavolá a chyba propadne volajícímu. Zopakování jde přes vlastní `Dio` interceptoru bez serveru, a proto selže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0c667df5d3bf14a1"></a>
### `main.@group:4`

**ID:** `SYMBOL-0c667df5d3bf14a1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:190–222`

```dart
group('🪤 pojistky pod ostatními testy', () {
```

**Účel:** Skupina pojistek pod ostatními testy.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d87ef8890b7cbf9c"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-d87ef8890b7cbf9c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:191–203`

```dart
test('⭐ obnova se OPRAVDU spouští — jinak testy výš netvrdí nic', () async {
```

**Účel:** Hlídá, že se obnova opravdu spouští (jinak by testy výše nic neměřily).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova se síťovou chybou se zavolá právě jednou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c6a5e101bd38f4df"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-c6a5e101bd38f4df` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/auth_interceptor_docasna_chyba_test.dart:205–221`

```dart
test('⭐ bez tokenu se obnova NEspouští (fail-fast zůstává)', () async {
```

**Účel:** Hlídá, že bez tokenu se obnova nespouští.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úložiště vrátí token `null`; obnova se nezavolá a odhlášení také ne (rychlé ukončení po předchozím odhlášení).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart`

Soubor má 340 řádků (SHA-256 obsahu v LF `8bb53982960390671be9f89e10027a04c358fc5aaf39e57cf4426b59a08663c5`). Přidal ho commit `ed8eb11b3` (1. 10. 2026). Vznikl spolu se značkou generace účtu na každém požadavku. Definic: 28. Testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře od `ed8eb11b3` (1. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-db64ef8d8ed1cb2a"></a>
### `_Uloziste`

**ID:** `SYMBOL-db64ef8d8ed1cb2a` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:32–51`

```dart
class _Uloziste extends Fake implements AuthStorage {
```

**Účel:** Úložiště tokenu v paměti.

**Vstupy:** Počáteční `token`.

**Výstup:** Třída `Fake implements AuthStorage` s polem `token` a seznamem `ulozeno`.

**Postup:** Implementuje jen čtení, uložení a smazání tokenu.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Ostatní metody `Fake` vyhodí `UnimplementedError`.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-233cd9b034a1f647"></a>
### `_Uloziste.new`

**ID:** `SYMBOL-233cd9b034a1f647` · **Druh:** konstruktor · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:33–33`

```dart
_Uloziste(this.token);
```

**Účel:** Konstruktor úložiště s počátečním tokenem.

**Vstupy:** `token` (`String?`).

**Výstup:** Instance `_Uloziste`.

**Postup:** Přiřadí pole.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `setUp`.

**Čas a souběh:** Synchronní.

<a id="symbol-f77beef0e8c7d57b"></a>
### `_Uloziste.getAccessToken`

**ID:** `SYMBOL-f77beef0e8c7d57b` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:39–39`

```dart
Future<String?> getAccessToken() async => token;
```

**Účel:** Vrátí aktuální token.

**Vstupy:** Žádné.

**Výstup:** `Future<String?>`.

**Postup:** Vrátí pole `token`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-2e1d392561822802"></a>
### `_Uloziste.saveAccessToken`

**ID:** `SYMBOL-2e1d392561822802` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:42–45`

```dart
Future<void> saveAccessToken(String t) async {
```

**Účel:** Uloží token a zaznamená uložení.

**Vstupy:** `t` (token).

**Výstup:** `Future<void>`.

**Postup:** Přepíše `token` a přidá ho do `ulozeno`.

**Vedlejší účinky:** Změna polí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor` po úspěšné obnově.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-30a23c3a1e9da78e"></a>
### `_Uloziste.clearAll`

**ID:** `SYMBOL-30a23c3a1e9da78e` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:48–50`

```dart
Future<void> clearAll() async {
```

**Účel:** Smaže token.

**Vstupy:** Žádné.

**Výstup:** `Future<void>`.

**Postup:** Nastaví `token` na `null`.

**Vedlejší účinky:** Změna pole.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test ručního odhlášení.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-6c21ceab50f26602"></a>
### `_Odhlaseni`

**ID:** `SYMBOL-6c21ceab50f26602` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:54–57`

```dart
class _Odhlaseni {
```

**Účel:** Počítadlo vynuceného odhlášení.

**Vstupy:** Pole `pocet`.

**Výstup:** Třída s metodou `zavolej`.

**Postup:** Předává se interceptoru jako `onLogout`.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-c33c59ff43395bfb"></a>
### `_Odhlaseni.zavolej`

**ID:** `SYMBOL-c33c59ff43395bfb` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:56–56`

```dart
Future<void> zavolej() async => pocet++;
```

**Účel:** Zaznamená jedno vynucené odhlášení.

**Vstupy:** Žádné.

**Výstup:** `Future<void>`.

**Postup:** Zvýší `pocet`.

**Vedlejší účinky:** Změna pole.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-9e5fc04a988d8b7a"></a>
### `_Pozadavek`

**ID:** `SYMBOL-9e5fc04a988d8b7a` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:60–65`

```dart
class _Pozadavek extends RequestInterceptorHandler {
```

**Účel:** Obsluha požadavku, která zachytí, co interceptor pustil dál.

**Vstupy:** Pole `dal`.

**Výstup:** Podtřída `RequestInterceptorHandler`.

**Postup:** Uloží předané `RequestOptions`.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_odeslat`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-59e9b2e4014047b5"></a>
### `_Pozadavek.next`

**ID:** `SYMBOL-59e9b2e4014047b5` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:64–64`

```dart
void next(RequestOptions requestOptions) => dal = requestOptions;
```

**Účel:** Zachytí puštěný požadavek.

**Vstupy:** `requestOptions`.

**Výstup:** void.

**Postup:** Uloží ho do `dal`.

**Vedlejší účinky:** Změna pole.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor.onRequest`.

**Čas a souběh:** Synchronní.

<a id="symbol-6a8722604e88c838"></a>
### `_Chyba`

**ID:** `SYMBOL-6a8722604e88c838` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:68–77`

```dart
class _Chyba extends ErrorInterceptorHandler {
```

**Účel:** Obsluha chyby: propuštění volajícímu, nebo úspěšné zopakování.

**Vstupy:** Pole `nextZavolan`, `resolveZavolan`.

**Výstup:** Podtřída `ErrorInterceptorHandler`.

**Postup:** Zaznamená, která cesta nastala.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-d94ebfe0c23f45a7"></a>
### `_Chyba.next`

**ID:** `SYMBOL-d94ebfe0c23f45a7` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:73–73`

```dart
void next(DioException err) => nextZavolan = true;
```

**Účel:** Zaznamená propuštění chyby volajícímu.

**Vstupy:** `err`.

**Výstup:** void.

**Postup:** Nastaví `nextZavolan`.

**Vedlejší účinky:** Změna pole.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor.onError`.

**Čas a souběh:** Synchronní.

<a id="symbol-525915ab3f4a73aa"></a>
### `_Chyba.resolve`

**ID:** `SYMBOL-525915ab3f4a73aa` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:76–76`

```dart
void resolve(Response<dynamic> response) => resolveZavolan = true;
```

**Účel:** Zaznamená úspěšné zopakování.

**Vstupy:** `response`.

**Výstup:** void.

**Postup:** Nastaví `resolveZavolan`.

**Vedlejší účinky:** Změna pole.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthInterceptor.onError`.

**Čas a souběh:** Synchronní.

<a id="symbol-87babf89f862de89"></a>
### `_odeslat`

**ID:** `SYMBOL-87babf89f862de89` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:80–87`

```dart
Future<RequestOptions> _odeslat(AuthInterceptor i) async {
```

**Účel:** Pošle nevázaný požadavek přes `onRequest`, aby dostal značku generace účtu.

**Vstupy:** `i` (`AuthInterceptor`).

**Výstup:** `Future<RequestOptions>` puštěného požadavku.

**Postup:** Požadavek na cestu profilu s prázdným `extra` předá `onRequest` a vrátí, co obsluha zachytila.

**Vedlejší účinky:** Interceptor doplní hlavičku a značku.

**Chyby a meze:** Když interceptor požadavek nepustí, `!` vyhodí výjimku.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Asynchronní.

<a id="symbol-e2f111fe29cae97b"></a>
### `_chyba401`

**ID:** `SYMBOL-e2f111fe29cae97b` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:89–93`

```dart
DioException _chyba401(RequestOptions o) => DioException(requestOptions: o, response: Response<dynamic>(requestOptions: o, statusCode: 401), type: DioExceptionType.badResponse);
```

**Účel:** Sestaví chybu 401 daného požadavku.

**Vstupy:** `o` (`RequestOptions`).

**Výstup:** `DioException` typu `badResponse`.

**Postup:** Odpověď se stavem 401 nad týmiž volbami.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-471e263be7a7fdf2"></a>
### `_odmitnuti`

**ID:** `SYMBOL-471e263be7a7fdf2` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:96–103`

```dart
DioException _odmitnuti(int kod) => DioException(requestOptions: RequestOptions(path: '/api/v1/auth/refresh'), response: Response<dynamic>(requestOptions: RequestOptions(path: '/api/v1/auth/refresh'), statusCode: kod),
```

**Účel:** Sestaví odmítnutí obnovy serverem (přihlášení opravdu neplatí).

**Vstupy:** `kod` (401 nebo 403).

**Výstup:** `DioException` na cestě obnovy.

**Postup:** Odpověď s daným stavem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy selhání obnovy.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-7c472539fbffa504"></a>
### `_prepnoutNaB`

**ID:** `SYMBOL-7c472539fbffa504` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:107–112`

```dart
void _prepnoutNaB(_Uloziste ul) {
```

**Účel:** Nasimuluje ruční odhlášení účtu A a přihlášení účtu B.

**Vstupy:** `ul` (`_Uloziste`).

**Výstup:** void.

**Postup:** Zvýší generaci účtu, smaže token, znovu zvýší generaci a uloží token účtu B; pořadí odpovídá `AuthRepositoryImpl` (generace se zvedá před uložením nového tokenu).

**Vedlejší účinky:** Změní globální generaci `AccountScope` a token v úložišti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy změny účtu.

**Čas a souběh:** Synchronní.

<a id="symbol-5529b1d979a392f3"></a>
### `main`

**ID:** `SYMBOL-5529b1d979a392f3` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:114–340`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že opožděná obnova přihlášení účtu A neodhlásí účet B ani nepřepíše jeho token (1. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 9 případů.

**Postup:** `setUp` vytvoří úložiště se starým tokenem účtu A a počítadlo odhlášení. Zaregistruje skupinu změny účtu během obnovy a skupinu pozitivních kontrol beze změny účtu. Úvodní komentář popisuje obě větve dřívější chyby (selhání obnovy odhlásilo nový účet, úspěch přepsal jeho token) a opravu: každý požadavek nese v `extra` generaci účtu z okamžiku načtení tokenu.

**Vedlejší účinky:** Registrace; `setUp` připraví úložiště a počítadlo.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6d66446a1845d033"></a>
### `main.@group:1`

**ID:** `SYMBOL-6d66446a1845d033` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:123–280`

```dart
group('⭐ změna účtu během obnovy', () {
```

**Účel:** Skupina změny účtu během obnovy přihlášení.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-2372d22d004bd227"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-2372d22d004bd227` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:124–153`

```dart
test('T1 ⭐ větev SELHÁNÍ: 2. obnova A drží → přepnutí na B → 401 ⇒ ' '⛔ odhlášení B', () async {
```

**Účel:** Hlídá větev selhání: druhá obnova účtu A se dokončí až po přepnutí na B a vrátí 401.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První obnova vrátí 401, druhá čeká na `Completer`. Po přepnutí na B se dokončí chybou 401. Odhlášení se nezavolá, token zůstane token B a původní chyba propadne volajícímu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní; pořadí řídí `Completer` (druhá obnova začne po pauze interceptoru).

<a id="symbol-8a2fa81e04ee1c52"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-8a2fa81e04ee1c52` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:155–177`

```dart
test('T1b ⭐ přepnutí na B během 1. obnovy (401) ⇒ 2. obnova se ⛔ ' 'neodešle (cookie už patří B)', () async {
```

**Účel:** Hlídá, že po přepnutí na B během první obnovy se druhá obnova vůbec neodešle.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První obnova přepne na B a vrátí 401. Obnova proběhne jen jednou, odhlášení 0 a token je token B.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-174d0b55afe1eaf4"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-174d0b55afe1eaf4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:179–208`

```dart
test('T2 ⭐ větev ÚSPĚCHU: obnova A drží → přepnutí na B → tok_A ⇒ ' '⛔ uložit, ⛔ opakovat', () async {
```

**Účel:** Hlídá větev úspěchu: obnova účtu A doběhne až po přepnutí na B.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova čeká na `Completer`, mezitím se přepne na B a obnova vrátí token A. Token zůstane B, nic se neuloží, hlavička požadavku nenese token A, zopakování se neprovede, chyba propadne volajícímu a odhlášení 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní; pořadí řídí `Completer`.

<a id="symbol-864ac12271f6ed85"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-864ac12271f6ed85` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:210–237`

```dart
test('T3 ⭐ jen ruční odhlášení během obnovy ⇒ tok_A se ⛔ uloží do ' '„odhlášené" aplikace', () async {
```

**Účel:** Hlídá, že po ručním odhlášení během obnovy se token A do odhlášené aplikace neuloží.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Během čekající obnovy se zvýší generace a token smaže. Token zůstane `null`, nic se neuloží a odhlášení 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní; pořadí řídí `Completer`.

<a id="symbol-ffe2070a744379e1"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-ffe2070a744379e1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:239–262`

```dart
test('T4 ⭐ fronta: 401 požadavku odeslaného pod A se zpracuje až po ' 'přihlášení B ⇒ ⛔ obnova (s cookie B) ani opakování', () async {
```

**Účel:** Hlídá chybu 401 požadavku odeslaného pod účtem A, která se zpracuje až po přihlášení B.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova se nezavolá, nic se neuloží, chyba propadne volajícímu a odhlášení 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f32c40c6880aa238"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-f32c40c6880aa238` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:264–279`

```dart
test('značka: KAŽDÝ požadavek nese generaci účtu z načtení tokenu', () async {
```

**Účel:** Hlídá značku generace na každém požadavku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Puštěný požadavek nese v `extra['gb_generace_tokenu']` aktuální generaci `AccountScope` a hlavičku `Authorization` s tokenem. Klíč je v testu zapsaný literálem, aby se soubor přeložil i nad kódem před opravou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6c66146ef0e04fc3"></a>
### `main.@group:2`

**ID:** `SYMBOL-6c66146ef0e04fc3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:283–339`

```dart
group('✅ bez změny účtu beze změny chování', () {
```

**Účel:** Skupina pozitivních kontrol: bez změny účtu se chování nemění.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-fa15ba42938c243f"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-fa15ba42938c243f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:284–300`

```dart
test('P1 dvě 401/403 na obnově BEZ změny účtu ⇒ odhlášení 1×', () async {
```

**Účel:** Hlídá odhlášení po dvou odmítnutích obnovy bez změny účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova vrátí 401 a pak 403; proběhnou dvě obnovy a jedno odhlášení.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-98c453d429d678c9"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-98c453d429d678c9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:302–318`

```dart
test('P2 úspěšná obnova BEZ změny ⇒ token uložen a požadavek se opakuje', () async {
```

**Účel:** Hlídá úspěšnou obnovu bez změny účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nový token se uloží, hlavička požadavku ho nese a odhlášení 0; zopakování jde přes vlastní `Dio` interceptoru a bez serveru selže, test hlídá jen to, že k uložení a zopakování dojde.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4db0427bc961a8b5"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-4db0427bc961a8b5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/b8_auth_zmena_uctu_2026_10_test.dart:320–338`

```dart
test('P3 relogin TÉHOŽ účtu před odesláním ⇒ nová značka, obnova běží', () async {
```

**Účel:** Hlídá nové přihlášení téhož účtu před odesláním požadavku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po zvýšení generace dostane požadavek novou značku; obnova proběhne jednou a token se uloží.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart`

Soubor má 299 řádků (SHA-256 obsahu v LF `63951c5c66d894ad0838ac9c004e2ff14df1f0859b83b5411aa3afb9ac89a80c`). Přidal ho commit `a2e5444e1` (11. 9. 2026) a naposledy ho změnil `066e2c391` (31. 10. 2026). Vznikl spolu s pravidlem `HttpConflictPolicy` a jeho zapojením do `ErrorTelemetryInterceptor`. Pomocník `_recordOne` a adaptér `_CannedAdapter` jsou na konci souboru. Definic: 23. Testy celkem: 14 případů.

**Platnost:** Testový kód repozitáře od `a2e5444e1` (11. 9. 2026), naposledy změněný v `066e2c391` (31. 10. 2026); testy nejsou součástí APK. Commit `066e2c391` v testu jen nahradil vymyšlenou adresu (logika beze změny); hlídané chování je z `a2e5444e1` (11. 9. 2026). Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-7d8f72fd08d1d232"></a>
### `main`

**ID:** `SYMBOL-7d8f72fd08d1d232` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:25–229`

```dart
void main() {
```

**Účel:** Registrační kořen testů pravidla očekávaných duplikátů HTTP 409 a jeho zapojení do chybové telemetrie (11. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 14 případů.

**Postup:** Inicializuje testovací vazbu. Zaregistruje tři skupiny: rozhodovací pravidlo, normalizaci cesty a zapojení v `ErrorTelemetryInterceptor`. Úvodní komentář uvádí, že chybový log je měřidlo a očekávaný duplicitní zápis jídla (409) do něj nemá téct, ale 409 ze souhlasů musí zůstat plnou chybou.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-41dffb036ed71433"></a>
### `_recordOne`

**ID:** `SYMBOL-41dffb036ed71433` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:236–274`

```dart
Future<Map<String, dynamic>?> _recordOne({
```

**Účel:** Pošle jeden požadavek přes skutečný `ErrorTelemetryInterceptor` a vrátí jediný záznam, který se objevil ve frontě telemetrie.

**Vstupy:** Pojmenované `method`, `path`, `status`, `body`.

**Výstup:** `Future<Map<String, dynamic>?>`: záznam, nebo `null`, když se nic nezapsalo.

**Postup:** Vyprázdní frontu v náhradním úložišti, sestaví `Dio` s adaptérem `_CannedAdapter` a interceptorem a odešle požadavek (výjimku `DioException` spolkne). Pak až 200krát po 5 ms znovu načte úložiště; jakmile fronta `ErrorTelemetry.kQueueKey` něco obsahuje, ověří, že jde o právě jeden záznam, a vrátí ho dekódovaný.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Víc než jeden záznam ukončí test chybou `expect`.

**Volající a návaznosti:** Testy skupiny zapojení.

**Čas a souběh:** Asynchronní; zápis telemetrie běží bez čekání, proto čeká nejvýš asi 1 s.

<a id="symbol-d5827fc12cc3195a"></a>
### `_CannedAdapter`

**ID:** `SYMBOL-d5827fc12cc3195a` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:277–299`

```dart
class _CannedAdapter implements HttpClientAdapter {
```

**Účel:** HTTP adaptér, který na cokoli odpoví předem daným stavem a tělem.

**Vstupy:** `status`, `body`.

**Výstup:** Třída implementující `HttpClientAdapter`.

**Postup:** Nikam nepřipojuje.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_recordOne`.

**Čas a souběh:** Stav po dobu požadavku.

<a id="symbol-a58babd010d6e91e"></a>
### `_CannedAdapter.new`

**ID:** `SYMBOL-a58babd010d6e91e` · **Druh:** konstruktor · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:278–278`

```dart
_CannedAdapter(this.status, this.body);
```

**Účel:** Konstruktor adaptéru.

**Vstupy:** `status`, `body`.

**Výstup:** Instance `_CannedAdapter`.

**Postup:** Přiřadí pole.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_recordOne`.

**Čas a souběh:** Synchronní.

<a id="symbol-03d78f4f9c6f9349"></a>
### `_CannedAdapter.fetch`

**ID:** `SYMBOL-03d78f4f9c6f9349` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:284–295`

```dart
Future<ResponseBody> fetch(RequestOptions options, Stream<Uint8List>? requestStream, Future<void>? cancelFuture) async =>
```

**Účel:** Vrátí připravenou odpověď.

**Vstupy:** `options`, `requestStream`, `cancelFuture`.

**Výstup:** `Future<ResponseBody>` s tělem v JSON a hlavičkou `application/json`.

**Postup:** Zakóduje `body` a vrátí ho s daným stavem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `Dio` při odeslání.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-1afbaf2f7e8b858c"></a>
### `_CannedAdapter.close`

**ID:** `SYMBOL-1afbaf2f7e8b858c` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:298–298`

```dart
void close({bool force = false}) {}
```

**Účel:** Zavření adaptéru.

**Vstupy:** `force`.

**Výstup:** void.

**Postup:** Nic nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `Dio`.

**Čas a souběh:** Synchronní.

<a id="symbol-2bcf91720b241091"></a>
### `main.@group:1`

**ID:** `SYMBOL-2bcf91720b241091` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:29–100`

```dart
group('HttpConflictPolicy.isExpectedDuplicate — rozhoduje ENDPOINT', () {
```

**Účel:** Skupina `HttpConflictPolicy.isExpectedDuplicate`: rozhoduje koncový bod.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 8 testů; celkem 8 případů.

**Postup:** Lokální funkce `expected` zavolá pravidlo s metodou, cestou a stavem (výchozí 409). Zaregistruje osm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-60266dd3fb4e479f"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-60266dd3fb4e479f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:37–48`

```dart
test('⭐ POST /api/v1/meals/ + 409 = očekávaný duplikát', () {
```

**Účel:** Hlídá, že POST na seznam jídel se stavem 409 je očekávaný duplikát.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Platí i bez koncového lomítka, při jiné velikosti písmen a pro absolutní adresu s dotazem (syntetická doména `.example`).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1f18748575182d95"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-1f18748575182d95` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:50–57`

```dart
test('🔴🔴 /api/v1/consents + 409 NIKDY není očekávané', () {
```

**Účel:** Hlídá, že 409 ze souhlasů nikdy není očekávané.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** POST na souhlasy (s lomítkem i bez), odvolání souhlasu i GET aktivních souhlasů dají `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e57b4f246fc74e98"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-e57b4f246fc74e98` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:59–63`

```dart
test('🔴 /api/v1/bolus-calculator + 409 NIKDY není očekávané', () {
```

**Účel:** Hlídá, že 409 z výpočtu návrhu dávky nikdy není očekávané.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** POST na potvrzení i na samotný výpočet dají `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9e5befeb9bfc64b5"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-9e5befeb9bfc64b5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:65–70`

```dart
test('⚠️ neznámý endpoint s 409 = CHYBA (fail-safe)', () {
```

**Účel:** Hlídá, že neznámý koncový bod se stavem 409 je chyba.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nový koncový bod, připojení Garminu a kategorie jídel (POST i PUT) dají `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-26428b2062725491"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-26428b2062725491` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:72–77`

```dart
test('🪤 /api/v1/meal-events/ NENÍ na allowlistu (kontrakt je idempotentní)', () {
```

**Účel:** Hlídá, že záznamy jídel (`meal-events`) nejsou na seznamu povolených.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kontrakt je idempotentní (duplicitní klíč vrátí existující záznam), takže 409 by znamenal změnu kontraktu; dá `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-962d9ef242eb4e86"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-962d9ef242eb4e86` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:79–84`

```dart
test('⛔ jiná metoda na povolené cestě = chyba', () {
```

**Účel:** Hlídá, že jiná metoda nebo podcesta na povolené cestě je chyba.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** GET a DELETE na seznam jídel a POST na hledání a na konkrétní jídlo dají `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c06638fe6309d5b2"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-c06638fe6309d5b2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:86–94`

```dart
test('⛔ jiný stavový kód na povolené cestě = chyba', () {
```

**Účel:** Hlídá, že jiný stav na povolené cestě je chyba.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro 400, 404, 422, 500, 503 a `null` dá `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-35005e4147bf1060"></a>
### `main.@group:1.@test:8`

**ID:** `SYMBOL-35005e4147bf1060` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:96–99`

```dart
test('prázdná / nečitelná cesta = chyba (fail-safe)', () {
```

**Účel:** Hlídá prázdnou cestu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdná cesta i samé mezery dají `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c360e6c605a50142"></a>
### `main.@group:2`

**ID:** `SYMBOL-c360e6c605a50142` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:102–116`

```dart
group('HttpConflictPolicy.normalizePath', () {
```

**Účel:** Skupina `HttpConflictPolicy.normalizePath`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-47bfd7e3dadfc890"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-47bfd7e3dadfc890` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:103–115`

```dart
test('query, fragment, host a koncové lomítko jdou pryč', () {
```

**Účel:** Hlídá odstranění dotazu, fragmentu, hostitele a koncového lomítka.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Různé zápisy cesty seznamu jídel dají `/api/v1/meals`, cesta bez úvodního lomítka ho dostane a `null` dá prázdný řetězec.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ee3b2e7934d3fcfd"></a>
### `main.@group:3`

**ID:** `SYMBOL-ee3b2e7934d3fcfd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:119–228`

```dart
group('ErrorTelemetryInterceptor — co skutečně skončí ve frontě', () {
```

**Účel:** Skupina zapojení v `ErrorTelemetryInterceptor`: co skutečně skončí ve frontě telemetrie.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** `setUp` vyprázdní náhradní `SharedPreferences`. Zaregistruje pět testů.

**Vedlejší účinky:** Registrace; `setUp` vyprázdní náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-93209be9b66faf51"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-93209be9b66faf51` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:122–138`

```dart
test('⭐ 409 z duplicitního push endpointu → vlastní kbelík, NEZAHOZENO', () async {
```

**Účel:** Hlídá, že 409 z duplicitního zápisu jídla jde do vlastní skupiny a nezahodí se.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam ve frontě má druh `SyncDuplicate.409`, kód `sync_duplicate`, závažnost `warning`, stav 409, koncový bod a zdroj `http`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8f1046b6235277ed"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-8f1046b6235277ed` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:140–159`

```dart
test('🔴🔴 409 z /api/v1/consents ZŮSTÁVÁ plnou chybou', () async {
```

**Účel:** Hlídá, že 409 ze souhlasů zůstává plnou chybou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam má druh `DioException.badResponse.409`, kód `http_409` a závažnost `warning` jako před změnou a nespadne do skupiny duplikátů.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9d88d9668cb13c78"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-9d88d9668cb13c78` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:161–172`

```dart
test('⚠️ 409 z neznámého endpointu → chyba (fail-safe)', () async {
```

**Účel:** Hlídá, že 409 z neznámého koncového bodu je chyba.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Druh `DioException.badResponse.409` a kód `http_409`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1fb2ec4c4323694e"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-1fb2ec4c4323694e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:174–195`

```dart
test('401 a 426 se NEZAZNAMENÁVAJÍ (jako dosud)', () async {
```

**Účel:** Hlídá, že 401 a 426 se do telemetrie nezapisují.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro oba stavy vrátí `_recordOne` `null`; 401 řeší obnova přihlášení a 426 vlastní obrazovka vynucené aktualizace.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-15eb0cafd987b9b7"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-15eb0cafd987b9b7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/interceptors/http_conflict_policy_test.dart:197–227`

```dart
test('400 / 404 / 500 beze změny', () async {
```

**Účel:** Hlídá, že 400, 404 a 500 se zapisují beze změny.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Druh `DioException.badResponse.<stav>`, kód `http_<stav>`; závažnost `warning` u 400 a 404 a `error` u 500.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/remote/iob_nastaveni_odmitnuti_opr1b_2026_10_02_test.dart`

Soubor má 60 řádků (SHA-256 obsahu v LF `fc002ba83730981e871f4d75ce6a21bfbf6a979bbd4515629a03da0e6b934c8d`). Přidal ho commit `e606ed936` (2. 10. 2026). Vznikl spolu se čtením důvodu odmítnutí v `IobNastaveniApiClient`. Konstanta `_obsah` je syntetické tělo odmítnutí. Definic: 5. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `e606ed936` (2. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-a0bbc78bfae9c3c2"></a>
### `main`

**ID:** `SYMBOL-a0bbc78bfae9c3c2` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/iob_nastaveni_odmitnuti_opr1b_2026_10_02_test.dart:31–60`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že odmítnuté nastavení aktivního inzulínu (422) ukáže v aplikaci konkrétní důvod (2. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Konstanta `_obsah` je syntetické tělo odmítnutí s obecným kódem, větou a jednou dílčí chybou `dia_mimo_meze`. Zaregistruje čtyři testy `IobNastaveniApiClient.odmitnutiZOdpovedi`. Úvodní komentář uvádí, že server balí slovníkový `detail` do klíče `error` a aplikace dřív četla jen `detail`; proti kódu před opravou padá první test, ostatní jsou pojistky.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-14bb4a331ffdc143"></a>
### `main.@test:1`

**ID:** `SYMBOL-14bb4a331ffdc143` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/iob_nastaveni_odmitnuti_opr1b_2026_10_02_test.dart:32–39`

```dart
test('tvar serveru (error) ⇒ konkrétní důvod a kód_2026_10_02', () {
```

**Účel:** Hlídá tvar odpovědi serveru s klíčem `error`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kódy jsou `[dia_mimo_meze]` a zpráva obsahuje „mimo meze“, ne obecný kód.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1dbb469cfc3d5477"></a>
### `main.@test:2`

**ID:** `SYMBOL-1dbb469cfc3d5477` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/iob_nastaveni_odmitnuti_opr1b_2026_10_02_test.dart:41–46`

```dart
test('pojistka: starý tvar (detail) dál funguje_2026_10_02', () {
```

**Účel:** Hlídá starší tvar s klíčem `detail`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kódy jsou `[dia_mimo_meze]`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4ed8804f1f11d836"></a>
### `main.@test:3`

**ID:** `SYMBOL-4ed8804f1f11d836` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/iob_nastaveni_odmitnuti_opr1b_2026_10_02_test.dart:48–53`

```dart
test('pojistka: rozbalený tvar (pole přímo v těle)_2026_10_02', () {
```

**Účel:** Hlídá rozbalený tvar s poli přímo v těle.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kódy jsou `[dia_mimo_meze]`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a629983754fe63b3"></a>
### `main.@test:4`

**ID:** `SYMBOL-a629983754fe63b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/iob_nastaveni_odmitnuti_opr1b_2026_10_02_test.dart:55–59`

```dart
test('pojistka: prázdné tělo ⇒ obecný kód, ne pád_2026_10_02', () {
```

**Účel:** Hlídá prázdné tělo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `null` je zpráva obecný kód `iob_parametry_neplatne` a kódy prázdné, bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/remote/oura_needs_reconnect_test.dart`

Soubor má 140 řádků (SHA-256 obsahu v LF `fd7fc5c6a9b8f1143e30e08fbc11c46940b85f73486c7fc4f438ca7e30435bb2`). Přidal ho commit `4ee93aa87` (11. 9. 2026) a naposledy ho změnil `d73b404c2` (14. 9. 2026). Vznikl spolu se čtením `needs_reconnect` v `OuraStatus` a jeho použitím v dlaždici Nastavení. Definic: 9. Testy celkem: 6 případů.

**Platnost:** Testový kód repozitáře od `4ee93aa87` (11. 9. 2026), naposledy změněný v `d73b404c2` (14. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-263969e2066858e5"></a>
### `main`

**ID:** `SYMBOL-263969e2066858e5` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:26–140`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že mrtvé spojení s prstenem Oura nevypadá jako „Připojeno“ (11. a 14. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 6 případů.

**Postup:** Zaregistruje skupinu tří stavů `OuraStatus.needsReconnect` a skupinu, která hlídá, že dlaždice v Nastavení údaj opravdu používá. Úvodní komentář uvádí, že server hlásí potřebu znovu připojit od 4. 9. 2026, ale mobil ho nečetl; `null` od staršího serveru nesmí znamenat „spojení platí“.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3169acdc87253903"></a>
### `main.@group:1`

**ID:** `SYMBOL-3169acdc87253903` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:27–80`

```dart
group('OuraStatus.needsReconnect — tři stavy', () {
```

**Účel:** Skupina tří stavů `needsReconnect` (ano, ne, nevíme).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a59233fc22246682"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-a59233fc22246682` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:28–38`

```dart
test('🔴 server řekl `needs_reconnect: true` ⇒ true', () {
```

**Účel:** Hlídá stav „znovu připojit“ od serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `needs_reconnect: true` dá `needsReconnect` pravdivé a `connected` zůstane pravdivé (token existuje, jen neplatí).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-101113cdb657398a"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-101113cdb657398a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:40–47`

```dart
test('✅ server řekl `needs_reconnect: false` ⇒ false', () {
```

**Účel:** Hlídá stav „spojení platí“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `needs_reconnect: false` dá `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a59408ca21131347"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-a59408ca21131347` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:49–59`

```dart
test('starý backend klíč neposlal ⇒ null, ⛔ NE false', () {
```

**Účel:** Hlídá, že chybějící klíč od staršího serveru dá `null`, ne `false`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď jen s `connected` má `needsReconnect` `null` (nevíme).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-06ce22131959ca52"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-06ce22131959ca52` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:61–79`

```dart
test('⭐ záloha: když chybí `needs_reconnect`, rozhodne `connection_state`', () {
```

**Účel:** Hlídá zálohu přes `connection_state`, když `needs_reconnect` chybí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `connection_state: needs_reconnect` dá `true`, `ok` dá `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8eed4c7816c484ee"></a>
### `main.@group:2`

**ID:** `SYMBOL-8eed4c7816c484ee` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:82–139`

```dart
group('dlaždice v Nastavení to musí použít', () {
```

**Účel:** Skupina „dlaždice v Nastavení to musí použít“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** `setUpAll` ověří, že soubor `lib/presentation/widgets/oura_connection_tile.dart` existuje (test se spouští ze složky `mobile/`), a přečte ho bez blokových a řádkových komentářů. Zaregistruje dva testy.

**Vedlejší účinky:** Registrace; `setUpAll` čte soubor aplikace jako text.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5e07e42f0c2e013e"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-5e07e42f0c2e013e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:100–108`

```dart
test('⛔ dlaždice se na `needsReconnect` opravdu ptá', () {
```

**Účel:** Hlídá, že dlaždice se na `needsReconnect` ptá.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj bez komentářů obsahuje `needsReconnect`.

**Vedlejší účinky:** Žádné; čte text načtený v `setUpAll`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d233b117e80c8d4d"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-d233b117e80c8d4d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/oura_needs_reconnect_test.dart:110–138`

```dart
test('⭐ a mrtvé spojení má PŘEDNOST — rozhodne se PŘED SpO2', () {
```

**Účel:** Hlídá, že mrtvé spojení má přednost a rozhodne se dřív než oprávnění SpO2.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Regulární výraz hledá předčasný návrat `needsReconnect == true) { return`; musí existovat a stát před prvním výskytem `spo2Authorized`. Komentář uvádí, že první verze testu porovnávala jen první výskyt textu, a ne pořadí rozhodování.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart`

Soubor má 170 řádků (SHA-256 obsahu v LF `091f530759a4f271a7a45e742d2258b514d517b0689313f902cdec7a1cbe5e8f`). Přidal ho commit `ab9e464db` (16. 9. 2026). Vznikl spolu s kontrolou účtu při zápisu mezipaměti záměrů v `DataSourcesApiClient`. Definic: 14. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `ab9e464db` (16. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-0b2b949431230a0a"></a>
### `_zdroje`

**ID:** `SYMBOL-0b2b949431230a0a` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:41–52`

```dart
List<DataSource> _zdroje(Map<String, String> zameryPodleKlice) {
```

**Účel:** Sestaví seznam zdrojů dat se záměry produkčním parserem.

**Vstupy:** `zameryPodleKlice` (klíč zdroje → záměr).

**Výstup:** `List<DataSource>` z `DataSource.listFromResponse`.

**Postup:** Pro každou dvojici vytvoří položku `sources` s klíčem, popiskem a záměrem; tvar se nesestavuje ručně.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neplatný záměr řeší parser.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-15391704d44b92c7"></a>
### `_cache`

**ID:** `SYMBOL-15391704d44b92c7` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:54–58`

```dart
Map<String, String> _cache(SharedPreferences prefs) {
```

**Účel:** Přečte mezipaměť záměrů z náhradního úložiště.

**Vstupy:** `prefs` (`SharedPreferences`).

**Výstup:** `Map<String, String>`; prázdná, když klíč chybí.

**Postup:** Dekóduje JSON pod `PrefKeys.dataSourceIntentsCache`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Poškozený JSON vyhodí výjimku.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-218c3507e373a714"></a>
### `main`

**ID:** `SYMBOL-218c3507e373a714` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:60–164`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že pozdní odpověď účtu A nepřepíše záměry zdrojů dat účtu B (16. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 7 případů.

**Postup:** `setUp` vyprázdní náhradní `SharedPreferences` a načte je. Zaregistruje tři skupiny: pojistky, pozdní odpověď a kontrolu, že obě volání klienta předávají účet. Úvodní komentář uvádí, že alarmů se to netýká (cesta hypo tento klíč nečte); dopadem byla skrytá karta Garminu a potlačená upozornění dohledu. Zápis se odmítne jen při prokázané neshodě účtů.

**Vedlejší účinky:** Registrace; `setUp` mění náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0bf835d8ab020da1"></a>
### `_precti`

**ID:** `SYMBOL-0bf835d8ab020da1` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:166–170`

```dart
String _precti(String cesta) {
```

**Účel:** Přečte soubor aplikace jako text.

**Vstupy:** `cesta` (relativně ke složce `mobile/`).

**Výstup:** `String`.

**Postup:** Ověří, že soubor existuje, a vrátí jeho obsah.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor ukončí test chybou `expect`.

**Volající a návaznosti:** Skupina kontroly cest.

**Čas a souběh:** Synchronní.

<a id="symbol-441f61ef122d5949"></a>
### `main.@group:1`

**ID:** `SYMBOL-441f61ef122d5949` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:68–85`

```dart
group('🪤 pojistky pod ostatními testy', () {
```

**Účel:** Skupina pojistek pod ostatními testy.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-72d4048207e47245"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-72d4048207e47245` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:69–76`

```dart
test('⭐ parser opravdu vyrobí zdroj se záměrem', () {
```

**Účel:** Hlídá, že parser opravdu vyrobí zdroj se záměrem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `_zdroje` pro Garmin vrátí jeden zdroj s klíčem `garmin` a nenulovým záměrem.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d4d02dc0b79e20a8"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-d4d02dc0b79e20a8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:78–84`

```dart
test('⭐ bez kontroly účtu se zapisuje jako dřív (⛔ žádná regrese)', () async {
```

**Účel:** Hlídá zápis bez kontroly účtu jako dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `DataSourcesApiClient.cacheIntents` bez účtu zapíše záměr Garminu.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-57a40804e2343449"></a>
### `main.@group:2`

**ID:** `SYMBOL-57a40804e2343449` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:87–147`

```dart
group('🔴 pozdní odpověď', () {
```

**Účel:** Skupina pozdní odpovědi.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-bc60d7c00d0df280"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-bc60d7c00d0df280` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:88–105`

```dart
test('🔴🔴 účet se mezitím PŘEPNUL ⇒ zápis se ODMÍTNE', () async {
```

**Účel:** Hlídá odmítnutí zápisu, když se účet mezitím přepnul.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď patří účtu 1, aktivní je účet 2; mezipaměť zůstane prázdná.

**Vedlejší účinky:** Zápis aktivního účtu do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5a2d5b92676ed0e9"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-5a2d5b92676ed0e9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:107–116`

```dart
test('✅ týž účet ⇒ zapíše se normálně', () async {
```

**Účel:** Hlídá běžný zápis pro týž účet.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Aktivní účet 1 a odpověď účtu 1 zapíše záměr Oury.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c3deab871ce853e2"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-c3deab871ce853e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:118–132`

```dart
test('⭐ účet se NEDÁ zjistit ⇒ zapisuje se (⛔ netrestáme za nejistotu)', () async {
```

**Účel:** Hlídá, že když účet nejde zjistit, zápis proběhne.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez uloženého aktivního účtu se záměr zapíše; odmítat při každé nejistotě by funkci tiše vypnulo.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5d41d2d9397d139b"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-5d41d2d9397d139b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:134–146`

```dart
test('⭐ zápis ⛔ NESAHÁ na jiné klíče v prefs', () async {
```

**Účel:** Hlídá, že zápis nesahá na jiné klíče.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Předem uložená hodnota `PrefKeys.vynuceneOdhlaseniAt` zůstane po zápisu záměrů beze změny.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f2d166b0288f8026"></a>
### `main.@group:3`

**ID:** `SYMBOL-f2d166b0288f8026` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:149–163`

```dart
group('🛡️ obě cesty ke kontrole opravdu vedou', () {
```

**Účel:** Skupina „obě cesty ke kontrole opravdu vedou“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-545eef5e1260fa37"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-545eef5e1260fa37` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/pozdni_odpoved_neprepise_cizi_ucet_test.dart:150–162`

```dart
test('⭐ GET i PUT předávají účet do cacheIntents', () {
```

**Účel:** Hlídá, že GET i PUT klienta zdrojů dat předávají účet.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve zdroji `lib/data/remote/data_sources_api_client.dart` je `ucetPredPozadavkem:` aspoň dvakrát (načtení zdrojů i nastavení záměrů).

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/remote/r8_retez_stropu_skryt_puvodni_2026_10_03_test.dart`

Soubor má 61 řádků (SHA-256 obsahu v LF `eb808aa4032cf9a816fa780b0388e8395fd1579438bb5f3d7c6342a7becc0eb7`). Přidal ho commit `1fe9d37ab` (2. 10. 2026). Vznikl spolu s příznakem `stropAktivnihoInzulinuVRetezu`. Soubor `meal_insight_card.dart` se mezi APK 1.46.2+62 a 1.47.0+63 změnil, hlídaný zápis `skrytPuvodni` je ale v obou stejný. Definic: 6. Testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře od `1fe9d37ab` (2. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-a9c0c8aae89fc7d7"></a>
### `_event`

**ID:** `SYMBOL-a9c0c8aae89fc7d7` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/r8_retez_stropu_skryt_puvodni_2026_10_03_test.dart:15–16`

```dart
Map<String, dynamic> _event(String g, double z, double na) =>
```

**Účel:** Sestaví jednu událost bezpečnostního stropu v odpovědi výpočtu.

**Vstupy:** `g` (jméno stropu), `z`, `na` (hodnota před a po stropu).

**Výstup:** `Map<String, dynamic>` s druhem `cap`.

**Postup:** Vyplní `guardrail`, `kind`, `from_u`, `to_u`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-fd6b007cacab6c99"></a>
### `_dl`

**ID:** `SYMBOL-fd6b007cacab6c99` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/r8_retez_stropu_skryt_puvodni_2026_10_03_test.dart:18–29`

```dart
Map<String, dynamic> _dl(List<Map<String, dynamic>> events) =>
```

**Účel:** Sestaví syntetický blok `dose_limited` se seznamem událostí.

**Vstupy:** `events`.

**Výstup:** `Map<String, dynamic>`.

**Postup:** Pevné příznaky omezení a závažnosti, původní a konečná hodnota a dané události.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-1fbefa11beecab5a"></a>
### `main`

**ID:** `SYMBOL-1fbefa11beecab5a` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/r8_retez_stropu_skryt_puvodni_2026_10_03_test.dart:31–61`

```dart
void main() {
```

**Účel:** Registrační kořen testů skrytí původní hodnoty při řetězu bezpečnostních stropů (2. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy. Úvodní komentář uvádí, že karta návrhu dávky dřív skrývala přeškrtnutou původní hodnotu jen u samotného stropu aktivního inzulínu; po změně ji skrývá i v řetězu stropů, dokud uživatel neklepne „Ukázat spočtenou dávku“. Testy hlídají jen příznak a zápis v kartě; výpočet stropů nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b5a0a691998a21da"></a>
### `main.@test:1`

**ID:** `SYMBOL-b5a0a691998a21da` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/r8_retez_stropu_skryt_puvodni_2026_10_03_test.dart:32–41`

```dart
test('G1 + G2 ⇒ strop aktivního inzulinu v řetězu_2026_10_03', () {
```

**Účel:** Hlídá příznak `stropAktivnihoInzulinuVRetezu` pro řetěz stropu maximální dávky a stropu aktivního inzulínu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `DoseLimitedInfo.fromJson` se dvěma událostmi dá příznak řetězu pravdivý a dřívější `jenStropAktivnihoInzulinu` nepravdivý.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-069900ef0728a175"></a>
### `main.@test:2`

**ID:** `SYMBOL-069900ef0728a175` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/r8_retez_stropu_skryt_puvodni_2026_10_03_test.dart:43–50`

```dart
test('samotný G1 ⇒ ne (číslo „z X U" zůstává vidět)_2026_10_03', () {
```

**Účel:** Hlídá, že samotný strop maximální dávky příznak řetězu nenastaví.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jedna událost dá příznak nepravdivý; původní hodnota zůstává vidět.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1becd4c1bb9a41cb"></a>
### `main.@test:3`

**ID:** `SYMBOL-1becd4c1bb9a41cb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/r8_retez_stropu_skryt_puvodni_2026_10_03_test.dart:52–60`

```dart
test('karta skrývá „z X U" podle řetězu, ne jen samotného G2_2026_10_03', () {
```

**Účel:** Hlídá, že karta skrývá původní hodnotu podle řetězu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/presentation/widgets/meal_insight_card.dart` obsahuje `skrytPuvodni: s.doseLimited!.stropAktivnihoInzulinuVRetezu`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/remote/sync_service_test.dart`

Soubor má 1153 řádků (SHA-256 obsahu v LF `062b5fb5c6506fff7c2dd10ed1db79fd59524d029841f0e72c195d311c6a6dcf`). Přidal ho commit `00c84ecb8` (24. 3. 2026), dalších 5 commitů ho měnilo do `b13124245` (29. 9. 2026). Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Mezi APK 1.46.2+62 a 1.47.0+63 se v `sync_service.dart` změnil jen text oznámení o léčbě hypa smazané na jiném zařízení (nově z lokalizací) a jeden komentář; testy souboru tento text nekontrolují. Definic: 32. Testy celkem: 25 případů.

**Platnost:** Testový kód repozitáře od `00c84ecb8` (24. 3. 2026), naposledy změněný v `b13124245` (29. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-1d51c73db7d2b782"></a>
### `MockDio`

**ID:** `SYMBOL-1d51c73db7d2b782` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:21–21`

```dart
class MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada HTTP klienta `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy synchronizace.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-41a8431040cb3964"></a>
### `MockConnectivityService`

**ID:** `SYMBOL-41a8431040cb3964` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:23–23`

```dart
class MockConnectivityService extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada služby připojení (`ConnectivityService`) pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy připojení.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-9b083418b1f7839e"></a>
### `FakeRequestOptions`

**ID:** `SYMBOL-9b083418b1f7839e` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:25–25`

```dart
class FakeRequestOptions extends Fake implements RequestOptions {}
```

**Účel:** Náhradní hodnota `RequestOptions` pro mocktail.

**Vstupy:** Žádné.

**Výstup:** Třída `Fake implements RequestOptions` bez vlastního těla.

**Postup:** Registruje se jako záložní hodnota pro `any()` v `setUpAll`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání metod `Fake` vyhodí `UnimplementedError`.

**Volající a návaznosti:** `setUpAll`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-68cad0f870a92cbe"></a>
### `main`

**ID:** `SYMBOL-68cad0f870a92cbe` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:27–1153`

```dart
void main() {
```

**Účel:** Registrační kořen testů služby synchronizace `SyncService`: odeslání fronty, stažení změn, feed změn verze 2 a kategorie jídla (od března 2026, naposledy 29. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 25 případů.

**Postup:** `setUpAll` registruje záložní `FakeRequestOptions`. `setUp` otevře paměťovou databázi, nastaví náhradní připojení (online, bez událostí) a „malý falešný server“ pro GET: mapa `getResponses` podle cesty, výchozí odpověď je prázdný seznam; obě podoby volání `get` (s parametry dotazu i bez) vedou na stejnou odpověď. Nastavení dodá sdílený pomocník `createMockUserSettingsService` (`test/helpers/mock_user_settings_service.dart`) a z toho všeho sestaví `SyncService`. `tearDown` službu uvolní a databázi zavře. Lokální funkce `insertPendingEvent` vloží v transakci čekající jídlo a položku fronty. Zaregistruje tři skupiny.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi a náhrady.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-33ed65a17a15b47a"></a>
### `main.@group:1`

**ID:** `SYMBOL-33ed65a17a15b47a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:132–498`

```dart
group('SyncService', () {
```

**Účel:** Skupina základního cyklu synchronizace: odeslání, opakování, zámek, stažení a stav.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 12 testů; celkem 12 případů.

**Postup:** Zaregistruje dvanáct testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c2611360e22289f1"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-c2611360e22289f1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:133–162`

```dart
test('push success — marks event synced and removes from queue', () async {
```

**Účel:** Hlídá úspěšné odeslání: záznam je odeslaný a fronta prázdná.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní POST vrátí 201 s id 42. Výsledek hlásí jedno odeslání a nepřeskočení; jídlo má stav `synced` a serverové id 42 a fronta je prázdná. Náhrady POST párují i `options`, protože zápisy nesou generaci účtu v `options.extra`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-873b6a409808324b"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-873b6a409808324b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:164–205`

```dart
test('push failure — retries with exponential backoff, max 3 attempts', () async {
```

**Účel:** Hlídá opakování po chybě: tři pokusy a položka zůstane ve frontě.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** POST pokaždé vyhodí vypršení spojení. Pokusy jsou tři, odesláno 0; `getAllQueued` má jednu položku se třemi pokusy a mrtvých položek je 0 (pod `maxSyncAttempts`). Komentář vysvětluje, že `getPending` by položku po čerstvém neúspěchu dočasně skryl kvůli odstupu mezi pokusy, takže stav se čte přes `getAllQueued`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d0c5c6d53b04da64"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-d0c5c6d53b04da64` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:207–231`

```dart
test('mutex — concurrent sync returns skipped', () async {
```

**Účel:** Hlídá zámek: souběžná synchronizace se přeskočí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** POST trvá 100 ms; ze dvou současně spuštěných `sync()` je právě jedna přeskočená.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní; dvě volání běží současně přes `Future.wait`.

<a id="symbol-f8d88235fad7d626"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-f8d88235fad7d626` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:233–260`

```dart
test('push 409 duplicate — treats as success', () async {
```

**Účel:** Hlídá, že odpověď 409 „duplikát“ se bere jako úspěch.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** POST vyhodí 409 s id existujícího záznamu; odesláno 1, jídlo je `synced` se serverovým id z odpovědi a fronta prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-07c6d2c04e094257"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-07c6d2c04e094257` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:262–306`

```dart
test('pull — updates existing local events from server data', () async {
```

**Účel:** Hlídá, že stažení přepíše místní odeslané jídlo daty ze serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jen cesta `ApiConstants.mealEventsPath` vrátí změněný záznam se stejným serverovým id; staženo 1 a místní jídlo má nový název, porci i poznámku (vyhrává server).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-320cb1a4670ff7ff"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-320cb1a4670ff7ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:313–358`

```dart
test('pull — projde všechny stránky (items + total)', () async {
```

**Účel:** Hlídá stránkování stažení jídel podle `items` a `total`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Cesta jídel vrací po jedné položce na stránku s `total` 2; staženo 2 a na tuto cestu šla právě dvě volání. Komentář uvádí, že dřívější verze testu předpokládala `next_cursor`, který produkce ani server nepoužívají.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f657d55622c9a35b"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-f657d55622c9a35b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:360–369`

```dart
test('offline — sync returns error without making requests', () async {
```

**Účel:** Hlídá, že bez připojení synchronizace skončí chybou a nic neodešle.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek má chybu `offline`, nula odeslaných i stažených a POST se nezavolal.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ce988b9b299a9b24"></a>
### `main.@group:1.@test:8`

**ID:** `SYMBOL-ce988b9b299a9b24` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:371–380`

```dart
test('syncingStream emits true/false around sync cycle', () async {
```

**Účel:** Hlídá, že `syncingStream` ohlásí začátek a konec cyklu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Posluchač zachytí `[true, false]`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní; čeká 50 ms na doručení událostí.

<a id="symbol-d0663ff5b05d82a4"></a>
### `main.@group:1.@test:9`

**ID:** `SYMBOL-d0663ff5b05d82a4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:382–394`

```dart
test('lastSyncStream emits timestamp after successful sync', () async {
```

**Účel:** Hlídá čas poslední úspěšné synchronizace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Před cyklem je `lastSyncTime` `null`; po něm `lastSyncStream` i `lastSyncTime` nesou `DateTime`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní; čeká 50 ms.

<a id="symbol-284a028d9c24e0c3"></a>
### `main.@group:1.@test:10`

**ID:** `SYMBOL-284a028d9c24e0c3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:396–431`

```dart
test('connectivity restored triggers sync', () async {
```

**Účel:** Hlídá, že obnovené připojení spustí synchronizaci.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Druhá služba poslouchá řízený proud připojení; po události `true` a 200 ms čekání proběhlo aspoň jedno volání GET (fáze stažení).

**Vedlejší účinky:** Vlastní instance služby a proudu, na konci uvolněné.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní; čeká 200 ms.

<a id="symbol-9750209cffc342de"></a>
### `main.@group:1.@test:11`

**ID:** `SYMBOL-9750209cffc342de` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:433–451`

```dart
test('push — orphaned queue item (entity deleted) is cleaned up', () async {
```

**Účel:** Hlídá úklid osiřelé položky fronty bez záznamu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Položka fronty bez odpovídajícího jídla: odesláno 0 a fronta je prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-225f5716dcabd381"></a>
### `main.@group:1.@test:12`

**ID:** `SYMBOL-225f5716dcabd381` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:453–497`

```dart
test('push multiple items — partial success', () async {
```

**Účel:** Hlídá částečný úspěch při odeslání víc položek.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První POST projde, druhý pokaždé vyprší. Odesláno 1, první jídlo `synced`, druhé `pending` a ve frontě zůstane jedna položka.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-673f0dfa2897aec6"></a>
### `main.@group:2`

**ID:** `SYMBOL-673f0dfa2897aec6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:513–1063`

```dart
group('SyncService — v2 change-feed', () {
```

**Účel:** Skupina feedu změn verze 2 (`/api/v1/sync/pull/v2`): „nový telefon = stejná data“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 10 testů; celkem 10 případů.

**Postup:** `setUp` zaregistruje `AccountScope` v `GetIt` (vedlejší druhy nemají ve feedu `user_id`), `tearDown` `GetIt` vynuluje. Konstanta `ts` je pevný čas. Lokální funkce `feedPage` sestaví stránku odpovědi se sedmi proudy (jídla, glykémie, dávky, tlak, HbA1c, váha, léčba hypa), časem serveru, `next_cursor` a `has_more`; `mealItem` až `rescueItem` sestaví syntetické položky jednotlivých druhů (volitelně smazané) a `feedHttpError` chybu HTTP feedu. Zaregistruje deset testů. Úvodní komentář uvádí, že feed běží v produkci a vozí i tlak, HbA1c, váhu a léčbu hypa; při chybě by na novém telefonu potichu chyběla část historie.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění registr `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-40ca9c3afd464d2e"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-40ca9c3afd464d2e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:651–698`

```dart
test('nový telefon: prázdný kurzor stáhne historii VŠECH streamů', () async {
```

**Účel:** Hlídá, že nový telefon s prázdným kurzorem stáhne historii všech proudů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Feed se zavolá jednou, bez parametru `cursor` a s parametrem `streams`, který obsahuje tlak, HbA1c, váhu i léčbu hypa. Všech sedm položek je pak v místní databázi podle serverového id.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-2af6a8fe0db7c77b"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-2af6a8fe0db7c77b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:701–731`

```dart
test('stránkování: víc stránek se poskládá celé a kurzor jde po nich', () async {
```

**Účel:** Hlídá stránkování feedu: víc stránek se poskládá a kurzor jde po nich.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První stránka má `has_more` a kurzor A, druhá kurzor B. Kurzory dotazů jsou `[null, A]` beze změny, obě glykémie jsou uložené a nastavení dostalo kurzor A i B právě jednou (kurzor se ukládá až po zpracované stránce).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ea6f7a8243df9030"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-ea6f7a8243df9030` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:733–754`

```dart
test('has_more bez next_cursor: sync se nezacyklí a NEhlásí plný úspěch', () async {
```

**Účel:** Hlídá vadnou odpověď `has_more` bez `next_cursor`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Feed se zavolá jednou, výsledek nemá plný úspěch, mezi selhanými doménami je `change_feed` a čas plné synchronizace se neuloží.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5fffcbba157253ef"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-5fffcbba157253ef` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:757–786`

```dart
test('přírůstkový pull: jede od uloženého kurzoru a replay nic nezdvojí', () async {
```

**Účel:** Hlídá přírůstkové stažení od uloženého kurzoru bez zdvojení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nastavení vrátí uložený kurzor a feed pokaždé stejnou stránku. Dva cykly jdou s uloženým kurzorem a glykémie, dávky, tlak i léčba hypa mají po jednom řádku.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9ff7a8191ce5c81a"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-9ff7a8191ce5c81a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:789–915`

```dart
test('tombstone: smazaný záznam zmizí i lokálně a nevrátí se', () async {
```

**Účel:** Hlídá, že smazání ze serveru (tombstone) odstraní záznam i místně a další cyklus ho nevzkřísí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vloží odeslanou glykémii, dávku, tlak, HbA1c, váhu a léčbu hypa; první stránka je ohlásí smazané, další je prázdná. Glykémie a dávka mají `isDeleted` (měkké smazání), tlak, HbA1c, váha a léčba hypa jsou fyzicky pryč. Po druhém cyklu (včetně starších stahování po oknech) zůstanou smazané.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-76776cf3a9594ba0"></a>
### `main.@group:2.@test:6`

**ID:** `SYMBOL-76776cf3a9594ba0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:917–963`

```dart
test('tombstone dávky bez serverId se spáruje přes idempotency_key ' '(jinak by smazaná dávka dál žrala IOB)', () async {
```

**Účel:** Hlídá spárování smazání dávky bez serverového id přes klíč idempotence.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dávka se serverovým id 0 (dávkové odeslání nevrací id po položkách) a smazání se stejným `idempotency_key`; po cyklu má dávka serverové id ze smazání a `isDeleted`. Komentář uvádí, že jinak by smazaná dávka dál vstupovala do IOB.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-881adb75a5cfeeaa"></a>
### `main.@group:2.@test:7`

**ID:** `SYMBOL-881adb75a5cfeeaa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:966–992`

```dart
test('rozbitý kurzor (400): reset na nulu, data dojedou, žádná smyčka', () async {
```

**Účel:** Hlídá reset rozbitého kurzoru po odpovědi 400.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S kurzorem feed vrátí 400, bez kurzoru data. Kurzory dotazů jsou `[rozbitý, null]`, kurzor se smaže právě jednou a glykémie i tlak jsou uložené.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9e3345d8aceab164"></a>
### `main.@group:2.@test:8`

**ID:** `SYMBOL-9e3345d8aceab164` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:994–1009`

```dart
test('400 i bez kurzoru: jeden pokus, žádné zacyklení', () async {
```

**Účel:** Hlídá, že 400 i bez kurzoru vede na jediný pokus.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Feed se zavolá jednou, výsledek není přeskočený ani plně úspěšný a `change_feed` je mezi selhanými.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-558ece6155c10695"></a>
### `main.@group:2.@test:9`

**ID:** `SYMBOL-558ece6155c10695` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:1012–1046`

```dart
test('404 (server bez v2): sync jede dál po staré cestě, ale NEtvrdí, ' 'že má kompletní historii', () async {
```

**Účel:** Hlídá server bez feedu verze 2 (404).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Feed vrátí 404 a starší cesta jídel vrátí záznam. Feed se zavolal jednou, výsledek nemá chybu, jídlo je uložené, `serverSupportsChangeFeedV2` je nepravdivé, plný úspěch se nehlásí a čas plné synchronizace se neuloží.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ad50b67ddc416150"></a>
### `main.@group:2.@test:10`

**ID:** `SYMBOL-ad50b67ddc416150` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:1048–1062`

```dart
test('nesmyslná odpověď (HTML captive portálu) se nevydává za úspěch', () async {
```

**Účel:** Hlídá, že nesmyslná odpověď (stránka přihlášení k veřejné Wi-Fi) se nevydává za úspěch.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Feed vrátí text HTML se stavem 200; `serverSupportsChangeFeedV2` je nepravdivé, plný úspěch se nehlásí, `change_feed` je mezi selhanými a čas plné synchronizace se neuloží.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4e827e5a590259b4"></a>
### `main.@group:3`

**ID:** `SYMBOL-4e827e5a590259b4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:1071–1152`

```dart
group('SyncService — push jídla mapuje kategorii na server_id', () {
```

**Účel:** Skupina odeslání jídla z katalogu: kategorie se posílá serverovým id.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Lokální funkce `capturePostedMeal` zachytí těla POST, spustí cyklus a vrátí první tělo jídla (rozpozná ho podle `default_portion_unit`), `insertLocalCategory` vloží místní kategorii s volitelným serverovým id a `insertLocalMeal` vloží jídlo s místní kategorií. Zaregistruje tři testy. Úvodní komentář uvádí, že dřív se posílalo místní id kategorie a server neznámé id potichu zahodil.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f892b83aea3685e3"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-f892b83aea3685e3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:1118–1127`

```dart
test('kategorie se server_id → pošle se server_id, ne lokální', () async {
```

**Účel:** Hlídá odeslání serverového id kategorie.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kategorie má serverové id odlišné od místního; tělo jídla nese serverové id, ne místní.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7c8e0063596d2045"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-7c8e0063596d2045` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:1129–1136`

```dart
test('kategorie bez server_id → radši null než cizí číslo', () async {
```

**Účel:** Hlídá kategorii bez serverového id.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo nese `category_id` `null` místo cizího čísla.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-36a317a66c5535de"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-36a317a66c5535de` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/sync_service_test.dart:1138–1151`

```dart
test('jídlo bez kategorie pošle null (beze změny chování)', () async {
```

**Účel:** Hlídá jídlo bez kategorie.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo nese `category_id` `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/remote/t2a_garmin_model_partnumber_2026_09_30_test.dart`

Soubor má 48 řádků (SHA-256 obsahu v LF `bbe9d792d2cdeece9812ee5270b321ac8ba98a19845a0095d9522050cee4a2bb`). Přidal ho commit `c66a8438e` (30. 9. 2026). Vznikl spolu s mapou čísel dílů šesti podporovaných hodinek v `garminModelLabel`. Definic: 3. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `c66a8438e` (30. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-3ff8d4fdd10ea2ae"></a>
### `main`

**ID:** `SYMBOL-3ff8d4fdd10ea2ae` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/t2a_garmin_model_partnumber_2026_09_30_test.dart:20–48`

```dart
void main() {
```

**Účel:** Registrační kořen testů názvu modelu hodinek podle čísla dílu (30. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy `garminModelLabel`. Úvodní komentář uvádí, že tester při párování viděl jen číslo dílu a že čísla dílů šesti podporovaných produktů pocházejí z výstupu kompilátoru Connect IQ SDK, ne z odhadu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5b719f4e8b96dac0"></a>
### `main.@test:1`

**ID:** `SYMBOL-5b719f4e8b96dac0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/t2a_garmin_model_partnumber_2026_09_30_test.dart:21–40`

```dart
test('1) ⭐ čísla dílů podporovaných hodinek ⇒ název modelu', () {
```

**Účel:** Hlídá převod čísel dílů podporovaných hodinek na název modelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Šest čísel dílů (Venu Sq 2 a pět variant fēnix 8) dá název, i když je zapsané malými písmeny s mezerami. `GarminDevice` s číslem dílu má titulek „Garmin“ + název.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-57e8d09e0d88879b"></a>
### `main.@test:2`

**ID:** `SYMBOL-57e8d09e0d88879b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/t2a_garmin_model_partnumber_2026_09_30_test.dart:42–47`

```dart
test('2) ⛔ neznámé číslo dílu zůstane syrové (nic se nevymýšlí)', () {
```

**Účel:** Hlídá, že neznámé číslo dílu zůstane syrové.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Neznámé číslo i číslo s jinou koncovkou se vrátí beze změny; starší id produktu `venusq2` dál dá „Venu Sq 2“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart`

Soubor má 321 řádků (SHA-256 obsahu v LF `a7b262cce94df5582f32c170f6ccd445feefd5ba03f11e8d241aa660e0f66064`). Přidal ho commit `79b6ddbaa` (14. 9. 2026). Vznikl spolu se jmenovitým úklidem klíčů přihlášení a s obnovou bezpečného úložiště při startu. Konstanta `_cizi` je mapa syntetických hodnot klíčů, které v úložišti leží vedle přihlášení. Definic: 19. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `79b6ddbaa` (14. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-d176bf5e63df3bbb"></a>
### `_FalesnyTrezor`

**ID:** `SYMBOL-d176bf5e63df3bbb` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:42–114`

```dart
class _FalesnyTrezor implements FlutterSecureStorage {
```

**Účel:** Bezpečné úložiště v paměti, které umí na požádání selhat a pamatuje si mazání.

**Vstupy:** Pole `data`, `chybaPriCteni`, `pocetDeleteAll`, `smazaneKlice`.

**Výstup:** Třída implementující `FlutterSecureStorage`.

**Postup:** Čtení a zápis vyhodí `chybaPriCteni`, když je nastavená; mazání jednotlivých klíčů i celku se zaznamenává.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Nepřepsané metody jdou přes `noSuchMethod`.

**Volající a návaznosti:** Testy souboru; rodič `_ZhojitelnyTrezor`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-3d560c6a490b87c6"></a>
### `_FalesnyTrezor.read`

**ID:** `SYMBOL-3d560c6a490b87c6` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:52–63`

```dart
Future<String?> read({
```

**Účel:** Přečte hodnotu klíče, nebo vyhodí nastavenou chybu.

**Vstupy:** Pojmenovaný `key` a volby platforem.

**Výstup:** `Future<String?>`.

**Postup:** Při nastavené `chybaPriCteni` ji vyhodí, jinak vrátí `data[key]`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vyhodí `chybaPriCteni`.

**Volající a návaznosti:** `AuthStorage`, `SecureStorageRecovery`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-52c52c550e2a7610"></a>
### `_FalesnyTrezor.write`

**ID:** `SYMBOL-52c52c550e2a7610` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:66–82`

```dart
Future<void> write({
```

**Účel:** Zapíše nebo odebere hodnotu klíče.

**Vstupy:** Pojmenované `key`, `value` a volby platforem.

**Výstup:** `Future<void>`.

**Postup:** Při nastavené chybě ji vyhodí; `null` klíč odebere, jinak hodnotu uloží.

**Vedlejší účinky:** Změna `data`.

**Chyby a meze:** Vyhodí `chybaPriCteni`.

**Volající a návaznosti:** Testovaný kód.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-532117f038407e23"></a>
### `_FalesnyTrezor.delete`

**ID:** `SYMBOL-532117f038407e23` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:85–96`

```dart
Future<void> delete({
```

**Účel:** Smaže jeden klíč a zaznamená to.

**Vstupy:** Pojmenovaný `key` a volby platforem.

**Výstup:** `Future<void>`.

**Postup:** Přidá klíč do `smazaneKlice` a odebere ho z `data`.

**Vedlejší účinky:** Změna polí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testovaný kód; přepisuje ho `_ZhojitelnyTrezor`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-6f98bdf023759050"></a>
### `_FalesnyTrezor.deleteAll`

**ID:** `SYMBOL-6f98bdf023759050` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:99–109`

```dart
Future<void> deleteAll({
```

**Účel:** Vyprázdní celé úložiště a zaznamená to.

**Vstupy:** Volby platforem.

**Výstup:** `Future<void>`.

**Postup:** Zvýší `pocetDeleteAll` a vymaže `data`.

**Vedlejší účinky:** Změna polí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testovaný kód (nouzová větev obnovy).

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-3e6703095426ab8d"></a>
### `_FalesnyTrezor.noSuchMethod`

**ID:** `SYMBOL-3e6703095426ab8d` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:112–113`

```dart
dynamic noSuchMethod(Invocation invocation) =>
```

**Účel:** Přesměruje nepřepsané metody rozhraní.

**Vstupy:** `invocation`.

**Výstup:** `dynamic`.

**Postup:** Zavolá `super.noSuchMethod`, takže nepoužitá metoda test hlasitě shodí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** `NoSuchMethodError`.

**Volající a návaznosti:** Testovaný kód při volání jiné metody.

**Čas a souběh:** Synchronní.

<a id="symbol-8288ccff1b7219fb"></a>
### `_naplnTrezor`

**ID:** `SYMBOL-8288ccff1b7219fb` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:132–140`

```dart
void _naplnTrezor(_FalesnyTrezor t) {
```

**Účel:** Naplní úložiště cizími klíči a třemi klíči přihlášení.

**Vstupy:** `t` (`_FalesnyTrezor`).

**Výstup:** void.

**Postup:** Přidá mapu `_cizi` (klíč databáze, přihlášení k CGM, nastavení alarmů, spárování senzoru a pera; syntetické hodnoty) a token, čas přihlášení a obnovovací token pro pozadí z `AuthSecureKeys`.

**Vedlejší účinky:** Změna `data`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-249fde6c53dbad87"></a>
### `main`

**ID:** `SYMBOL-249fde6c53dbad87` · **Druh:** funkce · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:142–304`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že chyba čtení tokenu nevyprázdní celé bezpečné úložiště (14. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 7 případů.

**Postup:** Inicializuje testovací vazbu; `setUp` vyprázdní náhradní `SharedPreferences`. Zaregistruje skupinu úklidu v `AuthStorage` a skupinu obnovy úložiště při startu (`SecureStorageRecovery`). Úvodní komentář uvádí, že dřív se po jakékoli výjimce čtení tokenu mazalo celé úložiště včetně klíče databáze, přihlášení k CGM a nastavení alarmů; úklid smí sáhnout jen na to, co jmenuje, a jen po prokázané poruše. Skutečný Keystore se nepoužívá.

**Vedlejší účinky:** Registrace; `setUp` mění náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5ca8ba0ca256a077"></a>
### `_ZhojitelnyTrezor`

**ID:** `SYMBOL-5ca8ba0ca256a077` · **Druh:** třída · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:307–321`

```dart
class _ZhojitelnyTrezor extends _FalesnyTrezor {
```

**Účel:** Úložiště, které se po jmenovitém smazání klíče „uzdraví“.

**Vstupy:** Dědí pole `_FalesnyTrezor`.

**Výstup:** Podtřída `_FalesnyTrezor`.

**Postup:** Přepisuje jen `delete`.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test jmenovitého úklidu.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-60ec864559e5b071"></a>
### `_ZhojitelnyTrezor.delete`

**ID:** `SYMBOL-60ec864559e5b071` · **Druh:** metoda · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:309–320`

```dart
Future<void> delete({
```

**Účel:** Smaže klíč a zruší nastavenou chybu.

**Vstupy:** Pojmenovaný `key` a volby platforem.

**Výstup:** `Future<void>`.

**Postup:** Nastaví `chybaPriCteni` na `null` a zavolá rodičovské `delete`.

**Vedlejší účinky:** Změna polí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `SecureStorageRecovery` při jmenovitém úklidu.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-c72112a0dfc6685d"></a>
### `main.@group:1`

**ID:** `SYMBOL-c72112a0dfc6685d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:147–240`

```dart
group('🔴 AuthStorage: úklid ⛔ nesmí sáhnout mimo přihlášení', () {
```

**Účel:** Skupina „`AuthStorage`: úklid nesmí sáhnout mimo přihlášení“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-10fbd7bcff5d9eef"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-10fbd7bcff5d9eef` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:148–183`

```dart
test('🔴 porucha trezoru ⇒ smažou se JEN auth klíče', () async {
```

**Účel:** Hlídá, že při poruše úložiště se smažou jen klíče přihlášení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čtení vyhodí `PlatformException` `BadPaddingException`. `getAccessToken` vrátí `null`, `deleteAll` se nezavolá, všechny cizí klíče zůstanou se stejnou hodnotou a všechny klíče `AuthSecureKeys.vsechnyAuthKlice` zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4349bcdb2d69dd82"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-4349bcdb2d69dd82` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:185–210`

```dart
test('⭐ PŘECHODNÁ chyba (⛔ ne porucha trezoru) ⇒ NEMAŽE SE NIC', () async {
```

**Účel:** Hlídá, že přechodná chyba nesmaže nic.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čtení vyhodí `StateError`; vrátí `null`, žádné mazání a token zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-685925236318b9cc"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-685925236318b9cc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:212–224`

```dart
test('⭐ porucha trezoru se ZAPÍŠE trvale (banner + notifikace)', () async {
```

**Účel:** Hlídá trvalý záznam o poruše úložiště.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po poruše je v náhradních `SharedPreferences` čas `PrefKeys.secureStorageResetAt` (podklad pro pruh a upozornění).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6d1aa1183b88112e"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-6d1aa1183b88112e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:226–239`

```dart
test('🪤 seznam auth klíčů ⛔ nesmí obsahovat nic cizího', () {
```

**Účel:** Hlídá, že seznam klíčů přihlášení neobsahuje nic cizího.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Žádný klíč `vsechnyAuthKlice` není v mapě `_cizi` a seznam má právě tři klíče.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cae76fc08035b141"></a>
### `main.@group:2`

**ID:** `SYMBOL-cae76fc08035b141` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:242–303`

```dart
group('🔴 SecureStorageRecovery: start appky ⛔ nevyprázdní trezor', () {
```

**Účel:** Skupina „`SecureStorageRecovery`: start aplikace nevyprázdní úložiště“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4cfe7c09f8078621"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-4cfe7c09f8078621` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:243–253`

```dart
test('✅ zdravý trezor ⇒ ⛔ žádný úklid', () async {
```

**Účel:** Hlídá zdravé úložiště.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `zkontrolujAObnov` vrátí `true` a nic se nesmaže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3944e79fa0808dd2"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-3944e79fa0808dd2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:255–277`

```dart
test('🔴 korupce ⇒ jmenovitý úklid, klíč DB a CGM ZŮSTÁVAJÍ', () async {
```

**Účel:** Hlídá jmenovitý úklid po poškození: klíč databáze a přihlášení k CGM zůstanou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `_ZhojitelnyTrezor` se po smazání klíče uzdraví; obnova vrátí `true`, `deleteAll` se nezavolá a klíč databáze, heslo k CGM i práh alarmu zůstanou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e446279e403eeae0"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-e446279e403eeae0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/remote/uklid_trezoru_nesmaze_klic_db_test.dart:279–302`

```dart
test('⚠️ nezhojitelný trezor ⇒ nouzové deleteAll AŽ nakonec', () async {
```

**Účel:** Hlídá nouzové vyprázdnění až nakonec u neuzdravitelného úložiště.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úložiště stále selhává; `deleteAll` se zavolá právě jednou a čas `secureStorageResetAt` je zapsaný (záznam se píše dřív, než se na cokoli sáhne).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/repositories/consents_repository_test.dart`

Soubor má 197 řádků (SHA-256 obsahu v LF `fc9b8d613bbcdd3f858969bb50406fc8965867e6a986220ab4deb98aea598a1e`). Přidal ho commit `39382a161` (4. 8. 2026), další 2 commity ho měnily do `70e486e18` (19. 9. 2026). Importuje `ConsentsRepository` a náhradu klienta souhlasů. Definic: 14. Testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře od `39382a161` (4. 8. 2026), naposledy změněný v `70e486e18` (19. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-70a718f23ac63bda"></a>
### `MockConsentsApiClient`

**ID:** `SYMBOL-70a718f23ac63bda` · **Druh:** třída · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:16–16`

```dart
class MockConsentsApiClient extends Mock implements ConsentsApiClient {}
```

**Účel:** Náhrada klienta souhlasů (`ConsentsApiClient`) pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-cffc18225f84ef97"></a>
### `main`

**ID:** `SYMBOL-cffc18225f84ef97` · **Druh:** funkce · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:18–197`

```dart
void main() {
```

**Účel:** Registrační kořen testů čtení odpovědí serveru o souhlasech (4. 8.–19. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 9 případů.

**Postup:** Inicializuje testovací vazbu; `setUp` vyprázdní náhradní `SharedPreferences` a sestaví `ConsentsRepository` s náhradním klientem. Lokální funkce `serverResponse` vrátí syntetickou odpověď se dvěma souhlasy (udělený s `needs_reconsent` a odvolaný). Zaregistruje skupiny stavů, textů a zastavených účelů. Úvodní komentář uvádí, že `needs_reconsent` je jediný signál změny znění souhlasu.

**Vedlejší účinky:** Registrace; `setUp` mění náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3ad460c45ef51c7e"></a>
### `main.@group:1`

**ID:** `SYMBOL-3ad460c45ef51c7e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:53–90`

```dart
group('getStates', () {
```

**Účel:** Skupina `getStates`: stavy souhlasů.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-762e0dd1ed33fa76"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-762e0dd1ed33fa76` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:54–68`

```dart
test('přečte needs_reconsent i udělenou verzi z tvaru dnešního serveru', () async {
```

**Účel:** Hlídá čtení `needs_reconsent` a udělené verze.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Péče je udělená, potřebuje nový souhlas a má verzi 2; trénink modelu je neudělený a nový souhlas nepotřebuje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-35ec6303cf7972a8"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-35ec6303cf7972a8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:70–81`

```dart
test('chybějící needs_reconsent = false (starší server → neptáme se)', () async {
```

**Účel:** Hlídá starší server bez `needs_reconsent`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Chybějící pole znamená `false`; souhlas zůstane udělený.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-07565c44f526fefd"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-07565c44f526fefd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:83–89`

```dart
test('getGrantedMap zůstává mapou purpose→granted', () async {
```

**Účel:** Hlídá mapu účel → udělen.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `getGrantedMap` vrátí `true` pro péči a `false` pro trénink modelu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e4649a276ce4f986"></a>
### `main.@group:2`

**ID:** `SYMBOL-e4649a276ce4f986` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:92–129`

```dart
group('getTexts', () {
```

**Účel:** Skupina `getTexts`: znění souhlasů.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7367506274fa9fb7"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-7367506274fa9fb7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:93–115`

```dart
test('parsuje znění, verzi i otisk textu', () async {
```

**Účel:** Hlídá čtení znění, verze a otisku textu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Texty jsou dostupné, verze 3, jazyk `cs` a u péče je tělo i `text_hash`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0068dbf8aacf297b"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-0068dbf8aacf297b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:117–128`

```dart
test('available=false → prázdné (appka se pak neptá)', () async {
```

**Účel:** Hlídá nedostupné texty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `available: false` dá `isAvailable` nepravdivé (aplikace se pak na souhlas neptá).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a4f96d55e77459ff"></a>
### `main.@group:3`

**ID:** `SYMBOL-a4f96d55e77459ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:138–196`

```dart
group('getSnapshot / zastavene_ucely', () {
```

**Účel:** Skupina `getSnapshot`: zastavené účely (`zastavene_ucely`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy. Komentář uvádí, že zastavení, o kterém se člověk nedozví, je porucha.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d6c59e70072acc73"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-d6c59e70072acc73` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:139–156`

```dart
test('přečte seznam zastavených účelů i s důvodem', () async {
```

**Účel:** Hlídá čtení zastaveného účelu i s důvodem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jeden zastavený účel s důvodem a počtem dní po lhůtě se přečte celý.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-346d7203ad0538cf"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-346d7203ad0538cf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:158–167`

```dart
test('starší backend pole neposílá ⇒ prázdno, ⛔ ne pád', () async {
```

**Účel:** Hlídá starší server bez pole.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Seznam zastavených je prázdný bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-af0e1cbba36df08a"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-af0e1cbba36df08a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:169–185`

```dart
test('⛔ položka bez důvodu se přeskočí', () async {
```

**Účel:** Hlídá přeskočení položek bez účelu nebo důvodu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze čtyř položek (bez důvodu, bez účelu, s prázdným důvodem, platná) zůstane jen platná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-13dc05052255daa3"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-13dc05052255daa3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/consents_repository_test.dart:187–195`

```dart
test('⛔ rozbitý tvar nepoloží obrazovku', () async {
```

**Účel:** Hlídá rozbitý tvar pole.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text místo seznamu dá prázdný seznam bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/repositories/lhuta_parser_test.dart`

Soubor má 139 řádků (SHA-256 obsahu v LF `6e26c2b37b1f38523a6dbcc83c5f47ab5ace81df7081861dc5656f53d2b91491`). Přidal ho commit `2213e39fe` (19. 9. 2026). Konstanta `_plny` je úplný syntetický blok lhůty. Definic: 16. Testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře od `2213e39fe` (19. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-7264e2c7f7bef8b9"></a>
### `_odpoved`

**ID:** `SYMBOL-7264e2c7f7bef8b9` · **Druh:** funkce · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:15–18`

```dart
Map<String, dynamic> _odpoved(Map<String, dynamic>? lhuta) => <String, dynamic>{
```

**Účel:** Sestaví odpověď souhlasů s volitelným blokem `lhuta`.

**Vstupy:** `lhuta` (`Map?`).

**Výstup:** `Map<String, dynamic>` s prázdnými souhlasy.

**Postup:** Blok přidá, jen když není `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-6e63c420089cfe0f"></a>
### `main`

**ID:** `SYMBOL-6e63c420089cfe0f` · **Druh:** funkce · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:28–139`

```dart
void main() {
```

**Účel:** Registrační kořen testů parseru bloku `lhuta` (lhůta pro obnovení souhlasu, 19. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 11 případů.

**Postup:** Konstanta `_plny` je úplný syntetický blok (zapnuto, délka lhůty, zastavitelné a nikdy nezastavované účely, zbývající dny). Zaregistruje tři skupiny nad `parseLhutaProTest` a `LhutaObnoveni`. Úvodní komentář uvádí pravidlo: když si aplikace není jistá, mlčí a nikdy nestraší zastavením, které server neudělá.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-34b01dde6c5dd60a"></a>
### `main.@group:1`

**ID:** `SYMBOL-34b01dde6c5dd60a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:29–68`

```dart
group('⛔ KDYŽ NEVÍME, MLČÍME', () {
```

**Účel:** Skupina „když nevíme, mlčíme“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-feb311be7331bbf3"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-feb311be7331bbf3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:30–34`

```dart
test('⛔ starší backend blok neposílá ⇒ vypnuto', () {
```

**Účel:** Hlídá starší server bez bloku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lhůta je vypnutá a není o čem mluvit (`maCoRict` nepravdivé).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f12cd584d15b4233"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-f12cd584d15b4233` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:36–48`

```dart
test('🔴 `zapnuto` musí být DOSLOVNÉ true', () {
```

**Účel:** Hlídá, že `zapnuto` musí být doslovné `true`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hodnoty `"true"`, 1, „ano“, `"True"` a prázdná mapa dají vypnuto. Hodnoty prochází cyklus uvnitř jednoho testu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2fc8022f43b0693d"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-2fc8022f43b0693d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:50–56`

```dart
test('⛔ rozbitý tvar ⇒ vypnuto, ⛔ ne pád', () {
```

**Účel:** Hlídá rozbitý tvar.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Blok `null`, text, číslo nebo seznam a odpověď, která není mapa, dají vypnuto bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-06e44a687df0a411"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-06e44a687df0a411` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:58–67`

```dart
test('⛔ zapnuto, ale bez čísel ⇒ ⛔ nemluvit', () {
```

**Účel:** Hlídá zapnutou lhůtu bez čísel.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zapnuto, ale prázdné zbývající dny: `maCoRict` nepravdivé.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-86da6f360c43ea2c"></a>
### `main.@group:2`

**ID:** `SYMBOL-86da6f360c43ea2c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:70–125`

```dart
group('⭐ KDYŽ VÍME, ŘEKNEME TO PŘESNĚ', () {
```

**Účel:** Skupina „když víme, řekneme to přesně“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9869c027f8253fd1"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-9869c027f8253fd1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:71–80`

```dart
test('plný blok se přečte celý', () {
```

**Účel:** Hlídá přečtení plného bloku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Všechna pole odpovídají `_plny` a `maCoRict` je pravdivé.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6b2f38de8a107f03"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-6b2f38de8a107f03` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:82–86`

```dart
test('🔴 `nejmeneDnu` bere NEJKRATŠÍ lhůtu', () {
```

**Účel:** Hlídá, že `nejmeneDnu` bere nejkratší lhůtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z odpočtů 6 a 3 dnů vrátí 3.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-12a55b975052192c"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-12a55b975052192c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:88–96`

```dart
test('⛔ záporný odpočet se srovná na 0', () {
```

**Účel:** Hlídá srovnání záporného odpočtu na 0.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpočet −2 dny dá 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-eb56fda3414d39a3"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-eb56fda3414d39a3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:98–106`

```dart
test('⛔ nečíselná hodnota v odpočtu se přeskočí', () {
```

**Účel:** Hlídá přeskočení nečíselného odpočtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hodnota „brzy“ se vynechá a číselná zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-005641bb1c645aea"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-005641bb1c645aea` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:108–114`

```dart
test('🔴 seznam „nikdy nezastavíme" ⛔ NESMÍ zmizet', () {
```

**Účel:** Hlídá, že seznam „nikdy nezastavíme“ nezmizí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obsahuje péči i integrace třetích stran; komentář uvádí, že jinak by aplikace neměla čím říct, že alarmy běží dál.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ee31ff6109877d6f"></a>
### `main.@group:2.@test:6`

**ID:** `SYMBOL-ee31ff6109877d6f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:116–124`

```dart
test('⛔ appka nemá lhůtu natvrdo — vezme, co pošle server', () {
```

**Účel:** Hlídá, že délka lhůty není zapsaná natvrdo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lhůta 30 dní ze serveru se přečte jako 30.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8bf702b5176806d9"></a>
### `main.@group:3`

**ID:** `SYMBOL-8bf702b5176806d9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:127–138`

```dart
group('⭐ výchozí objekt je TICHÝ', () {
```

**Účel:** Skupina „výchozí objekt je tichý“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-921c63f0ea9b836c"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-921c63f0ea9b836c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/lhuta_parser_test.dart:128–137`

```dart
test('`const LhutaObnoveni()` nic netvrdí', () {
```

**Účel:** Hlídá prázdný `LhutaObnoveni()`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vypnuto, délka a nejmenší počet dní `null`, seznamy a mapa prázdné a `maCoRict` nepravdivé.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/repositories/vydane_odkazy_repository_test.dart`

Soubor má 306 řádků (SHA-256 obsahu v LF `24a205e3dcc8dc55dfbf9589ae995cf0db4b7dba4020f00cc11b000ab109f256`). Přidal ho commit `2213e39fe` (19. 9. 2026) a naposledy ho změnil `066e2c391` (31. 10. 2026). Vznikl spolu s repozitářem vydaných odkazů na report. Definic: 32. Testy celkem: 16 případů.

**Platnost:** Testový kód repozitáře od `2213e39fe` (19. 9. 2026), naposledy změněný v `066e2c391` (31. 10. 2026); testy nejsou součástí APK. Commit `066e2c391` v testu jen nahradil vymyšlenou adresu (logika beze změny); hlídané chování je z `2213e39fe` (19. 9. 2026). Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-39eea9f96ec28809"></a>
### `_PametovyTrezor`

**ID:** `SYMBOL-39eea9f96ec28809` · **Druh:** třída · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:17–62`

```dart
class _PametovyTrezor implements FlutterSecureStorage {
```

**Účel:** Bezpečné úložiště v paměti, které se umí chovat jako rozbité.

**Vstupy:** Pole `data`, `rozbity`.

**Výstup:** Třída implementující `FlutterSecureStorage`.

**Postup:** Při `rozbity` čtení i zápis vyhodí výjimku (zamčené zařízení, poškozené úložiště klíčů).

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Nepřepsané metody jdou přes `noSuchMethod`.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-6f949dc4e31ea445"></a>
### `_PametovyTrezor.read`

**ID:** `SYMBOL-6f949dc4e31ea445` · **Druh:** metoda · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:25–36`

```dart
Future<String?> read({
```

**Účel:** Přečte hodnotu klíče.

**Vstupy:** Pojmenovaný `key` a volby platforem.

**Výstup:** `Future<String?>`.

**Postup:** Při `rozbity` vyhodí výjimku, jinak vrátí `data[key]`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Výjimka při rozbitém úložišti.

**Volající a návaznosti:** `VydaneOdkazyRepository`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-2333e00e8d0470b8"></a>
### `_PametovyTrezor.write`

**ID:** `SYMBOL-2333e00e8d0470b8` · **Druh:** metoda · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:39–55`

```dart
Future<void> write({
```

**Účel:** Zapíše nebo odebere hodnotu klíče.

**Vstupy:** Pojmenované `key`, `value` a volby platforem.

**Výstup:** `Future<void>`.

**Postup:** Při `rozbity` vyhodí výjimku; `null` klíč odebere, jinak hodnotu uloží.

**Vedlejší účinky:** Změna `data`.

**Chyby a meze:** Výjimka při rozbitém úložišti.

**Volající a návaznosti:** `VydaneOdkazyRepository`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-ef8dc3cbea601e88"></a>
### `_PametovyTrezor.noSuchMethod`

**ID:** `SYMBOL-ef8dc3cbea601e88` · **Druh:** metoda · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:61–61`

```dart
dynamic noSuchMethod(Invocation i) => super.noSuchMethod(i);
```

**Účel:** Přesměruje nepoužité metody rozhraní.

**Vstupy:** `i` (`Invocation`).

**Výstup:** `dynamic`.

**Postup:** Zavolá `super.noSuchMethod`, takže sáhne-li repozitář na jinou metodu, test hlasitě selže.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** `NoSuchMethodError`.

**Volající a návaznosti:** Repozitář.

**Čas a souběh:** Synchronní.

<a id="symbol-b7de5204c9c233e9"></a>
### `_FalesnyServer`

**ID:** `SYMBOL-b7de5204c9c233e9` · **Druh:** třída · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:65–102`

```dart
class _FalesnyServer implements Interceptor {
```

**Účel:** Interceptor `Dio`, který odpovídá připraveným JSON bez sítě.

**Vstupy:** `odpoved`, volitelný `chybovyKod`.

**Výstup:** Třída implementující `Interceptor`; seznam `volani` zaznamenává metodu a cestu.

**Postup:** Požadavky vyřizuje sám v `onRequest`.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_repo` a testy.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-f02c56391628d205"></a>
### `_FalesnyServer.new`

**ID:** `SYMBOL-f02c56391628d205` · **Druh:** konstruktor · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:66–66`

```dart
_FalesnyServer(this.odpoved);
```

**Účel:** Konstruktor falešného serveru.

**Vstupy:** `odpoved`.

**Výstup:** Instance `_FalesnyServer`.

**Postup:** Přiřadí pole.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `setUp`.

**Čas a souběh:** Synchronní.

<a id="symbol-170553fef45c40b0"></a>
### `_FalesnyServer.onRequest`

**ID:** `SYMBOL-170553fef45c40b0` · **Druh:** metoda · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:73–93`

```dart
void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
```

**Účel:** Vyřídí požadavek připravenou odpovědí nebo chybou.

**Vstupy:** `options`, `handler`.

**Výstup:** void.

**Postup:** Zapíše metodu a cestu do `volani`; při nastaveném `chybovyKod` požadavek odmítne `DioException` s tímto stavem, jinak ho vyřeší odpovědí 200 s `odpoved`.

**Vedlejší účinky:** Změna `volani`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `Dio`.

**Čas a souběh:** Synchronní.

<a id="symbol-a42dd49fb2cd7cb3"></a>
### `_FalesnyServer.onError`

**ID:** `SYMBOL-a42dd49fb2cd7cb3` · **Druh:** metoda · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:96–97`

```dart
void onError(DioException err, ErrorInterceptorHandler handler) =>
```

**Účel:** Předá chybu dál.

**Vstupy:** `err`, `handler`.

**Výstup:** void.

**Postup:** `handler.next(err)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `Dio`.

**Čas a souběh:** Synchronní.

<a id="symbol-45efab44bd9fdad2"></a>
### `_FalesnyServer.onResponse`

**ID:** `SYMBOL-45efab44bd9fdad2` · **Druh:** metoda · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:100–101`

```dart
void onResponse(Response<dynamic> r, ResponseInterceptorHandler handler) =>
```

**Účel:** Předá odpověď dál.

**Vstupy:** `r`, `handler`.

**Výstup:** void.

**Postup:** `handler.next(r)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `Dio`.

**Čas a souběh:** Synchronní.

<a id="symbol-50007bbb353dac25"></a>
### `_repo`

**ID:** `SYMBOL-50007bbb353dac25` · **Druh:** funkce · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:104–109`

```dart
VydaneOdkazyRepository _repo(_FalesnyServer server, _PametovyTrezor trezor) {
```

**Účel:** Sestaví repozitář vydaných odkazů nad falešným serverem a úložištěm.

**Vstupy:** `server`, `trezor`.

**Výstup:** `VydaneOdkazyRepository`.

**Postup:** Vytvoří `Dio` s interceptorem `server` a předá ho repozitáři; `ApiClient` se nestaví, protože sahá na disk.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-7a53366af8b7b77d"></a>
### `_odkaz`

**ID:** `SYMBOL-7a53366af8b7b77d` · **Druh:** funkce · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:111–127`

```dart
Map<String, dynamic> _odkaz({
```

**Účel:** Sestaví syntetický záznam vydaného odkazu ze serveru.

**Vstupy:** Pojmenované `id`, `stav`, `accessCount`, `expiresAt`.

**Výstup:** `Map<String, dynamic>`.

**Postup:** Pevné období, čas vytvoření, výchozí čas vypršení, žádné zneplatnění ani přístup a prázdné vyloučené zdroje.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-e9fb36d80b24c379"></a>
### `main`

**ID:** `SYMBOL-e9fb36d80b24c379` · **Druh:** funkce · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:129–306`

```dart
void main() {
```

**Účel:** Registrační kořen testů seznamu vydaných odkazů na report (19. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 16 případů.

**Postup:** `setUp` vytvoří falešný server s prázdným seznamem a úložiště. Zaregistruje čtyři skupiny. Úvodní komentář uvádí tři pravidla: stav odkazu určuje server, adresu drží jen telefon (server má jen otisk SHA-256) a zneplatnění nikdy neselže potichu.

**Vedlejší účinky:** Registrace; `setUp` vytvoří náhrady.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c16fb980dbf58348"></a>
### `main.@group:1`

**ID:** `SYMBOL-c16fb980dbf58348` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:138–207`

```dart
group('URL drží telefon, stav drží server', () {
```

**Účel:** Skupina „adresu drží telefon, stav drží server“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-723edf3e5478d2fa"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-723edf3e5478d2fa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:139–150`

```dart
test('zapamatovaná URL se spáruje se záznamem ze serveru', () async {
```

**Účel:** Hlídá spárování zapamatované adresy se záznamem ze serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa uložená k id 7 se objeví u záznamu 7 a odkaz jde sdílet.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-60f0161f242e78d9"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-60f0161f242e78d9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:152–167`

```dart
test('⚠️ odkaz z JINÉHO zařízení ⇒ URL null, ⛔ ale zneplatnit JDE', () async {
```

**Účel:** Hlídá odkaz vydaný jiným zařízením.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa je `null`, sdílet nejde, ale zneplatnit ano.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-16b76399a2c33288"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-16b76399a2c33288` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:169–179`

```dart
test('🪤 rozbitý trezor ⇒ seznam se pořád ukáže (bez URL)', () async {
```

**Účel:** Hlídá rozbité úložiště při načítání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Seznam se ukáže bez adresy a odkaz jde zneplatnit.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-de978c2817d4cbac"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-de978c2817d4cbac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:181–189`

```dart
test('🪤 zápis URL při rozbitém trezoru ⛔ NEHÁZÍ (report je přednější)', () async {
```

**Účel:** Hlídá zápis adresy při rozbitém úložišti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `zapamatujUrl` doběhne bez výjimky (report má přednost).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-244f08d9e981c697"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-244f08d9e981c697` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:191–197`

```dart
test('⛔ nesmysly na vstupu se neukládají', () async {
```

**Účel:** Hlídá neplatný vstup.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Id 0, záporné id a prázdná adresa se neuloží.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ae6a0e2ba5fac613"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-ae6a0e2ba5fac613` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:199–206`

```dart
test('🪤 poškozený JSON v trezoru ⇒ prázdná mapa, ⛔ ne pád', () async {
```

**Účel:** Hlídá poškozený JSON v úložišti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa je `null` bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5c36576f1114dbe3"></a>
### `main.@group:2`

**ID:** `SYMBOL-5c36576f1114dbe3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:209–263`

```dart
group('stav ⭐ počítá SERVER, ⛔ ne appka', () {
```

**Účel:** Skupina „stav počítá server, ne aplikace“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-527695e0082b0588"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-527695e0082b0588` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:210–221`

```dart
test('neznámý stav ⇒ neznamy, ⛔ NIKDY „aktivni"', () async {
```

**Účel:** Hlídá neznámý stav ze serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Stav je `StavOdkazu.neznamy`, nikdy „aktivní“, a zneplatnění se nabídne.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-cf935469e24abf96"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-cf935469e24abf96` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:223–232`

```dart
test('⛔ chybějící `stav` se ⛔ nedopočítává z `expires_at`', () async {
```

**Účel:** Hlídá, že chybějící stav se nedopočítává z data vypršení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Stav je `neznamy`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c89b5ef66e920bfa"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-c89b5ef66e920bfa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:234–245`

```dart
test('vypršelý/zneplatněný ⇒ ⛔ nenabízet sdílení', () async {
```

**Účel:** Hlídá vypršelý a zneplatněný odkaz.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro oba stavy nejde sdílet ani zneplatnit. Oba stavy prochází cyklus uvnitř jednoho testu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-59c4b8c9033670ac"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-59c4b8c9033670ac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:247–253`

```dart
test('⏱️ `zbyva` u vypršelého data je nula, ⛔ ne záporná', () async {
```

**Účel:** Hlídá zbývající dobu u data v minulosti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `zbyva` je nula, ne záporná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-667f40e66cdfc169"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-667f40e66cdfc169` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:255–262`

```dart
test('nečitelné `expires_at` ⇒ `zbyva` = null, ⛔ ne 0', () async {
```

**Účel:** Hlídá nečitelné datum vypršení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `zbyva` je `null` (nevíme), ne 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4a008abf72642840"></a>
### `main.@group:3`

**ID:** `SYMBOL-4a008abf72642840` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:265–288`

```dart
group('odolnost proti divné odpovědi', () {
```

**Účel:** Skupina odolnosti proti divné odpovědi.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4b1bbc3bd61cc63c"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-4b1bbc3bd61cc63c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:266–269`

```dart
test('chybějící pole `odkazy` ⇒ prázdný seznam', () async {
```

**Účel:** Hlídá chybějící pole `odkazy`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek je prázdný seznam.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6768ab826e6fc58a"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-6768ab826e6fc58a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:271–279`

```dart
test('⛔ záznam bez `id` se přeskočí (⛔ nešel by zneplatnit)', () async {
```

**Účel:** Hlídá přeskočení záznamu bez id.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z dvou záznamů zůstane ten s id 2.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7e61b2ce82458151"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-7e61b2ce82458151` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:281–287`

```dart
test('⭐ access_count 0 je VÝSLEDEK, ⛔ ne „nevíme"', () async {
```

**Účel:** Hlídá počet přístupů 0.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `accessCount` je 0 (výsledek, ne „nevíme“).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-12adebba5ffbf9f0"></a>
### `main.@group:4`

**ID:** `SYMBOL-12adebba5ffbf9f0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:290–305`

```dart
group('zneplatnění ⛔ NIKDY potichu', () {
```

**Účel:** Skupina „zneplatnění nikdy potichu“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-12dbc129be0bd634"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-12dbc129be0bd634` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:291–294`

```dart
test('volá revoke endpoint s ID', () async {
```

**Účel:** Hlídá volání koncového bodu zneplatnění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Server zaznamená `POST /api/v1/export/tokens/42/revoke`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-eff6f87447ea0449"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-eff6f87447ea0449` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/repositories/vydane_odkazy_repository_test.dart:296–304`

```dart
test('🔴 chyba serveru ⇒ VYHODÍ (⛔ fail-open je tu zakázaný)', () async {
```

**Účel:** Hlídá, že chyba serveru při zneplatnění vyhodí výjimku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se stavem 500 `zneplatni` vyhodí `DioException`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).
