# Reference mobilu: cache oprávnění CGM

[Kontext](../../technika/cgm-cache-opravneni.md) · [Reference](../README.md) · [Platnost](../../zmeny/vydani.md)

Deset přebíraných definic. Tři původní cache helpery reportéru a modely DND/HC sloužily jako podpůrné závislosti této zkoušky. [Celý reportér](monitor-heartbeat-reporter.md) má nyní samostatnou referenci; původní permission případy se při jejím doplnění znovu nepočítaly.

<a id="symbol-9e9eb200d5a47f26"></a>
## `BackgroundCgmService.requestNotificationPermission`

**ID:** `SYMBOL-9e9eb200d5a47f26` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1201`

```dart
/// M93: Request notification permission (Android 13+).
  static Future<bool> requestNotificationPermission()
```

Požádá platformního poskytovatele o oprávnění oznámení a vrátí zjištěné udělení.

**Vstupy, výsledek, účinky a meze:** Čeká na Permission.notification.request, vypíše stav a vrátí status.isGranted. Nemá vlastní catch, cache ani následné odeslání tepu. Známé false není chyba sítě; výjimka poskytovatele se propaguje. Vyvolání této metody v aplikaci je aktivní žádost, nikoli pouhé čtení stavu; v dokumentační zkoušce byl poskytovatel pouze RAM a žádný dialog se neotevřel.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

<a id="symbol-bb14cc5d47f326e5"></a>
## `BackgroundCgmService.isNotificationPermissionGranted`

**ID:** `SYMBOL-bb14cc5d47f326e5` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1208`

```dart
/// Je povolení notifikací UDĚLENÉ? (Android 13+ / POST_NOTIFICATIONS)
  ///
  /// Wizard 2026-08: `requestNotificationPermission()` výše se do 2026-08
  /// volalo JEN z ladicí obrazovky, takže běžný uživatel o povolení nikdy
  /// požádán nebyl a na Androidu 13+ mu nepřišel žádný alarm. Krok wizardu
  /// „Aby vás aplikace v noci vzbudila" potřebuje umět stav i **přečíst**,
  /// aby ho ukázal zeleně/červeně, aniž by uživateli vyskočil systémový
  /// dialog při pouhém zobrazení kroku. Proto tenhle read-only protějšek.
  static Future<bool> isNotificationPermissionGranted()
```

Přečte známé udělení oprávnění oznámení bez žádosti o dialog.

**Vstupy, výsledek, účinky a meze:** Přímo vrátí Permission.notification.isGranted. Nepřepisuje cache, nevyvolává request ani nekontroluje konkrétní alarmový kanál. Při selhání dotazu nemá vlastní náhradu false/null a výjimku předá volajícímu. Používají nastavení/průvodce a diagnostické cesty; vlastní tříhodnotová sonda _probeRuntimePermissions má samostatný catch.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

<a id="symbol-7fdbf2e6bef59175"></a>
## `BackgroundCgmService.isBatteryOptimizationIgnored`

**ID:** `SYMBOL-7fdbf2e6bef59175` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1220`

```dart
/// M93: Check if battery optimization is ignored.
  static Future<bool> isBatteryOptimizationIgnored()
```

Přečte, zda poskytovatel hlásí výjimku z optimalizace baterie.

**Vstupy, výsledek, účinky a meze:** Předává Permission.ignoreBatteryOptimizations.isGranted. Sama výjimku nevyžádá, nemá catch ani potvrzení skutečného dlouhodobého běhu služby. Známý bool a nedostupný platformní dotaz jsou rozdílné stavy; zde se druhý propaguje. Neaktualizuje automaticky oprávnění pro provozní tep.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

<a id="symbol-6f2ecfaf5d0f59bf"></a>
## `BackgroundCgmService.requestBatteryOptimization`

**ID:** `SYMBOL-6f2ecfaf5d0f59bf` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1225`

```dart
/// M93: Request battery optimization exemption.
  static Future<bool> requestBatteryOptimization()
```

Požádá o platformní výjimku z optimalizace baterie.

**Vstupy, výsledek, účinky a meze:** Čeká na Permission.ignoreBatteryOptimizations.request, vypíše odpověď a vrátí isGranted. Bez vlastního catch a bez zápisu cache. Úspěch není důkaz, že OS v budoucnu nikdy službu neukončí. Tato zkouška ověřila předání návratové hodnoty a chyby RAM poskytovatele, nikoli udělení výjimky telefonu.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

<a id="symbol-1b52339a19b06040"></a>
## `BackgroundCgmService._cachePermissionsForHeartbeat`

**ID:** `SYMBOL-1b52339a19b06040` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2309`

```dart
/// HLAVNÍ ISOLÁT: zjisti oprávnění a ulož je pro provozní tep.
  ///
  /// Volá se ze [initialize] (start appky). Každé zjištění je v samostatném
  /// `try` — když jedno selže, ostatní se pošlou dál a to nezjištěné zůstane
  /// `null` („nevím"), místo aby se celý blok zahodil.
  static Future<void> _cachePermissionsForHeartbeat(AlarmDndStatus dnd)
```

Při inicializaci uloží tři runtime oprávnění a předaný zjištěný stav Nerušit pro pozdější tep.

**Vstupy, výsledek, účinky a meze:** Nejprve vyčká _probeRuntimePermissions, pak v try získá prefs a zavolá původní MonitorHeartbeatReporter.cachePermissions. Předává notifications/battery/exact a dnd.policyGrantedOrUnknown/activeOrUnknown, nikoli samotné wanted. Unknown platform při chtěném bypassu dává null, známé uživatelské vypnutí bypassu dává false. Tato startovní metoda HC nekontroluje a nedělá reportIfDue. Samotný reporter zapisuje pět položek postupně, null odstraní, nakonec přidá čas; při chybě mohou zůstat smíšené hodnoty.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

<a id="symbol-795e19d7c748b6a4"></a>
## `BackgroundCgmService._probeRuntimePermissions`

**ID:** `SYMBOL-795e19d7c748b6a4` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2336`

```dart
/// HLAVNÍ ISOLÁT: zjisti tři runtime oprávnění, na kterých stojí alarmy.
  /// Každé v samostatném `try` — co se nepodaří zjistit, je `null` („nevím"),
  /// ⛔ nikdy vymyšlené `false`.
  static Future<({bool? notifications, bool? battery, bool? exact})>
      _probeRuntimePermissions()
```

Nezávisle zjistí tři provozní oprávnění a nedostupné výsledky ponechá neznámé.

**Vstupy, výsledek, účinky a meze:** Bez vstupů čte postupně notification, ignoreBatteryOptimizations a scheduleExactAlarm přes isGranted. Každý dotaz má vlastní try/catch, takže chyba jednoho nevynechá zbylé. Vrací pojmenovaný record notifications/battery/exact s bool?; při výjimce příslušné pole zůstane null. Nežádá o udělení, nic neukládá a nepřidává vlastní timeout platformních Future. Je určena UI cestám startu/návratu, nikoli přímému heartbeat čtení z background isolatu.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

<a id="symbol-9bf088973973037e"></a>
## `BackgroundCgmService.refreshPermissionCacheForHeartbeat`

**ID:** `SYMBOL-9bf088973973037e` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2356`

```dart
/// HLAVNÍ ISOLÁT: obnov cache oprávnění pro tep při NÁVRATU appky do popředí.
  ///
  /// ⭐ 2026-09-21: do té doby se cache plnila JEN při startu appky
  /// ([initialize] → [_cachePermissionsForHeartbeat]). Oprávnění se ale
  /// mění v SYSTÉMOVÉM nastavení — tedy vždycky mimo appku — a jediný
  /// okamžik, o kterém víme, že po takové změně proběhne, je návrat do
  /// popředí. Bez tohohle hlásil tep serveru stav z posledního startu
  /// appky, klidně dny starý: buď falešný poplach (oprávnění dávno uděleno),
  /// nebo — hůř — falešná zelená (oprávnění dávno odebráno, alarmy nemají
  /// jak doručit a dohled o tom neví).
  ///
  /// ⛔ Píše JEN runtime oprávnění (+ Health Connect, níž), Nerušit nechává
  /// na `AlarmDndService.refresh` (ten most dorovnává sám a má nevratnou
  /// operaci — zakládání kanálu — kterou tu nechceme spouštět při každém
  /// přepnutí okna). ⛔ Neposílá tep hned: změnu otisku zachytí příští
  /// cyklus změnovou cestou (≤ 5 min), `force` patří jen vědomé akci
  /// uživatele (viz [MonitorHeartbeatReporter.reportIfDue]).
  /// Nikdy nehází; ⛔ nesahá na alarmovou cestu.
  ///
  /// 🩺 2026-09-21 (B2-a): + oprávnění k Health Connectu. Zjišťuje se TADY,
  /// v hlavním isolátu, přes `HealthConnectService.checkPermissions()`
  /// (Android 14+ = dotaz na PackageManager přes vlastní kanál, ⛔ bez pluginu
  /// `health`; ≤ 13 = plugin za pojistkou). Co se nepodaří zjistit — nebo
  /// co neodpoví do [_hcProbeTimeout] — je `null` (nevíme), ⛔ nikdy
  /// vymyšlené `false`. ⛔ Z background isolátu se tohle nevolá — HC kanál
  /// tam není (`_isUiIsolate` by to stejně zablokoval).
  static Future<void> refreshPermissionCacheForHeartbeat()
```

Značky z komentářů kódu jsou v citacích vynechané.

Při návratu do aplikace obnoví runtime a HC část cache bez přepsání Nerušit.

**Vstupy, výsledek, účinky a meze:** V jednom try čeká na tři runtime dotazy, potom HC sondu, získá prefs a zavolá cacheRuntimePermissions. Ta mění jen notification/battery/exact/HC a společný čas; existující DND policy/bypass ponechá. Chyby se zachytí, zápisy nejsou transakce. Nevolá AlarmDndService.refresh, nezakládá kanál, neposílá okamžitý tep ani nevyhodnocuje alarm. MainScaffold ji na resumed spouští unawaited, ExactAlarmStatusRow po request čeká. Helper nemá vlastní zámek souběžných obnovení ani samostatnou UI-isolate kontrolu; platformní guard je věcí HC závislosti.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

<a id="symbol-b202d73be741b318"></a>
## `BackgroundCgmService._probeHealthConnectPermissions`

**ID:** `SYMBOL-b202d73be741b318` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2403`

```dart
/// HLAVNÍ ISOLÁT: má appka oprávnění k Health Connectu?
  /// `true` / `false` / `null` = nevíme (viz
  /// [HealthConnectPermissionStatus.heartbeatValue]). Nikdy nehází.
  static Future<bool?> _probeHealthConnectPermissions()
```

Převede výsledek kontroly Health Connect na bool nebo neznámo s omezeným čekáním.

**Vstupy, výsledek, účinky a meze:** Zkusí registrovaný HealthConnectService z GetIt, jinak vytvoří nový. Čeká checkPermissions přes identitní then a timeout 5s, při vypršení dostane null. Vrací status?.heartbeatValue: granted true, denied včetně partial false, unknown null. Zachytí chybu získání služby i Future a vrátí null. Timeout sám neruší podkladový dotaz; pozdější vedlejší účinky skutečné HC služby nejsou tímto helperem blokované. Sonda sama neuděluje oprávnění a neurčuje, zda už lze přečíst konkrétní metriku.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

<a id="symbol-25fa4de3c5dfeb15"></a>
## `BackgroundCgmService._probeHealthConnectPermissions.@then:1`

**ID:** `SYMBOL-25fa4de3c5dfeb15` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2413`

```dart
(s)
```

Událost healthConnectPermissionProbe.statusResolved předá dokončený HC stav do nullable čekání.

**Vstupy, výsledek, účinky a meze:** Callback původního then<HealthConnectPermissionStatus?> vrátí s beze změny a bez I/O. Typová šířka dovolí sousednímu timeout callbacku vrátit null. Spouští jej dokončený checkPermissions v rámci pojmenované sondy; není to aktualizace cache nebo důkaz všech šesti udělených oprávnění. Stabilní událost EVENT-CGM-HC-PERMISSION-RESOLVED je svázaná s konkrétním původním ID a otiskem, nikoli pouze pořadím then.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

**Stabilní událost:** `healthConnectPermissionProbe.statusResolved`; konkrétní zdrojový callback je připnutý k ID a otisku této revize.

<a id="symbol-4a63bbb4ca7cb21e"></a>
## `BackgroundCgmService._probeHealthConnectPermissions.@onTimeout:1`

**ID:** `SYMBOL-4a63bbb4ca7cb21e` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2414`

```dart
()
```

Událost healthConnectPermissionProbe.timeoutUnknown změní vypršení čekání na neznámý stav.

**Vstupy, výsledek, účinky a meze:** Callback onTimeout vrátí null bez dalšího účinku. Časovou mez 5s určuje _hcProbeTimeout; nulový výsledek se přes status?.heartbeatValue přenese do cache jako chybějící klíč, nikoli false. Neukončuje podkladovou práci Health Connectu a sám nic nemaže. Stabilní událost EVENT-CGM-HC-PERMISSION-TIMEOUT je svázaná s konkrétním ID a tělem sondy.

**Návaznosti:** [Start, návrat do UI, sdílená cache a neznámé stavy](../../technika/cgm-cache-opravneni.md). Nejde o test skutečných systémových oprávnění nebo doručení alarmu.

**Stabilní událost:** `healthConnectPermissionProbe.timeoutUnknown`; konkrétní zdrojový callback je připnutý k ID a otisku této revize.
