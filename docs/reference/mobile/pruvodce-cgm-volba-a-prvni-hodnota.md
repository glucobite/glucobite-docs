# Průvodce: volba CGM a první zobrazená hodnota

[Reference](../README.md) · [Souvislý technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Uživatelský postup](../../uzivatel/senzory-a-nositelnosti-v-pruvodci.md) · [Připojovací obálky](pruvodce-pripojeni-cgm.md)

Tato reference vlastní 32 skutečných jednotek dvou úplných UI modulů. Volba senzoru, jeho připojení a číslo z již dostupné cache nebo databáze jsou různé výsledky. Každá karta obsahuje konkrétní příklad **NOT_EXECUTED**. Neproběhl widget, aplikace, telefon, síť ani databáze. Přijaté služby a okolní průvodce jsou pouze přesně vymezeným kontextem.

## Rozcestník

- [`CgmSourceStep`](#symbol-3c139c0be8cfec55)
- [`CgmSourceStep.new`](#symbol-bc16f878593dabb9)
- [`CgmSourceStep.id`](#symbol-f9a57c51ae1de1a2)
- [`CgmSourceStep.title`](#symbol-2122d7e71b06279f)
- [`CgmSourceStep.build`](#symbol-839c154197d79901)
- [`CgmSourceStep.build.@buildWhen:1`](#symbol-47861729c965c1af)
- [`CgmSourceStep.build.@builder:1`](#symbol-15dc63c9334bc6de)
- [`CgmSourceStep.build.@builder:1.@onTap:1`](#symbol-f7938d24ab6df2b6)
- [`CgmSourceStep.build.@builder:1.@onTap:2`](#symbol-c68564888c8b2e26)
- [`CgmSourceStep.build.@builder:1.@onTap:3`](#symbol-683e10dbf03b88e3)
- [`CgmSourceStep.build.@builder:1.@onTap:4`](#symbol-81d70a79ec1fbb81)
- [`_ChoiceCard`](#symbol-1d260b13fa5252c6)
- [`_ChoiceCard.new`](#symbol-a624f6305c9d3b15)
- [`_ChoiceCard.build`](#symbol-7e2ddfa166176b38)
- [`_SupplementNote`](#symbol-d82fc17ee0160d07)
- [`_SupplementNote.new`](#symbol-83e65ccdde48d3d2)
- [`_SupplementNote.build`](#symbol-153ffa6ce592792f)
- [`WizardCgmSample`](#symbol-9a1cc6eb046f1dbb)
- [`WizardCgmSample.new`](#symbol-9a980cf08785460b)
- [`WizardCgmLiveValue`](#symbol-b45edd577c7f7320)
- [`WizardCgmLiveValue.new`](#symbol-418a04a099cfc137)
- [`WizardCgmLiveValue.createState`](#symbol-5efe9614dd7ad9cd)
- [`_WizardCgmLiveValueState`](#symbol-8bf66bf04133bbd0)
- [`_WizardCgmLiveValueState.initState`](#symbol-1066266068d40beb)
- [`_WizardCgmLiveValueState.initState.@periodic:1`](#symbol-0cf928adb456bedc)
- [`_WizardCgmLiveValueState.dispose`](#symbol-cd0dcf5bdb0b7fe5)
- [`_WizardCgmLiveValueState._tick`](#symbol-668971ff0c4be2bf)
- [`_WizardCgmLiveValueState._tick.@setState:1`](#symbol-3fea4b71ff8432e2)
- [`_WizardCgmLiveValueState._fmtTime`](#symbol-f84b31c20e420889)
- [`_WizardCgmLiveValueState.build`](#symbol-5753b497a654d659)
- [`defaultWizardCgmProbe`](#symbol-657a7c2fe8f451a8)
- [`defaultWizardCgmProbe.offer`](#symbol-f997849013356475)

<a id="symbol-3c139c0be8cfec55"></a>
## `CgmSourceStep`

**ID:** `SYMBOL-3c139c0be8cfec55` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:17–89`.

```dart
class CgmSourceStep extends WizardStep {
```

**Účel:** Představuje krok výběru zdroje glykémie ve V2 průvodci.

**Vstupy a typy:** Žádné vlastní mutable pole ani konstrukční argumenty; dědí WizardStep.

**Výstup:** Popis kroku s id cgm_source, lokalizovaným názvem a tělem čtyř voleb.

**Postup a větve:** Kompozit třídy zahrnuje vlastní konstruktor, id/title/build a jejich callbacky. Dědí `optional`=`false` a `showFor`=`true`. Komentář o volitelnosti sám nemění tyto vlastnosti. Zobrazuje Libre2Plus, Dexcom, Syai a odložení; připojení deleguje následujícímu kroku.

**Vedlejší účinky:** Samotná instance nic neukládá. Klepnutí v jejím těle může změnit `WizardCubit` a secure storage.

**Chyby a meze:** Výběr zdroje není login, zapnutí příjmu, ověření hodnoty ani alarmů. Volba nemá vlastní bránu úspěšného připojení.

**Volající a návaznosti:** buildWizardV2Steps ji registruje po WelcomeStep a před CgmConnectStep; /wizard volí V2 přes buildový AppConfig.wizardV2Enabled.

**Čas a souběh:** Bez vlastní async operace nebo účtové epochy; perzistenci řeší cubit.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se krok a zavolá id.

**Očekávaný výsledek podle zdroje:** Vrátí cgm_source; vznik objektu sám nezmění aktuální zdroj ani nepřipojí senzor.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-bc16f878593dabb9"></a>
## `CgmSourceStep.new`

**ID:** `SYMBOL-bc16f878593dabb9` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:18–18`.

```dart
const CgmSourceStep();
```

**Účel:** Vytvoří konstantní popis kroku.

**Vstupy a typy:** Bez argumentů.

**Výstup:** `CgmSourceStep`.

**Postup a větve:** Prázdný const konstruktor s implicitním voláním bezparametrického základu WizardStep.

**Vedlejší účinky:** Bez I/O, timeru nebo registrace připojení.

**Chyby a meze:** Nevyžaduje dostupnou službu CGM; skutečné závislosti potřebuje až build.

**Volající a návaznosti:** Konstantní instance v registru buildWizardV2Steps.

**Čas a souběh:** Nedrží stav uživatele mezi průchody.

**Konkrétní příklad — NOT_EXECUTED:** Registr sestaví novou seznamovou instanci kroků.

**Očekávaný výsledek podle zdroje:** Konstruktor lze použít bez přihlašovacích údajů; nepředstavuje přenos ani uložení volby.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-f9a57c51ae1de1a2"></a>
## `CgmSourceStep.id`

**ID:** `SYMBOL-f9a57c51ae1de1a2` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:21–21`.

```dart
String get id => 'cgm_source';
```

**Účel:** Vrátí stabilní identifikátor kroku.

**Vstupy a typy:** Bez argumentů.

**Výstup:** `String` cgm_source.

**Postup a větve:** Konstantní getter. Označení používá navigace a uložený postup; není číselným pořadím kroku.

**Vedlejší účinky:** Bez I/O a mutace.

**Chyby a meze:** Nemá kontrolu, zda je aktuální krok úspěšně vyplněný.

**Volající a návaznosti:** WizardStep framework, registr a odkazy ze shrnutí.

**Čas a souběh:** Nemění se podle času, jazyka nebo zvoleného senzoru.

**Konkrétní příklad — NOT_EXECUTED:** Změní se `sensorType` z none na dexcom.

**Očekávaný výsledek podle zdroje:** Getter stále vrací cgm_source; nezíská se tím jiný uložený identifikátor kroku.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-2122d7e71b06279f"></a>
## `CgmSourceStep.title`

**ID:** `SYMBOL-2122d7e71b06279f` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:24–25`.

```dart
String title(BuildContext context) =>
      AppLocalizations.of(context)!.wizardV2CgmTitle;
```

**Účel:** Dodá název kroku pro shell průvodce.

**Vstupy a typy:** `BuildContext` s `AppLocalizations`.

**Výstup:** `String` z wizardV2CgmTitle, česky Odkud berete glykémii?.

**Postup a větve:** Vyhledá lokalizaci přes `AppLocalizations`.of(context)! a vrátí getter.

**Vedlejší účinky:** Pouze čtení kontextu.

**Chyby a meze:** Non-`null` assertion předpokládá lokalizační obal; metoda nemá vlastní fallback při jeho nepřítomnosti.

**Volající a návaznosti:** Shell průvodce při vykreslení názvu kroku.

**Čas a souběh:** Název čte z předaného kontextu, nikoli z uložené volby.

**Konkrétní příklad — NOT_EXECUTED:** Český lokalizovaný context.

**Očekávaný výsledek podle zdroje:** Vrátí český název otázky; žádná hodnota senzoru se neuloží.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-839c154197d79901"></a>
## `CgmSourceStep.build`

**ID:** `SYMBOL-839c154197d79901` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:28–88`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestaví reaktivní obsah výběru zdroje.

**Vstupy a typy:** `BuildContext` s tématem, lokalizací a `WizardCubit` providerem.

**Výstup:** `Widget` `BlocBuilder<WizardCubit, WizardState>`.

**Postup a větve:** Přečte lokalizaci a textTheme, vrátí BlocBuilder se selektivním `buildWhen` a builderem. Ten vykreslí vysvětlení, upozornění na doplňkovou úlohu aplikace a čtyři ChoiceCard.

**Vedlejší účinky:** Registrace widgetových callbacků; bez vlastního network nebo polleru.

**Chyby a meze:** Nečeká na dokončení perzistence po klepnutí a nemá vlastní catch/rollback nebo indikátor ukládání.

**Volající a návaznosti:** Flutter při sestavení kroku; používá dvě soukromé prezentační třídy a cubit.

**Čas a souběh:** Vlastní predikát reaguje na změnu `sensorType`; nepopisuje všechny ostatní důvody běžného Flutter rebuildu.

**Konkrétní příklad — NOT_EXECUTED:** Stav uvádí `sensorType` syai.

**Očekávaný výsledek podle zdroje:** Builder zvýrazní Syai; nic z toho samo nezapne příjem Syai nebo neověří měření.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-47861729c965c1af"></a>
## `CgmSourceStep.build.@buildWhen:1`

**ID:** `SYMBOL-47861729c965c1af` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:32–32`.

```dart
buildWhen: (prev, curr) => prev.sensorType != curr.sensorType,
```

**Typový kontrakt callbacku:**

```text
bool Function(WizardState previous, WizardState current)
```

**Účel:** Omezí přestavbu při emisích cubitu na změnu volby zdroje.

**Vstupy a typy:** Předchozí a současný `WizardState`.

**Výstup:** `bool`, pravdivý jen při odlišném `sensorType`.

**Postup a větve:** Porovná prev.`sensorType` != curr.`sensorType`. Ostatní pole neporovnává.

**Vedlejší účinky:** Žádná změna stavu.

**Chyby a meze:** False znamená nevyvolat tuto state-driven přestavbu, nikoli nezájem o změny tématu či lokalizace celého widgetového stromu.

**Volající a návaznosti:** Parametr `buildWhen` v `CgmSourceStep`.build.

**Čas a souběh:** Synchronní porovnání bez debounce nebo přetrvávajícího stavu.

**Konkrétní příklad — NOT_EXECUTED:** `sensorType` zůstává dexcom, změní se pouze glucoseUnit.

**Očekávaný výsledek podle zdroje:** Predikát vrátí `false`; netvrdí tím, že se aplikace nikdy nepřekreslí z jiného důvodu.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-15dc63c9334bc6de"></a>
## `CgmSourceStep.build.@builder:1`

**ID:** `SYMBOL-15dc63c9334bc6de` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:33–86`.

```dart
builder: (context, state) {
```

**Typový kontrakt callbacku:**

```text
Widget Function(BuildContext context, WizardState state)
```

**Účel:** Vykreslí jednotlivé dostupné volby a jejich současné zvýraznění.

**Vstupy a typy:** Context a `WizardState`; zachycené l10n/textTheme z vnějšího build.

**Výstup:** Column s popisky a čtyřmi kartami.

**Postup a větve:** Z context.read získá cubit. Libre2Plus vybírá podle libre2, Dexcom podle dexcom, Syai podle SyaiKlice.typSenzoruPruvodce, odložení podle none. Každé kartě předá vlastní `onTap`. Mezi kartami jsou rozestupy a nad nimi informační texty.

**Vedlejší účinky:** Při samotném build nic neukládá, vytváří callbacky.

**Chyby a meze:** Neznámá hodnota `sensorType` nezvýrazní žádnou kartu. Nabídka je stále dostupná, bez busy zámku.

**Volající a návaznosti:** BlocBuilder používající předchozí `buildWhen`.

**Čas a souběh:** Tělo čte současný poskytnutý stav; nepředstavuje potvrzení persistence.

**Konkrétní příklad — NOT_EXECUTED:** `sensorType` je neznámý syntetický řetězec.

**Očekávaný výsledek podle zdroje:** Zobrazí čtyři volby bez vybrané značky; nevybere automaticky none.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-f7938d24ab6df2b6"></a>
## `CgmSourceStep.build.@builder:1.@onTap:1`

**ID:** `SYMBOL-f7938d24ab6df2b6` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:56–56`.

```dart
onTap: () => cubit.setSensorType('libre2'),
```

**Typový kontrakt callbacku:**

```text
VoidCallback = void Function(); delegated setSensorType returns Future<void>, not awaited by this UI callback
```

**Účel:** Zvolí Libre větev průvodce.

**Vstupy a typy:** Žádné argumenty; zachycený `WizardCubit`.

**Výstup:** Cílový UI kontrakt je `VoidCallback = void Function()`. Volaný `setSensorType` vrací `Future<void>`, kterou UI callback nečeká; nejde o potvrzení persistence ani tvrzení o analyzérem odvozeném typu closure.

**Postup a větve:** Zavolá cubit.`setSensorType` s literalem libre2. Cubit nejprve emituje nový stav a pak čeká na settings write.

**Vedlejší účinky:** RAM emise a pokus o secure-storage zápis v delegované metodě; žádné připojení LibreLinkUp.

**Chyby a meze:** Callback sám nemá await/catch nebo rollback; po chybě zápisu může zůstat RAM volba změněná.

**Volající a návaznosti:** První ChoiceCard, FreeStyle Libre 2 Plus.

**Čas a souběh:** Více rychlých klepnutí není serializováno v tomto kroku.

**Konkrétní příklad — NOT_EXECUTED:** Uživatel klepne na Libre kartu.

**Očekávaný výsledek podle zdroje:** UI volba se může změnit dříve než se dokončí uložení; nepřijde tím sama první glykémie.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-c68564888c8b2e26"></a>
## `CgmSourceStep.build.@builder:1.@onTap:2`

**ID:** `SYMBOL-c68564888c8b2e26` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:64–64`.

```dart
onTap: () => cubit.setSensorType('dexcom'),
```

**Typový kontrakt callbacku:**

```text
VoidCallback = void Function(); delegated setSensorType returns Future<void>, not awaited by this UI callback
```

**Účel:** Zvolí Dexcom větev průvodce.

**Vstupy a typy:** Bez argumentů, zachycený cubit.

**Výstup:** Cílový UI kontrakt je `VoidCallback = void Function()`. Volaný `setSensorType` vrací `Future<void>`, kterou UI callback nečeká; nejde o potvrzení persistence ani tvrzení o analyzérem odvozeném typu closure.

**Postup a větve:** Volá `setSensorType`(dexcom). Službu Dexcom Share zde nekonstruuje ani nepřihlašuje.

**Vedlejší účinky:** Změna RAM a následný settings write v cubitu.

**Chyby a meze:** Vlastní krok nečeká ani nezobrazuje chybu persistence.

**Volající a návaznosti:** Druhá ChoiceCard s názvem Dexcom.

**Čas a souběh:** Bez účtové epochy či debounce této akce.

**Konkrétní příklad — NOT_EXECUTED:** Po Libre volbě se klepne na Dexcom.

**Očekávaný výsledek podle zdroje:** `sensorType` se emituje jako dexcom a další připojovací krok vybere Dexcom větev; tato akce není login.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-683e10dbf03b88e3"></a>
## `CgmSourceStep.build.@builder:1.@onTap:3`

**ID:** `SYMBOL-683e10dbf03b88e3` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:74–74`.

```dart
onTap: () => cubit.setSensorType(SyaiKlice.typSenzoruPruvodce),
```

**Typový kontrakt callbacku:**

```text
VoidCallback = void Function(); delegated setSensorType returns Future<void>, not awaited by this UI callback
```

**Účel:** Zvolí Syai větev průvodce.

**Vstupy a typy:** Bez argumentů, cubit a veřejná konstanta SyaiKlice.typSenzoruPruvodce.

**Výstup:** Cílový UI kontrakt je `VoidCallback = void Function()`. Volaný `setSensorType` vrací `Future<void>`, kterou UI callback nečeká; nejde o potvrzení persistence ani tvrzení o analyzérem odvozeném typu closure.

**Postup a větve:** Předá konstantu s hodnotou syai; neobsahuje vlastní potvrzení ani zapínací soubor příjmu. Třetí ordinal ID dříve ve starém RAW returns popisoval none; tento starý AST důkaz se uchovává jen historicky.

**Vedlejší účinky:** RAM emise a delegovaný settings write.

**Chyby a meze:** Pořadové ID callbacku neznamená stabilní význam volby napříč změnou těla. Aktuální smysl je doložen z řádku 74, ne ze staré pozice 71.

**Volající a návaznosti:** Třetí ChoiceCard Syai; následný CgmConnectStep vloží SyaiZapnutiKarta.

**Čas a souběh:** Nečekaná Future, bez vlastního rollbacku.

**Konkrétní příklad — NOT_EXECUTED:** Klepnutí na Syai kartu.

**Očekávaný výsledek podle zdroje:** Zvolí `sensorType` syai. K zapnutí sdílení se teprve pokračuje samostatnou kartou; žádné nové měření se netvrdí.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-81d70a79ec1fbb81"></a>
## `CgmSourceStep.build.@builder:1.@onTap:4`

**ID:** `SYMBOL-81d70a79ec1fbb81` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:82–82`.

```dart
onTap: () => cubit.setSensorType('none'),
```

**Typový kontrakt callbacku:**

```text
VoidCallback = void Function(); delegated setSensorType returns Future<void>, not awaited by this UI callback
```

**Účel:** Odloží připojení senzoru volbou none.

**Vstupy a typy:** Bez argumentů, zachycený cubit.

**Výstup:** Cílový UI kontrakt je `VoidCallback = void Function()`. Volaný `setSensorType` vrací `Future<void>`, kterou UI callback nečeká; nejde o potvrzení persistence ani tvrzení o analyzérem odvozeném typu closure.

**Postup a větve:** Předá none. Čtvrtá pořadová RAW identita je nově doplněná, protože se po vložení Syai starší none akce posunula; nejde o novou produktovou funkci bez senzoru.

**Vedlejší účinky:** RAM a delegovaný storage zápis.

**Chyby a meze:** Neodpojuje sama všechny již běžící služby ani nemaže historii nebo souhlasy.

**Volající a návaznosti:** Čtvrtá ChoiceCard Zatím nemám / nastavím později.

**Čas a souběh:** Stejný nečekaný Future kontrakt jako ostatní volby.

**Konkrétní příklad — NOT_EXECUTED:** Uživatel vybere odložení.

**Očekávaný výsledek podle zdroje:** Další připojovací krok zobrazí informaci o pozdějším nastavení, nikoli kartu první hodnoty. Volba sama nevymaže data.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-1d260b13fa5252c6"></a>
## `_ChoiceCard`

**ID:** `SYMBOL-1d260b13fa5252c6` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:91–133`.

```dart
class _ChoiceCard extends StatelessWidget {
```

**Účel:** Zobrazuje jednu pojmenovanou volbu se zvýrazněním.

**Vstupy a typy:** Final pole `bool` selected, `IconData` icon, `String` title, `String` subtitle a `VoidCallback` `onTap`.

**Výstup:** StatelessWidget `_ChoiceCard`.

**Postup a větve:** Kompozit konstruktoru a build. Nemá vlastní mutable selected stav; čte výběr od rodiče.

**Vedlejší účinky:** Samotný objekt bez I/O; interakce delegována callbacku.

**Chyby a meze:** Označená karta nepotvrzuje dokončení ukládání ani spojení.

**Volající a návaznosti:** `CgmSourceStep` builder vytváří čtyři instance.

**Čas a souběh:** Zvýraznění odpovídá rodičovskému stavu, nikoli vlastnímu timeoutu či polleru.

**Konkrétní příklad — NOT_EXECUTED:** Rodič dodá selected=`false`.

**Očekávaný výsledek podle zdroje:** Karta bez zaškrtnutí zůstane kliknutelná; nezíská vlastní uložené rozhodnutí.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-a624f6305c9d3b15"></a>
## `_ChoiceCard.new`

**ID:** `SYMBOL-a624f6305c9d3b15` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:92–98`.

```dart
const _ChoiceCard({
    required this.selected,
    required this.icon,
    required this.title,
    required this.subtitle,
    required this.onTap,
  });
```

**Rozvinuté typy field-formals:**

```dart
const _ChoiceCard({required bool selected, required IconData icon, required String title, required String subtitle, required VoidCallback onTap});
```

**Účel:** Předá všech pět požadovaných polí prezentační kartě.

**Vstupy a typy:** Field-formals selected/icon/title/subtitle/`onTap`, všechny povinné; samostatný key parametr není deklarovaný.

**Výstup:** Konstantní `_ChoiceCard`.

**Postup a větve:** Uloží předané reference/hodnoty do final polí.

**Vedlejší účinky:** Bez volání `onTap` při konstrukci.

**Chyby a meze:** Nevyhodnocuje pravdivost textů nebo výsledku callbacku.

**Volající a návaznosti:** Čtyři volby rodičovského builderu.

**Čas a souběh:** Nemá async životní cyklus.

**Konkrétní příklad — NOT_EXECUTED:** Konstruktor dostane callback zvoleného cubitu.

**Očekávaný výsledek podle zdroje:** Callback se uloží; neprovede se, dokud nenastane příslušná UI interakce.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-7e2ddfa166176b38"></a>
## `_ChoiceCard.build`

**ID:** `SYMBOL-7e2ddfa166176b38` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:107–132`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vykreslí Card/ListTile a styl vybrané volby.

**Vstupy a typy:** Context s Theme; final pole karty.

**Výstup:** `Widget` Card obsahující ListTile.

**Postup a větve:** Vybraná větev má primaryContainer pozadí, primary ohraničení šířky 2, primary ikonu a check_circle. Nevybraná má default pozadí, outline šířky 1, onSurfaceVariant ikonu a žádnou trailing značku. `onTap` předá přímo ListTile.

**Vedlejší účinky:** Pouze sestavení widgetů.

**Chyby a meze:** Nemá vlastní disabled/busy větev; selected neznamená zakázané opakované klepnutí.

**Volající a návaznosti:** Flutter build soukromé karty.

**Čas a souběh:** Bez timeru, vlastních streamů nebo účtového scope.

**Konkrétní příklad — NOT_EXECUTED:** selected=`true` a uživatel znovu klepne.

**Očekávaný výsledek podle zdroje:** Vzhled zůstává vybraný, ale `onTap` je stále předán a může znovu vyvolat delegovanou akci.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-d82fc17ee0160d07"></a>
## `_SupplementNote`

**ID:** `SYMBOL-d82fc17ee0160d07` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:137–170`.

```dart
class _SupplementNote extends StatelessWidget {
```

**Účel:** Zobrazuje doplňkové upozornění nad nabídkou senzoru.

**Vstupy a typy:** Final `String` text.

**Výstup:** StatelessWidget `_SupplementNote`.

**Postup a větve:** Kompozit konstruktoru a build, bez vlastní rozhodovací logiky o alarmech.

**Vedlejší účinky:** Bez persistence nebo vyžádání oprávnění.

**Chyby a meze:** Text a barevný panel nejsou důkazem doručování upozornění na telefonu.

**Volající a návaznosti:** `CgmSourceStep` předává l10n.cgmSupplementNote.

**Čas a souběh:** Statická prezentace závislá na textu a Theme.

**Konkrétní příklad — NOT_EXECUTED:** Předá se lokalizovaný doplňkový text.

**Očekávaný výsledek podle zdroje:** Objekt pouze popisuje informaci pro vykreslení; nezapíná hlavní alarm aplikace senzoru.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-83e65ccdde48d3d2"></a>
## `_SupplementNote.new`

**ID:** `SYMBOL-83e65ccdde48d3d2` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:138–138`.

```dart
const _SupplementNote({required this.text});
```

**Rozvinuté typy field-formals:**

```dart
const _SupplementNote({required String text});
```

**Účel:** Uloží povinný text informačního panelu.

**Vstupy a typy:** Required this.text typu `String`; key se samostatně nepřijímá.

**Výstup:** Konstantní `_SupplementNote`.

**Postup a větve:** Field-formal uloží text do final pole.

**Vedlejší účinky:** Bez I/O nebo callbacku.

**Chyby a meze:** Prázdný text typově projde; konstruktor jeho obsah nevaliduje.

**Volající a návaznosti:** Rodičovský `CgmSourceStep` builder.

**Čas a souběh:** Synchronní bez časových bran.

**Konkrétní příklad — NOT_EXECUTED:** Předá se prázdný syntetický `String`.

**Očekávaný výsledek podle zdroje:** Konstruktor jej přijme; sám nenahradí varování jiným textem.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-153ffa6ce592792f"></a>
## `_SupplementNote.build`

**ID:** `SYMBOL-153ffa6ce592792f` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/cgm_source_step.dart:143–169`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vykreslí textový panel s ikonou upozornění.

**Vstupy a typy:** `BuildContext` s colorScheme a text pole widgetu.

**Výstup:** Container s Row, ikonou a Expanded Text.

**Postup a větve:** Použije tertiaryContainer, radius 12 a padding 12. Ikona notifications_active_outlined má velikost 20 a onTertiaryContainer; stejnou textovou barvu používá předaný text.

**Vedlejší účinky:** Pouze prezentace; bez tlačítka, `onTap` nebo navigace.

**Chyby a meze:** Panel nekontroluje stav skutečných alarmů.

**Volající a návaznosti:** Flutter build `_SupplementNote`.

**Čas a souběh:** Bez obnovovacích dotazů.

**Konkrétní příklad — NOT_EXECUTED:** Změní se barevné téma.

**Očekávaný výsledek podle zdroje:** Vzhled používá barvy aktuálního Theme; obsah nepředstavuje nové zjištění o zařízení.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-9a1cc6eb046f1dbb"></a>
## `WizardCgmSample`

**ID:** `SYMBOL-9a1cc6eb046f1dbb` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:16–22`.

```dart
@immutable
class WizardCgmSample {
```

**Účel:** Nese hodnotu a čas vzorku ve formě potřebné pro průvodce.

**Vstupy a typy:** Final `double` `mmol` a `DateTime` `at`; anotace immutable.

**Výstup:** `WizardCgmSample` nezávislý na konkrétním cloudovém/DB typu.

**Postup a větve:** Kompozit final polí a konstantního konstruktoru. `mmol` je podle kontraktu kanonická `mmol`/L hodnota, `at` čas vzorku.

**Vedlejší účinky:** Bez I/O a převodu jednotek.

**Chyby a meze:** Konstruktor ani model nevalidují kladnost, konečnost, čerstvost nebo budoucí čas. Vlastní `probe` může dodat i vzorek, který default `probe` odmítá.

**Volající a návaznosti:** `defaultWizardCgmProbe`.offer nebo explicitní widget.`probe`; čte jej State/build.

**Čas a souběh:** `DateTime` je uložená hodnota, nikoli průběžný now.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se vzorek s `mmol`=0 a budoucím časem.

**Očekávaný výsledek podle zdroje:** DTO jej přijme; model sám nepřevádí takový vstup na `null`.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-9a980cf08785460b"></a>
## `WizardCgmSample.new`

**ID:** `SYMBOL-9a980cf08785460b` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:18–18`.

```dart
const WizardCgmSample({required this.mmol, required this.at});
```

**Rozvinuté typy field-formals:**

```dart
const WizardCgmSample({required double mmol, required DateTime at});
```

**Účel:** Sestaví vzorek z požadované hodnoty a času.

**Vstupy a typy:** Required this.`mmol` a required this.`at`.

**Výstup:** Konstantní `WizardCgmSample`.

**Postup a větve:** Přímé uložení field-formals; žádná normalizace času, přepočet nebo kontrola domény.

**Vedlejší účinky:** Bez I/O a hodin.

**Chyby a meze:** Požadovaný typ není potvrzení správné fyziologické hodnoty.

**Volající a návaznosti:** offer a vlastní `probe`.

**Čas a souběh:** Nemá vlastní dobu platnosti.

**Konkrétní příklad — NOT_EXECUTED:** Předá se syntetická `mmol` hodnota a UTC `DateTime`.

**Očekávaný výsledek podle zdroje:** Uloží přesně tyto hodnoty; převod času na místní se děje až ve formatteru.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-b45edd577c7f7320"></a>
## `WizardCgmLiveValue`

**ID:** `SYMBOL-b45edd577c7f7320` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:41–59`.

```dart
class WizardCgmLiveValue extends StatefulWidget {
```

**Účel:** Vloží do průvodce kartu prvního dostupného vzorku.

**Vstupy a typy:** `String` `unit`, `WizardCgmProbe`? `probe` a `Duration` `pollInterval`; volitelný `Key`? key přes základ.

**Výstup:** StatefulWidget s pollingovým State.

**Postup a větve:** Kompozit konstruktoru/createState. `WizardCgmProbe` typedef je `Future<WizardCgmSample?>` Function(); `null` používá výchozí `probe`. Poll interval má výchozího intervalu 10 s.

**Vedlejší účinky:** Samotná konstrukce nečte data; State později periodicky čte již dostupné cache/DAO nebo vlastní `probe`.

**Chyby a meze:** Nejedná se o kontinuální graf ani potvrzení právě nového sensor měření. Nemá vlastní source/owner argument.

**Volající a návaznosti:** CgmConnectStep v Libre a Dexcom větvi mimo souhlasovou bránu; Syai větev tento widget nevytváří.

**Čas a souběh:** První běh při init, potom timer; změna parametrů nemá vlastní `didUpdateWidget` reset.

**Konkrétní příklad — NOT_EXECUTED:** Stejný State už má sample a rodič změní pouze `unit`.

**Očekávaný výsledek podle zdroje:** Při rebuildu se stejný vzorek formátuje novou jednotkou; nezačne se automaticky hledat nové měření.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-418a04a099cfc137"></a>
## `WizardCgmLiveValue.new`

**ID:** `SYMBOL-418a04a099cfc137` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:42–47`.

```dart
const WizardCgmLiveValue({
    super.key,
    required this.unit,
    this.probe,
    this.pollInterval = const Duration(seconds: 10),
  });
```

**Rozvinuté typy field-formals:**

```dart
const WizardCgmLiveValue({Key? key, required String unit, WizardCgmProbe? probe, Duration pollInterval = const Duration(seconds: 10)});
```

**Účel:** Připraví vstupní parametry karty.

**Vstupy a typy:** super.key, required this.`unit`, volitelný `probe` a `pollInterval` výchozího intervalu 10 s.

**Výstup:** Konstantní `WizardCgmLiveValue`.

**Postup a větve:** Uloží pole; `null` `probe` znamená volbu `defaultWizardCgmProbe` až při tick.

**Vedlejší účinky:** Bez čtení služby nebo založení timeru při konstrukci.

**Chyby a meze:** Nevaliduje jednotku ani délku `pollInterval`, nevynucuje freshness vlastní `probe`.

**Volající a návaznosti:** Připojovací obálky Libre/Dexcom, v jiných použitích lze dodat `probe`.

**Čas a souběh:** Skutečný timer vzniká až v `initState`.

**Konkrétní příklad — NOT_EXECUTED:** `unit` je mg/dL, `probe` není zadána.

**Očekávaný výsledek podle zdroje:** Uloží přesný řetězec a `null` `probe`; pozdější build zvolí mg/dL větev.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-5efe9614dd7ad9cd"></a>
## `WizardCgmLiveValue.createState`

**ID:** `SYMBOL-5efe9614dd7ad9cd` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:58–58`.

```dart
State<WizardCgmLiveValue> createState() => _WizardCgmLiveValueState();
```

**Účel:** Vytvoří stavový objekt karty.

**Vstupy a typy:** Žádné explicitní parametry; stav naváže Flutter.

**Výstup:** `State<WizardCgmLiveValue>`, konkrétně `_WizardCgmLiveValueState`.

**Postup a větve:** Arrow vrací novou instanci State.

**Vedlejší účinky:** Alokace stavu; čtení začne v `initState`.

**Chyby a meze:** Nevrací sdílenou singleton cache ani nezachová vzorek z jiné nově vytvořené instance State.

**Volající a návaznosti:** Flutter životní cyklus widgetu.

**Čas a souběh:** Nový State začíná s `null` sample/timer.

**Konkrétní příklad — NOT_EXECUTED:** Vznikne nová instance State.

**Očekávaný výsledek podle zdroje:** Má vlastní prázdný slot vzorku; neprovede se zde síťové přihlášení.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-8bf66bf04133bbd0"></a>
## `_WizardCgmLiveValueState`

**ID:** `SYMBOL-8bf66bf04133bbd0` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:61–150`.

```dart
class _WizardCgmLiveValueState extends State<WizardCgmLiveValue> {
```

**Účel:** Spravuje opakované dotazy a první zobrazený vzorek.

**Vstupy a typy:** Seskupená pole `Timer`? `_timer` a `WizardCgmSample`? `_sample`; přístup k widget a `mounted` z Flutter State.

**Výstup:** Stav s čekací nebo vzorkovou prezentací.

**Postup a větve:** Kompozit init/`dispose`/tick/formátovače/build a jejich dvou callbacků. Sample je před prvním výsledkem `null`. Žádný `didUpdateWidget`, in-flight flag, generation token nebo subscription na glucoseStream není definována.

**Vedlejší účinky:** `Timer`, volání `probe` a `setState`; default `probe` může číst lokální DAO.

**Chyby a meze:** Zrušení timeru nezruší rozběhnuté Future. Již zahájené tick mohou později přepsat sample; `mounted` jen chrání zaniklý widget.

**Volající a návaznosti:** createState widgetu, používá default nebo vloženou `probe`.

**Čas a souběh:** Timer10 s default; po prvním výsledku se zastavuje, ale starší in-flight práce není anulována.

**Konkrétní příklad — NOT_EXECUTED:** Dva tick se překryjí a každý vrátí jiný vzorek.

**Očekávaný výsledek podle zdroje:** Druhý dokončený async výsledek může přepsat předchozí, protože po await není nová kontrola `_sample`.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-1066266068d40beb"></a>
## `_WizardCgmLiveValueState.initState`

**ID:** `SYMBOL-1066266068d40beb` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:66–70`.

```dart
void initState() {
```

**Účel:** Zahájí první a periodické čtení.

**Vstupy a typy:** Lifecycle bez argumentů, widget.`pollInterval`.

**Výstup:** void.

**Postup a větve:** Volá super.`initState`, spustí unawaited `_tick` a nastaví `Timer`.periodic s callbackem unawaited `_tick`.

**Vedlejší účinky:** Založení timeru a potenciální čtení `probe`.

**Chyby a meze:** Nečeká na dokončení prvního dotazu před registrací dalších; nemá vlastní try kolem vytvoření timeru.

**Volající a návaznosti:** Flutter při vytvoření State.

**Čas a souběh:** Interval určuje widget, výchozího intervalu 10 s; žádný lokální timeout dotazu.

**Konkrétní příklad — NOT_EXECUTED:** První `probe` běží déle než interval.

**Očekávaný výsledek podle zdroje:** Další periodický callback může zahájit další `probe`, zatímco první stále čeká.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-0cf928adb456bedc"></a>
## `_WizardCgmLiveValueState.initState.@periodic:1`

**ID:** `SYMBOL-0cf928adb456bedc` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:69–69`.

```dart
(_) => unawaited(_tick())
```

**Typový kontrakt callbacku:**

```text
void Function(Timer timer)
```

**Účel:** Zavolá další tick při periodickém timeru.

**Vstupy a typy:** `Timer` argument je v closure pojmenovaný _ a nevyužije se.

**Výstup:** void přes unawaited; návrat `_tick` se nečeká.

**Postup a větve:** Spustí unawaited(`_tick`()). Rozhodnutí, zda je sample už vyplněný, dělá tick.

**Vedlejší účinky:** Může zahájit další asynchronní čtení.

**Chyby a meze:** Sám nebrání souběžným dotazům ani je neserializuje.

**Volající a návaznosti:** `Timer`.periodic v `initState`.

**Čas a souběh:** Opakuje se podle `pollInterval` do cancel.

**Konkrétní příklad — NOT_EXECUTED:** V okamžiku timer eventu je `_sample` stále `null` a starší tick čeká.

**Očekávaný výsledek podle zdroje:** Zahájí další tick; nečeká na starší Future.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-cd0dcf5bdb0b7fe5"></a>
## `_WizardCgmLiveValueState.dispose`

**ID:** `SYMBOL-cd0dcf5bdb0b7fe5` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:73–76`.

```dart
void dispose() {
```

**Účel:** Zastaví budoucí periodické události při zániku State.

**Vstupy a typy:** Bez argumentů.

**Výstup:** void.

**Postup a větve:** Zavolá `_timer`?.cancel a pak super.`dispose`.

**Vedlejší účinky:** Zrušení timeru.

**Chyby a meze:** Neruší běžící `probe`, nečistí `_sample` a nemění CGM služby. Po doběhnutí má tick vlastní `mounted` kontrolu.

**Volající a návaznosti:** Flutter disposal State.

**Čas a souběh:** Pozdější dokončení Future není tímto blokované, pouze jeho UI commit se při !`mounted` přeskočí.

**Konkrétní příklad — NOT_EXECUTED:** `Widget` zanikne během awaited DAO čtení.

**Očekávaný výsledek podle zdroje:** `Timer` se zruší; DAO Future může doběhnout, ale tick při !`mounted` neprovede `setState`.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-668971ff0c4be2bf"></a>
## `_WizardCgmLiveValueState._tick`

**ID:** `SYMBOL-668971ff0c4be2bf` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:78–92`.

```dart
Future<void> _tick() async {
```

**Účel:** Zkusí získat vzorek a uložit jej pro zobrazení.

**Vstupy a typy:** Bez argumentů; widget.`probe` nebo `defaultWizardCgmProbe`.

**Výstup:** `Future<void>`.

**Postup a větve:** Pokud už sample při vstupu existuje, skončí. Jinak vybere `probe`, awaituje ji v try/catch. Výjimku zaloguje a vrátí se. Po await odmítne !`mounted` nebo `null`. Nenull výsledek uloží přes `setState` a zruší timer.

**Vedlejší účinky:** Probe může číst DAO; po přijetí mění UI State a cancel timer.

**Chyby a meze:** Nevyhodnocuje zde čas, kladnost/konečnost nebo vybraný zdroj. Po await znovu netestuje `_sample`, nemá timeout ani account/generation guard. Custom `probe` může dodat libovolný nenull DTO.

**Volající a návaznosti:** Init a periodický callback.

**Čas a souběh:** Dříve zahájený pomalý `probe` může doběhnout až po jiném úspěšném tick a přepsat jeho vzorek.

**Konkrétní příklad — NOT_EXECUTED:** Probe vyhodí chybu.

**Očekávaný výsledek podle zdroje:** Chyba se zaloguje, sample zůstává beze změny a timer není touto catch větví zrušen; může následovat další pokus.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-3fea4b71ff8432e2"></a>
## `_WizardCgmLiveValueState._tick.@setState:1`

**ID:** `SYMBOL-3fea4b71ff8432e2` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:90–90`.

```dart
() => _sample = found
```

**Typový kontrakt callbacku:**

```text
void Function()
```

**Účel:** Přiřadí získaný vzorek do State.

**Vstupy a typy:** Closure zachycuje found, který je po guardu nenull.

**Výstup:** void.

**Postup a větve:** Jedna assignment `_sample` = found uvnitř `setState`.

**Vedlejší účinky:** Změna State a požadavek na rebuild.

**Chyby a meze:** Sama neověřuje, zda jiný tick sample mezitím nevyplnil.

**Volající a návaznosti:** `_tick` po await a `mounted`/`null` guardu.

**Čas a souběh:** Synchronní commit již získaného výsledku, ne nový dotaz.

**Konkrétní příklad — NOT_EXECUTED:** Starší dotaz dokončí found po novějším dotazu.

**Očekávaný výsledek podle zdroje:** Assignment může nahradit již uložený sample; callback neobsahuje porovnání timestampů.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-f84b31c20e420889"></a>
## `_WizardCgmLiveValueState._fmtTime`

**ID:** `SYMBOL-f84b31c20e420889` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:94–98`.

```dart
static String _fmtTime(DateTime dt) {
```

**Účel:** Formátuje čas vzorku jako místní hodinu a minutu.

**Vstupy a typy:** `DateTime` dt.

**Výstup:** `String` HH:mm se dvěma číslicemi pro hodinu/minutu.

**Postup a větve:** Převede toLocal, hodinu a minutu doplní nulami zleva a spojí dvojtečkou.

**Vedlejší účinky:** Bez I/O nebo změny systémového času.

**Chyby a meze:** Nezobrazuje datum, sekundovou část, zónu ani stáří; nelze z textu samého rozlišit různé dny.

**Volající a návaznosti:** Build úspěšné karty pro subtitle.

**Čas a souběh:** Používá timestamp vzorku, nikoli aktuální čas.

**Konkrétní příklad — NOT_EXECUTED:** Lokální čas syntetického vzorku je 7:05.

**Očekávaný výsledek podle zdroje:** Vrátí 07:05; datum se do řetězce nedostane.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-5753b497a654d659"></a>
## `_WizardCgmLiveValueState.build`

**ID:** `SYMBOL-5753b497a654d659` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:101–149`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vykreslí čekání nebo nalezenou hodnotu s časem.

**Vstupy a typy:** `BuildContext` s Theme a `AppLocalizations`; `_sample` a widget.`unit`.

**Výstup:** Card s čekacím progress indikátorem nebo úspěšným stylem.

**Postup a větve:** Při `null` sample zobrazí localized waiting a spinner. Jinak přesná `unit` mg/dL použije mmolToMgdl(...).toStringAsFixed(0); všechny ostatní řetězce použijí mmolUi. Titulek dostane shown a nezměněnou widget.`unit`, subtitle místní HH:mm.

**Vedlejší účinky:** Pouze sestavení UI, žádné nové čtení nebo timer.

**Chyby a meze:** Číslo není potvrzení zdroje, připojení, alarmů ani aktuálního fyziologického stavu. Neznámá `unit` může zobrazit `mmol` formát s vlastní textovou značkou; nekonečné/chybné custom hodnoty nejsou zde obecně validovány a výjimka formatteru nemá catch.

**Volající a návaznosti:** Flutter po `setState` a dalších rebuildech.

**Čas a souběh:** Karta sama neodpočítává stáří uloženého sample a nemění jej při novém dni.

**Konkrétní příklad — NOT_EXECUTED:** `unit` je synteticky neznámé označení.

**Očekávaný výsledek podle zdroje:** Použije mmolUi větev, ale text jednotky předá beze změny; neexistuje univerzální normalizace jednotky.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-657a7c2fe8f451a8"></a>
## `defaultWizardCgmProbe`

**ID:** `SYMBOL-657a7c2fe8f451a8` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:165–202`.

```dart
Future<WizardCgmSample?> defaultWizardCgmProbe() async {
```

**Účel:** Vybere nejnovější použitelný vzorek z již dostupných služeb a poslední DB řádky.

**Vstupy a typy:** Bez parametrů, `getIt` registrace DexcomShareService, LibreLinkUpService a GlucoseReadingDao. Seskupená konstanta `kWizardCgmFreshness` má 30 minut.

**Výstup:** `Future<WizardCgmSample?>`; `null` pokud nic nenabídne průchozí vzorek.

**Postup a větve:** Jednou zachytí `cutoff` now-minus30min. Nejprve zkusí Dexcom.`lastReading`, pak LibreLinkUp.`lastReading` a nakonec await DAO.getLastReading; každý blok má samostatný catch a pokračuje. offer vybírá přísně nejnovější `at`. Vyzkouší DAO i pokud už má validní memory `best`, nevrací po první neprázdné službě.

**Vedlejší účinky:** Čte cache v paměti a může provést lokální DB dotaz v běžném provozu; při dokumentování se nic z toho nevykonalo. Nevynucuje poller, login, síťový refresh nebo synchronizaci.

**Chyby a meze:** Nemá timeout, vlastní owner/server filtr, výběr podle `sensorType` nebo shared source-priority selector. Bounded DAO.getLastReading filtruje jen isDeleted=`false`, timestamp desc a limit1; může jít i o jiný zdroj. Typ GlucoseReading je sdílený model uložený v mock_cgm_service.dart, nikoli důkaz použití mock generátoru.

**Volající a návaznosti:** `Widget` `_tick` a zjistiPripojeniCgm jako fallback po kontrole připojení, i u zvoleného Syai. Služby/DAO jsou zde jen bounded datové kontrakty, jejich celé algoritmy se neobnovují.

**Čas a souběh:** Cutoff vzniká před await, čas se při návratu znovu nečte. Pomalá DB může oddálit i již nalezený cache vzorek. Shodný timestamp zachová pořadí Dexcom→Libre→DB.

**Konkrétní příklad — NOT_EXECUTED:** Dexcom i Libre mají průchozí vzorek se stejným timestampem a DAO nenabídne novější.

**Očekávaný výsledek podle zdroje:** Zůstane Dexcom vzorek, protože offer nahrazuje jen přísně novějším časem. Přesto se DB pokus uskuteční, pokud je registrovaná.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

<a id="symbol-f997849013356475"></a>
## `defaultWizardCgmProbe.offer`

**ID:** `SYMBOL-f997849013356475` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_cgm_live_value.dart:169–175`.

```dart
void offer(DateTime? at, double? value) {
```

**Účel:** Posoudí jeden kandidát a případně jej uloží jako nejlepší.

**Vstupy a typy:** `DateTime`? `at` a `double`? `value`; closure zachycuje pevný `cutoff` a `best`.

**Výstup:** void, změna lokální `best` v nadřazené funkci.

**Postup a větve:** Null čas/hodnota nebo `value`<=0 znamená návrat. Čas po toLocal nesmí být před `cutoff`. Při dosud `null` `best` nebo `at`.isAfter(`best`.`at`) vytvoří `WizardCgmSample`. Při rovnosti nepřepíše.

**Vedlejší účinky:** Pouze lokální assignment a DTO alokace.

**Chyby a meze:** Přesně `cutoff` projde. Budoucí čas, NaN a kladné nekonečno nejsou explicitně odmítnuté; také není filtr source/owner. To není doklad výskytu takových dat.

**Volající a návaznosti:** Tři samostatné zdrojové bloky `defaultWizardCgmProbe`.

**Čas a souběh:** Čas porovnává proti stejnému `cutoff` pro celý `probe`; samo nečte now.

**Konkrétní příklad — NOT_EXECUTED:** Kandidát má kladnou konečnou hodnotu a timestamp přesně na `cutoff`.

**Očekávaný výsledek podle zdroje:** Není isBefore, proto je časově přijatelný; může se stát `best`, pokud chybí novější kandidát.

**Souvislosti:** [Technický tok](../../technika/pruvodce-cgm-volba-a-prvni-hodnota.md) · [Připojení CGM](pruvodce-pripojeni-cgm.md).

## Třídy, seskupená pole a nevolatelné deklarace

Každá z šesti tříd má vlastní kartu a mapu skutečných členů. Pole i typedef zůstávají pod skutečným vlastníkem; netvoří umělé callable identity.

| Třída | Vlastní členské karty |
|---|---|
| `CgmSourceStep` | [`CgmSourceStep.new`](#symbol-bc16f878593dabb9), [`CgmSourceStep.id`](#symbol-f9a57c51ae1de1a2), [`CgmSourceStep.title`](#symbol-2122d7e71b06279f), [`CgmSourceStep.build`](#symbol-839c154197d79901), [`CgmSourceStep.build.@buildWhen:1`](#symbol-47861729c965c1af), [`CgmSourceStep.build.@builder:1`](#symbol-15dc63c9334bc6de), [`CgmSourceStep.build.@builder:1.@onTap:1`](#symbol-f7938d24ab6df2b6), [`CgmSourceStep.build.@builder:1.@onTap:2`](#symbol-c68564888c8b2e26), [`CgmSourceStep.build.@builder:1.@onTap:3`](#symbol-683e10dbf03b88e3), [`CgmSourceStep.build.@builder:1.@onTap:4`](#symbol-81d70a79ec1fbb81) |
| `_ChoiceCard` | [`_ChoiceCard.new`](#symbol-a624f6305c9d3b15), [`_ChoiceCard.build`](#symbol-7e2ddfa166176b38) |
| `_SupplementNote` | [`_SupplementNote.new`](#symbol-83e65ccdde48d3d2), [`_SupplementNote.build`](#symbol-153ffa6ce592792f) |
| `WizardCgmSample` | [`WizardCgmSample.new`](#symbol-9a980cf08785460b) |
| `WizardCgmLiveValue` | [`WizardCgmLiveValue.new`](#symbol-418a04a099cfc137), [`WizardCgmLiveValue.createState`](#symbol-5efe9614dd7ad9cd) |
| `_WizardCgmLiveValueState` | [`_WizardCgmLiveValueState.initState`](#symbol-1066266068d40beb), [`_WizardCgmLiveValueState.initState.@periodic:1`](#symbol-0cf928adb456bedc), [`_WizardCgmLiveValueState.dispose`](#symbol-cd0dcf5bdb0b7fe5), [`_WizardCgmLiveValueState._tick`](#symbol-668971ff0c4be2bf), [`_WizardCgmLiveValueState._tick.@setState:1`](#symbol-3fea4b71ff8432e2), [`_WizardCgmLiveValueState._fmtTime`](#symbol-f84b31c20e420889), [`_WizardCgmLiveValueState.build`](#symbol-5753b497a654d659) |

`WizardCgmProbe = Future<WizardCgmSample?> Function()` je typ kontraktu widgetu, nikoli nová vykonávaná funkce. `kWizardCgmFreshness = Duration(minutes: 30)` je konstantní mez výchozího probe. Vlastní vložená probe tato výchozí pravidla automaticky nepřebírá.

## Ověření a meze

Výklad vznikl ručním čtením současných těl, signatur a omezených návazností. Historická RAW AST pole se zachovávají jako historie; nebyl spuštěn aplikační parser, analyzer, původní test ani výpočet s pacientskými daty. Další syntetické hranice rozepisuje technický tok.
