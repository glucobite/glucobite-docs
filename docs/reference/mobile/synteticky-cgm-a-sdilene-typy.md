# Syntetické CGM a sdílené datové typy

[Životní cyklus a skutečné hranice](../../technika/synteticky-cgm-a-sdilene-typy.md) · [Reference](../README.md) · [Dříve popsané výpočtové helpers](cgm-prehled-helpery.md) · [Kontrakty a továrny](cgm-kontrakty-zdroje-registr.md)

Tato reference popisuje 37 vlastních jednotek syntetického driveru a služby. Zároveň odděluje sdílené DTO, enumy a čisté pomocníky, které využívá i běžné zobrazení Přehledu nebo Dexcomu. Název `mock_cgm_service.dart` proto neznamená, že každé jeho použití spouští generátor.

Zdroje byly přečteny 5. listopadu 2026. Žádné glukózové vzorky se při této práci negenerovaly, aplikace, DB, notifikace ani zařízení nebyly spuštěny. Všechny konkrétní příklady jsou **NOT_EXECUTED**. Metody `calculateTrend`, `calculateTir` a `calculateStats` mají vlastní dřívější [výklad](cgm-prehled-helpery.md); níže zůstávají pouze kontextem a nepřičítají se mezi nových 37 jednotek. Jejich přijatý zdrojový soubor odpovídá aktuálnímu otisku.

`MockCgmDriver` používá pevnou mock identitu vlastníka. Její doslovná hodnota je v bezpečném výřezu helperu symbolická; nejde o doslovný spustitelný fragment. Výřez má oddělený otisk od přesného původního regionu. Skutečný účet, token ani databázový řádek se nečetly.

## Pole a typy

Final reference neznamená hlubokou neměnnost všech objektů. Především služba drží měnitelnou historii, driver sdílenou službu a nullable subscription. Dvě TITR konstanty jsou jen kontextem dříve přijatého výpočtu, nikoli novým klinickým posudkem.

| Vlastník a pole | Typ | Výchozí stav nebo povinnost |
| --- | --- | --- |
| `GlucoseReading.timestamp` | `DateTime` | required |
| `GlucoseReading.value` | `double` | required; contract mmol/L |
| `MockCgmService._baseMin` | `double` | static const 4.0 |
| `MockCgmService._baseMax` | `double` | static const 12.0 |
| `MockCgmService._noise` | `double` | static const 0.3 |
| `MockCgmService._periodMinutes` | `int` | static const 90 |
| `MockCgmService._intervalSeconds` | `int` | static const 60 |
| `MockCgmService._random` | `Random` | final `Random`(42), constructor argument ignored |
| `MockCgmService._readings` | `List<GlucoseReading>` | final [] |
| `MockCgmService._timer` | `Timer?` | null |
| `MockCgmService._controller` | `StreamController<GlucoseReading>` | final broadcast(), sync false default |
| `MockCgmService.titrLow` | `double` | static const 3.9, accepted calculateTir context only |
| `MockCgmService.titrHigh` | `double` | static const 7.8, accepted calculateTir context only |
| `TirResult.inRange` | `double` | required |
| `TirResult.belowRange` | `double` | required |
| `TirResult.aboveRange` | `double` | required |
| `TirResult.tightRange` | `double` | 0 |
| `QuickStats.average` | `double` | required |
| `QuickStats.min` | `double` | required |
| `QuickStats.max` | `double` | required |
| `QuickStats.count` | `int` | required |
| `MockCgmDriver._cgmService` | `MockCgmService` | required, final |
| `MockCgmDriver._dao` | `GlucoseReadingDao` | required, final |
| `MockCgmDriver.notificationService` | `NotificationService?` | null, final |
| `MockCgmDriver._uuid` | `Uuid` | final const `Uuid`() |
| `MockCgmDriver._sub` | `StreamSubscription<GlucoseReading>?` | null |
| `MockCgmDriver._initialized` | `bool` | false |

## Jednotky

- [`MockCgmDriver`](#symbol-71fde6388e1975b6)
- [`MockCgmDriver.new`](#symbol-bf923aa3a170a747)
- [`MockCgmDriver.type`](#symbol-f3ac8cd9f6c381e1)
- [`MockCgmDriver.glucoseStream`](#symbol-9092731f9244c0c0)
- [`MockCgmDriver.startScanning`](#symbol-5610c94e3606c36c)
- [`MockCgmDriver.stopScanning`](#symbol-ab888f9a14d06670)
- [`MockCgmDriver.activateSensor`](#symbol-016a56ddd9fb6a4c)
- [`MockCgmDriver._persistHistory`](#symbol-05c8a2b36165a595)
- [`MockCgmDriver._persistHistory.@map:1`](#symbol-20ebacc8d9646598)
- [`MockCgmDriver._persistReading`](#symbol-b54fa243e70c9186)
- [`MockCgmDriver._toCompanion`](#symbol-3e09313a2b9ae3fd)
- [`GlucoseReading`](#symbol-22ffdf3bf8659ed4)
- [`GlucoseReading.new`](#symbol-471128e9debe24a9)
- [`GlucoseTrend`](#symbol-c56af903510c8e36)
- [`MockCgmService`](#symbol-280dbfd65dfd109c)
- [`MockCgmService.glucoseStream`](#symbol-7f6c72a96e0c4dd6)
- [`MockCgmService.readings`](#symbol-e2b62f50c3b29702)
- [`MockCgmService.currentReading`](#symbol-52e5393bea0fc852)
- [`MockCgmService.currentTrend`](#symbol-2761b9d21d9eff81)
- [`MockCgmService.new`](#symbol-62cfec817966dc9c)
- [`MockCgmService.start`](#symbol-42b122d5165c6025)
- [`MockCgmService.start.@periodic:1`](#symbol-3ba8e07263cf5465)
- [`MockCgmService.stop`](#symbol-1e404227550e80ba)
- [`MockCgmService.dispose`](#symbol-4f0eb3f9b6321c27)
- [`MockCgmService._generateReading`](#symbol-26a7e287fe73e73d)
- [`MockCgmService._trimOldReadings`](#symbol-a58a3f9de1c21331)
- [`MockCgmService._trimOldReadings.@removeWhere:1`](#symbol-2a825c8d75507bfa)
- [`MockCgmService.trendArrow`](#symbol-8d2ed428147aa346)
- [`MockCgmService.trendName`](#symbol-dd1f1ad2c46d1b20)
- [`MockCgmService.getReadingsForLastHours`](#symbol-f80eb67010430f98)
- [`MockCgmService.getReadingsForLastHours.@where:1`](#symbol-91000aeaa401a77d)
- [`MockCgmService.getZone`](#symbol-00e6f97b3e5339b4)
- [`TirResult`](#symbol-a36f246b9502c421)
- [`TirResult.new`](#symbol-ea59e3cf8ffb3f6a)
- [`QuickStats`](#symbol-647daa1c1214f75b)
- [`QuickStats.new`](#symbol-3ccad5bdc91566d3)
- [`GlucoseZone`](#symbol-92eada80b4198232)

<a id="symbol-71fde6388e1975b6"></a>

## `MockCgmDriver`

**Identita:** `SYMBOL-71fde6388e1975b6`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:14–100`.

**Deklarace:** `class MockCgmDriver extends CgmSensorDriver`

**Vstupy a typy.** Služba `MockCgmService`, DAO a optional `NotificationService?`.

**Účel.** Adaptuje výslovně syntetickou službu na rozhraní CGM driveru.

**Průběh.** Předává stream, při startu spouští službu a zkouší uložit historii; další události předává DAO a volitelně notifikační službě.

**Výsledek.** Driver s type mock, nikoli skutečný senzor.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Registrace v DI není spuštění. Aktivace vracející true neověřuje NFC; výsledky mají syntetický původ.

**Souběh a životní cyklus.** Sdílí dodanou službu, vlastní _initialized a _sub; chybí společná generation/in-flight ochrana.

**Návaznosti.** DI vytvoří instanci s notifikacemi; přijatá SensorRegistry může vytvořit jinou bez nich. Vnější startScanning call nebyl nalezen.

**Ruční příklad SYN37-01 — NOT_EXECUTED.** Dvě wrapper instance mohou sdílet stejný generátor, ale mít různé subscriptions a initialized flagy.

Kompozitní karta navazuje na pole a vlastní členské definice. Celé opakované tělo třídy zůstává v pracovní evidenci; staré přijaté členy mají vlastní odkazy.

<a id="symbol-bf923aa3a170a747"></a>

## `MockCgmDriver.new`

**Identita:** `SYMBOL-bf923aa3a170a747`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:15–20`.

**Deklarace:** `MockCgmDriver({required MockCgmService cgmService, required GlucoseReadingDao dao, this.notificationService,}) : _cgmService = cgmService, _dao = dao;`

**Vstupy a typy.** Required služba a DAO; `NotificationService?` notificationService=null.

**Účel.** Uloží konkrétní závislosti.

**Průběh.** Reference zůstávají stejné, _sub=null a _initialized=false jsou pole instance.

**Výsledek.** `MockCgmDriver`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Konstruktor sám netestuje účet, DB ani dostupnost zařízení.

**Souběh a životní cyklus.** Závislosti se nekopírují a jejich vlastnictví se neukončuje automaticky.

**Návaznosti.** injection.dart a SensorRegistry jako bounded přijatý kontext.

**Ruční příklad SYN37-02 — NOT_EXECUTED.** Vynechaná notificationService vede k žádnému volání jejího checku v callbacku, nikoli k implicitnímu lookupu.

Doslovný výřez jednotky:

```dart
  MockCgmDriver({
    required MockCgmService cgmService,
    required GlucoseReadingDao dao,
    this.notificationService,
  })  : _cgmService = cgmService,
        _dao = dao;
```

<a id="symbol-f3ac8cd9f6c381e1"></a>

## `MockCgmDriver.type`

**Identita:** `SYMBOL-f3ac8cd9f6c381e1`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:30–30`.

**Deklarace:** `SensorType get type => SensorType.mock;`

**Vstupy a typy.** Bez argumentů.

**Účel.** Vrátí pevný štítek zdroje.

**Průběh.** Přímý návrat mock bez dotazu na hardware.

**Výsledek.** SensorType.mock.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Není to detekce skutečného typu senzoru.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** CgmSensorDriver kontrakt.

**Ruční příklad SYN37-03 — NOT_EXECUTED.** Štítek je mock i před prvním startem.

Doslovný výřez jednotky:

```dart
  SensorType get type => SensorType.mock;
```

<a id="symbol-9092731f9244c0c0"></a>

## `MockCgmDriver.glucoseStream`

**Identita:** `SYMBOL-9092731f9244c0c0`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:33–33`.

**Deklarace:** `Stream<GlucoseReading> get glucoseStream => _cgmService.glucoseStream;`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zpřístupní stream dodané služby.

**Průběh.** Vrací stejný broadcast stream, nepřidává mapování nebo replay historie.

**Výsledek.** `Stream<GlucoseReading>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Odběr sám neznamená uloženou DB historii nebo fyzické měření.

**Souběh a životní cyklus.** Životnost controlleru patří službě; stream si driver nevytváří znovu.

**Návaznosti.** Vnější odběratel přes CgmSensorDriver; zde nedoložen aktivní vnější start.

**Ruční příklad SYN37-04 — NOT_EXECUTED.** Pozdní subscriber nedostane dřívější prefill jako replay.

Doslovný výřez jednotky:

```dart
  Stream<GlucoseReading> get glucoseStream => _cgmService.glucoseStream;
```

<a id="symbol-5610c94e3606c36c"></a>

## `MockCgmDriver.startScanning`

**Identita:** `SYMBOL-5610c94e3606c36c`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:36–47`.

**Deklarace:** `Future<void> startScanning()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Spustí generátor a začne jeho události ukládat.

**Průběh.** Nejprve service.start. Při !_initialized nastaví true před await _persistHistory. Až potom _sub ??= stream.listen(_persistReading).

**Výsledek.** `Future<void>`.

**Vedlejší účinky.** Generátor/timer, případný batch DAO zápis a subscription; při skutečném volání by šlo o účinky.

**Chyby a omezení.** Při selhání batch zůstává initialized=true, služba může běžet a listener ještě chybět. Není catch ani rollback.

**Souběh a životní cyklus.** Události během await mohou minout driver listener; souběžný stop může být překonán pozdějším připojením listeneru.

**Návaznosti.** Rozhraní driveru; v mobile/lib nebyl nalezen vnější startScanning caller.

**Ruční příklad SYN37-05 — NOT_EXECUTED.** Hypotetické selhání první history persistence může způsobit, že další start batch přeskočí; tento scénář nebyl spuštěn.

Doslovný výřez jednotky:

```dart
  Future<void> startScanning() async {
    _cgmService.start();

    if (!_initialized) {
      _initialized = true;
      // Persist the pre-filled 3h history to DB.
      await _persistHistory();
    }

    // Subscribe to new readings and persist each one.
    _sub ??= _cgmService.glucoseStream.listen(_persistReading);
  }
```

<a id="symbol-ab888f9a14d06670"></a>

## `MockCgmDriver.stopScanning`

**Identita:** `SYMBOL-ab888f9a14d06670`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:50–54`.

**Deklarace:** `Future<void> stopScanning()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zkusí ukončit odběr a generátor.

**Průběh.** Await cancel existujícího _sub, potom _sub=null a service.stop.

**Výsledek.** `Future<void>`.

**Vedlejší účinky.** Cancellation a zastavení sdíleného timeru.

**Chyby a omezení.** Chyba cancel může zabránit vynulování i zastavení služby. Initialized se neresetuje a data se nemažou.

**Souběh a životní cyklus.** Nečeká na jiné start/batch operace ani nezneplatňuje jejich continuation.

**Návaznosti.** CgmSensorDriver kontrakt.

**Ruční příklad SYN37-06 — NOT_EXECUTED.** Start čekající na DB může po dokončeném stopu teprve připojit listener.

Doslovný výřez jednotky:

```dart
  Future<void> stopScanning() async {
    await _sub?.cancel();
    _sub = null;
    _cgmService.stop();
  }
```

<a id="symbol-016a56ddd9fb6a4c"></a>

## `MockCgmDriver.activateSensor`

**Identita:** `SYMBOL-016a56ddd9fb6a4c`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:57–60`.

**Deklarace:** `Future<bool> activateSensor(Uint8List nfcData)`

**Vstupy a typy.** `Uint8List` nfcData, nepoužitý.

**Účel.** Splní mock aktivační rozhraní bez hardwaru.

**Průběh.** Async tělo vrací true a data nečte.

**Výsledek.** `Future<bool>` s true.

**Vedlejší účinky.** Žádné NFC/BLE nebo DAO.

**Chyby a omezení.** True neprokazuje fyzickou aktivaci ani správná data senzoru.

**Souběh a životní cyklus.** Žádný stav relace se zde nenastaví.

**Návaznosti.** CgmSensorDriver kontrakt.

**Ruční příklad SYN37-07 — NOT_EXECUTED.** Prázdná syntetická data nejsou touto metodou odmítnuta, ale nedokládají funkční senzor.

Doslovný výřez jednotky:

```dart
  Future<bool> activateSensor(Uint8List nfcData) async {
    // Mock driver doesn't need NFC activation.
    return true;
  }
```

<a id="symbol-05c8a2b36165a595"></a>

## `MockCgmDriver._persistHistory`

**Identita:** `SYMBOL-05c8a2b36165a595`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:63–69`.

**Deklarace:** `Future<void> _persistHistory()`

**Vstupy a typy.** Bez argumentů; čte snapshot service.readings.

**Účel.** Připraví a předá aktuální paměťovou historii DAO.

**Průběh.** Prázdný snapshot return. Jinak map _toCompanion na nový list a await insertBatch.

**Výsledek.** `Future<void>`.

**Vedlejší účinky.** Příprava nových UUID/časových metadat a pokus batch zápisu.

**Chyby a omezení.** Bez catch a bez vlastního ověření počtu zapsaných řádků; výsledek závisí na DAO.

**Souběh a životní cyklus.** Snapshot nezahrnuje pozdější tiky během await a metoda je zpětně nedoplňuje.

**Návaznosti.** První startScanning dané instance.

**Ruční příklad SYN37-08 — NOT_EXECUTED.** Nový tik po vytvoření snapshotu, před listenerem, nemusí být uložen ani touto batch ani live callbackem.

Doslovný výřez jednotky:

```dart
  Future<void> _persistHistory() async {
    final readings = _cgmService.readings;
    if (readings.isEmpty) return;

    final entries = readings.map((r) => _toCompanion(r)).toList();
    await _dao.insertBatch(entries);
  }
```

<a id="symbol-20ebacc8d9646598"></a>

## `MockCgmDriver._persistHistory.@map:1`

**Identita:** `SYMBOL-20ebacc8d9646598`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:67–67`.

**Deklarace:** `(r) => _toCompanion(r)`

**Typ callbacku v této vazbě:** `GlucoseReadingsTableCompanion Function(GlucoseReading r)`.

**Vstupy a typy.** `GlucoseReadingsTableCompanion` Function(`GlucoseReading` r).

**Účel.** Převede jeden prvek snapshotu.

**Průběh.** Volá _toCompanion beze změny vstupu.

**Výsledek.** `GlucoseReadingsTableCompanion`.

**Vedlejší účinky.** Čtení hodin a UUID přes helper, zatím žádný DB zápis.

**Chyby a omezení.** Výjimka helperu přeruší tvorbu celého listu.

**Souběh a životní cyklus.** Synchronní map callback, ne async.

**Návaznosti.** _persistHistory před insertBatch.

**Ruční příklad SYN37-09 — NOT_EXECUTED.** Převod listu ještě není potvrzení uložení řádků.

Doslovný výřez jednotky:

```dart
    final entries = readings.map((r) => _toCompanion(r)).toList();
```

<a id="symbol-b54fa243e70c9186"></a>

## `MockCgmDriver._persistReading`

**Identita:** `SYMBOL-b54fa243e70c9186`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:72–83`.

**Deklarace:** `void _persistReading(GlucoseReading reading)`

**Vstupy a typy.** `GlucoseReading` reading.

**Účel.** Zahájí uložení live syntetické události a volitelný notifikační check.

**Průběh.** Volá DAO.insertReading bez await. Z paměťové historie vezme přijatý calculateTrend a trendName, potom optional notificationService.checkGlucoseReading opět bez await.

**Výsledek.** `void`.

**Vedlejší účinky.** Zahájený DB požadavek a možný notifikační evaluator.

**Chyby a omezení.** Úspěšné zahájení není dokončený zápis. Synchronous chyba helperu/DAO přeruší zbytek, asynchronní chyba nemá zde catch; notifikace může být zahájena před výsledkem DB.

**Souběh a životní cyklus.** Subscription callback je `void`, neposkytuje backpressure ani transakci mezi zápisem a notifikací.

**Návaznosti.** Listener vytvořený startScanning.

**Ruční příklad SYN37-10 — NOT_EXECUTED.** Dokončení callbacku neprokazuje, že DAO write už uspěl nebo byla doručena notifikace.

Doslovný výřez jednotky:

```dart
  void _persistReading(GlucoseReading reading) {
    _dao.insertReading(_toCompanion(reading));
    // Check glucose thresholds for notifications.
    final readings = _cgmService.readings;
    final trend = MockCgmService.trendName(
      MockCgmService.calculateTrend(readings),
    );
    notificationService?.checkGlucoseReading(
      value: reading.value,
      trend: trend,
    );
  }
```

<a id="symbol-3e09313a2b9ae3fd"></a>

## `MockCgmDriver._toCompanion`

**Identita:** `SYMBOL-3e09313a2b9ae3fd`. **Umístění:** `mobile/lib/core/drivers/mock_cgm_driver.dart:85–99`.

**Deklarace:** `GlucoseReadingsTableCompanion _toCompanion(GlucoseReading r)`

**Vstupy a typy.** `GlucoseReading` r.

**Účel.** Sestaví lokální řádek označený jako mock.

**Průběh.** Čte `DateTime`.now, vytvoří fresh UUID, přiřadí pevného symbolického ownera, value/timestamp ze vstupu, source mock, pending a false calibration/deleted.

**Výsledek.** `GlucoseReadingsTableCompanion`.

**Vedlejší účinky.** Čtení hodin a generování UUID; bez samotného insert.

**Chyby a omezení.** Owner se neodvozuje od nynějšího účtu. Nekontroluje finite, stáří ani klinickou správnost; fresh UUID není stabilní dedup klíč.

**Souběh a životní cyklus.** Stejný vstup může dostat jiné UUID/metadata při každém převodu.

**Návaznosti.** History map a live persistence.

**Ruční příklad SYN37-11 — NOT_EXECUTED.** Opakovaný převod stejného bodu nezachovává shodné localUuid; žádný skutečný UUID nebyl vytvořen.

Bezpečný symbolický výřez: pevný owner je vynechán; nejde o doslovný původní ani spustitelný kód.

```dart
  GlucoseReadingsTableCompanion _toCompanion(GlucoseReading r) {
    final now = DateTime.now();
    return GlucoseReadingsTableCompanion(
      localUuid: Value(_uuid.v4()),
      userId: const Value(<MOCK_OWNER_SYMBOLIC>),
      value: Value(r.value),
      timestamp: Value(r.timestamp),
      source: const Value('mock'),
      isCalibration: const Value(false),
      isDeleted: const Value(false),
      syncStatus: const Value('pending'),
      createdAtLocal: Value(now),
      updatedAtLocal: Value(now),
    );
  }
```

<a id="symbol-22ffdf3bf8659ed4"></a>

## `GlucoseReading`

**Identita:** `SYMBOL-22ffdf3bf8659ed4`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:5–10`.

**Deklarace:** `class GlucoseReading`

**Vstupy a typy.** Required `DateTime` timestamp a `double` value.

**Účel.** Sdílený objekt časované glykémie.

**Průběh.** Dvě final pole; value má v tomto kontraktu mmol/L, ale DTO samo nepřevádí ani neověřuje jednotku.

**Výsledek.** `GlucoseReading`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Nemá source/owner ani synthetic flag, takže původ nelze odvodit pouze z instance. Bez validity/finite/age guardu.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** Generátor i běžné Dashboard/Dexcom datové cesty.

**Ruční příklad SYN37-12 — NOT_EXECUTED.** Stejný DTO typ se může vytvořit z vybrané DAO hodnoty bez spuštění mock generátoru.

Kompozitní karta navazuje na pole a vlastní členské definice. Celé opakované tělo třídy zůstává v pracovní evidenci; staré přijaté členy mají vlastní odkazy.

<a id="symbol-471128e9debe24a9"></a>

## `GlucoseReading.new`

**Identita:** `SYMBOL-471128e9debe24a9`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:9–9`.

**Deklarace:** `const GlucoseReading({required this.timestamp, required this.value});`

**Vstupy a typy.** Required `DateTime` timestamp, `double` value.

**Účel.** Uloží hodnotu a čas.

**Průběh.** Field-formal přiřazení bez dalších větví.

**Výsledek.** `GlucoseReading`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Nekontroluje budoucnost, rozsah nebo finite value a nepřidává původ.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** Generator a callery vytvářející DTO z DAO/API.

**Ruční příklad SYN37-13 — NOT_EXECUTED.** Vlastní timestamp zůstane předaným datem, konstruktor ho nenahradí now.

Doslovný výřez jednotky:

```dart
  const GlucoseReading({required this.timestamp, required this.value});
```

<a id="symbol-c56af903510c8e36"></a>

## `GlucoseTrend`

**Identita:** `SYMBOL-c56af903510c8e36`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:13–20`.

**Deklarace:** `enum GlucoseTrend`

**Vstupy a typy.** Šest konstant risingFast/rising/stable/falling/fallingFast/unknown.

**Účel.** Sdílený kategoriální štítek trendu.

**Průběh.** Samotný enum nepočítá rychlost; přijatý calculateTrend má vlastní starší výklad.

**Výsledek.** `GlucoseTrend`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Komentářové prahy nejsou nový klinický nebo vendor důkaz.

**Souběh a životní cyklus.** Konstanty nemají mutable stav.

**Návaznosti.** Přijatý trendový helper, šipky, texty a callery.

**Ruční příklad SYN37-14 — NOT_EXECUTED.** Unknown je explicitní štítek, nikoli záruka stabilní glykémie.

Doslovný výřez jednotky:

```dart
enum GlucoseTrend {
  risingFast, // > +0.17
  rising, // +0.06 to +0.17
  stable, // ±0.06
  falling, // -0.06 to -0.17
  fallingFast, // < -0.17
  unknown,
}
```

<a id="symbol-280dbfd65dfd109c"></a>

## `MockCgmService`

**Identita:** `SYMBOL-280dbfd65dfd109c`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:28–262`.

**Deklarace:** `class MockCgmService`

**Vstupy a typy.** Interní list, controller, timer, `Random` a konstanty; volitelný `Random?` constructor parametr.

**Účel.** Odděluje syntetický generátor od sdílených typů a pomocníků.

**Průběh.** Generator tvoří sinusové body a drží historii. Pure helpers mohou používat běžné obrazovky; calculateTrend/Tir/Stats zůstávají starším přijatým kontextem.

**Výsledek.** Služba s paměťovým stavem.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Název souboru neznamená, že všechna DTO a helpers jsou výhradně mock. Konstruktor sám generátor nespustí.

**Souběh a životní cyklus.** Vlastní timer/controller; stop uchová list i `Random` stav.

**Návaznosti.** DI registruje singleton; `MockCgmDriver` volá start/stop.

**Ruční příklad SYN37-15 — NOT_EXECUTED.** Čtení statické trendArrow nebo getZone nesestavuje a nespouští službu.

Kompozitní karta navazuje na pole a vlastní členské definice. Celé opakované tělo třídy zůstává v pracovní evidenci; staré přijaté členy mají vlastní odkazy.

<a id="symbol-7f6c72a96e0c4dd6"></a>

## `MockCgmService.glucoseStream`

**Identita:** `SYMBOL-7f6c72a96e0c4dd6`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:41–41`.

**Deklarace:** `Stream<GlucoseReading> get glucoseStream => _controller.stream;`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zpřístupní nové události.

**Průběh.** Vrací broadcast stream bez historie/replay; controller má defaultní async dispatch.

**Výsledek.** `Stream<GlucoseReading>`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Bez přihlášeného listeneru se události pro pozdější odběratele neukládají.

**Souběh a životní cyklus.** Životnost controlleru končí dispose, nikoli stop.

**Návaznosti.** Driver a případní vnější odběratelé.

**Ruční příklad SYN37-16 — NOT_EXECUTED.** Historické prefill body se samy nestanou událostmi pro nového subscriberu.

Doslovný výřez jednotky:

```dart
  Stream<GlucoseReading> get glucoseStream => _controller.stream;
```

<a id="symbol-e2b62f50c3b29702"></a>

## `MockCgmService.readings`

**Identita:** `SYMBOL-e2b62f50c3b29702`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:44–44`.

**Deklarace:** `List<GlucoseReading> get readings => List.unmodifiable(_readings);`

**Vstupy a typy.** Bez argumentů.

**Účel.** Vrátí neměnitelný snapshot seznamu.

**Průběh.** Vytvoří `List`.unmodifiable z aktuální historie, objekty bodů zůstávají stejné reference.

**Výsledek.** `List<GlucoseReading>`.

**Vedlejší účinky.** Nový list bez IO.

**Chyby a omezení.** Nejde o DAO query ani čerstvý senzorový odběr; list může obsahovat staré/restartem přidané body.

**Souběh a životní cyklus.** Pozdější append služby nepřidá položku do již vráceného snapshotu.

**Návaznosti.** History persistence a trendový caller.

**Ruční příklad SYN37-17 — NOT_EXECUTED.** Nelze do vráceného seznamu přidávat, ale samotné čtení nezastaví generátor.

Doslovný výřez jednotky:

```dart
  List<GlucoseReading> get readings => List.unmodifiable(_readings);
```

<a id="symbol-52e5393bea0fc852"></a>

## `MockCgmService.currentReading`

**Identita:** `SYMBOL-52e5393bea0fc852`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:47–48`.

**Deklarace:** `GlucoseReading? get currentReading => _readings.isEmpty ? null : _readings.last;`

**Vstupy a typy.** Bez argumentů.

**Účel.** Vrátí poslední vložený bod.

**Průběh.** Prázdný list null, jinak last bez třídění a časového filtru.

**Výsledek.** `GlucoseReading?`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Poslední vložený nemusí být největší timestamp nebo právě čerstvý bod.

**Souběh a životní cyklus.** Stop/dispose paměť nečistí.

**Návaznosti.** Případný čtenář lokální služby.

**Ruční příklad SYN37-18 — NOT_EXECUTED.** Po stop může getter stále vracet dřívější bod.

Doslovný výřez jednotky:

```dart
  GlucoseReading? get currentReading =>
      _readings.isEmpty ? null : _readings.last;
```

<a id="symbol-2761b9d21d9eff81"></a>

## `MockCgmService.currentTrend`

**Identita:** `SYMBOL-2761b9d21d9eff81`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:51–51`.

**Deklarace:** `GlucoseTrend get currentTrend => calculateTrend(_readings);`

**Vstupy a typy.** Bez argumentů.

**Účel.** Předá aktuální paměťovou historii přijatému výpočtu.

**Průběh.** Pouze deleguje calculateTrend; žádný nový algoritmus trendu zde není.

**Výsledek.** `GlucoseTrend`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Nečte DAO a neověřuje původ historie. Staré numerical cases se neopakují.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** Případní čtenáři služby.

**Ruční příklad SYN37-19 — NOT_EXECUTED.** Getter pracuje s interním listem, nikoli samostatně načteným oknem DB.

Doslovný výřez jednotky:

```dart
  GlucoseTrend get currentTrend => calculateTrend(_readings);
```

<a id="symbol-62cfec817966dc9c"></a>

## `MockCgmService.new`

**Identita:** `SYMBOL-62cfec817966dc9c`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:54–59`.

**Deklarace:** `MockCgmService({Random? random})`

**Vstupy a typy.** Optional `Random?` random=null.

**Účel.** Vytvoří paměťovou službu.

**Průběh.** Vlastní _random je final `Random`(42). If random!=null má prázdné tělo; předaný generátor se nepřiřadí ani nepoužije.

**Výsledek.** `MockCgmService`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Komentář o možnosti vlastní `Random` není implementovaný kontrakt. Pevný seed není důkaz stejných časovaných výstupů napříč verzemi/běhy.

**Souběh a životní cyklus.** Prázdný list a null timer; žádný start.

**Návaznosti.** DI volá bez argumentu.

**Ruční příklad SYN37-20 — NOT_EXECUTED.** Předání jiné `Random` instance samo nezmění interní _random.

Doslovný výřez jednotky:

```dart
  MockCgmService({Random? random}) {
    if (random != null) {
      // For testing — we can't reassign final, so we use the provided seed.
      // In production the default Random(42) is used.
    }
  }
```

<a id="symbol-42b122d5165c6025"></a>

## `MockCgmService.start`

**Identita:** `SYMBOL-42b122d5165c6025`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:62–88`.

**Deklarace:** `void start()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zahájí syntetickou historii a periodické události.

**Průběh.** Při nenull timer return. Jinak přidá 180 historických bodů a současný 181. bod; jen současný emituje. Až potom vytvoří `Timer`.periodic s intervalem 60 s. Původní list nemaže a před prvním tikem netrimuje.

**Výsledek.** `void`.

**Vedlejší účinky.** Volání generátoru, append, controller.add a timer.

**Chyby a omezení.** Bez catch/closed guardu; chyba může nechat částečný list bez timeru. Po dispose může add selhat.

**Souběh a životní cyklus.** Stop dovolí další start, který přidá novou sadu do uchované historie.

**Návaznosti.** `MockCgmDriver`.startScanning.

**Ruční příklad SYN37-21 — NOT_EXECUTED.** Restart po stop může dočasně zvětšit historii o dalších 181 bodů; žádné vzorky se zde negenerovaly.

Doslovný výřez jednotky:

```dart
  void start() {
    if (_timer != null) return; // already running

    // Pre-fill 3h of historical data (180 readings, 1 per minute).
    final now = DateTime.now();
    for (var i = 180; i > 0; i--) {
      final ts = now.subtract(Duration(minutes: i));
      final reading = _generateReading(ts);
      _readings.add(reading);
    }

    // Add current reading.
    final current = _generateReading(now);
    _readings.add(current);
    _controller.add(current);

    // Emit new reading every minute.
    _timer = Timer.periodic(
      const Duration(seconds: _intervalSeconds),
      (_) {
        final reading = _generateReading(DateTime.now());
        _readings.add(reading);
        _trimOldReadings();
        _controller.add(reading);
      },
    );
  }
```

<a id="symbol-3ba8e07263cf5465"></a>

## `MockCgmService.start.@periodic:1`

**Identita:** `SYMBOL-3ba8e07263cf5465`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:81–86`.

**Deklarace:** `(_) { ... }`

**Typ callbacku v této vazbě:** `void Function(Timer timer)`.

**Vstupy a typy.** `void` Function(`Timer` timer); argument _ je nepoužitý.

**Účel.** Vytvoří a emituje jeden časovaný syntetický bod.

**Průběh.** `DateTime`.now→_generateReading→append→trim→add.

**Výsledek.** `void`.

**Vedlejší účinky.** Hodiny, `Random`/generator, změna listu a stream událost.

**Chyby a omezení.** Bez vlastního catch, ověření controlleru nebo persistence.

**Souběh a životní cyklus.** Interval 60 s není hard realtime garance; timer callback neběží jako await pipeline.

**Návaznosti.** `Timer`.periodic v start.

**Ruční příklad SYN37-22 — NOT_EXECUTED.** Při chybě add může být bod už uložen v paměťovém listu.

Doslovný výřez jednotky:

```dart
      (_) {
        final reading = _generateReading(DateTime.now());
        _readings.add(reading);
        _trimOldReadings();
        _controller.add(reading);
      },
```

<a id="symbol-1e404227550e80ba"></a>

## `MockCgmService.stop`

**Identita:** `SYMBOL-1e404227550e80ba`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:91–94`.

**Deklarace:** `void stop()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zruší periodic timer.

**Průběh.** Cancel pokud existuje, potom timer=null.

**Výsledek.** `void`.

**Vedlejší účinky.** Cancellation timeru.

**Chyby a omezení.** Nemaže data, neuzavírá stream a neresetuje `Random`.

**Souběh a životní cyklus.** Nečeká na vnější DAO Futures nebo jiné wrappery sdílené služby.

**Návaznosti.** Driver.stopScanning a service.dispose.

**Ruční příklad SYN37-23 — NOT_EXECUTED.** Po stop zůstane snapshot historie dostupný.

Doslovný výřez jednotky:

```dart
  void stop() {
    _timer?.cancel();
    _timer = null;
  }
```

<a id="symbol-4f0eb3f9b6321c27"></a>

## `MockCgmService.dispose`

**Identita:** `SYMBOL-4f0eb3f9b6321c27`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:97–100`.

**Deklarace:** `void dispose()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Zahájí ukončení služby.

**Průběh.** Volá stop a controller.close bez await.

**Výsledek.** `void`, bez dokončovacího `Future`.

**Vedlejší účinky.** Zastaví timer a zavře controller.

**Chyby a omezení.** Bez dispose flagu, clear historie nebo bezpečné obnovy controlleru.

**Souběh a životní cyklus.** Čekající DB zápisy neřeší; následný start nemá zvláštní guard proti closed.

**Návaznosti.** Vnější vlastník služby, zde nedoložen automatický DI disposal.

**Ruční příklad SYN37-24 — NOT_EXECUTED.** Návrat dispose není potvrzení dokončení všech listenerů nebo DAO zápisů.

Doslovný výřez jednotky:

```dart
  void dispose() {
    stop();
    _controller.close();
  }
```

<a id="symbol-26a7e287fe73e73d"></a>

## `MockCgmService._generateReading`

**Identita:** `SYMBOL-26a7e287fe73e73d`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:103–115`.

**Deklarace:** `GlucoseReading _generateReading(DateTime ts)`

**Vstupy a typy.** `DateTime` ts.

**Účel.** Sestaví výslovně syntetický bod.

**Průběh.** MinutesSinceEpoch/60000, phase modulo 90, sin(2πphase), center 8 / amplitude 4, random noise 0.3, clamp 2..25 a round přes toStringAsFixed(1)→`double`.parse.

**Výsledek.** `GlucoseReading` s původním ts.

**Vedlejší účinky.** Posune interní `Random` stav; nečte senzor.

**Chyby a omezení.** Sinusový předpis a poznámky nejsou pacientská fyziologie, validace nebo fyzické měření.

**Souběh a životní cyklus.** Výsledek závisí na ts a pořadí `Random` volání, seed se při stop neresetuje.

**Návaznosti.** start prefill a periodic callback.

**Ruční příklad SYN37-25 — NOT_EXECUTED.** Stejný čas při jiném pořadí `Random` volání nemusí mít stejnou hodnotu; generator nebyl spuštěn.

Doslovný výřez jednotky:

```dart
  GlucoseReading _generateReading(DateTime ts) {
    const amplitude = (_baseMax - _baseMin) / 2; // 4.0
    const center = _baseMin + amplitude; // 8.0
    final minutesSinceEpoch = ts.millisecondsSinceEpoch / 60000;
    final phase = (minutesSinceEpoch % _periodMinutes) / _periodMinutes;
    final sineValue = sin(2 * pi * phase);
    final noise = (_random.nextDouble() * 2 - 1) * _noise;
    final value = (center + amplitude * sineValue + noise).clamp(2.0, 25.0);
    return GlucoseReading(
      timestamp: ts,
      value: double.parse(value.toStringAsFixed(1)),
    );
  }
```

<a id="symbol-a58a3f9de1c21331"></a>

## `MockCgmService._trimOldReadings`

**Identita:** `SYMBOL-a58a3f9de1c21331`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:118–121`.

**Deklarace:** `void _trimOldReadings()`

**Vstupy a typy.** Bez argumentů.

**Účel.** Odstraní příliš staré paměťové položky.

**Průběh.** Čte nynější hodiny minus 3 h a removeWhere timestamp.isBefore(cutoff).

**Výsledek.** `void`.

**Vedlejší účinky.** Změna interního listu.

**Chyby a omezení.** Nejde o limit počtu bodů, třídění nebo max budoucnost; exact cutoff zůstane.

**Souběh a životní cyklus.** Běží až při periodickém callbacku, ne při každém start/read.

**Návaznosti.** Periodic callback.

**Ruční příklad SYN37-26 — NOT_EXECUTED.** Bod přesně na cutoff je touto větví ponechán.

Doslovný výřez jednotky:

```dart
  void _trimOldReadings() {
    final cutoff = DateTime.now().subtract(const Duration(hours: 3));
    _readings.removeWhere((r) => r.timestamp.isBefore(cutoff));
  }
```

<a id="symbol-2a825c8d75507bfa"></a>

## `MockCgmService._trimOldReadings.@removeWhere:1`

**Identita:** `SYMBOL-2a825c8d75507bfa`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:120–120`.

**Deklarace:** `(r) => r.timestamp.isBefore(cutoff)`

**Typ callbacku v této vazbě:** `bool Function(GlucoseReading r)`.

**Vstupy a typy.** `bool` Function(`GlucoseReading` r); uzavírá cutoff.

**Účel.** Rozhodne odstranění bodu.

**Průběh.** Strict isBefore, bez hodnotové podmínky.

**Výsledek.** `bool`.

**Vedlejší účinky.** Sama predicate bez IO.

**Chyby a omezení.** Neřeší budoucí bod, duplicitní timestamp nebo finite value.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** removeWhere v trim helperu.

**Ruční příklad SYN37-27 — NOT_EXECUTED.** Rovnost cutoff vrací false; nejde o stejnou mez jako getReadingsForLastHours.

Doslovný výřez jednotky:

```dart
    _readings.removeWhere((r) => r.timestamp.isBefore(cutoff));
```

<a id="symbol-8d2ed428147aa346"></a>

## `MockCgmService.trendArrow`

**Identita:** `SYMBOL-8d2ed428147aa346`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:141–156`.

**Deklarace:** `static String trendArrow(GlucoseTrend trend)`

**Vstupy a typy.** `GlucoseTrend` trend.

**Účel.** Převede štítek na znak.

**Průběh.** risingFast → ↑, rising → ↗, stable → →, falling → ↘, fallingFast → ↓, unknown → ?.

**Výsledek.** `String`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Neprovádí nový výpočet sklonu, validaci ani klinickou klasifikaci.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** Dashboard a Dexcom UI.

**Ruční příklad SYN37-28 — NOT_EXECUTED.** Unknown zobrazí otazník, nikoli stabilní šipku.

Doslovný výřez jednotky:

```dart
  static String trendArrow(GlucoseTrend trend) {
    switch (trend) {
      case GlucoseTrend.risingFast:
        return '↑';
      case GlucoseTrend.rising:
        return '↗';
      case GlucoseTrend.stable:
        return '→';
      case GlucoseTrend.falling:
        return '↘';
      case GlucoseTrend.fallingFast:
        return '↓';
      case GlucoseTrend.unknown:
        return '?';
    }
  }
```

<a id="symbol-dd1f1ad2c46d1b20"></a>

## `MockCgmService.trendName`

**Identita:** `SYMBOL-dd1f1ad2c46d1b20`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:159–174`.

**Deklarace:** `static String trendName(GlucoseTrend trend)`

**Vstupy a typy.** `GlucoseTrend` trend.

**Účel.** Převede enum na stabilní textové označení.

**Průběh.** Switch vrací přesné camelCase názvy včetně unknown.

**Výsledek.** `String`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Nejde o zdrojový štítek senzoru nebo nový výpočet trendu.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** `MockCgmDriver` notifikační delegace.

**Ruční příklad SYN37-29 — NOT_EXECUTED.** FallingFast se mapuje na fallingFast, nikoli číselnou rychlost; tu může řešit jiný caller.

Doslovný výřez jednotky:

```dart
  static String trendName(GlucoseTrend trend) {
    switch (trend) {
      case GlucoseTrend.risingFast:
        return 'risingFast';
      case GlucoseTrend.rising:
        return 'rising';
      case GlucoseTrend.stable:
        return 'stable';
      case GlucoseTrend.falling:
        return 'falling';
      case GlucoseTrend.fallingFast:
        return 'fallingFast';
      case GlucoseTrend.unknown:
        return 'unknown';
    }
  }
```

<a id="symbol-f80eb67010430f98"></a>

## `MockCgmService.getReadingsForLastHours`

**Identita:** `SYMBOL-f80eb67010430f98`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:177–180`.

**Deklarace:** `List<GlucoseReading> getReadingsForLastHours(int hours)`

**Vstupy a typy.** `int` hours.

**Účel.** Vybere paměťové body za cutoff.

**Průběh.** `DateTime`.now minus Duration(hours:hours), then where timestamp.isAfter(cutoff) a nový list.

**Výsledek.** `List<GlucoseReading>`.

**Vedlejší účinky.** Hodiny a nový list, bez DB.

**Chyby a omezení.** Žádný positive hours nebo max-future guard; exact cutoff se vyloučí.

**Souběh a životní cyklus.** Nevykoná trim ani seřazení; jen aktuální snapshot výběru.

**Návaznosti.** Případní čtenáři služby.

**Ruční příklad SYN37-30 — NOT_EXECUTED.** Nulové hours neznamenají automaticky poslední bod; záporné hours posunou cutoff do budoucna.

Doslovný výřez jednotky:

```dart
  List<GlucoseReading> getReadingsForLastHours(int hours) {
    final cutoff = DateTime.now().subtract(Duration(hours: hours));
    return _readings.where((r) => r.timestamp.isAfter(cutoff)).toList();
  }
```

<a id="symbol-91000aeaa401a77d"></a>

## `MockCgmService.getReadingsForLastHours.@where:1`

**Identita:** `SYMBOL-91000aeaa401a77d`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:179–179`.

**Deklarace:** `(r) => r.timestamp.isAfter(cutoff)`

**Typ callbacku v této vazbě:** `bool Function(GlucoseReading r)`.

**Vstupy a typy.** `bool` Function(`GlucoseReading` r).

**Účel.** Vybere bod přísně po cutoff.

**Průběh.** Pouze strict isAfter.

**Výsledek.** `bool`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Rovnost neprojde a pozdější budoucí bod může projít.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** where v časovém helperu.

**Ruční příklad SYN37-31 — NOT_EXECUTED.** Exact cutoff se liší od trim predikátu, který rovnost neodstraní.

Doslovný výřez jednotky:

```dart
    return _readings.where((r) => r.timestamp.isAfter(cutoff)).toList();
```

<a id="symbol-00e6f97b3e5339b4"></a>

## `MockCgmService.getZone`

**Identita:** `SYMBOL-00e6f97b3e5339b4`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:251–261`.

**Deklarace:** `static GlucoseZone getZone(double value, {double targetLow = 3.9, double targetHigh = 10.0})`

**Vstupy a typy.** `double` value; optional targetLow = 3.9, targetHigh = 10.0.

**Účel.** Přiřadí prezentační enum podle pořadí podmínek.

**Průběh.** value<3 criticalLow; potom value<targetLow low; value<=targetHigh inRange; value<=13.9 high; jinak criticalHigh.

**Výsledek.** `GlucoseZone`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Cíle ani finite nevaliduje. TargetHigh se testuje před 13.9, proto vyšší cíl může předsunout inRange před criticalHigh. Komentář není silnější záruka nebo klinická aprobace.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** Běžný Dashboard předává cíle stavu, nejen syntetický driver.

**Ruční příklad SYN37-32 — NOT_EXECUTED.** Hypotetický value = 15, targetHigh = 20 vrátí inRange podle pořadí; nejde o doporučení cílů ani spuštěný test.

Doslovný výřez jednotky:

```dart
  static GlucoseZone getZone(
    double value, {
    double targetLow = 3.9,
    double targetHigh = 10.0,
  }) {
    if (value < 3.0) return GlucoseZone.criticalLow;
    if (value < targetLow) return GlucoseZone.low;
    if (value <= targetHigh) return GlucoseZone.inRange;
    if (value <= 13.9) return GlucoseZone.high;
    return GlucoseZone.criticalHigh;
  }
```

<a id="symbol-a36f246b9502c421"></a>

## `TirResult`

**Identita:** `SYMBOL-a36f246b9502c421`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:265–279`.

**Deklarace:** `class TirResult`

**Vstupy a typy.** Čtyři final `double` pole, tightRange má default 0.

**Účel.** Sdílený DTO procentních výsledků.

**Průběh.** Constructor ukládá hodnoty; přijatý calculateTir je jiná, již zkontrolovaná jednotka.

**Výsledek.** `TirResult`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Nekontroluje součet 100, rozsah 0..100 nebo vztah tightRange k inRange.

**Souběh a životní cyklus.** Bez async stavu.

**Návaznosti.** Přijatý TIR helper a jeho callery.

**Ruční příklad SYN37-33 — NOT_EXECUTED.** Přímá konstrukce nemusí reprezentovat dostatečná data; samotný typ nic o pokrytí nedokládá.

Kompozitní karta navazuje na pole a vlastní členské definice. Celé opakované tělo třídy zůstává v pracovní evidenci; staré přijaté členy mají vlastní odkazy.

<a id="symbol-ea59e3cf8ffb3f6a"></a>

## `TirResult.new`

**Identita:** `SYMBOL-ea59e3cf8ffb3f6a`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:273–278`.

**Deklarace:** `const TirResult({required this.inRange, required this.belowRange, required this.aboveRange, this.tightRange = 0,});`

**Vstupy a typy.** Required `double` inRange/belowRange/aboveRange; `double` tightRange=0.

**Účel.** Uloží výsledková pole.

**Průběh.** Field-formal assignment bez normalizace.

**Výsledek.** `TirResult`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Neověřuje finite nebo matematické vztahy mezi poli.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** Přijatý calculateTir nebo explicitní caller.

**Ruční příklad SYN37-34 — NOT_EXECUTED.** Vynechané tightRange uloží 0 bez nového výpočtu TITR.

Doslovný výřez jednotky:

```dart
  const TirResult({
    required this.inRange,
    required this.belowRange,
    required this.aboveRange,
    this.tightRange = 0,
  });
```

<a id="symbol-647daa1c1214f75b"></a>

## `QuickStats`

**Identita:** `SYMBOL-647daa1c1214f75b`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:282–294`.

**Deklarace:** `class QuickStats`

**Vstupy a typy.** Final `double` average/min/max a `int` count.

**Účel.** Sdílený DTO jednoduchých statistik.

**Průběh.** Pouze data, vlastní výpočet calculateStats zůstává starší přijatý kontext.

**Výsledek.** `QuickStats`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Bez vztahových/finite/nezápornostních guardů nebo klinického potvrzení.

**Souběh a životní cyklus.** Bez async stavu.

**Návaznosti.** Přijatý statistický helper a callery.

**Ruční příklad SYN37-35 — NOT_EXECUTED.** Count 0 samo nepřepíše předané average/min/max.

Kompozitní karta navazuje na pole a vlastní členské definice. Celé opakované tělo třídy zůstává v pracovní evidenci; staré přijaté členy mají vlastní odkazy.

<a id="symbol-3ccad5bdc91566d3"></a>

## `QuickStats.new`

**Identita:** `SYMBOL-3ccad5bdc91566d3`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:288–293`.

**Deklarace:** `const QuickStats({required this.average, required this.min, required this.max, required this.count,});`

**Vstupy a typy.** Required `double` average/min/max a `int` count.

**Účel.** Uloží statistická data.

**Průběh.** Field-formal přiřazení bez dalšího těla.

**Výsledek.** `QuickStats`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Nevaliduje min<=average<=max ani nezáporný count.

**Souběh a životní cyklus.** Synchronní helper bez vlastního timeru, zámku nebo persistence.

**Návaznosti.** calculateStats nebo explicitní caller.

**Ruční příklad SYN37-36 — NOT_EXECUTED.** Constructor sám nevypočte average ze dvou předaných krajních hodnot.

Doslovný výřez jednotky:

```dart
  const QuickStats({
    required this.average,
    required this.min,
    required this.max,
    required this.count,
  });
```

<a id="symbol-92eada80b4198232"></a>

## `GlucoseZone`

**Identita:** `SYMBOL-92eada80b4198232`. **Umístění:** `mobile/lib/core/services/mock_cgm_service.dart:299–305`.

**Deklarace:** `enum GlucoseZone`

**Vstupy a typy.** Pět konstant criticalLow/low/inRange/high/criticalHigh.

**Účel.** Sdílený prezentační štítek zóny.

**Průběh.** Enum nepočítá podmínky; rozhoduje getZone a jeho přesné pořadí.

**Výsledek.** `GlucoseZone`.

**Vedlejší účinky.** Samotná deklarace nebo konstrukce nečte zařízení, DB ani síť.

**Chyby a omezení.** Komentářové klinické názvy/prahy nejsou nově ověřená medicínská vhodnost.

**Souběh a životní cyklus.** Konstanty bez mutable stavu.

**Návaznosti.** GetZone a běžné zobrazení Přehledu.

**Ruční příklad SYN37-37 — NOT_EXECUTED.** Samotný inRange enum neobsahuje cíle, čas, původ ani podklad pro léčbu.

Doslovný výřez jednotky:

```dart
enum GlucoseZone {
  criticalLow, // < 3.0 (fixní klinický práh)
  low, // 3.0 až targetLow
  inRange, // targetLow až targetHigh
  high, // targetHigh až 13.9
  criticalHigh, // > 13.9 (fixní klinický práh)
}
```
