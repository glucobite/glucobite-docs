# Reference mobilních modelů Garminu a Health Connectu

[Reference](../README.md) · [Modely a čas](../../technika/garmin-hc-modely.md) · [Návod](../../uzivatel/prehled-zdravi.md)

Reference datových modulů zachovává 69 kontrol původních těl s řízenými hodinami. Nový kopírovací helper, pole readFailed a přesun sdíleného typu jsou doplněny statickým zdrojovým důkazem; původní kontroly se tím nerozšiřují. Bez skutečné sítě, telefonu, Health Connect pluginu či klinické validace. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/data/models/garmin_ciq_data.dart`

<a id="symbol-48542a003505062b"></a>
### `GarminCIQData`

**ID:** `SYMBOL-48542a003505062b` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:3`

```dart
class GarminCIQData
```

Uchovává poslední Garmin zprávu, čtyři kompatibilní metriky s vlastními časy a nový blok jedenácti metrik hlavního přehledu.

**Vstupy, výsledek, účinky a meze:** Timestamp je společná hlavička; receivedAt čas přijetí v telefonu. Jednotlivé At nejsou automaticky nahrazeny hlavičkou. Používá jej DashboardBloc, sloty i Zdraví & Aktivita; serializace zpět není implementována.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-5f76ac48a6c83b44"></a>
### `GarminCIQData.new`

**ID:** `SYMBOL-5f76ac48a6c83b44` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:46`

```dart
const GarminCIQData({
    required this.timestamp,
    this.heartRate,
    this.bodyBattery,
    this.stress,
    this.steps,
    this.heartRateAt,
    this.bodyBatteryAt,
    this.stressAt,
    this.stepsAt,
    this.dashboardMetrics = const <String, GarminMetricValue>{},
    this.hasDashboardMetrics = false,
    this.receivedAt,
  })
```

Přímá konstrukce vyžaduje timestamp, ostatní čtyři hodnoty/časy a receivedAt jsou nullable.

**Vstupy, výsledek, účinky a meze:** DashboardMetrics má výchozí prázdnou mapu a hasDashboardMetrics=false. Konstruktor nevaliduje konzistenci příznaku/mapy ani hodnot a jejich časů; mapa se nekopíruje.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-7845a0535583346c"></a>
### `GarminCIQData.metric`

**ID:** `SYMBOL-7845a0535583346c` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:61`

```dart
GarminMetricValue metric(String key)
```

Vrátí novou metriku pro slot přehledu, případně chybějící hodnotu.

**Vstupy, výsledek, účinky a meze:** Má-li odpověď nový blok, používá výhradně jeho mapu a chybějící klíč nahradí missing. Bez nového bloku převede jen staré čtyři hodnoty s dostupným vlastním časem a katalogovou jednotkou/druhem. Dalších sedm ani neznámé klíče ze starého serveru nevytváří.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-6d4b287b3b37d136"></a>
### `GarminCIQData.fromJson`

**ID:** `SYMBOL-6d4b287b3b37d136` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:89`

```dart
factory GarminCIQData.fromJson(
    Map<String, dynamic> j, {
    DateTime? receivedAt,
  })
```

Složí současnou zprávu z metrics/plošných klíčů a volitelného dashboard_metrics.

**Vstupy, výsledek, účinky a meze:** Povinný timestamp musí být parsovatelný String, jinak výjimka. Nový blok je rozpoznán jen jako Map; pak se parsuje všech 11 známých klíčů a neznámé ignorují. ReceivedAt lze dodat, jinak hodiny telefonu. Pick má vlastní omezení tolerance; nejde o parser bez výjimek pro libovolné vstupy.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-95ef43c6e50c1355"></a>
### `GarminCIQData.fromJson.pick`

**ID:** `SYMBOL-95ef43c6e50c1355` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:98`

```dart
(int? value, DateTime? at) pick(String key)
```

Pro starou metriku upřednostní vnořenou mapu metrics.\<key>, jinak použije plošnou hodnotu.

**Vstupy, výsledek, účinky a meze:** Num převádí toInt, řetězec čísla ignoruje; čas přijme jen ze String přes tryParse. Pokud mapa existuje, neplatná hodnota/čas již nevyvolají návrat k plochému klíči. Platné číslo s chybným časem se zachová bez času. Ne-mapová položka dovolí fallback. Neﬁnitní num může při toInt vyhodit UnsupportedError.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-a98eb8f4b4e4d7bb"></a>
### `GarminCIQData.minutesSinceLastSync`

**ID:** `SYMBOL-a98eb8f4b4e4d7bb` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:145`

```dart
int get minutesSinceLastSync
```

Vrátí celé minuty rozdílu aktuálních hodin telefonu a hlavičkového timestamp v UTC.

**Vstupy, výsledek, účinky a meze:** Název neznamená čas posledního HTTP přenosu. Future timestamp může dát záporný výsledek; zaokrouhlení Duration.inMinutes je směrem k nule. ReceivedAt se zde nepoužívá.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-00c9c6488be6a256"></a>
### `GarminCIQData.isStale`

**ID:** `SYMBOL-00c9c6488be6a256` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:149`

```dart
bool get isStale
```

Označí zprávu za starou, pokud minutesSinceLastSync je více než 15.

**Vstupy, výsledek, účinky a meze:** 15min59s ještě není stale,16min již ano. Nejde o posouzení každé metriky ani záruku běžícího widgetu; budoucí čas není stale.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-494bce1885cc1e9e"></a>
### `GarminCIQData.metricAgeLabel`

**ID:** `SYMBOL-494bce1885cc1e9e` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:156`

```dart
String? metricAgeLabel(DateTime? at, {DateTime? now})
```

Vytvoří doplňkový český text stáří metriky, která za hlavičkou zaostává alespoň 5 celých minut.

**Vstupy, výsledek, účinky a meze:** Null čas a menší rozdíl vrátí null; stáří pak měří proti dodanému now nebo telefonu. Budoucí měření proti now se skryje. Pod 60min vypíše celé minuty, pod 48h celé hodiny, pak celé dny. Nehlídá missing hodnoty; volající rozhoduje kdy text použít.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-0b24b413d849792c"></a>
### `GarminCIQData.stressZone`

**ID:** `SYMBOL-0b24b413d849792c` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:174`

```dart
String get stressZone
```

Pojmenuje číselný stres: do 25 Klidný, do 50 Nízký, do 75 Střední, výše Vysoký.

**Vstupy, výsledek, účinky a meze:** Hranice jsou včetně; null vrací pomlčku. Záporná hodnota spadne do Klidný a nad 100 do Vysoký, protože rozsah nevaliduje. Je to textové pravidlo UI, nikoli klinická diagnóza.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-3b98150b484d0cf5"></a>
### `GarminCIQReading`

**ID:** `SYMBOL-3b98150b484d0cf5` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:184`

```dart
class GarminCIQReading
```

Jeden historický bod Garminu s časem a čtyřmi nullable celočíselnými metrikami.

**Vstupy, výsledek, účinky a meze:** Zdraví & Aktivita z něj kreslí Body Battery/stres. Nemá nový dashboard blok, vlastní časy jednotlivých metrik, filtr rozsahu ani deduplikaci.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-fadeab4d0a31d485"></a>
### `GarminCIQReading.new`

**ID:** `SYMBOL-fadeab4d0a31d485` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:193`

```dart
const GarminCIQReading({
    required this.timestamp,
    this.heartRate,
    this.bodyBattery,
    this.stress,
    this.steps,
  })
```

Uloží povinný timestamp a nepovinné čtyři integer hodnoty.

**Vstupy, výsledek, účinky a meze:** Bez normalizace času nebo validace čísel; jde o přímý modelový vstup grafu.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-55225ae9f0c5e108"></a>
### `GarminCIQReading.fromJson`

**ID:** `SYMBOL-55225ae9f0c5e108` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:201`

```dart
factory GarminCIQReading.fromJson(Map<String, dynamic> j)
```

Načte timestamp jako String přes DateTime.parse a převede jej do místního času telefonu.

**Vstupy, výsledek, účinky a meze:** Čtyři metriky přetypuje as int?; na rozdíl od aktuální zprávy double nepřevede. Chybné datum/typ vyvolá výjimku a v rodičovské mapě může odmítnout celé načtení historie. Chybějící metriky ponechá null.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-c942dd25803e9d07"></a>
### `GarminMetricKeys`

**ID:** `SYMBOL-c942dd25803e9d07` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:211`

```dart
class GarminMetricKeys
```

Katalog jedenácti klíčů, jednotek, druhů a čtyř výchozích slotů hlavního přehledu.

**Vstupy, výsledek, účinky a meze:** Rozlišuje sample/day_total/avg_7d. Body Battery/stres mají unit score, nikoli procento baterie hodinek. Výchozí sloty jsou tep, Body Battery, stres, kroky. Konkrétní zobrazení jednotek je odpovědností karty.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-ef4e9878fabf312d"></a>
### `GarminMetricKeys.sanitizeSlots`

**ID:** `SYMBOL-ef4e9878fabf312d` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:285`

```dart
static List<String> sanitizeSlots(Object? raw)
```

Ze vstupu vytvoří přesně čtyři známé klíče s náhradou chybného/chybějícího slotu za jeho výchozí hodnotu.

**Vstupy, výsledek, účinky a meze:** Zpracuje jen první 4 prvky seznamu a jen známé String; jiný typ vstupu vrátí výchozí sestavu. Duplicitní klíče jsou povoleny. Výstup je unmodifiable, vstup se nemění.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-2585bb4ba797b1c4"></a>
### `GarminMetricValue`

**ID:** `SYMBOL-2585bb4ba797b1c4` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:300`

```dart
class GarminMetricValue
```

Hodnota jednoho dashboard slotu s vlastním časem, serverovým stářím, jednotkou a druhem.

**Vstupy, výsledek, účinky a meze:** IsMissing se řídí value. Parser vyžaduje konečné num a parsovatelný čas, ale age_seconds může chybět; komentář o trojici všech-null/všech-vyplněno tedy není úplná runtime podmínka. Přímý konstruktor tuto validaci neprovádí.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-323c411da5702ec4"></a>
### `GarminMetricValue.new`

**ID:** `SYMBOL-323c411da5702ec4` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:307`

```dart
const GarminMetricValue({
    required this.key,
    this.value,
    this.measuredAt,
    this.ageSeconds,
    required this.unit,
    required this.kind,
  })
```

Uloží klíč, jednotku a druh, volitelnou hodnotu, čas a stáří.

**Vstupy, výsledek, účinky a meze:** Nekontroluje rozsah ani závislosti polí. Lze vytvořit value bez časů nebo záporné ageSeconds; význam je třeba posuzovat podle cesty vzniku.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-4934c18d89828839"></a>
### `GarminMetricValue.missing`

**ID:** `SYMBOL-4934c18d89828839` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:316`

```dart
factory GarminMetricValue.missing(String key)
```

Vytvoří chybějící metriku se známou jednotkou a druhem, bez hodnoty a časů.

**Vstupy, výsledek, účinky a meze:** Neznámý klíč dostane prázdnou jednotku a sample. Nula se nepoužívá jako náhrada chybění.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-aed14e125f624f2f"></a>
### `GarminMetricValue.fromJson`

**ID:** `SYMBOL-aed14e125f624f2f` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:323`

```dart
factory GarminMetricValue.fromJson(String key, Object? raw)
```

Z mapy přijme konečné číslo a parsovatelný measured_at, metadata doplní katalogem.

**Vstupy, výsledek, účinky a meze:** Ne-mapový vstup vrátí missing. Chybné číslo či datum vrátí value=null, ale zachová neprázdné string unit/kind. Age_seconds se přijme jen jako konečné num, záporné ořízne na 0 a desetinné zkrátí na celé; ostatní znamenají null. Neznámé neprázdné unit/kind přijme bez slovníkové validace.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-8c31e505f6c9145b"></a>
### `GarminMetricValue.isMissing`

**ID:** `SYMBOL-8c31e505f6c9145b` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:358`

```dart
bool get isMissing
```

Vrací pouze value==null.

**Vstupy, výsledek, účinky a meze:** Nenulová hodnota bez stáří při přímé konstrukci není missing. Také nula je přítomné měření.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-c32f958dd75b27c8"></a>
### `GarminMetricValue.age`

**ID:** `SYMBOL-c32f958dd75b27c8` · **Umístění:** `mobile/lib/data/models/garmin_ciq_data.dart:360`

```dart
Duration? age({required DateTime now, DateTime? receivedAt})
```

Určí stáří vůči povinnému now, přednostně ze serverového ageSeconds plus nezáporného času od receivedAt.

**Vstupy, výsledek, účinky a meze:** Bez serverového stáří použije rozdíl now a measuredAt v UTC s ořezem budoucnosti na 0. Bez value nebo bez obou zdrojů času vrací null. ReceivedAt v budoucnosti nepřidává záporný interval. Přímé záporné ageSeconds konstruktoru znovu neořezává.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

## Modul `mobile/lib/data/models/health_connect_data.dart`

<a id="symbol-214d8db529b59477"></a>
### `HRDataPoint`

**ID:** `SYMBOL-214d8db529b59477` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:1`

```dart
class HRDataPoint
```

Časový bod místní řady srdeční frekvence s celým bpm a textovým původem.

**Vstupy, výsledek, účinky a meze:** Nepočítá průměr ani klinickou platnost. Používají jej graf a samostatná synchronizace časové řady; není součástí denního JSON HealthConnectData.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-8b163f4ff9e56951"></a>
### `HRDataPoint.new`

**ID:** `SYMBOL-8b163f4ff9e56951` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:7`

```dart
const HRDataPoint({
    required this.timestamp,
    required this.heartRate,
    this.source = '',
  })
```

Uloží povinný čas a tep, source má výchozí prázdný text.

**Vstupy, výsledek, účinky a meze:** Nevaliduje bpm, stáří nebo původ; nenahrazuje chybějící hodnotu, protože heartRate je povinné int.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-c0a15d4dad378b1e"></a>
### `HRDataPoint.toJson`

**ID:** `SYMBOL-c0a15d4dad378b1e` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:13`

```dart
Map<String, dynamic> toJson()
```

Vrátí timestamp převedený do UTC s koncovým Z, heart_rate a source.

**Vstupy, výsledek, účinky a meze:** Časový okamžik zachová a explicitní UTC zabrání interpretaci místního času jako serverového UTC. Bez sítě či zápisu; batch synchronizaci provádí služba zvlášť.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-5216cf5266a3b159"></a>
### `HealthConnectData`

**ID:** `SYMBOL-5216cf5266a3b159` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:39`

```dart
class HealthConnectData
```

Denní místní data Health Connectu včetně volitelné řady tepu, přispívajících aplikací a sady selhaných skupin čtení readFailed.

**Vstupy, výsledek, účinky a meze:** Model má i tři Garmin-specifická pole, která běžný JSON parser/serializer nepřenáší. Hlavičkové datum a nullable hodnoty neobsahují zónový kontrakt ani automatické slučování zdrojů. readFailed je lokální metadata pro synchronizaci, nikoli další měření. Prázdná sada může být i výchozí stav modelu nebo obnovené cache; sama nepotvrzuje úplné HC čtení. Typ HcReadGroup je v tomto modelovém souboru a jeho [stálá karta](health-connect-popredi.md#symbol-8bbfeb2d44a4dc71) zůstává dostupná z průchodu synchronizace.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-b33f5c5721776d07"></a>
### `HealthConnectData.new`

**ID:** `SYMBOL-b33f5c5721776d07` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:63`

```dart
const HealthConnectData({
    required this.date,
    this.steps,
    this.restingHeartRate,
    this.avgHeartRate,
    this.avgSpo2,
    this.calories,
    this.sleepDurationSeconds,
    this.deepSleepSeconds,
    this.remSleepSeconds,
    this.lightSleepSeconds,
    this.bodyBatteryHigh,
    this.bodyBatteryLow,
    this.avgStress,
    this.dataSources = const [],
    this.hrTimeline = const [],
    this.readFailed = const <HcReadGroup>{},
  })
```

Přijme povinné date, volitelné denní hodnoty, původ, hrTimeline a readFailed.

**Vstupy, výsledek, účinky a meze:** Seznamy i readFailed mají výchozí const prázdno; výslovně předané seznamy ani readFailed sada se nekopírují a neobalují. Neměnnou kopii failure sady vytváří až withReadFailed. Žádná fyziologická nebo součtová kontrola fází spánku neprobíhá.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-91642e61b6c14deb"></a>
### `HealthConnectData.withReadFailed`

**ID:** `SYMBOL-91642e61b6c14deb` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:84–104`

```dart
HealthConnectData withReadFailed(Set<HcReadGroup> failed)
```

**Účel:** Vytvoří kopii denního souhrnu se zadanou sadou selhaných skupin čtení.

**Vstupy:** Původní model a nenull sada failed. Existující readFailed se nahrazuje, nikoli doplňuje.

**Výstup:** Vždy nový HealthConnectData se stejným datem a ostatními hodnotami. Prázdné failed dává const prázdnou sadu, neprázdné Set\<HcReadGroup>.unmodifiable(failed).

**Postup:** Předá současné hodnoty konstruktoru a zvlášť připraví nové readFailed. Původní model se nemění. Následná změna vstupní failed sady nezmění její zkopírovaný obsah.

**Účinky a meze:** Jen alokace v paměti; žádný plugin, cache, DB nebo HTTP. dataSources a hrTimeline se znovu nekopírují, jsou to sdílené reference. Helper nemění metriky selhaných skupin na null ani nekontroluje jejich konzistenci; to zajišťuje předchozí sestavení dne. Přímý konstruktor výslovnou sadu neobaluje a nemá stejnou záruku neměnnosti.

**Volající:** hcWithReadFailures deleguje sem; produkční HealthConnectService.parseData používá jeho návrat. hcReadFailures potom čte pole a historický sync podle něj posuzuje neúplný den.

**Čas a uchování:** Bez vlastního času, účtu, markeru či TTL. toJson/fromJson readFailed nepřenáší; deserializovaná cache má prázdný výchozí stav, což není důkaz kompletního nového čtení.

**Ověření:** Ruční statické čtení metody, konstruktoru, obálek, skutečného calleru a JSON cesty. Žádná nová aplikace, test, plugin nebo zařízení nebyly spuštěny; starších 69 modelových kontrol se na tuto metodu nepřenáší.

<a id="symbol-7836ae6bf908b36c"></a>
### `HealthConnectData.sleepFormatted`

**ID:** `SYMBOL-7836ae6bf908b36c` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:106`

```dart
String get sleepFormatted
```

Převede nenull délku spánku v sekundách na celé hodiny a minuty.

**Vstupy, výsledek, účinky a meze:** Null je pomlčka; zbytek sekund se nezobrazuje. Nevaliduje zápornou dobu a nepoužívá lokalizaci; nula se vypíše0h0min se zdrojovými mezerami.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-921cf2b437f23d6a"></a>
### `HealthConnectData.hasAnyData`

**ID:** `SYMBOL-921cf2b437f23d6a` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:113`

```dart
bool get hasAnyData
```

Ověří nenull přítomnost kroků, klidového tepu, délky spánku, SpO₂ nebo kalorií.

**Vstupy, výsledek, účinky a meze:** Nula splní podmínku. Samotný průměrný tep, časová řada, fáze spánku, původ nebo Garmin-specifické hodnoty nestačí; nejde o obecný test všech polí.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-4a631d2bac24dff4"></a>
### `HealthConnectData.fromJson`

**ID:** `SYMBOL-4a631d2bac24dff4` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:120`

```dart
factory HealthConnectData.fromJson(Map<String, dynamic> j)
```

Parsí povinné datum a podporované denní JSON hodnoty; SpO₂ převádí z num na double.

**Vstupy, výsledek, účinky a meze:** Integer pole mají striktní as int?, datum DateTime.parse může vyhodit chybu. SpO₂ nefiltruje neﬁnitní přímé num. Data_sources je cast\<String> pohled a chybný prvek může selhat teprve při pozdějším čtení. HR řadu a Garmin-specific pole ignoruje. readFailed z JSONu nepřebírá; nový model má výchozí prázdnou sadu selhání.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

<a id="symbol-6d210893e545cd15"></a>
### `HealthConnectData.toJson`

**ID:** `SYMBOL-6d210893e545cd15` · **Umístění:** `mobile/lib/data/models/health_connect_data.dart:136`

```dart
Map<String, dynamic> toJson()
```

Vytvoří JSON mapu data, běžných denních hodnot a přispívajících aplikací.

**Vstupy, výsledek, účinky a meze:** Na rozdíl od HRDataPoint date nepřevádí na UTC, používá přímo toIso8601String. Null hodnoty ponechá, hrTimeline/bodyBattery/avgStress i readFailed vynechá. Nelze jej považovat za bezeztrátovou serializaci celého objektu.

**Souvislosti:** [Modelová kapitola](../../technika/garmin-hc-modely.md) rozlišuje současnou zprávu, novou dashboard metriku, historii a místní HC souhrn/řadu. GarminDashboardPage, DashboardBloc a sloty používají příslušný model; HC služba zajišťuje sběr a přenos. [Návod](../../uzivatel/prehled-zdravi.md) vysvětluje čas a viditelné meze.

