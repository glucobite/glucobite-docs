# Reference rychlého přidání jídla

[Reference](../README.md) · [Technika](../../technika/rychle-pridani.md) · [Návod](../../uzivatel/rychle-pridani.md)

Všech 110 symbolů sedmi souborů. 100 izolovaných kontrol původního řídicího kódu a vybraných metod UI s explicitními náhradami; celý render/navigace pouze staticky. Předchozí parser je závislost, jeho karty ani kontroly se nepřičítají znovu.

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, ale lišty SnackBar rychlého přidání a nabídky dávky po jídle používají barvy zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59 a ve vydaných APK od 1.46.0+60, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, berou lišty barvy z tématu (commity `481c51fa1`, `09eb222ff`). Oranžová (offline, duplicita) a červená (chyba) lišta mají tokeny `SemanticColors` se stejnou hodnotou, v obou režimech. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

## Modul `mobile/lib/domain/entities/meal_entity.dart`

<a id="symbol-69ac556003603855"></a>
### `MealEntity`

**ID:** `SYMBOL-69ac556003603855` · **Umístění:** `mobile/lib/domain/entities/meal_entity.dart:1`

```dart
class MealEntity
```

Nese katalogovou položku nezávisle na konkrétním snědení.

**Vstupy, výsledek, účinky a meze:** Lokální id a volitelné serverId mají různé jmenné prostory. Název, kategorie, výchozí množství/jednotka, oblíbenost a sacharidy slouží výběru; pět volitelných výživových hodnot a source popisují katalog. Výživa je na výchozí porci, null znamená neznámé. Třída nic nepočítá ani nevaliduje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-643a618254ee70a6"></a>
### `MealEntity.new`

**ID:** `SYMBOL-643a618254ee70a6` · **Umístění:** `mobile/lib/domain/entities/meal_entity.dart:22`

```dart
const MealEntity({
    required this.id,
    this.serverId,
    required this.name,
    this.categoryId,
    required this.defaultPortionUnit,
    required this.defaultPortionValue,
    required this.isFavorite,
    this.carbsGrams,
    this.kcal,
    this.proteinG,
    this.fatG,
    this.fiberG,
    this.portionGrams,
    this.source,
  })
```

Sestaví neměnný katalogový záznam.

**Vstupy, výsledek, účinky a meze:** Povinné id, name, defaultPortionUnit/Value a isFavorite; ostatní nullable. Bez kopírování, ukládání či automatického přepočtu na 100g. Konstruktor přijme i neplatné číslo, validaci zajišťují konkrétní vstupy.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

## Modul `mobile/lib/domain/entities/meal_category_entity.dart`

<a id="symbol-09dd617801955a00"></a>
### `MealCategoryEntity`

**ID:** `SYMBOL-09dd617801955a00` · **Umístění:** `mobile/lib/domain/entities/meal_category_entity.dart:1`

```dart
class MealCategoryEntity
```

Nese kategorii katalogu a její vzhled.

**Vstupy, výsledek, účinky a meze:** Lokální/serverové ID, name/nameNormalized, barva, ikona a sortOrder. Nemá vazbu na konkrétní jídelní událost; název kategorie se při uložení události snímkuje odděleně.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-9b14b46e7c72d6a9"></a>
### `MealCategoryEntity.new`

**ID:** `SYMBOL-9b14b46e7c72d6a9` · **Umístění:** `mobile/lib/domain/entities/meal_category_entity.dart:10`

```dart
const MealCategoryEntity({
    required this.id,
    this.serverId,
    required this.name,
    required this.nameNormalized,
    required this.color,
    required this.icon,
    required this.sortOrder,
  })
```

Přijme údaje kategorie beze změny.

**Vstupy, výsledek, účinky a meze:** Vše kromě serverId je povinné. Název sám nenormalizuje, nekontroluje barvu či pořadí a nevytváří databázový záznam.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

## Modul `mobile/lib/presentation/pages/quick_add/carbs_scaler.dart`

<a id="symbol-0e7a1ddd5c1ae800"></a>
### `CarbsValidationException`

**ID:** `SYMBOL-0e7a1ddd5c1ae800` · **Umístění:** `mobile/lib/presentation/pages/quick_add/carbs_scaler.dart:1`

```dart
class CarbsValidationException
```

Označuje odmítnutí sacharidového vstupu pro kalkulačku.

**Vstupy, výsledek, účinky a meze:** Nese české vysvětlení pro UI. Není síťová chyba ani důkaz, že jídlo nebylo dříve uloženo.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-6099924a6bdb174b"></a>
### `CarbsValidationException.new`

**ID:** `SYMBOL-6099924a6bdb174b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/carbs_scaler.dart:2`

```dart
const CarbsValidationException(this.message)
```

Uloží zprávu odmítnutí.

**Vstupy, výsledek, účinky a meze:** Povinný řetězec; žádné další kódy či validace.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-066653242439b582"></a>
### `CarbsValidationException.toString`

**ID:** `SYMBOL-066653242439b582` · **Umístění:** `mobile/lib/presentation/pages/quick_add/carbs_scaler.dart:6`

```dart
String toString()
```

Vrátí přímo zprávu pro čtenáře.

**Vstupy, výsledek, účinky a meze:** Nepřidává název třídy ani zásobník.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-4d8491a99b7c24f7"></a>
### `scaleCarbsGramsForBolus`

**ID:** `SYMBOL-4d8491a99b7c24f7` · **Umístění:** `mobile/lib/presentation/pages/quick_add/carbs_scaler.dart:10`

```dart
double? scaleCarbsGramsForBolus(
  double? catalogCarbs,
  double defaultPortion,
  double portions,
)
```

Přepočte známé sacharidy na skutečně zadané množství.

**Vstupy, výsledek, účinky a meze:** Při null vrací null před jakoukoli další validací. Jinak všechna tři čísla musí být konečná; základ je defaultPortion>0,01 ? defaultPortion :1. Výsledek catalogCarbs*(portions/basis) musí být konečný,>0 a<=500g. Nevynucuje kladnost jednotlivých čísel samostatně, takže přímé dva záporné vstupy mohou dát kladný výsledek. UI porci hlídá zvlášť. Nic neomezuje přepsáním na hranici.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

## Modul `mobile/lib/presentation/pages/quick_add/quick_add_state.dart`

<a id="symbol-93b82bfe9e1a22d7"></a>

### `QuickAddStatus`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-93b82bfe9e1a22d7) zahrnuje současný význam a návaznosti U8.

<a id="symbol-a20e4ac27ce0c69e"></a>

### `QuickAddState`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-a20e4ac27ce0c69e) zahrnuje současný význam a návaznosti U8.

<a id="symbol-461bb735de109489"></a>

### `QuickAddState.new`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-461bb735de109489) zahrnuje současný význam a návaznosti U8.

<a id="symbol-ba4bb031a3790d5f"></a>

### `QuickAddState.filteredMeals`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-ba4bb031a3790d5f) zahrnuje současný význam a návaznosti U8.

<a id="symbol-2d60dadc3ec33dc1"></a>

### `QuickAddState.filteredMeals.@where:1`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-2d60dadc3ec33dc1) zahrnuje současný význam a návaznosti U8.

<a id="symbol-2c80eff966099c59"></a>

### `QuickAddState.copyWith`

[Aktuální karta](rychle-jidlo-jadro.md#symbol-2c80eff966099c59) zahrnuje současný význam a návaznosti U8.


## Modul `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart`

<a id="symbol-2dde7f86de087eaa"></a>
### `QuickAddSnimek`

**ID:** `SYMBOL-2dde7f86de087eaa` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:13`

```dart
class QuickAddSnimek
```

Uchová vstupy jídla z okamžiku otevření dávkové karty.

**Vstupy, výsledek, účinky a meze:** Jídlo, množství, jednotka, čas a poznámka chrání před záměnou s později vybraným jídlem. Kategorie není ve snímku textem; save ji dohledává v tehdy aktuálním seznamu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-a8575ad539aa546b"></a>
### `QuickAddSnimek.new`

**ID:** `SYMBOL-a8575ad539aa546b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:21`

```dart
const QuickAddSnimek({
    required this.meal,
    required this.portionValue,
    required this.portionUnit,
    required this.eventTime,
    required this.note,
  })
```

Sestaví snímek s povinnými vstupy.

**Vstupy, výsledek, účinky a meze:** Hodnoty pouze převezme. Jídlo má final pole, ale nenastává validace porce ani času.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-6044b12b3fdbb4ab"></a>
### `QuickAddSnimek.zeStavu`

**ID:** `SYMBOL-6044b12b3fdbb4ab` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:35`

```dart
static QuickAddSnimek? zeStavu(
    QuickAddState state, {
    double? portionValue,
  })
```

Zachytí formulář, případně s přesně parsovanou porcí.

**Vstupy, výsledek, účinky a meze:** Bez selectedMeal vrátí null. portionValue z argumentu má přednost před stavem; ostatní hodnoty přebere. Nepřepočítává sacharidy.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-47ac1a6356231df8"></a>
### `QuickAddCubit`

**ID:** `SYMBOL-47ac1a6356231df8` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:53`

```dart
class QuickAddCubit
```

Řídí rychlé přidání z místního katalogu.

**Vstupy, výsledek, účinky a meze:** Odebírá seznam jídel/kategorií, uchovává formulář, zapisuje událost přes repository a spustí sync. userId se zachytí při vytvoření; třída nehlídá generaci účtu. Návrh ani inzulinovou dávku sama neukládá.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-d82950471fe7777d"></a>
### `QuickAddCubit.new`

**ID:** `SYMBOL-d82950471fe7777d` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:64`

```dart
QuickAddCubit({
    required MealRepository mealRepo,
    required MealEventRepository mealEventRepo,
    required this.userId,
  })  : _mealRepo = mealRepo,
        _mealEventRepo = mealEventRepo,
        super(QuickAddState())
```

Zapojí repository, účet a dva odběry.

**Vstupy, výsledek, účinky a meze:** Povinné obě repository a userId; vytvoří výchozí stav a hned odebírá všechna jídla a kategorie. Registraci SyncService vyžaduje až save.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-59cf6b06865b8735"></a>
### `QuickAddCubit._subscribeToMeals`

**ID:** `SYMBOL-59cf6b06865b8735` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:75`

```dart
void _subscribeToMeals()
```

Zahájí sledování všech katalogových jídel.

**Vstupy, výsledek, účinky a meze:** watchMeals bez limitu argumentu; chyby streamu nemají vlastní onError. Odběr uloží pro přepnutí a close.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-afe029e6aa26a667"></a>
### `QuickAddCubit._subscribeToMeals.@listen:1`

**ID:** `SYMBOL-afe029e6aa26a667` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:76`

```dart
(meals)
```

Promítne nový seznam do stavu.

**Vstupy, výsledek, účinky a meze:** Ponechá ostatní části formuláře. Nemá vlastní guard isClosed ani epochu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-d56a60a9e6c971a0"></a>
### `QuickAddCubit._subscribeToCategories`

**ID:** `SYMBOL-d56a60a9e6c971a0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:81`

```dart
void _subscribeToCategories()
```

Zahájí sledování kategorií.

**Vstupy, výsledek, účinky a meze:** Jeden odběr, bez lokálního onError; aktualizace ovlivňuje i pozdější textový snímek kategorie.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-6cb4152f260dae89"></a>
### `QuickAddCubit._subscribeToCategories.@listen:1`

**ID:** `SYMBOL-6cb4152f260dae89` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:82`

```dart
(categories)
```

Nahradí kategorie ve stavu.

**Vstupy, výsledek, účinky a meze:** Vybrané jídlo ani kategorii filtru tím nevaliduje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-381abadc5d58c5d0"></a>
### `QuickAddCubit.selectCategory`

**ID:** `SYMBOL-381abadc5d58c5d0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:87`

```dart
void selectCategory(int? categoryId)
```

Vybere kategorii a vypne filtr oblíbených.

**Vstupy, výsledek, účinky a meze:** Null znamená všechny. Emitne nový filtr a znovu připojí správný stream; hledaný text ponechá.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-093a23612cba6c71"></a>
### `QuickAddCubit.selectCategory.@selectedCategoryId:1`

**ID:** `SYMBOL-093a23612cba6c71` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:89`

```dart
()
```

Předá zvolenou nullable kategorii do copyWith.

**Vstupy, výsledek, účinky a meze:** Callback dovoluje výslovně vymazat filtr hodnotou null.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-6a53d94d442d1423"></a>
### `QuickAddCubit.showFavorites`

**ID:** `SYMBOL-6a53d94d442d1423` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:95`

```dart
void showFavorites()
```

Přepne na oblíbená jídla.

**Vstupy, výsledek, účinky a meze:** showFavorites=true a selectedCategoryId=null, potom nový stream. Textové hledání zachovává.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-4567330a2f2d6f37"></a>
### `QuickAddCubit.showFavorites.@selectedCategoryId:1`

**ID:** `SYMBOL-4567330a2f2d6f37` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:98`

```dart
()
```

Vymaže filtr kategorie při oblíbených.

**Vstupy, výsledek, účinky a meze:** Vrací null pro explicitní změnu stavu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-80668d602311023a"></a>
### `QuickAddCubit._updateMealStream`

**ID:** `SYMBOL-80668d602311023a` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:103`

```dart
void _updateMealStream()
```

Nahradí odběr jídel podle filtru.

**Vstupy, výsledek, účinky a meze:** Cancel starého odběru nečeká. Priorita oblíbené, konkrétní kategorie, všechna jídla. Repository má default oblíbených 50; všechny/kategorie zde bez ořezu. Žádné generační ID starého callbacku.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-f7617a3cd58484f3"></a>
### `QuickAddCubit._updateMealStream.@listen:1`

**ID:** `SYMBOL-f7617a3cd58484f3` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:106`

```dart
(meals)
```

Předá nový seznam oblíbených do stavu.

**Vstupy, výsledek, účinky a meze:** Pouze copyWith(meals), ostatní formulář zachová; neřeší chybu streamu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-ac0ec40c1482f22d"></a>
### `QuickAddCubit._updateMealStream.@listen:2`

**ID:** `SYMBOL-ac0ec40c1482f22d` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:112`

```dart
(meals)
```

Předá nový seznam vybrané kategorie do stavu.

**Vstupy, výsledek, účinky a meze:** Pouze copyWith(meals), ostatní formulář zachová; neřeší chybu streamu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-0105d3a1dc476c6c"></a>
### `QuickAddCubit._updateMealStream.@listen:3`

**ID:** `SYMBOL-0105d3a1dc476c6c` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:116`

```dart
(meals)
```

Předá nový seznam všech jídel do stavu.

**Vstupy, výsledek, účinky a meze:** Pouze copyWith(meals), ostatní formulář zachová; neřeší chybu streamu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-89baeb72c9894c78"></a>
### `QuickAddCubit.updateSearch`

**ID:** `SYMBOL-89baeb72c9894c78` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:123`

```dart
void updateSearch(String query)
```

Uloží hledaný řetězec.

**Vstupy, výsledek, účinky a meze:** Bez trimu či síťového dotazu; filtrování provádí QuickAddState.filteredMeals.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-7e90757e2779fe1b"></a>
### `QuickAddCubit.selectMeal`

**ID:** `SYMBOL-7e90757e2779fe1b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:127`

```dart
void selectMeal(MealEntity meal)
```

Vybere jídlo a nastaví jeho výchozí množství/jednotku.

**Vstupy, výsledek, účinky a meze:** Vrátí stav idle a vymaže chybu. Čas, poznámka, filtry a hledání se nerestartují.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-8928cab2424f82e2"></a>
### `QuickAddCubit.selectMeal.@selectedMeal:1`

**ID:** `SYMBOL-8928cab2424f82e2` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:129`

```dart
()
```

Předá nově vybranou položku.

**Vstupy, výsledek, účinky a meze:** Callback copyWith nahradí předchozí jídlo.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-a8dbd1b64f19d94f"></a>
### `QuickAddCubit.selectMeal.@errorMessage:1`

**ID:** `SYMBOL-a8dbd1b64f19d94f` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:133`

```dart
()
```

Vymaže starou chybu při výběru jídla.

**Vstupy, výsledek, účinky a meze:** Vrací null; neřeší příčinu předchozí chyby.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-f61f42dfa6c57cb9"></a>
### `QuickAddCubit.updatePortionValue`

**ID:** `SYMBOL-f61f42dfa6c57cb9` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:137`

```dart
void updatePortionValue(double value)
```

Aktualizuje množství ve formuláři.

**Vstupy, výsledek, účinky a meze:** Přímé copyWith bez validace. Ověření textu a podmínek nabídky patří volajícímu UI; samotný setter nic nezapisuje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-7e17718bab9d4cda"></a>
### `QuickAddCubit.updatePortionUnit`

**ID:** `SYMBOL-7e17718bab9d4cda` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:141`

```dart
void updatePortionUnit(String unit)
```

Aktualizuje jednotku ve formuláři.

**Vstupy, výsledek, účinky a meze:** Přímé copyWith bez validace. Ověření textu a podmínek nabídky patří volajícímu UI; samotný setter nic nezapisuje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-a3171ed3f3a3a65f"></a>
### `QuickAddCubit.updateEventTime`

**ID:** `SYMBOL-a3171ed3f3a3a65f` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:145`

```dart
void updateEventTime(DateTime time)
```

Aktualizuje čas události ve formuláři.

**Vstupy, výsledek, účinky a meze:** Přímé copyWith bez validace. Ověření textu a podmínek nabídky patří volajícímu UI; samotný setter nic nezapisuje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-109713ef72d927d8"></a>
### `QuickAddCubit.updateNote`

**ID:** `SYMBOL-109713ef72d927d8` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:149`

```dart
void updateNote(String note)
```

Aktualizuje poznámku ve formuláři.

**Vstupy, výsledek, účinky a meze:** Přímé copyWith bez validace. Ověření textu a podmínek nabídky patří volajícímu UI; samotný setter nic nezapisuje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-af3a9072ab65d05c"></a>
### `QuickAddCubit.save`

**ID:** `SYMBOL-af3a9072ab65d05c` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:153`

```dart
Future<void> save({String? localUuid, QuickAddSnimek? snimek})
```

Zapíše jídelní událost ze snímku nebo aktuálního formuláře.

**Vstupy, výsledek, účinky a meze:** Bez jídla nic. Klíč (lokálníID, kalendářní minuta) se porovnává jen s posledním dokončeným uložením. Emit saving, dohledání textu kategorie z živého stavu, await addMealEvent, nastavení klíče a spuštění sync bez čekání. Při stále stejném ID vymaže výběr/poznámku, jinak je ponechá. Chyby převádí na error. Není zámek souběhu, generace účtu či guard uzavření; všechny přesné meze obsahuje průchod.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-f649a87e6546d7c6"></a>
### `QuickAddCubit.save.@errorMessage:1`

**ID:** `SYMBOL-f649a87e6546d7c6` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:176`

```dart
()
```

Označí shodu s posledním uložením jako duplicate.

**Vstupy, výsledek, účinky a meze:** UI tento zvláštní klíč překládá na oranžovou hlášku. Porce a poznámka nejsou součástí porovnání.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-7c61c45faf2fae88"></a>
### `QuickAddCubit.save.@where:1`

**ID:** `SYMBOL-7c61c45faf2fae88` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:188`

```dart
(c)
```

Vybere kategorii odpovídající jídlu snímku.

**Vstupy, výsledek, účinky a meze:** Porovnává lokální id nad aktuálními state.categories; první shoda poskytne categorySnapshot.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-8d8c820406d8ff16"></a>
### `QuickAddCubit.save.@then:1`

**ID:** `SYMBOL-8d8c820406d8ff16` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:210`

```dart
(_)
```

Přijme úspěšné dokončení sync na pozadí.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo: žádný další stav UI ani potvrzení dávky.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-113891e977ad7446"></a>
### `QuickAddCubit.save.@onError:1`

**ID:** `SYMBOL-113891e977ad7446` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:210`

```dart
(e)
```

Zapíše chybu asynchronní synchronizace do debug výstupu.

**Vstupy, výsledek, účinky a meze:** Error handler zabrání této Future změnit saved na error; retry zde neprovádí. Registrace či synchronní vyvolání sync může selhat již ve vnějším try.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-0fffbc7eead510e6"></a>
### `QuickAddCubit.save.@callback:1`

**ID:** `SYMBOL-0fffbc7eead510e6` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:217`

```dart
()
```

Vymaže selectedMeal po úspěchu, pokud má stále stejné ID.

**Vstupy, výsledek, účinky a meze:** Nerozlišuje novou editaci stejné položky od původního formuláře.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-8d6cec87818061e7"></a>
### `QuickAddCubit.save.@errorMessage:2`

**ID:** `SYMBOL-8d6cec87818061e7` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:219`

```dart
()
```

Vyčistí chybu po úspěšném uložení.

**Vstupy, výsledek, účinky a meze:** Vrací null pro copyWith.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-a3b2dcdef1132a8a"></a>
### `QuickAddCubit.save.@errorMessage:3`

**ID:** `SYMBOL-a3b2dcdef1132a8a` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:224`

```dart
()
```

Uchová toString chyby uložení či následného kroku.

**Vstupy, výsledek, účinky a meze:** Není důkazem rollbacku; chyba může vzniknout až po addMealEvent.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-747c61e45d072431"></a>
### `QuickAddCubit.clearSelection`

**ID:** `SYMBOL-747c61e45d072431` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:229`

```dart
void clearSelection()
```

Vrátí výběr jídel do idle.

**Vstupy, výsledek, účinky a meze:** Vymaže jídlo a chybu, ponechá čas, poznámku, množství, jednotku i filtry.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-96b015e46cbcc550"></a>
### `QuickAddCubit.clearSelection.@selectedMeal:1`

**ID:** `SYMBOL-96b015e46cbcc550` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:231`

```dart
()
```

Výslovně zruší výběr jídla.

**Vstupy, výsledek, účinky a meze:** Callback vrací null.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-2f0d9a2a35b3383f"></a>
### `QuickAddCubit.clearSelection.@errorMessage:1`

**ID:** `SYMBOL-2f0d9a2a35b3383f` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:233`

```dart
()
```

Vymaže chybu při zrušení výběru.

**Vstupy, výsledek, účinky a meze:** Callback vrací null, žádný zápis do úložiště.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-ee40ba3d85597aee"></a>
### `QuickAddCubit.resetStatus`

**ID:** `SYMBOL-ee40ba3d85597aee` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:237`

```dart
void resetStatus()
```

Zruší dočasný výsledek do idle.

**Vstupy, výsledek, účinky a meze:** Vymaže chybu, ale ne poslední deduplikační klíč ani formulář.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-ab06cb029bcd10b5"></a>
### `QuickAddCubit.resetStatus.@errorMessage:1`

**ID:** `SYMBOL-ab06cb029bcd10b5` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:240`

```dart
()
```

Vymaže přechodnou chybu.

**Vstupy, výsledek, účinky a meze:** Callback vrací null.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-4ca4285664b987e0"></a>
### `QuickAddCubit.close`

**ID:** `SYMBOL-4ca4285664b987e0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_cubit.dart:244`

```dart
Future<void> close()
```

Zruší odběry a uzavře Cubit.

**Vstupy, výsledek, účinky a meze:** Cancel obou odběrů bez await; vrátí super.close. Rozběhnutý save tím nezruší. Po jeho dokončení může emit na uzavřeném Cubitu vyhodit StateError; další emit v catch opět není chráněný.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

## Modul `mobile/lib/presentation/pages/quick_add/bolus_offer_after_meal.dart`

<a id="symbol-b9e81b0d80363006"></a>
### `BolusOfferVerdict`

**ID:** `SYMBOL-b9e81b0d80363006` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_offer_after_meal.dart:40`

```dart
enum BolusOfferVerdict
```

Rozlišuje nabídku dávkové karty a tři důvody její absence.

**Vstupy, výsledek, účinky a meze:** offer, offline, tooOld a noCarbs jsou rozhodnutí o otevření kalkulačky, nikoli její dávkový výsledek.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-df4d01b579cce124"></a>
### `decideBolusOffer`

**ID:** `SYMBOL-df4d01b579cce124` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_offer_after_meal.dart:59`

```dart
BolusOfferVerdict decideBolusOffer({
  required bool isOnline,
  required DateTime eventTime,
  required DateTime now,
  required double? carbsGrams,
  required bool hasServerId,
})
```

Rozhodne, zda má volající otevřít serverovou kalkulačku.

**Vstupy, výsledek, účinky a meze:** Pořadí offline → stáří v celých minutách>60 → serverovéID nebo kladné sacharidy → noCarbs. Stáří60min59s ještě projde a budoucnost tato funkce neodmítá. Sama nekontroluje konečnost sacharidů; UI/scaler před ní. Aktivní serverový návrh vyžaduje další kontroly kalkulačky.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-98aab5e64cf3edc0"></a>
### `bolusNotOfferedMessage`

**ID:** `SYMBOL-98aab5e64cf3edc0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_offer_after_meal.dart:84`

```dart
String? bolusNotOfferedMessage(
  AppLocalizations l10n,
  BolusOfferVerdict verdict,
)
```

Mapuje verdikt na lokalizovaný důvod.

**Vstupy, výsledek, účinky a meze:** offer vrací null; ostatní tři odpovídající klíče ARB. Text není nový potvrzený výsledek ukládání.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-2dceca565551dfea"></a>
### `showBolusNotOffered`

**ID:** `SYMBOL-2dceca565551dfea` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_offer_after_meal.dart:100`

```dart
void showBolusNotOffered(BuildContext context, BolusOfferVerdict verdict)
```

Zobrazí důvod, proč se dávková karta neotevře.

**Vstupy, výsledek, účinky a meze:** Vyžaduje dostupnou lokalizaci; offer nedělá nic. Ostatní SnackBar4s, oranžová jen offline. Vlastní kontrolu mounted nemá.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-df02bfc2054d5f33"></a>
### `offerBolusAfterFoodDbRecord`

**ID:** `SYMBOL-df02bfc2054d5f33` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_offer_after_meal.dart:115`

```dart
Future<void> offerBolusAfterFoodDbRecord(
  BuildContext context,
  NutritionCardResult result,
)
```

Nabídne dávku k již zapsanému jídlu ze skeneru či databáze.

**Vstupy, výsledek, účinky a meze:** Validace sacharidů používá poměr portionG/portionG, bez druhého běžného škálování. Výjimka se zobrazí červeně před kontrolou sítě. Verdikt vždy hasServerId=false; při offer volá kartu mealId0, bez lokálníID, jednotka g, čas/UUID/fiber flag z výsledku. Tato funkce sama recorded neověřuje, to dělá volající. OnConfirm/onCancel prázdné, jídlo zůstává. Při neplatných velmi malých porcí základ scaleru není totožný poměr.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-3d4bfe62033f52b1"></a>
### `offerBolusAfterFoodDbRecord.@onConfirm:1`

**ID:** `SYMBOL-3d4bfe62033f52b1` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_offer_after_meal.dart:185`

```dart
(_)
```

Přijme návrat čísla z karty již zapsaného jídla.

**Vstupy, výsledek, účinky a meze:** Prázdná funkce: jídlo znovu neukládá a nevytváří inzulinovou dávku.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-d1f6c51ea8582553"></a>
### `offerBolusAfterFoodDbRecord.@onCancel:1`

**ID:** `SYMBOL-d1f6c51ea8582553` · **Umístění:** `mobile/lib/presentation/pages/quick_add/bolus_offer_after_meal.dart:186`

```dart
()
```

Ponechá již zapsané jídlo při zrušení dávkové karty.

**Vstupy, výsledek, účinky a meze:** Prázdná funkce, nic nemaže.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

## Modul `mobile/lib/presentation/pages/quick_add/quick_add_page.dart`

<a id="symbol-0b49846f0c8e7cb2"></a>
### `_openFoodDbAndOfferBolus`

**ID:** `SYMBOL-0b49846f0c8e7cb2` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:26`

```dart
Future<void> _openFoodDbAndOfferBolus(
  BuildContext context,
  QuickAddCubit cubit,
  Widget page,
)
```

Vrátí výsledek skeneru či hledání na živou rodičovskou obrazovku.

**Vstupy, výsledek, účinky a meze:** Otevře přes celou obrazovku pomocí root helperu, await výsledek, při nemounted konec. Každý nenull výsledek obnoví filtr všech kategorií. Pouze NutritionCardResult.recorded spustí nabídku; katalog-only či jiné výsledky nikoli.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-c4770c6eaa502d94"></a>
### `_openFoodDbAndOfferBolus.@otevritPresCelouObrazovku:1`

**ID:** `SYMBOL-c4770c6eaa502d94` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:42`

```dart
(_)
```

Vrátí předanou stránku do navigačního helperu.

**Vstupy, výsledek, účinky a meze:** Skener nebo hledání; žádná změna výsledku.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-3574e6f92dd64a96"></a>
### `VstupyKartyDavky`

**ID:** `SYMBOL-3574e6f92dd64a96` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:54`

```dart
class VstupyKartyDavky
```

Nese parsovanou porci a sacharidy pro kartu.

**Vstupy, výsledek, účinky a meze:** Porce double, nullable sacharidyG a bezSacharidu pro známou přesnou nulu. Null sacharidů není nula.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-9ba222ac08528913"></a>
### `VstupyKartyDavky.new`

**ID:** `SYMBOL-9ba222ac08528913` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:56`

```dart
const VstupyKartyDavky({
    required this.porce,
    required this.sacharidyG,
    this.bezSacharidu = false,
  })
```

Přijme připravený vstup karty.

**Vstupy, výsledek, účinky a meze:** Povinná porce a nullable sacharidy; default bezSacharidu=false. Neprovádí výpočet.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-926a7fb1acd27549"></a>
### `vstupyKartyDavky`

**ID:** `SYMBOL-926a7fb1acd27549` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:77`

```dart
VstupyKartyDavky? vstupyKartyDavky({
  required String porceText,
  required MealEntity meal,
})
```

Přeloží aktuální text porce na přesný vstup kalkulačky.

**Vstupy, výsledek, účinky a meze:** Sdílený parser přijme čárku/tečku; neplatný či nekladný text vrací null. Katalogové carbsGrams==0 vrací známou nulu bez scaleru, jinak přepočet s výchozí porcí. Chybný přepočet vyhodí CarbsValidationException.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-ed0d51f282fab99b"></a>

### `QuickAddPage`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-ed0d51f282fab99b) zahrnuje současné vstupy a příznak U8.

<a id="symbol-897decdecac21adc"></a>

### `QuickAddPage.new`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-897decdecac21adc) zahrnuje současné vstupy a příznak U8.

<a id="symbol-54c67997948ecb09"></a>

### `QuickAddPage.build`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-54c67997948ecb09) zahrnuje současné vstupy a příznak U8.

<a id="symbol-bee9cd25d1e7c826"></a>

### `QuickAddPage.build.@create:1`

[Aktuální karta](u8-predvyber-a-karta.md#symbol-bee9cd25d1e7c826) zahrnuje současné vstupy a příznak U8.

<a id="symbol-90d9a5c0451b82e0"></a>
### `_QuickAddView`

**ID:** `SYMBOL-90d9a5c0451b82e0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:139`

```dart
class _QuickAddView
```

Překládá stav rychlého přidání na obrazovku a hlášky.

**Vstupy, výsledek, účinky a meze:** BlocConsumer kombinuje listener přechodů a builder formuláře.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-ad8ec9e6a0cb2592"></a>
### `_QuickAddView.new`

**ID:** `SYMBOL-ad8ec9e6a0cb2592` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:140`

```dart
const _QuickAddView()
```

Vytvoří interní pohled.

**Vstupy, výsledek, účinky a meze:** Bez vstupů a účinků.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-19a05f3093cd9314"></a>
### `_QuickAddView.build`

**ID:** `SYMBOL-19a05f3093cd9314` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:142`

```dart
Widget build(BuildContext context)
```

Zapojí lokalizaci a BlocConsumer.

**Vstupy, výsledek, účinky a meze:** Lokalizace musí existovat. Zobrazení a reakce jsou v samostatných callbackách.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-06fbf20c3cce71e3"></a>
### `_QuickAddView.build.@listener:1`

**ID:** `SYMBOL-06fbf20c3cce71e3` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:147`

```dart
(context, state)
```

Ukáže výsledek saved nebo zvláštní chybu duplicate.

**Vstupy, výsledek, účinky a meze:** Před hláškou skryje předchozí; saved 2s, duplicate oranžově. Obě větve resetují status. Jiné errorMessage tato obrazovka ve vlastním listeneru nezobrazí.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-66109e781dc72fd8"></a>
### `_QuickAddView.build.@builder:1`

**ID:** `SYMBOL-66109e781dc72fd8` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:172`

```dart
(context, state)
```

Vybere seznam nebo formulář podle selectedMeal.

**Vstupy, výsledek, účinky a meze:** Null→MealSelector, jinak MealForm; Scaffold s lokalizovaným názvem. Saving nemění samostatně typ obrazovky.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-4bbd921b5739a92e"></a>
### `_isFiltering`

**ID:** `SYMBOL-4bbd921b5739a92e` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:185`

```dart
bool _isFiltering(QuickAddState state)
```

Rozliší text prázdného katalogu od prázdného hledání.

**Vstupy, výsledek, účinky a meze:** Trim hledání, kategorie či oblíbené. Vlastní filteredMeals ale text netrimuje; pouze mezery mohou skrýt jídla a současně ukázat hlášku prázdného katalogu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-3dd61aa1147afe2f"></a>
### `_MealSelector`

**ID:** `SYMBOL-3dd61aa1147afe2f` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:191`

```dart
class _MealSelector
```

Sestaví volbu jídla, filtry a vstup do veřejné databáze.

**Vstupy, výsledek, účinky a meze:** Přijímá stav a Cubit; filtry kategorií a oblíbených řídí stream, hledání je místní.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-22726d755fc26256"></a>
### `_MealSelector.new`

**ID:** `SYMBOL-22726d755fc26256` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:195`

```dart
const _MealSelector({required this.state, required this.cubit})
```

Přijme aktuální stav a jeho řídicí instanci.

**Vstupy, výsledek, účinky a meze:** Žádné vlastní kopie dat či dotazy.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-ff84204b6f88d1fd"></a>
### `_MealSelector.build`

**ID:** `SYMBOL-ff84204b6f88d1fd` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:197`

```dart
Widget build(BuildContext context)
```

Ukáže vodorovné kategorie, hledání, skener, DB a seznam.

**Vstupy, výsledek, účinky a meze:** Prázdno používá odlišné Day1 texty podle _isFiltering, s akcí DB a vlastním katalogem. Naplněný seznam má názvy, množství a hvězdičku. České Skenovat/Hledat v DB jsou pevné texty.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-521a4060e82d6a9b"></a>
### `_MealSelector.build.@onSelected:1`

**ID:** `SYMBOL-521a4060e82d6a9b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:216`

```dart
(_)
```

Vybere všechna jídla.

**Vstupy, výsledek, účinky a meze:** selectCategory(null), vypne oblíbené a obnoví stream; vyhledávací text zůstane.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-5ea7ad2ffa22fabb"></a>
### `_MealSelector.build.@onSelected:2`

**ID:** `SYMBOL-5ea7ad2ffa22fabb` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:224`

```dart
(_)
```

Vybere oblíbená jídla.

**Vstupy, výsledek, účinky a meze:** showFavorites, podle repository standardně nejvýše 50 položek před textovým filtrem.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-799f0421319797e5"></a>
### `_MealSelector.build.@map:1`

**ID:** `SYMBOL-799f0421319797e5` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:229`

```dart
(cat)
```

Vytvoří čip jedné kategorie.

**Vstupy, výsledek, účinky a meze:** Ikona a název z dat, selected podle lokálníID.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-b54bc0789e7f52e9"></a>
### `_MealSelector.build.@map:1.@onSelected:1`

**ID:** `SYMBOL-b54bc0789e7f52e9` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:234`

```dart
(_)
```

Zvolí konkrétní kategorii.

**Vstupy, výsledek, účinky a meze:** Předá cat.id do Cubitu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-4197aead39141591"></a>
### `_MealSelector.build.@onPressed:1`

**ID:** `SYMBOL-4197aead39141591` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:266`

```dart
()
```

Otevře skener a případně nabídne dávku k záznamu.

**Vstupy, výsledek, účinky a meze:** Sdílený _openFoodDbAndOfferBolus s BarcodeScannerPage.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-92c7d376a8306855"></a>
### `_MealSelector.build.@onPressed:2`

**ID:** `SYMBOL-92c7d376a8306855` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:281`

```dart
()
```

Otevře hledání veřejných potravin.

**Vstupy, výsledek, účinky a meze:** Stejný návratový průchod s FoodSearchPage.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-ec17218228b41384"></a>
### `_MealSelector.build.@onPrimary:1`

**ID:** `SYMBOL-ec17218228b41384` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:315`

```dart
()
```

V prázdném seznamu nabídne hledání v databázi.

**Vstupy, výsledek, účinky a meze:** Stejný společný navigační průchod a podmínka recorded.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-1b3f272f016bc91d"></a>
### `_MealSelector.build.@onSecondary:1`

**ID:** `SYMBOL-1b3f272f016bc91d` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:322`

```dart
()
```

V prázdném seznamu otevře vlastní katalog.

**Vstupy, výsledek, účinky a meze:** GoRouter.push /meals-catalog; jídlo se nevytvoří samo.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-8faa01ff7a3593a5"></a>
### `_MealSelector.build.@itemBuilder:1`

**ID:** `SYMBOL-8faa01ff7a3593a5` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:326`

```dart
(context, index)
```

Sestaví řádek filtrované katalogové položky.

**Vstupy, výsledek, účinky a meze:** Indexuje filteredMeals a předá onTap výběru. Výchozí porce je popisek, nikoli záznam snědení.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-2503946429a95b3d"></a>
### `_MealSelector.build.@itemBuilder:1.@onTap:1`

**ID:** `SYMBOL-2503946429a95b3d` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:330`

```dart
()
```

Přenese vybrané jídlo do formuláře.

**Vstupy, výsledek, účinky a meze:** cubit.selectMeal(meal), se zachováním času/poznámky podle Cubitu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-a26834ed262c4cd0"></a>
### `_MealTile`

**ID:** `SYMBOL-a26834ed262c4cd0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:340`

```dart
class _MealTile
```

Zobrazuje jedinou katalogovou položku.

**Vstupy, výsledek, účinky a meze:** Název, výchozí množství/jednotka (množství přes `desetinnaCarkaVTextuUi`, mimo en s desetinnou čárkou) a případná hvězdička. Nemá mazání ani editaci.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-91bcd05b6b8b95ba"></a>
### `_MealTile.new`

**ID:** `SYMBOL-91bcd05b6b8b95ba` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:344`

```dart
const _MealTile({required this.meal, required this.onTap})
```

Přijme jídlo a akci klepnutí.

**Vstupy, výsledek, účinky a meze:** Callback nic neukládá, dokud jej nevyvolá UI.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-045ed27ce569a42c"></a>
### `_MealTile.build`

**ID:** `SYMBOL-045ed27ce569a42c` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:346`

```dart
Widget build(BuildContext context)
```

Vykreslí ListTile s výběrem.

**Vstupy, výsledek, účinky a meze:** Barvy z tématu, subtitle používá přímou interpolaci double (může mít .0); v současném kódu (je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106)) ji mimo en zobrazí s desetinnou čárkou, počet míst nezaokrouhluje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-fa99b50d7745bdf2"></a>
### `_MealForm`

**ID:** `SYMBOL-fa99b50d7745bdf2` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:364`

```dart
class _MealForm
```

Obaluje lokální editory zvoleného jídla.

**Vstupy, výsledek, účinky a meze:** Stav pochází z Cubitu; textové controllery vznikají v jeho State.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-9ca7c6e1232a5971"></a>
### `_MealForm.new`

**ID:** `SYMBOL-9ca7c6e1232a5971` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:368`

```dart
const _MealForm({required this.state, required this.cubit})
```

Předá stav a Cubit do formuláře.

**Vstupy, výsledek, účinky a meze:** Bez vlastní validace.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-7a215d8aa796c856"></a>
### `_MealForm.createState`

**ID:** `SYMBOL-7a215d8aa796c856` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:370`

```dart
State<_MealForm> createState()
```

Vytvoří stav textových polí.

**Vstupy, výsledek, účinky a meze:** Iniciální texty doplní initState.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-9db74a667b2c3e6f"></a>
### `_MealFormState`

**ID:** `SYMBOL-9db74a667b2c3e6f` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:374`

```dart
class _MealFormState
```

Drží text porce, poznámku a chybu čísla.

**Vstupy, výsledek, účinky a meze:** Nemá didUpdateWidget pro nové externí hodnoty. Přímá změna Cubitu nemusí znovu naplnit existující controllery.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-c4ce4c7d6f473bdd"></a>
### `_MealFormState.initState`

**ID:** `SYMBOL-c4ce4c7d6f473bdd` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:381`

```dart
void initState()
```

Naplní textová pole z počátečního stavu.

**Vstupy, výsledek, účinky a meze:** Porce přes double.toString a hned validace sdíleným parserem, poznámka přes původní text. Malá čísla zapsaná exponentem mají již evidované omezení parseru FIND375.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-e198774162c8cbd0"></a>
### `_MealFormState.dispose`

**ID:** `SYMBOL-e198774162c8cbd0` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:391`

```dart
void dispose()
```

Uvolní oba textové controllery.

**Vstupy, výsledek, účinky a meze:** Potom super.dispose; nerozhoduje o rozběhnutém zápisu Cubitu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-433c721073abc16e"></a>
### `_MealFormState.build`

**ID:** `SYMBOL-433c721073abc16e` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:398`

```dart
Widget build(BuildContext context)
```

Ukáže jídlo, porci, čas, poznámku a Uložit.

**Vstupy, výsledek, účinky a meze:** Porce má chybový text a číselnou klávesnici, jednotka je zde pouze text. Uložit disabled při saving či chybě porce; křížek, čas a textová pole během saving vlastní blokaci nemají. Column není vlastní scrollovací kontejner.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-3bc7bb141c900a2b"></a>
### `_MealFormState.build.@onPressed:1`

**ID:** `SYMBOL-3bc7bb141c900a2b` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:419`

```dart
()
```

Zruší výběr jídla křížkem.

**Vstupy, výsledek, účinky a meze:** Volá clearSelection i když se právě ukládá; zápis tím neanuluje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-dbf005990efff64a"></a>
### `_MealFormState.build.@onChanged:1`

**ID:** `SYMBOL-dbf005990efff64a` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:440`

```dart
(val)
```

Zpracuje každou změnu textu porce.

**Vstupy, výsledek, účinky a meze:** Vždy aktualizuje chybu, do Cubitu pošle pouze platné kladné číslo. Neplatný text tak ponechá předchozí číslo ve stavu, ale zablokuje tlačítko; _handleSave čte text znovu.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-2bcc45b6230b898d"></a>
### `_MealFormState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-2bcc45b6230b898d` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:444`

```dart
()
```

Obnoví lokální chybu porce.

**Vstupy, výsledek, účinky a meze:** Používá sdílený český helper, bez změny databáze.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-2c9e8631e8cc17c2"></a>
### `_MealFormState.build.@callback:1`

**ID:** `SYMBOL-2c9e8631e8cc17c2` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:485`

```dart
()
```

Spustí uložení z právě vykresleného stavu.

**Vstupy, výsledek, účinky a meze:** Předá kontext, widget.state a Cubit do _handleSave; callback je dostupný jen když UI povolí Uložit.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-5d4be04ca63a73a4"></a>
### `_MealFormState._handleSave`

**ID:** `SYMBOL-5d4be04ca63a73a4` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:500`

```dart
void _handleSave(BuildContext context, QuickAddState state, QuickAddCubit cubit)
```

Rozhodne mezi přímým zápisem a dávkovou kartou.

**Vstupy, výsledek, účinky a meze:** Znovu parsuje skutečný text, vytvoří snímek; známá nula uloží bez nabídky. Jinak sdílený verdikt: odmítnutí spustí save a hlášku bez await, offer vytvoří UUID a otevře kartu s místní/serverovou identitou. Confirm uloží snímek se stejným UUID a ignoruje předané U, cancel nic. Vlastní saving guard zde není; klinické okno to samo neověřuje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-aa38019d3617f933"></a>
### `_MealFormState._handleSave.@setState:1`

**ID:** `SYMBOL-aa38019d3617f933` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:520`

```dart
()
```

Označí chybnou porci po poslední kontrole.

**Vstupy, výsledek, účinky a meze:** Nastaví hlášku neplatného čísla a volající ukáže stejný text ve SnackBar. Nic se neuloží. Hlášku neplatného čísla bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z getteru `neplatneCisloHlaska`, tedy z ARB `invalidPositiveNumber` v jazyce aplikace (česky beze změny „Zadejte kladné číslo, např. 0,5“); APK 1.46.2+62 (nainstalované 17. 11. 2026) vrací pevnou českou konstantu `kNeplatneCisloHlaska`.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-91ebac7dfd4e986a"></a>
### `_MealFormState._handleSave.@onConfirm:1`

**ID:** `SYMBOL-91ebac7dfd4e986a` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:604`

```dart
(_)
```

Po přijetí nebo pokračování bez dávky zapíše původní snímek jídla.

**Vstupy, výsledek, účinky a meze:** Předá předem vytvořené UUID; ignoruje číselný argument U. Typ callbacku void znamená, že dávková karta na dokončení save nečeká. Nezapisuje injekci.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-d6951ae9a2a62e9a"></a>
### `_MealFormState._handleSave.@onCancel:1`

**ID:** `SYMBOL-d6951ae9a2a62e9a` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:606`

```dart
()
```

Při zrušení karty nechá ruční jídlo neuložené.

**Vstupy, výsledek, účinky a meze:** Prázdná funkce. Rozdíl proti DB cestě, kde záznam již existuje.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-fca012c953d2b4ef"></a>
### `_TimePicker`

**ID:** `SYMBOL-fca012c953d2b4ef` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:612`

```dart
class _TimePicker
```

Umožní změnit hodinu a minutu události.

**Vstupy, výsledek, účinky a meze:** Přijímá stávající DateTime a callback; vlastní výběr dne nemá.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-864ce1bce38c30ba"></a>
### `_TimePicker.new`

**ID:** `SYMBOL-864ce1bce38c30ba` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:616`

```dart
const _TimePicker({required this.eventTime, required this.onChanged})
```

Přijme čas a příjemce změny.

**Vstupy, výsledek, účinky a meze:** Bez normalizace pásma či validace budoucnosti.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-22a9d2e450f203da"></a>
### `_TimePicker.build`

**ID:** `SYMBOL-22a9d2e450f203da` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:618`

```dart
Widget build(BuildContext context)
```

Ukáže čas HH:mm a klepnutelný dekorovaný řádek.

**Vstupy, výsledek, účinky a meze:** Hodinu bere přímo z eventTime bez toLocal. Lokalizuje název pole, ikona access_time.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="symbol-0dd226edd6fbc12c"></a>
### `_TimePicker.build.@onTap:1`

**ID:** `SYMBOL-0dd226edd6fbc12c` · **Umístění:** `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:626`

```dart
()
```

Otevře systémový výběr času a složí nový DateTime.

**Vstupy, výsledek, účinky a meze:** Zachová rok/měsíc/den, nahradí hodiny/minuty a zahodí sekundy. Konstruktor vytváří místní čas i pokud původní hodnota byla UTC. Zrušení nic neprovede; po await vlastní mounted guard nemá.

**Souvislosti:** [Rychlé přidání](../../technika/rychle-pridani.md) spojuje katalogovou předlohu a událost s [kartou návrhu](karta-navrhu.md). [Návod](../../uzivatel/rychle-pridani.md) rozlišuje zrušení před a po uložení. [Parser](cisla-vyzivovy-formular.md) a [vydání](../../zmeny/vydani.md) určují vstupy a dostupnost.

<a id="ui-2df1e6a8757887fd"></a>

**Místo otevření (výběr času)** `UI-2df1e6a8757887fd` · `showTimePicker` · `mobile/lib/presentation/pages/quick_add/quick_add_page.dart:627`: klepnutí na pole času v rychlém přidání otevře výběr hodiny a minuty předvyplněný časem události. Potvrzení předá nový čas téhož dne zpět formuláři; zrušení nic nezmění.
