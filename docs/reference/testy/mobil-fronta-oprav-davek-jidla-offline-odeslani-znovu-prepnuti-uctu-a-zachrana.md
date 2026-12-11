# Testy mobilu: fronta oprav dávek, úpravy jídel offline, katalog, odeslání znovu, přepnutí účtu a záchrana při synchronizaci

[Reference](../README.md) · [Synchronizační služba](../mobile/synchronizacni-sluzba.md) · [Fronta synchronizace](../mobile/fronta-synchronizace.md) · [Neodeslané záznamy](../mobile/neodeslane-prenos.md) · [Testy neodeslaných záznamů a synchronizace](mobil-neodeslane-zaznamy-synchronizace-a-sit.md)

Jedenáct testových modulů hlídá synchronizaci záznamů mezi telefonem a serverem: frontu oprav a smazání dávek, úpravy jídel a katalogu bez signálu, rozdíl mezi nulou a „nevím“ u sacharidů, odesílání po položkách s trvale odmítnutými záznamy, drobnosti synchronizace, frontu změn, snímek maker jídla, opětovné odeslání odmítnutých záznamů, přepnutí účtu během synchronizace a souběh oprav a smazání záznamů léčby hypa. Testy oprav dávek, záchrany a ruční glykémie jen popisují, co kód kontroluje; výpočty dávky ani IOB nehodnotí.

Mobilní kód na HEAD je shodný s APK 1.47.0+63 a všechny testové soubory této stránky jsou shodné s APK 1.46.2+62. U 11 souborů se některý importovaný modul aplikace mezi 1.46.2+62 a 1.47.0+63 změnil (hlavně převod textů do lokalizací); oddíl souboru to uvádí v platnosti. Řetězce, které testy hledají v souborech aplikace čtených jako text, mají v obou revizích stejný počet výskytů.

Stránka popisuje 236 definic: pomocné třídy a jejich členy, funkce, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty a proměnné souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart`

Soubor má 1154 řádků (SHA-256 obsahu v LF `abcb8ad7b259e2245ab3a49029693351de7a579ca025ebb1db1e4892e6cd8c58`). Přidal ho commit `5f01a2c3e` (25. 9. 2026), další 2 commity ho měnily do `b13124245` (29. 9. 2026). Vznikl spolu s opravami dávek přes trvalou frontu, mazáním dávek přes detail a vazbou druhé dávky po jídle na vlastní jídlo (25. 9. 2026); další dva commity převedly texty oprav do lokalizací (proměnná souboru `_cs` je česká lokalizace pro chybové texty) a doplnily párování parametru `options` u náhrad zápisu. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 39. Testy celkem: 25 případů.

**Platnost:** Testový kód repozitáře od `5f01a2c3e` (25. 9. 2026), naposledy změněný v `b13124245` (29. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`, `app_localizations.dart`, `record_history_page.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-049adb1fa3e1d172"></a>
### `MockDio`

**ID:** `SYMBOL-049adb1fa3e1d172` · **Druh:** třída · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:50–50`

```dart
class MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-57dc1b123fb27f6e"></a>
### `MockConnectivityService`

**ID:** `SYMBOL-57dc1b123fb27f6e` · **Druh:** třída · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:52–52`

```dart
class MockConnectivityService extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-f19893ca1d8eaf9a"></a>
### `FakeRequestOptions`

**ID:** `SYMBOL-f19893ca1d8eaf9a` · **Druh:** třída · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:54–54`

```dart
class FakeRequestOptions extends Fake implements RequestOptions {}
```

**Účel:** Prázdná náhrada `RequestOptions` pro `registerFallbackValue` (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Slouží jen jako záložní hodnota argumentu pro `any()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání neimplementovaného člena vyhodí chybu.

**Volající a návaznosti:** `setUpAll` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-8f919804450fbcc2"></a>
### `main`

**ID:** `SYMBOL-8f919804450fbcc2` · **Druh:** funkce · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:59–1128`

```dart
void main() {
```

**Účel:** Registrační kořen testů fronty oprav a mazání dávek a vazby druhé dávky na vlastní jídlo (25. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 skupin; celkem 25 případů.

**Postup:** Inicializuje testovací vazbu Flutteru. `setUp` otevře paměťovou databázi, připraví náhradní server dávek (POST podle kontraktu: bez příznaku `update_existing` se množství nemění, starý server nevrací `mutation_ack_version`), náhradní GET a DELETE a `SyncService`; `tearDown` službu a databázi zavře. Lokální funkce `vlozDavku`, `serverovaDavka` a `navrhObed60g` (modelový návrh na oběd podle IOB) připraví data. Zaregistruje pět skupin. Úvodní komentář shrnuje rozhodnutí majitele: opravy dávek do trvalé fronty, mazání přes detail jako tombstone i bez signálu a druhá dávka po jídle jen z vlastního jídla.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi, předvolby a náhradu klienta Dio.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-758dd4d70a0fcb1a"></a>
### `main.@group:1`

**ID:** `SYMBOL-758dd4d70a0fcb1a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:261–419`

```dart
group('A. M05 / Q2a — oprava dávky z trvalé fronty', () {
```

**Účel:** Skupina oprav dávky z trvalé fronty.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-72c06538fd9ba0fc"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-72c06538fd9ba0fc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:262–309`

```dart
test('⭐ 8 U → oprava na 3 U BEZ signálu ⇒ po připojení server opravdu 3 U; ' 'pull 8 U mezitím opravu nepřepíše; oběd 60 g ~3,9 U (dnes ~0,4 U)', () async {
```

**Účel:** Hlídá, že oprava množství bez signálu odejde po připojení a pull ji mezitím nepřepíše.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Oprava přes `ulozitOpravuDavky` nic neposílá; pull se serverovou hodnotou ji nepřepíše (stav čekající opravy). Push pošle opravu s `update_existing`, server ji přepíše, řádek je `synced` a serverové id zůstane. Kontroluje i modelový návrh na oběd před opravou a po ní.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-48be832a66085427"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-48be832a66085427` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:311–337`

```dart
test('pull přes idempotency_key (serverId 0) neodeslanou opravu nesmaže', () async {
```

**Účel:** Hlídá, že pull přes `idempotency_key` neodeslanou opravu nezahodí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** U dávky se serverovým id 0 pull naváže id, ale množství i stav čekající opravy zůstanou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3305b64c1bcc0d44"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-3305b64c1bcc0d44` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:339–364`

```dart
test('starý server (bez mutation_ack_version) ⇒ oprava ZŮSTANE ve frontě, ' 'nová dávka se potvrdí', () async {
```

**Účel:** Hlídá chování se starým serverem bez potvrzení oprav.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Starý server opravu nepřepíše; oprava zůstane ve frontě a nová dávka se potvrdí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-18b74b34b077b917"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-18b74b34b077b917` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:366–387`

```dart
test('nesedící počty nebo index mimo rozsah ⇒ nic se nepotvrdí', () async {
```

**Účel:** Hlídá, že nesedící počty v odpovědi nic nepotvrdí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď s nulovými počty a odmítnutím mimo rozsah indexů nechá dávku `pending`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9b529a6c12665a54"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-9b529a6c12665a54` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:389–409`

```dart
test('oprava dávky, kterou server SMAZAL (dose_deleted) ⇒ smazat i lokálně', () async {
```

**Účel:** Hlídá opravu dávky, kterou server mezitím smazal.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odmítnutí `dose_deleted` dávku smaže i v telefonu a označí ji `synced`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-39d59641fa02d348"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-39d59641fa02d348` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:411–418`

```dart
test('FOOD01 (4. místo) + mez 100 U: čárka projde, nesmysl a > 100 U ne', () {
```

**Účel:** Hlídá kontrolu zadaného množství opravy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `chybaOpravyDavky` přijme desetinnou čárku i tečku a odmítne text, nulu a množství nad horní mezí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7f70a5e28a1ead70"></a>
### `main.@group:2`

**ID:** `SYMBOL-7f70a5e28a1ead70` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:422–461`

```dart
group('B. M19 — oprava během letu požadavku se neztratí', () {
```

**Účel:** Skupina opravy během letu požadavku.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-34fa6de05d7f5555"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-34fa6de05d7f5555` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:423–460`

```dart
test('⭐ snímek odeslán, mezitím prostřik ⇒ ACK stav nezmění; další sync ' 'pošle is_prime=true', () async {
```

**Účel:** Hlídá, že prostřik označený během odesílání se neztratí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Během POSTu se dávka označí jako prostřik; potvrzení starého snímku stav nezmění (čeká oprava) a další sync pošle `is_prime` true a dávku potvrdí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c4e30df22efe3c42"></a>
### `main.@group:3`

**ID:** `SYMBOL-c4e30df22efe3c42` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:464–618`

```dart
group('C. M29 / Q2f — mazání přes detail, tombstone, i offline', () {
```

**Účel:** Skupina mazání dávky přes detail, tombstone a mazání offline.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7c612a9baf0c62b8"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-7c612a9baf0c62b8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:465–517`

```dart
test('⭐ smazání ⇒ dávka zmizí z IOB (oběd 60 g: 6 U místo ~2 U) a po ' 'připojení odejde DELETE', () async {
```

**Účel:** Hlídá, že smazaná dávka se nepočítá do IOB a DELETE odejde po připojení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `smazatDavkuZHistorie` bez signálu dávku označí smazanou a čekající na smazání; modelový návrh se změní, protože dávka se do IOB nepočítá. Offline push smazání nechá čekat; po připojení odejde DELETE, řádek je `synced`, klíč zůstává a výpis podle času dávku nevrací.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-bb1880547511d845"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-bb1880547511d845` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:519–534`

```dart
test('tombstone se serverId 0 ⇒ id se dohledá přes idempotency_key', () async {
```

**Účel:** Hlídá dohledání serverového id tombstonu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tombstone se serverovým id 0 si id dohledá výpisem dávek podle `idempotency_key` a pošle DELETE.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b259589c32d57ec3"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-b259589c32d57ec3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:536–548`

```dart
test('tombstone dávky, kterou server nemá ⇒ hotovo bez DELETE', () async {
```

**Účel:** Hlídá tombstone dávky, kterou server nemá.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez serverové kopie se nic neposílá (ani DELETE, ani založení) a řádek je hotový.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-191a7575cb02683b"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-191a7575cb02683b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:550–563`

```dart
test('pull čekající smazání nevzkřísí', () async {
```

**Účel:** Hlídá, že pull čekající smazání nevzkřísí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Change feed ani upsert ze serveru smazanou dávku neobnoví; zůstane smazaná a čekající na smazání.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c2d955bd445d8636"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-c2d955bd445d8636` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:565–571`

```dart
test('⭐ gesto odsunutí je z historie pryč (prázdné onDismissed)', () {
```

**Účel:** Hlídá, že historie nemá gesto odsunutí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `record_history_page.dart` neobsahuje `Dismissible(` ani `onDismissed`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6dcf60b363188200"></a>
### `main.@group:3.@test:6`

**ID:** `SYMBOL-6dcf60b363188200` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:573–617`

```dart
test('záznam jídla smazaný offline: pull ho nevzkřísí, sync pošle DELETE', () async {
```

**Účel:** Hlídá záznam jídla smazaný offline.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upsert ze serveru smazaný záznam jídla nevzkřísí; push smazaných pošle DELETE, záznam je `synced` a fronta prázdná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f20203f193749035"></a>
### `main.@group:4`

**ID:** `SYMBOL-f20203f193749035` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:621–819`

```dart
group('D. FOOD05 / Q12 A — druhá dávka jen z VLASTNÍHO jídla', () {
```

**Účel:** Skupina druhé dávky po jídle jen z vlastního jídla.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Lokální funkce `katalog` vloží dvě jídla s prohozenými lokálními a serverovými id, `zaznam` vloží záznam jídla. Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5a3037048d3b64fe"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-5a3037048d3b64fe` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:663–725`

```dart
test('⭐ rýže (lokálně 1) se ptá serveru na 7 ⇒ druhá dávka NE 4 U z pizzy', () async {
```

**Účel:** Hlídá, že úprava jídla se ptá serveru na správné serverové id.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `serverMealIdProUpravuJidla` vrátí serverové id jídla; služba připomínky (s náhradní bránou oznámení a náhradním dotazem) se po úpravě ptá jen na toto id a druhou dávku z cizího jídla neuloží.

**Vedlejší účinky:** Mění statická přepsání `PizzaEffectReminderService` (vrací je `addTearDown`) a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8362c3da4d1e09bb"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-8362c3da4d1e09bb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:727–734`

```dart
test('starý záznam se serverovým meal_id (7 = rýže) ⇒ taky 7', () async {
```

**Účel:** Hlídá starý záznam se serverovým id jídla.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam, který nese serverové id, vrátí totéž serverové id.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-deedc260891b532d"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-deedc260891b532d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:736–769`

```dart
test('nejasné záznamy ⇒ null ⇒ druhou dávku nenabízet', () async {
```

**Účel:** Hlídá nejasné záznamy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dvě jídla stejného jména s křížem prohozenými id a záznam se jménem, které nesedí, vrátí `null` (druhá dávka se nenabízí).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c525f6caadf0c8e1"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-c525f6caadf0c8e1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:771–785`

```dart
test('⭐ sync ukládá LOKÁLNÍ id jídla (server 7 ⇒ lokálně 1)', () async {
```

**Účel:** Hlídá, že sync ukládá lokální id jídla.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam jídla ze serveru dostane lokální id jídla podle serverového.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f8d42061cc52177b"></a>
### `main.@group:4.@test:5`

**ID:** `SYMBOL-f8d42061cc52177b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:787–818`

```dart
test('jídlo ještě není v katalogu ⇒ záporná značka, po stažení se dohojí', () async {
```

**Účel:** Hlídá jídlo, které ještě není v katalogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam dostane zápornou značku serverového id; po vložení jídla do katalogu ji `dohojitMealIdZaznamuForTest` nahradí lokálním id.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-abcbd39edb48bfa3"></a>
### `main.@group:5`

**ID:** `SYMBOL-abcbd39edb48bfa3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:824–1127`

```dart
group('E. V2a-OPRAVY', () {
```

**Účel:** Skupina nálezů nezávislé revize oprav dávek.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Lokální funkce `stubOdmitnuti` nastaví server, který první položku odmítne se zadaným důvodem; `fakeSeznam` vrací stránkovaný výpis dávek podle `since` a `limit`. Zaregistruje sedm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-012c8cab8763aee0"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-012c8cab8763aee0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:848–899`

```dart
test('🔴 nález 1: oprava ČASU dávky mixed ⇒ odchozí položka má ' 'insulin_type: mixed (dřív rapid ⇒ mix v IOB jako bolus)', () async {
```

**Účel:** Hlídá, že oprava času smíšeného inzulinu zachová typ.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `vychoziTypOpravyDavky` a `typyOpravyDavky` zachovají typ `mixed`; odeslaná oprava i server mají `mixed`. Ostatní typy zůstanou, neznámý typ dá `rapid`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8205e9377e2bc9d5"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-8205e9377e2bc9d5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:901–925`

```dart
test('🟠 nález 4: přechodně odmítnutá oprava ⇒ zůstává ve frontě a doména ' 'insulin NENÍ OK (dřív _domainOk ⇒ zelený sync)', () async {
```

**Účel:** Hlídá přechodně odmítnutou opravu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Oprava zůstane čekající a výsledek syncu hlásí selhání domény `insulin`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1ad82e77a7db7b87"></a>
### `main.@group:5.@test:3`

**ID:** `SYMBOL-1ad82e77a7db7b87` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:927–950`

```dart
test('🟠 nález 4: starý server (oprava nepotvrzena) ⇒ doména NENÍ OK', () async {
```

**Účel:** Hlídá starý server, který opravu nepotvrdí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Doména `insulin` je mezi selhanými a oprava zůstane čekající.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-37f0637dc949175c"></a>
### `main.@group:5.@test:4`

**ID:** `SYMBOL-37f0637dc949175c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:952–1004`

```dart
test('🟠 nález 4: TRVALE odmítnutá oprava ⇒ označena, neopakuje se, ale ' 'zůstává vidět (historie, IOB) a sync ji hlásí', () async {
```

**Účel:** Hlídá trvale odmítnutou opravu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Oprava dostane stav odmítnuto, nesmaže se a zůstane v historii; další sync ji neposílá, ale hlásí `insulin_neodeslano`. Nová oprava uživatele ji vrátí do fronty.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d247d30849f7c8fa"></a>
### `main.@group:5.@test:5`

**ID:** `SYMBOL-d247d30849f7c8fa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:1029–1063`

```dart
test('🟠 nález 5: > 1440 dávek v okně ⇒ id se dohledá stránkováním a ' 'smazání odejde (dřív tombstone čekal navždy, dávka v IOB serveru)', () async {
```

**Účel:** Hlídá dohledání id stránkováním u velkého počtu dávek.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výpis přes dvě stránky najde serverové id nejnovější smazané dávky, DELETE odejde a žádná doména neselže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-dfa85887e6a11687"></a>
### `main.@group:5.@test:6`

**ID:** `SYMBOL-dfa85887e6a11687` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:1065–1098`

```dart
test('🟠 nález 5: id nejde dohledat ani stránkováním ⇒ tombstone označen, ' 'neopakuje se, doména insulin nepadá, ale sync to hlásí', () async {
```

**Účel:** Hlídá tombstone, jehož id nejde dohledat.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Při dávkách se stejným časem se stránkování neposune; tombstone dostane stav nedohledáno, DELETE neodejde, doména `insulin` neselže, ale hlásí se `insulin_neodeslano` a další sync už nelistuje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e5a40f6a8a7a39ba"></a>
### `main.@group:5.@test:7`

**ID:** `SYMBOL-e5a40f6a8a7a39ba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:1100–1126`

```dart
test('🟡 nález 10: ACK nepřepíše id navázané během letu požadavku na 0', () async {
```

**Účel:** Hlídá, že potvrzení nepřepíše serverové id navázané během letu požadavku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Během POSTu souběžný pull naváže id; po potvrzení je řádek `synced` a id zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-30adea2f851956be"></a>
### `_FakeGateway`

**ID:** `SYMBOL-30adea2f851956be` · **Druh:** třída · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:1130–1154`

```dart
class _FakeGateway implements NotificationGateway {
```

**Účel:** Náhradní brána oznámení pro službu připomínky druhé dávky.

**Vstupy:** Žádné.

**Výstup:** Třída implementující `NotificationGateway`; mapa `scheduled` (id → čas).

**Postup:** Zobrazení nic nedělá, naplánování zapíše budoucí čas do mapy, zrušení ho odebere a čekající id vrací klíče mapy.

**Vedlejší účinky:** Mění mapu v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test vazby druhé dávky ve skupině vlastního jídla.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-a2baa05022a448e5"></a>
### `_FakeGateway.show`

**ID:** `SYMBOL-a2baa05022a448e5` · **Druh:** metoda · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:1134–1134`

```dart
Future<void> show(int id, NotificationSpec spec) async {}
```

**Účel:** Zobrazení oznámení (bez činnosti).

**Vstupy:** `id` a `spec`.

**Výstup:** `Future<void>`.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `PizzaEffectReminderService`.

**Čas a souběh:** Asynchronní.

<a id="symbol-b0045644b911e915"></a>
### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-b0045644b911e915` · **Druh:** metoda · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:1137–1145`

```dart
Future<bool> scheduleExact(int id, DateTime fireAt, NotificationSpec spec) async {
```

**Účel:** Naplánuje oznámení do mapy.

**Vstupy:** `id`, čas `fireAt` a `spec`.

**Výstup:** `Future<bool>`: `false` pro čas, který není v budoucnosti, jinak `true`.

**Postup:** Čas, který není po teď, odmítne; jinak ho uloží pod `id`.

**Vedlejší účinky:** Zapíše do mapy `scheduled`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `PizzaEffectReminderService`.

**Čas a souběh:** Asynchronní; porovnává se skutečným časem.

<a id="symbol-edc7f8125df724aa"></a>
### `_FakeGateway.cancel`

**ID:** `SYMBOL-edc7f8125df724aa` · **Druh:** metoda · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:1148–1150`

```dart
Future<void> cancel(int id) async {
```

**Účel:** Zruší naplánované oznámení.

**Vstupy:** `id`.

**Výstup:** `Future<void>`.

**Postup:** Odebere `id` z mapy.

**Vedlejší účinky:** Mění mapu `scheduled`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `PizzaEffectReminderService`.

**Čas a souběh:** Asynchronní.

<a id="symbol-309128ff2a059701"></a>
### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-309128ff2a059701` · **Druh:** metoda · **Zdroj:** `mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:1153–1153`

```dart
Future<Set<int>?> pendingAlarmIds() async => scheduled.keys.toSet();
```

**Účel:** Vrátí id naplánovaných oznámení.

**Vstupy:** Žádné.

**Výstup:** `Future<Set<int>?>` s klíči mapy.

**Postup:** `scheduled.keys.toSet()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `PizzaEffectReminderService`.

**Čas a souběh:** Asynchronní.

## Soubor `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart`

Soubor má 1442 řádků (SHA-256 obsahu v LF `7fa534c4df5176793b50c103eff4d1706e4a550099626bf447cc7cb312c349b7`). Přidal ho commit `a38cde569` (25. 9. 2026), další 3 commity ho měnily do `8bfa99eed` (8. 10. 2026). Vznikl spolu s frontou úprav záznamů jídel a katalogu, ručním přiřazením dávky offline a zvýrazněním neoznačené dvojice z pera (25. 9. 2026); další commity převedly texty do lokalizací, doplnily párování parametru `options` u náhrad zápisu a změnily očekávaný text dvojice z pera na vykání. Konstanta souboru `kIcr` je modelový poměr sacharidů na jednotku z rozhodnutí majitele. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 48. Testy celkem: 38 případů.

**Platnost:** Testový kód repozitáře od `a38cde569` (25. 9. 2026), naposledy změněný v `8bfa99eed` (8. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`localized_number.dart`, `sync_service.dart`, `app_localizations.dart`, `record_history_page.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-c2f6f55f51fc6883"></a>
### `MockDio`

**ID:** `SYMBOL-c2f6f55f51fc6883` · **Druh:** třída · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:59–59`

```dart
class MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-ca2f2d9aa098f040"></a>
### `MockConnectivityService`

**ID:** `SYMBOL-ca2f2d9aa098f040` · **Druh:** třída · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:61–61`

```dart
class MockConnectivityService extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-4873b757a7ae350d"></a>
### `FakeRequestOptions`

**ID:** `SYMBOL-4873b757a7ae350d` · **Druh:** třída · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:63–63`

```dart
class FakeRequestOptions extends Fake implements RequestOptions {}
```

**Účel:** Prázdná náhrada `RequestOptions` pro `registerFallbackValue` (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Slouží jen jako záložní hodnota argumentu pro `any()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání neimplementovaného člena vyhodí chybu.

**Volající a návaznosti:** `setUpAll` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-9b4efa62c6c944d6"></a>
### `main`

**ID:** `SYMBOL-9b4efa62c6c944d6` · **Druh:** funkce · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:68–1442`

```dart
void main() {
```

**Účel:** Registrační kořen testů úprav a mazání jídel a katalogu, ručního přiřazení dávky offline a neoznačené dvojice z pera (25. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 skupin; celkem 38 případů.

**Postup:** Inicializuje testovací vazbu Flutteru. `setUp` otevře paměťovou databázi a připraví náhradní server: POST založí záznam jídla s dalším id, PUT přepíše jen poslaná pole záznamu nebo položky katalogu, PATCH uloží vazbu dávky, GET vrací katalog a DELETE se zaznamená; háčky `behemPostu` a `behemPutu` a kódy `putChyba` a `patchChyba` řídí chování. `tearDown` službu a databázi zavře. Lokální funkce (`odpoved`, `chyba`, `vlozZaznam`, `serverovyZaznam`, `vlozJidloKatalogu`, `serveroveJidlo`, `vlozDavku`, `serverovaDavka`, `fronta`) připraví data. Zaregistruje šest skupin. Úvodní komentář shrnuje rozhodnutí majitele: úpravy a mazání jídel a katalogu odejdou spolehlivě a server je nepřepíše, staré položky katalogu se jednou porovnají, ruční vazba dávky offline jde do fronty bez nepravdivé hlášky a neoznačená dvojice z pera zůstává zvýrazněná.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi, předvolby a náhradu klienta Dio.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c4127089d7a48d1b"></a>
### `main.@group:1`

**ID:** `SYMBOL-c4127089d7a48d1b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:374–552`

```dart
group('A. FOOD04 / Q11 — úpravy a mazání záznamů jídel', () {
```

**Účel:** Skupina úprav a mazání záznamů jídel.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Zaregistruje sedm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9e4b898edd5099d6"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-9e4b898edd5099d6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:375–416`

```dart
test('⭐ offline oběd 1 → 2 porce ⇒ pull s 1 porcí nepřepíše; po připojení ' 'PUT ⇒ server 2 porce ⇒ historie „na 1 porci 3 U" (dnes 6 U)', () async {
```

**Účel:** Hlídá úpravu porcí offline a její odeslání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ulozitUpravuJidla` nic neposílá a zařadí úpravu do fronty; pull se starou porcí ji nepřepíše; push pošle PUT, server má novou porci, řádek je `synced` a fronta prázdná. Kontroluje i modelový přepočet historie na jednu porci.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-bf9d3763daabd3cf"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-bf9d3763daabd3cf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:418–443`

```dart
test('⭐ smazání nevzkřísí jídlo: založení doletělo, odpověď ne ⇒ pull ' 'ho podle klíče naváže a smazání odejde (dnes nový živý řádek)', () async {
```

**Účel:** Hlídá, že smazání nevzkřísí záznam, jehož založení doletělo bez odpovědi.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upsert ze serveru naváže tombstone podle klíče (jeden řádek, smazaný, se serverovým id) a push smazaných pošle DELETE.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f96c8ade7dd663c7"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-f96c8ade7dd663c7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:445–471`

```dart
test('úprava BĚHEM letu založení (POST) se neztratí ⇒ další sync pošle ' 'PUT s 2 porcemi (dnes markSynced ⇒ server navždy 1 porce)', () async {
```

**Účel:** Hlídá úpravu během letu založení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** POST odejde s původní porcí; řádek dostane id a zůstane čekající na úpravu; další sync pošle PUT s novou porcí a potvrdí ho.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b21903101dcbe457"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-b21903101dcbe457` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:473–497`

```dart
test('úprava během letu PUT ⇒ nepotvrdí se, odejde nová verze', () async {
```

**Účel:** Hlídá úpravu během letu PUT.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Novější úprava během PUT se nepotvrdí; další sync pošle novou verzi a server ji převezme.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-705b22ad5c8cfac6"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-705b22ad5c8cfac6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:499–522`

```dart
test('trvalé odmítnutí (422) ⇒ neopakuje se, ale ⛔ nezmizí: telefon ' 'si úpravu nechá a pull ji nepřepíše', () async {
```

**Účel:** Hlídá trvalé odmítnutí úpravy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď 422 zařadí úpravu mezi trvale neodeslané; pull ji nepřepíše a další sync ji neopakuje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-46cce78d64076db1"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-46cce78d64076db1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:524–539`

```dart
test('úprava ze STARŠÍ verze (pending + serverId, bez fronty) se ' 'dodatečně zařadí a odešle', () async {
```

**Účel:** Hlídá úpravu ze starší verze aplikace bez fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam `pending` se serverovým id se dodatečně odešle jako PUT.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8a53dded38379a30"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-8a53dded38379a30` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:541–551`

```dart
test('záznam bez serverId: úprava jde se založením (žádný PUT)', () async {
```

**Účel:** Hlídá úpravu záznamu bez serverového id.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úprava nemá vlastní PUT; odejde spolu se založením s novou porcí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-686ee808017c2317"></a>
### `main.@group:2`

**ID:** `SYMBOL-686ee808017c2317` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:555–689`

```dart
group('B. MU01 / Q11 — úpravy KATALOGU z trvalé fronty', () {
```

**Účel:** Skupina úprav katalogu z trvalé fronty.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5d1b9ebdce911240"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-5d1b9ebdce911240` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:556–593`

```dart
test('⭐ knedlík 20 → 30 g ⇒ pull 20 g nepřepíše; po sync na serveru 30 g ' '⇒ 1 ks: 3 U (dnes 2 U)', () async {
```

**Účel:** Hlídá úpravu sacharidů položky katalogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ulozitJidloKatalogu` nesahá na síť; pull úpravu nepřepíše a neodeslaná úprava není rozdílem k otázce; push pošle PUT a fronta je prázdná. Kontroluje i modelový přepočet na kus.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ed574ad593774414"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-ed574ad593774414` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:595–605`

```dart
test('položka bez serverId čeká na založení (žádný PUT)', () async {
```

**Účel:** Hlídá položku katalogu bez serverového id.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úprava čeká ve frontě na založení, PUT neodejde.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-68899ef8b5cc0951"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-68899ef8b5cc0951` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:607–631`

```dart
test('novější úprava nahradí starší; 422 ⇒ blokované, pull nepřepíše', () async {
```

**Účel:** Hlídá nahrazení starší úpravy a trvalé odmítnutí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ve frontě je jen novější úprava; odpověď 422 ji zablokuje a pull hodnotu z telefonu nepřepíše.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-40e643f3775e978f"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-40e643f3775e978f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:636–666`

```dart
test('⭐ V2b-Z2: úprava z DIALOGU KATALOGU (knedlík 20 → 30 g) jde do ' 'fronty ⇒ pull nepřepíše, odejde PUT 30 g ⇒ 1 ks: 3 U (dnes 2 U)', () async {
```

**Účel:** Hlídá úpravu z dialogu katalogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ulozitUpravuZKatalogu` zařadí úpravu do fronty; pull ji nepřepíše a push pošle PUT s novými sacharidy.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-fc230cbc69cae97a"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-fc230cbc69cae97a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:668–688`

```dart
test('⭐ V2b-Z2: dialog katalogu ukládá přes frontu, spustí sync a sám se ' 'ptá na rozdíly (statická kontrola zdrojáku)', () {
```

**Účel:** Hlídá zapojení dialogu katalogu ve zdroji.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `meals_catalog_page.dart` volá `ulozitUpravuZKatalogu(` aspoň dvakrát, nevolá `await mealDao.updateMealById(`, spouští sync a volá `zeptatSeNaRozdilyKatalogu(context)`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9be3c19c54bb9c35"></a>
### `main.@group:3`

**ID:** `SYMBOL-9be3c19c54bb9c35` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:692–870`

```dart
group('C. Q11 i) — staré položky: jednou porovnat a zeptat se', () {
```

**Účel:** Skupina jednorázového porovnání starých položek katalogu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje čtyři testy a dva widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a48a1d7751180775"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-a48a1d7751180775` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:693–726`

```dart
test('⭐ telefon 30 g × server 20 g (stará neodeslaná úprava) ⇒ pull ' 'nepřepíše a zeptá se; „platí telefon" ⇒ PUT 30 g', () async {
```

**Účel:** Hlídá rozdíl telefonu a serveru a volbu „platí telefon“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pull hodnotu v telefonu nepřepíše a zaznamená rozdíl s textem řádku rozdílu; nerozhodnutý rozdíl se neposílá; po `vyresitRozdilKatalogu` s volbou telefonu odejde PUT a rozdíl zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-21e39564db229595"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-21e39564db229595` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:728–741`

```dart
test('„platí server" ⇒ do telefonu 20 g, nic se neposílá', () async {
```

**Účel:** Hlídá volbu „platí server“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Telefon převezme serverovou hodnotu, nic se neposílá a rozdíl zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-576b4bffe50afe8d"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-576b4bffe50afe8d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:743–769`

```dart
test('porovnává se JEN JEDNOU: pozdější změna na serveru se převezme bez ' 'otázky; čekající rozdíl zůstává a nese nejnovější serverovou hodnotu', () async {
```

**Účel:** Hlídá, že se porovnává jen jednou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pozdější změnu na serveru převezme položka bez rozdílu; nerozhodnutý rozdíl zůstane a nese nejnovější serverovou hodnotu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a99806eac0ee7425"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-a99806eac0ee7425` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:771–785`

```dart
test('shodné položky ⇒ žádná otázka; smazání na serveru projde vždy', () async {
```

**Účel:** Hlídá shodné a smazané položky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Shodná položka nevytvoří otázku; položka neaktivní na serveru se v telefonu deaktivuje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c41e722f8caa8731"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-c41e722f8caa8731` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:787–825`

```dart
testWidgets('dialog ukáže telefon i server a vrátí volbu', (tester) async {
```

**Účel:** Hlídá dialog rozdílu katalogu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `KatalogRozdilDialog` ukáže název s otázkou a řádek rozdílu; tlačítko telefonu vrátí volbu `telefon`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-11ed09ce54205e79"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-11ed09ce54205e79` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:830–869`

```dart
testWidgets('⭐ V2b-Z2: katalog se na čekající rozdíl (telefon 30 g × server ' '20 g) zeptá sám při otevření', (tester) async {
```

**Účel:** Hlídá, že katalog se na čekající rozdíl zeptá sám při otevření.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po pullu s rozdílem a otevření `MealsCatalogPage` (databáze v `GetIt`) se ukáže dialog rozdílu; „Rozhodnu později“ ho zavře bez změny. Čas posouvá `pump` po krocích, ne `pumpAndSettle`.

**Vedlejší účinky:** Mění `GetIt` (úklid přes `addTearDown`).

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-8b12ab1c163de9ec"></a>
### `main.@group:4`

**ID:** `SYMBOL-8b12ab1c163de9ec` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:873–1021`

```dart
group('D. M30 / Q4 A — ruční přiřazení dávky offline', () {
```

**Účel:** Skupina ručního přiřazení dávky k jídlu offline.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Zaregistruje šest testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-812533bd5cd3bc7a"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-812533bd5cd3bc7a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:874–937`

```dart
test('⭐ offline přiřazení ⇒ záměr ve frontě; po připojení odejde PATCH ' 'link s oběma serverovými id; hláška „odešle se" je pravdivá', () async {
```

**Účel:** Hlídá záměr vazby offline a jeho odeslání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ulozitRucniVazbu` nic neposílá a záměr čeká s textem o odeslání; bez serverového id dávky se nic neposílá; pull nepřepíše nevyřízený záměr; po založení jídla odejde PATCH vazby s oběma serverovými id, záměr zmizí a hláška `textPoRucniVazbe` slibuje odeslání při synchronizaci.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0c2fdb51bec887e6"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-0c2fdb51bec887e6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:939–956`

```dart
test('přepárování offline: pull starou vazbu (10) nevrátí; odejde 20', () async {
```

**Účel:** Hlídá přepárování offline.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pull starou vazbu nevrátí a na server odejde nová.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-cafa9d7d42366d6f"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-cafa9d7d42366d6f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:958–971`

```dart
test('novější záměr nahradí starší (platí poslední volba)', () async {
```

**Účel:** Hlídá nahrazení staršího záměru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zůstane jeden záměr (odpárovat) a PATCH pošle prázdnou vazbu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-19690978f1d1d0c2"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-19690978f1d1d0c2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:973–992`

```dart
test('server vazbu trvale odmítne (404) ⇒ neopakuje se, v historii ' '„odmítnuto", pull pak smí vrátit serverovou vazbu', () async {
```

**Účel:** Hlídá trvalé odmítnutí vazby.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď 404 se neopakuje, záměr má stav odmítnuto a pull pak smí vrátit serverovou vazbu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-02c4289bb973b47b"></a>
### `main.@group:4.@test:5`

**ID:** `SYMBOL-02c4289bb973b47b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:994–1004`

```dart
test('smazaná dávka ⇒ záměr se zahodí bez PATCH', () async {
```

**Účel:** Hlídá záměr u smazané dávky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záměr se zahodí bez PATCH.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c167d0c0b30af119"></a>
### `main.@group:4.@test:6`

**ID:** `SYMBOL-c167d0c0b30af119` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1006–1020`

```dart
test('⛔ historie už neslibuje „server bude aktualizován" bez fronty', () {
```

**Účel:** Hlídá texty a ukládání ve zdroji historie a detailu jídla.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `record_history_page.dart` neslibuje aktualizaci serveru a neposílá PUT záznamu jídla napřímo; `food_detail_page.dart` volá `ulozitJidloKatalogu(` aspoň dvakrát.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9e6f28769728e2e2"></a>
### `main.@group:5`

**ID:** `SYMBOL-9e6f28769728e2e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1024–1099`

```dart
group('E. O29 (c) / PŘEDAT V2a-1 — neoznačená dvojice z pera', () {
```

**Účel:** Skupina neoznačené dvojice dávek z pera.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a73bdc59cdd5434f"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-a73bdc59cdd5434f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1025–1049`

```dart
test('⭐ 2× 2 U z téhož pera do minuty, nic neoznačeno ⇒ obě zvýrazněné ' '„2× 2 U do minuty — jeden je nejspíš prostřik, označte ho"', () async {
```

**Účel:** Hlídá zvýraznění dvojice stejných dávek z téhož pera do minuty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `neoznaceneDvojicePera` vrátí obě dávky a `textDvojicePera` dá českou větu s výzvou k označení prostřiku (vykání).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a4245bac279d5c20"></a>
### `main.@group:5.@test:2`

**ID:** `SYMBOL-a4245bac279d5c20` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1051–1064`

```dart
test('jeden označený jako prostřik ⇒ zvýraznění zmizí', () async {
```

**Účel:** Hlídá zmizení zvýraznění po označení prostřiku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Když je jedna dávka prostřik, dvojice se nevrací.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5bcf56b163c85cf3"></a>
### `main.@group:5.@test:3`

**ID:** `SYMBOL-5bcf56b163c85cf3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1066–1098`

```dart
test('jiné množství / jiné pero / > 90 s / ruční zápis ⇒ bez zvýraznění', () async {
```

**Účel:** Hlídá případy bez zvýraznění.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jiné množství, jiné pero, odstup nad hranicí a ruční zápis dvojici netvoří.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-cb460308f21f56db"></a>
### `main.@group:6`

**ID:** `SYMBOL-cb460308f21f56db` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1104–1441`

```dart
group('F. V2b-OPRAVY — katalog, izolace syncu, vazby dávek', () {
```

**Účel:** Skupina nálezů revize katalogu, izolace syncu a vazeb dávek.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 11 testů; celkem 11 případů.

**Postup:** Lokální funkce `putVraciCelouPolozku` nastaví PUT katalogu, který vrací celou položku. Zaregistruje jedenáct testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-30637ba4af4c5339"></a>
### `main.@group:6.@test:1`

**ID:** `SYMBOL-30637ba4af4c5339` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1121–1148`

```dart
test('⭐ bod 2: dialog katalogu čte „0,5" jako 0,5 porce a „12,5" g', () {
```

**Účel:** Hlídá čtení čísel v dialogu katalogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `hodnotyDialoguKatalogu` čte desetinnou čárku u porce i sacharidů, prázdné sacharidy jsou „nevím“, nula je nula; neplatné porce (v cyklu uvnitř testu) vrátí `null` a `chybaDialoguKatalogu` dá hlášku neplatného čísla.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-959334b615d38cd3"></a>
### `main.@group:6.@test:2`

**ID:** `SYMBOL-959334b615d38cd3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1150–1166`

```dart
test('⭐ bod 2: porce 0,5 z dialogu odejde na server jako 0,5 (ne 1)', () async {
```

**Účel:** Hlídá odeslání desetinné porce z dialogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** PUT pošle výchozí porci s desetinnou hodnotou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-62cb7b85c1b721b5"></a>
### `main.@group:6.@test:3`

**ID:** `SYMBOL-62cb7b85c1b721b5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1168–1180`

```dart
test('⭐ bod 2: dialog už nečte čísla přes double.tryParse (statická ' 'kontrola zdrojáku)', () {
```

**Účel:** Hlídá, že dialog nečte čísla přes `double.tryParse`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `meals_catalog_page.dart` neobsahuje `double.tryParse` u polí porce a sacharidů a volá `hodnotyDialoguKatalogu(` aspoň třikrát.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-11ba723a9696d217"></a>
### `main.@group:6.@test:4`

**ID:** `SYMBOL-11ba723a9696d217` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1186–1208`

```dart
test('⭐ bod 3 + V5-8: knedlík 20 g → „nevím": PUT pošle carbs_grams: null, ' 'server ho uloží ⇒ úprava potvrzena, pull nevrátí 20 g', () async {
```

**Účel:** Hlídá odeslání „nevím“ jako výslovného `null`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** PUT obsahuje `carbs_grams` s `null`, server ho uloží, fronta je prázdná bez trvale neodeslaných a pull hodnotu nevrátí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-69e7c242bb9b57cb"></a>
### `main.@group:6.@test:5`

**ID:** `SYMBOL-69e7c242bb9b57cb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1210–1253`

```dart
test('⭐ bod 3 (starý server): „nevím" server ignoruje a vrátí 20 g ⇒ úprava ' 'se ⛔ nepotvrdí potichu, zůstane blokovaná a pull ji nepřepíše', () async {
```

**Účel:** Hlídá starý server, který `null` ignoruje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úprava se nepotvrdí: zůstane ve frontě s vyčerpanými pokusy a chybou začínající `kNeodeslanoServerNeumi` se zmínkou o sacharidech; pull hodnotu v telefonu nepřepíše.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1f532759c6083813"></a>
### `main.@group:6.@test:6`

**ID:** `SYMBOL-1f532759c6083813` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1255–1269`

```dart
test('bod 3: odeslatelná úprava se s plnou odpovědí serveru potvrdí', () async {
```

**Účel:** Hlídá potvrzení odeslatelné úpravy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S plnou odpovědí serveru je fronta prázdná bez trvale neodeslaných.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9a5d475aaa9b671d"></a>
### `main.@group:6.@test:7`

**ID:** `SYMBOL-9a5d475aaa9b671d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1271–1331`

```dart
test('bod 3: neodeslatelná pole — porce, název, kategorie', () async {
```

**Účel:** Hlídá zjištění polí, která server nepřevzal.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `neodeslanaPoleKatalogu` vrátí prázdno pro shodu, porci a název, které server nepřevzal, a kategorii jen při skutečném rozdílu (lokální id kategorie převedené na serverové); odpověď bez polí nic nevymyslí. `textNeodeslanePoleKatalogu` uvádí, co zůstává v telefonu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8797ad2eb9f594b3"></a>
### `main.@group:6.@test:8`

**ID:** `SYMBOL-8797ad2eb9f594b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1333–1394`

```dart
test('⭐ bod 4: StateError v kroku úprav katalogu ⇒ glukóza i inzulin se ' 'PŘESTO odešlou (dnes vrchní catch přeskočí zbytek syncu)', () async {
```

**Účel:** Hlídá izolaci kroku úprav katalogu v syncu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výjimka `StateError` v PUT katalogu nezastaví odeslání glykémie ani dávky (`verify` po jednom POSTu); výsledek je částečný se selháním domény `meals` a úprava čeká ve frontě.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-8cfc72d755019fb5"></a>
### `main.@group:6.@test:9`

**ID:** `SYMBOL-8cfc72d755019fb5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1396–1408`

```dart
test('bod 4: nové kroky syncu jsou obalené izolací (statická kontrola)', () {
```

**Účel:** Hlídá obalení nových kroků syncu izolací ve zdroji.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `sync_service.dart` obsahuje volání čtyř kroků (úpravy katalogu, záznamy jídel, pull katalogu, vazby dávek) jako uzávěry izolace.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3c587b65a235cb75"></a>
### `main.@group:6.@test:10`

**ID:** `SYMBOL-3c587b65a235cb75` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1410–1431`

```dart
test('⭐ bod 7: výpadek serveru (503) 9× ⇒ záměr vazby ⛔ nespadne do ' '„odmítnuto"; po návratu serveru odejde (dnes po 8 pokusech zahozen)', () async {
```

**Účel:** Hlídá, že opakovaný výpadek serveru nepřevede záměr vazby na odmítnutý.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po devíti odpovědích 503 záměr dál čeká s nulovým počtem pokusů; po návratu serveru vazba odejde a záměr zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-20f16af8bc155fdb"></a>
### `main.@group:6.@test:11`

**ID:** `SYMBOL-20f16af8bc155fdb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:1433–1440`

```dart
test('bod 7: přechodné × trvalé chyby vazby', () {
```

**Účel:** Hlídá rozdělení chyb vazby na přechodné a trvalé.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `jePrechodnaChybaVazby` vrací `true` pro chybějící kód a vybrané kódy 4xx a 5xx a `false` pro ostatní kódy klienta (cykly uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart`

Soubor má 162 řádků (SHA-256 obsahu v LF `0c574827c7948332b007d062f1387b9d368b8fd8bda7ca68f8fe1986d7d10495`). Přidal ho commit `b13124245` (29. 9. 2026). Vznikl spolu s rozlišením nuly sacharidů a hodnoty „nevím“ v porovnání telefonu a serveru (29. 9. 2026). Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 11. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `b13124245` (29. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-93fa2167109b8bf0"></a>
### `_MockDio`

**ID:** `SYMBOL-93fa2167109b8bf0` · **Druh:** třída · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:35–35`

```dart
class _MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` druhé skupiny.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-1bba4979afc00422"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-1bba4979afc00422` · **Druh:** třída · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:37–37`

```dart
class _MockConnectivity extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` druhé skupiny.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-7ffdc3756e57e0f5"></a>
### `_serverove`

**ID:** `SYMBOL-7ffdc3756e57e0f5` · **Druh:** funkce · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:39–47`

```dart
Map<String, dynamic> _serverove(double? sacharidy) => <String, dynamic>{
```

**Účel:** Sestaví syntetickou serverovou položku katalogu.

**Vstupy:** `sacharidy` (`double?`).

**Výstup:** Mapa položky se stálými poli a zadanými sacharidy.

**Postup:** Vrátí literál mapy s id, názvem, aktivitou, výchozí porcí a `carbs_grams`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_rozdil` a náhrada PUT v druhé skupině.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-3279041fc635fcd0"></a>
### `_rozdil`

**ID:** `SYMBOL-3279041fc635fcd0` · **Druh:** funkce · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:49–52`

```dart
List<String> _rozdil(double? a, double? b) => SyncService.rozdilnaPoleKatalogu(SyncService.hodnotyJidlaZeServeru(_serverove(a)), SyncService.hodnotyJidlaZeServeru(_serverove(b)));
```

**Účel:** Porovná dvě serverové položky lišící se jen sacharidy.

**Vstupy:** Sacharidy `a` a `b` (`double?`).

**Výstup:** Seznam rozdílných polí (`List<String>`).

**Postup:** `SyncService.rozdilnaPoleKatalogu` nad `hodnotyJidlaZeServeru` obou položek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy první skupiny.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-aac315e343f69287"></a>
### `main`

**ID:** `SYMBOL-aac315e343f69287` · **Druh:** funkce · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:54–162`

```dart
void main() {
```

**Účel:** Registrační kořen testů rozlišení nuly sacharidů a „nevím“ (28. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 4 případy.

**Postup:** Inicializuje testovací vazbu Flutteru. Zaregistruje dvě skupiny. Úvodní komentář vysvětluje, že dřívější porovnání bralo nulu jako „nevím“, rozdíl nenašlo a pull potichu převzal nulu; „nevím“ znamená, že se aplikace zeptá, nula se počítá jako nula.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-24896d042ade29d3"></a>
### `main.@group:1`

**ID:** `SYMBOL-24896d042ade29d3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:58–76`

```dart
group('⭐ porovnání telefon × server (Q11 i), pull katalogu)', () {
```

**Účel:** Skupina porovnání telefonu a serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ccde3127ee79bcb6"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-ccde3127ee79bcb6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:59–63`

```dart
test('⭐ 0 g × „nevím" JE rozdíl (oběma směry)', () {
```

**Účel:** Hlídá, že nula a „nevím“ jsou rozdíl.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Oběma směry vrátí `carbs_grams`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-34736366657547ad"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-34736366657547ad` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:65–70`

```dart
test('regrese: shoda zůstává shodou', () {
```

**Účel:** Hlídá, že shoda zůstává shodou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dvě nuly, dvě „nevím“ a téměř stejné hodnoty rozdíl nedají; různé hodnoty ano.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2fe5627bdb7762c7"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-2fe5627bdb7762c7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:72–75`

```dart
test('nesmysl (záporné / NaN) = „nevím"', () {
```

**Účel:** Hlídá, že nesmysl se bere jako „nevím“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záporná hodnota a NaN proti „nevím“ rozdíl nedají.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-ff824b9c4a021ecd"></a>
### `main.@group:2`

**ID:** `SYMBOL-ff824b9c4a021ecd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:78–161`

```dart
group('⭐ tok 20 g → 0 g (zámek proti regresi, PA-P5 / V5-8)', () {
```

**Účel:** Skupina toku úpravy na nulu sacharidů.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** `setUp` otevře paměťovou databázi, náhradní PUT zaznamená tělo a vrátí celou položku, připraví `SyncService`; `tearDown` je zavře. Zaregistruje jeden test.

**Vedlejší účinky:** `setUp`/`tearDown` mění paměťovou databázi a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9e5eef5d3ac55b52"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-9e5eef5d3ac55b52` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:133–160`

```dart
test('20 g → 0 g: PUT pošle 0, fronta potvrzena, žádný dead-letter', () async {
```

**Účel:** Hlídá odeslání nuly sacharidů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po úpravě na nulu a zařazení do fronty PUT pošle nulu, fronta je prázdná bez trvale neodeslaných a položka má nulu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart`

Soubor má 352 řádků (SHA-256 obsahu v LF `66baa3b0af9786da13eeb4d11f5f2c0ed313aa9fa4a3edcc9f96f6b82a7f7579`). Přidal ho commit `f85e59af2` (28. 9. 2026), další 2 commity ho měnily do `96baa21fb` (19. 10. 2026). Vznikl spolu s odmítáním glykémií a dávek po jednotlivých položkách (28. 9. 2026); další commity doplnily párování parametru `options` u náhrady zápisu a změnily očekávané napojení ikony na počet nepotvrzených klíčů glykémií. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 15. Testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře od `f85e59af2` (28. 9. 2026), naposledy změněný v `96baa21fb` (19. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`, `app_localizations.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-4e8ea92f629543b7"></a>
### `MockDio`

**ID:** `SYMBOL-4e8ea92f629543b7` · **Druh:** třída · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:45–45`

```dart
class MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-6a054d10ee00cb8d"></a>
### `MockConnectivityService`

**ID:** `SYMBOL-6a054d10ee00cb8d` · **Druh:** třída · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:47–47`

```dart
class MockConnectivityService extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-431cadc46dddac35"></a>
### `main`

**ID:** `SYMBOL-431cadc46dddac35` · **Druh:** funkce · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:49–352`

```dart
void main() {
```

**Účel:** Registrační kořen testů odmítnutí glykémií a dávek po položkách (27. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny; celkem 8 případů.

**Postup:** Inicializuje testovací vazbu Flutteru. `setUp` otevře paměťovou databázi a připraví náhradní server, který podle mapy `odmitnout` odmítne položky (index doplní podle pozice) a zaznamená odeslané klíče; `tearDown` službu a databázi zavře. Lokální funkce `vlozGlykemii`, `vlozDavku` a `stavGlykemie` připraví a čtou data. Zaregistruje čtyři skupiny. Úvodní komentář popisuje kontrakt: trvale odmítnutou položku mobil přestane posílat, nesmaže ji a ukáže ji v ikoně „vyžaduje pozornost“; přechodně odmítnutá nebo bez pole zůstává ve frontě.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi, předvolby a náhradu klienta Dio.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-bb5c6ca6430b8044"></a>
### `main.@group:1`

**ID:** `SYMBOL-bb5c6ca6430b8044` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:168–205`

```dart
group('A. Čtení rejected_items — nový i starý server', () {
```

**Účel:** Skupina čtení `rejected_items` z nového i starého serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9ca32eb80cad65f1"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-9ca32eb80cad65f1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:169–180`

```dart
test('starý server (jen index + reason) ⇒ kod null, trvale false', () {
```

**Účel:** Hlídá odpověď starého serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `parseRejectedItemsForTest` vezme jen položku s číselným indexem; důvod převezme, kód je `null` a trvalost `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1bd281d6146a619b"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-1bd281d6146a619b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:182–204`

```dart
test('nový server: code + permanent; trvale jen při výslovném true', () {
```

**Účel:** Hlídá odpověď nového serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kód a trvalost se převezmou; trvalé je jen výslovné `true` (řetězec ne) a chybějící důvod je prázdný text.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-23815d8201d4f063"></a>
### `main.@group:2`

**ID:** `SYMBOL-23815d8201d4f063` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:208–262`

```dart
group('B. O138 B — glykémie', () {
```

**Účel:** Skupina odmítnutých glykémií.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-039f40a1d973e317"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-039f40a1d973e317` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:209–248`

```dart
test('⭐ 50 mmol/l trvale odmítnuta ⇒ neposílá se dokola, ⛔ nesmazaná, ' 'vidět v ⚠; přechodná (čas napřed) čeká; ostatní odeslány', () async {
```

**Účel:** Hlídá trvalé a přechodné odmítnutí glykémie.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Přijatá je `synced`, trvale odmítnutá má stav odmítnuto a počítá se, přechodně odmítnutá zůstane `pending`. Další sync pošle jen přechodnou; trvale odmítnutá zůstane v telefonu nesmazaná s původní hodnotou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7c4b7e2f4a92a8eb"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-7c4b7e2f4a92a8eb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:250–261`

```dart
test('starý server (bez permanent) ⇒ odmítnutá zůstává pending (jako dřív)', () async {
```

**Účel:** Hlídá odmítnutí ze starého serveru bez trvalosti.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odmítnutá glykémie zůstane `pending` a počet odmítnutých je nula.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-aa006df401adb853"></a>
### `main.@group:3`

**ID:** `SYMBOL-aa006df401adb853` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:265–319`

```dart
group('C. O48 — dávky inzulinu (vstup IOB)', () {
```

**Účel:** Skupina odmítnutých dávek inzulinu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-272780c98bcc5741"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-272780c98bcc5741` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:266–299`

```dart
test('⭐ vadná dávka (500 U) trvale odmítnuta ⇒ platné dávky potvrzeny, ' 'vadná zůstává v telefonu, neposílá se dokola a je vidět', () async {
```

**Účel:** Hlídá trvale odmítnutou dávku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Platné dávky jsou `synced`; odmítnutá má stav odmítnuto, nesmaže se, zachová množství a počítá se mezi neodeslatelné; výsledek hlásí doménu `insulin` a další sync ji znovu neposílá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-984678fcbc19fe2b"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-984678fcbc19fe2b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:301–318`

```dart
test('přechodně odmítnutá dávka (čas pár minut napřed) ⇒ čeká ve frontě', () async {
```

**Účel:** Hlídá přechodně odmítnutou dávku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dávka zůstane `pending` a nepočítá se; po zmizení odmítnutí se odešle.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-22adb5cb52719db8"></a>
### `main.@group:4`

**ID:** `SYMBOL-22adb5cb52719db8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:322–351`

```dart
group('D. Ikona „vyžaduje pozornost"', () {
```

**Účel:** Skupina ikony „vyžaduje pozornost“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9e09a1a655b93a56"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-9e09a1a655b93a56` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:323–341`

```dart
test('odmítnuté glykémie a dávky se počítají a vysvětlí', () {
```

**Účel:** Hlídá počty a popis ikony.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncPozornost.z` sečte odmítnuté glykémie a dávky; český popis je uvádí a odkaz na historii je jen u dávek.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a9c3b7d7292bd669"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-a9c3b7d7292bd669` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:343–350`

```dart
test('ikona je napojená na počty z DAO', () {
```

**Účel:** Hlídá napojení ikony na DAO ve zdroji.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `pending_sync_indicator.dart` čte `watchKliceOdmitnutych()` glykémií a `watchPocetNeodeslatelnych()` dávek.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart`

Soubor má 416 řádků (SHA-256 obsahu v LF `53f1cbf180d66e492ed8688cced6066dfe8e74183d336dc1ae96c3053b8ef25d`). Přidal ho commit `f85e59af2` (28. 9. 2026) a naposledy ho změnil `b13124245` (29. 9. 2026). Vznikl spolu s drobnými úpravami synchronizace z 28. 9. 2026 (smazaná léčba hypa bez serverového id, „nevím“ u sacharidů položky katalogu, kategorie jídla jako místní id); commit z 29. 9. 2026 doplnil předávání `options` do náhrad zápisů. Konstanta `_kCas` je pevný syntetický čas záznamů. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 19. Testy celkem: 12 případů.

**Platnost:** Testový kód repozitáře od `f85e59af2` (28. 9. 2026), naposledy změněný v `b13124245` (29. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-c74111a4ab654a1b"></a>
### `_MockDio`

**ID:** `SYMBOL-c74111a4ab654a1b` · **Druh:** třída · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:39–39`

```dart
class _MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-565057a653e2ec48"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-565057a653e2ec48` · **Druh:** třída · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:41–41`

```dart
class _MockConnectivity extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-e6bc68a8ff877690"></a>
### `_FakeRequestOptions`

**ID:** `SYMBOL-e6bc68a8ff877690` · **Druh:** třída · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:43–43`

```dart
class _FakeRequestOptions extends Fake implements RequestOptions {}
```

**Účel:** Prázdná náhrada `RequestOptions` pro `registerFallbackValue` (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Slouží jen jako záložní hodnota argumentu pro `any()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání neimplementovaného člena vyhodí chybu.

**Volající a návaznosti:** `setUpAll` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-c2d7248ec1d3406c"></a>
### `main`

**ID:** `SYMBOL-c2d7248ec1d3406c` · **Druh:** funkce · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:47–416`

```dart
void main() {
```

**Účel:** Registrační kořen testů drobností synchronizace z 28. 9. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 12 případů.

**Postup:** Inicializuje testovací vazbu Flutteru a vypne varování Driftu o více databázích; `setUpAll` zaregistruje záložní `RequestOptions`. `setUp` vyprázdní předvolby, otevře paměťovou databázi a připraví náhradu Dio: `GET` vrací nastavitelný seznam léčby hypa (a počítá dotazy) a katalog jídel, `DELETE`, `POST` a `PUT` zaznamenají cestu nebo tělo; `PUT` vrátí odeslané tělo s id. Sestaví `SyncService` s online připojením. `tearDown` službu uvolní a databázi zavře. Lokální funkce `odpoved`, `vlozZachranu`, `vlozKategorii`, `vlozJidlo` a `serveroveJidlo` sestaví odpověď a syntetické řádky. Zaregistruje tři skupiny. Úvodní komentář popisuje tři nálezy auditu: smazaná léčba hypa bez serverového id visela ve frontě, „nevím“ u sacharidů starý server ignoroval a kategorie jídla nesla serverové id.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3a5164c3bb0072b6"></a>
### `main.@group:1`

**ID:** `SYMBOL-3a5164c3bb0072b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:225–297`

```dart
group('V4O-3 — smazaná léčba hypa bez serverId', () {
```

**Účel:** Skupina smazané a upravené léčby hypa bez serverového id.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů nad `pushRescueEventsForTest`.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-566ef34349862a26"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-566ef34349862a26` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:226–238`

```dart
test('⭐ server záznam nezná ⇒ řádek z telefonu pryč, ⛔ žádný DELETE ' '(dnes visí ve frontě navždy)', () async {
```

**Účel:** Hlídá smazaný záznam, který server nezná.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek ve stavu `deleted` bez serverového id: služba se jednou zeptá na seznam serveru, záznam v něm není, řádek z telefonu zmizí a `DELETE` neodejde.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f0501fd280c86219"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-f0501fd280c86219` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:240–257`

```dart
test('⭐ server záznam ZNÁ (ztracená odpověď na POST) ⇒ DELETE podle klíče, ' 'pak pryč z telefonu', () async {
```

**Účel:** Hlídá smazaný záznam, který server zná podle klíče (ztracená odpověď na `POST`).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Seznam serveru obsahuje položku s klíčem `SyncService.klicZachrany` řádku; odejde `DELETE` na její id a řádek z telefonu zmizí.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-83357918939d8aeb"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-83357918939d8aeb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:259–271`

```dart
test('⛔ neznámá odpověď seznamu (přihlašovací stránka Wi-Fi) ⇒ nic se ' 'nemaže, řádek čeká na další sync', () async {
```

**Účel:** Hlídá neznámou odpověď seznamu (např. přihlašovací stránka Wi-Fi).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Seznam vrátí text HTML místo seznamu; řádek zůstane ve stavu `deleted` a nic se nesmaže.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e69b49401d146664"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-e69b49401d146664` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:273–282`

```dart
test('regrese: smazaná SE serverId dál rovnou DELETE bez dotazu na seznam', () async {
```

**Účel:** Regrese: smazaný záznam se serverovým id.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odejde rovnou `DELETE` na serverové id bez dotazu na seznam a řádek zmizí.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-021489065ff34b6c"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-021489065ff34b6c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:284–296`

```dart
test('⭐ `pending_update` BEZ serverId ⇒ odejde jako založení s klíčem ' '(dnes zůstane jen v telefonu navždy)', () async {
```

**Účel:** Hlídá upravený záznam bez serverového id.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek `pending_update` bez serverového id odejde jako založení (`POST`) s klíčem řádku; potom má serverové id z odpovědi a stav `synced`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9aa2768e29d4f228"></a>
### `main.@group:2`

**ID:** `SYMBOL-9aa2768e29d4f228` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:300–350`

```dart
group('V5-8 — „nevím" u sacharidů položky katalogu', () {
```

**Účel:** Skupina „nevím“ u sacharidů položky katalogu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-71cca616a8e952e1"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-71cca616a8e952e1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:301–321`

```dart
test('⭐ payload: „nevím" = výslovné null, 0 g = 0, číslo = číslo', () async {
```

**Účel:** Hlídá tělo úpravy položky katalogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncService.upravaJidlaKataloguPayload`: „nevím“ je klíč `carbs_grams` s výslovnou hodnotou `null`, nula zůstane nulou a číslo číslem.

**Vedlejší účinky:** Zapisuje do paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d12575040141e168"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-d12575040141e168` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:323–349`

```dart
test('⭐ starý server null ignoruje (vrátí 20 g) ⇒ neodesláno, ne potvrzeno', () async {
```

**Účel:** Hlídá, že úprava, kterou starý server ignoroval, se nepotvrdí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncService.neodeslanaPoleKatalogu` vrátí `carbs_grams`, když server místo `null` vrátí původní číslo; když server `null` uložil, vrátí prázdný seznam.

**Vedlejší účinky:** Zapisuje do paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a0e896c7e86e9d43"></a>
### `main.@group:3`

**ID:** `SYMBOL-a0e896c7e86e9d43` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:353–415`

```dart
group('V5-7 — kategorie jídla = vždy lokální id', () {
```

**Účel:** Skupina kategorie jídla jako místního id.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9158be3af5d7b026"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-9158be3af5d7b026` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:354–366`

```dart
test('⭐ pull přeloží serverové category_id na lokální id kategorie ' '(dnes uloží serverové 7 ⇒ UI ukáže jinou kategorii)', () async {
```

**Účel:** Hlídá převod serverového id kategorie při stažení katalogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `pullMealsCatalogForTest` má jídlo místní id kategorie se shodným serverovým id, ne serverové číslo.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5a7bcbff38c4acec"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-5a7bcbff38c4acec` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:368–379`

```dart
test('⭐ uložená STARÁ serverová hodnota se opraví dalším pullem podle ' 'serveru (převod bez odhadu)', () async {
```

**Účel:** Hlídá, že dříve uložené serverové id se dalším stažením převede.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jídlo uložené se serverovým id kategorie má po stažení místní id podle serveru.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-54aff7b4e96ce4a0"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-54aff7b4e96ce4a0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:381–388`

```dart
test('kategorie, kterou telefon nezná ⇒ nové jídlo bez kategorie ' '(⛔ ne cizí číslo)', () async {
```

**Účel:** Hlídá kategorii, kterou telefon nezná.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nové jídlo s neznámým serverovým id kategorie se uloží bez kategorie.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-77984b2c8bae99cf"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-77984b2c8bae99cf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:390–400`

```dart
test('⭐ PUT úpravy pošle SERVEROVÉ id kategorie (dnes kategorii vůbec ' 'neposílá)', () async {
```

**Účel:** Hlídá, že úprava jídla posílá serverové id kategorie.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `zaraditUpravuJidlaKatalogu` a `pushUpravyJidelKataloguForTest` nese `PUT` serverové id kategorie a fronta je prázdná.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9230c7916292a04f"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-9230c7916292a04f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:402–414`

```dart
test('⛔ nejednoznačná stará hodnota (lokální 2 = „Pečivo", serverová 2 = ' 'jiná kategorie) ⇒ kategorie se NEPOŠLE', () async {
```

**Účel:** Hlídá nejednoznačnou starou hodnotu kategorie.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Místní id jedné kategorie se rovná serverovému id jiné; `PUT` klíč `category_id` vůbec neobsahuje.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/sync_fronta_2026_09_2x_test.dart`

Soubor má 600 řádků (SHA-256 obsahu v LF `fd6069d4c4787de344c4ef9f6e1422aca0ce86692a069cb6cedfe6898463be44`). Přidal ho commit `7b61133ad` (26. 9. 2026) a naposledy ho změnil `b13124245` (29. 9. 2026). Vznikl spolu s auditem synchronizace a místní databáze z 26. 9. 2026 (migrace Driftu ze starých verzí, výpadek serveru a fronta, klíč opakovaného odeslání léčby hypa); commit z 29. 9. 2026 doplnil předávání `options` do náhrad zápisů. Konstanta `kPridaneSloupce` vyjmenuje sloupce, které přidávají kroky `onUpgrade` (tabulky `insulin_doses`, `meals`, `rescue_events`), `kCas` je pevný syntetický čas záznamů. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 19. Testy celkem: 24 případů.

**Platnost:** Testový kód repozitáře od `7b61133ad` (26. 9. 2026), naposledy změněný v `b13124245` (29. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-847125e168244673"></a>
### `MockDio`

**ID:** `SYMBOL-847125e168244673` · **Druh:** třída · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:39–39`

```dart
class MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina fronty synchronizace v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-e37b2973a6e0abcd"></a>
### `MockConnectivityService`

**ID:** `SYMBOL-e37b2973a6e0abcd` · **Druh:** třída · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:41–41`

```dart
class MockConnectivityService extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina fronty synchronizace v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-498d7e8e025b288e"></a>
### `FakeRequestOptions`

**ID:** `SYMBOL-498d7e8e025b288e` · **Druh:** třída · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:43–43`

```dart
class FakeRequestOptions extends Fake implements RequestOptions {}
```

**Účel:** Prázdná náhrada `RequestOptions` pro `registerFallbackValue` (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Slouží jen jako záložní hodnota argumentu pro `any()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání neimplementovaného člena vyhodí chybu.

**Volající a návaznosti:** `setUpAll` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-1459887999d30822"></a>
### `main`

**ID:** `SYMBOL-1459887999d30822` · **Druh:** funkce · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:64–600`

```dart
void main() {
```

**Účel:** Registrační kořen testů migrace místní databáze a fronty synchronizace z 26. 9. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 24 případů.

**Postup:** Inicializuje testovací vazbu Flutteru, vypne varování Driftu o více databázích a v `setUpAll` zaregistruje záložní `RequestOptions`. Zaregistruje dvě skupiny. Úvodní komentář popisuje tři nálezy: migrace ze staré databáze padala na duplicitní sloupec, několikahodinový výpadek serveru poslal nové jídlo natrvalo mezi trvale odmítnuté a ztracená odpověď na zápis léčby hypa vedla k druhému zápisu.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8fdf85f5494c805a"></a>
### `main.@group:1`

**ID:** `SYMBOL-8fdf85f5494c805a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:73–256`

```dart
group('⭐ M11 migrace Driftu', () {
```

**Účel:** Skupina migrace Driftu ze všech předchozích verzí schématu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 13 případů.

**Postup:** `setUp` vytvoří dočasnou složku se souborem databáze, `tearDown` ji smaže. Lokální funkce `postavStarouDb` založí databázi v aktuálním schématu se syntetickým jídlem, dávkou a léčbou hypa, odebere sloupce a tabulky přidané kroky `onUpgrade` od zadané verze výš a nastaví `user_version`; `sloupceTabulky` vrátí jména sloupců tabulky. Zaregistruje test v cyklu přes verze a jeden test.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9de7638003cc0675"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-9de7638003cc0675` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:171–235`

```dart
test('upgrade v$verze → v13 nespadne, data zůstanou, nové sloupce ' 'fungují${verze <= 4 ? ' (⭐ dnes spadne: duplicate column)' : ''}', () async {
```

**Účel:** Hlídá upgrade ze staré verze schématu na aktuální.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Registrace v cyklu přes verze 1 až 12 (dvanáct případů): po otevření databáze postavené ve tvaru staré verze je `user_version` rovno `schemaVersion`, přidané sloupce existují, data ze staré verze zůstala (jídlo, dávka bez příznaku plnění, léčba hypa bez sacharidů a ve stavu `synced`) a jde uložit nová dávka se všemi sloupci. Název u verzí 1 až 4 uvádí, že dřív migrace padala.

**Vedlejší účinky:** Zápis do souboru databáze v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7a18922460f14ecf"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-7a18922460f14ecf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:238–255`

```dart
test('⭐ sloupec už existuje (napůl doběhlý upgrade v12 → v13) ⇒ ' 'migrace nespadne', () async {
```

**Účel:** Hlídá napůl doběhlý upgrade, kdy sloupce nové verze už existují.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Databáze s `user_version` o jednu nižší, ale se sloupci nové verze v `rescue_events`; otevření nespadne a sloupce tam jsou.

**Vedlejší účinky:** Zápis do souboru databáze v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4134d662f61f0e1d"></a>
### `main.@group:2`

**ID:** `SYMBOL-4134d662f61f0e1d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:259–599`

```dart
group('fronta sync a záchrana', () {
```

**Účel:** Skupina fronty synchronizace a léčby hypa.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 11 testů; celkem 11 případů.

**Postup:** `setUp` vyprázdní předvolby, otevře paměťovou databázi, připraví náhradu Dio a online připojení a sestaví `SyncService`; `tearDown` službu uvolní a databázi zavře. Lokální funkce `odpoved` a `chyba` sestaví odpověď a chybu Dio s kódem, `zaradit` vloží položku fronty s počtem pokusů a textem chyby, `radek` ji znovu načte, `vlozZachranu` vloží syntetickou léčbu hypa a `serverZachrany` nastaví odpověď serveru na zápis léčby a zaznamená tělo. Zaregistruje jedenáct testů.

**Vedlejší účinky:** `setUp`/`tearDown` mění paměťovou databázi Drift a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-6e46d93bbd365119"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-6e46d93bbd365119` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:334–359`

```dart
test('M65: 9× výpadek ⇒ položka zůstane ve frontě (ne dead-letter)', () async {
```

**Účel:** Hlídá, že opakované výpadky položku nepošlou mezi trvale odmítnuté.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Devět záznamů výpadku přes `zaznamenatVypadek` nechá počet pokusů o jedna pod `maxSyncAttempts` a `countDead` na nule; po uplynutí čekání je položka znovu mezi připravenými.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-2f86a3567bd4ecda"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-2f86a3567bd4ecda` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:361–395`

```dart
test('⭐ M65: výpadek serveru přes 3 syncy, pak 201 ⇒ fronta prázdná ' '(dnes: dead-letter, jídlo se nikdy neodešle)', () async {
```

**Účel:** Hlídá výpadek serveru přes několik synchronizací a pak úspěch.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Položka s pokusy ze dvou předchozích synchronizací: odeslání při kódu 503 vrátí `false`, položka zůstane ve frontě pod mezí pokusů; po přepnutí na 201 vrátí `true` a fronta je prázdná.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-13e7d81347acec17"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-13e7d81347acec17` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:397–410`

```dart
test('M65: 422 ⇒ trvale odmítnuto (dead-letter) jako dřív', () async {
```

**Účel:** Hlídá, že kód 422 je dál trvalé odmítnutí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po odpovědi 422 je jedna položka mezi trvale odmítnutými a její chyba začíná `HTTP 422 (permanent)`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1dcc0358a666fce1"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-1dcc0358a666fce1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:412–419`

```dart
test('M65: opožděný výpadek ⛔ nepřepíše už zapsaný dead-letter', () async {
```

**Účel:** Hlídá, že opožděný výpadek nepřepíše zapsané trvalé odmítnutí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `markDeadLetter` a pak `zaznamenatVypadek` zůstane počet pokusů na mezi a text původní chyby.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-bde228aa1b89dee8"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-bde228aa1b89dee8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:421–471`

```dart
test('⭐ M65: oběti výpadku ze starší verze se vrátí do fronty, ' 'trvalé chyby ⛔ ne (idempotentně)', () async {
```

**Účel:** Hlídá vrácení obětí výpadku ze starší verze do fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `vratitObetiVypadkuForTest` sníží počet pokusů u položek s chybou časového limitu a kódu 503; položky s kódy 403 a 422, vazba dávky a rozdíl katalogu zůstanou beze změny. Druhé volání `vratitObetiVypadku` nic nezmění (vrátí nulu).

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e7c91b0da4d7ea70"></a>
### `main.@group:2.@test:6`

**ID:** `SYMBOL-e7c91b0da4d7ea70` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:511–518`

```dart
test('M20: klíč je stabilní pro řádek a různý pro různé řádky', () async {
```

**Účel:** Hlídá klíč opakovaného odeslání léčby hypa.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncService.klicZachrany` je pro týž řádek stejný i po novém načtení, pro jiný řádek jiný a má nejvýš sto znaků.

**Vedlejší účinky:** Zapisuje do paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-55c7d15f4bcd28ba"></a>
### `main.@group:2.@test:7`

**ID:** `SYMBOL-55c7d15f4bcd28ba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:520–530`

```dart
test('⭐ M20: POST /rescue/log nese idempotency_key řádku', () async {
```

**Účel:** Hlídá, že zápis léčby hypa nese klíč řádku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Tělo `POST` nese `idempotency_key` z `klicZachrany`; řádek má potom serverové id a stav `synced`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-50d8a57776bf2089"></a>
### `main.@group:2.@test:8`

**ID:** `SYMBOL-50d8a57776bf2089` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:532–543`

```dart
test('⭐ M20: server vrátil dřívější záznam (replay) ⇒ lokální verze se ' 'dorovná PATCHem, ⛔ nic se neztratí', () async {
```

**Účel:** Hlídá odpověď serveru s dřívějším záznamem (opakované odeslání).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď s `idempotent_replay` dá řádku serverové id a stav `pending_update`, takže se místní verze dorovná další úpravou.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f6abca951841f041"></a>
### `main.@group:2.@test:9`

**ID:** `SYMBOL-f6abca951841f041` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:545–559`

```dart
test('⭐ M20: pull přinesl serverovou kopii dřív než odpověď na POST ⇒ ' 'v telefonu zůstane JEDEN záznam', () async {
```

**Účel:** Hlídá, že po stažení serverové kopie a pozdní odpovědi zůstane jeden záznam.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Před odesláním je v databázi serverová kopie bez klíče se stejným serverovým id; po odeslání s odpovědí `idempotent_replay` zůstane jediný řádek, ten místní, se serverovým id.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-6dabb9365fe73305"></a>
### `main.@group:2.@test:10`

**ID:** `SYMBOL-6dabb9365fe73305` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:561–578`

```dart
test('⭐ M20: pull se serverovým klíčem se spáruje s lokálním řádkem ' '(⛔ druhá kopie nevznikne)', () async {
```

**Účel:** Hlídá spárování staženého záznamu se serverovým klíčem s místním řádkem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `upsertRescueFromServerForTest` se záznamem nesoucím klíč místního řádku nevytvoří druhý řádek; místní řádek dostane serverové id a stav `pending_update`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ee98c2f0d609453b"></a>
### `main.@group:2.@test:11`

**ID:** `SYMBOL-ee98c2f0d609453b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_fronta_2026_09_2x_test.dart:580–598`

```dart
test('M20: cizí / nesedící klíč se ⛔ nespáruje', () async {
```

**Účel:** Hlídá, že cizí nebo nesedící klíč se nespáruje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Klíč s jiným časem založení se nespáruje: místní řádek zůstane bez serverového id ve stavu `pending` a vznikne druhý řádek ze serveru. Test v případě potřeby zaregistruje `AccountScope` v `GetIt`.

**Vedlejší účinky:** Mění paměťovou databázi Drift a `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart`

Soubor má 417 řádků (SHA-256 obsahu v LF `2a223e2c8e286e4dba07b624c53b8a5d31111af665455c127b8cf040ea2d9584`). Přidal ho commit `c66a8438e` (30. 9. 2026). Vznikl spolu se synchronizací maker katalogu jídel a snímku výživy u zapsaného jídla (29. 9. 2026, commit z 30. 9. 2026). Konstanta `_kCas` je pevný syntetický čas záznamů. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 18. Testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře od `c66a8438e` (30. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-fa5a41d00fd35c69"></a>
### `_MockDio`

**ID:** `SYMBOL-fa5a41d00fd35c69` · **Druh:** třída · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:36–36`

```dart
class _MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-0b2ff52e8a75059b"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-0b2ff52e8a75059b` · **Druh:** třída · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:38–38`

```dart
class _MockConnectivity extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-09e38a30e9a71200"></a>
### `_FakeRequestOptions`

**ID:** `SYMBOL-09e38a30e9a71200` · **Druh:** třída · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:40–40`

```dart
class _FakeRequestOptions extends Fake implements RequestOptions {}
```

**Účel:** Prázdná náhrada `RequestOptions` pro `registerFallbackValue` (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Slouží jen jako záložní hodnota argumentu pro `any()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání neimplementovaného člena vyhodí chybu.

**Volající a návaznosti:** `setUpAll` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-8edab7555741c7f1"></a>
### `main`

**ID:** `SYMBOL-8edab7555741c7f1` · **Druh:** funkce · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:44–417`

```dart
void main() {
```

**Účel:** Registrační kořen testů synchronizace maker katalogu a snímku výživy (29. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 11 případů.

**Postup:** Inicializuje testovací vazbu Flutteru a vypne varování Driftu o více databázích; `setUpAll` zaregistruje záložní `RequestOptions`. `setUp` vyprázdní předvolby, otevře paměťovou databázi a připraví náhradu Dio: `GET` vrací nastavitelný katalog jídel, `POST` zaznamená cestu a tělo, `PUT` zaznamená tělo a vrátí ho s id, u „starého serveru“ (`novyServer = false`) bez klíčů maker `SyncService.klicMakerKatalogu`. Sestaví `SyncService` s online připojením; `tearDown` službu uvolní a databázi zavře. Lokální funkce `odpoved`, `vlozJidlo` a `serveroveJidlo` sestaví odpověď a syntetická jídla. Zaregistruje tři skupiny. Úvodní komentář popisuje kontrakt: zápis jídla nese makra a zdroj navíc, úprava posílá makra vždy a potvrdí se, jen když je server opravdu uložil, starý server místní makra ani snímek nesmaže.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4f61297f648725a6"></a>
### `main.@group:1`

**ID:** `SYMBOL-4f61297f648725a6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:187–273`

```dart
group('katalog → server', () {
```

**Účel:** Skupina odesílání katalogu na server.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7a8de875521903ea"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-7a8de875521903ea` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:188–201`

```dart
test('⭐ POST lokálního jídla nese makra + source; neznámé se neposílá', () async {
```

**Účel:** Hlídá, že zápis místního jídla nese makra a zdroj.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `pushLocalMealsForTest` jde `POST` na cestu katalogu; tělo nese sacharidy, energii, nulový tuk (nula je známá hodnota) a zdroj `manual`, neznámá bílkovina chybí.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-9eecaa3912dbafa2"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-9eecaa3912dbafa2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:203–208`

```dart
test('⛔ source „import" ani neznámý zdroj se na běžné cestě neposílá', () {
```

**Účel:** Hlídá, které zdroje jídla se posílají.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncService.zdrojJidlaProServer` vrátí `null` pro `import`, neznámý zdroj i `null` a `barcode` vrátí beze změny.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1378f23264dfa4d4"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-1378f23264dfa4d4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:210–221`

```dart
test('⭐ PUT posílá makra VŽDY (nevím = výslovné null); mimo meze se ' 'vynechá', () async {
```

**Účel:** Hlídá tělo úpravy jídla s makry.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `upravaJidlaKataloguPayload` obsahuje neznámou bílkovinu jako výslovné `null`, známý tuk a sacharidy; energii mimo meze serveru vynechá.

**Vedlejší účinky:** Zapisuje do paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-eb9754974606a412"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-eb9754974606a412` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:223–236`

```dart
test('⭐ PUT na nový server ⇒ potvrzeno; na starý server (makra nevrátí) ' '⇒ také potvrzeno (nic k porovnání), telefon hodnotu drží', () async {
```

**Účel:** Hlídá potvrzení úpravy na novém i starém serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úprava zařazená přes `zaraditUpravuJidlaKatalogu` a odeslaná `pushUpravyJidelKataloguForTest` nese energii a fronta je prázdná; na starém serveru, který makra nevrací, je fronta také prázdná a telefon hodnotu drží.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-ff233413b5cd2bec"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-ff233413b5cd2bec` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:238–272`

```dart
test('⭐ server uložil jiná makra, než přišla ⇒ ⛔ nepotvrdit (DK11)', () {
```

**Účel:** Hlídá, že úprava s jinými makry na serveru se nepotvrdí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `neodeslanaPoleKatalogu` vrátí `kcal`, když server vrátí jinou energii; bez klíčů maker v odpovědi vrátí prázdný seznam.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3a05136fc14173ad"></a>
### `main.@group:2`

**ID:** `SYMBOL-3a05136fc14173ad` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:275–315`

```dart
group('katalog ← server (pull)', () {
```

**Účel:** Skupina stažení katalogu ze serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy nad `pullMealsCatalogForTest`.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ff5b9713a87bc898"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-ff5b9713a87bc898` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:276–297`

```dart
test('⭐ makra + source ze serveru se uloží; null zůstane null', () async {
```

**Účel:** Hlídá uložení maker a zdroje ze serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Energie, bílkovina, nulový tuk, gramáž porce a zdroj se uloží; `null` vlákniny zůstane `null`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c60bfc2a26933bf4"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-c60bfc2a26933bf4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:299–307`

```dart
test('⭐ starý server (klíče maker chybí) ⇒ lokální makra ⛔ nesmaže', () async {
```

**Účel:** Hlídá, že starý server bez klíčů maker místní makra nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po stažení jídla bez klíčů maker zůstanou místní energie a tuk.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c4bab69aea8c8a7a"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-c4bab69aea8c8a7a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:309–314`

```dart
test('nový server pošle „nevím" (null) ⇒ server vyhrává', () async {
```

**Účel:** Hlídá, že výslovné „nevím“ ze serveru má přednost.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Server pošle energii `null`; místní hodnota se přepíše na `null`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-a9860fb1884819ce"></a>
### `main.@group:3`

**ID:** `SYMBOL-a9860fb1884819ce` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:317–416`

```dart
group('snímek výživy u zapsaného jídla', () {
```

**Účel:** Skupina snímku výživy u zapsaného jídla.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Lokální funkce `vlozZaznam` vloží syntetický záznam jídla s volitelnou energií a sacharidy a zařadí ho do fronty; `serverovyZaznam` sestaví záznam ze serveru. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9842f3b497c0d4d4"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-9842f3b497c0d4d4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:341–366`

```dart
test('⭐ POST /meal-events/ nese všech 5 nutrition_* (null = nevím), jen ' 'když telefon něco ví', () async {
```

**Účel:** Hlídá, že zápis jídla nese snímek výživy jen tehdy, když ho telefon zná.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `pushMealEventsForTest` nese záznam se snímkem pole `nutrition_kcal` a `nutrition_carbs_g` a výslovné `null` vlákniny; záznam bez snímku nemá žádný klíč `nutrition_` (snímek dopočítá server).

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-365c61cd4b17b01e"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-365c61cd4b17b01e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:381–398`

```dart
test('⭐ pull: nový záznam se snímkem ze serveru', () async {
```

**Účel:** Hlídá uložení snímku z nového záznamu ze serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `upsertMealEventFromServerForTest` uloží energii a tuk; neznámá bílkovina zůstane `null`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e0c11d2ba537bfb5"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-e0c11d2ba537bfb5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:400–415`

```dart
test('⭐ pull ze STARÉHO serveru (bez klíčů) lokální snímek ⛔ nesmaže; ' 'nový server ho přepíše (server vyhrává)', () async {
```

**Účel:** Hlídá, že starý server snímek nesmaže a nový ho přepíše.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Druhé uložení téhož záznamu bez klíčů snímku nechá energii beze změny; třetí s jinou energií ji přepíše.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart`

Soubor má 638 řádků (SHA-256 obsahu v LF `d433348ee572cb075015c53042ca0af803098a4f9e5b7c95c73334f8606677c9`). Přidal ho commit `070abe903` (7. 10. 2026) a naposledy ho změnil `8bfa99eed` (8. 10. 2026). Vznikl spolu s tlačítkem „Zkusit odeslat znovu“, které vrací odmítnuté záznamy do fronty a hlásí výsledek, a s důvodem čekající vazby dávky na jídlo, který se po dvou hodinách ukáže v panelu (7. 10. 2026); commit z 8. 10. 2026 převedl hlídané texty panelu na vykání. Proměnné `casJidla` a `casJidlaText` jsou čas syntetického jídla tři hodiny před během testu a jeho text v panelu, `cs` jsou české lokalizace. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 22. Testy celkem: 15 případů.

**Platnost:** Testový kód repozitáře od `070abe903` (7. 10. 2026), naposledy změněný v `8bfa99eed` (8. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`, `app_localizations.dart`, `record_history_page.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-46de68e781ecdb59"></a>
### `MockDio`

**ID:** `SYMBOL-46de68e781ecdb59` · **Druh:** třída · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:46–46`

```dart
class MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-bb34e1a441dc0db4"></a>
### `MockConnectivityService`

**ID:** `SYMBOL-bb34e1a441dc0db4` · **Druh:** třída · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:48–48`

```dart
class MockConnectivityService extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-25ec18629596d6eb"></a>
### `FakeRequestOptions`

**ID:** `SYMBOL-25ec18629596d6eb` · **Druh:** třída · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:50–50`

```dart
class FakeRequestOptions extends Fake implements RequestOptions {}
```

**Účel:** Prázdná náhrada `RequestOptions` pro `registerFallbackValue` (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Slouží jen jako záložní hodnota argumentu pro `any()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání neimplementovaného člena vyhodí chybu.

**Volající a návaznosti:** `setUpAll` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-f0ebaa14452c064e"></a>
### `main`

**ID:** `SYMBOL-f0ebaa14452c064e` · **Druh:** funkce · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:52–638`

```dart
void main() {
```

**Účel:** Registrační kořen testů opětovného odeslání a hlášení čekající vazby dávky (7. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 15 případů.

**Postup:** Inicializuje testovací vazbu Flutteru a vypne varování Driftu o více databázích; `setUpAll` zaregistruje záložní `RequestOptions`. `setUp` vyprázdní předvolby, otevře paměťovou databázi a připraví náhradu Dio: `POST` záznamu jídla podle proměnné `chybaZaznamuJidla` odmítne zadaným kódem, nebo přijme a vrátí nové id; `PATCH` zaznamená cestu; `GET` dávek vrátí nastavitelný seznam a zaznamená dotaz. Sestaví `SyncService` s online připojením; `tearDown` službu uvolní a databázi zavře. Lokální funkce `odpoved` a `chyba` sestaví odpověď a chybu Dio, `vlozJidlo` a `vlozDavku` vloží syntetické jídlo a dávku, `zestarnoutZamery` posune čas založení záměrů vazby, `pozornost` načte položky vyžadující pozornost k zadanému času, `zamer` vrátí jediný záměr vazby a `textyPanelu` texty panelu. Zaregistruje tři skupiny. Úvodní komentář popisuje příčinu: server odmítl jídlo, záměr vazby dávky na ně tiše čekal a tlačítko jen spustilo synchronizaci, která odmítnuté položky vynechala; nic se nemá mazat potichu.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a8964c092703a9a0"></a>
### `main.@group:1`

**ID:** `SYMBOL-a8964c092703a9a0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:283–452`

```dart
group('Ⓑ záměr vazby čekající na id křičí po 2 h — s důvodem', () {
```

**Účel:** Skupina hlášení záměru vazby, který čeká na id, po dvou hodinách s důvodem.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 7 testů; celkem 7 případů.

**Postup:** Zaregistruje sedm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4853e7443b990e2c"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-4853e7443b990e2c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:284–331`

```dart
test('jidlo_v_dead_letteru_a_cekajici_vazba_po_2h_panel_s_duvodem_' '2026_10_07', () async {
```

**Účel:** Hlídá jídlo odmítnuté serverem a čekající vazbu dávky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Server jídlo odmítne kódem 422; vazba se neodešle a záměr má důvod `duvodCekaJidloOdmitnuto`. Těsně před dvěma hodinami ukáže pozornost jen jídlo, po dvou hodinách i vazbu s odkazem na historii; panel uvede typ, čas a jméno jídla, kód chyby, důvod a radu otevřít jídlo v historii. Jídlo ani záměr se nesmažou.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f5a9fd3fc6a2a0ef"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-f5a9fd3fc6a2a0ef` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:333–353`

```dart
test('rejected_davka_a_zamer_hlaseno_s_duvodem_2026_10_07', () async {
```

**Účel:** Hlídá vazbu na dávku odmítnutou serverem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záměr má důvod `duvodCekaDavkaOdmitnuta`; po třech hodinách ho pozornost ukáže a panel uvede, že server dávku nepřijal, s radou otevřít dávku. Dávka zůstane.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f38f5ea4aa56a1eb"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-f38f5ea4aa56a1eb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:355–385`

```dart
test('serverId0_nikdy_nenavazane_hlaseno_ne_tise_nic_nesmazano_2026_10_07', () async {
```

**Účel:** Hlídá dávku se serverovým id nula, kterou server nemá.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** U záměru staršího dvou hodin aplikace id dohledává dotazem na dávky; server dávku nemá, vazba neodejde a záměr má důvod `duvodCekaDavkaNaServeruNeni`. Panel to uvede s prosbou o nahlášení; dávka ani záměr se nesmažou.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0c8f26983f62df1e"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-0c8f26983f62df1e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:387–408`

```dart
test('serverId0_samooprava_dohleda_id_a_vazba_odejde_2026_10_07', () async {
```

**Účel:** Hlídá samoopravu: dohledání serverového id dávky podle klíče.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Server vrátí dávku se shodným klíčem; odejde `PATCH` vazby na dohledané id, dávka ho uloží a záměr zmizí.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1a13938a9a11e4a5"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-1a13938a9a11e4a5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:410–426`

```dart
test('cerstvy_zamer_nedohledava_hned_jen_zapise_duvod_2026_10_07', () async {
```

**Účel:** Hlídá, že čerstvý záměr id hned nedohledává.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez dotazu na dávky zapíše jen důvod `duvodCekaDavkaBezId`; před dvěma hodinami pozornost vazbu neukáže.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-58d4cdde345c5e21"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-58d4cdde345c5e21` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:428–441`

```dart
test('jidlo_ktere_se_mezitim_odesle_vazba_projde_sama_2026_10_07', () async {
```

**Účel:** Hlídá jídlo, které se mezitím odešle.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záměr nejdřív čeká s důvodem `duvodCekaJidloNeodeslano`; po odeslání jídla odejde `PATCH` vazby a záměr zmizí.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-1db1b03cf576f909"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-1db1b03cf576f909` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:443–451`

```dart
test('hranice 2 h a typ vazby sedí s DAO dávek', () {
```

**Účel:** Hlídá shodu konstant hranice a typu vazby.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncQueueDao.vazbaKriciPo` jsou dvě hodiny, `typVazbyDavky` se rovná `InsulinDoseDao.frontaVazbaDavky` a obnova ikony pozornosti je nejvýš třicet minut.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a9677922cb6abdfd"></a>
### `main.@group:2`

**ID:** `SYMBOL-a9677922cb6abdfd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:455–596`

```dart
group('Ⓒ „Zkusit odeslat znovu" vrátí dead-letter a řekne výsledek', () {
```

**Účel:** Skupina tlačítka „Zkusit odeslat znovu“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů nad `zkusitOdeslatZnovu`.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d2fb7e3b033202b2"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-d2fb7e3b033202b2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:456–485`

```dart
test('zkusit_znovu_vrati_dead_letter_do_fronty_a_ukaze_vysledek_' '2026_10_07', () async {
```

**Účel:** Hlídá vrácení odmítnutého záznamu do fronty a hlášení výsledku.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Běžná synchronizace odmítnuté jídlo vynechá. `zkusitOdeslatZnovu` vrátí jednu položku, odešle jídlo i vazbu dávky, nic neblokuje ani nečeká a trvale odmítnuté položky zmizí; text výsledku uvede počet odeslaných a že nic dalšího nevisí.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-030e8278a63872ef"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-030e8278a63872ef` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:487–514`

```dart
test('zkusit_znovu_server_znovu_odmitne_blokovano_s_duvodem_nic_' 'nesmazano_2026_10_07', () async {
```

**Účel:** Hlídá opětovné odmítnutí serverem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek: jedna vrácená, nic odeslaného, jedna blokovaná s důvodem kódu 422 a jedna čekající vazba; text to uvede. Jídlo, odmítnutá položka i záměr zůstanou.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-76698342c10a596a"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-76698342c10a596a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:516–555`

```dart
test('zkusit_znovu_offline_odezva_vraceno_do_fronty_rozdil_katalogu_' 'zustava_2026_10_07', () async {
```

**Účel:** Hlídá stisk bez připojení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Offline výsledek vrátí odmítnuté jídlo do fronty s nulovým počtem pokusů a zachovanou chybou, žádný `POST` neodejde a text uvede offline stav a počet vrácených. Rozdíl katalogu zůstane na mezi pokusů (čeká na rozhodnutí).

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f9360f89d3960884"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-f9360f89d3960884` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:557–572`

```dart
test('zkusit_znovu_pri_bezicim_syncu_odezva_2026_10_07', () async {
```

**Účel:** Hlídá stisk při běžící synchronizaci.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Výsledek má stav `bezi`, text uvede, že synchronizace už běží, a fronta se nezmění.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-c6961e28477e4379"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-c6961e28477e4379` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:574–595`

```dart
test('oprava_zaznamu_v_historii_vrati_odmitnute_zalozeni_2026_10_07', () async {
```

**Účel:** Hlídá, že uložení úpravy jídla v historii vrátí odmítnuté založení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po `ulozitUpravuJidla` není položka mezi trvale odmítnutými a jídlo je mezi připravenými k odeslání.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-e6121431418ad16f"></a>
### `main.@group:3`

**ID:** `SYMBOL-e6121431418ad16f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:599–637`

```dart
group('texty — nikdy prázdno (DK11)', () {
```

**Účel:** Skupina textů, které nikdy nejsou prázdné.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-69cd75dc884c7af9"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-69cd75dc884c7af9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:600–616`

```dart
test('neznamy_duvod_rika_nevime_proc_2026_10_07', () {
```

**Účel:** Hlídá lidský důvod fronty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `lidskyDuvodFronty` pro `null`, prázdný a neznámý text uvede, že důvod nevíme; pro kód 503 výpadek a pro trvalé 404 číslo chyby.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-43403f3309511910"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-43403f3309511910` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:618–626`

```dart
test('texty existují ve všech jazycích', () {
```

**Účel:** Hlídá texty ve všech jazycích.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro češtinu, angličtinu a slovenštinu (cyklus uvnitř testu) jsou texty opětovného odeslání neprázdné a dosazují zadané hodnoty.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-fd1b96a09126c61d"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-fd1b96a09126c61d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:628–636`

```dart
test('tlačítko volá zkusitOdeslatZnovu a ukáže výsledek (statická)', () {
```

**Účel:** Hlídá zapojení tlačítka ve zdroji.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `pending_sync_indicator.dart` přečtený jako text už nevolá jen synchronizaci a obsahuje `zkusitOdeslatZnovu()`, `textVysledkuOdeslaniZnovu(` a `l10n.syncZnovuOdesilam`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart`

Soubor má 354 řádků (SHA-256 obsahu v LF `ceaedae98a0a45ffd17d2c7f51b887d92c021742da2443897715bdd03f0cd9e4`). Přidal ho commit `b13124245` (29. 9. 2026). Vznikl spolu s vazbou zápisů synchronizace na generaci účtu a pojistkou v `AuthInterceptor`, aby léčba hypa jednoho účtu neodešla pod jiným účtem po přepnutí na sdíleném telefonu (rozhodnutí majitele z 28. 9. 2026, commit z 29. 9. 2026). Konstanta `_kCas` je pevný syntetický čas záznamů; adresa klienta ve skupině interceptoru je syntetická na vyhrazené doméně. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 19. Testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře od `b13124245` (29. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-a82cbe7560a408a1"></a>
### `_MockDio`

**ID:** `SYMBOL-a82cbe7560a408a1` · **Druh:** třída · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:45–45`

```dart
class _MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina kroku synchronizace v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-8f74e651ddf083ea"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-8f74e651ddf083ea` · **Druh:** třída · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:47–47`

```dart
class _MockConnectivity extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina kroku synchronizace v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-38db00322275f839"></a>
### `_MockAuthStorage`

**ID:** `SYMBOL-38db00322275f839` · **Druh:** třída · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:49–49`

```dart
class _MockAuthStorage extends Mock implements AuthStorage {}
```

**Účel:** Náhrada `AuthStorage` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina `AuthInterceptor` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-edb1d1baad96d94e"></a>
### `_ZaznamHttp`

**ID:** `SYMBOL-edb1d1baad96d94e` · **Druh:** třída · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:52–78`

```dart
class _ZaznamHttp implements HttpClientAdapter {
```

**Účel:** Náhradní adaptér HTTP, který zaznamená skutečně odeslané požadavky.

**Vstupy:** Funkce `kod` vracející kód odpovědi (z konstruktoru).

**Výstup:** Třída implementující `HttpClientAdapter`; pole `kod` (funkce kódu), `odeslano` (seznam odeslaných požadavků) a volitelné zpětné volání `priOdeslani`.

**Postup:** Metoda `fetch` uloží požadavek, zavolá `priOdeslani` a vrátí tělo JSON s id a aktuálním kódem; `close` nic nedělá.

**Vedlejší účinky:** Plní seznam požadavků v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Skupina `AuthInterceptor` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-d275dd50d556dece"></a>
### `_ZaznamHttp.new`

**ID:** `SYMBOL-d275dd50d556dece` · **Druh:** konstruktor · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:53–53`

```dart
_ZaznamHttp(this.kod);
```

**Účel:** Konstruktor náhradního adaptéru.

**Vstupy:** `kod` (funkce, která vrátí kód odpovědi).

**Výstup:** Instance `_ZaznamHttp`.

**Postup:** Uloží funkci kódu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `setUp` skupiny `AuthInterceptor`.

**Čas a souběh:** Synchronní.

<a id="symbol-a714fa5f5652d4ad"></a>
### `_ZaznamHttp.fetch`

**ID:** `SYMBOL-a714fa5f5652d4ad` · **Druh:** metoda · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:60–74`

```dart
Future<ResponseBody> fetch(RequestOptions options, Stream<Uint8List>? requestStream, Future<void>? cancelFuture) async {
```

**Účel:** Zaznamená požadavek a vrátí připravenou odpověď.

**Vstupy:** `options` (požadavek), proud těla a budoucnost zrušení (nepoužité).

**Výstup:** `Future<ResponseBody>` s tělem JSON, kódem z funkce `kod` a hlavičkou typu obsahu JSON.

**Postup:** Přidá `options` do `odeslano`, zavolá `priOdeslani` (pokud je nastavené) a vrátí `ResponseBody.fromString`.

**Vedlejší účinky:** Zapíše požadavek do seznamu; zpětné volání může zvýšit generaci účtu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Klient Dio při každém požadavku, který projde interceptorem.

**Čas a souběh:** Asynchronní.

<a id="symbol-454e82416f9628c2"></a>
### `_ZaznamHttp.close`

**ID:** `SYMBOL-454e82416f9628c2` · **Druh:** metoda · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:77–77`

```dart
void close({bool force = false}) {}
```

**Účel:** Zavření adaptéru (bez činnosti).

**Vstupy:** Volitelné `force`.

**Výstup:** Nic.

**Postup:** Prázdné tělo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Klient Dio.

**Čas a souběh:** Synchronní.

<a id="symbol-2e3a0f0c48aa2660"></a>
### `main`

**ID:** `SYMBOL-2e3a0f0c48aa2660` · **Druh:** funkce · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:82–354`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že léčba hypa nepřejde po přepnutí účtu do jiného účtu (28. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 9 případů.

**Postup:** Inicializuje testovací vazbu Flutteru a vypne varování Driftu o více databázích. Zaregistruje dvě skupiny. Úvodní komentář popisuje situaci rodinného telefonu: během odesílání dvou záznamů léčby hypa se přihlásí jiný účet a druhý zápis by si přečetl jeho token. Po úpravě další zápis po změně generace účtu neodejde, odpověď předchozího účtu se nezapíše a záznamy zůstanou čekající; interceptor nepustí vázaný požadavek s tokenem jiného účtu a po 401 ho neobnovuje ani neopakuje.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ee0549fb13ac57f1"></a>
### `main.@group:1`

**ID:** `SYMBOL-ee0549fb13ac57f1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:87–231`

```dart
group('⭐ krok syncu (léčba hypa) — generace účtu', () {
```

**Účel:** Skupina kroku synchronizace léčby hypa s generací účtu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** `setUp` vyprázdní předvolby, otevře paměťovou databázi a připraví náhradu Dio: první `POST` čeká na `Completer` (a ohlásí odeslání), další vrátí 201 s id; zaznamená `options` a počet zápisů. Sestaví `SyncService`; `tearDown` službu uvolní a databázi zavře. Lokální funkce `vlozZachranu` vloží čekající syntetickou léčbu hypa, `ok` sestaví odpověď 201. Zaregistruje čtyři testy.

**Vedlejší účinky:** `setUp`/`tearDown` mění paměťovou databázi Drift a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-df8f0264d5b77e31"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-df8f0264d5b77e31` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:169–190`

```dart
test('⭐ přepnutí účtu během 1. POSTu ⇒ 2. léčba ⛔ neodejde, odpověď se ' '⛔ nezapíše, obě zůstanou pending', () async {
```

**Účel:** Hlídá přepnutí účtu během prvního zápisu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Během prvního `POST` se zvýší generace účtu (`AccountScope.bumpGeneration`). Odejde jediný zápis, odpověď se nezapíše (bez serverového id) a oba záznamy zůstanou `pending`.

**Vedlejší účinky:** Mění paměťovou databázi Drift a generaci účtu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-32a5393a58e7e3e2"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-32a5393a58e7e3e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:192–202`

```dart
test('⭐ zápis nese generaci účtu v options.extra (pro AuthInterceptor)', () async {
```

**Účel:** Hlídá, že zápis nese generaci účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `options.extra` zápisu obsahuje pod klíčem `GeneraceUctuPozadavku.klic` aktuální generaci.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-859e6de8faed58b8"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-859e6de8faed58b8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:204–214`

```dart
test('regrese: bez přepnutí odejdou obě a potvrdí se', () async {
```

**Účel:** Regrese: bez přepnutí odejdou oba zápisy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odejdou dva `POST` a oba záznamy mají stav `synced`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-fc14e1ad72dd5d85"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-fc14e1ad72dd5d85` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:216–230`

```dart
test('⭐ po přepnutí (relogin téhož účtu) další sync pošle, co čekalo', () async {
```

**Účel:** Hlídá, že po přepnutí další synchronizace odešle, co čekalo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po změně generace během zápisu zůstane záznam `pending`; další běh ho odešle a označí `synced`.

**Vedlejší účinky:** Mění paměťovou databázi Drift a generaci účtu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-77230302876cc839"></a>
### `main.@group:2`

**ID:** `SYMBOL-77230302876cc839` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:234–353`

```dart
group('⭐ AuthInterceptor — požadavek vázaný na účet', () {
```

**Účel:** Skupina `AuthInterceptor` a požadavku vázaného na účet.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** `setUp` připraví náhradu úložiště tokenů (čtení tokenu přes `Completer`), adaptér `_ZaznamHttp` s nastavitelným kódem a klienta Dio se syntetickou adresou a `AuthInterceptor`, jehož obnova tokenu počítá volání. Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4215870953e9d00f"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-4215870953e9d00f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:264–294`

```dart
test('⭐ přepnutí účtu během čtení tokenu ⇒ požadavek ⛔ neodejde ' '(s tokenem B)', () async {
```

**Účel:** Hlídá přepnutí účtu během čtení tokenu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Generace se zvýší, než čtení tokenu doběhne; požadavek vázaný na původní generaci skončí chybou změny účtu (`GeneraceUctuPozadavku.jeZmenaUctu`) a nic se neodešle.

**Vedlejší účinky:** Mění generaci účtu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-b1fdd6986fbff1a0"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-b1fdd6986fbff1a0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:296–315`

```dart
test('⭐ 401 po přepnutí účtu ⇒ ⛔ žádná obnova ani opakování', () async {
```

**Účel:** Hlídá odpověď 401 po přepnutí účtu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adaptér při odeslání zvýší generaci a vrátí 401; obnova tokenu neproběhne, požadavek odešel jen jednou a výsledkem je `DioException`.

**Vedlejší účinky:** Mění generaci účtu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-afe291ecce41f12a"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-afe291ecce41f12a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:317–328`

```dart
test('regrese: vázaný požadavek bez přepnutí odejde s tokenem', () async {
```

**Účel:** Regrese: vázaný požadavek bez přepnutí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď 201 a odeslaný požadavek nese hlavičku `Authorization` s načteným tokenem.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7507c92b367d78ab"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-7507c92b367d78ab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:330–335`

```dart
test('regrese: NEvázaný požadavek se chová jako dřív (opt-in)', () async {
```

**Účel:** Regrese: nevázaný požadavek se chová jako dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po změně generace odejde požadavek bez označení normálně (201, jeden odeslaný).

**Vedlejší účinky:** Mění generaci účtu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d42d8143356f0bed"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-d42d8143356f0bed` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:337–352`

```dart
test('regrese: 401 bez přepnutí ⇒ obnova proběhne jako dřív', () async {
```

**Účel:** Regrese: 401 bez přepnutí obnoví token.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Obnova proběhne jednou a uloží se obnovený token (`saveAccessToken`); výsledek opakování test nehodnotí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/data/v4_opravy_zachrana_smazana_test.dart`

Soubor má 243 řádků (SHA-256 obsahu v LF `b78f8573accb87c716a1641e0d645ec8ce7902003acb40c53c5fe7818eaf868d`). Přidal ho commit `7b61133ad` (26. 9. 2026) a naposledy ho změnil `b13124245` (29. 9. 2026). Vznikl spolu s ukončením záznamu léčby hypa, který byl mezitím smazaný na serveru (26. 9. 2026); commit z 29. 9. 2026 doplnil předávání `options` do náhrad zápisů. Konstanta `_kCas` je pevný syntetický čas záznamu. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 9. Testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře od `7b61133ad` (26. 9. 2026), naposledy změněný v `b13124245` (29. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-0223e7e0a0a42864"></a>
### `_MockDio`

**ID:** `SYMBOL-0223e7e0a0a42864` · **Druh:** třída · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:39–39`

```dart
class _MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-529bb919b43d5324"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-529bb919b43d5324` · **Druh:** třída · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:41–41`

```dart
class _MockConnectivity extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-48fccaef44fcb9fb"></a>
### `_FakeRequestOptions`

**ID:** `SYMBOL-48fccaef44fcb9fb` · **Druh:** třída · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:43–43`

```dart
class _FakeRequestOptions extends Fake implements RequestOptions {}
```

**Účel:** Prázdná náhrada `RequestOptions` pro `registerFallbackValue` (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Slouží jen jako záložní hodnota argumentu pro `any()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání neimplementovaného člena vyhodí chybu.

**Volající a návaznosti:** `setUpAll` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-327a45325f75f7bb"></a>
### `main`

**ID:** `SYMBOL-327a45325f75f7bb` · **Druh:** funkce · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:47–243`

```dart
void main() {
```

**Účel:** Registrační kořen testů opakovaného odeslání smazaného záznamu léčby hypa (26. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Inicializuje testovací vazbu Flutteru a vypne varování Driftu o více databázích; `setUpAll` zaregistruje záložní `RequestOptions`. `setUp` vyprázdní předvolby, otevře paměťovou databázi a sestaví `SyncService` s náhradou Dio a online připojením; `tearDown` službu uvolní a databázi zavře. Lokální funkce `odpoved` a `chyba404` sestaví odpověď a chybu 404 s tělem, `vlozZachranu` vloží syntetickou léčbu hypa a `patchOdpovi` nastaví odpověď na `PATCH` a počítá volání. Zaregistruje pět testů. Úvodní komentář popisuje situaci: odpověď na zápis se ztratí, záznam se mezitím smaže na webu a opakované odeslání vrátí původní smazaný záznam; řádek pak visel navždy. Po úpravě se řádek ukončí jako smazaný na serveru, do historie oznámení se zapíše informace a 404 z proxy se nemaže.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c8bdab8a4f4eb1af"></a>
### `main.@test:1`

**ID:** `SYMBOL-c8bdab8a4f4eb1af` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:139–171`

```dart
test('⭐ replay SMAZANÉHO záznamu (is_deleted) ⇒ řádek ukončen, ⛔ žádný ' 'PATCH, informace v historii', () async {
```

**Účel:** Hlídá opakované odeslání, na které server vrátí smazaný záznam.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď s `idempotent_replay` a `is_deleted`: řádek z telefonu zmizí, ani druhá synchronizace nepošle `PATCH`, nic nečeká a v historii oznámení (`NotificationCenter.load`) je právě jedna položka o smazání.

**Vedlejší účinky:** Mění paměťovou databázi Drift a předvolby historie oznámení.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-290c95b054fb4b9e"></a>
### `main.@test:2`

**ID:** `SYMBOL-290c95b054fb4b9e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:173–192`

```dart
test('⭐ čekající úprava a PATCH 404 „Rescue event not found" ⇒ řádek ' 'ukončen (dřív visel navždy)', () async {
```

**Účel:** Hlídá čekající úpravu, na kterou server odpoví 404 s přesným textem routeru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek `pending_update` po odpovědi „Rescue event not found“ zmizí; druhá synchronizace už nic nepošle (jediný `PATCH`).

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-4e52f9ef232ed1b4"></a>
### `main.@test:3`

**ID:** `SYMBOL-4e52f9ef232ed1b4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:194–203`

```dart
test('⛔ 404 z proxy (bez textu routeru) se NEMAŽE — zkouší se dál', () async {
```

**Účel:** Hlídá, že 404 z proxy bez textu routeru řádek nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď 404 s tělem HTML nechá řádek ve stavu `pending_update`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-687ac04016d2fa0c"></a>
### `main.@test:4`

**ID:** `SYMBOL-687ac04016d2fa0c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:205–219`

```dart
test('regrese: běžný replay (nesmazaný) ⇒ pending_update jako dřív', () async {
```

**Účel:** Regrese: běžné opakované odeslání nesmazaného záznamu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď s `idempotent_replay` a `is_deleted: false` dá řádku serverové id a stav `pending_update`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-2fc5c04478d5cb20"></a>
### `main.@test:5`

**ID:** `SYMBOL-2fc5c04478d5cb20` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/v4_opravy_zachrana_smazana_test.dart:221–242`

```dart
test('rozpoznání „na serveru už není" jen podle přesné odpovědi routeru', () {
```

**Účel:** Hlídá rozpoznání záznamu, který na serveru už není.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyncService.jeZachranaNaServeruPryc` vrátí `true` jen pro 404 s textem „Rescue event not found“ v poli `error` nebo `detail`; pro jiný text nebo bez těla `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart`

Soubor má 478 řádků (SHA-256 obsahu v LF `0a844b825075729002be2fd64e43dade70eec7c8190a750767f6436b0e9eba60`). Přidal ho commit `b13124245` (29. 9. 2026). Vznikl spolu s podmíněným potvrzením odeslání léčby hypa, tlaku, HbA1c a váhy, které nepřepíše změnu provedenou během letícího požadavku (rozhodnutí majitele z 28. 9. 2026, commit z 29. 9. 2026). Konstanta `_kCas` je pevný syntetický čas záznamů. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 17. Testy celkem: 12 případů.

**Platnost:** Testový kód repozitáře od `b13124245` (29. 9. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026). Importovaný modul aplikace se mezi 1.46.2+62 a 1.47.0+63 změnil (`sync_service.dart`); test se nespouštěl, shodu chování v 1.47.0+63 běh nedokládá.

<a id="symbol-35e0fa089bf0de6a"></a>
### `_MockDio`

**ID:** `SYMBOL-35e0fa089bf0de6a` · **Druh:** třída · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:38–38`

```dart
class _MockDio extends Mock implements Dio {}
```

**Účel:** Náhrada `Dio` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-b21724aaba9c9248"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-b21724aaba9c9248` · **Druh:** třída · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:40–40`

```dart
class _MockConnectivity extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-3bed876122fbebd4"></a>
### `main`

**ID:** `SYMBOL-3bed876122fbebd4` · **Druh:** funkce · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:44–478`

```dart
void main() {
```

**Účel:** Registrační kořen testů potvrzení odeslání během souběžné úpravy nebo smazání (28. 9. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 12 případů.

**Postup:** Inicializuje testovací vazbu Flutteru a vypne varování Driftu o více databázích. `setUp` vyprázdní předvolby, otevře paměťovou databázi a připraví řízený server: `POST` a `PATCH` zaznamenají tělo a drží odpověď v `Completer`, dokud ji test nepustí (a ohlásí odeslání), `DELETE` zaznamená cestu a vrátí 204. Sestaví `SyncService`; `tearDown` službu uvolní a databázi zavře. Lokální funkce `odpoved` sestaví odpověď, `drzet` vrátí drženou odpověď a `dalsiKoloOdpoviHned` připraví další kolo s okamžitou odpovědí. Zaregistruje dvě skupiny. Úvodní komentář popisuje situaci: během pomalého odeslání se záznam opraví nebo smaže a potvrzení serveru ho dřív bezpodmínečně označilo jako odeslaný; po úpravě se stav `synced` zapíše jen tehdy, když řádek pořád odpovídá odeslanému snímku.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi a předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e36f58234b9d2053"></a>
### `main.@group:1`

**ID:** `SYMBOL-e36f58234b9d2053` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:145–345`

```dart
group('⭐ léčba hypa — ACK během souběžné úpravy / smazání', () {
```

**Účel:** Skupina potvrzení léčby hypa během souběžné úpravy nebo smazání.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 8 testů; celkem 8 případů.

**Postup:** Lokální funkce `vlozZachranu` vloží syntetickou léčbu hypa, `opravitNa25g` provede stejný zápis úpravy množství jako úprava v historii záznamů (stav `pending_update` se serverovým id, jinak `pending`). Zaregistruje osm testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e6bfbbe586c6f572"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-e6bfbbe586c6f572` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:183–210`

```dart
test('⭐ edit_amount_POST: oprava 15 → 25 g během POSTu ⇒ pending_update ' '+ serverId, příští sync pošle PATCH s 25 g', () async {
```

**Účel:** Hlídá úpravu množství během prvního zápisu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Úprava proběhne, zatímco `POST` čeká; po odpovědi má řádek stav `pending_update`, serverové id a upravené sacharidy. Další synchronizace pošle jeden `PATCH` s upravenými sacharidy a řádek je `synced`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-ab006d8a44e97752"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-ab006d8a44e97752` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:212–234`

```dart
test('⭐ delete_POST: smazání během POSTu ⇒ zůstane deleted + serverId, ' 'příští sync pošle DELETE (dřív se záznam v historii vrátil)', () async {
```

**Účel:** Hlídá smazání během prvního zápisu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po odpovědi zůstane řádek `deleted` se serverovým id; další synchronizace pošle `DELETE` a řádek zmizí.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-b5aa0e4a9ca99c80"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-b5aa0e4a9ca99c80` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:236–255`

```dart
test('⭐ edit_amount_PATCH: oprava během PATCHe ⇒ zůstane pending_update', () async {
```

**Účel:** Hlídá úpravu během `PATCH`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek zůstane `pending_update` se serverovým id; další kolo pošle druhý `PATCH` s upravenými sacharidy.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-eabd031a74740150"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-eabd031a74740150` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:257–273`

```dart
test('⭐ delete_PATCH: smazání během PATCHe ⇒ zůstane deleted', () async {
```

**Účel:** Hlídá smazání během `PATCH`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek zůstane `deleted`; další synchronizace pošle `DELETE`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-6fb6a1e67be60a05"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-6fb6a1e67be60a05` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:275–287`

```dart
test('regrese: bez souběhu ⇒ synced + serverId (jako dřív)', () async {
```

**Účel:** Regrese: potvrzení bez souběhu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek má stav `synced` a serverové id; odešel jeden `POST`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5fbc57590a90e00c"></a>
### `main.@group:1.@test:6`

**ID:** `SYMBOL-5fbc57590a90e00c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:289–305`

```dart
test('regrese: replay (server vrátil dřívější stav) ⇒ pending_update', () async {
```

**Účel:** Regrese: opakované odeslání se starším stavem na serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď s `idempotent_replay` dá stav `pending_update` a serverové id.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-5b3ad7324b4591cb"></a>
### `main.@group:1.@test:7`

**ID:** `SYMBOL-5b3ad7324b4591cb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:307–327`

```dart
test('regrese: poznámka doplněná během POSTu („Přidat poznámku") ⇒ ' 'pending_update (dřívější noteChanged)', () async {
```

**Účel:** Regrese: poznámka doplněná během zápisu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po změně poznámky během `POST` má řádek stav `pending_update`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-579af2cc04bf5712"></a>
### `main.@group:1.@test:8`

**ID:** `SYMBOL-579af2cc04bf5712` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:329–344`

```dart
test('⛔ serverId navázané mezitím pullem se nepřepíše', () async {
```

**Účel:** Hlídá, že serverové id navázané mezitím stažením se nepřepíše.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek dostane serverové id během `POST`; id z odpovědi ho nepřepíše.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-017092a9b772ab87"></a>
### `main.@group:2`

**ID:** `SYMBOL-017092a9b772ab87` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:348–477`

```dart
group('⭐ sourozenci — tlak, HbA1c, váha (stejná vada, stejná oprava)', () {
```

**Účel:** Skupina stejného potvrzení u tlaku, HbA1c a váhy.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8bb4559d9e51b403"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-8bb4559d9e51b403` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:349–387`

```dart
test('tlak: oprava 150/95 během POSTu ⇒ pending_update + serverId', () async {
```

**Účel:** Hlídá úpravu tlaku během zápisu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Syntetický záznam tlaku se upraví během `POST`; po odpovědi je mezi čekajícími ve stavu `pending_update` se serverovým id a upravenou hodnotou.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-abf3a371128f3f64"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-abf3a371128f3f64` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:389–418`

```dart
test('HbA1c: smazání během POSTu ⇒ zůstane deleted + serverId', () async {
```

**Účel:** Hlídá smazání HbA1c během zápisu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po odpovědi zůstane záznam `deleted` se serverovým id; další synchronizace pošle `DELETE`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-0080458ff71f020c"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-0080458ff71f020c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:420–452`

```dart
test('váha: oprava během PATCHe ⇒ zůstane pending_update', () async {
```

**Účel:** Hlídá úpravu váhy během `PATCH`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záznam zůstane `pending_update` s upravenou hodnotou.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test; souběh řízený `Completer`.

<a id="symbol-5bf94c7f3acb81b9"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-5bf94c7f3acb81b9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:454–476`

```dart
test('regrese: tlak bez souběhu ⇒ synced', () async {
```

**Účel:** Regrese: tlak bez souběhu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po odeslání nic nečeká a odešel jeden `POST`.

**Vedlejší účinky:** Mění paměťovou databázi Drift.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).
