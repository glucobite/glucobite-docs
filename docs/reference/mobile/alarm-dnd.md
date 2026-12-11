# Nerušit a alarmový kanál: úplná reference

[Reference](../README.md) · [Modulový výklad](../../technika/alarm-dnd.md) · [Upozornění](../../uzivatel/upozorneni.md)

Úplný Dart modul a nativní Kotlin včetně ručně doplněné metody a callbacků. Dart byl vykonán s paměťovými náhradami; Kotlin a skutečný Android pouze přečteny. Rozhodnutí o kanálu není potvrzením doručení zvuku.

## Modul `mobile/lib/core/services/alarm_dnd_service.dart`

<a id="symbol-9469da4a09705bb4"></a>
### `AlarmDndPlatform`

**ID:** `SYMBOL-9469da4a09705bb4` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:87`

```dart
class AlarmDndPlatform
```

Rozhraní čtyř operací, které řídicí Dart potřebuje od systému pro přebití Nerušit.

**Vstupy, výsledek, účinky a meze:** Přijímá je refresh a openPolicySettings. Nullable bool odlišuje nedostupnou odpověď od záporné; implementace smí mít vlastní chyby, služba je zachytává. Rozhraní samo nic nevytváří.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-2ee8de624ad11126"></a>
### `AlarmDndPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-2ee8de624ad11126` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:95`

```dart
Future<bool?> isPolicyAccessGranted()
```

Zjistí udělený systémový přístup k politice Nerušit.

**Vstupy, výsledek, účinky a meze:** Bez vstupů; Future<bool?>. true dovolí řídicí službě požádat o založení kanálu, false/null tuto žádost vynechá.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-ed942d8bcf5344b4"></a>
### `AlarmDndPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-ed942d8bcf5344b4` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:98`

```dart
Future<bool?> openPolicyAccessSettings()
```

Požádá platformu o otevření obrazovky udělení přístupu.

**Vstupy, výsledek, účinky a meze:** Future<bool?> znamená výsledek otevření, nikoli uživatelovo udělení oprávnění. Volá openPolicySettings.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-67c81d4e05401cc5"></a>
### `AlarmDndPlatform.ensureBypassChannel`

**ID:** `SYMBOL-67c81d4e05401cc5` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:102`

```dart
Future<bool?> ensureBypassChannel()
```

Pokusí se zajistit kanál pro nízkou glykémii a vrátit jeho bypass stav.

**Vstupy, výsledek, účinky a meze:** Potenciálně mění systém založením kanálu; proto refresh volá jen při wanted a prokázaném granted. null zůstává neznámé. Nativní implementace existující kanál pouze čte.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-379ef8fb892fc409"></a>
### `AlarmDndPlatform.isBypassChannelReady`

**ID:** `SYMBOL-379ef8fb892fc409` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:106`

```dart
Future<bool?> isBypassChannelReady()
```

Přečte připravenost existujícího bypass kanálu bez jeho založení.

**Vstupy, výsledek, účinky a meze:** Future<bool?>; refresh používá při vypnutém přání nebo neprokázaném oprávnění. true může existovat i vedle nynějšího policyGranted=false.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-b3569e7b169ca42f"></a>
### `AlarmChannelAudibilityPlatform`

**ID:** `SYMBOL-b3569e7b169ca42f` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:111`

```dart
class AlarmChannelAudibilityPlatform
```

Doplňkové rozhraní pro fakta o kanálu a otevření jeho systémového nastavení.

**Vstupy, výsledek, účinky a meze:** Oddělení zachovává platformy bez této schopnosti. Nepřepisuje zvuk ani důležitost; chybějící rozhraní dává neznámý stav, ne ztlumení.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-0e73cba95ec24f93"></a>
### `AlarmChannelAudibilityPlatform.channelAudibility`

**ID:** `SYMBOL-0e73cba95ec24f93` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:121`

```dart
Future<Map<String, Object?>?> channelAudibility(String channelId)
```

Vrací fakta o právě zvoleném kanálu pro místní varovné pravidlo.

**Vstupy, výsledek, účinky a meze:** Vstup channelId; mapa notificationsEnabled, exists, importance, hasSound nebo null. Nezjišťuje skutečnou hlasitost, slyšení uživatelem ani doručení zprávy.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-cf2e00defb2c4d89"></a>
### `AlarmChannelAudibilityPlatform.openChannelSettings`

**ID:** `SYMBOL-cf2e00defb2c4d89` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:126`

```dart
Future<bool?> openChannelSettings(String channelId)
```

Otevírá systémové nastavení daného kanálu.

**Vstupy, výsledek, účinky a meze:** Vstup channelId, Future<bool?>; nativní strana může zvolit nastavení všech oznámení aplikace. Návrat nepotvrzuje změnu nastavení.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-d908d536fa1a0d5d"></a>
### `MethodChannelAlarmDndPlatform`

**ID:** `SYMBOL-d908d536fa1a0d5d` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:130`

```dart
class MethodChannelAlarmDndPlatform
```

Spojuje Dart rozhraní s AlarmDndChannel registrovaným v hlavním Flutter enginu.

**Vstupy, výsledek, účinky a meze:** Kanál com.glucobite/alarm_dnd má šest názvů metod. Neexistující plugin, chyba či nesprávný typ odpovědi se převádějí na null; pozadí obvykle používá uložené ID místo tohoto mostu.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-58608445e36889f4"></a>
### `MethodChannelAlarmDndPlatform.new`

**ID:** `SYMBOL-58608445e36889f4` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:137`

```dart
const MethodChannelAlarmDndPlatform()
```

Vytvoří bezstavový obal nad statickým nativním kanálem.

**Vstupy, výsledek, účinky a meze:** Const konstruktor bez argumentů. Neotevírá systémové nastavení ani sám nezjišťuje oprávnění.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-13c4d72238e046ca"></a>
### `MethodChannelAlarmDndPlatform._callBool`

**ID:** `SYMBOL-13c4d72238e046ca` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:141`

```dart
Future<bool?> _callBool(String method)
```

Provede bool metodu kanálu a zachová neznámou odpověď.

**Vstupy, výsledek, účinky a meze:** Vstup přesný název metody; invokeMethod\<bool>. Při jakékoli zachycené chybě debugPrint a null. Neobsahuje timeout ani opakování.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-3c884484cf6c6cea"></a>
### `MethodChannelAlarmDndPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-3c884484cf6c6cea` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:154`

```dart
Future<bool?> isPolicyAccessGranted()
```

Deleguje čtení přístupu k Nerušit přes společný obal _callBool.

**Vstupy, výsledek, účinky a meze:** Bez argumentů; metoda kanálu má totožný název isPolicyAccessGranted. Future<bool?> se nepřepisuje na false; případné účinky provádí nativní protějšek.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-19339257d9e45837"></a>
### `MethodChannelAlarmDndPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-19339257d9e45837` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:157`

```dart
Future<bool?> openPolicyAccessSettings()
```

Deleguje otevření systémového přístupu přes společný obal _callBool.

**Vstupy, výsledek, účinky a meze:** Bez argumentů; metoda kanálu má totožný název openPolicyAccessSettings. Future<bool?> se nepřepisuje na false; případné účinky provádí nativní protějšek.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-38d001c0e9937fb8"></a>
### `MethodChannelAlarmDndPlatform.ensureBypassChannel`

**ID:** `SYMBOL-38d001c0e9937fb8` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:161`

```dart
Future<bool?> ensureBypassChannel()
```

Deleguje zajištění bypass kanálu přes společný obal _callBool.

**Vstupy, výsledek, účinky a meze:** Bez argumentů; metoda kanálu má totožný název ensureBypassChannel. Future<bool?> se nepřepisuje na false; případné účinky provádí nativní protějšek.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-7b0f4d94ac2b94f1"></a>
### `MethodChannelAlarmDndPlatform.isBypassChannelReady`

**ID:** `SYMBOL-7b0f4d94ac2b94f1` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:164`

```dart
Future<bool?> isBypassChannelReady()
```

Deleguje čtení připravenosti kanálu přes společný obal _callBool.

**Vstupy, výsledek, účinky a meze:** Bez argumentů; metoda kanálu má totožný název isBypassChannelReady. Future<bool?> se nepřepisuje na false; případné účinky provádí nativní protějšek.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-2e94266ecf6027da"></a>
### `MethodChannelAlarmDndPlatform.channelAudibility`

**ID:** `SYMBOL-2e94266ecf6027da` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:167`

```dart
Future<Map<String, Object?>?> channelAudibility(String channelId)
```

Předá channelId nativnímu sběru faktů a sjednotí klíče odpovědi na String.

**Vstupy, výsledek, účinky a meze:** invokeMethod<Map<dynamic,dynamic>>; každý klíč převede toString, hodnoty ponechá. null/chyba vrací null s diagnostikou. Při kolizi textových klíčů může pozdější záznam překrýt dřívější; skutečný Kotlin vrací pevné textové klíče.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-4ac189cfd9cba954"></a>
### `MethodChannelAlarmDndPlatform.openChannelSettings`

**ID:** `SYMBOL-4ac189cfd9cba954` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:185`

```dart
Future<bool?> openChannelSettings(String channelId)
```

Předá ID kanálu systémové navigaci.

**Vstupy, výsledek, účinky a meze:** Volá openChannelSettings s mapou channelId. Bool? se zachová, chyby či nesprávný typ vrátí null; nepřepíná oprávnění.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-472d035e730a533b"></a>
### `AlarmDndStatus`

**ID:** `SYMBOL-472d035e730a533b` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:199`

```dart
class AlarmDndStatus
```

Nese snímek přání uživatele, připravenosti a dostupnosti platformních faktů.

**Vstupy, výsledek, účinky a meze:** Final pole bez mutace; policyGranted/channelReady mohou být bezpečnostní false při neznámém výsledku, což odlišuje platformKnown. Komentář o výhradně zjištěných faktech proto nelze číst doslova. Snímek není zkouška alarmu.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-82d1cda8e227bdf9"></a>
### `AlarmDndStatus.new`

**ID:** `SYMBOL-82d1cda8e227bdf9` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:202`

```dart
const AlarmDndStatus({
    required this.wanted,
    required this.policyGranted,
    required this.channelReady,
    required this.lowChannelId,
    this.platformKnown = true,
    this.channelAudible,
    this.notificationsEnabled,
  })
```

Sestaví stav bez dalšího ověřování konzistence.

**Vstupy, výsledek, účinky a meze:** Vyžaduje wanted, policyGranted, channelReady, lowChannelId; platformKnown výchozí true a nullable audibility/notifications. Volající může zadat i neslučitelnou kombinaci; konstruktor ji neopravuje.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-337ec3767cadf6b0"></a>
### `AlarmDndStatus.channelMuted`

**ID:** `SYMBOL-337ec3767cadf6b0` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:243`

```dart
bool get channelMuted
```

Určí zobrazení varování jen pro výslovné channelAudible=false.

**Vstupy, výsledek, účinky a meze:** true/unknown audibility vrací false. Je to výsledek pravidla GlucoBite, které zahrnuje i importance 3, nikoli fyzický důkaz ticha.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-016218e93b563dc9"></a>
### `AlarmDndStatus.active`

**ID:** `SYMBOL-016218e93b563dc9` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:247`

```dart
bool get active
```

Určí místní kombinaci zapnutého přání a připraveného bypass kanálu.

**Vstupy, výsledek, účinky a meze:** wanted && channelReady; ignoruje policyGranted, platformKnown i channelAudible. UI navíc odfiltruje channelMuted; telemetry getter jej neodfiltruje.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-148fd5988e28170e"></a>
### `AlarmDndStatus.activeOrUnknown`

**ID:** `SYMBOL-148fd5988e28170e` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:250`

```dart
bool? get activeOrUnknown
```

Připraví tříhodnotový bypass údaj pro dohledový tep.

**Vstupy, výsledek, účinky a meze:** Při wanted=false vždy false; jinak platformKnown ? active : null. Nevyjadřuje slyšitelnost a může zůstat true i pro kanál vyhodnocený jako ztlumený.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-0c200fc211d132a5"></a>
### `AlarmDndStatus.policyGrantedOrUnknown`

**ID:** `SYMBOL-0c200fc211d132a5` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:256`

```dart
bool? get policyGrantedOrUnknown
```

Připraví tříhodnotový údaj o oprávnění pro tep.

**Vstupy, výsledek, účinky a meze:** platformKnown ? policyGranted : null. Proto i známé granted při neznámém ready skončí pro tep jako null; oba údaje sdílejí jeden příznak dostupnosti.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-2c303c80e5a788a0"></a>
### `AlarmDndStatus.needsPermission`

**ID:** `SYMBOL-2c303c80e5a788a0` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:259`

```dart
bool get needsPermission
```

Určí, zda zapnuté přání nemá kladně doložený přístup.

**Vstupy, výsledek, účinky a meze:** wanted && !policyGranted. Při neznámé platformě může být true díky bezpečnostnímu false; nevypovídá samostatně o příčině.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-213427cafa029f9d"></a>
### `AlarmDndService`

**ID:** `SYMBOL-213427cafa029f9d` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:263`

```dart
class AlarmDndService
```

Vlastní rozhodování mezi dvěma kanály a malý most místních preferencí do pozadí a dohledu.

**Vstupy, výsledek, účinky a meze:** Nemá instanci ani vlastní alarmové prahy. Klíče alarm_bypass_dnd a alarm_low_channel_id, výchozí přání true. Používají Nastavení, průvodce a BackgroundCgmService; metoda refresh může přes nativní protějšek založit kanál.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-df68cfaaaca479d9"></a>
### `AlarmDndService._`

**ID:** `SYMBOL-df68cfaaaca479d9` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:265`

```dart
AlarmDndService._()
```

Brání vytváření instancí služby se statickými metodami.

**Vstupy, výsledek, účinky a meze:** Privátní prázdný konstruktor bez účinků; stav je v SharedPreferences a v systému.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-5f7f9b7754bdff27"></a>
### `AlarmDndService.isLowAlarmChannel`

**ID:** `SYMBOL-5f7f9b7754bdff27` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:292`

```dart
static bool isLowAlarmChannel(String channelId)
```

Rozpozná dva přesné identifikátory nízké glykémie pro kategorii a důležitost oznámení.

**Vstupy, výsledek, účinky a meze:** String je cgm_alarm_low nebo cgm_alarm_low_dnd; jiný kanál včetně hypo_prediction_alert vrátí false. Nevyhodnocuje hodnotu glykémie.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-51f6961b84570b1d"></a>
### `AlarmDndService.evaluateChannelAudible`

**ID:** `SYMBOL-51f6961b84570b1d` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:301`

```dart
static bool? evaluateChannelAudible({
    required bool? notificationsEnabled,
    required bool channelExists,
    required int? importance,
    required bool? hasSound,
  })
```

Vyhodnotí varovné pravidlo GlucoBite nad čtyřmi fakty o kanálu.

**Vstupy, výsledek, účinky a meze:** Pořadí: oznámení false→false; neexistující kanál→null; importance<4→false; hasSound false→false; některý zbývající údaj null→null; jinak true. Požadavek importance≥4 je přísnější než samotná možnost zvuku Androidu. Výsledek neurčuje doručení ani systémovou hlasitost.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-4d77ce7bc2ab2d2a"></a>
### `AlarmDndService.channelAudibleFromFacts`

**ID:** `SYMBOL-4d77ce7bc2ab2d2a` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:324`

```dart
static bool? channelAudibleFromFacts(Map<String, Object?>? facts)
```

Převede mapu platformy na vstupy pravidla audibility.

**Vstupy, výsledek, účinky a meze:** null mapa→null, bool pole přijímá jen bool, exists jen hodnotu true, importance jakékoli num přes toInt. Řetězcová čísla jsou neznámá; nefinite num může vyhodit chybu. refresh tuto chybu zachytí, přímý volající nikoli.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-3c3ba009996aa537"></a>
### `AlarmDndService.wantsBypass`

**ID:** `SYMBOL-3c3ba009996aa537` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:339`

```dart
static bool wantsBypass(SharedPreferences prefs)
```

Čte přání přebíjet Nerušit, při chybějícím klíči vrací true.

**Vstupy, výsledek, účinky a meze:** SharedPreferences.getBool bez lokálního catch. Nesprávný typ může vyhodit; obaly refresh/lowAlarmChannelId mají vlastní ochranu. Nečte oprávnění.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-b6921e6a63053a6c"></a>
### `AlarmDndService.resolveLowChannelId`

**ID:** `SYMBOL-b6921e6a63053a6c` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:343`

```dart
static String resolveLowChannelId({
    required bool wanted,
    required bool bypassReady,
  })
```

Volí ID kanálu z přání a připravenosti.

**Vstupy, výsledek, účinky a meze:** Pouze wanted && bypassReady vrátí cgm_alarm_low_dnd; ostatní tři kombinace cgm_alarm_low. Čistá funkce bez persistence a bez znalosti zvuku či policy.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-faefbff1e0e4e869"></a>
### `AlarmDndService.lowAlarmChannelId`

**ID:** `SYMBOL-faefbff1e0e4e869` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:355`

```dart
static String lowAlarmChannelId(SharedPreferences prefs)
```

Čte uložený výběr pro cestu na pozadí a znovu respektuje vypnutí uživatelem.

**Vstupy, výsledek, účinky a meze:** Jen uložené přesné bypass ID a wantsBypass=true dovolí bypass. Neznámá hodnota/chyba→legacy. Nezjišťuje současný systémový stav, takže může být zastaralý do příští refresh.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-297c35e73fc44c9f"></a>
### `AlarmDndService.refresh`

**ID:** `SYMBOL-297c35e73fc44c9f` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:372`

```dart
static Future<AlarmDndStatus> refresh({AlarmDndPlatform? platform})
```

Zjistí stav, podle předpokladů zajistí kanál, uloží výběr a aktualizuje most tepu.

**Vstupy, výsledek, účinky a meze:** Sekvenčně: prefs/přání; policy; ensure pouze při wanted&&granted=true, jinak readReady; fakta vybraného ID; zápis ID; cacheDndState. Neznámý ready→legacy, ale známý ready=true může vybrat bypass při neznámém policy. Catch chrání prefs/platform/fakta/zápis; skutečný cacheDndState má vlastní catch. False výsledek zápisu se ignoruje, snímek může nesouhlasit s trvalou cache. Bez zámku či timeoutu.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-825ab30f7897ef8a"></a>
### `AlarmDndService.setEnabled`

**ID:** `SYMBOL-825ab30f7897ef8a` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:471`

```dart
static Future<AlarmDndStatus> setEnabled(
    bool value, {
    AlarmDndPlatform? platform,
  })
```

Uloží přání a vrátí nově zjištěný stav.

**Vstupy, výsledek, účinky a meze:** Bool value; await setBool v try/catch, potom vždy refresh s tímtéž platformním obalem. Selhání nebo false zápisu nevrací explicitní chybu: refresh znovu čte starou hodnotu či default true. Samotný návrat nemusí potvrdit požadovanou změnu.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-34bb16791a7c2817"></a>
### `AlarmDndService.openLowChannelSettings`

**ID:** `SYMBOL-34bb16791a7c2817` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:485`

```dart
static Future<bool> openLowChannelSettings(
    String channelId, {
    AlarmDndPlatform? platform,
  })
```

Bezpečně požádá o otevření systémového nastavení vybraného kanálu.

**Vstupy, výsledek, účinky a meze:** Pokud platforma nepodporuje audibility rozhraní, vrací false; null či výjimka rovněž false. Otevření nepřepisuje uživatelovu volbu zvuku. Nynější UI neukazuje zvláštní chybové hlášení pro false.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-4fdc91f1c9a0388e"></a>
### `AlarmDndService.openPolicySettings`

**ID:** `SYMBOL-4fdc91f1c9a0388e` · **Umístění:** `mobile/lib/core/services/alarm_dnd_service.dart:502`

```dart
static Future<bool> openPolicySettings({AlarmDndPlatform? platform})
```

Bezpečně otevírá přístup k politice Nerušit.

**Vstupy, výsledek, účinky a meze:** Future\<bool>, deleguje openPolicyAccessSettings; null/chyba→false s debug záznamem. Ani true nepotvrzuje udělení oprávnění; obnovu dělá návrat do popředí.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

## Modul `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt`

<a id="symbol-a639d17e8d8cd148"></a>
### `AlarmDndChannel`

**ID:** `SYMBOL-a639d17e8d8cd148` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:50`

```kotlin
object AlarmDndChannel {
```

Nativní protějšek Dart služby, registrovaný MainActivity.configureFlutterEngine.

**Vstupy, výsledek, účinky a meze:** Vlastní konstanty kanálu com.glucobite/alarm_dnd a cgm_alarm_low_dnd. Provádí čtení NotificationManager, zřízení nového kanálu a navigaci. Neodesílá alarm a nemění kanál při samotném čtení.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-37da59ec27a0d21e"></a>
### `AlarmDndChannel.register`

**ID:** `SYMBOL-37da59ec27a0d21e` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:67`

```kotlin
fun register(activity: Activity, messenger: BinaryMessenger) {
```

Připojí obsluhu šesti metod k hlavnímu Flutter messengeru.

**Vstupy, výsledek, účinky a meze:** Activity a BinaryMessenger; setMethodCallHandler. Neznámá metoda notImplemented, nezachycená Exception uvnitř handleru ALARM_DND_ERROR. Životnost je navázaná na engine/Activity; opakovaná registrace mění handler.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-b109700102188ba4"></a>
### `AlarmDndChannel.register.@handler:1`

**ID:** `SYMBOL-b109700102188ba4` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:68`

```kotlin
MethodChannel(messenger, CHANNEL).setMethodCallHandler { call, result ->
```

Rozděluje volání podle method a vrací výsledek příslušného nativního helperu.

**Vstupy, výsledek, účinky a meze:** Čtyři bool metody bez argumentů, channelAudibility a openChannelSettings čtou String? channelId. Úspěch může být false; výjimka zachycená samotným helperem se již nezmění na chybovou odpověď.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-3eb1b709eed363ce"></a>
### `AlarmDndChannel.manager`

**ID:** `SYMBOL-3eb1b709eed363ce` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:98`

```kotlin
private fun manager(context: Context): NotificationManager? =
```

Získá NotificationManager bezpečným přetypováním systémové služby.

**Vstupy, výsledek, účinky a meze:** Context.getSystemService(NOTIFICATION_SERVICE) as? NotificationManager; může vrátit null. Nemá vlastní catch. Dřívější lexikální inventura nesprávně připojila následující metodu; tato reference hranici opravuje.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-d83cdd8b0ca9d62d"></a>
### `AlarmDndChannel.isPolicyAccessGranted`

**ID:** `SYMBOL-d83cdd8b0ca9d62d` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:102`

```kotlin
fun isPolicyAccessGranted(context: Context): Boolean {
```

Přečte systémový přístup k politice Nerušit.

**Vstupy, výsledek, účinky a meze:** SDK<23→false; manager null nebo systémový údaj jiný než true→false; Exception loguje a vrací false. Tato vnitřní chyba proto přijde do Dartu jako známé ne, nikoli null.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-d91e9f4873f3c921"></a>
### `AlarmDndChannel.openPolicyAccessSettings`

**ID:** `SYMBOL-d91e9f4873f3c921` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:117`

```kotlin
fun openPolicyAccessSettings(activity: Activity): Boolean {
```

Otevře obecnou systémovou obrazovku přístupu k Nerušit.

**Vstupy, výsledek, účinky a meze:** SDK<23, nenalezená Activity nebo Exception→false. Jinak resolveActivity a startActivity→true. Nečeká na udělení oprávnění ani neuděluje přístup za člověka.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-99f6ebe8836639ca"></a>
### `AlarmDndChannel.isBypassChannelReady`

**ID:** `SYMBOL-99f6ebe8836639ca` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:134`

```kotlin
fun isBypassChannelReady(context: Context): Boolean {
```

Zjistí canBypassDnd existujícího kanálu cgm_alarm_low_dnd.

**Vstupy, výsledek, účinky a meze:** SDK<26, chybějící manager/kanál nebo Exception→false. Nic nezakládá a nekontroluje aktuální hlasitost, zvuk či přístup k politice.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-1b3405dd2a08ccae"></a>
### `AlarmDndChannel.channelAudibility`

**ID:** `SYMBOL-1b3405dd2a08ccae` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:160`

```kotlin
fun channelAudibility(context: Context, channelId: String?): Map<String, Any?> {
```

Přečte globální povolení oznámení a fakta konkrétního kanálu.

**Vstupy, výsledek, účinky a meze:** Enabled se zjišťuje samostatně s chybou→null. SDK≥26, manager a neprázdné ID dovolí dotaz kanálu; existující vrátí importance a sound!=null. Chyba dotazu ponechá exists=false, takže se nerozliší neexistence od této chyby. Žádné opravy kanálu.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-3346d0dae24fb03f"></a>
### `AlarmDndChannel.openChannelSettings`

**ID:** `SYMBOL-3346d0dae24fb03f` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:199`

```kotlin
fun openChannelSettings(activity: Activity, channelId: String?): Boolean {
```

Vybere systémovou obrazovku kanálu nebo všech oznámení aplikace.

**Vstupy, výsledek, účinky a meze:** Existující kanál na SDK≥26 a oznámení neprokázaně vypnutá→channel settings; jinak app settings. Přidá package a případně channelId, ověří resolveActivity a otevře; Exception nebo chybějící obrazovka→false. Chybějící manager vede k app settings.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-ad9404cf9d7fcddb"></a>
### `AlarmDndChannel.openChannelSettings.@apply-channel:1`

**ID:** `SYMBOL-ad9404cf9d7fcddb` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:207`

```kotlin
Intent(Settings.ACTION_CHANNEL_NOTIFICATION_SETTINGS).apply {
```

Doplní navigační Intent existujícího kanálu o identitu aplikace a ID kanálu.

**Vstupy, výsledek, účinky a meze:** EXTRA_APP_PACKAGE a EXTRA_CHANNEL_ID; nemění NotificationChannel. Použito jen ve větvi channelExists && appEnabled.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-0615667b5744a08c"></a>
### `AlarmDndChannel.openChannelSettings.@apply-app:1`

**ID:** `SYMBOL-0615667b5744a08c` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:212`

```kotlin
Intent(Settings.ACTION_APP_NOTIFICATION_SETTINGS).apply {
```

Doplní navigační Intent všech oznámení o balíček aplikace.

**Vstupy, výsledek, účinky a meze:** EXTRA_APP_PACKAGE; alternativa pro chybějící kanál nebo vypnutá oznámení celé aplikace. Samo nic neotevírá.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-2217bef09ee48e39"></a>
### `AlarmDndChannel.ensureBypassChannel`

**ID:** `SYMBOL-2217bef09ee48e39` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:234`

```kotlin
fun ensureBypassChannel(context: Context): Boolean {
```

Zajistí nový kanál pouze za stanovených podmínek a přečte výsledek založení zpět.

**Vstupy, výsledek, účinky a meze:** SDK<26 či chybějící manager→false. Existující kanál hned vrací canBypassDnd bez přestavby či nového policy testu. Nový vyžaduje isPolicyAccessGranted, potom createNotificationChannel a nové čtení canBypassDnd. Zachycená Exception→false. Nenutí změnu uživatelsky ztlumeného kanálu.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

<a id="symbol-bbd306f868c88215"></a>
### `AlarmDndChannel.ensureBypassChannel.@apply:1`

**ID:** `SYMBOL-bbd306f868c88215` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/AlarmDndChannel.kt:252`

```kotlin
).apply {
```

Nastaví vlastnosti právě konstruovaného hypo kanálu před jeho registrací.

**Vstupy, výsledek, účinky a meze:** Důležitost HIGH je z konstruktoru; apply přidá popis, vibrace, světla, bypass=true, badge, zvuk TYPE_ALARM s fallback DEFAULT_NOTIFICATION_URI a AudioAttributes USAGE_ALARM/SONIFICATION. Neznamená vynucení hlasitosti nebo zvukovou zkoušku.

**Souvislosti:** [Tok Nerušit, persistence a systémových faktů](../../technika/alarm-dnd.md).

