# Detail výskytu jídla: úplná reference

[Reference](../README.md) · [Technika](../../technika/vyskyt-jidla.md) · [Návod](../../uzivatel/vyskyt-jidla.md)

Všech 66 symbolů výchozího snímku. V současném kódu repozitáře (N7, `1d4fc0e26`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) přibyly funkce [`_casUdalosti`](#symbol-5d28880d042b1dfa) a [`casDavkyUJidla`](#symbol-4cb2710c503ca06b) a metoda `_doseTiming` odpadla. 76 kontrol vybraných původních metod, datové části událostí a číselné přípravy grafu. Úplné Flutter/fl_chart buildy a reálná úložiště se nevykonávaly.

## Modul `mobile/lib/presentation/widgets/meal_occurrence_view.dart`

<a id="symbol-7924fd883de46fb3"></a>
### `MealOccurrenceView`

**ID:** `SYMBOL-7924fd883de46fb3` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:21`

```dart
class MealOccurrenceView
```

Zobrazí retrospektivní kontext jedné konzumace.

**Vstupy, výsledek, účinky a meze:** Vstup je konkrétní MealEventRow, nikoli katalogová předloha. Sdílí hlavičku, události a CGM/IOB graf mezi samostatnou stránkou a historií návrhu. Nemá vlastní Scaffold, úpravu, mazání ani zápis dávky.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-dbd3c92a3aa342c7"></a>
### `MealOccurrenceView.new`

**ID:** `SYMBOL-dbd3c92a3aa342c7` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:44`

```dart
const MealOccurrenceView({
    super.key,
    required this.occurrence,
    this.showHeader = true,
    this.chartHeight = 260,
    this.padding = const EdgeInsets.all(16),
  })
```

Nastaví událost a rozměry vloženého detailu.

**Vstupy, výsledek, účinky a meze:** Occurrence je povinné; showHeader výchozí true, chartHeight260 a padding 16. Volitelný key určuje identitu widgetu v okolním layoutu. Parametry samy nic nenačítají.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e2f1283ecfaf372c"></a>
### `MealOccurrenceView.createState`

**ID:** `SYMBOL-e2f1283ecfaf372c` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:62`

```dart
State<MealOccurrenceView> createState()
```

Vytvoří stav jednorázového načtení souvislostí.

**Vstupy, výsledek, účinky a meze:** State vlastní Future kontextu. Nejde o stream DB ani odběr změn parametrů IOB.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-293dc5ff60cca3a0"></a>
### `_OccurrenceContext`

**ID:** `SYMBOL-293dc5ff60cca3a0` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:66`

```dart
class _OccurrenceContext
```

Uchová načtené podklady jednoho pětihodinového okna.

**Vstupy, výsledek, účinky a meze:** Seznam glykémií, dávek v okně, ostatních jídel, léčby hypo a 61 vzorků IOB. Neobsahuje výsledek serverového hodnocení jídla, původní návrh dávky ani údaj o úplnosti synchronizace.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-794d8472b3d497fe"></a>
### `_OccurrenceContext.new`

**ID:** `SYMBOL-794d8472b3d497fe` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:79`

```dart
const _OccurrenceContext({
    required this.cgm,
    required this.dosesInWindow,
    required this.otherMealsInWindow,
    required this.rescuesInWindow,
    required this.iobSpots,
  })
```

Spojí výsledky čtení a dopočítanou křivku.

**Vstupy, výsledek, účinky a meze:** Všechny seznamy jsou povinné a převzaté referencí. Constructor nevaliduje časy, zdroje, jednotky ani úplnost a nedělá obranné kopie.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5711e8b8f1424b56"></a>
### `_MealOccurrenceViewState`

**ID:** `SYMBOL-5711e8b8f1424b56` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:88`

```dart
class _MealOccurrenceViewState
```

Řídí jednorázové načtení grafu a okolních událostí.

**Vstupy, výsledek, účinky a meze:** Viditelné okno60min před až 240min po jídle, IOB krok5min. Načítá při init a změně localId. Stejná identita s novým časem ani změna DB/IOB parametrů sama nový Future nevytvoří.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-148ee5116d44cd10"></a>
### `_MealOccurrenceViewState.initState`

**ID:** `SYMBOL-148ee5116d44cd10` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:97`

```dart
void initState()
```

Spustí načtení při vytvoření widgetu.

**Vstupy, výsledek, účinky a meze:** Uloží Future z _load; chybu později zobrazí FutureBuilder. Bez přímé síťové žádosti této metody.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e4882bef710d8ab2"></a>
### `_MealOccurrenceViewState.didUpdateWidget`

**ID:** `SYMBOL-e4882bef710d8ab2` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:103`

```dart
void didUpdateWidget(covariant MealOccurrenceView oldWidget)
```

Znovu načte data při přepnutí identity výskytu.

**Vstupy, výsledek, účinky a meze:** Porovnává pouze occurrence.localId. Změna času, porce nebo jiných údajů při stejném ID ponechá předchozí Future; aktuální hlavička a čas grafu mohou být nové, podklady staré.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-6af27d83cc568812"></a>
### `_MealOccurrenceViewState._load`

**ID:** `SYMBOL-6af27d83cc568812` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:112`

```dart
Future<_OccurrenceContext> _load()
```

Načte místní pětihodinový kontext a dopočítá IOB.

**Vstupy, výsledek, účinky a meze:** Zachytí čtyři DAO, čas jídla a okno. Postupně načte glykémie, dávky od začátku okna minus aktuální IOB lookback, jídla a léčby hypo. Dávkové markery omezí na viditelné okno, vyloučí cílové ID z ostatních jídel, seřadí události a spočítá 61 vzorků přes původní calculateIob. Chybu kteréhokoli kroku propaguje; dílčí kontext nevrací.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-06bf33d9cb4844f4"></a>
### `_MealOccurrenceViewState._load.@where:1`

**ID:** `SYMBOL-06bf33d9cb4844f4` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:142`

```dart
(d)
```

Ponechá dávky uvnitř viditelného okna včetně krajů.

**Vstupy, výsledek, účinky a meze:** Porovnává přesné timestamp, nikoli vazbu mealEventId, typ inzulinu nebo prostřik. Starší dávky zůstávají ve vstupu IOB, ale nemají viditelný marker.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-3b96acf88b1625d1"></a>
### `_MealOccurrenceViewState._load.@sort:1`

**ID:** `SYMBOL-3b96acf88b1625d1` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:147`

```dart
(a, b)
```

Seřadí viditelné dávky od nejstarší.

**Vstupy, výsledek, účinky a meze:** Porovnává timestamp. Pro shodný čas neuvádí dodatečný klíč; pořadí takových položek není samostatnou zárukou.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-6f4984c57a126814"></a>
### `_MealOccurrenceViewState._load.@where:2`

**ID:** `SYMBOL-6f4984c57a126814` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:156`

```dart
(m)
```

Vyloučí cílovou konzumaci ze seznamu ostatních jídel.

**Vstupy, výsledek, účinky a meze:** Porovnává localId s aktuálním widget.occurrence až po asynchronních čteních. Při změně widgetu za běhu může starý Future vyloučit nové ID z původního časového okna; zobrazení konkrétního Future dále řídí Flutter.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-eb625c586791c599"></a>
### `_MealOccurrenceViewState._load.@sort:2`

**ID:** `SYMBOL-eb625c586791c599` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:158`

```dart
(a, b)
```

Seřadí ostatní jídla podle času konzumace.

**Vstupy, výsledek, účinky a meze:** Vzestupně podle eventTime, po odebrání cílového ID. Nefiltruje shodu katalogu nebo názvu.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-3074458f9d3c1bfd"></a>
### `_MealOccurrenceViewState._load.@sort:3`

**ID:** `SYMBOL-3074458f9d3c1bfd` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:164`

```dart
(a, b)
```

Seřadí léčby hypo podle jejich času.

**Vstupy, výsledek, účinky a meze:** Vzestupně podle timestamp. Seřazení mění seznam vrácený DAO; nepřepočítává sacharidy ani dávku.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-810e0494aa53fc4d"></a>
### `_MealOccurrenceViewState.build`

**ID:** `SYMBOL-810e0494aa53fc4d` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:183`

```dart
Widget build(BuildContext context)
```

Zobrazí načtení, chybu nebo kompletní detail.

**Vstupy, výsledek, účinky a meze:** FutureBuilder nad uloženým Future. Plné vizuální sestavení bylo staticky přečtené; izolované ověření provádělo řídicí metody a data, nikoli Flutter vykreslení.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-893bc4b19650153c"></a>
### `_MealOccurrenceViewState.build.@builder:1`

**ID:** `SYMBOL-893bc4b19650153c` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:189`

```dart
(context, snap)
```

Přepne vizuální obsah podle dokončení načítání.

**Vstupy, výsledek, účinky a meze:** Ne-done má indikátor výšky chartHeight+120, chyba vypíše mealDetailLoadError s technickým textem. Úspěch vytvoří posuvný seznam s volitelnou hlavičkou, událostmi, grafem a legendou. Vlastní retry tlačítko ani samostatná informace o neúplném zdroji zde nejsou.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-0ae5e3e348ace30c"></a>
### `MealOccurrencePage`

**ID:** `SYMBOL-0ae5e3e348ace30c` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:259`

```dart
class MealOccurrencePage
```

Otevře jeden výskyt jako samostatnou obrazovku.

**Vstupy, výsledek, účinky a meze:** Tenký Scaffold nad sdíleným MealOccurrenceView. Používá se z Deníku, historie detailu katalogu i kompaktní historie návrhu.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-4447223f18eebcc7"></a>
### `MealOccurrencePage.new`

**ID:** `SYMBOL-4447223f18eebcc7` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:262`

```dart
const MealOccurrencePage({super.key, required this.occurrence})
```

Převezme konkrétní konzumaci pro samostatnou stránku.

**Vstupy, výsledek, účinky a meze:** Occurrence povinné, key volitelný. Nepřenačítá identitu události ze serveru podle ID.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e7b394bffb09ab88"></a>
### `MealOccurrencePage.build`

**ID:** `SYMBOL-e7b394bffb09ab88` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:266`

```dart
Widget build(BuildContext context)
```

Přidá lištu s názvem výskytu a sdílený detail.

**Vstupy, výsledek, účinky a meze:** Barvy `gb.bg`, AppBar bez zvýšení a tělo MealOccurrenceView. Žádná tlačítka úprav nebo smazání.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2a7f2d9e35681021"></a>
### `_OccurrenceHeader`

**ID:** `SYMBOL-2a7f2d9e35681021` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:280`

```dart
class _OccurrenceHeader
```

Zobrazí identitu a uložený snímek konzumace.

**Vstupy, výsledek, účinky a meze:** Název z mealNameSnapshot, původní porce/jednotka, místní datum a čas, známé uložené živiny a miniatura. Nečte aktuální výživu katalogové předlohy.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-90c8df09b88f4aea"></a>
### `_OccurrenceHeader.new`

**ID:** `SYMBOL-90c8df09b88f4aea` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:282`

```dart
const _OccurrenceHeader({required this.meal})
```

Převezme událost do hlavičky.

**Vstupy, výsledek, účinky a meze:** Povinný MealEventRow; samotný constructor neprovádí čtení ani přepočet porce.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-299a08175b32b2ac"></a>
### `_OccurrenceHeader._textSnimku`

**ID:** `SYMBOL-299a08175b32b2ac` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:285`

```dart
String? _textSnimku(BuildContext context)
```

Převede historický snímek výživy na krátký text.

**Vstupy, výsledek, účinky a meze:** NutritionValues.zeZaznamu odfiltruje nekonečné, záporné a NaN hodnoty. KratkyTextVyzivy s sacharidy=true vypíše známé živiny včetně známé nuly; při všech null vrátí null. Nevynásobí znovu porcí.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c3923e2b2ac900ec"></a>
### `_OccurrenceHeader.build`

**ID:** `SYMBOL-c3923e2b2ac900ec` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:291`

```dart
Widget build(BuildContext context)
```

Sestaví hlavičku s fotografií, názvem, porcí a časem.

**Vstupy, výsledek, účinky a meze:** UTC převede do místní zóny telefonu, lokální DateTime zachová. Datum den.měsíc.rok, čas HH:mm. Porce zde používá běžný převod double a může mít .0, v současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)) mimo en s čárkou (`150,0`); snímek má zvláštní číselný formát. Neznámý celý snímek řádek skryje.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-ac0181cebe8426e6"></a>
### `_OccurrenceThumb`

**ID:** `SYMBOL-ac0181cebe8426e6` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:348`

```dart
class _OccurrenceThumb
```

Zobrazí miniaturu výskytu s katalogovým fallbackem.

**Vstupy, výsledek, účinky a meze:** Hrana 44 logických px. Přednost má místní cache serverové fotografie konzumace, potom místní fotografie předlohy; jinak ikona. Samotný detail nestahuje nový obrázek ze serveru.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-2372d35c28b1996e"></a>
### `_OccurrenceThumb.new`

**ID:** `SYMBOL-2372d35c28b1996e` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:352`

```dart
const _OccurrenceThumb({required this.occurrence})
```

Převezme údaje potřebné k výběru fotografie.

**Vstupy, výsledek, účinky a meze:** ServerId výskytu pro cache a mealId pro katalog. Velikost není veřejný měnitelný parametr.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-1ae8ecf70c459022"></a>
### `_OccurrenceThumb._resolve`

**ID:** `SYMBOL-1ae8ecf70c459022` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:359`

```dart
Future<String?> _resolve()
```

Najde přednostní cestu fotografie.

**Vstupy, výsledek, účinky a meze:** Nenull serverId zkusí MealEventPhotoService.getPhotoPath. Nenull výsledek vrátí; jinak volá FoodPhotoService podle mealId. Nezachytí chybu první služby, takže při výjimce se katalogový fallback neprovede.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c9b35f6a5066c061"></a>
### `_OccurrenceThumb.build`

**ID:** `SYMBOL-c9b35f6a5066c061` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:368`

```dart
Widget build(BuildContext context)
```

Při sestavení vytvoří nový Future pro miniaturu.

**Vstupy, výsledek, účinky a meze:** FutureBuilder dostává nové _resolve, ne sdílený uložený Future. Časté rebuildy mohou opakovat lookup. Skutečný Flutter lifecycle, IO a obrazová dekódovací cesta nebyly vykonány.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-927120b231eeed23"></a>
### `_OccurrenceThumb.build.@builder:1`

**ID:** `SYMBOL-927120b231eeed23` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:372`

```dart
(ctx, snap)
```

Zobrazí cestu jako oříznutý obrázek nebo ikonu.

**Vstupy, výsledek, účinky a meze:** Používá snap.data bez samostatné větve hasError. Nenull path vede k Image.file s cover; vlastní errorBuilder pro chybu dekódování chybí. Při absenci dat je ikona jídla.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-6501b401f39cf74c"></a>
### `_EvKind`

**ID:** `SYMBOL-6501b401f39cf74c` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:391`

```dart
enum _EvKind
```

Rozliší čtyři druhy událostí v časové ose.

**Vstupy, výsledek, účinky a meze:** TargetMeal je zvýrazněná cílová konzumace; meal další jídlo, dose dávka a rescue léčba hypo. Enum sám nevyjadřuje serverové spárování.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b8bad391aabfc926"></a>
### `_WindowEvent`

**ID:** `SYMBOL-b8bad391aabfc926` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:394`

```dart
class _WindowEvent
```

Sjednotí události pro chronologické řádky.

**Vstupy, výsledek, účinky a meze:** Čas, kind, ikona, barva, název a volitelný podtitulek. Obsahuje zobrazovací data, nikoli plný editovatelný klinický záznam.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f6944c22dc324c73"></a>
### `_WindowEvent.new`

**ID:** `SYMBOL-f6944c22dc324c73` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:397`

```dart
const _WindowEvent({
    required this.time,
    required this.kind,
    required this.icon,
    required this.color,
    required this.title,
    this.subtitle,
  })
```

Vytvoří popisek jedné události.

**Vstupy, výsledek, účinky a meze:** Vše kromě subtitle povinné. Nezaokrouhluje, nevaliduje a neurčuje vlastní časové okno.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5d28880d042b1dfa"></a>
### `_casUdalosti`

**ID:** `SYMBOL-5d28880d042b1dfa` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:413` (současný kód repozitáře)

```dart
String _casUdalosti(AppLocalizations l10n, {required DateTime t, required DateTime mealTime})
```

Vyjádří relativní čas obecné události vůči jídlu.

**Vstupy, výsledek, účinky a meze:** Rozdíl `t − mealTime` v celých minutách přes `Duration.inMinutes`, tedy s ořezem k nule. Méně než −1 min dá „N min před jídlem“, −1 až 1 „při jídle“ a více než 1 „+N min po jídle“; ±119 s je proto ještě „při jídle“. Jen text, nic neukládá ani nepočítá. Jde o top-level funkci N7 s tělem dřívějšího `_timing`; používá ji `_timing` a `casDavkyUJidla` pro jiný než rychlý inzulin. Je ve vydaných APK od 1.42.0+56 (N7, `1d4fc0e26`), včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.41.0+55 ji nemá.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-4cb2710c503ca06b"></a>
### `casDavkyUJidla`

**ID:** `SYMBOL-4cb2710c503ca06b` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:425` (současný kód repozitáře, `@visibleForTesting`)

```dart
String casDavkyUJidla(AppLocalizations l10n, {required String? insulinType, required DateTime t, required DateTime mealTime})
```

Popíše čas dávky vůči jídlu; text pre-bolus dá jen rychlému inzulinu.

**Vstupy, výsledek, účinky a meze:** Pro `insulinType == 'rapid'` platí dřívější širší meze: méně než −5 min dá „pre-bolus N min před jídlem“, −5 až 5 „při jídle“ a více než 5 „+N min po jídle“ (±359 s je „při jídle“). Každý jiný typ, tedy `long`, smíšený, neznámý i `null`, dostane meze [`_casUdalosti`](#symbol-5d28880d042b1dfa) −1 až 1. Dlouhý inzulin 47 min před jídlem má proto „47 min před jídlem“ místo „pre-bolus 47 min před jídlem“. Dávka jiného než rychlého inzulinu 3 min před jídlem už není „při jídle“, ale „3 min před jídlem“. Porovnání typu je přesné včetně velikosti písmen. Jde jen o text: dávku, vazbu k jídlu, IOB ani graf nemění. Volá ji `_WindowEventsSection.build`; `@visibleForTesting` slouží projektovému testu, který dokumentace nespouštěla. Je ve vydaných APK od 1.42.0+56 (N7, `1d4fc0e26`), včetně 1.46.2+62 nainstalovaného 17. 11. 2026; starší APK 1.41.0+55 ji nemá a všem dávkám dává pre-bolus podle `_doseTiming`.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-bd507fe6d277061d"></a>
### `_WindowEventsSection`

**ID:** `SYMBOL-bd507fe6d277061d` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:445`

```dart
class _WindowEventsSection
```

Složí časovou osu jídla a jeho okolí.

**Vstupy, výsledek, účinky a meze:** Povinné cílové jídlo, dávky, ostatní jídla, léčby hypo a referenční mealTime. Vstupy přebírá jako již načtené; nefiltrované přímé vstupy sama neomezuje časovým intervalem.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-29bb60ec4b91e948"></a>
### `_WindowEventsSection.new`

**ID:** `SYMBOL-29bb60ec4b91e948` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:450`

```dart
const _WindowEventsSection({
    required this.occurrence,
    required this.doses,
    required this.otherMeals,
    required this.rescues,
    required this.mealTime,
  })
```

Převezme všechny skupiny událostí a nulový čas osy.

**Vstupy, výsledek, účinky a meze:** Není zde parametr vazby dávky k jídlu. Předané seznamy určuje _load; constructor nedopočítává data.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-e7674877d54d5ca7"></a>
### `_WindowEventsSection.build`

**ID:** `SYMBOL-e7674877d54d5ca7` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:464`

```dart
Widget build(BuildContext context)
```

Vytvoří a seřadí popisky všech dodaných událostí.

**Vstupy, výsledek, účinky a meze:** Cílové jídlo vždy zahrne a označí toto jídlo. Ostatním přidá porci a odstup. Dávky vypíše na 1 desetinu, rychlý/long přeloží, jiný typ doslova a prostřik označí. Časový popis dávky ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře vytváří [`casDavkyUJidla`](#symbol-4cb2710c503ca06b) podle typu inzulinu; starší APK 1.41.0+55 používá `_doseTiming` pro všechny dávky. Léčba překládá pouze kostky/lzicky; jiný jednotkový text se ztratí a carbsGrams se neukáže. Původní datová část byla vykonána, vizuální Column/řádky jen čteny.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-7c197c1399095add"></a>
### `_WindowEventsSection.build.@sort:1`

**ID:** `SYMBOL-7c197c1399095add` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:541`

```dart
(a, b)
```

Seřadí společný seznam všech typů podle času.

**Vstupy, výsledek, účinky a meze:** Vzestupně, bez dodatečné priority cílového jídla při stejném čase. Počet událostí zahrnuje cílovou konzumaci.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-aea11e954c548693"></a>
### `_WindowEventsSection._timing`

**ID:** `SYMBOL-aea11e954c548693` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:569`

```dart
String _timing(DateTime t, AppLocalizations l10n)
```

Vyjádří relativní čas jídla nebo léčby hypo.

**Vstupy, výsledek, účinky a meze:** Rozdíl v celých minutách se ořezává směrem k nule. Méně než-1min před jídlem, interval-1..1 při jídle, více než 1 po jídle; například±119sekund proto ještě při jídle. V současném kódu repozitáře metoda jen předá `mealTime` funkci [`_casUdalosti`](#symbol-5d28880d042b1dfa), která má stejné meze.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-38a4c14eba0a172a"></a>
### `_WindowEventsSection._doseTiming`

**ID:** `SYMBOL-38a4c14eba0a172a` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:534`

```dart
String _doseTiming(DateTime t, AppLocalizations l10n)
```

Použije širší časovou toleranci popisu dávky. **Ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) ani v současném kódu repozitáře metoda není** (N7, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)); nahradila ji [`casDavkyUJidla`](#symbol-4cb2710c503ca06b). Karta popisuje starší APK 1.41.0+55, kde metoda dávala text pre-bolus i dlouhému inzulinu.

**Vstupy, výsledek, účinky a meze:** Po ořezu na celé minuty méně než-5 → pre-bolus, -5..5 → při jídle, nad 5 → po jídle. Označení vychází pouze z času, ne z úmyslu nebo vazby; ±359 sekund je ještě při jídle.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-47f9e48e7fe38563"></a>
### `_WindowEventsSection._num`

**ID:** `SYMBOL-47f9e48e7fe38563` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:573`

```dart
String _num(double v, AppLocalizations l10n)
```

Zkrátí celočíselnou porci bez desetinné části.

**Vstupy, výsledek, účinky a meze:** Celé double převede na int text, ostatní na běžné toString, které v současném kódu repozitáře projde `desetinnaCarkaVTextu` s jazykem z [`_jazyk`](#symbol-a9dd594ea8695d46): mimo en čárka (`1,5`). Počet míst neomezuje, nezaokrouhluje a nevaliduje libovolné nekonečné vstupy.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a9dd594ea8695d46"></a>
### `_WindowEventsSection._jazyk`

**ID:** `SYMBOL-a9dd594ea8695d46` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:578`

```dart
static String _jazyk(AppLocalizations l10n)
```

Vrátí kód jazyka aplikace pro desetinný oddělovač v sekci Události v okně.

**Vstupy, výsledek, účinky a meze:** Z `l10n.localeName` vezme část před podtržítkem (cs, sk, en). Nic neověřuje; každý kód kromě přesného en vede ve formátovačích na čárku. Bez vedlejších účinků. Používají jej [`_num`](#symbol-47f9e48e7fe38563) a řádky dávek a léčby hypo v okně (`mmolText`). Platí v současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../../zmeny/vydani.md)).

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [desetinná čárka v mobilu](jednotky-a-desetinna-carka.md#mista-n10) a [vydání](../../zmeny/vydani.md).

<a id="symbol-492c5c8040b25ca0"></a>
### `_WindowEventsSection._eventRow`

**ID:** `SYMBOL-492c5c8040b25ca0` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:582`

```dart
Widget _eventRow(BuildContext context, _WindowEvent e)
```

Vykreslí čas a text jednoho řádku události.

**Vstupy, výsledek, účinky a meze:** Cílový druh zvýrazní barvou a tučnějším titulkem. UTC převede na místní HH:mm. Název a neprázdný podtitulek mají jeden řádek s výpustkou, bez vlastní akce nebo detailu po klepnutí.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-d31d45aeeac5283d"></a>
### `_ChartLegend`

**ID:** `SYMBOL-d31d45aeeac5283d` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:637`

```dart
class _ChartLegend
```

Vysvětlí barvy obou křivek a tří okolních druhů událostí.

**Vstupy, výsledek, účinky a meze:** Zelená CGM/cílové jídlo, akcent IOB(U), jantarová dávka, modrá jiné jídlo, červená léčba hypo. Barevný význam neříká, že všechny načtené glykémie pocházejí z jediného senzoru.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-9e812241f3236dc4"></a>
### `_ChartLegend.new`

**ID:** `SYMBOL-9e812241f3236dc4` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:639`

```dart
const _ChartLegend()
```

Vytvoří bezstavovou legendu.

**Vstupy, výsledek, účinky a meze:** Bez argumentů, texty bere při build z lokalizací.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5e3926cfc7ee51a9"></a>
### `_ChartLegend.build`

**ID:** `SYMBOL-5e3926cfc7ee51a9` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:641`

```dart
Widget build(BuildContext context)
```

Složí pět položek do zalamovací legendy.

**Vstupy, výsledek, účinky a meze:** Používá Wrap, mezery 14 a meziřádkově6. Zalamování je deklarováno v kódu; skutečné úzké obrazovky a zvětšené písmo nebyly ověřeny.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-bf7452502683cec2"></a>
### `_LegendDot`

**ID:** `SYMBOL-bf7452502683cec2` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:664`

```dart
class _LegendDot
```

Zobrazí jeden barevný klíč legendy.

**Vstupy, výsledek, účinky a meze:** Pár barva a popisek, bez událostí a klinického výpočtu.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-38d057cfefcdf33a"></a>
### `_LegendDot.new`

**ID:** `SYMBOL-38d057cfefcdf33a` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:665`

```dart
const _LegendDot({required this.color, required this.label})
```

Převezme barvu a text položky legendy.

**Vstupy, výsledek, účinky a meze:** Oba údaje povinné. Text nevaliduje ani automaticky nepřekládá.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-685c9e49c25149ee"></a>
### `_LegendDot.build`

**ID:** `SYMBOL-685c9e49c25149ee` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:668`

```dart
Widget build(BuildContext context)
```

Vykreslí čárku a malý popisek.

**Vstupy, výsledek, účinky a meze:** Čárka 12×4 s oblými rohy, mezera 6 a text 11. Žádná interaktivní změna viditelnosti série.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-c907dbc143aee34f"></a>
### `_MealCgmIobChart`

**ID:** `SYMBOL-c907dbc143aee34f` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:691`

```dart
class _MealCgmIobChart
```

Převede glykémie a IOB na společné plátno se dvěma osami.

**Vstupy, výsledek, účinky a meze:** Čas je relativní k jídlu. CGM používá levé měřítko, IOB je lineárně přepočtené s popisky na pravé ose. Pevné prahy 3.9 a10.0 se nečtou z osobního nastavení. Graf nemá dotykové tooltipy.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cd18a709be4e473c"></a>
### `_MealCgmIobChart.new`

**ID:** `SYMBOL-cd18a709be4e473c` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:696`

```dart
const _MealCgmIobChart({
    required this.mealTime,
    required this.cgm,
    required this.iobSpots,
    required this.doses,
    required this.otherMeals,
    required this.rescues,
    required this.beforeMin,
    required this.afterMin,
  })
```

Převezme body a události pro graf.

**Vstupy, výsledek, účinky a meze:** Všechny série, čas i beforeMin/afterMin jsou povinné. Constructor nevaliduje rozsahy, nesynchronizuje data ani nepřepočítává dávky.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-960f1fd2c863260e"></a>
### `_MealCgmIobChart.build`

**ID:** `SYMBOL-960f1fd2c863260e` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:721`

```dart
Widget build(BuildContext context)
```

Připraví souřadnice, osy, barevná pásma a série grafu.

**Vstupy, výsledek, účinky a meze:** Glykémie převede na ořezané celé minuty a seřadí. Bez glykémií a s každým IOB==0 vrátí nedostatek dat i při existujících markerech. Zvolí osy a přepočet IOB, potom vytvoří LineChart. Původní číselný úsek byl vykonán, samotný fl_chart a jeho osové/grid callbacky nikoli.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-6374193dc17aeb2a"></a>
### `_MealCgmIobChart.build.@sort:1`

**ID:** `SYMBOL-6374193dc17aeb2a` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:730`

```dart
(a, b)
```

Seřadí glykémie podle ořezané minutové souřadnice.

**Vstupy, výsledek, účinky a meze:** Sekundy se ztratí před řazením. Více měření stejné minuty zůstává bez deduplikace a bez dodatečného pořadového klíče.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-3ce5c5135b5ea204"></a>
### `_MealCgmIobChart.build.@every:1`

**ID:** `SYMBOL-3ce5c5135b5ea204` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:732`

```dart
(s)
```

Rozpozná nulovou křivku IOB pro prázdný stav.

**Vstupy, výsledek, účinky a meze:** Každé y musí být přesně 0; prázdný seznam podmínku splňuje. NaN není nula. Rozhodnutí se použije jen při současně prázdných glykémiích.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-069d2a5ef9928979"></a>
### `_MealCgmIobChart.build.@map:1`

**ID:** `SYMBOL-069d2a5ef9928979` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:744`

```dart
(s)
```

Vybere hodnoty glykémie pro rozsah levé osy.

**Vstupy, výsledek, účinky a meze:** Použije syrové y bez nové kontroly konečnosti, zdroje nebo jednotky. Očekává validní data z místní vrstvy.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-5d384424f09ec291"></a>
### `_MealCgmIobChart.build.@reduce:1`

**ID:** `SYMBOL-5d384424f09ec291` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:745`

```dart
(a, b)
```

Najde nejnižší hodnotu načtené glykémie.

**Vstupy, výsledek, účinky a meze:** Pouze při neprázdné sérii; porovnává a<b. Nenahrazuje filtr nekonečných nebo NaN podkladů.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cfd6a7978bcddde8"></a>
### `_MealCgmIobChart.build.@reduce:2`

**ID:** `SYMBOL-cfd6a7978bcddde8` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:746`

```dart
(a, b)
```

Najde nejvyšší hodnotu načtené glykémie.

**Vstupy, výsledek, účinky a meze:** Pouze při neprázdné sérii; porovnává a>b. Výsledná horní osa má následný strop 24, přesto původní vyšší bod zůstane v sérii.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-aba55d12e81d3f25"></a>
### `_MealCgmIobChart.build.@fold:1`

**ID:** `SYMBOL-aba55d12e81d3f25` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:755`

```dart
(m, s)
```

Najde kladné maximum vzorků IOB.

**Vstupy, výsledek, účinky a meze:** Začíná 0 a nahrazuje pouze při s.y>m. Hodnota pod 1 vede k pravému maximu 1; od 1 včetně se použije násobek 1.2.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-698c4e7e364177fa"></a>
### `_MealCgmIobChart.build.iobToLeft`

**ID:** `SYMBOL-698c4e7e364177fa` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:759`

```dart
double iobToLeft(double iob)
```

Lineárně přepočte IOB(U) do souřadnic levé osy.

**Vstupy, výsledek, účinky a meze:** cgmMin+(IOB/iobMax)*(cgmMax-cgmMin). Nulové IOB leží na spodní hraně levé osy, nikoli v hodnotě nula glykémie. Průsečík křivek není rovností fyzikálních jednotek.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-cd6917f212497f9c"></a>
### `_MealCgmIobChart.build.@map:2`

**ID:** `SYMBOL-cd6917f212497f9c` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:762`

```dart
(s)
```

Přepočte každý IOB vzorek při zachování jeho času.

**Vstupy, výsledek, účinky a meze:** Nový FlSpot zachová x a změní y funkcí iobToLeft. Výpočet IOB už proběhl v _load a toto je jen změna zobrazovacího měřítka.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-dd3a70756ecc6ef3"></a>
### `_MealCgmIobChart.build.@getDrawingVerticalLine:1`

**ID:** `SYMBOL-dd3a70756ecc6ef3` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:777`

```dart
(v)
```

Určí vzhled hodinové svislé mřížky.

**Vstupy, výsledek, účinky a meze:** Přerušovaná neutrální čára 0.8; hodnota v se nepoužije k další klasifikaci. Deklarace pouze staticky přečtena.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f2a241a6ba35d06a"></a>
### `_MealCgmIobChart.build.@getDrawingHorizontalLine:1`

**ID:** `SYMBOL-f2a241a6ba35d06a` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:784`

```dart
(v)
```

Zvolí vzhled vodorovné mřížky podle blízkosti prahů.

**Vstupy, výsledek, účinky a meze:** V rámci 0.01 kolem 3.9 nebo 10 vrací zvýrazněnou barevnou čáru, jinak neutrální. Samotný horizontální interval 2 nezaručuje volání přesně u3.9; prahová barevná pásma jsou nezávislá. Render neověřen.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-92f81ff743efccb1"></a>
### `_MealCgmIobChart.build.@getTitlesWidget:1`

**ID:** `SYMBOL-92f81ff743efccb1` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:810`

```dart
(value, _)
```

Vypíše vnitřní celočíselné popisky levé osy.

**Vstupy, výsledek, účinky a meze:** Kraje<=min nebo>=max a neceločíselné hodnoty skryje. Čísla jsou prostý int text; interval osy 2. Bez jednotkové konverze podle uživatelské volby.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-18456401b11d5567"></a>
### `_MealCgmIobChart.build.@getTitlesWidget:2`

**ID:** `SYMBOL-18456401b11d5567` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:830`

```dart
(value, _)
```

Převede svislou souřadnici zpět na jednotky IOB.

**Vstupy, výsledek, účinky a meze:** Krajní popisky skryje. Uvnitř použije (value-cgmMin)/(cgmMax-cgmMin)*iobMax na 1 desetinu a barvou akcentu; v současném kódu repozitáře přes `mmolUi`, mimo en s čárkou. Interval je čtvrtina rozsahu levé osy.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-40c9e6947fcd4360"></a>
### `_MealCgmIobChart.build.@getTitlesWidget:3`

**ID:** `SYMBOL-40c9e6947fcd4360` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:849`

```dart
(value, _)
```

Pojmenuje osu času po hodinách od jídla.

**Vstupy, výsledek, účinky a meze:** Zaokrouhlí value na celé minuty, přijme jen násobky 60. Nula je značka jídla, kladné hodiny mají plus, záporné minus. Osa není běžný denní hodinový čas.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-f648e7291bb6452b"></a>
### `_MealCgmIobChart._buildMarkers`

**ID:** `SYMBOL-f648e7291bb6452b` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:919`

```dart
List<VerticalLine> _buildMarkers(BuildContext context, AppLocalizations l10n)
```

Vytvoří značku cílového jídla a značky okolních událostí.

**Vstupy, výsledek, účinky a meze:** Cílové jídlo vždy x0. Ostatní série po skupinách: jídla, dávky, léčby. Polohu určí ořezanými celými minutami a vynechá mimo before/after. Neprovádí globální časové řazení, deduplikaci ani vizuální řešení překrytí. Dávkový text má celé U.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-62d1f7295e3c3a25"></a>
### `_MealCgmIobChart._buildMarkers.@labelResolver:1`

**ID:** `SYMBOL-62d1f7295e3c3a25` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:937`

```dart
(_)
```

Vrátí popisek nulového markeru.

**Vstupy, výsledek, účinky a meze:** Lokalizovaná značka jídla, bez názvu konkrétní potraviny.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-a388c9e44c9f0c84"></a>
### `_MealCgmIobChart._buildMarkers.@labelResolver:2`

**ID:** `SYMBOL-a388c9e44c9f0c84` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:960`

```dart
(_)
```

Označí jinou konzumaci symbolem příboru.

**Vstupy, výsledek, účinky a meze:** Stejný symbol pro každé jiné jídlo; úplný název je v seznamu událostí, nikoli markeru.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-8df11f98d73fc64f"></a>
### `_MealCgmIobChart._buildMarkers.@labelResolver:3`

**ID:** `SYMBOL-8df11f98d73fc64f` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:984`

```dart
(_)
```

Označí dávku zaokrouhlenou na celé jednotky.

**Vstupy, výsledek, účinky a meze:** Amount.toStringAsFixed(0)+U: například 1.5U se zobrazí 2U a0.4U jako 0U. Text neuvádí typ ani prostřik; podrobný seznam má 1 desetinu a příznak prostřiku.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

<a id="symbol-b35d70515f7767cf"></a>
### `_MealCgmIobChart._buildMarkers.@labelResolver:4`

**ID:** `SYMBOL-b35d70515f7767cf` · **Umístění:** `mobile/lib/presentation/widgets/meal_occurrence_view.dart:1008`

```dart
(_)
```

Označí léčbu hypo symbolem bonbonu.

**Vstupy, výsledek, účinky a meze:** Neuvádí množství, jednotku nebo gramy sacharidů. Podrobnosti je nutné hledat v původním záznamu.

**Souvislosti:** [Detail výskytu](../../technika/vyskyt-jidla.md), [výpočtová karta](../../medicina/graf-vyskytu.md), [IOB](../../medicina/iob.md), [návod](../../uzivatel/vyskyt-jidla.md) a [vydání](../../zmeny/vydani.md).

