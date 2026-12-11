# Reference řízení hlavního Přehledu

[Technický kontext](../../technika/dashboard-bloc.md) · [Pravidla čísel a grafu](../../medicina/zobrazeni-prehledu.md) · [Výběr senzoru](../../medicina/volba-cgm.md)

Tato reference doplňuje 67 dosud nepopsaných definic skutečného `dashboard_bloc.dart`: třídu, konstruktor,39 metod a26 callbacků. Původní ID jsou zachována. Dřívější tři karty se nepřepisují a nejsou znovu započtené. Jejich kontext je v tabulce níže. Soubor neobsahuje vlastní getter ani enum; enum `DashboardStatus` a nosiče událostí leží v jiných souborech. 31. 10. 2026 doplněna změna N4 (APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i současný kód repozitáře, revize `b683d6af`, [run5](../../zmeny/vydani.md#run5-nenasazeno)): nová metoda `_dorovnejPosledniZnamouHodnotu` a asynchronní `_onSyncStatusChanged`.

Stav: úplný zdroj a relevantní volající přečteny 24. října 2026; úzký analyzer 9.0.0 nalezl 70 definic bez syntaktické diagnostiky. Níže popsané metody aplikace nebyly nově vykonány. Přesný SHA a časová osa patří do pracovní evidence tohoto bloku; skutečné sestavení, SQL, síť, relace, monitorování a zařízení se nezkoušely.

| Již existující význam | Autoritativní karta | Vazba na tento modul |
|---|---|---|
| `cgmVarovaniCil` | [Přihlášení a navigace](prihlaseni-navaznosti.md#symbol-65a6b6bc21b91e17) | Banner volí `/relogin` jen přesnou shodou se dvěma textovými konstantami, ostatní zprávy vedou na `/sensor`. |
| `_detectCgmSourceWarning` | [Detektor pruhu](cgm-pruh-a-oznameni.md#symbol-f6016662f9a2bda9) | Handler source check přebírá první diagnostický text a případně pruh vymaže. |
| `_detectCgmSourceWarning.@fold:1` | [Nejnovější background cyklus](cgm-pruh-a-oznameni.md#symbol-fe7e92b4a31c5511) | Maximum FGS/WM času pro kontrolu ticha; FG čas se nebere. |

<a id="symbol-a27957f9dbb17ba4"></a>
### `DashboardBloc`

**ID:** `SYMBOL-a27957f9dbb17ba4` · **Druh:** class · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:64`

```dart
class DashboardBloc extends Bloc<DashboardEvent, DashboardState>
```

Skládá stav Přehledu z místních dat, živého Libre pushu, synchronizace, nastavení a volitelných zdravotních dat.

**Vstupy:** Devět konstruktorových závislostí; události DashboardEvent; systémový čas; sdílené parametry IOB a lokální preference CGM.

**Výstup:** Proud DashboardState pro DashboardPage; vlastní osm StreamSubscription a čtyři Timer, cache posledních čtení po rodinách a prioritu CGM.

**Postup:** Konstruktor registruje 19 typovaných obsluh. Started provede úvodní čtení a přihlásí odběry; průběžné události kopírují příslušná pole stavu. Volá skutečné DAO a služby; z MockCgmService používá statické výpočty, nikoli generátor falešných měření.

**Vedlejší účinky:** Čtení DB; síť přes SyncService/Libre/Profile/Dio; zápisy uživatelských mirrorů a značek; přihlášení listeneru IOB; nepřímo plánování připomínek.

**Chyby a meze:** Vlastní globální catch pro celou inicializaci nebo převod všech chyb do DashboardStatus.error neexistuje. Některé volitelné větve chybu potlačují; většina odběrů nemá onError.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Přehled převádí frontu Syai do lokální DB (`SyaiDoDb.preved`) hned při Started i souběžně s pětiminutovým syncem. Minutový tick volá `SyaiDoDb.podnetPopredi`. Nové řádky jsou `pending` a odejdou příštím syncem. Změřená hodnota Syai je tak v lokální DB i bez serveru. Karta Přehledu ji převezme z DB streamu přes resolver priority zdrojů (`_onDbReadingsUpdated`); kalkulačka čte DB vlastním dotazem při načtení vstupů (po `SyaiDoDb.predVstupemDavky`) a znovu při potvrzení. Zrcátko `cgmDexcomLiveMirror` zapisuje jen změnu. Čas „žádný živý zdroj“ se zapíše jen poprvé. Zapnuté, ale mlčící Syai dostane konkrétní větu (`textSyaiNedodava`), informativní, pokud čerstvé hodnoty chodí z jiného zdroje. Po každém doběhnutém syncu `_dorovnejPosledniZnamouHodnotu` znovu načte nejnovější řádek mimo okno grafu (jen zobrazení; alarmy ani výpočet dávky z tohoto stavu nečtou). Počet odběrů a časovačů je stejný.

**Volající a návaznosti:** DashboardPage.build vytvoří z getIt a přidá Started; DashboardPage používá stav pro graf, karty a bannery. GarminDashboardPage stav zkusí číst, jen je-li bloc dostupný ve stromu.

**Čas a souběh:** Nemá userId ani AccountScope generaci a neprokazuje izolaci účtů. Události nemají vlastní transformer; instalovaný bloc 8.1.4 používá souběžné zpracování. close ruší vlastněné prostředky bez čekání na futures jednotlivých cancel.

<a id="symbol-b14003c871b77dd4"></a>
### `DashboardBloc.reloadCgmPreference`

**ID:** `SYMBOL-b14003c871b77dd4` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:118`

```dart
Future<void> reloadCgmPreference()
```

Umožní kartě volby senzoru požádat Přehled o okamžité zachycení změny uložené priority.

**Vstupy:** Žádné argumenty; implicitně aktuální _cgmPreference a CgmSourcePreference.load().

**Výstup:** Future\<void> dokončení kontroly, nikoli potvrzení dokončeného překreslení.

**Postup:** Pouze vrátí _checkCgmPreferenceChanged(). Samo nepřepíše pole priority: změnu později přečte SettingsUpdated a podle ní provede nové vybrání hodnoty.

**Vedlejší účinky:** Může přidat DashboardSettingsUpdated do fronty událostí.

**Chyby a meze:** Kontrola uvnitř zachytí chybu a zachová dosavadní stav. Loader má vlastní fallback defaults, takže chyba čtení může vypadat jako platná výchozí preference.

**Volající a návaznosti:** DashboardPage karta CgmPriorityPromptCard onChosen; _checkCgmPreferenceChanged; _onSettingsUpdated.

**Čas a souběh:** onChosen jej spouští unawaited. Čekání na vrácený Future samo nečeká na následný async handler SettingsUpdated.

<a id="symbol-1bcf5ba57208dbae"></a>
### `DashboardBloc._reloadCgmPreference`

**ID:** `SYMBOL-1bcf5ba57208dbae` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:123`

```dart
Future<bool> _reloadCgmPreference()
```

Načte uloženou prioritu CGM do pole blocu a oznámí, zda se hodnota změnila.

**Vstupy:** CgmSourcePreference.load() a dosavadní _cgmPreference; bez explicitního argumentu.

**Výstup:** Future\<bool>: false při rovnosti, true po přiřazení nové preference.

**Postup:** Porovná preference jejich equality; při rozdílu přiřadí fresh a vrátí true.

**Vedlejší účinky:** Změní pouze paměťové pole priority Přehledu. Alarmové služby z tohoto pole nečtou.

**Chyby a meze:** Vlastní catch nemá; _onSettingsUpdated jej zachytává. Použitý load ve skutečném zdroji sám chytá chyby a vrací defaults.

**Volající a návaznosti:** _onSettingsUpdated; CgmSourcePreference.load a její equality.

**Čas a souběh:** Jedno await čtení; žádný zámek nebo kontrola generace účtu. Změnu hodnoty nesmí předem spotřebovat reloadCgmPreference, jinak handler nerozpozná potřebu reselect.

<a id="symbol-7ee60983aa98f5f0"></a>
### `DashboardBloc._checkCgmPreferenceChanged`

**ID:** `SYMBOL-7ee60983aa98f5f0` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:134`

```dart
Future<void> _checkCgmPreferenceChanged()
```

Zachytí uložení jiné CGM priority během života Přehledu.

**Vstupy:** Aktuální uložená preference a _cgmPreference, isClosed.

**Výstup:** Future\<void>; při rozdílu přidá jednu SettingsUpdated, při shodě žádnou událost.

**Postup:** Načte fresh; porovná s polem; add provede pouze při rozdílu a otevřeném blocu. Pole zde neaktualizuje.

**Vedlejší účinky:** Případné přidání události; čtení preference.

**Chyby a meze:** Celé tělo má catch bez logu. Load používá defaults při chybě čtení, což catch této metody nerozliší od uživatelovy volby latest.

**Volající a návaznosti:** reloadCgmPreference a minutový časovač _onStarted; _onSettingsUpdated je skutečným aplikátorem změny.

**Čas a souběh:** Volání se mohou překrýt; metoda nededupuje čekající SettingsUpdated. Kontrola isClosed je po await a chrání zdejší add.

<a id="symbol-913eea9673add51b"></a>
### `DashboardBloc._reselectCurrentGlucose`

**ID:** `SYMBOL-913eea9673add51b` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:148`

```dart
Future<void> _reselectCurrentGlucose(Emitter<DashboardState> emit)
```

Po změně priority okamžitě vybere a zabarví aktuální glykémii z krátkého arbitrážního DB okna.

**Vstupy:** Emitter; _glucoseDao.getRecentForArbitration() výchozí 45 minut/200 řádků; _cgmPreference; dosavadní osobní cíle stavu.

**Výstup:** Future\<void>; při nalezeném chosen nový currentGlucose, zóna, stáří, zdroj, rozpor a příznaky fallbacku.

**Postup:** Převede řádky přes _toRowLike, zavolá CgmSourceSelector.select. Je-li chosen null, vrátí se bez emitu a ponechá starou hodnotu. Jinak přenese vybrané měření a metadata do copyWith.

**Vedlejší účinky:** DB čtení a jeden emit; graf, TIR, statistiky, trend a per-source cache zde nemění.

**Chyby a meze:** Chyba DB/resolveru je propagovaná; volající _onSettingsUpdated ji potlačí a spoléhá na příští DB emisi.

**Volající a návaznosti:** _onSettingsUpdated pouze při změně preference; CgmSourceSelector, GlucoseReadingDao a MockCgmService.getZone.

**Čas a souběh:** Po await nepoužívá vlastní generation ani isClosed guard. Výsledek jiného souběžného handleru může mezitím změnit stav.

<a id="symbol-3959c043860feea1"></a>
### `DashboardBloc.new`

**ID:** `SYMBOL-3959c043860feea1` · **Druh:** constructor · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:175`

```dart
DashboardBloc({
    required GlucoseReadingDao glucoseDao,
    required InsulinDoseDao insulinDao,
    required MealEventRepository mealEventRepo,
    required SyncService syncService,
    required ConnectivityService connectivityService,
    required LibreLinkUpService lluService,
    required UserSettingsService settings,
    required ProfileRepository profileRepository,
    required Dio dio,
  })  : _glucoseDao = glucoseDao,
        _insulinDao = insulinDao,
        _mealEventRepo = mealEventRepo,
        _syncService = syncService,
        _connectivityService = connectivityService,
        _lluService = lluService,
        _settings = settings,
        _profileRepo = profileRepository,
        _dio = dio,
        super(const DashboardState())
```

Připojí vstřikované služby k blocu a registruje reakce na všechny podporované dashboardové události.

**Vstupy:** required glucoseDao, insulinDao, mealEventRepo, syncService, connectivityService, lluService, settings, profileRepository a dio.

**Výstup:** DashboardBloc s výchozím const DashboardState a devíti final referencemi.

**Postup:** Přiřadí závislosti a zaregistruje 19 on\<T> handlerů od Started po ForegroundResumed. V konstruktoru neprovádí počáteční čtení ani subscribe; to začne až událostí Started.

**Vedlejší účinky:** Registrace interních obsluh; žádná vlastní DB/síťová operace.

**Chyby a meze:** Nevyhodnocuje dostupnost služeb ani shodu jejich účtu; DI kontext musí zajistit volající.

**Volající a návaznosti:** DashboardPage.build používá getIt a ApiClient.dio; bezprostředně přidává DashboardStarted.

**Čas a souběh:** Bez vlastního EventTransformer. Výchozí stav status=loading, selectedHours=3 a nulové/prázdné výchozí hodnoty jsou stav před dokončením inicializace, nikoli změřené hodnoty.

<a id="symbol-1fb4304b9463959c"></a>
### `DashboardBloc._onStarted`

**ID:** `SYMBOL-1fb4304b9463959c` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:216`

```dart
Future<void> _onStarted(
    DashboardStarted event,
    Emitter<DashboardState> emit,
  )
```

Načte úvodní data Přehledu a založí všechny průběžné odběry a časovače.

**Vstupy:** Started, emitter; uložené hodiny/cíle/vyhlazování/termín; lastSyncAttempt; stav Libre; arbitrážní DB řádky; profil; konektivita a výsledky syncu.

**Výstup:** Po úspěšné úvodní fázi status loaded, aktuální CGM a metadata, cíle, termín, vybrané hodiny a stav syncu; následné aktualizace jdou událostmi.

**Postup:** Nejprve načte savedHours. Pokud poslední pokus syncu není mladší 20 s, spustí sync bez čekání. Připojené a přihlášené Libre awaituje syncHistoryIfNeeded. Načte prioritu a arbitráž (45 min/200); při žádném chosen použije poslední nesmazaný řádek libovolného stáří. Načte lokální cíle, vyhlazování, přepínač korekčního textu a termín. Dostupný profil může přepsat cíle a mirror termínu; plánování připomínek spustí unawaited. Emituje loaded, potom založí 7 přímých odběrů (Libre, CGM DB, jídla 50, syncing, outcome, online, dávky 30), zvláštní odběr IOB a listener parametrů, volitelný HR fetch a čtyři časovače (IOB/Garmin/server po 5 min, stáří po1min). Tuto záložní hodnotu v současném kódu repozitáře po každém doběhnutém syncu znovu porovná [`_dorovnejPosledniZnamouHodnotu`](#symbol-5bc6fddcd71eda2c).

**Vedlejší účinky:** Síť sync/LLU/profil/Garmin a případný Health Connect; zápis mirrorů cílů a termínu; založení odběrů, timerů a listeneru parametrů IOB; nepřímo připomínky.

**Chyby a meze:** Sync catch vrátí ignorovaný SyncResult(error:sync-failed). Profil i přepínač korekce mají lokální catch. Chyba ostatních awaitů před emit/subscribe inicializaci přeruší; status error handler nenastaví. Profilový catch nevrací zpět dříve provedené dílčí přiřazení nebo zápis cíle.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Po úvodním čtení spustí bez čekání `SyaiDoDb.preved` (fronta Syai do DB; nehází, vypnuté Syai se hned vrátí). Minutový tick (`@periodic:3`) navíc volá `SyaiDoDb.podnetPopredi`.

**Volající a návaznosti:** DashboardPage.build přidá Started; _prihlasOdberIob, _loadHRTimeline a jednotlivé listen/timer callbacky. Jídelní repository používá watchRecent(limit:50), nikoli watchByDateRange.

**Čas a souběh:** Debounce používá poslední pokus, nikoli úspěšný sync; přesně 20 s již zkusí sync. Dvojí Started nečeká na uzavření starých odběrů/časovačů a jejich reference přepíše; výjimkou je výměna IOB odběru a remove/add parametr listeneru. Není obecně idempotentní.

<a id="symbol-bcd2a6fa2e010cd6"></a>
### `DashboardBloc._onStarted.@catchError:1`

**ID:** `SYMBOL-bcd2a6fa2e010cd6` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:244`

```dart
(_)
```

Uzavře chybovou větev nečekaného Future úvodního plného syncu.

**Stabilní role callbacku:** `dashboard.start.syncFutureFailure`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Zachycená chyba _ ignorovaného sync Future.

**Výstup:** const SyncResult(error: sync-failed).

**Postup:** Vytvoří náhradní výsledek bez čtení původní chyby.

**Vedlejší účinky:** Nemění dashboardový stav; vrácený výsledek je v unawaited větvi ignorovaný.

**Chyby a meze:** Neloguje původní výjimku a nevytváří DashboardStatus.error.

**Volající a návaznosti:** _onStarted připojí přes sync().catchError.

**Čas a souběh:** Zpracuje pouze odmítnutí tohoto Future; nededupuje sync a nezachytí chyby pozdějších jiných callbacků.

<a id="symbol-82f4c753ba02d216"></a>
### `DashboardBloc._onStarted.@listen:1`

**ID:** `SYMBOL-82f4c753ba02d216` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:374`

```dart
(reading)
```

Převede každé živé Libre čtení na typovanou dashboardovou událost.

**Stabilní role callbacku:** `dashboard.start.consumeLibrePush`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** GlucoseReading reading z _lluService.glucoseStream.

**Výstup:** void; add DashboardCgmUpdated(reading).

**Postup:** Předá původní reading bez změny hodnoty nebo času.

**Vedlejší účinky:** Přidání události; žádný zdejší DB zápis.

**Chyby a meze:** Nemá isClosed ani onError; případná ochrana priority nastane až v _onCgmUpdated.

**Volající a návaznosti:** _onStarted vlastní _lluGlucoseSub; _onCgmUpdated je consumer.

**Čas a souběh:** Stream callback nečeká na dokončení handleru; close evidovaný subscription ruší.

<a id="symbol-ed475c10653b525e"></a>
### `DashboardBloc._onStarted.@listen:2`

**ID:** `SYMBOL-ed475c10653b525e` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:380`

```dart
(rows)
```

Převede úvodní grafový DB odběr na událost přepočtu Přehledu.

**Stabilní role callbacku:** `dashboard.start.consumeChartRows`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** List\<GlucoseReadingRow> rows z watchLastHours(savedHours).

**Výstup:** void; DashboardDbReadingsUpdated(rows).

**Postup:** Předá celý vydaný seznam, s pořadím a cutoffem daným DAO.

**Vedlejší účinky:** Add události do blocu.

**Chyby a meze:** Neobsahuje onError, isClosed ani normalizaci řádků.

**Volající a návaznosti:** _onStarted uloží _dbReadingsSub; _onDbReadingsUpdated přepočítává stav.

**Čas a souběh:** Cutoff vznikl při subscribe; callback jej neposouvá podle současných hodin.

<a id="symbol-a5b1134fb4122efd"></a>
### `DashboardBloc._onStarted.@listen:3`

**ID:** `SYMBOL-a5b1134fb4122efd` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:388`

```dart
(meals)
```

Doručí poslední jídelní události místního repozitáře do Přehledu.

**Stabilní role callbacku:** `dashboard.start.consumeRecentMeals50`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** List\<MealEventEntity> meals z watchRecent(limit:50).

**Výstup:** void; add DashboardMealsUpdated(meals).

**Postup:** Přenese seznam bez změny výživových snapshotů nebo datumového výběru.

**Vedlejší účinky:** Přidání události, nikoli HTTP nebo nová synchronizace.

**Chyby a meze:** Žádný isClosed/onError. Počet 50 je limit zdroje, ne záruka úplného kalendářního dne.

**Volající a návaznosti:** _onStarted vlastní _mealsSub; _onMealsUpdated provede doménový cast.

**Čas a souběh:** Seznam může zahrnovat události mimo právě zobrazené 3/12/24 h; callback neprovádí grafový filtr.

<a id="symbol-f8e4587a1831aff8"></a>
### `DashboardBloc._onStarted.@listen:4`

**ID:** `SYMBOL-f8e4587a1831aff8` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:393`

```dart
(syncing)
```

Převede začátek/konec syncu na událost dashboardového indikátoru.

**Stabilní role callbacku:** `dashboard.start.consumeSyncingFlag`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** bool syncing z SyncService.syncingStream.

**Výstup:** void; add DashboardSyncStatusChanged(syncing).

**Postup:** Předá bool beze změny.

**Vedlejší účinky:** Pouze přidání události.

**Chyby a meze:** Žádné lokální zotavení nebo interpretace úspěšnosti; onError není připojen.

**Volající a návaznosti:** _onStarted uloží _syncingSub; _onSyncStatusChanged.

**Čas a souběh:** Ukončení běhu false může doprovázet neúspěšný outcome v jiném proudu.

<a id="symbol-9779a5b9014a8965"></a>
### `DashboardBloc._onStarted.@listen:5`

**ID:** `SYMBOL-9779a5b9014a8965` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:398`

```dart
(outcome)
```

Přeloží agregovaný výsledek syncu na tři pole dashboardového varování.

**Stabilní role callbacku:** `dashboard.start.consumeSyncOutcome`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** SyncOutcome outcome z outcomeStream.

**Výstup:** DashboardSyncOutcomeChanged s partialFailure=!fullSuccess, failedDomainCount=failedCount a blockedCount=blockedCount.

**Postup:** Přečte tři vlastnosti výsledku a vytvoří událost bez filtrování podle domény.

**Vedlejší účinky:** Add události; bez opakování neúspěšných položek.

**Chyby a meze:** Žádný catch/onError nebo isClosed guard. Nezískává z výsledku timestamp posledních CGM dat.

**Volající a návaznosti:** _onStarted uloží _syncOutcomeSub; _onSyncOutcomeChanged.

**Čas a souběh:** Událost nese snapshot agregace; nespojuje atomicky průběhový bool syncing s výsledkem.

<a id="symbol-46bfaf96db9e7573"></a>
### `DashboardBloc._onStarted.@listen:6`

**ID:** `SYMBOL-46bfaf96db9e7573` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:408`

```dart
(online)
```

Předá změnu známé konektivity do Přehledu.

**Stabilní role callbacku:** `dashboard.start.consumeConnectivity`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** bool online z ConnectivityService.onConnectivityChanged.

**Výstup:** void; DashboardConnectivityChanged(online).

**Postup:** Přidá event s původním bool.

**Vedlejší účinky:** Pouze event.

**Chyby a meze:** Neprovádí kontrolu tokenu/serveru a nespouští sync; bez isClosed/onError.

**Volající a návaznosti:** _onStarted uloží _connectivitySub; _onConnectivityChanged.

**Čas a souběh:** Samostatný proud; nezaručuje pořadí vůči sync nebo CGM událostem.

<a id="symbol-1c3da3f7f73f7030"></a>
### `DashboardBloc._onStarted.@listen:7`

**ID:** `SYMBOL-1c3da3f7f73f7030` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:424`

```dart
(doses)
```

Předá posledních nejvýše 30 nesmazaných dávek pro značky grafu.

**Stabilní role callbacku:** `dashboard.start.consumeDoseMarkers30`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** List\<InsulinDoseRow> doses z watchRecent(limit:30).

**Výstup:** void; DashboardDosesUpdated(doses).

**Postup:** Předá snapshot DAO v sestupném čase beze změn.

**Vedlejší účinky:** Přidání události; subscription je uložený pro close.

**Chyby a meze:** Nehlídá 24 h interval ani typ inzulinu a nemá isClosed/onError.

**Volající a návaznosti:** _onStarted vlastní _dosesSub; _onDosesUpdated.

**Čas a souběh:** Nezaměňovat s iob.listenDoseWindow; změna parametrů IOB tento limitovaný markovací odběr nemění.

<a id="symbol-90833bf2c519dc3e"></a>
### `DashboardBloc._onStarted.@periodic:1`

**ID:** `SYMBOL-90833bf2c519dc3e` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:441`

```dart
(_)
```

Přepočítá IOB s čerstvým časem i tehdy, když nepřibyla žádná dávka.

**Stabilní role callbacku:** `dashboard.start.refreshIobEvery5m`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Ignorovaný Timer argument; await _insulinDao.getRecentForIob() bez hoursBack.

**Výstup:** Future\<void> callbacku; při otevřeném blocu add _iobUdalost(doses).

**Postup:** Při každém 5 min tiku načte aktuální okno dávek; po await zkontroluje isClosed, teprve pak sestaví IOB event.

**Vedlejší účinky:** DB dotaz a případné přidání události.

**Chyby a meze:** Chybu dotazu nechrání catch. Timer.periodic neawaituje dokončení async callbacku, takže delší čtení mohou překrývat další tick.

**Volající a návaznosti:** _onStarted vlastní _iobRefreshTimer; _iobUdalost a _onIobUpdated.

**Čas a souběh:** Běží po 5 min a pause jej neruší. Kontrola isClosed po DB await brání zdejšímu add po zavření, nikoli již provedenému dotazu.

<a id="symbol-f56afb85fe425e9f"></a>
### `DashboardBloc._onStarted.@periodic:2`

**ID:** `SYMBOL-f56afb85fe425e9f` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:449`

```dart
(_)
```

Pravidelně požádá o nejnovější Garmin CIQ snapshot.

**Stabilní role callbacku:** `dashboard.start.requestGarminEvery5m`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Ignorovaný Timer argument; pětiminutový interval.

**Výstup:** void; add DashboardGarminCIQRefreshRequested.

**Postup:** Na každém tiku přidá nový request event.

**Vedlejší účinky:** Add; síť zahájí až handler requestu.

**Chyby a meze:** Nekontroluje isClosed, online ani probíhající HTTP; není mutexem.

**Volající a návaznosti:** _onStarted uloží _garminCIQTimer; _onGarminCIQRefresh.

**Čas a souběh:** Pauza/close časovač zruší. Resumed může vytvořit jiný timer se stejným účelem a zachovaným původním ID vlastní definice.

<a id="symbol-d061832d7f7aacb5"></a>
### `DashboardBloc._onStarted.@periodic:3`

**ID:** `SYMBOL-d061832d7f7aacb5` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:457`

```dart
(_)
```

Spouští tři nezávislé minutové kontroly Přehledu.

**Stabilní role callbacku:** `dashboard.start.refreshStalenessSourceAndPreferenceEvery1m`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Ignorovaný Timer argument; dosavadní stav a preference čtou navazující metody.

**Výstup:** void; add StalenessTick, add CgmSourceCheckRequested, unawaited _checkCgmPreferenceChanged() a unawaited `SyaiDoDb.podnetPopredi(dao: _glucoseDao)` (chyba → false).

**Postup:** Přidá dvě události v tomto pořadí a spustí kontrolu změny priority bez čekání.

**Vedlejší účinky:** Události a čtení preference; detektor může později zapsat prefs.

**Chyby a meze:** Nemá isClosed guard ani onError. Chyby preference zachytí vlastní helper; pořadí dokončení async source check versus nastavení není sekvenčně vynuceno.

**Volající a návaznosti:** _onStarted uloží _staleTimer; _onStalenessTick, _onCgmSourceCheck a _checkCgmPreferenceChanged.

**Čas a souběh:** Pause tento timer neruší. Samotný minutový tick neposouvá DB subscribe cutoff nebo TIR/statistiky.

<a id="symbol-a94fecb0871a87ce"></a>
### `DashboardBloc._onStarted.@periodic:4`

**ID:** `SYMBOL-a94fecb0871a87ce` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:478`

```dart
(_)
```

Pravidelně nabídne serverový sync při aktivním dashboardovém pollu.

**Stabilní role callbacku:** `dashboard.start.requestServerSyncEvery5m`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Ignorovaný Timer argument; pětiminutový interval.

**Výstup:** void; volá _maybeServerSync().

**Postup:** Deleguje debounce a unawaited sync helperu.

**Vedlejší účinky:** Případné zahájení syncu; bez přímého emitu.

**Chyby a meze:** V callbacku není vlastní catch/online guard; sync má vlastní offline/mutex pravidla.

**Volající a návaznosti:** _onStarted vlastní _serverSyncTimer; _maybeServerSync.

**Čas a souběh:** Pause/close časovač ruší; nezastavuje již spuštěný sync Future.

<a id="symbol-6718e46b2c3fe67e"></a>
### `DashboardBloc._agoShort`

**ID:** `SYMBOL-6718e46b2c3fe67e` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:687`

```dart
static String _agoShort(DateTime t)
```

Zkrátí dobu od posledního background cyklu pro varovný text.

**Vstupy:** DateTime t dokončení cyklu a aktuální DateTime.now().

**Výstup:** String s celými dny, hodinami nebo minutami: např. 2 d, 3 h, 40 min.

**Postup:** Při d.inHours>=24 vrací inDays, jinak při >=1 hodiny, jinak inMinutes. Používá celé jednotky Duration, nezaokrouhluje k nejbližší.

**Vedlejší účinky:** Žádný zápis; pouze čtení času.

**Chyby a meze:** Nevaliduje budoucí t; může vrátit záporný počet minut. V běžném volání se ale formátuje jen doložené stáří nad timeoutem.

**Volající a návaznosti:** _detectCgmSourceWarning ve větvi starého FGS/WM cyklu.

**Čas a souběh:** Výsledek závisí na čase při volání; bez sekund, bez lokalizace a bez nezávislého hodinového vstupu.

<a id="symbol-784fb66ddc4a11a7"></a>
### `DashboardBloc._maybeServerSync`

**ID:** `SYMBOL-784fb66ddc4a11a7` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:701`

```dart
void _maybeServerSync()
```

Požádá o plný sync pro aktualizaci místních dat Přehledu, pokud neproběhl nedávný pokus.

**Vstupy:** SyncService.lastSyncAttempt a DateTime.now().toUtc().

**Výstup:** void; případně spustí Future\<SyncResult> bez čekání.

**Postup:** Má-li lastAttempt a rozdíl je menší 20 s, nic neudělá; jinak unawaited(sync().catchError(...)). Nepředává glucoseLookback. Offline stav a mutex vyhodnocuje SyncService.sync.

**Vedlejší účinky:** Může zahájit síťový a DB synchronizační cyklus mimo životnost tohoto handleru.

**Chyby a meze:** Výjimku Future převede na SyncResult(error:sync-failed), jehož hodnotu nečte. Zde neaktualizuje banner ani errorMessage; stav přichází samostatnými sync proudy.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Když sync spustí, pustí souběžně i `SyaiDoDb.preved(dao: _glucoseDao)` (fronta Syai → lokální DB, nové řádky `pending`, server je odduplikuje podle `syai_{epoch_s}`; chyba → `SyaiDoDbVysledek(chyba: 'syai')`).

**Volající a návaznosti:** Pětiminutový server timer a _onForegroundResumed; sync() má vlastní ochranu proti souběhu/offline a generaci účtu.

**Čas a souběh:** Debounce sám nevlastní zámek a nezapisuje lastSyncAttempt. Přesně 20 s projde; záporný rozdíl budoucí značky je považován za čerstvý.

<a id="symbol-aeccc257b20c5a3c"></a>
### `DashboardBloc._maybeServerSync.@catchError:1`

**ID:** `SYMBOL-aeccc257b20c5a3c` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:710`

```dart
(_)
```

Převede nečekanou chybu foreground sync Future na ignorovaný náhradní výsledek.

**Stabilní role callbacku:** `dashboard.foreground.syncFutureFailure`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Zachycená chyba _ z _syncService.sync().

**Výstup:** const SyncResult(error:sync-failed).

**Postup:** Vrátí konstantní chybový objekt, který unawaited větev dále nečte.

**Vedlejší účinky:** Žádný vlastní stav nebo log.

**Chyby a meze:** Tento callback není nový pokus ani vznik varovného outcome; nepopisuje úspěch původního syncu.

**Volající a návaznosti:** _maybeServerSync přes .catchError.

**Čas a souběh:** Oddělená definice od úvodního sync catch; stejný výsledek, odlišná stabilní událost foreground spuštění.

<a id="symbol-b7f8989c0810d019"></a>
### `DashboardBloc._onCgmUpdated`

**ID:** `SYMBOL-b7f8989c0810d019` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:723`

```dart
void _onCgmUpdated(
    DashboardCgmUpdated event,
    Emitter<DashboardState> emit,
  )
```

Promítne živé Libre čtení do hlavní hodnoty, pokud právě nemá přednost jiný čerstvý senzor.

**Vstupy:** DashboardCgmUpdated.reading (mmol/L a čas měření), _cgmPreference a poslední _perSourceLatest; osobní cíle.

**Výstup:** Bez emitu při chráněném jiném zdroji; jinak currentGlucose, zone, isDataStale=false, hasAnyData=true a cgmSource=libre_api.

**Postup:** Pro explicitní preferenci jinou než libre_linkup hledá _latestFor(preferredId); je-li nalezená a její věk <=kCgmPreferredStaleAfter (15 min přesný Duration), vrátí se. Jinak zkopíruje příchozí Libre reading a vypočte zónu.

**Vedlejší účinky:** Jeden emit; neukládá zde měření do DB a nepřepočítá graf/TIR/trend/rozpor.

**Chyby a meze:** Neověřuje stáří příchozího Libre reading ani jeho pořadí vůči současnému currentGlucose. isDataStale nastavuje false bez volání _isDataStale; tick nebo DB později přehodnotí stáří.

**Volající a návaznosti:** LibreLinkUpService.glucoseStream přes started.listenLibre; _latestFor a MockCgmService.getZone.

**Čas a souběh:** Ochrana preference vychází z cache poslední DB dávky; souběžná DB emise může stav znovu dorovnat. Na rozdíl od _freshFrom používá pro 15 min přesnou Duration, nikoli celé inMinutes.

<a id="symbol-3f19807c3987b131"></a>
### `DashboardBloc._latestFor`

**ID:** `SYMBOL-3f19807c3987b131` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:765`

```dart
CgmSourceReading? _latestFor(String? sourceId)
```

Najde poslední známé per-source čtení podle ID rodiny.

**Vstupy:** Nullable sourceId; _perSourceLatest z poslední DB emise.

**Výstup:** CgmSourceReading?; null při null ID nebo chybějící shodě.

**Postup:** Projede cache v pořadí a vrátí první položku s přesně shodným source. Čerstvost ani čas sám neposuzuje.

**Vedlejší účinky:** Žádný zápis.

**Chyby a meze:** Neprovádí čtení DB; nenalezení neprokazuje neexistenci zdroje mimo právě odebírané okno.

**Volající a návaznosti:** _onCgmUpdated hlídá preferovaný ne-Libre zdroj; cache plní _onDbReadingsUpdated.

**Čas a souběh:** Synchronní hledání nad posledním dokončeným snapshotem; bez dalších async kroků.

<a id="symbol-3fb4999b2779eae1"></a>
### `DashboardBloc._onDbReadingsUpdated`

**ID:** `SYMBOL-3fb4999b2779eae1` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:773`

```dart
void _onDbReadingsUpdated(
    DashboardDbReadingsUpdated event,
    Emitter<DashboardState> emit,
  )
```

Z každé DB emise přepočítá graf, souhrny, aktuální CGM a duální zobrazení.

**Vstupy:** rows z watchLastHours v pořadí vzestupného timestamp; selectedHours, cíle a priorita ze stavu; DateTime.now(). Hodnoty v mmol/L.

**Výstup:** chartReadings, freshSourceReadings, korekční rychlost, tir, stats, currentGlucose, zone, trend, hasAnyData, stáří a CGM metadata.

**Postup:** Mapuje všechny přijaté řádky bez kalibračního/zdrojového filtru. Pro TIR/stats zvolí timestamp přísně po now-selectedHours; horní mez zde není. Vytvoří per-family cache a její čerstvou část. Resolver vybírá aktuální senzor; není-li chosen a seznam neprázdný, použije poslední mapované čtení. Korekční rychlost počítá ze zvolené rodiny. TIR/statistiky volá nad celou smíšenou časovou řadou okna, trend nad celou přijatou řadou. Při prázdném vstupu ponechá starou currentGlucose/zone/source, ale hasAnyData=false a nové prázdné grafové souhrny.

**Vedlejší účinky:** Změní _perSourceLatest a emitne nový stav. Žádný vlastní DB zápis nebo síť.

**Chyby a meze:** Předpokládá řazení DAO pro last a vizuální trend; sám řadu pro graf/TIR/trend neřadí. Neodstraňuje kalibrace, manuální hodnoty ani duplicity před metrikami. Selektor a korekční rychlost mají odlišné filtry.

**Volající a návaznosti:** started.listenChartRows a period.listenChartRows; MockCgmService.calculateTir/calculateStats/calculateTrend; CgmSourceSelector.select; rychlostProUpozorneniKorekce.

**Čas a souběh:** Cutoff přepočítá jen při události. Čistý tick stáří TIR/statistiky ani graf nepřepočítá. DAO watch má cutoff od okamžiku subscribe; pozdější klientský filtr okno metrik posouvá zvlášť.

<a id="symbol-977a16acb3682e1e"></a>
### `DashboardBloc._onDbReadingsUpdated.@map:1`

**ID:** `SYMBOL-977a16acb3682e1e` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:780`

```dart
(r)
```

Promítne jeden DB řádek na jednoduchý model grafového měření.

**Stabilní role callbacku:** `dashboard.chart.projectDbReading`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** GlucoseReadingRow r.

**Výstup:** GlucoseReading(timestamp:r.timestamp,value:r.value).

**Postup:** Převezme timestamp a value beze změny; source/isCalibration a ostatní sloupce zde nepřenese.

**Vedlejší účinky:** Pouze alokace jednoho objektu.

**Chyby a meze:** Nevyřadí kalibrace, manuální ani neznámé zdroje; tímto mapem projdou do grafové řady a metrik.

**Volající a návaznosti:** _onDbReadingsUpdated map přes všechny event.rows.

**Čas a souběh:** Zachovává pořadí vstupních řádků; sám neřadí nebo nekonvertuje časové pásmo.

<a id="symbol-484c2ecfde0f042d"></a>
### `DashboardBloc._onDbReadingsUpdated.@where:1`

**ID:** `SYMBOL-484c2ecfde0f042d` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:790`

```dart
(r)
```

Omezí vstup souhrnných metrik na posuvné vybrané okno.

**Stabilní role callbacku:** `dashboard.metrics.keepAfterVisibleCutoff`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** GlucoseReading r a windowCutoff=now-selectedHours.

**Výstup:** bool r.timestamp.isAfter(windowCutoff).

**Postup:** Přijme pouze přísně pozdější timestamp; rovnost dolní hrany vyřadí.

**Vedlejší účinky:** Žádný zápis.

**Chyby a meze:** Nemá horní mez now, filtr zdroje nebo kalibrací; budoucí řádek podmínku splní.

**Volající a návaznosti:** _onDbReadingsUpdated vytváří windowReadings pro calculateTir/calculateStats.

**Čas a souběh:** Cutoff se zachytí jednou před filtrem; neaktualizuje se samovolně během ticku stáří.

<a id="symbol-00f62403fa9bba18"></a>
### `DashboardBloc.rychlostProUpozorneniKorekce`

**ID:** `SYMBOL-00f62403fa9bba18` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:870`

```dart
static double? rychlostProUpozorneniKorekce(
    List<GlucoseReadingRow> rows, {
    required String? zvolenyZdroj,
  })
```

Připraví rychlost vybrané CGM rodiny pro text upozornění při korekci.

**Vstupy:** List\<GlucoseReadingRow> rows; required nullable zvolenyZdroj; hodnoty mmol/L a časy měření.

**Výstup:** double? v mmol/L/min; null při nezvoleném zdroji, méně než 2 vyhovujících bodech nebo odmítnutí navazující trendové funkce.

**Postup:** Normalizuje zvolený zdroj na rodinu; vybere nekalibrační řádky stejné rodiny; řadí sestupně časem; předá nejvýše 40 timestampů a hodnot do trendRateForAlarm. Tato funkce zkusí sjednocený trend a při null fallback prvních dvou bodů s celým dtMin v rozsahu 1..29.

**Vedlejší účinky:** Žádný DB/síťový zápis; vytvoří a seřadí nový seznam, vstupní rows nepřerovnává.

**Chyby a meze:** Sama neověřuje čerstvost vůči now, konečnost hodnot ani časovou mezeru; navazující výpočet může vrátit null. Neznámý raw zdroj se přes _cgmFamily může shodnout s vlastním raw fallbackem.

**Volající a návaznosti:** _onDbReadingsUpdated; čistá funkce trendRateForAlarm z background_cgm_service.dart. Pouze sdílí matematický helper, nevolá vyhodnocení nebo odeslání alarmu.

**Čas a souběh:** Pořadí určí podle timestamp sestupně; shodný čas neřeší zvláštní sekundární klíč. Limit 40 je počet bodů, nikoli minut.

<a id="symbol-56751cc11c9ed090"></a>
### `DashboardBloc.rychlostProUpozorneniKorekce.@where:1`

**ID:** `SYMBOL-56751cc11c9ed090` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:877`

```dart
(r)
```

Vybere nekalibrační body jedné zvolené rodiny pro korekční rychlost.

**Stabilní role callbacku:** `dashboard.correctionRate.keepSelectedFamilyNonCalibration`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** GlucoseReadingRow r a předem normalizovaná rodina.

**Výstup:** bool !r.isCalibration && _cgmFamily(r.source)==rodina.

**Postup:** Nejprve podmínka kalibrace, pak rodinná shoda; ostatní zdroje vyřadí.

**Vedlejší účinky:** Žádný zápis.

**Chyby a meze:** Nevylučuje staré/budoucí nebo duplicitní časy; neznámý source může projít shodou raw fallbacku.

**Volající a návaznosti:** rychlostProUpozorneniKorekce před sort a limit 40.

**Čas a souběh:** Filtr nijak nemění globální grafovou řadu nebo alarmový stav.

<a id="symbol-efdab75c71f28a3d"></a>
### `DashboardBloc.rychlostProUpozorneniKorekce.@sort:1`

**ID:** `SYMBOL-efdab75c71f28a3d` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:879`

```dart
(a, b)
```

Uspořádá vybranou rodinu od nejnovějšího bodu pro trendový helper.

**Stabilní role callbacku:** `dashboard.correctionRate.orderNewestFirst`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Dva řádky a/b z nového filtrovaného seznamu.

**Výstup:** int b.timestamp.compareTo(a.timestamp).

**Postup:** Sestupně podle timestamp; při rovnosti 0.

**Vedlejší účinky:** Řadicí comparator; mění pořadí jen v lokálním seznamu rada.

**Chyby a meze:** Žádný sekundární klíč pro shodné časy nebo deduplikace.

**Volající a návaznosti:** rychlostProUpozorneniKorekce rada.sort.

**Čas a souběh:** Pořadí je zásadní pro nejvýše 40 nejnovějších bodů a dvoubodový fallback trendRateForAlarm.

<a id="symbol-6716901df88d3970"></a>
### `DashboardBloc._toRowLike`

**ID:** `SYMBOL-6716901df88d3970` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:891`

```dart
static List<CgmRowLike> _toRowLike(List<GlucoseReadingRow> rows)
```

Oddělí CGM resolver od Drift typů při zachování potřebných údajů.

**Vstupy:** List\<GlucoseReadingRow> rows, včetně source, value, timestamp a isCalibration.

**Výstup:** Nový List\<CgmRowLike> ve stejném pořadí a počtu.

**Postup:** Pro každý řádek vytvoří CgmRowLike se čtyřmi přímo převzatými poli a seznam materializuje.

**Vedlejší účinky:** Pouze alokace objektů v paměti.

**Chyby a meze:** Neprovádí filtry, deduplikaci, konverzi jednotek, změnu časového pásma ani řazení.

**Volající a návaznosti:** _onStarted, _reselectCurrentGlucose a _onDbReadingsUpdated před CgmSourceSelector.select; rowLike.mapRawFields.

**Čas a souběh:** Synchronní projekce; každý resolver dostane vlastní nově sestavený seznam.

<a id="symbol-f9527aacced29d55"></a>
### `DashboardBloc._toRowLike.@map:1`

**ID:** `SYMBOL-f9527aacced29d55` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:892`

```dart
(r)
```

Zachová čtyři pole řádku při přechodu k nezávislému modelu arbitráže.

**Stabilní role callbacku:** `dashboard.arbitration.copyRawFields`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** GlucoseReadingRow r.

**Výstup:** CgmRowLike(source,value,timestamp,isCalibration).

**Postup:** Přímo přenese všechna 4 pole; nepřekrývá source rodinným ID.

**Vedlejší účinky:** Pouze paměťový objekt.

**Chyby a meze:** Nevaliduje hodnoty ani časy; o kandidátech rozhoduje teprve selektor.

**Volající a návaznosti:** _toRowLike při startu, reselect a DB aktualizaci.

**Čas a souběh:** Nedochází k await ani sdílenému zápisu; zůstává původní pořadí.

<a id="symbol-33013afed769ed29"></a>
### `DashboardBloc._computePerSourceLatest`

**ID:** `SYMBOL-33013afed769ed29` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:905`

```dart
List<CgmSourceReading> _computePerSourceLatest(
    List<GlucoseReadingRow> rows,
  )
```

Vytvoří jednu poslední hodnotu a vizuální trend pro každou neprázdnou rodinu CGM.

**Vstupy:** DB rows vzestupně dle času podle watchLastHours; registr mapování raw zdrojů.

**Výstup:** List\<CgmSourceReading> řazený známými rodinami podle katalogu a pak neznámými; může obsahovat i kalibrační/manuální raw rodinu.

**Postup:** Projde řádky, prázdnou rodinu přeskočí. Do byFamily přidá každé čtení v původním pořadí a latestRow nahradí pouze přísně novějším timestampem. Z každé rodiny vytvoří value/timestamp nejnovějšího řádku a calculateTrend nad její celou řadou; nakonec řadí podle _familyOrder.

**Vedlejší účinky:** Pouze nové mapy a seznamy; návrat později ukládá volající do cache.

**Chyby a meze:** Nemá filtr isCalibration ani omezení na známé senzorové rodiny. U rovného timestamp ponechá první řádek. Správnost vizuálního trendu spoléhá na vzestupné pořadí vstupu.

**Volající a návaznosti:** _onDbReadingsUpdated; _cgmFamily, MockCgmService.calculateTrend a perSource.materializeFamily.

**Čas a souběh:** Čerstvost zde nefiltruje; _freshFrom ji aplikuje znovu i při časovém ticku. Neznámé rodiny mají shodný sort rank, sekundární pořadí jejich comparator nezajišťuje.

<a id="symbol-4c6e61b8efa0e3c8"></a>
### `DashboardBloc._computePerSourceLatest.@forEach:1`

**ID:** `SYMBOL-4c6e61b8efa0e3c8` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:922`

```dart
(family, row)
```

Vytvoří readout nejnovější hodnoty rodiny a jejího vizuálního trendu.

**Stabilní role callbacku:** `dashboard.dual.materializeLatestFamily`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** family a nejnovější GlucoseReadingRow row z latestRow; byFamily[family].

**Výstup:** void; přidá CgmSourceReading do lokální out.

**Postup:** Použije source=family, value/time z vybraného row a calculateTrend na seznamu celé rodiny v původním pořadí.

**Vedlejší účinky:** Přidání do lokálního seznamu; bez emitu.

**Chyby a meze:** Operátor ! u byFamily spoléhá na invariant, že každá latestRow rodina byla založena do byFamily. Kalibrace jsou i zde zahrnuté.

**Volající a návaznosti:** _computePerSourceLatest latestRow.forEach.

**Čas a souběh:** Zde nevzniká čerstvostní filtr; ten následuje v _freshFrom a může proběhnout opakovaně.

<a id="symbol-bfc438c79092a0d0"></a>
### `DashboardBloc._computePerSourceLatest.@sort:1`

**ID:** `SYMBOL-bfc438c79092a0d0` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:930`

```dart
(a, b)
```

Seřadí rodinné readouty podle pořadí katalogu CGM.

**Stabilní role callbacku:** `dashboard.dual.orderKnownFamilies`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** CgmSourceReading a/b.

**Výstup:** Porovnání _familyOrder(a.source) a _familyOrder(b.source).

**Postup:** Seřadí vzestupně rank; známé katalogové rodiny před neznámými.

**Vedlejší účinky:** Řadí lokální out.

**Chyby a meze:** Shodné ranky neznámých rodin vracejí 0, což neurčuje sekundární vzájemné pořadí.

**Volající a návaznosti:** _computePerSourceLatest out.sort; _familyOrder.

**Čas a souběh:** Pořadí není podle nejnovějšího timestamp nebo hodnoty měření.

<a id="symbol-b86d8729277e3c6d"></a>
### `DashboardBloc._freshFrom`

**ID:** `SYMBOL-b86d8729277e3c6d` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:936`

```dart
List<CgmSourceReading> _freshFrom(List<CgmSourceReading> all)
```

Vybere položky per-source cache, které se pro duální zobrazení považují za čerstvé.

**Vstupy:** List\<CgmSourceReading> all a jediný DateTime.now() načtený před filtrem.

**Výstup:** Nový seznam položek se zachovaným pořadím, pro něž věk.inMinutes<=15.

**Postup:** Filtruje pomocí celých minut Duration; nic nepřepočítává na samotných hodnotách ani trendech.

**Vedlejší účinky:** Jen čtení hodin a materializace seznamu.

**Chyby a meze:** Celé inMinutes propouští i15 min 59 s a budoucí timestamp. Neobsahuje zvláštní dolní mez věku; nejde o potvrzení kvality nebo dostupnosti alarmů.

**Volající a návaznosti:** _onDbReadingsUpdated a _onStalenessTick; freshSources.keepWholeMinuteFresh.

**Čas a souběh:** Stejný princip celých minut jako _isDataStale; od přesného 15 min kCgmPreferredStaleAfter se hraničně liší.

<a id="symbol-681145bd97092c07"></a>
### `DashboardBloc._freshFrom.@where:1`

**ID:** `SYMBOL-681145bd97092c07` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:939`

```dart
(s)
```

Rozhodne, zda jeden rodinný readout ještě patří do čerstvého seznamu.

**Stabilní role callbacku:** `dashboard.dual.keepWholeMinuteFresh`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** CgmSourceReading s a jednou zachycený now z _freshFrom.

**Výstup:** bool now.difference(s.timestamp).inMinutes<=15.

**Postup:** Porovná celé minuty;15 min 59 s i budoucí timestamp přijme.

**Vedlejší účinky:** Žádný zápis.

**Chyby a meze:** Nemá lower-age guard a nekontroluje senzorovou identitu nebo kalibraci.

**Volající a návaznosti:** _freshFrom where; DB aktualizace i minutový tick.

**Čas a souběh:** Čerstvost je zobrazení se stejným ořezem minut jako _isDataStale, nikoli přesná Duration hranice selektoru.

<a id="symbol-ee6623818d7daf7b"></a>
### `DashboardBloc._cgmFamily`

**ID:** `SYMBOL-ee6623818d7daf7b` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:952`

```dart
static String _cgmFamily(String source)
```

Sjednotí raw označení zdroje na rodinné ID z registru.

**Vstupy:** String source uložený na měření.

**Výstup:** Registrované descriptor.id, nebo původní raw source při neznámé hodnotě.

**Postup:** CgmSourceRegistry.forSourceValue(source)?.id ?? source. Např. různé Libre vstupy mohou sdílet libre_linkup; známý Dexcom dexcom_share.

**Vedlejší účinky:** Žádná změna registru nebo řádků.

**Chyby a meze:** Prázdný nebo neznámý řetězec zachová; samotná normalizace neznamená, že zdroj je senzor, živý nebo čerstvý.

**Volající a návaznosti:** _computePerSourceLatest a rychlostProUpozorneniKorekce včetně jejich filtrů; CgmSourceRegistry.

**Čas a souběh:** Synchronní mapování podle aktuálního statického katalogu.

<a id="symbol-5bac52ae564f7819"></a>
### `DashboardBloc._familyOrder`

**ID:** `SYMBOL-5bac52ae564f7819` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:956`

```dart
static int _familyOrder(String family)
```

Dá rodině CGM pořadí pro stabilní známou část duálního readoutu.

**Vstupy:** String family a CgmSourceRegistry.catalog.

**Výstup:** Index shodného ID, nebo catalog.length pro neznámou rodinu.

**Postup:** indexWhere hledá přesnou shodu descriptor.id. Negativní index převede na délku katalogu.

**Vedlejší účinky:** Žádný zápis.

**Chyby a meze:** Více neznámých rodin sdílí stejnou návratovou hodnotu; comparator neurčuje jejich vzájemné pořadí.

**Volající a návaznosti:** _computePerSourceLatest.sort; familyOrder.matchRegistryId.

**Čas a souběh:** Pořadí známých zdrojů závisí na pořadí katalogu; není seřazeno podle glykémie ani stáří.

<a id="symbol-b7c370b0558aa2f4"></a>
### `DashboardBloc._familyOrder.@indexWhere:1`

**ID:** `SYMBOL-b7c370b0558aa2f4` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:957`

```dart
(d)
```

Najde rodinu readoutu ve statickém CGM katalogu.

**Stabilní role callbacku:** `dashboard.dual.matchRegistryFamilyId`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Descriptor d z katalogu a argument family.

**Výstup:** bool d.id==family.

**Postup:** Používá přesnou shodu ID, nikoli raw source nebo lidský label.

**Vedlejší účinky:** Žádný zápis.

**Chyby a meze:** Nesoulad/nenalezení převede rodič na catalog.length, zde se výjimka nebo fallback netvoří.

**Volající a návaznosti:** _familyOrder catalog.indexWhere.

**Čas a souběh:** Čistý comparator pro pořadí, nikoli rozhodnutí o živosti nebo preferenci.

<a id="symbol-9742b8c88b31f32c"></a>
### `DashboardBloc._sameFreshSet`

**ID:** `SYMBOL-9742b8c88b31f32c` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:963`

```dart
static bool _sameFreshSet(
    List<CgmSourceReading> a,
    List<CgmSourceReading> b,
  )
```

Rozpozná změnu duálního readoutu při minutové kontrole stáří.

**Vstupy:** Dva uspořádané List\<CgmSourceReading> a/b.

**Výstup:** bool true při stejné délce a stejné source/timestamp/value na každém indexu.

**Postup:** Nejprve porovná délky, potom po indexech tři pole; první rozdíl vrátí false, dokončení true. Vizuální trend neporovnává.

**Vedlejší účinky:** Žádný zápis.

**Chyby a meze:** Jde o porovnání uspořádaného seznamu, nikoli matematické množiny. Změna samotného trend nebo jiného nepřeneseného pole se zde nerozpozná.

**Volající a návaznosti:** _onStalenessTick porovnává nově vyfiltrovanou cache se state.freshSourceReadings.

**Čas a souběh:** Synchronní kontrola slouží k omezení emitů; neprokazuje shodu celé série měření.

<a id="symbol-4eb46bbe93080330"></a>
### `DashboardBloc._onMealsUpdated`

**ID:** `SYMBOL-4eb46bbe93080330` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:978`

```dart
void _onMealsUpdated(
    DashboardMealsUpdated event,
    Emitter<DashboardState> emit,
  )
```

Předá aktuální seznam místních jídelních událostí kartám a značkám Přehledu.

**Vstupy:** DashboardMealsUpdated.meals typu List\<dynamic>; skutečný subscriber dodává MealEventEntity.

**Výstup:** Nový state.recentMeals jako List\<MealEventEntity>.

**Postup:** Použije event.meals.cast\<MealEventEntity>() a vloží výsledek do copyWith. Nepřidává datumový filtr, limit ani přepočet výživy.

**Vedlejší účinky:** Jeden emit; cast je typově kontrolovaný pohled, ne hluboká kopie entit.

**Chyby a meze:** Nesprávný prvek může způsobit typovou chybu při čtení cast pohledu. Skutečný repository proud má doménový typ; handler nemá catch.

**Volající a návaznosti:** started.listenMeals nad MealEventRepository.watchRecent(limit:50), DAO řadí eventTime sestupně a vyřazuje isDeleted.

**Čas a souběh:** Nezávislé na vybraných hodinách grafu; limit 50 je počet posledních událostí a negarantuje pokrytí 24 h při libovolném počtu jídel.

<a id="symbol-9da7855e1c09d303"></a>
### `DashboardBloc._onSyncStatusChanged`

**ID:** `SYMBOL-9da7855e1c09d303` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:986` (HEAD `87bf6015`)

```dart
Future<void> _onSyncStatusChanged(
    DashboardSyncStatusChanged event,
    Emitter<DashboardState> emit,
  ) async
```

Přepne stav probíhající synchronizace pro indikátor Přehledu a po doběhnutí běhu dorovná poslední známou glykémii.

**Vstupy:** DashboardSyncStatusChanged.isSyncing bool z SyncService.syncingStream.

**Výstup:** DashboardState s přepsaným isSyncing; při false navíc případná změna aktuální hodnoty z [`_dorovnejPosledniZnamouHodnotu`](#symbol-5bc6fddcd71eda2c).

**Postup:** Předá bool přes state.copyWith a emit. Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (N4, revize `b683d6af`, [run5](../../zmeny/vydani.md#run5-nenasazeno)) při false awaituje dorovnání. Úspěch běhu z ukončení neodvozuje. Starší APK 1.41.0+55 má synchronní variantu, která jen emituje isSyncing.

**Vedlejší účinky:** Emit; při false jedno čtení místní DB přes dorovnání.

**Chyby a meze:** Vlastní catch nemá; chybu čtení zachytí dorovnání a stav nechá beze změny. Kvalitu výsledku řeší oddělený outcome handler.

**Volající a návaznosti:** started.listenSyncing; SyncService spravuje skutečný mutex a průběh a false posílá ve finally každého zahájeného běhu.

**Čas a souběh:** Handler je asynchronní a bloc události zpracovává souběžně; dvě rychlá false mohou číst DB současně, každé dorovnání ale nahrazuje jen novější hodnotou. False neznamená úplný úspěch nebo čerstvá CGM data.

<a id="symbol-5bc6fddcd71eda2c"></a>
### `DashboardBloc._dorovnejPosledniZnamouHodnotu`

**ID:** `SYMBOL-5bc6fddcd71eda2c` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1015` (HEAD `87bf6015`)

```dart
Future<void> _dorovnejPosledniZnamouHodnotu(
    Emitter<DashboardState> emit,
  )
```

Po doběhnutém syncu nahradí zobrazenou poslední známou glykémii novějším řádkem z telefonu, pokud leží mimo okno grafu. Je ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (N4, [run5](../../zmeny/vydani.md#run5-nenasazeno)); starší APK 1.41.0+55 metodu nemá a záložní hodnotu čte jen jednou při startu.

**Vstupy:** Nejnovější nesmazaný řádek z `GlucoseReadingDao.getLastReading()` bez ohledu na zdroj, kalibraci nebo ruční zadání; zobrazená currentGlucose; selectedHours (3, 12 nebo 24 h); osobní cíle; DateTime.now().

**Výstup:** Při nahrazení emit currentGlucose s časem a hodnotou řádku v mmol/l, zóny podle osobních cílů, isDataStale=true, hasAnyData=true a cgmSource podle řádku. Trend, rozpor zdrojů, příznaky náhradní priority a čerstvé zdroje ponechá. Jinak stav nemění.

**Postup:** Chyba čtení vede k návratu beze změny. Bez řádku, po uzavření blocu nebo dokončeném emitteru také návrat. Zobrazená hodnota stejného nebo novějšího času se nepřepíše. Řádek, který není přísně starší než now−selectedHours, ponechá na `_onDbReadingsUpdated` s prioritou zdroje. Teprve řádek novější než zobrazený a zároveň starší než okno grafu hodnotu nahradí.

**Vedlejší účinky:** Jedno čtení místní DB a případný emit; žádný zápis, síť ani notifikace.

**Chyby a meze:** Výběr nepoužívá `CgmSourceSelector`: neuplatní prioritu senzoru a nevyřadí kalibrační ani ruční řádky. Stejně se chová záložní větev [`_onStarted`](#symbol-1fb4304b9463959c). Nahrazená hodnota je vždy starší než okno grafu (nejméně 3 h), takže karta podle brány zobrazení (60 min) nekreslí číslo, ale panel „Nemáme aktuální glykémii“ se stářím a zdrojem.

**Volající a návaznosti:** Jen `_onSyncStatusChanged` při isSyncing=false. Ze stavu čte jen Přehled: panel stáří a zdroje a kartu léčby hypoglykémie, která se nabízí při hodnotě pod 4,0 bez ohledu na stáří a číslo starší než hodinu nepředá. Korekční upozornění starou hodnotu nepoužije. Alarmy v BackgroundCgmService, IOB ani kalkulačka dávky DashboardState nečtou.

**Čas a souběh:** Okno se počítá z now a selectedHours v okamžiku události. syncingStream je broadcast: konec syncu spuštěného při startu, který doběhne dřív, než se bloc přihlásí k odběru, se nezachytí a dorovnání počká na konec dalšího syncu (v popředí pětiminutový časovač, návrat do popředí). Sync přeskočený jako souběžný nebo offline false neposílá.

<a id="symbol-aeb7f256ffb34db5"></a>
### `DashboardBloc._onSyncOutcomeChanged`

**ID:** `SYMBOL-aeb7f256ffb34db5` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1051`

```dart
void _onSyncOutcomeChanged(
    DashboardSyncOutcomeChanged event,
    Emitter<DashboardState> emit,
  )
```

Zpřístupní částečné selhání a počty problémů posledního syncu v Přehledu.

**Vstupy:** DashboardSyncOutcomeChanged: partialFailure, failedDomainCount, blockedCount.

**Výstup:** state.syncPartialFailure, syncFailedDomainCount a syncBlockedCount.

**Postup:** Všechny tři hodnoty přesně přenese do copyWith; počty nepřepočítává a neomezuje.

**Vedlejší účinky:** Pouze emit; nepokouší se znovu poslat zablokované položky.

**Chyby a meze:** Žádná lokální validace záporných počtů ani mapování domén. Stav pochází ze SyncOutcome, který listener převádí z !fullSuccess/failedCount/blockedCount.

**Volající a návaznosti:** started.listenSyncOutcome; DashboardPage čte stav pro varování o syncu.

**Čas a souběh:** Jde o poslední známý výsledek, který může zůstat i během dalšího běhu; nezaměňovat s isSyncing.

<a id="symbol-4f7241fa16f46550"></a>
### `DashboardBloc._onConnectivityChanged`

**ID:** `SYMBOL-4f7241fa16f46550` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1062`

```dart
void _onConnectivityChanged(
    DashboardConnectivityChanged event,
    Emitter<DashboardState> emit,
  )
```

Promítne známý stav připojení z ConnectivityService do Přehledu.

**Vstupy:** DashboardConnectivityChanged.isOnline bool.

**Výstup:** state.isOnline s dodanou hodnotou.

**Postup:** Jeden state.copyWith(isOnline:event.isOnline) a emit.

**Vedlejší účinky:** Pouze emit, žádný automatický sync zde nespouští.

**Chyby a meze:** Sama neprověřuje dostupnost serveru, senzoru nebo platnost tokenu; bool od služby není důkaz použitelnosti všech cest.

**Volající a návaznosti:** started.listenConnectivity nad onConnectivityChanged.

**Čas a souběh:** Synchronní reakce; změna online sama v tomto handleru neobnovuje odběry.

<a id="symbol-41e76df74bcd57c8"></a>
### `DashboardBloc._onRefreshRequested`

**ID:** `SYMBOL-41e76df74bcd57c8` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1069`

```dart
Future<void> _onRefreshRequested(
    DashboardRefreshRequested event,
    Emitter<DashboardState> emit,
  )
```

Obslouží registrovanou událost pro ruční obnovení Libre historie.

**Vstupy:** RefreshRequested; aktuální _lluService.isLoggedIn a isConnected.

**Výstup:** Future\<void>; při obou příznacích true await fetchAndSaveHistory(), jinak dokončení bez operace.

**Postup:** Má jediný guard pro přihlášení a připojení Libre. Tato větev nevolá SyncService.sync a přímo neemituje loading nebo loaded.

**Vedlejší účinky:** Může provést síťové stažení a uložení Libre historie uvnitř služby; následná data přicházejí proudy.

**Chyby a meze:** Výjimku fetchAndSaveHistory nechytá. Pro tento event nebylo při hledání v lib nalezeno add z UI; viditelné klepnutí na synchronizační indikátor volá SyncService.sync přímo.

**Volající a návaznosti:** Konstruktor registruje handler; ve scope lib nebyl nalezen producent DashboardRefreshRequested mimo definici/registraci. DashboardPage onTap u sync indikátoru je samostatná cesta.

**Čas a souběh:** Awaituje pouze Libre fetch; není obecným potvrzením dokončeného syncu nebo překreslení všech karet.

<a id="symbol-3e947c9718627ed0"></a>
### `DashboardBloc._onPeriodChanged`

**ID:** `SYMBOL-3e947c9718627ed0` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1080`

```dart
Future<void> _onPeriodChanged(
    DashboardPeriodChanged event,
    Emitter<DashboardState> emit,
  )
```

Uloží nové časové období grafu a přihlásí CGM DB proud s novým cutoffem.

**Vstupy:** DashboardPeriodChanged.hours int; emitter; settings a dosavadní _dbReadingsSub.

**Výstup:** Future\<void>; ihned změní selectedHours, později vymění subscription a navazující DB událost přepočte data.

**Postup:** Emit selectedHours; await setDefaultChartRangeHours(hours); await cancel starého DB subscription; založí watchLastHours(hours).listen a uloží jeho referenci.

**Vedlejší účinky:** Zápis preference a výměna DB odběru; grafové souhrny nejsou přepočítané přímo prvním emitem.

**Chyby a meze:** Nemá validaci hodin ani catch. Selhání zápisu ponechá již změněné selectedHours a starý odběr; selhání pozdější fáze může ponechat odběr zrušený. UI nabízí 3/12/24 h, ale handler přijme libovolný int.

**Volající a návaznosti:** DashboardPage přepínač období; _settings.setDefaultChartRangeHours; GlucoseReadingDao.watchLastHours; period.listenChartRows.

**Čas a souběh:** U více rychlých změn žádná lokální serializace/generace nebrání překryvu awaitů. Cutoff DAO se vytvoří v okamžiku nového subscribe.

<a id="symbol-99b2c43be184059a"></a>
### `DashboardBloc._onPeriodChanged.@listen:1`

**ID:** `SYMBOL-99b2c43be184059a` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1091`

```dart
(rows)
```

Doručí CGM snapshot nového grafového období po jeho přihlášení.

**Stabilní role callbacku:** `dashboard.period.consumeReplacementChartRows`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** List\<GlucoseReadingRow> rows z watchLastHours(event.hours).

**Výstup:** void; add DashboardDbReadingsUpdated(rows).

**Postup:** Předá celý seznam nového subscribe do stejného handleru jako úvodní grafový proud.

**Vedlejší účinky:** Přidání události.

**Chyby a meze:** Bez generation/isClosed/onError; nenese číslo období, kterému snapshot patří.

**Volající a návaznosti:** _onPeriodChanged ukládá _dbReadingsSub; _onDbReadingsUpdated používá aktuální state.selectedHours.

**Čas a souběh:** Při překryvu více změn období mohou snapshot a aktuální vybrané hodiny pocházet z různých kroků; callback nemá ochranu pořadí.

<a id="symbol-4e635d03d6d9cc57"></a>
### `DashboardBloc._onIobUpdated`

**ID:** `SYMBOL-4e635d03d6d9cc57` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1097`

```dart
void _onIobUpdated(
    DashboardIobUpdated event,
    Emitter<DashboardState> emit,
  )
```

Uloží vypočtený IOB společně s informací o dosud nenačtených parametrech účtu.

**Vstupy:** DashboardIobUpdated.iob v jednotkách inzulinu U a parametryNenactene bool.

**Výstup:** state.iob a state.iobParametryNenactene.

**Postup:** Přenese obě pole přes copyWith; zde již nepřepočítává model, neklasifikuje dávky a nevynucuje minimum.

**Vedlejší účinky:** Pouze emit.

**Chyby a meze:** Neodmítá NaN/záporné IOB; správnost a fallback modelu vlastní IobCalculator. Nulové IOB není totéž jako načtené parametry, proto se přenáší samostatný příznak.

**Volající a návaznosti:** _iobUdalost tvoří event z IOB odběru i5 min refresh timeru; karty DashboardPage.

**Čas a souběh:** Používá výsledek v čase výpočtu eventu; timestamp samotného výpočtu tento event nenese.

<a id="symbol-df30fdee23b572cf"></a>
### `DashboardBloc._onDosesUpdated`

**ID:** `SYMBOL-df30fdee23b572cf` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1110`

```dart
void _onDosesUpdated(
    DashboardDosesUpdated event,
    Emitter<DashboardState> emit,
  )
```

Předá poslední místní dávky k vykreslení značek v grafu.

**Vstupy:** DashboardDosesUpdated.doses: List\<InsulinDoseRow>.

**Výstup:** state.recentDoses se stejným seznamem.

**Postup:** Přenese seznam přes copyWith bez kopie, řazení a dodatečného časového filtru.

**Vedlejší účinky:** Pouze emit.

**Chyby a meze:** Zdroj watchRecent(limit:30) filtruje nesmazané a řadí timestamp sestupně, ale nemá 24 h mez. Komentář o posledních 24 h není query kontrakt.

**Volající a návaznosti:** started.listenDoseMarkers; InsulinDoseDao.watchRecent; časové filtrování grafových značek patří následné zobrazovací vrstvě.

**Čas a souběh:** Odběr dávek pro graf je oddělen od IOB, který má jiné okno a žádný tento limit 30.

<a id="symbol-7ec614a9ba909245"></a>
### `DashboardBloc._onHRTimelineUpdated`

**ID:** `SYMBOL-7ec614a9ba909245` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1118`

```dart
void _onHRTimelineUpdated(
    DashboardHRTimelineUpdated event,
    Emitter<DashboardState> emit,
  )
```

Předá dostupnou časovou řadu tepu do grafu Přehledu.

**Vstupy:** DashboardHRTimelineUpdated.hrTimeline: List\<HRDataPoint>, hodnoty tepu dle modelu v bpm.

**Výstup:** state.hrTimeline se stejným seznamem.

**Postup:** Přímý copyWith(hrTimeline:event.hrTimeline) a emit; žádné přepočítání nebo přizpůsobení selectedHours.

**Vedlejší účinky:** Pouze emit.

**Chyby a meze:** Neověřuje pořadí, stáří ani duplicity HR bodů. Neprázdný timeline dodává _loadHRTimeline; prázdný/missing zdroj tam starou sérii automaticky nemaže.

**Volající a návaznosti:** _loadHRTimeline po cache/fetch HealthConnectService; DashboardPage graf.

**Čas a souběh:** Synchronní přenos již načteného snapshotu, nikoli průběžný zdravotní odběr.

<a id="symbol-ca52d209ed685dc7"></a>
### `DashboardBloc._loadHRTimeline`

**ID:** `SYMBOL-ca52d209ed685dc7` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1126`

```dart
Future<void> _loadHRTimeline()
```

Jednorázově a nenápadně doplní volitelný HR průběh z Health Connect.

**Vstupy:** Nově vytvořený HealthConnectService; hasPermissions, getCachedData a případně fetchTodayData.

**Výstup:** Future\<void>; při dostupném neprázdném hrTimeline přidá DashboardHRTimelineUpdated.

**Postup:** Bez oprávnění se vrátí. Neprázdnou cache použije bez fresh fetch; jinak zkusí fetchTodayData a použije pouze neprázdný timeline.

**Vedlejší účinky:** Dotaz na oprávnění, čtení cache a případný Health Connect fetch; přidání události.

**Chyby a meze:** Celé tělo zachytí jakoukoli chybu bez logu či errorMessage. Nenulová cache není v této metodě ověřena časovou čerstvostí; prázdný výsledek nevymaže starý state.hrTimeline.

**Volající a návaznosti:** _onStarted ji spustí bez await; _onHRTimelineUpdated zpracuje výsledek. Používá vlastní novou instanci, není konstruktorovou závislostí blocu.

**Čas a souběh:** Více async kroků bez účtové generace nebo isClosed guard před add; případný add na zavřeném blocu zachytí zdejší catch. Nejde o5 min poll.

<a id="symbol-736737500f9e7cf8"></a>
### `DashboardBloc._onSettingsUpdated`

**ID:** `SYMBOL-736737500f9e7cf8` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1148`

```dart
Future<void> _onSettingsUpdated(
    DashboardSettingsUpdated event,
    Emitter<DashboardState> emit,
  )
```

Obnoví lokální cíle, vyhlazování, hodiny grafu a profilový cíl korekčního textu; při změně priority znovu vybere aktuální senzor.

**Vstupy:** SettingsUpdated; local UserSettings; preference CGM; profil s5 s timeout; currentGlucose v době emitu.

**Výstup:** targetLow/High, cgmSmoothingEnabled, selectedHours, přepočtená zone a případně korekcniCilProfil; při změně preference i nový CGM výběr.

**Postup:** Sekvenčně načte cíle/hodiny/vyhlazování. Best-effort _reloadCgmPreference určí změnu. Profilový getProfile s timeout 5 s může dodat target_postmeal; nalezený profil s null cílem explicitně smaže korekční cíl přes clear flag. Emitne nastavení a zónu aktuální hodnoty. Při preferenceChanged best-effort await _reselectCurrentGlucose.

**Vedlejší účinky:** Čtení nastavení, případná síť profilu a emit; může změnit _cgmPreference.

**Chyby a meze:** První lokální awaity nemají catch. Timeout/chyba/null profil ponechá předchozí korekční cíl. Základní cíle zde neaktualizuje z backendu a termín příští kontroly neobnovuje.

**Volající a návaznosti:** DashboardPage _onAppSettings a lifecycle resumed; reloadCgmPreference/_checkCgmPreferenceChanged přidávají událost. _onPeriodChanged je samostatnou výměnou DB odběru.

**Čas a souběh:** Změna savedHours zde pouze přepíše selectedHours; nezruší a znovu nezaloží watchLastHours. TIR/statistiky ani korekční rychlost nepřepočítá okamžitě. Události mohou během 5 s síťového čekání překrývat jiné handlery.

<a id="symbol-657e6a6e32c2a87c"></a>
### `DashboardBloc._onGarminCIQUpdated`

**ID:** `SYMBOL-657e6a6e32c2a87c` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1213`

```dart
void _onGarminCIQUpdated(
    DashboardGarminCIQUpdated event,
    Emitter<DashboardState> emit,
  )
```

Přenese již získaný Garmin CIQ snapshot do Přehledu.

**Vstupy:** DashboardGarminCIQUpdated.data nullable GarminCIQData.

**Výstup:** state.garminCIQ při nenulové data; null přes copyWith ponechá starou hodnotu.

**Postup:** Použije copyWith(garminCIQ:event.data). Stav nemá explicitní clearGarminCIQ flag.

**Vedlejší účinky:** Pouze emit; síť zde není.

**Chyby a meze:** Null event tedy neznamená vyčištění. Při hledání lib nebyl nalezen producent tohoto eventu mimo definici/handler; HTTP refresh emituje data přímo.

**Volající a návaznosti:** Konstruktor registruje handler; skutečný _onGarminCIQRefresh je jiná cesta přímého emitu.

**Čas a souběh:** Synchronní přenos bez časového/účtového ověření dat.

<a id="symbol-e7d430fb18399a15"></a>
### `DashboardBloc._onGarminCIQRefresh`

**ID:** `SYMBOL-e7d430fb18399a15` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1221`

```dart
Future<void> _onGarminCIQRefresh(
    DashboardGarminCIQRefreshRequested event,
    Emitter<DashboardState> emit,
  )
```

Získá poslední Garmin CIQ data z backendu pro zobrazení v Přehledu.

**Vstupy:** GarminCIQRefreshRequested; vstřikované Dio s jeho autentizací/konfigurací.

**Výstup:** Future\<void>; při nenulovém response.data parsuje GarminCIQData a přímo emitne garminCIQ.

**Postup:** GET /api/v1/garmin-ciq/latest typovaný na Map<String,dynamic>; null tělo ignoruje; nenulové fromJson předá do copyWith.

**Vedlejší účinky:** HTTP GET a případně emit; chyby většinou debugPrint.

**Chyby a meze:** Dio 404 záměrně ignoruje; ostatní Dio chyby vypíší status. Obecné chyby parsování vypíše. Při chybě/null/404 nemaže dřívější data a nenastaví DashboardStatus.error.

**Volající a návaznosti:** _onStarted přidá počáteční událost, jeho Garmin timer a resumed Garmin timer; _onForegroundResumed přidá okamžitou událost.

**Čas a souběh:** Žádný lokální in-flight mutex, account generation nebo isClosed check po await. Pause/close zruší budoucí timer, nikoli již spuštěný HTTP request.

<a id="symbol-518880b6fee76be7"></a>
### `DashboardBloc._onForegroundPaused`

**ID:** `SYMBOL-518880b6fee76be7` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1247`

```dart
void _onForegroundPaused(
    DashboardForegroundPaused event,
    Emitter<DashboardState> emit,
  )
```

Zastaví dva pravidelné síťové pully Přehledu při odchodu aplikace na pozadí.

**Vstupy:** ForegroundPaused; reference _garminCIQTimer a _serverSyncTimer.

**Výstup:** void; oba časovače jsou cancel a reference nastaveny null.

**Postup:** Zruší pouze Garmin poll a server sync timer. Ostatní odběry, IOB refresh a minutový stale/CGM check ponechá běžet.

**Vedlejší účinky:** Zastavení plánování dalších dvou síťových ticků.

**Chyby a meze:** Neruší probíhající Dio/sync Future; není obecným stopem background monitoru nebo alarmů.

**Volající a návaznosti:** DashboardPage.didChangeAppLifecycleState pouze při AppLifecycleState.paused; protějšek _onForegroundResumed.

**Čas a souběh:** Opakovaná pauza je pro tyto nullable reference bezpečná. Není napojena na každé přepnutí spodního tabu; životnost blocu patří page/routeru.

<a id="symbol-674b0bda099c1484"></a>
### `DashboardBloc._onForegroundResumed`

**ID:** `SYMBOL-674b0bda099c1484` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1258`

```dart
void _onForegroundResumed(
    DashboardForegroundResumed event,
    Emitter<DashboardState> emit,
  )
```

Po návratu aplikace obnoví dashboardové síťové pully a hned vyžádá aktuální data.

**Vstupy:** ForegroundResumed; reference síťových timerů; lastSyncAttempt.

**Výstup:** void; okamžitý Garmin refresh event, podmíněný sync, CGM source check a nejvýše jeden timer každého ze dvou druhů podle aktuálních referencí.

**Postup:** Add Garmin refresh; přes ??= založí 5 min Garmin timer. Zavolá _maybeServerSync, add source check a přes ??= založí 5 min server timer.

**Vedlejší účinky:** Události, timery a případná synchronizace.

**Chyby a meze:** Nenačítá samo nastavení; DashboardPage těsně před ním add SettingsUpdated, ale jejich async dokončení není tímto handlerem sekvenčně zaručeno.

**Volající a návaznosti:** DashboardPage lifecycle resumed; _maybeServerSync a dva resumed.periodic callbacky.

**Čas a souběh:** ??= brání vytvoření dalšího timeru jen při nenull referenci. Opakovaný resumed vždy přidá okamžitý Garmin request a source check; nerozlišuje existující HTTP běh.

<a id="symbol-266f91c136822fae"></a>
### `DashboardBloc._onForegroundResumed.@periodic:1`

**ID:** `SYMBOL-266f91c136822fae` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1263`

```dart
(_)
```

Obnoví pětiminutové požadavky Garminu po předchozí pauze.

**Stabilní role callbacku:** `dashboard.resume.requestGarminEvery5m`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Ignorovaný Timer argument; vytvoří se pouze při _garminCIQTimer==null.

**Výstup:** void; add DashboardGarminCIQRefreshRequested.

**Postup:** Každý tick přidá request event stejně jako úvodní Garmin timer.

**Vedlejší účinky:** Event později může vyvolat HTTP GET.

**Chyby a meze:** Bez isClosed/online/in-flight guard; chyba sítě patří _onGarminCIQRefresh.

**Volající a návaznosti:** _onForegroundResumed vlastní obnovenou _garminCIQTimer referenci.

**Čas a souběh:** Pauza jej zruší a vynuluje; callback sám neruší starý nebo právě běžící request.

<a id="symbol-1e71797bea114acd"></a>
### `DashboardBloc._onForegroundResumed.@periodic:2`

**ID:** `SYMBOL-1e71797bea114acd` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1271`

```dart
(_)
```

Obnoví pětiminutový serverový sync poll po pauze.

**Stabilní role callbacku:** `dashboard.resume.requestServerSyncEvery5m`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** Ignorovaný Timer argument; vytvoří se pouze při _serverSyncTimer==null.

**Výstup:** void; _maybeServerSync().

**Postup:** Deleguje lastAttempt debounce a spuštění syncu na helper.

**Vedlejší účinky:** Případná síť/DB synchronizace mimo tento callback.

**Chyby a meze:** Bez vlastního onError nebo isClosed; o offline a paralelním syncu rozhoduje SyncService.

**Volající a návaznosti:** _onForegroundResumed a _maybeServerSync.

**Čas a souběh:** Opakovaný resumed nemusí vytvořit nový timer, ale okamžitou _maybeServerSync žádost má nezávisle na tomto callbacku.

<a id="symbol-4ba6079bd7f82b6a"></a>
### `DashboardBloc._onStalenessTick`

**ID:** `SYMBOL-4ba6079bd7f82b6a` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1279`

```dart
void _onStalenessTick(
    DashboardStalenessTick event,
    Emitter<DashboardState> emit,
  )
```

Přehodnotí stáří současné glykémie a zmenší duální readout i bez nových DB dat.

**Vstupy:** StalenessTick; state.currentGlucose; uložená _perSourceLatest; dosavadní freshSourceReadings a isDataStale.

**Výstup:** Emit pouze při změně boolu stale nebo porovnávaných polí čerstvého seznamu.

**Postup:** Spočítá _isDataStale, znovu filtruje cache přes _freshFrom a porovná ji _sameFreshSet. Při rozdílu zkopíruje jen isDataStale a freshSourceReadings.

**Vedlejší účinky:** Čtení hodin a případný emit.

**Chyby a meze:** Aktuální hodnotu nemaže a nezačne nový DB dotaz. Neobnovuje grafové okno, TIR, statistiky ani vizuální trendy; změnu pouze trendu _sameFreshSet ignoruje.

**Volající a návaznosti:** Minutový stale timer založený ve Started; _isDataStale, _freshFrom, _sameFreshSet.

**Čas a souběh:** Práh se vyhodnocuje při tiku; přechod může čekat do dalšího minutového ticku a používá celé minuty.

<a id="symbol-2d5791e26fc9679f"></a>
### `DashboardBloc._onCgmSourceCheck`

**ID:** `SYMBOL-2d5791e26fc9679f` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1301`

```dart
Future<void> _onCgmSourceCheck(
    DashboardCgmSourceCheckRequested event,
    Emitter<DashboardState> emit,
  )
```

Převede aktuální diagnostický text zdroje do jednoho varovného pruhu v Přehledu.

**Vstupy:** CgmSourceCheckRequested; await _detectCgmSourceWarning(); starý state.cgmSourceWarning.

**Výstup:** Future\<void>; při rozdílu emit nového textu nebo explicitního clearCgmSourceWarning.

**Postup:** Stejný text včetně null vrací bez emitu. Null při rozdílu použije clear flag; nenull nastaví text.

**Vedlejší účinky:** Detektor může zapisovat zrcadlo živosti do prefs; handler sám pouze emitne.

**Chyby a meze:** Null detektoru může znamenat žádný nález i potlačenou chybu. Handler tak při předchozím varování může pruh vymazat po chybě čtení; není důkaz úplného zdraví monitoru.

**Volající a návaznosti:** Started okamžitě i po minutě; _onForegroundResumed a návrat z _CgmSourceWarningBanner._otevrit; existující karta detektoru zůstává autoritou pořadí kontrol.

**Čas a souběh:** Po await nemá vlastní guard uzavření/generace ani serializaci. Výsledky souběžných kontrol mají pořadí podle dokončení.

<a id="symbol-537c86dcc16a2ce5"></a>
### `DashboardBloc._isDataStale`

**ID:** `SYMBOL-537c86dcc16a2ce5` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1314`

```dart
bool _isDataStale(GlucoseReading? reading)
```

Určí vizuální příznak zastaralé aktuální CGM hodnoty.

**Vstupy:** Nullable GlucoseReading reading a DateTime.now().

**Výstup:** bool true při null nebo věku.inMinutes>15, jinak false.

**Postup:** Null okamžitě true; u měření porovná celé minuty Duration. Přesně 15 min i15 min 59 s jsou false; od 16min je true.

**Vedlejší účinky:** Žádný zápis, pouze čtení hodin.

**Chyby a meze:** Neověřuje budoucnost, takže budoucí měření je false. Tento vizuální guard neprokazuje čerstvost pro kalkulačku, selektor nebo alarmy, které mají vlastní kontrakty.

**Volající a návaznosti:** _onStarted, _reselectCurrentGlucose, _onDbReadingsUpdated a _onStalenessTick.

**Čas a souběh:** Závisí na hodinách při volání; stav se automaticky neposune bez další události/ticku.

<a id="symbol-3eb955c1c9af0ea8"></a>
### `DashboardBloc._iobUdalost`

**ID:** `SYMBOL-3eb955c1c9af0ea8` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1320`

```dart
DashboardIobUpdated _iobUdalost(List<InsulinDoseRow> doses)
```

Sestaví dashboardovou událost z aktuálního odhadu IOB a stavu dostupnosti parametrů.

**Vstupy:** List\<InsulinDoseRow> doses z DAO okna; IobCalculator.calculateIob a parametryNactene.

**Výstup:** DashboardIobUpdated s odhadovaným IOB v U a parametryNenactene=!parametryNactene.

**Postup:** Zavolá calculateIob(doses) a přidá samostatný příznak, že parametry nebyly načtené. Samo nefiltruje dávky ani nekopíruje parametry do eventu.

**Vedlejší účinky:** Vlastní metoda jen vytvoří event; model a čas bere statický IobCalculator.

**Chyby a meze:** Bez catch, validace dávkového seznamu a vlastního fallbacku. Popis modelu/filtrování patří do existující IOB reference, ne do odlišného nového vzorce.

**Volající a návaznosti:** iob.listenDoseWindow a started.refreshIob5m; _onIobUpdated uloží obě hodnoty.

**Čas a souběh:** Výpočet a čtení parametryNactene jsou synchronní. Event nenese identitu účtu ani výpočetní timestamp.

<a id="symbol-851c3b2d977779a7"></a>
### `DashboardBloc._prihlasOdberIob`

**ID:** `SYMBOL-851c3b2d977779a7` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1327`

```dart
void _prihlasOdberIob()
```

Vymění reaktivní odběr dávek za odběr s právě účinnou délkou okna IOB.

**Vstupy:** Dosavadní _insulinIobSub; _insulinDao.watchRecentForIob() bez hoursBack.

**Výstup:** void; reference nového StreamSubscription<List\<InsulinDoseRow>>.

**Postup:** Starý subscription cancel spustí unawaited, poté ihned přihlásí nový watchRecentForIob a uloží ho. DAO odvozuje okno z IobCalculator.oknoMin (nejméně 300min, max aktivních DIA).

**Vedlejší účinky:** Zrušení starého a založení nového DB odběru; jeho emise vytvářejí IOB eventy.

**Chyby a meze:** Nečeká na dokončení cancel a nemá onError pro nový proud. Samotná metoda nehlídá isClosed; její parametr listener a nový callback takové guardy mají.

**Volající a návaznosti:** _onStarted a _onIobParametryZmena; callback iob.listenDoseWindow.

**Čas a souběh:** Krátký překryv starého a nového odběru není zde zámkem vyloučen. Cutoff je určen při přihlášení; periodický getRecentForIob má nový cutoff při každém 5 min čtení.

<a id="symbol-61bdc1c8abe1a8b8"></a>
### `DashboardBloc._prihlasOdberIob.@listen:1`

**ID:** `SYMBOL-61bdc1c8abe1a8b8` · **Druh:** callback · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1329`

```dart
(doses)
```

Přepočítá IOB při emisi dávek z právě účinného okna.

**Stabilní role callbacku:** `dashboard.iob.consumeActiveDoseWindow`. Pořadové `@listen:N`/`@periodic:N` se zachovává jako původní identita inventáře.

**Vstupy:** List\<InsulinDoseRow> doses z watchRecentForIob().

**Výstup:** void; pokud bloc otevřený, add _iobUdalost(doses).

**Postup:** Nejprve isClosed guard, potom calculateIob a vytvoření události přes helper.

**Vedlejší účinky:** Přidání IOB eventu; bez zápisu dávky.

**Chyby a meze:** Chyby proudu/výpočtu se zde nechytají; neobsahuje onError.

**Volající a návaznosti:** _prihlasOdberIob ukládá _insulinIobSub; _iobUdalost a _onIobUpdated.

**Čas a souběh:** Kontrola chrání add po close. Starý cancel je unawaited, proto nemusí vyloučit krátkou emisi z dřívějšího okna.

<a id="symbol-0a9abc32e5541337"></a>
### `DashboardBloc._onIobParametryZmena`

**ID:** `SYMBOL-0a9abc32e5541337` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1336`

```dart
void _onIobParametryZmena()
```

Přepne odběr IOB při změně účinných inzulinových parametrů.

**Vstupy:** Beze vstupních argumentů; notifier IobCalculator.zmenaParametru a isClosed.

**Výstup:** void; při otevřeném blocu nový odběr přes _prihlasOdberIob.

**Postup:** Na uzavřeném blocu okamžitý return; jinak delegace na obnovu okna a odběru.

**Vedlejší účinky:** Výměna DB odběru; přepočet přijde až emisí nového proudu.

**Chyby a meze:** Neemitne samostatně a neřeší chybu subscribe/cancel. Sama nenačítá nastavení parametrů ze serveru.

**Volající a návaznosti:** _onStarted připojí listener k IobCalculator.zmenaParametru; close jej odstraní.

**Čas a souběh:** Notifier nese žádný userId; změnu účtu/parametrů zajišťují upstream vlastníci. Zde isClosed chrání pozdní notifikaci po close.

<a id="symbol-77061b953f793887"></a>
### `DashboardBloc.close`

**ID:** `SYMBOL-77061b953f793887` · **Druh:** method · **Deklarace:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:1342`

```dart
Future<void> close()
```

Odpojí dashboardový parametr listener a ukončí evidované odběry a časovače.

**Vstupy:** Osm uložených subscription, čtyři timer reference a _onIobParametryZmena listener.

**Výstup:** Future\<void> vrácený super.close().

**Postup:** Nejprve removeListener IOB, potom zavolá cancel na všech 8 subscription a 4 timer, nakonec return super.close().

**Vedlejší účinky:** Ukončí budoucí doručování evidovaných prostředků; neuzavírá sdílené DAO/repository/Dio.

**Chyby a meze:** Futures jednotlivých StreamSubscription.cancel neawaituje a nepřipojuje catch. Neruší již spuštěné síťové a HR futures. Pokud dvojí Started přepsal reference, close nedohledá staré přepsané prostředky.

**Volající a návaznosti:** BlocProvider životnost DashboardPage a běžný životní cyklus Bloc; listener z _onStarted a všechny vlastněné subscription/timery.

**Čas a souběh:** Vrácené super.close neprokazuje dokončení všech externích cancel nebo async operací. Některé callbacky mají isClosed, většina přímých listen/timer callbacků ho nemá.

Všechny karty mají stav **statická významová revize**. Výpočtové hranice a klinické meze přebírejte z propojených společných karet; text této reference není novým odborným schválením.
