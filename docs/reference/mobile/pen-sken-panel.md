# Reference panelu čtení pera a návazných akcí

[Celá obsluha skenu](pen-sken.md) · [Průchod](../../technika/nfc-sken-a-import.md) · [Návod](../../uzivatel/inzulin-a-pera.md)

Tato část obsahuje 65 z celkových 112 definic obsluhy skenu. Dalších třináct definic dvojího zápisu má vlastní dříve dokončenou referenci. Původní vybraná logika byla vykonána v sadě 62 kontrol s RAM okolím; Flutter panel, NFC, SQL a skutečná síť zůstávají mimo tuto exekuci.

## Modul `mobile/lib/presentation/utils/pen_scan_helper.dart`

<a id="symbol-fef66617ec38c7ba"></a>
### `showPenScanSheet`

**ID:** `SYMBOL-fef66617ec38c7ba` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:41`

```dart
Future<void> showPenScanSheet(BuildContext context)
```

Otevře přidání prvního pera nebo skutečný skenovací panel.

**Vstupy, výsledek, účinky a meze:** Await UserSettingsService.getPenConfigs; po návratu mounted guard. Bez konfigurací nabídne Zrušit/Přidat, s konfigurací předá jméno a ID prvního pera a příznak, zda některé je Echo Plus. Čeká na zavření panelu. Chyby nastavení nemá vlastní catch; zpočátku zobrazené první pero není potvrzení identity právě čteného pera.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-ed086b4964ed2e29"></a>
**Otevření dialogu `UI-ed086b4964ed2e29`** (`showModalBottomSheet<void>`, `pen_scan_helper.dart:54`, vlastník `showPenScanSheet`): Spodní list „nejdřív přidejte pero“ (`showModalBottomSheet<void>`), když není nastavené žádné pero. „Zrušit“ ho zavře. Akce `penAddFirstAction` ho zavře a otevře přidání pera (`Navigator.push<bool>`).

<a id="ui-3d40598ee53711d2"></a>
**Otevření dialogu `UI-3d40598ee53711d2`** (`showModalBottomSheet<void>`, `pen_scan_helper.dart:133`, vlastník `showPenScanSheet`): Spodní list čtení pera přes NFC (`showModalBottomSheet<void>`, `isScrollControlled: true`) s widgetem `_PenScanSheet`. Předává jméno a ID prvního pera a příznak `showEchoWarning`, pokud je mezi pery Echo Plus.

<a id="symbol-e81576b8166d9e77"></a>
### `showPenScanSheet.@builder:1`

**ID:** `SYMBOL-e81576b8166d9e77` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:60`

```dart
(ctx)
```

Sestaví panel vysvětlující, že zatím není přidané pero.

**Vstupy, výsledek, účinky a meze:** Použije české lokalizace, dvě akce a dolní odsazení. Sám nenastavuje typ inzulinu ani nečte NFC.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-pen-scan-no-pen-cancel"></a>
<a id="symbol-9fca12bef9d84512"></a>
### `showPenScanSheet.@builder:1.@onPressed:1`

**ID:** `SYMBOL-9fca12bef9d84512` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:89`

```dart
()
```

Zavře nabídku bez přidání pera.

**Vstupy, výsledek, účinky a meze:** UI-PEN-SCAN-NO-PEN-CANCEL: Navigator.pop(ctx), žádný zápis.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-pen-scan-add-first"></a>
<a id="symbol-62e8c9e723aaa13d"></a>
### `showPenScanSheet.@builder:1.@onPressed:2`

**ID:** `SYMBOL-62e8c9e723aaa13d` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:105`

```dart
()
```

Otevře průvodce přidáním pera a případně znovu sken.

**Vstupy, výsledek, účinky a meze:** UI-PEN-SCAN-ADD-FIRST: zavře panel, await Navigator.push\<bool> AddPenWizardPage. Jen výsledek true a stále mounted kontext spustí unawaited showPenScanSheet; zrušený průvodce neotevírá nový sken.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-ff32debbd7e763bd"></a>
### `showPenScanSheet.@builder:1.@onPressed:2.@builder:1`

**ID:** `SYMBOL-ff32debbd7e763bd` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:110`

```dart
(_)
```

Vytvoří prázdný průvodce přidáním pera.

**Vstupy, výsledek, účinky a meze:** Const AddPenWizardPage bez předvyplněného skenu. Návrat bool zpracuje obsluha tlačítka.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-917ccc4cfb6f0d4f"></a>
### `showPenScanSheet.@builder:2`

**ID:** `SYMBOL-917ccc4cfb6f0d4f` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:140`

```dart
(ctx)
```

Vytvoří skutečný stavový panel skenu z konfigurace per.

**Vstupy, výsledek, účinky a meze:** Předá pens.first.name/penId a výsledek any(isEchoPlus). Panel sám později řeší jméno skutečně rozpoznaného serialu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-9174a547d4d42587"></a>
### `showPenScanSheet.@builder:2.@any:1`

**ID:** `SYMBOL-9174a547d4d42587` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:144`

```dart
(p)
```

Zjistí, zda se mezi konfiguracemi nachází Echo Plus.

**Vstupy, výsledek, účinky a meze:** Vrací p.isEchoPlus; spouští preventivní vysvětlení i tehdy, když první konfigurované pero je jiný model.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-5b7c71a35466fbeb"></a>
### `_PenScanSheet`

**ID:** `SYMBOL-5b7c71a35466fbeb` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:247`

```dart
class _PenScanSheet
```

Nese výchozí údaje a vlastní životní cyklus jednoho skenovacího panelu.

**Vstupy, výsledek, účinky a meze:** StatefulWidget má penName,penId,showEchoWarning; skutečný driver, pokusy a import řídí State. Samotná instance nečte pera.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-bf23505c2aeb8b93"></a>
### `_PenScanSheet.new`

**ID:** `SYMBOL-bf23505c2aeb8b93` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:250`

```dart
const _PenScanSheet({
    required this.penName,
    required this.penId,
    this.showEchoWarning = false,
  })
```

Převezme povinné jméno/ID a výchozí Echo upozornění.

**Vstupy, výsledek, účinky a meze:** Const konstruktor, showEchoWarning=false. PenId slouží i hlavičce; driver identifikuje čtené pero samostatně.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-670b7601b5390266"></a>
### `_PenScanSheet.createState`

**ID:** `SYMBOL-670b7601b5390266` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:260`

```dart
State<_PenScanSheet> createState()
```

Vytvoří nový izolovaný stav skenovacího panelu.

**Vstupy, výsledek, účinky a meze:** Vrací _PenScanSheetState; globální PenScanGate je přesto sdílená s průvodcem.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-71bebb33e20c9364"></a>
### `_PenScanSheetState`

**ID:** `SYMBOL-71bebb33e20c9364` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:264`

```dart
class _PenScanSheetState
```

Vlastní jeden driver, časovače, generační číslo pokusu a výsledek importu.

**Vstupy, výsledek, účinky a meze:** Uchovává scanning/done/error, počty, přenos, pauzu, rozpracovaný Future, neúplné dávky, značky prostřiku a probíhající vracení. Generace chrání výsledek NFC před starým pokusem, není kontrolou generace účtu. Přidělený driver existuje po celou dobu panelu a umožňuje cancel v dispose. Chybu driveru převede nejprve přes `textChybyNfcPera`, teprve potom použije dosavadní texty (`PEN_ENDED`, obecné selhání čtení). ID pera v hlavičce zobrazuje přes `zobrazitelneIdPera`.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-3d9879b51331a83b"></a>
### `_PenScanSheetState.initState`

**ID:** `SYMBOL-3d9879b51331a83b` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:307`

```dart
void initState()
```

Po prvním vykreslení vyžádá první sken.

**Vstupy, výsledek, účinky a meze:** Super a addPostFrameCallback; neposílá okamžitou NFC operaci během konstrukce widgetu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-7420d2fcba323df1"></a>
### `_PenScanSheetState.initState.@addPostFrameCallback:1`

**ID:** `SYMBOL-7420d2fcba323df1` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:310`

```dart
(_)
```

Spustí sken jen při stále připojeném panelu.

**Vstupy, výsledek, účinky a meze:** Mounted guard, pak _startScanWithTimeout. Během čekání na první frame se panel mohl zavřít.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-cf179578b175692a"></a>
### `_PenScanSheetState.dispose`

**ID:** `SYMBOL-cf179578b175692a` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:315`

```dart
void dispose()
```

Ukončí časovače a požádá o zrušení nativního čtení.

**Vstupy, výsledek, účinky a meze:** Cancel timeout/pauseTicker, zvýšení generace, unawaited driver.cancelScan, super.dispose. Nečeká na ukončení driveru a nevrací zpět již vložené dávky.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-pen-scan-retry"></a>
<a id="symbol-137b23f716eaaa22"></a>
### `_PenScanSheetState._startScanWithTimeout`

**ID:** `SYMBOL-137b23f716eaaa22` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:326`

```dart
void _startScanWithTimeout()
```

Respektuje pauzu/bránu a zahájí jeden uživatelem vyžádaný pokus.

**Vstupy, výsledek, účinky a meze:** UI-PEN-SCAN-RETRY: Bez mounted nic. Zruší předchozí timeout; zbývající pauza vyvolá countdown(startWhenDone:true). Obsazená brána zobrazí již běžící čtení. Po úspěšném begin uloží Future _startScan a Timer90s. Opakování po chybě není automatické; doběhnutí pauzy pouze splní již vyžádaný pokus.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-5bc0ac2a3aa2ebc1"></a>
### `_PenScanSheetState._startScanWithTimeout.@setState:1`

**ID:** `SYMBOL-5bc0ac2a3aa2ebc1` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:339`

```dart
()
```

Ukáže, že jiné čtení již drží bránu.

**Vstupy, výsledek, účinky a meze:** scanning=false,done=true,error z penReadAlreadyRunning. Tento callback sám nezastavuje cizí driver.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-5afc2d6e8c467d76"></a>
### `_PenScanSheetState._startScanWithTimeout.@Timer:1`

**ID:** `SYMBOL-5afc2d6e8c467d76` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:347`

```dart
()
```

Předá vypršení čekání samostatné obsluze.

**Vstupy, výsledek, účinky a meze:** Unawaited _onScanTimeout; tato obsluha rozhodne, zda již běží přenos a rušit se nemá.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-2f73d627cd7704ba"></a>
### `_PenScanSheetState._startPauseCountdown`

**ID:** `SYMBOL-2f73d627cd7704ba` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:352`

```dart
void _startPauseCountdown({bool startWhenDone = false})
```

Zobrazí zaokrouhlený zbytek pauzy a případně dokončí žádost o další pokus.

**Vstupy, výsledek, účinky a meze:** Zruší starý ticker, sekundy z mikrosekund zaokrouhluje nahoru. Při nule vymaže waiting a jen startWhenDone spustí sken. Jinak nastaví stav a tik každou sekundu; při odpojení se ticker zastaví. Není to tvrdá záruka časování při pozastaveném procesu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-7939324f5870dc89"></a>
### `_PenScanSheetState._startPauseCountdown.secondsLeft`

**ID:** `SYMBOL-7939324f5870dc89` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:356`

```dart
int secondsLeft()
```

Zaokrouhlí kladný zbytek pauzy nahoru na sekundy.

**Vstupy, výsledek, účinky a meze:** us<=0→0, jinak (us+999999)~/1000000. I zbytek jedné mikrosekundy znamená jednu sekundu, což zabrání rekurzi při nulovém zobrazení a dosud nepovoleném begin.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-9ba7f019f9e86add"></a>
### `_PenScanSheetState._startPauseCountdown.@setState:1`

**ID:** `SYMBOL-9ba7f019f9e86add` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:365`

```dart
()
```

Ukončí nulový odpočet bez tikání.

**Vstupy, výsledek, účinky a meze:** Nastaví pauseLeftS0 a waitingForPausefalse; případný nový sken spouští až volající mimo callback.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-06a02438e166cc5e"></a>
### `_PenScanSheetState._startPauseCountdown.@setState:2`

**ID:** `SYMBOL-06a02438e166cc5e` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:372`

```dart
()
```

Připraví viditelný odpočet pro čekající pokus.

**Vstupy, výsledek, účinky a meze:** Nastaví left a startWhenDone; při true také scanningtrue,donefalse,errornull. Při pouhém odpočtu po chybě ponechá chybový výsledek.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-9e347adc9af7898d"></a>
### `_PenScanSheetState._startPauseCountdown.@periodic:1`

**ID:** `SYMBOL-9e347adc9af7898d` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:381`

```dart
(t)
```

Každou sekundu obnoví čekání a po nule případně spustí vyžádané čtení.

**Vstupy, výsledek, účinky a meze:** Odpojený panel→cancel/return. Jinak spočítá l,setState; při nule cancel,vymaže waiting a startWhenDone spustí sken. Čas bere z brány, nikoli odečítáním počtu tiků.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-04b5e50dc92bf7d0"></a>
### `_PenScanSheetState._startPauseCountdown.@periodic:1.@setState:1`

**ID:** `SYMBOL-04b5e50dc92bf7d0` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:387`

```dart
()
```

Změní zobrazený počet zbývajících sekund.

**Vstupy, výsledek, účinky a meze:** Přiřadí l do _pauseLeftS; nic nezapisuje do nastavení.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-a711b2548bb3a81a"></a>
### `_PenScanSheetState._startPauseCountdown.@periodic:1.@setState:2`

**ID:** `SYMBOL-a711b2548bb3a81a` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:390`

```dart
()
```

Vypne čekací stav po doběhnutí pauzy.

**Vstupy, výsledek, účinky a meze:** Přiřadí false do _waitingForPause, nový pokus případně zahájí rodičovský ticker.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-99bb0ce482c1ab70"></a>
### `_PenScanSheetState._onScanTimeout`

**ID:** `SYMBOL-99bb0ce482c1ab70` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:396`

```dart
Future<void> _onScanTimeout()
```

Zruší marné čekání na přiložení pera a ukáže možnost ručního opakování.

**Vstupy, výsledek, účinky a meze:** Mounted/done/transferring guard: běžící přenos se neruší. Před await lokalizace, zvýšení generace, await cancelScan(reason:timeout), čekání na inflight nejvýše 3s s ignorovanou chybou. Při stále připojeném a nedokončeném stavu nastaví timeout a odpočet. Timeout tedy není limit délky celého přenosu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-98dabcd67e17a558"></a>
### `_PenScanSheetState._onScanTimeout.@setState:1`

**ID:** `SYMBOL-98dabcd67e17a558` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:409`

```dart
()
```

Ukáže chybu, že se pero v limitu nepřiložilo.

**Vstupy, výsledek, účinky a meze:** scanningfalse,donetrue,error=penReadTimeoutNoPen. Neopakovat pokus automaticky.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-d5a194cab5e2a8bb"></a>
### `_PenScanSheetState._onTransferStarted`

**ID:** `SYMBOL-d5a194cab5e2a8bb` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:417`

```dart
void _onTransferStarted()
```

Označí začátek nativního přenosu a chrání jej před timeoutem čekání.

**Vstupy, výsledek, účinky a meze:** Mounted guard a setState transferringtrue; neznamená úspěšné dokončení NFC.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-0371ca7f388922c6"></a>
### `_PenScanSheetState._onTransferStarted.@setState:1`

**ID:** `SYMBOL-0371ca7f388922c6` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:419`

```dart
()
```

Přepne panel do stavu přenášení.

**Vstupy, výsledek, účinky a meze:** Pouze _transferring=true, zachovává ostatní stav.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-af59cc59a399ebb8"></a>
### `_PenScanSheetState._startScan`

**ID:** `SYMBOL-af59cc59a399ebb8` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:422`

```dart
Future<void> _startScan()
```

Řídí celý přenos, místní import a oddělené následné účinky.

**Vstupy, výsledek, účinky a meze:** Zachytí lokalizaci/messenger/jazyk, zvýší generaci a vymaže starý výsledek. Driver.readDoses má finally PenScanGate.end; po jeho návratu mounted/generation guard. Neznámá množství uloží dříve než větev neznámého pera. Neznámé pero se známými dávkami předá průvodci bez rychlého importu. Známé pero: jméno, korekční token nebo peek jídelního ID, await importPenScanDoses pro aktuální AccountScope.userId, automatické prostřiky a přiřazení korekce. Pak sestaví součet rychlých neprostřikových nových dávek, časy a spotřebu per. Při nových dávkách spustí nečekaný sync, IOB a případně potvrzení jídelního návrhu. Vyřídí náplň/dluh, připomínky a watermark, teprve potom model. Následuje výpis neúplných dávek, úspěch a dotaz ruční/pero. Po vložení pokračuje i při zavření panelu; UI až mounted. Chybový výsledek driveru převede nejprve přes [`textChybyNfcPera`](pero-texty.md#symbol-e7bf6070694e28cf): `NFC_UNAVAILABLE`, `NFC_DISABLED` a `INIT_ERROR` dostanou českou radu, ostatní kódy dosavadní texty (`PEN_ENDED`, `ALREADY_SCANNING`, ztráta tagu, kolečko na nulu, obecná chyba). Výsledek s chybou nic neimportuje ani neukládá neúplné dávky; následuje pauza a ruční Zkusit znovu. Platí pro současný kód repozitáře (`1d4fc0e26`); APK 1.41.0+55 ukazovalo bez NFC obecnou chybu čtení a při vypnutém NFC podle kódu čekalo do 90sekundového limitu. Chyby vnějšího try zobrazí raw e.toString jen pro aktuální generaci. Nemá jednu transakci ani generační ochranu účtu přes celý tok. Jednotlivá selhání nastavení/náplně mohou přijít po spuštění syncu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-d1f8d4d7ab96fe06"></a>
### `_PenScanSheetState._startScan.@setState:1`

**ID:** `SYMBOL-d1f8d4d7ab96fe06` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:430`

```dart
()
```

Vymaže výsledek před začátkem nového pokusu.

**Vstupy, výsledek, účinky a meze:** scanningtrue,donefalse,errornull,transferringfalse; vynuluje prime hint, neúplné dávky a oba sety vracení prostřiků. Již uložená data nemění.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-7c40d512480b43e5"></a>
### `_PenScanSheetState._startScan.@builder:1`

**ID:** `SYMBOL-7c40d512480b43e5` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:500`

```dart
(_)
```

Předá neznámé pero do průvodce s přečtenými dávkami.

**Vstupy, výsledek, účinky a meze:** AddPenWizardPage(initialPenId:scannedSerial,initialDoses:scannedDoses,initialModelRaw:scan.model). V této větvi nevolá import jako výchozí rapid.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-a666ff7af68d6d72"></a>
### `_PenScanSheetState._startScan.@potvrdit:1`

**ID:** `SYMBOL-a666ff7af68d6d72` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:575`

```dart
(sid, units)
```

Potvrdí korekční návrh jen s vybranou skutečnou dávkou.

**Vstupy, výsledek, účinky a meze:** Předá suggestionId a actualDose do BolusCalculatorApiClient.confirmSuggestion. Výběr první nové neprostřikové dávky a token vlastní priraditKorekciPoSkenu; tento callback nepočítá součet skenu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-5034a3cb4ea32706"></a>
### `_PenScanSheetState._startScan.@then:1`

**ID:** `SYMBOL-5034a3cb4ea32706` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:628`

```dart
(_)
```

Ukončí úspěšný výsledek synchronizace nových dávek bez dalšího účinku.

**Vstupy, výsledek, účinky a meze:** Prázdný callback ignoruje návrat; panel na tuto Future nečeká. Její dokončení není souhrnný stav celého importu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-93de7dbcf283c32d"></a>
### `_PenScanSheetState._startScan.@onError:1`

**ID:** `SYMBOL-93de7dbcf283c32d` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:628`

```dart
(e)
```

Zaloguje chybu synchronizace nových dávek po místním importu.

**Vstupy, výsledek, účinky a meze:** debugPrint [PenScan] Background sync error; nevrací dávky do původního stavu a nemění již zapsané množství.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-cac71f7465531a1f"></a>
### `_PenScanSheetState._startScan.@then:2`

**ID:** `SYMBOL-cac71f7465531a1f` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:635`

```dart
(_)
```

Ukončí úspěšný výsledek přepočtu IOB bez dalšího účinku.

**Vstupy, výsledek, účinky a meze:** Prázdný callback ignoruje návrat; panel na tuto Future nečeká. Její dokončení není souhrnný stav celého importu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-56b3dd75b8e1cd11"></a>
### `_PenScanSheetState._startScan.@onError:2`

**ID:** `SYMBOL-56b3dd75b8e1cd11` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:636`

```dart
(e)
```

Zaloguje chybu přepočtu IOB po místním importu.

**Vstupy, výsledek, účinky a meze:** debugPrint [PenScan] IOB recalc error; nevrací dávky do původního stavu a nemění již zapsané množství.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-294748747bf5768a"></a>
### `_PenScanSheetState._startScan.@then:3`

**ID:** `SYMBOL-294748747bf5768a` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:643`

```dart
(_)
```

Ukončí úspěšný výsledek potvrzení jídelního návrhu bez dalšího účinku.

**Vstupy, výsledek, účinky a meze:** Prázdný callback ignoruje návrat; panel na tuto Future nečeká. Její dokončení není souhrnný stav celého importu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-9e635b553a3c26f0"></a>
### `_PenScanSheetState._startScan.@onError:3`

**ID:** `SYMBOL-9e635b553a3c26f0` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:643`

```dart
(e)
```

Zaloguje chybu potvrzení jídelního návrhu po místním importu.

**Vstupy, výsledek, účinky a meze:** debugPrint [PenScan] Override track error; nevrací dávky do původního stavu a nemění již zapsané množství.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-5ff61099824f6689"></a>
### `_PenScanSheetState._startScan.@map:1`

**ID:** `SYMBOL-5ff61099824f6689` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:712`

```dart
(d)
```

Předá známá množství z aktuálního skenu detekci modelu pera.

**Vstupy, výsledek, účinky a meze:** Vrací d.amount pro updatePenModelAfterScan až po odečtu náplně. Nezahrnuje záznamy bez velikosti.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-e83fd69de06b4f97"></a>
### `_PenScanSheetState._startScan.@setState:2`

**ID:** `SYMBOL-e83fd69de06b4f97` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:735`

```dart
()
```

Zobrazí úspěšný import, počty a vyřešitelné neúplné záznamy.

**Vstupy, výsledek, účinky a meze:** scanning/transferringfalse,donetrue,newCount,dupCount,unknownOpen,tooOld,autoPrimes. Prime hint je imported.showPrimeHint pouze bez automatických označení. UI není potvrzení dokončení nečekaného syncu/IOB.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-ad5558bf938790fc"></a>
### `_PenScanSheetState._startScan.@setState:3`

**ID:** `SYMBOL-ad5558bf938790fc` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:761`

```dart
()
```

Označí úspěšně přečtenou paměť bez nových známých událostí.

**Vstupy, výsledek, účinky a meze:** scanning/transferringfalse,donetrue; počty zůstanou vynulované z počátku pokusu. Nevytváří nulovou dávku.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-59e0a96dfbc70a62"></a>
### `_PenScanSheetState._startScan.@setState:4`

**ID:** `SYMBOL-59e0a96dfbc70a62` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:784`

```dart
()
```

Ukáže lokalizovanou chybu výsledku NFC ovladače.

**Vstupy, výsledek, účinky a meze:** scanning/transferringfalse,donetrue a friendlyError. Pořadí volby: PEN_ENDED,ALREADY_SCANNING,tag+lost,dial/dose,jinak obecná chyba; následuje odpočet.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-db541e31d692e44b"></a>
### `_PenScanSheetState._startScan.@setState:5`

**ID:** `SYMBOL-db541e31d692e44b` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:796`

```dart
()
```

Ukáže zachycenou výjimku aktuálního pokusu.

**Vstupy, výsledek, účinky a meze:** scanning/transferringfalse,donetrue,error=e.toString. Vnější catch ji použije jen při mounted a shodné generaci; dílčí již dokončený import nevrací.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-70602dc492ff3057"></a>
### `_PenScanSheetState._fillUnknown`

**ID:** `SYMBOL-70602dc492ff3057` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:807`

```dart
Future<void> _fillUnknown(PenUnknownDose d)
```

Otevře ruční doplnění neúplné dávky a poté obnoví její seznam.

**Vstupy, výsledek, účinky a meze:** Root Navigator.push InsulinEntryPage s původním timestamp a unknownDoseId, potom await reloadUnknown(serial). Tato metoda nedoplňuje odhad množství ani typ sama, chyby nemá vlastní catch.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-7caaaa6e5079aca7"></a>
### `_PenScanSheetState._fillUnknown.@builder:1`

**ID:** `SYMBOL-7caaaa6e5079aca7` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:812`

```dart
(_)
```

Předvyplní čas a identitu neúplné dávky do ručního zápisu.

**Vstupy, výsledek, účinky a meze:** InsulinEntryPage(initialTime:d.timestamp,unknownDoseId:d.id). Množství uživatel teprve uvede.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-beb6e753f00c9ab8"></a>
### `_PenScanSheetState._dismissUnknown`

**ID:** `SYMBOL-beb6e753f00c9ab8` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:821`

```dart
Future<void> _dismissUnknown(PenUnknownDose d)
```

Označí neúplnou událost jako odmítnutou a obnoví výpis.

**Vstupy, výsledek, účinky a meze:** Await markDismissed(id),potom reloadUnknown(serial). Nevytváří 0 U a nemaže dávku známé velikosti.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-4e671a4574963313"></a>
### `_PenScanSheetState._reloadUnknown`

**ID:** `SYMBOL-4e671a4574963313` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:826`

```dart
Future<void> _reloadUnknown(String serial)
```

Načte otevřené neúplné záznamy jednoho pera.

**Vstupy, výsledek, účinky a meze:** Await store.open(penSerial), pouze při mounted setState. Nemá vlastní chybový fallback ani kontrolu generace účtu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-98945dcef5d766a2"></a>
### `_PenScanSheetState._reloadUnknown.@setState:1`

**ID:** `SYMBOL-98945dcef5d766a2` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:828`

```dart
()
```

Nahradí viditelný seznam neúplných dávek.

**Vstupy, výsledek, účinky a meze:** Pouze _unknownOpen=list; nemaže ostatní pera z úložiště.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-2fe6c43c07dfd1d5"></a>
### `_PenScanSheetState._undoAutoPrime`

**ID:** `SYMBOL-2fe6c43c07dfd1d5` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:831`

```dart
Future<void> _undoAutoPrime(AutoPrimeMarked mark)
```

Řídí stav jedné žádosti o vrácení automatického prostřiku.

**Vstupy, výsledek, účinky a meze:** Přidá localId do undoing, vymaže předchozí chybu, await undoAutoPrimeAndResync s catch. Při mounted odstraní busy marker, true přidá do undone, false ukáže chybu. Pokud panel zanikne, uložený návrat zůstává.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-10d577c7010dd334"></a>
### `_PenScanSheetState._undoAutoPrime.@setState:1`

**ID:** `SYMBOL-10d577c7010dd334` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:833`

```dart
()
```

Zakáže tlačítko konkrétního právě vraceného záznamu.

**Vstupy, výsledek, účinky a meze:** Přidá mark.localId do _autoPrimeUndoing a vymaže souhrnný příznak selhání. Jiná tlačítka mají vlastní ID.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-ec2fa1f5aba7c3af"></a>
### `_PenScanSheetState._undoAutoPrime.@setState:2`

**ID:** `SYMBOL-ec2fa1f5aba7c3af` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:844`

```dart
()
```

Zobrazí úspěch nebo chybu návratu prostřiku.

**Vstupy, výsledek, účinky a meze:** Vždy odebere busy ID; podle ok přidá undone nebo nastaví undoFailed. Nečeká zde na dokončení následného syncu/IOB.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-e054f5bcfe34abcc"></a>
### `_PenScanSheetState._resolveHeaderFromScan`

**ID:** `SYMBOL-e054f5bcfe34abcc` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:854`

```dart
Future<void> _resolveHeaderFromScan(String? serial)
```

Dohledá jméno skutečně rozpoznaného pera.

**Vstupy, výsledek, účinky a meze:** Null/prázdný serial return. Načte configs,where exactID; při nenull shodě a mounted převezme první jméno a případně zapne Echo warning. Error jen log. Výchozí widget.penId tím nenahrazuje, pouze _resolvedPenName.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-0c92abf9e0c560d2"></a>
### `_PenScanSheetState._resolveHeaderFromScan.@where:1`

**ID:** `SYMBOL-0c92abf9e0c560d2` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:861`

```dart
(c)
```

Vybere konfigurace odpovídající načtenému sériovému číslu.

**Vstupy, výsledek, účinky a meze:** Přesné c.penId==serial; bez změny původního pořadí.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-56e399b5108f3f1a"></a>
### `_PenScanSheetState._resolveHeaderFromScan.@setState:1`

**ID:** `SYMBOL-56e399b5108f3f1a` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:863`

```dart
()
```

Převezme nalezené jméno a případné Echo vysvětlení.

**Vstupy, výsledek, účinky a meze:** _resolvedPenName=match.first.name, isEchoPlus může nastavit warningtrue; předchozí true se zde nevypíná.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-ae20eab4fba9efcc"></a>
### `_PenScanSheetState._echoWarning`

**ID:** `SYMBOL-ae20eab4fba9efcc` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:879`

```dart
Widget _echoWarning()
```

Vykreslí vysvětlení postupu čtení Echo Plus.

**Vstupy, výsledek, účinky a meze:** Žlutý blok pen_echo_plus_warning s lokalizovaným textem; nepřepíná driver ani pravidla dávky.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-cc1ef00424c25d86"></a>
### `_PenScanSheetState._unknownBlock`

**ID:** `SYMBOL-cc1ef00424c25d86` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:894`

```dart
Widget _unknownBlock(AppLocalizations l10n)
```

Ukáže otevřené neúplné záznamy a akce Doplnit/Odmítnout.

**Vstupy, výsledek, účinky a meze:** Titulek počítá všechny _unknownOpen, ale jednotlivě vykreslí nejvýše prvních šest. Čas přes _hhmm, dvě tlačítka s identitou záznamu. Neobsahuje stránkování pro další otevřené události.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-pen-scan-unknown-fill"></a>
<a id="symbol-0d791f83d197b2aa"></a>
### `_PenScanSheetState._unknownBlock.@onPressed:1`

**ID:** `SYMBOL-0d791f83d197b2aa` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:933`

```dart
()
```

Otevře doplnění konkrétní dávky neznámé velikosti.

**Vstupy, výsledek, účinky a meze:** UI-PEN-SCAN-UNKNOWN-FILL: _fillUnknown(d), návrat Future zde není awaitovaný.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-pen-scan-unknown-dismiss"></a>
<a id="symbol-a8b7a64de1dc798f"></a>
### `_PenScanSheetState._unknownBlock.@onPressed:2`

**ID:** `SYMBOL-a8b7a64de1dc798f` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:938`

```dart
()
```

Odmítne konkrétní neúplný záznam.

**Vstupy, výsledek, účinky a meze:** UI-PEN-SCAN-UNKNOWN-DISMISS: _dismissUnknown(d), callback nemá busy/error obsluhu a nečeká na Future.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-c590b6bf41cab293"></a>
### `_PenScanSheetState.build`

**ID:** `SYMBOL-c590b6bf41cab293` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:947`

```dart
Widget build(BuildContext context)
```

Sestaví čekání, přenos, úspěch, neúplné dávky a poruchu čtení.

**Vstupy, výsledek, účinky a meze:** Posuvný obsah, jméno _resolvedPenName nebo widget.penName, ale identifikátor stále z widget.penId. Ruční ID `manual-…` ukáže přes [`zobrazitelneIdPera`](pero-texty.md#symbol-0976405aafa86839) jako „přidáno ručně (bez NFC)“; jde jen o zobrazení v současném kódu repozitáře. Při čekání rozliší pause/transferring/hold. Úspěch upřednostní newDoses>0, potom otevřená neznámá množství, jinak nic nového; zobrazí dupCount a tooOld. AutoPrime list má samostatné Vrátit, busy/undone/chybu. Chyba dává ruční Zkusit znovu deaktivované během pauzy. Spodní Zavřít/Zrušit pouze pop. Žádná společná informace, zda již dokončil serverový sync. Ikona úspěchu (check_circle) má od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) ve světlém režimu barvu `context.gb.good` a v tmavém dál `SemanticColors.penSkenHotovo` (podle komentáře v kódu kvůli malému kontrastu světlé zelené na světlé ploše); APK 1.46.2+62 (nainstalované 17. 11. 2026) ji má v obou režimech v barvě `SemanticColors.penSkenHotovo`.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-pen-scan-prime-undo"></a>
<a id="symbol-ed56feb2af9caee2"></a>
### `_PenScanSheetState.build.@callback:1`

**ID:** `SYMBOL-ed56feb2af9caee2` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1094`

```dart
()
```

Vrátí právě zvolené automatické označení.

**Vstupy, výsledek, účinky a meze:** UI-PEN-SCAN-PRIME-UNDO: _undoAutoPrime(m); tlačítko je null pouze pro ID ve _autoPrimeUndoing, po úspěchu se skryje.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-pen-scan-close"></a>
<a id="symbol-f97e7ea556d5d46e"></a>
### `_PenScanSheetState.build.@onPressed:1`

**ID:** `SYMBOL-f97e7ea556d5d46e` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1148`

```dart
()
```

Zavře skenovací panel.

**Vstupy, výsledek, účinky a meze:** UI-PEN-SCAN-CLOSE: Navigator.pop(context), text Zavřít po done jinak Zrušit. Dispose požádá o cancel; již vložené dávky nebo spuštěné následné úlohy nevrací zpět.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-d27db2371347d430"></a>
### `_PenScanSheetState._nactiKorekceToken`

**ID:** `SYMBOL-d27db2371347d430` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1160`

```dart
static Future<KorekceToken?> _nactiKorekceToken()
```

Načte platný korekční token, pokud je v místních preferencích.

**Vstupy, výsledek, účinky a meze:** Await prefs, KorekceToken.nacti; jakákoli chyba vrací null. Tím se může povolit samostatný peek jídelního návrhu; zde není viditelná diagnostika chyby.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-d90dfc52a703c6ac"></a>
### `_PenScanSheetState._korekceHlaska`

**ID:** `SYMBOL-d90dfc52a703c6ac` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1169`

```dart
static String? _korekceHlaska(
    AppLocalizations l10n,
    KorekcePrirazeni? p,
    String languageCode,
  )
```

Zvolí hlášku po pokusu o přiřazení korekce.

**Vstupy, výsledek, účinky a meze:** Null výsledek→null; prirazeno vyžaduje davka a formátuje její amount a čas, oknoProslo vyžaduje token a čas původního tuknuti, cekame→null. Neříká, že byla podaná suma skenu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-5bdc8c8e68c18cd6"></a>
### `_PenScanSheetState._peekPendingSuggestionId`

**ID:** `SYMBOL-5bdc8c8e68c18cd6` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1193`

```dart
static Future<int?> _peekPendingSuggestionId()
```

Přečte ID jídelního návrhu bez jeho spotřebování.

**Vstupy, výsledek, účinky a meze:** Prefs pending_bolus_suggestion_id a timestamp default 0. Chybí ID nebo age>30min→null, jinak ID; rovnost 30min povolená, budoucí ts také projde. Chyby→null. Samo neodstraňuje prošlé klíče a neověřuje platnost návrhu na serveru.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-8b2c9153fa626385"></a>
### `_PenScanSheetState._confirmPendingSuggestion`

**ID:** `SYMBOL-8b2c9153fa626385` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1211`

```dart
static Future<void> _confirmPendingSuggestion(double actualDose)
```

Pokusí se potvrdit jídelní návrh celkovým novým rychlým množstvím.

**Vstupy, výsledek, účinky a meze:** actualDose<=0 return. Načte prefsID/ts; chybíID return, age>30min odstraní oba klíče bez HTTP. Jinak await API confirmSuggestion a až poté odstraní klíče. Výjimky loguje; návrat bool remove neověřuje, kroky nejsou atomické. Při API chybě token obvykle zůstává. Používá se jen bez korekčního tokenu. Nevybírá jedinou dávku pro actualDose, to je součet z orchestrace.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).
