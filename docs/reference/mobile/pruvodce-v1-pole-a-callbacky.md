# Pole, role a hraniční příklady průvodce

[Stránka V1](pruvodce-starsi-stranka.md) · [Sdílený Cubit](pruvodce-sdileny-cubit.md) · [Technický výklad](../../technika/pruvodce-v1-a-sdilena-data.md)

31 sekundárních deklarací, 32 překryvných rolí a 8 delegovaných vazeb se nepřičítají ke 109 raw identitám. Parametry jsou uvedeny u jednotlivých karet. Žádná skutečná preference, credential nebo databáze nebyla čtena.

## WizardCubit._settings

`field UserSettingsService` · `mobile/lib/presentation/pages/wizard/wizard_cubit.dart:43–43`

**Vstup / inicializace:** constructor required settingsService

**Význam:** Závislost pro čtení/zápis voleb a completed flagu; nikoli načtené skutečné preferences.

**Vazby:** constructor; metody načtení, settery, complete/skip a seeding

**Jednotka:** reference služby, bez jednotky

**Zdrojový pin:** `c43e6c5aaa56bbc0ce4e13c1b7f68685b72db4a453477e1f12ab9de4adcfb3a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## WizardCubit._appNotifier

`field AppSettingsNotifier` · `mobile/lib/presentation/pages/wizard/wizard_cubit.dart:44–44`

**Vstup / inicializace:** constructor required appSettingsNotifier

**Význam:** Závislost pro změnu locale, jeho uložení a notifyListeners.

**Vazby:** constructor; setLanguage

**Jednotka:** reference služby

**Zdrojový pin:** `c43e6c5aaa56bbc0ce4e13c1b7f68685b72db4a453477e1f12ab9de4adcfb3a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## WizardCubit._lluService

`field LibreLinkUpService` · `mobile/lib/presentation/pages/wizard/wizard_cubit.dart:45–45`

**Vstup / inicializace:** constructor required lluService

**Význam:** Sdílená LLU služba s login/connection stavem, připojením a historií; samotné přiřazení není login.

**Vazby:** constructor; loadExisting a lluLogin

**Jednotka:** reference služby

**Zdrojový pin:** `c43e6c5aaa56bbc0ce4e13c1b7f68685b72db4a453477e1f12ab9de4adcfb3a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## WizardCubit._profileRepo

`field ProfileRepository` · `mobile/lib/presentation/pages/wizard/wizard_cubit.dart:46–46`

**Vstup / inicializace:** constructor required profileRepository

**Význam:** GET profilových cílů a neawaitovaný PUT dvou cílů při finish.

**Vazby:** constructor; loadExisting a completeWizard

**Jednotka:** reference repository

**Zdrojový pin:** `c43e6c5aaa56bbc0ce4e13c1b7f68685b72db4a453477e1f12ab9de4adcfb3a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## WizardCubit._sendHeartbeatNow

`field Future<void> Function()` · `mobile/lib/presentation/pages/wizard/wizard_cubit.dart:51–51`

**Vstup / inicializace:** optional constructor callback ?? BackgroundCgmService.sendHeartbeatNow

**Význam:** Delegát okamžitého tepu; defaultní implementace chyby zachytává, obecná injektovaná funkce tuto garanci nemá.

**Vazby:** constructor; completeWizard jej volá unawaited až po alarmových zápisech

**Jednotka:** async callback, bez parametrů

**Zdrojový pin:** `c43e6c5aaa56bbc0ce4e13c1b7f68685b72db4a453477e1f12ab9de4adcfb3a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## WizardCubit.lluMissingCredentials

`constant static const String` · `mobile/lib/presentation/pages/wizard/wizard_cubit.dart:328–328`

**Vstup / inicializace:** llu_missing_credentials

**Význam:** Strojový kód pro chybějící email/heslo; UI jej mapuje na lokalizaci místo syrového textu.

**Vazby:** lluLogin zapisuje do state.lluError; oba LLU formuláře kód čtou

**Jednotka:** chybový klíč

**Zdrojový pin:** `c43e6c5aaa56bbc0ce4e13c1b7f68685b72db4a453477e1f12ab9de4adcfb3a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## WizardCubit.lluPatientChoiceCancelled

`constant static const String` · `mobile/lib/presentation/pages/wizard/wizard_cubit.dart:334–335`

**Vstup / inicializace:** Nic se neuložilo — bez výběru člověka se účet nepřipojí.

**Význam:** Pevná česká věta zrušení chooseru. Vztahuje se k odmítnuté dokončovací větvi Cubitu, ne k tvrzení nulové předchozí síťové aktivity.

**Vazby:** lluLogin při chosen==null; status UI zobrazí jako neznámý neprázdný text

**Jednotka:** popisek, bez číselné jednotky

**Zdrojový pin:** `c43e6c5aaa56bbc0ce4e13c1b7f68685b72db4a453477e1f12ab9de4adcfb3a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _WizardViewState._pageController

`field late final PageController` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:48–48`

**Vstup / inicializace:** initState: PageController()

**Význam:** Místní řízení PageView; není perzistovaný WizardController V2.

**Vazby:** initState; _animateToPage/build; dispose

**Jednotka:** UI controller

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _StepIndicator.currentStep

`field final int` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:123–123`

**Vstup / inicializace:** required constructor argument

**Význam:** Poslední vizuálně aktivní index v podmínce i<=currentStep; platný v1 rozsah 0–5 dodává caller.

**Vazby:** constructor; build/@generate

**Jednotka:** index od 0

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _StepIndicator.totalSteps

`field final int` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:124–124`

**Vstup / inicializace:** required constructor argument

**Význam:** Počet generovaných segmentů; dnešní caller předává WizardState.totalSteps=6.

**Vazby:** constructor; build/List.generate

**Jednotka:** počet

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _BottomBar.l10n

`field final AppLocalizations` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:157–157`

**Vstup / inicializace:** required constructor argument

**Význam:** Zachycený překladač popisků Zpět/Přeskočit/Další/Hotovo pro tuto instanci.

**Vazby:** constructor; build/@builder

**Jednotka:** lokalizační objekt

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _TargetRangePreview.low

`field final double` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:468–468`

**Vstup / inicializace:** required constructor argument

**Význam:** Dolní zobrazovaný cíl použitý pro vizuální zlomek low/totalMax; bez zdejší validace hodnoty.

**Vazby:** constructor; build

**Jednotka:** mmol/L nebo mg/dL podle unit

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _TargetRangePreview.high

`field final double` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:469–469`

**Vstup / inicializace:** required constructor argument

**Význam:** Horní zobrazovaný cíl; s low určuje zelený rozdíl zlomků. Není načtené CGM maximum.

**Vazby:** constructor; build

**Jednotka:** mmol/L nebo mg/dL podle unit

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _TargetRangePreview.unit

`field final String` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:470–470`

**Vstup / inicializace:** required constructor argument

**Význam:** Pouze mmol/L volí totalMax = 15, jiný řetězec větev 270. Nejde o jednotkový validátor.

**Vazby:** constructor; build

**Jednotka:** kód zobrazovací jednotky

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _PenOption.title

`field final String` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:594–594`

**Vstup / inicializace:** required constructor argument

**Význam:** Zobrazený název varianty pera, bez potvrzení fyzického modelu.

**Vazby:** constructor; build/Text

**Jednotka:** text

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _PenOption.subtitle

`field final String` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:595–595`

**Vstup / inicializace:** required constructor argument

**Význam:** Doplňující popis varianty z aktuálního callera/lokalizace.

**Vazby:** constructor; build/ListTile

**Jednotka:** text

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _PenOption.icon

`field final IconData` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:596–596`

**Vstup / inicializace:** required constructor argument

**Význam:** Prezentační ikona pera, nikoli výsledek NFC.

**Vazby:** constructor; build/Icon

**Jednotka:** UI konstanta

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _PenOption.isSelected

`field final bool` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:597–597`

**Vstup / inicializace:** required constructor argument

**Význam:** Určuje barvu/elevation a check-circle, ne uloženou novou PenConfig.

**Vazby:** constructor; build

**Jednotka:** vizuální příznak

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _PenOption.onTap

`field final VoidCallback` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:598–598`

**Vstup / inicializace:** required constructor argument

**Význam:** Předaná volba typu; při vytvoření karty se nevolá. Contextový návrat void neznamená čekání na Future zahájený uvnitř.

**Vazby:** constructor; build předává ListTile.onTap

**Jednotka:** callback bez parametrů

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _PenOption.enabled

`field final bool` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:601–601`

**Vstup / inicializace:** fixed true, not a constructor parameter

**Význam:** Zachovaná vzhledová větev má nyní vždy aktivní hodnotu. Dřívější constructor enabled = false není současné API této karty.

**Vazby:** deklarace; build opacity/badge/onTap

**Jednotka:** příznak, pevně true

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _SensorOption.title

`field final String` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:725–725`

**Vstup / inicializace:** required constructor argument

**Význam:** Název jedné omezené nabídky senzoru V1.

**Vazby:** constructor; build/Text

**Jednotka:** text

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _SensorOption.subtitle

`field final String` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:726–726`

**Vstup / inicializace:** required constructor argument

**Význam:** Popis připojení nebo Brzy k dispozici; zobrazení samo nezjišťuje online stav.

**Vazby:** constructor; build/ListTile

**Jednotka:** text

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _SensorOption.isSelected

`field final bool` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:727–727`

**Vstup / inicializace:** required constructor argument

**Význam:** Vybraný vzhled; disabled Libre3/G7 dostávají v současném calleru vždy false.

**Vazby:** constructor; build barva/elevation/check

**Jednotka:** vizuální příznak

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _SensorOption.onTap

`field final VoidCallback` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:728–728`

**Vstup / inicializace:** required constructor argument

**Význam:** Požadovaný callback karty; při enabled = false se předání na ListTile nahradí null.

**Vazby:** constructor; build forwarding

**Jednotka:** callback bez parametrů

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _SensorOption.enabled

`field final bool` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:729–729`

**Vstup / inicializace:** constructor optional, default true

**Význam:** Na rozdíl od _PenOption jde o skutečný parametr: false zeslabí kartu, přidá badge a odebere tap.

**Vazby:** constructor; build opacity/badge/onTap

**Jednotka:** příznak

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _InfoCard.text

`field final String` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:782–782`

**Vstup / inicializace:** required constructor argument

**Význam:** Doslovný zobrazovaný informační obsah; nemá callback potvrzení ani perzistovaný flag přečtení.

**Vazby:** constructor; build/Text

**Jednotka:** text

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _Step5LluState._emailController

`field late final TextEditingController` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:825–825`

**Vstup / inicializace:** initState: empty controller

**Význam:** Místní text emailu; první builder jej jednou předvyplní ze state. Nepřebírá automaticky každou pozdější změnu state.

**Vazby:** initState; první builder/textové editace; dispose

**Jednotka:** UI text controller

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _Step5LluState._passwordController

`field late final TextEditingController` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:826–826`

**Vstup / inicializace:** initState: empty controller

**Význam:** Místní heslový text zobrazovaný s obscureText; nebylo čteno žádné skutečné heslo a kód jej ze storage zde nepředvyplňuje.

**Vazby:** initState; editace pole; dispose

**Jednotka:** citlivý UI text controller

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _Step5LluState._initialized

`field bool` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:827–827`

**Vstup / inicializace:** false

**Význam:** Jednorázová brána zkopírování emailu ze state do controlleru; první builder přepne na true.

**Vazby:** deklarace; _Step5LluState build/@builder

**Jednotka:** místní lifecycle příznak

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _LluStatusIndicator.status

`field final LluLoginStatus` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:974–974`

**Vstup / inicializace:** required constructor argument

**Význam:** Jeden ze čtyř sdílených LLU stavů; není výsledek zde nově provedeného online ověření.

**Vazby:** constructor; build/switch

**Jednotka:** enum

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## _LluStatusIndicator.error

`field final String` · `mobile/lib/presentation/pages/wizard/wizard_page.dart:975–975`

**Vstup / inicializace:** required constructor argument

**Význam:** Prázdná hodnota skryje detail chyby; dva známé kódy se lokalizují, jiný řetězec se vypíše.

**Vazby:** constructor; build error větev

**Jednotka:** chybový text/kód

**Zdrojový pin:** `465c6d223565d3e5aa0cbce15fddfd44502b9ec73d218fe6f0b9f518740647a3`. Sekundární deklarace; sama není další funkce ani potvrzený persistentní zápis.

## Callbackový protokol volby osoby

```dart
typedef WizardLluPatientChooser = Future<String?> Function(List<LluPatientOption> patients, bool notFound);
```

Callback pro výběr osoby; vrátí ID nebo null, není to nová raw funkce. Oba vstupy callbacku jsou povinné, nullable je případný výsledek.

Konkrétní implementace V1 otevře modal a vrátí ID nebo null; V2 má vlastní caller stejného protokolu. Definice typu není nové připojení ani nový záznam osoby.

## Role WizardPage.build.@create:1

[SYMBOL-1bd630265ae3223d](pruvodce-starsi-stranka.md#symbol-1bd630265ae3223d) · `callback_literal`

**Zachycené hodnoty:** outer BuildContext context.

**Výsledek:** WizardCubit, nikoli Future: cascade vrací receiver, i když loadExisting samo vrací Future.

**Účinky:** Vytvoření stavu a zahájení načítání, případného GET profilu a místních zápisů přes loadExisting.

**Čas:** Synchronně vrací Cubit dříve, než nutně doběhne načítání; provider jej později close-uje.

**Meze:** Nenese await/catch načítání; chyba DI nebo locale může být synchronní a chyba load Future není touto factory převedena na UI stav. Nepoužívá V2 restore wrapper.

## Role _WizardViewState.build.@listenWhen:1

[SYMBOL-7d7c623df30b3171](pruvodce-starsi-stranka.md#symbol-7d7c623df30b3171) · `callback_literal`

**Zachycené hodnoty:** Žádné vnější hodnoty.

**Výsledek:** bool: prev.currentStep != curr.currentStep.

**Účinky:** Bez mutace, I/O nebo animace; pouze podmínka následujícího listeneru.

**Čas:** Synchronně při posuzování změny emitnutého stavu, bez await.

**Meze:** Není buildWhen a nebrání přestavbě formuláře při jiných změnách. Neověřuje platnost indexu nebo splnění kroku.

## Role _WizardViewState.build.@listener:1

[SYMBOL-49a631135f091904](pruvodce-starsi-stranka.md#symbol-49a631135f091904) · `callback_literal`

**Zachycené hodnoty:** this._animateToPage.

**Výsledek:** void, protože volaná _animateToPage vrací void; nevrací potvrzení konce animace.

**Účinky:** Nepřímo řízení PageView polohy. Bez ukládání dat nebo síťového požadavku.

**Čas:** Synchronní předání; podkladový animate Future není tímto listenerem awaitován.

**Meze:** Nemá vlastní mounted/hasClients guard nebo catch; spoléhá na platný lifecycle State/controlleru. Neprovádí validaci kroku.

## Role _WizardViewState.build.@builder:1

[SYMBOL-bd3fcc8584f3a45d](pruvodce-starsi-stranka.md#symbol-bd3fcc8584f3a45d) · `callback_literal`

**Zachycené hodnoty:** l10n, this._pageController.

**Výsledek:** Scaffold se SafeArea/Column, indikátorem, Expanded PageView a _BottomBar.

**Účinky:** UI popis bez přímého storage/API volání. Tlačítkové a připojovací efekty jsou ve vlastních callbackách.

**Čas:** Synchronně při přestavbě; listener se zvlášť filtruje podle indexu, tento builder vlastní buildWhen nemá.

**Meze:** Neobsahuje V2 filtr kroků, obnovu progresu ani validační gate. Samotné vykreslení závěru nepotvrzuje uložené nastavení.

## Role _StepIndicator.build.@generate:1

[SYMBOL-8c679f38628af552](pruvodce-starsi-stranka.md#symbol-8c679f38628af552) · `callback_literal`

**Zachycené hodnoty:** this.currentStep, theme.

**Výsledek:** Expanded obsahující Container segmentu; nejde o bool predikát nebo async callback.

**Účinky:** Pouze alokace widgetového popisu segmentu. Nekliká na krok a nezvyšuje index.

**Čas:** Synchronně jednou pro každý generovaný index při tomto build; nic nepersistuje mezi průchody.

**Meze:** Spoléhá na indexy generované platným totalSteps. Aktivní vzhled neprokazuje dokončenou validaci nebo uložené údaje.

## Role _BottomBar.build.@builder:1

[SYMBOL-72b4b439daaa8d3b](pruvodce-starsi-stranka.md#symbol-72b4b439daaa8d3b) · `callback_literal`

**Zachycené hodnoty:** this.l10n.

**Výsledek:** Padding s Row tlačítek a Spacer.

**Účinky:** Registruje přímé tear-off a dva async handlery. Samotné sestavení neukládá flag ani nestartuje sync.

**Čas:** Synchronní přestavba podle stavu; efekty jednotlivých kliknutí probíhají až později.

**Meze:** isSaving zde neblokuje automaticky Zpět/Další/skip. Žádná V2 brána nebo kontrola vyplněného připojení.

## Role _BottomBar.build.@builder:1.@onPressed:1

[SYMBOL-169b820069a4595f](pruvodce-starsi-stranka.md#symbol-169b820069a4595f) · `callback_literal`

**Zachycené hodnoty:** cubit, context.

**Výsledek:** Asynchronní dokončení těla (`Future<void>`); framework onPressed nečeká na jeho výsledek.

**Účinky:** Může zapsat completed flag, zahájit obecný sync a navigovat. Nedělá rollback dřívějších voleb a nevolá plné completeWizard.

**Čas:** Nejprve await flagu, potom neblokující sync a mounted navigace. Má možnost pokračovat po zániku původního UI, ale go se tehdy přeskočí.

**Meze:** Chyba awaitovaného skipu nebo synchronního getIt/navigace zde nemá catch. Catch na sync neřeší selhání flagu. Odchod nečeká na úspěch synchronizace.

## Role _BottomBar.build.@builder:1.@onPressed:1.@catchError:1

[SYMBOL-2bbdd3966768a998](pruvodce-starsi-stranka.md#symbol-2bbdd3966768a998) · `callback_literal`

**Zachycené hodnoty:** Žádné vnější hodnoty.

**Výsledek:** Const SyncResult(error:'skip-sync'); není to void, bool nebo potvrzení úspěchu.

**Účinky:** Žádný zápis, další síť, emise ani uživatelská hláška. Navazující Future není callerem dále čten.

**Čas:** Synchronní fallback až při chybě Future, případně po odchodu na dashboard.

**Meze:** Zachytí pouze chybu připojeného sync Future; normálně vrácený SyncResult(error:'offline') tímto callbackem neprochází. Nevrací zpět skip nebo navigaci.

## Role _BottomBar.build.@builder:1.@callback:1

[SYMBOL-468ac11b0c5d4bbd](pruvodce-starsi-stranka.md#symbol-468ac11b0c5d4bbd) · `callback_literal`

**Zachycené hodnoty:** cubit, context.

**Výsledek:** Asynchronní dokončení těla (`Future<void>`); pro onPressed se nepoužívá návratová hodnota ani potvrzení sync.

**Účinky:** Plný dokončovací tok Cubitu, potom obecný sync a navigace. Tato síťová činnost nevzniká jen zobrazením _Step6Done.

**Čas:** Navigace čeká na lokální completeWizard, nikoli na jeho profile PUT/heartbeat ani následný sync. Mounted se kontroluje až před go.

**Meze:** Disabled při zachyceném state.isSaving, ale metoda nemá vlastní zámek nebo catch chyb completeWizard. Completed flag a dílčí zápisy mohou před pozdější chybou již existovat.

## Role _BottomBar.build.@builder:1.@callback:1.@catchError:1

[SYMBOL-f744f51b3fbfd911](pruvodce-starsi-stranka.md#symbol-f744f51b3fbfd911) · `callback_literal`

**Zachycené hodnoty:** Žádné vnější hodnoty.

**Výsledek:** Const SyncResult(error:'wizard-sync') s výchozími nulovými počty a fullSuccessfalse.

**Účinky:** Bez dalšího zápisu/navigace. Chyba se touto hodnotou nepřeposílá do viditelného stavu průvodce.

**Čas:** Běží až po odmítnutí Future a není awaitován průvodcem; může skončit po odchodu stránky.

**Meze:** Zdejší catch řeší jen výjimku Future, ne běžný partial/offline SyncResult nebo předchozí lokální chybu. Nevytváří doklad synchronizovaného profilu.

## Role _Step1Welcome.build.@builder:1

[SYMBOL-15d0d1d2ef3b39a7](pruvodce-starsi-stranka.md#symbol-15d0d1d2ef3b39a7) · `callback_literal`

**Zachycené hodnoty:** l10n, theme.

**Výsledek:** Padding s Column uvítacích textů a `SegmentedButton<String>`.

**Účinky:** Žádný zápis při sestavení. Změna locale je až efekt jazykového handleru a Cubitu.

**Čas:** Synchronně při přestavbě tohoto kroku; asynchronní load může později dodat jiný jazykový stav.

**Meze:** Předpokládá dostupný provider a podporovanou vybranou hodnotu. Není inicializace účtu nebo validace ostatních kroků.

## Role _Step1Welcome.build.@builder:1.@onSelectionChanged:1

[SYMBOL-1cd9f79a4f7f4d83](pruvodce-starsi-stranka.md#symbol-1cd9f79a4f7f4d83) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** void callback; spustí Future setLanguage, ale blok jej nevrací ani neawaituje.

**Účinky:** Nepřímo emise jazyka, locale a místní zápis přes Cubit/Notifier. Callback sám neukládá jiné nastavení.

**Čas:** Setter je zahájen při interakci; přechod Další na jeho Future výslovně nečeká.

**Meze:** Prázdná množina může selhat na first; není zde catch async zápisu. Viditelný výběr není samostatným potvrzením úspěšné persistence.

## Role _Step2Glucose.build.@builder:1

[SYMBOL-67168e6c4abf9261](pruvodce-starsi-stranka.md#symbol-67168e6c4abf9261) · `callback_literal`

**Zachycené hodnoty:** l10n, theme.

**Výsledek:** SingleChildScrollView s cílovými a trendovými slidery, vysvětlením a _TargetRangePreview.

**Účinky:** Pouze UI a registrace callbacků. Dataflow do storage/API určuje Cubit, ne tento render.

**Čas:** Synchronně pro jeden immutable state snapshot; callbacky low/high zachycují isMmol z tohoto sestavení.

**Meze:** Nevaliduje cíle při Další a nepřepíše stav z clampu. Trendové prahy jsou kanonicky mmol/L i tehdy, když starý suffix říká mg/dL. Nenabízí restoreRecommendedTargets.

## Role _Step2Glucose.build.@builder:1.@onSelectionChanged:1

[SYMBOL-1328373573d5cae1](pruvodce-starsi-stranka.md#symbol-1328373573d5cae1) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** void callback; `Future<void>` setGlucoseUnit je zde ignorovaný.

**Účinky:** Nepřímo převedený stav a místní zápisy jednotky/low/high. Absolutní trendové prahy se tímto handlerem nepřevádějí.

**Čas:** Zahájí asynchronní setter při volbě; další UI akce na jeho dokončení nejsou zde navázány.

**Meze:** Nemá guard prázdné množiny ani catch chyb setteru. Jedna hodnota v UI neznamená atomické uložení všech tří klíčů.

## Role _Step2Glucose.build.@builder:1.@onChanged:1

[SYMBOL-8837fe2c54f9fb5e](pruvodce-starsi-stranka.md#symbol-8837fe2c54f9fb5e) · `callback_literal`

**Zachycené hodnoty:** cubit, isMmol.

**Výsledek:** Kontextový void onChanged; výraz zahájí `Future<void>` setGlucoseTargetLow, framework jej neawaituje.

**Účinky:** Nepřímo emise a kanonický místní zápis low přes setter; zde žádný samostatný profilový PUT nebo změna high.

**Čas:** Zaokrouhlení proběhne synchronně při události; potom se zahájí asynchronní setter bez čekání na jeho dokončení. isMmol je zachycená hodnota konkrétního sestavení builderu.

**Meze:** Počet desetinných míst je UI formát, ne klinická validace. Sám nehlídá finite/rozsah/vztah k high a nechytá chyby setteru.

## Role _Step2Glucose.build.@builder:1.@onChanged:2

[SYMBOL-3e43ca2c8fc3aa48](pruvodce-starsi-stranka.md#symbol-3e43ca2c8fc3aa48) · `callback_literal`

**Zachycené hodnoty:** cubit, isMmol.

**Výsledek:** Void callback kontextu Slideru; zahájený `Future<void>` setGlucoseTargetHigh se nepoužije jako potvrzení.

**Účinky:** Nepřímý zápis pouze horního cíle a změna stavu; nedělá vlastní zápis alarm threshold.

**Čas:** Zaokrouhlení synchronní, persistence asynchronní přes setter; na její dokončení Další výslovně nečeká.

**Meze:** Nenese low<high/finite kontrolu nebo catch. Při změně jednotky za běhu není tento callback obecnou serializační branou.

## Role _Step2Glucose.build.@builder:1.@onChanged:3

[SYMBOL-60f30069c1afbead](pruvodce-starsi-stranka.md#symbol-60f30069c1afbead) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** Void onChanged; setter vrací ignorovaný `Future<void>`.

**Účinky:** Nepřímo stav a dvě místní kopie absolutního mmol/L prahu přes _settings.

**Čas:** Synchronní formát a zahájení async zápisu při každém eventu, bez debounce či mutexu.

**Meze:** mg/dL suffix starého UI neznamená mg/dL vstup této logiky. Nejde o mmol/L/min; bez vlastního catch nebo ověření doručení alarmu.

## Role _Step2Glucose.build.@builder:1.@onChanged:4

[SYMBOL-aa831bb8221e1d72](pruvodce-starsi-stranka.md#symbol-aa831bb8221e1d72) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** Void onChanged s neawaitovaným `Future<void>` setAlertFallingThreshold.

**Účinky:** Nepřímo změna stavu, secure-storage a kanonického prefs prahu v mmol/L.

**Čas:** Synchronní event část, potom async persistence bez čekání nebo vlastní obsluhy chyby.

**Meze:** Není to rychlost poklesu ani klinická kontrola hodnoty. UI label při mg/dL a skutečná interpretace čísel se liší; zde se to neopravuje.

## Role _Step3Pen.build.@builder:1

[SYMBOL-befcd4d436373b3b](pruvodce-starsi-stranka.md#symbol-befcd4d436373b3b) · `callback_literal`

**Zachycené hodnoty:** l10n, theme.

**Výsledek:** Padding s Column tří _PenOption a případných _InfoCard.

**Účinky:** Bez zápisu nebo skenu při renderu. Jen registry předaných tap callbacků.

**Čas:** Synchronně pro dodaný snapshot penType; pozdější uložení volby běží v Cubitu.

**Meze:** Nezakládá PenConfig ani dávku. Text omezeného ověření EchoPlus není důkaz nového zařízení otestovaného v dokumentačním běhu.

## Role _Step3Pen.build.@builder:1.@onTap:1

[SYMBOL-88cba44f6862fe00](pruvodce-starsi-stranka.md#symbol-88cba44f6862fe00) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** Kontextový VoidCallback; výraz zahájí Future setPenType, který karta neawaituje.

**Účinky:** Nepřímý stav/storage pen_type; žádný NFC import nebo účetní pohyb náplně.

**Čas:** Zahájení setteru při tap; jeho dokončení není podmínkou běžného Další.

**Meze:** Nezachytí chybu setteru a neověřuje fyzické pero. Výběr typu není přidáním konkrétního pera do seznamu.

## Role _Step3Pen.build.@builder:1.@onTap:2

[SYMBOL-11b1770c6c509ea6](pruvodce-starsi-stranka.md#symbol-11b1770c6c509ea6) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** VoidCallback kontextu karty; neawaitovaný Future setPenType.

**Účinky:** Nepřímá změna pen_type a následně vybraný vzhled/vysvětlivka; neprovádí načtení dávky.

**Čas:** Synchronně zahájí async setter při interakci; žádné vlastní čekání na NFC.

**Meze:** Výběr sám nedokládá klinickou nebo hardware validaci EchoPlus. Nemá catch zápisu ani modelové párování pera.

## Role _Step3Pen.build.@builder:1.@onTap:3

[SYMBOL-e1352b34126fb789](pruvodce-starsi-stranka.md#symbol-e1352b34126fb789) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** Void callback s ignorovaným Future setPenType.

**Účinky:** Místní typ a paměťový stav přes setter; dříve vytvořená pera touto funkcí nezanikají.

**Čas:** Event pouze zahájí uložení; průvodce nemusí čekat před dalším krokem.

**Meze:** Není kompletní odpojení zařízení nebo úklid již načtených dat. Případnou chybu zápisu callback neobsluhuje.

## Role _Step4Sensor.build.@builder:1

[SYMBOL-1a7e90ef91412cbc](pruvodce-starsi-stranka.md#symbol-1a7e90ef91412cbc) · `callback_literal`

**Zachycené hodnoty:** l10n, theme.

**Výsledek:** Padding s Column čtyř _SensorOption.

**Účinky:** Žádné automatické připojení nebo zápis při renderu; dvě aktivní akce míří pouze na setSensorType.

**Čas:** Synchronní render; seznam šesti stran PageView tímto není upravován.

**Meze:** Není to úplný katalog dnešních CGM podporovaných jinde. Zdejší seznam ani jeho vzhled neověřují připojení nebo oprávnění.

## Role _Step4Sensor.build.@builder:1.@onTap:1

[SYMBOL-1d1e7f0d471a9b60](pruvodce-starsi-stranka.md#symbol-1d1e7f0d471a9b60) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** Kontextový VoidCallback s neawaitovaným Future setSensorType.

**Účinky:** Nepřímý zápis sensor_type a změna stavu; může změnit vybraný vzhled.

**Čas:** Zahájí async setter při tap, bez čekání na fyzický senzor.

**Meze:** Nevyplní cloudové údaje a nezaručí příjem měření. Zastaralý BLE komentář není popisem této akce; dnešní text nabídky odkazuje na internetový LLU.

## Role _Step4Sensor.build.@builder:1.@onTap:2

[SYMBOL-80ef9dbf23c36cb0](pruvodce-starsi-stranka.md#symbol-80ef9dbf23c36cb0) · `callback_literal`

**Zachycené hodnoty:** Žádné vnější hodnoty.

**Výsledek:** void; žádná návratová data nebo Future.

**Účinky:** Žádný zápis, změna sensorType, login nebo navigace.

**Čas:** Synchronní no-op i při hypotetickém přímém zavolání; v běžné známé UI vazbě se nespouští.

**Meze:** Přítomnost raw callbacku není dosažitelná podporovaná akce Libre3 na této stránce. Neznamená nepodporu Libre3 v celé aplikaci.

## Role _Step4Sensor.build.@builder:1.@onTap:3

[SYMBOL-28629a450172ca24](pruvodce-starsi-stranka.md#symbol-28629a450172ca24) · `callback_literal`

**Zachycené hodnoty:** Žádné vnější hodnoty.

**Výsledek:** void bez výsledku či potvrzení.

**Účinky:** Nedělá nic s Dexcom účtem, lokálním source type nebo měřením.

**Čas:** Synchronní prázdný callback; žádná odložená práce.

**Meze:** Nelze jej vydávat za připojení Dexcom. Zdejší historická nabídka je oddělená od dnešní aktivní V2 a senzorových stránek.

## Role _Step4Sensor.build.@builder:1.@onTap:4

[SYMBOL-34192b1c23b6aa61](pruvodce-starsi-stranka.md#symbol-34192b1c23b6aa61) · `callback_literal`

**Zachycené hodnoty:** cubit.

**Výsledek:** Void callback kontextu karty s ignorovaným Future setSensorType.

**Účinky:** Nepřímo uloží sensor_type a změní state. Nesmaže dřívější CGM data ani existující připojení.

**Čas:** Zahájí zápis při tap; může zůstat nezávislý na jiné už běžící CGM činnosti.

**Meze:** Tato volba není skutečné odpojení polleru nebo serverové zálohy a neskryje následující LLU stránku V1.

## Role _Step5LluState.build.@builder:1

[SYMBOL-86996386674ffd85](pruvodce-starsi-stranka.md#symbol-86996386674ffd85) · `callback_literal`

**Zachycené hodnoty:** l10n, theme, this._emailController, this._initialized, this._passwordController.

**Výsledek:** SingleChildScrollView s varováním, textovými poli, login tlačítkem a _LluStatusIndicator.

**Účinky:** Mění pouze místní controller/initialized a registruje akce. Připojení a persistence začínají až tlačítkovým callbackem/Cubitem.

**Čas:** Synchronní render; jednorázové předvyplnění po dobu této State instance. V době asynchronního load se může zafixovat dosavadní email.

**Meze:** Pozdější změny emailu v state controller automaticky nezrcadlí. Formulář sám neověřuje email pattern a nemá finally pro každou login výjimku.

## Role _Step5LluState.build.@builder:1.@callback:1

[SYMBOL-411554941053112a](pruvodce-starsi-stranka.md#symbol-411554941053112a) · `callback_literal`

**Zachycené hodnoty:** cubit, context.

**Výsledek:** Kontextový onPressed void; výraz volá `Future<void>` lluLogin, framework jej zde neawaituje.

**Účinky:** Nepřímo cloudový pokus, případný dialog, stav UI a podmíněné uložení údajů/historie podle Cubitu.

**Čas:** Zahájí asynchronní tok při kliknutí; čekání na síť/dialog/history řídí Cubit, ne tento expression callback.

**Meze:** Tlačítko je disabled pouze pro loggingIn stav. Tato closure nemá vlastní try/catch, email validátor ani odpojovací logiku; budoucí chyby se zde nemění na Snackbar.

## Role _Step5LluState.build.@builder:1.@callback:1.@choosePatient:1

[SYMBOL-0de02620f40e5f3d](pruvodce-starsi-stranka.md#symbol-0de02620f40e5f3d) · `callback_literal`

**Zachycené hodnoty:** context.

**Výsledek:** `Future<String?>`: null při unmounted nebo zrušení dialogu, jinak vybrané patientId.

**Účinky:** Otevření UI dialogu; sama nepíše přihlašovací údaje, nepřipojuje poller a nevolá server.

**Čas:** Async návrat čeká na rozhodnutí dialogu; při notFound může caller celý výběr opakovat bez zdejšího limitu.

**Meze:** Mounted kontrola je před zobrazením, ne obecná generační kontrola celého připojení. Zrušení je null, nikoli prázdná identita nebo důkaz nulových účinků dřívějšího cloudového pokusu.

## Role WizardCubit.completeWizard.@catchError:1

[SYMBOL-7ec17be402b0d856](pruvodce-sdileny-cubit.md#symbol-7ec17be402b0d856) · `callback_literal`

**Zachycené hodnoty:** lowMmol, highMmol.

**Výsledek:** `Map<String,dynamic>` {} jako náhradní hodnota pro `Future<Map<String,dynamic>>`. Nevrací void ani úspěšný profil.

**Účinky:** Diagnostický log; žádný další zápis, rollback, UI hláška ani retry profilu.

**Čas:** Spouští se až při odmítnutí Future, případně po odchodu z průvodce. Nečeká se na něj při ukončení completeWizard.

**Meze:** Zachytává jen chybu připojeného profilového Future. Nezachytí předchozí setWizardCompleted/_saveDefaultNotifThresholds nebo chybu jiné operace. Nenahrazuje potvrzení synchronizace.

## Role WizardCubit._saveDefaultNotifThresholds.toMmol

[SYMBOL-bd6d30824cb967f8](pruvodce-sdileny-cubit.md#symbol-bd6d30824cb967f8) · `local_function_directly_called_not_callback`

**Zachycené hodnoty:** this.state.glucoseUnit.

**Výsledek:** double: pro mg/dL výsledek UserSettingsService.mgdlToMmol(v), jinak nezměněné v.

**Účinky:** Sama neukládá nic, neprovádí síť ani emit. Používá již existující konverzi CALC-LOCAL-GLUCOSE-CONVERSION.

**Čas:** Synchronní lokální funkce vytvořená pro jedno volání rodiče; čte stav při svém zavolání, nemá await ani vlastní životní cyklus.

**Meze:** Bez range/finite validace; jiný řetězec jednotky se bere větví bez převodu. Není to nová klinická formule nebo validace cíle.

## Předané metody a další delegace

- `172`: `onPressed` → `WizardCubit.v1PreviousStep`; `void Function()`. Přímý tear-off tlačítka Zpět; jen v1 navigace.
- `193`: `onPressed` → `WizardCubit.v1NextStep`; `void Function()`. Přímý tear-off Další; bez V2 gate.
- `641`: `onTap` → `_PenOption.onTap`; `VoidCallback`. Forwarding pole; současné enabled je pevně true.
- `769`: `onTap` → `_SensorOption.onTap`; `VoidCallback?`. Při enabledfalse se místo předané funkce předá null.
- `908`: `onChanged` → `WizardCubit.setLluEmail`; `void Function(String)`. Přímý tear-off paměťového email setteru.
- `919`: `onChanged` → `WizardCubit.setLluPassword`; `void Function(String)`. Přímý tear-off paměťového password setteru.
- `373`: `choosePatient` → `WizardLluPatientChooser`; `Future<String?> Function(List<LluPatientOption>,bool)`. Předaný nullable chooser se volá jen při potřebě výběru a nenull argumentu; může se opakovat.
- `471`: `_sendHeartbeatNow` → `WizardCubit._sendHeartbeatNow`; `Future<void> Function()`. Injektovaný/defaultní callback je zahájen unawaited po alarmových zápisech.

## Syntetické hraniční scénáře

Všechny následující scénáře mají stav **NOT_EXECUTED**. Vstupy a očekávání byly jednotlivě odvozeny z přečtené implementace. Nejsou vykonaným unit testem, síťovým požadavkem, důkazem konkrétní instalace nebo osobním medicínským doporučením.

<a id="case-wizard-v1-01"></a>

### CASE-WIZARD-V1-01 — route-true

**Vstup:** WIZARD_V2 není přepsáno v sestavení; authenticated účet nemá dokončený průvodce.

**Očekávání podle kódu:** /wizard zvolí V2. Šestikrokový postup této příručky se nepoužije.

**Hranice důkazu:** Default zdroje neprokazuje hodnotu konkrétního APK.

**Jednotka:** `WizardPage` (`SYMBOL-606a4156d2364e55`). **NOT_EXECUTED**.

<a id="case-wizard-v1-02"></a>

### CASE-WIZARD-V1-02 — route-false

**Vstup:** Sestavení má WIZARD_V2=false; přístup na /wizard.

**Očekávání podle kódu:** Router vytvoří WizardPage; pořadí má šest stran a neaktivní swipe.

**Hranice důkazu:** Neprovádí se sestavení ani otevření aplikace.

**Jednotka:** `WizardPage.build` (`SYMBOL-2c738e12a034ca57`). **NOT_EXECUTED**.

<a id="case-wizard-v1-03"></a>

### CASE-WIZARD-V1-03 — load-local

**Vstup:** GET profilu neposkytne obě platné meze; místní gettery vrátí unit=mmol/L, low=4.0, high=9.0.

**Očekávání podle kódu:** Stav použije místní meze. Nevyvozuje se dostupnost serveru z místního úspěchu.

**Hranice důkazu:** Hodnoty jsou syntetické, nejsou doporučené cíle.

**Jednotka:** `WizardCubit.loadExisting` (`SYMBOL-c9cc72f5febd4816`). **NOT_EXECUTED**.

<a id="case-wizard-v1-04"></a>

### CASE-WIZARD-V1-04 — load-server

**Vstup:** Místní meze 4.0/9.0; GET profilu vrátí obě číselné meze 4.2/9.2 a high>low.

**Očekávání podle kódu:** Serverové meze přepíší místní canonical meze a následný stav, i když místní hodnoty už existovaly.

**Hranice důkazu:** Zápisy nejsou společná transakce; druhý může selhat po prvním.

**Jednotka:** `WizardCubit.loadExisting` (`SYMBOL-c9cc72f5febd4816`). **NOT_EXECUTED**.

<a id="case-wizard-v1-05"></a>

### CASE-WIZARD-V1-05 — load-profile-error

**Vstup:** GET nebo převod profilu vyhodí uvnitř jeho try chybu.

**Očekávání podle kódu:** Profilová část je zachycena; pokračuje místními načtenými hodnotami. To není obecný catch všech getterů a emitů.

**Hranice důkazu:** Neprovádí se HTTP ani simulace chyby.

**Jednotka:** `WizardCubit.loadExisting` (`SYMBOL-c9cc72f5febd4816`). **NOT_EXECUTED**.

<a id="case-wizard-v1-06"></a>

### CASE-WIZARD-V1-06 — load-race

**Vstup:** loadExisting běží; uživatel mezitím změní volbu, než skončí jeho čekání.

**Očekávání podle kódu:** Factory na Future nečeká. Pozdější emit načteného stavu může přepsat souběžnou editaci; není zde společný revizní guard.

**Hranice důkazu:** Podmíněná mez souběhu, nikoli prokázaný incident.

**Jednotka:** `WizardPage.build.@create:1` (`SYMBOL-1bd630265ae3223d`). **NOT_EXECUTED**.

<a id="case-wizard-v1-07"></a>

### CASE-WIZARD-V1-07 — language

**Vstup:** setLanguage dostane sk; pozdější write notifieru selže.

**Očekávání podle kódu:** Cubit už emitoval sk; dokončení místního uložení není tímto emitem prokázané.

**Hranice důkazu:** Detekce locale sama notifier ani úložiště nemění.

**Jednotka:** `WizardCubit.setLanguage` (`SYMBOL-9a03da9abdb0e5ef`). **NOT_EXECUTED**.

<a id="case-wizard-v1-08"></a>

### CASE-WIZARD-V1-08 — language-unsupported

**Vstup:** detectLanguage dostane de.

**Očekávání podle kódu:** Detekce nepřijme nepodporovaný kód; stav se touto větví nezmění.

**Hranice důkazu:** Následné loadExisting je samostatná operace.

**Jednotka:** `WizardCubit.detectLanguage` (`SYMBOL-b76062244347fe36`). **NOT_EXECUTED**.

<a id="case-wizard-v1-09"></a>

### CASE-WIZARD-V1-09 — unit-same

**Vstup:** state.glucoseUnit=mmol/L; setGlucoseUnit(mmol/L).

**Očekávání podle kódu:** Zapíše jednotku a vrátí se bez přepočtu mezí.

**Hranice důkazu:** Není to reset na výchozí cíle.

**Jednotka:** `WizardCubit.setGlucoseUnit` (`SYMBOL-6183223ee873a609`). **NOT_EXECUTED**.

<a id="case-wizard-v1-10"></a>

### CASE-WIZARD-V1-10 — unit-change

**Vstup:** state má mmol/L a syntetické meze; volba mg/dL.

**Očekávání podle kódu:** Nejprve se vytvoří canonical hodnoty, pak display hodnoty, emitne se nový stav a zapisuje jednotka i canonical meze.

**Hranice důkazu:** Převod a zaokrouhlení mohou ztratit přesnost; zde se nepřehrává numerický test.

**Jednotka:** `WizardCubit.setGlucoseUnit` (`SYMBOL-6183223ee873a609`). **NOT_EXECUTED**.

<a id="case-wizard-v1-11"></a>

### CASE-WIZARD-V1-11 — targets-ui-clamp

**Vstup:** Stav low leží mimo rozsah posuvníku; otevře se krok Cíle glykémie.

**Očekávání podle kódu:** Thumb použije clamp. Pouhé vykreslení nepřepíše uložený stav na krajní hodnotu.

**Hranice důkazu:** UI rozsah není klinická přijatelnost.

**Jednotka:** `_Step2Glucose.build.@builder:1` (`SYMBOL-67168e6c4abf9261`). **NOT_EXECUTED**.

<a id="case-wizard-v1-12"></a>

### CASE-WIZARD-V1-12 — target-setter

**Vstup:** Přímý caller předá setGlucoseTargetLow hodnotu vyšší než aktuální high.

**Očekávání podle kódu:** Setter sám nekontroluje low<high; emitne a uloží hodnotu převedenou podle jednotky.

**Hranice důkazu:** Tento příklad není pokyn takový cíl používat.

**Jednotka:** `WizardCubit.setGlucoseTargetLow` (`SYMBOL-f07ba09aed070fc9`). **NOT_EXECUTED**.

<a id="case-wizard-v1-13"></a>

### CASE-WIZARD-V1-13 — restore-targets

**Vstup:** V2 caller stiskne obnovu doporučených mezí.

**Očekávání podle kódu:** Použije canonical 3.9/10.0, převod zobrazení a zápisy; nejde o původní WizardState 3.8/7.8. V1 toto tlačítko nemá.

**Hranice důkazu:** Název aplikace není odborné doporučení konkrétnímu pacientovi.

**Jednotka:** `WizardCubit.restoreRecommendedTargets` (`SYMBOL-059f5ddb9e36594b`). **NOT_EXECUTED**.

<a id="case-wizard-v1-14"></a>

### CASE-WIZARD-V1-14 — trend-mgdl

**Vstup:** V1 a state.glucoseUnit=mg/dL; posuvník stoupání ukazuje 6.5.

**Očekávání podle kódu:** V1 připojí suffix mg/dL, ale rozsah i setter zacházejí s canonical mmol/L; chybí převod display/canonical.

**Hranice důkazu:** Podmíněný source-only nesoulad. V2 má vlastní převod a není tímto příkladem zahrnuta.

**Jednotka:** `_Step2Glucose.build.@builder:1.@onChanged:3` (`SYMBOL-60f30069c1afbead`). **NOT_EXECUTED**.

<a id="case-wizard-v1-15"></a>

### CASE-WIZARD-V1-15 — preview

**Vstup:** low/high mají syntetické platné meze a zobrazí se náhled.

**Očekávání podle kódu:** Délky barevných částí vycházejí z omezených poměrů a flex. Nejde o podíl skutečných měření v cíli ani výpočet TIR.

**Hranice důkazu:** Není čtena historie glykémie.

**Jednotka:** `_TargetRangePreview.build` (`SYMBOL-075687e5c969717a`). **NOT_EXECUTED**.

<a id="case-wizard-v1-16"></a>

### CASE-WIZARD-V1-16 — step-bounds

**Vstup:** v1GoToStep(-1), potom v1GoToStep(6), totalSteps=6.

**Očekávání podle kódu:** Obě hodnoty jsou mimo interval a metoda je odmítne; validní 0–5 může emitnout.

**Hranice důkazu:** Jde o API bez nalezeného aktivního externího callera.

**Jednotka:** `WizardCubit.v1GoToStep` (`SYMBOL-22657ec49e951488`). **NOT_EXECUTED**.

<a id="case-wizard-v1-17"></a>

### CASE-WIZARD-V1-17 — step-next

**Vstup:** currentStep=5; v1NextStep().

**Očekávání podle kódu:** Na posledním kroku nic neposune. Jiný svévolně poškozený index není touto equality podmínkou obecně normalizován.

**Hranice důkazu:** Není validací polí ani jejich uložení.

**Jednotka:** `WizardCubit.v1NextStep` (`SYMBOL-d3e4cc0c6476450e`). **NOT_EXECUTED**.

<a id="case-wizard-v1-18"></a>

### CASE-WIZARD-V1-18 — step-back

**Vstup:** currentStep=1; dřívější setPenType už úspěšně zapsal volbu; v1PreviousStep().

**Očekávání podle kódu:** Vrátí index na 0, dřívější volbu nevrací.

**Hranice důkazu:** PageController animace není rollback úložiště.

**Jednotka:** `WizardCubit.v1PreviousStep` (`SYMBOL-8602ee2dc78b52e5`). **NOT_EXECUTED**.

<a id="case-wizard-v1-19"></a>

### CASE-WIZARD-V1-19 — listen

**Vstup:** Předchozí a nový stav mají stejný currentStep, ale jiné cíle.

**Očekávání podle kódu:** listenWhen vrátí false; builder může aktualizovat obsah, ale listener nepřesměruje stránku.

**Hranice důkazu:** Rozlišuje se podmínka listeneru od celé přestavby UI.

**Jednotka:** `_WizardViewState.build.@listenWhen:1` (`SYMBOL-7d7c623df30b3171`). **NOT_EXECUTED**.

<a id="case-wizard-v1-20"></a>

### CASE-WIZARD-V1-20 — pen-echo

**Vstup:** Uživatel klepne na NovoPen Echo Plus.

**Očekávání podle kódu:** Callback předá novopen_echo_plus a Cubit uloží pen_type. Nevytváří PenConfig ani nenačítá dávku.

**Hranice důkazu:** Skutečná NFC podpora má samostatné podmínky; výběr ji neověřuje.

**Jednotka:** `_Step3Pen.build.@builder:1.@onTap:2` (`SYMBOL-11b1770c6c509ea6`). **NOT_EXECUTED**.

<a id="case-wizard-v1-21"></a>

### CASE-WIZARD-V1-21 — pen-none

**Vstup:** Uživatel zvolí Nemám pero / ruční zadávání.

**Očekávání podle kódu:** Zapíše se none. Nejde o smazání již načtené historie dávek.

**Hranice důkazu:** Změna výběru není mazací operace.

**Jednotka:** `_Step3Pen.build.@builder:1.@onTap:3` (`SYMBOL-e1352b34126fb789`). **NOT_EXECUTED**.

<a id="case-wizard-v1-22"></a>

### CASE-WIZARD-V1-22 — sensor-disabled

**Vstup:** Libovolný pokus o předaný no-op callback Libre3/G7.

**Očekávání podle kódu:** Tělo nic neprovede; v současném UI enabled=false navíc onTap neváže.

**Hranice důkazu:** Neznamená zákaz této služby v celé aplikaci.

**Jednotka:** `_Step4Sensor.build.@builder:1.@onTap:2` (`SYMBOL-80ef9dbf23c36cb0`). **NOT_EXECUTED**.

<a id="case-wizard-v1-23"></a>

### CASE-WIZARD-V1-23 — sensor-none

**Vstup:** Uživatel zvolí Nemám senzor.

**Očekávání podle kódu:** Uloží se sensor_type=none; metoda nevolá odpojení LLU, zastavení polling ani výmaz CGM.

**Hranice důkazu:** Samostatná připojení je potřeba posuzovat na jejich vlastní stránce.

**Jednotka:** `WizardCubit.setSensorType` (`SYMBOL-5b22de6b74103bc6`). **NOT_EXECUTED**.

<a id="case-wizard-v1-24"></a>

### CASE-WIZARD-V1-24 — llu-no-sensor

**Vstup:** V kroku senzoru byla zvolena none, potom Další.

**Očekávání podle kódu:** Stránka LibreLinkUp se v šestikrokovém pevném seznamu přesto zobrazí a lze pokračovat bez loginu.

**Hranice důkazu:** Není zde V2 filtr podle vybraného zdroje.

**Jednotka:** `_WizardViewState.build.@builder:1` (`SYMBOL-bd3fcc8584f3a45d`). **NOT_EXECUTED**.

<a id="case-wizard-v1-25"></a>

### CASE-WIZARD-V1-25 — email-once

**Vstup:** První builder má prázdný e-mail; loadExisting jej doplní později.

**Očekávání podle kódu:** Inicializace controlleru proběhla jen jednou; pozdější emit sám text controlleru znovu nepřepíše.

**Hranice důkazu:** Nejde o opakovanou synchronizaci controlleru s Cubitem.

**Jednotka:** `_Step5LluState.build.@builder:1` (`SYMBOL-86996386674ffd85`). **NOT_EXECUTED**.

<a id="case-wizard-v1-26"></a>

### CASE-WIZARD-V1-26 — credentials-edit

**Vstup:** Uživatel zadá syntetický e-mail a heslo do polí.

**Očekávání podle kódu:** onChanged mění Cubit stav; tyto settery samotné neukládají credentials.

**Hranice důkazu:** Žádné skutečné údaje nebyly zadávány ani čteny.

**Jednotka:** `WizardCubit.setLluEmail` (`SYMBOL-3d5934b28bddda7a`). **NOT_EXECUTED**.

<a id="case-wizard-v1-27"></a>

### CASE-WIZARD-V1-27 — llu-empty

**Vstup:** Email je prázdný nebo password je prázdný.

**Očekávání podle kódu:** lluLogin nastaví missing-credentials error a nevolá připojení. Pouhé whitespace však isEmpty neodmítá.

**Hranice důkazu:** V1 zde nemá samostatný e-mailový pattern validator ani trim.

**Jednotka:** `WizardCubit.lluLogin` (`SYMBOL-0e304816e86fe611`). **NOT_EXECUTED**.

<a id="case-wizard-v1-28"></a>

### CASE-WIZARD-V1-28 — llu-choice-cancel

**Vstup:** Služba vrátí needsPatientChoice; dialog skončí Cancel/null.

**Očekávání podle kódu:** Cubit nastaví chybový stav a vrátí se před svými zápisy e-mailu/hesla. Dřívější účinky služby tím nejsou automaticky vráceny.

**Hranice důkazu:** Dialog má barrierDismissible=false; null není výběr osoby.

**Jednotka:** `WizardCubit.lluLogin` (`SYMBOL-0e304816e86fe611`). **NOT_EXECUTED**.

<a id="case-wizard-v1-29"></a>

### CASE-WIZARD-V1-29 — llu-missing-chooser

**Vstup:** Služba chce vybrat osobu, ale callback choosePatient nebyl předán.

**Očekávání podle kódu:** Login skončí příslušnou chybou bez dodatečného řešení výběru.

**Hranice důkazu:** Volitelný callback je protokol, nikoli zaručená dostupnost dialogu.

**Jednotka:** `WizardCubit.lluLogin` (`SYMBOL-0e304816e86fe611`). **NOT_EXECUTED**.

<a id="case-wizard-v1-30"></a>

### CASE-WIZARD-V1-30 — llu-normal-error

**Vstup:** Služba vrátí běžnou neúspěšnou odpověď, nikoli accountChanged či nevyřešenou volbu.

**Očekávání podle kódu:** Cubit nejprve uloží zadaný e-mail a heslo, pak emitne error.

**Hranice důkazu:** Neúspěšný login proto není doklad, že credentials nebyly uloženy.

**Jednotka:** `WizardCubit.lluLogin` (`SYMBOL-0e304816e86fe611`). **NOT_EXECUTED**.

<a id="case-wizard-v1-31"></a>

### CASE-WIZARD-V1-31 — llu-generation

**Vstup:** Během connectWithResult se změní účet/generace nebo služba vrátí accountChanged po předběhnutí novějším connect.

**Očekávání podle kódu:** Guard vrátí chybu pro změnu účtu před Cubit zápisy credentials; u uzavřeného Cubitu neemitne tuto chybu.

**Hranice důkazu:** Není to obecný cancellation guard před každým pozdějším await.

**Jednotka:** `WizardCubit.lluLogin` (`SYMBOL-0e304816e86fe611`). **NOT_EXECUTED**.

<a id="case-wizard-v1-32"></a>

### CASE-WIZARD-V1-32 — llu-history-error

**Vstup:** Připojení ok a zápisy credentials uspějí; fetchAndSaveHistory potom vyhodí.

**Očekávání podle kódu:** Stav už může být loggedIn; Future propaguje chybu bez obecného catch/finally. Přihlášen neprokazuje úplnou historii.

**Hranice důkazu:** Není proveden skutečný login ani history request.

**Jednotka:** `WizardCubit.lluLogin` (`SYMBOL-0e304816e86fe611`). **NOT_EXECUTED**.

<a id="case-wizard-v1-33"></a>

### CASE-WIZARD-V1-33 — llu-server-error

**Vstup:** Výsledek služby má ok=true a současně serverError.

**Očekávání podle kódu:** Cubit serverError samostatně nevyhodnocuje; loggedIn sám není potvrzením serverové zálohy.

**Hranice důkazu:** Účty a vybraná osoba se ověřují samostatně.

**Jednotka:** `WizardCubit.lluLogin` (`SYMBOL-0e304816e86fe611`). **NOT_EXECUTED**.

<a id="case-wizard-v1-34"></a>

### CASE-WIZARD-V1-34 — done-static

**Vstup:** Otevře se šestá strana před stiskem Hotovo.

**Očekávání podle kódu:** Text Vše je nastaveno! je už vidět. Vykreslení samo nevolá completeWizard.

**Hranice důkazu:** Text není důkaz úspěšného zápisu, alarmu nebo připojení.

**Jednotka:** `_Step6Done.build` (`SYMBOL-1a885fb205333e30`). **NOT_EXECUTED**.

<a id="case-wizard-v1-35"></a>

### CASE-WIZARD-V1-35 — finish-flag

**Vstup:** completeWizard zapíše completed=true; pozdější preferences write selže.

**Očekávání podle kódu:** Flag může zůstat true, saving nemusí být vrácen na false a Future selže. Chybí společná transakce/finally.

**Hranice důkazu:** Reuse FIND-D3-705; zdrojová mez, nikoli nový runtime incident.

**Jednotka:** `WizardCubit.completeWizard` (`SYMBOL-f362d32cb2cbc629`). **NOT_EXECUTED**.

<a id="case-wizard-v1-36"></a>

### CASE-WIZARD-V1-36 — finish-put

**Vstup:** Místní část completeWizard uspěje, ale profilový PUT je ještě pending.

**Očekávání podle kódu:** Cubit jej spustil unawaited a může vrátit úspěšný Future před PUT. Serverové potvrzení je samostatné.

**Hranice důkazu:** Není důkaz doručení osobních dat na server.

**Jednotka:** `WizardCubit.completeWizard` (`SYMBOL-f362d32cb2cbc629`). **NOT_EXECUTED**.

<a id="case-wizard-v1-37"></a>

### CASE-WIZARD-V1-37 — finish-catch

**Vstup:** Unawaited profile PUT skončí chybou.

**Očekávání podle kódu:** catchError vypíše chybu a vrátí prázdnou mapu; nejde o void ani opravný opakovaný zápis. Návrat catch větve není ve finish čekán.

**Hranice důkazu:** Log není doklad úspěšného uložení.

**Jednotka:** `WizardCubit.completeWizard.@catchError:1` (`SYMBOL-7ec17be402b0d856`). **NOT_EXECUTED**.

<a id="case-wizard-v1-38"></a>

### CASE-WIZARD-V1-38 — seed-types

**Vstup:** _saveDefaultNotifThresholds doběhne bez vyhozené chyby.

**Očekávání podle kódu:** Nastaví enabled pro sedm jednotlivých typů a některé prahy; nezapíná master notificationsEnabled/backgroundMonitoring ani OS oprávnění.

**Hranice důkazu:** `Future<bool>` výsledky setterů se nekontrolují jako potvrzení persistence.

**Jednotka:** `WizardCubit._saveDefaultNotifThresholds` (`SYMBOL-6d5ecfaa0118fa78`). **NOT_EXECUTED**.

<a id="case-wizard-v1-39"></a>

### CASE-WIZARD-V1-39 — seed-existing

**Vstup:** Preferences už mají rapid threshold i delay, včetně explicitní nuly.

**Očekávání podle kódu:** Podmínky containsKey je ponechají; nulová hodnota není totéž co chybějící klíč.

**Hranice důkazu:** Rising/falling jsou naopak přepsány hodnotami stavu.

**Jednotka:** `WizardCubit._saveDefaultNotifThresholds` (`SYMBOL-6d5ecfaa0118fa78`). **NOT_EXECUTED**.

<a id="case-wizard-v1-40"></a>

### CASE-WIZARD-V1-40 — seed-absent

**Vstup:** Rapid threshold a delay klíče chybí.

**Očekávání podle kódu:** Zapíší se programové defaulty 0.2 a 15 a seed marker. Marker neprokazuje, že jde o osobní klinické nastavení.

**Hranice důkazu:** Hodnoty jsou popis implementace, nikoli doporučení uživateli.

**Jednotka:** `WizardCubit._saveDefaultNotifThresholds` (`SYMBOL-6d5ecfaa0118fa78`). **NOT_EXECUTED**.

<a id="case-wizard-v1-41"></a>

### CASE-WIZARD-V1-41 — seed-local-unit

**Vstup:** toMmol dostane syntetickou display hodnotu při state.glucoseUnit=mg/dL.

**Očekávání podle kódu:** Lokální přímá funkce deleguje conversion a desetinné zaokrouhlení; není to asynchronní callback s vlastními zápisy.

**Hranice důkazu:** Bez přepočítávání již ověřených numerických testů.

**Jednotka:** `WizardCubit._saveDefaultNotifThresholds.toMmol` (`SYMBOL-bd6d30824cb967f8`). **NOT_EXECUTED**.

<a id="case-wizard-v1-42"></a>

### CASE-WIZARD-V1-42 — skip

**Vstup:** Uprostřed V1 se stiskne Přeskočit.

**Očekávání podle kódu:** v1SkipWizard zapisuje jen saving/flag/saving; nespouští seeding, profilový PUT ani heartbeat. UI potom zahájí sync a naviguje.

**Hranice důkazu:** Dřívější průběžné zápisy nezmizí; Skip není rollback ani plné finish.

**Jednotka:** `WizardCubit.v1SkipWizard` (`SYMBOL-976d94ce3d23b0c3`). **NOT_EXECUTED**.

<a id="case-wizard-v1-43"></a>

### CASE-WIZARD-V1-43 — sync-catch

**Vstup:** Navazující sync Future po finish/skip vyhodí chybu.

**Očekávání podle kódu:** UI catch vrátí SyncResult s error a ostatními defaulty; tato návratová hodnota se nečeká ani nevyhodnotí jako podmínka navigace.

**Hranice důkazu:** Běžný offline/partial SyncResult není vyhozená chyba a tímto catch se neoznačí.

**Jednotka:** `_BottomBar.build.@builder:1.@callback:1.@catchError:1` (`SYMBOL-f744f51b3fbfd911`). **NOT_EXECUTED**.

<a id="case-wizard-v1-44"></a>

### CASE-WIZARD-V1-44 — rerun

**Vstup:** V Nastavení se zvolí Spustit průvodce nastavením.

**Očekávání podle kódu:** resetWizard odstraní dokončení a V2 pozici a router znovu rozhodne flagem. Osobní volby se tím plošně nemažou.

**Hranice důkazu:** Není to tovární reset a není doložena dnešní hodnota flagu nainstalované aplikace.

**Jednotka:** `WizardPage` (`SYMBOL-606a4156d2364e55`). **NOT_EXECUTED**.

<a id="case-wizard-v1-45"></a>

### CASE-WIZARD-V1-45 — dispose

**Vstup:** Provider nebo StatefulWidget se zavře během čekající operace.

**Očekávání podle kódu:** Dispose uvolní controllery; Bloc.close uzavře stream. Každá čekající Future tím není automaticky zrušená a emit po close může vyhodit.

**Hranice důkazu:** Ochrana mounted před navigací není obecný guard persistence.

**Jednotka:** `_WizardViewState.dispose` (`SYMBOL-c190c2bccc1fa29b`). **NOT_EXECUTED**.

