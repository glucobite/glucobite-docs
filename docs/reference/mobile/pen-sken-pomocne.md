# Reference brány čtení a návratu prostřiku

[Celá obsluha skenu](pen-sken.md) · [Průchod](../../technika/nfc-sken-a-import.md) · [Návod](../../uzivatel/inzulin-a-pera.md)

Tato část obsahuje 21 z celkových 112 definic obsluhy skenu. Dalších třináct definic dvojího zápisu má vlastní dříve dokončenou referenci. Původní vybraná logika byla vykonána v sadě 62 kontrol s RAM okolím; Flutter panel, NFC, SQL a skutečná síť zůstávají mimo tuto exekuci.

## Modul `mobile/lib/presentation/utils/pen_scan_helper.dart`

<a id="symbol-4c636791f7777cfd"></a>
### `PenScanGate`

**ID:** `SYMBOL-4c636791f7777cfd` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:161`

```dart
class PenScanGate
```

Sdílí procesovou ochranu NFC čtení a čas posledního skončení.

**Vstupy, výsledek, účinky a meze:** Statický _inProgress a _lastEndedAt, přepisovatelné hodiny now pro testy. Brání dvěma čtením, vyžaduje pět sekund od end. Nemá mutex mezi procesy ani zámek následného importu do DB; end se volá po driver.readDoses, před importem. Reset je testovací, nikoli uživatelská oprava.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-c06cd008f8a4d511"></a>
### `PenScanGate.inProgress`

**ID:** `SYMBOL-c06cd008f8a4d511` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:171`

```dart
static bool get inProgress
```

Vrátí, zda někdo právě drží bránu čtení.

**Vstupy, výsledek, účinky a meze:** Getter čte bool bez účinků; neurčuje, zda jsou již dokončené sync, IOB nebo náplň.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-ab083ed68c808764"></a>
### `PenScanGate.remainingPause`

**ID:** `SYMBOL-ab083ed68c808764` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:173`

```dart
static Duration remainingPause()
```

Spočítá zbytek pětisekundové pauzy.

**Vstupy, výsledek, účinky a meze:** Bez lastEnded vrátí Duration.zero; jinak 5 s minus now−lastEnded, záporný výsledek ořízne na nulu. Při posunu hodin zpět může vrátit více než pět sekund. Sám neověřuje _inProgress.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-c1b7078ec0ff5802"></a>
### `PenScanGate.tryBegin`

**ID:** `SYMBOL-c1b7078ec0ff5802` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:181`

```dart
static bool tryBegin()
```

Pokusí se zabrat možnost jediného čtení.

**Vstupy, výsledek, účinky a meze:** Pokud _inProgress nebo remainingPause>0, false bez změny; jinak nastaví true a vrátí true. Rovnost pěti sekund je přípustná. Metoda je synchronní v jednom izolátu.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-4399a6223036bf46"></a>
### `PenScanGate.end`

**ID:** `SYMBOL-4399a6223036bf46` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:188`

```dart
static void end()
```

Uvolní bránu a začne počítat pauzu.

**Vstupy, výsledek, účinky a meze:** Nastaví false a _lastEndedAt=now i při opakovaném zavolání bez předchozího begin; tím se pauza prodlouží. Produkční volající jej mají ve finally po NFC.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-a2b71eead5c4c4c0"></a>
### `PenScanGate.reset`

**ID:** `SYMBOL-a2b71eead5c4c4c0` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:194`

```dart
static void reset()
```

Vymaže procesový stav brány a obnoví skutečné hodiny.

**Vstupy, výsledek, účinky a meze:** Testovací helper nastaví false/null a now=DateTime.now. Žádné mazání pacientských dávek, preference ani nativní relace.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-fe85eeb2538e28c2"></a>
### `penScanHaptic`

**ID:** `SYMBOL-fe85eeb2538e28c2` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:202`

```dart
Future<void> penScanHaptic({required bool success})
```

Pokusí se odlišit úspěch a chybu krátkou haptickou odezvou.

**Vstupy, výsledek, účinky a meze:** Success volá mediumImpact, jinak vibrate; vše v try/catch bez propagace chyby. Volající většinou nečeká; vibrace není důkaz kompletního importu ani serverového přijetí.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-429ebbb79092a78a"></a>
### `updatePenModelAfterScan`

**ID:** `SYMBOL-429ebbb79092a78a` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:214`

```dart
Future<String?> updatePenModelAfterScan({
  required UserSettingsService settings,
  required String? serial,
  required String? rawModel,
  required Iterable<double> units,
})
```

Aktualizuje model a původní název modelu u rozpoznaného pera.

**Vstupy, výsledek, účinky a meze:** Null/prázdný serial ihned null. Detekci rawModel a množství deleguje driveru, načte čerstvé konfigurace, vybere přesné penId. Echo Plus přepíše dosavadní model, jiný detekovaný model pouze chybějící. Prázdné raw ponechá staré; při nezměněných hodnotách nic nezapisuje. Nahrazuje jen jednu položku kopie seznamu a zachová pořadí. Chyby log a null; výsledek bool perzistence závisí na službě. Volá se až po odečtu náplně.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-55332d7974f8ee7f"></a>
### `updatePenModelAfterScan.@indexWhere:1`

**ID:** `SYMBOL-55332d7974f8ee7f` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:229`

```dart
(c)
```

Vyhledá konfigurované pero přesným sériovým číslem.

**Vstupy, výsledek, účinky a meze:** c.penId==serial, bez trim nebo normalizace velikosti písmen. Při více shodách indexWhere vybere první.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-4d2e868da187671d"></a>
### `formatAutoPrimeUnits`

**ID:** `SYMBOL-4d2e868da187671d` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1246`

```dart
String formatAutoPrimeUnits(double units, String languageCode)
```

Vytiskne množství pro vysvětlení prostřiku.

**Vstupy, výsledek, účinky a meze:** Celočíselné množství bez desetinného místa, jiné na jedno; pouze languageCode přesně en ponechá tečku, ostatním nahradí čárkou. Žádná validace konečnosti, změna dávky ani zaokrouhlení výpočtu IOB.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-dd8a679a11dd70e3"></a>
### `_hhmm`

**ID:** `SYMBOL-dd8a679a11dd70e3` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1254`

```dart
String _hhmm(DateTime t)
```

Vytiskne čas záznamu v místním pásmu telefonu.

**Vstupy, výsledek, účinky a meze:** Vždy toLocal, HH:MM s nulami. Vynechává den i sekundy; používá hlášky prostřiku a neznámého množství.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-5ea1be951219c14f"></a>
### `autoPrimeMarkedText`

**ID:** `SYMBOL-5ea1be951219c14f` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1260`

```dart
String autoPrimeMarkedText(
  AppLocalizations l10n,
  AutoPrimeMarked mark,
  String languageCode,
)
```

Složí hlášku jednoho automaticky označeného prostřiku.

**Vstupy, výsledek, účinky a meze:** Deleguje lokalizaci s formatAutoPrimeUnits(amount,languageCode) a _hhmm(timestamp). Nečte současné isPrime z DB; je to snímek provedeného označení.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-01e242473352b32b"></a>
### `undoAutoPrimeAndResync`

**ID:** `SYMBOL-01e242473352b32b` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1271`

```dart
Future<bool> undoAutoPrimeAndResync(AutoPrimeMarked mark)
```

Vrátí automatické označení a při místním úspěchu spustí sync a IOB.

**Vstupy, výsledek, účinky a meze:** Await undoAutoPrime s registrovaným DAO/settings. Jen true spustí dvě unawaited úlohy s logy chyby: sync a IOBTimelineService.triggerRecalculation pro timestamp. Vrací místní ok, nikoli stav dokončení sítě. GetIt nebo undo může vyhodit před návratem; volající UI je zachytává.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-2a7901b65cdb18eb"></a>
### `undoAutoPrimeAndResync.@then:1`

**ID:** `SYMBOL-2a7901b65cdb18eb` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1283`

```dart
(_)
```

Ukončí úspěšnou Future syncu po vrácení prostřiku.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo bez potvrzovací hlášky; nevytváří transakci s předchozí změnou isPrime.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-2850e88a03675b95"></a>
### `undoAutoPrimeAndResync.@onError:1`

**ID:** `SYMBOL-2850e88a03675b95` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1284`

```dart
(e)
```

Zaloguje selhání syncu po již provedeném místním návratu.

**Vstupy, výsledek, účinky a meze:** debugPrint s označením PenScan; neobnovuje automatický prostřik ani nevrací true na false zpětně.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-e5641c8d5bf27e8a"></a>
### `undoAutoPrimeAndResync.@then:2`

**ID:** `SYMBOL-e5641c8d5bf27e8a` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1290`

```dart
(_)
```

Ukončí úspěšnou Future přepočtu IOB po vrácení prostřiku.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo bez potvrzovací hlášky; nevytváří transakci s předchozí změnou isPrime.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-22f619dd82accaca"></a>
### `undoAutoPrimeAndResync.@onError:2`

**ID:** `SYMBOL-22f619dd82accaca` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1291`

```dart
(e)
```

Zaloguje selhání přepočtu IOB po již provedeném místním návratu.

**Vstupy, výsledek, účinky a meze:** debugPrint s označením PenScan; neobnovuje automatický prostřik ani nevrací true na false zpětně.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-4a12dbe49d689d1b"></a>
### `showAutoPrimeSnackBar`

**ID:** `SYMBOL-4a12dbe49d689d1b` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1298`

```dart
void showAutoPrimeSnackBar({
  required ScaffoldMessengerState messenger,
  required AppLocalizations l10n,
  required List<AutoPrimeMarked> marks,
  required String languageCode,
})
```

Umožní zobrazit označení prostřiků i po zavření skenovacího panelu.

**Vstupy, výsledek, účinky a meze:** Prázdné marks→nic. Jediný záznam má částku a čas, více počet; SnackBar trvá 10s a akce Vrátit prochází všechny předané marks. Neověřuje jejich dnešní isPrime a neaktualizuje text podle výsledku jednotlivých návratů.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="ui-pen-scan-prime-undo-all"></a>
<a id="symbol-d3b49c3889385332"></a>
### `showAutoPrimeSnackBar.@onPressed:1`

**ID:** `SYMBOL-d3b49c3889385332` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1315`

```dart
()
```

Požádá o vrácení všech označení předaných snackbarové akci.

**Vstupy, výsledek, účinky a meze:** UI-PEN-SCAN-PRIME-UNDO-ALL: pro každý mark spustí unawaited undoAutoPrimeAndResync s vlastními then/onError. Žádná společná transakce či souhrnná hláška, jedna chyba nezastaví ostatní zahájené Future.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-d17d61a9f5a6b877"></a>
### `showAutoPrimeSnackBar.@onPressed:1.@then:1`

**ID:** `SYMBOL-d17d61a9f5a6b877` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1319`

```dart
(_)
```

Ignoruje úspěšné dokončení jednotlivého návratu ze snackbarové akce.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo ignoruje i bool false; nevypíše pro daný záznam chybu, pokud Future pouze vrátila false.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).

<a id="symbol-0ac10ab5dcd5e9f1"></a>
### `showAutoPrimeSnackBar.@onPressed:1.@onError:1`

**ID:** `SYMBOL-0ac10ab5dcd5e9f1` · **Umístění:** `mobile/lib/presentation/utils/pen_scan_helper.dart:1320`

```dart
(e)
```

Zaloguje výjimku jednotlivého návratu ze snackbarové akce.

**Vstupy, výsledek, účinky a meze:** debugPrint [PenScan] Vrátit; uživateli v tomto callbacku vlastní chybový text nevytváří.

**Souvislosti:** [Životní cyklus, pořadí a chyby](../../technika/nfc-sken-a-import.md), [přesná deduplikace](../../medicina/import-pameti-pera.md), [uživatelský postup](../../uzivatel/inzulin-a-pera.md).
