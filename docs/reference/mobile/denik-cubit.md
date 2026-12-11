# Datový řadič Deníku — reference všech 34 definic

[Reference](../README.md) · [Datový tok a souběh](../../technika/denik-cubit.md) · [Zobrazení a editory](../../technika/denik-zaznamy.md) · [Návod](../../uzivatel/denik.md)

Úplná významová reference současného `record_history_cubit.dart`, ověřená 24. října 2026. Všech 34 původních ID je zachováno. Šest callbacků má stálou identitu podle účelu. Nejde o dalších 34 vykonaných testů; konkrétní případy mají vlastní vazby níže.

Nová sada 52 izolovaných případů vykonala nezměněný řídicí kód a původní sanitizátor výživy. Cubit, timer, HTTP, DAO, účet, UUID, katalogový překladač a sync byly výslovné RAM náhrady. Neukládalo se do skutečné DB, neproběhl Flutter/Bloc runtime, síť, telefon ani klinická zkouška. Knihovní reakce po zavření nebyla simulací vydávána za ověřenou skutečnost.

## Zdrojový otisk

`mobile/lib/presentation/pages/record_history/record_history_cubit.dart`

`a32e351ee99cfc698fd7de680043b8730a7947bb7b8a53533d491d8f8798e58c`

## Obsah

- [`RecordType`](#symbol-4dd807bc8cbcec69).
- [`RecordItem`](#symbol-f8461869ad94f28c).
- [`RecordItem.new`](#symbol-104f18d50a8237bd).
- [`RecordHistoryState`](#symbol-5fba9e2dae74963d).
- [`RecordHistoryState.new`](#symbol-4c253b8603371b6f).
- [`RecordHistoryState.copyWith`](#symbol-7bfa69d86647ad95).
- [`zacatekDne`](#symbol-1097c9fbf7d790a7).
- [`konecDne`](#symbol-5a180618239617ad).
- [`rozsahPresetu`](#symbol-14d86a5bf306b52f).
- [`rozsahVlastni`](#symbol-6643ea3e0b82d5a5).
- [`RecordHistoryCubit`](#symbol-f3cc9a22719a25ae).
- [`RecordHistoryCubit._priZmeneUctu`](#symbol-1fa0eab76a43f6c6).
- [`RecordHistoryCubit.new`](#symbol-56ec297aab3ba700).
- [`RecordHistoryCubit.close`](#symbol-2b34bf6a125b2600).
- [`RecordHistoryCubit.toggleFilter`](#symbol-0f3990eeee3aeba1).
- [`RecordHistoryCubit.toggleNoteOnly`](#symbol-5a20bcca1fbaab4f).
- [`RecordHistoryCubit._hasNote`](#symbol-3939c903caf42f29).
- [`RecordHistoryCubit.setPreset`](#symbol-8ee4f981beca7563).
- [`RecordHistoryCubit.setCustomRange`](#symbol-6fdc8ab3bfd7bf5f).
- [`RecordHistoryCubit.setSearching`](#symbol-61f0b84218f2db96).
- [`RecordHistoryCubit.searchServerDebounced`](#symbol-ebb7237d023a16fc).
- [`@event:diary.searchDebounceElapsed`](#symbol-289dd3bc52d9057c).
- [`RecordHistoryCubit.searchServerForTest`](#symbol-d6bff866c4f8c23f).
- [`RecordHistoryCubit._searchServer`](#symbol-261948dcb5ed3538).
- [`RecordHistoryCubit._upsertSearchResult`](#symbol-502b24619a1c6689).
- [`RecordHistoryCubit._aktivniUcet`](#symbol-b3780127d1a8bea2).
- [`RecordHistoryCubit.loadData`](#symbol-d5253e8fa7e0a431).
- [`@event:diary.compareEventNewestFirst`](#symbol-14b533c5c90caad7).
- [`RecordHistoryCubit.updateRescue`](#symbol-77746f01280041af).
- [`@event:diary.rescueUpdateSyncCompleted`](#symbol-e6001d6a60435916).
- [`@event:diary.rescueUpdateSyncFailed`](#symbol-73b89a51a1c94f93).
- [`RecordHistoryCubit.deleteRescue`](#symbol-bc930071ea25a123).
- [`@event:diary.rescueDeleteSyncCompleted`](#symbol-e5af0b4caf78d5ec).
- [`@event:diary.rescueDeleteSyncFailed`](#symbol-bff2d8f0ac098e0a).

<a id="symbol-4dd807bc8cbcec69"></a>
### `RecordType`

**ID:** `SYMBOL-4dd807bc8cbcec69` · **Druh:** `enum` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:30`.

```dart
enum RecordType
```

Rozlišuje sedm druhů položek společného Deníku.

**Vstupy:** Volba typu při sestavení RecordItem a přepínač v UI.

**Výsledek:** Enum insulin, meal, rescue, bloodPressure, hba1c, weight, manualGlucose.

**Postup a invarianty:** Používá se ve switchích filtrů, poznámek, textového hledání a výběru dlaždice. Samostatný typ poznámka zde není.

**Vedlejší účinky:** Žádné I/O.

**Chyby a zotavení:** Enum sám nekontroluje, zda RecordItem obsahuje odpovídající řádek.

**Volající a závislosti:** RecordHistoryCubit.loadData, toggleFilter, _hasNote a RecordHistoryPage.

**Čas a souběh:** Současný typ ruční glykémie je zobrazovací; z tohoto enumu nelze odvodit dostupnost editoru nebo CGM feedu.

**Ověření:** individuální čtení současného těla a přesná syntaxe. Není zde připsán samostatný nový vykonaný případ.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-f8461869ad94f28c"></a>
### `RecordItem`

**ID:** `SYMBOL-f8461869ad94f28c` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:41`.

```dart
class RecordItem
```

Přenáší jeden typovaný řádek z DAO do společného seznamu.

**Vstupy:** timestamp, RecordType a až sedm volitelných typových nosičů.

**Výsledek:** Objekt s final referencemi.

**Postup a invarianty:** Odděluje čas pro společné řazení od vnitřních polí konkrétní tabulky. Neprovádí převod z JSON ani databázový dotaz.

**Vedlejší účinky:** Pouze paměť.

**Chyby a zotavení:** Nezaručuje výlučnost nosiče: konstruktor připustí všechny null i několik současně. UI proto místy kontroluje obojí, typ i nenull řádek.

**Volající a závislosti:** loadData vytváří; Page filtruje, zvýrazňuje a vykresluje.

**Čas a souběh:** Snapshot reference na načtený řádek, nikoli živé sledování změn celé DB.

**Ověření:** individuální čtení současného těla a přesná syntaxe. Není zde připsán samostatný nový vykonaný případ.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-104f18d50a8237bd"></a>
### `RecordItem.new`

**ID:** `SYMBOL-104f18d50a8237bd` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:52`.

```dart
const RecordItem({
    required this.timestamp,
    required this.type,
    this.insulinDose,
    this.mealEvent,
    this.rescueEvent,
    this.bloodPressure,
    this.hba1c,
    this.weight,
    this.manualGlucose,
  })
```

Sestaví obálku jedné události.

**Vstupy:** required DateTime timestamp a RecordType type; volitelně insulinDose, mealEvent, rescueEvent, bloodPressure, hba1c, weight, manualGlucose.

**Výsledek:** Const RecordItem bez dalších odvozených hodnot.

**Postup a invarianty:** Přiřadí argumenty přímo do polí; neodvozuje typ ani čas z přítomného nosiče.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Neodmítá nesoulad typu/času a datového nosiče.

**Volající a závislosti:** Sedm načítacích větví loadData; dokumentační příklady a projektové testy podle jejich vlastního rozsahu.

**Čas a souběh:** Čas se zde nepřevádí do UTC ani místního pásma.

**Vykonané případy s výslovnými RAM závislostmi:** `item-does-not-enforce-payload`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-5fba9e2dae74963d"></a>
### `RecordHistoryState`

**ID:** `SYMBOL-5fba9e2dae74963d` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:66`.

```dart
class RecordHistoryState
```

Nese seznam a volby aktuální relace Deníku.

**Vstupy:** Položky, loading/error, sedm typových příznaků, noteOnly, dateFrom/dateTo, presetDays a isSearching.

**Výsledek:** Stav Cubitu, který čte BlocBuilder a ovládací lišty.

**Postup a invarianty:** Stav odděluje načtené items od ovládacích příznaků. Změna příznaku sama položky nepřefiltruje; následuje loadData. Položky z předchozího načtení mohou při loading nebo error zůstat ve stavu.

**Vedlejší účinky:** Pouze paměť; hodnoty se zde neperzistují.

**Chyby a zotavení:** Seznam není defensivně kopírovaný ani zmrazený; error není samostatný viditelný panel současné Page.

**Volající a závislosti:** Konstruktor Cubitu, všechny emit operace a RecordHistoryPage.

**Čas a souběh:** isSearching je režim rozsahu, nikoli uložený text dotazu nebo identifikátor posledního síťového požadavku.

**Ověření:** individuální čtení současného těla a přesná syntaxe. Není zde připsán samostatný nový vykonaný případ.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-4c253b8603371b6f"></a>
### `RecordHistoryState.new`

**ID:** `SYMBOL-4c253b8603371b6f` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:89`.

```dart
const RecordHistoryState({
    this.items = const [],
    this.isLoading = true,
    this.error,
    this.showInsulin = true,
    this.showMeals = true,
    this.showRescue = true,
    this.showBloodPressure = true,
    this.showHba1c = true,
    this.showWeight = true,
    this.showManualGlucose = true,
    this.noteOnly = false,
    required this.dateFrom,
    required this.dateTo,
    this.presetDays = 7,
    this.isSearching = false,
  })
```

Vytvoří výchozí nebo nově sestavený stav.

**Vstupy:** required dateFrom/dateTo, jinak volitelné named hodnoty.

**Výsledek:** Výchozí items prázdné, loading true, error null, všech sedm typů true, noteOnly false, presetDays 7 a isSearching false.

**Postup a invarianty:** Přiřadí vstupy bez validace rozsahu nebo shody presetDays s daty. Výchozí období sám nepočítá; dodává jej Cubit.

**Vedlejší účinky:** Pouze alokace.

**Chyby a zotavení:** Přijímá obrácený rozsah či nekonzistentní preset při přímém použití; opravu pořadí provádí až helper vlastní volby.

**Volající a závislosti:** RecordHistoryCubit.new a copyWith.

**Čas a souběh:** Dvě nezávislá DateTime.now v konstruktoru Cubitu nejsou jedním atomickým snímkem času.

**Vykonané případy s výslovnými RAM závislostmi:** `default-flags`, `state-retains-list-reference`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-7bfa69d86647ad95"></a>
### `RecordHistoryState.copyWith`

**ID:** `SYMBOL-7bfa69d86647ad95` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:107`.

```dart
RecordHistoryState copyWith({
    List<RecordItem>? items,
    bool? isLoading,
    String? error,
    bool? showInsulin,
    bool? showMeals,
    bool? showRescue,
    bool? showBloodPressure,
    bool? showHba1c,
    bool? showWeight,
    bool? showManualGlucose,
    bool? noteOnly,
    DateTime? dateFrom,
    DateTime? dateTo,
    int? presetDays,
    bool? isSearching,
  })
```

Zachová nezměněná pole a nahradí vybrané části stavu.

**Vstupy:** Volitelné nové položky/příznaky/období/preset/režim a String? error.

**Výsledek:** Nový RecordHistoryState.

**Postup a invarianty:** U většiny argumentů použije vstup ?? stará hodnota. Výjimkou je error: předává přímo argument, takže také vynechaný argument chybu vymaže. items se nekopírují hluboce.

**Vedlejší účinky:** Alokace stavu, bez emit.

**Chyby a zotavení:** Nelze vynecháním error zachovat starou chybu; záměna s běžným null-coalescing copyWith by chybně vysvětlila další emit.

**Volající a závislosti:** Všechny stavové změny Cubitu.

**Čas a souběh:** Při dokončení asynchronní operace se volá nad tehdejším state, ne nutně nad stavem z jejího začátku.

**Vykonané případy s výslovnými RAM závislostmi:** `copy-with-clears-omitted-error`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-1097c9fbf7d790a7"></a>
### `zacatekDne`

**ID:** `SYMBOL-1097c9fbf7d790a7` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:145`.

```dart
DateTime zacatekDne(DateTime d)
```

Převede kalendářní komponenty na místní půlnoc.

**Vstupy:** DateTime d.

**Výsledek:** DateTime(d.year,d.month,d.day).

**Postup a invarianty:** Vytvoří nový místní DateTime podle roku/měsíce/dne vstupu. Nevolá d.toLocal ani d.toUtc.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** UTC vstup používá své komponenty; helper ho nejprve nepřepočítá do místního pásma.

**Volající a závislosti:** rozsahPresetu a rozsahVlastni.

**Čas a souběh:** Jde o začátek kalendářního dne, ne odečtení uplynulých 24 hodin.

**Vykonané případy s výslovnými RAM závislostmi:** `day-start-local`, `utc-components-made-local`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-5a180618239617ad"></a>
### `konecDne`

**ID:** `SYMBOL-5a180618239617ad` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:149`.

```dart
DateTime konecDne(DateTime d)
```

Sestaví zdejší horní mez kalendářního dne.

**Vstupy:** DateTime d.

**Výsledek:** Místní DateTime v 23:59:59.999.

**Postup a invarianty:** Předá rok/měsíc/den a hodiny 23, minuty 59, sekundy 59, milisekundy 999. Další mikrosekundy zůstávají 0.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Není to matematicky poslední reprezentovatelná mikrosekunda dne; názvy/comment o úplném konci se nesmějí vydávat za vyšší přesnost.

**Volající a závislosti:** rozsahPresetu, rozsahVlastni a zapnutí hledání.

**Čas a souběh:** DAO s inkluzivní horní mezí zahrne přesně tento okamžik. Submilisekundové události za ním by vyžadovaly samostatné posouzení přesnosti uložených časů.

**Vykonané případy s výslovnými RAM závislostmi:** `day-end-millisecond-not-last-microsecond`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-14d86a5bf306b52f"></a>
### `rozsahPresetu`

**ID:** `SYMBOL-14d86a5bf306b52f` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:160`.

```dart
({DateTime od, DateTime doKdy}) rozsahPresetu(int days, DateTime now)
```

Převede počet dní předvolby na konkrétní období.

**Vstupy:** int days a DateTime now.

**Výsledek:** Record (od,doKdy).

**Postup a invarianty:** Pro days == 1 použije zacatekDne(now); pro ostatní now.subtract(Duration(days:days)). Horní mez vždy konecDne(now). Nezaokrouhluje začátek vícedenní volby na půlnoc.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Neověřuje kladnost days; UI dodává 1/3/7/14/30. Přímé 0 či záporné hodnoty nemají speciální ochranu.

**Volající a závislosti:** Konstruktor, setPreset a vypnutí setSearching při kladném presetu.

**Čas a souběh:** Dnes se liší od posledních 24 hodin; vícedenní rozsah vychází z odečtu Duration a může se při pozdějším obnovení posunout.

**Vykonané případy s výslovnými RAM závislostmi:** `today-start-midnight`, `three-days-retains-time`, `zero-days-not-rejected`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-6643ea3e0b82d5a5"></a>
### `rozsahVlastni`

**ID:** `SYMBOL-6643ea3e0b82d5a5` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:169`.

```dart
({DateTime od, DateTime doKdy}) rozsahVlastni(DateTime from, DateTime to)
```

Normalizuje vybrané období na zdejší mezní časy dní.

**Vstupy:** DateTime from a to.

**Výsledek:** Record (od,doKdy) se seřazenými kalendářními dny.

**Postup a invarianty:** Oba vstupy převede přes zacatekDne; pokud první leží po druhém, prohodí je. Vrátí první půlnoc a konecDne druhého.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Neomezuje rozsah na posledních 365 dní; to má vlastní kalendář Page. Neprovádí převod UTC do místního pásma.

**Volající a závislosti:** setCustomRange.

**Čas a souběh:** Rovnost dní je platná a dává jednodenní interval; horní mez je přesně 23:59:59.999.

**Vykonané případy s výslovnými RAM závislostmi:** `custom-reversed-days`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-f3cc9a22719a25ae"></a>
### `RecordHistoryCubit`

**ID:** `SYMBOL-f3cc9a22719a25ae` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:182`.

```dart
class RecordHistoryCubit extends Cubit<RecordHistoryState>
```

Koordinuje jednorázové načítání sedmi druhů událostí, ovládací filtry, dohledání jídel a opravy léčby hypo.

**Vstupy:** Šest povinných událostních DAO, SyncService a ApiClient; nepovinně katalogový MealDao a GlucoseReadingDao.

**Výsledek:** Cubit\<RecordHistoryState> s asynchronními metodami a rušeným serverovým hledáním.

**Postup a invarianty:** Lokální načítání skládá různé DAO do jednoho seznamu. Hledání může doplnit chybějící jídelní události; opravy hypo zapisují místně a spouštějí další sync. Běžné opravy dávek/jídla/zdraví vlastní Page/helpery, nikoli univerzální metoda tohoto Cubitu.

**Vedlejší účinky:** DAO čtení/zápis, HTTP hledání, listener generace účtu, timer a síťový sync.

**Chyby a zotavení:** Ochrana generace a cancel token patří serverovému hledání. loadData nemá obdobný běhový identifikátor, serializaci ani obecnou ochranu zavřeného Cubitu.

**Volající a závislosti:** RecordHistoryPage vytváří a zavírá přes BlocProvider; lišty a editory volají jednotlivé metody.

**Čas a souběh:** Současný kód 676 řádků má 34 definic; komentáře o starých opravách nenahrazují znění větví.

**Ověření:** individuální čtení současného těla a přesná syntaxe. Není zde připsán samostatný nový vykonaný případ.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-1fa0eab76a43f6c6"></a>
### `RecordHistoryCubit._priZmeneUctu`

**ID:** `SYMBOL-1fa0eab76a43f6c6` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:213`.

```dart
void _priZmeneUctu()
```

Při změně generace účtu zruší právě evidovaný požadavek hledání.

**Vstupy:** Notifikace AccountScope.generationListenable a _hledaniToken.

**Výsledek:** void.

**Postup a invarianty:** Zavolá _hledaniToken?.cancel(). Nevymaže items, rozsah ani dotaz a nezruší čekající debounce timer.

**Vedlejší účinky:** Zrušení konkrétního Dio CancelToken, pokud existuje.

**Chyby a zotavení:** Bez tokenu je no-op. Nejde o obecné zrušení všech právě běžících lokálních načítání.

**Volající a závislosti:** Listener přidaný v konstruktoru, odstraněný close.

**Čas a souběh:** Čekající timer může po změně generace teprve spustit nový request; ten si zachytí generaci až při startu _searchServer.

**Vykonané případy s výslovnými RAM závislostmi:** `account-listener-does-not-cancel-pending-timer`, `pending-timer-starts-after-account-change`, `changed-account-cancels-and-discards-response`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-56ec297aab3ba700"></a>
### `RecordHistoryCubit.new`

**ID:** `SYMBOL-56ec297aab3ba700` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:219`.

```dart
RecordHistoryCubit({
    required InsulinDoseDao insulinDao,
    required MealEventDao mealEventDao,
    required RescueEventDao rescueDao,
    required BloodPressureDao bpDao,
    required Hba1cDao hba1cDao,
    required WeightDao weightDao,
    required SyncService syncService,
    required ApiClient apiClient,
    MealDao? mealDao,
    GlucoseReadingDao? glucoseDao,
  })  : _insulinDao = insulinDao,
        _glucoseDao = glucoseDao,
        _mealDao = mealDao,
        _mealEventDao = mealEventDao,
        _rescueDao = rescueDao,
        _bpDao = bpDao,
        _hba1cDao = hba1cDao,
        _weightDao = weightDao,
        _syncService = syncService,
        _apiClient = apiClient,
        super(RecordHistoryState(
          dateFrom: rozsahPresetu(7, DateTime.now()).od,
          dateTo: rozsahPresetu(7, DateTime.now()).doKdy,
        ),)
```

Propojí závislosti, nastaví sedmidenní období a spustí první načtení.

**Vstupy:** Named povinné DAO/služby a volitelné mealDao/glucoseDao.

**Výsledek:** Instance s počátečním RecordHistoryState a listenerem účtu.

**Postup a invarianty:** Uloží reference; dateFrom a dateTo počítá dvěma voláními rozsahPresetu(7,DateTime.now()). Potom přidá listener a volá loadData bez await.

**Vedlejší účinky:** Registrace listeneru a zahájení DAO čtení již při konstrukci.

**Chyby a zotavení:** Nemá ověření, že volitelné DAO jsou registrované. Úvodní načtení nelze čekat jako výsledek konstruktoru.

**Volající a závislosti:** RecordHistoryPage.create s GetIt závislostmi.

**Čas a souběh:** Instance začíná loading=true; při výjimečně rozdílném datu dvou now může inicializace použít dva různé časové okamžiky.

**Vykonané případy s výslovnými RAM závislostmi:** `constructor-registers-listener`, `constructor-load-settled`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-2b34bf6a125b2600"></a>
### `RecordHistoryCubit.close`

**ID:** `SYMBOL-2b34bf6a125b2600` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:249`.

```dart
Future<void> close()
```

Odpojí životní cyklus serverového hledání a Cubitu.

**Vstupy:** Možný timer, request token a registrovaný listener.

**Výsledek:** Future\<void> vrácené super.close().

**Postup a invarianty:** Zruší debounce, zruší aktuální token, odstraní listener, pak vrátí super.close. Nečeká na dokončení rozběhnutých loadData nebo editací.

**Vedlejší účinky:** Zrušení timeru/requestu a uzavření stavového proudu v knihovní vrstvě.

**Chyby a zotavení:** Zavření není rollback již zahájeného DAO zápisu ani společný cancellation token pro všechny metody.

**Volající a závislosti:** Životní cyklus BlocProvider/stránky.

**Čas a souběh:** _searchServer kontroluje isClosed; loadData emit větve vlastní kontrolu isClosed nemají. Skutečnou knihovní odezvu je nutné odlišit od tohoto zdrojového faktu.

**Vykonané případy s výslovnými RAM závislostmi:** `close-removes-listener-and-timer`, `closed-search-response-not-imported`, `load-attempts-emit-after-close-RAM-recorder`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-0f3990eeee3aeba1"></a>
### `RecordHistoryCubit.toggleFilter`

**ID:** `SYMBOL-0f3990eeee3aeba1` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:258`.

```dart
void toggleFilter(RecordType type)
```

Přepne zobrazení jednoho druhu záznamu.

**Vstupy:** RecordType type a současný state.

**Výsledek:** void; emit nového příznaku a zahájení loadData.

**Postup a invarianty:** Exhaustivní switch přepne právě příslušný show příznak; pak znovu načte data. Ostatní příznaky zachová přes copyWith.

**Vedlejší účinky:** Dva možné emity v následném načítání a čtení vybraných DAO.

**Chyby a zotavení:** Nenabízí await ani zámek. Samotné přepnutí chybu díky copyWith vymaže, ale nevytvoří záruku následného úspěchu.

**Volající a závislosti:** _FiltersBar FilterChip.onSelected.

**Čas a souběh:** Rychlé přepínání může rozběhnout více loadData současně.

**Vykonané případy s výslovnými RAM závislostmi:** `type-toggle-excludes-insulin`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-5a20bcca1fbaab4f"></a>
### `RecordHistoryCubit.toggleNoteOnly`

**ID:** `SYMBOL-5a20bcca1fbaab4f` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:279`.

```dart
void toggleNoteOnly()
```

Přepne společný filtr neprázdné poznámky.

**Vstupy:** Aktuální state.noteOnly.

**Výsledek:** void.

**Postup a invarianty:** Emitne negaci noteOnly a spustí loadData. Poznámky neposílá jako hledaný text a nepřidává osmý druh záznamu.

**Vedlejší účinky:** Stav a opakované DAO čtení.

**Chyby a zotavení:** Ruční glykémie má v _hasNote vždy null, proto při zapnutí neprojde.

**Volající a závislosti:** Čip Poznámka v _FiltersBar.

**Čas a souběh:** Filtr se ve skutečném loadData aplikuje po asynchronním načítání podle tehdy aktuálního state.noteOnly.

**Vykonané případy s výslovnými RAM závislostmi:** `trimmed-note-filter-manual-excluded`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-3939c903caf42f29"></a>
### `RecordHistoryCubit._hasNote`

**ID:** `SYMBOL-3939c903caf42f29` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:286`.

```dart
static bool _hasNote(RecordItem item)
```

Určí, zda položka projde filtrem Poznámka.

**Vstupy:** RecordItem item s typovým nosičem.

**Výsledek:** bool.

**Postup a invarianty:** Switch vybere note z příslušného řádku šesti typů; manualGlucose vrací null. Výsledek vyžaduje nenull text s neprázdným trim.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Nesoulad typu a nenull nosiče dá null; text jen z mezer se odmítne. Nehledá obsah dotazu v poznámce.

**Volající a závislosti:** items.where(_hasNote) v loadData.

**Čas a souběh:** Čistý predikát nad snapshotem položky.

**Vykonané případy s výslovnými RAM závislostmi:** `trimmed-note-filter-manual-excluded`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-8ee4f981beca7563"></a>
### `RecordHistoryCubit.setPreset`

**ID:** `SYMBOL-8ee4f981beca7563` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:302`.

```dart
void setPreset(int days)
```

Nastaví předvolbu dní a požádá o opakované načtení.

**Vstupy:** int days; aktuální telefonní DateTime.now.

**Výsledek:** void.

**Postup a invarianty:** Spočítá rozsahPresetu, emitne dateFrom/dateTo/presetDays a spustí loadData. isSearching výslovně nemění.

**Vedlejší účinky:** Stav a DAO čtení.

**Chyby a zotavení:** Nevaliduje days a neruší dřívější lokální načítání. Volba během hledání může změnit rozsah, aniž by vypnula hledací režim.

**Volající a závislosti:** _DatePresets ChoiceChip.

**Čas a souběh:** Při pozdějším vypnutí hledání se kladný preset počítá znovu z nového now.

**Vykonané případy s výslovnými RAM závislostmi:** `preset-updates-value`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-6fdc8ab3bfd7bf5f"></a>
### `RecordHistoryCubit.setCustomRange`

**ID:** `SYMBOL-6fdc8ab3bfd7bf5f` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:316`.

```dart
void setCustomRange(DateTime from, DateTime to)
```

Převezme vlastní interval z kalendáře.

**Vstupy:** DateTime from a to.

**Výsledek:** void.

**Postup a invarianty:** Použije rozsahVlastni, uloží mezní časy a presetDays=0, poté loadData. isSearching ani dřívější snapshot _rozsahPredHledanim tím nepřepíše.

**Vedlejší účinky:** Stav a DAO čtení.

**Chyby a zotavení:** Vlastní interval zvolený během aktivního hledání může při jeho ukončení nahradit dříve zachycený předhledací interval; zde není aktualizace snapshotu.

**Volající a závislosti:** _DatePresets výsledek showDateRangePicker.

**Čas a souběh:** Kalendářní meze 365 dní hlídá Page; přímý volající může zadat širší období.

**Vykonané případy s výslovnými RAM závislostmi:** `custom-selection-during-search-restores-older-snapshot`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-61f0b84218f2db96"></a>
### `RecordHistoryCubit.setSearching`

**ID:** `SYMBOL-61f0b84218f2db96` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:326`.

```dart
void setSearching(bool active)
```

Přepne načítací rozsah mezi běžným obdobím a hledáním.

**Vstupy:** bool active a state.isSearching, presetDays, data a _rozsahPredHledanim.

**Výsledek:** void; shodný režim je no-op.

**Postup a invarianty:** Při zapnutí zachytí dosavadní interval, nastaví isSearching a rozsah od roku 2000 do konce dneška. Při vypnutí snapshot vyprázdní; kladný preset přepočítá, jinak obnoví nenull snapshot, případně jen vypne příznak. Nakonec loadData.

**Vedlejší účinky:** Změna paměťového rozsahu a DAO čtení.

**Chyby a zotavení:** Nezruší serverový request ani debounce a nevymaže lokálně již importované výsledky. Neznamená doslova neomezenou historii: jídla mají limit 5 000 a začátek 2000.

**Volající a závislosti:** Page.onChanged podle v.trim().isNotEmpty a křížek hledání.

**Čas a souběh:** Při nezměněném režimu neobnovuje now. Snapshot se pořizuje jen při false→true; další volby období mají oddělené chování.

**Vykonané případy s výslovnými RAM závislostmi:** `search-expands-start-and-meal-limit`, `custom-range-restored`, `custom-selection-during-search-restores-older-snapshot`, `same-search-mode-no-op`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-ebb7237d023a16fc"></a>
### `RecordHistoryCubit.searchServerDebounced`

**ID:** `SYMBOL-ebb7237d023a16fc` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:369`.

```dart
void searchServerDebounced(String query)
```

Omezí frekvenci zahajování dohledání jídel na serveru.

**Vstupy:** String query.

**Výsledek:** void; případně timer na 400 ms.

**Postup a invarianty:** Zruší starý timer, ořízne query; délka < 2 končí bez nového timeru, jinak zachytí q a naplánuje _searchServer(q).

**Vedlejší účinky:** Timer a pozdější síťový požadavek.

**Chyby a zotavení:** V této metodě neruší rozběhnutý request ani nekontroluje isClosed; vstup do _searchServer kontroluje uzavření. Křížek Page volá pouze setSearching(false).

**Volající a závislosti:** TextField.onChanged; timer callback má stabilní událost diary.searchDebounceElapsed.

**Čas a souběh:** 400 ms je odklad startu, nikoli timeout HTTP. Změna dotazu na krátký text nebo vymazání není automatické odvolání už běžícího požadavku.

**Vykonané případy s výslovnými RAM závislostmi:** `short-query-cancels-old-timer`, `debounce-trims-and-sends-limit`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-289dd3bc52d9057c"></a>
### `@event:diary.searchDebounceElapsed`

**ID:** `SYMBOL-289dd3bc52d9057c` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:375`.

```dart
()
```

Po uplynutí odkladu zahájí hledání zachyceného textu.

**Zdrojová vazba:** `RecordHistoryCubit.searchServerDebounced.@Timer:1`; stálá role `diary.searchDebounceElapsed`.

**Vstupy:** Uzavřením zachycený již oříznutý q.

**Výsledek:** Future ze _searchServer, timer jej sám neawaituje.

**Postup a invarianty:** Přímo volá _searchServer(q). Aktuální text pole ani generaci z okamžiku psaní znovu neporovnává.

**Vedlejší účinky:** Start asynchronní HTTP větve.

**Chyby a zotavení:** Běžné chyby síťové větve zachytí _searchServer; timer sám nemá další obsluhu.

**Volající a závislosti:** Timer vytvořený searchServerDebounced.

**Čas a souběh:** Stabilní událost diary.searchDebounceElapsed; při startu se teprve zachytí současná generace účtu.

**Vykonané případy s výslovnými RAM závislostmi:** `debounce-trims-and-sends-limit`, `pending-timer-starts-after-account-change`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-d6bff866c4f8c23f"></a>
### `RecordHistoryCubit.searchServerForTest`

**ID:** `SYMBOL-d6bff866c4f8c23f` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:384`.

```dart
Future<void> searchServerForTest(String q)
```

Zpřístupní stejnou serverovou větev bez čekání na debounce.

**Vstupy:** String q.

**Výsledek:** Future\<void> z _searchServer.

**Postup a invarianty:** Přímá delegace bez ořezu a minimální délky. Annotation visibleForTesting není runtime zákaz volání.

**Vedlejší účinky:** Stejné možné HTTP/DAO účinky jako soukromá metoda.

**Chyby a zotavení:** Není čistým testem ani důkazem, že jej dokumentace spustila. S reálnými závislostmi by mohl zapisovat.

**Volající a závislosti:** Testovací vstup; běžné UI volá debounced variantu.

**Čas a souběh:** Použití musí zvlášť izolovat klienta i DAO, nelze jej bezpečně volat nad skutečným účtem jen pro dokumentaci.

**Ověření:** individuální čtení současného těla a přesná syntaxe. Není zde připsán samostatný nový vykonaný případ.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-261948dcb5ed3538"></a>
### `RecordHistoryCubit._searchServer`

**ID:** `SYMBOL-261948dcb5ed3538` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:386`.

```dart
Future<void> _searchServer(String q)
```

Vyhledá a doplní dosud chybějící jídelní události aktuální relace.

**Vstupy:** String q, ApiClient.dio, AccountScope generace a MealEventDao.

**Výsledek:** Future\<void>.

**Postup a invarianty:** U zavřeného Cubitu hned skončí. Zachytí generaci, zruší starý token a uloží nový; GET mealEventsPath+search pošle q a limit 100. Po odpovědi kontroluje closed/generaci a status 200. Přijme seznam nebo mapu results/items. U každé mapy znovu kontroluje generaci, awaituje _upsertSearchResult a sčítá true. Jen při změněných řádcích a nezavřeném Cubitu awaituje loadData.

**Vedlejší účinky:** HTTP, případné inserty chybějících jídel a následné DAO čtení.

**Chyby a zotavení:** DioException i ostatní výjimky pouze loguje, nemění state.error. Vadný tvar/cast/jeden řádek může ukončit celý zbytek odpovědi; předchozí inserty nevrací. finally vymaže token jen pokud je stále totožný, aby nevymazal novější request.

**Volající a závislosti:** Debounce callback a searchServerForTest; vlastní import přes _upsertSearchResult.

**Čas a souběh:** CancelToken a generace chrání proti staré relaci; kód nemá pořadové číslo dotazu. Hledání není jediná transakce a nereconciliuje existující záznamy.

**Vykonané případy s výslovnými RAM závislostmi:** `debounce-trims-and-sends-limit`, `closed-search-no-request`, `changed-account-cancels-and-discards-response`, `closed-search-response-not-imported`, `search-refresh-only-after-insert`, `bad-middle-row-stops-batch-with-first-insert-retained`, `network-error-silent-state-error`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-502b24619a1c6689"></a>
### `RecordHistoryCubit._upsertSearchResult`

**ID:** `SYMBOL-502b24619a1c6689` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:435`.

```dart
Future<bool> _upsertSearchResult(
    Map<String, dynamic> serverData,
    int generace,
  )
```

Vloží jeden dosud neznámý, nesmazaný serverový jídelní záznam.

**Vstupy:** Map<String,dynamic> serverData a int generace.

**Výsledek:** Future\<bool>: true jen po dokončeném insertEvent, false při vyřazení nebo už existujícím řádku.

**Postup a invarianty:** Vyžaduje int id. Přečte is_deleted, aktivní účet a user_id; dvě známá různá ID odmítne. Vyhledá serverId; existující řádek beze změny odmítne, pak odmítne smazaný. Přeloží serverové meal_id přes SyncService.lokalniMealIdZeServeru. Po awaitech kontroluje closed/generaci. Vloží nový UUID, serverId, vlastnik??aktivni??1, mealId??0, snapshoty, porci a jednotku s defaulty 1/ks, timestamp nebo now, note, synced a pět sanitizovaných výživových polí.

**Vedlejší účinky:** DAO lookup, případný katalogový lookup, UUID a insertEvent.

**Chyby a zotavení:** Název upsert ani starý komentář server wins neznamená update existujícího řádku. Chybné casty/čas/DAO výjimky propustí do _searchServer; neznámé účtové ID není explicitně odmítnuté. Find a insert nejsou zde atomicky spojené.

**Volající a závislosti:** _searchServer; překlad katalogu vlastní SyncService, čísla sanitizuje platneCislo.

**Čas a souběh:** Generace se kontroluje těsně před zahájením insertu, nikoli jako atomická podmínka celé skutečné DB operace. Importovaný řádek zůstává místně i po zrušení hledání.

**Vykonané případy s výslovnými RAM závislostmi:** `import-known-owner-local-catalog-defaults`, `existing-server-row-not-overwritten`, `import-reject-foreign-owner`, `import-reject-deleted`, `import-reject-missing-id`, `missing-server-owner-uses-active`, `both-owner-identities-unknown-fallback-one`, `nutrition-original-sanitizer-keeps-zero`, `account-changed-during-catalog-lookup-no-insert`, `bad-middle-row-stops-batch-with-first-insert-retained`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-b3780127d1a8bea2"></a>
### `RecordHistoryCubit._aktivniUcet`

**ID:** `SYMBOL-b3780127d1a8bea2` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:506`.

```dart
int? _aktivniUcet()
```

Pokusí se přečíst známé serverové ID aktivního účtu z DI.

**Vstupy:** GetIt.instance a případná registrace AccountScope.

**Výsledek:** int? activeAccountUserId, jinak null.

**Postup a invarianty:** V try ověří registraci a přečte cached activeAccountUserId. Nepoužije getter userId s nenull fallbackem.

**Vedlejší účinky:** Pouze DI čtení.

**Chyby a zotavení:** Chybějící registrace i libovolná výjimka se ztiší na null. Null neprokazuje shodu serverového vlastníka s účtem.

**Volající a závislosti:** _upsertSearchResult.

**Čas a souběh:** Snapshot aktivního ID se čte před dalšími awaity; změnu relace řeší oddělený generační guard.

**Vykonané případy s výslovnými RAM závislostmi:** `missing-server-owner-uses-active`, `both-owner-identities-unknown-fallback-one`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-d5253e8fa7e0a431"></a>
### `RecordHistoryCubit.loadData`

**ID:** `SYMBOL-d5253e8fa7e0a431` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:517`.

```dart
Future<void> loadData()
```

Načte vybrané druhy místních událostí a publikuje společný seznam.

**Vstupy:** Aktuální období, typy, noteOnly, isSearching a DAO.

**Výsledek:** Future\<void>, následný RecordHistoryState.

**Postup a invarianty:** Emitne loading=true/error=null, zachytí from/to. Postupně awaituje zapnuté inzulin, jídla, rescue, tlak, HbA1c, váhu a volitelnou ruční glykémii. Každý řádek obalí typem a jeho časem, jídla omezí 500 nebo 5 000 podle tehdy aktuálního isSearching. Seřadí sestupně; podle aktuálního noteOnly přefiltruje a emitne items/loading=false.

**Vedlejší účinky:** Až sedm DAO čtení a emity.

**Chyby a zotavení:** Při chybě další načítání skončí a emitne error=e.toString, loading=false se zachovanými starými items. Počáteční emit je mimo try; catch nemá vlastní ochranu pozdního emit. Žádný obecný isClosed/generation/requestID guard ani mutex.

**Volající a závislosti:** Konstruktor, filtry/období, refresh Page, editory, serverové doplnění a vlastní opravy hypo.

**Čas a souběh:** from/to zachytí jednou, ale show příznaky a isSearching čte postupně po awaitech a noteOnly až na konci. Překrývající běhy mohou dokončit v opačném pořadí a starší přepsat novější seznam. Rovné časy nemají druhý řadicí klíč.

**Vykonané případy s výslovnými RAM závislostmi:** `constructor-load-settled`, `seven-types-newest-first`, `optional-glucose-dao-not-called`, `search-expands-start-and-meal-limit`, `load-error-preserves-previous-items`, `older-load-overwrites-newer-completion`, `load-attempts-emit-after-close-RAM-recorder`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-14b533c5c90caad7"></a>
### `@event:diary.compareEventNewestFirst`

**ID:** `SYMBOL-14b533c5c90caad7` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:619`.

```dart
(a, b)
```

Porovná dvě události pro sestupné řazení.

**Zdrojová vazba:** `RecordHistoryCubit.loadData.@sort:1`; stálá role `diary.compareEventNewestFirst`.

**Vstupy:** RecordItem a a b.

**Výsledek:** b.timestamp.compareTo(a.timestamp).

**Postup a invarianty:** Obrátí pořadí porovnání časů, aby novější událost stála dříve.

**Vedlejší účinky:** Sort mění pořadí právě sestaveného lokálního seznamu.

**Chyby a zotavení:** Při stejném čase vrátí 0; neporovnává typ/ID ani nevytváří vlastní stabilní pořadí.

**Volající a závislosti:** items.sort v loadData.

**Čas a souběh:** Stabilní událost diary.compareEventNewestFirst; nebere čas načtení nebo updatedAtLocal.

**Vykonané případy s výslovnými RAM závislostmi:** `seven-types-newest-first`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-77746f01280041af"></a>
### `RecordHistoryCubit.updateRescue`

**ID:** `SYMBOL-77746f01280041af` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:635`.

```dart
Future<void> updateRescue({
    required int localId,
    DateTime? timestamp,
    String? unitType,
    double? amount,
    String? note,
  })
```

Zapíše opravu léčby hypo místně a požádá o synchronizaci.

**Vstupy:** required localId; volitelně timestamp, unitType, amount a note.

**Výsledek:** Future\<void>, který končí po místním update a loadData, ne po dokončení sync.

**Postup a invarianty:** FindByLocalId přečte serverId. Companion ponechá timestamp při null jako Value.absent, ale unitType/amount/note předá jako Value i při null. Stav je pending_update jen při nenull serverId, jinak pending; přidá now. Awaituje update i loadData, pak unawaited sync s vlastními then callbacky.

**Vedlejší účinky:** Čtení a změna DAO, obnova seznamu a zahájení sync.

**Chyby a zotavení:** Nevaliduje číslo/jednotku/čas a nemá účetní guard. Chybějící řádek neodmítá explicitně, konkrétní chování update patří DAO. Selhání find/update propustí; chyba refresh se může uvnitř loadData převést na state.error a sync pak pokračuje.

**Volající a závislosti:** Legacy editor léčby hypo v Page, jeho Save tuto Future neawaituje.

**Čas a souběh:** Null timestamp znamená nezměnit, ale vynechaná amount/unitType/note znamená zapsat null. Lokální změna a sync nejsou společná transakce.

**Vykonané případy s výslovnými RAM závislostmi:** `rescue-known-server-update-status`, `rescue-null-time-absent-other-null-written`, `rescue-missing-row-not-explicitly-rejected`, `rescue-dao-failure-propagates-before-sync`, `rescue-sync-failure-logged-not-rollback`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-e6001d6a60435916"></a>
### `@event:diary.rescueUpdateSyncCompleted`

**ID:** `SYMBOL-e6001d6a60435916` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:662`.

```dart
(_)
```

Přijme úspěšné dokončení sync po opravě hypo.

**Zdrojová vazba:** `RecordHistoryCubit.updateRescue.@then:1`; stálá role `diary.rescueUpdateSyncCompleted`.

**Vstupy:** Výsledek Future sync v parametru _.

**Výsledek:** void, bez další akce.

**Postup a invarianty:** Prázdné tělo úmyslně výsledek ignoruje.

**Vedlejší účinky:** Žádné další I/O ani UI.

**Chyby a zotavení:** Žádná kontrola, že každý řádek server přijal; absence výjimky celé služby není zde rozložená po položkách.

**Volající a závislosti:** then v updateRescue.

**Čas a souběh:** Stabilní událost diary.rescueUpdateSyncCompleted; updateRescue už na tuto Future nečeká.

**Ověření:** individuální čtení současného těla a přesná syntaxe. Není zde připsán samostatný nový vykonaný případ.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-73b89a51a1c94f93"></a>
### `@event:diary.rescueUpdateSyncFailed`

**ID:** `SYMBOL-73b89a51a1c94f93` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:663`.

```dart
(e)
```

Zaloguje výjimku sync po opravě hypo.

**Zdrojová vazba:** `RecordHistoryCubit.updateRescue.@onError:1`; stálá role `diary.rescueUpdateSyncFailed`.

**Vstupy:** Chyba e z Future sync.

**Výsledek:** Výsledek debugPrint, bez další změny stavu.

**Postup a invarianty:** Vypíše pevný kontext Sync after rescue update a chybu; nevrací místní update ani neotevírá dialog.

**Vedlejší účinky:** Diagnostický log.

**Chyby a zotavení:** Nepropaguje tuto výjimku zpět již nečekajícímu UI; žádný samostatný retry nebo překlad pro uživatele.

**Volající a závislosti:** onError v then v updateRescue.

**Čas a souběh:** Stabilní událost diary.rescueUpdateSyncFailed; callback neprokazuje skutečný běh nad produkcí.

**Vykonané případy s výslovnými RAM závislostmi:** `rescue-sync-failure-logged-not-rollback`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-bc930071ea25a123"></a>
### `RecordHistoryCubit.deleteRescue`

**ID:** `SYMBOL-bc930071ea25a123` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:668`.

```dart
Future<void> deleteRescue(int localId)
```

Označí místní léčbu hypo ke smazání a spustí sync.

**Vstupy:** int localId.

**Výsledek:** Future\<void> po DAO mazání a obnovení seznamu.

**Postup a invarianty:** Awaituje markDeleted(localId), pak loadData; potom unawaited sync se samostatným úspěch/chyba callbackem.

**Vedlejší účinky:** DAO tombstone, stav a pokus o síťovou synchronizaci.

**Chyby a zotavení:** Nemá vlastní potvrzovací dialog, účetní guard nebo lokální catch DAO chyby; potvrzení vlastní Page. Výsledek serverového smazání nečeká.

**Volající a závislosti:** Potvrzení mazání léčby hypo v RecordHistoryPage.

**Čas a souběh:** Zavření dialogu v Page není důkaz dokončení této Future; pozdější chyba sync nemaže tombstone zpět.

**Vykonané případy s výslovnými RAM závislostmi:** `rescue-delete-local-id`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-e5af0b4caf78d5ec"></a>
### `@event:diary.rescueDeleteSyncCompleted`

**ID:** `SYMBOL-e5af0b4caf78d5ec` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:672`.

```dart
(_)
```

Ignoruje úspěšný návrat sync po odstranění hypo.

**Zdrojová vazba:** `RecordHistoryCubit.deleteRescue.@then:1`; stálá role `diary.rescueDeleteSyncCompleted`.

**Vstupy:** Výsledek sync v _.

**Výsledek:** void.

**Postup a invarianty:** Prázdné tělo bez změny UI či stavu.

**Vedlejší účinky:** Žádné další.

**Chyby a zotavení:** Nedává položkové potvrzení smazání ani ověřenou obnovu.

**Volající a závislosti:** then v deleteRescue.

**Čas a souběh:** Stabilní událost diary.rescueDeleteSyncCompleted; rodič čeká jen na první dvě lokální operace.

**Vykonané případy s výslovnými RAM závislostmi:** `rescue-delete-local-id`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).


<a id="symbol-bff2d8f0ac098e0a"></a>
### `@event:diary.rescueDeleteSyncFailed`

**ID:** `SYMBOL-bff2d8f0ac098e0a` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/record_history/record_history_cubit.dart:673`.

```dart
(e)
```

Zaloguje chybu sync po odstranění hypo.

**Zdrojová vazba:** `RecordHistoryCubit.deleteRescue.@onError:1`; stálá role `diary.rescueDeleteSyncFailed`.

**Vstupy:** Chyba e.

**Výsledek:** Výsledek debugPrint.

**Postup a invarianty:** Vypíše Sync after rescue delete a chybu; lokální tombstone ponechá.

**Vedlejší účinky:** Diagnostický log.

**Chyby a zotavení:** Bez vlastního snackbar/retry/rollback; další stav řeší sync fronta a její vlastní příručka.

**Volající a závislosti:** onError v then v deleteRescue.

**Čas a souběh:** Stabilní událost diary.rescueDeleteSyncFailed; nejde o zaznamenaný produkční incident.

**Vykonané případy s výslovnými RAM závislostmi:** `rescue-delete-sync-failure-logged`.

Vazba platí jen pro pojmenovanou větev a syntetické okolí uvedené v kapitole ověření. Nedokládá celé DAO, knihovní runtime, fyzické zařízení nebo server.

**Souvislosti:** [datový tok a meze souběhu](../../technika/denik-cubit.md); [přesná pravidla období, načítání a importu](../../medicina/denik-rozsahy-a-nacitani.md).
