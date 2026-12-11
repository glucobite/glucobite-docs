# Reference mobilu: fronta plánovaných oznámení

[Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md)

Všech 25 inventarizovaných definic ScheduledNotificationQueue a interního nosiče. Vstupy, výstupy, účinky a vazby jsou individuálně vyložené. Nových 35 scénářů má výslovné RAM hranice; u každé definice je uvedeno, zda se skutečně nově vykonala. Typová odpovědnost není automaticky runtime důkaz.

<a id="symbol-b96962a73b265df5"></a>
## `ScheduledNotificationQueue`

**ID:** `SYMBOL-b96962a73b265df5` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:10`

```dart
class ScheduledNotificationQueue
```

Spravuje vybrané časované připomínky současně jako uloženou frontu a požadavky na systémové budíky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Statická třída vlastní JSON scheduled_notif_queue a fired značky podle ID; konkrétní obsah a termín dodávají volající služby. Enqueue přidává záměr i systémové plánování, drain zajišťuje záložní doručení a reconcileAlarms budoucí obnovu. Používají ji pizza 30, tlak 42, kontrola 50/51, senzory, souhlasy a starší odložení per. Denní dávková série 4500 a reaktivní CGM alarmy mají jiné cesty. Položky nenesou identitu účtu; úklid je odpovědností konkrétních služeb a AccountSwitchCleanup. Preference nejsou transakční fronta; místní cache a nativní pending mají vlastní meze. Pořadí zapisování a význam textu jsou součástí smlouvy, nikoli potvrzením skutečného přečtení či podání.

**Ověření:** Zdrojový přezkum; tato definice nemá v nové sadě přímé vykonání. U cancel callbacku rodič běžel nad prázdným seznamem, takže callback nebyl vyhodnocen.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-d5ace02d55a0ff1c"></a>
## `ScheduledNotificationQueue._`

**ID:** `SYMBOL-d5ace02d55a0ff1c` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:50`

```dart
ScheduledNotificationQueue._()
```

Brání běžnému vytváření instance statické fronty.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Soukromý prázdný konstruktor nemá vstupy, návratový údaj ani úložné nebo platformní účinky. Veřejné použití je přes statické metody. V novém nosiči není důvod vytvářet instanci; její odpovědnost je zdrojová, nikoli automaticky vykonaný alarm.

**Ověření:** Zdrojový přezkum; tato definice nemá v nové sadě přímé vykonání. U cancel callbacku rodič běžel nad prázdným seznamem, takže callback nebyl vyhodnocen.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-a3a325839273ccd4"></a>
## `ScheduledNotificationQueue._claimKey`

**ID:** `SYMBOL-a3a325839273ccd4` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:63`

```dart
static String _claimKey(int id)
```

Odvodí název nároku pro jednu notifikační identitu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přijímá int id, vrací String sched_\<id>. Sám nerozlišuje termín; ten dostává ExactAlarmScheduler.tryClaim zvlášť jako stamp v epochových ms. Volají enqueue/cancel/forget při úklidu a drain při evidování. Nevytváří nárok ani nevaliduje rozsah ID.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-490d1e899fb4a518"></a>
## `ScheduledNotificationQueue.enqueue`

**ID:** `SYMBOL-490d1e899fb4a518` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:71`

```dart
static Future<void> enqueue({
    required int id,
    required DateTime fireAt,
    required String title,
    required String body,
    required String channelId,
    required String channelName,
    String channelDesc = '',
    String importance = 'high', // 'max' | 'high' | 'default'
    bool vibrate = true,
    String? payload,
    NotificationGateway? gateway,
    // ⭐ V1-E / M46 (D007): volitelná „opožděná" varianta textu. Když smyčka
    // doručuje položku o víc než [lateAfter] po `fireAt`, použije
    // [lateTitle]/[lateBody] místo [title]/[body]. ⛔ Nic nemaže a nic
    // neexpiruje — jen jinak označí, že jde o STARÝ plán.
    Duration? lateAfter,
    String? lateTitle,
    String? lateBody,
    // ⭐ V4-A / O4 (PREDAT P8, D007): text JEN pro OS budík. Budík doručuje
    // Android bez Dartu (i po restartu telefonu, kdy ho plugin přenasadí
    // a pustí hned) — neví tedy, jestli je pozdě. Volající sem dá text, který
    // se „opožděně" umí označit sám (např. s časem plánu). Smyčka ([drain])
    // dál používá [body] / [lateBody]. `null` = budík má [body] (jako dřív).
    String? alarmBody,
    // ⭐ V4-A / M49 (Q15 A): klíč bool preference. Když je v okamžiku doručení
    // `false` (uživatel připomínky vypnul), smyčka položku NEDORUČÍ a zahodí
    // ji (a [reconcileAlarms] ji už nepřenasadí). `null` / chybějící klíč /
    // `true` = doručit (fail-open). ⛔ Nepoužívat pro alarmy glykémie.
    String? enabledPrefKey,
  })
```

Uloží nebo nahradí naplánovanou položku a pokusí se nasadit její systémový budík.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přijímá ID, DateTime termín, text/kanál, důležitost, vibrace a volitelné payload/gateway/opožděný text/alarmBody/klíč enabled preference. Získá prefs a reload, vytvoří nové histId, odstraní všechny položky shodného ID a přidá novou mapu s fireAt epochms. Opožděné parametry uloží jen při nenull lateAfter i lateBody; lateTitle samostatně nestačí. Nejdříve persistuje frontu, odstraní fired marker a uvolní nárok. Teprve potom scheduleExact se specifikací pro budík a payloadem obsahujícím stejné histId; marker nastaví jen při true. False plánování zachová frontu pro smyčku. Neověřuje enabledPref v okamžiku zařazení, nedělá medicínský výpočet ani lokální kontrolu minulého času. Future\<void> nemá vlastní catch a nevrací potvrzení budoucího zobrazení. Reload na začátku nezajišťuje atomické sloučení se všemi pozdějšími cizími zápisy.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-2400b614b007fad4"></a>
## `ScheduledNotificationQueue.enqueue.@removeWhere:1`

**ID:** `SYMBOL-2400b614b007fad4` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:113`

```dart
(e)
```

Před novým zařazením odstraní všechny položky stejného ID.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Událost queue.enqueue.replaceId. Pro mapu e vrací e[id]==dodané id, bez porovnání času. Běží nad dekódovaným seznamem v rodiči, sám neprovádí persist ani cancel. Tím nahrazuje záměr pro stejné ID; nová histId se vytváří i při stejném termínu.

**Pojmenovaná událost:** `queue.enqueue.replaceId`.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-ebde9e83f21ea23d"></a>
## `ScheduledNotificationQueue.cancel`

**ID:** `SYMBOL-ebde9e83f21ea23d` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:160`

```dart
static Future<void> cancel(
    int id, {
    FlutterLocalNotificationsPlugin? plugin,
    NotificationGateway? gateway,
  })
```

Odstraní položku i související značky a požádá o zrušení budíku nebo dlaždice.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přijímá int id a volitelný plugin/gateway. Reloadne prefs, odstraní všechny mapy se stejným ID a frontu zapisuje jen při změně délky. Potom odstraní fired marker, primární armed marker a nárok a vždy volá gateway.cancel, i bez původní položky. Použití vlastní gateway má přednost před pluginem. Bez vlastního catch nebo transakce může chyba přeskočit pozdější nativní krok; produkční gateway zase může chybu cancel pohltit. Nemaže obecnou historii oznámení a není doklad skutečně zmizelé dlaždice.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-504c864b4aad9a1b"></a>
## `ScheduledNotificationQueue.cancel.@removeWhere:1`

**ID:** `SYMBOL-504c864b4aad9a1b` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:170`

```dart
(e)
```

Vyřadí z uloženého seznamu všechny položky rušeného ID.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Událost queue.cancel.removeId. Boolean e[id]==id ignoruje čas a ostatní obsah; odstraní i více shodných položek, pokud byly v úložišti. Volá jej pouze rodič před svým zápisem a úklidem markerů. Nemá vlastní platformní účinky.

**Pojmenovaná událost:** `queue.cancel.removeId`.

**Ověření:** Zdrojový přezkum; tato definice nemá v nové sadě přímé vykonání. U cancel callbacku rodič běžel nad prázdným seznamem, takže callback nebyl vyhodnocen.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-4a300c4c2bc5c5e5"></a>
## `ScheduledNotificationQueue.wasFired`

**ID:** `SYMBOL-4a300c4c2bc5c5e5` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:184`

```dart
static bool wasFired(SharedPreferences prefs, int id, int fireAtMs)
```

Porovná fired značku s přesným plánovaným okamžikem jedné instance.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přijímá prefs, id a fireAtMs v epochových ms, vrací getInt(sched_notif_fired_\<id>)==fireAtMs. Nenull marker pro jiný čas nestačí. Sám neověřuje zobrazení a neprovádí reload. Typová chyba getteru může vyhodit. Používá se také v kompatibilní obsluze pizza připomínky a při vypnutí jejího plánu.

**Ověření:** Zdrojový přezkum; tato definice nemá v nové sadě přímé vykonání. U cancel callbacku rodič běžel nad prázdným seznamem, takže callback nebyl vyhodnocen.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-81753bc94e0fda90"></a>
## `ScheduledNotificationQueue.isQueuedFor`

**ID:** `SYMBOL-81753bc94e0fda90` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:188`

```dart
static bool isQueuedFor(SharedPreferences prefs, int id, DateTime fireAt)
```

Zjistí, zda cache fronty obsahuje stejné ID a čas.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pro id a fireAt DateTime porovná numerické položky id/fireAt převedené toInt s ID a epochovými ms. Při shodě vrátí true, jinak false. Nečte OS budíky, armed/fired markery, obsah ani enabled preference a neprovádí reload. Chybný nenumerický typ může vyhodit. BpReminderService používá true jako ochranu před zbytečným znovuzařazením, které by odstranilo fired marker.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-7484c51c3692b9e4"></a>
## `ScheduledNotificationQueue.reconcileAlarms`

**ID:** `SYMBOL-7484c51c3692b9e4` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:204`

```dart
static Future<int> reconcileAlarms(
    SharedPreferences prefs, {
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Zkontroluje budoucí platné položky a obnoví jejich chybějící systémové plánování.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Dostává prefs, volitelnou gateway/now; sám prefs před čtením nereloaduje. Do budoucího seznamu bere jen nenull numerická id/fireAt, String channelId a fireAt přísně větší než nowMs. Budoucí vypnuté položky odstraní přes _persistWithout, vymaže jejich armed marker a volá cancel. Pokud ostatní budoucí nejsou, vrátí 0. Jinak jednou získá pending; známý pending se shodným markerem dovolí zachování, null naopak vede k přenasazení. Nenull staré actions odstraní a vynutí nové plánování bez tlačítek; při potřebě doplní histId. Spec používá alarmBody. Každému požadavku aktualizuje marker a počítá jen true. Pokud měnil mapy, nakonec zapisuje původně čtený list bez vypnutých položek; nejde o atomický merge aktuální cizí cache. Nezpracuje splatné položky ani fired markery. Future\<int> je počet kladných schedule odpovědí, ne doručenek; vlastní catch chybí.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-7e0318b4d1304d29"></a>
## `ScheduledNotificationQueue.reconcileAlarms.@where:1`

**ID:** `SYMBOL-7e0318b4d1304d29` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:299`

```dart
(e)
```

Při zpětném zápisu změněného seznamu vynechá již odstraněné vypnuté instance.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Událost queue.reconcile.persistEnabledEntries. Vrací negaci pryc.contains(_key(e)) pro dvojici ID a času. Pracuje nad původním list v rodiči a nezajišťuje jeho čerstvost vůči jinému isolatu. Neprovádí nový getter enabled, nativní cancel ani vlastní persist.

**Pojmenovaná událost:** `queue.reconcile.persistEnabledEntries`.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-bb70c14ba91323d1"></a>
## `ScheduledNotificationQueue.isDisabledByPref`

**ID:** `SYMBOL-bb70c14ba91323d1` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:305`

```dart
static bool isDisabledByPref(
    SharedPreferences prefs,
    Map<String, dynamic> e,
  )
```

Rozpozná výslovně vypnutou preferenci konkrétní položky.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Mapový enabledPref musí být neprázdný String; jinak false. Pro takový klíč vrátí prefs.getBool(key)==false. Chybějící hodnota nebo true tedy znamenají nevyřadit. Neprovádí reload, catch nebo lékařské rozhodnutí. Getter pro jiný uložený typ může vyhodit, není univerzálně fail-open pro poškozené typy. Používá ji drain a reconcile, ne enqueue; současný pizza caller má při vypnutí navíc vlastní explicitní cancel.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-a29c6bf377638158"></a>
## `ScheduledNotificationQueue.forget`

**ID:** `SYMBOL-a29c6bf377638158` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:316`

```dart
static Future<void> forget(int id, {SharedPreferences? prefs})
```

Uklidí frontu a plánovací stopy po doručení bez zavření zobrazené dlaždice.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přijímá id a volitelné prefs, jinak získá singleton. Reloadne, odstraní všechny položky ID, při změně zapíše list, vymaže armed marker a uvolní nárok. Fired marker ponechá a plugin/gateway vůbec nevolá. Liší se od cancel, které smí zavřít tile a maže fired. Používá se při úklidu doručené pizza připomínky. Nemá vlastní catch a odstranění není omezené jen na jeden fireAt.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-0ab9dfe14b49b765"></a>
## `ScheduledNotificationQueue.forget.@removeWhere:1`

**ID:** `SYMBOL-0ab9dfe14b49b765` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:326`

```dart
(e)
```

Z úklidového seznamu odstraní položky zapomínaného ID.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Událost queue.forget.removeId. Boolean e[id]==id nerozlišuje termín nebo histId. Sám neovlivní zobrazené oznámení, fired marker či historii. Vyhodnocuje jej rodič po reloadu; persist zůstává v rodiči.

**Pojmenovaná událost:** `queue.forget.removeId`.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-c2efc2a92e505aaf"></a>
## `ScheduledNotificationQueue._read`

**ID:** `SYMBOL-c2efc2a92e505aaf` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:334`

```dart
static List<Map<String, dynamic>> _read(SharedPreferences prefs)
```

Dekóduje položky JSON fronty z místní cache preferencí.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přijímá prefs, nejprve getString(scheduled_notif_queue) mimo try. Null/prázdný text dá prázdný seznam. JSON musí být List; uvnitř zůstanou jen Map<String,dynamic>, ostatní prvky vyfiltruje. Chyba dekódování nebo nesprávný vrchní tvar vede na prázdný list, ale špatný typ samotné preference může vyhodit před catch. Vnitřní pole map nevaliduje, nic neopravuje ani neukládá a nedělá reload. Prázdný návrat není důkaz prázdné platformní fronty.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-3673a4c0c006bda4"></a>
## `ScheduledNotificationQueue._specOf`

**ID:** `SYMBOL-3673a4c0c006bda4` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:345`

```dart
static NotificationSpec _specOf({
    required String title,
    required String body,
    required String channelId,
    required String channelName,
    required String channelDesc,
    required String importance,
    required bool vibrate,
    required String? payload,
  })
```

Vytvoří notifikační specifikaci bez starých akčních tlačítek.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pojmenované argumenty jsou title/body/channelId/channelName/channelDesc/importance/vibrate a nullable payload; vrací NotificationSpec se stejnými hodnotami. Nenastavuje čas, histId, enabled ani léčebnou velikost a nevolá platformu. Staré actions nejsou součástí konstrukce. Používají ji enqueue a převod mapy; skutečnou interpretaci důležitosti vlastní specifikace/gateway.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-09768bc9bba18870"></a>
## `ScheduledNotificationQueue._specFromEntry`

**ID:** `SYMBOL-09768bc9bba18870` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:368`

```dart
static NotificationSpec _specFromEntry(
    Map<String, dynamic> e,
    String payload, {
    bool proBudik = false,
  })
```

Převede uloženou mapu na běžný nebo budíkový text.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přijímá e, připravený String payload a proBudik defaultfalse. Title/body chybějící použije prázdné; v budíkové větvi má nenull alarmBody přednost před body. ChannelId musí být String, channelName má fallback na něj, popis je prázdný, importance high a vibrate true při chybění. Nesprávné typy as mohou vyhodit. Neřeší zpoždění, to dělá _lateVariant jen pro smyčku; histId nepřidává, dostává hotový payload. Žádný vlastní show nebo zápis.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-092dbe04f417f2a5"></a>
## `ScheduledNotificationQueue._lateVariant`

**ID:** `SYMBOL-092dbe04f417f2a5` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:387`

```dart
static NotificationSpec _lateVariant(
    Map<String, dynamic> e,
    NotificationSpec spec, {
    required int nowMs,
    required int fireAt,
  })
```

Při dosažené hranici zpoždění použije uložené vysvětlení opožděného plánu.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Vstup je mapa, původní spec, nowMs a fireAt v epochových ms. Bez číselného lateAfterMs nebo nenull neprázdného lateBody vrátí původní objekt. Při nowMs-fireAt<lateAfterMs jej také zachová; rovnost už přepíná. Nový spec mění tělo a volitelně titulek, kanál/důležitost/vibrace/payload ponechá. Nemění čísla v podkladu ani neexpiruje položku; nulový/záporný práh nemá vlastní validaci. Používá se pouze ve smyčkové show větvi, nikoli v record-only textu původního OS budíku.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-adf0ba95edc93b70"></a>
## `ScheduledNotificationQueue.drain`

**ID:** `SYMBOL-adf0ba95edc93b70` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:414`

```dart
static Future<void> drain(
    SharedPreferences prefs,
    FlutterLocalNotificationsPlugin? plugin, {
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Doručí splatné položky záložní smyčkou nebo doplní historii po systémovém budíku.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Přijímá prefs, nullable plugin, volitelnou gateway/now. Nejprve maže fired markery, jejichž plánovaný epochový čas je starší než 7 d přísně; neexpiruje tím celou frontu. Z cache vybere položky v pořadí: chybné id/channel k odstranění, budoucí ponechat, splatné výslovně vypnuté vyřadit a smazat armed bez gatewaycancel, přesný fired vyřadit, armed během prvních 3min ponechat. Chybějící fireAt použije 0; jiné chybné numerické typy mohou vyhodit. Zbylé due dostanou jediný pending dotaz jen když některá má armed. Každá žádá nárok na ID+čas; armed s chybějícím ID v pending jde jen do historie, ostatní do show. Nejprve zpracuje všechny show, potom record-only, neřadí časově. Show u armed nejdříve cancel a cleararmed; při chybě markerfired nevytvoří a položku ponechá k opakování. Po úspěchu/record-only teprve fired, cleararmed, _persistWithout a historie, finallyrelease. Payload/spec/histId převody a některé počáteční zápisy jsou mimo tyto catch/finally; nelze slibovat bezvýjimečný celý běh. Žádný zápis skutečné dávky, vlastní reload při vstupu nebo transakční merge. Vrací Future\<void>, ne počet či potvrzení vnímaných upozornění.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-0b0d398a789ca419"></a>
## `ScheduledNotificationQueue.drain.@any:1`

**ID:** `SYMBOL-0b0d398a789ca419` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:500`

```dart
(d)
```

Určí, zda je pro tento běh nutné jednou přečíst systémový pending seznam.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Událost queue.drain.needsPending. Pro _DueEntry vrací jeho bool armed; any skončí při prvním true. Když nikdo armed nemá, rodič platformní pending nečte a může rovnou použít smyčku. Toto je pouze optimalizace dotazu, nikoli rozhodnutí o skutečném doručení jednotlivé položky.

**Pojmenovaná událost:** `queue.drain.needsPending`.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-7cdcda5c8fb6d4ad"></a>
## `ScheduledNotificationQueue._key`

**ID:** `SYMBOL-7cdcda5c8fb6d4ad` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:588`

```dart
static String _key(Map<String, dynamic> e)
```

Označí instanci kombinací notifikačního ID a plánovaného času.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Z mapy převede numerická id/fireAt toInt a spojí jako id@epochms. Chybějící čísla vedou na textnull, nesprávný typ může vyhodit. Klíč se používá jen k množině spotřebovaných/rušených instancí při persistu, není tajným tokenem nebo univerzálním ID člověka. Odlišný čas stejného ID je jiná instance.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-2f47d0e9d0ffc1af"></a>
## `ScheduledNotificationQueue._persistWithout`

**ID:** `SYMBOL-2f47d0e9d0ffc1af` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:591`

```dart
static Future<void> _persistWithout(
    SharedPreferences prefs,
    Set<String> consumed,
  )
```

Zapíše cache fronty po odstranění konkrétních spotřebovaných instancí.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Dostává prefs a Set\<String> consumed id@fireAt. Znovu zavolá _read nad stejným objektem preferencí, odstraní shodné klíče a setString zapíše JSON. Jiné klíče v právě čtené cache zachová, ale nevolá reload ani atomickou operaci. Samostatná cache isolatu proto nemusí obsahovat položku zapsanou mezitím jiným během; komentář o aktuálním sloučení nelze číst jako záruku. Volají drain a odstranění vypnutých future položek v reconcile. Boolean úspěchu setString nevyhodnocuje, výjimka se propaguje.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-918a26d9751f77f3"></a>
## `ScheduledNotificationQueue._persistWithout.@removeWhere:1`

**ID:** `SYMBOL-918a26d9751f77f3` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:598`

```dart
(e)
```

Vybere pouze instance označené k odebrání z právě čtené cache.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Událost queue.persist.removeConsumedInstance. Boolean consumed.contains(_key(e)) porovnává ID i plánovaný čas, takže při čerstvé cache ponechá nové přeplánování stejného ID na jiný okamžik. Neprovádí reload, zámek nebo zápis, a proto sám nezaručuje zachování cizí položky, která v cache chybí.

**Pojmenovaná událost:** `queue.persist.removeConsumedInstance`.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-da850e7799dbb852"></a>
## `_DueEntry`

**ID:** `SYMBOL-da850e7799dbb852` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:603`

```dart
class _DueEntry
```

Nese jeden vybraný splatný záznam a podklad pro rozhodnutí o doručení.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Interní datová třída uchovává odkaz na mapu entry, int id, fireAt epochms a bool armed z okamžiku výběru. Drain ji vytvoří až po vstupních filtrech. Neukládá ji do prefs jako samostatný formát; nepřidává vlastní validaci, accountscope nebo medicínské rozhodnutí. Její původní pořadí a pozdější rozdělení do show/record-only vysvětluje rodič.

**Ověření:** Zdrojový přezkum; tato definice nemá v nové sadě přímé vykonání. U cancel callbacku rodič běžel nad prázdným seznamem, takže callback nebyl vyhodnocen.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

<a id="symbol-2592ab616366a4a2"></a>
## `_DueEntry.new`

**ID:** `SYMBOL-2592ab616366a4a2` · **Umístění:** `mobile/lib/core/services/scheduled_notification_queue.dart:604`

```dart
_DueEntry(this.entry, this.id, this.fireAt, {required this.armed})
```

Sestaví interní nosič splatné instance bez kopírování mapy.

**Vstupy, výsledek, chyby, účinky a návaznosti:** Pozičními vstupy jsou mapový záznam, id a epochový čas; pojmenované armed je povinné. Inicializuje čtyři final pole a nic neserializuje, nenaplánuje ani neověří v OS. Mapu drží referencí; final pole neznamená hluboce neměnnou mapu. Volá ji pouze drain při sestavení due.

**Ověření:** Původní tělo v nové izolované sadě s explicitními RAM preferencemi, gateway a historií; nejde o nativní běh nebo pokrytí každé větve.

**Souvislosti:** [Modul a pravidla](../../technika/fronta-planovanych-oznameni.md) · [Čtení připomínky](../../uzivatel/planovane-pripominky.md) · [Společný plánovač](presne-budiky.md) · [Index](../README.md) · [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fronta-notifikaci-20261024).

