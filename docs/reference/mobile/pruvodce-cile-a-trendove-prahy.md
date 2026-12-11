# Průvodce: cílové rozmezí a trendové prahy

[Reference](../README.md) · [Technický tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [První spuštění](../../uzivatel/prvni-spusteni.md#cile-prahy-pruvodce) · [Sdílený cubit](pruvodce-sdileny-cubit.md)

Tato reference popisuje všech 25 vlastních jednotek dvou úplných kroků V2 průvodce: `TargetRangeStep` a `ThresholdsStep`. Cíl, trendový práh hodnoty a rychlost změny jsou odlišné pojmy. Cíle ve stavu používají zobrazovací jednotku; trendové prahy ve stavu zůstávají mmol/L. Ukládání obou používá kanonické mmol/L.

Každá karta má konkrétní příklad **NOT_EXECUTED**: očekávání bylo odvozeno z textu zdroje, nebyl spuštěn widget, aplikace, alarm, telefon ani úložiště. Číselné meze a výchozí hodnoty popisují program; nejsou osobním léčebným doporučením nebo dokladem klinické správnosti. Sdílené služby a navigace tvoří pouze vymezený kontext již přijatých referencí.

## Rozcestník

- [`TargetRangeStep`](#symbol-b690f024f6bff106)
- [`TargetRangeStep.new`](#symbol-88d1c5e65631b42d)
- [`TargetRangeStep.id`](#symbol-5ede9660659916e0)
- [`TargetRangeStep.title`](#symbol-d1b7634fce40f583)
- [`TargetRangeStep.build`](#symbol-cbf38b0ddc4b34f3)
- [`TargetRangeStep.build.@buildWhen:1`](#symbol-cf3cb5c040bb4239)
- [`TargetRangeStep.build.@builder:1`](#symbol-abf73ae788e208c9)
- [`TargetRangeStep.build.@builder:1.fmt`](#symbol-c0823939cd305ffa)
- [`TargetRangeStep.build.@builder:1.@onSelectionChanged:1`](#symbol-a937adc403899d6f)
- [`TargetRangeStep.build.@builder:1.@onChanged:1`](#symbol-25e0ee6e1ad0f34d)
- [`TargetRangeStep.build.@builder:1.@onChanged:2`](#symbol-6b382454aba48deb)
- [`TargetRangeStep.build.@builder:1.@onPressed:1`](#symbol-4731e347f84c6461)
- [`ThresholdsStep`](#symbol-2e21362253e7a9db)
- [`ThresholdsStep.new`](#symbol-7adabe1772e460b7)
- [`ThresholdsStep.id`](#symbol-e87b86e64166118c)
- [`ThresholdsStep.optional`](#symbol-a858ccbf1461df25)
- [`ThresholdsStep.title`](#symbol-f561d389e86e0c8d)
- [`ThresholdsStep.build`](#symbol-00c71d04193b0f68)
- [`ThresholdsStep.build.@buildWhen:1`](#symbol-e725d868448cdf9e)
- [`ThresholdsStep.build.@builder:1`](#symbol-f73e1c8b15fafd00)
- [`ThresholdsStep.build.@builder:1.toDisplay`](#symbol-14b566f55f7ca732)
- [`ThresholdsStep.build.@builder:1.toCanonical`](#symbol-e71070a882b35154)
- [`ThresholdsStep.build.@builder:1.fmt`](#symbol-73976e53360c913f)
- [`ThresholdsStep.build.@builder:1.@onChanged:1`](#symbol-e24fcafc94c92483)
- [`ThresholdsStep.build.@builder:1.@onChanged:2`](#symbol-be1f3b72b7f5e99c)

<a id="symbol-b690f024f6bff106"></a>
## `TargetRangeStep`

**ID:** `SYMBOL-b690f024f6bff106` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:17–141`.

```dart
class TargetRangeStep extends WizardStep {
```

**Účel:** Popisuje krok cílového rozmezí a jednotky glykémie.

**Vstupy a typy:** Bez vlastních mutable polí; dědí WizardStep.

**Výstup:** TargetRangeStep s id target_range a vlastním UI.

**Postup a větve:** Kompozit vlastní konstruktor, id, title, build, filtr, builder, fmt a čtyři UI reakce. Dědí optional=false a showFor=true. V registru je za Nerušit a před prvním volitelným krokem Trendové prahy.

**Vedlejší účinky:** Instance sama nic neukládá; její UI reakce delegují cubitu.

**Chyby a meze:** Povinná pozice není důkaz klinické správnosti cíle. Nemá vlastní validační bránu ani kontrolu účtu.

**Volající a návaznosti:** buildWizardV2Steps; /wizard volí V2 přes AppConfig.wizardV2Enabled.

**Čas a souběh:** Bez vlastního timeru, odběru nebo async životního cyklu.

**Konkrétní příklad — NOT_EXECUTED:** Sestaví se registr s TargetRangeStep a ThresholdsStep.

**Očekávaný výsledek podle zdroje:** Cílový krok má id target_range a optional=false; trendový optional=true. Samotná instance cíle nepřepíše.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-88d1c5e65631b42d"></a>
## `TargetRangeStep.new`

**ID:** `SYMBOL-88d1c5e65631b42d` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:18–18`.

```dart
const TargetRangeStep();
```

**Účel:** Vytvoří konstantní popis cílového kroku.

**Vstupy a typy:** Bez argumentů.

**Výstup:** TargetRangeStep.

**Postup a větve:** Prázdný const konstruktor bez vlastních polí.

**Vedlejší účinky:** Bez I/O, načtení profilu či zápisu defaultů.

**Chyby a meze:** Provider a lokalizaci potřebuje až build; vznik objektu není načtením hodnot.

**Volající a návaznosti:** Konstantní instance v buildWizardV2Steps.

**Čas a souběh:** Nedrží mutable stav mezi průchody.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se const TargetRangeStep().

**Očekávaný výsledek podle zdroje:** Vznikne popis kroku, ne zápis cílových defaultů.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-5ede9660659916e0"></a>
## `TargetRangeStep.id`

**ID:** `SYMBOL-5ede9660659916e0` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:21–21`.

```dart
String get id => 'target_range';
```

**Účel:** Vrátí stabilní označení cílového kroku.

**Vstupy a typy:** Bez argumentů.

**Výstup:** String target_range.

**Postup a větve:** Konstantní getter, nezávislý na pořadí a jednotce.

**Vedlejší účinky:** Bez I/O a mutace.

**Chyby a meze:** Nekontroluje vyplnění nebo platnost cíle.

**Volající a návaznosti:** Navigace a registr průvodce.

**Čas a souběh:** Časově neměnný.

**Konkrétní příklad — NOT_EXECUTED:** Jednotka se změní na mg/dL.

**Očekávaný výsledek podle zdroje:** ID zůstane target_range.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-d1b7634fce40f583"></a>
## `TargetRangeStep.title`

**ID:** `SYMBOL-d1b7634fce40f583` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:24–25`.

```dart
String title(BuildContext context) =>
      AppLocalizations.of(context)!.wizardV2TargetTitle;
```

**Účel:** Dodá lokalizovaný název cílového kroku.

**Vstupy a typy:** BuildContext s AppLocalizations.

**Výstup:** String wizardV2TargetTitle; česky Cílové rozmezí glykémie.

**Postup a větve:** Čte lokalizační getter přes AppLocalizations.of(context)!.

**Vedlejší účinky:** Pouze čtení contextu.

**Chyby a meze:** Non-null assertion nemá místní fallback při chybějící lokalizaci.

**Volající a návaznosti:** Shell průvodce.

**Čas a souběh:** Podle aktuálního contextu.

**Konkrétní příklad — NOT_EXECUTED:** Český lokalizovaný context.

**Očekávaný výsledek podle zdroje:** Vrátí Cílové rozmezí glykémie bez zápisu hodnot.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-cbf38b0ddc4b34f3"></a>
## `TargetRangeStep.build`

**ID:** `SYMBOL-cbf38b0ddc4b34f3` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:28–140`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vrátí reaktivní tělo cílového kroku.

**Vstupy a typy:** BuildContext s WizardCubit providerem, tématem a lokalizací.

**Výstup:** Widget `BlocBuilder<WizardCubit, WizardState>`.

**Postup a větve:** Předá selektivní buildWhen a builder pro jednotku, dva posuvníky, obnovu a vysvětlení alarmové návaznosti.

**Vedlejší účinky:** Vytvoří UI callbacky, při build nevolá setters.

**Chyby a meze:** Nemá vlastní busy indikaci, await/catch nebo rollback zápisů; provider a lokalizace jsou předpoklady.

**Volající a návaznosti:** Flutter přes WizardStep.build.

**Čas a souběh:** Filtr se týká daných emisí stavu, nikoli všech jiných Flutter rebuildů.

**Konkrétní příklad — NOT_EXECUTED:** Stav má mmol/L a cíle 3.9/10.0.

**Očekávaný výsledek podle zdroje:** Sestaví dva posuvníky a obnovovací tlačítko, neprovede změnu nastavení.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-cf3cb5c040bb4239"></a>
## `TargetRangeStep.build.@buildWhen:1`

**ID:** `SYMBOL-cf3cb5c040bb4239` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:30–33`.

```dart
buildWhen: (prev, curr) =>
          prev.glucoseUnit != curr.glucoseUnit ||
          prev.glucoseTargetLow != curr.glucoseTargetLow ||
          prev.glucoseTargetHigh != curr.glucoseTargetHigh,
```

**Cílový typový kontrakt callbacku:**

```text
bool Function(WizardState previous, WizardState current)
```

**Účel:** Filtruje přestavbu při emisi cílových dat.

**Vstupy a typy:** Předchozí a současný WizardState.

**Výstup:** bool.

**Postup a větve:** Vrací OR rozdílu glucoseUnit, glucoseTargetLow a glucoseTargetHigh; ostatní pole neporovnává.

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** False omezuje tento state-driven rebuild, nikoli přestavbu z jiného důvodu.

**Volající a návaznosti:** buildWhen cílového BlocBuilder.

**Čas a souběh:** Synchronní bez debounce.

**Konkrétní příklad — NOT_EXECUTED:** Změní se pouze alertRisingThreshold.

**Očekávaný výsledek podle zdroje:** Vrátí false; při změně horního cíle vrátí true.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-abf73ae788e208c9"></a>
## `TargetRangeStep.build.@builder:1`

**ID:** `SYMBOL-abf73ae788e208c9` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:34–138`.

```dart
builder: (context, state) {
```

**Cílový typový kontrakt callbacku:**

```text
Widget Function(BuildContext context, WizardState state)
```

**Účel:** Sestaví jednotku, popisky a cílové posuvníky.

**Vstupy a typy:** Context a WizardState; cubit získá z provideru.

**Výstup:** Column s `SegmentedButton<String>`, dvěma slidery, obnovou a vysvětleními.

**Postup a větve:** Přesná jednotka mg/dL volí rozsahy 36–90 a 108–270 a celé kroky; jinak 2–5 a 6–15 s desetinami. Clamp mění pouze slider.value. Popisek i text čtou původní stav. selected obsahuje přímo state.glucoseUnit.

**Vedlejší účinky:** Při build žádný zápis; připravuje callbacky.

**Chyby a meze:** Nevaliduje finite, pořadí cílů ani neznámý unit string. Rozsahy jsou programové UI meze, ne osobní doporučení.

**Volající a návaznosti:** BlocBuilder v TargetRangeStep.build.

**Čas a souběh:** Snapshot při přestavbě, bez fronty změn nebo účtové epochy.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický stav mmol/L má dolní cíl 1.0.

**Očekávaný výsledek podle zdroje:** Thumb je na minimu 2.0, text stále formátuje 1.0; build nepřepíše stav.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-c0823939cd305ffa"></a>
## `TargetRangeStep.build.@builder:1.fmt`

**ID:** `SYMBOL-c0823939cd305ffa` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:47–48`.

```dart
String fmt(double x) =>
            '${mmolUi(context, x, mista: decimals)} ${state.glucoseUnit}';
```

**Účel:** Formátuje cílovou hodnotu s jednotkou.

**Vstupy a typy:** double x již v zobrazovací jednotce; context, unit a decimals 0 při mg/dL, jinak 1.

**Výstup:** String.

**Postup a větve:** Zavolá mmolUi(context,x,mista:decimals) a připojí mezeru a původní unit string. Sám nepřevádí jednotku.

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Neověřuje rozsah; výstup není canonical hodnota pro storage.

**Volající a návaznosti:** Vedlejší texty a label obou cílových sliderů.

**Čas a souběh:** Synchronní locale-aware formát.

**Konkrétní příklad — NOT_EXECUTED:** Český context, mmol/L, x=3.9.

**Očekávaný výsledek podle zdroje:** Vrátí 3,9 mmol/L; při mg/dL ukáže x=70 bez desetinného místa.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-a937adc403899d6f"></a>
## `TargetRangeStep.build.@builder:1.@onSelectionChanged:1`

**ID:** `SYMBOL-a937adc403899d6f` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:70–72`.

```dart
onSelectionChanged: (sel) {
                cubit.setGlucoseUnit(sel.first);
              },
```

**Cílový typový kontrakt callbacku:**

```text
ValueChanged<Set<String>> = void Function(Set<String> selection); delegated setter returns Future<void>, UI does not await
```

**Účel:** Předá vybranou jednotku cubitu.

**Vstupy a typy:** `Set<String>` sel a zachycený cubit.

**Výstup:** Cílový `ValueChanged<Set<String>>` = `void Function(Set<String>)`; delegovaná `Future<void>` není čekána.

**Postup a větve:** Vezme sel.first a zavolá setGlucoseUnit. Cubit při shodné jednotce jen zapíše unit. Při změně odvodí canonical cíle, emituje zobrazovací stav a postupně zapíše unit, low, high.

**Vedlejší účinky:** Deleguje RAM a secure-storage změnu; trendové canonical prahy nepřevádí.

**Chyby a meze:** Bez empty-set guard, catch, await nebo rollback. Prázdná množina nemá first; více hodnot nevaliduje.

**Volající a návaznosti:** `SegmentedButton<String>`.onSelectionChanged.

**Čas a souběh:** Rychlé volby UI neserializuje; RAM emise předchází dokončení zápisů.

**Konkrétní příklad — NOT_EXECUTED:** Vybere se singleton {mg/dL} při canonical cílech 3.9/10.0.

**Očekávaný výsledek podle zdroje:** Cubit ukáže 70/180 a uloží canonical cíle. Callback sám úspěch zápisu nepotvrdí; prázdná sel nemá bezpečný fallback.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-25e0ee6e1ad0f34d"></a>
## `TargetRangeStep.build.@builder:1.@onChanged:1`

**ID:** `SYMBOL-25e0ee6e1ad0f34d` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:91–93`.

```dart
onChanged: (x) => cubit.setGlucoseTargetLow(
                mgdl ? x.roundToDouble() : double.parse(x.toStringAsFixed(1)),
              ),
```

**Cílový typový kontrakt callbacku:**

```text
ValueChanged<double> = void Function(double value); delegated setter returns Future<void>, UI does not await
```

**Účel:** Zpracuje posun dolního cíle.

**Vstupy a typy:** double x v zobrazovací jednotce, zachycený mgdl a cubit.

**Výstup:** Cílový `ValueChanged<double>`; delegovaná `Future<void>` není čekána.

**Postup a větve:** mg/dL zaokrouhlí roundToDouble; jinak parse jedné desetiny přes toStringAsFixed(1). Cubit emituje, potom podle state.glucoseUnit uloží canonical hodnotu.

**Vedlejší účinky:** Změna cílového stavu a secure storage. Low alarm threshold zde přímo nepřepisuje.

**Chyby a meze:** Bez lokální chyby, rollback nebo busy gate. UI meze nejsou obecná validace setteru.

**Volající a návaznosti:** Dolní Slider.onChanged.

**Čas a souběh:** Bez debounce/serializace; více gest může spustit další zápisy.

**Konkrétní příklad — NOT_EXECUTED:** V mg/dL dorazí syntetické x=73.4.

**Očekávaný výsledek podle zdroje:** Předá zobrazovací 73.0. Canonical převod provede cubit; UI nečeká potvrzení disku.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-6b382454aba48deb"></a>
## `TargetRangeStep.build.@builder:1.@onChanged:2`

**ID:** `SYMBOL-6b382454aba48deb` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:113–115`.

```dart
onChanged: (x) => cubit.setGlucoseTargetHigh(
                mgdl ? x.roundToDouble() : double.parse(x.toStringAsFixed(1)),
              ),
```

**Cílový typový kontrakt callbacku:**

```text
ValueChanged<double> = void Function(double value); delegated setter returns Future<void>, UI does not await
```

**Účel:** Zpracuje posun horního cíle.

**Vstupy a typy:** double x v zobrazovací jednotce.

**Výstup:** Cílový `ValueChanged<double>`; delegovaná `Future<void>` není čekána.

**Postup a větve:** Zaokrouhlí jako dolní callback, zavolá setGlucoseTargetHigh. Cubit emituje RAM a uloží canonical mmol/L.

**Vedlejší účinky:** Změní horní cíl v RAM a secure storage, nikoli přímo alarmový high práh.

**Chyby a meze:** Bez catch, rollback nebo validačního vztahu k dolnímu cíli.

**Volající a návaznosti:** Horní Slider.onChanged.

**Čas a souběh:** Synchronní vstupní úprava, asynchronní delegovaná perzistence.

**Konkrétní příklad — NOT_EXECUTED:** V mmol/L dorazí syntetické x=10.04.

**Očekávaný výsledek podle zdroje:** Předá double 10.0; neprovede serverový profilový PUT.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-4731e347f84c6461"></a>
## `TargetRangeStep.build.@builder:1.@onPressed:1`

**ID:** `SYMBOL-4731e347f84c6461` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/target_range_step.dart:123–123`.

```dart
onPressed: () => cubit.restoreRecommendedTargets(),
```

**Cílový typový kontrakt callbacku:**

```text
VoidCallback = void Function(); delegated restoreRecommendedTargets returns Future<void>, UI does not await
```

**Účel:** Obnoví programovou dvojici cílů.

**Vstupy a typy:** Bez argumentů; zachycený cubit a jeho současná jednotka.

**Výstup:** Cílový VoidCallback; delegovaná `Future<void>` není čekána.

**Postup a větve:** Volá restoreRecommendedTargets. Ta použije canonical defaulty služby 3.9/10.0, převede zobrazení, emituje oba cíle a sekvenčně zapíše canonical low/high.

**Vedlejší účinky:** Přepíše cíle v RAM a secure storage; nemění jednotku ani trendové prahy.

**Chyby a meze:** Název Obnovit doporučené označuje programové defaulty, ne osobní medicínský závěr. Constructor 3.8/7.8 a pomocné 68/140 nejsou zdrojem obnovy.

**Volající a návaznosti:** TextButton.icon s key wizardTargetRestoreRecommended.

**Čas a souběh:** UI nemá vlastní busy gate nebo potvrzení obou zápisů.

**Konkrétní příklad — NOT_EXECUTED:** Při mg/dL a jiných cílech se stiskne obnova.

**Očekávaný výsledek podle zdroje:** Ukáže 70/180 mg/dL a uloží 3.9/10.0 mmol/L. Trendové prahy se nemění.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-2e21362253e7a9db"></a>
## `ThresholdsStep`

**ID:** `SYMBOL-2e21362253e7a9db` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:33–170`.

```dart
class ThresholdsStep extends WizardStep {
```

**Účel:** Popisuje volitelný krok trendových prahů hodnoty glykémie.

**Vstupy a typy:** Bez mutable stavu; čtyři static const double meze.

**Výstup:** ThresholdsStep s id thresholds a optional=true.

**Postup a větve:** Kompozit zahrnuje konstruktor, gettery, build, filtr, builder, tři helpery a dva onChanged. risingMinMmol=4.0, risingMaxMmol=12.0, fallingMinMmol=2.5, fallingMaxMmol=6.0 jsou programové UI meze. Dědí showFor=true.

**Vedlejší účinky:** Instance nic neukládá; její reakce mění canonical prahy přes cubit.

**Chyby a meze:** Komentáře a meze neprokazují klinickou správnost. Nejde o rychlostní prahy mmol/L/min.

**Volající a návaznosti:** Registr bezprostředně za TargetRangeStep.

**Čas a souběh:** Bez timeru nebo async vlastního stavu.

**Konkrétní příklad — NOT_EXECUTED:** Otevře se trendový krok v mmol/L.

**Očekávaný výsledek podle zdroje:** Nabídne rising 4–12 a falling 2.5–6; nevznikne nový rychlostní slider.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-7adabe1772e460b7"></a>
## `ThresholdsStep.new`

**ID:** `SYMBOL-7adabe1772e460b7` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:34–34`.

```dart
const ThresholdsStep();
```

**Účel:** Vytvoří konstantní popis trendového kroku.

**Vstupy a typy:** Bez argumentů.

**Výstup:** ThresholdsStep.

**Postup a větve:** Prázdný const konstruktor, nečte úložiště.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Předvyplnění provádí cubit, nikoli tento konstruktor.

**Volající a návaznosti:** Konstantní registr kroků.

**Čas a souběh:** Bez mutable stavu.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se const ThresholdsStep().

**Očekávaný výsledek podle zdroje:** Sám nenastaví ani nezapne upozornění.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-e87b86e64166118c"></a>
## `ThresholdsStep.id`

**ID:** `SYMBOL-e87b86e64166118c` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:37–37`.

```dart
String get id => 'thresholds';
```

**Účel:** Vrátí stabilní identifikátor trendového kroku.

**Vstupy a typy:** Bez argumentů.

**Výstup:** String thresholds.

**Postup a větve:** Konstantní getter nezávislý na jednotce.

**Vedlejší účinky:** Bez mutace.

**Chyby a meze:** Neověřuje platnost prahů.

**Volající a návaznosti:** Navigace/controller průvodce.

**Čas a souběh:** Časově neměnný.

**Konkrétní příklad — NOT_EXECUTED:** Jednotka se přepne na mg/dL.

**Očekávaný výsledek podle zdroje:** ID stále vrátí thresholds.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-a858ccbf1461df25"></a>
## `ThresholdsStep.optional`

**ID:** `SYMBOL-a858ccbf1461df25` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:42–42`.

```dart
bool get optional => true;
```

**Účel:** Označí trendový krok jako volitelný.

**Vstupy a typy:** Bez argumentů.

**Výstup:** bool true.

**Postup a větve:** Přepisuje základní optional=false. Registr jej umísťuje jako první volitelný krok za cíle.

**Vedlejší účinky:** Navigační metadata, bez diskových zápisů.

**Chyby a meze:** Neznamená vypnutí trendových alarmů nebo vrácení nastavení při přeskočení. Shell řídí Dokončit teď.

**Volající a návaznosti:** WizardController a shell.

**Čas a souběh:** Konstantní výsledek.

**Konkrétní příklad — NOT_EXECUTED:** Uživatel dojde na Trendové prahy.

**Očekávaný výsledek podle zdroje:** optional je true. Časné dokončení nebrání zápisu aktuálních prahů v completeWizard.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-f561d389e86e0c8d"></a>
## `ThresholdsStep.title`

**ID:** `SYMBOL-f561d389e86e0c8d` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:45–46`.

```dart
String title(BuildContext context) =>
      AppLocalizations.of(context)!.wizardV2ThresholdsTitle;
```

**Účel:** Dodá lokalizovaný název trendového kroku.

**Vstupy a typy:** BuildContext s AppLocalizations.

**Výstup:** String wizardV2ThresholdsTitle; česky Prahy trendu.

**Postup a větve:** Vyhledá lokalizační getter přes non-null assertion.

**Vedlejší účinky:** Čtení contextu.

**Chyby a meze:** Bez fallbacku při chybějící lokalizaci.

**Volající a návaznosti:** Shell průvodce.

**Čas a souběh:** Podle aktuálního jazyka contextu.

**Konkrétní příklad — NOT_EXECUTED:** Český lokalizovaný context.

**Očekávaný výsledek podle zdroje:** Vrátí Prahy trendu, bez změny nastavení.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-00c71d04193b0f68"></a>
## `ThresholdsStep.build`

**ID:** `SYMBOL-00c71d04193b0f68` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:55–169`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vrátí reaktivní tělo trendového kroku.

**Vstupy a typy:** BuildContext s WizardCubit providerem a lokalizací.

**Výstup:** Widget `BlocBuilder<WizardCubit, WizardState>`.

**Postup a větve:** buildWhen porovnává dva canonical prahy a unit. Builder vykreslí vysvětlení, unit hint, posuvníky a varování; převádí jen na hranici UI.

**Vedlejší účinky:** Samotný build nic neukládá.

**Chyby a meze:** Bez vlastního load/save/busy stavu, await/catch nebo rollback callbacků.

**Volající a návaznosti:** Flutter přes WizardStep.build.

**Čas a souběh:** Bez odběru měření, timeru nebo čekání na senzor.

**Konkrétní příklad — NOT_EXECUTED:** Stav má mg/dL a canonical rising 6.5.

**Očekávaný výsledek podle zdroje:** Připraví mg/dL popisek a slider; alertRisingThreshold zůstává 6.5 mmol/L.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-e725d868448cdf9e"></a>
## `ThresholdsStep.build.@buildWhen:1`

**ID:** `SYMBOL-e725d868448cdf9e` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:57–60`.

```dart
buildWhen: (prev, curr) =>
          prev.alertRisingThreshold != curr.alertRisingThreshold ||
          prev.alertFallingThreshold != curr.alertFallingThreshold ||
          prev.glucoseUnit != curr.glucoseUnit,
```

**Cílový typový kontrakt callbacku:**

```text
bool Function(WizardState previous, WizardState current)
```

**Účel:** Filtruje přestavbu při změně trendových údajů.

**Vstupy a typy:** Dva WizardState snapshoty.

**Výstup:** bool.

**Postup a větve:** OR rozdílu alertRisingThreshold, alertFallingThreshold a glucoseUnit. Cílové low/high neporovnává.

**Vedlejší účinky:** Žádná mutace.

**Chyby a meze:** False je filtr emisí tohoto BlocBuilder, nikoli globální cache UI.

**Volající a návaznosti:** buildWhen v ThresholdsStep.build.

**Čas a souběh:** Synchronní.

**Konkrétní příklad — NOT_EXECUTED:** Změní se jen glucoseTargetLow.

**Očekávaný výsledek podle zdroje:** Vrátí false. Samotná změna unit vrátí true.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-f73e1c8b15fafd00"></a>
## `ThresholdsStep.build.@builder:1`

**ID:** `SYMBOL-f73e1c8b15fafd00` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:61–167`.

```dart
builder: (context, state) {
```

**Cílový typový kontrakt callbacku:**

```text
Widget Function(BuildContext context, WizardState state)
```

**Účel:** Vykreslí trendové prahy a zobrazovací převod.

**Vstupy a typy:** Context, WizardState s canonical mmol/L alert prahy a unit.

**Výstup:** Column s vysvětlením, unit hintem a dvěma slidery.

**Postup a větve:** Při přesném mg/dL převede meze na 72–216 a 45–108 a kroky na celé mg/dL. Jinak používá 4–12 a 2.5–6 po desetinách. Clamp omezuje pouze převedený slider.value; label formátuje původní canonical stav.

**Vedlejší účinky:** Pouze připraví callbacky, při build neukládá.

**Chyby a meze:** Clamp neopraví storage ani původní label. Nekontroluje finite nebo individuální vhodnost.

**Volající a návaznosti:** BlocBuilder trendového kroku.

**Čas a souběh:** Snapshot, nikoli evaluace trendu CGM.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický canonical rising je 3.0 při mmol/L.

**Očekávaný výsledek podle zdroje:** Thumb je na 4.0, text stále formátuje 3.0; build neuloží 4.0.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-14b566f55f7ca732"></a>
## `ThresholdsStep.build.@builder:1.toDisplay`

**ID:** `SYMBOL-14b566f55f7ca732` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:68–69`.

```dart
double toDisplay(double mmol) =>
            mgdl ? UserSettingsService.mmolToMgdl(mmol) : mmol;
```

**Účel:** Převede canonical trendový práh pro zobrazení.

**Vstupy a typy:** double mmol a zachycený mgdl.

**Výstup:** double v zobrazovací jednotce.

**Postup a větve:** Při mg/dL deleguje mmolToMgdl: faktor 18.0 a roundToDouble. Jinak vrátí vstup.

**Vedlejší účinky:** Bez I/O a mutace.

**Chyby a meze:** Zaokrouhlené celé mg/dL nejsou obecně bezeztrátový převod.

**Volající a návaznosti:** Meze, thumb value a mg/dL fmt trendového builderu.

**Čas a souběh:** Synchronní.

**Konkrétní příklad — NOT_EXECUTED:** mgdl=true, mmol=6.5.

**Očekávaný výsledek podle zdroje:** Vrátí 117.0; uložený práh nemění.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-e71070a882b35154"></a>
## `ThresholdsStep.build.@builder:1.toCanonical`

**ID:** `SYMBOL-e71070a882b35154` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:70–71`.

```dart
double toCanonical(double shown) =>
            mgdl ? UserSettingsService.mgdlToMmol(shown) : shown;
```

**Účel:** Převede zobrazovaný trendový vstup do canonical mmol/L.

**Vstupy a typy:** double shown a zachycený mgdl.

**Výstup:** double canonical mmol/L.

**Postup a větve:** mg/dL deleguje mgdlToMmol: dělení 18.0 a fixed(1) parse. Jinak vrátí shown beze změny; samo v této větvi nezaokrouhluje.

**Vedlejší účinky:** Bez I/O a mutace.

**Chyby a meze:** Nemá clamp nebo validaci; mmol zaokrouhlení řeší onChanged.

**Volající a návaznosti:** mg/dL větve dvou trendových onChanged.

**Čas a souběh:** Synchronní.

**Konkrétní příklad — NOT_EXECUTED:** mgdl=true, shown=117.0; druhá situace mgdl=false, shown=6.54.

**Očekávaný výsledek podle zdroje:** První výsledek je 6.5, druhý 6.54; jen volající případně zaokrouhlí mmol vstup.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-73976e53360c913f"></a>
## `ThresholdsStep.build.@builder:1.fmt`

**ID:** `SYMBOL-73976e53360c913f` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:72–74`.

```dart
String fmt(double mmol) => mgdl
            ? '${toDisplay(mmol).toStringAsFixed(0)} ${state.glucoseUnit}'
            : '${mmolUi(context, mmol)} ${state.glucoseUnit}'; // 🔢 N10
```

**Účel:** Formátuje canonical trendový práh a jednotku.

**Vstupy a typy:** double mmol, context, unit a toDisplay.

**Výstup:** String.

**Postup a větve:** mg/dL použije toDisplay a toStringAsFixed(0); jinak mmolUi s jednou desetinou. Připojí původní unit string.

**Vedlejší účinky:** Jen text.

**Chyby a meze:** mg/dL větev je celočíselná; locale desetinný oddělovač se týká mmol větve. Nevaliduje neznámou jednotku.

**Volající a návaznosti:** Vedlejší popisky a label obou trendových sliderů.

**Čas a souběh:** Synchronní, locale context v mmol větvi.

**Konkrétní příklad — NOT_EXECUTED:** Český context, canonical 6.5.

**Očekávaný výsledek podle zdroje:** V mmol/L vrátí 6,5 mmol/L; v mg/dL 117 mg/dL.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-e24fcafc94c92483"></a>
## `ThresholdsStep.build.@builder:1.@onChanged:1`

**ID:** `SYMBOL-e24fcafc94c92483` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:127–133`.

```dart
onChanged: (v) => cubit.setAlertRisingThreshold(
                // Zpět do kanonické mmol/L; `mgdlToMmol` už zaokrouhluje na
                // desetiny, u mmol/L zaokrouhlíme sami (jinak by ze slideru
                // chodilo 6.499999).
                mgdl ? toCanonical(v.roundToDouble())
                     : double.parse(v.toStringAsFixed(1)),
              ),
```

**Cílový typový kontrakt callbacku:**

```text
ValueChanged<double> = void Function(double value); delegated setter returns Future<void>, UI does not await
```

**Účel:** Předá změněný práh při stoupání v canonical jednotce.

**Vstupy a typy:** double v v zobrazovací jednotce; mgdl a cubit.

**Výstup:** Cílový `ValueChanged<double>`; setter `Future<void>` není čekána.

**Postup a větve:** mg/dL nejprve roundToDouble, pak toCanonical; jinak parse fixed(1). Zavolá setAlertRisingThreshold. Cubit emituje; settings zapisuje secure storage a notifRisingThreshold prefs.

**Vedlejší účinky:** Může změnit používaný trendový práh před dokončením. Nemění risingEnabled ani rychlostní práh.

**Chyby a meze:** Bez catch/rollback nebo serializace; prefs zápis může selhat po secure storage. RAM label není potvrzení obou úložišť.

**Volající a návaznosti:** První trendový Slider.onChanged.

**Čas a souběh:** Bez debounce a čekání UI na disk.

**Konkrétní příklad — NOT_EXECUTED:** Vybere se 117.0 mg/dL.

**Očekávaný výsledek podle zdroje:** Předá canonical 6.5 mmol/L, nikoli 117 mmol/L nebo rychlost mmol/L/min.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

<a id="symbol-be1f3b72b7f5e99c"></a>
## `ThresholdsStep.build.@builder:1.@onChanged:2`

**ID:** `SYMBOL-be1f3b72b7f5e99c` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/thresholds_step.dart:158–161`.

```dart
onChanged: (v) => cubit.setAlertFallingThreshold(
                mgdl ? toCanonical(v.roundToDouble())
                     : double.parse(v.toStringAsFixed(1)),
              ),
```

**Cílový typový kontrakt callbacku:**

```text
ValueChanged<double> = void Function(double value); delegated setter returns Future<void>, UI does not await
```

**Účel:** Předá změněný práh při klesání v canonical jednotce.

**Vstupy a typy:** double v v zobrazovací jednotce.

**Výstup:** Cílový `ValueChanged<double>`; delegovaná `Future<void>` není čekána.

**Postup a větve:** Stejná zaokrouhlovací hranice jako rising, ale setAlertFallingThreshold. Canonical číslo jde do RAM, secure storage a notifFallingThreshold prefs.

**Vedlejší účinky:** Změní falling threshold, nezapne alarm ani nemění rapid-fall rychlost.

**Chyby a meze:** Bez catch/rollback; návrat Zpět zápis nevrací.

**Volající a návaznosti:** Druhý trendový Slider.onChanged.

**Čas a souběh:** UI nemá generační/účtovou pojistku nebo rušení zápisu.

**Konkrétní příklad — NOT_EXECUTED:** V mmol/L dorazí syntetické v=4.54.

**Očekávaný výsledek podle zdroje:** Předá canonical 4.5; opuštění kroku pokus o zápis neanuluje.

**Souvislosti:** [Souvislý tok](../../technika/pruvodce-cile-a-trendove-prahy.md) · [Sdílený cubit](pruvodce-sdileny-cubit.md) · [Navigace](pruvodce-navigace.md).

