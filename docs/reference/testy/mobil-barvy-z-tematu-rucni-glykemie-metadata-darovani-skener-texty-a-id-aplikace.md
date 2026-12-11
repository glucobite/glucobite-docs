# Testy mobilu: barvy z tématu, úprava ruční glykémie, metadata darování, skener, texty obrazovek, ID aplikace a návrat nad kartou dávky

[Reference](../README.md) · [Ruční glykémie v Deníku](../mobile/rucni-glykemie-a-texty.md) · [Testy darování](../mobile/darovani-dat-testy.md) · [Skener potravin](../mobile/skener-potravin.md) · [ID aplikace](../mobile/id-aplikace-a-otisk.md) · [Navigace záložek a návrat](../mobile/navigace-zalozek-a-navrat.md) · [Testy světlého režimu](mobil-svetly-rezim-kontrast-a-barvy-z-tematu.md)

Jedenáct testových modulů hlídá obrazovky, texty a kontroly zdroje mobilu: strážce barev zadaných přímo v kódu, úpravu a smazání ruční glykémie v Deníku, metadata darování dat, skener čárových kódů, chybu nečitelných gramů léčby hypa, texty obrazovek a hlášek, ochrany po kontrole vlny, řádek ID aplikace v O aplikaci, návrat Zpět nad kartou dávky a oprávnění v manifestu aplikace. Testy ruční glykémie, karty dávky, léčby hypa a oznámení po jídle jen popisují zobrazení a uložení; výpočty ani prahy nehodnotí.

Mobilní kód na HEAD je shodný s APK 1.47.0+63 a všechny testové soubory této stránky jsou shodné s APK 1.46.2+62. U 10 souborů se některý importovaný modul aplikace mezi 1.46.2+62 a 1.47.0+63 změnil (hlavně převod textů do lokalizací); oddíl souboru to uvádí v platnosti. Řetězce, které testy hledají v souborech aplikace čtených jako text, mají v obou revizích stejný počet výskytů.

Stránka popisuje 230 definic: pomocné třídy a jejich členy, funkce, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty a proměnné souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`

Soubor má 87 řádků (SHA-256 obsahu v LF `c5c4c73a55df8123d6db64b5fb1168cafaa952cf1c7e11782eafdb5ddbf397dc`). Přidal ho commit `01fca8606` (10. 11. 2026). Vznikl spolu s převzetím barev korekce a kontroly odhadu AI z tématu a strážcem barev zadaných přímo v kódu (10. 11. 2026). Konstanta `bileVyjimky` je mapa šesti souborů aplikace s počtem povolených `Colors.white` (bílý text nebo ikona na plné barevné ploše); `_hex` a `_colors` jsou regulární výrazy pro `Color(0x…)` a `Colors.<jméno>`. Definic: 4. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `01fca8606` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už přeskočené APK 1.45.0+59 (`b10ef3b3d`) a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-5197783696107180"></a>
### `_bezKomentaru`

**ID:** `SYMBOL-5197783696107180` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart:38–44`

```dart
String _bezKomentaru(String text) => text .split('\n') .map((r) {
```

**Účel:** Odstraní z textu zdroje řádkové komentáře `//`.

**Vstupy:** `text` (obsah souboru Dart).

**Výstup:** `String` bez části řádku od `//`.

**Postup:** Rozdělí text na řádky, každý zkrátí před první `//` a řádky spojí zpět.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Řeší jen `//`; `//` uvnitř řetězce zkrátí také (pro hledání barev to nevadí).

**Volající a návaznosti:** `main.@test:1`.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-cea14343a4a14d47"></a>
### `main`

**ID:** `SYMBOL-cea14343a4a14d47` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart:46–87`

```dart
void main() {
```

**Účel:** Registrační kořen strážce barev zadaných přímo v kódu (10. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy. Úvodní komentář uvádí, že v `lib/` mimo definici tématu a mimo generované překlady nemají být barvy zadané přímo v kódu; výjimky jsou `Colors.transparent`, vyjmenované `Colors.white` a komentáře. Jde jen o vzhled, ne o výpočty. Významové barvy hlídají jiné testy tématu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-57fea5152aed2ac0"></a>
### `main.@test:1`

**ID:** `SYMBOL-57fea5152aed2ac0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart:47–75`

```dart
test('P5: 0 barev natvrdo v lib/ mimo téma (výjimky zdůvodněné)', () {
```

**Účel:** Hlídá, že v `lib/` mimo téma a překlady nejsou barvy zadané přímo v kódu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Projde rekurzivně všechny soubory `.dart` v `lib/` kromě `lib/core/theme/` a `lib/l10n/`; v textu bez komentářů hledá `Color(0x`, `Colors.<jméno>` mimo `transparent` a počet `Colors.white` nad povolený počet z `bileVyjimky`. Seznam nálezů musí být prázdný.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6944fbc104eed0a5"></a>
### `main.@test:2`

**ID:** `SYMBOL-6944fbc104eed0a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart:77–86`

```dart
test('P5 korekce + odhad AI: tokeny mají PŮVODNÍ hodnoty (z gitu)', () {
```

**Účel:** Hlídá, že tokeny barev korekce a kontroly odhadu AI mají původní hodnoty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SemanticColors.korekceLecbaHypa`, `korekceUpozorneni` a `odhadAiUpozorneni` a jejich odstíny mají hodnoty ARGB dřívějších barev `Colors.lightBlue`, `orange` a `amber` (komentář: dřív zadané přímo v kódu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart`

Soubor má 451 řádků (SHA-256 obsahu v LF `d34fd514bc283eb8ba831700b0bca77f065d0c9e048677a9409e690b7ef23eeb`). Přidal ho commit `85720ba58` (5. 11. 2026). Vznikl spolu s úpravou a smazáním ruční glykémie v Deníku v mobilu i na serveru (5. 11. 2026). Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Testy používají syntetické hodnoty glykémie, které tato stránka číslem neuvádí. Definic: 24. Testy celkem: 16 případů.

**Platnost:** Testový kód repozitáře od `85720ba58` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`, `app_localizations.dart`, `record_history_page.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-cb41b23465eb91a1"></a>
### `_MockDio`

**ID:** `SYMBOL-cb41b23465eb91a1` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:46–46`

```dart
class _MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina synchronizace v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-8d41388854a1320f"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-8d41388854a1320f` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:48–48`

```dart
class _MockConnectivity extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` skupiny synchronizace.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-b253204f0a19b8d5"></a>
### `_vloz`

**ID:** `SYMBOL-b253204f0a19b8d5` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:50–73`

```dart
Future<void> _vloz(AppDatabase db, String uuid, double hodnota, {
```

**Účel:** Vloží do paměťové databáze syntetický záznam glykémie.

**Vstupy:** `db`, `uuid`, `hodnota`; volitelně `zdroj` (výchozí `manual`), `sync` (výchozí `synced`), `kalibrace` a čas `kdy` (výchozí před 30 minutami).

**Výstup:** `Future<void>`.

**Postup:** Zavolá `glucoseReadingDao.insertReading` s uživatelem 1 a zadanými poli.

**Vedlejší účinky:** Zápis do paměťové databáze testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy všech čtyř skupin.

**Čas a souběh:** Asynchronní.

<a id="symbol-5419e8296cd61b02"></a>
### `main`

**ID:** `SYMBOL-5419e8296cd61b02` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:75–451`

```dart
void main() {
```

**Účel:** Registrační kořen testů úpravy a smazání ruční glykémie (5. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 16 případů.

**Postup:** Inicializuje testovací vazbu Flutteru a vypne varování driftu o více databázích. Zaregistruje čtyři skupiny: DAO, čtení hodnoty z textu, synchronizaci a Deník. Úvodní komentář uvádí, že upravit a smazat jde jen ruční záznam (ne CGM ze senzoru ani kalibraci), úprava i smazání čekají ve frontě i offline a potvrzení odeslání úpravy se zapíše jen, když se záznam mezitím nezměnil.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-50465b3503c162c8"></a>
### `main.@group:1`

**ID:** `SYMBOL-50465b3503c162c8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:80–168`

```dart
group('A — DAO', () {
```

**Účel:** Skupina metod DAO ruční glykémie.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** `setUp` otevře paměťovou databázi, `tearDown` ji zavře. Zaregistruje šest testů.

**Vedlejší účinky:** `setUp`/`tearDown` mění paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a49b52e87179b5e7"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-a49b52e87179b5e7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:89–96`

```dart
test('b11_uprava_rucni_hodnoty_jde_do_fronty_2026_11_05', () async {
```

**Účel:** Hlídá, že úprava ruční hodnoty jde do fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `upravitRucni` vrátí `true`, záznam má novou hodnotu, stav `stavCekaOprava` a není smazaný.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c536694217c229e6"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-c536694217c229e6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:98–109`

```dart
test('b11_cgm_ani_kalibraci_upravit_ani_smazat_nejde_2026_11_05', () async {
```

**Účel:** Hlídá, že CGM ani kalibraci upravit ani smazat nejde.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro záznam Libre, Dexcom a kalibraci (cyklus uvnitř testu) vrátí `upravitRucni` i `smazatRucni` `false` a záznam zůstane nesmazaný se stavem `synced`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8fcb3b83024e9dd5"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-8fcb3b83024e9dd5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:111–116`

```dart
test('b11_uprava_odmitnute_hodnoty_ji_posle_znovu_jako_novou_2026_11_05', () async {
```

**Účel:** Hlídá, že úprava odmítnuté hodnoty ji pošle znovu jako novou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam ve stavu `stavOdmitnuto` má po úpravě stav `pending`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-35bb17d858a15392"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-35bb17d858a15392` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:118–138`

```dart
test('b11_smazani_zmizi_z_deniku_a_ceka_na_odeslani_2026_11_05', () async {
```

**Účel:** Hlídá, že smazaná hodnota zmizí z Deníku a čeká na odeslání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Smazaný odeslaný záznam má `isDeleted` a stav `stavCekaSmazani`; v Deníku (`getManualByTimeRange`) ani ve frontě založení (`getPending`) není žádný a `getRucniCekajiciSmazani` vrátí oba smazané.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9f077c595bd54076"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-9f077c595bd54076` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:140–153`

```dart
test('b11_odeslani_zalozeni_neprepise_cekajici_upravu_2026_11_05', () async {
```

**Účel:** Hlídá souběh: potvrzení založení nepřepíše čekající úpravu ani smazání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dva záznamy čekající na založení se upraví a smažou; následné `markSynced` jim nechá stav `stavCekaOprava` a `stavCekaSmazani`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-557af596c2716ea7"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-557af596c2716ea7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:155–167`

```dart
test('b11_potvrzeni_upravy_jen_kdyz_se_mezitim_nezmenila_2026_11_05', () async {
```

**Účel:** Hlídá, že potvrzení úpravy platí, jen když se záznam mezitím nezměnil.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po druhé úpravě během odesílání vrátí `potvrditOdeslaniUpravy` pro odeslanou verzi `false` a stav zůstane čekající; pro aktuální verzi vrátí `true` a stav je `synced`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-19d548b3ab79cd34"></a>
### `main.@group:2`

**ID:** `SYMBOL-19d548b3ab79cd34` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:171–184`

```dart
group('B — hodnota z textu', () {
```

**Účel:** Skupina čtení hodnoty z textu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-851ddd3ccd17135f"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-851ddd3ccd17135f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:172–183`

```dart
test('b11_cteni_hodnoty_2026_11_05', () {
```

**Účel:** Hlídá `hodnotaRucniGlykemieZTextu`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čárka i tečka a mezery kolem čísla dají stejné číslo zaokrouhlené na jedno desetinné místo; přijímá rozsah od 1 do 25 včetně, hodnoty mimo něj, prázdný text, písmena a `NaN` dají `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-536693e7c167fa28"></a>
### `main.@group:3`

**ID:** `SYMBOL-536693e7c167fa28` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:187–326`

```dart
group('C — sync', () {
```

**Účel:** Skupina odesílání úprav a smazání na server.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** `setUp` připraví paměťovou databázi, online připojení a náhradní Dio, jehož `patch` a `delete` zapisují volání a vracejí kód podle klíče záznamu (výchozí 200 a 204, chyby 404 a 409 jako `DioException`); sestaví `SyncService`. `tearDown` službu a databázi zavře. Zaregistruje pět testů.

**Vedlejší účinky:** `setUp`/`tearDown` mění předvolby a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9bb01fe02841039a"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-9bb01fe02841039a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:268–282`

```dart
test('b11_uprava_a_smazani_odejdou_na_server_2026_11_05', () async {
```

**Účel:** Hlídá, že úprava a smazání odejdou na server.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `pushRucniGlykemieZmenyForTest` je mezi voláními PATCH s novou hodnotou a DELETE na cestě ruční glykémie podle klíče; oba záznamy mají stav `synced` a smazaný zůstává smazaný.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-cfd9739304684707"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-cfd9739304684707` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:284–293`

```dart
test('b11_server_zaznam_nezna_upravena_se_posle_jako_nova_2026_11_05', () async {
```

**Účel:** Hlídá, že upravený záznam, který server nezná, se pošle jako nový.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** PATCH vrátí 404; záznam má stav `pending` a novou hodnotu (příště se založí).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1f071bbde40db06c"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-1f071bbde40db06c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:295–303`

```dart
test('b11_uprava_smazaneho_jinde_prijme_smazani_2026_11_05', () async {
```

**Účel:** Hlídá, že úprava záznamu smazaného jinde přijme smazání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** PATCH vrátí 409; záznam je smazaný a ve stavu `synced`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ba8feeebcf202144"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-ba8feeebcf202144` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:305–311`

```dart
test('b11_smazani_ktere_server_nezna_je_hotove_2026_11_05', () async {
```

**Účel:** Hlídá, že smazání, které server nezná, je hotové.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** DELETE vrátí 404; záznam má stav `synced`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ce13dce36abe2bae"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-ce13dce36abe2bae` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:313–325`

```dart
test('b11_bez_spojeni_zustava_ve_fronte_2026_11_05', () async {
```

**Účel:** Hlídá, že bez spojení úprava zůstane ve frontě.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** PATCH vyhodí chybu spojení; záznam zůstane ve stavu `stavCekaOprava`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-12ad64e331c379a3"></a>
### `main.@group:4`

**ID:** `SYMBOL-12ad64e331c379a3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:329–450`

```dart
group('D — Deník', () {
```

**Účel:** Skupina dlaždice ruční glykémie v Deníku (`RucniGlykemieDlazdice`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** `setUp` otevře paměťovou databázi, zaregistruje DAO v `GetIt` a vloží jeden ruční záznam; `tearDown` je uklidí. Lokální funkce `pumpni` střídá skutečné krátké čekání a posun času, `radek` přečte záznam a `otevri` zobrazí dlaždici se zpětným voláním změny. Zaregistruje čtyři widgetové testy.

**Vedlejší účinky:** `setUp`/`tearDown` mění `GetIt` a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-88398be53296c415"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-88398be53296c415` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:377–386`

```dart
testWidgets('b11_tuknuti_nabidne_upravu_a_smazani_2026_11_05', (tester) async {
```

**Účel:** Hlídá, že ťuknutí nabídne úpravu a smazání.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po ťuknutí na hodnotu jsou vidět volby `rucni-glykemie-upravit` a `rucni-glykemie-smazat`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-a60fca94d68d03dc"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-a60fca94d68d03dc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:388–413`

```dart
testWidgets('b11_smazani_jen_po_potvrzeni_2026_11_05', (tester) async {
```

**Účel:** Hlídá smazání jen po potvrzení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** „Smazat“ otevře `AlertDialog`; „Zpět“ nic nesmaže a zpětné volání se nezavolá. Po druhém „Smazat“ a potvrzení je záznam smazaný ve stavu `stavCekaSmazani` a zpětné volání proběhne jednou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-885ad543baea0ac3"></a>
### `main.@group:4.@testWidgets:3`

**ID:** `SYMBOL-885ad543baea0ac3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:415–432`

```dart
testWidgets('b11_uprava_ulozi_novou_hodnotu_2026_11_05', (tester) async {
```

**Účel:** Hlídá, že úprava uloží novou hodnotu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po volbě úpravy, zadání nové hodnoty s čárkou a uložení má záznam novou hodnotu, stav `stavCekaOprava` a zpětné volání proběhne jednou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-4d82ceef0db4678b"></a>
### `main.@group:4.@testWidgets:4`

**ID:** `SYMBOL-4d82ceef0db4678b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b11_rucni_glykemie_uprava_smazani_2026_11_05_test.dart:434–449`

```dart
testWidgets('b11_neplatna_hodnota_se_neulozi_a_rekne_proc_2026_11_05', (tester) async {
```

**Účel:** Hlídá, že neplatná hodnota se neuloží a dialog řekne proč.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po zadání hodnoty mimo rozsah a uložení je vidět `rucni-glykemie-chyba` a záznam má původní hodnotu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart`

Soubor má 461 řádků (SHA-256 obsahu v LF `4735f39a474da1c1e464073eb73806e913526d93928d370f161c2d624f233c79`). Přidal ho commit `7b3792015` (25. 10. 2026) a naposledy ho změnil `f438c1f66` (13. 11. 2026). Vznikl spolu s metadaty dárce v profilu (pohlaví a těhotenství), kategoriemi tělo a cyklus s vlastním souhlasem, základními údaji v jádru, denním intervalem a větami nových kódů (25. 10. 2026); commit z 13. 11. 2026 upravil očekávání odeslaného balíčku, který už není ke stažení. Konstanta `_katalog` je syntetický katalog tří kategorií darování. Definic: 38. Testy celkem: 15 případů.

**Platnost:** Testový kód repozitáře od `7b3792015` (25. 10. 2026), naposledy změněný v `f438c1f66` (13. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.46.1+61 (`e0aa438f1`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`app_localizations.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-c04ff315844dc918"></a>
### `_Api`

**ID:** `SYMBOL-c04ff315844dc918` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:42–75`

```dart
class _Api extends DonationApiClient {
```

**Účel:** Náhradní klient API darování s pevnými odpověďmi.

**Vstupy:** Volitelný uložený interval `ulozenyInterval` z konstruktoru.

**Výstup:** Třída odvozená od `DonationApiClient`; pole `zapnutyInterval` a `zapnuteKategorie` zaznamenají zapnutí.

**Postup:** Přepisuje `getStatus`, `preview` a `enable`; nic neposílá po síti.

**Vedlejší účinky:** Zapisuje pole v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy průvodce darováním.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-c87e458ea8d8cb92"></a>
### `_Api.new`

**ID:** `SYMBOL-c87e458ea8d8cb92` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:43–43`

```dart
_Api({this.ulozenyInterval}) : super(dio: Dio());
```

**Účel:** Konstruktor náhradního klienta.

**Vstupy:** Volitelný `ulozenyInterval`.

**Výstup:** Instance `_Api`.

**Postup:** Uloží interval a předá rodiči nový `Dio` (nepoužitý).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy průvodce.

**Čas a souběh:** Synchronní.

<a id="symbol-14d582dcaec90c54"></a>
### `_Api.getStatus`

**ID:** `SYMBOL-14d582dcaec90c54` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:50–56`

```dart
Future<DonationStatus> getStatus() async => DonationStatus(available: true, reasonCode: 'ok', recipients: const [DonationRecipient(label: 'h', fingerprint: 'ab')], catalog: _katalog, settings: DonationSettings(intervalDays: ulozenyInterval),
```

**Účel:** Vrátí stav darování.

**Vstupy:** Žádné.

**Výstup:** `DonationStatus`: dostupné, syntetický příjemce, katalog `_katalog` a nastavení s uloženým intervalem.

**Postup:** Sestaví pevný objekt.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `DarovaniPruvodcePage` při načtení.

**Čas a souběh:** Asynchronní.

<a id="symbol-061a29d5e1575e6a"></a>
### `_Api.preview`

**ID:** `SYMBOL-061a29d5e1575e6a` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:59–63`

```dart
Future<DonationPreview> preview({
```

**Účel:** Vrátí náhled balíčku.

**Vstupy:** Volitelné kategorie a interval (nepoužité).

**Výstup:** `DonationPreview` s jedním počtem.

**Postup:** Vrátí konstantu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Krok náhledu průvodce.

**Čas a souběh:** Asynchronní.

<a id="symbol-152f78ea3cbe29d6"></a>
### `_Api.enable`

**ID:** `SYMBOL-152f78ea3cbe29d6` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:66–74`

```dart
Future<DonationEnableResult> enable({
```

**Účel:** Zaznamená zapnutí darování.

**Vstupy:** `categories`, `intervalDays`, `consentVersion`.

**Výstup:** `DonationEnableResult` se zapnutím a syntetickým odvolacím kódem.

**Postup:** Uloží interval a kategorie do polí.

**Vedlejší účinky:** Zapisuje pole v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Tlačítko zapnutí v průvodci.

**Čas a souběh:** Asynchronní.

<a id="symbol-fce573dd24fc2a10"></a>
### `_Souhlasy`

**ID:** `SYMBOL-fce573dd24fc2a10` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:77–116`

```dart
class _Souhlasy extends ConsentsRepository {
```

**Účel:** Náhradní repozitář souhlasů s texty a záznamem udělení.

**Vstupy:** `sCyklem` (výchozí `true`) z konstruktoru.

**Výstup:** Třída odvozená od `ConsentsRepository`; seznam `udeleno`.

**Postup:** `getTexts` vrátí text souhlasu s darováním a podle `sCyklem` i text souhlasu s cyklem; `grant` zapíše účel, verzi a otisk textu.

**Vedlejší účinky:** Plní seznam v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy průvodce.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-ea7e74677ac41404"></a>
### `_Souhlasy.new`

**ID:** `SYMBOL-ea7e74677ac41404` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:78–79`

```dart
_Souhlasy({this.sCyklem = true}) : super(apiClient: ConsentsApiClient(dio: Dio()));
```

**Účel:** Konstruktor náhradního repozitáře souhlasů.

**Vstupy:** Volitelné `sCyklem`.

**Výstup:** Instance `_Souhlasy`.

**Postup:** Uloží přepínač a předá rodiči klienta s novým `Dio` (nepoužitý).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy průvodce.

**Čas a souběh:** Synchronní.

<a id="symbol-0764c77c7c721290"></a>
### `_Souhlasy.getTexts`

**ID:** `SYMBOL-0764c77c7c721290` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:85–105`

```dart
Future<ConsentTexts> getTexts({String locale = 'cs'}) async => ConsentTexts(version: 5, locale: 'cs', byPurpose: {
```

**Účel:** Vrátí syntetické texty souhlasů.

**Vstupy:** Volitelné `locale`.

**Výstup:** `ConsentTexts` s účelem `data_donation` a volitelně `data_donation_cycle`.

**Postup:** Sestaví pevné položky; položku cyklu jen při `sCyklem`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Průvodce a obrazovka souhlasu s cyklem.

**Čas a souběh:** Asynchronní.

<a id="symbol-70c3a604c26e5710"></a>
### `_Souhlasy.grant`

**ID:** `SYMBOL-70c3a604c26e5710` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:108–115`

```dart
Future<void> grant(String purpose, {
```

**Účel:** Zaznamená udělení souhlasu.

**Vstupy:** `purpose`, `version`, volitelně `locale` a `textHash`.

**Výstup:** `Future<void>`.

**Postup:** Přidá do `udeleno` řetězec účel, verze a otisk textu.

**Vedlejší účinky:** Plní seznam v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Zapnutí darování v průvodci.

**Čas a souběh:** Asynchronní.

<a id="symbol-cada121b629283b7"></a>
### `_Uloziste`

**ID:** `SYMBOL-cada121b629283b7` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:118–125`

```dart
class _Uloziste extends OdvolaciKodUloziste {
```

**Účel:** Náhradní úložiště odvolacího kódu.

**Vstupy:** Žádné.

**Výstup:** Třída odvozená od `OdvolaciKodUloziste`.

**Postup:** `uloz` a `jeUlozen` vrátí `true`, `smaz` nic nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_otevri`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-d1e79c1fcd1ee076"></a>
### `_Uloziste.uloz`

**ID:** `SYMBOL-d1e79c1fcd1ee076` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:120–120`

```dart
Future<bool> uloz(String kod) async => true;
```

**Účel:** Předstírá uložení kódu.

**Vstupy:** `kod`.

**Výstup:** `Future<bool>` s `true`.

**Postup:** Vrátí `true`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Průvodce po zapnutí.

**Čas a souběh:** Asynchronní.

<a id="symbol-d8c26de4a6c0bf4d"></a>
### `_Uloziste.jeUlozen`

**ID:** `SYMBOL-d8c26de4a6c0bf4d` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:122–122`

```dart
Future<bool> jeUlozen() async => true;
```

**Účel:** Předstírá, že kód je uložený.

**Vstupy:** Žádné.

**Výstup:** `Future<bool>` s `true`.

**Postup:** Vrátí `true`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Průvodce.

**Čas a souběh:** Asynchronní.

<a id="symbol-e2717c0e289ce096"></a>
### `_Uloziste.smaz`

**ID:** `SYMBOL-e2717c0e289ce096` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:124–124`

```dart
Future<void> smaz() async {}
```

**Účel:** Smazání kódu bez činnosti.

**Vstupy:** Žádné.

**Výstup:** `Future<void>`.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Průvodce.

**Čas a souběh:** Asynchronní.

<a id="symbol-2d2b1de23c3de726"></a>
### `_pumpuj`

**ID:** `SYMBOL-2d2b1de23c3de726` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:127–131`

```dart
Future<void> _pumpuj(WidgetTester tester) async {
```

**Účel:** Posune čas widgetového testu po krocích.

**Vstupy:** `tester`.

**Výstup:** `Future<void>`.

**Postup:** Osmkrát zavolá `pump` s posunem 30 ms.

**Vedlejší účinky:** Posouvá čas testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pomocníci a testy souboru.

**Čas a souběh:** Asynchronní.

<a id="symbol-6dc8b85b53aa3fdc"></a>
### `_otevri`

**ID:** `SYMBOL-6dc8b85b53aa3fdc` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:133–155`

```dart
Future<void> _otevri(WidgetTester tester, _Api api, {
```

**Účel:** Zobrazí průvodce darováním s náhradami.

**Vstupy:** `tester`, `api`, volitelně `souhlasy`.

**Výstup:** `Future<void>`.

**Postup:** Nastaví velikost plochy a její obnovu po testu, zobrazí `DarovaniPruvodcePage` v češtině s náhradním API, souhlasy, úložištěm a sdílením bez činnosti a posune čas.

**Vedlejší účinky:** Mění velikost plochy testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy průvodce a souhlasu s cyklem.

**Čas a souběh:** Asynchronní.

<a id="symbol-36b6e95a16adc765"></a>
### `_dale`

**ID:** `SYMBOL-36b6e95a16adc765` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:157–160`

```dart
Future<void> _dale(WidgetTester tester) async {
```

**Účel:** Přejde v průvodci na další krok.

**Vstupy:** `tester`.

**Výstup:** `Future<void>`.

**Postup:** Ťukne na `f9_dale` a posune čas.

**Vedlejší účinky:** Žádné mimo stav widgetu.

**Chyby a meze:** Chybějící tlačítko test ukončí chybou.

**Volající a návaznosti:** Testy průvodce.

**Čas a souběh:** Asynchronní.

<a id="symbol-043e793509551153"></a>
### `_zapni`

**ID:** `SYMBOL-043e793509551153` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:162–171`

```dart
Future<void> _zapni(WidgetTester tester) async {
```

**Účel:** Zaškrtne souhlas a dospělost a zapne darování.

**Vstupy:** `tester`.

**Výstup:** `Future<void>`.

**Postup:** Pro `f9_chk_souhlas` a `f9_chk_dospely` posune na viditelné místo a ťukne; pak ťukne na `f9_zapnout`.

**Vedlejší účinky:** Vyvolá `enable` a `grant` náhrad.

**Chyby a meze:** Chybějící prvek test ukončí chybou.

**Volající a návaznosti:** Testy průvodce.

**Čas a souběh:** Asynchronní.

<a id="symbol-65fd9e424143cfb6"></a>
### `main`

**ID:** `SYMBOL-65fd9e424143cfb6` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:173–461`

```dart
void main() {
```

**Účel:** Registrační kořen testů metadat dárce, intervalu a nových kódů darování (25. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 skupin; celkem 15 případů.

**Postup:** Připraví české lokalizace. Zaregistruje pět skupin v pořadí A (kódy a stavy), B (odeslání odvolání), C (průvodce), E (souhlas s cyklem) a D (profil). Úvodní komentář uvádí, že nové kategorie tělo a cyklus jsou výchozí vypnuté, průvodce nenabízí volbu intervalu, chybějící počet se ukáže jako „?“ a kalkulačka dávky pohlaví ani těhotenství nečte.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-008e1eab57a626da"></a>
### `main.@group:1`

**ID:** `SYMBOL-008e1eab57a626da` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:176–208`

```dart
group('A kódy, stavy, kategorie', () {
```

**Účel:** Skupina kódů, stavů a kategorií.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b97c95c491e23a8c"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-b97c95c491e23a8c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:177–198`

```dart
test('cycle je volitelná, má název; nové kódy mají větu_2026_10_25', () {
```

**Účel:** Hlídá volitelnou kategorii cyklu a věty nových kódů důvodu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `body` a `cycle` jsou volitelné, cyklus má název; osm nových kódů je mezi známými a každý má vlastní větu (cyklus uvnitř testu); stavy balíčku `sent` a `deleted_revoked` mají vlastní text.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d3b52677f7c07a28"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-d3b52677f7c07a28` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:201–207`

```dart
test('balíček „sent" je odeslaný, ⛔ ke stažení, ⛔ „Odeslat teď"' '_2026_10_25', () {
```

**Účel:** Hlídá, že odeslaný balíček není ke stažení ani připravený.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `DonationPackage` se stavem `sent` má `jeOdeslan`, nemá `jeKeStazeni` ani `jePripraven` (komentář: od 13. 11. 2026 server odeslaný balíček smaže).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-80703ed3e84e18c9"></a>
### `main.@group:2`

**ID:** `SYMBOL-80703ed3e84e18c9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:210–251`

```dart
group('B /revocation/send', () {
```

**Účel:** Skupina výsledku odeslání odvolání.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4ece48c303edb860"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-4ece48c303edb860` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:211–224`

```dart
test('nový tvar s počty_2026_10_25', () {
```

**Účel:** Hlídá nový tvar odpovědi s počty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `DonationRevocationSendResult.fromJson` přečte stav odeslání a počty; text obsahuje větu o odeslání a počty smazaných, nenalezených a selhaných.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ee732634a84ab204"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-ee732634a84ab204` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:226–240`

```dart
test('revocation null ⇒ důvod; chybějící počet = „?" (⛔ 0)_2026_10_25', () {
```

**Účel:** Hlídá chybějící odvolání a chybějící počty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez odvolání text obsahuje chybu s větou důvodu; chybějící počty se ukážou jako „?“, ne jako nula.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ee62f53efbb8f221"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-ee62f53efbb8f221` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:242–250`

```dart
test('starší plochý tvar {status} se čte taky_2026_10_25', () {
```

**Účel:** Hlídá čtení staršího plochého tvaru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tvar jen se stavem `already_sent` je odeslaný dříve, bez počtů, a text je věta „už odesláno“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ce2689149c374eab"></a>
### `main.@group:3`

**ID:** `SYMBOL-ce2689149c374eab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:253–287`

```dart
group('C průvodce', () {
```

**Účel:** Skupina průvodce darováním.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c0030af8db5ee978"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-c0030af8db5ee978` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:254–274`

```dart
testWidgets('⛔ volba intervalu; nový dárce posílá 1; jádro v náhledu' '_2026_10_25', (tester) async {
```

**Účel:** Hlídá, že průvodce nenabízí volbu intervalu, nový dárce posílá 1 a náhled ukazuje jádro.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kategorie tělo a cyklus jsou výchozí vypnuté (cyklus uvnitř testu); krok intervalu ukazuje jen denní interval bez `ChoiceChip`; náhled má prvek základních údajů a zapnutí pošle `kDonationWizardInterval`, který je 1.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-8ec66028fd85cca5"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-8ec66028fd85cca5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:276–286`

```dart
testWidgets('stávající uložený interval 7 se nemění_2026_10_25', (tester) async {
```

**Účel:** Hlídá, že uložený interval stávajícího dárce se nemění.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S uloženým intervalem 7 pošle zapnutí po projití všech kroků interval 7.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-7605f074241860a2"></a>
### `main.@group:4`

**ID:** `SYMBOL-7605f074241860a2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:289–386`

```dart
group('E samostatný souhlas pro cyklus', () {
```

**Účel:** Skupina samostatného souhlasu pro cyklus.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Lokální funkce `zapniCyklus` přepne kategorii cyklu. Zaregistruje čtyři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5ee9554f505ff32d"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-5ee9554f505ff32d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:297–303`

```dart
testWidgets('server bez účelu ⇒ kategorie cyklus skrytá_2026_10_25', (tester) async {
```

**Účel:** Hlídá, že bez účelu na serveru je kategorie cyklu skrytá.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se souhlasy bez textu cyklu chybí přepínač cyklu a přepínač těla je vidět.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-f39a43633b61bf42"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-f39a43633b61bf42` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:305–334`

```dart
testWidgets('zapnutí cyklu ⇒ obrazovka souhlasu; bez zaškrtnutí ⛔; ' 'po souhlasu se udělí i data_donation_cycle_2026_10_25', (tester) async {
```

**Účel:** Hlídá obrazovku souhlasu s cyklem a udělení souhlasu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zapnutí cyklu ukáže text souhlasu; tlačítko souhlasu je bez zaškrtnutí neaktivní. Po zaškrtnutí a souhlasu je cyklus zapnutý; po zapnutí darování obsahují udělené souhlasy `data_donation_cycle` a kategorie cyklu je zapnutá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-a7c008c35a759564"></a>
### `main.@group:4.@testWidgets:3`

**ID:** `SYMBOL-a7c008c35a759564` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:336–361`

```dart
testWidgets('„Zpět" ze souhlasu ⇒ cyklus zůstane vypnutý_2026_10_25', (tester) async {
```

**Účel:** Hlídá, že „Zpět“ ze souhlasu nechá cyklus vypnutý.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po „Zpět“ je přepínač cyklu vypnutý; po zapnutí darování není udělen souhlas s cyklem a kategorie cyklu je vypnutá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-26db43939ccddb85"></a>
### `main.@group:4.@testWidgets:4`

**ID:** `SYMBOL-26db43939ccddb85` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:363–385`

```dart
testWidgets('text souhlasu chybí ⇒ věta, tlačítko zašedlé_2026_10_25', (tester) async {
```

**Účel:** Hlídá chybějící text souhlasu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SouhlasCyklusPage` bez textu ukáže větu o chybějícím souhlasu a tlačítko je neaktivní; kód `cycle_consent_missing` má vlastní větu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-d550e544eab78a98"></a>
### `main.@group:5`

**ID:** `SYMBOL-d550e544eab78a98` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:388–460`

```dart
group('D profil: pohlaví a těhotenství', () {
```

**Účel:** Skupina polí pohlaví a těhotenství v profilu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Lokální funkce `pole` sestaví `PohlaviTehotenstviPole` se zadaným zobrazením a hodnotami. Zaregistruje tři widgetové testy a jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3de38970a073f0e8"></a>
### `main.@group:5.@testWidgets:1`

**ID:** `SYMBOL-3de38970a073f0e8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:410–419`

```dart
testWidgets('starší server ⇒ nic; jinak volitelné s vysvětlením' '_2026_10_25', (tester) async {
```

**Účel:** Hlídá, že starší server pole nemá a jinak jsou volitelná s vysvětlením.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez zobrazení blok chybí; se zobrazením jsou vidět obě pole a vysvětlení.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-7b3cd0f4efc6d69c"></a>
### `main.@group:5.@testWidgets:2`

**ID:** `SYMBOL-7b3cd0f4efc6d69c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:421–429`

```dart
testWidgets('„muž" ⇒ těhotenství skryté a posílá se null_2026_10_25', (tester) async {
```

**Účel:** Hlídá, že u „muž“ je těhotenství skryté a posílá se `null`.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pole těhotenství chybí; `tehotenstviKOdeslani` vrátí pro muže `null`, pro ženu a bez pohlaví zadanou hodnotu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-3cd1f0bb791229b6"></a>
### `main.@group:5.@testWidgets:3`

**ID:** `SYMBOL-3cd1f0bb791229b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:431–438`

```dart
testWidgets('neznámá hodnota ze serveru ⇒ „Neuvedeno", ⛔ pád' '_2026_10_25', (tester) async {
```

**Účel:** Hlídá, že neznámá hodnota ze serveru ukáže „Neuvedeno“ bez pádu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S neznámými kódy pohlaví i těhotenství je „Neuvedeno“ vidět dvakrát.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-8ce4f9676bf3ff2f"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-8ce4f9676bf3ff2f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/darovani_metadata_2026_10_25_test.dart:440–459`

```dart
test('⛔ kalkulačka dávky pohlaví ani těhotenství nečte_2026_10_25', () {
```

**Účel:** Hlídá, že kód dávky pohlaví ani těhotenství nečte.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Projde soubory `.dart` v `lib/`, jejichž cesta obsahuje `bolus`, `kalkula`, `calculator` nebo `iob`, a hledá `pregnancy`, `sex` v uvozovkách a `pohlavi`; nálezy musí být prázdné.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart`

Soubor má 190 řádků (SHA-256 obsahu v LF `719427e225c260221dc2da2ec89ba86168014a024c795a06b5a5c80ed71e7cff`). Přidal ho commit `1c52e4be0` (30. 10. 2026). Vznikl spolu s výměnou skeneru čárových kódů za ZXing (`flutter_zxing`) místo `mobile_scanner` s Google ML Kit (commit z 30. 10. 2026, testy datované 31. 10. 2026). Konstanta `_skener` je cesta ke stránce skeneru. Úvodní komentář uvádí důvod (licence) a podmínku, že stejný kód dá stejný řetězec EAN. Definic: 15. Testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře od `1c52e4be0` (30. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`app_localizations.dart`, `app_localizations_cs.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-2347c1a78295cd22"></a>
### `_bezKomentaru`

**ID:** `SYMBOL-2347c1a78295cd22` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:29–31`

```dart
String _bezKomentaru(String s) => s .replaceAll(RegExp(r'/\*.*?\*/', dotAll: true), ' ') .replaceAll(RegExp(r'//[^\n]*'), ' ');
```

**Účel:** Odstraní z textu zdroje Dart komentáře `/* … */` a `// …`.

**Vstupy:** `s` (obsah souboru).

**Výstup:** `String` s komentáři nahrazenými mezerou.

**Postup:** Dva regulární výrazy: blokové komentáře (přes řádky) a řádkové komentáře.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** `//` uvnitř řetězce bere také jako komentář.

**Volající a návaznosti:** `main.@group:1.@test:4`.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-9bd9b86c2f8519b1"></a>
### `_bezHashKomentaru`

**ID:** `SYMBOL-9bd9b86c2f8519b1` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:34–37`

```dart
String _bezHashKomentaru(String s) => s .split('\n') .map((r) => r.replaceFirst(RegExp(r'#.*$'), '')) .join('\n');
```

**Účel:** Odstraní komentáře `#` z řádků konfiguračního souboru.

**Vstupy:** `s` (obsah souboru).

**Výstup:** `String` s řádky bez části od `#`.

**Postup:** Každý řádek zkrátí před prvním `#` a řádky spojí zpět.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `main.@group:1.@test:1`.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-97f54855545d834a"></a>
### `main`

**ID:** `SYMBOL-97f54855545d834a` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:39–190`

```dart
void main() {
```

**Účel:** Registrační kořen testů skeneru ZXing místo Google ML Kit (31. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 9 případů.

**Postup:** Zaregistruje tři skupiny: žádný ML Kit v aplikaci, stejný kód dá stejný řetězec EAN a srozumitelná věta, když se kamera nespustí. Úvodní komentář uvádí, že sken EAN je vstupem cesty k potravině, a proto se kód předává doslova; katalog, porce ani dávka se nemění.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-50ea334350142acf"></a>
### `main.@group:1`

**ID:** `SYMBOL-50ea334350142acf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:40–124`

```dart
group('RUN4-ZX: žádný Google ML Kit v aplikaci', () {
```

**Účel:** Skupina „žádný Google ML Kit v aplikaci“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-28c4725a14033855"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-28c4725a14033855` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:41–56`

```dart
test('pubspec.yaml: mobile_scanner pryč, flutter_zxing je ' 'zaznamenano_2026_10_31', () {
```

**Účel:** Hlídá závislosti v `pubspec.yaml`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V textu bez komentářů `#` není závislost `mobile_scanner` ani nic s `google_mlkit` a je závislost `flutter_zxing`.

**Vedlejší účinky:** Čtení souboru projektu jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c2502d4bc323540f"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-c2502d4bc323540f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:58–72`

```dart
test('pubspec.lock: žádný balíček s ML Kit ani mobile_scanner ' 'zamek_2026_10_31', () {
```

**Účel:** Hlídá zámek závislostí `pubspec.lock`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Mezi jmény balíčků není `mobile_scanner` ani balíček obsahující `mlkit` a je `flutter_zxing`.

**Vedlejší účinky:** Čtení souboru projektu jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-15cb10c49ebfc59c"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-15cb10c49ebfc59c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:74–105`

```dart
test('Android (gradle, proguard, manifest): žádné zbytky ML Kit ' 'android_2026_10_31', () {
```

**Účel:** Hlídá, že v konfiguraci Androidu nezůstaly zbytky ML Kit.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Projde šest souborů (Gradle, vlastnosti, pravidla ProGuard, manifest; chybějící přeskočí) a hledá řádky s `mlkit`, `mobile_scanner`, `gms.vision` nebo `play-services-vision`; nálezy musí být prázdné.

**Vedlejší účinky:** Čtení souborů projektu jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9e45f92de2ca2a67"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-9e45f92de2ca2a67` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:107–123`

```dart
test('skener: import ZXing, žádný mobile_scanner, chyba kamery ' 'se zpracuje zdroj_2026_10_31', () {
```

**Účel:** Hlídá zdroj stránky skeneru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez komentářů zdroj neimportuje `mobile_scanner`, importuje `flutter_zxing`, obsahuje `onControllerCreated` (zachycení chyby startu kamery) a `kodZeSkenu(`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4f207ae9a256ed06"></a>
### `main.@group:2`

**ID:** `SYMBOL-4f207ae9a256ed06` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:126–150`

```dart
group('RUN4-ZX: stejný kód ⇒ stejný řetězec EAN (parita)', () {
```

**Účel:** Skupina „stejný kód dá stejný řetězec EAN“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-cc71823e5e752736"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-cc71823e5e752736` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:127–142`

```dart
test('platný kód jde dál DOSLOVA, bez normalizace ' 'ean_beze_zmeny_2026_10_31', () {
```

**Účel:** Hlídá, že platný kód jde dál doslova, bez normalizace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro osm syntetických vzorků (EAN-13, EAN-13 s úvodní nulou, UPC-A, EAN-8, UPC-E, úvodní nuly, kód s mezerou na začátku a QR s adresou na vyhrazené doméně) vrátí `kodZeSkenu(platny: true, …)` přesně vstupní text (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-24eae70259e452ca"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-24eae70259e452ca` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:144–149`

```dart
test('neplatné čtení nebo prázdný text ⇒ nic (jako dřív rawValue == ' 'null) neplatny_2026_10_31', () {
```

**Účel:** Hlídá, že neplatné čtení nebo chybějící text nedá nic.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `kodZeSkenu` vrátí `null` pro neplatné čtení s textem, pro platné bez textu i pro neplatné bez textu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ece11a36da64bf45"></a>
### `main.@group:3`

**ID:** `SYMBOL-ece11a36da64bf45` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:152–189`

```dart
group('RUN4-ZX / DK11: kamera se nespustila ⇒ uživatel ví proč', () {
```

**Účel:** Skupina vět, když se kamera nespustí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Připraví české lokalizace. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-047d9792aa86efe8"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-047d9792aa86efe8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:155–167`

```dart
test('odepřený přístup ke kameře má vlastní větu ' 'kamera_odeprena_2026_10_31', () {
```

**Účel:** Hlídá vlastní větu pro odepřený přístup ke kameře.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `popisChybyKamery` pro výjimku s `CameraAccessDenied` vrátí `barcodeCameraDenied`; `jeOdeprenaKamera` pozná i variantu bez dotazu a jinou výjimku za odepření nepovažuje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2f00c152356bb13f"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-2f00c152356bb13f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:169–174`

```dart
test('jiná chyba kamery se ukáže i s důvodem ' 'kamera_chyba_2026_10_31', () {
```

**Účel:** Hlídá, že jiná chyba kamery se ukáže s důvodem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text obsahuje zprávu výjimky a není větou o odepřeném přístupu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9eb9569d4c8aed8f"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-9eb9569d4c8aed8f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/food/run4_zx_zxing_misto_ml_kit_2026_10_31_test.dart:176–188`

```dart
test('žádná kamera / nespustila se včas ⇒ věta, ne prázdno ' 'kamera_zadna_2026_10_31', () {
```

**Účel:** Hlídá větu, když kamera chybí nebo se nespustila včas.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `null` vrátí `barcodeCameraUnavailable` (neprázdný text); ve všech podporovaných jazycích jsou věty o odepření, nedostupnosti a otevření nastavení neprázdné a věta chyby obsahuje předaný důvod (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart`

Soubor má 144 řádků (SHA-256 obsahu v LF `2f16ed0aa9fe1ed82c3042279d9300a93a24b4a14eccca02555528d0ad22a3da`). Přidal ho commit `5ce11cc20` (31. 10. 2026). Vznikl spolu s chybou u pole gramáže léčby hypa místo tichého uložení a s desetinnou čárkou v textu upozornění po jídle (31. 10. 2026). Úvodní komentář uvádí, že podmínky upozornění, plánování, kanály ani alarmy se netestují ani nemění, jen formát čísla v textu. Definic: 11. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `5ce11cc20` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`localized_number.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-1ef2108e8f5d4317"></a>
### `_zdroj`

**ID:** `SYMBOL-1ef2108e8f5d4317` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:30–30`

```dart
String _zdroj(String cesta) => File(cesta).readAsStringSync();
```

**Účel:** Přečte soubor aplikace jako text.

**Vstupy:** Cesta k souboru relativně ke složce `mobile/`.

**Výstup:** `String` obsahu souboru.

**Postup:** `File(cesta).readAsStringSync()`.

**Vedlejší účinky:** Čtení souboru z disku.

**Chyby a meze:** Chybějící soubor vyhodí výjimku čtení a test selže.

**Volající a návaznosti:** `main.@group:1.@test:4`.

**Čas a souběh:** Synchronní čtení.

<a id="symbol-91c0c5c63f8d0d4e"></a>
### `main`

**ID:** `SYMBOL-91c0c5c63f8d0d4e` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:32–144`

```dart
void main() {
```

**Účel:** Registrační kořen testů gramáže léčby hypa a čísel v upozornění po jídle (31. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 7 případů.

**Postup:** Zaregistruje dvě skupiny. Úvodní komentář uvádí, že neplatný text gramáže se dřív potichu uložil jako „gramáž neznámá“; nově je u pole chyba a uložení je zablokované, prázdné pole zůstává „neuvedeno“ a platí čárka i tečka. Text upozornění po jídle má mít čísla s čárkou.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-effc21d9e4116432"></a>
### `main.@group:1`

**ID:** `SYMBOL-effc21d9e4116432` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:33–69`

```dart
group('A. DK11 — gramáž léčby hypo', () {
```

**Účel:** Skupina gramáže léčby hypa (`chybaGramuLecbyHypo`, `gramyLecbyHypoZTextu`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4508a070eb20f402"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-4508a070eb20f402` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:34–40`

```dart
test('carka_i_tecka_stejne_cislo_2026_10_31', () {
```

**Účel:** Hlídá, že čárka i tečka dají stejné číslo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro text s čárkou i s tečkou vrátí `chybaGramuLecbyHypo` `null` a `gramyLecbyHypoZTextu` stejné číslo; mezery kolem čísla se ořežou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-74c8f18c2e7a4d5b"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-74c8f18c2e7a4d5b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:42–48`

```dart
test('prazdne_je_neuvedeno_jako_drive_2026_10_31', () {
```

**Účel:** Hlídá, že prázdné pole je „neuvedeno“ jako dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdný text, mezery i `null` nejsou chyba a převod vrátí `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7f0ba19e7933334f"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-7f0ba19e7933334f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:50–54`

```dart
test('nesmysl_neni_tiche_null_ale_chyba_pole_2026_10_31', () {
```

**Účel:** Hlídá, že nesmyslný text je chyba pole, ne tiché `null`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro šest neplatných textů (písmena, nula, záporné číslo, dvě oddělovací znaménka, čárka na konci, číslo s jednotkou) vrátí `chybaGramuLecbyHypo` hodnotu různou od `null` (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1cfa7c04b80f925e"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-1cfa7c04b80f925e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:56–68`

```dart
test('oba_editory_pouzivaji_kontrolu_a_neuklada_potichu_2026_10_31', () {
```

**Účel:** Hlídá, že oba editory gramáže používají kontrolu a neukládají potichu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve zdroji `rescue_items_page.dart` a `rescue_step.dart` (cyklus uvnitř testu) není `double.tryParse(_grams`, je `errorText: chybaGramuLecbyHypo(` a volání obou funkcí a chybí dřívější komentář o záměru.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-82d1f0fa4eaa8cdd"></a>
### `main.@group:2`

**ID:** `SYMBOL-82d1f0fa4eaa8cdd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:71–143`

```dart
group('B. Upozornění po jídle — čárka, hraniční vstupy', () {
```

**Účel:** Skupina textu upozornění po jídle (`NotificationService.buildPostMealAlertText`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Nastaví pevný čas „teď“. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8b6b1d45115fef8b"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-8b6b1d45115fef8b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:74–97`

```dart
test('cerstve_cisla_s_carkou_hodnota_stejna_2026_10_31', () {
```

**Účel:** Hlídá desetinnou čárku v čerstvém upozornění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro úroveň hypo a high se syntetickými hodnotami obsahuje titulek hodnotu CGM s čárkou a tělo dávku s čárkou; u high titulek uvádí i dobu od jídla s čárkou. Tělo u hypo má přesné znění včetně výzvy k záchranným sacharidům.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5b9279d2fc09a351"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-5b9279d2fc09a351` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:99–110`

```dart
test('stary_zaznam_davka_s_carkou_2026_10_31', () {
```

**Účel:** Hlídá čárku ve starém záznamu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění k jídlu starému 48 hodin je označené jako zastaralé (`isStale`) a tělo uvádí hodnotu CGM i dávku s čárkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-413ea0896fad6a4b"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-413ea0896fad6a4b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo3_2026_10_31_test.dart:112–142`

```dart
test('hranicni_vstupy_bez_vyjimky_2026_10_31', () {
```

**Účel:** Hlídá, že hraniční vstupy nevyhodí výjimku a nemají desetinnou tečku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vnořenými cykly uvnitř testu projde čtyři úrovně (včetně neznámé), tři dávky (i chybějící), čtyři hodnoty CGM a pět časů jídla (i chybějící a starý 400 dní); titulek i tělo nejsou prázdné, neobsahují tečku mezi číslicemi a u chybějící dávky tělo obsahuje „?“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart`

Soubor má 313 řádků (SHA-256 obsahu v LF `c0d083303b22fa236d8a1f6d13e0c629ad5f6cba102a73b2e5fc654d20da1560`). Přidal ho commit `1d4fc0e26` (31. 10. 2026). Vznikl spolu s opravami obrazovek z 31. 10. 2026 (katalog léčby hypa po přihlášení, karta dávky nad lištou, konec seznamu Menu, desetinná čárka a Shrnutí průvodce). Konstanta `_fabKey` je klíč náhradního tlačítka „+“. Importuje sdílené pomocníky `test/helpers/mock_sync_service.dart` a `test/helpers/mock_user_settings_service.dart`. Definic: 17. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `1d4fc0e26` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`libre_link_up_service.dart`, `sync_service.dart`, `app_localizations.dart`, `wizard_cubit.dart`, `meal_insight_card.dart`, `rescue_dialog.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-3f321059e47404f8"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-3f321059e47404f8` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:51–51`

```dart
class _MockConnectivity extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-e301242237f5fa60"></a>
### `_MockRescueApi`

**ID:** `SYMBOL-e301242237f5fa60` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:53–53`

```dart
class _MockRescueApi extends Mock implements RescueItemsApiClient {}
```

**Účel:** Náhrada `RescueItemsApiClient` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-822fcb9082e0d70f"></a>
### `_MockAuth`

**ID:** `SYMBOL-822fcb9082e0d70f` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:55–55`

```dart
class _MockAuth extends Mock implements AuthRepository {}
```

**Účel:** Náhrada `AuthRepository` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-5e28cfdb7866b01f"></a>
### `_MockNotifier`

**ID:** `SYMBOL-5e28cfdb7866b01f` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:57–57`

```dart
class _MockNotifier extends Mock implements AppSettingsNotifier {}
```

**Účel:** Náhrada `AppSettingsNotifier` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-d32151626a4749d6"></a>
### `_MockProfile`

**ID:** `SYMBOL-d32151626a4749d6` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:59–59`

```dart
class _MockProfile extends Mock implements ProfileRepository {}
```

**Účel:** Náhrada `ProfileRepository` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a testy v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-4277a0e1713758e5"></a>
### `_lokalizovane`

**ID:** `SYMBOL-4277a0e1713758e5` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:63–68`

```dart
Widget _lokalizovane(Widget home) => MaterialApp(locale: const Locale('cs'), localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: home);
```

**Účel:** Obalí obrazovku do `MaterialApp` pro widgetový test.

**Vstupy:** Widget k zobrazení.

**Výstup:** `Widget` (`MaterialApp` s lokalizacemi aplikace).

**Postup:** Sestaví `MaterialApp` s lokalizačními delegáty a podporovanými jazyky aplikace a se zadaným obsahem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy léčby hypa, ukazatele TIR, ruční glykémie a Shrnutí.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-dad480883bcf23b2"></a>
### `main`

**ID:** `SYMBOL-dad480883bcf23b2` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:70–313`

```dart
void main() {
```

**Účel:** Registrační kořen testů obrazovek z 31. 10. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny a 3 testy; celkem 7 případů.

**Postup:** Inicializuje testovací vazbu Flutteru. Zaregistruje tři skupiny a tři samostatné widgetové testy. Úvodní komentář uvádí, že dialog léčby hypa zůstával u výchozích položek, list karty dávky byl ve vnořeném navigátoru, seznam Menu sahal pod „+“, ukazatel TIR měl tečku a Shrnutí nemělo další řádky; výpočet dávky se nemění.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-993dae082ac3bd01"></a>
### `main.@group:1`

**ID:** `SYMBOL-993dae082ac3bd01` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:74–142`

```dart
group('⭐ N5 — Léčba hypo po přihlášení ukáže položky ze serveru', () {
```

**Účel:** Skupina dialogu léčby hypa po přihlášení.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** `setUp` připraví paměťovou databázi, náhradní API katalogu, offline připojení, synchronizaci a `RescueCatalogService` v `GetIt`; `tearDown` je uklidí. Zaregistruje dva widgetové testy.

**Vedlejší účinky:** `setUp`/`tearDown` mění `GetIt`, předvolby a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f3a7b54bfb2e9a27"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-f3a7b54bfb2e9a27` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:103–129`

```dart
testWidgets('prazdna_cache_dialog_se_prekresli_katalogem_2026_10_31', (tester) async {
```

**Účel:** Hlídá, že s prázdnou mezipamětí se dialog překreslí katalogem ze serveru.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** API vrátí jednu syntetickou položku; po zobrazení `RescueDialog` je vidět položka ze serveru, ne výchozí „Kostky cukru“, a chybí upozornění na nenačtený katalog.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-1238ea5e489a2892"></a>
### `main.@group:1.@testWidgets:2`

**ID:** `SYMBOL-1238ea5e489a2892` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:131–141`

```dart
testWidgets('server_nedostupny_obecne_polozky_rekne_proc_dk11_2026_10_31', (tester) async {
```

**Účel:** Hlídá, že při nedostupném serveru dialog ukáže obecné položky a řekne proč.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** API vyhodí výjimku; dialog ukáže výchozí položku a upozornění `rescue_katalog_nenacten`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-c21285804f40bb96"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-c21285804f40bb96` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:145–179`

```dart
testWidgets('N8 — karta dávky v kořenovém navigátoru (nad lištou a „+")_2026_10_31', (tester) async {
```

**Účel:** Hlídá, že list karty dávky se otevře v kořenovém navigátoru (nad lištou a „+“).

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve vnořeném navigátoru tlačítko otevře `MealInsightCard.otevritList`; list je vidět a jeho navigátor je kořenový navigátor aplikace.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-f277ef46024cd431"></a>
### `main.@group:2`

**ID:** `SYMBOL-f277ef46024cd431` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:182–225`

```dart
group('N9 — Menu: pod „+" v klidu žádný řádek', () {
```

**Účel:** Skupina konce seznamu Menu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** `setUp` zaregistruje náhrady přihlášení a nastavení v `GetIt`, `tearDown` je uklidí. Zaregistruje jeden widgetový test.

**Vedlejší účinky:** `setUp`/`tearDown` mění `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-86841517f4b68022"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-86841517f4b68022` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:192–224`

```dart
testWidgets('menu_seznam_konci_nad_fab_2026_10_31', (tester) async {
```

**Účel:** Hlídá, že seznam Menu končí nad tlačítkem „+“.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na ploše 400 × 800 s `MenuPage` v `GoRouter`, náhradním „+“ a lištou je spodní okraj `ListView` nejvýš na horním okraji „+“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-bd1828af6b154ee3"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-bd1828af6b154ee3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:228–238`

```dart
testWidgets('N10 — TIR v cs s desetinnou čárkou_2026_10_31', (tester) async {
```

**Účel:** Hlídá desetinnou čárku v ukazateli TIR v češtině.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `TirBar` se syntetickými procenty ukáže podíl s čárkou a ne s tečkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-6f93241228aeeadf"></a>
### `main.@testWidgets:3`

**ID:** `SYMBOL-6f93241228aeeadf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:240–247`

```dart
testWidgets('N10 — ruční glykémie: rychlé volby s čárkou_2026_10_31', (tester) async {
```

**Účel:** Hlídá desetinnou čárku v rychlých volbách ruční glykémie.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ManualGlucoseEntryPage` má volbu `ChoiceChip` s čárkou a žádnou s tečkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-935c761c37ef333f"></a>
### `main.@group:3`

**ID:** `SYMBOL-935c761c37ef333f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:250–312`

```dart
group('N16 — Shrnutí ukáže i další kroky průvodce', () {
```

**Účel:** Skupina Shrnutí průvodce s dalšími kroky.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden widgetový test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e062144488b0e4b8"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-e062144488b0e4b8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_obrazovky_2026_10_31_test.dart:251–311`

```dart
testWidgets('shrnuti_isf_hypo_zasoby_termin_hodinky_2026_10_31', (tester) async {
```

**Účel:** Hlídá, že Shrnutí ukáže ISF, položky léčby hypa, počet zásob, termín kontroly a stav hodinek.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Sestaví `WizardCubit` s náhradami a `SummaryStep` s náhradními funkcemi stavu a dalších údajů (`dalsiLoader`); na obrazovce je ISF s čárkou, syntetická položka léčby hypa, „Položek: 3“, datum kontroly a u hodinek „nezjištěno“ (nezjištěné se liší od nevyplněného).

**Vedlejší účinky:** Mění paměťové předvolby; na konci zavře cubit.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart`

Soubor má 350 řádků (SHA-256 obsahu v LF `f05c9c65e0560d80db48b4e5cc7638792da70e6c037b646fb137cdb3d0b1ce46`). Přidal ho commit `1d4fc0e26` (31. 10. 2026). Vznikl spolu s opravami textů a čistých funkcí z 31. 10. 2026 po nálezech z návodu aplikace (aktivní inzulin, jméno v Menu, bazál, čárka, připomínka tlaku, pero a NFC, Dexcom, „Co teď?“, uvítání, kompletnost exportu, Health Connect, čas senzoru a věta serveru při registraci). Testy obsahují syntetické e-mailové adresy na vyhrazené doméně, které tato stránka neuvádí. Definic: 35. Testy celkem: 23 případů.

**Platnost:** Testový kód repozitáře od `1d4fc0e26` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sensor_session_service.dart`, `app_localizations.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-ccbf0bb1771fade5"></a>
### `_MockDio`

**ID:** `SYMBOL-ccbf0bb1771fade5` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:39–39`

```dart
class _MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina Health Connect v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-b9f533d310e5cce2"></a>
### `main`

**ID:** `SYMBOL-b9f533d310e5cce2` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:41–350`

```dart
void main() {
```

**Účel:** Registrační kořen testů textů a čistých funkcí z 31. 10. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 10 skupin a 3 testy; celkem 23 případů.

**Postup:** Připraví české a anglické lokalizace. Zaregistruje deset skupin a tři samostatné testy. Úvodní komentář uvádí, že výpočet dávky ani vstupy se tu netestují.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8398bb55db6e7e13"></a>
### `main.@group:1`

**ID:** `SYMBOL-8398bb55db6e7e13` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:45–61`

```dart
group('⭐ N2 — věta pod „Aktivní inzulín" sedí s výpočtem', () {
```

**Účel:** Skupina věty pod „Aktivní inzulín“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5c8265af40b4369d"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-5c8265af40b4369d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:46–51`

```dart
test('text_odecita_cele_iob_2026_10_31', () {
```

**Účel:** Hlídá, že věta říká odečtení celého aktivního inzulinu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `run5IobPrirazenoOdecteno` obsahuje předané množství s jednotkou a „celý aktivní inzulín“ a neobsahuje „neodečteno“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-195f9bf79ce2e8d0"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-195f9bf79ce2e8d0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:53–60`

```dart
test('karta_davky_uz_nerika_neodecteno_2026_10_31', () {
```

**Účel:** Hlídá, že karta dávky už neříká „neodečteno“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj `meal_insight_card.dart` neobsahuje dřívější zápis věty (pomlčka jako escape) a používá `run5IobPrirazenoOdecteno`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-20514db5fc4d64b3"></a>
### `main.@group:2`

**ID:** `SYMBOL-20514db5fc4d64b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:63–79`

```dart
group('N6 — jméno v hlavičce Menu z profilu', () {
```

**Účel:** Skupina jména v hlavičce Menu (`jmenoHlavickyMenu`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-296767b626ed2b5c"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-296767b626ed2b5c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:64–72`

```dart
test('jmeno_z_profilu_ma_prednost_pred_emailem_2026_10_31', () {
```

**Účel:** Hlídá, že jméno z profilu má přednost před e-mailem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se syntetickým jménem, příjmením a e-mailem vrátí celé jméno a iniciály.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-02dd4f8987c300cc"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-02dd4f8987c300cc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:74–78`

```dart
test('bez_jmena_zaloha_z_emailu_jako_drive_2026_10_31', () {
```

**Účel:** Hlídá zálohu z e-mailu bez jména.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez jména odvodí jméno z části e-mailu před zavináčem; jen mezery bez e-mailu dají `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4f89625e4b296cf0"></a>
### `main.@group:3`

**ID:** `SYMBOL-4f89625e4b296cf0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:81–102`

```dart
group('N7 — bazál není „pre-bolus"', () {
```

**Účel:** Skupina času dávky u jídla (`casDavkyUJidla`): bazál není „pre-bolus“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Nastaví čas jídla a dávku 47 minut před ním. Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a1129ef6442ff9a7"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-a1129ef6442ff9a7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:85–94`

```dart
test('dlouhy_inzulin_bez_slova_pre_bolus_2026_10_31', () {
```

**Účel:** Hlídá, že dlouhý inzulin nemá slovo „pre-bolus“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `long` text neobsahuje „pre-bolus“ a rovná se `mealOccurrenceBeforeMeal(47)`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8bbdc3ca1c288602"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-8bbdc3ca1c288602` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:96–101`

```dart
test('rychly_inzulin_pre_bolus_zustava_2026_10_31', () {
```

**Účel:** Hlídá, že u rychlého inzulinu „pre-bolus“ zůstává.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `rapid` se text rovná `mealDetailPreBolus(47)`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e8d7864c88846309"></a>
### `main.@group:4`

**ID:** `SYMBOL-e8d7864c88846309` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:104–125`

```dart
group('N10 — desetinná čárka (jen zobrazení)', () {
```

**Účel:** Skupina desetinné čárky v Přehledu (jen zobrazení).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-bc4a722a02423526"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-bc4a722a02423526` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:105–124`

```dart
test('porce_v_prehledu_s_carkou_v_cs_2026_10_31', () {
```

**Účel:** Hlídá porci s čárkou v češtině.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `dashboardMealRowMeta` pro syntetické jídlo vrátí v češtině porci s čárkou, bez jazyka s tečkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5745a7b1e5b451f8"></a>
### `main.@group:5`

**ID:** `SYMBOL-5745a7b1e5b451f8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:127–144`

```dart
group('N11 — připomínka tlaku s diakritikou', () {
```

**Účel:** Skupina textu připomínky měření tlaku.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a2036d14b11aa9db"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-a2036d14b11aa9db` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:128–143`

```dart
test('text_pripominky_s_hacky_2026_10_31', () {
```

**Účel:** Hlídá diakritiku v připomínce tlaku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `BpReminderService.bodyFor` bez měření a s měřením ze včerejška vrátí české věty s háčky a čárkami; popis kanálu obsahuje „připomínka“ a titulek je „Připomínka měření TK“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e61c69827bd6cc62"></a>
### `main.@group:6`

**ID:** `SYMBOL-e61c69827bd6cc62` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:146–178`

```dart
group('N13 — lidské ID pera a česká hláška NFC', () {
```

**Účel:** Skupina zobrazení ID pera a hlášek NFC.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5fa3c1dc2eb9a4d0"></a>
### `main.@group:6.@test:1`

**ID:** `SYMBOL-5fa3c1dc2eb9a4d0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:147–153`

```dart
test('rucni_pero_bez_technickeho_id_2026_10_31', () {
```

**Účel:** Hlídá, že ruční pero neukazuje technické ID.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `zobrazitelneIdPera` pro ID ručního pera vrátí `run5PeroBezNfc`, jiné ID vrátí beze změny.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-66041eead33c945d"></a>
### `main.@group:6.@test:2`

**ID:** `SYMBOL-66041eead33c945d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:155–169`

```dart
test('telefon_bez_nfc_a_vypnute_nfc_cesky_2026_10_31', () {
```

**Účel:** Hlídá české hlášky pro telefon bez NFC a vypnuté NFC.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `textChybyNfcPera` převede `NFC_UNAVAILABLE`, `NFC_DISABLED` i starší `INIT_ERROR` se zprávou o nedostupném NFC na české věty; `PEN_ENDED` vrátí `null` a věta neobsahuje technický kód.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7ff10a519714b0ab"></a>
### `main.@group:6.@test:3`

**ID:** `SYMBOL-7ff10a519714b0ab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:171–177`

```dart
test('nativni_kod_pro_vypnute_nfc_2026_10_31', () {
```

**Účel:** Hlídá kód vypnutého NFC v nativním pluginu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Soubor `NovoPenPlugin.kt` obsahuje `NFC_DISABLED` a `adapter.isEnabled`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d83d0c3d9d394680"></a>
### `main.@test:1`

**ID:** `SYMBOL-d83d0c3d9d394680` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:180–185`

```dart
test('N14 — Dexcom ⛔ „druhý zdroj vedle Libre"_2026_10_31', () {
```

**Účel:** Hlídá, že popis Dexcomu netvrdí „druhý zdroj vedle Libre“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `run5DexcomPopis` neobsahuje „vedle Libre“ a zdroj `dexcom_connection_tile.dart` nemá dřívější větu.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-996044cbf74f7324"></a>
### `main.@group:7`

**ID:** `SYMBOL-996044cbf74f7324` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:187–206`

```dart
group('N15 — „Co teď?" nezná jen „bez senzoru"', () {
```

**Účel:** Skupina řádků kroku „Co teď?“ (`WhatsNextStep.radky`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-539e0ee8ce1469e1"></a>
### `main.@group:7.@test:1`

**ID:** `SYMBOL-539e0ee8ce1469e1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:188–196`

```dart
test('zvoleno_ale_nepripojeno_bez_slibu_2026_10_31', () {
```

**Účel:** Hlídá zvolený, ale nepřipojený senzor.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S `cgmPripojeno: false` je první řádek `run5WizardNextNepripojeno`, ne výchozí `wizardV2Next1`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a881297d5a5820a9"></a>
### `main.@group:7.@test:2`

**ID:** `SYMBOL-a881297d5a5820a9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:198–205`

```dart
test('pripojeno_nebo_nevime_beze_zmeny_2026_10_31', () {
```

**Účel:** Hlídá, že připojený nebo neznámý stav zůstává beze změny.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S `cgmPripojeno: true` i bez údaje je první řádek `wizardV2Next1`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5f285abe753b4464"></a>
### `main.@group:8`

**ID:** `SYMBOL-5f285abe753b4464` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:208–231`

```dart
group('N17 — účet už nastavený ⇒ uvítání to řekne', () {
```

**Účel:** Skupina poznání už nastaveného účtu (`jeUcetUzNastaveny`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f288794e8b8d2682"></a>
### `main.@group:8.@test:1`

**ID:** `SYMBOL-f288794e8b8d2682` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:209–218`

```dart
test('nastaveny_ucet_pozna_2026_10_31', () {
```

**Účel:** Hlídá, že účet s cíli a ICR pozná jako nastavený.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Mapa se syntetickými cíli a ICR dá `true`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:8`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-09964d2a625f5569"></a>
### `main.@group:8.@test:2`

**ID:** `SYMBOL-09964d2a625f5569` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:220–230`

```dart
test('novy_ucet_jen_vychozi_cile_nepozna_2026_10_31', () {
```

**Účel:** Hlídá, že nový účet jen s výchozími cíli nastavený není.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `null` i mapa jen s cíli dají `false`; věta návratu k účtu obsahuje „Dokončit teď“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:8`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5ec1b2ce19ba621f"></a>
### `main.@test:2`

**ID:** `SYMBOL-5ec1b2ce19ba621f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:233–239`

```dart
test('N18 — kompletnost = druhy dat, ne dny_2026_10_31', () {
```

**Účel:** Hlídá, že kompletnost exportu se počítá v druzích dat, ne ve dnech.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `run5ExportKompletnostDruhu` obsahuje „druhů dat“, `run5ExportDnySDaty` začíná „Dny s daty: 13 z 14“ a zdroj `export_page.dart` nemá dřívější text kompletnosti.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7731f6afa65fe037"></a>
### `main.@group:9`

**ID:** `SYMBOL-7731f6afa65fe037` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:241–285`

```dart
group('N19 — Health Connect bez hodnot se neposílá', () {
```

**Účel:** Skupina „den Health Connect bez hodnot se neposílá“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Připraví prázdný den. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d559dafe0d1c5231"></a>
### `main.@group:9.@test:1`

**ID:** `SYMBOL-d559dafe0d1c5231` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:244–251`

```dart
test('server_sync_den_bez_hodnot_neodesle_2026_10_31', () async {
```

**Účel:** Hlídá, že odeslání na server prázdný den neodešle.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `HealthConnectService().syncDailyToServer` vrátí `false` a na náhradní Dio nevolá `post`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:9`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c88ce0ef6cd81e15"></a>
### `main.@group:9.@test:2`

**ID:** `SYMBOL-c88ce0ef6cd81e15` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:253–268`

```dart
test('popredi_den_bez_hodnot_neodesle_2026_10_31', () async {
```

**Účel:** Hlídá, že synchronizace v popředí prázdný den neodešle.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `HealthConnectForegroundSync` s náhradním načtením prázdného dne a počítadlem odeslání: po `maybeSync(force: true)` je odesláno 0 a výsledek `HcSyncOutcome.noData`.

**Vedlejší účinky:** Mění paměťové předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:9`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3c8067a524550e93"></a>
### `main.@group:9.@test:3`

**ID:** `SYMBOL-3c8067a524550e93` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:270–284`

```dart
test('regrese_den_s_kroky_se_posle_2026_10_31', () async {
```

**Účel:** Hlídá, že den s nulovým počtem kroků se odešle (nula je hodnota).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Načtený den má kroky 0; po `maybeSync(force: true)` je odesláno aspoň jednou.

**Vedlejší účinky:** Mění paměťové předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:9`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f8049bb4282d75b7"></a>
### `main.@test:3`

**ID:** `SYMBOL-f8049bb4282d75b7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:287–306`

```dart
test('N21 — čas senzoru se ukládá jako okamžik (s „Z")_2026_10_31', () {
```

**Účel:** Hlídá, že čas začátku senzoru se ukládá jako okamžik s „Z“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SensorSession.toJson` uloží `startedAt` končící „Z“; `fromJson` vrátí místní čas ve stejném okamžiku a starší uložený tvar bez posunu čte jako dřív.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2dca79fe48f94c80"></a>
### `main.@group:10`

**ID:** `SYMBOL-2dca79fe48f94c80` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:308–349`

```dart
group('R3-8 — registrace: věta serveru o prvním správci', () {
```

**Účel:** Skupina věty serveru o prvním správci při registraci (`textChybyRegistrace`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Připraví větu serveru o chybějícím správci a instalačním kódu. Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-528743ea1efd70ff"></a>
### `main.@group:10.@test:1`

**ID:** `SYMBOL-528743ea1efd70ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:312–325`

```dart
test('403_prvni_spravce_ukaze_vetu_serveru_2026_10_31', () {
```

**Účel:** Hlídá, že odpověď 403 s větou o prvním správci ukáže větu serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S kódem pozvánky i bez něj (cyklus uvnitř testu) vrátí přesně větu serveru.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:10`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0e9e2ffa4096a645"></a>
### `main.@group:10.@test:2`

**ID:** `SYMBOL-0e9e2ffa4096a645` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_texty_2026_10_31_test.dart:327–348`

```dart
test('403_bez_vety_nebo_neplatna_pozvanka_vlastni_text_2026_10_31', () {
```

**Účel:** Hlídá vlastní text, když věta chybí nebo jde o neplatnou pozvánku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** 403 bez těla dá `vr1ChybaKodNeplatny` v češtině; 403 s chybou neplatného zvacího kódu dá stejný klíč v angličtině.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:10`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart`

Soubor má 601 řádků (SHA-256 obsahu v LF `adf29a420548e6b2de4accec04752124dfe0bb52342cdb7716da6287a4deb241`). Přidal ho commit `e5757a7f0` (27. 10. 2026), dalších 5 commitů ho měnilo do `b10ef3b3d` (11. 11. 2026). Vznikl spolu s opravami mobilu po kontrole vlny z 27. 10. 2026 (zdroj glykémie na kartě dávky, počet dávek v karanténě, pruh karantény a limity načítání); další commity do 11. 11. 2026 doplnily texty vykání a desetinnou čárku, chybu přihlášení, konfiguraci sestavení bez pevných hodnot a odvození ID aplikace z otisku podpisového klíče. Importuje sdíleného pomocníka `test/_otisky_majitele.dart` (osolené otisky údajů majitele; test hodnoty doslova nenese). Veřejný export má místo soukromého originálu tohoto souboru náhradu; tato stránka popisuje soubor repozitáře a konkrétní hodnoty z něj neopisuje. Definic: 36. Testy celkem: 23 případů.

**Platnost:** Testový kód repozitáře od `e5757a7f0` (27. 10. 2026), naposledy změněný v `b10ef3b3d` (11. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už přeskočené APK 1.45.0+59 (`b10ef3b3d`) a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`app_localizations.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-e9c5a6438c196969"></a>
### `_obal`

**ID:** `SYMBOL-e9c5a6438c196969` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:36–41`

```dart
Widget _obal(Widget w, {String jazyk = 'cs'}) => MaterialApp(locale: Locale(jazyk), localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: Scaffold(body: w));
```

**Účel:** Obalí widget v `Scaffold` do `MaterialApp` pro widgetový test.

**Vstupy:** Widget k zobrazení a volitelný jazyk (výchozí čeština).

**Výstup:** `Widget` (`MaterialApp` s lokalizacemi aplikace).

**Postup:** Sestaví `MaterialApp` s lokalizačními delegáty a podporovanými jazyky aplikace a se zadaným obsahem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-aa44313e6b14795e"></a>
### `_src`

**ID:** `SYMBOL-aa44313e6b14795e` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:43–43`

```dart
String _src(String p) => File(p).readAsStringSync();
```

**Účel:** Přečte soubor aplikace jako text.

**Vstupy:** Cesta k souboru relativně ke složce `mobile/`.

**Výstup:** `String` obsahu souboru.

**Postup:** `File(cesta).readAsStringSync()`.

**Vedlejší účinky:** Čtení souboru z disku.

**Chyby a meze:** Chybějící soubor vyhodí výjimku čtení a test selže.

**Volající a návaznosti:** Testy souboru, které čtou zdroje aplikace.

**Čas a souběh:** Synchronní čtení.

<a id="symbol-3e8bd4733b523d98"></a>
### `_RozbitaKarantenaDb`

**ID:** `SYMBOL-3e8bd4733b523d98` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:46–52`

```dart
class _RozbitaKarantenaDb extends AppDatabase {
```

**Účel:** Paměťová databáze, jejíž karanténa nejde přečíst.

**Vstupy:** Žádné.

**Výstup:** Třída odvozená od `AppDatabase`.

**Postup:** Přepisuje `radkyKaranteny` tak, že vyhodí `StateError`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čtení karantény vždy selže (záměr testu).

**Volající a návaznosti:** `main.@group:4.@testWidgets:1`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-b1b6af41168fb490"></a>
### `_RozbitaKarantenaDb.new`

**ID:** `SYMBOL-b1b6af41168fb490` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:47–47`

```dart
_RozbitaKarantenaDb() : super.forTesting(NativeDatabase.memory());
```

**Účel:** Konstruktor rozbité databáze.

**Vstupy:** Žádné.

**Výstup:** Instance nad paměťovou databází.

**Postup:** Volá `AppDatabase.forTesting(NativeDatabase.memory())`.

**Vedlejší účinky:** Otevře paměťovou databázi.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetový test pruhu karantény.

**Čas a souběh:** Synchronní.

<a id="symbol-d51772a7e35b453d"></a>
### `_RozbitaKarantenaDb.radkyKaranteny`

**ID:** `SYMBOL-d51772a7e35b453d` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:50–51`

```dart
Future<List<Map<String, Object?>>> radkyKaranteny() async =>
```

**Účel:** Simuluje chybu čtení karantény.

**Vstupy:** Žádné.

**Výstup:** Nikdy nevrátí; vyhodí `StateError`.

**Postup:** Vyhodí výjimku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vždy `StateError`.

**Volající a návaznosti:** `KarantenaPruh` při načtení.

**Čas a souběh:** Asynchronní.

<a id="symbol-be4a5777d5655967"></a>
### `main`

**ID:** `SYMBOL-be4a5777d5655967` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:54–601`

```dart
void main() {
```

**Účel:** Registrační kořen testů oprav mobilu po kontrole vlny (28. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 skupin a 4 testy; celkem 23 případů.

**Postup:** Zaregistruje sedm skupin a čtyři samostatné testy. Úvodní komentář uvádí, že výpočet dávky ani IOB se nemění; všechno je zobrazení (texty, počet pro varování, desetinná čárka) nebo konfigurace sestavení.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7a0bed1626729d65"></a>
### `main.@group:1`

**ID:** `SYMBOL-7a0bed1626729d65` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:56–132`

```dart
group('D-1 — stejný senzor, různé kódy', () {
```

**Účel:** Skupina „stejný senzor, různé kódy zdroje“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje dva testy a jeden widgetový test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c24834ee7251d87d"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-c24834ee7251d87d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:57–75`

```dart
test('d1_libre_api_a_libre_ble_stejna_sekunda_je_libre_2026_10_28', () {
```

**Účel:** Hlídá, že Libre přes API a přes BLE ve stejné sekundě je týž senzor.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `vyberZdrojGlykemieKarty` vrátí zdroj, `druhZdrojeGlykemie` dá `senzor` a `ruzneZdrojeGlykemieKarty` je prázdný.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7e28679932fbb4e2"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-7e28679932fbb4e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:77–88`

```dart
test('d1_dva_ruzne_senzory_vlastni_veta_2026_10_28', () {
```

**Účel:** Hlídá, že dva různé senzory mají vlastní větu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro Libre a dva kódy Dexcomu vrátí výběr `null` a seznam různých zdrojů je Dexcom a Libre.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-aa445341de63ea48"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-aa445341de63ea48` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:90–131`

```dart
testWidgets('d1_texty_libre_a_vice_zdroju_2026_10_28', (tester) async {
```

**Účel:** Hlídá texty řádku zdroje pro Libre a pro více zdrojů.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ZdrojGlykemieKartyDavky` pro dva kódy Libre ukáže „Zdroj glykémie: Libre“; pro Libre a Dexcom ukáže větu o více zdrojích ve stejném čase; dřívější „nepodařilo dohledat“ se neukáže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-a7bde5e147b72412"></a>
### `main.@group:2`

**ID:** `SYMBOL-a7bde5e147b72412` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:135–203`

```dart
group('D-9 — řádek zdroje sleduje hodnotu kalkulačky', () {
```

**Účel:** Skupina řádku zdroje podle hodnoty kalkulačky.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Připraví dva časy a náhradní čtení řádků (Libre v prvním, Syai ve druhém). Zaregistruje dva widgetové testy a jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-2a736fc5ff534803"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-2a736fc5ff534803` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:147–177`

```dart
testWidgets('d9_dve_cgm_radek_zdroje_podle_casu_hodnoty_2026_10_28', (tester) async {
```

**Účel:** Hlídá, že při dvou CGM řádek ukáže zdroj podle času hodnoty.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S časem Syai ukáže Syai; po přestavění s časem Libre (`didUpdateWidget`) ukáže Libre a Syai zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-2f2b9f5421c8fd96"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-2f2b9f5421c8fd96` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:179–192`

```dart
testWidgets('d9_did_update_varovani_syai_2026_10_28', (tester) async {
```

**Účel:** Hlídá přepínání řádku zdroje podle varování Syai.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ZdrojGlykemieDavkyRadek` bez varování ukáže `zdroj-glykemie-davky`, s varováním `syai-zdroj-davky` a po vypnutí zase první.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-087bb13e856eb3a3"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-087bb13e856eb3a3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:194–202`

```dart
test('d9_karta_predava_cas_hodnoty_kalkulacky_2026_10_28', () {
```

**Účel:** Hlídá, že karta předává čas hodnoty kalkulačky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj `meal_insight_card.dart` obsahuje dvakrát `ZdrojGlykemieKartyDavky(` s `casMereni: state.cgmTimestamp`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f74b943d31f8013e"></a>
### `main.@group:3`

**ID:** `SYMBOL-f74b943d31f8013e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:206–299`

```dart
group('D-3 — počet dávek v karanténě jako IOB', () {
```

**Účel:** Skupina počtu dávek v karanténě pro varování.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** `setUp` otevře paměťovou databázi, `tearDown` ji zavře. Lokální funkce `vloz` vloží do karantény syntetickou dávku se zadaným typem, průtokem pera, stářím nebo nečitelnými daty (adresy serverů na vyhrazené doméně). Zaregistruje tři testy.

**Vedlejší účinky:** `setUp`/`tearDown` mění paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c2713e5ebff6ac5e"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-c2713e5ebff6ac5e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:246–263`

```dart
test('karantena_d3_bazal_prutok_pera_se_nepocita_2026_10_28', () async {
```

**Účel:** Hlídá, že bazál, mix, průtok pera a starší dávky se nepočítají.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z osmi vložených dávek `pocetDavekVKaranteneMladsich` za 6 hodin započte čtyři: rychlý inzulin, rychlý podtyp, neznámý typ a nečitelný záznam; bazál, mix, průtok pera a dávka mimo okno se nepočítají.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a58f5a4e1858ad0d"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-a58f5a4e1858ad0d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:265–284`

```dart
test('karantena_d3_odmitnuto_se_nepocita_2026_10_28', () async {
```

**Účel:** Hlídá, že odmítnutý přenos se nepočítá.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dvě rychlé dávky dají 2; po `odmitniPrenosKaranteny` je počet 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7284b4b5f4b63bd4"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-7284b4b5f4b63bd4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:286–298`

```dart
test('karantena_d3_rychle_typy_shodne_s_iob_kalkulackou_2026_10_28', () {
```

**Účel:** Hlídá, že rychlé typy karantény jsou stejné jako v kalkulačce IOB.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Množina typů z `_rapidTypes` ve zdroji `iob_calculator.dart` se rovná `kRychleTypyInzulinuKaranteny` a `app_database.dart` kalkulačku neimportuje.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4fd182086d3f183b"></a>
### `main.@group:4`

**ID:** `SYMBOL-4fd182086d3f183b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:302–364`

```dart
group('D-4 — karanténa nezmizí potichu, načítání má limit', () {
```

**Účel:** Skupina „karanténa nezmizí potichu, načítání má limit“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** `setUp` nastaví paměťové předvolby. Zaregistruje tři widgetové testy.

**Vedlejší účinky:** `setUp` mění paměťové předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9dd08b43e9c4ac4f"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-9dd08b43e9c4ac4f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:305–320`

```dart
testWidgets('d4a_pruh_pri_chybe_cteni_rekne_nevime_2026_10_28', (tester) async {
```

**Účel:** Hlídá, že pruh karantény při chybě čtení řekne „nevíme“.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `KarantenaPruh` nad `_RozbitaKarantenaDb` ukáže `karantena-pruh-nevime` s větou „Nevíme, zda v telefonu…“; databáze se pak zavře.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-7439463eabdd6454"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-7439463eabdd6454` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:322–341`

```dart
testWidgets('d4b_varovani_karanteny_po_3_s_nevime_2026_10_28', (tester) async {
```

**Účel:** Hlídá, že varování karantény po limitu načítání řekne „nevíme“.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Počet se nenačte (`Completer`); po jedné sekundě věta není, po `kLimitNacitaniKaranteny` je; pozdní odpověď ji nahradí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-312fb0fe23ab6362"></a>
### `main.@group:4.@testWidgets:3`

**ID:** `SYMBOL-312fb0fe23ab6362` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:343–363`

```dart
testWidgets('d4b_radek_zdroje_po_3_s_nevime_2026_10_28', (tester) async {
```

**Účel:** Hlídá, že řádek zdroje po limitu načítání řekne „nevíme“.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádky se nenačtou; po jedné sekundě řádek chybí, po `kLimitNacitaniZdroje` ukáže „Zdroj glykémie: nevíme“; pozdní odpověď ukáže Dexcom.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-db0e843e344f5deb"></a>
### `main.@test:1`

**ID:** `SYMBOL-db0e843e344f5deb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:367–401`

```dart
test('d5_varovani_i_ve_stavech_bez_navrhu_2026_10_28', () {
```

**Účel:** Hlídá varování i ve stavech karty bez návrhu dávky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V těle pěti metod stavu ve zdroji `meal_insight_card.dart` (od hlavičky po další hlavičku, cyklus uvnitř testu) jsou `const PenUnknownIobWarning()` a `const KarantenaDavkyIobVarovani()`; v celém souboru je každé z nich sedmkrát.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-fc4a46ca10536abb"></a>
### `main.@group:5`

**ID:** `SYMBOL-fc4a46ca10536abb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:404–439`

```dart
group('ZK-8 — chyba přihlášení lidsky', () {
```

**Účel:** Skupina srozumitelné chyby přihlášení (`textChybyPrihlaseni`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Připraví české lokalizace a lokální funkci `t`. Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7a8888ce15180fa2"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-7a8888ce15180fa2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:412–438`

```dart
test('zk8_422_email_je_veta_ne_syrovy_seznam_2026_10_28', () {
```

**Účel:** Hlídá, že chyba 422 u e-mailu je věta, ne syrový seznam.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Chyba validace e-mailu dá `registerInvalidEmail` bez technického kódu; jiná validace dá obecnou větu (bez ozvěny vstupu); věta serveru projde beze změny; `null` a HTML dají obecnou větu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-44f43616d87d670a"></a>
### `main.@test:2`

**ID:** `SYMBOL-44f43616d87d670a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:442–454`

```dart
test('t1613_vykani_bez_rodu_v_textech_druhe_davky_2026_10_28', () {
```

**Účel:** Hlídá vykání bez rodu „(a)“ v textech.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve dvou souborech aplikace (připomínka efektu pizzy, opožděné vstřebávání) mimo komentáře není tvar slovesa s „l(a)“.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1a83c39ffc84c9a8"></a>
### `main.@group:6`

**ID:** `SYMBOL-1a83c39ffc84c9a8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:457–513`

```dart
group('1611 — desetinná čárka u mmol/L', () {
```

**Účel:** Skupina desetinné čárky u glykémie.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje dva testy a jeden widgetový test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5eb269ab68ad7750"></a>
### `main.@group:6.@test:1`

**ID:** `SYMBOL-5eb269ab68ad7750` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:458–465`

```dart
test('t1611_mmol_text_podle_jazyka_2026_10_28', () {
```

**Účel:** Hlídá `mmolText` podle jazyka.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čeština a slovenština dají čárku, angličtina tečku; celé číslo má jedno desetinné místo a zaokrouhlení je stejné jako u `toStringAsFixed(1)`, mění se jen oddělovač.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-080aad187dd8a513"></a>
### `main.@group:6.@testWidgets:1`

**ID:** `SYMBOL-080aad187dd8a513` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:467–494`

```dart
testWidgets('t1611_mmol_ui_bere_jazyk_aplikace_2026_10_28', (tester) async {
```

**Účel:** Hlídá, že `mmolUi` bere jazyk aplikace.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve stromu s češtinou vrátí čárku, s angličtinou tečku.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-701f718bd9dbeacc"></a>
### `main.@group:6.@test:2`

**ID:** `SYMBOL-701f718bd9dbeacc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:496–512`

```dart
test('t1611_obrazovky_glykemie_bez_tecky_2026_10_28', () {
```

**Účel:** Hlídá obrazovky glykémie bez tečky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Přehled používá `mmolUi(context, reading.value)` místo `toStringAsFixed(1)`; čtyři další obrazovky (Dexcom, Libre, oznámení, profil) nemají `toStringAsFixed(1)` před jednotkou.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-62e30897066a055e"></a>
### `main.@group:7`

**ID:** `SYMBOL-62e30897066a055e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:516–574`

```dart
group('VV-B8 / VV-B5 / VV-B13 — nic natvrdo', () {
```

**Účel:** Skupina konfigurace sestavení bez pevných hodnot.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Přečte `build.gradle.kts` a `AndroidManifest.xml`. Zaregistruje tři testy.

**Vedlejší účinky:** Čtení souborů aplikace jako textu při registraci.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d3ca92875f69e791"></a>
### `main.@group:7.@test:1`

**ID:** `SYMBOL-d3ca92875f69e791` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:520–533`

```dart
test('vvb8_application_id_z_konfigurace_vychozi_beze_zmeny_2026_10_28', () {
```

**Účel:** Hlídá, že ID aplikace jde z konfigurace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Gradle používá `applicationId = gbApplicationId`, nemá pevné výchozí ID, načítá skript odvození ID a zná `GB_APPLICATION_ID`; jmenný prostor balíčku zůstává; vzorový konfigurační soubor má `GB_APPLICATION_ID` prázdné (komentář: prázdné ID se odvodí z otisku klíče).

**Vedlejší účinky:** Čtení souborů projektu jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-629f0b70cc8999f5"></a>
### `main.@group:7.@test:2`

**ID:** `SYMBOL-629f0b70cc8999f5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:535–548`

```dart
test('vvb5_app_link_host_z_konfigurace_2026_10_28', () {
```

**Účel:** Hlídá, že hostitel odkazů aplikace jde z konfigurace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Manifest má hostitele z proměnné `gbAppLinkHost`; mezi hostiteli manifestu není doména majitele (porovnání přes osolené otisky); Gradle plní proměnnou a výchozí hostitel je neutrální na vyhrazené doméně.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-05dea92dcd0bc573"></a>
### `main.@group:7.@test:3`

**ID:** `SYMBOL-05dea92dcd0bc573` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:550–573`

```dart
test('vvb13_zadny_mac_senzoru_natvrdo_2026_10_28', () {
```

**Účel:** Hlídá, že v ovladačích senzorů nejsou pevné identifikátory.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve třech ovladačích Libre (cyklus uvnitř testu) není vzor sériového čísla senzoru a jediná adresa MAC je zástupná `AA:BB:CC:DD:EE:FF`; ovladač Libre 2 Plus má povinný parametr `mac`.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-030dfccd11e919f5"></a>
### `main.@test:3`

**ID:** `SYMBOL-030dfccd11e919f5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:577–590`

```dart
test('pa1_selhane_cteni_je_pole_modelu_2026_10_28', () {
```

**Účel:** Hlídá, že selhané čtení Health Connect je pole modelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `hcWithReadFailures` přidá skupinu spánku do `readFailed`, ostatní pole zůstanou; `toJson` pole neobsahuje a synchronizace v popředí nepoužívá `Expando<`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3c24b7ab2cd7e725"></a>
### `main.@test:4`

**ID:** `SYMBOL-3c24b7ab2cd7e725` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run_po_vlne_mobil_2026_10_28_test.dart:592–600`

```dart
test('ku152_komentar_odkazuje_na_existujici_test_2026_10_28', () {
```

**Účel:** Hlídá, že komentář jiného testu odkazuje na existující soubor.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Testový soubor pořadí tlačítka „+“ už nejmenuje neexistující test a odkazovaný test rizik a drobností existuje.

**Vedlejší účinky:** Čtení testových souborů z disku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart`

Soubor má 203 řádků (SHA-256 obsahu v LF `306d521a37461f9b089f6fe9aaad7075c1b08776eb2fb2154acf5fdcf5f5d61d`). Přidal ho commit `37f73eb45` (9. 11. 2026). Vznikl spolu s odvozením výchozího ID aplikace z otisku podpisového klíče a řádkem ID a otisku v sekci O aplikaci (9. 11. 2026). Konstanty `_otisk` a `_id` jsou vymyšlený otisk a z něj odvozené syntetické ID (podle komentáře žádný skutečný klíč); stránka je neopisuje. Definic: 15. Testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře od `37f73eb45` (9. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už přeskočené APK 1.45.0+59 (`b10ef3b3d`) a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`app_localizations.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-caa21df244dd87cf"></a>
### `_app`

**ID:** `SYMBOL-caa21df244dd87cf` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:30–35`

```dart
Widget _app(Widget child, {Locale locale = const Locale('cs')}) => MaterialApp(locale: locale, localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: Scaffold(body: ListView(children: [child])));
```

**Účel:** Obalí řádek do `MaterialApp` se seznamem pro widgetový test.

**Vstupy:** `child` a volitelný `locale` (výchozí čeština).

**Výstup:** `MaterialApp` s lokalizacemi a `Scaffold` s `ListView`.

**Postup:** Sestaví `MaterialApp` se zadaným jazykem, delegáty a podporovanými jazyky aplikace.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy `IdAplikaceTile`.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-f31f9ba8df189a5f"></a>
### `main`

**ID:** `SYMBOL-f31f9ba8df189a5f` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:37–203`

```dart
void main() {
```

**Účel:** Registrační kořen testů ID aplikace a otisku podpisu v O aplikaci (9. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny a 2 testy; celkem 11 případů.

**Postup:** Inicializuje testovací vazbu Flutteru. Zaregistruje dvě skupiny a dva samostatné testy. Úvodní komentář uvádí, že veřejné sestavení má ID odvozené z otisku vlastního klíče a instalace serveru stejný otisk potřebuje; když kanál chybí, selže nebo vrátí nesmysl, aplikace řekne „nevíme“ a nic nehádá.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-aa0e5bb34cf2830e"></a>
### `main.@group:1`

**ID:** `SYMBOL-aa0e5bb34cf2830e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:40–86`

```dart
group('IdentitaAplikace', () {
```

**Účel:** Skupina `IdentitaAplikace` a načtení přes kanál.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-352da67e09bbfc08"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-352da67e09bbfc08` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:41–45`

```dart
test('otisk s dvojtečkami jako keytool', () {
```

**Účel:** Hlídá otisk s dvojtečkami jako u nástroje `keytool`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `otiskSDvojteckami` začíná dvojicemi velkých hexadecimálních znaků oddělenými dvojtečkou a má 32 částí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5037ef564980dbde"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-5037ef564980dbde` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:47–54`

```dart
test('neplatný / chybějící otisk ⇒ null (nic se nehádá)', () {
```

**Účel:** Hlídá, že neplatný nebo chybějící otisk dá `null`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Krátký otisk, `IdentitaAplikace.nezjisteno` i příliš dlouhý otisk dají `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a98e1f77ecf6e6ba"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-a98e1f77ecf6e6ba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:56–59`

```dart
test('ID odvozené z otisku = app.glucobite.k + prvních 12 hex', () {
```

**Účel:** Hlídá pravidlo odvození ID z otisku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Syntetické ID se rovná pevné předponě a prvním 12 hexadecimálním znakům otisku (komentář: stejná definice jako skript Gradle a nasazovací skript).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f481a50c800f6955"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-f481a50c800f6955` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:61–66`

```dart
test('kanál chybí (testy / jiná platforma) ⇒ nezjištěno, nevyhodí', () async {
```

**Účel:** Hlídá, že bez nativního kanálu je identita nezjištěná a nic nevyhodí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `IdentitaAplikaceService.nacti` vrátí ID i otisk `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-2e1e31fe752ac50a"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-2e1e31fe752ac50a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:68–85`

```dart
test('kanál vrátí data ⇒ přečtou se (otisk malými písmeny)', () async {
```

**Účel:** Hlídá čtení dat z kanálu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní obsluha kanálu ověří metodu `identita` a vrátí syntetické ID a otisk velkými písmeny; služba vrátí ID a otisk malými písmeny. Obsluha se po testu odebere.

**Vedlejší účinky:** Dočasně mění obsluhu kanálu platformy.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c8820b37ad36656e"></a>
### `main.@group:2`

**ID:** `SYMBOL-c8820b37ad36656e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:88–168`

```dart
group('IdAplikaceTile', () {
```

**Účel:** Skupina řádku `IdAplikaceTile`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-2c92f17f54a8a368"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-2c92f17f54a8a368` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:89–117`

```dart
testWidgets('ukáže ID a otisk, klepnutí zkopíruje obojí', (tester) async {
```

**Účel:** Hlídá zobrazení ID a otisku a zkopírování obojího.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text řádku obsahuje „ID aplikace:“ se syntetickým ID a „Otisk podpisu (SHA-256):“ s dvojtečkami, bez „nevíme“; po klepnutí schránka obsahuje ID i otisk a ukáže se potvrzení o zkopírování.

**Vedlejší účinky:** Dočasně mění obsluhu kanálu platformy (schránka).

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-20cba344c933ec40"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-20cba344c933ec40` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:119–137`

```dart
testWidgets('nezjištěno ⇒ „nevíme", klepnutí nic nekopíruje', (tester) async {
```

**Účel:** Hlídá, že nezjištěná identita ukáže „nevíme“ a nic nekopíruje.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text obsahuje „nevíme“ dvakrát a řádek nemá `onTap`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-b67f44b0e3ca74e8"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-b67f44b0e3ca74e8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:139–154`

```dart
testWidgets('načítač selže ⇒ „nevíme" (nespadne)', (tester) async {
```

**Účel:** Hlídá, že selhání načítače ukáže „nevíme“ bez pádu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Načítač vrátí chybu; text obsahuje „nevíme“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-8a8f6779339325c9"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-8a8f6779339325c9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:156–167`

```dart
testWidgets('angličtina', (tester) async {
```

**Účel:** Hlídá anglický titulek řádku.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V angličtině je vidět „App ID and signing fingerprint“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-46f5e13bd11299dd"></a>
### `main.@test:1`

**ID:** `SYMBOL-46f5e13bd11299dd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:170–181`

```dart
test('řádek je v Nastavení v sekci O aplikaci (za verzí)', () {
```

**Účel:** Hlídá umístění řádku v Nastavení v sekci O aplikaci za verzí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve zdroji `settings_page.dart` je `const IdAplikaceTile()` za řádkem verze a nadpis sekce O aplikaci je před ním.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-118c9ee2984186c3"></a>
### `main.@test:2`

**ID:** `SYMBOL-118c9ee2984186c3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart:183–202`

```dart
test('nativní kanál je registrovaný v obou MainActivity (soukromé i veřejné)', () {
```

**Účel:** Hlídá registraci nativního kanálu v obou `MainActivity`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V `MainActivity.kt` repozitáře a v jeho náhradě pro veřejný export (když existuje vedle; cyklus uvnitř testu) je registrace `IdentitaAplikacePlugin`; plugin obsahuje jméno kanálu a `GET_SIGNING_CERTIFICATES`.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart`

Soubor má 236 řádků (SHA-256 obsahu v LF `18715b1ad02074e352321aef1c7b6489df291bfdb15b40656f81987712f1aafe`). Přidal ho commit `5b19dbe70` (3. 11. 2026). Vznikl spolu s opravou systémového Zpět nad kartou výpočtu dávky (3. 11. 2026). Úvodní komentář uvádí, že karta leží na kořenovém navigátoru, ale Zpět dřív zavřelo stránku větve pod ní; test staví skutečný `GoRouter` se `StatefulShellRoute.indexedStack` a shell volá `TabNavigace.zpetNadKorenemZalozky` jako krok 1 hlavního rámce. Definic: 13. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `5b19dbe70` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`meal_insight_card.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-037bed993ba532db"></a>
### `_Stranka`

**ID:** `SYMBOL-037bed993ba532db` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:31–57`

```dart
class _Stranka extends StatelessWidget {
```

**Účel:** Jednoduchá testovací stránka s názvem a tlačítkem, které otevře kartu dávky.

**Vstupy:** `nazev` z konstruktoru.

**Výstup:** `StatelessWidget`.

**Postup:** Metoda `build` ukáže název a tlačítko s klíčem `otevri_kartu_<název>`, které přes `MealInsightCard.otevritList` otevře náhradní kartu s textem `KARTA_DAVKY`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Cesty `GoRouter` v `setUp` testu.

**Čas a souběh:** Widget po dobu testu.

<a id="symbol-b850354b1c91e9dc"></a>
### `_Stranka.new`

**ID:** `SYMBOL-b850354b1c91e9dc` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:32–32`

```dart
const _Stranka(this.nazev);
```

**Účel:** Konstantní konstruktor testovací stránky.

**Vstupy:** `nazev`.

**Výstup:** Instance `_Stranka`.

**Postup:** Uloží název.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Cesty `GoRouter` v `setUp`.

**Čas a souběh:** Synchronní.

<a id="symbol-bd71fa3e3087b134"></a>
### `_Stranka.build`

**ID:** `SYMBOL-bd71fa3e3087b134` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:37–56`

```dart
Widget build(BuildContext context) => Scaffold(body: Column(children: [ Text(nazev), TextButton(key: Key('otevri_kartu_$nazev'),
```

**Účel:** Sestaví stránku s názvem a tlačítkem karty.

**Vstupy:** `context`.

**Výstup:** `Scaffold` se sloupcem (text názvu a `TextButton`).

**Postup:** Tlačítko bez čekání (`unawaited`) zavolá `MealInsightCard.otevritList` s kartou pevné výšky.

**Vedlejší účinky:** Ťuknutí otevře kartu na kořenovém navigátoru.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Flutter při vykreslení.

**Čas a souběh:** Synchronní.

<a id="symbol-e32b2239a50dd7b1"></a>
### `_TestShell`

**ID:** `SYMBOL-e32b2239a50dd7b1` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:62–90`

```dart
class _TestShell extends StatelessWidget {
```

**Účel:** Náhradní shell jako hlavní rámec: `BackButtonListener` s krokem 1 přes sdílenou funkci.

**Vstupy:** `shell`, klíče navigátorů větví, kořenový klíč a počítadlo `naKoreni`.

**Výstup:** `StatelessWidget`.

**Postup:** Na Zpět zavolá `_zpet`; na kořeni záložky zvýší počítadlo (jako hláška „ještě jednou“).

**Vedlejší účinky:** Mění počítadlo `naKoreni`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `StatefulShellRoute.indexedStack` v `setUp`.

**Čas a souběh:** Widget po dobu testu.

<a id="symbol-99aab7d704be550b"></a>
### `_TestShell.new`

**ID:** `SYMBOL-99aab7d704be550b` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:63–68`

```dart
const _TestShell({
```

**Účel:** Konstantní konstruktor shellu.

**Vstupy:** Pojmenované povinné `shell`, `keys`, `rootKey`, `naKoreni`.

**Výstup:** Instance `_TestShell`.

**Postup:** Uloží parametry.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Builder `StatefulShellRoute`.

**Čas a souběh:** Synchronní.

<a id="symbol-4da3e8fd268ab488"></a>
### `_TestShell._zpet`

**ID:** `SYMBOL-4da3e8fd268ab488` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:75–83`

```dart
Future<bool> _zpet() async {
```

**Účel:** Zpracuje systémové Zpět.

**Vstupy:** Žádné (pole shellu).

**Výstup:** `Future<bool>`: výsledek sdílené funkce, nebo `true` na kořeni záložky.

**Postup:** Zavolá `TabNavigace.zpetNadKorenemZalozky` s kořenovým navigátorem a navigátorem aktuální větve; když vrátí hodnotu, předá ji, jinak zvýší `naKoreni` a vrátí `true`.

**Vedlejší účinky:** Může zavřít kartu nebo stránku; mění počítadlo.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `BackButtonListener` v `build`.

**Čas a souběh:** Asynchronní.

<a id="symbol-1d2b7105856891c1"></a>
### `_TestShell.build`

**ID:** `SYMBOL-1d2b7105856891c1` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:86–89`

```dart
Widget build(BuildContext context) => BackButtonListener(onBackButtonPressed: _zpet, child: Scaffold(body: shell));
```

**Účel:** Sestaví shell.

**Vstupy:** `context`.

**Výstup:** `BackButtonListener` se `Scaffold` a tělem `shell`.

**Postup:** Napojí `onBackButtonPressed` na `_zpet`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Flutter při vykreslení.

**Čas a souběh:** Synchronní.

<a id="symbol-e948dd68d81139ba"></a>
### `main`

**ID:** `SYMBOL-e948dd68d81139ba` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:92–236`

```dart
void main() {
```

**Účel:** Registrační kořen testů systémového Zpět nad kartou dávky (3. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 skupinu; celkem 4 případy.

**Postup:** `setUp` vytvoří kořenový klíč, počítadlo, dva klíče větví a `GoRouter` se shellem `_TestShell`: větev Přehledu s katalogem jídel, větev Menu a cesta profilu nad shellem. `tearDown` uvolní počítadlo. Lokální funkce `start`, `push` a `zpet` (přes `handlePopRoute`) obsluhují router. Zaregistruje jednu skupinu.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` vytvoří a uvolní router a počítadlo.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-15d13aefcad34e65"></a>
### `main.@group:1`

**ID:** `SYMBOL-15d13aefcad34e65` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:166–235`

```dart
group('RUN5-K9 Zpět nad kartou dávky', () {
```

**Účel:** Skupina Zpět nad kartou dávky.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a4d02c2650833975"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-a4d02c2650833975` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:167–190`

```dart
testWidgets('zpet_zavre_kartu_stranka_pod_ni_zustane_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že Zpět zavře kartu a stránka pod ní zůstane.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na katalogu otevře kartu; první Zpět kartu zavře, katalog zůstane a počítadlo je 0; druhé Zpět vrátí na Přehled.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-65e13d497a84fbbc"></a>
### `main.@group:1.@testWidgets:2`

**ID:** `SYMBOL-65e13d497a84fbbc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:192–207`

```dart
testWidgets('bez_karty_zpet_jako_drive_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že bez karty se Zpět chová jako dřív.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z katalogu Zpět vrátí na Přehled; na kořeni záložky Zpět jen zvýší počítadlo na 1.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-4b98ddc0b4eef616"></a>
### `main.@group:1.@testWidgets:3`

**ID:** `SYMBOL-4b98ddc0b4eef616` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:209–222`

```dart
testWidgets('zpet_na_karte_na_koreni_zalozky_jen_zavre_kartu_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že Zpět s kartou na kořeni záložky jen zavře kartu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na Přehledu otevře kartu; Zpět ji zavře, Přehled zůstane a počítadlo zůstane 0 (zavření karty se nepočítá jako stisk k ukončení).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-719c6ac07ed74879"></a>
### `main.@group:1.@testWidgets:4`

**ID:** `SYMBOL-719c6ac07ed74879` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zpet_nad_kartou_davky_2026_11_03_test.dart:224–234`

```dart
testWidgets('stranka_nad_shellem_se_popne_prvni_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že stránka nad shellem se zavře první.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po otevření katalogu a profilu nad shellem Zpět zavře profil a ukáže katalog.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart`

Soubor má 234 řádků (SHA-256 obsahu v LF `41f8c35534eeccee6bb2c5780ed08821c63e380667f87f17c512bb163590061d`). Přidal ho commit `1e4d05365` (31. 10. 2026) a naposledy ho změnil `463043e2b` (31. 10. 2026). Vznikl spolu s odebráním oprávnění mikrofonu a zápisu do úložiště z pluginu kamery, větou o instalačním kódu a tichou změnou pásma se stejným posunem (31. 10. 2026); druhý commit téhož dne doplnil odebrání odvozeného čtení úložiště. Konstanty `_praha`, `_bratislava`, `_newYork` a `_londyn` jsou názvy časových pásem. Úvodní komentář uvádí, že výpočet dávky ani alarmová cesta se nemění. Definic: 22. Testy celkem: 14 případů.

**Platnost:** Testový kód repozitáře od `1e4d05365` (31. 10. 2026), naposledy změněný v `463043e2b` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`app_localizations.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-cf91a206107d7fc0"></a>
### `_Svet`

**ID:** `SYMBOL-cf91a206107d7fc0` · **Druh:** třída · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:38–54`

```dart
class _Svet {
```

**Účel:** Ovladatelné prostředí služby synchronizace pásma.

**Vstupy:** Pásmo `zona` z konstruktoru.

**Výstup:** Třída s poli `zona`, pevným časem `ted` a seznamem `odeslano`.

**Postup:** Metoda `sluzba` sestaví `TimezoneSyncService`, jejíž zjištění pásma čte `zona` a odeslání do profilu zapisuje pásmo do `odeslano`.

**Vedlejší účinky:** Mění seznam v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy skupiny pásma.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-fda42629b95879e0"></a>
### `_Svet.new`

**ID:** `SYMBOL-fda42629b95879e0` · **Druh:** konstruktor · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:39–39`

```dart
_Svet(this.zona);
```

**Účel:** Konstruktor prostředí.

**Vstupy:** `zona`.

**Výstup:** Instance `_Svet`.

**Postup:** Uloží výchozí pásmo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy skupiny pásma.

**Čas a souběh:** Synchronní.

<a id="symbol-7d1c3fce77624f8d"></a>
### `_Svet.sluzba`

**ID:** `SYMBOL-7d1c3fce77624f8d` · **Druh:** metoda · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:44–53`

```dart
TimezoneSyncService sluzba() => TimezoneSyncService(detect: () => zona, updateProfile: (fields) async {
```

**Účel:** Sestaví službu synchronizace pásma nad prostředím.

**Vstupy:** Žádné.

**Výstup:** `TimezoneSyncService`.

**Postup:** Zjištění pásma vrací `zona`, odeslání do profilu přidá pásmo do `odeslano` a vrátí ho, přihlášení je vždy `true`, čas je `ted` a interval kontroly po návratu je nula.

**Vedlejší účinky:** Odeslání plní seznam v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy skupiny pásma.

**Čas a souběh:** Synchronní.

<a id="symbol-93ac4d1c8f6ea0bc"></a>
### `_prefs`

**ID:** `SYMBOL-93ac4d1c8f6ea0bc` · **Druh:** funkce · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:56–60`

```dart
Future<SharedPreferences> _prefs(Map<String, Object> hodnoty) async {
```

**Účel:** Připraví paměťové předvolby se zadanými hodnotami.

**Vstupy:** `hodnoty` (mapa klíčů).

**Výstup:** `Future<SharedPreferences>`.

**Postup:** Nastaví počáteční hodnoty, vynuluje statickou instanci a vrátí novou.

**Vedlejší účinky:** Mění paměťové předvolby.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy skupiny pásma.

**Čas a souběh:** Asynchronní.

<a id="symbol-870c0f3115ae7112"></a>
### `main`

**ID:** `SYMBOL-870c0f3115ae7112` · **Druh:** funkce · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:62–234`

```dart
void main() {
```

**Účel:** Registrační kořen testů oprávnění, nápovědy kódu pozvánky a tiché změny pásma (31. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 14 případů.

**Postup:** Inicializuje testovací vazbu Flutteru; `setUp` vynuluje čekající změnu pásma. Zaregistruje tři skupiny. Úvodní komentář uvádí, že plugin kamery deklaruje oprávnění, která skener nepotřebuje, nápověda kódu pozvánky tvrdila založení správce bez kódu a změna pásma jen jiným názvem se stejným posunem ukazovala falešný dialog.

**Vedlejší účinky:** Registrace; `setUp` mění statický stav čekající změny pásma.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7c426dfcc5fe70bf"></a>
### `main.@group:1`

**ID:** `SYMBOL-7c426dfcc5fe70bf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:66–108`

```dart
group('K-R5-3 — oprávnění z pluginu kamery pryč', () {
```

**Účel:** Skupina oprávnění v hlavním manifestu Androidu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Přečte `AndroidManifest.xml` jako text. Zaregistruje čtyři testy.

**Vedlejší účinky:** Čtení souboru aplikace jako textu při registraci.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f9551b58c280e1ff"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-f9551b58c280e1ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:70–76`

```dart
test('mikrofon_odstranen_z_manifestu_2026_10_31', () {
```

**Účel:** Hlídá odebrání oprávnění mikrofonu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Manifest obsahuje `RECORD_AUDIO` s `tools:node="remove"`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c2ead0203a197c3f"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-c2ead0203a197c3f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:78–84`

```dart
test('zapis_na_uloziste_odstranen_z_manifestu_2026_10_31', () {
```

**Účel:** Hlídá odebrání oprávnění zápisu do úložiště.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Manifest obsahuje `WRITE_EXTERNAL_STORAGE` s `tools:node="remove"`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-20a914bf33745f58"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-20a914bf33745f58` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:88–94`

```dart
test('cteni_uloziste_odstraneno_z_manifestu_2026_10_31', () {
```

**Účel:** Hlídá odebrání odvozeného čtení úložiště.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Manifest obsahuje `READ_EXTERNAL_STORAGE` s `tools:node="remove"`; komentář uvádí, že slučování manifestů ho k zápisu samo přidá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-837ed28cf01ebe51"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-837ed28cf01ebe51` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:96–107`

```dart
test('kamera_zustava_a_tools_je_deklarovany_2026_10_31', () {
```

**Účel:** Hlídá, že oprávnění kamery zůstává a jmenný prostor `tools` je deklarovaný.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Manifest obsahuje oprávnění `CAMERA` a deklaraci `xmlns:tools`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c22b1745554b46d6"></a>
### `main.@group:2`

**ID:** `SYMBOL-c22b1745554b46d6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:110–135`

```dart
group('K-R5-4 — nápověda kódu pozvánky (první správce)', () {
```

**Účel:** Skupina nápovědy kódu pozvánky pro prvního správce.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Lokální funkce `helper` načte `vr1KodPozvankyHelper` v zadaném jazyce. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a7be9f2a3f240092"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-a7be9f2a3f240092` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:115–120`

```dart
test('cs_instalacni_kod_ne_bez_kodu_2026_10_31', () async {
```

**Účel:** Hlídá českou nápovědu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text obsahuje „instalační kód“ a „správcem“ a neobsahuje „bez kódu“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4fe6016165b81884"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-4fe6016165b81884` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:122–127`

```dart
test('en_setup_code_ne_without_a_code_2026_10_31', () async {
```

**Účel:** Hlídá anglickou nápovědu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text obsahuje „setup code“ a „administrator“ a neobsahuje „without a code“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-30e2dd250c3ddf64"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-30e2dd250c3ddf64` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:129–134`

```dart
test('sk_instalacny_kod_ne_bez_kodu_2026_10_31', () async {
```

**Účel:** Hlídá slovenskou nápovědu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text obsahuje „inštalačný kód“ a „správcom“ a neobsahuje „bez kódu“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-182bf985c2896799"></a>
### `main.@group:3`

**ID:** `SYMBOL-182bf985c2896799` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:137–233`

```dart
group('K-R5-5 N-1 — jiný jen název pásma ⇒ potichu', () {
```

**Účel:** Skupina „jiný jen název pásma, potichu“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Zaregistruje sedm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6d4441fe00bb7ee8"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-6d4441fe00bb7ee8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:138–149`

```dart
test('stejny_posun_ted_leden_cervenec_2026_10_31', () {
```

**Účel:** Hlídá `pasmaSeStejnymPosunem` teď, v lednu i v červenci.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Praha a Bratislava i Praha a Berlín mají stejný posun; Praha a New York, Londýn nebo Lagos (stejný posun jen v zimě) ne; neznámé pásmo dá `false` (radši upozornit).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-af45277c36daa142"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-af45277c36daa142` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:151–164`

```dart
test('praha_bratislava_bez_dialogu_server_dostane_bratislavu_2026_10_31', () async {
```

**Účel:** Hlídá, že změna Praha na Bratislavu je bez dialogu a server dostane Bratislavu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `syncOnResume` je výsledek `sent`, odesláno je nové pásmo, předvolba synchronizovaného pásma se změní a čekající změna i oba klíče čekající změny jsou prázdné.

**Vedlejší účinky:** Mění paměťové předvolby a statický stav.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8d64167bbdd7ae91"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-8d64167bbdd7ae91` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:166–176`

```dart
test('praha_bratislava_bez_site_taky_bez_dialogu_2026_10_31', () async {
```

**Účel:** Hlídá, že i bez sítě je změna se stejným posunem bez dialogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odeslání vyhodí `SocketException`; `syncAtStartup` vrátí `failed` a čekající změna zůstane prázdná.

**Vedlejší účinky:** Mění paměťové předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3c1ea3e717ddac49"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-3c1ea3e717ddac49` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:178–189`

```dart
test('ulozene_falesne_upozorneni_se_po_restartu_neukaze_2026_10_31', () async {
```

**Účel:** Hlídá, že uložené falešné upozornění se po restartu neukáže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Předvolby obsahují čekající změnu Praha na Bratislavu; `nactiCekajiciZmenu` vrátí `null`, čekající změna je prázdná a klíč se smaže.

**Vedlejší účinky:** Mění paměťové předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f79f3df9d28bb479"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-f79f3df9d28bb479` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:191–201`

```dart
test('praha_new_york_dialog_dal_2026_10_31', () async {
```

**Účel:** Hlídá, že změna Praha na New York dialog dál ukáže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `syncOnResume` je výsledek `sent`, čekající změna má původní a nové pásmo a odesláno je nové pásmo.

**Vedlejší účinky:** Mění paměťové předvolby a statický stav.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9024f6fcf4b6bf6c"></a>
### `main.@group:3.@test:6`

**ID:** `SYMBOL-9024f6fcf4b6bf6c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:203–212`

```dart
test('praha_londyn_dialog_2026_10_31', () async {
```

**Účel:** Hlídá dialog při změně Praha na Londýn.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čekající změna má cíl Londýn a posun −60 minut.

**Vedlejší účinky:** Mění paměťové předvolby a statický stav.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ca154a96d40d01ac"></a>
### `main.@group:3.@test:7`

**ID:** `SYMBOL-ca154a96d40d01ac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/run5_k_r5_3_4_5_2026_10_31_test.dart:214–232`

```dart
test('cekajici_ny_a_pak_bratislava_upozorneni_zrusi_2026_10_31', () async {
```

**Účel:** Hlídá, že čekající upozornění na New York zruší návrat do pásma se stejným posunem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez sítě vznikne čekající změna na New York; po změně pásma na Bratislavu a dalším `syncOnResume` je čekající změna prázdná a klíč se smaže.

**Vedlejší účinky:** Mění paměťové předvolby a statický stav.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).
