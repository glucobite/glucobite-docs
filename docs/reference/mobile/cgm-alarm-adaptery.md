# Reference adaptérů zdrojů a řad pro alarmy

[Reference](../README.md) · [Datový průchod](../../technika/cgm-alarm-adaptery.md) · [Společný výběr zdroje](priority-cgm.md) · [Serverový přenos](cgm-prenos-a-okna.md)

Třináct původních definic včetně enumu a dvou callbacků převádí mapy, řídí doplnění serveru, připravuje čerstvé řady a rozhoduje o informační hlášce. Celkem 68 nových izolovaných případů prošlo; celý cyklus a skutečné doručení tím nejsou převzaté.

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-d9b68c64706d0734"></a>
### `PreferredFallbackNoticeAction`

**ID:** `SYMBOL-d9b68c64706d0734` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:490`

```dart
enum PreferredFallbackNoticeAction
```

Rozlišuje ponechání, zobrazení a stažení informační hlášky o náhradním senzoru.

**Vstupy, výsledek, účinky a meze:** Výčtový typ má hodnoty `none`, `show` a `reset`. Je výsledkem `preferredFallbackNoticeAction`; sám nic nezobrazuje ani neukládá. Volající při `show` vytvoří tichou informační notifikaci a uloží příznak, při `reset` příznak odstraní a zkusí notifikaci zrušit. `none` ponechává současný stav, včetně existujícího příznaku při úplné absenci dat.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-3a5952ce2ff85933"></a>
### `BackgroundCgmService.alarmRowsFromReadings`

**ID:** `SYMBOL-3a5952ce2ff85933` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3074`

```dart
static List<CgmRowLike> alarmRowsFromReadings(
    Iterable<Map<String, dynamic>> readings,
  )
```

Převede mapy měření na řádky společného výběru zdroje.

**Vstupy, výsledek, účinky a meze:** Přebírá iterovatelnou kolekci map. Vynechá položky, jejichž `value` není číslem, `timestamp` není řetězcem nebo čas nelze parsovat. Vytvoří `CgmRowLike` s hodnotou jako `double`, parsovaným časem a zdrojem; neřetězcový zdroj nahradí prázdným řetězcem. Pořadí zachová, vstup nemění. Neověřuje fyziologický rozsah ani konečnost čísla, nefiltruje stáří a nepřenáší `is_calibration`, takže řádek dostane výchozí `isCalibration=false`. Používají ji rozhodnutí o doplnění serverových dat i `selectAlarmSeries`. Důsledek vynechání kalibrace popisuje FIND-D3-676. Komentář o tom, že funkce nikdy nehází, není obecnou ochranou proti výjimce z vlastního nestandardního iterátoru.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-cd1121ed93ff3d19"></a>
### `BackgroundCgmService.shouldPullServerForAlarm`

**ID:** `SYMBOL-cd1121ed93ff3d19` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3099`

```dart
static bool shouldPullServerForAlarm(
    CgmSourcePreference preference,
    List<Map<String, dynamic>> lluReadings, {
    required DateTime now,
  })
```

Po úspěšném přímém LLU čtení rozhodne, zda doplnit také serverová data.

**Vstupy, výsledek, účinky a meze:** Vstupy jsou preference zdroje, mapy LLU a explicitní `now`. Režim `latest` vždy vrací `true`. Při konkrétní prioritě vrací `false`, pokud najde odpovídající registrovanou identitu s rozdílem `now − timestamp` nejvýše 15 minut; jinak vrací `true`. Přesná hranice 15 minut se přijme. Samotný helper nemá horní mez budoucnosti, proto umělý budoucí prioritní bod může doplnění potlačit; neprokazuje to běžný výstup současného LLU parseru. Nic nestahuje ani neukládá. V `_bgSyncCGM` po výsledku `true` následuje doplnění `alarmExtra`; jeho selhání nemá samo zastavit další výběr ze získaných LLU dat.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-13a733f2d896300a"></a>
### `BackgroundCgmService.selectAlarmSeries`

**ID:** `SYMBOL-13a733f2d896300a` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3135`

```dart
static CgmAlarmSelection selectAlarmSeries(
    Iterable<Map<String, dynamic>> readings, {
    required CgmSourcePreference preference,
    required DateTime now,
  })
```

Předá normalizované mapy společnému výběru alarmových řad.

**Vstupy, výsledek, účinky a meze:** Přebírá mapy, preferenci a explicitní čas; zavolá `alarmRowsFromReadings` a poté původní `CgmSourceSelector.selectForAlarm`. Výsledkem je `CgmAlarmSelection` s jednou řadou nebo samostatnými alarmovými cíli více čerstvých senzorů. Samotný adaptér další rozhodovací pravidlo nepřidává. Společný selector odmítá čas pozdější než `now + 2 minuty`, deduplikuje známou identitu podle epochových milisekund a řadí ji sestupně. Respektuje však jen kalibrační příznak, který k němu skutečně dorazí; mapový převod jej vynechává. V cyklu se používá na spojení `readings` a `alarmExtra` před prahy, trendem a predikcí.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-7ae357a0ecd6c1d9"></a>
### `BackgroundCgmService.classifyLluException`

**ID:** `SYMBOL-7ae357a0ecd6c1d9` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3150`

```dart
static String classifyLluException(Object e)
```

Převede typ výjimky LLU na provozní kód chyby.

**Vstupy, výsledek, účinky a meze:** `TimeoutException` vrací `llu_timeout`; `IOException` a `http.ClientException` vracejí `llu_network`; `FormatException` a `TypeError` vracejí `llu_parse`; ostatní objekty vracejí `llu_exception`. Nerozlišuje HTTP statusy ani text chyby a nic neodesílá. Používá ji `guardLluFetch`. Izolovaný nosič použil skutečné standardní výjimky Dartu a výslovný místní typový nosič HTTP výjimky; neověřoval skutečného HTTP klienta.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-68367ed2bf1b699b"></a>
### `BackgroundCgmService.guardLluFetch`

**ID:** `SYMBOL-68367ed2bf1b699b` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3159`

```dart
static Future<String?> guardLluFetch(
    Future<String?> Function() fetch, {
    Future<void> Function(String code)? onException,
  })
```

Zachytí selhání LLU načtení a vrátí kód pro navazující serverový pokus.

**Vstupy, výsledek, účinky a meze:** Přebírá asynchronní `fetch` a volitelný asynchronní `onException`. Úspěšně dokončený návrat předá beze změny: `null` znamená úspěch, řetězec již rozpoznané selhání. Callback se spouští pouze po zachycené výjimce, nikoli po vráceném chybovém kódu. Při výjimce ji klasifikuje, vypíše diagnostiku a vyčká callbacku; jeho chybu pohltí a původní klasifikovaný kód zachová. Funkce sama nestahuje ze serveru. Až volající `_bgSyncCGM` po nenulovém kódu přepíná přes `fallbackToServer`.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-622855c33f6ec0da"></a>
### `BackgroundCgmService.freshSeriesForPrediction`

**ID:** `SYMBOL-622855c33f6ec0da` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3187`

```dart
static List<CgmRowLike> freshSeriesForPrediction(
    List<CgmRowLike> series, {
    required DateTime now,
    required Duration maxAge,
  })
```

Vybere a seřadí dostatečně čerstvé body pro predikci.

**Vstupy, výsledek, účinky a meze:** Přebírá seznam `CgmRowLike`, explicitní `now` a maximální stáří `maxAge` jako `Duration`. Ponechá body s časem nejvýše `now + 2 minuty` a stářím nejvýše `maxAge`, včetně obou hranic. Nový seznam seřadí od nejnovějšího; při méně než třech bodech vrátí prázdný seznam. Zachovává objekty bodů a vstupní seznam nemění. Sama neověřuje zdroj, kalibraci, konečnost ani fyziologický rozsah, nededuplikuje a nenormalizuje záporné `maxAge`. Jediný zdroj zajišťuje předchozí výběr a `predictionSeriesForAlarm`; tři body ještě nezaručují vypočitatelnou rychlost.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-e7e9eb4a7d48f56e"></a>
### `BackgroundCgmService.freshSeriesForPrediction.@sort:1`

**ID:** `SYMBOL-e7e9eb4a7d48f56e` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3207`

```dart
(a, b)
```

Řadí čerstvé body predikce od nejnovějšího času.

**Vstupy, výsledek, účinky a meze:** Porovnávací callback uvnitř `freshSeriesForPrediction` vrací `b.timestamp.compareTo(a.timestamp)`. Mění pořadí nově vytvořeného pracovního seznamu, nikoli původního vstupu. Shodným časům nedává další pořadí podle zdroje ani hodnoty; nevytváří deduplikaci. Je součástí původní vymezené funkce a má vlastní stabilní inventární identitu.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-29ff201f9e226a42"></a>
### `BackgroundCgmService.predictionSeriesForAlarm`

**ID:** `SYMBOL-29ff201f9e226a42` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3211`

```dart
static List<List<CgmRowLike>> predictionSeriesForAlarm(
    CgmAlarmSelection selection, {
    required DateTime now,
    required Duration maxAge,
  })
```

Připraví samostatnou čerstvou predikční řadu pro každý vybraný alarmový cíl.

**Vstupy, výsledek, účinky a meze:** Pro každý `selection.alarmTargets` zavolá `freshSeriesForPrediction` se stejným `now` a `maxAge`, odstraní prázdné výsledky a vrátí seznam seznamů. Při správně sestaveném výběru tím nesmíchá dva senzory; sama dodaný výběr znovu nerozděluje podle štítků. Pořadí cílů přebírá od `alarmTargets`, u více zdrojů tedy od vyšší nejnovější glykémie k nižší. Zdroj s méně než třemi čerstvými body vypadne samostatně. Následný původní cyklus zkouší rychlost a další podmínky predikce; tato funkce sama nepočítá dávku, nevytváří upozornění ani nepotvrzuje platnost predikce.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-f08a943399987b3e"></a>
### `BackgroundCgmService.predictionSeriesForAlarm.@where:1`

**ID:** `SYMBOL-f08a943399987b3e` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3226`

```dart
(s)
```

Vynechá prázdnou řadu z výstupu přípravy predikce.

**Vstupy, výsledek, účinky a meze:** Predikát vrací `s.isNotEmpty`. Neověřuje další počet, čas ani zdroj; minimálně tři body zajišťuje předchozí `freshSeriesForPrediction`. Callback se vykonává při sestavení výstupního seznamu v `predictionSeriesForAlarm` a neovlivňuje úložiště ani notifikace.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-5cc42c8acd6cbd1e"></a>
### `BackgroundCgmService.preferredFallbackNoticeAction`

**ID:** `SYMBOL-5cc42c8acd6cbd1e` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3228`

```dart
static PreferredFallbackNoticeAction preferredFallbackNoticeAction({
    required CgmSourcePreference preference,
    required CgmAlarmSelection selection,
    required bool alreadyShown,
    required DateTime now,
    required int maxAgeMinutes,
  })
```

Rozhodne o informační hlášce při použití náhradního senzoru.

**Vstupy, výsledek, účinky a meze:** Přebírá preferenci, výběr, boolean `alreadyShown`, explicitní čas a práh `maxAgeMinutes`. Pro konkrétní prioritu, skutečný `fellBack`, známé `sourceId` a poslední bod se stářím v celých minutách nejvýše práh vrací `show`, případně `none`, pokud již byla hláška ukázaná. Při známém zdroji mimo tuto situaci vrací `reset`, pokud byla ukázaná; jinak `none`. Při `sourceId=null` vrací vždy `none`, takže úplný výpadek příznak nemaže. Používá zkrácení `Duration.inMinutes`: práh 15 propustí i 15 minut 59 sekund. Sama nemá horní budoucí mez ani informaci o identitě dříve oznámené priority. Rozhodnutí nic nezobrazuje a není důkazem doručení alarmu.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-8e8b801e7e452212"></a>
### `BackgroundCgmService.preferredFallbackNotice`

**ID:** `SYMBOL-8e8b801e7e452212` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3270`

```dart
static ({String title, String body}) preferredFallbackNotice({
    required String preferredLabel,
    required String activeLabel,
    int minuty = PrefKeys.defaultSignalLossMinutes,
  })
```

Sestaví český titulek a text informace o náhradním senzoru.

**Vstupy, výsledek, účinky a meze:** Přebírá popisek prioritního a aktivního senzoru a počet `minuty`, ve výchozím stavu 15. Vrací pojmenovanou dvojici `title` a `body`; oba texty interpolují předané hodnoty. Sama hodnoty neověřuje ani neomezuje, nečte preference a nic nezobrazuje. Volající předává `minutyHlasky` a teprve potom vytváří tichou informační notifikaci. Text je nyní přímo česky v implementaci; nejde o výpočet klinické spolehlivosti ani potvrzení, že systémové doručení právě funguje.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

<a id="symbol-ab8d9b4194eeb729"></a>
### `BackgroundCgmService.minutyHlasky`

**ID:** `SYMBOL-ab8d9b4194eeb729` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:3292`

```dart
static int minutyHlasky(int prahZtratySignaluMin)
```

Omezí počet minut uvedený v informaci o náhradním senzoru.

**Vstupy, výsledek, účinky a meze:** Vrací menší z předaného prahu ztráty signálu a `kCgmPreferredStaleAfter.inMinutes`, tedy 15. Při nastavení 5/15/30 vrátí 5/15/15. Nulu ani záporné číslo sama neopravuje; současné uživatelské nastavení má vlastní rozsah. Výsledek mění pouze text `preferredFallbackNotice`, nikoli hranici samotného výběru zdroje nebo stáří predikce.

**Souvislosti:** [Datový průchod a rozhodovací karty](../../technika/cgm-alarm-adaptery.md), [pravidlo společného výběru](../../medicina/volba-cgm.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-cgm-alarm-adaptery-20261023).

