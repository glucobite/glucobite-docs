# Reference připomínek termínů, tlaku, per a senzorů

[Kontext a životní cyklus](../../technika/pripominky-zivotni-cyklus.md) · [Společná fronta](fronta-planovanych-oznameni.md) · [Přesné budíky](presne-budiky.md)

Tento blok obsahuje 36 nových individuálních karet ze čtyř úplně přečtených služeb: 4 třídy, 4 konstruktory, 24 metod, 2 lokální funkce a 2 callbacky. Vlastní getter ani enum v tomto scope není. Všechna původní ID se zachovávají, existující karta nebo alias pro tyto definice nebyl nalezen. Společné závislosti již popis mají a znovu se nezapočítávají.

Stav k 24. říjnu 2026: celé čtyři zdroje a skutečné návaznosti staticky přečteny, úzká syntax analýza 36 definic bez diagnostiky. Žádné tělo aplikace, test, SQL, prefs, HTTP, notifikace nebo nativní permission požadavek se nově nevykonal. Přesné SHA, rozsahy a data Git patří do pracovní evidence.

| Již popsaná závislost | Autoritativní karta |
|---|---|
| `NotificationCenter.tapTargetFor` | [Původní karta](prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c) |
| `handleNotificationTap` | [Původní karta](oznameni-po-jidle.md#symbol-8c3f75cbf0557847) |
| `_zpracujStareTlacitko` | [Původní karta](oznameni-po-jidle.md#symbol-c4aaf0c357537e7c) |
| `NotificationSpec` | [Původní karta](presne-budiky.md#symbol-948894aeee2b8e12) |
| `NotificationGateway` | [Původní karta](presne-budiky.md#symbol-d47b73df494c05db) |
| `NotificationCenter.record` | [Původní karta](historie-a-klepnuti.md#symbol-46fdd28872f11bc3) |
| `ScheduledNotificationQueue.enqueue` | [Původní karta](fronta-planovanych-oznameni.md#symbol-490d1e899fb4a518) |
| `ScheduledNotificationQueue.cancel` | [Původní karta](fronta-planovanych-oznameni.md#symbol-ebde9e83f21ea23d) |
| `ScheduledNotificationQueue.isQueuedFor` | [Původní karta](fronta-planovanych-oznameni.md#symbol-81753bc94e0fda90) |

<a id="symbol-da5a9c5d919db147"></a>
### `AppointmentReminderService`

**ID:** `SYMBOL-da5a9c5d919db147` · **Druh:** class · **Deklarace:** `mobile/lib/core/services/appointment_reminder_service.dart:21`

```dart
class AppointmentReminderService
```

Připravuje dvě informační připomínky uloženého termínu kontroly u lékaře.

**Vstupy:** Lokální mirror UserSettings.nextAppointmentAt a jazyk; plugin pro rušení; sdílená ScheduledNotificationQueue.

**Výstup:** Dva možné budoucí plány ID 50 a 51 v kanálu appointment_reminder, nebo jejich zrušení.

**Postup:** Pro termín odečte Duration 14 dnů a 2 dnů. Každý přísně budoucí práh zařadí; ostatní zruší. Bez termínu ruší obě ID.

**Vedlejší účinky:** Čte nastavení, mění prefs frontu a nepřímo OS budíky; nezobrazuje oznámení přímo.

**Chyby a meze:** Nemá vlastní catch ani kontrolu oprávnění nebo účtové generace. Naplánování není doklad doručení; předaný plugin se používá jen při rušení.

**Volající a návaznosti:** BackgroundCgmService.initialize, profil, wizard termínu a úvodní refresh DashboardBloc.

**Čas a souběh:** Nemá vlastní timer, stream ani opakující se OS plán. Vždy znovu vychází z mirroru; doručení řeší společná fronta a scheduler.

<a id="symbol-d9787614d92e788a"></a>
### `AppointmentReminderService.new`

**ID:** `SYMBOL-d9787614d92e788a` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/appointment_reminder_service.dart:31`

```dart
AppointmentReminderService({FlutterLocalNotificationsPlugin? plugin})
      : _plugin = plugin ?? FlutterLocalNotificationsPlugin()
```

Uloží plugin potřebný pro případné zrušení starého oznámení kontroly.

**Vstupy:** Volitelný FlutterLocalNotificationsPlugin plugin.

**Výstup:** Nová instance s předaným nebo výchozím pluginem.

**Postup:** Null nahradí FlutterLocalNotificationsPlugin(); žádné termíny při konstrukci nečte.

**Vedlejší účinky:** Pouze sestavení závislosti, bez initialize, permission request nebo plánování.

**Chyby a meze:** Předaný plugin není předán do enqueue; samotné plánování používá výchozí cestu sdílené fronty.

**Volající a návaznosti:** Krátkodobé instance ve startupu, profilu, wizardu a DashboardBloc.

**Čas a souběh:** Služba nevlastní životnost sdílené fronty a nemá dispose.

<a id="symbol-7e275ac739a5388a"></a>
### `AppointmentReminderService.checkAndReschedule`

**ID:** `SYMBOL-7e275ac739a5388a` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/appointment_reminder_service.dart:36`

```dart
Future<void> checkAndReschedule()
```

Aktualizuje obě připomínky podle aktuálního termínu a jazyka.

**Vstupy:** DI UserSettingsService; nullable termín a jazyk cs/en/sk; nynější čas zařízení.

**Výstup:** Future\<void>; změněná dvojice plánů 50/51.

**Postup:** Bez termínu await cancelReminders a konec. Jazyk mimo cs/en/sk přepne na cs. Spočítá appt−Duration(days:14) a appt−Duration(days:2); pro každý isAfter(now) enqueue s lokalizovaným titulkem/tělem, default důležitostí a bez vibrací, jinak cancel.

**Vedlejší účinky:** Čtení mirroru, sekvenční zápisy fronty, nasazení nebo zrušení OS budíků a provozní log.

**Chyby a meze:** Bez catch; první selhání může zabránit aktualizaci druhého ID. Není isQueuedFor guard, při opakovaném refreshi i shodný budoucí termín znovu zařadí. Minulý práh může zrušit i již zobrazenou tile.

**Volající a návaznosti:** ProfilePage:289 po await setNextAppointmentAt; appointment_step:68/91; background initialize:1085; DashboardBloc:324 unawaited.

**Čas a souběh:** Odečítá pevné bloky 24 h, ne lokální kalendářní datum bez posunu při DST. Rovnost s now už ruší. Návrat aplikace neznamená automatické opakování lékařské kontroly.

<a id="symbol-cad9559828ba72de"></a>
### `AppointmentReminderService.cancelReminders`

**ID:** `SYMBOL-cad9559828ba72de` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/appointment_reminder_service.dart:97`

```dart
Future<void> cancelReminders()
```

Odstraní oba plány a zobrazená oznámení termínu kontroly.

**Vstupy:** Pevná ID 50 a 51, uložený plugin.

**Výstup:** Future\<void> po obou cancel.

**Postup:** Sekvenčně volá ScheduledNotificationQueue.cancel(50, plugin) a cancel(51, plugin); pak log.

**Vedlejší účinky:** Mazání fronty, armed/fired/claim značek a plugin cancel přes sdílenou službu.

**Chyby a meze:** Bez catch; chyba prvního cancel přeruší druhý. Nevymaže termín v profilu ani historii notifikací.

**Volající a návaznosti:** checkAndReschedule při null termínu; úklid účtu používá stejná ID přímo přes frontu.

**Čas a souběh:** Rušení je vedlejší účinek pro konkrétní dvě ID, ne vypnutí všech notifikací.

<a id="symbol-307de4986f942340"></a>
### `BpReminderService`

**ID:** `SYMBOL-307de4986f942340` · **Druh:** class · **Deklarace:** `mobile/lib/core/services/bp_reminder_service.dart:19`

```dart
class BpReminderService
```

Obnovuje jeden budoucí plán připomínky měření krevního tlaku.

**Vstupy:** Preference zapnutí, intervalu a hodiny/minuty; poslední místní měření nebo uložená kotva zapnutí; optional gateway a loader.

**Výstup:** Nejvýše jeden plán ID 42 v kanálu bp_reminder nebo zrušení tohoto ID. Popis kanálu je ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (N11, `1d4fc0e26`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) „Pravidelná připomínka měření krevního tlaku“; starší APK 1.41.0+55 jej má bez diakritiky. Název kanálu měl diakritiku už dříve.

**Postup:** Při zapnutí udržuje kotvu a volá nextFireAt; shodný existující termín nerozepisuje znovu. Text sestaví bodyFor vzhledem k plánovanému fireAt.

**Vedlejší účinky:** Prefs, DAO čtení, společná fronta a nepřímé OS plánování; bez vlastního přímého show.

**Chyby a meze:** Chyba DAO se bere jako neznámé měření, ale chyby prefs a cancel se obecně nepolykají. Neurčuje zdravotně správný interval ani nevyhodnocuje naměřený tlak.

**Volající a návaznosti:** Nastavení notifikací a BackgroundCgmService.reconcileScheduledNotifications při startu/návratu.

**Čas a souběh:** Jde o obnovovaný jednorázový plán, ne samostatný intervalový timer. Vlastní účetní filtr ani generaci nemá; getLatest DAO také nepřidává userId.

<a id="symbol-3d4c4ef39090436a"></a>
### `BpReminderService.new`

**ID:** `SYMBOL-3d4c4ef39090436a` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/bp_reminder_service.dart:35`

```dart
BpReminderService({
    FlutterLocalNotificationsPlugin? plugin,
    NotificationGateway? gateway,
    Future<DateTime?> Function()? lastMeasurementLoader,
  })  : _plugin = plugin ?? FlutterLocalNotificationsPlugin(),
        _gateway = gateway,
        _lastMeasurementLoader = lastMeasurementLoader
```

Připojí plánovači tlaku plugin a volitelné švy pro doručení a poslední měření.

**Vstupy:** Optional plugin, NotificationGateway gateway a Future<DateTime?> Function() lastMeasurementLoader.

**Výstup:** Instance s uloženými třemi referencemi.

**Postup:** Plugin null nahradí novým pluginem; gateway a loader nechá nullable pro pozdější fallback.

**Vedlejší účinky:** Žádné čtení DB/prefs, žádný plán ani zobrazení.

**Chyby a meze:** Předaný gateway má při cancel přednost před pluginem; loader obchází standardní DAO, a může sám selhat.

**Volající a návaznosti:** NotificationsPage a background reconcile tvoří výchozí instanci; testové zdroje mohou dodat švy.

**Čas a souběh:** Konstruktor nezachycuje now ani účet; ty se berou při pozdějším volání.

<a id="symbol-a6f8d42ce593adc6"></a>
### `BpReminderService.nextFireAt`

**ID:** `SYMBOL-a6f8d42ce593adc6` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/bp_reminder_service.dart:51`

```dart
static DateTime nextFireAt({
    required DateTime? lastMeasurement,
    required DateTime? enabledAt,
    required DateTime now,
    required int intervalDays,
    required int hour,
    required int minute,
  })
```

Spočítá nejbližší budoucí termín tlaku s prioritou posledního měření a pevné kotvy zapnutí.

**Vstupy:** Nullable lastMeasurement a enabledAt, required now, intervalDays, hour a minute.

**Výstup:** Lokální DateTime vypočteného termínu.

**Postup:** anchor=lastMeasurement??enabledAt??now. Vytvoří DateTime(anchor.year, month, day+intervalDays, hour, minute). Je-li přísně po now, vrátí jej. Jinak zkusí dnešní nastavený čas a poté zítřejší.

**Vedlejší účinky:** Čistý výpočet; bez prefs, DAO nebo scheduleru.

**Chyby a meze:** Nevaliduje interval ani hodinu/minutu; DateTime normalizuje přetečení. Nejde o přičítání intervalu od každého refresh now. Budoucí poslední měření může posunout termín daleko dopředu.

**Volající a návaznosti:** checkAndReschedule po načtení kotvy a posledního měření.

**Čas a souběh:** Rovnost due nebo dnešní hodiny s now se už přeskočí. Skládá lokální kalendářní datum, proto není totožný s Duration(days:intervalDays) při změně pásma/DST.

<a id="symbol-d9ea2390d6a8216e"></a>
### `BpReminderService.bodyFor`

**ID:** `SYMBOL-d9ea2390d6a8216e` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/bp_reminder_service.dart:78`

```dart
static String bodyFor({
    required DateTime? lastMeasurement,
    required DateTime fireAt,
  })
```

Vytvoří současný text stáří posledního měření pro plánovaný termín připomínky.

**Vstupy:** Nullable lastMeasurement a required fireAt.

**Výstup:** Jeden ze čtyř textových tvarů v češtině: ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (N11, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) s diakritikou, ve starším APK 1.41.0+55 bez ní.

**Postup:** Null vrátí „Zatím nemáte žádné měření tlaku.“ Jinak vytvoří lokální půlnoci obou dat a vezme difference.inDays: ≤ 0 „Poslední měření bylo dnes.“, 1 „Poslední měření bylo včera.“, jinak „Poslední měření bylo před N dny.“ Starší APK 1.41.0+55 vrací tytéž věty bez diakritiky („Zatim nemate zadne mereni tlaku.“, „Posledni mereni bylo dnes.“ …).

**Vedlejší účinky:** Pouze formátování String.

**Chyby a meze:** Číslo není přesný počet kalendářních přechodů: rozdíl lokálních půlnocí může mít při DST 23 nebo 25 h a inDays se krátí. Budoucí měření spadne do větve dnes.

**Volající a návaznosti:** checkAndReschedule při enqueue ID 42.

**Čas a souběh:** Používá plánované fireAt dodané callerem, nikoli skutečný pozdější okamžik zobrazení. Fronta zde nemá lateBody variantu.

<a id="symbol-0e5345044de7e9ed"></a>
### `BpReminderService._loadLastMeasurement`

**ID:** `SYMBOL-0e5345044de7e9ed` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/bp_reminder_service.dart:99`

```dart
Future<DateTime?> _loadLastMeasurement()
```

Načte čas nejnovějšího nesmazaného lokálního měření tlaku nebo explicitního loaderu.

**Vstupy:** Nullable _lastMeasurementLoader, jinak DI BloodPressureDao.

**Výstup:** Future<DateTime?> timestamp nebo null.

**Postup:** Pokud existuje loader, vrátí jeho Future. Jinak await getLatest a vezme latest?.timestamp; DAO filtruje syncStatus mimo deleted, řadí timestamp sestupně a limituje 1.

**Vedlejší účinky:** DAO nebo delegované IO loaderu.

**Chyby a meze:** Bez vlastního catch; chybu až caller převádí na neznámé měření. DAO nemá zde čtený userId ani časový filtr.

**Volající a návaznosti:** checkAndReschedule v lokálním try/catch pro získání lastDate.

**Čas a souběh:** Snapshot nejvyššího timestamp, nikoli čas vložení nebo poslední dokončené synchronizace.

<a id="symbol-f6154b2fc431f79c"></a>
### `BpReminderService.checkAndReschedule`

**ID:** `SYMBOL-f6154b2fc431f79c` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/bp_reminder_service.dart:108`

```dart
Future<void> checkAndReschedule({DateTime? now})
```

Použije nastavení tlaku k zachování nebo změně jednoho budoucího oznámení.

**Vstupy:** Optional now; prefs bp_reminder_enabled default false, interval default 14, hodina 8, minuta 0; enabledAt epoch ms; poslední měření.

**Výstup:** Future\<void>; zrušení, zachování nebo enqueue ID 42.

**Postup:** Vypnuto:remove enabledAt a await cancelReminders. Zapnuto:chybějící kotvu uloží jednou na at; načte interval a čas. Chybu loaderu změní na null. Spočítá nextFireAt; isQueuedFor stejného ID/epoch vrátí bez dalšího zápisu. Jinak v try enqueue s titulkem „🩺 Čas změřit tlak“ (starší APK 1.41.0+55 „🩺 Cas zmerit tlak“), tělem bodyFor, default důležitostí, bez vibrací a s optional gateway.

**Vedlejší účinky:** Čtení/zápis prefs, DAO, změna fronty a OS budíku; logy.

**Chyby a meze:** Catch obaluje pouze enqueue a jeho log, nikoli předchozí prefs/isQueuedFor/cancel. Guard porovnává ID a čas, nikoli obsah nebo skutečný OS budík; při shodě neopraví změněné tělo ani sám neprokáže nasazení. Po aktualizaci na současný kód repozitáře s diakritikou (N11) proto už zařazený plán se stejným termínem doručí starý titulek a text; nové znění dostane až plán s jiným termínem (FIND-D3-894).

**Volající a návaznosti:** NotificationsPage:732/755/777 po uložení přepínače, intervalu a času; background reconcile:5158.

**Čas a souběh:** Kotvu udržuje přes opakované refresh. Bez reload prefs v tomto těle a bez mutexu; souběžné volání není jedna transakce. Oprávnění k přesnému budíku a oznámením se zde nevyžadují.

<a id="symbol-08265a56c87fcfbc"></a>
### `BpReminderService.cancelReminders`

**ID:** `SYMBOL-08265a56c87fcfbc` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/bp_reminder_service.dart:175`

```dart
Future<void> cancelReminders()
```

Zruší jediné tlakové oznámení v obou doručovacích cestách.

**Vstupy:** ID 42, optional vlastní gateway a uložený plugin.

**Výstup:** Future\<void> po ScheduledNotificationQueue.cancel.

**Postup:** Předá notifId, plugin a gateway; brána má podle fronty přednost, poté loguje.

**Vedlejší účinky:** Odstranění plánované položky i příslušných značek a zobrazené tile.

**Chyby a meze:** Bez vlastního catch. Samotné volání nemění enabled flag, kotvu zapnutí, měření nebo historii.

**Volající a návaznosti:** checkAndReschedule při vypnuté preferenci; account cleanup ruší ID 42 přímo.

**Čas a souběh:** Rušení neznamená trvalé vypnutí: další check při stále true enabled může plán znovu založit.

<a id="symbol-17366367f1431fda"></a>
### `InsulinCartridgeReminderService`

**ID:** `SYMBOL-17366367f1431fda` · **Druh:** class · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:24`

```dart
class InsulinCartridgeReminderService
```

Upozorňuje na docházející náplň a dosažený počet vpichů jehly konkrétního pera.

**Vstupy:** Aktualizované PenConfig, UserSettings pro všechna pera, InsulinCartridgeService pro průměr a NotificationGateway.

**Výstup:** Okamžité informační notifikace a historie, per-pen cooldown značky, případný úklid starých akčních příznaků.

**Postup:** Náplň vyhodnocuje proti zbývajícím U, jehlu proti počtu vpichů. Obě větve respektují dřívější snooze a vlastní cooldown. Stará tlačítka nikdy nenulují náplň nebo jehlu; nová oznámení nemají akce.

**Vedlejší účinky:** Čte/zapisuje prefs a historii, gateway.show, při resetu ruší frontu i OS tile. Sama neodečítá inzulin ani nezapisuje výměnu.

**Chyby a meze:** Nemá vlastní předplatné, timer, permission nebo account-generation guard. hashCode modulo ID není jednoznačné mezi všemi pery; oddělené info ID 7011/7012 zase není per-pen.

**Volající a návaznosti:** DI singleton; NFC, ruční zápis, wizard pera, editace per, startup a návrat DashboardPage; legacy tap handler.

**Čas a souběh:** Cooldown 12 h náplně a 24 h jehly se vyhodnotí až při dalším vyvolání helperu. Bez takového calleru nedochází k automatickému periodickému opakování.

<a id="symbol-de60da8cded9a177"></a>
### `InsulinCartridgeReminderService.new`

**ID:** `SYMBOL-de60da8cded9a177` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:25`

```dart
InsulinCartridgeReminderService({
    required UserSettingsService settings,
    required InsulinCartridgeService cartridge,
    FlutterLocalNotificationsPlugin? plugin,
    NotificationGateway? gateway,
  })  : _settings = settings,
        _cartridge = cartridge,
        _gateway = gateway ?? PluginNotificationGateway(plugin)
```

Spojí upozornění pera s jeho nastavením, statistikou a bránou zobrazení.

**Vstupy:** Required settings a cartridge; optional plugin a NotificationGateway gateway.

**Výstup:** Instance se třemi final referencemi.

**Postup:** Uloží settings/cartridge; gateway použije předaný, jinak PluginNotificationGateway(plugin).

**Vedlejší účinky:** Konstrukce brány, bez čtení per, plánování nebo notifikační inicializace.

**Chyby a meze:** Při předaném gateway se plugin nepoužije. Konstruktor neověřuje oprávnění OS ani dostupnost nastavení.

**Volající a návaznosti:** injection.dart:279–285 registruje singleton ze sdílených služeb.

**Čas a souběh:** Nevlastní lifecycle UserSettings ani cartridge služby; žádný dispose zde není.

<a id="symbol-30c9544dc5b7d6e3"></a>
### `InsulinCartridgeReminderService.notifIdFor`

**ID:** `SYMBOL-30c9544dc5b7d6e3` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:88`

```dart
static int notifIdFor(String penId)
```

Odvodí ID aktuální notifikace náplně z identifikátoru pera.

**Vstupy:** String penId.

**Výstup:** int v rozsahu 4000–4999.

**Postup:** 4000 + (penId.hashCode % 1000).abs().

**Vedlejší účinky:** Čisté celočíselné mapování.

**Chyby a meze:** Modulo tisíc dovoluje kolize různých penId. Komentář stabilní není důkaz perzistentní jedinečné identity mezi všemi běhy/platformami; SDK obecný hashCode kontrakt takovou záruku nemá.

**Volající a návaznosti:** _show, resetForPen a úklid účtu při odvození notifikačních ID z per.

**Čas a souběh:** Výpočet nepoužívá účet ani UUID registry. Dvě kolidující ID mohou při show/cancel ovlivnit stejnou tile.

<a id="symbol-3da5441721e7260f"></a>
### `InsulinCartridgeReminderService.notifIdForNeedle`

**ID:** `SYMBOL-3da5441721e7260f` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:91`

```dart
static int notifIdForNeedle(String penId)
```

Odvodí ID upozornění jehly stejného pera v druhém pásmu.

**Vstupy:** String penId.

**Výstup:** int v rozsahu 5000–5999.

**Postup:** 5000 + (penId.hashCode % 1000).abs(); proti náplni má stejný zbytek a offset o 1000.

**Vedlejší účinky:** Pouze paměťový výpočet.

**Chyby a meze:** Rozdílný offset odděluje náplň a jehlu téhož pera, ne všechna různá pera navzájem. Žádná detekce kolize zde není.

**Volající a návaznosti:** _showNeedle, resetNeedleForPen a account cleanup.

**Čas a souběh:** Identita navazuje na hashCode, není časová instance nebo jedinečný záznam historie.

<a id="symbol-22bfaceaacf7eb99"></a>
### `InsulinCartridgeReminderService.evaluateAfterDose`

**ID:** `SYMBOL-22bfaceaacf7eb99` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:98`

```dart
Future<void> evaluateAfterDose(PenConfig pen)
```

Rozhodne, zda má aktuální stav náplně právě vyvolat upozornění.

**Vstupy:** PenConfig po aktualizaci; trackingEnabled, remainingU, lowThresholdU default 50 U; snooze/last-notif epoch ms.

**Výstup:** Future\<void>; no-op nebo await _show(pen).

**Postup:** Vypnuté tracking/null remaining/nad prahem vrátí. Jinak čte prefs; při nowMs<snoozeUntil vrátí. Je-li od poslední notifikace méně než 12 h, vrátí; jinak _show.

**Vedlejší účinky:** Čtení prefs a případné okamžité zobrazení/historie/cooldown zápis helperu.

**Chyby a meze:** Rovnost s prahem upozorní; rovnost s koncem snooze nebo 12 h už neblokuje. Prefs chyby před _show nejsou zachyceny. Nevaliduje konečnost remaining/threshold a nic neodečítá.

**Volající a návaznosti:** pen_scan_helper po applyNfcDeductWithDebt; ruční insulin_entry, add_pen_wizard, editace pera; checkPendingOnStartup.

**Čas a souběh:** Používá několik samostatných DateTime.now, bez zámku a bez reload prefs. Dva souběžní volající mohou projít stejným cooldownem před jeho zápisem.

<a id="symbol-10126b129a2fd5b8"></a>
### `InsulinCartridgeReminderService.evaluateNeedleAfterDose`

**ID:** `SYMBOL-10126b129a2fd5b8` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:127`

```dart
Future<void> evaluateNeedleAfterDose(PenConfig pen)
```

Rozhodne, zda počet vpichů už vyžaduje nové jemné upozornění jehly.

**Vstupy:** PenConfig needleTrackingEnabled, needleInjectionCount, needleMaxInjections default 4; per-pen snooze a poslední oznámení.

**Výstup:** Future\<void>; případný _showNeedle.

**Postup:** Vypnuté hlídání nebo count<max vrátí. Pak respektuje nowMs<snoozeUntil a odstup menší než 24 h; jinak await _showNeedle.

**Vedlejší účinky:** Prefs čtení a delegované zobrazení/historie/čas posledního upozornění.

**Chyby a meze:** Rovnost count=max už upozorňuje. Neprovádí výměnu ani reset počtu; prefs chyby v guardech mohou propadnout calleru.

**Volající a návaznosti:** Stejní poprocesní volající jako náplň; samostatná startup smyčka brání přeskočení jehly při continue náplně.

**Čas a souběh:** Cooldown je samostatný 24 h Duration, nikoli denní kalendářní limit. Změna hodin zařízení i souběh se může projevit v rozdílu časů.

<a id="symbol-dc6297fd5b019f42"></a>
### `InsulinCartridgeReminderService._show`

**ID:** `SYMBOL-dc6297fd5b019f42` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:153`

```dart
Future<void> _show(PenConfig pen)
```

Sestaví a okamžitě ukáže text docházející náplně s volitelným odhadem počtu dávek.

**Vstupy:** PenConfig name, type, remainingU; průměrná jednotlivá dávka typu z cartridge.averageDoseU.

**Výstup:** Future\<void>; notifikace ID notifIdFor, historie a last-notif epoch ms při úspěšné větvi.

**Postup:** Remaining null fallback 0. Typ long označí pomalý, jiné rychlý. Pokud avg>0, přidá floor(remaining/avg) do textu; chybu průměru potlačí a odhad vynechá. Vytvoří histId a payload kind=insulin_low, penId; v try await show(NotificationSpec high/vibrate výchozí), record a zápis nynější last-notif značky.

**Vedlejší účinky:** DAO čtení přes průměr za 30 dnů, plugin show, historie, prefs a provozní log.

**Chyby a meze:** Show/record/prefs větev catch loguje a potlačí. NotificationCenter.record samo chybu/timeout pohltí, takže cooldown může být zapsán i bez historie. Dokončené show není důkaz, že uživatel oznámení viděl.

**Volající a návaznosti:** evaluateAfterDose po překonání prahu a časových guardů.

**Čas a souběh:** Odhad je počet průměrných jednotlivých dávek, nikoli počet dnů nebo klinické dávkovací doporučení. Není zde enqueue ani automatický další budík.

<a id="symbol-66d6a3bf36f3bf92"></a>
### `InsulinCartridgeReminderService.resetForPen`

**ID:** `SYMBOL-66d6a3bf36f3bf92` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:224`

```dart
Future<void> resetForPen(String penId)
```

Zruší staré upozornění náplně a její cooldown/snooze stav po změně pera.

**Vstupy:** String penId a vlastní gateway.

**Výstup:** Future\<void>.

**Postup:** Nejprve ScheduledNotificationQueue.cancel(notifIdFor, gateway); pak odstraní insulin_low_last_notif_, insulin_low_snooze_ a insulin_low_pending_action_ pro pero.

**Vedlejší účinky:** Zrušení fronty, OS budíku/tile a tři prefs remove.

**Chyby a meze:** Bez catch; cancel chyba zabrání mazání dalších klíčů. Nenuluje skutečnou náplň, neodstraňuje historii ani nový nezapsana_vymena příznak.

**Volající a návaznosti:** Editace pera při nadprahovém stavu nebo vypnutí hlídání; výměnu skutečného obsahu provádí jiná služba/UI.

**Čas a souběh:** Ruší i dříve naplánované legacy odložení, které by samotné plugin.cancel neodstranilo z prefs fronty.

<a id="symbol-8e0db6e0fef813d0"></a>
### `InsulinCartridgeReminderService._showNeedle`

**ID:** `SYMBOL-8e0db6e0fef813d0` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:236`

```dart
Future<void> _showNeedle(PenConfig pen)
```

Okamžitě ukáže jemnou připomínku výměny jehly se skutečným počtem a limitem vpichů.

**Vstupy:** PenConfig name, count, max s fallback 4.

**Výstup:** Future\<void>; ID notifIdForNeedle a last-notif značka.

**Postup:** Titulek a tělo bere z lokalizace přes `l10nProNotifikace` (jazyk aplikace, jinak zrcadlo jazyka v prefs, jinak čeština; klíče `needleReminderTitle` a `needleReminderBody` se jménem pera, počtem a limitem). Česká podoba je beze změny: titulek 🪡 Zvažte výměnu jehly; tělo Pero „jméno“: N vpichů (limit M) a výzva ke zvážení. Tak je to v APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026); v APK 1.46.2+62 nainstalovaném 17. 11. 2026 jsou oba texty pevně české. Payload nese histId, kind=insulin_needle, penId. V try show s default důležitostí, bez vibrací; record; zápis now epoch ms.

**Vedlejší účinky:** Zobrazení, historie, prefs a log.

**Chyby a meze:** Chyby v try potlačí do logu; historie může selhat bez přerušení. Nemá akční tlačítko a sama nevynuluje počítadlo. Nejde o budoucí časované zařazení.

**Volající a návaznosti:** evaluateNeedleAfterDose po vyhodnocení tracking, limitu, snooze a cooldownu.

**Čas a souběh:** Poslední notifikační čas zapíše až po show a record. Paralelní vyhodnocení proto není deduplikované společným atomickým nárokem.

<a id="symbol-0c8c68ca05bb03dd"></a>
### `InsulinCartridgeReminderService.resetNeedleForPen`

**ID:** `SYMBOL-0c8c68ca05bb03dd` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:286`

```dart
Future<void> resetNeedleForPen(String penId)
```

Zruší upozornění a lokální notifikační stav jehly konkrétního pera.

**Vstupy:** penId a gateway.

**Výstup:** Future\<void>.

**Postup:** Cancel přes ScheduledNotificationQueue s notifIdForNeedle; odstraní jehlové last_notif, snooze a starý pending_action klíč.

**Vedlejší účinky:** Rušení fronty/OS tile a prefs remove.

**Chyby a meze:** Bez catch; skutečný count jehly ani datum výměny neukládá. Nový marker nezapsané výměny se tímto seznamem nemaže.

**Volající a návaznosti:** insulin_entry po změně jehly; editace per a _onChangeNeedle po UI změně count/date.

**Čas a souběh:** Volající musí nejprve samostatně uložit věcný stav pera; tato metoda potvrzení výměny nenahrazuje.

<a id="symbol-fa0460d7760c60ec"></a>
### `InsulinCartridgeReminderService.checkPendingOnStartup`

**ID:** `SYMBOL-fa0460d7760c60ec` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:302`

```dart
Future<void> checkPendingOnStartup()
```

Po startu nebo návratu UI uklidí stará tlačítka a znovu posoudí náplně i jehly.

**Vstupy:** Prefs a celý seznam PenConfig z UserSettingsService.

**Výstup:** Future\<void>; nula nebo více okamžitých upozornění.

**Postup:** Await uklidStarychAkci s názvy per. První smyčka:tracking a remaining, nad prahem odstraní pouze snooze; jinak respektuje snooze a evaluateAfterDose. Druhá nezávislá smyčka dělá stejný postup pro needle tracking/count a evaluateNeedleAfterDose.

**Vedlejší účinky:** Prefs úklid, případná info oznámení a běžné upozornění, historie/cooldown.

**Chyby a meze:** Nemá catch celého těla; chyba nastavení nebo helperu přeruší zbývající pera. Vypnuté tracking jen přeskočí; sama neruší starou tile. Nad prahem pouze smaže snooze, ne last-notif nebo tile.

**Volající a návaznosti:** BackgroundCgmService.initialize:1067 a DashboardPage resumed:246; oba mají vlastní catch.

**Čas a souběh:** Dvě smyčky jsou sekvenční a zachovávají pořadí seznamu per; není limit počtu ani timer pro dalších 12/24 h.

<a id="symbol-6250705ae272bd54"></a>
### `InsulinCartridgeReminderService.zaznamenatStareTlacitko`

**ID:** `SYMBOL-6250705ae272bd54` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:353`

```dart
static Future<void> zaznamenatStareTlacitko(
    SharedPreferences prefs, {
    required String penId,
    required bool jehla,
    required NotificationGateway gateway,
    DateTime? now,
  })
```

Zachová informaci o stisku starého tlačítka výměny bez provedení výměny.

**Vstupy:** Předané SharedPreferences, penId, jehla, gateway a optional now.

**Výstup:** Future\<void>; marker nezapsané výměny nebo jeho odstranění po přijatém show.

**Postup:** Prázdné penId vrátí. Uloží epoch ms pod nový jehlový/náplňový nezapsana_vymena prefix. Zavolá _ukazInfoNezapsano(isLow:!jehla); jen při true marker odstraní.

**Vedlejší účinky:** Prefs zápis, případné info show a historie. Žádný Drift, GetIt nebo mutace PenConfig.

**Chyby a meze:** Prefs chyby nejsou zde zachyceny; handler má catch. Návrat bool setInt/remove se neověřuje. Show true nepotvrzuje lidské přečtení ani věcné provedení výměny.

**Volající a návaznosti:** notification_service._zpracujStareTlacitko pro přesné cartridge_changed nebo needle_changed podle payload kind.

**Čas a souběh:** Může být volán z background isolatu; now ovlivní pouze marker. Úklid markeru později jeho stáří nevyhodnocuje.

<a id="symbol-375eeb58889430e1"></a>
### `InsulinCartridgeReminderService._ukazInfoNezapsano`

**ID:** `SYMBOL-375eeb58889430e1` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:375`

```dart
static Future<bool> _ukazInfoNezapsano(
    NotificationGateway gateway, {
    required String penId,
    required bool isLow,
    String? nazev,
  })
```

Ukáže vysvětlení, že staré tlačítko nezapsalo výměnu, a nabídne cestu do per.

**Vstupy:** NotificationGateway, penId, isLow, optional název pera.

**Výstup:** Future\<bool>:false při chybě gateway.show, true po jeho dokončení a best-effort record.

**Postup:** Titulek Výměna náplně/jehly se NEZAPSALA a text s vykáním bere z lokalizace přes `l10nProNotifikace` (klíče `cartridgeChangeNotSavedTitle`/`needleChangeNotSavedTitle` a `cartridgeChangeNotSavedBody`/`needleChangeNotSavedBody`, do textu vloží název pera). Česká podoba je beze změny. Tak je to v APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026); v APK 1.46.2+62 nainstalovaném 17. 11. 2026 jsou texty pevně české. Payload zachová kind a penId s novým histId. Volá show na info ID 7011 nebo 7012 s high/vibrate pro náplň a default/bez vibrací pro jehlu. Show catch vrátí false; pak await NotificationCenter.record a true.

**Vedlejší účinky:** Okamžitá informační tile a historie; žádná výměna nebo odložení.

**Chyby a meze:** NotificationCenter.record samo chyby a timeout potlačuje. True znamená dokončený požadavek brány, ne dostupná historie, OS doručení nebo uživatelské potvrzení. Pevné info ID není per-pen a může nahradit jinou info tile stejného typu.

**Volající a návaznosti:** zaznamenatStareTlacitko a uklidStarychAkci; tapTargetFor kind směruje obě varianty do per.

**Čas a souběh:** Není zapsán běžný cooldown; informace může být opakována při zachovaném novém markeru. Řízení čtení a TTL tapu je společná služba.

<a id="symbol-f69a59e111e38ca7"></a>
### `InsulinCartridgeReminderService.uklidStarychAkci`

**ID:** `SYMBOL-f69a59e111e38ca7` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:437`

```dart
static Future<int> uklidStarychAkci(
    SharedPreferences prefs, {
    required NotificationGateway gateway,
    List<PenConfig> pens = const <PenConfig>[],
  })
```

Odstraní staré neproveditelné akce a podle původu příznaku případně zopakuje vysvětlení.

**Vstupy:** Předané prefs, gateway a seznam per pro jméno.

**Výstup:** Future\<int> počtu rozpoznaných/zpracovávaných příznaků, nikoli garantovaného počtu odstranění.

**Postup:** Iteruje snapshot prefs.getKeys().toList. Nový nezapsana_vymena marker:count++, prázdné ID považuje za hotové, jinak show info a smaže jen při true. Starý pending_action:načte hodnotu, smaže hned, count++; jen changed s neprázdným ID vyvolá info; ostatní včetně snooze zahodí. Nakonec log a count.

**Vedlejší účinky:** Prefs remove a info notifikace/historie. Nikdy nevolá changeCartridge, changeNeedle nebo nový snooze.

**Chyby a meze:** Nový marker po show failure zůstane i když count vzrostl. Starý legacy marker je naopak již smazán před show a false se neobnoví. Bez celkového catch; chyba prefs přeruší další klíče.

**Volající a návaznosti:** checkPendingOnStartup před oběma prahovými smyčkami.

**Čas a souběh:** Nestanovuje TTL markerů, nečte jejich epoch hodnotu pro nové prefixy. Pořadí prefs.getKeys není priorita; oddělená info ID chrání před přepsáním běžným low/needle ID, ne mezi více pery.

<a id="symbol-ec86626a6bfc4d93"></a>
### `InsulinCartridgeReminderService.uklidStarychAkci.nazevPera`

**ID:** `SYMBOL-ec86626a6bfc4d93` · **Druh:** function · **Deklarace:** `mobile/lib/core/services/insulin_cartridge_reminder_service.dart:442`

```dart
String? nazevPera(String penId)
```

Doplní do vysvětlení jméno pera podle ID ze starého příznaku.

**Vstupy:** penId a uzavřený List\<PenConfig> pens.

**Výstup:** String? jméno; null při nenalezení.

**Postup:** Projde celý seznam a při každé shodě přepíše lokální nazev; vrací poslední shodné jméno.

**Vedlejší účinky:** Pouze paměťový lookup, bez GetIt nebo prefs.

**Chyby a meze:** Při duplicitním penId nebere první shodu a neověřuje jedinečnost. Neznámé pero stále může dostat obecný info text.

**Volající a návaznosti:** uklidStarychAkci před _ukazInfoNezapsano pro oba typy prefixů.

**Čas a souběh:** Využívá seznam jednou načtený při startupu; neprovádí další async čtení během cyklu.

<a id="symbol-b6270a232205f235"></a>
### `SensorReminderService`

**ID:** `SYMBOL-b6270a232205f235` · **Druh:** class · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:64`

```dart
class SensorReminderService
```

Připravuje oznámení konce životnosti pro až šest souběžných zaznamenaných senzorů.

**Vstupy:** Úplný seznam SensorSession; sdílené clampDuration/evaluate/labelFor a prahy [2, 1].

**Výstup:** Nejvýše 12 plánů v kanálu sensor_expiry s vlastními slotovými ID.

**Postup:** Nejprve ruší celou svou sadu, pak filtruje endedAt==null, řadí od nejstaršího startedAt a při shodě podle id. Pro prvních šest vytvoří jen přísně budoucí prahy kratší než celá délka.

**Vedlejší účinky:** Prefs fronta, nepřímé OS budíky a rušení zobrazených tile; payload s kind a session_id.

**Chyby a meze:** Aktivní neznamená živá data ani dosud neprošlá životnost. Žádná kontrola rodiny CGM, účtové generace nebo oprávnění není v helperu. Přítomné overdues bez endedAt mohou spotřebovat slot.

**Volající a návaznosti:** sensor_session_card po vědomé změně session; SyncService po nenulové obnově; úklid účtu cancelAll.

**Čas a souběh:** Není periodický refresh z Přehledu. Celá sada musí být předána naráz, jinak by se připomínky ostatních rušily.

<a id="symbol-e7fa2cdf5624e1c5"></a>
### `SensorReminderService.new`

**ID:** `SYMBOL-e7fa2cdf5624e1c5` · **Druh:** constructor · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:65`

```dart
const SensorReminderService()
```

Vytvoří bezstavový adaptér mezi záznamy session a společnou frontou.

**Vstupy:** Bez argumentů.

**Výstup:** const SensorReminderService.

**Postup:** Prázdný const konstruktor; nezakládá plugin ani vlastní controllery.

**Vedlejší účinky:** Žádné plánování nebo IO.

**Chyby a meze:** Bezstavová instance nezaručuje bezchybné budoucí static queue operace.

**Volající a návaznosti:** DI singleton a samostatná instance account cleanup.

**Čas a souběh:** Nemá vlastní timer nebo dispose; životnost plánů drží prefs/fronta a OS.

<a id="symbol-b0cfe3a0dfcd0c6d"></a>
### `SensorReminderService.notifIdFor`

**ID:** `SYMBOL-b0cfe3a0dfcd0c6d` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:100`

```dart
static int notifIdFor(int daysBefore, {int slot = 0})
```

Přiřadí časovému předstihu ID ve slotu souběžného senzoru.

**Vstupy:** int daysBefore a optional slot default 0.

**Výstup:** int 6100+slot*10+daysBefore.

**Postup:** Přímá aritmetika bez lookup session nebo trvalého přidělování identity.

**Vedlejší účinky:** Pouze paměť.

**Chyby a meze:** Neclampuje slot ani předstih. Jednoznačnost platí pro callerem používané sloty 0..5 a prahy 2/1, nikoli pro libovolné vstupy. Není to hash session ID.

**Volající a návaznosti:** rescheduleAll při enqueue a cancelAll pro všech šest slotů.

**Čas a souběh:** Slot 0 zachovává původní 6101/6102. Aktuální používaná sada končí 6152, ne slotem 6 nebo plošným zrušením 6100–6999.

<a id="symbol-5ed9d6af0567264d"></a>
### `SensorReminderService.reschedule`

**ID:** `SYMBOL-5ed9d6af0567264d` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:109`

```dart
Future<void> reschedule(SensorSession? session)
```

Zachová kompatibilní vstup pro jedinou session nad více-senzorovým plánováním.

**Vstupy:** Nullable SensorSession session.

**Výstup:** Future\<void> přímo z rescheduleAll.

**Postup:** Null převede na prázdný seznam, jinak na jednoprvkový seznam a deleguje.

**Vedlejší účinky:** Všechny vedlejší účinky rescheduleAll, včetně nejprve cancelAll.

**Chyby a meze:** Volání pro jeden senzor v prostředí dvou nezachová druhý plán. Není přírůstková operace pouze pro předanou session.

**Volající a návaznosti:** Kompatibilní veřejný vstup; cílené hledání běžných app callerů nyní našlo rescheduleAll nad getActive.

**Čas a souběh:** Přímo předává Future; nemá vlastní catch nebo synchronizaci.

<a id="symbol-8101adc8fb96094b"></a>
### `SensorReminderService.rescheduleAll`

**ID:** `SYMBOL-8101adc8fb96094b` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:123`

```dart
Future<void> rescheduleAll(List<SensorSession> sessions)
```

Nahradí celou sadu senzorových připomínek aktuálním seznamem session.

**Vstupy:** List\<SensorSession>, čas zařízení; clamp délky 1–30 s default 14, práh 2/1 dnů a max 6 slotů.

**Výstup:** Future\<void>; prázdná nebo částečně/úplně zapsaná sada nejvýše 12 budoucích plánů.

**Postup:** Await cancelAll. Active podle isActive, sort startedAt/id. Přes 6 zaloguje omezení. Multi text zapne při active.length>1. Pro slot 0..min(length, 6) bere endsAt ze sdíleného evaluate, label a clamp délku. Skip before>=days; fireAt=endsAt−Duration(days:before); skip !isAfter(now). Enqueue default/bez vibrací, payload kind=sensor_expiry a session_id. Texty (co zbývá, titulek pro jeden i více senzorů, tělo s koncem) a obecný název senzoru bere v APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) z lokalizace `l10nProNotifikace`, načtené jednou před smyčkou; česká podoba je beze změny. V APK 1.46.2+62 nainstalovaném 17. 11. 2026 jsou texty pevně české.

**Vedlejší účinky:** Nejprve 12 cancel volání, pak sekvenční prefs/OS plány a provozní texty.

**Chyby a meze:** Bez catch nebo transakce přes celou sadu. Selhání po zrušení může ponechat jen část nových plánů. Zastaralé active session jsou před limitem a mohou odsunout novější. Nehlídá skutečná čtení senzoru.

**Volající a návaznosti:** sensor_session_card._rescheduleReminders načítá všechna getActive; SyncService po restored>0 totéž. Oba callery mají vlastní catch.

**Čas a souběh:** Now zachytí jednou po cancel/filtru; endsAt je startedAt+pevný Duration délky. Přesná rovnost s now už nezaloží plán. Cancel odstraňuje i viditelné tile, proto není neškodný opakovaný refresh.

<a id="symbol-b76f6baccf38deee"></a>
### `SensorReminderService.rescheduleAll.@where:1`

**ID:** `SYMBOL-b76f6baccf38deee` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:126`

```dart
(s)
```

Vybere zaznamenané neukončené session pro slotové plánování.

**Stálá role callbacku:** `notifications.sensorPlan.selectUnendedSessions`

**Vstupy:** SensorSession s.

**Výstup:** bool s.isActive, tj.endedAt==null.

**Postup:** Vrátí jediný getter bez dalších podmínek.

**Vedlejší účinky:** Pouze filtrování v paměti; rodič vytváří nový seznam.

**Chyby a meze:** Nefiltruje prošlou délku, živá CGM data, rodinu senzoru nebo uživatele. Takové session proto mohou zůstat před následným stropem šesti.

**Volající a návaznosti:** rescheduleAll před sort a přidělením slotů.

**Čas a souběh:** Vyhodnocuje se nad předaným snapshotem session; neprovádí nový DB/server lookup.

<a id="symbol-5d31a5a15e798d84"></a>
### `SensorReminderService.rescheduleAll.@sort:1`

**ID:** `SYMBOL-5d31a5a15e798d84` · **Druh:** callback · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:127`

```dart
(a, b)
```

Ustálí pořadí slotů podle nasazení a identifikátoru session.

**Stálá role callbacku:** `notifications.sensorPlan.orderByStartThenSessionId`

**Vstupy:** Dvě SensorSession a, b.

**Výstup:** Záporný/nulový/kladný int pro sort.

**Postup:** Nejprve a.startedAt.compareTo(b.startedAt); nenulový výsledek vrátí, jinak a.id.compareTo(b.id).

**Vedlejší účinky:** Comparator sám nic nemění; sort rodiče přerovná nový active seznam.

**Chyby a meze:** Neupřednostní živost ani bližší konec. Při shodě startu i ID vrací 0 a nezajišťuje další stabilní pořadí odlišného obsahu.

**Volající a návaznosti:** rescheduleAll před výběrem prvních šesti slotů.

**Čas a souběh:** Vložení starší session může posunout sloty novějších; rodič proto nejprve celou starou sadu zrušil.

<a id="symbol-c2a9c70cbb0a2e6e"></a>
### `SensorReminderService.cancelAll`

**ID:** `SYMBOL-c2a9c70cbb0a2e6e` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:210`

```dart
Future<void> cancelAll({FlutterLocalNotificationsPlugin? plugin})
```

Zruší všech dvanáct právě definovaných senzorových slotových připomínek.

**Vstupy:** Optional plugin; sloty 0..5 a notifyDaysBefore[2, 1].

**Výstup:** Future\<void> po sekvenčním zrušení dvojic ID 6102/6101 až 6152/6151.

**Postup:** Vnořené smyčky přes šest slotů a oba prahy volají ScheduledNotificationQueue.cancel(notifIdFor, plugin).

**Vedlejší účinky:** Mazání prefs fronty a armed/fired/claim značek, OS budíků a zobrazených tile těchto ID.

**Chyby a meze:** Nečistí každé celé číslo pásma 6100–6999. Bez catch; první selhání ukončí další rušení. Nemění session, historii, sklad nebo CGM alarmy.

**Volající a návaznosti:** rescheduleAll vždy před novou sadou; account_switch_cleanup pro odchod z účtu.

**Čas a souběh:** Ruší i sloty, které už v novém seznamu neexistují. Není s ostatními enqueue jedna transakce a souběžná volání se mohou prokládat.

<a id="symbol-a62a5e306c9a8c49"></a>
### `SensorReminderService._fmtDateTime`

**ID:** `SYMBOL-a62a5e306c9a8c49` · **Druh:** method · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:221`

```dart
static String _fmtDateTime(DateTime d)
```

Vytvoří datum a hodinu očekávaného konce senzoru pro text notifikace.

**Vstupy:** DateTime d ze sdíleného endsAt.

**Výstup:** String ve tvaru D. M. R v HH:mm.

**Postup:** Den, měsíc, rok vloží bez nul; hour a minute zavolá přes lokální two.

**Vedlejší účinky:** Pouze formátování.

**Chyby a meze:** Neprovádí toLocal ani toUtc a nevybírá jazyk; zobrazuje komponenty dodaného DateTime. Nepřidává označení pásma.

**Volající a návaznosti:** rescheduleAll při konstrukci těla Končí … Vezměte si náhradní senzor.

**Čas a souběh:** Text zachovává hodinu konce, nikoli jen datum nebo zaokrouhlené celé zbývající dny.

<a id="symbol-0899ebd9d7c34d1e"></a>
### `SensorReminderService._fmtDateTime.two`

**ID:** `SYMBOL-0899ebd9d7c34d1e` · **Druh:** function · **Deklarace:** `mobile/lib/core/services/sensor_reminder_service.dart:222`

```dart
String two(int n)
```

Doplní dvěma číslicemi hodinu nebo minutu senzorového textu.

**Vstupy:** int n.

**Výstup:** String z n.toString().padLeft(2, '0').

**Postup:** Použije padLeft s délkou 2 a znakem 0; větší řetězce nezkracuje.

**Vedlejší účinky:** Žádný IO.

**Chyby a meze:** Nevaliduje rozsah 0..59; platné časové komponenty dodává DateTime rodiče.

**Volající a návaznosti:** _fmtDateTime pro hour a minute.

**Čas a souběh:** Synchronní lokální funkce, bez závislosti na nastavení nebo účtu.
