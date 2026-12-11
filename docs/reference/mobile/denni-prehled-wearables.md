# Reference zobrazení denních hodnot wearables

[Reference](../README.md) · [Pravidla zobrazení](../../technika/mobilni-denni-prehled.md) · [Návod](../../uzivatel/prehled-zdravi.md)

Celý modul má 53 karet. 48 kontrol spouští původní view-model, helpery a stav načítání s explicitními náhradami okolí. Vykreslovací metody jsou popsány staticky a nemají Flutter průchod. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/presentation/widgets/wearable_daily_section.dart`

<a id="symbol-723f96bcc74c72a8"></a>
### `WearableRowState`

**ID:** `SYMBOL-723f96bcc74c72a8` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:39`

```dart
enum WearableRowState
```

Dvě varianty řádku: naměřená hodnota a pro daný den neměřeno.

**Vstupy, výsledek, účinky a meze:** Stav nevyjadřuje síťovou chybu ani čerstvost; ty řeší načítací obal a datum. Přítomná nula patří mezi measured.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-0c416b643fb316e7"></a>
### `WearableDailyRow`

**ID:** `SYMBOL-0c416b643fb316e7` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:48`

```dart
class WearableDailyRow
```

Hotový popis jednoho řádku pro seznam i detail: metrika, název, stav, číslo, zdroj a poznámka.

**Vstupy, výsledek, účinky a meze:** Final pole nejsou validátorem vztahů. Přímý konstruktor dovolí measured bez valueText, který běžné vykreslení dereferencuje; fromResponse vytváří konzistentní řádky.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-732fc0e89518679d"></a>
### `WearableDailyRow.new`

**ID:** `SYMBOL-732fc0e89518679d` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:50`

```dart
const WearableDailyRow({
    required this.metricKey,
    required this.label,
    required this.state,
    this.valueText,
    this.source,
    this.sourceLabel,
    this.note,
    this.noteIsWarning = false,
  })
```

Uloží povinný klíč, název a stav a nepovinné texty, zdroj a poznámku.

**Vstupy, výsledek, účinky a meze:** noteIsWarning má výchozí false. Neukládá data na server ani nepočítá hodnotu; nepovinné valueText/source se automaticky neodvozují ze stavu.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-8bd89855f0e217a8"></a>
### `WearableDailyRow.isMeasured`

**ID:** `SYMBOL-8bd89855f0e217a8` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:80`

```dart
bool get isMeasured
```

Vrací rovnost state s WearableRowState.measured.

**Vstupy, výsledek, účinky a meze:** Nezkoumá valueText, nulu ani zdroj. Používají jej detekce neprázdného přehledu a klikatelnost řádku.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-e50740617681c7b6"></a>
### `WearableDailyGroup`

**ID:** `SYMBOL-e50740617681c7b6` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:83`

```dart
class WearableDailyGroup
```

Seskupuje připravené řádky jedné oblasti katalogu.

**Vstupy, výsledek, účinky a meze:** Vlastní finální referenci na seznam; převodník skupiny skládá v pořadí enumu. Sám seznam nekopíruje ani neodstraňuje prázdno.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-97c64ac714a3ea95"></a>
### `WearableDailyGroup.new`

**ID:** `SYMBOL-97c64ac714a3ea95` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:85`

```dart
const WearableDailyGroup({required this.group, required this.rows})
```

Přijme skupinu a seznam řádků beze změny.

**Vstupy, výsledek, účinky a meze:** Volá jej fromResponse pouze pro neprázdné skupiny. Veřejný konstruktor sám tento invariant nevynucuje.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-314df01591ab58c7"></a>
### `WearableDailyView`

**ID:** `SYMBOL-314df01591ab58c7` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:91`

```dart
class WearableDailyView
```

Datový popis jediného zobrazovaného dne s uspořádanými skupinami a patičkou chybějících metrik.

**Vstupy, výsledek, účinky a meze:** Nevlastní síť ani stav zařízení. hasAnyData znamená existenci alespoň jednoho measured řádku, nikoli data v libovolném starším dni.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-21d1c55eae3ebafd"></a>
### `WearableDailyView.new`

**ID:** `SYMBOL-21d1c55eae3ebafd` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:93`

```dart
const WearableDailyView({
    required this.date,
    required this.groups,
    required this.notMeasuredLabels,
    required this.hasAnyData,
  })
```

Přímo uloží datum, skupiny, názvy patičky a příznak dat.

**Vstupy, výsledek, účinky a meze:** Nepočítá hasAnyData ani nekontroluje jeho soulad se skupinami. Standardní cesta používá továrnu fromResponse.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-1433df2729808b05"></a>
### `WearableDailyView.fromResponse`

**ID:** `SYMBOL-1433df2729808b05` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:113`

```dart
factory WearableDailyView.fromResponse(WearableDailyResponse response)
```

Z posledního dne odpovědi připraví řádky známých metrik, neznámé hodnoty a seznam missing.

**Vstupy, výsledek, účinky a meze:** Bez posledního dne vrátí prázdné skupiny. Známá přítomná hodnota vítězí před missing, jinak missing vede do patičky a klíč v sources k řádku neměřeno. Není návrat ke staršímu dni. SpO₂ počet se spojí jen při shodném source; ostatní počty zůstávají zvlášť. Neznámé metriky patří do Pohybu pod surovým klíčem. Souvislosti a jednotlivé větve uvádí modulová kapitola.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-ff2880012806f24e"></a>
### `WearableDailyView.fromResponse.add`

**ID:** `SYMBOL-ff2880012806f24e` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:148`

```dart
void add(WearableGroup group, WearableDailyRow row)
```

Vnitřní pomocník zařadí připravený řádek do seznamu konkrétní skupiny.

**Vstupy, výsledek, účinky a meze:** Zakládá seznam při prvním řádku přes putIfAbsent a zachovává pořadí přidávání. Volá se pro měřené, neměřené i neznámé metriky.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-e6089bbf2481bfe1"></a>
### `WearableDailyView.fromResponse.add.@putIfAbsent:1`

**ID:** `SYMBOL-e6089bbf2481bfe1` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:149`

```dart
()
```

Vytvoří prázdný upravitelný seznam pro dosud nezastoupenou skupinu.

**Vstupy, výsledek, účinky a meze:** Callback běží jen při nepřítomném klíči; další řádky využijí stejnou referenci.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-70289f83b9c6be4f"></a>
### `WearableDailyView.fromResponse.@any:1`

**ID:** `SYMBOL-70289f83b9c6be4f` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:218`

```dart
(g)
```

Prochází skupiny kvůli zjištění alespoň jedné naměřené hodnoty.

**Vstupy, výsledek, účinky a meze:** Vrátí výsledek vnitřního any a ukončí hledání při první úspěšné skupině. Prázdné nebo výhradně neměřené skupiny nestačí.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-672e21b2d17459df"></a>
### `WearableDailyView.fromResponse.@any:1.@any:1`

**ID:** `SYMBOL-672e21b2d17459df` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:218`

```dart
(r)
```

Ptá se řádku na isMeasured pro odvození hasAnyData.

**Vstupy, výsledek, účinky a meze:** Hodnotu neporovnává s nulou. Nula proto stačí k neprázdnému přehledu, ale neměřený řádek nikoli.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-cf2fc7919bea5905"></a>
### `WearableDailyView._labelsFor`

**ID:** `SYMBOL-cf2fc7919bea5905` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:222`

```dart
static List<String> _labelsFor(Set<String> keys)
```

Převede množinu missing na názvy metrik v pořadí katalogu a doplní neznámé klíče na konec.

**Vstupy, výsledek, účinky a meze:** Neznámé ponechá v pořadí iterace vstupní množiny. Nekontroluje, zda současně existuje naměřená hodnota; protichůdná odpověď může vytvořit číslo i patičku pro stejnou metriku.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-5afb8edcb475570f"></a>
### `_spo2Note`

**ID:** `SYMBOL-5afb8edcb475570f` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:235`

```dart
String _spo2Note(WearableValue avg, WearableValue? count)
```

Připraví doprovodný text průměru SpO₂.

**Vstupy, výsledek, účinky a meze:** Při předaném count použije jeho katalogový formát, včetně nuly či záporného syntetického vstupu. Bez count má Oura zvláštní pevný český text, ostatní zdroje obecné přiznání neznámého počtu. Shodu zdroje hlídá volající, tato funkce ji nekontroluje. Text o měření Oury není odborným důkazem.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-43dd864a8debd640"></a>
### `WearableDailyList`

**ID:** `SYMBOL-43dd864a8debd640` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:251`

```dart
class WearableDailyList
```

Bezstavové vykreslení odpovědi jako prázdného stavu nebo skupin denních metrik.

**Vstupy, výsledek, účinky a meze:** Síť nenačítá. showConnectInvite ovlivňuje pouze pozvánku v prázdném stavu; nefiltruje řádky ani patičku podle záměru zdrojů.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-8c4c6b0046d77a07"></a>
### `WearableDailyList.new`

**ID:** `SYMBOL-8c4c6b0046d77a07` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:254`

```dart
const WearableDailyList({
    super.key,
    required this.response,
    this.showConnectInvite = true,
  })
```

Přijme odpověď a volitelně showConnectInvite, výchozí true.

**Vstupy, výsledek, účinky a meze:** Použití samotného widgetu bez obalu tedy pozvánku nevypíná podle uložených voleb. Key slouží Flutter identitě.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-d2e9decdf454b9ff"></a>
### `WearableDailyList.build`

**ID:** `SYMBOL-d2e9decdf454b9ff` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:270`

```dart
Widget build(BuildContext context)
```

Vytvoří view-model a rozhodne mezi kartou „Zatím žádná data z náramků“ a seznamem skupin.

**Vstupy, výsledek, účinky a meze:** Při !hasAnyData nezobrazí ani datum, ani připravené neměřené řádky; může ukázat pozvánku a patičku missing. Při datech vykreslí záhlaví, skupiny s oddělovači a patičku. Layout je posouzen staticky; testy spouštějí view-model, nikoli Flutter render.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-8bbb0479433ad7fe"></a>
### `_DayHeader`

**ID:** `SYMBOL-8bbb0479433ad7fe` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:331`

```dart
class _DayHeader
```

Záhlaví s kalendářním datem právě vybraného dne.

**Vstupy, výsledek, účinky a meze:** Neukazuje čas stažení ani stáří síťové odpovědi. Volá ho neprázdná větev seznamu.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-7449b76fa36445fe"></a>
### `_DayHeader.new`

**ID:** `SYMBOL-7449b76fa36445fe` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:332`

```dart
const _DayHeader({required this.date})
```

Uloží nullable datum vybraného dne.

**Vstupy, výsledek, účinky a meze:** Null je přípustné a helper jej převede na lokalizovaný neznámý den.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-5672628fff49d98c"></a>
### `_DayHeader.build`

**ID:** `SYMBOL-5672628fff49d98c` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:336`

```dart
Widget build(BuildContext context)
```

Vykreslí ikonu kalendáře a lokalizovanou větu Hodnoty za s výsledkem formatWearableDayLabel.

**Vstupy, výsledek, účinky a meze:** Pracuje s lokalizací v kontextu a pevnými styly; neobnovuje data ani nepočítá klinickou čerstvost.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-0cd1f62c11cdddff"></a>
### `formatWearableDayLabel`

**ID:** `SYMBOL-0cd1f62c11cdddff` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:357`

```dart
String formatWearableDayLabel(
  AppLocalizations l10n,
  DateTime? date, {
  DateTime? now,
})
```

Pojmenuje datum jako dnes, včera nebo číselný den a měsíc.

**Vstupy, výsledek, účinky a meze:** Null vrací lokalizované neznámé datum. Pro rozdíl použije UTC půlnoci vytvořené z kalendářních polí; nepřevádí vstupní okamžik do zóny účtu. Now lze dodat, jinak čte hodiny telefonu. Starší i budoucí den mají pevný formát d. m. bez roku; tento formát není lokalizován.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-03a62aa712826fb6"></a>
### `_MetricRow`

**ID:** `SYMBOL-03a62aa712826fb6` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:379`

```dart
class _MetricRow
```

Řádek propojující název a případnou poznámku s hodnotou a odznakem původu.

**Vstupy, výsledek, účinky a meze:** Jen měřený řádek reaguje na klepnutí a otevře detail. Nepřebírá přímo serverový sourceLabel; row již obsahuje označení z lokálního katalogu.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-61842f75e636b3a0"></a>
### `_MetricRow.new`

**ID:** `SYMBOL-61842f75e636b3a0` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:380`

```dart
const _MetricRow({required this.row, required this.response})
```

Přijme připravený řádek a celou odpověď pro následný detail.

**Vstupy, výsledek, účinky a meze:** Odpověď je potřebná pro aggregation a sources; bez nového dotazu sdílí stejné načtené okno.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-79959972a5b42fef"></a>
### `_MetricRow.build`

**ID:** `SYMBOL-79959972a5b42fef` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:385`

```dart
Widget build(BuildContext context)
```

Vykreslí měřenou hodnotu nebo lokalizované neměřeno, případně odznak a poznámku.

**Vstupy, výsledek, účinky a meze:** Measured používá valueText! a povolí onTap, jinak je klepnutí null. Varovná poznámka má barvu `gb.warn`; absence poznámky nic nevkládá. Neukazuje samostatné varování stáří hodnoty.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-f27b41adef7d713c"></a>
### `_MetricRow.build.@callback:1`

**ID:** `SYMBOL-f27b41adef7d713c` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:391`

```dart
()
```

Po klepnutí na měřený řádek zavolá _showDetail se současným kontextem.

**Vstupy, výsledek, účinky a meze:** Neměřená větev tento callback nemá. Nemění hodnotu ani neodesílá požadavek.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-19ad2973bc255539"></a>
### `_MetricRow._showDetail`

**ID:** `SYMBOL-19ad2973bc255539` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:454`

```dart
void _showDetail(BuildContext context)
```

Otevře spodní modální panel pro vybranou metriku.

**Vstupy, výsledek, účinky a meze:** Předá řádek a původní odpověď do _MetricDetailSheet, použije barvu povrchu a horní zaoblení. Návrat panelu se nezpracovává, žádný zápis se neprovádí.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="ui-fcb44daff47864ed"></a>

**Místo otevření (spodní panel)** `UI-fcb44daff47864ed` · `showModalBottomSheet` · `mobile/lib/presentation/widgets/wearable_daily_section.dart:455`: klepnutí na řádek změřené metriky otevře spodní panel s detailem metriky ze stejné denní odpovědi. Panel je jen pro čtení, nic nezapisuje a jeho návrat se nezpracovává.

<a id="symbol-b678ad7877ec3d35"></a>
### `_MetricRow._showDetail.@builder:1`

**ID:** `SYMBOL-b678ad7877ec3d35` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:461`

```dart
(_)
```

Sestaví detailní panel se stejným row a response.

**Vstupy, výsledek, účinky a meze:** Ignoruje vlastní argument kontextu builderu; obsah zůstává ze snímku předaného při otevření.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-64a18865fc08bc47"></a>
### `_SourceBadge`

**ID:** `SYMBOL-64a18865fc08bc47` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:466`

```dart
class _SourceBadge
```

Malý vizuální odznak se jménem zdroje.

**Vstupy, výsledek, účinky a meze:** Není tlačítkem párování ani indikátorem aktuálního připojení; zobrazuje pouze předaný text.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-d1d82f11a91e30ac"></a>
### `_SourceBadge.new`

**ID:** `SYMBOL-d1d82f11a91e30ac` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:468`

```dart
const _SourceBadge({required this.label})
```

Uloží povinný label odznaku.

**Vstupy, výsledek, účinky a meze:** Neověřuje název a nepřekládá jej; běžný volající již použil WearableSourceIds.label.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-89a4e776c6f62075"></a>
### `_SourceBadge.build`

**ID:** `SYMBOL-89a4e776c6f62075` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:472`

```dart
Widget build(BuildContext context)
```

Vykreslí label na tlumeném podkladu s okrajem a zaoblením.

**Vstupy, výsledek, účinky a meze:** Bez síťových nebo úložných účinků. Neznámý zdroj může být zobrazen surovým ID.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-8c2a7400415dabad"></a>
### `_MetricDetailSheet`

**ID:** `SYMBOL-8c2a7400415dabad` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:489`

```dart
class _MetricDetailSheet
```

Detail hodnoty a jejího původu za celé načtené okno.

**Vstupy, výsledek, účinky a meze:** Skládá již připravený řádek s textovou aggregation a počty dnů sources; nemá vlastní načítání.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-c141ead3b43d74cd"></a>
### `_MetricDetailSheet.new`

**ID:** `SYMBOL-c141ead3b43d74cd` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:491`

```dart
const _MetricDetailSheet({required this.row, required this.response})
```

Přijme řádek a denní odpověď.

**Vstupy, výsledek, účinky a meze:** Neodvozuje období ani nekopíruje mapy. Veřejná konstrukce může předat i neměřený řádek, ačkoli běžné klepnutí je umožněno jen měřeným.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-c3c3fa28a6dbc871"></a>
### `_MetricDetailSheet.build`

**ID:** `SYMBOL-c3c3fa28a6dbc871` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:496`

```dart
Widget build(BuildContext context)
```

Vykreslí název, hodnotu, odznak, poznámku, nepovinný výklad agregace a rozpis zdrojů.

**Vstupy, výsledek, účinky a meze:** Aggregation se zobrazí při nenull hodnotě i jako prázdný text; rozpis jen při neprázdné mapě. Pořadí rozpisu zachovává mapu, počty nevaliduje. Trvale doplňuje vysvětlení nesčítání zdrojů. Počty v rozpisu jsou dny v okně, nikoli vzorky průměru SpO₂. SafeArea/Column bez vlastní rolovací vrstvy nebyla vizuálně prověřena.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-4443180a14b648b6"></a>
### `_MetricDetailSheet.build.@map:1`

**ID:** `SYMBOL-4443180a14b648b6` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:547`

```dart
(e)
```

Převede jednu položku mapy počtů přes _breakdownEntry.

**Vstupy, výsledek, účinky a meze:** Výsledky se spojují střední tečkou; neřadí se podle počtu ani priority.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-4c87822e79884192"></a>
### `_breakdownEntry`

**ID:** `SYMBOL-4c87822e79884192` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:573`

```dart
String _breakdownEntry(AppLocalizations l10n, MapEntry<String, int> entry)
```

Předá lokalizaci krátké jméno zdroje a celočíselný počet dnů.

**Vstupy, výsledek, účinky a meze:** WearableSourceIds.label ponechá neznámé ID. Pluralizaci zajišťuje lokalizace; helper sám neurčuje české tvary a nekontroluje záporné počty.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-aa2a87cf511c9754"></a>
### `_NotMeasuredFooter`

**ID:** `SYMBOL-aa2a87cf511c9754` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:582`

```dart
class _NotMeasuredFooter
```

Samostatná karta se seznamem chybějících metrik.

**Vstupy, výsledek, účinky a meze:** Seznam určuje serverové missing a katalogový převod. Text, že zařízení hodnoty neposílají, nelze chápat jako trvalý důkaz hardwarové nepodpory.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-e4d2f6dd4818c0dc"></a>
### `_NotMeasuredFooter.new`

**ID:** `SYMBOL-e4d2f6dd4818c0dc` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:585`

```dart
const _NotMeasuredFooter({required this.labels})
```

Uloží seznam již připravených názvů.

**Vstupy, výsledek, účinky a meze:** Neověřuje prázdnost ani vazbu k aktuálním řádkům; běžný seznam widget vytvoří pouze při neprázdném labels.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-9d247e502bcd5624"></a>
### `_NotMeasuredFooter.build`

**ID:** `SYMBOL-9d247e502bcd5624` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:589`

```dart
Widget build(BuildContext context)
```

Vykreslí nadpis Neměřeno a lokalizovanou větu s názvy oddělenými čárkou.

**Vstupy, výsledek, účinky a meze:** Patička nemá ovládání ani odkaz k nastavení a záměr zdrojů ji neskrývá.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-1977fb02ddfd2f2b"></a>
### `WearableDailySection`

**ID:** `SYMBOL-1977fb02ddfd2f2b` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:622`

```dart
class WearableDailySection
```

Stavový obal denního přehledu, který získává data z injektovaného klienta.

**Vstupy, výsledek, účinky a meze:** Vlastní parametr days, standardně 14. Sdílenou síťovou cache vlastní klient, reakci na záměry WearableIntentCache; obal sám nevybírá serverový zdroj.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-e0ce3f31f6f1a7c4"></a>
### `WearableDailySection.new`

**ID:** `SYMBOL-e0ce3f31f6f1a7c4` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:625`

```dart
const WearableDailySection({super.key, this.days = 14})
```

Přijme Flutter key a days s výchozí hodnotou 14.

**Vstupy, výsledek, účinky a meze:** Rozsah nevaliduje. Třída neimplementuje didUpdateWidget, takže samotná změna days nevyvolá nové načtení; další load čte současný widget.days.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-2792834d97664b4f"></a>
### `WearableDailySection.createState`

**ID:** `SYMBOL-2792834d97664b4f` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:629`

```dart
State<WearableDailySection> createState()
```

Vytvoří novou instanci WearableDailySectionState.

**Vstupy, výsledek, účinky a meze:** State začne bez odpovědi, s loading=true a failed=false; síť spustí až initState.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-1c426412e901253c"></a>
### `WearableDailySectionState`

**ID:** `SYMBOL-1c426412e901253c` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:633`

```dart
class WearableDailySectionState
```

Uchovává poslední odpověď a příznaky načítání a chyby, poslouchá změny záměrů.

**Vstupy, výsledek, účinky a meze:** Při obnově starou odpověď ponechává. Nemá čítač požadavků, rušení ani samostatnou ochranu generace účtu; mounted chrání zápis po odpojení widgetu, nikoli pořadí více odpovědí.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-f6797e242e649930"></a>
### `WearableDailySectionState._intents`

**ID:** `SYMBOL-f6797e242e649930` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:638`

```dart
WearableIntentCache get _intents
```

Vrací sdílený WearableIntentCache.instance.

**Vstupy, výsledek, účinky a meze:** Volající připojí listener, spustí reload a čte wantsAnyWearable pro pozvánku. Getter neprovádí síťový dotaz.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-3249a76c0df46811"></a>
### `WearableDailySectionState.initState`

**ID:** `SYMBOL-3249a76c0df46811` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:642`

```dart
void initState()
```

Po základní inicializaci přihlásí listener záměrů a spustí reload cache i load bez čekání.

**Vstupy, výsledek, účinky a meze:** Dva Future běží nezávisle. Load zachytává své chyby; tento obal nepřidává vlastní catch kolem reload. Životnost listeneru končí v dispose.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-8cb53bce31604d87"></a>
### `WearableDailySectionState.dispose`

**ID:** `SYMBOL-8cb53bce31604d87` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:650`

```dart
void dispose()
```

Odebere vlastní listener z cache záměrů a předá ukončení základnímu State.

**Vstupy, výsledek, účinky a meze:** Rozběhnutý síťový požadavek neruší a sdílenou cache nemaže. Dokončení load se po unmount nezapíše.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-db58dbc5efb1f17e"></a>
### `WearableDailySectionState._onIntentsChanged`

**ID:** `SYMBOL-db58dbc5efb1f17e` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:656`

```dart
void _onIntentsChanged()
```

Při změně cache požádá připojený widget o překreslení.

**Vstupy, výsledek, účinky a meze:** Nevynutí nové denní data; mění se pouze to, co build odvozuje ze záměrů. Po unmount nic nedělá.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-b1104b4ccdcf1eb5"></a>
### `WearableDailySectionState._onIntentsChanged.@setState:1`

**ID:** `SYMBOL-b1104b4ccdcf1eb5` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:657`

```dart
()
```

Prázdný callback označí stav pro nový build.

**Vstupy, výsledek, účinky a meze:** Žádné pole se přímo nemění; nový build přečte aktuální wantsAnyWearable ze sdílené cache.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-4d95a562776c7d05"></a>
### `WearableDailySectionState.load`

**ID:** `SYMBOL-4d95a562776c7d05` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:660`

```dart
Future<void> load({bool force = false})
```

Načte denní odpověď pro aktuální days a předaný force.

**Vstupy, výsledek, účinky a meze:** Při startu nastaví loading u mounted widgetu, ale požadavek odešle i při unmounted. Úspěch přepíše response a vymaže failed, chyba ponechá response a nastaví failed. Dokončení kontroluje mounted. Bez pořadového tokenu může starší dokončení přepsat novější; chyba se volajícímu nepropaguje.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-180c91a5231ad0e8"></a>
### `WearableDailySectionState.load.@setState:1`

**ID:** `SYMBOL-180c91a5231ad0e8` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:662`

```dart
()
```

Nastaví loading=true před voláním klienta.

**Vstupy, výsledek, účinky a meze:** Nevymaže původní response ani failed. Proto obnova může probíhat při viditelné staré tabulce.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-6a4d5c0edff78a8a"></a>
### `WearableDailySectionState.load.@setState:2`

**ID:** `SYMBOL-6a4d5c0edff78a8a` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:667`

```dart
()
```

Po úspěchu uloží data a nastaví failed=false a loading=false.

**Vstupy, výsledek, účinky a meze:** Platí pro každé dokončení bez kontroly, zda mezitím neskončil novější dotaz. I prázdná odpověď je úspěch.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-d5b2f18b60d07d72"></a>
### `WearableDailySectionState.load.@setState:3`

**ID:** `SYMBOL-d5b2f18b60d07d72` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:674`

```dart
()
```

Po zachycené chybě nastaví failed=true a loading=false.

**Vstupy, výsledek, účinky a meze:** Response zůstává předchozí; samotné pole failed proto neznamená, že obrazovka ukáže chybu. Podmínku zobrazení rozhoduje build.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

<a id="symbol-f4bd385b152406fa"></a>
### `WearableDailySectionState.build`

**ID:** `SYMBOL-f4bd385b152406fa` · **Umístění:** `mobile/lib/presentation/widgets/wearable_daily_section.dart:681`

```dart
Widget build(BuildContext context)
```

Při dosud chybějící odpovědi ukáže první načítání nebo chybu, jinak sestaví denní seznam.

**Vstupy, výsledek, účinky a meze:** Prioritu má loading&&response==null, pak failed&&response==null. S existující odpovědí se načítání ani chyba v této sekci samostatně neukazují. Pozvánku v seznamu řídí wantsAnyWearable; záměr nefiltruje denní řádky.

**Souvislosti:** [Modulový průchod](../../technika/mobilni-denni-prehled.md) vysvětluje vstup WearablesApiClient → WearableDailyView → seznam → detail. GarminDashboardPage sekci vlastní a vyvolává force při obnově; sdílený katalog dodává jednotky/názvy a WearableIntentCache záměr. [Návod](../../uzivatel/prehled-zdravi.md) spojuje denní část s okolní stránkou.

