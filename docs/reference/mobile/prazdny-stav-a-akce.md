# Prázdný stav obrazovky a volitelné akce

[Reference](../README.md) · [Technický výklad a šest callerů](../../technika/prazdny-stav-a-akce.md) · [Zásoby](zasoby-stranka.md) · [Seznam Deníku](denik-seznam.md)

`Day1EmptyState` poskytuje společnou prezentaci: ikonu, hlavní text, volitelné vysvětlení a až dvě tlačítka. Název Day1 neznamená automatické rozpoznání prvního dne. Widget nečte databázi, datum založení účtu, výsledky filtrování ani zdravotní data. Podmínku jeho vložení vlastní konkrétní obrazovka.

Všech pět jednotek je popsáno samostatně: třída, constructor, build, layout builder callback a soukromá metoda _column. Vlastních devět polí není dalších devět funkcí. Konkrétní příklady jsou **NOT_EXECUTED**; neproběhl widget test, render, měření rozměrů/kontrastu nebo ovládání na telefonu.

## Pole a parametry

| Pole | Typ | Povinnost / default | Účel |
|---|---|---|---|
| `icon` | `IconData` | `required` | Hlavní symbol, bez odvozování ze stavu dat. |
| `title` | `String` | `required` | Předaný hlavní text. |
| `body` | `String?` | `null` | Volitelný vysvětlující text; prázdný není null. |
| `primaryLabel` | `String?` | `null` | Popisek primárního tlačítka; sám nestačí k jeho zobrazení. |
| `onPrimary` | `VoidCallback?` | `null` | Akce primárního tlačítka, společný null guard s label. |
| `primaryIcon` | `IconData?` | `null` | Vlastní primární ikona; při viditelném tlačítku null znamená Icons.add. |
| `secondaryLabel` | `String?` | `null` | Popisek druhého tlačítka, nezávislý na primární akci. |
| `onSecondary` | `VoidCallback?` | `null` | Akce sekundárního tlačítka. |
| `secondaryIcon` | `IconData?` | `null` | Vlastní sekundární ikona; při viditelném tlačítku null znamená Icons.search. |

Constructor navíc přijímá zděděný `Key? key`, volitelně s defaultem `null`. Jde o identitu widgetu ve stromu. Vlastní callbacky mají slot `VoidCallback = void Function()`; komponenta nemá svůj asynchronní návrat akce, busy stav nebo čekání na její dokončení.

## Přehled karet

| Jednotka | Druh | Karta |
|---|---|---|
| `Day1EmptyState` | `class` | [Popis](#symbol-392801cfe1098473) |
| `Day1EmptyState.new` | `constructor` | [Popis](#symbol-66ad91dbdf39b5ca) |
| `Day1EmptyState.build` | `method` | [Popis](#symbol-21b268096ae38dcf) |
| `Day1EmptyState.build.@builder:1` | `callback` | [Popis](#symbol-fc3764622a61c7e3) |
| `Day1EmptyState._column` | `method` | [Popis](#symbol-9e7c594e97be9675) |

<a id="symbol-392801cfe1098473"></a>
## `Day1EmptyState`

**Umístění:** `mobile/lib/presentation/widgets/day1_empty_state.dart:12–102`.

```dart
class Day1EmptyState extends StatelessWidget {
```

**Účel:** Sjednocuje informativní prázdný stav s ikonou, textem a až dvěma volitelnými akcemi.

**Vstupy a typy:** Devět final polí a zděděný `Key? key`; skutečné typy, povinnost a defaulty uvádí tabulka. Není vstup dne, stáří účtu nebo počet DB řádků.

**Výstup:** `StatelessWidget` se samostatně popsaným constructorem, build, layout callbackem a soukromým _column.

**Postup a větve:** Skládá vzhled na základě předaných textů/akcí a layout constraints. Podmínku, zda jej vůbec použít, řeší caller. Označení Day1 je název komponenty, nikoli implementace detekce prvního dne.

**Volající a souvislosti:** Šest přímých míst: hledání potravin, zásoby, katalog jídel, pera, historie a rychlé přidání. Přesné odlišné podmínky jsou v technické tabulce.

**Vedlejší účinky:** Samotná deklarace nemá vedlejší účinek. Konstrukce konfigurace a pozdější sestavení podstromu mají samostatné karty; žádná vlastní datová či léčebná akce se deklarací nespouští.

**Čas a souběh:** Bez vlastního času, předplatného, databáze, perzistence, busy flagu nebo await. Opakované akce a jejich dokončení řeší volající; layout callback není dokončení doménové operace.

**Chyby a meze:** Žádný vlastní datový fallback, chybové DTO nebo try/catch. Komponenta neověřuje správnost předaných tvrzení o datech ani skutečné dokončení akce.

**Vlastní navazující karty:** [`Day1EmptyState.new`](#symbol-66ad91dbdf39b5ca), [`Day1EmptyState.build`](#symbol-21b268096ae38dcf), [`Day1EmptyState.build.@builder:1`](#symbol-fc3764622a61c7e3), [`Day1EmptyState._column`](#symbol-9e7c594e97be9675).

**Příklad / kontrola — NOT_EXECUTED:** Hypotetické vložení widgetu do obrazovky s neprázdnou databází je možné: samotná třída databázi ani první den nekontroluje.

<a id="symbol-66ad91dbdf39b5ca"></a>
## `Day1EmptyState.new`

**Umístění:** `mobile/lib/presentation/widgets/day1_empty_state.dart:13–24`.

```dart
const Day1EmptyState({
    super.key,
    required this.icon,
    required this.title,
    this.body,
    this.primaryLabel,
    this.onPrimary,
    this.primaryIcon,
    this.secondaryLabel,
    this.onSecondary,
    this.secondaryIcon,
  });
```

Úplný typový kontrakt (u constructoru rozpis field/super formálů; u callbacku očekávaný API slot):

```dart
const Day1EmptyState({
  Key? key,
  required IconData icon,
  required String title,
  String? body,
  String? primaryLabel,
  VoidCallback? onPrimary,
  IconData? primaryIcon,
  String? secondaryLabel,
  VoidCallback? onSecondary,
  IconData? secondaryIcon,
});
```

**Účel:** Vytvoří konfiguraci textů, ikon a akcí bez spuštění akcí.

**Vstupy a typy:** Povinné named `IconData icon`, `String title`; dalších sedm vlastních nullable named polí má null default. Zděděný named `Key? key` je také volitelný s null.

**Výstup:** Const-konstruovatelný `Day1EmptyState` s přímo přiřazenými final poli.

**Postup a větve:** Field/super formály beze změny přiřadí argumenty. Nenutí label a callback současně a nedoplňuje výchozí button ikony; jejich fallback nastane až v _column, pokud se tlačítko zobrazí.

**Volající a souvislosti:** Přímé konstrukce v šesti UI místech; vytváření widgetu samo nezjišťuje DB ani aktuální den.

**Vedlejší účinky:** Přiřazení hodnot novému widgetu a předání key předkovi. Constructor nebuduje potomky, nevyvolává callback a neprovádí I/O.

**Čas a souběh:** Bez vlastního času, předplatného, databáze, perzistence, busy flagu nebo await. Opakované akce a jejich dokončení řeší volající; layout callback není dokončení doménové operace.

**Chyby a meze:** Prázdné řetězce se neodmítají a nullable kombinace se nevalidují. Chybějící povinný argument není vlastní větev s null návratem.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické předání jen icon/title ponechá všech sedm vlastních volitelných polí null; ikony tlačítek se nepřiřazují v constructoru.

<a id="symbol-21b268096ae38dcf"></a>
## `Day1EmptyState.build`

**Umístění:** `mobile/lib/presentation/widgets/day1_empty_state.dart:39–58`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Připraví vzhled z aktuálního Theme a deleguje layout rozhodnutí.

**Vstupy a typy:** Povinný `BuildContext context` a vlastní neměnná konfigurace.

**Výstup:** `Widget`: LayoutBuilder s jedním kontextově typovaným builder callbackem.

**Postup a větve:** Získá Theme.of(context) a muted z colorScheme.onSurface.withValues(alpha:0.6). Vrátí LayoutBuilder, jehož callback zachytí theme/muted a vytvoří obsah přes _column. Vlastní build nevybírá databázovou nebo první-den větev.

**Volající a souvislosti:** Flutter sestavení vloženého Day1EmptyState. Výsledek se může změnit s novou konfigurací nebo Theme; neprobíhá zde vlastní sledování dat.

**Vedlejší účinky:** Čtení Theme z contextu a vytvoření LayoutBuilder konfigurace. Nespouští tap akce, navigaci nebo načítání dat.

**Čas a souběh:** Bez vlastního času, předplatného, databáze, perzistence, busy flagu nebo await. Opakované akce a jejich dokončení řeší volající; layout callback není dokončení doménové operace.

**Chyby a meze:** Nemá vlastní catch, loading nebo error stav. Barevná role je prezentační a neprokazuje kontrast, dostupnost dat nebo klinický stav.

**Vlastní navazující karty:** [`Day1EmptyState.build.@builder:1`](#symbol-fc3764622a61c7e3).

**Příklad / kontrola — NOT_EXECUTED:** Syntetický nový theme context se při build použije pro vzhled; zbarvení ani text neprokazují čerstvost nebo chybění zdravotních dat.

<a id="symbol-fc3764622a61c7e3"></a>
## `Day1EmptyState.build.@builder:1`

**Umístění:** `mobile/lib/presentation/widgets/day1_empty_state.dart:47–56`.

```dart
(context, constraints) {
```

Úplný typový kontrakt (u constructoru rozpis field/super formálů; u callbacku očekávaný API slot):

```dart
Widget Function(BuildContext context, BoxConstraints constraints)
```

**Účel:** Volí scroll obal podle dostupné maximální výšky.

**Vstupy a typy:** Očekávaný `LayoutWidgetBuilder`: `BuildContext context`, `BoxConstraints constraints`. Callback vlastní context v těle nečte; theme/muted zachytil okolní build.

**Výstup:** `Widget`: Center s Padding obsahem, případně s vloženým SingleChildScrollView.

**Postup a větve:** Vytvoří Padding s horizontal 32 / vertical 24 a _column(theme,muted). Při přesné rovnosti constraints.maxHeight==double.infinity vrátí Center(child:content). V ostatních případech Center(child:SingleChildScrollView(child:content)). Nejde o obecný test všech možných layout hodnot.

**Volající a souvislosti:** LayoutBuilder vrácený Day1EmptyState.build; standardní framework rozhoduje, kdy callback při layoutu vyvolá.

**Vedlejší účinky:** Vytvoření Padding a podstromu přes _column, výběr scroll obalu. Nevyvolává dodané akční callbacky ani neukládá doménová data.

**Čas a souběh:** Bez vlastního času, předplatného, databáze, perzistence, busy flagu nebo await. Opakované akce a jejich dokončení řeší volající; layout callback není dokončení doménové operace.

**Chyby a meze:** Rozhodnutí cílí také na použití v neomezené výšce seznamu. Není zkouškou fyzického layoutu, garancí nepřetečení libovolného textu nebo univerzální opravou všech constraints.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické maxHeight=double.infinity zvolí Center bez scrollu; maxHeight=480 zvolí Center se SingleChildScrollView. Layout nebyl vykreslen.

<a id="symbol-9e7c594e97be9675"></a>
## `Day1EmptyState._column`

**Umístění:** `mobile/lib/presentation/widgets/day1_empty_state.dart:60–101`.

```dart
Widget _column(ThemeData theme, Color muted) {
```

**Účel:** Sestaví ikonu, text a nezávisle podmíněné akce.

**Vstupy a typy:** Povinné poziční `ThemeData theme`, `Color muted` a vlastní pole instance. V běžné cestě je dodává build přes layout callback.

**Výstup:** `Widget`: Column s mainAxisSize.min a dětmi v uvedeném pořadí.

**Postup a větve:** Vloží ikonu 56 s muted.withValues(alpha:0.5), mezeru 16 a centrovaný title s titleMedium?.copyWith(w600). Nenulový body vloží s mezerou 8 a bodyMedium?.copyWith(color:muted). Primární tlačítko vznikne jen při primaryLabel!=null a onPrimary!=null: mezera 20, FilledButton.icon s klíčem day1_empty_primary, ikonou primaryIcon nebo Icons.add velikosti 18 a přímým callbackem. Sekundární testuje svůj label+callback nezávisle: mezera 8, OutlinedButton.icon s klíčem day1_empty_secondary a ikonou secondaryIcon nebo Icons.search velikosti 18.

**Volající a souvislosti:** Pouze vlastní layout callback. Akce samotné patří předaným callerům, žádná navigace, formulář nebo dávkový výpočet není v _column implementovaný.

**Vedlejší účinky:** Vytvoření ikon, textů a případných tlačítek s předanými callbacky. Jejich předání slotu není samo kliknutí, dokončení navigace nebo uložení záznamu.

**Čas a souběh:** Bez vlastního času, předplatného, databáze, perzistence, busy flagu nebo await. Opakované akce a jejich dokončení řeší volající; layout callback není dokončení doménové operace.

**Chyby a meze:** Null pár znamená nepřítomné tlačítko, nikoli zde vykreslené disabled/busy. Prázdný nenulový label tlačítko neskryje. Sekundární akce může existovat bez primární. Title/body nemají vlastní maxLines/ellipsis; fyzické chování závisí na constraints, textu a tématu. Vlastní callback catch ani await nejsou.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické primaryLabel=null a úplný secondary pár zobrazí pouze sekundární tlačítko. Prázdný nenulový label s callbackem není skrytá akce.
