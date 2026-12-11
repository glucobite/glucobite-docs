# Reference mobilu: historie a klepnutí na oznámení

[Výklad centra](../../technika/historie-a-klepnuti.md) · [Uživatelský postup](../../uzivatel/upozorneni.md) · [Index](../README.md) · [Platnost](../../zmeny/vydani.md)

Zbývajících 25 definic doplňuje celý soubor na 28 dohledatelných karet. Původní tři definice mají zachované dřívější karty:

- [`NotificationCenter.tapTargetFor`](prihlaseni-navaznosti.md#symbol-cd64037dd2b3b21c).
- [`NotificationCenter._field`](prihlaseni-navaznosti.md#symbol-b1765b60b490170d).
- [`NotifTapTarget`](prihlaseni-navaznosti.md#symbol-97cafa5244d32d65).

Nových 77 případů vykonalo původní celý modul s explicitním RAM úložištěm, pluginem, notifierem a řízeným now. Jejich výsledek není testem skutečného UI, účtu, Androidu nebo zařízení. Prázdný soukromý konstruktor a popis odpovědnosti tříd mají pouze zdrojový druh důkazu.

<a id="symbol-66a775ef022a1440"></a>
## `NotificationCenter`

**ID:** `SYMBOL-66a775ef022a1440` · **Umístění:** `mobile/lib/core/services/notification_center.dart:7`

```dart
class NotificationCenter
```

Sdílí místní historii oznámení a předání klepnutí do uživatelského rozhraní.

**Vstupy, výsledek, účinky a meze:** Statický typ vlastní klíče historie a jednoho čekajícího klepnutí, maximálně 80 řádků, mez 1000 UTF-16 jednotek titulku/těla,3s strop čekání record a10min platnost klepnutí. Nemá identitu účtu, serverové úložiště nebo potvrzení doručení. newId/bigText/payloadFor připravují obsah před show; record má být volán po něm. Třída je zdrojově posouzená odpovědnost; jednotlivé metody byly vykonány přes původní celý modul s explicitními RAM hranicemi. Statiky a signál jsou samostatné pro každý isolate.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-87fd0bb302bcf490"></a>
## `NotificationCenter._`

**ID:** `SYMBOL-87fd0bb302bcf490` · **Umístění:** `mobile/lib/core/services/notification_center.dart:35`

```dart
NotificationCenter._()
```

Znemožní běžnou konstrukci statického centra.

**Vstupy, výsledek, účinky a meze:** Soukromý bezparametrový konstruktor má prázdné tělo, nezískává preference ani plugin. Produkční cesty používají statické metody. Tento jednoduchý obal je posouzený jen čtením, není vykázaný jako vykonaná notifikační akce.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-1594dd27bb38f85d"></a>
## `NotificationCenter.newId`

**ID:** `SYMBOL-1594dd27bb38f85d` · **Umístění:** `mobile/lib/core/services/notification_center.dart:95`

```dart
static String newId()
```

Vytvoří synchronní spojovací identitu historie bez čtení úložiště.

**Vstupy, výsledek, účinky a meze:** Přičte 1 k per-isolate _seq s maskou 0xFFFF a vrací epochové mikrosekundy nynějšího času, pomlčku a čítač. Používá se před zobrazením pro payload i pozdější record. Čítač se po 65535 vrací na 0, nezaručuje globální unikátnost mezi isolaty, procesy či při změně hodin. Nemá síť nebo zápis. Nový případ ověřil formát a přetečení se řízeným now; starší podpůrné případy se nepřičítají znovu.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-be42252fa236fe43"></a>
## `NotificationCenter.bigText`

**ID:** `SYMBOL-be42252fa236fe43` · **Umístění:** `mobile/lib/core/services/notification_center.dart:102`

```dart
static BigTextStyleInformation bigText(String title, String body)
```

Zabalí titulek a tělo do požadovaného rozbalitelného Android stylu.

**Vstupy, výsledek, účinky a meze:** Přijímá dva String a vrací BigTextStyleInformation s tělem a contentTitle. Text zde nezkracuje ani neukládá. Používá jej NotificationSpec a další místa tvorby detailů před show. V testu byl skutečný obal vykonán s RAM nosičem parametrů, nikoli pluginem nebo vykreslením Androidu; výsledek sám negarantuje podobu systémové lišty.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-9c8e2ec486ba3d1a"></a>
## `NotificationCenter.payloadFor`

**ID:** `SYMBOL-9c8e2ec486ba3d1a` · **Umístění:** `mobile/lib/core/services/notification_center.dart:111`

```dart
static String payloadFor(String histId, {Map<String, dynamic>? base})
```

Přidá identitu historie k libovolnému základnímu JSON objektu.

**Vstupy, výsledek, účinky a meze:** Přijímá histId a nullable Map<String,dynamic> base. Vytvoří novou mapu s původními poli a nakonec přepíše histId; jsonEncode vrací String. Vstupní mapu nemění, neprovádí validaci routy ani zápis historie. Nepodporovatelná JSON hodnota může vyhodit, protože vlastní catch nemá. Používá se před show/schedule; nová kontrola ověřila přepsání a zachování kind/penId.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-c43b991c71b7ea1b"></a>
## `NotificationCenter.histIdFromPayload`

**ID:** `SYMBOL-c43b991c71b7ea1b` · **Umístění:** `mobile/lib/core/services/notification_center.dart:120`

```dart
static String? histIdFromPayload(String? raw)
```

Bezpečně vyzvedne neprázdnou textovou identitu z raw payloadu.

**Vstupy, výsledek, účinky a meze:** Null, prázdný text, nevalidní JSON, jiný JSON typ, číselné nebo prázdné histId vrací null. Neprázdný String vrací přesně včetně bílých znaků. Chyby dekódování pohltí; nemá I/O. Obslužný handler a captureLaunchDetails výsledek předávají do markPendingOpen. Není to kontrola existence příslušného historického řádku.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-46fdd28872f11bc3"></a>
## `NotificationCenter.record`

**ID:** `SYMBOL-46fdd28872f11bc3` · **Umístění:** `mobile/lib/core/services/notification_center.dart:138`

```dart
static Future<void> record({
    required String id,
    required String type,
    required String title,
    required String body,
    String? payload,
  })
```

Omezí čekání volajícího na zápis historie a pohltí jeho chybu.

**Vstupy, výsledek, účinky a meze:** Povinné id/type/title/body a nullable payload předá původnímu _recordInner a čeká nejvýše 3s přes Future.timeout. Chybu nebo timeout zaloguje, návrat je Future\<void> bez potvrzení trvalého uložení. Vstupní Future se timeoutem neruší: test s původními 3s doložil pozdější dokončení zápisu i po mezilehlém clear. Wrapper nevolá show a sám si nevynucuje správné pořadí show→record; to zajišťují volající.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-3e49090cede1d936"></a>
## `NotificationCenter._recordInner`

**ID:** `SYMBOL-3e49090cede1d936` · **Umístění:** `mobile/lib/core/services/notification_center.dart:162`

```dart
static Future<void> _recordInner({
    required String id,
    required String type,
    required String title,
    required String body,
    String? payload,
  })
```

Přidá řádek na začátek načteného místního seznamu a ořízne jeho délku.

**Vstupy, výsledek, účinky a meze:** Získá SharedPreferences, reloadne, načte _readRaw, vloží nový NotifHistoryEntry s lokálním now a _clip titulku/těla, převede jej toJson a při délce>80 odstraní zbytek. Celý JSON pak setString uloží pod notif_history_v1. Payload nezkracuje, ID nededuplikuje, staré mapy zde nevaliduje a bool zápisu neověřuje. Nemá vlastní catch, chyby řeší record. Read-modify-write není zamčený; tři původní průchody s nezávislými RAM cache mohou ponechat jen poslední ze tří nových řádků.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-438fe9f1c85c614c"></a>
## `NotificationCenter.load`

**ID:** `SYMBOL-438fe9f1c85c614c` · **Umístění:** `mobile/lib/core/services/notification_center.dart:190`

```dart
static Future<List<NotifHistoryEntry>> load()
```

Načte a převede historii do typovaných řádků pro seznam nebo klepnutí.

**Vstupy, výsledek, účinky a meze:** Získá preference, reloadne a přes _readRaw.map(NotifHistoryEntry.fromJson).whereType vytvoří List bez dalšího řazení nebo omezení na 80. Null výsledek dekodéru vyřadí, ale typová výjimka jediného pole spadne do catch celé metody a vrátí prázdný seznam. Proto prázdno neprokazuje, že úložiště nemá řádky. Používají ji historie UI a consumePendingTap; nemá síťový fallback.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-91115021dd94bc8e"></a>
## `NotificationCenter.clear`

**ID:** `SYMBOL-91115021dd94bc8e` · **Umístění:** `mobile/lib/core/services/notification_center.dart:205`

```dart
static Future<void> clear()
```

Pokusí se odstranit jediný klíč celé historie.

**Vstupy, výsledek, účinky a meze:** Získá preference a odstraní notif_history_v1, bez reload, kontroly bool a bez výmazu pending klíčů. Jakoukoli chybu zaloguje a potlačí. Nepotvrzuje odstranění už zobrazených systémových oznámení, klinických záznamů nebo serverových logů. Souběžný či dříve timeoutovaný record může po clear znovu zapsat řádek. UI po potvrzení výmazu volá clear a znovu load.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-7f719057eb368362"></a>
## `NotificationCenter.markPendingOpen`

**ID:** `SYMBOL-7f719057eb368362` · **Umístění:** `mobile/lib/core/services/notification_center.dart:217`

```dart
static Future<void> markPendingOpen(
    SharedPreferences prefs,
    String? histId, {
    String? payload,
  })
```

Zapamatuje poslední použitelné klepnutí a signalizuje je UI svého isolatu.

**Vstupy, výsledek, účinky a meze:** Přijímá dodané prefs, nullable histId a raw payload. Pokud není neprázdné histId ani známá routa z tapTargetFor, nic nedělá. Jinak zapíše ID (null→prázdný text), při routě zachová payload, bez routy starý payload odstraní, zapíše nynější epochové ms a zvýší pendingOpenSignal. Tři zápisy nejsou atomické, bool se neověřuje, výjimka uvnitř try ukončí zbytek a může ponechat částečný stav. Jeden slot přepíše starší klepnutí; není to fronta. Nečte současný režim NFC, ten se rozhoduje při vyzvednutí.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-ceff8c5069c7c5c8"></a>
## `NotificationCenter.captureLaunchDetails`

**ID:** `SYMBOL-ceff8c5069c7c5c8` · **Umístění:** `mobile/lib/core/services/notification_center.dart:249`

```dart
static Future<void> captureLaunchDetails()
```

Jednou v daném isolatu zkusí převzít klepnutí, které aplikaci spustilo.

**Vstupy, výsledek, účinky a meze:** Pokud _launchDetailsChecked už platí, skončí. Nastaví jej ještě před dotazem FlutterLocalNotificationsPlugin.getNotificationAppLaunchDetails. Jen didNotificationLaunchApp=true a nenull response pokračují získáním prefs a markPendingOpen s histIdFromPayload. Null nebo chybu pohltí, příznak však nevrací: selhání prvního dotazu se dalším voláním v tomtéž isolatu neopakuje. UI ji volá po prvním snímku MainScaffold. Akční ID zde neposuzuje; nejde o potvrzení nativního startu nebo zpracování staré akce.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-da9c7680ebe48021"></a>
## `NotificationCenter.consumePending`

**ID:** `SYMBOL-da9c7680ebe48021` · **Umístění:** `mobile/lib/core/services/notification_center.dart:276`

```dart
static Future<NotifHistoryEntry?> consumePending()
```

Vrátí jen historický řádek z širšího výsledku klepnutí.

**Vstupy, výsledek, účinky a meze:** Kompatibilní async obal zavolá consumePendingTap a vrátí jeho nullable entry. Tím také spotřebuje platné klepnutí, které má pouze target a žádný řádek, přestože jeho návrat bude null. Současný MainScaffold používá širší consumePendingTap. Nemá vlastní další čtení nebo vlastní směrování.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-0de668cfd1d56981"></a>
## `NotificationCenter.consumePendingTap`

**ID:** `SYMBOL-0de668cfd1d56981` · **Umístění:** `mobile/lib/core/services/notification_center.dart:281`

```dart
static Future<PendingNotifTap?> consumePendingTap()
```

Jednorázově vyzvedne uložené klepnutí, hledá jeho text a rozhodne o cíli.

**Vstupy, výsledek, účinky a meze:** Získá/reloadne prefs, přečte ID/payload. Jsou-li oba prázdné či null, vrátí null bez odstranění samotného timestampu. Jinak přečte ts (default 0), odstraní všechny tři pending klíče a teprve potom prověří ts>0 a age<=10min. Budoucí kladný ts neodmítá. Vyhledá první shodné ID v load; routu určí z payload??entry.payload a současného doseAfter, poté z historického typu. Empty String není null, proto zablokuje fallback na entry.payload. Vrací PendingNotifTap jen při dostupném řádku nebo cíli, s penId ze stejného zvoleného payloadu. Chybu celého průchodu pohltí na null; již odstraněné klepnutí se neobnovuje.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-c58ef9edf890d091"></a>
## `NotificationCenter.tapTargetForType`

**ID:** `SYMBOL-c58ef9edf890d091` · **Umístění:** `mobile/lib/core/services/notification_center.dart:363`

```dart
static NotifTapTarget? tapTargetForType(String? type)
```

Rozpozná starší pizza upozornění podle typu historického řádku.

**Vstupy, výsledek, účinky a meze:** Pro přesný type pizza_effect_reminder vrací zápis dávky, pro vše ostatní včetně null vrací null. Používá se až po neúspěšném směrování z payloadu v consumePendingTap. Nečte NFC volbu, čas ani samotnou dávku a nic neukládá; jde o úzce vymezenou kompatibilní větev.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-b55b19d7873f02fb"></a>
## `NotificationCenter.penIdFromPayload`

**ID:** `SYMBOL-b55b19d7873f02fb` · **Umístění:** `mobile/lib/core/services/notification_center.dart:369`

```dart
static String? penIdFromPayload(String? payload)
```

Získá neprázdné textové ID pera pro předání z klepnutí.

**Vstupy, výsledek, účinky a meze:** Volá původní _field s penId; null/prázdný String vrací null, neprázdný včetně mezer zachová. Číslo nepřevádí na String a existenci pera nebo vlastnictví neověřuje. ConsumePendingTap výsledek nese v PendingNotifTap; nynější MainScaffold otevírá společnou stránku per bez použití tohoto ID. Samotné získání penId není výměna náplně nebo jehly.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-90253a72eb6b83b2"></a>
## `NotificationCenter.labelForType`

**ID:** `SYMBOL-90253a72eb6b83b2` · **Umístění:** `mobile/lib/core/services/notification_center.dart:391`

```dart
static String labelForType(String type)
```

Převede známý typ historie na pevný český štítek seznamu a dialogu.

**Vstupy, výsledek, účinky a meze:** String type porovná v switch. V předchozím APK 1.44.0+58 zná 22 konkrétních ID (tři post_meal sdílejí jeden štítek); v repozitáři (i v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026) 23, nově `test_alarm_low` → „Zkouška alarmu“. Ostatní vrací Notifikace. Nemá lokalizační parametr, proto nejde o automaticky přeložený text při změně jazyka. Typ může být logický a lišit se od skutečného systémového kanálu. db_quarantine_expired má štítek Záloha dat, ale jeho řádek nemusí vzniknout ze zobrazené notifikace. Všechny větve byly ověřeny společnou mapou očekávání.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-f766c3288c251ac3"></a>
## `NotificationCenter._readRaw`

**ID:** `SYMBOL-f766c3288c251ac3` · **Umístění:** `mobile/lib/core/services/notification_center.dart:449`

```dart
static List<Map<String, dynamic>> _readRaw(SharedPreferences prefs)
```

Připraví seznam JSON map bez ověření jednotlivých polí.

**Vstupy, výsledek, účinky a meze:** Přečte String z kHistoryKey ještě před try. Null/prázdno vrátí prázdný List; nevalidní JSON nebo jiný tvar uvnitř try také. Z JSON List ponechá pouze Map<String,dynamic> a pořadí zachová. Nekontroluje ID, čas nebo typy volitelných polí a neomezuje počet řádků. Chyba typového getString se propaguje do nadřazeného load/record; proto není zárukou, že helper nikdy nevyhodí.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-c9980f25db39d6ff"></a>
## `NotificationCenter._clip`

**ID:** `SYMBOL-c9980f25db39d6ff` · **Umístění:** `mobile/lib/core/services/notification_center.dart:461`

```dart
static String _clip(String s)
```

Omezí délku titulku nebo těla ukládaného do historie.

**Vstupy, výsledek, účinky a meze:** Pro length<=1000 vrací původní String; jinak substring(0,1000) a znak výpustky, výsledná délka je 1001 UTF-16 jednotek. Nepracuje podle grafémů a může rozdělit doplňkový Unicode znak. Volá ji pouze _recordInner pro title/body, ne pro payload ani BigText systémového oznámení. Jde o mez místní historie, nikoli medicínský filtr.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-ef3ee737723aee53"></a>
## `NotifHistoryEntry`

**ID:** `SYMBOL-ef3ee737723aee53` · **Umístění:** `mobile/lib/core/services/notification_center.dart:465`

```dart
class NotifHistoryEntry
```

Nese jeden místní historický text a jeho identitu a čas.

**Vstupy, výsledek, účinky a meze:** Neměnný datový typ má id, firedAt, type, title, body a nullable raw payload. Nenese ID účtu, doručenku nebo stav přečtení; firedAt je čas zápisu podle místních hodin, nikoli nezávislé měření Androidu. Třída má zdrojový rozbor odpovědnosti, konstrukce a JSON metody se vykonaly v původním modulu. Používá ji seznam, detail a vyzvednutí klepnutí.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-fe4d29366e183baf"></a>
## `NotifHistoryEntry.new`

**ID:** `SYMBOL-fe4d29366e183baf` · **Umístění:** `mobile/lib/core/services/notification_center.dart:468`

```dart
const NotifHistoryEntry({
    required this.id,
    required this.firedAt,
    required this.type,
    required this.title,
    required this.body,
    this.payload,
  })
```

Uloží dodané hodnoty historického řádku beze změny.

**Vstupy, výsledek, účinky a meze:** Const konstruktor přijímá povinné id/firedAt/type/title/body a nepovinný payload. Nemá validaci délky či vlastnictví, I/O nebo vlastní ořez textu; ten zajišťuje _recordInner před konstrukcí. Přímo vytvořený objekt může mít delší text nebo libovolný typ. Vykonán v testech serializace a historického zápisu.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-d1372aba20fe50f9"></a>
## `NotifHistoryEntry.toJson`

**ID:** `SYMBOL-d1372aba20fe50f9` · **Umístění:** `mobile/lib/core/services/notification_center.dart:491`

```dart
Map<String, dynamic> toJson()
```

Převede historický řádek do krátkých JSON klíčů.

**Vstupy, výsledek, účinky a meze:** Vrací novou Map: i=id, t=epochové ms, y=type, h=title, b=body a pouze při nenull payload p. Neenkóduje samotný String, neomezuje text a nevybírá časové pásmo pro UI. Je synchronní bez vedlejších účinků. _recordInner výsledek vloží do seznamu, následný jsonEncode a prefs zápis provede sám.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-5a2f358221ddc3e8"></a>
## `NotifHistoryEntry.fromJson`

**ID:** `SYMBOL-5a2f358221ddc3e8` · **Umístění:** `mobile/lib/core/services/notification_center.dart:500`

```dart
static NotifHistoryEntry? fromJson(Map<String, dynamic> m)
```

Převede jednu mapu historie nebo odmítne základní chybějící údaje.

**Vstupy, výsledek, účinky a meze:** Vyžaduje i typu String a t typu num, jinak vrátí null. t.toInt předá DateTime.fromMillisecondsSinceEpoch; volitelná y/h/b přetypuje na String? s prázdným defaultem a p na String?. Nesprávný volitelný typ, neplatný rozsah epochy nebo nekonečné číslo mohou vyhodit; nemá vlastní catch. V load tedy některé vadné řádky mizí jednotlivě, jiné znepřístupní celý seznam pro toto načtení. Samotný helper nic nezapisuje.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-eed1c5257489dcfa"></a>
## `PendingNotifTap`

**ID:** `SYMBOL-eed1c5257489dcfa` · **Umístění:** `mobile/lib/core/services/notification_center.dart:533`

```dart
class PendingNotifTap
```

Spojuje volitelný text oznámení, navigační cíl a textové ID pera.

**Vstupy, výsledek, účinky a meze:** Neměnný přenosový typ má nullable entry/target/penId. Platný výsledek consumePendingTap může mít pouze cíl bez historie nebo pouze historii bez cíle. Není potvrzením dokončené navigace nebo uložení dávky. Zdrojově posouzená odpovědnost; původní konstruktor se vykonal při testech různých větví.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).

<a id="symbol-5b27fa3c25ae6720"></a>
## `PendingNotifTap.new`

**ID:** `SYMBOL-5b27fa3c25ae6720` · **Umístění:** `mobile/lib/core/services/notification_center.dart:535`

```dart
const PendingNotifTap({this.entry, this.target, this.penId})
```

Vytvoří výsledek předání s nezávisle volitelnými poli.

**Vstupy, výsledek, účinky a meze:** Const konstruktor má všechna tři pole výchozí null a hodnoty jen uloží. Samostatně tedy připustí i prázdný objekt; consumePendingTap jej však při chybějícím řádku i cíli nevytváří. Bez I/O, pluginu nebo navigační akce; vykonán přímo i z původního spotřebitele klepnutí.

**Souvislosti:** [Historie, zápis, pending, směrování a účet](../../technika/historie-a-klepnuti.md); [plánovač](../../technika/presne-budiky.md) a [úklid účtu](../../technika/uklid-uctu.md).
