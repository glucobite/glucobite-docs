# Reference mobilního výživového jádra

[Reference](../README.md) · [Technický výklad](../../technika/vyziva-mobilni-jadro.md)

Úplný modul: 45 významových karet. Původní implementace s explicitními náhradami databázových typů a sítě; součást společného dokumentačního ověření s 93 Dart kontrolami. Dalších šest Python kontrol srovnává konkrétní rozdíly serveru.

## Modul `mobile/lib/core/nutrition/nutrition_values.dart`

<a id="symbol-d4a87ff6becf3fc4"></a>
### `NutritionValues`

**ID:** `SYMBOL-d4a87ff6becf3fc4` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:19`

```dart
class NutritionValues
```

Nese pět hodnot výživového snímku.

**Vstupy, výsledek, účinky a meze:** Sacharidy, bílkoviny, tuky a vláknina v gramech, energie v kcal. Null znamená neznámé; constructor dovoluje i nevalidované double. Pomocné továrny platnost filtrují.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-f1cab062edc0a5c3"></a>
### `NutritionValues.new`

**ID:** `SYMBOL-f1cab062edc0a5c3` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:22`

```dart
const NutritionValues({
    this.carbsG,
    this.kcal,
    this.proteinG,
    this.fatG,
    this.fiberG,
  })
```

Sestaví snímek z pěti volitelných hodnot.

**Vstupy, výsledek, účinky a meze:** Default všechny null; final pole a immutable anotace. Nepřidává zdroj, čas ani klinické ověření.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-6e6eadc7ed95bb48"></a>
### `NutritionValues.zKatalogu`

**ID:** `SYMBOL-6e6eadc7ed95bb48` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:30`

```dart
factory NutritionValues.zKatalogu(MealsTableData m)
```

Převezme živiny výchozí porce katalogové položky.

**Vstupy, výsledek, účinky a meze:** Každé pole projde platneCislo, takže záporné/nekonečné/NaN budou null. Sama nepřepočítává porci.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-82873f3369d4c723"></a>
### `NutritionValues.zeZaznamu`

**ID:** `SYMBOL-82873f3369d4c723` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:39`

```dart
factory NutritionValues.zeZaznamu(MealEventRow e)
```

Převezme historický snímek jídelní události.

**Vstupy, výsledek, účinky a meze:** Čte nutrition_* z řádku a filtruje neplatná čísla. Nepoužívá současný katalog a sama nefiltruje účet, den ani smazání.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-6aaa327595945d3b"></a>
### `NutritionValues.vse`

**ID:** `SYMBOL-6aaa327595945d3b` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:56`

```dart
List<double?> get vse
```

Vrátí pět živin v pevném pořadí.

**Vstupy, výsledek, účinky a meze:** Sacharidy, kcal, bílkoviny, tuky, vláknina. Každé čtení vytváří seznam; pořadí je odlišné od VyzivaDne.vse.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-fffb4f140df78424"></a>
### `NutritionValues.jePrazdne`

**ID:** `SYMBOL-fffb4f140df78424` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:59`

```dart
bool get jePrazdne
```

Zjistí, zda všech pět polí chybí.

**Vstupy, výsledek, účinky a meze:** Kontrola null, nikoli číselné validity. Přímý NaN v konstruktoru se považuje za přítomné pole.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-d262a6088eb3ec49"></a>
### `NutritionValues.jePrazdne.@every:1`

**ID:** `SYMBOL-d262a6088eb3ec49` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:60`

```dart
(v)
```

Testuje chybějící jednu hodnotu.

**Vstupy, výsledek, účinky a meze:** v==null nad všemi pěti položkami.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-245e1670e6400455"></a>
### `NutritionValues.jeUplne`

**ID:** `SYMBOL-245e1670e6400455` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:62`

```dart
bool get jeUplne
```

Zjistí přítomnost všech pěti hodnot.

**Vstupy, výsledek, účinky a meze:** Všechny nenull. Platnost vstupu se očekává od továrny či volajícího, žádné ověření biologické správnosti.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-a0c48e67070f5fa5"></a>
### `NutritionValues.jeUplne.@every:1`

**ID:** `SYMBOL-a0c48e67070f5fa5` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:63`

```dart
(v)
```

Testuje přítomnost jedné živiny.

**Vstupy, výsledek, účinky a meze:** v!=null, známá nula zůstává přítomná.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-ece67363a9b5347b"></a>
### `NutritionValues.nasobek`

**ID:** `SYMBOL-ece67363a9b5347b` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:65`

```dart
NutritionValues nasobek(double faktor)
```

Přepočte známou část snímku společným faktorem.

**Vstupy, výsledek, účinky a meze:** Každé nenull pole násobí a zaokrouhlí na 3místa. Faktor se nevaliduje: záporný, Infinity nebo NaN může vytvořit stejný typ neplatného výsledku. Žádný zápis ani doplnění neznámých.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-b9033dbfa3cef38d"></a>
### `NutritionValues.nasobek.x`

**ID:** `SYMBOL-b9033dbfa3cef38d` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:67`

```dart
double? x(double? v)
```

Přepočte jedinou živinu.

**Vstupy, výsledek, účinky a meze:** Null ponechá, jinak zaokrouhlit(v*faktor). Sdílené pravidlo pěti polí.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-531a21c465812da2"></a>
### `NutritionValues.doPayloadu`

**ID:** `SYMBOL-531a21c465812da2` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:77`

```dart
Map<String, double?> doPayloadu()
```

Vytvoří všech pět polí serverového snímku.

**Vstupy, výsledek, účinky a meze:** Klíče nutrition_carbs_g/kcal/protein_g/fat_g/fiber_g jsou vždy přítomné včetně null. Nepřidává množství, source ani timestamp.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-c24b3b5feb1f2474"></a>
### `NutritionValues.zeServeru`

**ID:** `SYMBOL-c24b3b5feb1f2474` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:86`

```dart
factory NutritionValues.zeServeru(Map<String, dynamic> s)
```

Přečte pětičlenný snímek ze serverového mapování.

**Vstupy, výsledek, účinky a meze:** Chybějící a neplatné hodnoty vrací null. Číselný řetězec zde není číslo. Rozpoznání staršího serveru řeší zvlášť serverPosilaSnimek.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-f3b531ba3fdf5a15"></a>
### `NutritionValues.serverPosilaSnimek`

**ID:** `SYMBOL-f3b531ba3fdf5a15` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:97`

```dart
static bool serverPosilaSnimek(Map<String, dynamic> s)
```

Rozliší absenci starého kontraktu od poslané neznámé výživy.

**Vstupy, výsledek, účinky a meze:** Stačí přítomnost jediného z pěti klíčů, i s null či špatným typem. Není kontrola úplnosti obsahu; volající tím chrání starý místní snímek před přepsáním.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-8758bba7a94adba8"></a>
### `NutritionValues.==`

**ID:** `SYMBOL-8758bba7a94adba8` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:106`

```dart
bool operator ==(Object other)
```

Porovná pět hodnot jiného snímku.

**Vstupy, výsledek, účinky a meze:** Vyžaduje NutritionValues a přímou rovnost všech double/null. Bez tolerance; NaN se sobě v přímém porovnání nerovná.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-742025b21ee9af28"></a>
### `NutritionValues.hashCode`

**ID:** `SYMBOL-742025b21ee9af28` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:115`

```dart
int get hashCode
```

Odvodí hash z pěti hodnot.

**Vstupy, výsledek, účinky a meze:** Object.hash ve stejném pořadí jako rovnost. Není trvalé ID ani kontrolní součet dat.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-c74789e517732333"></a>
### `NutritionValues.toString`

**ID:** `SYMBOL-c74789e517732333` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:118`

```dart
String toString()
```

Vytvoří diagnostický popis pěti polí.

**Vstupy, výsledek, účinky a meze:** Obsahuje čísla či null s názvy živin, ne datum či identitu jídla.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-50d45a877e2ffb88"></a>
### `platneCislo`

**ID:** `SYMBOL-50d45a877e2ffb88` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:123`

```dart
double? platneCislo(Object? v)
```

Přijme pouze konečné nezáporné num.

**Vstupy, výsledek, účinky a meze:** Nečíselný objekt včetně String/bool vrátí null; num převede toDouble a odmítne NaN,Infinity a<0. Známá nula zůstane 0. Serverový _num se liší přijetím některých číselných řetězců.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-25f21c42a427a212"></a>
### `zaokrouhlit`

**ID:** `SYMBOL-25f21c42a427a212` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:132`

```dart
double zaokrouhlit(double v)
```

Zaokrouhlí číslo na tisíciny Dartovým roundToDouble.

**Vstupy, výsledek, účinky a meze:** (v*1000).roundToDouble()/1000; přesné půlky od nuly. Není zaručena bitová shoda s Python round při půlkách či binární reprezentaci. Nefinitní hodnoty sám neodmítá.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-4a042a17cc967950"></a>
### `_stejnaJednotka`

**ID:** `SYMBOL-4a042a17cc967950` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:135`

```dart
bool _stejnaJednotka(String a, String b)
```

Porovná jednotky bez okrajových mezer a velikosti písmen.

**Vstupy, výsledek, účinky a meze:** trim().toLowerCase(); neprovádí převod g↔kg či ks↔g. I dva prázdné řetězce se rovnají.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-cea6b8d83afb048f"></a>
### `snimekZKatalogu`

**ID:** `SYMBOL-cea6b8d83afb048f` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:138`

```dart
NutritionValues snimekZKatalogu({
  required MealsTableData? jidlo,
  required double snedenaPorce,
  required String jednotka,
})
```

Vytvoří historický snímek podle poměru množství.

**Vstupy, výsledek, účinky a meze:** Bez katalogu, NaN/nekladné porce či jiné jednotky vrací NutritionValues.nic. Jinak zKatalogu.nasobek(snedena/vychozi). Infinity porcí na rozdíl od serveru výslovně neodmítá; nekonečný základ může dát 0 a nekonečná porce nekonečno. Databázi nemění.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-d22c820bbc4ecff6"></a>
### `SoucetZiviny`

**ID:** `SYMBOL-d22c820bbc4ecff6` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:161`

```dart
class SoucetZiviny
```

Nese známý součet jedné živiny a úplnost počtů.

**Vstupy, výsledek, účinky a meze:** soucet nullable, počty znamych/neznamych integer. Model sám nekontroluje konzistenci počtů a součtu.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-e35daf6e8c7e85c8"></a>
### `SoucetZiviny.new`

**ID:** `SYMBOL-e35daf6e8c7e85c8` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:165`

```dart
const SoucetZiviny({
    required this.soucet,
    required this.znamych,
    required this.neznamych,
  })
```

Přijme součet a oba povinné počty.

**Vstupy, výsledek, účinky a meze:** Bez validace nezápornosti či vztahu ke dni.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-3d347c5a1baa15be"></a>
### `SoucetZiviny.zeServeru`

**ID:** `SYMBOL-3d347c5a1baa15be` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:171`

```dart
factory SoucetZiviny.zeServeru(Object? raw)
```

Přečte dílčí agregaci jedné živiny.

**Vstupy, výsledek, účinky a meze:** NeMap→null/0/0. sum přes platneCislo; počty num.toInt, chybějící 0. Desetinné počty zkrátí, záporné zachová, String vyhodí TypeError a Infinity při toInt selže.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-cd527bb22493e133"></a>
### `SoucetZiviny.uplne`

**ID:** `SYMBOL-cd527bb22493e133` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:186`

```dart
bool get uplne
```

Určí úplnost podle neznamych==0.

**Vstupy, výsledek, účinky a meze:** Prázdný 0/0je úplný i s nullsoučtem; není tvrzení nulového příjmu.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-cced16a9406bf410"></a>
### `ZdrojVyzivyDne`

**ID:** `SYMBOL-cced16a9406bf410` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:190`

```dart
enum ZdrojVyzivyDne
```

Rozliší původ agregace.

**Vstupy, výsledek, účinky a meze:** server nebo telefon; nevyjadřuje čerstvost, klinickou spolehlivost ani absolutní úplnost.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-30504f05aff56895"></a>
### `VyzivaDne`

**ID:** `SYMBOL-30504f05aff56895` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:193`

```dart
class VyzivaDne
```

Nese souhrn pěti živin za označený den.

**Vstupy, výsledek, účinky a meze:** Datum, počet a počet úplných jídel, pět agregací a zdroj. Zóna ze serveru se v tomto modelu neukládá.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-33fafe8602fa52d0"></a>
### `VyzivaDne.new`

**ID:** `SYMBOL-33fafe8602fa52d0` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:197`

```dart
const VyzivaDne({
    required this.datum,
    required this.pocetJidel,
    required this.uplnychJidel,
    required this.sacharidy,
    required this.kcal,
    required this.bilkoviny,
    required this.tuky,
    required this.vlaknina,
    required this.zdroj,
  })
```

Sestaví denní souhrn ze všech povinných částí.

**Vstupy, výsledek, účinky a meze:** Bez validace konzistence či samostatného výpočtu.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-bfa2cdcc548fe6cd"></a>
### `VyzivaDne.zeServeru`

**ID:** `SYMBOL-bfa2cdcc548fe6cd` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:209`

```dart
factory VyzivaDne.zeServeru(Object? raw, DateTime datum)
```

Přečte objekt denní odpovědi a přiřadí datum volajícího.

**Vstupy, výsledek, účinky a meze:** Vyžaduje Map, nutrientsMap a num meal_count; jinak FormatException nebo cast chyba. fully_known_count chybějící 0, pět větví přes SoucetZiviny. Ignoruje serverové date/timezone/is_complete; neověřuje nezápornost či vztahy počtů. Chybějící dílčí živiny nejsou důvodem odmítnutí celého objektu.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-535312448cadcb30"></a>
### `VyzivaDne.uplne`

**ID:** `SYMBOL-535312448cadcb30` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:248`

```dart
bool get uplne
```

Porovná počet úplných jídel s celkovým.

**Vstupy, výsledek, účinky a meze:** uplnychJidel==pocetJidel; při ručně či serverem nekonzistentních datech může být true i s neznámými živinami. Prázdný den je rovněž úplný.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-99e32eae16abe91b"></a>
### `VyzivaDne.vse`

**ID:** `SYMBOL-99e32eae16abe91b` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:251`

```dart
List<SoucetZiviny> get vse
```

Vrátí agregace v pořadí zobrazení.

**Vstupy, výsledek, účinky a meze:** kcal, sacharidy, bílkoviny, tuky, vláknina. Na rozdíl od NutritionValues je energie první.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-ddc0df06918e9f17"></a>
### `vyzivaDneZeZaznamu`

**ID:** `SYMBOL-ddc0df06918e9f17` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:254`

```dart
VyzivaDne vyzivaDneZeZaznamu(DateTime datum, Iterable<MealEventRow> zaznamy)
```

Sečte uloženou výživu předem vybraných místních událostí.

**Vstupy, výsledek, účinky a meze:** Vynechá pouze isDeleted. Každou živinu filtruje na konečná nezáporná čísla, známé sečte a teprve součet zaokrouhlí na desetinu. Nic známého→null. Počty a úplná jídla doplní, zdroj telefon. Datum ani userId v této funkci nefiltruje; za výběr odpovídá volající. Velký konečný součet může přetéct.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-22cbc3368fd2f3e0"></a>
### `vyzivaDneZeZaznamu.@where:1`

**ID:** `SYMBOL-22cbc3368fd2f3e0` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:257`

```dart
(e)
```

Vynechá logicky smazanou událost.

**Vstupy, výsledek, účinky a meze:** !isDeleted, ostatní zdrojové vlastnosti nezkoumá.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-87bbfe158f116a4f"></a>
### `vyzivaDneZeZaznamu.soucet`

**ID:** `SYMBOL-87bbfe158f116a4f` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:258`

```dart
SoucetZiviny soucet(double? Function(MealEventRow) hodnota)
```

Vytvoří agregaci jedné zvolené živiny.

**Vstupy, výsledek, účinky a meze:** platneCislo nad každým aktivním řádkem. Znamych délka seznamu, neznamych celkem−známé, součet na desetinu až po fold. Neodhadne chybějící hodnoty.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-b9fa4099ad3e14ae"></a>
### `vyzivaDneZeZaznamu.soucet.@fold:1`

**ID:** `SYMBOL-b9fa4099ad3e14ae` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:267`

```dart
(a, b)
```

Přičte známou hodnotu k akumulátoru.

**Vstupy, výsledek, účinky a meze:** Dart double a+b, bez kompenzace chyby nebo kontroly přetečení.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-e1b7a00b2d4cb83a"></a>
### `vyzivaDneZeZaznamu.@where:2`

**ID:** `SYMBOL-e1b7a00b2d4cb83a` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:273`

```dart
(e)
```

Rozpozná jídlo se všemi pěti platnými živinami.

**Vstupy, výsledek, účinky a meze:** Převede řádek přes NutritionValues.zeZaznamu a ověří jeUplne.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-fc661ecb45015472"></a>
### `vyzivaDneZeZaznamu.@soucet:1`

**ID:** `SYMBOL-fc661ecb45015472` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:278`

```dart
(e)
```

Vybere sacharidy pro denní součet.

**Vstupy, výsledek, účinky a meze:** Vrací e.nutritionCarbsG; vlastní filtr, počty a rounding provádí společný soucet.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-d235825a3dfe74d3"></a>
### `vyzivaDneZeZaznamu.@soucet:2`

**ID:** `SYMBOL-d235825a3dfe74d3` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:279`

```dart
(e)
```

Vybere energii pro denní součet.

**Vstupy, výsledek, účinky a meze:** Vrací e.nutritionKcal; vlastní filtr, počty a rounding provádí společný soucet.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-174ceafc3b039eb5"></a>
### `vyzivaDneZeZaznamu.@soucet:3`

**ID:** `SYMBOL-174ceafc3b039eb5` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:280`

```dart
(e)
```

Vybere bílkoviny pro denní součet.

**Vstupy, výsledek, účinky a meze:** Vrací e.nutritionProteinG; vlastní filtr, počty a rounding provádí společný soucet.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-4983f9b51fd57dd5"></a>
### `vyzivaDneZeZaznamu.@soucet:4`

**ID:** `SYMBOL-4983f9b51fd57dd5` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:281`

```dart
(e)
```

Vybere tuky pro denní součet.

**Vstupy, výsledek, účinky a meze:** Vrací e.nutritionFatG; vlastní filtr, počty a rounding provádí společný soucet.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-3ab41b589e32f629"></a>
### `vyzivaDneZeZaznamu.@soucet:5`

**ID:** `SYMBOL-3ab41b589e32f629` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:282`

```dart
(e)
```

Vybere vlákninu pro denní součet.

**Vstupy, výsledek, účinky a meze:** Vrací e.nutritionFiberG; vlastní filtr, počty a rounding provádí společný soucet.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-c16c6d4a9bcf6f4e"></a>
### `hraniceDne`

**ID:** `SYMBOL-c16c6d4a9bcf6f4e` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:287`

```dart
({DateTime zacatek, DateTime konec}) hraniceDne(DateTime den)
```

Sestaví dvě místní půlnoci podle kalendářních složek.

**Vstupy, výsledek, účinky a meze:** DateTime(year,month,day) a day+1; není pevné+24h. V místním prostředí Europe/Prague vykonány 23/25h přechody. Vstup předem nepřevádí toLocal, takže předané UTCdatum používá jeho číselné složky.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-2a6ed8f900ff304e"></a>
### `datumProServer`

**ID:** `SYMBOL-2a6ed8f900ff304e` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:295`

```dart
String datumProServer(DateTime den)
```

Formátuje kalendářní datum pro parametr date.

**Vstupy, výsledek, účinky a meze:** Rok nejméně 4 číslice, měsíc/den2, tvarYYYY-MM-DD. Nepřevádí pásmo ani nepřidává čas.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-cb6c7267a03e1c9e"></a>
### `datumProServer.dva`

**ID:** `SYMBOL-cb6c7267a03e1c9e` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:297`

```dart
String dva(int v)
```

Doplní měsíc či den nulou.

**Vstupy, výsledek, účinky a meze:** toString.padLeft(2,0), bez omezení horní délky.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-f36860d7379dea84"></a>
### `cisloVyzivy`

**ID:** `SYMBOL-f36860d7379dea84` · **Umístění:** `mobile/lib/core/nutrition/nutrition_values.dart:301`

```dart
String cisloVyzivy(double v)
```

Připraví číslo živiny pro čitelné zobrazení.

**Vstupy, výsledek, účinky a meze:** Od 10 včetně bez desetin, pod 10 jedna desetina; odstraní koncové.0 a desetinnou tečku nahradí čárkou. Není localezávislé. Podmínka pracuje se znaménkem, nikoli abs; negativní či nefinitní vstup nevaliduje.

**Souvislosti:** [Mobilní jádro](../../technika/vyziva-mobilni-jadro.md), [veřejné potraviny](../../technika/potraviny-mobilni-kontrakt.md) a [matematický výklad](../../medicina/vyziva-snimky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

