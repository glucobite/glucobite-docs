# Reference stavových textů, velikosti písma a konce průvodce

[Samostatná reference uvítacího rámce, jazyka a stavových podkladů](pruvodce-uvitani-jazyk-a-stav.md) propojuje další části stejných zdrojů. Zdejší individuální popisy návratového pruhu a těla uvítání zůstávají zachované.

[Reference](../README.md) · [Význam stavů a voleb](../../technika/pruvodce-a-stavove-texty.md)

Všech sedm definic posledního kroku průvodce, dvě nové rozhodovací funkce a dva helpery exportu. Celý ExportPage tato stránka nepokrývá; oba jeho helpery jsou vymezený přezkum. Šest změněných starších karet zůstává v původních referencích se současným výkladem.

Ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře (`1d4fc0e26`, poprvé ve vydaném APK 1.42.0+56; ve starším APK 1.41.0+55 ještě ne) poslední krok zjišťuje připojení zvoleného senzoru a uvítání průvodce má pruh pro již nastavený účet. Přibylo proto osm definic obsahu `_CoTedObsah` a modul `welcome_step.dart` s jedenácti kartami (`WelcomeStep.build` s prvním výkladem). Tři karty kroku Co dál mají současný výklad, čtyři jen nové řádky. [Změny run5](../../zmeny/vydani.md#run5-nenasazeno).


**Současná platnost dotčených částí:** MainScaffold, FabAkceSheet a oba U8/U10 testové zdroje porovnány podle celých AST23. října. Devět inline obsluh se přesunulo do společné factory a čtyř obsluh rámce; jejich historické odkazy níže vedou na současný význam. Starší širší sady se neopakovaly. [29 nových kontrol a přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-fab-definice-20261023). Další moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `mobile/lib/presentation/pages/health/health_hub_page.dart`

<a id="symbol-877d8d17ec5ea5dd"></a>
### `nepripojenoUzivatelPouziva`

**ID:** `SYMBOL-877d8d17ec5ea5dd` · **Umístění:** `mobile/lib/presentation/pages/health/health_hub_page.dart:32`

```dart
bool nepripojenoUzivatelPouziva(DataSource s)
```

Rozhodne, zda lze nepřipojený zdroj popsat jako uživatelem používaný.

**Vstupy, výsledek, účinky a meze:** Vrací s.intent==DataSourceIntent.use. Null, dontUse i pause znamenají false. Nečte connected, state, čas ani přenosy. Volá jej pouze příslušná větev _statusFor; skutečné připojení ani záměr nemění. Původní model neznámou drátovou hodnotu převede na null, takže nový neznámý záměr se nepovažuje za use.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md), [nabídka akcí](../../technika/nabidka-akci.md), [zdravotní zdroje](../../technika/wearable-zdroje.md) a [návod reportu](../../uzivatel/report-a-sdileni.md). [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).

## Modul `mobile/lib/presentation/widgets/fab_akce_sheet.dart`

<a id="symbol-eeebb9b824cb589f"></a>
### `velkePismo`

**ID:** `SYMBOL-eeebb9b824cb589f` · **Umístění:** `mobile/lib/presentation/widgets/fab_akce_sheet.dart:24`

```dart
bool velkePismo(BuildContext context)
```

Vybere svislé rozložení běžných dlaždic podle škálování textu.

**Vstupy, výsledek, účinky a meze:** Získá MediaQuery.textScalerOf(context), vyhodnotí scale(10) a porovná s16 včetně. Pro lineární škálu jde o hranici 1,6; při nelineárním škálování rozhoduje právě vzorek 10, nikoli obecný procentní přepínač telefonu. Funkce nic nezapisuje. _radek ji volá až po větvi jediné široké dlaždice. Řízený nosič ověřuje hranici a argument 10, ne skutečný Flutter TextScaler či rozměry obrazovky.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md), [nabídka akcí](../../technika/nabidka-akci.md), [zdravotní zdroje](../../technika/wearable-zdroje.md) a [návod reportu](../../uzivatel/report-a-sdileni.md). [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).

## Modul `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart`

<a id="symbol-65791f74ae714877"></a>
### `WhatsNextStep`

**ID:** `SYMBOL-65791f74ae714877` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:13`

```dart
class WhatsNextStep extends WizardStep
```

Poslední orientační krok průvodce „Co teď?“.

**Vstupy, výsledek, účinky a meze:** Vstupy: Živý WizardCubit.state; statický hák zjistiPripojeni (výchozí zjistiPripojeniCgm). Výsledek: WizardStep id whats_next, optional=true; obsah _CoTedObsah se čtyřmi řádky. Postup: build předá sledovaný stav do _CoTedObsah, který první řádek volí podle volby senzoru a zjištěného připojení. Účinky: Krok nic neukládá a průvodce nedokončuje (Hotovo vlastní shell). Ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v kódu repozitáře obsah při otevření čte stav připojení senzoru; komentář třídy „nic nečte“ tím neplatí. Meze: Zjištění připojení není zkouška čerstvých dat ani alarmů; „nevíme“ ponechá původní text. Volající: buildWizardV2Steps jako poslední krok. Platnost: Ve starším APK 1.41.0+55 vychází text jen z volby. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-3495f5e802947364"></a>
### `WhatsNextStep.new`

**ID:** `SYMBOL-3495f5e802947364` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:23`

```dart
const WhatsNextStep()
```

Vytvoří bezstavový objekt posledního kroku.

**Vstupy, výsledek, účinky a meze:** Konstantní konstruktor bez vlastních parametrů nebo účinků. Nastavení nečte při konstrukci; build získá stav z kontextu.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md), [nabídka akcí](../../technika/nabidka-akci.md), [zdravotní zdroje](../../technika/wearable-zdroje.md) a [návod reportu](../../uzivatel/report-a-sdileni.md). [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).

<a id="symbol-61c45d52eb91b573"></a>
### `WhatsNextStep.id`

**ID:** `SYMBOL-61c45d52eb91b573` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:25`

```dart
String get id
```

Vrací stabilní označení kroku.

**Vstupy, výsledek, účinky a meze:** Řetězec whats_next slouží řízení a obnově průvodce. Není překladem viditelného nadpisu a závisí na něm navigační identita kroku.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md), [nabídka akcí](../../technika/nabidka-akci.md), [zdravotní zdroje](../../technika/wearable-zdroje.md) a [návod reportu](../../uzivatel/report-a-sdileni.md). [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).

<a id="symbol-9fe1f79d8e869d59"></a>
### `WhatsNextStep.optional`

**ID:** `SYMBOL-9fe1f79d8e869d59` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:28`

```dart
bool get optional
```

Označí orientační krok jako nevyžadující vstupní údaje.

**Vstupy, výsledek, účinky a meze:** Vrací true; nevytváří samostatnou validaci ani ukládání. Jako poslední krok se řídí dokončením shellu, takže optional samo neznamená další tlačítko Dokončit teď na této stránce.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md), [nabídka akcí](../../technika/nabidka-akci.md), [zdravotní zdroje](../../technika/wearable-zdroje.md) a [návod reportu](../../uzivatel/report-a-sdileni.md). [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).

<a id="symbol-dc26e9eb34d758dc"></a>
### `WhatsNextStep.title`

**ID:** `SYMBOL-dc26e9eb34d758dc` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:33`

```dart
String title(BuildContext context)
```

Získá lokalizovaný název kroku pro průvodce.

**Vstupy, výsledek, účinky a meze:** Vrací wizardV2NextTitle z AppLocalizations.of(context)!; chybějící lokalizace není touto metodou potlačena. Nečte údaje zařízení ani uživatele.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md), [nabídka akcí](../../technika/nabidka-akci.md), [zdravotní zdroje](../../technika/wearable-zdroje.md) a [návod reportu](../../uzivatel/report-a-sdileni.md). [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).

<a id="symbol-b91fb351298bb424"></a>
### `WhatsNextStep.radky`

**ID:** `SYMBOL-b91fb351298bb424` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:37`

```dart
static List<String> radky(AppLocalizations l10n, WizardState? stav, {bool? cgmPripojeno})
```

Vybere čtyři rady podle zvoleného senzoru, pera a zjištěného připojení.

**Vstupy, výsledek, účinky a meze:** Vstupy: l10n, stav:WizardState?, pojmenovaný cgmPripojeno:bool?. Výsledek: `List<String>` se čtyřmi texty. Postup: První řádek: sensorType=none → ruční glykémie přes plus; jinak cgmPripojeno==false → „Senzor zatím není připojený… Připojte ho v Menu → Senzor.“; jinak (true i null) → „do pár minut se objeví první glykémie“. Třetí řádek: penType=none → ruční dávky. Druhý a čtvrtý společné. Účinky: Žádné; čistá funkce. Meze: Volba bez senzoru má přednost před připojením. Null stav i null připojení dávají původní texty. Nevytváří novou volbu. Volající: _CoTedObsahState.build; testy. Platnost: Ve starším APK 1.41.0+55 funkce parametr cgmPripojeno nemá. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-240bb335baa89739"></a>
### `WhatsNextStep.build`

**ID:** `SYMBOL-240bb335baa89739` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:66`

```dart
Widget build(BuildContext context)
```

Předá sledovaný stav průvodce do obsahu kroku.

**Vstupy, výsledek, účinky a meze:** Vstupy: `context.watch<WizardCubit>().state`; bez Cubitu null. Výsledek: _CoTedObsah(stav: stav). Postup: Výjimku při získání Cubitu potlačí a použije null. Účinky: Žádné; zjišťování spouští až _CoTedObsahState. Meze: Null stav znamená původní texty a žádné zjišťování. Volající: Shell PageView. Platnost: Stav se sleduje, ale nový State _CoTedObsah při změně stavu nevzniká. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-1c43e68d9ee3533b"></a>
### `_CoTedObsah`

**ID:** `SYMBOL-1c43e68d9ee3533b` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:83`

```dart
class _CoTedObsah extends StatefulWidget
```

Obsah kroku Co teď? s jedním zjištěním připojení senzoru.

**Vstupy, výsledek, účinky a meze:** Vstupy: stav:WizardState?. Výsledek: StatefulWidget s _CoTedObsahState. Postup: Logika je ve State. Účinky: Žádné. Meze: Změnu stavu po vytvoření State nesleduje pro nové zjištění. Volající: WhatsNextStep.build. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-c3ecf0bbc323c2f5"></a>
### `_CoTedObsah.new`

**ID:** `SYMBOL-c3ecf0bbc323c2f5` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:85`

```dart
const _CoTedObsah({required this.stav})
```

Vytvoří obsah kroku.

**Vstupy, výsledek, účinky a meze:** Vstupy: Povinné stav. Výsledek: Konstantní instance. Postup: Přiřadí parametr. Účinky: Žádné. Meze: Bez validace. Volající: WhatsNextStep.build. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-72de75cfd2671787"></a>
### `_CoTedObsah.createState`

**ID:** `SYMBOL-72de75cfd2671787` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:89`

```dart
State<_CoTedObsah> createState()
```

Vytvoří stav obsahu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Bez parametrů. Výsledek: _CoTedObsahState. Postup: Flutter kontrakt. Účinky: Žádné. Meze: Žádné. Volající: Flutter. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-a76eff262bcdf19f"></a>
### `_CoTedObsahState`

**ID:** `SYMBOL-a76eff262bcdf19f` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:93`

```dart
class _CoTedObsahState extends State<_CoTedObsah>
```

Drží výsledek zjištění připojení a vykresluje čtyři řádky.

**Vstupy, výsledek, účinky a meze:** Vstupy: Pole _pripojeno:bool? (výchozí null). Výsledek: Column s ikonou, nadpisem, kartou Jak to funguje a čtyřmi ListTile. Postup: initState → _zjisti; build volá radky s cgmPripojeno=_pripojeno. Účinky: Jedno zjištění; setState. Meze: Do výsledku a při chybě zůstává původní text; výsledek false se ukáže až po dokončení zjištění. Volající: _CoTedObsah.createState. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-c28a0e313eb8a31b"></a>
### `_CoTedObsahState.initState`

**ID:** `SYMBOL-c28a0e313eb8a31b` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:96`

```dart
void initState()
```

Spustí jedno zjištění připojení.

**Vstupy, výsledek, účinky a meze:** Vstupy: Bez parametrů. Výsledek: void. Postup: super.initState() a unawaited(_zjisti()). Účinky: Asynchronní zjištění. Meze: Výjimky zachytí _zjisti. Volající: Flutter lifecycle. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-8dd25ead9724d1e7"></a>
### `_CoTedObsahState._zjisti`

**ID:** `SYMBOL-8dd25ead9724d1e7` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:102`

```dart
Future<void> _zjisti()
```

Zjistí, zda je zvolený senzor připojený.

**Vstupy, výsledek, účinky a meze:** Vstupy: widget.stav?.sensorType; WhatsNextStep.zjistiPripojeni. Výsledek: `Future<void>`; nenull výsledek uloží do _pripojeno. Postup: Bez stavu konec; jinak await zjistiPripojeni(typ); výjimka → debugPrint; mounted a v != null → setState. Účinky: Čtení stavu zdrojů (Dexcom, LibreLinkUp, Syai, poslední hodnota); nic nezapisuje. Meze: Pro none a jiné typy vrací zjištění null, takže se nic nemění. Bez opakování. Volající: initState. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-4f55604bd53bfade"></a>
### `_CoTedObsahState._zjisti.@setState:1`

**ID:** `SYMBOL-4f55604bd53bfade` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:111`

```dart
void Function()
```

Uloží výsledek zjištění.

**Vstupy, výsledek, účinky a meze:** Vstupy: Uzavřené v:bool. Výsledek: void. Postup: _pripojeno = v. Účinky: Překreslení prvního řádku. Meze: Bez vlastního catch. Volající: _zjisti. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-1da9e3918be89c6a"></a>
### `_CoTedObsahState.build`

**ID:** `SYMBOL-1da9e3918be89c6a` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/whats_next_step.dart:114`

```dart
Widget build(BuildContext context)
```

Vykreslí krok Co teď?.

**Vstupy, výsledek, účinky a meze:** Vstupy: widget.stav, _pripojeno, l10n a téma. Výsledek: Column: ikona rakety, wizardV2NextTitle, WizardHowItWorksCard a čtyři řádky s ikonami grafu, jídla, pera a nastavení. Postup: Texty z WhatsNextStep.radky(l10n, stav, cgmPripojeno: _pripojeno). Účinky: Žádné. Meze: Nemá vlastní tlačítko připojení ani dokončení. Volající: Flutter. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

## Modul `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart`

<a id="symbol-885f216f5b7acd48"></a>
### `WelcomeStep.build`

**ID:** `SYMBOL-885f216f5b7acd48` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:34`

```dart
Widget build(BuildContext context)
```

Vykreslí uvítání průvodce: ikonu, nadpis, pruh pro již nastavený účet, volbu jazyka a bezpečnostní rámec.

**Vstupy, výsledek, účinky a meze:** Vstupy: BuildContext s lokalizací a tématem; pro pruh ProfileRepository. Výsledek: Column: ikona, wizardV2WelcomeTitle, NavratUctuBanner, _LanguagePicker, karta Jak to funguje, karta Co aplikace nedělá a úvodní text. Postup: Statické složení; pruh NavratUctuBanner rozhoduje sám, zda se ukáže. Účinky: Build nic nezapisuje; mount pruhu spustí čtení profilu. Meze: Krok je povinný a vyplňovat nic nevyžaduje. Pruh nic nepřeskakuje. Volající: Shell PageView pro krok welcome (první v buildWizardV2Steps). Platnost: Pruh se ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v kódu repozitáře zobrazuje pod nadpisem; starší APK 1.41.0+55 ho nemá. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-ae2e891900fc238d"></a>
### `jeUcetUzNastaveny`

**ID:** `SYMBOL-ae2e891900fc238d` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:80`

```dart
bool jeUcetUzNastaveny(Map<String, dynamic>? profil)
```

Rozhodne, zda serverový profil vypadá jako účet, který už průvodcem prošel.

**Vstupy, výsledek, účinky a meze:** Vstupy: profil:`Map<String,dynamic>?` z GET /api/v1/profile; klíče target_low, target_high, icr, isf_manual, first_name. Výsledek: bool. Postup: null → false; target_low a target_high musí být num a high > low; potom true, pokud je vyplněné aspoň jedno z icr, isf_manual (num > 0) nebo first_name (neprázdný text po ořezu). Účinky: Žádné; čistá funkce. Meze: Server dává novému profilu výchozí cíl 3,9/10,0, takže podmínku cíle splní téměř každý profil a rozhoduje hlavně ICR, ISF nebo jméno. Jméno vyplněné jinde (např. v účtu) stačí, i když průvodce nikdy nebyl dokončen. Nekontroluje meze hodnot. Volající: _NavratUctuBannerState._nacti; testy (@visibleForTesting). Platnost: Ovlivňuje jen to, zda se zobrazí text. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-045fbd5ccb017cc5"></a>
### `jeUcetUzNastaveny.vyplneno`

**ID:** `SYMBOL-045fbd5ccb017cc5` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:97`

```dart
bool vyplneno(Object? v)
```

Řekne, zda je jedna hodnota profilu vyplněná.

**Vstupy, výsledek, účinky a meze:** Vstupy: v:Object?. Výsledek: bool: num > 0, nebo String s neprázdným obsahem po ořezu. Postup: Typová větev num / String; ostatní typy false. Účinky: Žádné. Meze: Nula a záporná čísla se berou jako nevyplněné. Volající: jeUcetUzNastaveny. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-a5ec1df73078035c"></a>
### `NavratUctuBanner`

**ID:** `SYMBOL-a5ec1df73078035c` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:104`

```dart
class NavratUctuBanner extends StatefulWidget
```

Pruh na uvítání pro účet, který už má nastavení ze serveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: Statický testovací hák nactiProfil (null = produkce). Výsledek: StatefulWidget s _NavratUctuBannerState. Postup: Logika je ve State. Účinky: Žádné. Meze: Statický hák je sdílený napříč instancemi (jen pro testy). Volající: WelcomeStep.build. Platnost: Text pruhu: účet je nastavený, hodnoty jsou předvyplněné ze serveru, stačí projít povinné kroky (senzor, upozornění, Nerušit, cílové rozmezí) a klepnout na „Dokončit teď“. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-b47c1feaf19a8125"></a>
### `NavratUctuBanner.new`

**ID:** `SYMBOL-b47c1feaf19a8125` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:106`

```dart
const NavratUctuBanner({super.key})
```

Vytvoří pruh.

**Vstupy, výsledek, účinky a meze:** Vstupy: Volitelný key. Výsledek: Konstantní instance. Postup: Předá key nadtřídě. Účinky: Žádné. Meze: Žádné. Volající: WelcomeStep.build (const). Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-7bbded55f28d4817"></a>
### `NavratUctuBanner.createState`

**ID:** `SYMBOL-7bbded55f28d4817` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:112`

```dart
State<NavratUctuBanner> createState()
```

Vytvoří stav pruhu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Bez parametrů. Výsledek: _NavratUctuBannerState. Postup: Flutter kontrakt. Účinky: Žádné. Meze: Žádné. Volající: Flutter. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-1300ef4dc6b49684"></a>
### `_NavratUctuBannerState`

**ID:** `SYMBOL-1300ef4dc6b49684` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:116`

```dart
class _NavratUctuBannerState extends State<NavratUctuBanner>
```

Jednou načte profil a podle něj pruh ukáže nebo skryje.

**Vstupy, výsledek, účinky a meze:** Vstupy: Pole _ukazat:bool (výchozí false). Výsledek: Prázdné místo, nebo barevný Container s textem run5WizardNavratUctu. Postup: initState → _nacti; build podle _ukazat. Účinky: Jeden GET profilu (timeout 8 s); setState. Meze: Chyba nebo timeout pruh nezobrazí a nic nehlásí (jde jen o radu). Volající: NavratUctuBanner.createState. Platnost: Nemá obnovu. Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-0648209f4e26809c"></a>
### `_NavratUctuBannerState.initState`

**ID:** `SYMBOL-0648209f4e26809c` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:119`

```dart
void initState()
```

Spustí načtení profilu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Bez parametrů. Výsledek: void. Postup: super.initState() a _nacti() bez await. Účinky: Asynchronní GET. Meze: Výjimky zachytí _nacti. Volající: Flutter lifecycle. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-3cd9b091d31beb22"></a>
### `_NavratUctuBannerState._nacti`

**ID:** `SYMBOL-3cd9b091d31beb22` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:125`

```dart
Future<void> _nacti()
```

Načte profil a rozhodne o zobrazení pruhu.

**Vstupy, výsledek, účinky a meze:** Vstupy: NavratUctuBanner.nactiProfil, jinak `getIt<ProfileRepository>().getProfile`() s timeoutem 8 s. Výsledek: `Future<void>`; případně _ukazat=true. Postup: Bez háku a bez registrace repository zůstane profil null. Výjimka → debugPrint. mounted a jeUcetUzNastaveny(profil) → setState. Účinky: GET /api/v1/profile; nic nezapisuje. Meze: Offline nebo chyba = pruh se neukáže. Neruší se při odchodu z kroku (jen mounted kontrola). Volající: initState. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-c69552ee35135868"></a>
### `_NavratUctuBannerState._nacti.@setState:1`

**ID:** `SYMBOL-c69552ee35135868` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:140`

```dart
void Function()
```

Zapne zobrazení pruhu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Bez parametrů. Výsledek: void. Postup: _ukazat = true. Účinky: Překreslení. Meze: Bez vlastního catch. Volající: _nacti při mounted a nastaveném účtu. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

<a id="symbol-16080cd9116ff6c4"></a>
### `_NavratUctuBannerState.build`

**ID:** `SYMBOL-16080cd9116ff6c4` · **Umístění:** `mobile/lib/presentation/pages/wizard/v2/steps/welcome_step.dart:144`

```dart
Widget build(BuildContext context)
```

Vykreslí pruh návratu účtu.

**Vstupy, výsledek, účinky a meze:** Vstupy: _ukazat, téma a lokalizace. Výsledek: SizedBox.shrink, nebo Padding s Containerem (klíč wizard_navrat_uctu) a textem run5WizardNavratUctu. Postup: Podle _ukazat; barvy primaryContainer/onPrimaryContainer. Účinky: Žádné. Meze: Pruh nemá tlačítko ani přeskočení; text vyjmenovává i kroky, které na některé platformě nejsou (upozornění a Nerušit jsou kroky pro Android). Volající: Flutter. Platnost: Platí pro vydaná APK od 1.46.0+60 (`2aef011b2`, včetně 1.46.2+62 nainstalovaného 17. 11. 2026, `7b0b6e029`) i současný kód repozitáře (`1d4fc0e26`); starší APK 1.41.0+55 (`e79978bc5`) tuto změnu neobsahuje.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md#co-ted-pripojeni-n15), [první nastavení](../../uzivatel/prvni-spusteni.md#navrat-uctu-n17), [Shrnutí](pruvodce-shrnuti.md) a [změny run5](../../zmeny/vydani.md#run5-nenasazeno).

## Modul `mobile/lib/presentation/pages/export/export_page.dart`

<a id="symbol-8811051224e22d39"></a>
### `radyPredReportem`

**ID:** `SYMBOL-8811051224e22d39` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:65`

```dart
({bool pero, bool garmin}) radyPredReportem({
  required String? penType,
  required int pocetPer,
  required Map<String, String> zamery,
})
```

Rozhodne o radě k peru a Garminu před vytvořením reportu.

**Vstupy, výsledek, účinky a meze:** Vrací record(pero,garmin). Pero je true při penType=null nebo libovolném řetězci odlišném od none, případně při pocetPer>0; jen none a žádné pero dává false. Garmin je true pouze při zamery[garmin]==use, ostatní zdroje se nezkoumají. Funkce nic nesynchronizuje ani neblokuje report. Volající null z getPenTypeRaw převádí na none; při výjimce celé přípravy ponechá obě rady true. Tato nuance volajícího je pouze zdrojově ověřená, samotný helper má 32 kombinovaných kontrol.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md), [nabídka akcí](../../technika/nabidka-akci.md), [zdravotní zdroje](../../technika/wearable-zdroje.md) a [návod reportu](../../uzivatel/report-a-sdileni.md). [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).

<a id="symbol-93cfe02d21cb2118"></a>
### `pocetDniCesky`

**ID:** `SYMBOL-93cfe02d21cb2118` · **Umístění:** `mobile/lib/presentation/pages/export/export_page.dart:83`

```dart
String pocetDniCesky(int n)
```

Vytvoří český počet dnů pro zbývající platnost odkazu.

**Vstupy, výsledek, účinky a meze:** Absolutní 1 použije den,2–4dny, ostatnídní; do textu zachová původní znaménko n. Nejde o obecný překladač a nepočítá čas. _popisPlatnosti jej používá ve větvi alespoň 48zbývajících hodin. Není odvozená ani prodloužená serverová platnost. Původní tělo ověřeno pro záporné, nulové i kladné vstupy včetně 21, které má dní.

**Souvislosti:** [Souvislosti voleb a textů](../../technika/pruvodce-a-stavove-texty.md), [nabídka akcí](../../technika/nabidka-akci.md), [zdravotní zdroje](../../technika/wearable-zdroje.md) a [návod reportu](../../uzivatel/report-a-sdileni.md). [Rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-drobne-ui).

Úplná obrazovka exportu má nyní [samostatnou referenci](export-obrazovka.md). Dvě zdejší karty rad a plurálu zůstávají dostupné pod původními kotvami; v součtech jde stále o stejné symboly.
