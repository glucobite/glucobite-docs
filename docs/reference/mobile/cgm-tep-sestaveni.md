# Reference mobilu: sestavení tepu a testovací zpráva

[Kontext](../../technika/cgm-tep-sestaveni.md) · [Reference](../README.md) · [Platnost](../../zmeny/vydani.md)

Sedm přebíraných definic ve vydaném APK 1.44.0+58; v repozitáři a od APK 1.45.0+59 / 1.46.0+60 (APK 1.46.0+60 bylo u majitele nainstalované od 12. 11. 2026, dnes je u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) osm, nově `sendTestLowAlarm`. Lokální helpery mají pojmenovaného vlastníka a uzavřenou cache; nejsou samostatnou síťovou službou. Použití Snapshot a jiných getterů jako podpory neznamená převzetí celého reportéru.

<a id="symbol-49bccc847d1a250b"></a>
## `BackgroundCgmService.sendTestNotification`

**ID:** `SYMBOL-49bccc847d1a250b` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1238`

```dart
/// 🧪 Pošle JEDNU testovací notifikaci.
  ///
  /// ⚠️⚠️ **CO TAHLE METODA ⛔ NETESTUJE — a proč se tak nesmí jmenovat:**
  /// Jde kanálem `cgm_alarm_high` (`Importance.high`, ⛔ bez `CATEGORY_ALARM`,
  /// ⛔ nepřebíjí Nerušit). **Hypo alarm** jde úplně jinudy:
  /// `AlarmDndService.lowAlarmChannelId(prefs)` (`cgm_alarm_low` /
  /// `cgm_alarm_low_dnd`), `Importance.max`, `CATEGORY_ALARM`, a Nerušit
  /// **přebíjí**. ⇒ Uživatel může mít nízký kanál ztlumený a tenhle test
  /// mu přesto projde **zeleně**.
  ///
  /// ⭐⭐ PRAVIDLO: *Zkouška, která jde jinou cestou než to zkoušené,
  /// ⛔ není zkouška — je to ujištění. A falešné ujištění na alarmové cestě
  /// je horší než přiznaná mezera.*
  /// ⇒ V Nastavení se proto jmenuje **„Vyzkoušet notifikaci"**,
  /// ⛔ NE „Test alarmu". Kdo to přejmenuje, musí nejdřív změnit kanál.
  ///
  /// 🔴 A kdyby to někdo chtěl poslat SKUTEČNÝM nízkým kanálem: ⛔ nikdy
  /// naslepo. Když `cgm_alarm_low_dnd` ještě neexistuje, Android ho založí
  /// sám s `bypassDnd = false` — a to je **nevratné** (vlastnosti kanálu po
  /// založení nejdou změnit, viz `AlarmDndChannel.kt:25-45`). ⇒ Noční alarm
  /// by od té chvíle ⛔ NIKDY nepřebil Nerušit. Nejdřív
  /// `AlarmDndService.refresh()`, teprve pak číst `lowAlarmChannelId`.
  ///
  /// ⛔ Nesahá na dedup (`bgcgm_alarm_shown_*`), na frontu budíků, na snooze
  /// ani na pojistku mrtvého muže.
  static Future<void> sendTestNotification()
```

Předá jednu testovací zprávu běžnému notifikačnímu helperu.

**Vstupy, výsledek, účinky a meze:** Volá _showNotification s ID99, kanálem cgm_alarm_high, pevným českým titulkem/textem a historickým typem test_notification. Nepřidává vlastní měření glykémie, zásah do dedup/snooze/watchdogu nebo tvorbu DND bypass kanálu. Samotná metoda nemá catch okolo delegace. Zpráva netestuje cgm_alarm_low/cgm_alarm_low_dnd a její statický text o fungujících notifikacích není automatický výsledek kontroly všech kanálů či zvuku. Volá tlačítko Nastavení Vyzkoušet upozornění.

**Návaznosti:** [Původ polí, volající Nastavení a hranice závislostí](../../technika/cgm-tep-sestaveni.md). [Cache oprávnění](../../technika/cgm-cache-opravneni.md) a [časy cyklu](../../technika/cgm-provozni-stav.md) mají vlastní vysvětlení.

<a id="symbol-bb66dfb3b61acfea"></a>
## `BackgroundCgmService.sendTestLowAlarm`

**ID:** `SYMBOL-bb66dfb3b61acfea` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:1284–1323`

```dart
static Future<String> sendTestLowAlarm({required String title, required String body, AlarmDndPlatform? platform})
```

V repozitáři a od APK 1.45.0+59 / 1.46.0+60 (APK 1.46.0+60 bylo u majitele nainstalované od 12. 11. 2026, dnes je u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62; zkušební notifikace PS-5 na telefonu majitele podle pozdějšího zápisu `STAV-VYDANI-VEN-2026-11-05.md` z 12. 11. 2026 přišla, zkouška v režimu Nerušit zbývá; předchozí APK 1.44.0+58 to nemá): pošle zkoušku alarmu nízké glykémie stejnou zobrazovací cestou jako ostrý nízký prahový alarm.

**Vstupy, výsledek, účinky a meze:** Vstupy: title, body a volitelná AlarmDndPlatform (testy). Výsledek: ID kanálu, kterým zkouška šla. Postup: AlarmDndService.refresh(platform) → SharedPreferences → AlarmDndService.lowAlarmChannelId(prefs): cgm_alarm_low_dnd jen když je uložený kanál s přebitím Nerušit a uživatel přebití chce, jinak (i při chybě) cgm_alarm_low → _showNotification(id 98, kanál, title, body, type test_alarm_low, asAlarmCategory true). Účinky: _showNotification použije pro nízký kanál Importance.max, Priority.max, CATEGORY_ALARM a payload kind info; po zobrazení zapíše řádek místní Historie upozornění s typem test_alarm_low (štítek „Zkouška alarmu“). Nevolá _logNotification (serverový záznam alarmu), nezapisuje dedup bgcgm_alarm_shown_*, frontu budíků, eskalaci ani sdílení a nemění prahy ani vyhodnocení. Meze: ID 98 se liší od ostrého nízkého alarmu (ID 2), takže ho nepřepíše ani nezruší. Výjimky refresh, prefs nebo show se šíří do dlaždice. Zvuk a přebití Nerušit určuje kanál a systém; na telefonu nic neproběhlo. Volá: ZkouskaAlarmuTile.

**Návaznosti:** [Dlaždice v Nastavení](nastaveni-obrazovka.md#symbol-203f9f4d7a3ade1b), [kanál nízkého alarmu a Nerušit](../../technika/alarm-dnd.md), [uživatelský popis](../../uzivatel/upozorneni.md#zkouska-nizkeho-alarmu).

<a id="symbol-9641e0bbc6493511"></a>
## `BackgroundCgmService._bgFlushTelemetry`

**ID:** `SYMBOL-9641e0bbc6493511` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2187`

```dart
/// Diagnostická telemetrie (2026-08): pokus o odeslání nasbíraných chyb
  /// z background cyklu. Uvnitř je časový strop (nejvýš 1× za 15 min),
  /// exponenciální backoff a consent gate — tohle je jen spouštěč.
  ///
  /// PROČ TADY: telefon může běžet dny bez otevření appky (FGS/WM cyklus je
  /// jediné, co se spustí). Bez tohohle by chyby z pozadí zůstaly ve frontě,
  /// dokud uživatel appku neotevře — tedy přesně v situaci, kdy je nejvíc
  /// potřebujeme (noc, zabitá služba, mrtvý CGM zdroj).
  static Future<void> _bgFlushTelemetry()
```

Na dosaženém konci synchronizace spustí dvě oddělené best-effort provozní činnosti.

**Vstupy, výsledek, účinky a meze:** Nejprve v try čeká na ErrorTelemetry.flushIfDue, potom ve druhém try na _bgSendHeartbeat s výchozím force=false. Chyba prvního kroku nezabrání druhému. Časové brzdy, souhlas, fronta chyb a síť patří závislostem, nikoli tomuto obalu. Volání je na konci _bgSyncCGM za vnějším catch, není ve finally; z existence helperu nelze odvodit, že každý předčasný návrat vyvolá odesílání. Neprovádí vyhodnocení prahů a jeho dokončení nepotvrzuje přijetí serverem.

**Návaznosti:** [Původ polí, volající Nastavení a hranice závislostí](../../technika/cgm-tep-sestaveni.md). [Cache oprávnění](../../technika/cgm-cache-opravneni.md) a [časy cyklu](../../technika/cgm-provozni-stav.md) mají vlastní vysvětlení.

<a id="symbol-1e8484b368009b8b"></a>
## `BackgroundCgmService.sendHeartbeatNow`

**ID:** `SYMBOL-1e8484b368009b8b` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2212`

```dart
/// Poskládej provozní snímek a předej ho reportéru.
  ///
  /// ⛔ Sbírá se JEN provozní stav — žádná glykémie, žádné prahy v mmol/L,
  /// jen `true/false`, že je alarm zapnutý. Oprávnění se čtou z cache, kterou
  /// plní HLAVNÍ isolát ([MonitorHeartbeatReporter.cachePermissions]) —
  /// plugin kanály v background isolátu spolehlivě nefungují.
  /// ⭐ Pošli provozní tep OKAMŽITĚ (mimo časovou brzdu).
  ///
  /// Volá se z Nastavení hned po vědomé změně uživatele (monitoring / Nerušit).
  /// Bez tohohle by se server o VYPNUTÍ monitoringu nedozvěděl nikdy — vypnutím
  /// totiž zaniká právě ta smyčka, která tep posílá — a o ZAPNUTÍ až za 30 minut.
  /// Nikdy nehází.
  static Future<void> sendHeartbeatNow()
```

Po vědomé změně požádá o sestavení tepu s vynucenou časovou cestou.

**Vstupy, výsledek, účinky a meze:** Bez parametrů čeká na _bgSendHeartbeat(force:true) a chybu zachytí s diagnostickým výpisem. Nastavení ji používá po přepnutí monitoringu nebo Nerušit; část volání na dokončení nečeká. Force je parametr reportéru pro časovou bránu, nikoli obejití přihlášení, sítě nebo potvrzenka doručení. Sám wrapper nečte platformní oprávnění a nezaručuje, že cache už odráží aktuální systém.

**Návaznosti:** [Původ polí, volající Nastavení a hranice závislostí](../../technika/cgm-tep-sestaveni.md). [Cache oprávnění](../../technika/cgm-cache-opravneni.md) a [časy cyklu](../../technika/cgm-provozni-stav.md) mají vlastní vysvětlení.

<a id="symbol-e1b04351f21a60fe"></a>
## `BackgroundCgmService._bgSendHeartbeat`

**ID:** `SYMBOL-e1b04351f21a60fe` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2232`

```dart
static Future<void> _bgSendHeartbeat({bool force = false})
```

Sestaví jeden provozní snímek telefonu a předá jej reportéru.

**Vstupy, výsledek, účinky a meze:** Získání SharedPreferences je mimo catch; reload má vlastní catch a při chybě se pokračuje se starou cache. DeviceContext selhání se zachytí a metadata mohou chybět; local typed potlačí neočekávané kosmetické typy. Naplní monitoring, native-running bool/null, samostatné časy cyklů/měření/push, kód a čítač chyby, první tokenový marker, uložený watchdog čas, šest cachedpermission bool?, raw kanonické přepínače alarmů a source/connected. Nepřidává glykémii, dávku nebo prahy. Poslední zdroj je ve dvou polích, connected pomocník vrací jen false/null. Alarmové bool zde nemají vlastní legacy fallback/default. Datum se pouze tryParse, ne přepočet stáří nebo toLocal. Na konci čeká reportIfDue(prefs,snapshot,force); sám nemá vnější catch pro získání prefs, typové chyby a delegaci. Skutečné časové brzdy, single-flight, účet a HTTP vlastní samostatný reporter.

**Návaznosti:** [Původ polí, volající Nastavení a hranice závislostí](../../technika/cgm-tep-sestaveni.md). [Cache oprávnění](../../technika/cgm-cache-opravneni.md) a [časy cyklu](../../technika/cgm-provozni-stav.md) mají vlastní vysvětlení.

<a id="symbol-fbaf6fc34d23d6e3"></a>
## `BackgroundCgmService._bgSendHeartbeat.cachedBool`

**ID:** `SYMBOL-fbaf6fc34d23d6e3` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2238`

```dart
bool? cachedBool(String key)
```

Rozliší chybějící cache položku od známého false.

**Vstupy, výsledek, účinky a meze:** Lokální helper uzavírá prefs a přebírá klíč. Když containsKey platí, vrátí getBool, jinak null. Nezjišťuje oprávnění od systému, nekontroluje stáří cache a nespravuje odlišný typ hodnoty; ten může getterem propagovat TypeError. Volá konstrukce snímku pro runtime, DND a HC stav.

**Návaznosti:** [Původ polí, volající Nastavení a hranice závislostí](../../technika/cgm-tep-sestaveni.md). [Cache oprávnění](../../technika/cgm-cache-opravneni.md) a [časy cyklu](../../technika/cgm-provozni-stav.md) mají vlastní vysvětlení.

<a id="symbol-c555b771847baa5c"></a>
## `BackgroundCgmService._bgSendHeartbeat.parse`

**ID:** `SYMBOL-c555b771847baa5c` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2240`

```dart
DateTime? parse(String key)
```

Přečte časové pole provozního tepu bez domýšlení chybějícího data.

**Vstupy, výsledek, účinky a meze:** Přebírá klíč a uzavírá prefs; null String vrátí null, jinak DateTime.tryParse. Malformovaný text tedy chybí; typová chyba čtení má jiné chování a může propagovat. Helper nenormalizuje výsledek na místní či UTC, nesrovnává s now a neodstraňuje staré nebo budoucí značky. Další zpracování času patří reportéru.

**Návaznosti:** [Původ polí, volající Nastavení a hranice závislostí](../../technika/cgm-tep-sestaveni.md). [Cache oprávnění](../../technika/cgm-cache-opravneni.md) a [časy cyklu](../../technika/cgm-provozni-stav.md) mají vlastní vysvětlení.

<a id="symbol-a741fb0534c10c5d"></a>
## `BackgroundCgmService._bgSendHeartbeat.typed`

**ID:** `SYMBOL-a741fb0534c10c5d` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:2255`

```dart
T? typed<T>(Object? value)
```

Přijme kosmetické metadata zařízení jen při skutečně odpovídajícím typu.

**Vstupy, výsledek, účinky a meze:** Generický lokální helper T? vrátí hodnotu pouze při value is T, jinak null. Používá se pro verzi aplikace/platformu jako String a SDK jako int; např. double34.0 není požadovaný int a neprojde. Neprovádí parsování ani změnu zdrojového objektu. Selhání kosmetického pole tak samo nezablokuje celý provozní snímek; ostatní getterové chyby nejsou tímto helperem obecně chráněné.

**Návaznosti:** [Původ polí, volající Nastavení a hranice závislostí](../../technika/cgm-tep-sestaveni.md). [Cache oprávnění](../../technika/cgm-cache-opravneni.md) a [časy cyklu](../../technika/cgm-provozni-stav.md) mají vlastní vysvětlení.
