# Katalog wearable metrik a klíčů: úplná reference

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md) · [Technické souvislosti](../../technika/priority-zdroju.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. Pravidla se ověřují nad syntetickými daty. Běh používá původní metody a výslovné náhrady prostředí, nikoli produkční účet či telefon.

## `mobile/lib/data/models/wearable_metric_catalog.dart` — celý modul

<a id="symbol-5432a2a90e999874"></a>

### `WearableSourceIds`

Identita `SYMBOL-5432a2a90e999874`.

```dart
class WearableSourceIds
```

Soustřeďuje kanonické identifikátory oura, garmin a health_connect používané odpovědí denních metrik.

**Účinky, chyby a čas:** Překládá názvy a ukládací aliasy; nerozhoduje sám, který zdroj v serverovém denním resolveru vyhraje.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-70949dafe1086f7a"></a>

### `WearableSourceIds._`

Identita `SYMBOL-70949dafe1086f7a`.

```dart
WearableSourceIds._()
```

Zabrání konstrukci bezstavové třídy identifikátorů.

**Účinky, chyby a čas:** Jen zdrojová kontrola, bez vedlejších účinků.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-dc1929dd3f8e6381"></a>

### `WearableSourceIds.label`

Identita `SYMBOL-dc1929dd3f8e6381`.

```dart
  static String label(String source)
```

Známé ID přeloží na Oura, Garmin a Health Connect; neznámý řetězec vrátí beze změny.

**Účinky, chyby a čas:** Nepřekládá už uložené aliasy garmin_ciq/oura_ring. Nepoužívá jazyk zařízení.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-775ad4ca61fa0a14"></a>

### `WearableSourceIds.toPreference`

Identita `SYMBOL-775ad4ca61fa0a14`.

```dart
  static HealthDataSource? toPreference(String source)
```

Převede kanonické ID na odpovídající enum s historickým ukládacím klíčem.

**Účinky, chyby a čas:** Neznámý zdroj vrátí null. UI jej ve vyšší vrstvě mění na auto.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-d02c90b167e27be5"></a>

### `WearableFormat`

Identita `SYMBOL-d02c90b167e27be5`.

```dart
enum WearableFormat
```

Určuje šest způsobů zobrazení čísel: celé, celé s jednotkou, desetinné s jednotkou, sekundy, metry a skóre.

**Účinky, chyby a čas:** Název score sám neomezuje vstup na 0–100; jde o formát textu.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-d0edabe7598f9386"></a>

### `WearableGroup`

Identita `SYMBOL-d0edabe7598f9386`.

```dart
enum WearableGroup
```

Vymezuje čtyři skupiny pořadí přehledu: pohyb, srdce, spánek, dýchání.

**Účinky, chyby a čas:** Samotný enum nezjišťuje, zda skupina má hodnoty; skrytí prázdna je úkol UI.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-5dd67985d859df33"></a>

### `WearableGroupLabel`

Identita `SYMBOL-5dd67985d859df33`.

```dart
extension WearableGroupLabel
```

Přidává skupinám český čitelný název.

**Účinky, chyby a čas:** Pevné texty katalogu, bez služby lokalizace a bez I/O.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-b8550c5b17432804"></a>

### `WearableGroupLabel.title`

Identita `SYMBOL-b8550c5b17432804`.

```dart
String get title
```

Vrací Pohyb, Srdce a energie, Spánek nebo Dýchání a okysličení podle enumu.

**Účinky, chyby a čas:** Úplný switch nad čtyřmi hodnotami; nezávisí na locale.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-fa90dad0c5a803cd"></a>

### `WearableMetricDef`

Identita `SYMBOL-fa90dad0c5a803cd`.

```dart
class WearableMetricDef
```

Popisuje jednu z 18 metrik klíčem, názvem, skupinou, formátem, ikonou a jednotkou.

**Účinky, chyby a čas:** Není datovým měřením. Statický seznam se ručně udržuje proti backendu; změna serveru se nepromítne sama.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-337c40bdc6512a24"></a>

### `WearableMetricDef.new`

Identita `SYMBOL-337c40bdc6512a24`.

```dart
const WearableMetricDef({
    required this.key,
    required this.label,
    required this.group,
    required this.format,
    required this.icon,
    this.unit = '',
  })
```

Vytvoří definici metriky; unit je volitelně prázdný řetězec.

**Účinky, chyby a čas:** Nevynucuje unikátnost klíče ani soulad jednotky a formátu. Ikona byla při běhu nahrazena symbolickým nosičem, nikoli vykreslena.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-260e0bf1cae8dad5"></a>

### `wearableMetricDef`

Identita `SYMBOL-260e0bf1cae8dad5`.

```dart
WearableMetricDef? wearableMetricDef(String key)
```

Vyhledá definici metriky v mapě sestavené z kWearableMetrics.

**Účinky, chyby a čas:** Neznámý klíč vrací null. Při hypotetické duplicitě v katalogu mapa ponechá poslední položku.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-c110deecc971e2ee"></a>

### `wearableMetricLabel`

Identita `SYMBOL-c110deecc971e2ee`.

```dart
String wearableMetricLabel(String key)
```

Vrátí název známé metriky, jinak samotný serverový klíč.

**Účinky, chyby a čas:** Neznámá metrika se tak může zobrazit čitelně jako technický název místo ztráty hodnoty.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-3885a6b095448661"></a>

### `_int`

Identita `SYMBOL-3885a6b095448661`.

```dart
String _int(double value)
```

Zaokrouhlí double na celé číslo a vloží nezlomitelné mezery po třech číslicích.

**Účinky, chyby a čas:** Záporné číslo má znaménko před seskupením. Nefinitní hodnota při round vyvolá chybu; žádná validace medicínského rozsahu.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-8bdb90101a3e23e2"></a>

### `_decimal`

Identita `SYMBOL-8bdb90101a3e23e2`.

```dart
String _decimal(double value, {int places = 1})
```

Formátuje zadaný počet desetinných míst (default 1) a nahradí tečku čárkou.

**Účinky, chyby a čas:** Pravidlo je pevné i pro jiný jazyk aplikace. Neprovádí přepočet jednotek; výsledek odpovídá toStringAsFixed.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-e23bfbe5bea9de86"></a>

### `_duration`

Identita `SYMBOL-e23bfbe5bea9de86`.

```dart
String _duration(double seconds)
```

Převede sekundy nejprve na celé zaokrouhlené sekundy a poté na hodiny a celé zbývající minuty.

**Účinky, chyby a čas:** Zbývající sekundy se nevypisují; 0 je 0 min, 3599,6 s je 1 h 0 min. Záporná doba není odmítnuta a může mít zavádějící modulový zbytek.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-ce82efea44101cb1"></a>

### `_distance`

Identita `SYMBOL-ce82efea44101cb1`.

```dart
String _distance(double meters)
```

Pro absolutní vzdálenost aspoň 1000 m vypíše km s jednou desetinou; jinak celé metry.

**Účinky, chyby a čas:** O jednotce rozhoduje syrová hodnota před zaokrouhlením: 999,9 m se ukáže jako 1 000 m. Podporuje znaménko, neověřuje smysluplnost záporného vstupu.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-629f739c827990d4"></a>

### `formatWearableValue`

Identita `SYMBOL-629f739c827990d4`.

```dart
String formatWearableValue(String metricKey, double value)
```

Podle definice vybere formát a jednotku; neznámou metriku zobrazí jako celé číslo nebo jednu desetinu.

**Účinky, chyby a čas:** Nulová přijatá hodnota zůstává číslem. Funkce nepřijímá null; chybění řeší volající. Skóre vypíše / 100 bez clamp, SpO₂ jednu desetinu %, integer cestu může ukončit výjimka u NaN/Infinity.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-582892cb6243cc43"></a>

### `WearableSourceFamily`

Identita `SYMBOL-582892cb6243cc43`.

```dart
class WearableSourceFamily
```

Sdružuje související metriky pod jednu preferenci, pořadí náhradních zdrojů, vysvětlení a případné zrcadlené místní klíče.

**Účinky, chyby a čas:** Osm rodin popisuje možnosti UI. Omezený seznam zdrojů jednotlivé metriky nadále určuje backend, nikoli obecný seznam celé rodiny.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-e1f4de8de9ea0c8f"></a>

### `WearableSourceFamily.new`

Identita `SYMBOL-e1f4de8de9ea0c8f`.

```dart
const WearableSourceFamily({
    required this.prefKey,
    required this.title,
    required this.covers,
    required this.defaultOrder,
    required this.reason,
    this.mirrorPrefKeys = const <String>[],
    this.caveat,
  })
```

Převezme prefKey, title, covers, defaultOrder, reason, volitelné mirrorPrefKeys a caveat.

**Účinky, chyby a čas:** Výchozí seznam zrcadel je prázdný. Konstruktor nekontroluje prefix zrcadel ani neprázdnost pořadí; aplikační konstanty je splňují.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-88fd8a75cfc64b02"></a>

### `WearableSourceFamily.choosable`

Identita `SYMBOL-88fd8a75cfc64b02`.

```dart
  bool get choosable
```

Povolí výběr při více než jedné položce defaultOrder.

**Účinky, chyby a čas:** Nekontroluje aktuálně připojené zařízení ani dostupnost měření. Jednozdrojová rodina se ukáže jako vysvětlení.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

<a id="symbol-08ec54a1fd022313"></a>

### `WearableSourceFamily.defaultSource`

Identita `SYMBOL-08ec54a1fd022313`.

```dart
  String get defaultSource
```

Vrátí první zdroj defaultOrder.

**Účinky, chyby a čas:** U uměle sestavené prázdné rodiny by first hodilo; všech osm aplikačních rodin je neprázdných.

**Návaznosti a ověření:** Kontext: [denní metriky a zdroje](../../technika/wearable-zdroje.md), [uložení priority](../../technika/priority-zdroju.md). Čisté původní formattery a tabulky prověřeny syntetickými čísly; ikonografie ani klinická validita tím ověřeny nejsou.

## `mobile/lib/data/models/health_data_source.dart` — celý modul

<a id="symbol-2bac7c513276b516"></a>

### `HealthDataSource`

Identita `SYMBOL-2bac7c513276b516`.

```dart
enum HealthDataSource
```

Enum rozlišuje auto, Health Connect, Garmin widget a Oura Ring jako ukládací preference.

**Účinky, chyby a čas:** Jména enumu a klíče prefs nejsou stejné jako kanonická ID serverových hodnot.

**Návaznosti a ověření:** Používají katalog, DataSourcePrioritySection a integrace čtoucí místní preference. [Přesný kontrakt](../../technika/priority-zdroju.md); převody klíčů spuštěny s původním enumem.

<a id="symbol-6055675cab7d835e"></a>

### `HealthDataSource.displayName`

Identita `SYMBOL-6055675cab7d835e`.

```dart
String get displayName
```

Vrací pevný čitelný název volby včetně českého názvu automatiky.

**Účinky, chyby a čas:** Pouze zdrojová kontrola getteru, žádný jazykový kontext ani vedlejší účinky.

**Návaznosti a ověření:** Používají katalog, DataSourcePrioritySection a integrace čtoucí místní preference. [Přesný kontrakt](../../technika/priority-zdroju.md); převody klíčů spuštěny s původním enumem.

<a id="symbol-06453f16b051f25b"></a>

### `HealthDataSource.key`

Identita `SYMBOL-06453f16b051f25b`.

```dart
String get key
```

Vrací přesný ukládací řetězec auto, health_connect, garmin_ciq nebo oura_ring.

**Účinky, chyby a čas:** Bez sítě a bez validace toho, zda daná rodina metriku zdroje podporuje.

**Návaznosti a ověření:** Používají katalog, DataSourcePrioritySection a integrace čtoucí místní preference. [Přesný kontrakt](../../technika/priority-zdroju.md); převody klíčů spuštěny s původním enumem.

<a id="symbol-16d2be2dde19f5aa"></a>

### `HealthDataSource.fromKey`

Identita `SYMBOL-16d2be2dde19f5aa`.

```dart
static HealthDataSource fromKey(String? key)
```

Přijme jen tři přesné ukládací klíče; vše ostatní včetně null vrací jako auto.

**Účinky, chyby a čas:** Nepřijímá kanonické oura/garmin ani otrimování. UI může u profilu z jiného klienta vyhodnotit takové řetězce jako Automaticky.

**Návaznosti a ověření:** Používají katalog, DataSourcePrioritySection a integrace čtoucí místní preference. [Přesný kontrakt](../../technika/priority-zdroju.md); převody klíčů spuštěny s původním enumem.

<a id="symbol-6eb487cd198ac32b"></a>

### `HealthDataSourceKeys`

Identita `SYMBOL-6eb487cd198ac32b`.

```dart
class HealthDataSourceKeys
```

Pojmenovává místní preference steps, sleep, hr, calories, hrv, stress, temp, spo2 a bb.

**Účinky, chyby a čas:** Přítomnost konstanty není důkazem aktuálního ovladače nebo serverové metriky; teplota není jednou z osmi zde nabízených rodin.

**Návaznosti a ověření:** Používají katalog, DataSourcePrioritySection a integrace čtoucí místní preference. [Přesný kontrakt](../../technika/priority-zdroju.md); převody klíčů spuštěny s původním enumem.
