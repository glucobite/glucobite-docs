# Reference mobilu: provozní reportér

[Kontext](../../technika/monitor-heartbeat-reporter.md) · [Reference](../README.md) · [Platnost](../../zmeny/vydani.md)

Významy jsou ověřené podle těl konkrétních zdrojů. Izolovaný běh nahrazuje pouze vnější účinky RAM poskytovateli; neprohlašuje se za zkoušku Androidu, sítě nebo klinického výsledku. Soukromé prázdné konstruktory jsou posouzené zdrojově.

## Zdroj `mobile/lib/core/services/monitor_heartbeat_reporter.dart`

<a id="symbol-076efb2bbc3c477b"></a>
### `MonitorHeartbeatSnapshot`

**ID:** `SYMBOL-076efb2bbc3c477b` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:68`

```dart
class MonitorHeartbeatSnapshot
```

Přenáší neměnný provozní snímek do přípravy payloadu a časové brány.

**Vstupy, výsledek, účinky a meze:** Třicet nullable položek zahrnuje metadata, monitoring, samostatné časy, chyby, watchdog, oprávnění, alarmové přepínače a CGM identitu. Nemá glykémii, dávku ani číselné prahy, ale některé položky jsou volné řetězce. Sama třída nevynucuje délky, rozsahy, povolené ID či sémantickou redakci textu. Vytváří ji BackgroundCgmService a přijímá reportér; není serverová potvrzenka ani vyhodnocení zdraví člověka.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-8330c68242533c06"></a>
### `MonitorHeartbeatSnapshot.new`

**ID:** `SYMBOL-8330c68242533c06` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:71`

```dart
const MonitorHeartbeatSnapshot({
    this.appVersion,
    this.osName,
    this.osSdk,
    this.monitoringEnabled,
    this.fgsRunning,
    this.lastCycleFgsAt,
    this.lastCycleWmAt,
    this.lastCycleFgAt,
    this.lastReadingMeasuredAt,
    this.lastReadingSource,
    this.lastPushSuccessAt,
    this.consecutiveFailures,
    this.lastErrorCode,
    this.lastErrorAt,
    this.backendTokenFaultCode,
    this.backendTokenUnavailableSince,
    this.watchdogArmedFor,
    this.watchdogLastFiredAt,
    this.watchdogFiredCount,
    this.permNotifications,
    this.permBatteryUnrestricted,
    this.permExactAlarms,
    this.permDndPolicy,
    this.dndBypassActive,
    this.hcPermissionsGranted,
    this.alarmLowEnabled,
    this.alarmHighEnabled,
    this.alarmSignalLossEnabled,
    this.cgmSource,
    this.cgmSourceConnected,
  })
```

Sestaví neměnný snímek z již známých hodnot.

**Vstupy, výsledek, účinky a meze:** Const konstruktor pouze přiřadí 30 pojmenovaných nullable položek. Nemá vlastní časové převody, default 0 pro čítače, validaci nebo I/O. Chybějící položka zůstává null; výchozí nulu čítače může dodat volající. Kontrakt backendu má dodatečné délkové, číselné a časové požadavky, které tento konstruktor neověřuje.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-71f96f0f8478e166"></a>
### `MonitorHeartbeatReporter`

**ID:** `SYMBOL-71f96f0f8478e166` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:153`

```dart
class MonitorHeartbeatReporter
```

Spravuje cache oprávnění, časové brzdy, instalaci a jeden probíhající odesílací řetězec tepu.

**Vstupy, výsledek, účinky a meze:** Statické _sending, completer a jediné odložené vynucené volání vlastní jeden isolate. Běžný souběh přeskočí, vynucený drží pouze nejnovější snímek. Trvalé časové a permission klíče jsou v prefs. Skutečný HTTP klient a secure token jsou vlastní závislosti; debugClient/debugAccessToken slouží testům. Modul neposílá glykémii jako vlastní pole a sám nezaručuje sémantický obsah volných technických textů. Nemá atomický zámek napříč isolaty ani vlastní časovač.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-3d34dd89549d4f2d"></a>
### `MonitorHeartbeatReporter._`

**ID:** `SYMBOL-3d34dd89549d4f2d` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:154`

```dart
MonitorHeartbeatReporter._()
```

Zabrání běžnému veřejnému vytváření instance statického reportéru.

**Vstupy, výsledek, účinky a meze:** Prázdný soukromý konstruktor nepřidává stav, registraci ani I/O. Produkční rozhraní používá statické metody. Vykonané chování se vztahuje na ně; samotný privátní konstruktor má pouze zdrojový rozbor.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-8b2a7a644e065ed8"></a>
### `MonitorHeartbeatReporter.cachePermissions`

**ID:** `SYMBOL-8b2a7a644e065ed8` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:213`

```dart
/// Ulož stav oprávnění, aby ho tep mohl přečíst i z background isolátu.
  ///
  /// `null` znamená „nepodařilo se zjistit" a **zapisuje se jako null**, ne
  /// jako `false`. Vymyšlená hodnota by v dohledu vypadala jako fakt; „nevím"
  /// se aspoň pozná (pravidlo pozitivní detekce).
  static Future<void> cachePermissions(
    SharedPreferences prefs, {
    bool? notifications,
    bool? batteryUnrestricted,
    bool? exactAlarms,
    bool? dndPolicyGranted,
    bool? dndBypassActive,
  })
```

Při startu uloží trojici runtime oprávnění a dvojici stavu Nerušit.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs a pět nepovinných bool?. Přes _put postupně zapíše notifications/battery/exact/DND policy/aktivní bypass a až pak společný čas cache v epochových ms. Null odstraní příslušný klíč, false zůstane false; HC tato metoda nemění. Jediný catch připouští částečné zápisy a přeskočení zbývajících operací po chybě. Volá startovní BackgroundCgmService s předem zjištěným stavem. Původní běh této závislosti je doložen i dřívějším dokumentačním ověřením oprávnění, jeho případy se znovu nepočítají.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-cefdb8f5e4c69b6e"></a>
### `MonitorHeartbeatReporter.cacheDndState`

**ID:** `SYMBOL-cefdb8f5e4c69b6e` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:241`

```dart
/// ČÁSTEČNÝ zápis mostu — JEN stav „Nerušit".
  ///
  /// ⭐ 2026-09-01: `mh_dnd_*` klíče se do 8/2026 psaly VÝHRADNĚ ze startu
  /// aplikace ([cachePermissions] z `BackgroundCgmService.initialize`). Když
  /// uživatel přepnul „Hypo alarm přebije Nerušit" v Nastavení, most se
  /// neaktualizoval a tep hlásil serveru hodnotu z posledního startu appky —
  /// klidně celou noc. Dohled z toho vyrobil `dnd_may_silence` nad telefonem,
  /// na kterém bylo přebíjení zapnuté.
  ///
  /// Proto tenhle úzký zápis: volá ho [AlarmDndService.refresh], tedy JEDINÉ
  /// místo, které stav Nerušit vůbec zjišťuje — každá cesta (start appky,
  /// otevření Nastavení, přepnutí, návrat ze systémového nastavení) tím most
  /// dorovná sama. ⛔ `null` = „nevíme" (nativní kanál neodpověděl) a ukládá se
  /// jako CHYBĚJÍCÍ klíč, ne jako `false`.
  static Future<void> cacheDndState(
    SharedPreferences prefs, {
    required bool? policyGranted,
    required bool? bypassActive,
  })
```

Dorovná pouze DND část sdílené cache po zjištění Nerušit.

**Vstupy, výsledek, účinky a meze:** Vyžaduje nullable policyGranted a bypassActive. Přes _put mění jen dva DND klíče, potom společný čas; ostatní permission položky zachová. Null znamená odstranění, nikoli false. Chybu pohltí jediný catch bez rollbacku. Volá AlarmDndService.refresh, takže změna v Nastavení není odkázána jen na další start aplikace.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-e8d6576e78431dc2"></a>
### `MonitorHeartbeatReporter.cacheRuntimePermissions`

**ID:** `SYMBOL-e8d6576e78431dc2` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:272`

```dart
/// ČÁSTEČNÝ zápis mostu — JEN runtime oprávnění (notifikace / baterie /
  /// přesné budíky). ⛔ Klíčů `mh_dnd_*` se NEDOTÝKÁ.
  ///
  /// ⭐ 2026-09-21: [cachePermissions] mělo jediné volání — start aplikace
  /// (`BackgroundCgmService.initialize`). Když uživatel odebral oprávnění
  /// v systémovém nastavení (nebo ho naopak udělil po výzvě v Nastavení),
  /// tep hlásil serveru hodnotu z posledního startu appky — klidně dny.
  /// Nerušit tenhle problém už nemá (`AlarmDndService.refresh` píše most
  /// sám přes [cacheDndState]); tohle je stejný úzký zápis pro zbylé tři.
  ///
  /// Proč ne prostě [cachePermissions] s `null` pro DND: ta by chybějící
  /// hodnotu ZAPSALA jako chybějící klíč (viz [_put]) — tedy by smazala
  /// platný stav Nerušit, který tam `AlarmDndService.refresh` uložil.
  /// ⛔ `null` = „nevíme" a ukládá se jako CHYBĚJÍCÍ klíč, ne jako `false`.
  ///
  /// 🩺 2026-09-21 (B2-a): + [hcPermissionsGranted] — oprávnění k Health
  /// Connectu. Patří sem ze stejného důvodu jako ty tři: mění se jen mimo
  /// appku (nastavení Health Connectu) a jediný jistý okamžik po změně je
  /// návrat do popředí. Zdroj = `HealthConnectService.checkPermissions()`
  /// z HLAVNÍHO isolátu; ⛔ `null` = nevíme = chybějící klíč, ne `false`.
  static Future<void> cacheRuntimePermissions(
    SharedPreferences prefs, {
    required bool? notifications,
    required bool? batteryUnrestricted,
    required bool? exactAlarms,
    required bool? hcPermissionsGranted,
  })
```

Značky z komentářů kódu jsou v citacích vynechané.

Obnoví runtime trojici a HC bez přepsání uloženého Nerušit.

**Vstupy, výsledek, účinky a meze:** Přebírá čtyři required bool? a prefs. Mění notifications/battery/exact/HC, pak společný čas; DND policy/bypass nechá být. _put při null maže, při bool zapíše i false. Jeden catch může ponechat smíšenou cache a starý čas. Volá návratová UI sonda; neprovádí sama request oprávnění, plugin ani okamžité odeslání. Dřívější vykonané permission případy se nepřičítají znovu.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-d3c7e551727e07e0"></a>
### `MonitorHeartbeatReporter.cacheHealthConnectState`

**ID:** `SYMBOL-d3c7e551727e07e0` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:313`

```dart
/// ČÁSTEČNÝ zápis mostu — JEN oprávnění k Health Connectu.
  ///
  /// 🩺 2026-09-21 (B2-a): stejný vzor jako [cacheDndState] — volá ho
  /// `HealthConnectService.checkPermissions()`, tedy JEDINÉ místo, které
  /// stav HC oprávnění vůbec zjišťuje. Každá cesta, která se na oprávnění
  /// zeptá (dashboard při startu, stránka Garmin, dialog po udělení), tím
  /// most dorovná sama — ⛔ bez dalšího volání Health Connectu navíc
  /// (každé volání HC navíc je riziko, viz pojistka v `HealthConnectService`).
  /// ⛔ `null` = nevíme a ukládá se jako CHYBĚJÍCÍ klíč, ne jako `false`.
  /// ⛔ Ostatních klíčů mostu se NEDOTÝKÁ.
  static Future<void> cacheHealthConnectState(
    SharedPreferences prefs, {
    required bool? granted,
  })
```

Dorovná jediný HC klíč z aktuálního výsledku jeho služby.

**Vstupy, výsledek, účinky a meze:** Přebírá required bool? granted. Přes _put mění jen HC permission a společný čas, ostatní klíče ponechá. Null odstraní předchozí hodnotu, false vyjadřuje známé neúplné udělení. Jediný catch zachytí chybu, ale nevrátí předchozí zápis. Volá vlastní HealthConnectService při kontrole; nejde o získání skutečných zdravotních hodnot.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-bf9985e9aab0c922"></a>
### `MonitorHeartbeatReporter._put`

**ID:** `SYMBOL-bf9985e9aab0c922` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:338`

```dart
/// ⛔ `null` NEZAPISUJ jako `false` — „nevím" musí zůstat prázdné pole.
  static Future<void> _put(
    SharedPreferences prefs,
    String key,
    bool? value,
  )
```

Vyjádří nullable permission hodnotu zápisem nebo odstraněním klíče.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs, String key a bool?. Null čekaně odstraní klíč, jinak setBool s true/false. Sám nemá catch a nevyhodnocuje bool návrat prefs; ochranu a pořadí vlastní nadřazená cache metoda. Neprovádí kontrolu oprávnění ani reload.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-42d2efdc7b866c96"></a>
### `MonitorHeartbeatReporter.fingerprint`

**ID:** `SYMBOL-42d2efdc7b866c96` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:353`

```dart
/// Otisk stavu. Když se změní, tep smí odejít dřív než za plný interval.
  ///
  /// Schválně tu NEJSOU časová razítka cyklů — ta se mění pořád a otisk by
  /// se lišil při každém průchodu, takže by brzda nefungovala.
  @visibleForTesting
  static String fingerprint(MonitorHeartbeatSnapshot s)
```

Vytvoří textový otisk vybraných stavových změn pro dřívější tep.

**Vstupy, výsledek, účinky a meze:** Spojí 17 položek oddělovačem |: monitoring/running, šest oprávnění, tři alarmové přepínače, CGM source/connected, dva kódy chyby, verzi aplikace a čas posledního vystřelení watchdogu. Časy běžných cyklů/měření/push, čítače, OS a plánovaný watchdog čas záměrně nevstupují. Nejde o kryptografický hash. Texty neuniká; libovolná sousední pole s | mohou vytvořit stejný otisk. Zkouška to ukazuje na umělých textových polích, nikoli na doloženém incidentu běžného producenta.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-172b60438743d89c"></a>
### `MonitorHeartbeatReporter.shouldSend`

**ID:** `SYMBOL-172b60438743d89c` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:380`

```dart
/// Má se teď tep odeslat?
  @visibleForTesting
  static bool shouldSend({
    required int nowMs,
    required int? lastSentAtMs,
    required String? lastFingerprint,
    required String currentFingerprint,
    int intervalSeconds = defaultIntervalSeconds,
    int changeIntervalSeconds = minChangeIntervalSeconds,
  })
```

Rozhodne o časové přípustnosti prvního, pravidelného nebo změnového tepu.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou epochové ms now/lastSent, předchozí a aktuální otisk a intervaly v sekundách s default 1800/300. Chybějící poslední čas nebo záporný elapsed po posunu hodin vrací true. Jinak >=plný interval vrací true; před ním smí jen změněný otisk při elapsed>=změnový interval. Rovnosti hranici přijímá. Čistý helper neomezuje záporné či malé vlastní intervaly; skutečný odesílací volající plný interval předem clampuje.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-dc41bc788eb2e557"></a>
### `MonitorHeartbeatReporter.shouldSendNow`

**ID:** `SYMBOL-dc41bc788eb2e557` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:398`

```dart
/// Brána, kterou reálně používá [reportIfDue] — [force] přebíjí obě brzdy.
  ///
  /// Vlastní funkce (a ne `force || shouldSend(...)` schované uvnitř odesílání)
  /// proto, aby šlo OTESTOVAT, že vědomé přepnutí v Nastavení projde hned —
  /// tedy že se dohled o vypnutém monitoringu dozví i tehdy, když tím vypnutím
  /// zanikne smyčka, která tep posílá.
  @visibleForTesting
  static bool shouldSendNow({
    required bool force,
    required int nowMs,
    required int? lastSentAtMs,
    required String? lastFingerprint,
    required String currentFingerprint,
    int intervalSeconds = defaultIntervalSeconds,
    int changeIntervalSeconds = minChangeIntervalSeconds,
  })
```

Dovolí vynucené volání nebo deleguje běžnou časovou bránu.

**Vstupy, výsledek, účinky a meze:** Force=true vrací true přes krátké OR; jinak předá všechny časové a otiskové vstupy shouldSend. Sama neověří účet, HTTP nebo to, zda akci provedl člověk. Význam force je obejití této časové brzdy, nikoli povolení či potvrzení odeslání. Volá _odesliJeden.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-64f865a3ed8c11ac"></a>
### `MonitorHeartbeatReporter.buildPayload`

**ID:** `SYMBOL-64f865a3ed8c11ac` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:424`

```dart
/// JSON payload. ⛔ **Allowlist** — vejde se sem jen to, co je tady
  /// vyjmenované. Klíče, které jsou `null`, se vynechávají (server má sloupce
  /// nullable a prázdné pole je čitelnější než `"null"`).
  @visibleForTesting
  static Map<String, Object?> buildPayload(
    MonitorHeartbeatSnapshot s, {
    required String deviceId,
    DateTime? now,
  })
```

Převede známé položky snímku do vyjmenovaného JSON objektu.

**Vstupy, výsledek, účinky a meze:** Povinně vloží předaný device_id a sent_at z now nebo aktuálního času. Pomocí put přidá nejvýše 30 známých položek, null vynechá, false/0 zachová; časové hodnoty převádí na UTC Z. Tvar má nejvýše 32 polí a žádné vlastní GLU/dávkové/prahové pole. Nevaliduje backendové délky, rozsahy, device_id nebo význam textu, takže některý vytvořitelný objekt může backend odmítnout. Zákaz extra polí a absence float anotací neznamenají automatickou redakci libovolného technického textu.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-2441fd526eebc904"></a>
### `MonitorHeartbeatReporter.buildPayload.put`

**ID:** `SYMBOL-2441fd526eebc904` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:437`

```dart
void put(String key, Object? value)
```

Vloží do vytvářeného objektu pouze známou hodnotu.

**Vstupy, výsledek, účinky a meze:** Lokální helper uzavírá out a přijímá key/value. Hodnotu různou od null přiřadí; false, 0 i prázdný String jsou známé hodnoty a zůstanou. Nepovoluje externí libovolný seznam klíčů: volá jej vyjmenovaná těla buildPayload. Sám neprovádí sanitizaci textu nebo backendovou validaci.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-1f271d5903ec7ed0"></a>
### `MonitorHeartbeatReporter.isoUtc`

**ID:** `SYMBOL-1f271d5903ec7ed0` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:477`

```dart
/// ⛔ Časy vždy v UTC s `Z`. Naivní razítko server odmítne — a je to tak
  /// správně: hodiny telefonu se od serverových běžně liší a tiché vyložení
  /// „jako by to bylo UTC" je přesně ta třída chyb, kterou projekt už jednou
  /// zaplatil u CGM dedup.
  @visibleForTesting
  static String? isoUtc(DateTime? value)
```

Vytvoří UTC ISO text s výslovným Z nebo zachová neznámo.

**Vstupy, výsledek, účinky a meze:** Null vrací null, jinak toUtc a toIso8601String; pokud řetězec nekončí Z, přidá jej. Zachovává časový okamžik, nikoli původní zónový popisek. Nekontroluje stáří či přípustnou budoucnost a neodhaduje čas senzoru. Používá _iso pro všechna časová pole payloadu.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-e4781669799ec047"></a>
### `MonitorHeartbeatReporter._iso`

**ID:** `SYMBOL-e4781669799ec047` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:490`

```dart
static String? _iso(DateTime? value)
```

Předá nullable čas společnému UTC formátování.

**Vstupy, výsledek, účinky a meze:** Pouze deleguje isoUtc(value) bez dalšího účinku. Nevyhodnocuje čerstvost nebo lokální čas; obal sjednocuje použití v buildPayload.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-72c63fc24c1febab"></a>
### `MonitorHeartbeatReporter.deviceId`

**ID:** `SYMBOL-72c63fc24c1febab` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:492`

```dart
/// Stabilní ID instalace (vytvoří se při prvním použití).
  static Future<String> deviceId(SharedPreferences prefs)
```

Přečte nebo vytvoří identifikátor instalace používaný v tepu.

**Vstupy, výsledek, účinky a meze:** Existující String délky alespoň 4 vrací bez regexu či horní meze. Jinak vytvoří i + aktuální mikrosekundy v základu 36 + identityHashCode objektu prefs v základu 36, uloží a vrátí. Nečte IMEI ani Android ID; není to kryptografický UUID ani důkaz celosvětové jedinečnosti. Zápis chybu předává, bool výsledek neověřuje. Backend navíc omezuje znaky/délku4–64, takže libovolný neplatný starý prefs řetězec nemusí projít.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-1cf5817f728c3632"></a>
### `MonitorHeartbeatReporter.reportIfDue`

**ID:** `SYMBOL-1cf5817f728c3632` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:505`

```dart
/// Pošli tep, pokud je čas. **Nikdy nevyhazuje a nikdy nezdrží alarmy.**
  ///
  /// [force] = pošli TEĎ, bez časové brzdy. ⛔ Smí ho zapnout jen **vědomá
  /// akce uživatele** (přepnutí monitoringu / Nerušit v Nastavení), a to
  /// z jednoho konkrétního důvodu:
  ///
  ///   * změnovou cestu (1× za 5 min) rozjede až PŘÍŠTÍ background cyklus —
  ///     a když uživatel monitoring právě VYPNUL, žádný příští cyklus už
  ///     nebude. Server by se změnu nedozvěděl nikdy a hlásil by pořád starý
  ///     stav (přesně to se stalo 1. 9. 2026),
  ///   * a naopak po ZAPNUTÍ nemá smysl nechat dohled tvrdit „vypnuto"
  ///     dalších 30 minut.
  ///
  /// Baterie tím netrpí: frekvenci tady limituje prst uživatele, ne timer.
  static Future<void> reportIfDue(
    SharedPreferences prefs,
    MonitorHeartbeatSnapshot snapshot, {
    DateTime? now,
    bool force = false,
  })
```

Zpracuje běžné a vynucené žádosti s jedním probíhajícím řetězcem v isolatu.

**Vstupy, výsledek, účinky a meze:** Při _sending běžnou žádost ihned přeskočí. Force uloží jedinou nejnovější trojici prefs/snapshot/now a čeká na aktivní completer. První vlastník zvedne příznak, zavolá _odesliJeden a pak vyprázdní nejnovější odložený force; novější během čekání může starší nahradit. Finally vždy uvolní příznak a dokončí čekající future. Čekající A může skončit po pokusu B, aniž se A samostatně poslalo. Void ani completer nejsou serverová potvrzenka. Statika nechrání jiné isolaty a metoda sama nereloaduje prefs ani nepřipíná účet do snímku.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-507a1bd0cc84dd8d"></a>
### `MonitorHeartbeatReporter._odesliJeden`

**ID:** `SYMBOL-507a1bd0cc84dd8d` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:565`

```dart
/// Jeden pokus o odeslání. **Nikdy nevyhazuje.**
  static Future<void> _odesliJeden(
    SharedPreferences prefs,
    MonitorHeartbeatSnapshot snapshot, {
    DateTime? now,
    required bool force,
  })
```

Provede jeden časově povolený pokus o odeslání provozního payloadu.

**Vstupy, výsledek, účinky a meze:** Určí stamp a otisk; plný interval z prefs/default1800 omezí na 300–86400s. ShouldSendNow vyhodnotí před tokenem. Null token skončí, jinak sestaví payload s deviceId a požádá klienta o POST na pevnou API cestu s Bearer a JSON, HTTP čekání má 8s. Libovolný 2xx uloží postupně čas, otisk a případný serverový interval; ostatní stav či výjimka nové značky neuloží. DeviceId už přesto mohl vzniknout. Tělo Ack kompletně nevaliduje, chybný text odpovědi nezruší transportní úspěch. Jediný catch a jednotlivé zápisy netvoří transakci; osm sekund není horní mez celé práce s tokenem/prefs nebo drainu.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-604e2897eb5f619d"></a>
### `MonitorHeartbeatReporter._applyServerInterval`

**ID:** `SYMBOL-604e2897eb5f619d` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:630`

```dart
static Future<void> _applyServerInterval(
    SharedPreferences prefs,
    String body,
  )
```

Převezme číselnou celočíselnou radu serveru pro další plný interval.

**Vstupy, výsledek, účinky a meze:** JSON dekóduje jako objekt a pouze int next_after_seconds zapíše do prefs. Chybějící, nečitelný nebo jinak typovaný údaj ignoruje; catch pohltí i chybu zápisu. Sám neomezuje záporná nebo velká čísla, clamp proběhne až při dalším pokusu. Serverová hodnota může po clampu snížit default 1800 až na 300, nikoli jen prodloužit. Nejde o vlastní časovač nebo zaručenou frekvenci.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-54b1f99cc1235f46"></a>
### `MonitorHeartbeatReporter._accessToken`

**ID:** `SYMBOL-54b1f99cc1235f46` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:647`

```dart
static Future<String?> _accessToken()
```

Získá aktuální přístupový údaj pro konkrétní pokus.

**Vstupy, výsledek, účinky a meze:** Při debugAccessToken zavolá testový provider mimo vlastní catch a vrací jeho hodnotu bez filtru prázdného textu. Běžná větev čte jen AuthSecureKeys.accessToken ze secure storage; null/prázdno nebo chyba znamenají null. Sama token neobnovuje, nemigruje legacy a nepoužívá snapshot jako identitu účtu. Ve zkoušce byl i secure storage pouze RAM, nikoli skutečný trezor.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-d2dfd06902da0ddc"></a>
### `_OdlozenyTep`

**ID:** `SYMBOL-d2dfd06902da0ddc` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:661`

```dart
class _OdlozenyTep
```

Drží nejnovější vynucenou žádost po dobu předchozího odesílání.

**Vstupy, výsledek, účinky a meze:** Neměnná trojice reference prefs, snapshot a nullable now. Nejde o trvalou frontu, neobsahuje token nebo serverové potvrzení a při ukončení isolatu se ztratí. Má jediný slot v reportéru; novější force jej nahrazuje.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).

<a id="symbol-efeb171ed610edcd"></a>
### `_OdlozenyTep.new`

**ID:** `SYMBOL-efeb171ed610edcd` · **Umístění:** `mobile/lib/core/services/monitor_heartbeat_reporter.dart:664`

```dart
const _OdlozenyTep(this.prefs, this.snapshot, this.now)
```

Sestaví uchovanou trojici vynuceného volání.

**Vstupy, výsledek, účinky a meze:** Const poziční konstruktor přiřadí prefs/snapshot/now bez kopie předvoleb, validace nebo I/O. Používá reportIfDue při souběhu; actualtoken se čte až při následném odesílacím pokusu.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-heartbeat-reporter.md).
