# HbA1c a váha — místní trendy a datované přidání

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/profil-a-mereni.md) · [Technické souvislosti](../../technika/profil-a-mereni.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. [36 izolovaných kontrol](../../vyvoj/overeni-dokumentace.md#overeni-trendy-mobil) vykonalo původní načítání, uložení a aritmetiku grafu s výslovnými nosiči. Nejde o skutečný Flutter graf, telefon, SQL, síť nebo klinické posouzení.

## `mobile/lib/presentation/pages/body_stats/hba1c_weight_trend_page.dart` — celý modul

<a id="symbol-4eb2878a4e107d66"></a>

### `Hba1cWeightTrendPage`

Identita `SYMBOL-4eb2878a4e107d66`.

```dart
class Hba1cWeightTrendPage
```

Stránka dvou grafů lokální historie HbA1c a váhy s možností přidat datovaný bod.

**Účinky, chyby a čas:** Nečte grafy přímo ze serverového profilu; používá místní DAO.

**Návaznosti a ověření:** Otevírá se z pacientského profilu; serverové měření může přibýt teprve synchronizací.

<a id="symbol-135e477cdf65f2b5"></a>

### `Hba1cWeightTrendPage.new`

Identita `SYMBOL-135e477cdf65f2b5`.

```dart
const Hba1cWeightTrendPage({super.key})
```

Konstruuje widget s volitelným klíčem.

**Účinky, chyby a čas:** Sama nevytváří měření.

**Návaznosti a ověření:** Načítání zahajuje stav v initState.

<a id="symbol-0b65217a3589e23f"></a>

### `Hba1cWeightTrendPage.createState`

Identita `SYMBOL-0b65217a3589e23f`.

```dart
@override
  State<Hba1cWeightTrendPage> createState()
```

Vrátí nový stav s prázdnými seznamy a zapnutým načítáním.

**Účinky, chyby a čas:** Před dokončením načítání nejsou prázdné seznamy prohlášené za úspěšný dotaz.

**Návaznosti a ověření:** Chování chyby vymezuje _load.

<a id="symbol-ede40d09a106765e"></a>

### `_Hba1cWeightTrendPageState`

Identita `SYMBOL-ede40d09a106765e`.

```dart
class _Hba1cWeightTrendPageState
```

Drží dvě místní řady měření a příznak prvního načítání.

**Účinky, chyby a čas:** Řady nejsou samotným profilem ani obecným laboratorním katalogem.

**Návaznosti a ověření:** Původní _load, uložit callback a grafová aritmetika byly ověřeny s výslovnými nosiči; celé widgety ne.

<a id="symbol-39c8eebeca9a7baf"></a>

### `_Hba1cWeightTrendPageState.initState`

Identita `SYMBOL-39c8eebeca9a7baf`.

```dart
@override
  void initState()
```

Zavolá inicializaci rodiče a spustí _load bez čekání.

**Účinky, chyby a čas:** Nastavený _loading se vypne až úspěšným dokončením.

**Návaznosti a ověření:** Metoda sama nezachytává chybu načítání.

<a id="symbol-933d3608f3e6feda"></a>

### `_Hba1cWeightTrendPageState._load`

Identita `SYMBOL-933d3608f3e6feda`.

```dart
Future<void> _load()
```

Sekvenčně načte HbA1c a váhu za interval od půlnoci stejného kalendářního dne předchozího roku do nyní, s limitem 500 na typ. Výsledky seřadí vzestupně.

**Účinky, chyby a čas:** Teprve po obou čteních a kontrole mounted přiřadí seznamy a vypne _loading. Nemá catch ani samostatný error stav; první chyba může ponechat spinner. Obnovení znovu nezapíná _loading.

**Návaznosti a ověření:** Původní tělo ověřeno na pořadí, argumentech, odpojeném stavu a chybě druhého DAO. Dotaz v reálném Drift zde nahrazen.

<a id="symbol-738708855319ed89"></a>

### `_Hba1cWeightTrendPageState._load.@sort:1`

Identita `SYMBOL-738708855319ed89`.

```dart
(a, b)
```

Seřadí HbA1c podle measuredAt od starších k novějším.

**Účinky, chyby a čas:** Původní DAO výběr sestupně obrací pro vykreslení; při stejných časech zde není nový druhý klíč.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._load. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-bbaa29601930f794"></a>

### `_Hba1cWeightTrendPageState._load.@sort:2`

Identita `SYMBOL-bbaa29601930f794`.

```dart
(a, b)
```

Seřadí váhu podle measuredAt vzestupně.

**Účinky, chyby a čas:** Řadí vrácený seznam bodů, nemění časy nebo hodnoty v úložišti.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._load. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-891ffed75df4b146"></a>

### `_Hba1cWeightTrendPageState._load.@setState:1`

Identita `SYMBOL-891ffed75df4b146`.

```dart
()
```

Přiřadí oba načtené seznamy a ukončí první načítání.

**Účinky, chyby a čas:** Spustí se až po obou úspěšných dotazech a při mounted.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._load. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-2a9b486fc57f9ec2"></a>

### `_Hba1cWeightTrendPageState._showAddSheet`

Identita `SYMBOL-2a9b486fc57f9ec2`.

```dart
/// PHASE 2: "+ add with date" — bottom sheet to log a dated HbA1c or weight
  /// reading. Writes offline-first via the DAO then fires a background sync.
  void _showAddSheet()
```

Otevře spodní formulář se segmentem HbA1c/váha, časem a společným textovým polem; výchozí druh je HbA1c a datum nyní.

**Účinky, chyby a čas:** Změna druhu sama text hodnoty nepřepočítá ani nevymaže. Controller je lokální k tomuto otevření a v metodě není výslovné dispose po zavření. Formulář nemá vlastní saving latch.

**Návaznosti a ověření:** Přesný callback uložení ověřen odděleně; zobrazování bottom sheet/klávesnice/pickeru nebylo spuštěno.

<a id="ui-46345269c97ed6ab"></a>

**Místo otevření (spodní panel)** `UI-46345269c97ed6ab` · `showModalBottomSheet` · `mobile/lib/presentation/pages/body_stats/hba1c_weight_trend_page.dart:63`: tlačítko přidání na obrazovce trendů otevře posuvný spodní panel „Přidat záznam“ s přepínačem HbA1c/Váha, řádkem data a času, jedním číselným polem a tlačítkem Uložit. Uložit při platné hodnotě zapíše nový místní záznam, spustí synchronizaci na pozadí, zavře panel a znovu načte data; neplatná hodnota ukáže hlášku a panel nechá otevřený. Zavření panelu nic neuloží.

<a id="symbol-f06a44e573603034"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1`

Identita `SYMBOL-f06a44e573603034`.

```dart
(ctx)
```

Vytvoří obsah bottom sheet s vlastním StatefulBuilder.

**Účinky, chyby a čas:** Lokální proměnné druhu, času a controlleru se sdílejí v rámci otevřeného formuláře.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._showAddSheet. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-dfff3446f8e9167a"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1.@builder:1`

Identita `SYMBOL-dfff3446f8e9167a`.

```dart
(ctx, setSheet)
```

Vykreslí přepínač typu, datum/čas, hodnotu a Uložit v ploše přizpůsobené klávesnici.

**Účinky, chyby a čas:** Jde o vizuální stav formuláře, nikoli trvalý bod.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._showAddSheet. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-711e9db97f499f37"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1.@builder:1.@onSelectionChanged:1`

Identita `SYMBOL-711e9db97f499f37`.

```dart
(s)
```

Přepne isHba1c podle první zvolené položky segmentu.

**Účinky, chyby a čas:** Existující číselný text nepřevádí mezi procenty a kilogramy ani nemaže.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._showAddSheet. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-d562895faef281fe"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1.@builder:1.@onSelectionChanged:1.@setSheet:1`

Identita `SYMBOL-d562895faef281fe`.

```dart
()
```

Přepne isHba1c podle první zvolené položky segmentu.

**Účinky, chyby a čas:** Existující číselný text nepřevádí mezi procenty a kilogramy ani nemaže.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._showAddSheet. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-9dab44a9c5470eb2"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1.@builder:1.@onTap:1`

Identita `SYMBOL-9dab44a9c5470eb2`.

```dart
()
```

Vybere datum od roku 2000 do dneška a následně čas.

**Účinky, chyby a čas:** Po prvním dialogu ověří ctx.mounted; po časovém chybí druhá kontrola kontextu před setSheet. Zrušení data/času nic nemění.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._showAddSheet. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="ui-84fab1eea7a0c5a6"></a>

**Místo otevření (výběr data)** `UI-84fab1eea7a0c5a6` · `showDatePicker` · `mobile/lib/presentation/pages/body_stats/hba1c_weight_trend_page.dart:93`: v panelu „Přidat záznam“ otevře kalendář od roku 2000 do dneška předvyplněný zvoleným časem. Zvolené datum vede na výběr času; zrušení nebo zánik kontextu panelu nic nezmění.

<a id="ui-3c26171b51fff780"></a>

**Místo otevření (výběr času)** `UI-3c26171b51fff780` · `showTimePicker` · `mobile/lib/presentation/pages/body_stats/hba1c_weight_trend_page.dart:99`: po zvoleném dni otevře výběr hodiny a minuty. Potvrzení přepíše čas rozepsaného záznamu v panelu; zrušení ponechá dosavadní čas. Uložení provede až tlačítko Uložit.

<a id="symbol-2a98513d77048cc3"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1.@builder:1.@onTap:1.@setSheet:1`

Identita `SYMBOL-2a98513d77048cc3`.

```dart
()
```

Uloží vybraný lokální datum a čas do proměnné formuláře.

**Účinky, chyby a čas:** Datum dneška může mít budoucí hodinu; tato větev nekontroluje okamžik proti nyní.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._showAddSheet. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-4e80d40853bbb038"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1.@builder:1.@onPressed:1`

Identita `SYMBOL-4e80d40853bbb038`.

```dart
()
```

Převede desetinnou čárku a ověří HbA1c 3–20 nebo váhu 20–300. Neplatná hodnota ukáže chybu; platnou zapíše do odpovídajícího místního DAO.

**Účinky, chyby a čas:** Každé spuštění vytvoří nový UUID; žádný latch, dedup ani catch insertu. Po úspěchu spustí sync, při mounted zavře sheet a vyčká _load. Dvě současná vyvolání byla ověřena jako dva inserty s různými klíči.

**Návaznosti a ověření:** Původní tělo vykonáno s náhradními DAO/kontextem; fyzický dvojí tap a skutečné serverové duplicity nejsou prokázány tímto testem.

<a id="symbol-1bdde275912dcb07"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1.@builder:1.@onPressed:1.@then:1`

Identita `SYMBOL-1bdde275912dcb07`.

```dart
(_)
```

Přijme výsledek nebo chybu synchronizace bez dalšího chování.

**Účinky, chyby a čas:** Chyba pozadí nevrací již vložený bod ani automaticky znovuotevírá formulář.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._showAddSheet. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-7b359bf06120021e"></a>

### `_Hba1cWeightTrendPageState._showAddSheet.@builder:1.@builder:1.@onPressed:1.@onError:1`

Identita `SYMBOL-7b359bf06120021e`.

```dart
(_)
```

Přijme výsledek nebo chybu synchronizace bez dalšího chování.

**Účinky, chyby a čas:** Chyba pozadí nevrací již vložený bod ani automaticky znovuotevírá formulář.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._showAddSheet. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-4595c54deff5e634"></a>

### `_Hba1cWeightTrendPageState.build`

Identita `SYMBOL-4595c54deff5e634`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí dva grafy nebo samostatné hlášky prázdné historie, s obnovením tahem a tlačítkem Přidat.

**Účinky, chyby a čas:** HbA1c má procenta a červenou řadu, váha kilogramy a blueGrey. Jednotlivé prázdné řady se nepředají chartu. Červená zde znamená druh řady, nikoli překročení HbA1c cíle.

**Návaznosti a ověření:** Hláška vysvětluje dva původy bodů: profil a datované přidání. Skutečný Flutter vzhled nebyl ověřen.

<a id="symbol-4427b5c98f885c52"></a>

### `_Hba1cWeightTrendPageState.build.@map:1`

Identita `SYMBOL-4427b5c98f885c52`.

```dart
(r)
```

Zmapuje místní HbA1c na dvojici measuredAt/value pro graf.

**Účinky, chyby a čas:** Nevypočítává GMI a nepřevádí jednotku.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState.build. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-919eae517a84bd09"></a>

### `_Hba1cWeightTrendPageState.build.@map:2`

Identita `SYMBOL-919eae517a84bd09`.

```dart
(r)
```

Zmapuje místní váhu na dvojici measuredAt/value.

**Účinky, chyby a čas:** Nevypočítává BMI ani interpolovaná měření.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState.build. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-72a372b0f3813515"></a>

### `_Hba1cWeightTrendPageState._buildChart`

Identita `SYMBOL-72a372b0f3813515`.

```dart
Widget _buildChart({
    required List<(DateTime, double)> points,
    required Color color,
    required String unit,
  })
```

Převede čas na počet celých uplynulých 24hodinových dnů od prvního bodu, hodnotu zachová. Y rozsah rozšíří na obě strany o 15 % rozpětí, nejméně 0,5 a nejvýše 1e9.

**Účinky, chyby a čas:** První a poslední bod předpokládají neprázdnou seřazenou řadu. Nulovou šířku X zvětší na 1. Čas není jemná osová veličina: rozdíl 23 hodin dá stejné X. Více než dva body spojí křivkou se zapnutou ochranou přestřelení, značky zobrazí do 24 bodů včetně.

**Návaznosti a ověření:** Vykonán přesný aritmetický úsek a samostatně původní podmínky stylu, nikoli fl_chart. Popisky osy Y i tooltip formátuje `mmolUi` na jedno desetinné místo (pro jazyk `en` s tečkou, jinak s desetinnou čárkou); tooltip připojí jednotku. Uložená data se zde nemění.

<a id="symbol-f485826205de7d64"></a>

### `_Hba1cWeightTrendPageState._buildChart.@map:1`

Identita `SYMBOL-f485826205de7d64`.

```dart
(p)
```

Vytvoří FlSpot s celými uplynulými dny od prvního bodu na X a původním číslem na Y.

**Účinky, chyby a čas:** Subdenní rozdíly se ztratí; nejde o kalendářní seskupení nebo zprůměrování.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._buildChart. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-cbdabce75a0c43e0"></a>

### `_Hba1cWeightTrendPageState._buildChart.@map:2`

Identita `SYMBOL-cbdabce75a0c43e0`.

```dart
(p)
```

Vybere číselné hodnoty pro zjištění rozsahu Y.

**Účinky, chyby a čas:** Uložené hodnoty nefiltruje podle cíle a nezaokrouhluje.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._buildChart. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-0bc883fa7ddf357e"></a>

### `_Hba1cWeightTrendPageState._buildChart.@reduce:1`

Identita `SYMBOL-0bc883fa7ddf357e`.

```dart
(a, b)
```

Redukcí určí nejnižší hodnotu neprázdné řady.

**Účinky, chyby a čas:** Prázdný vstup je chyba volajícího, build jej proto nepředává.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._buildChart. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-62217f3cb853022c"></a>

### `_Hba1cWeightTrendPageState._buildChart.@reduce:2`

Identita `SYMBOL-62217f3cb853022c`.

```dart
(a, b)
```

Redukcí určí nejvyšší hodnotu řady.

**Účinky, chyby a čas:** Společně s minimem určuje čistě zobrazovací okraj.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._buildChart. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-c6130f2a8fce2b6c"></a>

### `_Hba1cWeightTrendPageState._buildChart.@getTitlesWidget:1`

Identita `SYMBOL-c6130f2a8fce2b6c`.

```dart
(v, meta)
```

Vykreslí značku osy Y přes `mmolUi` na jedno desetinné místo: pro jazyk `en` s tečkou, jinak s desetinnou čárkou.

**Účinky, chyby a čas:** Formátování nemění data bodu.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._buildChart. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-a06dcef992f51c7e"></a>

### `_Hba1cWeightTrendPageState._buildChart.@getTitlesWidget:2`

Identita `SYMBOL-a06dcef992f51c7e`.

```dart
(v, meta)
```

Z celočíselně zaokrouhlené značky X dopočítá den přičtením Duration k prvnímu bodu.

**Účinky, chyby a čas:** Popisek uvádí den a měsíc bez roku; denní trvání se může lišit od kalendářní půlnoci při změně času.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._buildChart. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-925608a19f4b7512"></a>

### `_Hba1cWeightTrendPageState._buildChart.@getTooltipItems:1`

Identita `SYMBOL-925608a19f4b7512`.

```dart
(spots)
```

Převede dotčené body na tooltipy s jednou desetinou přes `mmolUi` (čárka mimo jazyk `en`) a jednotkou.

**Účinky, chyby a čas:** Zobrazení neobsahuje přesný čas ani rok.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._buildChart. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-d5e645ccefc66487"></a>

### `_Hba1cWeightTrendPageState._buildChart.@getTooltipItems:1.@map:1`

Identita `SYMBOL-d5e645ccefc66487`.

```dart
(s)
```

Vytvoří jeden tooltip hodnoty (`mmolUi`, jedno desetinné místo, čárka mimo jazyk `en`) s jednotkou.

**Účinky, chyby a čas:** Přesnější uložené číslo je pouze zobrazené zaokrouhleně; není zde opětovně ukládáno.

**Návaznosti a ověření:** Součást _Hba1cWeightTrendPageState._buildChart. Přesný vykonaný rozsah uvádí původ testu; úplná vizuální komponenta zůstává neprovedená.

<a id="symbol-9ed86385abbfff0b"></a>

### `_SectionTitle`

Identita `SYMBOL-9ed86385abbfff0b`.

```dart
class _SectionTitle
```

Pomocný widget názvu grafické sekce.

**Účinky, chyby a čas:** Není výpočet ani filtr řady.

**Návaznosti a ověření:** Používá build pro obě jednotky a popis období.

<a id="symbol-a056521f641b563b"></a>

### `_SectionTitle.new`

Identita `SYMBOL-a056521f641b563b`.

```dart
const _SectionTitle(this.text)
```

Uloží text nadpisu.

**Účinky, chyby a čas:** Bez účinků na měření.

**Návaznosti a ověření:** Neměnný vzhledový prvek.

<a id="symbol-16f83cbd13fd49f4"></a>

### `_SectionTitle.build`

Identita `SYMBOL-16f83cbd13fd49f4`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí nadpis v primární barvě a tučně podle tématu.

**Účinky, chyby a čas:** Bez trvalého datového účinku; čitelnost musí projít samostatným UI scénářem.

**Návaznosti a ověření:** Statická četba celého těla.

<a id="symbol-aba2a4da78d4b2ac"></a>

### `_EmptyHint`

Identita `SYMBOL-aba2a4da78d4b2ac`.

```dart
class _EmptyHint
```

Pomocná plocha pro chybějící body vybrané řady.

**Účinky, chyby a čas:** Prázdná řada není měření s nulovou hodnotou.

**Návaznosti a ověření:** Nezastupuje chybovou obsluhu _load.

<a id="symbol-d704869f8dc341eb"></a>

### `_EmptyHint.new`

Identita `SYMBOL-d704869f8dc341eb`.

```dart
const _EmptyHint(this.text)
```

Uloží předaný vysvětlující text.

**Účinky, chyby a čas:** Neprovádí dotaz ani zápis.

**Návaznosti a ověření:** Používá build po úspěšném načtení seznamů.

<a id="symbol-28b4c5b1d4946ceb"></a>

### `_EmptyHint.build`

Identita `SYMBOL-28b4c5b1d4946ceb`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí text v odsazeném zaobleném panelu.

**Účinky, chyby a čas:** Pouze vizuální výstup; nejde o tlačítko znovunačtení.

**Návaznosti a ověření:** Samostatná srozumitelnost a kontrast čekají na zařízení.
