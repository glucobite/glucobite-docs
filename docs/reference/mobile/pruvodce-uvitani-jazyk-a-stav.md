# Uvítání, volba jazyka a stav průvodce — 18 aktivních jednotek

[Reference](../README.md) · [Technický výklad](../../technika/pruvodce-uvitani-jazyk-a-stav.md) · [Přijaté tělo uvítání a návrat účtu](stavove-texty-a-pruvodce.md) · [Přijaté zjišťování a shrnutí](pruvodce-shrnuti.md) · [První spuštění](../../uzivatel/prvni-spusteni.md)

Uvítání je popis prvního kroku průvodce. Jazyková část předává volbu stávajícímu setteru; stav checklistu je datový snapshot odlišený od jeho načítání a zobrazení. Volba senzoru není důkaz připojení, neznámý flag není kladný výsledek a informační hint není navigační brána ani ověření alarmu.

Reference obsahuje 18 aktivních vlastních jednotek. Samostatně popsané tělo uvítání, návratový pruh a načítání checklistu jsou propojené odkazy; jejich podrobná logika a původní rozsah ověření zůstávají v příslušných kapitolách. Jedna stará inventární identita už nemá aktuální callback pod původním rodičem a je na konci výslovně odlišená jako historie. Příklady aktivních jednotek jsou syntetické **NOT_EXECUTED**, bez aplikace, locale instalace nebo systémové sondy.

## Aktivní jednotky

- [`WelcomeStep`](#symbol-4f96b4df42653ad6).
- [`WelcomeStep.new`](#symbol-87326a77cf38daf9).
- [`WelcomeStep.id`](#symbol-c951831ac45de29e).
- [`WelcomeStep.title`](#symbol-519a9e561c1cf89f).
- [`_LanguagePicker`](#symbol-97af20da560ff640).
- [`_LanguagePicker.new`](#symbol-3fbe129d38f1bd74).
- [`_LanguagePicker.build`](#symbol-0160621b1c57438c).
- [`_LanguagePicker.build.@buildWhen:1`](#symbol-b179b2d357862e5a).
- [`_LanguagePicker.build.@builder:1`](#symbol-2cea2abfedb4f526).
- [`_LanguagePicker.build.@builder:1.@any:1`](#symbol-5d9ddeb38f417247).
- [`_LanguagePicker.build.@builder:1.@onSelectionChanged:1`](#symbol-4d8252ca1099613f).
- [`WizardSetupStatus`](#symbol-0a29589e2fa1ed79).
- [`WizardSetupStatus.new`](#symbol-8de41c8e65363270).
- [`WizardSetupStatus.cgmChosen`](#symbol-d558a90b21fcc173).
- [`WizardSetupStatus.hasWarnings`](#symbol-5d3cd68cb1c67b51).
- [`_icrPresent`](#symbol-81be43306918487f).
- [`_sourceConnected`](#symbol-77f5954d982cbf45).
- [`_probe`](#symbol-91321999a422adf5).

<a id="symbol-4f96b4df42653ad6"></a>
### `WelcomeStep`

**ID:** `SYMBOL-4f96b4df42653ad6` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:24`–`78`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
class WelcomeStep extends WizardStep
```

**Účel:** Definuje uvítací krok průvodce v2 a jeho jazykovou volbu.

**Vstupy:** Kontrakt WizardStep, vlastní const constructor/id/title a samostatně popsaný build.

**Výsledek:** Popis kroku welcome; ne samostatný navigační controller.

**Postup a invarianty:** Dědí optional=false a showFor=true. Vlastní id a title doplňují samostatně popsané tělo build s bannerem, jazykem a vzdělávacími kartami; podrobnosti jednotlivých částí mají samostatnou referenci.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Povinná prezentace není požadavek vyplnit hodnotu nebo automatická zkouška alarmů. Skladba třídy sama nenačítá profil; to vlastní banner.

**Volající a návaznosti:** První položka buildWizardV2Steps; shell používá WizardStep rozhraní a vlastní navigaci.

**Čas a souběh:** Objekt nedrží stav postupu ani nesleduje čas; uložené stable ID řeší controller.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické vytvoření WelcomeStep neurčí dokončený průvodce; pouze poskytne metadata pro shell a zůstává v povinném bloku.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-87326a77cf38daf9"></a>
### `WelcomeStep.new`

**ID:** `SYMBOL-87326a77cf38daf9` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:25`–`25`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
const WelcomeStep();
```

**Účel:** Vytvoří bezstavový popis uvítacího kroku.

**Vstupy:** Žádné parametry; implicitní volání const WizardStep.

**Výsledek:** Const-capable WelcomeStep.

**Postup a invarianty:** Neukládá profil, locale nebo postup a nespouští build.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Bez vlastní validace a I/O; dostupnost lokalizací se řeší až při title/build.

**Volající a návaznosti:** buildWizardV2Steps vytváří const instanci.

**Čas a souběh:** Bez listeneru nebo timeru.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická const instance vytvořená před volbou jazyka nefixuje nadpis; title jej získává z pozdějšího contextu.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-c951831ac45de29e"></a>
### `WelcomeStep.id`

**ID:** `SYMBOL-c951831ac45de29e` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:28`–`28`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
String get id;
```

**Účel:** Vrátí stabilní identitu uvítacího kroku.

**Vstupy:** Bez argumentů.

**Výsledek:** String welcome.

**Postup a invarianty:** Přímý návrat literálu; není odvozený z indexu, jazyka nebo verze aplikace.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Getter sám neověřuje uložený postup ani dokončení; změnu identity nelze chápat jako pouhé přejmenování popisku.

**Volající a návaznosti:** WizardStep registry/controller a shell; scoped framework používá id i pro obnovu.

**Čas a souběh:** Bez I/O a časového stavu.

**Konkrétní příklad — NOT_EXECUTED:** Po syntetické změně jazyka z cs na en zůstává id welcome; nemění se na anglický nadpis.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-519a9e561c1cf89f"></a>
### `WelcomeStep.title`

**ID:** `SYMBOL-519a9e561c1cf89f` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:31`–`32`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
String title(BuildContext context);
```

**Účel:** Vrátí lokalizovaný nadpis uvítání pro shell.

**Vstupy:** BuildContext s dostupnou AppLocalizations.

**Výsledek:** String wizardV2WelcomeTitle v jazyce contextu.

**Postup a invarianty:** Volá AppLocalizations.of(context)! a čte getter; nejde o getter bez parametrů, ale metodu rozhraní WizardStep.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Non-null assertion nemá českou fallback větev. Chybějící lokalizace může selhat; metoda sama je neinstaluje.

**Volající a návaznosti:** Wizard shell vyžaduje title(context); samostatně popsaný build si bere svůj nadpis samostatně.

**Čas a souběh:** Synchronně podle kontextu, nepersistuje jazyk.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický český context dává Vítejte v GlucoBite 👋, anglický Welcome to GlucoBite; id kroku zůstává stejné.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-97af20da560ff640"></a>
### `_LanguagePicker`

**ID:** `SYMBOL-97af20da560ff640` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:171`–`215`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
class _LanguagePicker extends StatelessWidget
```

**Účel:** Sdružuje tři jazykové volby uvítání a vazbu na WizardCubit.

**Vstupy:** Statická const list recordů code/label: cs Čeština, sk Slovenčina, en English; kontext lokalizace, tématu a BlocProvider.

**Výsledek:** StatelessWidget s vlastním build a čtyřmi callbacky.

**Postup a invarianty:** Každý popisek je v příslušném jazyce, pořadí cs/sk/en je lokální konstanta. Nejde o stažení nebo instalaci dalších jazyků.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Chybějící localization/BlocProvider nemá vlastní fallback. Zobrazený náhradní výběr cs sám neopravuje uložené nebo bloc language.

**Volající a návaznosti:** Samostatně popsaný WelcomeStep.build vloží const _LanguagePicker.

**Čas a souběh:** Neobsahuje cache, timer nebo vlastní dispose; BlocBuilder spravuje odběr.

**Seskupená pole a deklarace:**

- `_languages`: `List<({String code, String label})>`. Neměnný lokální seznam voleb; není vzdálený katalog nebo další vlastní callable.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický neznámý state.language=zz ukáže segment Čeština, ale sám nezapíše cs do stavu nebo úložiště.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-3fbe129d38f1bd74"></a>
### `_LanguagePicker.new`

**ID:** `SYMBOL-3fbe129d38f1bd74` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:172`–`172`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
const _LanguagePicker();
```

**Účel:** Vytvoří jazykový widget bez vlastních vstupních hodnot.

**Vstupy:** Žádné parametry, nepřijímá key nebo předvybraný jazyk.

**Výsledek:** Const-capable _LanguagePicker.

**Postup a invarianty:** Nepřidává stav, listener nebo kopii seznamu jazyků.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Contextové závislosti jsou až v build; konstruktor je neověřuje.

**Volající a návaznosti:** WelcomeStep.build vytváří const instanci.

**Čas a souběh:** Const nebrání rebuild podle stavu nebo lokalizací.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická const instance může později označit English, když WizardState.language obsahuje en.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-0160621b1c57438c"></a>
### `_LanguagePicker.build`

**ID:** `SYMBOL-0160621b1c57438c` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:181`–`214`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
Widget build(BuildContext context);
```

**Účel:** Vytvoří BlocBuilder pro selektor jazyka.

**Vstupy:** BuildContext s lokalizací/tématem a WizardCubit; final l10n a textTheme se čtou před vytvořením BlocBuilder.

**Výsledek:** `BlocBuilder<WizardCubit, WizardState>` s buildWhen a builder.

**Postup a invarianty:** BuildWhen posuzuje jen změnu state.language; builder vezme cubit z context.read. Sám nevolá setter nebo síť.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** AppLocalizations.of(context)! vyžaduje delegáty, BlocBuilder/context.read vyžaduje provider. Výjimky se zde nechytají.

**Volající a návaznosti:** Flutter pro _LanguagePicker; vnější app locale se předává přes AppSettingsNotifier do MaterialApp.

**Čas a souběh:** State-language rebuild je oddělený od vnější změny lokalizačního kontextu; bez timeru a profilových dotazů.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická změna pouze sensorType při stejném language nedá true buildWhen; nevypovídá to o nové volbě jazyka.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-b179b2d357862e5a"></a>
### `_LanguagePicker.build.@buildWhen:1`

**ID:** `SYMBOL-b179b2d357862e5a` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:185`–`185`.

**Očekávané kontextové rozhraní callbacku; přesný inferred typ arrow výrazu se netvrdí:**

```dart
bool Function(WizardState previous, WizardState current)
```

**Účel:** Vybere změny bloc stavu, které mají přestavět jazykovou část.

**Vstupy:** Očekávaný bool Function(WizardState previous, WizardState current).

**Výsledek:** True právě při previous.language != current.language.

**Postup a invarianty:** Porovnává pouze řetězcové pole language; ostatní pole ignoruje.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Neověřuje podporu kódu ani bezpečnost stavu; buildWhen není doménová brána.

**Volající a návaznosti:** BlocBuilder v _LanguagePicker.build.

**Čas a souběh:** Synchronní predikát na změnu stavu, ne debouncing nebo čekání na persistenci.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické cs→en vrátí true; cs→cs s jiným ICR vrátí false.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-2cea2abfedb4f526"></a>
### `_LanguagePicker.build.@builder:1`

**ID:** `SYMBOL-2cea2abfedb4f526` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:186`–`212`.

**Očekávané kontextové rozhraní callbacku; přesný inferred typ arrow výrazu se netvrdí:**

```dart
Widget Function(BuildContext context, WizardState state)
```

**Účel:** Vykreslí popisek, segmenty a vysvětlení volby.

**Vstupy:** Očekávaný Widget Function(BuildContext context, WizardState state), uzavřené l10n/textTheme a static _languages.

**Výsledek:** Column s wizardLanguageLabel, `SegmentedButton<String>` a wizardV2LanguageHow.

**Postup a invarianty:** Segmenty vytvoří z recordů. Selected je jednoprvková množina: známé state.language, jinak cs. showSelectedIcon=false; první/poslední odsazení 8/6. Setter volá jen callback změny, nikoli samotný build.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Záloha cs opravuje pouze zobrazenou selected množinu. Bez vlastního error panelu, busy stavu nebo kontroly výsledku zápisu.

**Volající a návaznosti:** BlocBuilder builder jazykové části.

**Čas a souběh:** Používá aktuální state při přestavbě; sám nečeká na Future nastavení jazyka.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický state.language=zz zobrazí selected={cs}; explicitní uživatelská volba sk je teprve cesta k setteru.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-5d9ddeb38f417247"></a>
### `_LanguagePicker.build.@builder:1.@any:1`

**ID:** `SYMBOL-5d9ddeb38f417247` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:201`–`201`.

**Očekávané kontextové rozhraní callbacku; přesný inferred typ arrow výrazu se netvrdí:**

```dart
bool Function(({String code, String label}) language)
```

**Účel:** Testuje, zda jeden podporovaný record odpovídá současnému kódu.

**Vstupy:** Očekávaný bool Function(({String code, String label}) language); uzavřený state.language.

**Výsledek:** Bool z rovnosti language.code == state.language.

**Postup a invarianty:** Přesné case-sensitive porovnání code; label nerozhoduje a kód se netrimuje.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Neznámý nebo jinak velký kód neprojde, žádný zápis nebo normalizace.

**Volající a návaznosti:** Iterable.any pro sestavení selected v builderu.

**Čas a souběh:** Synchronní krátké hledání ve třech const recordech.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický kód EN neodpovídá recordu en; výsledné any nad seznamem může vést k zobrazovací záloze cs.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-4d8252ca1099613f"></a>
### `_LanguagePicker.build.@builder:1.@onSelectionChanged:1`

**ID:** `SYMBOL-4d8252ca1099613f` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:206`–`206`.

**Očekávané kontextové rozhraní callbacku; přesný inferred typ arrow výrazu se netvrdí:**

```dart
void Function(Set<String> selected)
```

**Účel:** Předá vybraný jazyk existujícímu setteru.

**Vstupy:** Cílové rozhraní Flutter `void Function(Set<String> selected)`; zdroj bere selected.first a volá cubit.setLanguage.

**Výsledek:** Cílový callback je void. Delegovaný setter vrací `Future<void>`, kterou tato UI vazba neawaituje; přesný inferred typ arrow výrazu se netvrdí.

**Postup a invarianty:** Vezme první prvek množiny bez vlastní validace. Normální SegmentedButton má default multiSelectionEnabled=false a emptySelectionAllowed=false. Cubit emituje state před čekáním na notifier/persistenci.

**Vedlejší účinky:** Deleguje změnu bloc stavu, app locale a perzistentní zápis přes stávající setter; sám nevolá HTTP nebo locale instalaci.

**Chyby a meze:** Přímá prázdná množina může selhat na first; běžné UI ji defaultně nenabízí. Bez catch, rollbacku nebo oznámení neúspěchu zápisu v tomto callbacku.

**Volající a návaznosti:** `SegmentedButton<String>`.onSelectionChanged.

**Čas a souběh:** Výběr v bloc RAM je před dokončením zápisu. Notifier přiřadí locale, awaituje UserSettingsService.setLanguage a až potom notifyListeners; žádná lokální serializace více voleb.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická volba {en} předá en setteru. Pokud pozdější persistování selže, tento callback nevrátí předchozí jazyk automaticky.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-0a29589e2fa1ed79"></a>
### `WizardSetupStatus`

**ID:** `SYMBOL-0a29589e2fa1ed79` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart:25`–`87`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
@immutable
class WizardSetupStatus
```

**Účel:** Nese třístavový snapshot podkladů pro závěrečný checklist.

**Vstupy:** Final String sensorType a pět bool? polí cgmConnected,notificationsGranted,batteryExempt,icrSet,dndBypassActive.

**Výsledek:** Immutable datový objekt s cgmChosen a hasWarnings, bez pozorovaného času nebo detailních příčin.

**Postup a invarianty:** Konstruktor neprovádí sondy. Getter cgmChosen identifikuje volbu a hasWarnings skládá explicitní false; stav null neznamená pozitivně ověřeno.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Není navigační gate, automatická obnova nebo garance alarmu. Hodnoty jsou snapshot loaderu a nemají vlastní timestamp/freshness.

**Volající a návaznosti:** loadWizardSetupStatus sestaví hodnoty; SummaryChecklist je načte a vykreslí. Podrobný průchod má samostatnou referenci.

**Čas a souběh:** Nemá notifier, timer, cache nebo account generation; starší snapshot může existovat do dalšího load callera.

**Seskupená pole a deklarace:**

- `sensorType`: `String`. Předaný exact kód volby, ne důkaz připojení.
- `cgmConnected`: `bool?`. Výsledek zjišťování CGM spojení.
- `notificationsGranted`: `bool?`. Předané notifikační oprávnění.
- `batteryExempt`: `bool?`. Předaná výjimka z optimalizace baterie.
- `icrSet`: `bool?`. Předaná přítomnost kladného serverového ICR.
- `dndBypassActive`: `bool?`. Předaný výsledek DND activeOrUnknown.
- `WizardSetupStatusLoader`: `Future<WizardSetupStatus> Function(String sensorType)`. Typ loaderu, jehož konkrétní implementace/vyvolání vlastní accepted caller.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický snapshot se všemi null flagy nemusí mít hasWarnings=true, ale neprokazuje úplné nebo fungující nastavení.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-8de41c8e65363270"></a>
### `WizardSetupStatus.new`

**ID:** `SYMBOL-8de41c8e65363270` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart:27`–`34`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
const WizardSetupStatus({required String sensorType, required bool? cgmConnected, required bool? notificationsGranted, required bool? batteryExempt, bool? icrSet, bool? dndBypassActive});
```

**Doslovný zápis ve zdroji:**

```dart
const WizardSetupStatus({
    required this.sensorType,
    required this.cgmConnected,
    required this.notificationsGranted,
    required this.batteryExempt,
    this.icrSet,
    this.dndBypassActive,
  });
```

**Účel:** Přiřadí již zjištěné hodnoty stavu.

**Vstupy:** Required String sensorType; required bool? cgmConnected,notificationsGranted,batteryExempt; optional bool? icrSet,dndBypassActive default null.

**Výsledek:** Const-capable WizardSetupStatus s předanými final poli.

**Postup a invarianty:** Required named pole může být explicitně null, ale nesmí se vynechat. Setter, normalizace kódu ani systémové sondy se nevolají.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** Neověřuje vzájemnou konzistenci typu senzoru a connection flagu; netestuje dostupnost či klinickou správnost.

**Volající a návaznosti:** Samostatně popsaný loader a případné podstrčené loadery přes WizardSetupStatusLoader typedef.

**Čas a souběh:** Nemění již vytvořený snapshot a nečte hodiny.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický sensorType=none s cgmConnected=false lze vytvořit; samotná tato dvojice podle hasWarnings nevyvolá CGM warning.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-d558a90b21fcc173"></a>
### `WizardSetupStatus.cgmChosen`

**ID:** `SYMBOL-d558a90b21fcc173` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart:75`–`78`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
bool get cgmChosen;
```

**Účel:** Rozpozná tři podporované volby CGM v průvodci.

**Vstupy:** Vlastní sensorType String; SyaiKlice.typSenzoruPruvodce je syai.

**Výsledek:** True jen pro přesné libre2, dexcom nebo syai.

**Postup a invarianty:** Tři řetězcové rovnosti spojené OR; nečte přihlášení, hodnotu ani službu.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** None, prázdný nebo jiný kód jsou false. True znamená vybráno, nikoli připojeno.

**Volající a návaznosti:** Vlastní hasWarnings a accepted SummaryChecklist.

**Čas a souběh:** Synchronní getter bez I/O a freshness.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický sensorType=dexcom dává true i při cgmConnected=null; Dexcom s velkým D podporovaný exact kód není.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-5d3cd68cb1c67b51"></a>
### `WizardSetupStatus.hasWarnings`

**ID:** `SYMBOL-5d3cd68cb1c67b51` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart:81`–`86`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
bool get hasWarnings;
```

**Účel:** Rozhodne o souhrnném informačním hintu checklistu.

**Vstupy:** cgmChosen a pět bool? flagů snapshotu.

**Výsledek:** Bool; explicitní problém alespoň jedné zahrnuté položky.

**Postup a invarianty:** CGMfalse přidá warning jen při zvoleném podporovaném typu. Explicitní false u notifications,battery,ICR,DND jej přidá bez ohledu na volbu CGM. Null samostatně nic nepřidává.

**Vedlejší účinky:** Pouze metadata, hodnota nebo vykreslení; žádná vlastní navigační brána či výpočet dávky.

**Chyby a meze:** False neznamená všechny zkoušky proběhly; může znamenat neznámé flagy. Getter neblokuje tlačítko Dokončit ani nevyvolává alarm.

**Volající a návaznosti:** Samostatně popsaný SummaryChecklist podmíněně zobrazí wizardV2SummaryWarnHint. Existující CALC-WIZARD-PS-STATUS je odpovídající technická vazba.

**Čas a souběh:** Čistá agregace snapshotu, bez zjištění novějšího stavu.

**Konkrétní příklad — NOT_EXECUTED:** Synteticky none+cgmConnected=false a ostatní null dává false; stejná data s notificationsGranted=false dávají true.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-81be43306918487f"></a>
### `_icrPresent`

**ID:** `SYMBOL-81be43306918487f` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart:159`–`166`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
Future<bool> _icrPresent();
```

**Účel:** Zjistí pouze přítomnost kladného numerického ICR v odpovědi profilu.

**Vstupy:** Registrovaný ProfileRepository z getIt; jeho nullable map a pole icr.

**Výsledek:** `Future<bool>`; true pro num icr > 0, false pro ostatní normální odpověď; chyby propagují.

**Postup a invarianty:** Bez registrace vyhodí StateError. Jinak await getProfile, vezme data?[icr] a zkontroluje is num a kladnost. Neparsuje text, nedopočítává TDD a nekontroluje celé API meze.

**Vedlejší účinky:** Přes existující repository deleguje GET profilu; sám nic nezapisuje.

**Chyby a meze:** Null profil/chybějící nebo textové ICR dává false. Network/type chyba může přes caller _probe vést k null. Kladné nekonečno projde num > 0, takže true není ověření konečnosti nebo správnosti parametru.

**Volající a návaznosti:** Samostatně popsaný loadWizardSetupStatus předá funkci do _probe; krok profilu má vlastní odlišnou gate mimo tento helper.

**Čas a souběh:** Bez vlastního timeoutu nebo cache; čeká na repository Future a nečte jiný zdroj ICR.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické icr=10 dává true, icr="10" dává false. Výjimka GET je jiná větev než úspěšná odpověď s icr=null.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-77f5954d982cbf45"></a>
### `_sourceConnected`

**ID:** `SYMBOL-77f5954d982cbf45` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart:169`–`191`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
Future<bool> _sourceConnected(String sensorType);
```

**Účel:** Přečte lokální indikátory spojení vybraného zdroje.

**Vstupy:** String sensorType a dostupné getIt služby; pro Syai SharedPreferences a aktuální DateTime.now.

**Výsledek:** `Future<bool>`; normálně true/false, nezachycené chyby propagují do vnější _probe.

**Postup a invarianty:** Dexcom: přednost má registrované UserSettingsService.isDexcomConnected; jinak registrovaná Share služba isConnected. Libre2: registrovaný LLU a obě isLoggedIn/isConnected. Syai: prefs getInstance, reload a jeZivy. Jiný typ či chybějící služba bez pozitivní větve vrací false.

**Vedlejší účinky:** Čtení nastavení a stavů služeb, Syai obnoví lokální preference cache; žádná vlastní změna profilu nebo přihlášení.

**Chyby a meze:** Dexcom flag může přežít session; Share/LLU gettery jsou stavové reference, ne nový HTTP test. Syai jeZivy může samo zachytit nejistotu na false; reload chyba naopak může propagovat.

**Volající a návaznosti:** Samostatně popsaný zjistiPripojeniCgm callback; při normálním false může jeho samostatně popsaná vnější cesta ještě zkusit defaultWizardCgmProbe.

**Čas a souběh:** Bez vlastní retry, timeout nebo subscription. Syai čte hodiny; neprodukuje nezávislé fyziologické měření nebo test alarmové cesty.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické dexcom s trvalým flagem true vrátí true bez zkoušky čerstvé serverové session; unknown typ vrátí normální false.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-91321999a422adf5"></a>
### `_probe`

**ID:** `SYMBOL-91321999a422adf5` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart:193`–`200`.

**Úplná typová smlouva; field formals konstruktoru jsou rozepsané podle deklarovaných polí:**

```dart
Future<bool?> _probe(Future<bool> Function() f);
```

**Účel:** Převede chybu jedné sondy na neznámý výsledek.

**Vstupy:** `Future<bool>` Function() f bez argumentů.

**Výsledek:** `Future<bool?>`: normální bool, nebo null po zachyceném throw.

**Postup a invarianty:** Zavolá f uvnitř try a awaituje jeho Future; catch(e) zaloguje a vrátí null. Zachytí chybu vzniklou při vyvolání i při čekání, nevytváří optimistické true.

**Vedlejší účinky:** Při zachycené chybě debugPrint; jinak předává účinky zvolené sondě.

**Chyby a meze:** Nemá timeout, retry, cancel nebo vlastní zjištění příčiny. Future, která se nikdy nezavrší, zůstane čekat. Callee může samo chybu převést na false a vnější helper to nepozná.

**Volající a návaznosti:** Samostatně popsaný loader pro notifikace/baterii/ICR a samostatně popsaný zjistiPripojeniCgm pro sensor probe.

**Čas a souběh:** Čekání na jednu dodanou Future; sequential pořadí a obnovu řídí přijatý caller.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická sonda vracející false zůstane false; sonda vyhazující chybu vede k null. Nezavršený Future není automaticky timeout nebo false.

**Souvislosti:** [stav, uložení volby a meze zjišťování](../../technika/pruvodce-uvitani-jazyk-a-stav.md).

<a id="symbol-45236255687af703"></a>
## Historická inventární identita pod původním rodičem

`SYMBOL-45236255687af703` (`loadWizardSetupStatus.@_probe:1`) není další aktivní callback. V aktuálním `loadWizardSetupStatus` nemá vlastní anonymní tělo. Současná sonda pod `zjistiPripojeniCgm` už má [přijatou samostatnou identitu](pruvodce-shrnuti.md#symbol-745d46ddf0d3893a). Starý záznam zůstává dohledatelný jako historie, bez vytvoření aliasu, nového callbacku nebo odstranění přijatého významu. Zdrojově se kontroluje absence v původním rodiči; nejde o vykonaný runtime případ.
