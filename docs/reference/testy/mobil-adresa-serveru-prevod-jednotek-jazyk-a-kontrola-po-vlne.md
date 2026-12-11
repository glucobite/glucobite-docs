# Testy mobilu: adresa a konfigurace serveru, převod jednotek, jazyk profilu a kontrola po vlně

[Reference](../README.md) · [Konfigurace serveru](../mobile/server-config.md) · [Logika pole Server](../mobile/server-pole-logika.md) · [Jednotky a desetinná čárka](../mobile/jednotky-a-desetinna-carka.md) · [Ochrany po kontrole vlny](../mobile/mobilni-ochrany-r1-md.md)

Pět testových modulů hlídá, odkud mobil bere adresu serveru a jak s ní zachází: adresa má jeden zdroj `ServerConfig`, při aktualizaci ze starší verze se bezpečně převezme, pozadí dostane její zrcadlo a po změně serveru se nevrátí k adrese z buildu. Další moduly hlídají jednu konstantu převodu jednotek glykémie pro všechny zdroje, jazyk profilu pro slovenský telefon a soubor oprav po kontrole vlny z 28. 10. 2026 (zpoždění upozornění bez živého zdroje, věta o ostatních hodnotách CGM, identifikátory senzoru a adresa MAC v logu, chyba přihlášení v logu, počet míst prahů, pruh karantény a diagnostika zápisu Syai). Testy alarmů, prahů a převodu glykémie jen popisují, co kód kontroluje; výpočty ani prahy nehodnotí.

Mobilní kód na HEAD je shodný s APK 1.47.0+63 a všechny testové soubory této stránky jsou shodné s APK 1.46.2+62. Část modulů, které testy importují nebo čtou jako text, se mezi 1.46.2+62 a 1.47.0+63 změnila (hlavně lokalizace); zápisy, které testy v souborech aplikace hledají jako text, jsou v obou revizích stejné.

Stránka popisuje 48 definic: pomocné třídy, funkce a aliasy typů, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty a proměnné souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/b1_slovenstina_na_cestinu_2026_11_05_test.dart`

Soubor má 23 řádků (SHA-256 obsahu v LF `b2555329772259ffdcc0d74e104d61b8a8860c13f1023acc5d11425a64b977d9`). Přidal ho commit `557e91709` (5. 11. 2026). Vznikl spolu se sdílenou funkcí jazyka profilu `jazykProfiluProServer`. Definic: 3. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `557e91709` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-ce279cb8bc69f656"></a>
### `main`

**ID:** `SYMBOL-ce279cb8bc69f656` · **Druh:** funkce · **Zdroj:** `mobile/test/b1_slovenstina_na_cestinu_2026_11_05_test.dart:9–23`

```dart
void main() {
```

**Účel:** Registrační kořen testů jazyka profilu na serveru pro slovenský telefon (5. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy. Úvodní komentář uvádí, že slovenský telefon posílá do profilu na serveru češtinu (server slovensky neumí), aplikace sama ve slovenštině zůstává.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1922ba3000aaed99"></a>
### `main.@test:1`

**ID:** `SYMBOL-1922ba3000aaed99` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/b1_slovenstina_na_cestinu_2026_11_05_test.dart:10–16`

```dart
test('B1: sk ⇒ cs, cs / en beze změny, jiný jazyk ⇒ en', () {
```

**Účel:** Hlídá převod jazyka telefonu na jazyk profilu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `jazykProfiluProServer` vrátí pro `sk` a `cs` češtinu, pro `en` angličtinu a pro jiný jazyk (`de`, `pl`) angličtinu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-436f1f73381b58b4"></a>
### `main.@test:2`

**ID:** `SYMBOL-436f1f73381b58b4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/b1_slovenstina_na_cestinu_2026_11_05_test.dart:18–22`

```dart
test('B1: main.dart používá sdílenou funkci (ne vlastní množinu cs/en)', () {
```

**Účel:** Hlídá, že start aplikace používá sdílenou funkci jazyka profilu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lib/main.dart` obsahuje volání `jazykProfiluProServer(` a neobsahuje vlastní množinu `_supportedProfileLocales`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart`

Soubor má 190 řádků (SHA-256 obsahu v LF `f81b77aff3300edd8bcc5c87183f18f166493e8ec15a5443d6d56e7471e80412`). Přidal ho commit `e3a717d7d` (26. 10. 2026). Vznikl spolu s jedním zdrojem adresy serveru `ServerConfig`. Konstanty `_build` a `_vlastni` jsou syntetické adresy na vyhrazené doméně `.example`. Definic: 19. Testy celkem: 13 případů.

**Platnost:** Testový kód repozitáře od `e3a717d7d` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-f08be899a8618f16"></a>
### `_prefs`

**ID:** `SYMBOL-f08be899a8618f16` · **Druh:** funkce · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:23–26`

```dart
Future<SharedPreferences> _prefs(Map<String, Object> v) async {
```

**Účel:** Připraví sdílené předvolby se zadanými výchozími hodnotami.

**Vstupy:** `v` (mapa klíčů a hodnot předvoleb).

**Výstup:** `Future<SharedPreferences>`.

**Postup:** `SharedPreferences.setMockInitialValues(v)` a vrátí `SharedPreferences.getInstance()`.

**Vedlejší účinky:** Nastaví paměťové předvolby testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy migrace a zrcadla adresy.

**Čas a souběh:** Asynchronní.

<a id="symbol-e42c8a3779aa4028"></a>
### `main`

**ID:** `SYMBOL-e42c8a3779aa4028` · **Druh:** funkce · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:28–190`

```dart
void main() {
```

**Účel:** Registrační kořen testů `ServerConfig`: normalizace adresy, migrace ze starší verze, zrcadlo pro izolát pozadí a `version-info` (27. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 13 případů.

**Postup:** Inicializuje testovací vazbu Flutteru; `tearDown` vrátí `ServerConfig.nastavProTest(null)`. Zaregistruje čtyři skupiny. Úvodní komentář uvádí, že předtím soubor `server_config.dart` neexistoval, pozadí používalo adresu z buildu i po změně serveru a identita účtu neměla server.

**Vedlejší účinky:** Registrace; `tearDown` vrací testovací konfiguraci.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0e4753e5e510ae4c"></a>
### `main.@group:1`

**ID:** `SYMBOL-0e4753e5e510ae4c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:33–65`

```dart
group('normalizujOrigin', () {
```

**Účel:** Skupina `normalizujOrigin` a klíče účtu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d6e87f2f5b215ad7"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-d6e87f2f5b215ad7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:34–42`

```dart
test('malá písmena, bez lomítka, bez výchozího portu', () {
```

**Účel:** Hlídá normalizaci adresy serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa se převede na malá písmena, bez okrajových mezer, koncového lomítka a výchozího portu 443; nestandardní port zůstane; adresa `http` s portem projde beze změny.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-aa68759a39c6d16a"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-aa68759a39c6d16a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:44–56`

```dart
test('⛔ cesta, dotaz, jméno v adrese, jiné schéma, prázdné', () {
```

**Účel:** Hlídá odmítnutí neplatné adresy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa s cestou, dotazem, jménem a heslem, jiným schématem, bez schématu, prázdná i `null` vrátí `null` (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2597bd712bef6ce2"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-2597bd712bef6ce2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:58–64`

```dart
test('klíč účtu a opsaný klíč AccountScope sedí', () {
```

**Účel:** Hlídá tvar klíče účtu a sdílený klíč aktivního účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `klicUctu(adresa, 7)` je „adresa|7“ a `ServerConfigKlice.activeAccountUserId` je stejný klíč jako `AccountScope.prefKeyActiveAccountUserId`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-586976181464db56"></a>
### `main.@group:2`

**ID:** `SYMBOL-586976181464db56` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:67–118`

```dart
group('Q2 — migrace z 1.36 (hlavní izolát)', () {
```

**Účel:** Skupina migrace ze starší verze v hlavním izolátu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e69497a141af6a83"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-e69497a141af6a83` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:68–83`

```dart
test('aktualizace_z_1_36_bez_wipu_2026_10_27 — přihlášený bez uloženého ' 'serveru ⇒ adresa z buildu, zrcadlo, klíč účtu, značka', () async {
```

**Účel:** Hlídá migraci přihlášeného uživatele bez uloženého serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ServerConfig.migrujPokudTreba` vrátí `provedena`, uloží adresu z buildu (bez lomítka) jako adresu serveru, zrcadlo pro pozadí a server účtu, klíč účtu „adresa|1“ a značku migrace; id účtu zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8696c018f2e155c7"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-8696c018f2e155c7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:85–98`

```dart
test('idempotentní: se značkou nic nepřepíše', () async {
```

**Účel:** Hlídá, že migrace se značkou nic nepřepíše.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se značkou migrace vrátí `uzProbehla` a uložená vlastní adresa zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0bb08bd7761514b2"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-0bb08bd7761514b2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:100–110`

```dart
test('build bez adresy ⇒ ⛔ nic se nezapíše ani nesmaže (DK11)', () async {
```

**Účel:** Hlídá migraci při buildu bez adresy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vrátí `bezAdresy`, značku nezapíše a id účtu nesmaže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0d3560e6a4e58cc7"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-0d3560e6a4e58cc7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:112–117`

```dart
test('nacti: adresa do paměti (bez konfigurace v testu ⇒ null)', () async {
```

**Účel:** Hlídá načtení adresy do paměti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `ServerConfig.nacti` je `origin` i `baseUrlProDio` uložená adresa.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-dd832e66c3e91ee3"></a>
### `main.@group:3`

**ID:** `SYMBOL-dd832e66c3e91ee3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:120–167`

```dart
group('A4 / O-4 — zrcadlo pro izolát', () {
```

**Účel:** Skupina zrcadla adresy pro izolát pozadí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-41b07cf24b367f7b"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-41b07cf24b367f7b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:121–131`

```dart
test('zrcadlo_adresy_pro_pozadi_2026_10_27 — uložení serveru zapíše ' 'bg_backend_url a klíč „server bez účtu"', () async {
```

**Účel:** Hlídá, že uložení serveru zapíše zrcadlo pro pozadí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ServerConfig.ulozOrigin` uloží normalizovanou adresu do zrcadla, klíč účtu „adresa|“ (server bez účtu) a značku migrace; adresa je i v paměti.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-af8c0aaedc6d13ce"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-af8c0aaedc6d13ce` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:133–143`

```dart
test('izolat_nemigruje_po_zmene_serveru_2026_10_27 — se značkou a bez ' 'adresy ⇒ null (⛔ adresa z buildu, ⛔ požadavek)', () async {
```

**Účel:** Hlídá, že izolát po změně serveru nemigruje na adresu z buildu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se značkou migrace a prázdným zrcadlem vrátí `ServerConfig.adresaProIzolat` `null` a zrcadlo zůstane prázdné; adresa z buildu se nepoužije.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0cc63d1289edc0ab"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-0cc63d1289edc0ab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:145–158`

```dart
test('aktualizace_bez_otevreni_appky_pozadi_alarmuje_2026_10_27 — izolát ' 'bez klíče účtu se chová jako 1.36 a migraci dokončí', () async {
```

**Účel:** Hlídá pozadí po aktualizaci bez otevření aplikace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ucetSeBehemVstupuZmenil` s chybějícím klíčem účtu na začátku vrátí `false` (chybějící klíč nesmí umlčet alarm); izolát bez klíče účtu vrátí adresu z buildu a migraci dokončí (klíč účtu a značka).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-cb218af5f16acd00"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-cb218af5f16acd00` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:160–166`

```dart
test('izolát bez účtu nic nemigruje, adresa jako 1.36', () async {
```

**Účel:** Hlídá izolát bez účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez účtu vrátí adresu z buildu, značku ani klíč účtu nezapíše.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e582d7780a4af098"></a>
### `main.@group:4`

**ID:** `SYMBOL-e582d7780a4af098` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:169–189`

```dart
group('VV-B10 — version-info', () {
```

**Účel:** Skupina odpovědi `version-info`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-671926458ce05738"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-671926458ce05738` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:170–182`

```dart
test('moduly jen bool; starší server bez modules ⇒ neznámo', () {
```

**Účel:** Hlídá čtení modulů serveru z `version-info`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `VersionInfoModuly.zJson` převezme jen logické hodnoty modulů (`registrace` `false`, `oura` `true`, jiný typ `null`); starší server bez `modules` dá `znamo` `false` a `registrace` `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-184730fbbf0016a5"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-184730fbbf0016a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/config/server_config_migrace_2026_10_27_test.dart:184–188`

```dart
test('GlucoBite server pozná podle min_supported_version', () {
```

**Účel:** Hlídá rozpoznání serveru GlucoBite.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `jeOdpovedGlucoBite` je `true` jen pro odpověď s `min_supported_version`; jiná mapa ani text HTML nestačí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/jedna_konstanta_prevodu_glykemie_2026_10_27_test.dart`

Soubor má 106 řádků (SHA-256 obsahu v LF `cc3a1531a0df835d82ae4e6725e6b62341cecf765a77f384e32cd62f98ad4b3a`). Přidal ho commit `c58c7884d` (27. 10. 2026). Vznikl spolu se sjednocením převodu jednotek glykémie na jednu konstantu. Definic: 4. Testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře od `c58c7884d` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-678d5f0753db4cb3"></a>
### `main`

**ID:** `SYMBOL-678d5f0753db4cb3` · **Druh:** funkce · **Zdroj:** `mobile/test/core/jedna_konstanta_prevodu_glykemie_2026_10_27_test.dart:21–106`

```dart
void main() {
```

**Účel:** Registrační kořen testů jedné konstanty převodu jednotek glykémie v celém mobilu (27. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Inicializuje testovací vazbu Flutteru a zaregistruje tři testy. Úvodní komentář uvádí rozhodnutí majitele sjednotit převod na jednu konstantu 18,0; dřív část zdrojů dělila jiným číslem a stejná hodnota vycházela podle zdroje různě.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b81571f7491ed3c1"></a>
### `main.@test:1`

**ID:** `SYMBOL-b81571f7491ed3c1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/jedna_konstanta_prevodu_glykemie_2026_10_27_test.dart:24–29`

```dart
test('jedna_konstanta_18_vsude_2026_10_27', () {
```

**Účel:** Hlídá, že všechny služby převodu používají jednu konstantu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `kMgdlNaMmol` je 18,0 a konstanty `UserSettingsService.mgdlPerMmol`, `LibreLinkUpGlucoseParser.mgdlPerMmol` a `SyaiKlice.mgdlNaMmol` jsou stejné.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-dfa4bec46f2995d2"></a>
### `main.@test:2`

**ID:** `SYMBOL-dfa4bec46f2995d2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/jedna_konstanta_prevodu_glykemie_2026_10_27_test.dart:31–78`

```dart
test('vsechny_zdroje_72_mgdl_je_4_mmol_2026_10_27', () async {
```

**Účel:** Hlídá stejný převod u všech zdrojů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Stejná syntetická hodnota v mg/dL dá v mmol/L stejný výsledek u LibreLinkUp (účet v mg/dL i v mmol/L, kdy přednost má hodnota v mg/dL; bez ní se převezme `Value`), v nastavení a ve frontě Syai (dočasný soubor fronty). Zdrojové texty služby Dexcom a ovladače Libre BLE dělí jen konstantou `kMgdlNaMmol`.

**Vedlejší účinky:** Vytvoří a smaže dočasnou složku; čte soubory aplikace jako text.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-636f5d78ee6d2eb9"></a>
### `main.@test:3`

**ID:** `SYMBOL-636f5d78ee6d2eb9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/jedna_konstanta_prevodu_glykemie_2026_10_27_test.dart:80–105`

```dart
test('zadna_jina_konstanta_prevodu_v_lib_ani_v_kotlinu_2026_10_27', () {
```

**Účel:** Hlídá, že v kódu aplikace ani v Kotlinu není jiná konstanta převodu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Projde všechny soubory `.dart` v `lib/` kromě souboru konstanty a lokalizací a hledá jiný literál převodu nebo dělení či násobení holou osmnáctkou mimo komentáře; nález nesmí být. `MainActivity.kt` má vlastní konstantu `MGDL_NA_MMOL = 18.0` a dělí jí.

**Vedlejší účinky:** Čte soubory aplikace jako text.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart`

Soubor má 342 řádků (SHA-256 obsahu v LF `826be882b9e03c41317fdb96480226aaf40abedcd0570c1aa838168d7599e77e`). Přidal ho commit `add1c72e5` (29. 10. 2026). Commit `700456a50` (19. 11. 2026) nahradil smyšlené e-mailové adresy v testech adresami na vyhrazené doméně `example.com`; tvrzení testů se nezměnila. Vznikl spolu s opravami po kontrole vlny z 28. 10. 2026. Konstanta `_min` je minuta v milisekundách. Definic: 19. Testy celkem: 12 případů.

**Platnost:** Testový kód repozitáře od `add1c72e5` (29. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-6c9c1aeba9962eab"></a>
### `_src`

**ID:** `SYMBOL-6c9c1aeba9962eab` · **Druh:** funkce · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:35–35`

```dart
String _src(String p) => File(p).readAsStringSync();
```

**Účel:** Přečte soubor aplikace jako text.

**Vstupy:** Cesta k souboru relativně ke složce `mobile/`.

**Výstup:** `String` obsahu souboru.

**Postup:** `File(cesta).readAsStringSync()`.

**Vedlejší účinky:** Čtení souboru z disku.

**Chyby a meze:** Chybějící soubor vyhodí výjimku čtení a test selže.

**Volající a návaznosti:** Testy kontroly zdrojových textů v tomto souboru.

**Čas a souběh:** Synchronní čtení.

<a id="symbol-550ba26a551ade94"></a>
### `main`

**ID:** `SYMBOL-550ba26a551ade94` · **Druh:** funkce · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:39–342`

```dart
void main() {
```

**Účel:** Registrační kořen testů kontroly po vlně z 28. 10. 2026 (opravy 29. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 skupin a 3 testy; celkem 12 případů.

**Postup:** Inicializuje testovací vazbu Flutteru. Zaregistruje pět skupin a tři samostatné testy. Úvodní komentář vyjmenuje hlídané věci: zpoždění upozornění „Syai neposílá“, pravdivost věty o ostatních hodnotách CGM, identifikátory senzoru v kódu a adresu MAC v logu, tělo chyby přihlášení v diagnostice, počet desetinných míst prahů rychlosti, limit načítání pruhu karantény, varování IOB při volbě CGM nebo glukometru a selhání zápisu Syai do databáze. Výpočet dávky, IOB, prahy, kanály, ID ani texty alarmů se podle komentáře nemění.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-72d67495e9b81184"></a>
### `main.@group:1`

**ID:** `SYMBOL-72d67495e9b81184` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:43–104`

```dart
group('R-1: hystereze id 41', () {
```

**Účel:** Skupina zpoždění upozornění id 41 (žádný živý zdroj CGM).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Lokální funkce `k` volá `BackgroundCgmService.id41Krok` s pevným počátkem příznaku. Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0c28838c16ddd7c4"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-0c28838c16ddd7c4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:62–82`

```dart
test('priznak_16_min_zobrazit_zpet_5_min_nerusit_zive_10_min_zrusit_2026_10_29', () {
```

**Účel:** Popisuje rozhodnutí o zobrazení a zrušení upozornění id 41.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Test očekává: krátce trvající příznak `nic`, déle trvající `zobrazit`, krátce znovu živý zdroj `nic`, déle živý `zrusit`; jiný příznak (token, reset, Dexcom) `zobrazit` hned. Časy jsou syntetické.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-37be33b141e62319"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-37be33b141e62319` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:84–103`

```dart
test('pozadi_a_prehled_zachovaji_prvni_cas_priznaku_2026_10_29', () {
```

**Účel:** Hlídá, že pozadí a Přehled zachovají první čas příznaku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve zdroji `background_cgm_service.dart` metoda `_checkCgmSourceDisconnected` předává čas příznaku a čas živého zdroje, používá klíč `PrefKeys.cgmId41ZiveOd` a id 41 s beze změny použitým kanálem. `dashboard_bloc.dart` zapisuje čas příznaku jen, když ještě není uložený, a úklid při přepnutí účtu maže i nový klíč.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0cfc903f476806dc"></a>
### `main.@group:2`

**ID:** `SYMBOL-0cfc903f476806dc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:107–159`

```dart
group('MD-1: „ostatní hodnoty chodí" jen z jiného zdroje a čerstvé', () {
```

**Účel:** Skupina věty „ostatní hodnoty CGM chodí“ jen při čerstvé hodnotě z jiného zdroje.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Pevný čas testu a lokální funkce `pred` (čas před daným počtem minut). Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f7e377384eb302ef"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-f7e377384eb302ef` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:111–151`

```dart
test('jen_syai_20_min_cervena_jiny_zdroj_cerstvy_zluta_2026_10_29', () {
```

**Účel:** Popisuje rozhodnutí `jineHodnotyNezSyaiChodi`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Když poslední hodnota pochází jen ze Syai, funkce vrátí `false` a text `textSyaiNedodava` pro stav `mlci` není informativní (červený pruh). Čerstvá hodnota z jiného zdroje dá `true`; starší hodnota z jiného zdroje ani chybějící údaje ne.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8dd95f43f91d9d51"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-8dd95f43f91d9d51` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:153–158`

```dart
test('prehled_pouziva_jine_nez_syai_v_obou_mistech_2026_10_29', () {
```

**Účel:** Hlídá, že Přehled používá novou funkci na obou místech.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `dashboard_bloc.dart` volá `jineHodnotyNezSyaiChodi(` dvakrát a nepoužívá dřívější předávání `nedavnaData` ani `maNedavnaCgmData(`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-98e8dba4159c8b5f"></a>
### `main.@group:3`

**ID:** `SYMBOL-98e8dba4159c8b5f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:162–217`

```dart
group('MD-2: identifikátory senzoru ⛔ v kódu, MAC maskovaně', () {
```

**Účel:** Skupina identifikátorů senzoru v kódu a adresy MAC v logu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Připraví regulární výrazy vzoru UID senzoru (bajty a text) a vzoru sériového čísla a lokální funkci `nuly` (nulové UID je povolené). Hodnoty se necitují, hledá se vzor. Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4d0d96d8135bd7fa"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-4d0d96d8135bd7fa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:178–202`

```dart
test('zadne_uid_ani_seriove_cislo_senzoru_v_lib_a_android_2026_10_29', () {
```

**Účel:** Hlídá, že v kódu aplikace ani v Androidu není UID ani sériové číslo senzoru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Projde soubory `.dart` v `lib/` a `.kt` a `.xml` v `android/app/src`; nenulové UID ani sériové číslo nesmí najít.

**Vedlejší účinky:** Čte soubory aplikace jako text.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ce7d7c682e917cd3"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-ce7d7c682e917cd3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:204–216`

```dart
test('mac_do_logu_maskovane_2026_10_29', () {
```

**Účel:** Hlídá maskování adresy MAC v logu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `maskMac` ponechá jen poslední bajt (velkými písmeny), nesmysl a `null` nahradí zástupným textem. Ovladač Libre BLE loguje adresu jen přes `maskMac`, UID bere z NFC a ladicí stránka používá `_uidZNfcSkenu()` třikrát.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0d6d202e78805bd4"></a>
### `main.@group:4`

**ID:** `SYMBOL-0d6d202e78805bd4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:220–248`

```dart
group('MD-3: chyba přihlášení do logu bez těla odpovědi', () {
```

**Účel:** Skupina chyby přihlášení v logu bez těla odpovědi.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5f87216ec8135aa0"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-5f87216ec8135aa0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:221–247`

```dart
test('kod_chyby_bez_emailu_a_vstupu_2026_10_29', () {
```

**Účel:** Hlídá kód chyby přihlášení pro log bez e-mailu a vstupu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `kodChybyPrihlaseniProLog` z validační chyby vrátí jen druh chyby (bez zadaného vstupu), krátký kód převezme, volný text nahradí `detail_text` a `null` pomlčkou. Přihlašovací stránka nevypisuje tělo odpovědi a volá tuto funkci.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-28ca1a5cbf3a5fa5"></a>
### `main.@test:1`

**ID:** `SYMBOL-28ca1a5cbf3a5fa5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:251–258`

```dart
test('md4_prahy_rychlosti_na_2_mista_2026_10_29', () {
```

**Účel:** Hlídá počet desetinných míst prahů rychlosti v upozorněních.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `mistaPrahuNotifikace` dá pro rychlost dvě místa a pro hodnotu jedno; malá rychlost se tedy nezobrazí jako nula. Stránka upozornění předává počet míst do `mmolUi`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3167efc85a3416a0"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-3167efc85a3416a0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:261–284`

```dart
testWidgets('md5_pruh_karanteny_po_3_s_nevime_2026_10_29', (tester) async {
```

**Účel:** Hlídá, že pruh karantény po limitu načítání ukáže „nevíme“.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `KarantenaPruh` s načítáním, které nikdy neskončí: hned pruh „nevíme“ chybí, po `kLimitNacitaniKaranteny` se ukáže; když výsledek přijde později, zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-0c1f8306d2228f90"></a>
### `main.@test:2`

**ID:** `SYMBOL-0c1f8306d2228f90` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:287–295`

```dart
test('md6_volba_cgm_glukometr_ma_varovani_iob_2026_10_29', () {
```

**Účel:** Hlídá varování IOB u volby CGM nebo glukometru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo `_buildGlukometrKonflikt` v `meal_insight_card.dart` obsahuje `PenUnknownIobWarning` i `KarantenaDavkyIobVarovani`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8bc6fa7a46714266"></a>
### `main.@group:5`

**ID:** `SYMBOL-8bc6fa7a46714266` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:298–341`

```dart
group('V-4: selhání zápisu Syai do DB ⛔ potichu', () {
```

**Účel:** Skupina selhání zápisu Syai do databáze, které nesmí zůstat skryté.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a2564e191602c0b6"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-a2564e191602c0b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:299–332`

```dart
test('diagnostika_od_kdy_a_kolik_pak_smazat_2026_10_29', () async {
```

**Účel:** Hlídá diagnostiku selhání zápisu Syai.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dvě selhání `SyaiDoDb.zapisDiagnostikuZapisu`: uloží se čas prvního selhání a počet z posledního pokusu a `vyberDiagnostikuSyai` přidá řádek `dbZapisSelhava`. Po úspěšném zápisu se oba klíče smažou a řádek zmizí. Oba klíče jsou v seznamu klíčů k úklidu `SyaiKlice.prefKlice`.

**Vedlejší účinky:** Mění paměťové předvolby testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b73cc012d5c7e582"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-b73cc012d5c7e582` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/kontrola_run_po_vlne_2026_10_29_test.dart:334–340`

```dart
test('preved_zapisuje_diagnostiku_a_stranka_ji_ukazuje_2026_10_29', () {
```

**Účel:** Hlídá, že převod zapisuje diagnostiku a stránka Syai ji ukazuje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `syai_do_db.dart` předává příznak chyby zápisu; `sensor_syai_page.dart` používá text `vzkSyaiDbZapisSelhava(` a klíč času selhání.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/zadne_api_constants_baseurl_mimo_server_config_2026_10_27_test.dart`

Soubor má 50 řádků (SHA-256 obsahu v LF `9d3a578e36ec2f8420b02f79817084d7a50b90e9c18f739e4990b87bde2e2081`). Přidal ho commit `e3a717d7d` (26. 10. 2026). Vznikl spolu se `ServerConfig` jako jediným zdrojem adresy serveru. Definic: 3. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `e3a717d7d` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-379e06e529fca0ce"></a>
### `main`

**ID:** `SYMBOL-379e06e529fca0ce` · **Druh:** funkce · **Zdroj:** `mobile/test/core/zadne_api_constants_baseurl_mimo_server_config_2026_10_27_test.dart:18–50`

```dart
void main() {
```

**Účel:** Registrační kořen hlídacích testů jednoho zdroje adresy serveru (27. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy. Úvodní komentář uvádí, že dřív četlo pevnou adresu z `ApiConstants.baseUrl` deset míst, takže by se do nich změna serveru nepropsala.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-93dfb5413db7f36c"></a>
### `main.@test:1`

**ID:** `SYMBOL-93dfb5413db7f36c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/zadne_api_constants_baseurl_mimo_server_config_2026_10_27_test.dart:19–35`

```dart
test('zadne_api_constants_baseurl_mimo_server_config_2026_10_27', () {
```

**Účel:** Hlídá, že `ApiConstants.baseUrl` čte jen `server_config.dart`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Projde soubory `.dart` v `lib/` kromě `lib/core/config/server_config.dart` a mimo komentáře hledá `ApiConstants.baseUrl`; nález nesmí být.

**Vedlejší účinky:** Čte soubory aplikace jako text.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a6620c2f3e3b9c19"></a>
### `main.@test:2`

**ID:** `SYMBOL-a6620c2f3e3b9c19` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/zadne_api_constants_baseurl_mimo_server_config_2026_10_27_test.dart:37–49`

```dart
test('Dio appky se napojí na ServerConfig (jedno místo pro změnu)', () {
```

**Účel:** Hlídá napojení klientů Dio na `ServerConfig`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `api_client.dart` volá `ServerConfig.pripojDio(dio);`, `injection.dart` volá `ServerConfig.pripojDio(authDio);` a `ServerConfig.nacti()` je ve zdroji před vytvořením `ApiClient`.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.
