# HTTP telemetrie a očekávané konflikty: úplná reference

[Reference](../README.md) · [Modulový kontext](../../technika/http-telemetrie.md)

Každý symbol uvedených celých modulů má vlastní významovou kartu. Původní Dart byl vykonán s výslovnými paměťovými náhradami prostředí; to nenahrazuje skutečný Dio transport, platformní kanály ani zkoušku na telefonu.

## Modul `mobile/lib/data/remote/interceptors/error_telemetry_interceptor.dart`

<a id="symbol-e4d18f42580d4510"></a>
### `ErrorTelemetryInterceptor`

**ID:** `SYMBOL-e4d18f42580d4510` · **Umístění:** `mobile/lib/data/remote/interceptors/error_telemetry_interceptor.dart:9`

```dart
class ErrorTelemetryInterceptor
```

Převádí nevyřešené chyby běžného API do lokální diagnostické fronty a původní chybu předá dál.

**Vstupy, výsledek, účinky a meze:** ApiClient jej přidává za AuthInterceptor. Drží ErrorTelemetry, neposílá vlastní HTTP požadavky. Vynechá vyjmenované cesty i všechny 401/426, ostatní klasifikuje a připraví omezený výřez těla. Redakce textů a skutečná fronta patří ErrorTelemetry; nosič ověřil jen předávaná pole a větev handleru.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-4dd8592be4e9dd6a"></a>
### `ErrorTelemetryInterceptor.new`

**ID:** `SYMBOL-4dd8592be4e9dd6a` · **Umístění:** `mobile/lib/data/remote/interceptors/error_telemetry_interceptor.dart:35`

```dart
ErrorTelemetryInterceptor({ErrorTelemetry? telemetry})
      : _telemetry = telemetry ?? ErrorTelemetry.instance
```

Převezme diagnostický záznamník nebo výchozí singleton.

**Vstupy, výsledek, účinky a meze:** Volitelný ErrorTelemetry telemetry umožňuje injekci; null vybere ErrorTelemetry.instance. Konstruktor nic nezaznamenává a neověřuje souhlas.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-0e67dbd9ebc9b085"></a>
### `ErrorTelemetryInterceptor.onError`

**ID:** `SYMBOL-0e67dbd9ebc9b085` · **Umístění:** `mobile/lib/data/remote/interceptors/error_telemetry_interceptor.dart:50`

```dart
void onError(DioException err, ErrorInterceptorHandler handler)
```

Zkusí zaevidovat chybu a následně zavolá next s původní výjimkou.

**Vstupy, výsledek, účinky a meze:** Přebírá DioException a handler. Synchronní chybu _maybeRecord zachytí; záznam se neawaituje. Nemění původní odpověď ani ji neřeší. Asynchronní ochrana uvnitř skutečného ErrorTelemetry.record je samostatná vrstva, nikoli obecný catch nad libovolným Future v tomto interceptoru.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-d19ba464e3280973"></a>
### `ErrorTelemetryInterceptor._maybeRecord`

**ID:** `SYMBOL-d19ba464e3280973` · **Umístění:** `mobile/lib/data/remote/interceptors/error_telemetry_interceptor.dart:60`

```dart
void _maybeRecord(DioException err)
```

Vybere chyby určené k záznamu a sestaví jejich diagnostická pole.

**Vstupy, výsledek, účinky a meze:** Cesty obsahující app-errors, crash-report nebo refreshPath vynechá substring porovnáním. Vynechá 401/426 bez ohledu na výsledek přihlášení. Očekávaný 409 podle HttpConflictPolicy dostane SyncDuplicate.409/sync_duplicate/warning; jinak kind nese typ a případný kód. Předává metodu, syrovou cestu, zprávu, výřez těla a stack do recordHttpError bez čekání. Šablonování cesty/redakce proběhne až tam.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-d85c69e5ae78d2b2"></a>
### `ErrorTelemetryInterceptor._bodyExcerpt`

**ID:** `SYMBOL-d85c69e5ae78d2b2` · **Umístění:** `mobile/lib/data/remote/interceptors/error_telemetry_interceptor.dart:105`

```dart
static String? _bodyExcerpt(dynamic data)
```

Vybere omezenou část odpovědi vhodnou k následné redakci.

**Vstupy, výsledek, účinky a meze:** Null vrátí null; string ořízne. U detail List skládá pouze loc a type mapových položek, ignoruje input/msg/ctx a nemapové položky. Jinak přednost detail → message → error; text ořízne, z mapy vrátí klíče, z jiné hodnoty typ. Neznámá mapa vrátí klíče a jiný typ těla jen název typu. Chyba vrací null. Není samostatným důkazem odstranění všech citlivých textů: i řetězcová odpověď se předává další vrstvě.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-989ef4ea12a019db"></a>
### `ErrorTelemetryInterceptor._clip`

**ID:** `SYMBOL-989ef4ea12a019db` · **Umístění:** `mobile/lib/data/remote/interceptors/error_telemetry_interceptor.dart:149`

```dart
static String _clip(String s)
```

Omezí diagnostický výřez na prvních 600 jednotek délky Dart String.

**Vstupy, výsledek, účinky a meze:** Řetězec do 600 vrátí beze změny, delší vezme substring(0,600). Nerediguje obsah, nepřidává výpustku a nepočítá grafémové znaky. Volá _bodyExcerpt.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

## Modul `mobile/lib/data/remote/interceptors/http_conflict_policy.dart`

<a id="symbol-4f34cb1923f27d18"></a>
### `HttpConflictPolicy`

**ID:** `SYMBOL-4f34cb1923f27d18` · **Umístění:** `mobile/lib/data/remote/interceptors/http_conflict_policy.dart:61`

```dart
class HttpConflictPolicy
```

Rozlišuje očekávaný duplicitní push od skutečných konfliktů, které mají zůstat běžnou chybou.

**Vstupy, výsledek, účinky a meze:** Čistá statická pravidla pro telemetrii. Jediný očekávaný pár je POST /api/v1/meals, po normalizaci; souhlasy a bolus mají výslovný zákaz včetně podcest. Klasifikace nic neukládá, nepotvrzuje úspěch synchronizace a neinterpretuje tělo odpovědi. Očekávaný konflikt zůstane záznamem warning s vlastním kind/code.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-a8ce5be3c03f09f8"></a>
### `HttpConflictPolicy._`

**ID:** `SYMBOL-a8ce5be3c03f09f8` · **Umístění:** `mobile/lib/data/remote/interceptors/http_conflict_policy.dart:63`

```dart
const HttpConflictPolicy._()
```

Zamezí vytváření instancí statické klasifikace konfliktů.

**Vstupy, výsledek, účinky a meze:** Konstantní soukromý konstruktor bez parametrů a účinků. Volající používají statické normalizační a rozhodovací metody.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-e09d1c32bcd23dcb"></a>
### `HttpConflictPolicy.normalizePath`

**ID:** `SYMBOL-e09d1c32bcd23dcb` · **Umístění:** `mobile/lib/data/remote/interceptors/http_conflict_policy.dart:109`

```dart
static String normalizePath(String? raw)
```

Převede relativní nebo absolutní adresu na tvar používaný při klasifikaci konfliktu.

**Vstupy, výsledek, účinky a meze:** Nullable text ořízne, odstraní query a fragment, při přítomnosti :// zkusí URI a vezme path. Převede na malá písmena, doplní úvodní lomítko a odstraní všechna koncová kromě kořene. Neprovádí požadavek, URL-dekódování ani ověření skutečné serverové trasy; je určen pouze pro porovnání v allowlistu.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

<a id="symbol-83ee34fb376e4986"></a>
### `HttpConflictPolicy.isExpectedDuplicate`

**ID:** `SYMBOL-83ee34fb376e4986` · **Umístění:** `mobile/lib/data/remote/interceptors/http_conflict_policy.dart:133`

```dart
static bool isExpectedDuplicate({
    required int? statusCode,
    required String? method,
    required String? path,
  })
```

Vrátí true pouze pro stav 409 a výslovně povolenou metodu a normalizovanou cestu.

**Vstupy, výsledek, účinky a meze:** Po kontrole kódu a neprázdné cesty nejdříve vyloučí přesné neverExpectedPrefixes i jejich podcesty. Metodu ořízne a převede na velká písmena; hledá v expectedDuplicateEndpoints. Null, neznámá metoda, jiné cesty a jiné kódy vracejí false. Vrací rozhodnutí telemetrie; pravidla opakování a DB idempotence jsou jinde.

**Souvislosti:** [Postup, stav a omezení](../../technika/http-telemetrie.md). Konkrétní volající a závislosti jsou rozvedeny v této kartě a technické kapitole.

