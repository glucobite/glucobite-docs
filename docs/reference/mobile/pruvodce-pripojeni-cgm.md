# Připojení CGM v průvodci: úplná reference

[Jak krok použít](../../uzivatel/senzory-a-nositelnosti-v-pruvodci.md) · [Datový tok](../../technika/pruvodce-senzory-a-nositelnosti.md) · [Pole a role](pruvodce-senzory-nositelnosti-pole.md)

Vlastník: mobilní průvodce. Stav: celé vlastní zdroje a návaznosti přečtené, popis ze snímku 25. 10. 2026; aplikační běh ani nativní průchod neproveden. Identita každé jednotky zachovává původní inventuru. Prototyp odstraňuje dokumentační komentáře a anotace, původní raw podpis je uchován v pracovní evidenci.

## SYMBOL-ca69f2ae7bd3e46b

`CgmConnectStep` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 26–93.

```dart
class CgmConnectStep extends WizardStep
```

**Účel:** Zařadí připojení zvoleného zdroje glykémie do průvodce V2.

**Vstupy:** Dědí kontrakt WizardStep; při build čte WizardCubit, české překlady a téma.

**Výstup:** Krok se stabilním id cgm_connect; optional i showFor dědí, tedy false a true.

**Postup:** Podle sensorType vykreslí Libre, Dexcom nebo informaci o pozdějším nastavení. Neregistruje vlastní navigační bránu.

**Vedlejší účinky:** Sama deklarace nic neukládá; potomci mohou udělit souhlas a připojit službu.

**Chyby a meze:** Přítomnost kroku ani jeho opuštění nepotvrzuje připojení a není ověřením alarmů.

**Volající a návaznosti:** buildWizardV2Steps jej registruje po CgmSourceStep; shell WizardV2Page volá title/build.

**Čas a souběh:** Navigaci řídí oddělený WizardController; krok nečeká na první měření před Další.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-d6d7bc5f3a43b913

`CgmConnectStep.new` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 45–45.

```dart
const CgmConnectStep()
```

**Účel:** Vytvoří konstantní konfiguraci kroku připojení CGM.

**Vstupy:** Bez vlastních parametrů.

**Výstup:** Instance CgmConnectStep použitelná v registru WizardStep.

**Postup:** Nemá tělo s další inicializací; pozdější vykreslení získá stav z kontextu.

**Vedlejší účinky:** Žádný síťový či úložný účinek konstruktoru.

**Chyby a meze:** Nevytváří závislosti ani neověřuje jejich dostupnost.

**Volající a návaznosti:** buildWizardV2Steps vytváří const CgmConnectStep().

**Čas a souběh:** Konstantní vytvoření nespouští asynchronní připojení.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-ca3ca121275186f8

`CgmConnectStep.id` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 47–48.

```dart
String get id
```

**Účel:** Poskytne stabilní označení připojovacího kroku pro navigaci a obnovu.

**Vstupy:** Bez parametrů a bez čtení účtu či sítě.

**Výstup:** String cgm_connect.

**Postup:** Vrátí doslovný identifikátor nezávislý na jazyku titulku.

**Vedlejší účinky:** Žádné zápisy ani síť.

**Chyby a meze:** Sám neobnovuje progres a neověřuje přihlášení.

**Volající a návaznosti:** WizardController používá WizardStep.id pro vyhledání a persistenci pozice.

**Čas a souběh:** Hodnota se mezi vykresleními nemění.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-9d716506dc20688c

`CgmConnectStep.title` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 50–52.

```dart
String title(BuildContext context)
```

**Účel:** Dodá lokalizovaný nadpis připojení senzoru pro navigační shell.

**Vstupy:** BuildContext s AppLocalizations.

**Výstup:** String wizardV2CgmConnectTitle, česky Připojení senzoru.

**Postup:** Přečte AppLocalizations.of(context)! a vybere klíč titulku.

**Vedlejší účinky:** Pouze čtení lokalizace.

**Chyby a meze:** Operátor ! předpokládá dostupnou lokalizaci; vlastní fallback nemá.

**Volající a návaznosti:** WizardV2Page zobrazuje title aktuálního kroku.

**Čas a souběh:** Synchronní hodnota odpovídá kontextu při volání.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-e4354de24349e833

`CgmConnectStep.build` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 54–92.

```dart
Widget build(BuildContext context)
```

**Účel:** Připojí tělo kroku k relevantním změnám stavu průvodce.

**Vstupy:** BuildContext s WizardCubit a WizardState.

**Výstup:** Widget `BlocBuilder<WizardCubit, WizardState>`.

**Postup:** Předá oddělené buildWhen pro čtyři pole a builder pro výběr větve.

**Vedlejší účinky:** Registruje odběr bloc stavu během života widgetu; samo neposílá HTTP.

**Chyby a meze:** Vyžaduje BlocProvider; chybějící lokalizace či závislosti řeší potomci, nikoli tato metoda.

**Volající a návaznosti:** CgmConnectStep je volán ze shellu; závisí na callbackech buildWhen a builder.

**Čas a souběh:** Přepis pouze e-mailu či hesla není důvodem tohoto buildWhen k novému tělu; controllery drží vstup lokálně.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-619c1716d76b33c3

`CgmConnectStep.build.@buildWhen:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 57–61.

```dart
(prev, curr)
```

**Účel:** Rozhodne, zda změna bloc stavu přestaví tělo připojení.

**Vstupy:** Dva WizardState prev a curr.

**Výstup:** bool: změna sensorType, glucoseUnit, lluStatus nebo lluError.

**Postup:** Porovná čtyři pole operátorem != a spojí podmínky OR.

**Vedlejší účinky:** Žádné mutace, zápisy ani síť.

**Chyby a meze:** Jiná pole včetně lluEmail/lluPassword samostatně nevyvolají obnovu přes tento filtr.

**Volající a návaznosti:** BlocBuilder v CgmConnectStep.build jej volá při změně stavu.

**Čas a souběh:** Synchronní filtr; není ochranou před starým asynchronním výsledkem služby.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-5e33e7c8296efb6f

`CgmConnectStep.build.@builder:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 62–90.

```dart
(context, state)
```

**Účel:** Vybere připojovací UI odpovídající aktuální volbě senzoru.

**Vstupy:** BuildContext a WizardState v builderu.

**Výstup:** _LibreConnect pro libre2, _DexcomConnect pro dexcom, `_SyaiConnect` pro Syai (`SyaiKlice.typSenzoruPruvodce`), jinak informační Column.

**Postup:** Přečte překlady a téma, nejprve zkouší libre2, poté dexcom, ostatní hodnoty sdruží do odložení.

**Vedlejší účinky:** Vytvoří potomky a jejich životní cyklus; sám nepřipojuje zdroj.

**Chyby a meze:** Neznámý sensorType vede stejně jako none do informační větve; Syai už do ní nespadne. Nejde o ověření podpory modelu senzoru.

**Volající a návaznosti:** BlocBuilder přes CgmConnectStep.build; potomci používají souhlasovou bránu a sdílené integrace.

**Čas a souběh:** Změna typu může zrušit state staré větve; metoda neodvolává už udělený souhlas ani dokončené připojení.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-82eec7c7a4ab8637

`_DexcomConnect` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 121–153.

```dart
class _DexcomConnect extends StatelessWidget
```

**Účel:** Sestaví bezstavovou větev Dexcomu uvnitř průvodce.

**Vstupy:** Povinná zobrazovací jednotka unit.

**Výstup:** StatelessWidget _DexcomConnect.

**Postup:** Sdílí DexcomConnectionTile s detailní stránkou, obalí ji souhlasovou bránou a přidá samostatnou kartu měření.

**Vedlejší účinky:** Účinky připojení provádí sdílená dlaždice; třída nemá vlastní úložiště.

**Chyby a meze:** Tato obálka nedokládá cloudové přihlášení ani dostupnost konkrétního zařízení výrobce.

**Volající a návaznosti:** CgmConnectStep builder při sensorType dexcom.

**Čas a souběh:** Unit se přijímá při konstrukci; data a přihlašování řídí oddělené komponenty.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-20a998b9aebcad0d

`_DexcomConnect.new` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 123–123.

```dart
const _DexcomConnect({required this.unit})
```

**Účel:** Předá jednotku do vestavěného zobrazení Dexcom větve.

**Vstupy:** required String unit, bez vlastní validace.

**Výstup:** Konstantní instance _DexcomConnect.

**Postup:** Přiřadí field unit; data senzoru nenačítá.

**Vedlejší účinky:** Žádný síťový ani místní zápis.

**Chyby a meze:** Neznámou jednotku konstruktor neodmítne; následný widget rozhoduje o formátu.

**Volající a návaznosti:** Builder CgmConnectStep předává state.glucoseUnit.

**Čas a souběh:** Synchronní konstruktor; žádné obnovení tokenů.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-41ec23162714682d

`_DexcomConnect.build` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 127–152.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí nadpis, nápovědu, sdílené připojení Dexcomu a první dostupné měření.

**Vstupy:** BuildContext, unit, AppLocalizations, Theme.

**Výstup:** Column s WizardIntegrationConsentGate(child: DexcomConnectionTile()) a WizardCgmLiveValue mimo bránu.

**Postup:** Nejprve text a nápověda, poté brána pro ovládání připojení, nakonec karta měření. Nikam z průvodce neodchází.

**Vedlejší účinky:** Vytvoření potomků může spustit jejich čtení a ovládání; metoda sama nic neukládá.

**Chyby a meze:** Karta může získat měření i z jiné již dostupné služby nebo databáze; není důkazem právě provedeného loginu.

**Volající a návaznosti:** Flutter build _DexcomConnect; sdílené reference DexcomConnectionTile a WizardCgmLiveValue.

**Čas a souběh:** Souhlasová brána neskrývá kartu měření; první přijatá hodnota se dále automaticky neobnovuje v rámci této karty.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-9084ef7108b7949d

`_LibreConnect` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 155–163.

```dart
class _LibreConnect extends StatefulWidget
```

**Účel:** Přenese snímek WizardState do místního LibreLinkUp formuláře.

**Vstupy:** required WizardState state.

**Výstup:** StatefulWidget _LibreConnect s vlastními TextEditingController.

**Postup:** Rozděluje konfiguraci widgetu od životního cyklu _LibreConnectState.

**Vedlejší účinky:** Deklarace sama neukládá přihlašovací údaje.

**Chyby a meze:** Změna widget.state sama neznamená přepsání controllerů; vlastní didUpdateWidget není implementováno.

**Volající a návaznosti:** CgmConnectStep builder při sensorType libre2.

**Čas a souběh:** Snímek stavu se může měnit při rebuild; controllery vznikají jen při initState.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-d98fe6bf40ec996b

`_LibreConnect.new` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 157–157.

```dart
const _LibreConnect({required this.state})
```

**Účel:** Vytvoří konfiguraci Libre formuláře nad daným stavem průvodce.

**Vstupy:** required WizardState state; žádný vlastní key.

**Výstup:** Konstantně konstruovatelný _LibreConnect.

**Postup:** Uloží referenci na state do final fieldu.

**Vedlejší účinky:** Žádné přihlášení, síť ani bezpečné úložiště.

**Chyby a meze:** Konstruktor neověřuje vyplnění e-mailu a hesla.

**Volající a návaznosti:** CgmConnectStep builder předává aktuální state.

**Čas a souběh:** Synchronní přenos konfigurace, nikoli kopie controllerů.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-fe28b38eacfd2933

`_LibreConnect.createState` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 161–162.

```dart
State<_LibreConnect> createState()
```

**Účel:** Vytvoří stav s controllery pro Libre formulář.

**Vstupy:** Implicitně instance _LibreConnect.

**Výstup:** Nový _LibreConnectState jako `State<_LibreConnect>`.

**Postup:** Vrátí novou instanci stavu bez spuštění loginu.

**Vedlejší účinky:** Následné připojení stavu vyvolá Flutter initState.

**Chyby a meze:** Nedělá kontrolu účtu ani obnovu hesla.

**Volající a návaznosti:** Flutter při vložení _LibreConnect do stromu.

**Čas a souběh:** Jednou pro nově vytvořený State; běžný rebuild jej nemusí znovu vytvářet.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-56bae0ae75526140

`_LibreConnectState` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 165–301.

```dart
class _LibreConnectState extends State<_LibreConnect>
```

**Účel:** Spravuje pole a zobrazení LibreLinkUp přihlášení v průvodci.

**Vstupy:** widget.state a místní controllery _email/_password; WizardCubit v kontextu.

**Výstup:** Životní cyklus a vykreslení Libre formuláře.

**Postup:** Inicializuje e-mail ze stavu a prázdné heslo, zobrazuje status, deleguje login a výběr osoby na sdílené části.

**Vedlejší účinky:** UI vstupy mění stav cubitu; login může zapsat údaje a stáhnout historii podle cubitu a služby.

**Chyby a meze:** Není vlastní aktualizace controllerů při novém widget.state. Prázdné zobrazené heslo po novém State nevynuluje samo již držené cubit.lluPassword.

**Volající a návaznosti:** _LibreConnect.createState; vlastní initState/dispose/build a WizardCubit.lluLogin.

**Čas a souběh:** Formulář neblokuje globální Další/Zpět a neprovádí rollback dokončeného loginu při opuštění.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-3689b99342aa11a0

`_LibreConnectState.initState` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 169–174.

```dart
void initState()
```

**Účel:** Předvyplní controller e-mailu a vytvoří prázdný controller hesla.

**Vstupy:** widget.state.lluEmail; lifecycle initState.

**Výstup:** void; oba late final controllery jsou připravené pro TextField.

**Postup:** Zavolá super.initState, vytvoří e-mail s textem ze stavu, heslo bez textu.

**Vedlejší účinky:** Alokuje místní controllery; nečte uložené heslo ani nic nezapisuje.

**Chyby a meze:** Neobsahuje pozdější synchronizaci při asynchronním loadExisting, pokud nedojde k novému State.

**Volající a návaznosti:** Flutter při vzniku _LibreConnectState.

**Čas a souběh:** Synchronní jednorázová inicializace; načítání cubitu může doběhnout později.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-3f0ef703fc1dbf41

`_LibreConnectState.dispose` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 176–181.

```dart
void dispose()
```

**Účel:** Uvolní oba textové controllery Libre formuláře.

**Vstupy:** Existující _email a _password.

**Výstup:** void po dispose obou controllerů a super.dispose.

**Postup:** Postupně uvolní e-mail, heslo a předá zánik předkovi.

**Vedlejší účinky:** Uvolnění UI prostředků; nemaže údaje ve WizardCubit ani v bezpečném úložišti.

**Chyby a meze:** Neruší už spuštěný cloudový požadavek a neodhlašuje LibreLinkUp.

**Volající a návaznosti:** Flutter při skutečném odstranění _LibreConnectState.

**Čas a souběh:** Dispose není zárukou, že při každém přechodu stránky zaniká State.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-b722dde0254e764d

`_LibreConnectState.build` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 183–300.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí Libre nápovědu, stav loginu, formulář a samostatnou kartu měření.

**Vstupy:** widget.state.lluStatus/lluError/glucoseUnit, controllery a WizardCubit.

**Výstup:** Column; uvnitř brány buď karta připojeno, nebo E-mail/Heslo a Přihlásit k LibreLinkUp.

**Postup:** Rozliší loggingIn/loggedIn, mapuje missing-credentials a account-changed na překlady; jiný error zobrazí z cubitu či fallback. Tlačítko při loggingIn vypne, textová pole ponechá aktivní.

**Vedlejší účinky:** onChanged deleguje do setterů cubitu; vlastní síť spouští callback tlačítka, souhlas řeší brána.

**Chyby a meze:** Ostatní chybový text může být převzat přímo. UI úspěch loginu není potvrzením serverové synchronizace, alarmů ani čerstvé hodnoty.

**Volající a návaznosti:** Flutter _LibreConnectState.build; WizardIntegrationConsentGate, WizardCubit, WizardCgmLiveValue a sdílený dialog.

**Čas a souběh:** Rychlá změna polí během loginu nemění hodnoty již zachycené v probíhajícím WizardCubit.lluLogin.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-38823fe3f2f73b7e

`_LibreConnectState.build.@callback:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 271–280.

```dart
()
```

**Účel:** Spustí Libre login s možností vybrat sledovanou osobu.

**Vstupy:** Žádné parametry tlačítka; zachycený cubit a BuildContext.

**Výstup:** `Future<void>` vrácená cubit.lluLogin, kterou tlačítko samo nečeká navigační bránou.

**Postup:** Zavolá lluLogin s callbackem choosePatient. E-mail a heslo čte cubit ze svého stavu.

**Vedlejší účinky:** Může vyvolat cloudový login, dialog, bezpečné zápisy a historii v delegovaných částech.

**Chyby a meze:** Vlastní catch nemá; prázdná pole a běžné chyby řeší cubit, ostatní výjimky mohou propadnout.

**Volající a návaznosti:** FilledButton.onPressed, dostupné jen pokud nejde loggingIn.

**Čas a souběh:** Samotný handler nečeká na pozdější Další/Zpět; cubit a služba provádějí své generační kontroly.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-5581d6bbbaf82cce

`_LibreConnectState.build.@callback:1.@choosePatient:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 272–279.

```dart
(patients, notFound)
```

**Účel:** Předá nabídku osob ze sdíleného Libre účtu společnému dialogu.

**Vstupy:** `List<LluPatientOption>` patients a bool notFound.

**Výstup:** `Future<String?>`: vybrané patientId nebo null při zrušení či zaniklém kontextu.

**Postup:** Pokud context není mounted vrátí null; jinak vrátí showLluPatientChoiceDialog(context, patients, notFound: notFound).

**Vedlejší účinky:** Otevře dialog pouze při platném kontextu; vlastní data neukládá.

**Chyby a meze:** Null je zrušení volby, nikoli libovolný automatický výběr první osoby.

**Volající a návaznosti:** WizardCubit.lluLogin přes choosePatient předané tlačítkem.

**Čas a souběh:** Kontrola mounted probíhá před otevřením dialogu; další životní cyklus řeší sdílený dialog a volající cubit.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-79b3c2f3c6305d73

`WizardIntegrationConsentGate` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 303–340.

```dart
class WizardIntegrationConsentGate extends StatefulWidget
```

**Účel:** Skryje připojovací ovládání průvodce, dokud není získán stav souhlasu s propojením.

**Vstupy:** required Widget child, optional ConsentsRepository repository a key.

**Výstup:** StatefulWidget pro jediný účel third_party_integrations.

**Postup:** State načte stav; při udělení ukáže child, jinak načte serverový text a nabídne výslovné udělení. Chybějící repository má kompatibilní průchod child.

**Vedlejší účinky:** Může číst a udělovat souhlas přes repository; nemění připojení mimo své child.

**Chyby a meze:** Není obecná serverová souhlasová brána ani mechanismus odvolání či trvalá kontrola nového znění.

**Volající a návaznosti:** Použit v _DexcomConnect.build a _LibreConnectState.build. V běžné injection je repository registrováno.

**Čas a souběh:** Jednorázové načtení na život State; žádná vlastní aktualizace při změně účtu, locale nebo repository.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-cf0443f73bf197d1

`WizardIntegrationConsentGate.new` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 323–327.

```dart
const WizardIntegrationConsentGate({
    super.key,
    required this.child,
    this.repository,
  })
```

**Účel:** Sestaví konfiguraci souhlasové brány s testovatelným repository.

**Vstupy:** super.key, required Widget child, ConsentsRepository? repository = null.

**Výstup:** Konstantně konstruovatelná WizardIntegrationConsentGate.

**Postup:** Předá key předkovi a uloží child/repository. Repository se vybírá až v initState.

**Vedlejší účinky:** Konstruktor neprovádí HTTP ani neuděluje souhlas.

**Chyby a meze:** Null repository samo neznamená chybu; State se nejprve pokusí získat DI.

**Volající a návaznosti:** Libre i Dexcom obálka v tomto souboru.

**Čas a souběh:** Synchronní konstrukce neobnovuje již existující State s jinou závislostí.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-acd306051ed7d2d4

`WizardIntegrationConsentGate.createState` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 337–339.

```dart
State<WizardIntegrationConsentGate> createState()
```

**Účel:** Vytvoří místní stav souhlasu pro konkrétní bránu.

**Vstupy:** Implicitně instance WizardIntegrationConsentGate.

**Výstup:** _WizardIntegrationConsentGateState jako `State<WizardIntegrationConsentGate>`.

**Postup:** Vrátí nový State, který začne ve stavu nacitam.

**Vedlejší účinky:** Další lifecycle může spustit načtení repository.

**Chyby a meze:** Nevydává výchozí nacitam za udělený souhlas.

**Volající a návaznosti:** Flutter při vložení souhlasové brány.

**Čas a souběh:** Nový State má vlastní _nacteno a _busy; nesdílí je s jinou instancí brány.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-f77077e3360cec0b

`_StavSouhlasu` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 342–342.

```dart
enum _StavSouhlasu
```

**Účel:** Pojmenuje čtyři místní fáze zobrazení souhlasové brány.

**Vstupy:** Bez parametrů; hodnoty nacitam, chyba, neudeleno, udeleno.

**Výstup:** Enum používané State a úplným switch v build.

**Postup:** Odděluje čekání, chybu načtení, nabídku textu a dostupné child.

**Vedlejší účinky:** Žádné vlastní zápisy ani síť.

**Chyby a meze:** Enum není serverový právní stav, neobsahuje needsReconsent ani odvolání.

**Volající a návaznosti:** _WizardIntegrationConsentGateState._nacist, _udelit a build.

**Čas a souběh:** Přechody provádí asynchronní metody přes setState, ne enum samo.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-22b28bdcf9aee655

`_WizardIntegrationConsentGateState` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 344–572.

```dart
class _WizardIntegrationConsentGateState
    extends State<WizardIntegrationConsentGate>
```

**Účel:** Drží načtený souhlas, serverový text a stav udělování pro jednu připojovací kartu.

**Vstupy:** Repository z widgetu/DI, locale z kontextu, osm místních polí stavu.

**Výstup:** Načítací, chybová, souhlasová nebo odemčená podoba child.

**Postup:** Jednou vybere repository a locale; nejprve zkouší granted, jinak serverový text. Kliknutí uděluje účel s verzí, locale a případným hash.

**Vedlejší účinky:** HTTP přes repository, debug logy a případný snackbar; lokální stav a překreslení.

**Chyby a meze:** getGrantedMap redukuje stav na bool, brána neposuzuje needsReconsent, zastavené účely ani úplnost verze/hash.

**Volající a návaznosti:** WizardIntegrationConsentGate.createState a Flutter lifecycle; ConsentsRepository/ConsentTexts/describeApiError.

**Čas a souběh:** Není vlastní epoch účtu/požadavku ani refresh na změnu locale; mounted chrání jen uvedené commity UI.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-692b0350a7f75137

`_WizardIntegrationConsentGateState.initState` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 355–362.

```dart
void initState()
```

**Účel:** Vybere repository pro aktuální souhlasovou bránu.

**Vstupy:** widget.repository a registrace GetIt\<ConsentsRepository>.

**Výstup:** void; _repo je explicitní repository, DI instance nebo null.

**Postup:** Po super.initState preferuje widget.repository; jinak kontroluje registraci a získá GetIt instanci.

**Vedlejší účinky:** Pouze přístup k DI a změna fieldu, žádný HTTP požadavek.

**Chyby a meze:** Není-li repository, build ukazuje child; běžná injection je naopak registruje. Výjimka resolveru nemá vlastní catch.

**Volající a návaznosti:** Flutter při vzniku _WizardIntegrationConsentGateState.

**Čas a souběh:** Výběr proběhne jednou; pozdější změnu widget.repository nebo DI State sám nepřečte.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-ec35b8f61410351f

`_WizardIntegrationConsentGateState.didChangeDependencies` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 364–371.

```dart
void didChangeDependencies()
```

**Účel:** Jednou zachytí jazyk kontextu a vyvolá načtení souhlasu.

**Vstupy:** BuildContext locale, _nacteno a _repo.

**Výstup:** void; první volání může spustit unawaited _nacist.

**Postup:** Zavolá předka, při _nacteno skončí, jinak nastaví true, languageCode nebo cs a při repository zahájí načtení.

**Vedlejší účinky:** Mění _nacteno/_locale a naplánuje síťovou práci v repository.

**Chyby a meze:** Chybějící locale má cs fallback; chybějící repository nic nenačítá.

**Volající a návaznosti:** Flutter didChangeDependencies souhlasové brány.

**Čas a souběh:** Další změny závislostí ani jazyka už načtení automaticky neopakují.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-bb8f43043b8def19

`_WizardIntegrationConsentGateState._nacist` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 373–402.

```dart
Future<void> _nacist()
```

**Účel:** Načte stav účelu a při neudělení připraví serverový text k rozhodnutí.

**Vstupy:** Nenulové _repo; _locale a purpose third_party_integrations.

**Výstup:** `Future<void>`; _stav se změní na udeleno, chyba nebo neudeleno.

**Postup:** Přečte getGrantedMap. True vede přímo do udeleno; jinak getTexts, vyhledání účelu, kontrola mounted a neprázdného body. Uloží text, verzi účelu jako String?, actual locale a neudeleno.

**Vedlejší účinky:** Síťové čtení repository; místní commity; při catch debugPrint.

**Chyby a meze:** _repo! je před try. Chybějící text/prázdné body i výjimka vedou do chyba; true granted obchází nové znění, needsReconsent i hash.

**Volající a návaznosti:** didChangeDependencies a retry callback build; ConsentsRepository.getGrantedMap/getTexts, ConsentTexts.verzeUcelu.

**Čas a souběh:** Žádný vlastní timeout nebo request epoch. Po await ověřuje mounted v daných větvích; při přijatém granted neobnovuje verzi textu.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-d7db9daba87a3b83

`_WizardIntegrationConsentGateState._nacist.@setState:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 379–379.

```dart
()
```

**Účel:** Odemkne child na základě přijatého granted=true.

**Vstupy:** Zachycený State; větev _nacist po true z getGrantedMap.

**Výstup:** void; _stav = udeleno.

**Postup:** Jediné přiřazení uvnitř setState, volané jen při mounted.

**Vedlejší účinky:** Místní překreslení brány.

**Chyby a meze:** Neověřuje verzi původního souhlasu ani needsReconsent.

**Volající a návaznosti:** setState v _nacist při existujícím udělení.

**Čas a souběh:** Synchronní commit po asynchronním načtení; nemá vlastní kontrolu generace účtu.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-bf53b1a5326e7d7a

`_WizardIntegrationConsentGateState._nacist.@setState:2` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 387–387.

```dart
()
```

**Účel:** Zobrazí chybu při chybějícím či prázdném serverovém textu.

**Vstupy:** Zachycený State po kontrole text == null nebo body.trim().isEmpty.

**Výstup:** void; _stav = chyba.

**Postup:** Změní pouze fázi zobrazení, textovou náhradu nevymýšlí.

**Vedlejší účinky:** Překreslení na chybovou kartu s retry.

**Chyby a meze:** Neuděluje souhlas bez textu; jiné dřívější fieldy samo nenuluje.

**Volající a návaznosti:** setState ve validační větvi _nacist.

**Čas a souběh:** Synchronní callback, před voláním je kontrola mounted.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-94a06c47ec656169

`_WizardIntegrationConsentGateState._nacist.@setState:3` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 390–397.

```dart
()
```

**Účel:** Uloží načtený text, jeho verzi a skutečný jazyk do nabídky souhlasu.

**Vstupy:** ConsentTexts texty a ConsentTextEntry text pro účel.

**Výstup:** void; _text, _verze, _textLocale a _stav=neudeleno.

**Postup:** Přiřadí text, verzeUcelu(...)?toString, serverové locale a teprve pak stav nabídky.

**Vedlejší účinky:** Jeden setState commit připraví vykreslení textu a checkboxu.

**Chyby a meze:** Verze může zůstat null; build přijme neprázdné body i bez hash nebo verze.

**Volající a návaznosti:** setState úspěšné textové větve _nacist.

**Čas a souběh:** Synchronní skupina přiřazení po await, bez dalšího await uvnitř callbacku.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-144b63a22e14ab79

`_WizardIntegrationConsentGateState._nacist.@setState:4` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 400–400.

```dart
()
```

**Účel:** Přepne souhlasovou bránu do chyby po zachycené výjimce načítání.

**Vstupy:** Zachycený State v catch _nacist.

**Výstup:** void; _stav = chyba.

**Postup:** Po debug logu nadřazené metody změní fázi, pokud je State stále mounted.

**Vedlejší účinky:** Pouze místní stav; log zapisuje nadřazená metoda.

**Chyby a meze:** Neidentifikuje konkrétní síťovou příčinu a nic automaticky neopakuje.

**Volající a návaznosti:** Catch _nacist přes setState.

**Čas a souběh:** Callback je synchronní a následuje po selhání asynchronního repository.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-48c972fe99a4aece

`_WizardIntegrationConsentGateState._udelit` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 404–432.

```dart
Future<void> _udelit()
```

**Účel:** Po výslovném kliknutí odešle udělení souhlasu pro připojení.

**Vstupy:** _repo, _text, _busy, _verze?, _textLocale; lokalizace a ScaffoldMessenger.

**Výstup:** `Future<void>`; při úspěchu udeleno, při chybě snackbar; po mounted dokončení busy=false.

**Postup:** Při busy/null repo/null text vrátí. Zachytí l10n/messenger, nastaví busy, await grant s purpose, verzí nebo kConsentVersion, locale a nullable textHash, pak mounted commit. Catch popíše chybu, finally odemkne busy.

**Vedlejší účinky:** Síťový zápis souhlasu přes repository; setState, debugPrint a snackbar.

**Chyby a meze:** Nedělá revoke. Lokalizace/messenger i počáteční setState jsou před try; catch používá zachycený messenger bez mounted podmínky. Verze fallback není důkaz nejnovějšího textu.

**Volající a návaznosti:** Checkbox callback build; ConsentsRepository.grant a describeApiError.

**Čas a souběh:** _busy brání dvojitému udělení v této instanci; žádný vlastní timeout či account epoch, přechod na Další na Future nečeká.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-3565b4faffda469d

`_WizardIntegrationConsentGateState._udelit.@setState:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 410–410.

```dart
()
```

**Účel:** Označí začátek odesílání souhlasu.

**Vstupy:** Zachycený State po vstupních guardech _udelit.

**Výstup:** void; _busy=true.

**Postup:** Jedním přiřazením spustí zakázání checkboxu a ukazatel čekání.

**Vedlejší účinky:** Lokální překreslení; vlastní síť až v následujícím grant.

**Chyby a meze:** Neznamená již udělený souhlas.

**Volající a návaznosti:** Počáteční setState v _udelit.

**Čas a souběh:** Synchronní před prvním await, chrání další kliknutí v téže instanci.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-0968825f840bfcd3

`_WizardIntegrationConsentGateState._udelit.@setState:2` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 419–419.

```dart
()
```

**Účel:** Odemkne připojovací child po úspěšném návratu grant.

**Vstupy:** Zachycený State po await repo.grant a mounted guardu.

**Výstup:** void; _stav=udeleno.

**Postup:** Změní fázi brány; opětovné GET stavu neprovádí.

**Vedlejší účinky:** Překreslení na child s potvrzující větou.

**Chyby a meze:** Neprokazuje připojení CGM ani doručení měření.

**Volající a návaznosti:** setState úspěšné větve _udelit.

**Čas a souběh:** Synchronní commit po úspěšném Future repository.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-e3dc39488d58d9c1

`_WizardIntegrationConsentGateState._udelit.@setState:3` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 430–430.

```dart
()
```

**Účel:** Uvolní příznak odesílání po udělování souhlasu.

**Vstupy:** Zachycený State v finally _udelit.

**Výstup:** void; _busy=false.

**Postup:** Při mounted odstraní příznak busy bez ohledu na úspěch nebo chybu grant.

**Vedlejší účinky:** Lokální překreslení checkboxu či odemčené brány.

**Chyby a meze:** Neodvolává již udělený souhlas a neskrývá chybu automatickým opakováním.

**Volající a návaznosti:** finally _udelit přes setState.

**Čas a souběh:** Synchronní cleanup UI při dokončení Future; při unmounted se nevolá.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-63676d5eef0fa07d

`_WizardIntegrationConsentGateState.build` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 434–571.

```dart
Widget build(BuildContext context)
```

**Účel:** Zobrazí příslušnou fázi souhlasu a dostupnost připojovacího ovládání.

**Vstupy:** _repo, _stav, _text!, _busy, child a lokalizace/téma kontextu.

**Výstup:** Widget: přímo child bez repository; jinak success+child, spinner, retry karta nebo text a checkbox.

**Postup:** Switch vyčerpá čtyři enum stavy. Nabídka obsahuje serverový title/body v ExpansionTile a checkbox s value=false; kliknutí ihned uděluje, nemusí se předtím rozbalit text.

**Vedlejší účinky:** Vytvoří callbacky pro načtení a grant; samo neprovádí síť ani revokaci.

**Chyby a meze:** Invariant neudeleno vyžaduje _text!. UI formulace o příjmu dat není obecnou blokací pozadí; gate jen ovládá child.

**Volající a návaznosti:** Flutter build souhlasové brány; vlastní retry/checkbox callbacky.

**Čas a souběh:** Během busy je checkbox neaktivní; globální navigaci tato metoda nezamyká.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-277b00560434dc6e

`_WizardIntegrationConsentGateState.build.@onPressed:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 492–495.

```dart
()
```

**Účel:** Znovu zahájí načtení souhlasu po chybě.

**Vstupy:** Žádné parametry; zachycený State.

**Výstup:** void; zobrazí načítání a spustí _nacist bez await.

**Postup:** Nejprve setState na nacitam, potom unawaited _nacist().

**Vedlejší účinky:** Překreslení a nové čtení přes repository.

**Chyby a meze:** Chyby repository převádí _nacist do stavu chyba; vlastní handler je nezachytává.

**Volající a návaznosti:** TextButton Zkusit znovu v chybové kartě build.

**Čas a souběh:** Nespouští login; nemá vlastní epoch, UI přepnutí na loading omezuje běžné další klikání.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-02d7af68eaa873f8

`_WizardIntegrationConsentGateState.build.@onPressed:1.@setState:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 493–493.

```dart
()
```

**Účel:** Vrátí chybovou kartu do stavu načítání před opakováním.

**Vstupy:** Zachycený State uvnitř retry handleru.

**Výstup:** void; _stav=nacitam.

**Postup:** Jediným přiřazením změní fázi.

**Vedlejší účinky:** Místní překreslení na spinner.

**Chyby a meze:** Samotné přepnutí nepřineslo žádný nový souhlas ani text.

**Volající a návaznosti:** setState retry callbacku v build.

**Čas a souběh:** Synchronní před unawaited _nacist.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-fc2ae5c9d748469e

`_WizardIntegrationConsentGateState.build.@callback:1` — `mobile/lib/presentation/pages/wizard/v2/steps/cgm_connect_step.dart`; inventární rozsah 556–556.

```dart
(_)
```

**Účel:** Odešle výslovné rozhodnutí uživatele z checkboxu souhlasu.

**Vstupy:** bool? callback argument je ignorovaný; _busy rozhoduje, zda handler existuje.

**Výstup:** void; unawaited _udelit.

**Postup:** Při dostupném handleru spustí grant bez místního zaškrtnutého mezistavu.

**Vedlejší účinky:** Delegované HTTP udělení a stav čekání.

**Chyby a meze:** Není odvolávací přepínač; value=false a nepřítomnost handleru při busy zabraňují předzaškrtnutému souhlasu.

**Volající a návaznosti:** CheckboxListTile Souhlasím s propojením se službami třetích stran.

**Čas a souběh:** Future není čekána volajícím checkboxem; vlastní _busy guard je v _udelit.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.
