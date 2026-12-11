# Reference mobilu: společný plánovač přesných budíků

[Výklad](../../technika/presne-budiky.md) · [Připomínky](../../technika/cgm-pripominky-a-kontroly.md) · [Index](../README.md) · [Platnost](../../zmeny/vydani.md)

Všech 35 inventarizovaných definic tohoto souboru. Zdrojové smlouvy typů a abstraktních metod jsou odlišené od vykonaných těl. Nových 41 případů doplňuje starší podpůrný důkaz osmi helperů, jehož 104 případů se znovu nepřičítá.

<a id="symbol-948894aeee2b8e12"></a>
## `NotificationSpec`

**ID:** `SYMBOL-948894aeee2b8e12` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:11`

```dart
class NotificationSpec
```

Nese společný obsah okamžitého a plánovaného oznámení.

**Vstupy, výsledek, účinky a meze:** Neměnný datový typ obsahuje osm polí: title, body, channelId, channelName, channelDesc, importance, vibrate a nullable payload. Volající dodá obsah jednou a gateway z něj vytváří stejný Android detail pro show i scheduleExact. Samotný typ nerozhoduje o termínu, nedoručuje a nezapisuje historii. Vlastnictví typu je posouzené ze zdroje; konkrétní konstrukce a převody mají vlastní runtime případy.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-340211eeacd85102"></a>
## `NotificationSpec.new`

**ID:** `SYMBOL-340211eeacd85102` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:56`

```dart
const NotificationSpec({
    required this.title,
    required this.body,
    required this.channelId,
    required this.channelName,
    this.channelDesc = '',
    this.importance = 'high', // 'max' | 'high' | 'default'
    this.vibrate = true,
    this.payload,
  })
```

Vytvoří specifikaci s výchozí důležitostí a vibracemi.

**Vstupy, výsledek, účinky a meze:** Povinné jsou title, body, channelId a channelName. ChannelDesc je výchozí prázdný řetězec, importance high, vibrate true a payload null. Konstruktor hodnoty uloží bez vlastní validace textu, ID kanálu nebo importance. Nemá I/O. Používají jej služby připomínek a kopie withPayload; testy ověřily jeho veřejné výchozí parametry prostřednictvím převodu detailů.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-47d306efe90a98fe"></a>
## `NotificationSpec._importance`

**ID:** `SYMBOL-47d306efe90a98fe` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:82`

```dart
Importance get _importance
```

Vybere požadovaný enum důležitosti z textového pole.

**Vstupy, výsledek, účinky a meze:** Soukromý getter vrací max pro přesné max, defaultImportance pro přesné default a high pro vše ostatní. I low nebo prázdný řetězec tedy vrátí high. Používá jej toDetails; nemění existující systémový kanál a neověřuje slyšitelnost. Je vykonaný v nových případech převodu specifikace.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-269c6e414292b4af"></a>
## `NotificationSpec._priority`

**ID:** `SYMBOL-269c6e414292b4af` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:88`

```dart
Priority get _priority
```

Vybere požadovaný enum priority ze stejného textového pole.

**Vstupy, výsledek, účinky a meze:** Soukromý getter vrací max pro max, defaultPriority pro default a high pro ostatní řetězce. Je synchronní bez zápisu nebo pluginového volání a používá jej toDetails. Výsledek je požadovaný parametr Android detailu, nikoli zpráva o současném pořadí nebo viditelnosti oznámení.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-118419048af3e640"></a>
## `NotificationSpec.toDetails`

**ID:** `SYMBOL-118419048af3e640` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:94`

```dart
NotificationDetails toDetails()
```

Převede společný obsah do Android detailů předaných pluginu.

**Vstupy, výsledek, účinky a meze:** Vrací NotificationDetails s AndroidNotificationDetails: zachová ID a název kanálu, prázdný popis změní na null, předá vybranou importance/priority, vibrate a původní NotificationCenter.bigText(title, body). Nenastavuje zde akční tlačítka nebo kategorii alarmu. Nezobrazí oznámení ani neplánuje čas. Nové testy vykonaly původní převod s výslovnými RAM nosiči UI parametrů; není to Flutter render nebo aktualizace skutečného kanálu.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-4b8ccefdc4a2e127"></a>
## `NotificationSpec.withPayload`

**ID:** `SYMBOL-4b8ccefdc4a2e127` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:108`

```dart
NotificationSpec withPayload(String? newPayload)
```

Vrátí novou specifikaci s vyměněným payloadem.

**Vstupy, výsledek, účinky a meze:** Přebírá nullable newPayload. Vytvoří NotificationSpec se všemi ostatními původními hodnotami včetně popisu, importance a vibrací. Původní objekt nemění; null výslovně odstraní payload v nové kopii. Používá se při doplnění identity historie. Bez I/O, serializace samotného obsahu nebo doručení.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-d47b73df494c05db"></a>
## `NotificationGateway`

**ID:** `SYMBOL-d47b73df494c05db` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:121`

```dart
class NotificationGateway
```

Vymezuje smlouvu mezi plánovačem a konkrétním zobrazovačem.

**Vstupy, výsledek, účinky a meze:** Abstraktní typ deklaruje okamžité show, plánování scheduleExact, cancel a dotaz pendingAlarmIds. Produkční implementací je PluginNotificationGateway; testovací implementace může být jiná. Je to zdrojově posouzená smlouva, nemá sama tělo, které by se vykonalo jako nativní plánovač. Konkrétní chybové výsledky je nutné ověřovat v implementaci.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-fe4640536936f44a"></a>
## `NotificationGateway.show`

**ID:** `SYMBOL-fe4640536936f44a` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:124`

```dart
Future<void> show(int id, NotificationSpec spec)
```

Deklaruje okamžité zobrazení jedné specifikace pod ID.

**Vstupy, výsledek, účinky a meze:** Abstraktní metoda přebírá int id a NotificationSpec a vrací Future\<void>. Neobsahuje vlastní implementaci, ochranu před chybou nebo potvrzení, že člověk oznámení četl. Volající musí respektovat chybovou smlouvu dodané gateway. Produkční show má samostatnou kartu; tato deklarace je zdrojový kontrakt.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-dc7506ff791f1e12"></a>
## `NotificationGateway.scheduleExact`

**ID:** `SYMBOL-dc7506ff791f1e12` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:127`

```dart
Future<bool> scheduleExact(int id, DateTime fireAt, NotificationSpec spec)
```

Deklaruje jednorázové plánování a jeho bool výsledek.

**Vstupy, výsledek, účinky a meze:** Abstraktní metoda přebírá ID, DateTime fireAt a specifikaci; vrací Future\<bool>. Zamýšlená smlouva umožňuje volajícímu přejít při false na záložní cestu. Samotná deklarace neověřuje platformu ani oprávnění. Produkční wrapper kontroluje budoucí čas, volá plugin a zachytává výjimky; skutečnou přesnost systému tato abstraktní metoda nedokládá.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-f6ae469b0125f7ce"></a>
## `NotificationGateway.cancel`

**ID:** `SYMBOL-f6ae469b0125f7ce` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:133`

```dart
Future<void> cancel(int id)
```

Deklaruje zrušení plánované nebo zobrazené položky stejného ID.

**Vstupy, výsledek, účinky a meze:** Přebírá int id a vrací Future\<void>. Abstraktní deklarace neříká, že nativní zrušení bylo potvrzené. Produkční implementace chybu potlačuje, ale jiná testovací implementace může vyhodit; takový test ověřuje hranici volajícího. Žádné vlastní provedení nebo změna předvoleb v této deklaraci není.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-61605efa61b36a64"></a>
## `NotificationGateway.pendingAlarmIds`

**ID:** `SYMBOL-61605efa61b36a64` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:136`

```dart
Future<Set<int>?> pendingAlarmIds()
```

Deklaruje tříhodnotovou odpověď o čekajících ID.

**Vstupy, výsledek, účinky a meze:** Vrací Future<Set\<int>?>: množina je známý seznam ID, prázdná množina je úspěšný výsledek bez položek a null znamená, že výsledek není znám. Není to smlouva o přečtení, zvuku nebo kompletní historii. Deklarace nemá vlastní dotaz; produkční wrapper převádí seznam pluginu a zachytává chybu.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-8fc5d5789e7287c7"></a>
## `PluginNotificationGateway`

**ID:** `SYMBOL-8fc5d5789e7287c7` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:143`

```dart
class PluginNotificationGateway
```

Překládá společné rozhraní na API lokálního notifikačního pluginu.

**Vstupy, výsledek, účinky a meze:** Uchovává jednu instanci FlutterLocalNotificationsPlugin. Implementuje show, scheduleExact, cancel a pendingAlarmIds s odlišnými chybovými výsledky. Vlastnictví typu je zdrojový rozbor, konkrétní wrappery a konstruktor se vykonaly s RAM pluginem. Není tím spuštěna produkční Flutter knihovna ani Android služba.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-de0e4767111e7983"></a>
## `PluginNotificationGateway.new`

**ID:** `SYMBOL-de0e4767111e7983` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:145`

```dart
PluginNotificationGateway([FlutterLocalNotificationsPlugin? plugin])
      : _plugin = plugin ?? FlutterLocalNotificationsPlugin()
```

Převezme dodaný plugin nebo vytvoří výchozí instanci.

**Vstupy, výsledek, účinky a meze:** Přebírá nepovinný plugin a uloží jej do _plugin; při null vytvoří FlutterLocalNotificationsPlugin. Sám plugin neinicializuje, nezakládá kanál a neposílá žádný požadavek. Produkční služby mohou předat svou instanci; testy dodávají výslovné rozhraní. Konstrukce původního wrapperu byla v nových případech vykonána.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-352b4595d2f8ec1b"></a>
## `PluginNotificationGateway.show`

**ID:** `SYMBOL-352b4595d2f8ec1b` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:150`

```dart
Future<void> show(int id, NotificationSpec spec)
```

Předá okamžité zobrazení pluginu bez vlastního catch.

**Vstupy, výsledek, účinky a meze:** Přebírá ID a specifikaci. Volá _plugin.show s titulkem, tělem, výsledkem spec.toDetails a payloadem a přímo vrací jeho Future. Chyba pokračuje volajícímu; tento wrapper nezapisuje markery nebo historii. Test potvrdil předané parametry i propagovanou chybu RAM pluginu. Neověřuje skutečný zvuk, nativní kanál nebo přečtení.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-7e7d718f400d3d5a"></a>
## `PluginNotificationGateway.scheduleExact`

**ID:** `SYMBOL-7e7d718f400d3d5a` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:159`

```dart
Future<bool> scheduleExact(
    int id,
    DateTime fireAt,
    NotificationSpec spec,
  )
```

Převede budoucí okamžik přes UTC a zkusí jednorázové plánování.

**Vstupy, výsledek, účinky a meze:** Z fireAt vytvoří skutečný tz.TZDateTime v tz.UTC a odmítne čas, který není přísně po současném UTC okamžiku. Potom čeká na zonedSchedule s exactAllowWhileIdle, absoluteTime, obsahem a payloadem specifikace. Po návratu vrací true; jakoukoli zachycenou výjimku mění na false. Nemá vlastní platformní bránu ani opakování. Převod zachování epochy se vykonal původní knihovnou timezone 0.9.4; plugin byl RAM. Nejde o nativní doručení, načtenou profilovou databázi pásem nebo důkaz přesnosti budíku.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-6ca4001cadbf8979"></a>
## `PluginNotificationGateway.cancel`

**ID:** `SYMBOL-6ca4001cadbf8979` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:200`

```dart
Future<void> cancel(int id)
```

Zkusí zrušit dané ID a potlačí chybu pluginu.

**Vstupy, výsledek, účinky a meze:** Přebírá int id, čeká na _plugin.cancel a jakoukoli výjimku zachytí. Návrat je void bez bool potvrzení. Nemění předvolby ExactAlarmScheduler, jeho sérii nebo nároky; to musí udělat volající. Test vykonal skutečné tělo wrapperu s úspěchem i vyhozenou RAM chybou a zaznamenal požadované ID.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-5ebd3f0720f8e96f"></a>
## `PluginNotificationGateway.pendingAlarmIds`

**ID:** `SYMBOL-5ebd3f0720f8e96f` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:209`

```dart
Future<Set<int>?> pendingAlarmIds()
```

Vrátí množinu ID z plánovacího seznamu pluginu nebo neznámé null.

**Vstupy, výsledek, účinky a meze:** Čeká na pendingNotificationRequests, mapuje každou položku přes id a převádí na množinu, takže opakovaná ID sloučí. Chyba dotazu nebo mapování vede přes catch k null. Místní nativní zdroj pluginu čte uložený plánovací seznam; nejde o potvrzené přečtení. Testy rozlišily známou prázdnou množinu, duplicity a neznámý výsledek při chybě.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-7361c1fcd0fc61d6"></a>
## `PluginNotificationGateway.pendingAlarmIds.@map:1`

**ID:** `SYMBOL-7361c1fcd0fc61d6` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:213`

**Pojmenovaná událost:** `gateway.pendingRequestToId`.

```dart
(e)
```

Převede jeden čekající pluginový záznam na jeho ID.

**Vstupy, výsledek, účinky a meze:** Událost gateway.pendingRequestToId přebírá položku PendingNotificationRequest a vrací její int id. Neověřuje čas, historii nebo stav doručení. Nadřazené toSet sloučí duplicity; chybu této mapovací fáze zachytává celé pendingAlarmIds. Původní callback se vykonal v nových případech.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-5f0018113020ebdd"></a>
## `ArmedOccurrence`

**ID:** `SYMBOL-5f0018113020ebdd` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:221`

```dart
class ArmedOccurrence
```

Spojuje jeden výskyt s jeho notifikační a historickou identitou.

**Vstupy, výsledek, účinky a meze:** Neměnný datový typ má int notifId a nullable String histId. Cílový čas nenese uvnitř: určuje jej primární marker nebo klíč mapy série. Používá jej lookup a odstranění výskytu a navazující denní doručení. Vlastnictví typu je zdrojový rozbor; konstrukce objektů proběhla v původních parsovacích větvích.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-c18b62d972e5bc98"></a>
## `ArmedOccurrence.new`

**ID:** `SYMBOL-c18b62d972e5bc98` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:225`

```dart
const ArmedOccurrence(this.notifId, this.histId)
```

Uloží ID a nullable historickou identitu bez další validace.

**Vstupy, výsledek, účinky a meze:** Konstantní konstruktor přebírá notifId a histId a přiřadí je neměnným polím. Neověřuje rozsah ID, existenci historie nebo skutečně nasazený budík. Nevytváří timer ani zápis do úložiště. Vykonán při vytváření původních položek série a dříve při lookupu primárního výskytu.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-a8e8d7a079bf700e"></a>
## `ArmedOccurrence.toString`

**ID:** `SYMBOL-a8e8d7a079bf700e` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:230`

```dart
String toString()
```

Vytvoří krátký diagnostický text výskytu.

**Vstupy, výsledek, účinky a meze:** Vrací řetězec ArmedOccurrence(notifId, histId) podle uložených polí, bez dotazu na plugin nebo předvolby. Nejde o serializační formát série nebo důkaz existence historie. Tento triviální diagnostický obal má zdrojový druh důkazu; nové runtime případy používají skutečná pole a tuto metodu samostatně nevykonávaly.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-02587c311e8d26a4"></a>
## `ExactAlarmScheduler`

**ID:** `SYMBOL-02587c311e8d26a4` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:234`

```dart
class ExactAlarmScheduler
```

Sdružuje stavové a serializační pomůcky souhry budíku se smyčkou.

**Vstupy, výsledek, účinky a meze:** Statický nástrojový typ definuje fallbackGrace3min a prefixy pro primární čas, sérii a nárok. Neobsahuje vlastní timer ani službu: plánování do pluginu dělá gateway a pořadí doručování volající. Nabízí lookup přesného času, čtení/zápis série, odstranění výskytu, heuristiku pending a neatomický nárok. Vlastnictví typu je zdrojový rozbor; jednotlivá původní těla mají nové nebo dříve převzaté runtime důkazy.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-056e2e5911e83f1c"></a>
## `ExactAlarmScheduler._`

**ID:** `SYMBOL-056e2e5911e83f1c` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:236`

```dart
ExactAlarmScheduler._()
```

Zakáže běžné vytváření instance statického pomocníka.

**Vstupy, výsledek, účinky a meze:** Soukromý bezparametrový konstruktor má prázdné tělo. Nezíská úložiště, plugin, zámek nebo oprávnění. Veřejné operace se používají staticky; konstruktor má pouze zdrojový přezkum a nevydává se za vykonanou plánovací operaci.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-bfc9136ebd72f8ca"></a>
## `ExactAlarmScheduler.setArmed`

**ID:** `SYMBOL-bfc9136ebd72f8ca` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:279`

```dart
static Future<void> setArmed(
    SharedPreferences prefs,
    int id,
    DateTime? fireAt,
  )
```

Uloží nebo odstraní primární čas budíku v předvolbách.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs, ID a nullable fireAt. Pro nenull uloží epochové milisekundy pod exact_alarm_armed_ID, pro null odstraní klíč. Nevolá plugin a neověřuje bool potvrzení úložiště. Výjimka se může propagovat, protože vlastní catch nemá. Nový případ odlišil místní cache a zvolený neúspěšný perzistentní výsledek; předchozí doručovací testy tuto metodu rovněž vykonaly.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-5ed04e2dffbf7e2d"></a>
## `ExactAlarmScheduler.isArmedFor`

**ID:** `SYMBOL-5ed04e2dffbf7e2d` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:293`

```dart
static bool isArmedFor(SharedPreferences prefs, int id, int fireAtMs)
```

Porovná požadovaný čas pouze s primárním markerem.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs, ID a fireAtMs. Vrací přesnou rovnost int hodnoty exact_alarm_armed_ID s požadovaným časem. Nečte sérii, plugin ani dnešní den. Pro sériové denní připomínky musí volající použít armedOccurrenceFor. Nové případy potvrdily, že samotný záznam v sérii nevede přes tento helper k true.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-72aa7e09e6540f72"></a>
## `ExactAlarmScheduler.armedSeries`

**ID:** `SYMBOL-72aa7e09e6540f72` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:301`

```dart
static Map<int, ArmedOccurrence> armedSeries(
    SharedPreferences prefs,
    int baseId,
  )
```

Načte JSON sérii do mapy časů a výskytů.

**Vstupy, výsledek, účinky a meze:** Nejprve přečte String pod exact_alarm_series_baseId; toto čtení je před try a jeho chyba může propagovat. Null nebo prázdný text vrátí prázdnou mapu. U JSON mapy prochází položky, přeskočí neparsovatelný čas a chybějící tvar, num ID převede na int a nullable histId na String. Typová výjimka uvnitř parsování vrátí přes catch prázdnou mapu včetně ztráty dříve načtené části. Není to dotaz na OS. Nové typové hrany doplňují dřívější vykonání při doručování.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-a501ec4b006b8c58"></a>
## `ExactAlarmScheduler.armedSeries.@forEach:1`

**ID:** `SYMBOL-a501ec4b006b8c58` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:314`

**Pojmenovaná událost:** `armedSeries.decodeEntry`.

```dart
(key, value)
```

Zpracuje jednu časovou položku serializované série.

**Vstupy, výsledek, účinky a meze:** Událost armedSeries.decodeEntry přebírá klíč a hodnotu. Klíč zkusí převést na int, požaduje neprázdný List a nenull číselné první pole; ID odřízne přes toInt a nepovinné druhé pole přetypuje na String?. Zapíše ArmedOccurrence do lokální mapy. Špatný tvar může přeskočit, ale chybný typ ID/historie může vyhodit až do catch celé armedSeries. Neověřuje rozsah času ani skutečný budík.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-be5aeb7e25e638a5"></a>
## `ExactAlarmScheduler.setArmedSeries`

**ID:** `SYMBOL-be5aeb7e25e638a5` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:330`

```dart
static Future<void> setArmedSeries(
    SharedPreferences prefs,
    int baseId,
    Map<int, ArmedOccurrence> series,
  )
```

Uloží celou dodanou mapu výskytů nebo odstraní prázdnou sérii.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs, baseId a Map<int,ArmedOccurrence>. Prázdná mapa odstraní exact_alarm_series_baseId. Jinak vytvoří JSON, kde každý čas je String a hodnota seznam notifId/histId, a uloží jej jako String. Nemá vlastní catch, atomickou koordinaci s jinými klíči ani ověření bool zápisu. Neplánuje ani neruší pluginové budíky. Vykonáno nově i v předchozím podpůrném důkazu.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-0cbb38ec70097e19"></a>
## `ExactAlarmScheduler.setArmedSeries.@map:1`

**ID:** `SYMBOL-0cbb38ec70097e19` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:345`

**Pojmenovaná událost:** `armedSeries.encodeEntry`.

```dart
(at, occ)
```

Připraví jednu mapovou položku pro JSON zápis série.

**Vstupy, výsledek, účinky a meze:** Událost armedSeries.encodeEntry přebírá int at a ArmedOccurrence. Vrací MapEntry s textovým časem a seznamem [notifId,histId], který zachovává nullable historii. Neformátuje místní datum, nezaokrouhluje čas a nesahá do úložiště. Ukládání provede až nadřazená metoda. Původní callback byl vykonán v nových serializačních případech.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-90468e04fcde7e1c"></a>
## `ExactAlarmScheduler.armedOccurrenceFor`

**ID:** `SYMBOL-90468e04fcde7e1c` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:354`

```dart
static ArmedOccurrence? armedOccurrenceFor(
    SharedPreferences prefs,
    int baseId,
    int fireAtMs, {
    String? primaryHistId,
  })
```

Najde přesný výskyt s předností primárního markeru.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs, baseId, fireAtMs a nullable primaryHistId. Při přesné shodě primárního času vrátí ArmedOccurrence(baseId,primaryHistId); jinak vrátí položku armedSeries[fireAtMs], případně null. Nenastavuje nový čas ani nic nezobrazuje. Výjimka počátečního čtení se může propagovat. Původní lookup byl vykonán v dříve převzatých případech denní připomínky; ty se znovu nepřičítají.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-4fbc4101f90de416"></a>
## `ExactAlarmScheduler.forgetOccurrence`

**ID:** `SYMBOL-4fbc4101f90de416` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:371`

```dart
static Future<void> forgetOccurrence(
    SharedPreferences prefs,
    int baseId,
    int fireAtMs,
  )
```

Odstraní jen záznam daného času z primární evidence a série.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs, baseId a fireAtMs. Pokud primární čas odpovídá, odstraní jej přes setArmed(null). Potom přečte sérii, odstraní případnou shodnou položku a jen při odstranění sérii znovu uloží. Zbytek série zůstává. Nemá vlastní catch nebo rollback a nevolá plugin.cancel. Původní tělo už vykonaly denní doručovací případy včetně chyby před chráněným blokem volajícího; tento důkaz se odkazuje bez opakovaného součtu.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-2706da484b6f030f"></a>
## `ExactAlarmScheduler.wasDelivered`

**ID:** `SYMBOL-2706da484b6f030f` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:387`

```dart
static bool wasDelivered(Set<int>? pending, int id)
```

Vyhodnotí absenci ID ve známém pending seznamu jako technický signál.

**Vstupy, výsledek, účinky a meze:** Přebírá nullable množinu pending a int id. Null vrací false; jinak vrací !pending.contains(id). Bez I/O a bez vlastního časového nebo historického ověření. Je to podklad pro deduplikaci smyčky a budíku, nikoli potvrzení přečtení, zvuku nebo provedené léčby. Původní obě větve již byly vykonány v předchozích doručovacích případech.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-d1e1da8f4c4eb46b"></a>
## `ExactAlarmScheduler.tryClaim`

**ID:** `SYMBOL-d1e1da8f4c4eb46b` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:405`

```dart
static Future<bool> tryClaim(
    SharedPreferences prefs, {
    required String key,
    required int stamp,
  })
```

Zkusí získat neatomický nárok na jeden stamp.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs, key a stamp. Vytvoří text stamp|isolateTag|sequence, uloží jej pod notif_claim_key, reloadne a přečte zpět. False vrátí jen pro jiný nenull text s parsovatelným stejným stamp. Chybějící text, starý či neparsovatelný stamp a chyba vedou k true. Není to CAS a dva blízké průchody mohou uspět. Nový případ neparsovatelného cizího textu doplňuje dříve vykonané vlastnické a chybové větve.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-cb4caec7593468fa"></a>
## `ExactAlarmScheduler.releaseClaim`

**ID:** `SYMBOL-cb4caec7593468fa` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:442`

```dart
static Future<void> releaseClaim(
    SharedPreferences prefs,
    String key,
  )
```

Pokusí se odstranit nárok bez porovnání jeho vlastníka.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs a key, odstraní notif_claim_key a potlačí jakoukoli chybu. Nemá stamp nebo token vlastníka, proto neověřuje, zda klíč stále patří tomuto běhu. Bool výsledku se nevyhodnocuje. Nový případ potvrdil odstranění dodané cizí značky; nejde o skutečný více-isolate souběh nebo potvrzení perzistentního výmazu.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).

<a id="symbol-a2ef010b706adadf"></a>
## `ExactAlarmScheduler.payloadWithHistId`

**ID:** `SYMBOL-a2ef010b706adadf` · **Umístění:** `mobile/lib/core/services/exact_alarm_scheduler.dart:454`

```dart
static String payloadWithHistId(String histId, String? basePayload)
```

Sestaví JSON payload s přepsanou identitou historie.

**Vstupy, výsledek, účinky a meze:** Přebírá histId a nullable základní JSON řetězec. Použije pouze dekódovaný Map<String,dynamic>; jiný typ, nevalidní, prázdný nebo null vstup znamenají prázdný základ. Původní NotificationCenter.payloadFor zachová ostatní položky a přepíše histId. Výsledek je čistý String bez zápisu historie, zobrazení nebo přístupu k předvolbám. Nové případy ověřily zachování směrovacích polí i návrat pouze histId při nepoužitelném základu.

**Souvislosti:** [Specifikace, UTC, série, pending a nárok](../../technika/presne-budiky.md), [konkrétní denní doručení](../../technika/cgm-pripominky-a-kontroly.md).
