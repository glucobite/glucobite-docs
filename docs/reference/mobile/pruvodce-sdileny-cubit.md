# Sdílený WizardCubit: všech 25 identit

[Reference](../README.md) · [Uživatelský průchod](../../uzivatel/prvni-spusteni-v1.md) · [Modul a ukládání](../../technika/pruvodce-v1-a-sdilena-data.md) · [Pole, role a příklady](pruvodce-v1-pole-a-callbacky.md)

Tato datová vrstva slouží V1 i V2. Jen v1* metody patří starší navigaci; obnova a reset doporučených cílů mají konkrétní současné callery V2. [Stránka V1](pruvodce-starsi-stranka.md) není aktivní výchozí V2.

Každá karta má zachované raw ID a přesný rozsah existující AST. Literální callback má jako čistý prototyp přesný seznam parametrů; jeho skutečný návrat popisuje výstup. Třídní deklarace není další samostatně vykonaná operace. Stav ověření všech níže uvedených karet: **NOT_EXECUTED**, zdrojově přezkoumáno 26. října 2026.

<a id="symbol-1b512ea70b698bcf"></a>

## WizardCubit

`SYMBOL-1b512ea70b698bcf` · `class` · řádky 29–594

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
class WizardCubit extends Cubit<WizardState>
```

**Účel:** Sdílená datová a ukládací vrstva obou variant průvodce.

**Vstupy:** Čtyři povinné služby a volitelný heartbeat callback; interní WizardState a dva LLU chybové řetězce.

**Výstup:** Třídní deklarace WizardCubit; sama nevrací runtime výsledek. Instanční konstruktor a jednotlivé metody mají své samostatné karty.

**Postup:** Spojuje načtení/obnovu, settery, LLU připojení a finish. Pouze v1* metody mění starý currentStep; V2 navigaci neřídí. Při zrušeném výběru člověka v LibreLinkUp dává do stavu od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) text z ARB `lluPatientChoiceCancelledMessage` v jazyce aplikace (přes `l10nBezKontextu()`); česky je shodný s konstantou `lluPatientChoiceCancelled`, kterou APK 1.46.2+62 (nainstalované 17. 11. 2026) dává do stavu přímo.

**Vedlejší účinky:** Deklarace sama neprovádí I/O. Konkrétní metody emitují stav, ukládají nastavení a volají služby podle svých kontraktů.

**Chyby a omezení:** Není transakční orchestrace ani všeobecná generační/close brána každého await. Defaulty a UI meze nejsou klinické schválení.

**Volající a vazby:** WizardPage i WizardV2Page přes BlocProvider.create; služby pocházejí z injection.dart.

**Čas a souběh:** Žije po dobu svého provideru; provider vytvořenou instanci uzavírá. Rozepsané Future nemají v této třídě automatický společný cancellation token.

**Příklady a kontrola:** [CASE-WIZARD-V1-03](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-03), [CASE-WIZARD-V1-04](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-04), [CASE-WIZARD-V1-05](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-05), [CASE-WIZARD-V1-07](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-07). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-5f1225a8c780ac0e"></a>

## WizardCubit.new

`SYMBOL-5f1225a8c780ac0e` · `constructor` · řádky 30–42

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
WizardCubit({required UserSettingsService settingsService, required AppSettingsNotifier appSettingsNotifier, required LibreLinkUpService lluService, required ProfileRepository profileRepository, Future<void> Function()? sendHeartbeatNow});
```

**Účel:** Nakonfiguruje instanci WizardCubit pro její popsanou roli: Sdílená datová a ukládací vrstva obou variant průvodce.

**Vstupy:** settingsService: UserSettingsService — Místní čtení/zápisy voleb a completed flagu.; appSettingsNotifier: AppSettingsNotifier — Změna locale a její uložení.; lluService: LibreLinkUpService — Připojení/historie LLU a čtení login stavu.; profileRepository: ProfileRepository — GET a PUT profilových cílů.; sendHeartbeatNow: `Future<void>` Function()? — Volitelný async delegát; null vybere BackgroundCgmService.sendHeartbeatNow.

**Výstup:** Instance WizardCubit s počátečním WizardState.

**Postup:** Přiřadí čtyři závislosti, callback vybere null-coalescing default a předá const WizardState základnímu Cubitu.

**Vedlejší účinky:** Vlastní tělo nevolá aplikační storage/API. Vytváří konfiguraci nebo předává počáteční stav; následné efekty jsou v metodách této instance.

**Chyby a omezení:** Required/type kontrakt není validace věcného obsahu. Není transakční orchestrace ani všeobecná generační/close brána každého await. Defaulty a UI meze nejsou klinické schválení.

**Volající a vazby:** WizardPage i WizardV2Page přes BlocProvider.create; služby pocházejí z injection.dart.

**Čas a souběh:** Synchronní konstrukce před build/lifecycle. Nespouští loadExisting nebo heartbeat sama.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `settingsService`: `UserSettingsService` | povinný; nullable=false | Místní čtení/zápisy voleb a completed flagu. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"připravená závislost"` |
| `appSettingsNotifier`: `AppSettingsNotifier` | povinný; nullable=false | Změna locale a její uložení. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"připravený notifier"` |
| `lluService`: `LibreLinkUpService` | povinný; nullable=false | Připojení/historie LLU a čtení login stavu. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"připravená služba"` |
| `profileRepository`: `ProfileRepository` | povinný; nullable=false | GET a PUT profilových cílů. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"připravené repository"` |
| `sendHeartbeatNow`: `Future<void> Function()?` | nepovinný; default null; nullable=true | Volitelný async delegát; null vybere BackgroundCgmService.sendHeartbeatNow. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetický neprovedený callback"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-06](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-06), [CASE-WIZARD-V1-10](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-10), [CASE-WIZARD-V1-35](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-35). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-e2dee90c11c857f1"></a>

## WizardCubit.restoreFromServerThenLoad

`SYMBOL-e2dee90c11c857f1` · `method` · řádky 54–90

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> restoreFromServerThenLoad( AppSettingsSyncService appSettingsSync, { PenConfigSyncService? penConfigSync, });
```

**Účel:** Předvyplní sdílený průvodce serverovým nastavením a případně konfigurací per, potom načte jeho stav.

**Vstupy:** Povinný AppSettingsSyncService appSettingsSync; volitelný nullable PenConfigSyncService penConfigSync bez hodnoty při vynechání. Používá _settings a _profileRepo skrze loadExisting.

**Výstup:** `Future<void>`; počty obnovených nastavení nevrací. Návrat znamená dokončení loadExisting, ne prokázaný plný cloud restore.

**Postup:** Odděleně try/await pull() s default onlyMissing; try/await volitelný pullIfEmpty(force:true), při restored>0 a penType empty/none uloží novopen6. Potom mimo tyto catch await loadExisting.

**Vedlejší účinky:** Možné serverové čtení a více místních zápisů přes služby, doplnění pen_type a emise načteného stavu. Existující pera může callee ponechat.

**Chyby a omezení:** Chyby obou obnovovacích větví jen debugPrint a pokračování; loadExisting může dál selhat. force ruší časovou brzdu pullIfEmpty, nikoli kontrolu neprázdného lokálního seznamu. Bez vlastní transakce/obecné generační brány Cubitu.

**Volající a vazby:** WizardV2Page.build.@create; v1 WizardPage tuto metodu nevolá, jde přímo loadExisting.

**Čas a souběh:** Settings pull → pen pull → lokální načtení s profilovým GET. Factory V2 tento Future neawaituje, takže UI může existovat během obnovy.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `appSettingsSync`: `AppSettingsSyncService` | povinný; nullable=false | Obnovovací služba settings pull s default onlyMissing. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"připravená služba"` |
| `penConfigSync`: `PenConfigSyncService?` | nepovinný; default null; nullable=true | Volitelná obnova konfigurací per; null tuto větev vynechá. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"připravená služba nebo null"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-06](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-06), [CASE-WIZARD-V1-10](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-10), [CASE-WIZARD-V1-35](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-35). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-c9cc72f5febd4816"></a>

## WizardCubit.loadExisting

`SYMBOL-c9cc72f5febd4816` · `method` · řádky 92–144

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> loadExisting();
```

**Účel:** Načte předchozí volby do WizardState a pokusí se převzít číselné cíle serverového profilu.

**Vstupy:** Bez explicitních parametrů; gettery _settings, _profileRepo.getProfile a stav _lluService.isLoggedIn. Kanonické cíle v mmol/L, zvolená zobrazovací jednotka zvlášť.

**Výstup:** `Future<void>`; při dokončení emituje copyWith jazykem, jednotkou, cíli, perem, senzorem, absolutními trendovými prahy a LLU email/status. Heslo nenačítá.

**Postup:** Přečte lokální hodnoty. U profilu zkusí num target_low/high; při obou nenull a high>low přepíše obě kanonické hodnoty i storage, bez testu lokální absence. Pro mg/dL převede cíle; nakonec doplní další volby a emit.

**Vedlejší účinky:** GET profilu; případné místní zápisy obou cílů a změna paměťového stavu. Stav loginu je lokální příznak služby, nikoli nové přihlášení.

**Chyby a omezení:** Profilová větev včetně castů/zápisů má catch a debugPrint. Ostatní načítání a finální emit vlastní catch/isClosed guard nemají. _safeRead může chybu převést na null/default. UI změny během načítání se mohou potkat s pozdějším emit.

**Volající a vazby:** WizardPage.build.@create a restoreFromServerThenLoad; tím nepřímo WizardV2Page.

**Čas a souběh:** Sekvenční awaits; v1 factory výsledek neawaituje. Zachycená původní jednotka řídí závěrečný převod, není obecný zámek dalších změn.

**Příklady a kontrola:** [CASE-WIZARD-V1-03](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-03), [CASE-WIZARD-V1-04](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-04), [CASE-WIZARD-V1-05](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-05). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-b76062244347fe36"></a>

## WizardCubit.detectLanguage

`SYMBOL-b76062244347fe36` · `method` · řádky 146–152

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
void detectLanguage(Locale systemLocale);
```

**Účel:** Převezme podporovaný systémový jazyk do paměťového stavu průvodce.

**Vstupy:** Locale systemLocale; rozhoduje pouze languageCode. Přijímá cs, en nebo sk, nikoli regionální variantu jako samostatný jazyk.

**Výstup:** void; při podporovaném kódu emise stavu, jinak žádná změna.

**Postup:** Vybere languageCode a otestuje contains v pevné trojici; při shodě state.copyWith(language:code).

**Vedlejší účinky:** Pouze paměťový WizardState. Nevolá setLocale ani storage a sám nepřepne celou aplikaci.

**Chyby a omezení:** Nepodporovaný kód ponechá dosavadní stav; emit po uzavření může selhat. Pozdější loadExisting může jazyk znovu přepsat uloženou/defaultní hodnotou.

**Volající a vazby:** Factory obou stránek WizardPage a WizardV2Page před jejich asynchronním načtením.

**Čas a souběh:** Synchronně při vytvoření Cubitu, před zahájením následného load/restore; bez await.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `systemLocale`: `Locale` | povinný; nullable=false | Použije jen languageCode v cs/en/sk. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"Locale(cs) jako neprovedený popis"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-08](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-08). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-d3e4cc0c6476450e"></a>

## WizardCubit.v1NextStep

`SYMBOL-d3e4cc0c6476450e` · `method` · řádky 168–172

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
void v1NextStep();
```

**Účel:** Posune paměťový index starého šestikrokového průvodce o jeden dopředu.

**Vstupy:** Bez parametrů; state.currentStep a state.isLastStep, které vychází z totalSteps=6 ve WizardState.

**Výstup:** void; na posledním kroku bez emise, jinak copyWith currentStep+1.

**Postup:** Pouze if(!state.isLastStep) a inkrementace. Neověřuje úplnost formuláře, připojení LLU ani V2 bránu kroku.

**Vedlejší účinky:** Změna WizardState; listener v1 následně zahájí animaci stránky. Neperzistuje krok a neprovádí síť.

**Chyby a omezení:** Předpokládá platný dosavadní index 0–5. Test je rovnost posledního kroku, nikoli obecný clamp libovolného chybného indexu; emit po close může selhat.

**Volající a vazby:** Tear-off v _BottomBar tlačítka Další staré WizardPage; nikoli WizardController V2. Také staticky nalezené testové callery nejsou provedené testy.

**Čas a souběh:** Synchronní emise; animaci/její dokončení neawaituje. Opakované kliknutí se zde neserializuje čekáním na animaci.

**Příklady a kontrola:** [CASE-WIZARD-V1-17](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-17). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-8602ee2dc78b52e5"></a>

## WizardCubit.v1PreviousStep

`SYMBOL-8602ee2dc78b52e5` · `method` · řádky 174–178

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
void v1PreviousStep();
```

**Účel:** Posune index v1 o krok zpět bez vracení průběžně uložených hodnot.

**Vstupy:** Bez parametrů; currentStep a isFirstStep z WizardState.

**Výstup:** void; na prvním kroku nic, jinak nový stav s indexem-1.

**Postup:** Pokud !state.isFirstStep, emituje state.copyWith(currentStep:state.currentStep-1). Nečte progres V2.

**Vedlejší účinky:** Pouze paměťová navigace a nepřímá animace přes listener; nemá undo storage nebo odpojení senzoru.

**Chyby a omezení:** Předpokládá platný index. Guard je rovnost 0, nikoli oprava záporného vstupu. Výjimka při emisi do uzavřeného Cubitu se nezachytává.

**Volající a vazby:** _BottomBar v1 tlačítko Zpět; ve V2 se návrat řídí jiným controllerem.

**Čas a souběh:** Synchronní, bez await nebo historie návštěv. Asynchronní dřívější zápisy tímto nejsou rušeny.

**Příklady a kontrola:** [CASE-WIZARD-V1-18](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-18). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-22657ec49e951488"></a>

## WizardCubit.v1GoToStep

`SYMBOL-22657ec49e951488` · `method` · řádky 180–184

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
void v1GoToStep(int step);
```

**Účel:** Nastaví v1 index přímo, pouze pokud leží v rozsahu 0 až 5.

**Vstupy:** int step, explicitní povinný index; současný WizardState.totalSteps je 6.

**Výstup:** void; pro neplatný index žádná emise, pro platný copyWith.

**Postup:** Kontrola step>=0 && step<totalSteps; potom emit currentStep:step. Nezávisí na povinnosti předchozích obrazovek.

**Vedlejší účinky:** Jen paměťový index a případná navazující animace v1 listeneru; žádný zápis progresu ani formulářová validace.

**Chyby a omezení:** V aktuálním mobile/lib nebyl nalezen externí caller této metody. Přítomnost metody nedokládá dosažitelné tlačítko pro libovolný skok; emit po close může selhat.

**Volající a vazby:** Žádný přímý produkční caller mimo deklaraci nebyl nalezen; metoda je zachovanou součástí v1 Cubitu.

**Čas a souběh:** Synchronní kontrola před jedinou emisí, bez čekání na vytvoření nebo přesun PageView.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `step`: `int` | povinný; nullable=false | Metoda přijme pouze 0<=step<6; jinde bez emise. Jednotka: index od 0. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `2` |

**Příklady a kontrola:** [CASE-WIZARD-V1-16](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-16). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-9a03da9abdb0e5ef"></a>

## WizardCubit.setLanguage

`SYMBOL-9a03da9abdb0e5ef` · `method` · řádky 188–191

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> setLanguage(String lang);
```

**Účel:** Převezme vybraný jazyk a vyžádá jeho uložení i změnu aplikačního locale.

**Vstupy:** Povinný String lang; UI dodává cs/en/sk. Setter sám nemá whitelist ani kontrolu prázdného řetězce.

**Výstup:** `Future<void>` po dokončení AppSettingsNotifier.setLocale; změna stavu je dřívější.

**Postup:** Nejprve emit copyWith(language:lang), potom await _appNotifier.setLocale(lang). Notifier nastaví Locale, awaituje storage a pak notifyListeners.

**Vedlejší účinky:** Paměťový stav, zvolený locale a místní zápis jazyka přes závislost. Bez API požadavku nebo klinického přepočtu.

**Chyby a omezení:** Při selhání storage se stav Cubitu automaticky nevrátí. Vnější UI callback Future neawaituje a zde není catch; notifier také nemusí dojít k notifyListeners po chybě.

**Volající a vazby:** _Step1Welcome.onSelectionChanged ve v1; WelcomeStep V2 používá týž setter.

**Čas a souběh:** Optimistická emise před await. Rychlá další změna jazyka nemá v této metodě serializační zámek.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `lang`: `String` | povinný; nullable=false | Jazyk z UI cs/en/sk, bez whitelistu v metodě. Jednotka: jazykový kód. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"cs"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-07](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-07). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-6183223ee873a609"></a>

## WizardCubit.setGlucoseUnit

`SYMBOL-6183223ee873a609` · `method` · řádky 195–234

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> setGlucoseUnit(String unit);
```

**Účel:** Změní zobrazovací jednotku při zachování převedeného cílového rozmezí, nikoli obnovou výchozích cílů.

**Vstupy:** Povinný String unit, UI volí mmol/L nebo mg/dL. Současná jednotka a oba zobrazené cíle tvoří implicitní vstupy; jiné řetězce nemají vlastní validaci.

**Výstup:** `Future<void>`; při stejné jednotce jen awaituje její zápis a vrátí se. Jinak emituje převedené zobrazení a následně ukládá tři hodnoty.

**Postup:** Ze starých mg/dL odvodí mmol/L pomocí mgdlToMmol, jinak bere stav přímo. Pro novou mg/dL použije mmolToMgdl. Emitne unit/low/high, potom postupně zapíše unit a oba kanonické mmol/L cíle.

**Vedlejší účinky:** Mění stav a tři místní klíče. Převod používá již existující faktor 18 a zaokrouhlení služby; neprovádí PUT profilu ani změnu absolutních rising/falling prahů.

**Chyby a omezení:** Není transakce ani rollback při dílčím zápisu; zaokrouhlení může znamenat ztrátu přesnosti při převodu tam/zpět. Žádné clamp/finite/whitelist ověření v tomto setteru. Nelze z toho odvodit individuální doporučené cíle.

**Volající a vazby:** _Step2Glucose.onSelectionChanged v1 a TargetRangeStep V2; vlastní konverzní helpery jsou callee UserSettingsService.

**Čas a souběh:** U změněné jednotky emise před třemi sekvenčními awaits. Budoucí souběžné změny se zde neřadí do fronty; stejná jednotka nepřevádí cíle znovu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `unit`: `String` | povinný; nullable=false | Zobrazovací jednotka; metoda rozlišuje mg/dL a ostatní větve. Jednotka: kód jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"mg/dL"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-09](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-09), [CASE-WIZARD-V1-10](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-10). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-059f5ddb9e36594b"></a>

## WizardCubit.restoreRecommendedTargets

`SYMBOL-059f5ddb9e36594b` · `method` · řádky 236–261

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> restoreRecommendedTargets();
```

**Účel:** Obnoví pevnou dvojici programových defaultů 3.9/10.0 mmol/L a její zobrazení v aktuální jednotce.

**Vstupy:** Bez explicitních parametrů; state.glucoseUnit a UserSettingsService.defaultGlucoseTargetLow/High. Nevyhodnocuje věk, graviditu nebo individuální léčebný plán.

**Výstup:** `Future<void>` po dvou místních zápisech; stav se mění před jejich dokončením.

**Postup:** Pro mg/dL převede tutéž kanonickou dvojici, jinak ponechá mmol/L. Emise low/high v zobrazovací jednotce, pak zápis 3.9/10.0 do storage.

**Vedlejší účinky:** Přepíše cílové rozmezí místního stavu a storage; nevolá API, nezapisuje alarmové prahy a neposkytuje klinické schválení výchozí dvojice.

**Chyby a omezení:** Dva zápisy nejsou atomické; chyba nemá rollback emise. Tato metoda nepoužije výchozí hodnoty konstruktoru WizardState 3.8/7.8 ani samostatné mg/dL konstanty 68/140; vychází z vlastních kanonických 3.9/10.0. Název doporučené je pojmenování UI/metody, nikoli medicínská validace.

**Volající a vazby:** Tlačítko obnovy v TargetRangeStep V2. Ve staré WizardPage1092 řádků takové tlačítko není; samotná existence metody jej nevytváří.

**Čas a souběh:** Synchronní výpočet a emise, potom await low a high. Nemá vlastní zámek proti současnému setteru.

**Příklady a kontrola:** [CASE-WIZARD-V1-13](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-13). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-f07ba09aed070fc9"></a>

## WizardCubit.setGlucoseTargetLow

`SYMBOL-f07ba09aed070fc9` · `method` · řádky 263–272

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> setGlucoseTargetLow(double value);
```

**Účel:** Převezme dolní cíl ze zobrazované jednotky a uloží jeho kanonický ekvivalent.

**Vstupy:** Povinný double value v aktuální zobrazovací jednotce a state.glucoseUnit. UI slider určuje své meze; tato metoda je nevynucuje.

**Výstup:** `Future<void>` po místním zápisu; nový WizardState se emituje dříve.

**Postup:** Emit glucoseTargetLow:value. Při jednotce mg/dL předá _settings.setGlucoseTargetLow výsledek mgdlToMmol(value), jinak samotnou value.

**Vedlejší účinky:** Změna stavu a secure-storage cíle v mmol/L přes službu. Nepošle profilový PUT ani zde neupraví low alarm pref.

**Chyby a omezení:** Bez vlastní finite/range kontroly nebo vazby low<high. Selhání zápisu nevrátí starý stav a není zde catch. Při vstupu v jiné než předpokládané jednotce dojde k jinému číslu.

**Volající a vazby:** Dolní slider _Step2Glucose ve v1 a TargetRangeStep ve V2.

**Čas a souběh:** Emise před await; používá aktuální jednotku při průchodu setterem, nespojuje oba cíle do jedné transakce.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `value`: `double` | povinný; nullable=false | Cíl v současné zobrazovací jednotce; bez validace rozsahu. Jednotka: mmol/L nebo mg/dL podle state. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `4.0` |

**Příklady a kontrola:** [CASE-WIZARD-V1-12](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-12). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-5e9925f33e8101f6"></a>

## WizardCubit.setGlucoseTargetHigh

`SYMBOL-5e9925f33e8101f6` · `method` · řádky 274–281

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> setGlucoseTargetHigh(double value);
```

**Účel:** Změní horní zobrazovaný cíl a uloží jeho mmol/L ekvivalent.

**Vstupy:** Povinný double value; pro interpretaci je nutná aktuální state.glucoseUnit. Meze v1/v2 patří příslušnému slideru, ne metodě.

**Výstup:** `Future<void>` po zápisu cíle; stav už obsahuje vstupní value.

**Postup:** Emit glucoseTargetHigh:value, pak await _settings.setGlucoseTargetHigh; pro mg/dL zavolá mgdlToMmol, jinak předá value.

**Vedlejší účinky:** Paměťový cíl a místní secure-storage hodnota. V tomto setteru žádný serverový PUT ani změna hyper alarm threshold.

**Chyby a omezení:** Nekontroluje finite, horní/dolní mez ani vztah k low. Chyba zápisu není zachycena a předchozí emise se nevrátí.

**Volající a vazby:** Horní slider _Step2Glucose v1 a TargetRangeStep V2.

**Čas a souběh:** Optimistická emise před jediným await; s low nesdílí transakci nebo zámek.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `value`: `double` | povinný; nullable=false | Horní cíl v zobrazovací jednotce; bez vztahové validace. Jednotka: mmol/L nebo mg/dL podle state. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `9.0` |

**Příklady a kontrola:** [CASE-WIZARD-V1-06](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-06), [CASE-WIZARD-V1-10](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-10), [CASE-WIZARD-V1-35](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-35). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-f21bbf6ae934fef9"></a>

## WizardCubit.setPenType

`SYMBOL-f21bbf6ae934fef9` · `method` · řádky 285–288

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> setPenType(String type);
```

**Účel:** Uloží první volbu typu pera bez čtení pera nebo tvorby jeho konfigurace.

**Vstupy:** Povinný String type; UI v1 dodává novopen6, novopen_echo_plus nebo none. Setter sám whitelist nevynucuje.

**Výstup:** `Future<void>` po _settings.setPenType; emise předchází zápisu.

**Postup:** Emit state.copyWith(penType:type), potom await služby se stejným řetězcem.

**Vedlejší účinky:** Mění pen_type ve stavu a storage. Neprovádí NFC, dávkový import, úpravu náplně ani přidání PenConfig.

**Chyby a omezení:** Neověřuje fyzický model, identitu nebo podporu pera; bez rollback/catch při neúspěšném zápisu. None nevymaže již založené záznamy per.

**Volající a vazby:** Tři volby _Step3Pen ve v1; PenStep V2 používá stejnou datovou metodu.

**Čas a souběh:** Stav se mění okamžitě; asynchronní zápis není čekáním na budoucí sken.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `type`: `String` | povinný; nullable=false | Deklarovaný typ, nikoli fyzická konfigurace pera. Jednotka: kód typu. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"novopen6"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-06](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-06), [CASE-WIZARD-V1-10](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-10), [CASE-WIZARD-V1-35](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-35). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-5b22de6b74103bc6"></a>

## WizardCubit.setSensorType

`SYMBOL-5b22de6b74103bc6` · `method` · řádky 292–295

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> setSensorType(String type);
```

**Účel:** Uloží deklarovanou volbu zdroje senzoru.

**Vstupy:** Povinný String type; aktivní v1 volby libre2 a none, V2 má vlastní širší výběr. Žádný whitelist v tomto setteru.

**Výstup:** `Future<void>` po místním uložení; nezískává výsledky CGM připojení.

**Postup:** Emit sensorType:type a await _settings.setSensorType(type). Nevolá službové connect/disconnect.

**Vedlejší účinky:** Pouze paměťová volba a storage klíč sensor_type. Nezaručuje měření, oprávnění, síť ani zastavení dřívějšího polleru.

**Chyby a omezení:** Volba none sama neodpojí existující relaci. Selhání storage nemá rollback; odlišné typy zdrojů nejsou touto metodou ověřeny.

**Volající a vazby:** _Step4Sensor v1, CgmSourceStep V2 a další kontexty V2 čtou stejný WizardState.

**Čas a souběh:** Emise před await; změna nastavení a skutečný životní cyklus CGM jsou různé děje.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `type`: `String` | povinný; nullable=false | Deklarovaný zdroj, nikoli uskutečněné připojení. Jednotka: kód typu. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"none"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-23](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-23). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-9e0c1e17f82d0b38"></a>

## WizardCubit.setAlertRisingThreshold

`SYMBOL-9e0c1e17f82d0b38` · `method` · řádky 299–302

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> setAlertRisingThreshold(double value);
```

**Účel:** Změní absolutní glykemický práh upozornění při stoupání.

**Vstupy:** Povinný double value v mmol/L; nejde o rychlost v mmol/L/min. UI v1 má 4–12, setter sám neomezuje rozsah.

**Výstup:** `Future<void>` po místním zápisu; state.alertRisingThreshold se emituje okamžitě.

**Postup:** Předá value beze změny do copyWith a _settings.setAlertRisingThreshold. Callee zapisuje secure-storage i kanonické notif_rising_threshold prefs.

**Vedlejší účinky:** Změna paměťového stavu a dvou místních kopií prahu; nevyvolá notifikaci ani profile PUT.

**Chyby a omezení:** Žádná konverze podle glucoseUnit. V1 při mg/dL mění jen popisek, nikoli tuto jednotku prahu. Dílčí zápisy mohou selhat, catch/rollback zde není.

**Volající a vazby:** Rising slider _Step2Glucose ve v1 a ThresholdsStep V2.

**Čas a souběh:** Optimistický emit před await; callee provádí své zápisy sekvenčně, nikoli v transakci.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `value`: `double` | povinný; nullable=false | Absolutní glykemický práh, nikoli rychlost. Jednotka: mmol/L. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `6.5` |

**Příklady a kontrola:** [CASE-WIZARD-V1-06](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-06), [CASE-WIZARD-V1-10](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-10), [CASE-WIZARD-V1-35](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-35). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-9abcff030936e900"></a>

## WizardCubit.setAlertFallingThreshold

`SYMBOL-9abcff030936e900` · `method` · řádky 304–307

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> setAlertFallingThreshold(double value);
```

**Účel:** Změní absolutní glykemický práh upozornění při klesání.

**Vstupy:** Povinný double value v mmol/L, nikoli rychlost poklesu. V1 slider 2.5–6.0 není validátorem přímého volání metody.

**Výstup:** `Future<void>` po místním zápisu; emise stavu proběhne před ním.

**Postup:** Emit alertFallingThreshold:value; await _settings.setAlertFallingThreshold(value), který zrcadlí i notif_falling_threshold.

**Vedlejší účinky:** Paměťový stav, secure-storage a prefs práh; nezapíná alarmový přepínač a neodesílá nic na server.

**Chyby a omezení:** Žádná převodní/range/finite brána. V1 suffix mg/dL nemění kanonické mmol/L tohoto vstupu. Při selhání může zůstat částečně změněný stav.

**Volající a vazby:** Falling slider _Step2Glucose v1 a ThresholdsStep V2.

**Čas a souběh:** Emit před await; není zde serializace vůči druhému trendovému prahu nebo finish.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `value`: `double` | povinný; nullable=false | Absolutní glykemický práh klesání. Jednotka: mmol/L. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `4.5` |

**Příklady a kontrola:** [CASE-WIZARD-V1-06](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-06), [CASE-WIZARD-V1-10](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-10), [CASE-WIZARD-V1-35](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-35). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-3d5934b28bddda7a"></a>

## WizardCubit.setLluEmail

`SYMBOL-3d5934b28bddda7a` · `method` · řádky 316–318

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
void setLluEmail(String email);
```

**Účel:** Převezme rozepsaný LLU e-mail pouze do stavu průvodce.

**Vstupy:** Povinný String email z textového pole; bez trimování nebo syntaktické validace v metodě.

**Výstup:** void po emisi copyWith(lluEmail:email).

**Postup:** Jedna emise zachová ostatní pole včetně hesla/statusu; nepokouší se o login.

**Vedlejší účinky:** Jen paměťový WizardState; secure-storage zápis nastává až ve vymezené větvi lluLogin.

**Chyby a omezení:** Zadaný text se sám nepovažuje za existující účet. Emit do uzavřeného Cubitu může selhat; prázdné nebo mezernaté řetězce zde nejsou odmítány.

**Volající a vazby:** TextField.onChanged e-mailu _Step5LluState ve v1 a formulář CgmConnectStep V2.

**Čas a souběh:** Synchronně při editaci; není to debounce ani čekání na síť.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `email`: `String` | povinný; nullable=false | Paměťový text bez trim/pattern validace. Jednotka: text. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"synteticky@example.invalid"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-26](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-26). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-e44098dbb47a0cce"></a>

## WizardCubit.setLluPassword

`SYMBOL-e44098dbb47a0cce` · `method` · řádky 320–322

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
void setLluPassword(String password);
```

**Účel:** Udržuje rozepsané LLU heslo v paměťovém stavu do připojovacího pokusu.

**Vstupy:** Povinný String password; metoda jej nečte z úložiště a neověřuje jeho sílu či platnost.

**Výstup:** void; nový WizardState s lluPassword, nikoli výsledek autentizace.

**Postup:** Emit state.copyWith(lluPassword:password), bez volání služby nebo persistenčního setteru.

**Vedlejší účinky:** Paměťový stav obsahuje citlivý řetězec, formulář jej vizuálně skrývá. Žádný zápis hesla nebo debugPrint v této metodě.

**Chyby a omezení:** Není automatické nulování hesla po každé změně statusu. Samotné obscureText není tvrzení o anonymitě; další zpracování určuje lluLogin. Emit po close může selhat.

**Volající a vazby:** Heslový TextField.onChanged _Step5LluState v1 a LLU formulář CgmConnectStep V2.

**Čas a souběh:** Synchronní emise, bez await a bez síťového požadavku.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `password`: `String` | povinný; nullable=false | Paměťový heslový vstup; žádné skutečné heslo nebylo čteno. Jednotka: citlivý text. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"<syntetické-heslo>"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-06](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-06), [CASE-WIZARD-V1-10](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-10), [CASE-WIZARD-V1-35](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-35). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-0e304816e86fe611"></a>

## WizardCubit.lluLogin

`SYMBOL-0e304816e86fe611` · `method` · řádky 339–432

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> lluLogin({WizardLluPatientChooser? choosePatient});
```

**Účel:** Pokusí se připojit LibreLinkUp s volitelným výběrem jediné sledované osoby a aktualizuje stav průvodce.

**Vstupy:** Volitelný nullable WizardLluPatientChooser choosePatient. Bere email/password ze state; chooser dostává `List<LluPatientOption>` a bool notFound, vrací `Future<String?>` s ID nebo null.

**Výstup:** `Future<void>`; výsledek vystavuje přes lluStatus/lluError. Nepředává callerovi LluConnectResult, počet historie ani serverError.

**Postup:** Při isEmpty údaji emituje kód missing a return. Jinak loggingIn, zachycené údaje/generace, await connectWithResult. Dokud needsPatientChoice a chooser existuje, vyžádá ID a připojí znovu; null ukončí tuto větev bez zápisu údajů Cubitem a emituje error s větou o zrušeném výběru; tu bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB `lluPatientChoiceCancelledMessage` v jazyce aplikace (česky beze změny), APK 1.46.2+62 (nainstalované 17. 11. 2026) z české konstanty `lluPatientChoiceCancelled`. Potom guard accountChanged/generace; zbývající volba bez chooseru je error. Jinak uloží email a heslo; při ok emituje loggedIn a awaituje historii, jinak error.

**Vedlejší účinky:** Síť a životní cyklus LLU přes službu, možné místní zápisy obou údajů i při běžné chybě loginu/sítě, stav UI a případný import historie. Servisní epochové předběhnutí je z callee vráceno jako accountChanged a tato větev jej odmítne.

**Chyby a omezení:** Bez vlastní try/finally kolem celé metody; storage/callee/chooser výjimka může ponechat loggingIn. Výslovný isClosed guard je pouze ve větvi změny účtu. Generace se zde neověřuje před každým dalším await zápisem. serverError neovlivní ok a zobrazené přihlášen není doklad plné historie nebo serverové zálohy.

**Volající a vazby:** Tlačítko přihlášení _Step5LluState v1 a LLU větev CgmConnectStep V2; oba mohou dodat chooser ze showLluPatientChoiceDialog.

**Čas a souběh:** Sekvenční awaits a libovolně opakovatelný dialog, bez místního limitu počtu výběrů nebo login mutexu. loggedIn je emitnut před dokončením historie; vstupní údaje jsou snapshot z počátku pokusu.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `choosePatient`: `WizardLluPatientChooser?` | nepovinný; default null; nullable=true | Callback `List<LluPatientOption>`,bool → `Future<String?>`; null neposkytne výběr. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"neprovedený symbolický chooser"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-27](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-27), [CASE-WIZARD-V1-28](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-28), [CASE-WIZARD-V1-29](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-29), [CASE-WIZARD-V1-30](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-30), [CASE-WIZARD-V1-31](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-31), [CASE-WIZARD-V1-32](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-32), [CASE-WIZARD-V1-33](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-33). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-f362d32cb2cbc629"></a>

## WizardCubit.completeWizard

`SYMBOL-f362d32cb2cbc629` · `method` · řádky 436–475

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> completeWizard();
```

**Účel:** Označí průvodce jako dokončený, uloží sadu alarmových nastavení a zahájí další neblokující odeslání.

**Vstupy:** Bez explicitních parametrů; aktuální WizardState, _settings, _profileRepo a injektovaný _sendHeartbeatNow. Cíle ve state mají zobrazovací jednotku.

**Výstup:** `Future<void>`; dokončení Future není potvrzení serverového profilu, doručeného tepu nebo aktivních alarmů.

**Postup:** Emit isSaving = true; await setWizardCompleted(true); await _saveDefaultNotifThresholds. Převede aktuální cíle na mmol/L; zahájí updateProfile pouze target_low/high s catchError. Unawaited heartbeat; emit isSaving = false.

**Vedlejší účinky:** Dokončovací flag, mnoho prefs/secure-storage zápisů a zahájené profilové PUT/tep. V1 caller navíc spouští sync a navigaci; nejsou prováděny samotnou touto funkcí.

**Chyby a omezení:** Flag se ukládá před dalšími zápisy a není rollback/finally; pozdější throw může nechat completed = true a isSaving = true (stávající FIND-D3-705). Ignorované bool výsledky prefs nejsou verifikace persistence. Chyby profilového Future se logují/mapují, jiná selhání se zde obecně nechytají. OS oprávnění ani master monitoring tato metoda nevyřeší.

**Volající a vazby:** _BottomBar v1 při Hotovo; _WizardV2ViewState._finish ve V2 po vlastní bráně kroku. V1SkipWizard touto funkcí neprochází.

**Čas a souběh:** Místní zápisy se awaitují; PUT a heartbeat nikoli. Hodnoty cílů se znovu berou ze state až po alarmových zápisech; Cubit mezitím obecně nezamyká další změny.

**Příklady a kontrola:** [CASE-WIZARD-V1-35](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-35), [CASE-WIZARD-V1-36](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-36). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-7ec17be402b0d856"></a>

## WizardCubit.completeWizard.@catchError:1

`SYMBOL-7ec17be402b0d856` · `callback` · řádky 457–461

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
(Object e)
```

**Účel:** Převede chybu neawaitovaného PUT cílového rozmezí na prázdnou mapu a diagnostický výpis.

**Vstupy:** Object e, skutečný error profilového Future; uzavírá lokální lowMmol/highMmol ze svého completeWizard běhu.

**Výstup:** `Map<String,dynamic>` {} jako náhradní hodnota pro `Future<Map<String,dynamic>>`. Nevrací void ani úspěšný profil.

**Postup:** debugPrint s hodnotami lowMmol/highMmol a chybou; return prázdné mapy. Mapa není v completeWizard dále přečtena.

**Vedlejší účinky:** Diagnostický log; žádný další zápis, rollback, UI hláška ani retry profilu.

**Chyby a omezení:** Zachytává jen chybu připojeného profilového Future. Nezachytí předchozí setWizardCompleted/_saveDefaultNotifThresholds nebo chybu jiné operace. Nenahrazuje potvrzení synchronizace.

**Volající a vazby:** catchError na _profileRepo.updateProfile v completeWizard; jde o existující samostatnou raw callback identitu.

**Čas a souběh:** Spouští se až při odmítnutí Future, případně po odchodu z průvodce. Nečeká se na něj při ukončení completeWizard.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `e`: `Object` | povinný; nullable=false | Chyba profilového Future, vypsaná do debugPrint. Jednotka: bez fyzikální jednotky. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `"syntetická výjimka"` |

**Příklady a kontrola:** [CASE-WIZARD-V1-37](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-37). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-6d5ecfaa0118fa78"></a>

## WizardCubit._saveDefaultNotifThresholds

`SYMBOL-6d5ecfaa0118fa78` · `method` · řádky 477–581

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> _saveDefaultNotifThresholds();
```

**Účel:** Zapíše průvodcem zvolená glykemická pravidla a doplní jen chybějící skryté defaulty notifikací.

**Vstupy:** Bez parametrů; state.glucoseUnit/targetLow/targetHigh/alertRising/alertFalling, PrefKeys defaulty, SharedPreferences a _settings. Nečte právě měřenou glykémii.

**Výstup:** `Future<void>` po všech dosažených awaits a diagnostických výpisech; žádná mapa kontrol ani souhrn bool výsledků.

**Postup:** GetInstance; lokální toMmol a zaokrouhlení low/high na 1 des.. Zapne rising/falling/rapidRise/rapidFall; rising/falling threshold ze state. Jen při absenci doplní rychlostní prahy 0.2 a označí seeded. Zapne low/high, přes _settings uloží jejich prahy, zapne signalLoss; jen při absenci doplní 15min a seeded marker. Nakonec z cache vypíše rising/falling/low/high.

**Vedlejší účinky:** Více sekvenčních prefs a secure-storage zápisů; markery umožní budoucí serverovou obnovu zástupných hodnot. Již existující rychlostní prahy a signalLossMinutes ponechá, ale popsané enabled přepínače nastavítrue vždy.

**Chyby a omezení:** Není transakce/rollback; bool výsledky zápisů se ignorují. containsKey není kontrola správného typu nebo hodnoty. getInstance a debugPrint nejsou platformní read-after-flush test. Nenastavuje notificationsEnabled ani backgroundMonitoring, nežádá OS oprávnění a neověřuje skutečné doručování alarmu.

**Volající a vazby:** Pouze completeWizard. V1SkipWizard ani samotné klikání Další ji nevolají; aktivní V2 se k ní dostává přes společné completeWizard.

**Čas a souběh:** Po dokončovacím flagu, před zahájením profilového PUT a tepu. Pořadí awaits může při chybě zanechat prefix zápisů; jiné metody mohou mezitím změnit state.

**Příklady a kontrola:** [CASE-WIZARD-V1-38](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-38), [CASE-WIZARD-V1-39](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-39), [CASE-WIZARD-V1-40](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-40). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-bd6d30824cb967f8"></a>

## WizardCubit._saveDefaultNotifThresholds.toMmol

`SYMBOL-bd6d30824cb967f8` · `function` · řádky 491–492

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
double toMmol(double v);
```

**Účel:** Převede jednu zobrazovanou hodnotu na kanonické mmol/L pro finální low/high alarmové prahy.

**Vstupy:** Povinný double v a zachycený WizardCubit.state.glucoseUnit; nejde o samostatnou veřejnou službu.

**Výstup:** double: pro mg/dL výsledek UserSettingsService.mgdlToMmol(v), jinak nezměněné v.

**Postup:** Jediný podmíněný výraz podle rovnosti glucoseUnit s mg/dL. Vnější metoda potom ještě formátuje low/high na 1 des. a parsuje zpět.

**Vedlejší účinky:** Sama neukládá nic, neprovádí síť ani emit. Používá již existující konverzi CALC-LOCAL-GLUCOSE-CONVERSION.

**Chyby a omezení:** Bez range/finite validace; jiný řetězec jednotky se bere větví bez převodu. Není to nová klinická formule nebo validace cíle.

**Volající a vazby:** Dvě synchronní volání uvnitř _saveDefaultNotifThresholds pro state.glucoseTargetLow a state.glucoseTargetHigh.

**Čas a souběh:** Synchronní lokální funkce vytvořená pro jedno volání rodiče; čte stav při svém zavolání, nemá await ani vlastní životní cyklus.

### Parametry této jednotky

| Parametr a typ | Povinnost / absence | Význam, jednotka, předpoklad | Syntetický vstup — NEPROVEDENO |
|---|---|---|---|
| `v`: `double` | povinný; nullable=false | Jedna zobrazovaná hodnota; jednotku určuje zachycený současný state. Jednotka: zobrazovací jednotka. Konkrétní validační větve a chyby jsou uvedeny u této jednotky; typová deklarace sama není odborné schválení hodnoty. | `90.0` |

**Příklady a kontrola:** [CASE-WIZARD-V1-41](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-41). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

<a id="symbol-976d94ce3d23b0c3"></a>

## WizardCubit.v1SkipWizard

`SYMBOL-976d94ce3d23b0c3` · `method` · řádky 583–593

Zdroj: `mobile/lib/presentation/pages/wizard/wizard_cubit.dart`  
SHA256: `cea1bd80d200012c876985f180b9783c1bad90709cd24376652c6a4845d5fe47`

```dart
Future<void> v1SkipWizard();
```

**Účel:** Označí starší průvodce jako přeskočený/dokončený bez plné dokončovací rutiny.

**Vstupy:** Bez parametrů; _settings a současný WizardState. Nevyžaduje vyplnění LLU nebo jiného kroku.

**Výstup:** `Future<void>` po zápisu completed flagu a závěrečném emit; nevrací výsledek synchronizace.

**Postup:** Emit isSaving = true; await setWizardCompleted(true); emit isSaving = false. CompleteWizard ani alarmová seeding metoda se nevolají.

**Vedlejší účinky:** Dokončovací flag a paměťový saving stav. Dřívější průběžné změny zůstávají. Profile PUT, heartbeat a výchozí alarmové prahy touto metodou nevznikají.

**Chyby a omezení:** Bez finally/catch; chyba flagu může ponechat saving=true. Skip není rollback ani záruka původního či úplného alarmového nastavení. Dostupnost tlačítka omezuje v1 UI, nikoli tato veřejná metoda.

**Volající a vazby:** _BottomBar tlačítko Přeskočit ve v1 na prostředních krocích; V2 dokončuje přes completeWizard. Testové reference byly jen textově nalezeny, ne spuštěny.

**Čas a souběh:** Tři sekvenční kroky; UI caller po await zahájí neawaitovaný sync a teprve při mounted přejde na dashboard. Tyto UI účinky nejsou součástí těla metody.

**Příklady a kontrola:** [CASE-WIZARD-V1-42](pruvodce-v1-pole-a-callbacky.md#case-wizard-v1-42). Vazba může být modulová: samostatné vykreslení či deklarace se posuzuje spolu se scénářem, který ji skutečně používá. Nejde o individuální tvrzení, že proběhl test.

**Důkaz:** rozsah uvedený výše; ručně přečtený zdroj a historie a nezávisle připravené kontrakty; podrobný doklad je v interní evidenci dokumentace.

