# Reference mobilu: životní cyklus CGM

[Výklad](../../technika/cgm-zivotni-cyklus.md) · [Index](../README.md) · [Platnost](../../zmeny/vydani.md)

Deset definic. Tři původní řídicí těla a jejich pět callbacků mají izolované vykonání s RAM hranicemi. Typ a prázdný soukromý konstruktor jsou posouzené ze zdroje. Pojmenované události u callbacků odlišují význam od pořadového AST označení. Umístění karet odpovídá APK 1.46.0+60, APK 1.46.2+62 nainstalovanému 17. 11. 2026 a současnému kódu repozitáře (ve vydaném APK 1.41.0+55 jsou tytéž definice o 1 až 50 řádků výš); karty s tělem shodným s revizí `acea272d` mají jen novou pozici, karta třídy popisuje i její současné členy.

<a id="symbol-573fdd01bb053641"></a>
## `cgmWorkmanagerDispatcher`

**ID:** `SYMBOL-573fdd01bb053641` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:99`

```dart
void cgmWorkmanagerDispatcher()
```

Zaregistruje obsluhu záložní úlohy WorkManageru.

**Vstupy, výsledek, účinky a meze:** Vstupní funkce s vm:entry-point předá executeTask jediný async callback. Sama nespouští CGM sync, nevytváří periodický job a nevybírá task podle názvu. Běžné úlohy registruje samostatný _registerFallbackWork. Runtime test vykonal původní registraci do RAM rozhraní a pak ručně registrovanou obsluhu, nikoli OS scheduler.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-7d04fafe1e0c3ea0"></a>
## `cgmWorkmanagerDispatcher.@executeTask:1`

**ID:** `SYMBOL-7d04fafe1e0c3ea0` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:101`

**Pojmenovaná událost:** `workmanager.handleRegisteredJob`.

```dart
(taskName, inputData)
```

Obslouží skutečné vyvolání záložní úlohy s kontrolou tepu služby.

**Vstupy, výsledek, účinky a meze:** Událost workmanager.handleRegisteredJob přebírá taskName/inputData, ale aktuální tělo je nevyužívá. Nejprve registruje pluginy a označí cestu wm. Uvnitř try získá prefs, kontroluje isMonitoringOn ještě PŘED reloadem; false/chybějící rozhodnutí vrátí true. Po reloadu čte pouze FGS cycle ISO; chybějící/neparsovatelný nebo rozdíl>11min vyvolá full fetch. Čerstvý i budoucí čas fetch přeskočí. Potom v oddělených try spustí signal-loss a zkusí restart FGS, pokud isRunning je false. Vnější catch také končí true; true proto znamená návrat obsluhy, ne dostupná CGM data. Registrace pluginů stojí před tímto try a její výjimka nemá tuto ochranu. Zapnutí se po reloadu neopakuje: nově false může ještě vést k volání fetch/start hranice, zatímco stará cachefalse skončí bez reloadu. Throwingfetch/alarm fixture je pouze strukturální hranice; skutečné helpery mají vlastní catch.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-551143cb107a1c48"></a>
## `BackgroundCgmService`

**ID:** `SYMBOL-551143cb107a1c48` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:534` (repozitář)

```dart
class BackgroundCgmService
```

Sdružuje statické služby, stav a izolačně dostupné cesty CGM pozadí.

**Vstupy, výsledek, účinky a meze:** Třída má vm:entry-point i vlastní anotovanou metodu _onStart kvůli nativnímu vstupu. Drží kanály, konstanty, pluginy, per-isolate stav, lifecycle, přístup, přenos, výběr řad, alarmy, připomínky a provozní tep. Ve vydaném APK 1.41.0+55 (řádky 533–6303, proti revizi `acea272d` posunuté a rozšířené) navíc obsahuje krok, podnět a push Syai, typ výsledku obnovy s bránou čtení bez tokenu, kontrolu změny účtu, rezervaci se značkou doběhnutí a hysterezi oznámení 41; konstanta adresy `bg_backend_url` uvnitř třídy už není, cesty pozadí čtou adresu ze zrcadla `ServerConfig`. Totéž má APK 1.46.0+60, vydaná APK 1.46.1+61 a 1.46.2+62 (1.46.2+62 nainstalované 17. 11. 2026; řádky 534–6588) a současný kód repozitáře (řádky 534–6589); třída v nich navíc obsahuje přímé čtení Dexcom Share na pozadí (R1-C, `488b56866`, poprvé ve vydaném APK 1.43.0+57, je i ve vydaném APK 1.44.0+58) a další pozdější změny. APK 1.46.0+60 a pozdější kód (od `9b636bf08`, tedy i APK 1.46.1+61 a 1.46.2+62) se ve třídě liší jen dvěma texty výzvy k přihlášení; kód od `8f1f03814` (APK 1.47.0+63, sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) navíc jen komentáři, viz níže. UI, FGS a WorkManager používají vybrané statické vstupy; per-isolate statiky nejsou sdílený atomický stav. Anotace v současném zdroji neprokazuje správné tree-shaking sestavení, spuštěný isolate nebo noční doručování. Tato karta je zdrojové vlastnictví typu, nikoli vykonání celé třídy nebo všech závislostí; jednotlivé metody mají vlastní důkazy.

**Změna v repozitáři (B1):** Od 12. 11. 2026 bylo u majitele nainstalované APK 1.46.0+60 (předtím 1.44.0+58), od 16. 11. 2026 APK 1.46.1+61 a 17. 11. 2026 APK 1.46.2+62. V repozitáři (commit `2aef011b2`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a ve vydaných APK 1.46.1+61 a 1.46.2+62 je třída na řádcích 534–6588 a navíc obsahuje konstanty `testLowAlarmNotificationId = 98`, `testLowAlarmHistoryType = test_alarm_low` a metodu [`sendTestLowAlarm`](cgm-tep-sestaveni.md#symbol-bb66dfb3b61acfea) (commit `f3ffe0f8f`). Prahy, vyhodnocení a ostré alarmy se tím v repozitáři nemění. Od commitu `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) se ve třídě v repozitáři mění jen dva texty oznámení 41 v `cgmDisconnectNotice` (Menu → Senzor místo Nastavení → Senzory); rozsah 534–6588 zůstává. Commit `8f1f03814` (APK 1.47.0+63, sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) mění ve třídě jen komentáře: poznámku TODO O-04 u klíčů provozního snímku nahrazuje poznámka, že snímek se posílá na server jako provozní tep z `_bgFlushTelemetry`, a komentář u odeslání tepu na ni odkazuje jako na bývalé TODO. Třída proto v repozitáři končí na řádku 6589, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 na řádku 6588 s původními komentáři; členové, větve, prahy ani alarmy se nemění.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-a353dc9667354656"></a>
## `BackgroundCgmService._`

**ID:** `SYMBOL-a353dc9667354656` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:536`

```dart
BackgroundCgmService._()
```

Brání běžnému vytváření instance statického nástrojového typu.

**Vstupy, výsledek, účinky a meze:** Soukromý bezparametrový konstruktor má prázdné tělo; nezakládá plugin, timer, úložiště ani službu. Funkce se používají staticky. Karta je zdrojový přezkum skutečného deklarovaného konstruktoru; neoznačuje částečný nosič metod za vytvoření celé produkční třídy.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-a6c26d2ad2e0d585"></a>
## `BackgroundCgmService.initialize`

**ID:** `SYMBOL-a6c26d2ad2e0d585` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:844`

```dart
static Future<void> initialize()
```

Připraví notifikace, službu, pojistky a počáteční připomínky.

**Vstupy, výsledek, účinky a meze:** Bez vstupu nejprve inicializuje plugin s oběma callbacky klepnutí a na Androidu postupně založí 12 kanálů. Pak čeká na configure Android specialUse/foreground/autoStartfalse/boottrue/ID888 a iOSautostartfalse. Bool configure nevyhodnotí. DND refresh+cache má samostatný catch. enableByDefaultIfUndecided následuje mimo tento catch a jeho chyba může zbytek initialize ukončit. Další samostatně chráněné části kontrolují restart podle prefsreload, inicializují WM+fallbackjob, dorovnají plánované notifikace a pending pizza/cartridge/dose/appointment/supply. Dorovnání je před pending akcemi. Nakonec unawaited údržba a nový 24h timer; vlastní onceguard/uchovaný handle zde není. Časná chyba notifikační inicializace/kanálu/configure se propaguje; main celý initialize zachytí a aplikace může běžet dále bez dokončeného pozadí. RAM konfigurace neprokazuje nativní realizaci.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-e0f048ffe408ba76"></a>
## `BackgroundCgmService.initialize.@periodic:1`

**ID:** `SYMBOL-e0f048ffe408ba76` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1129`

**Pojmenovaná událost:** `initialize.dailyMaintenanceTick`.

```dart
(_)
```

Při ticku 24hodinového časovače vyvolá údržbu Garmin přístupu.

**Vstupy, výsledek, účinky a meze:** Událost initialize.dailyMaintenanceTick ignoruje Timer a spustí _runDailyMaintenance bez čekání. Časovač vzniká na konci initialize; není perzistentní denní OS úloha a tato větev nezískává CGM. Test ručně vyvolal původní callback přes RAM Timer. Samotná údržba má vlastní catch; neznamená to záruku nepřerušeného běhu procesu.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-7b493271ba80fea2"></a>
## `BackgroundCgmService._onStart`

**ID:** `SYMBOL-7b493271ba80fea2` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1491`

```dart
static void _onStart(ServiceInstance service)
```

Vstoupí do FGS isolatu, zkontroluje zapnutí a připraví oba provozní ticky.

**Vstupy, výsledek, účinky a meze:** Je anotovaná static void async metoda s ServiceInstance. Registruje pluginy, nastaví _cyclePath=fgs a nejprve poslouchá stopService. Potom získá/reloadne prefs. Při nepotvrzeném zapnutí sundá watchdog, požádá stopSelf a vrátí se bez fetch/timerů. Výjimka v tomto guardtry se ale potlačí a pokračuje v nastavení; unknown tedy zde není totéž co přečtené false. Při pokračování spustí unawaited sync, zaregistruje5min sync timer a60s timer informací/alarmů/zotavení. Nevrací Future, které by volající mohl awaitnout jako dokončený startup. Neobsahuje vlastní onceguard ani uchované handles pro rušení timerů; skutečný zánik isolatu je mimo tento zdrojový důkaz.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-912696774bd34236"></a>
## `BackgroundCgmService._onStart.@listen:1`

**ID:** `SYMBOL-912696774bd34236` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1500`

**Pojmenovaná událost:** `foreground.stopRequested`.

```dart
(_)
```

Předá zprávu stopService požadavku na ukončení instance.

**Vstupy, výsledek, účinky a meze:** Událost foreground.stopRequested ignoruje obsah streamu, volá service.stopSelf bez čekání a zapíše debug text. Nemění sama uložené zapnutí, neruší zde watchdog ani jednotlivé Timer handles. Nejde o potvrzené ukončení procesu. Runtime test zaznamenal volání na RAM instanci; skutečná práce pluginu a zánik isolatu jsou další vrstva.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-4c340f0e07c0f23f"></a>
## `BackgroundCgmService._onStart.@periodic:1`

**ID:** `SYMBOL-4c340f0e07c0f23f` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1530`

**Pojmenovaná událost:** `foreground.fetchTick`.

```dart
(_)
```

Při 5minutovém ticku vyvolá úplnou synchronizaci bez čekání.

**Vstupy, výsledek, účinky a meze:** Událost foreground.fetchTick ignoruje Timer, volá unawaited(_bgSyncCGM) a má synchronní try/catch. Ten sám nečeká na pozdější Future chyby; původní _bgSyncCGM má vlastní vnější ochranu. Překrývající se ticky omezuje až sync lease. Tato obsluha nepřidává ověření zapnutí, úspěšného měření nebo žádný nový výpočet glykémie. Ručně spuštěný callback dokládá volání, nikoli přesnost či dodržení intervalu v Androidu.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-e2f238f8271bd986"></a>
## `BackgroundCgmService._onStart.@periodic:2`

**ID:** `SYMBOL-e2f238f8271bd986` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1540`

**Pojmenovaná událost:** `foreground.alarmAndRecoveryTick`.

```dart
(_)
```

Spojí minutovou kontrolu signálu s náhradou zmeškaného CGM ticku.

**Vstupy, výsledek, účinky a meze:** Událost foreground.alarmAndRecoveryTick má async try/catch. Je-li ServiceInstance Android a ještě nebyl _fgNotifShown, čeká na isForegroundService; při true vyvolá setForegroundNotificationInfo a nastaví marker, ale nečeká na výsledek tohoto set volání. Následně await _checkAlarms. Až potom spustí unawaited sync, je-li _lastBgSyncAttempt null nebo starší než 5min přísně; budoucí čas se tu zvlášť neopravuje. Předchozí chyba může zotavení v tomto ticku přeskočit. Čas pokusu mění až vlastní sync po získání lease; počet ticků tedy není počet měření. Původní alarmhelper své běžné chyby chytá, úmyslně throwingfixture vymezuje pouze strukturální hranici.

**Souvislosti:** [Inicializace, obě smyčky a záložní brána](../../technika/cgm-zivotni-cyklus.md), [uložené řízení](../../technika/cgm-monitoring-rizeni.md), [připomínky](../../technika/cgm-pripominky-a-kontroly.md).
