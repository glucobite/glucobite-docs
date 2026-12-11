# Reference mobilních modelů a klienta denních wearables

[Reference](../README.md) · [Denní data](../../technika/mobilni-denni-data.md) · [API](../../api/operace/wearables.md)

Dva celé moduly, 23 významových karet a 44 kontrol původních Dart těl s výslovnými náhradami Dio, generace účtu a hodin cache. Sdílená cache má vlastní dříve započtenou referenci. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/data/models/wearable_daily.dart`

<a id="symbol-d553213040b32065"></a>
### `WearableValue`

**ID:** `SYMBOL-d553213040b32065` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:23`

```dart
class WearableValue
```

Denní číselná hodnota s ID zdroje a serverovým popiskem.

**Vstupy, výsledek, účinky a meze:** Pole jsou final; parser vyžaduje konečné číslo a neprázdný zdroj. Konstruktor sám tyto podmínky nevynucuje a nepřiřazuje jednotku; tu určuje metrický katalog.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-2af4795e7ed6946e"></a>
### `WearableValue.new`

**ID:** `SYMBOL-2af4795e7ed6946e` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:25`

```dart
const WearableValue({
    required this.value,
    required this.source,
    required this.sourceLabel,
  })
```

Uloží povinné value,source,sourceLabel.

**Vstupy, výsledek, účinky a meze:** Bez kontroly konečnosti, mezí nebo známých ID; jde o přímou konstrukci, odlišnou od tolerantního tryParse.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-8c4ccf5561962b5f"></a>
### `WearableValue.tryParse`

**ID:** `SYMBOL-8c4ccf5561962b5f` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:41`

```dart
static WearableValue? tryParse(Object? raw)
```

Z mapy přijme num nebo číselný řetězec s náhradou desetinné čárky za tečku a povinný neprázdný string source.

**Vstupy, výsledek, účinky a meze:** Null, nečíselný nebo nekonečný výsledek a chybějící zdroj vrací null. Nulu a záporné hodnoty zachová. Zdroj/label netrimuje, neznámý zdroj přijme; chybějící či prázdný label nahradí zdrojem.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-6192f6a3dbf6844e"></a>
### `WearableValue.toString`

**ID:** `SYMBOL-6192f6a3dbf6844e` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:68`

```dart
String toString()
```

Vrací ladicí řetězec s value a source.

**Vstupy, výsledek, účinky a meze:** Neobsahuje jednotku ani sourceLabel a neslouží jako uživatelský formát konkrétní metriky.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-04dc29a93cd117cb"></a>
### `WearableDay`

**ID:** `SYMBOL-04dc29a93cd117cb` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:72`

```dart
class WearableDay
```

Datum a mapa metrik jednoho dne.

**Vstupy, výsledek, účinky a meze:** Chybějící klíč je odlišný od přítomné nuly. Mapa je final reference, ale nemusí být neměnná; přímá konstrukce nekontroluje datum nebo obsah.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-c5a82b3a3f40719b"></a>
### `WearableDay.new`

**ID:** `SYMBOL-c5a82b3a3f40719b` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:74`

```dart
const WearableDay({required this.date, required this.metrics})
```

Uloží předané DateTime a mapu bez kopie.

**Vstupy, výsledek, účinky a meze:** Validaci pro síťový vstup provádí tryParse. Změna původní mapy se může projevit v objektu.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-ded6b8afbb5ab194"></a>
### `WearableDay.has`

**ID:** `SYMBOL-ded6b8afbb5ab194` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:84`

```dart
bool has(String metric)
```

Ověří přítomnost klíče v mapě metrik.

**Vstupy, výsledek, účinky a meze:** Nezkoumá hodnotu a pro platnou nulu vrací True. Neznámý klíč bez položky vrací False.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-722a290b4e9c1461"></a>
### `WearableDay.[]`

**ID:** `SYMBOL-722a290b4e9c1461` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:86`

```dart
WearableValue? operator [](String metric)
```

Vrací WearableValue pro klíč, nebo null při nepřítomnosti.

**Vstupy, výsledek, účinky a meze:** Neprovádí fallback na jiný den nebo zdroj.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-fae4e34da53277b7"></a>
### `WearableDay.tryParse`

**ID:** `SYMBOL-fae4e34da53277b7` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:88`

```dart
static WearableDay? tryParse(Object? raw)
```

Vyžaduje mapu a parsovatelné datum ze stringifikované hodnoty; pak sbírá platné položky metrics.

**Vstupy, výsledek, účinky a meze:** Neparsovatelné datum vrátí null. Neplatná nebo chybějící mapa metrics vytvoří přesto den s prázdnou mapou. DateTime.tryParse může normalizovat přesah data, např.31.2.2026→3.3.2026; nejde o striktní validaci kalendáře.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-b0230080606e382f"></a>
### `WearableDay.tryParse.@forEach:1`

**ID:** `SYMBOL-b0230080606e382f` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:95`

```dart
(key, value)
```

Pro každou metriku propustí jen řetězcový klíč a úspěšný WearableValue.tryParse.

**Vstupy, výsledek, účinky a meze:** Neplatnou jednotlivou hodnotu vynechá; nevyplňuje nulu a nevyřazuje kvůli ní celý den.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-afcb8460f450ae55"></a>
### `WearableDailyResponse`

**ID:** `SYMBOL-afcb8460f450ae55` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:105`

```dart
class WearableDailyResponse
```

Drží dny, počty dnů podle zdrojů, slovní agregace a množinu missing.

**Vstupy, výsledek, účinky a meze:** Nemá pole not_configured, ačkoli je server posílá. Finální reference kolekcí nejsou hluboce neměnné; běžný parser vrací upravitelné kolekce. Empty je konstantní prázdná varianta.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-989fcabe60e88691"></a>
### `WearableDailyResponse.new`

**ID:** `SYMBOL-989fcabe60e88691` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:107`

```dart
const WearableDailyResponse({
    required this.days,
    required this.sources,
    required this.aggregation,
    required this.missing,
  })
```

Uloží čtyři povinné kolekce beze změny a bez kopie.

**Vstupy, výsledek, účinky a meze:** Přímá konstrukce negarantuje seřazení ani soulad missing a skutečných hodnot. To platí i pro latestDay, který prostě vezme poslední položku.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-b1535cb92cea4c73"></a>
### `WearableDailyResponse.latestDay`

**ID:** `SYMBOL-b1535cb92cea4c73` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:137`

```dart
WearableDay? get latestDay
```

Vrací poslední položku days nebo null pro prázdný seznam.

**Vstupy, výsledek, účinky a meze:** Neprohledává předchozí dny kvůli poslední skutečně naměřené metrice. Prázdný poslední den proto může být výsledkem i při dřívějších datech.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-e77e583111761ff8"></a>
### `WearableDailyResponse.isEmpty`

**ID:** `SYMBOL-e77e583111761ff8` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:140`

```dart
bool get isEmpty
```

Vrací pouze days.isEmpty.

**Vstupy, výsledek, účinky a meze:** Den bez platných metrik stále znamená isEmpty=False. Není to přímá informace, zda lze zobrazit hodnotu.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-23da45707c10dc85"></a>
### `WearableDailyResponse.fromJson`

**ID:** `SYMBOL-23da45707c10dc85` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:142`

```dart
factory WearableDailyResponse.fromJson(Map<String, dynamic> json)
```

Tolerantně skládá platné dny, vzestupně je řadí a samostatně čte provenance, agregace a missing.

**Vstupy, výsledek, účinky a meze:** Duplicitní dny neslučuje, prázdné dny ponechá, neznámá pole včetně not_configured ignoruje. Nesjednocuje protichůdné missing a hodnoty. Num počty převádí toInt bez ochrany nefinita; přímý nefinite vstup může vyvolat UnsupportedError.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-4c9e85c263fa3dbb"></a>
### `WearableDailyResponse.fromJson.@sort:1`

**ID:** `SYMBOL-4c9e85c263fa3dbb` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:150`

```dart
(a, b)
```

Porovnává datum dvou dnů přes DateTime.compareTo pro vzestupné seřazení.

**Vstupy, výsledek, účinky a meze:** Neslučuje stejné datum a nepřevádí jej na kalendářní den konkrétní zóny. Stabilita duplicit není dokumentovanou zárukou výběru posledního.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-6cb7339d23abc978"></a>
### `WearableDailyResponse.fromJson.@forEach:1`

**ID:** `SYMBOL-6cb7339d23abc978` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:156`

```dart
(metric, breakdown)
```

Přijme pouze řetězcový název metriky a mapu počtů zdrojů.

**Vstupy, výsledek, účinky a meze:** Vnitřní callback sesbírá číselné počty; pokud je mapa prázdná, metriku do sources nevloží. Neodvozuje počty z reálně přijatého days.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-c78fe375c5d68a9b"></a>
### `WearableDailyResponse.fromJson.@forEach:1.@forEach:1`

**ID:** `SYMBOL-c78fe375c5d68a9b` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:159`

```dart
(source, count)
```

Pro string source a num count uloží count.toInt.

**Vstupy, výsledek, účinky a meze:** Číselný řetězec ignoruje, desetinnou část odřízne směrem k nule a záporný počet zachová. NaN/infinity nejsou samostatně ošetřeny; běžný JSON je však neobsahuje.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-3d24e7ab7282ebd0"></a>
### `WearableDailyResponse.fromJson.@forEach:2`

**ID:** `SYMBOL-3d24e7ab7282ebd0` · **Umístění:** `mobile/lib/data/models/wearable_daily.dart:169`

```dart
(metric, text)
```

Přebírá aggregation jen pro dvojici řetězcový název a řetězcový text.

**Vstupy, výsledek, účinky a meze:** Text včetně prázdného zachová, nepřekládá jej a neověřuje jeho soulad s metrikou.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

## Modul `mobile/lib/data/remote/wearables_api_client.dart`

<a id="symbol-0c3f8ff9e4e5f71a"></a>
### `WearablesApiClient`

**ID:** `SYMBOL-0c3f8ff9e4e5f71a` · **Umístění:** `mobile/lib/data/remote/wearables_api_client.dart:15`

```dart
class WearablesApiClient
```

Klient sjednoceného denního přehledu vlastní injektované Dio a sdílí AsyncTtlCache.

**Vstupy, výsledek, účinky a meze:** Pouze čte; výběr zdrojů provádí server. Parametr days je součástí klíče, TTL60sekund; další síťové nastavení a autentizace pocházejí z předaného Dio.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-eaa267b8babdedec"></a>
### `WearablesApiClient.new`

**ID:** `SYMBOL-eaa267b8babdedec` · **Umístění:** `mobile/lib/data/remote/wearables_api_client.dart:16`

```dart
WearablesApiClient({required this.dio})
```

Přijme požadované Dio.

**Vstupy, výsledek, účinky a meze:** Nevytváří samostatné úložiště, generaci účtu ani privátní cache; jiná instance klienta ve stejné generaci může dostat totožný sdílený výsledek.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-ee48462923b896c3"></a>
### `WearablesApiClient.getDaily`

**ID:** `SYMBOL-ee48462923b896c3` · **Umístění:** `mobile/lib/data/remote/wearables_api_client.dart:26`

```dart
Future<WearableDailyResponse> getDaily({
    int days = 14,
    bool force = false,
  })
```

Vrací parsed denní odpověď pro days default 14 přes klíč wearables:daily:\<days> a TTL60sekund.

**Vstupy, výsledek, účinky a meze:** Force předem invaliduje právě tento klíč, ostatní rozsahy zůstávají. Days nevaliduje; server má 1–90. Původní čekatel při invalidaci není zrušen a sdílený výsledek lze v paměti změnit. Chyby se propouštějí, cache je nenechá trvale uložené.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

<a id="symbol-124a6fbae5a2f3cf"></a>
### `WearablesApiClient.getDaily.fetch`

**ID:** `SYMBOL-124a6fbae5a2f3cf` · **Umístění:** `mobile/lib/data/remote/wearables_api_client.dart:33`

```dart
Future<WearableDailyResponse> fetch()
```

Vnitřní asynchronní požadavek GET /api/v1/wearables/daily s jediným query parametrem days.

**Vstupy, výsledek, účinky a meze:** Null tělo nahradí prázdnou mapou a použije WearableDailyResponse.fromJson. Nepřidává timeout ani metrics filtr. Chybný typ těla, chyba transportu nebo parseru se propaguje.

**Souvislosti:** [Datová kapitola](../../technika/mobilni-denni-data.md) vysvětluje hodnoty, datum, prázdný den, doprovodné počty, dotaz a souběh. Serverový výběr a jednotky určuje [API](../../api/operace/wearables.md); klient předává výsledek WearableDailySection. [Cache](../../technika/mobilni-cache.md) je společnou závislostí.

