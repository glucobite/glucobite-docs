# Detail výskytu jídla s CGM a IOB — 45 zdrojových jednotek

[Reference](../README.md) · [Technický tok](../../technika/detail-jidla-repository-tok.md) · [Běžný detail výskytu](../../uzivatel/vyskyt-jidla.md)

Tato reference popisuje celý starší `meal_detail_page.dart`: 8 tříd, 7 konstruktorů, 11 metod, 1 lokální funkci a 18 anonymních callbacků, dohromady 45 zachovaných identit. Každá má níže vlastní prototyp, vysvětlení a zdrojový rozsah. Callbackové prototypy výslovně doplňují odvozené typy z místního Flutter/fl_chart API; doslovná zdrojová signatura zůstává zachovaná v pracovních metadatech.

## Vstup a dosažitelnost

`MealDetailPage` vyžaduje jeden `MealEventRow`. Route `/meal-detail` jej očekává v `state.extra`; chybějící nebo jiný typ vrátí `RecordHistoryPage`. Route je registrovaná ve větvi Deníku, ale aktuální proklik z řádku historie otevírá přes `Navigator.push` bohatší `MealOccurrencePage`. Ve čteném kódu nebyl nalezen aktivní caller route `/meal-detail`; registrace sama není důkaz běžné dosažitelnosti.

## Načtení a časová okna

Při `initState` se jednou uloží `_future = _load()`. Načtení získá CGM od 60 minut před jídlem do 300 minut po něm. Dávky pro výpočet IOB načte od `windowStart - IobCalculator.oknoMin` do konce okna, zatímco markery odfiltruje inkluzivně jen do viditelného okna a seřadí podle času. IOB vzorkuje od −60 do +300 minut včetně po 5 minutách. Jde o místní vstupní a zobrazovací tok, nikoli o doporučení dávky nebo potvrzení klinické platnosti.

## Zobrazení

Hlavička ukazuje uložený snapshot názvu, `portionValue`, `portionUnit` a místní datum/čas. Neprovádí nový dotaz na živiny katalogu. Sekce dávek rozlišuje více než 5 minut před jídlem, interval −5 až +5 minut a čas po jídle; typ `rapid`/`long` lokalizuje, jiný řetězec zobrazí přímo. Nulový počet dávek má vlastní prázdný stav.

Graf převádí CGM na minuty od jídla, řadí body a dynamicky nastaví levou osu. IOB přemapuje na společné plátno s minimálním pravým rozsahem 1 U. Pokud CGM chybí a všechny IOB body jsou přesně nula, zobrazí prázdný stav. Jinak vytvoří čáry, pásma, popisky a markery; interaktivní dotyk grafu je vypnutý. Pevné prahy 3,9 a 10,0 jsou zde prezentační konstanty, nikoli uživatelská léčebná hranice potvrzená tímto auditem.

## Chyby, účinky a souběh

DAO chyby se propíšou do `FutureBuilder` a zobrazí lokalizovanou chybu. Načtení je sekvenční: nejprve CGM, poté dávky, pak synchronní filtr, sort a výpočet. Zdroj nezapisuje DB, nevolá síť, nenaviguje ani nemanipuluje fotografiemi. Neobsahuje kontrolu `mounted`, protože po dokončení nenastavuje stav; dokončený `Future` pouze sleduje `FutureBuilder`.

## Syntetické příklady — NEPROVEDENO

- Událost ve 12:00 by vytvořila viditelné okno 11:00–17:00 a 73 IOB bodů po pěti minutách. Tento příklad nebyl spuštěn.
- Dávka v 10:00 může vstoupit do IOB výpočtu podle `oknoMin`, ale nebude markerem viditelného okna. Tento příklad nebyl spuštěn.
- Prázdné CGM a samé nulové IOB by vybraly prázdný stav. Flutter render nebyl proveden.

`NOT_EXECUTED`: aplikace, widgety, DAO, DB, síť, fotografie, skutečný katalog ani pacientská data nebyly spuštěny.

## Jak tento starší detail číst

Jde o evidovanou obrazovku se zdrojovou cestou `/meal-detail`, nikoli o slib, že dnešní položka Deníku otevře právě tento widget. Pro běžné otevření výskytu se řiďte [příručkou výskytu jídla](../../uzivatel/vyskyt-jidla.md); používá novější obrazovku a její vlastní rozsah. Tento starší detail vyžaduje již připravený výskyt v `extra`. Nesprávný nebo chybějící objekt zobrazí stránku historie.

Když tento widget skutečně vznikne, nejprve uvidíte načítání. Po úspěchu zkontrolujte jméno, množství, jednotku a čas v hlavičce. Dávky patří pouze do stejného časového okna; označení „při jídle“ není potvrzení ručního přiřazení ani pokyn k aplikaci inzulinu. Značka průtoku pera a dlouhý inzulin mohou být v seznamu i svislých markerech, ale do IOB se v použitém kalkulátoru nezapočtou. Řádek dávky má jednu desetinu U, malý popisek markeru celé U.

Vodorovná osa ukazuje minuty/hodiny od jídla, levá CGM v mmol/l, pravá odhad IOB v U. Prázdný graf znamená, že není CGM a všechny IOB body jsou přesně nulové; i tehdy může sekce dávek obsahovat záznam. Dotykové zkoumání grafu je vypnuté. Barvy pásem používají pevné prezentační hranice, jejich klinickou vhodnost tento zdroj neověřuje.

Chyba načtení nahradí obsah chybovým textem. Uvnitř stránky není tlačítko opakování ani automatický odběr nových dat. Nová instance State znovu načítá; pouhé překreslení či změna IOB parametrů tento Future nepřepočítá. Návrat a další navigaci poskytuje nadřazená aplikace; tato stránka nemá vlastní ukládací krok. Při hypotetickém znovupoužití stejného State s jiným `meal` se mohou nová hlavička a stará data lišit, protože zdroj nemá `didUpdateWidget`. Není doloženo, že běžný aktivní průchod takový případ vyvolává.

Čas dávky se nejprve zkrátí na celé minuty směrem k nule. Proto odstup −5 min 59 s spadne do „při jídle“, zatímco −6 min do „před“. Toto je formátovací pravidlo UI, nikoli léčebná mez.

## Individuální reference pod zachovanými ID

<a id="symbol-6493c1e08fd841db"></a>

### SYMBOL-6493c1e08fd841db — MealDetailPage

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 13:32, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class MealDetailPage extends StatefulWidget
```

**Účel:** Starší stránka detailu výskytu.

**Vstupy a zachycené hodnoty:** MealEventRow meal; volitelný Key.

**Výstup:** StatefulWidget.

**Postup a větve:** Registrovaná route meal-detail; běžné novější callery otevírají MealOccurrencePage.

**Účinky:** Deklarace nic nenačítá.

**Chyby a meze:** Zdrojový komentář o Deníku není důkaz aktivní navigace.

**Skuteční volající:** Builder registrované route /meal-detail; běžné ověřené vstupy jdou do MealOccurrencePage.

**Čas a souběh:** Widget drží vstup do vytvoření State; neznamená aktivní navigační vstup.

Vlastní pole a konstanty, doplňkové deklarace:

| Pole | Typ / počáteční stav | Význam a čtení/zápis |
|---|---|---|
| `meal` (ř. 28) | `MealEventRow`; required constructor meal, bez defaultu | Snímek výskytu, zdroj eventTime a hlavičky; State nemá didUpdateWidget pro reload při změně této reference. constructor zapisuje, State._load/build čtou |

<a id="symbol-d51bb38538fb6a6a"></a>

### SYMBOL-d51bb38538fb6a6a — MealDetailPage.new

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 26:26, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `constructor`. Nové spuštění: **NEPROVEDENO**.

```dart
const MealDetailPage({super.key, required this.meal})
```

**Účel:** Zachytí vstupní výskyt.

**Vstupy a zachycené hodnoty:** Key? key a povinný MealEventRow meal.

**Výstup:** MealDetailPage.

**Postup a větve:** Synchronní const konstrukce, bez IO.

**Účinky:** Uloží referenci na výskyt a volitelný Key.

**Chyby a meze:** Nevyhledává výskyt podle ID.

**Skuteční volající:** Builder /meal-detail v app_router při extra is MealEventRow.

**Čas a souběh:** Synchronní konstrukce widgetu.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `key` | `Key?` | Nepovinný Flutter key předaný superclass; není doménové ID výskytu. |
| `meal` | `MealEventRow` | Povinný nenulový snímek výskytu, zejména eventTime/název/porce; constructor neprovádí DAO lookup. |

<a id="symbol-b784bcb5f16334a5"></a>

### SYMBOL-b784bcb5f16334a5 — MealDetailPage.createState

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 30:31, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
State<MealDetailPage> createState()
```

**Účel:** Vytvoří stav.

**Vstupy a zachycené hodnoty:** Bez parametrů.

**Výstup:** State\<MealDetailPage>.

**Postup a větve:** Synchronně nový _MealDetailPageState.

**Účinky:** Vrátí nový State; DB se načítá až jeho initState.

**Chyby a meze:** Nespouští _load přímo.

**Skuteční volající:** Flutter při vytvoření StatefulElement pro MealDetailPage.

**Čas a souběh:** Synchronně před initState.

<a id="symbol-305e859e76b339c4"></a>

### SYMBOL-305e859e76b339c4 — _MealContext

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 34:44, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class _MealContext
```

**Účel:** Datový kontext detailu.

**Vstupy a zachycené hodnoty:** cgm, dosesInWindow, iobSpots.

**Výstup:** Nositel tří seznamů.

**Postup a větve:** Bez IO či výpočtu při deklaraci.

**Účinky:** Žádné I/O ani kopírování seznamů.

**Chyby a meze:** Final reference nejsou hluboce neměnné seznamy.

**Skuteční volající:** _load vytváří kontext; FutureBuilder jeho seznamy používá.

**Čas a souběh:** Deklarace datového nositele nemá vlastní plánování.

Vlastní pole a konstanty, doplňkové deklarace:

| Pole | Typ / počáteční stav | Význam a čtení/zápis |
|---|---|---|
| `cgm` (ř. 36) | `List<GlucoseReadingRow>`; required, empty platné | Jednorázově načtené CGM řádky pro graf; final reference bez deep copy. constructor zapisuje, builder/chart čtou |
| `dosesInWindow` (ř. 37) | `List<InsulinDoseRow>`; required, empty platné | Inkluzivně vybrané a časově vzestupně řazené dávky pro seznam/markery; prime/long zůstávají. constructor zapisuje, builder čte |
| `iobSpots` (ř. 38) | `List<FlSpot>`; required, empty constructor připouští | Body x v minutách, y v U; _load vytváří 73 zaokrouhlených hodnot. constructor zapisuje, builder/chart čtou |

<a id="symbol-abe7120ad74cf96f"></a>

### SYMBOL-abe7120ad74cf96f — _MealContext.new

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 39:43, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `constructor`. Nové spuštění: **NEPROVEDENO**.

```dart
const _MealContext({ required this.cgm, required this.dosesInWindow, required this.iobSpots})
```

**Účel:** Zachytí načtené seznamy.

**Vstupy a zachycené hodnoty:** Povinné seznamy typu List\<GlucoseReadingRow>, List\<InsulinDoseRow>, List\<FlSpot>.

**Výstup:** _MealContext.

**Postup a větve:** Synchronní const konstruktor bez kopírování.

**Účinky:** Uloží tři reference, nepřipravuje hluboce immutable data.

**Chyby a meze:** Nevaliduje obsahy ani pořadí.

**Skuteční volající:** _MealDetailPageState._load v return po výpočtu.

**Čas a souběh:** Synchronně po dokončeném načtení/vzorkování.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `cgm` | `List<GlucoseReadingRow>` | Povinný seznam načtených CGM, může být prázdný; předá se bez kopie. |
| `dosesInWindow` | `List<InsulinDoseRow>` | Povinný časově vybraný seznam pro UI/markery; může zahrnovat prime a long. |
| `iobSpots` | `List<FlSpot>` | Povinný seznam bodů (minuty od jídla, IOB v U); v _load vznikne 73 bodů, samotný constructor to nekontroluje. |

<a id="symbol-7008a03b47a89a00"></a>

### SYMBOL-7008a03b47a89a00 — _MealDetailPageState

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 46:185, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class _MealDetailPageState extends State<MealDetailPage>
```

**Účel:** Stav jednorázového detailu.

**Vstupy a zachycené hodnoty:** widget.meal, late Future<_MealContext>, konstanty 60/300/5.

**Výstup:** Flutter State.

**Postup a větve:** initState jednou vytvoří Future; build ho používá.

**Účinky:** Stav drží Future, sám neregistruje odběratele ani timer.

**Chyby a meze:** Chybí didUpdateWidget, retry, stream DB a odběr změny IOB parametrů.

**Skuteční volající:** MealDetailPage.createState a Flutter lifecycle.

**Čas a souběh:** Životní cyklus State; jediné _future není automaticky invalidované při DB/param změně.

Vlastní pole a konstanty, doplňkové deklarace:

| Pole | Typ / počáteční stav | Význam a čtení/zápis |
|---|---|---|
| `_beforeMin` (ř. 48) | `int`; static const 60 | Viditelné minuty před časem jídla; nastavuje start CGM, dávkového UI a osy. _load/build čtou |
| `_afterMin` (ř. 49) | `int`; static const 300 | Viditelné minuty po čase jídla; konec CGM/dávek a osy, není okno aktivního MealOccurrenceView. _load/build čtou |
| `_iobStepMin` (ř. 51) | `int`; static const 5 | Krok IOB smyčky v minutách; od −60 do 300 včetně dává 73 bodů. _load čte |
| `_future` (ř. 53) | `Future<_MealContext>`; late, bez initializeru | Mutable cache jedné načítací operace; při stavbě se používá stejný Future, žádný retry nebo live stream. initState zapisuje jednou, build čte |

<a id="symbol-c63f0c0a1d83d1d8"></a>

### SYMBOL-c63f0c0a1d83d1d8 — _MealDetailPageState.initState

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 55:59, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
void initState()
```

**Účel:** Spustí jednorázové načtení.

**Vstupy a zachycené hodnoty:** Bez argumentů, widget.meal.

**Výstup:** void.

**Postup a větve:** Nejdřív super.initState, pak _future=_load.

**Účinky:** Zahájí místní DAO čtení a nastaví _future.

**Chyby a meze:** Bez await v lifecycle, chyby jsou ve Future.

**Skuteční volající:** Flutter zavolá initState při připojení nového State.

**Čas a souběh:** Synchronně super.initState, pak spustí _load bez await a uloží Future.

<a id="symbol-c456ee4e4bf7d95b"></a>

### SYMBOL-c456ee4e4bf7d95b — _MealDetailPageState._load

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 61:109, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Future<_MealContext> _load()
```

**Účel:** Načte CGM/dávky a sestaví IOB body.

**Vstupy a zachycené hodnoty:** Bez parametrů; widget.meal.eventTime určuje referenční čas, GetIt dodá GlucoseReadingDao a InsulinDoseDao. Viditelné okno je −60 až +300 minut. Lookback bere IobCalculator.oknoMin (nejméně 300 minut), calculateIob používá implicitní aktivní parametry nebo fallback.

**Výstup:** Future<_MealContext>.

**Postup a větve:** Po await CGM načte dávky od windowStart−oknoMin do windowEnd; obě DAO vyřazují deleted a mají inkluzivní hranice. Lokálně filtruje viditelné dávky a řadí je vzestupně. Smyčka od −60 do 300 po 5 volá calculateIob 73krát. Callee vyřadí prime, nonrapid a budoucí dávky a zaokrouhlí každé IOB na 1 desetinu U. V seznamu i markerech prime/long zůstávají.

**Účinky:** Čte dvě DAO; alokuje nové seznamy a kontext, žádný zápis ani stavový setState.

**Chyby a meze:** DAO vyloučí deleted; seznam/markery ponechají prime i long, IOB je vylučuje v callee; bez zápisu a snapshot transakce. Chyby GetIt, DAO nebo výpočtu se propagují do vráceného Future; prázdný seznam není chybou.

**Skuteční volající:** Pouze _MealDetailPageState.initState (při tomto zdrojovém stavu).

**Čas a souběh:** Await CGM, čtení oknoMin, await dávky; potom synchronní filtr/sort a 73 IOB vzorků.

<a id="symbol-13d837ecf4f2315c"></a>

### SYMBOL-13d837ecf4f2315c — _MealDetailPageState._load.@where:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 89:91, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
bool Function(InsulinDoseRow d)
```

**Účel:** Vybere viditelné dávky.

**Vstupy a zachycené hodnoty:** InsulinDoseRow d; zachytí windowStart/windowEnd.

**Výstup:** bool.

**Postup a větve:** Lazy Iterable.where, vykoná toList; timestamp >= start a <= end.

**Účinky:** Vrací bool; sám nic nečte z DB ani nevytváří graf.

**Chyby a meze:** Hranice inkluzivní; nekontroluje typ ani isPrime.

**Skuteční volající:** Iterable.where v _load, vynucené následným toList.

**Čas a souběh:** Predikát synchronně při materializaci každé dávky, krátké && vyhodnocení.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `d` | `InsulinDoseRow` | Posuzovaná dávka; true právě při timestamp >= windowStart a <= windowEnd. |

<a id="symbol-e8730a4a02f2e56b"></a>

### SYMBOL-e8730a4a02f2e56b — _MealDetailPageState._load.@sort:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 94:94, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
int Function(InsulinDoseRow a, InsulinDoseRow b)
```

**Účel:** Porovná časové pořadí dvou dávek.

**Vstupy a zachycené hodnoty:** InsulinDoseRow a, b.

**Výstup:** int comparator.

**Postup a větve:** List.sort na novém dosesInWindow; timestamp.compareTo vzestupně.

**Účinky:** Vrací int; seznam mění volající sort, ne comparator.

**Chyby a meze:** Shodné timestamp pořadí není zaručeno stabilitou.

**Skuteční volající:** List.sort na dosesInWindow v _load.

**Čas a souběh:** Synchronně opakovaná porovnání během třídění.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `a` | `InsulinDoseRow` | Levá porovnávaná dávka; compareTo čte timestamp. |
| `b` | `InsulinDoseRow` | Pravá porovnávaná dávka; shoda časů vrátí 0 bez stabilního sekundárního klíče. |

<a id="symbol-b838b1c00b418d14"></a>

### SYMBOL-b838b1c00b418d14 — _MealDetailPageState.build

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 111:184, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví stránku.

**Vstupy a zachycené hodnoty:** BuildContext context, _future, widget.meal.

**Výstup:** Widget Scaffold.

**Postup a větve:** Získá l10n a FutureBuilder; build sám neprovádí nový dotaz.

**Účinky:** Vytvoří Scaffold/FutureBuilder a předá již existující Future.

**Chyby a meze:** Překreslení nepřepočítá již uložené IOB.

**Skuteční volající:** Flutter vyvolá build na _MealDetailPageState.

**Čas a souběh:** Synchronně při přestavbě widgetu; _load se znovu nespouští.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `context` | `BuildContext` | Flutter context tohoto widgetu; slouží pro AppLocalizations.of(context)!. |

<a id="symbol-25804816ce332eb5"></a>

### SYMBOL-25804816ce332eb5 — _MealDetailPageState.build.@builder:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 124:181, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget Function(BuildContext context, AsyncSnapshot<_MealContext> snap)
```

**Účel:** Zobrazí stav Future.

**Vstupy a zachycené hodnoty:** BuildContext context a AsyncSnapshot<_MealContext> snap předává FutureBuilder. Closure zachytí l10n a lokální meal z konkrétního State.build; konstanty okna čte ze State. _future není čtený uvnitř této closure, je předaný vně jako FutureBuilder.future.

**Výstup:** Widget spinner/chyba/detail.

**Postup a větve:** Pořadí connectionState!=done, hasError, data!; header+dávky+graf.

**Účinky:** Alokuje spinner/chybu nebo obsah; žádné nové načtení či zápisy.

**Chyby a meze:** Žádné retry; při hypotetické výměně widget.meal se cached Future neobnoví.

**Skuteční volající:** FutureBuilder<_MealContext>.builder; lexikálně uvnitř State.build.

**Čas a souběh:** Flutter při přestavbách se snapshotem; callback nečeká na DAO sám.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `context` | `BuildContext` | Context dodaný FutureBuilderem; tělo jej přímo nevyužívá, protože l10n zachytilo z vnějšího build. |
| `snap` | `AsyncSnapshot<_MealContext>` | Stav Future: non-done spinner, pak hasError, jinak data!. Nejde o live DAO stream. |

<a id="symbol-4c78676fa699068d"></a>

### SYMBOL-4c78676fa699068d — _MealHeader

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 187:235, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class _MealHeader extends StatelessWidget
```

**Účel:** Hlavička výskytu.

**Vstupy a zachycené hodnoty:** MealEventRow meal.

**Výstup:** StatelessWidget.

**Postup a větve:** Pouze prezentace snímku.

**Účinky:** Žádný DB dotaz ani zápis.

**Chyby a meze:** Není katalogový editor.

**Skuteční volající:** FutureBuilder úspěšný obsah vytváří _MealHeader.

**Čas a souběh:** Stateless deklarace bez načítání.

Vlastní pole a konstanty, doplňkové deklarace:

| Pole | Typ / počáteční stav | Význam a čtení/zápis |
|---|---|---|
| `meal` (ř. 190) | `MealEventRow`; required, bez defaultu | Hlavička prezentuje mealNameSnapshot, portionValue/unit a místní eventTime. constructor zapisuje, build čte |

<a id="symbol-e19b3ba0e0ebb8e0"></a>

### SYMBOL-e19b3ba0e0ebb8e0 — _MealHeader.new

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 189:189, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `constructor`. Nové spuštění: **NEPROVEDENO**.

```dart
const _MealHeader({required this.meal})
```

**Účel:** Uloží výskyt hlavičky.

**Vstupy a zachycené hodnoty:** Povinný MealEventRow meal.

**Výstup:** _MealHeader.

**Postup a větve:** Synchronně při konstrukci.

**Účinky:** Jen uloží referenci na výskyt.

**Chyby a meze:** Nekopíruje ani nečte DB.

**Skuteční volající:** FutureBuilder builder v úspěšné větvi.

**Čas a souběh:** Synchronně konstrukce se snapshotem meal.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `meal` | `MealEventRow` | Povinný výskyt pro zobrazení snapshot názvu, porce, jednotky a eventTime. |

<a id="symbol-8822aa73c2e3ac3f"></a>

### SYMBOL-8822aa73c2e3ac3f — _MealHeader.build

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 192:234, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí hlavičku.

**Vstupy a zachycené hodnoty:** BuildContext a meal.

**Výstup:** Widget.

**Postup a větve:** Jméno, raw porce/jednotka, datum a HH:mm; UTC čas převede toLocal. V současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) porci zobrazí přes `desetinnaCarkaVTextuUi`, mimo en s čárkou; context tím nově čte lokalizaci.

**Účinky:** Formátuje názvy, porci a místní čas; bez IO.

**Chyby a meze:** Bez validace či nutričního výpočtu.

**Skuteční volající:** Flutter build pro _MealHeader.

**Čas a souběh:** Synchronně při přestavbě.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `context` | `BuildContext` | Flutter BuildContext tohoto widgetu; tělo jej přímo nečte, protože formátuje předané meal a statické styly. |

<a id="symbol-d43d5f554d4798a3"></a>

### SYMBOL-d43d5f554d4798a3 — _DosesSection

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 237:328, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class _DosesSection extends StatelessWidget
```

**Účel:** Sekce časově vybraných dávek.

**Vstupy a zachycené hodnoty:** List\<InsulinDoseRow> doses a DateTime mealTime.

**Výstup:** StatelessWidget.

**Postup a větve:** Pouze prezentuje předaný seznam.

**Účinky:** Nezjišťuje vazby server/mealId.

**Chyby a meze:** Neprokazuje skutečnou vazbu dávky k tomuto jídlu.

**Skuteční volající:** FutureBuilder úspěšná větev vytváří _DosesSection.

**Čas a souběh:** Stateless prezentační kontext.

Vlastní pole a konstanty, doplňkové deklarace:

| Pole | Typ / počáteční stav | Význam a čtení/zápis |
|---|---|---|
| `doses` (ř. 240) | `List<InsulinDoseRow>`; required, empty platné | Každá předaná dávka se zobrazí; prázdno má vlastní text. constructor zapisuje, build/_doseRow čtou |
| `mealTime` (ř. 241) | `DateTime`; required, bez defaultu | Referenční čas pro inMinutes odstup dávky, nikoli pro databázové přiřazení. constructor zapisuje, _doseRow čte |

<a id="symbol-ed8052f7bc190109"></a>

### SYMBOL-ed8052f7bc190109 — _DosesSection.new

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 239:239, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `constructor`. Nové spuštění: **NEPROVEDENO**.

```dart
const _DosesSection({required this.doses, required this.mealTime})
```

**Účel:** Uloží seznam a referenční čas.

**Vstupy a zachycené hodnoty:** Povinné doses a mealTime.

**Výstup:** _DosesSection.

**Postup a větve:** Synchronně předá reference.

**Účinky:** Uloží seznam/čas bez filtru.

**Chyby a meze:** Neprovádí filtr dávky.

**Skuteční volající:** FutureBuilder builder v úspěšné větvi.

**Čas a souběh:** Synchronně konstrukce ze seznamu a času.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `doses` | `List<InsulinDoseRow>` | Povinný seznam; při empty text, jinak každá dávka v dodaném pořadí. |
| `mealTime` | `DateTime` | Povinný čas výskytu pro relativní odstup; žádné hledání skutečné dávkové vazby. |

<a id="symbol-8d6c00b50185b7aa"></a>

### SYMBOL-8d6c00b50185b7aa — _DosesSection.build

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 243:275, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí sekci dávek.

**Vstupy a zachycené hodnoty:** BuildContext; doses a mealTime.

**Výstup:** Widget.

**Postup a větve:** Prázdný seznam zvláštní text, jinak nadpis a každá _doseRow.

**Účinky:** Vytvoří prázdný stav nebo řádky všech předaných dávek.

**Chyby a meze:** Neodstraňuje prime ani bazální dávky.

**Skuteční volající:** Flutter build pro _DosesSection.

**Čas a souběh:** Synchronně při přestavbě; spread spotřebuje Iterable.map.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `context` | `BuildContext` | Flutter context tohoto widgetu; slouží pro AppLocalizations.of(context)!. |

<a id="symbol-1b61dc05eac6c227"></a>

### SYMBOL-1b61dc05eac6c227 — _DosesSection.build.@map:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 272:272, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget Function(InsulinDoseRow d)
```

**Účel:** Vytvoří jeden řádek dávky.

**Vstupy a zachycené hodnoty:** InsulinDoseRow d; zachytí context, this a l10n.

**Výstup:** Widget.

**Postup a větve:** Iterable.map materializované spreadem do children.

**Účinky:** Vrací Widget z _doseRow, žádný stream nebo SQL.

**Chyby a meze:** Bez změny či třídění dávky.

**Skuteční volající:** Iterable.map v _DosesSection.build, materializované spread children.

**Čas a souběh:** Synchronně pro každou dávku při sestavení children.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `d` | `InsulinDoseRow` | Aktuální předaná dávka; _doseRow dostane stejný objekt. |

<a id="symbol-78a51a9b1a0be61e"></a>

### SYMBOL-78a51a9b1a0be61e — _DosesSection._doseRow

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 277:327, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget _doseRow(BuildContext context, InsulinDoseRow d, AppLocalizations l10n)
```

**Účel:** Formátuje dávku a relativní čas.

**Vstupy a zachycené hodnoty:** InsulinDoseRow d, AppLocalizations l10n a mealTime.

**Výstup:** Widget.

**Postup a větve:** Časový rozdíl nejprve zkrátí Duration.inMinutes směrem k nule: <−5 je pre-bolus, −5…+5 při jídle, ostatní po jídle. Jen přesný rapid/long lokalizuje, ostatní typy ukáže raw; isPrime připojí text. Amount má 1 desetinu U, UTC čas převede na místní HH:mm.

**Účinky:** Formátuje dávku, typ, prime a čas; nemění množství ani záznam.

**Chyby a meze:** Přesné popisky rapid/long, ostatní raw; prime viditelný, nejde o doporučení bolusu.

**Skuteční volající:** _DosesSection.build mapovací callback.

**Čas a souběh:** Synchronně při tvorbě jednoho řádku.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `d` | `InsulinDoseRow` | Dávka s amount, timestamp, insulinType a isPrime; typ neovlivňuje zařazení do seznamu. |
| `l10n` | `AppLocalizations` | Nenulová lokalizace předaná nadřazeným build; formátuje časový odstup, rapid/long a prime. |

<a id="symbol-7dab697e01a4328a"></a>

### SYMBOL-7dab697e01a4328a — _ChartLegend

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 330:348, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class _ChartLegend extends StatelessWidget
```

**Účel:** Legenda křivek.

**Vstupy a zachycené hodnoty:** Bez vlastních polí.

**Výstup:** StatelessWidget.

**Postup a větve:** Jen prezentační legenda.

**Účinky:** Bez výpočtu CGM/IOB.

**Chyby a meze:** Nevypočítává žádná data.

**Skuteční volající:** FutureBuilder úspěšný obsah vytváří _ChartLegend.

**Čas a souběh:** Stateless deklarace.

<a id="symbol-b550f2d7c3c90193"></a>

### SYMBOL-b550f2d7c3c90193 — _ChartLegend.new

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 332:332, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `constructor`. Nové spuštění: **NEPROVEDENO**.

```dart
const _ChartLegend()
```

**Účel:** Konstruuje legendu.

**Vstupy a zachycené hodnoty:** Bez argumentů.

**Výstup:** _ChartLegend.

**Postup a větve:** Const konstrukce.

**Účinky:** Žádné IO.

**Chyby a meze:** Bez IO.

**Skuteční volající:** FutureBuilder úspěšná větev.

**Čas a souběh:** Synchronní const konstrukce.

<a id="symbol-1cf7bd37ae41204d"></a>

### SYMBOL-1cf7bd37ae41204d — _ChartLegend.build

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 334:347, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí tři položky legendy.

**Vstupy a zachycené hodnoty:** BuildContext context, l10n.

**Výstup:** Widget.

**Postup a větve:** CGM (mmol/L), IOB (U), lokalizovaný text dávky.

**Účinky:** Vytvoří tři značky legendy a lokalizovaný popisek dávky.

**Chyby a meze:** Samotná legenda nedokládá hodnoty ani přesnost.

**Skuteční volající:** Flutter build pro _ChartLegend.

**Čas a souběh:** Synchronně při přestavbě.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `context` | `BuildContext` | Flutter context tohoto widgetu; slouží pro AppLocalizations.of(context)!. |

<a id="symbol-8c356981fab0a8df"></a>

### SYMBOL-8c356981fab0a8df — _LegendDot

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 350:373, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class _LegendDot extends StatelessWidget
```

**Účel:** Jedna barevná značka.

**Vstupy a zachycené hodnoty:** Color color, String label.

**Výstup:** StatelessWidget.

**Postup a větve:** Geometrie a text.

**Účinky:** Žádný grafový výpočet.

**Chyby a meze:** Bez vlivu na křivku.

**Skuteční volající:** _ChartLegend.build vytváří tři _LegendDot.

**Čas a souběh:** Stateless deklarace.

Vlastní pole a konstanty, doplňkové deklarace:

| Pole | Typ / počáteční stav | Význam a čtení/zápis |
|---|---|---|
| `color` (ř. 352) | `Color`; required, bez defaultu | Barva zaobleného obdélníku legendy. constructor zapisuje, build čte |
| `label` (ř. 353) | `String`; required, bez defaultu | Text jedné položky legendy. constructor zapisuje, build čte |

<a id="symbol-840fbd981843ae38"></a>

### SYMBOL-840fbd981843ae38 — _LegendDot.new

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 351:351, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `constructor`. Nové spuštění: **NEPROVEDENO**.

```dart
const _LegendDot({required this.color, required this.label})
```

**Účel:** Uloží značku legendy.

**Vstupy a zachycené hodnoty:** Povinné color a label.

**Výstup:** _LegendDot.

**Postup a větve:** Synchronní const konstrukce.

**Účinky:** Uloží Color a String.

**Chyby a meze:** Nezjišťuje barvu z hodnot.

**Skuteční volající:** _ChartLegend.build (tři konstrukce).

**Čas a souběh:** Synchronní const/možná neconst konstrukce podle argumentu.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `color` | `Color` | Povinná barva značky; žádný odvozený glykemický stav. |
| `label` | `String` | Povinný text legendy; žádná doménová validace. |

<a id="symbol-363c5fa09eb89569"></a>

### SYMBOL-363c5fa09eb89569 — _LegendDot.build

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 354:372, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí značku legendy.

**Vstupy a zachycené hodnoty:** BuildContext context a uložená color/label.

**Výstup:** Widget.

**Postup a větve:** Vytvoří Row s barevným zaobleným obdélníkem šířky 12 a výšky 4, mezerou 6 a Text(label).

**Účinky:** Vytvoří zaoblený obdélník 12×4 a text; ne kruh ani měření.

**Chyby a meze:** Čistá prezentace.

**Skuteční volající:** Flutter build pro _LegendDot.

**Čas a souběh:** Synchronně při přestavbě.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `context` | `BuildContext` | Flutter context tohoto widgetu; tělo jej přímo nečte; používá předaná color a label. |

<a id="symbol-96d4afe30010ff77"></a>

### SYMBOL-96d4afe30010ff77 — _MealCgmIobChart

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 375:643, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class _MealCgmIobChart extends StatelessWidget
```

**Účel:** Graf CGM a IOB.

**Vstupy a zachycené hodnoty:** mealTime, cgm, iobSpots, doses, beforeMin, afterMin, pevné hranice 3,9/10.

**Výstup:** StatelessWidget.

**Postup a větve:** Na build mapuje souřadnice, měřítka a markery.

**Účinky:** Deklarace nepočítá IOB ani nečte DAO.

**Chyby a meze:** Rozsahy jsou prezentační, ne klinicky schválené individuální cíle.

**Skuteční volající:** FutureBuilder úspěšný obsah vytváří _MealCgmIobChart.

**Čas a souběh:** Stateless kontext z předaných seznamů.

Vlastní pole a konstanty, doplňkové deklarace:

| Pole | Typ / počáteční stav | Význam a čtení/zápis |
|---|---|---|
| `mealTime` (ř. 387) | `DateTime`; required, bez defaultu | Nulová časová souřadnice pro CGM a dávkové markery. constructor zapisuje, build/_buildMarkers čtou |
| `cgm` (ř. 388) | `List<GlucoseReadingRow>`; required, empty platné | Vstupní CGM, timestamp zkrátí na celé minuty od jídla a value ponechá beze změny. constructor zapisuje, build čte |
| `iobSpots` (ř. 389) | `List<FlSpot>`; required, empty platné | Již spočtené hodnoty U; graf je transformuje na společné plátno, nepočítá nový IOB. constructor zapisuje, build čte |
| `doses` (ř. 390) | `List<InsulinDoseRow>`; required, empty platné | Předané dávky pro svislé markery, po vlastním x guard; bez ověření skutečné vazby k jídlu. constructor zapisuje, _buildMarkers čte |
| `beforeMin` (ř. 391) | `int`; required, caller 60 | Délka osy před jídlem, bez vlastní kontroly kladnosti. constructor zapisuje, build/_buildMarkers čtou |
| `afterMin` (ř. 392) | `int`; required, caller 300 | Délka osy po jídle, bez vlastní kontroly kladnosti. constructor zapisuje, build/_buildMarkers čtou |
| `_targetLow` (ř. 395) | `double`; static const 3.9 | Pevná prezentační hranice pásem a stylu mřížky; není načteným osobním cílem. build čte |
| `_targetHigh` (ř. 396) | `double`; static const 10.0 | Pevná horní prezentační hranice; není odvozena ze zdravotního profilu. build čte |

<a id="symbol-3084dc2ff9362f29"></a>

### SYMBOL-3084dc2ff9362f29 — _MealCgmIobChart.new

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 378:385, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `constructor`. Nové spuštění: **NEPROVEDENO**.

```dart
const _MealCgmIobChart({ required this.mealTime, required this.cgm, required this.iobSpots, required this.doses, required this.beforeMin, required this.afterMin})
```

**Účel:** Uloží vstupy grafu.

**Vstupy a zachycené hodnoty:** Všech šest polí povinných, bez Key.

**Výstup:** _MealCgmIobChart.

**Postup a větve:** Synchronně bez deep copy.

**Účinky:** Uloží reference a rozměr časového okna.

**Chyby a meze:** Neověřuje konzistenci ani numerickou konečnost.

**Skuteční volající:** FutureBuilder builder v úspěšné větvi.

**Čas a souběh:** Synchronní konstrukce s šesti argumenty.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `mealTime` | `DateTime` | Povinný nulový bod časové osy. |
| `cgm` | `List<GlucoseReadingRow>` | Povinné CGM řádky; x je zkrácený inMinutes, y se převezme raw value. |
| `iobSpots` | `List<FlSpot>` | Povinné již spočtené body v U; chart pouze přepočítá souřadnici pro vykreslení. |
| `doses` | `List<InsulinDoseRow>` | Povinný seznam markerů, včetně prime/long; tento widget znovu hlídá x v okně. |
| `beforeMin` | `int` | Povinná délka okna před jídlem; caller předává 60, constructor ji sám nevaliduje. |
| `afterMin` | `int` | Povinná délka okna po jídle; caller předává 300, constructor ji sám nevaliduje. |

<a id="symbol-aaa1f2dfec3b1377"></a>

### SYMBOL-aaa1f2dfec3b1377 — _MealCgmIobChart.build

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 398:596, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví dvě osy a křivky.

**Vstupy a zachycené hodnoty:** BuildContext a všechna pole grafu.

**Výstup:** Widget nebo text noData.

**Postup a větve:** CGM x tvoří celé minuty od jídla a body seřadí. NoData platí jen při prázdném CGM a všech IOB y==0. Levá osa při datech: min=clamp(dMin−1,2,20), max=clamp(dMax+1,4,24), pak zahrne alespoň 3,4…10,5 a rozpětí 4; bez CGM 3…12. IOB maximum je fold od 0; iobMax=1 při max<1, jinak 1,2×max. Přemapuje IOB na levou osu, nastaví pásma 3,9/10, markery a dvě čáry, dotyk disabled. IOB čára je curved; CGM curved jen při více než 2 bodech a jediný bod má dot.

**Účinky:** Vytvoří lokální souřadnice, modely čar a anotací; bez dotazu nebo přepočtu IOB.

**Chyby a meze:** CGM data neclampuje, pouze odvozuje rozsah; dotyk vypnutý; IOB již vypočtené, barevná pásma mají pevné hranice.

**Skuteční volající:** Flutter build pro _MealCgmIobChart.

**Čas a souběh:** Synchronní mapování/třídění a tvorba LineChart; knihovna později požádá své callbacky.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `context` | `BuildContext` | Flutter context tohoto widgetu; slouží pro AppLocalizations.of(context)!. |

<a id="symbol-0d1b9b565fab8027"></a>

### SYMBOL-0d1b9b565fab8027 — _MealCgmIobChart.build.@sort:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 407:407, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
int Function(FlSpot a, FlSpot b)
```

**Účel:** Porovná pořadí dvou CGM bodů podle x.

**Vstupy a zachycené hodnoty:** FlSpot a, b.

**Výstup:** int.

**Postup a větve:** List.sort lokálního cgmSpots.

**Účinky:** Vrací int; mutaci nového seznamu provádí sort.

**Chyby a meze:** Nedotýká se DAO řádků, stejné x bez stabilního pořadí.

**Skuteční volající:** List.sort v _MealCgmIobChart.build.

**Čas a souběh:** Synchronně během třídění cgmSpots.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `a` | `FlSpot` | Levá CGM souřadnice pro porovnání x. |
| `b` | `FlSpot` | Pravá CGM souřadnice pro porovnání x. |

<a id="symbol-88f36f2afb16fc8c"></a>

### SYMBOL-88f36f2afb16fc8c — _MealCgmIobChart.build.@every:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 409:409, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
bool Function(FlSpot s)
```

**Účel:** Určí nulovost IOB série.

**Vstupy a zachycené hodnoty:** FlSpot s.

**Výstup:** bool s.y==0.

**Postup a větve:** Iterable.every, prázdný seznam true.

**Účinky:** Pouze bool test; nevytváří widget.

**Chyby a meze:** Žádná tolerance, nezahrnuje doses do noData podmínky.

**Skuteční volající:** Iterable.every v noData podmínce build, pouze když CGM prázdné.

**Čas a souběh:** Synchronně, zkratka při prvním y!=0; empty.every je true.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `s` | `FlSpot` | Jeden IOB bod; testuje přesnou rovnost y==0, ne malé epsilon. |

<a id="symbol-51b6908ade1c9d99"></a>

### SYMBOL-51b6908ade1c9d99 — _MealCgmIobChart.build.@map:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 421:421, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
double Function(FlSpot s)
```

**Účel:** Vyjme CGM y.

**Vstupy a zachycené hodnoty:** FlSpot s.

**Výstup:** double s.y.

**Postup a větve:** Lazy map; reduce ho prochází pro min a max.

**Účinky:** Pouze vyjme double y; nic nekonvertuje či nevykreslí.

**Chyby a meze:** Není konverze glykémie ani filtrování.

**Skuteční volající:** Iterable.map při tvorbě ys v build; reduce ho dvakrát prochází.

**Čas a souběh:** Lazy vyhodnocení při každém reduce, synchronně.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `s` | `FlSpot` | Jeden CGM bod; vrátí jeho y pro min/max, bez přepočtu jednotek. |

<a id="symbol-7287f95fba06cfe5"></a>

### SYMBOL-7287f95fba06cfe5 — _MealCgmIobChart.build.@reduce:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 422:422, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
double Function(double a, double b)
```

**Účel:** Minimum CGM.

**Vstupy a zachycené hodnoty:** double a, b.

**Výstup:** double a<b?a:b.

**Postup a větve:** Reduce jen pro neprázdné cgmSpots.

**Účinky:** Pouze porovnání dvojice double pro minimum.

**Chyby a meze:** Nevytváří zdravotní limit ani vedlejší účinek.

**Skuteční volající:** První ys.reduce v build při neprázdném CGM.

**Čas a souběh:** Synchronně po každém dalším prvku ys.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `a` | `double` | Průběžné minimum CGM y. |
| `b` | `double` | Další CGM y; při a<b vrací a, jinak b. |

<a id="symbol-85479153c079a8d3"></a>

### SYMBOL-85479153c079a8d3 — _MealCgmIobChart.build.@reduce:2

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 423:423, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
double Function(double a, double b)
```

**Účel:** Maximum CGM.

**Vstupy a zachycené hodnoty:** double a, b.

**Výstup:** double a>b?a:b.

**Postup a větve:** Druhý reduce nad mapovanými y.

**Účinky:** Pouze porovnání dvojice double pro maximum.

**Chyby a meze:** Nevytváří zdravotní limit ani vedlejší účinek.

**Skuteční volající:** Druhý ys.reduce v build při neprázdném CGM.

**Čas a souběh:** Synchronně znovu procházené ys.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `a` | `double` | Průběžné maximum CGM y. |
| `b` | `double` | Další CGM y; při a>b vrací a, jinak b. |

<a id="symbol-2c2f525bc8181c14"></a>

### SYMBOL-2c2f525bc8181c14 — _MealCgmIobChart.build.@fold:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 433:433, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
double Function(double m, FlSpot s)
```

**Účel:** Maximum IOB od nuly.

**Vstupy a zachycené hodnoty:** double m, FlSpot s.

**Výstup:** double s.y>m?s.y:m.

**Postup a větve:** Fold seed 0, záporné y nezvýší maximum.

**Účinky:** Pouze maximum od 0; žádný součet a žádný klinický IOB výpočet.

**Chyby a meze:** Nejde o součet IOB, žádná nová klinická metoda.

**Skuteční volající:** iobSpots.fold\<double>(0, ...) v build.

**Čas a souběh:** Synchronní fold se seed 0, funguje i pro prázdný seznam.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `m` | `double` | Dosavadní maximum se seed 0, nejde o součet. |
| `s` | `FlSpot` | Další IOB bod; přispěje jen je-li y>m. |

<a id="symbol-f62e970eb2a84570"></a>

### SYMBOL-f62e970eb2a84570 — _MealCgmIobChart.build.iobToLeft

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 438:439, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `function`. Nové spuštění: **NEPROVEDENO**.

```dart
double iobToLeft(double iob)
```

**Účel:** Přepočte U na levou osu.

**Vstupy a zachycené hodnoty:** double iob; zachytí cgmMin/cgmMax/iobMax.

**Výstup:** double cgmMin+(iob/iobMax)*(cgmMax-cgmMin).

**Postup a větve:** Synchronní affine vizuální transformace.

**Účinky:** Vrací číslo v levé prezentační souřadnici, bez alokace UI.

**Chyby a meze:** Není výpočet aktivního inzulinu; neclampuje iob.

**Skuteční volající:** Mapovací callback iobSpots.map v build.

**Čas a souběh:** Synchronně pro každý již spočtený IOB bod.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `iob` | `double` | Hodnota IOB v U pro affine přepočet na levou osu; nevypočítává se zde z inzulinových dávek. |

<a id="symbol-24f6d27161b24f71"></a>

### SYMBOL-24f6d27161b24f71 — _MealCgmIobChart.build.@map:2

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 441:441, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
FlSpot Function(FlSpot s)
```

**Účel:** Přepočte IOB bod.

**Vstupy a zachycené hodnoty:** FlSpot s; zachytí iobToLeft.

**Výstup:** Nový FlSpot(s.x,iobToLeft(s.y)).

**Postup a větve:** Map materializovaný toList.

**Účinky:** Alokuje FlSpot se stejným x, původní seznam zachová.

**Chyby a meze:** Původní iobSpots nemění.

**Skuteční volající:** Iterable.map iobSpots v build, vynucené toList.

**Čas a souběh:** Synchronně při převodu všech bodů.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `s` | `FlSpot` | Původní IOB bod; x zachová, y převede iobToLeft do levého měřítka. |

<a id="symbol-8a972e3879548df2"></a>

### SYMBOL-8a972e3879548df2 — _MealCgmIobChart.build.@getDrawingVerticalLine:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 456:460, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
FlLine Function(double v)
```

**Účel:** Styl svislé mřížky.

**Vstupy a zachycené hodnoty:** double v se ignoruje.

**Výstup:** FlLine.

**Postup a větve:** Framework později volá callback pro čáry mřížky.

**Účinky:** Vrací jeden FlLine model, sám čáru nekreslí.

**Chyby a meze:** Šedý styl z tématu (`context.gb.border` s alpha 0.6), nevykresluje okamžitě.

**Skuteční volající:** fl_chart FlGridData.getDrawingVerticalLine; build pouze registruje callback.

**Čas a souběh:** Pozdější synchronní žádost kreslicí knihovny o styl.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `v` | `double` | Knihovnou zvolená svislá mřížková souřadnice; v těle ignorovaná. |

<a id="symbol-b45a8764657d4964"></a>

### SYMBOL-b45a8764657d4964 — _MealCgmIobChart.build.@getDrawingHorizontalLine:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 463:479, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
FlLine Function(double v)
```

**Účel:** Styl vodorovné mřížky.

**Vstupy a zachycené hodnoty:** double v; zachytí pevné _targetLow/_targetHigh.

**Výstup:** FlLine.

**Postup a větve:** Při abs odchylce < 0,01 od 3,9/10 barevná silnější čára, jinak šedá.

**Účinky:** Vrací FlLine model; nezaručí zavolání na každém fixním targetu.

**Chyby a meze:** Interval 2 nezaručuje, že knihovna zavolá přesně 3,9.

**Skuteční volající:** fl_chart FlGridData.getDrawingHorizontalLine; lexikálně build.

**Čas a souběh:** Při žádosti knihovny o styl konkrétní mřížkové souřadnice.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `v` | `double` | Knihovnou zvolená vodorovná souřadnice; barevná větev jen při abs(v-target)<0,01. |

<a id="symbol-37272e2a72479974"></a>

### SYMBOL-37272e2a72479974 — _MealCgmIobChart.build.@getTitlesWidget:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 489:500, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget Function(double value, TitleMeta _)
```

**Účel:** Popisek levé osy.

**Vstupy a zachycené hodnoty:** double value, TitleMeta _ ignorováno; cgmMin/max.

**Výstup:** Widget Text nebo SizedBox.shrink.

**Postup a větve:** Jen vnitřní celočíselné hodnoty; ne min/max.

**Účinky:** Text nebo SizedBox.shrink; žádná změna měření.

**Chyby a meze:** Neprovádí nové CGM čtení.

**Skuteční volající:** fl_chart levé SideTitles.getTitlesWidget; lexikálně build.

**Čas a souběh:** Synchronně při tvorbě titulku vyžádaného knihovnou.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `value` | `double` | Souřadnice y vlevo; jen vnitřní celočíselné hodnoty ukáže jako text. |
| `_` | `TitleMeta` | Ignorovaná metadata fl_chart; název _ v doslovném zdroji. |

<a id="symbol-feb97a4a658250de"></a>

### SYMBOL-feb97a4a658250de — _MealCgmIobChart.build.@getTitlesWidget:2

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 509:518, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget Function(double value, TitleMeta _)
```

**Účel:** Popisek pravé osy.

**Vstupy a zachycené hodnoty:** double value, TitleMeta _; cgmMin/max/iobMax.

**Výstup:** Widget.

**Postup a větve:** Vnitřní hodnotu převede inverzí a zobrazí 1 desetinu U.

**Účinky:** Zpětná affine transformace a Text/SizedBox, nikoli výpočet IOB.

**Chyby a meze:** Popisek není samostatný IOB výpočet ani jednotka mmol/L.

**Skuteční volající:** fl_chart pravé SideTitles.getTitlesWidget; lexikálně build.

**Čas a souběh:** Synchronně při tvorbě pravého titulku.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `value` | `double` | Souřadnice společné levé škály, nikoli přímo U; převádí se zpět na U. |
| `_` | `TitleMeta` | Ignorovaná metadata fl_chart. |

<a id="symbol-90b26b31d4ce922f"></a>

### SYMBOL-90b26b31d4ce922f — _MealCgmIobChart.build.@getTitlesWidget:3

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 528:542, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
Widget Function(double value, TitleMeta _)
```

**Účel:** Popisek časové osy.

**Vstupy a zachycené hodnoty:** double value, TitleMeta _; l10n.

**Výstup:** Widget.

**Postup a větve:** value.round, násobky 60; nula jídlo, ostatní ±h; padding 4.

**Účinky:** Text/Padding či prázdný widget; původní timestamp nepřepisuje.

**Chyby a meze:** Zaokrouhluje požadavek knihovny, ne čas původních dávek.

**Skuteční volající:** fl_chart dolní SideTitles.getTitlesWidget; lexikálně build.

**Čas a souběh:** Synchronně pro knihovnou vyžádané x.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `value` | `double` | Časová souřadnice v minutách; nejprve round a pak násobek 60 pro hodinový label. |
| `_` | `TitleMeta` | Ignorovaná metadata fl_chart. |

<a id="symbol-1cb302437688ea7b"></a>

### SYMBOL-1cb302437688ea7b — _MealCgmIobChart._buildMarkers

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 598:642, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
List<VerticalLine> _buildMarkers(BuildContext context, AppLocalizations l10n)
```

**Účel:** Sestaví svislé markery.

**Vstupy a zachycené hodnoty:** AppLocalizations l10n a doses/mealTime/beforeMin/afterMin.

**Výstup:** List\<VerticalLine>.

**Postup a větve:** Vždy marker jídla x=0; dávky x inMinutes, inkluzivní časové okno, každá přerušovaná svislá značka.

**Účinky:** Alokuje VerticalLine a jeho labelResolver, žádné podání či přiřazení dávky.

**Chyby a meze:** Obsahuje i prime/long; není vazba mealId ani editace.

**Skuteční volající:** _MealCgmIobChart.build při konstrukci ExtraLinesData.

**Čas a souběh:** Synchronně sestaví seznam a closures; samotný text řeší později knihovna.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `l10n` | `AppLocalizations` | Lokalizace textu jídla pro marker x=0, zachytí se do jeho resolveru. |

<a id="symbol-845b12126d05443d"></a>

### SYMBOL-845b12126d05443d — _MealCgmIobChart._buildMarkers.@labelResolver:1

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 614:614, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
String Function(VerticalLine _)
```

**Účel:** Text markeru jídla.

**Vstupy a zachycené hodnoty:** VerticalLine _ ignorovaný; zachytí l10n.

**Výstup:** String mealDetailMealMarker.

**Postup a větve:** Callback knihovny při popisku.

**Účinky:** Vrací String z l10n, žádné UI objekty ani IO.

**Chyby a meze:** Nevytváří nový marker ani IO.

**Skuteční volající:** fl_chart VerticalLineLabel.labelResolver pro marker jídla.

**Čas a souběh:** Synchronně při požadavku knihovny na label.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `_` | `VerticalLine` | Ignorovaný marker od knihovny, text bere pouze zachycené l10n. |

<a id="symbol-c1d6c93c8fa74fec"></a>

### SYMBOL-c1d6c93c8fa74fec — _MealCgmIobChart._buildMarkers.@labelResolver:2

Zdroj: `mobile/lib/presentation/pages/meal_detail/meal_detail_page.dart`, rozsah 636:636, SHA-256 `41ecd2245f74dc7b7b2a962424cb0b01c0548e05b32f1d5fc5aed8d4670468ca`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
String Function(VerticalLine _)
```

**Účel:** Text markeru dávky.

**Vstupy a zachycené hodnoty:** VerticalLine _ ignorovaný; zachytí d z konkrétní iterace.

**Výstup:** String amount.toStringAsFixed(0)+'U'.

**Postup a větve:** Callback později vrací text zaokrouhlený na celé U.

**Účinky:** Vrací zaokrouhlený String; původní amount zůstane stejný.

**Chyby a meze:** Liší se od řádku s 1 desetinou; nemění uloženou dávku.

**Skuteční volající:** fl_chart VerticalLineLabel.labelResolver pro konkrétní dávku.

**Čas a souběh:** Pozdější synchronní vyhodnocení closure s d z dané iterace.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `_` | `VerticalLine` | Ignorovaný marker od knihovny, text bere amount zachycené dávky d. |

Související [technický tok](../../technika/detail-jidla-repository-tok.md) a [katalogové repository](katalog-jidel-repository.md).

