# Průvodce V2 — profil

[Uživatelský průchod](../../uzivatel/profil-a-shrnuti-v-pruvodci.md) · [Technika](../../technika/pruvodce-profil-a-shrnuti.md) · [Pole a callback role](pruvodce-profil-shrnuti-pole.md) · [Reference funkcí](../README.md)

Celý zdroj je přečtený. Následují všechny jeho individuální definice včetně tříd, enumů, konstruktorů a anonymních callbacků; zachovávají původní ID. Veřejný prototyp je očištěný od komentářů, zatímco číselné rozsahy odpovídají původní uložené AST v přesně shodném zdroji. Nový parser ani běh aplikace neproběhly. Platnost konkrétního vydání určuje [matice vydání](../../zmeny/vydani.md).

Ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře (`1d4fc0e26`, poprvé ve vydaném APK 1.42.0+56; ve starším APK 1.41.0+55 ještě ne) se předvyplněné ISF a ICR píší podle jazyka aplikace s desetinnou čárkou (cs, sk) nebo tečkou (en). Hodnota, zaokrouhlení na jednu desetinu, meze ani ukládání se nemění; pole čte obojí. Přibyla karta `_predvyplnCislo`; karty `_load`, jeho druhého `setState` a `_mergeLateProfile` uvádějí rozsah HEAD.

| Definice | Druh | Původní ID |
|---|---|---|
| [`ProfileStep`](#symbol-4aea27677629c032) | class | `SYMBOL-4aea27677629c032` |
| [`ProfileStep.new`](#symbol-be66efcf9af62926) | constructor | `SYMBOL-be66efcf9af62926` |
| [`ProfileStep.id`](#symbol-b1280cac290fdb8f) | getter | `SYMBOL-b1280cac290fdb8f` |
| [`ProfileStep.optional`](#symbol-1f6533ef76b77781) | getter | `SYMBOL-1f6533ef76b77781` |
| [`ProfileStep.title`](#symbol-49c158d772a6bb19) | method | `SYMBOL-49c158d772a6bb19` |
| [`ProfileStep.build`](#symbol-207b9e0b5ee60681) | method | `SYMBOL-207b9e0b5ee60681` |
| [`_ValueChoice`](#symbol-2693c5972f7c1013) | enum | `SYMBOL-2693c5972f7c1013` |
| [`IcrBrana`](#symbol-b0aacdbf6159f825) | enum | `SYMBOL-b0aacdbf6159f825` |
| [`vyhodnotIcrBranu`](#symbol-1db9e91acd965fb4) | function | `SYMBOL-1db9e91acd965fb4` |
| [`_ProfileStepBody`](#symbol-3a9be4fade90105d) | class | `SYMBOL-3a9be4fade90105d` |
| [`_ProfileStepBody.new`](#symbol-710d069b73711a7b) | constructor | `SYMBOL-710d069b73711a7b` |
| [`_ProfileStepBody.createState`](#symbol-f942f53cc0783ddb) | method | `SYMBOL-f942f53cc0783ddb` |
| [`_SaveState`](#symbol-b20434b342103431) | enum | `SYMBOL-b20434b342103431` |
| [`_ProfileStepBodyState`](#symbol-6e19bd86c9ef85e2) | class | `SYMBOL-6e19bd86c9ef85e2` |
| [`_ProfileStepBodyState.initState`](#symbol-02734389dfac5447) | method | `SYMBOL-02734389dfac5447` |
| [`_ProfileStepBodyState.didChangeDependencies`](#symbol-4975e3a2aa57dfce) | method | `SYMBOL-4975e3a2aa57dfce` |
| [`_ProfileStepBodyState._odhlasBranu`](#symbol-bfb90d47aef39ada) | method | `SYMBOL-bfb90d47aef39ada` |
| [`_ProfileStepBodyState._duvodZablokovani`](#symbol-074a086018f096b5) | method | `SYMBOL-074a086018f096b5` |
| [`_ProfileStepBodyState.didChangeAppLifecycleState`](#symbol-915ecffa8159ad00) | method | `SYMBOL-915ecffa8159ad00` |
| [`_ProfileStepBodyState._touch`](#symbol-7c8a2d38acf949e3) | method | `SYMBOL-7c8a2d38acf949e3` |
| [`_ProfileStepBodyState._touch.@Timer:1`](#symbol-0404c3427aba4318) | callback | `SYMBOL-0404c3427aba4318` |
| [`_ProfileStepBodyState._load`](#symbol-c5f394d46ca5f0b2) | method | `SYMBOL-c5f394d46ca5f0b2` |
| [`_ProfileStepBodyState._load.@setState:1`](#symbol-65942a8c386ebc44) | callback | `SYMBOL-65942a8c386ebc44` |
| [`_ProfileStepBodyState._load.@setState:2`](#symbol-663f115a952e92a8) | callback | `SYMBOL-663f115a952e92a8` |
| [`_ProfileStepBodyState._loadRememberedChoices`](#symbol-98a960df4c879939) | method | `SYMBOL-98a960df4c879939` |
| [`_ProfileStepBodyState._loadRememberedChoices.@setState:1`](#symbol-ef097490e9b7ac05) | callback | `SYMBOL-ef097490e9b7ac05` |
| [`_ProfileStepBodyState._choiceFromName`](#symbol-0654c86c09f724e9) | method | `SYMBOL-0654c86c09f724e9` |
| [`_ProfileStepBodyState._rememberChoice`](#symbol-ab5abc8184b482a2) | method | `SYMBOL-ab5abc8184b482a2` |
| [`_ProfileStepBodyState._setIcrAck`](#symbol-9662ac1049828d53) | method | `SYMBOL-9662ac1049828d53` |
| [`_ProfileStepBodyState._setIcrAck.@setState:1`](#symbol-7146798967bbbbef) | callback | `SYMBOL-7146798967bbbbef` |
| [`_ProfileStepBodyState._rememberAck`](#symbol-63f76283d8fe3467) | method | `SYMBOL-63f76283d8fe3467` |
| [`_ProfileStepBodyState._needsClinicalWrite`](#symbol-a42dc299dce94ecc) | getter | `SYMBOL-a42dc299dce94ecc` |
| [`_ProfileStepBodyState._reloadProfileForWrite`](#symbol-69fa7a26a4dea424) | method | `SYMBOL-69fa7a26a4dea424` |
| [`_ProfileStepBodyState._reloadProfileForWrite.@setState:1`](#symbol-17e0290e911e88c9) | callback | `SYMBOL-17e0290e911e88c9` |
| [`_ProfileStepBodyState._mergeLateProfile`](#symbol-4f17bf5c2bc8b370) | method | `SYMBOL-4f17bf5c2bc8b370` |
| [`_ProfileStepBodyState._predvyplnCislo`](#symbol-6996955c82ea1d91) | method | `SYMBOL-6996955c82ea1d91` |
| [`_ProfileStepBodyState._platnaHodnota`](#symbol-6bb09bd9526fe4da) | method | `SYMBOL-6bb09bd9526fe4da` |
| [`_ProfileStepBodyState._persist`](#symbol-755bad2349824954) | method | `SYMBOL-755bad2349824954` |
| [`_ProfileStepBodyState._persist.@setState:1`](#symbol-b4db5676ead03aef) | callback | `SYMBOL-b4db5676ead03aef` |
| [`_ProfileStepBodyState._persist.@setState:2`](#symbol-a087dd40a6332f85) | callback | `SYMBOL-a087dd40a6332f85` |
| [`_ProfileStepBodyState._persist.@setState:3`](#symbol-2d576f1f8c3d8a29) | callback | `SYMBOL-2d576f1f8c3d8a29` |
| [`_ProfileStepBodyState._persist.@setState:4`](#symbol-cdbaaf898f220e1e) | callback | `SYMBOL-cdbaaf898f220e1e` |
| [`_ProfileStepBodyState.dispose`](#symbol-80c0b5d0985bdcb0) | method | `SYMBOL-80c0b5d0985bdcb0` |
| [`_ProfileStepBodyState.dispose.@then:1`](#symbol-5451edada71bdfb9) | callback | `SYMBOL-5451edada71bdfb9` |
| [`_ProfileStepBodyState.dispose.@onError:1`](#symbol-df15597c57e94b2c) | callback | `SYMBOL-df15597c57e94b2c` |
| [`_ProfileStepBodyState._pendingFields`](#symbol-a9b17d9c9a4e1cf1) | method | `SYMBOL-a9b17d9c9a4e1cf1` |
| [`_ProfileStepBodyState._putValue`](#symbol-0c8036baf1db8c4a) | method | `SYMBOL-0c8036baf1db8c4a` |
| [`_ProfileStepBodyState._pickOnset`](#symbol-a2f7af1c5ad49777) | method | `SYMBOL-a2f7af1c5ad49777` |
| [`_ProfileStepBodyState._pickOnset.@setState:1`](#symbol-19662881a9560ea4) | callback | `SYMBOL-19662881a9560ea4` |
| [`_ProfileStepBodyState.build`](#symbol-3a7cbd7547e2e8fd) | method | `SYMBOL-3a7cbd7547e2e8fd` |
| [`_ProfileStepBodyState.build.@onChanged:1`](#symbol-20414a8bc9b0121b) | callback | `SYMBOL-20414a8bc9b0121b` |
| [`_ProfileStepBodyState.build.@onChanged:2`](#symbol-de2f81ab2180ba6d) | callback | `SYMBOL-de2f81ab2180ba6d` |
| [`_ProfileStepBodyState.build.@onChanged:3`](#symbol-04e13bebbe6b05f0) | callback | `SYMBOL-04e13bebbe6b05f0` |
| [`_ProfileStepBodyState.build.@onChanged:4`](#symbol-e2266eb11c1831e9) | callback | `SYMBOL-e2266eb11c1831e9` |
| [`_ProfileStepBodyState.build.@onChoice:1`](#symbol-698b32b7b1b2fd7a) | callback | `SYMBOL-698b32b7b1b2fd7a` |
| [`_ProfileStepBodyState.build.@onChoice:1.@setState:1`](#symbol-eb48b0fa0335c6ff) | callback | `SYMBOL-eb48b0fa0335c6ff` |
| [`_ProfileStepBodyState.build.@onChoice:2`](#symbol-aa268d67def04e30) | callback | `SYMBOL-aa268d67def04e30` |
| [`_ProfileStepBodyState.build.@onChoice:2.@setState:1`](#symbol-76674a005daca97f) | callback | `SYMBOL-76674a005daca97f` |
| [`_ProfileStepBodyState._valueSection`](#symbol-7a2c767b0df10c08) | method | `SYMBOL-7a2c767b0df10c08` |
| [`_ProfileStepBodyState._valueSection.@onTap:1`](#symbol-57eb3468314f85dd) | callback | `SYMBOL-57eb3468314f85dd` |
| [`_ProfileStepBodyState._valueSection.@onChanged:1`](#symbol-0f3609b7c9129712) | callback | `SYMBOL-0f3609b7c9129712` |
| [`_ProfileStepBodyState._valueSection.@onTap:2`](#symbol-563fa0dcb42bf644) | callback | `SYMBOL-563fa0dcb42bf644` |
| [`_ProfileStepBodyState._valueSection.@onChanged:2`](#symbol-ef55786ae21fe9df) | callback | `SYMBOL-ef55786ae21fe9df` |
| [`_ProfileStepBodyState._choiceTile`](#symbol-8022ad06ce01802e) | method | `SYMBOL-8022ad06ce01802e` |
| [`_ProfileStepBodyState._noteBox`](#symbol-70f75c514da29931) | method | `SYMBOL-70f75c514da29931` |
| [`_ProfileStepBodyState._saveIndicator`](#symbol-1f2073a685abe7b5) | method | `SYMBOL-1f2073a685abe7b5` |
| [`_ProfileStepBodyState._saveIndicator.@onPressed:1`](#symbol-ea26e4f321f0235d) | callback | `SYMBOL-ea26e4f321f0235d` |
| [`_ProfileStepBodyState._saveIndicator.@onPressed:2`](#symbol-d45d4e9a56c1204d) | callback | `SYMBOL-d45d4e9a56c1204d` |

<a id="symbol-4aea27677629c032"></a>

## ProfileStep

```dart
class ProfileStep extends WizardStep
```

**Identita:** `SYMBOL-4aea27677629c032`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 14–110. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Popisuje krok Váš profil a odděluje metadata navigace od vlastního ukládajícího formuláře.

**Vstupy a jednotky:** BuildContext pro nadpis/tělo; neobsahuje hodnoty profilu ani vlastní mutable stav.

**Výstup:** WizardStep s id profile, optional=true a tělem _ProfileStepBody.

**Postup a rozhodnutí:** Vrací stabilní ID, lokalizovaný titul a stavový widget; nepřidává showFor filtr, platí základní true.

**Vedlejší účinky:** Sama třída nic nepersistuje; práci zahájí až lifecycle jejího těla.

**Chyby a meze:** Příznak optional nevypíná ICR gate registrovanou tělem. Návštěva předchozího optional kroku může umožnit early finish bez tohoto kroku.

**Volající a návaznosti:** buildWizardV2Steps; WizardController čte id/optional, shell vykresluje build.

**Životní cyklus a platnost:** Konstantní popis v seznamu kroků; serverový stav a controllery vlastní samostatný State.

<a id="symbol-be66efcf9af62926"></a>

## ProfileStep.new

```dart
const ProfileStep()
```

**Identita:** `SYMBOL-be66efcf9af62926`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 95–95. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vytvoří konstantní popis profilového kroku bez uživatelských dat.

**Vstupy a jednotky:** Žádné parametry; nadřazený WizardStep má konstantní konstruktor.

**Výstup:** Nová či kanonizovaná instance ProfileStep.

**Postup a rozhodnutí:** Použije prázdný const konstruktor bez inicializační logiky.

**Vedlejší účinky:** Žádné čtení sítě, úložiště ani registrace brány.

**Chyby a meze:** Nevaliduje dostupnost repository nebo přihlášeného účtu.

**Volající a návaznosti:** Registr kroků a vlastní interní odkazy při registraci/odregistraci gate.

**Životní cyklus a platnost:** Popis může vznikat opakovaně; stejné id je důležité pro postup, ne identita této instance.

<a id="symbol-b1280cac290fdb8f"></a>

## ProfileStep.id

```dart
String get id
```

**Identita:** `SYMBOL-b1280cac290fdb8f`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 97–98. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vrací stabilní identifikátor profilového kroku.

**Vstupy a jednotky:** Žádné explicitní vstupy ani závislost na lokalizaci.

**Výstup:** String profile; není to URL ani číslo pořadí.

**Postup a rozhodnutí:** Vrátí pevný literál.

**Vedlejší účinky:** Žádné vedlejší účinky.

**Chyby a meze:** Změna ID by narušila uložený postup a přihlášenou gate; getter nic nemigruje.

**Volající a návaznosti:** WizardController, buildWizardV2Steps a tělo při registrujBranu/odregistrujBranu.

**Životní cyklus a platnost:** Neměnná hodnota po celou dobu používání kroku.

<a id="symbol-1f6533ef76b77781"></a>

## ProfileStep.optional

```dart
bool get optional
```

**Identita:** `SYMBOL-1f6533ef76b77781`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 100–102. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Zařadí profil do nepovinné části navigace.

**Vstupy a jednotky:** Žádné vstupy; je to metadata kroku.

**Výstup:** Boolean true.

**Postup a rozhodnutí:** Vrátí pevné true; shell podle první optional hranice nabízí Dokončit teď.

**Vedlejší účinky:** Žádný zápis, změna oprávnění nebo výpočet dávky.

**Chyby a meze:** Nepovinnost pole neznamená možnost projít právě otevřeným profilem bez lokálního rozhodnutí ICR.

**Volající a návaznosti:** WizardController.firstOptionalIndex/canFinishHere a shell spodní lišty.

**Životní cyklus a platnost:** Vyhodnocuje se při práci s registry; není odvozena od aktuálního stavu serveru.

<a id="symbol-49c158d772a6bb19"></a>

## ProfileStep.title

```dart
String title(BuildContext context)
```

**Identita:** `SYMBOL-49c158d772a6bb19`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 104–106. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Získá aktuální překlad nadpisu Váš profil.

**Vstupy a jednotky:** BuildContext s AppLocalizations.

**Výstup:** String wizardV2ProfileTitle z aktuálního locale.

**Postup a rozhodnutí:** Zavolá AppLocalizations.of(context)! a přečte getter.

**Vedlejší účinky:** Pouze čtení kontextu; bez uložení.

**Chyby a meze:** Nenulový překlad se předpokládá přes !; samostatná testová sestava bez lokalizací může selhat.

**Volající a návaznosti:** WizardStep rozhraní, navigační UI a reference registru.

**Životní cyklus a platnost:** Nadpis se vyhodnocuje v okamžiku volání; není uložený do serverového profilu.

<a id="symbol-207b9e0b5ee60681"></a>

## ProfileStep.build

```dart
Widget build(BuildContext context)
```

**Identita:** `SYMBOL-207b9e0b5ee60681`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 108–109. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vrátí stavové tělo formuláře profilu.

**Vstupy a jednotky:** BuildContext je předán rozhraním, tělo se konstruuje bez parametrů.

**Výstup:** Widget const _ProfileStepBody.

**Postup a rozhodnutí:** Vytvoří/předá stavový widget; vlastní načítání provede jeho initState.

**Vedlejší účinky:** Sestavení samotného popisu nevolá repository.

**Chyby a meze:** Nevkládá službu ani testový loader; tělo dohledává ProfileRepository přes getIt.

**Volající a návaznosti:** Shell PageView → ProfileStep.build → _ProfileStepBody.

**Životní cyklus a platnost:** Opakovaný build widgetu není automaticky nový State ani nové načtení profilu.

<a id="symbol-2693c5972f7c1013"></a>

## _ValueChoice

```dart
enum _ValueChoice
```

**Identita:** `SYMBOL-2693c5972f7c1013`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 112–125. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Odlišuje nerozhodnutou hodnotu od zadané hodnoty a vědomého odložení.

**Vstupy a jednotky:** Jedna hodnota undecided/fromDoctor/notNow pro každé z ISF a ICR.

**Výstup:** Tříhodnotový lokální enum, jeho name se ukládá do SharedPreferences.

**Postup a rozhodnutí:** Undecided vynechá klinický klíč; fromDoctor posílá jen kladné finite číslo; notNow může poslat explicitní null po známém profilu.

**Vedlejší účinky:** Samotný enum nic neukládá; vliv nastane až přes _pendingFields/_putValue.

**Chyby a meze:** NotNow není numerická nula. Prefs rozhodnutí sama nedokládá současný serverový profil ani účet.

**Volající a návaznosti:** Volby formuláře, _choiceFromName, _putValue, _needsClinicalWrite a ICR gate.

**Životní cyklus a platnost:** Výchozí undecided; serverový prefill a pozdní merge mohou volbu změnit.

<a id="symbol-b0aacdbf6159f825"></a>

## IcrBrana

```dart
enum IcrBrana
```

**Identita:** `SYMBOL-b0aacdbf6159f825`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 127–143. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Pojmenuje konkrétní důvod, proč profilová ICR gate nepustí dopředu.

**Vstupy a jednotky:** Pustit, vyberteMoznost, zadejteHodnotu nebo potvrdteRozumim.

**Výstup:** Enum verdict, nikoli serverový kód nebo zdravotní výsledek.

**Postup a rozhodnutí:** Vyhodnocuje jej čistá funkce; formulář převede důvod na lokalizovanou zprávu.

**Vedlejší účinky:** Enum neukládá potvrzení ani neprovádí síťový dotaz.

**Chyby a meze:** Pustit potvrzuje lokální rozhodnutí, nikoli úspěšný PUT, klinickou vhodnost nebo vypočitatelnou dávku.

**Volající a návaznosti:** vyhodnotIcrBranu a _duvodZablokovani.

**Životní cyklus a platnost:** Verdikt vzniká při dotazu shellu z právě živého textu a volby, ne z cache výsledku.

<a id="symbol-1db9e91acd965fb4"></a>

## vyhodnotIcrBranu

```dart
IcrBrana vyhodnotIcrBranu({ required String volba, required String hodnota, required bool potvrzeno, })
```

**Identita:** `SYMBOL-1db9e91acd965fb4`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 145–174. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Rozhodne, zda uživatel místně vyřešil ICR pro přechod dopředu.

**Vstupy a jednotky:** volba:String, hodnota:syrový String a potvrzeno:bool; ICR má význam g sacharidů na 1 U, hodnota se zde pouze parsuje.

**Výstup:** IcrBrana se čtyřmi variantami.

**Postup a rozhodnutí:** FromDoctor trim+čárka→tečka+double.tryParse; null/nefinite/≤0 odmítne. NotNow pustí jen s potvrzením. Vše jiné včetně neznámé volby chce vybrat možnost.

**Vedlejší účinky:** Čistá funkce bez sítě, preferences, náhradní hodnoty a zaokrouhlení uloženého čísla.

**Chyby a meze:** Nemá backend rozsah 0,1–50; kladná hodnota mimo tento rozsah může lokálně projít. Klinické posouzení neprovádí.

**Volající a návaznosti:** _ProfileStepBodyState._duvodZablokovani, shell gate nepřímo; izolované source-derived příklady.

**Životní cyklus a platnost:** Synchronní funkce čte aktuální argumenty; nezávisí na doběhu debounce nebo serveru.

<a id="symbol-3a9be4fade90105d"></a>

## _ProfileStepBody

```dart
class _ProfileStepBody extends StatefulWidget
```

**Identita:** `SYMBOL-3a9be4fade90105d`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 176–181. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Drží identitu stavového profilového formuláře v UI.

**Vstupy a jednotky:** Žádné vlastní konfigurační parametry.

**Výstup:** StatefulWidget vytvářející _ProfileStepBodyState.

**Postup a rozhodnutí:** Použije createState pro skutečné controllery, preference a repository vazbu.

**Vedlejší účinky:** Samotný widget nic nezapisuje.

**Chyby a meze:** Bez vlastního key a vloženého loaderu; závisí na běžném Flutter lifecycle.

**Volající a návaznosti:** ProfileStep.build.

**Životní cyklus a platnost:** Mutable hodnoty žijí ve State, nikoli v této konstantní deklaraci.

<a id="symbol-710d069b73711a7b"></a>

## _ProfileStepBody.new

```dart
const _ProfileStepBody()
```

**Identita:** `SYMBOL-710d069b73711a7b`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 177–177. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vytvoří konstantní obal stavového formuláře.

**Vstupy a jednotky:** Bez parametrů, bez serverového snímku.

**Výstup:** Instance _ProfileStepBody.

**Postup a rozhodnutí:** Prázdný const konstruktor.

**Vedlejší účinky:** Žádné samostatné vedlejší účinky.

**Chyby a meze:** Nevynucuje dostupnost lokalizací/repository; ty se používají později.

**Volající a návaznosti:** ProfileStep.build.

**Životní cyklus a platnost:** Opakovaná konstrukce nepředstavuje sama obnovu serverového profilu.

<a id="symbol-f942f53cc0783ddb"></a>

## _ProfileStepBody.createState

```dart
State<_ProfileStepBody> createState()
```

**Identita:** `SYMBOL-f942f53cc0783ddb`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 179–180. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Přidělí stav a controllery profilovému widgetu.

**Vstupy a jednotky:** Žádné explicitní argumenty; Flutter přiřadí widget a context.

**Výstup:** `State<_ProfileStepBody>` typu _ProfileStepBodyState.

**Postup a rozhodnutí:** Vrátí novou instanci stavu.

**Vedlejší účinky:** Vytvoří vlastnictví lokálních controllerů; vzdálené GET začne až initState.

**Chyby a meze:** Neobnovuje údaje ze serveru synchronně a neposkytuje vlastní chybový fallback.

**Volající a návaznosti:** Flutter lifecycle _ProfileStepBody.

**Životní cyklus a platnost:** Každý vytvořený State má své dirty/rev/inFlight; nejsou společným zámkem pro jiné instance.

<a id="symbol-b20434b342103431"></a>

## _SaveState

```dart
enum _SaveState
```

**Identita:** `SYMBOL-b20434b342103431`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 183–185. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Rozlišuje textový stav průběžného uložení profilu.

**Vstupy a jednotky:** idle/saving/saved/partial/failed.

**Výstup:** Lokální enum _SaveState pro save indicator.

**Postup a rozhodnutí:** Idle nic nezobrazí, saving čeká, saved značí úspěšný poslední odeslaný stav, partial vynechané clinical, failed chybu PUT.

**Vedlejší účinky:** Enum sám nevolá repository ani nevrací změny.

**Chyby a meze:** _touch sám stav nemění, proto starší Uloženo může zůstat do zahájení dalšího zápisu. Partial text jméno/váha neprokazuje, že byla obě pole skutečně v payloadu.

**Volající a návaznosti:** _persist a _saveIndicator.

**Životní cyklus a platnost:** Počáteční idle; stav je pouze v daném State a po jeho zrušení se nezobrazuje.

<a id="symbol-6e19bd86c9ef85e2"></a>

## _ProfileStepBodyState

```dart
class _ProfileStepBodyState extends State<_ProfileStepBody> with WidgetsBindingObserver
```

**Identita:** `SYMBOL-6e19bd86c9ef85e2`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 187–977. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vlastní editovatelný profil, lokální rozhodnutí ICR/ISF a průběžné ukládání.

**Vstupy a jednotky:** Šest textových controllerů, datum diagnózy, dvě volby a ack; implicitní getIt repository, SharedPreferences a lifecycle.

**Výstup:** UI formuláře, živá gate a dílčí PUT payload serverového profilu.

**Postup a rozhodnutí:** Načte preference a server, připojí gate, změny revizuje a debounce ukládá; při unknown profilu clinical vynechá nebo zkusí pozdní merge.

**Vedlejší účinky:** Síťový GET/PUT, lokální rozhodovací preference, timer, observer, gate a diagnostika.

**Chyby a meze:** Neexistuje společná transakce UI/prefs/serveru. Dispose přímý PUT není v single-flight _persist; první prefill může přepsat rozpracovaný text.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Předvyplněné ISF a ICR píše `_predvyplnCislo`: stejné zaokrouhlení na jedno místo, v cs a sk s čárkou. Pole čte čárku i tečku (`_platnaHodnota`), uložená hodnota se tedy nemění.

**Volající a návaznosti:** ProfileStep → _ProfileStepBody; shell/controller, ProfileRepository a validace serverového profile handleru.

**Životní cyklus a platnost:** State drží zdroje do dispose; nemá AccountScope generaci ani globální ochranu před jinou instancí či změnou účtu.

<a id="symbol-02734389dfac5447"></a>

## _ProfileStepBodyState.initState

```dart
void initState()
```

**Identita:** `SYMBOL-02734389dfac5447`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 247–252. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Připojí profilový stav k lifecycle a zahájí jeho načtení.

**Vstupy a jednotky:** Implicitní widget State a WidgetsBinding; bez explicitních parametrů.

**Výstup:** void; spuštěná Future _load bez čekání.

**Postup a rozhodnutí:** super.initState, addObserver(this), unawaited(_load).

**Vedlejší účinky:** Registrace observeru, následné preference a GET v _load.

**Chyby a meze:** Samotné initState neukáže spinner ani nezablokuje psaní do formuláře do doběhu načtení.

**Volající a návaznosti:** Flutter při vytvoření _ProfileStepBodyState.

**Životní cyklus a platnost:** Načítání běží souběžně s editací; rušení Future v dispose zde není implementované.

<a id="symbol-4975e3a2aa57dfce"></a>

## _ProfileStepBodyState.didChangeDependencies

```dart
void didChangeDependencies()
```

**Identita:** `SYMBOL-4975e3a2aa57dfce`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 254–273. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Zaregistruje živou ICR gate do dostupného controlleru průvodce.

**Vstupy a jednotky:** WizardScope z BuildContext a aktuální _wizard; callback _duvodZablokovani.

**Výstup:** void; controller registrace pro profile a uložené reference _wizard/_brana.

**Postup a rozhodnutí:** Při null nebo stejném controlleru končí. Jinak odhlásí starou gate, uloží novou callback identitu a registruje ji.

**Vedlejší účinky:** Mění jen navigační registr gate a lokální reference, bez notifyListeners nebo PUT.

**Chyby a meze:** Mimo wizard novou gate nepřipojí. Větev controller==null vrací dříve než odhlášení původní reference.

**Volající a návaznosti:** Flutter didChangeDependencies; WizardScope.maybeOf a WizardController.registrujBranu.

**Životní cyklus a platnost:** Registrace probíhá v dependency fázi, čte živou hodnotu až při následném dotazu; není to snapshot posledního uloženého profilu.

<a id="symbol-bfb90d47aef39ada"></a>

## _ProfileStepBodyState._odhlasBranu

```dart
void _odhlasBranu()
```

**Identita:** `SYMBOL-bfb90d47aef39ada`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 275–282. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Odhlásí právě vlastní profilovou gate a zahodí lokální navigační reference.

**Vstupy a jednotky:** _brana callback a případný _wizard.

**Výstup:** void; _brana a _wizard skončí null.

**Postup a rozhodnutí:** Je-li callback neprázdný, předá ho odregistrujBranu(profile,brana), potom obě reference vyčistí.

**Vedlejší účinky:** Změna controller registru; server/prefs se nemění.

**Chyby a meze:** Controller odstraňuje podle totožné callback identity; tím starý State nemaže gate nového State. Místní helper nemá vlastní catch.

**Volající a návaznosti:** didChangeDependencies před novým controllerem a dispose.

**Životní cyklus a platnost:** Synchronní ukončení vlastnictví; nemění rozhodnutí ani uložená čísla.

<a id="symbol-074a086018f096b5"></a>

## _ProfileStepBodyState._duvodZablokovani

```dart
String? _duvodZablokovani()
```

**Identita:** `SYMBOL-074a086018f096b5`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 284–306. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Převede živý výsledek ICR gate na srozumitelnou zprávu pro shell.

**Vstupy a jednotky:** _icrChoice, _icr.text a _icrAck; mounted a aktuální AppLocalizations.

**Výstup:** String?; null pustí, jinak lokalizovaný důvod volby, čísla nebo potvrzení.

**Postup a rozhodnutí:** Nemounted nebo chybějící lokalizace vrátí null; jinak switch nad vyhodnotIcrBranu.

**Vedlejší účinky:** Pouze čtení lokálního stavu; sama nic neukládá ani nezobrazuje snackbar.

**Chyby a meze:** Neověřuje backend přijetí, ISF, hmotnost, datum ani dokončení _persist. Chybějící předpoklady jsou fail-open.

**Volající a návaznosti:** Registrovaná controller gate; shell _branaPustiDal vytváří hlášku u Další/Dokončit teď.

**Životní cyklus a platnost:** Synchronous callback při akci člověka, nikoli při každém stisku klávesy nebo odpovědi serveru.

<a id="symbol-915ecffa8159ad00"></a>

## _ProfileStepBodyState.didChangeAppLifecycleState

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

**Identita:** `SYMBOL-915ecffa8159ad00`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 308–315. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Při vybraném odchodu aplikace zahájí poslední průběžný zápis profilu.

**Vstupy a jednotky:** AppLifecycleState; implicitní dirty/inFlight a textové controllery.

**Výstup:** void; paused nebo detached vyvolá unawaited(_persist).

**Postup a rozhodnutí:** Porovná stav s paused/detached; pro ostatní stavy nic neudělá.

**Vedlejší účinky:** Případný PUT a práce timeru ve _persist.

**Chyby a meze:** Odchod aplikace nedává záruku dokončení sítě. Inactive, hidden ani resumed tato metoda samy neukládají.

**Volající a návaznosti:** WidgetsBindingObserver registrovaný v initState.

**Životní cyklus a platnost:** Neblokuje lifecycle čekáním, nepřidává frontu po restartu a nepovažuje přerušený PUT za úspěšný.

<a id="symbol-7c8a2d38acf949e3"></a>

## _ProfileStepBodyState._touch

```dart
void _touch()
```

**Identita:** `SYMBOL-7c8a2d38acf949e3`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 317–323. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Označí editaci novou revizí a odloží pokus o uložení o 1,2 sekundy klidu.

**Vstupy a jednotky:** Implicitní dirty/rev/timer; volá se po změně textu, volby nebo data.

**Výstup:** void; dirty=true, rev zvýšeno a nový Timer.

**Postup a rozhodnutí:** Zruší předchozí timer a založí Timer(_debounceDelay, callback _persist).

**Vedlejší účinky:** Mění revizi a plánuje zápis; sám žádný PUT neprovede.

**Chyby a meze:** Nemění _saveState ani neprokazuje uložení lokálně; pouhé napsání textu nemusí přežít zánik procesu před úspěšným PUT.

**Volající a návaznosti:** onChanged jména/váhy/výšky/clinical, onChoice a _pickOnset.

**Životní cyklus a platnost:** Debounce je 1200 ms od posledního touch; novější rev se během úspěšného běžícího _persist dopošle.

<a id="symbol-0404c3427aba4318"></a>

## _ProfileStepBodyState._touch.@Timer:1

```dart
void Function()
```

**Identita:** `SYMBOL-0404c3427aba4318`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 322–322. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.edit.debounceElapsed`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Po klidu v editaci spustí pokus uložit aktuální revizi.

**Vstupy a jednotky:** Uzavírá tento State; nepřebírá nový text jako parametr.

**Výstup:** void; unawaited Future _persist.

**Postup a rozhodnutí:** Zavolá _persist bez čekání.

**Vedlejší účinky:** Případná síť a save state až v _persist.

**Chyby a meze:** Nemá vlastní catch nebo retry; úspěch timeru není potvrzením uložení.

**Volající a návaznosti:** Timer vytvořený v _touch po 1200ms klidu.

**Životní cyklus a platnost:** Timer se ruší dalším touch, persist a dispose; pokud už běží, Future není jeho zrušením zastavena.

<a id="symbol-c5f394d46ca5f0b2"></a>

## _ProfileStepBodyState._load

```dart
Future<void> _load()
```

**Identita:** `SYMBOL-c5f394d46ca5f0b2`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 325–364. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Načte místně zapamatovaná rozhodnutí a následně předvyplní serverový profil.

**Vstupy a jednotky:** SharedPreferences přes _loadRememberedChoices, ProfileRepository.getProfile, šest textových controllerů a jazyk aplikace.

**Výstup:** `Future<void>`; úspěšné GET označí _profileLoaded, případná data naplní formulář.

**Postup a rozhodnutí:** Nejprve await místních voleb; v try GET, mounted kontrola, set loaded=true; null končí. Jinak nastaví jména, čísla, parse data a ruční ISF/ICR jako fromDoctor; text ISF/ICR vytvoří _predvyplnCislo (jedno desetinné místo, v cs/sk čárka, v en tečka).

**Vedlejší účinky:** GET, změna controllerů/voleb a překreslení; při chybě log, žádný samostatný chybový dialog načtení.

**Chyby a meze:** První prefill nechrání rozpracovaný text/rev a může jej přepsat. Cast dat může selhat až po loaded=true. Neobnovuje hodnoty z lokálního WizardCubit. Čárka mění jen zápis: pole čte čárku i tečku, takže odeslaná hodnota i zaokrouhlení na jednu desetinu zůstávají stejné jako ve starším APK 1.41.0+55.

**Volající a návaznosti:** initState; _loadRememberedChoices, getIt\<ProfileRepository>, setState, _predvyplnCislo.

**Životní cyklus a platnost:** Unawaited při mountu; neblokuje editaci a nemá generation/cancel ani ochranu změny účtu. Starší APK 1.41.0+55 předvyplňuje vždy s tečkou. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-65942a8c386ebc44"></a>

## _ProfileStepBodyState._load.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-65942a8c386ebc44`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 336–336. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.prefill.known`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Označí úspěšně přečtený serverový profil jako známý.

**Vstupy a jednotky:** Bezparametrová closure, uzavřený State.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** _profileLoaded = true.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Flag neznamená dokončení všech následných castů nebo uložení.

**Volající a návaznosti:** _load po úspěšném GET a mounted; ještě před vyplněním dat.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-663f115a952e92a8"></a>

## _ProfileStepBodyState._load.@setState:2

```dart
void Function()
```

**Identita:** `SYMBOL-663f115a952e92a8`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 338–360. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.prefill.fields`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Naplní pole a ruční klinické volby ze serverového profilu.

**Vstupy a jednotky:** Uzavírá nenull data, controllery a context pro jazyk.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí jména, dostupná čísla, parsed datum; nenull ICR/ISF změní na fromDoctor a text přes _predvyplnCislo (jedno místo, čárka v cs/sk).

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Cast může selhat a první prefill nechrání rozpracovaný text/rev. Hodnota ani zaokrouhlení se proti staršímu APK 1.41.0+55 nemění, jen oddělovač.

**Volající a návaznosti:** _load při úspěšně získaných datech.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-98a960df4c879939"></a>

## _ProfileStepBodyState._loadRememberedChoices

```dart
Future<void> _loadRememberedChoices()
```

**Identita:** `SYMBOL-98a960df4c879939`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 366–383. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Obnoví místní volby ISF/ICR a dřívější ICR potvrzení.

**Vstupy a jednotky:** Tři konkrétní SharedPreferences klíče; String? pro volby a bool ack default false.

**Výstup:** `Future<void>`; při mounted nastaví dva enumy a ack, při chybě zachová dosavadní stav.

**Postup a rozhodnutí:** Získá prefs, přeloží jména přes _choiceFromName, přečte bool a jedním setState přiřadí stav.

**Vedlejší účinky:** Lokální čtení preferencí a překreslení; serverový profil nečte.

**Chyby a meze:** Neznámá jména → undecided, nedostupné prefs jen log. Klíče nejsou account-scoped ani důkazem rozhodnutí současného účtu.

**Volající a návaznosti:** _load před serverovým GET.

**Životní cyklus a platnost:** Načítání může doběhnout po místní interakci; kontroluje mounted, nikoli rev nebo uživatelskou editaci.

<a id="symbol-ef097490e9b7ac05"></a>

## _ProfileStepBodyState._loadRememberedChoices.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-ef097490e9b7ac05`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 373–377. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.choices.restored`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Obnoví obě rozhodnutí a ICR potvrzení z místních preferencí.

**Vstupy a jednotky:** Uzavírá přeložené isf/icr enumy a ack bool.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _isfChoice, _icrChoice a _icrAck.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Neprokazuje serverový stav ani vlastnictví tohoto rozhodnutí současným účtem.

**Volající a návaznosti:** _loadRememberedChoices po mounted kontrole.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-0654c86c09f724e9"></a>

## _ProfileStepBodyState._choiceFromName

```dart
static _ValueChoice _choiceFromName(String? name)
```

**Identita:** `SYMBOL-0654c86c09f724e9`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 385–390. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Přeloží uložené jméno enumu na známou volbu hodnoty.

**Vstupy a jednotky:** String? name z místní preference.

**Výstup:** _ValueChoice; neznámé i null skončí undecided.

**Postup a rozhodnutí:** Projde _ValueChoice.values a porovná přesné c.name==name; bez trim/case normalizace.

**Vedlejší účinky:** Čistá funkce, bez zápisu.

**Chyby a meze:** Neznámý text nepovažuje za fromDoctor ani notNow; nezkoumá současný serverový stav.

**Volající a návaznosti:** _loadRememberedChoices pro ISF i ICR.

**Životní cyklus a platnost:** Synchronní a bez cache; je kompatibilním fallbackem pro chybějící/starou hodnotu.

<a id="symbol-ab5abc8184b482a2"></a>

## _ProfileStepBodyState._rememberChoice

```dart
Future<void> _rememberChoice(String key, _ValueChoice choice)
```

**Identita:** `SYMBOL-ab5abc8184b482a2`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 392–399. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Zapamatuje místní rozhodnutí o způsobu zadání klinické hodnoty.

**Vstupy a jednotky:** key:String a choice:_ValueChoice; produkčně jeden ze dvou wizard_profile_*_choice klíčů.

**Výstup:** `Future<void>`; pokus o prefs.setString(key,choice.name).

**Postup a rozhodnutí:** Získá SharedPreferences a awaituje setString; catch výjimku jen zaloguje.

**Vedlejší účinky:** Místní zápis volby, bez uložení samotného čísla nebo změny serveru.

**Chyby a meze:** Návratový bool setString se nevyhodnocuje. Chyba nevrátí UI volbu zpět; výsledek není potvrzením trvalosti rozhodnutí.

**Volající a návaznosti:** Dva onChoice callbacky profilových sekcí, voláno unawaited.

**Životní cyklus a platnost:** Více zápisů nemá vlastní serializaci; údaje klíče nejsou navázány na account generation.

<a id="symbol-9662ac1049828d53"></a>

## _ProfileStepBodyState._setIcrAck

```dart
void _setIcrAck(bool value)
```

**Identita:** `SYMBOL-9662ac1049828d53`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 401–407. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Změní vědomé potvrzení ICR v živém formuláři a zkusí je zapamatovat.

**Vstupy a jednotky:** value:bool z checkboxu; _icrAck a lokální preference.

**Výstup:** void; gate hned používá novou hodnotu.

**Postup a rozhodnutí:** setState přiřadí _icrAck, poté unawaited(_rememberAck(value)).

**Vedlejší účinky:** Překreslení a asynchronní zápis bool do prefs.

**Chyby a meze:** Selhání prefs nepotvrzenou volbu zpět neodškrtne. Nemění _dirty ani _rev a samo nevolá serverový PUT.

**Volající a návaznosti:** ICR ack callback předaný do _valueSection.

**Životní cyklus a platnost:** Místní okamžitá účinnost; potvrzení je oddělené od debounce zápisu profilu a server je neukládá.

<a id="symbol-7146798967bbbbef"></a>

## _ProfileStepBodyState._setIcrAck.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-7146798967bbbbef`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 405–405. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.icr.ackChanged.state`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Okamžitě nastaví živé vědomé potvrzení ICR.

**Vstupy a jednotky:** Uzavírá value bool.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _icrAck=value.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Nemění dirty/rev ani server; best-effort preference zapisuje rodič až poté.

**Volající a návaznosti:** _setIcrAck v odezvě na checkbox.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-63f76283d8fe3467"></a>

## _ProfileStepBodyState._rememberAck

```dart
Future<void> _rememberAck(bool value)
```

**Identita:** `SYMBOL-63f76283d8fe3467`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 409–416. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Zapamatuje bool ICR potvrzení pro návrat k profilovému kroku.

**Vstupy a jednotky:** value:bool a klíč wizard_profile_icr_ack.

**Výstup:** `Future<void>`; pokus o prefs.setBool.

**Postup a rozhodnutí:** Získá preferences, awaituje zápis; výjimku jen loguje.

**Vedlejší účinky:** Místní zápis rozhodnutí; nevzniká serverový souhlas ani číslo ICR.

**Chyby a meze:** Bool výsledek setBool se ignoruje; chybu UI neukazuje, živé potvrzení zůstane.

**Volající a návaznosti:** _setIcrAck volá unawaited.

**Životní cyklus a platnost:** Nemá účetní namespace, frontu ani požadavek na úspěšný serverový profil.

<a id="symbol-a42dc299dce94ecc"></a>

## _ProfileStepBodyState._needsClinicalWrite

```dart
bool get _needsClinicalWrite
```

**Identita:** `SYMBOL-a42dc299dce94ecc`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 418–421. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Zjistí, zda alespoň jedna klinická volba žádá zápis nebo vyčištění hodnoty.

**Vstupy a jednotky:** Aktuální _icrChoice a _isfChoice.

**Výstup:** Boolean true, pokud kterákoli volba není undecided.

**Postup a rozhodnutí:** Logické OR dvou porovnání s undecided.

**Vedlejší účinky:** Bez vedlejších účinků.

**Chyby a meze:** FromDoctor může mít prázdný nebo neplatný text, přesto getter vrací true. Neprokazuje skutečně vložený klíč v payloadu.

**Volající a návaznosti:** _persist pro reload profilu a vyhodnocení partial.

**Životní cyklus a platnost:** Synchronní pohled na živé volby; ISF může požadovat zápis i bez ICR gate.

<a id="symbol-69fa7a26a4dea424"></a>

## _ProfileStepBodyState._reloadProfileForWrite

```dart
Future<void> _reloadProfileForWrite()
```

**Identita:** `SYMBOL-69fa7a26a4dea424`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 423–441. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Znovu načte serverový profil před zápisem klinických polí, pokud první načtení neuspělo.

**Vstupy a jednotky:** ProfileRepository.getProfile a živý formulář.

**Výstup:** `Future<void>`; při mounted a úspěšném GET nastaví known profile a slučuje ruční hodnoty.

**Postup a rozhodnutí:** V try provede GET, po await ověří mounted; v setState loaded=true a _mergeLateProfile(data); catch jen log.

**Vedlejší účinky:** Síťový dotaz a případné přepsání klinických voleb/controllerů; jméno, váha a výška se zde neslučují.

**Chyby a meze:** Při nemounted vrací bez loaded flag. Chyba sloučení může nastat po loaded=true. Volání nemá samostatnou časovou ani account generation bránu.

**Volající a návaznosti:** _persist, pouze při !_profileLoaded && _needsClinicalWrite.

**Životní cyklus a platnost:** Reload předchází zachycení rev a payloadu. ICR/ISF mohou po await získat serverové číslo a změnit viditelnou volbu.

<a id="symbol-17e0290e911e88c9"></a>

## _ProfileStepBodyState._reloadProfileForWrite.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-17e0290e911e88c9`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 434–437. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.prefill.lateMerge`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Označí pozdě načtený profil a sloučí jeho klinické hodnoty.

**Vstupy a jednotky:** Uzavírá nullable data a aktuální klinická pole/volby.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Nastaví loaded=true a zavolá _mergeLateProfile(data).

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Sloučení může přepnout notNow na fromDoctor; chyba může přijít po loaded flag.

**Volající a návaznosti:** _reloadProfileForWrite po GET a mounted.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-4f17bf5c2bc8b370"></a>

## _ProfileStepBodyState._mergeLateProfile

```dart
void _mergeLateProfile(Map<String, dynamic>? data)
```

**Identita:** `SYMBOL-4f17bf5c2bc8b370`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 443–470. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Sloučí pozdě nalezené serverové ruční hodnoty s dosud neznámým formulářem.

**Vstupy a jednotky:** `Map<String,dynamic>`? data, _isfChoice/_icrChoice, syrové texty a jazyk aplikace.

**Výstup:** void; může přepnout jednotlivou volbu na fromDoctor a text na jednu desetinu přes _predvyplnCislo.

**Postup a rozhodnutí:** Null končí. Pro každé serverové num převezme hodnotu, pokud lokálně není fromDoctor s kladně finite parsovatelným číslem.

**Vedlejší účinky:** Změna volby a controlleru; sama nezvyšuje rev, netouchuje a neukládá preference.

**Chyby a meze:** Nevaliduje rozsah nebo finite serverového num. Vědomé notNow může nahradit číslem serveru, které uživatel předtím neviděl; platné vlastní číslo má přednost. Text s čárkou čte _platnaHodnota stejně jako s tečkou.

**Volající a návaznosti:** _reloadProfileForWrite uvnitř setState.

**Životní cyklus a platnost:** Synchronní sloučení konkrétní odpovědi bez verze serveru a bez field-by-field historie editací. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-6996955c82ea1d91"></a>

## _ProfileStepBodyState._predvyplnCislo

```dart
String _predvyplnCislo(double v)
```

**Identita:** `SYMBOL-6996955c82ea1d91`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 472–478. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vytvoří text předvyplněného ISF nebo ICR podle jazyka aplikace.

**Vstupy a jednotky:** v:double ze serverového profilu; Localizations.maybeLocaleOf(context), bez lokalizace en.

**Výstup:** String s jedním desetinným místem; v en tečka, v ostatních jazycích čárka (mmolText).

**Postup a rozhodnutí:** mmolText(v, jazyk) = v.toStringAsFixed(1) a pro jiný jazyk než en náhrada tečky čárkou.

**Vedlejší účinky:** Žádné; jen text pole.

**Chyby a meze:** Zaokrouhlení na jednu desetinu je stejné jako dřív. Text pole se pak čte přes _platnaHodnota a vyhodnotIcrBranu, které čárku převádějí na tečku, takže uložená a odeslaná hodnota se nemění. Pomocník mmol_text.dart sám ve svém komentáři varuje před použitím pro text pole parsované přes double.parse; zdejší čtenáři double.parse bez náhrady čárky nepoužívají.

**Volající a návaznosti:** _load.@setState:2 a _mergeLateProfile.

**Životní cyklus a platnost:** Synchronní. Starší APK 1.41.0+55 používalo toStringAsFixed(1) s tečkou. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-6bb09bd9526fe4da"></a>

## _ProfileStepBodyState._platnaHodnota

```dart
static double? _platnaHodnota(String text)
```

**Identita:** `SYMBOL-6bb09bd9526fe4da`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 480–485. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vrátí kladnou konečnou hodnotu textu ISF/ICR bez náhradního čísla.

**Vstupy a jednotky:** String text; trim, čárka jako desetinný oddělovač.

**Výstup:** double?; číslo >0 a finite, jinak null.

**Postup a rozhodnutí:** double.tryParse(text.trim().replaceAll(čárka,tečka)); odmítne null, nefinite a ≤0.

**Vedlejší účinky:** Čistý převod bez zaokrouhlení a bez zápisu.

**Chyby a meze:** Netestuje serverové meze ICR0,1–50/ISF0,5–10 ani správnost léčebného nastavení.

**Volající a návaznosti:** _mergeLateProfile a _putValue; stejné základní parse podmínky používá samostatná ICR gate.

**Životní cyklus a platnost:** Synchronní, beze změny již uložených dat; kladný výsledek není backend ACK.

<a id="symbol-755bad2349824954"></a>

## _ProfileStepBodyState._persist

```dart
Future<void> _persist()
```

**Identita:** `SYMBOL-755bad2349824954`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 487–529. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Koordinuje debounce uložení poslední revize profilového formuláře.

**Vstupy a jednotky:** dirty/rev/inFlight, controllery a volby; případně opakované GET a ProfileRepository PUT.

**Výstup:** `Future<void>`; úspěch poslední revize → saved a dirty=false, výpadek → failed nebo partial s dirty=true.

**Postup a rozhodnutí:** Zruší timer, při inFlight nebo čistém stavu končí. Pod zámkem reloadne neznámý clinical profil, zachytí rev/payload, PUT; novější rev po úspěchu zopakuje. Při vynechaném clinical skončí partial, jinak saved. Finally zruší inFlight.

**Vedlejší účinky:** GET/PUT, save state, lokální revizní smyčka a logy. Nevytváří trvalou offline frontu.

**Chyby a meze:** Chyba PUT zastaví smyčku a zachová dirty. Synchronous chyba payloadu nebo chybný tvar dat nemá stejné vnitřní error UI. Dispose přímý PUT tento latch obchází.

**Volající a návaznosti:** Debounce Timer, paused/detached a obě Zkusit znovu; _reloadProfileForWrite/_pendingFields.

**Životní cyklus a platnost:** Jeden request současně platí pro tuto metodu daného State. Po změně rev se dopošle nejnovější stav; po selhání není garantované automatické okamžité opakování.

<a id="symbol-b4db5676ead03aef"></a>

## _ProfileStepBodyState._persist.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-b4db5676ead03aef`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 503–503. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.save.started`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Ukáže, že začal zápis sestaveného profilového payloadu.

**Vstupy a jednotky:** Uzavírá _saveState a State.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _SaveState.saving.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Neprokazuje, že server payload přijal; nejde o nový request vytvořený setterem.

**Volající a návaznosti:** _persist před awaited PUT, jen při mounted.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-a087dd40a6332f85"></a>

## _ProfileStepBodyState._persist.@setState:2

```dart
void Function()
```

**Identita:** `SYMBOL-a087dd40a6332f85`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 510–510. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.save.failed`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Ukáže chybu průběžného PUT bez smazání dirty informace.

**Vstupy a jednotky:** Uzavírá State; původní výjimku neloguje tato closure.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _SaveState.failed.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Dirty zůstává mimo closure; sama chybu neopravuje ani nevrací serverové změny.

**Volající a návaznosti:** _persist catch po logu a mounted kontrole.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-2d576f1f8c3d8a29"></a>

## _ProfileStepBodyState._persist.@setState:3

```dart
void Function()
```

**Identita:** `SYMBOL-2d576f1f8c3d8a29`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 519–519. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.save.partial`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Ukáže, že nebyla odeslána klinická pole kvůli neznámému profilu.

**Vstupy a jednotky:** Uzavírá State; clinicalSkipped vyhodnotil rodič.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _SaveState.partial.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Text v UI nedokládá přítomnost jména/váhy v konkrétním payloadu; dirty zůstává.

**Volající a návaznosti:** _persist po úspěšném PUT poslední revize a clinicalSkipped.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-cdbaaf898f220e1e"></a>

## _ProfileStepBodyState._persist.@setState:4

```dart
void Function()
```

**Identita:** `SYMBOL-cdbaaf898f220e1e`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 523–523. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.save.saved`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zobrazí potvrzení poslední úspěšně odeslané revize.

**Vstupy a jednotky:** Uzavírá State; rodič již vyhodnotil shodnou rev a nevynechané clinical.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _SaveState.saved.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Není to GET ověření ani potvrzení osobních hodnot na jiném zařízení; další touch tento stav ihned nemění.

**Volající a návaznosti:** _persist po dirty=false a mounted kontrole.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-80c0b5d0985bdcb0"></a>

## _ProfileStepBodyState.dispose

```dart
void dispose()
```

**Identita:** `SYMBOL-80c0b5d0985bdcb0`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 531–555. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Odpojí profilovou gate/observer a zkusí poslední přímý zápis při zániku formuláře.

**Vstupy a jednotky:** Dirty stav, registrovaný ProfileRepository a stále dostupné controllery.

**Výstup:** void; případný updateProfile Future se neawaituje, controllery se disposeují.

**Postup a rozhodnutí:** Zruší timer, odhlásí gate a observer. Při dirty+repo odešle _pendingFields s then/no-op a onError log; pak dispose všech šesti controllerů a super.dispose.

**Vedlejší účinky:** Přímý PUT, zrušení lokálních zdrojů a diagnostika.

**Chyby a meze:** Zápis obchází _persist inFlight/reload/save indicator; může závodit s běžícím PUT a jeho chyba už není uživatelsky zobrazitelná. Ukončení procesu dokončení negarantuje.

**Volající a návaznosti:** Flutter dispose při zániku State; nejde o jediný ani vždy přesný okamžik navigačního Další v PageView.

**Životní cyklus a platnost:** Síť může pokračovat po zmizení UI; žádný cancel nebo account generation není přidán. Samotné Zpět není rollback.

<a id="symbol-5451edada71bdfb9"></a>

## _ProfileStepBodyState.dispose.@then:1

```dart
void Function(Map<String, dynamic>)
```

**Identita:** `SYMBOL-5451edada71bdfb9`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 542–542. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.dispose.finalSaveSucceeded`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Uzavře úspěšný přímý závěrečný PUT bez další akce.

**Vstupy a jednotky:** Parametr _ je ignorovaná serverová mapa.

**Výstup:** void; žádná změna stavu.

**Postup a rozhodnutí:** Prázdné tělo callbacku.

**Vedlejší účinky:** Žádné nové UI, log ani zápis.

**Chyby a meze:** Nezobrazuje úspěch a nesrovnává serverový výsledek s novější revizí.

**Volající a návaznosti:** then úspěšná větev updateProfile v dispose.

**Životní cyklus a platnost:** Běží po síťovém dokončení i po zániku formuláře; záměrný no-op se nepočítá jako potvrzený průchod UI.

<a id="symbol-df15597c57e94b2c"></a>

## _ProfileStepBodyState.dispose.@onError:1

```dart
void Function(Object)
```

**Identita:** `SYMBOL-df15597c57e94b2c`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 543–544. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.dispose.finalSaveFailed`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zaloguje neúspěšný přímý zápis po zániku formuláře.

**Vstupy a jednotky:** e:Object, původní chyba updateProfile.

**Výstup:** void; pouze diagnostická zpráva.

**Postup a rozhodnutí:** Zavolá debugPrint se závěrečné uložení selhalo a výjimkou.

**Vedlejší účinky:** Logování, bez snackbar a bez nového pokusu.

**Chyby a meze:** Neobnoví formulář, nevrací změny serveru a nemá uloženou offline frontu.

**Volající a návaznosti:** then onError při přímém updateProfile v dispose.

**Životní cyklus a platnost:** Asynchronní odpověď už není spojena s viditelným save indicator.

<a id="symbol-a9b17d9c9a4e1cf1"></a>

## _ProfileStepBodyState._pendingFields

```dart
Map<String, dynamic> _pendingFields()
```

**Identita:** `SYMBOL-a9b17d9c9a4e1cf1`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 557–581. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Sestaví dílčí serverový payload z právě dostupných profilových polí.

**Vstupy a jednotky:** Jména, váha/výška text, datum, _profileLoaded a obě klinické volby.

**Výstup:** `Map<String,dynamic>`; jen vybrané klíče, explicitní null výhradně pro klinické notNow při známém profilu.

**Postup a rozhodnutí:** Neprázdná trim jména přidá; váhu/výšku parsuje po náhradě čárky, nenull čísla přidá; datum vloží jako ISO date. Při loaded zavolá _putValue pro ISF/ICR.

**Vedlejší účinky:** Pouze sestavení mapy; sama nekomunikuje a nemaže server.

**Chyby a meze:** Prázdné jméno ani vymazaná váha se nepošlou, takže tím nevyčistí server. Váha/výška nemají finite/positive/range kontrolu; všechny vybrané klíče PUT může server odmítnout kvůli jedinému chybnému poli.

**Volající a návaznosti:** _persist i přímý dispose PUT.

**Životní cyklus a platnost:** Čte aktuální controllery v okamžiku volání; neizoluje jednotlivá dirty pole a může znovu poslat zaokrouhlené prefill ICR/ISF při jiné editaci.

<a id="symbol-0c8036baf1db8c4a"></a>

## _ProfileStepBodyState._putValue

```dart
static void _putValue( Map<String, dynamic> fields, String key, _ValueChoice choice, TextEditingController controller, )
```

**Identita:** `SYMBOL-0c8036baf1db8c4a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 583–603. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Přidá jednu klinickou hodnotu do mapy podle vědomé lokální volby.

**Vstupy a jednotky:** Mutable fields mapa, klíč isf_manual/icr, choice enum a TextEditingController.

**Výstup:** void; vloží kladné finite číslo, explicitní null, nebo mapu pro daný klíč nezmění.

**Postup a rozhodnutí:** Undecided se vynechá; notNow nastaví null; fromDoctor parsuje _platnaHodnota a jen při výsledku vloží číslo.

**Vedlejší účinky:** Mění předanou mapu; nevytváří síťový zápis ani prefs.

**Chyby a meze:** Neplatné fromDoctor neposílá null, tím se chrání dřívější hodnota. NotNow null je skutečné vyčištění; helper sám nekontroluje _profileLoaded ani ack.

**Volající a návaznosti:** _pendingFields teprve po svém loaded guardu.

**Životní cyklus a platnost:** Synchronní; nečeká na debounce nebo ICR gate a nepřidává backend rozsahy.

<a id="symbol-a2f7af1c5ad49777"></a>

## _ProfileStepBodyState._pickOnset

```dart
Future<void> _pickOnset()
```

**Identita:** `SYMBOL-a2f7af1c5ad49777`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 605–617. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Nabídne výběr data diagnózy a naplánuje jeho uložení.

**Vstupy a jednotky:** Aktuální datum zařízení a případný _onsetDate.

**Výstup:** `Future<void>`; zvolený nenull datum uloží lokálně a označí dirty.

**Postup a rozhodnutí:** showDatePicker s initialDate uložené nebo nyní, firstDate1950 a lastDate nyní; nenull picked nastaví přes setState a _touch.

**Vedlejší účinky:** Otevře dialog Flutteru pro výběr data a naplánuje PUT.

**Chyby a meze:** Po await nemá mounted kontrolu; zrušení dialogu nic nemění. UI dovoluje dnešek, backend vyžaduje striktní minulost; mimo-meze uložené initialDate nemusí být pro picker platné.

**Volající a návaznosti:** OnPressed tlačítka Datum diagnózy DM1.

**Životní cyklus a platnost:** Časová mez je snímek DateTime.now při otevření; neexistuje samostatné tlačítko smazání data.

<a id="ui-e5d438d7bef738b9"></a>
**Otevření dialogu `UI-e5d438d7bef738b9`** (`showDatePicker`, `profile_step.dart:607`, vlastník `_ProfileStepBodyState._pickOnset`): Kalendář data diagnózy v kroku Profil průvodce (`showDatePicker`) od roku 1950 do dneška, výchozí je dosavadní datum, jinak dnešek. Vybraný den nastaví `_onsetDate` a označí krok jako změněný (`_touch`); zrušení nic nemění.

<a id="symbol-19662881a9560ea4"></a>

## _ProfileStepBodyState._pickOnset.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-19662881a9560ea4`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 614–614. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.onset.selected.state`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Přiřadí datum z potvrzeného pickeru živému formuláři.

**Vstupy a jednotky:** Uzavírá nenull picked DateTime.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _onsetDate=picked.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Rodič zde po await nekontroluje mounted; serverové striktní minulé datum není ověřené.

**Volající a návaznosti:** _pickOnset po awaited dialogu.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-3a7cbd7547e2e8fd"></a>

## _ProfileStepBodyState.build

```dart
Widget build(BuildContext context)
```

**Identita:** `SYMBOL-3a7cbd7547e2e8fd`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 619–746. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vykreslí celý profilový formulář včetně ICR rozhodnutí, ISF a stavu ukládání.

**Vstupy a jednotky:** Aktuální lokalizace/theme, controllery, datum, dvě volby, ack a save state.

**Výstup:** Column s jménem/příjmením, kg/cm, date pickerem, ICR první, ISF druhé a save indicator.

**Postup a rozhodnutí:** Sestaví pole s onChanged→touch; obě valueSection dostanou zvláštní choice callbacky. Jen ICR má ackLabel/value/onAck.

**Vedlejší účinky:** Build sám nepersistuje; události UI a lifecycle spouštějí asynchronní práci.

**Chyby a meze:** Pole nemají vlastní Form validator, rozsah jmen/váhy/výšky ani potvrzovací Uložit. Text vše nepovinné nepopisuje celou dopřednou ICR gate.

**Volající a návaznosti:** Flutter build profilového stavu; _valueSection/_saveIndicator/_pickOnset.

**Životní cyklus a platnost:** UI odráží místní stav, může se změnit po prefill/reload. ISF jednotka je stále mmol/L/U i při volbě mg/dL v jiném kroku.

<a id="symbol-20414a8bc9b0121b"></a>

## _ProfileStepBodyState.build.@onChanged:1

```dart
void Function(String)
```

**Identita:** `SYMBOL-20414a8bc9b0121b`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 644–644. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.first_name.textChanged`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Označí editaci jména jako novou revizi.

**Vstupy a jednotky:** String nový text je v parametru _ ignorován; controller již obsahuje živou hodnotu.

**Výstup:** void; delegace _touch.

**Postup a rozhodnutí:** Zavolá _touch bez další validace.

**Vedlejší účinky:** Dirty/rev a debounce timer přes rodičovský helper.

**Chyby a meze:** Změna není okamžitý serverový zápis; konkrétní parse a backend limity se vyhodnotí později.

**Volající a návaznosti:** TextField onChanged pro first_name.

**Životní cyklus a platnost:** Každá uživatelská editace obnovuje 1200ms debounce; programové prefill controller.text tuto callback cestu samo nepředstavuje.

<a id="symbol-de2f81ab2180ba6d"></a>

## _ProfileStepBodyState.build.@onChanged:2

```dart
void Function(String)
```

**Identita:** `SYMBOL-de2f81ab2180ba6d`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 654–654. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.last_name.textChanged`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Označí editaci příjmení jako novou revizi.

**Vstupy a jednotky:** String nový text je v parametru _ ignorován; controller již obsahuje živou hodnotu.

**Výstup:** void; delegace _touch.

**Postup a rozhodnutí:** Zavolá _touch bez další validace.

**Vedlejší účinky:** Dirty/rev a debounce timer přes rodičovský helper.

**Chyby a meze:** Změna není okamžitý serverový zápis; konkrétní parse a backend limity se vyhodnotí později.

**Volající a návaznosti:** TextField onChanged pro last_name.

**Životní cyklus a platnost:** Každá uživatelská editace obnovuje 1200ms debounce; programové prefill controller.text tuto callback cestu samo nepředstavuje.

<a id="symbol-04e13bebbe6b05f0"></a>

## _ProfileStepBodyState.build.@onChanged:3

```dart
void Function(String)
```

**Identita:** `SYMBOL-04e13bebbe6b05f0`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 666–666. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.weight_kg.textChanged`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Označí editaci hmotnosti v kg jako novou revizi.

**Vstupy a jednotky:** String nový text je v parametru _ ignorován; controller již obsahuje živou hodnotu.

**Výstup:** void; delegace _touch.

**Postup a rozhodnutí:** Zavolá _touch bez další validace.

**Vedlejší účinky:** Dirty/rev a debounce timer přes rodičovský helper.

**Chyby a meze:** Změna není okamžitý serverový zápis; konkrétní parse a backend limity se vyhodnotí později.

**Volající a návaznosti:** TextField onChanged pro weight_kg.

**Životní cyklus a platnost:** Každá uživatelská editace obnovuje 1200ms debounce; programové prefill controller.text tuto callback cestu samo nepředstavuje.

<a id="symbol-e2266eb11c1831e9"></a>

## _ProfileStepBodyState.build.@onChanged:4

```dart
void Function(String)
```

**Identita:** `SYMBOL-e2266eb11c1831e9`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 676–676. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.height_cm.textChanged`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Označí editaci výšky v cm jako novou revizi.

**Vstupy a jednotky:** String nový text je v parametru _ ignorován; controller již obsahuje živou hodnotu.

**Výstup:** void; delegace _touch.

**Postup a rozhodnutí:** Zavolá _touch bez další validace.

**Vedlejší účinky:** Dirty/rev a debounce timer přes rodičovský helper.

**Chyby a meze:** Změna není okamžitý serverový zápis; konkrétní parse a backend limity se vyhodnotí později.

**Volající a návaznosti:** TextField onChanged pro height_cm.

**Životní cyklus a platnost:** Každá uživatelská editace obnovuje 1200ms debounce; programové prefill controller.text tuto callback cestu samo nepředstavuje.

<a id="symbol-698b32b7b1b2fd7a"></a>

## _ProfileStepBodyState.build.@onChoice:1

```dart
void Function(_ValueChoice)
```

**Identita:** `SYMBOL-698b32b7b1b2fd7a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 699–703. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.icr.choiceChanged`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Změní volbu ICR, zapamatuje ji a naplánuje profilový zápis.

**Vstupy a jednotky:** c:_ValueChoice a příslušný preference klíč wizard_profile_icr_choice.

**Výstup:** void; nevrací potvrzení preference ani PUT.

**Postup a rozhodnutí:** SetState přiřadí volbu, unawaited _rememberChoice, pak _touch.

**Vedlejší účinky:** Místní volba, preference zápis a debounce PUT přes oddělené cesty.

**Chyby a meze:** Číslo může být dosud neplatné nebo prázdné; selhání preference nevrací UI zpět a zápis null nastává jen podle _pendingFields.

**Volající a návaznosti:** onChoice jedné _valueSection v profilovém build.

**Životní cyklus a platnost:** Preference a server nejsou jedna transakce; rev roste až touch, ack se při přepnutí automaticky nečistí.

<a id="symbol-eb48b0fa0335c6ff"></a>

## _ProfileStepBodyState.build.@onChoice:1.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-eb48b0fa0335c6ff`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 700–700. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.icr.choiceChanged.state`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Změní místní volbu ICR před uložením rozhodnutí.

**Vstupy a jednotky:** Uzavírá c:_ValueChoice.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _icrChoice=c.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Nečistí ack, nevymaže samo text a neprokazuje serverové uložení.

**Volající a návaznosti:** ICR onChoice callback v build.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-aa268d67def04e30"></a>

## _ProfileStepBodyState.build.@onChoice:2

```dart
void Function(_ValueChoice)
```

**Identita:** `SYMBOL-aa268d67def04e30`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 723–727. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.isf.choiceChanged`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Změní volbu ISF, zapamatuje ji a naplánuje profilový zápis.

**Vstupy a jednotky:** c:_ValueChoice a příslušný preference klíč wizard_profile_isf_choice.

**Výstup:** void; nevrací potvrzení preference ani PUT.

**Postup a rozhodnutí:** SetState přiřadí volbu, unawaited _rememberChoice, pak _touch.

**Vedlejší účinky:** Místní volba, preference zápis a debounce PUT přes oddělené cesty.

**Chyby a meze:** Číslo může být dosud neplatné nebo prázdné; selhání preference nevrací UI zpět a zápis null nastává jen podle _pendingFields.

**Volající a návaznosti:** onChoice jedné _valueSection v profilovém build.

**Životní cyklus a platnost:** Preference a server nejsou jedna transakce; rev roste až touch, ack se při přepnutí automaticky nečistí.

<a id="symbol-76674a005daca97f"></a>

## _ProfileStepBodyState.build.@onChoice:2.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-76674a005daca97f`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 724–724. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.isf.choiceChanged.state`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Změní místní volbu ISF před uložením rozhodnutí.

**Vstupy a jednotky:** Uzavírá c:_ValueChoice.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _isfChoice=c.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Nečistí text a nevytváří ICR gate ani potvrzení léčebné vhodnosti.

**Volající a návaznosti:** ISF onChoice callback v build.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-7a2c767b0df10c08"></a>

## _ProfileStepBodyState._valueSection

```dart
Widget _valueSection({ required BuildContext context, required String keyPrefix, required String sectionTitle, required _ValueChoice choice, required ValueChanged<_ValueChoice> onChoice, required String haveLabel, required String notNowLabel, required String fieldLabel, required TextEditingController controller, required String choosePrompt, required String noValueNote, required String helpTitle, required String helpBody, String? ackLabel, bool ackValue = false, ValueChanged<bool>? onAck, })
```

**Identita:** `SYMBOL-7a2c767b0df10c08`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 748–857. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Vykreslí jednu sekci ICR nebo ISF s volbou, číslem, následkem a nápovědou.

**Vstupy a jednotky:** Named parametry: context/keyPrefix/title, choice, onChoice, labely, controller, choosePrompt/noValueNote/helpTitle/helpBody; nepovinné ackLabel?, ackValue=false, onAck?.

**Výstup:** Widget Column; fromDoctor zobrazí číselné pole, undecided neutrální pobídku a notNow následkový text.

**Postup a rozhodnutí:** Vždy zobrazí dvě choice tile a LearnMore; podmíněně pole/pobídku/následek. Checkbox jen při notNow a nenulových ackLabel a onAck.

**Vedlejší účinky:** Samotný render bez zápisu; přepnutí deleguje onChoice a editace volá _touch.

**Chyby a meze:** Ack null z checkboxu se převede na false. Nevaliduje kladnost/serverové meze přímo v poli a nenabízí automaticky dosazené číslo.

**Volající a návaznosti:** Profile build dvakrát: ICR s ack, ISF bez ack.

**Životní cyklus a platnost:** Text/callbacky jsou z aktuálního buildu; sekce nevlastní controller ani životní cyklus repository.

<a id="symbol-57eb3468314f85dd"></a>

## _ProfileStepBodyState._valueSection.@onTap:1

```dart
void Function()
```

**Identita:** `SYMBOL-57eb3468314f85dd`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 792–792. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.clinical.haveSelected`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Předá sekci vědomou volbu mám hodnotu od lékaře.

**Vstupy a jednotky:** Uzavírá generický onChoice callback pro ICR nebo ISF.

**Výstup:** void; předá _ValueChoice.fromDoctor.

**Postup a rozhodnutí:** Zavolá onChoice(fromDoctor).

**Vedlejší účinky:** Delegovaná lokální volba/prefs/debounce; žádné automatické číslo.

**Chyby a meze:** Nekontroluje vyplnění pole ani serverový rozsah; gate je samostatná a jen pro ICR.

**Volající a návaznosti:** První _choiceTile v _valueSection.

**Životní cyklus a platnost:** Stejné tělo je instancováno pro obě klinické sekce podle předaného callbacku.

<a id="symbol-0f3609b7c9129712"></a>

## _ProfileStepBodyState._valueSection.@onChanged:1

```dart
void Function(String)
```

**Identita:** `SYMBOL-0f3609b7c9129712`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 806–806. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.clinical.valueTextChanged`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Naplánuje zápis právě editovaného klinického textu.

**Vstupy a jednotky:** String nový text ignoruje; používá controller příslušné sekce.

**Výstup:** void; delegace _touch.

**Postup a rozhodnutí:** Zavolá _touch bez přímého parse.

**Vedlejší účinky:** Revize a debounce, nikoli okamžité smazání neplatné hodnoty.

**Chyby a meze:** Prázdné fromDoctor pole se později vynechá; ICR gate může blokovat přechod, ISF vlastní gate nemá.

**Volající a návaznosti:** TextField zobrazený jen při fromDoctor v _valueSection.

**Životní cyklus a platnost:** Stejná closure pro ICR i ISF; skutečné pole určuje rodičovská sekce.

<a id="symbol-563fa0dcb42bf644"></a>

## _ProfileStepBodyState._valueSection.@onTap:2

```dart
void Function()
```

**Identita:** `SYMBOL-563fa0dcb42bf644`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 814–814. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.clinical.notNowSelected`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Předá sekci vědomou volbu teď hodnotu nemám.

**Vstupy a jednotky:** Uzavírá onChoice pro ICR nebo ISF.

**Výstup:** void; předá _ValueChoice.notNow.

**Postup a rozhodnutí:** Zavolá onChoice(notNow).

**Vedlejší účinky:** Deleguje místní volbu a možnost následného explicitního null v payloadu.

**Chyby a meze:** Neodesílá null samo a neuděluje ICR acknowledgement; to je samostatný checkbox.

**Volající a návaznosti:** Druhá _choiceTile v _valueSection.

**Životní cyklus a platnost:** Při známém profilu může následné ukládání smazat ruční hodnotu na serveru; pozdní merge neznámého profilu může volbu přehodnotit.

<a id="symbol-ef55786ae21fe9df"></a>

## _ProfileStepBodyState._valueSection.@onChanged:2

```dart
void Function(bool?)
```

**Identita:** `SYMBOL-ef55786ae21fe9df`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 846–846. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.icr.ackCheckboxChanged`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Předá dvoustavové potvrzení ICR z checkboxu rodiči.

**Vstupy a jednotky:** v:bool? a nenull onAck zachycený pod podmínkou zobrazení.

**Výstup:** void; null vstup se předá jako false.

**Postup a rozhodnutí:** Zavolá onAck(v ?? false).

**Vedlejší účinky:** Přes _setIcrAck mění živou gate a best-effort preference.

**Chyby a meze:** Checkbox není právní souhlas k diagnostice, není uložený na server a nevaliduje číslo.

**Volající a návaznosti:** CheckboxListTile jen při notNow s ackLabel a onAck; produkčně pouze ICR.

**Životní cyklus a platnost:** Zrušení/odškrtnutí vede false; při návratu může být hodnota načtena z preference.

<a id="symbol-8022ad06ce01802e"></a>

## _ProfileStepBodyState._choiceTile

```dart
Widget _choiceTile({ required BuildContext context, required Key tileKey, required String label, required bool selected, required VoidCallback onTap, })
```

**Identita:** `SYMBOL-8022ad06ce01802e`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 859–879. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Zobrazí jednu volbu klinické sekce jako klepnutelný řádek s radio ikonou.

**Vstupy a jednotky:** context, tileKey, label, selected bool a onTap VoidCallback.

**Výstup:** ListTile s ikonou vybráno/nevybráno, barvou a textem.

**Postup a rozhodnutí:** Předá onTap beze změny, podle selected zvolí ikonku a theme barvu.

**Vedlejší účinky:** Žádné vlastní ukládání nebo mutace.

**Chyby a meze:** Selected pouze vykreslí; nezaručuje parsované číslo, ack ani backend přijetí.

**Volající a návaznosti:** _valueSection pro fromDoctor a notNow.

**Životní cyklus a platnost:** Bez vlastního stavu; případnou změnu rozhodnutí vlastní rodič.

<a id="symbol-70f75c514da29931"></a>

## _ProfileStepBodyState._noteBox

```dart
Widget _noteBox({ required BuildContext context, required Key noteKey, required IconData icon, required Color color, required String text, })
```

**Identita:** `SYMBOL-70f75c514da29931`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 881–908. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Sestaví textové vysvětlení stavu bez předstírání další volby.

**Vstupy a jednotky:** context, noteKey, icon, color a text.

**Výstup:** Container s ikonou a zalamovaným textem v řádku.

**Postup a rozhodnutí:** Použije theme surface, padding a Expanded Text; nepřidává interaktivní akci.

**Vedlejší účinky:** Žádný zápis ani externí dotaz.

**Chyby a meze:** Barva není klinické hodnocení; význam obsahuje i konkrétní text a ikona.

**Volající a návaznosti:** _valueSection pro undecided pobídku a notNow následky.

**Životní cyklus a platnost:** Čistý render z parametrů; nevlastní hodnotu ICR/ISF.

<a id="symbol-1f2073a685abe7b5"></a>

## _ProfileStepBodyState._saveIndicator

```dart
Widget _saveIndicator(BuildContext context, AppLocalizations l10n)
```

**Identita:** `SYMBOL-1f2073a685abe7b5`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 910–976. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Účel:** Zobrazí aktuální lokální stav ukládání a případné tlačítko opakování.

**Vstupy a jednotky:** context, AppLocalizations a _saveState.

**Výstup:** Idle shrink, saving spinner/text, saved check, partial warning/retry nebo failed error/retry.

**Postup a rozhodnutí:** Switch zvolí pět větví; partial i failed volají stejný _persist přes unawaited onPressed.

**Vedlejší účinky:** Render sám nezapisuje; retry může zahájit GET/PUT.

**Chyby a meze:** Uloženo je lokální stav po potvrzené revizi, nikoli nové GET ověření; při dalším touch se okamžitě nenuluje. Partial text může říkat jméno/váha i při jejich absenci v payloadu.

**Volající a návaznosti:** Profile build a člověk při Zkusit znovu.

**Životní cyklus a platnost:** Indikátor existuje jen dokud je State mounted; přímý dispose zápis už přes něj výsledek nehlásí.

<a id="symbol-ea26e4f321f0235d"></a>

## _ProfileStepBodyState._saveIndicator.@onPressed:1

```dart
void Function()
```

**Identita:** `SYMBOL-ea26e4f321f0235d`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 953–953. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.save.partialRetry`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zkusí znovu uložit profil ze stavu partial.

**Vstupy a jednotky:** Bez parametrů, živý State a jeho dirty/inFlight.

**Výstup:** void; spustí unawaited _persist.

**Postup a rozhodnutí:** Zavolá _persist; případný neznámý clinical profil si tento helper nejprve zkusí načíst.

**Vedlejší účinky:** Případný GET/PUT a save indicator; žádná nová dávka nebo alarm.

**Chyby a meze:** Callback nemá vlastní catch; inFlight může znamenat okamžitý návrat a bez dirty se nic neposílá.

**Volající a návaznosti:** TextButton Zkusit znovu příslušné větve _saveIndicator.

**Životní cyklus a platnost:** Nemá vlastní latch; sdílí _persist ochranu stejného State.

<a id="symbol-d45d4e9a56c1204d"></a>

## _ProfileStepBodyState._saveIndicator.@onPressed:2

```dart
void Function()
```

**Identita:** `SYMBOL-d45d4e9a56c1204d`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/profile_step.dart`, řádky 970–970. **SHA-256:** `46b049af175efdd60cb681df2c00275329adf7d55491f6d053d9dfe142f5c76f`.

**Událost:** `profile.save.failedRetry`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zkusí znovu uložit profil ze stavu failed.

**Vstupy a jednotky:** Bez parametrů, živý State a jeho dirty/inFlight.

**Výstup:** void; spustí unawaited _persist.

**Postup a rozhodnutí:** Zavolá _persist; případný neznámý clinical profil si tento helper nejprve zkusí načíst.

**Vedlejší účinky:** Případný GET/PUT a save indicator; žádná nová dávka nebo alarm.

**Chyby a meze:** Callback nemá vlastní catch; inFlight může znamenat okamžitý návrat a bez dirty se nic neposílá.

**Volající a návaznosti:** TextButton Zkusit znovu příslušné větve _saveIndicator.

**Životní cyklus a platnost:** Nemá vlastní latch; sdílí _persist ochranu stejného State.
