# Reference mobilu: stavové cesty denní připomínky

[Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md)

Zbývajících 29 ASTdefinic a samostatná smlouva recordtypedef. U každé položky je rozlišen význam a druh důkazu. Třináct původních stavových metod a tři vnořené callbacky mají nový izolovaný běh; ostatní zde mají zdrojový přezkum. Předchozích 21 definic služby je v plánovací referenci.

<a id="symbol-83a47f9b3c3f47e3"></a>
## `InsulinDoseReminderService`

**ID:** `SYMBOL-83a47f9b3c3f47e3` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:18`

```dart
class InsulinDoseReminderService
```

Propojuje uložený denní plán, místní budíky a změny záznamů dávek.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Třída odděluje statické části použitelné v background isolate od instančního pluginu a gateway pro hlavní aplikaci. Nastavení a snapshoty vlastní SharedPreferences; samotné dávky vlastní DAO, oznámení gateway, doručovací stopy ExactAlarmScheduler a historii NotificationCenter. Primární ID je 4500, následná 7001–7006. Neodvozuje dávku z glykémie a nevkládá ji automaticky. Volají ji obrazovka nastavení, přehled/start, smyčka CGM, ruční zápis, sken, synchronizace a oprava historie. Tyto cesty nejsou jedna transakce. Souběh omezují značky, nárok a opětovná kontrola účtu, nikoli databázový zámek nebo potvrzení skutečně vnímaného upozornění.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-197f73c35d8226d6"></a>
## `InsulinDoseReminderService.new`

**ID:** `SYMBOL-197f73c35d8226d6` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:53`

```dart
InsulinDoseReminderService({
    FlutterLocalNotificationsPlugin? plugin,
    NotificationGateway? gateway,
  })  : _plugin = plugin ?? FlutterLocalNotificationsPlugin(),
        _gateway = gateway ?? PluginNotificationGateway(plugin)
```

Umožní vytvořit službu s dodaným notifikačním pluginem nebo branou.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dva nepovinné argumenty jsou FlutterLocalNotificationsPlugin a NotificationGateway. Pole _plugin dostane dodaný plugin nebo novou instanci, _gateway dodanou bránu nebo PluginNotificationGateway(plugin). Konstruktor nečte plán, nic nenaplánuje ani nežádá oprávnění. Instanční cancel a běžné přenasazení používají gateway; diagnostika a časový test používají přímo _plugin. Podstrčení vlastní gateway tedy samo nenahradí diagnostický plugin. Výchozí instanci registruje injection.dart.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-d6c2fb0a301af4a5"></a>
## `InsulinDoseReminderService.poUlozeniDavky`

**ID:** `SYMBOL-d6c2fb0a301af4a5` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:422`

```dart
static Future<bool> poUlozeniDavky(
    SharedPreferences prefs, {
    required String typ,
    String? pero,
    required DateTime cas,
    required double jednotky,
    required NotificationGateway gateway,
    DateTime? now,
    String? idDavky,
  })
```

Pokusí se po odpovídajícím uloženém záznamu zrušit pouze dnešní připomínku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá prefs, typ, nullable pero, čas dávky, jednotky U, gateway, volitelné now a idDavky. Reload chybu ignoruje; platné dnešní zrušení zachová a vrátí false. Stejně vrátí false při nevyhovujícím rusiDnesniPripominku. Jinak uloží JSON dne/času dávky/U/plánu/ID, vynutí ensureAlarmArmed od dalších termínů a při chybějícím přesném primárním markeru ještě výslovně zruší 4500. True znamená dokončenou tuto větev, ne doručenku všech nativních operací. Zápis preferencí a nasazení nejsou transakční; nenulová chyba může přijít po vytvoření snapshotu. Množství pouze zaznamenává, samo podle něj nerozhoduje. Nevkládá záznam inzulínu.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-ad6f1262f52f94a5"></a>
## `InsulinDoseReminderService.poUlozeniDavkyBezpecne`

**ID:** `SYMBOL-ad6f1262f52f94a5` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:480`

```dart
static Future<void> poUlozeniDavkyBezpecne({
    required String typ,
    String? pero,
    required DateTime cas,
    required double jednotky,
    NotificationGateway? gateway,
    String? idDavky,
  })
```

Oddělí chybu správy připomínky od již uložené dávky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá hodnoty nové dávky a nepovinnou gateway. Ještě před získáním prefs odmítne dávku z jiného místního dne než dnešní DateTime.now. Zavolá poUlozeniDavky, při true zvýší ValueNotifier zmenaZruseni. Všechny běžné výjimky zachytí do logu, vrací Future\<void>. Ruční zápis ji může spustit bez čekání až po úspěšném uložení; sken a sync na ni čekají. Žádná z těchto forem sama neprokazuje úspěch nativního zrušení. Wrapper nečte prostřik, nemá vstup isPrime ani vlastní account guard.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-526e0182bfd0b75a"></a>
## `InsulinDoseReminderService.poZmeneDavky`

**ID:** `SYMBOL-526e0182bfd0b75a` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:526`

```dart
static Future<VysledekZmenyDavky> poZmeneDavky(
    SharedPreferences prefs, {
    required String? idDavky,
    required DateTime puvodniCas,
    required double puvodniJednotky,
    required Future<List<DavkaProPripominku>> Function() nactiDnesniDavky,
    required NotificationGateway gateway,
    DateTime? now,
  })
```

Po opravě nebo smazání identifikované dávky přenese zrušení, nebo obnoví dnešní plán.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá původní ID/čas/U, callback načtení dávek po změně, prefs, gateway a volitelné now. Reload má fallback na cache. Bez platného snapshotu, shody původní dávky nebo předstihu před časem připomínky vrátí enum nic a callback nevolá. Jinak projde vrácený seznam v jeho pořadí: první další vyhovující dávka přepíše snapshot a dá prevedeno, bez přenasazení. Pokud žádná nevyhoví, odstraní snapshot, vynutí nasazení a vrátí vraceno. Callback musí vracet stav po skutečném zápisu/smazání; funkce dávku sama nemění. Nepřijímá isPrime; čas/U starého záznamu slouží k identitě, nikoli léčebnému výpočtu. Výjimka po odstranění snapshotu nevrací předchozí stav.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-183bd2ead404f72d"></a>
## `InsulinDoseReminderService.poZmeneDavkyBezpecne`

**ID:** `SYMBOL-183bd2ead404f72d` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:607`

```dart
static Future<void> poZmeneDavkyBezpecne({
    required String? idDavky,
    required DateTime puvodniCas,
    required double puvodniJednotky,
    required Future<List<DavkaProPripominku>> Function() nactiDnesniDavky,
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Zabalí přepočet zrušení tak, aby chyba neblokovala opravu nebo smazání dávky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Původní čas převede na místní den a odmítne jiný den proti at. Získá prefs a předá callback, gateway a stejné at do poZmeneDavky. Pro prevedeno nebo vraceno zvýší změnový čítač, pro nic ne. Catch pouze zapíše chybu, Future\<void> nenese výsledek nativního nasazení. Volající nemůže z úspěšného návratu rozlišit nic a zachycenou chybu; musí ověřit následný záznam a stav připomínky.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-23603e9f9264f4d1"></a>
## `InsulinDoseReminderService.poZmeneDavkyRadkuBezpecne`

**ID:** `SYMBOL-23603e9f9264f4d1` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:637`

```dart
static Future<void> poZmeneDavkyRadkuBezpecne(
    InsulinDoseDao dao,
    InsulinDoseRow puvodni, {
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Převede původní databázový řádek na argumenty bezpečné změnové cesty.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá DAO a původní InsulinDoseRow, volitelnou gateway/now. Předá idempotencyKey, timestamp a amount před změnou; callback načte současné dnešní dávky z téhož DAO. Je určen k volání po dokončené opravě či tombstone zápisu, nikoli před ním. Nečte isPrime ani stav uložení a sám nic nemaže. Future\<void> a zachycení chyb poskytuje podřízený bezpečný wrapper; argumenty řádku se vyhodnotí před delegováním.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-6068f2201c554dfc"></a>
## `InsulinDoseReminderService.poZmeneDavkyRadkuBezpecne.@nactiDnesniDavky:1`

**ID:** `SYMBOL-6068f2201c554dfc` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:649`

```dart
()
```

Při skutečném přehodnocení načte dávky po změně z dodaného DAO.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pojmenovaná událost reminder.edit.loadCurrentDay. Closure bez argumentů zachytí dao a nullable now; volá dnesniDavkyZDao(dao, now: now), až ji poZmeneDavky potřebuje. Vrací Future<List\<DavkaProPripominku>>, není uloženým snímkem dávek z okamžiku vytvoření. Při now null vznikne čas až při načtení; chybu zachytí vyšší bezpečný wrapper. Tělo patří rodiči a do nosiče se nevkládá podruhé.

**Pojmenovaná událost:** `reminder.edit.loadCurrentDay`.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-132629da112ca5d4"></a>
## `InsulinDoseReminderService.dnesniDavkyZDao`

**ID:** `SYMBOL-132629da112ca5d4` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:654`

```dart
static Future<List<DavkaProPripominku>> dnesniDavkyZDao(
    InsulinDoseDao dao, {
    DateTime? now,
  })
```

Načte časový úsek dávek a převede řádky na minimální smlouvu připomínky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pro now nebo místní DateTime.now předá getByTimeRange půlnoc dne a půlnoc dalšího dne. Skutečný DAO filtruje isDeleted=false, obě časové hranice má inkluzivní a řadí timestamp sestupně. Tato funkce pořadí zachová a zkopíruje idempotencyKey, typ, pero, čas a amount v U. Nepřidává filtr uživatele nebo prostřiku a isPrime do výsledku vůbec nepřenese. Následný predikát zrušení odmítá jiný kalendářní den, takže přesná další půlnoc sama dnešní zrušení nepřevezme. Chyba DAO se propaguje do volajícího wrapperu; nejde o nové vytvoření dávky ani vyhodnocení jejího skutečného podání.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-0d0d8fcef774989e"></a>
## `InsulinDoseReminderService.ensureAlarmArmed`

**ID:** `SYMBOL-0d0d8fcef774989e` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:676`

```dart
static Future<void> ensureAlarmArmed(
    SharedPreferences prefs, {
    required NotificationGateway gateway,
    DateTime? now,
    bool force = false,
  })
```

Udržuje nejbližší budík a sadu dalších šesti výskytů podle aktuálního plánu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá prefs, gateway, volitelné now a force. Zachytí ID účtu a nextFireAts(count 7); prázdný plán disarmAll. Z následných časů vytvoří mapu epochových ms na ID 7001+, porovná délku/ID, fingerprint obsahu a marker primárního času. Bez force při úplné shodě vrátí bez platformního dotazu. Před přepsáním staré splatné primární stopy zavolá reconcile s grace 0. Primární 4500 naplánuje vždy první; při true uloží histId, marker nastaví podle bool výsledku. Force pro následnou sérii získá pending seznam: null dovolí zachovat starou shodu, známý seznam vyžaduje přítomné ID. Neplatné staré výskyty ruší, chybějící plánuje, do nové mapy zahrne jen úspěchy nebo zachované výskyty. Fingerprint ukládá i při částečném neúspěchu; délka série/primární marker pak brání nesprávné úplné shodě. Nakonec reload s fallbackem na cache a při jiném účtu/vypnutí robustní zrušení. Tato kontrola se neprovede při časném návratu ani při dřívější výjimce. Bez globálního zámku/rollbacku; neznámý OS stav a místní značka nejsou potvrzení doručení.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-18cfc6f3cb9c0e87"></a>
## `InsulinDoseReminderService.ensureAlarmArmed.@every:1`

**ID:** `SYMBOL-18cfc6f3cb9c0e87` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:712`

```dart
(e)
```

Porovná jedno očekávané následné ID s dosavadním časovým záznamem.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Událost reminder.arm.compareOccurrence. Pro MapEntry epochms→notifId vrací old[e.key]?.notifId==e.value. Every krátce skončí při prvním false; rodič navíc porovnává velikost map. HistId ani skutečný OS pending tímto callbackem neověřuje. Nemá zápisy; běží pouze uvnitř ensureAlarmArmed a není samostatný systémový alarm.

**Pojmenovaná událost:** `reminder.arm.compareOccurrence`.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-a1fd20bcb4c13d8d"></a>
## `InsulinDoseReminderService.zrusVseVcetnePevnychId`

**ID:** `SYMBOL-a1fd20bcb4c13d8d` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:874`

```dart
static Future<void> zrusVseVcetnePevnychId(
    SharedPreferences prefs,
    NotificationGateway gateway,
  )
```

Pokusí se zrušit dávkovou sérii i při chybné nebo neúplné místní evidenci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Nejprve zavolá disarmAll a zachytí jeho chybu. Potom jednotlivě projde osm pevných ID z vsechnaIdSerie, každý cancel má vlastní catch, takže jedna chyba nepřeskočí další. Neopravuje nutně marker, který zůstal po selhání disarmAll, a nevrací potvrzení OS. Volá se při účtovém úklidu, vypnuté připomínce se stopou a změně účtu během nasazení. Netýká se všech notifikací telefonu ani reaktivních CGM ID; testovací 4502/4503 a informační 7010/7013 v pevném seznamu nejsou.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-f27990d1aa7375cf"></a>
## `InsulinDoseReminderService.uklidPoVypnuti`

**ID:** `SYMBOL-f27990d1aa7375cf` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:894`

```dart
static Future<void> uklidPoVypnuti(
    SharedPreferences prefs,
    NotificationGateway gateway,
  )
```

Při vypnutém plánu odstraní rozpoznané pozůstatky dávkových budíků.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Čte enabled, primární marker, dekódovanou sérii a fingerprint. Při enabled true nebo absenci všech těchto stop hned vrátí; nedotazuje OS bez místní stopy. Jinak zavolá zrusVseVcetnePevnychId a zaloguje pokus. Vrací Future\<void>, sám před vstupem nenačte prefs znovu. Volá jej záložní CGM smyčka; nulové místní stopy proto samy neprokazují neexistující zbylý OS budík.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-54435e8209b98101"></a>
## `InsulinDoseReminderService.disarmAll`

**ID:** `SYMBOL-54435e8209b98101` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:913`

```dart
static Future<void> disarmAll(
    SharedPreferences prefs,
    NotificationGateway gateway,
  )
```

Zruší primární a evidované následné budíky a odstraní jejich plánovací značky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Sekvenčně cancel 4500, cancel pro každý výskyt v armedSeries, prázdná série, prázdný primární marker, odstranění fingerprintu. Přijímá prefs/gateway, vrací Future\<void>. Nemá catch ani transakci: vyhozený cancel může přeskočit další ID i mazání značek. Naopak produkční gateway některé native cancel chyby sama pohltí, takže návrat není ověřením skutečného zrušení. Nesmaže dávky, celý notifikační archiv, jazyk, nastavení, lastFiredDate ani každý historický informační/testovací ID.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-9f18de6110638e08"></a>
## `InsulinDoseReminderService.reconcileDeliveredAlarm`

**ID:** `SYMBOL-9f18de6110638e08` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:931`

```dart
static Future<bool> reconcileDeliveredAlarm(
    SharedPreferences prefs, {
    required NotificationGateway gateway,
    DateTime? now,
    Duration? grace,
  })
```

Podle splatných stop a seznamu pending doplní místní evidenci již vystřeleného alarmu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Vypnutý plán vrátí false. Ze známého primárního markeru a série sestaví kandidáty epochms→ArmedOccurrence; addAll série může přepsat shodný čas. Vybere nowMs>=time+grace, výchozí grace 3min, seřadí vzestupně. Prázdný výběr nebo pending null vrátí false. Přítomné ID v pending ponechá; chybějící je signál helperu wasDelivered, nikoli pozorování člověkem. Již označený nesnooze den jen zapomene. Pro ostatní zkusí claim na čas, při úspěchu nejprve odstraní shodné snooze nebo uloží den, pak zaznamená historii se známým histId nebo novým a zapomene výskyt. Stav handled true značí dokončenou evidenční větev; negarantuje, že NotificationCenter.record opravdu uložil historii, protože ten chyby zachytává. Vnitřní chyby loguje a vždy uvolňuje nárok; předsunuté čtení/pending dotaz mohou vyhodit mimo vnitřní catch. Neprovádí nové show ani vložení inzulínu. Preference, historie a odstranění stopy nejsou atomické.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-4ac4ca2532eb2727"></a>
## `InsulinDoseReminderService.reconcileDeliveredAlarm.@where:1`

**ID:** `SYMBOL-4ac4ca2532eb2727` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:977`

```dart
(e)
```

Vybere výskyty, jejichž naplánovaný okamžik včetně tolerance už nastal.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Událost reminder.reconcile.selectDue. Pro kandidáta s klíčem epochových ms porovnává nowMs>=e.key+graceMs, rovnost tedy projde. Vrací bool, nemění stav ani nekontroluje pending. Grace patří k okamžiku doručení, nikoli k platnosti dávky; specifické grace 0 dává rodiči ensure kontrolu před přepsáním primárního markeru.

**Pojmenovaná událost:** `reminder.reconcile.selectDue`.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-8fe9165856ae71da"></a>
## `InsulinDoseReminderService.reconcileDeliveredAlarm.@sort:1`

**ID:** `SYMBOL-8fe9165856ae71da` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:979`

```dart
(a, b)
```

Seřadí splatné kandidáty od nejstaršího času.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Událost reminder.reconcile.orderDue. Přijímá dvě MapEntry a vrací a.key.compareTo(b.key), tedy záporné/nulové/kladné celé číslo podle epochových ms. Řadí seznam v rodiči; nemění plánovač ani neřeší shodná ID nebo pořadí skutečného Android doručení.

**Pojmenovaná událost:** `reminder.reconcile.orderDue`.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-a143683407b6edea"></a>
## `InsulinDoseReminderService.checkAndReschedule`

**ID:** `SYMBOL-a143683407b6edea` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1041`

```dart
Future<void> checkAndReschedule()
```

Po startu nebo změně nastavení obnoví obsah a nasazení denní připomínky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Instanční metoda získá prefs a povinně reload. Při vypnutí nejprve cancel 4500, odstraní lastFiredDate a zavolá disarmAll. Při zapnutí zkusí z registrovaného UserSettingsService jazyk cs/en/sk; změnu uloží, chybu jazyka pouze loguje. Potom reconcileDeliveredAlarm s běžnou tolerancí a ensureAlarmArmed(force:true). Nemá catch kolem celého postupu, předchozí chyba může zastavit další kroky. Samotná metoda nevkládá inzulín a nezapisuje snapshot dnešního zrušení. Využívají ji ovládací prvky nastavení a startup; jazyk se čte hlavním kontextem, background jej pak bere z prefs.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-d123509f621c32dc"></a>
## `InsulinDoseReminderService.scheduleTestInSeconds`

**ID:** `SYMBOL-d123509f621c32dc` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1081`

```dart
Future<String> scheduleTestInSeconds(int sec)
```

Požádá přímý plugin o jednorázovou testovací notifikaci po daném počtu sekund.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Sec je celé číslo bez vlastního omezení, fireAt=DateTime.now+Duration(sec), převod TZDateTime v tz.local. Použije ID4502, kanál denní připomínky, high prioritu, buildSpec tělo+[test] a exactAllowWhileIdle/absoluteTime. Nejde přes gateway/sériové markery, nemá payload ani zápis do historie. Úspěšný návrat textu obsahuje naplánované hh:mm:ss a pásmo, není potvrzení doručení; jakoukoli chybu uvnitř try převede na CHYBA plánování. Aktuální obrazovka používá runNotificationDiagnostics, samostatného volajícího tohoto testu čtený lib nemá.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-ac9da3ca6ede3f05"></a>
## `InsulinDoseReminderService.runNotificationDiagnostics`

**ID:** `SYMBOL-ac9da3ca6ede3f05` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1120`

```dart
Future<String> runNotificationDiagnostics()
```

Vyžádá oprávnění a provede okamžitý i minutový test kanálu připomínky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přímo přes _plugin vyhledá Android implementaci, mimo ni vrátí nedostupnost. Žádá notifications/exact alarm oprávnění, potom vypíše jejich stav, tz.local, gateway pending a místní primární marker po reloadu. Show4503 odešle okamžitý text, zonedSchedule 4502 požádá o další za 60 s s high/exactAllowWhileIdle. Žádné nové dávky, série ani history payload nevytváří. Catch doplní CHYBA do částečného reportu; po selhání dřívějšího kroku se pozdější test nemusí provést. Zprávy o odeslání znamenají návrat pluginu, nikoli zrakově/zvukově ověřené doručení. Volá ji tlačítko Diagnostika upozornění v zapnuté sekci dávky; může měnit systémová oprávnění, není čistým čtením.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-6f8746543bb213b2"></a>
## `InsulinDoseReminderService.runNotificationDiagnostics.detailsFor`

**ID:** `SYMBOL-6f8746543bb213b2` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1160`

```dart
NotificationDetails detailsFor(String title, String body)
```

Připraví stejný Android vzhled pro obě diagnostické notifikace.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Místní pojmenovaný helper přijímá titulek a tělo, vrací NotificationDetails s kanálem insulin_dose_reminder, high importance/priority a rozbaleným bigText z NotificationCenter. Sám žádné show, plánování, oprávnění ani historii neprovádí. Používá se pouze uvnitř diagnostického rodiče; nativní vzhled z jeho zdroje nelze potvrdit.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-2d11e3c4c5fee027"></a>
## `InsulinDoseReminderService.cancel`

**ID:** `SYMBOL-2d11e3c4c5fee027` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1208`

```dart
Future<void> cancel()
```

Zruší dávkový plán přes gateway a následný úklid série.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Bez argumentů nejprve cancel 4500, pak získá prefs a zavolá disarmAll, které primární ID ruší znovu. Nemění enabled ani lastFiredDate. Volání proto neznamená trvalé vypnutí plánu: pozdější běžná údržba jej při enabled může obnovit. Future\<void> může vyhodit; nemá vlastní catch ani doklad skutečného nativního zrušení. Informační a testovací ID nejsou cílem této metody.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-7a28d0b1eb6ef5d7"></a>
## `InsulinDoseReminderService.checkPendingOnStartup`

**ID:** `SYMBOL-7a28d0b1eb6ef5d7` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1215`

```dart
Future<bool> checkPendingOnStartup()
```

Při otevření porovná doručení, uklidí staré akce a znovu nasadí dnešní konfiguraci.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Získá a reloadne prefs, nejprve reconcileDeliveredAlarm, potom uklidStarychPriznaku, nakonec checkAndReschedule. Poslední krok znovu získává prefs a má vlastní reconcile; pořadí brání přepsání původní stopy před rozpoznáním doručení. Vrací vždy false jako současnou kompatibilní smlouvu staršího signálu pendingSave; výsledek úklidu ignoruje a žádnou dávku neukládá. Výjimka z některého await přeskočí zbývající kroky. Volá ji přehled i background inicializace; není dokladem, že uživatel již reagoval.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-e07232786e4fb23b"></a>
## `InsulinDoseReminderService.zaznamenatStareTlacitko`

**ID:** `SYMBOL-e07232786e4fb23b` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1246`

```dart
static Future<void> zaznamenatStareTlacitko(
    SharedPreferences prefs,
    String actionId, {
    required NotificationGateway gateway,
    DateTime? now,
  })
```

Zpracuje kompatibilní tlačítko historické notifikace bez automatického zápisu inzulínu.

**Vstupy, výsledek, účinky, chyby a návaznosti:** ActionId dose_snooze nastaví do kSnoozeUntilMs maximum dosavadního odložení a now+1h; neplánuje budík ihned. Jiný než dose_save po návratu této větve ignoruje. Dose_save nejprve trvale zkusí uložit čas stisku v ms, pak _ukazInfoNeulozeno; při true marker odstraní, při false jej ponechá pro start. Vrací Future\<void>, chyby některých prefs/historie se mohou propagovat do handleru, který je zachytává. Kód ani zde nečte aktuální dávku za účelem jejího automatického vytvoření. Odesílající handler předtím zapisuje pendingOpen pro běžné otevření.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-0b4d14a5bff5456d"></a>
## `InsulinDoseReminderService.posledniPlanovanyCas`

**ID:** `SYMBOL-0b4d14a5bff5456d` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1290`

```dart
static DateTime posledniPlanovanyCas(SharedPreferences prefs, DateTime now)
```

Vrátí poslední místní pravidelný termín, který není po zadaném now.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Čte hodinu/minutu s výchozí 8:00 a vytvoří dnešní DateTime. Je-li přísně po now, vrací stejný místní čas předchozího kalendářního dne, jinak dnešní. Přesná rovnost zůstává dnes. Slouží jen pro tříhodinové kompatibilní okno starého odložení, ne jako nextFireAt. Nečte enabled, skutečné doručení, snooze ani snapshot a neomezuje syrové hour/minute.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-3e20a2e7753537e7"></a>
## `InsulinDoseReminderService._ukazInfoOdlozeniNeprevedeno`

**ID:** `SYMBOL-3e20a2e7753537e7` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1300`

```dart
static Future<void> _ukazInfoOdlozeniNeprevedeno(
    NotificationGateway gateway,
  )
```

Oznámí, že staré odložení mimo převodní okno nevytvoří další připomínku.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá gateway, titulek a tělo bere z lokalizace přes `l10nProNotifikace` (klíče `doseSnoozeNotConvertedTitle` a `doseSnoozeNotConvertedBody`, česká podoba beze změny), vytváří nový histId a payload kind insulin_dose. Texty z lokalizace má APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026); v APK 1.46.2+62 nainstalovaném 17. 11. 2026 jsou pevně české. Pokusí se show 7013; chybu show zachytí, ale následně přesto zavolá NotificationCenter.record. Future\<void> tedy nedokládá viditelnou tile a historie může existovat i bez úspěšného show; record má také vlastní fallback bez výjimky. Podmínku tříhodinového okna určuje volající úklid, nikoli tato funkce. Text vyzývá zkontrolovat zápis, dávku sám neukládá.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-9a378e77dda45461"></a>
## `InsulinDoseReminderService._ukazInfoNeulozeno`

**ID:** `SYMBOL-9a378e77dda45461` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1335`

```dart
static Future<bool> _ukazInfoNeulozeno(
    NotificationGateway gateway, {
    DateTime? stisknuto,
  })
```

Vysvětlí, že historické tlačítko Uložit dávku už samo nic nezapisuje.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Přijímá gateway a nullable čas stisku pro vložené hh:mm. Připraví informaci 7010 s titulkem a textem z lokalizace přes `l10nProNotifikace` (klíče `doseFromNotificationNotSavedTitle` a `doseFromNotificationNotSavedBody` s časem stisku; česká podoba beze změny) a payload kind insulin_dose s novým histId. Texty z lokalizace má APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026); v APK 1.46.2+62 nainstalovaném 17. 11. 2026 jsou pevně české. Při chybě show vrátí false bez record; jinak požádá o historii a vrátí true. Produkční NotificationCenter.record chybu ukládání zachytává, true tedy neslibuje trvalý záznam v historii ani přečtení člověkem. Vyšší cesta podle bool ponechá/smaže marker stisku. Nemění dávky ani plánovanou velikost inzulínu.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-3f14b3edff25ef0b"></a>
## `InsulinDoseReminderService.uklidStarychPriznaku`

**ID:** `SYMBOL-3f14b3edff25ef0b` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1378`

```dart
static Future<bool> uklidStarychPriznaku(
    SharedPreferences prefs, {
    required NotificationGateway gateway,
    DateTime? now,
  })
```

Převede nebo vysvětlí kompatibilní akční příznaky z dřívějších buildů.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Pořadí je stopa nového stisku starého dose_save, staré pendingSnooze, staré pendingSave. První zkusí ukázat 7010 a marker odstraní jen při true; neint čas zobrazí bez hodiny. PendingSnooze odstraní vždy, jen přesné booltrue převádí: nejvýše 3 h od posledniPlanovanyCas včetně rovnosti nastaví odložení na now+1h, později jen informaci 7013. Zde nepoužívá maximum s dosavadním snooze, takže se liší od živého starého tlačítka. PendingSave odstraní, přesné true pouze vysvětlí 7010; nikdy nevloží dávku. Návrat true označuje zjištěný save/stisk, ne úspěch zobrazení nebo novou dávku; samotná převedená snooze jej na true nepřepne. Vnější catch chybí. Sekvence není transakční a neplánuje budík, ten následuje při startup přenasazení.

**Ověření:** Původní tělo v nových stavových scénářích, okolní služby výslovně RAM; nejde o nativní běh.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-2a4641d6ac368a9b"></a>
## `VysledekZmenyDavky`

**ID:** `SYMBOL-2a4641d6ac368a9b` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1445`

```dart
enum VysledekZmenyDavky
```

Rozlišuje výsledek místního přehodnocení již uloženého zrušení připomínky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Enum má nic pro nepoužitelnou/nepotřebnou změnu, prevedeno pro přenos na jiný dosud vyhovující záznam a vraceno pro odstraněný snapshot s pokusem obnovy plánu. Vrací jej poZmeneDavky, bezpečný wrapper podle nerovnosti nic upozorňuje ValueNotifier. Žádná varianta není klinické hodnocení správnosti dávky nebo doklad doručení. Samotná definice nemá konstrukční vedlejší účinky.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

<a id="symbol-4c6157fa2d361e03"></a>
## `DavkaProPripominku`

**ID:** `SYMBOL-4c6157fa2d361e03` · **Umístění:** `mobile/lib/core/services/insulin_dose_reminder_service.dart:1437`

```dart
typedef DavkaProPripominku = ({String? id, String typ, String? pero, DateTime cas, double jednotky});
```

Pojmenovává minimální datový záznam používaný při hledání náhradní dávky.

**Vstupy, výsledek, účinky, chyby a návaznosti:** Dart named record obsahuje nullable String id/pero, String typ, DateTime cas a double jednotky v U. Vrací jej dnesniDavkyZDao a callback po změně. Nenese isPrime, isDeleted, vlastníka účtu, synchronizační stav nebo původ; tato pole po převodu již rozhodovací smyčka nemůže kontrolovat. Je to typová smlouva, ne funkce, výpočet dávky ani důkaz správného vstupu. Explicitně doplňuje logický inventář vedle původních 50 ASTdefinic.

**Ověření:** Zdrojový přezkum odpovědnosti a volání; tato konkrétní definice se v novém nosiči nevykonala jako samostatná funkce.

**Souvislosti:** [Modulový výklad](../../technika/denni-pripominka-stav.md) · [Plánovací reference](denni-pripominka-plan.md) · [Uživatelský postup](../../uzivatel/denni-pripominka-davky.md) · [Index](../README.md) · [Rozsah kontrol](../../vyvoj/overeni-dokumentace.md#overeni-denni-pripominka-stav-20261024).

