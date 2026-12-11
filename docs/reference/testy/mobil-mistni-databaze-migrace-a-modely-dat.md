# Testy mobilu: místní databáze, migrace a modely dat

[Reference](../README.md) · [Místní databáze](../mobile/mistni-databaze.md) · [Databázová karanténa](../mobile/databazova-karantena.md) · [Databázový klíč](../mobile/databazovy-klic.md) · [Klient zdrojů dat](../mobile/zdroje-klient.md) · [Pozdní vzestup](../mobile/pozdni-vzestup-model-klient.md) · [Obnovení souhlasů](../mobile/souhlasy-obnoveni.md)

Třináct testových modulů hlídá místní databázi a modely dat. Migrace schématu (12 → 13, 13 → 14 a 14 → 15) nesmějí ztratit data ani zařadit staré záznamy k odeslání a nové sloupce mají být prázdné, ne nulové. Nečitelná šifrovaná databáze se nesmaže, ale odloží, ztráta klíče se pozná a odložený soubor se smaže až po doložené třicetidenní lhůtě nebo na výslovnou žádost. Modely odpovědí serveru (statistiky CGM, zdroje dat, opožděné vstřebávání, denní hodnoty nositelných zařízení, verze souhlasu po účelech) snesou starší server bez nových polí a chybějící hodnotu nevydávají za nulu. Další moduly hlídají výchozí interval darování dat a frontu synchronizace na obrazovce. Testy statistik glykémie a druhé dávky jen popisují převzetí polí a texty; výpočty nehodnotí.

Stránka popisuje 208 definic: pomocné třídy a funkce, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty a proměnné souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/data/b8_vychozi_interval_darovani_2026_11_05_test.dart`

Soubor má 42 řádků (SHA-256 obsahu v LF `61291d86e84bb3d3f004cf72e1625a3c5e093fcc5de91fa5b610ee333758a4a9`). Přidal ho commit `03cdca37c` (5. 11. 2026). Vznikl spolu se změnou výchozího intervalu darování dat na 1 den. Definic: 5. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `03cdca37c` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-191a8448a4ea0579"></a>
### `main`

**ID:** `SYMBOL-191a8448a4ea0579` · **Druh:** funkce · **Zdroj:** `mobile/test/data/b8_vychozi_interval_darovani_2026_11_05_test.dart:15–42`

```dart
void main() {
```

**Účel:** Registrační kořen testů výchozího intervalu darování dat (5. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy. Úvodní komentář uvádí, že výchozí interval je nově 1 den jako na serveru (dřív 7); povolené volby 1, 7 a 30 dní se nemění a uložený interval stávajícího dárce se nepřepisuje.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a4a018fbfa9492b6"></a>
### `main.@test:1`

**ID:** `SYMBOL-a4a018fbfa9492b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/b8_vychozi_interval_darovani_2026_11_05_test.dart:16–19`

```dart
test('výchozí interval = 1 den (jako server)_2026_11_05', () {
```

**Účel:** Hlídá výchozí interval 1 den.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `kDonationDefaultInterval` je 1 a průvodce (`kDonationWizardInterval`) používá stejnou hodnotu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7d3356a7b6bff82e"></a>
### `main.@test:2`

**ID:** `SYMBOL-7d3356a7b6bff82e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/b8_vychozi_interval_darovani_2026_11_05_test.dart:21–23`

```dart
test('povolené volby zůstávají 1 / 7 / 30_2026_11_05', () {
```

**Účel:** Hlídá povolené volby intervalu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `kDonationIntervals` je `[1, 7, 30]`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-65e50e868b6a0b9b"></a>
### `main.@test:3`

**ID:** `SYMBOL-65e50e868b6a0b9b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/b8_vychozi_interval_darovani_2026_11_05_test.dart:25–34`

```dart
test('server interval neuvedl ⇒ 1 den; uložený 7 / 30 zůstává_2026_11_05', () {
```

**Účel:** Hlídá výchozí interval ve stavu darování.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Stav bez intervalu ze serveru má `vychoziInterval` 1; uložený interval 1, 7 nebo 30 se převezme beze změny (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-039754a710ba452e"></a>
### `main.@test:4`

**ID:** `SYMBOL-039754a710ba452e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/b8_vychozi_interval_darovani_2026_11_05_test.dart:36–41`

```dart
test('průvodce předvybírá výchozí interval (1 den)_2026_11_05', () {
```

**Účel:** Hlídá, že průvodce darováním předvybírá výchozí interval.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/presentation/pages/darovani/darovani_pruvodce_page.dart` obsahuje `int _interval = kDonationDefaultInterval;`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/local/app_database_test.dart`

Soubor má 288 řádků (SHA-256 obsahu v LF `0df35d49a002a7d4389c06f518b476743885e95773da13ec5bb97fc12b361e93`). Přidal ho commit `adeb48bef` (24. 3. 2026). Od vzniku se nezměnil. Definic: 21. Testy celkem: 14 případů.

**Platnost:** Testový kód repozitáře od `adeb48bef` (24. 3. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-e7f2bf43dc72608b"></a>
### `main`

**ID:** `SYMBOL-e7f2bf43dc72608b` · **Druh:** funkce · **Zdroj:** `mobile/test/data/local/app_database_test.dart:9–288`

```dart
void main() {
```

**Účel:** Registrační kořen základních testů místní databáze a repozitářů jídel (březen 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 skupin; celkem 14 případů.

**Postup:** `setUp` otevře paměťovou databázi `AppDatabase.forTesting`, `tearDown` ji zavře. Zaregistruje šest skupin: kategorie jídel, jídla, záznamy jídel, frontu synchronizace, repozitář katalogu a repozitář záznamů jídel.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7f5caa0d14a7578d"></a>
### `main.@group:1`

**ID:** `SYMBOL-7f5caa0d14a7578d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:20–60`

```dart
group('MealCategoryDao', () {
```

**Účel:** Skupina `MealCategoryDao`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-46d3278d0a7ec30b"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-46d3278d0a7ec30b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:21–37`

```dart
test('insertCategory and getAll', () async {
```

**Účel:** Hlídá vložení a načtení kategorie.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `insertCategory` vrátí `getAll` jednu kategorii se stejným jménem.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e0a068edc612b885"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-e0a068edc612b885` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:39–59`

```dart
test('watchAll emits updates', () async {
```

**Účel:** Hlídá, že `watchAll` ohlásí změnu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První událost proudu je prázdná, po vložení kategorie má další událost jednu položku.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0c4f0d485acaf15c"></a>
### `main.@group:2`

**ID:** `SYMBOL-0c4f0d485acaf15c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:62–121`

```dart
group('MealDao', () {
```

**Účel:** Skupina `MealDao`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-dae7eb0bddd48b5e"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-dae7eb0bddd48b5e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:63–75`

```dart
test('insertMeal and getAll', () async {
```

**Účel:** Hlídá vložení a načtení jídla.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `insertMeal` vrátí `getAll` jedno jídlo se stejným jménem.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6e1a8ecfe36c074c"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-6e1a8ecfe36c074c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:77–98`

```dart
test('watchFavorites returns only favorites', () async {
```

**Účel:** Hlídá, že `watchFavorites` vrací jen oblíbená jídla.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze dvou jídel vrátí jen to s `isFavorite`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-fd55e8793e9dd17b"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-fd55e8793e9dd17b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:100–120`

```dart
test('inactive meals are excluded from getAll', () async {
```

**Účel:** Hlídá vyřazení neaktivních jídel z `getAll`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jídlo s `isActive: false` se nevrátí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-50a97e6a31d2d1cb"></a>
### `main.@group:3`

**ID:** `SYMBOL-50a97e6a31d2d1cb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:123–202`

```dart
group('MealEventDao', () {
```

**Účel:** Skupina `MealEventDao`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f6f03eb6c743318b"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-f6f03eb6c743318b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:124–143`

```dart
test('insertEvent and getRecent', () async {
```

**Účel:** Hlídá vložení záznamu jídla a výchozí stav synchronizace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `getRecent` vrátí jeden záznam se stavem `pending`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5c86b22cb6973efc"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-5c86b22cb6973efc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:145–177`

```dart
test('deleted events excluded from watchRecent', () async {
```

**Účel:** Hlídá vyřazení smazaných záznamů z `watchRecent`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze dvou záznamů vrátí jen ten bez `isDeleted`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6e3ff49e99295421"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-6e3ff49e99295421` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:179–201`

```dart
test('markSynced updates syncStatus and serverId', () async {
```

**Účel:** Hlídá `markSynced`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam má po označení stav `synced` a serverové id 42.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5f2b9fc8a28ce636"></a>
### `main.@group:4`

**ID:** `SYMBOL-5f2b9fc8a28ce636` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:204–242`

```dart
group('SyncQueueDao', () {
```

**Účel:** Skupina `SyncQueueDao`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3c4db77b74f0b614"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-3c4db77b74f0b614` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:205–216`

```dart
test('enqueue and getPending', () async {
```

**Účel:** Hlídá zařazení do fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `getPending` vrátí jednu položku s druhem, operací a nula pokusy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-bfeb895c98af6307"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-bfeb895c98af6307` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:218–227`

```dart
test('deleteById removes entry', () async {
```

**Účel:** Hlídá smazání položky podle id.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `deleteById` je fronta prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c6db13eded250ed7"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-c6db13eded250ed7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:229–241`

```dart
test('deleteByEntity removes matching entries', () async {
```

**Účel:** Hlídá smazání položek podle záznamu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `deleteByEntity` je fronta prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ee014e032f30eb8a"></a>
### `main.@group:5`

**ID:** `SYMBOL-ee014e032f30eb8a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:244–264`

```dart
group('MealRepositoryImpl', () {
```

**Účel:** Skupina `MealRepositoryImpl`: výchozí katalog.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-30423e4a713b416a"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-30423e4a713b416a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:245–254`

```dart
test('seedIfEmpty populates categories and meals', () async {
```

**Účel:** Hlídá naplnění prázdné databáze výchozím katalogem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `seedIfEmpty` odpovídá počet kategorií a jídel `SeedData.categories` a `SeedData.meals`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-69f7d2a7cb194244"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-69f7d2a7cb194244` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:256–263`

```dart
test('seedIfEmpty is idempotent', () async {
```

**Účel:** Hlídá, že druhé naplnění nic nezdvojí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po dvou voláních `seedIfEmpty` je kategorií stejně jako v `SeedData.categories`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e85ccc9350fb8eb6"></a>
### `main.@group:6`

**ID:** `SYMBOL-e85ccc9350fb8eb6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:266–287`

```dart
group('MealEventRepositoryImpl', () {
```

**Účel:** Skupina `MealEventRepositoryImpl`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-dea9d19905cdfa56"></a>
### `main.@group:6.@test:1`

**ID:** `SYMBOL-dea9d19905cdfa56` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/app_database_test.dart:267–286`

```dart
test('addMealEvent inserts event and sync queue entry', () async {
```

**Účel:** Hlídá, že přidání záznamu jídla založí i položku fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `addMealEvent` je jeden záznam a jedna čekající položka fronty se stejným místním UUID.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/local/karantena_lhuta_test.dart`

Soubor má 402 řádků (SHA-256 obsahu v LF `db097fdd5182d90de5c89cc9a41c703249f2498a56e039e47e34d47f99298e41`). Přidal ho commit `d1725a357` (23. 9. 2026). Vznikl spolu s úklidem odložené nečitelné databáze po lhůtě (`KarantenaDb`). Proměnná `_ted` je pevný čas testu. Definic: 29. Testy celkem: 22 případů.

**Platnost:** Testový kód repozitáře od `d1725a357` (23. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-9ec1b3a678ddef65"></a>
### `_karantenaStara`

**ID:** `SYMBOL-9ec1b3a678ddef65` · **Druh:** funkce · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:37–40`

```dart
String _karantenaStara(int dnu) {
```

**Účel:** Sestaví cestu k odložené nečitelné databázi s razítkem daného stáří.

**Vstupy:** `dnu` (stáří ve dnech vůči pevnému `_ted`; záporné = budoucnost).

**Výstup:** `String` cesty `…necitelna-<ms>.bak`.

**Postup:** Razítko je `_ted` minus `dnu` dní v milisekundách.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy pravidla.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-1d906f724ab0b94c"></a>
### `_msPred`

**ID:** `SYMBOL-1d906f724ab0b94c` · **Druh:** funkce · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:42–43`

```dart
int _msPred(int dnu) =>
```

**Účel:** Vrátí čas v milisekundách daný počet dní před pevným `_ted`.

**Vstupy:** `dnu`.

**Výstup:** `int`.

**Postup:** `_ted` minus `dnu` dní.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-8f94b3e22f0168cf"></a>
### `main`

**ID:** `SYMBOL-8f94b3e22f0168cf` · **Druh:** funkce · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:45–402`

```dart
void main() {
```

**Účel:** Registrační kořen testů třicetidenní lhůty odložené nečitelné databáze a toho, kdy se mazat nesmí (23. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 22 případů.

**Postup:** Inicializuje testovací vazbu; `setUp` vyprázdní náhradní `SharedPreferences`. Proměnná souboru `_ted` je pevný „teď“ (test se neptá systémových hodin). Zaregistruje čtyři skupiny: pravidlo „nemazat při nejistotě“, délku lhůty, úklid skutečných souborů na disku a napojení v aplikaci. Úvodní komentář uvádí, že odložený soubor je poslední kopie dat, ke které se ztratil klíč; mazat se smí jen po doloženém stáří a doložit ho umí jen razítko ve jméně souboru.

**Vedlejší účinky:** Registrace; `setUp` mění náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4520d43d5120ec63"></a>
### `main.@group:1`

**ID:** `SYMBOL-4520d43d5120ec63` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:52–135`

```dart
group('🔴 ⛔ NEMAZAT: každá nejistota končí „nechat"', () {
```

**Účel:** Skupina „nemazat: každá nejistota končí nechat“ nad `KarantenaDb.vyhodnot`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1e3f053e52b6e308"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-1e3f053e52b6e308` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:53–71`

```dart
test('⛔ cizí soubor se karantény vůbec netýká', () {
```

**Účel:** Hlídá, že cizí soubory se karantény netýkají.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Živá databáze, její `-wal`, postranní soubor karantény a jiný soubor dostanou verdikt `neniKarantena` (postranní soubor se maže jen s hlavním).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3f6f0455b201e9c1"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-3f6f0455b201e9c1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:73–84`

```dart
test('⛔ nečitelné razítko ⇒ stáří NEZNÁME ⇒ nechat', () {
```

**Účel:** Hlídá nečitelné razítko.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Číslo mimo rozsah dá `razitkoNecitelne`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1b7b521a84046e74"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-1b7b521a84046e74` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:86–97`

```dart
test('🪤 razítko Z BUDOUCNOSTI ⇒ hodiny lžou ⇒ nechat', () {
```

**Účel:** Hlídá razítko z budoucnosti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Razítko o tři dny dopředu dá `hodinyNesedi`; posunuté hodiny nesmějí smazat čerstvou karanténu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-bd608e1495315156"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-bd608e1495315156` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:99–109`

```dart
test('🪤 razítko z pravěku ⇒ hodiny lžou ⇒ nechat', () {
```

**Účel:** Hlídá nesmyslně staré razítko.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Razítko z roku 1970 dá `hodinyNesedi`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-315864759e836020"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-315864759e836020` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:111–120`

```dart
test('⛔ čas změny se nezjistil ⇒ chybí druhý podpis ⇒ nechat', () {
```

**Účel:** Hlídá chybějící čas změny souboru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez času změny dá `zmenaNezjistena`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cf69eab04702dfd0"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-cf69eab04702dfd0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:122–134`

```dart
test('🪤 nedávno zapsaný soubor ⇒ OBNOVA ZE ZÁLOHY ⇒ nechat', () {
```

**Účel:** Hlídá nedávno zapsaný soubor se starým razítkem (obnova telefonu ze zálohy).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dá `souborJeCerstvy`; právě po obnově ze zálohy se může klíč vrátit.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3d17cf6b4e3d6025"></a>
### `main.@group:2`

**ID:** `SYMBOL-3d17cf6b4e3d6025` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:137–179`

```dart
group('⏱️ lhůta: 30 dní, ⛔ ani o den dřív', () {
```

**Účel:** Skupina lhůty 30 dní.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-167c29f92311abee"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-167c29f92311abee` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:138–147`

```dart
test('29 dní ⇒ ⛔ nechat', () {
```

**Účel:** Hlídá 29 dní.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Verdikt `lhutaNeuplynula`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ec514b8f090244de"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-ec514b8f090244de` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:149–163`

```dart
test('🪤 o milisekundu dřív ⇒ ⛔ pořád nechat', () {
```

**Účel:** Hlídá hranici lhůty o milisekundu dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Razítko o 1 ms mladší než `lhutaVychozi` dá `lhutaNeuplynula`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6d1e106807412a74"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-6d1e106807412a74` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:165–174`

```dart
test('✅ 31 dní + starý zápis ⇒ smazat', () {
```

**Účel:** Hlídá smazání po lhůtě.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Razítko 31 dní a starý zápis dají `smazat`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7776fec9c719d2ca"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-7776fec9c719d2ca` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:176–178`

```dart
test('⚠️ lhůta je 30 dní — rozhodnutí majitele 16. 9. 2026', () {
```

**Účel:** Hlídá délku lhůty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `KarantenaDb.lhutaVychozi` je 30 dní (rozhodnutí majitele z 16. 9. 2026).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d4945173e636b426"></a>
### `main.@group:3`

**ID:** `SYMBOL-d4945173e636b426` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:183–342`

```dart
group('🗄️ úklid na disku', () {
```

**Účel:** Skupina úklidu skutečných souborů na disku.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 8 testů; celkem 8 případů.

**Postup:** `setUp` založí dočasnou složku a `tearDown` ji smaže. Lokální funkce `polozKarantenu` vytvoří odložený soubor s razítkem daného stáří i soubory `-wal` a `-shm` a nastaví jim čas změny. Zaregistruje osm testů.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` zakládají a mažou dočasnou složku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ecfb05594fa6f956"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-ecfb05594fa6f956` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:208–240`

```dart
test('🔴 smaže SE jen ta po lhůtě — i s `-wal` a `-shm`', () async {
```

**Účel:** Hlídá, že úklid smaže jen karanténu po lhůtě i s postranními soubory.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze 45 a 3 dny staré karantény a živé databáze vedle smaže `uklidPoLhute` jen tu starou (všechny tři soubory); čerstvá i živá databáze zůstanou.

**Vedlejší účinky:** Soubory v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f2548f3863d2ff44"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-f2548f3863d2ff44` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:242–257`

```dart
test('🪤 stará podle jména, ale ČERSTVĚ zapsaná ⇒ ⛔ NEMAZAT', () async {
```

**Účel:** Hlídá, že soubor starý podle jména, ale čerstvě zapsaný se nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Smazáno 0 a soubor zůstane.

**Vedlejší účinky:** Soubory v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-dcf9d0747a19875c"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-dcf9d0747a19875c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:259–271`

```dart
test('⭐ po smazání zůstane STOPA v historii', () async {
```

**Účel:** Hlídá stopu v historii po smazání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po smazání 60 dní staré karantény je v `NotificationCenter` záznam typu `KarantenaDb.typStopy`.

**Vedlejší účinky:** Soubory v dočasné složce; zápis historie do náhradního úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a813253dd18a7075"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-a813253dd18a7075` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:273–284`

```dart
test('⛔ když se nic nesmazalo, ⛔ žádná stopa se nevyrábí', () async {
```

**Účel:** Hlídá, že bez smazání žádná stopa nevznikne.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S jen čerstvou karanténou je historie bez záznamu `typStopy`.

**Vedlejší účinky:** Soubory v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c3c81ece2e985549"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-c3c81ece2e985549` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:286–290`

```dart
test('📊 velikost sčítá hlavní soubor I postranní', () async {
```

**Účel:** Hlídá velikost karantény včetně postranních souborů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `velikostBajtu` sečte hlavní soubor a oba postranní.

**Vedlejší účinky:** Soubory v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d94b4528881a63ed"></a>
### `main.@group:3.@test:6`

**ID:** `SYMBOL-d94b4528881a63ed` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:292–295`

```dart
test('📊 bez karantény je velikost 0 (⇒ na obrazovce se nic neukáže)', () async {
```

**Účel:** Hlídá nulovou velikost bez karantény.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdná složka dá 0 (na obrazovce se nic neukáže).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-db0b98b777bad808"></a>
### `main.@group:3.@test:7`

**ID:** `SYMBOL-db0b98b777bad808` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:297–312`

```dart
test('🗑️ na VÝSLOVNOU žádost se smaže i ta před lhůtou', () async {
```

**Účel:** Hlídá smazání na výslovnou žádost uživatele i před lhůtou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `smazNaZadostUzivatele` smaže den starou karanténu.

**Vedlejší účinky:** Soubory v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-93cc297bb2f15e77"></a>
### `main.@group:3.@test:8`

**ID:** `SYMBOL-93cc297bb2f15e77` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:314–341`

```dart
test('⭐ záznam v prefs se zahodí AŽ když soubor opravdu zmizel', () async {
```

**Účel:** Hlídá, že záznam karantény v úložišti se zahodí až po skutečném smazání souboru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Když záznam ukazuje na čerstvou karanténu, po úklidu zůstane; když ukazuje na smazanou, cesta i čas se odeberou.

**Vedlejší účinky:** Soubory v dočasné složce a náhradní `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b039a25a8fe3cdc6"></a>
### `main.@group:4`

**ID:** `SYMBOL-b039a25a8fe3cdc6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:346–401`

```dart
group('🪤 kdo karanténu maže a kdo ⛔ NE', () {
```

**Účel:** Skupina „kdo karanténu maže a kdo ne“ (kontroly zdrojů aplikace).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Lokální funkce `zdroj` přečte soubor aplikace jako text. Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0218a160c8855637"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-0218a160c8855637` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:349–355`

```dart
test('✅ start aplikace spouští úklid po lhůtě', () {
```

**Účel:** Hlídá, že start aplikace spouští úklid po lhůtě.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/main.dart` obsahuje `KarantenaDb.uklidPoLhute(`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5d448a2be98781f1"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-5d448a2be98781f1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:357–364`

```dart
test('✅ smazání účtu karanténu uklidí', () {
```

**Účel:** Hlídá, že smazání účtu karanténu uklidí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/data/repositories/auth_repository_impl.dart` obsahuje `KarantenaDb.smazNaZadostUzivatele(`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-710862ff750b4af0"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-710862ff750b4af0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:366–385`

```dart
test('🔴🔴 PŘEPNUTÍ ÚČTU karanténu ⛔ NEMAŽE (ani soubor, ani klíče)', () {
```

**Účel:** Hlídá, že přepnutí účtu karanténu nemaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `account_switch_cleanup.dart` neobsahuje `KarantenaDb`; klíče karantény jsou mezi klíči zařízení (`prefsZarizeni`), ne mezi osobními. Komentář uvádí, že zastaralý zápis v backlogu tvrdil opak.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-baee71f5f8dc9934"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-baee71f5f8dc9934` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/karantena_lhuta_test.dart:387–400`

```dart
test('⭐ lhůta se odpočítává z JMÉNA souboru, ⛔ ne z prefs', () {
```

**Účel:** Hlídá, že lhůta se odpočítává ze jména souboru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `karantena_db.dart` obsahuje regulární výraz jména a `KarantenaDb.vzorJmena` rozpozná vzorové jméno odloženého souboru.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/local/makra_migrace_v14_2026_09_29_test.dart`

Soubor má 237 řádků (SHA-256 obsahu v LF `7835d74a08349535a420341c48fdaaed65587b93264881bb82e532afc02d0a64`). Přidal ho commit `c66a8438e` (30. 9. 2026) a naposledy ho změnil `ba073e2e5` (26. 10. 2026). Vznikl spolu se schématem 14; druhý commit změnil očekávanou verzi na 15, když přibyla tabulka karantény neodeslaných záznamů. Konstanta `kSloupceV14` vyjmenuje nové sloupce tří tabulek. Definic: 5. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `c66a8438e` (30. 9. 2026), naposledy změněný v `ba073e2e5` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-7044ed660c9e0428"></a>
### `main`

**ID:** `SYMBOL-7044ed660c9e0428` · **Druh:** funkce · **Zdroj:** `mobile/test/data/local/makra_migrace_v14_2026_09_29_test.dart:43–237`

```dart
void main() {
```

**Účel:** Registrační kořen testů migrace místní databáze ze schématu 13 na 14: makroživiny v katalogu, snímek výživy u záznamu jídla a vláknina v mezipaměti potravin (30. 9. 2026, upraveno 26. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Konstanta souboru `kSloupceV14` vyjmenuje nové sloupce tří tabulek. `setUp` založí dočasnou složku se souborem databáze, `tearDown` ji smaže. Lokální funkce `postavV13` vytvoří aktuální schéma, odebere sloupce verze 14, volitelně vloží data tak, jak je zapisovala verze 13, a nastaví `user_version` 13; `sloupce` přečte jména sloupců tabulky. Zaregistruje čtyři testy. Úvodní komentář uvádí, že nové sloupce mají být `NULL` (nevím), nikdy 0.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` zakládají a mažou dočasnou složku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-872dbbfab107e9c0"></a>
### `main.@test:1`

**ID:** `SYMBOL-872dbbfab107e9c0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/makra_migrace_v14_2026_09_29_test.dart:102–161`

```dart
test('⭐ v13 → v14: data zůstanou, nové sloupce jsou NULL (⛔ ne 0), ' 'sync_status beze změny', () async {
```

**Účel:** Hlídá, že po migraci zůstanou data a nové sloupce jsou prázdné.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po otevření je `user_version` i `schemaVersion` 15 (upgrade z 13 projde až na aktuální verzi) a všechny sloupce verze 14 existují. Katalog, záznamy jídel i mezipaměť potravin mají stejné řádky a hodnoty, známá nula sacharidů zůstává nulou, makroživiny a snímky výživy jsou `null`, stavy synchronizace se nezměnily a fronta je prázdná.

**Vedlejší účinky:** Soubor databáze v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-21a82d232a05d473"></a>
### `main.@test:2`

**ID:** `SYMBOL-21a82d232a05d473` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/makra_migrace_v14_2026_09_29_test.dart:163–208`

```dart
test('po migraci jdou makra i snímek uložit a přečíst (0 ≠ null)', () async {
```

**Účel:** Hlídá, že po migraci jdou makroživiny i snímek výživy zapsat a přečíst.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úprava jídla uloží makroživiny včetně nuly tuku (známá hodnota, ne „nevím“) a sacharidy se nezmění; nový záznam jídla uloží snímek výživy a nevyplněná pole zůstanou `null`.

**Vedlejší účinky:** Soubor databáze v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9d653dba615c80a5"></a>
### `main.@test:3`

**ID:** `SYMBOL-9d653dba615c80a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/makra_migrace_v14_2026_09_29_test.dart:210–227`

```dart
test('⭐ napůl doběhlý upgrade (sloupce v14 už jsou, user_version 13) ⇒ ' 'migrace nespadne a data zůstanou', () async {
```

**Účel:** Hlídá napůl doběhlý upgrade (sloupce už jsou, `user_version` 13).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Migrace nespadne a vložené jídlo zůstane i se svou hodnotou kcal.

**Vedlejší účinky:** Soubor databáze v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-49f34957a1a0bdba"></a>
### `main.@test:4`

**ID:** `SYMBOL-49f34957a1a0bdba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/makra_migrace_v14_2026_09_29_test.dart:229–236`

```dart
test('čistá instalace (onCreate) má sloupce v14', () async {
```

**Účel:** Hlídá, že čistá instalace má sloupce verze 14.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po vytvoření databáze existují všechny sloupce z `kSloupceV14`.

**Vedlejší účinky:** Soubor databáze v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart`

Soubor má 311 řádků (SHA-256 obsahu v LF `2724a5b1b3994be9bfa680982af310673bb97d94047895862607d3f118c1b06b`). Přidal ho commit `79b6ddbaa` (14. 9. 2026) a naposledy ho změnil `8951aeb98` (25. 9. 2026). Vznikl spolu s odložením nečitelné databáze místo smazání a se značkou vytvoření klíče; druhý commit doplnil zápis nového klíče do nového slotu. Konstanta `_platnyKlic` je syntetický klíč. Definic: 16. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `79b6ddbaa` (14. 9. 2026), naposledy změněný v `8951aeb98` (25. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-28a2bc123b8c13d2"></a>
### `_TrezorVPameti`

**ID:** `SYMBOL-28a2bc123b8c13d2` · **Druh:** třída · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:45–93`

```dart
class _TrezorVPameti implements FlutterSecureStorage {
```

**Účel:** Bezpečné úložiště v paměti.

**Vstupy:** Pole `data`.

**Výstup:** Třída implementující `FlutterSecureStorage`.

**Postup:** Čtení, zápis a mazání jednoho klíče nad mapou.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Nepřepsané metody jdou přes `noSuchMethod`.

**Volající a návaznosti:** Skupina rozlišení `null`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-05176132eab6ed59"></a>
### `_TrezorVPameti.read`

**ID:** `SYMBOL-05176132eab6ed59` · **Druh:** metoda · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:49–58`

```dart
Future<String?> read({
```

**Účel:** Přečte hodnotu klíče.

**Vstupy:** Pojmenovaný `key` a volby platforem.

**Výstup:** `Future<String?>`.

**Postup:** Vrátí `data[key]`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `DbEncryptionService`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-9b606d656004cff8"></a>
### `_TrezorVPameti.write`

**ID:** `SYMBOL-9b606d656004cff8` · **Druh:** metoda · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:61–76`

```dart
Future<void> write({
```

**Účel:** Zapíše nebo odebere hodnotu klíče.

**Vstupy:** Pojmenované `key`, `value` a volby platforem.

**Výstup:** `Future<void>`.

**Postup:** `null` klíč odebere, jinak hodnotu uloží.

**Vedlejší účinky:** Změna `data`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `DbEncryptionService`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-66115702b17d105c"></a>
### `_TrezorVPameti.delete`

**ID:** `SYMBOL-66115702b17d105c` · **Druh:** metoda · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:79–89`

```dart
Future<void> delete({
```

**Účel:** Smaže klíč.

**Vstupy:** Pojmenovaný `key` a volby platforem.

**Výstup:** `Future<void>`.

**Postup:** Odebere klíč z `data`.

**Vedlejší účinky:** Změna `data`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `DbEncryptionService`.

**Čas a souběh:** Asynchronní bez čekání.

<a id="symbol-7834466f97a80806"></a>
### `_TrezorVPameti.noSuchMethod`

**ID:** `SYMBOL-7834466f97a80806` · **Druh:** metoda · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:92–92`

```dart
dynamic noSuchMethod(Invocation invocation) => super.noSuchMethod(invocation);
```

**Účel:** Přesměruje nepřepsané metody rozhraní.

**Vstupy:** `invocation`.

**Výstup:** `dynamic`.

**Postup:** Zavolá `super.noSuchMethod`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** `NoSuchMethodError`.

**Volající a návaznosti:** Testovaný kód.

**Čas a souběh:** Synchronní.

<a id="symbol-6a9a5bcd2021a4cb"></a>
### `main`

**ID:** `SYMBOL-6a9a5bcd2021a4cb` · **Druh:** funkce · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:95–290`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že nečitelná šifrovaná databáze se nesmaže a ztráta klíče se pozná (14. a 25. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 7 případů.

**Postup:** Inicializuje testovací vazbu; `setUp` vyprázdní náhradní `SharedPreferences`. Konstanta `_platnyKlic` je syntetický klíč 64 znaků. Zaregistruje skupinu rozlišení dvou významů `null` z úložiště a skupinu kontrol zdroje, že nečitelná databáze zůstane na disku. Úvodní komentář popisuje dřívější řetěz: prázdné čtení klíče vyrobilo nový klíč a obnovovací cesta původní soubor i `-wal` smazala. SQLCipher se v testu neotevírá.

**Vedlejší účinky:** Registrace; `setUp` mění náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c9662674d0f67ab1"></a>
### `_telo`

**ID:** `SYMBOL-c9662674d0f67ab1` · **Druh:** funkce · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:300–311`

```dart
String _telo(String zdroj, String jmeno) {
```

**Účel:** Vrátí tělo funkce nejvyšší úrovně bez řádkových komentářů.

**Vstupy:** `zdroj` (text souboru), `jmeno` (jméno funkce).

**Výstup:** `String`; prázdný, když funkce není.

**Postup:** Najde řádek začínající identifikátorem s `jmeno(`, konec hledá na řádku, na kterém je jen `}` (pojmenované parametry končí `}) async {`, a ten by tělo uřízl), a odstraní řádky začínající `//`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez koncového řádku vrátí zbytek souboru.

**Volající a návaznosti:** Skupina kontrol zdroje.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-315e9e8dfe588591"></a>
### `main.@group:1`

**ID:** `SYMBOL-315e9e8dfe588591` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:100–191`

```dart
group('🔴 `null` z trezoru: „nikdy nebyl" vs. „už tam není"', () {
```

**Účel:** Skupina „`null` z úložiště: nikdy nebyl, nebo už tam není“ nad `DbEncryptionService`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1c093ac6ca5590ce"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-1c093ac6ca5590ce` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:101–123`

```dart
test('⭐ ČERSTVÁ instalace ⇒ klíč se vyrobí a ⛔ žádný poplach', () async {
```

**Účel:** Hlídá čerstvou instalaci: klíč se vyrobí bez poplachu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Klíč má 64 znaků, `klicBylZtracen` je nepravdivé, čas ztráty chybí a čas vytvoření klíče (`dbKeyCreatedAt`) je zapsaný hned.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5b42ecbe47e1dc88"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-5b42ecbe47e1dc88` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:125–171`

```dart
test('🔴 klíč ZMIZEL u existující DB ⇒ ztráta se POZNÁ a ZAPÍŠE', () async {
```

**Účel:** Hlídá, že zmizelý klíč u existující databáze se pozná a zapíše.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úložiště je prázdné, ale značka vytvoření klíče existuje. Nový klíč se vyrobí (aplikace má běžet vždy), `klicBylZtracen` je pravdivé a čas ztráty zapsaný. Nový klíč je ve slotu `db_sqlcipher_key_v2`, původní slot se nezapíše a aktivní slot je 2 (od 25. 9. 2026 se klíč nikdy nepřepisuje do původního slotu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a74e9c8abfeddde6"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-a74e9c8abfeddde6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:173–190`

```dart
test('⭐ existující instalace (klíč JE, značka chybí) ⇒ značka se doplní', () async {
```

**Účel:** Hlídá doplnění značky u starší instalace, která klíč má.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vrátí stávající klíč, ztráta se nehlásí a čas vytvoření se doplní.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f29078af6a588761"></a>
### `main.@group:2`

**ID:** `SYMBOL-f29078af6a588761` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:193–289`

```dart
group('🔒 nečitelná databáze ZŮSTANE na disku', () {
```

**Účel:** Skupina „nečitelná databáze zůstane na disku“: kontroly zdroje `app_database.dart`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy; tělo funkcí čte pomocník `_telo`. Chování nad nativním SQLCipherem se v testu spustit nedá, proto se měří kód.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ad88e3f1287020dc"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-ad88e3f1287020dc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:194–215`

```dart
test('🔴 zdroják ⛔ NEVOLÁ mazání originálu v obnovovací cestě', () {
```

**Účel:** Hlídá, že obnovovací cesta originál odloží a nemaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo `_recoverWithFreshDatabase` volá `_odlozNecitelnouDb` a nevolá `_replaceWithEncryptedFile` (ta na konci maže zálohu, která je v obnovovací cestě jediným originálem).

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-70279e5807ff2853"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-70279e5807ff2853` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:217–245`

```dart
test('🔴 odkládání ⛔ NESMÍ zahodit `-wal` (leží v něm poslední zápisy)', () {
```

**Účel:** Hlídá, že odložení nezahodí `-wal`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo `_odlozNecitelnouDb` přejmenovává (`rename`), pracuje s `-wal`, používá jméno `.necitelna-` a zapisuje `PrefKeys.dbQuarantinePath`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b1ce39ac2e8a5281"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-b1ce39ac2e8a5281` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:247–265`

```dart
test('🪤 strop karantén ⛔ nesmí mazat NEJSTARŠÍ (ta drží data)', () {
```

**Účel:** Hlídá, že strop počtu karantén nemaže nejstarší.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo obsahuje `_deleteIfExists(databaseFile` (nad stropem se obětuje nový prázdný soubor) a žádné řazení ani výběr nejstarší.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-891f43a0d048ddae"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-891f43a0d048ddae` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/necitelna_db_zustane_na_disku_test.dart:267–288`

```dart
test('🪤 pojistka: `_telo()` opravdu čte TĚLO, ⛔ ne jen hlavičku', () {
```

**Účel:** Hlídá, že pomocník `_telo` čte celé tělo, ne jen hlavičku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo obnovovací cesty obsahuje `clearSyncCursorsForFreshResync`, tělo odložení `_pocetKaranten` a neznámé jméno vrátí prázdný řetězec.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/local/rescue_grams_migration_test.dart`

Soubor má 143 řádků (SHA-256 obsahu v LF `77920b70f683332f509a08aea9279f956201d0a6d354d119d548e9633960ed65`). Přidal ho commit `0d9565bc0` (6. 8. 2026). Vznikl spolu se schématem 13 (gramy u léčby hypoglykémie). Definic: 3. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `0d9565bc0` (6. 8. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-9f0cde251c4690b1"></a>
### `main`

**ID:** `SYMBOL-9f0cde251c4690b1` · **Druh:** funkce · **Zdroj:** `mobile/test/data/local/rescue_grams_migration_test.dart:22–143`

```dart
void main() {
```

**Účel:** Registrační kořen testů migrace místní databáze ze schématu 12 na 13: léčba hypoglykémie v gramech (6. 8. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Inicializuje testovací vazbu; `setUp` založí dočasnou složku se souborem databáze, `tearDown` ji smaže. Zaregistruje dva testy. Úvodní komentář uvádí, že migrace nesmí přepsat staré záznamy ani je zařadit k odeslání a gramy k historii dopočítá server, ne migrace.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` zakládají a mažou dočasnou složku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-fbb6c2a8bbda2668"></a>
### `main.@test:1`

**ID:** `SYMBOL-fbb6c2a8bbda2668` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/rescue_grams_migration_test.dart:37–96`

```dart
test('migrace v12 → v13 nepřepíše staré záznamy léčby hypoglykémie', () async {
```

**Účel:** Hlídá, že migrace nepřepíše staré záznamy léčby hypoglykémie.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z aktuálního schématu odebere čtyři nové sloupce `rescue_events`, vloží dva historické záznamy jako stará aplikace a nastaví `user_version` 12. Po otevření jsou oba záznamy beze změny jednotky, množství a poznámky, stav synchronizace zůstane `synced` a nové sloupce (gramy, zdroj, typ cukru, klíč položky) jsou prázdné.

**Vedlejší účinky:** Soubor databáze v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-103572316cccfbe6"></a>
### `main.@test:2`

**ID:** `SYMBOL-103572316cccfbe6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/local/rescue_grams_migration_test.dart:98–142`

```dart
test('po migraci jde uložit záznam s gramy i typem cukru', () async {
```

**Účel:** Hlídá, že po migraci jde uložit záznam s gramy a typem cukru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nový záznam léčby se uloží a přečte se se všemi čtyřmi novými poli.

**Vedlejší účinky:** Soubor databáze v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/models/cgm_stats_pod_cilem_2026_10_02_test.dart`

Soubor má 63 řádků (SHA-256 obsahu v LF `fd80c0ce77bd650d8a77656b2696a2aaa9876fcba33cc131158ca56a25d8b844`). Přidal ho commit `920f55328` (2. 10. 2026) a naposledy ho změnil `87bf6015d` (31. 10. 2026). Vznikl spolu s podílem pod cílem v pruhu Statistik; druhý commit přešel na desetinnou čárku v textu pod pruhem. Definic: 6. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `920f55328` (2. 10. 2026), naposledy změněný v `87bf6015d` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-835270166d3f4cc6"></a>
### `odpoved`

**ID:** `SYMBOL-835270166d3f4cc6` · **Druh:** funkce · **Zdroj:** `mobile/test/data/models/cgm_stats_pod_cilem_2026_10_02_test.dart:14–31`

```dart
Map<String, dynamic> odpoved({Object? belowTarget}) => {
```

**Účel:** Sestaví syntetickou odpověď statistik CGM s volitelným podílem pod cílem.

**Vstupy:** Pojmenovaný `belowTarget`.

**Výstup:** `Map<String, dynamic>`.

**Postup:** Pevné syntetické hodnoty statistik včetně cílového rozmezí; `below_target_percent` přidá, jen když není `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-12ceec553af6b5ad"></a>
### `main`

**ID:** `SYMBOL-12ceec553af6b5ad` · **Druh:** funkce · **Zdroj:** `mobile/test/data/models/cgm_stats_pod_cilem_2026_10_02_test.dart:33–63`

```dart
void main() {
```

**Účel:** Registrační kořen testů pruhu „Čas v rozmezí“ ve Statistikách: pod cílem + v cíli + nad cílem = 100 % (2. 10. 2026, desetinná čárka 31. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy `CGMStats` a `textZTohoPod39`. Úvodní komentář uvádí, že pruh dřív skládal podíl pod pevným prahem místo podílu pod cílem pacienta, a součet tak mohl přesáhnout 100 %. Testy hlídají jen skládání pruhu a text; výpočet statistik nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5508c04c6031a9b6"></a>
### `main.@test:1`

**ID:** `SYMBOL-5508c04c6031a9b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_pod_cilem_2026_10_02_test.dart:34–41`

```dart
test('pruh_je_rozklad_na_100_procent_2026_10_02', () {
```

**Účel:** Hlídá, že pruh je rozklad na 100 %.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se serverovým podílem pod cílem je `belowTargetForBar` rovno tomuto podílu, součet s podílem v cíli a nad cílem je 100 a liší se od podílu pod pevným prahem.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0bad67c8aae29247"></a>
### `main.@test:2`

**ID:** `SYMBOL-0bad67c8aae29247` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_pod_cilem_2026_10_02_test.dart:43–47`

```dart
test('starsi_server_bez_pole_doplnek_do_100_ne_tbr1_2026_10_02', () {
```

**Účel:** Hlídá starší server bez pole podílu pod cílem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `belowTargetPercent` je `null` (chybějící není 0) a pruh dopočítá doplněk do 100 %, ne podíl pod pevným prahem.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-dab1d688f4a643b3"></a>
### `main.@test:3`

**ID:** `SYMBOL-dab1d688f4a643b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_pod_cilem_2026_10_02_test.dart:49–57`

```dart
test('bez_dat_pod_cilem_0_2026_10_02', () {
```

**Účel:** Hlídá statistiky bez dat.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdné statistiky dají pruh pod cílem 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cf3e89b2b8f5a654"></a>
### `main.@test:4`

**ID:** `SYMBOL-cf3e89b2b8f5a654` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_pod_cilem_2026_10_02_test.dart:59–62`

```dart
test('pod_pruhem_z_toho_pod_3_9_2026_10_02', () {
```

**Účel:** Hlídá text „z toho pod …“ pod pruhem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `textZTohoPod39` z `insulin_statistics_page.dart` vrátí větu s desetinnou čárkou (od 31. 10. 2026).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart`

Soubor má 145 řádků (SHA-256 obsahu v LF `dbd696b012430fde697d288765caa0fe3a4dd280b3c6cfa035f7e479bdb047de`). Přidal ho commit `156a94ebd` (18. 9. 2026). Vznikl spolu s popiskem rozmezí `tirRangeLabel` podle mezí ze serveru. Definic: 16. Testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře od `156a94ebd` (18. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-c2de43156b755d78"></a>
### `odpoved`

**ID:** `SYMBOL-c2de43156b755d78` · **Druh:** funkce · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:27–43`

```dart
Map<String, dynamic> odpoved({Object? tirLow, Object? tirHigh}) => {
```

**Účel:** Sestaví minimální syntetickou odpověď `/statistics/cgm-stats` s volitelnými mezemi rozmezí.

**Vstupy:** Pojmenované `tirLow`, `tirHigh`.

**Výstup:** `Map<String, dynamic>`.

**Postup:** Pevné syntetické statistiky; `tir_low` a `tir_high` přidá, jen když nejsou `null` (napodobí i starší server).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-70c32640409175b1"></a>
### `main`

**ID:** `SYMBOL-70c32640409175b1` · **Druh:** funkce · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:45–145`

```dart
void main() {
```

**Účel:** Registrační kořen testů popisku rozmezí TIR: popisek musí říkat rozmezí, ze kterého číslo vzniklo (18. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny a 1 test; celkem 11 případů.

**Postup:** Zaregistruje tři skupiny a jeden samostatný test nad `CGMStats.fromJson` a `tirRangeLabel`. Úvodní komentář uvádí, že server počítá TIR podle cíle pacienta a posílá `tir_low`/`tir_high`; náhradní klinické rozmezí platí jen pro starší server, který pole neposílá. Testy hlídají jen převzetí mezí a text popisku.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6eec9b61ea2a3c6f"></a>
### `main.@group:1`

**ID:** `SYMBOL-6eec9b61ea2a3c6f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:48–69`

```dart
group('⭐ popisek z mezí pacienta', () {
```

**Účel:** Skupina „popisek z mezí pacienta“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-902e1b96c02c9a96"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-902e1b96c02c9a96` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:49–58`

```dart
test('server pošle tir_low/tir_high → popisek je STAVÍ Z NICH', () {
```

**Účel:** Hlídá, že popisek se staví z mezí od serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `tirLow` a `tirHigh` převezmou hodnoty ze serveru a popisek je z nich sestavený, bez náhradního klinického rozmezí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2de9c64f74db4288"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-2de9c64f74db4288` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:60–63`

```dart
test('⭐ přísnější cíl (těhotenství 3,5–7,8) projde beze změny', () {
```

**Účel:** Hlídá přísnější cíl beze změny.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Užší rozmezí (v názvu testu těhotenství) projde do popisku přesně.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4b3b85b8ef003319"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-4b3b85b8ef003319` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:65–68`

```dart
test('popisek má vždy jedno desetinné místo (⛔ ne „4–9 mmol/L")', () {
```

**Účel:** Hlídá jedno desetinné místo v popisku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Celočíselné meze se v popisku zobrazí s jedním desetinným místem.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-84a6c9c65822b6f3"></a>
### `main.@group:2`

**ID:** `SYMBOL-84a6c9c65822b6f3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:73–104`

```dart
group('⚠️ starší server pole neposílá', () {
```

**Účel:** Skupina „starší server pole neposílá“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ca8100b37463fa84"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-ca8100b37463fa84` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:74–80`

```dart
test('chybí obě pole → spadne se na klinických 3,9–10,0', () {
```

**Účel:** Hlídá náhradní klinické rozmezí, když chybějí obě pole.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Meze i popisek odpovídají klinickému rozmezí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0434a9c2de60456a"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-0434a9c2de60456a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:82–86`

```dart
test('⛔ chybějící pole appku NESHODÍ (`as num?`, ne `as num`)', () {
```

**Účel:** Hlídá, že chybějící pole aplikaci neshodí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `fromJson` doběhne normálně (`as num?`, ne `as num`).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-02363b893606ee47"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-02363b893606ee47` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:88–94`

```dart
test('⛔ explicitní null v JSONu se chová stejně jako chybějící klíč', () {
```

**Účel:** Hlídá, že explicitní `null` se chová jako chybějící klíč.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Popisek je náhradní klinické rozmezí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-207e9a8313386f60"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-207e9a8313386f60` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:96–103`

```dart
test('⭐ fallback se NEPOUŽIJE, když server rozmezí poslal — ' 'ani když se náhodou rovná 3,9/10,0 jen z jedné strany', () {
```

**Účel:** Hlídá, že náhrada se nepoužije, když server meze poslal, ani když se jedna z nich shoduje s klinickou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Popisek nese obě meze ze serveru; horní nepřeskočí na klinickou hodnotu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-57aee7acf625a907"></a>
### `main.@group:3`

**ID:** `SYMBOL-57aee7acf625a907` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:108–130`

```dart
group('⛔ parsování snese int i double', () {
```

**Účel:** Skupina „parsování snese int i double“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-055d08907efbfdf2"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-055d08907efbfdf2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:109–118`

```dart
test('celá čísla z JSONu (`4` / `9`) se převedou na double', () {
```

**Účel:** Hlídá převod celých čísel na `double`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Celočíselné meze z JSON jsou typu `double`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-666ef550cbfd87f6"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-666ef550cbfd87f6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:120–124`

```dart
test('desetinná čísla z JSONu projdou beze změny', () {
```

**Účel:** Hlídá desetinná čísla.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Projdou beze změny.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cf8ac93af4c3f75d"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-cf8ac93af4c3f75d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:126–129`

```dart
test('⭐ míchané typy v jedné odpovědi (int + double)', () {
```

**Účel:** Hlídá míchané typy v jedné odpovědi.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Celé a desetinné číslo dají správný popisek.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a0cd5d6063f2b6ab"></a>
### `main.@test:1`

**ID:** `SYMBOL-a0cd5d6063f2b6ab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/cgm_stats_tir_rozmezi_test.dart:134–144`

```dart
test('⚠️ výchozí hodnoty konstruktoru jsou 3,9/10,0 — ' 'jsou tu pro STARÝ SERVER, ⛔ ne jako „správná" hodnota', () {
```

**Účel:** Hlídá výchozí hodnoty konstruktoru `CGMStats`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Konstruktor bez mezí má popisek klinického rozmezí; komentář uvádí, že výchozí hodnoty jsou jen pro starší server, ne „správná“ hodnota.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/models/data_source_test.dart`

Soubor má 267 řádků (SHA-256 obsahu v LF `e0842726b50d954cfa161965435df83c8b70522edf20c043714cb22a0a61e43f`). Přidal ho commit `a3f12e307` (9. 9. 2026), další 2 commity ho měnily do `708334d9c` (10. 9. 2026). Testuje jen model `DataSource` a výčty `DataSourceIntent` a `DataSourceReceivingNotice`. Definic: 27. Testy celkem: 21 případů.

**Platnost:** Testový kód repozitáře od `a3f12e307` (9. 9. 2026), naposledy změněný v `708334d9c` (10. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-6c3289b4fe9dd650"></a>
### `main`

**ID:** `SYMBOL-6c3289b4fe9dd650` · **Druh:** funkce · **Zdroj:** `mobile/test/data/models/data_source_test.dart:13–267`

```dart
void main() {
```

**Účel:** Registrační kořen testů modelu „Moje zdroje dat“ (`DataSource`) z 9.–10. 9. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 skupin; celkem 21 případů.

**Postup:** Zaregistruje pět skupin: čas posledních dat `lastDataAt`, příznak „data chodí, i když je zdroj vypnutý“ (`receivingAnyway`), výběr textu upozornění, klíč rady `hintKey` a převod záměru `DataSourceIntent.fromWire`. Úvodní komentář uvádí, že starší server nová pole neposílá a model pak nesmí vyhodit výjimku ani dosadit náhradu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4f2ce77888c8ac7e"></a>
### `main.@group:1`

**ID:** `SYMBOL-4f2ce77888c8ac7e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:14–61`

```dart
group('DataSource.fromJson — lastDataAt (W-4)', () {
```

**Účel:** Skupina `DataSource.fromJson`: `lastDataAt`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c6940148a5e8a683"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-c6940148a5e8a683` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:15–26`

```dart
test('parsuje last_data_at odděleně od since', () {
```

**Účel:** Hlídá oddělené čtení `last_data_at` a `since`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Oba časy se převedou na místní čas a liší se.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0b31a82359e640e5"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-0b31a82359e640e5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:28–37`

```dart
test('⛔ chybějící last_data_at ⇒ null, NE since, NE výjimka', () {
```

**Účel:** Hlídá chybějící `last_data_at`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lastDataAt` je `null`, nedosadí se `since` a nic nevyhodí výjimku.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-75e0f8e9921594a5"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-75e0f8e9921594a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:39–49`

```dart
test('null / prázdný / nesmyslný last_data_at ⇒ null', () {
```

**Účel:** Hlídá prázdné a nesmyslné hodnoty `last_data_at`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `null`, prázdný text, mezery, slovo a číslo dají `null` (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5490def3d1d21178"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-5490def3d1d21178` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:51–60`

```dart
test('copyWithIntent zachová lastDataAt', () {
```

**Účel:** Hlídá, že `copyWithIntent` zachová `lastDataAt`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kopie s jiným záměrem má stejný čas posledních dat a nový záměr.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-31f61858d2ad9c5a"></a>
### `main.@group:2`

**ID:** `SYMBOL-31f61858d2ad9c5a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:66–115`

```dart
group('DataSource.fromJson — receivingAnyway (paradox)', () {
```

**Účel:** Skupina `DataSource.fromJson`: `receivingAnyway`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy. Komentář uvádí, že bezpečná strana je `false`: raději rozpor neukázat, než ho vymyslet.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a6dc90bdae995d78"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-a6dc90bdae995d78` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:67–75`

```dart
test('chybějící pole ⇒ false (starší server)', () {
```

**Účel:** Hlídá chybějící pole u staršího serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `receivingAnyway` je `false` a upozornění `none`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3573c78d03b79602"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-3573c78d03b79602` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:77–93`

```dart
test('⛔ nesmysl (null / "true" / 1 / []) ⇒ false, NE výjimka', () {
```

**Účel:** Hlídá nesmyslné hodnoty příznaku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `null`, text, číslo, prázdný seznam i `0.0` dají `false` a upozornění `none` bez výjimky (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-01d2adc7b8f901b2"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-01d2adc7b8f901b2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:95–103`

```dart
test('přesně true ⇒ true', () {
```

**Účel:** Hlídá přesně `true`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dá `true`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0bb1af8727a1ad83"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-0bb1af8727a1ad83` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:105–114`

```dart
test('copyWithIntent příznak zachová (server-fakt, appka ho nemaže)', () {
```

**Účel:** Hlídá, že `copyWithIntent` příznak ze serveru zachová.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kopie s jiným záměrem má příznak dál pravdivý.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0011bf6f886237e2"></a>
### `main.@group:3`

**ID:** `SYMBOL-0011bf6f886237e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:117–192`

```dart
group('DataSourceReceivingNotice.forSource — výběr textu', () {
```

**Účel:** Skupina `DataSourceReceivingNotice.forSource`: výběr textu upozornění.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Lokální funkce `make` sestaví zdroj se záměrem, příznakem a stavem. Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4ff6e182181ea8cf"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-4ff6e182181ea8cf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:130–136`

```dart
test('dont_use + receiving ⇒ whileNotUsed', () {
```

**Účel:** Hlídá vypnutý zdroj, ze kterého data chodí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění `whileNotUsed`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8a64d927415471e2"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-8a64d927415471e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:138–143`

```dart
test('pause + receiving ⇒ whilePaused', () {
```

**Účel:** Hlídá zdroj na pauze, ze kterého data chodí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění `whilePaused`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-56a5433bfd01da64"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-56a5433bfd01da64` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:145–150`

```dart
test('⛔ use + receiving ⇒ none (blok se nekreslí)', () {
```

**Účel:** Hlídá zapnutý zdroj.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění `none`; blok se nekreslí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e9eca5ca55819221"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-e9eca5ca55819221` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:152–162`

```dart
test('⛔ intent null / neznámý + receiving ⇒ none (nevíme, že je vypnutý)', () {
```

**Účel:** Hlídá chybějící nebo neznámý záměr.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění `none` (nevíme, že je zdroj vypnutý).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b6717577a56d6f85"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-b6717577a56d6f85` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:164–174`

```dart
test('dont_use / pause BEZ receiving ⇒ none', () {
```

**Účel:** Hlídá vypnutý nebo pozastavený zdroj bez příchozích dat.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění `none`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f6cb45135ee0431f"></a>
### `main.@group:3.@test:6`

**ID:** `SYMBOL-f6cb45135ee0431f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:176–191`

```dart
test('optimistické „Zapnout" (copyWithIntent(use)) blok schová', () {
```

**Účel:** Hlídá okamžité zapnutí v rozhraní a návrat po chybě.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kopie se záměrem `use` upozornění schová; návrat na `dontUse` ho obnoví (příznak se nezahodil).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4581e78db99967f8"></a>
### `main.@group:4`

**ID:** `SYMBOL-4581e78db99967f8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:197–252`

```dart
group('DataSource.fromJson — hintKey (i18n rady)', () {
```

**Účel:** Skupina `DataSource.fromJson`: `hintKey` (klíč rady pro překlad).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů. Komentář uvádí, že starší server klíč neposílá a rozhraní pak ukáže větu `hint`.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1ed4c84d9eef9436"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-1ed4c84d9eef9436` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:198–208`

```dart
test('parsuje hint_key vedle hint (obojí přijde spolu)', () {
```

**Účel:** Hlídá čtení `hint_key` vedle `hint`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Oba se přečtou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c0d1528fc3e723a3"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-c0d1528fc3e723a3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:210–218`

```dart
test('⛔ chybějící hint_key (starší server) ⇒ null, hint zůstává', () {
```

**Účel:** Hlídá chybějící `hint_key`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `hintKey` je `null` a `hint` zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-abd59fd230156f45"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-abd59fd230156f45` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:220–230`

```dart
test('null / prázdný / ne-řetězec hint_key ⇒ null, NE výjimka', () {
```

**Účel:** Hlídá prázdné a neplatné hodnoty klíče.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `null`, prázdný text, mezery, číslo a seznam dají `null` (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1a79ef7f28575857"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-1a79ef7f28575857` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:232–239`

```dart
test('ořízne mezery kolem klíče', () {
```

**Účel:** Hlídá oříznutí mezer kolem klíče.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Klíč je bez mezer.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-72f76b75673f5842"></a>
### `main.@group:4.@test:5`

**ID:** `SYMBOL-72f76b75673f5842` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:241–251`

```dart
test('copyWithIntent zachová hintKey i hint', () {
```

**Účel:** Hlídá, že `copyWithIntent` zachová klíč i větu rady.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kopie má stejné `hintKey` i `hint`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f8db590970a2a86a"></a>
### `main.@group:5`

**ID:** `SYMBOL-f8db590970a2a86a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:254–266`

```dart
group('DataSourceIntent.fromWire — jediný výčet známých hodnot', () {
```

**Účel:** Skupina `DataSourceIntent.fromWire`: jediný výčet známých hodnot.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b575494f55167dc8"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-b575494f55167dc8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:255–259`

```dart
test('známé hodnoty', () {
```

**Účel:** Hlídá známé hodnoty záměru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `use`, `dont_use` a `pause` dají odpovídající hodnotu výčtu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-676947922e14f61b"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-676947922e14f61b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/data_source_test.dart:261–265`

```dart
test('neznámé / ne-řetězec ⇒ null (nikdy use ani dont_use)', () {
```

**Účel:** Hlídá neznámé hodnoty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Neznámý text, číslo i `null` dají `null`, nikdy `use` ani `dont_use`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/models/delayed_absorption_test.dart`

Soubor má 293 řádků (SHA-256 obsahu v LF `22cf3296fc72935a9c795feb3e700ae6158c7795b1d2662c1bf48200f87a91a7`). Přidal ho commit `1b1cba96e` (18. 8. 2026), další 2 commity ho měnily do `ce8982d84` (4. 9. 2026). Vznikl spolu se sladěným pohledem měření a ručního zadání; druhý commit doplnil skupiny kontextu přepočtu druhé dávky a věty „na čem to stojí“. Definic: 21. Testy celkem: 17 případů.

**Platnost:** Testový kód repozitáře od `1b1cba96e` (18. 8. 2026), naposledy změněný v `ce8982d84` (4. 9. 2026); testy nejsou součástí APK. Commit `ce8982d84` v testu jen přeformátoval kód; hlídané chování je z `ec498a2c6` (3. 9. 2026). Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-dd488c45efc94fd0"></a>
### `main`

**ID:** `SYMBOL-dd488c45efc94fd0` · **Druh:** funkce · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:16–293`

```dart
void main() {
```

**Účel:** Registrační kořen testů modelu opožděného vstřebávání („pizza efekt“): měření proti ručnímu zadání a kontext druhé dávky (18. 8.–4. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 17 případů.

**Postup:** Zaregistruje tři skupiny nad `DelayedAbsorptionInfo`, `SecondDoseBasis` a `SecondDoseExplainer`. Úvodní komentář uvádí, že příznak „druhý vzestup“ může pocházet z měření i z ručního zadání a rozhraní je musí rozlišit a že počet jednotek druhé dávky zůstává prázdný, dokud ho nepodloží naměřená data. Testy hlídají jen převzetí polí a texty; výpočet druhé dávky nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c6207caf658c3a13"></a>
### `main.@group:1`

**ID:** `SYMBOL-c6207caf658c3a13` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:17–159`

```dart
group('DelayedAbsorptionInfo — sladěný pohled', () {
```

**Účel:** Skupina `DelayedAbsorptionInfo`: sladěný pohled ze serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Zaregistruje sedm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d33180c33e90d41c"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-d33180c33e90d41c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:18–52`

```dart
test('ruční zadání bez dat: platí uživatel, jednotky zůstávají prázdné', () {
```

**Účel:** Hlídá ruční zadání bez naměřených dat.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Příznak platí hned, zdroj je `declared`, stav `declaredOnly`, zadání je přítomné, rozpor není a jednotky druhé dávky zůstávají `null` v celku i v měření.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e6871644b1a6b616"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-e6871644b1a6b616` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:54–76`

```dart
test('shoda: zdroj je „both" a měření zůstává čitelné', () {
```

**Účel:** Hlídá shodu měření a zadání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj `both`, stav `agreement`, bez rozporu; zpoždění ze zadání i z měření jsou čitelná a jednotky z měření projdou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-39abf3b5be001ece"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-39abf3b5be001ece` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:78–95`

```dart
test('rozpor: výsledek zůstává uživatelův a appka si říká o rozhodnutí', () {
```

**Účel:** Hlídá rozpor měření a zadání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Rozpor a potřeba rozhodnutí jsou pravdivé, navržené zpoždění zůstane uživatelovo a zpoždění z měření je čitelné zvlášť.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-37719b90da201f19"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-37719b90da201f19` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:97–109`

```dart
test('odsouhlasený rozpor přestane otravovat, ale nezmizí', () {
```

**Účel:** Hlídá odsouhlasený rozpor.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Rozpor je dál vidět, ale aplikace se už neptá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1972cb491d23184f"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-1972cb491d23184f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:111–128`

```dart
test('průhlednost nese čísla, kterými jde vysvětlit mlčení', () {
```

**Účel:** Hlídá čísla průhlednosti, kterými jde vysvětlit, proč aplikace mlčí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Počty protokolů, výskytů a důvod se přečtou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cfced10b477da51a"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-cfced10b477da51a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:130–151`

```dart
test('starší backend bez nových polí = chování jako dřív', () {
```

**Účel:** Hlídá starší server bez nových polí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Původní pole se přečtou, zdroj je `null`, stav `unknown`, rozhodnutí se nežádá, zadání ani měření nejsou a průhlednost má nulu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9df8523976c991e4"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-9df8523976c991e4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:153–158`

```dart
test('prázdná odpověď nikdy nespadne', () {
```

**Účel:** Hlídá prázdnou odpověď.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez výjimky: příznak nepravdivý, stav `unknown`, bez rozporu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d573ab2f25e2a015"></a>
### `main.@group:2`

**ID:** `SYMBOL-d573ab2f25e2a015` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:169–236`

```dart
group('druhá dávka — kontext přepočtu', () {
```

**Účel:** Skupina „druhá dávka: kontext přepočtu“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy. Komentář uvádí, že druhá dávka se přepočítává podle porce a rozhraní musí ukázat, na čem číslo stojí.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-08a6340ee06ca263"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-08a6340ee06ca263` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:170–187`

```dart
test('přepočet na porci se dopraví až do modelu', () {
```

**Účel:** Hlídá převzetí kontextu přepočtu na porci do modelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hodnota na porci, důvod `scaledToPortion`, násobek, naměřený rozsah porcí a počet vzorků se přečtou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1f53ecce0ceaae5e"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-1f53ecce0ceaae5e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:189–199`

```dart
test('starší backend nová pole neposílá → nic nepředstírá', () {
```

**Účel:** Hlídá starší server bez polí kontextu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Důvod, násobek a rozsah jsou `null` a počet vzorků 0.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ee9a5cc25bdd97a3"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-ee9a5cc25bdd97a3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:201–217`

```dart
test('poškozený rozsah kartu neshodí', () {
```

**Účel:** Hlídá poškozený rozsah porcí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jeden prvek, texty, řetězec, prázdný seznam i `null` dají `null` bez výjimky (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-12c6514b5cfbd6bc"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-12c6514b5cfbd6bc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:219–235`

```dart
test('isHidden / isUnscaled třídí důvody správně', () {
```

**Účel:** Hlídá třídění důvodů `isHidden` a `isUnscaled`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Mimo naměřený rozsah a nad absolutním maximem jsou skryté, přepočet na porci a `null` ne; bez kontextu porce je nepřepočtené.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-59f14881b1caa260"></a>
### `main.@group:3`

**ID:** `SYMBOL-59f14881b1caa260` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:238–292`

```dart
group('SecondDoseExplainer — věta „na čem to stojí"', () {
```

**Účel:** Skupina `SecondDoseExplainer`: věta „na čem to stojí“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ace21a861ead08e2"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-ace21a861ead08e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:239–243`

```dart
test('formát násobku je český a bez zbytečné nuly', () {
```

**Účel:** Hlídá český formát násobku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Násobek s desetinnou čárkou a bez zbytečné nuly.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-bbdaeef8519f7c04"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-bbdaeef8519f7c04` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:245–253`

```dart
test('přepočteno na porci: řekne násobek i počet záznamů', () {
```

**Účel:** Hlídá větu po přepočtu na porci.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Věta obsahuje násobek i počet záznamů.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-972a92d2f2af7e10"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-972a92d2f2af7e10` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:255–263`

```dart
test('porce == katalogová porce: nemluví o násobku', () {
```

**Účel:** Hlídá porci rovnou katalogové.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Věta zmíní jeden záznam a o násobku nemluví.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-340d42ca3fe9b0e8"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-340d42ca3fe9b0e8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:265–275`

```dart
test('⛔ mimo naměřený rozsah: řekne PROČ číslo není', () {
```

**Účel:** Hlídá větu mimo naměřený rozsah.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Věta říká, proč číslo chybí („neukazuji“), uvádí zadaný násobek a odkazuje na glykémii.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3b589c1cd7f6cbb3"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-3b589c1cd7f6cbb3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:277–286`

```dart
test('⛔ nepřepočteno: varuje, že číslo na porci nesedí', () {
```

**Účel:** Hlídá varování u nepřepočtené hodnoty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro tři důvody bez přepočtu obsahuje věta „Nepřepočteno na porci“ (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-62bcc7d3b5d2480e"></a>
### `main.@group:3.@test:6`

**ID:** `SYMBOL-62bcc7d3b5d2480e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/delayed_absorption_test.dart:288–291`

```dart
test('neznámý / chybějící důvod nic nevymýšlí', () {
```

**Účel:** Hlídá neznámý nebo chybějící důvod.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Věta je `null`; nic se nevymýšlí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/models/wearable_daily_test.dart`

Soubor má 184 řádků (SHA-256 obsahu v LF `daf395a353ab92b13425b7e472d6da79dfca484b8c651d3cb8f62a3bbd5b8d0e`). Přidal ho commit `dc264166b` (28. 8. 2026). Vznikl spolu s modelem denních hodnot nositelných zařízení a jejich formátováním. Definic: 22. Testy celkem: 17 případů.

**Platnost:** Testový kód repozitáře od `dc264166b` (28. 8. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-8d926fddd3a251ca"></a>
### `_value`

**ID:** `SYMBOL-8d926fddd3a251ca` · **Druh:** funkce · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:13–18`

```dart
Map<String, dynamic> _value(num v, String source, [String? label]) =>
```

**Účel:** Sestaví syntetickou hodnotu metriky nositelného zařízení se zdrojem.

**Vstupy:** `v` (číslo), `source`, volitelný `label`.

**Výstup:** `Map<String, dynamic>`.

**Postup:** `source_label` je `label`, nebo `source`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-6857212e76132df7"></a>
### `main`

**ID:** `SYMBOL-6857212e76132df7` · **Druh:** funkce · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:20–184`

```dart
void main() {
```

**Účel:** Registrační kořen testů odpovědi `/api/v1/wearables/daily` a formátování hodnot nositelných zařízení (28. 8. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 17 případů.

**Postup:** Zaregistruje tři skupiny: `WearableValue`, `WearableDailyResponse.fromJson` a formátování. Úvodní komentář uvádí, že nejdůležitější je rozdíl mezi nulou a chybějící hodnotou („0 kroků“ a „kroky neměřeny“ nesmějí splynout).

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c7c40d62ee77a618"></a>
### `main.@group:1`

**ID:** `SYMBOL-c7c40d62ee77a618` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:21–75`

```dart
group('WearableValue — hodnota bez zdroje se nepustí dál', () {
```

**Účel:** Skupina `WearableValue`: hodnota bez zdroje se nepustí dál.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-639c64a71284004c"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-639c64a71284004c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:22–28`

```dart
test('hodnota se zdrojem se rozparsuje', () {
```

**Účel:** Hlídá hodnotu se zdrojem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hodnota, zdroj i popisek zdroje se přečtou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-21e8ab9f4aa97930"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-21e8ab9f4aa97930` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:30–36`

```dart
test('⭐ bez `source` se hodnota ZAHODÍ (nezobrazí se holé číslo)', () {
```

**Účel:** Hlídá zahození hodnoty bez zdroje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez `source` i s prázdným `source` vrátí `null`; holé číslo se nezobrazí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-51e5c7a6f9bf1d7d"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-51e5c7a6f9bf1d7d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:38–43`

```dart
test('chybějící `source_label` se nahradí ID zdroje, hodnota zůstane', () {
```

**Účel:** Hlídá chybějící popisek zdroje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Popisek se nahradí id zdroje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6b1626f04cc9ca48"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-6b1626f04cc9ca48` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:45–49`

```dart
test('⛔ nula je platná hodnota, ne „nic"', () {
```

**Účel:** Hlídá, že nula je platná hodnota.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nula se vrátí jako hodnota, ne `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e892c6c624b4a440"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-e892c6c624b4a440` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:51–67`

```dart
test('nesmysl v `value` se zahodí (NaN, text, null, chybí)', () {
```

**Účel:** Hlídá nesmyslné hodnoty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** NaN, text, `null`, chybějící objekt i neplatný typ dají `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0f26f445502ccca1"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-0f26f445502ccca1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:69–74`

```dart
test('číslo v textu (s desetinnou čárkou) se přečte', () {
```

**Účel:** Hlídá číslo zapsané textem s desetinnou čárkou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Přečte se jako číslo.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-441fbd5c5ccf22c3"></a>
### `main.@group:2`

**ID:** `SYMBOL-441fbd5c5ccf22c3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:77–136`

```dart
group('WearableDailyResponse.fromJson', () {
```

**Účel:** Skupina `WearableDailyResponse.fromJson`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8e0d5b981c96faf9"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-8e0d5b981c96faf9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:78–94`

```dart
test('dny se seřadí vzestupně a `latestDay` je ten nejnovější', () {
```

**Účel:** Hlídá řazení dnů a nejnovější den.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dny jsou seřazené vzestupně a `latestDay` je nejnovější s jeho hodnotou kroků.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a1e089a30d4eb96b"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-a1e089a30d4eb96b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:96–108`

```dart
test('den bez rozeznatelného data se zahodí, zbytek přežije', () {
```

**Účel:** Hlídá zahození dne bez platného data.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zůstane jen platný den a jeho nulová hodnota.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8bf220b9712f9f2f"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-8bf220b9712f9f2f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:110–123`

```dart
test('`sources`, `aggregation` a `missing` se přečtou', () {
```

**Účel:** Hlídá čtení `sources`, `aggregation` a `missing`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Mapy se přečtou; nečíselná položka v `missing` se přeskočí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3cb312152bcedf8e"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-3cb312152bcedf8e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:125–135`

```dart
test('prázdné / poškozené tělo neshodí parser', () {
```

**Účel:** Hlídá prázdné nebo poškozené tělo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď je prázdná, nejnovější den `null` a `missing` prázdné bez výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f57961c0e71cb64c"></a>
### `main.@group:3`

**ID:** `SYMBOL-f57961c0e71cb64c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:138–183`

```dart
group('formátování hodnot', () {
```

**Účel:** Skupina formátování hodnot (`formatWearableValue`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Zaregistruje sedm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-2dd7391d5b7b14a5"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-2dd7391d5b7b14a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:139–146`

```dart
test('⛔ nula se formátuje jako nula, NIKDY jako pomlčka', () {
```

**Účel:** Hlídá, že nula se formátuje jako nula, nikdy jako pomlčka.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kroky, patra, vzdálenost, aktivní minuty, spánek a počet měření SpO2 dají nulu se svou jednotkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4a1de6cd86d89683"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-4a1de6cd86d89683` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:148–155`

```dart
test('kroky mají NEZLOMITELNOU mezeru po tisících', () {
```

**Účel:** Hlídá nezlomitelnou mezeru po tisících.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kroky a kalorie nad tisíc mají `kThousandsSeparator` (U+00A0), menší čísla ne.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7b77743f4c903f86"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-7b77743f4c903f86` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:157–160`

```dart
test('spánek v sekundách → hodiny a minuty', () {
```

**Účel:** Hlídá převod spánku ze sekund na hodiny a minuty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Delší spánek dá hodiny a minuty, kratší jen minuty.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-92dfcab175ca65ba"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-92dfcab175ca65ba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:162–165`

```dart
test('vzdálenost přepne na kilometry až nad 1000 m', () {
```

**Účel:** Hlídá přepnutí vzdálenosti na kilometry.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pod 1 000 m zůstanou metry, nad nimi kilometry s desetinnou čárkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0c9bd1d5f815c650"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-0c9bd1d5f815c650` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:167–170`

```dart
test('desetinná čísla mají českou čárku', () {
```

**Účel:** Hlídá českou desetinnou čárku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** SpO2 a dechová frekvence mají čárku a jednotku.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-47c2d49cc866fa7e"></a>
### `main.@group:3.@test:6`

**ID:** `SYMBOL-47c2d49cc866fa7e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:172–175`

```dart
test('skóre se zobrazí i s maximem, ať je čitelné', () {
```

**Účel:** Hlídá zobrazení skóre s maximem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Skóre spánku a připravenosti jsou ve tvaru „x / 100“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9b9b11683e676ad2"></a>
### `main.@group:3.@test:7`

**ID:** `SYMBOL-9b9b11683e676ad2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/models/wearable_daily_test.dart:177–182`

```dart
test('metrika, kterou appka nezná, se pořád zobrazí číselně', () {
```

**Účel:** Hlídá metriku, kterou aplikace nezná.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zobrazí se číselně (i s desetinnou čárkou) a popisek je její klíč.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart`

Soubor má 362 řádků (SHA-256 obsahu v LF `b0bad6ce1366262c958625ea1789b994cdc0dce74fc9651dc8eb646c747cb105`). Přidal ho commit `f6fcadbbb` (26. 9. 2026). Vznikl spolu se čtením verze souhlasu po účelech. Importuje obrazovky `ConsentsPage` a `ReconsentPage`. Definic: 23. Testy celkem: 14 případů.

**Platnost:** Testový kód repozitáře od `f6fcadbbb` (26. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-c4c57248fb043de0"></a>
### `_MockRepo`

**ID:** `SYMBOL-c4c57248fb043de0` · **Druh:** třída · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:33–33`

```dart
class _MockRepo extends Mock implements ConsentsRepository {}
```

**Účel:** Náhrada repozitáře souhlasů (`ConsentsRepository`) pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupiny služby a obrazovek.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-06a7a3113b2837fa"></a>
### `_katalogPoUcelech`

**ID:** `SYMBOL-06a7a3113b2837fa` · **Druh:** funkce · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:37–55`

```dart
Map<String, dynamic> _katalogPoUcelech() => <String, dynamic>{
```

**Účel:** Sestaví syntetickou odpověď `/consents/texts` s verzí po účelech.

**Vstupy:** Žádné.

**Výstup:** `Map<String, dynamic>`: globální verze 5, péče verze 6, trénink modelu verze 5.

**Postup:** Péče má nové znění a vlastní otisk.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-d20da5936b769816"></a>
### `_katalogStaryServer`

**ID:** `SYMBOL-d20da5936b769816` · **Druh:** funkce · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:58–69`

```dart
Map<String, dynamic> _katalogStaryServer() => <String, dynamic>{
```

**Účel:** Sestaví syntetickou odpověď staršího serveru bez verze účelu.

**Vstupy:** Žádné.

**Výstup:** `Map<String, dynamic>` jen s globální verzí 5.

**Postup:** Jediný účel péče bez pole `version`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-47f89702db7db692"></a>
### `_ceka`

**ID:** `SYMBOL-47f89702db7db692` · **Druh:** funkce · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:71–81`

```dart
ConsentSnapshot _ceka(String purpose, {int granted = 5}) => ConsentSnapshot(states: [ ConsentState(purpose: purpose, granted: true, needsReconsent: true,
```

**Účel:** Sestaví stav souhlasů, kde účel čeká na nový souhlas.

**Vstupy:** `purpose`, pojmenovaný `granted` (udělená verze, výchozí 5).

**Výstup:** `ConsentSnapshot` s jedním uděleným stavem a `needsReconsent`.

**Postup:** Bez zastavených účelů.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `setUp` skupin služby a obrazovky nového znění.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-8cedafca16be4a88"></a>
### `main`

**ID:** `SYMBOL-8cedafca16be4a88` · **Druh:** funkce · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:83–362`

```dart
void main() {
```

**Účel:** Registrační kořen testů verze souhlasu po účelech (26. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 14 případů.

**Postup:** Inicializuje testovací vazbu. Zaregistruje čtyři skupiny: model textů, službu nového souhlasu, obrazovku nového znění a obrazovku Souhlasy. Úvodní komentář uvádí, že server od 18. 9. 2026 posílá u každého účelu vlastní verzi, aplikace ale posílala globální číslo, takže při první změně znění jednoho účelu by server potvrzení odmítl jako zastaralé; starší server bez verze účelu dál používá globální verzi.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f2f0f4c3640c28bc"></a>
### `main.@group:1`

**ID:** `SYMBOL-f2f0f4c3640c28bc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:89–121`

```dart
group('parseConsentTexts — verze po účelech', () {
```

**Účel:** Skupina `parseConsentTexts`: verze po účelech.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6012f14bf953dda2"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-6012f14bf953dda2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:90–97`

```dart
test('globál 5, účel 6 ⇒ účel nese 6, ostatní svou', () {
```

**Účel:** Hlídá verzi účelu vedle globální.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Globální verze je 5, péče nese 6 a trénink modelu svou 5 (`verzeUcelu`).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a67e20a8933e07ac"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-a67e20a8933e07ac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:99–104`

```dart
test('starší server bez per-účel verze ⇒ fallback na globální', () {
```

**Účel:** Hlídá starší server bez verze účelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Verze účelu je `null` a `verzeUcelu` vrátí globální.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9df9dbebcc11f289"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-9df9dbebcc11f289` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:106–116`

```dart
test('nesmyslná verze účelu ⇒ nevíme (null) ⇒ globální', () {
```

**Účel:** Hlídá nesmyslnou verzi účelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text, 0, −1 a `true` dají `null` a platí globální (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2a9f6b7d32479d57"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-2a9f6b7d32479d57` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:118–120`

```dart
test('texty nenačtené ⇒ nevíme nic (null)', () {
```

**Účel:** Hlídá nenačtené texty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ConsentTexts.empty.verzeUcelu` vrátí `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2f59d00e63e66827"></a>
### `main.@group:2`

**ID:** `SYMBOL-2f59d00e63e66827` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:126–211`

```dart
group('ReconsentService — klíč (účel, verze)', () {
```

**Účel:** Skupina `ReconsentService`: klíč „rozhodnuto / zobrazeno“ podle účelu a verze.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** `setUp` vyprázdní náhradní `SharedPreferences` a náhradní repozitář vrací čekající péči a katalog s verzí po účelech. Zaregistruje šest testů.

**Vedlejší účinky:** Registrace; `setUp` mění náhradní úložiště a náhrady.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c7f659eadf897fbd"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-c7f659eadf897fbd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:138–144`

```dart
test('dotaz nese verzi ZOBRAZENÉHO účelu (6), ne globální (5)', () async {
```

**Účel:** Hlídá, že dotaz nese verzi zobrazeného účelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výzva má globální verzi 5 a položka péče verzi 6.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7029d6c677141cdb"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-7029d6c677141cdb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:146–154`

```dart
test('„rozhodnuto" u globální verze 5 ⛔ neschová nové znění účelu v6', () async {
```

**Účel:** Hlídá, že rozhodnutí u globální verze neschová nové znění účelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `markDecided(5, …)` se služba dál ptá.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5f85dabf7daf4d20"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-5f85dabf7daf4d20` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:156–161`

```dart
test('„rozhodnuto" u verze účelu 6 ⇒ už se neptá', () async {
```

**Účel:** Hlídá rozhodnutí u verze účelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `markDecided(6, …)` se služba už neptá.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-60c2f7d08dfc56e2"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-60c2f7d08dfc56e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:163–174`

```dart
test('vyčerpaný GLOBÁLNÍ strop (v5) ⛔ neumlčí nové znění účelu v6', () async {
```

**Účel:** Hlídá, že vyčerpaný strop zobrazení globální verze neumlčí nové znění účelu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řízené hodiny posouvají den; po `maxPromptsPerVersion` zobrazeních verze 5 se služba dál ptá.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b28b5375d7842534"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-b28b5375d7842534` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:176–195`

```dart
test('strop „3× a dost" platí per (účel, verze)', () async {
```

**Účel:** Hlídá strop zobrazení podle účelu a verze.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `maxPromptsPerVersion` zobrazeních výzvy se služba neptá a čítač `shownCountKeyUcelu` pro péči a verzi 6 má tento počet.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3c41d6d04e65bc30"></a>
### `main.@group:2.@test:6`

**ID:** `SYMBOL-3c41d6d04e65bc30` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:197–210`

```dart
test('⭐ zpětná kompatibilita: starý globální čítač platí, když se ' 'verze účelu rovná globální', () async {
```

**Účel:** Hlídá zpětnou kompatibilitu starého globálního čítače.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se starším katalogem (verze účelu = globální) platí vyčerpaný globální čítač a služba se neptá.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-77c8fa5729f63e96"></a>
### `main.@group:3`

**ID:** `SYMBOL-77c8fa5729f63e96` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:216–290`

```dart
group('ReconsentPage — grant', () {
```

**Účel:** Skupina `ReconsentPage`: udělení souhlasu na obrazovce nového znění.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** `setUp` připraví náhradní úložiště a repozitář (čekající péče, katalog s verzí po účelech, úspěšné udělení), službu a výzvu. Zaregistruje jeden widgetový test.

**Vedlejší účinky:** Registrace; `setUp` mění náhradní úložiště a náhrady.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-cd2a7ac4b3c2cd5d"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-cd2a7ac4b3c2cd5d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:238–289`

```dart
testWidgets('globál 5, účel 6 ⇒ grant posílá 6 a otisk textu v6', (tester) async {
```

**Účel:** Hlídá, že udělení posílá verzi a otisk zobrazeného účelu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na velkém testovacím okně otevře `ReconsentPage`; karta říká „nyní platí verze 6“. Po klepnutí na „Souhlasím s novým zněním“ zachycené udělení nese péči, verzi 6, jazyk `cs` a otisk znění 6 a „rozhodnuto“ je uložené pod verzí 6.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`; velikost okna se po testu vrátí.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-bc1de052b0ef2630"></a>
### `main.@group:4`

**ID:** `SYMBOL-bc1de052b0ef2630` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:295–361`

```dart
group('ConsentsPage — grant', () {
```

**Účel:** Skupina `ConsentsPage`: přepínač na obrazovce Souhlasy.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** `setUp` připraví náhradní úložiště a repozitář s neudělenou péčí a zaregistruje ho v `GetIt`; `tearDown` `GetIt` vynuluje. Lokální funkce `zapniPeci` vykreslí `ConsentsPage`, přepne přepínač péče a vrátí zachycené argumenty udělení. Zaregistruje tři widgetové testy.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění registr `GetIt` a náhradní úložiště.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4e93d651842137ec"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-4e93d651842137ec` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:339–345`

```dart
testWidgets('server s per-účel verzí ⇒ posílá 6 (bez otisku)', (t) async {
```

**Účel:** Hlídá server s verzí po účelech.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Udělení nese péči a verzi 6 bez otisku (obrazovka ukazuje vlastní popisek, ne právní text).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-3e28b725e7b0d498"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-3e28b725e7b0d498` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:347–352`

```dart
testWidgets('starší server bez per-účel verze ⇒ globální 5', (t) async {
```

**Účel:** Hlídá starší server bez verze účelu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Udělení nese globální verzi 5.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-53d7df655e75b2fa"></a>
### `main.@group:4.@testWidgets:3`

**ID:** `SYMBOL-53d7df655e75b2fa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/souhlas_verze_ucelu_2026_09_2x_test.dart:354–360`

```dart
testWidgets('texty nejdou načíst ⇒ kConsentVersion jako dosud', (t) async {
```

**Účel:** Hlídá nenačtené texty.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Udělení nese `kConsentVersion` jako dosud.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/data/v5_opravy_2026_09_26_test.dart`

Soubor má 193 řádků (SHA-256 obsahu v LF `824b504a0dcec4ae19064f0f9430e9bb404ad0af574e72b0aff6114d138ec657`). Přidal ho commit `138c45469` (26. 9. 2026). Vznikl spolu s opravami po nezávislé revizi mobilu. Definic: 14. Testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře od `138c45469` (26. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-972701cf40eb2303"></a>
### `_poZapisu`

**ID:** `SYMBOL-972701cf40eb2303` · **Druh:** funkce · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:34–52`

```dart
Future<List<SyncQueueRow>> _poZapisu(SyncQueueDao dao, DateTime ted, Future<void> Function() zapis) async {
```

**Účel:** Přihlásí se k proudu „vyžaduje pozornost“, provede zápis a vrátí první neprázdnou událost.

**Vstupy:** `dao` (`SyncQueueDao`), `ted` (hranice), `zapis` (funkce zápisu).

**Výstup:** `Future<List<SyncQueueRow>>`.

**Postup:** Poslouchá `watchVyzadujePozornost(ted: …)`; první událost musí být prázdná, pak provede zápis a čeká nejvýš 2 s na neprázdnou událost. Odběr na konci zruší.

**Vedlejší účinky:** Zápis do paměťové databáze přes `zapis`.

**Chyby a meze:** Když zápis proud neohlásí, vyprší čekání (`TimeoutException`).

**Volající a návaznosti:** Testy fronty.

**Čas a souběh:** Asynchronní; dva `Completer` a limit 2 s.

<a id="symbol-7f158ff15cd54cd4"></a>
### `main`

**ID:** `SYMBOL-7f158ff15cd54cd4` · **Druh:** funkce · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:54–193`

```dart
void main() {
```

**Účel:** Registrační kořen testů oprav po nezávislé revizi mobilu z 26. 9. 2026 (fronta synchronizace, odkaz na Deník, odložená výzva k prioritnímu senzoru).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 8 případů.

**Postup:** `setUp` otevře paměťovou databázi s okamžitým zavíráním proudů, `tearDown` ji zavře. Lokální funkce `polozka` zařadí položku fronty daného druhu. Zaregistruje čtyři skupiny; u každé komentář uvádí, proč by na kódu před opravou spadla.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a9eed5b792c14eed"></a>
### `main.@group:1`

**ID:** `SYMBOL-a9eed5b792c14eed` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:81–127`

```dart
group('L3 — zápis selhání obnoví stream „vyžaduje pozornost"', () {
```

**Účel:** Skupina „zápis selhání obnoví proud ‚vyžaduje pozornost‘“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Proměnná `zaTyden` je hranice za 8 dní. Zaregistruje čtyři testy. Komentář uvádí, že dřív se selhání zapisovalo přes `customStatement`, které proudům Driftu změnu neohlásí.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-14653dcf308226a9"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-14653dcf308226a9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:84–92`

```dart
test('markAttempt', () async {
```

**Účel:** Hlídá ohlášení zápisu `markAttempt`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po zaznamenaném pokusu proud vrátí právě tuto položku.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a7d3a72a8d3c037d"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-a7d3a72a8d3c037d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:94–102`

```dart
test('zaznamenatVypadek', () async {
```

**Účel:** Hlídá ohlášení zápisu `zaznamenatVypadek`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncPozornost.z` hlásí jednu položku, kterou nejde odeslat.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-aceecd20d8a6ac27"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-aceecd20d8a6ac27` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:104–113`

```dart
test('markDeadLetter', () async {
```

**Účel:** Hlídá ohlášení zápisu `markDeadLetter`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S hranicí „teď“ proud vrátí položku s `maxSyncAttempts` pokusy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-77bd6f86c63dc388"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-77bd6f86c63dc388` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:115–126`

```dart
test('ikona zakládá stream znovu (časovač + návrat do popředí)', () {
```

**Účel:** Hlídá, že ikona fronty zakládá proud znovu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncPozornostIkona.obnovaHranice` je nejvýš hodina a `pending_sync_indicator.dart` obsahuje `AppLifecycleState.resumed` i `Timer.periodic(`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0a22c215fa3b1981"></a>
### `main.@group:2`

**ID:** `SYMBOL-0a22c215fa3b1981` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:132–163`

```dart
group('L4 — vazba dávky (attempts = 0) se ukáže jako „nejde odeslat"', () {
```

**Účel:** Skupina „vazba dávky (nula pokusů) se ukáže jako nejde odeslat“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-48458eda2b6af42b"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-48458eda2b6af42b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:133–153`

```dart
test('přechodná chyba > 7 dní ⇒ ⚠ nejde odeslat (⛔ nesmazaná)', () async {
```

**Účel:** Hlídá přechodnou chybu vazby dávky starší než 7 dní.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vazba má 0 pokusů a hlásí se jako „nejde odeslat“; s hranicí zítra se ještě neukáže a z fronty se nesmaže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6ebe5ef84a733e48"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-6ebe5ef84a733e48` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:155–162`

```dart
test('položka bez pokusu (čerstvě zařazená) se neukáže', () async {
```

**Účel:** Hlídá čerstvě zařazenou položku bez pokusu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Neukáže se.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3c7d47f1c5987c2f"></a>
### `main.@group:3`

**ID:** `SYMBOL-3c7d47f1c5987c2f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:166–176`

```dart
group('L8 — historie záznamů = kořen větve ⇒ goNamed', () {
```

**Účel:** Skupina „historie záznamů je kořen větve“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6fa3c7badbf502b3"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-6fa3c7badbf502b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:167–175`

```dart
test('odkaz na Deník přepíná větev, katalog se pushuje', () {
```

**Účel:** Hlídá, že odkaz na Deník přepne větev a katalog se otevře nad ní.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `pending_sync_indicator.dart` obsahuje větev pro `record-history` s `context.goNamed(route);` a volání `jdi` pro Deník i katalog.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3284b31b37bf8433"></a>
### `main.@group:4`

**ID:** `SYMBOL-3284b31b37bf8433` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:179–192`

```dart
group('V1O-1 — „Později" výzvy k prioritnímu senzoru je osobní', () {
```

**Účel:** Skupina „Později“ u výzvy k prioritnímu senzoru je osobní.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5f06845bc2b0350b"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-5f06845bc2b0350b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v5_opravy_2026_09_26_test.dart:180–191`

```dart
test('klíč odložení je v úklidu při přepnutí účtu', () {
```

**Účel:** Hlídá, že klíč odložení se při přepnutí účtu uklidí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `CgmPriorityPrompt.prefSnoozeUntilKey` je mezi osobními klíči `AccountSwitchCleanup.prefsOsobni` a ne mezi klíči zařízení.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.
