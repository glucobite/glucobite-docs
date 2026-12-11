# Vývojářská diagnostika: počty, synchronizace a surový export

[Reference](../README.md) · [Technický tok a dostupnost](../../technika/debug-pocty-sync-export.md) · [Běžná diagnostika](../../uzivatel/diagnostika.md)

Tato reference doplňuje první význam 24 již existujících identit z debug_page.dart. Pokrývá místní počty, spuštění synchronizace, surový export, pět UI callbacků a malé prezentační widgety. NFC/BLE akce, mazání dávek, dříve přijaté handshaky a velký obalový State/build zde nejsou nově přezkoumané. /debug je dostupné jen v debug sestavení a pod běžnými přihlašovacími/průvodcovými branami. Všechny příklady jsou **NOT_EXECUTED**.

- [`DebugPage`](#symbol-7c59e88b2071995e)
- [`DebugPage.new`](#symbol-95901161bb22ec13)
- [`DebugPage.createState`](#symbol-ef1ae7671e4ab88b)
- [`_DebugPageState._loadCounts`](#symbol-ed6e1f8878cacc57)
- [`_DebugPageState._loadCounts.@setState:1`](#symbol-a09feb69a24ed2d8)
- [`_DebugPageState._triggerSync`](#symbol-2c4a9e26a9900b6a)
- [`_DebugPageState._triggerSync.@setState:1`](#symbol-9a54db752b0e5f9e)
- [`_DebugPageState._triggerSync.@setState:2`](#symbol-b9eb7af95c58093f)
- [`_DebugPageState._triggerSync.@setState:3`](#symbol-44d7cf9487f52695)
- [`_DebugPageState._exportDebugLog`](#symbol-f5c5b38211fbf452)
- [`_DebugPageState.build.@onTap:1`](#symbol-7ef47142ba1e9233)
- [`_DebugPageState.build.@builder:1`](#symbol-bab1570db59c9e51)
- [`_DebugPageState.build.@builder:2`](#symbol-29e8e0c74888f2b2)
- [`_DebugPageState.build.@builder:2.@map:1`](#symbol-69ef8807d565d300)
- [`_DebugPageState.build.@onPressed:15`](#symbol-00d3dc2768755de5)
- [`_SectionHeader`](#symbol-13adf7f824f2873e)
- [`_SectionHeader.new`](#symbol-8287ddec294812b4)
- [`_SectionHeader.build`](#symbol-5982fbbd42b6d49e)
- [`_FlagTile`](#symbol-763621d4264cb6ab)
- [`_FlagTile.new`](#symbol-53cb3f8b23b0a0be)
- [`_FlagTile.build`](#symbol-fb8857a0cc9f4303)
- [`_CountTile`](#symbol-8669469a0c5e2854)
- [`_CountTile.new`](#symbol-fedf0b446fc5d797)
- [`_CountTile.build`](#symbol-923b2fba30428e8f)

<a id="symbol-7c59e88b2071995e"></a>
## `DebugPage`

**ID:** `SYMBOL-7c59e88b2071995e` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:33–38`.

**Signatura / parametry callbacku:** `class DebugPage extends StatefulWidget`.

**Účel:** Připojí stav vývojářské diagnostické stránky.

**Vstupy:** Volitelný key; StatefulWidget.

**Výsledek:** DebugPage se samostatným State.

**Postup:** Konfigurace obsahuje jen klíč a createState. Dostupnost řeší router a nastavení, nikoli konstrukce této třídy.

**Účinky:** Při připojení stavu mohou začít asynchronní načtení; samotný widget je pouze konfigurace.

**Chyby a meze:** Release route přesměruje mimo /debug; třída sama neověřuje kDebugMode ani přihlášení.

**Volající a souvislosti:** AppRouter /debug; sedm klepnutí na verzi pouze v debug režimu.

**Čas a souběh:** Přezkum této malé třídy neobnovuje význam celého _DebugPageState nebo velkého build.

**Příklad/kontrola (NOT_EXECUTED):** Syntetická navigace na /debug v release podle route vrátí /; samotná konstrukce DebugPage takový guard neprovádí.

<a id="symbol-95901161bb22ec13"></a>
## `DebugPage.new`

**ID:** `SYMBOL-95901161bb22ec13` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:34–34`.

**Signatura / parametry callbacku:** `const DebugPage({super.key})`.

**Účel:** Uloží klíč instance vývojářské stránky.

**Vstupy:** super.key, volitelný.

**Výsledek:** Const DebugPage.

**Postup:** Předá klíč předkovi bez dalších parametrů.

**Účinky:** Žádné I/O.

**Chyby a meze:** Nevytváří databázi, účet nebo diagnostický soubor.

**Volající a souvislosti:** Builder debug route.

**Čas a souběh:** Stav vzniká až přes createState při připojení.

**Příklad/kontrola (NOT_EXECUTED):** Konstrukce bez klíče neposkytuje žádný výsledek počtu; načítání je následná fáze.

<a id="symbol-ef1ae7671e4ab88b"></a>
## `DebugPage.createState`

**ID:** `SYMBOL-ef1ae7671e4ab88b` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:37–37`.

**Signatura / parametry callbacku:** `State<DebugPage> createState()`.

**Účel:** Vytvoří State pro jednu instanci stránky.

**Vstupy:** Žádné explicitní parametry.

**Výsledek:** `State<DebugPage>`, konkrétně _DebugPageState.

**Postup:** Vrátí nový _DebugPageState.

**Účinky:** Alokace lokálního stavu.

**Chyby a meze:** Není povolením přístupu do release ani provedeným načtením dat.

**Volající a souvislosti:** Flutter pro DebugPage.

**Čas a souběh:** Každá nová instance má vlastní počty, řetězce a busy stav.

**Příklad/kontrola (NOT_EXECUTED):** Dvě různé instance mohou držet různě staré počty; createState je nesdílí jako společný snapshot.

<a id="symbol-ed6e1f8878cacc57"></a>
## `_DebugPageState._loadCounts`

**ID:** `SYMBOL-ed6e1f8878cacc57` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:115–179`.

**Signatura / parametry callbacku:** `Future<void> _loadCounts()`.

**Účel:** Načte místní počty, příznaky a diagnostický souhrn synchronizace.

**Vstupy:** GetIt AppDatabase, UserSettingsService, SyncService; šest tabulek, secure nastavení, dead-letter count a RAM outcome.

**Výsledek:** `Future<void>`; při úspěchu/mounted zapíše stav a _loaded=true.

**Postup:** Postupně COUNT(*) meal_events, meals, meal_categories, sync_queue, glucose_readings, insulin_doses bez owner/stavových filtrů; přečte poslední chybu, přihlášení, biometrické příznaky a přítomnost credential páru. Připojí countDead, čas pokusu/uloženého syncu/partial a summary outcome. Neprázdnému uloženému account ID předvyplní prázdný controller; potom mounted setState.

**Účinky:** DB/nastavení čtení a změna UI/controlleru; čte přítomnost uloženého credential páru, jeho hodnoty nevypisuje touto kartou.

**Chyby a meze:** Bez vlastního catch, timeoutu a společné transakce. Chyba může ponechat _loaded=false a spinner. Controller se předvyplňuje před mounted guardem. Last FULL success je textově zavádějící: getLastSyncTimestamp je v aktuální službě lastCompleted, skutečný full má jiný klíč.

**Volající a souvislosti:** initState bez await, finally v _triggerSync a obnovení po úspěšné větvi _deletePenDoses; algoritmus fyzického mazání není tímto okruhem přezkoumán.

**Čas a souběh:** Postupné awaits zachycují různé okamžiky. Časy používají ISO bez dodatečné lokalizace; staré snapshoty se samy pravidelně neobnovují.

**Příklad/kontrola (NOT_EXECUTED):** Syntetický částečný dokončený sync v 10:00 se skutečným úplným úspěchem v 09:00 může v tomto souhrnu zobrazit Last FULL success: 10:00. Jde o rozbor setter/getter vazby, nikoli spuštěný incident.

<a id="symbol-a09feb69a24ed2d8"></a>
## `_DebugPageState._loadCounts.@setState:1`

**ID:** `SYMBOL-a09feb69a24ed2d8` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:163–177`.

**Signatura / parametry callbacku:** `() { … } — setState callback`.

**Účel:** Přenese dokončené výsledky čtení do UI.

**Vstupy:** Výsledky šesti count dotazů, deadCount, nastavení, outcome text a credentials z vnější funkce.

**Výsledek:** void callback setState.

**Postup:** Přečte první COUNT řádek každého výsledku, nastaví všechny příslušné počty a řetězce/příznaky; _hasCredentials je credentials!=null; nakonec _loaded=true.

**Účinky:** Mění lokální State a zpřístupní obsah stránky.

**Chyby a meze:** Nevymýšlí nulu při chybě čtení; čtení řádku/typu může vyhodit. Vnější mounted guard platí až pro tento callback.

**Volající a souvislosti:** _loadCounts po všech awaits.

**Čas a souběh:** Jeden synchronní UI zápis nečiní předchozí vícečtecí sběr konzistentní DB transakcí.

**Příklad/kontrola (NOT_EXECUTED):** Předané skutečné count=0 se zobrazí jako 0 po načtení; selhání některého předchozího await se tímto callbackem za nulu nezamění.

**Doslovný zdrojový výřez role:**

```dart
      setState(() {
        _mealEventsCount = mealEvents.first.read<int>('c');
        _mealsCount = meals.first.read<int>('c');
        _categoriesCount = categories.first.read<int>('c');
        _syncQueueCount = syncQueue.first.read<int>('c');
        _deadCount = deadCount;
        _glucoseCount = glucose.first.read<int>('c');
        _insulinCount = insulin.first.read<int>('c');
        _lastSyncError = lastError;
        _syncOutcomeInfo = outcomeBuf.toString();
        _wasLoggedIn = wasLoggedIn;
        _biometricEnabled = biometricEnabled;
        _hasCredentials = credentials != null;
        _loaded = true;
      });
```

<a id="symbol-2c4a9e26a9900b6a"></a>
## `_DebugPageState._triggerSync`

**ID:** `SYMBOL-2c4a9e26a9900b6a` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:181–200`.

**Signatura / parametry callbacku:** `Future<void> _triggerSync()`.

**Účel:** Vyvolá sdílenou synchronizaci a potom znovu načte místní diagnostiku.

**Vstupy:** GetIt SyncService, aktuální State a _loadCounts.

**Výsledek:** `Future<void>`; text Pushed/Pulled s volitelným error/details.

**Postup:** Nastaví busy, await sync(), při mounted uloží výsledný text. V finally při mounted busy zruší a await _loadCounts.

**Účinky:** Delegovaný sync může provádět síť/DB; vlastní metoda mění UI a spouští čtení.

**Chyby a meze:** Nemá vlastní catch ani vnitřní zákaz souběžného zavolání. Neinterpretuje přímo skipped/fullSuccess/partial. Výjimka refresh v finally může překrýt původní selhání.

**Volající a souvislosti:** Tlačítko „Synchronizovat“ (l10n.debugSyncNow), vypnuté při _isSyncing.

**Čas a souběh:** Mounted guard nehlídá generaci účtu. Stránka deleguje bezpečnost a transakce samotné SyncService, zde se neobnovuje celý její přezkum.

**Příklad/kontrola (NOT_EXECUTED):** Skutečný SyncResult.skipped() při již běžící synchronizaci vrací pushed=0, pulled=0 a details="Another sync in progress". Stránka vypíše oba počty i tento detail; samotná nula nepotvrzuje úplný úspěch.

<a id="symbol-9a54db752b0e5f9e"></a>
## `_DebugPageState._triggerSync.@setState:1`

**ID:** `SYMBOL-9a54db752b0e5f9e` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:182–182`.

**Signatura / parametry callbacku:** `() => _isSyncing = true`.

**Účel:** Označí zahájení operace synchronizace.

**Vstupy:** Žádné parametry; _isSyncing.

**Výsledek:** Výsledek přiřazení, použitý v setState callbacku.

**Postup:** Nastaví _isSyncing=true.

**Účinky:** UI přepne tlačítko na průběh a vypne jeho handler.

**Chyby a meze:** Sama neověří existenci služby, připojení nebo účtu.

**Volající a souvislosti:** Úvod _triggerSync.

**Čas a souběh:** Před vlastním try/await; žádný samostatný mutex.

**Příklad/kontrola (NOT_EXECUTED):** Po kliknutí se může ukázat indikátor i před prvním síťovým požadavkem; není to potvrzení přenosu.

**Doslovný zdrojový výřez role:**

```dart
    setState(() => _isSyncing = true);
```

<a id="symbol-b9eb7af95c58093f"></a>
## `_DebugPageState._triggerSync.@setState:2`

**ID:** `SYMBOL-b9eb7af95c58093f` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:187–192`.

**Signatura / parametry callbacku:** `() { … } — setState callback`.

**Účel:** Sestaví viditelný text návratu SyncResult.

**Vstupy:** result.pushed,pulled,error,details.

**Výsledek:** void callback.

**Postup:** Text začíná Pushed a Pulled, přidá Error při nenulovém error a neprázdný details na další řádek.

**Účinky:** Mění _lastSyncResult.

**Chyby a meze:** Nedoplňuje explicitní verdict pro skipped/fullSuccess/partial; error řetězec je převzatý obsah.

**Volající a souvislosti:** Mounted úspěšný návrat await v _triggerSync.

**Čas a souběh:** Zachycuje návrat jednoho volání, ne nový dotaz na aktuální server.

**Příklad/kontrola (NOT_EXECUTED):** Pro pushed=2, pulled=3, error=null a prázdné details vznikne pouze Pushed: 2, Pulled: 3 bez zvláštního potvrzení všech domén.

**Doslovný zdrojový výřez role:**

```dart
        setState(() {
          _lastSyncResult =
              'Pushed: ${result.pushed}, Pulled: ${result.pulled}'
              '${result.error != null ? '\nError: ${result.error}' : ''}'
              '${result.details.isNotEmpty ? '\n${result.details}' : ''}';
        });
```

<a id="symbol-44d7cf9487f52695"></a>
## `_DebugPageState._triggerSync.@setState:3`

**ID:** `SYMBOL-44d7cf9487f52695` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:196–196`.

**Signatura / parametry callbacku:** `() => _isSyncing = false`.

**Účel:** Ukončí zobrazený busy stav po návratu nebo výjimce.

**Vstupy:** _isSyncing a vnější mounted guard.

**Výsledek:** Výsledek přiřazení v setState.

**Postup:** Nastaví _isSyncing=false.

**Účinky:** Zpřístupní tlačítko.

**Chyby a meze:** Následující _loadCounts může ještě běžet nebo selhat; vypnutý busy není potvrzení úspěšného refresh.

**Volající a souvislosti:** Finally _triggerSync.

**Čas a souběh:** Busy se ruší před await obnovy počtů.

**Příklad/kontrola (NOT_EXECUTED):** Tlačítko se může vrátit do klidového vzhledu před dokončením šesti následných count dotazů.

**Doslovný zdrojový výřez role:**

```dart
        setState(() => _isSyncing = false);
```

<a id="symbol-f5c5b38211fbf452"></a>
## `_DebugPageState._exportDebugLog`

**ID:** `SYMBOL-f5c5b38211fbf452` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:986–1104`.

**Signatura / parametry callbacku:** `Future<void> _exportDebugLog(BuildContext context)`.

**Účel:** Připraví surový ladicí souhrn a požádá platformu o jeho sdílení.

**Vstupy:** BuildContext, aktuální cached State a logy sdílených služeb; utility MethodChannel com.glucobite/util.

**Výsledek:** `Future<void>`; dočasný textový soubor a volání shareFile.

**Postup:** Sestaví UTC čas/verzi/režim, NFC výsledek, syncLog/výsledek/chybu, BLE Libre3/L2+ stav a logy včetně identifikačních položek, LLU stav/poslední hodnotu/logy a šest cached počtů. V temp adresáři zapíše `glucobite_debug_<UTC timestamp>.txt` a zavolá platformní shareFile s cestou.

**Účinky:** Zápis do dočasného úložiště a systémový dialog sdílení při skutečném použití aplikace. Tento dokumentační běh je nevyvolal.

**Chyby a meze:** Zde se nevolá společné maskování DiagnosticsService ani nové _loadCounts. Není busy guard, úklid souboru nebo potvrzení příjemce. Chyba v try zobrazí Export failed jen při context.mounted; soubor může po chybě zůstat.

**Volající a souvislosti:** Export debug log v /debug; Android util shareFile vytváří FileProvider cache URI a ACTION_SEND chooser.

**Čas a souběh:** Název pro běžný ISO rok zkracuje UTC na minuty (substring0..15 po odstranění dvojteček); paralelní volání ve stejné minutě nemají vlastní unikátní suffix/zámek. Údaje jsou různě staré stavy, ne atomický snapshot.

**Příklad/kontrola (NOT_EXECUTED):** Syntetický prázdný syncLog vloží oddíl(empty); chybějící driver vypíše nenastavený stav. Otevření chooseru nepotvrzuje odeslání a souhrn je nutné považovat za potenciálně citlivý, bez opisování skutečných identifikátorů do příručky.

<a id="symbol-7ef47142ba1e9233"></a>
## `_DebugPageState.build.@onTap:1`

**ID:** `SYMBOL-7ef47142ba1e9233` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:1143–1143`.

**Signatura / parametry callbacku:** `() => context.push('/diagnostics')`.

**Účel:** Otevře běžnou podporovanou diagnostickou obrazovku.

**Vstupy:** Aktuální BuildContext.

**Výsledek:** Future navigace z context.push, ponechané handlerem.

**Postup:** Push na /diagnostics.

**Účinky:** Změna navigace; bez automatického exportu.

**Chyby a meze:** Samotné klepnutí neposílá logy ani nepotvrzuje jejich maskování. Cílová obrazovka má vlastní již přijatý kontrakt.

**Volající a souvislosti:** Diagnostika / Export logů nahoře v debug stránce.

**Čas a souběh:** Návrat do debug stránky sám nenačítá nové počty.

**Příklad/kontrola (NOT_EXECUTED):** Syntetické klepnutí otevře /diagnostics; tlačítko Export debug log níže stále patří jiné surové cestě.

**Doslovný zdrojový výřez role:**

```dart
                  onTap: () => context.push('/diagnostics'),
```

<a id="symbol-bab1570db59c9e51"></a>
## `_DebugPageState.build.@builder:1`

**ID:** `SYMBOL-bab1570db59c9e51` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:1231–1241`.

**Signatura / parametry callbacku:** `(context, snapshot) { … } — StreamBuilder<DateTime?> builder`.

**Účel:** Zobrazí čas doručený streamem synchronizace.

**Vstupy:** BuildContext a `AsyncSnapshot<DateTime?>`.

**Výsledek:** ListTile s ISO časem nebo lokalizovaným textem „Zatím nesynchronizováno“ (l10n.lastSyncNever).

**Postup:** Čte pouze snapshot.data; není-li null použije toIso8601String, jinak lastSyncNever.

**Účinky:** Jen vykreslení.

**Chyby a meze:** Ignoruje snapshot.error/connectionState a nemá initialData. Broadcast stream nereplikuje staré emise, takže text „Zatím nesynchronizováno“ nemusí znamenat absenci uloženého minulého syncu.

**Volající a souvislosti:** StreamBuilder nad SyncService.lastSyncStream.

**Čas a souběh:** Aktuální stream publikuje dokončené cykly včetně částečných; zdrojový starý komentář full-success není rozhodující.

**Příklad/kontrola (NOT_EXECUTED):** Po otevření nového odběru bez další emise může snapshot.data zůstat null i při existujícím uloženém čase.

**Doslovný zdrojový výřez role:**

```dart
                  builder: (context, snapshot) {
                    final lastSync = snapshot.data;
                    return ListTile(
                      title: Text(l10n.debugLastSync),
                      subtitle: Text(
                        lastSync != null
                            ? lastSync.toIso8601String()
                            : l10n.lastSyncNever,
                      ),
                    );
                  },
```

<a id="symbol-29e8e0c74888f2b2"></a>
## `_DebugPageState.build.@builder:2`

**ID:** `SYMBOL-29e8e0c74888f2b2` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:1965–1983`.

**Signatura / parametry callbacku:** `(context) { … } — Builder callback`.

**Účel:** Vykreslí aktuální obsah RAM synchronizačního logu.

**Vstupy:** BuildContext a GetIt SyncService.syncLog.

**Výsledek:** Prázdná vysvětlující Text nebo Column řádků.

**Postup:** Přečte log při build; při isEmpty vrátí No sync log entries yet, jinak mapuje každý entry na Padding/Text.

**Účinky:** Alokace widgetů, bez vlastního exportu.

**Chyby a meze:** Není stream ani důkaz, že synchronizace nikdy neběžela; log je dostupný RAM obsah. V tomto wrapperu není sanitizace.

**Volající a souvislosti:** Builder v oddílu Sync Log.

**Čas a souběh:** Nové položky se projeví až při dalším příslušném build; není zde zvláštní periodická obnova.

**Příklad/kontrola (NOT_EXECUTED):** Prázdný syntetický list vede na vysvětlení; následné přidání bez rebuild není touto funkcí automaticky pozorováno.

**Doslovný zdrojový výřez role:**

```dart
                        builder: (context) {
                          final log = getIt<SyncService>().syncLog;
                          if (log.isEmpty) {
                            return const Text(
                              'No sync log entries yet.',
                              style: TextStyle(fontFamily: 'monospace', fontSize: 11),
                            );
                          }
                          return Column(
                            crossAxisAlignment: CrossAxisAlignment.start,
                            children: log.map((entry) => Padding(
                              padding: const EdgeInsets.only(bottom: 2),
                              child: Text(
                                entry,
                                style: const TextStyle(fontFamily: 'monospace', fontSize: 11),
                              ),
                            ),).toList(),
                          );
                        },
```

<a id="symbol-69ef8807d565d300"></a>
## `_DebugPageState.build.@builder:2.@map:1`

**ID:** `SYMBOL-69ef8807d565d300` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:1975–1981`.

**Signatura / parametry callbacku:** `(entry) => Padding(…)`.

**Účel:** Převede jeden RAM log entry na viditelný řádek.

**Vstupy:** entry z vnějšího log.map.

**Výsledek:** Padding s Text(entry).

**Postup:** Odsazení dole 2 a monospace písmo o velikosti 11, text beze změny.

**Účinky:** Pouze vykreslení.

**Chyby a meze:** Řádek nefiltruje soukromé vzory a nezkracuje text; upstream obsah se musí posoudit samostatně.

**Volající a souvislosti:** Map v Sync Log builderu.

**Čas a souběh:** Zachovává pořadí vnějšího seznamu v daném build.

**Příklad/kontrola (NOT_EXECUTED):** Syntetický řetězec Stav A se zobrazí doslova, nikoli jako hash nebo maskovaný identifikátor.

**Doslovný zdrojový výřez role:**

```dart
                            children: log.map((entry) => Padding(
                              padding: const EdgeInsets.only(bottom: 2),
                              child: Text(
                                entry,
                                style: const TextStyle(fontFamily: 'monospace', fontSize: 11),
                              ),
                            ),).toList(),
```

<a id="symbol-00d3dc2768755de5"></a>
## `_DebugPageState.build.@onPressed:15`

**ID:** `SYMBOL-00d3dc2768755de5` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:1998–1998`.

**Signatura / parametry callbacku:** `() => _exportDebugLog(context)`.

**Účel:** Spustí přípravu surového debug souboru.

**Vstupy:** BuildContext zachycený z build.

**Výsledek:** `Future<void>` z _exportDebugLog, callback jej vrací Flutteru.

**Postup:** Zavolá _exportDebugLog(context).

**Účinky:** V aplikaci může následovat zápis/sdílení.

**Chyby a meze:** Tlačítko zde nemá vlastní _exporting gate ani potvrzení soukromí.

**Volající a souvislosti:** OutlinedButton Export debug log.

**Čas a souběh:** Vícenásobná rychlá klepnutí nejsou touto vložkou deduplikovaná.

**Příklad/kontrola (NOT_EXECUTED):** Dvě klepnutí mohou vytvořit dvě paralelní operace; žádné z nich nebylo v dokumentaci provedeno.

**Doslovný zdrojový výřez role:**

```dart
                    onPressed: () => _exportDebugLog(context),
```

<a id="symbol-13adf7f824f2873e"></a>
## `_SectionHeader`

**ID:** `SYMBOL-13adf7f824f2873e` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2020–2037`.

**Signatura / parametry callbacku:** `class _SectionHeader extends StatelessWidget`.

**Účel:** Nese text záhlaví diagnostického oddílu.

**Vstupy:** title:String, povinný; StatelessWidget.

**Výsledek:** Malý prezentační widget.

**Postup:** Pole title uloží konstruktor, build jej obalí Padding a stylem tématu.

**Účinky:** Žádné I/O nebo akce.

**Chyby a meze:** Text neurčuje dostupnost dat a není tlačítko.

**Volající a souvislosti:** Sekce konfigurace, synchronizace, logů a místní databáze v DebugPage.

**Čas a souběh:** Bez stavu/cache; vzhled vychází z aktuálního Theme.

**Příklad/kontrola (NOT_EXECUTED):** Pro syntetické title Místní počty vznikne pouze popisek oddílu, žádné načtení DB.

<a id="symbol-8287ddec294812b4"></a>
## `_SectionHeader.new`

**ID:** `SYMBOL-8287ddec294812b4` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2021–2021`.

**Signatura / parametry callbacku:** `const _SectionHeader({required this.title})`.

**Účel:** Uloží povinný nadpis oddílu.

**Vstupy:** required this.title:String.

**Výsledek:** Const _SectionHeader.

**Postup:** Přímý field formal bez transformace.

**Účinky:** Pouze vznik objektu.

**Chyby a meze:** Prázdný string neodmítá.

**Volající a souvislosti:** Rodičovské UI sekce.

**Čas a souběh:** Žádné asynchronní kroky.

**Příklad/kontrola (NOT_EXECUTED):** Prázdný syntetický nadpis zůstane prázdný; konstruktor jej nenahrazuje nevíme.

<a id="symbol-5982fbbd42b6d49e"></a>
## `_SectionHeader.build`

**ID:** `SYMBOL-5982fbbd42b6d49e` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2026–2036`.

**Signatura / parametry callbacku:** `Widget build(BuildContext context)`.

**Účel:** Vykreslí nadpis s odsazením a barvou tématu.

**Vstupy:** BuildContext a title.

**Výsledek:** Padding/Text.

**Postup:** Odsazení 16/24/16/8, textTheme.titleSmall?.copyWith primary barva.

**Účinky:** Jen UI.

**Chyby a meze:** Nullable styl může zůstat null; neinterpretuje počty ani stav služby.

**Volající a souvislosti:** Flutter build _SectionHeader.

**Čas a souběh:** Při novém tématu se přestaví běžným UI mechanismem.

**Příklad/kontrola (NOT_EXECUTED):** Syntetický nadpis Konfigurace se vykreslí ve stylu tématu; nezmění žádný konfigurační příznak.

<a id="symbol-763621d4264cb6ab"></a>
## `_FlagTile`

**ID:** `SYMBOL-763621d4264cb6ab` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2039–2056`.

**Signatura / parametry callbacku:** `class _FlagTile extends StatelessWidget`.

**Účel:** Nese popisek a bool pro zobrazení konfiguračního stavu.

**Vstupy:** label:String,value:bool, obě povinné.

**Výsledek:** Stateless _FlagTile.

**Postup:** Final label a value předá konstruktor; build ukáže příslušnou ikonu.

**Účinky:** Žádné I/O.

**Chyby a meze:** Není přepínač a nevynucuje bezpečné nastavení jen barvou.

**Volající a souvislosti:** MOCK/SEED flags a biometrické příznaky v DebugPage.

**Čas a souběh:** Bez načítání vlastní hodnoty; může nést starý snapshot rodiče.

**Příklad/kontrola (NOT_EXECUTED):** Syntetické value=false znamená ikonu zrušení; klepnutí ji samo nezmění na true.

<a id="symbol-53cb3f8b23b0a0be"></a>
## `_FlagTile.new`

**ID:** `SYMBOL-53cb3f8b23b0a0be` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2040–2040`.

**Signatura / parametry callbacku:** `const _FlagTile({required this.label, required this.value})`.

**Účel:** Uloží popisek a bool hodnotu.

**Vstupy:** required this.label a required this.value.

**Výsledek:** Const _FlagTile.

**Postup:** Přímé přiřazení bez načtení nastavení.

**Účinky:** Pouze vytvoření widgetu.

**Chyby a meze:** Nevytváří default pro chybějící povinný argument.

**Volající a souvislosti:** Parent UI konfigurace/biometrie.

**Čas a souběh:** Předaný bool je hodnota rodiče v daném build.

**Příklad/kontrola (NOT_EXECUTED):** Předané true se uloží jako true, i když žádná služba nebyla touto konstrukcí dotázána.

<a id="symbol-fb8857a0cc9f4303"></a>
## `_FlagTile.build`

**ID:** `SYMBOL-fb8857a0cc9f4303` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2046–2055`.

**Signatura / parametry callbacku:** `Widget build(BuildContext context)`.

**Účel:** Zobrazí konfigurační bool jako ikonu.

**Vstupy:** BuildContext,label,value.

**Výsledek:** Dense ListTile s monospace popiskem.

**Postup:** True: check_circle a zelená; false: cancel_outlined a šedá.

**Účinky:** Pouze vykreslení.

**Chyby a meze:** Nemá onTap/onChanged, neověřuje reálnou funkčnost služby ani oprávnění.

**Volající a souvislosti:** Flutter build _FlagTile.

**Čas a souběh:** Zobrazení se mění s novou hodnotou od rodiče.

**Příklad/kontrola (NOT_EXECUTED):** True u has_credentials zde znamená přítomnost načteného páru, nikoli úspěšné přihlášení nebo funkční biometrii.

<a id="symbol-8669469a0c5e2854"></a>
## `_CountTile`

**ID:** `SYMBOL-8669469a0c5e2854` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2058–2075`.

**Signatura / parametry callbacku:** `class _CountTile extends StatelessWidget`.

**Účel:** Nese popisek a místní celočíselný počet.

**Vstupy:** label:String,count:int, obě povinné.

**Výsledek:** Stateless _CountTile.

**Postup:** Uloží hodnoty a build zobrazí count jako text.

**Účinky:** Bez I/O.

**Chyby a meze:** Nevaliduje nezápornost, neformátuje tisíce a nezná stav načítání.

**Volající a souvislosti:** Šest tabulkových počtů v DebugPage.

**Čas a souběh:** Čerstvost určuje _loadCounts rodiče, nikoli tento widget.

**Příklad/kontrola (NOT_EXECUTED):** Předané count=0 je skutečně vykreslená nula; widget sám nerozezná chybějící data, která rodič reprezentoval jinak.

<a id="symbol-fedf0b446fc5d797"></a>
## `_CountTile.new`

**ID:** `SYMBOL-fedf0b446fc5d797` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2059–2059`.

**Signatura / parametry callbacku:** `const _CountTile({required this.label, required this.count})`.

**Účel:** Uloží popisek a int hodnotu bez převodu.

**Vstupy:** required this.label a required this.count.

**Výsledek:** Const _CountTile.

**Postup:** Přímá final pole, žádný query ani default.

**Účinky:** Jen vytvoření objektu.

**Chyby a meze:** Záporný int přijme beze změny, nejde o vestavěnou count validaci.

**Volající a souvislosti:** Rodičovská místní DB sekce.

**Čas a souběh:** Synchronní konstrukce.

**Příklad/kontrola (NOT_EXECUTED):** Syntetický count=-1 se nepromění na 0; běžný COUNT dotaz ale takový stav neočekává.

<a id="symbol-923b2fba30428e8f"></a>
## `_CountTile.build`

**ID:** `SYMBOL-923b2fba30428e8f` · **Zdroj:** `mobile/lib/presentation/pages/debug/debug_page.dart:2065–2074`.

**Signatura / parametry callbacku:** `Widget build(BuildContext context)`.

**Účel:** Vykreslí počet dodaný rodičem.

**Vstupy:** BuildContext,label,count.

**Výsledek:** Dense ListTile s číselným textem.

**Postup:** Title je monospace label, trailing Text interpoluje count a použije textTheme.titleSmall.

**Účinky:** Pouze UI.

**Chyby a meze:** Bez zaokrouhlení, měrné jednotky, doplňování chyb nebo akce po klepnutí.

**Volající a souvislosti:** Flutter build _CountTile.

**Čas a souběh:** Nesleduje tabulku reaktivně; mění se až s rebuild a novým vstupem.

**Příklad/kontrola (NOT_EXECUTED):** Syntetické count=12 zobrazí 12; samo nevypovídá, kolik záznamů čeká na odeslání nebo patří aktuálnímu účtu.

