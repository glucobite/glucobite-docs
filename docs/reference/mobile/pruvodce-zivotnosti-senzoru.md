# Reference kroku životnosti senzoru v průvodci

[Technický tok](../../technika/pruvodce-zivotnosti-senzoru.md)

Celý vlastní 307řádkový modul má 34 původních deklarací: 4 třídy, 3 konstruktory, 3 gettery, 10 metod, 1 funkci a 13 callbacků. Každá má individuální osmipolový význam. Původní signatury zůstávají v JSON; čitelné prototypy vynechávají pouze komentáře a anotace. Služba session a navigační framework jsou přesně vymezené kontexty, nikoli nové vlastní celé moduly této reference. Metadata QA není aplikační případ.

<a id="symbol-a6e72ff603b0a1fc"></a>

## `SensorLifetimeStep`

**ID:** `SYMBOL-a6e72ff603b0a1fc` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:14–58` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
class SensorLifetimeStep
```

**Účel:** Nabízí nepovinný záznam očekávané životnosti senzoru v průvodci v2.

**Vstupy:** WizardCubit.sensorType a vlastní stavové tělo; SensorSessionService přes DI.

**Výstup:** WizardStep s ID sensor_lifetime a dvěma variantami těla.

**Postup:** BlocBuilder sleduje změnu sensorType; přesné empty/none zobrazí vysvětlení, ostatní hodnoty stavový formulář.

**Vedlejší účinky:** UI a delegované lokální přidání session.

**Chyby a meze:** Nevyvozuje fyzické připojení senzoru nebo klinicky správnou životnost z volby typu. Vlastní krok neodečítá zásoby a nevolá replaceSensor.

**Návaznosti:** buildWizardV2Steps mezi thresholds a rescue.

**Čas a souběh:** Default showFor zděděný true; krok zůstává v registry a jeho tělo se mění podle cubitu.

<a id="symbol-c7983265aac0d947"></a>

## `SensorLifetimeStep.new`

**ID:** `SYMBOL-c7983265aac0d947` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:31–31` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
const SensorLifetimeStep()
```

**Účel:** Vytvoří deklaraci kroku.

**Vstupy:** Žádné explicitní argumenty.

**Výstup:** Const SensorLifetimeStep.

**Postup:** Přímý konstruktor WizardStep.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Samo nečte službu nebo data.

**Návaznosti:** Registry v2.

**Čas a souběh:** Bez vlastního proměnného stavu.

<a id="symbol-7e82c001fcdca8dd"></a>

## `SensorLifetimeStep.id`

**ID:** `SYMBOL-7e82c001fcdca8dd` · **Druh:** `getter` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:33–34` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
String get id
```

**Účel:** Vrátí stabilní navigační identitu kroku.

**Vstupy:** Bez argumentů.

**Výstup:** String sensor_lifetime.

**Postup:** Konstantní getter.

**Vedlejší účinky:** Bez zápisu.

**Chyby a meze:** Není ID konkrétní SensorSession ani potvrzení dokončení.

**Návaznosti:** WizardController progress/lookup.

**Čas a souběh:** Progres používá stabilní ID; početní index není tato identita.

<a id="symbol-8f938b02fc64b146"></a>

## `SensorLifetimeStep.optional`

**ID:** `SYMBOL-8f938b02fc64b146` · **Druh:** `getter` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:36–37` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
bool get optional
```

**Účel:** Označí krok jako nepovinný.

**Vstupy:** Bez argumentů.

**Výstup:** Bool true.

**Postup:** Konstantní getter.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Tento modul neregistruje navigační bránu ani nevyžaduje založenou session pro další krok. Shell má vlastní pravidla dokončení.

**Návaznosti:** WizardController.firstOptionalIndex/canFinishHere.

**Čas a souběh:** Zůstává ve filtrovaném seznamu podle zděděného showFor.

<a id="symbol-68310dbe0bf68132"></a>

## `SensorLifetimeStep.title`

**ID:** `SYMBOL-68310dbe0bf68132` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:39–41` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
String title(BuildContext context)
```

**Účel:** Získá lokalizovaný titulek životnosti.

**Vstupy:** BuildContext s AppLocalizations.

**Výstup:** wizardV2SensorLifeTitle String.

**Postup:** L10n lookup s nenull assert.

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Není vlastní fallback pro chybějící lokalizaci.

**Návaznosti:** WizardStep interface; tělo opakuje stejný title klíč.

**Čas a souběh:** Synchronní podle contextu.

<a id="symbol-831e38ecfe477b3e"></a>

## `SensorLifetimeStep.build`

**ID:** `SYMBOL-831e38ecfe477b3e` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:43–57` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
Widget build(BuildContext context)
```

**Účel:** Váže obsah kroku na typ senzoru z cubitu.

**Vstupy:** BuildContext a WizardState.sensorType.

**Výstup:** BlocBuilder<WizardCubit,WizardState>.

**Postup:** buildWhen porovná pouze sensorType. Builder pro isEmpty nebo přesně none vrátí _NoSensorNote, jinak _SensorLifetimeBody.

**Vedlejší účinky:** Sledování cubit streamu a UI subtree.

**Chyby a meze:** Není trim/lowercase v UI rozhodnutí; NONE nebo okolní mezery jsou jiná hodnota. Nepodmiňuje zobrazení dostupností služby nebo skutečného zařízení.

**Návaznosti:** Shell step.build; poskytovatel WizardCubit ve WizardV2Page.

**Čas a souběh:** Různé změny ostatních state polí samy neprojdou buildWhen; první stav builder vykreslí bez porovnání.

<a id="symbol-525e57eb26694477"></a>

## `SensorLifetimeStep.build.@buildWhen:1`

**ID:** `SYMBOL-525e57eb26694477` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:49–49` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
(prev, curr)
```

**Stálá role callbacku:** `wizard.sensorLifetime.filter.sensorType`.

**Účel:** Pustí rebuild cubit části při změně typu.

**Vstupy:** Předchozí a nový WizardState.

**Výstup:** Bool prev.sensorType!=curr.sensorType.

**Postup:** Přesná rovnost String.

**Vedlejší účinky:** Filtr stream renderu.

**Chyby a meze:** Netrimuje, neověřuje službu, nezjišťuje fyzický senzor.

**Návaznosti:** BlocBuilder.buildWhen.

**Čas a souběh:** První render nemá toto porovnání; ostatní změny cubitu samy neprojdou.

<a id="symbol-62f16feb83c1fe0f"></a>

## `SensorLifetimeStep.build.@builder:1`

**ID:** `SYMBOL-62f16feb83c1fe0f` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:50–55` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
(context, state)
```

**Stálá role callbacku:** `wizard.sensorLifetime.render.bySensorType`.

**Účel:** Vybere poznámku nebo formulář.

**Vstupy:** Context se nepoužije; state.sensorType.

**Výstup:** _NoSensorNote nebo _SensorLifetimeBody.

**Postup:** Empty/přesně none→note;jinak body se stejným typem.

**Vedlejší účinky:** Widgetový subtree.

**Chyby a meze:** NONE nebo mezery nejsou přesné none. Žádná validace modelu.

**Návaznosti:** BlocBuilder.builder.

**Čas a souběh:** Přechod mezi widgetovými typy vytváří jiný State; stejný body typ může zachovat State.

<a id="symbol-8aeb73c9be4ea8b7"></a>

## `_NoSensorNote`

**ID:** `SYMBOL-8aeb73c9be4ea8b7` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:60–85` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
class _NoSensorNote
```

**Účel:** Vysvětlí možnost pokračovat bez vybraného zdroje.

**Vstupy:** Required String sensorType.

**Výstup:** StatelessWidget bez formuláře session.

**Postup:** Vykreslí titulek, CgmConnectSkip a optional text.

**Vedlejší účinky:** Jen UI.

**Chyby a meze:** Předané sensorType si ukládá, ale vlastní build jej nepoužívá. Nejde o zjištěnou dostupnost senzoru.

**Návaznosti:** SensorLifetimeStep builder empty/none větev.

**Čas a souběh:** Bez asynchronní služby nebo ukládání.

<a id="symbol-8903f81db770abcf"></a>

## `_NoSensorNote.new`

**ID:** `SYMBOL-8903f81db770abcf` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:61–61` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
const _NoSensorNote({required this.sensorType})
```

**Účel:** Přijme deklarovaný typ do vysvětlujícího widgetu.

**Vstupy:** Required this.sensorType.

**Výstup:** Const _NoSensorNote.

**Postup:** Přímé přiřazení final String.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Nevaliduje text; pole není v build použito.

**Návaznosti:** SensorLifetimeStep.build builder.

**Čas a souběh:** Snapshot původního WizardState.

<a id="symbol-67ef397e3f173db6"></a>

## `_NoSensorNote.build`

**ID:** `SYMBOL-67ef397e3f173db6` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:65–84` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí vysvětlení a nepovinnost.

**Vstupy:** Context/l10n a Theme.textTheme.

**Výstup:** Column s title a WizardHowItWorksCard.

**Postup:** Použije wizardV2SensorLifeTitle, wizardV2CgmConnectSkip a wizardV2SensorLifeOptional.

**Vedlejší účinky:** Widgety bez I/O.

**Chyby a meze:** Text připojení je produktový návod, nikoli proběhlá integrace. sensorType pole není čtené.

**Návaznosti:** Flutter pro _NoSensorNote.

**Čas a souběh:** Nemá timer ani vlastní obnovu.

<a id="symbol-244f92ac79aae161"></a>

## `_SensorLifetimeBody`

**ID:** `SYMBOL-244f92ac79aae161` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:87–94` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
class _SensorLifetimeBody
```

**Účel:** Poskytuje formulář nebo nález existující session pro dodaný typ.

**Vstupy:** Required String sensorType.

**Výstup:** StatefulWidget.

**Postup:** createState vytvoří lokální stav času/dnů a async load.

**Vedlejší účinky:** UI lifecycle.

**Chyby a meze:** Není přímé ovládání fyzického senzoru.

**Návaznosti:** SensorLifetimeStep builder pro ostatní než přesně empty/none.

**Čas a souběh:** Při změně stejného widgetového typu State dostane didUpdateWidget.

<a id="symbol-f8d75600a9ffea64"></a>

## `_SensorLifetimeBody.new`

**ID:** `SYMBOL-f8d75600a9ffea64` · **Druh:** `constructor` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:88–88` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
const _SensorLifetimeBody({required this.sensorType})
```

**Účel:** Předá typ senzoru stavovému formuláři.

**Vstupy:** Required this.sensorType.

**Výstup:** Const _SensorLifetimeBody.

**Postup:** Přímé přiřazení final pole.

**Vedlejší účinky:** Pouze konstrukce.

**Chyby a meze:** Neověřuje whitelist, family nebo dostupnost služby.

**Návaznosti:** SensorLifetimeStep.build builder.

**Čas a souběh:** Hodnota se může měnit přes nový widget a didUpdateWidget.

<a id="symbol-4c8abdc310edc04a"></a>

## `_SensorLifetimeBody.createState`

**ID:** `SYMBOL-4c8abdc310edc04a` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:92–93` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
State<_SensorLifetimeBody> createState()
```

**Účel:** Vytvoří lokální stav životnosti.

**Vstupy:** Widget instance.

**Výstup:** Nový _SensorLifetimeBodyState.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Vznik počátečního now a bool polí.

**Chyby a meze:** Není potvrzení session nebo serveru.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** _startedAt vzniká jednou při konstrukci State.

<a id="symbol-29c804afa57875b3"></a>

## `_SensorLifetimeBodyState`

**ID:** `SYMBOL-29c804afa57875b3` · **Druh:** `class` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:96–300` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
class _SensorLifetimeBodyState
```

**Účel:** Drží čas nasazení, dny, UI výsledek a nalezenou session.

**Vstupy:** StartedAt=now; days late; busy/saved/failed=false, existing=null, loading=true.

**Výstup:** Formulář nebo karta existující session.

**Postup:** Init nastaví default a load; změna sensorType nastaví jen dny a spustí další load. Save zavolá addSensor a po návratu load.

**Vedlejší účinky:** State, datumové dialogy a callee persistence.

**Chyby a meze:** Bez společné generace/pořadí load, identity účtu, timeru nebo subscription revision. Source změna neresetuje startedAt/saved/failed/existing/loading. UI ochrana proti duplicitě je jen dříve načtený nález.

**Návaznosti:** _SensorLifetimeBody.createState a vlastní callbacky.

**Čas a souběh:** Staré pozdě dokončené načtení může přepsat novější typ; nový body State při návratu z none má nový now.

<a id="symbol-5e53906376d18ddf"></a>

## `_SensorLifetimeBodyState._service`

**ID:** `SYMBOL-5e53906376d18ddf` · **Druh:** `getter` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:107–110` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
SensorSessionService? get _service
```

**Účel:** Získá optional registrovanou session službu.

**Vstupy:** GetIt registrace SensorSessionService.

**Výstup:** Instance služby nebo null.

**Postup:** isRegistered podmíní lookup.

**Vedlejší účinky:** DI čtení.

**Chyby a meze:** Null není offline stav a nevytváří náhradní službu. Save bez služby tiše skončí, tlačítko nemá zvláštní disable pro null.

**Návaznosti:** _load a _save.

**Čas a souběh:** Synchronní lookup, není snapshot účtu nebo dostupnosti HTTP.

<a id="symbol-bf198d527edeeef6"></a>

## `_SensorLifetimeBodyState.initState`

**ID:** `SYMBOL-bf198d527edeeef6` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:112–117` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
void initState()
```

**Účel:** Připraví dny a zahájí načtení aktivní session.

**Vstupy:** Widget.sensorType a dříve inicializovaný startedAt.

**Výstup:** void.

**Postup:** super; defaultDurationFor(sensorType); unawaited(_load()).

**Vedlejší účinky:** State a async čtení služby.

**Chyby a meze:** Default je tabulka aplikace, nikoli ověření výrobce; unawaited není catch.

**Návaznosti:** Flutter lifecycle.

**Čas a souběh:** Loading je z počátečního pole true; žádný timer pro odpočet se nezaloží.

<a id="symbol-f1fd001740fa948b"></a>

## `_SensorLifetimeBodyState.didUpdateWidget`

**ID:** `SYMBOL-f1fd001740fa948b` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:119–127` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
void didUpdateWidget(_SensorLifetimeBody oldWidget)
```

**Účel:** Reaguje na přesnou změnu typu senzoru.

**Vstupy:** OldWidget a nový widget.sensorType.

**Výstup:** void.

**Postup:** super; při nerovnosti nastaví default dní a bez await spustí _load.

**Vedlejší účinky:** Změna dní a další čtení.

**Chyby a meze:** Neresetuje loading/existing/startedAt/saved/failed; nemá generation token nebo cancel starého čtení.

**Návaznosti:** Flutter při změně konfigurace téhož body State.

**Čas a souběh:** Nové načtení může běžet souběžně se starým load nebo save; samotný lifecycle připraví nový build.

<a id="symbol-289c4cbba4daccf3"></a>

## `_SensorLifetimeBodyState._load`

**ID:** `SYMBOL-289c4cbba4daccf3` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:129–149` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
Future<void> _load()
```

**Účel:** Najde aktivní session pro rodinu nebo obecně nejnovější.

**Vstupy:** Optional service a widget.sensorType.

**Výstup:** Future\<void>; při mounted existing/loading.

**Postup:** Null služba jen ukončí loading. Jinak familyOf; null rodina→getCurrent, známá→activeForFamily; catch loguje a ponechá existing null; mounted commit.

**Vedlejší účinky:** Lokální prefs přes callee, State.

**Chyby a meze:** Active znamená endedAt=null, zahrnuje prošlou životnost. Známá rodina přijímá také fallback neznámého typu; nález není důkaz živých dat. Read failure může v callee vypadat jako prázdný seznam.

**Návaznosti:** initState, didUpdateWidget a po úspěšném addSensor.

**Čas a souběh:** Nemá loading=true na opakování ani kontrolu stále stejného sensorType/pořadí výsledků; mounted chrání pouze životnost commit.

<a id="symbol-53df14508610238c"></a>

## `_SensorLifetimeBodyState._load.@setState:1`

**ID:** `SYMBOL-53df14508610238c` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:132–132` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.load.noService`.

**Účel:** Ukončí počáteční loading bez služby.

**Vstupy:** Loading field.

**Výstup:** false; návrat přiřazení se ignoruje.

**Postup:** _loading=false.

**Vedlejší účinky:** State/rebuild.

**Chyby a meze:** Existing se tím nevymaže;návrat rodiče má mounted guard.

**Návaznosti:** _load null service větev.

**Čas a souběh:** Synchronní.

<a id="symbol-4efce0175c129aab"></a>

## `_SensorLifetimeBodyState._load.@setState:2`

**ID:** `SYMBOL-4efce0175c129aab` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:145–148` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.load.commitExisting`.

**Účel:** Převezme dokončený výsledek session čtení.

**Vstupy:** Nullable existing z rodiče.

**Výstup:** void.

**Postup:** _existing=existing;_loading=false.

**Vedlejší účinky:** State/rebuild.

**Chyby a meze:** Mounted guard neověří typ/pořadí výsledku. Null může znamenat chybějící záznam nebo selhané čtení.

**Návaznosti:** _load po try/catch.

**Čas a souběh:** Starší dokončený Future může přepsat novější výsledek.

<a id="symbol-80bfd42660ac22a7"></a>

## `_SensorLifetimeBodyState._pickStart`

**ID:** `SYMBOL-80bfd42660ac22a7` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:151–175` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
Future<void> _pickStart()
```

**Účel:** Vybere datum a čas a omezí budoucnost na zachycené now.

**Vstupy:** StartedAt a jednou načtené now; nullable date/time výsledky dialogů.

**Výstup:** Future\<void>; může přepsat startedAt.

**Postup:** Datepicker initial startedAt, first now−30d, last now. Null date/mounted guard. Timepicker initial z aktuálního startedAt; po něm mounted guard; null time použije původní hodinu/minutu; picked>zachycené now se clampuje.

**Vedlejší účinky:** Dva modální dialogy a State.

**Chyby a meze:** Zrušení časového pickeru nezruší zvolené datum; může použít starý čas.30d a budoucí clamp jsou technické UI meze, ne klinické hranice.

**Návaznosti:** Datumové tlačítko při !busy.

**Čas a souběh:** Now je před oběma await a po nich se neobnovuje; obě mounted kontroly jsou skutečně přítomné. Žádný picker busy/request-order guard.

<a id="ui-19c7eda601bd2f15"></a>
**Otevření dialogu `UI-19c7eda601bd2f15`** (`showDatePicker`, `sensor_lifetime_step.dart:153`, vlastník `_SensorLifetimeBodyState._pickStart`): První krok výběru nasazení senzoru v průvodci: `showDatePicker` od 30 dní zpět do dneška, výchozí je rozpracovaný začátek. Zrušení skončí bez změny.

<a id="ui-b1ef482ef1fe7fdc"></a>
**Otevření dialogu `UI-b1ef482ef1fe7fdc`** (`showTimePicker`, `sensor_lifetime_step.dart:161`, vlastník `_SensorLifetimeBodyState._pickStart`): Druhý krok: `showTimePicker` s výchozím časem začátku. Zrušení času ponechá původní hodinu a minutu. Budoucí okamžik se ořízne na teď a uloží jen do stavu kroku, zápis dělá až `_save`.

<a id="symbol-9dc1d8cab5612537"></a>

## `_SensorLifetimeBodyState._pickStart.@setState:1`

**ID:** `SYMBOL-9dc1d8cab5612537` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:174–174` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.start.commitDateTime`.

**Účel:** Uloží vybraný čas nebo zachycené now.

**Vstupy:** Picked a now z rodiče.

**Výstup:** Přiřazený DateTime; návrat ignorován.

**Postup:** picked.isAfter(now)?now:picked.

**Vedlejší účinky:** State/rebuild.

**Chyby a meze:** Není klinická mez; now nebylo po čekání obnoveno. Rodič má mounted guard.

**Návaznosti:** _pickStart po dvou dialogových krocích.

**Čas a souběh:** Striktně budoucí picked se srazí;rovnost zůstane.

<a id="symbol-110d974ff5731c34"></a>

## `_SensorLifetimeBodyState._save`

**ID:** `SYMBOL-110d974ff5731c34` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:177–199` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
Future<void> _save()
```

**Účel:** Požádá o lokální přidání další session a načte výsledek.

**Vstupy:** Optional service, startedAt, days a aktuální sensorType.

**Výstup:** Future\<void>; flagy saved/failed/busy.

**Postup:** Null služba return; set busy=true/failed=false; await addSensor; mounted saved=true; await _load; catch log/mounted failed=true;finally mounted busy=false.

**Vedlejší účinky:** Delegovaný lokální zápis a síťový push spuštěný bez await v callee; UI.

**Chyby a meze:** Nemá vlastní ifbusy/existing recheck nebo atomickou deduplikaci. AddSensor neukončí staré session a neodečítá zásoby. Návrat není serverový ACK; prefs bool není durable potvrzení. Saved se na začátku neresetuje.

**Návaznosti:** Save tlačítko při !busy.

**Čas a souběh:** Payload argumenty se předají před await; změna typu během čekání může pozdější UI výsledek vztáhnout k jinému widgetu. Dispose nezruší add;finally po dispose State nemění.

<a id="symbol-f7aef5757ae0b711"></a>

## `_SensorLifetimeBodyState._save.@setState:1`

**ID:** `SYMBOL-f7aef5757ae0b711` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:180–183` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.save.begin`.

**Účel:** Označí začátek pokusu.

**Vstupy:** Busy/failed fields.

**Výstup:** void.

**Postup:** _busy=true;_failed=false.

**Vedlejší účinky:** State/rebuild vypne ovladače.

**Chyby a meze:** Neresetuje saved a není atomický guard proti druhému přímému volání.

**Návaznosti:** _save po získání nenull služby.

**Čas a souběh:** Před prvním addSensor await.

<a id="symbol-80286607429e2bb5"></a>

## `_SensorLifetimeBodyState._save.@setState:2`

**ID:** `SYMBOL-80286607429e2bb5` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:191–191` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.save.markSaved`.

**Účel:** Označí návrat addSensor jako uložený pokus.

**Vstupy:** Saved field.

**Výstup:** true; návrat ignorován.

**Postup:** _saved=true.

**Vedlejší účinky:** State/rebuild.

**Chyby a meze:** Není serverový ACK;rodič mounted guard neověří stále stejný typ.

**Návaznosti:** _save po addSensor.

**Čas a souběh:** Před následným _load.

<a id="symbol-33a7bef02c0a5e4a"></a>

## `_SensorLifetimeBodyState._save.@setState:3`

**ID:** `SYMBOL-33a7bef02c0a5e4a` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:195–195` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.save.markFailed`.

**Účel:** Zobrazí chybu zachyceného save toku.

**Vstupy:** Failed field.

**Výstup:** true.

**Postup:** _failed=true.

**Vedlejší účinky:** State/rebuild.

**Chyby a meze:** Nevrací dřívější zápis služby ani neresetuje saved.

**Návaznosti:** _save catch při mounted.

**Čas a souběh:** Může nastat i po dřívějším dílčím účinku;nejde o nový incident.

<a id="symbol-cb29b6ab1ec54db8"></a>

## `_SensorLifetimeBodyState._save.@setState:4`

**ID:** `SYMBOL-cb29b6ab1ec54db8` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:197–197` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.save.finish`.

**Účel:** Uvolní busy po skončení pokusu.

**Vstupy:** Busy field.

**Výstup:** false.

**Postup:** _busy=false.

**Vedlejší účinky:** State/rebuild.

**Chyby a meze:** Rodič finally kontroluje mounted;nezruší již provedený nebo běžící callee efekt.

**Návaznosti:** _save finally.

**Čas a souběh:** Po success/catch i při earlyreturn v try, pokud State zůstal mounted.

<a id="symbol-6689b3605e65864b"></a>

## `_SensorLifetimeBodyState.build`

**ID:** `SYMBOL-6689b3605e65864b` · **Druh:** `method` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:201–299` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí loading, existující session nebo formulář založení.

**Vstupy:** l10n!, Theme, existing/loading/busy/saved/failed, čas a dny.

**Výstup:** Column s edukací, jednou ze tří větví a optional textem.

**Postup:** Loading má přednost; existující karta title podle saved a subtitle endsText(evaluate(existing));jinak datum,1..30 slider a save, případná chyba. Busy vypne datum/slider/save.

**Vedlejší účinky:** Jen widgety a callbacky.

**Chyby a meze:** Existující overdue session formulář stále potlačí. Karta není automatický důkaz fyzické životnosti nebo notifikace. Slider clampuje thumb, label/rawdays nepřepíše.

**Návaznosti:** Flutter pro _SensorLifetimeBodyState.

**Čas a souběh:** Evaluate bere čerstvý now jen při build, bez vlastního timeru/revision listeneru; UI není průběžný potvrzený odpočet po každé změně služby.

<a id="symbol-3d158737ac64c32f"></a>

## `_SensorLifetimeBodyState.build.@callback:1`

**ID:** `SYMBOL-3d158737ac64c32f` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:243–243` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.start.openPickers`.

**Účel:** Otevře výběr času nasazení.

**Vstupy:** Stisk data při !busy.

**Výstup:** void přes unawaited.

**Postup:** _pickStart().

**Vedlejší účinky:** Modální dialogy.

**Chyby a meze:** Callback nepřidává catch nebo vlastní busy,nejde o zápis session.

**Návaznosti:** OutlinedButton datum.

**Čas a souběh:** Dostupnost se určuje při build.

<a id="symbol-a08a16cd480184a8"></a>

## `_SensorLifetimeBodyState.build.@callback:2`

**ID:** `SYMBOL-a08a16cd480184a8` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:273–273` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
(v)
```

**Stálá role callbacku:** `wizard.sensorLifetime.days.preview`.

**Účel:** Převezme celé dny z posuvníku.

**Vstupy:** double v z UI1..30.

**Výstup:** void přes setState.

**Postup:** v.round přiřadí days.

**Vedlejší účinky:** Pouze UI.

**Chyby a meze:** Žádná persistence nebo klinické ověření;thumb clamp neopravuje starý field sám.

**Návaznosti:** Slider.onChanged při !busy.

**Čas a souběh:** Synchronní,po dni;save je samostatná akce.

<a id="symbol-b4bccd490b8de7e0"></a>

## `_SensorLifetimeBodyState.build.@callback:2.@setState:1`

**ID:** `SYMBOL-b4bccd490b8de7e0` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:273–273` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.days.assign`.

**Účel:** Přiřadí zaokrouhlený počet dní.

**Vstupy:** Zachycené double v.

**Výstup:** Int; návrat ignorován.

**Postup:** _days=v.round().

**Vedlejší účinky:** State/rebuild.

**Chyby a meze:** Nevolá službu ani nevytváří notifikaci.

**Návaznosti:** Vnější slider callback.

**Čas a souběh:** Synchronní.

<a id="symbol-4c46ecd6153b3b36"></a>

## `_SensorLifetimeBodyState.build.@callback:3`

**ID:** `SYMBOL-4c46ecd6153b3b36` · **Druh:** `callback` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:277–277` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
()
```

**Stálá role callbacku:** `wizard.sensorLifetime.save.request`.

**Účel:** Zahájí zápis další session.

**Vstupy:** Stisk při !busy.

**Výstup:** void přes unawaited.

**Postup:** _save().

**Vedlejší účinky:** Delegované lokální I/O a UI.

**Chyby a meze:** Není vlastní potvrzení serveru nebo konečnosti fyzické životnosti;catch je uvnitř _save.

**Návaznosti:** FilledButton Zaznamenat senzor.

**Čas a souběh:** UI disable podle dříve vykresleného busy;není vlastní reentrance kontrola metody.

<a id="symbol-9832c473983df95f"></a>

## `_fmtDateTime`

**ID:** `SYMBOL-9832c473983df95f` · **Druh:** `function` · **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/sensor_lifetime_step.dart:302–307` · **SHA256:** `bc347f7bb6ffd792ef1c2c0131c9c133b58b32eadc60336ccc55c69529e8d626`.

```dart
String _fmtDateTime(DateTime dt)
```

**Účel:** Formátuje lokální datum a hodinu nasazení.

**Vstupy:** DateTime dt.

**Výstup:** String den. měsíc. HH:mm.

**Postup:** toLocal; hour/minute padLeft2; den/měsíc bez roku.

**Vedlejší účinky:** Pouze text.

**Chyby a meze:** Není locale formát ani UTC převod pro zápis; nezobrazuje rok, sekundy nebo zónu.

**Návaznosti:** Datumové tlačítko body build.

**Čas a souběh:** Synchronní render; nemění původní DateTime.
