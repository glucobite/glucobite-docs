# Oznámení po jídle a společná notifikační služba

[Reference](../README.md) · [Tok a pravidla](../../technika/oznameni-po-jidle.md) · [Návod](../../uzivatel/upozorneni.md)

Úplná významová reference NotificationService, PostMealCheckService a sdílených kanálů; z rozsáhlého pozadí pouze nový helper pro čerstvou zprávu. 28 karet. Vykonané části a statický rozbor jsou oddělené v jednotlivých kartách.


**Platnost dotčených služeb:** 23. října porovnáno všech 17 definic NotificationService a devět dříve popsaných metod pozadí. Současné texty používají společný katalog. Z BackgroundCgmService se tím nepřebírá celá síťová smyčka ani start služby; nové prahové metody mají samostatnou referenci. [Rozsah 66 kontrol](../../vyvoj/overeni-dokumentace.md#overeni-alarmy-texty-opakovani-20261023). V současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) commit `5ce11cc20` mění v NotificationService jen formát čísel v rendereru textu po jídle; ostatní definice jsou bajtově shodné s vydaným APK 1.41.0+55 a definice za rendererem jsou posunuté o šest řádků.

## Modul `mobile/lib/core/services/post_meal_kanaly.dart`

<a id="symbol-bf4d04c6086357be"></a>
### `PostMealKanal`

**ID:** `SYMBOL-bf4d04c6086357be` · **Umístění:** `mobile/lib/core/services/post_meal_kanaly.dart:3`

```dart
class PostMealKanal
```

Nese společnou definici jednoho kanálu kontroly po jídle.

**Vstupy, výsledek, účinky a meze:** Neměnný objekt s ID, českým názvem a popisem, Android importance/priority a bool vibrace. Nic neukládá ani neposílá. Tři const instance používá inicializace popředí i obě větve zobrazení; getter vytvoření kanálu nepředává všechny parametry show. Celá třída vykonána s explicitním datovým nosičem knihovny.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-5d4dde69b43956ec"></a>
### `PostMealKanal.new`

**ID:** `SYMBOL-5d4dde69b43956ec` · **Umístění:** `mobile/lib/core/services/post_meal_kanaly.dart:19`

```dart
const PostMealKanal({
    required this.id,
    required this.nazev,
    required this.popis,
    required this.importance,
    required this.priority,
    required this.vibrace,
  })
```

Sestaví neměnný popis kanálu z povinných hodnot.

**Vstupy, výsledek, účinky a meze:** Povinné id, nazev, popis, importance, priority a vibrace uloží přímo do final polí. Neověřuje neprázdnost, unikátnost ID ani soulad důležitosti s názvem. Používají jej tři modulové konstanty; bez I/O a bez klinické klasifikace.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-70584efaf72e26bb"></a>
### `PostMealKanal.androidKanal`

**ID:** `SYMBOL-70584efaf72e26bb` · **Umístění:** `mobile/lib/core/services/post_meal_kanaly.dart:37`

```dart
AndroidNotificationChannel get androidKanal
```

Převede sdílenou definici na požadavek vytvoření Android kanálu.

**Vstupy, výsledek, účinky a meze:** Vrací AndroidNotificationChannel s id, nazev, popis a importance; priority sem nepatří a vibrace se nepředává. Přečtená knihovna 17.2.4 má enableVibration i playSound default true. Low/high proto při vytvoření žádají jiné vibrace než při show. Getter s náhradou datové třídy vykonán; skutečné vytvoření a uživatelské nastavení kanálu neověřeno. Volá NotificationService.init.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-41e2d0ecef1f47cb"></a>
### `postMealKanal`

**ID:** `SYMBOL-41e2d0ecef1f47cb` · **Umístění:** `mobile/lib/core/services/post_meal_kanaly.dart:76`

```dart
PostMealKanal postMealKanal(String alertLevel)
```

Vybere kanál podle přesného označení úrovně serverového upozornění.

**Vstupy, výsledek, účinky a meze:** String hypo vrací kPostMealKanalHypo, low vrací kPostMealKanalLow, vše ostatní kPostMealKanalHigh. Žádný trim, změna velikosti písmen nebo porovnání CGM; prázdný řetězec i HYPO tedy dávají high. Vrací existující const objekt, bez změny stavu. Volají foreground show a background drain; pravidlo se netýká zvláštního opožděného kanálu.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

## Modul `mobile/lib/core/services/notification_service.dart`

<a id="symbol-f03f2a36a50d29a6"></a>
### `NotificationService`

**ID:** `SYMBOL-f03f2a36a50d29a6` · **Umístění:** `mobile/lib/core/services/notification_service.dart:15`

```dart
class NotificationService
```

Připravuje plugin oznámení a obsluhuje vybrané místní zprávy i kontrolu jídla.

**Vstupy, výsledek, účinky a meze:** Vlastní plugin a tři časy opakování v paměti instance (od commitu `5bc4eda02`, APK 1.48.0+64, bez `UserSettingsService`; interval mock vstupu je konstanta `_mockCheckInterval` 15 minut); deduplikace jídel je naopak ve sdílených předvolbách. Injection zavolá init před registrací singletonu. Init připraví kanály a callbacky; mock CGM deleguje na BackgroundCgmService, post-meal metoda přijímá serverovou úroveň přes PostMealCheckService. Zdejší rescue/sick-day metody nemají nalezeného volajícího ve vlastním lib. Třída sama nespravuje celou živou alarmovou smyčku. Rozbor celého těla statický; vykonány jen jmenované post-meal části.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-7e2fd67897c448a0"></a>
### `NotificationService.new`

**ID:** `SYMBOL-7e2fd67897c448a0` · **Umístění:** `mobile/lib/core/services/notification_service.dart:74`

```dart
NotificationService({
    FlutterLocalNotificationsPlugin? plugin,
  }) : _plugin = plugin ?? FlutterLocalNotificationsPlugin()
```

Připojí zvolený plugin k instanci služby.

**Vstupy, výsledek, účinky a meze:** Volitelný plugin přijme nebo vytvoří FlutterLocalNotificationsPlugin; od commitu `5bc4eda02` (APK 1.48.0+64) konstruktor nepřijímá nastavení (dříve povinné `settings`). Nevolá init, nevyžádá oprávnění a neplánuje oznámení. Volající injection inicializaci provádí samostatně. Paměťové cooldowny zůstávají null; nový objekt tedy obnoví jejich možnost prvního pokusu.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-9b4a5799082ad3d0"></a>
### `NotificationService.init`

**ID:** `SYMBOL-9b4a5799082ad3d0` · **Umístění:** `mobile/lib/core/services/notification_service.dart:78`

```dart
Future<void> init()
```

Inicializuje plugin, obsluhy klepnutí a deset Android kanálů.

**Vstupy, výsledek, účinky a meze:** Použije ikonu @mipmap/ic_launcher a top-level foreground/background callback. Po initialize získá platformní Android implementaci; při null tvorbu kanálů přeskočí. V pořadí vytvoří glucose_alerts, rescue_prompt, sick_day_alerts, bp_reminder, insulin_low, insulin_needle, insulin_dose_reminder a tři post-meal kanály high/hypo/low přes sdílený getter. Jednotlivé volání awaituje; chybu nezachytí, takže může skončit po částečné přípravě. Nezakládá zde post_meal_late, nevyžaduje oprávnění a nedokládá budoucí zvuk. Staticky ověřeno včetně registrace.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-081b9e7a125513eb"></a>
### `NotificationService.checkGlucoseReading`

**ID:** `SYMBOL-081b9e7a125513eb` · **Umístění:** `mobile/lib/core/services/notification_service.dart:180`

```dart
Future<void> checkGlucoseReading({
    required double value,
    required String trend,
  })
```

Převede rychlý mock vstup na společné vyhodnocení CGM alarmu.

**Vstupy, výsledek, účinky a meze:** Přijímá value v mmol/L a text trend. Interval vyhodnocení je od commitu `5bc4eda02` (APK 1.48.0+64) pevná konstanta `_mockCheckInterval` 15 minut (dříve délka odkladu z místního nastavení, výchozí 15); _canNotify proti poslednímu mock času může vrátit bez činnosti. Čas zapíše před delegací. risingFast/rising/stable/falling/fallingFast převede na 0,25/0,10/0/−0,10/−0,25 mmol/L/min, ostatní na null. Awaituje BackgroundCgmService.checkGlucoseAlarm bez času měření a zdroje. Chyba propaguje a již uložený cooldown zůstává. Nalezený volající MockCgmDriver; není doložená produkční CGM vstupní cesta ani nově vykonaný test.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-c4ec51650f6bc2df"></a>
### `NotificationService.showRescuePrompt`

**ID:** `SYMBOL-c4ec51650f6bc2df` · **Umístění:** `mobile/lib/core/services/notification_service.dart:216`

```dart
Future<void> showRescuePrompt({required double cgmValue})
```

Má připravit výzvu k zaznamenání léčby hypoglykémie.

**Vstupy, výsledek, účinky a meze:** Přijímá cgmValue v mmol/L a samo neověřuje nízký práh. _canNotify omezuje instanci na 60min. Sestaví český text, ID20, kanál rescue_prompt high/high, vibrace true, payload rescue_prompt s ID historie a rozbalený text. Po await show zapíše čas a teprve poté historii; chyba show nezapíše cooldown, chyba historie už ano. Žádnou léčbu ani dávku neukládá. V lib nenalezen přímý volající této metody; aktivitu nelze dovodit z existence.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-ea2083a6ae09a54f"></a>
### `NotificationService.showSickDayAlert`

**ID:** `SYMBOL-ea2083a6ae09a54f` · **Umístění:** `mobile/lib/core/services/notification_service.dart:264`

```dart
Future<void> showSickDayAlert({
    required String severity,
    required String message,
  })
```

Má zobrazit dodanou informaci o možné nemoci či zátěži.

**Vstupy, výsledek, účinky a meze:** Severity urgent/alert/ostatní vybírá červený/oranžový/teploměrový titulek; message je celé tělo. Samo nepočítá teplotu, HRV ani diagnózu. ID30, kanál sick_day_alerts high/high, vibrace true, payload sick_day. Cooldown12h je pouze v instanci, nastaví se po show před historií. Chyby propagují. Přímý volající ve vlastním lib nenalezen, jiné Oura cesty to samo nezastupuje.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-b7f6f5221014d10d"></a>
### `NotificationService.showPostMealAlert`

**ID:** `SYMBOL-b7f6f5221014d10d` · **Umístění:** `mobile/lib/core/services/notification_service.dart:319`

```dart
Future<bool> showPostMealAlert({
    required int mealEventId,
    required String mealName,
    required String alertLevel, // "high" | "hypo" | "low"
    required double cgmAtCheck,
    double? linkedDoseTotalU,
    DateTime? mealTimestamp,
  })
```

Zkusí zobrazit jeden převzatý výsledek kontroly jídla a uložit jej do historie.

**Vstupy, výsledek, účinky a meze:** ID jídla, jméno, úroveň a CGM v mmol/L jsou povinné; celková navázaná dávka v U a čas jídla volitelné. Získá a obnoví prefs, rezervuje ID; při neúspěšné rezervaci vrací false. Zvolí sdílený kanál a renderer. Opožděný text jde na post_meal_late low/low bez zvuku a vibrací, ostatní na kanál úrovně. ID oznámení 1000+mealEventId, payload post_meal s ID jídla a historie. Await show předchází await record; teprve potom log a true. Chyby se nevracejí jako false, propagují a rezervace zůstává. Vykonáno s RAM závislostmi; true neznamená slyšení zprávy.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-58ca79f387b54b9f"></a>
### `NotificationService.isPostMealAlertStale`

**ID:** `SYMBOL-58ca79f387b54b9f` · **Umístění:** `mobile/lib/core/services/notification_service.dart:419`

```dart
static bool isPostMealAlertStale({
    required DateTime? mealTimestamp,
    required DateTime now,
  })
```

Rozhodne o opoždění podle času jídla a zadaného nyní.

**Vstupy, výsledek, účinky a meze:** Vrací false pro null čas; jinak now.isAfter(mealTimestamp+2h45min+30min). Rovnost3h15min není opožděná, +1ms ano. Budoucí jídlo neoznačí za opožděné. Nepřevádí na skutečný čas kontroly, protože jej nemá. Bez I/O; sdílí renderer, BG drain a příznak logu FG. Hranice vykonány.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-04c6bdd5daa231d4"></a>
### `NotificationService.buildPostMealAlertText`

**ID:** `SYMBOL-04c6bdd5daa231d4` · **Umístění:** `mobile/lib/core/services/notification_service.dart:433`

```dart
static PostMealAlertText buildPostMealAlertText({
    required String mealName,
    required String alertLevel,
    required double cgmAtCheck,
    double? linkedDoseTotalU,
    DateTime? mealTimestamp,
    required DateTime now,
  })
```

Vytvoří titulek, tělo a příznak opoždění bez volání pluginu.

**Vstupy, výsledek, účinky a meze:** Přijímá jméno jídla, přesnou úroveň, CGM v mmol/L, volitelnou dávku v U, volitelný čas jídla a hodnotu nyní. Nejprve rozhodne o opoždění přes `isPostMealAlertStale`; formát čísla toto rozhodnutí neovlivní. CGM a dávku zaokrouhlí `toStringAsFixed(1)`, chybějící dávku zapíše jako `?`. Opožděná větev tvoří místní den a čas a výslovný historický záznam bez pokynů; dny počítá z rozdílu místních půlnocí přes `inDays` bez opravy letního času. Čerstvé texty hypo, low a high vycházejí z úrovně, ne z nového porovnání čísla; neznámá úroveň jde do high. Hodiny jsou celé minuty od jídla dělené 60, bez času jídla 2,0, s jedním desetinným místem. Větev s celým číslem od 10 h se v čerstvé cestě neuplatní, protože zpráva starší než 3 h 15 min jde do opožděné větve; budoucí čas jídla dá záporné hodiny. Vrací `PostMealAlertText`. Nezjišťuje aktuální CGM a nenavrhuje dávku. Text je pevně česky bez ohledu na jazyk aplikace. Původní tělo vykonáno izolovaně.

**Čísla v textu:** Ve vydaném APK 1.41.0+55 píše čerstvý text CGM, dávku i hodiny s desetinnou tečkou; opožděný záznam má CGM s čárkou a dávku s tečkou. V současném kódu repozitáře ([v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md), commit `5ce11cc20`) se všechny tři údaje po stejném zaokrouhlení převedou `replaceAll('.', ',')` na čárku, například „Dali jste 6,5 U“ nebo „CGM 13,4 — 2,5h po oběd“. Hodnoty, zaokrouhlení, větvení, příznak opoždění, kanál, ID, rezervace ani opakování se nemění; jiný je jen zobrazený a do historie uložený text. Náhrada znaku v řetězci nevyhazuje výjimku, a nepřidává tedy důvod, proč by po rezervaci zpráva nebyla zobrazena. Tato změna je popsána ze statického rozboru zdroje, bez spuštění; [rozdíly cest](../../technika/oznameni-po-jidle.md#cisla-v-textu).

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-2d391085fc988045"></a>
### `NotificationService.tryMarkPostMealNotified`

**ID:** `SYMBOL-2d391085fc988045` · **Umístění:** `mobile/lib/core/services/notification_service.dart:534`

```dart
static Future<bool> tryMarkPostMealNotified(
    SharedPreferences prefs,
    int mealEventId,
  )
```

Rezervuje pokus pro ID jídla pomocí časového klíče v předvolbách.

**Vstupy, výsledek, účinky a meze:** Použije nyní v ms, prefix postmeal_notified_ a TTL24h. Smaže vlastní prefixové klíče se stářím>TTL, chybějící int čte jako 0. Existující cílový timestamp s now−ts<=TTL včetně budoucnosti vrací false. Jinak await setInt a true; bool výsledku zápisu ignoruje. Reload a vazbu na účet neprovádí. Není atomickou operací čtení/zápis; řízený souběh dvou volání dovolil obě true. Rezervace před show přetrvá i chybu pluginu. Původní tělo vykonáno pouze s RAM prefs; FG a BG jej sdílejí.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-ecfdca06a164fa59"></a>
### `NotificationService._canNotify`

**ID:** `SYMBOL-ecfdca06a164fa59` · **Umístění:** `mobile/lib/core/services/notification_service.dart:561`

```dart
bool _canNotify(DateTime? lastNotification, Duration snooze)
```

Porovná paměťový čas posledního pokusu s požadovanou prodlevou.

**Vstupy, výsledek, účinky a meze:** Null dovolí okamžitý pokus; jinak DateTime.now().difference(lastNotification)>=snooze. Rovnost dovoluje, budoucí značka obvykle blokuje; helper neukládá stav a nevaliduje zápornou prodlevu. Volá mock, rescue a sick-day větev; post-meal TTL používá jiný mechanismus. Statický rozbor.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-cc80775641c43fc1"></a>
### `PostMealAlertText`

**ID:** `SYMBOL-cc80775641c43fc1` · **Umístění:** `mobile/lib/core/services/notification_service.dart:571`

```dart
class PostMealAlertText
```

Přenáší hotový text kontroly jídla a příznak historického záznamu.

**Vstupy, výsledek, účinky a meze:** Final title, body a isStale bez vlastní logiky nebo I/O. Producent buildPostMealAlertText; konzument FG show a opožděná BG větev. Příznak určuje tichý kanál, ne pravdivost nebo klinickou validaci vstupního CGM. Původní definice vykonána.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-b8f1443218eb5ef3"></a>
### `PostMealAlertText.new`

**ID:** `SYMBOL-b8f1443218eb5ef3` · **Umístění:** `mobile/lib/core/services/notification_service.dart:573`

```dart
const PostMealAlertText({
    required this.title,
    required this.body,
    required this.isStale,
  })
```

Uloží povinný titulek, tělo a příznak opoždění do výsledku rendereru.

**Vstupy, výsledek, účinky a meze:** Const konstruktor vyžaduje title, body, isStale a hodnoty přímo přiřadí. Neprovádí validaci časů ani korelaci textu s příznakem. Používá původní renderer; sám nic nezobrazuje.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-2fab78032694ee2d"></a>
### `onNotificationResponse`

**ID:** `SYMBOL-2fab78032694ee2d` · **Umístění:** `mobile/lib/core/services/notification_service.dart:609`

```dart
void onNotificationResponse(NotificationResponse response)
```

Předá klepnutí na oznámení z popředí společnému handleru.

**Vstupy, výsledek, účinky a meze:** Top-level vm:entry-point přijímá NotificationResponse a volá handleNotificationTap(response.payload, actionId:response.actionId). Je void a na Future nečeká; chybu asynchronního zpracování zde nezachytí. Registruje init; žádný přímý zápis dávky ani navigace. Staticky přečteno včetně anotace.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-f7e25b8a69e71ade"></a>
### `onBackgroundNotificationResponse`

**ID:** `SYMBOL-f7e25b8a69e71ade` · **Umístění:** `mobile/lib/core/services/notification_service.dart:615`

```dart
void onBackgroundNotificationResponse(NotificationResponse response)
```

Předá klepnutí z background vstupního bodu stejnému handleru.

**Vstupy, výsledek, účinky a meze:** Top-level vm:entry-point se stejným předáním payload/actionId jako popředí, bez await nebo vlastního catch. Init jej registruje jako background callback. Samotný obal nepřistupuje k Drift/GetIt; skutečné vyvolání při ukončené aplikaci nebylo testováno.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-8c3f75cbf0557847"></a>
### `handleNotificationTap`

**ID:** `SYMBOL-8c3f75cbf0557847` · **Umístění:** `mobile/lib/core/services/notification_service.dart:621`

```dart
Future<void> handleNotificationTap(
  String? payloadRaw, {
  String? actionId,
  NotificationGateway? gateway,
  DateTime? now,
})
```

Uloží požadavek na pozdější otevření oznámení a řeší staré akční tlačítko.

**Vstupy, výsledek, účinky a meze:** Null/prázdný payload ignoruje, JSON decode chybu nebo jiný tvar než Map<String,dynamic> také. Získá prefs a await markPendingOpen s histIdFromPayload a původním payloadem. Tento krok leží mimo následující catch. Bez actionId končí; jinak zavolá _zpracujStareTlacitko s dodanou branou nebo PluginNotificationGateway a volitelným časem. Pouze chybu této staré akce zachytí a loguje. Samo neotevře UI, neuloží inzulin a nevymění náplň. Předání UI je v NotificationCenter/MainScaffold.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-c4aaf0c357537e7c"></a>
### `_zpracujStareTlacitko`

**ID:** `SYMBOL-c4aaf0c357537e7c` · **Umístění:** `mobile/lib/core/services/notification_service.dart:669`

```dart
Future<void> _zpracujStareTlacitko(
  SharedPreferences prefs,
  Map<String, dynamic> payload,
  String actionId, {
  required NotificationGateway gateway,
  DateTime? now,
})
```

Rozliší podporované historické tlačítko a předá jeho bezpečné zpracování službě připomínky.

**Vstupy, výsledek, účinky a meze:** Čte kind, penId bere jen String jinak prázdný. insulin_dose + stará uložit/odložit volá InsulinDoseReminderService.zaznamenatStareTlacitko; insulin_low + stará výměna náplně a insulin_needle + stará výměna jehly volají cartridge službu s jehla false/true. Ostatní kombinace neprovedou nic. Předává prefs, gateway a now, samo neřeší databázi ani zápis dávky. Výjimky propaguje do catch volajícího handleru.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

## Modul `mobile/lib/core/services/post_meal_check_service.dart`

<a id="symbol-526338057e4b161c"></a>
### `PostMealCheckService`

**ID:** `SYMBOL-526338057e4b161c` · **Umístění:** `mobile/lib/core/services/post_meal_check_service.dart:11`

```dart
class PostMealCheckService
```

Přebírá čekající kontroly jídla v popřední synchronizaci a předává je oznámením.

**Vstupy, výsledek, účinky a meze:** Vlastní settings, NotificationService, ApiClient, paměťový _lastPoll a bool _pollInFlight. Injection registruje singleton po inicializaci oznámení, SyncService jej volá na konci synchronizace. Pětiminutový odstup a zámek jsou pouze v instanci; nezamykají BG větev ani restart. Registrace a celé tělo přezkoumány staticky, tato služba nebyla při tvorbě dokumentace vykonána.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-eb4f9d0bea7d2ed4"></a>
### `PostMealCheckService.new`

**ID:** `SYMBOL-eb4f9d0bea7d2ed4` · **Umístění:** `mobile/lib/core/services/post_meal_check_service.dart:41`

```dart
PostMealCheckService({
    required UserSettingsService settings,
    required NotificationService notifications,
    required ApiClient api,
  })  : _settings = settings,
        _notifications = notifications,
        _api = api
```

Propojí nastavení, zobrazovací službu a přihlášený API klient.

**Vstupy, výsledek, účinky a meze:** Tři povinné objekty uloží do final polí. Nesynchronizuje, nespouští timer, neobnoví žádný uložený _lastPoll a nepřidává svou identitu účtu. Čas posledního poll zůstává null, _pollInFlight false.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-bb2f1c9321cb6b4f"></a>
### `PostMealCheckService.drainPendingAlerts`

**ID:** `SYMBOL-bb2f1c9321cb6b4f` · **Umístění:** `mobile/lib/core/services/post_meal_check_service.dart:49`

```dart
Future<void> drainPendingAlerts()
```

Provede omezený průchod čekajícími výsledky, logováním a potvrzením seen.

**Vstupy, výsledek, účinky a meze:** Nejdříve kontrola _pollInFlight a intervalu<5min, poté await nastavení zapnutí před try i před nastavením zámku; souběh během tohoto čekání zde znovu nekontroluje. Zapnutá větev zapíše zámek, zkusí flush prahu, GET pending limit 20; null data jsou prázdný seznam. _lastPoll nastaví po úspěšné odpovědi před položkami. Vynechá ne-map nebo chybějící ID/level; cast typů může vyhodit a ukončit dávku. ID je int, chybějící CGM0,0, dávka null, parsování času tryParse. Await show; pouze true vede k logu post_meal_level s UTC časem, pevným pomocným prahem a delivered_late. Chybu logu potlačí. Seen se zkusí i při false; jeho DioException pokračuje, jiná chyba ukončí dávku přes vnější catch. Finally zruší zámek. Nenavrhuje dávku, nepřepočítává klasifikaci ani nedokládá doručení.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-b10f29368632682c"></a>
### `PostMealCheckService._flushPendingThreshold`

**ID:** `SYMBOL-b10f29368632682c` · **Umístění:** `mobile/lib/core/services/post_meal_check_service.dart:159`

```dart
Future<void> _flushPendingThreshold()
```

Zkusí dorovnat osobní práh dříve uložený pouze v telefonu.

**Vstupy, výsledek, účinky a meze:** Získá SharedPreferences a deleguje na UserSettingsService.flushPendingPostMealThreshold s callbackem PUT/profile. True loguje jako odeslání; všechny výjimky zachytí a zapíše. Nemění sama definici pending klíčů ani podmínku jejich mazání; to je odpovědnost settings helperu. Volá drain před pending, chybu nepřenese do zastavení kontroly.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-886aff1496ed1735"></a>
### `PostMealCheckService._flushPendingThreshold.@flushPendingPostMealThreshold:1`

**ID:** `SYMBOL-886aff1496ed1735` · **Umístění:** `mobile/lib/core/services/post_meal_check_service.dart:165`

```dart
(fields)
```

Doručí pole čekajícího nastavení API klientu.

**Vstupy, výsledek, účinky a meze:** Anonymní callback fields→_api.dio.put\<dynamic>(/api/v1/profile,data:fields) vrací Future odpovědi. Pole nesestavuje, nefiltruje a sám neřeší retry ani úklid preference. Výsledek spotřebuje flushPendingPostMealThreshold, výjimku zachytí obal.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

<a id="symbol-940f0c870503cdb1"></a>
### `PostMealCheckService._postMealThreshold`

**ID:** `SYMBOL-940f0c870503cdb1` · **Umístění:** `mobile/lib/core/services/post_meal_check_service.dart:173`

```dart
double? _postMealThreshold(String level)
```

Doplní pevný číselný práh do provozního logu podle úrovně.

**Vstupy, výsledek, účinky a meze:** Přesné hypo vrátí 3,9, low 4,5, high 10,0 mmol/L, ostatní null. Nečte osobní post_meal_threshold; tento pomocný log tedy nemusí obsahovat skutečný práh serveru. Nepoužívá se k rozhodnutí o zobrazení a není návrhem léčby. Volá jen logovací větev po úspěšném návratu show.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-838ea0771a67a84b"></a>
### `BackgroundCgmService._showPostMealNotification`

**ID:** `SYMBOL-838ea0771a67a84b` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6493`

```dart
static Future<void> _showPostMealNotification({
    required int id,
    required PostMealKanal kanal,
    required String title,
    required String body,
  })
```

Zobrazí čerstvé oznámení z pozadí na předaném sdíleném kanálu.

**Vstupy, výsledek, účinky a meze:** Přijímá hotové ID, PostMealKanal, title/body. Vytvoří ID historie a payload kind info, předá kanálová data i vibrace do show s rozbaleným textem. Po await show zapíše historii s legacy typem cgm_foreground a stejným payloadem. Nevolá dedup, nepočítá opoždění, neprovádí ACK; za to odpovídá BG drain. Nezachytí chybu show/historie. Původní metoda vykonána s RAM pluginem a historií; pořadí zachyceno, zařízení neověřeno.

**Souvislosti:** [Tok od serveru k telefonu](../../technika/oznameni-po-jidle.md), [serverové pravidlo](../../technika/alerty-server.md), [alarmy](../../medicina/alarmy.md).
