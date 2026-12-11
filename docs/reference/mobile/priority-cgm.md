# Mobilní výběr CGM: úplná reference

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/zdravi-a-zdroje.md) · [Technické souvislosti](../../technika/priority-zdroju.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. Pravidla se ověřují nad syntetickými daty. Běh používá původní metody a výslovné náhrady prostředí, nikoli produkční účet či telefon.

## `mobile/lib/core/services/cgm_source_priority.dart` — celý modul

<a id="symbol-7057dac24a77bac9"></a>

### `CgmPriorityMode`

Identita `SYMBOL-7057dac24a77bac9`.

```dart
enum CgmPriorityMode
```

Rozlišuje výchozí výběr nejnovějšího času a přednost konkrétní identity senzoru.

**Účinky, chyby a čas:** Enum s hodnotami latest/prefer; sám nic neukládá a nezískává měření.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-00cb4f71cd6b3151"></a>

### `CgmSourcePreference`

Identita `SYMBOL-00cb4f71cd6b3151`.

```dart
class CgmSourcePreference
```

Nese režim a volitelné ID zdroje pro obrazovku, výběr vstupu i alarmovou cestu.

**Účinky, chyby a čas:** Nezměnitelná dvojice polí, výchozí latest. Konstruktor nepřezkoumává registr; normalizaci provádějí čtecí metody.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-c60ec774f5188f73"></a>

### `CgmSourcePreference.new`

Identita `SYMBOL-c60ec774f5188f73`.

```dart
const CgmSourcePreference({
    this.mode = CgmPriorityMode.latest,
    this.preferredId,
  })
```

Vytvoří hodnotový objekt z mode (default latest) a preferredId (default null).

**Účinky, chyby a čas:** Bez vedlejších účinků a validace ID. I neznámé neprázdné ID s prefer vytvoří isLatest=false.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-d94c02802d46da76"></a>

### `CgmSourcePreference.isLatest`

Identita `SYMBOL-d94c02802d46da76`.

```dart
bool get isLatest
```

Vrátí true pro jiný režim než prefer, chybějící ID nebo prázdné ID.

**Účinky, chyby a čas:** Přesná kontrola null/empty; neověřuje, zda ID existuje v registru. Používá ji serializace, selector i výzva.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-0354cca0c606f2dd"></a>

### `CgmSourcePreference.preferredLabel`

Identita `SYMBOL-0354cca0c606f2dd`.

```dart
  String? get preferredLabel
```

Přeloží známé preferované ID katalogu na Libre, Dexcom nebo Syai; pro latest nebo neznámé ID vrátí null. Syai zde znamená přesné ID syai. Změnil se sdílený katalog, tělo getteru zůstalo stejné; nejde o kontrolu připojení.

**Účinky, chyby a čas:** Pro latest nevrací popisek ani při přítomném zbytkovém preferredId. Bez zápisu.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-1ee16f571d906144"></a>

### `CgmSourcePreference.toJson`

Identita `SYMBOL-1ee16f571d906144`.

```dart
  Map<String, dynamic> toJson()
```

Vrací mapu pro podklíč cgm profilových preferencí: mode a pouze při přednosti také preferred.

**Účinky, chyby a čas:** Latest serializuje bez preferred; může tak mít shodný JSON s jiným syrovým objektem, který se podle == liší.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-1a496187a05fa358"></a>

### `CgmSourcePreference.fromJson`

Identita `SYMBOL-1a496187a05fa358`.

```dart
  static CgmSourcePreference fromJson(Object? raw)
```

Přijme mapu, přesný režim prefer a otrimované řetězcové ID známé registru; ostatní vstupy vrací jako defaults.

**Účinky, chyby a čas:** Neznámý režim, chybějící ID, typ mimo String nebo neznámý zdroj nezachová. Čistý parser neukládá.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-971c0c8d92c98de5"></a>

### `CgmSourcePreference.load`

Identita `SYMBOL-971c0c8d92c98de5`.

```dart
  static Future<CgmSourcePreference> load([SharedPreferences? prefs])
```

Načte dvě místní předvolby ze zadaných prefs nebo společné instance a vrátí rozpoznanou prioritu.

**Účinky, chyby a čas:** Na rozdíl od fromJson neodstraňuje mezery ID; neznámé ID a každá zachycená chyba vedou na defaults. Neprovádí reload a neměří čerstvost.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-f6c8a6536d11df3d"></a>

### `CgmSourcePreference.save`

Identita `SYMBOL-f6c8a6536d11df3d`.

```dart
Future<void> save([SharedPreferences? prefs])
```

Zapíše mode a pak preferované ID; při latest druhý klíč odstraní.

**Účinky, chyby a čas:** Dva po sobě jdoucí awaity nejsou atomická transakce. Výjimky se šíří, bool úspěchu jednotlivého zápisu se nekontroluje; ochranný pending marker zajišťuje nadřazený synchronizátor.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-cef9b6b98483c604"></a>

### `CgmSourcePreference.==`

Identita `SYMBOL-cef9b6b98483c604`.

```dart
@override
  bool operator ==(Object other)
```

Porovná typ objektu, syrový mode a preferredId.

**Účinky, chyby a čas:** Nekanonizuje podle isLatest ani JSON; latest s nadbytečným ID se nerovná defaults. Tuto rovnost používá potvrzení odeslání.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-d8726f36430c6fe7"></a>

### `CgmSourcePreference.hashCode`

Identita `SYMBOL-d8726f36430c6fe7`.

```dart
@override
  int get hashCode
```

Složí hash ze stejných dvou polí jako rovnost.

**Účinky, chyby a čas:** Určeno pro hodnotový objekt v běhu programu; není trvalou identitou profilu ani zdroje.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-16b121006b2dc5c1"></a>

### `CgmCandidate`

Identita `SYMBOL-16b121006b2dc5c1`.

```dart
class CgmCandidate
```

Nese nejnovější kandidátní glykémii jedné identity senzoru včetně původního zdrojového štítku.

**Účinky, chyby a čas:** value je mmol/l, timestamp okamžik měření. Tento nosič neověřuje fyziologický rozsah, konečnost ani stáří.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-7781f0912c616c8d"></a>

### `CgmCandidate.new`

Identita `SYMBOL-7781f0912c616c8d`.

```dart
const CgmCandidate({
    required this.sourceId,
    required this.label,
    required this.value,
    required this.timestamp,
    this.rawSource = '',
  })
```

Převezme sourceId, label, value v mmol/l a timestamp; rawSource je nepovinný prázdný řetězec.

**Účinky, chyby a čas:** Nezískává data ani je nekopíruje do DB. Bez validace a bez síťových účinků.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-ade6b50c5ad1a3a0"></a>

### `CgmDiscrepancy`

Identita `SYMBOL-ade6b50c5ad1a3a0`.

```dart
class CgmDiscrepancy
```

Uchovává dva vybrané kandidáty označené vyšší a nižší pro informační neshodu.

**Účinky, chyby a čas:** Vlastní prahy vyhodnocuje detectDiscrepancy; konstrukce sama pořadí ani práh nekontroluje.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-be7fbfa43de7b549"></a>

### `CgmDiscrepancy.new`

Identita `SYMBOL-be7fbfa43de7b549`.

```dart
const CgmDiscrepancy({required this.higher, required this.lower})
```

Sestaví nosič z předaného higher a lower.

**Účinky, chyby a čas:** Odkazuje na původní kandidáty; nenormalizuje, který má vyšší hodnotu.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-40f1b5e289614cac"></a>

### `CgmDiscrepancy.delta`

Identita `SYMBOL-40f1b5e289614cac`.

```dart
double get delta
```

Vrací higher.value minus lower.value v mmol/l, zaokrouhlené přes toStringAsFixed(2) a double.parse.

**Účinky, chyby a čas:** Zaokrouhlení probíhá až na výstupu. detectDiscrepancy tuto zaokrouhlenou hodnotu současného vítěze používá také v dalším porovnání kandidátů.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-1633161473d5dabc"></a>

### `CgmSelection`

Identita `SYMBOL-1633161473d5dabc`.

```dart
class CgmSelection
```

Výsledek pro obrazovku sdružuje chosen, seznam perSource, informaci o ústupu a případnou neshodu.

**Účinky, chyby a čas:** Chybějící chosen znamená bez hodnoty. perSource nemá filtr čerstvosti; výsledek sám neprokazuje použitelnost pro dávku či alarm.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-439731d74596b28e"></a>

### `CgmSelection.new`

Identita `SYMBOL-439731d74596b28e`.

```dart
const CgmSelection({
    this.chosen,
    this.perSource = const <CgmCandidate>[],
    this.fellBack = false,
    this.fellBackFrom,
    this.discrepancy,
  })
```

Uloží nepovinného kandidáta, seznam a stavové příznaky; default je prázdný výběr.

**Účinky, chyby a čas:** Seznam není obranně kopírovaný ani validovaný. Konstruktor nevynucuje soulad fellBack a fellBackFrom.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-495baccfc9d582ab"></a>

### `CgmSelection.fellBackFromLabel`

Identita `SYMBOL-495baccfc9d582ab`.

```dart
  String? get fellBackFromLabel
```

Převede ID zdroje, od kterého se ustoupilo, přes společný registr.

**Účinky, chyby a čas:** Neznámé nebo chybějící ID dává null; vlastní fellBack se při převodu znovu netestuje.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-7eb55303dbbfea2a"></a>

### `CgmSelection.value`

Identita `SYMBOL-7eb55303dbbfea2a`.

```dart
double? get value
```

Vrátí chosen.value v mmol/l nebo null při prázdném výběru.

**Účinky, chyby a čas:** Nula se nezaměňuje za chybějící výsledek. Bez vedlejších účinků.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-2d235734aa9cca6d"></a>

### `CgmAlarmSelection`

Identita `SYMBOL-2d235734aa9cca6d`.

```dart
class CgmAlarmSelection
```

Předává alarmovým volajícím řadu vybraného senzoru, stav přechodu a případně samostatné řady více čerstvých senzorů.

**Účinky, chyby a čas:** Výběr sám neodesílá oznámení. sourceId=null znamená prázdno nebo kompatibilní nespecifikovanou řadu podle obsahu series; následují další brány.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-3c5d1d362bd9ef2f"></a>

### `CgmAlarmSelection.new`

Identita `SYMBOL-3c5d1d362bd9ef2f`.

```dart
const CgmAlarmSelection({
    this.sourceId,
    this.series = const <CgmRowLike>[],
    this.fellBack = false,
    this.fellBackFrom,
    this.freshSeriesBySource = const <String, List<CgmRowLike>>{},
  })
```

Uloží sourceId, series, fellBack a mapu freshSeriesBySource, vše s prázdnými výchozími hodnotami.

**Účinky, chyby a čas:** Neověřuje čas, seřazení ani čerstvost dodané mapy. Správnou strukturu sestavuje selectForAlarm.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-a2cba03014d04cb4"></a>

### `CgmAlarmSelection.evaluatesAll`

Identita `SYMBOL-a2cba03014d04cb4`.

```dart
  bool get evaluatesAll
```

Rozhodne, zda mapa freshSeriesBySource obsahuje aspoň dva klíče.

**Účinky, chyby a čas:** Nezkoumá délky jednotlivých řad; při ruční konstrukci mohou být prázdné. Selector do ní běžně ukládá jen neprázdné řady.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-ebde7f2b5044926d"></a>

### `CgmAlarmSelection.allFreshSources`

Identita `SYMBOL-ebde7f2b5044926d`.

```dart
  List<String> get allFreshSources
```

Vrátí klíče mapy více zdrojů, jinak prázdný seznam.

**Účinky, chyby a čas:** Pořadí vychází z vložení do mapy; nejde o řazení podle glykémie.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-dfe71c18bc7419d2"></a>

### `CgmAlarmSelection.seriesFor`

Identita `SYMBOL-dfe71c18bc7419d2`.

```dart
  List<CgmRowLike> seriesFor(String? candidateSourceId)
```

V režimu více zdrojů vrátí řadu požadovaného ID, pokud existuje; jinak hlavní series.

**Účinky, chyby a čas:** Neznámé/null ID zde nevrací automaticky prázdno. Volající musí nejprve správně zvolit identitu a respektovat drivesAlarm.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-5711f25b953d1bed"></a>

### `CgmAlarmSelection.alarmTargets`

Identita `SYMBOL-5711f25b953d1bed`.

```dart
  List<CgmAlarmSelection> get alarmTargets
```

Připraví jednotlivé výběry pro cyklus vyhodnocení: bez vícezdrojového režimu vrátí [this], jinak každý neprázdný zdroj zvlášť.

**Účinky, chyby a čas:** Více výběrů řadí sestupně podle nejnovější hodnoty, takže nejnižší se zpracuje poslední. Původní seznamy zachová; nevydává samotné alarmy.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-6755736db8e6e977"></a>

### `CgmAlarmSelection.alarmTargets.@sort:1`

Identita `SYMBOL-6755736db8e6e977`.

```dart
(a, b)
```

Porovnává první hodnoty dvou neprázdných alarmových řad sestupně.

**Účinky, chyby a čas:** Volá Dart sort nad novým seznamem výběrů; shodná hodnota nemá další pomocné pořadí.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-05e0f06081f59302"></a>

### `CgmAlarmSelection.newest`

Identita `SYMBOL-05e0f06081f59302`.

```dart
  CgmRowLike? get newest
```

Vrátí první bod series nebo null u prázdné řady.

**Účinky, chyby a čas:** Důvěřuje již seřazenému vstupu; nevyhledává maximum timestamp při každém čtení.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-46acdbe538a343bb"></a>

### `CgmAlarmSelection.label`

Identita `SYMBOL-46acdbe538a343bb`.

```dart
  String? get label
```

Převede sourceId na popisek v registru.

**Účinky, chyby a čas:** Pro kompatibilní null a neznámou identitu vrátí null; nebere popisek z jednotlivého řádku.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-82296e14a47a98ed"></a>

### `CgmAlarmSelection.fellBackFromLabel`

Identita `SYMBOL-82296e14a47a98ed`.

```dart
  String? get fellBackFromLabel
```

Převede původně preferovanou identitu ústupu na popisek.

**Účinky, chyby a čas:** Neznámé ID vrací null. Getter žádný ústup nevyvolává.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-48d985621fd7b913"></a>

### `CgmAlarmSelection.drivesAlarm`

Identita `SYMBOL-48d985621fd7b913`.

```dart
  bool drivesAlarm(String? candidateSourceId)
```

Povolí kandidáta shodného s vybraným ID, všechny klíče vícezdrojové mapy nebo libovolného kandidáta při sourceId=null.

**Účinky, chyby a čas:** V kompatibilní větvi propouští i neznámé ID, aby výběr sám nezablokoval navazující starší cestu. Vrácené true není potvrzení, že projdou prahy, stáří či brána opakování.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-448a9f284ab5ad7f"></a>

### `CgmPriorityPromptMode`

Identita `SYMBOL-448a9f284ab5ad7f`.

```dart
enum CgmPriorityPromptMode
```

Popisuje tři stavy otázky na hlavní senzor: hidden, ask a reminder.

**Účinky, chyby a čas:** Enum nenese samostatné přijetí volby Automaticky. Výslovné latest a nenastaveno jsou pro rozhodování stejné.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-b9f981359a5a115f"></a>

### `CgmPriorityPrompt`

Identita `SYMBOL-b9f981359a5a115f`.

```dart
class CgmPriorityPrompt
```

Sdružuje čisté rozhodování výzvy a ukládání jejího odložení na 24 hodin.

**Účinky, chyby a čas:** Samo nevytváří systémový budík ani notifikaci. Změna priority pro server má jít přes CgmPriorityServerSync ve volajícím.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-6003be49e29a2e85"></a>

### `CgmPriorityPrompt._`

Identita `SYMBOL-6003be49e29a2e85`.

```dart
const CgmPriorityPrompt._()
```

Zabraňuje běžnému vytváření instance třídy se statickými pravidly.

**Účinky, chyby a čas:** Soukromý bezstavový konstruktor; nevyvolává se v dokumentačních scénářích.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-d0431e6e6482ce1d"></a>

### `CgmPriorityPrompt.knownSources`

Identita `SYMBOL-d0431e6e6482ce1d`.

```dart
  static List<String> knownSources(Iterable<String> freshSourceIds)
```

Z dodaných ID vrátí jedinečné identity známé katalogu v pořadí prvního výskytu.

**Účinky, chyby a čas:** Čerstvost vstupních ID již musí určit volající. Neznámé ID a opakování se zahodí.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-138ae63eed964b56"></a>

### `CgmPriorityPrompt.decide`

Identita `SYMBOL-138ae63eed964b56`.

```dart
  static CgmPriorityPromptMode decide({
    required CgmSourcePreference preference,
    required Iterable<String> freshSourceIds,
    DateTime? snoozedUntil,
    required DateTime now,
  })
```

Skryje výzvu při konkrétní prioritě nebo méně než dvou známých zdrojích; při nevypršelém odkladu vrátí reminder, jinak ask.

**Účinky, chyby a čas:** now a snoozedUntil jsou okamžiky; rovnost konce odkladu už dovoluje ask. Bez zápisu a bez čekání.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-252de22d89715b28"></a>

### `CgmPriorityPrompt.loadSnoozedUntil`

Identita `SYMBOL-252de22d89715b28`.

```dart
  static DateTime? loadSnoozedUntil(SharedPreferences prefs)
```

Načte kladný epochový čas v milisekundách a vrátí DateTime.

**Účinky, chyby a čas:** Chybějící, nekladný, příliš velký čas nebo chyba preferences vrací null. Metoda sama nevynucuje budoucí platnost.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-d3a637671d67f271"></a>

### `CgmPriorityPrompt.snooze`

Identita `SYMBOL-d3a637671d67f271`.

```dart
  static Future<void> snooze(SharedPreferences prefs, {DateTime? now})
```

Uloží čas now (nebo aktuální čas) plus přesně 24 hodin.

**Účinky, chyby a čas:** Jedná se o trvání, ne další místní kalendářní den včetně případné změny letního času. Chybu zápisu nepotlačuje.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-f006e692c9d6e82b"></a>

### `CgmPriorityPrompt.choose`

Identita `SYMBOL-f006e692c9d6e82b`.

```dart
  static Future<CgmSourcePreference> choose(
    SharedPreferences prefs,
    String sourceId,
  )
```

Vytvoří a uloží prefer zdroje a poté odstraní odklad otázky; vrátí vzniklou prioritu.

**Účinky, chyby a čas:** ID neověřuje proti registru. Bez serverového PUT a pending markeru; hlavní UI dnes používá vyšší synchronizační cestu. Výjimka uprostřed může ponechat částečný zápis.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-e94c9bd1b168a743"></a>

### `CgmRowLike`

Identita `SYMBOL-e94c9bd1b168a743`.

```dart
class CgmRowLike
```

Minimální vstup selektoru: syrový source, value v mmol/l, timestamp a příznak kalibrace.

**Účinky, chyby a čas:** Neobsahuje uživatele, DB ID ani příznak smazání. Tyto filtry musejí provést volající při výběru vstupů.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-ca432bd2ba5cf19f"></a>

### `CgmRowLike.new`

Identita `SYMBOL-ca432bd2ba5cf19f`.

```dart
const CgmRowLike({
    required this.source,
    required this.value,
    required this.timestamp,
    this.isCalibration = false,
  })
```

Zabalí předané měření pro čistou rozhodovací logiku; isCalibration je výchozí false.

**Účinky, chyby a čas:** Bez kopírování databáze, číselné validace či přepočtu jednotek.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-30c88fae02c0d4e9"></a>

### `CgmSourceSelector`

Identita `SYMBOL-30c88fae02c0d4e9`.

```dart
class CgmSourceSelector
```

Jediný zde popsaný mobilní modul pro výběr kandidáta a řad alarmových zdrojů.

**Účinky, chyby a čas:** Vstupní data nesbírá. Odděluje screen select, alarmový filtr budoucnosti, seskupení řad a informační rozpor; viz výpočtová karta.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-aaefaa50862b3bc5"></a>

### `CgmSourceSelector._`

Identita `SYMBOL-aaefaa50862b3bc5`.

```dart
const CgmSourceSelector._()
```

Uzavírá konstrukci statického selektoru.

**Účinky, chyby a čas:** Bez stavu a bez vykonání v izolovaných kontrolách.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-af6bab7edc59b554"></a>

### `CgmSourceSelector.candidates`

Identita `SYMBOL-af6bab7edc59b554`.

```dart
  static List<CgmCandidate> candidates(Iterable<CgmRowLike> rows)
```

Vynechá kalibrace a neznámé štítky; pro každou identitu katalogu ponechá striktně nejnovější měření a vrátí je v pořadí katalogu.

**Účinky, chyby a čas:** Při shodném čase vyhraje první vstupní řádek. Mapuje přesný katalog Libre/Dexcom/Syai; syai_app patří Syai, historické juggluco_bridge zůstává aliasem Libre. Stáří a budoucnost zde nefiltruje. Nová podpora pochází ze sdíleného katalogu, tělo tohoto selectoru se tím nemění; [katalog není kontrola živosti](../../technika/priority-zdroju.md#katalog-rodina-zivost).

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-ededbe5853e4b9de"></a>

### `CgmSourceSelector.candidates.@sort:1`

Identita `SYMBOL-ededbe5853e4b9de`.

```dart
(a, b)
```

Uspořádá kandidáty podle indexu identity v CgmSourceRegistry.catalog.

**Účinky, chyby a čas:** Stabilizuje pořadí obrazovky; hypotetické ID mimo mapu má náhradní index 99. Nesortuje podle hodnoty.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-4e693e96b8c3e736"></a>

### `CgmSourceSelector.select`

Identita `SYMBOL-4e693e96b8c3e736`.

```dart
  static CgmSelection select(
    Iterable<CgmRowLike> rows, {
    CgmSourcePreference preference = CgmSourcePreference.defaults,
    DateTime? now,
  })
```

Z kandidátů zvolí nejnovější čas; konkrétní preferovaný senzor mu dá přednost, pokud jeho stáří není větší než 15 minut.

**Účinky, chyby a čas:** Rovnost 15 minut je přijatá. Budoucí timestamp projde bez horní meze. Chybějící/starý preferovaný nastaví fellBack, ale při jediném starém senzoru může chosen zůstat právě on. Žádný známý kandidát dává empty.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-14c2b5cd4b2fe648"></a>

### `CgmSourceSelector.selectForAlarm`

Identita `SYMBOL-14c2b5cd4b2fe648`.

```dart
  static CgmAlarmSelection selectForAlarm(
    Iterable<CgmRowLike> rows, {
    CgmSourcePreference preference = CgmSourcePreference.defaults,
    DateTime? now,
  })
```

Odstraní body pozdější než now+2 min, zavolá select a sestaví oddělené seřazené řady pro alarmy.

**Účinky, chyby a čas:** Při latest a aspoň dvou čerstvých známých zdrojích přidá obě řady; čerstvost platí pro jejich poslední bod, nikoli celou historii. Explicitní prefer používá jeden zdroj. Při absenci známé identity vrací všechny nekalibrační nebudoucí řádky jako legacy bez deduplikace. Samotný selector může vrátit i staré body; další brány zůstávají nezbytné.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-0422367d11bd4f3f"></a>

### `CgmSourceSelector.selectForAlarm.@sort:1`

Identita `SYMBOL-0422367d11bd4f3f`.

```dart
(a, b)
```

Seřadí kompatibilní legacy řadu od nejnovějšího timestamp.

**Účinky, chyby a čas:** Shodné časy nededuplikuje a druhý klíč neporovnává. Nejde o sort jednotlivých známých senzorů.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-5660b06e5a31ce7a"></a>

### `CgmSourceSelector._seriesBySource`

Identita `SYMBOL-5660b06e5a31ce7a`.

```dart
  static Map<String, List<CgmRowLike>> _seriesBySource(
    Iterable<CgmRowLike> rows,
  )
```

Seskupí známé nekalibrační body podle identity a odstraní duplicitní epochové milisekundy v rámci každého zdroje.

**Účinky, chyby a čas:** První vstup s danou milisekundou zůstane; dvě různá mikrosekundová razítka mohou splynout. Každou výslednou řadu seřadí od nejnovějšího času, bez čerstvostního filtru.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-5f71af4490e36e0f"></a>

### `CgmSourceSelector._seriesBySource.@sort:1`

Identita `SYMBOL-5f71af4490e36e0f`.

```dart
(a, b)
```

Seřadí jednu už deduplikovanou řadu sestupně podle timestamp.

**Účinky, chyby a čas:** Mění jen nově vytvořený seznam daného zdroje; nemíchá řady senzorů.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-7df3c36e11cc10df"></a>

### `CgmSourceSelector.detectDiscrepancy`

Identita `SYMBOL-7df3c36e11cc10df`.

```dart
  static CgmDiscrepancy? detectDiscrepancy(
    List<CgmCandidate> perSource, {
    DateTime? now,
  })
```

Porovná páry čerstvých kandidátů vzdálené nejvýše 10 minut a označí rozdíl aspoň max(1,7 mmol/l; 15 % nižší hodnoty).

**Účinky, chyby a čas:** Přijímá stáří od −2 do +15 minut včetně. Při výběru dalšího největšího rozporu porovnává neopracovaný delta s již zaokrouhleným worst.delta. Žádná kontrola konečnosti/rozsahu hodnot; nejde o klinickou validaci přesnosti senzoru.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.

<a id="symbol-b5e6005a1bcf665c"></a>

### `CgmSourceSelector.detectDiscrepancy.@where:1`

Identita `SYMBOL-b5e6005a1bcf665c`.

```dart
(c)
```

Propustí kandidáta se stářím nejvýše 15 minut a nejméně −2 minuty proti společnému now.

**Účinky, chyby a čas:** Obě hranice jsou inkluzivní. Časová filtrace je oddělená od vzdálenosti páru a rozdílu glykémií.

**Návaznosti a ověření:** Kontext: [výběr CGM a jeho hranice](../../medicina/volba-cgm.md), [uložení priority](../../technika/priority-zdroju.md). Celý původní modul čten; cílené větve mají důkaz v dokumentačním ověření priorit zdrojů, nikoli zkoušku doručení alarmu.
