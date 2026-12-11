# Reference denní karty výživy

[Reference](../README.md) · [Technika](../../technika/karta-vyzivy-dne.md) · [Statistiky](../../uzivatel/statistiky.md)

Všech 20 symbolů celého souboru, 46 izolovaných kontrol původních řídicích metod. Celý render a skutečné DAO jsou posouzeny pouze staticky.

## Modul `mobile/lib/presentation/widgets/nutrition_day_card.dart`

<a id="symbol-bef537e4a26f6bf2"></a>
### `StavRadkuZiviny`

**ID:** `SYMBOL-bef537e4a26f6bf2` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:22`

```dart
enum StavRadkuZiviny
```

Pojmenuje čtyři stavy jedné živiny.

**Vstupy, výsledek, účinky a meze:** Žádné jídlo, přesný součet známých hodnot, součet známé části nebo nevíme. Přesnost zde znamená úplnost evidovaných vstupů, nikoli klinickou či laboratorní přesnost.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-647cb73e8c7655e9"></a>
### `radekZiviny`

**ID:** `SYMBOL-647cb73e8c7655e9` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:37`

```dart
({StavRadkuZiviny stav, double? hodnota, int bezUdaje}) radekZiviny(
  SoucetZiviny s,
)
```

Rozhodne, jak interpretovat součet a počty jedné živiny.

**Vstupy, výsledek, účinky a meze:** Nejprve součet počtů 0→žádné jídlo; potom null součet nebo known 0→nevíme; unknown>0→nejméně; jinak přesně. Známá 0 je platná. Nekonzistentní/záporné počty nevaliduje.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-485478cd0c507bae"></a>
### `textRadkuZiviny`

**ID:** `SYMBOL-485478cd0c507bae` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:61`

```dart
String textRadkuZiviny(
  AppLocalizations l10n,
  SoucetZiviny s,
  String jednotka,
)
```

Sestaví řádek hodnoty, jednotky a chybějících záznamů.

**Vstupy, výsledek, účinky a meze:** Žádné jídlo → pomlčka; přesné → formátované číslo s jednotkou; částečné → nejméně X · N bez údaje; neznámé → nevím · N bez údaje. Používá lokalizace a cisloVyzivy, který sám nevkládá oddělovače tisíců.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-7560ade6dca44dd0"></a>
### `nacistVyzivuDne`

**ID:** `SYMBOL-7560ade6dca44dd0` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:83`

```dart
Future<VyzivaDne> nacistVyzivuDne(
  DateTime den, {
  required Future<VyzivaDne> Function(DateTime den) zeServeru,
  required Future<List<MealEventRow>> Function(DateTime od, DateTime doo)
      zTelefonu,
})
```

Vybere serverový nebo místní souhrn.

**Vstupy, výsledek, účinky a meze:** Nejprve await místní dotaz od místní půlnoci do další půlnoci minus 1µs, vyřadí smazané. Když některý řádek nemá serverId, vrátí místní součet; jinak zkusí server a při chybě místní. Chyba místního dotazu se propaguje před pokusem o server. Kontroluje pouze null ID, nikoli syncStatus.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-2d1f14e78016012c"></a>
### `nacistVyzivuDne.@where:1`

**ID:** `SYMBOL-2d1f14e78016012c` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:98`

```dart
(e)
```

Vyřadí smazané řádky z výsledku místního čtení.

**Vstupy, výsledek, účinky a meze:** Nezkoumá účet, čas ani typ čekající změny. Smazaná událost se neuplatní ani při rozhodování o chybějícím serverId.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-cbbc4dbc2d43192f"></a>
### `nacistVyzivuDne.@any:1`

**ID:** `SYMBOL-cbbc4dbc2d43192f` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:100`

```dart
(e)
```

Rozpozná událost dosud bez serverového ID.

**Vstupy, výsledek, účinky a meze:** Podmínka pouze serverId == null. Nula i záporné nenull ID se považují za přítomné a pending_update s ID sám serverovou větev nezakáže.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-7f3fa9f90ac17bd7"></a>
### `NutritionDayCard`

**ID:** `SYMBOL-7f3fa9f90ac17bd7` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:111`

```dart
class NutritionDayCard
```

Zobrazí souhrn výživy zvoleného dne.

**Vstupy, výsledek, účinky a meze:** Stavová karta ve Statistikách v režimu Den; volitelný loader slouží k náhradě zdroje. Nemá vlastní datumový ovladač, ten poskytuje rodičovská stránka.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-82971e11b1f7ea8d"></a>
### `NutritionDayCard.new`

**ID:** `SYMBOL-82971e11b1f7ea8d` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:113`

```dart
const NutritionDayCard({super.key, required this.den, this.nacist})
```

Přijme den a případný loader.

**Vstupy, výsledek, účinky a meze:** Den povinný, nacist volitelné, key předané rodiči. Neukládá žádnou událost ani nastavení.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-06106d66aecf9476"></a>
### `NutritionDayCard.createState`

**ID:** `SYMBOL-06106d66aecf9476` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:121`

```dart
State<NutritionDayCard> createState()
```

Vytvoří stav denní karty.

**Vstupy, výsledek, účinky a meze:** Vlastní data, příznak chyby a čítač generace požadavku začínají prázdné/false/0.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-634991f8b986c0c5"></a>
### `_NutritionDayCardState`

**ID:** `SYMBOL-634991f8b986c0c5` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:125`

```dart
class _NutritionDayCardState
```

Drží načtený souhrn a chrání jej před starší odpovědí.

**Vstupy, výsledek, účinky a meze:** Generace je místní čítač načítání této karty, nikoli AccountScope. Není zde odběr databáze ani automatické obnovení při dokončení sync.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-6b4a9f82af63d0a8"></a>
### `_NutritionDayCardState.initState`

**ID:** `SYMBOL-6b4a9f82af63d0a8` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:130`

```dart
void initState()
```

Spustí první načtení karty.

**Vstupy, výsledek, účinky a meze:** Volá rodičovské initState a nečekané _nacist, které vlastní chyby zachytí. Do dokončení build ukáže indikátor.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-0120e7b574e5c9e2"></a>
### `_NutritionDayCardState.didUpdateWidget`

**ID:** `SYMBOL-0120e7b574e5c9e2` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:136`

```dart
void didUpdateWidget(covariant NutritionDayCard oldWidget)
```

Při změně kalendářního dne zahájí nový dotaz.

**Vstupy, výsledek, účinky a meze:** DateUtils porovná rok/měsíc/den; při změně vymaže data i chybu a načte. Změna času stejného dne nebo loaderu bez změny dne nenačítá. Starší odpověď hlídá _gen.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-b9b7e3d9b88a5022"></a>
### `_NutritionDayCardState._vychozi`

**ID:** `SYMBOL-b9b7e3d9b88a5022` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:147`

```dart
Future<VyzivaDne> _vychozi(DateTime den)
```

Sestaví standardní loader z lokální DB a serverového klienta.

**Vstupy, výsledek, účinky a meze:** Sdílené Dio z ApiClient a nový MealCatalogApiClient; DAO getByDateRange s limitem 500. V této vrstvě žádný další filtr účtu ani signál o ořezu seznamu.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-96ee94560cc52e27"></a>
### `_NutritionDayCardState._vychozi.@zeServeru:1`

**ID:** `SYMBOL-96ee94560cc52e27` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:149`

```dart
(d)
```

Požádá klienta katalogu o denní serverový souhrn.

**Vstupy, výsledek, účinky a meze:** Předá původní den do vyzivaDne. Parser tohoto klienta vrací VyzivaDne; konkrétní HTTP operace doložena v samostatném kontraktu.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-5c9ef6a16f93ee94"></a>
### `_NutritionDayCardState._vychozi.@zTelefonu:1`

**ID:** `SYMBOL-5c9ef6a16f93ee94` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:151`

```dart
(od, doo)
```

Přečte místní jídelní události včetně časových mezí.

**Vstupy, výsledek, účinky a meze:** getByDateRange(from:od,to:doo,limit:500). Skutečné DAO filtruje isDeleted a čas včetně konce, řadí sestupně; účet nefiltruje a spoléhá na izolaci lokální DB.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-1a1e795afbf8b79f"></a>
### `_NutritionDayCardState._nacist`

**ID:** `SYMBOL-1a1e795afbf8b79f` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:156`

```dart
Future<void> _nacist()
```

Provede loader a použije jen aktuální výsledek.

**Vstupy, výsledek, účinky a meze:** Zvýší _gen, zachytí číslo, await vlastní nebo default loader. Po await vyžaduje mounted a shodu generace. Catch zaloguje a nastaví chybu pouze živé aktuální generaci. Přímé opakované volání samo na začátku nemaže data ani chybu.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-100b1285f93bd9b6"></a>
### `_NutritionDayCardState._nacist.@setState:1`

**ID:** `SYMBOL-100b1285f93bd9b6` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:162`

```dart
()
```

Uloží aktuální načtený souhrn.

**Vstupy, výsledek, účinky a meze:** Nastaví jen _data; předchozí _selhalo automaticky nemaže. Při změně dne jej maže didUpdateWidget.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-fa48a68e4021116e"></a>
### `_NutritionDayCardState._nacist.@setState:2`

**ID:** `SYMBOL-fa48a68e4021116e` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:166`

```dart
()
```

Označí neúspěch aktuálního načtení.

**Vstupy, výsledek, účinky a meze:** Nastaví _selhalo=true, případná stará _data ponechá. Build dává chybě přednost před daty.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-780bb0bffd4b21f8"></a>
### `_NutritionDayCardState.build`

**ID:** `SYMBOL-780bb0bffd4b21f8` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:170`

```dart
Widget build(BuildContext context)
```

Vykreslí stav a pět výživových řádků.

**Vstupy, výsledek, účinky a meze:** Pořadí větví: chyba, načítání, žádné jídlo, souhrn. Souhrn má při neúplnosti větu M z N, řádky kcal/sacharidy/bílkoviny/tuky/vláknina a při místním zdroji vysvětlení. Věta o nevstupování do dávky je ve všech stavech. Místní zdroj se při prázdném dni samostatně neukáže. Render jen staticky.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

<a id="symbol-15d522df99b22518"></a>
### `_NutritionDayCardState._radek`

**ID:** `SYMBOL-15d522df99b22518` · **Umístění:** `mobile/lib/presentation/widgets/nutrition_day_card.dart:250`

```dart
Widget _radek(String nazev, String hodnota)
```

Vykreslí popisek a hotovou hodnotu živiny.

**Vstupy, výsledek, účinky a meze:** Řádek se dvěma Expanded o poměru 2:3, hodnota vpravo a výrazněji. Žádné výpočty ani kliknutí; kontrast a velké písmo čekají na render.

**Souvislosti:** [Denní karta](../../technika/karta-vyzivy-dne.md) používá [výživové jádro](vyziva-jadro.md), [matematiku snímků](../../medicina/vyziva-snimky.md) a [statistiky](../../uzivatel/statistiky.md). Dostupnost viz [vydání](../../zmeny/vydani.md).

