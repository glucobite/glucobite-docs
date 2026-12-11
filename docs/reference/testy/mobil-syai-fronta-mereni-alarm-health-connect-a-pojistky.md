# Testy mobilu: Syai – fronta měření, alarm do minuty, Health Connect a pojistky

[Reference](../README.md) · [Fronta a přenos Syai](../mobile/syai-fronta-a-prenos.md) · [Nastavení Syai](../mobile/syai-nastaveni.md) · [Varování Syai](../mobile/syai-varovani.md) · [Podpora Syai na serveru](../mobile/syai-server-podpora.md) · [Syai v Health Connect](../android/syai-health-connect.md)

Osmnáct testových modulů hlídá příjem glykémie ze senzorů Syai v mobilní aplikaci. Aplikace Syai posílá měření broadcastem; přijímač v Kotlinu je zapisuje do souborové fronty, do které se jen přidává, a Dart ji čte kurzorem. Od 11. 11. 2026 může aplikace číst stejná měření i z Health Connect. Testy z 26.–29. 10. 2026 hlídají meze a čas měření jako u Dexcomu, zápis do místní databáze, odesílání jen na server, který zdroj Syai zná, alarm do minuty od příchodu hodnoty, upozornění „Syai neposílá“, ověření odesílatele jen jako varování a to, že se při přepnutí účtu ani dlouhém výpadku serveru žádné měření neztratí. Testy alarmové cesty ověřují, že hodnoty Syai jdou stejným výběrem a branou stáří jako Libre a Dexcom; prahy ani výpočet dávky nehodnotí.

Mobilní kód na HEAD je shodný s APK 1.47.0+63. Od 1.46.2+62 se ve zdroji služby na pozadí změnil jen komentář a stránka Syai se po návratu z pozadí sama obnoví, což popisují [testy mobilu ze 17. 11. 2026](mobil-zasady-ze-serveru-texty-arb-kontrast-pera-a-syai.md); hlídané řetězce zdrojových testů jsou v obou vydáních stejné.

Stránka popisuje 222 definic: pomocné třídy, funkce a getter, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané; kde značka otazníku stála místo slova, je nahrazená slovem „nevíme“ v lomených závorkách ⟨nevíme⟩.

## Soubor `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart`

Soubor má 233 řádků (SHA-256 obsahu v LF `0dd25211912858f0f9b9e81284618e8b743e1cdfd0114e715abca318c2a72457`). Přidal ho commit `c58c7884d` (27. 10. 2026). Konstanta `_src` je text služby na pozadí. Simulace používá falešné hodiny a o zámku běhu rozhoduje stejná čistá funkce jako aplikace. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 9. Testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře od `c58c7884d` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-ebb9ac378d6eba8a"></a>
### `_telo`

**ID:** `SYMBOL-ebb9ac378d6eba8a` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:27–32`

```dart
String _telo(String nazev) {
```

**Účel:** Vrátí text statické metody `nazev` ze zdroje služby na pozadí; ostatní testy v něm hledají pořadí volání.

**Vstupy:** `String nazev` – jméno statické metody.

**Výstup:** `String` – výřez zdroje od hlavičky `static Future<void> $nazev(` po další řádek začínající `\n  static ` (nebo do konce souboru).

**Postup:** Najde hlavičku metody v textu `lib/core/services/background_cgm_service.dart` načteném při startu souboru; když chybí, selže `expect` s důvodem „nenalezena“. Konec výřezu je další statický člen třídy, takže výřez stačí na kontrolu pořadí, ne na přesné hranice metody.

**Vedlejší účinky:** Žádné; zdroj je už v paměti.

**Chyby a meze:** Chybějící metoda ukončí volající test nesplněným očekáváním.

**Volající a návaznosti:** Testy zapojení v témže souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-f82dbb0bb1292b62"></a>
### `_Lease`

**ID:** `SYMBOL-f82dbb0bb1292b62` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:35–40`

```dart
class _Lease {
```

**Účel:** Stav zámku jednoho běhu (lease) v simulaci: do kdy platí, kdo ho drží, kdo doběhl a pořadí běhů.

**Vstupy:** Bez parametrů; pole `until`, `vlastnik`, `hotovo` a `poradi` mají výchozí hodnoty.

**Výstup:** Měnitelný objekt stavu, který si cyklus simulace přepisuje.

**Postup:** Napodobuje tři klíče v `SharedPreferences`, které v aplikaci určují, zda smí začít další běh synchronizace na pozadí (platnost, vlastník a značka „doběhl“).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol; obsah nastavuje volající.

**Volající a návaznosti:** Funkce `cyklus` a testy v `main`.

**Čas a souběh:** Jen v paměti jednoho testu.

<a id="symbol-c3a27aa4fd2b3f81"></a>
### `main`

**ID:** `SYMBOL-c3a27aa4fd2b3f81` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:42–233`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že nová hodnota ze Syai spustí alarmovou cestu do minuty od přijetí (oprava z 27. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 skupinu a 3 testy; celkem 5 případů.

**Postup:** Před každým testem vytvoří dočasnou složku fronty, vynuluje hlídače fronty (`SyaiHlidacFronty.resetProTest`) a nastaví Syai jako zapnuté; po testu složku smaže. Pomocná funkce `broadcast` připíše do fronty jeden řádek jako přijímač Androidu. Pomocná funkce `cyklus` simuluje jeden běh synchronizace: o zámku rozhoduje produkční čistá funkce `BackgroundCgmService.smiVzitLease`, běh nastaví zámek na 120 s a podle `dobehne` se označí jako doběhlý.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-adaa01e2780302fe"></a>
### `main.@test:1`

**ID:** `SYMBOL-adaa01e2780302fe` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:95–136`

```dart
test('syai_alarm_do_60s_od_broadcastu_2026_10_27', () async {
```

**Účel:** Hlídá, že hodnota ze Syai se zpracuje nejpozději 60 s po příchodu, i když předchozí běh ještě drží platný zámek.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V čase 0 proběhne běh z pětiminutového časovače a doběhne. V 10 s přijde nová hodnota. Simulace pak tiká po minutě (60 až 300 s) přes `SyaiHlidacFronty.tik` s podnětem Syai a zaznamená první tik, ve kterém cyklus proběhl. Očekává, že takový tik existuje a je nejvýš 60 s po příchodu hodnoty (dřív ji vzal až pětiminutový časovač).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1ee26364a43adc9f"></a>
### `main.@test:2`

**ID:** `SYMBOL-1ee26364a43adc9f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:138–173`

```dart
test('syai_prerusen_beh_nepotvrdi_zmenu_prista_minuta_ji_vezme_2026_10_27', () async {
```

**Účel:** Hlídá, že tik, který se kvůli běžícímu běhu nedostal ke slovu, změnu fronty nepotvrdí a další minuta ji vezme.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Běh z času 0 drží zámek a nedoběhl; přijde hodnota. Tik v 60 s vrátí `false` a seznam zpracovaných běhů zůstane jen s časem 0 (souběh zakázán). Poté se běh označí jako doběhlý a tik ve 120 s vrátí `true`; zpracované běhy jsou 0 a 120 000 ms.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f3180c281004cb6e"></a>
### `main.@test:3`

**ID:** `SYMBOL-f3180c281004cb6e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:175–187`

```dart
test('syai_vyjimka_v_cyklu_zmenu_nepotvrdi_2026_10_27', () async {
```

**Účel:** Hlídá, že výjimka v cyklu změnu fronty nepotvrdí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po zápisu do fronty zavolá tik s cyklem, který vyhodí `StateError`. Tik vrátí `false` a `SyaiHlidacFronty.maNovaData` dál hlásí nová data.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a6bd4bee4194712f"></a>
### `main.@group:1`

**ID:** `SYMBOL-a6bd4bee4194712f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:189–232`

```dart
group('single-flight zůstává (smiVzitLease)', () {
```

**Účel:** Skupina „single-flight zůstává“: převzetí zámku od doběhlého běhu nesmí povolit souběh.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Lokální funkce `smi` volá `BackgroundCgmService.smiVzitLease` s výchozími hodnotami (čas 50, platnost 100, vlastník „a“). Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c465a55158762aa9"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-c465a55158762aa9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:205–216`

```dart
test('syai_lease_jen_od_dobehleho_behu_2026_10_27', () {
```

**Účel:** Pravdivostní tabulka rozhodnutí o zámku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vypršelý zámek smí vzít kdokoli; platný zámek běžná cesta nepřevezme ani po doběhnutí. Podnět Syai ho převezme jen tehdy, když značka „doběhl“ patří témuž vlastníkovi; při běžícím běhu, cizí značce, chybějícím nebo prázdném vlastníkovi ne.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f0c45c8ab2e2e834"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-f0c45c8ab2e2e834` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_alarm_do_60s_2026_10_27_test.dart:218–231`

```dart
test('syai_zapojeni_lease_v_bg_sync_2026_10_27', () {
```

**Účel:** Zdrojový test zapojení zámku v `_bgSyncCGM`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Ověří převzetí příznaku `_podnetSyaiCeka`, volání `smiVzitLease`, zápis značky „doběhl“ až za blokem `finally` jen pro vlastní zámek a nezměněnou platnost zámku 120 s.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart`

Soubor má 278 řádků (SHA-256 obsahu v LF `7067bdae33b9266f452675adc781648b16b1950ef36d95dfb67e073d8778c0cb`). Přidal ho commit `0a20899a7` (27. 10. 2026) a naposledy ho změnil `add1c72e5` (29. 10. 2026). Konstanta `_bg` je text služby na pozadí. Upozornění se ztrátou signálu (`id 3`) ani texty a kanály upozornění se nemění. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 16. Testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře od `0a20899a7` (27. 10. 2026), naposledy změněný v `add1c72e5` (29. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-2694d6db56303505"></a>
### `_telo`

**ID:** `SYMBOL-2694d6db56303505` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:29–34`

```dart
String _telo(String nazev) {
```

**Účel:** Vrátí text statické metody `nazev` ze zdroje služby na pozadí; ostatní testy v něm hledají pořadí volání.

**Vstupy:** `String nazev` – jméno statické metody.

**Výstup:** `String` – výřez zdroje od hlavičky `static Future<void> $nazev(` po další řádek začínající `\n  static ` (nebo do konce souboru).

**Postup:** Najde hlavičku metody v textu `lib/core/services/background_cgm_service.dart` načteném při startu souboru; když chybí, selže `expect` s důvodem „nenalezena“. Konec výřezu je další statický člen třídy, takže výřez stačí na kontrolu pořadí, ne na přesné hranice metody.

**Vedlejší účinky:** Žádné; zdroj je už v paměti.

**Chyby a meze:** Chybějící metoda ukončí volající test nesplněným očekáváním.

**Volající a návaznosti:** Testy zapojení v témže souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-bf38a3cc4189ced4"></a>
### `main`

**ID:** `SYMBOL-bf38a3cc4189ced4` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:36–278`

```dart
void main() {
```

**Účel:** Registrační kořen pojistek Syai z 27. 10. 2026: odesílání jen na server, který zdroj Syai zná, barva a pořadí pruhu na Přehledu a příznak „žádný živý zdroj“ i z pozadí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 11 případů.

**Postup:** Zaregistruje tři skupiny. Text služby na pozadí `lib/core/services/background_cgm_service.dart` se načte jednou při startu souboru do konstanty `_bg`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-48421d80dc816f1a"></a>
### `main.@group:1`

**ID:** `SYMBOL-48421d80dc816f1a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:39–132`

```dart
group('B-2: push Syai jen na server, který Syai zná', () {
```

**Účel:** Skupina: hodnoty Syai se odesílají jen na server, který zdroj Syai podporuje.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů nad čistými funkcemi `syai_server_podpora.dart` a nad zdrojem služby na pozadí.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d9a01480ef80c5ba"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-d9a01480ef80c5ba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:40–64`

```dart
test('version_info_bez_modules_neposilat_2026_10_27', () {
```

**Účel:** Hlídá rozpoznání podpory Syai z odpovědi serveru o verzi.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `syaiPodporaZVersionInfo` vrátí `false` pro server GlucoBite bez `modules` nebo s moduly bez `cgm_syai`, `true` pro JSON s `"cgm_syai":true` a `null` (nevíme) pro odpověď, která není ze serveru GlucoBite, a pro prázdnou mapu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5437914c44b368d8"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-5437914c44b368d8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:66–85`

```dart
test('odpoved_201_s_unknown_source_kurzor_stoji_2026_10_27', () {
```

**Účel:** Hlídá poznání odpovědi, ve které server položky odmítl jako neznámý zdroj.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `syaiOdmitnutNeznamyZdroj` vrátí `true` pro odmítnutou položku s kódem `unknown_source` i pro počítadlo `rejected_unknown_source_count`, `false` pro prázdný seznam odmítnutých a pro prázdné tělo.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8b228abba4775f66"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-8b228abba4775f66` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:87–105`

```dart
test('ulozena_podpora_plati_jen_pro_tentyz_server_a_cas_2026_10_27', () async {
```

**Účel:** Hlídá, že uložená podpora platí jen pro tentýž server a omezenou dobu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Uloží podporu pro syntetický původ na doméně `.example`. Po 5 hodinách platí, po 7 už ne; pro jiný původ se nic nenačte. Klíče podpory a stavu odesílání jsou v seznamu `SyaiKlice.prefKlice` (úklid při změně účtu).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e5b5d5471bfeaa28"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-e5b5d5471bfeaa28` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:107–121`

```dart
test('push_syai_overi_server_pred_odeslanim_a_kurzor_az_po_kontrole_2026_10_27', () {
```

**Účel:** Zdrojový test pořadí v `_bgPushSyai`: ověřit server před odesláním, kurzor posunout až po kontrole odpovědi.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. V textu metody musí jít za sebou kontrola podpory, `.post(`, kontrola odmítnutí a `SyaiFronta.posunKurzor`; návrat bez podpory leží mezi kontrolou a odesláním.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-433aab239b4ca545"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-433aab239b4ca545` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:123–131`

```dart
test('alarm_syai_nezavisi_na_pushi_2026_10_27', () {
```

**Účel:** Zdrojový test, že alarm ze Syai nezávisí na odesílání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Výběr hodnot pro alarm (`...syai.proAlarm`) je v `_bgSyncCGM` před voláním `_bgPushSyai`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b9d74c0fad75bac5"></a>
### `main.@group:2`

**ID:** `SYMBOL-b9d74c0fad75bac5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:134–176`

```dart
group('D-6: pruh Syai na Přehledu', () {
```

**Účel:** Skupina pruhu Syai na Přehledu: barva a pořadí upozornění.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-aabe784a2b833a93"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-aabe784a2b833a93` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:135–140`

```dart
test('varovani_odesilatel_je_informativni_zlute_2026_10_27', () {
```

**Účel:** Hlídá, že varování o odesílateli je informativní (žluté).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `jeSyaiPruhInformativni(kSyaiVarovaniOdesilatel)` je `true` a stránka Přehledu tuto funkci volá (zdrojový test `dashboard_page.dart`).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-62d79d18cc4b13a4"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-62d79d18cc4b13a4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:142–159`

```dart
test('syai_mlci_a_jine_hodnoty_chodi_zlute_jinak_cervene_2026_10_27', () {
```

**Účel:** Hlídá barvu pruhu „Syai mlčí“ podle toho, zda chodí jiné hodnoty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text `textSyaiNedodava` bez jiných hodnot je červený, s jinými hodnotami žlutý. Výchozí věta (i pro upozornění z pozadí) končí beze změny větou, že bez hodnot nelze hlídat alarmy; s jinými hodnotami končí dovětkem `kSyaiDovetekJineHodnotyChodi`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-200e7af5014c7999"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-200e7af5014c7999` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:161–175`

```dart
test('dexcom_neprihlasen_pred_syai_a_c_zohledni_nedavna_data_2026_10_27', () {
```

**Účel:** Zdrojový test pořadí upozornění v `_detectCgmSourceWarning` Přehledu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. V `dashboard_bloc.dart` je kontrola nepřihlášeného Dexcomu před textem Syai i před varováním o odesílateli a věta Syai dostává `jineHodnotyChodi: jineNezSyai`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d065ce229f0c45ea"></a>
### `main.@group:3`

**ID:** `SYMBOL-d065ce229f0c45ea` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:178–277`

```dart
group('ZK-7: „žádný živý zdroj" i z pozadí', () {
```

**Účel:** Skupina příznaku „žádný živý zdroj“ zapisovaného i ze služby na pozadí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-cee78eb80b94afb2"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-cee78eb80b94afb2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:179–226`

```dart
test('pravdivostni_tabulka_zadny_zivy_zdroj_2026_10_27', () {
```

**Účel:** Pravdivostní tabulka `zadnyZivyZdrojZPozadi`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se Syai vypnutým vrátí `null` (pozadí nic nemění). Syai zapnuté a mlčí, Libre mlčí a Dexcom prokazatelně ne → `true` (zapsat). Neznámý stav Dexcomu → `null`. Cyklus tří kombinací, kde žije aspoň jeden zdroj, vrací `false` (smazat).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a43a2fdeeab97690"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-a43a2fdeeab97690` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:228–258`

```dart
test('syai_zive_z_kroku_i_bez_zapisu_prefs_2026_10_27', () async {
```

**Účel:** Hlídá, že živost Syai se pozná z právě přečteného kroku fronty, i když ještě není v `SharedPreferences`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prefs mají poslední hodnotu starou hodinu. `syaiZiveVKroku` s krokem bez měření vrátí `false`, s krokem, jehož nejnovější měření je 3 minuty staré, `true`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-425fcc714812b777"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-425fcc714812b777` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_b2_d6_zk7_2026_10_27_test.dart:260–276`

```dart
test('pozadi_zapise_priznak_pred_predcasnymi_navraty_2026_10_27', () {
```

**Účel:** Zdrojový test pořadí: příznak se zapíše před předčasnými návraty z `_bgSyncCGM`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. V textu jde za sebou načtení kroku Syai, volání `zadnyZivyZdrojZPozadi` a návrat `if (!smi || !maLokalniZdroj) return;`. Přehled zapisuje zrcadlo stavu Dexcomu (`PrefKeys.cgmDexcomLiveMirror`) a upozornění s `id: 41` dál používá kanál ztráty signálu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/syai/syai_do_db_2026_10_27_test.dart`

Soubor má 141 řádků (SHA-256 obsahu v LF `b3f679c3d98bb29ef251385aae12409ffc540bd06b0cfc6f23ef85cf75ac110d`). Přidal ho commit `5240b2ef4` (26. 10. 2026) a naposledy ho změnil `e67f53bec` (26. 10. 2026). Databáze Drift běží v paměti, fronta v dočasné složce. Definic: 6. Testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře od `5240b2ef4` (26. 10. 2026), naposledy změněný v `e67f53bec` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-79ffc15bc8a642da"></a>
### `main`

**ID:** `SYMBOL-79ffc15bc8a642da` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_do_db_2026_10_27_test.dart:20–141`

```dart
void main() {
```

**Účel:** Registrační kořen testů převodu fronty Syai do místní databáze v popředí (`SyaiDoDb`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Před každým testem otevře databázi Drift v paměti (`AppDatabase.forTesting`), DAO glykémie a dočasnou složku; po testu je zavře a smaže. Pomocné funkce: `prefs` nastaví Syai zapnuté nebo vypnuté, `fronta` zapíše syntetické řádky fronty, `preved` zavolá `SyaiDoDb.preved` s uživatelem 7, s předaným `porad` (účet se nezměnil) a s živou relací.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-89c30a33a5c13108"></a>
### `main.@test:1`

**ID:** `SYMBOL-89c30a33a5c13108` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_do_db_2026_10_27_test.dart:81–106`

```dart
test('syai_do_db_zapise_pending_s_klicem_2026_10_27', () async {
```

**Účel:** Hlídá zápis měření jako čekající na odeslání s klíčem podle času měření.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dva řádky fronty se zapíšou (`zapsano` 2). Nejnovější řádek v DB má stav `pending`, uživatele 7 a `localUuid` `syai_` + čas měření v sekundách. Vlastní kurzor databáze je 2; kurzor odesílání z pozadí zůstane nenastavený.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a09cd2150c0ad01c"></a>
### `main.@test:2`

**ID:** `SYMBOL-a09cd2150c0ad01c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_do_db_2026_10_27_test.dart:108–118`

```dart
test('syai_do_db_dvakrat_kazde_mereni_jednou_2026_10_27', () async {
```

**Účel:** Hlídá, že opakovaný převod zapíše každé měření jen jednou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po prvním převodu smaže kurzor databáze a převede znovu: nic se nezapíše, jedno měření se přeskočí a v DB je jeden řádek.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d270799be18690da"></a>
### `main.@test:3`

**ID:** `SYMBOL-d270799be18690da` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_do_db_2026_10_27_test.dart:120–128`

```dart
test('syai_do_db_zmena_uctu_nic_nezapise_2026_10_27', () async {
```

**Účel:** Hlídá, že při změně účtu během převodu se nic nezapíše.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S `porad` vracejícím `false` je výsledek `prerusenoUctem`, DB je prázdná a kurzor se neposune.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8fdbedb577413aab"></a>
### `main.@test:4`

**ID:** `SYMBOL-8fdbedb577413aab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_do_db_2026_10_27_test.dart:130–136`

```dart
test('syai_do_db_vypnuto_nic_2026_10_27', () async {
```

**Účel:** Hlídá, že vypnuté Syai nic nezapíše.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S vypnutým Syai je `zapsano` 0 a DB prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4b82153bb1de4e78"></a>
### `main.@test:5`

**ID:** `SYMBOL-4b82153bb1de4e78` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_do_db_2026_10_27_test.dart:138–140`

```dart
test('syai_do_db_kurzor_v_uklidu_uctu_2026_10_27', () {
```

**Účel:** Hlídá, že kurzor databáze patří mezi klíče úklidu účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyaiKlice.prefKlice` obsahuje `prefKurzorDb`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart`

Soubor má 269 řádků (SHA-256 obsahu v LF `4f3e0970846ddb680537052d25bf0c14303c266326a69c84af9d03caa04f3939`). Přidal ho commit `90b1dc486` (26. 10. 2026), dalších 2 commitů ho měnilo do `c58c7884d` (27. 10. 2026). Pevný čas `ted` (27. 10. 2026 3:00) je konstanta souboru. Čistá logika nad dočasnou složkou bez Androidu, databáze a sítě; jeden test čte konstanty Dexcomu a schéma serveru. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 18. Testy celkem: 13 případů.

**Platnost:** Testový kód repozitáře od `90b1dc486` (26. 10. 2026), naposledy změněný v `c58c7884d` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-18f2ca52f21c204a"></a>
### `radek`

**ID:** `SYMBOL-18f2ca52f21c204a` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:21–36`

```dart
String radek({
```

**Účel:** Sestaví jeden řádek fronty Syai jako JSON přesně v tvaru, jaký zapisuje přijímač v Kotlinu.

**Vstupy:** `dateMs` (čas měření), `sgv` (hodnota v mg/dL), `prijato` (pořadí přijetí); volitelně `odesilatel`, `podpis` (výchozí `aa`) a `direction` (výchozí `Flat`, `null` pole vynechá).

**Výstup:** `String` – JSON objekt s poli `date`, `sgv`, případně `direction`, `odesilatel`, `podpis_sha256` a `prijato`.

**Postup:** Složí mapu a zakóduje ji `jsonEncode`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol vstupu.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-2cfbb685e0ed123d"></a>
### `minutyZpet`

**ID:** `SYMBOL-2cfbb685e0ed123d` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:38–39`

```dart
int minutyZpet(int m) =>
```

**Účel:** Čas v milisekundách daný počet minut před pevným časem testu `ted` (27. 10. 2026 3:00).

**Vstupy:** `int m` – minuty.

**Výstup:** `int` – milisekundy od epochy.

**Postup:** `ted.subtract(Duration(minutes: m))`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-20b949b18558ecff"></a>
### `main`

**ID:** `SYMBOL-20b949b18558ecff` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:41–269`

```dart
void main() {
```

**Účel:** Registrační kořen testů fronty měření Syai: meze a čas jako u Dexcomu a serveru a fronta, do které se jen přidává a čte se kurzorem.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 13 případů.

**Postup:** Před každým testem vytvoří dočasnou složku, po testu ji smaže. Lokální funkce `fronta` vrátí soubor fronty a `zapis` do něj připíše řádky. Zaregistruje dvě skupiny.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-fc4a56373186bd6e"></a>
### `main.@group:1`

**ID:** `SYMBOL-fc4a56373186bd6e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:62–120`

```dart
group('rozsah a čas — STEJNÁ pravidla jako Dexcom / server (K-VLNA-5)', () {
```

**Účel:** Skupina „rozsah a čas“: stejná pravidla jako Dexcom a server.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7fb5b90f7dccbcd1"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-7fb5b90f7dccbcd1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:63–81`

```dart
test('syai_rozsah_jako_dexcom_2026_10_27', () async {
```

**Účel:** Hlídá meze přijaté hodnoty a posun kurzoru i přes odmítnuté řádky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Šest řádků s hodnotami kolem dolní i horní meze a s nulou a zápornou hodnotou. `SyaiFronta.vyber` vrátí tři hodnoty v rozsahu (meze včetně), tři odmítne (`zahozenoRozsah`) a nový kurzor je 6, takže odmítnuté se znovu nečtou. Komentář uvádí, že převod používá jedinou konstantu mobilu 18,0.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-923b4894719878cb"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-923b4894719878cb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:83–94`

```dart
test('syai_rozsah_konstanty_shodne_s_dexcomem_a_serverem_2026_10_27', () {
```

**Účel:** Hlídá, že meze a dovolený posun do budoucnosti jsou stejné ve třech místech.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyaiKlice.minMmol` 0,5 a `maxMmol` 40,0; zdroj `dexcom_share_service.dart` obsahuje stejnou podmínku a schéma serveru `../backend/schemas/glucose.py` meze `ge=0.5, le=40.0` a `MAX_FUTURE_GLUCOSE_SKEW` 15 minut, který odpovídá `SyaiKlice.maxPosunDoBudoucnosti`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7f95757b9ca3a952"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-7f95757b9ca3a952` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:96–109`

```dart
test('syai_budouci_cas_nad_15_min_odmitnut_2026_10_27', () async {
```

**Účel:** Hlídá odmítnutí měření s časem víc než 15 minut v budoucnosti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z řádků za 14 minut, za 16 minut a v roce 2099 projde jen první; `zahozenoBudoucnost` je 2.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0dc47add43d599fd"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-0dc47add43d599fd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:111–119`

```dart
test('syai_prevod_mgdl_na_mmol_a_klic_idempotence_2026_10_27', () async {
```

**Účel:** Hlídá převod mg/dL na mmol/l, klíč idempotence a oříznutí času na sekundy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hodnota se dělí 18,0, `idempotencyKey` je `syai_` + sekundy, `cas` má milisekundy oříznuté a `direction` se přenese.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-484f33dc13369c80"></a>
### `main.@group:2`

**ID:** `SYMBOL-484f33dc13369c80` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:122–268`

```dart
group('fronta jen přidávání + kurzor (K-VLNA-4)', () {
```

**Účel:** Skupina „fronta jen přidávání + kurzor“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 9 testů; celkem 9 případů.

**Postup:** Zaregistruje devět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-265839f553aa54ea"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-265839f553aa54ea` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:123–133`

```dart
test('syai_vyber_frontu_nemeni_2026_10_27', () async {
```

**Účel:** Hlídá, že výběr soubor fronty nemění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bajty souboru po dvou výběrech (bez kurzoru a s kurzorem) jsou stejné jako předtím.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-51f43e768ab51631"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-51f43e768ab51631` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:135–147`

```dart
test('syai_kurzor_vrati_jen_novejsi_2026_10_27', () async {
```

**Účel:** Hlídá, že kurzor vrátí jen novější řádky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze tří řádků s pořadím 10–12 vrátí výběr od kurzoru 11 jen poslední a nový kurzor 12; od kurzoru 12 je dávka prázdná a bez nového kurzoru.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a68d586e66a290b1"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-a68d586e66a290b1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:149–162`

```dart
test('syai_backfill_starsiho_mereni_se_neztrati_2026_10_27', () async {
```

**Účel:** Hlídá, že pozdě doručené starší měření se neztratí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kurzor jde podle pořadí přijetí, ne podle času měření: starší měření připsané po prvním výběru vrátí druhý výběr.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-73effbeb38a104df"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-73effbeb38a104df` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:164–183`

```dart
test('syai_neuplny_posledni_radek_pocka_2026_10_27', () async {
```

**Účel:** Hlídá, že nedopsaný poslední řádek počká.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek bez koncového zalomení se nepřečte, kurzor zůstane 1 a nic se nezahodí jako vadný tvar; po dopsání ho další výběr vrátí.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d02ea94d89db3838"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-d02ea94d89db3838` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:185–196`

```dart
test('poskozena_fronta_syai_nespadne_2026_10_27', () async {
```

**Účel:** Hlídá, že poškozená fronta nespadne.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze vadného JSON, bajtů mimo UTF-8, pole místo objektu a řádku s textovým časem se zahodí čtyři řádky; jediný platný projde.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-32710aef53151e4e"></a>
### `main.@group:2.@test:6`

**ID:** `SYMBOL-32710aef53151e4e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:198–202`

```dart
test('chybejici_fronta_prazdna_davka_2026_10_27', () async {
```

**Účel:** Hlídá chybějící soubor fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výběr vrátí prázdnou dávku bez nového kurzoru.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5cf5ec8aced93114"></a>
### `main.@group:2.@test:7`

**ID:** `SYMBOL-5cf5ec8aced93114` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:204–219`

```dart
test('syai_dva_dily_fronty_po_otoceni_2026_10_27', () async {
```

**Účel:** Hlídá čtení dvou dílů fronty po otočení souboru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádky ze staršího dílu (`souborFrontaStara`) a z aktuálního se vrátí ve správném pořadí a kurzor je 3.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0777011075eb98ad"></a>
### `main.@group:2.@test:8`

**ID:** `SYMBOL-0777011075eb98ad` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:221–232`

```dart
test('syai_duplicitni_mereni_jednou_2026_10_27', () async {
```

**Účel:** Hlídá, že opakovaně poslané měření je v dávce jednou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tři řádky se stejnou sekundou měření dají jednu položku a `duplicit` 2.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ff4224965fba42cc"></a>
### `main.@group:2.@test:9`

**ID:** `SYMBOL-ff4224965fba42cc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_fronta_2026_10_27_test.dart:234–267`

```dart
test('syai_dva_izolaty_fronta_kazde_mereni_jednou_2026_10_27', () async {
```

**Účel:** Hlídá souběh dvou čtenářů fronty (služba v popředí a WorkManager).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Šest řádků vybere první čtenář; po připsání sedmého vybere druhý se stejným starým kurzorem. Sloučení podle klíče idempotence dá sedm měření, každé jednou. `SyaiFronta.posunKurzor` kurzor jen zvyšuje: menší hodnota pomalejšího čtenáře ho nestáhne a výběr od 7 je prázdný.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart`

Soubor má 291 řádků (SHA-256 obsahu v LF `e9cb08317913dcb98ffbe77e58e66182c3753bb506fe3060b341587bd23e4d0e`). Přidal ho commit `f4a7898b1` (11. 11. 2026). Glykémii ze Syai lze od 11. 11. 2026 číst i z Health Connect (aplikace Syai do něj zapisuje). Kontrakt hlídá čtenáře v Kotlinu, přijímač, manifest a most v Dartu. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 17. Testy celkem: 13 případů.

**Platnost:** Testový kód repozitáře od `f4a7898b1` (11. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.46.0+60 (`2aef011b2`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-49e965aca2f0ff91"></a>
### `main`

**ID:** `SYMBOL-49e965aca2f0ff91` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:39–291`

```dart
void main() {
```

**Účel:** Registrační kořen testů čtení glykémie ze Syai přes Health Connect (11. 11. 2026): kontrakt mezi čtenářem v Kotlinu, přijímačem, manifestem a Dartem, most v Dartu a karta Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 13 případů.

**Postup:** Konstanty `_ctenar`, `_prijimac`, `_aktivita` a `_manifest` jsou cesty ke zdrojům Androidu. Zaregistruje tři skupiny.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-991c8e6291cd1629"></a>
### `main.@group:1`

**ID:** `SYMBOL-991c8e6291cd1629` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:42–160`

```dart
group('kontrakt Kotlin ↔ manifest ↔ Dart', () {
```

**Účel:** Skupina zdrojových testů kontraktu Kotlin ↔ manifest ↔ Dart.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Při registraci jednou načte text čtenáře `SyaiHealthConnect.kt`, přijímače `SyaiBroadcastReceiver.kt`, `MainActivity.kt` a `AndroidManifest.xml`; zaregistruje sedm testů. Všechny jen hledají řetězce v textu.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a980d48bed7bb0ac"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-a980d48bed7bb0ac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:48–61`

```dart
test('čte JEN záznamy appky Syai (filtr původu + pojistka)', () {
```

**Účel:** Hlídá, že čtenář bere jen záznamy glykémie zapsané aplikací Syai.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čtenář čte `BloodGlucoseRecord`, filtruje původ `DataOrigin(SyaiBroadcastReceiver.BALICEK_SYAI)` a záznam s jiným balíčkem ještě jednou vyřadí; konstanta balíčku v přijímači odpovídá `SyaiKlice.balicekSyai`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-dea678d043463918"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-dea678d043463918` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:63–69`

```dart
test('do fronty jde čas MĚŘENÍ (⛔ čas přečtení) v mg/dL', () {
```

**Účel:** Hlídá, že do fronty jde čas měření z Health Connect, ne čas přečtení, a hodnota v mg/dL.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čtenář bere `z.time.toEpochMilli()` do pole `date`, hodnotu `inMilligramsPerDeciliter` do `sgv` a typ `sgv`. Stáří hodnoty tak dál hlídají stávající brány.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d186a2cd8365e141"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-d186a2cd8365e141` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:71–95`

```dart
test('stejná fronta a brána jako broadcast, zápis pod zámkem', () {
```

**Účel:** Hlídá stejnou frontu a bránu „zapnuto“ jako u broadcastu a zápis pod zámkem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V přijímači jde za vstupem `pripisZHealthConnect` kontrola souboru „zapnuto“, `synchronized(ZAMEK)` a `zpracujData(…)`; broadcast v `onReceive` je pod týmž zámkem. Čtenář kontroluje stejnou bránu, zapisuje jen přes přijímač (žádný `FileOutputStream`) a jeho `MAX_POLOZEK_DAVKY` je menší než `MAX_POLOZEK` přijímače.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c374875534897da6"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-c374875534897da6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:97–104`

```dart
test('za předané až po úspěšném zápisu (⛔ ztráta při chybě)', () {
```

**Účel:** Hlídá, že záznam se označí jako předaný až po úspěšném zápisu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `predano.add(` stojí za podmínkou `pripisZHealthConnect(…) >= 0` a přijímač při výjimce vrací −1, ne 0.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c9964d4caa5f0381"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-c9964d4caa5f0381` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:106–118`

```dart
test('izolace: nic neloguje, žádný Flutter / síť, vše v try/catch', () {
```

**Účel:** Hlídá izolaci čtenáře: nic nezapisuje do logu, nepoužívá Flutter ani síť a chyby zachytává.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Mezi importy není `io.flutter`, `java.net` ani `android.util.Log`; text neobsahuje `Log.` ani `println` a má aspoň šest bloků `catch (e: Throwable)`. Ve stejném procesu běží alarm nízké glykémie.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-33d6accb7d232037"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-33d6accb7d232037` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:120–137`

```dart
test('manifest: obě oprávnění + spouštěč exported=false', () {
```

**Účel:** Hlídá oprávnění v manifestu a nevystavený spouštěč.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Manifest žádá `READ_BLOOD_GLUCOSE` a `READ_HEALTH_DATA_IN_BACKGROUND`; poskytovatel `.SyaiHealthConnectStart` má `exported="false"` a autoritu `${applicationId}.syaihcstart`; čtenář definuje třídu `SyaiHealthConnectStart` jako `ContentProvider`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-66442db1718943f3"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-66442db1718943f3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:139–159`

```dart
test('kanál a metody sedí s Dartem; žádá jen 2 nová oprávnění', () {
```

**Účel:** Hlídá shodu kanálu a metod s Dartem a to, že aplikace žádá jen dvě nová oprávnění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `MainActivity.kt` má kanál `SyaiHealthConnect.kanalHc` a větve metod stavu a žádosti; větev žádosti bere jen `OPRAVNENI_GLUKOZA` a `OPRAVNENI_POZADI`, ne celé `hcReadPermissions()`. Cyklus přes šest klíčů mapy stavu ověří, že je čtenář posílá.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-02845c0b4cb77bdd"></a>
### `main.@group:2`

**ID:** `SYMBOL-02845c0b4cb77bdd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:162–208`

```dart
group('Dart most', () {
```

**Účel:** Skupina mostu v Dartu (`SyaiHcStav`, `SyaiHealthConnect`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a2c54eb97af54b12"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-a2c54eb97af54b12` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:163–180`

```dart
test('stav z mapy', () {
```

**Účel:** Hlídá převod mapy stavu z Kotlinu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Mapa s dostupným Health Connect, povolenou glykémií a nepovoleným čtením na pozadí dá `vsePovoleno` `false` a `nabidnoutPovoleni` `true`; nenulový čas posledního čtení je vyplněný, nulový čas posledního měření je `null`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ce3954448c135270"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-ce3954448c135270` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:182–193`

```dart
test('vše povoleno ⇒ nic nenabízet; nedostupné ⇒ nenabízet', () {
```

**Účel:** Hlídá, kdy karta nabízí povolení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vše povoleno → nic nenabízet. Health Connect nedostupný → nenabízet a stav glykémie je `null` (neznámý), ne `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-41c8157ed9515ea3"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-41c8157ed9515ea3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:195–207`

```dart
test('chyba kanálu ⇒ null (⟨nevíme⟩), ⛔ nikdy „nepovoleno"', () async {
```

**Účel:** Hlídá, že chyba kanálu znamená neznámý stav, nikdy „nepovoleno“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní obsluha kanálu vyhodí `PlatformException`; `stav()` vrátí `null` a `pozadat()` chybu spolkne.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-bd2a035055f1ff30"></a>
### `main.@group:3`

**ID:** `SYMBOL-bd2a035055f1ff30` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:210–290`

```dart
group('karta Syai', () {
```

**Účel:** Skupina widgetových testů části Health Connect na kartě zapnutí Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Před každým testem vyprázdní `SharedPreferences` a vytvoří dočasnou složku. Lokální funkce `postav` nastaví náhradní kanál (zapisuje volané metody, na dotaz stavu vrací zadanou mapu), zvětší testovací okno a vykreslí `SyaiZapnutiKarta` v češtině s pevnými hodinami, příznakem Androidu a mostem na náhradní kanál. Zaregistruje tři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-953e75c29bec82ef"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-953e75c29bec82ef` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:260–273`

```dart
testWidgets('chybí čtení na pozadí ⇒ varování + tlačítko Povolit', (tester) async {
```

**Účel:** Hlídá varování a tlačítko „Povolit“, když chybí čtení na pozadí.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Karta ukáže nadpis „Health Connect“, prvek `syai-hc-chybi-pozadi` a tlačítko `syai-hc-povolit`; klepnutí zavolá metodu žádosti o oprávnění.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-0c044d71e009033f"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-0c044d71e009033f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:275–283`

```dart
testWidgets('vše povoleno ⇒ ✅, žádné tlačítko', (tester) async {
```

**Účel:** Hlídá stav „vše povoleno“.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Karta ukáže prvek `syai-hc-ok` a tlačítko „Povolit“ chybí.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-8dc50f57f6cd7933"></a>
### `main.@group:3.@testWidgets:3`

**ID:** `SYMBOL-8dc50f57f6cd7933` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_health_connect_2026_11_11_test.dart:285–289`

```dart
testWidgets('Health Connect chybí ⇒ řekne to (DK11)', (tester) async {
```

**Účel:** Hlídá, že nedostupný Health Connect karta řekne a nic nenabízí.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Karta ukáže prvek `syai-hc-nedostupne` a tlačítko „Povolit“ chybí.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

## Soubor `mobile/test/core/services/syai/syai_kontrakt_kotlin_dart_2026_10_27_test.dart`

Soubor má 105 řádků (SHA-256 obsahu v LF `82f87f998905d5c1ecafd12c8d352e500361056da6bba7a7d55cbb7f5b402296`). Přidal ho commit `90b1dc486` (26. 10. 2026). Přijímač broadcastu je exportovaný (volá ho jiná aplikace), proto test hlídá, že nic nepočítá, nevolá Flutter ani síť a nezapisuje hodnoty do logu. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 4. Testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře od `90b1dc486` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-ccb89ef62d5a11b8"></a>
### `main`

**ID:** `SYMBOL-ccb89ef62d5a11b8` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_kontrakt_kotlin_dart_2026_10_27_test.dart:21–105`

```dart
void main() {
```

**Účel:** Registrační kořen zdrojových testů kontraktu mezi přijímačem broadcastu Syai v Kotlinu a Dartem a izolace přijímače (26. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Konstanty `_kt` a `_manifest` jsou cesty ke zdrojům Androidu. Při registraci načte text přijímače a manifestu a zaregistruje tři testy. Přijímač a Dart si předávají data jen soubory, proto se jména musí shodovat znak po znaku.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-03d970c2855958c1"></a>
### `main.@test:1`

**ID:** `SYMBOL-03d970c2855958c1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_kontrakt_kotlin_dart_2026_10_27_test.dart:25–65`

```dart
test('syai_kontrakt_kotlin_dart_2026_10_27', () {
```

**Účel:** Hlídá shodu jmen akce, balíčku, složky, souborů a polí řádku mezi Kotlinem a `SyaiKlice`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Přijímač má konstanty `AKCE`, `BALICEK_SYAI`, `SLOZKA`, `SOUBOR_ZAPNUTO`, `SOUBOR_FRONTA`, `SOUBOR_FRONTA_STARA`, `SOUBOR_CITACE` a `MAX_BAJTU_DILU` s hodnotami z `SyaiKlice`. Cyklus přes šest polí řádku (čas, hodnota, směr, odesílatel, podpis, pořadí přijetí) ověří zápis `radek.put("…"`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d01eb839a05a7ea8"></a>
### `main.@test:2`

**ID:** `SYMBOL-d01eb839a05a7ea8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_kontrakt_kotlin_dart_2026_10_27_test.dart:67–85`

```dart
test('syai_prijimac_izolovany_bez_flutteru_site_a_logu_2026_10_27', () {
```

**Účel:** Hlídá izolaci přijímače: bez Flutteru, sítě a logování, brána „zapnuto“ před zpracováním a zápis jen připojením.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Importy nemají `io.flutter`, `java.net`, `okhttp` ani `android.util.Log`; text nemá `Log.`. Kontrola souboru „zapnuto“ je před `zpracuj(context, slozka, intent)` a fronta se otevírá `FileOutputStream(fronta, true)`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-bc2288ee4d021c36"></a>
### `main.@test:3`

**ID:** `SYMBOL-bc2288ee4d021c36` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_kontrakt_kotlin_dart_2026_10_27_test.dart:87–104`

```dart
test('syai_manifest_receiver_jen_s_akci_syai_2026_10_27', () {
```

**Účel:** Hlídá deklaraci přijímače v manifestu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Blok `<receiver>` přijímače je exportovaný, má právě jednu akci (akci Syai) a manifest deklaruje viditelnost balíčku Syai (Android 11+), bez které nejde zjistit podpis.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart`

Soubor má 317 řádků (SHA-256 obsahu v LF `93f983184ba1d4c7f9092e808d87174a617eb3ff5d545b65d884fbd9c12fb626`). Přidal ho commit `5240b2ef4` (26. 10. 2026), dalších 2 commitů ho měnilo do `c58c7884d` (27. 10. 2026). Konstanta `_src` je text služby na pozadí. Výběr řady pro alarm se volá skutečnou čistou funkcí `selectAlarmSeries`; prahy se nehodnotí. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 19. Testy celkem: 13 případů.

**Platnost:** Testový kód repozitáře od `5240b2ef4` (26. 10. 2026), naposledy změněný v `c58c7884d` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-8e3437d8d11068ea"></a>
### `_telo`

**ID:** `SYMBOL-8e3437d8d11068ea` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:23–28`

```dart
String _telo(String nazev) {
```

**Účel:** Vrátí text statické metody `nazev` ze zdroje služby na pozadí; ostatní testy v něm hledají pořadí volání.

**Vstupy:** `String nazev` – jméno statické metody.

**Výstup:** `String` – výřez zdroje od hlavičky `static Future<void> $nazev(` po další řádek začínající `\n  static ` (nebo do konce souboru).

**Postup:** Najde hlavičku metody v textu `lib/core/services/background_cgm_service.dart` načteném při startu souboru; když chybí, selže `expect` s důvodem „nenalezena“. Konec výřezu je další statický člen třídy, takže výřez stačí na kontrolu pořadí, ne na přesné hranice metody.

**Vedlejší účinky:** Žádné; zdroj je už v paměti.

**Chyby a meze:** Chybějící metoda ukončí volající test nesplněným očekáváním.

**Volající a návaznosti:** Testy zapojení v témže souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-25417acaa3878225"></a>
### `main`

**ID:** `SYMBOL-25417acaa3878225` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:30–317`

```dart
void main() {
```

**Účel:** Registrační kořen testů kroku fronty Syai ve smyčce na pozadí (26. 10. 2026): alarmová cesta, odesílání za kurzorem, hlídač fronty v minutovém tiku a zapojení ve službě.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 13 případů.

**Postup:** Před každým testem vytvoří dočasnou složku, po testu ji smaže. Pomocné funkce: `prefs` (Syai zapnuté nebo vypnuté, volitelně kurzor odesílání), `fronta` (zapíše syntetické řádky fronty) a `libre` (syntetický bod LibreLinkUp jako mapa). Zaregistruje čtyři skupiny.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b8c1bea77e525351"></a>
### `main.@group:1`

**ID:** `SYMBOL-b8c1bea77e525351` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:77–182`

```dart
group('🔴 alarmy ze Syai', () {
```

**Účel:** Skupina „alarmy ze Syai“: hodnoty z fronty jdou do stejného výběru řady pro alarm jako ostatní zdroje.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů nad `nactiKrokSyai` a `BackgroundCgmService.selectAlarmSeries` s výchozí prioritou zdrojů. Prahy a rozhodnutí alarmu se tu nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-79bb2755481b648c"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-79bb2755481b648c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:78–88`

```dart
test('syai_vypnuty_krok_prazdny_smycka_jako_driv_2026_10_27', () async {
```

**Účel:** Hlídá, že vypnuté Syai dá prázdný krok a smyčka běží jako dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Krok má `zapnuto` `false` a prázdné seznamy pro alarm i k odeslání.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-53661216f8725f6c"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-53661216f8725f6c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:90–106`

```dart
test('syai_hypo_z_fronty_zazvoni_2026_10_27', () async {
```

**Účel:** Hlídá, že když je Syai jediný zdroj, výběr pro alarm vezme řadu ze Syai.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze tří řádků fronty vybere `selectAlarmSeries` zdroj `syai`, nejnovější bod odpovídá převodu poslední hodnoty a řada má tři body pro trend.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-29b23721301884b8"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-29b23721301884b8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:108–119`

```dart
test('syai_hypo_vedle_libre_zazvoni_2026_10_27', () async {
```

**Účel:** Hlídá, že hodnota Syai vedle Libre se ve výběru vyhodnotí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S bodem Libre a bodem Syai je `evaluatesAll` `true` a čerstvá řada zdroje `syai` má převedenou hodnotu (dělení 18,0).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0e8b2d6c807e86ea"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-0e8b2d6c807e86ea` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:121–134`

```dart
test('poskozena_fronta_syai_libre_dal_zvoni_2026_10_27', () async {
```

**Účel:** Hlídá, že poškozená fronta Syai nezastaví alarm z Libre.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z nečitelné fronty je krok zapnutý, ale bez bodů; výběr vezme zdroj `libre_linkup` a jeho hodnotu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-63e1a6cec7d49f77"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-63e1a6cec7d49f77` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:136–152`

```dart
test('fronta_syai_casovy_limit_2026_10_27', () async {
```

**Účel:** Hlídá časový limit čtení fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhradní čtení (`cteni`) nikdy neskončí; s limitem 50 ms vrátí krok zapnutý, prázdný a s chybou `syai_timeout` místo výjimky, takže Libre pokračuje.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-63a8d029e1d9d505"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-63a8d029e1d9d505` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:154–181`

```dart
test('syai_trend_jako_dexcom_2026_10_27', () async {
```

**Účel:** Hlídá, že řada Syai prochází výběrem stejně jako Dexcom, takže trend se nemění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Čtyři body v pětiminutovém rytmu (cyklus v seznamu) projdou výběrem jednou jako Syai a jednou přeznačené na `dexcom_share`; hodnoty i časy řad se shodují.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4d06c5a88a610237"></a>
### `main.@group:2`

**ID:** `SYMBOL-4d06c5a88a610237` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:184–219`

```dart
group('push a kurzor', () {
```

**Účel:** Skupina „push a kurzor“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-2627a096ad3d86f2"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-2627a096ad3d86f2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:185–205`

```dart
test('syai_k_odeslani_jen_za_kurzorem_2026_10_27', () async {
```

**Účel:** Hlídá, že k odeslání jdou jen měření za kurzorem, alarm vidí celou řadu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S kurzorem 11 má krok tři body pro alarm, jeden k odeslání se zdrojem `syai_app` a klíčem s předponou `SyaiKlice.predponaIdempotence`, nový kurzor 12 a jedno nové měření.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-03143d28a831070c"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-03143d28a831070c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:207–218`

```dart
test('syai_cerstve_jen_do_15_min_2026_10_27', () async {
```

**Účel:** Hlídá čerstvost do 15 minut a čas nejnovějšího měření.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze dvou měření (40 a 3 minuty stará) je čerstvé jedno a `nejnovejsiMereniMs` odpovídá tomu tříminutovému.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-05b0de92a2966d28"></a>
### `main.@group:3`

**ID:** `SYMBOL-05b0de92a2966d28` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:221–255`

```dart
group('hlídač fronty v 60s tiku', () {
```

**Účel:** Skupina hlídače fronty v minutovém tiku.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-79cb12270d4c6a18"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-79cb12270d4c6a18` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:222–254`

```dart
test('syai_hlidac_spusti_cyklus_jen_pri_zmene_2026_10_27', () async {
```

**Účel:** Hlídá, že hlídač spustí cyklus jen při změně fronty a jen se zapnutým Syai.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lokální cyklus počítá spuštění. Po zápisu hlásí `maNovaData` změnu, tik cyklus spustí a změnu potvrdí; druhý tik bez změny cyklus nespustí (počet 1). Nový řádek změnu znovu ohlásí. S vypnutým Syai hlídač změnu nehlásí a tik cyklus nespustí.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5dc2091cc7bc01c6"></a>
### `main.@group:4`

**ID:** `SYMBOL-5dc2091cc7bc01c6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:257–316`

```dart
group('zapojení v BackgroundCgmService (zdroják)', () {
```

**Účel:** Skupina zapojení ve zdroji `BackgroundCgmService`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f03a9643575bfcae"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-f03a9643575bfcae` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:258–273`

```dart
test('uklid_llu_pri_zivem_syai_2026_10_27', () {
```

**Účel:** Hlídá úklid zrcadla LibreLinkUp, když data dodává jiný doložený zdroj.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `isDolozenyJinyZdrojNezLibre` vrací `true` pro `syai_app` a `dexcom_share`, `false` pro `libre_api`, `server` a `null`; `_bgSyncCGM` ji volá místo dřívějšího `isDexcomSource`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4e9a3e5237c788ad"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-4e9a3e5237c788ad` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:275–300`

```dart
test('syai_zapojeni_v_bg_sync_2026_10_27', () {
```

**Účel:** Zdrojový test zapojení kroku Syai v `_bgSyncCGM` a `_bgPushSyai`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Text načte krok Syai, za místní zdroj bere i zapnuté Syai, přidá body Syai do výběru pro alarm, zapíše stav Syai až po kontrole účtu a odesílá jen s adresou a tokenem; v `_bgPushSyai` se kurzor posune až po odpovědi 200.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-97ab45ee2c29d02f"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-97ab45ee2c29d02f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:302–308`

```dart
test('syai_varovani_existujicim_kanalem_2026_10_27', () {
```

**Účel:** Hlídá, že varování Syai používá existující kanál upozornění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `_bgZapisStavSyai` volá `_showDataSourceInfoNotification(` s `syaiVarovaniNoticeId`, nezakládá nový `AndroidNotificationChannel` a identifikátor upozornění je 47.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-277545d21ca1d248"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-277545d21ca1d248` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_krok_pozadi_2026_10_27_test.dart:310–315`

```dart
test('syai_60s_tik_spusti_cyklus_2026_10_27', () {
```

**Účel:** Hlídá, že minutový tik v `_checkAlarms` volá hlídač fronty s cyklem podnětu Syai.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text obsahuje `SyaiHlidacFronty.tik(` a `cyklus: _bgSyncCGMZPodnetuSyai`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart`

Soubor má 161 řádků (SHA-256 obsahu v LF `8b3e845593cdeb51423c96c037f916db1f29fc3c3709cf1fa6364dc04ef83bcd`). Přidal ho commit `534d2f78a` (29. 10. 2026) a naposledy ho změnil `fce204a8b` (5. 11. 2026). Testy z 29. 10. 2026: nečitelný soubor odložené fronty se v počtu hlásí jako „nevíme“ a nesmaže se; chyba dotazu do databáze zapíše diagnostiku. Jeden zdrojový test upravil commit z 5. 11. 2026. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 10. Testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře od `534d2f78a` (29. 10. 2026), naposledy změněný v `fce204a8b` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování z commitu vzniku obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Změnu testu i chování z `fce204a8b` (5. 11. 2026) obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`).

<a id="symbol-87f716620fb297df"></a>
### `_PadajiciDotazDao`

**ID:** `SYMBOL-87f716620fb297df` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:29–37`

```dart
class _PadajiciDotazDao extends GlucoseReadingDao {
```

**Účel:** Náhradní DAO glykémie, jehož dotaz „už je v databázi?“ vždy selže zadanou chybou.

**Vstupy:** Databáze předaná nadtřídě a `Object chyba`.

**Výstup:** Instance `GlucoseReadingDao` s přepsanou metodou dotazu.

**Postup:** Dědí ze skutečného DAO; přepisuje jen `existsByTimestampAndSource`.

**Vedlejší účinky:** Žádné mimo testovací databázi v paměti.

**Chyby a meze:** Dotaz vrací chybu záměrně.

**Volající a návaznosti:** Test diagnostiky chyb dotazu v `main`.

**Čas a souběh:** Asynchronní metody DAO.

<a id="symbol-42bbeab2ac5373b8"></a>
### `_PadajiciDotazDao.new`

**ID:** `SYMBOL-42bbeab2ac5373b8` · **Druh:** konstruktor · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:30–30`

```dart
_PadajiciDotazDao(super.db, this.chyba);
```

**Účel:** Konstruktor náhradního DAO.

**Vstupy:** `super.db`, `this.chyba`.

**Výstup:** Nová instance.

**Postup:** Předá databázi nadtřídě a uloží chybu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test diagnostiky chyb dotazu.

**Čas a souběh:** Synchronní.

<a id="symbol-34a5cfb0a5f96f88"></a>
### `_PadajiciDotazDao.existsByTimestampAndSource`

**ID:** `SYMBOL-34a5cfb0a5f96f88` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:35–36`

```dart
Future<bool> existsByTimestampAndSource(DateTime ts, String source) =>
```

**Účel:** Přepsaný dotaz, zda měření se stejným časem a zdrojem už je v databázi.

**Vstupy:** `DateTime ts`, `String source` (nepoužité).

**Výstup:** `Future<bool>`, který skončí chybou `chyba`.

**Postup:** Vrátí `Future<bool>.error(chyba)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vždy chyba (chyba souborového systému nebo vypršení času).

**Volající a návaznosti:** `SyaiDoDb.preved` při převodu fronty.

**Čas a souběh:** Asynchronní.

<a id="symbol-ef5b5a93292b683a"></a>
### `main`

**ID:** `SYMBOL-ef5b5a93292b683a` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:39–161`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 29. 10. 2026: u Syai nic nezmizí potichu – nečitelný soubor odložené fronty a chyba dotazu do databáze.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 5 případů.

**Postup:** Před každým testem otevře databázi Drift v paměti a dočasnou složku, po testu je zavře a smaže. Pomocná funkce `pripis` zapíše do souboru syntetické řádky fronty pro zadaná stáří. Zaregistruje dvě skupiny.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-bd2cb40ea4235bee"></a>
### `main.@group:1`

**ID:** `SYMBOL-bd2cb40ea4235bee` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:78–130`

```dart
group('R2-14: nečitelná odložená fronta', () {
```

**Účel:** Skupina nečitelné odložené fronty (soubory s předponou `SyaiKlice.predponaZachrany`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Konstanty skupiny `citelny` a `necitelny` jsou jména dvou souborů; lokální funkce `priprav` zapíše čitelný soubor a soubor s bajty mimo UTF-8. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5ad3556cba75174d"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-5ad3556cba75174d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:90–103`

```dart
test('r2_14_necitelny_soubor_v_poctu_nevime_2026_10_29', () async {
```

**Účel:** Hlídá, že nečitelný soubor udělá z počtu „nevíme“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `nactiZachranuSNecitelnymi` vrátí dvě položky a jméno nečitelného souboru; souhrn před smazáním účtu má počet odložených měření `null` (ne menší číslo) a `maCoUlozit` `true`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c24dc9d5905f95ed"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-c24dc9d5905f95ed` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:105–117`

```dart
test('r2_14_necitelny_soubor_se_po_smazani_uctu_nesmaze_2026_10_29', () async {
```

**Účel:** Hlídá, že nečitelný soubor se nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ke smazání se nabídne jen čitelný soubor; po `smazZachranu` čitelný zmizí a nečitelný zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ffd10994b6fb5426"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-ffd10994b6fb5426` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:123–129`

```dart
test('r2_14_my_data_nemaze_frontu_bez_potvrzeni_2026_10_29', () {
```

**Účel:** Zdrojový test stránky Moje data: frontu Syai nemaže bez potvrzení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. `my_data_page.dart` nevolá `SyaiNastaveni.smazZachranu(` ani `seznamZachranySync(dir)` a volá nabídku `nabidnoutUklidPoSmazaniUctu(context)`. Test v této podobě upravil commit z 5. 11. 2026 (úklid po smazání účtu jen po potvrzení).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-881e36803f6317c8"></a>
### `main.@group:2`

**ID:** `SYMBOL-881e36803f6317c8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:132–160`

```dart
group('R2-15: chyba dotazu do DB ⇒ V-4 diagnostika', () {
```

**Účel:** Skupina chyby dotazu do databáze při převodu fronty: diagnostika se zapíše.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 2 případy.

**Postup:** Cyklus přes dvě chyby (chyba souborového systému „database is locked“ a vypršení času) zaregistruje jeden test pro každou.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ea2339b606e5e846"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-ea2339b606e5e846` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_r2_14_r2_15_2026_10_29_test.dart:137–158`

```dart
test('r2_15_dotaz_${nazev}_zapise_diagnostiku_2026_10_29', () async {
```

**Účel:** Hlídá, že chyba dotazu zapíše diagnostiku a neposune kurzor.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže; registrace v cyklu dává 2 případy.

**Postup:** Převod tří řádků přes náhradní DAO skončí s vyplněnou chybou, kurzor databáze zůstane nenastavený a v prefs je čas začátku chyb zápisu a počet čekajících měření 3.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart`

Soubor má 300 řádků (SHA-256 obsahu v LF `d76b02aac349aa7431c7c299c90adf066ad4a830454c2208313dd68756236c1d`). Přidal ho commit `90b1dc486` (26. 10. 2026). Pevný čas `t` je konstanta souboru. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 21. Testy celkem: 13 případů.

**Platnost:** Testový kód repozitáře od `90b1dc486` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-44e831ebec4cb57c"></a>
### `syai`

**ID:** `SYMBOL-44e831ebec4cb57c` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:26–30`

```dart
CgmRowLike syai(double v, {int minutesAgo = 0}) => CgmRowLike(source: SyaiKlice.zdrojGlykemie, value: v, timestamp: t.subtract(Duration(minutes: minutesAgo)));
```

**Účel:** Syntetický řádek glykémie ze zdroje Syai pro výběr zdroje alarmu.

**Vstupy:** `double v` (hodnota), `minutesAgo` (výchozí 0).

**Výstup:** `CgmRowLike` se zdrojem `SyaiKlice.zdrojGlykemie` a časem před pevným časem testu `t`.

**Postup:** Sestaví řádek konstruktorem `CgmRowLike`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Testy alarmů nad registrem.

**Čas a souběh:** Synchronní.

<a id="symbol-71ed3f1b5c5c3f00"></a>
### `libre`

**ID:** `SYMBOL-71ed3f1b5c5c3f00` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:32–36`

```dart
CgmRowLike libre(double v, {int minutesAgo = 0}) => CgmRowLike(source: 'libre_api', value: v, timestamp: t.subtract(Duration(minutes: minutesAgo)));
```

**Účel:** Syntetický řádek glykémie ze zdroje Libre (`libre_api`).

**Vstupy:** `double v`, `minutesAgo` (výchozí 0).

**Výstup:** `CgmRowLike` se zdrojem `libre_api`.

**Postup:** Jako `syai`, jen s jiným zdrojem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Testy alarmů nad registrem.

**Čas a souběh:** Synchronní.

<a id="symbol-f8728df85c56e27c"></a>
### `main`

**ID:** `SYMBOL-f8728df85c56e27c` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:38–300`

```dart
void main() {
```

**Účel:** Registrační kořen testů Syai v registru zdrojů CGM (26. 10. 2026): identita zdroje, rodina senzoru, alarmy nad registrem, živost, stav připojení a úklid.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 skupin; celkem 13 případů.

**Postup:** Pevný čas `t` (27. 10. 2026 3:00) je konstanta souboru. Zaregistruje pět skupin. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c857f511c17f7995"></a>
### `main.@group:1`

**ID:** `SYMBOL-c857f511c17f7995` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:41–63`

```dart
group('kontrakt zdroje (§3.4) — ID se už NIKDY nemění', () {
```

**Účel:** Skupina kontraktu zdroje: identifikátor Syai se už nikdy nemění.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-07703cc68b81158e"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-07703cc68b81158e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:42–54`

```dart
test('syai_kontrakt_zdroje_2026_10_27', () {
```

**Účel:** Hlídá zápis Syai v `CgmSourceRegistry`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hodnota zdroje `syai_app` vede na položku s ID `syai` a popiskem „Syai“; `byId('syai')` má jedinou hodnotu zdroje. `SyaiKlice.idempotencyKey` ořízne milisekundy na sekundy. Syai není mezi historickými zdroji bez odesílání, tedy se posílá na server.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-72e9b061b15d2909"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-72e9b061b15d2909` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:56–62`

```dart
test('syai_rodina_a_zivotnost_14_dni_2026_10_27', () {
```

**Účel:** Hlídá rodinu senzoru Syai a výchozí životnost 14 dní.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SensorSessionService` mapuje ID `syai` i typ `syai_tag` na rodinu `syai`, typ `syai_tag` má 14 dní a popisek „Syai Tag“ a typ senzoru z průvodce `syai` vede na předvolbu `syai_tag`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9144bbd6376f0df2"></a>
### `main.@group:2`

**ID:** `SYMBOL-9144bbd6376f0df2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:65–95`

```dart
group('🔴 alarmy nad registrem (A7)', () {
```

**Účel:** Skupina alarmů nad registrem: výběr zdroje pro alarm zná Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy nad `CgmSourceSelector.selectForAlarm`; prahy se nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b92498de5652b406"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-b92498de5652b406` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:66–76`

```dart
test('syai_hypo_jen_na_syai_zazvoni_2026_10_27', () {
```

**Účel:** Hlídá, že čerstvá hodnota Syai vedle Libre se vyhodnotí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez nastavené priority se vyhodnocují všechny čerstvé zdroje (`evaluatesAll`) a řada `syai` je ve výběru s hodnotou ze vstupu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1dc1f7963ea62e66"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-1dc1f7963ea62e66` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:78–83`

```dart
test('syai_jediny_zdroj_alarm_ho_pozna_2026_10_27', () {
```

**Účel:** Hlídá, že Syai jako jediný zdroj výběr pozná.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výběr má zdroj `syai` a jeden bod.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d8033e673543e19e"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-d8033e673543e19e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:85–94`

```dart
test('syai_vypnuty_alarmy_libre_beze_zmeny_2026_10_27', () {
```

**Účel:** Hlídá, že bez řádků Syai je výběr pro Libre stejný jako dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dva body Libre dají zdroj `libre_linkup`, obě hodnoty v pořadí a `evaluatesAll` `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-10a9bef91a0de52d"></a>
### `main.@group:3`

**ID:** `SYMBOL-10a9bef91a0de52d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:97–151`

```dart
group('živost (S2 / S8) — pozitivní detekce', () {
```

**Účel:** Skupina živosti zdroje: Syai je živé jen při kladném důkazu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Před každým testem připraví náhradní službu nastavení s nepřipojeným Dexcomem; lokální funkce `prefsWith` nastaví hodnoty `SharedPreferences`. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-27f47772a97996bc"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-27f47772a97996bc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:109–117`

```dart
test('syai_vypnute_neni_zive_2026_10_27', () async {
```

**Účel:** Hlídá, že vypnuté Syai není živé ani s čerstvou hodnotou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `liveSourceLabels` vrátí prázdný seznam.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e7614b87dad91d03"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-e7614b87dad91d03` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:119–132`

```dart
test('syai_zapnute_cerstve_je_zive_2026_10_27', () async {
```

**Účel:** Hlídá, že zapnuté Syai s hodnotou starou 4 minuty je živé.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `liveSourceLabels` vrátí právě „Syai“.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-be41040adbe92b7f"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-be41040adbe92b7f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:134–150`

```dart
test('syai_mlci_neni_zive_a_rekne_proc_2026_10_27', () async {
```

**Účel:** Hlídá, že mlčící Syai není živé a text řekne proč.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S hodnotou starou 20 minut je `anyLive` `false` (naskočí pruh a upozornění „žádný živý zdroj“) a `textSyaiNedodava` obsahuje „Syai neposílá data“.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6bd3bcc534f27eb5"></a>
### `main.@group:4`

**ID:** `SYMBOL-6bd3bcc534f27eb5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:153–237`

```dart
group('stav připojení (DK11)', () {
```

**Účel:** Skupina stavu připojení Syai a vět pro uživatele.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Lokální funkce `ms` převede stáří na čas před `t`. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ed3809111ac5bf44"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-ed3809111ac5bf44` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:156–212`

```dart
test('syai_stavy_pripojeni_2026_10_27', () {
```

**Účel:** Pravdivostní tabulka `vyhodnotStavSyai`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vypnuto → `vypnuto`; zapnuto před 3 minutami bez hodnoty → `cekamNaPrvniHodnotu`; po 16 minutách bez hodnoty → `nicNeprislo`; hodnota stará 5 minut → `pripojeno`, 16 minut → `mlci`; znovu zapnuto po pauze se starou hodnotou → `cekamNaPrvniHodnotu`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1ec2c15cf8810b2e"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-1ec2c15cf8810b2e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:214–222`

```dart
test('syai_texty_nedodava_2026_10_27', () {
```

**Účel:** Hlídá, ve kterých stavech existuje věta „Syai nedodává“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro stavy připojeno, čekám na první hodnotu a vypnuto je text `null`; pro „nic nepřišlo“ obsahuje název volby vysílání, kterou má uživatel zapnout v aplikaci Syai.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c42980d35e5fb6a3"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-c42980d35e5fb6a3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:224–236`

```dart
test('vyjmenovani_zdroju_do_vety_2026_10_27', () {
```

**Účel:** Hlídá vyjmenování zdrojů do věty a nezměněný text upozornění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `spojZdrojeDoVety` dá „Libre ani Dexcom“, „Libre, Dexcom ani Syai“ a pro prázdný seznam prázdný řetězec; `textNotifikaceBezSenzoru(nedavnaData: false)` obsahuje „(Libre ani Dexcom)“.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-154427bebab4eafb"></a>
### `main.@group:5`

**ID:** `SYMBOL-154427bebab4eafb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:239–299`

```dart
group('zapnutí / vypnutí / úklid', () {
```

**Účel:** Skupina zapnutí, vypnutí a úklidu Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Před každým testem vytvoří dočasnou složku s podsložkou `syai`, po testu ji smaže; lokální funkce `soubor` vrátí soubor v podsložce. Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8d629f0f23243001"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-8d629f0f23243001` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:251–270`

```dart
test('syai_zapnuti_vytvori_branu_vypnuti_ji_smaze_2026_10_27', () async {
```

**Účel:** Hlídá, že zapnutí vytvoří soubor brány a vypnutí ho smaže, fronta ale zůstane.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výchozí stav je vypnuto. `zapni` vytvoří soubor „zapnuto“ a stav je „čekám na první hodnotu“. `vypni` soubor brány smaže, soubor fronty zůstane (změřené hodnoty se potichu nemažou).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-63a60a6e03ddf57a"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-63a60a6e03ddf57a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_registr_zivost_2026_10_27_test.dart:272–298`

```dart
test('syai_uklid_uctu_smaze_vse_2026_10_27', () async {
```

**Účel:** Hlídá, že úklid účtu smaže všechny klíče a soubory Syai a nic jiného.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `smazVse` vrátí 0 nesmazaných, odstraní každý klíč z `SyaiKlice.prefKlice` i každý soubor ze `souboryKUklidu`; cizí klíč zůstane. Prvním souborem úklidu je brána „zapnuto“, aby přijímač mezitím nic nepřidal.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart`

Soubor má 340 řádků (SHA-256 obsahu v LF `9c0388246a594c212dba6b7a7dff2c599849ad5bf45622efb9a75a45797c6e0e`). Přidal ho commit `0a20899a7` (27. 10. 2026). Modelová situace: server nedostupný 48 hodin, aplikace neotevřená, Syai posílá každých 5 minut zprávu s posledními 12 body. Třída `_Prijimac` kopíruje pravidla přijímače v Kotlinu; kontrakt hlídá, že je Kotlin opravdu má. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 22. Testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře od `0a20899a7` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-b3734608ffcc750c"></a>
### `_Prijimac`

**ID:** `SYMBOL-b3734608ffcc750c` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:35–103`

```dart
class _Prijimac {
```

**Účel:** Kopie pravidel přijímače Syai v Kotlinu v Dartu – jen těch, která rozhodují o ztrátě dat: paměť připsaných časů měření a otočení dílu fronty na nové číslo bez mazání.

**Vstupy:** `Directory dir` – složka fronty.

**Výstup:** Objekt se simulací zpráv Syai.

**Postup:** Pole `_posledniPrijato` drží rostoucí pořadí přijetí. Kontrakt v témže souboru hlídá, že Kotlin pravidla opravdu má.

**Vedlejší účinky:** Zapisuje soubory fronty a paměti v dočasné složce.

**Chyby a meze:** Bez ošetření chyb souborového systému.

**Volající a návaznosti:** Funkce `simuluj48h` a testy v `main`.

**Čas a souběh:** Synchronní souborové operace.

<a id="symbol-a00f8fc405eef9b5"></a>
### `_Prijimac.new`

**ID:** `SYMBOL-a00f8fc405eef9b5` · **Druh:** konstruktor · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:36–36`

```dart
_Prijimac(this.dir);
```

**Účel:** Konstruktor simulace přijímače.

**Vstupy:** `this.dir`.

**Výstup:** Nová instance.

**Postup:** Uloží složku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-1f4b250bc1aba31a"></a>
### `_Prijimac._f`

**ID:** `SYMBOL-1f4b250bc1aba31a` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:41–41`

```dart
File _f(String j) => File('${dir.path}${Platform.pathSeparator}$j');
```

**Účel:** Soubor daného jména ve složce fronty.

**Vstupy:** `String j`.

**Výstup:** `File`.

**Postup:** Spojí cestu složky, oddělovač platformy a jméno.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Ostatní metody simulace.

**Čas a souběh:** Synchronní.

<a id="symbol-04e9b97f499a5b73"></a>
### `_Prijimac._pamet`

**ID:** `SYMBOL-04e9b97f499a5b73` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:43–52`

```dart
List<int> _pamet() {
```

**Účel:** Přečte paměť už připsaných časů měření.

**Vstupy:** Bez parametrů.

**Výstup:** `List<int>` – časy měření; prázdný, když soubor paměti chybí.

**Postup:** Čte `SyaiKlice.souborPripsano` po řádcích a nečíselné řádky vynechá.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Neplatné řádky přeskočí.

**Volající a návaznosti:** `zprava`.

**Čas a souběh:** Synchronní.

<a id="symbol-744d127c6611aab1"></a>
### `_Prijimac._nejvyssiDil`

**ID:** `SYMBOL-744d127c6611aab1` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:54–61`

```dart
int _nejvyssiDil() {
```

**Účel:** Nejvyšší číslo dílu fronty ve složce.

**Vstupy:** Bez parametrů.

**Výstup:** `int` – nejvyšší číslo, nebo 0.

**Postup:** Pro každý soubor ve složce zjistí číslo dílu přes `SyaiFronta.cisloDilu` a vezme maximum.

**Vedlejší účinky:** Výpis složky.

**Chyby a meze:** Soubory bez čísla dílu ignoruje.

**Volající a návaznosti:** `zprava` při otočení dílu.

**Čas a souběh:** Synchronní.

<a id="symbol-e971b0ae6bd763fc"></a>
### `_Prijimac.zprava`

**ID:** `SYMBOL-e971b0ae6bd763fc` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:64–94`

```dart
void zprava(List<({int date, int sgv})> body, DateTime ted) {
```

**Účel:** Zpracuje jednu zprávu Syai se seznamem bodů jako přijímač.

**Vstupy:** `body` – dvojice (čas měření, hodnota); `DateTime ted` – čas přijetí.

**Výstup:** Nic; mění soubory.

**Postup:** Body s časem, který už je v paměti, přeskočí. Ostatním přidělí rostoucí pořadí přijetí a zapíše je jako řádky JSON. Když aktuální díl přesáhl `SyaiKlice.maxBajtuDiluFronty`, přejmenuje ho vždy na nové číslo `_nejvyssiDil() + 1` (nikdy nepřepíše starý díl). Řádky připíše a uloží paměť omezenou na posledních 2 000 časů.

**Vedlejší účinky:** Zápis a přejmenování souborů v dočasné složce.

**Chyby a meze:** Bez nových bodů nic nezapíše.

**Volající a návaznosti:** `simuluj48h` a `zpravaBezPameti`.

**Čas a souběh:** Synchronní.

<a id="symbol-0fe15c13d003aa93"></a>
### `_Prijimac.zpravaBezPameti`

**ID:** `SYMBOL-0fe15c13d003aa93` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:98–102`

```dart
void zpravaBezPameti(List<({int date, int sgv})> body, DateTime ted) {
```

**Účel:** Zpráva bez paměti připsaných časů: zátěž pro otáčení dílů, každý bod jako nový řádek.

**Vstupy:** Jako `zprava`.

**Výstup:** Nic.

**Postup:** Smaže soubor paměti a zavolá `zprava`.

**Vedlejší účinky:** Smazání souboru paměti, zápis fronty.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `simuluj48h` s `bezPameti`.

**Čas a souběh:** Synchronní.

<a id="symbol-39d6113678c319f0"></a>
### `main`

**ID:** `SYMBOL-39d6113678c319f0` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:105–340`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 27. 10. 2026, že fronta Syai neztratí žádné měření ani při 48 hodinách bez serveru a bez otevření aplikace.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 11 případů.

**Postup:** Před každým testem vytvoří dočasnou složku, po testu ji smaže. Pomocná funkce `simuluj48h` pošle 576 zpráv po pěti minutách, každou s posledními 12 body, a vrátí množinu všech časů měření. Konstanta `_kt` je cesta k přijímači v Kotlinu. Zaregistruje tři skupiny.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-fa71c00ec31509d0"></a>
### `main.@group:1`

**ID:** `SYMBOL-fa71c00ec31509d0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:148–193`

```dart
group('V-1 (a)+(b): 48 h bez serveru a bez otevření appky', () {
```

**Účel:** Skupina 48 hodin bez serveru a bez otevření aplikace.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-96176010d5c88dc4"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-96176010d5c88dc4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:149–162`

```dart
test('server_nedostupny_48h_appka_neotevrena_12_bodu_a_5_min_0_ztracenych_2026_10_27', () async {
```

**Účel:** Hlídá, že po 48 hodinách se stojícími kurzory vrátí výběr všechna měření a každé jednou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S pamětí připsaných časů vrátí `SyaiFronta.vyber` všech 576 časů a žádný duplikát.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8fe7087faeada7fd"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-8fe7087faeada7fd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:164–176`

```dart
test('bez_pameti_date_otaceni_nesmaze_zadny_dil_0_ztracenych_2026_10_27', () async {
```

**Účel:** Hlídá, že ani bez paměti otáčení dílů nic nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez paměti vzniknou víc než dva díly a výběr přesto vrátí všechny časy.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-dd9dbda533fb53f4"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-dd9dbda533fb53f4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:178–192`

```dart
test('alarm_cte_nejnovejsi_i_pri_dlouhe_historii_2026_10_27', () async {
```

**Účel:** Hlídá, že krok na pozadí přečte nejnovější body i při dlouhé historii ve více dílech.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Krok `nactiKrokSyai` je bez chyby, pro alarm vrátí okno 12 hodin (143–145 bodů ze všech dílů) a k odeslání s nulovým kurzorem všech 576 měření.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a814eb86b687baa9"></a>
### `main.@group:2`

**ID:** `SYMBOL-a814eb86b687baa9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:195–296`

```dart
group('V-1 (b): mazání JEN dílů potvrzených OBĚMA kurzory', () {
```

**Účel:** Skupina úklidu dílů: smaže se jen díl potvrzený oběma kurzory.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Lokální funkce `dil` zapíše díl daného čísla s řádky; pevný čas a „starý“ čas (o tři dny dřív) jsou proměnné skupiny. Zaregistruje šest testů nad `SyaiFronta.uklidDilu`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-638aaca1aea671ba"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-638aaca1aea671ba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:212–224`

```dart
test('jen_push_bez_db_nic_nesmaze_2026_10_27', () async {
```

**Účel:** Hlídá, že bez kurzoru databáze se nic nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tři díly a jen kurzor odesílání: smazáno 0, díly zůstanou.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-29dc84103372e95f"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-29dc84103372e95f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:226–238`

```dart
test('oba_kurzory_za_dilem_smaze_ho_nejvyssi_nikdy_2026_10_27', () async {
```

**Účel:** Hlídá smazání dílů za oběma kurzory a zachování nejvyššího dílu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Oba kurzory za všemi díly: smazány dva, zůstane díl 3.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3839109d8ef2e83c"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-3839109d8ef2e83c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:240–250`

```dart
test('jeden_radek_za_kurzorem_db_dil_zustane_2026_10_27', () async {
```

**Účel:** Hlídá, že díl s jediným řádkem za kurzorem databáze zůstane.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Smazáno 0.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d71d7343cd25fd1c"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-d71d7343cd25fd1c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:252–264`

```dart
test('cerstvy_dil_pod_24h_zustane_kvuli_alarmu_2026_10_27', () async {
```

**Účel:** Hlídá, že díl mladší než 24 hodin zůstane kvůli alarmu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Díly staré dvě hodiny se nesmažou ani za oběma kurzory.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-92833c6d06c9d885"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-92833c6d06c9d885` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:266–278`

```dart
test('dil_predchoziho_uctu_pod_hranici_se_nesmaze_2026_10_27', () async {
```

**Účel:** Hlídá, že díl předchozího účtu pod hranicí se nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S parametrem `hranice` je smazáno 0.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9540da17d1769261"></a>
### `main.@group:2.@test:6`

**ID:** `SYMBOL-9540da17d1769261` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:280–295`

```dart
test('pres_strop_dilu_nemaze_a_rekne_to_2026_10_27', () async {
```

**Účel:** Hlídá, že nad stropem počtu dílů se nic nemaže a diagnostika to řekne.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Cyklus zapíše `SyaiKlice.maxDiluFronty + 2` dílů; `diagnostika` hlásí stejný počet starých dílů a `nadLimit`. Úklid bez kurzorů nic nesmaže a vrátí `nadLimit`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e7395713accacb87"></a>
### `main.@group:3`

**ID:** `SYMBOL-e7395713accacb87` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:298–339`

```dart
group('V-1 kontrakt Kotlin ↔ Dart', () {
```

**Účel:** Skupina kontraktu pravidel mezi přijímačem v Kotlinu a Dartem.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Při registraci načte text přijímače a zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-15f719f5d25d40a8"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-15f719f5d25d40a8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:301–329`

```dart
test('syai_v1_kontrakt_kotlin_dart_2026_10_27', () {
```

**Účel:** Zdrojový test pravidel přijímače.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Přijímač má konstanty souboru paměti a předpony a přípony dílů ze `SyaiKlice`, kontroluje paměť `videno.contains(date)`, otáčí na `nejvyssiCisloDilu(slozka) + 1`, nepřejmenovává na starý díl, nic nemaže (`.delete(` chybí) a paměť zapisuje až po připsání do fronty.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2d84bc24dff47ccc"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-2d84bc24dff47ccc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v1_fronta_neztrati_2026_10_27_test.dart:331–338`

```dart
test('syai_v1_uklid_uctu_maze_i_pamet_a_vsechny_dily_2026_10_27', () {
```

**Účel:** Hlídá úklid účtu včetně paměti a pravidla čísel dílů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `souboryKUklidu` obsahuje soubor paměti a začíná bránou „zapnuto“. `cisloDilu` rozpozná `fronta.12.jsonl` jako 12 a pro aktuální díl, soubor odložené fronty a číslo s úvodní nulou vrací `null`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart`

Soubor má 308 řádků (SHA-256 obsahu v LF `eb752e7c623b0cfb0da78bd39cfa2953d95bb4b5311c0f83b0daef558bbcc5c9`). Přidal ho commit `0a20899a7` (27. 10. 2026) a naposledy ho změnil `fce204a8b` (5. 11. 2026). Pojistky z 27. 10. 2026 před další fází Syai. Databáze Drift běží v paměti. Jeden zdrojový test upravil commit z 5. 11. 2026. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 15. Testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře od `0a20899a7` (27. 10. 2026), naposledy změněný v `fce204a8b` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování z commitu vzniku obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Změnu testu i chování z `fce204a8b` (5. 11. 2026) obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`).

<a id="symbol-81747819f5bf2342"></a>
### `_PadajiciDao`

**ID:** `SYMBOL-81747819f5bf2342` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:33–47`

```dart
class _PadajiciDao extends GlucoseReadingDao {
```

**Účel:** Náhradní DAO glykémie, jehož zápis vybraných měření selže chybou, která není kolizí unikátního klíče.

**Vstupy:** Databáze předaná nadtřídě; pole `padat` (výchozí `true`) a počítadlo `pokusu`.

**Výstup:** Instance `GlucoseReadingDao` s přepsaným zápisem.

**Postup:** Dědí ze skutečného DAO; přepisuje jen `insertReading`.

**Vedlejší účinky:** Zápis do testovací databáze v paměti.

**Chyby a meze:** Záměrná chyba zápisu „plný disk“.

**Volající a návaznosti:** Test kurzoru databáze v `main`.

**Čas a souběh:** Asynchronní metody DAO.

<a id="symbol-cb654aedcf6ecc7d"></a>
### `_PadajiciDao.new`

**ID:** `SYMBOL-cb654aedcf6ecc7d` · **Druh:** konstruktor · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:34–34`

```dart
_PadajiciDao(super.db);
```

**Účel:** Konstruktor náhradního DAO.

**Vstupy:** `super.db`.

**Výstup:** Nová instance.

**Postup:** Předá databázi nadtřídě.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test kurzoru databáze.

**Čas a souběh:** Synchronní.

<a id="symbol-4bba77eb953f0114"></a>
### `_PadajiciDao.insertReading`

**ID:** `SYMBOL-4bba77eb953f0114` · **Druh:** metoda · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:40–46`

```dart
Future<int> insertReading(GlucoseReadingsTableCompanion entry) {
```

**Účel:** Přepsaný zápis měření: vybrané měření selže, ostatní se zapíšou.

**Vstupy:** `GlucoseReadingsTableCompanion entry`.

**Výstup:** `Future<int>` – výsledek zápisu nadtřídy.

**Postup:** Zvýší `pokusu`. Je-li `padat` zapnuté a hodnota záznamu pod pevnou syntetickou mezí testu, vyhodí `FileSystemException` „database or disk is full“; jinak zavolá `super.insertReading`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Záměrná výjimka pro vybraná měření.

**Volající a návaznosti:** `SyaiDoDb.preved`.

**Čas a souběh:** Asynchronní.

<a id="symbol-4edc05a93c3e4447"></a>
### `main`

**ID:** `SYMBOL-4edc05a93c3e4447` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:49–308`

```dart
void main() {
```

**Účel:** Registrační kořen pojistek Syai z 27. 10. 2026, aby se neztratila žádná data: selhaná záchrana fronty při změně účtu, odložená fronta v diagnostice a exportu a kurzor databáze jen za úspěšný zápis.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 8 případů.

**Postup:** Před každým testem otevře databázi Drift v paměti a dočasnou složku, po testu je zavře a smaže. Pomocné funkce: `prefs` nastaví hodnoty `SharedPreferences`, `pripis` připíše syntetické řádky do souboru fronty (výchozí aktuální díl). Zaregistruje tři skupiny.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-54d83b97810f96fa"></a>
### `main.@group:1`

**ID:** `SYMBOL-54d83b97810f96fa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:95–179`

```dart
group('V-2: selhaná záchrana ⇒ hodnoty účtu A ⛔ pod účtem B', () {
```

**Účel:** Skupina: po selhané záchraně fronty se hodnoty předchozího účtu nesmí dostat k novému účtu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-05e9ac2979a0208d"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-05e9ac2979a0208d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:96–150`

```dart
test('zachrana_selze_pod_uctem_b_0_hodnot_a_v_alarmu_db_ani_pushi_2026_10_27', () async {
```

**Účel:** Hlídá hranici přijetí po úklidu s ponechanou frontou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Účet A má tři nepotvrzená měření. Úklid `smazVse(ponechatFrontu: true)` (přejmenování selhalo) nastaví hranici přijetí i oba kurzory na poslední pořadí a frontu nechá. Účet B zapne Syai a přijde jeho měření: krok na pozadí pro alarm i k odeslání vidí jen měření účtu B, převod do databáze zapíše jen je a počet neodeslaných z fronty je 0.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3464d92f90d9a686"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-3464d92f90d9a686` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:152–160`

```dart
test('hranice_neni_v_prefKlice_uklid_ji_prepise_2026_10_27', () async {
```

**Účel:** Hlídá, že hranice přijetí není mezi klíči úklidu a úklid bez zbylé fronty ji smaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `prefKlice` hranici neobsahuje; po `smazVse` bez ponechané fronty je hranice `null`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-89ed1c8f7e3eaad5"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-89ed1c8f7e3eaad5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:162–178`

```dart
test('uspesna_zachrana_presune_vsechny_dily_2026_10_27', () async {
```

**Účel:** Hlídá, že úspěšná záchrana přesune všechny díly fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Starší díl, díl 2 a aktuální díl: `zachranNeodeslanouFrontu` vrátí počet 3 a `ponechatFrontu` `false`; žádný díl fronty nezůstane a soubory záchrany jsou tři.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c44768958eb911bf"></a>
### `main.@group:2`

**ID:** `SYMBOL-c44768958eb911bf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:181–253`

```dart
group('V-3: odložená fronta ⇒ diagnostika + export M5', () {
```

**Účel:** Skupina odložené fronty: diagnostika a export.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-725cef597da56911"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-725cef597da56911` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:182–218`

```dart
test('zachrana_v_diagnostice_a_v_exportu_2026_10_27', () async {
```

**Účel:** Hlídá, že odložená fronta je vidět v diagnostice a dá se vyexportovat.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Soubor záchrany se dvěma měřeními: `SyaiFronta.diagnostika` hlásí jeden soubor a dvě měření; `zachranaSyaiKExportu` vrátí dvě položky druhu `glykemie` se zdrojem Syai a klíčem s předponou idempotence. `pripojZachranuSyai` přidá k prázdné přípravě exportu jeden soubor; balík nemá server ani uživatele (patří dřívějšímu účtu) a nese dva záznamy.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-35e142cd9f68ad67"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-35e142cd9f68ad67` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:220–237`

```dart
test('smazani_zachrany_jen_vyjmenovanych_2026_10_27', () async {
```

**Účel:** Hlídá, že se smažou jen vyjmenované soubory záchrany.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze seznamu s jedním souborem záchrany a aktuálním dílem fronty se smaže jen soubor záchrany; druhý soubor záchrany i fronta zůstanou.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-54e31714cb2d8c13"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-54e31714cb2d8c13` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:241–252`

```dart
test('mydata_po_smazani_uctu_smaze_jen_nabidnutou_zachranu_2026_10_27', () {
```

**Účel:** Zdrojový test stránky Moje data: nabídka úklidu až po smazání účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. V `my_data_page.dart` jde za sebou nabídka exportu karantény, `_api.deleteAccount(password: password)` a `nabidnoutUklidPoSmazaniUctu(context)`; `_smazZachranuSyai(` v souboru není. Tento test upravil commit z 5. 11. 2026.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e3c76fa7b7abf948"></a>
### `main.@group:3`

**ID:** `SYMBOL-e3c76fa7b7abf948` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:255–307`

```dart
group('V-4: kurzor DB jen za úspěšný zápis', () {
```

**Účel:** Skupina: kurzor databáze se posune jen za úspěšně zapsaná měření.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0f242aed110ada11"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-0f242aed110ada11` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:256–290`

```dart
test('falesne_dao_hodi_vyjimku_kurzor_db_stoji_dalsi_prenos_zapise_2026_10_27', () async {
```

**Účel:** Hlídá, že chyba zápisu zastaví kurzor a další převod chybějící měření doplní.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lokální funkce `preved` volá `SyaiDoDb.preved` s náhradním DAO. První převod skončí chybou `syai_db_zapis`, zapíše jedno měření a kurzor je 1 (ne přes selhané). Po vypnutí chyby druhý převod skončí bez chyby, v databázi jsou tři měření a kurzor je 3.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b00a80cfa0098649"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-b00a80cfa0098649` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_v2_v3_v4_pojistky_2026_10_27_test.dart:292–306`

```dart
test('kolize_unikatniho_klice_se_preskoci_2026_10_27', () {
```

**Účel:** Hlídá rozpoznání kolize unikátního klíče.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `jeKolizeUnikatnihoKlice` je `true` pro výjimku SQLite „UNIQUE constraint failed“ a `false` pro plný disk.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart`

Soubor má 220 řádků (SHA-256 obsahu v LF `4eda9b05ecd1d878cd48ca46cef8c08b8b9d8f7d0cb272377fef4dffa0cfce51`). Přidal ho commit `90b1dc486` (26. 10. 2026). Pevný čas `ted` a syntetický otisk `podpisSyai` jsou konstanty souboru. Definic: 13. Testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře od `90b1dc486` (26. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-d1d2b36e6bc93a54"></a>
### `mereni`

**ID:** `SYMBOL-d1d2b36e6bc93a54` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:21–36`

```dart
SyaiPolozka mereni({
```

**Účel:** Syntetické měření Syai daný počet minut před pevným časem testu.

**Vstupy:** `minutZpet` (výchozí 5), volitelný `odesilatel` a `podpis` (výchozí konstanta `podpisSyai`).

**Výstup:** `SyaiPolozka` s časem, hodnotou, časem přijetí, odesílatelem a podpisem.

**Postup:** Hodnota je pevná; převod na mmol/l používá `SyaiKlice.mgdlNaMmol`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez kontrol.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní.

<a id="symbol-e3dd5c4c9ade73c8"></a>
### `main`

**ID:** `SYMBOL-e3dd5c4c9ade73c8` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:38–220`

```dart
void main() {
```

**Účel:** Registrační kořen testů ověření odesílatele Syai: nesoulad je jen varování, hodnota se bere vždy (rozhodnutí z 25. 10. 2026, test z 26. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 9 případů.

**Postup:** Pevný čas `ted` (27. 10. 2026 3:00) a syntetický otisk `podpisSyai` jsou konstanty souboru. Zaregistruje dvě skupiny.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1c4ba391aefe6ee5"></a>
### `main.@group:1`

**ID:** `SYMBOL-1c4ba391aefe6ee5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:41–151`

```dart
group('jen varování — hodnota se bere vždy', () {
```

**Účel:** Skupina „jen varování — hodnota se bere vždy“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Zaregistruje sedm testů nad `vyhodnotOvereni`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-fba7f401b30c7e7b"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-fba7f401b30c7e7b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:42–74`

```dart
test('syai_cizi_podpis_jen_varuje_hodnota_bere_2026_10_27', () async {
```

**Účel:** Hlídá, že hodnota s cizím odesílatelem a bez podpisu se přijme a jen se varuje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Do dočasné fronty zapíše řádek od cizího odesílatele bez podpisu. `SyaiFronta.vyber` ho vrátí jako jednu položku; `vyhodnotOvereni` hlásí varování s důvody `ciziOdesilatel` a `appkaSyaiChybi`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c68e2a5873dd6fce"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-c68e2a5873dd6fce` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:76–88`

```dart
test('syai_vse_v_poradku_bez_varovani_2026_10_27', () {
```

**Účel:** Hlídá stav bez varování.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Měření od balíčku Syai a měření bez odesílatele se shodným podpisem dají stav `stavOvereniOk` a žádný otisk k uložení.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9668ca83dcb11a50"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-9668ca83dcb11a50` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:90–98`

```dart
test('syai_otisk_se_ulozi_z_prvni_hodnoty_2026_10_27', () {
```

**Účel:** Hlídá uložení otisku z první hodnoty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez očekávaného otisku se podpis `AB:12:CD` normalizuje na `ab12cd` a nabídne k uložení; varování není.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-19846deab9bb8c48"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-19846deab9bb8c48` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:100–107`

```dart
test('syai_jiny_podpis_nez_ulozeny_varuje_2026_10_27', () {
```

**Účel:** Hlídá varování při jiném podpisu, než je uložený.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Důvody jsou právě `{jinyPodpis}`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-dd681f9710448689"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-dd681f9710448689` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:109–117`

```dart
test('syai_otisk_z_konfigurace_ma_prednost_2026_10_27', () {
```

**Účel:** Hlídá přednost otisku z konfigurace před uloženým.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Otisk z konfigurace se liší od podpisu měření → `jinyPodpis`, nic se neukládá.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-46fd26e23d9f71c0"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-46fd26e23d9f71c0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:119–127`

```dart
test('syai_odesilatel_null_samo_nevaruje_2026_10_27', () {
```

**Účel:** Hlídá, že chybějící odesílatel sám varování nespustí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Android starší než 14 identitu odesílatele nesděluje; bez dalšího nesouladu varování není.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-185b9060710a58b7"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-185b9060710a58b7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:129–150`

```dart
test('syai_neverohodny_rytmus_varuje_2026_10_27', () {
```

**Účel:** Hlídá varování při nevěrohodném rytmu měření.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tři měření během tří minut dají důvod `neverohodnyRytmus`. Pětiminutová řada za hodinu (cyklus v seznamu) varování nedá.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ae6922f21d5cd29c"></a>
### `main.@group:2`

**ID:** `SYMBOL-ae6922f21d5cd29c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:153–219`

```dart
group('nespamovat (DK11)', () {
```

**Účel:** Skupina „nespamovat“: upozornění na varování nejvýš jednou za 24 hodin.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy nad `SyaiVarovaniStav`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1bd1d59ad0d4902e"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-1bd1d59ad0d4902e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:154–209`

```dart
test('syai_varovani_nespamuje_2026_10_27', () async {
```

**Účel:** Hlídá omezení upozornění při změnách stavu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První přechod do varování vrátí `true` (upozornit) a pruh svítí. Trvající varování po 5 minutách `false`. Návrat do pořádku a nové varování do 24 hodin dá `false`, pruh ale znovu svítí. Po 25 hodinách a nové změně stavu smí upozornění přijít (`true`).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-105465bc8d304aba"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-105465bc8d304aba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/syai_varovani_2026_10_27_test.dart:211–218`

```dart
test('syai_vypnuty_pruh_nesviti_2026_10_27', () async {
```

**Účel:** Hlídá, že s vypnutým Syai pruh nesvítí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Uložený stav varování a vypnuté Syai: `svitiVarovani` je `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart`

Soubor má 218 řádků (SHA-256 obsahu v LF `5234c8525bdad30f259bdf2b1541d0f87a30649c70a95ade9ec4a64821975814`). Přidal ho commit `47fd70c06` (28. 10. 2026) a naposledy ho změnil `add1c72e5` (29. 10. 2026). Konstanta `_bg` je text služby na pozadí. Druhá skupina hlídá jen zobrazení desetinné čárky; výpočty dávky ani předpovědi se nehodnotí. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 13. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `47fd70c06` (28. 10. 2026), naposledy změněný v `add1c72e5` (29. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-f0f066b7f10d37da"></a>
### `_telo`

**ID:** `SYMBOL-f0f066b7f10d37da` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:29–34`

```dart
String _telo(String nazev) {
```

**Účel:** Vrátí text statické metody `nazev` ze zdroje služby na pozadí; ostatní testy v něm hledají pořadí volání.

**Vstupy:** `String nazev` – jméno statické metody.

**Výstup:** `String` – výřez zdroje od hlavičky `static Future<void> $nazev(` po další řádek začínající `\n  static ` (nebo do konce souboru).

**Postup:** Najde hlavičku metody v textu `lib/core/services/background_cgm_service.dart` načteném při startu souboru; když chybí, selže `expect` s důvodem „nenalezena“. Konec výřezu je další statický člen třídy, takže výřez stačí na kontrolu pořadí, ne na přesné hranice metody.

**Vedlejší účinky:** Žádné; zdroj je už v paměti.

**Chyby a meze:** Chybějící metoda ukončí volající test nesplněným očekáváním.

**Volající a návaznosti:** Testy zapojení v témže souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-5a843d1e868052cb"></a>
### `_zk7`

**ID:** `SYMBOL-5a843d1e868052cb` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:38–52`

```dart
Future<void> _zk7(SharedPreferences p, SyaiKrokPozadi krok, DateTime ted) async {
```

**Účel:** Napodobí v testu blok `_bgSyncCGM`, který podle kroku Syai zapíše nebo smaže příznak „žádný živý zdroj“.

**Vstupy:** `SharedPreferences p`, `SyaiKrokPozadi krok`, `DateTime ted`.

**Výstup:** `Future<void>`.

**Postup:** Zavolá `zadnyZivyZdrojZPozadi` se zapnutým Syai, živostí z `syaiZiveVKroku`, bez Libre a s prokazatelně nepřipojeným Dexcomem. Při `true` zapíše čas do `PrefKeys.cgmNoLiveSourceAt`, jen když tam ještě není; při `false` klíč smaže; při `null` nic nemění.

**Vedlejší účinky:** Zápis do náhradních `SharedPreferences`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test cyklu mlčení a nové hodnoty.

**Čas a souběh:** Asynchronní.

<a id="symbol-54e27b2d5fe2e083"></a>
### `_rozhodni`

**ID:** `SYMBOL-54e27b2d5fe2e083` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:56–65`

```dart
Id41Krok _rozhodni(SharedPreferences p, DateTime ted, {int? ziveOdMs}) =>
```

**Účel:** Rozhodnutí o upozornění „Syai neposílá“ (`id 41`) ze stejných vstupů, jaké čte `_checkCgmSourceDisconnected`.

**Vstupy:** `SharedPreferences p`, `DateTime ted`, volitelně `ziveOdMs`.

**Výstup:** `Id41Krok` – nic, zobrazit nebo zrušit.

**Postup:** Jiný příznak je nastaven, když existuje čas resetu úložiště, selhaného přihlášení Dexcomu nebo nedostupného tokenu serveru. Spolu s časem příznaku bez živého zdroje, časem posledního oznámení a časem „živé od“ je předá `BackgroundCgmService.id41Krok`.

**Vedlejší účinky:** Jen čtení prefs.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test cyklu mlčení a nové hodnoty.

**Čas a souběh:** Synchronní.

<a id="symbol-cc24064279b18bad"></a>
### `main`

**ID:** `SYMBOL-cc24064279b18bad` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:67–218`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 28. 10. 2026: upozornění „Syai neposílá“ se rozhoduje až po kroku Syai a po návratu dat se zruší; desetinná čárka v textech karty dávky a upozornění na předpověď hypo.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 7 případů.

**Postup:** Zaregistruje dvě skupiny. Text služby na pozadí se načte jednou při startu do konstanty `_bg`. Text, kanál ani identifikátor upozornění se nemění; alarmy s `id` 2 a 3 také ne.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1bee9a373f4daaf5"></a>
### `main.@group:1`

**ID:** `SYMBOL-1bee9a373f4daaf5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:70–170`

```dart
group('Z5-1: id 41 až po kroku Syai, po návratu dat zrušit', () {
```

**Účel:** Skupina: upozornění `id 41` až po kroku Syai a jeho zrušení po návratu dat.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8fcae4131396b143"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-8fcae4131396b143` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:71–88`

```dart
test('kontrola_id41_az_za_krokem_syai_pred_navraty_2026_10_28', () {
```

**Účel:** Zdrojový test pořadí v `_bgSyncCGM`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Za sebou leží načtení kroku Syai, příznak „žádný živý zdroj“, jediné volání `_checkCgmSourceDisconnected(prefs)` a předčasný návrat brány tokenu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-565e8cdc8cbc7e31"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-565e8cdc8cbc7e31` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:90–135`

```dart
test('cyklus_mlceni_pak_nova_hodnota_bez_nove_id41_a_zruseni_2026_10_28', () async {
```

**Účel:** Hlídá průběh: Syai mlčí, upozornění se zobrazí, pak přijde hodnota a upozornění se zruší bez nového.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Syai zapnuté, poslední hodnota stará hodinu. První cyklus zapíše příznak, ale rozhodnutí je „nic“; po 10 minutách trvání příznaku „zobrazit“ a uloží se čas oznámení. Další cyklus s nově přečteným měřením příznak smaže; rozhodnutí je „nic“ a „zrušit“ až po 10 minutách souvislé živosti.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-76ebfc9cd4b963ec"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-76ebfc9cd4b963ec` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:137–161`

```dart
test('id41krok_pravdivostni_tabulka_2026_10_28', () {
```

**Účel:** Pravdivostní tabulka `BackgroundCgmService.id41Krok`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lokální funkce `k` volá rozhodnutí s pevným časem. Bez vstupů „nic“; po oznámení a živosti trvající aspoň 10 minut (zde hodinu) „zrušit“; s jiným příznakem platí dvanáctihodinový odstup (oznámeno před 10 hodinami „nic“, před 20 hodinami „zobrazit“, bez oznámení „zobrazit“); dlouhý příznak bez živého zdroje „zobrazit“.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6429777e56c4935c"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-6429777e56c4935c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:163–169`

```dart
test('zruseni_jen_id41_text_kanal_beze_zmeny_2026_10_28', () {
```

**Účel:** Zdrojový test, že se ruší jen upozornění 41 a jeho text a kanál se nemění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. `_checkCgmSourceDisconnected` volá `cancel(41)`, ne `cancel(2)` ani `cancel(3)`, a upozornění 41 dál používá kanál ztráty signálu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-12c6862572bd6723"></a>
### `main.@group:2`

**ID:** `SYMBOL-12c6862572bd6723` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:172–217`

```dart
group('Z5-2: desetinná čárka (jen zobrazení)', () {
```

**Účel:** Skupina desetinné čárky (jen zobrazení).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy; výpočty dávky ani předpovědi se tu nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-dc39fab8e2b7496c"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-dc39fab8e2b7496c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:173–185`

```dart
test('notifikace_predikce_hypo_carkou_2026_10_28', () {
```

**Účel:** Hlídá desetinnou čárku v textu upozornění na předpověď hypo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `HypoPredictionAlert.build` se syntetickými vstupy vrátí text, ve kterém je aktuální hodnota i aktivní inzulín zapsaný s čárkou a hodnota s tečkou chybí.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-14736b0b22867e22"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-14736b0b22867e22` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:187–203`

```dart
test('karta_davky_carkou_v_cs_tecka_v_en_2026_10_28', () {
```

**Účel:** Hlídá čárku v češtině a tečku v angličtině na kartě dávky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `korekceRadekText` s jazykem `cs` píše čárku, bez jazyka tečku; `MealInsightCard.textHodnotyRadkuRozpisu` dá `-0,8`, `0,0` pro zápornou nulu a `+1,7`; `textZaporneHistorie` obsahuje `-1,0 U`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9687003f39c97b62"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-9687003f39c97b62` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/syai/z5_id41_a_carka_2026_10_28_test.dart:205–216`

```dart
test('rozpad_korekce_carkou_jen_v_textu_2026_10_28', () {
```

**Účel:** Hlídá převod desetinné tečky na čárku jen uvnitř textu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `desetinnaCarkaVTextu` v češtině převede čísla v rozpadu korekce, v angličtině ne; tečka za větou se nemění.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart`

Soubor má 298 řádků (SHA-256 obsahu v LF `e52ee6a7fe46f89a999904a0550ae905d65f6ea6980cd3c7925572f0e35577a9`). Přidal ho commit `c58c7884d` (27. 10. 2026). Konstanta `_src` je text služby na pozadí. Náhradní třídy přihlášení jsou prázdné mocky. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 19. Testy celkem: 10 případů.

**Platnost:** Testový kód repozitáře od `c58c7884d` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-0b5058512d78a6bd"></a>
### `_MockAuthApi`

**ID:** `SYMBOL-0b5058512d78a6bd` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:33–33`

```dart
class _MockAuthApi extends Mock implements AuthApi {}
```

**Účel:** Náhradní `AuthApi` pro testy přihlášení (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `AuthApi`; chování nastaví `when` v testu.

**Postup:** Prázdná třída `extends Mock implements …`; nic sama nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail nebo selže.

**Volající a návaznosti:** Skupina testů přihlášení po dočasně nepovedené obnově.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-1c1e1079d6cc5983"></a>
### `_MockAuthStorage`

**ID:** `SYMBOL-1c1e1079d6cc5983` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:35–35`

```dart
class _MockAuthStorage extends Mock implements AuthStorage {}
```

**Účel:** Náhradní `AuthStorage` pro testy přihlášení (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `AuthStorage`; chování nastaví `when` v testu.

**Postup:** Prázdná třída `extends Mock implements …`; nic sama nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail nebo selže.

**Volající a návaznosti:** Skupina testů přihlášení po dočasně nepovedené obnově.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-247d5ae3561e50a5"></a>
### `_MockCookieJar`

**ID:** `SYMBOL-247d5ae3561e50a5` · **Druh:** třída · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:37–37`

```dart
class _MockCookieJar extends Mock implements PersistCookieJar {}
```

**Účel:** Náhradní `PersistCookieJar` pro testy přihlášení (mocktail).

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `PersistCookieJar`; chování nastaví `when` v testu.

**Postup:** Prázdná třída `extends Mock implements …`; nic sama nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí výchozí hodnotu mocktail nebo selže.

**Volající a návaznosti:** Skupina testů přihlášení po dočasně nepovedené obnově.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-27f56ffc650fd36d"></a>
### `_telo`

**ID:** `SYMBOL-27f56ffc650fd36d` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:42–47`

```dart
String _telo(String nazev) {
```

**Účel:** Vrátí text statické metody `nazev` ze zdroje služby na pozadí; ostatní testy v něm hledají pořadí volání.

**Vstupy:** `String nazev` – jméno statické metody.

**Výstup:** `String` – výřez zdroje od hlavičky `static Future<void> $nazev(` po další řádek začínající `\n  static ` (nebo do konce souboru).

**Postup:** Najde hlavičku metody v textu `lib/core/services/background_cgm_service.dart` načteném při startu souboru; když chybí, selže `expect` s důvodem „nenalezena“. Konec výřezu je další statický člen třídy, takže výřez stačí na kontrolu pořadí, ne na přesné hranice metody.

**Vedlejší účinky:** Žádné; zdroj je už v paměti.

**Chyby a meze:** Chybějící metoda ukončí volající test nesplněným očekáváním.

**Volající a návaznosti:** Testy zapojení v témže souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-a113460454d653d6"></a>
### `main`

**ID:** `SYMBOL-a113460454d653d6` · **Druh:** funkce · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:49–298`

```dart
void main() {
```

**Účel:** Registrační kořen testů ze 27. 10. 2026: upozornění a stránka Syai při mlčícím Syai, přihlášení po dočasně nepovedené obnově tokenu a stejná brána stáří hodnoty pro alarm ze Syai jako pro Libre a Dexcom.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 10 případů.

**Postup:** Zaregistruje čtyři skupiny. Text služby na pozadí se načte jednou do konstanty `_src`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9eb7b3e324bdb611"></a>
### `main.@group:1`

**ID:** `SYMBOL-9eb7b3e324bdb611` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:52–128`

```dart
group('ZK-3 notifikace id 41 při mlčícím Syai', () {
```

**Účel:** Skupina textu upozornění `id 41` při mlčícím Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Pevný čas skupiny je 27. 10. 2026 12:00. Zaregistruje čtyři testy nad `BackgroundCgmService.cgmDisconnectNotice`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4f0ab8c2b477e375"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-4f0ab8c2b477e375` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:55–70`

```dart
test('zk3_notifikace_syai_mlci_rika_syai_2026_10_27', () {
```

**Účel:** Hlídá, že při mlčícím Syai upozornění říká totéž co Přehled.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se stavem `mlci` je titulek „Syai neposílá hodnoty“, text obsahuje „Syai neposílá data déle než 15 minut“ a neobsahuje větu, že není přihlášený žádný senzor.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-457fbd727594550e"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-457fbd727594550e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:72–81`

```dart
test('zk3_notifikace_syai_nic_neprislo_2026_10_27', () {
```

**Účel:** Hlídá text stavu „nic nepřišlo“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text začíná „Ze Syai zatím nepřišla žádná hodnota“.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4d4a3c9f607eaf81"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-4d4a3c9f607eaf81` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:83–120`

```dart
test('zk3_bez_syai_a_konkretni_selhani_beze_zmeny_2026_10_27', () {
```

**Účel:** Hlídá, že bez Syai a při konkrétních selháních se text nemění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Cyklus přes stav `null`, vypnuto, připojeno a čekám na první hodnotu: titulek „Senzor není připojený k této aplikaci“. Nedostupný token má dál přednost (titulek „Alarmy se nevyhodnocují — otevřete GlucoBite“) a selhané přihlášení Dexcomu se v textu zmíní.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-48e6f89023481dac"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-48e6f89023481dac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:122–127`

```dart
test('zk3_kanal_a_id_beze_zmeny_2026_10_27', () {
```

**Účel:** Zdrojový test kanálu a identifikátoru upozornění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. `_checkCgmSourceDisconnected` předává `syaiStav: _syaiStavNehazi(prefs)` a používá `id: 41` a kanál ztráty signálu.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-aeec9389c4851acc"></a>
### `main.@group:2`

**ID:** `SYMBOL-aeec9389c4851acc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:130–205`

```dart
group('ZK-3 stránka Syai — jeden stav', () {
```

**Účel:** Skupina stránky Syai: jeden stav místo dvou protichůdných.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy nad `vyberHodnotuDetailuSyai` a `vyberOtiskDetailuSyai`.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-80893f5f7f8709c6"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-80893f5f7f8709c6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:133–159`

```dart
test('zk3_stranka_pripojeno_neni_bez_hodnoty_2026_10_27', () {
```

**Účel:** Hlídá, že stav „připojeno“ se nesmí potkat s řádkem „žádná hodnota“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hodnota stará 2 minuty dává stav připojeno; bez záznamu v databázi řádek ukáže hodnotu „jen ve frontě“ a neznámý otisk po hodnotě stav `neznamyPoHodnote`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2e19b99f801e79bf"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-2e19b99f801e79bf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:161–204`

```dart
test('zk3_stranka_ostatni_stavy_2026_10_27', () {
```

**Účel:** Hlídá ostatní stavy řádku hodnoty a otisku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hodnota v databázi → `zDb`; novější hodnota ve frontě než v databázi → `jenVeFronte`; nic → `zadna`; před načtením → `nacitam`. Známý otisk → `znamy`; prázdný otisk bez hodnoty → `poPrvniHodnote`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-270b1e03da41ed05"></a>
### `main.@group:3`

**ID:** `SYMBOL-270b1e03da41ed05` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:207–276`

```dart
group('ZK-4 přihlášení po dočasně nepovedené obnově', () {
```

**Účel:** Skupina přihlášení po dočasně nepovedené obnově tokenu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Před každým testem vynuluje příznak v `AuthRepositoryImpl` a sestaví repozitář s náhradním API, úložištěm a úložištěm cookies; úložiště hlásí přihlášení v posledních 7 dnech. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a04521c7953c9509"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-a04521c7953c9509` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:230–240`

```dart
test('zk4_docasne_selhani_obnovy_se_zapamatuje_2026_10_27', () async {
```

**Účel:** Hlídá, že dočasné selhání obnovy se zapamatuje a nic se nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova skončí vypršením spojení; `tryAutoLogin` vrátí `false`, `posledniObnovaDocasneSelhala` je `true` a úložiště se nemaže (`verifyNever`).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4bf0db396aa911cc"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-4bf0db396aa911cc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:242–255`

```dart
test('zk4_odmitnuti_401_neni_docasne_2026_10_27', () async {
```

**Účel:** Hlídá, že odmítnutí 401 není dočasné selhání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova s odpovědí 401: `tryAutoLogin` `false` a příznak dočasnosti `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-17c3f109d41f6d51"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-17c3f109d41f6d51` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:257–275`

```dart
test('zk4_karta_s_vetou_jen_bez_tokenu_a_bez_vynuceni_2026_10_27', () {
```

**Účel:** Hlídá, kdy přihlašovací formulář vysvětlí dočasnou chybu obnovy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Lokální funkce `k` volá `loginVysvetlitDocasnouObnovu`. Věta se ukáže jen bez úspěšného automatického přihlášení, po dočasném selhání, bez zachovaného přihlášení a bez vynuceného odhlášení; v ostatních případech ne (ty řeší jiné karty formuláře).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cfcdea7ba54cffd3"></a>
### `main.@group:4`

**ID:** `SYMBOL-cfcdea7ba54cffd3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:278–297`

```dart
group('ZK-4 alarm z hodnoty naměřené během odhlášení', () {
```

**Účel:** Skupina alarmu z hodnoty naměřené během odhlášení.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden zdrojový test.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-2625210d255d1e6a"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-2625210d255d1e6a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/services/zk3_zk4_syai_mlci_a_prihlaseni_2026_10_27_test.dart:279–296`

```dart
test('zk4_syai_stejna_brana_stari_jako_libre_dexcom_2026_10_27', () {
```

**Účel:** Hlídá, že hodnoty Syai procházejí stejným výběrem a stejnou branou stáří jako Libre a Dexcom.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. `_bgSyncCGM` přidává body Syai do společného výběru a předává čas nejnovějšího bodu; `checkGlucoseAlarm` před prahy čte `PrefKeys.notifSignalLossMinutes` a příliš starou hodnotu nevyhodnotí. Výchozí `PrefKeys.defaultSignalLossMinutes` je 15. Prahy se nehodnotí.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/syai_fronta_neztrati_pri_prepnuti_uctu_2026_10_27_test.dart`

Soubor má 207 řádků (SHA-256 obsahu v LF `9352f450deeeb2411f5f5ae554c26319f9e5159f343f186536882fab9a87a394`). Přidal ho commit `c58c7884d` (27. 10. 2026). Databáze Drift běží v paměti, fronta v dočasné složce. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 7. Testy celkem: 6 případů.

**Platnost:** Testový kód repozitáře od `c58c7884d` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-8745be5fc9960499"></a>
### `main`

**ID:** `SYMBOL-8745be5fc9960499` · **Druh:** funkce · **Zdroj:** `mobile/test/data/syai_fronta_neztrati_pri_prepnuti_uctu_2026_10_27_test.dart:26–207`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 27. 10. 2026: měření Syai ve frontě mimo databázi se při přepnutí na jiný účet nebo server neztratí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Před každým testem vytvoří dočasnou složku a databázi Drift v paměti, po testu je zavře a smaže. Pomocné funkce: `prefs` (Syai zapnuté, aktivní účet 7, volitelně kurzory odesílání a databáze) a `fronta` (syntetické řádky s poli ze `SyaiKlice`). Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-de329eeb95dfc925"></a>
### `main.@test:1`

**ID:** `SYMBOL-de329eeb95dfc925` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/syai_fronta_neztrati_pri_prepnuti_uctu_2026_10_27_test.dart:66–78`

```dart
test('syai_fronta_blokuje_prepnuti_2026_10_27', () async {
```

**Účel:** Hlídá, že neodeslaná měření ve frontě blokují přepnutí účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze tří řádků je jeden potvrzený kurzorem; `pocetNeodeslanych` hlásí dvě měření ve frontě, `blokuje` je `true` a český popis obsahuje „2 hodnoty Syai ve frontě“.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-509f5bf49e050d87"></a>
### `main.@test:2`

**ID:** `SYMBOL-509f5bf49e050d87` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/syai_fronta_neztrati_pri_prepnuti_uctu_2026_10_27_test.dart:80–107`

```dart
test('syai_fronta_pred_prepnutim_do_db_jako_neodeslane_2026_10_27', () async {
```

**Účel:** Hlídá převod fronty do databáze před přepnutím.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `prevedFrontuSyaiPredPrepnutim` vrátí `true`; počítadlo pak hlásí dvě neodeslané glykémie v databázi, nula ve frontě (nic se nepočítá dvakrát) a přepnutí dál blokuje. Řádky v databázi patří účtu 7 a hodnota je převedená dělením 18,0.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b71d4f485b7d8f05"></a>
### `main.@test:3`

**ID:** `SYMBOL-b71d4f485b7d8f05` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/syai_fronta_neztrati_pri_prepnuti_uctu_2026_10_27_test.dart:109–132`

```dart
test('syai_prevod_selze_nic_nemaze_a_dal_blokuje_2026_10_27', () async {
```

**Účel:** Hlídá, že selhaný převod nic nesmaže a přepnutí dál blokuje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po smazání tabulky glykémií (`DROP TABLE glucose_readings`) převod vrátí `false`, soubor fronty zůstane a `pocetNeodeslanychZFronty` je 1.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6a550f3583bd53a9"></a>
### `main.@test:4`

**ID:** `SYMBOL-6a550f3583bd53a9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/syai_fronta_neztrati_pri_prepnuti_uctu_2026_10_27_test.dart:134–169`

```dart
test('syai_uklid_prepnuti_neodeslanou_frontu_nesmaze_2026_10_27', () async {
```

**Účel:** Hlídá, že úklid při přepnutí neodeslanou frontu nesmaže, ale odloží.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jedno ze dvou měření je za oběma kurzory. `zachranNeodeslanouFrontu` vrátí počet 1; po `smazVse` zůstane jeden soubor `zachrana_*` s neodeslaným řádkem a aktivní fronta zmizí, takže se nic neodešle pod cizím účtem.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a18a629fc965b4f3"></a>
### `main.@test:5`

**ID:** `SYMBOL-a18a629fc965b4f3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/syai_fronta_neztrati_pri_prepnuti_uctu_2026_10_27_test.dart:171–182`

```dart
test('syai_uklid_vse_odeslane_smaze_jako_driv_2026_10_27', () async {
```

**Účel:** Hlídá, že úplně odeslaná fronta se smaže jako dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záchrana vrátí 0 a po úklidu je složka prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4fb206852854e5bb"></a>
### `main.@test:6`

**ID:** `SYMBOL-4fb206852854e5bb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/syai_fronta_neztrati_pri_prepnuti_uctu_2026_10_27_test.dart:184–206`

```dart
test('syai_zapojeni_pojistky_a_uklidu_2026_10_27', () {
```

**Účel:** Zdrojový test zapojení pojistky a úklidu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. V `auth_repository_impl.dart` je v `_odmitnoutKvuliNeodeslanym` převod fronty před spočítáním neodeslaných a podmínka `if (!syaiVDb && pocet.syaiFronta == 0)`. `account_switch_cleanup.dart` volá záchranu před `smazVse` a předává `ponechatFrontu`. `neodeslane_prenos.dart` volá převod fronty.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/karta_davky_syai_2026_10_27_test.dart`

Soubor má 98 řádků (SHA-256 obsahu v LF `00624ed8609c4913c847d7bb888122b2f5076c2cb70abbe7f1283fc9f190835a`). Přidal ho commit `5240b2ef4` (26. 10. 2026) a naposledy ho změnil `c58c7884d` (27. 10. 2026). Řádek „Zdroj glykémie“ je od 27. 10. 2026 obecný pro všechny zdroje; zvláštní případ Syai s neověřeným odesílatelem zůstává. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 4. Testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře od `5240b2ef4` (26. 10. 2026), naposledy změněný v `c58c7884d` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-90b9457d6f6da36f"></a>
### `main`

**ID:** `SYMBOL-90b9457d6f6da36f` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/karta_davky_syai_2026_10_27_test.dart:16–98`

```dart
void main() {
```

**Účel:** Registrační kořen testů řádku „Zdroj glykémie“ na kartě dávky se zvláštním případem Syai s neověřeným odesílatelem (26. 10. 2026). Řádek je jen text.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Lokální funkce `obal` vloží widget do `MaterialApp` v češtině s lokalizacemi aplikace. Zaregistruje dva testy a jeden widgetový test. Výpočet dávky se netestuje ani nehodnotí.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3179d8bda0df575a"></a>
### `main.@test:1`

**ID:** `SYMBOL-3179d8bda0df575a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_syai_2026_10_27_test.dart:24–38`

```dart
test('karta_davky_syai_podminka_radku_2026_10_27', () {
```

**Účel:** Hlídá podmínku zvláštního řádku pro Syai.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `druhZdrojeGlykemie` vrátí `syaiNeovereny` jen pro zdroj `syai_app` se svítícím varováním Syai; bez varování a pro zdroj Libre (i se svítícím varováním Syai) vrátí obyčejný `senzor`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f932abd3f42390a6"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-f932abd3f42390a6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_syai_2026_10_27_test.dart:40–65`

```dart
testWidgets('karta_davky_syai_radek_jen_pri_varovani_2026_10_27', (tester) async {
```

**Účel:** Hlídá text řádku se varováním a bez něj.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Se svítícím varováním se zobrazí „Zdroj glykémie: Syai (neověřený odesílatel)“; bez varování prvek `syai-zdroj-davky` chybí a zobrazí se obyčejný řádek „Zdroj glykémie: Syai“ (řádek nezmizí).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `tester.pump`.

<a id="symbol-13d3270cdafdea24"></a>
### `main.@test:2`

**ID:** `SYMBOL-13d3270cdafdea24` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_syai_2026_10_27_test.dart:67–97`

```dart
test('karta_davky_syai_vysledek_stejny_2026_10_27', () {
```

**Účel:** Zdrojový test, že řádek nemůže ovlivnit výsledek dávky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Importy `zdroj_glykemie_davky_radek.dart` (cyklus přes šest zakázaných slov jako `bolus`, `iob`, `kalkul`) nic z výpočtu nenačítají; jedinými vstupy jsou text zdroje, stav varování a čas měření a žádné pole typu `double`. Starý samostatný řádek Syai `syai_zdroj_davky_radek.dart` už neexistuje.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/syai_zapnuti_karta_2026_10_27_test.dart`

Soubor má 104 řádků (SHA-256 obsahu v LF `85589d7a840a937e871bc16fe92c968a72037ca3a2e3a916f4ac1f9d1e12157e`). Přidal ho commit `90b1dc486` (26. 10. 2026) a naposledy ho změnil `84ce7bcd7` (5. 11. 2026). Karta je v Nastavení u senzorů i v průvodci. Definic: 2. Testy celkem: 1 případ.

**Platnost:** Testový kód repozitáře od `90b1dc486` (26. 10. 2026), naposledy změněný v `84ce7bcd7` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování z commitu vzniku obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Změna `84ce7bcd7` (5. 11. 2026) upravila jen test (čekání na stav místo pevné prodlevy).

<a id="symbol-8b3f6bbe9c0a0df4"></a>
### `main`

**ID:** `SYMBOL-8b3f6bbe9c0a0df4` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/syai_zapnuti_karta_2026_10_27_test.dart:20–104`

```dart
void main() {
```

**Účel:** Registrační kořen widgetového testu karty zapnutí Syai v Nastavení a v průvodci (26. 10. 2026): Syai je výchozí vypnuté a zapne se jen s potvrzením.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Před testem vyprázdní `SharedPreferences` a připraví dočasnou složku s podsložkou `syai`, po testu ji smaže. Lokální funkce `postav` zvětší testovací okno a vykreslí `SyaiZapnutiKarta` v češtině s pevnými hodinami a příznakem Androidu; `brana` vrátí soubor „zapnuto“. Zaregistruje jeden widgetový test.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0db550e11edce0d4"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-0db550e11edce0d4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/syai_zapnuti_karta_2026_10_27_test.dart:60–103`

```dart
testWidgets('syai_zapnuti_jen_s_potvrzenim_2026_10_27', (tester) async {
```

**Účel:** Hlídá, že bez potvrzení se Syai nezapne a s potvrzením karta čeká na první hodnotu.

**Vstupy:** `WidgetTester tester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výchozí stav je „Vypnuto“. Klepnutí na „zapnout“ bez potvrzení ukáže chybu `syai-chyba`, soubor brány nevznikne a příznak v prefs není `true`. Po zaškrtnutí potvrzení a klepnutí test čeká na stav (soubor brány a příznak, nejvýš 20 s skutečného času v `runAsync`, pak až 200 kroků po 10 ms na text). Nakonec existuje brána, příznak je `true`, karta ukazuje „Čekám na první hodnotu…“ a tlačítko vypnutí; vykreslením prázdného widgetu se zruší časovač obnovy.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čeká na stav s horním stropem (od 5. 11. 2026 místo pevné prodlevy).

## Soubor `mobile/test/presentation/syai_zk6_kalkulacka_nejnovejsi_2026_10_27_test.dart`

Soubor má 240 řádků (SHA-256 obsahu v LF `d197f6af3818a97b588eb6601c26049d377c5a35cb2322756eaf7e787a0d278f`). Přidal ho commit `0a20899a7` (27. 10. 2026). Oprava nezasahuje do chráněných souborů kalkulačky; vzorce se nemění. Klient kalkulačky je náhradní a server se nevolá. Zdrojové testy čtou text souborů aplikace z disku a hledají v něm přesné řetězce; při dokumentování bylo ze zdroje ověřeno, že jejich přítomnost je v APK 1.46.2+62 i na HEAD (= 1.47.0+63) stejná. Definic: 7. Testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře od `0a20899a7` (27. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.41.0+55 (`394e4106b`, nejstarší vydání v mapě vydání), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-0232141a84fcbae7"></a>
### `MockBolusApi`

**ID:** `SYMBOL-0232141a84fcbae7` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/syai_zk6_kalkulacka_nejnovejsi_2026_10_27_test.dart:32–32`

```dart
class MockBolusApi extends Mock implements BolusCalculatorApiClient {}
```

**Účel:** Náhradní klient kalkulačky dávky (mocktail); slouží jen k zachycení vstupní hodnoty glykémie.

**Vstupy:** Bez parametrů.

**Výstup:** Instance `Mock` implementující `BolusCalculatorApiClient`.

**Postup:** Prázdná třída `extends Mock implements …`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání korekce v testech vždy vyhodí výjimku „jen vstupy“.

**Volající a návaznosti:** Testy v `main`.

**Čas a souběh:** Synchronní vytvoření.

<a id="symbol-8343f23b6860e721"></a>
### `main`

**ID:** `SYMBOL-8343f23b6860e721` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/syai_zk6_kalkulacka_nejnovejsi_2026_10_27_test.dart:34–240`

```dart
void main() {
```

**Účel:** Registrační kořen testů z 27. 10. 2026: kalkulačka a Přehled v popředí dostanou nejnovější hodnotu Syai, kterou telefon má. Vzorce kalkulačky se nemění ani nehodnotí.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Před každým testem zapne Syai, otevře databázi v paměti, zaregistruje ji v `GetIt`, vytvoří náhradní klienta (volání korekce vyhodí výjimku, server se nevolá) a vynuluje podnět převodu. Pomocné funkce: `korekceVolani` (vzor volání korekce pro `when`), `starsiVDb` (starší syntetická hodnota Syai v databázi před 6 minutami), `novejsiVeFronte` (novější syntetická hodnota jen ve frontě před minutou) a `vstupKalkulacky` (ověří jedno volání korekce a vrátí zachycený vstup `currentCgm`). Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku; `setUp`/`tearDown` a lokální pomocné funkce popisuje postup.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5634b01034fb98ff"></a>
### `main.@test:1`

**ID:** `SYMBOL-5634b01034fb98ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/syai_zk6_kalkulacka_nejnovejsi_2026_10_27_test.dart:127–152`

```dart
test('fronta_novejsi_nez_db_kalkulacka_dostane_novejsi_hodnotu_2026_10_27', () async {
```

**Účel:** Hlídá, že po převodu fronty před vstupem dávky dostane kalkulačka novější hodnotu z fronty, ne starší z databáze.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Starší hodnota v databázi a novější ve frontě. `SyaiDoDb.predVstupemDavky` převede frontu, `BolusCalculatorCubit.loadKorekce` pak zavolá klienta a zachycený vstup odpovídá hodnotě z fronty.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0de7ff4be276ca19"></a>
### `main.@test:2`

**ID:** `SYMBOL-0de7ff4be276ca19` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/syai_zk6_kalkulacka_nejnovejsi_2026_10_27_test.dart:154–185`

```dart
test('podnet_v_popredi_prevede_jen_pri_zmene_fronty_2026_10_27', () async {
```

**Účel:** Hlídá podnět převodu v popředí jen při změně fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nová hodnota → `podnetPopredi` vrátí `true`. Druhé volání beze změny se neověřuje (výsledek závisí na potvrzení převodu). Po další hodnotě je převod vždy (`true`).

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-eea98ae052c63e74"></a>
### `main.@test:3`

**ID:** `SYMBOL-eea98ae052c63e74` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/syai_zk6_kalkulacka_nejnovejsi_2026_10_27_test.dart:187–199`

```dart
test('vypnute_syai_podnet_nic_nedela_2026_10_27', () async {
```

**Účel:** Hlídá, že s vypnutým Syai podnět nic nedělá.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `podnetPopredi` vrátí `false`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-2ff65331a37f7247"></a>
### `main.@test:4`

**ID:** `SYMBOL-2ff65331a37f7247` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/syai_zk6_kalkulacka_nejnovejsi_2026_10_27_test.dart:201–221`

```dart
test('stranky_prevedou_frontu_pred_nactenim_vstupu_2026_10_27', () {
```

**Účel:** Zdrojový test pořadí na stránkách.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdrojový test: čte text souboru aplikace z disku (cesta relativní ke složce `mobile/`) a hledá v něm přesné řetězce; nic nespouští. Stránka Korekce i karta jídla volají `SyaiDoDb.predVstupemDavky(dao: dao)` před načtením vstupů cubitu a nevolají ho hned při vytvoření (`..loadKorekce()`, `..loadSuggestion(`); Přehled volá `SyaiDoDb.podnetPopredi(dao: _glucoseDao)`.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b1e76bec56637435"></a>
### `main.@test:5`

**ID:** `SYMBOL-b1e76bec56637435` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/syai_zk6_kalkulacka_nejnovejsi_2026_10_27_test.dart:223–239`

```dart
test('predVstupemDavky_nikdy_neceka_dele_nez_limit_2026_10_27', () async {
```

**Účel:** Hlídá, že převod před vstupem dávky nikdy nečeká déle než limit.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S limitem 1 ms a kontrolou relace, která trvá 2 s, skončí volání do 1 s; kalkulačka po limitu pokračuje.

**Vedlejší účinky:** Žádné mimo paměť testu, dočasné soubory a náhradní úložiště testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).
