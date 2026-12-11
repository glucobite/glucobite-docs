# Health Connect: synchronizace dneška a historie na popředí

Reference 23 významových karet synchronizačního průchodu včetně sdíleného typu HcReadGroup v datovém modelu. Aktuální přesun typu a přenos readFailed jsou doloženy statickým čtením. [Technické souvislosti](../../technika/health-connect-popredi.md). Žádná aplikace, plugin, úložiště ani síť se tímto přezkumem nevykonávaly.

Stabilní ID jsou zachována i u přesunutého HcReadGroup. Původní inventurní signatury, řádky a syntax spany zůstávají v historické interní evidenci; zde uvedené deklarace a vlastněné zdrojové odkazy rozlišují současný model a synchronizační obálky.

<a id="symbol-0fc8a906b2c33366"></a>
## hcDayHasAnyMeasurement

`SYMBOL-0fc8a906b2c33366` · `function` · zdrojové řádky 22–36 · skutečná deklarace ř. 26 (HEAD `87bf6015`; tělo shodné s vydaným APK)

```dart
bool hcDayHasAnyMeasurement(HealthConnectData d)
```

**Účel:** Rozhodne, zda má den aspoň jeden přenosný měřený údaj. Ve starším APK 1.41.0+55 slouží jen doplňování historie; v současném kódu repozitáře (N19, [v původní evidenci run5 nevydáno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026) je brána i pro dnešek.

**Vstupy:** Nenull HealthConnectData d; nečte připojenou sadu readFailed.

**Výstup:** bool true při nenull steps, restingHeartRate, avgHeartRate, avgSpo2, calories, kterémkoli ze čtyř spánkových polí nebo neprázdné hrTimeline.

**Postup:** Krátce vyhodnocuje OR těchto deseti podmínek. Nula v libovolném číselném poli splní nenull kontrolu. date, dataSources a tři Garmin-only hodnoty se nepočítají.

**Účinky:** Čisté čtení modelu bez IO či mutace.

**Chyby a meze:** Přítomnost údaje nepotvrzuje jeho správnost, úplnost, kladnost, oprávnění ani datum. Garmin-only model nebo pouhé jméno zdroje je pro tento účel prázdný. Odlišný getter HealthConnectData.hasAnyData má užší seznam polí a není touto funkcí.

**Skutečné vazby:** _doplnDny brání uploadu prázdné historie. Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře ji volá i _run a prázdný dnešek neodešle; starší APK 1.41.0+55 ji v _run nepoužívá a může poslat nenull model se všemi měřeními null. Stejný seznam polí jako samostatnou kopii má [`HealthConnectService.denMaNejakouHodnotu`](health-connect-sluzba.md#symbol-dc4563b1a753843a). Neprázdná hrTimeline stačí, přestože denní POST řadu nepřenáší.

**Čas a souběh:** Nečte hodiny ani hranice dne, funguje synchronně nad aktuálním objektem. Oddělené hcReadFailures rozhoduje, zda se drží marker.

<a id="symbol-8bbfeb2d44a4dc71"></a>
## HcReadGroup

`SYMBOL-8bbfeb2d44a4dc71` · `enum` · současný zdroj `mobile/lib/data/models/health_connect_data.dart:35`; foreground modul jej re-exportuje na řádcích 10–11

```dart
enum HcReadGroup
```

**Účel:** Pojmenovává šest samostatně sledovaných skupin selhání HC čtení.

**Vstupy:** Uzavřená enum sada steps, sleep, heartRate, restingHeartRate, spo2 a calories.

**Výstup:** Konkrétní enum hodnoty pro pole HealthConnectData.readFailed. Jde o sdílený modelový typ, dostupný také přes re-export foreground modulu.

**Postup:** Jde o klasifikaci, ne o čtečku. Sleep zahrnuje čtyři pluginové typy; heartRate a restingHeartRate se sledují odděleně. HealthConnectService._readGroup při zachycené chybě přidá příslušnou hodnotu.

**Účinky:** Samotná enum nic neukládá; text name používá diagnostický callback.

**Chyby a meze:** Prázdná sada nezaručuje úspěšné čtení: metadata mohou chybět nebo se ztratit při JSON obnově. Není to enum oprávnění a neříká, kolik údajů bylo získáno.

**Skutečné vazby:** HealthConnectService._fetchDayUnguarded/_readGroup/parseData, hcWithReadFailures, hcReadFailures a _doplnDny. Počet všech hodnot slouží čtecí službě pro rozlišení selhání všech skupin.

**Čas a souběh:** Žádný vlastní čas, účet nebo životnost. Selhané skupiny jsou hodnotou pole konkrétního denního modelu; typ sám neurčuje úspěch čtení ani ukládání.

<a id="symbol-856b4049a7b439c7"></a>
## hcReadFailures

`SYMBOL-856b4049a7b439c7` · `function` · zdrojové řádky 42–44 · skutečná deklarace ř. 44

```dart
Set<HcReadGroup> hcReadFailures(HealthConnectData d)
```

**Účel:** Přečte pole readFailed denního modelu.

**Vstupy:** HealthConnectData d s nenull Set\<HcReadGroup> readFailed; bez IO a bez samostatné tabulky podle identity objektu.

**Výstup:** Přímo množina d.readFailed, nikoli její nová kopie. Konstruktor bez výslovné sady používá konstantní prázdnou množinu.

**Postup:** Vrátí d.readFailed; neodvozuje chyby z hodnot metrik či oprávnění a nepřistupuje k IO.

**Účinky:** Čisté čtení pole bez změny modelu nebo množiny. Zda vrácenou sadu lze měnit, záleží na způsobu sestavení modelu; tento helper ji neobaluje.

**Chyby a meze:** Prázdný výsledek znamená i nepřítomnost metadata, nikoli důkaz kompletního čtení. HealthConnectData.toJson/fromJson metadata neuchovávají, proto cache obnova připojenou chybu ztrácí.

**Skutečné vazby:** _doplnDny rozhoduje společně s hcDayHasAnyMeasurement o markeru a společném počítadle. Data připojuje HealthConnectService.parseData přes hcWithReadFailures.

**Čas a souběh:** Čte právě předaný model; datum ani účet nepoužívá jako klíč. JSON obnova vrátí readFailed s výchozí prázdnou hodnotou, která nepotvrzuje úspěšné nové čtení.

<a id="symbol-bb20a32f375c8dfb"></a>
## hcWithReadFailures

`SYMBOL-bb20a32f375c8dfb` · `function` · zdrojové řádky 46–52 · skutečná deklarace ř. 48

```dart
HealthConnectData hcWithReadFailures(
  HealthConnectData d,
  Set<HcReadGroup> failed,
)
```

**Účel:** Vrátí kopii denního modelu s nahrazenou sadou selhaných skupin.

**Vstupy:** HealthConnectData d a Set\<HcReadGroup> failed.

**Výstup:** Nový HealthConnectData z d.withReadFailed(failed), také při prázdné sadě. Původní d se nemění a caller musí použít návratovou hodnotu.

**Postup:** Deleguje withReadFailed. Nový model dostane const prázdnou množinu nebo Set\<HcReadGroup>.unmodifiable(failed), která nahradí dosavadní readFailed; nejde o sjednocení sad.

**Účinky:** Alokuje nový model a případně neměnnou kopii failed. Ostatní hodnoty zachová; seznamy dataSources a hrTimeline zůstávají stejnými referencemi, takže nejde o hlubokou kopii.

**Chyby a meze:** Nemění hodnoty modelu na null a sama nezaručuje konzistenci metrik s chybami; toto dělá produkční parser čtecí služby. Metadata se neposílají na server ani do JSON/cache.

**Skutečné vazby:** HealthConnectService.parseData vrací hcWithReadFailures(result,readFailed). hcReadFailures a foreground backfill metadata následně čtou.

**Čas a souběh:** Bez epochy účtu, TTL nebo data jako klíče. Metadata patří novému modelu v paměti; nejsou perzistentně sdílená mezi isolaty. Přímý konstruktor má jinou mez: výslovně předanou readFailed sadu neobaluje.

<a id="symbol-c3afc1dc13f87830"></a>
## HcSyncOutcome

`SYMBOL-c3afc1dc13f87830` · `enum` · zdrojové řádky 54–70 · skutečná deklarace ř. 68

```dart
enum HcSyncOutcome
```

**Účel:** Vyjadřuje výsledek jednoho veřejného pokusu foreground synchronizace, který slouží hlavně diagnostice.

**Vstupy:** Pět hodnot synced, throttled, alreadyRunning, noData a uploadFailed.

**Výstup:** HcSyncOutcome vracený maybeSync; sám se nepromítá do uživatelského dialogu.

**Postup:** alreadyRunning označuje obsazenou instanci; throttled dnešní časovou brzdu; noData vrací null fetch, nedostupné preferences nebo zachycená výjimka; uploadFailed explicitní false uploadu dneška; synced znamená dokončený řídicí tok po úspěšném dnešním uploadu. V současném kódu repozitáře (N19) vrací _run noData také pro dnešek bez jediného údaje; nic se neodešle a brzda se neposune.

**Účinky:** Pouhá klasifikace bez změny preferences. Skutečné zápisy a odeslání provádějí metody třídy.

**Chyby a meze:** synced negarantuje úspěch všech HR dávek nebo celé historie, protože false HR se ignoruje a backfill může normálně předčasně skončit. noData může následovat i po již provedeném dnešním uploadu, když později nastane výjimka.

**Skutečné vazby:** maybeSync a _run. Dashboard volá onForeground bez čekání na tento návrat, neukazuje tyto enum hodnoty uživateli.

**Čas a souběh:** Jedna návratová hodnota pro jeden pokus; nenese čas, účet, počet uložených bodů ani serverovou potvrzenku jednotlivých záznamů.

<a id="symbol-a22421fce8337651"></a>
## HealthConnectForegroundSync

`SYMBOL-a22421fce8337651` · `class` · zdrojové řádky 72–546 · skutečná deklarace ř. 142

```dart
class HealthConnectForegroundSync
```

**Účel:** Řídí pokus o odeslání dneška a omezené doplnění historie při spuštění či návratu dashboardu do popředí.

**Vstupy:** Tři injektované asynchronní funkce fetchDay/uploadDaily/uploadHr, hodiny a kadence z konstruktoru.

**Výstup:** Životní cyklus onForeground/onBackground, diagnostický isPolling a maybeSync vracející HcSyncOutcome.

**Postup:** V rámci instance nepustí druhý maybeSync. Nejdříve kontroluje dnešní brzdu a pošle souhrn, pak stránkovanou řadu tepu a případně historické dny s vlastním markerem a počítadlem neúplných pokusů. V současném kódu repozitáře (N19, [v původní evidenci run5 nevydáno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026) se dnešek posílá jen s aspoň jedním údajem; prázdný dnešek ukončí běh bez razítka, řady tepu i historie.

**Účinky:** Časovač, debug zprávy, čtení/zápis čtyř HC preference klíčů a volání injektovaných funkcí. V produkci ty funkce čtou HC a odesílají přes autentizované Dio.

**Chyby a meze:** Třída sama neověřuje platformu, foreground stav, oprávnění ani účet. onBackground ruší pouze timer; běžící Future pokračuje. _running platí jen pro tuto instanci, nikoli všechny isolaty či dalšího přímého UI volajícího služby.

**Skutečné vazby:** injection.dart vytváří singleton napojený na HealthConnectService. DashboardPage jej spouští v initState/resumed a ruší timer při paused/dispose. Account cleanup maže čtyři preference kurzory.

**Čas a souběh:** Default dnešek 20 min, poll 10 min, historie 6 h, okno 7 dnů a HR dávka 2000. Hodiny jsou injektované, ale produkční HC cache a HR payload používají i vlastní DateTime.now. Žádný owner/epoch guard rozběhnutého pokusu.

<a id="symbol-be46ed1a7fb7e57b"></a>
## HealthConnectForegroundSync.new

`SYMBOL-be46ed1a7fb7e57b` · `constructor` · zdrojové řádky 143–157 · skutečná deklarace ř. 143

```dart
HealthConnectForegroundSync({
    required HcDayFetcher fetchDay,
    required HcDailyUploader uploadDaily,
    required HcHrUploader uploadHr,
    DateTime Function()? clock,
    this.todayInterval = defaultTodayInterval,
    this.backfillInterval = defaultBackfillInterval,
    this.maxBackfillDays = defaultMaxBackfillDays,
    this.pollInterval = defaultPollInterval,
    this.hrBatchSize = defaultHrBatchSize,
  })  : assert(hrBatchSize > 0, 'dávka řady tepu musí být kladná'),
        _fetchDay = fetchDay,
        _uploadDaily = uploadDaily,
        _uploadHr = uploadHr,
        _clock = clock ?? DateTime.now
```

**Účel:** Sestaví instanci s konkrétními čtecími a upload funkcemi a zvoleným plánem pokusů.

**Vstupy:** Povinné HcDayFetcher fetchDay, HcDailyUploader uploadDaily, HcHrUploader uploadHr; nepovinný clock. Default todayInterval 20 min, backfillInterval 6 h, maxBackfillDays 7, pollInterval 10 min, hrBatchSize 2000.

**Výstup:** Nová instance s _timer=null a _running=false; konstruktor nic nespouští.

**Postup:** Uloží všechny argumenty, _clock nastaví na clock nebo DateTime.now. Jediný assert kontroluje hrBatchSize>0; ostatní číselné a časové argumenty bez validace.

**Účinky:** Při konstrukci pouze paměť; žádné čtení preferences, Health Connect ani HTTP.

**Chyby a meze:** Assert nemusí být v release aktivní. Neomezuje hrBatchSize shora 2000 a nehlídá kladné intervaly/maxBackfillDays. Neplatná dávka může v pomocné smyčce způsobit chybu či nepostupující běh; produkční registrace používá defaulty.

**Skutečné vazby:** injection.dart předává fetchDayData a dvě lambda funkce nad stejným ApiClient.dio. Typedefy jsou pouze kontrakty funkcí, jejich bool sám není per-item ACK.

**Čas a souběh:** Tři duration parametry jsou různé brzdy/poll, nikoli TTL HC cache. Každá nová instance má nezávislý _running, sdílené preference klíče však nejsou pojmenovány účtem.

<a id="symbol-06227c37650b1b6b"></a>
## HealthConnectForegroundSync.isPolling

`SYMBOL-06227c37650b1b6b` · `getter` · zdrojové řádky 233–235 · skutečná deklarace ř. 243

```dart
bool get isPolling
```

**Účel:** Zpřístupní, zda instance drží odkaz na periodický timer.

**Vstupy:** Bez argumentů; čte pouze _timer.

**Výstup:** bool _timer!=null.

**Postup:** Nečte _running, nečeká na Future a netestuje platformové popředí; jde o přítomnost lokálního timer odkazu.

**Účinky:** Čistý getter označený visibleForTesting, bez IO.

**Chyby a meze:** false neznamená, že doběhl rozběhnutý sync. true neznamená právě probíhající přenos nebo potvrzený stav aplikace v popředí.

**Skutečné vazby:** Zjištěné callery jsou testy HealthConnectForegroundSync; Dashboard životní cyklus řídí přes onForeground/onBackground, getter do UI nezobrazuje.

**Čas a souběh:** Synchronní pohled na jednu instanci. onBackground nastaví null ihned, i když _running zůstává true do dokončení Future.

<a id="symbol-094a1fb1ac900a4d"></a>
## HealthConnectForegroundSync.onForeground

`SYMBOL-094a1fb1ac900a4d` · `method` · zdrojové řádky 237–242 · skutečná deklarace ř. 247

```dart
void onForeground()
```

**Účel:** Pokusí se synchronizovat hned při vstupu dashboardu do popředí a založí opakované pokusy.

**Vstupy:** Bez argumentů; využije vlastní interval pollInterval a existující _timer.

**Výstup:** void, volající nečeká na výsledek maybeSync.

**Postup:** Nejdříve unawaited(maybeSync()), potom _timer??=Timer.periodic(pollInterval,callback). Opakované volání vždy zkusí immediate sync, ale druhý timer nezaloží.

**Účinky:** Spouští asynchronní práci a případně založí periodický timer. Samotný onForeground neukládá kurzory ani nežádá oprávnění.

**Chyby a meze:** Nemá vlastní kontrolu lifecycle nebo platformy. Platnost konfigurace Timer se neověřuje; případná synchronní chyba jeho vytvoření není zachycena touto metodou. _running v maybeSync brání souběhu pouze stejné instance.

**Skutečné vazby:** DashboardPage.initState pro studený start a didChangeAppLifecycleState při resumed. Periodic callback má stabilní roli hc.foreground.timer.tick.

**Čas a souběh:** Immediate pokus není odložen do prvního tiku. Následné tiky po 10 min jen zkoušejí maybeSync;20minutová brzda je uvnitř. Běžící práci nelze zrušit přes následné onBackground.

<a id="symbol-0c5134818142291a"></a>
## HealthConnectForegroundSync.onForeground.@periodic:1

`SYMBOL-0c5134818142291a` · `callback` · zdrojové řádky 241–241 · skutečná deklarace ř. 241

```dart
(_)
```

Stabilní role: `hc.foreground.timer.tick`.

**Účel:** Při každém tiku periodického timeru spustí další pokus synchronizace bez čekání na jeho dokončení.

**Vstupy:** Parametr Timer označený _ a uzavřená instance synchronizátoru.

**Výstup:** void přes unawaited(maybeSync()); výsledek HcSyncOutcome se zde nepoužívá.

**Postup:** Nemění force, nepředává datum a nečeká na předchozí Future. O vynechání rozhoduje _running a dnešní preference brzda v maybeSync/_run.

**Účinky:** Zahájí řídicí asynchronní pokus; přímé IO je v podřízených metodách.

**Chyby a meze:** Timer callback sám neověří foreground ani účet. Zrušením timeru nevznikne zpětné zrušení Future spuštěné dřívějším tikem.

**Skutečné vazby:** onForeground při prvním založení Timer.periodic; stabilní role hc.foreground.timer.tick.

**Čas a souběh:** Interval je pollInterval, default 10 min. Více tiků neznamená stejné množství HC čtení či uploadů kvůli běžícímu pokusu a dnešní brzdě.

<a id="symbol-20df929d324136dd"></a>
## HealthConnectForegroundSync.onBackground

`SYMBOL-20df929d324136dd` · `method` · zdrojové řádky 244–248 · skutečná deklarace ř. 253

```dart
void onBackground()
```

**Účel:** Zastaví budoucí periodické pokusy při odchodu dashboardu na pozadí nebo jeho likvidaci.

**Vstupy:** Bez argumentů; případný _timer.

**Výstup:** void; po návratu _timer=null.

**Postup:** Pokud odkaz existuje, zavolá cancel(); následně jej vynuluje. _running, kurzory a injektované funkce nemění.

**Účinky:** Zrušení lokálního časovače, bez mazání dat nebo síťového požadavku.

**Chyby a meze:** Neruší právě probíhající fetch/upload/backfill Future. Proto tvrzení, že po přechodu na pozadí již žádná HC práce nemůže pokračovat, neplyne z této metody.

**Skutečné vazby:** DashboardPage.didChangeAppLifecycleState obsluhuje paused, DashboardPage.dispose volá stejnou metodu; dispose synchronizátoru sem deleguje.

**Čas a souběh:** Synchronní a opakovatelná operace. Pozdější onForeground smí založit nový timer; do té doby může starý rozběhnutý pokus ještě držet _running.

<a id="symbol-9f76812ce7b2a47b"></a>
## HealthConnectForegroundSync.dispose

`SYMBOL-9f76812ce7b2a47b` · `method` · zdrojové řádky 250–251 · skutečná deklarace ř. 259

```dart
void dispose()
```

**Účel:** Nabízí stejný úklid timeru jako onBackground pod standardním názvem dispose.

**Vstupy:** Bez argumentů.

**Výstup:** void.

**Postup:** Jednovýrazově zavolá onBackground; nemá další uzavírací stav.

**Účinky:** Zruší timer a nastaví jeho odkaz null prostřednictvím onBackground.

**Chyby a meze:** Nečeká na běžící Future, neanuluje injektované funkce a nezakazuje znovupoužití instance. Samotné předání singletonu getIt nemá uvedenou dispose callback registraci.

**Skutečné vazby:** Zjištěné přímé callery dispose jsou testy; produkční DashboardPage.dispose volá onBackground. getIt registrace obsahuje jen objekt, bez zde definované závěrečné funkce.

**Čas a souběh:** Úklid je synchronní. _running dokončí až původní maybeSync finally; po dispose lze znovu zavolat onForeground.

<a id="symbol-7297624603d524f6"></a>
## HealthConnectForegroundSync.maybeSync

`SYMBOL-7297624603d524f6` · `method` · zdrojové řádky 253–265 · skutečná deklarace ř. 262

```dart
Future<HcSyncOutcome> maybeSync({bool force = false})
```

**Účel:** Zabalí jeden synchronizační pokus do lokálního single-flight a převodu běžných výjimek na výsledek.

**Vstupy:** force:bool=false; i force stále podléhá _running.

**Výstup:** Future\<HcSyncOutcome>; okamžitá větev alreadyRunning při obsazené instanci, jinak výsledek _run nebo noData po zachycené výjimce.

**Postup:** Nejdříve zkontroluje _running, nastaví true, awaituje _run(force) uvnitř try, catch zapíše debug a vrátí noData; finally vždy nastaví _running=false.

**Účinky:** Mění lokální příznak, loguje chyby a nepřímo spouští preferences/HC/HTTP práci v _run.

**Chyby a meze:** noData po výjimce neznamená, že předtím nic neodešlo: dnešní POST mohl uspět a chyba vzniknout až při zápisu markeru nebo historii. Zrušení timeru tuto Future neukončí. Chybový text se nelokalizuje do UI.

**Skutečné vazby:** onForeground a jeho periodický callback; v produkčních callerech není přímé force:true. Testové source callery používají veřejnou metodu samostatně.

**Čas a souběh:** Příznak se nastavuje před prvním await, takže překryv stejné instance vynechá. Není to globální/isolate/účetní zámek, nemá timeout, cancellation ani owner/epoch kontrolu mezi await kroky.

<a id="symbol-cd156c3846dd729a"></a>
## HealthConnectForegroundSync._run

`SYMBOL-cd156c3846dd729a` · `method` · zdrojové řádky 267–311 · skutečná deklarace ř. 262 (HEAD `87bf6015`)

```dart
Future<HcSyncOutcome> _run({required bool force})
```

**Účel:** Provede dnešní část synchronizace a teprve po jejím úspěchu dovolí práci s historií.

**Vstupy:** required force; injektované hodiny a funkce, SharedPreferences a nastavené kadence.

**Výstup:** Throttled při nedosaženém dnešním intervalu; noData při nedostupných prefs, null fetch a v současném kódu repozitáře také u dneška bez jediného údaje; uploadFailed při false dnešním uploadu; jinak synced po normálním návratu historie.

**Postup:** Získá prefs, jednou zachytí now, zkontroluje _due pro hcForegroundLastSyncAt. Načte _dayOf(now). V současném kódu repozitáře (N19, [v původní evidenci run5 nevydáno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026) model bez jediného údaje podle hcDayHasAnyMeasurement neodešle a vrátí noData; starší APK 1.41.0+55 tuto kontrolu nemá a nenull model pošle vždy. Po true uploadu zapíše dnešní razítko z původního now. Následuje await HR dávek a _maybeBackfill; jejich běžné false/předčasné návraty nezmění synced.

**Účinky:** Čtení preferences, dnešní fetch/upload, zápis hcForegroundLastSyncAt, HR a historie. Výsledek bool setInt se ignoruje.

**Chyby a meze:** Jen získání prefs má vlastní catch. Hodiny, čtení typu preference, fetch, denní upload nebo pozdější zápisy mohou vyhodit do maybeSync. Prázdný dnešek ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře brzdu neposune: dnešek se čte znovu při každém onForeground a tiku pollInterval a splatné doplnění historie se mezitím nezkusí. Ve starším APK 1.41.0+55 se nenull prázdný či částečný model posílá a může otevřít 20minutovou brzdu. Částečný dnešek s aspoň jedním údajem odejde v obou verzích. Data.date se vůči požadovanému dni nekontroluje; dnešní fetch může vrátit cache.

**Skutečné vazby:** Volá výhradně maybeSync. Produkční injekce používá HealthConnectService.fetchDayData/syncDailyToServer/syncHRTimelineToServer. API potvrzení zde vyjadřuje jen bool adaptéru, ne analýzu saved/skipped.

**Čas a souběh:** now je snímek začátku, ne čas dokončení uploadu. Pokud dnešní brzda pokus vynechá či dnešek selže, samostatně splatný backfill se vůbec nezkusí. force obchází obě časové brzdy, ne přetrvávající marker/počítadla.

<a id="symbol-6a1ec2c1d898d492"></a>
## HealthConnectForegroundSync._uploadHrPaged

`SYMBOL-6a1ec2c1d898d492` · `method` · zdrojové řádky 313–349 · skutečná deklarace ř. 322

```dart
Future<bool> _uploadHrPaged(
    List<HRDataPoint> points, {
    required String label,
  })
```

**Účel:** Odešle předanou řadu tepu postupně po omezených dávkách s ukončením při první neúspěšné dávce.

**Vstupy:** List\<HRDataPoint> points a required label pro debug; velikost dávky je hrBatchSize, default 2000.

**Výstup:** Future\<bool>; prázdná řada true bez uploadu, neprázdná true jen po true všech uploader volání, false při prvním false nebo zachycené chybě uploaderu.

**Postup:** Zachytí total=points.length. Pro start 0,hrBatchSize,... vytvoří sublist(start,min(start+hrBatchSize,total)), awaituje _uploadHr a po úspěchu posune sent=end. Při neúspěchu zbytek neposílá. Netřídí ani neodstraňuje body.

**Účinky:** Sériová volání uploaderu, alokace dílčích seznamů a debug s pořadím dávky/sent. Nepersistuje kurzor úspěšných HR dávek.

**Chyby a meze:** Try chrání jen await _uploadHr, nikoli sublist či konfiguraci smyčky. Změna sdíleného seznamu během await nebo neplatná dávka může vyhodit mimo tento catch. Default respektuje serverový strop 2000, ale konstruktor větší dávku neodmítá. Již přijaté dávky se při příštím pokusu znovu přenášejí; false nemusí znamenat, že server nic neuložil.

**Skutečné vazby:** _run pro dnešek a _doplnDny po úspěšném historickém souhrnu. Oba ignorují vrácené false, takže selhání běžného HR uploadu nedrží souhrnový marker. Backend má vlastní dedup a unikátní klíč uživatel/timestamp.

**Čas a souběh:** Jedna dávka se awaituje před další; žádné paralelní requesty ani vnitřní retry. Vlastní funkce nevaliduje čas/day/rozsahHR; produkční uploader serializuje UTC a má dnešní wall-clock date i pro historické body.

<a id="symbol-9839fcc0b74854f6"></a>
## HealthConnectForegroundSync._maybeBackfill

`SYMBOL-9839fcc0b74854f6` · `method` · zdrojové řádky 351–410 · skutečná deklarace ř. 352

```dart
Future<void> _maybeBackfill(
    SharedPreferences prefs, {
    required DateTime now,
    required bool force,
  })
```

**Účel:** Připraví omezené historické okno, uložený počáteční marker a mapu počtů neúplných čtení.

**Vstupy:** SharedPreferences prefs, required now a force; interval a maxBackfillDays z konstruktoru.

**Výstup:** Future\<void>; při nedosaženém backfill intervalu se ihned vrátí, jinak awaituje _doplnDny a pokus o uložení mapy.

**Postup:** Pokud je due nebo force, nejdříve zapíše hcLastBackfillAt z now. Z lokální půlnoci určí včerejšek pomocí -12h a nejstarší den pomocí -maxBackfillDays×24h+12h. Marker parsuje tryParse a začíná týmž dnem včetně, příliš starý posune na earliest. Načte pokusy a v try/finally zavolá _doplnDny/_ulozPrazdnePokusy.

**Účinky:** Zápis backfill pokusu před čtením historie; načtení markeru a počítadel, následná podřízená IO. Návratové bool preference zápisů se nekontrolují.

**Chyby a meze:** Navzdory komentáři nemá catch celé metody: chybný typ prefs, výjimky fetch/upload/marker se přenesou do maybeSync. finally ukládá pokusy, samotný ukladač chyby pohltí. Marker z budoucnosti není omezen na včerejšek, takže smyčka nemusí proběhnout; malformed marker spustí earliest. Neověřuje vlastníka.

**Skutečné vazby:** _run až po úspěšném dnešním souhrnu a HR pokusu. _doplnDny provádí jednotlivé dny; _nactiPrazdnePokusy filtruje staré klíče a _ulozPrazdnePokusy zachová změny i po předčasném návratu.

**Čas a souběh:** Default 6 h od začátku posledního backfill pokusu včetně neúspěšného, nikoli od úplného úspěchu. Default okno 7 uzavřených dnů; poslední marker se znovu posílá. Používá předaný snímek now a lokální datum, ne serverové pásmo profilu.

<a id="symbol-b690fc907ab25451"></a>
## HealthConnectForegroundSync._nactiPrazdnePokusy

`SYMBOL-b690fc907ab25451` · `method` · zdrojové řádky 412–436 · skutečná deklarace ř. 413

```dart
Map<String, int> _nactiPrazdnePokusy(
    SharedPreferences prefs, {
    required DateTime earliest,
  })
```

**Účel:** Obnoví číselná počítadla neúplných historických čtení a odfiltruje klíče lexikálně starší než aktuální okno.

**Vstupy:** SharedPreferences prefs a earliest:DateTime.

**Výstup:** Nová modifikovatelná Map<String,int>; při chybě či nesprávném JSON kořeni zpravidla prázdná, při případné chybě během průchodu již naplněná část.

**Postup:** Čte hcEmptyDayAttempts jako string, prázdný/null vrátí out. jsonDecode musí dát Map; přijme jen String klíče a int hodnoty. Hranici vytvoří _isoDay(earliest), klíče s compareTo<0 přeskočí a ostatní uloží. Catch debug a návrat out.

**Účinky:** Pouze čtení preferences, JSON dekódování a případný debug; uloženou hodnotu sama nečistí.

**Chyby a meze:** Nekontroluje skutečný formát datumu, budoucí klíče, záporné počty ani horní mez. Jde o lexikální filtr, nikoli DateTime parser. Nečitelnost může počty resetovat a zvýšit počet dalších pokusů.

**Skutečné vazby:** _maybeBackfill před _doplnDny; _isoDay dodá běžný YYYY-MM-DD klíč. Výslednou mapu mění _doplnDny a ukládá _ulozPrazdnePokusy.

**Čas a souběh:** Nejstarší zachovaný klíč se určuje z předané earliest při jednom pokusu. Mapa není účtově jmenná; cleanup čtyři HC kurzory odstraňuje odděleně.

<a id="symbol-090e0eff49ca7795"></a>
## HealthConnectForegroundSync._ulozPrazdnePokusy

`SYMBOL-090e0eff49ca7795` · `method` · zdrojové řádky 438–451 · skutečná deklarace ř. 438

```dart
Future<void> _ulozPrazdnePokusy(
    SharedPreferences prefs,
    Map<String, int> pokusy,
  )
```

**Účel:** Best-effort zachová počty neúplných čtení, včetně změn před zastavením historické smyčky.

**Vstupy:** SharedPreferences prefs a Map<String,int> pokusy.

**Výstup:** Future\<void>; zachycenou chybu pouze vypíše.

**Postup:** Je-li mapa prázdná, odstraní hcEmptyDayAttempts. Jinak jsonEncode a setString stejného klíče. Celé rozhodnutí i await jsou uvnitř try/catch.

**Účinky:** Odstranění nebo zápis jedné preference a při selhání debug. Nepřepisuje denní nebo historický marker.

**Chyby a meze:** Ignoruje bool výsledky remove/setString, proto návrat není potvrzením perzistence. Není atomická transakce s hcBackfilledThroughDay; zápisy markeru a mapy se mohou rozejít. Chybu nepředává do maybeSync.

**Skutečné vazby:** _maybeBackfill v finally po _doplnDny; používá mapu načtenou _nactiPrazdnePokusy a změněnou během téhož pokusu.

**Čas a souběh:** Nečte hodiny a nepřidává owner/epoch. Uložení může následovat po přechodu na pozadí či změně účtu, protože rozběhnutá Future nemá kontrolu identity.

<a id="symbol-220ec6f01c4771d6"></a>
## HealthConnectForegroundSync._doplnDny

`SYMBOL-220ec6f01c4771d6` · `method` · zdrojové řádky 453–521 · skutečná deklarace ř. 453

```dart
Future<void> _doplnDny(
    SharedPreferences prefs, {
    required DateTime od,
    required DateTime yesterday,
    required Map<String, int> pokusy,
  })
```

**Účel:** Postupuje po uzavřených dnech a odděluje úspěšný souhrn, prázdný den, částečné selhání a úplně chybějící model.

**Vstupy:** prefs, počáteční od, konečný yesterday včetně a modifikovatelná mapa pokusy. _fetchDay/_uploadDaily/_uploadHr jsou injektované.

**Výstup:** Future\<void>; normální předčasný návrat při null fetch nebo false denního uploadu, jinak po průchodu celým rozsahem.

**Postup:** Pro den načte model; null zastaví bez zvýšení počtu. Při aspoň jednom údaji nejdříve awaituje denní upload (false zastaví) a HR dávky. Má-li údaj a žádná readFailed metadata, odstraní počet a pokud markerHeld=false zapíše datum markeru. Jinak zvýší společný počet prázdných/částečných pokusů: při počtu < 3 nastaví markerHeld=true; od 3 může zapsat marker jen pokud jej nedržel dřívější den. Další den vzniká _dayOf(day+36h).

**Účinky:** Fetch po jednotlivých dnech, případné denní a HR uploady, zápisy hcBackfilledThroughDay a mutace mapy pokusy. Pozdější dny se mohou odeslat i při zadrženém markeru.

**Chyby a meze:** Nemá vlastní catch; vržená chyba se přes finally nadřazené metody přenese do maybeSync. False denního uploadu nezvyšuje počet neúplných pokusů. Tři pokusy nejsou důkazem skutečně prázdného dne; dovolují postup za cenu pozdě dorazivších dat. HR false nezadržuje marker a pro starší přeskočený den nemusí nastat další automatický pokus. Nekontroluje shodu data.date s požadovaným day.

**Skutečné vazby:** _maybeBackfill s oknem a markerem. Používá hcDayHasAnyMeasurement, hcReadFailures, _uploadHrPaged a diagnostickou map callback. Nulové kroky jsou údaj, samotné Garmin-only metriky nejsou.

**Čas a souběh:** Dny jsou sériové a markerHeld se v rámci běhu už nevrací na false. Prázdné a částečné dny sdílejí počet per ISO den; úplný den jej odstraní. První tři běžné 6h pokusy mohou být t0,t0+6h,t0+12h, nikoli garantovaných 18 h. Force a skutečné otevření appky rozestupy mění.

<a id="symbol-ad5fc5eaab03c9d5"></a>
## HealthConnectForegroundSync._doplnDny.@map:1

`SYMBOL-ad5fc5eaab03c9d5` · `callback` · zdrojové řádky 503–503 · skutečná deklarace ř. 503

```dart
(g)
```

Stabilní role: `hc.backfill.failedGroup.diagnosticName`.

**Účel:** Převede selhané skupiny na jména pro vysvětlující debug zprávu neúplného dne.

**Vstupy:** g:HcReadGroup z neprázdné nebo prázdné sady selhalo, pokud maUdaj=true.

**Výstup:** String g.name, například sleep nebo heartRate.

**Postup:** Callback pouze vrátí enum name; okolní map(...).join vytvoří seznam jmen. Při maUdaj=false se používá jiný text a tato map větev se nevyhodnocuje.

**Účinky:** Sám bez IO a mutace; výsledný text použije okolní debugPrint.

**Chyby a meze:** Neopravuje měření, nemění počítadlo ani neposuzuje oprávnění. Pořadí jmen není explicitně řazeno; plyne z iterace předané sady.

**Skutečné vazby:** _doplnDny při sestavení proc pro neúplný den; stabilní role hc.backfill.failedGroup.diagnosticName.

**Čas a souběh:** Synchronní projekce v jednom historickém pokusu, bez času a účtu. Úspěšný debug není potvrzením doplnění dat.

<a id="symbol-440d3de878a5a9c4"></a>
## HealthConnectForegroundSync._due

`SYMBOL-440d3de878a5a9c4` · `method` · zdrojové řádky 523–536 · skutečná deklarace ř. 523

```dart
bool _due(
    SharedPreferences prefs,
    String key,
    Duration interval,
    DateTime now,
  )
```

**Účel:** Vyhodnotí časovou splatnost pokusu podle uloženého epoch razítka a zadaného intervalu.

**Vstupy:** prefs, klíč key, Duration interval a DateTime now.

**Výstup:** bool true pokud razítko chybí, leží v budoucnosti nebo rozdíl now-last dosáhl interval včetně rovnosti.

**Postup:** getInt(key); null vrací true. Jinak DateTime.fromMillisecondsSinceEpoch(lastMs), budoucí last vrací true a zbývající větev porovnává now.difference(last)>=interval.

**Účinky:** Pouze čtení preference, žádný zápis razítka ani změna hodin.

**Chyby a meze:** Nesprávný uložený typ či chyba preference se nezachytí zde. Budoucí razítko neblokuje běh, ale není samo vyčištěno. Neověřuje kladný interval, dnešní kalendářní datum nebo vlastníka.

**Skutečné vazby:** _run pro hcForegroundLastSyncAt/todayInterval a _maybeBackfill pro hcLastBackfillAt/backfillInterval. Force tato volání obchází.

**Čas a souběh:** Porovnává skutečnou Duration včetně hraniční rovnosti, nikoli zaokrouhlené minuty HC cache TTL. now dodá jeden snímek _clock na začátku _run.

<a id="symbol-d26d0a602b101abf"></a>
## HealthConnectForegroundSync._dayOf

`SYMBOL-d26d0a602b101abf` · `method` · zdrojové řádky 538–541 · skutečná deklarace ř. 540

```dart
DateTime _dayOf(DateTime t)
```

**Účel:** Zkonstruuje lokální půlnoc podle kalendářních složek předaného času.

**Vstupy:** DateTime t.

**Výstup:** Nový lokální DateTime(t.year,t.month,t.day), hodiny/minuty/sekundy0.

**Postup:** Použije složky t přímo; nevolá toLocal ani toUtc. Volající přidávají či odčítají12h/36h před opětovným znormalizováním pro běžné změny letního času.

**Účinky:** Pouze vytvoření hodnoty DateTime, bez změny systémového pásma.

**Chyby a meze:** UTC vstup nepřevádí do místního dne podle okamžiku, ale rekonstruuje jeho číselné datum lokálně. Nejde o den v serverovém pásmu profilu; exotické změny kalendáře tímto přezkumem nejsou runtime ověřeny.

**Skutečné vazby:** _run pro dnešek, _maybeBackfill pro dnešek/včerejšek/earliest/marker a _doplnDny pro další den.

**Čas a souběh:** Nepoužívá aktuální hodiny přímo. Ošetření běžného 23/25hodinového dne je ve spojení této normalizace s posuny u callerů, nikoli prosté přičtení 24h.

<a id="symbol-612df5a0b8b8587f"></a>
## HealthConnectForegroundSync._isoDay

`SYMBOL-612df5a0b8b8587f` · `method` · zdrojové řádky 543–545 · skutečná deklarace ř. 543

```dart
String _isoDay(DateTime d)
```

**Účel:** Vytvoří textový denní klíč pro marker a počítadla historie.

**Vstupy:** DateTime d; bere jeho year/month/day bez převodu zóny.

**Výstup:** String složený z year.padLeft(4,0), month.padLeft(2,0), day.padLeft(2,0), oddělených pomlčkami; běžně YYYY-MM-DD.

**Postup:** Každou složku převede toString a doplní zleva nuly. Nečte časové složky a neparsuje vstupní řetězec.

**Účinky:** Pouze alokace řetězce bez IO.

**Chyby a meze:** Neověřuje podporovaný rozsah roku ani nenormalizuje UTC/lokální den. Lexikální filtrování pokusů předpokládá běžný stejný formát, ale loader jiné textové klíče nevylučuje.

**Skutečné vazby:** _nactiPrazdnePokusy pro earliest hranici a _doplnDny pro marker, klíč mapy i debug label HR uploadu.

**Čas a souběh:** Klíč je kalendářní den předaného DateTime; neobsahuje hodinu, offset, účet ani generaci. Sám neurčuje, jestli je den už uzavřený.
