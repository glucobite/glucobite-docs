# Síťová vrstva a generace účtu: úplná reference

[Reference](../README.md) · [Modulový kontext](../../technika/sitova-vrstva.md)

Každý symbol uvedených celých modulů má vlastní významovou kartu. Původní Dart byl vykonán s výslovnými paměťovými náhradami prostředí; to nenahrazuje skutečný Dio transport, platformní kanály ani zkoušku na telefonu.

## Modul `mobile/lib/data/remote/interceptors/auth_interceptor.dart`

<a id="symbol-db533366580360fa"></a>
### `AuthInterceptor`

**ID:** `SYMBOL-db533366580360fa` · **Umístění:** `mobile/lib/data/remote/interceptors/auth_interceptor.dart:12`

```dart
class AuthInterceptor
```

Doplňuje do běžných požadavků token a řeší odpověď 401 obnovou relace a jedním zopakováním původního požadavku.

**Vstupy, výsledek, účinky a meze:** Instance patří sdílenému ApiClient a dědí QueuedInterceptor; drží AuthStorage a callbacky refresh/logout. Žádnou vlastní databázi ani frontu dat nemá. Výzvu 426 předává AppVersionGate. Callback obnovy používá samostatné AuthApi, callback odhlášení forceLogout; zapojení je v injection.dart. Pořadí a frontování skutečného Dio není izolovaným nosičem ověřeno.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-1fa71e84fc53ba4f"></a>
### `AuthInterceptor.new`

**ID:** `SYMBOL-1fa71e84fc53ba4f` · **Umístění:** `mobile/lib/data/remote/interceptors/auth_interceptor.dart:15`

```dart
AuthInterceptor({
    required AuthStorage authStorage,
    required Future<String> Function() onRefresh,
    required Future<void> Function() onLogout,
  })  : _authStorage = authStorage,
        _onRefresh = onRefresh,
        _onLogout = onLogout
```

Převezme úložiště tokenu a dvě asynchronní operace pro obnovu a místní odhlášení.

**Vstupy, výsledek, účinky a meze:** Všechny tři parametry jsou povinné; konstruktor je pouze uloží. onRefresh musí vrátit nový řetězec tokenu, onLogout dokončit úklid. Konstrukce sama nečte úložiště, nekomunikuje se serverem a neobnovuje přihlášení.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-b4ba162cd117b4e0"></a>
### `AuthInterceptor.onRequest`

**ID:** `SYMBOL-b4ba162cd117b4e0` · **Umístění:** `mobile/lib/data/remote/interceptors/auth_interceptor.dart:41`

```dart
Future<void> onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  )
```

Před odesláním přečte přístupový token, doplní hlavičky a odmítne zastaralý požadavek výslovně vázaný na účet.

**Vstupy, výsledek, účinky a meze:** Vstupem je měnitelný RequestOptions a handler. Pouze přesné loginPath/refreshPath vynechají čtení tokenu; existující Authorization tím nemaže. Nenulový token včetně prázdného přepíše Authorization. Po čekání uloží aktuální gb_generace_tokenu; chybu neměnné extra ignoruje. Známou verzi přidá do X-App-Version. Neplatná gb_generace skončí reject(cancel), jinak next. Chyba čtení tokenu či zápisu hlavičky nemá vlastní catch. Značka po čtení sama neprokazuje, ke které generaci patřil výsledek dříve započatého čtení.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-df1c2c9a10113987"></a>
### `AuthInterceptor.onError`

**ID:** `SYMBOL-df1c2c9a10113987` · **Umístění:** `mobile/lib/data/remote/interceptors/auth_interceptor.dart:82`

```dart
Future<void> onError(
    DioException err,
    ErrorInterceptorHandler handler,
  )
```

Rozhodne, zda vrátit původní chybu, obnovit přihlášení, opakovat požadavek nebo místně odhlásit účet.

**Vstupy, výsledek, účinky a meze:** 426 nejprve nastaví aktualizační bránu bez kontroly účtu. Jiné kódy než 401 a přesné login/refresh cesty jen předá. U 401 ověří přítomnost tokenu a generaci, nejvýše dvakrát obnoví; dvousekundová pauza nastane pouze před druhým pokusem po prokazatelném odmítnutí. Dočasná nebo neznámá chyba končí původní 401 bez odhlášení. Úspěch uloží token, znovu ověří generaci a novým Dio zopakuje stejné options; jeho Dio chyba opět vrátí původní 401. Dvojí odmítnutí stejné generace zavolá onLogout. Ne-Dio chyba retry, chyba callbacku logout a chybný typ polí 426 mohou uniknout bez dokončení handleru. Zápis tokenu není transakcí s kontrolou generace.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-9b3581fa5da3054d"></a>
### `AuthInterceptor.onError.zmenaUctu`

**ID:** `SYMBOL-9b3581fa5da3054d` · **Umístění:** `mobile/lib/data/remote/interceptors/auth_interceptor.dart:118`

```dart
bool zmenaUctu()
```

Porovná zachycenou generaci autorizace i případnou generaci původu dat s právě platnou relací.

**Vstupy, výsledek, účinky a meze:** Uzávěrka bez parametrů čte opts0 a generaceTokenu. Vrací true při neplatné gb_generace_tokenu nebo zastaralé opt-in gb_generace. Chybějící či necelá značka tokenu se při vstupu onError nahradí aktuální generací. Volá se před obnovou, po jejím dokončení, po pauze, před retry a před logout; nejde o zámek ani zrušení již běžícího zápisu.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-9721d64e3f1fff13"></a>
### `_jeDocasnaChyba`

**ID:** `SYMBOL-9721d64e3f1fff13` · **Umístění:** `mobile/lib/data/remote/interceptors/auth_interceptor.dart:232`

```dart
bool _jeDocasnaChyba(DioException e)
```

Rozliší pro obnovu relace prokazatelné odmítnutí od ostatních druhů chyb Dio.

**Vstupy, výsledek, účinky a meze:** Pouze typ badResponse se stavem 401 nebo 403 vrátí false. Timeouty, síť, cancel, unknown, badCertificate i ostatní badResponse vracejí true. Funkce nezohledňuje URL, historii pokusů ani klinický stav. AuthRepositoryImpl při auto-login používá jiné pravidlo: posuzuje kód odpovědi bez této typové podmínky.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

## Modul `mobile/lib/data/remote/generace_uctu_pozadavku.dart`

<a id="symbol-1f43ca4b6c4aadf3"></a>
### `GeneraceUctuPozadavku`

**ID:** `SYMBOL-1f43ca4b6c4aadf3` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:5`

```dart
class GeneraceUctuPozadavku
```

Připojuje k vybraným HTTP požadavkům generaci účtu, ve které vznikla jejich data.

**Vstupy, výsledek, účinky a meze:** Statická pomůcka používá extra[gb_generace], bez dalšího stavu. Volající synchronizace a CGM předají zachycené celé číslo; AuthInterceptor porovná hodnotu s AccountScope. Požadavky bez celočíselné značky jsou nevázané. Samotná pomůcka neřídí databázovou frontu ani CancelToken.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-da888676870ab904"></a>
### `GeneraceUctuPozadavku._`

**ID:** `SYMBOL-da888676870ab904` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:24`

```dart
GeneraceUctuPozadavku._()
```

Znemožňuje veřejné vytváření instancí statické pomůcky.

**Vstupy, výsledek, účinky a meze:** Soukromý bezparametrový konstruktor nemá I/O ani stav; běžní volající používají statické metody.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-ed2a37de7113c99e"></a>
### `GeneraceUctuPozadavku.oznacit`

**ID:** `SYMBOL-ed2a37de7113c99e` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:29`

```dart
static Options oznacit(int generace, [Options? options])
```

Vytvoří kopii Options s generací původu požadavku.

**Vstupy, výsledek, účinky a meze:** Povinné int generace nemá kontrolu rozsahu. Volitelné options zachová přes copyWith včetně ostatních voleb; extra kopíruje do nové mapy a přepíše pouze gb_generace. Bez vstupních options vrátí nové Options. Původní mapa se nemění; operace nečte aktuální účet.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-aea0ac72ba5be82d"></a>
### `GeneraceUctuPozadavku.zPozadavku`

**ID:** `SYMBOL-aea0ac72ba5be82d` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:40`

```dart
static int? zPozadavku(RequestOptions options)
```

Přečte celočíselnou značku generace z již sestaveného požadavku.

**Vstupy, výsledek, účinky a meze:** Vrací int pouze pro skutečné int v extra; chybějící hodnota, text i double jsou null. Neparsuje text, nevynucuje kladnost a požadavek neupravuje.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-493faa14d2262bd5"></a>
### `GeneraceUctuPozadavku.jeZastaraly`

**ID:** `SYMBOL-493faa14d2262bd5` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:46`

```dart
static bool jeZastaraly(RequestOptions options)
```

Určí, zda se výslovně vázaný požadavek vztahuje k již neplatné generaci.

**Vstupy, výsledek, účinky a meze:** Volá zPozadavku a AccountScope.isCurrent. Null znamená false, nikoli automatické odmítnutí. Metoda nic neodesílá ani neruší; rozhodnutí musí použít volající.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-5d8dfd2d22691c0e"></a>
### `GeneraceUctuPozadavku.chyba`

**ID:** `SYMBOL-5d8dfd2d22691c0e` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:53`

```dart
static DioException chyba(RequestOptions options)
```

Sestaví rozpoznatelnou lokální chybu pro zastaralý požadavek.

**Vstupy, výsledek, účinky a meze:** Přebírá původní RequestOptions, vrací DioException typu cancel bez HTTP odpovědi, s důvodem ZmenaUctuBehemPozadavku a anglickou zprávou. Sama výjimku nevyhodí. Zachování položky synchronizační fronty zajišťují teprve její volající, nikoli tento konstruktor.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-3d0eff90aa0f1685"></a>
### `GeneraceUctuPozadavku.jeZmenaUctu`

**ID:** `SYMBOL-3d0eff90aa0f1685` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:63`

```dart
static bool jeZmenaUctu(Object? e)
```

Rozpozná chybu nesoucí vlastní důvod změny účtu.

**Vstupy, výsledek, účinky a meze:** Object? musí být DioException a jeho error musí být ZmenaUctuBehemPozadavku. Typ DioExceptionType se neověřuje, takže rozpozná i jiný typ s tímto důvodem; samotný důvod bez obalu neuzná. Používá jej synchronizace k odlišení přerušení relace.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-67502641b385193f"></a>
### `ZmenaUctuBehemPozadavku`

**ID:** `SYMBOL-67502641b385193f` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:68`

```dart
class ZmenaUctuBehemPozadavku
```

Označuje lokální přerušení požadavku změnou relace.

**Vstupy, výsledek, účinky a meze:** Bezustavová implementace Exception, vložená do DioException.error. Neobsahuje identitu uživatele, token ani zdravotní data; je rozpoznávána podle typu.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-b9c608f474ff8ba2"></a>
### `ZmenaUctuBehemPozadavku.new`

**ID:** `SYMBOL-b9c608f474ff8ba2` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:70`

```dart
const ZmenaUctuBehemPozadavku()
```

Vytvoří konstantní důvod změny účtu.

**Vstupy, výsledek, účinky a meze:** Bez parametrů a vedlejších účinků; používá jej GeneraceUctuPozadavku.chyba.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-eb511e290cf0280f"></a>
### `ZmenaUctuBehemPozadavku.toString`

**ID:** `SYMBOL-eb511e290cf0280f` · **Umístění:** `mobile/lib/data/remote/generace_uctu_pozadavku.dart:72`

```dart
String toString()
```

Vrátí pevný diagnostický popis změny generace účtu.

**Vstupy, výsledek, účinky a meze:** Bez vstupu vrací ZmenaUctuBehemPozadavku: account generation changed. Do textu nevkládá konkrétní účet ani tělo požadavku.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

## Modul `mobile/lib/data/remote/api_client.dart`

<a id="symbol-c781aa91b6ca2af5"></a>
### `ApiClient`

**ID:** `SYMBOL-c781aa91b6ca2af5` · **Umístění:** `mobile/lib/data/remote/api_client.dart:13`

```dart
class ApiClient
```

Vlastní sdíleného klienta běžného API a jeho trvalou cookie jar.

**Vstupy, výsledek, účinky a meze:** Dvojici final dio/cookieJar vytvoří create a zaregistruje injection.dart. Pořadí interceptorů je CookieManager → AuthInterceptor → ErrorTelemetryInterceptor. Samostatné AuthApi sdílí jar, ale používá jiného klienta. Třída nemá vlastní dispose, kontrolu souhlasu ani automatické opakování kromě připojených interceptorů.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `api_client.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): `baseUrl` bere z `ServerConfig.baseUrlProDio` (prázdný, dokud adresa není známá) a klienta předá `ServerConfig.pripojDio`, takže změna serveru přepíše `baseUrl` i za běhu.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-84ef7526c297f8d6"></a>
### `ApiClient._`

**ID:** `SYMBOL-84ef7526c297f8d6` · **Umístění:** `mobile/lib/data/remote/api_client.dart:14`

```dart
ApiClient._({
    required this.dio,
    required this.cookieJar,
  })
```

Zabalí připravené Dio a PersistCookieJar do společného objektu.

**Vstupy, výsledek, účinky a meze:** Oba pojmenované parametry jsou povinné; uloží reference beze změny. Volají jej produkční i testovací továrna. Sám nevytváří soubory ani neposílá požadavek.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-d708e32c3463e72b"></a>
### `ApiClient.create`

**ID:** `SYMBOL-d708e32c3463e72b` · **Umístění:** `mobile/lib/data/remote/api_client.dart`, řádky 22–53. Statické čtení 29. 10. 2026; současná větev nebyla spuštěna.

Signatura: `static Future<ApiClient> create({required AuthInterceptor authInterceptor}) async`

**Účel:** Připraví běžný backendový klient s trvalou cookie jar, autentizačním a diagnostickým interceptorem. Základní adresu bere z aktuální konfigurace serveru a připojí klienta k jejím pozdějším změnám.

**Vstupy a předpoklady:** Povinný již vytvořený AuthInterceptor. Adresář získává z path_provider, timeouty z ApiConstants a adresu z ServerConfig.baseUrlProDio. Funkce sama nenačítá ServerConfig z preferences, neověřuje dostupnost hosta ani nepřijímá URL parametrem.

**Výstup:** Future\<ApiClient> s konkrétním Dio a stejnou PersistCookieJar, kterou používá CookieManager. Konstrukce neznamená úspěšný HTTP dotaz, ověřený login nebo dokončené DI. Jiná createForTest pouze balí dodané objekty a tato produkční pravidla sama nepřidává.

**Postup a pravidla:** Await aplikačního dokumentového adresáře, sestavení .cookies/ a rekurzivní create. Vytvoří FileStorage/PersistCookieJar, potom Dio s runtime baseUrl, connect/receive limitem po 15 s a application/json. ServerConfig.pripojDio jej zaregistruje a nastaví adresu. Přidá CookieManager, dodaný AuthInterceptor, ErrorTelemetryInterceptor v tomto pořadí a vrátí soukromý obal.

**Vedlejší účinky:** Při běžném spuštění vytváří souborový adresář a objekty persistence/interceptorů, přidává klienta do paměťového seznamu ServerConfig. Zde žádný HTTP request explicitně neodesílá ani nevolá přihlášení. Dokumentace tyto souborové ani síťové účinky neprovedla.

**Chyby a meze:** Nemá vlastní catch nebo rollback. Chyba platformního adresáře, jeho vytvoření nebo konstrukce může propagovat po dílčích účincích; není zde ani odregistrování klienta při pozdějším selhání. Null origin se v ServerConfig mění na prázdný baseUrl, nikoli na nově vymyšlený server. Z toho nelze odvodit zákaz všech absolutních URL v jiných callerech.

**Skuteční volající:** V mobile/lib nalezen configureDependencies: po AccountScope.load awaituje ServerConfig.nacti, pak tuto create. Samostatné authDio používá stejný runtime baseUrl, vlastní registraci pripojDio a sdílenou cookie jar; AuthApi tím nemá hlavní AuthInterceptor. Main awaituje configureDependencies. Jde o bounded wiring, ne individuální closure všech DI registrací.

**Čas a souběh:** Čtení dokumentového adresáře a vytvoření složky proběhne před konstrukcí Dio. Pozdější ServerConfig změny přepíšou BaseOptions registrovaných klientů. Tato funkce nečeká na doběhnutí starých požadavků, neposílá cancel a nezamyká změnu účtu; nepředstavuje atomické přesměrování všeho IO. Dva 15 s limity jsou fáze připojení/příjmu, ne celkový čas operace s obnovou a retry.

<a id="symbol-cedfc5eba017615c"></a>
### `ApiClient.createForTest`

**ID:** `SYMBOL-cedfc5eba017615c` · **Umístění:** `mobile/lib/data/remote/api_client.dart:55`

```dart
static ApiClient createForTest({
    required Dio dio,
    required PersistCookieJar cookieJar,
  })
```

Umožňuje použít předané testovací Dio a cookie jar bez souborového I/O.

**Vstupy, výsledek, účinky a meze:** Povinné objekty pouze zabalí; nepřidává interceptory, timeouty ani hlavičky. To musí zajistit test sám. Název továrny neznamená ověřené chování skutečného transportu.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

## Modul `mobile/lib/core/constants/api_constants.dart`

<a id="symbol-d661a3bd9b879326"></a>
### `ApiConstants`

**ID:** `SYMBOL-d661a3bd9b879326` · **Umístění:** `mobile/lib/core/constants/api_constants.dart:1`

```dart
class ApiConstants
```

Soustřeďuje běžně používané relativní cesty a síťové timeouty; adresu serveru na HEAD nenese.

**Vstupy, výsledek, účinky a meze:** Statické konstanty čtou ApiClient, AuthApi, synchronizace a integrace. Adresu serveru třída od vlny „Tvůj server“ (27. 10. 2026) nenese; jediným zdrojem je `ServerConfig` (uložená adresa, jinak výchozí z buildu `GB_API_BASE_URL`, jinak neznámá adresa). Přibyla cesta `resendVerificationPath` (`/api/v1/auth/resend-verification`, R3-9). Tabulka cest a 15s timeoutů je v technickém kontextu. Seznam konstant není úplný seznam serverových endpointů ani důkaz nasazení; některá volání mají literál přímo v klientovi.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-dcb6a6c9955ed43c"></a>
### `ApiConstants._`

**ID:** `SYMBOL-dcb6a6c9955ed43c` · **Umístění:** `mobile/lib/core/constants/api_constants.dart:2`

```dart
ApiConstants._()
```

Zamezuje vytváření instance prostoru síťových konstant.

**Vstupy, výsledek, účinky a meze:** Soukromý bezparametrový konstruktor nemá stav ani vedlejší účinky. Konfigurace je při kompilaci, nikoli prostřednictvím tohoto konstruktoru.

**Souvislosti:** [Postup, stav a omezení](../../technika/sitova-vrstva.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

[ServerConfig](server-config.md) přepisuje základní adresu připojených Dio klientů; [logika změny](server-pole-logika.md) provede datovou pojistku a ověření před uložením.
