# Reference mobilních testů přihlášení

[Reference](../README.md) · [Vrstvy testů](../../vyvoj/testy-jidla-a-prihlaseni.md)

70 vlastních definic a callbacků dvou testových modulů U9 a U9-F1. Statický významový přezkum včetně mezí falešného serveru; tyto testové sady při tvorbě dokumentace nebyly spuštěny.

## Modul `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart`

<a id="symbol-2da0206f96f21052"></a>
### `_MockSecure`

**ID:** `SYMBOL-2da0206f96f21052` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:41`

```dart
class _MockSecure
```

Poskytne mocktail náhradu FlutterSecureStorage.

**Vstupy, výsledek, účinky a meze:** Prázdná Mock implementace; chování read/write/delete se doplní v_secure. Neprovádí skutečnou platformní operaci nebo šifrování.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-c221b351f1423c95"></a>
### `_secure`

**ID:** `SYMBOL-c221b351f1423c95` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:43`

```dart
_MockSecure _secure(Map<String, String> data)
```

Naváže secure-storage rozhraní na předanou mapu.

**Vstupy, výsledek, účinky a meze:** Map<String,String> data je sdílená s testem. Tři stuby čtou,zapisují a mažou named key; vrací mock. Jiné metody úložiště nejsou zde implementované.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-d745e63df6d14064"></a>
### `_secure.@when:1`

**ID:** `SYMBOL-d745e63df6d14064` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:46`

```dart
()
```

Vybere volání read pro libovolný pojmenovaný key.

**Vstupy, výsledek, účinky a meze:** Registrace mocktail stubu, nikoli čtení skutečného secure storage.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-68ed33fe4d4eb075"></a>
### `_secure.@thenAnswer:1`

**ID:** `SYMBOL-68ed33fe4d4eb075` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:47`

```dart
(i)
```

Vrátí hodnotu z mapy podle named key.

**Vstupy, výsledek, účinky a meze:** Invocation klíč přetypuje na String, asynchronně vrací data[k] nebo null. Nesprávný typ v nosiči selže přetypováním.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-25a73d151d0991ee"></a>
### `_secure.@when:2`

**ID:** `SYMBOL-25a73d151d0991ee` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:49`

```dart
()
```

Vybere volání write pro libovolný key a value.

**Vstupy, výsledek, účinky a meze:** Registruje argumentové matchery. Neprovádí samostatný zápis.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-3125a807a437c559"></a>
### `_secure.@thenAnswer:2`

**ID:** `SYMBOL-3125a807a437c559` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:50`

```dart
(i)
```

Napodobí zápis nebo smazání hodnoty.

**Vstupy, výsledek, účinky a meze:** ZInvocation vybere String key a nullable String value. Null odstraní klíč,jinak jej přepíše. Mění původní testovou mapu,bez serializace a trvalého úložiště.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-0800d54d6621ae6e"></a>
### `_secure.@when:3`

**ID:** `SYMBOL-0800d54d6621ae6e` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:59`

```dart
()
```

Vybere volání delete pro pojmenovaný key.

**Vstupy, výsledek, účinky a meze:** Mocktail matcher pro pozdější odpověď.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-e05c745e14c056d9"></a>
### `_secure.@thenAnswer:3`

**ID:** `SYMBOL-e05c745e14c056d9` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:59`

```dart
(i)
```

Napodobí smazání klíče z úložiště.

**Vstupy, výsledek, účinky a meze:** Named key převede String a data.remove; asynchronně skončí. Neřeší chyby platformy nebo přístupová oprávnění.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-cb462fc64422d7b4"></a>
### `_Server`

**ID:** `SYMBOL-cb462fc64422d7b4` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:65`

```dart
class _Server
```

Nahradí HTTP adapter pro část testovaných Dio klientů.

**Vstupy, výsledek, účinky a meze:** Ukládá cookieObnovy. Jeho odpovědi jsou syntetické; pouze klienti,kteří mají tento adapter výslovně přiřazený,jsou zachycení. Nový retryDio z AuthInterceptor tuto instanci nepřebírá.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-981a9d9f0b89262b"></a>
### `_Server.fetch`

**ID:** `SYMBOL-981a9d9f0b89262b` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:71`

```dart
Future<ResponseBody> fetch(
    RequestOptions options,
    Stream<Uint8List>? requestStream,
    Future<void>? cancelFuture,
  )
```

Odpoví na refresh podle podřetězce v cookie.

**Vstupy, výsledek, účinky a meze:** RequestOptions.path rovný refreshPath zaznamená cookie. Obsahuje-li známý token,vrací 200 s novým access a Set-Cookie30d; jinak 401. Ostatní cesty vždy 401. requestStream,cancelFuture i Authorization ignoruje; nevaliduje úplné cookie schéma a nevrací nové refresh_expires_at.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-2efa3ef167344982"></a>
### `_Server.close`

**ID:** `SYMBOL-2efa3ef167344982` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:108`

```dart
void close({bool force = false})
```

Splní rozhraní uzavření adapteru bez účinků.

**Vstupy, výsledek, účinky a meze:** force se ignoruje,nemá žádný socket ani resource k zavření.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-6896a3d871cae070"></a>
### `_jarSProslouCookie`

**ID:** `SYMBOL-6896a3d871cae070` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:112`

```dart
Future<CookieJar> _jarSProslouCookie()
```

Vytvoří paměťový jar s pevně prošlou cookie.

**Vstupy, výsledek, účinky a meze:** Cookie expires=16.9.2026 UTC,Secure,HttpOnly,Path/. Skutečný CookieJar ji při pozdějším běhu zahodí. Test závisí na času běhu po tomto pevném datu; hodiny nejsou injektované.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-b57e6a7d067d4ddf"></a>
### `_dio`

**ID:** `SYMBOL-b57e6a7d067d4ddf` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:126`

```dart
Dio _dio(CookieJar jar, _Server server)
```

Vytvoří Dio s falešným adapterem a CookieManagerem.

**Vstupy, výsledek, účinky a meze:** Přijme jar/server,baseUrl je syntetická .invalid doména. Adapter nahradí jen na právě vytvořené instanci; jiné Dio automaticky neovlivní.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-532bcbad82de1006"></a>
### `_jarMaRefresh`

**ID:** `SYMBOL-532bcbad82de1006` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:133`

```dart
Future<bool> _jarMaRefresh(CookieJar jar)
```

Zjistí přítomnost refresh cookie pro testovou URL.

**Vstupy, výsledek, účinky a meze:** Načte cookies pro baseUrl+refreshPath a hledá jméno. Neověřuje hodnotu,expiry nebo atributy zvlášť; filtrování provádí CookieJar.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-9ef7f43e445accbc"></a>
### `_jarMaRefresh.@any:1`

**ID:** `SYMBOL-9ef7f43e445accbc` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:136`

```dart
(c)
```

Rozpozná cookie názvem refresh_token.

**Vstupy, výsledek, účinky a meze:** Přesná rovnost c.name,náplňcookie ignoruje.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-6539d247f97aa0fc"></a>
### `main`

**ID:** `SYMBOL-6539d247f97aa0fc` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:139`

```dart
void main()
```

Zaregistruje pět scénářů zrcadla cookie.

**Vstupy, výsledek, účinky a meze:** Inicializuje test binding a reset preferences před testy. Nezaručuje obecnou blokaci sítě; první scénář má retry klienta mimo adapter.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-dbeacb50b6d5fd2b"></a>
### `main.@setUp:1`

**ID:** `SYMBOL-dbeacb50b6d5fd2b` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:142`

```dart
()
```

Vyprázdní mock SharedPreferences před každým scénářem.

**Vstupy, výsledek, účinky a meze:** setMockInitialValues s prázdnou mapou; secure mapa a jar vznikají zvlášť v testech.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-0ac3fde3fd59ccc5"></a>
### `main.@test:1`

**ID:** `SYMBOL-0ac3fde3fd59ccc5` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:146`

```dart
()
```

Ověří obnovu ze zrcadla po vypršení cookie jaru.

**Vstupy, výsledek, účinky a meze:** První chráněný request vrátí 401,původní interceptor obnoví přes AuthApi. Asserty chtějí odeslané zrcadlo,nový uložený access,žádné odhlášení a doplněný jar. Následný retry jde přes nový Dio bez _Server; test jeho DioException pohltí. Není plně izolovaný síťovým adapterem ani dokladem úspěšného chráněného requestu.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-ee2fb001a7c39dd3"></a>
### `main.@test:1.@onLogout:1`

**ID:** `SYMBOL-ee2fb001a7c39dd3` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:168`

```dart
()
```

Započte nežádoucí odhlášení.

**Vstupy, výsledek, účinky a meze:** Asynchronní odhlaseno++; test očekává 0. Neprovádí skutečný cleanup ani navigaci.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-69188a67a804cb0c"></a>
### `main.@test:2`

**ID:** `SYMBOL-69188a67a804cb0c` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:186`

```dart
()
```

Ověří přednost platné cookie před jiným zrcadlem.

**Vstupy, výsledek, účinky a meze:** Jar s cookie na 3600s,callback vrací jiný řetězec. Refresh musí uspět a odeslaná cookie obsahovat jar token,ne jinou hodnotu. Neassertuje přímo počet čtení callbacku.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-d8be878b2dbb1fab"></a>
### `main.@test:2.@nactiZrcadloRefreshTokenu:1`

**ID:** `SYMBOL-d8be878b2dbb1fab` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:198`

```dart
()
```

Vrátí odlišnou testovou hodnotu zrcadla.

**Vstupy, výsledek, účinky a meze:** Bez IO asynchronně vrací pevný řetězec. Umožňuje zjistit,zda se omylem odeslal.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-1cb0ef44bdc77563"></a>
### `main.@test:3`

**ID:** `SYMBOL-1cb0ef44bdc77563` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:205`

```dart
()
```

Ověří nepoužití cookie po ručním místním úklidu.

**Vstupy, výsledek, účinky a meze:** V testu provede Set-CookieMax-Age0,AuthStorage.clearAll a jar.deleteAll. Potom očekává chybějící secure klíč,refresh 401 a žádné refresh_token v odeslané hlavičce. Nevolá skutečný serverový logout ani celý AuthRepository cleanup.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-9fd7ca5d331e94fe"></a>
### `main.@test:3.@having:1`

**ID:** `SYMBOL-9fd7ca5d331e94fe` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:240`

```dart
(e)
```

Vybere HTTP status z očekávané Dio chyby.

**Vstupy, výsledek, účinky a meze:** Vrací e.response?.statusCode,matcher požaduje 401. Absence response tedy test nesplní.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-6afda54e29655b6b"></a>
### `main.@test:4`

**ID:** `SYMBOL-6afda54e29655b6b` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:247`

```dart
()
```

Ověří odmítnutí jedné hodnoty s cookie oddělovačem.

**Vstupy, výsledek, účinky a meze:** Zrcadlo x; admin=1,prázdný jar. Refresh má vyhodit DioException a odeslaná hlavička nesmí obsahovat admin. Test nezkouší všechny možné [varovné slovo] znaky.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-dbb20d432e1351b8"></a>
### `main.@test:4.@nactiZrcadloRefreshTokenu:1`

**ID:** `SYMBOL-dbb20d432e1351b8` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:253`

```dart
()
```

Připraví syntetickou hodnotu s vloženým středníkem.

**Vstupy, výsledek, účinky a meze:** Vrací pevný testovací string bez úložiště; cílem je průchod validátorem před hlavičkou.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-fb0972203beee6c4"></a>
### `main.@test:5`

**ID:** `SYMBOL-fb0972203beee6c4` · **Umístění:** `mobile/test/auth/u9_f1_cookie_zrcadlo_2026_10_16_test.dart:260`

```dart
()
```

Ověří zpětně kompatibilní konstruktor bez zrcadla.

**Vstupy, výsledek, účinky a meze:** AuthApi dostane pouze Dio s prázdným jar;expectLater vyžaduje DioException a záznam cookie=null. Nevyžaduje zde přesný status chyby.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

## Modul `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart`

<a id="symbol-f8abe064daf03a1e"></a>
### `_Brana`

**ID:** `SYMBOL-f8abe064daf03a1e` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:43`

```dart
class _Brana
```

Zachytí notifikační volání v paměti.

**Vstupy, výsledek, účinky a meze:** Implementuje NotificationGateway se seznamy spec a zrušenýchID. Nic neposílá systému; úspěšný show není doklad doručení.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-7d9ce746ac97d3e2"></a>
### `_Brana.show`

**ID:** `SYMBOL-7d9ce746ac97d3e2` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:47`

```dart
Future<void> show(int id, NotificationSpec spec)
```

Uloží předanou specifikaci notifikace.

**Vstupy, výsledek, účinky a meze:** ID ignoruje a přidá spec do zobrazeno. Testy přes ni nekontrolují identitu samotného show ID.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-d2c7b3aaa88ce72e"></a>
### `_Brana.scheduleExact`

**ID:** `SYMBOL-d2c7b3aaa88ce72e` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:50`

```dart
Future<bool> scheduleExact(int id, DateTime fireAt, NotificationSpec spec)
```

Předstírá úspěšné naplánování.

**Vstupy, výsledek, účinky a meze:** id,fireAt i spec ignoruje a vrátíTrue. Nelze z toho odvodit přesnost nebo existenci systémového alarmu.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-17d50166659e801b"></a>
### `_Brana.cancel`

**ID:** `SYMBOL-17d50166659e801b` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:54`

```dart
Future<void> cancel(int id)
```

Zaznamená požadované zrušení ID.

**Vstupy, výsledek, účinky a meze:** Přidá id do zruseno,žádný alarm neodstraňuje.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-c8bc5e3baf0b513f"></a>
### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-c8bc5e3baf0b513f` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:57`

```dart
Future<Set<int>?> pendingAlarmIds()
```

Vrátí prázdnou množinu čekajících alarmů.

**Vstupy, výsledek, účinky a meze:** Vždy prázdný Set\<int>,ne null. Nečte systémový plánovač.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-00fb0bad5bcf3a67"></a>
### `_bezKomentaru`

**ID:** `SYMBOL-00fb0bad5bcf3a67` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:61`

```dart
String _bezKomentaru(String zdroj)
```

Odstraní vybrané textové komentáře před kontrolou zdroje.

**Vstupy, výsledek, účinky a meze:** Regex odstraní blokové komentáře,po řádcích odřízne první// a spojíLF. Není parser Dartu; může odříznout// uvnitř stringu,například URL.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-29425bfe01d9c6ed"></a>
### `_bezKomentaru.@map:1`

**ID:** `SYMBOL-29425bfe01d9c6ed` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:65`

```dart
(r)
```

Odřízne řádek od prvního // bez znalosti syntaxe.

**Vstupy, výsledek, účinky a meze:** Pokud nenajdeindex,vrací celý r,jinak substring před ním. To brání některým shodám v komentářích,ne všem falešným důkazům.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-9d1d966a84075889"></a>
### `main`

**ID:** `SYMBOL-9d1d966a84075889` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:73`

```dart
void main()
```

Zaregistruje pět skupin platnosti a upozornění.

**Vstupy, výsledek, účinky a meze:** Čisté výpočty,mock preferences,zdrojové vazby,notifikační gateway a tři widgetové případy. Hodiny výpočtů jsou pevné _ted.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-3ba648d3744ae9d6"></a>
### `main.@group:1`

**ID:** `SYMBOL-3ba648d3744ae9d6` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:74`

```dart
()
```

Seskupí časové podmínky varování.

**Vstupy, výsledek, účinky a meze:** Čtyři testy s pevným UTC16.10.2026;bez UI nebo úložiště.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-efce8944b94aeaa8"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-efce8944b94aeaa8` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:75`

```dart
()
```

Ověří varování při třinácti dnech.

**Vstupy, výsledek, účinky a meze:** Přesně 13d→ukazatVarovaniTrue a dnyDoVyprseni13. Netestuje minuty kolem hranice.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-2e6bd59fe353ce89"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-2e6bd59fe353ce89` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:81`

```dart
()
```

Ověří absenci varování při čtrnácti a třiceti dnech.

**Vstupy, výsledek, účinky a meze:** Přesné hranice 14d a30d→False. Nejde o zaokrouhlené zobrazené dny.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-29cdf43a9746e388"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-29cdf43a9746e388` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:98`

```dart
()
```

Ověří neznámé datum.

**Vstupy, výsledek, účinky a meze:** Null→žádné varování a null počet dní. Nevymýšlí expiraci staršího serveru.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-3b80dac12c66b986"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-3b80dac12c66b986` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:103`

```dart
()
```

Ověří zaokrouhlení dní a prošlý čas.

**Vstupy, výsledek, účinky a meze:** 30h→2d a−1h→0. Nezkouší subminutové hrany; ty mají samostatný dokumentační důkaz.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-9ccca68b7c7a5e85"></a>
### `main.@group:2`

**ID:** `SYMBOL-9ccca68b7c7a5e85` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:121`

```dart
()
```

Seskupí uložení data a kompatibilitu odpovědi.

**Vstupy, výsledek, účinky a meze:** Pět testů nad mock preferences a dvěma zachycenými Dio odpověďmi.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-4af200ea01124877"></a>
### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-4af200ea01124877` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:122`

```dart
()
```

Resetuje preferences před testy datumu.

**Vstupy, výsledek, účinky a meze:** Prázdná mock mapa. Testy se starým datem ji následně záměrně přepíší.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-4e9e53285346c017"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-4e9e53285346c017` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:124`

```dart
()
```

Ověří uložení ISO expirace při obnově.

**Vstupy, výsledek, účinky a meze:** Předá nový UTC údaj do ulozZOdpovedi s novePrihlaseniFalse; vyprsi musí vrátit přesnýDateTime15.11.10:10UTC.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-b87ad2eb76e78bc5"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-b87ad2eb76e78bc5` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:141`

```dart
()
```

Ověří zachování dřívějšího data při obnově ze staršího serveru.

**Vstupy, výsledek, účinky a meze:** Odpověď bezpole a novePrihlaseniFalse; vyprsi musí zůstat nenull. Tento assert neporovnává přesnou původní hodnotu.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-1cbb06e715bb704a"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-1cbb06e715bb704a` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:155`

```dart
()
```

Ověří smazání starého data při novém loginu bezpole.

**Vstupy, výsledek, účinky a meze:** Předvyplněné preferences, novePrihlaseniTrue a pouze access; výsledek vyprsi=null.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-9899a8118f2109e9"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-9899a8118f2109e9` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:169`

```dart
()
```

Ověří AuthApi.refresh bez nového pole.

**Vstupy, výsledek, účinky a meze:** Dio interceptor přímo vrátí 200 saccess novy; očekává řetězec tokenu a neznámou expiraci. Nejde o cookie server nebo skutečnou síť.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-f28c20b765e12129"></a>
### `main.@group:2.@test:4.@onRequest:1`

**ID:** `SYMBOL-f28c20b765e12129` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:173`

```dart
(o, h)
```

Ukončí request syntetickou starší odpovědí.

**Vstupy, výsledek, účinky a meze:** h.resolve Response se stejnými options,status 200 a access/token_type. Nepropustí jej síťovému adapteru.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-9585ffe7af2fd988"></a>
### `main.@group:2.@test:5`

**ID:** `SYMBOL-9585ffe7af2fd988` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:190`

```dart
()
```

Ověří uložení datumu přes AuthApi.refresh.

**Vstupy, výsledek, účinky a meze:** Interceptor přidárefresh_expires_at; očekává access novy a nenull uložené datum. Přesné datum kontroluje jiný test.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-e39af2ac308285cd"></a>
### `main.@group:2.@test:5.@onRequest:1`

**ID:** `SYMBOL-e39af2ac308285cd` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:194`

```dart
(o, h)
```

Ukončí request syntetickou novější odpovědí.

**Vstupy, výsledek, účinky a meze:** Response 200 má access a ISO expiraci;bezSet-Cookie nebo chybových odpovědí.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-eea602ef61ffd6d0"></a>
### `main.@group:3`

**ID:** `SYMBOL-eea602ef61ffd6d0` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:212`

```dart
()
```

Seskupí navigační helpery a textová napojení.

**Vstupy, výsledek, účinky a meze:** Šest případů kombinuje vykonání čistých pravidel s čtením zdrojových souborů.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-a317376b09a92438"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-a317376b09a92438` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:214`

```dart
()
```

Ověří cíl obou varování přihlášení.

**Vstupy, výsledek, účinky a meze:** Dvě konstanty varování i route konstanta musejí odpovídat/relogin. Neotevírá skutečnou stránku.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-f90221bed18b925f"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-f90221bed18b925f` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:220`

```dart
()
```

Ověří zachování senzorového cíle jiného varování.

**Vstupy, výsledek, účinky a meze:** Konkrétní text Dexcom musí vést na `/sensor`. Od commitu `9b636bf08` (13. 11. 2026) končí vstupní text „Přihlaste se: Menu → Senzor“ (dřív „Nastavení → Senzory“). Netestuje všechny možné chybové texty.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-4812f6032bc92748"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-4812f6032bc92748` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:229`

```dart
()
```

Ověří zdrojovou vazbu červeného pruhu na cgmVarovaniCil.

**Vstupy, výsledek, účinky a meze:** Čte dashboard_page relativně k mobile cwd, odstraní komentáře a vyřízne třídu do dalšího class. Požaduje helper a absenci doslovného push sensor. Závisí na formátování a existenci následné třídy.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-efcba8f411c818a2"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-efcba8f411c818a2` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:241`

```dart
()
```

Ověří vybrané texty registrace /relogin.

**Vstupy, výsledek, účinky a meze:** Čte app_router,po odstranění komentářů hledá pathkonstantu,LoginPage(znovuPrihlaseni:true) a přesnou redirectvýjimku. Nespouští produkční router ani všechny kombinace stavu.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-07fde88bbdc146eb"></a>
### `main.@group:3.@test:5`

**ID:** `SYMBOL-07fde88bbdc146eb` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:253`

```dart
()
```

Ověří návratový cíl po opětovném přihlášení.

**Vstupy, výsledek, účinky a meze:** LzeZpetTrue→null pro návrat,záporná varianta→/dashboard. Samotný pop není vykonán.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-bf61fd618cd9e8df"></a>
### `main.@group:3.@test:6`

**ID:** `SYMBOL-bf61fd618cd9e8df` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:258`

```dart
()
```

Ověří dekódování notifikačního payloadu.

**Vstupy, výsledek, účinky a meze:** PayloadFor s kindPrihlaseni musí tapTargetFor převést na prihlaseni. Neprovádí klepnutí na systémovou notifikaci.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-3789dc7d38b7e245"></a>
### `main.@group:4`

**ID:** `SYMBOL-3789dc7d38b7e245` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:270`

```dart
()
```

Seskupí potlačení duplicit a úklid upozornění pozadí.

**Vstupy, výsledek, účinky a meze:** Pět testů používá mock preferences a _Brana;poslední je jen zdrojová kontrola pozadí.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-a49541ad893789c8"></a>
### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-a49541ad893789c8` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:274`

```dart
()
```

Připraví čisté preference a novou notifikační náhradu.

**Vstupy, výsledek, účinky a meze:** Async načte mock singleton a vytvoří_Brana. Skutečný OS plánovač se nezapojí.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-9920732dbadef411"></a>
### `main.@group:4.@test:1`

**ID:** `SYMBOL-9920732dbadef411` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:281`

```dart
()
```

Ověří jednu notifikaci od druhého odmítnutí.

**Vstupy, výsledek, účinky a meze:** První voláníFalse/ticho,druhéTrue,pak deset dalších; celkemjedna spec. Kontroluje kanál mimo cgm_alarm,high,title,payload a cekaNaPrihlaseni. Nepokrývá selhání gateway nebo zápisu příznaku.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-29d9ea08afa83083"></a>
### `main.@group:4.@test:2`

**ID:** `SYMBOL-29d9ea08afa83083` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:312`

```dart
()
```

Ověří potlačení při již ohlášeném odhlášení v popředí.

**Vstupy, výsledek, účinky a meze:** Vloží vynuceneOdhlaseniAt1 a dvakrát odmítne obnovu; zobrazeno prázdné. Netestuje skutečné načasování dvou izolátů.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-4d79378f1894b2c3"></a>
### `main.@group:4.@test:3`

**ID:** `SYMBOL-4d79378f1894b2c3` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:320`

```dart
()
```

Ověří reset po úspěšné obnově.

**Vstupy, výsledek, účinky a meze:** Dvě odmítnutí vytvoří událost,prosla zruší očekávanéID a smaže počítadlo/čekání. Další dvě odmítnutí dovolí druhou notifikaci. Cancel je jen zachycený požadavek.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-b9c6dd32f6ff4da9"></a>
### `main.@group:4.@test:4`

**ID:** `SYMBOL-b9c6dd32f6ff4da9` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:333`

```dart
()
```

Ověří úklid příznaků při vyreseno po loginu.

**Vstupy, výsledek, účinky a meze:** Po dvou odmítnutích volá vyreseno s explicitními prefs/gateway;čekáníFalse a čítačnull. V tomto testu se samostatně neassertuje seznamzruseno.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-d533ce4c82569118"></a>
### `main.@group:4.@test:5`

**ID:** `SYMBOL-d533ce4c82569118` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:341`

```dart
()
```

Ověří textové připojení větví pozadí.

**Vstupy, výsledek, účinky a meze:** Čte background_cgm_service bez komentářů a hledá 401/403 i dvě volání odmítnutí/úspěchu. Neukazuje dynamické pořadí nebo zachování čítače při 500.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-97c9e113bab094b2"></a>
### `main.@group:5`

**ID:** `SYMBOL-97c9e113bab094b2` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:355`

```dart
()
```

Seskupí widgetové zobrazení žlutého pruhu.

**Vstupy, výsledek, účinky a meze:** Tři případy s vlastním minimálním GoRouterem a českými lokalizacemi. Není to celý dashboard.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-b9bd2720fee45ae7"></a>
### `main.@group:5.postav`

**ID:** `SYMBOL-b9bd2720fee45ae7` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:356`

```dart
Future<void> postav(
      WidgetTester tester, {
      String? vyprsi,
    })
```

Postaví pruh s pevnými hodinami a lokálním routerem.

**Vstupy, výsledek, účinky a meze:** Tester a volitelné vyprsi;reset preferences,route/ a/relogin,MaterialApp.router se čtyřmi lokalizačními delegáty. PumpWidget a dvěpump čekají na místní načtení. Skutečná LoginPage je nahrazena textem.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-d3873026caebcd97"></a>
### `main.@group:5.postav.@builder:1`

**ID:** `SYMBOL-d3873026caebcd97` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:367`

```dart
(_, __)
```

Vytvoří výchozí testovou stránku s pruhem.

**Vstupy, výsledek, účinky a meze:** Route parametry ignoruje;Scaffold.body je VyprseniPrihlaseniPruh s dodanými hodinami.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-8bab6ecd9923af15"></a>
### `main.@group:5.postav.@builder:1.@ted:1`

**ID:** `SYMBOL-8bab6ecd9923af15` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:368`

```dart
()
```

Dodá widgetu pevný čas.

**Vstupy, výsledek, účinky a meze:** Bez vstupů vrací_ted. To činí výsledek nezávislý na dni běhu pro tyto widgetové případy.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-b16f6a80ff8e9384"></a>
### `main.@group:5.postav.@builder:2`

**ID:** `SYMBOL-b16f6a80ff8e9384` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:373`

```dart
(_, __)
```

Nahradí cílové přihlášení jednoduchou značkou.

**Vstupy, výsledek, účinky a meze:** Vrací Scaffold sTextPRIHLASENI. Neobsahuje formulář,ověření účtu ani cleanup.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-5fa011442f8eafef"></a>
### `main.@group:5.@testWidgets:1`

**ID:** `SYMBOL-5fa011442f8eafef` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:395`

```dart
(tester)
```

Ověří pruh,pětidenní text a přechod na testový cíl.

**Vstupy, výsledek, účinky a meze:** Vyprsi 21.10.;find key a text vypršíza5dní,pak tapbutton a dvěpump,čekáPRIHLASENI. Netestuje dokončení loginu.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-8af9f5f0d7783735"></a>
### `main.@group:5.@testWidgets:2`

**ID:** `SYMBOL-8af9f5f0d7783735` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:410`

```dart
(tester)
```

Ověří skrytí pruhu při dvaceti dnech.

**Vstupy, výsledek, účinky a meze:** Vyprsi 5.11.;keypruhu musí chybět. Nezkouší dynamické uběhnutí času nebo obnovení lifecycle.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

<a id="symbol-4723796122317f89"></a>
### `main.@group:5.@testWidgets:3`

**ID:** `SYMBOL-4723796122317f89` · **Umístění:** `mobile/test/auth/u9_prihlaseni_prodluzovani_2026_10_16_test.dart:418`

```dart
(tester)
```

Ověří skrytí bez uložené expirace.

**Vstupy, výsledek, účinky a meze:** Postav bez vyprsi a očekává žádný key. Nevyplňuje hypotetické datum staršího serveru.

**Souvislosti:** [Rozsah důkazu testů](../../vyvoj/testy-jidla-a-prihlaseni.md), [mobilní platnost a zrcadlo](../../technika/platnost-prihlaseni-mobil.md), [uživatelský postup](../../uzivatel/prihlaseni-platnost.md).

