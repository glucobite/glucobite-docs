# Testy mobilu: světlý režim, kontrast a barvy z tématu

[Reference](../README.md) · [Téma a design tokeny](../mobile/tema-a-design-tokeny.md) · [Palety pro světlý vzhled](../mobile/palety-pro-svetly-vzhled.md) · [Vzhled a notifier](../mobile/vzhled-a-notifier.md) · [Volba vzhledu](../mobile/appearance-mode-tile.md)

Jedenáct testových modulů hlídá světlý režim mobilní aplikace a jeho barvy. Moduly z 5. 11. 2026 zavedly světlou sadu barevných rolí `GbColors`, světlé téma, volbu „Tmavý / světlý režim“ v Nastavení a převod stavebnice `widgets/ds` na barvy z tématu. Výchozí vzhled zůstává tmavý a tmavé téma má přesně dřívější hodnoty. Kontrast všech dvojic barev v obou režimech se měří podle WCAG 2.x (text alespoň 4,5 : 1, velký text a ikony 3 : 1). Moduly z 10. 11. 2026 jsou strážci převedených obrazovek: soubory nesmějí mít barvy zapsané natvrdo (`Colors.*`, `Color(0x…)`) a významové barvy (alarmy, hypo, varování na kartě dávky, aktivní inzulín) mají v `SemanticColors` přesně původní hodnotu. Testy karty dávky ověřují jen barvy a kontrast nad syntetickým návrhem z náhradního klienta; výpočet dávky ani prahy nehodnotí.

Mobilní kód na HEAD je shodný s APK 1.47.0+63. Hlídané zápisy zvolené záložky na kartě dávky, ikony tlaku v Deníku a varování při načítání pera jsou v APK 1.46.2+62 i 1.47.0+63 stejné; od 1.46.2+62 se z hlídaných míst změnila jen barva ikony „hotovo“ po načtení pera ve světlém režimu, kterou popisují [testy mobilu ze 17. 11. 2026](mobil-zasady-ze-serveru-texty-arb-kontrast-pera-a-syai.md).

Stránka popisuje 116 definic: pomocné třídy a funkce, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.

## Soubor `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart`

Soubor má 287 řádků (SHA-256 obsahu v LF `59226f4286b641502bca47249132425dedcd6e4b75245a6a1978219c7f20671d`). Přidal ho commit `87e2b6589` (5. 11. 2026) a naposledy ho změnil `2fd6d2ed2` (5. 11. 2026). Commit vzniku zavedl světlou sadu `GbColors`, skutečně světlé `AppTheme.light()` a uložení volby vzhledu (`AppearanceStore`); druhý commit doplnil zesílenou chybovou červenou tmavého tématu. Test čte jen API tématu a náhradní `SharedPreferences`. Definic: 24. Testy celkem: 23 případů.

**Platnost:** Testový kód repozitáře od `87e2b6589` (5. 11. 2026), naposledy změněný v `2fd6d2ed2` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-2de77f7adaff2c40"></a>
### `main`

**ID:** `SYMBOL-2de77f7adaff2c40` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:27–287`

```dart
void main() {
```

**Účel:** Registrační kořen testů tokenů a tématu světlého režimu z 5. 11. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 skupin; celkem 23 případů.

**Postup:** Zaregistruje pět skupin: tmavé téma beze změny, tmavé `GbColors` rovné `DT`, světlé téma, uložení volby vzhledu a semafor glykémie.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-06a4770ec7d78bf1"></a>
### `main.@group:1`

**ID:** `SYMBOL-06a4770ec7d78bf1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:28–130`

```dart
group('1 — tmavé téma = dnešek (beze změny)', () {
```

**Účel:** Skupina „tmavé téma = dnešek“: tmavé téma má přesně hodnoty, které měla aplikace před zavedením světlého režimu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Jednou sestaví `AppTheme.dark()` a jeho `colorScheme` a nad nimi zaregistruje pět testů. Kdo režim nepřepne, nemá vidět žádnou změnu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a1d3e7e9656e8bf3"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-a1d3e7e9656e8bf3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:32–48`

```dart
test('jas a plochy', () {
```

**Účel:** Hlídá jas a plochy tmavého tématu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ověří `Brightness.dark`, Material 3, pozadí obrazovky, barvu karty a oddělovače a v `colorScheme` plochy `surface`, `onSurface`, `onSurfaceVariant`, všech pět úrovní `surfaceContainer…` a `outline`/`outlineVariant`. Hodnoty jsou v testu zapsané jako pevné literály `Color(0x…)`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-fa085bf60cef989d"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-fa085bf60cef989d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:50–67`

```dart
test('akcent, stavy a kontejnery', () {
```

**Účel:** Hlídá akcent, stavové barvy a kontejnery tmavého tématu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ověří `primary`/`onPrimary`, `primaryContainer` (průhledný měděný nádech složený na plochu karty), `onPrimaryContainer`, `secondary`/`onSecondary`, `error`/`onError` a `tertiary` s kontejnerem. Komentář uvádí, že od 6. 11. 2026 je chybová červená o 2,5 % světlejší a písmo na ní tmavé, protože bílá dosahovala jen 3,38 : 1.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4f274e81a39c7cfb"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-4f274e81a39c7cfb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:69–113`

```dart
test('komponenty (lišta, karty, pole, snackbar, čip, navigace)', () {
```

**Účel:** Hlídá barvy komponent tmavého tématu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ověří lištu aplikace (pozadí, popředí, barvu a velikost titulku), kartu, vstupní pole (výplň, nápověda, popisek), snackbar, čip (pozadí, vybraný, fajfka), spodní navigaci obou typů, boční panel, spodní list, vyskakovací nabídku, oddělovač, řádek seznamu, ukazatel průběhu a barvu i písmo `HankenGrotesk` textového stylu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-862d6b65c5bd23f6"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-862d6b65c5bd23f6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:115–124`

```dart
test('přepínač (stav vybraný / nevybraný)', () {
```

**Účel:** Hlídá přepínač tmavého tématu ve vybraném a nevybraném stavu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Přes `resolve` pro stavy `{selected}` a prázdnou množinu ověří barvu kolejnice, jezdce (vybraný bílý) a obrysu kolejnice.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-64c9a3b4d270d4bc"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-64c9a3b4d270d4bc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:126–129`

```dart
test('téma nese rozšíření: akcent + tmavé GbColors', () {
```

**Účel:** Hlídá rozšíření tématu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tmavé téma nese `AccentPalette.copper` a `GbColors.dark`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2efeaab74f23e9b3"></a>
### `main.@group:2`

**ID:** `SYMBOL-2efeaab74f23e9b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:132–179`

```dart
group('2 — GbColors.dark = dnešní DT', () {
```

**Účel:** Skupina „`GbColors.dark` = dnešní `DT`“: tmavá sada barevných rolí přebírá konstanty návrhových tokenů.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje dva testy a jeden widgetový test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-75a25cb0aecbd4c9"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-75a25cb0aecbd4c9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:133–159`

```dart
test('každá role má hodnotu z DT', () {
```

**Účel:** Hlídá, že každá role `GbColors.dark` má hodnotu z `DT`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Porovná jas a 23 rolí (plochy, okraje, tři úrovně textu, zóny glykémie a jejich nádechy, `good`, `warn`, `bad`, informační barvy) s konstantami `DT`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-af20992dd45408f3"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-af20992dd45408f3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:161–163`

```dart
test('bez rozšíření v tématu ⇒ tmavé (holý MaterialApp)', () {
```

**Účel:** Hlídá výchozí sadu bez rozšíření v tématu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `GbColors.forBrightness(Brightness.dark)` vrátí `GbColors.dark`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-26c9cdb9b70f8a76"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-26c9cdb9b70f8a76` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:165–178`

```dart
testWidgets('GbColors.of bez rozšíření vrátí tmavé', (tester) async {
```

**Účel:** Hlídá, že `context.gb` v holém `MaterialApp` bez rozšíření vrátí tmavou sadu.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vykreslí `MaterialApp` s `Builder`, který si uloží `context.gb`, a porovná ho s `GbColors.dark`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-2102b53cd242bcb6"></a>
### `main.@group:3`

**ID:** `SYMBOL-2102b53cd242bcb6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:181–210`

```dart
group('3 — světlé téma je opravdu světlé', () {
```

**Účel:** Skupina „světlé téma je opravdu světlé“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 6 případů.

**Postup:** Pro každou předvolbu akcentu zaregistruje jeden test a nakonec test tmavých předvoleb.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a81a4175c8910834"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-a81a4175c8910834` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:183–200`

```dart
test('${preset.id}: světlé plochy, tmavý text, světlý akcent', () {
```

**Účel:** Hlídá světlé téma s danou předvolbou akcentu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `AppTheme.light(accent: preset.palette)` ověří světlý jas tématu i `colorScheme`, pozadí, plochu a barvu textu z `GbColors.light`, rozšíření `GbColors.light` a světlou variantu téže předvolby akcentu (`preset.lightPalette`) v rozšíření i v `primary`. `secondary` je barva rozmezí glykémie, `error` barva `bad` a `tertiary` informační barva světlé sady. Registruje se v cyklu přes `AccentPreset.values` (5 případů).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4796ca11c61922e0"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-4796ca11c61922e0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:203–209`

```dart
test('tmavé předvolby akcentu se NEZMĚNILY', () {
```

**Účel:** Hlídá, že tmavé předvolby akcentu zůstaly beze změny.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro každou předvolbu `paletteFor(Brightness.dark)` vrátí `palette`, `paletteFor(Brightness.light)` vrátí `lightPalette` a obě sady se liší.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-662d68d643453ddd"></a>
### `main.@group:4`

**ID:** `SYMBOL-662d68d643453ddd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:212–255`

```dart
group('4 — volba vzhledu: výchozí tmavý', () {
```

**Účel:** Skupina „volba vzhledu: výchozí tmavý“ nad `AppearanceStore` a `AppearanceMode`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Před každým testem vyprázdní náhradní `SharedPreferences` (`setUp`). Zaregistruje pět testů.

**Vedlejší účinky:** Registrace; `setUp` nastaví prázdné náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0b7b15cea35888b6"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-0b7b15cea35888b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:215–220`

```dart
test('nic uloženo ⇒ tmavý (ThemeMode.dark)', () async {
```

**Účel:** Hlídá výchozí volbu bez uložené hodnoty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `AppearanceStore().load()` vrátí `AppearanceMode.dark` s `ThemeMode.dark` a `AppearanceMode.defaultMode` je tmavý.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9930b1c95431a05d"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-9930b1c95431a05d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:222–231`

```dart
test('převod uložené hodnoty; neznámé / poškozené ⇒ tmavý', () {
```

**Účel:** Hlídá převod uložené hodnoty na volbu vzhledu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `fromId` převede `dark`, `light` a `system`; `null`, prázdný řetězec, `LIGHT`, `svetly` i `auto` dají tmavý režim. Ověří i `themeMode` světlé volby a volby podle systému.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3fbbdc349097ce49"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-3fbbdc349097ce49` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:233–239`

```dart
test('uložení a načtení (světlý, podle systému, zpět tmavý)', () async {
```

**Účel:** Hlídá uložení a zpětné načtení každé volby.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro všechny hodnoty `AppearanceMode.values` volbu uloží a načte zpět stejnou.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a30a95e9b73a526c"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-a30a95e9b73a526c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:241–247`

```dart
test('⛔ starý klíč theme_mode = "light" světlý NEZAPNE', () async {
```

**Účel:** Hlídá, že starý klíč `theme_mode` světlý režim nezapne.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní úložiště obsahuje jen `theme_mode` s hodnotou `light`; `load()` přesto vrátí tmavý režim a klíč `AppearanceStore.prefKey` je jiný než `theme_mode`. Podle úvodního komentáře se starý klíč zálohoval na server, a kdo si kdysi zvolil světlý vzhled ve staré verzi, nemá ho dostat sám.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-87104fa978004234"></a>
### `main.@group:4.@test:5`

**ID:** `SYMBOL-87104fa978004234` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:249–254`

```dart
test('poškozená hodnota typu (int) ⇒ tmavý, bez pádu', () async {
```

**Účel:** Hlídá poškozenou hodnotu jiného typu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pod klíčem volby je celé číslo; `load()` vrátí tmavý režim bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-fe8729a6b434ae78"></a>
### `main.@group:5`

**ID:** `SYMBOL-fe8729a6b434ae78` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:257–286`

```dart
group('5 — semafor glykémie: stejné prahy, jiný odstín', () {
```

**Účel:** Skupina „semafor glykémie: stejné prahy, jiný odstín“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 4 případy.

**Postup:** Pro tmavou a světlou sadu zaregistruje test semaforu a pak dva samostatné testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f3316f42301ad7e7"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-f3316f42301ad7e7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:259–267`

```dart
test('${c.brightness.name}: 3,0 nízko · 6,0 v rozmezí · 12,0 vysoko', () {
```

**Účel:** Hlídá, že `forGlucose` dává v obou režimech stejné zařazení do zón.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro hodnotu pod rozmezím vrátí `gluLow`, pro spodní hranici, střed a horní hranici rozmezí `gluIn` a nad rozmezím `gluHigh`; s vlastní spodní hranicí `low` se zařazení posune. Registruje se v cyklu přes obě sady (2 případy). Test mění jen barvu, ne prahy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d10e97c1273c1f4a"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-d10e97c1273c1f4a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:270–274`

```dart
test('tmavý semafor = dnešní glucoseColor()', () {
```

**Účel:** Hlídá, že tmavý semafor dává totéž co dosavadní funkce `glucoseColor()`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro šest syntetických hodnot porovná `GbColors.dark.forGlucose(v)` s `glucoseColor(v)`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8384d81e94d5b9e8"></a>
### `main.@group:5.@test:3`

**ID:** `SYMBOL-8384d81e94d5b9e8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_tema_2026_11_05_test.dart:276–285`

```dart
test('světlé barvy zón se liší od sebe i od akcentu', () {
```

**Účel:** Hlídá rozlišitelnost barev zón ve světlém režimu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tři barvy zón světlé sady jsou navzájem různé a žádná se neshoduje s akcentem některé světlé předvolby.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart`

Soubor má 203 řádků (SHA-256 obsahu v LF `ab53fabf4007c15bc80fea1fe2147cc45c8a762d01e81241fafc9a011cf4fbaa`). Přidal ho commit `87e2b6589` (5. 11. 2026) a naposledy ho změnil `2fd6d2ed2` (5. 11. 2026). Konstanty `_text` (4,5) a `_velky` (3,0) jsou minima kontrastu pro běžný text a pro velký text nebo ikony. Druhý commit odstranil výjimky tmavého režimu. Definic: 14. Testy celkem: 13 případů.

**Platnost:** Testový kód repozitáře od `87e2b6589` (5. 11. 2026), naposledy změněný v `2fd6d2ed2` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-a6eb82fbd1dadf7e"></a>
### `_kontrast`

**ID:** `SYMBOL-a6eb82fbd1dadf7e` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:20–27`

```dart
double _kontrast(Color popredi, Color pozadi) {
```

**Účel:** Spočítá kontrastní poměr dvou barev.

**Vstupy:** `popredi`, `pozadi` (`Color`).

**Výstup:** `double` poměr (1 až 21).

**Postup:** Poloprůhledné popředí nejdřív složí na pozadí (`Color.alphaBlend`). Kontrastní poměr podle WCAG 2.x: (L₁ + 0,05) / (L₂ + 0,05), kde L₁ je relativní jas světlejší a L₂ tmavší barvy (`computeLuminance`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_over` a test přepínače.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-d34290f0c023f64c"></a>
### `_Par`

**ID:** `SYMBOL-d34290f0c023f64c` · **Druh:** třída · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:33–39`

```dart
class _Par {
```

**Účel:** Jedna kontrolovaná dvojice barev: jméno, popředí, pozadí a požadované minimum.

**Vstupy:** Pole `jmeno`, `popredi`, `pozadi`, `minimum`.

**Výstup:** Neměnná hodnotová třída.

**Postup:** Jen drží data.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_dvojice`, `_dvojiceTematu`, `_over`.

**Čas a souběh:** Neměnná.

<a id="symbol-a98f7d7f71197968"></a>
### `_Par.new`

**ID:** `SYMBOL-a98f7d7f71197968` · **Druh:** konstruktor · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:34–34`

```dart
const _Par(this.jmeno, this.popredi, this.pozadi, this.minimum);
```

**Účel:** Konstantní konstruktor dvojice.

**Vstupy:** `jmeno`, `popredi`, `pozadi`, `minimum`.

**Výstup:** Instance `_Par`.

**Postup:** Přiřadí pole.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_dvojice`, `_dvojiceTematu`.

**Čas a souběh:** Synchronní.

<a id="symbol-2dae35c21043fdb3"></a>
### `_dvojice`

**ID:** `SYMBOL-2dae35c21043fdb3` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:45–121`

```dart
List<_Par> _dvojice(GbColors c) {
```

**Účel:** Sestaví všechny kontrolované dvojice z barevných rolí jedné sady `GbColors`.

**Vstupy:** `c` (`GbColors`).

**Výstup:** `List<_Par>`.

**Postup:** (1) tři úrovně textu na čtyřech plochách `bg`, `surface`, `surface2`, `surface3` s minimem 4,5 : 1; (2) barevný text (tři zóny glykémie, `good`, `warn`, `bad`, `info`) na týchž plochách s minimem 4,5 : 1; (3) barva zóny na vlastním nádechu složeném na `surface` a hlavní text na témže podkladu; (3b) odznaky `warn` a `info` na svém nádechu a vypnutý jezdec přepínače na kolejnici s minimem 3 : 1; (4) informační pruh: jeho text a hlavní text na pozadí pruhu, ikona a rámeček s minimem 3 : 1 a text na informačním nádechu; (5) písmo na plné ploše `good` a `bad`. Komentář uvádí, že tři slabá místa tmavé sady byla 6. 11. 2026 zesílena, takže výjimky nejsou potřeba.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy tokenů v obou skupinách.

**Čas a souběh:** Synchronní.

<a id="symbol-b1e865a91ed19afd"></a>
### `_dvojiceTematu`

**ID:** `SYMBOL-b1e865a91ed19afd` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:124–154`

```dart
List<_Par> _dvojiceTematu(ThemeData t, GbColors c) {
```

**Účel:** Sestaví dvojice, které vznikají až v `ThemeData` podle akcentu.

**Vstupy:** `t` (`ThemeData`), `c` (`GbColors`).

**Výstup:** `List<_Par>`.

**Postup:** Z `colorScheme` a rozšíření `AccentPalette` vezme písmo na `primary`, na silném a stisknutém akcentu, na kartě dávky (`primaryContainer`), na `secondary`, `error` a `tertiaryContainer`, `onSurface` a `onSurfaceVariant` na `surface`, text vybraného čipu, text na akcentním nádechu, akcent jako text na třech plochách, akcent jako ikonu na `surface3` (3 : 1) a nevybranou položku navigace `text3` na `bg`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Rozšíření `AccentPalette` musí v tématu být (`!`), jinak výjimka.

**Volající a návaznosti:** Testy „téma s akcentem“.

**Čas a souběh:** Synchronní.

<a id="symbol-c75471d52cdc3a9d"></a>
### `_over`

**ID:** `SYMBOL-c75471d52cdc3a9d` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:156–167`

```dart
void _over(List<_Par> pary, {required Set<String> vyjimky}) {
```

**Účel:** Ověří seznam dvojic proti minimům.

**Vstupy:** `pary` (`List<_Par>`), pojmenovaný `vyjimky` (`Set<String>`).

**Výstup:** void; selže první nesplněné `expect`.

**Postup:** Pro každou dvojici spočítá poměr; dvojice jmenovaná ve `vyjimky` musí mít jen 3 : 1, ostatní své minimum. Důvod chyby uvádí jméno dvojice, poměr na dvě desetinná místa a minimum. Oba režimy volají s prázdnou množinou výjimek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nesplněné minimum test ukončí chybou.

**Volající a návaznosti:** Testy obou skupin.

**Čas a souběh:** Synchronní.

<a id="symbol-ff82e85e4b10a49d"></a>
### `main`

**ID:** `SYMBOL-ff82e85e4b10a49d` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:169–203`

```dart
void main() {
```

**Účel:** Registrační kořen kontroly kontrastu všech dvojic tokenů v obou režimech.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 13 případů.

**Postup:** Zaregistruje skupinu světlého a skupinu tmavého režimu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7f2b7679d2677bee"></a>
### `main.@group:1`

**ID:** `SYMBOL-7f2b7679d2677bee` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:170–189`

```dart
group('světlý režim — všechny dvojice bez výjimky', () {
```

**Účel:** Skupina „světlý režim — všechny dvojice bez výjimky“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 7 případů.

**Postup:** Zaregistruje test tokenů, test tématu pro každou předvolbu akcentu a test přepínače.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-73669739d128572d"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-73669739d128572d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:171–173`

```dart
test('tokeny (text, glykémie, stavy, info pruh)', () {
```

**Účel:** Hlídá kontrast dvojic tokenů světlé sady.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `_over(_dvojice(GbColors.light), vyjimky: const {})`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-72dda775dd33731b"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-72dda775dd33731b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:176–179`

```dart
test('téma s akcentem ${preset.id}', () {
```

**Účel:** Hlídá kontrast dvojic světlého tématu s danou předvolbou akcentu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Sestaví `AppTheme.light(accent: preset.palette)` a ověří `_dvojiceTematu` bez výjimek. Registruje se v cyklu přes `AccentPreset.values` (5 případů).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-236def190fbb68b9"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-236def190fbb68b9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:182–188`

```dart
test('přepínač: nevybraný jezdec je vidět na kolejnici (≥ 3 : 1)', () {
```

**Účel:** Hlídá, že nevybraný jezdec přepínače je ve světlém režimu vidět na kolejnici.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z `switchTheme` výchozího světlého tématu vyřeší barvu jezdce a kolejnice pro prázdný stav a ověří poměr alespoň 3 : 1.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0fcaae57fb5bb65b"></a>
### `main.@group:2`

**ID:** `SYMBOL-0fcaae57fb5bb65b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:191–202`

```dart
group('tmavý režim — všechny dvojice bez výjimky (R6)', () {
```

**Účel:** Skupina „tmavý režim — všechny dvojice bez výjimky“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 6 případů.

**Postup:** Zaregistruje test tokenů a test tématu pro každou předvolbu akcentu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3ee43575283ff024"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-3ee43575283ff024` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:192–194`

```dart
test('tokeny (text, glykémie, stavy, info pruh)', () {
```

**Účel:** Hlídá kontrast dvojic tokenů tmavé sady.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `_over(_dvojice(GbColors.dark), vyjimky: const {})`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d8d3c83b19767cc2"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-d8d3c83b19767cc2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/svetly_rezim_kontrast_2026_11_05_test.dart:197–200`

```dart
test('téma s akcentem ${preset.id}', () {
```

**Účel:** Hlídá kontrast dvojic tmavého tématu s danou předvolbou akcentu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Sestaví `AppTheme.dark(accent: preset.palette)` a ověří `_dvojiceTematu` bez výjimek. Registruje se v cyklu (5 případů).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart`

Soubor má 210 řádků (SHA-256 obsahu v LF `5355c0141c16fc1f5a772c0531a34152ca4db4fe683bd9ed3ed9ff45760e9763`). Přidal ho commit `9149422ef` (5. 11. 2026). Vznikl spolu s převodem stavebnice `widgets/ds` na barvy z tématu. Konstanty `_darkSurface` až `_darkText3` jsou tmavé hodnoty opsané z `DT` před zavedením světlého režimu. Definic: 12. Testy celkem: 15 případů.

**Platnost:** Testový kód repozitáře od `9149422ef` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-0c24912fda432298"></a>
### `_pump`

**ID:** `SYMBOL-0c24912fda432298` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:25–38`

```dart
Future<void> _pump(WidgetTester tester, ThemeData theme, Widget child) =>
```

**Účel:** Vykreslí widget v aplikaci s daným tématem a českou lokalizací.

**Vstupy:** `tester`, `theme` (`ThemeData`), `child` (`Widget`).

**Výstup:** `Future<void>` z `tester.pumpWidget`.

**Postup:** `MaterialApp` s tématem, jazykem `cs` a delegáty `AppLocalizations`; `child` je v posouvatelném `Scaffold` s okrajem 8.

**Vedlejší účinky:** Vykreslení ve stromu testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Všechny widgetové testy souboru.

**Čas a souběh:** Asynchronní.

<a id="symbol-4b7e9ea59bf75a43"></a>
### `_textColor`

**ID:** `SYMBOL-4b7e9ea59bf75a43` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:40–41`

```dart
Color? _textColor(WidgetTester tester, String text) =>
```

**Účel:** Vrátí barvu písma widgetu `Text` s daným textem.

**Vstupy:** `tester`, `text`.

**Výstup:** `Color?`.

**Postup:** `tester.widget<Text>(find.text(text)).style?.color`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Když text chybí nebo je víckrát, `tester.widget` vyhodí výjimku.

**Volající a návaznosti:** Widgetové testy.

**Čas a souběh:** Synchronní.

<a id="symbol-a11479072153c61a"></a>
### `_boxColor`

**ID:** `SYMBOL-a11479072153c61a` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:43–48`

```dart
Color? _boxColor(WidgetTester tester, Finder f) {
```

**Účel:** Vrátí barvu plochy `Container`.

**Vstupy:** `tester`, `f` (`Finder`).

**Výstup:** `Color?`.

**Postup:** Má-li kontejner `BoxDecoration`, vrátí její barvu, jinak `color`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jako `_textColor`.

**Volající a návaznosti:** Testy odznaku a přepínače.

**Čas a souběh:** Synchronní.

<a id="symbol-ed20d1049502edea"></a>
### `main`

**ID:** `SYMBOL-ed20d1049502edea` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:59–210`

```dart
void main() {
```

**Účel:** Registrační kořen testů stavebnice `widgets/ds` v tmavém a světlém tématu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 8 testů; celkem 15 případů.

**Postup:** Vytvoří mapu dvou režimů (`AppTheme.dark()` s `GbColors.dark`, `AppTheme.light()` s `GbColors.light`). Zaregistruje kontrolu konstant a pak pro každý režim sedm widgetových testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-78c28f174f278105"></a>
### `main.@test:1`

**ID:** `SYMBOL-78c28f174f278105` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:65–73`

```dart
test('tmavá sada = dnešní hodnoty (kontrola konstant testu)', () {
```

**Účel:** Kontrola konstant testu: tmavá sada má hodnoty opsané z `DT` před zavedením světlého režimu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Porovná `surface`, `surface2`, `surface3`, `border` a tři úrovně textu `GbColors.dark` s konstantami souboru `_dark…`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-da5fb5188199e13e"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-da5fb5188199e13e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:79–93`

```dart
testWidgets('$jmeno: AppCard bez barvy = karta tématu', (tester) async {
```

**Účel:** Hlídá, že `AppCard` bez vlastní barvy kreslí kartu tématu.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vykreslí `AppCard`; první `Container` uvnitř má barvu `surface` a horní okraj barvy `border` aktuální sady. Registruje se pro oba režimy (2 případy).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-3b5f85890b30c155"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-3b5f85890b30c155` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:95–115`

```dart
testWidgets('$jmeno: StatusBadge — podklad a písmo podle druhu', (tester) async {
```

**Účel:** Hlídá podklad a písmo `StatusBadge` podle druhu.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro druhy `good`, `warn`, `bad`, `neutral` a `info` vykreslí odznak a ověří barvu písma (`good`, `warn`, `bad`, `text2`, `info`) a barvu nejbližšího kontejneru (nádechy zón, `surface3`, `infoTint`). 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-a0a39b14d9d3f63d"></a>
### `main.@testWidgets:3`

**ID:** `SYMBOL-a0a39b14d9d3f63d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:117–142`

```dart
testWidgets('$jmeno: MenuRow a DsListRow — text tématu', (tester) async {
```

**Účel:** Hlídá barvy textu řádků `MenuRow` a `DsListRow`.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Titulek a hodnota mají `text`, podtitulek a meta `text2`, čas a šipka `chevron_right` `text3`. 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-32d594adeaec5f5b"></a>
### `main.@testWidgets:4`

**ID:** `SYMBOL-32d594adeaec5f5b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:144–154`

```dart
testWidgets('$jmeno: StatTile — popisek, hodnota, plocha', (tester) async {
```

**Účel:** Hlídá barvy `StatTile`.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V řadě s jednou dlaždicí má popisek (zobrazený velkými písmeny „TIR“) barvu `text3` a hodnota `text`. Plochu dlaždice test přes barvu neověřuje. 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-385f30501e49160f"></a>
### `main.@testWidgets:5`

**ID:** `SYMBOL-385f30501e49160f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:156–175`

```dart
testWidgets('$jmeno: AppButton soft, AppChip, AppToggle', (tester) async {
```

**Účel:** Hlídá měkké tlačítko, čip a přepínač.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text `AppButton` varianty `soft` má `text`, text `AppChip` `text2` a poslední kontejner vypnutého `AppToggle` (jezdec) `knobOff`. 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-051e7ba187c906cb"></a>
### `main.@testWidgets:6`

**ID:** `SYMBOL-051e7ba187c906cb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:177–189`

```dart
testWidgets('$jmeno: BigGlucoseReadout — semafor z tématu', (tester) async {
```

**Účel:** Hlídá semafor velkého čísla glykémie `BigGlucoseReadout`.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro tři syntetické hodnoty (pod, v a nad rozmezím) má první `Text` barvu `gluLow`, `gluIn` a `gluHigh` aktuální sady; jednotka `mmol/L` má `text2`. 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-b8c571f7db624f7f"></a>
### `main.@testWidgets:7`

**ID:** `SYMBOL-b8c571f7db624f7f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_ds_2026_11_05_test.dart:191–208`

```dart
testWidgets('$jmeno: TirBar — segmenty a legenda', (tester) async {
```

**Účel:** Hlídá segmenty a legendu `TirBar`.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Mezi barvami kontejnerů jsou všechny tři barvy zón; všechny texty legendy mají jedinou barvu `text2`. 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

## Soubor `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart`

Soubor má 183 řádků (SHA-256 obsahu v LF `16dfe11b2510e2d0cee0f10b11455db7b8ded2cfe367856b088eb1070db637d4`). Přidal ho commit `a570ad11f` (5. 11. 2026). Vznikl spolu s volbou vzhledu v Nastavení. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart` (náhradní služba uživatelského nastavení). Definic: 14. Testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře od `a570ad11f` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-7a0c740e585b9e5c"></a>
### `_app`

**ID:** `SYMBOL-7a0c740e585b9e5c` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:34–49`

```dart
Widget _app(AppSettingsNotifier notifier) => ListenableBuilder(listenable: notifier, builder: (context, _) => MaterialApp(locale: const Locale('cs'), localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales,
```

**Účel:** Sestaví aplikaci řízenou notifierem nastavení s dlaždicí volby vzhledu.

**Vstupy:** `notifier` (`AppSettingsNotifier`).

**Výstup:** `Widget` (`ListenableBuilder` s `MaterialApp`).

**Postup:** Při každé změně notifieru znovu sestaví `MaterialApp` s jazykem `cs`, světlým i tmavým tématem podle akcentu a `themeMode` z notifieru; v těle je `ListView` s `AppearanceModeTile`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy dlaždice.

**Čas a souběh:** Synchronní sestavení.

<a id="symbol-35211f94bb61a146"></a>
### `_barvy`

**ID:** `SYMBOL-35211f94bb61a146` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:51–52`

```dart
GbColors _barvy(WidgetTester tester) =>
```

**Účel:** Vrátí barevnou sadu platnou v místě dlaždice.

**Vstupy:** `tester`.

**Výstup:** `GbColors`.

**Postup:** `GbColors.of` nad elementem nalezeným klíčem `AppearanceModeTile.tileKey`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez dlaždice ve stromu výjimka.

**Volající a návaznosti:** Widgetové testy.

**Čas a souběh:** Synchronní.

<a id="symbol-5f68ed15efbf633b"></a>
### `main`

**ID:** `SYMBOL-5f68ed15efbf633b` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:54–183`

```dart
void main() {
```

**Účel:** Registrační kořen testů volby „Tmavý / světlý režim“ v Nastavení.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny a 1 test; celkem 9 případů.

**Postup:** `setUp` před každým testem vyprázdní náhradní `SharedPreferences`. Zaregistruje skupinu notifieru, test klíče a skupinu dlaždice.

**Vedlejší účinky:** Registrace; `setUp` nastaví prázdné náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6daba1845a660861"></a>
### `main.@group:1`

**ID:** `SYMBOL-6daba1845a660861` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:57–112`

```dart
group('notifier', () {
```

**Účel:** Skupina „notifier“ nad `AppSettingsNotifier` s náhradní službou nastavení.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d37e46bbc8fce513"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-d37e46bbc8fce513` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:58–67`

```dart
test('výchozí = tmavý (i po load bez uložené volby)', () async {
```

**Účel:** Hlídá výchozí tmavý režim notifieru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nový notifier i notifier po `load()` bez uložené volby má `appearance` tmavý a `themeMode` `ThemeMode.dark`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4916d6a48b41ec52"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-4916d6a48b41ec52` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:69–91`

```dart
test('setAppearance: hned platí, uloží se, přežije restart', () async {
```

**Účel:** Hlídá okamžité použití, uložení a obnovu volby.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `setAppearance(light)` hned přepne `themeMode`, zavolá posluchače jednou a uloží `light` pod `AppearanceStore.prefKey`. Druhý notifier po `load()` má světlý režim. Volba podle systému přepne na `ThemeMode.system`; druhé nastavení stejné hodnoty posluchače už nevolá.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1ef8d75a120fda3f"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-1ef8d75a120fda3f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:93–99`

```dart
test('⛔ starý theme_mode = light světlý nezapne', () async {
```

**Účel:** Hlídá, že starý `theme_mode` = `light` světlý režim nezapne.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní služba nastavení vrací pro `getThemeMode()` hodnotu `light`; po `load()` zůstane `ThemeMode.dark`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3c75221218d611cb"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-3c75221218d611cb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:101–111`

```dart
test('legacy setThemeMode (obnova ze zálohy) volbu vzhledu nemění', () async {
```

**Účel:** Hlídá, že dosavadní `setThemeMode` (obnova ze zálohy) volbu vzhledu nemění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po volbě světlého režimu `setThemeMode('dark')` volbu nezmění; po volbě tmavého `setThemeMode('light')` zůstane `ThemeMode.dark`.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1e7178c74c71ad85"></a>
### `main.@test:1`

**ID:** `SYMBOL-1e7178c74c71ad85` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:114–117`

```dart
test('klíč = AppearanceStore.prefKey a patří k zařízení (nemaže se)', () {
```

**Účel:** Hlídá klíč volby a jeho zařazení mezi nastavení zařízení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `PrefKeys.appVzhledRezim` je totéž co `AppearanceStore.prefKey` a je v `AccountSwitchCleanup.prefsZarizeni`, takže při přepnutí účtu zůstává.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-33ed39fb1e11932e"></a>
### `main.@group:2`

**ID:** `SYMBOL-33ed39fb1e11932e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:119–182`

```dart
group('dlaždice v Nastavení', () {
```

**Účel:** Skupina „dlaždice v Nastavení“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje tři widgetové testy a textovou kontrolu zapojení.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-cc4fe522162b7375"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-cc4fe522162b7375` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:120–129`

```dart
testWidgets('výchozí: „Tmavý (výchozí)", appka tmavá', (tester) async {
```

**Účel:** Hlídá výchozí podobu dlaždice.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vykreslí `_app`; je vidět „Tmavý / světlý režim“ a „Tmavý (výchozí)“ a sada v místě dlaždice je tmavá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-c79f0588fbd12d4f"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-c79f0588fbd12d4f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:131–158`

```dart
testWidgets('výběr Světlý ⇒ appka světlá; zpět Tmavý ⇒ tmavá', (tester) async {
```

**Účel:** Hlídá výběr světlého a zpět tmavého režimu z dialogu.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Klepne na dlaždici; v nabídce jsou položky s klíčem `b9-rezim-<id>` pro všechny volby a text s „nízko červená“. Po výběru světlého režimu (po `pumpAndSettle`, protože změna tématu animuje) je volba světlá, sada světlá a dlaždice ukazuje „Světlý“. Druhým výběrem tmavého režimu se sada vrátí na tmavou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-3f795428c387f5f6"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-3f795428c387f5f6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:160–174`

```dart
testWidgets('Podle systému: řídí se jasem telefonu', (tester) async {
```

**Účel:** Hlídá volbu podle systému.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nastaví volbu podle systému a světlý jas platformy (`platformBrightnessTestValue`, po testu vrácen přes `addTearDown`); sada je světlá. Po přepnutí jasu na tmavý je sada tmavá.

**Vedlejší účinky:** Dočasně mění testovací jas platformy; vrací ho `addTearDown`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-0f2386d3ed93a1fe"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-0f2386d3ed93a1fe` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/svetly_rezim_volba_2026_11_05_test.dart:176–181`

```dart
test('Nastavení: dlaždice je zapojená', () {
```

**Účel:** Hlídá zapojení dlaždice ve stránce Nastavení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj `lib/presentation/pages/settings/settings_page.dart` obsahuje `AppearanceModeTile(notifier:`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart`

Soubor má 362 řádků (SHA-256 obsahu v LF `2fc888ba6f41b37ff716028529cd17f132abcba5c8b04376e3228f81b61e5a79`). Přidal ho commit `a570ad11f` (5. 11. 2026). Vznikl spolu s volbou vzhledu. Konstanty `_sirka` a `_vyska` (390 × 844) a `_pomer` (2) určují velikost snímku, `_ulozit` čte proměnnou prostředí `GB_SNIMKY`. Snímky PNG se ukládají jen na vyžádání; běžný běh repozitář nemění. Definic: 10. Testy celkem: 6 případů.

**Platnost:** Testový kód repozitáře od `a570ad11f` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-d99a88fd1a6f1516"></a>
### `_MockBolusApi`

**ID:** `SYMBOL-d99a88fd1a6f1516` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:47–47`

```dart
class _MockBolusApi extends Mock implements BolusCalculatorApiClient {}
```

**Účel:** Náhradní klient výpočtu návrhu dávky (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída `Mock implements BolusCalculatorApiClient`.

**Postup:** Chování určuje `when` ve `setUp` skupiny.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina „karta dávky“.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-5688e1e60c9e9d68"></a>
### `_nactiFonty`

**ID:** `SYMBOL-5688e1e60c9e9d68` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:55–77`

```dart
Future<void> _nactiFonty() async {
```

**Účel:** Načte písma pro věrné snímky.

**Vstupy:** Žádné.

**Výstup:** `Future<void>`.

**Postup:** Z `assets/fonts/` načte pět řezů písma `HankenGrotesk`. Je-li nastavena proměnná `FLUTTER_ROOT` a existuje písmo ikon Materialu v cache SDK, načte i ikony; jinak je snímek bez ikon a test kvůli tomu nepadá.

**Vedlejší účinky:** Čtení souborů písma, registrace písem ve Flutteru testu.

**Chyby a meze:** Chybějící soubor `HankenGrotesk` vyhodí výjimku.

**Volající a návaznosti:** `setUpAll` v `main`.

**Čas a souběh:** Asynchronní, jednou před testy.

<a id="symbol-55db95277bf8673d"></a>
### `_navrhDavky`

**ID:** `SYMBOL-55db95277bf8673d` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:79–108`

```dart
Map<String, dynamic> _navrhDavky() {
```

**Účel:** Vrátí syntetickou odpověď návrhu dávky pro kartu dávky.

**Vstupy:** Žádné.

**Výstup:** `Map<String, dynamic>`.

**Postup:** Mapa s polem návrhu, zdrojem `icr`, vysokou spolehlivostí, prázdnými varováními, časem vzniku a vypršení za 15 minut od `DateTime.now()` a rozpisem. Hodnoty jsou vymyšlené pro snímek; test je nehodnotí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `when(api.suggest)` ve `setUp`.

**Čas a souběh:** Synchronní; čas podle hodin testu.

<a id="symbol-5c01b6b206e46b10"></a>
### `_stavebnice`

**ID:** `SYMBOL-5c01b6b206e46b10` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:112–174`

```dart
Widget _stavebnice() => ListView(padding: const EdgeInsets.all(16), children: const [ SectionLabel('Glykémie'), AppCard(child: BigGlucoseReadout(value: 3.2, trendText: '↘')), SizedBox(height: 12),
```

**Účel:** Scéna „stavebnice“: ukázka prvků `widgets/ds` na jedné obrazovce.

**Vstupy:** Žádné.

**Výstup:** `Widget` (`ListView`).

**Postup:** Nadpis oddílu, dvě karty s velkým číslem glykémie (syntetická hodnota pod a nad rozmezím, se šipkou trendu), pět odznaků (V rozmezí, Pozor, Nízko, Info, Neutrální), lišta TIR, tři dlaždice statistik, řádek jídla a řádek nabídky, dvě tlačítka, dva čipy a dva přepínače.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test „stavebnice“.

**Čas a souběh:** Synchronní.

<a id="symbol-c490b6576fce975f"></a>
### `_vyfot`

**ID:** `SYMBOL-c490b6576fce975f` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:176–240`

```dart
Future<void> _vyfot(WidgetTester tester, {
```

**Účel:** Vykreslí scénu v daném tématu, zkontroluje barvy a pořídí snímek PNG.

**Vstupy:** `tester`, pojmenované `jmeno`, `tema`, `body`.

**Výstup:** `Future<void>`.

**Postup:** Vykreslí `MaterialApp` s tématem a jazykem `cs` v `RepaintBoundary` a šestkrát posune čas o 100 ms. Ve světlém režimu žádný `RichText` nesmí mít barvu písma tmavé palety (tři úrovně `DT.text`), jinak by šlo o světlý text na světlém pozadí. Pak v `runAsync` převede hranici na obrázek s poměrem 2, ověří, že pixel (2, 2) má barvu pozadí tématu s tolerancí 2 v každém kanálu, a vytvoří PNG. Soubor `../docs/design/obrazky/<jmeno>.png` zapíše jen při proměnné prostředí `GB_SNIMKY=1`.

**Vedlejší účinky:** Při `GB_SNIMKY=1` zápis PNG do `docs/design/obrazky/` v repozitáři; jinak žádné.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou.

**Volající a návaznosti:** Všechny tři testy snímků.

**Čas a souběh:** Asynchronní; obrázek v `runAsync`.

<a id="symbol-4647dcab4c65f63b"></a>
### `main`

**ID:** `SYMBOL-4647dcab4c65f63b` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:242–362`

```dart
void main() {
```

**Účel:** Registrační kořen testů snímků klíčových částí aplikace v tmavém a světlém režimu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 skupinu a 2 testy; celkem 6 případů.

**Postup:** Vytvoří mapu dvou témat, v `setUpAll` načte písma a definuje lokální funkci `velikost` (okno 390 × 844 při poměru 2, po testu vrácené). Pro každý režim zaregistruje snímek stavebnice a dialogu léčby hypa a pak skupinu karty dávky.

**Vedlejší účinky:** Registrace; `setUpAll` načte písma.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0c2afed74c424116"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-0c2afed74c424116` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:257–265`

```dart
testWidgets('stavebnice — ${r.key}', (tester) async {
```

**Účel:** Snímek stavebnice v daném režimu.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nastaví velikost okna a zavolá `_vyfot` se scénou `_stavebnice` a jménem `b9-stavebnice-<režim>`. 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-df1c9507a6109b3b"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-df1c9507a6109b3b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:267–278`

```dart
testWidgets('léčba hypa (RescueDialog) — ${r.key}', (tester) async {
```

**Účel:** Snímek dialogu léčby hypa (`RescueDialog`) v daném režimu.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nastaví velikost okna, prázdné náhradní `SharedPreferences` a vyprázdní `GetIt` (i po testu). Vyfotí `RescueDialog` se syntetickou hodnotou pod rozmezím pod jménem `b9-hypo-<režim>`. 2 případy.

**Vedlejší účinky:** Vyprázdnění kontejneru `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-66eaaca16dafd9b0"></a>
### `main.@group:1`

**ID:** `SYMBOL-66eaaca16dafd9b0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:281–361`

```dart
group('karta dávky', () {
```

**Účel:** Skupina „karta dávky“: snímek karty návrhu dávky v obou režimech.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 2 případy.

**Postup:** `setUp` připraví prázdné náhradní úložiště, zapne automatické zobrazení rozpisu výpočtu, databázi v paměti, náhradní klient s odpovědí `_navrhDavky` pro jakékoli argumenty `suggest`, registrace `AppDatabase` a `RescueEventDao` v `GetIt` a jedno syntetické čtení glykémie ze zdroje `dexcom_share` staré 2 minuty. `tearDown` vrátí rozpis, vyprázdní `GetIt` a zavře databázi. Pro každý režim zaregistruje jeden widgetový test.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění statický příznak rozpisu, `GetIt` a databázi v paměti.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5c5b2d4acdd6dcc1"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-5c5b2d4acdd6dcc1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/svetly_rezim_snimky_2026_11_05_test.dart:330–359`

```dart
testWidgets('karta dávky — ${r.key}', (tester) async {
```

**Účel:** Snímek karty dávky v daném režimu.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vytvoří `BolusCalculatorCubit` nad náhradním klientem a databází, v `runAsync` načte návrh pro jídlo 1, jednu porci a syntetické sacharidy a vyfotí `MealInsightCard` pod jménem `b9-karta-davky-<režim>`; nakonec cubit zavře. Kontrolují se jen barvy a pozadí snímku, ne obsah návrhu. 2 případy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

## Soubor `mobile/test/presentation/r8_c1_stitek_spolehlivosti_kontrast_2026_11_06_test.dart`

Soubor má 218 řádků (SHA-256 obsahu v LF `2a7dfaee956f7ed1417ee353e9571e9a5190b6332ee5bfcd9088031117ec5456`). Přidal ho commit `f9f94d968` (5. 11. 2026) a naposledy ho změnil `bce0fd7bd` (5. 11. 2026). Vznikl spolu se štítkem spolehlivosti z tématu; druhý commit rozšířil testovací okno, protože testovací písmo je širší než skutečné. Návrh dávky dodává náhradní klient; karta se jen vykreslí a měří se kontrast. Definic: 7. Testy celkem: 6 případů.

**Platnost:** Testový kód repozitáře od `f9f94d968` (5. 11. 2026), naposledy změněný v `bce0fd7bd` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-7f8015f53ee32ed2"></a>
### `_MockBolusApi`

**ID:** `SYMBOL-7f8015f53ee32ed2` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/r8_c1_stitek_spolehlivosti_kontrast_2026_11_06_test.dart:26–26`

```dart
class _MockBolusApi extends Mock implements BolusCalculatorApiClient {}
```

**Účel:** Náhradní klient výpočtu návrhu dávky (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída `Mock implements BolusCalculatorApiClient`.

**Postup:** Chování nastavuje `when` v testu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-4ada9231ff37222a"></a>
### `_kontrast`

**ID:** `SYMBOL-4ada9231ff37222a` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c1_stitek_spolehlivosti_kontrast_2026_11_06_test.dart:28–35`

```dart
double _kontrast(Color popredi, Color pozadi) {
```

**Účel:** Spočítá kontrastní poměr dvou barev.

**Vstupy:** `popredi`, `pozadi`.

**Výstup:** `double`.

**Postup:** Poloprůhledné popředí složí na pozadí. Kontrastní poměr podle WCAG 2.x: (L₁ + 0,05) / (L₂ + 0,05), kde L₁ je relativní jas světlejší a L₂ tmavší barvy (`computeLuminance`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetový test štítku.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-b4a9fe8f95021d75"></a>
### `_navrh`

**ID:** `SYMBOL-b4a9fe8f95021d75` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c1_stitek_spolehlivosti_kontrast_2026_11_06_test.dart:37–66`

```dart
Map<String, dynamic> _navrh(String confidence) {
```

**Účel:** Vrátí syntetickou odpověď návrhu dávky s danou spolehlivostí.

**Vstupy:** `confidence` (`high`, `medium`, `low`).

**Výstup:** `Map<String, dynamic>`.

**Postup:** Stejná vymyšlená odpověď jako u testu snímků, jen s jiným identifikátorem návrhu a se zadanou spolehlivostí. Test hodnoty návrhu nehodnotí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `when(api.suggest)` v testu.

**Čas a souběh:** Synchronní.

<a id="symbol-7f684dc51b03a9f5"></a>
### `_barvaPlochy`

**ID:** `SYMBOL-7f684dc51b03a9f5` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c1_stitek_spolehlivosti_kontrast_2026_11_06_test.dart:69–87`

```dart
Color? _barvaPlochy(Widget w, ThemeData tema) {
```

**Účel:** Vrátí barvu plochy, kterou widget sám kreslí.

**Vstupy:** `w` (`Widget`), `tema` (`ThemeData`).

**Výstup:** `Color?` (`null` = průhledný nebo nic).

**Postup:** `Container`: barva dekorace, jinak `color`; `DecoratedBox`: barva dekorace; `ColoredBox`: `color`; `Card`: vlastní barva, jinak karta tématu; `Material`: průhledný typ vrací `null`, jinak barva nebo `canvasColor`; `Scaffold`: pozadí nebo pozadí tématu. Ostatní widgety `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_skutecnePozadi`.

**Čas a souběh:** Synchronní.

<a id="symbol-e9b55567aa70e9e1"></a>
### `_skutecnePozadi`

**ID:** `SYMBOL-e9b55567aa70e9e1` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c1_stitek_spolehlivosti_kontrast_2026_11_06_test.dart:91–106`

```dart
Color _skutecnePozadi(WidgetTester tester, Finder text, ThemeData tema) {
```

**Účel:** Složí skutečné pozadí pod textem.

**Vstupy:** `tester`, `text` (`Finder`), `tema`.

**Výstup:** `Color`.

**Postup:** Prochází předky elementu textu a sbírá neprůhledné i poloprůhledné plochy, dokud nenarazí na plně neprůhlednou. Pak je odspodu složí na pozadí obrazovky tématu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text musí být ve stromu, jinak výjimka.

**Volající a návaznosti:** Widgetový test štítku.

**Čas a souběh:** Synchronní.

<a id="symbol-ccdc2d4ae38fd816"></a>
### `main`

**ID:** `SYMBOL-ccdc2d4ae38fd816` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c1_stitek_spolehlivosti_kontrast_2026_11_06_test.dart:108–218`

```dart
void main() {
```

**Účel:** Registrační kořen testu čitelnosti štítku spolehlivosti na kartě dávky.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 6 případů.

**Postup:** `setUp` připraví prázdné náhradní úložiště, vypne automatický rozpis, databázi v paměti, náhradní klient, registrace v `GetIt` a jedno syntetické čtení glykémie staré 2 minuty; `tearDown` vyprázdní `GetIt` a zavře databázi. Pro dva režimy a tři štítky („Spolehlivé“, „⚠ Orientační — ověřte“, „Omezené“) zaregistruje widgetový test.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění statický příznak rozpisu, `GetIt` a databázi v paměti.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a56bd33ecf2402a7"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-a56bd33ecf2402a7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/r8_c1_stitek_spolehlivosti_kontrast_2026_11_06_test.dart:151–215`

```dart
testWidgets('štítek ${s.key} — ${r.key}: text ≥ 4,5 : 1 vůči pozadí', (tester) async {
```

**Účel:** Hlídá kontrast štítku spolehlivosti vůči skutečnému pozadí.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nastaví široké okno (testovací písmo je širší než skutečné a řádky by jinak přetekly), náhradní klient vrátí `_navrh` s danou spolehlivostí, cubit v `runAsync` načte návrh a vykreslí se `MealInsightCard`. Po čtyřech krocích po 100 ms najde právě jeden text štítku, vezme jeho barvu, složí pozadí přes `_skutecnePozadi` a ověří poměr alespoň 4,5 : 1. Úvodní komentář uvádí, že dříve bílé písmo na poloprůhledné barvě na bílé kartě dávalo asi 1,3–1,4 : 1. Registruje se v cyklu přes dva režimy a tři štítky (6 případů). Logiku karty test nemění ani nehodnotí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

## Soubor `mobile/test/presentation/r8_c2_barvy_glykemie_z_tematu_2026_11_06_test.dart`

Soubor má 44 řádků (SHA-256 obsahu v LF `bcf3abf85751052743fbb3317adfa322896c87c0074b3dcbc4858a112c5ec26b`). Přidal ho commit `eae2e8c7b` (5. 11. 2026). Vznikl spolu s převodem barvy glykémie v ručním zadání a v detailu senzorů Libre a Dexcom na `context.gb.forGlucose`. Definic: 4. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `eae2e8c7b` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-80c4b8aadfc8c471"></a>
### `_telo`

**ID:** `SYMBOL-80c4b8aadfc8c471` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c2_barvy_glykemie_z_tematu_2026_11_06_test.dart:15–20`

```dart
String _telo(String src) {
```

**Účel:** Vyřízne ze zdroje stránky tělo metody `_glucoseColor`.

**Vstupy:** `src` (text souboru).

**Výstup:** `String` od `Color _glucoseColor(` po první následující `\n  }`.

**Postup:** Najde začátek metody (musí existovat, jinak `expect` selže) a vrátí úsek do konce bloku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící metoda test ukončí chybou.

**Volající a návaznosti:** Test barvy glykémie.

**Čas a souběh:** Synchronní.

<a id="symbol-6cf8f4b597c3dd2d"></a>
### `main`

**ID:** `SYMBOL-6cf8f4b597c3dd2d` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c2_barvy_glykemie_z_tematu_2026_11_06_test.dart:22–44`

```dart
void main() {
```

**Účel:** Registrační kořen kontroly barvy glykémie v ručním zadání a v detailu senzorů Libre a Dexcom.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 4 případy.

**Postup:** Pro tři soubory stránek zaregistruje textovou kontrolu a pak test semaforu tématu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-81beaff26b8faa6f"></a>
### `main.@test:1`

**ID:** `SYMBOL-81beaff26b8faa6f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/r8_c2_barvy_glykemie_z_tematu_2026_11_06_test.dart:28–32`

```dart
test('$soubor: barva glykémie z tématu', () {
```

**Účel:** Hlídá, že stránka bere barvu glykémie z tématu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V těle `_glucoseColor` souboru `manual_glucose_entry_page.dart`, `sensor_libre_page.dart` nebo `sensor_dexcom_page.dart` je volání `context.gb.forGlucose(` a žádné `Colors.`. Registruje se v cyklu (3 případy).

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c804b8e67e7b87ac"></a>
### `main.@test:2`

**ID:** `SYMBOL-c804b8e67e7b87ac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/r8_c2_barvy_glykemie_z_tematu_2026_11_06_test.dart:35–43`

```dart
test('semafor tématu: prahy 3,9 / 10,0 beze změny', () {
```

**Účel:** Hlídá, že semafor tématu zachovává prahy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro světlou i tmavou sadu s hranicemi `low: 3.9` a `high: 10.0`: těsně pod spodní hranicí `gluLow`, na spodní i horní hranici `gluIn`, těsně nad horní hranicí `gluHigh`; `gluLow` není `Colors.red`. Prahy test jen opisuje, nehodnotí je.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/r8_c3_denik_barvy_z_tematu_2026_11_06_test.dart`

Soubor má 45 řádků (SHA-256 obsahu v LF `6bba31c954f54ad53c73d21deaa6a038f7654db9ee5a2518e69ab2773aaac4d7`). Přidal ho commit `30330677f` (5. 11. 2026). Vznikl spolu s barvami Deníku z tématu. Konstanta `_soubor` je cesta ke stránce Deníku. Definic: 4. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `30330677f` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-4518359e325e5883"></a>
### `_usek`

**ID:** `SYMBOL-4518359e325e5883` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c3_denik_barvy_z_tematu_2026_11_06_test.dart:11–15`

```dart
String _usek(String src, String zacatek, String konec) {
```

**Účel:** Vrátí úsek zdroje mezi dvěma značkami.

**Vstupy:** `src`, `zacatek`, `konec`.

**Výstup:** `String`.

**Postup:** Najde `zacatek` (musí existovat) a vrátí text do prvního výskytu `konec` za ním.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící začátek test ukončí chybou.

**Volající a návaznosti:** Oba testy.

**Čas a souběh:** Synchronní.

<a id="symbol-c99d7cf9c519b221"></a>
### `main`

**ID:** `SYMBOL-c99d7cf9c519b221` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/r8_c3_denik_barvy_z_tematu_2026_11_06_test.dart:17–45`

```dart
void main() {
```

**Účel:** Registrační kořen kontroly barev Deníku ve světlém režimu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** `setUpAll` načte zdroj `record_history_page.dart`; když soubor na očekávané cestě není, hledá ho rekurzivně ve složce `lib`. Zaregistruje dva testy.

**Vedlejší účinky:** Registrace; `setUpAll` čte soubor aplikace jako text.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0c2a6ce15cd5234d"></a>
### `main.@test:1`

**ID:** `SYMBOL-0c2a6ce15cd5234d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/r8_c3_denik_barvy_z_tematu_2026_11_06_test.dart:29–38`

```dart
test('ikona tlaku: barvy z tématu, prahy beze změny', () {
```

**Účel:** Hlídá barvy ikony tlaku a nezměněné prahy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V úseku od `Widget _buildBPTile(` po `return ListTile(` není `Colors.`, jsou tam `gb.bad`, `gb.warn`, `gb.gluHigh` a `gb.good` a zůstávají porovnání `>= 140`, `>= 90`, `>= 130`, `>= 80` a `>= 120`. Úvodní komentář uvádí původní kontrast ikony 1,63 : 1.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c45f8716c634cbf9"></a>
### `main.@test:2`

**ID:** `SYMBOL-c45f8716c634cbf9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/r8_c3_denik_barvy_z_tematu_2026_11_06_test.dart:40–44`

```dart
test('čas a datum záznamu: text3 z tématu', () {
```

**Účel:** Hlídá barvu času a data záznamu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve třídě `_TimeChip` (od `class _TimeChip` po první `\n}\n`) není `Colors.grey` a je `context.gb.text3`. Úvodní komentář uvádí původní kontrast 2,68 : 1.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/theme/p5_barvy_z_tematu_2026_11_10_test.dart`

Soubor má 219 řádků (SHA-256 obsahu v LF `658a3f459239e538bff72988e9f9f9b3a966b1941d312c39b88e29975a53ce14`). Přidal ho commit `fab4946a5` (10. 11. 2026), dalších 7 commitů ho měnilo do `d70363a66` (10. 11. 2026). Vznikl 10. 11. 2026 v sérii osmi commitů, které postupně převáděly obrazovky na barvy z tématu; každý přidal své soubory do mapy `prevedene` (40 souborů, u každého povolený počet `Colors.white`). Regulární výrazy `_natvrdoHex` a `_natvrdoColors` hledají `Color(0x` a `Colors.<jméno>`. Definic: 5. Testy celkem: 43 případů.

**Platnost:** Testový kód repozitáře od `fab4946a5` (10. 11. 2026), naposledy změněný v `d70363a66` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.45.0+59, které se přeskočilo, takže u majitele je od 1.46.0+60 (`2aef011b2`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-82d1a1f05076f09e"></a>
### `main`

**ID:** `SYMBOL-82d1a1f05076f09e` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/p5_barvy_z_tematu_2026_11_10_test.dart:75–219`

```dart
void main() {
```

**Účel:** Registrační kořen strážce, že převedené obrazovky nemají barvy zapsané natvrdo.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 43 případů.

**Postup:** Pro každou položku mapy `prevedene` zaregistruje kontrolu souboru a pak tři testy hodnot tokenů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4d287b953dbfb80e"></a>
### `main.@test:1`

**ID:** `SYMBOL-4d287b953dbfb80e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5_barvy_z_tematu_2026_11_10_test.dart:77–101`

```dart
test('P5 ${e.key}: žádné barvy natvrdo', () {
```

**Účel:** Hlídá, že převedený soubor nemá barvy natvrdo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Přečte soubor (cesta relativně ke složce `mobile`). Nesmí obsahovat `Color(0x`; z výskytů `Colors.<jméno>` (předpona `\b`, takže `SemanticColors.x` se nepočítá) vyřadí `transparent`. Kromě `white` nesmí zůstat žádné jméno a počet `Colors.white` nesmí překročit povolený počet souboru (bílý text nebo ikona na plné barevné ploše). Komentáře se zde nevyřazují. Registruje se v cyklu přes mapu `prevedene`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f3f31585c7ed7296"></a>
### `main.@test:2`

**ID:** `SYMBOL-f3f31585c7ed7296` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5_barvy_z_tematu_2026_11_10_test.dart:104–111`

```dart
test('P5 SemanticColors: významové barvy Garminu mají PŮVODNÍ hodnoty', () {
```

**Účel:** Hlídá původní hodnoty významových barev Garminu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj `lib/core/theme/semantic_colors.dart` obsahuje pět zápisů `Color(0xFF…)` (zelená, žlutá, jantarová, červená a šedá) beze změny.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-22583f458d1d2aff"></a>
### `main.@test:3`

**ID:** `SYMBOL-22583f458d1d2aff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5_barvy_z_tematu_2026_11_10_test.dart:117–123`

```dart
test('RUN9d světlý režim: nové hodnoty textu u 3 míst z RUN9c', () {
```

**Účel:** Hlídá tmavší barvy textu ve světlém režimu na třech místech z 10. 11. 2026.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `GbColors.light.warn`, `good` a `text` mají pevné hodnoty: varování při načítání pera, ideální hodnoty v nápovědě a text zvolené záložky karty dávky ve světlém režimu berou tyto barvy (kontrast řeší test `p5d`). Tmavý režim a hodnoty `SemanticColors` se nemění.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-05ad67ead0d533e2"></a>
### `main.@test:4`

**ID:** `SYMBOL-05ad67ead0d533e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5_barvy_z_tematu_2026_11_10_test.dart:126–218`

```dart
test('P5-B SemanticColors: významové barvy mají PŮVODNÍ hodnoty', () {
```

**Účel:** Hlídá, že nové významové tokeny převedených obrazovek mají přesně dřívější hodnotu zapsanou natvrdo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Mapa 66 tokenů `SemanticColors` (pera a náplně, trendy a tlak, katalog jídel, snackbar, pozastavení a běh alarmů na obrazovkách souhlasu, e-mail, darování, ChatGPT, obnova, navigace a FAB, ideální hodnoty, kamera, průvodce, náhled pásem, chyba startu, ladění) a dvojic s původním literálem `Colors.*` nebo `Color(0x…)`. Každá dvojice musí mít stejné `toARGB32()`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/theme/p5a_citlive_obrazovky_2026_11_10_test.dart`

Soubor má 207 řádků (SHA-256 obsahu v LF `2a44257ec0619704b6b53e77d5cb9b599d3ed62f5830376d6c48d0758ca4df58`). Přidal ho commit `481c51fa1` (10. 11. 2026). Vznikl spolu s převodem citlivých obrazovek. Mapa `prevedene` má 13 souborů, mapa `_puvodniHodnoty` 62 tokenů s původním zápisem a ARGB. Regulární výrazy jako u strážce převedených obrazovek. Definic: 5. Testy celkem: 14 případů.

**Platnost:** Testový kód repozitáře od `481c51fa1` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.45.0+59, které se přeskočilo, takže u majitele je od 1.46.0+60 (`2aef011b2`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-11b9acc67d08c342"></a>
### `_Puvodni`

**ID:** `SYMBOL-11b9acc67d08c342` · **Druh:** třída · **Zdroj:** `mobile/test/core/theme/p5a_citlive_obrazovky_2026_11_10_test.dart:48–54`

```dart
class _Puvodni {
```

**Účel:** Záznam původní hodnoty významového tokenu.

**Vstupy:** Pole `barva`, `zapis` (text zápisu v `semantic_colors.dart`), `argb`, `odstiny` (mapa odstín → ARGB, výchozí prázdná).

**Výstup:** Neměnná třída.

**Postup:** Jen drží data.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Mapa `_puvodniHodnoty`, test hodnot.

**Čas a souběh:** Neměnná.

<a id="symbol-fc72a0ccabdd2360"></a>
### `_Puvodni.new`

**ID:** `SYMBOL-fc72a0ccabdd2360` · **Druh:** konstruktor · **Zdroj:** `mobile/test/core/theme/p5a_citlive_obrazovky_2026_11_10_test.dart:49–49`

```dart
const _Puvodni(this.barva, this.zapis, this.argb, [this.odstiny = const {}]);
```

**Účel:** Konstantní konstruktor záznamu.

**Vstupy:** `barva`, `zapis`, `argb`, volitelně `odstiny`.

**Výstup:** Instance.

**Postup:** Přiřadí pole.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Mapa `_puvodniHodnoty`.

**Čas a souběh:** Synchronní.

<a id="symbol-3028a39bad034a43"></a>
### `main`

**ID:** `SYMBOL-3028a39bad034a43` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/p5a_citlive_obrazovky_2026_11_10_test.dart:152–207`

```dart
void main() {
```

**Účel:** Registrační kořen strážce citlivých obrazovek (návrh dávky, hypo, alarmy, aktivní inzulín, export): převod barev bez změny jejich významových hodnot.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 14 případů.

**Postup:** Pro každou položku mapy `prevedene` zaregistruje kontrolu souboru a pak test původních hodnot. Úvodní komentář uvádí, že jde jen o vzhled, ne o změnu počítání.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-60e04e1784deba6d"></a>
### `main.@test:1`

**ID:** `SYMBOL-60e04e1784deba6d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5a_citlive_obrazovky_2026_11_10_test.dart:154–183`

```dart
test('P5-A ${e.key}: žádné barvy natvrdo', () {
```

**Účel:** Hlídá, že citlivý soubor nemá barvy natvrdo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jako u strážce převedených obrazovek, jen nejdřív z každého řádku odřízne vše od `//` (komentáře se nepočítají; karta dávky v nich popisuje dřívější odstín šedé). Nesmí zůstat `Color(0x`, jiné jméno `Colors.*` než `white` a `transparent` ani víc `Colors.white`, než soubor smí. Registruje se v cyklu přes mapu `prevedene`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-bae16f63f7189301"></a>
### `main.@test:2`

**ID:** `SYMBOL-bae16f63f7189301` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5a_citlive_obrazovky_2026_11_10_test.dart:186–206`

```dart
test('P5-A SemanticColors: významové barvy mají PŮVODNÍ hodnoty', () {
```

**Účel:** Hlídá, že významové barvy citlivých obrazovek mají přesně původní hodnoty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj `semantic_colors.dart` obsahuje značku oddílu `// ── RUN9c P5-A ──`; tři dříve zavedené tokeny mají své ARGB. Pro 62 záznamů mapy `_puvodniHodnoty` (hypo, alarmy a připomínky, stav oprávnění k notifikacím, přesné budíky, varování k aktivnímu inzulínu, karta dávky, potravina a makroživiny, export a odkazy) zdroj obsahuje přesný zápis `static const <jméno> = <zápis>;`, barva má původní ARGB a použité odstíny `shadeN` mají původní ARGB. Hodnoty test opisuje z gitu před převodem; nic nehodnotí.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart`

Soubor má 156 řádků (SHA-256 obsahu v LF `a9a54c56c0be765d25bc33bf3484b767318e8156cc0d470e9b9baffe5f74ab86`). Přidal ho commit `d70363a66` (10. 11. 2026). Vznikl spolu s tmavšími barvami textu ve světlém režimu na třech místech: varování při načítání pera, ideální hodnoty v nápovědě a zvolená záložka zdroje na kartě dávky. Definic: 17. Testy celkem: 26 případů.

**Platnost:** Testový kód repozitáře od `d70363a66` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.45.0+59, které se přeskočilo, takže u majitele je od 1.46.0+60 (`2aef011b2`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-d8ddf130e5574702"></a>
### `_k`

**ID:** `SYMBOL-d8ddf130e5574702` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:29–35`

```dart
double _k(Color a, Color b) {
```

**Účel:** Spočítá kontrastní poměr dvou neprůhledných barev.

**Vstupy:** `a`, `b` (`Color`).

**Výstup:** `double`.

**Postup:** Kontrastní poměr podle WCAG 2.x: (L₁ + 0,05) / (L₂ + 0,05), kde L₁ je relativní jas světlejší a L₂ tmavší barvy (`computeLuminance`). Průhlednost neřeší; volající podklad skládá sám.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy kontrastu.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-529de86394e9600b"></a>
### `_src`

**ID:** `SYMBOL-529de86394e9600b` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:37–37`

```dart
String _src(String cesta) => File(cesta).readAsStringSync();
```

**Účel:** Přečte soubor aplikace jako text.

**Vstupy:** `cesta`.

**Výstup:** `String`.

**Postup:** `File(cesta).readAsStringSync()`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí výjimku.

**Volající a návaznosti:** Zdrojové kontroly.

**Čas a souběh:** Synchronní.

<a id="symbol-ec61444db5bf76ed"></a>
### `main`

**ID:** `SYMBOL-ec61444db5bf76ed` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:39–156`

```dart
void main() {
```

**Účel:** Registrační kořen testů kontrastu ve světlém režimu u tří míst upravených 10. 11. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny a 1 test; celkem 26 případů.

**Postup:** Připraví světlou a tmavou sadu a mapu čtyř světlých ploch (`surface`, `surface2`, `surface3`, `bg`). Zaregistruje tři skupiny (načítání pera, nápověda s ideálními hodnotami, záložka karty dávky) a test tmavého režimu. Úvodní komentář uvádí cíl 4,5 : 1 pro text a že barvy alarmů, zón glykémie ani výpočet dávky se nemění.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b4c520723a564751"></a>
### `main.@group:1`

**ID:** `SYMBOL-b4c520723a564751` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:49–80`

```dart
group('1. načítání pera (žlutá #FBBF24)', () {
```

**Účel:** Skupina „načítání pera“: jantarové varování při načítání pera.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 7 případů.

**Postup:** Zaregistruje důvod úpravy, kontrast na každé ploše, odstín a zdrojovou kontrolu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1f7cc4322ac4524d"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-1f7cc4322ac4524d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:50–54`

```dart
test('původní žlutá na světlé ploše < 4,5 : 1 (důvod opravy)', () {
```

**Účel:** Dokládá důvod úpravy: původní žlutá na světlé ploše nedosáhne 4,5 : 1.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na nádech varování složený na `surface` dá `penSkenVarovani` poměr pod 4,5.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-514b010897397c14"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-514b010897397c14` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:57–61`

```dart
test('světlý: gb.warn na podkladu varování (${p.key}) ≥ 4,5 : 1', () {
```

**Účel:** Hlídá kontrast `gb.warn` na podkladu varování.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro každou ze čtyř světlých ploch složí nádech varování a ověří `light.warn` alespoň 4,5 : 1. Registruje se v cyklu (4 případy).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4c7bf3144d7c5363"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-4c7bf3144d7c5363` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:64–67`

```dart
test('odstín zůstává jantarový (HSV 25–50°)', () {
```

**Účel:** Hlídá, že nová barva zůstala jantarová.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odstín HSV `light.warn` je v rozmezí 25–50°.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c584fad09696e3ff"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-c584fad09696e3ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:69–79`

```dart
test('zdroj: světlý gb.warn, tmavý původní token', () {
```

**Účel:** Hlídá zapojení ve zdroji načítání pera.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/presentation/utils/pen_scan_helper.dart` obsahuje `context.gb.isDark ? SemanticColors.penSkenVarovani : context.gb.warn` a nikde nebere text přímo `color: SemanticColors.penSkenVarovani`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3786de93d2de04b8"></a>
### `main.@group:2`

**ID:** `SYMBOL-3786de93d2de04b8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:82–119`

```dart
group('2. dialog „ideální hodnoty" (#81C784 / #4CAF50)', () {
```

**Účel:** Skupina „nápověda s ideálními hodnotami“: zelené texty v dialogu tlačítka nápovědy.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 7 případů.

**Postup:** Zaregistruje důvod úpravy, kontrast na každé ploše, odstín a zdrojovou kontrolu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f7ebd6cd46a62cdd"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-f7ebd6cd46a62cdd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:83–89`

```dart
test('původní zelené na bílé < 4,5 : 1 (důvod opravy)', () {
```

**Účel:** Dokládá důvod úpravy: původní zelené na bílé nedosáhnou 4,5 : 1.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na nádech `idealniHodnoty` s průhledností 0,08 složený na `surface` mají `idealniHodnotyText` i `idealniHodnoty` poměr pod 4,5.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b909c32973763d0b"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-b909c32973763d0b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:92–96`

```dart
test('světlý: gb.good v rámečku (${p.key}) ≥ 4,5 : 1', () {
```

**Účel:** Hlídá kontrast `gb.good` v rámečku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro každou ze čtyř světlých ploch ověří `light.good` na nádechu alespoň 4,5 : 1 (4 případy).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2e6b997e3f473e34"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-2e6b997e3f473e34` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:99–102`

```dart
test('odstín zůstává zelený (HSV 90–160°)', () {
```

**Účel:** Hlídá, že nová barva zůstala zelená.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odstín HSV `light.good` je v rozmezí 90–160°.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0370f217ac8db278"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-0370f217ac8db278` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:104–118`

```dart
test('zdroj: titulek i text ve světlém gb.good, v tmavém původní', () {
```

**Účel:** Hlídá zapojení ve zdroji tlačítka nápovědy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/presentation/widgets/info_button.dart` regulárním výrazem obsahuje pro titulek i text volbu `ctx.gb.isDark ? SemanticColors.… : ctx.gb.good`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4cf93e08d99eecee"></a>
### `main.@group:3`

**ID:** `SYMBOL-4cf93e08d99eecee` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:121–146`

```dart
group('3. záložka „Z historie / Z gramů" (karta dávky)', () {
```

**Účel:** Skupina „záložka Z historie / Z gramů“ na kartě dávky.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 11 případů.

**Postup:** Pro každou předvolbu akcentu vezme plochu karty (`primaryContainer` světlého tématu) a pro dvě záložky (oranžová a modrá) složí jejich barvu s průhledností 0,35. Pro každou kombinaci zaregistruje test a nakonec zdrojovou kontrolu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c1d97e81542f886d"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-c1d97e81542f886d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:132–135`

```dart
test('světlý ${preset.id}: ${z.key} — bílá < 4,5, gb.text ≥ 4,5', () {
```

**Účel:** Hlídá písmo zvolené záložky ve světlém režimu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bílá na ploše záložky nedosáhne 4,5 : 1, `light.text` ano. Registruje se v cyklu přes pět předvoleb a dvě záložky (10 případů). Mění se jen barva textu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c7665b47351dc519"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-c7665b47351dc519` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:139–145`

```dart
test('zdroj: zvolená záložka ve světlém gb.text, v tmavém bílá', () {
```

**Účel:** Hlídá zapojení ve zdroji karty dávky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/presentation/widgets/meal_insight_card.dart` obsahuje `context.gb.isDark ? Colors.white : context.gb.text`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-004c07799fbde759"></a>
### `main.@test:1`

**ID:** `SYMBOL-004c07799fbde759` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/p5d_kontrast_svetly_rezim_2026_11_10_test.dart:148–155`

```dart
test('tmavý režim beze změny: původní hodnoty tokenů', () {
```

**Účel:** Hlídá, že tmavý režim má původní hodnoty tokenů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `penSkenVarovani`, `idealniHodnotyText`, `idealniHodnoty` a barvy obou záložek mají původní hodnoty a tmavá sada je tmavá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.
