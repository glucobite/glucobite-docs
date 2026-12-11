# Reference mobilu: připomínky a samostatné kontroly CGM

[Výklad a pořadí](../../technika/cgm-pripominky-a-kontroly.md) · [Index](../README.md) · [Platnost](../../zmeny/vydani.md)

Dvanáct vybraných definic má izolované vykonání původních těl s výslovnými RAM hranicemi. Nejde o přijetí celých navazujících plánovačů, OS budíků nebo synchronizace.

<a id="symbol-b09d087578675a4f"></a>
## `BackgroundCgmService._runDailyMaintenance`

**ID:** `SYMBOL-b09d087578675a4f` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1140`

```dart
static Future<void> _runDailyMaintenance()
```

Zkusí starší údržbu přístupového tokenu Garminu a při obnově vytvoří oznámení.

**Vstupy, výsledek, účinky a meze:** Bez vlastního vstupu přes GetIt získá GarminTokenService a čeká na checkAndRenewIfNeeded. Pouze true vyvolá _showNotification s ID10/kanálem cgm_foreground. Tělo je pevný text o365dnech a ručním přenosu do hodinek; tato metoda nepřebírá skutečný interval z odpovědi ani nic sama nenahraje do hodinek. Celý postup má catch, tedy i chybějící DI registrace, neúspěšná obnova nebo chyba zobrazení skončí bez propagace. Initialize ji spouští bez čekání a zakládá 24hodinový timer; perzistentní každodenní spuštění tím není prokázané. Současné párování kódem má samostatný návod. Interní obnova tokenu je zde zdrojový kontext a RAM poskytovatel, nikoli vykonání reálného přihlášení.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-c8cc4c8ff7bf6d45"></a>
## `BackgroundCgmService._logNotification`

**ID:** `SYMBOL-c8cc4c8ff7bf6d45` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1163`

```dart
static Future<void> _logNotification(
    String type, {
    double? cgm,
    double? trend,
    double? predicted,
    double? threshold,
    Map<String, dynamic>? extra,
  })
```

Odešle pokus o provozní záznam upozornění na backend.

**Vstupy, výsledek, účinky a meze:** Vstupem je typ a nullable cgm/trend/predicted/threshold/extra. Ve vydaných APK 1.41.0+55 a 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře bere adresu serveru ze zrcadla pro izolát (`ServerConfig.adresaProIzolat`); neznámá adresa znamená návrat bez POST. Adresu z buildu použije už jen ve stavu bez značky migrace a bez přihlášeného účtu (stav 1.36); po migraci čte jen zrcadlo `bg_backend_url` a prázdné zrcadlo na adresu z buildu nepadá. Volání adresy může v izolátu jednou provést migraci uložení serveru. Potom _loadBackendAccessToken; null token znamená návrat bez POST. Jinak pošle /api/v1/notifications/log s Bearer a JSON obsahujícím UTC fired_at; nullable pole vynechá, nuly a prázdné extra ponechá. Čekání na HTTP má 8s timeout a celý postup catch. Status odpovědi se nečte, 401 se zde neobnovuje a metoda nemá retry ani potvrzení přijetí. Záznam tedy není doklad úspěšného zobrazení nebo přečtení. V některých volajících se spouští unawaited; dokončení volajícího neznamená dokončení tohoto POST. Dřívější vykonání se týkalo těla revize `acea272d`; brána adresy je přečtená ze zdroje, nikoli vykonaná.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-ed21b6fc5fc9c975"></a>
## `BackgroundCgmService.runBackgroundFetchOnce`

**ID:** `SYMBOL-ed21b6fc5fc9c975` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2055`

```dart
static Future<void> runBackgroundFetchOnce()
```

Zpřístupní jeden požadavek na celý CGM sync z vnějšího callbacku.

**Vstupy, výsledek, účinky a meze:** Bez parametrů přímo vrací Future z _bgSyncCGM; nepřidává catch, plánování, vynucení přes lease ani potvrzení nového měření. Používá WorkManager a dashboard při návratu do popředí. Tento test ověřil původní tenký obal s výslovně nahrazenou sync hranicí; není to vykonání celé synchronizace ani důkaz jejího úspěchu. Připomínky mají samostatné dorovnání mimo tuto lease.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-531c742acbdc84ea"></a>
## `BackgroundCgmService.runAlarmCheckOnce`

**ID:** `SYMBOL-531c742acbdc84ea` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2059`

```dart
static Future<void> runAlarmCheckOnce()
```

Zpřístupní samostatnou kontrolu ztráty CGM signálu.

**Vstupy, výsledek, účinky a meze:** Bez parametrů předá Future z _checkAlarms. Nemá další výpočet ani vlastní catch; vnitřní kontrola své výjimky zachytává. Používá samostatná WorkManager pojistka. Název alarm check zde neznamená nové posouzení prahů hypo/hyper; ty mají jiné vstupy a volání. Při tvorbě dokumentace se vykonal i původní vnitřní kontrolní kód s RAM účinky.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-d3ad5f50f36c5cb8"></a>
## `BackgroundCgmService._checkAlarms`

**ID:** `SYMBOL-d3ad5f50f36c5cb8` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5352`

```dart
static Future<void> _checkAlarms()
```

Posoudí stáří posledního uloženého CGM času, omezení opakování výpadku a podnět fronty Syai.

**Vstupy, výsledek, účinky a meze:** Získá prefs bez reloadu a hned zapamatuje klíč účtu izolátu (`null` = stav 1.36). Zapnutí čte z kanonického notifSignalLossEnabled, pak staršího bgcgm_signal_loss_enabled, jinak true; mez je kanonická, jinak `PrefKeys.defaultSignalLossMinutes` (ve zdroji 15). Použije celé minuty od bgcgm_last_reading_ts; budoucímu času přiřadí mez+1. Upozornění vyžaduje zapnutí, kladný uložený čas a věk>mez. Další pokus připustí po ≥30 min od bg_signal_loss_shown_ts. Teprve tehdy reloadne předvolby (chyba se potlačí) a porovná klíč účtu: změnil-li se během volání účet nebo server, vrátí se bez zápisu markeru, bez ID3, bez logu a bez kroku Syai; důvod je jen v ladicím výpisu a další minutový tik vyhodnotí znovu. Jinak zapíše marker PŘED _showNotification(ID3, cgm_signal_lost) a po úspěšném návratu zobrazení spustí nečekaný log signal_loss s minutes_ago. Čerstvá data, vypnutí nebo chybějící čas (0) marker vynulují; chybějící čas se nebere jako staré měření a ID3 nevznikne. Na konci ve vlastním catch provede krok fronty Syai: při změně souboru fronty spustí průchod synchronizace z podnětu Syai a změnu potvrdí, jen když průchod proběhl. Celý postup zachytává výjimky; chyba show uložený cooldown nevrací. Nečte senzor ani nepočítá glukózové prahy. Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (tělo shodné). Dřívější vykonání se týkalo těla revize `acea272d`; kontrola účtu a krok Syai jsou přečtené ze zdroje, nikoli vykonané.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-9023454c62f85246"></a>
## `BackgroundCgmService.reconcileScheduledNotifications`

**ID:** `SYMBOL-9023454c62f85246` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6087`

```dart
static Future<void> reconcileScheduledNotifications()
```

Dorovná časované připomínky při dostupném běhu aplikace.

**Vstupy, výsledek, účinky a meze:** Bez vstupu získá prefs a reloadne je. Pak v pevném pořadí se čtyřmi samostatnými catch zavolá denní dávku, drain fronty, reconcileAlarms fronty a checkAndReschedule tlaku. Chyba jednoho kroku nezastaví další; chyba získání/reloadu prefs zastaví vše vnější ochranou. Nevolá _bgSyncCGM a nezabírá jeho 120s lease. Má dosah při initialize i návratu dashboardu. Nepřidává nový časovač ani vyhodnocení glykémie. Interní algoritmy fronty/tlaku jsou zde explicitní poskytovatelé, nikoli převzaté kompletní moduly.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-cfe13f92417b2c2b"></a>
## `BackgroundCgmService.checkDailyDoseReminderForTest`

**ID:** `SYMBOL-cfe13f92417b2c2b` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6156`

```dart
static Future<void> checkDailyDoseReminderForTest(
    SharedPreferences prefs, {
    required NotificationGateway gateway,
    DateTime? now,
  })
```

Předá zkušebně dodané hodiny a notifikační rozhraní stejné denní kontrole.

**Vstupy, výsledek, účinky a meze:** Přebírá SharedPreferences, povinný gateway a nullable now, vše beze změny předá _checkDailyDoseReminder a vrací jeho Future. Nezachytává výjimky, nevytváří jiné léčebné pravidlo a samo neposílá notifikaci. Syntetické testy používají místní DateTime, protože denní cílový čas se vytváří místním konstruktorem.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-30d589cbfab44d23"></a>
## `BackgroundCgmService._checkDailyDoseReminder`

**ID:** `SYMBOL-30d589cbfab44d23` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6169`

```dart
static Future<void> _checkDailyDoseReminder(
    SharedPreferences prefs, {
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Vybere vypnutí, odložení nebo dnešní výskyt denní připomínky.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs a nepovinný gateway/now. Chybějící enabled je false a zavolá uklidPoVypnuti. Kladný snooze má přednost: před termínem se nic nedoručuje; po termínu se zavolá _deliverDoseReminder bez markDay a jen při true odstraní snooze a obnoví plán. Dokud existuje kladné snooze, denní větev se neprovádí. Jinak již vyřízený dayKey nebo dnesniZrusena jen udržuje plán. Hodina/minuta mají výchozí 8:00; před místním termínem pouze obnoví plán, při rovnosti/později zkusí doručení s dayKey a pak vždy ensureAlarmArmed i po vráceném false. Nemá vlastní strop opoždění či validaci hodin/minut. Změna markeru není zápis skutečně podané dávky. Interní rozvrh týdne/zrušení podle dávky a text spec jsou další odpovědnosti, zde nenahrazené tvrzením o úplném ověření.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-0ab74d479f382817"></a>
## `BackgroundCgmService._deliverDoseReminder`

**ID:** `SYMBOL-0ab74d479f382817` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6252`

```dart
static Future<bool> _deliverDoseReminder(
    SharedPreferences prefs,
    NotificationGateway gw, {
    required int targetMs,
    required DateTime now,
    String? markDay,
  })
```

Pokusí se vyřídit jeden konkrétní čas připomínky s předností OS budíku.

**Vstupy, výsledek, účinky a meze:** Vstupem jsou prefs,gateway,targetMs,now a nullable markDay. Pro přesnou primární nebo sériovou instanci čeká do target+3min; rovnost už připustí náhradu. Nárok tryClaim není atomický zámek. Po jeho reloadu znovu kontroluje enabled a markDay. Vypnutí nárok uvolní; shodný den se vrátí před pozdějším finally bez uvolnění. U nasazeného budíku absenci ID z pending chápe jako doručení a zapisuje jen historii; null seznam znamená náhradní zobrazení. Den zapíše a forgetOccurrence provede ještě PŘED chráněným try/finally. Teprve uvnitř něj případně zruší původní notifId, zobrazí base4500 a poté zapíše historii; sériové doručení zachová původní histId, zbytek série zůstane. Chyba uvnitř tohoto try vrátí false a obnoví předchozí day marker, nikoli odstraněný výskyt; finally uvolní nárok. Dřívější chyba úložiště může tyto kroky obejít. Původní NotificationCenter.record chyby historie sám potlačuje, proto se běžná chyba historie nesmí zaměnit za chybu show. True je programové vyřízení, ne potvrzení pohledu/zvuku/injekce. Produkční gateway vlastní chybu pending mění na null a chybu cancel polyká; zde vložená vyhazující rozhraní označují pouze strukturální hranice volajícího.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-db886763fd60d1ed"></a>
## `BackgroundCgmService._proactiveNotifId`

**ID:** `SYMBOL-db886763fd60d1ed` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6409`

```dart
static int _proactiveNotifId(String type)
```

Přiřadí typu jemného upozornění stabilní mobilní ID.

**Vstupy, výsledek, účinky a meze:** Čistá funkce ze String vrací 321 pro night_hypo_nudge,322 post_exercise_watch,323 weekly_recovery, jinak 320. Shoda je přesná včetně velikosti písmen; prázdný či neznámý typ spadne do 320. Opakování téhož ID může nahradit předchozí systémovou položku. Funkce nepočítá serverové riziko, neřídí četnost ani neposuzuje správnost textu.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-d703380e4f2fcceb"></a>
## `BackgroundCgmService._proactiveTitle`

**ID:** `SYMBOL-d703380e4f2fcceb` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6424`

```dart
static String _proactiveTitle(String type)
```

Přiřadí typu jemného upozornění krátký český titulek.

**Vstupy, výsledek, účinky a meze:** Čistá funkce vrací pro stejné tři typy 🌙 Večerní tip, 🏃 Po cvičení a 📉 Týdenní souhrn; neznámý/prázdný typ ℹ️ Tip. Neprovádí další výpočty, překladovou volbu nebo síť. Tělo pochází z navazujícího serverového podkladu a jeho klinický význam se nevysvětluje jen z titulku.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).

<a id="symbol-015b4328516c8284"></a>
## `BackgroundCgmService._showDataSourceInfoNotification`

**ID:** `SYMBOL-015b4328516c8284` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6438`

```dart
static Future<void> _showDataSourceInfoNotification({
    required int id,
    required String fallbackChannelId,
    required String title,
    required String body,
  })
```

Zvolí společný kanál informace o zdroji, nebo původní záložní kanál.

**Vstupy, výsledek, účinky a meze:** Přebírá ID,fallbackChannelId,title,body. Nejprve zkusí ensureChannel, při true použije data_source_contradiction, při false ponechá fallback. Obranný catch také ponechá fallback, ale původní ensureChannel své běžné platformní výjimky sám převádí na false. Následné _showNotification je mimo tento catch, takže jeho výjimka může pokračovat volajícímu. Obal nemění ID/text ani vlastní podmínky/cooldown zdroje. Netýká se prahových glukózových alarmů, signal-loss ani watchdogu. Syntetický provider ověřuje výběr a pořadí, nikoli skutečné vytvoření Android kanálu nebo jeho zvuk.

**Souvislosti:** [Pořadí připomínek a chybové hranice](../../technika/cgm-pripominky-a-kontroly.md), [prahové alarmy](../../technika/alarmy-prah-a-opakovani.md), [nezávislá pojistka](../../technika/monitor-watchdog.md).
