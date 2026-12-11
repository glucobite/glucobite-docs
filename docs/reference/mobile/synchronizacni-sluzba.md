# Reference úplné mobilní synchronizační služby

[Kontext celé služby](../../technika/synchronizacni-sluzba.md) · [Synchronizace telefonu](../../technika/synchronizace.md) · [Fronta a opakování](../../technika/fronta-a-opakovani.md) · [Feed změn](../../technika/feed-zmen.md) · [Výsledek jednoho cyklu](sync-outcome.md)

Tato reference doplňuje 186 skutečně chybějících definic z aktuálního `mobile/lib/data/remote/sync_service.dart`: 4 třídy, 5 konstruktorů, 10 getterů, 118 metod, 4 lokální funkce a 45 callbacků. Úplný syntaktický inventář obsahuje 229 definic. Dalších 43 již má vlastní platné karty, nejsou níže znovu vytvořeny ani přičteny. Enum `StavOdeslaniZnovu` patří mezi tyto starší karty.

Zdroj byl celý přečten 24. října 2026. Úzký analyzer 9.0.0 zpracoval pouze jeho syntaxi bez diagnostiky. Definice mají původní ID; pojmenování lokálních funkcí a callbacků bylo s původní inventurou sjednoceno přes přesný druh a rozsah, nikoli pomocí podobnosti názvů. Nově se nespouštěla aplikace, testovací vstup, HTTP, SQL, lokální preference ani notifikace. SHA a časová osa jsou v pracovní evidenci.

## Již platné karty

| Původní definice | Autoritativní reference |
|---|---|
| `StavOdeslaniZnovu` | [Původní karta](fronta-synchronizace.md#symbol-e2e90360d058c938) |
| `VysledekOdeslaniZnovu` | [Původní karta](fronta-synchronizace.md#symbol-8cd755552480ac80) |
| `VysledekOdeslaniZnovu.new` | [Původní karta](fronta-synchronizace.md#symbol-6ab19d06d182dec4) |
| `SyncService._dohledatIdDavekProSmazani` | [Původní karta](fronta-synchronizace.md#symbol-b5302d65ef50769c) |
| `SyncService._dohledatIdDavekProSmazani.@map:1` | [Původní karta](fronta-synchronizace.md#symbol-2c50263b08bea1cf) |
| `SyncService._dohledatIdDavekProSmazani.@reduce:1` | [Původní karta](fronta-synchronizace.md#symbol-1d05befb751aa221) |
| `SyncService._dohledatIdDavekProSmazani.@map:2` | [Původní karta](fronta-synchronizace.md#symbol-1ece66fdd0c16714) |
| `SyncService._pushVazbyDavek` | [Původní karta](fronta-synchronizace.md#symbol-e079e3ee1e821175) |
| `SyncService._pushVazbyDavek.@where:1` | [Původní karta](fronta-synchronizace.md#symbol-fef011d2219f8b32) |
| `SyncService._davkaCekaNaId` | [Původní karta](fronta-synchronizace.md#symbol-3b3424c5d35e42c1) |
| `SyncService._duvodCekaniNaDavku` | [Původní karta](fronta-synchronizace.md#symbol-508094769f26e86d) |
| `SyncService._duvodCekaniNaJidlo` | [Původní karta](fronta-synchronizace.md#symbol-95e4a297791f4848) |
| `SyncService._duvodCekaniNaJidlo.@where:1` | [Původní karta](fronta-synchronizace.md#symbol-9bf3b7097f3b63cd) |
| `SyncService._duvodCekaniNaJidlo.@any:1` | [Původní karta](fronta-synchronizace.md#symbol-3870d54167da16dc) |
| `SyncService._dohledatIdDavekProVazby` | [Původní karta](fronta-synchronizace.md#symbol-f3a5ce41286051ec) |
| `SyncService.zkusitOdeslatZnovu` | [Původní karta](fronta-synchronizace.md#symbol-a946dbf7f9ec8e47) |
| `SyncService.zkusitOdeslatZnovu.@map:1` | [Původní karta](fronta-synchronizace.md#symbol-a1263b0c02253798) |
| `SyncService.zkusitOdeslatZnovu.@where:1` | [Původní karta](fronta-synchronizace.md#symbol-e0753a2814db6795) |
| `SyncService.zkusitOdeslatZnovu.@where:2` | [Původní karta](fronta-synchronizace.md#symbol-f51ff79234198f1d) |
| `SyncService.zkusitOdeslatZnovu.@where:3` | [Původní karta](fronta-synchronizace.md#symbol-88a10c63c74cfe68) |
| `SyncService.zaraditUpravuJidlaKatalogu` | [Původní karta](katalog-potvrzeni-sync.md#symbol-4103e69eea33ba0c) |
| `SyncService.zaraditUpravuJidlaKatalogu.@transaction:1` | [Původní karta](katalog-potvrzeni-sync.md#symbol-3ef7c858a3ed15dd) |
| `SyncService.zaraditUpravuJidlaKatalogu.@transaction:1.@where:1` | [Původní karta](katalog-potvrzeni-sync.md#symbol-9dc58c6a0c15b58a) |
| `SyncService.upravaJidlaKataloguPayload` | [Původní karta](katalog-potvrzeni-sync.md#symbol-73445ddfb4e3cc11) |
| `SyncService.makraJidlaProServer` | [Původní karta](katalog-potvrzeni-sync.md#symbol-d16fa11eef873a8c) |
| `SyncService.makraJidlaProServer.@forEach:1` | [Původní karta](katalog-potvrzeni-sync.md#symbol-8e2946ba9956ae59) |
| `RozdilKatalogu` | [Původní karta](katalog-rozhodnuti.md#symbol-41fa824560bb57f1) |
| `RozdilKatalogu.new` | [Původní karta](katalog-rozhodnuti.md#symbol-85b87f7d02b5f6ec) |
| `RozdilKatalogu.lisiciSePole` | [Původní karta](katalog-rozhodnuti.md#symbol-a2e8b554715429b0) |
| `SyncService.hodnotyJidlaKatalogu` | [Původní karta](katalog-rozhodnuti.md#symbol-d64324b714689488) |
| `SyncService.hodnotyJidlaZeServeru` | [Původní karta](katalog-rozhodnuti.md#symbol-5b000a1a38a725f4) |
| `SyncService._normalizovatNazev` | [Původní karta](katalog-rozhodnuti.md#symbol-a7712dd8a8649dfa) |
| `SyncService._normalizovatSacharidy` | [Původní karta](katalog-rozhodnuti.md#symbol-c4a1e9b765821443) |
| `SyncService.rozdilnaPoleKatalogu` | [Původní karta](katalog-rozhodnuti.md#symbol-1f3f2585448325d7) |
| `SyncService.nacistRozdilyKatalogu` | [Původní karta](katalog-rozhodnuti.md#symbol-88936874922a0326) |
| `SyncService.nacistRozdilyKatalogu.@where:1` | [Původní karta](katalog-rozhodnuti.md#symbol-1184cddb4b09ab1f) |
| `SyncService.nacistRozdilyKatalogu.@callback:1` | [Původní karta](katalog-rozhodnuti.md#symbol-2bdce75cfbbc1339) |
| `SyncService.vyresitRozdilKatalogu` | [Původní karta](katalog-rozhodnuti.md#symbol-1c6da5607f80a659) |
| `SyncService.vyresitRozdilKatalogu.@transaction:1` | [Původní karta](katalog-rozhodnuti.md#symbol-6d7cff4683f3db1e) |
| `SyncService.textNeodeslanePoleKatalogu` | [Původní karta](sync-hlasky-a-historie.md#symbol-03493164ed8da0fc) |
| `SyncService.textNeodeslanePoleKatalogu.@map:1` | [Původní karta](sync-hlasky-a-historie.md#symbol-b3cc272851e7ba80) |
| `SyncService._hlasitNeodeslatelneDavky` | [Původní karta](sync-hlasky-a-historie.md#symbol-0d572714d8ae6ff6) |
| `SyncService._ukoncitZachranuSmazanouNaServeru` | [Původní karta](sync-hlasky-a-historie.md#symbol-5f4a30d88d4b164a) |

<a id="symbol-de0b8757e321211e"></a>
### `SyncResult`

**ID:** `SYMBOL-de0b8757e321211e` · **Druh:** class · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:41`

```dart
class SyncResult
```

Nese návratovou zprávu jednoho pokusu o synchronizaci pro volajícího.

**Vstupy:** Počty pushed/pulled, skipped, error, details, nullable SyncOutcome a samostatné fullSuccess/partial/blockedCount.

**Výstup:** Objekt s final poli, bez odvozených getterů nebo změny výsledku.

**Postup:** Běžný const konstruktor jen přijme hodnoty; pojmenovaný skipped připraví výsledek obsazeného mutexu. Pole nejsou vzájemně validačně svázána.

**Vedlejší účinky:** Žádný IO; details může obsahovat průběhový text sestavený syncem.

**Chyby a meze:** Přítomnost objektu nebo error=null sama neznamená fullSuccess; offline/skipped mají outcome=null a oba úspěchové příznaky false.

**Volající a návaznosti:** sync a _zrusenoZmenouUctu; Dashboard spouští některé Future bez čtení výsledku, DebugPage a další volající jej mohou awaitovat.

**Čas a souběh:** Objekt nemění final reference, ale odkazovaný SyncOutcome je vlastní mutable nosič; nejde o hluboce neměnný snapshot.

<a id="symbol-2f832312db688dc2"></a>
### `SyncResult.new`

**ID:** `SYMBOL-2f832312db688dc2` · **Druh:** constructor · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:59`

```dart
const SyncResult({
    this.pushed = 0,
    this.pulled = 0,
    this.skipped = false,
    this.error,
    this.details = '',
    this.outcome,
    this.fullSuccess = false,
    this.partial = false,
    this.blockedCount = 0,
  })
```

Sestaví běžný návratový výsledek syncu bez automatického odvození úspěchu.

**Vstupy:** Volitelné pushed/pulled=0, skipped=false, error=null, details prázdné, outcome=null, fullSuccess=false, partial=false, blockedCount=0.

**Výstup:** const SyncResult s přesně dodanými hodnotami.

**Postup:** Inicializuje final pole; nic nevaliduje a netvoří SyncOutcome.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Může vyjádřit i neúplnou kombinaci příznaků; význam určuje konkrétní volající.

**Volající a návaznosti:** sync pro úspěch/offline/chyby; _zrusenoZmenouUctu; dashboard catch používá error=sync-failed.

**Čas a souběh:** Synchronní konstrukce; nespouští ani nečeká na sync.

<a id="symbol-6994a60bb0a6818d"></a>
### `SyncResult.skipped`

**ID:** `SYMBOL-6994a60bb0a6818d` · **Druh:** constructor · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:71`

```dart
const SyncResult.skipped()
      : pushed = 0,
        pulled = 0,
        skipped = true,
        error = null,
        details = 'Another sync in progress',
        outcome = null,
        fullSuccess = false,
        partial = false,
        blockedCount = 0
```

Odliší nový požadavek odmítnutý kvůli již běžícímu syncu.

**Vstupy:** Bez argumentů.

**Výstup:** skipped=true, pushed/pulled/blockedCount=0, error/outcome=null, fullSuccess/partial=false, details=Another sync in progress.

**Postup:** Přiřadí konstantní sadu hodnot.

**Vedlejší účinky:** Žádný IO nebo nový běh.

**Chyby a meze:** Nevrací výsledek běžícího cyklu a nečeká na jeho dokončení.

**Volající a návaznosti:** sync vrací při _isSyncing=true; zkusitOdeslatZnovu převádí na stav bezi.

**Čas a souběh:** Stav platí pro odmítnutý pokus, nikoli pro výsledek souběžného vlastníka mutexu.

<a id="symbol-0b58f76847110b97"></a>
### `SyncService`

**ID:** `SYMBOL-0b58f76847110b97` · **Druh:** class · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:206`

```dart
class SyncService
```

Řídí foreground odeslání místních změn a stahování serverových záznamů napříč datovými doménami.

**Vstupy:** Dio, DB, konektivita, settings, CGM/dávkové DAO; optional rozhodování obnovy katalogu a foto služba; statický AccountScope a DI doplňky.

**Výstup:** SyncResult a broadcast proudy syncing, lastCompleted, outcome; vlastní kurzory/značky v paměti, posledních 20 provozních hlášek a connectivity subscription.

**Postup:** Hlavní sync sekvenčně provede push a pull domén, mezi kroky kontroluje generaci účtu. Vlastní HTTP volá přes _DioVazanyNaUcet; vybrané operace izoluje. Konflikty řeší jednotlivé entity, ne univerzální server-wins. Udržuje oddělené lastAttempt, lastCompleted, lastFullSuccess a server capability v2.

**Vedlejší účinky:** Skutečné HTTP/DB/prefs, fronty, fotografie a nepřímé připomínky/notifikační historie přes závislosti. Zde nic z toho nebylo spuštěno.

**Chyby a meze:** Komentář o univerzálním serverovém čase nebo všech požadavcích nevysvětluje delegované služby: markery většinou používají device now UTC a photo event helper dostává raw Dio. Úspěch agreguje jen hlášené domény; některé doplňky chyby jen logují.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `sync_service.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): Po běžném glucose pushi volá `_pushRucniGlykemieZmeny` (RUN8 B11): úpravy ruční glykémie posílá `PATCH …/glucose/readings/manual/<localUuid>` s hodnotou, smazání `DELETE` na téže cestě. Úprava: 200 potvrdí, 404 vrátí záznam na založení (`pending`), 409 přijme smazání ze serveru, 403/422 označí `rejected`. Smazání: 204/404 potvrdí, 403 označí `rejected`. Síť, 5xx a jiné kódy nechají změnu ve frontě. Výsledný počet se přičte do `totalPushed` a pak se kontroluje generace účtu. Commit `8f1f03814` (APK 1.47.0+63, sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) ve třídě mění jen texty záznamu historie po smazání léčby hypa na jiném zařízení (nově z lokalizace, česky beze změny) a komentář M106 za `_upsertInsulinFromServer` (dřívější TODO je popsané jako vyřešené change-feedem v2); v APK 1.46.2+62 nainstalovaném 17. 11. 2026 jsou texty pevně české a komentář je původní TODO. Synchronizační větve se nemění.

**Volající a návaznosti:** injection sestaví singleton, startListening, await loadLastSync; main/login/dashboard/deník/quickadd/katalog a další UI vyvolávají sync; pending indicator čte stavy a explicitní retry.

**Čas a souběh:** Mutex je paměťový pro tuto instanci, ne distribuovaný nebo mezi isolaty. dispose nečeká na běžící sync, neblokuje nové volání a neruší probíhající HTTP. AccountScope generace je per isolate.

<a id="symbol-fe1938da79c02edc"></a>
### `SyncService.@_DioVazanyNaUcet:1`

**ID:** `SYMBOL-fe1938da79c02edc` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:218`

```dart
()
```

Dá lazy HTTP obalu právě účinnou generaci hlavního běhu.

**Stálá role callbacku:** `sync.http.readActiveRunGeneration`

**Vstupy:** Uzavřené nullable pole _generaceBehu.

**Výstup:** int? aktuální hodnota pole.

**Postup:** Vrátí _generaceBehu bez kopie při konstrukci.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Null není chyba; _hlidat pak zachytí AccountScope.currentGeneration pro jednotlivý request.

**Volající a návaznosti:** SyncService late final _dio→_DioVazanyNaUcet.

**Čas a souběh:** Čte se při každém requestu; mimo běh finally pole vynuluje.

<a id="symbol-92292e67fd1fb9ba"></a>
### `SyncService.syncLog`

**ID:** `SYMBOL-92292e67fd1fb9ba` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:287`

```dart
List<String> get syncLog
```

Dá diagnostickému UI neměnitelnou kopii současných provozních zpráv syncu.

**Vstupy:** Interní _syncLog maximálně 20 zpráv.

**Výstup:** List\<String> vytvořený List.unmodifiable.

**Postup:** Zkopíruje současný seznam do nemodifikovatelného výsledku.

**Vedlejší účinky:** Pouze paměť; skutečné soubory logů se zde nečtou.

**Chyby a meze:** Nejde o sanitizační vrstvu; texty _addLog mohou obsahovat chyby/odpovědi serveru. Nezaměňovat s pacientským deníkem.

**Volající a návaznosti:** DebugPage načítá/ukazuje syncLog.

**Čas a souběh:** Snapshot se pozdějšími _addLog změnami nemění; není to stream zpráv.

<a id="symbol-9f8ec801135b8e9f"></a>
### `SyncService._addLog`

**ID:** `SYMBOL-9f8ec801135b8e9f` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:290`

```dart
void _addLog(String entry)
```

Přidá krátký provozní záznam do diagnostického kruhového seznamu.

**Vstupy:** String entry a lokální DateTime.now().toIso8601String substring 11..19.

**Výstup:** void; v _syncLog přibude [HH:mm:ss] entry.

**Postup:** Přidá text, při délce větší než 20 odstraní první prvek.

**Vedlejší účinky:** Paměťová diagnostika, bez vlastního diskového IO.

**Chyby a meze:** Vstup nijak nerediguje; některé callery přidávají URL nebo tělo chyby. Neotevírá zde skutečné provozní logy.

**Volající a návaznosti:** Hlavní sync i jednotlivé push/pull/helper větve; syncLog getter pro DebugPage.

**Čas a souběh:** Používá hodiny zařízení v místním čase, není serverový audit s garantovaným pořadím mimo tuto instanci.

<a id="symbol-1e1c37f760bab977"></a>
### `SyncService.new`

**ID:** `SYMBOL-1e1c37f760bab977` · **Druh:** constructor · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:306`

```dart
SyncService({
    required Dio dio,
    required AppDatabase db,
    required ConnectivityService connectivity,
    required UserSettingsService settings,
    required GlucoseReadingDao glucoseDao,
    required InsulinDoseDao insulinDao,
    MealRestoreDecisionService? mealRestore,
    MealCatalogPhotoSyncService? catalogPhotos,
  })  : _dioSurovy = dio,
        _db = db,
        _connectivity = connectivity,
        _settings = settings,
        _glucoseDao = glucoseDao,
        _insulinDao = insulinDao,
        _mealRestore =
            mealRestore ?? MealRestoreDecisionService(dio: dio, db: db),
        _catalogPhotos =
            catalogPhotos ?? MealCatalogPhotoSyncService(dio: dio)
```

Připojí sdílené závislosti synchronizační služby bez automatického běhu.

**Vstupy:** required Dio, AppDatabase, ConnectivityService, UserSettingsService, GlucoseReadingDao, InsulinDoseDao; optional mealRestore, catalogPhotos.

**Výstup:** SyncService s uloženými final referencemi a výchozími prázdnými stavy.

**Postup:** Uloží raw Dio; pokud chybí optional služby, vytvoří MealRestoreDecisionService(dio, db) a MealCatalogPhotoSyncService(dio). Account-bound wrapper je late final a vznikne při prvním přístupu.

**Vedlejší účinky:** Jen vytvoření obalů, žádný constructor sync nebo subscribe.

**Chyby a meze:** Bez validace účtu a dostupnosti DB/sítě; použití default foto služby nemění její vlastní best-effort kontrakt.

**Volající a návaznosti:** injection.dart:611–623 předává sdílené optional instance, potom volá startListening/loadLastSync.

**Čas a souběh:** Instance vlastní stream controllery, nikoli životnost sdíleného raw Dio/DB.

<a id="symbol-03569aaad652f178"></a>
### `SyncService.isSyncing`

**ID:** `SYMBOL-03569aaad652f178` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:326`

```dart
bool get isSyncing
```

Zpřístupní aktuální obsazení instančního mutexu syncu.

**Vstupy:** Interní bool _isSyncing.

**Výstup:** bool beze změny.

**Postup:** Vrátí pole; nezjišťuje další proces/instanci nebo backend.

**Vedlejší účinky:** Žádný.

**Chyby a meze:** False samo neprokazuje úspěšný poslední cyklus. Při výjimce setLastSyncAttempt před try/finally může pole zůstat true.

**Volající a návaznosti:** Dashboard a pending/debug UI; hlavní sync kontroluje přímo pole.

**Čas a souběh:** Paměťový aktuální stav, nikoli perzistentní lease.

<a id="symbol-211d275f565d5763"></a>
### `SyncService.syncingStream`

**ID:** `SYMBOL-211d275f565d5763` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:329`

```dart
Stream<bool> get syncingStream
```

Poskytne UI broadcast události začátku a konce hlavního syncu.

**Vstupy:** _syncingController.stream.

**Výstup:** Stream\<bool>.

**Postup:** Vrátí controller stream; true přidává hlavní sync po získání mutexu, false jeho finally.

**Vedlejší účinky:** Přístup k proudu, nikoli nový odběr dat ze serveru.

**Chyby a meze:** Broadcast nemá replay poslední hodnoty; nový posluchač čte také isSyncing. Po dispose je controller zavřený.

**Volající a návaznosti:** DashboardBloc, MealsCatalogPage, pending_sync_indicator.

**Čas a souběh:** Odmítnutý skipped/offline pokus nepublikuje true/false; mimo try před-finally chyba může konec neodeslat.

<a id="symbol-cd5b671f5606c32c"></a>
### `SyncService.lastSyncTime`

**ID:** `SYMBOL-cd5b671f5606c32c` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:339`

```dart
DateTime? get lastSyncTime
```

Vrátí paměťový čas posledního dokončeného hlavního cyklu včetně částečného.

**Vstupy:** _lastSyncTime, načtený z vlastního persisted last_sync_timestamp.

**Výstup:** DateTime?; null před dosud nenačteným/nikdy nedokončeným cyklem.

**Postup:** Vrátí pole; hlavní běh jej nastaví outcome.finishedAt před zápisem do settings.

**Vedlejší účinky:** Žádný vlastní IO.

**Chyby a meze:** Není poslední plný úspěch ani stáří měření. Pokud uložení markeru selže po přiřazení, paměť a perzistence se mohou lišit.

**Volající a návaznosti:** Dashboard časový badge, pending indicator; loadLastSync a sync pole udržují.

**Čas a souběh:** Marker obvykle UTC device now, nikoli server_time z v2 odpovědi.

<a id="symbol-b9bc4e596839d7ee"></a>
### `SyncService.lastSyncStream`

**ID:** `SYMBOL-b9bc4e596839d7ee` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:341`

```dart
Stream<DateTime?> get lastSyncStream
```

Dá UI stream změn posledního dokončení syncu.

**Vstupy:** _lastSyncController.stream.

**Výstup:** Broadcast Stream<DateTime?>.

**Postup:** Vrátí proud; loadLastSync publikuje načtenou hodnotu a běžně dokončený sync nový lastCompleted.

**Vedlejší účinky:** Pouze proud.

**Chyby a meze:** Komentář full-success je starší než skutečná implementace: stream hlásí také částečný doběh. Nereplayuje současnou hodnotu novému subscriberu.

**Volající a návaznosti:** DashboardPage, DebugPage, pending indicator podle callsites; main sync a loadLastSync emitují.

**Čas a souběh:** Hard-aborted outcome tento stream neposune; dispose controller uzavře.

<a id="symbol-b7bb310f6d1bbe87"></a>
### `SyncService.lastSyncAttempt`

**ID:** `SYMBOL-b7bb310f6d1bbe87` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:347`

```dart
DateTime? get lastSyncAttempt
```

Vrátí čas posledního zahájeného hlavního pokusu pro throttling.

**Vstupy:** _lastSyncAttempt načtený v loadLastSync nebo nastavený před hlavním try.

**Výstup:** DateTime? s časem outcome.startedAt.

**Postup:** Pouhé čtení pole.

**Vedlejší účinky:** Žádný.

**Chyby a meze:** Neznamená poslední plný ani částečný úspěch; starý komentář o lastSyncTime není platným kontraktem dnešního getteru lastCompleted.

**Volající a návaznosti:** DashboardBloc úvodní/foreground debounce po 20 s; loadLastSync a sync.

**Čas a souběh:** Skipped/offline guardy před vytvořením outcome značku neposunou.

<a id="symbol-ea2f04b460993304"></a>
### `SyncService.lastCompletedWasPartial`

**ID:** `SYMBOL-ea2f04b460993304` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:355`

```dart
bool get lastCompletedWasPartial
```

Odvodí přetrvávající příznak částečného doběhu z oddělených časových markerů.

**Vstupy:** _lastSyncTime a _lastFullSyncTime.

**Výstup:** false bez completed; jinak full==null nebo completed.isAfter(full).

**Postup:** Porovná oba načtené časy, nikoli nullable in-memory lastOutcome.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Rovné completed/full znamená false; pořadí markerů je technický stav cyklů, ne úplnost každého zdravotního záznamu.

**Volající a návaznosti:** DashboardPage barevný badge; loadLastSync obnoví oba markery po restartu.

**Čas a souběh:** Neodvozuje se z délky od nynějšího času; může zůstat true až do dalšího plného dokončení.

<a id="symbol-87660542957a27e1"></a>
### `SyncService.lastOutcome`

**ID:** `SYMBOL-87660542957a27e1` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:362`

```dart
SyncOutcome? get lastOutcome
```

Vrátí agregátor posledního publikovaného dokončeného nebo tvrdě přerušeného cyklu.

**Vstupy:** Nullable _lastOutcome.

**Výstup:** SyncOutcome? bez kopie.

**Postup:** Přímo vrátí referenci; hlavní/finalize handler ji přiřazuje.

**Vedlejší účinky:** Žádný IO nebo emise.

**Chyby a meze:** SyncOutcome má mutable pole; komentář o neměnném snapshotu neznamená deep immutability. Po restartu může být null při existujících markerech.

**Volající a návaznosti:** DashboardBloc inicializace, DebugPage; _finalizeAbortedOutcome a sync.

**Čas a souběh:** Vrací poslední dokončení, nikoli _activeOutcome současného běhu.

<a id="symbol-9672dd1ec6ef1ee7"></a>
### `SyncService.serverSupportsChangeFeedV2`

**ID:** `SYMBOL-9672dd1ec6ef1ee7` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:369`

```dart
bool? get serverSupportsChangeFeedV2
```

Zpřístupní poslední procesový závěr o dostupnosti v2 endpointu.

**Vstupy:** Nullable _serverSupportsChangeFeedV2.

**Výstup:** bool? null=dosud netestováno, true=validní mapová větev, false=404/neobjekt.

**Postup:** Pouhé čtení pole měněného _pullChangesV2/_changeFeedUnavailable.

**Vedlejší účinky:** Žádný.

**Chyby a meze:** True může doprovázet nedokončené stránkování nebo chybějící volitelné kolekce; není zárukou celé historie všech domén. Transient chyby pole nemusí změnit.

**Volající a návaznosti:** UI může vysvětlit legacy degradaci; main fullSuccess má navíc kontrolu !=false.

**Čas a souběh:** Stav není perzistovaný ani univerzální capability kontrakt konkrétní verze serveru.

<a id="symbol-c6e153b2d5fdb421"></a>
### `SyncService._changeFeedUnavailable`

**ID:** `SYMBOL-c6e153b2d5fdb421` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:380`

```dart
void _changeFeedUnavailable(String reason, {int pulled = 0})
```

Označí v2 feed za nedostupný a zachová tuto degradaci v výsledku domény.

**Vstupy:** String reason; volitelný pulled=0.

**Výstup:** void; capability=false a záznam failed pro change_feed, pokud existuje aktivní outcome.

**Postup:** Nastaví pole a deleguje _domainFail(change_feed, reason, pulled).

**Vedlejší účinky:** Paměťová změna a agregace.

**Chyby a meze:** Nezastaví zbytek legacy pullů, nemění kurzor a sama nic neloguje; mimo hlavní běh se agregátor neaktualizuje.

**Volající a návaznosti:** _pullChangesV2 při 404 s/bez DioException a neobjektové odpovědi 200 payloadu.

**Čas a souběh:** Capability brána hlavního syncu zabrání posunu lastFull i kdyby agregátor neměl error; null má jiný význam než false.

<a id="symbol-125289a29fb6d2e0"></a>
### `SyncService.outcomeStream`

**ID:** `SYMBOL-125289a29fb6d2e0` · **Druh:** getter · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:385`

```dart
Stream<SyncOutcome> get outcomeStream
```

Dá UI broadcast proud agregovaných výsledků hlavního syncu.

**Vstupy:** _outcomeController.stream.

**Výstup:** Stream\<SyncOutcome>.

**Postup:** Vrátí stream; finalizace do něj přidává stejnou referenci outcome uloženou jako lastOutcome.

**Vedlejší účinky:** Pouze proud.

**Chyby a meze:** Není replay; skipped/offline/account_changed výsledek přes tento proud novou hodnotu nepublikuje. Typ outcome není hluboce neměnný.

**Volající a návaznosti:** DashboardBloc outcome subscription, DebugPage a další UI; sync/finalizeAbortedOutcome.

**Čas a souběh:** Událost se publikuje až po vlastních finalizačních await; dispose controller uzavře bez koordinace s běžícím syncem.

<a id="symbol-2bbdff86b08e494f"></a>
### `SyncService._domainOk`

**ID:** `SYMBOL-2bbdff86b08e494f` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:388`

```dart
void _domainOk(String domain, {int pushed = 0, int pulled = 0})
```

Přičte počty úspěšně zpracovaného kroku do jeho domény.

**Vstupy:** domain String, pushed/pulled int default 0; nullable _activeOutcome.

**Výstup:** void; mimo aktivní běh no-op.

**Postup:** Zavolá recordOk; SyncOutcome slučuje počty a sticky failed, takže pozdější OK předchozí failed nesmaže.

**Vedlejší účinky:** Paměťová agregace.

**Chyby a meze:** Není validace úplnosti odpovědi; význam přenášených počtů určuje jednotlivý caller. Nehlášené domény do fullSuccess nevstoupí.

**Volající a návaznosti:** Push/pull kroky a _izolovanyKrok okolní hlavní běh.

**Čas a souběh:** Součet více kroků domény se může lišit od unikátních DB řádků; žádný IO.

<a id="symbol-e8b3d88a79c7b39c"></a>
### `SyncService._domainFail`

**ID:** `SYMBOL-e8b3d88a79c7b39c` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:395`

```dart
void _domainFail(String domain, String error, {int pushed = 0, int pulled = 0})
```

Zaznamená chybu domény a její dosavadní počty bez zastavení celého cyklu.

**Vstupy:** domain, error String a pushed/pulled default 0; _activeOutcome.

**Výstup:** void; agregovaná doména failed nebo no-op mimo hlavní běh.

**Postup:** recordFail sloučí chyby a počty; failed zůstává sticky i po následném OK stejné domény.

**Vedlejší účinky:** Paměťový agregátor.

**Chyby a meze:** Neprovádí retry ani rollback; již zapsané doménové změny zůstávají. Stejné počty mohou caller předat vícekrát.

**Volající a návaznosti:** Jednotlivé chybové větve; _changeFeedUnavailable a _izolovanyKrok.

**Čas a souběh:** SyncOutcome fullSuccess hodnotí pouze zaznamenané domény; blockedCount je samostatný signál.

<a id="symbol-17e9e0cf0213d02d"></a>
### `SyncService._izolovanyKrok`

**ID:** `SYMBOL-17e9e0cf0213d02d` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:407`

```dart
Future<int> _izolovanyKrok(
    String domena,
    StringBuffer log,
    Future<int> Function() krok,
  )
```

Umožní pokračovat další doménou i po ne-Dio chybě vybraného kroku.

**Vstupy:** domena String, StringBuffer log, Future\<int> Function() krok.

**Výstup:** Future\<int> původní count nebo 0 při libovolné zachycené chybě.

**Postup:** Awaituje krok; catch zaloguje dev/log/_addLog, přidá _domainFail a vrátí 0.

**Vedlejší účinky:** Krok může mít vlastní IO a dílčí commity; obal přidá diagnostiku/agregaci.

**Chyby a meze:** Chybu nepřehodí a nedělá rollback. Zachytí i account-cancel Dio, ale následující hlavní checkpoint generace běh zastaví.

**Volající a návaznosti:** Hlavní sync pro úpravy katalogu, push jídelních událostí, pull kategorií/katalogu a dávkové vazby.

**Čas a souběh:** Sekvenčně awaitovaný wrapper; nezajišťuje atomicitu celé domény ani účtu přes každý interní await.

<a id="symbol-b562f02f3ab76f6a"></a>
### `SyncService._finalizeAbortedOutcome`

**ID:** `SYMBOL-b562f02f3ab76f6a` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:426`

```dart
Future<SyncOutcome> _finalizeAbortedOutcome(SyncOutcome outcome)
```

Publikuje částečný výsledek tvrdě přerušeného hlavního cyklu.

**Vstupy:** Mutable SyncOutcome s již zaznamenanou top-level failed doménou.

**Výstup:** Future\<SyncOutcome> se finishedAt a případným blockedCount.

**Postup:** Best-effort countDead; nastaví finishedAt=nowUTC a _lastOutcome; best-effort uloží lastPartialSync; add outcome do controlleru a vrátí stejný objekt.

**Vedlejší účinky:** DB count, zápis markeru a publikace stavu.

**Chyby a meze:** Chyby count/partial markeru potlačí; chyba přidání do zavřeného controlleru není tímto tělem zachycena. Neposune _lastSyncTime/lastFull.

**Volající a návaznosti:** sync v Dio/obecném catch při zachované generaci účtu.

**Čas a souběh:** Neprovádí novou generation kontrolu po každém interním await; nejsou to atomické zápisy relace.

<a id="symbol-b2212c358167e8c9"></a>
### `SyncService.startListening`

**ID:** `SYMBOL-b2212c358167e8c9` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:443`

```dart
void startListening()
```

Spustí automatický sync při oznámení obnovené konektivity.

**Vstupy:** ConnectivityService.onConnectivityChanged.

**Výstup:** void; uložená _connectivitySub.

**Postup:** Přihlásí listen callback; true loguje a volá sync bez await, false nedělá nic.

**Vedlejší účinky:** Nový subscription a případné budoucí sync běhy.

**Chyby a meze:** Opakované volání předchozí subscription nezruší; chybový callback onError není připojen.

**Volající a návaznosti:** injection.dart:621 po konstrukci; callback connectivity.requestSyncOnOnline.

**Čas a souběh:** Neprovádí počáteční sync samotným přihlášením; dispozice ruší jen poslední uloženou referenci.

<a id="symbol-f66a3c94c7e6eb45"></a>
### `SyncService.startListening.@listen:1`

**ID:** `SYMBOL-f66a3c94c7e6eb45` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:444`

```dart
(online)
```

Vyžádá nový hlavní sync při online události konektivity.

**Stálá role callbacku:** `sync.connectivity.requestCycleWhenOnline`

**Vstupy:** bool online.

**Výstup:** void; při true volá sync bez await.

**Postup:** True→dev.log a sync(); false bez operace.

**Vedlejší účinky:** Budoucí HTTP/DB cyklus přes sync.

**Chyby a meze:** Nemá onError ani catch vráceného Future; chyba před try/finally syncu může uniknout.

**Volající a návaznosti:** startListening nad ConnectivityService.

**Čas a souběh:** Výsledek nečte; obsazený mutex odfiltruje hlavní sync.

<a id="symbol-a3cf0cbfb8cd4f9e"></a>
### `SyncService.loadLastSync`

**ID:** `SYMBOL-a3cf0cbfb8cd4f9e` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:452`

```dart
Future<void> loadLastSync()
```

Obnoví tři nezávislé sync markery z perzistentního nastavení.

**Vstupy:** UserSettings getLastSyncTimestamp, getLastFullSync, getLastSyncAttempt.

**Výstup:** Future\<void>; načtená pole a událost lastSyncController s lastCompleted.

**Postup:** Sekvenčně awaituje tři gettery, plný úspěch nikdy neodvozuje z dokončeného. Potom add _lastSyncTime.

**Vedlejší účinky:** Čtení nastavení a emise.

**Chyby a meze:** Bez vlastního catch; selhání přeruší další kroky a může ponechat částečně načtená pole. Controller může být zavřený.

**Volající a návaznosti:** injection.dart:622 awaituje před registrací singletonu.

**Čas a souběh:** Nečte v2 kurzor ani per-entitní pull cursor a neprovádí kontrolu účtové generace uvnitř tohoto loadu.

<a id="symbol-ffcfa612858b1ba9"></a>

**Omezené doplnění z 5. 11. 2026:** Do cyklu po běžném glucose pushi nově vstupuje [přenos úprav a smazání ručních glykémií](#manual-glucose-transport-20261105). Vrácený počet přičte do `totalPushed` a potom zkontroluje generaci účtu. Zbytek této starší karty si ponechává původní datovaný posudek; celá synchronizace se tím nově neposuzuje.
### `SyncService.sync`

**ID:** `SYMBOL-ffcfa612858b1ba9` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:465`

```dart
Future<SyncResult> sync({Duration? glucoseLookback})
```

Provádí jeden sekvenční push/pull cyklus a vrátí i publikuje jeho dílčí výsledek.

**Vstupy:** Optional glucoseLookback; instanční mutex, konektivita, AccountScope.currentGeneration, DB/HTTP/settings/DI služby.

**Výstup:** Future\<SyncResult>: skipped při obsazení, error=offline bez běhu, běžný full/partial výsledek nebo error=account_changed či zachycená top-level chyba.

**Postup:** Po guardech nastaví syncing=true, zachytí generaci a založí outcome. LastAttempt nastaví a AWAITuje jeho uložení ještě PŘED try/finally. Uvnitř try obnoví markery a sekvenčně: oživí outage frontu; DELETE katalogu; POST katalogu; izolovaný PUT katalogu; katalogové fotografie; DELETE jídelních událostí; izolovaný POST/PUT jídel; event fotografie; CGM batch; dávkové upserty+DELETE; v2 feed; legacy meal events; izolované kategorie; izolovaný katalog; hojení mealId; legacy CGM; legacy dávky; izolované vazby; rescue push/pull; BP, HbA1c, váha push a pull; app-events; Libre gap-fill; restore/push nastavení, pera, senzory a případné reminders; postmeal alert drain. Mezi hlavními kroky ověřuje zachycenou generaci. Na konci countDead, finishedAt, fullSuccess=outcome.fullSuccess && capability!=false, lastCompleted vždy a lastFull jen při full. Publikuje last time/outcome a vrátí počty.

**Vedlejší účinky:** HTTP/DB/fronty/perzistence, broadcast stavy, provozní texty, delegované fotografie a připomínky. Není jedna transakce přes všechny domény.

**Chyby a meze:** Chyba uložení lastAttempt před try může opustit metodu s _isSyncing=true a bez finally. Uvnitř try account změna vrací zvláštní výsledek bez chyby do nového účtu; ostatní catch uloží error a finalizeAbortedOutcome. Chyba finalizačních await může sama uniknout. Některé best-effort doplňky jen logují a neblokují fullSuccess; blockedCount sám fullSuccess neblokuje.

**Volající a návaznosti:** main počáteční sync, login, wizard, DashboardBloc/UI, katalog, deník, QuickAdd/rescue/bolus/profile a connectivity listener; jednotlivé pořadové kroky mají vlastní karty.

**Čas a souběh:** Mutex brání souběhu jen téže instance po úvodním guardu. Generace není DB transakcí přes každý await. Device DateTime.now UTC tvoří markery; v2 server_time se zde nepoužívá. Finally uvnitř vymezeného try vynuluje _generaceBehu/_activeOutcome, isSyncing=false a emituje false; dispose s tím nekoordinuje.

<a id="symbol-b32b0a626ae2570a"></a>
### `SyncService.sync.@_izolovanyKrok:1`

**ID:** `SYMBOL-b32b0a626ae2570a` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:532`

```dart
()
```

Předá izolovanému kroku operaci _pushUpravyJidelKatalogu v příslušném místě cyklu.

**Stálá role callbacku:** `sync.cycle.runCatalogEdits`

**Vstupy:** Bez argumentů; uzavřená instance a StringBuffer log.

**Výstup:** Future\<int> z _pushUpravyJidelKatalogu(log).

**Postup:** Pouze vrátí konkrétní helper; _izolovanyKrok jej awaituje a při chybě zaznamená doménu meals.

**Vedlejší účinky:** IO delegovaného _pushUpravyJidelKatalogu.

**Chyby a meze:** Nemá vlastní catch; potlačení a návrat 0 je vlastnost _izolovanyKrok, ne callbacku.

**Volající a návaznosti:** Hlavní sync u domény meals.

**Čas a souběh:** Sekvenční krok hlavního pořadí; není paralelní Future.wait ani samostatný nový běh.

<a id="symbol-d91f2bc6237d23ad"></a>
### `SyncService.sync.@_izolovanyKrok:2`

**ID:** `SYMBOL-d91f2bc6237d23ad` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:567`

```dart
()
```

Předá izolovanému kroku operaci _pushMealEvents v příslušném místě cyklu.

**Stálá role callbacku:** `sync.cycle.runMealEventPush`

**Vstupy:** Bez argumentů; uzavřená instance a StringBuffer log.

**Výstup:** Future\<int> z _pushMealEvents(log).

**Postup:** Pouze vrátí konkrétní helper; _izolovanyKrok jej awaituje a při chybě zaznamená doménu meal_events.

**Vedlejší účinky:** IO delegovaného _pushMealEvents.

**Chyby a meze:** Nemá vlastní catch; potlačení a návrat 0 je vlastnost _izolovanyKrok, ne callbacku.

**Volající a návaznosti:** Hlavní sync u domény meal_events.

**Čas a souběh:** Sekvenční krok hlavního pořadí; není paralelní Future.wait ani samostatný nový běh.

<a id="symbol-d7a30105c0ddf1b4"></a>
### `SyncService.sync.@_izolovanyKrok:3`

**ID:** `SYMBOL-d7a30105c0ddf1b4` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:633`

```dart
()
```

Předá izolovanému kroku operaci _pullCategories v příslušném místě cyklu.

**Stálá role callbacku:** `sync.cycle.runCategoryPull`

**Vstupy:** Bez argumentů; uzavřená instance a StringBuffer log.

**Výstup:** Future\<int> z _pullCategories(log).

**Postup:** Pouze vrátí konkrétní helper; _izolovanyKrok jej awaituje a při chybě zaznamená doménu meals.

**Vedlejší účinky:** IO delegovaného _pullCategories.

**Chyby a meze:** Nemá vlastní catch; potlačení a návrat 0 je vlastnost _izolovanyKrok, ne callbacku.

**Volající a návaznosti:** Hlavní sync u domény meals.

**Čas a souběh:** Sekvenční krok hlavního pořadí; není paralelní Future.wait ani samostatný nový běh.

<a id="symbol-ffa28a14855cbcb8"></a>
### `SyncService.sync.@_izolovanyKrok:4`

**ID:** `SYMBOL-ffa28a14855cbcb8` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:643`

```dart
()
```

Předá izolovanému kroku operaci _pullMealsCatalog v příslušném místě cyklu.

**Stálá role callbacku:** `sync.cycle.runCatalogPull`

**Vstupy:** Bez argumentů; uzavřená instance a StringBuffer log.

**Výstup:** Future\<int> z _pullMealsCatalog(log).

**Postup:** Pouze vrátí konkrétní helper; _izolovanyKrok jej awaituje a při chybě zaznamená doménu meals.

**Vedlejší účinky:** IO delegovaného _pullMealsCatalog.

**Chyby a meze:** Nemá vlastní catch; potlačení a návrat 0 je vlastnost _izolovanyKrok, ne callbacku.

**Volající a návaznosti:** Hlavní sync u domény meals.

**Čas a souběh:** Sekvenční krok hlavního pořadí; není paralelní Future.wait ani samostatný nový běh.

<a id="symbol-683910e762ffeb49"></a>
### `SyncService.sync.@_izolovanyKrok:5`

**ID:** `SYMBOL-683910e762ffeb49` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:680`

```dart
()
```

Předá izolovanému kroku operaci _pushVazbyDavek v příslušném místě cyklu.

**Stálá role callbacku:** `sync.cycle.runDoseLinkPush`

**Vstupy:** Bez argumentů; uzavřená instance a StringBuffer log.

**Výstup:** Future\<int> z _pushVazbyDavek(log).

**Postup:** Pouze vrátí konkrétní helper; _izolovanyKrok jej awaituje a při chybě zaznamená doménu insulin_link.

**Vedlejší účinky:** IO delegovaného _pushVazbyDavek.

**Chyby a meze:** Nemá vlastní catch; potlačení a návrat 0 je vlastnost _izolovanyKrok, ne callbacku.

**Volající a návaznosti:** Hlavní sync u domény insulin_link.

**Čas a souběh:** Sekvenční krok hlavního pořadí; není paralelní Future.wait ani samostatný nový běh.

<a id="symbol-ec108f42c6f6cb30"></a>
### `SyncService._hlidatUcetBehu`

**ID:** `SYMBOL-ec108f42c6f6cb30` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:952`

```dart
void _hlidatUcetBehu(int generaceBehu)
```

Zastaví hlavní sync v checkpointu, jestliže už neplatí jeho účet/session.

**Vstupy:** int generaceBehu zachycená na začátku sync.

**Výstup:** void nebo _BehZrusenZmenouUctu.

**Postup:** Porovná AccountScope.isCurrent a při neshodě vyhodí konstantní interní signal.

**Vedlejší účinky:** Žádný zápis/HTTP; ovlivní další řízení hlavního běhu.

**Chyby a meze:** Neprovádí cancel rozběhnutého requestu ani rollback dřívějších změn.

**Volající a návaznosti:** sync po hlavních doménových krocích a před finálními markery.

**Čas a souběh:** Kontrola platí v okamžiku volání; nezajišťuje stejnost účtu během následujících awaitů.

<a id="symbol-2b240b3115b1ad45"></a>
### `SyncService._zrusenoZmenouUctu`

**ID:** `SYMBOL-2b240b3115b1ad45` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:958`

```dart
SyncResult _zrusenoZmenouUctu(StringBuffer log, Stopwatch stopwatch)
```

Vrátí volajícímu zrušení cyklu kvůli změně účtu bez publikace outcome do nového UI.

**Vstupy:** StringBuffer log, Stopwatch běhu.

**Výstup:** SyncResult(error:account_changed, details, partial:true), outcome=null a výchozí počty 0.

**Postup:** Zastaví stopwatch, přidá pevnou zprávu do dev/log/_addLog a vytvoří výsledek.

**Vedlejší účinky:** Pouze provozní texty v paměti a dev.log; žádné settings značky nebo controller outcome.

**Chyby a meze:** Nevrátí dosavadní totalPushed/pulled a nedělá rollback už dokončených kroků. Konečný syncing=false má na starosti finally hlavního syncu.

**Volající a návaznosti:** sync catch interního signálu, Dio cancel nebo obecné chyby při neaktuální generaci.

**Čas a souběh:** Žádný await; změna generace je signál předchozí session, nikoli chyba serveru nového účtu.

<a id="symbol-ded26da70e83b1e3"></a>
### `SyncService._pushMealEvents`

**ID:** `SYMBOL-ded26da70e83b1e3` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:978`

```dart
Future<int> _pushMealEvents(StringBuffer log)
```

Odešle vytvoření a úpravy místních jídelních událostí z trvalé fronty.

**Vstupy:** StringBuffer log; orphan rows bez serverId; getAllQueued(limit:500) a getPending(limit:500); optional MealPhotoUploadService.

**Výstup:** Future\<int> počtu úspěšných create/update operací.

**Postup:** Doplní chybějící create intents pro orphan UUID mimo všech 500 položek fronty včetně dead/backoff; zvlášť zařadí legacy editace. Z pending množiny nejvýše 500 položek vybere meal_event. Chybějící event odstraní intent; tombstone deleted přenechá DELETE kroku. Se serverId volá PUT helper; bez něj tvoří payload a _pushWithRetry s POST/409 ACK callbacky. Po úspěšném create může registrovat event foto. Nakonec zaznamená doménu meal_events podle anyFailed.

**Vedlejší účinky:** Fronta/DB/HTTP, optional registrace fotografie a doménové počty.

**Chyby a meze:** Limit 500 před filtrem je globální frontové okno, ne 500 meal_event garantovaných položek. Foto registration await zde není lokálně best-effort catch; ne-Dio chybu zachytí hlavní _izolovanyKrok. POST úspěch s null ID může helper počítat jako true, i když ACK pouze odstranil queue.

**Volající a návaznosti:** sync po založení katalogu a DELETE eventů; _zaraditNeodeslaneUpravyZaznamu, _eventToPayload, _pushWithRetry, _pushUpravaZaznamuJidla.

**Čas a souběh:** Snapshot eventu se může během requestu změnit; vytvářecí ACK jej porovná a případně znovu zařadí update. Orphan healer existence ve frontě kontroluje omezeným getAllQueued(limit:500), ne neomezeným setem.

<a id="symbol-fc9b1d0fda43e6ca"></a>
### `SyncService._pushMealEvents.@where:1`

**ID:** `SYMBOL-fc9b1d0fda43e6ca` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:998`

```dart
(q)
```

Vybere meal_event intents z úplnějšího frontového snapshotu pro orphan ochranu.

**Stálá role callbacku:** `sync.mealCreate.selectAlreadyQueuedMealEvents`

**Vstupy:** SyncQueueRow q z getAllQueued(limit:500).

**Výstup:** bool q.entityType==meal_event.

**Postup:** Přesná shoda entityType; attempts/backoff nefiltruje.

**Vedlejší účinky:** Pouze filtrování v paměti.

**Chyby a meze:** Limit 500 byl aplikován před callbackem; nemůže vidět pozdější queue rows mimo tento snapshot.

**Volající a návaznosti:** _pushMealEvents orphan healer.

**Čas a souběh:** Vytváří množinu již zařazených UUID, nikoli frontu připravených HTTP pokusů.

<a id="symbol-f66df5bd914e4707"></a>
### `SyncService._pushMealEvents.@map:1`

**ID:** `SYMBOL-f66df5bd914e4707` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:999`

```dart
(q)
```

Vytáhne UUID již zařazené jídelní události pro orphan lookup.

**Stálá role callbacku:** `sync.mealCreate.collectAlreadyQueuedUuid`

**Vstupy:** SyncQueueRow q po entity meal_event filtru.

**Výstup:** String entityLocalUuid.

**Postup:** Převezme klíč beze změny; toSet mimo callback sloučí duplicity.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Nevaliduje UUID formát ani existenci skutečné události.

**Volající a návaznosti:** _pushMealEvents queuedUuids.

**Čas a souběh:** Snapshot z getAllQueued zahrnuje dead/backoff, ale pouze omezených 500 rows.

<a id="symbol-39e06f265d753d1c"></a>
### `SyncService._pushMealEvents.@where:2`

**ID:** `SYMBOL-39e06f265d753d1c` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1025`

```dart
(p)
```

Vybere jídelní intents z aktuálně připravené fronty.

**Stálá role callbacku:** `sync.mealPush.selectReadyMealEvents`

**Vstupy:** SyncQueueRow p z getPending(limit:500).

**Výstup:** bool entityType==meal_event.

**Postup:** Filtruje typ, a ne operation.

**Vedlejší účinky:** Paměťový výběr.

**Chyby a meze:** Create/update/special intent dále rozlišuje stav skutečné entity, ne tento predicate.

**Volající a návaznosti:** _pushMealEvents před smyčkou HTTP.

**Čas a souběh:** Ready/backoff/pořadí zajišťuje DAO předfiltrem, jde však o 500 globálních ready položek.

<a id="symbol-5c09c64316481eeb"></a>
### `SyncService._pushMealEvents.@onSuccess:1`

**ID:** `SYMBOL-5c09c64316481eeb` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1055`

```dart
(serverId)
```

Potvrdí odpověď 200/201 POST proti původně odeslanému jídelnímu snapshotu.

**Stálá role callbacku:** `sync.mealCreate.ackNewPost`

**Vstupy:** Nullable int serverId z generic retry a uzavřený MealEventRow event.

**Výstup:** Future\<void> z _potvrditZalozeniZaznamuJidla(event, serverId).

**Postup:** Deleguje stejný vytvářecí ACK pro novou i duplicitní serverovou odpověď.

**Vedlejší účinky:** Transakční entity/frontové změny helperu.

**Chyby a meze:** Nullable id se nepřezkouší zde; generic helper může po dokončení callbacku vrátit true i bez navázaného ID.

**Volající a návaznosti:** _pushMealEvents přes _pushWithRetry.

**Čas a souběh:** Snapshot je před requestem; novější edit/delete se rozhoduje z aktuálního row uvnitř ACK helperu.

<a id="symbol-d99fdd7904c54237"></a>
### `SyncService._pushMealEvents.@onDuplicate:1`

**ID:** `SYMBOL-d99fdd7904c54237` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1057`

```dart
(serverId)
```

Potvrdí odpověď 409 duplicate proti původně odeslanému jídelnímu snapshotu.

**Stálá role callbacku:** `sync.mealCreate.ackDuplicatePost`

**Vstupy:** Nullable int serverId z generic retry a uzavřený MealEventRow event.

**Výstup:** Future\<void> z _potvrditZalozeniZaznamuJidla(event, serverId).

**Postup:** Deleguje stejný vytvářecí ACK pro novou i duplicitní serverovou odpověď.

**Vedlejší účinky:** Transakční entity/frontové změny helperu.

**Chyby a meze:** Nullable id se nepřezkouší zde; generic helper může po dokončení callbacku vrátit true i bez navázaného ID.

**Volající a návaznosti:** _pushMealEvents přes _pushWithRetry.

**Čas a souběh:** Snapshot je před requestem; novější edit/delete se rozhoduje z aktuálního row uvnitř ACK helperu.

<a id="symbol-9c7f287789e317b1"></a>
### `SyncService.jeNeodeslanaUpravaJidla`

**ID:** `SYMBOL-9c7f287789e317b1` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1113`

```dart
static bool jeNeodeslanaUpravaJidla(MealEventRow e)
```

Rozpozná živý jídelní záznam se serverovým ID a čekající lokální úpravou.

**Vstupy:** MealEventRow e.

**Výstup:** bool !isDeleted && serverId!=null && status in pending_update/pending.

**Postup:** Vyhodnotí tři podmínky; legacy pending se serverId je také edit.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověří existenci queue položky ani skutečnost, že server ID odpovídá současné generaci.

**Volající a návaznosti:** PUT helper a serverové upsert guardy jídelních událostí.

**Čas a souběh:** Čistý snapshotový predicate; změny po jeho vyhodnocení řeší až navazující ACK/query.

<a id="symbol-72239399ac663d7c"></a>
### `SyncService.upravaZaznamuJidlaPayload`

**ID:** `SYMBOL-72239399ac663d7c` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1119`

```dart
static Map<String, dynamic> upravaZaznamuJidlaPayload(MealEventRow e)
```

Připraví PUT tělo úpravy porce, času a poznámky existujícího jídelního záznamu.

**Vstupy:** MealEventRow e; portionValue/unit, eventTime, note.

**Výstup:** Map portion_value, timestamp UTC; portion_unit jen při trim neprázdném; note jen při nenull.

**Postup:** Jednotku kontroluje trimem, ale posílá původní řetězec. Čas převede UTC ISO8601; null note klíč vynechá.

**Vedlejší účinky:** Pouze vytvoření mapy.

**Chyby a meze:** Neomezuje porci ani nezaručuje smazání poznámky:null vynechaná nemusí znamenat serverový clear.

**Volající a návaznosti:** _pushUpravaZaznamuJidla před PUT meal-events/{id}.

**Čas a souběh:** Nevkládá idempotency_key nebo výživový snapshot; nejde o payload nového jídla.

<a id="symbol-f89899ef71f2d6d7"></a>
### `SyncService._zaraditNeodeslaneUpravyZaznamu`

**ID:** `SYMBOL-f89899ef71f2d6d7` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1128`

```dart
Future<void> _zaraditNeodeslaneUpravyZaznamu(StringBuffer log)
```

Doplní chybějící update intents pro starší lokálně upravené jídelní události.

**Vstupy:** DB rows:notdeleted, serverId nonnull, status pending/pending_update, limit 500; existující queue pro jejich UUID.

**Výstup:** Future\<void>; případný počet nově zařazených update v logu.

**Postup:** Vybere nejvýše 500 vhodných rows bez výslovného řazení; získá všechny queue entity meal_event s UUID v této dávce; každé chybějící zařadí operation update.

**Vedlejší účinky:** DB čtení/enqueue a provozní zprávy.

**Chyby a meze:** Bez vlastní transakce přes výběr a enqueue, bez catch. Existující queue jakéhokoli statusu/pokusu pro UUID zabrání dalšímu založení.

**Volající a návaznosti:** _pushMealEvents před getPending; dva where a dva map callbacky.

**Čas a souběh:** Snapshotová existence fronty může souběžně změnit; řazení limitu 500 není explicitně dáno.

<a id="symbol-a24e36cc8ea2c869"></a>
### `SyncService._zaraditNeodeslaneUpravyZaznamu.@where:1`

**ID:** `SYMBOL-a24e36cc8ea2c869` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1131`

```dart
(t)
```

Vybere nesmazané známé jídelní záznamy čekající na edit push.

**Stálá role callbacku:** `sync.mealEdit.findOrphanedKnownServerEdits`

**Vstupy:** MealEventsTable t.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** isDeleted=false AND serverId IS NOT NULL AND syncStatus IN(pending, pending_update); Žádný časový/účtový filtr; limit 500 a pořadí jsou rodičovské.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Výraz nepřidává userId ani časové okno; maximum 500 řádků a absence orderBy jsou vlastnosti navazujícího selectu.

**Volající a návaznosti:** _zaraditNeodeslaneUpravyZaznamu první dotaz.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-aaa1c32b081b09b4"></a>
### `SyncService._zaraditNeodeslaneUpravyZaznamu.@where:2`

**ID:** `SYMBOL-aaa1c32b081b09b4` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1141`

```dart
(t)
```

Zjistí, jaké queue intents již existují pro zvolenou dávku jídelních editací.

**Stálá role callbacku:** `sync.mealEdit.findIntentsForOrphanCandidates`

**Vstupy:** SyncQueueTable t a radky kandidátů.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** entityType=meal_event AND entityLocalUuid IN(radky.map(localUuid)); Nefiltruje attempts, operation nebo backoff.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Zahrne existující intent i v dead-letter nebo backoff stavu, proto takový intent zabrání duplicitnímu enqueue.

**Volající a návaznosti:** _zaraditNeodeslaneUpravyZaznamu druhý dotaz.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-56e4c6613c10347b"></a>
### `SyncService._zaraditNeodeslaneUpravyZaznamu.@where:2.@map:1`

**ID:** `SYMBOL-56e4c6613c10347b` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1143`

```dart
(r)
```

Dodá kandidátní lokální UUID pro SQL IN seznam frontového hledání.

**Stálá role callbacku:** `sync.mealEdit.projectCandidateUuidIntoSqlIn`

**Vstupy:** MealEventRow r.

**Výstup:** String r.localUuid.

**Postup:** Převezme UUID bez normalizace.

**Vedlejší účinky:** Pouze paměťové hodnoty dotazu.

**Chyby a meze:** Neprovádí žádný DB lookup nebo validaci UUID.

**Volající a návaznosti:** Vnořený map v orphan edit queue where.

**Čas a souběh:** Pořadí UUID neovlivní sémantiku IN; nepřidává další rows mimo prvních 500 kandidátů.

<a id="symbol-a8c50ffaeaa38183"></a>
### `SyncService._zaraditNeodeslaneUpravyZaznamu.@map:1`

**ID:** `SYMBOL-a8c50ffaeaa38183` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1146`

```dart
(q)
```

Sestaví klíče již zařazených edit intents po SQL výběru.

**Stálá role callbacku:** `sync.mealEdit.collectExistingIntentUuid`

**Vstupy:** SyncQueueRow q.

**Výstup:** String entityLocalUuid.

**Postup:** Převezme klíč, následující toSet deduplikuje.

**Vedlejší účinky:** Paměť.

**Chyby a meze:** Nevyhodnocuje operation nebo status; každý nalezený intent zabrání novému enqueue.

**Volající a návaznosti:** _zaraditNeodeslaneUpravyZaznamu zarazene.

**Čas a souběh:** Snapshot existence z druhého query není zamčený proti novým writerům.

<a id="symbol-46e5f1bb135f34d3"></a>
### `SyncService._pushUpravaZaznamuJidla`

**ID:** `SYMBOL-46e5f1bb135f34d3` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1167`

```dart
Future<bool?> _pushUpravaZaznamuJidla(
    SyncQueueRow item,
    MealEventRow event,
    StringBuffer log,
  )
```

Odešle jednu úpravu známého jídelního záznamu a rozliší úspěch, čekání a už-nepotřebný intent.

**Vstupy:** SyncQueueRow item, MealEventRow event, StringBuffer log; aktuální generace.

**Výstup:** Future<bool?> true při 200/201/204 po ACK, false při selhání, null při nepotřebném intentu nebo 404 serverové absence.

**Postup:** Neplatný sid/není edit→delete intent, null. Jinak PUT payload; úspěch po generation guardu potvrzuje snapshot. Neočekávaný status markAttempt.404 Dio po guardu v transakci odstraní tento queue a přepne odpovídající pending/pending_update row synced; 400/422 dead-letter; jiné chyby _zaznamenatChybuFronty.

**Vedlejší účinky:** HTTP PUT, queue/DB změny a provozní zprávy.

**Chyby a meze:** Bez catch ne-Dio.404 větev neověřuje portion/note změny a neoznačuje isDeleted; čeká na serverový tombstone zvlášť. Některé chybové frontové zápisy nejsou po vlastním explicitním generation guardu, byť HTTP wrapper změnu účtu signalizuje.

**Volající a návaznosti:** _pushMealEvents pro každý event se serverId; _potvrditUpravuZaznamuJidla.

**Čas a souběh:** Zachytí generaci před HTTP; nejde o transakci přes request. ACK podmínky jsou přesně v další kartě.

<a id="symbol-d263d38f5a928d7b"></a>
### `SyncService._pushUpravaZaznamuJidla.@transaction:1`

**ID:** `SYMBOL-d263d38f5a928d7b` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1200`

```dart
()
```

Po 404 meal PUT uzavře daný queue intent a stav pending řádku.

**Stálá role callbacku:** `sync.mealEdit.closeRouter404Intent`

**Vstupy:** Uzavřené item, event a DB.

**Výstup:** Future\<void> v db.transaction.

**Postup:** deleteById(item.id), potom update row podle localId a status pending/pending_update na synced+now.

**Vedlejší účinky:** Transakční DB/queue zápisy.

**Chyby a meze:** Neoznačí isDeleted a neporovnává právě odeslaný obsah; je to specifické uzavření serverové absence, ne běžný CAS ACK.

**Volající a návaznosti:** 404 větev _pushUpravaZaznamuJidla.

**Čas a souběh:** HTTP/kontrola generace proběhly před transakcí; během ní není nová kontrola účtu.

<a id="symbol-978559f2462c9903"></a>
### `SyncService._pushUpravaZaznamuJidla.@transaction:1.@where:1`

**ID:** `SYMBOL-978559f2462c9903` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1204`

```dart
(t)
```

Omezí 404 uzavření na stejný lokální záznam ještě v pending editačním stavu.

**Stálá role callbacku:** `sync.mealEdit.matchPendingRowForRouter404`

**Vstupy:** MealEventsTable t, event snapshot.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** localId=event.localId AND syncStatus IN(pending, pending_update); Neověří isDeleted, portionValue, čas ani note.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Neověří isDeleted ani změnu porce, času nebo poznámky během requestu; jde o uzavření 404, nikoli obsahový ACK.

**Volající a návaznosti:** _pushUpravaZaznamuJidla 404 transakce update.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-edf4a927c3f58820"></a>
### `SyncService._potvrditUpravuZaznamuJidla`

**ID:** `SYMBOL-edf4a927c3f58820` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1240`

```dart
Future<void> _potvrditUpravuZaznamuJidla(MealEventRow snapshot)
```

Podmíněně označí právě odeslanou jídelní editaci jako synchronizovanou a odstraní její frontu.

**Vstupy:** MealEventRow snapshot.

**Výstup:** Future\<void>; update může zasáhnout 0 nebo 1 row; queue se maže jen při potvrzeno>0.

**Postup:** V db.transaction update kde localId shodný, isDeleted=false, syncStatus shodný, portionValue, portionUnit a eventTime shodné se snapshotem. Zapíše synced a updatedAtLocal=now. Při zásahu deleteByEntity(meal_event, snapshot.UUID).

**Vedlejší účinky:** Transakční DB změna stavu a fronty.

**Chyby a meze:** Guard NEPOROVNÁVÁ note, serverId, mealId nebo UUID obsahu row. Tvrzení o kompletní shodě veškerého obsahu by bylo příliš široké; změna pouze note podmínku neporuší.

**Volající a návaznosti:** _pushUpravaZaznamuJidla po úspěšném PUT.

**Čas a souběh:** Síť je mimo transakci. CAS porovnává přesné typové hodnoty vyjmenovaných polí, ne všechny pozdější lokální mutace.

<a id="symbol-9ad427caae24542a"></a>
### `SyncService._potvrditUpravuZaznamuJidla.@transaction:1`

**ID:** `SYMBOL-9ad427caae24542a` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1241`

```dart
()
```

Spojí podmíněný row ACK a smazání jídelní fronty.

**Stálá role callbacku:** `sync.mealEdit.commitConditionalPutAck`

**Vstupy:** MealEventRow snapshot, DB.

**Výstup:** Future\<void>.

**Postup:** Update podle přesného vyjmenovaného predicate nastaví synced/now; jen při affected>0 deleteByEntity(meal_event, UUID).

**Vedlejší účinky:** DB row/fronta v transakci.

**Chyby a meze:** Nezaměňovat s plným porovnáním veškerého obsahu; predicate neobsahuje note.

**Volající a návaznosti:** _potvrditUpravuZaznamuJidla.

**Čas a souběh:** Nepotvrzený výsledek s 0 řádky ponechá queue; server HTTP není součást transakce.

<a id="symbol-144ac4670de8a4c2"></a>
### `SyncService._potvrditUpravuZaznamuJidla.@transaction:1.@where:1`

**ID:** `SYMBOL-144ac4670de8a4c2` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1244`

```dart
(t)
```

Porovná přesně pole používaná pro ACK jídelního PUT.

**Stálá role callbacku:** `sync.mealEdit.matchPutSnapshotFields`

**Vstupy:** MealEventsTable t, snapshot.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** localId=snapshot.localId AND isDeleted=false AND status=snapshot.status AND portionValue=snapshot.portionValue AND portionUnit=snapshot.portionUnit AND eventTime=snapshot.eventTime; NOTE, mealId, serverId a nutrition nejsou porovnávané.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Neobsahuje note, mealId, serverId ani výživu. Změna pouze poznámky proto tuto podmínku neporuší.

**Volající a návaznosti:** Podmíněná transakce PUT ACK.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-565debe7fc0befaa"></a>
### `SyncService._potvrditZalozeniZaznamuJidla`

**ID:** `SYMBOL-565debe7fc0befaa` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1267`

```dart
Future<void> _potvrditZalozeniZaznamuJidla(
    MealEventRow snapshot,
    int? serverId,
  )
```

Naváže POST/409 odpověď na původní jídelní záznam a zachová mezitím upravenou nebo smazanou verzi.

**Vstupy:** MealEventRow snapshot, int? serverId.

**Výstup:** Future\<void>; případné serverId/status/update queue.

**Postup:** V transakci načte současný row podle UUID a smaže všechny jeho meal_event intents. Při null serverId nebo chybějícím row skončí. Smazaný→deleted; živý s rozdílnou porcí, jednotkou, časem nebo note→pending_update; jinak synced. Aktualizuje podle UUID serverId/status/updatedAtLocal; jen pro změněný živý row enqueue update.

**Vedlejší účinky:** DB lookup, fronta a row v jedné transakci.

**Chyby a meze:** Null ID stále vede k předchozímu smazání queue; helper nevrací bool o skutečném potvrzení. Neověřuje jiné změny typu mealId nebo výživový snapshot.

**Volající a návaznosti:** _pushMealEvents onSuccess i onDuplicate _pushWithRetry.

**Čas a souběh:** Totožný ACK používá POST a 409; 409 parser generic helperu čte pouze top-level id, ne všechny vnořené serverové tvary.

<a id="symbol-66f9f17b70168c3f"></a>
### `SyncService._potvrditZalozeniZaznamuJidla.@transaction:1`

**ID:** `SYMBOL-66f9f17b70168c3f` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1276`

```dart
()
```

Naváže POST identitu a připraví případnou následnou editaci ve frontě.

**Stálá role callbacku:** `sync.mealCreate.commitPostIdentityAndFollowupState`

**Vstupy:** snapshot, nullable serverId a DB.

**Výstup:** Future\<void>, může předčasně skončit po smazání fronty.

**Postup:** Načte aktuální UUID row, smaže jeho intents; bez row/ID return. Ze současného isDeleted nebo rozdílu porce/jednotky/času/note zvolí deleted/pending_update/synced; zapíše id/status a pro pending_update enqueue update.

**Vedlejší účinky:** Transakční lookup, row a queue.

**Chyby a meze:** Předčasný return s null ID již odstranil queue; nezaručuje platné serverové ID.

**Volající a návaznosti:** _potvrditZalozeniZaznamuJidla.

**Čas a souběh:** Snapshot vs současný row se porovná uvnitř transakce; další pole nejsou spouštěč editace.

<a id="symbol-d6088ea5aa2af849"></a>
### `SyncService._potvrditZalozeniZaznamuJidla.@transaction:1.@where:1`

**ID:** `SYMBOL-d6088ea5aa2af849` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1298`

```dart
(t)
```

Zaměří update identity právě odeslaného jídelního UUID.

**Stálá role callbacku:** `sync.mealCreate.locateUuidForPostAck`

**Vstupy:** MealEventsTable t, snapshot.localUuid.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** localUuid=snapshot.localUuid; Samotný where nemá status nebo contents CAS; stav rozhodl rodič podle načteného aktuálního row.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Samotný predicate nechrání status ani obsah; výsledný status byl zvolen podle aktuálního řádku načteného dříve v téže transakci.

**Volající a návaznosti:** Transakce POST ACK update.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-05d7ddca4c336552"></a>
### `SyncService._pushDeletedMealEvents`

**ID:** `SYMBOL-05d7ddca4c336552` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1323`

```dart
Future<int> _pushDeletedMealEvents(StringBuffer log)
```

Odešle tombstones jídelních událostí před jejich běžným pushem.

**Vstupy:** StringBuffer log; maximálně 200 rows isDeleted=true, status deleted bez explicitního řazení.

**Výstup:** Future\<int> počtu dokončených lokálních DELETE intentů.

**Postup:** Pro každou row kontroluje generaci; bez serverId volá hotovo lokálně, se sid DELETE meal-events/{id}; 200/204/404 i 404 exception bere jako hotovo. Jiné statusy/chyby jen ponechají row a anyFailed. Hotovo transakčně maže frontu a přepíná status synced.

**Vedlejší účinky:** HTTP DELETE, DB/fronta, doménový výsledek meal_events.

**Chyby a meze:** Neimplementuje zde retry/backoff queue pro tombstone; příští sync zkusí zbylé. Protože bez serverId neprovádí lookup ztraceného POSTu, nelze tuto větev popsat jako univerzální serverové dohledání.

**Volající a návaznosti:** sync před _pushMealEvents; lokální funkce hotovo; test wrapper.

**Čas a souběh:** Generation guard před iterací i po HTTP; lokální hotovo má vlastní DB await uvnitř transakce bez další generace.

<a id="symbol-4cbd55b0abc2f8f1"></a>
### `SyncService._pushDeletedMealEvents.@where:1`

**ID:** `SYMBOL-4cbd55b0abc2f8f1` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1326`

```dart
(t)
```

Vybere jídelní tombstones pro DELETE fázi.

**Stálá role callbacku:** `sync.mealDelete.selectPendingTombstones`

**Vstupy:** MealEventsTable t.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** isDeleted=true AND syncStatus=deleted; Rodič používá limit 200; není orderBy ani userID filtr.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Neomezuje uživatele ani čas a nemá vlastní pořadí; rodič přidá limit 200.

**Volající a návaznosti:** _pushDeletedMealEvents select.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-b2b5ca09422a91ea"></a>
### `SyncService._pushDeletedMealEvents.hotovo`

**ID:** `SYMBOL-b2b5ca09422a91ea` · **Druh:** function · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1338`

```dart
Future<void> hotovo(MealEventRow ev)
```

Uzavře jeden jídelní tombstone po potvrzení serveru nebo bez známého serverového ID.

**Vstupy:** MealEventRow ev a uzavřené count z DELETE smyčky.

**Výstup:** Future\<void>; po transakci count++ bez ohledu na počet row write.

**Postup:** Transakčně deleteByEntity(meal_event, UUID), update where localId a status deleted na synced + updatedAtLocal; isDeleted ponechá.

**Vedlejší účinky:** DB/fronta a lokální čítač.

**Chyby a meze:** Neověřuje isDeleted ani původní obsah při update; že status changed může znamenat 0 rows, ale count přesto vzroste.

**Volající a návaznosti:** Pouze lokální _pushDeletedMealEvents.

**Čas a souběh:** Jedna transakce pro row/frontu, nikoli HTTP; využívá původně načtený snapshot ev.

<a id="symbol-edef1fb05ae3f117"></a>
### `SyncService._pushDeletedMealEvents.hotovo.@transaction:1`

**ID:** `SYMBOL-edef1fb05ae3f117` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1339`

```dart
()
```

Uzavře frontové intents a status jednoho dokončeného meal DELETE.

**Stálá role callbacku:** `sync.mealDelete.commitLocalCompletion`

**Vstupy:** Uzavřené ev, DB.

**Výstup:** Future\<void>.

**Postup:** deleteByEntity(meal_event, ev.UUID); update podle localId/status deleted na synced+now, isDeleted beze změny.

**Vedlejší účinky:** Transakční row/queue zápisy.

**Chyby a meze:** Počet completed rodič zvýší i pokud update ovlivní 0 rows.

**Volající a návaznosti:** Lokální funkce hotovo v _pushDeletedMealEvents.

**Čas a souběh:** Síťová operace už skončila nebo ID chybělo; není zde test serverové existence.

<a id="symbol-189de086ef6102bd"></a>
### `SyncService._pushDeletedMealEvents.hotovo.@transaction:1.@where:1`

**ID:** `SYMBOL-189de086ef6102bd` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1346`

```dart
(t)
```

Omezí lokální uzavření meal DELETE na stále čekající status téhož row.

**Stálá role callbacku:** `sync.mealDelete.matchStillPendingDeletedStatus`

**Vstupy:** MealEventsTable t, ev.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** localId=ev.localId AND syncStatus=deleted; isDeleted guard zde samostatně není.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Samostatně nekontroluje isDeleted. Pokud se status během HTTP změnil, update může zasáhnout 0 řádků, ale rodič přesto zvýší count.

**Volající a návaznosti:** hotovo transaction update.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-fccf18ca437199a1"></a>
### `SyncService.pushDeletedMealEventsForTest`

**ID:** `SYMBOL-fccf18ca437199a1` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1398`

```dart
Future<int> pushDeletedMealEventsForTest()
```

Zpřístupní odeslání jídelních tombstones bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushDeletedMealEvents.

**Postup:** Přímo vrátí _pushDeletedMealEvents(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** HTTP DELETE jídelních událostí a lokální uzavření jejich fronty.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushDeletedMealEvents; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 2 míst volání v testových zdrojích; například [mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:441](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-bf9d3763daabd3cf); [mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:610](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-6dcf60b363188200). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-9c8e07c05a7bfc86"></a>
### `SyncService._pushDeletedMeals`

**ID:** `SYMBOL-9c8e07c05a7bfc86` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1406`

```dart
Future<int> _pushDeletedMeals(StringBuffer log)
```

Doručí dříve lokálně smazané katalogové položky a potom je fyzicky odstraní z telefonu.

**Vstupy:** mealDao.getDeletedWithServerId a log.

**Výstup:** Future\<int> dokončených DELETE katalogu.

**Postup:** Pro každý tombstone DELETE meals/{serverId}; 200/204/404→hardDeleteMeal(local.id), count++; 404 exception stejně. Jiná Dio chyba anyFailed; výsledná doména meals.

**Vedlejší účinky:** Síť DELETE a hard delete lokálního katalogového row.

**Chyby a meze:** Neočekávaný nevyhozený status pouze loguje a nenastaví anyFailed. Ostatní ne-Dio chyby propadnou hlavnímu sync catch. Není lokální generace v těle; HTTP wrapper hlídá request.

**Volající a návaznosti:** sync první doménová mazací fáze před pull katalogu.

**Čas a souběh:** Žádný persisted retry counter zde; opakovaný další sync zachytí zbylé tombstones.

<a id="symbol-c16f5f9a44510d67"></a>
### `SyncService._resolveCategoryServerId`

**ID:** `SYMBOL-c16f5f9a44510d67` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1449`

```dart
Future<int?> _resolveCategoryServerId(int? localCategoryId)
```

Přeloží známé lokální ID kategorie na serverové pro vytvoření katalogového jídla.

**Vstupy:** Nullable localCategoryId.

**Výstup:** Future<int?>; null pro null nebo nenalezenou/nenavázanou kategorii.

**Postup:** getById(localCategoryId), potom cat?.serverId.

**Vedlejší účinky:** DB čtení.

**Chyby a meze:** Nevytváří serverovou kategorii a nezkouší interpretovat vstup jako legacy server ID; to řeší samostatný helper pro edit.

**Volající a návaznosti:** _pushLocalMeals a kontrola neodeslaných polí editace.

**Čas a souběh:** Jeden async lookup; bez cache nebo default cizího ID.

<a id="symbol-d629aa8665be8d63"></a>
### `SyncService._kategorieJednoznacneNaServeru`

**ID:** `SYMBOL-d629aa8665be8d63` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1473`

```dart
Future<int?> _kategorieJednoznacneNaServeru(int? categoryId)
```

Povolí serverové ID kategorie pouze tehdy, když legacy a současná interpretace lokálního čísla nejsou v konfliktu.

**Vstupy:** Nullable categoryId; mealCategoryDao getById a findByServerId.

**Výstup:** Future<int?> serverové ID nebo null při nejasnosti/nenalezení.

**Postup:** Null→null. Načte obě interpretace. Není lokální row→vezme serverovou; není serverová nebo je totéž lokální row→lokální.serverId; jinak null.

**Vedlejší účinky:** Dvě DB čtení.

**Chyby a meze:** Null znamená vynechání category_id v PUT, ne smazání kategorie. Nevybírá potichu jednu ze dvou různých kategorií.

**Volající a návaznosti:** _pushUpravyJidelKatalogu před tvorbou payloadu.

**Čas a souběh:** Výsledky dvou await nejsou jeden transakční snapshot; neprovádí opravu historických řádků.

<a id="symbol-61b97fbe10a9afcc"></a>
### `SyncService._pushLocalMeals`

**ID:** `SYMBOL-61b97fbe10a9afcc` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1489`

```dart
Future<int> _pushLocalMeals(StringBuffer log)
```

Zakládá místní katalogová jídla a řeší 409 jako navázání nebo uživatelské rozhodnutí o obnově.

**Vstupy:** mealDao.getAll; mealRestore.pendingLocalIds; local rows bez serverId mimo čekárnu.

**Výstup:** Future\<int> počtu přijatých nebo zpracovaných 409 položek; odložené is_active=false se nezapočítají.

**Postup:** POST meals s normalizovaným klíčem, serverovou kategorií, porcí a přípustnými známými živinami/původem.200/201 uloží nenull id, ale count zvýší i bez ID.409 čte plochý, error, detail obal pro id/is_active. S id+inactive odloží k otázce a pokračuje. S id naváže; bez id best-effort hledá přes search?q=name přesnou shodu názvu.409 pak count++ i při nenalezení.

**Vedlejší účinky:** Síť, DB serverId a čekárna obnovení; provozní logy.

**Chyby a meze:** Není obecné retry/backoff této větve. Ne-Dio cast/DB chyba propadne.409 bez úspěšného dohledání může být započítán bez navázání; neprohlašovat count za garantovaný počet nových serverových rows.

**Volající a návaznosti:** sync po DELETE katalogu a před událostmi; _mealNameToKey, _resolveCategoryServerId, makraJidlaProServer, zdrojJidlaProServer, MealRestoreDecisionService.

**Čas a souběh:** Sekvenční smyčka; čekárna zabraňuje každému dalšímu POST stejné odložené položky. Generaci vlastních requestů hlídá wrapper, nikoli každý následný DB await.

<a id="symbol-881340b0d00b75b5"></a>
### `SyncService._pushLocalMeals.@where:1`

**ID:** `SYMBOL-881340b0d00b75b5` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1497`

```dart
(m)
```

Vybere katalogová jídla bez server ID, která nečekají na rozhodnutí o obnově.

**Stálá role callbacku:** `sync.catalogCreate.excludeRestoreDecisionQueue`

**Vstupy:** MealsTableData m a Set waiting localIDs.

**Výstup:** bool serverId==null && !waiting.contains(m.id).

**Postup:** Vyřadí již navázané i odložené 409 rows.

**Vedlejší účinky:** Paměťový výběr.

**Chyby a meze:** Predicate sám neověřuje isActive; vstup má konkrétní kontrakt DAO getAll.

**Volající a návaznosti:** _pushLocalMeals localOnly.

**Čas a souběh:** Waiting je snapshot před smyčkou, nové odložení se přidává v další větvi.

<a id="symbol-134ff46e0208720d"></a>
### `SyncService.zdrojJidlaProServer`

**ID:** `SYMBOL-134ff46e0208720d` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1828`

```dart
static String? zdrojJidlaProServer(String? zdroj)
```

Omezí původ nové katalogové položky na povolené běžné klientské zdroje.

**Vstupy:** String? zdroj.

**Výstup:** Stejný řetězec pro manual/barcode/food_db, jinak null.

**Postup:** contains v konstantním tříprvkovém seznamu; import/ai/neznámý/null se neposílá.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Neověřuje pravdivost deklarovaného původu ani nezmění lokální source; null znamená vynechání POST pole.

**Volající a návaznosti:** _pushLocalMeals přidá source jen při nenull výsledku.

**Čas a souběh:** Čistá synchronní funkce; potvrzení AI přes PUT používá jinou explicitní větev.

<a id="symbol-7c944f24b9efa681"></a>
### `SyncService.neodeslanaPoleKatalogu`

**ID:** `SYMBOL-7c944f24b9efa681` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1846`

```dart
static List<String> neodeslanaPoleKatalogu({
    required MealsTableData telefon,
    required Map<String, dynamic> odeslano,
    required Object? odpovedServeru,
    int? kategorieTelefonuNaServeru,
  })
```

Najde rozdíly editace katalogu, které by se při potvrzení mohly tiše ztratit.

**Vstupy:** telefon MealsTableData, odeslano Map, odpovedServeru Object?, optional server ID lokální kategorie.

**Výstup:** List\<String> problematických API klíčů v pořadí kontrol.

**Postup:** Ne-Map odpověď→prázdný seznam. Pro name/carbs/porci/jednotku porovná vynechaná pole, pokud je odpověď obsahuje, přes normalizované katalogové hodnoty. Sacharidy a 5 maker navíc porovná i odeslané s vrácenými:null/null stejné, číselná absolutní tolerance 1e-6. U vynechané kategorie za shodu považuje server null nebo číslo odpovídající lokální či přeložené kategorii.

**Vedlejší účinky:** Jen porovnání v paměti.

**Chyby a meze:** Chybějící serverový klíč se neověří. Ne-Map odpověď nelze číst jako důkaz skutečného uložení; vrátí nic problematického. Špatné typy Map/numeric cast mohou vyhodit. is_favorite a AI source zde zvlášť neporovnává.

**Volající a návaznosti:** _pushUpravyJidelKatalogu při úspěšném PUT; hodnotyJidlaKatalogu, hodnotyJidlaZeServeru a rozdilnaPoleKatalogu jsou stávající karty.

**Čas a souběh:** Snapshot telefon je před requestem; při novější lokální editaci odstraní caller pouze staré queue.id, nikoli novější intent.

<a id="symbol-8ae6b66ab3dede3a"></a>
### `SyncService._pushUpravyJidelKatalogu`

**ID:** `SYMBOL-8ae6b66ab3dede3a` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1933`

```dart
Future<int> _pushUpravyJidelKatalogu(StringBuffer log)
```

Odešle queued PUT editace katalogových jídel a zachová neodeslaná nebo blokovaná pole.

**Vstupy:** getPending(limit:500), filter entityType meal; AccountScope generace; meal ID parsované z entityLocalUuid.

**Výstup:** Future\<int> počtu HTTP 200/201/204, počítaných před testem neodeslaných polí.

**Postup:** Chybějící/neaktivní jídlo→delete intent; bez sid čeká. Sestaví payload s jednoznačnou kategorií a případným potvrzením AI; PUT. Úspěch/generation guard→count++, porovnání neodeslaných polí; neshody dead-letter bez anyFailed v této větvi, jinak smaže jen původní queue.id. Neočekávaný status markAttempt+failed.404 intent pryč; 400/422 dead-letter+failed; jiné _zaznamenatChybuFronty+failed.

**Vedlejší účinky:** HTTP, frontové operace, doménový stav meals a provozní hlášky.

**Chyby a meze:** Neodeslaná pole po úspěšném HTTP mohou zvýšit blockedCount a count bez failed domény; blocked sám main fullSuccess neblokuje. Limit 500 je před filtrem entity. Ne-Dio chyby izoluje hlavní obal.

**Volající a návaznosti:** sync izolovaně po založení lokálních jídel; test wrapper. Staré payload/AI helpery mají vlastní dřívější karty.

**Čas a souběh:** Před iterací a po úspěšném requestu explicitní generation check. Mazání původního ID chrání novější nahrazující queue item, ne snapshot veškerých DB polí.

<a id="symbol-cd15bbcadf87c0e8"></a>
### `SyncService._pushUpravyJidelKatalogu.@where:1`

**ID:** `SYMBOL-cd15bbcadf87c0e8` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:1936`

```dart
(p)
```

Vybere katalogové meal intents z ready fronty.

**Stálá role callbacku:** `sync.catalogEdit.selectReadyMealIntents`

**Vstupy:** SyncQueueRow p.

**Výstup:** bool entityType==frontaJidloKatalogu (meal).

**Postup:** Přesná typová shoda, operation zpracuje rodič pro AI flag.

**Vedlejší účinky:** Paměť.

**Chyby a meze:** Limit 500 se týká globální ready fronty před tímto filtrem.

**Volající a návaznosti:** _pushUpravyJidelKatalogu polozky.

**Čas a souběh:** Neurčuje pořadí nebo backoff samostatně; zdědí DAO výstup.

<a id="symbol-291964eb33f83b18"></a>
### `SyncService._maNeodeslanouUpravuKatalogu`

**ID:** `SYMBOL-291964eb33f83b18` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2039`

```dart
Future<bool> _maNeodeslanouUpravuKatalogu(int localMealId)
```

Zjistí, zda má katalogová položka jakýkoli místní edit intent včetně dead-letter.

**Vstupy:** int localMealId.

**Výstup:** Future\<bool> existence queue row.

**Postup:** Vybere entityType meal a entityLocalUuid=$localMealId, limit 1, getSingleOrNull.

**Vedlejší účinky:** DB čtení.

**Chyby a meze:** Nefiltruje attempts, operation nebo backoff; záměrně chrání i trvale blokovanou editaci proti pull overwrite.

**Volající a návaznosti:** _upsertMealFromServer při živé serverové položce.

**Čas a souběh:** Existence je snapshot jednoho dotazu; neblokuje souběžné přidání/odstranění intentu později.

<a id="symbol-d102ba0f6df8da6b"></a>
### `SyncService._maNeodeslanouUpravuKatalogu.@where:1`

**ID:** `SYMBOL-d102ba0f6df8da6b` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2042`

```dart
(t)
```

Najde jakýkoli meal edit intent chránící katalogovou položku.

**Stálá role callbacku:** `sync.catalogPull.protectAnyLocalEditIntent`

**Vstupy:** SyncQueueTable t, localMealId.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** entityType=meal AND entityLocalUuid=string(localMealId); Zahrnuje dead-letter/backoff; bez operation filtru.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Záměrně nemá filtr operation, attempts ani backoff; i blokovaná lokální editace tak chrání živou položku před přepsáním z pullu.

**Volající a návaznosti:** _maNeodeslanouUpravuKatalogu dotaz s limitem 1.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-11a0610a8ee30bc6"></a>
### `SyncService._klicPorovnaniKatalogu`

**ID:** `SYMBOL-11a0610a8ee30bc6` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2115`

```dart
String _klicPorovnaniKatalogu()
```

Oddělí příznak jednorázového porovnání katalogu podle uloženého aktivního účtu.

**Vstupy:** Volitelně registrovaný AccountScope.activeAccountUserId.

**Výstup:** String katalog_porovnani_telefon_server_v1_u + uid nebo 0.

**Postup:** Je-li scope v DI, přečte nullable aktivní ID, jinak null; fallback je zde 0, nikoli AccountScope.userId fallback 1.

**Vedlejší účinky:** Pouze čtení DI/cache.

**Chyby a meze:** Bez scope nebo aktivního ID používá společný klíč 0; neprokazuje jednoznačný konkrétní účet.

**Volající a návaznosti:** _porovnaniKataloguHotovo a _oznacitPorovnaniKataloguHotovo.

**Čas a souběh:** Klíč vyhodnotí při konkrétním čtení/zápisu, není zachycený na celý sync.

<a id="symbol-a56720d1bafe1c5f"></a>
### `SyncService._porovnaniKataloguHotovo`

**ID:** `SYMBOL-a56720d1bafe1c5f` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2124`

```dart
Future<bool> _porovnaniKataloguHotovo()
```

Načte jednorázový příznak, zda již proběhlo staré telefon/server porovnání.

**Vstupy:** SharedPreferences a _klicPorovnaniKatalogu.

**Výstup:** Future\<bool>; chybějící klíč false, chyba true.

**Postup:** getInstance, getBool(key)??false; celé v catch→true.

**Vedlejší účinky:** Čtení prefs.

**Chyby a meze:** Fail-open true při chybě znamená přeskočení otázky a případný server-wins; není doložené úspěšné dřívější porovnání.

**Volající a návaznosti:** _pullMealsCatalog obrací výsledek do porovnat.

**Čas a souběh:** Bez reload prefs nebo účtové generace v této metodě.

<a id="symbol-17a2125adb6c2ead"></a>
### `SyncService._oznacitPorovnaniKataloguHotovo`

**ID:** `SYMBOL-17a2125adb6c2ead` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2133`

```dart
Future<void> _oznacitPorovnaniKataloguHotovo()
```

Uloží, že jednorázová porovnávací fáze katalogu již proběhla.

**Vstupy:** SharedPreferences a aktuální per-account klíč.

**Výstup:** Future\<void>.

**Postup:** setBool(key, true); chybu dev.log a potlačí.

**Vedlejší účinky:** Zápis prefs.

**Chyby a meze:** Neúspěšný zápis může vést k opakování porovnání; metoda nevrací potvrzení. Caller považuje uplne=true i při dosažení stránkového capu.

**Volající a návaznosti:** _pullMealsCatalog při porovnat&&uplne.

**Čas a souběh:** Samostatný zápis po stránkách, ne součást jejich DB transakce.

<a id="symbol-e49eb8b1621c8b65"></a>
### `SyncService._cekajiciRozdilKatalogu`

**ID:** `SYMBOL-e49eb8b1621c8b65` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2143`

```dart
Future<SyncQueueRow?> _cekajiciRozdilKatalogu(int localMealId)
```

Najde existující čekající otázku telefon/server pro jednu katalogovou položku.

**Vstupy:** int localMealId.

**Výstup:** Future<SyncQueueRow?> první odpovídající row.

**Postup:** where entityType meal_rozdil a entityLocalUuid číselné ID jako string; limit 1.

**Vedlejší účinky:** DB čtení.

**Chyby a meze:** Bez explicitního orderBy při více odpovídajících rows; neověřuje platnost JSON v lastError nebo attempts.

**Volající a návaznosti:** _upsertMealFromServer při rozhodování, zda zachovat telefon.

**Čas a souběh:** Snapshot první nalezené otázky; mimo tuto metodu lze otázku aktualizovat/zrušit.

<a id="symbol-07241d422d940879"></a>
### `SyncService._cekajiciRozdilKatalogu.@where:1`

**ID:** `SYMBOL-07241d422d940879` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2146`

```dart
(t)
```

Najde čekající telefon/server otázku konkrétního katalogového ID.

**Stálá role callbacku:** `sync.catalogPull.findPendingDifferenceQuestion`

**Vstupy:** SyncQueueTable t, localMealId.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** entityType=meal_rozdil AND entityLocalUuid=string(localMealId); Bez status/attempt/JSON validace.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Neověřuje JSON lastError ani stav pokusů. Navazující limit 1 bez orderBy nedává zvláštní prioritu mezi více otázkami.

**Volající a návaznosti:** _cekajiciRozdilKatalogu dotaz s limitem 1.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-e623c598882947fb"></a>
### `SyncService._odlozitRozdilKatalogu`

**ID:** `SYMBOL-e623c598882947fb` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2157`

```dart
Future<void> _odlozitRozdilKatalogu(
    int localMealId,
    Map<String, Object?> serverove,
  )
```

Odloží nerozhodnutý rozdíl katalogu do viditelné dead-letter otázky.

**Vstupy:** localMealId a Map<String, Object?> serverove.

**Výstup:** Future\<void>.

**Postup:** Enqueue meal_rozdil/$ID/operation porovnat; poté markDeadLetter(id, error:jsonEncode(serverove)).

**Vedlejší účinky:** Dva DB/frontové zápisy; JSON serverového snapshotu v lastError.

**Chyby a meze:** Není obaleno vlastní transakcí; chyba mezi enqueue a dead-letter může zanechat mezistav. JSON encode může vyhodit.

**Volající a návaznosti:** _upsertMealFromServer při prvním porovnat&&lisiSe bez stávajícího intentu.

**Čas a souběh:** Uživatel rozhoduje jinde; metoda neodesílá změnu serveru ani nedělá tichý výběr autority.

<a id="symbol-ec282c77125406f3"></a>
### `SyncService._pushGlucoseReadings`

**ID:** `SYMBOL-ec282c77125406f3` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2250`

```dart
Future<int> _pushGlucoseReadings(StringBuffer log)
```

Odešle batch čekajících CGM řádků a označí přijaté či trvale odmítnuté položky.

**Vstupy:** _glucoseDao.getPending s historickeZdrojeBezOdesilani; log; batch rows a lokální UUID.

**Výstup:** Future\<int> server accepted_count+duplicate_count při 200/201, jinak 0.

**Postup:** Prázdný pending→0 bez doménového hlášení. Mapuje value/time UTC/source/serial/raw/calibration/idempotency_key. Po POST čte počty a rejected map. Pokud accepted+duplicates==N, potvrdí všechny bez další kontroly rejection mapy. Jinak při neprázdných odmítnutých indexech v rozsahu a celkové shodě potvrdí neodmítnuté, permanent rejected označí conditionally, přechodné ponechá pending. Při nesouladu vše ponechá. I při těchto pending větvích domainOk; pak recordForegroundPushSuccess a návrat serverového počtu.

**Vedlejší účinky:** HTTP batch, markSynced(serverId0)/markRejected, heartbeat foreground pushe, logy/outcome.

**Chyby a meze:** Na rozdíl od inzulinu nesoulad/rejected neoznačí doménu failed. Celobatch větev ignoruje nevyprázdněnou nebo chybnou rejection mapu, pokud sečetly accepted+duplicate=N. Jen DioException má lokální catch; typ/DB/heartbeat chyba propadne.

**Volající a návaznosti:** sync po jídelních událostech; map callback a parseRejectedItems; test wrapper.

**Čas a souběh:** HTTP wrapper chrání request účtem; markSynced není v tomto těle ACK celého obsahu původního row. Return count není počet řádků skutečně změněných podmíněným DB zápisem.

<a id="symbol-8c06ece3cb6f3133"></a>
### `SyncService._pushGlucoseReadings.@map:1`

**ID:** `SYMBOL-8c06ece3cb6f3133` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2263`

```dart
(r)
```

Vytvoří jednu položku CGM batch payloadu bez ztráty raw a kalibračních údajů.

**Stálá role callbacku:** `sync.glucosePush.serializeOnePendingReading`

**Vstupy:** GlucoseReadingRow r.

**Výstup:** Map value, timestamp, source, sensor_serial, raw_value, is_calibration, idempotency_key.

**Postup:** Value převezme v mmol/l, čas převede toUtc ISO8601, klíč je localUuid. Nullable serial/raw zahrne jako explicitní hodnoty.

**Vedlejší účinky:** Pouze vytvoření mapy; neodesílá ji samostatně.

**Chyby a meze:** Nevaliduje rozsah nebo stáří a nepřepočítává raw mg/dl. Historické zakázané zdroje odfiltroval DAO dotaz před mapem.

**Volající a návaznosti:** _pushGlucoseReadings před POST readings.

**Čas a souběh:** Pořadí položek mapování zachovává; rejected_items index se vztahuje k tomuto stejnému pořadí.

<a id="symbol-9f76970dc9678d1f"></a>
### `SyncService._pushGlucoseReadings.@every:1`

**ID:** `SYMBOL-9f76970dc9678d1f` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2294`

```dart
(i)
```

Ověří, že každý odmítnutý CGM index míří do odeslaného pole.

**Stálá role callbacku:** `sync.glucosePush.checkRejectedIndexBounds`

**Vstupy:** int i a pending.length.

**Výstup:** bool i>=0 && i<pending.length.

**Postup:** Přesná dolní včetně a horní výlučná mez.

**Vedlejší účinky:** Žádné IO.

**Chyby a meze:** Predicate se uplatní jen v částečné ACK větvi; první accepted+duplicates==N větev jej k potvrzení všech nevyžaduje.

**Volající a návaznosti:** _pushGlucoseReadings rejectedIdx.every.

**Čas a souběh:** Používá délku původního snapshotu, nikoli aktuální počet čekajících rows v DB.

<a id="symbol-48a942b6c956bed8"></a>
### `SyncService._pushInsulinDoses`

**ID:** `SYMBOL-48a942b6c956bed8` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2466`

```dart
Future<int> _pushInsulinDoses(StringBuffer log)
```

Postupně odešle dávkové upserty, smazání a signalizaci neodeslatelných dávek.

**Vstupy:** StringBuffer log a InsulinDoseDao.

**Výstup:** Future\<int> součtu _pushInsulinUpserts a _pushInsulinDeletes.

**Postup:** Awaituje upserty, potom DELETE, potom _hlasitNeodeslatelneDavky; počty vrátí jako sumu prvních dvou.

**Vedlejší účinky:** Skutečné HTTP/DB a doménové signalizace delegate helperů.

**Chyby a meze:** Pokud první helper vyhodí ne-Dio chybu, druhé kroky se neprovedou. Rejected/unresolved domain se hlásí odděleně od běžného insulin.

**Volající a návaznosti:** sync hlavní dávkový push; test wrappers.

**Čas a souběh:** Není jedna transakce; nové dávky a smazání mohou mít odlišné úspěchy v témže cyklu.

<a id="symbol-5584c6de93db42da"></a>
### `SyncService._jeOpravaDavky`

**ID:** `SYMBOL-5584c6de93db42da` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2505`

```dart
static bool _jeOpravaDavky(InsulinDoseRow d)
```

Určí, zda se dávka pošle jako update_existing.

**Vstupy:** InsulinDoseRow d.

**Výstup:** true pro stavCekaOprava nebo legacy pending se serverId nenull.

**Postup:** Dvě alternativní status podmínky; serverId0 je také nenull.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Neověřuje isDeleted, pole dávky ani skutečnou existenci serverového ID; výběr kandidátů je na getPending.

**Volající a návaznosti:** _pushInsulinUpserts tvorba opravy seznamu.

**Čas a souběh:** Čistá snapshotová klasifikace před sestavením batche.

<a id="symbol-bd465b28d89f656b"></a>
### `SyncService._pushInsulinUpserts`

**ID:** `SYMBOL-bd465b28d89f656b` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2509`

```dart
Future<int> _pushInsulinUpserts(StringBuffer log)
```

Odešle nové dávky a editace s ověřením batch kontraktu a podmíněným ACK.

**Vstupy:** getPending dávky, typopravy, log a zachycená generace.

**Výstup:** Future\<int> součtu DB potvrzení markSyncedIfUnchanged; 0 při prázdném seznamu/nesouladu/transportní chybě.

**Postup:** POST doses nese amount/type/name/timeUTC/source/pen/key/note/prime/subtype, optional suggestionID a update_existing pro každý row. Po 200/201 ověří generaci; počty accepted/duplicates a unikátní rejected indexy musejí přesně pokrýt N, všechny indexy v rozsahu. Mutation ACK je porovnání ackVersion==1. Rejected dose_deleted podmíněně smaže a upraví reminders; permanent nebo pevný důvod edited_amount_exceeds_100_units→conditional rejected; jiné čekají. Neodmítnuté editace bez ACK čekají; ostatní conditional synced. Doména failed jen při čekajících opravných/přechodně/trvale odmítnutých čítačích, jinak OK.

**Vedlejší účinky:** HTTP, conditional DB ACK/reject/delete, připomínky a logy/outcome.

**Chyby a meze:** Komentář o celočíselné 1 je širší než podmínka equality Dart:Object? ackVersion==1 přijme i numericky rovné 1.0; není explicitní is int guard. Nesoulad hlásí failed. Současná lokální mutace může dát 0 DB potvrzení bez zvýšení čekajícího čítače. Jen Dio chyby jsou lokálně zachyceny.

**Volající a návaznosti:** _pushInsulinDoses; InsulinDoseDao podmíněné metody; _parseRejectedItems; InsulinDoseReminderService safe helper.

**Čas a souběh:** Zachycená generace před HTTP a check po něm; jednotlivé ACK jsou sekvenční, ne jedna transakce celého batche.

<a id="symbol-cba185e260d5a963"></a>
### `SyncService._pushInsulinUpserts.@every:1`

**ID:** `SYMBOL-cba185e260d5a963` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2566`

```dart
(i)
```

Ověří rozsah každého odmítnutého indexu dávkového batche.

**Stálá role callbacku:** `sync.insulinPush.checkRejectedIndexBounds`

**Vstupy:** int i a původní pending.length.

**Výstup:** bool i>=0 && i<pending.length.

**Postup:** Porovná obě meze; every na prázdné sadě vrací true.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Samotný rozsah nestačí:caller navíc vyžaduje úplnou shodu accepted+duplicate+uniqueRejected==N.

**Volající a návaznosti:** _pushInsulinUpserts před jakýmkoli row ACK.

**Čas a souběh:** Pořadí pending/items je pevně zachováno pro interpretaci odmítnutí.

<a id="symbol-d7f3d40d645f37bb"></a>
### `SyncService._pushInsulinDeletes`

**ID:** `SYMBOL-d7f3d40d645f37bb` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2689`

```dart
Future<int> _pushInsulinDeletes(StringBuffer log)
```

Doručí lokální dávkové tombstones i tehdy, když batch push nevrátil jejich serverová ID.

**Vstupy:** getPendingDeletes; zachycená generace; lookup pro null/nekladné serverId.

**Výstup:** Future\<int> dokončených finalizeDeleted.

**Postup:** Bez ID kandidáty dohledá přes stávající stránkovací helper. Pokud lookup selže null, čeká a hlásí failed. Nenalezené v úplném seznamu finalizeDeleted; v neúplném markDeleteUnresolved. Nalezené/známé ID DELETE doses/{id}; 200/204/404→finalizeDeleted po generation check. Ostatní chyby ponechají a failed. Nakonec doména insulin.

**Vedlejší účinky:** HTTP lookup/DELETE, DB tombstone finalizace/nevyřešenost.

**Chyby a meze:** Unresolved větev sama nenastaví anyFailed, ale následný _hlasitNeodeslatelneDavky vytváří zvláštní fail doménu. Bez obecného catch. Legacy dohledání závisí na časovém okně a stránkovém capu.

**Volající a návaznosti:** _pushInsulinDoses; _dohledatIdDavekProSmazani už má starou samostatnou kartu.

**Čas a souběh:** Generace před každou iterací a po HTTP; některé lokální await větve mají ochranu jen na začátku iterace.

<a id="symbol-1625c5edf9eebbd3"></a>
### `SyncService._pushInsulinDeletes.@where:1`

**ID:** `SYMBOL-1625c5edf9eebbd3` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2707`

```dart
(t)
```

Vybere tombstones, které potřebují serverové ID dohledat.

**Stálá role callbacku:** `sync.insulinDelete.selectRowsMissingPositiveServerId`

**Vstupy:** InsulinDoseRow t.

**Výstup:** bool serverId==null || serverId<=0.

**Postup:** Null větev short-circuit chrání dereferenci serverId!.

**Vedlejší účinky:** Paměťový seznam bezId.

**Chyby a meze:** Neověřuje idempotencyKey nebo čas; vybraný row může vyžadovat neúplné stránkové hledání.

**Volající a návaznosti:** _pushInsulinDeletes před _dohledatIdDavekProSmazani.

**Čas a souběh:** Snapshot je z getPendingDeletes; lookup může trvat a generace se znovu zkontroluje ve smyčce.

<a id="symbol-7f52f0fd3805764e"></a>
### `SyncService.parseRejectedItemsForTest`

**ID:** `SYMBOL-7f52f0fd3805764e` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2867`

```dart
static Map<int, OdmitnutaPolozka> parseRejectedItemsForTest(
    dynamic responseData,
  )
```

Zpřístupní parsování bohatých batch odmítnutí bez volání celého hlavního cyklu.

**Vstupy:** dynamic responseData odpovědi batch endpointu.

**Výstup:** Map<int, OdmitnutaPolozka> s nezměněným výsledkem _parseRejectedItems.

**Postup:** Přímo vrátí _parseRejectedItems(responseData); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** žádné IO, pouze mapování odpovědi.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _parseRejectedItems; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 2 míst volání v testových zdrojích; například [mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:170](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-9ca32eb80cad65f1). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-bb3d3f501bb66cb9"></a>
### `SyncService._parseRejectedItems`

**ID:** `SYMBOL-bb3d3f501bb66cb9` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2872`

```dart
static Map<int, OdmitnutaPolozka> _parseRejectedItems(dynamic responseData)
```

Převede batch odpověď na mapu indexů odmítnutí s důvodem, kódem a permanent příznakem.

**Vstupy:** dynamic responseData; Map rejected_items List.

**Výstup:** Map<int, OdmitnutaPolozka> record(duvod:String, kod:String?, trvale:bool).

**Postup:** Ne-Map/list ignoruje; pro Map prvek přijme jen index is int. Reason nonString→prázdné, kód nonString→null, permanent pouze==true. Duplicitní index poslední přepíše dřívější.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Neověřuje rozsah indexu nebo konzistenci počtů; ty kontroluje volající batch metody. Příznak reason/kod nemění sám status row.

**Volající a návaznosti:** _pushGlucoseReadings, _pushInsulinUpserts a parseRejectedItemsForTest.

**Čas a souběh:** Čisté parsování snapshotu; neprovádí žádnou serverovou validaci.

<a id="symbol-716c73bf53c58ebe"></a>
### `SyncService._kodyOdmitnuti`

**ID:** `SYMBOL-716c73bf53c58ebe` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2898`

```dart
static String _kodyOdmitnuti(Iterable<OdmitnutaPolozka> odmitnute)
```

Sestaví agregované strojové kódy odmítnutí pro provozní hlášku.

**Vstupy:** Iterable\<OdmitnutaPolozka>.

**Výstup:** String typu code×2, other; bez důvodů nebo zdravotních hodnot.

**Postup:** Sečte podle kod??bez_kodu; map zachová pořadí prvního výskytu a hodnoty>1 doplní násobností; join čárka+mezera.

**Vedlejší účinky:** Jen formátování textu.

**Chyby a meze:** Prázdný String kód se nezmění na bez_kodu; funkce nesanitizuje původní code string od serveru.

**Volající a návaznosti:** CGM rejected hláška; _kodyOdmitnuti.@map:1.

**Čas a souběh:** Synchronní agregace; nevyjadřuje pořadí/závažnost jednotlivých odmítnutých záznamů.

<a id="symbol-b7c8a4e9afed1904"></a>
### `SyncService._kodyOdmitnuti.@map:1`

**ID:** `SYMBOL-b7c8a4e9afed1904` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2905`

```dart
(e)
```

Zapíše jeden strojový kód odmítnutí s případnou četností.

**Stálá role callbacku:** `sync.batchRejects.formatCodeMultiplicity`

**Vstupy:** MapEntry<String, int> e z agregovaných počtů.

**Výstup:** String key při 1, jinak key×count pro count>1.

**Postup:** Ternární formát bez původních zdravotních hodnot.

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Nepřekládá ani nesanitizuje serverový key a neřadí podle závažnosti.

**Volající a návaznosti:** _kodyOdmitnuti pocty.entries.map.

**Čas a souběh:** Zachovává pořadí prvního výskytu kódů v mapě.

<a id="symbol-20d8715cbcedd11e"></a>
### `SyncService.pushGlucoseReadingsForTest`

**ID:** `SYMBOL-20d8715cbcedd11e` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2911`

```dart
Future<int> pushGlucoseReadingsForTest()
```

Zpřístupní odeslání CGM batche bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushGlucoseReadings.

**Postup:** Přímo vrátí _pushGlucoseReadings(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** HTTP CGM batch, markSynced/rejected a foreground heartbeat.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushGlucoseReadings; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 3 míst volání v testových zdrojích; například [mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:227](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-039f40a1d973e317). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-038a77e3a92de717"></a>
### `SyncService.pushInsulinDosesForTest`

**ID:** `SYMBOL-038a77e3a92de717` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2916`

```dart
Future<int> pushInsulinDosesForTest()
```

Zpřístupní odeslání dávkových upsertů i smazání bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushInsulinDoses.

**Postup:** Přímo vrátí _pushInsulinDoses(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** HTTP dávky/DELETE, conditional ACK a signalizace neodeslatelných dávek.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushInsulinDoses; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 19 míst volání v testových zdrojích; například [mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:293](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-272780c98bcc5741); [mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:293](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-72c06538fd9ba0fc); mobile/test/presentation/utils/prostrik_auto_2026_09_29_test.dart:657. Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-b219ccca6d393b49"></a>
### `SyncService.pushInsulinDosesOutcomeForTest`

**ID:** `SYMBOL-b219ccca6d393b49` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2921`

```dart
Future<SyncOutcome> pushInsulinDosesOutcomeForTest()
```

Zpřístupní doménový agregátor izolovaného dávkového pushe.

**Vstupy:** Bez argumentů; dosavadní nullable _activeOutcome.

**Výstup:** Future\<SyncOutcome> vytvořený pro tento izolovaný push.

**Postup:** Vytvoří outcome, uloží starý active, přiřadí nový, awaituje _pushInsulinDoses(StringBuffer()), ve finally obnoví starý a pak vrátí nový.

**Vedlejší účinky:** Skutečné IO dávkového helperu a dočasná změna sdíleného pole.

**Chyby a meze:** Chyba se nepromění automaticky na SyncResult; finally pouze obnoví pole. Současný reálný sync by mohl sdílený active outcome zaměnit; obal není určen k takovému souběhu.

**Volající a návaznosti:** Staticky nalezeno 8 míst volání v testových zdrojích; například [mobile/test/data/pa_p1_po_polozkach_2026_09_27_test.dart:278](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-272780c98bcc5741); [mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:917](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-8205e9377e2bc9d5). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Nezískává _isSyncing mutex, nepublikuje výsledek controllerem a nenastavuje finishedAt/markery jako hlavní cyklus.

<a id="symbol-ccfd3e41a079adba"></a>
### `SyncService.applyInsulinChangeV2ForTest`

**ID:** `SYMBOL-ccfd3e41a079adba` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2935`

```dart
Future<bool> applyInsulinChangeV2ForTest(Map<String, dynamic> item)
```

Zpřístupní aplikaci jedné dávkové v2 změny bez volání celého hlavního cyklu.

**Vstupy:** Map<String, dynamic> item jedné v2 změny.

**Výstup:** Future\<bool> s nezměněným výsledkem _applyInsulinChangeV2.

**Postup:** Přímo vrátí _applyInsulinChangeV2(item); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** DB upsert/tombstone dávky a safe připomínky.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _applyInsulinChangeV2; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 2 míst volání v testových zdrojích; například [mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:285](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-72c06538fd9ba0fc). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-f2612f8b4f4fede8"></a>
### `SyncService.upsertInsulinFromServerForTest`

**ID:** `SYMBOL-f2612f8b4f4fede8` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2940`

```dart
Future<String> upsertInsulinFromServerForTest(Map<String, dynamic> item)
```

Zpřístupní legacy upsert dávky bez volání celého hlavního cyklu.

**Vstupy:** Map<String, dynamic> item dávky ze serveru.

**Výstup:** Future\<String> s nezměněným výsledkem _upsertInsulinFromServer.

**Postup:** Přímo vrátí _upsertInsulinFromServer(item); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** DB insert/link/type/meal-link a dávkové připomínky.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _upsertInsulinFromServer; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 5 míst volání v testových zdrojích; například [mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:908](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-812533bd5cd3bc7a); [mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:325](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-48be832a66085427). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-0d3327b3c6eae56c"></a>
### `SyncService.upsertMealEventFromServerForTest`

**ID:** `SYMBOL-0d3327b3c6eae56c` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2945`

```dart
Future<void> upsertMealEventFromServerForTest(Map<String, dynamic> item)
```

Zpřístupní serverový upsert jídelní události bez volání celého hlavního cyklu.

**Vstupy:** Map<String, dynamic> item jídelního záznamu.

**Výstup:** Future\<void> s nezměněným výsledkem _upsertMealEventFromServer.

**Postup:** Přímo vrátí _upsertMealEventFromServer(item); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** DB row/fronta a případná delegovaná cache event fotografie.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _upsertMealEventFromServer; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 10 míst volání v testových zdrojích; například [mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:382](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-365c61cd4b17b01e); [mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:396](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-9e4b898edd5099d6); [mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:598](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-6dcf60b363188200). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-93cffdcc38c3c1d5"></a>
### `SyncService.dohojitMealIdZaznamuForTest`

**ID:** `SYMBOL-93cffdcc38c3c1d5` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2950`

```dart
Future<int> dohojitMealIdZaznamuForTest()
```

Zpřístupní hojení záporného meal_id bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _dohojitMealIdZaznamu.

**Postup:** Přímo vrátí _dohojitMealIdZaznamu(); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** customUpdate jídelních řádků podle katalogových server_id.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _dohojitMealIdZaznamu; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 1 míst volání v testových zdrojích; například [mobile/test/data/fronta_oprav_davek_2026_09_25_test.dart:815](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-f8d42061cc52177b). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-9df331c8ed776688"></a>
### `SyncService.pushMealEventsForTest`

**ID:** `SYMBOL-9df331c8ed776688` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2956`

```dart
Future<int> pushMealEventsForTest()
```

Zpřístupní push vytvoření a editace jídelních událostí bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushMealEvents.

**Postup:** Přímo vrátí _pushMealEvents(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** queue healer, HTTP POST/PUT, podmíněné ACK a optional foto intent.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushMealEvents; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 18 míst volání v testových zdrojích; například [mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:295](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-4853e7443b990e2c); [mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:346](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-9842f3b497c0d4d4); [mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:403](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-9e4b898edd5099d6). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-bd988db0c9ed7b24"></a>
### `SyncService.pushUpravyJidelKataloguForTest`

**ID:** `SYMBOL-bd988db0c9ed7b24` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2960`

```dart
Future<int> pushUpravyJidelKataloguForTest()
```

Zpřístupní queued PUT katalogových editací bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushUpravyJidelKatalogu.

**Postup:** Přímo vrátí _pushUpravyJidelKatalogu(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** HTTP PUT katalogu a úprava dead-letter/update fronty.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushUpravyJidelKatalogu; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 20 míst volání v testových zdrojích; například [mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:227](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-eb9754974606a412); [mobile/test/data/katalog_nula_vs_nevim_2026_09_28_test.dart:152](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-9e5eef5d3ac55b52); [mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:582](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-5d1b9ebdce911240). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-03114a6f629bf023"></a>
### `SyncService.pullMealsCatalogForTest`

**ID:** `SYMBOL-03114a6f629bf023` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2965`

```dart
Future<int> pullMealsCatalogForTest()
```

Zpřístupní pull katalogu a jednorázové porovnání bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pullMealsCatalog.

**Postup:** Přímo vrátí _pullMealsCatalog(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** HTTP stránkování, DB katalog, prefs flag a odložené otázky.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pullMealsCatalog; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 18 míst volání v testových zdrojích; například [mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:289](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-ff5b9713a87bc898); [mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:574](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-5d1b9ebdce911240); [mobile/test/data/pa_p5_sync_drobnosti_2026_09_28_test.dart:361](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-9158be3af5d7b026). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-3832af2941eba40c"></a>
### `SyncService.pushLocalMealsForTest`

**ID:** `SYMBOL-3832af2941eba40c` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2969`

```dart
Future<int> pushLocalMealsForTest()
```

Zpřístupní založení místních katalogových jídel bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushLocalMeals.

**Postup:** Přímo vrátí _pushLocalMeals(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** HTTP POST/search, navázání serverId a čekárna 409.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushLocalMeals; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 1 míst volání v testových zdrojích; například [mobile/test/data/sync_makra_snimek_2026_09_29_test.dart:192](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-7a8de875521903ea). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-218bf76cf3357146"></a>
### `SyncService.pushVazbyDavekForTest`

**ID:** `SYMBOL-218bf76cf3357146` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2973`

```dart
Future<int> pushVazbyDavekForTest()
```

Zpřístupní odeslání dávka-jídlo záměrů bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushVazbyDavek.

**Postup:** Přímo vrátí _pushVazbyDavek(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** lookup dávkového ID, HTTP PATCH link a queue stavy.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushVazbyDavek; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 16 míst volání v testových zdrojích; například [mobile/test/data/u2_2_odeslani_znovu_2026_10_07_test.dart:296](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-4853e7443b990e2c); [mobile/test/data/jidla_upravy_offline_2026_09_2x_test.dart:903](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-812533bd5cd3bc7a). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-0b4b7eb48d9d8e77"></a>
### `SyncService._zaznamenatChybuFronty`

**ID:** `SYMBOL-0b4b7eb48d9d8e77` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:2987`

```dart
Future<void> _zaznamenatChybuFronty(
    int queueId,
    int? statusCode,
    String error,
  )
```

Rozliší přechodný výpadek od ostatních neúspěšných pokusů běžné fronty.

**Vstupy:** queueId, int? statusCode, error String.

**Výstup:** Future\<void> DAO zápisu.

**Postup:** jePrechodnaChybaVazby(null/status>=500/401/408/429)→zaznamenatVypadek; jinak markAttempt.

**Vedlejší účinky:** Zápis backoff/attempt metadat fronty.

**Chyby a meze:** Permanentní 400/404/422 řeší caller dříve; helper sám je jako zvláštní dead-letter nepozná. Rozdíl oproti vazbovému zaznamenatPrechodnouChybu je delegovaný DAO kontrakt.

**Volající a návaznosti:** Meal PUT helpery a _pushWithRetry; SyncQueueDao.

**Čas a souběh:** Vrací samotný DAO Future; bez vlastního catch nebo generation guardu.

<a id="symbol-a7b8fcad83cd9145"></a>
### `SyncService._vratitObetiVypadku`

**ID:** `SYMBOL-a7b8fcad83cd9145` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3001`

```dart
Future<void> _vratitObetiVypadku(StringBuffer log)
```

Vrátí staré dead-letter položky vyřazené pouze dlouhým výpadkem zpět do fronty.

**Vstupy:** log; SyncQueueDao.vratitObetiVypadku s excluded dávkové vazby a meal_rozdil.

**Výstup:** Future\<void>; při n>0 provozní zprávy.

**Postup:** Awaituje oživení s vynechatTypy [InsulinDoseDao.frontaVazbaDavky, frontaRozdilKatalogu]; chybu potlačí po dev.log.

**Vedlejší účinky:** DAO změny fronty a diagnostika.

**Chyby a meze:** Nevrací každý dead-letter bez rozlišení; určení outage řádků vlastní DAO. Chyba nesundá doménu syncu.

**Volající a návaznosti:** sync první udržovací krok; test wrapper.

**Čas a souběh:** Nezávislá operace před běžným pushem; není potvrzením následného doručení obnovených položek.

<a id="symbol-954cc347526cea27"></a>
### `SyncService.pushWithRetryForTest`

**ID:** `SYMBOL-954cc347526cea27` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3020`

```dart
Future<bool> pushWithRetryForTest({
    required String path,
    required Map<String, dynamic> data,
    required SyncQueueRow queueItem,
  })
```

Zpřístupní generický POST retry s jednoduchým frontovým ACK pro testovací vstup.

**Vstupy:** required path String, data Map<String, dynamic>, queueItem SyncQueueRow.

**Výstup:** Future\<bool> generického _pushWithRetry.

**Postup:** Předá cestu, data, queueItem a nový StringBuffer. onSuccess i onDuplicate pouze awaitují deleteById(queueItem.id).

**Vedlejší účinky:** HTTP POST a retry a skutečné queue zápisy.

**Chyby a meze:** visibleForTesting není ochrana proti skutečnému IO. Callbacky neprovádějí entity snapshot ACK jako produkční jídelní větev.

**Volající a návaznosti:** Staticky nalezeno 3 míst volání v testových zdrojích; například [mobile/test/data/sync_fronta_2026_09_2x_test.dart:376](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-2f86a3567bd4ecda). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází hlavní mutex/agregátor; retry delay má skutečný async význam, jestliže by helper byl vykonán.

<a id="symbol-3b402c50112c10af"></a>
### `SyncService.pushWithRetryForTest.@onSuccess:1`

**ID:** `SYMBOL-3b402c50112c10af` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3028`

```dart
(_)
```

Uzavře testovací queue položku po úspěšném POST.

**Stálá role callbacku:** `sync.testRetry.deleteQueueAfterCreated`

**Vstupy:** Ignorovaný nullable serverId; uzavřený queueItem.id.

**Výstup:** Future\<void>.

**Postup:** Awaituje _db.syncQueueDao.deleteById(queueItem.id).

**Vedlejší účinky:** Skutečný DB delete frontového intentu, pokud je obal vykonán.

**Chyby a meze:** Nepotvrzuje žádnou doménovou entitu ani její snapshot. Chyba delete propadne do retry calleru jako ne-Dio chyba.

**Volající a návaznosti:** pushWithRetryForTest přes _pushWithRetry.

**Čas a souběh:** I s null serverId smaže intent; je to zjednodušený testovací callback, nikoli produkční meal ACK.

<a id="symbol-6dce5ec42511fd90"></a>
### `SyncService.pushWithRetryForTest.@onDuplicate:1`

**ID:** `SYMBOL-6dce5ec42511fd90` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3031`

```dart
(_)
```

Uzavře testovací queue položku po 409 duplicate.

**Stálá role callbacku:** `sync.testRetry.deleteQueueAfterDuplicate`

**Vstupy:** Ignorovaný nullable serverId; uzavřený queueItem.id.

**Výstup:** Future\<void>.

**Postup:** Awaituje _db.syncQueueDao.deleteById(queueItem.id).

**Vedlejší účinky:** Skutečný DB delete frontového intentu, pokud je obal vykonán.

**Chyby a meze:** Nepotvrzuje žádnou doménovou entitu ani její snapshot. Chyba delete propadne do retry calleru jako ne-Dio chyba.

**Volající a návaznosti:** pushWithRetryForTest přes _pushWithRetry.

**Čas a souběh:** I s null serverId smaže intent; je to zjednodušený testovací callback, nikoli produkční meal ACK.

<a id="symbol-4d26baaf88182275"></a>
### `SyncService.vratitObetiVypadkuForTest`

**ID:** `SYMBOL-4d26baaf88182275` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3040`

```dart
Future<void> vratitObetiVypadkuForTest()
```

Zpřístupní oživení starých outage položek bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<void> s nezměněným výsledkem _vratitObetiVypadku.

**Postup:** Přímo vrátí _vratitObetiVypadku(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** DAO frontové změny s vynecháním dávkových vazeb a katalogových otázek.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _vratitObetiVypadku; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 1 míst volání v testových zdrojích; například [mobile/test/data/sync_fronta_2026_09_2x_test.dart:451](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-bde228aa1b89dee8). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-bfcfbb2157026f57"></a>
### `SyncService.pushRescueEventsForTest`

**ID:** `SYMBOL-bfcfbb2157026f57` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3045`

```dart
Future<int> pushRescueEventsForTest()
```

Zpřístupní push léčby hypa bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushRescueEvents.

**Postup:** Přímo vrátí _pushRescueEvents(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** rescue HTTP POST/PATCH/DELETE, conditional ACK a případná historie oznámení.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushRescueEvents; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 31 míst volání v testových zdrojích; například [mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:188](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-e6bfbbe586c6f572); [mobile/test/data/v4_opravy_zachrana_smazana_test.dart:157](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-c8bdab8a4f4eb1af); [mobile/test/data/ucet_prepnuti_sync_2026_09_28_test.dart:175](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-df8f0264d5b77e31). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-572b2532a5a6f4bf"></a>
### `SyncService.pushBloodPressureForTest`

**ID:** `SYMBOL-572b2532a5a6f4bf` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3049`

```dart
Future<int> pushBloodPressureForTest()
```

Zpřístupní push místního krevního tlaku bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushBloodPressure.

**Postup:** Přímo vrátí _pushBloodPressure(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** BP HTTP POST/PATCH/DELETE a conditional DAO ACK.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushBloodPressure; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 2 míst volání v testových zdrojích; například [mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:364](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-8bb4559d9e51b403). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-e70e1b5f4dadb1bf"></a>
### `SyncService.pushHba1cForTest`

**ID:** `SYMBOL-e70e1b5f4dadb1bf` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3052`

```dart
Future<int> pushHba1cForTest()
```

Zpřístupní push laboratorního HbA1c bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushHba1c.

**Postup:** Přímo vrátí _pushHba1c(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** HbA1c HTTP POST/PATCH/DELETE a conditional DAO ACK.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushHba1c; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 2 míst volání v testových zdrojích; například [mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:402](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-abf3a371128f3f64). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-7bff8f5a42726d29"></a>
### `SyncService.pushWeightForTest`

**ID:** `SYMBOL-7bff8f5a42726d29` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3055`

```dart
Future<int> pushWeightForTest()
```

Zpřístupní push hmotnosti bez volání celého hlavního cyklu.

**Vstupy:** Bez argumentů.

**Výstup:** Future\<int> s nezměněným výsledkem _pushWeight.

**Postup:** Přímo vrátí _pushWeight(StringBuffer()); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** weight HTTP POST/PATCH/DELETE a conditional DAO ACK.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _pushWeight; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 1 míst volání v testových zdrojích; například [mobile/test/data/zachrana_ack_soubeh_2026_09_28_test.dart:434](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-0080458ff71f020c). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-a05e08245867a78f"></a>
### `SyncService.upsertRescueFromServerForTest`

**ID:** `SYMBOL-a05e08245867a78f` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3059`

```dart
Future<void> upsertRescueFromServerForTest(Map<String, dynamic> item)
```

Zpřístupní upsert serverové léčby hypa bez volání celého hlavního cyklu.

**Vstupy:** Map<String, dynamic> item léčby.

**Výstup:** Future\<void> s nezměněným výsledkem _upsertRescueFromServer.

**Postup:** Přímo vrátí _upsertRescueFromServer(item); nepřidává validaci ani převod výsledku.

**Vedlejší účinky:** rescue DB update/insert nebo navázání podle idempotency key.

**Chyby a meze:** Anotace visibleForTesting není běhový guard. Výjimky/catch/fallbacky zůstávají stejné jako v _upsertRescueFromServer; v tomto bloku se obal nespouštěl.

**Volající a návaznosti:** Staticky nalezeno 2 míst volání v testových zdrojích; například [mobile/test/data/sync_fronta_2026_09_2x_test.dart:566](../testy/mobil-fronta-oprav-davek-jidla-offline-odeslani-znovu-prepnuti-uctu-a-zachrana.md#symbol-6dabb9365fe73305). Úplný seznam je ve volajici-testovacich-vstupu.json. Existence testu není jeho provedení.

**Čas a souběh:** Obchází získání hlavního mutexu a založení _activeOutcome; u IO větví může být _generaceBehu null a wrapper zachytí aktuální generaci jednotlivého requestu.

<a id="symbol-7ab9131d0d47cf19"></a>
### `SyncService.jePrechodnaChybaVazby`

**ID:** `SYMBOL-7ab9131d0d47cf19` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3064`

```dart
static bool jePrechodnaChybaVazby(int? statusCode)
```

Označí stav odpovídající přechodnému výpadku nebo autentizačnímu omezení.

**Vstupy:** Nullable HTTP statusCode.

**Výstup:** true při null, >=500, 401, 408, 429; jinak false.

**Postup:** Přesný OR těchto podmínek.

**Vedlejší účinky:** Žádný.

**Chyby a meze:** >=500 nemá horní mez 599; 403 nebo 0 nejsou přechodné podle této funkce. Nečiní 400/404/422 automaticky dead-letter bez pravidla calleru.

**Volající a návaznosti:** _pushVazbyDavek a _zaznamenatChybuFronty.

**Čas a souběh:** Čistá klasifikace jediného statusu, ne časový retry plán.

<a id="symbol-97c64b4c1def948d"></a>
### `SyncService._parseRejectedIndexes`

**ID:** `SYMBOL-97c64b4c1def948d` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3403`

```dart
static Set<int> _parseRejectedIndexes(dynamic responseData)
```

Přečte jen unikátní integer indexy odmítnutých app-event položek.

**Vstupy:** dynamic responseData.

**Výstup:** Set\<int>, prázdný pro chybějící/neočekávaný tvar.

**Postup:** Map→rejected_items List→Map prvky s index is int přidá do Set.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Neověřuje index>=0 ani index<N; app-event caller takovou dodatečnou kontrolu nemá. Reason/permanent ignoruje.

**Volající a návaznosti:** _pushAppEvents; CGM/insulin používají bohatší _parseRejectedItems.

**Čas a souběh:** Duplicitní index se setem sloučí; neprovádí IO.

<a id="symbol-a027a762078cd378"></a>
### `SyncService._pullMealEvents`

**ID:** `SYMBOL-a027a762078cd378` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3428`

```dart
Future<int> _pullMealEvents(StringBuffer log)
```

Doplní stránkovanou recent/deep historii jídelních událostí jako legacy síť vedle v2 feedu.

**Vstupy:** log; _lastFullSyncTime; settings.getLastMealEventBackfill.

**Výstup:** Future\<int> počtu mapových položek předaných upsertu, nikoli nutně nových/změněných rows.

**Postup:** Deep při lastFull=null, chybějícím backfill nebo rozdílu.inDays>7; from=nowUTC−180 dnů, jinak lastFull−48 h. GET meal-events?page=1..&page_size=100&from. Čte results/items nebo List, total fallback items.length. Každou Map upsertuje, count++; hasMore=pulled<total&&items.nonempty; strop 200 stran. Po smyčce případný deep marker=now a domainOk.

**Vedlejší účinky:** HTTP stránkování, DB upsert/foto, backfill marker a doménové logy.

**Chyby a meze:** Neočekávané HTTP nejprve domainFail a break, ale následná část přesto zapíše deep marker a domainOk; sticky fail zůstává. Strop 200 stran nenahlásí incomplete. Chybějící total může zastavit po první stránce. Jen DioException má zde catch.

**Volající a návaznosti:** sync po v2 a před kategoriemi/katalogem; _upsertMealEventFromServer.

**Čas a souběh:** Odlišuje poslední plný hlavní cyklus od dokončeného. inDays>7 znamená 8 celých dnů; deep marker není obecný doklad úplného úspěšného stažení všech 180 dnů.

<a id="symbol-191962a1b444f522"></a>
### `SyncService._pullMealsCatalog`

**ID:** `SYMBOL-191962a1b444f522` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3536`

```dart
Future<int> _pullMealsCatalog(StringBuffer log)
```

Stáhne katalog a případně jednorázově odloží nejasné telefon/server rozdíly k rozhodnutí.

**Vstupy:** log; negace _porovnaniKataloguHotovo; GET meals stránkování.

**Výstup:** Future\<int> mapových položek zpracovaných upsertem.

**Postup:** page_size=100, strany od 1, results/items/List, total fallback. Každý Map volá _upsertMealFromServer(porovnat), počítá odložené a deaktivované. hasMore z pulled<total; strop 50 stran. Jestli porovnat&&uplne, persistuje comparison flag; domainOk.

**Vedlejší účinky:** HTTP, DB katalog/fronta, optional photo cache, prefs příznak.

**Chyby a meze:** uplne se nastaví false jen pro neočekávaný HTTP break, ne pro strop 50 stran. Skrytá chyba prefs loaderu může porovnání přeskočit. Ne-Dio upsert chyba propadne izolovanému hlavnímu obalu.

**Volající a návaznosti:** sync izolovaně po kategoriích; _upsertMealFromServer a comparison helpery; test wrapper.

**Čas a souběh:** Počítadlo není počet nových jidel; jednorázový flag není účetní transakce přes celý katalog.

<a id="symbol-956290a9007c2bae"></a>
### `SyncService._pullCategories`

**ID:** `SYMBOL-956290a9007c2bae` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3618`

```dart
Future<int> _pullCategories(StringBuffer log)
```

Načte serverové kategorie před katalogem, který potřebuje jejich lokální ID.

**Vstupy:** StringBuffer log; GET ApiConstants.mealCategoriesPath.

**Výstup:** Future\<int> zpracovaných Map kategorií.

**Postup:** 200 čte results/items nebo List; každou Map předá _upsertCategoryFromServer. Jiný status domainFail a 0, Dio error domainFail s 0.

**Vedlejší účinky:** HTTP a kategorie DB.

**Chyby a meze:** Neobsahuje stránkování, přesto přijímá paginovaný tvar pouze první odpovědi. Nečekané typy v upsertu/DB nejsou lokálně zachyceny.

**Volající a návaznosti:** sync izolovaně před _pullMealsCatalog; _upsertCategoryFromServer.

**Čas a souběh:** Sekvenční předřazení překládá category_id v témže cyklu, nezakládá kategorie na serveru.

<a id="symbol-3cdfe2ebace96772"></a>
### `SyncService._pullGlucoseReadings`

**ID:** `SYMBOL-3cdfe2ebace96772` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3662`

```dart
Future<int> _pullGlucoseReadings(
    StringBuffer log, {
    Duration? glucoseLookback,
  })
```

Stáhne nejnovější omezenou CGM historii jako legacy doplnění vedle v2.

**Vstupy:** log; optional glucoseLookback; settings.getLastGlucosePull.

**Výstup:** Future\<int> mapových položek zpracovaných insert-only legacy upsertem.

**Postup:** Full při null lastPull nebo difference.inDays>7→since nowUTC−90 dnů; jinak lastPull−48 h. glucoseLookback zužuje pouze inkrement, tj.max(since, now−lookback). GET since, limit=1440, newest_first=true.200:items/results/List, mapupsert, count++; setLastGlucosePull(nowUTC), domainOk.

**Vedlejší účinky:** HTTP, DB inserts a per-domain marker.

**Chyby a meze:** Jde o jeden GET bez stránkování, nejvýše serverový cap. Pravidelně posouvaný lastPull brání tomu, aby samotná tato podmínka znamenala automatický týdenní deep sync. Legacy upsert existující serverId neaktualizuje a neřeší tombstones.

**Volající a návaznosti:** sync po katalogu; _upsertGlucoseFromServer a settings.

**Čas a souběh:** Markery a since jsou z device UTC. Budoucí/negativní glucoseLookback tato metoda nevaliduje; volitelné zúžení nemusí odpovídat UI hodinám, když caller nic nepředá.

<a id="symbol-51822d020cd4cc4c"></a>
### `SyncService._pullInsulinDoses`

**ID:** `SYMBOL-51822d020cd4cc4c` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3759`

```dart
Future<int> _pullInsulinDoses(StringBuffer log)
```

Doplní legacy dávky a naváže jejich serverová ID s opatrným posunem časového markeru.

**Vstupy:** log; settings.getLastInsulinPull.

**Výstup:** Future\<int> zpracovaných Map dávek.

**Postup:** Null/stará značka.inDays>7→since now−90 dnů, jinak lastPull−48 h. Jeden GET doses since, limit=1440 bez newest_first. Každou Map upsertuje a počítá inserted/updated-sid/skipped podle návratového stringu; lastItemTimestamp je poslední parsovatelný přijatý timestamp, ne výslovné maximum. Při pulled>=1440 a nenull času uloží tento čas, jinak nowUTC; domainOk.

**Vedlejší účinky:** HTTP, DB a případné dávkové reminders, pull marker.

**Chyby a meze:** Není zde stránkovací smyčka ani automatické procházení celých 90 dnů historie v jednom cyklu. Smysl posledního času závisí na pořadí serveru. Ne-Dio parse/DB chyby propadnou.

**Volající a návaznosti:** sync po legacy CGM a před dávkovými vazbami; _upsertInsulinFromServer.

**Čas a souběh:** 48 h překryv může znovu načítat tutéž omezenou část; v2 je odlišná change-time cesta pro úplnost/editace/tombstones.

<a id="symbol-4021e083fff78112"></a>
### `SyncService._rescueCarbsPayload`

**ID:** `SYMBOL-4021e083fff78112` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3879`

```dart
static Map<String, dynamic> _rescueCarbsPayload(RescueEventRow ev)
```

Rozliší deklarované gramy od katalogového/odhadovaného původu při odeslání léčby.

**Vstupy:** RescueEventRow ev:rescueItemKey, carbType, carbsGrams, carbsSource.

**Výstup:** Map s nenull item_key a carb_type; carbs_grams jen při nenull hodnotě a source==declared.

**Postup:** Podmíněně vloží 3 klíče; amount/unit/time/note přidává nadřazený payload.

**Vedlejší účinky:** Žádný IO nebo vlastní přepočet gramů.

**Chyby a meze:** Neověřuje kladnost/konečnost gramů ani pravdivost původu. Neodeslané gramy neznamenají nulu; server může odvodit z item/amount.

**Volající a návaznosti:** _pushRescueEvents POST i PATCH.

**Čas a souběh:** Provenience je snapshot uloženého řádku, není nově potvrzená klinická hodnota.

<a id="symbol-9deb3971456cf3db"></a>
### `SyncService.klicZachrany`

**ID:** `SYMBOL-9deb3971456cf3db` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3901`

```dart
static String klicZachrany(RescueEventRow ev)
```

Odvodí stabilní idempotency key léčby ze stejného lokálního řádku.

**Vstupy:** RescueEventRow userId, localId, createdAtLocal.

**Výstup:** String rescue:\<userId>:\<localId>:\<UTCepochSeconds>.

**Postup:** createdAtLocal.toUtc().millisecondsSinceEpoch ~/1000 spojí s účtem a localId.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Tabulka nemá UUID; klíč není náhodné UUID. Změna identity řádku/času mění klíč a dvě instalace s týmiž komponentami se tím samy matematicky nevylučují; nepřebírat absolutní tvrzení globální uniqueness bez podmínek.

**Volající a návaznosti:** _pushRescueEvents, _sparovatZachranuPodleKlice, _najitZachranuNaServeruPodleKlice.

**Čas a souběh:** Čas ořezává na celé sekundy; stejný uložený řádek dává stejný klíč i po restartu.

<a id="symbol-19a56188c4dedf5a"></a>
### `SyncService._sparovatZachranuPodleKlice`

**ID:** `SYMBOL-19a56188c4dedf5a` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3912`

```dart
Future<bool> _sparovatZachranuPodleKlice(Object? klic, int serverId)
```

Naváže serverovou léčbu na původní místní řádek po ztraceném POST ACK.

**Vstupy:** Object? klic, int serverId.

**Výstup:** Future\<bool> true při navázání, false při neodpovídajícím tvaru nebo řádku.

**Postup:** String rozloží na 4 díly rescue; localId parse třetího dílu; findByLocalId; row musí existovat a mít serverId null; celý přepočtený klicZachrany musí přesně odpovídat. Zapíše serverId a pouze status pending změní na pending_update, jiné stavy ponechá absent.

**Vedlejší účinky:** DB lookup a update.

**Chyby a meze:** Sama neprovádí CAS proti změnám mezi lookup a update a neověřuje serverovou existenci. Poskytnutý serverId nevaliduje na kladnost.

**Volající a návaznosti:** _upsertRescueFromServer pouze při nenalezeném existing serverId.

**Čas a souběh:** Lokální pending edit/deleted zachovává podle načteného stavu; generation ochrana patří requestu/hlavnímu běhu.

<a id="symbol-4e1df7265971d6e7"></a>
### `SyncService.jeZachranaNaServeruPryc`

**ID:** `SYMBOL-4e1df7265971d6e7` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3943`

```dart
static bool jeZachranaNaServeruPryc(DioException e)
```

Rozliší routerové 404 záznamu léčby od obecné 404 proxy nebo špatné cesty.

**Vstupy:** DioException e.

**Výstup:** true jen HTTP 404 a Map error/detail přesně Rescue event not found.

**Postup:** Nejprve status, potom Map, na konci OR dvou přesných textů.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Nečte vnořený error objekt ani neprovádí částečnou či lokalizovanou shodu; neočekávané 404 zůstává opakovatelné.

**Volající a návaznosti:** PATCH rescue catch v _pushRescueEvents; testovací viditelnost.

**Čas a souběh:** Čisté vyhodnocení jedné odpovědi; neprohlašuje univerzální nedostupnost serveru.

<a id="symbol-32462792119df0bb"></a>
### `SyncService._najitZachranuNaServeruPodleKlice`

**ID:** `SYMBOL-32462792119df0bb` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:3999`

```dart
Future<int?> _najitZachranuNaServeruPodleKlice(RescueEventRow ev)
```

Dohledá serverové ID lokálně smazané léčby, která je dosud bez serverId.

**Vstupy:** RescueEventRow ev; jeho čas léčby, createdAt a klicZachrany.

**Výstup:** Future<int?> ID prvního přesně shodného klíče nebo null po validním seznamu bezshody.

**Postup:** Okno od min(timestamp, createdAt)−2d do max+2d UTC. GET /api/v1/rescue/list start_date/end_date. Vyžaduje HTTP 200 a List, jinak StateError. Pro Map se shodným idempotency_key vrátí id is int.

**Vedlejší účinky:** HTTP GET; bez DB zápisu.

**Chyby a meze:** Null znamená pouze nenalezení v této konkrétní odpovědi/okně; helper nepaginuje a neověří starý server bez klíče. Neočekávanou odpověď odmítne výjimkou, aby caller smazání neuzavřel naslepo.

**Volající a návaznosti:** _pushRescueEvents deleted+serverId null.

**Čas a souběh:** Používá dvě lokální časové hodnoty s 2denním rozšířením, ne neomezené serverové hledání.

<a id="symbol-6449fb40597f2f4e"></a>
### `SyncService._pushRescueEvents`

**ID:** `SYMBOL-6449fb40597f2f4e` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4028`

```dart
Future<int> _pushRescueEvents(StringBuffer log)
```

Odešle čekající vytvoření, editace a smazání léčby hypa s respektováním účtu a ACK snapshotu.

**Vstupy:** rescueEventDao.getPending; log; generace=_generaceBehu??currentGeneration.

**Výstup:** Future\<int> počtu dokončených větví operace, ne vždy DB mutation.

**Postup:** pending nebo pending_update bez ID→POST rescue/log s časem, nenull unit/amount/note, původovými poli a klíčem. Po generation check čte id, replay; deleted replay s ID→ukončí server delete. S id odstraní jiný nalezený synced dvojník, potom DAO conditional ACK snapshotu s vynuceným dorovnáním=replay. pending_update+s ID→PATCH včetně nullable polí; jen přesný routerové 404 ukončí. Úspěšný PATCH conditional ACK. deleted+s ID→DELETE a 404 bere jako hotové, pak hardDelete. deleted bez ID→lookup klíče, případně DELETE, pak lokální hardDelete. Všechny iterace generačně hlídá; jednotlivé/outer chyby loguje a failed.

**Vedlejší účinky:** HTTP, DB createACK/update/hardDelete/deduplikace; někdy historie notifikací přes ukončovací helper.

**Chyby a meze:** POST count++ i při odpovědi bez ID, kdy ACK neproběhl. Guardy jsou konkrétní body, ne obecná transakce přes každý await. Deleted s ID přijímá libovolnou 404; PATCH vyžaduje přesný text. Chyba nebo výpadek zůstane pending, žádná nová zkouška za běhu.

**Volající a návaznosti:** sync rescue push po dávkových vazbách; rescuepayload/key/lookup/DAOACK; stará ukončovací karta se nepřepisuje.

**Čas a souběh:** CAS DAO dostává jen POST/PATCH pending/pending_update snapshoty v normálním calleru, nikoli deleted ACK. DELETE fyzicky maže; nepřenášet na něj vlastnosti conditional ACK.

<a id="symbol-6a43703e433e9b8d"></a>
### `SyncService._pushBloodPressure`

**ID:** `SYMBOL-6a43703e433e9b8d` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4194`

```dart
Future<int> _pushBloodPressure(StringBuffer log)
```

Odešle lokální změny měření krevního tlaku s podmíněným ACK.

**Vstupy:** BP pending rows; generace běhu/nebo current; log.

**Výstup:** Future\<int> dokončených POST/PATCH/DELETE větví.

**Postup:** pending→POST /api/v1/blood-pressure/ timestampUTC, systolic, diastolic, optionalpulse/arm/position/note, key; nenull ID→DAO conditional ACK. pending_update se sid→PATCH všechny hodnoty včetně nullable; conditional ACK. deleted se sid→DELETE/404 znamená hotovo, pak hardDelete. Před iterací a po HTTP kontrola generace.

**Vedlejší účinky:** Síť, DB ACK/hardDelete a bp doména.

**Chyby a meze:** pending_update/deleted bez sid nemá v této metodě větev. POST bez vráceného id se započítá, ale ACK neprovede. Chyby jednotlivých/vnějšího kroku zachytí a hlásí failed, negarantuje validaci hodnot.

**Volající a návaznosti:** sync BPpush; BloodPressureDao conditional ACK; test wrapper.

**Čas a souběh:** Jednotky systolic/diastolic/pulse předává beze změny dle modelu/API; žádné nové měření nebo klinický výpočet.

<a id="symbol-0160b892393e5c1b"></a>
### `SyncService._pushHba1c`

**ID:** `SYMBOL-0160b892393e5c1b` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4279`

```dart
Future<int> _pushHba1c(StringBuffer log)
```

Odešle místní změny laboratorního HbA1c a potvrdí jen nezměněný snapshot.

**Vstupy:** Hba1cDao pending rows; generace; log.

**Výstup:** Future\<int> dokončených operací.

**Postup:** pending→POST /api/v1/hba1c/ measured_atUTC, value, volitelnou note, key; pokud je id nenull, provede conditional ACK. pending_update+s ID→PATCH measured_at, value, note a ACK. deleted+s ID→DELETE, 404 akceptuje, hardDelete. Zachytí per row/outer chyby a hlásí hba1c doménu.

**Vedlejší účinky:** HTTP aDB stavy.

**Chyby a meze:** Bezsid pro pending_update/deleted není řešená větev; POST s null id countuje. Samo nepřevádí jednotku value ani nevytváří validaci laboratorní hodnoty.

**Volající a návaznosti:** sync poBPpush; Hba1cDao; test wrapper.

**Čas a souběh:** Snapshot ACK chrání mutace přes DAO, přesné podmínky dotazu patří DAO; nejde o novou klinickou validaci HbA1c.

<a id="symbol-c72888e625d7a101"></a>
### `SyncService._pushWeight`

**ID:** `SYMBOL-c72888e625d7a101` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4356`

```dart
Future<int> _pushWeight(StringBuffer log)
```

Odešle lokální změny hmotnosti a podmíněně je označí jako synchronizované.

**Vstupy:** WeightDao pending rows, log, generace.

**Výstup:** Future\<int> dokončených větví.

**Postup:** POST /api/v1/weight/ measured_atUTC, value, volitelnou note, key; pokud je id nenull, provede conditional ACK. PATCH pro pending_update+s ID včetně nullable note, pak ACK. DELETE pro deleted+s ID; 404 přijímá, pak hardDelete. Po HTTP a před iterací kontrola generace; chybyper row/outer→failed weight.

**Vedlejší účinky:** HTTP/DB/paměťový outcome.

**Chyby a meze:** Bezsid pro edit/delete metoda neprovádí žádnou operaci. Nenullid podmínka ACK nezmění count++ u POST. Není vlastní validace nebo konverze kg.

**Volající a návaznosti:** sync weightpush; WeightDao; test wrapper.

**Čas a souběh:** Neobnovuje po 404 PATCH serverovouabsenci specializovanou logikourescue; chyba čeká na příští cyklus.

<a id="symbol-62d24be3647aadd0"></a>
### `SyncService._pushAppEvents`

**ID:** `SYMBOL-62d24be3647aadd0` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4435`

```dart
Future<int> _pushAppEvents(StringBuffer log)
```

Dávkově odešle provozní události a následně prořeže jejich staré potvrzené řádky.

**Vstupy:** AppEventLogDao.getPending; log; lokální JSON payloady.

**Výstup:** Future\<int> accepted+duplicate při 200/201, jinak 0.

**Postup:** Mapuje event_type, event_tsUTC, key a při neprázdném uloženém payloadu klíč payload=_tryDecodePayload (může být null). POST /api/v1/app-events. accepted+duplicates==N→markSynced všech položek; jinak neprázdné rejectedIdx a součet N→markSynced všech položek mimo indexy; nesoulad nechává vše. Best-effort pruneSyncedOlderThan(nowUTC−14 dnů), domainOk.

**Vedlejší účinky:** HTTP, DB ACK, pruning a logy.

**Chyby a meze:** Rejected indexy nemají kontrolu rozsahu, na rozdíl od CGM/inzulinu. Při nesouladu/pending stále domainOk. Nevalidní JSON se v mapě může poslat jako explicitní payload:null, komentář o vynechání není přesný. Lokálně zachytí pouze DioException.

**Volající a návaznosti:** sync po zdravotních pullech; _parseRejectedIndexes, _tryDecodePayload a map callback.

**Čas a souběh:** Retence 14 dnů se týká jen již synchronizovaných provozních řádků po úspěšné HTTP větvi; není to plošná retence zdravotních dat.

<a id="symbol-a6ad69f843468a49"></a>
### `SyncService._pushAppEvents.@map:1`

**ID:** `SYMBOL-a6ad69f843468a49` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4443`

```dart
(e)
```

Vytvoří jednu položku provozního batch payloadu.

**Stálá role callbacku:** `sync.appEventsPush.serializeQueuedEvent`

**Vstupy:** AppEventLogRow e:eventType, eventTs, idempotencyKey, nullable payload String.

**Výstup:** Map event_type, event_tsUTC, idempotency_key a podmíněně payload.

**Postup:** Čas UTC ISO8601; při nenull neprázdném uloženém JSON přidá payload=_tryDecodePayload.

**Vedlejší účinky:** Pouze mapování paměťových dat.

**Chyby a meze:** Nevalidní JSON vrátí null a klíč payload zůstane explicitně přítomný. Není to filtr citlivého obsahu nebo kontrola typu Map/List.

**Volající a návaznosti:** _pushAppEvents před POST /api/v1/app-events.

**Čas a souběh:** Pořadí zachovává kvůli rejected indexům; neodesílá každý event samostatným requestem.

<a id="symbol-8c00c06076171d8f"></a>
### `SyncService._tryDecodePayload`

**ID:** `SYMBOL-8c00c06076171d8f` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4510`

```dart
static dynamic _tryDecodePayload(String raw)
```

Zkusí dekódovat uložený JSON provozní události.

**Vstupy:** String raw.

**Výstup:** dynamic jsonDecode výsledek nebo null při jakékoli chybě.

**Postup:** jsonDecode v try/catch; bez kontroly výsledného typu.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Přijme i JSON scalar nebo JSON null, nikoli jen Map/List popsaný komentářem. Caller může vložit payload:null.

**Volající a návaznosti:** _pushAppEvents map callback.

**Čas a souběh:** Synchronní čisté parsování; neprovádí obsahovou sanitizaci ani odstraňování zdravotních údajů.

<a id="symbol-092143868c7c850d"></a>
### `SyncService._pullRescueEvents`

**ID:** `SYMBOL-092143868c7c850d` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4518`

```dart
Future<int> _pullRescueEvents(StringBuffer log)
```

Doplní časově omezený legacy seznam léčby hypa vedle v2 změnového feedu.

**Vstupy:** log; jednou zachycený now UTC a settings.getLastRescuePull.

**Výstup:** Future\<int> počtu Map položek předaných upsertu.

**Postup:** Při null kurzoru nebo difference.inDays>7 použije from=now−3650 dnů, jinak cursor−48 h. GET /api/v1/rescue/list se start_date/end_date. HTTP 200 očekává List; Map položky sekvenčně upsertuje. Po průchodu uloží původní now jako lastRescuePull a domainOk.

**Vedlejší účinky:** HTTP, DB a cursor settings.

**Chyby a meze:** Není neomezená celá historie:3650 dnů je přibližně 10 let a metoda nepaginuje/nevyžaduje explicitní limit. Neočekávaný List cast může vyhodit ne-Dio chybu do hlavního catch.

**Volající a návaznosti:** sync po rescue pushi; _upsertRescueFromServer.

**Čas a souběh:** Pravidelné pully marker posouvají; inDays>7 je podmínka stáří od posledního pullu, ne nezávislé týdenní plánování full backfillu.

<a id="symbol-b7c8573157d04e12"></a>
### `SyncService._upsertRescueFromServer`

**ID:** `SYMBOL-b7c8573157d04e12` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4568`

```dart
Future<void> _upsertRescueFromServer(Map<String, dynamic> serverData)
```

Zapíše serverovou léčbu nebo ji naváže na původní lokální řádek a chrání jeho čekající editaci.

**Vstupy:** Map serverData:id, timestamp, hypo_event_id/paired, unit_type, amount, note, carbs_grams/source, carb_type, rescue_item_key a optional klíč.

**Výstup:** Future\<void>; invalid id/čas vrátí bez zápisu.

**Postup:** Načte id, parsovatelný timestamp; paired bere server bool nebo hypoID!=null. Najde první serverId row. Při nenalezení zkusí _sparovatZachranuPodleKlice a po true skončí. Existující representative synced→updateByServerId timestamp, nullable unit/amount/note/hypo/paired a updatedAt; gramy/source pouze při nenull serverových gramech, carbType/itemKey pouze nenull. Jiný lokální status se neupdatuje. Chybějící row vloží se všemi poli, aktivním AccountScope.userId a synced.

**Vedlejší účinky:** Rescue DB čtení/update/insert nebo navázání.

**Chyby a meze:** Guard synced se vztahuje k nalezenému representative; updateByServerId může v legacy duplicitách zasáhnout více rows se stejným ID. Není univerzální per-row ochrana libovolných duplicit. Chyby typů/DB nemá vlastní catch.

**Volající a návaznosti:** Legacy rescue pull i _applyRescueChangeV2; RescueEventDao má samostatnou referenci v přijatém bloku.

**Čas a souběh:** Žádná nová validační/účtová transakce přes lookup a update. Null serverových gramů zachová lokální známé gramy, nikoli je vynuluje.

<a id="symbol-9c250c1ae1848d5a"></a>
### `SyncService._pullBloodPressure`

**ID:** `SYMBOL-9c250c1ae1848d5a` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4657`

```dart
Future<int> _pullBloodPressure(StringBuffer log)
```

Doplní časový legacy seznam měření krevního tlaku.

**Vstupy:** log; settings.getLastBpPull a now UTC.

**Výstup:** Future\<int> počtu Map položek předaných BP upsertu.

**Postup:** Null/stará značka.inDays>7→from now−365 dnů, jinak cursor−48 h. GET /api/v1/blood-pressure/ from_date/to_date; 200 list projde přes _upsertBloodPressureFromServer, potom uloží lastBpPull=now a hlásí bp OK.

**Vedlejší účinky:** HTTP, DB, settings.

**Chyby a meze:** Jeden GET bez stránkování; není důkaz celé historie mimo 365 dnů nebo serverový limit. Jen Dio chyby převádí do domény, chybný list/type/DB propadne.

**Volající a návaznosti:** sync po zdravotních pushích; _upsertBloodPressureFromServer.

**Čas a souběh:** Používá jednou zachycený čas; pravidelné dokončení posouvá marker a není nezávislý týdenní full scheduler.

<a id="symbol-0388ea8976d906cb"></a>
### `SyncService._upsertBloodPressureFromServer`

**ID:** `SYMBOL-0388ea8976d906cb` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4702`

```dart
Future<void> _upsertBloodPressureFromServer(
    Map<String, dynamic> serverData,
  )
```

Přenese BP serverový row do lokální DB s ochranou rozpracovaných místních změn.

**Vstupy:** Map:id, timestamp, systolic, diastolic, optional pulse/arm/position/note, user_id, key.

**Výstup:** Future\<void>; bez id, času nebo dvou tlakových hodnot se vrátí.

**Postup:** Číselné tlaky/pulse převede num.toInt. findByServerId; existující synced→updateByLocalId času, tlaků a nullable polí; pending status ponechá. Nový→insert s user_id nebo AccountScope.userId, key nebo srv-bp-ID, synced a lokálními created/updated časy.

**Vedlejší účinky:** BP DB lookup/update/insert.

**Chyby a meze:** Neověří klinický rozsah ani konečnost/pořadí tlaků; toInt je převod, ne validace. Legacy absence klíče používá deterministický fallback; idempotency párování je před touto metodou pouze ve v2 wrapperu.

**Volající a návaznosti:** _pullBloodPressure a _applyBloodPressureChangeV2.

**Čas a souběh:** Server-wins je podle statusu nalezeného row v okamžiku lookup; update nemá vlastní další CAS nebo generaci.

<a id="symbol-2fc42dad7c63d450"></a>
### `SyncService._pullHba1c`

**ID:** `SYMBOL-2fc42dad7c63d450` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4758`

```dart
Future<int> _pullHba1c(StringBuffer log)
```

Doplní časové legacy laboratorní záznamy HbA1c.

**Vstupy:** log; lastHba1cPull a now UTC.

**Výstup:** Future\<int> počtu Map položek zpracovaných upsertem.

**Postup:** Null nebo kurzor starší podle inDays>7→from now−365 dnů, jinak cursor−48 h. GET /api/v1/hba1c/ from_date/to_date; 200 List→upserty; potom lastHba1cPull=now a doména OK.

**Vedlejší účinky:** HTTP, DB, perzistentní cursor.

**Chyby a meze:** Není stránkovaný neomezený export. Map bez validní hodnoty může upsert vynechat, přesto se v pull čítači započte. Ne-Dio chyby se zde nepohltí.

**Volající a návaznosti:** sync zdravotní pully; _upsertHba1cFromServer.

**Čas a souběh:** Marker značí dokončení tohoto časového dotazu, ne ověřené pokrytí všech laboratorních měření.

<a id="symbol-366c4f1013ee3fe8"></a>
### `SyncService._upsertHba1cFromServer`

**ID:** `SYMBOL-366c4f1013ee3fe8` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4800`

```dart
Future<void> _upsertHba1cFromServer(Map<String, dynamic> serverData)
```

Uloží serverové laboratorní měření HbA1c, pokud lokální row není rozpracovaný.

**Vstupy:** Map:id, measured_at, value, note, user_id, idempotency_key.

**Výstup:** Future\<void>; missing id/parsovatelný čas/value→bez změny.

**Postup:** value num.toDouble; findByServerId. Existující synced→updateByLocalId času, value, note a lokálního updatedAt. Nový→insert se server user_id nebo aktuálním scope, key nebo srv-hba1c-ID, synced a lokálními časy.

**Vedlejší účinky:** DB čtení/zápis.

**Chyby a meze:** Neprovádí převod jednotky ani kontrolu rozsahu laboratorní hodnoty. Nenull numeric infinity/NaN zde explicitní guard nemá; typové/DB chyby propadnou.

**Volající a návaznosti:** _pullHba1c a _applyHba1cChangeV2.

**Čas a souběh:** Není nezávislé párování podle klíče:to dělá případný v2 wrapper před upsertem.

<a id="symbol-e251ef81e205811e"></a>
### `SyncService._pullWeight`

**ID:** `SYMBOL-e251ef81e205811e` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4841`

```dart
Future<int> _pullWeight(StringBuffer log)
```

Doplní časový legacy seznam měření hmotnosti.

**Vstupy:** log; lastWeightPull a now UTC.

**Výstup:** Future\<int> Map položek předaných upsertu.

**Postup:** Při null/stáří inDays>7 vezme 365 dnů, jinak 48 h překryv od kurzoru; GET /api/v1/weight/ from_date/to_date.200 List projde upsertem, persistuje lastWeightPull=now a domainOk.

**Vedlejší účinky:** HTTP, DB, settings marker.

**Chyby a meze:** Bez stránkování a bez důkazu neomezené historie. Neplatný row může být přeskočen upsertem, ale pulled++ stále nastane.

**Volající a návaznosti:** sync zdravotní pully; _upsertWeightFromServer.

**Čas a souběh:** Časová značka device UTC; neříká, že poslední skutečné vážení je čerstvé.

<a id="symbol-6335363e861828a5"></a>
### `SyncService._upsertWeightFromServer`

**ID:** `SYMBOL-6335363e861828a5` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4883`

```dart
Future<void> _upsertWeightFromServer(Map<String, dynamic> serverData)
```

Uloží serverový záznam hmotnosti s ochranou pending místní verze.

**Vstupy:** Map:id, measured_at, value, note, user_id, key.

**Výstup:** Future\<void>; bez validních povinných položek no-op.

**Postup:** Parse id/čas/value num.toDouble. Existing podle serverId se mění pouze při synced:čas, value, note, updatedAt. Nový insert přidá user_id fallback scope, key fallback srv-weight-ID, synced a lokální časy.

**Vedlejší účinky:** Weight DB čtení a update/insert.

**Chyby a meze:** Nepočítá BMI ani nepřevádí kg; nevaliduje rozmezí. Pending lokální edit má přednost jen podle načteného statusu, ne podle nezávislé serverové verze.

**Volající a návaznosti:** Legacy weight pull a v2 weight wrapper.

**Čas a souběh:** Žádná vlastní transakce lookup+write nebo generation guard uvnitř helperu.

<a id="symbol-791b350f47f1376e"></a>
### `SyncService._syncCgmHistoryGaps`

**ID:** `SYMBOL-791b350f47f1376e` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4926`

```dart
Future<void> _syncCgmHistoryGaps(StringBuffer log)
```

Zkusí obnovit Libre historii, pokud nejnovější místní CGM řádek výrazně zestárl.

**Vstupy:** GlucoseReadingDao.getLastReading, DateTime.now a LibreLinkUpService z DI.

**Výstup:** Future\<void>; při vhodné mezeře await fetchAndSaveHistory.

**Postup:** Bez lastReading skončí. gap.inMinutes>15 a Libre přihlášené+připojené→fetch historie a log počtu saved. Vše zachytí do debug/log textu.

**Vedlejší účinky:** DB čtení a případné Libre HTTP/uložení uvnitř služby.

**Chyby a meze:** Nejde o detekci všech vnitřních děr série; kontroluje pouze stáří posledního libovolného místního řádku. Chyba nevytváří failed doménu. Budoucí/čerstvý row může větev potlačit.

**Volající a návaznosti:** sync po app-events; LibreLinkUpService.

**Čas a souběh:** Práh jsou celé minuty:15 min 59 s ještě nestačí. Marker není totožný s 15 min přesným priorizačním Duration nebo měřením úspěchu alarmu.

<a id="symbol-20edc996d0eb6aa2"></a>
### `SyncService._pullChangesV2`

**ID:** `SYMBOL-20edc996d0eb6aa2` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:4982`

```dart
Future<int> _pullChangesV2(StringBuffer log)
```

Prochází serverový změnový feed sedmi domén s opaque kurzorem a tombstones.

**Vstupy:** settings.getSyncPullV2Cursor; limit 500, maximálně 1000 stran; streams=blood_pressure, hba1c_readings, weight_readings, rescue_events.

**Výstup:** Future\<int> počtu zpracovaných Map položek; capability a change_feed doména se aktualizují zvlášť.

**Postup:** GET sync/pull/v2 s limit/streams a neprázdným cursorem. Při Dio 400 s nenull cursorem jednou vymaže cursor a restartuje od nuly.404 nebo neobjektová odpověď 200→capability=false+failed a návrat. Mapové kolekce absent→prázdné. Sekvenčně meal_events, glucose, insulin; pak BP, HbA1c, weight, rescue s per-item catch bez doménového fail. Po stránce persistuje neprázdný next_cursor a drží jej doslova; has_more defaultfalse. More bez cursoru→incomplete. Po 1000 stranách při more→incomplete. Validně mapová větev po smyčce nastaví capability=true a podle incomplete OK/failed.

**Vedlejší účinky:** HTTP více stránek, DB upsert/delete, fotografie/reminders přes apply; per-page settings cursor.

**Chyby a meze:** Stránka není jedna DB transakce:cursor se ukládá až po průchodu, ale dřívější row zápisy již commitovaly. Chybné vedlejší položky mohou být přeskočeny a cursor přesto posunut bez failed domény. Missing arrays/has_more se přijímají jako prázdné/false. Neověřuje monotonii nebo změnu neprázdného next_cursor, jen cap. server_time nepoužije.

**Volající a návaznosti:** sync po CGM/dávkových pushích a před legacy pully; 7 apply helperů a UserSettings cursor.

**Čas a souběh:** Na každý request působí účetní wrapper; opaque cursor se neodvozuje z device času. Replay může znovu vykonat již aplikované položky; nejsou tím nově otestované idempotentní vlastnosti všech závislostí.

<a id="symbol-aaebb5f37e50dd00"></a>
### `SyncService._applyMealEventChangeV2`

**ID:** `SYMBOL-aaebb5f37e50dd00` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5208`

```dart
Future<bool> _applyMealEventChangeV2(Map<String, dynamic> item)
```

Přeloží v2 meal tombstone na tvar sdíleného jídelního upsertu.

**Vstupy:** Mutable Map item s deleted_at.

**Výstup:** Future\<bool> isDeleted=deleted_at!=null.

**Postup:** Přepíše item[is_deleted] podle přítomnosti nenull deleted_at, potom await _upsertMealEventFromServer a vrátí bool.

**Vedlejší účinky:** Mění vstupní mapu; DB/foto efekty delegovaného upsertu.

**Chyby a meze:** Vrací true i když chybí ID nebo row lokálně nebyl a upsert nic nezapsal. Nevaliduje formát deleted_at; jakákoli nenull hodnota znamená delete.

**Volající a návaznosti:** _pullChangesV2 první kolekce.

**Čas a souběh:** Kontrakt boolu je klasifikace tombstone, ne počet skutečně smazaných rows.

<a id="symbol-d3686236b41e4440"></a>
### `SyncService._applyGlucoseChangeV2`

**ID:** `SYMBOL-d3686236b41e4440` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5222`

```dart
Future<bool> _applyGlucoseChangeV2(Map<String, dynamic> item)
```

Aplikuje CGM v2 tombstone nebo serverovou změnu a před novým insertem zkusí navázat lokální UUID.

**Vstupy:** Map item:id, is_deleted, idempotency_key, value, timestamp, source, serial, raw, calibration.

**Výstup:** Future\<bool> true pro platnéID tombstone, jinak false.

**Postup:** Bez ID→false. Delete:markDeletedByServerId; pokud 0 a nenulový/neprázdný key, markDeletedByLocalUuid současně naváže id; true. Živý:findByServerId; při absent a key najde byUuid a markSynced(key, id), pak re-read. Pokud pořád absent→legacy insert. Existing nesynced přeskočí; u synced dopočítá hodnoty/fallbacky, porovná včetně isDeleted a podle rozdílu applyServerEditByServerId.

**Vedlejší účinky:** CGM DB soft delete/link/synced/update/insert.

**Chyby a meze:** Navazovací markSynced není guardem veškerých lokálních mutací a může změnit status nalezeného byUuid před následným synced testem; nelze ochranu nesynced zobecnit na každou cestu. Invalid timestamp DateTime.parse vyhodí a přeruší tuto primární kolekci.

**Volající a návaznosti:** _pullChangesV2; GlucoseReadingDao a legacy _upsertGlucoseFromServer.

**Čas a souběh:** Tombstone může vyhrát nad lokálním stavem; u živé větve hlavní server-wins guard nastává až po případném navázání a re-read.

<a id="symbol-27321c5a8f28bb6c"></a>
### `SyncService._applyInsulinChangeV2`

**ID:** `SYMBOL-27321c5a8f28bb6c` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5320`

```dart
Future<bool> _applyInsulinChangeV2(Map<String, dynamic> item)
```

Aplikuje dávkový tombstone nebo doplní serverové klinické změny po sdíleném upsertu.

**Vstupy:** Map item s id, deleted, key, amount, timestamp, note, is_prime a typovými poli.

**Výstup:** Future\<bool> true pro ID tombstone, jinak false.

**Postup:** Delete podle serverId; pokud 0, zkusí idempotencyKey fallback s navázáním ID. Při zásahu načte row a safe obnoví dávkový reminder; true i při absenci. Živá větev nejprve _upsertInsulinFromServer, pak findByServerId; synced row porovná amount/time/note/prime/isDeleted a případně refreshClinicalFieldsFromServer + safe reminder.

**Vedlejší účinky:** DB softdelete/link/upsert/clinical fields a připomínky.

**Chyby a meze:** Bez ID false; ne-synced row po upsertu neupdatuje klinická pole. Případná ne-Dio chyba primární stream přeruší do feed catch; není sekundární per-item skip.

**Volající a návaznosti:** _pullChangesV2; test wrapper; _upsertInsulinFromServer a dávkové DAO.

**Čas a souběh:** Reminder po clinical edit dostává původně načtený row a rozhodovací službu; helper sám není validace bezpečné dávky.

<a id="symbol-87ca8538210eca91"></a>
### `SyncService._applyBloodPressureChangeV2`

**ID:** `SYMBOL-87ca8538210eca91` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5427`

```dart
Future<bool> _applyBloodPressureChangeV2(Map<String, dynamic> item)
```

Propíše BP tombstone nebo naváže klíč před běžným upsertem.

**Vstupy:** Map item:id, is_deleted, idempotency_key a BP obsah.

**Výstup:** Future\<bool> true pro platnéID delete, jinak false.

**Postup:** Delete hardDeleteByServerId, při 0 a neprázdném key hardDeleteByIdempotencyKey. Živý row pokud neexistuje serverId a existuje byKey, linkServerId(localId, id) bez změny statusu; potom _upsertBloodPressureFromServer.

**Vedlejší účinky:** Fyzické DB delete/link/upsert.

**Chyby a meze:** Serverové smazání má přednost i před pending lokální editací a fyzicky ji odstraní. Tato doména používá hard delete, zatímco CGM soft delete.

**Volající a návaznosti:** _pullChangesV2 BP per-itemcatch; sdílený BP upsert.

**Čas a souběh:** Nalezený pending byKey ponechá status, a proto jej následný upsert obsahu chrání. Feed může chybu tohoto helperu přeskočit před cursor persist.

<a id="symbol-73f80caf7e686473"></a>
### `SyncService._applyHba1cChangeV2`

**ID:** `SYMBOL-73f80caf7e686473` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5461`

```dart
Future<bool> _applyHba1cChangeV2(Map<String, dynamic> item)
```

Propíše v2 změnu HbA1c s fyzickým tombstonem a párováním klíče.

**Vstupy:** Map item:id, is_deleted, key a laboratorní obsah.

**Výstup:** Future\<bool> true proID tombstone, jinak false.

**Postup:** Bez ID false; delete podle server ID a případně key fallback. Živý bez existujícího ID najde byKey a linkServerId bez změny statusu; potom _upsertHba1cFromServer.

**Vedlejší účinky:** DB harddelete/link/upsert.

**Chyby a meze:** Delete může odstranit i lokální pending row podle klíče. Neprovádí nový laboratorní přepočet a sám nehlásí doménovou chybu při catch calleru.

**Volající a návaznosti:** V2 HbA1c kolekce per-itemcatch.

**Čas a souběh:** Krok není transakčně spojen s ostatními položkami stránky; cursor se uloží později.

<a id="symbol-a2ef77a3d14193fb"></a>
### `SyncService._applyWeightChangeV2`

**ID:** `SYMBOL-a2ef77a3d14193fb` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5493`

```dart
Future<bool> _applyWeightChangeV2(Map<String, dynamic> item)
```

Propíše v2 změnu hmotnosti s párováním idempotency key.

**Vstupy:** Map item:id, is_deleted, key a měření hmotnosti.

**Výstup:** Future\<bool> true pro platný tombstoneID.

**Postup:** Delete hardDeleteByServerId, případně key fallback při 0. Živá větev při chybějícím server ID naváže byKey přes linkServerId a zavolá sdílený upsert.

**Vedlejší účinky:** Fyzické delete nebo DB link/upsert.

**Chyby a meze:** Serverový tombstone vyhrává i nad místním pending obsahem. True není počet skutečných smazání; chybějící ID vrací false.

**Volající a návaznosti:** _pullChangesV2 weight per-itemcatch; _upsertWeightFromServer.

**Čas a souběh:** LinkServerId zachová status, nepotvrzuje pending edit jako synced; jeho obsah se odešle zvlášť.

<a id="symbol-cc35a9f8fa1ae78b"></a>
### `SyncService._applyRescueChangeV2`

**ID:** `SYMBOL-cc35a9f8fa1ae78b` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5528`

```dart
Future<bool> _applyRescueChangeV2(Map<String, dynamic> item)
```

Propíše v2 léčbu hypa nebo její serverový tombstone.

**Vstupy:** Map item:id, is_deleted a rescue obsah.

**Výstup:** Future\<bool> true proID tombstone, jinak false.

**Postup:** Bez ID false; deleted→hardDeleteByServerId a true. Jinak await _upsertRescueFromServer a false.

**Vedlejší účinky:** Rescue DB harddelete/upsert/link.

**Chyby a meze:** Na rozdíl od BP/HbA1c/váhy tato tombstone větev nemá idempotency_key fallback pro dosud nenavázaný lokální row. Netvoří sama notifikační historii jako specializované ukončení z push replay/PATCH 404.

**Volající a návaznosti:** _pullChangesV2 rescue per-itemcatch; sdílený rescue upsert.

**Čas a souběh:** Aktivní záznam může párovat klíčem ve sdíleném upsertu, tombstone pracuje jen server ID.

<a id="symbol-ae7c4dbeafbaa94b"></a>
### `SyncService._upsertMealEventFromServer`

**ID:** `SYMBOL-ae7c4dbeafbaa94b` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5543`

```dart
Future<void> _upsertMealEventFromServer(
    Map<String, dynamic> serverData,
  )
```

Přenese serverový jídelní záznam do lokálního ID prostoru a zachová čekající místní editace nebo smazání.

**Vstupy:** Map serverData:id, is_deleted, meal_id, user_id, snapshot jména/kategorie, porce, čas, note, nutrition a photo_path.

**Výstup:** Future\<void>; bez ID no-op.

**Postup:** Přeloží server meal_id na lokální/zápornou značku; findByServerId. Zjistí přítomnost alespoň jednoho nutrition klíče a načte 5 živin. Při nenalezení zkusí navázání idempotency key. Lokální deleted čekající server-alive přeskočí, stejně jako živou pending editaci. Existující jinak replace přes updateEvent s uchovaným UUID/createdAt; serverové null texty/porce mohou fallbackovat na dosavadní hodnoty. Nutrition při serverovém snapshotu nahradí všech 5 včetně null, jinak zachová dosavadní. Nový živý insert dostane nové lokální UUID, synced a fallbacky; server deleted absent row nevkládá. Živý photo_path může spustit ensureCached s raw Dio.

**Vedlejší účinky:** DB insert/replace/link/fronta a delegovaná cache fotografie.

**Chyby a meze:** Serverová tombstone projde i pending editací. Null server note zde ponechá starou note, není operace clear. Částečná přítomnost nutrition klíčů aktivuje výměnu všech 5, ostatní mohou být null. Photo helper dostává _dioSurovy, takže nespadá pod zdejší _DioVazanyNaUcet wrapper.

**Volající a návaznosti:** Legacy meal pull i v2 normalizovaný meal helper; _navazatZaznamJidlaPodleKlice, lokalniMealIdZeServeru, NutritionValues a MealEventPhotoService.

**Čas a souběh:** Není jedna transakce přes celý lookup/replace/foto. DateTime.parse chybný timestamp vyhodí; chybějící timestamp nového row používá device now.

<a id="symbol-f91ee414fff5ab5e"></a>
### `SyncService._upsertMealEventFromServer.sn`

**ID:** `SYMBOL-f91ee414fff5ab5e` · **Druh:** function · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5566`

```dart
Value<double?> sn(double? v)
```

Převede jednu serverovou živinu na Drift Value nebo na vynechaný sloupec nového jídelního záznamu.

**Vstupy:** double? v a uzavřený bool posilaSnimek.

**Výstup:** Value<double?>:Value(v) při přítomném snapshotu, jinak Value.absent().

**Postup:** Používá společný bool pro všech 5 živin, nikoli kontrolu přítomnosti každého jednotlivého klíče.

**Vedlejší účinky:** Pouze tvorba Companion hodnoty.

**Chyby a meze:** Value(null) je výslovné „nevím“, kdežto absent nechá schema/default; funkce sama číslo nevaliduje, to již provedlo NutritionValues.

**Volající a návaznosti:** Nový insert uvnitř _upsertMealEventFromServer. Existující replace používá explicitně zachované nebo nové hodnoty.

**Čas a souběh:** Lokální čistá uzávěra nad jedním snapshotem serverové Map.

<a id="symbol-fff253ef170507a4"></a>
### `SyncService._navazatZaznamJidlaPodleKlice`

**ID:** `SYMBOL-fff253ef170507a4` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5707`

```dart
Future<bool> _navazatZaznamJidlaPodleKlice(
    Map<String, dynamic> serverData,
    int serverId,
    bool smazanoNaServeru,
  )
```

Při ztraceném POST ACK propojí jídelní událost se serverovým ID bez vložení duplicitní kopie.

**Vstupy:** Map serverData, int serverId, bool smazanoNaServeru.

**Výstup:** Future\<bool> true pokud našla a vyřídila lokální UUID bezserverId.

**Postup:** Vyžaduje neprázdný String idempotency_key a row podle UUID se serverId null. Stav server deleted→synced; lokálně deleted→deleted; jinak pending_update. Transakčně smaže meal_event frontu, update podle localId serverId, isDeleted OR, stav a updatedAt; pending_update znovu enqueue update.

**Vedlejší účinky:** DB a fronta v jedné transakci.

**Chyby a meze:** Nenese nové hodnoty porce/note z odpovědi; živý telefon schválně odešle PUT i při shodě. Bez dalšího snapshot CAS může stav z lookupu mezitím změnit jiný writer.

**Volající a návaznosti:** _upsertMealEventFromServer před běžným insert/update.

**Čas a souběh:** Serverové smazání má přednost; lokální alive bez ID není automaticky potvrzené synced, ale čeká na dorovnání.

<a id="symbol-05c737fa0dd11b20"></a>
### `SyncService._navazatZaznamJidlaPodleKlice.@transaction:1`

**ID:** `SYMBOL-05c737fa0dd11b20` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5725`

```dart
()
```

Spojí navázání serverového ID a následný místní update intent v jedné DB transakci.

**Stálá role callbacku:** `sync.mealPull.linkLostPostAndRequeueLocalState`

**Vstupy:** Uzavřené lokalni row, serverId, smazanoNaServeru a zvolený stav.

**Výstup:** Future\<void>.

**Postup:** Smaže meal_event intents podle UUID, aktualizuje row podle localId serverId/isDeletedOR/status/now. Pouze pro pending_update přidá nový update intent.

**Vedlejší účinky:** DB row/fronta.

**Chyby a meze:** Neprovádí další čtení současného obsahu nebo CAS; zvolený stav pochází z dřívějšího lookupu.

**Volající a návaznosti:** _navazatZaznamJidlaPodleKlice.

**Čas a souběh:** Serverová tombstone se vyjádří synced+isDeleted; živý lokální row bez ID se znovu odešle PUTem.

<a id="symbol-b1274ed1218706c5"></a>
### `SyncService._navazatZaznamJidlaPodleKlice.@transaction:1.@where:1`

**ID:** `SYMBOL-b1274ed1218706c5` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5731`

```dart
(t)
```

Zaměří row navazovaný na ztracenou POST odpověď.

**Stálá role callbacku:** `sync.mealPull.locateLocalRowForLostPostLink`

**Vstupy:** MealEventsTable t, lokalni.localId.

**Výstup:** Drift Expression\<bool> pro navazující SQL where.

**Postup:** localId=lokalni.localId; Neporovnává původní status, UUID nebo obsah; rozhodnutí je rodičovské.

**Vedlejší účinky:** Sestavení výrazu; DB dotaz/zápis provede až rodič.

**Chyby a meze:** Neporovnává původní status, UUID ani obsah; rozhodnutí o výsledném stavu pochází z dřívějšího lookupu mimo tento update.

**Volající a návaznosti:** Lost-POST link transaction update.

**Čas a souběh:** Výraz se vyhodnotí při provedení SQL; uzavřené hodnoty pocházejí z načteného snapshotu.

<a id="symbol-94834affeb143433"></a>
### `SyncService._lokalniMealIdZeServeru`

**ID:** `SYMBOL-94834affeb143433` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5762`

```dart
Future<int?> _lokalniMealIdZeServeru(int? serverMealId)
```

Přizpůsobí společný překlad katalogového serverového ID aktuální DB služby.

**Vstupy:** Nullable int serverMealId.

**Výstup:** Future<int?> ze static lokalniMealIdZeServeru(_db.mealDao, ...).

**Postup:** Pouze delegace s DAO instance.

**Vedlejší účinky:** Potenciální DB čtení společného helperu.

**Chyby a meze:** Nepoužívá kladné serverové číslo jako náhodné lokální PK. Chyby helperu neobaluje.

**Volající a návaznosti:** _upsertMealEventFromServer.

**Čas a souběh:** Stejný převod používá i Deník přes veřejný static helper; nevzniká druhá specifikace identity.

<a id="symbol-0c16dba89318df47"></a>
### `SyncService.lokalniMealIdZeServeru`

**ID:** `SYMBOL-0c16dba89318df47` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5771`

```dart
static Future<int?> lokalniMealIdZeServeru(
    MealDao? mealDao,
    int? serverMealId,
  )
```

Převede serverové katalogové meal_id na bezpečnou lokální hodnotu také pro import Deníku.

**Vstupy:** MealDao? mealDao, int? serverMealId.

**Výstup:** Future<int?>:null vstup→null, nekladné→0, známé→meal.id, neznámé/bezDAO→záporné server ID.

**Postup:** Po jednoduchých guardech případně await mealDao.findByServerId a použije lokální id nebo -serverMealId.

**Vedlejší účinky:** Nejvýše jedno DB čtení.

**Chyby a meze:** 0 značí mimo katalog; záporná značka dočasně zachovává serverovou identitu. Neprovádí insert katalogové položky nebo kontrolu účtu.

**Volající a návaznosti:** _lokalniMealIdZeServeru; RecordHistoryCubit serverové hledání/import dle callsites.

**Čas a souběh:** Idempotentní překlad na aktuálním katalogu může později změnit zápornou značku na lokální kladné PK po stažení katalogu.

<a id="symbol-c40cc6a6cfd6c010"></a>
### `SyncService._dohojitMealIdZaznamu`

**ID:** `SYMBOL-c40cc6a6cfd6c010` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5785`

```dart
Future<int> _dohojitMealIdZaznamu()
```

Převede dočasné záporné meal_id jídelních událostí na již stažená lokální katalogová PK.

**Vstupy:** Aktuální meal_events a meals.server_id.

**Výstup:** Future\<int> počtu rows customUpdate.

**Postup:** SQL UPDATE meal_events SET meal_id=(SELECT m.id WHERE m.server_id=-meal_events.meal_id ORDER BY m.id LIMIT 1) WHERE meal_id<0 AND EXISTS matching meal. Oznamuje updates:{mealEventsTable}, UpdateKind.update.

**Vedlejší účinky:** DB změna pouze meal_id a invalidace příslušných Drift odběrů.

**Chyby a meze:** Nemění updatedAtLocal, syncStatus, frontu nebo výživu. Zahrne i smazané řádky, protože takový filtr v SQL není. Při duplicitách katalogového serverId vybere nejnižší lokální ID.

**Volající a návaznosti:** sync best-effort po pull katalogu; test wrapper.

**Čas a souběh:** Nezávislá SQL operace po stažení, ne část HTTP transakce. Zde nebyl tento SQL příkaz vykonán.

<a id="symbol-7b70664a8d30a096"></a>
### `SyncService._upsertMealFromServer`

**ID:** `SYMBOL-7b70664a8d30a096` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5798`

```dart
Future<bool> _upsertMealFromServer(
    Map<String, dynamic> serverData, {
    bool porovnat = false,
  })
```

Přenese katalogovou položku nebo odloží nerozhodnutý rozdíl, přičemž chrání místní smazání a frontové editace.

**Vstupy:** Map serverData a porovnat=false.

**Výstup:** Future\<bool> true jen když právě založila novou otázku rozdílu.

**Postup:** Bez id false. Přeloží category_id přes serverId kategorie; načte defaults porce, jednotky a carbs. Každé přítomné makro sanitizuje platneCislo, absent zachová; source přítomný String nebo null. shouldActive=is_active(defaulttrue)&&!is_deleted. Existing inactive+serveralive→earlyreturn. U alive drží telefon při neodeslaném meal intentu; další porovnání 5 polí aktualizuje stávající otázku nebo ji smaže, při porovnat&&rozdíl odloží novou. Jinak updateByServerId podle serveru včetně deaktivace. Nový se vloží pouze alive. Nakonec případně katalogová photo cache.

**Vedlejší účinky:** DB katalog/fronta a optional cache fotografie.

**Chyby a meze:** Serverové smazání projde i pending editací. Pět porovnávaných polí neobsahuje kategorie, makra ani source. Serverová null nebo nenalezená kategorie zachová existing.categoryId. Chybějící makro použije Value.absent a dosavadní hodnotu při update zachová; přítomné null použije Value(null) a může ji vymazat. Return true není počet update/insert.

**Volající a návaznosti:** _pullMealsCatalog; staré karty normalizace/porovnání/rozhodnutí zůstávají společnou referencí.

**Čas a souběh:** Lookup, kontrola fronty, otázka a update nejsou jedna obalová transakce; photo helper je samostatná best-effort služba.

<a id="symbol-37966619d91f8192"></a>
### `SyncService._upsertMealFromServer.makro`

**ID:** `SYMBOL-37966619d91f8192` · **Druh:** function · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5825`

```dart
Value<double?> makro(String k)
```

Rozliší nepřítomné serverové makro od explicitní neznámé nebo neplatné hodnoty katalogu.

**Vstupy:** String k a uzavřená Map serverData.

**Výstup:** Value<double?> s platneCislo(v) při containsKey, jinak absent.

**Postup:** Přítomný num konečný nezáporný převádí na double; null/text/NaN/infinity/záporné→Value(null). Chybějící klíč→absent.

**Vedlejší účinky:** Pouze Companion hodnota.

**Chyby a meze:** Nepoužívá serverové maxima jednotlivých živin, jen obecný finite/nonnegative sanitizer; explicitní null může smazat známou lokální hodnotu při update.

**Volající a návaznosti:** _upsertMealFromServer kcal/protein/fat/fiber/portion_grams.

**Čas a souběh:** Čistá lokální funkce; všechny volané klíče sdílejí stejný přijatý serverový snapshot.

<a id="symbol-9b5e6d9da432c55f"></a>
### `SyncService._upsertCategoryFromServer`

**ID:** `SYMBOL-9b5e6d9da432c55f` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5947`

```dart
Future<void> _upsertCategoryFromServer(
    Map<String, dynamic> serverData,
  )
```

Naváže nebo vytvoří lokální kategorii podle serverového ID.

**Vstupy:** Map:id, name.

**Výstup:** Future\<void>; bez ID no-op.

**Postup:** Name String nebo prázdné. Existující findByServerId→updateByServerId pouze name. Nová→insert name, nameNormalized=name.toLowerCase(), server ID a device created/updated časy.

**Vedlejší účinky:** Kategorie DB lookup/update/insert.

**Chyby a meze:** Update explicitně neaktualizuje nameNormalized nebo updatedAtLocal; neprovádí trim, jazykovou normalizaci ani delete podle chybějící serverové položky.

**Volající a návaznosti:** _pullCategories.

**Čas a souběh:** Sekvenční lookup/write bez vlastní transakce; funkce nemá unikátní konflikt retry.

<a id="symbol-79d8a71f64a5b6c6"></a>
### `SyncService._upsertGlucoseFromServer`

**ID:** `SYMBOL-79d8a71f64a5b6c6` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:5974`

```dart
Future<void> _upsertGlucoseFromServer(
    Map<String, dynamic> serverData,
  )
```

Vloží skutečně nově rozpoznaný CGM serverový row v legacy cestě.

**Vstupy:** Map:id, user_id, value, timestamp, source, sensor_serial, raw_value, is_calibration.

**Výstup:** Future\<void>; bez ID nebo při existujícím serverId no-op.

**Postup:** findByServerId; pokud absent, uuidV4 a insert se server userID nebo scope, value num.toDouble nebo 0, time parse nebo now, source nebo manual, raw/calibration, synced a lokálními časy.

**Vedlejší účinky:** DB insert a generování UUID.

**Chyby a meze:** Sama nezkouší idempotency_key, neaktualizuje existující serverId a neřeší tombstone. Chybějící value→0 je implementovaný fallback, nikoli měřená nula; invalid timestamp vyhodí.

**Volající a návaznosti:** _pullGlucoseReadings a živá v2 větev po vlastním párování.

**Čas a souběh:** Stav synced označuje serverový původ, ne klinicky validní hodnotu nebo čerstvost.

<a id="symbol-8a76fce4a64b7818"></a>
### `SyncService._upsertInsulinFromServer`

**ID:** `SYMBOL-8a76fce4a64b7818` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6010`

```dart
Future<String> _upsertInsulinFromServer(
    Map<String, dynamic> serverData,
  )
```

Naváže dávku podle serverId/klíče nebo ji vloží a obnoví typ a vazbu na jídlo.

**Vstupy:** Map dávkových polí včetně id, ikey, meal_event_id, type/name/subtype/pen, amount, time, note, prime.

**Výstup:** Future\<String>:skip-no-id, skip-by-sid, updated-sid nebo inserted.

**Postup:** Bez id skip. Existing by serverId:meal_event_id dorovná pokud se liší a není ruční intent; refreshTypeIfSynced; skip-by-sid. Jinak by ikey: DAO updateServerId, případně vazba bez intentu, re-read a obnova typu; updated-sid. Skutečně nový→uuidV4, insert s fallback účtu, amount=0/type rapid/name empty/time now/source manual defaulty a ikey nebo UUID; pokud server timestamp existuje, safe poUlozeniDavky reminder; inserted.

**Vedlejší účinky:** DB lookup/link/type/mealId/insert a dávkové připomínky.

**Chyby a meze:** Návrat skip-by-sid může doprovázet změnu vazby nebo typu, nejde vždy o no-op. Amount/time/note/prime existující row tady nedorovnává, to dělá v2 obal. Dávkovou vazbu může aktualizovat i při nesynced stavu, pokud není ruční intent.

**Volající a návaznosti:** Legacy dávkový pull i _applyInsulinChangeV2; DAO updateServerId zachová pending_update/deleted a pouze pending s původním null ID může přepnout na synced.

**Čas a souběh:** Novou hodnotu klinicky nevaliduje a neprovádí unit conversion. Refresh typového snapshotu a navázání nejsou atomická jedna operace celého upsertu.

<a id="symbol-48fdcc7c20ff0494"></a>
### `SyncService._upsertInsulinFromServer.refreshTypeIfSynced`

**ID:** `SYMBOL-48fdcc7c20ff0494` · **Druh:** function · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6037`

```dart
Future<void> refreshTypeIfSynced(InsulinDoseRow row)
```

Dorovná serverový typ, pojmenování, subtyp a pero pouze u potvrzené lokální dávky.

**Vstupy:** InsulinDoseRow row; uzavřené serverInsulinType/name/subtype/pen.

**Výstup:** Future\<void>; bez synced nebo bez rozdílu no-op.

**Postup:** Porovná 4 typová pole, při změně updateTypeFields(localId, ...) a safe poZmeneDavkyRadkuBezpecne s původním row.

**Vedlejší účinky:** DB typová změna a případná úprava dávkové připomínky.

**Chyby a meze:** Neaktualizuje množství/čas/note/prime; porovnání stavu je ze snapshotu row a DAO volání nemusí samo CAS kontrolovat celý obsah.

**Volající a návaznosti:** Dvě větve _upsertInsulinFromServer pro serverId a pro re-read po navázání ikey.

**Čas a souběh:** Async lokální funkce; změna lokálního obsahu během awaitů není univerzálně vyloučená.

<a id="symbol-83a712fda5ca2f73"></a>
### `SyncService._findMealEventByServerId`

**ID:** `SYMBOL-83a712fda5ca2f73` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6155`

```dart
Future<MealEventRow?> _findMealEventByServerId(int serverId)
```

Najde místní jídelní událost i mimo poslední recent okno a včetně smazaných rows.

**Vstupy:** int serverId.

**Výstup:** Future<MealEventRow?> z mealEventDao.firstByServerId.

**Postup:** Pouhá delegace na indexovaný/limitovaný DAO lookup, nikoli scan getRecent500.

**Vedlejší účinky:** DB čtení.

**Chyby a meze:** Více rows stejného serverId neřeší jako skupinu; vrátí representative podle DAO kontraktu.

**Volající a návaznosti:** _upsertMealEventFromServer.

**Čas a souběh:** Nepřidává časový ani účtový filtr; důležité pro staré tombstones z v2.

<a id="symbol-cf4660ab448370c9"></a>
### `SyncService._pushWithRetry`

**ID:** `SYMBOL-cf4660ab448370c9` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6166`

```dart
Future<bool> _pushWithRetry({
    required String path,
    required Map<String, dynamic> data,
    required Future<void> Function(int?) onSuccess,
    required Future<void> Function(int?) onDuplicate,
    required SyncQueueRow queueItem,
    required StringBuffer log,
  })
```

Odešle queued POST s nejvýše 3 pokusy a rozliší vytvoření, duplikát, trvalou chybu a výpadek.

**Vstupy:** path, data, onSuccess(int?), onDuplicate(int?), SyncQueueRow queueItem, StringBuffer log.

**Výstup:** Future\<bool> true po 200/201 callbacku nebo 409 callbacku, jinak false.

**Postup:** Pro attempt=0..2 POST přes account wrapper.200/201 čte top-level id nullable, await onSuccess, true. Dio account-change cancel→false bez attempt.404/422 loguje request/response těla.409 čte pouze top-level id, await onDuplicate, true.400/404/422→markDeadLetter a false. Ostatní Dio→_zaznamenatChybuFronty; pokud zbývá pokus, prodleva 1 s a 2 s. Po vyčerpání zaloguje a vrátí false. Neočekávaný nevyhozený HTTP opakuje bez prodlevy dané větve/attempt metadata.

**Vedlejší účinky:** HTTP, retry delays, DB queue a provozní texty včetně potenciálního obsahu payloadu.

**Chyby a meze:** Nenull ID nevyžaduje pro true; ACK callback může s null ID pouze smazat frontu. Callback/type/DB ne-Dio chyba se nezachytí.409 nested error/detail zde neparsuje, na rozdíl od katalogového POST helperu.

**Volající a návaznosti:** _pushMealEvents a pushWithRetryForTest.

**Čas a souběh:** Persistence backoff je mimo krátké 1/2 s retry. Toto tělo nepřehodnocuje původní data mezi pokusy a nevlastní distribuovaný idempotency mechanismus, jen přenese dodaný klíč.

<a id="symbol-616b725debcfe5e9"></a>
### `SyncService._eventToPayload`

**ID:** `SYMBOL-616b725debcfe5e9` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6270`

```dart
Future<Map<String, dynamic>> _eventToPayload(MealEventRow event)
```

Přeloží lokální jídelní událost na POST payload bez záměny lokálního a serverového katalogového ID.

**Vstupy:** MealEventRow event s mealId, porcí, časem, note, UUID a výživovým snapshotem.

**Výstup:** Future<Map<String, dynamic>> se server meal_id nebo meal_name_override, porcí, timeUTC, note, key, source=mobile a případně 5 nutrition poli.

**Postup:** Záporné mealId interpretuje jako -server ID, jinak hledá lokální mealDao.getById a vezme jeho serverId. Při nenalezeném ID loguje a použije snapshot jména místo ID. Přidá snimekVyzivyProServer.

**Vedlejší účinky:** DB lookup a provozní log při chybějícím serverId; mapování payloadu.

**Chyby a meze:** Nevytváří katalogové jídlo v této funkci a neověřuje portion validity. Poznámku vkládá včetně null. Snapshot bez živin může nechat server doplnit aktuální katalog; není to výpočet na tomto místě.

**Volající a návaznosti:** _pushMealEvents před generickým POST retry.

**Čas a souběh:** Čas odesílá jako UTC ISO8601; idempotency_key je event.localUuid, ne nové UUID při každém pokusu.

<a id="symbol-98361c4acfc29ff3"></a>
### `SyncService.snimekVyzivyProServer`

**ID:** `SYMBOL-98361c4acfc29ff3` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6313`

```dart
static Map<String, double?> snimekVyzivyProServer(MealEventRow e)
```

Předá uložený výživový snapshot jídla pouze tehdy, když má alespoň jednu známou živinu.

**Vstupy:** MealEventRow e; NutritionValues.zeZaznamu.

**Výstup:** Map<String, double?> prázdná při jePrazdne, jinak doPayloadu všech 5 živin.

**Postup:** Deleguje načtení/sanitizaci nutrition_* na společný model; není nové násobení porce.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Jedna známá živina znamená, že se odešle celá mapa 5 polí včetně null neznámých. Nejde o současná makra katalogu.

**Volající a návaznosti:** _eventToPayload; NutritionValues má dřívější společnou referenci.

**Čas a souběh:** Čistá projekce snapshotu v čase načtení row; serverová podpora starších verzí se touto funkcí neověřuje.

<a id="symbol-6178122ab80385b7"></a>
### `SyncService._mealNameToKey`

**ID:** `SYMBOL-6178122ab80385b7` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6320`

```dart
static String _mealNameToKey(String name)
```

Vytvoří serverově přípustný klíč katalogového jídla z jeho názvu.

**Vstupy:** String name.

**Výstup:** String složený z ASCII a-z, 0-9, _ o délce alespoň 2.

**Postup:** Lowercase, přepis explicitní české/slovenské diakritické mapy; skupiny whitespace/hyphen→_; ostatní nepovolené znaky odstraní. Pokud key.length<2, přidá doslovné meal.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Nezaručuje unikátnost:více názvů může dát stejný klíč; 409 se řeší v calleru. Nemá horní limit délky a neprovádí plnou Unicode transliteraci.

**Volající a návaznosti:** _pushLocalMeals; forEach callback přepisuje jednotlivé znaky.

**Čas a souběh:** Stejný název vrací stejný klíč; key se negeneruje náhodně.

<a id="symbol-ef17b542326eb389"></a>
### `SyncService._mealNameToKey.@forEach:1`

**ID:** `SYMBOL-ef17b542326eb389` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6345`

```dart
(from, to)
```

Nahradí jednu známou českou/slovenskou diakritickou variantu v odvozeném klíči.

**Stálá role callbacku:** `sync.catalogKey.transliterateOneKnownDiacritic`

**Vstupy:** String from, to z konstantní mapy a mutable uzavřený key.

**Výstup:** void; key=key.replaceAll(from, to).

**Postup:** Pro každý mapový pár nahradí všechny přesné výskyty v již lowercase textu.

**Vedlejší účinky:** Změna lokálního String klíče v paměti.

**Chyby a meze:** Není univerzální Unicode normalizace; zbylé nepovolené znaky odstraní až rodičovská regex fáze.

**Volající a návaznosti:** _mealNameToKey diacriticMap.forEach.

**Čas a souběh:** Sekvenční pevná mapa; nečte locale zařízení a negeneruje unikátní suffix.

<a id="symbol-4db74f7c3c531085"></a>
### `SyncService.dispose`

**ID:** `SYMBOL-4db74f7c3c531085` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6356`

```dart
void dispose()
```

Odpojí konektivitu a zavře výstupní stream controllery této instance.

**Vstupy:** _connectivitySub a syncing, lastSync, outcome controller.

**Výstup:** void.

**Postup:** Zavolá cancel connectivity a close tří controllerů bez await.

**Vedlejší účinky:** Ukončení budoucího odběru a proudů.

**Chyby a meze:** Neruší dříve spuštěný sync/HTTP, nenastaví disposed guard a neblokuje nové volání sync. Pozdější controller.add může vyhodit; funkce nevrací Future pro koordinaci dokončení.

**Volající a návaznosti:** Volající životního cyklu instance; v mobile/lib nebyl nalezen explicitní syncService.dispose callsite podle cíleného hledání.

**Čas a souběh:** Opakované startListening může ztratit dřívější subscription; dispose zruší jen poslední uložený.

<a id="symbol-fc437a427b64fd08"></a>
### `_DioVazanyNaUcet`

**ID:** `SYMBOL-fc437a427b64fd08` · **Druh:** class · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6380`

```dart
class _DioVazanyNaUcet
```

Ohraničí vlastní HTTP požadavky SyncService platností zachycené účtové generace.

**Vstupy:** Surové Dio a int? Function() poskytující generaci hlavního běhu.

**Výstup:** Obal get/post/put/patch/delete s _hlidat.

**Postup:** Pro request zachytí generaci běhu nebo current, ověří ji před a po await; zápisovým verbům přidává Options.extra přes GeneraceUctuPozadavku.

**Vedlejší účinky:** Skutečné HTTP přes původní Dio s jeho interceptory.

**Chyby a meze:** Neobaluje delegované photo/settings/pen služby automaticky. GET sám nenese extra generace a spoléhá na po response check; nezruší fyzický request cancelTokenem v okamžiku změny.

**Volající a návaznosti:** SyncService late final _dio; AuthInterceptor má opt-in preflight gate po načtení tokenu.

**Čas a souběh:** Generace je per isolate; platnost v jednom wrapperu neudělá DB/transakci následného calleru atomickou.

<a id="symbol-7f359dbf0a4a3cb8"></a>
### `_DioVazanyNaUcet.new`

**ID:** `SYMBOL-7f359dbf0a4a3cb8` · **Druh:** constructor · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6381`

```dart
_DioVazanyNaUcet(this._dio, this._generaceBehu)
```

Uloží síťového klienta a odložený getter generace hlavního syncu.

**Vstupy:** Dio _dio, int? Function() _generaceBehu.

**Výstup:** Instance obalu bez HTTP.

**Postup:** Přiřadí dvě final reference.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Při konstrukci generaci nezachytí; pozdější requesty ji čtou znovu.

**Volající a návaznosti:** SyncService lazy _dio inicializace.

**Čas a souběh:** Díky getteru může stejný obal používat generaci aktivního běhu i null mimo běh.

<a id="symbol-977d6e2aa0bf40ce"></a>
### `_DioVazanyNaUcet.get`

**ID:** `SYMBOL-977d6e2aa0bf40ce` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6386`

```dart
Future<Response<T>> get<T>(
    String path, {
    Map<String, dynamic>? queryParameters,
  })
```

Odešle GET přes účtovou kontrolu wrapperu.

**Vstupy:** String path; optional queryParameters Map<String, dynamic>.

**Výstup:** Future<Response\<T>> nebo původní/account-changed DioException.

**Postup:** Přímo vrátí _hlidat\<T>(path, callback get); GET předá queryParameters bez generation extra.

**Vedlejší účinky:** HTTP GET při platném účtu.

**Chyby a meze:** Tento tenký obal nepřidává retry, timeout, CAS nebo payload validaci; Dio konfiguraci/interceptory přebírá ze sdíleného klienta.

**Volající a návaznosti:** Vlastní GET callsites SyncService; samostatný callback má stabilní roli.

**Čas a souběh:** _hlidat zachytí jednu generaci na konkrétní request a ověří návrat; nečeká na následné DB potvrzení calleru.

<a id="symbol-2b8b91fdb1d7f784"></a>
### `_DioVazanyNaUcet.get.@_hlidat:1`

**ID:** `SYMBOL-2b8b91fdb1d7f784` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6392`

```dart
(_)
```

Provede skutečný GET po předchozí kontrole generace.

**Stálá role callbacku:** `sync.http.executeGetForCapturedGeneration`

**Vstupy:** Ignorovaný int argument g od _hlidat; path a queryParameters.

**Výstup:** Future<Response\<T>> původního Dio.

**Postup:** _dio.get\<T>(path, queryParameters:queryParameters); g neukládá do Options.

**Vedlejší účinky:** HTTP GET bez zápisové generation extra značky.

**Chyby a meze:** Bez vlastní retry/response validace; Dio nebo account-check chyby zpracovává _hlidat a vyšší caller.

**Volající a návaznosti:** _DioVazanyNaUcet.get; AuthInterceptor ověří označené write požadavky po načtení tokenu.

**Čas a souběh:** Generace g je konkrétní snapshot requestu; po odpovědi ji znovu porovná _hlidat, poté může caller pokračovat DB operací.

<a id="symbol-f35a1ca1625a7199"></a>
### `_DioVazanyNaUcet.post`

**ID:** `SYMBOL-f35a1ca1625a7199` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6395`

```dart
Future<Response<T>> post<T>(String path, {Object? data})
```

Odešle POST přes účtovou kontrolu wrapperu.

**Vstupy:** String path; optional data Object?.

**Výstup:** Future<Response\<T>> nebo původní/account-changed DioException.

**Postup:** Přímo vrátí _hlidat\<T>(path, callback post); Zápisový callback přidá Options od GeneraceUctuPozadavku.oznacit(g).

**Vedlejší účinky:** HTTP POST při platném účtu.

**Chyby a meze:** Tento tenký obal nepřidává retry, timeout, CAS nebo payload validaci; Dio konfiguraci/interceptory přebírá ze sdíleného klienta.

**Volající a návaznosti:** Vlastní POST callsites SyncService; samostatný callback má stabilní roli.

**Čas a souběh:** _hlidat zachytí jednu generaci na konkrétní request a ověří návrat; nečeká na následné DB potvrzení calleru.

<a id="symbol-3bf660c26536832b"></a>
### `_DioVazanyNaUcet.post.@_hlidat:1`

**ID:** `SYMBOL-3bf660c26536832b` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6397`

```dart
(g)
```

Provede skutečný POST po předchozí kontrole generace.

**Stálá role callbacku:** `sync.http.executePostForCapturedGeneration`

**Vstupy:** int g od _hlidat; path a data.

**Výstup:** Future<Response\<T>> původního Dio.

**Postup:** _dio.post\<T>(path, data:data, options:GeneraceUctuPozadavku.oznacit(g)).

**Vedlejší účinky:** HTTP POST; zápisový request navíc nese account generation extra.

**Chyby a meze:** Bez vlastní retry/response validace; Dio nebo account-check chyby zpracovává _hlidat a vyšší caller.

**Volající a návaznosti:** _DioVazanyNaUcet.post; AuthInterceptor ověří označené write požadavky po načtení tokenu.

**Čas a souběh:** Generace g je konkrétní snapshot requestu; po odpovědi ji znovu porovná _hlidat, poté může caller pokračovat DB operací.

<a id="symbol-6775092553a59e4a"></a>
### `_DioVazanyNaUcet.put`

**ID:** `SYMBOL-6775092553a59e4a` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6404`

```dart
Future<Response<T>> put<T>(String path, {Object? data})
```

Odešle PUT přes účtovou kontrolu wrapperu.

**Vstupy:** String path; optional data Object?.

**Výstup:** Future<Response\<T>> nebo původní/account-changed DioException.

**Postup:** Přímo vrátí _hlidat\<T>(path, callback put); Zápisový callback přidá Options od GeneraceUctuPozadavku.oznacit(g).

**Vedlejší účinky:** HTTP PUT při platném účtu.

**Chyby a meze:** Tento tenký obal nepřidává retry, timeout, CAS nebo payload validaci; Dio konfiguraci/interceptory přebírá ze sdíleného klienta.

**Volající a návaznosti:** Vlastní PUT callsites SyncService; samostatný callback má stabilní roli.

**Čas a souběh:** _hlidat zachytí jednu generaci na konkrétní request a ověří návrat; nečeká na následné DB potvrzení calleru.

<a id="symbol-8c356ce9a6772961"></a>
### `_DioVazanyNaUcet.put.@_hlidat:1`

**ID:** `SYMBOL-8c356ce9a6772961` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6406`

```dart
(g)
```

Provede skutečný PUT po předchozí kontrole generace.

**Stálá role callbacku:** `sync.http.executePutForCapturedGeneration`

**Vstupy:** int g od _hlidat; path a data.

**Výstup:** Future<Response\<T>> původního Dio.

**Postup:** _dio.put\<T>(path, data:data, options:GeneraceUctuPozadavku.oznacit(g)).

**Vedlejší účinky:** HTTP PUT; zápisový request navíc nese account generation extra.

**Chyby a meze:** Bez vlastní retry/response validace; Dio nebo account-check chyby zpracovává _hlidat a vyšší caller.

**Volající a návaznosti:** _DioVazanyNaUcet.put; AuthInterceptor ověří označené write požadavky po načtení tokenu.

**Čas a souběh:** Generace g je konkrétní snapshot requestu; po odpovědi ji znovu porovná _hlidat, poté může caller pokračovat DB operací.

<a id="symbol-21e193b71e63dafb"></a>
### `_DioVazanyNaUcet.patch`

**ID:** `SYMBOL-21e193b71e63dafb` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6413`

```dart
Future<Response<T>> patch<T>(String path, {Object? data})
```

Odešle PATCH přes účtovou kontrolu wrapperu.

**Vstupy:** String path; optional data Object?.

**Výstup:** Future<Response\<T>> nebo původní/account-changed DioException.

**Postup:** Přímo vrátí _hlidat\<T>(path, callback patch); Zápisový callback přidá Options od GeneraceUctuPozadavku.oznacit(g).

**Vedlejší účinky:** HTTP PATCH při platném účtu.

**Chyby a meze:** Tento tenký obal nepřidává retry, timeout, CAS nebo payload validaci; Dio konfiguraci/interceptory přebírá ze sdíleného klienta.

**Volající a návaznosti:** Vlastní PATCH callsites SyncService; samostatný callback má stabilní roli.

**Čas a souběh:** _hlidat zachytí jednu generaci na konkrétní request a ověří návrat; nečeká na následné DB potvrzení calleru.

<a id="symbol-bb56e170bee91e95"></a>
### `_DioVazanyNaUcet.patch.@_hlidat:1`

**ID:** `SYMBOL-bb56e170bee91e95` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6415`

```dart
(g)
```

Provede skutečný PATCH po předchozí kontrole generace.

**Stálá role callbacku:** `sync.http.executePatchForCapturedGeneration`

**Vstupy:** int g od _hlidat; path a data.

**Výstup:** Future<Response\<T>> původního Dio.

**Postup:** _dio.patch\<T>(path, data:data, options:GeneraceUctuPozadavku.oznacit(g)).

**Vedlejší účinky:** HTTP PATCH; zápisový request navíc nese account generation extra.

**Chyby a meze:** Bez vlastní retry/response validace; Dio nebo account-check chyby zpracovává _hlidat a vyšší caller.

**Volající a návaznosti:** _DioVazanyNaUcet.patch; AuthInterceptor ověří označené write požadavky po načtení tokenu.

**Čas a souběh:** Generace g je konkrétní snapshot requestu; po odpovědi ji znovu porovná _hlidat, poté může caller pokračovat DB operací.

<a id="symbol-799e812081b52d15"></a>
### `_DioVazanyNaUcet.delete`

**ID:** `SYMBOL-799e812081b52d15` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6422`

```dart
Future<Response<T>> delete<T>(String path)
```

Odešle DELETE přes účtovou kontrolu wrapperu.

**Vstupy:** String path; bez těla v tomto rozhraní.

**Výstup:** Future<Response\<T>> nebo původní/account-changed DioException.

**Postup:** Přímo vrátí _hlidat\<T>(path, callback delete); Zápisový callback přidá Options od GeneraceUctuPozadavku.oznacit(g).

**Vedlejší účinky:** HTTP DELETE při platném účtu.

**Chyby a meze:** Tento tenký obal nepřidává retry, timeout, CAS nebo payload validaci; Dio konfiguraci/interceptory přebírá ze sdíleného klienta.

**Volající a návaznosti:** Vlastní DELETE callsites SyncService; samostatný callback má stabilní roli.

**Čas a souběh:** _hlidat zachytí jednu generaci na konkrétní request a ověří návrat; nečeká na následné DB potvrzení calleru.

<a id="symbol-d99cc615855e9429"></a>
### `_DioVazanyNaUcet.delete.@_hlidat:1`

**ID:** `SYMBOL-d99cc615855e9429` · **Druh:** callback · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6424`

```dart
(g)
```

Provede skutečný DELETE po předchozí kontrole generace.

**Stálá role callbacku:** `sync.http.executeDeleteForCapturedGeneration`

**Vstupy:** int g od _hlidat; path.

**Výstup:** Future<Response\<T>> původního Dio.

**Postup:** _dio.delete\<T>(path, options:GeneraceUctuPozadavku.oznacit(g)).

**Vedlejší účinky:** HTTP DELETE; zápisový request navíc nese account generation extra.

**Chyby a meze:** Bez vlastní retry/response validace; Dio nebo account-check chyby zpracovává _hlidat a vyšší caller.

**Volající a návaznosti:** _DioVazanyNaUcet.delete; AuthInterceptor ověří označené write požadavky po načtení tokenu.

**Čas a souběh:** Generace g je konkrétní snapshot requestu; po odpovědi ji znovu porovná _hlidat, poté může caller pokračovat DB operací.

<a id="symbol-a2ffc590ff5df43f"></a>
### `_DioVazanyNaUcet._hlidat`

**ID:** `SYMBOL-a2ffc590ff5df43f` · **Druh:** method · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6430`

```dart
Future<Response<T>> _hlidat<T>(
    String path,
    Future<Response<T>> Function(int generace) pozadavek,
  )
```

Odmítne request nebo jeho odpověď, pokud se změnil účet/session.

**Vstupy:** String path, Future<Response\<T>> Function(int generace) pozadavek; getter generace běhu/current.

**Výstup:** Future<Response\<T>> při zachované generaci, jinak GeneraceUctuPozadavku.chyba typu Dio cancel.

**Postup:** Zachytí g, před voláním isCurrent, jinak throw s RequestOptions(path). Await request; DioException při změně nahradí account cancel, jinak rethrow. Po úspěchu znovu isCurrent, jinak account cancel z response.requestOptions; pak vrátí původní Response.

**Vedlejší účinky:** Spuštění dodaného HTTP callbacku; bez vlastních DB/settings.

**Chyby a meze:** Chytá pouze DioException; ne-Dio chyba callbacku se nezmění na account cancel. Kontrola po odpovědi nevrací zpět již serverem provedený zápis.

**Volající a návaznosti:** get/post/put/patch/delete obalu; GeneraceUctuPozadavku a AccountScope.

**Čas a souběh:** Generace je zachycená před prvním await; fyzické abortování requestu se zde neimplementuje, jen neodešle nebo odmítne výsledek.

<a id="symbol-476a2926dd85729b"></a>
### `_BehZrusenZmenouUctu`

**ID:** `SYMBOL-476a2926dd85729b` · **Druh:** class · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6455`

```dart
class _BehZrusenZmenouUctu implements Exception
```

Označí interní ukončení hlavního cyklu při neplatné generaci.

**Vstupy:** Žádný payload; implementuje Exception.

**Výstup:** Typ výjimky pro řízení sync catch.

**Postup:** Obsahuje pouze const konstruktor, žádné custom toString nebo logiku.

**Vedlejší účinky:** Žádné IO.

**Chyby a meze:** Není stejný typ jako Dio account cancel; sync má pro něj vlastní catch.

**Volající a návaznosti:** _hlidatUcetBehu vyhazuje, sync zachytí a vrátí _zrusenoZmenouUctu.

**Čas a souběh:** Synchronní interní signal; nepřenáší se po HTTP ani neslouží k vymazání účtu.

<a id="symbol-839b48e73c6d11f7"></a>
### `_BehZrusenZmenouUctu.new`

**ID:** `SYMBOL-839b48e73c6d11f7` · **Druh:** constructor · **Deklarace:** `mobile/lib/data/remote/sync_service.dart:6456`

```dart
const _BehZrusenZmenouUctu()
```

Vytvoří konstantní signál změněné účtové generace.

**Vstupy:** Bez argumentů.

**Výstup:** const _BehZrusenZmenouUctu.

**Postup:** Prázdný konstruktor.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nevytváří diagnostická data ani automaticky nezastaví nečekaný caller, který jej nezachytí.

**Volající a návaznosti:** _hlidatUcetBehu throw const; sync typový catch.

**Čas a souběh:** Bez await; doručení výjimky ukončí současný sync krok pouze při propagaci k hlavnímu handleru.


<a id="manual-glucose-transport-20261105"></a>
## Doplněk: přenos úprav a smazání ručních glykémií

Tři následující metody jsou nové deklarace v klientovi. [Technická kapitola](../../technika/synchronizacni-sluzba.md#manual-glucose-transport-20261105) vysvětluje rozdílné PATCH/DELETE větve, počet potvrzení a otevřenou mez backendového rozhraní. Žádné skutečné hodnoty, API, databáze, účty, úložiště nebo testy nebyly použity. Interní výběry a potvrzení DAO mají samostatný posudek.

<a id="symbol-eebe710d98d247d4"></a>

### `SyncService._cestaRucniGlykemie`

**ID:** `SYMBOL-eebe710d98d247d4` · **Zdroj:** `mobile/lib/data/remote/sync_service.dart:2376–2378`. Revize 5. 11. 2026, **NOT_EXECUTED**.

Podpis či krátká definice ze zdroje; u delší metody je zde pouze hlavička:

```dart
  static String _cestaRucniGlykemie(String localUuid) =>
      '${ApiConstants.glucoseReadingsPath}manual/'
      '${Uri.encodeComponent(localUuid)}';
```

**Návratový typ:** `String`.

**Vstupy:**

- `localUuid: String`, povinný poziční parametr. Identifikátor řádku; skutečná hodnota se nečte.

**Účel:** Sestavit klientskou relativní cestu ručního záznamu.

**Postup a větve:** Spojí ApiConstants.glucoseReadingsPath, doslovné manual/ a Uri.encodeComponent(localUuid). Konkrétní přečtená konstanta je /api/v1/glucose/readings/.

**Výsledek:** String /api/v1/glucose/readings/manual/ následovaný zakódovanou komponentou identifikátoru.

**Účinky:** Žádné vlastní I/O nebo čtení účtu; pouze tvorba řetězce.

**Chyby a meze:** Neověřuje formát UUID, vlastnictví, existenci záznamu nebo serverovou registraci. Chyby delegovaného kodéru nemají vlastní catch.

**Návaznosti:** PATCH a DELETE v _pushRucniGlykemieZmeny. Omezené lokátory backendových cest představují oddělené otevřené rozhraní, ne nová API karta odvozená z klienta.

**Čas a životní cyklus:** Nevytváří ani nemění čas měření; validace a interpretace řádku se delegují jiným vrstvám.

**Příklady / kontroly — NOT_EXECUTED:**

- `D77-SYNC-NR-01`: Předá localUuid jako jedinou komponentu Uri.encodeComponent a spojí ji s relativním glucoseReadingsPath a manual/. Nečte skutečný UUID nebo záznam.

<a id="symbol-f60c4bddbec2d82d"></a>

### `SyncService._pushRucniGlykemieZmeny`

**ID:** `SYMBOL-f60c4bddbec2d82d` · **Zdroj:** `mobile/lib/data/remote/sync_service.dart:2380–2442`. Revize 5. 11. 2026, **NOT_EXECUTED**.

Podpis či krátká definice ze zdroje; u delší metody je zde pouze hlavička:

```dart
  Future<int> _pushRucniGlykemieZmeny(StringBuffer log) async {
```

**Návratový typ:** `Future<int>`.

**Vstupy:**

- `log: StringBuffer`, povinný poziční parametr. Předaný buffer pro provozní výpisy; wrapper vytváří nový a nepředává jej zpět.

**Účel:** Přenést vyžádané seznamy úprav a smazání ručních glykémií a vrátit vlastní počítadlo potvrzených lokálních operací.

**Postup a větve:** Načte DAO getRucniCekajiciOprava a getRucniCekajiciSmazani v jednom úvodním try; při výjimce zapíše do log a vrátí 0. Oba prázdné seznamy také vrátí 0. Úpravy posílá sekvenčně PATCH s jediným data klíčem `value: r.value` a cestou od helperu; po dokončeném await přičte 1 jen při true z potvrditOdeslaniUpravy(r). DioException se statusem 404 deleguje vratitNaZalozeni, 409 prijmoutSmazaniZeServeru, 403 nebo 422 oznacitZmenuOdmitnutou, ostatní/null status označí obecnou chybu. Pak sekvenčně DELETE; dokončený await nebo DioException se statusem 404 přičte int z potvrditSmazani, 403 pouze označí odmítnutí, ostatní/null status označí chybu. Na konci při obecné chybě volá _domainFail pro glucose_manual s výchozími pushed=0 a pulled=0 a poté vrátí hotovo. Hodnota se v této vrstvě neposouvá v čase, nepřepočítává do jiných jednotek ani medicínsky nevyhodnocuje.

**Výsledek:** `Future<int>`; při normálním dokončení hotovo = úspěšná bool potvrzení úprav plus int výsledky potvrditSmazani. Nejde o počet requestů, HTTP 2xx nebo všechny zpracované/odmítnuté položky.

**Účinky:** Delegované PATCH/DELETE a DAO změny; doplňuje StringBuffer i paměťovou diagnostiku _addLog. Převzatý _domainFail může označit doménu jako failed v aktivním agregátoru; sám nedělá retry/rollback a mimo hlavní běh je podle přijatého kontraktu no-op.

**Chyby a meze:** Chybové status větve platí jen při skutečném DioException, nikoli automaticky pro libovolnou vrácenou response při jiném validateStatus. Chyby jiného typu než `DioException` v cyklech a DAO chyby v catch větvích se obecně nechytají. Předešlé síťové/lokální účinky nejsou společnou transakcí.

**Návaznosti:** SyncService.sync nově po běžném glucose pushi; testovací wrapper deleguje stejnou metodu. Sedm DAO rozhraní má samostatného autora, interní SQL/revision/owner/server logika zde není nově posuzovaná.

**Čas a životní cyklus:** Seznamy se načtou před oběma sekvenčními cykly. Volání bez argumentu používají deklarovaný default DAO limit=200; samotná deklarace nedokládá skutečné vynucení výsledné velikosti. Vlastní retry/timeout ani okamžitý POST po PATCH s DioException 404 tu není.

**Příklady / kontroly — NOT_EXECUTED:**

- `D77-SYNC-NR-02`: Výjimka načítání kteréhokoli ze dvou seznamů znamená log do předaného bufferu a návrat 0 před transportem.
- `D77-SYNC-NR-03`: Oba prázdné seznamy znamenají 0 bez transportu a bez závěrečného _domainFail.
- `D77-SYNC-NR-04`: PATCH future se dokončí bez výjimky; potvrditOdeslaniUpravy(r)=true přidá 1, false nic. To není samo počet HTTP 2xx nebo odeslaných požadavků.
- `D77-SYNC-NR-05`: DioException se statusem 404 při PATCH volá vratitNaZalozeni; tato metoda pak sama žádný nový POST neprovádí.
- `D77-SYNC-NR-06`: DioException se 409 při PATCH volá prijmoutSmazaniZeServeru bez přírůstku hotovo.
- `D77-SYNC-NR-07`: DioException se 403 nebo 422 při PATCH volá oznacitZmenuOdmitnutou. Jiné nebo chybějící status nastaví chyba=true.
- `D77-SYNC-NR-08`: DELETE dokončené bez výjimky přičte počet vrácený potvrditSmazani, který může být 0.
- `D77-SYNC-NR-09`: DioException 404 při DELETE také volá potvrditSmazani a přičte jeho výsledek; 403 pouze značí odmítnutí.
- `D77-SYNC-NR-10`: DELETE 409 nebo 422 patří do obecné chybové větve, na rozdíl od PATCH 409/422.
- `D77-SYNC-NR-11`: Při alespoň jedné obecné Dio chybě se na konci zavolá _domainFail před návratem `hotovo`. Jeho dříve přijatý kontrakt byl převzat přes přesně shodný region až po nezávislém čtení nových metod; tělo pomocníka se znovu neposuzovalo.
- `D77-SYNC-NR-12`: Jiná než Dio výjimka uvnitř transportních cyklů nebo chyba DAO v catch větvi nemá tento lokální catch; předchozí účinky se touto metodou nevracejí.

<a id="symbol-c2e97d37d4e7c70b"></a>

### `SyncService.pushRucniGlykemieZmenyForTest`

**ID:** `SYMBOL-c2e97d37d4e7c70b` · **Zdroj:** `mobile/lib/data/remote/sync_service.dart:2446–2447`. Revize 5. 11. 2026, **NOT_EXECUTED**.

Podpis či krátká definice ze zdroje; u delší metody je zde pouze hlavička:

```dart
  Future<int> pushRucniGlykemieZmenyForTest() =>
      _pushRucniGlykemieZmeny(StringBuffer());
```

**Návratový typ:** `Future<int>`.

**Vstupy:** Žádné vlastní parametry. Závislosti přebírá z existující instance.

**Účel:** Veřejný zdrojový vstup označený visibleForTesting ke stejné přenosové metodě.

**Postup a větve:** Vytvoří StringBuffer() a vrátí _pushRucniGlykemieZmeny s tímto bufferem.

**Výsledek:** Stejný `Future<int>`; buffer se jako návratový výsledek nevrací.

**Účinky:** Deleguje skutečné závislosti instance; sám nezavádí mock, síťový izolátor nebo nový testový výsledek.

**Chyby a meze:** Chyby delegované metody se mohou propagovat. Název ani anotace nejsou důkaz provedeného testu.

**Návaznosti:** Zde je doložená deklarace a delegace; testová těla nebo skutečný běh nebyly čteny ani prováděny.

**Čas a životní cyklus:** Nezakládá vlastní plánovač, účet, DAO nebo klienta; používá existující instanci `SyncService`.

**Příklady / kontroly — NOT_EXECUTED:**

- `D77-SYNC-NR-13`: Vytvoří nový StringBuffer a deleguje stejnou metodu; název ForTest není mock nebo záznam spuštěné testové sady.

