# Testy mobilu: texty aplikace sladěné s webem

[Reference](../README.md) · [Nastavení oznámení](../mobile/nastaveni-oznameni.md) · [Párování Garmin](../mobile/garmin-parovani-stranka.md) · [Místní nastavení](../mobile/mistni-nastaveni.md) · [Záloha nastavení](../mobile/obnova-nastaveni.md)

Testový modul z 19. 11. 2026 hlídá texty, které APK 1.48.0+64 sladilo s webem: zprávy aplikace se česky jmenují „upozornění“, funkce, která zní i přes režim Nerušit, zůstává „alarm“, párování hodinek mluví o widgetu GlucoBite, popisky obrazovky Upozornění jsou z lokalizace a názvy odpovídají titulkům upozornění. Hlídá i to, co se měnit nesmělo: klíče předvoleb a texty upozornění alarmů. Poslední test hlídá smazané nastavení odkladu, které žádná obrazovka nenastavovala. Test podmínky, prahy ani časování upozornění nehodnotí.

Stránka popisuje 12 definic: pomocnou funkci, registrační kořen `main`, skupiny a jednotlivé registrace testů. Zdroj byl přečten celý na HEAD `05acecf6f` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart`

Soubor má 169 řádků (SHA-256 obsahu v LF `5d7451f9ec4d151a18c31f5a79edb49a999c817eae4a3a65828b3ab1b55b687f`). Přidal ho commit `5bc4eda02` (19. 11. 2026). Vznikl spolu s úpravou textů aplikace podle webu v commitu `5bc4eda02`. Lokalizace `cs`, `sk` a `en` načte `main` přes `lookupAppLocalizations`. Definic: 12. Testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře od `5bc4eda02` (19. 11. 2026); testy nejsou součástí APK. Hlídané texty obsahuje APK 1.48.0+64 (`9d7fd1cac`), které majitel nainstaloval 19. 11. 2026, i APK 1.48.1+65 (`9b125e0a2`, nainstalované 20. 11. 2026) se stejným kódem aplikace; APK 1.47.0+63 (`527494428`) je ještě nemá.

<a id="symbol-49f241cea61fa0ac"></a>
### `_src`

**ID:** `SYMBOL-49f241cea61fa0ac` · **Druh:** funkce · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:20–20`

```dart
String _src(String cesta) => File(cesta).readAsStringSync();
```

**Účel:** Přečte soubor projektu jako text.

**Vstupy:** Relativní cesta vůči pracovnímu adresáři testu (běžně `mobile`).

**Výstup:** Celý obsah souboru jako `String`.

**Postup:** Synchronně `File(cesta).readAsStringSync()`; chybějící soubor vyhodí výjimku.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Výjimka čtení se nezachytává.

**Volající a návaznosti:** Testy souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-e5ad3c9e9a9bd906"></a>
### `main`

**ID:** `SYMBOL-e5ad3c9e9a9bd906` · **Druh:** funkce · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:22–169`

```dart
void main() {
```

**Účel:** Registrační kořen testů textů aplikace sladěných s webem (19. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny a 3 testy; celkem 8 případů.

**Postup:** Načte lokalizace `cs`, `sk` a `en` přes `lookupAppLocalizations` a zaregistruje dvě skupiny a tři samostatné testy: jedno slovo „upozornění“ pro zprávy aplikace a „alarm“ jako název funkce, „widget GlucoBite“ v párování Garmin, popisky obrazovky Upozornění z lokalizace a názvy jako titulky upozornění, nezměněné klíče předvoleb, text Syai bez jména jiného systému a smazané mrtvé nastavení odkladu. Úvodní komentář popisuje stav, na kterém by test v APK 1.47.0+63 padal.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7937d88f844e2d2d"></a>
### `main.@group:1`

**ID:** `SYMBOL-7937d88f844e2d2d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:27–63`

```dart
group('R1 — zprávy GlucoBite = „upozornění“', () {
```

**Účel:** Sdruží dva testy slova „upozornění“ a „alarm“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Registruje test českých titulků obrazovky, historie, sekce CGM, podtitulku v Menu a kroku průvodce a test názvů alarmu, které zůstávají.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e62ccb63723b4279"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-e62ccb63723b4279` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:28–53`

```dart
test('r1_obrazovka_a_pruvodce_rikaji_upozorneni_2026_11_19', () {
```

**Účel:** Hlídá, že zprávy aplikace se česky jmenují „upozornění“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace (lokalizace `cs`, `sk`, `en`).

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** České texty mají přesně: obrazovka „Upozornění“, „Historie upozornění“, sekce „Upozornění z CGM“, podtitulek v Menu „Glykémie, trendy, předpovědi“, krok průvodce „Upozornění“, stavy „Povoleno — upozornění vám přijdou“ a „Nepovoleno — žádné upozornění vám nepřijde“ a tlačítko „Vyzkoušet upozornění“. Osm z těchto textů (včetně souhrnu průvodce) nesmí obsahovat „notifikac“ ani „alarm“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-31a98284eace4e39"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-31a98284eace4e39` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:55–62`

```dart
test('r1_alarm_zustava_jako_nazev_funkce_2026_11_19', () {
```

**Účel:** Hlídá, že funkce, která zní i přes Nerušit, se dál jmenuje „alarm“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace (lokalizace `cs`, `sk`, `en`).

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** České texty „Alarm nízké glykémie“, „Alarm vysoké glykémie“, „Vyzkoušet alarm nízké glykémie“ a „Hypo alarm přebije režim Nerušit“ zůstávají beze změny.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f94ee2839a537106"></a>
### `main.@test:1`

**ID:** `SYMBOL-f94ee2839a537106` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:65–75`

```dart
test('r2_parovani_garmin_rika_widget_2026_11_19', () {
```

**Účel:** Hlídá „widget GlucoBite“ v párování hodinek Garmin.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace (lokalizace `cs`, `sk`, `en`).

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Český první krok je „Na hodinkách otevřete widget GlucoBite.“; text předpokladu obsahuje „widget GlucoBite v hodinkách“ a „NENÍ v obchodě Connect IQ“; slovenský a anglický první krok jmenují widget. Zdroj `garmin_pair_page.dart` používá `l10n.garminPairStep1` a neobsahuje dřívější pevné věty o „aplikaci GlucoBite“.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-18d4bf4b135fd935"></a>
### `main.@group:2`

**ID:** `SYMBOL-18d4bf4b135fd935` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:77–138`

```dart
group('R3 / R4 / R5 — obrazovka Upozornění', () {
```

**Účel:** Sdruží tři testy obrazovky Upozornění.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Při registraci skupiny přečte zdroj `notifications_page.dart` jako text a registruje test popisků z lokalizace, test názvů a test nezměněných klíčů předvoleb.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3492cf5044b927b2"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-3492cf5044b927b2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:81–108`

```dart
test('r3_popisky_nejsou_natvrdo_2026_11_19', () {
```

**Účel:** Hlídá, že popisky obrazovky Upozornění nejsou pevně v kódu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace (lokalizace `cs`, `sk`, `en`).

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj obrazovky nesmí obsahovat dřívější pevné texty (mimo jiné „Riziko hypoglykémie (AI)“, „Kontrola CGM 2h“, „7 dni“, „Cas pripominky:“, „Denní připomínka dávky“) a musí volat sedm lokalizačních klíčů (riziko, noční vzorec, pizza efekt, předpověď, kontrola po jídle, interval tlaku, denní připomínka dávky). `notifBpIntervalDays(7)` je česky „7 dní“, anglicky pro 30 „30 days“.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3fededa205f717de"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-3fededa205f717de` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:110–119`

```dart
test('r4_r5_nazvy_jako_titulky_upozorneni_2026_11_19', () {
```

**Účel:** Hlídá názvy nastavení podle titulků upozornění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace (lokalizace `cs`, `sk`, `en`).

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** České texty: „🍽 Kontrola CGM 2 h po jídle“, „Riziko hypoglykémie“, „Rychlý pokles“, „Glykémie nad prahem a stoupá“ a „Glykémie pod prahem a klesá“; titulek rizika neobsahuje „AI“ v žádném ze tří jazyků.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cd8e75f7206327d9"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-cd8e75f7206327d9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:121–137`

```dart
test('r5_klice_predvoleb_beze_zmeny_2026_11_19', () {
```

**Účel:** Hlídá, že se měnily jen texty, ne klíče předvoleb.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace (lokalizace `cs`, `sk`, `en`).

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj obrazovky dál zapisuje klíče rizika, nočního vzorce, pizza efektu, předpovědi a intervalu tlaku stejným voláním a používá `PrefKeys.notifRapidFallThreshold`. Texty upozornění alarmů v `texty_alarmu.dart` (jen česky) dál obsahují „⏬ Rychlý pokles glykémie“ a titulek poklesu pod prahem.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-35fb03da55ee7371"></a>
### `main.@test:2`

**ID:** `SYMBOL-35fb03da55ee7371` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:140–149`

```dart
test('r9_syai_bez_jmena_jineho_systemu_2026_11_19', () {
```

**Účel:** Hlídá text o Syai bez jména jiného systému.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace (lokalizace `cs`, `sk`, `en`).

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text `sensorSyaiHcInfo` ve třech jazycích nejmenuje jiný systém pro řízení inzulinu a obsahuje „open-source“; česky „jiného open-source systému pro řízení inzulinu“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7a1ff3031b14b97c"></a>
### `main.@test:3`

**ID:** `SYMBOL-7a1ff3031b14b97c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/r1_r11_texty_appky_podle_webu_2026_11_19_test.dart:151–168`

```dart
test('r11_mrtve_nastaveni_odkladu_smazano_2026_11_19', () {
```

**Účel:** Hlídá smazané mrtvé nastavení odkladu a pevnou hodnotu pro server.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace (lokalizace `cs`, `sk`, `en`).

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `user_settings_service.dart` neobsahuje `getAlarmSnoozeMinutes` ani `setAlarmSnoozeMinutes`, `settings_state.dart` neobsahuje `alarmSnoozeMinutes`; `notification_service.dart` má `_mockCheckInterval = Duration(minutes: 15)` a `app_settings_sync_service.dart` konstantu `kAlarmSnoozeMinutesServer = 15`, kterou posílá pod klíčem `alarm_snooze_minutes`.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.
