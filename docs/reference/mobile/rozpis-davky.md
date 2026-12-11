# Reference výchozího a místního rozbalení dávkové karty

[Reference](../README.md) · [Výklad](../../technika/rozpis-davky.md) · [Notifier](app-settings-notifier.md)

16 karet: celé store a dlaždice, tlačítko a dvě třídy MealInsightCard. [Zbytek celé karty](karta-navrhu.md) je samostatně dokončený. Dřívějších 22 kontrol store/notifier/stavových tříd zůstává platných podle shodných těl; nové obrysové tlačítko U6-F2 má statickou revizi bez renderu.


**Platnost karty:** všech 157 identit současného MealInsightCard zachováno při přezkumu 23. října. Celý Dart AST se liší jen osmi změnami mezí zobrazení malých kroků a přidaným rámečkem2px. Nových 31 kontrol tvoří jedno porovnání a30 provedení původní rovnice/formatteru; úplný Flutter strom a kontrast nebyly nově vykresleny. [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-karta-male-kroky-20261023). Ostatní moduly na této stránce tím nejsou nově převzaté.

## Modul `mobile/lib/core/services/rozpis_vypoctu_store.dart`

<a id="symbol-8d93bfabc47b9a9d"></a>
### `RozpisVypoctuStore`

**ID:** `SYMBOL-8d93bfabc47b9a9d` · **Umístění:** `mobile/lib/core/services/rozpis_vypoctu_store.dart:19`

```dart
class RozpisVypoctuStore
```

Udržuje místní výchozí rozbalení rozpisu dávky.

**Vstupy, výsledek, účinky a meze:** Sdílí jeden statický ValueNotifier se začátkem false a klíč show_bolus_breakdown v SharedPreferences. Volba nemá serverovou synchronizaci; úklid účtu ji zachovává. Není vstupem do výpočtu dávky.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-6ec68987c9a9569c"></a>
### `RozpisVypoctuStore.new`

**ID:** `SYMBOL-6ec68987c9a9569c` · **Umístění:** `mobile/lib/core/services/rozpis_vypoctu_store.dart:20`

```dart
const RozpisVypoctuStore()
```

Vytvoří bezstavovou obsluhu společné volby.

**Vstupy, výsledek, účinky a meze:** Const konstruktor nic nenačítá. Všechny instance používají tentýž statický notifier a stejný klíč.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-b57eee0ebef4c41e"></a>
### `RozpisVypoctuStore.load`

**ID:** `SYMBOL-b57eee0ebef4c41e` · **Umístění:** `mobile/lib/core/services/rozpis_vypoctu_store.dart:30`

```dart
Future<bool> load()
```

Načte boolean z preferencí a vždy podle výsledku nastaví sdílenou hodnotu.

**Vstupy, výsledek, účinky a meze:** Chybějící klíč, špatný typ nebo výjimka → false; výjimku loguje. Hodnotu nastaví po dokončení čtení a vrátí ji. Předchozí true v paměti může při chybě přepsat na false; není zde generace souběžných načtení.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-fd88284725235e7a"></a>
### `RozpisVypoctuStore.save`

**ID:** `SYMBOL-fd88284725235e7a` · **Umístění:** `mobile/lib/core/services/rozpis_vypoctu_store.dart:43`

```dart
Future<void> save(bool zobrazit)
```

Změní hodnotu v paměti a potom ji zkusí uložit.

**Vstupy, výsledek, účinky a meze:** Nejdřív notifier.value, pak getInstance a await setBool. Výjimku pouze loguje; bool false vrácený setBool vůbec nevyhodnocuje. UI volba tedy sama nepotvrzuje persistenci, nevrací se automaticky zpět.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

## Modul `mobile/lib/presentation/pages/settings/rozpis_vypoctu_tile.dart`

<a id="symbol-e44a7f5a949f8bb3"></a>
### `RozpisVypoctuTile`

**ID:** `SYMBOL-e44a7f5a949f8bb3` · **Umístění:** `mobile/lib/presentation/pages/settings/rozpis_vypoctu_tile.dart:13`

```dart
class RozpisVypoctuTile
```

Zobrazuje nastavení výchozího rozbalení dávkové karty.

**Vstupy, výsledek, účinky a meze:** Stateless položka používá sdílený ValueNotifier přes AppSettingsNotifier. Nemá vlastní uloženou kopii volby a neovládá již vytvořený State konkrétní karty.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-dece75478da557b8"></a>
### `RozpisVypoctuTile.new`

**ID:** `SYMBOL-dece75478da557b8` · **Umístění:** `mobile/lib/presentation/pages/settings/rozpis_vypoctu_tile.dart:14`

```dart
const RozpisVypoctuTile({super.key, required this.notifier})
```

Převezme aplikační notifier pro přepínač.

**Vstupy, výsledek, účinky a meze:** Povinný notifier, volitelný key; konstruktor neprovádí zápis ani načtení.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-a0339dbca79f4068"></a>
### `RozpisVypoctuTile.build`

**ID:** `SYMBOL-a0339dbca79f4068` · **Umístění:** `mobile/lib/presentation/pages/settings/rozpis_vypoctu_tile.dart:20`

```dart
Widget build(BuildContext context)
```

Připojí položku Nastavení ke změnám booleanské volby.

**Vstupy, výsledek, účinky a meze:** Použije lokalizované titulky, ikonu výpočtu a ValueListenableBuilder. Úplné tělo staticky přečteno, Flutter vykreslení a skutečné klepnutí nebyly při tvorbě dokumentace provedeny.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-4b30273b2fd244af"></a>
### `RozpisVypoctuTile.build.@builder:1`

**ID:** `SYMBOL-4b30273b2fd244af` · **Umístění:** `mobile/lib/presentation/pages/settings/rozpis_vypoctu_tile.dart:25`

```dart
(context, zobrazit, _)
```

Vykreslí aktuální hodnotu jako SwitchListTile.

**Vstupy, výsledek, účinky a meze:** Value je předané zobrazit, onChanged přímo setZobrazitRozpisVypoctu. V UI zde není potvrzení výsledku persistence nebo rollback; title/subtitle z u6BreakdownSettingTitle/Subtitle.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

## Modul `mobile/lib/presentation/widgets/meal_insight_card.dart`

<a id="symbol-09912509750ce608"></a>
### `MealInsightCard._rozpisTlacitko`

**ID:** `SYMBOL-09912509750ce608` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1876`

```dart
Widget _rozpisTlacitko(
    BuildContext context,
    bool rozbaleno,
    VoidCallback prepnout,
  )
```

Vykreslí místní přepínač viditelnosti rozpisu.

**Vstupy, výsledek, účinky a meze:** Padding nahoře 8 a Center s OutlinedButton.icon. U6-F2 používá onPrimaryContainer pro text, ikonu i obrys 1,2; padding 14×8, písmo 13/700. Klíč a předaný callback zachované. Text a šipka podle rozbaleno, žádný zápis preference či přepočet. Skutečný kontrast nebyl dokumentátorem změřen.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-7d9bb775ced97875"></a>
### `_RozpisPrepinac`

**ID:** `SYMBOL-7d9bb775ced97875` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3381`

```dart
class _RozpisPrepinac
```

Oddělí paměť rozbalení jedné karty od výchozího nastavení telefonu.

**Vstupy, výsledek, účinky a meze:** Stateful obal s builderem(context,rozbaleno,prepnout). Volající používá stabilní ValueKey bolus_rozpis_stav. Změna parametrů karty při zachovaném State sama nevrací výchozí hodnotu.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-d687f5d6ceaa01ca"></a>
### `_RozpisPrepinac.new`

**ID:** `SYMBOL-d687f5d6ceaa01ca` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3388`

```dart
const _RozpisPrepinac({super.key, required this.builder})
```

Uloží builder a nepovinný klíč obalu.

**Vstupy, výsledek, účinky a meze:** Nevytváří samostatný notifier ani nečte preference.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-c952ad7d9c9bf365"></a>
### `_RozpisPrepinac.createState`

**ID:** `SYMBOL-c952ad7d9c9bf365` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3396`

```dart
State<_RozpisPrepinac> createState()
```

Vytvoří stav jedné životnosti karty.

**Vstupy, výsledek, účinky a meze:** Nový _RozpisPrepinacState s odloženou inicializací hodnoty při prvním použití.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-e3352715b9639a12"></a>
### `_RozpisPrepinacState`

**ID:** `SYMBOL-e3352715b9639a12` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3400`

```dart
class _RozpisPrepinacState
```

Uchovává rozbalení této karty nezávisle na pozdějších změnách globální volby.

**Vstupy, výsledek, účinky a meze:** Late bool se přečte ze sdílené hodnoty až při prvním použití, typicky build. State globální notifier neposlouchá. Přetrvání ve skutečném stromu závisí na Flutter životním cyklu a klíči; izolovaný nosič ověřuje zachování stejného State.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-034cd15259f5000b"></a>
### `_RozpisPrepinacState._prepnout`

**ID:** `SYMBOL-034cd15259f5000b` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3403`

```dart
void _prepnout()
```

Přepne rozbalení namontovaného stavu karty.

**Vstupy, výsledek, účinky a meze:** Pokud !mounted, nic. Jinak setState s negací booleanské hodnoty; bez persistence nebo výpočtu.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-26850e891867a8ce"></a>
### `_RozpisPrepinacState._prepnout.@setState:1`

**ID:** `SYMBOL-26850e891867a8ce` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3405`

```dart
()
```

Obrátí aktuální místní boolean.

**Vstupy, výsledek, účinky a meze:** Pouze _rozbaleno = !_rozbaleno, nadřazené setState požádá o překreslení; nezasahuje do notifikací nebo dávky.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.

<a id="symbol-9a8b29fb363f062f"></a>
### `_RozpisPrepinacState.build`

**ID:** `SYMBOL-9a8b29fb363f062f` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:3408`

```dart
Widget build(BuildContext context)
```

Předá místní hodnotu a přepínací callback vnějšímu builderu.

**Vstupy, výsledek, účinky a meze:** BuildContext, _rozbaleno a _prepnout; žádný další přepočet nebo načtení z úložiště.

**Souvislosti:** [Rozpis dávky](../../technika/rozpis-davky.md): Nastavení → notifier → místní store → počáteční hodnota stavu karty. Místní přepnutí neukládá default a nevytváří nový návrh dávky.
