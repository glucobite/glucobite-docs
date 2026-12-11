# Reference mobilu: watchdog a podmínka obnovy

[Kontext](../../technika/monitor-watchdog.md) · [Reference](../README.md) · [Platnost](../../zmeny/vydani.md)

Významy jsou ověřené podle těl konkrétních zdrojů. Izolovaný běh nahrazuje pouze vnější účinky RAM poskytovateli; neprohlašuje se za zkoušku Androidu, sítě nebo klinického výsledku. Soukromé prázdné konstruktory jsou posouzené zdrojově.

## Zdroj `mobile/lib/core/services/background_monitor_watchdog.dart`

<a id="symbol-4b36828bc3f17172"></a>
### `BackgroundMonitorWatchdog`

**ID:** `SYMBOL-4b36828bc3f17172` · **Umístění:** `mobile/lib/core/services/background_monitor_watchdog.dart:57`

```dart
class BackgroundMonitorWatchdog
```

Spravuje plán jednoho nezávislého oznámení při chybějícím obnovení pojistky.

**Vstupy, výsledek, účinky a meze:** Statický modul vlastní ID43, kanál cgm_monitor_watchdog, obsah oznámení a prefs epochový čas plánovaného výstřelu. Heartbeat plán posouvá a disarm ruší přes NotificationGateway. Sám nečte CGM, nevykonává prahový alarm a neověřuje zvuk nebo budoucí doručení. V dokumentačním ověření jsou skutečná Dart pravidla a recording gateway, nikoli Android AlarmManager.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-watchdog.md).

<a id="symbol-2278d6a9f45f0069"></a>
### `BackgroundMonitorWatchdog._`

**ID:** `SYMBOL-2278d6a9f45f0069` · **Umístění:** `mobile/lib/core/services/background_monitor_watchdog.dart:58`

```dart
BackgroundMonitorWatchdog._()
```

Omezuje vytváření instance statického watchdogu.

**Vstupy, výsledek, účinky a meze:** Prázdný soukromý konstruktor nemá registraci, I/O ani vlastní stav. Produkční použití je přes statické heartbeat/disarm/armedFor; konstruktor má jen zdrojový přezkum.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-watchdog.md).

<a id="symbol-9464be677e8fa988"></a>
### `BackgroundMonitorWatchdog.heartbeat`

**ID:** `SYMBOL-9464be677e8fa988` · **Umístění:** `mobile/lib/core/services/background_monitor_watchdog.dart:94`

```dart
/// Zavolej po KAŽDÉM doběhlém cyklu sběru (z libovolného isolátu).
  /// Best-effort — nikdy nehází, nikdy nesmí zdržet ani shodit smyčku.
  static Future<void> heartbeat(
    SharedPreferences prefs, {
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Zkusí naplánovat pojistku na 45min dopředu, pokud není dosavadní termín ještě dost daleko.

**Vstupy, výsledek, účinky a meze:** Now lze předat, jinak bere aktuální čas. Pokud uložený termín minus now přesahuje 45−20=25min, vrátí se bez gateway. Při rovnosti 25min už znovu plánuje +45min; proti původnímu plánu tedy stačí 20min uplynulého času. Gateway vrátí true→uloží termín, false→zruší marker, výjimka→catch může ponechat starý marker. Přesné parametry a úspěch API nejsou důkaz budoucího zvuku. Jednotlivé operace nemají rollback, klíč ani plán nejsou kontrolou čerstvosti měření.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-watchdog.md).

<a id="symbol-2fe67a88a012740c"></a>
### `BackgroundMonitorWatchdog.disarm`

**ID:** `SYMBOL-2fe67a88a012740c` · **Umístění:** `mobile/lib/core/services/background_monitor_watchdog.dart:124`

```dart
/// Zavolej, když monitoring uživatel VYPNE (nebo se služba korektně ukončí) —
  /// jinak by pojistka za 45 min hlásila poplach na něco, co vypnul sám.
  static Future<void> disarm(
    SharedPreferences prefs, {
    NotificationGateway? gateway,
  })
```

Zkusí zrušit oznámení ID43 a pak odstranit plánovaný čas.

**Vstupy, výsledek, účinky a meze:** Použije předanou gateway nebo produkční implementaci; čeká cancel a teprve potom remove prefs. Chybu pohltí catch. Pokud cancel selže, marker se nemusí odstranit; pokud selže následné odstranění, zrušenému plánu může odpovídat starý údaj. Metoda neověřuje počet zbývajících systémových budíků nebo skutečné alarmové doručení.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-watchdog.md).

<a id="symbol-6c4abbbe8dee8589"></a>
### `BackgroundMonitorWatchdog.armedFor`

**ID:** `SYMBOL-6c4abbbe8dee8589` · **Umístění:** `mobile/lib/core/services/background_monitor_watchdog.dart:139`

```dart
/// Diagnostika pro UI: je pojistka právě nasazená a na kdy?
  static DateTime? armedFor(SharedPreferences prefs)
```

Přečte uložený termín pro diagnostiku bez dotazu na OS.

**Vstupy, výsledek, účinky a meze:** Chybějící int vrátí null; jinak DateTime.fromMillisecondsSinceEpoch. Existující 0 je epochový čas, ne absence; minulý termín se sám nemaže. Nemá catch pro vadný typ/čtecí chybu. Getter neprokazuje, že OS právě drží plán nebo bude schopen zprávu zobrazit.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-watchdog.md).

## Zdroj `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-a693a1d622c668cd"></a>
### `BackgroundCgmService.armWatchdogOnDelivery`

**ID:** `SYMBOL-a693a1d622c668cd` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2105`

```dart
/// ⭐ AUTH-NIGHT (2026-08-30): nasaď pojistku mrtvého muže — ale VÝHRADNĚ
  /// tehdy, když cyklus prokazatelně DODAL CGM data (a tedy prošel
  /// vyhodnocením prahů).
  ///
  /// ## Proč ne na vstupu cyklu (jak to bylo do 8/2026)
  ///
  /// Pojistka má odpovídat na otázku „**vyhodnocují se alarmy?**", ne
  /// „otočila se smyčka?". Cyklus, který spadl na chybějícím tokenu, mrtvé
  /// síti nebo 500 ze serveru, se otočí úplně stejně jako zdravý — jen
  /// nevyhodnotí ANI JEDEN práh. Heartbeat na vstupu takový cyklus započítal
  /// jako zdraví a pojistku odsunul; hlídka tím kryla přesně ten stav, kvůli
  /// kterému vznikla.
  ///
  /// ## Riziko planého poplachu je záměrně přijaté
  ///
  /// 45 minut bez jediného CGM bodu = alarmy PROKAZATELNĚ neběží, ať je
  /// příčina jakákoli (token, síť, server, senzor). Ohlásit to je správně —
  /// viz doc `BackgroundMonitorWatchdog`: „Směr chyby je vždy radši planý
  /// poplach než ticho." Riziko je navíc malé: server-pull i LLU `/graph`
  /// vracejí i STARŠÍ body (limit=3 / ~12 h zpět), takže rozehřívání senzoru
  /// ani krátká díra v datech `readings` nevyprázdní.
  ///
  /// [readings] prázdné (nebo monitoring vypnutý) ⇒ NEnasazovat — budík
  /// doběhne a uživatel se to dozví.
  @visibleForTesting
  static Future<void> armWatchdogOnDelivery(
    SharedPreferences prefs,
    List<Map<String, dynamic>> readings, {
    NotificationGateway? gateway,
    DateTime? now,
  })
```

Při neprázdném vstupu a zapnutém monitorování zkusí obnovit nezávislou pojistku.

**Vstupy, výsledek, účinky a meze:** Přebírá prefs, readings a nepovinnou gateway/now. Prázdný seznam nebo isMonitoringOn=false ihned končí; jinak předá původní heartbeat. Celý blok má catch. Samotný helper nečte čas ani hodnotu žádné položky, neověřuje výběr alarmTargets nebo dokončené posouzení prahů. Doložený caller za alarmovým try/catch předává původní readings; i chybu evaluátoru zachytí a může pokračovat sem. Syntetický starý neprázdný vstup pojistku obnovil, nikoli celý klinický alarm. Jde o dříve evidované omezení FINDING-WATCHDOG-FRESH, ne nový duplicitní nález.

**Souvislosti:** [Vlastnictví, algoritmus, volající a hranice důkazů](../../technika/monitor-watchdog.md).
