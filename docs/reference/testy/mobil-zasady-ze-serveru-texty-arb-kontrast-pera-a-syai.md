# Testy mobilu: zásady ze serveru, texty z ARB, kontrast ikony pera a obnova stránky Syai

[Reference](../README.md) · [Zásady ochrany dat v aplikaci](../mobile/zasady-ochrany-dat.md) · [Texty mimo widgety](../mobile/texty-mimo-widgety.md)

Čtyři testové moduly z commitu `8f1f03814` (17. 11. 2026): zásady ochrany osobních údajů ze serveru (parsování, klient, dialog a záložní text), texty přesunuté do ARB a jejich nezměněná česká podoba, kontrast ikony „hotovo“ po načtení pera ve světlém režimu a obnova stránky Syai po návratu z pozadí (bod Z7-5). Textové testy zdroje (kontrast pera a stránka Syai) čtou soubory aplikace jako text a widget nestaví.

**Platnost:** Testový kód repozitáře od `8f1f03814` (17. 11. 2026); testy nejsou součástí APK. Hlídané chování má APK 1.47.0+63 (sestaveno 17. 11. 2026 z `527494428`, nainstalováno, instalace nahlášena 19. 11. 2026); APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 ho nemá.

Stránka popisuje 49 definic: pomocné třídy a funkce, registrační kořeny `main`, skupiny a jednotlivé registrace testů. Anonymní funkce uvnitř testů jsou součástí karty testu. Zdroje byly přečteny celé na HEAD `828e9871a` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení.

## Soubor `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart`

Soubor má 293 řádků (SHA-256 obsahu v LF `aab3c912347c79231c083f4657f298d7901ad21542f6275c83b5afb4ccf08567`) a přidal ho commit `8f1f03814` (17. 11. 2026). Konstanta `_platne` nese syntetickou platnou odpověď (dva oddíly, syntetický správce s adresou na doméně `.invalid`). Testy celkem: 4 + 3 + 6 widgetových + 3 (cyklus) + 1 = 17 případů.

**Platnost:** Testový kód repozitáře od `8f1f03814` (17. 11. 2026); testy nejsou součástí APK. Hlídané chování má APK 1.47.0+63 (sestaveno 17. 11. 2026 z `527494428`, nainstalováno, instalace nahlášena 19. 11. 2026); APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 ho nemá.

<a id="symbol-167f482b86850513"></a>
### `_Adapter`

**ID:** `SYMBOL-167f482b86850513` · **Druh:** třída · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:31–61`

```dart
class _Adapter implements HttpClientAdapter {
```

**Účel:** Náhradní HTTP adaptér Dio, který vrátí pevnou odpověď a zapamatuje si poslední požadavek.

**Vstupy:** Pole `status`, `telo`, `posledni`.

**Výstup:** Třída implementující `HttpClientAdapter`.

**Postup:** Viz `fetch`.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada, ne skutečný server.

**Volající a návaznosti:** `_klient`.

**Čas a souběh:** Stav po dobu testu.

<a id="symbol-c844f69f9e791175"></a>
### `_Adapter.new`

**ID:** `SYMBOL-c844f69f9e791175` · **Druh:** konstruktor · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:32–32`

```dart
_Adapter(this.status, this.telo);
```

**Účel:** Konstruktor adaptéru.

**Vstupy:** `status`, `telo`.

**Výstup:** Instance.

**Postup:** Přiřadí pole.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_klient`.

**Čas a souběh:** Synchronní.

<a id="symbol-3ef3d5142399c242"></a>
### `_Adapter.fetch`

**ID:** `SYMBOL-3ef3d5142399c242` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:38–57`

```dart
Future<ResponseBody> fetch(RequestOptions options, Stream<Uint8List>? requestStream, Future<void>? cancelFuture) async
```

**Účel:** Vrátí připravenou odpověď.

**Vstupy:** `options`, `requestStream`, `cancelFuture`.

**Výstup:** `Future<ResponseBody>`.

**Postup:** Uloží `options` do `posledni`. Při `status == 0` vyhodí `DioException.connectionError` (simulace výpadku spojení), jinak vrátí tělo se stavem a hlavičkou `application/json`.

**Vedlejší účinky:** Zápis do `posledni`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dio při `nacti`.

**Čas a souběh:** Asynchronní.

<a id="symbol-81e4a1d835c93f99"></a>
### `_Adapter.close`

**ID:** `SYMBOL-81e4a1d835c93f99` · **Druh:** metoda · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:60–60`

```dart
void close({bool force = false}) {}
```

**Účel:** Prázdné zavření adaptéru.

**Vstupy:** `force`.

**Výstup:** void.

**Postup:** Nic nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dio.

**Čas a souběh:** Synchronní.

<a id="symbol-b77450cc86217741"></a>
### `_klient`

**ID:** `SYMBOL-b77450cc86217741` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:63–68`

```dart
(ZasadyOchranyDatApiClient, _Adapter) _klient(int status, String telo) {
```

**Účel:** Sestaví klienta zásad nad náhradním adaptérem.

**Vstupy:** `status`, `telo`.

**Výstup:** Dvojice `(ZasadyOchranyDatApiClient, _Adapter)`.

**Postup:** Vytvoří `Dio` se syntetickou adresou na doméně `.invalid` a adaptérem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy klienta.

**Čas a souběh:** Synchronní.

<a id="symbol-df59111e8d139be8"></a>
### `_wrap`

**ID:** `SYMBOL-df59111e8d139be8` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:70–75`

```dart
Widget _wrap(Widget w, {String jazyk = 'cs'}) => MaterialApp(
```

**Účel:** Obalí widget aplikací s lokalizacemi.

**Vstupy:** `w`, pojmenovaný `jazyk` (výchozí `cs`).

**Výstup:** `MaterialApp` s jazykem, delegáty `AppLocalizations` a posouvatelným `Scaffold`.

**Postup:** Výrazová funkce.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy obsahu dialogu.

**Čas a souběh:** Synchronní.

<a id="symbol-c244835a34ab8475"></a>
### `_arb`

**ID:** `SYMBOL-c244835a34ab8475` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:77–79`

```dart
Map<String, dynamic> _arb(String jazyk) =>
```

**Účel:** Načte soubor ARB daného jazyka jako mapu.

**Vstupy:** `jazyk`.

**Výstup:** `Map<String, dynamic>`.

**Postup:** Synchronně přečte `lib/l10n/app_<jazyk>.arb` relativně k pracovnímu adresáři testu a dekóduje JSON.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí výjimku a test selže.

**Volající a návaznosti:** Skupina záložního textu.

**Čas a souběh:** Synchronní.

<a id="symbol-ea3adcd1f98b8cc1"></a>
### `main`

**ID:** `SYMBOL-ea3adcd1f98b8cc1` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:81–293`

```dart
void main() {
```

**Účel:** Registrační kořen testů zásad ze serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace čtyř skupin.

**Postup:** Postupně zaregistruje skupiny parsování odpovědi, klienta, obsahu dialogu a záložního textu.

**Vedlejší účinky:** Registrace v testovacím frameworku.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-2b793ad907e10e3e"></a>
### `main.@group:1`

**ID:** `SYMBOL-2b793ad907e10e3e` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:82–124`

```dart
group('parsování odpovědi', () {
```

**Účel:** Skupina „parsování odpovědi“.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace čtyř testů.

**Postup:** Zaregistruje testy funkce `zasadyZOdpovedi` a `jazykZasad`.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-34aa8103694ba777"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-34aa8103694ba777` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:83–94`

```dart
test('platná odpověď ⇒ všechna pole', () {
```

**Účel:** Hlídá převzetí všech polí platné odpovědi.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Ze syntetické odpovědi `_platne` ověří verzi, jazyk, datum, název, dva oddíly, nadpis a text prvního oddílu a jméno i e-mail správce.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní test.

<a id="symbol-b7f57dec1ec4445d"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-b7f57dec1ec4445d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:96–103`

```dart
test('správce null ⇒ null (nic se nevymýšlí)', () {
```

**Účel:** Hlídá, že chybějící správce zůstane `null`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Odpověď s `controller_name` a `controller_email` = `null` dá obě pole `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní test.

<a id="symbol-230c1e5e7e66284b"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-230c1e5e7e66284b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:105–116`

```dart
test('chybí povinné pole / žádná sekce ⇒ null (= chyba, ⛔ prázdné zásady)',
```

**Účel:** Hlídá, že chybějící povinné pole nebo prázdný seznam oddílů dá `null` (chybu), ne prázdné zásady.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Postupně odebere `title`, `version`, `updated` a `sections`; každá varianta musí dát `null`. Totéž prázdný seznam oddílů, řetězec místo mapy a `null`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní test.

<a id="symbol-86b3b183d76b6d26"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-86b3b183d76b6d26` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:118–123`

```dart
test('jazyk dotazu jen cs / en / sk, jinak cs', () {
```

**Účel:** Hlídá jazyk dotazu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** `en`, `sk` a `cs` zůstanou, `de` se změní na `cs`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní test.

<a id="symbol-e8bead0999d20397"></a>
### `main.@group:2`

**ID:** `SYMBOL-e8bead0999d20397` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:126–149`

```dart
group('klient GET /api/v1/app/privacy', () {
```

**Účel:** Skupina „klient GET /api/v1/app/privacy“.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace tří testů.

**Postup:** Zaregistruje testy `ZasadyOchranyDatApiClient.nacti`.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-a485222a6099813c"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-a485222a6099813c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:127–134`

```dart
test('200 ⇒ načteno, posílá ?lang=', () async {
```

**Účel:** Hlídá úspěšné načtení a parametr jazyka.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Stav 200 s platnou odpovědí a jazyk `sk`: výsledek `nacteno`, správný název, cesta požadavku `/api/v1/app/privacy` a parametr `lang` = `sk`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:2.

**Čas a souběh:** Asynchronní test.

<a id="symbol-e071638b3355baa2"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-e071638b3355baa2` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:136–139`

```dart
test('404 (starší server) ⇒ serverNeposkytuje', () async {
```

**Účel:** Hlídá, že 404 znamená starší server bez endpointu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Stav 404 dá `serverNeposkytuje`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:2.

**Čas a souběh:** Asynchronní test.

<a id="symbol-cc88de3c6b524223"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-cc88de3c6b524223` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:141–148`

```dart
test('500 / bez spojení / rozbitá odpověď ⇒ nedostupné', () async {
```

**Účel:** Hlídá, že ostatní selhání znamenají nedostupné zásady.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Stav 500, simulovaný výpadek spojení (stav 0) a odpověď jen s názvem dají `nedostupne`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:2.

**Čas a souběh:** Asynchronní test.

<a id="symbol-b3314ae64e95995d"></a>
### `main.@group:3`

**ID:** `SYMBOL-b3314ae64e95995d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:151–260`

```dart
group('obsah dialogu', () {
```

**Účel:** Skupina „obsah dialogu“.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace šesti widgetových testů.

**Postup:** Zaregistruje testy widgetu `ZasadyOchranyDatObsah` s testovací funkcí `nacti`.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-1f641abf6a53ad8c"></a>
### `main.@group:3.@testWidgets:1`

**ID:** `SYMBOL-1f641abf6a53ad8c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:152–162`

```dart
testWidgets('načítání ⇒ indikátor', (tester) async {
```

**Účel:** Hlídá zobrazení načítání.

**Vstupy:** `tester`.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** S načtením zpožděným o sekundu je vidět klíč `zasady_nacitani` a text „Načítám zásady ze serveru…“; test pak posune čas o 2 s.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:3.

**Čas a souběh:** Widgetový test s posunem času.

<a id="symbol-6a895cd9eed691d0"></a>
### `main.@group:3.@testWidgets:2`

**ID:** `SYMBOL-6a895cd9eed691d0` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:164–187`

```dart
testWidgets('načteno ⇒ název, sekce, správce, verze a datum',
```

**Účel:** Hlídá zobrazení načtených zásad.

**Vstupy:** `tester`.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Testovací `nacti` zaznamená jazyk (`cs`) a vrátí platné zásady; na obrazovce jsou název, nadpis i text oddílu, „Správce osobních údajů“, jméno a e-mail správce, „Verze 1.0.0“ a rok 2026 a není klíč chyby.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:3.

**Čas a souběh:** Widgetový test.

<a id="symbol-c50a15635592c0f5"></a>
### `main.@group:3.@testWidgets:3`

**ID:** `SYMBOL-c50a15635592c0f5` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:189–201`

```dart
testWidgets('bez správce ⇒ sekce správce se neukáže', (tester) async {
```

**Účel:** Hlídá, že bez správce se oddíl správce neukáže.

**Vstupy:** `tester`.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Zásady bez jména a e-mailu: text „Správce osobních údajů“ chybí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:3.

**Čas a souběh:** Widgetový test.

<a id="symbol-a1fe9c86a922d9e6"></a>
### `main.@group:3.@testWidgets:4`

**ID:** `SYMBOL-a1fe9c86a922d9e6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:203–217`

```dart
testWidgets('404 ⇒ viditelný důvod „starší server" + záloha + znovu',
```

**Účel:** Hlídá viditelný důvod u staršího serveru, záložní text a tlačítko opakování.

**Vstupy:** `tester`.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Stav `serverNeposkytuje`: zobrazí se věta o starší verzi serveru, záložní text s „provozovatel serveru“ a klíč `zasady_znovu`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:3.

**Čas a souběh:** Widgetový test.

<a id="symbol-7c015676dc394d97"></a>
### `main.@group:3.@testWidgets:5`

**ID:** `SYMBOL-7c015676dc394d97` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:219–241`

```dart
testWidgets('bez spojení ⇒ jiný důvod; „Zkusit znovu" načte znovu',
```

**Účel:** Hlídá jiný důvod bez spojení a opakování načtení.

**Vstupy:** `tester`.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** První pokus vrátí `nedostupne` (text „nepodařilo načíst ze serveru“), klepnutí na `zasady_znovu` spustí druhý pokus, který vrátí platné zásady; počet pokusů je 2 a zobrazí se název.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:3.

**Čas a souběh:** Widgetový test.

<a id="symbol-8e35987928dde6cc"></a>
### `main.@group:3.@testWidgets:6`

**ID:** `SYMBOL-8e35987928dde6cc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:243–259`

```dart
testWidgets('anglicky ⇒ dotaz lang=en a anglický důvod chyby',
```

**Účel:** Hlídá angličtinu.

**Vstupy:** `tester`.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Aplikace v jazyce `en`: testovací `nacti` dostane `en` a zobrazí se anglický důvod chyby („could not be loaded from the server“).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:3.

**Čas a souběh:** Widgetový test.

<a id="symbol-e6070e9001beef9d"></a>
### `main.@group:4`

**ID:** `SYMBOL-e6070e9001beef9d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:262–292`

```dart
group('záloha privacyPolicyText (cs / en / sk)', () {
```

**Účel:** Skupina „záloha privacyPolicyText (cs / en / sk)“.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace testů.

**Postup:** V cyklu přes tři jazyky zaregistruje jeden test na jazyk a potom jeden společný test cesty.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-ad179f38725d68e8"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-ad179f38725d68e8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:269–282`

```dart
test('$j: krátký pravdivý text, cesta do Menu, bez starých tvrzení', () {
```

**Účel:** Hlídá krátký záložní text `privacyPolicyText` v každém jazyce.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Registrace v cyklu (tři případy `cs`, `en`, `sk`). Text z ARB musí obsahovat cestu do Menu k oddílu Moje data a účet v daném jazyce, mít méně než 500 znaků a neobsahovat zastaralá tvrzení ani zmínku „SQLCipher“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:4 (cyklus přes jazyky).

**Čas a souběh:** Synchronní test.

<a id="symbol-7e213d729f132a84"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-7e213d729f132a84` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/zasady_ochrany_dat_ze_serveru_2026_11_17_test.dart:285–291`

```dart
test('cesta z textu opravdu existuje (Nastavení + Moje data a účet)', () {
```

**Účel:** Hlídá, že cesta v záložním textu odpovídá skutečným názvům v ARB.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Pro každý jazyk musí cesta obsahovat hodnoty klíčů `settingsTitle` a `myDataTitle`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:4.

**Čas a souběh:** Synchronní test.


## Soubor `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart`

Soubor má 160 řádků (SHA-256 obsahu v LF `eaf661c2130017c4310dbf4248e1d0b688f0cc11bed71119893e5d3d8ab8b850`) a přidal ho commit `8f1f03814` (17. 11. 2026). Konstanty `_noveKlice` (seznam 72 klíčů přesunutých do ARB, mimo jiné texty jídla, korekce, LibreLinkUp, připomínek a zásad) a `_placeholder` (regulární výraz zástupců `{jméno}`). Testy celkem 9 případů.

**Platnost:** Testový kód repozitáře od `8f1f03814` (17. 11. 2026); testy nejsou součástí APK. Hlídané chování má APK 1.47.0+63 (sestaveno 17. 11. 2026 z `527494428`, nainstalováno, instalace nahlášena 19. 11. 2026); APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 ho nemá.

<a id="symbol-2621626412d37db1"></a>
### `_arb`

**ID:** `SYMBOL-2621626412d37db1` · **Druh:** funkce · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:22–24`

```dart
Map<String, dynamic> _arb(String jazyk) =>
```

**Účel:** Načte soubor ARB daného jazyka jako mapu.

**Vstupy:** `jazyk`.

**Výstup:** `Map<String, dynamic>`.

**Postup:** Synchronně přečte `lib/l10n/app_<jazyk>.arb` a dekóduje JSON.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyhodí výjimku.

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní.

<a id="symbol-f6aae73b29a15212"></a>
### `main`

**ID:** `SYMBOL-f6aae73b29a15212` · **Druh:** funkce · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:60–160`

```dart
void main() {
```

**Účel:** Registrační kořen testů textů přesunutých do ARB.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace testů a skupin.

**Postup:** Načte ARB `cs`, `en`, `sk` a české překlady `lookupAppLocalizations(Locale("cs"))`, pak zaregistruje tři testy a dvě skupiny.

**Vedlejší účinky:** Čtení souborů ARB při registraci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-fe12ee3b7998b691"></a>
### `main.@test:1`

**ID:** `SYMBOL-fe12ee3b7998b691` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:66–78`

```dart
test('nové klíče jsou ve všech třech ARB se stejnými zástupci', () {
```

**Účel:** Hlídá, že každý nový klíč je ve všech třech ARB se stejnými zástupnými proměnnými.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Pro každý klíč seznamu `_noveKlice` ověří, že je ve všech třech jazycích textem a že množina zástupců `{…}` v `en` a `sk` je stejná jako v `cs`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní test.

<a id="symbol-adfe1cf13fde76c1"></a>
### `main.@test:2`

**ID:** `SYMBOL-adfe1cf13fde76c1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:80–86`

```dart
test('en se liší od cs (opravdu přeloženo) u textových klíčů', () {
```

**Účel:** Hlídá, že anglické texty jsou opravdu přeložené.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Pro každý nový klíč kromě `sensorReminderTitleMulti` a `privacyRetry` se `en` musí lišit od `cs`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Totožnost slovenského textu s českým se nekontroluje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní test.

<a id="symbol-1d395ef47609e1e7"></a>
### `main.@group:1`

**ID:** `SYMBOL-1d395ef47609e1e7` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:88–128`

```dart
group('cs = dosavadní česká podoba (byte po bytu)', () {
```

**Účel:** Skupina „cs = dosavadní česká podoba (byte po bytu)“.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace tří testů.

**Postup:** Zaregistruje testy shody českých textů s dřívějšími konstantami a helpery.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-586214b56c126423"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-586214b56c126423` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:89–98`

```dart
test('konstanty', () {
```

**Účel:** Hlídá, že české ARB texty jsou shodné s dřívějšími konstantami.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Porovná české překlady s konstantami `kBolusZeroDoseFallback`, `kUsdaVlakninaText`, `kKorekcniCilNadpis`, `kKorekcniCilZdroj`, `kNeplatneCisloHlaska`, `WizardCubit.lluPatientChoiceCancelled` a s textem „Senzor“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní test.

<a id="symbol-c0defc6038847e0d"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-c0defc6038847e0d` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:100–114`

```dart
test('helpery bez l10n = česky jako dřív', () {
```

**Účel:** Hlídá, že helpery bez předaných překladů vracejí česky totéž co dřív.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Se syntetickými čísly ověří přesné české znění `korekceRadekText` (s cílem i bez něj), `MealInsightCard.textZaporneHistorie` a `korekcniCilPopis`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Ověřuje text, ne výpočet; čísla jsou jen vstup pro skládání věty. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní test.

<a id="symbol-d3440711755bccb4"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-d3440711755bccb4` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:116–127`

```dart
test('notifikace: česká znění beze změny', () {
```

**Účel:** Hlídá česká znění notifikací.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Ověří přesné české texty `needleReminderBody`, `sensorReminderTitleDays`, `sensorReminderTitleMulti` a `doseFromNotificationNotSavedBody` se syntetickými vstupy.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní test.

<a id="symbol-cdee906e548f65d1"></a>
### `main.@test:3`

**ID:** `SYMBOL-cdee906e548f65d1` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:130–136`

```dart
test('helpery s l10n en ⇒ anglicky', () {
```

**Účel:** Hlídá, že helpery s anglickými překlady vracejí angličtinu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** S `AppLocalizations` pro `en` ověří anglický text `korekceRadekText` a popisky `SensorSessionService.labelFor` (bez typu „Sensor“, pro `syai_tag` „Syai Tag“).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní test.

<a id="symbol-886d1ffcb5f6b09c"></a>
### `main.@group:2`

**ID:** `SYMBOL-886d1ffcb5f6b09c` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:138–159`

```dart
group('l10nProNotifikace bez GetIt', () {
```

**Účel:** Skupina „l10nProNotifikace bez GetIt“.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace tří testů.

**Postup:** Zaregistruje testy zrcadla jazyka.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-7f0bc50516be224b"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-7f0bc50516be224b` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:139–141`

```dart
test('klíč zrcadla = SupplyMonitorService.kLangKey', () {
```

**Účel:** Hlídá shodu klíče zrcadla jazyka.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** `kZrcadloJazykaKlic` se rovná `SupplyMonitorService.kLangKey`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:2.

**Čas a souběh:** Synchronní test.

<a id="symbol-9db5f0807e12f477"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-9db5f0807e12f477` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:143–147`

```dart
test('bez zrcadla ⇒ čeština', () async {
```

**Účel:** Hlídá češtinu bez zrcadla.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** S prázdnými náhradními SharedPreferences vrátí `l10nProNotifikace` i `l10nBezKontextu` jazyk `cs`.

**Vedlejší účinky:** Náhradní hodnoty SharedPreferences.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:2.

**Čas a souběh:** Asynchronní test.

<a id="symbol-75b17ddf94a15cb8"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-75b17ddf94a15cb8` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/l10n/texty_z_arb_todo_l10n_2026_11_17_test.dart:149–158`

```dart
test('zrcadlo jazyka v prefs ⇒ ten jazyk; nepodporovaný ⇒ cs', () async {
```

**Účel:** Hlídá jazyk ze zrcadla a náhradu nepodporovaného jazyka.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Zrcadlo `sk` dá `sk`, zrcadlo `de` dá `cs`.

**Vedlejší účinky:** Náhradní hodnoty SharedPreferences.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:2.

**Čas a souběh:** Asynchronní test.


## Soubor `mobile/test/core/theme/pen_sken_hotovo_kontrast_2026_11_17_test.dart`

Soubor má 67 řádků (SHA-256 obsahu v LF `7c849419257fad3eae64f8d858043f0528ff7fa61890e2630afacf1ea69eb704`) a přidal ho commit `8f1f03814` (17. 11. 2026). Testy celkem 7 případů (1 + 4 + 1 + 1). Tmavý režim hlídá samostatný starší test barev tématu.

**Platnost:** Testový kód repozitáře od `8f1f03814` (17. 11. 2026); testy nejsou součástí APK. Hlídané chování má APK 1.47.0+63 (sestaveno 17. 11. 2026 z `527494428`, nainstalováno, instalace nahlášena 19. 11. 2026); APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 ho nemá.

<a id="symbol-bd7f9fc675a4a52e"></a>
### `_k`

**ID:** `SYMBOL-bd7f9fc675a4a52e` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/pen_sken_hotovo_kontrast_2026_11_17_test.dart:21–27`

```dart
double _k(Color a, Color b) {
```

**Účel:** Spočítá kontrastní poměr dvou barev.

**Vstupy:** `a`, `b` (`Color`).

**Výstup:** double.

**Postup:** Z relativních jasů (`computeLuminance`) vezme vyšší a nižší a vrátí `(hi + 0.05) / (lo + 0.05)`, tedy vzorec WCAG.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Průhlednost barev nezohledňuje.

**Volající a návaznosti:** Testy modulu.

**Čas a souběh:** Čistá funkce.

<a id="symbol-452014822bf70e1b"></a>
### `main`

**ID:** `SYMBOL-452014822bf70e1b` · **Druh:** funkce · **Zdroj:** `mobile/test/core/theme/pen_sken_hotovo_kontrast_2026_11_17_test.dart:29–67`

```dart
void main() {
```

**Účel:** Registrační kořen testů kontrastu ikony „hotovo“ po načtení pera.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace testů.

**Postup:** Připraví světlé barvy `GbColors.light` a čtyři světlé plochy (`surface`, `surface2`, `surface3`, `bg`) a zaregistruje testy; jeden test v cyklu přes plochy.

**Vedlejší účinky:** Registrace.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-2b0cee005ca1ea93"></a>
### `main.@test:1`

**ID:** `SYMBOL-2b0cee005ca1ea93` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/pen_sken_hotovo_kontrast_2026_11_17_test.dart:38–40`

```dart
test('původní #4ADE80 na světlé ploše < 4,5 : 1 (důvod opravy)', () {
```

**Účel:** Doloží důvod opravy: původní světlá zelená `SemanticColors.penSkenHotovo` má na světlé ploše kontrast pod 4,5 : 1.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Kontrast vůči `light.surface` musí být menší než 4,5.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní test.

<a id="symbol-9d66c6b3c8fd8593"></a>
### `main.@test:2`

**ID:** `SYMBOL-9d66c6b3c8fd8593` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/pen_sken_hotovo_kontrast_2026_11_17_test.dart:43–45`

```dart
test('světlý: gb.good na ${p.key} ≥ 4,5 : 1', () {
```

**Účel:** Hlídá kontrast `gb.good` na světlých plochách.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Registrace v cyklu (čtyři případy, jeden na plochu). Kontrast `light.good` vůči ploše musí být aspoň 4,5 : 1.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main (cyklus přes plochy).

**Čas a souběh:** Synchronní test.

<a id="symbol-5737ca186a281bb6"></a>
### `main.@test:3`

**ID:** `SYMBOL-5737ca186a281bb6` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/pen_sken_hotovo_kontrast_2026_11_17_test.dart:48–50`

```dart
test('odstín zůstává zelený (HSV 90–160°)', () {
```

**Účel:** Hlídá, že odstín zůstal zelený.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Odstín HSV barvy `light.good` musí být v rozsahu 90–160°.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní test.

<a id="symbol-bc1a1e5c0ed28bff"></a>
### `main.@test:4`

**ID:** `SYMBOL-bc1a1e5c0ed28bff` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/core/theme/pen_sken_hotovo_kontrast_2026_11_17_test.dart:52–66`

```dart
test('zdroj: světlý gb.good, tmavý původní token', () {
```

**Účel:** Hlídá ve zdroji, že ikona bere ve světlém režimu `gb.good` a v tmavém původní token.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Přečte `lib/presentation/utils/pen_scan_helper.dart` a regulárním výrazem vyžaduje výraz `context.gb.isDark ? SemanticColors.penSkenHotovo : context.gb.good`; přímé `color: SemanticColors.penSkenHotovo` tam být nesmí.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola zdroje; widget nestaví. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní test.


## Soubor `mobile/test/presentation/z7_5_syai_stranka_obnova_2026_11_17_test.dart`

Soubor má 33 řádků (SHA-256 obsahu v LF `2bbf7f1d796e78377dd574e66209212c7c9112dbe01049b0b93c61b87063545f`) a přidal ho commit `8f1f03814` (17. 11. 2026). Testy celkem 2 případy. Podle záhlaví jde jen o zobrazení; příjem hodnot ani alarmy se nemění.

**Platnost:** Testový kód repozitáře od `8f1f03814` (17. 11. 2026); testy nejsou součástí APK. Hlídané chování má APK 1.47.0+63 (sestaveno 17. 11. 2026 z `527494428`, nainstalováno, instalace nahlášena 19. 11. 2026); APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 ho nemá.

<a id="symbol-519d8017ecc53c65"></a>
### `main`

**ID:** `SYMBOL-519d8017ecc53c65` · **Druh:** funkce · **Zdroj:** `mobile/test/presentation/z7_5_syai_stranka_obnova_2026_11_17_test.dart:12–33`

```dart
void main() {
```

**Účel:** Registrační kořen testů obnovy stránky Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Registrace dvou testů.

**Postup:** Přečte zdroj `lib/presentation/pages/cgm/sensor_syai_page.dart` a zaregistruje dva textové testy.

**Vedlejší účinky:** Čtení souboru při registraci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-6c31a832a85b2deb"></a>
### `main.@test:1`

**ID:** `SYMBOL-6c31a832a85b2deb` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/z7_5_syai_stranka_obnova_2026_11_17_test.dart:16–24`

```dart
test('obnova po návratu z pozadí (resumed ⇒ _nacti)', () {
```

**Účel:** Hlídá ve zdroji, že se stránka Syai po návratu z pozadí načte znovu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Zdroj musí obsahovat `with WidgetsBindingObserver`, registraci a odregistraci pozorovatele a regulárním výrazem volání `_nacti()` ve větvi `AppLifecycleState.resumed`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Textová kontrola; stránku nestaví a příjem hodnot ani alarmy netestuje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní test.

<a id="symbol-def277d6cf560ffc"></a>
### `main.@test:2`

**ID:** `SYMBOL-def277d6cf560ffc` · **Druh:** registrace testu nebo skupiny · **Zdroj:** `mobile/test/presentation/z7_5_syai_stranka_obnova_2026_11_17_test.dart:26–32`

```dart
test('stejný 20s rytmus jako karta + zrušení časovače', () {
```

**Účel:** Hlídá stejný 20sekundový rytmus obnovy stránky a karty zapnutí Syai.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek expect; test projde, nebo selže.

**Postup:** Zdroj stránky musí obsahovat `Timer.periodic(const Duration(seconds: 20)` a zrušení `_obnova?.cancel()`; zdroj `lib/presentation/widgets/syai_zapnuti_karta.dart` stejný časovač.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní test.
