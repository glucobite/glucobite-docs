# Přehled: události, datové nosiče a stav

[Reference](../README.md) · [Souvislý technický výklad](../../technika/dashboard-udalosti-a-stav.md) · [Obsluha DashboardBloc](dashboard-bloc.md) · [Uživatelský Přehled](../../uzivatel/prehled.md)

Dva úplné datové moduly obsahují 37 vlastních evidovaných jednotek: 20 tříd událostí včetně abstraktního základu, jejich 11 explicitních konstruktorů, enum stavu, dvě stavové třídy se dvěma konstruktory a `copyWith`. Pole jsou popsána pod skutečnými vlastníky; implicitní konstruktor prázdné události není samostatně vymyšlená funkce.

Vytvořit událost znamená vytvořit objekt. Až její předání blocu a obsluha mohou změnit stav, spustit DB dotaz nebo síť. Stavové třídy samy nic takového neprovádějí. Všechny příklady jsou **NOT_EXECUTED**, ručně odvozené ze zdroje; nebyla spuštěna aplikace, DB, síť, zařízení, alarm ani výpočet dávky. Přijaté algoritmy blocu jsou jen omezeným kontextem, nikoli nově uzavřenou revizí celku.

<a id="pole-stavu"></a>
## Úplná pole `DashboardState`

Všechna pole jsou `final`, ale reference na dodaný seznam nebo objekt se nekopíruje do nezávislé hluboké kopie. `const []` default není příslibem neměnnosti seznamu dodaného callerem. Constructor nevynucuje vzájemnou konzistenci, například prázdné vstupy mohou mít výchozí zónu `inRange`.

| Pole | Typ | Výchozí hodnota | Význam a meze |
|---|---|---|---|
| `status` | `DashboardStatus` | `DashboardStatus.loading` | Prezentační stav loading/loaded/error; konstruktor nesleduje operace. |
| `currentGlucose` | `GlucoseReading?` | `null` | Hlavní vybrané nebo poslední známé měření; chybění není glykémie0. |
| `trend` | `GlucoseTrend` | `GlucoseTrend.unknown` | Vizuální šipka; unknown není stabilní trend. |
| `chartReadings` | `List<GlucoseReading>` | `const []` | Řada pro graf; interval určuje producent, nikoli komentář last3h. |
| `zone` | `GlucoseZone` | `GlucoseZone.inRange` | Barvová klasifikace, default není důkaz naměřené hodnoty v rozmezí. |
| `freshSourceReadings` | `List<CgmSourceReading>` | `const []` | Snapshot pro více zdrojů; název nevynucuje čerstvost. |
| `tir` | `TirResult` | `const TirResult(inRange: 0, belowRange: 0, aboveRange: 0)` | Přijatý výsledek pro okno; nuly bez dat nejsou doložené 0% měřeného dne. |
| `stats` | `QuickStats` | `const QuickStats(average: 0, min: 0, max: 0, count: 0)` | Souhrn; count0 odlišuje počáteční nuly od skutečných měření. |
| `recentMeals` | `List<MealEventEntity>` | `const []` | Převzatý seznam jídel, bez vlastní kopie nebo datumového filtru. |
| `recentDoses` | `List<InsulinDoseRow>` | `const []` | Převzaté dávky pro značky, odděleně od iob čísla. |
| `isOnline` | `bool` | `true` | Převzatá konektivita; default neprovádí serverový probe. |
| `isSyncing` | `bool` | `false` | Probíhání syncu, ne výsledek posledního běhu. |
| `isMockMode` | `bool` | `false` | Příznak režimu; samotný import mock typů nespouští generátor. |
| `isDataStale` | `bool` | `false` | Prezentační stáří vypočítává caller; default bez currentGlucose není důkaz čerstvých dat. |
| `cgmSourceWarning` | `String?` | `null` | Volitelný text pruhu, nepřítomnost není úplná diagnostika všech služeb. |
| `cgmSource` | `String` | `''` | Popisek/původ hlavní hodnoty; prázdný není automaticky mock. |
| `hasLluConnection` | `bool` | `false` | Převzatý Libre příznak, ne nezávislý test příchozího měření. |
| `hasAnyData` | `bool` | `false` | Informace o dostupném vstupu; nezaměnit s currentGlucose ponechaným ze staršího stavu. |
| `selectedHours` | `int` | `3` | Zvolený počet hodin zobrazení; konstruktor neomezuje na3/12/24. |
| `targetLow` | `double` | `3.9` | Kanonický dolní cíl mmol/L pro prezentaci zón a vstup metrik. |
| `targetHigh` | `double` | `10.0` | Kanonický horní cíl mmol/L; nevynucuje vztah k low. |
| `nextAppointmentAt` | `DateTime?` | `null` | Volitelný termín kontroly; DTO neparsuje ani neplánuje připomínku. |
| `cgmSmoothingEnabled` | `bool` | `true` | Vizuální vyhlazování grafu, ne úprava původního měření v DB. |
| `iob` | `double` | `0.0` | Převzatý odhad aktivního inzulinu U, nikoli dávka k aplikaci. |
| `iobParametryNenactene` | `bool` | `false` | Samostatná informace o nenačtených parametrech; číslo0 ji nenahrazuje. |
| `korekcniCilProfil` | `double?` | `null` | Profilový korekční cíl mmol/L; null je dostupnost, ne cíl0. |
| `rychlostProUpozorneni` | `double?` | `null` | Vizuální vstup korekčního upozornění mmol/L/min; null=neznáme,0 je hodnota. |
| `hrTimeline` | `List<HRDataPoint>` | `const []` | Časová řada tepu podle importovaného kontraktu, ne nové čtení senzoru. |
| `garminCIQ` | `GarminCIQData?` | `null` | Volitelný Garmin snapshot; metriky mají vlastní časy v modelu. |
| `syncPartialFailure` | `bool` | `false` | Převzatá informace o posledním výsledku syncu. |
| `syncFailedDomainCount` | `int` | `0` | Počet selhaných domén, nikoli počet řádků. |
| `syncBlockedCount` | `int` | `0` | Počet blokovaných položek; nenese jejich obsah. |
| `cgmDiscrepancy` | `CgmDiscrepancy?` | `null` | Volitelný výsledek porovnání zdrojů; konstruktor rozdíl nepočítá. |
| `cgmPreferenceFellBack` | `bool` | `false` | Příznak použití náhradního zdroje, u copyWith spojený s popiskem. |
| `cgmPreferenceFellBackFrom` | `String?` | `null` | Popisek preferovaného zdroje pro fallback; samotný text nerozhoduje výběr. |
| `errorMessage` | `String?` | `null` | Volitelný chybový text; copyWith jej přebírá přímo a může smazat. |

## Rozcestník jednotek

- [`DashboardEvent`](#symbol-7aea3a294aaa3952)
- [`DashboardStarted`](#symbol-1edddee59fd091f5)
- [`DashboardCgmUpdated`](#symbol-f660b5a5ef3e38f8)
- [`DashboardCgmUpdated.new`](#symbol-378c3716e8b8628d)
- [`DashboardDbReadingsUpdated`](#symbol-f3705fde4a7dc292)
- [`DashboardDbReadingsUpdated.new`](#symbol-a0b1390ca6451581)
- [`DashboardMealsUpdated`](#symbol-8cadda28dcdd01ba)
- [`DashboardMealsUpdated.new`](#symbol-92926e5bcff8ce49)
- [`DashboardSyncStatusChanged`](#symbol-b707b7a84ad26d5e)
- [`DashboardSyncStatusChanged.new`](#symbol-a97b7e0a880e21ea)
- [`DashboardSyncOutcomeChanged`](#symbol-f8251edd38ee5734)
- [`DashboardSyncOutcomeChanged.new`](#symbol-6ae11edf9b3836e2)
- [`DashboardConnectivityChanged`](#symbol-98fd5d3ed8b966a9)
- [`DashboardConnectivityChanged.new`](#symbol-1f227b13f910dd70)
- [`DashboardRefreshRequested`](#symbol-3cf34377fe48220a)
- [`DashboardPeriodChanged`](#symbol-9fc5e11d1eb8493e)
- [`DashboardPeriodChanged.new`](#symbol-804bbedbe76ee1c9)
- [`DashboardIobUpdated`](#symbol-20833a92a811bad0)
- [`DashboardIobUpdated.new`](#symbol-59861e82994a3d6d)
- [`DashboardDosesUpdated`](#symbol-3a9dd850f88b169a)
- [`DashboardDosesUpdated.new`](#symbol-dff6fdc284c19c82)
- [`DashboardSettingsUpdated`](#symbol-9d8325c89c10bdc7)
- [`DashboardStalenessTick`](#symbol-c7d76c63c3e6fa56)
- [`DashboardCgmSourceCheckRequested`](#symbol-a1ba2bdf09365726)
- [`DashboardHRTimelineUpdated`](#symbol-b5a31f35cd4cd113)
- [`DashboardHRTimelineUpdated.new`](#symbol-f380ca29a7ec851a)
- [`DashboardGarminCIQUpdated`](#symbol-6a32cb6d45e914f2)
- [`DashboardGarminCIQUpdated.new`](#symbol-bd26ddb8e70d75c6)
- [`DashboardGarminCIQRefreshRequested`](#symbol-8d089185100576ab)
- [`DashboardForegroundPaused`](#symbol-391a658d27445131)
- [`DashboardForegroundResumed`](#symbol-12938f997cb371e9)
- [`DashboardStatus`](#symbol-e6fdfcd44ee5b144)
- [`CgmSourceReading`](#symbol-9c8bb0e151c18930)
- [`CgmSourceReading.new`](#symbol-2ae04ef8fc2c9ac5)
- [`DashboardState`](#symbol-d3033614a9234f10)
- [`DashboardState.new`](#symbol-2fc8ed3ac2f47870)
- [`DashboardState.copyWith`](#symbol-7b5fa28c2a7b08f3)

<a id="symbol-7aea3a294aaa3952"></a>
## `DashboardEvent`

**ID:** `SYMBOL-7aea3a294aaa3952` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:6–6`.

```dart
abstract class DashboardEvent {}
```

**Účel:** Poskytuje abstraktní společný typ událostí Přehledu.

**Vstupy a typy:** Žádný vlastní payload; abstraktní základ.

**Výstup:** Typ události DashboardEvent.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha konkrétního podtypu mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Sám nic nedispečuje ani neukládá.

**Chyby a meze:** Není sealed a neobsahuje dispatch, validaci nebo účetní generaci.

**Volající a návaznosti:** DashboardBloc přijímá podtypy jako vstup svého Bloc.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Zkusí se chápat DashboardEvent jako hotový požadavek na sync.

**Očekávaný výsledek podle zdroje:** Je pouze abstraktní typ; bez konkrétního podtypu a add nevznikne síťová operace.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-1edddee59fd091f5"></a>
## `DashboardStarted`

**ID:** `SYMBOL-1edddee59fd091f5` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:9–9`.

```dart
class DashboardStarted extends DashboardEvent {}
```

**Účel:** Označí požadavek na úvodní sestavení stavu a odběrů.

**Vstupy a typy:** Žádný vlastní payload; prázdný podtyp základní události.

**Výstup:** Typ události DashboardStarted.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha _onStarted mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler načítá počáteční data a zakládá odběry/timery; objekt sám to neprovádí.

**Chyby a meze:** Neobsahuje pojistku proti opakovanému add; existující bloc není obecně idempotentní inicializátor.

**Volající a návaznosti:** DashboardPage vytváří bloc a přidává jej kaskádou po konstrukci. Registrace `on<DashboardStarted>` směřuje na _onStarted.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se DashboardStarted(), ale nepřidá se do blocu.

**Očekávaný výsledek podle zdroje:** Nevznikne žádný odběr, DB dotaz nebo síťový sync.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-f660b5a5ef3e38f8"></a>
## `DashboardCgmUpdated`

**ID:** `SYMBOL-f660b5a5ef3e38f8` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:12–15`.

```dart
class DashboardCgmUpdated extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `reading` | `GlucoseReading` | required positional; value mmol/L, timestamp měření |

**Účel:** Přenese jednu živou hodnotu glykémie.

**Vstupy a typy:** reading: GlucoseReading (required positional; value mmol/L, timestamp měření)

**Výstup:** Typ události DashboardCgmUpdated.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onCgmUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler může změnit hlavní číslo, zónu a příznaky; při čerstvé preferované jiné rodině může návrat přeskočit emit.

**Chyby a meze:** Objekt nekontroluje stáří nebo zdroj reading; není společným push adaptérem všech senzorů.

**Volající a návaznosti:** LibreLinkUpService.glucoseStream listener v blocu; komentář mock není skutečný dnešní producent. Registrace `on<DashboardCgmUpdated>` směřuje na _onCgmUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Zabalí se syntetické reading s hodnotou 7.2 a časem t.

**Očekávaný výsledek podle zdroje:** Událost nese stejný objekt reading; nevytvoří nebo neuloží další měření.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-378c3716e8b8628d"></a>
## `DashboardCgmUpdated.new`

**ID:** `SYMBOL-378c3716e8b8628d` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:14–14`.

```dart
DashboardCgmUpdated(this.reading);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardCgmUpdated(GlucoseReading reading);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `reading` | `GlucoseReading` | required positional; value mmol/L, timestamp měření |

**Účel:** Vytvoří datový nosič: přenese jednu živou hodnotu glykémie.

**Vstupy a typy:** reading: GlucoseReading (required positional; value mmol/L, timestamp měření)

**Výstup:** DashboardCgmUpdated se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onCgmUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler může změnit hlavní číslo, zónu a příznaky; při čerstvé preferované jiné rodině může návrat přeskočit emit.

**Chyby a meze:** Objekt nekontroluje stáří nebo zdroj reading; není společným push adaptérem všech senzorů.

**Volající a návaznosti:** LibreLinkUpService.glucoseStream listener v blocu; komentář mock není skutečný dnešní producent. Registrace `on<DashboardCgmUpdated>` směřuje na _onCgmUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se synteticky staré reading.

**Očekávaný výsledek podle zdroje:** Konstruktor je neodmítne; rozhodování o přijetí patří handleru a nezaručuje čerstvost.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-f3705fde4a7dc292"></a>
## `DashboardDbReadingsUpdated`

**ID:** `SYMBOL-f3705fde4a7dc292` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:18–21`.

```dart
class DashboardDbReadingsUpdated extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `rows` | `List<GlucoseReadingRow>` | required positional; borrowed list |

**Účel:** Přenese aktuální snapshot řádků glykémie pro graf a odvozený stav.

**Vstupy a typy:** rows: `List<GlucoseReadingRow>` (required positional; borrowed list)

**Výstup:** Typ události DashboardDbReadingsUpdated.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onDbReadingsUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler odvozuje graf, souhrny a výběr aktuální hodnoty; samotný objekt neprovádí DAO query.

**Chyby a meze:** Neobsahuje hours/userId/generaci nebo kopii seznamu. Prázdný snapshot není důkaz, že nikdy nebylo měření. final chrání referenci; seznam zůstává sdílený a není automaticky unmodifiable.

**Volající a návaznosti:** watchLastHours(savedHours/hours) listener při startu nebo změně období. Registrace `on<DashboardDbReadingsUpdated>` směřuje na _onDbReadingsUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se událost s prázdným rows.

**Očekávaný výsledek podle zdroje:** Payload je prázdný seznam, nikoli nulové měření; handler může ponechat předchozí currentGlucose.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-a0b1390ca6451581"></a>
## `DashboardDbReadingsUpdated.new`

**ID:** `SYMBOL-a0b1390ca6451581` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:20–20`.

```dart
DashboardDbReadingsUpdated(this.rows);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardDbReadingsUpdated(List<GlucoseReadingRow> rows);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `rows` | `List<GlucoseReadingRow>` | required positional; borrowed list |

**Účel:** Vytvoří datový nosič: přenese aktuální snapshot řádků glykémie pro graf a odvozený stav.

**Vstupy a typy:** rows: `List<GlucoseReadingRow>` (required positional; borrowed list)

**Výstup:** DashboardDbReadingsUpdated se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onDbReadingsUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler odvozuje graf, souhrny a výběr aktuální hodnoty; samotný objekt neprovádí DAO query.

**Chyby a meze:** Neobsahuje hours/userId/generaci nebo kopii seznamu. Prázdný snapshot není důkaz, že nikdy nebylo měření. final chrání referenci; seznam zůstává sdílený a není automaticky unmodifiable.

**Volající a návaznosti:** watchLastHours(savedHours/hours) listener při startu nebo změně období. Registrace `on<DashboardDbReadingsUpdated>` směřuje na _onDbReadingsUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Do konstruktoru se předá mutable seznam L a poté se L změní.

**Očekávaný výsledek podle zdroje:** Událost drží stejnou referenci L, ne zmrazenou kopii.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-8cadda28dcdd01ba"></a>
## `DashboardMealsUpdated`

**ID:** `SYMBOL-8cadda28dcdd01ba` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:24–27`.

```dart
class DashboardMealsUpdated extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `meals` | `List<dynamic>` | required positional; očekávané entity jsou až kontrakt producenta/handleru |

**Účel:** Přenese snapshot nedávných jídel.

**Vstupy a typy:** meals: `List<dynamic>` (required positional; očekávané entity jsou až kontrakt producenta/handleru)

**Výstup:** Typ události DashboardMealsUpdated.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onMealsUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler použije `meals.cast<MealEventEntity>()` a předá recentMeals; nevytváří nové jídlo.

**Chyby a meze:** `List<dynamic>` sám nekontroluje elementy a cast není předběžné ověření všech položek. Seznam je převzat přímo. final chrání referenci; seznam zůstává sdílený a není automaticky unmodifiable.

**Volající a návaznosti:** MealEventRepository.watchRecent(limit:50) listener. Registrace `on<DashboardMealsUpdated>` směřuje na _onMealsUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se prázdný seznam jídel.

**Očekávaný výsledek podle zdroje:** Nosič přijme prázdný snapshot; není to vytvoření jídla s nulovými sacharidy.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-92926e5bcff8ce49"></a>
## `DashboardMealsUpdated.new`

**ID:** `SYMBOL-92926e5bcff8ce49` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:26–26`.

```dart
DashboardMealsUpdated(this.meals);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardMealsUpdated(List<dynamic> meals);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `meals` | `List<dynamic>` | required positional; očekávané entity jsou až kontrakt producenta/handleru |

**Účel:** Vytvoří datový nosič: přenese snapshot nedávných jídel.

**Vstupy a typy:** meals: `List<dynamic>` (required positional; očekávané entity jsou až kontrakt producenta/handleru)

**Výstup:** DashboardMealsUpdated se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onMealsUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler použije `meals.cast<MealEventEntity>()` a předá recentMeals; nevytváří nové jídlo.

**Chyby a meze:** `List<dynamic>` sám nekontroluje elementy a cast není předběžné ověření všech položek. Seznam je převzat přímo. final chrání referenci; seznam zůstává sdílený a není automaticky unmodifiable.

**Volající a návaznosti:** MealEventRepository.watchRecent(limit:50) listener. Registrace `on<DashboardMealsUpdated>` směřuje na _onMealsUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se syntetický seznam s textem místo entity.

**Očekávaný výsledek podle zdroje:** Konstruktor jej přijme jako dynamic; použití očekávaného typu později může selhat, bez zdejšího fallbacku.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-b707b7a84ad26d5e"></a>
## `DashboardSyncStatusChanged`

**ID:** `SYMBOL-b707b7a84ad26d5e` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:30–33`.

```dart
class DashboardSyncStatusChanged extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `isSyncing` | `bool` | required positional |

**Účel:** Přenese informaci, zda právě probíhá synchronizace.

**Vstupy a typy:** isSyncing: bool (required positional)

**Výstup:** Typ události DashboardSyncStatusChanged.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onSyncStatusChanged mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler nejprve nastaví isSyncing; při false navíc vyžádá dorovnání poslední známé hodnoty.

**Chyby a meze:** False je konec/prostoj, nikoli potvrzení úspěchu; výsledek syncu nese samostatný typ.

**Volající a návaznosti:** SyncService.syncingStream. Registrace `on<DashboardSyncStatusChanged>` směřuje na _onSyncStatusChanged.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se DashboardSyncStatusChanged(false).

**Očekávaný výsledek podle zdroje:** Objekt sám sync nespouští a false neznamená fullSuccess.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-a97b7e0a880e21ea"></a>
## `DashboardSyncStatusChanged.new`

**ID:** `SYMBOL-a97b7e0a880e21ea` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:32–32`.

```dart
DashboardSyncStatusChanged(this.isSyncing);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardSyncStatusChanged(bool isSyncing);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `isSyncing` | `bool` | required positional |

**Účel:** Vytvoří datový nosič: přenese informaci, zda právě probíhá synchronizace.

**Vstupy a typy:** isSyncing: bool (required positional)

**Výstup:** DashboardSyncStatusChanged se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onSyncStatusChanged mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler nejprve nastaví isSyncing; při false navíc vyžádá dorovnání poslední známé hodnoty.

**Chyby a meze:** False je konec/prostoj, nikoli potvrzení úspěchu; výsledek syncu nese samostatný typ.

**Volající a návaznosti:** SyncService.syncingStream. Registrace `on<DashboardSyncStatusChanged>` směřuje na _onSyncStatusChanged.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se true.

**Očekávaný výsledek podle zdroje:** V poli je true; žádné failed/blocked počty se v objektu neodvozují.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-f8251edd38ee5734"></a>
## `DashboardSyncOutcomeChanged`

**ID:** `SYMBOL-f8251edd38ee5734` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:37–46`.

```dart
class DashboardSyncOutcomeChanged extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `partialFailure` | `bool` | required named |
| `failedDomainCount` | `int` | required named; počet domén, ne řádků |
| `blockedCount` | `int` | required named; blokované položky |

**Účel:** Přenese agregovaný poslední výsledek synchronizace.

**Vstupy a typy:** partialFailure: bool (required named); failedDomainCount: int (required named; počet domén, ne řádků); blockedCount: int (required named; blokované položky)

**Výstup:** Typ události DashboardSyncOutcomeChanged.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onSyncOutcomeChanged mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler překopíruje tři údaje do state; objekt sám výsledek nepočítá.

**Chyby a meze:** Nevynucuje nezáporné počty ani konzistenci boolu a počtů; 0 neprokazuje dostupný poslední výsledek.

**Volající a návaznosti:** outcomeStream: partialFailure=!outcome.fullSuccess, failedDomainCount=failedCount, blockedCount=blockedCount. Registrace `on<DashboardSyncOutcomeChanged>` směřuje na _onSyncOutcomeChanged.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Zadá se partialFailure=true, failedDomainCount=1, blockedCount=2.

**Očekávaný výsledek podle zdroje:** Všechna tři pole se uchovají odděleně, bez sečtení na počet neodeslaných zdravotních záznamů.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-6ae11edf9b3836e2"></a>
## `DashboardSyncOutcomeChanged.new`

**ID:** `SYMBOL-6ae11edf9b3836e2` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:41–45`.

```dart
DashboardSyncOutcomeChanged({
    required this.partialFailure,
    required this.failedDomainCount,
    required this.blockedCount,
  });
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardSyncOutcomeChanged({required bool partialFailure, required int failedDomainCount, required int blockedCount});
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `partialFailure` | `bool` | required named |
| `failedDomainCount` | `int` | required named; počet domén, ne řádků |
| `blockedCount` | `int` | required named; blokované položky |

**Účel:** Vytvoří datový nosič: přenese agregovaný poslední výsledek synchronizace.

**Vstupy a typy:** partialFailure: bool (required named); failedDomainCount: int (required named; počet domén, ne řádků); blockedCount: int (required named; blokované položky)

**Výstup:** DashboardSyncOutcomeChanged se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onSyncOutcomeChanged mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler překopíruje tři údaje do state; objekt sám výsledek nepočítá.

**Chyby a meze:** Nevynucuje nezáporné počty ani konzistenci boolu a počtů; 0 neprokazuje dostupný poslední výsledek.

**Volající a návaznosti:** outcomeStream: partialFailure=!outcome.fullSuccess, failedDomainCount=failedCount, blockedCount=blockedCount. Registrace `on<DashboardSyncOutcomeChanged>` směřuje na _onSyncOutcomeChanged.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Synteticky se zadá partialFailure=false a blockedCount=-1.

**Očekávaný výsledek podle zdroje:** Konstruktor nemá assert a tato kombinace není odmítnuta; nejde o doporučený provozní stav.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-98fd5d3ed8b966a9"></a>
## `DashboardConnectivityChanged`

**ID:** `SYMBOL-98fd5d3ed8b966a9` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:49–52`.

```dart
class DashboardConnectivityChanged extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `isOnline` | `bool` | required positional |

**Účel:** Přenese bool konektivity od služby telefonu.

**Vstupy a typy:** isOnline: bool (required positional)

**Výstup:** Typ události DashboardConnectivityChanged.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onConnectivityChanged mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler přepíše isOnline.

**Chyby a meze:** Bool neověřuje token ani odpověď backendu; konstruktor nedělá síťový probe.

**Volající a návaznosti:** ConnectivityService.onConnectivityChanged. Registrace `on<DashboardConnectivityChanged>` směřuje na _onConnectivityChanged.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Zabalí se true.

**Očekávaný výsledek podle zdroje:** Událost pouze nese online flag, ne potvrzení dosažitelnosti serveru.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-1f227b13f910dd70"></a>
## `DashboardConnectivityChanged.new`

**ID:** `SYMBOL-1f227b13f910dd70` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:51–51`.

```dart
DashboardConnectivityChanged(this.isOnline);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardConnectivityChanged(bool isOnline);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `isOnline` | `bool` | required positional |

**Účel:** Vytvoří datový nosič: přenese bool konektivity od služby telefonu.

**Vstupy a typy:** isOnline: bool (required positional)

**Výstup:** DashboardConnectivityChanged se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onConnectivityChanged mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler přepíše isOnline.

**Chyby a meze:** Bool neověřuje token ani odpověď backendu; konstruktor nedělá síťový probe.

**Volající a návaznosti:** ConnectivityService.onConnectivityChanged. Registrace `on<DashboardConnectivityChanged>` směřuje na _onConnectivityChanged.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se false.

**Očekávaný výsledek podle zdroje:** Konstruktor neodpojuje účet ani automaticky nemaže naměřená data.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-3cf34377fe48220a"></a>
## `DashboardRefreshRequested`

**ID:** `SYMBOL-3cf34377fe48220a` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:55–55`.

```dart
class DashboardRefreshRequested extends DashboardEvent {}
```

**Účel:** Představuje registrovaný požadavek na obnovení přes Libre.

**Vstupy a typy:** Žádný vlastní payload; prázdný podtyp základní události.

**Výstup:** Typ události DashboardRefreshRequested.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha _onRefreshRequested mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler při přihlášeném i připojeném LLU awaituje fetchAndSaveHistory.

**Chyby a meze:** Není totožný s klepnutím na sync indikátor, které volá SyncService přímo. Samotná instance nedělá všeobecný refresh.

**Volající a návaznosti:** V omezeném hledání mobile/lib nenalezen současný add producent; neprohlašuje se nedosažitelnost ve všech sestaveních. Registrace `on<DashboardRefreshRequested>` směřuje na _onRefreshRequested.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se DashboardRefreshRequested().

**Očekávaný výsledek podle zdroje:** Bez add a obsluhy neproběhne žádné stažení historie.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-9fc5e11d1eb8493e"></a>
## `DashboardPeriodChanged`

**ID:** `SYMBOL-9fc5e11d1eb8493e` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:58–61`.

```dart
class DashboardPeriodChanged extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `hours` | `int` | required positional |

**Účel:** Přenese vybraný počet hodin grafu.

**Vstupy a typy:** hours: int (required positional)

**Výstup:** Typ události DashboardPeriodChanged.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onPeriodChanged mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler emituje hours, uloží preferenci, zruší starý odběr a založí nový watchLastHours.

**Chyby a meze:** Nosič nevaliduje 3/12/24, kladnost ani rozsah; nenese identitu následného snapshotu rows.

**Volající a návaznosti:** DashboardPage nabízí 3/12/24 v segmentové volbě. Registrace `on<DashboardPeriodChanged>` směřuje na _onPeriodChanged.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se 12 hodin.

**Očekávaný výsledek podle zdroje:** Objekt nese 12, samotné vytvoření nezaloží nový DB stream.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-804bbedbe76ee1c9"></a>
## `DashboardPeriodChanged.new`

**ID:** `SYMBOL-804bbedbe76ee1c9` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:60–60`.

```dart
DashboardPeriodChanged(this.hours);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardPeriodChanged(int hours);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `hours` | `int` | required positional |

**Účel:** Vytvoří datový nosič: přenese vybraný počet hodin grafu.

**Vstupy a typy:** hours: int (required positional)

**Výstup:** DashboardPeriodChanged se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onPeriodChanged mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler emituje hours, uloží preferenci, zruší starý odběr a založí nový watchLastHours.

**Chyby a meze:** Nosič nevaliduje 3/12/24, kladnost ani rozsah; nenese identitu následného snapshotu rows.

**Volající a návaznosti:** DashboardPage nabízí 3/12/24 v segmentové volbě. Registrace `on<DashboardPeriodChanged>` směřuje na _onPeriodChanged.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Synteticky se předá -1.

**Očekávaný výsledek podle zdroje:** Konstruktor -1 neodmítne; programová nabídka UI není obecná vstupní validace.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-20833a92a811bad0"></a>
## `DashboardIobUpdated`

**ID:** `SYMBOL-20833a92a811bad0` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:64–71`.

```dart
class DashboardIobUpdated extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `iob` | `double` | required positional; jednotky inzulinu U |
| `parametryNenactene` | `bool` | optional named; default false |

**Účel:** Přenese odhad IOB spolu s informací o původu parametrů.

**Vstupy a typy:** iob: double (required positional; jednotky inzulinu U); parametryNenactene: bool (optional named; default false)

**Výstup:** Typ události DashboardIobUpdated.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onIobUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler kopíruje číslo i flag do state.

**Chyby a meze:** Konstruktor dávku ani IOB nepočítá; iob=0 a parametryNenactene=true jsou odlišné informace. Default false nedokládá načtení serverových parametrů.

**Volající a návaznosti:** _iobUdalost z dávkového streamu/timeru vypočítá IOB a připojí !IobCalculator.parametryNactene. Registrace `on<DashboardIobUpdated>` směřuje na _onIobUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se iob=0 a parametryNenactene=true.

**Očekávaný výsledek podle zdroje:** Událost zachová nulu i varovný flag, nesloučí chybějící parametry s nulou.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-59861e82994a3d6d"></a>
## `DashboardIobUpdated.new`

**ID:** `SYMBOL-59861e82994a3d6d` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:70–70`.

```dart
DashboardIobUpdated(this.iob, {this.parametryNenactene = false});
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardIobUpdated(double iob, {bool parametryNenactene = false});
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `iob` | `double` | required positional; jednotky inzulinu U |
| `parametryNenactene` | `bool` | optional named; default false |

**Účel:** Vytvoří datový nosič: přenese odhad IOB spolu s informací o původu parametrů.

**Vstupy a typy:** iob: double (required positional; jednotky inzulinu U); parametryNenactene: bool (optional named; default false)

**Výstup:** DashboardIobUpdated se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onIobUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler kopíruje číslo i flag do state.

**Chyby a meze:** Konstruktor dávku ani IOB nepočítá; iob=0 a parametryNenactene=true jsou odlišné informace. Default false nedokládá načtení serverových parametrů.

**Volající a návaznosti:** _iobUdalost z dávkového streamu/timeru vypočítá IOB a připojí !IobCalculator.parametryNactene. Registrace `on<DashboardIobUpdated>` směřuje na _onIobUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se DashboardIobUpdated(1.5) bez named flagu.

**Očekávaný výsledek podle zdroje:** Pole parametryNenactene bude false; neprovedl se dotaz na parametry účtu.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-3a9dd850f88b169a"></a>
## `DashboardDosesUpdated`

**ID:** `SYMBOL-3a9dd850f88b169a` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:74–77`.

```dart
class DashboardDosesUpdated extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `doses` | `List<InsulinDoseRow>` | required positional; borrowed list |

**Účel:** Přenese seznam nedávných dávek pro značky grafu.

**Vstupy a typy:** doses: `List<InsulinDoseRow>` (required positional; borrowed list)

**Výstup:** Typ události DashboardDosesUpdated.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onDosesUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler přepíše recentDoses; nevolá tím výpočet IOB.

**Chyby a meze:** Seznam nemá v objektu vlastní časový/účtový filtr nebo defensive copy. Limit30 není záruka celého 24h okna. final chrání referenci; seznam zůstává sdílený a není automaticky unmodifiable.

**Volající a návaznosti:** InsulinDoseDao.watchRecent(limit:30) listener. Registrace `on<DashboardDosesUpdated>` směřuje na _onDosesUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se prázdný seznam dávek.

**Očekávaný výsledek podle zdroje:** Payload je prázdný, nikoli událost nulové dávky.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-dff6fdc284c19c82"></a>
## `DashboardDosesUpdated.new`

**ID:** `SYMBOL-dff6fdc284c19c82` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:76–76`.

```dart
DashboardDosesUpdated(this.doses);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardDosesUpdated(List<InsulinDoseRow> doses);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `doses` | `List<InsulinDoseRow>` | required positional; borrowed list |

**Účel:** Vytvoří datový nosič: přenese seznam nedávných dávek pro značky grafu.

**Vstupy a typy:** doses: `List<InsulinDoseRow>` (required positional; borrowed list)

**Výstup:** DashboardDosesUpdated se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onDosesUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler přepíše recentDoses; nevolá tím výpočet IOB.

**Chyby a meze:** Seznam nemá v objektu vlastní časový/účtový filtr nebo defensive copy. Limit30 není záruka celého 24h okna. final chrání referenci; seznam zůstává sdílený a není automaticky unmodifiable.

**Volající a návaznosti:** InsulinDoseDao.watchRecent(limit:30) listener. Registrace `on<DashboardDosesUpdated>` směřuje na _onDosesUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se mutable seznam L.

**Očekávaný výsledek podle zdroje:** Nosič podrží L; nemá vlastní přepočet IOB nebo hlubokou kopii.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-9d8325c89c10bdc7"></a>
## `DashboardSettingsUpdated`

**ID:** `SYMBOL-9d8325c89c10bdc7` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:80–80`.

```dart
class DashboardSettingsUpdated extends DashboardEvent {}
```

**Účel:** Požádá o nové načtení lokálních nastavení a navazujícího kontextu.

**Vstupy a typy:** Žádný vlastní payload; prázdný podtyp základní události.

**Výstup:** Typ události DashboardSettingsUpdated.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha _onSettingsUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler načítá cíle, hodiny a vyhlazování a podmíněně reselect; přesný algoritmus má přijatá karta blocu.

**Chyby a meze:** Objekt neobsahuje nové nastavení ani potvrzení jeho uložení; nesmí být zaměněn za nový PeriodChanged odběr.

**Volající a návaznosti:** DashboardPage při změně nastavení a před ForegroundResumed; také preference callback blocu. Registrace `on<DashboardSettingsUpdated>` směřuje na _onSettingsUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Vznikne DashboardSettingsUpdated().

**Očekávaný výsledek podle zdroje:** Není v něm snapshot cíle; hodnoty se čtou až při obsluze.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-c7d76c63c3e6fa56"></a>
## `DashboardStalenessTick`

**ID:** `SYMBOL-c7d76c63c3e6fa56` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:86–86`.

```dart
class DashboardStalenessTick extends DashboardEvent {}
```

**Účel:** Podnítí přepočet prezentačního stáří a čerstvé per-source množiny.

**Vstupy a typy:** Žádný vlastní payload; prázdný podtyp základní události.

**Výstup:** Typ události DashboardStalenessTick.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha _onStalenessTick mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler porovná stale a freshSources a emituje při změně.

**Chyby a meze:** Událost sama nemá timer, timestamp, měření ani záruku minutové přesnosti při plánování procesu.

**Volající a návaznosti:** Minutový Timer.periodic v přijatém blocu. Registrace `on<DashboardStalenessTick>` směřuje na _onStalenessTick.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se jeden DashboardStalenessTick().

**Očekávaný výsledek podle zdroje:** Sám nezačne opakovaně tikat a nevytvoří novou hodnotu glykémie.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-a1ba2bdf09365726"></a>
## `DashboardCgmSourceCheckRequested`

**ID:** `SYMBOL-a1ba2bdf09365726` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:91–91`.

```dart
class DashboardCgmSourceCheckRequested extends DashboardEvent {}
```

**Účel:** Podnítí kontrolu textu varování zdroje CGM.

**Vstupy a typy:** Žádný vlastní payload; prázdný podtyp základní události.

**Výstup:** Typ události DashboardCgmSourceCheckRequested.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha _onCgmSourceCheck mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler awaituje detektor a při změně nastaví nebo clear flagem smaže warning.

**Chyby a meze:** Není přihlašovací pokus ani důkaz funkčních alarmů; nese jen žádost bez výsledku.

**Volající a návaznosti:** Start, minutový timer, návrat do popředí a návrat z banneru. Registrace `on<DashboardCgmSourceCheckRequested>` směřuje na _onCgmSourceCheck.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se request před zjištěním stavu zdroje.

**Očekávaný výsledek podle zdroje:** Objekt neobsahuje OK/chybu a sám nedokládá živý zdroj.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-b5a31f35cd4cd113"></a>
## `DashboardHRTimelineUpdated`

**ID:** `SYMBOL-b5a31f35cd4cd113` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:94–97`.

```dart
class DashboardHRTimelineUpdated extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `hrTimeline` | `List<HRDataPoint>` | required positional; každý bod má vlastní timestamp a heartRate |

**Účel:** Přenese časovou řadu tepu pro graf.

**Vstupy a typy:** hrTimeline: `List<HRDataPoint>` (required positional; každý bod má vlastní timestamp a heartRate)

**Výstup:** Typ události DashboardHRTimelineUpdated.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onHRTimelineUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler přepíše hrTimeline ve state.

**Chyby a meze:** Objekt neověřuje oprávnění, stáří, seřazení ani jednotky jednotlivých bodů a seznam nekopíruje. final chrání referenci; seznam zůstává sdílený a není automaticky unmodifiable.

**Volající a návaznosti:** _loadHRTimeline při dostupné cache nebo načtených Health Connect datech. Registrace `on<DashboardHRTimelineUpdated>` směřuje na _onHRTimelineUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se prázdná řada.

**Očekávaný výsledek podle zdroje:** Nosič ji přijme jako prázdný snapshot, ne tep0.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-f380ca29a7ec851a"></a>
## `DashboardHRTimelineUpdated.new`

**ID:** `SYMBOL-f380ca29a7ec851a` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:96–96`.

```dart
DashboardHRTimelineUpdated(this.hrTimeline);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardHRTimelineUpdated(List<HRDataPoint> hrTimeline);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `hrTimeline` | `List<HRDataPoint>` | required positional; každý bod má vlastní timestamp a heartRate |

**Účel:** Vytvoří datový nosič: přenese časovou řadu tepu pro graf.

**Vstupy a typy:** hrTimeline: `List<HRDataPoint>` (required positional; každý bod má vlastní timestamp a heartRate)

**Výstup:** DashboardHRTimelineUpdated se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onHRTimelineUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler přepíše hrTimeline ve state.

**Chyby a meze:** Objekt neověřuje oprávnění, stáří, seřazení ani jednotky jednotlivých bodů a seznam nekopíruje. final chrání referenci; seznam zůstává sdílený a není automaticky unmodifiable.

**Volající a návaznosti:** _loadHRTimeline při dostupné cache nebo načtených Health Connect datech. Registrace `on<DashboardHRTimelineUpdated>` směřuje na _onHRTimelineUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Předá se mutable seznam L s jedním syntetickým bodem.

**Očekávaný výsledek podle zdroje:** Reference L je sdílená; konstruktor neprovádí nové Health Connect čtení.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-6a32cb6d45e914f2"></a>
## `DashboardGarminCIQUpdated`

**ID:** `SYMBOL-6a32cb6d45e914f2` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:100–103`.

```dart
class DashboardGarminCIQUpdated extends DashboardEvent {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `data` | `GarminCIQData?` | required positional, null je přípustný |

**Účel:** Přenese nullable Garmin CIQ snapshot.

**Vstupy a typy:** data: GarminCIQData? (required positional, null je přípustný)

**Výstup:** Typ události DashboardGarminCIQUpdated.

**Postup a větve:** Deklaruje vlastní payload a jeho konstruktor. Až add a obsluha _onGarminCIQUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler předá data do copyWith(garminCIQ:data).

**Chyby a meze:** Null data se v copyWith zachová jako starý snapshot, nejsou zde povel smazání. Samotný nosič neparsuje API ani neověřuje metrické časy.

**Volající a návaznosti:** V omezeném hledání mobile/lib nenalezen současný add producent; refresh handler emituje parsed data přímo do state. Registrace `on<DashboardGarminCIQUpdated>` směřuje na _onGarminCIQUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Událost nese data=null při dřívějším nenull state.garminCIQ.

**Očekávaný výsledek podle zdroje:** Událost null přijme, ale handler přes copyWith starý Garmin snapshot nesmaže.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-bd26ddb8e70d75c6"></a>
## `DashboardGarminCIQUpdated.new`

**ID:** `SYMBOL-bd26ddb8e70d75c6` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:102–102`.

```dart
DashboardGarminCIQUpdated(this.data);
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
DashboardGarminCIQUpdated(GarminCIQData? data);
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `data` | `GarminCIQData?` | required positional, null je přípustný |

**Účel:** Vytvoří datový nosič: přenese nullable Garmin CIQ snapshot.

**Vstupy a typy:** data: GarminCIQData? (required positional, null je přípustný)

**Výstup:** DashboardGarminCIQUpdated se zadanými poli.

**Postup a větve:** Field-formal konstruktor přiřadí argumenty přímo; nic nefiltruje, neparsuje ani nekopíruje. Až add a obsluha _onGarminCIQUpdated mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler předá data do copyWith(garminCIQ:data).

**Chyby a meze:** Null data se v copyWith zachová jako starý snapshot, nejsou zde povel smazání. Samotný nosič neparsuje API ani neověřuje metrické časy.

**Volající a návaznosti:** V omezeném hledání mobile/lib nenalezen současný add producent; refresh handler emituje parsed data přímo do state. Registrace `on<DashboardGarminCIQUpdated>` směřuje na _onGarminCIQUpdated.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Pouze reading/HR/Garmin objekty mohou nést vlastní časy měření.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se DashboardGarminCIQUpdated(null).

**Očekávaný výsledek podle zdroje:** Pole data je null a neproběhne HTTP požadavek.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-8d089185100576ab"></a>
## `DashboardGarminCIQRefreshRequested`

**ID:** `SYMBOL-8d089185100576ab` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:106–106`.

```dart
class DashboardGarminCIQRefreshRequested extends DashboardEvent {}
```

**Účel:** Požádá o nové Garmin CIQ údaje.

**Vstupy a typy:** Žádný vlastní payload; prázdný podtyp základní události.

**Výstup:** Typ události DashboardGarminCIQRefreshRequested.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha _onGarminCIQRefresh mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler volá latest endpoint a nenull odpověď parsuje a přímo emituje; staré hodnoty při chybě nemusí zmizet.

**Chyby a meze:** Instance není doklad doručení hodinkových dat a neobsahuje request ID nebo in-flight guard.

**Volající a návaznosti:** Start a pětiminutový timer; ForegroundResumed. Registrace `on<DashboardGarminCIQRefreshRequested>` směřuje na _onGarminCIQRefresh.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se refresh request bez add.

**Očekávaný výsledek podle zdroje:** Nevznikne HTTP request ani nový čas měření.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-391a658d27445131"></a>
## `DashboardForegroundPaused`

**ID:** `SYMBOL-391a658d27445131` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:111–111`.

```dart
class DashboardForegroundPaused extends DashboardEvent {}
```

**Účel:** Přenese podnět, že aplikace přešla na pozadí.

**Vstupy a typy:** Žádný vlastní payload; prázdný podtyp základní události.

**Výstup:** Typ události DashboardForegroundPaused.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha _onForegroundPaused mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler ruší foreground Garmin a server-sync timery a nuluje jejich reference.

**Chyby a meze:** Nerovná se zastavení background alarmů nebo již běžících Future; event nemá vlastní cancel.

**Volající a návaznosti:** DashboardPage při AppLifecycleState.paused. Registrace `on<DashboardForegroundPaused>` směřuje na _onForegroundPaused.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Vznikne paused událost.

**Očekávaný výsledek podle zdroje:** Sama nezruší alarm ani časovač; vymezená obsluha ruší dva foreground pollery.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-12938f997cb371e9"></a>
## `DashboardForegroundResumed`

**ID:** `SYMBOL-12938f997cb371e9` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_event.dart:114–114`.

```dart
class DashboardForegroundResumed extends DashboardEvent {}
```

**Účel:** Přenese podnět návratu aplikace do popředí.

**Vstupy a typy:** Žádný vlastní payload; prázdný podtyp základní události.

**Výstup:** Typ události DashboardForegroundResumed.

**Postup a větve:** Deklaruje typ bez vlastních polí/metod. Až add a obsluha _onForegroundResumed mohou provádět práci.

**Vedlejší účinky:** Při samotném vytvoření žádné I/O ani emit. Handler přidá Garmin refresh, source check, zkusí server sync a obnoví chybějící pětiminutové foreground timery.

**Chyby a meze:** Pořadí add settings/resumed samo nedokládá dokončení async settings handleru. Objekt neobsahuje úspěch syncu.

**Volající a návaznosti:** DashboardPage po SettingsUpdated při AppLifecycleState.resumed. Registrace `on<DashboardForegroundResumed>` směřuje na _onForegroundResumed.

**Čas a souběh:** Nosič nemá dispatch timer, účetní generaci nebo pořadové číslo. Čas podnětu se v něm automaticky neukládá.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se resumed událost po settings requestu.

**Očekávaný výsledek podle zdroje:** Nejde o potvrzení, že nastavení bylo dočteno nebo právě dorazilo čerstvé CGM měření.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-e6fdfcd44ee5b144"></a>
## `DashboardStatus`

**ID:** `SYMBOL-e6fdfcd44ee5b144` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_state.dart:8–8`.

```dart
enum DashboardStatus { loading, loaded, error }
```

**Účel:** Pojmenuje tři prezentační fáze hlavního Přehledu.

**Vstupy a typy:** Bez vstupů; enum loading, loaded, error.

**Výstup:** Hodnota DashboardStatus.

**Postup a větve:** Deklaruje pouze tři hodnoty. Loading UI vykreslí spinner, error chybový text, ostatní větev obsah. Samotný enum nic nepřepíná.

**Vedlejší účinky:** Žádné I/O, timer nebo mutace.

**Chyby a meze:** error není automatický převod každé výjimky handleru. Samotné loaded neprokazuje úplná nebo čerstvá data.

**Volající a návaznosti:** DashboardState.status, výchozí stav blocu a podmínky DashboardPage.

**Čas a souběh:** Bez historie přechodů nebo timestampu.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se DashboardState(status:DashboardStatus.loaded) s ostatními defaulty.

**Očekávaný výsledek podle zdroje:** Status je loaded, ale currentGlucose zůstává null a hasAnyData=false; enum si data nevytvoří.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-9c8bb0e151c18930"></a>
## `CgmSourceReading`

**ID:** `SYMBOL-9c8bb0e151c18930` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_state.dart:18–37`.

```dart
class CgmSourceReading {
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `source` | `String` | required named; registry ID nebo raw fallback |
| `value` | `double` | required named; mmol/L |
| `timestamp` | `DateTime` | required named; čas měření |
| `trend` | `GlucoseTrend` | optional named; GlucoseTrend.unknown |

**Účel:** Nese jednu prezentační hodnotu a trend konkrétní rodiny CGM.

**Vstupy a typy:** Čtyři final pole: source String, value double mmol/L, timestamp DateTime měření a trend GlucoseTrend.

**Výstup:** CgmSourceReading bez vlastní normalizace nebo časového filtru.

**Postup a větve:** DTO pouze uchová pole. Bounded producer předává source přes _cgmFamily, dnešním klíčem jsou registry ID libre_linkup/dexcom_share nebo raw fallback; starší komentář libre/dexcom není vynucený kontrakt.

**Vedlejší účinky:** Bez DB, přenosu, alarmu nebo výpočtu trendu v objektu.

**Chyby a meze:** Nevynucuje neprázdný/známý source, kladnou konečnou hodnotu, časové pásmo či čerstvost. Výběr a display gate patří callerům.

**Volající a návaznosti:** DashboardBloc._computePerSourceLatest jej vytváří, DashboardState.freshSourceReadings a DashboardPage duální zobrazení jej přebírají.

**Čas a souběh:** Timestamp je měření dodané callerem, nikoli konstrukční now nebo refresh čas.

**Konkrétní příklad — NOT_EXECUTED:** Předá se syntetický raw source a timestamp mimo čerstvé okno.

**Očekávaný výsledek podle zdroje:** DTO je uchová; samo jej nevyřadí ani nepřejmenuje na Libre. Čerstvé UI řeší jiná vrstva.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-2ae04ef8fc2c9ac5"></a>
## `CgmSourceReading.new`

**ID:** `SYMBOL-2ae04ef8fc2c9ac5` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_state.dart:19–24`.

```dart
const CgmSourceReading({
    required this.source,
    required this.value,
    required this.timestamp,
    this.trend = GlucoseTrend.unknown,
  });
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
const CgmSourceReading({required String source, required double value, required DateTime timestamp, GlucoseTrend trend = GlucoseTrend.unknown});
```

**Vlastněná datová pole:**

| Pole | Typ | Povinnost a význam |
|---|---|---|
| `source` | `String` | required named; registry ID nebo raw fallback |
| `value` | `double` | required named; mmol/L |
| `timestamp` | `DateTime` | required named; čas měření |
| `trend` | `GlucoseTrend` | optional named; GlucoseTrend.unknown |

**Účel:** Vytvoří hodnotový nosič jednoho zdroje.

**Vstupy a typy:** Required named String source, double value a DateTime timestamp; GlucoseTrend trend má default unknown.

**Výstup:** CgmSourceReading.

**Postup a větve:** Const field-formal konstruktor přiřadí tři povinná a jedno volitelné pole, bez převodu jednotky či času.

**Vedlejší účinky:** Žádné I/O nebo normalizace zdroje.

**Chyby a meze:** Povinnost argumentu není validace jeho obsahu. unknown výchozí trend není stable.

**Volající a návaznosti:** _computePerSourceLatest v blocu, případně jiný výrobce DTO.

**Čas a souběh:** Neodvozuje now, stáří nebo generation.

**Konkrétní příklad — NOT_EXECUTED:** Předá se source=dexcom_share, value=7.2, syntetický timestamp t, trend se vynechá.

**Očekávaný výsledek podle zdroje:** Pole value zůstane 7.2 a trend=unknown; není provedeno nové měření.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-d3033614a9234f10"></a>
## `DashboardState`

**ID:** `SYMBOL-d3033614a9234f10` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_state.dart:39–280`.

```dart
class DashboardState {
```

Úplná [tabulka všech 36 polí](#pole-stavu) je společná pro třídu, konstruktor a `copyWith`; nejde o 36 dalších callable identit.

**Účel:** Sdruží prezentační snapshot Přehledu z více nezávislých zdrojů.

**Vstupy a typy:** 36 final polí uvedených v úplné tabulce; constructor má všechny named argumenty volitelné.

**Výstup:** DashboardState se stejnými převzatými objekty/seznamy.

**Postup a větve:** Kompozit vlastní constructor a copyWith. Nemá serializer, vlastní výpočet CGM/IOB, seznamovou kopii, equality override, časovač nebo účetní generaci. Pole sama neudržují křížovou konzistenci.

**Vedlejší účinky:** Žádné DB, HTTP, ukládání ani alarm. Změna externího mutable seznamu se může projevit ve sdílené referenci.

**Chyby a meze:** final není hluboká neměnnost. Defaulty online=true, inRange, stale=false a nuly souhrnů nejsou doklad dostupných měření. Null/0/empty list mají různé významy.

**Volající a návaznosti:** DashboardBloc emituje stav, DashboardPage a navazující karty jej čtou. Přijaté algoritmy blocu nejsou tímto kontraktem znovu revidovány.

**Čas a souběh:** Snapshot sám nemá revision/userId ani přednost pozdních eventů. Jednotlivé měřicí objekty mají vlastní timestampy; neexistuje společný čas všech polí.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se výchozí stav bez argumentů.

**Očekávaný výsledek podle zdroje:** Loading a prázdné vstupy mohou současně mít zone=inRange a isOnline=true; tyto defaulty se nesmějí číst jako potvrzené měření nebo serverový probe.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-2fc8ed3ac2f47870"></a>
## `DashboardState.new`

**ID:** `SYMBOL-2fc8ed3ac2f47870` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_state.dart:140–177`.

```dart
const DashboardState({
    this.status = DashboardStatus.loading,
    this.selectedHours = 3,
    this.targetLow = 3.9,
    this.targetHigh = 10.0,
    this.cgmSmoothingEnabled = true,
    this.iob = 0.0,
    this.iobParametryNenactene = false,
    this.korekcniCilProfil,
    this.rychlostProUpozorneni,
    this.hrTimeline = const [],
    this.garminCIQ,
    this.nextAppointmentAt,
    this.currentGlucose,
    this.trend = GlucoseTrend.unknown,
    this.chartReadings = const [],
    this.freshSourceReadings = const [],
    this.zone = GlucoseZone.inRange,
    this.tir = const TirResult(inRange: 0, belowRange: 0, aboveRange: 0),
    this.stats = const QuickStats(average: 0, min: 0, max: 0, count: 0),
    this.recentMeals = const [],
    this.recentDoses = const [],
    this.isOnline = true,
    this.isSyncing = false,
    this.isMockMode = false,
    this.isDataStale = false,
    this.cgmSourceWarning,
    this.cgmSource = '',
    this.hasLluConnection = false,
    this.hasAnyData = false,
    this.syncPartialFailure = false,
    this.syncFailedDomainCount = 0,
    this.syncBlockedCount = 0,
    this.cgmDiscrepancy,
    this.cgmPreferenceFellBack = false,
    this.cgmPreferenceFellBackFrom,
    this.errorMessage,
  });
```

**Rozšířený typový kontrakt field-formal parametrů:**

```dart
const DashboardState({
  DashboardStatus status = DashboardStatus.loading,
  int selectedHours = 3,
  double targetLow = 3.9,
  double targetHigh = 10.0,
  bool cgmSmoothingEnabled = true,
  double iob = 0.0,
  bool iobParametryNenactene = false,
  double? korekcniCilProfil,
  double? rychlostProUpozorneni,
  List<HRDataPoint> hrTimeline = const [],
  GarminCIQData? garminCIQ,
  DateTime? nextAppointmentAt,
  GlucoseReading? currentGlucose,
  GlucoseTrend trend = GlucoseTrend.unknown,
  List<GlucoseReading> chartReadings = const [],
  List<CgmSourceReading> freshSourceReadings = const [],
  GlucoseZone zone = GlucoseZone.inRange,
  TirResult tir = const TirResult(inRange: 0, belowRange: 0, aboveRange: 0),
  QuickStats stats = const QuickStats(average: 0, min: 0, max: 0, count: 0),
  List<MealEventEntity> recentMeals = const [],
  List<InsulinDoseRow> recentDoses = const [],
  bool isOnline = true,
  bool isSyncing = false,
  bool isMockMode = false,
  bool isDataStale = false,
  String? cgmSourceWarning,
  String cgmSource = '',
  bool hasLluConnection = false,
  bool hasAnyData = false,
  bool syncPartialFailure = false,
  int syncFailedDomainCount = 0,
  int syncBlockedCount = 0,
  CgmDiscrepancy? cgmDiscrepancy,
  bool cgmPreferenceFellBack = false,
  String? cgmPreferenceFellBackFrom,
  String? errorMessage,
});
```

Úplná [tabulka všech 36 polí](#pole-stavu) je společná pro třídu, konstruktor a `copyWith`; nejde o 36 dalších callable identit.

**Účel:** Vytvoří prezentační snapshot s volitelnými named argumenty a explicitními defaulty.

**Vstupy a typy:** Úplný rozšířený typový kontrakt všech36 polí je pod zdrojovou signaturou a v tabulce. Nullable argumenty mají implicitní default null.

**Výstup:** DashboardState.

**Postup a větve:** Const field-formal přiřazení, bez výpočtu mezi poli. Default loading,3h,cíle3.9/10.0,smoothing=true,IOB0,unknown trend,inRange,TIR/stats nuly,listy const[],online=true,ostatní bool false a nullable null.

**Vedlejší účinky:** Žádné získávání živých dat nebo zápis; zadané seznamy převezme bez kopie.

**Chyby a meze:** Const defaulty [] jsou neměnné, callerem dodaný mutable seznam však může být sdílený. Nula statistik při count0 není změřená nula. Cíle jsou programový default, ne osobní doporučení.

**Volající a návaznosti:** Výchozí super(const DashboardState()) blocu a copyWith při tvorbě nového obalu.

**Čas a souběh:** Nepřidává timestamp ani klinickou dostupnost; constructor může vytvořit neobvyklou kombinaci polí.

**Konkrétní příklad — NOT_EXECUTED:** Předá se iob=0 a iobParametryNenactene=true, recentDoses se nechá defaultní.

**Očekávaný výsledek podle zdroje:** Nula IOB i warning flag zůstanou oddělené, prázdný recentDoses není vynucený důkaz vstupů výpočtu IOB.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

<a id="symbol-7b5fa28c2a7b08f3"></a>
## `DashboardState.copyWith`

**ID:** `SYMBOL-7b5fa28c2a7b08f3` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/dashboard_state.dart:179–279`.

```dart
DashboardState copyWith({
    DashboardStatus? status,
    GlucoseReading? currentGlucose,
    GlucoseTrend? trend,
    List<GlucoseReading>? chartReadings,
    List<CgmSourceReading>? freshSourceReadings,
    GlucoseZone? zone,
    TirResult? tir,
    QuickStats? stats,
    List<MealEventEntity>? recentMeals,
    List<InsulinDoseRow>? recentDoses,
    bool? isOnline,
    bool? isSyncing,
    bool? isMockMode,
    bool? isDataStale,
    // 2026-07-29: `clearCgmSourceWarning: true` warning ZRUŠÍ (nullable pole
    // nejde přes `?? this.` vynulovat).
    String? cgmSourceWarning,
    bool clearCgmSourceWarning = false,
    String? cgmSource,
    bool? hasLluConnection,
    bool? hasAnyData,
    int? selectedHours,
    double? targetLow,
    double? targetHigh,
    bool? cgmSmoothingEnabled,
    double? iob,
    bool? iobParametryNenactene,
    double? korekcniCilProfil,
    bool clearKorekcniCilProfil = false,
    double? rychlostProUpozorneni,
    bool clearRychlostProUpozorneni = false,
    List<HRDataPoint>? hrTimeline,
    GarminCIQData? garminCIQ,
    DateTime? nextAppointmentAt,
    bool? syncPartialFailure,
    int? syncFailedDomainCount,
    int? syncBlockedCount,
    // Rozpor/fallback jsou nullable a musí jít VYNULOVAT (senzory se zas
    // shodly / preferovaný zdroj se probral) → `clear*` příznaky, stejný vzor
    // jako `clearCgmSourceWarning`.
    CgmDiscrepancy? cgmDiscrepancy,
    bool clearCgmDiscrepancy = false,
    bool? cgmPreferenceFellBack,
    String? cgmPreferenceFellBackFrom,
    String? errorMessage,
  }) {
```

Úplná [tabulka všech 36 polí](#pole-stavu) je společná pro třídu, konstruktor a `copyWith`; nejde o 36 dalších callable identit.

**Účel:** Vytvoří nový mělký stav se změnou zadaných polí a zvláštními pravidly nullable hodnot.

**Vstupy a typy:** Všechny běžné volitelné nullable vstupy podle úplné signatury, plus čtyři clear bool flagy s default false.

**Výstup:** Nový DashboardState; ne deep copy.

**Postup a větve:** Běžná pole používají argument ?? this.field, takže null ponechá staré. Clear flagy mají přednost pro cgmSourceWarning,korekcniCilProfil,rychlostProUpozorneni,cgmDiscrepancy. U cgmPreferenceFellBackFrom se při nenull boolu cgmPreferenceFellBack použije label přímo včetně null; bez boolu platí label ?? old. errorMessage se vždy přiřadí přímo z argumentu, vynechání i null jej smažou.

**Vedlejší účinky:** Žádná mutace původního obalu nebo I/O. Nezměněné seznamy a objekty sdílejí reference s původním stavem.

**Chyby a meze:** currentGlucose,garminCIQ,nextAppointmentAt nelze tímto copyWith vynulovat null. Nuly,false a prázdné seznamy se naopak normálně přenesou. Neověřuje obsah nebo vazby polí; flag=true a label=null mohou být uloženy, UI pak nemá popisek.

**Volající a návaznosti:** Emise DashboardBloc a případní další výrobci prezentačního stavu.

**Čas a souběh:** Synchronní konstrukce bez zámku nebo version check; neřídí pořadí asynchronních handlerů.

**Konkrétní příklad — NOT_EXECUTED:** Starý stav má currentGlucose=g, garminCIQ=d, termín=t, warning=w, errorMessage=e a fallback label=L. Zavolá se copyWith(currentGlucose:null,garminCIQ:null,nextAppointmentAt:null,clearCgmSourceWarning:true,cgmPreferenceFellBack:false).

**Očekávaný výsledek podle zdroje:** g,d,t zůstanou; warning se smaže; fallback=false a jeho vynechaný label se smaže; vynechaný errorMessage se také smaže. Původní obal se nezmění.

**Souvislosti:** [Tok událostí a kopírování](../../technika/dashboard-udalosti-a-stav.md) · [Přijatá obsluha v blocu](dashboard-bloc.md).

