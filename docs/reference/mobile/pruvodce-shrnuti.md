# Průvodce V2 — shrnutí

[Uživatelský průchod](../../uzivatel/profil-a-shrnuti-v-pruvodci.md) · [Technika](../../technika/pruvodce-profil-a-shrnuti.md) · [Pole a callback role](pruvodce-profil-shrnuti-pole.md) · [Reference funkcí](../README.md)

Celý zdroj je přečtený. Následují všechny jeho individuální definice včetně tříd, enumů, konstruktorů a anonymních callbacků; zachovávají původní ID. Veřejný prototyp je očištěný od komentářů, zatímco číselné rozsahy odpovídají původní uložené AST v přesně shodném zdroji. Nový parser ani běh aplikace neproběhly. Platnost konkrétního vydání určuje [matice vydání](../../zmeny/vydani.md).

Ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře (`1d4fc0e26`, poprvé ve vydaném APK 1.42.0+56; ve starším APK 1.41.0+55 ještě ne) Shrnutí navíc čte a ukazuje další vyplněné kroky průvodce ([změny run5](../../zmeny/vydani.md#run5-nenasazeno)). Stránka proto obsahuje i nové definice `_DalsiUdajeRadky` ve stejném souboru, celý nový modul `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart` a dvě funkce zjišťování stavu z `wizard_setup_status.dart`. Karty těchto jednotek a pěti aktualizovaných definic (`SummaryStep`, `SummaryStep.new`, `SummaryStep.build`, jeho builder a `trend`) uvádějí rozsah a otisk HEAD; ostatní karty zůstávají u původního otisku a jejich řádky jsou v HEAD posunuté. Výpočet dávky ani alarmy se tím nemění.

| Definice | Druh | Původní ID |
|---|---|---|
| [`wizardV2SummaryPenLabel`](#symbol-058e206a79d20fc7) | function | `SYMBOL-058e206a79d20fc7` |
| [`SummaryStep`](#symbol-10d53f229cbd6464) | class | `SYMBOL-10d53f229cbd6464` |
| [`SummaryStep.new`](#symbol-b852e5f688b810a1) | constructor | `SYMBOL-b852e5f688b810a1` |
| [`SummaryStep.id`](#symbol-b41aaa0cd62fd8ca) | getter | `SYMBOL-b41aaa0cd62fd8ca` |
| [`SummaryStep.optional`](#symbol-c2acd63d568397da) | getter | `SYMBOL-c2acd63d568397da` |
| [`SummaryStep.title`](#symbol-4c8d145a57ee6345) | method | `SYMBOL-4c8d145a57ee6345` |
| [`SummaryStep.build`](#symbol-b7f4bad92c892517) | method | `SYMBOL-b7f4bad92c892517` |
| [`SummaryStep.build.@builder:1`](#symbol-b3704d4ecd915ca2) | callback | `SYMBOL-b3704d4ecd915ca2` |
| [`SummaryStep.build.@builder:1.trend`](#symbol-1e49f8fac973fcfb) | function | `SYMBOL-1e49f8fac973fcfb` |
| [`SummaryStep._row`](#symbol-e87c20aee2be9ce9) | method | `SYMBOL-e87c20aee2be9ce9` |
| [`_DalsiUdajeRadky`](#symbol-94444b0835511d12) | class | `SYMBOL-94444b0835511d12` |
| [`_DalsiUdajeRadky.new`](#symbol-9f41f2ede8dae25f) | constructor | `SYMBOL-9f41f2ede8dae25f` |
| [`_DalsiUdajeRadky.createState`](#symbol-a72ffa6cf0adfc43) | method | `SYMBOL-a72ffa6cf0adfc43` |
| [`_DalsiUdajeRadkyState`](#symbol-89fbdf7c110e293a) | class | `SYMBOL-89fbdf7c110e293a` |
| [`_DalsiUdajeRadkyState.initState`](#symbol-103e8d9a907cdaa5) | method | `SYMBOL-103e8d9a907cdaa5` |
| [`_DalsiUdajeRadkyState._nacti`](#symbol-6c991bf87d28ac67) | method | `SYMBOL-6c991bf87d28ac67` |
| [`_DalsiUdajeRadkyState._nacti.@setState:1`](#symbol-8ae24f6d54dc4539) | callback | `SYMBOL-8ae24f6d54dc4539` |
| [`_DalsiUdajeRadkyState._text`](#symbol-215fc3ec2969228c) | method | `SYMBOL-215fc3ec2969228c` |
| [`_DalsiUdajeRadkyState.build`](#symbol-2af7e2411efd7213) | method | `SYMBOL-2af7e2411efd7213` |
| [`_DalsiUdajeRadkyState.build.radek`](#symbol-4a841c7b6f3850b6) | function | `SYMBOL-4a841c7b6f3850b6` |
| [`_DalsiUdajeRadkyState.build.@_text:1`](#symbol-76f0e33c467bd410) | callback | `SYMBOL-76f0e33c467bd410` |
| [`_DalsiUdajeRadkyState.build.@_text:2`](#symbol-9db381cc09834c3e) | callback | `SYMBOL-9db381cc09834c3e` |
| [`_DalsiUdajeRadkyState.build.@_text:3`](#symbol-b42f8d1c65bd5ed3) | callback | `SYMBOL-b42f8d1c65bd5ed3` |
| [`_DalsiUdajeRadkyState.build.@_text:4`](#symbol-5b5a9bd1292cbaf0) | callback | `SYMBOL-5b5a9bd1292cbaf0` |
| [`_DalsiUdajeRadkyState.build.@_text:5`](#symbol-0baed3204cfd9ea9) | callback | `SYMBOL-0baed3204cfd9ea9` |
| [`_SummaryChecklist`](#symbol-2d1eb91db8768b7c) | class | `SYMBOL-2d1eb91db8768b7c` |
| [`_SummaryChecklist.new`](#symbol-725aa0dd275fc832) | constructor | `SYMBOL-725aa0dd275fc832` |
| [`_SummaryChecklist.createState`](#symbol-d18d5e1183775e96) | method | `SYMBOL-d18d5e1183775e96` |
| [`_SummaryChecklistState`](#symbol-103ea3c8bc649b16) | class | `SYMBOL-103ea3c8bc649b16` |
| [`_SummaryChecklistState.initState`](#symbol-e307fb14c9d80c88) | method | `SYMBOL-e307fb14c9d80c88` |
| [`_SummaryChecklistState.didUpdateWidget`](#symbol-df9dd337ba3659d7) | method | `SYMBOL-df9dd337ba3659d7` |
| [`_SummaryChecklistState._load`](#symbol-6b3c784c78607df1) | method | `SYMBOL-6b3c784c78607df1` |
| [`_SummaryChecklistState._load.@setState:1`](#symbol-eb6f08dd2a4fbdf0) | callback | `SYMBOL-eb6f08dd2a4fbdf0` |
| [`_SummaryChecklistState._goTo`](#symbol-5f17e2f810e96226) | method | `SYMBOL-5f17e2f810e96226` |
| [`_SummaryChecklistState.build`](#symbol-59f49b0d9748a457) | method | `SYMBOL-59f49b0d9748a457` |
| [`_SummaryChecklistState.build.@onFix:1`](#symbol-6215d4dc417f82cc) | callback | `SYMBOL-6215d4dc417f82cc` |
| [`_SummaryChecklistState.build.@callback:1`](#symbol-0159baae7bda8457) | callback | `SYMBOL-0159baae7bda8457` |
| [`_SummaryChecklistState.build.@callback:2`](#symbol-8a195c27ab91dbab) | callback | `SYMBOL-8a195c27ab91dbab` |
| [`_SummaryChecklistState.build.@callback:3`](#symbol-2c1042717f11ffb7) | callback | `SYMBOL-2c1042717f11ffb7` |
| [`_SummaryChecklistState.build.@callback:4`](#symbol-7f4684bd2f9375e6) | callback | `SYMBOL-7f4684bd2f9375e6` |
| [`_SummaryChecklistState.build.@callback:5`](#symbol-9cad07c29a7b14c3) | callback | `SYMBOL-9cad07c29a7b14c3` |
| [`_ChecklistRow`](#symbol-232f70bbc8eb6fd7) | class | `SYMBOL-232f70bbc8eb6fd7` |
| [`_ChecklistRow.new`](#symbol-049471b735eca49d) | constructor | `SYMBOL-049471b735eca49d` |
| [`_ChecklistRow.build`](#symbol-f1f0b12b8f45b5fe) | method | `SYMBOL-f1f0b12b8f45b5fe` |
| [`verzeSouhlasuVPruvodci`](#symbol-32809f5005f89bf7) | function | `SYMBOL-32809f5005f89bf7` |
| [`_DiagnosticsOptInCard`](#symbol-7dd094dbaedcba20) | class | `SYMBOL-7dd094dbaedcba20` |
| [`_DiagnosticsOptInCard.new`](#symbol-9e1c32ba7397af39) | constructor | `SYMBOL-9e1c32ba7397af39` |
| [`_DiagnosticsOptInCard.createState`](#symbol-8dfb33fd22da512a) | method | `SYMBOL-8dfb33fd22da512a` |
| [`_DiagnosticsOptInCardState`](#symbol-27ea60275dbc9d97) | class | `SYMBOL-27ea60275dbc9d97` |
| [`_DiagnosticsOptInCardState.initState`](#symbol-2974a2986cf5fb85) | method | `SYMBOL-2974a2986cf5fb85` |
| [`_DiagnosticsOptInCardState._loadCurrentState`](#symbol-61264d54dca69e31) | method | `SYMBOL-61264d54dca69e31` |
| [`_DiagnosticsOptInCardState._loadCurrentState.@setState:1`](#symbol-f0a1bcac65735a67) | callback | `SYMBOL-f0a1bcac65735a67` |
| [`_DiagnosticsOptInCardState._toggle`](#symbol-714792f4ca51fabb) | method | `SYMBOL-714792f4ca51fabb` |
| [`_DiagnosticsOptInCardState._toggle.@setState:1`](#symbol-14c68f85ab866f72) | callback | `SYMBOL-14c68f85ab866f72` |
| [`_DiagnosticsOptInCardState._toggle.@setState:2`](#symbol-272cdb86c28a5e3a) | callback | `SYMBOL-272cdb86c28a5e3a` |
| [`_DiagnosticsOptInCardState._toggle.@setState:3`](#symbol-a3f322b6ce55528a) | callback | `SYMBOL-a3f322b6ce55528a` |
| [`_DiagnosticsOptInCardState.build`](#symbol-805650989a5381c5) | method | `SYMBOL-805650989a5381c5` |
| [`UdajShrnuti`](#symbol-293380551025c74a) | class | `SYMBOL-293380551025c74a` |
| [`UdajShrnuti.znamo`](#symbol-49f362ac815401e8) | constructor | `SYMBOL-49f362ac815401e8` |
| [`UdajShrnuti.nezjisteno`](#symbol-bac740b5cd75af5a) | constructor | `SYMBOL-bac740b5cd75af5a` |
| [`DalsiUdajeShrnuti`](#symbol-4a37ef9db2c34a2f) | class | `SYMBOL-4a37ef9db2c34a2f` |
| [`DalsiUdajeShrnuti.new`](#symbol-caeda446b8889c01) | constructor | `SYMBOL-caeda446b8889c01` |
| [`_zjisti`](#symbol-5381c53d495bdeb9) | function | `SYMBOL-5381c53d495bdeb9` |
| [`nactiDalsiUdajeShrnuti`](#symbol-04273da0d58f5a76) | function | `SYMBOL-04273da0d58f5a76` |
| [`nactiDalsiUdajeShrnuti.@_zjisti:1`](#symbol-584f0e6b4849df73) | callback | `SYMBOL-584f0e6b4849df73` |
| [`nactiDalsiUdajeShrnuti.@_zjisti:2`](#symbol-318651e95687129b) | callback | `SYMBOL-318651e95687129b` |
| [`nactiDalsiUdajeShrnuti.@_zjisti:3`](#symbol-79a556387fc1fed9) | callback | `SYMBOL-79a556387fc1fed9` |
| [`nactiDalsiUdajeShrnuti.@_zjisti:4`](#symbol-1a3b4e69ca3b1032) | callback | `SYMBOL-1a3b4e69ca3b1032` |
| [`nactiDalsiUdajeShrnuti.@_zjisti:5`](#symbol-a923b9fc7cb91ae6) | callback | `SYMBOL-a923b9fc7cb91ae6` |
| [`loadWizardSetupStatus`](#symbol-14605e0a74e2e8ed) | function | `SYMBOL-14605e0a74e2e8ed` |
| [`zjistiPripojeniCgm`](#symbol-c924268fb120f327) | function | `SYMBOL-c924268fb120f327` |
| [`zjistiPripojeniCgm.@_probe:1`](#symbol-745d46ddf0d3893a) | callback | `SYMBOL-745d46ddf0d3893a` |

<a id="symbol-058e206a79d20fc7"></a>

## wizardV2SummaryPenLabel

```dart
String wizardV2SummaryPenLabel(AppLocalizations l10n, String penType)
```

**Identita:** `SYMBOL-058e206a79d20fc7`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 23–32. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Převede uložený typ pera na název pro shrnutí.

**Vstupy a jednotky:** AppLocalizations a penType String.

**Výstup:** NovoPen 6, NovoPen Echo Plus nebo lokalizované ruční zadávání.

**Postup a rozhodnutí:** Switch rozliší novopen6 a konstantu kPenTypeEchoPlus; jakýkoli jiný řetězec spadne na manual.

**Vedlejší účinky:** Čistý textový převod bez NFC, repository nebo uložení.

**Chyby a meze:** Label známého pera neprokazuje funkční spojení či nově importovanou dávku; neznámé hodnoty se v UI tváří jako ruční.

**Volající a návaznosti:** SummaryStep.build BlocBuilder callback.

**Životní cyklus a platnost:** Synchronní vyhodnocení z právě předaného WizardState, bez cache.

<a id="symbol-10d53f229cbd6464"></a>

## SummaryStep

```dart
class SummaryStep extends WizardStep
```

**Identita:** `SYMBOL-10d53f229cbd6464`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 34–152. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Popisuje krok Shrnutí: checklist stavu, přehled nastavení, další vyplněné kroky a dobrovolnou diagnostiku.

**Vstupy a jednotky:** Nepovinné statusLoader? a dalsiLoader? (náhrady pro testy); WizardCubit/WizardState v kontextu.

**Výstup:** WizardStep id summary, optional=true; Column s checklistem, přehledem a kartou diagnostiky.

**Postup a rozhodnutí:** Sestaví BlocBuilder pro přehled; checklist dostane produkční nebo vložený loader stavu, řádky dalších kroků produkční nebo vložený loader údajů. Navigaci a dokončení řeší shell.

**Vedlejší účinky:** Descriptor nic nezapisuje; vnořené State načítají stav a údaje, diagnostická karta může změnit souhlas.

**Chyby a meze:** Komentář o posledním kroku neplatí (za Shrnutím je Co teď?). Checklist ani nové řádky nejsou brána ani záruka fungujících alarmů.

**Volající a návaznosti:** buildWizardV2Steps po WearablesStep a před WhatsNextStep.

**Životní cyklus a platnost:** Metadata neměnná. Ve starším APK 1.41.0+55 Shrnutí řádky ISF, léčby hypo, zásob, termínu a hodinek nemá. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-b852e5f688b810a1"></a>

## SummaryStep.new

```dart
const SummaryStep({this.statusLoader, this.dalsiLoader})
```

**Identita:** `SYMBOL-b852e5f688b810a1`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 48–48. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vytvoří popis Shrnutí s volitelnými náhradami obou loaderů.

**Vstupy a jednotky:** statusLoader:WizardSetupStatusLoader? a dalsiLoader:DalsiUdajeLoader? (typedef bez vlastní identity: `Future<DalsiUdajeShrnuti> Function()`), obě výchozí null.

**Výstup:** Konstantní instance SummaryStep.

**Postup a rozhodnutí:** Uloží oba callbacky do final polí.

**Vedlejší účinky:** Bez dotazu a zápisu.

**Chyby a meze:** Null znamená produkční loader, nikoli neznámý stav. Vložený loader není důkaz skutečných dat.

**Volající a návaznosti:** Produkční registr const SummaryStep() a widget testy.

**Životní cyklus a platnost:** Loadery se vybírají až při build. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-b41aaa0cd62fd8ca"></a>

## SummaryStep.id

```dart
String get id
```

**Identita:** `SYMBOL-b41aaa0cd62fd8ca`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 57–58. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vrací stabilní ID kroku shrnutí pro navigaci.

**Vstupy a jednotky:** Žádné explicitní vstupy.

**Výstup:** String summary.

**Postup a rozhodnutí:** Vrátí pevný literál.

**Vedlejší účinky:** Žádné vedlejší účinky.

**Chyby a meze:** ID není index posledního kroku a neměří úspěch nastavení.

**Volající a návaznosti:** WizardController a registry obnovení postupu.

**Životní cyklus a platnost:** Neměnná identita kroku nezávislá na překladu titulku.

<a id="symbol-c2acd63d568397da"></a>

## SummaryStep.optional

```dart
bool get optional
```

**Identita:** `SYMBOL-c2acd63d568397da`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 60–62. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Zařadí shrnutí mezi nepovinné kroky s možností časného dokončení.

**Vstupy a jednotky:** Žádné explicitní parametry.

**Výstup:** Boolean true.

**Postup a rozhodnutí:** Vrátí pevné true, shell pracuje s optional hranicí.

**Vedlejší účinky:** Bez zápisu nebo nové brány.

**Chyby a meze:** Varování z checklistu sama dokončení neblokují; metadata optional nezaručují, že se čeká na probíhající opt-in request.

**Volající a návaznosti:** WizardController.canFinishHere a spodní lišta V2.

**Životní cyklus a platnost:** Stav nezávislý na výsledku loaderu nebo dostupnosti sítě.

<a id="symbol-4c8d145a57ee6345"></a>

## SummaryStep.title

```dart
String title(BuildContext context)
```

**Identita:** `SYMBOL-4c8d145a57ee6345`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 64–66. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Získá aktuální lokalizovaný titul Shrnutí.

**Vstupy a jednotky:** BuildContext s AppLocalizations.

**Výstup:** String wizardV2SummaryTitle.

**Postup a rozhodnutí:** Přečte lokalizace přes ! a vybraný getter.

**Vedlejší účinky:** Čtení kontextu bez uložení.

**Chyby a meze:** Chybějící lokalizace nejsou ošetřeny fallbackem v této metodě.

**Volající a návaznosti:** WizardStep rozhraní a navigační UI.

**Životní cyklus a platnost:** Vyhodnocení při volání; neukládá jazyk na server.

<a id="symbol-b7f4bad92c892517"></a>

## SummaryStep.build

```dart
Widget build(BuildContext context)
```

**Identita:** `SYMBOL-b7f4bad92c892517`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 68–137. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Zapojí reaktivní výklad WizardState do obsahu Shrnutí.

**Vstupy a jednotky:** BuildContext s WizardCubit; descriptor statusLoader? a dalsiLoader?.

**Výstup:** Widget `BlocBuilder<WizardCubit,WizardState>`.

**Postup a rozhodnutí:** Předá builder pro nadpis, texty cíle a prahů, checklist, přehled a řádky dalších kroků.

**Vedlejší účinky:** Samotné vytvoření BlocBuilder nic neuděluje a loadery přímo nevolá.

**Chyby a meze:** Nové sestavení neznamená nové ověření checklistu ani nové načtení dalších údajů; obojí má vlastní State.

**Volající a návaznosti:** Shell PageView volá SummaryStep.build.

**Životní cyklus a platnost:** Přehled reaguje na Cubit; _SummaryChecklistState a _DalsiUdajeRadkyState drží dříve získaný výsledek. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-b3704d4ecd915ca2"></a>

## SummaryStep.build.@builder:1

```dart
Widget Function(BuildContext, WizardState)
```

**Identita:** `SYMBOL-b3704d4ecd915ca2`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 71–135. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.wizardState.render`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Vykreslí přehled voleb, checklist, řádky dalších kroků a dobrovolnou diagnostiku.

**Vstupy a jednotky:** context:BuildContext, state:WizardState, jazyk aplikace a oba loadery descriptoru.

**Výstup:** Widget Column s aktuálními texty.

**Postup a rozhodnutí:** Zvolí počet desetinných míst (0 pro mg/dL, jinak 1), text pera, cíl přes mmolUi a místní převod trendu; předá sensorType a loader do checklistu; sestaví tři řádky přehledu, _DalsiUdajeRadky (dalsiLoader ?? nactiDalsiUdajeShrnuti, mgdl podle jednotky) a diagnostickou kartu.

**Vedlejší účinky:** Sám jen sestavuje widgety; mount vnořených State spustí jejich dotazy.

**Chyby a meze:** Neověřuje čísla ani serverové uložení cíle. Desetinná čárka (cs/sk, jinde tečka) mění jen text; hodnoty ve WizardState ani zaokrouhlení se nemění.

**Volající a návaznosti:** `BlocBuilder<WizardCubit,WizardState>` v SummaryStep.build.

**Životní cyklus a platnost:** Reaguje na Cubit; změna jednotky přepočítá text i příznak mgdl, ale nespustí nové načtení dalších údajů. Ve starším APK 1.41.0+55 se čísla psala vždy s tečkou. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-1e49f8fac973fcfb"></a>

## SummaryStep.build.@builder:1.trend

```dart
String trend(double mmol)
```

**Identita:** `SYMBOL-1e49f8fac973fcfb`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 86–88. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Naformátuje jeden kanonický trendový práh pro Shrnutí podle zvolené jednotky.

**Vstupy a jednotky:** mmol:double v mmol/L a uzavřené state.glucoseUnit a context.

**Výstup:** String celých mg/dL nebo jedné desetiny mmol/L s oddělovačem podle jazyka, bez jednotky.

**Postup a rozhodnutí:** Při mg/dL UserSettingsService.mmolToMgdl a toStringAsFixed(0); jinak mmolUi(context, mmol) — toStringAsFixed(1) a v cs/sk čárka.

**Vedlejší účinky:** Čistý zobrazovací převod; uložený práh nemění.

**Chyby a meze:** Nevaliduje rozsah ani konečnost; vše kromě přesného mg/dL jde mmol větví.

**Volající a návaznosti:** Pouze builder SummaryStep pro stoupající a klesající práh.

**Životní cyklus a platnost:** Synchronní; není to rychlost mmol/L/min. Starší APK 1.41.0+55 psalo vždy tečku. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-e87c20aee2be9ce9"></a>

## SummaryStep._row

```dart
Widget _row( BuildContext context, IconData icon, String label, String value, )
```

**Identita:** `SYMBOL-e87c20aee2be9ce9`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 139–151. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Sestaví jeden neinteraktivní řádek přehledu nastavení.

**Vstupy a jednotky:** BuildContext, IconData icon, String label a String value.

**Výstup:** ListTile s ikonou, title a subtitle.

**Postup a rozhodnutí:** Předá texty do ListTile s nulovým contentPadding.

**Vedlejší účinky:** Žádné ukládání ani navigace.

**Chyby a meze:** Neověřuje správnost nebo dostupnost uvedené hodnoty a nemá vlastní onTap.

**Volající a návaznosti:** SummaryStep builder pro cíl, trendové prahy a pero.

**Životní cyklus a platnost:** Čistý render; editace probíhá v jiných krocích nebo Nastavení.

<a id="symbol-94444b0835511d12"></a>

## _DalsiUdajeRadky

```dart
class _DalsiUdajeRadky extends StatefulWidget
```

**Identita:** `SYMBOL-94444b0835511d12`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 154–163. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Widget pěti řádků dalších kroků průvodce ve Shrnutí.

**Vstupy a jednotky:** loader:DalsiUdajeLoader, mgdl:bool (zobrazit ISF v mg/dL).

**Výstup:** StatefulWidget s _DalsiUdajeRadkyState.

**Postup a rozhodnutí:** Uchová loader a příznak jednotky; logika je ve State.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Změnu loaderu po vytvoření State nesleduje (nemá didUpdateWidget).

**Volající a návaznosti:** SummaryStep.build.@builder:1.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-9f41f2ede8dae25f"></a>

## _DalsiUdajeRadky.new

```dart
const _DalsiUdajeRadky({required this.loader, required this.mgdl})
```

**Identita:** `SYMBOL-9f41f2ede8dae25f`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 156–156. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vytvoří widget řádků dalších kroků.

**Vstupy a jednotky:** Povinné loader a mgdl.

**Výstup:** Konstantní instance.

**Postup a rozhodnutí:** Přiřadí parametry.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez validace.

**Volající a návaznosti:** Builder Shrnutí.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-a72ffa6cf0adfc43"></a>

## _DalsiUdajeRadky.createState

```dart
State<_DalsiUdajeRadky> createState()
```

**Identita:** `SYMBOL-a72ffa6cf0adfc43`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 161–162. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vytvoří stav řádků.

**Vstupy a jednotky:** Bez parametrů.

**Výstup:** _DalsiUdajeRadkyState.

**Postup a rozhodnutí:** Flutter kontrakt StatefulWidget.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Flutter při vložení do stromu.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-89fbdf7c110e293a"></a>

## _DalsiUdajeRadkyState

```dart
class _DalsiUdajeRadkyState extends State<_DalsiUdajeRadky>
```

**Identita:** `SYMBOL-89fbdf7c110e293a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 165–261. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Drží jednou načtené další údaje a vykresluje je jako řádky.

**Vstupy a jednotky:** widget.loader, widget.mgdl, pole _udaje:DalsiUdajeShrnuti?.

**Výstup:** Prázdné místo do načtení, potom pět ListTile.

**Postup a rozhodnutí:** initState spustí _nacti; build bez dat vrátí SizedBox.shrink, s daty pět řádků přes _text.

**Vedlejší účinky:** Volání loaderu; setState po výsledku.

**Chyby a meze:** Během načítání a při selhání celého loaderu se řádky neukážou vůbec (žádné „načítám“ ani „nezjištěno“). Produkční loader je po údajích fail-safe, takže celé selhání nastává hlavně u vložené náhrady.

**Volající a návaznosti:** Flutter přes _DalsiUdajeRadky.createState.

**Životní cyklus a platnost:** Načte se jednou za život State. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-103e8d9a907cdaa5"></a>

## _DalsiUdajeRadkyState.initState

```dart
void initState()
```

**Identita:** `SYMBOL-103e8d9a907cdaa5`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 168–172. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Při vložení spustí jedno načtení údajů.

**Vstupy a jednotky:** Bez parametrů.

**Výstup:** void.

**Postup a rozhodnutí:** super.initState() a unawaited(_nacti()).

**Vedlejší účinky:** Spustí asynchronní loader.

**Chyby a meze:** Výjimky zachytí _nacti.

**Volající a návaznosti:** Flutter lifecycle.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-6c991bf87d28ac67"></a>

## _DalsiUdajeRadkyState._nacti

```dart
Future<void> _nacti()
```

**Identita:** `SYMBOL-6c991bf87d28ac67`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 174–182. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Zavolá loader a výsledek uloží do stavu.

**Vstupy a jednotky:** widget.loader.

**Výstup:** `Future<void>`; při úspěchu a mounted nastaví _udaje.

**Postup a rozhodnutí:** try await loader(); výjimka → debugPrint; jen mounted a nenull výsledek vede k setState.

**Vedlejší účinky:** Dotazy loaderu; jedno setState.

**Chyby a meze:** Při výjimce zůstane _udaje null a řádky zůstanou skryté; neopakuje se.

**Volající a návaznosti:** initState.

**Životní cyklus a platnost:** Bez cancel/generace. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-8ae24f6d54dc4539"></a>

## _DalsiUdajeRadkyState._nacti.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-8ae24f6d54dc4539`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 181–181. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.extra.loaded`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Uloží načtené údaje.

**Vstupy a jednotky:** Uzavřené u:DalsiUdajeShrnuti.

**Výstup:** void.

**Postup a rozhodnutí:** _udaje = u.

**Vedlejší účinky:** Překreslení řádků.

**Chyby a meze:** Nemá vlastní catch.

**Volající a návaznosti:** _nacti při mounted a nenull výsledku.

**Životní cyklus a platnost:** Synchronní setState closure. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-215fc3ec2969228c"></a>

## _DalsiUdajeRadkyState._text

```dart
String _text<T>(AppLocalizations l10n, UdajShrnuti<T> u, String Function(T v) hodnota)
```

**Identita:** `SYMBOL-215fc3ec2969228c`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 184–192. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Převede jeden údaj na text řádku podle pravidla DK11.

**Vstupy a jednotky:** l10n, u:`UdajShrnuti<T>`, hodnota:String Function(T).

**Výstup:** String: „nezjištěno (zkuste později v Nastavení)“, „nevyplněno“, nebo naformátovaná hodnota.

**Postup a rozhodnutí:** !znamo → run5ShrnutiNezjisteno; znamo a null → run5ShrnutiNevyplneno; jinak hodnota(v).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neodlišuje nulu od chybějící hodnoty sám; to dělá loader (0 → null).

**Volající a návaznosti:** build pětkrát.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-2af7e2411efd7213"></a>

## _DalsiUdajeRadkyState.build

```dart
Widget build(BuildContext context)
```

**Identita:** `SYMBOL-2af7e2411efd7213`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 194–260. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vykreslí řádky ISF, léčby hypoglykémie, zásob, termínu kontroly a hodinek.

**Vstupy a jednotky:** Načtené _udaje, widget.mgdl, l10n a jazyk aplikace.

**Výstup:** SizedBox.shrink bez dat, jinak Column pěti ListTile s klíči shrnuti_isf, shrnuti_hypo, shrnuti_zasoby, shrnuti_termin, shrnuti_hodinky.

**Postup a rozhodnutí:** Pro každý údaj zavolá _text s formátovačem: ISF v mg/dL jako mmolToMgdl(v) bez desetin s „mg/dL / 1 U“, jinak mmolUi s „mmol/L / 1 U“; seznamy spojí čárkou; počet přes run5ShrnutiZasobyPocet; termín jako „d. m. rrrr“ v místním čase.

**Vedlejší účinky:** Žádné; jen zobrazení.

**Chyby a meze:** Jednotky ISF a formát data jsou pevné, nezávislé na jazyce (také v en/sk). Text ISF v mg/dL je zobrazovací převod; ruční ISF se ukládá a do výpočtu jde v mmol/L/U.

**Volající a návaznosti:** Flutter při změně State.

**Životní cyklus a platnost:** Řádky nemají akci Dodělat ani obnovu. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-4a841c7b6f3850b6"></a>

## _DalsiUdajeRadkyState.build.radek

```dart
Widget radek(Key key, IconData ikona, String popis, String hodnota)
```

**Identita:** `SYMBOL-4a841c7b6f3850b6`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 199–206. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Sestaví jeden neinteraktivní řádek.

**Vstupy a jednotky:** key, ikona, popis a hodnota.

**Výstup:** ListTile s nulovým contentPadding.

**Postup a rozhodnutí:** Předá texty do title/subtitle.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nemá onTap.

**Volající a návaznosti:** build pětkrát.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-76f0e33c467bd410"></a>

## _DalsiUdajeRadkyState.build.@_text:1

```dart
String Function(double)
```

**Identita:** `SYMBOL-76f0e33c467bd410`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 217–220. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.extra.isf.format`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Formátuje ruční ISF.

**Vstupy a jednotky:** v:double v mmol/L na 1 U; widget.mgdl; context.

**Výstup:** Text „N mg/dL / 1 U“ (×18 a zaokrouhlení) nebo „x,x mmol/L / 1 U“ (v en s tečkou).

**Postup a rozhodnutí:** Podle mgdl zvolí převod nebo mmolUi s jedním místem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Zobrazení; hodnota ani jednotka uložení se nemění.

**Volající a návaznosti:** _text v build.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-9db381cc09834c3e"></a>

## _DalsiUdajeRadkyState.build.@_text:2

```dart
String Function(List<String>)
```

**Identita:** `SYMBOL-9db381cc09834c3e`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 227–227. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.extra.rescue.format`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Formátuje položky léčby hypoglykémie.

**Vstupy a jednotky:** v:`List<String>`.

**Výstup:** Názvy spojené „, “.

**Postup a rozhodnutí:** v.join(', ').

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez zkrácení dlouhého seznamu.

**Volající a návaznosti:** _text v build.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-b42f8d1c65bd5ed3"></a>

## _DalsiUdajeRadkyState.build.@_text:3

```dart
String Function(int)
```

**Identita:** `SYMBOL-b42f8d1c65bd5ed3`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 236–236. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.extra.supplies.format`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Formátuje počet zásob.

**Vstupy a jednotky:** v:int (vždy > 0).

**Výstup:** Text „Položek: N“ podle jazyka.

**Postup a rozhodnutí:** l10n.run5ShrnutiZasobyPocet(v).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez plurálových tvarů.

**Volající a návaznosti:** _text v build.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-5b5a9bd1292cbaf0"></a>

## _DalsiUdajeRadkyState.build.@_text:4

```dart
String Function(DateTime)
```

**Identita:** `SYMBOL-5b5a9bd1292cbaf0`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 246–249. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.extra.appointment.format`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Formátuje termín kontroly.

**Vstupy a jednotky:** v:DateTime.

**Výstup:** Text „d. m. rrrr“ místního data.

**Postup a rozhodnutí:** v.toLocal() a interpolace den, měsíc, rok bez úvodních nul.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Formát je pevný i v en/sk; čas se nezobrazuje.

**Volající a návaznosti:** _text v build.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-0baed3204cfd9ea9"></a>

## _DalsiUdajeRadkyState.build.@_text:5

```dart
String Function(List<String>)
```

**Identita:** `SYMBOL-0baed3204cfd9ea9`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 256–256. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.extra.wearables.format`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Formátuje používané hodinky a prsten.

**Vstupy a jednotky:** v:`List<String>`.

**Výstup:** Popisky spojené „, “.

**Postup a rozhodnutí:** v.join(', ').

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neříká nic o připojení zdroje.

**Volající a návaznosti:** _text v build.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-2d1eb91db8768b7c"></a>

## _SummaryChecklist

```dart
class _SummaryChecklist extends StatefulWidget
```

**Identita:** `SYMBOL-2d1eb91db8768b7c`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 263–272. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Oddělí vstupy kontrolního seznamu od jeho asynchronně načteného stavu.

**Vstupy a jednotky:** required sensorType:String a loader:WizardSetupStatusLoader.

**Výstup:** StatefulWidget _SummaryChecklist.

**Postup a rozhodnutí:** Uloží konečné vstupy a vytvoří vlastní State.

**Vedlejší účinky:** Samotný widget stav systému nezjišťuje.

**Chyby a meze:** Zvolený sensorType není důkaz spojení; loader může selhat nebo vrátit starší informaci.

**Volající a návaznosti:** SummaryStep builder s produkčním loadWizardSetupStatus nebo vloženou náhradou.

**Životní cyklus a platnost:** Loader/state žijí odděleně; změnu parametrů zpracuje didUpdateWidget podle sensorType.

<a id="symbol-725aa0dd275fc832"></a>

## _SummaryChecklist.new

```dart
const _SummaryChecklist({required this.sensorType, required this.loader})
```

**Identita:** `SYMBOL-725aa0dd275fc832`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 265–265. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vytvoří checklist s přesně daným typem senzoru a loaderem.

**Vstupy a jednotky:** sensorType a loader jsou povinné, bez výchozích hodnot.

**Výstup:** Konstantní _SummaryChecklist instance.

**Postup a rozhodnutí:** Uloží dva final parametry bez vlastní validace.

**Vedlejší účinky:** Žádné čtení ani zápis při konstrukci.

**Chyby a meze:** Neznámý sensorType konstruktor neodmítne; interpretaci provede loader/build.

**Volající a návaznosti:** SummaryStep builder.

**Životní cyklus a platnost:** Instance předává vstupy State; neuchovává už získaný status sama.

<a id="symbol-d18d5e1183775e96"></a>

## _SummaryChecklist.createState

```dart
State<_SummaryChecklist> createState()
```

**Identita:** `SYMBOL-d18d5e1183775e96`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 270–271. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vytvoří stav pro načítání a zobrazení checklistu.

**Vstupy a jednotky:** Žádné explicitní vstupy; Flutter připojí widget.

**Výstup:** `State<_SummaryChecklist>` typu _SummaryChecklistState.

**Postup a rozhodnutí:** Vrátí novou instanci State.

**Vedlejší účinky:** Vlastní status bude lokální této instanci.

**Chyby a meze:** Nedodává náhradní status nebo synchronní úspěch.

**Volající a návaznosti:** Flutter lifecycle checklistu.

**Životní cyklus a platnost:** Načtení začne až initState; zánik State není rušením již zahájeného loaderu.

<a id="symbol-103ea3c8bc649b16"></a>

## _SummaryChecklistState

```dart
class _SummaryChecklistState extends State<_SummaryChecklist>
```

**Identita:** `SYMBOL-103ea3c8bc649b16`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 274–411. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vlastní poslední získaný checklist a navigaci na opravné kroky.

**Vstupy a jednotky:** Widget sensorType/loader, _status:WizardSetupStatus? a WizardScope.

**Výstup:** UI seznamu nebo počáteční progress, plus Future skoků Dodělat.

**Postup a rozhodnutí:** Init načte; změna sensorType znovu načte; build interpretuje tri-state a _goTo deleguje controlleru.

**Vedlejší účinky:** Provider dotazy nepřímo loaderem, UI aktualizace a navigace.

**Chyby a meze:** Chyba ponechá null spinner nebo předchozí status; žádný retry/lifecycle/timestamp ani ochrana pořadí více odpovědí.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Build pro `sensorType == 'syai'` ukazuje „Syai“, ne „Manuální“ (vlna Syai, DK11).

**Volající a návaznosti:** SummaryStep → _SummaryChecklist a jeho init/update/build.

**Životní cyklus a platnost:** State se obnovuje podle Flutter lifecycle; samotný návrat z opravného kroku není zaručený nový load této instance.

<a id="symbol-e307fb14c9d80c88"></a>

## _SummaryChecklistState.initState

```dart
void initState()
```

**Identita:** `SYMBOL-e307fb14c9d80c88`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 277–281. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Zahájí první načtení kontrolního seznamu.

**Vstupy a jednotky:** Aktuální widget.loader a sensorType prostřednictvím _load.

**Výstup:** void; unawaited Future _load.

**Postup a rozhodnutí:** super.initState a unawaited(_load()).

**Vedlejší účinky:** Nepřímé systémové/serverové dotazy loaderu.

**Chyby a meze:** Nečeká před vykreslením a nepřidává timeout ani error placeholder.

**Volající a návaznosti:** Flutter při vytvoření checklist State.

**Životní cyklus a platnost:** Do prvního úspěšného status zůstává lineární progress; chyba sama ho nevypne.

<a id="symbol-df9dd337ba3659d7"></a>

## _SummaryChecklistState.didUpdateWidget

```dart
void didUpdateWidget(_SummaryChecklist oldWidget)
```

**Identita:** `SYMBOL-df9dd337ba3659d7`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 283–287. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Při změně zvoleného typu senzoru požádá o nový checklist.

**Vstupy a jednotky:** oldWidget a nový widget.sensorType.

**Výstup:** void; nový _load jen když sensorType není stejný.

**Postup a rozhodnutí:** Zavolá super a porovná dva Stringy; rozdíl spustí unawaited load.

**Vedlejší účinky:** Nepřímé dotazy a možný pozdější setState.

**Chyby a meze:** Samotná změna loaderu, oprávnění, ICR nebo návrat z nastavení nový load nespustí; starý status se před dotazem nenuluje.

**Volající a návaznosti:** Flutter didUpdateWidget stejné State instance.

**Životní cyklus a platnost:** Souběh starého a nového load nemá generation; dřívější dotaz může doběhnout později.

<a id="symbol-6b3c784c78607df1"></a>

## _SummaryChecklistState._load

```dart
Future<void> _load()
```

**Identita:** `SYMBOL-6b3c784c78607df1`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 289–297. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Získá nový status checklistu a při úspěchu jej zobrazí.

**Vstupy a jednotky:** widget.loader(widget.sensorType); lokální nullable s.

**Výstup:** `Future<void>`; status při mounted a nenull výsledku.

**Postup a rozhodnutí:** Await loader v try; catch log. Teprve po dotazu mounted+s!=null nastaví _status.

**Vedlejší účinky:** Nepřímé čtení systému/serveru a lokální UI změna.

**Chyby a meze:** Při první chybě status zůstane null a spinner; při pozdější chybě zůstane předchozí status. Neobsahuje vlastní timeout, reset, retry nebo pořadovou kontrolu.

**Volající a návaznosti:** initState a didUpdateWidget při změně sensorType.

**Životní cyklus a platnost:** Nemá cancel v dispose ani generation; mounted chrání pouze poslední setState, ne dotazy.

<a id="symbol-eb6f08dd2a4fbdf0"></a>

## _SummaryChecklistState._load.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-eb6f08dd2a4fbdf0`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 296–296. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.checklist.loaded.state`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zobrazí status, který právě dokončil loader.

**Vstupy a jednotky:** Uzavírá lokální nenull s:WizardSetupStatus.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _status=s.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Neověřuje request generation; starší dokončený dotaz může přepsat novější.

**Volající a návaznosti:** _SummaryChecklistState._load po mounted kontrole.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-5f17e2f810e96226"></a>

## _SummaryChecklistState._goTo

```dart
Future<void> _goTo(String stepId)
```

**Identita:** `SYMBOL-5f17e2f810e96226`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 299–304. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Přejde z checklistu na konkrétní opravný krok průvodce.

**Vstupy a jednotky:** stepId String a případný WizardController z contextu.

**Výstup:** `Future<void>`; při chybějícím WizardScope nic.

**Postup a rozhodnutí:** Najde controller, při null vrátí; jinak await goToId(stepId).

**Vedlejší účinky:** Případně změna indexu a uloženého postupu controllerem.

**Chyby a meze:** Boolean false pro neexistující krok ignoruje a nevytváří zprávu. Nemá vlastní catch ani ověření gate; nekontroluje indexOfId před zobrazením tlačítka.

**Volající a návaznosti:** Šest callbacků Dodělat v checklist build.

**Životní cyklus a platnost:** Navigace je asynchronní a její persist může selhat po změně indexu; tuto metodu chrání pouze kontext nalezení controlleru před await.

<a id="symbol-59f49b0d9748a457"></a>

## _SummaryChecklistState.build

```dart
Widget build(BuildContext context)
```

**Identita:** `SYMBOL-59f49b0d9748a457`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 306–410. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vykreslí stav senzoru, notifikací, baterie, Nerušit a ručního ICR.

**Vstupy a jednotky:** Nullable _status, lokalizace, theme a případný controller nepřímo přes callbacky.

**Výstup:** Progress při null, jinak pět stavových řádků (jedna ze dvou variant CGM a čtyři další položky) a případný warning hint.

**Postup a rozhodnutí:** Vybere název senzoru (`syai` → „Syai“, dřív by spadl do „Manuální“); pro noCGM neutrální volba, pro ostatní tri-state texty. Ne-true příznakům přiřadí Dodělat, warning hint jen status.hasWarnings.

**Vedlejší účinky:** Sestavení UI; kliknutí mohou navigovat na cgm_source/cgm_connect/battery/dnd/profile.

**Chyby a meze:** Unknown není false, ale stále může nabídnout Dodělat. True popisek o chodu dat nebo probuzení není důkaz právě čerstvého měření či doručeného alarmu. Dostupnost cílového kroku zde nefiltruje.

**Volající a návaznosti:** Flutter checklist build, _ChecklistRow a WizardSetupStatus kontext.

**Životní cyklus a platnost:** Používá uložený status bez časové značky; změny systému se neprojevují automaticky bez nového load.

<a id="symbol-6215d4dc417f82cc"></a>

## _SummaryChecklistState.build.@onFix:1

```dart
Future<void> Function()
```

**Identita:** `SYMBOL-6215d4dc417f82cc`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 332–332. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.cgm.none.fix`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Otevře opravný krok volby zdroje z checklistu.

**Vstupy a jednotky:** Uzavírá State a pevné stepId cgm_source.

**Výstup:** `Future<void>` z _goTo, kterou běžná onPressed cesta sama nečeká.

**Postup a rozhodnutí:** Vrátí _goTo(cgm_source).

**Vedlejší účinky:** Změna navigace a uložení postupu přes controller.

**Chyby a meze:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Volající a návaznosti:** Dodělat u volby zdroje; u ne-true stavu je akce nabídnuta i pro unknown.

**Životní cyklus a platnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="symbol-0159baae7bda8457"></a>

## _SummaryChecklistState.build.@callback:1

```dart
Future<void> Function()
```

**Identita:** `SYMBOL-0159baae7bda8457`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 343–343. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.cgm.connection.fix`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Otevře opravný krok připojení CGM z checklistu.

**Vstupy a jednotky:** Uzavírá State a pevné stepId cgm_connect.

**Výstup:** `Future<void>` z _goTo, kterou běžná onPressed cesta sama nečeká.

**Postup a rozhodnutí:** Vrátí _goTo(cgm_connect).

**Vedlejší účinky:** Změna navigace a uložení postupu přes controller.

**Chyby a meze:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Volající a návaznosti:** Dodělat u připojení CGM; u ne-true stavu je akce nabídnuta i pro unknown.

**Životní cyklus a platnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="symbol-8a195c27ab91dbab"></a>

## _SummaryChecklistState.build.@callback:2

```dart
Future<void> Function()
```

**Identita:** `SYMBOL-8a195c27ab91dbab`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 355–355. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.notifications.fix`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Otevře opravný krok oprávnění notifikací z checklistu.

**Vstupy a jednotky:** Uzavírá State a pevné stepId battery.

**Výstup:** `Future<void>` z _goTo, kterou běžná onPressed cesta sama nečeká.

**Postup a rozhodnutí:** Vrátí _goTo(battery).

**Vedlejší účinky:** Změna navigace a uložení postupu přes controller.

**Chyby a meze:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Volající a návaznosti:** Dodělat u oprávnění notifikací; u ne-true stavu je akce nabídnuta i pro unknown.

**Životní cyklus a platnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="symbol-2c1042717f11ffb7"></a>

## _SummaryChecklistState.build.@callback:3

```dart
Future<void> Function()
```

**Identita:** `SYMBOL-2c1042717f11ffb7`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 365–365. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.battery.fix`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Otevře opravný krok baterie a pozadí z checklistu.

**Vstupy a jednotky:** Uzavírá State a pevné stepId battery.

**Výstup:** `Future<void>` z _goTo, kterou běžná onPressed cesta sama nečeká.

**Postup a rozhodnutí:** Vrátí _goTo(battery).

**Vedlejší účinky:** Změna navigace a uložení postupu přes controller.

**Chyby a meze:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Volající a návaznosti:** Dodělat u baterie a pozadí; u ne-true stavu je akce nabídnuta i pro unknown.

**Životní cyklus a platnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="symbol-7f4684bd2f9375e6"></a>

## _SummaryChecklistState.build.@callback:4

```dart
Future<void> Function()
```

**Identita:** `SYMBOL-7f4684bd2f9375e6`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 379–379. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.dnd.fix`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Otevře opravný krok režimu Nerušit z checklistu.

**Vstupy a jednotky:** Uzavírá State a pevné stepId dnd.

**Výstup:** `Future<void>` z _goTo, kterou běžná onPressed cesta sama nečeká.

**Postup a rozhodnutí:** Vrátí _goTo(dnd).

**Vedlejší účinky:** Změna navigace a uložení postupu přes controller.

**Chyby a meze:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Volající a návaznosti:** Dodělat u režimu Nerušit; u ne-true stavu je akce nabídnuta i pro unknown.

**Životní cyklus a platnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="symbol-9cad07c29a7b14c3"></a>

## _SummaryChecklistState.build.@callback:5

```dart
Future<void> Function()
```

**Identita:** `SYMBOL-9cad07c29a7b14c3`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 393–393. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.icr.fix`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Otevře opravný krok profilu ICR z checklistu.

**Vstupy a jednotky:** Uzavírá State a pevné stepId profile.

**Výstup:** `Future<void>` z _goTo, kterou běžná onPressed cesta sama nečeká.

**Postup a rozhodnutí:** Vrátí _goTo(profile).

**Vedlejší účinky:** Změna navigace a uložení postupu přes controller.

**Chyby a meze:** Není vlastní catch, ověření připojení ani návrat na Shrnutí. Neexistující cíl může být tiše ignorován.

**Volající a návaznosti:** Dodělat u profilu ICR; u ne-true stavu je akce nabídnuta i pro unknown.

**Životní cyklus a platnost:** Skok ovlivní navigaci; neprovádí opravu za uživatele a nespouští automaticky nové měření.

<a id="symbol-232f70bbc8eb6fd7"></a>

## _ChecklistRow

```dart
class _ChecklistRow extends StatelessWidget
```

**Identita:** `SYMBOL-232f70bbc8eb6fd7`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 413–445. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Definuje jeden řádek tri-state checklistu s nepovinnou opravnou akcí.

**Vstupy a jednotky:** ok:bool?, text:String, fixLabel:String a onFix:VoidCallback?.

**Výstup:** StatelessWidget pro konkrétní stav.

**Postup a rozhodnutí:** Použije build s ikonou a barvou z ok; tlačítko jen při onFix!=null.

**Vedlejší účinky:** Sama třída nic neukládá ani neověřuje.

**Chyby a meze:** Null znamená nevíme; oprava může být nabídnuta i při null. Barva není klinické zařazení.

**Volající a návaznosti:** _SummaryChecklistState.build pro každou skupinu.

**Životní cyklus a platnost:** Bez vlastního stavu; závisí na posledních vstupních hodnotách rodiče.

<a id="symbol-049471b735eca49d"></a>

## _ChecklistRow.new

```dart
const _ChecklistRow({ required this.ok, required this.text, required this.fixLabel, required this.onFix, })
```

**Identita:** `SYMBOL-049471b735eca49d`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 415–420. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vytvoří jeden checklist řádek s povinně předanými stavovými argumenty.

**Vstupy a jednotky:** required ok (nullable), text, fixLabel a onFix (nullable).

**Výstup:** Konstantní instance _ChecklistRow.

**Postup a rozhodnutí:** Uloží čtyři parametry bez další validace.

**Vedlejší účinky:** Bez samostatných vedlejších účinků.

**Chyby a meze:** Required nullable callback znamená explicitní předání, nikoli povinně přítomné tlačítko.

**Volající a návaznosti:** Checklist build.

**Životní cyklus a platnost:** Nehledá controller ani neověřuje existenci opravného kroku.

<a id="symbol-f1f0b12b8f45b5fe"></a>

## _ChecklistRow.build

```dart
Widget build(BuildContext context)
```

**Identita:** `SYMBOL-f1f0b12b8f45b5fe`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 427–444. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vykreslí tri-state ikonu a případné tlačítko Dodělat.

**Vstupy a jednotky:** Theme colorScheme, ok, text, fixLabel a onFix.

**Výstup:** ListTile s check/primary pro true, warning/error pro false a help/onSurfaceVariant pro null.

**Postup a rozhodnutí:** Switch vybere ikonku/barvu; text vždy předá, trailing TextButton jen s callbackem.

**Vedlejší účinky:** Kliknutí deleguje onFix; render žádný síťový efekt nemá.

**Chyby a meze:** True nepotvrzuje aktuálnost vstupu; žádný stav nemá vlastní časovou značku nebo validaci cíle.

**Volající a návaznosti:** _ChecklistRow build z checklistu.

**Životní cyklus a platnost:** Synchronní render bez cache a bez vlastního loaderu.

<a id="symbol-32809f5005f89bf7"></a>

## verzeSouhlasuVPruvodci

```dart
Future<String> verzeSouhlasuVPruvodci( ConsentsRepository repo, String purpose, { required String locale, })
```

**Identita:** `SYMBOL-32809f5005f89bf7`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 447–488. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vybere verzi účelu diagnostického souhlasu pro grant ve shrnutí.

**Vstupy a jednotky:** ConsentsRepository repo, purpose String a required locale String.

**Výstup:** `Future<String>`; verze účelu, jinak globální verze textů, jinak kConsentVersion (aktuálně 5.0).

**Postup a rozhodnutí:** V try await getTexts(locale).verzeUcelu(purpose); catch log; nullable výsledek převede na String, jinak konstanta.

**Vedlejší účinky:** Síťové načtení veřejných textů; samotná funkce souhlas neuděluje ani nezobrazuje celý text.

**Chyby a meze:** Neodesílá hash ani nevrací serverem skutečně použitý jazyk. Fallback není právním potvrzením přečteného znění nebo zárukou přijetí serverem.

**Volající a návaznosti:** _DiagnosticsOptInCardState._toggle při zapnutí analytics_diagnostics.

**Životní cyklus a platnost:** Volaná při konkrétním toggle; nemá vlastní cache/verzní lock, mezi getTexts a grant se serverové znění může změnit.

<a id="symbol-7dd094dbaedcba20"></a>

## _DiagnosticsOptInCard

```dart
class _DiagnosticsOptInCard extends StatefulWidget
```

**Identita:** `SYMBOL-7dd094dbaedcba20`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 490–495. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Oddělí nepovinnou diagnostickou nabídku od navigace a hlavního checklistu.

**Vstupy a jednotky:** Bez vlastních vstupních parametrů; repository se zjišťuje až v těle State.

**Výstup:** StatefulWidget _DiagnosticsOptInCard.

**Postup a rozhodnutí:** createState vytvoří _DiagnosticsOptInCardState.

**Vedlejší účinky:** Samotná deklarace nic neuděluje ani neodesílá.

**Chyby a meze:** Volitelná karta není gate a její přítomnost nepovoluje trénink modelů, crash_reports nebo darování dat.

**Volající a návaznosti:** SummaryStep builder.

**Životní cyklus a platnost:** Stav souhlasu je načten samostatně při mountu; není vlastností WizardState.

<a id="symbol-9e1c32ba7397af39"></a>

## _DiagnosticsOptInCard.new

```dart
const _DiagnosticsOptInCard()
```

**Identita:** `SYMBOL-9e1c32ba7397af39`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 491–491. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vytvoří konstantní obal diagnostického opt-in.

**Vstupy a jednotky:** Žádné explicitní argumenty.

**Výstup:** Instance _DiagnosticsOptInCard.

**Postup a rozhodnutí:** Prázdný const konstruktor.

**Vedlejší účinky:** Bez uložení či spuštění dotazu.

**Chyby a meze:** Nezaručuje registraci repository; bez něj se tělo skryje.

**Volající a návaznosti:** SummaryStep builder.

**Životní cyklus a platnost:** Konstantní widget může být znovu použit bez nového State.

<a id="symbol-8dfb33fd22da512a"></a>

## _DiagnosticsOptInCard.createState

```dart
State<_DiagnosticsOptInCard> createState()
```

**Identita:** `SYMBOL-8dfb33fd22da512a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 493–494. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vytvoří stav nabídky automatických technických hlášení.

**Vstupy a jednotky:** Bez explicitních parametrů.

**Výstup:** `State<_DiagnosticsOptInCard>` typu _DiagnosticsOptInCardState.

**Postup a rozhodnutí:** Vrátí novou instanci s výchozím granted=false/busy=false.

**Vedlejší účinky:** Ustaví lokální stav; načtení provede initState.

**Chyby a meze:** Výchozí false je lokální stav do načtení, nikoli výsledek nového serverového revoke.

**Volající a návaznosti:** Flutter lifecycle diagnostické karty.

**Životní cyklus a platnost:** Zánik State nezruší již odeslaný grant/revoke.

<a id="symbol-27ea60275dbc9d97"></a>

## _DiagnosticsOptInCardState

```dart
class _DiagnosticsOptInCardState extends State<_DiagnosticsOptInCard>
```

**Identita:** `SYMBOL-27ea60275dbc9d97`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 497–597. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vlastní místní zobrazení a optimistické přepínání analytics_diagnostics.

**Vstupy a jednotky:** _purpose konstanta, granted/busy a registrovaný ConsentsRepository.

**Výstup:** UI karty a asynchronní grant/revoke daného účelu.

**Postup a rozhodnutí:** Init best-effort načte stav, build skryje bez repository; toggle uloží předchozí stav, okamžitě přepne a následně provede request.

**Vedlejší účinky:** Souhlas na serveru, best-effort cache/purge přes repository, UI a logy.

**Chyby a meze:** Není společná transakce UI/server/cache. První load může závodit s toggle; dokončení wizardu na práci karty nečeká.

**Volající a návaznosti:** SummaryStep a ConsentsRepository.

**Životní cyklus a platnost:** Busy omezuje toggle, nikoli počáteční loader nebo shell navigaci; chybí generation/cancel.

<a id="symbol-2974a2986cf5fb85"></a>

## _DiagnosticsOptInCardState.initState

```dart
void initState()
```

**Identita:** `SYMBOL-2974a2986cf5fb85`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 503–507. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Zahájí best-effort zjištění dříve udělené diagnostiky.

**Vstupy a jednotky:** Implicitní registry getIt a State.

**Výstup:** void; Future _loadCurrentState se neawaituje.

**Postup a rozhodnutí:** super.initState, následně zavolá _loadCurrentState.

**Vedlejší účinky:** Případný serverový GET a zrcadlení souhlasů repository.

**Chyby a meze:** Karta zatím zůstává false a není zvláštní loading/busy stav pro počáteční dotaz.

**Volající a návaznosti:** Flutter při vytvoření diagnostického State.

**Životní cyklus a platnost:** Člověk může přepínač změnit před doběhem původního načtení.

<a id="symbol-61264d54dca69e31"></a>

## _DiagnosticsOptInCardState._loadCurrentState

```dart
Future<void> _loadCurrentState()
```

**Identita:** `SYMBOL-61264d54dca69e31`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 509–520. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Načte současný udělený stav analytics_diagnostics bez blokace průvodce.

**Vstupy a jednotky:** Registrované ConsentsRepository a jeho getGrantedMap.

**Výstup:** `Future<void>`; mounted true nastaví granted na přesné map[purpose]==true.

**Postup a rozhodnutí:** Bez repo vrátí; jinak await map, mounted kontrola a setState. Výjimka pouze loguje.

**Vedlejší účinky:** GET a repository mirror cache pro diagnostiku i crash stav; lokální překreslení.

**Chyby a meze:** Chyba zachová dosavadní stav, nepovinný souhlas se nově neuděluje. Není koordinováno s _busy ani pozdějším toggle, odpověď může přepsat novou lokální volbu.

**Volající a návaznosti:** initState diagnostické karty.

**Životní cyklus a platnost:** Jednorázový load při mountu bez request generation či vlastního timeoutu.

<a id="symbol-f0a1bcac65735a67"></a>

## _DiagnosticsOptInCardState._loadCurrentState.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-f0a1bcac65735a67`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 516–516. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.diagnostics.loaded.state`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Přenese serverovou mapu do místního diagnostického přepínače.

**Vstupy a jednotky:** Uzavírá mapu a _purpose analytics_diagnostics.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _granted = map[_purpose] == true.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Nehlídá busy ani mezitím změněnou volbu; chybějící položka se zobrazuje false.

**Volající a návaznosti:** _loadCurrentState po mounted kontrole.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-714792f4ca51fabb"></a>

## _DiagnosticsOptInCardState._toggle

```dart
Future<void> _toggle(bool value)
```

**Identita:** `SYMBOL-714792f4ca51fabb`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 522–559. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Optimisticky změní diagnostický souhlas a při chybě vrátí zobrazení.

**Vstupy a jednotky:** value:bool; previous granted, busy, locale languageCode z contextu před await, ConsentsRepository.

**Výstup:** `Future<void>`; po pokusu busy=false pokud mounted; úspěch ponechá vybranou hodnotu.

**Postup a rozhodnutí:** Při busy nebo chybějícím repo končí. Zapne lokální hodnotu+busy; při true načte verzi a grant, při false revoke. Catch log+revert+český snackbar; finally vypne busy.

**Vedlejší účinky:** Síťový souhlas/revoke, repository best-effort zrcadla a purge, UI a chybový snackbar.

**Chyby a meze:** Rollback je jen místní zobrazení, ne transakční vrácení už provedené serverové operace. Nepředává text_hash ani nepřekontroluje serverový stav po úspěchu.

**Volající a návaznosti:** SwitchListTile.onChanged v diagnostickém build; verzeSouhlasuVPruvodci a repository.

**Životní cyklus a platnost:** Jedno toggle současně; shell dokončení ani původní load busy nerespektují. Výsledek po zániku UI může dál ovlivnit server/cache, mounted chrání jen UI.

<a id="symbol-14c68f85ab866f72"></a>

## _DiagnosticsOptInCardState._toggle.@setState:1

```dart
void Function()
```

**Identita:** `SYMBOL-14c68f85ab866f72`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 527–530. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.diagnostics.toggle.optimistic`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Okamžitě zobrazí zvolený souhlas a zakáže další toggle.

**Vstupy a jednotky:** Uzavírá value bool.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Nastaví _granted=value a _busy=true.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Optimistická změna ještě není serverové potvrzení; shell navigaci neblokuje.

**Volající a návaznosti:** _toggle před síťovým požadavkem.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-272cdb86c28a5e3a"></a>

## _DiagnosticsOptInCardState._toggle.@setState:2

```dart
void Function()
```

**Identita:** `SYMBOL-272cdb86c28a5e3a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 546–546. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.diagnostics.toggle.reverted`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Po chybě vrátí lokální přepínač na dřívější stav.

**Vstupy a jednotky:** Uzavírá previous bool zachycený před toggle.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _granted=previous.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Vrácení UI není rollback serveru, cache ani účinků už provedeného requestu.

**Volající a návaznosti:** _toggle catch při mounted, před snackbar.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-a3f322b6ce55528a"></a>

## _DiagnosticsOptInCardState._toggle.@setState:3

```dart
void Function()
```

**Identita:** `SYMBOL-a3f322b6ce55528a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 557–557. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Událost:** `summary.diagnostics.toggle.finished`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Uvolní místní přepínač po ukončení pokusu.

**Vstupy a jednotky:** Uzavírá _busy a State.

**Výstup:** void; hodnotu nevypočítává ani nevrací volajícímu.

**Postup a rozhodnutí:** Přiřadí _busy=false.

**Vedlejší účinky:** Mění uvedená pole v setState; sama neposílá nový GET/PUT.

**Chyby a meze:** Closure nemá vlastní catch. Uvolnění neznamená úspěch serveru ani čisté provedení všech repository zrcadel.

**Volající a návaznosti:** _toggle finally pouze při mounted.

**Životní cyklus a platnost:** Synchronní setState closure; mounted rozhoduje její konkrétní rodič, nikoli closure sama.

<a id="symbol-805650989a5381c5"></a>

## _DiagnosticsOptInCardState.build

```dart
Widget build(BuildContext context)
```

**Identita:** `SYMBOL-805650989a5381c5`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/steps/summary_step.dart`, řádky 561–596. **SHA-256:** `3efcf90bbb3f894d67fa713ab96e18905895ad942e682028c26134756ff8c55e`.

**Účel:** Vykreslí dobrovolný přepínač automatické technické diagnostiky.

**Vstupy a jednotky:** Registrace ConsentsRepository, theme, _granted a _busy.

**Výstup:** Bez repo shrink, jinak Card s českými texty a SwitchListTile.

**Postup a rozhodnutí:** Zobrazí Pomoct s laděním aplikace, popis technických hlášení a možnost pozdější změny. Busy přepínač zakáže, jinak onChanged deleguje _toggle.

**Vedlejší účinky:** Render nic neuděluje; interakce může provést grant/revoke.

**Chyby a meze:** Texty jsou hardcoded česky i při jiném locale. Popisek Žádné glykémie/jídla/dávky není nezávislá kontrola skutečného telemetrického payloadu; detail má vlastní dokumentaci.

**Volající a návaznosti:** Flutter diagnostické karty ve Shrnutí.

**Životní cyklus a platnost:** Default není předzaškrtnutý; již dříve udělený stav může být načten jako true. Karta neblokuje Další ani Dokončit teď.

<a id="symbol-293380551025c74a"></a>

## UdajShrnuti

```dart
class UdajShrnuti<T>
```

**Identita:** `SYMBOL-293380551025c74a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 19–30. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Účel:** Nese jednu hodnotu dalších kroků pro Shrnutí a odlišuje „nevyplněno“ od „nezjištěno“.

**Vstupy a jednotky:** Generický typ T; pole hodnota:T? a znamo:bool.

**Výstup:** Neměnný objekt (@immutable) vytvořený jedním ze dvou pojmenovaných konstruktorů.

**Postup a rozhodnutí:** znamo=true s hodnotou null znamená vědomě nevyplněný údaj; znamo=false (hodnota vždy null) znamená, že zjištění selhalo.

**Vedlejší účinky:** Žádné; čistý datový nosič.

**Chyby a meze:** Typ sám nerozlišuje druh chyby ani její čas; nula nebo prázdný seznam se mění na null až ve volajícím loaderu.

**Volající a návaznosti:** _zjisti vytváří instance; _DalsiUdajeRadkyState._text je čte.

**Životní cyklus a platnost:** Jednorázový výsledek jednoho načtení; neaktualizuje se. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-49f362ac815401e8"></a>

## UdajShrnuti.znamo

```dart
const UdajShrnuti.znamo(this.hodnota) : znamo = true
```

**Identita:** `SYMBOL-49f362ac815401e8`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 22–22. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Účel:** Vytvoří údaj, který se podařilo zjistit.

**Vstupy a jednotky:** hodnota:T? (null = vědomě nevyplněno).

**Výstup:** UdajShrnuti se znamo=true.

**Postup a rozhodnutí:** Konstantní konstruktor uloží hodnotu a v inicializátoru nastaví znamo=true.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nekontroluje rozsah ani jednotku hodnoty.

**Volající a návaznosti:** _zjisti po úspěšném await f().

**Životní cyklus a platnost:** Konstantní. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-bac740b5cd75af5a"></a>

## UdajShrnuti.nezjisteno

```dart
const UdajShrnuti.nezjisteno() : hodnota = null, znamo = false
```

**Identita:** `SYMBOL-bac740b5cd75af5a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 23–25. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Účel:** Vytvoří údaj, jehož zjištění selhalo.

**Vstupy a jednotky:** Bez parametrů.

**Výstup:** UdajShrnuti s hodnota=null a znamo=false.

**Postup a rozhodnutí:** Inicializátor nastaví obě pole pevně.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neuchovává výjimku; ta je jen v ladicím logu volajícího.

**Volající a návaznosti:** _zjisti v catch větvi.

**Životní cyklus a platnost:** Konstantní. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-4a37ef9db2c34a2f"></a>

## DalsiUdajeShrnuti

```dart
class DalsiUdajeShrnuti
```

**Identita:** `SYMBOL-4a37ef9db2c34a2f`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 32–57. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Účel:** Sdruží pět údajů dalších kroků průvodce zobrazovaných ve Shrnutí.

**Vstupy a jednotky:** isfMmol:`UdajShrnuti<double>` (ruční ISF v mmol/L na 1 U), polozkyHypo:`UdajShrnuti<List<String>>`, pocetZasob:`UdajShrnuti<int>`, terminKontroly:`UdajShrnuti<DateTime>`, nositelne:`UdajShrnuti<List<String>>`.

**Výstup:** Neměnný objekt s pěti povinnými poli.

**Postup a rozhodnutí:** Pouze přenáší výsledky; každé pole má vlastní stav znamo/hodnota.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neobsahuje čas zjištění ani zdroj (server/místní cache); ISF je vždy v mmol/L/U bez ohledu na zobrazovací jednotku.

**Volající a návaznosti:** nactiDalsiUdajeShrnuti jej vrací; _DalsiUdajeRadkyState jej drží v _udaje.

**Životní cyklus a platnost:** Vzniká jednou při otevření Shrnutí. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-caeda446b8889c01"></a>

## DalsiUdajeShrnuti.new

```dart
const DalsiUdajeShrnuti({required this.isfMmol, required this.polozkyHypo, required this.pocetZasob, required this.terminKontroly, required this.nositelne})
```

**Identita:** `SYMBOL-caeda446b8889c01`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 35–41. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Účel:** Vytvoří souhrn pěti údajů.

**Vstupy a jednotky:** Pět povinných pojmenovaných parametrů UdajShrnuti.

**Výstup:** Konstantní instance DalsiUdajeShrnuti.

**Postup a rozhodnutí:** Přiřadí parametry do final polí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez validace; null hodnoty uvnitř UdajShrnuti jsou dovolené.

**Volající a návaznosti:** nactiDalsiUdajeShrnuti; widget testy přes vložený loader.

**Životní cyklus a platnost:** Konstantní. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-5381c53d495bdeb9"></a>

## _zjisti

```dart
Future<UdajShrnuti<T>> _zjisti<T>(Future<T?> Function() f)
```

**Identita:** `SYMBOL-5381c53d495bdeb9`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 62–69. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Účel:** Zjistí jeden údaj Shrnutí tak, aby jeho chyba neshodila ostatní.

**Vstupy a jednotky:** f:`Future<T?>` Function() — dotaz na jeden zdroj.

**Výstup:** `Future<UdajShrnuti<T>>`: znamo s výsledkem f (i null), nebo nezjisteno.

**Postup a rozhodnutí:** try await f() → UdajShrnuti.znamo; jakákoli výjimka → debugPrint a UdajShrnuti.nezjisteno().

**Vedlejší účinky:** Ladicí log; vlastní dotaz a jeho účinky provádí f.

**Chyby a meze:** Nemá timeout ani opakování; dlouho visící f zdrží celý sekvenční loader. Nerozlišuje offline, chybu serveru a chybějící registraci služby.

**Volající a návaznosti:** nactiDalsiUdajeShrnuti pětkrát za sebou.

**Životní cyklus a platnost:** Jedno volání = jeden pokus. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-04273da0d58f5a76"></a>

## nactiDalsiUdajeShrnuti

```dart
Future<DalsiUdajeShrnuti> nactiDalsiUdajeShrnuti()
```

**Identita:** `SYMBOL-04273da0d58f5a76`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 71–122. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Účel:** Produkčně načte ISF, léčbu hypoglykémie, zásoby, termín kontroly a používané hodinky pro Shrnutí.

**Vstupy a jednotky:** Bez parametrů; čte ProfileRepository, RescueCatalogService, SuppliesRepository, UserSettingsService a WearableIntentCache přes getIt nebo singleton.

**Výstup:** `Future<DalsiUdajeShrnuti>` s pěti nezávislými výsledky.

**Postup a rozhodnutí:** Pět kroků postupně (await za sebou), každý přes _zjisti: ISF z profilu (num>0, jinak null), názvy položek katalogu hypo (prázdný název → popis jednotky; prázdný seznam → null), počet zásob (0 → null), termín příští kontroly, záměr „používám“ u Garmin/Oura/Health Connect (žádný → null; bez cache → nezjištěno).

**Vedlejší účinky:** GET profilu a GET seznamu zásob na server; čtení místních úložišť. Nic neukládá a nic nepočítá; výpočet dávky ani ISF se nemění. Čtení katalogu hypo může jako dřív smazat cizí místní katalog jiného účtu (RescueCatalogService._readList).

**Chyby a meze:** Neregistrovaná služba nebo výjimka dává u daného údaje „nezjištěno“. Katalog hypo a termín se čtou jen z místní cache/úložiště, proto prázdná cache vypadá jako „nevyplněno“. Bez vlastního timeoutu.

**Volající a návaznosti:** Výchozí loader _DalsiUdajeRadky ve SummaryStep (dalsiLoader ?? nactiDalsiUdajeShrnuti).

**Životní cyklus a platnost:** Volá se jednou při vložení řádků do stromu; návrat na krok jej bez nového State nespouští. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-584f0e6b4849df73"></a>

## nactiDalsiUdajeShrnuti.@_zjisti:1

```dart
Future<double?> Function()
```

**Identita:** `SYMBOL-584f0e6b4849df73`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 73–80. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Událost:** `summary.extra.isf.read`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zjistí ruční ISF ze serverového profilu.

**Vstupy a jednotky:** `getIt<ProfileRepository>().getProfile`(); klíč isf_manual.

**Výstup:** `Future<double?>`: kladné num jako double, jinak null.

**Postup a rozhodnutí:** Bez registrace repository vyhodí StateError; jinak GET profilu, isf_manual musí být num>0.

**Vedlejší účinky:** GET /api/v1/profile; nic nezapisuje.

**Chyby a meze:** Nula, záporné číslo i chybějící klíč se ukážou jako „nevyplněno“; meze 0,5–10 nekontroluje; chyba sítě → nezjištěno.

**Volající a návaznosti:** nactiDalsiUdajeShrnuti přes _zjisti.

**Životní cyklus a platnost:** Jednorázové čtení. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-318651e95687129b"></a>

## nactiDalsiUdajeShrnuti.@_zjisti:2

```dart
Future<List<String>?> Function()
```

**Identita:** `SYMBOL-318651e95687129b`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 81–90. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Událost:** `summary.extra.rescue.read`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zjistí položky „Čím léčím hypoglykémii“.

**Vstupy a jednotky:** `getIt<RescueCatalogService>().items`() — místní cache katalogu.

**Výstup:** `Future<List<String>?>`: názvy položek (prázdný name → unitLabel), prázdný seznam → null.

**Postup a rozhodnutí:** Bez registrace služby StateError; jinak převod položek na texty v uloženém pořadí.

**Vedlejší účinky:** Čtení místní cache; items() nečeká na síť. Při cizím vlastníkovi cache ji služba smaže a vrátí prázdný seznam.

**Chyby a meze:** Nenačtená nebo smazaná cache dá „nevyplněno“, i když server katalog má. Gramáže ani výchozí položka se nezobrazují.

**Volající a návaznosti:** nactiDalsiUdajeShrnuti přes _zjisti.

**Životní cyklus a platnost:** Jednorázové čtení. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-79a556387fc1fed9"></a>

## nactiDalsiUdajeShrnuti.@_zjisti:3

```dart
Future<int?> Function()
```

**Identita:** `SYMBOL-79a556387fc1fed9`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 91–97. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Událost:** `summary.extra.supplies.read`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zjistí počet položek v Zásobách.

**Vstupy a jednotky:** `getIt<SuppliesRepository>().list`().

**Výstup:** `Future<int?>`: počet položek, 0 → null.

**Postup a rozhodnutí:** Bez registrace StateError; jinak délka seznamu ze serveru.

**Vedlejší účinky:** GET seznamu zásob; nic nezapisuje.

**Chyby a meze:** Nepočítá množství ani propadlé položky; chyba sítě → nezjištěno.

**Volající a návaznosti:** nactiDalsiUdajeShrnuti přes _zjisti.

**Životní cyklus a platnost:** Jednorázové čtení. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-1a3b4e69ca3b1032"></a>

## nactiDalsiUdajeShrnuti.@_zjisti:4

```dart
Future<DateTime?> Function()
```

**Identita:** `SYMBOL-1a3b4e69ca3b1032`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 98–103. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Událost:** `summary.extra.appointment.read`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zjistí termín příští kontroly u lékaře.

**Vstupy a jednotky:** `getIt<UserSettingsService>().getNextAppointmentAt`() — místní zabezpečené úložiště.

**Výstup:** `Future<DateTime?>`; žádný nebo nečitelný údaj → null.

**Postup a rozhodnutí:** Bez registrace StateError; jinak vrátí uložený čas v milisekundách převedený na DateTime.

**Vedlejší účinky:** Čtení místního úložiště; nic nezapisuje ani nestahuje.

**Chyby a meze:** Proběhlý termín se nevylučuje; serverová hodnota se zde nečte.

**Volající a návaznosti:** nactiDalsiUdajeShrnuti přes _zjisti.

**Životní cyklus a platnost:** Jednorázové čtení. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-a923b9fc7cb91ae6"></a>

## nactiDalsiUdajeShrnuti.@_zjisti:5

```dart
Future<List<String>?> Function()
```

**Identita:** `SYMBOL-a923b9fc7cb91ae6`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/shrnuti_dalsi_udaje.dart`, řádky 104–114. **SHA-256:** `afce8d96f1ee6d84f680ef422726c442b9741802f36b37c672150691779fdd4d`.

**Událost:** `summary.extra.wearables.read`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Zjistí, které hodinky nebo prsten uživatel označil jako používané.

**Vstupy a jednotky:** WearableIntentCache.instance po reload(force: true); klíče garmin, oura, health_connect.

**Výstup:** `Future<List<String>?>`: popisky Garmin/Oura/Health Connect se záměrem use; žádný → null.

**Postup a rozhodnutí:** Obnoví paměťovou cache z místních preferences; bez cache vyhodí StateError (→ nezjištěno); jinak vybere záměry use.

**Vedlejší účinky:** Obnova paměťové cache z prefs; síť ani server se nevolají.

**Chyby a meze:** Ukazuje záměr, ne připojení nebo oprávnění; nedotčené volby i „Nic z toho“ dávají „nevyplněno“.

**Volající a návaznosti:** nactiDalsiUdajeShrnuti přes _zjisti.

**Životní cyklus a platnost:** Jednorázové čtení. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-14605e0a74e2e8ed"></a>

## loadWizardSetupStatus

```dart
Future<WizardSetupStatus> loadWizardSetupStatus(String sensorType)
```

**Identita:** `SYMBOL-14605e0a74e2e8ed`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart`, řádky 94–133. **SHA-256:** `5891b1593570400a56571be6016d68755ab546327b1ea29b93ace3b9283a1b4f`.

**Účel:** Produkčně zjistí stav pro checklist Shrnutí: připojení senzoru, upozornění, běh na pozadí, ruční ICR a Nerušit.

**Vstupy a jednotky:** sensorType:String ze stavu průvodce.

**Výstup:** `Future<WizardSetupStatus>`; každý příznak true/false/null (null = nevíme).

**Postup a rozhodnutí:** Postupně: zjistiPripojeniCgm(sensorType); _probe pro oprávnění notifikací, výjimku z optimalizace baterie a _icrPresent; AlarmDndService.refresh().activeOrUnknown v try/catch.

**Vedlejší účinky:** AlarmDndService.refresh může založit alarmový kanál s obejitím Nerušit, je-li oprávnění uděleno, a dorovná provozní tep; GET profilu pro ICR.

**Chyby a meze:** Chyba jednotlivého dotazu dá null, ne varování. Kladné připojení Dexcomu může vycházet z trvalého příznaku. ICR testuje jen num > 0.

**Volající a návaznosti:** _SummaryChecklistState._load jako výchozí loader.

**Životní cyklus a platnost:** Výsledek se neobnovuje sám. Ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v kódu repozitáře je část pro senzor vytažena do zjistiPripojeniCgm se stejným pravidlem, jaké mělo starší APK 1.41.0+55 uvnitř této funkce.

<a id="symbol-c924268fb120f327"></a>

## zjistiPripojeniCgm

```dart
Future<bool?> zjistiPripojeniCgm(String sensorType)
```

**Identita:** `SYMBOL-c924268fb120f327`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart`, řádky 135–155. **SHA-256:** `5891b1593570400a56571be6016d68755ab546327b1ea29b93ace3b9283a1b4f`.

**Účel:** Zjistí, zda je zvolený senzor připojený, stejně pro Shrnutí i Co teď?.

**Vstupy a jednotky:** sensorType: dexcom, libre2 nebo typ Syai z průvodce; jiné hodnoty včetně none.

**Výstup:** `Future<bool?>`: true připojeno, false nepřipojeno, null nevíme nebo senzor nezvolen.

**Postup a rozhodnutí:** Jiný typ než tři podporované → null. Jinak _probe: _sourceConnected (Dexcom trvalý příznak nebo služba; LibreLinkUp přihlášení a spojení; Syai zapnuto a živé) → true; jinak true jen při čerstvé hodnotě z defaultWizardCgmProbe; výjimka → null.

**Vedlejší účinky:** Čtení služeb, prefs (u Syai reload) a poslední hodnoty; nic nezapisuje.

**Chyby a meze:** True není důkaz alarmové cesty; čerstvost hodnoty určuje kWizardCgmFreshness. Nepodporovaný typ se tváří jako „nevíme“.

**Volající a návaznosti:** loadWizardSetupStatus; WhatsNextStep.zjistiPripojeni → _CoTedObsahState._zjisti.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

<a id="symbol-745d46ddf0d3893a"></a>

## zjistiPripojeniCgm.@_probe:1

```dart
Future<bool> Function()
```

**Identita:** `SYMBOL-745d46ddf0d3893a`. **Zdroj:** `mobile/lib/presentation/pages/wizard/v2/wizard_setup_status.dart`, řádky 147–154. **SHA-256:** `5891b1593570400a56571be6016d68755ab546327b1ea29b93ace3b9283a1b4f`.

**Událost:** `wizard.cgmConnection.probe`; role je odvozena z těla a návaznosti, pořadový suffix zůstává pouze původním jménem.

**Účel:** Provede vlastní zkoušku připojení pro _probe.

**Vstupy a jednotky:** Uzavřené sensorType.

**Výstup:** `Future<bool>`.

**Postup a rozhodnutí:** await _sourceConnected → true; jinak await defaultWizardCgmProbe() != null.

**Vedlejší účinky:** Čtení stavu služeb a poslední hodnoty.

**Chyby a meze:** Výjimku převede na null až _probe.

**Volající a návaznosti:** zjistiPripojeniCgm.

**Životní cyklus a platnost:** Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.
