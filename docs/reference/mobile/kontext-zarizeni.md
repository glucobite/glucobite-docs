# Kontext zařízení pro diagnostiku

[Reference](../README.md) · [Příjem diagnostiky a kontext zařízení](../../technika/diagnostika-prijem.md)

Úplné karty uvedených modulů. Celé dokumentační ověření: 41 symbolů, 37 kontrol DeviceContext, 67 kontrol serverových schémat/služby/routeru a 4 kontroly předání serverové odpovědi mobilní frontě. Závislosti na skutečném telefonu, databázi, účtu a síti byly výslovně nahrazeny.

## Modul `mobile/lib/core/services/device_context.dart`

<a id="symbol-7b8f0cbeb373379e"></a>
### `DeviceContext`

**ID:** `SYMBOL-7b8f0cbeb373379e` · **Umístění:** `mobile/lib/core/services/device_context.dart:13`

```dart
class DeviceContext
```

Zjišťuje omezený technický kontext telefonu pro diagnostiku, heartbeat a označení klienta exportu.

**Vstupy, výsledek, účinky a meze:** Vlastní memo v jednom isolátu a verzovanou cache v preferencích. Čte jen vyjmenované kategorie z pluginů, nikoli celý jejich výstup. Nemá identitu účtu ani telefonu, ale ani obecnou záruku anonymizace libovolného řetězce. Jednotlivé větve a jejich meze popisuje modulový kontext.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-69b79e14f344b588"></a>
### `DeviceContext._`

**ID:** `SYMBOL-69b79e14f344b588` · **Umístění:** `mobile/lib/core/services/device_context.dart:73`

```dart
DeviceContext._()
```

Vytvoří soukromý singleton bez čtení zařízení.

**Vstupy, výsledek, účinky a meze:** I/O nastává teprve při prime nebo resolve; statická memo je sdílená v isolátu, ne napříč všemi běhy aplikace.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-17e26a501234f872"></a>
### `DeviceContext.knownAppVersion`

**ID:** `SYMBOL-17e26a501234f872` · **Umístění:** `mobile/lib/core/services/device_context.dart:91`

```dart
static String? get knownAppVersion
```

Vrátí verzi z již naplněné memo bez čekání na pluginy.

**Vstupy, výsledek, účinky a meze:** Vrací String nebo null. I když resolve právě vrátil neúplný kontext s verzí, tento getter zůstane null, pokud chyběl model a memo se nenaplnila. ErrorTelemetry podle něj přidává verzi přímo k události.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-e8cffdae0668353a"></a>
### `DeviceContext.cached`

**ID:** `SYMBOL-e8cffdae0668353a` · **Umístění:** `mobile/lib/core/services/device_context.dart:95`

```dart
static Map<String, Object?>? get cached
```

Vrátí obrannou kopii paměťového kontextu nebo null.

**Vstupy, výsledek, účinky a meze:** Žádné čtení preferencí nebo pluginů. Úprava vrácené mapy nepřepíše memo; její hodnoty jsou jednoduché technické kategorie.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-30aed6f97570aa2f"></a>
### `DeviceContext.prime`

**ID:** `SYMBOL-30aed6f97570aa2f` · **Umístění:** `mobile/lib/core/services/device_context.dart:99`

```dart
Future<void> prime()
```

Předem vyvolá resolve při startu aplikace.

**Vstupy, výsledek, účinky a meze:** Awaituje stejný Future, vrací void a nemá vlastní cache nebo timer. main volá tuto přípravu bez čekání na její dokončení.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-c040d132ef7028a5"></a>
### `DeviceContext.resolve`

**ID:** `SYMBOL-c040d132ef7028a5` · **Umístění:** `mobile/lib/core/services/device_context.dart:104`

```dart
Future<Map<String, Object?>?> resolve()
```

Vrátí memo, jinak získá pluginový kontext a případně použije poslední model z preferencí.

**Vstupy, výsledek, účinky a meze:** Kontext s modelem se uloží do memo a best-effort cache. U cache má nově získaná verze aplikace přednost, změna zůstane jen v memo. Cache bez modelu je nepoužitelná; neúplný aktuální výsledek se vrací bez memo, takže další resolve pluginy opakuje. Zachycená chyba vrací minimal. Není TTL ani synchronizace souběžných prvních volání.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-7b5426b9cefe4e10"></a>
### `DeviceContext.resetForTest`

**ID:** `SYMBOL-7b5426b9cefe4e10` · **Umístění:** `mobile/lib/core/services/device_context.dart:137`

```dart
static void resetForTest()
```

Vyprázdní paměťové memo pro opakované zjištění kontextu.

**Vstupy, výsledek, účinky a meze:** Nemaže preferenční cache, data telefonu ani účet. Statická testovací pomůcka má účinek jen v aktuálním isolátu.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-8cecec2375722d23"></a>
### `DeviceContext.compose`

**ID:** `SYMBOL-8cecec2375722d23` · **Umístění:** `mobile/lib/core/services/device_context.dart:145`

```dart
static Map<String, Object?> compose({
    required String platform,
    String? appVersion,
    String? manufacturer,
    String? model,
    String? osVersion,
    int? osSdk,
  })
```

Sestaví mapu z explicitně pojmenovaných technických kategorií a znovu je filtruje.

**Vstupy, výsledek, účinky a meze:** Platform má limit 16 a fallback unknown; verze aplikace 30, OS 60, výrobce 40 malými písmeny, model s výrobcem 60 znaků. SDK jen celé číslo 1–999. Prázdné volitelné hodnoty vynechá. Všechny texty procházejí společnou redakcí. Tato funkce nečte pluginy ani neznámá pole.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-bddde400cb06b7b1"></a>
### `DeviceContext._withMaker`

**ID:** `SYMBOL-bddde400cb06b7b1` · **Umístění:** `mobile/lib/core/services/device_context.dart:175`

```dart
static String? _withMaker(String? maker, String? model)
```

Přidá výrobce před model, pokud jím model již nezačíná.

**Vstupy, výsledek, účinky a meze:** Prázdný otrimovaný model vrátí null. Test prefixu je bez rozlišení velikosti písmen a bez hranice slova, takže i model začínající stejnými písmeny může výrobce potlačit. Délku a redakci řeší volající compose.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-54844b4b922227de"></a>
### `DeviceContext._clean`

**ID:** `SYMBOL-54844b4b922227de` · **Umístění:** `mobile/lib/core/services/device_context.dart:185`

```dart
static String? _clean(String? raw, int max)
```

Předá text společné sanitizaci a požadovanému stropu délky.

**Vstupy, výsledek, účinky a meze:** Null či prázdný výsledek je null. Nemá vlastní sadu regexů; používá sanitizeForTelemetry a jeho doložené meze.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-1dad9dedcf927802"></a>
### `DeviceContext._fromPlugins`

**ID:** `SYMBOL-1dad9dedcf927802` · **Umístění:** `mobile/lib/core/services/device_context.dart:191`

```dart
static Future<Map<String, Object?>?> _fromPlugins()
```

Získá verzi aplikace a dostupné kategorie zařízení pro compose.

**Vstupy, výsledek, účinky a meze:** Android: výrobce, model, SDK a release; iOS: apple, utsname.machine a verze systému. Nečte uživatelské jméno zařízení, sériové číslo nebo reklamní identifikátor. Při chybě device pluginu pokračuje s platformou a fallbackem OS; není to důkaz produktové podpory iOS.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-ddbacc4229b9f638"></a>
### `DeviceContext._appVersion`

**ID:** `SYMBOL-ddbacc4229b9f638` · **Umístění:** `mobile/lib/core/services/device_context.dart:230`

```dart
static Future<String?> _appVersion()
```

Načte version a buildNumber instalace z PackageInfo.

**Vstupy, výsledek, účinky a meze:** Trimuje obě hodnoty; neprázdný build připojí +, při AppConfig.isDebugMode přidá -dev. Chyba pluginu nebo prázdná version vrátí AppBuildInfo.display, bez dalšího přidávání suffixu. Neobnovuje aplikaci ani nekontroluje serverovou verzi.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-357aa1206d505d8f"></a>
### `DeviceContext._platform`

**ID:** `SYMBOL-357aa1206d505d8f` · **Umístění:** `mobile/lib/core/services/device_context.dart:256`

```dart
static String _platform()
```

Přečte Platform.operatingSystem, při chybě vrátí unknown.

**Vstupy, výsledek, účinky a meze:** Čistý kategorický údaj o běhovém prostředí. Model zařízení ani verzi instalace tím nezjišťuje.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-b67c924a05d96dcf"></a>
### `DeviceContext._osVersionFallback`

**ID:** `SYMBOL-b67c924a05d96dcf` · **Umístění:** `mobile/lib/core/services/device_context.dart:264`

```dart
static String? _osVersionFallback()
```

Přečte Platform.operatingSystemVersion pro nedostupný plugin zařízení.

**Vstupy, výsledek, účinky a meze:** Při chybě null. Text následně filtruje compose; nepoužívá localHostname.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-81a9926456c5e5f5"></a>
### `DeviceContext._minimal`

**ID:** `SYMBOL-81a9926456c5e5f5` · **Umístění:** `mobile/lib/core/services/device_context.dart:275`

```dart
static Map<String, Object?> _minimal()
```

Sestaví nejmenší dostupný kontext z platformy a OS.

**Vstupy, výsledek, účinky a meze:** Nezjišťuje model ani verzi aplikace. Při chybě compose vrací pouze platform unknown. resolve jej použije pro svou chybovou větev.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-208246f220533484"></a>
### `DeviceContext._writeCache`

**ID:** `SYMBOL-208246f220533484` · **Umístění:** `mobile/lib/core/services/device_context.dart:288`

```dart
static Future<void> _writeCache(Map<String, Object?> ctx)
```

Serializuje kontext do preferenčního klíče diag_device_context_v1.

**Vstupy, výsledek, účinky a meze:** Chybu načtení preferencí, JSON nebo zápisu loguje a potlačí. Neprovádí retry a jeho selhání nemaže již naplněnou memo.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

<a id="symbol-8ba62d116d7a6401"></a>
### `DeviceContext._readCache`

**ID:** `SYMBOL-8ba62d116d7a6401` · **Umístění:** `mobile/lib/core/services/device_context.dart:297`

```dart
static Future<Map<String, Object?>?> _readCache()
```

Načte a znovu přestaví uložený kontext přes compose.

**Vstupy, výsledek, účinky a meze:** Reload je best effort. Prázdná hodnota, neobjektový JSON, chybný typ String pole nebo kontext bez modelu vracejí null; neznámé klíče se nešíří. SDK přijme jen int, ne řetězec. Cache nemá čas platnosti a sama neprokazuje aktuálnost hardwaru nebo OS.

**Souvislosti:** [Technický průchod](../../technika/diagnostika-prijem.md) navazuje na [mobilní frontu](../../technika/diagnostika-mobil.md), [SQL úložiště a výmaz](../../technika/diagnostika-vymaz.md) a [API kontrakt](../../api/operace/app_errors.md).

