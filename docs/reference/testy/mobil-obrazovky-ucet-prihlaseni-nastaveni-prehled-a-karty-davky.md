# Testy mobilu: obrazovky účtu, přihlášení, Nastavení, Přehledu, exportu a karet dávky

[Reference](../README.md) · [Ověření e-mailu](../mobile/overeni-emailu.md) · [Registrace a obnova hesla](../mobile/registrace-a-reset.md) · [Domácnost a pozvánky](../mobile/domacnost-a-pozvanky.md) · [Úklid po smazání účtu](../mobile/uklid-po-smazani-uctu-dialogy.md) · [Karty dávky: zdroj a karanténa](../mobile/davkove-karty-zdroj-a-karantena.md) · [Řádek posledního bolusu](../mobile/posledni-bolus-radek.md) · [Obrazovka Nastavení](../mobile/nastaveni-obrazovka.md)

Dvacet jedna testových modulů hlídá obrazovky mobilu: ověření e-mailu a jazyk v přihlášení a registraci, QR kód adresy serveru, ruční kód obnovy hesla, registraci s pozvánkou a pozvánky domácnosti, varování a úklid při smazání účtu, seznam Nastavení a Menu, poslední hodnotu na Přehledu po synchronizaci, upozornění na dosah odkazu na report, nahlášení problému bez automatického odeslání, text vypnutého darování a desetinnou čárku v zobrazení. Moduly karty dávky, korekce, posledního bolusu, léčby hypa a výměny náplně pera popisují jen zobrazení a uložení záznamů; výpočet dávky ani IOB nehodnotí.

Mobilní kód na HEAD je shodný s APK 1.47.0+63 a všechny testové soubory této stránky jsou shodné s APK 1.46.2+62. Část modulů, které testy importují nebo čtou jako text, se mezi 1.46.2+62 a 1.47.0+63 změnila (hlavně lokalizace); zápisy, které testy v souborech aplikace hledají jako text, jsou v obou revizích stejné.

Stránka popisuje 284 definic: pomocné třídy, funkce a aliasy typů, registrační kořeny `main`, skupiny a jednotlivé registrace testů. `setUp`, `tearDown`, lokální a anonymní funkce jsou součástí karty rodiče; konstanty a proměnné souboru popisuje úvod oddílu. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení ověřené počítáním závorek.

## Soubor `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart`

Soubor má 438 řádků (SHA-256 obsahu v LF `635c2624f264d7291d0e9a8ec1dc4dc320b4efadda480c3776a66bb91fa75be4`). Přidal ho commit `c0d0daac2` (3. 11. 2026). Commit `700456a50` (19. 11. 2026) nahradil smyšlené e-mailové adresy v testech adresami na vyhrazené doméně `example.com`; tvrzení testů se nezměnila. Vznikl spolu s tlačítkem opětovného odeslání ověřovacího e-mailu a hlavičkou jazyka. Konstanta `_baseUrl` je syntetická adresa na vyhrazené doméně; testy obsahují i syntetické e-mailové adresy, které tato stránka neuvádí. Definic: 35. Testy celkem: 16 případů.

**Platnost:** Testový kód repozitáře od `c0d0daac2` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-d2ba77dd9a526538"></a>
### `_chyba`

**ID:** `SYMBOL-d2ba77dd9a526538` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:72–87`

```dart
DioException _chyba(int? status, [Object? data]) {
```

**Účel:** Sestaví chybu Dio pro opětovné odeslání ověřovacího e-mailu.

**Vstupy:** `status` (kód HTTP; `null` = chyba spojení) a volitelné tělo `data`.

**Výstup:** `DioException` typu `badResponse` s odpovědí, nebo `connectionError` bez odpovědi.

**Postup:** Požadavek má cestu `ApiConstants.resendVerificationPath`; podle `status` zvolí typ chyby a odpověď.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy vyhodnocení chyb a tlačítka.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-b82f97d0d318ad29"></a>
### `_Server`

**ID:** `SYMBOL-b82f97d0d318ad29` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:90–115`

```dart
class _Server implements HttpClientAdapter {
```

**Účel:** Náhradní adaptér HTTP, který zaznamená požadavky a vrátí připravenou odpověď.

**Vstupy:** Kód odpovědi a tělo z konstruktoru.

**Výstup:** Třída implementující `HttpClientAdapter`; pole `pozadavky` se zaznamenanými požadavky.

**Postup:** Metoda `fetch` uloží požadavek a vrátí tělo jako JSON; `close` nic nedělá.

**Vedlejší účinky:** Plní seznam požadavků v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy API klienta a hlavičky jazyka.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-c3696bc454133a99"></a>
### `_Server.new`

**ID:** `SYMBOL-c3696bc454133a99` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:91–91`

```dart
_Server(this.status, this.telo);
```

**Účel:** Konstruktor náhradního adaptéru.

**Vstupy:** `status` (kód HTTP) a `telo` (tělo odpovědi).

**Výstup:** Instance `_Server`.

**Postup:** Uloží kód a tělo.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy tohoto souboru.

**Čas a souběh:** Synchronní.

<a id="symbol-844d4a974b67b583"></a>
### `_Server.fetch`

**ID:** `SYMBOL-844d4a974b67b583` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:98–111`

```dart
Future<ResponseBody> fetch(RequestOptions options, Stream<Uint8List>? requestStream, Future<void>? cancelFuture) async {
```

**Účel:** Vrátí připravenou odpověď na požadavek.

**Vstupy:** `options` (požadavek), proud těla a budoucnost zrušení (nepoužité).

**Výstup:** `Future<ResponseBody>` s tělem v JSON, kódem z konstruktoru a hlavičkou typu obsahu JSON.

**Postup:** Přidá `options` do `pozadavky` a vrátí `ResponseBody.fromString(jsonEncode(telo), status, …)`.

**Vedlejší účinky:** Zapíše požadavek do seznamu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Klient Dio při každém požadavku.

**Čas a souběh:** Asynchronní.

<a id="symbol-3ff4576bd12f3661"></a>
### `_Server.close`

**ID:** `SYMBOL-3ff4576bd12f3661` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:114–114`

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

<a id="symbol-bb5329694b211b71"></a>
### `_dio`

**ID:** `SYMBOL-bb5329694b211b71` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:117–121`

```dart
Dio _dio(_Server server) {
```

**Účel:** Vytvoří klienta Dio s náhradním adaptérem.

**Vstupy:** `server` (adaptér `_Server`).

**Výstup:** `Dio` se základní adresou testu na vyhrazené doméně a zadaným adaptérem.

**Postup:** `Dio(BaseOptions(baseUrl: …))` a nastaví `httpClientAdapter`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy API klienta a hlavičky jazyka.

**Čas a souběh:** Synchronní.

<a id="symbol-d35c0927cf2c6b86"></a>
### `_jazykHlavicky`

**ID:** `SYMBOL-d35c0927cf2c6b86` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:123–128`

```dart
String? _jazykHlavicky(RequestOptions o) {
```

**Účel:** Přečte hlavičku `Accept-Language` z požadavku bez ohledu na velikost písmen.

**Vstupy:** `o` (požadavek).

**Výstup:** Hodnota hlavičky jako `String`, nebo `null`.

**Postup:** Projde hlavičky a vrátí hodnotu první, jejíž jméno je malými písmeny `accept-language`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy jazyka v požadavcích.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-0c86a171d29519f3"></a>
### `_host`

**ID:** `SYMBOL-0c86a171d29519f3` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:130–135`

```dart
Widget _host(Widget home) => MaterialApp(locale: const Locale('cs'), localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: Scaffold(body: home));
```

**Účel:** Obalí widget v `Scaffold` do `MaterialApp` pro widgetový test.

**Vstupy:** Widget k zobrazení.

**Výstup:** `Widget` (`MaterialApp` s lokalizacemi aplikace).

**Postup:** Sestaví `MaterialApp` s lokalizačními delegáty a podporovanými jazyky aplikace a se zadaným obsahem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy tlačítka opětovného odeslání.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-5832ce332121170e"></a>
### `_ucetApp`

**ID:** `SYMBOL-5832ce332121170e` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:137–143`

```dart
Widget _ucetApp({Key? key}) => MaterialApp(key: key, locale: const Locale('cs'), localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: const AccountPage(),
```

**Účel:** Sestaví aplikaci se stránkou Účet pro widgetový test.

**Vstupy:** Volitelný `key` (nový klíč vynutí nové sestavení).

**Výstup:** `MaterialApp` s lokalizacemi a stránkou `AccountPage`.

**Postup:** Česká lokalizace, delegáti a podporované jazyky aplikace, domovská stránka `AccountPage`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy stránky Účet.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-cb07903e9c3351ef"></a>
### `_MockProfil`

**ID:** `SYMBOL-cb07903e9c3351ef` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:145–145`

```dart
class _MockProfil extends Mock implements ProfileRepository {}
```

**Účel:** Náhrada `ProfileRepository` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupina testů stránky Účet (`setUp`).

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-67af12eb1a84a8bb"></a>
### `_FalesnyUcet`

**ID:** `SYMBOL-67af12eb1a84a8bb` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:147–161`

```dart
class _FalesnyUcet extends AccountApiClient {
```

**Účel:** Náhradní klient účtu s pevným profilem a počítadlem opětovného odeslání.

**Vstupy:** Profil `me` z konstruktoru.

**Výstup:** Třída odvozená z `AccountApiClient`.

**Postup:** `getMe` vrátí `me`; `resendVerification` zvýší `odeslano` a vrátí stav `scheduled`.

**Vedlejší účinky:** Mění počítadlo v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy stránky Účet.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-518a90dca2f273b9"></a>
### `_FalesnyUcet.new`

**ID:** `SYMBOL-518a90dca2f273b9` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:148–148`

```dart
_FalesnyUcet(this.me) : super(dio: Dio());
```

**Účel:** Konstruktor náhradního klienta účtu.

**Vstupy:** `me` (mapa profilu).

**Výstup:** Instance `_FalesnyUcet`.

**Postup:** Uloží profil a předá rodiči prázdného klienta Dio.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy stránky Účet.

**Čas a souběh:** Synchronní.

<a id="symbol-a546bd69bb179df4"></a>
### `_FalesnyUcet.getMe`

**ID:** `SYMBOL-a546bd69bb179df4` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:154–154`

```dart
Future<Map<String, dynamic>> getMe() async => me;
```

**Účel:** Vrátí pevný profil.

**Vstupy:** Žádné.

**Výstup:** `Future` s mapou `me`.

**Postup:** Vrátí `me`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Stránka `AccountPage`.

**Čas a souběh:** Asynchronní.

<a id="symbol-4387b75624a57b67"></a>
### `_FalesnyUcet.resendVerification`

**ID:** `SYMBOL-4387b75624a57b67` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:157–160`

```dart
Future<Map<String, dynamic>> resendVerification() async {
```

**Účel:** Zaznamená žádost o opětovné odeslání ověřovacího e-mailu.

**Vstupy:** Žádné.

**Výstup:** `Future` s mapou `{status: scheduled}`.

**Postup:** Zvýší `odeslano` a vrátí stav `scheduled`.

**Vedlejší účinky:** Mění počítadlo.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Položka ověření e-mailu na stránce Účet.

**Čas a souběh:** Asynchronní.

<a id="symbol-be5682485f792b89"></a>
### `main`

**ID:** `SYMBOL-be5682485f792b89` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:163–438`

```dart
void main() {
```

**Účel:** Registrační kořen testů opětovného odeslání ověřovacího e-mailu a jazyka v přihlášení a registraci (3. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 skupiny a 3 testy; celkem 16 případů.

**Postup:** Vytvoří české lokalizace. Zaregistruje čtyři skupiny a tři samostatné testy. Úvodní komentář uvádí, že aplikace předtím neuměla znovu poslat odkaz k ověření e-mailu ani neříkala, že e-mail není ověřený, a že přihlášení a registrace neposílaly jazyk aplikace, takže anglickou nebo slovenskou větu serveru o prvním správci přebila vlastní česká věta. Konstanta `_vetyServeru` opisuje věty serveru o prvním správci ve třech jazycích.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ee0756c56171ab3f"></a>
### `main.@group:1`

**ID:** `SYMBOL-ee0756c56171ab3f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:167–252`

```dart
group('R3-9 vyhodnocení', () {
```

**Účel:** Skupina vyhodnocení odpovědi a chyb opětovného odeslání.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e1770ded0e2b0f12"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-e1770ded0e2b0f12` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:168–178`

```dart
test('r3_9_odpoved_200_scheduled_a_already_verified_2026_11_03', () {
```

**Účel:** Hlídá vyhodnocení úspěšné odpovědi.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `vyhodnotOdpovedOvereni` dá pro `scheduled` stav `odeslano` a pro `already_verified` stav `uzOvereno`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2ca92eb2b19ca6b3"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-2ca92eb2b19ca6b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:180–189`

```dart
test('r3_9_neznama_odpoved_netvrdi_odeslano_dk11_2026_11_03', () {
```

**Účel:** Hlídá, že neznámá odpověď netvrdí odeslání.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdná odpověď i neznámý stav dají `nevime`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0d8085d186abae70"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-0d8085d186abae70` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:191–235`

```dart
test('r3_9_chyby_429_503_reason_401_404_500_sit_2026_11_03', () {
```

**Účel:** Hlídá vyhodnocení chyb podle kódu a důvodu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `vyhodnotChybuOvereni`: 429 = `limit`; 503 s důvodem `smtp_not_configured` = `bezPosty`, s `public_base_url_not_configured` = `bezAdresy`, bez důvodu = `nelzePoslat`; 401 = `neprihlasen`; 404 = `serverNeumi`; 500 = `chybaKod` s kódem; bez spojení = `bezSpojeni`; jiná výjimka = `nevime`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e4b23e5820c8ea38"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-e4b23e5820c8ea38` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:237–251`

```dart
test('r3_9_kazdy_stav_ma_vlastni_vetu_2026_11_03', () {
```

**Účel:** Hlídá, že každý stav má vlastní větu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `textOdeslaniOvereni` dá pro každý stav jinou neprázdnou větu; věta stavu `chybaKod` obsahuje kód chyby.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-47b96cf45f03e040"></a>
### `main.@test:1`

**ID:** `SYMBOL-47b96cf45f03e040` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:255–266`

```dart
test('r3_9_klient_posle_post_na_resend_verification_2026_11_03', () async {
```

**Účel:** Hlídá požadavek API klienta.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `AccountApiClient.resendVerification` pošle právě jeden požadavek `POST` na `/api/v1/auth/resend-verification` a vrátí tělo se stavem `scheduled`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-49f254a984679255"></a>
### `main.@group:2`

**ID:** `SYMBOL-49f254a984679255` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:269–323`

```dart
group('R3-9 tlačítko', () {
```

**Účel:** Skupina tlačítka „Poslat znovu“ (`OvereniEmailuPolozka`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje čtyři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8908787d3902589e"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-8908787d3902589e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:270–279`

```dart
testWidgets('r3_9_uspech_ukaze_odeslano_2026_11_03', (tester) async {
```

**Účel:** Hlídá úspěšné odeslání.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Položka ukáže větu o neověřeném e-mailu; po klepnutí na `r39-poslat-znovu` ukáže větu „odesláno“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-23e27e58519a9314"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-23e27e58519a9314` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:281–292`

```dart
testWidgets('r3_9_503_bez_smtp_rekne_proc_2026_11_03', (tester) async {
```

**Účel:** Hlídá větu, když server nemá poštu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Chyba 503 s důvodem `smtp_not_configured` ukáže větu `r39BezPosty`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-ef02f4c41b924af5"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-ef02f4c41b924af5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:294–308`

```dart
testWidgets('r3_9_limit_a_sit_maji_vetu_2026_11_03', (tester) async {
```

**Účel:** Hlídá věty limitu a chybějícího spojení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První klepnutí s chybou 429 ukáže větu limitu; druhé s chybou spojení ukáže větu bez spojení a věta limitu zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-b72b7df62debceed"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-b72b7df62debceed` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:310–322`

```dart
testWidgets('r3_9_uz_overeny_zavola_po_overeni_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že už ověřený e-mail zavolá `poOvereni`.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď `already_verified` zavolá `poOvereni` jednou a ukáže větu „už ověřeno“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-2d83e59bb1f2f1b0"></a>
### `main.@group:3`

**ID:** `SYMBOL-2d83e59bb1f2f1b0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:325–372`

```dart
group('R3-9 stránka Účet', () {
```

**Účel:** Skupina položky na stránce Účet.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** `setUp` zaregistruje v `GetIt` náhradu profilu (vrací `null`), `tearDown` `GetIt` vyprázdní. Zaregistruje dva widgetové testy.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-0370c24802a13a7f"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-0370c24802a13a7f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:336–352`

```dart
testWidgets('r3_9_neovereny_email_ukaze_tlacitko_2026_11_03', (tester) async {
```

**Účel:** Hlídá tlačítko u neověřeného e-mailu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Profil s `email_verified: false`: stránka ukáže `r39-poslat-znovu`; klepnutí zavolá odeslání jednou a ukáže větu „odesláno“.

**Vedlejší účinky:** Registruje náhradního klienta v `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-aeb914430d6d4a92"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-aeb914430d6d4a92` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:354–371`

```dart
testWidgets('r3_9_overeny_nebo_neznamy_email_bez_tlacitka_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že ověřený nebo neznámý stav e-mailu tlačítko nemá.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Profil s `email_verified: true` i profil staršího serveru bez pole ukáže e-mail bez tlačítka (cyklus uvnitř testu, nová aplikace pro každý profil).

**Vedlejší účinky:** Mění registraci v `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-d97d2eb2f2f553d7"></a>
### `main.@test:2`

**ID:** `SYMBOL-d97d2eb2f2f553d7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:375–381`

```dart
test('n7_vety_prvniho_spravce_cs_en_sk_rozpoznane_2026_11_03', () {
```

**Účel:** Hlídá rozpoznání vět serveru o prvním správci ve třech jazycích.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `jeVetaPrvnihoSpravce` rozpozná všechny věty `_vetyServeru`; věty o neplatném kódu a pozvánce ne.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-495e1450ad0aa305"></a>
### `main.@test:3`

**ID:** `SYMBOL-495e1450ad0aa305` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:383–396`

```dart
test('n7_403_s_anglickou_vetou_ma_prednost_pred_vlastni_2026_11_03', () {
```

**Účel:** Hlídá, že věta serveru o prvním správci má přednost před vlastní větou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `textChybyRegistrace` pro 403 s větou o prvním správci vrátí tuto větu beze změny, i když jde o server s pozvánkami a s kódem (cyklus přes všechny věty).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1332d4d5cdeef975"></a>
### `main.@group:4`

**ID:** `SYMBOL-1332d4d5cdeef975` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:399–437`

```dart
group('N-7 Accept-Language', () {
```

**Účel:** Skupina hlavičky `Accept-Language` v přihlášení a registraci.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** `setUp` vyprázdní paměťové předvolby. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace; `setUp` mění paměťové předvolby.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7f78246586e22151"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-7f78246586e22151` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:402–411`

```dart
test('n7_registrace_posle_jazyk_appky_2026_11_03', () async {
```

**Účel:** Hlídá jazyk v registraci.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `AuthApi.register` s jazykem `sk` pošle na cestu registrace hlavičku `sk` a v těle nemá pole `locale` (to by nastavilo jazyk profilu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-7e8b2c7b02a2d2a9"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-7e8b2c7b02a2d2a9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:413–421`

```dart
test('n7_prihlaseni_posle_jazyk_appky_2026_11_03', () async {
```

**Účel:** Hlídá jazyk v přihlášení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `AuthApi.login` s jazykem `en` pošle hlavičku `en`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-0f58ab158c6eaff8"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-0f58ab158c6eaff8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/account/run6_r3_9_n7_overeni_jazyk_2026_11_03_test.dart:423–436`

```dart
test('n7_bez_jazyka_nebo_divny_jazyk_bez_hlavicky_2026_11_03', () async {
```

**Účel:** Hlídá požadavek bez hlavičky, když jazyk chybí nebo je neplatný.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez funkce jazyka, s `null`, prázdným textem, textem s odřádkováním a další hlavičkou i s funkcí, která vyhodí výjimku, odejde registrace bez hlavičky jazyka (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart`

Soubor má 127 řádků (SHA-256 obsahu v LF `0a977103a89179768cc2fd8c8b25abd1789eade5360f0e6a91a5eb5a7951a7b6`). Přidal ho commit `7b7d6867e` (5. 11. 2026). Vznikl spolu se skenem QR kódu adresy serveru v poli Server. Definic: 10. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `7b7d6867e` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-8d93da9bd24f3204"></a>
### `main`

**ID:** `SYMBOL-8d93da9bd24f3204` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:23–127`

```dart
void main() {
```

**Účel:** Registrační kořen testů QR kódu s adresou serveru na přihlašovací obrazovce (5. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny; celkem 7 případů.

**Postup:** Zaregistruje dvě skupiny. Úvodní komentář uvádí, že aplikace adresu z QR zkontroluje (jen `https`, bez cesty, dotazu, tokenu, jména a hesla, protože v QR nesmí být tajemství), ukáže ji, čeká na potvrzení a teprve pak ji vyplní do pole; uloží se až běžným „Uložit“.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f2dfd05f2bc63617"></a>
### `main.@group:1`

**ID:** `SYMBOL-f2dfd05f2bc63617` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:24–61`

```dart
group('čistá funkce', () {
```

**Účel:** Skupina čisté funkce `adresaServeruZQr`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d4ae3b320f9c427b"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-d4ae3b320f9c427b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:25–31`

```dart
test('a19_platna_adresa_2026_11_05', () {
```

**Účel:** Hlídá přijetí platné adresy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa se stavem `ok` se normalizuje na malá písmena bez lomítka; okrajové mezery zmizí a nestandardní port zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a9ac6850e6946c3d"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-a9ac6850e6946c3d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:33–44`

```dart
test('a19_tajemstvi_v_qr_se_odmitne_2026_11_05', () {
```

**Účel:** Hlídá odmítnutí QR s tajemstvím nebo cestou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa s tokenem v dotazu, se jménem a heslem, s cestou nebo s fragmentem dá stav `tajemstviNeboCesta` a žádnou adresu (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b9ab9c9840159c19"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-b9ab9c9840159c19` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:46–60`

```dart
test('a19_neni_adresa_nebo_nepovolena_2026_11_05', () {
```

**Účel:** Hlídá obsah, který není adresou, a nepovolené `http`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `null`, prázdný text, čárový kód, jiné schéma, dvě adresy na řádcích a příliš dlouhá adresa dají `neniAdresa`; `http` mimo ladicí sestavení dá `nepovolena`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cdb0043ec653f9c6"></a>
### `main.@group:2`

**ID:** `SYMBOL-cdb0043ec653f9c6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:63–126`

```dart
group('pole Server', () {
```

**Účel:** Skupina pole Server (`ServerPole`) se skenerem QR.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** `setUp` a `tearDown` vrací testovací konfiguraci serveru. Lokální funkce `otevri` zobrazí pole s náhradním skenerem, `vstup` přečte text pole. Zaregistruje čtyři widgetové testy.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění testovací konfiguraci.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-c7b39b9aa7397145"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-c7b39b9aa7397145` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:86–98`

```dart
testWidgets('a19_qr_vyplni_adresu_az_po_potvrzeni_2026_11_05', (tester) async {
```

**Účel:** Hlídá vyplnění adresy až po potvrzení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po skenu se ukáže dialog s adresou a pole je prázdné; po „Použít“ je v poli normalizovaná adresa a `ServerConfig.origin` zůstává `null` (uloží se až tlačítkem Uložit).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-3ee7fb24da6945fd"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-3ee7fb24da6945fd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:100–107`

```dart
testWidgets('a19_qr_zrusit_nic_nevyplni_2026_11_05', (tester) async {
```

**Účel:** Hlídá zrušení dialogu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po „Zrušit“ zůstane pole prázdné.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-b5a74486af61f763"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-b5a74486af61f763` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:109–117`

```dart
testWidgets('a19_qr_s_tokenem_rekne_proc_a_nevyplni_2026_11_05', (tester) async {
```

**Účel:** Hlídá QR s tokenem.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dialog se neukáže, ukáže se chyba pole a pole zůstane prázdné.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-67aed5564c9df2a4"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-67aed5564c9df2a4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/a19_qr_parovani_serveru_2026_11_05_test.dart:119–125`

```dart
testWidgets('a19_zruseny_sken_nic_neudela_2026_11_05', (tester) async {
```

**Účel:** Hlídá zrušený sken.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Sken bez výsledku neukáže chybu ani nic nevyplní.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart`

Soubor má 186 řádků (SHA-256 obsahu v LF `1e9775bffb3397d5b20fb6e12f352d2aee38320491c85238e278a21dfab1f881`). Přidal ho commit `11f532668` (10. 11. 2026). Vznikl spolu s polem pro ruční zadání kódu obnovy hesla. Definic: 14. Testy celkem: 10 případů.

**Platnost:** Testový kód repozitáře od `11f532668` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už přeskočené APK 1.45.0+59 (`b10ef3b3d`) a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-b865d6ba44ace59c"></a>
### `_MockApiClient`

**ID:** `SYMBOL-b865d6ba44ace59c` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:38–38`

```dart
class _MockApiClient extends Mock implements ApiClient {}
```

**Účel:** Náhrada `ApiClient` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Pomocná funkce `pump` skupiny obrazovky obnovy hesla.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-d734e4ba2e43908d"></a>
### `main`

**ID:** `SYMBOL-d734e4ba2e43908d` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:43–186`

```dart
void main() {
```

**Účel:** Registrační kořen testů ručního zadání kódu obnovy hesla (10. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny a 1 test; celkem 10 případů.

**Postup:** Vytvoří české lokalizace. Zaregistruje dvě skupiny a jeden test. Úvodní komentář uvádí, že e-mail obnovy i veřejná stránka slibují ruční zadání kódu, aplikace ho ale neměla a kód šel použít jen odkazem, který některé chatovací aplikace neotevřou. Konstanta `_kod` je syntetický kód obnovy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e545550877b51710"></a>
### `main.@group:1`

**ID:** `SYMBOL-e545550877b51710` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:46–62`

```dart
group('A. vytahniKodObnovy', () {
```

**Účel:** Skupina `vytahniKodObnovy`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-90ef47a80e9a2285"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-90ef47a80e9a2285` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:47–50`

```dart
test('prázdno ⇒ null', () {
```

**Účel:** Hlídá prázdný vstup.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `null` i text jen z mezer a odřádkování dá `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2706d6cfd02e9182"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-2706d6cfd02e9182` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:51–53`

```dart
test('ořízne mezery a zalomení (vloženo z e-mailu)', () {
```

**Účel:** Hlídá oříznutí vloženého kódu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kód rozdělený odřádkováním a obalený mezerami se složí zpět.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6a4903360913db30"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-6a4903360913db30` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:54–61`

```dart
test('z celého odkazu vezme jen token', () {
```

**Účel:** Hlídá vytažení kódu z celého odkazu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Z odkazu aplikace, z webového odkazu s dalším parametrem i z holého dotazu vezme jen hodnotu `token`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-eb8ee6047c88873b"></a>
### `main.@group:2`

**ID:** `SYMBOL-eb8ee6047c88873b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:64–177`

```dart
group('B–D. obrazovka obnovy hesla', () {
```

**Účel:** Skupina obrazovky obnovy hesla (`ResetPasswordPage`).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 testů; celkem 6 případů.

**Postup:** Lokální funkce `pump` připraví klienta Dio, který zaznamená požadavky a vrátí zadaný kód a tělo (od 400 jako chybu), zaregistruje náhradu `ApiClient` v `GetIt` a zobrazí stránku. `vyplnHeslo` vyplní dvě pole hesla. `tearDown` `GetIt` vyprázdní. Zaregistruje šest widgetových testů.

**Vedlejší účinky:** Registrace; `tearDown` mění `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f34e3fe274cd9d4a"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-f34e3fe274cd9d4a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:121–125`

```dart
testWidgets('bez tokenu ⇒ pole pro kód je vidět', (t) async {
```

**Účel:** Hlídá pole pro kód bez tokenu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez tokenu je vidět pole `reset_kod_pole` a jeho popisek.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-671e819b86abdbb5"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-671e819b86abdbb5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:127–130`

```dart
testWidgets('s tokenem z odkazu ⇒ pole pro kód není', (t) async {
```

**Účel:** Hlídá, že s tokenem z odkazu pole pro kód není.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S tokenem pole `reset_kod_pole` chybí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-0613ddc90bd9723c"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-0613ddc90bd9723c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:132–145`

```dart
testWidgets('ručně vložený odkaz ⇒ POST s čistým kódem', (t) async {
```

**Účel:** Hlídá odeslání ručně vloženého odkazu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Vložený odkaz s mezerami a odřádkováním odejde jako jeden požadavek na cestu obnovy hesla s čistým kódem v těle a stránka ukáže větu o úspěchu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-f415ca94c4631248"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-f415ca94c4631248` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:147–153`

```dart
testWidgets('bez kódu ⇒ nic se neodešle', (t) async {
```

**Účel:** Hlídá, že bez kódu nic neodejde.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez kódu se po odeslání nezaznamená žádný požadavek.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-fb897643ee641a63"></a>
### `main.@group:2.@testWidgets:5`

**ID:** `SYMBOL-fb897643ee641a63` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:155–163`

```dart
testWidgets('prošlý kód ⇒ lidská věta, ne anglická hláška', (t) async {
```

**Účel:** Hlídá větu o prošlém kódu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď 400 o vypršení ukáže českou větu `resetPasswordCodeExpired` a anglická hláška serveru se neukáže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-2c5e4e644526038b"></a>
### `main.@group:2.@testWidgets:6`

**ID:** `SYMBOL-2c5e4e644526038b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:165–176`

```dart
testWidgets('neplatný kód ⇒ lidská věta', (t) async {
```

**Účel:** Hlídá větu o neplatném kódu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odpověď 400 o neplatném nebo prošlém kódu ukáže větu `resetPasswordCodeInvalid`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-aa00340266dfb86d"></a>
### `main.@test:1`

**ID:** `SYMBOL-aa00340266dfb86d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/r2_mam_kod_2026_11_10_test.dart:179–185`

```dart
test('E. dialog „Zapomenuté heslo" má tlačítko „Mám kód" → /reset-password', () {
```

**Účel:** Hlídá tlačítko „Mám kód“ v dialogu zapomenutého hesla.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `login_page.dart` používá text `forgotPasswordHaveCode` a přechod na `/reset-password`; český text je „Mám kód“.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart`

Soubor má 538 řádků (SHA-256 obsahu v LF `bf4388f780c4e18882bca23fd08a5bd3f844ca65c0d11c34c68174847dd81e89`). Přidal ho commit `218f2aede` (29. 10. 2026). Commit `700456a50` (19. 11. 2026) nahradil smyšlené e-mailové adresy v testech adresami na vyhrazené doméně `example.com`; tvrzení testů se nezměnila. Vznikl spolu s registrací s pozvánkou a správou pozvánek domácnosti. Definic: 35. Testy celkem: 20 případů.

**Platnost:** Testový kód repozitáře od `218f2aede` (29. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-bcfb6d44f2c23b1f"></a>
### `_MockAuthApi`

**ID:** `SYMBOL-bcfb6d44f2c23b1f` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:36–36`

```dart
class _MockAuthApi extends Mock implements AuthApi {}
```

**Účel:** Náhrada `AuthApi` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** Skupiny registrace s kódem, odkazu a serveru z odkazu.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-cd8ddc5172aa9f73"></a>
### `_chyba`

**ID:** `SYMBOL-cd8ddc5172aa9f73` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:40–51`

```dart
DioException _chyba(int status, Object? data, {String path = '/x'}) {
```

**Účel:** Sestaví chybu Dio s odpovědí serveru.

**Vstupy:** `status`, tělo `data` a volitelná cesta `path`.

**Výstup:** `DioException` typu `badResponse`.

**Postup:** Vytvoří požadavek s cestou a odpověď se zadaným kódem a tělem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy chyb registrace a pozvánek.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-dac118d70b6f737f"></a>
### `_host`

**ID:** `SYMBOL-dac118d70b6f737f` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:53–58`

```dart
Widget _host(Widget home) => MaterialApp(locale: const Locale('cs'), localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: home);
```

**Účel:** Obalí stránku do `MaterialApp` pro widgetový test.

**Vstupy:** Widget k zobrazení.

**Výstup:** `Widget` (`MaterialApp` s lokalizacemi aplikace).

**Postup:** Sestaví `MaterialApp` s lokalizačními delegáty a podporovanými jazyky aplikace a se zadaným obsahem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy tohoto souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-64dbdd2df2e484e1"></a>
### `_FalesneApi`

**ID:** `SYMBOL-64dbdd2df2e484e1` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:66–120`

```dart
class _FalesneApi extends HouseholdInvitesApi {
```

**Účel:** Náhradní API pozvánek domácnosti se stavem v paměti.

**Vstupy:** Žádné; testy nastavují pole `polozky`, `chybaSeznamu` a `chybaVytvoreni`.

**Výstup:** Třída odvozená z `HouseholdInvitesApi`; pole `vytvoreno` a `zruseno` zaznamenávají volání.

**Postup:** `seznam` vrátí kopii položek nebo vyhodí nastavenou chybu; `vytvor` přidá aktivní pozvánku se syntetickým kódem; `zrus` označí pozvánku jako zrušenou.

**Vedlejší účinky:** Mění seznamy v paměti.

**Chyby a meze:** Nastavená chyba se vyhodí.

**Volající a návaznosti:** Testy správy pozvánek.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-917da6f1b86abc44"></a>
### `_FalesneApi.new`

**ID:** `SYMBOL-917da6f1b86abc44` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:67–67`

```dart
_FalesneApi() : super(dio: Dio());
```

**Účel:** Konstruktor náhradního API pozvánek.

**Vstupy:** Žádné.

**Výstup:** Instance `_FalesneApi`.

**Postup:** Předá rodiči prázdného klienta Dio.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy správy pozvánek.

**Čas a souběh:** Synchronní.

<a id="symbol-d84977208ee482ba"></a>
### `_FalesneApi.seznam`

**ID:** `SYMBOL-d84977208ee482ba` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:77–81`

```dart
Future<List<PolozkaPozvanky>> seznam() async {
```

**Účel:** Vrátí seznam pozvánek.

**Vstupy:** Žádné.

**Výstup:** `Future<List<PolozkaPozvanky>>` (kopie).

**Postup:** Je-li nastavená `chybaSeznamu`, vyhodí ji; jinak vrátí kopii `polozky`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vyhodí nastavenou chybu.

**Volající a návaznosti:** Stránka `PozvankyDomacnostiPage`.

**Čas a souběh:** Asynchronní.

<a id="symbol-0edc44c8b499d5fc"></a>
### `_FalesneApi.vytvor`

**ID:** `SYMBOL-0edc44c8b499d5fc` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:84–105`

```dart
Future<NovaPozvanka> vytvor({String? poznamka}) async {
```

**Účel:** Vytvoří pozvánku.

**Vstupy:** Volitelná `poznamka`.

**Výstup:** `Future<NovaPozvanka>` se syntetickým kódem, odkazem aplikace a pevnou platností.

**Postup:** Je-li nastavená `chybaVytvoreni`, vyhodí ji. Jinak zaznamená poznámku, přidělí další id, přidá aktivní položku a vrátí novou pozvánku.

**Vedlejší účinky:** Mění seznamy v paměti.

**Chyby a meze:** Vyhodí nastavenou chybu.

**Volající a návaznosti:** Stránka `PozvankyDomacnostiPage`.

**Čas a souběh:** Asynchronní.

<a id="symbol-b95e4d0e99b3a955"></a>
### `_FalesneApi.zrus`

**ID:** `SYMBOL-b95e4d0e99b3a955` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:108–119`

```dart
Future<void> zrus(int id) async {
```

**Účel:** Zruší pozvánku.

**Vstupy:** `id` pozvánky.

**Výstup:** `Future<void>`.

**Postup:** Zaznamená id a nahradí položku zrušenou se stejnými údaji a pevným časem zrušení.

**Vedlejší účinky:** Mění seznamy v paměti.

**Chyby a meze:** Neexistující id vyhodí chybu indexu.

**Volající a návaznosti:** Stránka `PozvankyDomacnostiPage`.

**Čas a souběh:** Asynchronní.

<a id="symbol-b485d565e8fc849d"></a>
### `main`

**ID:** `SYMBOL-b485d565e8fc849d` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:122–538`

```dart
void main() {
```

**Účel:** Registrační kořen testů registrace s pozvánkou a pozvánek domácnosti (29. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 6 skupin; celkem 20 případů.

**Postup:** Načte české lokalizace; `tearDown` vrátí moduly serveru na neznámé a testovací konfiguraci serveru. Zaregistruje šest skupin. Úvodní komentář uvádí, že registrace předtím neměla odkaz pozvánky, chyby 403, 404 a 429 ukazovaly anglickou nebo obecnou větu, správa pozvánek neexistovala a na serveru jen s pozvánkami chyběl odkaz „Vytvořit účet“. Konstanty `_kod` a `_sPozvankami` jsou syntetický kód a moduly serveru s pozvánkami bez volné registrace.

**Vedlejší účinky:** Registrace; `tearDown` vrací moduly a konfiguraci serveru.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-207845ebd4237283"></a>
### `main.@group:1`

**ID:** `SYMBOL-207845ebd4237283` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:130–173`

```dart
group('1) chyby registrace (vzor ZK-8)', () {
```

**Účel:** Skupina vět chyb registrace.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Lokální funkce `t` volá `textChybyRegistrace` s českými lokalizacemi. Zaregistruje čtyři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ef998210d6893412"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-ef998210d6893412` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:134–140`

```dart
test('403 s kódem ⇒ „kód pozvánky neplatí"_2026_10_29', () {
```

**Účel:** Hlídá větu pro 403 s kódem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dá větu o neplatném kódu pozvánky, která odkazuje na správce serveru.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-596b2c270fc422c4"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-596b2c270fc422c4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:142–145`

```dart
test('403 / 404 bez kódu ⇒ „bez pozvánky to nejde"_2026_10_29', () {
```

**Účel:** Hlídá větu pro 403 a 404 bez kódu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dá větu, že bez pozvánky registrace nejde.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-fb8793e62a294a6b"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-fb8793e62a294a6b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:147–163`

```dart
test('422 slabé heslo / 429 limit ⇒ česky, ⛔ syrový výpis_2026_10_29', () {
```

**Účel:** Hlídá věty slabého hesla a limitu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Validační chyba hesla dá větu o slabém hesle, 429 větu o limitu; syrový výpis serveru se neukáže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0c84491daf4066fd"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-0c84491daf4066fd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:165–172`

```dart
test('starší server bez pozvánek ⇒ jako dřív (404 = nedostupná)_2026_10_29', () {
```

**Účel:** Hlídá chování na starším serveru bez pozvánek.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** 404 dá větu o nedostupné registraci a 403 převezme text serveru.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-4d5bb55b6d1743d8"></a>
### `main.@group:2`

**ID:** `SYMBOL-4d5bb55b6d1743d8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:175–236`

```dart
group('2) registrace s kódem pozvánky', () {
```

**Účel:** Skupina registrace s kódem pozvánky.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** `setUp` zaregistruje náhradu `AuthApi`, vyzvedne předvyplněný e-mail a nastaví moduly s pozvánkami; `tearDown` vyprázdní `GetIt`. Lokální funkce `vyplnitAOdeslat` vyplní e-mail a dvakrát heslo a klepne na „Vytvořit účet“. Zaregistruje dva widgetové testy.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění `GetIt` a moduly serveru.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7c0957e6f93a0f6c"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-7c0957e6f93a0f6c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:199–221`

```dart
testWidgets('kód z odkazu je předvyplněný a odejde na server_2026_10_29', (tester) async {
```

**Účel:** Hlídá předvyplněný kód z odkazu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Stránka ukáže pole kódu pozvánky s kódem; po odeslání se `register` zavolá jednou se syntetickým e-mailem, heslem a kódem.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-40fd203322033799"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-40fd203322033799` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:223–235`

```dart
testWidgets('403 ⇒ srozumitelná věta o pozvánce_2026_10_29', (tester) async {
```

**Účel:** Hlídá větu při odmítnutí pozvánky.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Chyba 403 ukáže větu o neplatném kódu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-65b5ab6be6f1f936"></a>
### `main.@group:3`

**ID:** `SYMBOL-65b5ab6be6f1f936` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:238–311`

```dart
group('3) odkaz glucobite://register', () {
```

**Účel:** Skupina odkazu aplikace pro registraci.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje dva testy a jeden widgetový test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a72587df1f362c28"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-a72587df1f362c28` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:239–249`

```dart
test('odkaz ⇒ cesta registrace s kódem a serverem_2026_10_29', () {
```

**Účel:** Hlídá převod odkazu na cestu registrace.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `cestaZOdkazuPozvanky` dá cestu `/register` s kódem pozvánky a adresou serveru v dotazu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6e537c912458c3c1"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-6e537c912458c3c1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:251–265`

```dart
test('jiné odkazy nechá routeru_2026_10_29', () {
```

**Účel:** Hlídá, že jiné odkazy nechá routeru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Odkaz obnovy hesla, vnitřní cesta i webový odkaz dají `null`; odkaz registrace bez parametrů dá `/register`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-522fb7f1e54bf678"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-522fb7f1e54bf678` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:267–310`

```dart
testWidgets('za běhu: odkaz otevře registraci s předvyplněným kódem' '_2026_10_29', (tester) async {
```

**Účel:** Hlídá otevření registrace odkazem za běhu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `PrichoziOdkazObserver` s routerem obslouží odkaz registrace: otevře `RegisterPage` s předvyplněným kódem a vrátí `true`; vnitřní cestu neobslouží.

**Vedlejší účinky:** Mění `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-5c2cbf273a798749"></a>
### `main.@group:4`

**ID:** `SYMBOL-5c2cbf273a798749` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:313–386`

```dart
group('4) server z odkazu — ⛔ automatická změna', () {
```

**Účel:** Skupina serveru z odkazu bez automatické změny.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** `setUp` zaregistruje náhradu `AuthApi` a nastaví testovací server; `tearDown` vyprázdní `GetIt`. Zaregistruje dva widgetové testy a jeden test.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění `GetIt` a konfiguraci.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-dac567dfce9ca1ba"></a>
### `main.@group:4.@testWidgets:1`

**ID:** `SYMBOL-dac567dfce9ca1ba` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:322–357`

```dart
testWidgets('jiný server ⇒ jen nabídka; přepne až po potvrzení_2026_10_29', (tester) async {
```

**Účel:** Hlídá, že jiný server z odkazu se jen nabídne.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Stránka ukáže nabídku jiného serveru a nic nezmění; „Zrušit“ nic nezmění; až potvrzení zavolá změnu serveru jednou s normalizovanou adresou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-878b574558e4048b"></a>
### `main.@group:4.@testWidgets:2`

**ID:** `SYMBOL-878b574558e4048b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:359–373`

```dart
testWidgets('přihlášená appka ⇒ ⛔ tlačítko přepnutí_2026_10_29', (tester) async {
```

**Účel:** Hlídá, že přihlášená aplikace tlačítko přepnutí nemá.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Při přihlášení chybí tlačítko přepnutí a stránka ukáže větu `vr1OdkazServerPrihlaseno`; změna serveru se nevolá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-8b6afb3bb9a11a9c"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-8b6afb3bb9a11a9c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:375–385`

```dart
test('neplatná adresa / stejný server_2026_10_29', () {
```

**Účel:** Hlídá nabídku pro neplatnou adresu a stejný server.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `nabidkaServeru` dá pro adresu jiného schématu `neplatna`, pro stejný server (jiná velikost písmen, lomítko) a pro chybějící údaje `zadna`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-95e93076930e36fa"></a>
### `main.@group:5`

**ID:** `SYMBOL-95e93076930e36fa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:388–474`

```dart
group('5) správce: vytvořit, ukázat jednou, zrušit', () {
```

**Účel:** Skupina správy pozvánek: vytvořit, ukázat jednou, zrušit.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje tři widgetové testy a jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-45ae98d635b94440"></a>
### `main.@group:5.@testWidgets:1`

**ID:** `SYMBOL-45ae98d635b94440` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:389–425`

```dart
testWidgets('vytvoří pozvánku, kód se ukáže jen jednou_2026_10_29', (tester) async {
```

**Účel:** Hlídá vytvoření pozvánky a jednorázové zobrazení kódu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdný seznam ukáže větu; po vytvoření s poznámkou se ukáže kód a sdílení předá text s kódem. Po zavření dialogu už kód nikde není a seznam ukáže poznámku a stav „Čeká na použití“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-fda8aa39da0485b6"></a>
### `main.@group:5.@testWidgets:2`

**ID:** `SYMBOL-fda8aa39da0485b6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:427–453`

```dart
testWidgets('zrušení jen po potvrzení_2026_10_29', (tester) async {
```

**Účel:** Hlídá zrušení pozvánky jen po potvrzení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** „Ponechat“ nic nezruší; potvrzení zruší pozvánku 7, seznam ukáže „Zrušená“ a tlačítko zrušení zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-13f3e2ac8b69c2f6"></a>
### `main.@group:5.@testWidgets:3`

**ID:** `SYMBOL-13f3e2ac8b69c2f6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:455–468`

```dart
testWidgets('403 ⇒ „Pozvánky vytváří jen správce serveru"; 409 ⇒ strop' '_2026_10_29', (tester) async {
```

**Účel:** Hlídá věty chyb správy pozvánek.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Chyba 403 seznamu ukáže větu, že pozvánky vytváří jen správce; chyba 409 vytvoření ukáže větu o stropu a text serveru se neukáže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-6e90327ee00ea927"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-6e90327ee00ea927` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:470–473`

```dart
test('kód ⛔ v toString (log)_2026_10_29', () {
```

**Účel:** Hlídá, že kód pozvánky není v textové podobě objektu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `NovaPozvanka.toString()` kód neobsahuje (ochrana logu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-b9f70e147b3c2b0a"></a>
### `main.@group:6`

**ID:** `SYMBOL-b9f70e147b3c2b0a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:476–537`

```dart
group('6) bez household_invites ⇒ UI skryté, ale řečeno proč (DK11)', () {
```

**Účel:** Skupina serveru bez pozvánek: skryté rozhraní s vysvětlením.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje dva widgetové testy a dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f7aefdce7c3b995c"></a>
### `main.@group:6.@testWidgets:1`

**ID:** `SYMBOL-f7aefdce7c3b995c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:477–486`

```dart
testWidgets('server bez pozvánek ⇒ položka pryč + věta_2026_10_29', (tester) async {
```

**Účel:** Hlídá skrytí položky na serveru bez pozvánek.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Položka pozvánek chybí a místo ní je věta, že server pozvánky neumí.

**Vedlejší účinky:** Mění moduly serveru.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-dc1b0633cdbc4338"></a>
### `main.@group:6.@testWidgets:2`

**ID:** `SYMBOL-dc1b0633cdbc4338` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:488–496`

```dart
testWidgets('správce na serveru s pozvánkami ⇒ položka_2026_10_29', (tester) async {
```

**Účel:** Hlídá položku pro správce na serveru s pozvánkami.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Položka „Pozvat člena domácnosti“ je vidět.

**Vedlejší účinky:** Mění moduly serveru.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-83225298e72575fa"></a>
### `main.@group:6.@test:1`

**ID:** `SYMBOL-83225298e72575fa` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:498–512`

```dart
test('stavy sekce Domácnost_2026_10_29', () {
```

**Účel:** Hlídá stavy sekce Domácnost.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `stavPozvanekUctu`: nespráva = `nejsteSpravce`, neznámá role = `dostupne` (odmítnutí přeloží stránka), neznámé moduly = `nezname`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-0133674009f2b43f"></a>
### `main.@group:6.@test:2`

**ID:** `SYMBOL-0133674009f2b43f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/auth/vv_r1_registrace_domacnost_2026_10_29_test.dart:514–536`

```dart
test('server jen s pozvánkami ⇒ odkaz „Vytvořit účet" na loginu' '_2026_10_29', () {
```

**Účel:** Hlídá odkaz „Vytvořit účet“ na serveru jen s pozvánkami.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ukazatRegistraci` je `true` při povolení v buildu a pozvánkách na serveru bez volné registrace; bez pozvánek nebo bez povolení v buildu `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:6`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart`

Soubor má 269 řádků (SHA-256 obsahu v LF `3aa39c8c3ee397f179f12982ab46fda982e0c056cc91e3318ba1c6c7bc04126e`). Přidal ho commit `fce204a8b` (5. 11. 2026). Vznikl spolu s nabídkou úklidu po smazání účtu. Definic: 14. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `fce204a8b` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-8e873818046ee270"></a>
### `_FalesneUlozeni`

**ID:** `SYMBOL-8e873818046ee270` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:37–48`

```dart
class _FalesneUlozeni implements UlozeniSouboruJson {
```

**Účel:** Náhradní uložení souboru JSON, které jen zaznamená bajty.

**Vstupy:** Žádné.

**Výstup:** Třída implementující `UlozeniSouboruJson`; pole `ulozene`.

**Postup:** Metoda `ulozit` přidá bajty do seznamu a vrátí vybraný soubor se zadaným jménem.

**Vedlejší účinky:** Mění seznam v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy dialogu po smazání účtu.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-410af92b8ad40ec8"></a>
### `_FalesneUlozeni.ulozit`

**ID:** `SYMBOL-410af92b8ad40ec8` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:41–47`

```dart
Future<VybranySoubor?> ulozit({
```

**Účel:** Zaznamená uložení kopie.

**Vstupy:** `nazev` a `bajty`.

**Výstup:** `Future<VybranySoubor?>` se stejným jménem a bajty.

**Postup:** Přidá bajty do `ulozene` a vrátí `VybranySoubor`.

**Vedlejší účinky:** Mění seznam v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dialog `nabidnoutUklidPoSmazaniUctu` (tlačítko „Uložit kopii“).

**Čas a souběh:** Asynchronní.

<a id="symbol-9be62590815099ff"></a>
### `main`

**ID:** `SYMBOL-9be62590815099ff` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:53–260`

```dart
void main() {
```

**Účel:** Registrační kořen testů nabídky úklidu po smazání účtu (5. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 7 případů.

**Postup:** Inicializuje testovací vazbu Flutteru. `setUp` otevře paměťovou databázi a dočasnou složku, `tearDown` databázi zavře a složku smaže. Lokální funkce `karantena` vloží jeden syntetický záznam do karantény, `syai` zapíše do složky čitelný a nečitelný soubor odložené fronty Syai a živou frontu, `vKarantene` spočítá řádky karantény a `existuje` ověří soubor. Zaregistruje tři skupiny. Úvodní komentář uvádí, že po smazání účtu v telefonu zůstává karanténa a odložená fronta Syai; aplikace nabídne uložení kopie a smaže je až po potvrzení, nikdy bez ptaní. Konstanty `_citelny` a `_necitelny` jsou jména souborů odložené fronty.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi a dočasnou složku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-dab56d6e3b12a0b5"></a>
### `main.@group:1`

**ID:** `SYMBOL-dab56d6e3b12a0b5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:115–130`

```dart
group('A — co zbylo', () {
```

**Účel:** Skupina zjištění, co po smazání účtu zbylo.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-e5d0933d56df0069"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-e5d0933d56df0069` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:116–119`

```dart
test('b2_zbytek_prazdny_2026_11_05', () async {
```

**Účel:** Hlídá prázdný zbytek.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez karantény a souborů vrátí `nactiZbytekPoSmazaniUctu` `nicNezbylo`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-47a5e847287cff9a"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-47a5e847287cff9a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:121–129`

```dart
test('b2_zbytek_karantena_a_syai_vcetne_necitelne_2026_11_05', () async {
```

**Účel:** Hlídá zbytek s karanténou a frontou Syai včetně nečitelného souboru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zbytek má jeden záznam v karanténě, čitelný soubor a nečitelný soubor odložené fronty; živá fronta se nepočítá.

**Vedlejší účinky:** Zapisuje do paměťové databáze a dočasné složky.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-3d92f0cdf53875d2"></a>
### `main.@group:2`

**ID:** `SYMBOL-3d92f0cdf53875d2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:133–244`

```dart
group('B — dialog', () {
```

**Účel:** Skupina dialogu `nabidnoutUklidPoSmazaniUctu`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Lokální funkce `otevri` zobrazí tlačítko, které dialog otevře a výsledek předá zpětnému volání. Zaregistruje čtyři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ed286d6e1542763e"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-ed286d6e1542763e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:165–170`

```dart
testWidgets('b2_nic_nezbylo_zadny_dialog_2026_11_05', (tester) async {
```

**Účel:** Hlídá, že bez zbytku se dialog neukáže.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dialog `po-smazani-zbytek` chybí a výsledek je `false`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-3f504dbd0ef788ce"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-3f504dbd0ef788ce` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:172–188`

```dart
testWidgets('b2_nechat_nic_nesmaze_2026_11_05', (tester) async {
```

**Účel:** Hlídá volbu „Nechat v telefonu“.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dialog se ukáže; po volbě „nechat“ je výsledek `false`, karanténa má dál jeden záznam a oba soubory zůstanou.

**Vedlejší účinky:** Zapisuje do paměťové databáze a dočasné složky.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-49252fac9aa852cd"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-49252fac9aa852cd` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:190–225`

```dart
testWidgets('b2_smazat_jen_po_potvrzeni_2026_11_05', (tester) async {
```

**Účel:** Hlídá smazání jen po potvrzení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** „Smazat“ ukáže potvrzení; „Zpět“ vrátí nabídku a nic nesmaže. „Smazat“ a potvrzení vrátí `true`, vyprázdní karanténu a smaže oba soubory odložené fronty; živá fronta Syai zůstane.

**Vedlejší účinky:** Mění paměťovou databázi a dočasnou složku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-11b6516b0a466f2c"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-11b6516b0a466f2c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:227–243`

```dart
testWidgets('b2_ulozit_kopii_nic_nesmaze_a_vrati_se_2026_11_05', (tester) async {
```

**Účel:** Hlídá, že „Uložit kopii“ nic nesmaže.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po uložení kopie zůstane karanténa i soubor a dialog dál čeká na volbu (výsledek `null`).

**Vedlejší účinky:** Zapisuje do paměťové databáze a dočasné složky.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-e9ca9e5eb2b37045"></a>
### `main.@group:3`

**ID:** `SYMBOL-e9ca9e5eb2b37045` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:247–259`

```dart
group('C — smazání účtu', () {
```

**Účel:** Skupina smazání účtu na stránce Moje data.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-be4878b8b378c0b3"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-be4878b8b378c0b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:248–258`

```dart
test('b2_my_data_nemaze_frontu_syai_bez_ptani_2026_11_05', () {
```

**Účel:** Hlídá, že smazání účtu nemaže odloženou frontu Syai bez ptaní.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `my_data_page.dart` nevolá `_smazZachranuSyai(` a nabídka `nabidnoutUklidPoSmazaniUctu(` je ve zdroji až za smazáním účtu na serveru.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-02d9ee366966147e"></a>
### `pumpni`

**ID:** `SYMBOL-02d9ee366966147e` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/b2_uklid_po_smazani_uctu_2026_11_05_test.dart:262–269`

```dart
Future<void> pumpni(WidgetTester tester) async {
```

**Účel:** Nechá doběhnout asynchronní práci dialogu a databáze.

**Vstupy:** `tester` (`WidgetTester`).

**Výstup:** `Future<void>`.

**Postup:** Osmkrát střídá skutečné krátké čekání v `runAsync` a `pump` s posunem času.

**Vedlejší účinky:** Posouvá čas testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Skupina testů dialogu.

**Čas a souběh:** Asynchronní; skutečné čekání v `runAsync`.

## Soubor `mobile/test/presentation/darovani/r6_text_server_disabled_2026_11_10_test.dart`

Soubor má 60 řádků (SHA-256 obsahu v LF `dd419a7313184e505db5fd54ccbe51f861264389eb452e6c9794f69291d1466d`). Přidal ho commit `cecc8cf35` (10. 11. 2026). Vznikl spolu se změnou textu důvodu vypnutého darování; mění se jen text. Definic: 3. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `cecc8cf35` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už přeskočené APK 1.45.0+59 (`b10ef3b3d`) a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-d803f30127880c2b"></a>
### `main`

**ID:** `SYMBOL-d803f30127880c2b` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/darovani/r6_text_server_disabled_2026_11_10_test.dart:25–60`

```dart
void main() {
```

**Účel:** Registrační kořen testů textu důvodu, proč je darování dat na serveru vypnuté (10. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 4 případy.

**Postup:** Připraví zakázaná slova a očekávaný výraz pro provozovatele serveru ve třech jazycích. Zaregistruje test v cyklu přes jazyky a jeden test. Úvodní komentář uvádí, že věta o čekání na právní posouzení po rozhodnutí majitele z 9. 11. 2026 neplatí; darování na daném serveru zapíná jeho provozovatel. Mění se jen text, logika ne.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1443c152f9c6ee24"></a>
### `main.@test:1`

**ID:** `SYMBOL-1443c152f9c6ee24` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/r6_text_server_disabled_2026_11_10_test.dart:38–46`

```dart
test('$j: arb mluví o provozovateli, ne o právním posouzení', () {
```

**Účel:** Hlídá text důvodu v souboru překladů daného jazyka.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro češtinu, angličtinu a slovenštinu (registrace v cyklu, tři případy) text `f9DuvodServerDisabled` v `lib/l10n/app_<jazyk>.arb` neobsahuje zakázaná slova o právním posouzení a obsahuje výraz pro provozovatele serveru.

**Vedlejší účinky:** Čtení souborů překladů jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5588aef28c305d0b"></a>
### `main.@test:2`

**ID:** `SYMBOL-5588aef28c305d0b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/darovani/r6_text_server_disabled_2026_11_10_test.dart:49–59`

```dart
test('vygenerované l10n = arb', () {
```

**Účel:** Hlídá, že vygenerované lokalizace odpovídají souborům překladů.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text `f9DuvodServerDisabled` z `AppLocalizationsCs`, `En` a `Sk` je stejný jako v příslušném souboru `.arb` (cyklus uvnitř testu).

**Vedlejší účinky:** Čtení souborů překladů jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart`

Soubor má 211 řádků (SHA-256 obsahu v LF `a1df3b976c3177c9d8c75536685c5af40254696d39ea791f49caa6b02d2ec98a`). Přidal ho commit `b683d6aff` (31. 10. 2026). Vznikl spolu s dorovnáním poslední hodnoty Přehledu po doběhnutí synchronizace. Importuje sdílené pomocníky `test/helpers/mock_sync_service.dart` a `test/helpers/mock_user_settings_service.dart`. Definic: 10. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `b683d6aff` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-319292072027a36f"></a>
### `MockProfileRepository`

**ID:** `SYMBOL-319292072027a36f` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:34–34`

```dart
class MockProfileRepository extends Mock implements ProfileRepository {}
```

**Účel:** Náhrada `ProfileRepository` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a `vytvorBloc` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-94f3e3e45cb89e4e"></a>
### `MockMealEventRepository`

**ID:** `SYMBOL-94f3e3e45cb89e4e` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:36–36`

```dart
class MockMealEventRepository extends Mock implements MealEventRepository {}
```

**Účel:** Náhrada `MealEventRepository` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a `vytvorBloc` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-31ab1971ab820ec5"></a>
### `MockConnectivityService`

**ID:** `SYMBOL-31ab1971ab820ec5` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:38–38`

```dart
class MockConnectivityService extends Mock implements ConnectivityService {}
```

**Účel:** Náhrada `ConnectivityService` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a `vytvorBloc` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-55eba2a2662c99f1"></a>
### `MockGlucoseReadingDao`

**ID:** `SYMBOL-55eba2a2662c99f1` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:40–40`

```dart
class MockGlucoseReadingDao extends Mock implements GlucoseReadingDao {}
```

**Účel:** Náhrada `GlucoseReadingDao` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a `vytvorBloc` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-8a6599ace4d4c1fe"></a>
### `MockInsulinDoseDao`

**ID:** `SYMBOL-8a6599ace4d4c1fe` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:42–42`

```dart
class MockInsulinDoseDao extends Mock implements InsulinDoseDao {}
```

**Účel:** Náhrada `InsulinDoseDao` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` a `vytvorBloc` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-e4f6849e190b9310"></a>
### `_offlineDio`

**ID:** `SYMBOL-e4f6849e190b9310` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:44–56`

```dart
Dio _offlineDio() => Dio() ..interceptors.add(InterceptorsWrapper(onRequest: (o, handler) => handler.reject(DioException.badResponse(statusCode: 404,
```

**Účel:** Vytvoří klienta Dio bez sítě.

**Vstupy:** Žádné.

**Výstup:** `Dio`, který každý požadavek odmítne odpovědí 404.

**Postup:** Přidá interceptor, který požadavek odmítne chybou `badResponse` s kódem 404.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Každý požadavek skončí chybou.

**Volající a návaznosti:** `vytvorBloc` (služba LibreLinkUp a Dio Přehledu).

**Čas a souběh:** Synchronní.

<a id="symbol-3764ac6f09f8fdc2"></a>
### `_radek`

**ID:** `SYMBOL-3764ac6f09f8fdc2` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:59–72`

```dart
GlucoseReadingRow _radek(double hodnota, DateTime cas, {String zdroj = 'libre3'}) =>
```

**Účel:** Sestaví syntetický řádek glykémie.

**Vstupy:** Hodnota, čas a volitelný zdroj (výchozí Libre 3).

**Výstup:** `GlucoseReadingRow` se stavem `synced`.

**Postup:** Id a UUID odvodí ze zdroje a času; uživatel 1, bez kalibrace a smazání.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy tohoto souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-4aee9967c0e92e87"></a>
### `main`

**ID:** `SYMBOL-4aee9967c0e92e87` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:74–211`

```dart
void main() {
```

**Účel:** Registrační kořen testů poslední hodnoty na Přehledu po první synchronizaci (31. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Inicializuje testovací vazbu Flutteru. `setUp` připraví náhrady DAO, repozitářů, připojení a synchronizace s ovladatelným proudem `syncing`; okno grafu a okno výběru zdroje jsou prázdné. `tearDown` proud zavře a počká na zprávy platformy. Lokální funkce `vytvorBloc` sestaví `DashboardBloc` s klienty bez sítě. Zaregistruje dva testy. Úvodní komentář uvádí, že Přehled po přihlášení ukazoval hodnotu starou mnoho dní, protože záložní poslední hodnotu četl jen jednou na začátku synchronizace; jde jen o zobrazení Přehledu, alarmy ani výpočet dávky se netestují.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťové předvolby a proud synchronizace.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4d9352038485c511"></a>
### `main.@test:1`

**ID:** `SYMBOL-4d9352038485c511` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:137–178`

```dart
test('po doběhnutí prvního syncu Přehled ukáže nejnovější hodnotu z telefonu, ' 'ne nejstarší kus stažený před ním _2026_10_31', () async {
```

**Účel:** Hlídá, že po doběhnutí první synchronizace Přehled ukáže nejnovější hodnotu z telefonu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na začátku vrací DAO nejstarší syntetickou hodnotu a Přehled ji ukáže. Po synchronizaci (proud `true` a `false`) vrací DAO novější hodnotu mimo okno grafu; Přehled ji převezme včetně zdroje a označí data jako zastaralá.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test s časovými limity čekání na stav.

<a id="symbol-a0dde5e6b1ce58c9"></a>
### `main.@test:2`

**ID:** `SYMBOL-a0dde5e6b1ce58c9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/dashboard/prehled_posledni_hodnota_po_syncu_2026_10_31_test.dart:180–210`

```dart
test('starší řádek po syncu zobrazenou novější hodnotu NEPŘEPÍŠE _2026_10_31', () async {
```

**Účel:** Hlídá, že starší řádek po synchronizaci nepřepíše novější zobrazenou hodnotu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po synchronizaci vrací DAO starší řádek; Přehled dál ukazuje novější hodnotu z doby před synchronizací.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test s časovými limity a krátkým čekáním.

## Soubor `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart`

Soubor má 137 řádků (SHA-256 obsahu v LF `276e0f62870a9b08b56e3d3aedfc18a3399be4521a17029a9fe81ea0d9df5587`). Přidal ho commit `09ea583a6` (10. 11. 2026). Vznikl spolu s odhadem dosahu odkazu na report a upozorněním na obrazovce Export. Adresy v testu jsou syntetické (vyhrazená doména a rozsahy pro dokumentaci). Definic: 15. Testy celkem: 36 případů.

**Platnost:** Testový kód repozitáře od `09ea583a6` (10. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už přeskočené APK 1.45.0+59 (`b10ef3b3d`) a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-e3953117cf517d6c"></a>
### `_app`

**ID:** `SYMBOL-e3953117cf517d6c` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:19–24`

```dart
Widget _app(Widget child, {Locale locale = const Locale('cs')}) => MaterialApp(locale: locale, localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: Scaffold(body: child));
```

**Účel:** Obalí widget do `MaterialApp` se zvoleným jazykem.

**Vstupy:** `child` a volitelný `locale` (výchozí čeština).

**Výstup:** `MaterialApp` s lokalizacemi a `Scaffold`.

**Postup:** Sestaví `MaterialApp` se zadaným jazykem, delegáty a podporovanými jazyky aplikace.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy upozornění.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-80159cbc29e93f77"></a>
### `main`

**ID:** `SYMBOL-80159cbc29e93f77` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:26–137`

```dart
void main() {
```

**Účel:** Registrační kořen testů upozornění na dosah odkazu na report pro lékaře (10. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 36 případů.

**Postup:** Zaregistruje tři skupiny. Úvodní komentář uvádí podnět majitele: odkaz na report na serveru dostupném jen v soukromé síti lékař neotevře; aplikace má upozornit a nabídnout postup uložení PDF přes tisk prohlížeče, u veřejné adresy nic.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f70f0f5610a1d44c"></a>
### `main.@group:1`

**ID:** `SYMBOL-f70f0f5610a1d44c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:27–65`

```dart
group('odhadDosahuOdkazuReportu — čistá funkce', () {
```

**Účel:** Skupina čisté funkce `odhadDosahuOdkazuReportu`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 27 případů.

**Postup:** Mapa syntetických adres (veřejná doména a adresy z rozsahů pro dokumentaci, adresy sítě Tailscale, doména `ts.net`, domácí a místní síť, chybějící adresa) s očekávaným dosahem. Zaregistruje test v cyklu přes mapu a jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d46e08dd850e5dab"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-d46e08dd850e5dab` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:58–60`

```dart
test('„$url“ ⇒ $ocekavany', () {
```

**Účel:** Hlídá odhad dosahu pro jednu adresu z mapy.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Registrace v cyklu přes 26 položek mapy: `odhadDosahuOdkazuReportu` vrátí pro adresu očekávanou hodnotu (`verejny`, `tailnetIp`, `tsNet`, `domaciSit`, `bezAdresy`).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-6eff76582d94d6ed"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-6eff76582d94d6ed` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:62–64`

```dart
test('null ⇒ bezAdresy', () {
```

**Účel:** Hlídá chybějící adresu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `null` dá `bezAdresy`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8b1597f105acbd44"></a>
### `main.@group:2`

**ID:** `SYMBOL-8b1597f105acbd44` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:67–119`

```dart
group('UpozorneniDosahuReportu', () {
```

**Účel:** Skupina widgetu `UpozorneniDosahuReportu`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 6 případů.

**Postup:** Zaregistruje čtyři widgetové testy a widgetový test v cyklu přes dva jazyky.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-13144725f2ba0a48"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-13144725f2ba0a48` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:68–74`

```dart
testWidgets('veřejná adresa ⇒ žádné upozornění', (tester) async {
```

**Účel:** Hlídá, že veřejná adresa upozornění nemá.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění `export_report_dosah_upozorneni` chybí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-cde1f8656c22c0dc"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-cde1f8656c22c0dc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:76–86`

```dart
testWidgets('Tailscale IP ⇒ upozornění + kroky PDF přes prohlížeč', (tester) async {
```

**Účel:** Hlídá upozornění u adresy sítě Tailscale.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění se ukáže s větou, že se k reportu lékař nejspíš nedostane, se zmínkou o síti Tailscale a s postupem „Uložit jako PDF“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-56bcea19d295b402"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-56bcea19d295b402` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:88–94`

```dart
testWidgets('*.ts.net ⇒ zmíní Funnel (pravdivě: veřejné jen s Funnel)', (tester) async {
```

**Účel:** Hlídá zmínku o Funnel u domény `ts.net`.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Upozornění zmíní Funnel (veřejné jen s ním).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-0440a9da23b8aa2c"></a>
### `main.@group:2.@testWidgets:4`

**ID:** `SYMBOL-0440a9da23b8aa2c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:96–106`

```dart
testWidgets('domácí síť a chybějící adresa mají vlastní důvod', (tester) async {
```

**Účel:** Hlídá vlastní důvod pro domácí síť a chybějící adresu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Adresa domácí sítě ukáže důvod o domácí nebo místní síti; relativní cesta bez serveru ukáže důvod o chybějící veřejné adrese.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-a87f2fe5bc312ecf"></a>
### `main.@group:2.@testWidgets:5`

**ID:** `SYMBOL-a87f2fe5bc312ecf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:109–117`

```dart
testWidgets('$jazyk: přeloženo (ne česky)', (tester) async {
```

**Účel:** Hlídá překlad upozornění.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro angličtinu a slovenštinu (registrace v cyklu, dva případy) se česká věta neukáže a text zmíní PDF.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-10f7e2e2a1ff85c5"></a>
### `main.@group:3`

**ID:** `SYMBOL-10f7e2e2a1ff85c5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:121–136`

```dart
group('Obrazovka Export', () {
```

**Účel:** Skupina obrazovky Export (zdrojový text).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Přečte `export_page.dart` jako text. Zaregistruje tři testy.

**Vedlejší účinky:** Čtení souboru aplikace jako textu při registraci.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-74d2e97eb55ef707"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-74d2e97eb55ef707` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:124–127`

```dart
test('list „Report vygenerován“ ukazuje upozornění s odkazem ze serveru', () {
```

**Účel:** Hlídá zapojení upozornění na listu „Report vygenerován“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj obsahuje `UpozorneniDosahuReportu(reportUrl: reportUrl)`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-45b1402efd623121"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-45b1402efd623121` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:128–132`

```dart
test('⛔ vlastní PDF se nenabízí (server PDF nedělá, BUG-020 / U14 F5)', () {
```

**Účel:** Hlídá, že se nenabízí vlastní PDF.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj neotevírá `pdfUrl` přes `launchUrl` (server PDF nevytváří, odkaz vede na návod).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7543809e157f8ac9"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-7543809e157f8ac9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/export/n_dosah_odkazu_reportu_2026_11_10_test.dart:133–135`

```dart
test('upozornění nic neblokuje — „Sdílet odkaz“ zůstává', () {
```

**Účel:** Hlídá, že upozornění nic neblokuje.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Zdroj dál obsahuje tlačítko „Sdílet odkaz“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/hypo_seznam_pod_prstem_2026_11_03_test.dart`

Soubor má 149 řádků (SHA-256 obsahu v LF `98a3c70d6e9a22ca26d558415a832404745386be7adc5136b478813f65ae8707`). Přidal ho commit `5b19dbe70` (3. 11. 2026). Vznikl spolu s pojistkou, že obnovení katalogu nevymění seznam léčby hypa pod prstem. Importuje sdíleného pomocníka `test/helpers/mock_sync_service.dart`. Definic: 7. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `5b19dbe70` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-f02e4ac0fdee3511"></a>
### `_MockConnectivity`

**ID:** `SYMBOL-f02e4ac0fdee3511` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/hypo_seznam_pod_prstem_2026_11_03_test.dart:36–36`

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

<a id="symbol-27e7f76b7fbf17b4"></a>
### `_MockRescueApi`

**ID:** `SYMBOL-27e7f76b7fbf17b4` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/hypo_seznam_pod_prstem_2026_11_03_test.dart:38–38`

```dart
class _MockRescueApi extends Mock implements RescueItemsApiClient {}
```

**Účel:** Náhrada `RescueItemsApiClient` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-6f4e1b43b9813234"></a>
### `_lokalizovane`

**ID:** `SYMBOL-6f4e1b43b9813234` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/hypo_seznam_pod_prstem_2026_11_03_test.dart:40–45`

```dart
Widget _lokalizovane(Widget home) => MaterialApp(locale: const Locale('cs'), localizationsDelegates: AppLocalizations.localizationsDelegates, supportedLocales: AppLocalizations.supportedLocales, home: home);
```

**Účel:** Obalí stránku do `MaterialApp` pro widgetový test.

**Vstupy:** Widget k zobrazení.

**Výstup:** `Widget` (`MaterialApp` s lokalizacemi aplikace).

**Postup:** Sestaví `MaterialApp` s lokalizačními delegáty a podporovanými jazyky aplikace a se zadaným obsahem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `otevri` v `main`.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-efeccf528c5e7f2d"></a>
### `_Odpoved`

**ID:** `SYMBOL-efeccf528c5e7f2d` · **Druh:** alias typu · **Zdroj:** `mobile/test/presentation/hypo_seznam_pod_prstem_2026_11_03_test.dart:47–50`

```dart
typedef _Odpoved = ({
```

**Účel:** Alias typu odpovědi katalogu léčby hypa.

**Vstupy:** Žádné.

**Výstup:** Záznam s poli `items` a `suggestions` (seznamy map).

**Postup:** `typedef` záznamu Dartu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `_katalog` a `Completer` v `main`.

**Čas a souběh:** Typ bez běhu.

<a id="symbol-1583262d44ab9f7f"></a>
### `main`

**ID:** `SYMBOL-1583262d44ab9f7f` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/hypo_seznam_pod_prstem_2026_11_03_test.dart:66–149`

```dart
void main() {
```

**Účel:** Registrační kořen testů, že seznam léčby hypa se nevymění pod prstem (3. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Inicializuje testovací vazbu Flutteru. `setUp` připraví paměťovou databázi, náhradní API katalogu s odpovědí čekající na `Completer`, offline připojení a služby v `GetIt`; `tearDown` je uklidí. Lokální funkce `otevri` zobrazí `RescueDialog` s výchozí položkou, `dorovnej` střídá skutečné čekání a posun času. Zaregistruje dva widgetové testy. Úvodní komentář uvádí, že obnovení katalogu, které dorazilo mezi přiložením a puštěním prstu, vyměnilo vybranou položku a uložily by se kusy jiné položky. Konstanta `_katalog` je syntetická odpověď serveru.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění `GetIt`, předvolby a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-f7fc71f95fe62d3d"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-f7fc71f95fe62d3d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/hypo_seznam_pod_prstem_2026_11_03_test.dart:121–139`

```dart
testWidgets('prst_na_tlacitku_seznam_se_nevymeni_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že s prstem na tlačítku se seznam nevymění.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prst je přiložený na tlačítku počtu; obnovení katalogu dorazí právě teď. Výchozí položka zůstane a položka ze serveru se neukáže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-ee305b46afe7351a"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-ee305b46afe7351a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/hypo_seznam_pod_prstem_2026_11_03_test.dart:141–148`

```dart
testWidgets('bez_dotyku_se_dialog_prekresli_jako_driv_2026_11_03', (tester) async {
```

**Účel:** Hlídá, že bez dotyku se dialog překreslí jako dřív.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po obnovení katalogu se ukáže položka ze serveru a výchozí zmizí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart`

Soubor má 225 řádků (SHA-256 obsahu v LF `85cd988dbb351b81cad0463e9efb58f47862a6b77cc0ee464fcb934a71bfb8fa`). Přidal ho commit `c58c7884d` (27. 10. 2026), další 2 commity ho měnily do `add1c72e5` (29. 10. 2026). Vznikl spolu s řádkem zdroje glykémie a upozorněním na dávky v karanténě; další dva commity upravily očekávaný počet zapojení upozornění na kartě. Definic: 11. Testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře od `c58c7884d` (27. 10. 2026), naposledy změněný v `add1c72e5` (29. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-7bc54a00424aaedc"></a>
### `main`

**ID:** `SYMBOL-7bc54a00424aaedc` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:19–225`

```dart
void main() {
```

**Účel:** Registrační kořen testů zobrazení zdroje glykémie a dávek v karanténě na kartě dávky (27. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny a 1 test; celkem 8 případů.

**Postup:** Lokální funkce `obal` obalí widget do `MaterialApp` s lokalizacemi. Zaregistruje dvě skupiny a jeden test. Úvodní komentář uvádí, že jde jen o zobrazení: řádek se skutečným zdrojem glykémie a upozornění, že dávky v karanténě z posledních hodin IOB nového účtu neobsahuje.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-d47a6bce80b41f8e"></a>
### `main.@group:1`

**ID:** `SYMBOL-d47a6bce80b41f8e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:27–146`

```dart
group('zdroj glykémie na kartě dávky', () {
```

**Účel:** Skupina zdroje glykémie na kartě dávky.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** Zaregistruje dva testy a dva widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3f0f350564312fcc"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-3f0f350564312fcc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:28–50`

```dart
test('karta_zdroj_glykemie_z_registru_2026_10_27', () {
```

**Účel:** Hlídá druh zdroje podle registru CGM.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Každá hodnota zdroje z `CgmSourceRegistry.catalog` dá `senzor` (cyklus uvnitř testu); ruční měření `glukometr`, neznámý kód `neznamy`, chybějící zdroj `nevime`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-8e12a1c60c4be240"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-8e12a1c60c4be240` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:52–80`

```dart
test('karta_zdroj_vyber_radku_podle_casu_2026_10_27', () {
```

**Účel:** Hlídá výběr řádku zdroje podle času měření.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `vyberZdrojGlykemieKarty`: jediný řádek převezme; u glukometru jen ruční měření, u CGM bez ručních a kalibrací; dva různé senzory ve stejném čase ani prázdný seznam nedají nic (nehádá se).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d4d6aa660fed1515"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-d4d6aa660fed1515` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:82–111`

```dart
testWidgets('karta_zdroj_texty_2026_10_27', (tester) async {
```

**Účel:** Hlídá texty řádku zdroje.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ZdrojGlykemieDavkyRadek` ukáže „Zdroj glykémie:“ s Libre, Dexcom, Syai, ručním měřením, neznámým zdrojem s kódem a pro chybějící zdroj větu „nevíme“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-16ef429601cde20c"></a>
### `main.@group:1.@testWidgets:2`

**ID:** `SYMBOL-16ef429601cde20c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:113–145`

```dart
testWidgets('karta_zdroj_dohleda_v_db_a_chyba_je_nevime_2026_10_27', (tester) async {
```

**Účel:** Hlídá dohledání zdroje v databázi a chybu čtení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ZdrojGlykemieKartyDavky` předá čas měření načítací funkci a ukáže nalezený zdroj; chyba čtení ukáže „nevíme“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-578ef03db6bc7a11"></a>
### `main.@group:2`

**ID:** `SYMBOL-578ef03db6bc7a11` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:148–190`

```dart
group('O-6 dávky v karanténě', () {
```

**Účel:** Skupina dávek v karanténě.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje jeden test a dva widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-382f17f90ef9d041"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-382f17f90ef9d041` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:149–154`

```dart
test('karantena_stav_podle_poctu_2026_10_27', () {
```

**Účel:** Hlídá stav podle počtu dávek.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `stavKaranteneDavek`: `null` a nula = `nic`, kladný počet = `davky`, záporný = `nevime`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-db75af1aa58b42c3"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-db75af1aa58b42c3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:156–176`

```dart
testWidgets('karantena_davka_mladsi_6h_varovani_na_karte_davky_2026_10_27', (tester) async {
```

**Účel:** Hlídá upozornění na dávky v karanténě na kartě.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S počtem dva se ukáže upozornění s počtem a větou, že IOB dávky neobsahuje; s nulou se neukáže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-67165c4e655dddac"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-67165c4e655dddac` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:178–189`

```dart
testWidgets('karantena_nevime_dk11_2026_10_27', (tester) async {
```

**Účel:** Hlídá větu „nevíme“.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Záporný počet i chyba čtení ukážou větu „Nevíme, zda…“ (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-d7c4f46d7317c2a6"></a>
### `main.@test:1`

**ID:** `SYMBOL-d7c4f46d7317c2a6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/karta_davky_zdroj_a_karantena_2026_10_27_test.dart:192–224`

```dart
test('karta_zapojeni_jen_zobrazeni_vysledek_stejny_2026_10_27', () {
```

**Účel:** Hlídá zapojení na kartě jen jako zobrazení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `meal_insight_card.dart` obsahuje řádek zdroje dvakrát a upozornění na karanténu sedmkrát (počet podle komentářů v testu). Soubor upozornění neimportuje nic z výpočtu dávky a volá `pocetDavekVKaranteneMladsich(kIobWarningWindow)`; Přehled obsahuje pruh karantény.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/korekce_zdroj_a_karantena_2026_10_27_test.dart`

Soubor má 166 řádků (SHA-256 obsahu v LF `6a70dc7f6e45d2889331bee95aa23640f4cf6699ec433caf34518ec5f82f8802`). Přidal ho commit `7610dcdb3` (27. 10. 2026) a naposledy ho změnil `47fd70c06` (28. 10. 2026). Vznikl spolu s řádkem zdroje glykémie a upozorněním na karanténu na stránce Korekce; druhý commit přešel na desetinnou čárku v očekávané dávce. Definic: 4. Testy celkem: 1 případ.

**Platnost:** Testový kód repozitáře od `7610dcdb3` (27. 10. 2026), naposledy změněný v `47fd70c06` (28. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-36db67ca535de17f"></a>
### `_MockBolusApi`

**ID:** `SYMBOL-36db67ca535de17f` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/korekce_zdroj_a_karantena_2026_10_27_test.dart:28–28`

```dart
class _MockBolusApi extends Mock implements BolusCalculatorApiClient {}
```

**Účel:** Náhrada `BolusCalculatorApiClient` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` v `main`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-2b90e5ecccfbe25a"></a>
### `_json`

**ID:** `SYMBOL-2b90e5ecccfbe25a` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/korekce_zdroj_a_karantena_2026_10_27_test.dart:31–75`

```dart
Map<String, dynamic> _json() {
```

**Účel:** Sestaví syntetickou odpověď korekce ve tvaru serveru.

**Vstupy:** Žádné.

**Výstup:** Mapa odpovědi korekce bez stropů s platností od aktuálního času.

**Postup:** Vrátí pevnou mapu polí odpovědi (návrh, rozpad, omezení dávky, varování, krok pera); časy podle `DateTime.now()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `setUp` v `main` (odpověď náhradního API).

**Čas a souběh:** Synchronní.

<a id="symbol-2716c1f7d43b6374"></a>
### `main`

**ID:** `SYMBOL-2716c1f7d43b6374` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/korekce_zdroj_a_karantena_2026_10_27_test.dart:77–166`

```dart
void main() {
```

**Účel:** Registrační kořen testu zobrazení zdroje glykémie a dávek v karanténě na stránce Korekce (27. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Inicializuje testovací vazbu Flutteru. `setUp` připraví paměťovou databázi, náhradní API korekce se syntetickou odpovědí, služby v `GetIt` a vloží jeden syntetický řádek glykémie ze zdroje Dexcom; `tearDown` je uklidí. Zaregistruje jeden widgetový test. Úvodní komentář uvádí, že jde jen o zobrazení stejné jako na kartě k jídlu.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění `GetIt`, předvolby a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-ca465739ed20ba38"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-ca465739ed20ba38` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/korekce_zdroj_a_karantena_2026_10_27_test.dart:126–165`

```dart
testWidgets('korekce_ukaze_zdroj_glykemie_a_varovani_karanteny_davka_beze_zmeny' '_2026_10_27', (tester) async {
```

**Účel:** Hlídá řádek zdroje a upozornění na karanténu na stránce Korekce beze změny dávky.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `KorekceObsah` s načteným `BolusCalculatorCubit` ukáže „Zdroj glykémie: Dexcom“ a obsahuje widget upozornění na karanténu, který se bez dávek v karanténě nevykreslí. Zobrazená dávka i upravená dávka v cubitu odpovídají odpovědi serveru (s desetinnou čárkou); test výpočet nehodnotí.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart`

Soubor má 215 řádků (SHA-256 obsahu v LF `cc61f83d727550d58e2bfc254740158eca41d694146f6cc8b45554c382cf965e`). Přidal ho commit `d05df2652` (10. 11. 2026), `02b7e33af` (10. 11. 2026) ho změnil a naposledy ho 19. 11. 2026 změnil `2de86dc6b`, který v testovacích řádcích logu nahradil vymyšlený token jiným vymyšleným zástupným textem (bez změny aplikace). Vznikl spolu s funkcí „Nahlásit problém“. Konstanty `_server`, `_zleRadky` a `_zakazane` jsou syntetická adresa a vymyšlené řádky logu; test obsahuje i kontakt projektu, který tato stránka neopisuje. Definic: 13. Testy celkem: 23 případů.

**Platnost:** Testový kód repozitáře od `d05df2652` (10. 11. 2026), naposledy změněný v `02b7e33af` (10. 11. 2026); testy nejsou součástí APK. Commit `02b7e33af` v testu jen nahradil vymyšlenou doménu (bez změny aplikace); hlídané chování je z `d05df2652` (10. 11. 2026). Hlídané chování obsahuje už přeskočené APK 1.45.0+59 (`b10ef3b3d`) a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-2400fa56c8eca980"></a>
### `_vstup`

**ID:** `SYMBOL-2400fa56c8eca980` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:69–77`

```dart
HlaseniProblemuVstup _vstup() => const HlaseniProblemuVstup(verzeAplikace: '1.45.0+59', sestaveni: 'release', vyrobce: 'samsung', model: 'SM-A356B', android: 'Android 14 (SDK 34)',
```

**Účel:** Sestaví vstup hlášení problému se syntetickými údaji.

**Vstupy:** Žádné.

**Výstup:** `HlaseniProblemuVstup` s verzí aplikace, sestavením, telefonem, Androidem, syntetickými řádky logu a adresou serveru.

**Postup:** Vrátí konstantní vstup; řádky logu `_zleRadky` obsahují vymyšlené citlivé údaje, které se do hlášení dostat nesmějí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy obsahu balíčku a obrazovky.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-4dbec1cc8a180a0c"></a>
### `main`

**ID:** `SYMBOL-4dbec1cc8a180a0c` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:79–215`

```dart
void main() {
```

**Účel:** Registrační kořen testů funkce „Nahlásit problém“ (10. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny a 2 testy; celkem 23 případů.

**Postup:** Vytvoří české lokalizace. Zaregistruje dvě skupiny a dva testy. Úvodní komentář uvádí hlídané body: balíček z podvržených řádků logu neobsahuje glykémii, dávku, jídlo, jméno, e-mail, token, adresu serveru ani IP; obsahuje verzi, telefon, Android a anonymizovanou chybu; obrazovka ukáže náhled a odeslat jde až po zaškrtnutí; žádné automatické spojení; vstup v Nastavení. Konstanty `_zleRadky` a `_zakazane` jsou syntetické řádky logu a jejich zakázané části.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7eb3c296e00cf1ca"></a>
### `main.@group:1`

**ID:** `SYMBOL-7eb3c296e00cf1ca` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:82–111`

```dart
group('A+B. obsah balíčku', () {
```

**Účel:** Skupina obsahu balíčku hlášení.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 18 případů.

**Postup:** Sestaví hlášení z `_vstup` s pevným časem. Zaregistruje test v cyklu přes zakázané části a tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-58ce8a2730e7ea77"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-58ce8a2730e7ea77` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:87–89`

```dart
test('⛔ neobsahuje „$z"', () {
```

**Účel:** Hlídá, že hlášení neobsahuje danou zakázanou část.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Registrace v cyklu přes 15 zakázaných částí (`_zakazane`): text hlášení ji neobsahuje.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-9f37a8e8e7dc44ff"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-9f37a8e8e7dc44ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:92–99`

```dart
test('obsahuje verzi appky, telefon, Android a anonymizovanou chybu', () {
```

**Účel:** Hlídá povinný obsah hlášení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Hlášení obsahuje verzi aplikace, telefon, Android, anonymizovanou chybu a zástupné značky `<server>` a `<ip>`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-247b6f99f0a3135c"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-247b6f99f0a3135c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:101–103`

```dart
test('řádky bez chyby se nepřidávají', () {
```

**Účel:** Hlídá, že řádky bez chyby se nepřidávají.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádek bez chyby v hlášení není.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3c4486e0ae6919be"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-3c4486e0ae6919be` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:105–110`

```dart
test('strop počtu chyb', () {
```

**Účel:** Hlídá strop počtu chyb.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze 200 chybových řádků vrátí `chybyProHlaseni` jen `kHlaseniMaxChyb` a poslední je nejnovější.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-7ab68d84ee983b13"></a>
### `main.@group:2`

**ID:** `SYMBOL-7ab68d84ee983b13` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:113–188`

```dart
group('C. obrazovka', () {
```

**Účel:** Skupina obrazovky `NahlasitProblemPage`.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Lokální funkce `pump` zobrazí stránku s náhradním sestavením, otevřením e-mailu a sdílením, které zaznamenají volání. Zaregistruje tři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9e8d48c3a3735069"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-9e8d48c3a3735069` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:141–151`

```dart
testWidgets('náhled ukáže obsah, bez zaškrtnutí nejde odeslat', (t) async {
```

**Účel:** Hlídá náhled a zákaz odeslání bez zaškrtnutí.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Náhled ukáže obsah; tlačítko e-mailu je vypnuté a klepnutí nic neotevře.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-4e7577f1fee29329"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-4e7577f1fee29329` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:153–174`

```dart
testWidgets('po zaškrtnutí e-mail na kontakt projektu s obsahem náhledu', (t) async {
```

**Účel:** Hlídá e-mail po zaškrtnutí.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po zaškrtnutí „prohlédl(a) jsem“ otevře jeden odkaz `mailto` na jediný kontakt projektu (`kKontaktProjektu`); tělo obsahuje verzi a úvodní větu a žádnou zakázanou část.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-70b6de24c801f313"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-70b6de24c801f313` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:176–187`

```dart
testWidgets('sdílení nese stejný obsah', (t) async {
```

**Účel:** Hlídá, že sdílení nese stejný obsah.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po zaškrtnutí sdílení předá jeden text s údajem o telefonu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-e0ea06a1c49611bf"></a>
### `main.@test:1`

**ID:** `SYMBOL-e0ea06a1c49611bf` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:190–205`

```dart
test('D. ⛔ žádné automatické spojení (Dio / http / ApiClient)', () {
```

**Účel:** Hlídá, že hlášení samo nic neodesílá.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Služba `hlaseni_problemu.dart` ani stránka neobsahují `package:dio`, `package:http`, `ApiClient` ani `HttpClient` (cyklus uvnitř testu).

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e319b96a618640e0"></a>
### `main.@test:2`

**ID:** `SYMBOL-e319b96a618640e0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/p6_nahlasit_problem_2026_11_10_test.dart:207–214`

```dart
test('E. vstup v Nastavení › Podpora + route', () {
```

**Účel:** Hlídá vstup v Nastavení a cestu routeru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `settings_page.dart` přechází na `/nahlasit-problem` s titulkem `p6Titulek` a `app_router.dart` má tuto cestu.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart`

Soubor má 198 řádků (SHA-256 obsahu v LF `babc7699fa77503aea9c83e3b287fd30d0a77e3e73184e3a646b7ef5660b1145`). Přidal ho commit `5b19dbe70` (3. 11. 2026). Vznikl spolu s řádkem posledního bolusu pod IOB. Definic: 14. Testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře od `5b19dbe70` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-9def3436ff8b8b1e"></a>
### `_davka`

**ID:** `SYMBOL-9def3436ff8b8b1e` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:27–50`

```dart
InsulinDoseRow _davka(int id, DateTime t, {
```

**Účel:** Sestaví syntetický řádek dávky inzulínu.

**Vstupy:** `id`, čas a volitelně typ (výchozí rychlý), příznak prostřiku a smazání.

**Výstup:** `InsulinDoseRow` se stavem `synced`.

**Postup:** Vyplní pevná syntetická pole a zadané hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy textu a řádku.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-85206d0ca0c1fc46"></a>
### `_pumpRadek`

**ID:** `SYMBOL-85206d0ca0c1fc46` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:52–73`

```dart
Future<void> _pumpRadek(WidgetTester tester, Stream<List<InsulinDoseRow>> Function() zdroj) async {
```

**Účel:** Zobrazí řádek posledního bolusu se zadaným zdrojem dávek.

**Vstupy:** `tester` a funkce `zdroj` vracející proud dávek.

**Výstup:** `Future<void>`.

**Postup:** Zobrazí `PosledniBolusRadek` v české lokalizaci s pevným časem `_ted` a dvakrát zavolá `pump`.

**Vedlejší účinky:** Mění strom widgetů testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy řádku.

**Čas a souběh:** Asynchronní.

<a id="symbol-a76347bae460a0cc"></a>
### `_textRadku`

**ID:** `SYMBOL-a76347bae460a0cc` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:75–76`

```dart
String _textRadku(WidgetTester tester) =>
```

**Účel:** Přečte text řádku posledního bolusu.

**Vstupy:** `tester`.

**Výstup:** `String` textu widgetu s klíčem `PosledniBolusRadek.klic`.

**Postup:** Najde widget `Text` podle klíče a vrátí `data`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící text vyhodí chybu.

**Volající a návaznosti:** Widgetové testy řádku.

**Čas a souběh:** Synchronní.

<a id="symbol-4613673b492a1309"></a>
### `main`

**ID:** `SYMBOL-4613673b492a1309` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:78–198`

```dart
void main() {
```

**Účel:** Registrační kořen testů řádku „poslední bolus před …“ pod IOB (3. 11. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 7 případů.

**Postup:** Načte české lokalizace. Zaregistruje tři skupiny. Úvodní komentář uvádí, že výběr dávky odpovídá serveru: jen rychlý inzulín, bez smazaných, prostřiku a dávek v budoucnu; bez dávky se řekne „nevíme“. Jde jen o zobrazení, IOB ani výpočet dávky se nemění. Proměnná `_ted` je pevný čas testu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-86a70a4ab4ab4af2"></a>
### `main.@group:1`

**ID:** `SYMBOL-86a70a4ab4ab4af2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:81–115`

```dart
group('RUN6-IOB-BOLUS text', () {
```

**Účel:** Skupina textu a výběru posledního bolusu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-67359cb979ce73c5"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-67359cb979ce73c5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:82–92`

```dart
test('posledni_bolus_format_jako_cifernik_2026_11_03', () {
```

**Účel:** Hlídá formát doby od posledního bolusu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `textPoslednihoBolusu` dá „právě teď“, minuty, hodiny s minutami, jeden den a více dní jako ciferník hodinek.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-57d678162a953289"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-57d678162a953289` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:94–98`

```dart
test('zadny_bolus_rekne_nevime_ne_nula_2026_11_03', () {
```

**Účel:** Hlídá větu bez bolusu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez času obsahuje text „nevíme“, ne nulu minut.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-a12a6baa070df64c"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-a12a6baa070df64c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:100–114`

```dart
test('vyber_jako_last_bolus_ago_s_2026_11_03', () {
```

**Účel:** Hlídá výběr dávky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `casPoslednihoBolusu` vynechá dávku v budoucnu, prostřik, smazanou a dlouhý inzulín a vrátí čas nejbližší platné rychlé dávky; bez ní `null`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-67f3c3efe1967427"></a>
### `main.@group:2`

**ID:** `SYMBOL-67f3c3efe1967427` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:117–141`

```dart
group('RUN6-IOB-BOLUS řádek', () {
```

**Účel:** Skupina widgetu řádku.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři widgetové testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-50c311d1d37fad32"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-50c311d1d37fad32` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:118–127`

```dart
testWidgets('radek_ukaze_cas_posledniho_bolusu_2026_11_03', (tester) async {
```

**Účel:** Hlídá zobrazení času posledního bolusu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S jednou rychlou dávkou ukáže řádek dobu v hodinách a minutách.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-22ff91255c0f65e2"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-22ff91255c0f65e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:129–132`

```dart
testWidgets('radek_bez_davek_rekne_nevime_2026_11_03', (tester) async {
```

**Účel:** Hlídá řádek bez dávek.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdný proud ukáže větu `posledniBolusZadnyZaznam`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-ecf13cd88c54273d"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-ecf13cd88c54273d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:134–140`

```dart
testWidgets('radek_chyba_cteni_rekne_nevime_2026_11_03', (tester) async {
```

**Účel:** Hlídá chybu čtení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Chyba proudu ukáže větu `posledniBolusNelzeNacist`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-0041f456b5eaf13f"></a>
### `main.@group:3`

**ID:** `SYMBOL-0041f456b5eaf13f` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:143–197`

```dart
group('RUN6-IOB-BOLUS dotaz', () {
```

**Účel:** Skupina dotazu na poslední rychlé dávky v databázi.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** `setUp` otevře paměťovou databázi a `InsulinDoseDao`, `tearDown` ji zavře. Lokální funkce `vloz` vloží syntetickou dávku. Zaregistruje jeden test.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-63e6b276987c802e"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-63e6b276987c802e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/posledni_bolus_pod_iob_2026_11_03_test.dart:183–196`

```dart
test('dotaz_vynecha_prostrik_smazane_a_dlouhy_2026_11_03', () async {
```

**Účel:** Hlídá, že dotaz vynechá prostřik, smazané a dlouhý inzulín.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ze čtyř vložených dávek vrátí `watchPosledniRychleDavky` jen rychlou platnou dávku a `casPoslednihoBolusu` dá její čas.

**Vedlejší účinky:** Zapisuje do paměťové databáze.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

## Soubor `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart`

Soubor má 220 řádků (SHA-256 obsahu v LF `9a87b2bcebcf96fd169a13b37a3744fbfc3fcd8107822dd4dc42572f5ebda259`). Přidal ho commit `534d2f78a` (29. 10. 2026). Vznikl spolu s drobnými opravami mobilu z 29. 10. 2026. Definic: 21. Testy celkem: 12 případů.

**Platnost:** Testový kód repozitáře od `534d2f78a` (29. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-fc4c94e0d3fc20b5"></a>
### `_FakeOura`

**ID:** `SYMBOL-fc4c94e0d3fc20b5` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:26–43`

```dart
class _FakeOura implements OuraApiClient {
```

**Účel:** Náhradní klient Oury s volitelnou chybou přihlášení.

**Vstupy:** Volitelná `loginChyba` z konstruktoru.

**Výstup:** Třída implementující `OuraApiClient`.

**Postup:** `getStatus` vrátí prázdný stav; `createLoginUrl` vyhodí nastavenou chybu, jinak vrátí syntetickou adresu; ostatní volání jdou na `noSuchMethod`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nastavená chyba se vyhodí; neimplementované metody vyhodí `NoSuchMethodError`.

**Volající a návaznosti:** Widgetové testy dlaždice Oury.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-60a33d37c2662e66"></a>
### `_FakeOura.new`

**ID:** `SYMBOL-60a33d37c2662e66` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:27–27`

```dart
_FakeOura({this.loginChyba});
```

**Účel:** Konstruktor náhradního klienta Oury.

**Vstupy:** Volitelná `loginChyba`.

**Výstup:** Instance `_FakeOura`.

**Postup:** Uloží chybu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy dlaždice Oury.

**Čas a souběh:** Synchronní.

<a id="symbol-44d24b870b7e898d"></a>
### `_FakeOura.getStatus`

**ID:** `SYMBOL-44d24b870b7e898d` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:32–32`

```dart
Future<OuraStatus> getStatus() async => const OuraStatus();
```

**Účel:** Vrátí prázdný stav spojení s Ourou.

**Vstupy:** Žádné.

**Výstup:** `Future` s výchozím `OuraStatus`.

**Postup:** Vrátí `const OuraStatus()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dlaždice `OuraConnectionTile`.

**Čas a souběh:** Asynchronní.

<a id="symbol-48a9746d5c2a0d9f"></a>
### `_FakeOura.createLoginUrl`

**ID:** `SYMBOL-48a9746d5c2a0d9f` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:35–39`

```dart
Future<String> createLoginUrl() async {
```

**Účel:** Vrátí adresu přihlášení k Ouře, nebo vyhodí nastavenou chybu.

**Vstupy:** Žádné.

**Výstup:** `Future<String>` se syntetickou adresou.

**Postup:** Je-li nastavená `loginChyba`, vyhodí ji; jinak vrátí adresu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vyhodí nastavenou chybu.

**Volající a návaznosti:** Dlaždice `OuraConnectionTile` (tlačítko připojení).

**Čas a souběh:** Asynchronní.

<a id="symbol-b04ca3f79cbaf83a"></a>
### `_FakeOura.noSuchMethod`

**ID:** `SYMBOL-b04ca3f79cbaf83a` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:42–42`

```dart
dynamic noSuchMethod(Invocation invocation) => super.noSuchMethod(invocation);
```

**Účel:** Předá neimplementovaná volání rodiči.

**Vstupy:** `invocation`.

**Výstup:** Výsledek `super.noSuchMethod` (vyhodí chybu).

**Postup:** Volá `super.noSuchMethod(invocation)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vyhodí `NoSuchMethodError`.

**Volající a návaznosti:** Volání metod, které náhrada neimplementuje.

**Čas a souběh:** Synchronní.

<a id="symbol-1b4297c51df478d7"></a>
### `_nenastavena`

**ID:** `SYMBOL-1b4297c51df478d7` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:45–60`

```dart
DioException _nenastavena() {
```

**Účel:** Sestaví chybu serveru „Oura není na serveru nastavená“.

**Vstupy:** Žádné.

**Výstup:** `DioException` s odpovědí 503 a kódem důvodu `oura_not_configured`.

**Postup:** Požadavek na cestu adresy přihlášení k Ouře a odpověď s detailem důvodu a zprávou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy chyby Oury.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-677d03017b6c5b71"></a>
### `main`

**ID:** `SYMBOL-677d03017b6c5b71` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:62–220`

```dart
void main() {
```

**Účel:** Registrační kořen testů drobností mobilu z 29. 10. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny a 3 testy; celkem 12 případů.

**Postup:** Načte české lokalizace. Zaregistruje dvě skupiny a tři samostatné testy. Úvodní komentář vyjmenuje hlídané věci: výsledek sdílení exportu (zavřené sdílení není hotový export, neznámý výsledek je „nevíme“), adresa MAC v logu ovladače Libre 3 jen maskovaná, slovenské „neznáme“, desetinná čárka v zobrazení a vysvětlení, když Oura na serveru není nastavená.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3121607b3b6169a2"></a>
### `main.@group:1`

**ID:** `SYMBOL-3121607b3b6169a2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:65–101`

```dart
group('R2-13 — výsledek sdílení exportu', () {
```

**Účel:** Skupina výsledku sdílení exportu na stránce Moje data.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-cec711a0bae1fd2a"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-cec711a0bae1fd2a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:66–71`

```dart
test('r2_13_zavrene_sdileni_neni_hotovy_export_2026_10_29', () {
```

**Účel:** Hlídá, že zavřené sdílení není hotový export.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `hlaskaPoSdileniExportu` pro `dismissed` dá větu o neuloženém exportu s příznakem chyby.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d3d4e376949509d6"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-d3d4e376949509d6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:73–79`

```dart
test('r2_13_neznamy_vysledek_nevime_2026_10_29', () {
```

**Účel:** Hlídá neznámý výsledek sdílení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `unavailable` dá větu s „nevíme“ a velikostí souboru.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-95f4129a94f233e2"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-95f4129a94f233e2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:81–85`

```dart
test('r2_13_uspech_export_hotovy_2026_10_29', () {
```

**Účel:** Hlídá úspěšné sdílení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pro `success` dá větu o hotovém exportu bez příznaku chyby.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-21bd381b4972127b"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-21bd381b4972127b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:87–92`

```dart
test('r2_13_my_data_pouziva_vysledek_sdileni_2026_10_29', () {
```

**Účel:** Hlídá, že stránka Moje data používá výsledek sdílení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `my_data_page.dart` ukládá výsledek `Share.shareXFiles` a čte `sdileni.status`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1609fef2049a4046"></a>
### `main.@group:1.@test:5`

**ID:** `SYMBOL-1609fef2049a4046` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:94–100`

```dart
test('r2_13_texty_ve_vsech_jazycich_2026_10_29', () {
```

**Účel:** Hlídá texty ve všech jazycích.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V češtině, angličtině a slovenštině je věta o neuloženém exportu neprázdná a věta o neznámém výsledku obsahuje velikost (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3d2e2747453b3496"></a>
### `main.@test:1`

**ID:** `SYMBOL-3d2e2747453b3496` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:103–114`

```dart
test('r2_16_libre3_mac_do_logu_jen_maskovane_2026_10_29', () {
```

**Účel:** Hlídá, že ovladač Libre 3 nevypisuje adresu MAC ani PIN syrově.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Řádky `libre3_ble_driver.dart` s řetězci neobsahují syrovou interpolaci adresy zařízení ani PIN.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-d4a2d9ae83d7b413"></a>
### `main.@test:2`

**ID:** `SYMBOL-d4a2d9ae83d7b413` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:116–119`

```dart
test('r2_17_slovensky_neznáme_2026_10_29', () {
```

**Účel:** Hlídá slovenské „neznáme“.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Slovenský text `vr1DatumNezname` je „neznáme“.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1cc0af8abbddbf85"></a>
### `main.@test:3`

**ID:** `SYMBOL-1cc0af8abbddbf85` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:121–137`

```dart
test('u15_zobrazeni_desetinne_carky_2026_10_29', () {
```

**Účel:** Hlídá desetinnou čárku v zobrazení.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Ruční zadání glykémie a stránka Syai formátují hodnotu přes `mmolUi`; Přehled už nepoužívá `toStringAsFixed` u teploty, IOB a léčby hypa. Vstup a ukládání se podle komentáře nemění.

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-2ffaf6f18873a60e"></a>
### `main.@group:2`

**ID:** `SYMBOL-2ffaf6f18873a60e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:139–219`

```dart
group('VV-S7 — Oura na serveru nenastavená', () {
```

**Účel:** Skupina Oury nenastavené na serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** `setUp` a `tearDown` odregistrují klienta Oury v `GetIt`; `tearDown` vrátí moduly serveru na neznámé. Lokální funkce `app` zobrazí `OuraConnectionTile`. Zaregistruje jeden test a tři widgetové testy.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění `GetIt` a moduly serveru.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-3a7028869e292439"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-3a7028869e292439` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:163–183`

```dart
test('vv_s7_pomocnik_modul_a_chyba_2026_10_29', () {
```

**Účel:** Hlídá pomocné funkce modulu a chyby Oury.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `ouraNenastavenaNaServeru` je `true` jen pro modul `oura: false` (neznámé moduly i zapnutý modul `false`); `jeChybaOuraNenastavena` pozná chybu `_nenastavena` a jinou výjimku ne.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-c44328fd66c55b6d"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-c44328fd66c55b6d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:185–195`

```dart
testWidgets('vv_s7_modul_vypnuty_appka_rekne_proc_2026_10_29', (tester) async {
```

**Účel:** Hlídá vysvětlení při vypnutém modulu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Dlaždice ukáže `oura_not_configured` s větou a tlačítko připojení chybí.

**Vedlejší účinky:** Mění `GetIt` a moduly serveru.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-703450ed1f709e2b"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-703450ed1f709e2b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:197–203`

```dart
testWidgets('vv_s7_starsi_server_beze_zmeny_2026_10_29', (tester) async {
```

**Účel:** Hlídá starší server beze změny.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Bez modulů dlaždice vysvětlení nemá a tlačítko připojení je vidět.

**Vedlejší účinky:** Mění `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-cc7b920c5faf1d96"></a>
### `main.@group:2.@testWidgets:3`

**ID:** `SYMBOL-cc7b920c5faf1d96` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run3_mobil_drobnosti_2026_10_29_test.dart:205–218`

```dart
testWidgets('vv_s7_server_odmitne_pripojeni_ne_obecna_chyba_2026_10_29', (tester) async {
```

**Účel:** Hlídá odmítnutí připojení serverem.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Když přihlášení vyhodí chybu nenastavené Oury, dlaždice ukáže vysvětlení místo obecné chyby.

**Vedlejší účinky:** Mění `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

## Soubor `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart`

Soubor má 170 řádků (SHA-256 obsahu v LF `94b8827575b0493634bc5cb58349f8e24ff86c24dce7917174267d3c1ba46bbb`). Přidal ho commit `87bf6015d` (31. 10. 2026). Vznikl spolu s desetinnou čárkou na dalších obrazovkách. Definic: 18. Testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře od `87bf6015d` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-1a066afe8d3094fd"></a>
### `_zdroj`

**ID:** `SYMBOL-1a066afe8d3094fd` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:33–33`

```dart
String _zdroj(String cesta) => File(cesta).readAsStringSync();
```

**Účel:** Přečte soubor aplikace jako text.

**Vstupy:** Cesta k souboru relativně ke složce `mobile/`.

**Výstup:** `String` obsahu souboru.

**Postup:** `File(cesta).readAsStringSync()`.

**Vedlejší účinky:** Čtení souboru z disku.

**Chyby a meze:** Chybějící soubor vyhodí výjimku čtení a test selže.

**Volající a návaznosti:** Skupina kontroly zdrojů obrazovek.

**Čas a souběh:** Synchronní čtení.

<a id="symbol-57217c448c050068"></a>
### `main`

**ID:** `SYMBOL-57217c448c050068` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:35–170`

```dart
void main() {
```

**Účel:** Registrační kořen testů desetinné čárky v češtině a slovenštině na dalších obrazovkách (31. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 skupin; celkem 11 případů.

**Postup:** Načte české, anglické a slovenské lokalizace. Zaregistruje pět skupin. Úvodní komentář uvádí, že jde jen o zobrazení: hodnota, zaokrouhlení, výpočet ani strojová data se nemění, angličtina zůstává s tečkou a vstupní pole dál berou čárku i tečku.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9dbf8f67122e3463"></a>
### `main.@group:1`

**ID:** `SYMBOL-9dbf8f67122e3463` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:40–77`

```dart
group('A. Přehled — „Než si dáte korekci" (N3)', () {
```

**Účel:** Skupina karty „Než si dáte korekci“ na Přehledu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Konstantní seznam jednoho upozornění se syntetickou hodnotou IOB a lokální funkce `appka`; `tearDown` vrátí zapnutí upozornění. Zaregistruje jeden test a dva widgetové testy.

**Vedlejší účinky:** Registrace; `tearDown` mění `UserSettingsService.upozorneniKorekceZapnuto`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5126ed6a0f7e487a"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-5126ed6a0f7e487a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:43–50`

```dart
test('cs_sk_carka_en_tecka_hodnota_stejna_2026_10_31', () {
```

**Účel:** Hlídá oddělovač v textu upozornění podle jazyka.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `textyUpozorneniKorekce` dá v češtině a slovenštině čárku a v angličtině tečku; hodnota v objektu upozornění zůstane stejná.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f081935c5118e199"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-f081935c5118e199` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:61–68`

```dart
testWidgets('karta_na_prehledu_cs_carka_2026_10_31', (tester) async {
```

**Účel:** Hlídá čárku na kartě v češtině.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `UpozorneniKorekceBox` ukáže hodnotu s čárkou a ne s tečkou.

**Vedlejší účinky:** Mění `upozorneniKorekceZapnuto`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-97d3553b61f938ff"></a>
### `main.@group:1.@testWidgets:2`

**ID:** `SYMBOL-97d3553b61f938ff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:70–76`

```dart
testWidgets('karta_na_prehledu_en_tecka_2026_10_31', (tester) async {
```

**Účel:** Hlídá tečku na kartě v angličtině.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Karta ukáže hodnotu s tečkou.

**Vedlejší účinky:** Mění `upozorneniKorekceZapnuto`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-4928671502b24598"></a>
### `main.@group:2`

**ID:** `SYMBOL-4928671502b24598` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:79–93`

```dart
group('B. Statistiky — „z toho pod 3,9"', () {
```

**Účel:** Skupina textu „z toho pod …“ ve Statistikách.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Konstantní syntetické statistiky CGM. Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4b9bd4ae7b49520e"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-4b9bd4ae7b49520e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:87–92`

```dart
test('cs_carka_en_tecka_2026_10_31', () {
```

**Účel:** Hlídá oddělovač v textu podílu pod spodní mezí.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `textZTohoPod39` dá v češtině (i bez lokalizací) čárku a v angličtině tečku; hodnota ve statistikách se nemění.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-626d5d5b9b0b94ad"></a>
### `main.@group:3`

**ID:** `SYMBOL-626d5d5b9b0b94ad` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:95–110`

```dart
group('C. Katalog — průměr první dávky', () {
```

**Účel:** Skupina odznaku průměrné první dávky v Katalogu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Lokální funkce `odznak` volá `textOdznakuStatistiky` se syntetickými údaji. Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-4f28a350b153c6d1"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-4f28a350b153c6d1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:105–109`

```dart
test('cs_carka_en_tecka_2026_10_31', () {
```

**Účel:** Hlídá oddělovač v odznaku podle jazyka.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V češtině je číslo s čárkou (ne s tečkou), v angličtině s tečkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-35e6ab3aa77c34b3"></a>
### `main.@group:4`

**ID:** `SYMBOL-35e6ab3aa77c34b3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:112–160`

```dart
group('D. Obrazovky — číslo v textu už ne natvrdo s tečkou', () {
```

**Účel:** Skupina zdrojů obrazovek bez čísla natvrdo s tečkou.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 5 testů; celkem 5 případů.

**Postup:** Zaregistruje pět testů nad zdrojovými texty.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-b79027ba277c9b08"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-b79027ba277c9b08` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:113–120`

```dart
test('denik_zaznamy_2026_10_31', () {
```

**Účel:** Hlídá Deník.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `record_history_page.dart` neformátuje dávku a léčbu hypa přes `toStringAsFixed` v textu a dávku zobrazuje přes `mmolUi`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-444b9261b8ffc6b4"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-444b9261b8ffc6b4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:122–135`

```dart
test('pridat_jidlo_a_katalog_porce_2026_10_31', () {
```

**Účel:** Hlídá porci jídla v Přidat jídlo a v Katalogu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `quick_add_page.dart` ani `meals_catalog_page.dart` nevkládají porci přímo do textu a používají `desetinnaCarkaVTextuUi(context` (cyklus uvnitř testu).

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3b613862bb8f3249"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-3b613862bb8f3249` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:137–141`

```dart
test('nahled_exportu_tir_2026_10_31', () {
```

**Účel:** Hlídá náhled exportu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `export_page.dart` neformátuje TIR přes `toStringAsFixed(1)` a používá `mmolUi`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-1385e58ad5242b9c"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-1385e58ad5242b9c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:143–148`

```dart
test('statistiky_2026_10_31', () {
```

**Účel:** Hlídá Statistiky inzulínu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `insulin_statistics_page.dart` neformátuje průměr glykémie ani citlivost přes `toStringAsFixed` přímo v textu.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-3fb64717cac459c5"></a>
### `main.@group:4.@test:5`

**ID:** `SYMBOL-3fb64717cac459c5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:150–159`

```dart
test('profil_predvyplneni_s_carkou_ukladani_bere_obe_2026_10_31', () {
```

**Účel:** Hlídá předvyplnění Pacientského profilu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `profile_page.dart` předvyplňuje výšku přes `_ui(` (s čárkou) a při ukládání dál nahrazuje čárku tečkou u výšky, citlivosti a poměru sacharidů.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:4`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e5047141d72e0a3a"></a>
### `main.@group:5`

**ID:** `SYMBOL-e5047141d72e0a3a` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:162–169`

```dart
group('E. Vstupy — čárka i tečka dál dávají stejné číslo', () {
```

**Účel:** Skupina vstupů s čárkou i tečkou.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-9e523e05d0b9aeed"></a>
### `main.@group:5.@test:1`

**ID:** `SYMBOL-9e523e05d0b9aeed` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_dotazeni_2026_10_31_test.dart:163–168`

```dart
test('parser_beze_zmeny_2026_10_31', () {
```

**Účel:** Hlídá, že čtení čísla se nezměnilo.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `parseLocalizedPositive` dá z čísla s čárkou i s tečkou stejnou hodnotu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:5`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart`

Soubor má 208 řádků (SHA-256 obsahu v LF `9fde6de053b26575a1e77bbb4b5f35456a1db60aa7258233a46a889e987ac303`). Přidal ho commit `0e3e13f3d` (31. 10. 2026). Vznikl spolu se čtením množství léčby hypa s čárkou. Importuje sdílené pomocníky `test/helpers/mock_sync_service.dart` a `test/helpers/mock_user_settings_service.dart`. Definic: 11. Testy celkem: 6 případů.

**Platnost:** Testový kód repozitáře od `0e3e13f3d` (31. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.42.0+56 (`d196d8631`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-2d85ceab768b711a"></a>
### `_MockApiClient`

**ID:** `SYMBOL-2d85ceab768b711a` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:48–48`

```dart
class _MockApiClient extends Mock implements ApiClient {}
```

**Účel:** Náhrada `ApiClient` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` skupiny Deníku.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-c5851ba0c605a599"></a>
### `main`

**ID:** `SYMBOL-c5851ba0c605a599` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:50–208`

```dart
void main() {
```

**Účel:** Registrační kořen testů množství léčby hypa s desetinnou čárkou a opožděné připomínky (31. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 skupiny; celkem 6 případů.

**Postup:** Vypne varování drift o více databázích. Zaregistruje tři skupiny. Úvodní komentář uvádí, že úprava léčby hypa v Deníku dřív při zadání s čárkou uložila potichu záznam bez množství; nově čárka i tečka dají stejné číslo a nesmysl ukáže chybu u pole a zablokuje uložení. Výpočet dávky, IOB, plánování připomínek ani alarmy se netestují.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-a79d2de6ad6888ec"></a>
### `main.@group:1`

**ID:** `SYMBOL-a79d2de6ad6888ec` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:53–75`

```dart
group('A. DK11 — množství léčby hypo (čisté funkce)', () {
```

**Účel:** Skupina čistých funkcí množství léčby hypa.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** Zaregistruje tři testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-828f32412422377d"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-828f32412422377d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:54–59`

```dart
test('carka_i_tecka_stejne_cislo_2026_10_31', () {
```

**Účel:** Hlídá stejné číslo z čárky i tečky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `chybaMnozstviLecbyHypo` nevrátí chybu a `mnozstviLecbyHypoZTextu` dá stejné číslo pro zápis s čárkou i s tečkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-29b013c3f5cc9ad3"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-29b013c3f5cc9ad3` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:61–68`

```dart
test('prazdne_pole_je_neuvedeno_jako_drive_2026_10_31', () {
```

**Účel:** Hlídá prázdné pole a nulu jako dřív.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Prázdný text a mezery dají „neuvedeno“ (`null`) bez chyby; nula projde jako dřív.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-160f37b6a29d9e60"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-160f37b6a29d9e60` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:70–74`

```dart
test('nesmysl_neni_tiche_null_ale_chyba_pole_2026_10_31', () {
```

**Účel:** Hlídá chybu u nesmyslného zápisu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Text, více oddělovačů, smíšené oddělovače, záporné číslo a číslo s koncovou čárkou dají chybu pole (cyklus uvnitř testu).

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-f5b25bdc6129a693"></a>
### `main.@group:2`

**ID:** `SYMBOL-f5b25bdc6129a693` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:77–189`

```dart
group('A+B. Deník — úprava léčby hypo nad databází', () {
```

**Účel:** Skupina úpravy léčby hypa v Deníku nad paměťovou databází.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** `setUp` otevře paměťovou databázi, zaregistruje DAO a náhrady služeb v `GetIt` a vloží jednu syntetickou léčbu hypa; `tearDown` je uklidí. Lokální funkce `pumpni` nechá doběhnout práci databáze, `otevriUpravu` zobrazí `RecordHistoryPage` na vysokém plátně a otevře úpravu záznamu, `radek` přečte uložený řádek. Zaregistruje dva widgetové testy.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění `GetIt`, předvolby a paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-64e607247b5a27a2"></a>
### `main.@group:2.@testWidgets:1`

**ID:** `SYMBOL-64e607247b5a27a2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:154–172`

```dart
testWidgets('predvyplneno_s_carkou_2_5_ulozi_2_5_2026_10_31', (tester) async {
```

**Účel:** Hlídá předvyplnění s čárkou a uložení čísla zadaného s čárkou.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Pole množství je předvyplněné s čárkou; po zadání čísla s čárkou a uložení má řádek v databázi toto množství.

**Vedlejší účinky:** Mění paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-c5b5a54e6ee5f7e8"></a>
### `main.@group:2.@testWidgets:2`

**ID:** `SYMBOL-c5b5a54e6ee5f7e8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:174–188`

```dart
testWidgets('nesmysl_zablokuje_ulozit_a_nic_nezmizi_2026_10_31', (tester) async {
```

**Účel:** Hlídá, že nesmysl zablokuje uložení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po zadání textu je tlačítko Uložit vypnuté, ukáže se věta o kladném čísle a původní množství v databázi zůstane.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-b24cacc633ea0856"></a>
### `main.@group:3`

**ID:** `SYMBOL-b24cacc633ea0856` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:191–207`

```dart
group('C. Opožděná připomínka pizza efektu', () {
```

**Účel:** Skupina opožděné připomínky pizza efektu.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** Pevný čas připomínky. Zaregistruje jeden test.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-01baf15ccbef1d81"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-01baf15ccbef1d81` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run5_nal_n10_kolo2_2026_10_31_test.dart:194–206`

```dart
test('cs_carka_en_tecka_2026_10_31', () {
```

**Účel:** Hlídá oddělovač v textu opožděné připomínky.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `PizzaEffectReminderService.lateNotificationBody` dá bez jazyka text s čárkou a s jazykem `en` s tečkou.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:3`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart`

Soubor má 249 řádků (SHA-256 obsahu v LF `f03284bb99957cd471c8ea3d5b038bf8dcb94e3f18c932c5e5b06dffd0049af5`). Přidal ho commit `5b19dbe70` (3. 11. 2026) a naposledy ho změnil `5bc4eda02` (19. 11. 2026): kontrola soukromého skriptu sestavení se ve veřejném klonu přeskočí s důvodem a pravidlo Gradle má samostatný test. Vznikl spolu s drobnými opravami mobilu z 3. 11. 2026. Definic: 15. Testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře od `5b19dbe70` (3. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.43.0+57 (`40408a2c9`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-524e6f581e1a711e"></a>
### `_src`

**ID:** `SYMBOL-524e6f581e1a711e` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:30–30`

```dart
String _src(String cesta) => File(cesta).readAsStringSync();
```

**Účel:** Přečte soubor aplikace jako text.

**Vstupy:** Cesta k souboru relativně ke složce `mobile/`.

**Výstup:** `String` obsahu souboru.

**Postup:** `File(cesta).readAsStringSync()`.

**Vedlejší účinky:** Čtení souboru z disku.

**Chyby a meze:** Chybějící soubor vyhodí výjimku čtení a test selže.

**Volající a návaznosti:** Testy kontroly zdrojových textů v tomto souboru.

**Čas a souběh:** Synchronní čtení.

<a id="symbol-c810c3638e1cd3a0"></a>
### `_chyba503`

**ID:** `SYMBOL-c810c3638e1cd3a0` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:37–47`

```dart
DioException _chyba503(Map<String, dynamic> data) {
```

**Účel:** Sestaví chybu 503 z adresy přihlášení k Ouře se zadaným tělem.

**Vstupy:** `data` (tělo odpovědi).

**Výstup:** `DioException` s odpovědí 503.

**Postup:** Požadavek na cestu adresy přihlášení k Ouře a odpověď s kódem 503 a tělem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy tvaru chyby Oury.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-b73aadfd9cd7c0ae"></a>
### `_radek`

**ID:** `SYMBOL-b73aadfd9cd7c0ae` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:49–53`

```dart
String _radek(int prijato) => jsonEncode(<String, dynamic>{
```

**Účel:** Sestaví řádek fronty Syai v JSON.

**Vstupy:** `prijato` (čas v milisekundách, použitý i jako čas měření).

**Výstup:** `String` JSON se syntetickým měřením.

**Postup:** `jsonEncode` mapy s časem, hodnotou a časem přijetí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy odložené fronty Syai.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-45b4a2874978f44f"></a>
### `main`

**ID:** `SYMBOL-45b4a2874978f44f` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:55–249`

```dart
void main() {
```

**Účel:** Registrační kořen testů drobností mobilu z 3. 11. 2026.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 skupiny a 4 testy; celkem 9 případů.

**Postup:** Zaregistruje dvě skupiny a čtyři samostatné testy. Úvodní komentář vyjmenuje: čtení skutečného tvaru chyby serveru u nenastavené Oury, rozlišení velikosti písmen u schématu HTTPS ve skriptu sestavení, poškozený řádek odložené fronty Syai jako „nevíme“ bez smazání, věta průvodce u nenastavené Oury a desetinná čárka v důvodu nulové dávky na kartě. Kontrola skriptu sestavení a kontrola Gradle jsou od 19. 11. 2026 dva testy; proměnná `_verejnyKlon` rozlišuje veřejný klon (bez `docs/BACKLOG.md` a bez soukromého nástroje exportu). Výpočet dávky, IOB ani alarmy se nemění.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-8a35bdae2f34fa3c"></a>
### `main.@group:1`

**ID:** `SYMBOL-8a35bdae2f34fa3c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:57–87`

```dart
group('🟡 R3-10 — VV-S7 a skutečný tvar chyby', () {
```

**Účel:** Skupina tvaru chyby „Oura není nastavená“.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva testy.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-5580c204d5ec6ecb"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-5580c204d5ec6ecb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:58–69`

```dart
test('r3_10_obal_error_z_main_handleru_2026_11_03', () {
```

**Účel:** Hlídá obal `error` z obsluhy chyb serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `jeChybaOuraNenastavena` pozná kód důvodu `oura_not_configured` uvnitř pole `error`.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-e23abc860962c65e"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-e23abc860962c65e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:71–86`

```dart
test('r3_10_starsi_tvar_detail_a_cizi_chyba_2026_11_03', () {
```

**Účel:** Hlídá starší tvar a cizí chybu.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Kód důvodu uvnitř `detail` pozná; text chyby bez kódu důvodu ne.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-35901dcbb2fd22d7"></a>
### `main.@test:1`

**ID:** `SYMBOL-35901dcbb2fd22d7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:94–104`

```dart
test('r3_11_build_apk_https_rozlisuje_velikost_pismen_2026_11_03', () {
```

**Účel:** Hlídá kontrolu schématu HTTPS adresy serveru v soukromém skriptu sestavení APK.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `build-apk.ps1` používá `-cnotmatch` (rozlišuje velikost písmen) a ne `-notmatch`. Ve veřejném klonu se test přeskočí s důvodem, který odkazuje na test pravidla Gradle; v soukromém repozitáři chybějící skript test shodí.

**Vedlejší účinky:** Čtení souboru projektu jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5674b3732c07bc3e"></a>
### `main.@group:2`

**ID:** `SYMBOL-5674b3732c07bc3e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:119–175`

```dart
group('🟡 R3-12 — Syai: poškozený řádek ⛔ zmizí potichu', () {
```

**Účel:** Skupina poškozeného řádku odložené fronty Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 3 testy; celkem 3 případy.

**Postup:** `setUp` vytvoří dočasnou složku, `tearDown` ji smaže. Zaregistruje tři testy.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění dočasnou složku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-fcbe75c3b1c08532"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-fcbe75c3b1c08532` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:132–142`

```dart
test('r3_12_zachrana_s_poskozenym_radkem_nevime_a_nesmaze_2026_11_03', () {
```

**Účel:** Hlídá soubor odložené fronty s poškozeným řádkem.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyaiNastaveni.nactiZachranuSNecitelnymi` označí soubor jako nečitelný a čitelná měření nabídne dál; `zachranaKeSmazaniSync` soubor nevrátí ke smazání.

**Vedlejší účinky:** Zapisuje do dočasné složky.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-5441414db203a855"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-5441414db203a855` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:144–151`

```dart
test('r3_12_zachrana_bez_poskozeni_beze_zmeny_2026_11_03', () {
```

**Účel:** Hlídá soubor bez poškození.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nečitelné soubory nejsou a soubor je ke smazání jako dřív.

**Vedlejší účinky:** Zapisuje do dočasné složky.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-cc2c48de19b3f7da"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-cc2c48de19b3f7da` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:153–174`

```dart
test('r3_12_stary_dil_s_poskozenym_radkem_se_nesmaze_2026_11_03', () async {
```

**Účel:** Hlídá, že starý díl fronty s poškozeným řádkem se nesmaže.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `SyaiFronta.uklidDilu` ze tří starých dílů smaže jen čitelný potvrzený díl; díl s poškozeným řádkem a nejvyšší díl zůstanou.

**Vedlejší účinky:** Zapisuje a maže soubory v dočasné složce.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:2`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-dee8e8c4b2d4af9d"></a>
### `main.@test:2`

**ID:** `SYMBOL-dee8e8c4b2d4af9d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:106–116`

```dart
test('r3_11_gradle_https_rozlisuje_velikost_pismen_2026_11_19', () {
```

**Účel:** Hlídá stejné pravidlo schématu HTTPS v Gradle (rozlišuje velikost písmen).

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `android/app/build.gradle.kts` obsahuje vzor `^https://…` pro adresu serveru; stejný vzor v testu přijme malé `https` a odmítne velké `HTTPS`. Test vznikl 19. 11. 2026 oddělením od kontroly skriptu sestavení a běží i ve veřejném klonu.

**Vedlejší účinky:** Čtení souboru projektu jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-956251fcfc1b1c83"></a>
### `main.@test:3`

**ID:** `SYMBOL-956251fcfc1b1c83` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:178–214`

```dart
test('k_run3_5_pruvodce_oura_bez_modulu_rekne_proc_2026_11_03', () {
```

**Účel:** Hlídá větu průvodce u Oury nenastavené na serveru.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `WearablesStepLogic.ouraNenastavenaUradku` je `true` jen pro Ouru s modulem `oura: false`; zapnutý modul, neznámé moduly a jiný zdroj (Garmin) dají `false`. Zdroj kroku průvodce používá text `ouraNotConfiguredOnServer`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-abed3ff10a8a2b7b"></a>
### `main.@test:4`

**ID:** `SYMBOL-abed3ff10a8a2b7b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/run6_mobil_drobnosti_2026_11_03_test.dart:217–248`

```dart
test('nal_4_duvod_nuly_na_karte_s_carkou_2026_11_03', () {
```

**Účel:** Hlídá desetinnou čárku v důvodu nulové dávky a v cíli glykémie starého průvodce.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `meal_insight_card.dart` předává důvod nulové dávky do `desetinnaCarkaVTextuUi`; `wizard_page.dart` předává dolní a horní cíl do stejné funkce a ne přímo (cyklus uvnitř testu).

**Vedlejší účinky:** Čtení souborů aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

## Soubor `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart`

Soubor má 133 řádků (SHA-256 obsahu v LF `05dcc30d682a36fc23386c986ecd68c9ad1eb749fe805aefeff3e137b60a3412`). Přidal ho commit `ea11a9dec` (30. 10. 2026). Vznikl spolu s úpravou spodního odsazení a stálých dlaždic seznamu Nastavení. Definic: 11. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `ea11a9dec` (30. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-a19d6580fde37fc0"></a>
### `_app`

**ID:** `SYMBOL-a19d6580fde37fc0` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:26–46`

```dart
Widget _app(List<Widget> polozky) => MaterialApp(builder: (context, child) => MediaQuery(data: MediaQuery.of(context).copyWith(systemGestureInsets: const EdgeInsets.only(bottom: _gesta)), child: child!,
```

**Účel:** Napodobí shell aplikace s gestovou zónou Androidu a seznamem Nastavení.

**Vstupy:** `polozky` (widgety seznamu).

**Výstup:** `MaterialApp` se `Scaffold` shellu (plovoucí tlačítko, spodní lišta) a vnitřní stránkou s `NastaveniSeznam`.

**Postup:** `builder` přidá do `MediaQuery` spodní gestovou zónu; shell má plovoucí tlačítko s klíčem `test_fab` a lištu pevné výšky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy tohoto souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-9e66ce7e093981ce"></a>
### `_Pocitadlo`

**ID:** `SYMBOL-9e66ce7e093981ce` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:50–57`

```dart
class _Pocitadlo extends StatefulWidget {
```

**Účel:** Dlaždice, která počítá, kolikrát vznikl její stav.

**Vstupy:** Žádné.

**Výstup:** `StatefulWidget`; statické počítadlo `vzniklo`.

**Postup:** Vytvoří `_PocitadloState`, který při `initState` zvýší počítadlo.

**Vedlejší účinky:** Mění statické počítadlo.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_polozky`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-80bba559361544e9"></a>
### `_Pocitadlo.new`

**ID:** `SYMBOL-80bba559361544e9` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:51–51`

```dart
const _Pocitadlo();
```

**Účel:** Konstantní konstruktor dlaždice.

**Vstupy:** Žádné.

**Výstup:** Instance `_Pocitadlo`.

**Postup:** Bez parametrů.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_polozky`.

**Čas a souběh:** Synchronní.

<a id="symbol-af830497b59ff1dd"></a>
### `_Pocitadlo.createState`

**ID:** `SYMBOL-af830497b59ff1dd` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:56–56`

```dart
State<_Pocitadlo> createState() => _PocitadloState();
```

**Účel:** Vytvoří stav dlaždice.

**Vstupy:** Žádné.

**Výstup:** `_PocitadloState`.

**Postup:** Vrátí nový stav.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Flutter při vložení widgetu.

**Čas a souběh:** Synchronní.

<a id="symbol-f7a360219bdcf323"></a>
### `_PocitadloState`

**ID:** `SYMBOL-f7a360219bdcf323` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:59–68`

```dart
class _PocitadloState extends State<_Pocitadlo> {
```

**Účel:** Stav dlaždice s počítáním vzniku.

**Vstupy:** Žádné.

**Výstup:** `State<_Pocitadlo>`.

**Postup:** `initState` zvýší počítadlo, `build` vrátí dlaždici „PROFIL“.

**Vedlejší účinky:** Mění statické počítadlo.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_Pocitadlo.createState`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-6fd9bcdfe5133de4"></a>
### `_PocitadloState.initState`

**ID:** `SYMBOL-6fd9bcdfe5133de4` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:61–64`

```dart
void initState() {
```

**Účel:** Zaznamená vznik stavu.

**Vstupy:** Žádné.

**Výstup:** Nic.

**Postup:** Zavolá `super.initState()` a zvýší `_Pocitadlo.vzniklo`.

**Vedlejší účinky:** Mění statické počítadlo.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Flutter při vzniku stavu.

**Čas a souběh:** Synchronní.

<a id="symbol-57079a72f741aaa3"></a>
### `_PocitadloState.build`

**ID:** `SYMBOL-57079a72f741aaa3` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:67–67`

```dart
Widget build(BuildContext context) => const ListTile(title: Text('PROFIL'));
```

**Účel:** Vykreslí dlaždici „PROFIL“.

**Vstupy:** `context`.

**Výstup:** `ListTile` s textem „PROFIL“.

**Postup:** Vrátí konstantní dlaždici.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Flutter při sestavení.

**Čas a souběh:** Synchronní.

<a id="symbol-05818a8949478c8d"></a>
### `_polozky`

**ID:** `SYMBOL-05818a8949478c8d` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:70–77`

```dart
List<Widget> _polozky() => [ const _Pocitadlo(), for (var i = 0; i < 40; i++) ListTile(title: Text('Položka $i')), const ListTile(key: ValueKey<String>('posledni'), title: Text('Odhlásit se'),
```

**Účel:** Sestaví položky seznamu Nastavení pro test.

**Vstupy:** Žádné.

**Výstup:** Seznam widgetů: počítací dlaždice, čtyřicet položek a poslední položka „Odhlásit se“ s klíčem `posledni`.

**Postup:** Vrátí nový seznam.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy tohoto souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-7a5a61b73d838d00"></a>
### `main`

**ID:** `SYMBOL-7a5a61b73d838d00` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:79–133`

```dart
void main() {
```

**Účel:** Registrační kořen testů mezery pod poslední položkou a stability dlaždic seznamu Nastavení (30. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Zaregistruje dva widgetové testy pro platformu Android. Úvodní komentář uvádí stížnost majitele, že po sjetí dolů zůstala pod poslední položkou velká mezera a při rolování zpět obsah poskakoval. Konstanty `_fabKey`, `_vyskaListy`, `_fab` a `_gesta` jsou klíč a rozměry napodobeného shellu a gestové zóny.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-93d926344901c249"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-93d926344901c249` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:80–108`

```dart
testWidgets('ns1_mezera_pod_posledni_polozkou_max_80px_2026_10_30', (tester) async {
```

**Účel:** Hlídá mezeru pod poslední položkou po sjetí dolů.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na plátně pevné velikosti po rychlém posunu dolů leží spodní okraj poslední položky nad plovoucím tlačítkem a mezera k němu je nejvýš 80 px. Varianta jen pro Android.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pumpAndSettle`.

<a id="symbol-317dee27d4893325"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-317dee27d4893325` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_mezera_a_stav_2026_10_30_test.dart:110–132`

```dart
testWidgets('ns1_dlazdice_se_pri_rolovani_nestavi_znovu_2026_10_30', (tester) async {
```

**Účel:** Hlídá, že dlaždice se při rolování nestaví znovu.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po posunu dolů a zpět nahoru je „PROFIL“ vidět a počítadlo vzniku je jedna. Varianta jen pro Android.

**Vedlejší účinky:** Mění statické počítadlo.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pumpAndSettle`.

## Soubor `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart`

Soubor má 193 řádků (SHA-256 obsahu v LF `5fd85ce7d93627a655f0d2b05a49e159ecf1a738e1dd357dc3316384cbc58cf0`). Přidal ho commit `534d2f78a` (29. 10. 2026) a naposledy ho změnil `ea11a9dec` (30. 10. 2026). Vznikl spolu se seznamem `NastaveniSeznam` a ikonou Nastavení v horní liště Menu; druhý commit doplnil jen komentář. Importuje sdíleného pomocníka `test/helpers/mock_user_settings_service.dart`. Definic: 9. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `534d2f78a` (29. 10. 2026), naposledy změněný v `ea11a9dec` (30. 10. 2026); testy nejsou součástí APK. Commit `ea11a9dec` v testu jen doplnil komentáře; hlídané chování je z `534d2f78a` (29. 10. 2026). Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-0fc9cbc97b5e9863"></a>
### `_MockAuth`

**ID:** `SYMBOL-0fc9cbc97b5e9863` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:33–33`

```dart
class _MockAuth extends Mock implements AuthRepository {}
```

**Účel:** Náhrada `AuthRepository` pro testy (mocktail).

**Vstupy:** Žádné.

**Výstup:** Třída bez vlastního těla.

**Postup:** Chování nastavuje `when` v testech; nenastavené volání vrátí `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nenastavené volání vrátí `null`.

**Volající a návaznosti:** `setUp` skupiny Menu.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-e1d6995eaa49e0b3"></a>
### `_shell`

**ID:** `SYMBOL-e1d6995eaa49e0b3` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:41–50`

```dart
Widget _shell(Widget stranka) => Scaffold(body: stranka, floatingActionButton: const SizedBox(key: _fabKey, width: _fab, height: _fab,
```

**Účel:** Napodobí shell aplikace s plovoucím tlačítkem a spodní lištou.

**Vstupy:** `stranka` (obsah těla).

**Výstup:** `Scaffold` s plovoucím tlačítkem `test_fab` uprostřed a lištou pevné výšky.

**Postup:** Sestaví `Scaffold` se zadaným tělem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_nastaveni` a `menuApp`.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-afb7d8a9e1152bea"></a>
### `_nastaveni`

**ID:** `SYMBOL-afb7d8a9e1152bea` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:52–71`

```dart
Widget _nastaveni() => MaterialApp(home: _shell(Scaffold(appBar: AppBar(title: const Text('Nastavení')), body: SafeArea(child: NastaveniSeznam(
```

**Účel:** Sestaví aplikaci se seznamem Nastavení v shellu.

**Vstupy:** Žádné.

**Výstup:** `MaterialApp` se stránkou Nastavení: hlavička „PROFIL“, čtyřicet položek a poslední položka s klíčem `posledni`.

**Postup:** Obalí stránku s `NastaveniSeznam` do `_shell`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Widgetové testy seznamu.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-32c17fc5bead4525"></a>
### `main`

**ID:** `SYMBOL-32c17fc5bead4525` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:73–193`

```dart
void main() {
```

**Účel:** Registrační kořen testů rolování seznamu Nastavení a položky Nastavení v Menu (29. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 skupinu a 3 testy; celkem 4 případy.

**Postup:** Zaregistruje dva widgetové testy, jeden test a jednu skupinu. Úvodní komentář uvádí stížnost majitele, že po sjetí dolů v Nastavení nešlo vyjet nahoru a v Menu ležel řádek „Nastavení“ pod plovoucím tlačítkem. Konstanty `_fabKey`, `_vyskaListy` a `_fab` jsou klíč a rozměry napodobeného shellu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-1cad67fc053368a6"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-1cad67fc053368a6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:74–94`

```dart
testWidgets('ns1_nastaveni_bez_roztazeni_na_androidu_2026_10_29', (tester) async {
```

**Účel:** Hlídá, že seznam Nastavení na Androidu nemá efekt roztažení.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** V `settings-list` není `StretchingOverscrollIndicator`; kontrolní holý `ListView` ho má (test ho umí najít). Varianta jen pro Android.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pump`.

<a id="symbol-93129a0438f3cc9b"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-93129a0438f3cc9b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:96–129`

```dart
testWidgets('ns1_nastaveni_dolu_a_zpet_nahoru_posledni_nad_fab_2026_10_29', (tester) async {
```

**Účel:** Hlídá sjetí dolů a zpět nahoru.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Po posunu dolů je poslední položka klepnutelná a nad plovoucím tlačítkem; `kSpodniOdsazeniNadFab` je aspoň výška lišty a polovina tlačítka; po posunu nahoru je „PROFIL“ vidět. Varianta jen pro Android.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pumpAndSettle`.

<a id="symbol-b46d8a7974619098"></a>
### `main.@test:1`

**ID:** `SYMBOL-b46d8a7974619098` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:131–135`

```dart
test('ns1_settings_page_pouziva_nastaveni_seznam_2026_10_29', () {
```

**Účel:** Hlídá, že stránka Nastavení používá `NastaveniSeznam`.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** `settings_page.dart` obsahuje `child: NastaveniSeznam(`.

**Vedlejší účinky:** Čtení souboru aplikace jako textu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Synchronní test.

<a id="symbol-efd87a96e1b5f5da"></a>
### `main.@group:1`

**ID:** `SYMBOL-efd87a96e1b5f5da` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:137–192`

```dart
group('Menu pod „+"', () {
```

**Účel:** Skupina Menu pod plovoucím tlačítkem.

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 1 test; celkem 1 případ.

**Postup:** `setUp` zaregistruje náhrady přihlášení a nastavení v `GetIt`, `tearDown` `GetIt` vyprázdní. Lokální funkce `menuApp` sestaví router s Menu v shellu a stránkou Nastavení. Zaregistruje jeden widgetový test.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění `GetIt`.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ji `main`.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-37e6dd233bfab0c9"></a>
### `main.@group:1.@testWidgets:1`

**ID:** `SYMBOL-37e6dd233bfab0c9` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/ns1_nastaveni_scroll_menu_2026_10_29_test.dart:165–191`

```dart
testWidgets('menu_nastaveni_v_horni_liste_mimo_fab_2026_10_29', (tester) async {
```

**Účel:** Hlídá ikonu Nastavení v horní liště Menu mimo plovoucí tlačítko.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Na vysokém plátně má Menu ikonu `menu_appbar_settings`, která se nepřekrývá s plovoucím tlačítkem; řádek „Nastavení“ v seznamu zůstává; klepnutí na ikonu otevře stránku Nastavení.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main.@group:1`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; čas posouvá `pumpAndSettle`.

## Soubor `mobile/test/presentation/settings/smazani_uctu_upozorneni_2026_10_28_test.dart`

Soubor má 287 řádků (SHA-256 obsahu v LF `bf0ab6a976954ca99f2eb1c1b18a30171939d5b1d6b5886baae4b07d42c6a047`). Přidal ho commit `33b4afe80` (28. 10. 2026), další 2 commity ho měnily do `fce204a8b` (5. 11. 2026). Vznikl spolu s varováním a nabídkou exportu při smazání účtu; další commity doplnily čekání na skutečné čtení a nabídku úklidu po smazání. Importuje náhrady z `my_data_page_test.dart`. Definic: 7. Testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře od `33b4afe80` (28. 10. 2026), naposledy změněný v `fce204a8b` (5. 11. 2026); testy nejsou součástí APK. Hlídané chování obsahuje každé APK od 1.44.0+58 (`d8a1bf1c4`), tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-45dcf26214f41193"></a>
### `_PadajiciDb`

**ID:** `SYMBOL-45dcf26214f41193` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/settings/smazani_uctu_upozorneni_2026_10_28_test.dart:40–53`

```dart
class _PadajiciDb extends AppDatabase {
```

**Účel:** Databáze, ze které nejde přečíst počet neodeslaných ani karanténa.

**Vstupy:** Žádné.

**Výstup:** Třída odvozená z `AppDatabase` (paměťová).

**Postup:** `pocetNeodeslanych` a `radkyKaranteny` vyhodí chybu disku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Obě metody vždy vyhodí `StateError`.

**Volající a návaznosti:** Test selhání počtů.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-3448b4e9d2b68c23"></a>
### `_PadajiciDb.new`

**ID:** `SYMBOL-3448b4e9d2b68c23` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/settings/smazani_uctu_upozorneni_2026_10_28_test.dart:41–41`

```dart
_PadajiciDb() : super.forTesting(NativeDatabase.memory());
```

**Účel:** Konstruktor padající databáze.

**Vstupy:** Žádné.

**Výstup:** Instance `_PadajiciDb`.

**Postup:** Předá rodiči paměťovou databázi `NativeDatabase.memory()`.

**Vedlejší účinky:** Otevře paměťovou databázi.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test selhání počtů.

**Čas a souběh:** Synchronní.

<a id="symbol-0dbe8f3ca163c873"></a>
### `_PadajiciDb.pocetNeodeslanych`

**ID:** `SYMBOL-0dbe8f3ca163c873` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/settings/smazani_uctu_upozorneni_2026_10_28_test.dart:44–48`

```dart
Future<PocetNeodeslanych> pocetNeodeslanych({
```

**Účel:** Napodobí selhání čtení počtu neodeslaných.

**Vstupy:** Volitelné předvolby a složka Syai.

**Výstup:** Nic; vždy chyba.

**Postup:** Vyhodí `StateError` s textem chyby disku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vždy vyhodí `StateError`.

**Volající a návaznosti:** Varování před smazáním účtu.

**Čas a souběh:** Asynchronní.

<a id="symbol-93443e2162789d8e"></a>
### `_PadajiciDb.radkyKaranteny`

**ID:** `SYMBOL-93443e2162789d8e` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/settings/smazani_uctu_upozorneni_2026_10_28_test.dart:51–52`

```dart
Future<List<Map<String, Object?>>> radkyKaranteny() async =>
```

**Účel:** Napodobí selhání čtení karantény.

**Vstupy:** Žádné.

**Výstup:** Nic; vždy chyba.

**Postup:** Vyhodí `StateError` s textem chyby disku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vždy vyhodí `StateError`.

**Volající a návaznosti:** Varování před smazáním účtu.

**Čas a souběh:** Asynchronní.

<a id="symbol-44332585d8174382"></a>
### `main`

**ID:** `SYMBOL-44332585d8174382` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/settings/smazani_uctu_upozorneni_2026_10_28_test.dart:55–287`

```dart
void main() {
```

**Účel:** Registrační kořen testů varování a nabídky exportu při smazání účtu (28. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 2 testy; celkem 2 případy.

**Postup:** Inicializuje testovací vazbu Flutteru a vypne varování drift o více databázích. `setUp` nastaví aktivní účet a testovací server, náhradu API subjektu údajů a přihlášení (z `my_data_page_test.dart`) a dočasnou složku Syai; `tearDown` je uklidí a zavře databázi. Lokální funkce `zachrana` zapíše soubor odložené fronty Syai se zadaným počtem syntetických měření, `dobehni` nechá doběhnout skutečné čtení a zápis (volitelně čeká na widget), `otevri` zobrazí stránku Moje data a `text` přečte text widgetu podle klíče. Zaregistruje dva widgetové testy. Úvodní komentář uvádí, že varování dřív nejmenovalo neodeslané záznamy ani odloženou frontu Syai, nemělo tlačítko exportu a při selhání počtů nabídku potichu přeskočilo. Konstanta `_server` je syntetická adresa na vyhrazené doméně.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění předvolby, `GetIt`, testovací konfiguraci a dočasnou složku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-7f55b3f22f56b81e"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-7f55b3f22f56b81e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/smazani_uctu_upozorneni_2026_10_28_test.dart:152–254`

```dart
testWidgets('smazani_uctu_varovani_ukaze_pocty_export_i_frontu_syai_a_smaze_jen_vyjmenovane_2026_10_28', (tester) async {
```

**Účel:** Hlídá varování s počty, export a smazání jen vyjmenovaného.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Jedna neodeslaná dávka a odložená fronta Syai: nejdřív nabídka uložení fronty, pak varování s počtem neodeslaných, počtem hodnot Syai, větou, že aplikace po smazání nabídne kopii, a větou o nevratnosti. Varování nabídne export ZIP a export neodeslaných; export neodeslaných otevře stávající dialog bez uvolnění dat z telefonu a vrátí se. Po opsání slova a hesla se účet smaže jednou; potom se ukáže nabídka úklidu a volba „Nechat“ ponechá obě fronty včetně té, která přibyla po varování.

**Vedlejší účinky:** Mění paměťovou databázi a dočasnou složku.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; skutečné čtení a zápis v `runAsync`.

<a id="symbol-85330301d833feea"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-85330301d833feea` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/settings/smazani_uctu_upozorneni_2026_10_28_test.dart:256–286`

```dart
testWidgets('smazani_uctu_selhani_poctu_rekne_nevime_2026_10_28', (tester) async {
```

**Účel:** Hlídá, že selhání počtů řekne „nevíme“.

**Vstupy:** `WidgetTester` od testovacího frameworku; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** S `_PadajiciDb` a neznámou složkou Syai se varování ukáže a u neodeslaných, karantény i Syai řekne „nevíme“ a export neodeslaných nabídne pro jistotu; export pak ukáže zprávu, že uložit nejde. Účet se nesmaže.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní widgetový test; skutečné čtení a zápis v `runAsync`.

## Soubor `mobile/test/presentation/utils/vymena_naplne_jiny_typ_2026_10_28_test.dart`

Soubor má 224 řádků (SHA-256 obsahu v LF `dc1611c316c7759b05d1298e975d27e29fbe81c9311eb143bec462f06d13213b`). Přidal ho commit `e5757a7f0` (27. 10. 2026) a naposledy ho změnil `534d2f78a` (29. 10. 2026). Vznikl jako test chování importu skenu pera; druhý commit doplnil párování přes hranici minuty bez porovnání typu. Definic: 7. Testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře od `e5757a7f0` (27. 10. 2026), naposledy změněný v `534d2f78a` (29. 10. 2026); testy nejsou součástí APK. Hlídané chování obsahuje už nejstarší APK v mapě vydání, 1.41.0+55 (`394e4106b`), a každé další, tedy i APK 1.46.2+62 (`7b0b6e029`, nainstalované 17. 11. 2026) a APK 1.47.0+63 (`527494428`, nainstalované, instalace nahlášena 19. 11. 2026); u majitele je od 20. 11. 2026 APK 1.48.1+65 (`9b125e0a2`) se stejným kódem aplikace jako APK 1.48.0+64 (`9d7fd1cac`, nainstalované 19. 11. 2026).

<a id="symbol-6b8fa6f1044ccba9"></a>
### `_t`

**ID:** `SYMBOL-6b8fa6f1044ccba9` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/utils/vymena_naplne_jiny_typ_2026_10_28_test.dart:29–29`

```dart
DateTime _t(int h, int m, int s) => DateTime.utc(2026, 10, 28, h, m, s);
```

**Účel:** Vrátí čas dne testu v UTC.

**Vstupy:** Hodina, minuta, sekunda.

**Výstup:** `DateTime` v UTC pevného dne.

**Postup:** `DateTime.utc` s pevným datem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy tohoto souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-d887380c2a7b6655"></a>
### `_davka`

**ID:** `SYMBOL-d887380c2a7b6655` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/utils/vymena_naplne_jiny_typ_2026_10_28_test.dart:31–51`

```dart
InsulinDose _davka(DateTime ts, double u, {
```

**Účel:** Sestaví syntetickou dávku z paměti pera.

**Vstupy:** Čas, počet jednotek, typ a jméno inzulínu a volitelný podtyp.

**Výstup:** `InsulinDose` ze zdroje pera se syntetickým sériovým číslem a klíčem idempotence.

**Postup:** Klíč idempotence spočítá `NovoPen6NfcDriver.idempotencyKeyFor` z čísla pera, času a jednotek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy tohoto souboru.

**Čas a souběh:** Synchronní, čistá funkce.

<a id="symbol-a8dd5ce0e003b701"></a>
### `main`

**ID:** `SYMBOL-a8dd5ce0e003b701` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/utils/vymena_naplne_jiny_typ_2026_10_28_test.dart:53–224`

```dart
void main() {
```

**Účel:** Registrační kořen testů načtení pera po výměně náplně s jiným typem inzulínu (28. 10. 2026).

**Vstupy:** Bez parametrů.

**Výstup:** Zaregistruje 4 testy; celkem 4 případy.

**Postup:** `setUp` otevře paměťovou databázi, `tearDown` ji zavře. Lokální funkce `naskenuj` volá `importPenScanDoses` a `radky` přečte dávky dne testu. Zaregistruje čtyři testy. Úvodní komentář uvádí projektové očekávání: staré dávky si po výměně náplně nechají původní typ, nový typ dostane jen nová dávka; `importPenScanDoses` se nemění (identita dávky je pero, minuta a jednotky, typ v ní není). Záložní párování v okně kolem hranice minuty typ neporovnává. Konstanta `_serial` je syntetické číslo pera.

**Vedlejší účinky:** Registrace; `setUp`/`tearDown` mění paměťovou databázi.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace; testy běží až potom.

<a id="symbol-082be43aa8f7bd6b"></a>
### `main.@test:1`

**ID:** `SYMBOL-082be43aa8f7bd6b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/utils/vymena_naplne_jiny_typ_2026_10_28_test.dart:76–112`

```dart
test('vymena_naplne_novorapid_na_fiasp_stare_davky_si_nechaji_typ_2026_10_28', () async {
```

**Účel:** Hlídá výměnu rychlého inzulínu za jiný rychlý.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První sken uloží tři dávky. Druhý sken po přepnutí typu vrátí staré dávky posunuté o sekundu a jednu novou: nová je jedna a tři jsou známé, v databázi jsou čtyři řádky; staré si nechají původní jméno a podtyp, nová má nový.

**Vedlejší účinky:** Zapisuje do paměťové databáze.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-d6a1a0f6b9b02ba8"></a>
### `main.@test:2`

**ID:** `SYMBOL-d6a1a0f6b9b02ba8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/utils/vymena_naplne_jiny_typ_2026_10_28_test.dart:114–135`

```dart
test('vymena_naplne_rychly_na_bazal_presny_klic_typ_nemeni_2026_10_28', () async {
```

**Účel:** Hlídá přepnutí z rychlého na bazální se stejnou minutou.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Staré dávky se stejným klíčem jsou známé a typ se jim nepřepíše: čtyři řádky, tři dál rychlé a jedna nová bazální.

**Vedlejší účinky:** Zapisuje do paměťové databáze.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-b970edceed4f3ed6"></a>
### `main.@test:3`

**ID:** `SYMBOL-b970edceed4f3ed6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/utils/vymena_naplne_jiny_typ_2026_10_28_test.dart:141–182`

```dart
test('k_run_1_rychly_na_bazal_pres_hranici_minuty_bez_zdvojeni_2026_10_29', () async {
```

**Účel:** Hlídá přepnutí z rychlého na bazální přes hranici minuty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** První stará dávka po posunu o sekundu spadne do další minuty (jiný klíč); záložní párování ji přesto pozná. Nová je jedna, známé tři, řádky čtyři, staré dávky zůstanou rychlé s původním jménem a původním časem a `IobCalculator.calculateIobPresne` dá stejný výsledek jako před druhým skenem (bez zdvojení).

**Vedlejší účinky:** Zapisuje do paměťové databáze.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).

<a id="symbol-f68f67fe198e51bc"></a>
### `main.@test:4`

**ID:** `SYMBOL-f68f67fe198e51bc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/utils/vymena_naplne_jiny_typ_2026_10_28_test.dart:184–223`

```dart
test('k_run_1_bazal_na_rychly_pres_hranici_minuty_iob_nezdvojeny_2026_10_29', () async {
```

**Účel:** Hlídá přepnutí z bazálního na rychlý přes hranici minuty.

**Vstupy:** Bez parametrů; proměnné z uzavírající registrace.

**Výstup:** Výsledek kontrol `expect`; test projde, nebo selže.

**Postup:** Nová rychlá dávka je jedna, řádky čtyři, tři staré zůstanou bazální; výsledek `calculateIobPresne` nad všemi řádky je stejný jako nad samotnou novou dávkou (bazál se do něj nezapočítá dvakrát).

**Vedlejší účinky:** Zapisuje do paměťové databáze.

**Chyby a meze:** Nesplněné očekávání test ukončí chybou. Při dokumentování nevykonáno (`NOT_EXECUTED`).

**Volající a návaznosti:** Registruje ho `main`; spouští testovací běh Flutteru.

**Čas a souběh:** Asynchronní test (`async`).
