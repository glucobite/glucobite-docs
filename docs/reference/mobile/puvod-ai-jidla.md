# Reference místního potvrzení původu AI

[Reference](../README.md) · [Potvrzení hodnot](../../technika/potvrzeni-ai-hodnot.md) · [Katalog](../../uzivatel/potraviny-a-katalog.md)

Pět funkcí celého modulu a 35 kontrol původních těl s výslovnými paměťovými nosiči. Skutečný Drift, úložiště, síť ani UI nevykonány. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/nutrition/puvod_ai_jidla.dart`

<a id="symbol-9a6b4741d5625539"></a>
### `jeZdrojAi`

**ID:** `SYMBOL-9a6b4741d5625539` · **Umístění:** `mobile/lib/core/nutrition/puvod_ai_jidla.dart:25`

```dart
bool jeZdrojAi(String? zdroj)
```

Určí, zda má položka přesný evidovaný původ ai.

**Vstupy, výsledek, účinky a meze:** Přijme nullable String; true jen pro malá písmena ai bez okolních mezer. Neurčuje kvalitu hodnot, model ani skutečný původ podle obsahu.

**Souvislosti:** [Průchod potvrzením](../../technika/potvrzeni-ai-hodnot.md) spojuje uloženou položku, Companion změny a frontu. FoodDetailPage obsluhuje dialog, katalogové editace volají uložení; [fronta a server](../../technika/zmeny-u5-katalog.md) mají vlastní stav a meze. Značka source není důkaz nutriční správnosti.

<a id="symbol-348cc6cd8bf38250"></a>
### `meniVyzivuJidla`

**ID:** `SYMBOL-348cc6cd8bf38250` · **Umístění:** `mobile/lib/core/nutrition/puvod_ai_jidla.dart:28`

```dart
bool meniVyzivuJidla(MealsTableData puvodni, MealsTableCompanion zmeny)
```

Porovná navrženou úpravu živin a referenční porce s uloženou položkou.

**Vstupy, výsledek, účinky a meze:** Změna je přítomné pole se skutečným rozdílem: sacharidy, velikost/jednotka porce, kcal, bílkoviny, tuky, vláknina či hmotnost. Čísla tolerují absolutní rozdíl do 1e−9 včetně, jednotka se pouze trimuje a velikost písmen rozlišuje. Název/kategorie/oblíbené původ nepotvrzují. Neprovádí validaci konečnosti; NaN může dát false.

**Souvislosti:** [Průchod potvrzením](../../technika/potvrzeni-ai-hodnot.md) spojuje uloženou položku, Companion změny a frontu. FoodDetailPage obsluhuje dialog, katalogové editace volají uložení; [fronta a server](../../technika/zmeny-u5-katalog.md) mají vlastní stav a meze. Značka source není důkaz nutriční správnosti.

<a id="symbol-597f657c9baecc23"></a>
### `meniVyzivuJidla.cislo`

**ID:** `SYMBOL-597f657c9baecc23` · **Umístění:** `mobile/lib/core/nutrition/puvod_ai_jidla.dart:31`

```dart
bool cislo(Value<double?> v, double? stare)
```

Rozliší vynechané, neznámé a změněné nepovinné číslo.

**Vstupy, výsledek, účinky a meze:** Value.absent neznamená změnu. Při alespoň jedné null rozhodne nerovnost, takže null→0 je změna. Jinak musí být absolutní rozdíl přísně větší než 1e−9. Funkci volá nadřazený OR přes jednotlivé živiny.

**Souvislosti:** [Průchod potvrzením](../../technika/potvrzeni-ai-hodnot.md) spojuje uloženou položku, Companion změny a frontu. FoodDetailPage obsluhuje dialog, katalogové editace volají uložení; [fronta a server](../../technika/zmeny-u5-katalog.md) mají vlastní stav a meze. Značka source není důkaz nutriční správnosti.

<a id="symbol-120becfa511ffa75"></a>
### `ulozitUpravuJidlaKatalogu`

**ID:** `SYMBOL-120becfa511ffa75` · **Umístění:** `mobile/lib/core/nutrition/puvod_ai_jidla.dart:53`

```dart
Future<void> ulozitUpravuJidlaKatalogu({
  required AppDatabase db,
  required int mealId,
  required MealsTableCompanion zmeny,
})
```

Uloží úpravu položky a následně zařadí její přenos; při změně výživy AI položky přepne původ na manual.

**Vstupy, výsledek, účinky a meze:** Nejprve čte starou položku. Potvrzení vyžaduje existující source ai a meniVyzivuJidla=true; pak přepíše source v companionu na manual. Po await updateMealById teprve await frontu s příznakem. Není zde společná transakce ani catch, výsledek update se nekontroluje. Chybějící řádek stále vede k pokusu o update a frontu. Nečeká na server.

**Souvislosti:** [Průchod potvrzením](../../technika/potvrzeni-ai-hodnot.md) spojuje uloženou položku, Companion změny a frontu. FoodDetailPage obsluhuje dialog, katalogové editace volají uložení; [fronta a server](../../technika/zmeny-u5-katalog.md) mají vlastní stav a meze. Značka source není důkaz nutriční správnosti.

<a id="symbol-6193932acc2b5a31"></a>
### `potvrditHodnotyAi`

**ID:** `SYMBOL-6193932acc2b5a31` · **Umístění:** `mobile/lib/core/nutrition/puvod_ai_jidla.dart:76`

```dart
Future<bool> potvrditHodnotyAi({
  required AppDatabase db,
  required int mealId,
})
```

Výslovně potvrdí již uložené hodnoty AI položky bez změny živin.

**Vstupy, výsledek, účinky a meze:** Chybějící/ne-AI položka vrací false bez zápisu. Jinak zapíše source manual a aktuální updatedAtLocal, potom zařadí potvrzující operaci a vrátí true. Neprověřuje obsah obalu ani lidské posouzení. Dva zápisy nejsou společnou transakcí; chyba fronty se šíří po místním přepnutí a následný stejný pokus může vrátit false bez obnovení operace.

**Souvislosti:** [Průchod potvrzením](../../technika/potvrzeni-ai-hodnot.md) spojuje uloženou položku, Companion změny a frontu. FoodDetailPage obsluhuje dialog, katalogové editace volají uložení; [fronta a server](../../technika/zmeny-u5-katalog.md) mají vlastní stav a meze. Značka source není důkaz nutriční správnosti.

