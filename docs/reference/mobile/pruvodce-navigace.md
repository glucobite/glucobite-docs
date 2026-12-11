# Průvodce V2 — reference navigačních definic

[Reference](../README.md) · [Technický výklad](../../technika/pruvodce-navigace.md) · [První spuštění](../../uzivatel/prvni-spusteni.md)

52 individuálních definic dvou současných navigačních souborů:22 metod, 10 getterů, 8 callbacků, 6 tříd, 5 konstruktorů a 1 funkce. Osm callbacků má stálé jméno podle události; původní inventarizovaná ID zůstala zachována.

**Platnost:** 24. října 2026. Přesná kontrola syntaxe vynechává staré komentáře ze signatur. Neprovádí rozlišení všech volání, Flutter build ani vykonání aplikace. Každá položka níže má vlastní zdrojový význam; žádné z nich nejsou připsány nové runtime případy.

Podrobná data ostatních kroků spravuje WizardCubit a jejich vlastní služby. Tato reference se vztahuje ke 52 navigačním definicím, nikoli k úplnému převzetí všech formulářů nebo zařízení.

- [V2 průvodce: pero, Nerušit a baterie](pruvodce-v2-pero-dnd-baterie.md).

## Zdrojové otisky

| Soubor | SHA-256 |
|---|---|
| `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart` | `9a9440a45ece85241e0564ef3035d9bf04d7851276b5c4d0b6957080e3d1fb5f` |
| `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart` | `d6e126282d8636aa2b347569df70052775ac7e7f19bf33803a00550ef8722952` |

## Obsah

- [`WizardV2Page`](#symbol-1555fb05dbc85a12).
- [`WizardV2Page.new`](#symbol-86c91e7836ce9f73).
- [`WizardV2Page.build`](#symbol-5179731559604b70).
- [`@event:wizard.scopeCreateCubit`](#symbol-7c0594fc4e869ab1).
- [`buildWizardV2Steps`](#symbol-1c8542fa3608a039).
- [`@event:wizard.filterVisibleStep`](#symbol-fddb75a9d9eb7185).
- [`_WizardV2View`](#symbol-62053167d936b8e0).
- [`_WizardV2View.new`](#symbol-da6564852820d0e6).
- [`_WizardV2View.createState`](#symbol-82225595b564b1cd).
- [`_WizardV2ViewState`](#symbol-922d8e4ed87b94d9).
- [`_WizardV2ViewState.initState`](#symbol-d9c33db9d4e507fb).
- [`@event:wizard.restorePagePosition`](#symbol-06d0f6aa920d87ab).
- [`_WizardV2ViewState._onControllerChanged`](#symbol-539d2049745f5dc5).
- [`@event:wizard.rebuildAfterProgressChange`](#symbol-8d3c45226b5c51ad).
- [`_WizardV2ViewState.dispose`](#symbol-e8a261362490d21b).
- [`_WizardV2ViewState._onPrimary`](#symbol-e8753e5cba8060ad).
- [`_WizardV2ViewState._branaPustiDal`](#symbol-338ddcb501738842).
- [`_WizardV2ViewState._finish`](#symbol-6b8372ca8b8dd127).
- [`_WizardV2ViewState._onSystemBack`](#symbol-705bc0f700a8149f).
- [`_WizardV2ViewState.build`](#symbol-6ce865122ff5b0cf).
- [`@event:wizard.systemBackRequested`](#symbol-b5c0a4ce3906aa78).
- [`@event:wizard.finishEarlyRequested`](#symbol-8791f1561e7b316e).
- [`WizardController`](#symbol-0d1b69a11887fe13).
- [`WizardController.new`](#symbol-71843695a9ef9f89).
- [`WizardController.steps`](#symbol-8c6e7f80d34862bc).
- [`WizardController.index`](#symbol-0826ac32a25fd2a0).
- [`WizardController.stepCount`](#symbol-de6da60a0adda33f).
- [`WizardController.current`](#symbol-b08e5562d0d32c4b).
- [`WizardController.isFirst`](#symbol-7c33a245b06d526c).
- [`WizardController.isLast`](#symbol-4cee7420d529d207).
- [`WizardController.progress`](#symbol-0e1945c757b4c23a).
- [`WizardController.firstOptionalIndex`](#symbol-8e5cdd76d84325fa).
- [`@event:wizard.stepIsOptional`](#symbol-4808554b3697ee37).
- [`WizardController.canFinishHere`](#symbol-3860622c72282e5a).
- [`WizardController.restoreProgress`](#symbol-e97b22ea6cd4156a).
- [`WizardController.resolveSavedProgress`](#symbol-430d1bd19eafe7b6).
- [`WizardController.registrujBranu`](#symbol-9b38aea11cc9f82a).
- [`WizardController.odregistrujBranu`](#symbol-83abc0eb39ab3055).
- [`WizardController.duvodZablokovani`](#symbol-c0b91a4d91b47911).
- [`WizardController.next`](#symbol-53beeec972d48acd).
- [`WizardController.back`](#symbol-f90588ff25e05456).
- [`WizardController.goTo`](#symbol-6777fe7d8748a48f).
- [`WizardController.indexOfId`](#symbol-4d6aa2a1394624fe).
- [`@event:wizard.stepMatchesSavedId`](#symbol-6893d5237afbf700).
- [`WizardController.goToId`](#symbol-49e6bb0f678041d2).
- [`WizardController._persist`](#symbol-b4ada7811ebe6020).
- [`WizardProgressResolution`](#symbol-f7f4297d84c873df).
- [`WizardProgressResolution.new`](#symbol-893162839a150049).
- [`WizardScope`](#symbol-608c30d9ee0a5024).
- [`WizardScope.new`](#symbol-f78a1ee9d9eb10cd).
- [`WizardScope.maybeOf`](#symbol-6003e411a8f97a0b).
- [`WizardScope.updateShouldNotify`](#symbol-216fadd36a35a03d).

<a id="symbol-1555fb05dbc85a12"></a>
### `WizardV2Page`

**ID:** `SYMBOL-1555fb05dbc85a12` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:66`.

```dart
class WizardV2Page extends StatelessWidget
```

Sestaví současnou V2 větev prvního nastavení a připojí jí datový cubit.

**Vstupy:** BuildContext a služby dostupné přes getIt; routerová volba AppConfig.wizardV2Enabled.

**Výsledek:** StatelessWidget s BlocProvider a _WizardV2View.

**Postup a invarianty:** build registruje factory WizardCubit a vlastní stavový shell. Router volí tuto třídu při WIZARD_V2=true, jehož zdrojový default je true; false používá jinou starší stránku.

**Vedlejší účinky:** Vytvoření cubitu pak spouští detekci jazyka a obnovu nastavení; samotný popis widgetu nepotvrzuje jejich dokončení.

**Chyby a zotavení:** Nezajišťuje globální přihlášení; to kontroluje AppRouter. Chybějící požadované DI služby zde nemají obecný fallback.

**Volající a závislosti:** AppRouter /wizard po přihlášení nebo opakovaném spuštění průvodce.

**Čas a souběh:** Zdrojový default není doložení skutečného dart-define v konkrétním APK. UI nebylo při dokumentování vykonáno.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-86c91e7836ce9f73"></a>
### `WizardV2Page.new`

**ID:** `SYMBOL-86c91e7836ce9f73` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:67`.

```dart
const WizardV2Page({super.key})
```

Vytvoří popis stránky V2.

**Vstupy:** Optional widget key.

**Výsledek:** Const WizardV2Page.

**Postup a invarianty:** Předá key nadřazenému widgetu; nečte nastavení ani nevybírá pořadí kroků.

**Vedlejší účinky:** Pouze vytvoření widgetového objektu.

**Chyby a zotavení:** Samo neověřuje dostupnost služeb nebo oprávnění.

**Volající a závislosti:** AppRouter builder při aktivní V2 větvi.

**Čas a souběh:** Konstrukce není přihlášení nebo dokončení průvodce.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-5179731559604b70"></a>
### `WizardV2Page.build`

**ID:** `SYMBOL-5179731559604b70` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:70`.

```dart
Widget build(BuildContext context)
```

Připojí datové služby průvodce k podstromu V2.

**Vstupy:** BuildContext context a DI registrace.

**Výsledek:** BlocProvider\<WizardCubit> s child _WizardV2View.

**Postup a invarianty:** Předá create callback vytvářející WizardCubit s UserSettingsService, AppSettingsNotifier, LibreLinkUpService a ProfileRepository. Shell navigace se vytvoří jako dítě; neobsahuje kopii těchto služeb.

**Vedlejší účinky:** Registrace factory pro framework; konkrétní získání a inicializace cubitu probíhá přes tento callback.

**Chyby a zotavení:** DI nebo inicializační chybu zde neobaluje vlastní catch. Nečeká na potvrzení úplného profilu před vrácením widgetu.

**Volající a závislosti:** Flutter sestavující WizardV2Page.

**Čas a souběh:** Životnost cubitu a widgetu se odděluje od asynchronního obnovení jeho dat.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-7c0594fc4e869ab1"></a>
### `@event:wizard.scopeCreateCubit`

**ID:** `SYMBOL-7c0594fc4e869ab1` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:72`.

```dart
(_)
```

Vytvoří datový cubit a zahájí jeho počáteční přípravu.

**Zdrojová vazba:** `WizardV2Page.build.@create:1`; stabilní role `wizard.scopeCreateCubit`.

**Vstupy:** Provider context, potřebné DI služby a locale; volitelná PenConfigSyncService jen při isRegistered.

**Výsledek:** WizardCubit vrácený z konstrukční cascade.

**Postup a invarianty:** Po konstrukci volá detectLanguage a restoreFromServerThenLoad s AppSettingsSyncService. PenConfigSyncService získá pouze tehdy, je-li registrovaná; jinak předá null. Navigační controller se zde nevytváří.

**Vedlejší účinky:** Delegovaná detekce jazyka a obnova dat/nastavení v cubitu.

**Chyby a zotavení:** Optional je pouze služba per. U ostatních požadovaných služeb není místní fallback. Callback sám nečeká na Future obnovy ani nepřevádí její chybu na úspěch.

**Volající a závislosti:** BlocProvider factory z WizardV2Page.build.

**Čas a souběh:** Stabilní role: wizard.scopeCreateCubit. Výsledek factory není potvrzení úspěchu všech následných obnov.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-1c8542fa3608a039"></a>
### `buildWizardV2Steps`

**ID:** `SYMBOL-1c8542fa3608a039` · **Druh:** `function` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:105`.

```dart
List<WizardStep> buildWizardV2Steps(WizardStepContext ctx)
```

Vymezí pořadí a platformně viditelné kroky V2.

**Vstupy:** WizardStepContext s isAndroid a hasRescueCatalog.

**Výsledek:** List\<WizardStep> po showFor filtru.

**Postup a invarianty:** Sestaví Welcome, CgmSource, CgmConnect, Battery, Dnd, TargetRange, Thresholds, SensorLifetime, Rescue, Profile, Pen, Supplies, Appointment, Wearables, Summary a WhatsNext. Zachová toto pořadí a ponechá pouze kroky, jejichž showFor(ctx) vrátí true.

**Vedlejší účinky:** Alokace seznamu; samo neprovádí připojování zařízení, zápis profilu nebo žádost o systémová oprávnění.

**Chyby a zotavení:** Nekontroluje unikátnost/nečíselnost ID ani invariant všechny povinné před prvním optional. Změna pořadí mění také význam migrace starého číselného postupu.

**Volající a závislosti:** _WizardV2ViewState.initState; projektové testy registry nejsou v tomto bloku spuštěné.

**Čas a souběh:** Počet viditelných kroků není vždy 16. Controller používá tento skutečný filtrovaný seznam, nikoli pevné pořadové číslo UI.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-fddb75a9d9eb7185"></a>
### `@event:wizard.filterVisibleStep`

**ID:** `SYMBOL-fddb75a9d9eb7185` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:133`.

```dart
(s)
```

Rozhodne, zda se konkrétní krok objeví v této instanci průvodce.

**Zdrojová vazba:** `buildWizardV2Steps.@where:1`; stabilní role `wizard.filterVisibleStep`.

**Vstupy:** WizardStep s a uzavřený ctx.

**Výsledek:** s.showFor(ctx).

**Postup a invarianty:** Deleguje viditelnost kroku a nemění pořadí přijatých položek.

**Vedlejší účinky:** Pouze vyvolání showFor.

**Chyby a zotavení:** Nemá vlastní catch; výjimka ve showFor může přerušit sestavení seznamu.

**Volající a závislosti:** where filtr v buildWizardV2Steps.

**Čas a souběh:** Stabilní role: wizard.filterVisibleStep. Kontext se sestavuje při initState z platformy a přítomnosti služby.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-62053167d936b8e0"></a>
### `_WizardV2View`

**ID:** `SYMBOL-62053167d936b8e0` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:135`.

```dart
class _WizardV2View extends StatefulWidget
```

Vlastní stavový obal navigace V2 průvodce.

**Vstupy:** Widget key a okolní BlocProvider.

**Výsledek:** StatefulWidget s _WizardV2ViewState.

**Postup a invarianty:** Odděluje vytvoření datového cubitu od PageController a WizardController.

**Vedlejší účinky:** Vytvoření a životnost stavu přes framework.

**Chyby a zotavení:** Sama třída nevaliduje data jednotlivých kroků.

**Volající a závislosti:** WizardV2Page.build.

**Čas a souběh:** Postup se obnovuje až v initState vytvořeného stavu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-da6564852820d0e6"></a>
### `_WizardV2View.new`

**ID:** `SYMBOL-da6564852820d0e6` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:136`.

```dart
const _WizardV2View()
```

Vytvoří konstantní popis stavového shellu.

**Vstupy:** Žádné vlastní parametry.

**Výsledek:** Const _WizardV2View.

**Postup a invarianty:** Nevytváří controller ani nečte úložiště.

**Vedlejší účinky:** Pouze paměťový widgetový popis.

**Chyby a zotavení:** Neověřuje přítomnost WizardCubit; ta je závislostí pozdějšího čtení.

**Volající a závislosti:** Child BlocProvider v WizardV2Page.build.

**Čas a souběh:** Bez samostatné asynchronní práce.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-82225595b564b1cd"></a>
### `_WizardV2View.createState`

**ID:** `SYMBOL-82225595b564b1cd` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:139`.

```dart
State<_WizardV2View> createState()
```

Přidělí widgetu jeho navigační State.

**Vstupy:** Instance _WizardV2View.

**Výsledek:** _WizardV2ViewState.

**Postup a invarianty:** Vrací nový State bez dalších parametrů.

**Vedlejší účinky:** Alokace State.

**Chyby a zotavení:** Obnovu postupu ani řádky formulářů ještě neprovádí.

**Volající a závislosti:** Flutter lifecycle StatefulWidget.

**Čas a souběh:** initState následuje samostatně po připojení stavu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-922d8e4ed87b94d9"></a>
### `_WizardV2ViewState`

**ID:** `SYMBOL-922d8e4ed87b94d9` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:142`.

```dart
class _WizardV2ViewState extends State<_WizardV2View>
```

Koordinuje PageController, uloženou pozici a požadavky na pohyb či dokončení.

**Vstupy:** Okolní WizardCubit, getIt UserSettingsService, platforma a kontext widgetu.

**Výsledek:** Stav stránky s navigačními handlery a sestavením ovládání.

**Postup a invarianty:** initState připraví seznam a controller, poslouchá změny a zahájí obnovu. Shell před pohybem vpřed žádá bránu, na konci volá completeWizard a teprve po await naviguje na dashboard.

**Vedlejší účinky:** Pohyb stránek, snackbar, delegované zápisy postupu a dokončení.

**Chyby a zotavení:** Neobsahuje jednotný busy mutex ani společnou catch/rollback větev pro perzistenci. Nezajišťuje, že volitelné integrace skutečně fungují.

**Volající a závislosti:** _WizardV2View.createState; jednotlivá tlačítka a listener controlleru.

**Čas a souběh:** Widget mounted, pozice controlleru, uložená data a běžící Future jsou různé stavy.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-d9c33db9d4e507fb"></a>
### `_WizardV2ViewState.initState`

**ID:** `SYMBOL-d9c33db9d4e507fb` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:147`.

```dart
void initState()
```

Připraví navigaci a zahájí obnovu uloženého kroku.

**Vstupy:** Platform.isAndroid, registrace RescueCatalogService a UserSettingsService.

**Výsledek:** void; naplánovaná Future obnovy.

**Postup a invarianty:** Po super vytvoří PageController, kontext viditelnosti, skutečný seznam kroků a WizardController. Přidá listener před restoreProgress; po úspěchu then sesadí stránku s indexem.

**Vedlejší účinky:** Registrace listeneru, čtení postupu a případná migrace uloženého ID v controlleru.

**Chyby a zotavení:** Nemá vlastní catch pro chybu DI, sestavení nebo restoreProgress. Přiřazení late polí závisí na dokončení předchozích kroků.

**Volající a závislosti:** Flutter při vytvoření _WizardV2ViewState.

**Čas a souběh:** Obnova je asynchronní. Počáteční PageController a pozdější obnovený index se sjednocují až při úspěšném návratu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-06d0f6aa920d87ab"></a>
### `@event:wizard.restorePagePosition`

**ID:** `SYMBOL-06d0f6aa920d87ab` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:160`.

```dart
(_)
```

Po úspěšné obnově sesadí zobrazenou stránku s obnoveným indexem.

**Zdrojová vazba:** `_WizardV2ViewState.initState.@then:1`; stabilní role `wizard.restorePagePosition`.

**Vstupy:** Dokončení restoreProgress, mounted, PageController.hasClients a controller.index.

**Výsledek:** void.

**Postup a invarianty:** Jen když je State připojený a PageController má klienty, zavolá jumpToPage(index). Jinak neprovede další akci.

**Vedlejší účinky:** Případný okamžitý přechod stránky.

**Chyby a zotavení:** Nezachytává odmítnutou Future obnovy a nevytváří náhradní úspěšnou pozici.

**Volající a závislosti:** then z initState.

**Čas a souběh:** Stabilní role: wizard.restorePagePosition. Nedostatek klientů v tomto okamžiku není nový zápis postupu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-539d2049745f5dc5"></a>
### `_WizardV2ViewState._onControllerChanged`

**ID:** `SYMBOL-539d2049745f5dc5` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:167`.

```dart
void _onControllerChanged()
```

Promítne změnu controlleru do stránky a ovládání.

**Vstupy:** Současný controller.index, PageController a mounted.

**Výsledek:** void.

**Postup a invarianty:** Má-li PageController klienty, zahájí animateToPage s délkou 300 ms a Curves.easeInOut. Je-li State mounted, vyvolá prázdné setState pro nové sestavení.

**Vedlejší účinky:** Animace a UI rebuild.

**Chyby a zotavení:** Future animace není zde await ani vlastní catch. Změna controlleru není ověření hotovosti dat formuláře.

**Volající a závislosti:** Listener přidaný v initState a odebraný v dispose.

**Čas a souběh:** 300 ms je deklarovaná délka UI animace, nikoli garantované zařízení nebo latence ukládání.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-8d3c45226b5c51ad"></a>
### `@event:wizard.rebuildAfterProgressChange`

**ID:** `SYMBOL-8d3c45226b5c51ad` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:175`.

```dart
()
```

Vyznačí potřebu znovu sestavit ovládání po změně postupu.

**Zdrojová vazba:** `_WizardV2ViewState._onControllerChanged.@setState:1`; stabilní role `wizard.rebuildAfterProgressChange`.

**Vstupy:** Uzavřený State.

**Výsledek:** void s prázdným tělem callbacku.

**Postup a invarianty:** Uvnitř callbacku nemění další pole; samotné setState kolem něj plánuje rebuild.

**Vedlejší účinky:** Překreslení widgetového stromu.

**Chyby a zotavení:** Není to neimplementovaná větev a nezajišťuje perzistenci. Mounted kontroluje nadřazený handler.

**Volající a závislosti:** _onControllerChanged.

**Čas a souběh:** Stabilní role: wizard.rebuildAfterProgressChange.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-e8a261362490d21b"></a>
### `_WizardV2ViewState.dispose`

**ID:** `SYMBOL-e8a261362490d21b` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:179`.

```dart
void dispose()
```

Uvolní navigační posluchače a controllery zanikajícího stavu.

**Vstupy:** Existující _controller a _pageController.

**Výsledek:** void.

**Postup a invarianty:** Odebere listener, dispose controlleru, dispose PageController a super.dispose.

**Vedlejší účinky:** Uvolnění navigačních prostředků.

**Chyby a zotavení:** Neobsahuje cancel již spuštěné obnovy, ukládání nebo completeWizard. Jejich následné UI kroky se musí řídit vlastními mounted kontrolami.

**Volající a závislosti:** Flutter při odstranění State.

**Čas a souběh:** Zánik UI není potvrzení dokončení nebo vrácení předchozích datových operací.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-e8753e5cba8060ad"></a>
### `_WizardV2ViewState._onPrimary`

**ID:** `SYMBOL-e8753e5cba8060ad` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:186`.

```dart
Future<void> _onPrimary()
```

Obslouží hlavní tlačítko Další nebo Hotovo.

**Vstupy:** Aktuální brána a isLast.

**Výsledek:** Future\<void>.

**Postup a invarianty:** Nejprve _branaPustiDal; při odmítnutí skončí. Poslední krok await _finish, jinak await controller.next.

**Vedlejší účinky:** Možná snackbar, pohyb a perzistence nebo celé dokončení.

**Chyby a zotavení:** Nemá místní catch nebo disable během Future. Poslední větev volá bránu znovu také uvnitř _finish; nejde o jediný garantovaný callback.

**Volající a závislosti:** FilledButton.onPressed ve V2 build.

**Čas a souběh:** Await určuje pořadí v jednom handleru; samo neserializuje další uživatelská volání.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-338ddcb501738842"></a>
### `_WizardV2ViewState._branaPustiDal`

**ID:** `SYMBOL-338ddcb501738842` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:205`.

```dart
bool _branaPustiDal()
```

Převede aktuální důvod blokace na srozumitelnou UI odpověď.

**Vstupy:** controller.duvodZablokovani.

**Výsledek:** True při null, jinak false.

**Postup a invarianty:** Při null propustí. Jinak skryje stávající snackbar a zobrazí důvod s key wizard_brana_kroku, délkou 5 sekund a floating chováním.

**Vedlejší účinky:** UI snackbar; žádný vlastní zápis profilu.

**Chyby a zotavení:** Controller může vrátit null i při chybě callbacku. True tedy není potvrzení validity všech polí. Samotný snackbar zde nepřidává další klinické odůvodnění.

**Volající a závislosti:** _onPrimary a _finish.

**Čas a souběh:** Hodnotí aktuální stav při klepnutí. Čas 5 sekund je parametr oznámení, ne trvání ochrany.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-6b8372ca8b8dd127"></a>
### `_WizardV2ViewState._finish`

**ID:** `SYMBOL-6b8372ca8b8dd127` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:227`.

```dart
Future<void> _finish()
```

Po splnění aktuální brány dokončí průvodce a přejde na Přehled.

**Vstupy:** Brána, WizardCubit z contextu a mounted.

**Výsledek:** Future\<void>.

**Postup a invarianty:** Znovu ověří _branaPustiDal, await completeWizard a až potom při mounted zavolá goNamed(dashboard). Stejná metoda slouží Hotovo i Dokončit teď.

**Vedlejší účinky:** Delegované zápisy dokončení a prahů, spuštění dalších sync/heartbeat kroků v cubitu, navigace.

**Chyby a zotavení:** Bez místní catch a busy ochrany. completeWizard zapisuje wizard_completed před dalšími await zápisy; pozdější chyba proto nemusí ponechat původní stav. Serverový profil se tam odesílá bez čekání na jeho úspěch. Doručení heartbeat ani funkční integrace se zde nepotvrzují.

**Volající a závislosti:** _onPrimary na posledním kroku a callback Dokončit teď.

**Čas a souběh:** Není atomickou transakcí UI, nastavení a serveru. Při zániku widgetu se po návratu nenaviguje, již provedené zápisy se tím nevracejí.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-705bc0f700a8149f"></a>
### `_WizardV2ViewState._onSystemBack`

**ID:** `SYMBOL-705bc0f700a8149f` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:249`.

```dart
void _onSystemBack()
```

Převede systémové Zpět na návrat v krocích nebo vysvětlení na začátku.

**Vstupy:** controller.isFirst, locale a context.

**Výsledek:** void.

**Postup a invarianty:** Mimo první krok spustí unawaited controller.back a skončí. Na prvním skryje předchozí snackbar a zobrazí wizardV2BackBlocked na 3 sekundy.

**Vedlejší účinky:** Navigační pohyb/případný zápis ID nebo pouze snackbar.

**Chyby a zotavení:** Samo neukončí průvodce a neoznačí ho za hotový. Nečeká na úspěch back perzistence; její chybu zde nezachytává.

**Volající a závislosti:** PopScope callback, pokud se pop skutečně neprovedl.

**Čas a souběh:** Délka snackbar není další datová brána. Možnost Dokončit teď je samostatné aktuální pravidlo shellu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-6ce865122ff5b0cf"></a>
### `_WizardV2ViewState.build`

**ID:** `SYMBOL-6ce865122ff5b0cf` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:267`.

```dart
Widget build(BuildContext context)
```

Sestaví viditelný krok, indikátor postupu a navigační tlačítka.

**Vstupy:** Localizations, controller.steps/index/progress a canFinishHere/isLast.

**Výsledek:** PopScope se Scaffold, WizardScope a PageView.

**Postup a invarianty:** canPop=false. Čítač používá index+1 a skutečný stepCount. PageView nepovoluje posun gestem; každý krok má vlastní svislý scroll. Zpět se skryje na prvním kroku, Dokončit teď se zobrazí od optional oblasti mimo poslední krok, hlavní tlačítko na konci změní text na Hotovo.

**Vedlejší účinky:** Widgetová závislost na controlleru a zapojení navigačních callbacků.

**Chyby a zotavení:** Tlačítka se v tomto shellu samostatně nevypínají podle WizardState.isSaving. Struktura scrollu není důkaz, že se všechny popisky vejdou při 160/200 % na skutečném telefonu.

**Volající a závislosti:** Flutter po initState a po controller listeneru.

**Čas a souběh:** Progress a viditelnost tlačítek popisují navigační pozici. Nejsou souhrnem prokazatelně přijatých oprávnění nebo synchronizovaných údajů.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-b5c0a4ce3906aa78"></a>
### `@event:wizard.systemBackRequested`

**ID:** `SYMBOL-b5c0a4ce3906aa78` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:275`.

```dart
(didPop, _)
```

Obslouží systémový pokus o návrat, který PopScope sám nepustil.

**Zdrojová vazba:** `_WizardV2ViewState.build.@onPopInvokedWithResult:1`; stabilní role `wizard.systemBackRequested`.

**Vstupy:** didPop a ignorovaný návratový výsledek.

**Výsledek:** void.

**Postup a invarianty:** Při didPop=true nic dalšího nedělá. Jinak volá _onSystemBack.

**Vedlejší účinky:** Případná navigace uvnitř průvodce nebo snackbar.

**Chyby a zotavení:** Nevolá _finish a nezapisuje samo wizard_completed.

**Volající a závislosti:** PopScope z V2 build.

**Čas a souběh:** Stabilní role: wizard.systemBackRequested; guard brání dvojímu zpracování již provedeného pop.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-8791f1561e7b316e"></a>
### `@event:wizard.finishEarlyRequested`

**ID:** `SYMBOL-8791f1561e7b316e` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_v2_page.dart:336`.

```dart
()
```

Zahájí časné dokončení po volbě Dokončit teď.

**Zdrojová vazba:** `_WizardV2ViewState.build.@onPressed:1`; stabilní role `wizard.finishEarlyRequested`.

**Vstupy:** Uzavřený State a dostupnost tlačítka canFinishEarly.

**Výsledek:** void; unawaited Future _finish.

**Postup a invarianty:** Deleguje _finish, který sám znovu ověřuje aktuální bránu a awaituje completeWizard.

**Vedlejší účinky:** Spuštění stejné dokončovací cesty jako Hotovo.

**Chyby a zotavení:** Callback sám nečeká, nepřidává catch ani samostatný busy příznak. Viditelnost tlačítka není potvrzení, že ostatní volitelné kroky jsou nastavené.

**Volající a závislosti:** TextButton Dokončit teď v optional oblasti mimo poslední krok.

**Čas a souběh:** Stabilní role: wizard.finishEarlyRequested. Žádný nový vykonaný Flutter případ se této větvi nepřipisuje.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-0d1b69a11887fe13"></a>
### `WizardController`

**ID:** `SYMBOL-0d1b69a11887fe13` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:19`.

```dart
class WizardController extends ChangeNotifier
```

Řídí viditelné kroky, jejich pořadí, obnovení postupu a okamžitou bránu aktuálního kroku.

**Vstupy:** Seznam WizardStep a UserSettingsService dodané konstruktorem; registrované callbacky bran.

**Výsledek:** ChangeNotifier s aktuálním indexem, odvozenými stavy a Future metodami pohybu.

**Postup a invarianty:** Uchovává původní seznam a index 0. Navigace mění index, ukládá stabilní ID a až potom oznamuje změnu. Brána vyhodnocuje živý callback aktuálního ID; jednotlivé formuláře a hodnoty spravuje WizardCubit.

**Vedlejší účinky:** Zápis postupu do nastavení, notifikace posluchačům a diagnostický debugPrint při chybě brány.

**Chyby a zotavení:** Není společnou transakcí s daty formulářů. Konstruktor neověřuje neprázdnost, unikátnost ani nečíselnost ID; pohyb nemá rollback nebo společný busy mutex.

**Volající a závislosti:** Vytváří _WizardV2ViewState.initState; používá V2 shell, jednotlivé kroky přes WizardScope a shrnutí pro Dodělat.

**Čas a souběh:** Starý komentář o dokončení pouze posledním krokem neodpovídá současnému canFinishHere. Časový stav se řídí aktuálním tělem, ne tímto komentářem.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-71843695a9ef9f89"></a>
### `WizardController.new`

**ID:** `SYMBOL-71843695a9ef9f89` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:20`.

```dart
WizardController({
    required List<WizardStep> steps,
    required UserSettingsService settings,
  })  : _steps = steps,
        _settings = settings
```

Převezme seznam kroků a úložiště pro jednu instanci navigace.

**Vstupy:** required List\<WizardStep> steps a UserSettingsService settings.

**Výsledek:** Controller s referencemi _steps a _settings, výchozím indexem 0 a prázdnou mapou bran.

**Postup a invarianty:** Initializer přiřadí vstupní reference; nevytváří kopii seznamu a neobnovuje uložený krok.

**Vedlejší účinky:** Pouze paměť; restoreProgress volá až vlastník po registraci posluchače.

**Chyby a zotavení:** Chybějící logické invarianty seznamu zde neodmítá. Pozdější přístup current nad prázdným nebo změněným seznamem může selhat.

**Volající a závislosti:** _WizardV2ViewState.initState s výsledkem buildWizardV2Steps.

**Čas a souběh:** Počet a pořadí viditelných kroků musí zůstat konzistentní se seznamem použitým k obnově.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-8c6e7f80d34862bc"></a>
### `WizardController.steps`

**ID:** `SYMBOL-8c6e7f80d34862bc` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:31`.

```dart
List<WizardStep> get steps
```

Zpřístupní seznam kroků bez možnosti přímé změny vráceného seznamu.

**Vstupy:** Aktuální interní _steps.

**Výsledek:** List.unmodifiable(_steps).

**Postup a invarianty:** Vytvoří neměnný seznam; nejde o hluboké zmrazení jednotlivých WizardStep objektů ani o ochranu původní reference před změnou jiným vlastníkem.

**Vedlejší účinky:** Alokace návratového seznamu, bez zápisu nastavení a bez notify.

**Chyby a zotavení:** Nevaliduje ID a neodstraňuje duplicity.

**Volající a závislosti:** V2 build sestavující PageView a další čtenáři controlleru.

**Čas a souběh:** Vrácený snapshot odpovídá okamžiku volání getteru.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-0826ac32a25fd2a0"></a>
### `WizardController.index`

**ID:** `SYMBOL-0826ac32a25fd2a0` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:32`.

```dart
int get index
```

Vrátí aktuální index kroku.

**Vstupy:** Interní _index.

**Výsledek:** Int.

**Postup a invarianty:** Přímo vrací uložené číslo bez přepočtu podle ID.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Neověřuje rozsah vůči seznamu; ten závisí na předchozích navigačních operacích.

**Volající a závislosti:** V2 PageController, ukazatel Krok a progress.

**Čas a souběh:** Index se u pohybu mění ještě před dokončením perzistence.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-de6da60a0adda33f"></a>
### `WizardController.stepCount`

**ID:** `SYMBOL-de6da60a0adda33f` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:33`.

```dart
int get stepCount
```

Vrátí počet aktuálně viditelných kroků.

**Vstupy:** _steps po platformním a službovém filtrování.

**Výsledek:** Délka seznamu.

**Postup a invarianty:** Přímo čte length; nepočítá pevně šestnáct položek původního registru.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Nula je možný návrat getteru, ne automatický důkaz připravenosti zbytku controlleru na prázdný seznam.

**Volající a závislosti:** V2 textový čítač, progress a navazující logika posledního kroku.

**Čas a souběh:** Nezahrnuje skryté kroky ani stav dokončení jednotlivých formulářů.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-b08e5562d0d32c4b"></a>
### `WizardController.current`

**ID:** `SYMBOL-b08e5562d0d32c4b` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:34`.

```dart
WizardStep get current
```

Vybere krok na aktuálním indexu.

**Vstupy:** _steps a _index.

**Výsledek:** WizardStep.

**Postup a invarianty:** Použije přímé indexování _steps[_index].

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Nemá místní bounds kontrolu; prázdný seznam nebo neplatný index mohou vyvolat RangeError.

**Volající a závislosti:** Brána aktuálního kroku a _persist.

**Čas a souběh:** Nejde o hledání prvního nedokončeného kroku.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-7c33a245b06d526c"></a>
### `WizardController.isFirst`

**ID:** `SYMBOL-7c33a245b06d526c` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:35`.

```dart
bool get isFirst
```

Určí, zda je index na začátku.

**Vstupy:** _index.

**Výsledek:** Boolean _index == 0.

**Postup a invarianty:** Porovná pouze index, nikoli obsah seznamu.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Také prázdný controller s indexem 0 vrátí true; sám tím nezaručuje existenci prvního kroku.

**Volající a závislosti:** Tlačítko Zpět, back a systémové Zpět ve V2 shellu.

**Čas a souběh:** Čistá okamžitá podmínka.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-4cee7420d529d207"></a>
### `WizardController.isLast`

**ID:** `SYMBOL-4cee7420d529d207` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:36`.

```dart
bool get isLast
```

Určí, zda index odpovídá poslední položce.

**Vstupy:** _index a _steps.length.

**Výsledek:** Boolean _index == length - 1.

**Postup a invarianty:** Přímé porovnání; u prázdného seznamu a indexu 0 je false.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Nenahrazuje obecné ověření rozsahu nebo hotovosti formulářů.

**Volající a závislosti:** next, primární tlačítko a potlačení Dokončit teď na posledním kroku.

**Čas a souběh:** Hotovo je volba UI podle této podmínky; samotný getter nic neukládá.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-0e1945c757b4c23a"></a>
### `WizardController.progress`

**ID:** `SYMBOL-0e1945c757b4c23a` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:39`.

```dart
double get progress
```

Vypočte podíl zobrazený horním indikátorem průvodce.

**Vstupy:** _index a počet kroků.

**Výsledek:** Double, pro prázdný seznam 0.

**Postup a invarianty:** Pro neprázdný seznam vrací (_index + 1) / length. První krok z N tedy začíná na 1/N, ne na nule.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Výsledek sám neořezává do 0..1; předpokládá platný index. Není to podíl úspěšně uložených nastavení.

**Volající a závislosti:** LinearProgressIndicator v _WizardV2ViewState.build.

**Čas a souběh:** Čisté UI číslo bez klinického významu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-8e5cdd76d84325fa"></a>
### `WizardController.firstOptionalIndex`

**ID:** `SYMBOL-8e5cdd76d84325fa` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:46`.

```dart
int get firstOptionalIndex
```

Najde hranici, od které shell může nabídnout časné dokončení.

**Vstupy:** _steps a příznak optional každého kroku.

**Výsledek:** První index nebo -1.

**Postup a invarianty:** indexWhere volá predikát optional a končí první shodou.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Nekontroluje, zda za prvním optional nenásleduje další povinný krok; tento invariant patří pořadí registru.

**Volající a závislosti:** canFinishHere.

**Čas a souběh:** Počítá podle viditelného filtrovaného seznamu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-4808554b3697ee37"></a>
### `@event:wizard.stepIsOptional`

**ID:** `SYMBOL-4808554b3697ee37` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:46`.

```dart
(s)
```

Vybere první krok označený jako nepovinný.

**Zdrojová vazba:** `WizardController.firstOptionalIndex.@indexWhere:1`; stabilní role `wizard.stepIsOptional`.

**Vstupy:** WizardStep s.

**Výsledek:** s.optional.

**Postup a invarianty:** Jediný predikát indexWhere; neověřuje stav dat nebo splnění brány.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Nemá vlastní catch; výjimku nestandardního getteru by předal volajícímu.

**Volající a závislosti:** WizardController.firstOptionalIndex.

**Čas a souběh:** Stabilní role události: wizard.stepIsOptional.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-3860622c72282e5a"></a>
### `WizardController.canFinishHere`

**ID:** `SYMBOL-3860622c72282e5a` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:54`.

```dart
bool get canFinishHere
```

Určí, zda aktuální pozice leží v oblasti časného dokončení.

**Vstupy:** firstOptionalIndex a _index.

**Výsledek:** first >= 0 && _index >= first.

**Postup a invarianty:** Bez optional kroku vrací false. Od prvního optional dále true, včetně posledního kroku; shell poslední pozici navíc sám vylučuje ze zobrazení Dokončit teď.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Nevyhodnocuje bránu konkrétního kroku a nepotvrzuje funkční připojení. K rozhodnutí o odchodu patří ještě _branaPustiDal a completeWizard.

**Volající a závislosti:** _WizardV2ViewState.build.

**Čas a souběh:** Přesný kraj prvního optional je zahrnut.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-e97b22ea6cd4156a"></a>
### `WizardController.restoreProgress`

**ID:** `SYMBOL-e97b22ea6cd4156a` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:64`.

```dart
Future<void> restoreProgress()
```

Obnoví index z uložené hodnoty a případně převede starý číselný formát na ID.

**Vstupy:** Aktuální viditelné kroky a výsledek getWizardProgressStepId.

**Výsledek:** Future\<void>.

**Postup a invarianty:** Prázdný seznam vrátí hned. Jinak načte saved, zavolá resolveSavedProgress nad dnešními ID, přiřadí index a pokud je idToPersist nenull, ihned ho uloží. Potom notifyListeners.

**Vedlejší účinky:** Možný zápis migrovaného ID a oznámení navigace.

**Chyby a zotavení:** Nemá místní catch. Při chybě zápisu už může být index změněný, ale notify se neprovede. Neobnovuje ani nevaliduje data formulářů.

**Volající a závislosti:** _WizardV2ViewState.initState; následný then pouze sesadí PageController s výsledným indexem.

**Čas a souběh:** Čte dnešní filtrovaný seznam. Překlad historického číselného indexu vyžaduje odpovídající historické pořadí a platformní filtr.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-430d1bd19eafe7b6"></a>
### `WizardController.resolveSavedProgress`

**ID:** `SYMBOL-430d1bd19eafe7b6` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:119`.

```dart
static WizardProgressResolution resolveSavedProgress({
    required String? saved,
    required List<String> ids,
  })
```

Čistě přeloží uložený text na index v dnešním seznamu kroků.

**Vstupy:** String? saved a List\<String> ids.

**Výsledek:** WizardProgressResolution(index, idToPersist).

**Postup a invarianty:** Prázdný seznam, null nebo prázdný trim vrací index 0 bez ID. Číselný text v rozsahu vrací daný index a odpovídající ID k uložení; číslo mimo rozsah index 0 a první ID. Známý nečíselný text vrací první index shody bez zápisu; neznámý text index 0 bez zápisu.

**Vedlejší účinky:** Žádné I/O; úložiště používá až restoreProgress.

**Chyby a zotavení:** Neověřuje unikátnost ID; numerické ID by se interpretovalo jako starý index. Neznámé ID není důkaz konkrétního nedokončeného kroku. Do seznamu se nedosazuje poslední krok.

**Volající a závislosti:** restoreProgress, samostatně také projektové testy; ty se tímto dokumentačním čtením nespouštěly.

**Čas a souběh:** Příklady podle kódu: saved="1" s [welcome,target] dává (1,target); saved="99" dává (0,welcome); saved="removed" dává (0,null). Jde o nevykonané ilustrační příklady.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-9b38aea11cc9f82a"></a>
### `WizardController.registrujBranu`

**ID:** `SYMBOL-9b38aea11cc9f82a` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:167`.

```dart
void registrujBranu(String stepId, String? Function() brana)
```

Zaregistruje živý callback rozhodnutí pro ID kroku.

**Vstupy:** stepId a String? Function() brana.

**Výsledek:** void.

**Postup a invarianty:** Přiřadí callback do mapy pod stepId; případná starší registrace stejného ID je nahrazena.

**Vedlejší účinky:** Změna mapy v paměti, bez notifyListeners a bez vyvolání brány.

**Chyby a zotavení:** Neověřuje existenci ID v seznamu a sám nepřekládá chyby callbacku.

**Volající a závislosti:** Těla kroků, zejména profil; shell čte výsledek přes duvodZablokovani.

**Čas a souběh:** Registrace může vzniknout během stavby widgetu; vyhodnocení je odloženo až na konkrétní požadavek dalšího kroku.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-83abc0eb39ab3055"></a>
### `WizardController.odregistrujBranu`

**ID:** `SYMBOL-83abc0eb39ab3055` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:174`.

```dart
void odregistrujBranu(String stepId, String? Function() brana)
```

Odebere bránu jen tehdy, pokud ji stále vlastní tentýž callback.

**Vstupy:** stepId a konkrétní instance brana.

**Výsledek:** void.

**Postup a invarianty:** Porovná identical(_brany[stepId], brana); jen při shodě odstraní položku.

**Vedlejší účinky:** Případné odstranění mapového záznamu, bez notify.

**Chyby a zotavení:** Starý dispose nesmaže novější callback pod stejným ID. Nesprávná nebo již nahrazená instance je no-op.

**Volající a závislosti:** Dispose nebo změna závislostí těla kroku registrovaného přes registrujBranu.

**Čas a souběh:** Identita funkce chrání překryv starého a nového State při přestavbě.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-c0b91a4d91b47911"></a>
### `WizardController.duvodZablokovani`

**ID:** `SYMBOL-c0b91a4d91b47911` · **Druh:** `getter` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:182`.

```dart
String? get duvodZablokovani
```

Zeptá se aktuálního kroku, zda smí uživatel pokračovat.

**Vstupy:** _steps, current.id a mapa callbacků.

**Výsledek:** String důvodu nebo null.

**Postup a invarianty:** Prázdný seznam dává null. V try zavolá callback aktuálního ID, pokud existuje. Chybějící callback, jeho null nebo výjimka vedou na null; při výjimce navíc debugPrint.

**Vedlejší účinky:** Vyvolání cizího vlastního callbacku a případný debug log.

**Chyby a zotavení:** Chyba brány je zde fail open, tedy neblokuje. Nejde o obecnou validaci klinických dat, systémových oprávnění ani všech předchozích kroků.

**Volající a závislosti:** _WizardV2ViewState._branaPustiDal.

**Čas a souběh:** Výsledek se získává při každém volání z aktuálního stavu. Callback by neměl spoléhat na to, že bude zavolán právě jednou.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-53beeec972d48acd"></a>
### `WizardController.next`

**ID:** `SYMBOL-53beeec972d48acd` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:192`.

```dart
Future<void> next()
```

Posune postup o jeden krok vpřed.

**Vstupy:** Aktuální index a seznam.

**Výsledek:** Future\<void>.

**Postup a invarianty:** Na posledním kroku skončí bez změny. Jinak zvýší index, await _persist a teprve potom notifyListeners.

**Vedlejší účinky:** Změna indexu, zápis ID, notifikace posluchače.

**Chyby a zotavení:** Bránu nevolá sám; tu hlídá V2 shell před delegací. Při chybě perzistence index nevrací a notifikace se neprovede. Prázdný seznam není samostatně ošetřen.

**Volající a závislosti:** _WizardV2ViewState._onPrimary.

**Čas a souběh:** Bez mutexu nebo busy ochrany. Více překrývajících se volání není zde serializováno.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-f90588ff25e05456"></a>
### `WizardController.back`

**ID:** `SYMBOL-f90588ff25e05456` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:199`.

```dart
Future<void> back()
```

Posune postup o jeden krok zpět.

**Vstupy:** Aktuální index a seznam.

**Výsledek:** Future\<void>.

**Postup a invarianty:** Na první pozici skončí. Jinak sníží index, uloží ID a poté notifyListeners.

**Vedlejší účinky:** Paměťový index, perzistence a notifikace.

**Chyby a zotavení:** Nevyhodnocuje bránu odcházeného formuláře. Při chybě úložiště není rollback a chybí následné notify.

**Volající a závislosti:** Tlačítko Zpět a _onSystemBack ve V2 shellu.

**Čas a souběh:** Systémová cesta volá back přes unawaited; úspěšný začátek návratu není potvrzení dokončení zápisu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-6777fe7d8748a48f"></a>
### `WizardController.goTo`

**ID:** `SYMBOL-6777fe7d8748a48f` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:206`.

```dart
Future<void> goTo(int i)
```

Přepne přímo na požadovaný platný index.

**Vstupy:** Int i, délka seznamu a aktuální index.

**Výsledek:** Future\<void>.

**Postup a invarianty:** Záporný index, index alespoň length a aktuální index jsou no-op. Jinak přiřadí i, uloží aktuální ID a oznámí změnu.

**Vedlejší účinky:** Možný zápis postupu a notify.

**Chyby a zotavení:** Neověřuje bránu ani dokončení přeskočených kroků. Chyba _persist může zanechat změněný index bez notifikace.

**Volající a závislosti:** goToId, navigační akce kroků a shrnutí.

**Čas a souběh:** Není zde společná transakce s vlastními daty formulářů.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-4d6aa2a1394624fe"></a>
### `WizardController.indexOfId`

**ID:** `SYMBOL-4d6aa2a1394624fe` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:216`.

```dart
int indexOfId(String id)
```

Najde viditelný krok podle jeho stabilního označení.

**Vstupy:** String id a _steps.

**Výsledek:** První index shody nebo -1.

**Postup a invarianty:** indexWhere porovnává step.id == id.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Skrytý nebo neznámý krok má -1; duplicity ID nejsou rozlišeny a vyhraje první.

**Volající a závislosti:** goToId a stav nabídky Dodělat ve shrnutí.

**Čas a souběh:** Vyhledává v současném platformně filtrovaném seznamu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-6893d5237afbf700"></a>
### `@event:wizard.stepMatchesSavedId`

**ID:** `SYMBOL-6893d5237afbf700` · **Druh:** `callback` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:216`.

```dart
(s)
```

Porovná ID jedné položky s hledaným ID.

**Zdrojová vazba:** `WizardController.indexOfId.@indexWhere:1`; stabilní role `wizard.stepMatchesSavedId`.

**Vstupy:** WizardStep s a uzavřené String id.

**Výsledek:** Boolean s.id == id.

**Postup a invarianty:** Přesná rovnost řetězců, bez trimování nebo překladů.

**Vedlejší účinky:** Žádné.

**Chyby a zotavení:** Nemá vlastní catch. Neověřuje, že ID je nenumerické nebo unikátní.

**Volající a závislosti:** indexOfId.

**Čas a souběh:** Stabilní role události: wizard.stepMatchesSavedId.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-49e6bb0f678041d2"></a>
### `WizardController.goToId`

**ID:** `SYMBOL-49e6bb0f678041d2` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:219`.

```dart
Future<bool> goToId(String id)
```

Převede žádost o konkrétní krok na indexovou navigaci.

**Vstupy:** String id.

**Výsledek:** Future\<bool>.

**Postup a invarianty:** Při indexOfId < 0 vrátí false. Jinak await goTo(index) a vrátí true; také již aktuální krok může skončit true přes no-op goTo.

**Vedlejší účinky:** Případná perzistence a notifikace delegovaného pohybu.

**Chyby a zotavení:** Chybu goTo nepřevádí na false, propaguje ji. True znamená nalezený a obsloužený navigační cíl, nikoli opravené nastavení nebo připojení.

**Volající a závislosti:** Shrnutí a jiné kroky přes WizardScope.

**Čas a souběh:** Výsledek nepřidává samostatnou kontrolu registrace brány nebo hotovosti formuláře.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-b4ada7811ebe6020"></a>
### `WizardController._persist`

**ID:** `SYMBOL-b4ada7811ebe6020` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:228`.

```dart
Future<void> _persist()
```

Zapíše stabilní ID aktuálního kroku do uživatelských nastavení.

**Vstupy:** current.id a _settings.

**Výsledek:** Future\<void> ze setWizardProgressStepId.

**Postup a invarianty:** Přímo deleguje jeden zápis; neukládá číselný index ani per-krok splněno/nesplněno.

**Vedlejší účinky:** Zápis průběžné pozice.

**Chyby a zotavení:** Chyba current nebo úložiště propaguje. Dokončení této Future nepotvrzuje serverovou synchronizaci ani všechna ostatní nastavení.

**Volající a závislosti:** next, back a goTo.

**Čas a souběh:** Volá se po paměťové změně indexu; rollback není součástí helperu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-f7f4297d84c873df"></a>
### `WizardProgressResolution`

**ID:** `SYMBOL-f7f4297d84c873df` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:233`.

```dart
class WizardProgressResolution
```

Nese výsledek překladu uložené pozice.

**Vstupy:** index a optional idToPersist.

**Výsledek:** Neměnný datový objekt.

**Postup a invarianty:** Odděluje požadovanou pozici od případné okamžité migrace uloženého textu.

**Vedlejší účinky:** Pouze paměť.

**Chyby a zotavení:** Sám index nevaliduje a nic neukládá.

**Volající a závislosti:** resolveSavedProgress a restoreProgress.

**Čas a souběh:** idToPersist=null znamená žádný požadovaný zápis z tohoto překladu, nikoli automaticky platné historické ID.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-893162839a150049"></a>
### `WizardProgressResolution.new`

**ID:** `SYMBOL-893162839a150049` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:234`.

```dart
const WizardProgressResolution({required this.index, this.idToPersist})
```

Sestaví návratový kontejner překladu postupu.

**Vstupy:** required int index a optional String? idToPersist.

**Výsledek:** Const WizardProgressResolution.

**Postup a invarianty:** Přiřadí dvě final pole bez dalšího rozhodování.

**Vedlejší účinky:** Žádné I/O.

**Chyby a zotavení:** Nehlídá rozsah indexu a nevynucuje vazbu ID na seznam; tu zajišťuje volající výpočet.

**Volající a závislosti:** resolveSavedProgress v jednotlivých větvích.

**Čas a souběh:** Čisté vytvoření hodnoty.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-608c30d9ee0a5024"></a>
### `WizardScope`

**ID:** `SYMBOL-608c30d9ee0a5024` · **Druh:** `class` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:252`.

```dart
class WizardScope extends InheritedWidget
```

Zpřístupní navigační controller widgetům jednotlivých kroků.

**Vstupy:** Controller, child a běžný widget key.

**Výsledek:** InheritedWidget.

**Postup a invarianty:** Drží referenci controlleru. maybeOf ji získává z nejbližšího scope; updateShouldNotify sleduje změnu identity controlleru.

**Vedlejší účinky:** Vazba závislosti widgetového stromu.

**Chyby a zotavení:** Nenahrazuje ChangeNotifier posluchače V2 shellu a sama nepředstavuje uložení dat formuláře.

**Volající a závislosti:** _WizardV2ViewState.build a jednotlivé kroky.

**Čas a souběh:** Stejný controller s jiným indexem sám nevyvolá true v updateShouldNotify; V2 shell má vlastní listener.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-f78a1ee9d9eb10cd"></a>
### `WizardScope.new`

**ID:** `SYMBOL-f78a1ee9d9eb10cd` · **Druh:** `constructor` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:253`.

```dart
const WizardScope({
    super.key,
    required this.controller,
    required super.child,
  })
```

Obalí podstrom kroků konkrétním controllerem.

**Vstupy:** key,required controller,required child.

**Výsledek:** Const WizardScope.

**Postup a invarianty:** Uloží controller a předá parametry InheritedWidget.

**Vedlejší účinky:** Pouze vytvoření widgetového popisu.

**Chyby a zotavení:** Neobnovuje postup a nepřidává validaci controlleru.

**Volající a závislosti:** _WizardV2ViewState.build.

**Čas a souběh:** Konstrukce není potvrzení, že je widget již připojený nebo vykreslený.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-6003e411a8f97a0b"></a>
### `WizardScope.maybeOf`

**ID:** `SYMBOL-6003e411a8f97a0b` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:262`.

```dart
static WizardController? maybeOf(BuildContext context)
```

Vyhledá controller průvodce dostupný z daného BuildContext.

**Vstupy:** BuildContext context.

**Výsledek:** WizardController? nejbližšího WizardScope.

**Postup a invarianty:** dependOnInheritedWidgetOfExactType registruje závislost a vrací optional controller.

**Vedlejší účinky:** Widgetová závislost, bez zápisu nastavení.

**Chyby a zotavení:** Bez okolního scope vrací null; samostatný krok nebo test nemusí mít controller.

**Volající a závislosti:** Kroky, zejména profilová brána a shrnutí Dodělat.

**Čas a souběh:** Dostupnost závisí na místě contextu v aktuálním stromu.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).


<a id="symbol-216fadd36a35a03d"></a>
### `WizardScope.updateShouldNotify`

**ID:** `SYMBOL-216fadd36a35a03d` · **Druh:** `method` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/wizard_controller.dart:266`.

```dart
bool updateShouldNotify(WizardScope oldWidget)
```

Určí, zda změna scope vyžaduje oznámení závislým widgetům.

**Vstupy:** WizardScope oldWidget a současný controller.

**Výsledek:** Boolean oldWidget.controller != controller.

**Postup a invarianty:** Porovná controllerové reference; neporovnává index, seznam nebo stav formulářů.

**Vedlejší účinky:** Rozhodnutí frameworku o oznámení závislostem.

**Chyby a zotavení:** Není celkovým detektorem změn průvodce; navigační změny obsluhuje samostatný ChangeNotifier listener.

**Volající a závislosti:** Flutter při aktualizaci InheritedWidget.

**Čas a souběh:** Žádné I/O nebo perzistence.

**Ověření:** individuální čtení současného těla a jeho konkrétních vazeb, přesná syntaxe 52 definic bez chyby. Nevydává se za vykonaný Flutter/úložiště/síť/zařízení průchod.

**Kontext:** [obnova, navigace, brána a částečné dokončení](../../technika/pruvodce-navigace.md).
