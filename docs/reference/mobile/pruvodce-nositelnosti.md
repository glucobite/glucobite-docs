# Nositelnosti v průvodci: úplná reference

[Jak krok použít](../../uzivatel/senzory-a-nositelnosti-v-pruvodci.md) · [Datový tok](../../technika/pruvodce-senzory-a-nositelnosti.md) · [Pole a role](pruvodce-senzory-nositelnosti-pole.md)

Vlastník: mobilní průvodce. Stav: celé vlastní zdroje a návaznosti přečtené, popis ze snímku 25. 10. 2026; aplikační běh ani nativní průchod neproveden. Identita každé jednotky zachovává původní inventuru. Prototyp odstraňuje dokumentační komentáře a anotace, původní raw podpis je uchován v pracovní evidenci.

## SYMBOL-0cbd91b6a06e7b2f

`WearablesStep` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 19–103.

```dart
class WearablesStep extends WizardStep
```

**Účel:** Zařadí volbu používaných nositelných zdrojů do nepovinné části průvodce.

**Vstupy:** Dědí WizardStep; vlastní parametry nemá.

**Výstup:** Krok wearables s optional=true a výchozím showFor=true.

**Postup:** Dodá lokalizovaný titulek a vytvoří _WearablesStepBody; samotná připojení se dělají mimo tento formulář.

**Vedlejší účinky:** Potomci mohou zapsat záměry GET/PUT /api/v1/data-sources.

**Chyby a meze:** Zaškrtnutí není udělení systémových oprávnění, vendor login ani důkaz doručených metrik.

**Volající a návaznosti:** buildWizardV2Steps jej řadí za AppointmentStep a před SummaryStep.

**Čas a souběh:** Krok neblokuje dokončení, síťové výsledky nejsou globální navigační brána.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-af9d3b54b2ad3d90

`WearablesStep.new` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 88–88.

```dart
const WearablesStep()
```

**Účel:** Vytvoří konstantní konfiguraci kroku nositelností.

**Vstupy:** Bez vlastních parametrů.

**Výstup:** Instance WearablesStep pro seznam WizardStep.

**Postup:** Konstruktor nemá další tělo; state formuláře vznikne až při build.

**Vedlejší účinky:** Žádné HTTP, přihlášení či úložiště.

**Chyby a meze:** Neověřuje dostupnost wearable integrací.

**Volající a návaznosti:** buildWizardV2Steps vytváří const WearablesStep().

**Čas a souběh:** Synchronní konstrukce, nikoli spuštění průběžného ukládání.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-3899e0694d3aa730

`WearablesStep.id` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 90–91.

```dart
String get id
```

**Účel:** Poskytne stabilní navigační identitu volby nositelností.

**Vstupy:** Bez parametrů a bez kontextu.

**Výstup:** String wearables.

**Postup:** Vrátí doslovný klíč nezávislý na lokalizovaném nadpisu.

**Vedlejší účinky:** Žádné zápisy ani síť.

**Chyby a meze:** Klíč neříká nic o úspěchu posledního PUT.

**Volající a návaznosti:** WizardController používá id při navigaci a obnově pozice.

**Čas a souběh:** Konstantní identita napříč rebuildy.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-d8e37df1cdf351ca

`WearablesStep.optional` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 93–95.

```dart
bool get optional
```

**Účel:** Označí nositelnosti za nepovinnou část prvního nastavení.

**Vstupy:** Bez parametrů.

**Výstup:** bool true.

**Postup:** Přepisuje default optional=false předka.

**Vedlejší účinky:** Sám nic neukládá; shell z něj odvozuje oblast pro Dokončit teď.

**Chyby a meze:** Nepovinnost není potvrzením úspěšně uloženého záměru nebo připojení.

**Volající a návaznosti:** WizardController.firstOptionalIndex/canFinishHere nad registrem kroků.

**Čas a souběh:** Synchronní vlastnost kroku, ne síťová validace.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-5c267d8488e5af9a

`WearablesStep.title` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 97–99.

```dart
String title(BuildContext context)
```

**Účel:** Dodá shellu otázku Máte hodinky nebo prsten? v jazyce kontextu.

**Vstupy:** BuildContext s AppLocalizations.

**Výstup:** String wizardWearablesTitle.

**Postup:** Vybere lokalizovaný text přes AppLocalizations.of(context)!.

**Vedlejší účinky:** Pouze čtení lokalizace.

**Chyby a meze:** Bez lokalizace vlastní fallback neexistuje.

**Volající a návaznosti:** WizardV2Page zobrazuje title kroku.

**Čas a souběh:** Synchronní text aktuálního kontextu.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-eb4e752d5c5fd7f6

`WearablesStep.build` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 101–102.

```dart
Widget build(BuildContext context)
```

**Účel:** Vloží stavový formulář nositelností do průvodce.

**Vstupy:** BuildContext se zde přímo nečte.

**Výstup:** const _WearablesStepBody.

**Postup:** Vrátí sdílenou konfiguraci těla; vlastní stav spravuje až createState.

**Vedlejší účinky:** Následné vložení potomka může začít prefill.

**Chyby a meze:** Tato metoda neslibuje, že data již při návratu byla načtena.

**Volající a návaznosti:** WizardV2Page staví těla registrovaných kroků.

**Čas a souběh:** Synchronní build; život potomka určuje Flutter, nikoli každý stisk Další.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-c358fcaa88d0af2c

`WearableSourceRow` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 105–113.

```dart
class WearableSourceRow
```

**Účel:** Uchová jediný zobrazovaný zdroj jako klíč a popisek.

**Vstupy:** String key a String label.

**Výstup:** Neměnný WearableSourceRow se dvěma final poli.

**Postup:** Odděluje nabídku od plného DataSource se stavem připojení a časem dat.

**Vedlejší účinky:** Bez síťových či úložných účinků.

**Chyby a meze:** Neobsahuje intent, connected ani potvrzení dat; ty se nemají dovozovat z existence řádku.

**Volající a návaznosti:** WearablesStepLogic.fallbackRows/rowsFromServer a _WearablesStepBodyState._rows.

**Čas a souběh:** Pouze hodnota v paměti; změna nabídky vytváří nové řádky.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-984dce90ff00884f

`WearableSourceRow.new` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 109–109.

```dart
const WearableSourceRow({required this.key, required this.label})
```

**Účel:** Vytvoří řádek nabídky s identitou zdroje a popiskem.

**Vstupy:** required String key a required String label.

**Výstup:** Konstantně konstruovatelný WearableSourceRow.

**Postup:** Přiřadí oba fieldy bez validace či normalizace.

**Vedlejší účinky:** Žádné zápisy, síť nebo přihlášení.

**Chyby a meze:** Prázdný klíč konstruktor sám neodmítá; serverovou nabídku filtruje rowsFromServer.

**Volající a návaznosti:** fallbackRows a rowsFromServer.

**Čas a souběh:** Synchronní konstrukce neměnné dvojice.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-5c37f6bbdd82f1a9

`WearablesStepLogic` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 115–232.

```dart
abstract final class WearablesStepLogic
```

**Účel:** Soustředí čistá pravidla nabídky, zaškrtnutí a výpočtu změn nositelností.

**Vstupy:** Statické funkce nad seznamy, mapami a bool vstupy; bez widget State.

**Výstup:** Abstract final třída se statickými pravidly.

**Postup:** Oddělí výběr řádků, zobrazení use/pause, cílový intent a rozdíl proti baseline. Od K-RUN3-5 obsahuje i `ouraNenastavenaUradku({required String key, required VersionInfoModuly moduly})`: vrací true jen pro řádek Oura, když server modul `oura` výslovně hlásí false; starší server bez údaje (null) dává false.

**Vedlejší účinky:** Žádná funkce této třídy sama nevolá HTTP, preferences nebo Flutter setState.

**Chyby a meze:** Jde o pravidla záměru, nikoli klinické doporučení nebo potvrzení dostupnosti zařízení.

**Volající a návaznosti:** _WearablesStepBodyState a zdrojové testy čisté logiky.

**Čas a souběh:** Synchronní výpočet z předaného snímku; souběh a uložení řeší serializer a State.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-38a7a823fed2b93c

`WearablesStepLogic.fallbackRows` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 120–145.

```dart
static List<WearableSourceRow> fallbackRows({required bool isAndroid})
```

**Účel:** Připraví záložní nabídku, než je dostupný serverový registr.

**Vstupy:** required bool isAndroid.

**Výstup:** `List<WearableSourceRow>` v pořadí Garmin, Oura a při Androidu Health Connect.

**Postup:** Použije WearableSourceIds klíče a label; HC podmíní platformou.

**Vedlejší účinky:** Vytvoří seznam v paměti, bez sítě.

**Chyby a meze:** Záloha není úplným katalogem ani důkazem, že služby jsou připojené; nové serverové klíče zatím neobsahuje.

**Volající a návaznosti:** Inicializace _WearablesStepBodyState._rows; WearableSourceIds.label.

**Čas a souběh:** Synchronní fallback, později jej může nahradit neprázdná serverová nabídka.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-09a26c2dc779955c

`WearablesStepLogic.rowsFromServer` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 147–162.

```dart
static List<WearableSourceRow> rowsFromServer(
    List<DataSource> sources, {
    required bool isAndroid,
  })
```

**Účel:** Převede serverové zdroje na jedinečné řádky vhodné pro danou platformu.

**Vstupy:** `List<DataSource>` sources a required bool isAndroid.

**Výstup:** `List<WearableSourceRow>`, zachované pořadí prvních platných klíčů a serverových label.

**Postup:** Přeskočí prázdný klíč a opakované key přes seen.add; na jiné platformě vynechá health_connect, jinak přidá řádek.

**Vedlejší účinky:** Pouze nové kolekce; vstupní zdroje nemění.

**Chyby a meze:** První duplicita vyhrává v nabídce, zatímco baseline mapování jinde může použít poslední. Neznámý neprázdný klíč zachová.

**Volající a návaznosti:** _adoptRows po GET; čisté testy nabídky.

**Čas a souběh:** Synchronní průchod v pořadí vstupu; neřadí podle záměru ani času.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-69da4e92521b539a

`WearablesStepLogic.isChecked` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 173–176.

```dart
static bool isChecked(String? intent)
```

**Účel:** Rozhodne, zda dosavadní záměr znamená zaškrtnutý wearable.

**Vstupy:** String? intent, typicky use/dont_use/pause/null.

**Výstup:** bool true pouze pro use nebo pause.

**Postup:** Porovná intent s oběma drátovými konstantami.

**Vedlejší účinky:** Bez mutací, sítě či storage.

**Chyby a meze:** Null, neznámý text i dont_use jsou nezaškrtnuté; není tím automaticky určeno dont_use pro zápis.

**Volající a návaznosti:** _applyBaselineToSelection a testy WearablesStepLogic.

**Čas a souběh:** Synchronní predikát nad aktuální baseline.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-7ad0035cb6955325

`WearablesStepLogic.desiredIntent` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 178–192.

```dart
static String desiredIntent({
    required String? baseline,
    required bool checked,
    required bool none,
  })
```

**Účel:** Odvodí cílový záměr jednoho řádku ze zaškrtnutí a výchozí pause.

**Vstupy:** required String? baseline, bool checked a bool none.

**Výstup:** String dont_use, pause nebo use.

**Postup:** none nebo !checked má přednost a vrací dont_use; jinak baseline pause zůstane pause, ostatní vrátí use.

**Vedlejší účinky:** Žádné mutace ani síť.

**Chyby a meze:** Zachování pause se vztahuje k právě předané baseline: pokud již odškrtnutí server potvrdil jako dont_use, následné zaškrtnutí míří na use.

**Volající a návaznosti:** changesToSend pro každý aktuální klíč.

**Čas a souběh:** Bez historie kliknutí; výsledek závisí na baseline platné v okamžiku výpočtu.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-703f308d4b60b685

`WearablesStepLogic.changesToSend` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 194–231.

```dart
static Map<String, String> changesToSend({
    required Iterable<String> keys,
    required Map<String, String?> baseline,
    required Set<String> checked,
    required bool none,
    required bool touched,
    bool baselineKnown = true,
    Set<String> touchedKeys = const <String>{},
  })
```

**Účel:** Vypočítá částečnou mapu záměrů, které se mají odeslat.

**Vstupy:** keys: Iterable\<String>; baseline: `Map<String,String?>`; checked: `Set<String>`; none/touched: bool; baselineKnown=true; touchedKeys prázdná množina ve výchozím stavu.

**Výstup:** `Map<String,String>` pouze klíčů s cílem odlišným od baseline; při !touched konst prázdná mapa.

**Postup:** Bez dotyku skončí. Pro každý keys při neznámé baseline a !none propustí jen touchedKeys; získá desiredIntent a vloží jen after!=before. Při známé baseline nebo none může řešit všechny nabízené klíče.

**Vedlejší účinky:** Vytvoří výstupní mapu; žádné HTTP, změny checked ani baseline.

**Chyby a meze:** Null není dont_use: po dotyku a známé baseline může nezaškrtnutý null přejít na dont_use i u jiného řádku. Funkce sama neověřuje serverový katalog ani platné řetězce baseline.

**Volající a návaznosti:** _pendingChanges a testy wizard_v2_wearables_logic/pruvodce_wearables; desiredIntent.

**Čas a souběh:** Synchronní snímek pro každé kolo serializeru; nová volba se promítne při dalším přepočtu.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-1e6df4d987196946

`WearablesSaveSerializer` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 234–294.

```dart
class WearablesSaveSerializer
```

**Účel:** Zajistí postupné odesílání změn a opětovný výpočet po každém úspěchu.

**Vstupy:** computeChanges callback, async send callback, maxRounds default 5.

**Výstup:** Instance s metodou run a stavem isRunning.

**Postup:** run brání souběžné druhé smyčce, po úspěšném send znovu počítá rozdíl a zastaví při prázdnu, shodě, false nebo limitu.

**Vedlejší účinky:** Delegované send může zapisovat síťově; vlastní třída drží jen _running.

**Chyby a meze:** Není trvalá fronta, automatický nekonečný retry ani záruka doručení poslední volby po pěti kolech.

**Volající a návaznosti:** State._saver v _save; testovatelná injekce funkcí.

**Čas a souběh:** Po dobu await lze měnit formulář; další run při _running okamžitě skončí místo čekání na první Future.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-b5a08a931d61e251

`WearablesSaveSerializer.new` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 248–252.

```dart
WearablesSaveSerializer({
    required this.computeChanges,
    required this.send,
    this.maxRounds = 5,
  })
```

**Účel:** Uloží callbacky a mez počtu kol serializeru.

**Vstupy:** required `Map<String,String>` Function() computeChanges; required `Future<bool>` Function(`Map<String,String>`) send; int maxRounds=5.

**Výstup:** WearablesSaveSerializer se _running=false.

**Postup:** Přiřadí final fieldy, neposílá první změnu.

**Vedlejší účinky:** Žádné odeslání ani trvalé uložení při konstrukci.

**Chyby a meze:** MaxRounds není validováno; nula nebo záporná hodnota znamenají smyčku bez odeslání.

**Volající a návaznosti:** late final State._saver a zdrojové testy.

**Čas a souběh:** Callbacky se používají až při run a mohou zachycovat měnitelný State.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-ce503a39a14adcdf

`WearablesSaveSerializer.isRunning` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 266–267.

```dart
bool get isRunning
```

**Účel:** Zpřístupní, zda právě běží smyčka ukládání.

**Vstupy:** Současný bool _running.

**Výstup:** bool aktuálního stavu instance.

**Postup:** Vrátí _running bez dalších kontrol.

**Vedlejší účinky:** Žádné mutace a žádný síťový požadavek.

**Chyby a meze:** False není důkaz serverového uložení ani prázdného čekajícího rozdílu.

**Volající a návaznosti:** Veřejný testovatelný getter serializeru; UI v tomto souboru přímo používá _saving.

**Čas a souběh:** Synchronní pozorování; neruší ani nepřipojuje se k běžícímu Future.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-714af036d829dd77

`WearablesSaveSerializer.run` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 269–285.

```dart
Future<void> run()
```

**Účel:** Odešle posloupnost nejvýše maxRounds aktuálních rozdílů.

**Vstupy:** Callbacky computeChanges/send, _running a maxRounds.

**Výstup:** `Future<void>`; návrat při souběžném volání nebo ukončení smyčky; výjimka callbacku může propadnout.

**Postup:** Při _running vrátí; nastaví true. V každém kole nově spočítá changes, skončí při prázdnu nebo shodě s lastSent, await send, false ukončí. Po true uloží referenci changes do lastSent; finally vždy _running=false.

**Vedlejší účinky:** Mění příznak a postupně volá send; žádná vlastní persistentní fronta.

**Chyby a meze:** Callback výjimky nemají catch. Uložení reference lastSent není obranná kopie; obecný injektovaný callback může mutovat mapu, vlastní _pendingChanges ale tvoří novou. Stejná mapa podruhé se neodešle ani při nepřijaté serverové hodnotě.

**Volající a návaznosti:** _save a zdrojové serializer testy; _sameChanges.

**Čas a souběh:** V jedné instanci je send po jednom; souběžný run není join. Změny po posledním přepočtu/limitu vyžadují další vyvolání.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-bd235191030b2130

`WearablesSaveSerializer._sameChanges` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 287–293.

```dart
static bool _sameChanges(Map<String, String> a, Map<String, String> b)
```

**Účel:** Porovná dvě mapy změn bez závislosti na pořadí vložení.

**Vstupy:** `Map<String,String>` a a b.

**Výstup:** bool true při stejné délce a stejné hodnotě každého klíče z a v b.

**Postup:** Nejdřív porovná length, pak projde a.entries a při první odlišnosti vrátí false; jinak true.

**Vedlejší účinky:** Bez mutací nebo sítě.

**Chyby a meze:** Neporovnává identitu map a neprovádí hlubokou kontrolu jiných datových typů; kontrakt obsahuje String hodnoty.

**Volající a návaznosti:** WearablesSaveSerializer.run při detekci stejného opakovaného rozdílu.

**Čas a souběh:** Synchronní průchod; volající nesmí mezitím mapy nepředvídatelně měnit.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-9d1de354a2c68c8d

`_WearablesStepBody` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 296–301.

```dart
class _WearablesStepBody extends StatefulWidget
```

**Účel:** Oddělí stavové tělo formuláře od navigačního objektu WearablesStep.

**Vstupy:** Žádné vlastní fieldy či parametry.

**Výstup:** StatefulWidget vytvářející _WearablesStepBodyState.

**Postup:** Přenese lifecycle načtení, změn a ukládání do State.

**Vedlejší účinky:** Deklarace sama nezapisuje záměr ani nepřipojuje zařízení.

**Chyby a meze:** Samotná existence těla není potvrzením dostupného serveru.

**Volající a návaznosti:** WearablesStep.build vrací const tělo.

**Čas a souběh:** State může přežít část pohybu v PageView; každá navigace není jistý dispose.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-f57e7f65be411c70

`_WearablesStepBody.new` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 297–297.

```dart
const _WearablesStepBody()
```

**Účel:** Vytvoří konstantní konfiguraci těla nositelností.

**Vstupy:** Bez parametrů.

**Výstup:** Instance _WearablesStepBody.

**Postup:** Prázdný konstruktor pouze vytvoří widget.

**Vedlejší účinky:** Žádná síť ani storage.

**Chyby a meze:** Neprovádí prefill ani validaci až do připojení State.

**Volající a návaznosti:** WearablesStep.build.

**Čas a souběh:** Synchronní konstrukce bez async práce.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-6e98e793d560ebf6

`_WearablesStepBody.createState` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 299–300.

```dart
State<_WearablesStepBody> createState()
```

**Účel:** Vytvoří samostatný State formuláře nositelností.

**Vstupy:** Implicitně _WearablesStepBody.

**Výstup:** Nový _WearablesStepBodyState.

**Postup:** Vrátí State s fallback řádky a výchozími příznaky.

**Vedlejší účinky:** Při následném initState začne čtení cache a serveru.

**Chyby a meze:** Před načtením není baseline považována za známou.

**Volající a návaznosti:** Flutter lifecycle při vložení těla.

**Čas a souběh:** Nová instance má vlastní debounce, serializer a počítadlo PUT.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-51284b3ef9d0be33

`_WearablesStepBodyState` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 303–737.

```dart
class _WearablesStepBodyState extends State<_WearablesStepBody>
```

**Účel:** Spravuje nabídku zdrojů, místní výběr, cache a průběžné ukládání.

**Vstupy:** Serverový registr, WearableIntentCache, AccountScope, GetIt\<ApiClient>, Platform a uživatelské akce.

**Výstup:** Stavový formulář se zdroji a případnou informací o ukládání či chybě.

**Postup:** Nejprve cache, pak GET. Lokální dotyky chrání před předvyplněním; změny odkládá 500 ms a serializer posílá rozdíly. Před a po síti kontroluje uvedené generace/pořadí. U řádku Oura ukáže podtitulek `ouraNotConfiguredOnServer`, když `WearablesStepLogic.ouraNenastavenaUradku` nad aktuální hodnotou `ServerConfig.moduly` vrátí true; řádek se neskrývá ani nezamyká.

**Vedlejší účinky:** GET/PUT, cache preferences přes helper, setState, Timer a debug logy.

**Chyby a meze:** Není skutečné připojení vendor integrací ani durable offline fronta. Chyba uložení neblokuje navigaci a původní změny automaticky nevrací.

**Volající a návaznosti:** _WearablesStepBody.createState a Flutter lifecycle; WearablesStepLogic, serializer a cache.

**Čas a souběh:** Zápisy mohou doběhnout po odchodu; _safeSetState chrání UI, nikoli ruší síť. Gen kontroly nejsou opakovány po každém vnitřním await.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-16d07d01c755b0d1

`_WearablesStepBodyState._touched` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 333–334.

```dart
bool get _touched
```

**Účel:** Určí, zda uživatel v této instanci formuláře provedl vlastní volbu.

**Vstupy:** _noneTouched a _touchedKeys.

**Výstup:** bool OR obou stop dotyku.

**Postup:** Vrátí _noneTouched || _touchedKeys.isNotEmpty.

**Vedlejší účinky:** Žádné mutace nebo síť.

**Chyby a meze:** Dotyk zůstává evidován i po vrácení checkboxu do původní polohy; rozhodující změnu pak určí diff.

**Volající a návaznosti:** _applyBaselineToSelection, _scheduleSave a _pendingChanges.

**Čas a souběh:** Synchronní stopa života State, nikoli trvalá historie uživatele.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-618fd637a309d480

`_WearablesStepBodyState.initState` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 349–353.

```dart
void initState()
```

**Účel:** Zahájí předvyplnění nositelností po vytvoření State.

**Vstupy:** Lifecycle initState.

**Výstup:** void; _prefill běží bez await.

**Postup:** Zavolá super.initState a unawaited(_prefill()).

**Vedlejší účinky:** Odstartuje čtení cache a následný GET v delegované metodě.

**Chyby a meze:** Chyby jednotlivých čtení zpracovává _prefill/_fetchFromServer; init nemá vlastní catch.

**Volající a návaznosti:** Flutter při připojení _WearablesStepBodyState.

**Čas a souběh:** Neváže načtení na explicitní stisk Další; shell vytváří těla kroků přes PageView.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-d31c4ea6bdbaa2aa

`_WearablesStepBodyState.dispose` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 355–366.

```dart
void dispose()
```

**Účel:** Při skutečném zániku State zruší odklad a případně odešle čekající změny.

**Vstupy:** _debounce?.isActive, _disposed a _save.

**Výstup:** void; State je označen jako zanikající a timer odstraněn.

**Postup:** Nejprve _disposed=true. Je-li debounce aktivní, cancel a unawaited _save; pak null timer a super.dispose.

**Vedlejší účinky:** Může spustit síťové uložení i během dispose; UI callbacky už _safeSetState zahazuje.

**Chyby a meze:** Nepředstavuje rollback, nečeká na výsledek a negarantuje dispose při každém Next. Již zrušený timer z _skip se zde znovu neodesílá.

**Volající a návaznosti:** Flutter při skutečném odstranění formuláře.

**Čas a souběh:** Běžící serializer nezdvojí; dispose nečeká na Future a neukončuje již odeslaný PUT.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-336d466279d4a2da

`_WearablesStepBodyState._safeSetState` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 368–371.

```dart
void _safeSetState(VoidCallback fn)
```

**Účel:** Provede UI změnu pouze u dosud živého State.

**Vstupy:** VoidCallback fn; _disposed a mounted.

**Výstup:** void; callback se buď vykoná v setState, nebo je ignorován.

**Postup:** Při _disposed nebo !mounted vrátí, jinak setState(fn).

**Vedlejší účinky:** Podmíněná místní mutace a překreslení.

**Chyby a meze:** Výjimku fn nezachytává. Guard neblokuje mutace mimo callback, HTTP ani změny _baseline v _put.

**Volající a návaznosti:** Prefill, GET a čtyři UI přechody _put.

**Čas a souběh:** Synchronní ochrana životního cyklu, nikoli ochrana generace účtu.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-14fd8f8dece09fb6

`_WearablesStepBodyState._prefill` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 373–391.

```dart
Future<void> _prefill()
```

**Účel:** Předvyplní formulář z místní cache a potom si vyžádá serverový stav.

**Vstupy:** WearableIntentCache.instance, aktuální fallback _rows a _disposed.

**Výstup:** `Future<void>`; dostupná nabídka po skončení místního načítání.

**Postup:** Await cache.reload(force:true) s ignorovanou chybou; pokud disposed vrátí. Má-li cache, sestaví baseline pro nynější řádky, označí známou a promítne výběr. _loading=false, poté await _fetchFromServer.

**Vedlejší účinky:** Čtení preferences přes cache, lokální baseline/výběr a navazující GET.

**Chyby a meze:** Force neznamená prefs.reload ani obejití existujícího in-flight reload. Chybějící cache nechá baselineKnown=false. Nemá vlastní generační guard pro celou sekvenci.

**Volající a návaznosti:** initState; WearableIntentCache.reload/hasCache/intentFor a _applyBaselineToSelection.

**Čas a souběh:** Nejprve local await, potom server; UI už může být odemčené, zatímco síťový GET běží.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-1775b83952b00f72

`_WearablesStepBodyState._prefill.@_safeSetState:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 389–389.

```dart
()
```

**Účel:** Ukončí indikaci místního předvyplňování.

**Vstupy:** Zachycený State v _prefill.

**Výstup:** void; _loading=false.

**Postup:** Změní jediný příznak přes _safeSetState.

**Vedlejší účinky:** Překreslí checkboxy místo prvního spinneru.

**Chyby a meze:** Není potvrzením dokončení GET nebo úspěšného serverového spojení.

**Volající a návaznosti:** _prefill po pokusu o cache, před await _fetchFromServer.

**Čas a souběh:** Synchronní callback, životnost ověří obal _safeSetState.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-0c2a389911341487

`_WearablesStepBodyState._fetchFromServer` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 393–448.

```dart
Future<void> _fetchFromServer()
```

**Účel:** Načte serverový registr a vhodným výsledkem aktualizuje nabídku i baseline.

**Vstupy:** GetIt\<ApiClient>; _putSeq, cache generation a AccountScope generation zachycené před GET.

**Výstup:** `Future<void>`; případně nové rows/baseline/cache, při chybě zůstane dostupná záloha.

**Postup:** Bez ApiClient vrátí. Po GET kontroluje disposed/mounted a účet. Předběhl-li jej PUT, převezme jen nabídku. Jinak případně await applyResponse s cacheGen; při false a změně generation vrátí, pak při živém State převezme rows, baseline všech sources a known při neprázdnu.

**Vedlejší účinky:** GET /api/v1/data-sources, cache zápis přes helper, místní stav a debug logy.

**Chyby a meze:** Výjimky v try jen loguje. Prázdné zdroje nechají nabídku, ale baseline se sestaví prázdná. Po await applyResponse znovu neověřuje accountGen ani _putSeq; ochrana pořadí má konkrétní kontrolní body.

**Volající a návaznosti:** _prefill; DataSource.listFromResponse, _adoptRows, cache.applyResponse a _applyBaselineToSelection.

**Čas a souběh:** GET, který již při první kontrole předběhl PUT, nepromítne intenty; nový PUT během pozdějšího cache await není opět testován.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-e750595a274e41b7

`_WearablesStepBodyState._fetchFromServer.@_safeSetState:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 420–420.

```dart
()
```

**Účel:** Převezme pouze katalogové řádky ze zastaralého GET.

**Vstupy:** `List<DataSource>` sources z GET, který předběhl lokální PUT.

**Výstup:** void; _adoptRows(sources), nikoli nové intenty baseline.

**Postup:** Zavolá _adoptRows uvnitř _safeSetState.

**Vedlejší účinky:** Místní změna rows a případné odstranění z výběru; bez cache zápisu.

**Chyby a meze:** I katalog může změnit vybrané klíče; tento callback nenastavuje potvrzený serverový záměr.

**Volající a návaznosti:** Stale-GET větev _fetchFromServer.

**Čas a souběh:** Synchronní commit po sekvenční kontrole _putSeq.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-24a7798c02a03da1

`_WearablesStepBodyState._fetchFromServer.@_safeSetState:2` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 435–443.

```dart
()
```

**Účel:** Převezme načtené řádky a výchozí záměry do formuláře.

**Vstupy:** Sources z úspěšného GET a živý State.

**Výstup:** void; nové rows, baseline, případně baselineKnown a předvyplněný výběr.

**Postup:** _adoptRows; map comprehension s.intent?.wire pro všechny sources; neprázdné sources znamenají known=true; _applyBaselineToSelection.

**Vedlejší účinky:** Místní změny a překreslení; cache již zkusila nadřazená metoda.

**Chyby a meze:** Baseline používá poslední duplicitu klíče a i zdroje odfiltrované z nabídky. Prázdno neresetuje known=false, pokud bylo známé dříve.

**Volající a návaznosti:** _safeSetState v běžné větvi _fetchFromServer.

**Čas a souběh:** Synchronní commit po cache await; bez nového vlastního generačního či PUT-sequence guardu.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-b3c1387060ce9c93

`_WearablesStepBodyState._adoptRows` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 450–461.

```dart
void _adoptRows(List<DataSource> sources)
```

**Účel:** Převezme neprázdnou platnou nabídku a odstraní výběr již nenabízených klíčů.

**Vstupy:** `List<DataSource>` sources a Platform.isAndroid.

**Výstup:** void; _rows a případně _selected.

**Postup:** rowsFromServer vyfiltruje nabídku; prázdnou odmítne a nechá předchozí. Jinak uloží rows a removeWhere pro klíče bez odpovídajícího řádku.

**Vedlejší účinky:** Mění místní nabídku a výběr; neprovádí PUT.

**Chyby a meze:** Nemaže _touchedKeys ani baseline; pending ale iteruje jen nynější _rows. Prázdný serverový registr se nedá odlišit novým prázdným UI.

**Volající a návaznosti:** Obě přijímací větve _fetchFromServer; WearablesStepLogic.rowsFromServer.

**Čas a souběh:** Synchronní metoda volaná uvnitř UI commitu.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-c1529d53bccf930b

`_WearablesStepBodyState._adoptRows.@removeWhere:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 460–460.

```dart
(k)
```

**Účel:** Vyřadí z vybraných zdrojů klíč, který nová nabídka neobsahuje.

**Vstupy:** String k z _selected a zachycené rows.

**Výstup:** bool true, má-li se k odstranit.

**Postup:** Vrátí negaci rows.any shody r.key == k.

**Vedlejší účinky:** Predikát sám nic nemění; removeWhere nad ním mutuje _selected.

**Chyby a meze:** Porovnává přesné klíče, nikoli label nebo původní záměr.

**Volající a návaznosti:** Set.removeWhere v _adoptRows.

**Čas a souběh:** Synchronní vnořený průchod, bez sítě.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-d4583b5a4a171269

`_WearablesStepBodyState._adoptRows.@removeWhere:1.@any:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 460–460.

```dart
(r)
```

**Účel:** Rozpozná shodu konkrétního řádku s kontrolovaným klíčem.

**Vstupy:** WearableSourceRow r a zachycený String k.

**Výstup:** bool r.key == k.

**Postup:** Přesné porovnání klíče pro rows.any.

**Vedlejší účinky:** Bez mutací a bez IO.

**Chyby a meze:** Nezohledňuje label, platformu ani connected.

**Volající a návaznosti:** rows.any uvnitř removeWhere callbacku _adoptRows.

**Čas a souběh:** Synchronní predikát s předčasným ukončením any při první shodě.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-731591abb1a53ca7

`_WearablesStepBodyState._applyBaselineToSelection` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 463–484.

```dart
void _applyBaselineToSelection()
```

**Účel:** Promítne baseline do řádků, kterých se uživatel dosud nedotkl.

**Vstupy:** _none, _rows, _touchedKeys, _baseline, _selected a _touched.

**Výstup:** void; upravený místní výběr a někdy _none.

**Postup:** Při _none vrátí. U netouched řádků přidá use/pause, ostatní odstraní. Pokud se formuláře nikdo nedotkl, _none nastaví jen při neprázdných rows, prázdném selected a samých dont_use.

**Vedlejší účinky:** Mění pouze State kolekce a bool; nemá setState ani síť samo.

**Chyby a meze:** Po vlastním dotyku nepřepíše dotčené řádky a nepřepočítá _none. Null není důvod automaticky označit Nic z toho.

**Volající a návaznosti:** _prefill a přijetí GET; WearablesStepLogic.isChecked.

**Čas a souběh:** Synchronní sloučení; pozdní baseline nemá běžně přepsat uživatelský dotyk.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-09e14ca6de492294

`_WearablesStepBodyState._applyBaselineToSelection.@every:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 482–482.

```dart
(r)
```

**Účel:** Ověří, že všechny nabízené zdroje mají výslovný dont_use.

**Vstupy:** WearableSourceRow r a _baseline[r.key].

**Výstup:** bool shody s WearableIntent.dontUse.

**Postup:** Přesné porovnání v every; nadřazená podmínka samostatně vyžaduje neprázdné rows.

**Vedlejší účinky:** Bez mutací a IO.

**Chyby a meze:** Null ani neznámý záměr není true; samotné every na prázdnu by bylo true, proto okolní guard.

**Volající a návaznosti:** _rows.every v _applyBaselineToSelection.

**Čas a souběh:** Synchronní predikát pro původní, uživatelem nedotčený formulář.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-1551133d13d02156

`_WearablesStepBodyState._toggleSource` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 486–497.

```dart
void _toggleSource(String key, bool? value)
```

**Účel:** Zpracuje změnu zaškrtnutí jednoho zdroje a odloží uložení.

**Vstupy:** String key a bool? value z checkboxu.

**Výstup:** void; lokálně změněný výběr a nový plán ukládání.

**Postup:** SetState callback označí touched key, při value??false přidá a zruší none, jinak odstraní. Pak _scheduleSave.

**Vedlejší účinky:** Mutace State, překreslení a timer; PUT proběhne až přes plán/serializer.

**Chyby a meze:** Nekontroluje, zda key patří katalogu; běžný UI callback předává row.key. Nečeká na server a nemá rollback při chybě.

**Volající a návaznosti:** Checkbox onChanged pro každý řádek build.

**Čas a souběh:** Volby zůstávají dostupné během PUT; každé další klepnutí znovu nastaví 500ms odklad.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-3e5ad2a284a13ad2

`_WearablesStepBodyState._toggleSource.@setState:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 487–495.

```dart
()
```

**Účel:** Zapíše vlastní změnu konkrétního checkboxu do místního State.

**Vstupy:** Zachycené key a value z _toggleSource.

**Výstup:** void; touchedKeys a selected, při zaškrtnutí také none=false.

**Postup:** Přidá key do touched; null bere jako false; true přidává selected a vypíná none, false pouze odstraňuje.

**Vedlejší účinky:** Mutace kolekcí a příznaku uvnitř setState.

**Chyby a meze:** Odškrtnutí posledního zdroje samo nezapíná Nic z toho. Žádné přihlášení k integraci.

**Volající a návaznosti:** setState _toggleSource.

**Čas a souběh:** Synchronní před plánem ukládání, bez await.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-771fa75115889ff5

`_WearablesStepBodyState._toggleNone` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 499–506.

```dart
void _toggleNone(bool? value)
```

**Účel:** Zpracuje výslovnou volbu Nic z toho.

**Vstupy:** bool? value checkboxu.

**Výstup:** void; změna _none a naplánované uložení.

**Postup:** Přes setState označí noneTouched, nastaví none=value??false a při true vyprázdní selected; pak _scheduleSave.

**Vedlejší účinky:** UI mutace a nový timer.

**Chyby a meze:** Vypnutí Nic z toho neobnovuje dřívější selected. Při známé baseline mohou následně nezaškrtnuté zdroje stále mířit na dont_use.

**Volající a návaznosti:** CheckboxListTile Nic z toho v build.

**Čas a souběh:** Průběžné uložení není čekáno navigací.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-e8a99f2fca3a2904

`_WearablesStepBodyState._toggleNone.@setState:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 500–504.

```dart
()
```

**Účel:** Upraví místní příznaky po kliknutí na Nic z toho.

**Vstupy:** Zachycené bool? value, _selected.

**Výstup:** void; noneTouched=true, none=value??false a při none clear selected.

**Postup:** Tři operace v jednom setState callbacku.

**Vedlejší účinky:** Místní mutace a překreslení, bez vlastního PUT.

**Chyby a meze:** Neuchovává zásobník původního výběru pro návrat.

**Volající a návaznosti:** setState _toggleNone.

**Čas a souběh:** Synchronní, před založením nového debounce.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-7fca0df445261e68

`_WearablesStepBodyState._scheduleSave` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 508–514.

```dart
void _scheduleSave()
```

**Účel:** Sloučí rychlou sérii kliknutí do odloženého pokusu o zápis.

**Vstupy:** _debounce a _touched.

**Výstup:** void; nový Timer na 500 ms, pokud formulář byl dotčen.

**Postup:** Zruší předchozí timer; při !touched vrátí, jinak vytvoří jednorázový Timer s callbackem _save.

**Vedlejší účinky:** Ruší/vytváří timer; síť deleguje pozdější callback.

**Chyby a meze:** Není trvalá fronta ani automatické opakování po offline. Vytvoření timeru neznamená existující neprázdný diff.

**Volající a návaznosti:** _toggleSource a _toggleNone.

**Čas a souběh:** 500 ms od posledního naplánování; probíhající serializer pokračuje samostatně.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-bf6eb98ecf87cf6f

`_WearablesStepBodyState._scheduleSave.@Timer:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 511–513.

```dart
()
```

**Účel:** Po uplynutí odkladu vyvolá přepočet a uložení změn.

**Vstupy:** Žádné parametry; zachycený State.

**Výstup:** void; unawaited _save().

**Postup:** Spustí _save bez await a nezapisuje přímo starý snímek checkboxů.

**Vedlejší účinky:** Delegované síťové pokusy přes serializer.

**Chyby a meze:** Nezachytává samostatně případnou výjimku _save; běžný _put chytá své chyby.

**Volající a návaznosti:** Timer vytvořený _scheduleSave.

**Čas a souběh:** Změny se spočítají v době run, nikoli při založení timeru.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-875ecaa3e376a9a4

`_WearablesStepBodyState._pendingChanges` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 516–525.

```dart
Map<String, String> _pendingChanges()
```

**Účel:** Předá aktuální místní stav do čistého výpočtu změn.

**Vstupy:** Nynější _rows, _baseline, _selected, _none, _touched, _baselineKnown a _touchedKeys.

**Výstup:** `Map<String,String>` změn proti baseline.

**Postup:** Mapuje nabízené řádky na keys a volá WearablesStepLogic.changesToSend se všemi ochrannými parametry.

**Vedlejší účinky:** Bez sítě a změny State; vytváří se výstupní mapa.

**Chyby a meze:** Nezahrne odstraněné katalogové klíče ani skryté HC řádky mimo nabídku.

**Volající a návaznosti:** computeChanges v _saver; _pendingChanges.@map a changesToSend.

**Čas a souběh:** Synchronní aktuální snímek při každém kole serializeru.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-c429a88789e3d429

`_WearablesStepBodyState._pendingChanges.@map:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 518–518.

```dart
(r)
```

**Účel:** Vybere identitu zdroje z řádku pro výpočet změn.

**Vstupy:** WearableSourceRow r.

**Výstup:** String r.key.

**Postup:** Vrátí klíč při lazy _rows.map.

**Vedlejší účinky:** Bez mutací, bez IO.

**Chyby a meze:** Label ani ikona do payloadu nevstupují tímto callbackem.

**Volající a návaznosti:** keys argument _pendingChanges předaný changesToSend.

**Čas a souběh:** Vyhodnocuje se během iterace aktuálních rows ve výpočtu diff.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-5cd04e287bbd369c

`_WearablesStepBodyState._save` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 534–537.

```dart
Future<void> _save()
```

**Účel:** Deleguje jeden pokus o vyčerpání změn do serializeru.

**Vstupy:** late final _saver s computeChanges=_pendingChanges a send=_put.

**Výstup:** `Future<void>` z _saver.run().

**Postup:** Pouze vrátí run; prázdný rozdíl a souběh posuzuje serializer.

**Vedlejší účinky:** Nepřímo může spustit několik PUT; samo nic neparsuje ani neukládá.

**Chyby a meze:** Není signál, že všechny možné pozdější volby byly trvale doručeny.

**Volající a návaznosti:** Timer a dispose; WearablesSaveSerializer.run.

**Čas a souběh:** Při již běžícím run může vrácená Future skončit hned, bez čekání na právě probíhající PUT.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-96a8c81fb27ba8e0

`_WearablesStepBodyState._put` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 539–604.

```dart
Future<bool> _put(Map<String, String> changes)
```

**Účel:** Odešle jeden částečný zápis záměrů a posune místní baseline.

**Vstupy:** `Map<String,String>` changes; ApiClient; zachycené cacheGen/accountGen; _path.

**Výstup:** `Future<bool>`: true při dokončené běžné větvi, false při chybě či odmítnutí staré generace.

**Postup:** Zvýší _putSeq, zachytí generace, sestaví sources key/intent/set_by=wizard, nastaví saving. Po PUT porovná obě generace; pak pokud body!=null await cache.applyResponse a parseIntents. Baseline sloučí old→changes→confirmed, neprázdné confirmed nastaví known; clear error, true. Catch error+false, finally clear saving.

**Vedlejší účinky:** PUT /api/v1/data-sources; cache preference/RAM přes helper; změny baseline mimo _safeSetState; UI a logy.

**Chyby a meze:** Ignoruje bool applyResponse a po tomto await už znovu netestuje generace. Null či částečné body může stále znamenat true a baseline doplněnou o odeslané changes. True není důkaz úplné serverové pravdy ani trvalého cache zápisu.

**Volající a návaznosti:** send callback _saver; ApiClient.dio.put, WearableIntentCache.applyResponse/parseIntents.

**Čas a souběh:** Vlastní timeout nemá. _putSeq roste i při chybějícím ApiClient; běžící request nelze _skip zrušit. Guardy platí v konkrétních bodech, ne atomicky přes všechna await.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-827df10b6270f3dc

`_WearablesStepBodyState._put.@_safeSetState:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 556–556.

```dart
()
```

**Účel:** Zobrazí začátek jednoho PUT nositelností.

**Vstupy:** Zachycený State před HTTP pokusem.

**Výstup:** void; _saving=true.

**Postup:** Jediným přiřazením zapne dolní ukazatel ukládání.

**Vedlejší účinky:** Podmíněný místní UI commit přes _safeSetState.

**Chyby a meze:** Neuzamyká checkboxy a není potvrzení úspěchu.

**Volající a návaznosti:** _safeSetState na začátku _put.

**Čas a souběh:** Synchronní; při disposed callback obal vůbec nevykoná.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-afef3c97b2a7c1f9

`_WearablesStepBodyState._put.@_safeSetState:2` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 592–592.

```dart
()
```

**Účel:** Odstraní chybovou hlášku po běžném dokončení PUT větve.

**Vstupy:** Zachycený State po posunu baseline.

**Výstup:** void; _saveFailed=false.

**Postup:** Resetuje příznak chyby v UI.

**Vedlejší účinky:** Překreslení, pokud je State živý.

**Chyby a meze:** Nevynucuje neprázdné validní body ani úspěšný trvalý cache zápis.

**Volající a návaznosti:** _safeSetState úspěšné větve _put.

**Čas a souběh:** Synchronní po síti a případném cache await.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-4bb6fd58a7a2aa57

`_WearablesStepBodyState._put.@_safeSetState:3` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 599–599.

```dart
()
```

**Účel:** Upozorní uživatele na zachycené selhání PUT.

**Vstupy:** Zachycený State v catch _put.

**Výstup:** void; _saveFailed=true.

**Postup:** Zapne chybový text, vlastní detail výjimky je pouze v nadřazeném debug logu.

**Vedlejší účinky:** Místní UI stav, bez rollbacku výběru.

**Chyby a meze:** Při již zaniklém State se hláška nezobrazí. Další pokus vzniká z další akce, ne automatickou offline frontou.

**Volající a návaznosti:** Catch _put přes _safeSetState.

**Čas a souběh:** Synchronní po zachycené chybě; neblokuje navigaci.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-82b4d3994994c91a

`_WearablesStepBodyState._put.@_safeSetState:4` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 602–602.

```dart
()
```

**Účel:** Ukončí indikaci ukládání konkrétního PUT.

**Vstupy:** Zachycený State v finally _put.

**Výstup:** void; _saving=false.

**Postup:** Vypne příznak bez ohledu na true, false nebo zachycenou chybu.

**Vedlejší účinky:** Podmíněné UI překreslení.

**Chyby a meze:** Zmizení ukazatele samo nerozliší úspěch a odmítnutou starou generaci; chyba má samostatný příznak.

**Volající a návaznosti:** finally _put přes _safeSetState.

**Čas a souběh:** Může krátce předcházet dalšímu kolu serializeru a novému _saving=true.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-f7462ea6d30122e0

`_WearablesStepBodyState._skip` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 606–613.

```dart
void _skip()
```

**Účel:** Přejde z kroku dál a zruší dosud čekající odklad zápisu.

**Vstupy:** _debounce, WizardScope.maybeOf(context) a controller.isLast.

**Výstup:** void; případně unawaited controller.next().

**Postup:** Nejprve cancel timer; bez controller nebo na posledním kroku vrátí, jinak spustí next.

**Vedlejší účinky:** Ruší timer a mění/persistuje navigační progres přes controller.

**Chyby a meze:** Nemaže výběr, nevrací dřívější PUT, nezastaví již běžící serializer a samo nevolá save. Komentář nic se nezapisuje neplatí jako obecná záruka žádného účinku.

**Volající a návaznosti:** Tlačítko Přeskočit v build; WizardScope a WizardController.next.

**Čas a souběh:** Aktivní timer se po cancel neflushne ani následným dispose; běžící run však může ještě přepočítat poslední změny.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-64885d0931213012

`_WearablesStepBodyState.build` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 615–721.

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí nabídku nositelností a stav průběžného ukládání.

**Vstupy:** _rows, _selected, _none, _loading/_saving/_saveFailed a české překlady/téma.

**Výstup:** Column s nadpisem, nápovědou, počátečním loading nebo checkboxy, indikátorem, chybou a Přeskočit.

**Postup:** V načítání zobrazí progress. Jinak pro každou row ValueKey, checkbox, serverový label, ikonu a u Oury podtitulek `ouraNotConfiguredOnServer` (barva `SemanticColors.pruvodceNenastaveno`), pokud server modul `oura` hlásí false; přidá Nic z toho; saving a failed zobrazí samostatně, poté skip.

**Vedlejší účinky:** Zaregistruje akce výběru a skip; samotný build HTTP nespouští.

**Chyby a meze:** Checkboxy jsou dostupné i při _saving. Červená chyba neblokuje Další ani Dokončit teď; název zdroje sám neprokazuje připojení.

**Volající a návaznosti:** Flutter _WearablesStepBodyState.build; _toggleSource, _toggleNone, _skip a _iconFor.

**Čas a souběh:** UI může měnit aktuální diff při běžícím send; výsledné pořadí řeší serializer s mezí kol. `ServerConfig.moduly` čte jen při buildu a jeho změnu sám neodebírá.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-19e496dd4d7e9bfb

`_WearablesStepBodyState.build.@onChanged:1` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 651–651.

```dart
(v)
```

**Účel:** Předá změnu konkrétního serverového řádku místní logice.

**Vstupy:** bool? v z checkboxu a zachycený WearableSourceRow row.

**Výstup:** void z _toggleSource(row.key, v).

**Postup:** Vybere row.key a předá hodnotu beze změny.

**Vedlejší účinky:** Deleguje místní State mutaci a timer.

**Chyby a meze:** Nepředává label jako identifikátor a nepřipojuje vendor účet.

**Volající a návaznosti:** CheckboxListTile.onChanged pro každý _rows v build.

**Čas a souběh:** Synchronní UI handler dostupný i při PUT.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.

## SYMBOL-473c4a019fb291a4

`_WearablesStepBodyState._iconFor` — `mobile/lib/presentation/pages/wizard/v2/steps/wearables_step.dart`; inventární rozsah 723–736.

```dart
IconData _iconFor(String key)
```

**Účel:** Přiřadí ikonku známým zdrojům a univerzální ikonku ostatním.

**Vstupy:** String key.

**Výstup:** IconData: watch_outlined, radio_button_unchecked, health_and_safety_outlined nebo devices_other.

**Postup:** Switch nad garmin, oura a health_connect, default pro všechny jiné klíče.

**Vedlejší účinky:** Žádné mutace a žádná síť.

**Chyby a meze:** Neznámý zdroj se neschovává; ikona nevyhodnocuje připojení či kvalitu dat.

**Volající a návaznosti:** build každého řádku nabídky.

**Čas a souběh:** Synchronní mapování bez cache a časové platnosti.

**Kontrola:** individuální výklad proti zachovanému zdroji; syntetické scénáře jsou očekávání bez provedení. Souvislost: FEATURE-WIZARD-V2 / GUIDE-WIZARD-V2.
