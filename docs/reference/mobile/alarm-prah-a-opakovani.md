# Prahový alarm: přijetí měření, opakování a předání oznámení

[Reference](../README.md) · [Přesný průchod](../../technika/alarmy-prah-a-opakovani.md) · [Matematická pravidla](../../medicina/alarmy.md)

Osm vybraných metod a jeden callback BackgroundCgmService. Spolu s devíti dřívějšími kartami jde o18 ze132 definic rozsáhlé služby; tato stránka není úplným výkladem jejího startu, síťového cyklu ani WorkManageru. Původní vybrané metody běžely s pevnými hodinami a syntetickými předvolbami/pluginem.

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-32d000b115f839be"></a>
### `BackgroundCgmService.acceptAlarmReading`

**ID:** `SYMBOL-32d000b115f839be` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5042`

```dart
static Future<bool> acceptAlarmReading(
    SharedPreferences prefs, {
    required String? sourceId,
    required DateTime readingTimestamp,
    DateTime? now,
  })
```

Propustí pouze časově nové měření konkrétního zdroje a posune monotónní značky.

**Vstupy, výsledek, účinky a meze:** Async přijímá předvolby, nullable sourceId a čas měření, volitelně now. Klíč per zdroj, pro null přípona _legacy. Původní isNewReadingTimestamp odmítá stejný/starší bod i každý budoucí okamžik. Při přijetí zapíše zdrojovou bránu a jen pokud jsou vyšší i společný poslední alarmový/signal-loss čas. Neověřuje samotnou glykémii ani preference zdrojů; volající již vybírá zdroj. Zapisuje před následnou max-age kontrolou. Bez atomického compare-and-set; chyby předvoleb se šíří.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

<a id="symbol-332391cd09934548"></a>
### `BackgroundCgmService._fireThresholdAlarm`

**ID:** `SYMBOL-332391cd09934548` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5129`

```dart
static Future<void> _fireThresholdAlarm(
    SharedPreferences prefs, {
    required bool isLow,
    required double value,
    required double threshold,
    String? sourceId,
  })
```

Uplatní krátké potlačení stejného prahového alarmu, připraví text a předá jej zobrazovací cestě.

**Vstupy, výsledek, účinky a meze:** Low/high má společné razítko a hodnotu napříč zdroji. V okně 90s a při stejné či lepší hodnotě skončí; horší znamená pro low menší a high větší. Jinak zapíše timestamp/hodnotu PŘED pluginem. Low id 2 používá vybraný DND kanál a kategorii alarm, high id 1 vlastní kanál bez této kategorie. Do historie se typ low/high připíná původním ID kanálu. Po úspěšném _showNotification zařadí serverový log bez čekání na jeho dokončení se sourceId. Není to potvrzení zvuku; chyba pluginu nechá již zapsaný čas. Čtení/zápis není atomický zámek mezi izoláty. Záporný časový rozdíl může stále splnit 90s okno.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

<a id="symbol-9b1dca8a2753185a"></a>
### `BackgroundCgmService.trendCooldownKey`

**ID:** `SYMBOL-9b1dca8a2753185a` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5249`

```dart
static String trendCooldownKey(String kind)
```

Sestaví společný klíč času posledního zobrazení konkrétního běžného trendu.

**Vstupy, výsledek, účinky a meze:** String kind vloží do bgcgm_trend_shown_[kind]_ts. Není per zdroj; funkce nic nečte ani nezapisuje. Povolování druhu kontroluje asercí další helper. Existující hlavní cesta jej používá pro rising, nikoli jako důkaz cooldownu falling.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

<a id="symbol-35408cf187f125a0"></a>
### `BackgroundCgmService.trendAlarmCooldownElapsed`

**ID:** `SYMBOL-35408cf187f125a0` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5253`

```dart
static Future<bool> trendAlarmCooldownElapsed(
    SharedPreferences prefs, {
    required String kind,
    DateTime? now,
  })
```

Povolí běžný trend po 30 minutách a rovnou rezervuje jeho čas.

**Vstupy, výsledek, účinky a meze:** Async čte getInt klíče, při kladném posledním čase, nyní>=poslední a rozdílu<30min vrátí false bez zápisu. Jinak setInt(now) a true; pokles hodin tedy tuto bránu otevírá. Aserce připouští rising/falling, avšak současný checkGlucoseAlarm volá helper jen pro rising jako poslední podmínku. Rezervace je před skutečným oznámením, chyby se šíří; bez atomického uzamčení.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

<a id="symbol-83797f1340bd3c36"></a>
### `BackgroundCgmService.lowAlarmRepeatDue`

**ID:** `SYMBOL-83797f1340bd3c36` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5319`

```dart
static bool lowAlarmRepeatDue({
    required double? prevValue,
    required double value,
    required double lowThreshold,
    required int lastShownMs,
    required int nowMs,
    required int? readingMs,
  })
```

Čistě posoudí, zda trvající nízký prahový stav splňuje podmínky opakování.

**Vstupy, výsledek, účinky a meze:** Bere předchozí/aktuální glykémii a lowThreshold v mmol/l, poslední oznámení a now/reading jako epoch ms. Chybějící čas, více než 60s do budoucnosti, stáří>15min, chybějící předchozí hodnota, kterákoli hodnota nad prahem či poslední čas<=0 vedou kfalse. Rovnost prahu i15min stáří projde. True při odstupu>=15min nebo při posledním čase více než 15min v budoucnosti. Nepíše, neplánuje timer a neobchází následnou 90s deduplikaci. Nenahrazuje přísnější vstupní bránu, která budoucnost odmítá celou; sám negarantuje konečnost čísel.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

**Místa čtení konfigurace opakování a tlumení.** Jde o konstanty `static const` třídy `BackgroundCgmService` (`mobile/lib/core/services/background_cgm_service.dart`). Uživatel je nemění. Číselné hodnoty se tu jen popisují, nehodnotí (DK11). Kotva řádku je vlastní kotvou ID.

| ID | Konstanta a hodnota | Kdo ji čte a účinek |
|---|---|---|
| <a id="cfg-alarm-repeat--crosssourcealarmwindow"></a>`CFG-ALARM-REPEAT-_crossSourceAlarmWindow` | `_crossSourceAlarmWindow` = `Duration(seconds: 90)` | `_fireThresholdAlarm`: do 90 s od posledního prahového oznámení téhož druhu (nízká nebo vysoká, společně pro všechny zdroje) se oznámení se stejnou nebo lepší hodnotou nezobrazí; horší hodnota se zobrazí vždy. |
| <a id="cfg-alarm-repeat--trendalarmcooldown"></a>`CFG-ALARM-REPEAT-_trendAlarmCooldown` | `_trendAlarmCooldown` = `Duration(minutes: 30)` | `trendAlarmCooldownElapsed` (pro testy zveřejněno jako `trendAlarmCooldown`): běžný trend smí znovu zaznít po 30 min. Hlavní cesta helper volá jen pro „stoupá“. |
| <a id="cfg-alarm-repeat--lowalarmrepeat"></a>`CFG-ALARM-REPEAT-_lowAlarmRepeat` | `_lowAlarmRepeat` = `Duration(minutes: 15)` | `lowAlarmRepeatDue` (pro testy `lowAlarmRepeatInterval`): opakování nízké glykémie nejdřív 15 min po posledním oznámení; razítko víc než 15 min v budoucnosti vede k opakování. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md). |
| <a id="cfg-alarm-repeat--lowalarmrepeatmaxage"></a>`CFG-ALARM-REPEAT-_lowAlarmRepeatMaxAge` | `_lowAlarmRepeatMaxAge` = `Duration(minutes: 15)` | `lowAlarmRepeatDue`: měření starší než 15 min se neopakuje. Vazba: [CALC-ALARM-LOW-REPEAT](../../technika/alarmy-prah-a-opakovani.md). |
| <a id="cfg-alarm-repeat-lowalarmshowntskey"></a>`CFG-ALARM-REPEAT-lowAlarmShownTsKey` | `lowAlarmShownTsKey` = `bgcgm_alarm_shown_low_ts` | Klíč `SharedPreferences` s časem posledního nízkého prahového oznámení v epoch ms. `checkGlucoseAlarm` ho čte jako `lastShownMs` pro `lowAlarmRepeatDue`. Zapisuje ho `_fireThresholdAlarm` (klíč sestavený z druhu se stejnou hodnotou) ještě před zobrazením, takže razítko nedokazuje skutečné zaznění. |

<a id="symbol-8cb0b93d9815dfe8"></a>
### `BackgroundCgmService.checkGlucoseAlarm`

**ID:** `SYMBOL-8cb0b93d9815dfe8` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5435`

```dart
static Future<void> checkGlucoseAlarm(
    double value, {
    double? trendMmolPerMin,
    DateTime? readingTimestamp,
    String? sourceId,
  })
```

Provede společné mobilní posouzení prahů, opakování nízkého alarmu, trendů a rizikové hodiny.

**Vstupy, výsledek, účinky a meze:** Async se používá z popředí a pozadí. Získá prefs, zapíše technický cyklus/heartbeat, poté pro časované čtení bránu novějšího bodu a stáří v celých minutách podle signal-loss nastavení. Načte prahy/enables a per-source předchozí hodnotu se společným seedem. První hodnota/překročení spustí příslušný fire; pak reload prefs při zapnuté nízké a value<=prahu a samostatná čistá podmínka opakování. Až potom uloží baseline, posoudí rescue<3,9 s60minutovým limitem, rychlé a běžné trendy a rizikovou hodinu. Vysoké trvalé pásmo novou opakovací větev nemá. Přesné pořadí a výjimky souběhu jsou v kontextu. Nemá vlastní globální zámek ani timer; plugin/prefs výjimky neproměňuje na úspěšné doručení. Null timestamp přeskočí hlavní časovou bránu, ale opakování nízkého nepovolí.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

<a id="symbol-87c4b6bcce495515"></a>
### `BackgroundCgmService.checkGlucoseAlarm.@map:1`

**ID:** `SYMBOL-87c4b6bcce495515` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5803`

```dart
(s)
```

Převede jednotlivý text uložené rizikové hodiny na nullable celé číslo.

**Vstupy, výsledek, účinky a meze:** Callback trimuje jeden prvek rozdělený čárkou a volá int.tryParse. Navazující whereType\<int> zahodí nečíselné, toSet sloučí duplicity. Sám neomezuje rozsah 0–23; časová shoda je až porovnání se současnou místní hodinou. Nevytváří predikci ani nový serverový výpočet.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

<a id="symbol-205b94eedd0487e2"></a>
### `BackgroundCgmService.isNewReadingTimestamp`

**ID:** `SYMBOL-205b94eedd0487e2` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5835`

```dart
static bool isNewReadingTimestamp(
    DateTime candidate, {
    required int lastAcceptedMs,
    DateTime? now,
  })
```

Porovná kandidáta s posledním přijatým časem stejného zdroje a s nynějškem.

**Vstupy, výsledek, účinky a meze:** DateTime candidate, required lastAcceptedMs a volitelný now. True pouze pokud candidate není po current a epoch ms je přísně větší než uložený. Rovnost nynějšku projde, rovnost minulého bodu nikoli. Čisté, neřeší maximální stáří, kvalitu či numerickou hodnotu.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

<a id="symbol-73ac5e9fc94a7a00"></a>
### `BackgroundCgmService._showNotification`

**ID:** `SYMBOL-73ac5e9fc94a7a00` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6535`

```dart
static Future<void> _showNotification({
    required int id,
    required String channelId,
    required String title,
    required String body,
    String? type,
    bool asAlarmCategory = false,
  })
```

Předá místní oznámení pluginu a teprve potom uloží jeho plný text do historie.

**Vstupy, výsledek, účinky a meze:** Přijímá ID, channelId, titulek/tělo, volitelný vlastní typ a kategorii alarm. Připraví synchronní ID historie/payload info, od DND helperu zjistí low kanál, použije české mapované jméno kanálu. Pro low důležitost/priority max, high důležitost high, ostatní default; kategorii alarm určuje zvláštní argument, nikoli název kanálu. Await plugin.show předchází await NotificationCenter.record(type??channelId). Selhání pluginu historii nepřidá; selhání historie může nastat po zobrazení. Tato metoda není OS potvrzení zvuku ani atomická transakce. Původní metoda běžela s výslovnými plugin/history/DND nosiči.

**Souvislosti:** [Průchod a jeho meze](../../technika/alarmy-prah-a-opakovani.md) rozlišuje časové brány, první překročení, opakování, deduplikaci, text a skutečné doručení. DND helper, heartbeat, plugin a úložiště historie jsou výslovné nosiče.

