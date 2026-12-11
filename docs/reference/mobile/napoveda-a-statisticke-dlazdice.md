# Nápověda a statistické dlaždice: individuální reference

Celé dva moduly mají 14 jednotek: 10 původních deklarací a 4 vlastní callback role. Všechny mají individuální význam. Čtení je source-only bez aplikace, UI nebo čtečky obrazovky. Offsety jsou přesné celé řádkové oblasti původního inventáře v LF textu zdrojového blobu (UTF-16 jednotky, konec zahrnuje LF posledního řádku); nejsou novým AST rozborem.

[Technická souvislost](../../technika/napoveda-a-statisticke-dlazdice.md)

<a id="symbol-c4a4f56037961ccf"></a>

## StatTile

`SYMBOL-c4a4f56037961ccf` · class · `mobile/lib/presentation/widgets/ds/stat_tile.dart` · řádky 8–57

```dart
class StatTile extends StatelessWidget
```

**Účel:** Jedna prezentační dlaždice pro callerem připravený popisek a hodnotu.

**Vstupy:** required String label/value; `Color? valueColor` default null (build pak použije `gb.text` z tématu); volitelný key.

**Výstup:** StatelessWidget s hotovými texty a barvou.

**Postup:** Label převádí toUpperCase, hodnotu nechá beze změny; používá DT.font a DT.numStyle.

**Vedlejší účinky:** Žádné čtení měření, výpočet statistiky nebo navigace.

**Chyby a meze:** Nemá jednotkový/číselný/medicínský kontrakt ani rozlišení chybějící hodnoty; to musí připravit caller.

**Volající a návaznosti:** _CGMStatsCard.build6 dlaždic v InsulinStatisticsPage817–840; DashboardPage._TirCard.build3 dlaždice 2830–2847.

**Čas a souběh:** Zobrazuje předaný snapshot při rebuild; žádný timer nebo vlastní aktualizace.

<a id="symbol-53fb4273e7bbbb57"></a>

## StatTile.new

`SYMBOL-53fb4273e7bbbb57` · constructor · `mobile/lib/presentation/widgets/ds/stat_tile.dart` · řádky 9–14

```dart
const StatTile({
    super.key,
    required this.label,
    required this.value,
    this.valueColor,
  })
```

**Účel:** Uloží hotový label/value a zvolenou prezentační barvu.

**Vstupy:** super.key, required this.label/value, this.valueColor=null.

**Výstup:** const StatTile instance.

**Postup:** Pouhé přiřazení final String fields a Color; neparsuje čísla.

**Vedlejší účinky:** Bez I/O a vedlejší navigační akce.

**Chyby a meze:** Neověřuje neprázdnost, formát, jednotku nebo význam barvy. Default je null a build pak použije hlavní text z tématu `gb.text`; nejde o automatický semafor hodnoty.

**Volající a návaznosti:** 6 míst v CGMStatsCard a3 místa v dashboardové _TirCard.

**Čas a souběh:** Veškeré rounding a výběr barvy předchází této konstrukci u calleru.

<a id="symbol-1062756560673436"></a>

## StatTile.build

`SYMBOL-1062756560673436` · method · `mobile/lib/presentation/widgets/ds/stat_tile.dart` · řádky 21–56

```dart
  Widget build(BuildContext context)
```

**Účel:** Formátuje vzhled popisku a již připravené hodnoty.

**Vstupy:** BuildContext; label, value, valueColor; barvy z tématu `context.gb` (tmavý režim = dřívější `DT`).

**Výstup:** Container `gb.surface` z tématu s padding 10 horizontálně/13 vertikálně a Column mainAxisSize.min.

**Postup:** Label.toUpperCase je centrovaný Text s ellipsis, font 11/w600/text3/letterSpacing0.5. Value je nezměněný Text s ellipsis, numStyle19/w800 a `valueColor ?? gb.text`; mezera 4.

**Vedlejší účinky:** Jen widgety a textový styl; numStyle zapne tabulkové číslice přes DT.font(tnum:true).

**Chyby a meze:** Nemá maxLines ani locale uppercase formatter; samotný overflow.ellipsis není obecná záruka jednořádkové sazby. Neinterpretuje barvu jako výsledek validace.

**Volající a návaznosti:** Flutter při renderu StatTile uvnitř StatTilesRow.

**Čas a souběh:** Bez asynchronního čtení; změna čísla nastává až novým caller snapshotem/rebuild.

<a id="symbol-119be83d73ef682a"></a>

## StatTilesRow

`SYMBOL-119be83d73ef682a` · class · `mobile/lib/presentation/widgets/ds/stat_tile.dart` · řádky 59–85

```dart
class StatTilesRow extends StatelessWidget
```

**Účel:** Jedna řada libovolného počtu statistických dlaždic se separátory.

**Vstupy:** required List\<StatTile> tiles; volitelný key.

**Výstup:** StatelessWidget s odkazem na dodaný seznam.

**Postup:** Pro každou položku vytvoří Expanded a před každou kromě první SizedBox(width:1), pak Row v IntrinsicHeight a ClipRRect14.

**Vedlejší účinky:** Žádný výpočet metrik nebo statistický request.

**Chyby a meze:** Komentář „grid 3“ není omezení kódu; délka 0/1/jiná je přijatá. List není kopírovaný ani deeply immutable jen tím, že field je final.

**Volající a návaznosti:** _CGMStatsCard.build dvě řady po3; DashboardPage._TirCard.build jedna řada 3.

**Čas a souběh:** Zachovává pořadí předaného listu při každém build; vlastní sledování mutace nemá.

<a id="symbol-321cac9d45fee551"></a>

## StatTilesRow.new

`SYMBOL-321cac9d45fee551` · constructor · `mobile/lib/presentation/widgets/ds/stat_tile.dart` · řádky 61–61

```dart
const StatTilesRow({super.key, required this.tiles})
```

**Účel:** Převezme konkrétní seznam dlaždic bez normalizace.

**Vstupy:** super.key, required this.tiles typu List\<StatTile>.

**Výstup:** const StatTilesRow instance s final odkazem na list.

**Postup:** Nepřidává položky ani nevyžaduje přesně 3; nic nesčítá.

**Vedlejší účinky:** Bez kopie listu, I/O nebo navigace.

**Chyby a meze:** Nevytváří prázdný stav nebo assert délky; const konstruktor neznamená, že každé neconst předané tiles je nezměnitelné.

**Volající a návaznosti:** CGMStatsCard817/832 a DashboardPage2830.

**Čas a souběh:** Změny stejného listu si caller musí spojit s rebuild; komponenta nemá listener.

<a id="symbol-a35c3407575e9304"></a>

## StatTilesRow.build

`SYMBOL-a35c3407575e9304` · method · `mobile/lib/presentation/widgets/ds/stat_tile.dart` · řádky 65–84

```dart
  Widget build(BuildContext context)
```

**Účel:** Rozdělí řadu na stejně flexované obsahové dlaždice v původním pořadí.

**Vstupy:** BuildContext a tiles list libovolné délky.

**Výstup:** ClipRRect radius 14 → Container `gb.border` z tématu → IntrinsicHeight → Row crossAxisAlignment.stretch.

**Postup:** for i<tiles.length; i>0 přidá 1 logickou jednotku široký SizedBox; každá dlaždice Expanded s default flex 1. Délka n>0 má n dlaždic a n−1 separátorů; při n0 je children[].

**Vedlejší účinky:** Jen skládání widgetového seznamu; původní tiles nemění.

**Chyby a meze:** Žádná pevná mřížka 3, vodorovný scroll ani vlastní ošetření extrémní šířky. Width1 znamená logickou jednotku, nikoli zaručený jeden fyzický pixel; konkrétní layout nebyl změřen.

**Volající a návaznosti:** Flutter při renderu StatTilesRow v CGM a dashboard kartě.

**Čas a souběh:** Synchronně čte aktuální seznam; žádný async nebo trvalý stav.

<a id="symbol-c3009c42ae5882c9"></a>

## InfoButton

`SYMBOL-c3009c42ae5882c9` · class · `mobile/lib/presentation/widgets/info_button.dart` · řádky 7–144

```dart
class InfoButton extends StatelessWidget
```

**Účel:** Sdílené tlačítko vysvětlení metriky s textovým dialogem.

**Vstupy:** required String title a description; String? idealValues default null; `Color? color` default null; bez zadání použije build šedý text z tématu `gb.text3` (v repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 má pevnou `Color(0xFF888888)`); volitelný key. Statická vlastní konstanta minTapTarget=48 logických jednotek.

**Výstup:** Immutable reference fields ve StatelessWidget; při build sémantická a dotyková akce otevírající vysvětlení.

**Postup:** Obal Semantics(button,container,label) a GestureDetector s nominálním48×48 SizedBox, uvnitř kruh 18×18 a znak?. Dialog zobrazuje předané texty.

**Vedlejší účinky:** Dialog se vytvoří až akcí; konstrukce nečte síť, DB ani profil.

**Chyby a meze:** Žádná kontrola prázdného titulku/popisu ani pravdivosti idealValues. Nominální rozměr není měření výsledného layoutu nebo důkaz TalkBack/A11Y.

**Volající a návaznosti:** InsulinStatisticsPage State.build:6 vlastních InfoButton ve zdroji 293/332/359/383/407/432.

**Čas a souběh:** StatelessWidget nemá vlastní timer, načítání ani cancel; dialog nemá vlastní ochranu proti opakovanému otevření.

<a id="symbol-2a87586e16d137e6"></a>

## InfoButton.new

`SYMBOL-2a87586e16d137e6` · constructor · `mobile/lib/presentation/widgets/info_button.dart` · řádky 16–22

```dart
const InfoButton({
    super.key,
    required this.title,
    required this.description,
    this.idealValues,
    this.color,
  })
```

**Účel:** Převezme konkrétní texty a vzhled vysvětlení beze změny.

**Vstupy:** super.key, required this.title/description, this.idealValues=null, this.color=null (build pak použije `gb.text3` z tématu; předchozí APK 1.44.0+58 má `const Color(0xFF888888)`).

**Výstup:** const InfoButton instance.

**Postup:** Pouze inicializuje final fields; minTapTarget je statická konstanta třídy 48, nikoli konstruktorový parametr.

**Vedlejší účinky:** Konstruktor neotevírá dialog ani nevolá lokalizaci.

**Chyby a meze:** Prázdný řetězec je platný vstup. Nullable idealValues se nefiltruje trimem; nenull prázdný řetězec později stále vytvoří zelený blok.

**Volající a návaznosti:** Stejné 6 callsites v InsulinStatisticsPage; aktuálně nepředávají vlastní color.

**Čas a souběh:** Parametry jsou final; obsah už otevřeného dialogu nesleduje budoucí nové widget instance.

<a id="symbol-5ca2bbdb5c1db915"></a>

## InfoButton.build

`SYMBOL-5ca2bbdb5c1db915` · method · `mobile/lib/presentation/widgets/info_button.dart` · řádky 28–71

```dart
  Widget build(BuildContext context)
```

**Účel:** Sestaví obě vstupní cesty do stejného vysvětlení a jeho nominální tap plochu.

**Vstupy:** BuildContext s AppLocalizations; title a color instance.

**Výstup:** Semantics container/button s label infoButtonSemantics(title), excludeSemantics:true; GestureDetector opaque a SizedBox48×48.

**Postup:** Připojí vlastní Semantics.onTap a vlastní GestureDetector.onTap. Uprostřed je kruh 18×18, border 1.2 a? text 11/w600 v barvě `color ?? gb.text3` z tématu.

**Vedlejší účinky:** Samotný build neotevře dialog; akce obou callbacků volají _showInfo.

**Chyby a meze:** AppLocalizations.of(context)! předpokládá provider. excludeSemantics záměrně nahrazuje dětskou sémantiku; chování skutečné čtečky a výsledný rozměr nebyly změřeny.

**Volající a návaznosti:** Flutter StatelessWidget lifecycle pro InfoButton.

**Čas a souběh:** Dvě zdrojové role jsou rozdílné způsoby aktivace, nikoli důkaz dvojitého otevření při jednom tapu; pořadí událostí nebylo spuštěno.

<a id="symbol-3932187e3ec9fdb5"></a>

## InfoButton.build.@onTap:1

`SYMBOL-3932187e3ec9fdb5` · callback · `mobile/lib/presentation/widgets/info_button.dart` · řádky 40–40

```dart
()
```

Stabilní role: `statistics-info.open-from-semantics`.

**Účel:** Otevře vysvětlení při sémantické aktivaci.

**Vstupy:** Closure bez parametrů; vnější BuildContext a InfoButton instance.

**Výstup:** void z _showInfo(context).

**Postup:** Přímé delegování beze změny textů nebo podmínky.

**Vedlejší účinky:** Zahájí showDialog přes vlastní metodu.

**Chyby a meze:** Nemá vlastní catch, busy nebo kontrolu dostupnosti lokalizace.

**Volající a návaznosti:** Semantics.onTap řádek 36, role statistics-info.open-from-semantics.

**Čas a souběh:** Akce je samostatná zdrojová closure; nezakládá nový běh testu čtečky.

<a id="symbol-40680ba7e554449e"></a>

## InfoButton.build.@onTap:2

`SYMBOL-40680ba7e554449e` · callback · `mobile/lib/presentation/widgets/info_button.dart` · řádky 44–44

```dart
()
```

Stabilní role: `statistics-info.open-from-pointer`.

**Účel:** Otevře vysvětlení z dotykové plochy.

**Vstupy:** Closure bez parametrů; vnější BuildContext a instance.

**Výstup:** void z _showInfo(context).

**Postup:** Přímé volání stejné metody jako sémantická akce.

**Vedlejší účinky:** Zahájí dialog; žádný statistický request.

**Chyby a meze:** Opaque hit test je zdrojové nastavení. Callback nepřidává debounce ani ověření jedinečného dialogu.

**Volající a návaznosti:** GestureDetector.onTap řádek 40, role statistics-info.open-from-pointer.

**Čas a souběh:** Opakované samostatné aktivace nejsou blokované lokálním polem; konkrétní interakce nebyla vykonána.

<a id="symbol-6d62b11189515e58"></a>

## InfoButton._showInfo

`SYMBOL-6d62b11189515e58` · method · `mobile/lib/presentation/widgets/info_button.dart` · řádky 73–143

```dart
void _showInfo(BuildContext context)
```

**Účel:** Otevře AlertDialog s vysvětlením a volitelným zeleným blokem předaných hodnot.

**Vstupy:** BuildContext, title, description, idealValues a AppLocalizations z původního context.

**Výstup:** void; návratový Future showDialog se zde neawaituje ani nevrací.

**Postup:** Čte l10n, zavolá showDialog(context,builder). Builder kreslí titulek, scrollovatelný obsah a tlačítko infoButtonOk. Nepředává barrierDismissible/useRootNavigator/useSafeArea, přebírá knihovní defaulty.

**Vedlejší účinky:** Vytvoření dialogové navigace; nic neukládá ani nepočítá.

**Chyby a meze:** Žádný catch/busy/lifecycle guard. Tělo neumí z obsahu poznat klinickou správnost, stáří, autora nebo osobní vhodnost vysvětlení.

**Volající a návaznosti:** Obě vlastní closure Semantics a GestureDetector.

**Čas a souběh:** Nesleduje uzavření Future. V přečteném lokálním SDK showDialog defaultuje barrierDismissible/useRootNavigator/useSafeArea=true; nejde o důkaz chování historicky sestavené APK či konkrétní platformy.

<a id="ui-ef2add334ee8325f"></a>
**Otevření dialogu `UI-ef2add334ee8325f`** (`showDialog`, `info_button.dart:75`, vlastník `InfoButton._showInfo`): Informační dialog tlačítka `InfoButton` (`showDialog`): titulek s ikonou, posuvný popis, volitelný rámeček ideálních hodnot (`idealValues`) a tlačítko `infoButtonOk`, které dialog zavře. Nic se neukládá.

<a id="symbol-b96b65fde3f70ad5"></a>

## InfoButton._showInfo.@builder:1

`SYMBOL-b96b65fde3f70ad5` · callback · `mobile/lib/presentation/widgets/info_button.dart` · řádky 77–141

```dart
(ctx)
```

Stabilní role: `statistics-info.build-explanation-dialog`.

**Účel:** Sestaví konkrétní obsah dialogu z aktuálně zachycených fields.

**Vstupy:** BuildContext ctx dialogového builderu; vnější context pro Theme.of; zachycené l10n a texty.

**Výstup:** AlertDialog s titulkemℹ️+Expanded Text(title), SingleChildScrollView a jedním TextButton.

**Postup:** Description je prostý Text. Jen idealValues!=null přidá zelený obal s lokalizovaným záhlavím infoButtonIdealValues a Text(idealValues!). Nenull prázdná hodnota blok neskryje.

**Vedlejší účinky:** Vytváří scrollovatelný obsah; neinterpretuje Markdown/HTML ani nespouští vzorce.

**Chyby a meze:** Plocha a rámeček bloku mají pevnou `SemanticColors.idealniHodnoty` (= `Colors.green`); titulek a text bloku jsou v tmavém režimu `SemanticColors.idealniHodnoty` a `SemanticColors.idealniHodnotyText`, ve světlém tmavší `gb.good` (v repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 má `Colors.green` a `Colors.green.shade300`). Barva nesouvisí s ověřením hodnoty ani s color tlačítka. Theme se čte z vnějšího context, nikoli ctx; vlastní guard životnosti zde není.

**Volající a návaznosti:** showDialog.builder řádky 77–141; role statistics-info.build-explanation-dialog.

**Čas a souběh:** Pole a l10n jsou zachycené z otevření; widget nepřidává stream nebo obnovu obsahu při změně dat.

<a id="symbol-a98bcd6dc90b56c2"></a>

## InfoButton._showInfo.@builder:1.@onPressed:1

`SYMBOL-a98bcd6dc90b56c2` · callback · `mobile/lib/presentation/widgets/info_button.dart` · řádky 137–137

```dart
()
```

Stabilní role: `statistics-info.close-dialog`.

**Účel:** Uzavře dialog přes navigator jeho builder context.

**Vstupy:** Closure bez parametrů; ctx z dialogového builderu.

**Výstup:** void z Navigator.pop(ctx), bez explicitního výsledku.

**Postup:** Předá ctx, nikoli původní stránkový context; žádná další akce.

**Vedlejší účinky:** Navigační pop. Návratový výsledek dialogu caller stejně nevyhodnocuje.

**Chyby a meze:** Neodesílá souhlas, změnu nastavení ani potvrzení klinické správnosti. Chybu navigace nezachytí.

**Volající a návaznosti:** TextButton infoButtonOk řádky 136–139; role statistics-info.close-dialog.

**Čas a souběh:** Žádné await nebo následný reload; konkrétní navigační route byla posouzena source-only.
