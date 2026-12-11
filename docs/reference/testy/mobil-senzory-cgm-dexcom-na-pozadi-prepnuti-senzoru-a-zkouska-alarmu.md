# Testy mobilu: senzory CGM – Dexcom na pozadí, druhý senzor, přepnutí senzoru a účtu a zkouška alarmu

[Reference](../README.md) · [Přímé Dexcom Share na pozadí](../mobile/dexcom-prime-pozadi.md) · [Služba senzorových relací](../mobile/senzorove-relace-sluzba.md) · [Alarm: práh a opakování](../mobile/alarm-prah-a-opakovani.md)

Osm testových modulů hlídá čtení senzorů CGM ve službě na pozadí a jejich vazbu na účet. Od 3. 11. 2026 telefon čte Dexcom Share přímo i na pozadí jako Libre a vlastní server je jen záloha; přímá cesta má horní mez opakování, odklad po odmítnutém hesle sdílený s popředím a izolaci účtů. Druhý senzor, který chodí jen přes server, se dál dostane do výběru alarmu. Testy z 31. 10. a 3. 11. 2026 hlídají, že senzor jednoho účtu nezůstane jinému účtu, obnova ze serveru po přepnutí účtu nečeká a neodeslaný senzor přepnutí zablokuje. Modul z 26. 10. 2026 hlídá, kdy smí služba číst CGM bez tokenu vlastního serveru, modul z 5. 11. 2026 diagnostiku Dexcomu a modul z 10. 11. 2026 tlačítko „Vyzkoušet alarm nízké glykémie“, které jde stejnou cestou jako skutečný alarm a nic nezapíše jako skutečný alarm. Prahy alarmů se nehodnotí.

Stránka popisuje 153 definic: pomocné třídy, funkce a getter, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart`

Soubor má 170 řádků (SHA-256 obsahu v LF `113caba0a88bf7daf4f394c7377fc08a36f396ce7cd77fa96a04c28192032223`). Přidal ho commit `0f90b4244` (5. 11. 2026). Prahy, texty alarmů, výběr řady pro alarm ani pořadí cesty se nemění. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 14. Testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře od `0f90b4244` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-82ebefda53745071"></a>
### `_src`

**ID:** `SYMBOL-82ebefda53745071` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:28–29`

```dart
String _src() =>
```

**Účel:** Text zdroje služby na pozadí `lib/core/services/background_cgm_service.dart`.

**Vstupy:** Bez parametrů.

**Výstup:** `String` – celý soubor.

**Postup:** Při každém volání soubor přečte `readAsStringSync`.

**Vedlejší účinky:** Čtení souboru z disku.

**Chyby a meze:** Chybějící soubor vyhodí výjimku souborového systému.

**Volající a návaznosti:** Zdrojové testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-e664748ea0953d06"></a>
### `main`

**ID:** `SYMBOL-e664748ea0953d06` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:31–170`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 5. 11. 2026, které se týkají jen diagnostiky Dexcomu čteného přímo z telefonu: odpověď 429, Dexcom jako druhý senzor a plán cesty čtení CGM. Prahy, texty alarmů, výběr řady pro alarm ani pořadí cesty se nemění.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 9 případů.

**Postup:** Zaregistruje tři skupiny v pořadí 429, druhý senzor a plán cesty.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-34cdd83284427a2f"></a>
### `main.@group:1`

**ID:** `SYMBOL-34cdd83284427a2f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:32–74`

```dart
group('3 — 429 ⛔ „není přihlášen“', () {
```

**Účel:** Skupina: odpověď 429 (příliš mnoho dotazů) není „Dexcom není přihlášen“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e8c9ca45326a039c"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-e8c9ca45326a039c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:33–43`

```dart
test('a17_429_ma_vlastni_kod_a_neni_odmitnuti_2026_11_05', () {
```

**Účel:** Hlídá vlastní kód pro 429.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `DexcomPozadiKlient.klasifikujOdmitnuti(429, '')` vrátí `kodPrilisCasto`; výsledek s tímto kódem není odmítnutí, zatímco zámek účtu odmítnutím zůstává.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ac2132822bf40495"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-ac2132822bf40495` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:45–55`

```dart
test('a17_429_spusti_odklad_jako_drive_2026_11_05', () {
```

**Účel:** Hlídá, které kódy spustí odklad dalších dotazů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odklad spustí příliš časté dotazy, zámek i odmítnutí; chyba sítě ani `null` ne.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ed108748b1e981db"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-ed108748b1e981db` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:57–66`

```dart
test('a17_429_nerozsviti_dexcom_neni_prihlasen_2026_11_05', () async {
```

**Účel:** Hlídá, že 429 nezapíše příznak selhaného přihlášení Dexcomu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `zapisStavDexcomuPrimo` s kódem 429 nechá `PrefKeys.dexcomLoginFailedAt` prázdný, takže nenaskočí pruh ani upozornění o nepřihlášení.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9c5c879a0abb01b6"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-9c5c879a0abb01b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:68–73`

```dart
test('a17_429_ma_lidsky_popis_2026_11_05', () {
```

**Účel:** Hlídá lidský popis kódu 429 v Nastavení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `bgMonitorErrorLabel` nevrátí syrový kód, zmíní Dexcom a nemluví o hesle.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-96818c38f6120c67"></a>
### `main.@group:2`

**ID:** `SYMBOL-96818c38f6120c67` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:76–99`

```dart
group('1 — Dexcom jako 2. senzor', () {
```

**Účel:** Skupina: Dexcom jako druhý senzor vedle zdravé cesty Libre.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-42949e77eaee57a5"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-42949e77eaee57a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:77–91`

```dart
test('a17_selhani_druheho_senzoru_neprepise_diagnostiku_2026_11_05', () {
```

**Účel:** Hlídá, že selhání druhého senzoru nepřepíše diagnostiku hlavní cesty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `zapsatSelhaniDexcomuDoDiagnostiky` vrátí `false` pro druhý senzor a `true`, když je Dexcom hlavní cestou (chyba zůstane vidět).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-16e3aaf9395c3a95"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-16e3aaf9395c3a95` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:93–98`

```dart
test('a17_smycka_vola_druhy_senzor_s_priznakem_2026_11_05', () {
```

**Účel:** Zdrojový test volání druhého senzoru s příznakem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Smyčka volá `nactiDexcomPrimo(alarmExtra, druhySenzor: true)` a `zapsatSelhaniDexcomuDoDiagnostiky(`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-eba599a94cbaea76"></a>
### `main.@group:3`

**ID:** `SYMBOL-eba599a94cbaea76` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:101–169`

```dart
group('2 — plán cesty (čistá funkce)', () {
```

**Účel:** Skupina plánu cesty čtení CGM jako čisté funkce.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy nad `BackgroundCgmService.planCestyCgm`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0c3bff334e0dc8f5"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-0c3bff334e0dc8f5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:102–127`

```dart
test('a17_plan_bez_libre_v_telefonu_2026_11_05', () {
```

**Účel:** Hlídá plán bez údajů Libre v telefonu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dexcom přímo a server → Dexcom přímo, pak server; jen server → server; jen Dexcom → Dexcom přímo.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-22ceab3ee1b647e0"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-22ceab3ee1b647e0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:129–150`

```dart
test('a17_plan_s_libre_v_telefonu_2026_11_05', () {
```

**Účel:** Hlídá plán s údaji Libre v telefonu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** LibreLinkUp, Dexcom a server → LibreLinkUp, server (záloha), Dexcom přímo; jen LibreLinkUp → LibreLinkUp.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-229ce9d3ca4ca4ff"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-229ce9d3ca4ca4ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/a17_k6_5_dexcom_diagnostika_2026_11_05_test.dart:152–168`

```dart
test('a17_smycka_dodrzuje_poradi_planu_2026_11_05', () {
```

**Účel:** Zdrojový test, že smyčka dodržuje pořadí plánu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Ve větvi bez Libre stojí `nactiDexcomPrimo(readings)` před `pullFromServer()`; s Libre jde za sebou `guardLluFetch(`, `fallbackToServer(lluFailure)` a `nactiDexcomPrimo(readings)`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart`

Soubor má 632 řádků (SHA-256 obsahu v LF `e6c5af3efdfc0080d0df52c04659536f0de95f6e1cb9d0c70670acef96ecaa98`). Přidal ho commit `488b56866` (3. 11. 2026) a naposledy ho změnil `0f90b4244` (5. 11. 2026). Konstanty `_udajeA` a `_udajeB` jsou syntetické přihlašovací údaje; skutečný účet ani síť se nepoužívá. Třídy `_DexcomNaOko` a `_DioDexcom` jsou náhradní Dexcom Share pro pozadí a pro popředí. Definic: 45. Testy celkem: 28 případů.

**Platnost:** Testový kód repozitáře od `488b56866` (3. 11. 2026), naposledy změněný v `0f90b4244` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování z commitu vzniku obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Změnu testu i chování z `0f90b4244` (5. 11. 2026) obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`).

<a id="symbol-2147fd933af282e3"></a>
### `_DexcomNaOko`

**ID:** `SYMBOL-2147fd933af282e3` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:53–108`

```dart
class _DexcomNaOko {
```

**Účel:** Náhradní Dexcom Share pro klienta na pozadí: odpovídá na tři druhy požadavků bez sítě a počítá je.

**Vstupy:** Bez parametrů; pole: počítadla `krok1`, `krok2`, `cteni`, seznamy adres a těl požadavků, volitelná odpověď nebo výjimka přihlášení, množina vypršelých relací, příznak `vseVyprsi` a tělo čtení `teloCteni`.

**Výstup:** Objekt, jehož `klient()` vrací `MockClient` balíčku `http`.

**Postup:** Stav nastavuje test kaskádou (`..teloCteni = …`). Čítač `_n` číslování relací je soukromé pole.

**Vedlejší účinky:** Jen paměť.

**Chyby a meze:** Bez kontrol vstupu.

**Volající a návaznosti:** Funkce `nacti` a testy v `main`.

**Čas a souběh:** Jen v paměti jednoho testu.

<a id="symbol-a56382b331c90291"></a>
### `_DexcomNaOko.klient`

**ID:** `SYMBOL-a56382b331c90291` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:77–105`

```dart
MockClient klient() => MockClient((req) async {
```

**Účel:** Vrátí `MockClient`, který napodobí přihlášení a čtení Dexcom Share.

**Vstupy:** Bez parametrů.

**Výstup:** `MockClient`.

**Postup:** Každý požadavek zapíše adresu a tělo. Cesta prvního kroku přihlášení vrátí syntetické ID účtu. Druhý krok vyhodí nastavenou výjimku, vrátí nastavenou odpověď, nebo vytvoří novou syntetickou relaci (při `vseVyprsi` ji hned označí jako vypršelou). Čtení s chybějící nebo vypršelou relací vrátí 500 s kódem `SessionIdNotFound`, jinak `teloCteni`. Ostatní cesty vrátí 404.

**Vedlejší účinky:** Mění počítadla a seznamy objektu.

**Chyby a meze:** Nastavená výjimka přihlášení se propaguje do klienta.

**Volající a návaznosti:** `DexcomPozadiKlient.nacti` přes funkci `nacti`.

**Čas a souběh:** Asynchronní obsluha požadavků.

<a id="symbol-bb0d08315038c0c7"></a>
### `_DexcomNaOko.pozadavku`

**ID:** `SYMBOL-bb0d08315038c0c7` · **Druh:** getter · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:107–107`

```dart
int get pozadavku => uri.length;
```

**Účel:** Počet všech požadavků na náhradní Dexcom.

**Vstupy:** Bez parametrů.

**Výstup:** `int` – délka seznamu adres.

**Postup:** `uri.length`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy odkladu, horní meze a izolace účtů.

**Čas a souběh:** Synchronní.

<a id="symbol-e7396dbd24dc3c2b"></a>
### `_dvaBody`

**ID:** `SYMBOL-e7396dbd24dc3c2b` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:111–118`

```dart
String _dvaBody(DateTime ted) {
```

**Účel:** Syntetické tělo čtení Dexcom Share se dvěma body (minutu a šest minut před `ted`).

**Vstupy:** `DateTime ted`.

**Výstup:** `String` – JSON pole se dvěma objekty `WT` (`Date(ms)`), `Value` v mg/dL a `Trend`.

**Postup:** Sestaví seznam a zakóduje `jsonEncode`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-e75a4dce66dbbce2"></a>
### `main`

**ID:** `SYMBOL-e75a4dce66dbbce2` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:120–590`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 3. 11. 2026: telefon čte Dexcom Share přímo i ve službě na pozadí jako Libre a vlastní server je jen záloha; k tomu horní mez opakování, odklad po odmítnutí a izolace účtů.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 8 skupin; celkem 28 případů.

**Postup:** Konstanty `_udajeA` a `_udajeB` jsou syntetické přihlašovací údaje dvou účtů (skutečný účet se nepoužívá, HTTP je náhradní). Před každým testem vyprázdní prefs, nastaví pevný čas 3. 11. 2026 3:00 UTC a zapomene relaci klienta. Lokální funkce `nacti` volá `DexcomPozadiKlient.nacti` s údaji, prefs, náhradním klientem, volitelnou kontrolou `smiPrihlasit` a pevnými hodinami. Zaregistruje osm skupin. Prahy alarmů se nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b88d56c4252b0dc4"></a>
### `_DioDexcom`

**ID:** `SYMBOL-b88d56c4252b0dc4` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:593–632`

```dart
class _DioDexcom implements HttpClientAdapter {
```

**Účel:** Náhradní adaptér Dio pro službu Dexcom Share v popředí.

**Vstupy:** Bez parametrů; pole `pokusyLogin`, množina vypršelých relací a soukromý čítač.

**Výstup:** Instance `HttpClientAdapter`.

**Postup:** Vzor převzatý z dřívějšího testu Dexcomu; odpovídá na tři cesty Dexcom Share.

**Vedlejší účinky:** Jen paměť.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Skupina sdíleného odkladu popředí a pozadí.

**Čas a souběh:** Asynchronní `fetch`.

<a id="symbol-91b6ef0bdf7d447c"></a>
### `_DioDexcom.fetch`

**ID:** `SYMBOL-91b6ef0bdf7d447c` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:599–620`

```dart
Future<ResponseBody> fetch(RequestOptions options, Stream<Uint8List>? requestStream, Future<void>? cancelFuture) async {
```

**Účel:** Odpověď adaptéru na požadavek služby v popředí.

**Vstupy:** `RequestOptions options`, proud těla a budoucnost zrušení (nepoužité).

**Výstup:** `Future<ResponseBody>`.

**Postup:** První krok přihlášení vrátí syntetické ID účtu; druhý krok zvýší `pokusyLogin` a vrátí novou relaci `sesA<n>`; čtení s chybějící nebo vypršelou relací vrátí 500 s `SessionIdNotFound`, jinak prázdné pole. Ostatní cesty 404.

**Vedlejší účinky:** Zvýší počítadla.

**Chyby a meze:** Žádné výjimky.

**Volající a návaznosti:** `DexcomShareService` v testech popředí.

**Čas a souběh:** Asynchronní.

<a id="symbol-ff3bd45ff5a35f88"></a>
### `_DioDexcom._odpoved`

**ID:** `SYMBOL-ff3bd45ff5a35f88` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:622–628`

```dart
ResponseBody _odpoved(int status, String telo) => ResponseBody.fromString(telo, status, headers: <String, List<String>>{
```

**Účel:** Sestaví odpověď Dio s JSON hlavičkou.

**Vstupy:** `int status`, `String telo`.

**Výstup:** `ResponseBody`.

**Postup:** `ResponseBody.fromString` s typem obsahu `application/json`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `fetch`.

**Čas a souběh:** Synchronní.

<a id="symbol-c5aa690df87e2ff3"></a>
### `_DioDexcom.close`

**ID:** `SYMBOL-c5aa690df87e2ff3` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:631–631`

```dart
void close({bool force = false}) {}
```

**Účel:** Zavření adaptéru bez účinku.

**Vstupy:** `force` (nepoužitý).

**Výstup:** Nic.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dio při ukončení.

**Čas a souběh:** Synchronní.

<a id="symbol-f922db5d684b9f71"></a>
### `main.@group:1`

**ID:** `SYMBOL-f922db5d684b9f71` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:146–186`

```dart
group('T1 parsování odpovědi Share (stejná pravidla jako popředí)', () {
```

**Účel:** Skupina parsování odpovědi Dexcom Share podle stejných pravidel jako v popředí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy nad `DexcomPozadiKlient.parsujCteni`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-71cea557568f82cf"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-71cea557568f82cf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:147–162`

```dart
test('T1-1 dva body mg/dL ⇒ mmol/L, UTC čas, dexcom_{epoch}, newest-first', () {
```

**Účel:** Hlídá převod dvou bodů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek má dva body, nejnovější první, hodnotu převedenou z mg/dL, zdroj `dexcom_share`, klíč `dexcom_` + sekundy a čas UTC oříznutý na sekundy.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-61150c4425599a26"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-61150c4425599a26` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:164–169`

```dart
test('T1-2 rozbitá odpověď ⇒ null (kód), ⛔ výjimka; prázdná ⇒ []', () {
```

**Účel:** Hlídá rozbitou a prázdnou odpověď.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** HTML nebo objekt místo pole dá `null` (kód chyby, ne výjimku); prázdné tělo a prázdné pole dají prázdný seznam.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-eb077d9fca701998"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-eb077d9fca701998` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:171–185`

```dart
test('T1-3 neplatné hodnoty a body > 15 min v budoucnosti se zahodí', () {
```

**Účel:** Hlídá zahození neplatných hodnot a bodů víc než 15 minut v budoucnosti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z pěti bodů (nulová a nesmyslně vysoká hodnota, nečitelný čas, budoucí čas, platný bod v zápisu `/Date(…+0000)/`) projde jen poslední.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1f5974e56f83ee22"></a>
### `main.@group:2`

**ID:** `SYMBOL-1f5974e56f83ee22` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:188–201`

```dart
group('T10 oblasti ⇒ oficiální hosty Dexcom Share (shodné s popředím)', () {
```

**Účel:** Skupina oblastí účtu a hostitelů Dexcom Share.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-05494490d4d5b4b6"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-05494490d4d5b4b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:189–200`

```dart
test('ous / us / jp / neznámá ⇒ ous', () {
```

**Účel:** Hlídá výběr hostitele podle oblasti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `hostProOblast` vrací oficiální hostitele Dexcom Share pro oblasti `ous`, `us` a `jp`; neznámá oblast i `null` vedou na hostitele oblasti `ous`. Shodují se s popředím.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-86814952eb874291"></a>
### `main.@group:3`

**ID:** `SYMBOL-86814952eb874291` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:203–298`

```dart
group('T1 / T2 přímé čtení na pozadí', () {
```

**Účel:** Skupina přímého čtení na pozadí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Zaregistruje sedm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c43855c95e95c26f"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-c43855c95e95c26f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:204–224`

```dart
test('T2-1 přihlášení + čtení ⇒ 2 body, jen hosty Dexcomu, krátké okno', () async {
```

**Účel:** Hlídá úspěšné přihlášení a čtení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek je úspěch se dvěma body; proběhne po jednom požadavku každého druhu, všechny jen na hostitele Dexcom Share přes HTTPS (údaje nikam jinam). Čtení žádá okno 60 minut a nejvýš 12 bodů a tělo přihlášení nese stejný identifikátor aplikace jako popředí.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9b40dcc362aff38e"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-9b40dcc362aff38e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:226–234`

```dart
test('T2-2 další cyklus použije session z paměti (⛔ nové přihlášení)', () async {
```

**Účel:** Hlídá opakované použití relace z paměti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Druhé čtení se nepřihlašuje znovu: jedno přihlášení, dvě čtení.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-115b938a7581cb32"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-115b938a7581cb32` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:236–245`

```dart
test('T2-3 vypršelá session ⇒ JEDNO přihlášení + jedno čtení navíc', () async {
```

**Účel:** Hlídá obnovu po vypršení relace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po označení relace jako vypršelé proběhne právě jedno nové přihlášení a jedno čtení navíc.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8c6e8289dc2b2ef9"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-8c6e8289dc2b2ef9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:247–259`

```dart
test('T2-4 K-F9D-1 horní mez: session hned zase neplatná ⇒ konec cyklu ' '(≤ 1 přihlášení, ≤ 2 čtení, ⛔ smyčka)', () async {
```

**Účel:** Hlídá horní mez opakování v jednom cyklu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Když každá nová relace hned vyprší, cyklus skončí neúspěchem s kódem `kodRelace`, počet přihlášení je `maxPrihlaseniZaCyklus`, čtení nejvýš `maxCteniZaCyklus` a požadavků nejvýš čtyři.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1d1e023cf728e0b8"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-1d1e023cf728e0b8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:261–268`

```dart
test('T2-5 prázdná odpověď ⇒ dexcom_no_data (⛔ stará hodnota jako nová)', () async {
```

**Účel:** Hlídá prázdnou odpověď.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdné pole dá neúspěch s kódem `kodBezDat` a žádné body (stará hodnota se nevydává za novou).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-02550a2a5d0c21fd"></a>
### `main.@group:3.@test:6`

**ID:** `SYMBOL-02550a2a5d0c21fd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:270–277`

```dart
test('T2-6 výpadek Dexcomu HTTP 503 ⇒ kód, ⛔ výjimka ven', () async {
```

**Účel:** Hlídá výpadek Dexcomu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď 503 při přihlášení dá kód `dexcom_http_503` bez výjimky a nezapočítá se jako odmítnuté heslo (žádný odklad).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-cc0875695a4a35e4"></a>
### `main.@group:3.@test:7`

**ID:** `SYMBOL-cc0875695a4a35e4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:279–297`

```dart
test('T2-7 Dexcom-only bez NAŠEHO serveru má lokální zdroj (dřív ⛔)', () {
```

**Účel:** Hlídá, že Dexcom čtený přímo je místní zdroj.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `maLokalniZdrojCgm` je `true` jen s Dexcomem přímo; bez Libre, Syai i Dexcomu `false` jako dřív.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-27ec96ec744618de"></a>
### `main.@group:4`

**ID:** `SYMBOL-27ec96ec744618de` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:300–393`

```dart
group('T6 odklad po odmítnutí (K-F9D-1), síť bez odkladu (Z-5)', () {
```

**Účel:** Skupina odkladu po odmítnutí a chování při výpadku sítě.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-de6bc4c9eb990e6e"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-de6bc4c9eb990e6e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:301–308`

```dart
test('T6-1 délka odkladu 5 → 10 → 20 → 30 min (strop)', () {
```

**Účel:** Hlídá délku odkladu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `DexcomOdklad.delka` dá pro 0 až 4 odmítnutí 0, 5, 10, 20 a 30 minut a pro velký počet strop `maxOdklad`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3b334a29a1ccac15"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-3b334a29a1ccac15` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:310–330`

```dart
test('T6-2 klasifikace odmítnutí (kódy Dexcomu)', () {
```

**Účel:** Hlídá klasifikaci odmítnutí podle kódu Dexcomu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Neplatné heslo → `kodOdmitnuto`; překročený počet pokusů → `kodZamek`; 429 → `kodPrilisCasto` (od 5. 11. 2026); 503 a 504 → `null`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-548fd23f3ed35281"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-548fd23f3ed35281` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:332–359`

```dart
test('T6-3 ⭐ odmítnuté heslo ⇒ další cyklus ⛔ přihlášení (odklad), ' 'po odkladu zase pokus, druhé odmítnutí ⇒ 10 min', () async {
```

**Účel:** Hlídá odklad po odmítnutém hesle a jeho prodloužení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Přihlášení vrátí nulové ID relace (odmítnuto). Po 4 minutách další cyklus vrátí `kodOdklad`, nepočítá se jako chyba a na Dexcom nic nepošle. Po 6 minutách proběhne nový pokus, znovu odmítnutý, a počet odmítnutí je 2; o 9 minut později je stále odklad.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8eaf4a6284102a2a"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-8eaf4a6284102a2a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:361–372`

```dart
test('T6-4 výpadek sítě ⇒ dexcom_sit, ⛔ odklad (další cyklus zkusí hned)', () async {
```

**Účel:** Hlídá, že výpadek sítě odklad nespustí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výjimka spojení dá `kodSit` a odklad neplatí; po 5 minutách se síť vrátí a čtení uspěje.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6314003a44b65056"></a>
### `main.@group:4.@test:5`

**ID:** `SYMBOL-6314003a44b65056` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:374–383`

```dart
test('T6-5 úspěšné přihlášení odklad vynuluje', () async {
```

**Účel:** Hlídá vynulování odkladu po úspěšném přihlášení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po úspěchu jsou počet i čas odmítnutí v prefs prázdné.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6e460a512175846f"></a>
### `main.@group:4.@test:6`

**ID:** `SYMBOL-6e460a512175846f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:385–392`

```dart
test('T6-6 hodiny dozadu (čas odmítnutí v budoucnosti) ⇒ ⛔ věčný odklad', () async {
```

**Účel:** Hlídá, že čas odmítnutí v budoucnosti (hodiny šly dozadu) nevytvoří věčný odklad.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `jeVOdkladu` vrátí `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-749b088d287a6edf"></a>
### `main.@group:5`

**ID:** `SYMBOL-749b088d287a6edf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:395–441`

```dart
group('T7 izolace účtů', () {
```

**Účel:** Skupina izolace účtů.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5f24fca27615dff9"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-5f24fca27615dff9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:396–402`

```dart
test('T7-1 účet se změnil ⇒ ⛔ přihlášení starými údaji, ⛔ dotaz', () async {
```

**Účel:** Hlídá, že po změně účtu se klient nepřihlásí starými údaji.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S `smiPrihlasit` vracejícím `false` je kód `kodUcetZmenen` a neodejde žádný požadavek.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a0ea6ec2cb138a40"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-a0ea6ec2cb138a40` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:404–412`

```dart
test('T7-2 session účtu A se ⛔ použije pro údaje B', () async {
```

**Účel:** Hlídá, že relace účtu A se nepoužije pro údaje účtu B.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po čtení s údaji B proběhne druhé přihlášení; relace A zmizí a existuje relace B.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3d5536f5c2df8c55"></a>
### `main.@group:5.@test:3`

**ID:** `SYMBOL-3d5536f5c2df8c55` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:414–440`

```dart
test('T7-3 údaje z trezoru: jen připojený Dexcom, chyba ⇒ null', () async {
```

**Účel:** Hlídá načtení údajů z trezoru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se syntetickým připojeným Dexcomem bez oblasti vrátí `nactiUdaje` údaje s oblastí `ous` a jejich textový zápis neobsahuje heslo. Nepřipojený Dexcom a nečitelný trezor dají `null` (cesta přes server jako dřív).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1388f7472935afd9"></a>
### `main.@group:6`

**ID:** `SYMBOL-1388f7472935afd9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:443–486`

```dart
group('T5 dedup: tentýž bod z telefonu i ze serveru ⇒ 1 alarm', () {
```

**Účel:** Skupina odstranění dvojího alarmu: tentýž bod z telefonu i ze serveru vede k jednomu vyhodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ca23a081eea1cffc"></a>
### `main.@group:6.@test:1`

**ID:** `SYMBOL-ca23a081eea1cffc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:444–485`

```dart
test('přímé body Dexcomu jdou do TÉŽE brány jako popředí a server', () async {
```

**Účel:** Hlídá, že přímé body Dexcomu jdou do téže brány jako body z popředí a ze serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výběr řady z přímých bodů má zdroj `DexcomShareService.alarmSourceId`. `acceptAlarmReading` bod z pozadí přijme, tentýž bod ze stejného zdroje podruhé odmítne a novější bod o 5 minut později znovu přijme.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8347e1919f13e10a"></a>
### `main.@group:7`

**ID:** `SYMBOL-8347e1919f13e10a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:488–544`

```dart
group('DK11 stav přímé cesty je vidět', () {
```

**Účel:** Skupina viditelnosti stavu přímé cesty.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy nad `zapisStavDexcomuPrimo` a `bgMonitorErrorLabel`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3b15dff7c0ab9aea"></a>
### `main.@group:7.@test:1`

**ID:** `SYMBOL-3b15dff7c0ab9aea` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:489–498`

```dart
test('odmítnuté heslo ⇒ příznak „Dexcom není přihlášen" (banner, id 41)', () async {
```

**Účel:** Hlídá příznak „Dexcom není přihlášen“ po odmítnutém hesle.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `PrefKeys.dexcomLoginFailedAt` dostane čas cyklu (pruh a upozornění 41).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b98c82507df50b7f"></a>
### `main.@group:7.@test:2`

**ID:** `SYMBOL-b98c82507df50b7f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:500–507`

```dart
test('výpadek sítě ⇒ ⛔ tvrdit „špatné heslo"', () async {
```

**Účel:** Hlídá, že výpadek sítě netvrdí špatné heslo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Příznak zůstane prázdný.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-358c1c7eb89cb1dc"></a>
### `main.@group:7.@test:3`

**ID:** `SYMBOL-358c1c7eb89cb1dc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:509–523`

```dart
test('úspěch ⇒ zhasne příznak a kód dexcom_*, ⛔ cizí kód (token)', () async {
```

**Účel:** Hlídá, že úspěch zhasne příznak a vlastní kód chyby, ne cizí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úspěšné čtení smaže příznak a kód `dexcom_odmitnuto`; kód `no_backend_token` jiné cesty ponechá.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0dfd4b843fe4d867"></a>
### `main.@group:7.@test:4`

**ID:** `SYMBOL-0dfd4b843fe4d867` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:525–543`

```dart
test('každý kód přímé cesty má lidský popis (⛔ holý kód)', () {
```

**Účel:** Hlídá, že každý kód přímé cesty má lidský popis.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Cyklus přes jedenáct kódů: popis není syrový kód a zmiňuje Dexcom.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:7`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-73e4635208186efd"></a>
### `main.@group:8`

**ID:** `SYMBOL-73e4635208186efd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:546–589`

```dart
group('F popředí sdílí odklad s pozadím (T6)', () {
```

**Účel:** Skupina sdíleného odkladu mezi popředím a pozadím.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy nad `DexcomShareService` s náhradním adaptérem `_DioDexcom`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-41b0ea2535b93508"></a>
### `main.@group:8.@test:1`

**ID:** `SYMBOL-41b0ea2535b93508` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:547–562`

```dart
test('F-1 ⭐ pozadí zaznamenalo odmítnuté heslo ⇒ popředí se ⛔ ' 'přihlašuje (dřív: další pokus hned)', () async {
```

**Účel:** Hlídá, že odklad zaznamenaný pozadím zastaví přihlašování v popředí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po přihlášení v popředí relace vyprší a pozadí zaznamená odmítnutí; jedno kolo dotazování se nepřihlásí znovu (všichni čtenáři téhož účtu sdílejí odklad kvůli zámku účtu).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:8`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b6ea6fe0fb1247ff"></a>
### `main.@group:8.@test:2`

**ID:** `SYMBOL-b6ea6fe0fb1247ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:564–577`

```dart
test('F-2 bez odkladu se popředí po vypršení session přihlásí jako dřív', () async {
```

**Účel:** Hlídá, že bez odkladu se popředí po vypršení relace přihlásí jako dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Počet přihlášení vzroste a služba je přihlášená.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:8`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9310031c8807d612"></a>
### `main.@group:8.@test:3`

**ID:** `SYMBOL-9310031c8807d612` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/dexcom_pozadi_r1c_2026_11_03_test.dart:579–588`

```dart
test('F-3 úspěšné ruční připojení odklad pozadí vynuluje', () async {
```

**Účel:** Hlídá, že úspěšné ruční připojení odklad pozadí vynuluje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `connect` je počet odmítnutí v prefs prázdný.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:8`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart`

Soubor má 139 řádků (SHA-256 obsahu v LF `22dcc439e47f05319109c6a241466eabaa3beec3e37a8d3649590e38bed7989c`). Přidal ho commit `ef9f5a2cd` (3. 11. 2026). Konstanty `libreApi`, `dexcomShare`, `preferDexcom`, `preferLibre` a čas `now` jsou na úrovni souboru. Definic: 11. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `ef9f5a2cd` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-9cc935da421bc436"></a>
### `bod`

**ID:** `SYMBOL-9cc935da421bc436` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:33–41`

```dart
Map<String, dynamic> bod(String source, double value, int minutesAgo) {
```

**Účel:** Syntetický bod glykémie jako mapa pro výběr řady alarmu.

**Vstupy:** `String source`, `double value`, `int minutesAgo`.

**Výstup:** `Map<String, dynamic>` s poli `value`, `timestamp` (ISO 8601), `source` a `idempotency_key` (zdroj + sekundy).

**Postup:** Čas je `minutesAgo` minut před pevným časem `now` (3. 11. 2026 3:00 UTC).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-c2a2fda45047b2b2"></a>
### `main`

**ID:** `SYMBOL-c2a2fda45047b2b2` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:43–139`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 3. 11. 2026: když telefon čte Dexcom přímo, musí do výběru alarmu dál vstoupit i druhý senzor, který chodí jen přes server.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 7 případů.

**Postup:** Konstanty souboru: hodnoty zdrojů `libreApi` a `dexcomShare`, priority `preferDexcom` a `preferLibre` a pevný čas `now`. Proměnná `dexcomPrimo` jsou tři čerstvé body Dexcomu. Zaregistruje dvě skupiny. Prahy se nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7bc699a25f24534b"></a>
### `main.@group:1`

**ID:** `SYMBOL-7bc699a25f24534b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:50–94`

```dart
group('K6-1 (a) dotáhnout server po Dexcomu přímo?', () {
```

**Účel:** Skupina: má se po úspěchu Dexcomu přímo ještě stáhnout server?

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy nad `BackgroundCgmService.dotahnoutServerPoDexcomuPrimo`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1f2ced03b2a15e5f"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-1f2ced03b2a15e5f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:51–60`

```dart
test('k6_1_priorita_dexcom_cerstvy_dexcom_server_netreba_2026_11_03', () {
```

**Účel:** Hlídá, že s prioritou Dexcomu a čerstvým Dexcomem server netřeba.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-060a865898a6e675"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-060a865898a6e675` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:62–71`

```dart
test('k6_1_priorita_libre_server_ano_2026_11_03', () {
```

**Účel:** Hlídá stažení serveru s prioritou Libre.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek `true`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a31301f69faf5a2d"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-a31301f69faf5a2d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:73–82`

```dart
test('k6_1_rezim_nejnovejsi_server_ano_2026_11_03', () {
```

**Účel:** Hlídá stažení serveru ve výchozím režimu „nejnovější“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek `true`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-fae111a1f0a2fb27"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-fae111a1f0a2fb27` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:84–93`

```dart
test('k6_1_priorita_dexcom_ale_dexcom_stary_server_ano_2026_11_03', () {
```

**Účel:** Hlídá stažení serveru, když je Dexcom s prioritou starý.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S jediným bodem Dexcomu starým 40 minut je výsledek `true`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-43ba8801c3aa4c78"></a>
### `main.@group:2`

**ID:** `SYMBOL-43ba8801c3aa4c78` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:96–138`

```dart
group('K6-1 (b) výběr alarmu: Dexcom přímo + Libre ze serveru', () {
```

**Účel:** Skupina výběru alarmu z bodů Dexcomu přímo a Libre ze serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Proměnná skupiny `libreZeServeru` jsou dva syntetické body Libre. Zaregistruje tři testy nad `selectAlarmSeries`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-581d75e9a4007275"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-581d75e9a4007275` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:102–117`

```dart
test('k6_1_nejnovejsi_oba_senzory_jsou_cile_alarmu_2026_11_03', () {
```

**Účel:** Hlídá, že bez priority jsou cílem alarmu oba čerstvé senzory.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výběr má dva cíle alarmu a aspoň jeden má nejnovější hodnotu pod výchozí spodní mezí `PrefKeys.defaultLowThreshold`, takže hodnota ze serveru dojde k prahům.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e0204c56b6e78490"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-e0204c56b6e78490` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:119–127`

```dart
test('k6_1_priorita_libre_vybere_libre_ze_serveru_2026_11_03', () {
```

**Účel:** Hlídá, že s prioritou Libre se vybere Libre ze serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj výběru je `libre_linkup` a nejnovější hodnota odpovídá poslednímu bodu Libre.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5e6ef4cbc685fdcc"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-5e6ef4cbc685fdcc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/r1c_druhy_senzor_ze_serveru_2026_11_03_test.dart:129–137`

```dart
test('k6_1_server_nedodal_alarm_jen_z_dexcomu_2026_11_03', () {
```

**Účel:** Hlídá, že bez dat ze serveru hlídá alarm Dexcom.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jen s body Dexcomu a prioritou Libre je zdroj výběru `dexcom_share`; nic neztichne.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/run5_nal3_senzor_po_prepnuti_prestavka_2026_11_03_test.dart`

Soubor má 83 řádků (SHA-256 obsahu v LF `66613598df6b48bedfa40d357fb5963df24469c161ed139095db08d41dd39fbf`). Přidal ho commit `5b19dbe70` (3. 11. 2026). Konstanty `_eva` a `_jan` jsou syntetická čísla dvou účtů. Definic: 5. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `5b19dbe70` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-c997e99925941063"></a>
### `_MockSensorApi`

**ID:** `SYMBOL-c997e99925941063` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/run5_nal3_senzor_po_prepnuti_prestavka_2026_11_03_test.dart:24–24`

```dart
class _MockSensorApi extends Mock implements SensorSessionsApiClient {}
```

**Účel:** Náhradní klient senzorových relací na serveru (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `SensorSessionsApiClient`.

**Postup:** Prázdná třída; odpovědi nastaví `when` v testu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-bea0e7952e8c547b"></a>
### `_januvNaServeru`

**ID:** `SYMBOL-bea0e7952e8c547b` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/run5_nal3_senzor_po_prepnuti_prestavka_2026_11_03_test.dart:29–38`

```dart
Map<String, dynamic> _januvNaServeru() => <String, dynamic>{
```

**Účel:** Syntetická relace senzoru druhého účtu tak, jak ji vrací server.

**Vstupy:** Bez parametrů.

**Výstup:** `Map<String, dynamic>` – relace `jan-libre3` typu `libre3` zahájená před dvěma dny, 14 dní, zdroj `manual`.

**Postup:** Sestaví mapu; čas zahájení počítá od aktuálního času.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-1a0cafe022d8731c"></a>
### `main`

**ID:** `SYMBOL-1a0cafe022d8731c` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/run5_nal3_senzor_po_prepnuti_prestavka_2026_11_03_test.dart:40–83`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 3. 11. 2026: po přepnutí účtu obnova senzorů ze serveru nečeká šest hodin, ale v rámci jednoho účtu přestávka platí dál.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Konstanty `_eva` a `_jan` jsou syntetická čísla dvou účtů. Před každým testem vyprázdní `SharedPreferences`, nastaví aktivní první účet, server zprvu nic nevrací a sestaví `SensorSessionService` s náhradním klientem. Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-99565769a6fdebf3"></a>
### `main.@test:1`

**ID:** `SYMBOL-99565769a6fdebf3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/run5_nal3_senzor_po_prepnuti_prestavka_2026_11_03_test.dart:60–75`

```dart
test('po_prepnuti_uctu_obnova_nepocka_6_h_2026_11_03', () async {
```

**Účel:** Hlídá, že po přepnutí účtu se obnova ze serveru zeptá hned.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První `pullIfEmpty` pro prázdný server vrátí 0 (začne přestávka). Po nové generaci přihlášení, přepnutí na druhý účet a smazání seznamu a vlastníka v prefs vrátí server relaci druhého účtu; `pullIfEmpty` vrátí 1 a aktivní relace je právě ta.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-2887e40fec8bcf19"></a>
### `main.@test:2`

**ID:** `SYMBOL-2887e40fec8bcf19` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/run5_nal3_senzor_po_prepnuti_prestavka_2026_11_03_test.dart:77–82`

```dart
test('stejny_ucet_prestavka_plati_dal_2026_11_03', () async {
```

**Účel:** Hlídá, že v rámci téhož účtu přestávka platí dál.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Druhé `pullIfEmpty` vrátí 0 i s novou relací na serveru; s `force: true` vrátí 1.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart`

Soubor má 208 řádků (SHA-256 obsahu v LF `3c783ee1b3e2a61c37e3cb2363c8b10c33dda52b9460b341b67346a8ece4e887`). Přidal ho commit `1d4fc0e26` (31. 10. 2026). Konstanty `_eva` a `_jan` jsou syntetická čísla dvou účtů na sdíleném telefonu; seznamy senzorů jsou vymyšlená data. Definic: 20. Testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře od `1d4fc0e26` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-0bb822d7f8881d93"></a>
### `_MockSensorApi`

**ID:** `SYMBOL-0bb822d7f8881d93` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:31–31`

```dart
class _MockSensorApi extends Mock implements SensorSessionsApiClient {}
```

**Účel:** Náhradní klient senzorových relací na serveru (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `SensorSessionsApiClient`.

**Postup:** Prázdná třída; odpovědi nastaví `when` v testu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail.

**Volající a návaznosti:** Testy pojistky vlastníka.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-5f3d6a995b8be23d"></a>
### `_TrezorVPameti`

**ID:** `SYMBOL-5f3d6a995b8be23d` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:33–63`

```dart
class _TrezorVPameti implements FlutterSecureStorage {
```

**Účel:** Náhradní zabezpečené úložiště v paměti pro úklid při přepnutí účtu.

**Vstupy:** Bez parametrů; pole `data` je mapa klíč → hodnota.

**Výstup:** Instance `FlutterSecureStorage` s implementovaným čtením a mazáním.

**Postup:** Implementuje rozhraní; ostatní metody propadnou do `noSuchMethod`.

**Vedlejší účinky:** Jen paměť.

**Chyby a meze:** Neimplementované metody vyhodí `NoSuchMethodError`.

**Volající a návaznosti:** Test úklidu přepnutí účtu.

**Čas a souběh:** Asynchronní metody.

<a id="symbol-7b2650f04edcbdfa"></a>
### `_TrezorVPameti.read`

**ID:** `SYMBOL-7b2650f04edcbdfa` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:37–46`

```dart
Future<String?> read({
```

**Účel:** Přečte hodnotu klíče z paměti.

**Vstupy:** `key` a nepoužité volby platforem.

**Výstup:** `Future<String?>` – hodnota, nebo `null`.

**Postup:** Vrátí `data[key]`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AccountSwitchCleanup.smazOsobniNastaveni`.

**Čas a souběh:** Asynchronní.

<a id="symbol-919ce3ce70961b3c"></a>
### `_TrezorVPameti.delete`

**ID:** `SYMBOL-919ce3ce70961b3c` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:49–59`

```dart
Future<void> delete({
```

**Účel:** Smaže klíč z paměti.

**Vstupy:** `key` a nepoužité volby platforem.

**Výstup:** `Future<void>`.

**Postup:** `data.remove(key)`.

**Vedlejší účinky:** Změna mapy v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AccountSwitchCleanup.smazOsobniNastaveni`.

**Čas a souběh:** Asynchronní.

<a id="symbol-6a3143ca74e5b2eb"></a>
### `_TrezorVPameti.noSuchMethod`

**ID:** `SYMBOL-6a3143ca74e5b2eb` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:62–62`

```dart
dynamic noSuchMethod(Invocation invocation) => super.noSuchMethod(invocation);
```

**Účel:** Předá neimplementovaná volání rozhraní nadtřídě.

**Vstupy:** `Invocation invocation`.

**Výstup:** Výsledek `super.noSuchMethod`.

**Postup:** Volá `super.noSuchMethod(invocation)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vyhodí `NoSuchMethodError`.

**Volající a návaznosti:** Neimplementované metody úložiště.

**Čas a souběh:** Synchronní.

<a id="symbol-9776c61393185365"></a>
### `_Brana`

**ID:** `SYMBOL-9776c61393185365` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:65–85`

```dart
class _Brana implements NotificationGateway {
```

**Účel:** Náhradní brána upozornění, která nic nezobrazuje ani neplánuje.

**Vstupy:** Bez parametrů.

**Výstup:** Instance `NotificationGateway`.

**Postup:** Implementuje zrušení, zobrazení, přesné naplánování (vrací `false`) a seznam čekajících alarmů (prázdná množina); ostatní propadne do `noSuchMethod`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neimplementované metody vyhodí `NoSuchMethodError`.

**Volající a návaznosti:** Test úklidu přepnutí účtu (pro úklid a pro připomínku pizzy).

**Čas a souběh:** Asynchronní metody.

<a id="symbol-c075ca6d21b286b1"></a>
### `_Brana.cancel`

**ID:** `SYMBOL-c075ca6d21b286b1` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:67–67`

```dart
Future<void> cancel(int id) async {}
```

**Účel:** Zrušení upozornění bez účinku.

**Vstupy:** `int id`.

**Výstup:** `Future<void>`.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Úklid při přepnutí účtu.

**Čas a souběh:** Asynchronní.

<a id="symbol-5b241e6a7340c6f5"></a>
### `_Brana.show`

**ID:** `SYMBOL-5b241e6a7340c6f5` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:70–70`

```dart
Future<void> show(int id, NotificationSpec spec) async {}
```

**Účel:** Zobrazení upozornění bez účinku.

**Vstupy:** `int id`, `NotificationSpec spec`.

**Výstup:** `Future<void>`.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Úklid při přepnutí účtu.

**Čas a souběh:** Asynchronní.

<a id="symbol-a63043bd8aa79660"></a>
### `_Brana.scheduleExact`

**ID:** `SYMBOL-a63043bd8aa79660` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:73–78`

```dart
Future<bool> scheduleExact(int id, DateTime fireAt, NotificationSpec spec) async =>
```

**Účel:** Přesné naplánování upozornění, které vždy „nevyjde“.

**Vstupy:** `int id`, `DateTime fireAt`, `NotificationSpec spec`.

**Výstup:** `Future<bool>` – vždy `false`.

**Postup:** Vrátí `false`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Úklid při přepnutí účtu.

**Čas a souběh:** Asynchronní.

<a id="symbol-de967f08f1488b78"></a>
### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-de967f08f1488b78` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:81–81`

```dart
Future<Set<int>?> pendingAlarmIds() async => <int>{};
```

**Účel:** Seznam čekajících alarmů.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<Set<int>?>` – prázdná množina.

**Postup:** Vrátí `<int>{}`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Úklid při přepnutí účtu.

**Čas a souběh:** Asynchronní.

<a id="symbol-25252d502e193e6a"></a>
### `_Brana.noSuchMethod`

**ID:** `SYMBOL-25252d502e193e6a` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:84–84`

```dart
dynamic noSuchMethod(Invocation invocation) => super.noSuchMethod(invocation);
```

**Účel:** Předá neimplementovaná volání rozhraní nadtřídě.

**Vstupy:** `Invocation invocation`.

**Výstup:** Výsledek `super.noSuchMethod`.

**Postup:** Volá `super.noSuchMethod(invocation)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vyhodí `NoSuchMethodError`.

**Volající a návaznosti:** Neimplementované metody brány.

**Čas a souběh:** Synchronní.

<a id="symbol-8a941e76006918d6"></a>
### `_evinSeznam`

**ID:** `SYMBOL-8a941e76006918d6` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:91–98`

```dart
String _evinSeznam() => jsonEncode(<Map<String, dynamic>>[ SensorSession(id: 'eva-libre2', startedAt: DateTime.now().subtract(const Duration(days: 1)), durationDays: 14, sensorType: 'libre2',
```

**Účel:** Syntetický seznam relací prvního účtu uložený v telefonu (JSON).

**Vstupy:** Bez parametrů.

**Výstup:** `String` – JSON s jednou relací `eva-libre2` typu `libre2`, zahájenou před dnem, 14 dní.

**Postup:** Sestaví `SensorSession` a zakóduje `toJson()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-9950ecd985df0f24"></a>
### `_januvNaServeru`

**ID:** `SYMBOL-9950ecd985df0f24` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:101–110`

```dart
Map<String, dynamic> _januvNaServeru() => <String, dynamic>{
```

**Účel:** Syntetická relace senzoru druhého účtu tak, jak ji vrací server.

**Vstupy:** Bez parametrů.

**Výstup:** `Map<String, dynamic>` – relace `jan-libre3` typu `libre3` zahájená před dvěma dny, 14 dní, zdroj `manual`.

**Postup:** Sestaví mapu; čas zahájení počítá od aktuálního času.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Skupina pojistky vlastníka.

**Čas a souběh:** Synchronní.

<a id="symbol-d68d1d6637f9d813"></a>
### `main`

**ID:** `SYMBOL-d68d1d6637f9d813` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:112–208`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 31. 10. 2026: senzor účtu A nesmí po přepnutí účtu zůstat účtu B na Přehledu, v připomínkách ani v záloze na server.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 skupinu a 2 testy; celkem 5 případů.

**Postup:** Konstanty `_eva` a `_jan` jsou syntetická čísla dvou účtů na sdíleném telefonu. Jednou pro všechny testy zaregistruje náhradní hodnotu pro `any()`. Zaregistruje dva testy a jednu skupinu.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-dd3218215fe3b201"></a>
### `main.@test:1`

**ID:** `SYMBOL-dd3218215fe3b201` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:119–141`

```dart
test('🔴 úklid přepnutí účtu maže senzory účtu A i jejich vlastníka ' '(_2026_10_31)', () async {
```

**Účel:** Hlídá, že úklid při přepnutí účtu smaže seznam senzorů i jeho vlastníka.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prefs mají seznam a vlastníka prvního účtu; brána připomínky pizzy je náhradní. Po `AccountSwitchCleanup.smazOsobniNastaveni` s náhradním trezorem a bránou jsou oba klíče pryč a seznam senzorů patří mezi osobní klíče `prefsOsobni`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c42eef977adf877e"></a>
### `main.@group:1`

**ID:** `SYMBOL-c42eef977adf877e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:143–196`

```dart
group('🔴 pojistka vlastníka (když úklid neproběhl / selhal)', () {
```

**Účel:** Skupina pojistky vlastníka pro případ, že úklid neproběhl nebo selhal.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Před každým testem nechá v prefs seznam prvního účtu, aktivní je ale druhý účet. Náhradní klient vrací relaci druhého účtu a zálohy (`putAll`) zaznamenává. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5bfaa0304d0b3762"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-5bfaa0304d0b3762` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:173–175`

```dart
test('Jan ⛔ nevidí Evin senzor (Přehled bere getActive)', () async {
```

**Účel:** Hlídá, že druhý účet nevidí senzor prvního.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `getActive` (zdroj pro Přehled) vrátí prázdný seznam.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5bf5264ff0cc1e95"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-5bf5264ff0cc1e95` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:177–182`

```dart
test('Jan dostane SVOJE senzory ze serveru', () async {
```

**Účel:** Hlídá, že druhý účet dostane své senzory ze serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `pullIfEmpty(force: true)` vrátí 1 a seznam obsahuje jen relaci druhého účtu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-075b73cb59cf32c9"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-075b73cb59cf32c9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:184–195`

```dart
test('Jan přidá senzor ⇒ záloha ⛔ nenese Evin senzor', () async {
```

**Účel:** Hlídá, že záloha po přidání senzoru nenese senzor prvního účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `addSensor` a `push(force: true)` žádná odeslaná záloha neobsahuje relaci prvního účtu a vlastníkem v prefs je druhý účet.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a47646da7a65b6bc"></a>
### `main.@test:2`

**ID:** `SYMBOL-a47646da7a65b6bc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/run5_nal_n3_senzor_po_prepnuti_uctu_2026_10_31_test.dart:198–207`

```dart
test('regrese: vlastní senzor téhož účtu zůstává', () async {
```

**Účel:** Regrese: vlastní senzor téhož účtu zůstává.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S aktivním prvním účtem vrátí `getActive` jeho relaci.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart`

Soubor má 245 řádků (SHA-256 obsahu v LF `1a1f862b9dd6df4194d7a268abea68e34c99c019bcde623f8cb4a7948fc7b5bb`). Přidal ho commit `fdae7ee38` (3. 11. 2026). Commit `700456a50` (19. 11. 2026) nahradil smyšlené e-mailové adresy v testech adresami na vyhrazené doméně `example.com`; tvrzení testů se nezměnila. Konstanta `_server` je syntetická adresa serveru; token z `_jwt` nemá platný podpis. Definic: 14. Testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře od `fdae7ee38` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-0668c797f895f4b5"></a>
### `_MockSensorApi`

**ID:** `SYMBOL-0668c797f895f4b5` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:45–45`

```dart
class _MockSensorApi extends Mock implements SensorSessionsApiClient {}
```

**Účel:** Náhradní `SensorSessionsApiClient` (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `SensorSessionsApiClient`.

**Postup:** Prázdná třída; odpovědi nastaví `when` v testu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-595f1d7c2d9fe751"></a>
### `_MockAuthApi`

**ID:** `SYMBOL-595f1d7c2d9fe751` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:47–47`

```dart
class _MockAuthApi extends Mock implements AuthApi {}
```

**Účel:** Náhradní `AuthApi` (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `AuthApi`.

**Postup:** Prázdná třída; odpovědi nastaví `when` v testu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail.

**Volající a návaznosti:** Test blokovaného přihlášení.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-c62bae4d3f0a9ffb"></a>
### `_MockAuthStorage`

**ID:** `SYMBOL-c62bae4d3f0a9ffb` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:49–49`

```dart
class _MockAuthStorage extends Mock implements AuthStorage {}
```

**Účel:** Náhradní `AuthStorage` (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `AuthStorage`.

**Postup:** Prázdná třída; odpovědi nastaví `when` v testu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail.

**Volající a návaznosti:** Test blokovaného přihlášení.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-c5804d45c514cd64"></a>
### `_MockCookieJar`

**ID:** `SYMBOL-c5804d45c514cd64` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:51–51`

```dart
class _MockCookieJar extends Mock implements PersistCookieJar {}
```

**Účel:** Náhradní `PersistCookieJar` (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `PersistCookieJar`.

**Postup:** Prázdná třída; odpovědi nastaví `when` v testu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail.

**Volající a návaznosti:** Test blokovaného přihlášení.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-58c303dd88ffdd3d"></a>
### `_jwt`

**ID:** `SYMBOL-58c303dd88ffdd3d` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:53–57`

```dart
String _jwt(int sub) {
```

**Účel:** Syntetický token JWT s daným číslem uživatele (bez platného podpisu).

**Vstupy:** `int sub` – číslo uživatele.

**Výstup:** `String` – tři části oddělené tečkou: hlavička `HS256`, obsah se `sub` a pevný text místo podpisu.

**Postup:** Lokální funkce `b64` zakóduje mapu do Base64URL bez zarovnání.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Token není ověřitelný; slouží jen k přečtení čísla uživatele.

**Volající a návaznosti:** Test blokovaného přihlášení.

**Čas a souběh:** Synchronní.

<a id="symbol-ebd14e7619f0d639"></a>
### `main`

**ID:** `SYMBOL-ebd14e7619f0d639` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:61–245`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 3. 11. 2026: senzor zadaný bez připojení krátce před přepnutím účtu blokuje přepnutí, dokud se neodešle.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 8 testů; celkem 8 případů.

**Postup:** Konstanta `_server` je syntetická adresa serveru. Jednou zaregistruje náhradní hodnoty pro `any()`. Před každým testem připraví prázdný trezor, prefs s aktivním účtem 1 a serverem, databázi v paměti, rozsah účtu a službu senzorů s náhradním klientem; po testu konfiguraci serveru vrátí a databázi zavře. Pomocné funkce: `pocet` (počet neodeslaných z databáze a prefs) a `pridejSenzorOffline` (přidá senzor, záloha selže chybou „offline“). Zaregistruje sedm testů a jeden widgetový test.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c9ab4d0f6e1fa518"></a>
### `main.@test:1`

**ID:** `SYMBOL-c9ab4d0f6e1fa518` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:107–144`

```dart
test('senzor_offline_blokuje_prepnuti_uctu_2026_11_03', () async {
```

**Účel:** Hlídá, že neodeslaný senzor zablokuje přihlášení jiným účtem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po přidání senzoru bez připojení hlásí služba neodeslanou změnu, počet má jeden senzor, blokuje a český popis obsahuje „1 změna senzoru“. Přihlášení druhým účtem na stejném serveru (syntetické údaje, token se `sub` 2) vyhodí `NeodeslaneZaznamyException` s jedním senzorem, token se neuloží a seznam senzorů v telefonu zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-af5e35db842f029a"></a>
### `main.@test:2`

**ID:** `SYMBOL-af5e35db842f029a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:146–158`

```dart
test('senzor_po_uspesnem_odeslani_neblokuje_2026_11_03', () async {
```

**Účel:** Hlídá, že po úspěšném odeslání senzor neblokuje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po obnovení sítě běžný `push` obejde pětiminutový odstup, příznak zmizí, počet senzorů je 0 a nic neblokuje.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4e65bedef068d4af"></a>
### `main.@test:3`

**ID:** `SYMBOL-4e65bedef068d4af` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:160–182`

```dart
test('zmena_senzoru_behem_letu_put_priznak_zustane_2026_11_03', () async {
```

**Účel:** Hlídá, že změna senzoru během probíhajícího odeslání příznak nechá.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První `putAll` čeká na `Completer`; mezitím se upraví délka relace. Po dokončení prvního odeslání je příznak dál nastaven a přepnutí blokuje; teprve další `push(force: true)` s úpravou ho smaže.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-bcc97ba3005c8bc9"></a>
### `main.@test:4`

**ID:** `SYMBOL-bcc97ba3005c8bc9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:184–189`

```dart
test('zahozeni_neodeslanych_maze_priznak_senzoru_2026_11_03', () async {
```

**Účel:** Hlídá, že zahození neodeslaných smaže i příznak senzoru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `zahodNeodeslane` služba nehlásí neodeslané a nic neblokuje.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d01225442d412d8a"></a>
### `main.@test:5`

**ID:** `SYMBOL-d01225442d412d8a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:191–200`

```dart
test('prazdny_seznam_senzoru_neblokuje_2026_11_03', () async {
```

**Účel:** Hlídá počítání senzorů z prefs u krajních stavů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Příznak bez seznamu i s prázdným seznamem dá 0; nečitelný seznam dá 1 (radši blokovat).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a5d0eed5645c40a7"></a>
### `main.@test:6`

**ID:** `SYMBOL-a5d0eed5645c40a7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:202–209`

```dart
test('klice_senzoru_shodne_a_v_uklidu_2026_11_03', () {
```

**Účel:** Hlídá shodu klíčů a jejich úklid.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Klíče příznaku a seznamu v `PocetNeodeslanych` se shodují s `SensorSessionService` a klíč příznaku je v `AccountSwitchCleanup.prefsOsobni`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-22b733f11b70dd8f"></a>
### `main.@test:7`

**ID:** `SYMBOL-22b733f11b70dd8f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:211–221`

```dart
test('sber_neodeslanych_rika_senzor_nepreneseno_2026_11_03', () async {
```

**Účel:** Hlídá, že sběr neodeslaných řekne, že senzor se nepřenese.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `seberNeodeslane` hlásí jeden nepřenositelný a blokující senzor; počet přežije převod do JSON a zpět.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-dae155a0857a17ae"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-dae155a0857a17ae` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/senzor_neodeslany_blokuje_prepnuti_2026_11_03_test.dart:223–244`

```dart
testWidgets('export_dialog_vysvetli_senzor_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že dialog exportu neodeslaných vysvětlí senzor.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dialog `ExportNeodeslanychDialog` s přípravou, ve které je jeden nepřenesený senzor, ukáže prvek `export-senzory`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

## Soubor `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart`

Soubor má 211 řádků (SHA-256 obsahu v LF `be493fb213d4c701f4a56b56f943ad03fd7a33ff7b07ef58f286b975e587d571`). Přidal ho commit `e3a717d7d` (26. 10. 2026) a naposledy ho změnil `5240b2ef4` (26. 10. 2026). Smyčka služby na pozadí se v testu nespouští; testuje se rozhodovací logika a zapojení ve zdroji. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 19. Testy celkem: 12 případů.

**Platnost:** Testový kód repozitáře od `e3a717d7d` (26. 10. 2026), naposledy změněný v `5240b2ef4` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-bd99adf9e998bbfd"></a>
### `_src`

**ID:** `SYMBOL-bd99adf9e998bbfd` · **Druh:** getter · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:28–29`

```dart
String get _src =>
```

**Účel:** Text zdroje služby na pozadí `lib/core/services/background_cgm_service.dart`.

**Vstupy:** Bez parametrů.

**Výstup:** `String` – celý soubor.

**Postup:** Při každém čtení getteru soubor znovu přečte `readAsStringSync`.

**Vedlejší účinky:** Čtení souboru z disku.

**Chyby a meze:** Chybějící soubor vyhodí výjimku souborového systému.

**Volající a návaznosti:** `_telo` a testy zapojení.

**Čas a souběh:** Synchronní.

<a id="symbol-35e6b79cbdcb3661"></a>
### `_telo`

**ID:** `SYMBOL-35e6b79cbdcb3661` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:33–39`

```dart
String _telo(String nazev) {
```

**Účel:** Vrátí text statické metody `nazev` ze zdroje služby na pozadí.

**Vstupy:** `String nazev`.

**Výstup:** `String` – výřez od `static Future<void> $nazev() async {` po další řádek `\n  static `.

**Postup:** Načte zdroj přes `_src`, najde hlavičku (jinak selže `expect`) a vrátí výřez; stačí na kontrolu pořadí volání.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící metoda ukončí test nesplněným očekáváním.

**Volající a návaznosti:** Testy zapojení v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-a94d823c16d26d83"></a>
### `main`

**ID:** `SYMBOL-a94d823c16d26d83` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:41–211`

```dart
void main() {
```

**Účel:** Registrační kořen testů brány tokenu (26. 10. 2026): kdy smí služba na pozadí číst CGM bez tokenu vlastního serveru a jak je zapojená.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 12 případů.

**Postup:** Lokální funkce `smi` volá čistou funkci `BackgroundCgmService.smiCistCgmBezTokenu` s výsledkem obnovy a příznaky poruchy úložiště, zrcadla obnovovacího tokenu a změny účtu. Samotná smyčka se v testu nespouští; testuje se rozhodovací logika a zapojení ve zdroji. Zaregistruje čtyři skupiny.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d9175ed6d9b4d24f"></a>
### `main.@group:1`

**ID:** `SYMBOL-d9175ed6d9b4d24f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:55–90`

```dart
group('A1 — kdy číst CGM bez tokenu', () {
```

**Účel:** Skupina: kdy číst CGM bez tokenu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů nad funkcí `smi`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b73dc7e731f997b2"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-b73dc7e731f997b2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:56–60`

```dart
test('smycka_bez_tokenu_serveru_2026_10_27 — server dole (síť / 5xx) ' '+ zrcadlo refresh tokenu ⇒ číst a alarmovat', () {
```

**Účel:** Hlídá čtení při nedostupném serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek obnovy `sit` se zrcadlem obnovovacího tokenu dovolí číst a alarmovat; bez zrcadla ne.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2613f30f69cfb793"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-2613f30f69cfb793` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:62–64`

```dart
test('smycka_odhlasen_nic_2026_10_27 — chybí refresh token ⇒ ⛔ číst', () {
```

**Účel:** Hlídá, že odhlášený uživatel nic nečte.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek `bezRefreshTokenu` dá `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2aaa7b8ea4cf5863"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-2aaa7b8ea4cf5863` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:66–69`

```dart
test('smycka_obnova_401_nic_2026_10_27 — server odhlásil ⇒ ⛔ číst', () {
```

**Účel:** Hlídá, že odmítnutí serverem čtení zakáže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledky `odmitnuto` a `jinaChyba` dají `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e71fb94c2fefe3ab"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-e71fb94c2fefe3ab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:71–84`

```dart
test('smycka_porucha_uloziste_alarm_2026_10_27 — nečitelné úložiště ⇒ ' 'číst a alarmovat (příznak secure_storage_unreadable dál)', () {
```

**Účel:** Hlídá čtení při poruše úložiště.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek `uloziste` i chybějící obnovovací token s poruchou úložiště dovolí číst; `classifyMissingBackendToken(secureReadFailed: true)` dá kód `secure_storage_unreadable`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-62cdfad2e20a9bc0"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-62cdfad2e20a9bc0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:86–89`

```dart
test('změna účtu během tiku ⇒ ⛔ nikdy', () {
```

**Účel:** Hlídá, že změna účtu během běhu čtení vždy zakáže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** I výsledky `sit` a `uloziste` dají se změnou účtu `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-81581fa33e503264"></a>
### `main.@group:2`

**ID:** `SYMBOL-81581fa33e503264` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:92–116`

```dart
group('A2 — výsledek obnovy jako typ', () {
```

**Účel:** Skupina: výsledek obnovy tokenu jako typ.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-fa83954e7f918667"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-fa83954e7f918667` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:93–115`

```dart
test('obnova_na_pozadi_rozlisi_sit_a_odmitnuti_2026_10_27', () {
```

**Účel:** Hlídá převod HTTP stavu obnovy na výsledek.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lokální funkce `k` volá `klasifikujObnovu`: 200 → `ok`, 401 a 403 → `odmitnuto`, 500, 503, 429 a chybějící stav (timeout) → `sit`, 404 → `jinaChyba`; chybějící obnovovací token → `bezRefreshTokenu`, s poruchou úložiště → `uloziste`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-407fdc510b854db4"></a>
### `main.@group:3`

**ID:** `SYMBOL-407fdc510b854db4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:118–154`

```dart
group('zapojení v _bgSyncCGM', () {
```

**Účel:** Skupina zdrojových testů zapojení brány v `_bgSyncCGM`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-79becc9ab6f18662"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-79becc9ab6f18662` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:119–132`

```dart
test('bez tokenu se NEkončí před čtením Libre; brána R1 rozhoduje', () {
```

**Účel:** Hlídá, že bez tokenu se běh neukončí před čtením Libre a rozhoduje brána.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Text metody volá `smiCistCgmBezTokenu(`, končí jen při `!smi || !maLokalniZdroj`, za místní zdroj bere Libre nebo zapnuté Syai, zapisuje příznak nedostupného tokenu, bez tokenu neposílá data na server a nepoužívá `ApiConstants.baseUrl`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8024807e30460408"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-8024807e30460408` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:134–143`

```dart
test('pozadi_bez_adresy_libre_dal_2026_10_27 (A6) — kód ' 'no_server_configured, Libre přímo dál', () {
```

**Účel:** Hlídá stav bez nastavené adresy serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Text zapíše kód `no_server_configured`, brána počítá s chybějící adresou a čtení Libre pokračuje.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9ee73ce237c25861"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-9ee73ce237c25861` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:145–153`

```dart
test('pořadí: brána R1 je PŘED alarmy, push AŽ PO nich', () {
```

**Účel:** Hlídá pořadí: brána před alarmy, odeslání až po nich.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. V textu metody leží `smiCistCgmBezTokenu(` před `checkGlucoseAlarm(` a ten před odesláním `doPush`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5983c551d6ecc3a9"></a>
### `main.@group:4`

**ID:** `SYMBOL-5983c551d6ecc3a9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:156–210`

```dart
group('A3 — klíč účtu v izolátu (K-VLNA-4)', () {
```

**Účel:** Skupina: klíč účtu v izolátu služby na pozadí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ec7c7c8be1cfa008"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-ec7c7c8be1cfa008` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:157–176`

```dart
test('prepnuti_uctu_behem_tiku_bez_alarmu_2026_10_27', () {
```

**Účel:** Hlídá, že přepnutí účtu během běhu zastaví alarm i odeslání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ucetSeBehemVstupuZmenil` pozná změnu uživatele u téhož serveru. Ve zdroji `_bgSyncCGM` jde za sebou zachycení klíče účtu, kontrola změny a alarm; kontrola je i před odesláním.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7d7aa82e99bf482b"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-7d7aa82e99bf482b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:178–187`

```dart
test('zmena_serveru_behem_tiku_bez_alarmu_2026_10_27', () {
```

**Účel:** Hlídá změnu serveru během běhu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jiný server je změna; stejný server i uživatel změna není (syntetické adresy).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2622e238901ef93a"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-2622e238901ef93a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/smycka_bez_tokenu_serveru_2026_10_27_test.dart:189–209`

```dart
test('prepnuti_uctu_behem_kontroly_alarmu_bez_alarmu_2026_10_27 ' '(60s časovač + WorkManager runAlarmCheckOnce)', () {
```

**Účel:** Hlídá stejnou kontrolu účtu v kontrole alarmů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. V `_checkAlarms` jde za sebou zachycení klíče, kontrola změny a `_showNotification(`; WorkManager i služba v popředí volají tytéž vstupy `runBackgroundFetchOnce` a `runAlarmCheckOnce`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart`

Soubor má 256 řádků (SHA-256 obsahu v LF `ebe4306906e0ece43ae67dfb744b1f4bc941bb42411181cec877b6886587f667`). Přidal ho commit `f3ffe0f8f` (10. 11. 2026). Konstanta `_svc` je cesta ke zdroji služby na pozadí. Zdrojové testy měří kód bez komentářových řádků. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 25. Testy celkem: 17 případů.

**Platnost:** Testový kód repozitáře od `f3ffe0f8f` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.45.0+59, které se přeskočilo, takže u majitele je od 1.46.0+60 (`2aef011b2`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-fe91072d41dd6214"></a>
### `_bezKomentaru`

**ID:** `SYMBOL-fe91072d41dd6214` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:26–29`

```dart
String _bezKomentaru(String zdroj) => zdroj .split('\n') .where((r) => !r.trimLeft().startsWith('//')) .join('\n');
```

**Účel:** Odstraní ze zdroje řádky, které začínají komentářem `//`, aby zdrojové testy měřily kód, ne komentáře.

**Vstupy:** `String zdroj`.

**Výstup:** `String` – zdroj bez komentářových řádků.

**Postup:** Rozdělí text po řádcích, vynechá řádky začínající po odsazení `//` a spojí zbytek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Komentáře na konci řádku s kódem zůstanou.

**Volající a návaznosti:** `_zdroj`.

**Čas a souběh:** Synchronní.

<a id="symbol-fd028f48a0a02eff"></a>
### `_zdroj`

**ID:** `SYMBOL-fd028f48a0a02eff` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:31–35`

```dart
String _zdroj(String cesta) {
```

**Účel:** Načte soubor aplikace bez komentářových řádků.

**Vstupy:** `String cesta` – relativní ke složce `mobile/`.

**Výstup:** `String`.

**Postup:** Když soubor chybí, ukončí test `fail` se zprávou; jinak ho přečte a předá `_bezKomentaru`.

**Vedlejší účinky:** Čtení souboru z disku.

**Chyby a meze:** Chybějící soubor ukončí test.

**Volající a návaznosti:** Zdrojové testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-5ad134b3f8b61564"></a>
### `_metoda`

**ID:** `SYMBOL-5ad134b3f8b61564` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:38–49`

```dart
String _metoda(String zdroj, String hlavicka) {
```

**Účel:** Vrátí tělo metody od zadané hlavičky po první z konců: další statický člen, komentářový řádek na úrovni třídy nebo konec třídy.

**Vstupy:** `String zdroj`, `String hlavicka`.

**Výstup:** `String` – text za hlavičkou do nejbližšího konce.

**Postup:** Najde hlavičku (jinak `fail`), z textu za ní vezme nejmenší nalezenou pozici ze tří značek `\n  static `, `\n  // ` a `\n}` a vrátí výřez.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící hlavička ukončí test. Všichni volající předávají zdroj z `_zdroj`, který komentářové řádky už odstranil, takže značka `\n  // ` se v tomto souboru neuplatní.

**Volající a návaznosti:** Skupiny stejné cesty a nezapisování.

**Čas a souběh:** Synchronní.

<a id="symbol-5c450897cb4c3e6a"></a>
### `_arg`

**ID:** `SYMBOL-5c450897cb4c3e6a` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:52–55`

```dart
String? _arg(String blok, String jmeno) {
```

**Účel:** Vrátí text hodnoty pojmenovaného argumentu v bloku kódu.

**Vstupy:** `String blok`, `String jmeno`.

**Výstup:** `String?` – text za `jmeno:` do konce řádku (oříznutý), nebo `null`.

**Postup:** Regulární výraz `jmeno:\s*([^\n]+)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vrací první výskyt; víc argumentů na řádku nerozlišuje.

**Volající a návaznosti:** Testy kanálu, kategorie, ID a typu historie.

**Čas a souběh:** Synchronní.

<a id="symbol-054ba5c96c380bd4"></a>
### `_app`

**ID:** `SYMBOL-054ba5c96c380bd4` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:59–69`

```dart
Widget _app(Widget child, {Locale locale = const Locale('cs')}) => MaterialApp(locale: locale, localizationsDelegates: const [ AppLocalizations.delegate, GlobalMaterialLocalizations.delegate, GlobalWidgetsLocalizations.delegate,
```

**Účel:** Obal widgetu do `MaterialApp` s lokalizacemi aplikace a Flutteru.

**Vstupy:** `Widget child`, volitelně `Locale locale` (výchozí čeština).

**Výstup:** `Widget`.

**Postup:** Nastaví delegáty `AppLocalizations` a tří globálních lokalizací Flutteru a vloží widget do `Scaffold`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy dlaždice.

**Čas a souběh:** Synchronní.

<a id="symbol-7ac1fcecd4f9815e"></a>
### `main`

**ID:** `SYMBOL-7ac1fcecd4f9815e` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:71–256`

```dart
void main() {
```

**Účel:** Registrační kořen testů tlačítka „Vyzkoušet alarm nízké glykémie“ (10. 11. 2026): zkouška jde stejnou cestou jako skutečný alarm nízké glykémie, je jasně označená a nic nezapíše jako skutečný alarm.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 17 případů.

**Postup:** Konstanta `_svc` je cesta ke zdroji služby na pozadí. Zaregistruje čtyři skupiny. Zdrojové testy čtou kód bez komentářových řádků. Prahy ani rozhodování alarmu se netestují.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a52ffc157bef746a"></a>
### `main.@group:1`

**ID:** `SYMBOL-a52ffc157bef746a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:72–121`

```dart
group('(A) tlačítko v Nastavení', () {
```

**Účel:** Skupina dlaždice v Nastavení.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje dva widgetové testy a dva zdrojové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-899989f35cd290e8"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-899989f35cd290e8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:73–95`

```dart
testWidgets('⭐ existuje s textem z l10n a po stisku pošle ZKOUŠKU', (tester) async {
```

**Účel:** Hlídá texty dlaždice a odeslání zkoušky.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dlaždice `ZkouskaAlarmuTile` s náhradním odesílačem (zapamatuje titulek a text a vrátí jméno kanálu) má klíč `settings_test_low_alarm_tile`, nadpis i podnadpis z lokalizace; po klepnutí odešle titulek a text zkušebního upozornění z lokalizace a ukáže potvrzení o odeslání.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-438762c1c8622371"></a>
### `main.@group:1.@testWidgets:2`

**ID:** `SYMBOL-438762c1c8622371` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:97–107`

```dart
testWidgets('⛔ selhání neshodí obrazovku — ukáže chybu', (tester) async {
```

**Účel:** Hlídá, že selhání odeslání obrazovku neshodí.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odesílač vyhodí `StateError`; dlaždice ukáže lokalizovanou chybovou zprávu s textem výjimky.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-a9ce2a0c079dde0e"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-a9ce2a0c079dde0e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:109–115`

```dart
test('⭐ dlaždice je v Nastavení hned za „Vyzkoušet notifikaci"', () {
```

**Účel:** Zdrojový test umístění dlaždice.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. V `settings_page.dart` stojí `ZkouskaAlarmuTile` hned za dlaždicí „Vyzkoušet notifikaci“.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-578bd8d5b55d1f64"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-578bd8d5b55d1f64` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:117–120`

```dart
test('⭐ výchozí odesílač = BackgroundCgmService.sendTestLowAlarm', () {
```

**Účel:** Zdrojový test výchozího odesílače.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Výchozí odesílač dlaždice je `BackgroundCgmService.sendTestLowAlarm`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f88bd9f12d076492"></a>
### `main.@group:2`

**ID:** `SYMBOL-f88bd9f12d076492` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:123–195`

```dart
group('(B) stejná cesta jako skutečný hypo alarm', () {
```

**Účel:** Skupina „stejná cesta jako skutečný alarm nízké glykémie“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Při registraci načte zdroj služby, vyřízne `_fireThresholdAlarm` (skutečný alarm) a `sendTestLowAlarm` (zkouška); lokální funkce `volani` vrátí text volání `_showNotification(` v bloku. Zaregistruje sedm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-41e8f7a98456c5cb"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-41e8f7a98456c5cb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:135–138`

```dart
test('⭐ obě cesty volají TUTÉŽ zobrazovací funkci _showNotification', () {
```

**Účel:** Hlídá stejnou zobrazovací funkci.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obě metody volají `await _showNotification(`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5c70b10ef802043d"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-5c70b10ef802043d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:140–146`

```dart
test('⭐ kanál: obojí z AlarmDndService.lowAlarmChannelId(prefs)', () {
```

**Účel:** Hlídá stejný výběr kanálu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Skutečný alarm i zkouška berou kanál z `AlarmDndService.lowAlarmChannelId(prefs)`; zkouška ho uloží do proměnné `channelId` a předá ho.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5a0dcbdee2dca506"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-5a0dcbdee2dca506` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:148–151`

```dart
test('⭐ CATEGORY_ALARM: ostrý hypo `asAlarmCategory: isLow`, zkouška true', () {
```

**Účel:** Hlídá kategorii alarmu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Skutečný alarm předává `asAlarmCategory: isLow`, zkouška `true`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-55e702121c0c5c3b"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-55e702121c0c5c3b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:153–160`

```dart
test('🔴 nejdřív AlarmDndService.refresh(), teprve pak čtení kanálu', () {
```

**Účel:** Hlídá pořadí: nejdřív `AlarmDndService.refresh()`, pak čtení kanálu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez obnovy by mohl nevratně vzniknout kanál bez přebití režimu Nerušit; obnova musí být před čtením kanálu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6b0151aad9c729cd"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-6b0151aad9c729cd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:162–174`

```dart
test('⛔ zkouška nemá vlastní nastavení kanálu / notifikace', () {
```

**Účel:** Hlídá, že zkouška nemá vlastní nastavení kanálu ani upozornění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Cyklus přes šest zakázaných zápisů (`AndroidNotificationDetails(`, `AndroidNotificationChannel(`, `Importance.` a další): žádný ve zkoušce není.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c82fbb8515bf8518"></a>
### `main.@group:2.@test:6`

**ID:** `SYMBOL-c82fbb8515bf8518` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:176–183`

```dart
test('⭐ _showNotification odvozuje Importance.max / Priority.max a ' 'CATEGORY_ALARM z kanálu hypo alarmu a příznaku', () {
```

**Účel:** Hlídá, že důležitost a kategorii odvozuje `_showNotification` z kanálu a příznaku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo `_showNotification` obsahuje `isLowAlarmChannel(channelId)`, `Importance.max`, `Priority.max` a kategorii alarmu podle `asAlarmCategory`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-15468c8f35165d0a"></a>
### `main.@group:2.@test:7`

**ID:** `SYMBOL-15468c8f35165d0a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:185–194`

```dart
test('⭐ vlastní ID — nepřepíše ostrý hypo (2) ani jiné hlášky', () {
```

**Účel:** Hlídá vlastní identifikátor zkušebního upozornění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `testLowAlarmNotificationId` není v seznamu obsazených identifikátorů (včetně skutečného alarmu nízké glykémie 2), liší se od identifikátoru zkušební notifikace i hlídače a zkouška ho předává.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-94689cf866985ddc"></a>
### `main.@group:3`

**ID:** `SYMBOL-94689cf866985ddc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:197–209`

```dart
group('(C) označení zkoušky', () {
```

**Účel:** Skupina označení zkoušky v textech.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 3 případy.

**Postup:** Cyklus přes jazyky `cs`, `en` a `sk` zaregistruje jeden test pro každý.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-da2980fb2963238c"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-da2980fb2963238c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:199–207`

```dart
test('⭐ $loc: titulek i text notifikace nesou označení zkoušky', () async {
```

**Účel:** Hlídá označení zkoušky v titulku a textu upozornění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže; registrace v cyklu dává 3 případy.

**Postup:** Načte lokalizaci jazyka: titulek obsahuje značku zkoušky (ZKOUŠKA, TEST, SKÚŠKA) a text ji obsahuje bez ohledu na velikost písmen; nadpis dlaždice a potvrzení nejsou prázdné.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9ea453c7e4ea88f4"></a>
### `main.@group:4`

**ID:** `SYMBOL-9ea453c7e4ea88f4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:211–255`

```dart
group('(D) ⛔ nic se nezapíše jako skutečný alarm', () {
```

**Účel:** Skupina „nic se nezapíše jako skutečný alarm“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Při registraci vyřízne `sendTestLowAlarm` ze zdroje bez komentářů. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-28b22cb032c07cdd"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-28b22cb032c07cdd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:214–239`

```dart
test('⛔ žádný zapisovač alarmu / sync / server / eskalace', () {
```

**Účel:** Hlídá, že zkouška nevolá zapisovače alarmu, synchronizaci, server ani eskalace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Cyklus přes 19 zakázaných řetězců (log upozornění, deduplikace skutečného alarmu, `checkGlucoseAlarm`, fronty a plánovače, `http.`, klienti API, Garmin, SMS, sledující, eskalace, odložení, synchronizace a zápisy `setInt`/`setBool`/`setDouble`): žádný ve zkoušce není.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5855e029cb7c65d4"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-5855e029cb7c65d4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:241–246`

```dart
test('⭐ v Centru notifikací jako ZKOUŠKA, ⛔ ne cgm_alarm_low', () {
```

**Účel:** Hlídá typ záznamu v Centru notifikací.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zkouška předává `type: testLowAlarmHistoryType`, který není `cgm_alarm_low` a nezačíná `cgm_`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a7e2a157d1bc94ab"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-a7e2a157d1bc94ab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zkouska_alarmu_nizke_glykemie_2026_11_10_test.dart:248–254`

```dart
test('⭐ _showNotification sám nic neposílá na server ani do logu alarmů', () {
```

**Účel:** Hlídá, že `_showNotification` sám nic neposílá na server ani do logu alarmů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo neobsahuje `_logNotification` ani `http.`; klepnutí nese `'kind': 'info'` (jen dialog s textem).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.
