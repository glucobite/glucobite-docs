# Reference řízení monitorování CGM

[Reference](../README.md) · [Řízení a chyby](../../technika/cgm-monitoring-rizeni.md) · [Význam stavů](../../technika/stav-monitorovani-na-pozadi.md) · [Postup uživatele](../../uzivatel/upozorneni.md)

Dvacet původních metod rozhodování, startu/stopu, obnovy a jednoduchého nastavení.52izolovaných případů vykonalo jejich těla s výslovnými RAM hranicemi. Plná třída ani skutečné pluginy/plánovač tím nejsou převzaté.

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-13b30d17b54217cc"></a>
### `BackgroundCgmService.isEnabledIn`

**ID:** `SYMBOL-13b30d17b54217cc` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:630`

```dart
static bool isEnabledIn(SharedPreferences prefs)
```

Vrátí požadovaný stav monitorování včetně výchozí volby nerozhodnutého uživatele.

**Vstupy, výsledek, účinky a meze:** Vstup SharedPreferences čte bool prefKeyEnabled. Chybějící hodnota vrací defaultEnabled=true, explicitní false zůstáváfalse. Bez zápisu/reloadu nebo dotazu na službu. Volá should/defaultní logika a rememberEnabledAndStop; není runtime důkaz skutečného spuštění ani stejný dotaz jako UI isEnabled.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-3bd67b62ba110e13"></a>
### `BackgroundCgmService.isMonitoringOn`

**ID:** `SYMBOL-3bd67b62ba110e13` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:637`

```dart
static bool isMonitoringOn(SharedPreferences prefs)
```

Vrátí uloženou runtime bránu monitorování.

**Vstupy, výsledek, účinky a meze:** Z předaných prefs čte prefKeyEnabled, při chybění vracífalse. Oproti isEnabledIn tedy nerozhodnutého uživatele nepouští do běhu. Neukládá volbu a nezjišťuje nativní proces, data nebo oprávnění. Používají runtime brány a reportedMonitoringState.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-c3827f9999f09b82"></a>
### `BackgroundCgmService.hasEnabledDecision`

**ID:** `SYMBOL-c3827f9999f09b82` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:645`

```dart
static bool hasEnabledDecision(SharedPreferences prefs)
```

Zjistí existenci uloženého rozhodovacího klíče monitorování.

**Vstupy, výsledek, účinky a meze:** Vstup prefs používá containsKey(prefKeyEnabled), bez interpretace jeho bool hodnoty, času nebo autora zápisu. True může představovat volbu člověka i aplikací provedené výchozí zapnutí. Používá reportedMonitoringState a automatické zapnutí; nic nečte z tokenového úložiště.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-05a0afe3c93a2b00"></a>
### `BackgroundCgmService.reportedMonitoringState`

**ID:** `SYMBOL-05a0afe3c93a2b00` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:649`

```dart
static bool? reportedMonitoringState(SharedPreferences prefs)
```

Oddělí neznámé rozhodnutí od uloženého vypnutí/zapnutí pro provozní tep.

**Vstupy, výsledek, účinky a meze:** Předané prefs vrátí null při chybějícím klíči, jinak isMonitoringOn tedyfalse/true. Null se zde nesloučí sfalse. Volá _bgSendHeartbeat; tato metoda sama nic neodesílá a ani true nepotvrzuje běh procesu nebo čerstvá měření.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-b553f65288ca7451"></a>
### `BackgroundCgmService.reportedCgmSourceConnected`

**ID:** `SYMBOL-b553f65288ca7451` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:664`

```dart
static bool? reportedCgmSourceConnected(SharedPreferences prefs)
```

Vrátí doložený příznak chybějícího živého zdroje nebo neznámý stav.

**Vstupy, výsledek, účinky a meze:** Předané prefs: jakýkoli int u PrefKeys.cgmNoLiveSourceAt znamenáfalse, absence null. Nikdy nevracítrue a neporovnává stáří značky ani současný stav senzoru; i0/záporný/budoucí int má stejnou větev. Volá _bgSendHeartbeat. Nečte secure storage, API či skutečný hardware; přítomnost/absence tohoto zrcadla není kompletní detektor živosti.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-09da91f1a1a2c274"></a>
### `BackgroundCgmService.isEnabled`

**ID:** `SYMBOL-09da91f1a1a2c274` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:690`

```dart
static Future<bool> isEnabled()
```

Načte kanonickou runtime volbu pro panel Nastavení.

**Vstupy, výsledek, účinky a meze:** Async bez parametrů získá SharedPreferences, provede reload a vrátí isMonitoringOn. Jakoukoli zachycenou výjimku mění nafalse; nerozlišuje tak chybu čtení od vypnutí. Nevolá plugin isRunning. Používá panel monitorování; samotná odpověď neprokazuje fyzický běh služby.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-01b1eaf897bfba0f"></a>
### `BackgroundCgmService.shouldEnableByDefault`

**ID:** `SYMBOL-01b1eaf897bfba0f` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:707`

```dart
static bool shouldEnableByDefault(
    SharedPreferences prefs, {
    required bool hasSession,
  })
```

Rozhodne, zda lze poprvé automaticky zapnout monitorování.

**Vstupy, výsledek, účinky a meze:** Vstupy prefs a povinný hasSession bool. Existence rozhodnutí vracífalse dříve než další logika; jinak defaultEnabled&&hasSession. Žádné čtení tokenu, zápis nebo start. Používá enableByDefaultIfUndecided; tato čistá podmínka neudělí oprávnění ani neověří validitu skutečné session.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-385ba0e991db132c"></a>
### `BackgroundCgmService.enableByDefaultIfUndecided`

**ID:** `SYMBOL-385ba0e991db132c` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:729`

```dart
static Future<bool> enableByDefaultIfUndecided()
```

Zkusí první automatické zapnutí po dostupné session.

**Vstupy, výsledek, účinky a meze:** Získá/reloadne prefs; při existujícím rozhodnutí ihnedfalse bez tokenového helperu. Jinak vyžádá _loadBackendAccessToken a bere nenull jako hasSession; po čistém rozhodnutí awaitstartService atrue. Výjimky zachytí a vrátífalse, ale nevrátí již provedené zápisy startu. True znamená dokončené volání této větve, ne potvrzený Dartcyklus nebo nativní running. Volají initialize a autentizační dokončení; dvě souběžná nerozhodnutá volání nemají atomický zámek. Skutečný loader zde nebyl vykonaný, má explicitní RAM poskytovatel.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-889dedf845f692bc"></a>
### `BackgroundCgmService._registerFallbackWork`

**ID:** `SYMBOL-889dedf845f692bc` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1328`

```dart
static Future<void> _registerFallbackWork()
```

Požádá WorkManager o periodickou síťovou pojistku.

**Vstupy, výsledek, účinky a meze:** Bez vstupů předá jména glucobite-cgm-fallback/cgmFallbackSync, frequency15min, policykeep a networkconnected. Nic v těle nepotvrzuje vykonání úlohy po přesně 15minutách; chyby se propagují. Volá startService uvnitř catch. V testech pouze záznam těchto argumentů, nikoli skutečný plánovač.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-5062fc81f63f946a"></a>
### `BackgroundCgmService.startService`

**ID:** `SYMBOL-5062fc81f63f946a` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1339`

```dart
static Future<void> startService()
```

Uloží zapnutí a požádá nativní službu i pojistky o běh.

**Vstupy, výsledek, účinky a meze:** Po získání prefs zapíše prefKeyEnabled=true. V jednom try odstraní pushHwm a pushFullAt; chyba první může přeskočit druhé odstranění, chyba se ignoruje. AwaitnativnístartService bez kontroly jeho bool návratu, potom watchdogheartbeat a v catch chráněné _registerFallbackWork. Neověřuje isRunning ani nečeká na nový cyklus/data. Chyba prefs či nativního startu může propagovat s již uloženým true. Skutečný watchdog vlastní chyby zachytává; jeho úspěšný návrat není důkaz naplánování. Volají UI, výchozí zapnutí a obnovení po loginu; žádná přímá matematická změna nebo nové ověření session.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-dd5691e2a2fea19a"></a>
### `BackgroundCgmService.stopService`

**ID:** `SYMBOL-dd5691e2a2fea19a` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1365`

```dart
static Future<void> stopService({bool vypnulUzivatel = false})
```

Uloží vypnutí a odešle požadavek zastavení s rozlišením vůle uživatele.

**Vstupy, výsledek, účinky a meze:** Volitelný vypnulUzivatel defaultfalse. Zapíše prefKeyEnabled=false, invokeservice stopService bez awaitpotvrzení. Jen při true volá watchdogdisarm; jinak jej ponechá. Zrušení WorkManager jména je v samostatném catch. Nevrací potvrzení, že proces už skončil; chyby prefs/invoke mohou po uloženém false přeskočit další kroky. Konkrétní watchdog své chyby zachytává, úspěch jeho zrušení není tímto tělem dokázaný. UI předávátrue, podpůrné odhlašovací cesty podle důvodu.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-4e489e5b8c2ca7b8"></a>
### `BackgroundCgmService.rememberEnabledAndStop`

**ID:** `SYMBOL-4e489e5b8c2ca7b8` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1415`

```dart
static Future<void> rememberEnabledAndStop({
    bool vypnulUzivatel = false,
  })
```

Zapamatuje požadované zapnutí pro další login a pak monitorování zastaví.

**Vstupy, výsledek, účinky a meze:** Volitelný vypnulUzivatel defaultfalse předá stopService. Před zastavením uloží prefKeyReenableAfterLogin podle isEnabledIn, takže nerozhodnutý stav si pamatuje jako true. Zápis vlajky může přetrvat i po pozdějším selhání stopu; není transakce ani kontrola session. Spolupracuje s reenableIfWasEnabled a úklidem při změně účtu.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-60803a16080123f4"></a>
### `BackgroundCgmService.reenableIfWasEnabled`

**ID:** `SYMBOL-60803a16080123f4` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1434`

```dart
static Future<void> reenableIfWasEnabled()
```

Obnoví požadované monitorování podle uložené přihlašovací vlajky.

**Vstupy, výsledek, účinky a meze:** Získá prefs; při chybějícím/false prefKeyReenableAfterLogin nic nedělá. Při true nejprve vlajku odstraní a až potom awaitstartService. Výjimku nechytá a při chybě startu už může být vlajka spotřebovaná. Sama nečte token a spoléhá na pořadí autentizačního volajícího; úklid účtu musí odlišit rozhodnutí předchozího člověka. Neprokazuje nový cyklus.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-5be9d63669f1a016"></a>
### `BackgroundCgmService.isRunning`

**ID:** `SYMBOL-5be9d63669f1a016` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1444`

```dart
static Future<bool> isRunning()
```

Předá dotaz na běh nativní služby pluginu.

**Vstupy, výsledek, účinky a meze:** Async bez parametrů vytvoří FlutterBackgroundService a vrátí jeho isRunning. Bez kontroly preference, oprávnění, Dartcyklu nebo dat a bez vlastního catch. Volá UI a ochranné cesty; true není potvrzení, že se opravdu získává a vyhodnocuje CGM.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-a47269f5916e1ec0"></a>
### `BackgroundCgmService.getHighThreshold`

**ID:** `SYMBOL-a47269f5916e1ec0` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1450`

```dart
static Future<double> getHighThreshold()
```

Načte hodnotu vysokého prahu vmmol/l.

**Vstupy, výsledek, účinky a meze:** Bez parametrů získá prefs a čte PrefKeys.notifHighThreshold, pak _prefKeyHighThreshold, nakonec kanonický default 10,0mmol/l. Známá 0se nezahodí; nepoužívá reload, validaci rozsahu ani catch. Jde o preference a kompatibilní fallback, ne nové měření nebo kontrolu vhodnosti prahu. Používá nastavení a další servisní volající; chyby úložiště mohou propagovat.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-5bf47ea12796bce4"></a>
### `BackgroundCgmService.setHighThreshold`

**ID:** `SYMBOL-5bf47ea12796bce4` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1460`

```dart
static Future<void> setHighThreshold(double value)
```

Zapíše kanonický vysoký práh vmmol/l.

**Vstupy, výsledek, účinky a meze:** Vstup value double se předá prefs.setDouble(PrefKeys.notifHighThreshold). Legacy klíč se nepřepisuje, nenastává kontrola finiteness/rozsahu nebo vzájemného pořadí prahů. Awaitdokončení zápisu nezkoumá jeho bool; chyby mohou propagovat. Nevytváří okamžitý alarm ani neobnoví stav služby. Omezení UI jsou samostatná vrstva.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-e6e76eb33adb7ccd"></a>
### `BackgroundCgmService.getLowThreshold`

**ID:** `SYMBOL-e6e76eb33adb7ccd` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1465`

```dart
static Future<double> getLowThreshold()
```

Načte hodnotu nízkého prahu vmmol/l.

**Vstupy, výsledek, účinky a meze:** Bez parametrů získá prefs a čte PrefKeys.notifLowThreshold, pak _prefKeyLowThreshold, nakonec kanonický default 3,9mmol/l. Známá 0se nezahodí; nepoužívá reload, validaci rozsahu ani catch. Jde o preference a kompatibilní fallback, ne nové měření nebo kontrolu vhodnosti prahu. Používá nastavení a další servisní volající; chyby úložiště mohou propagovat.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-960b54e4e1dd9728"></a>
### `BackgroundCgmService.setLowThreshold`

**ID:** `SYMBOL-960b54e4e1dd9728` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1472`

```dart
static Future<void> setLowThreshold(double value)
```

Zapíše kanonický nízký práh vmmol/l.

**Vstupy, výsledek, účinky a meze:** Vstup value double se předá prefs.setDouble(PrefKeys.notifLowThreshold). Legacy klíč se nepřepisuje, nenastává kontrola finiteness/rozsahu nebo vzájemného pořadí prahů. Awaitdokončení zápisu nezkoumá jeho bool; chyby mohou propagovat. Nevytváří okamžitý alarm ani neobnoví stav služby. Omezení UI jsou samostatná vrstva.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-5d2104a077bebffe"></a>
### `BackgroundCgmService.isSignalLossEnabled`

**ID:** `SYMBOL-5d2104a077bebffe` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1477`

```dart
static Future<bool> isSignalLossEnabled()
```

Načte zapnutí hlášení ztráty signálu s kompatibilním fallbackem.

**Vstupy, výsledek, účinky a meze:** Z prefs čte kanonické PrefKeys.notifSignalLossEnabled, pak legacy _prefKeySignalLossEnabled, nakonec true. Známéfalse má přednost; bez reloadu/catch nebo kontroly posledního měření. Je to zapnutí pravidla, nikoli důkaz, že signál právě přichází či oznámení bylo doručené.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

<a id="symbol-a096397113b330ca"></a>
### `BackgroundCgmService.setSignalLossEnabled`

**ID:** `SYMBOL-a096397113b330ca` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1484`

```dart
static Future<void> setSignalLossEnabled(bool value)
```

Zapíše kanonické zapnutí pravidla ztráty signálu.

**Vstupy, výsledek, účinky a meze:** Bool value se předá prefs.setBool(PrefKeys.notifSignalLossEnabled). Legacy klíč zůstane, bool výsledek zápisu se nezkoumá, výjimky se nechytají. Nemění délku prahu, nerozběhne senzor a nezaručí vydání upozornění.

**Souvislosti:** [Pořadí operací a chybové větve](../../technika/cgm-monitoring-rizeni.md), [odlišení procesů a dat](../../technika/stav-monitorovani-na-pozadi.md), [přesné důkazy](../../vyvoj/overeni-dokumentace.md#overeni-cgm-monitoring-rizeni-20261023).

