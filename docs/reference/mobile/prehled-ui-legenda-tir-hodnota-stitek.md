# Přehled: legenda grafu, TIR, velká glykémie a stavový štítek

[Reference](../README.md) · [Souvislý technický výklad](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Uživatelský Přehled](../../uzivatel/prehled.md) · [Obrazovka a callerové](prehled-reference.md)

Tato reference vlastní všechny jednotky čtyř malých modulů: 17 legendy a rozšířeného hit regionu, sedm pruhu TIR, tři velkého readoutu a čtyři obecného stavového štítku. Celkem jde o 31 karet, sedm tříd s 27 vlastními poli, sedm explicitních konstruktorů, deset metod, tři callbacky, dva settery, getter a enum. Pole a hodnoty enumu nejsou smyšlené další callable identity.

Widget dostává data a připravuje zobrazení. Legenda sama nevyhlazuje řadu, pruh TIR nepočítá procenta z měření, velké číslo neověřuje stáří a štítek nevykonává kontrolu dat. `StatusBadge` je exportovaná reusable komponenta; omezené hledání v `mobile/lib` nedoložilo současného instančního callera, proto jí nepřidělujeme vymyšlenou cestu z menu.

Každá karta má vlastní konkrétní příklad **NOT_EXECUTED**, odvozený ze zdrojového textu. Nebyl spuštěn widget, render, zařízení, síť, databáze, alarm nebo algoritmus dávky. Přijaté algoritmy smoothing, TIR a volby hodnot nejsou tímto blokem znovu revidovány jako celek. Barva a zobrazení samy nedokládají klinickou správnost nebo živost měření.

**Samostatná prezentační pravidla:** [CALC-UI-TIR-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-tir-presentation) a [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation) doplňují konkrétní větve rendererů. Samotné [TIR a vyhlazování](../../medicina/zobrazeni-prehledu.md) zůstávají oddělenými přijatými pravidly bez nové kontroly.

## Rozcestník

- [`ChartSmoothingLegend`](#symbol-b6c82f5933f0de33)
- [`ChartSmoothingLegend.new`](#symbol-b9323619f54f3304)
- [`ChartSmoothingLegend._vysvetlit`](#symbol-4cb46b9885eacb2a)
- [`ChartSmoothingLegend._vysvetlit.@builder:1`](#symbol-21fe4bf4aaa9dbf5)
- [`ChartSmoothingLegend._vysvetlit.@builder:1.@onPressed:1`](#symbol-4e66de27c5662f8a)
- [`ChartSmoothingLegend.build`](#symbol-83aeb60131ccd2ba)
- [`ChartSmoothingLegend.build.@onTap:1`](#symbol-b7dc3304181f3413)
- [`ExpandedHitArea`](#symbol-35573724e2b5edb1)
- [`ExpandedHitArea.new`](#symbol-6bde4b8cd3ba757e)
- [`ExpandedHitArea.createRenderObject`](#symbol-969fb5f327582af1)
- [`ExpandedHitArea.updateRenderObject`](#symbol-33a231c171fbf1d1)
- [`_RenderExpandedHitArea`](#symbol-29f915096e9b7d7d)
- [`_RenderExpandedHitArea.new`](#symbol-a5085b47b21beb82)
- [`_RenderExpandedHitArea.minHeight`](#symbol-90f809bbacb5974f)
- [`_RenderExpandedHitArea.extendBelow`](#symbol-a39dfa7742d39444)
- [`_RenderExpandedHitArea.hitRect`](#symbol-c88f7b3b6057bf79)
- [`_RenderExpandedHitArea.hitTest`](#symbol-6c0ad56889b6c09b)
- [`TirBar`](#symbol-5a471b945d10e581)
- [`TirBar.new`](#symbol-c3a7bd709ac733ec)
- [`TirBar.build`](#symbol-304bbbc12d5f1cf3)
- [`TirBar._fmt`](#symbol-6c49269285386e9f)
- [`_LegendItem`](#symbol-f54513b199f5089e)
- [`_LegendItem.new`](#symbol-696eba7301844c37)
- [`_LegendItem.build`](#symbol-00598f1aa7c9a2c6)
- [`BigGlucoseReadout`](#symbol-a97bde2554269f7f)
- [`BigGlucoseReadout.new`](#symbol-659b4b53054a23af)
- [`BigGlucoseReadout.build`](#symbol-cbc572ed60c8611d)
- [`StatusBadgeKind`](#symbol-47402d55a335b006)
- [`StatusBadge`](#symbol-f135a541652e92d0)
- [`StatusBadge.new`](#symbol-2731f0ee970763cd)
- [`StatusBadge.build`](#symbol-c8050e896d175b26)

<a id="symbol-b6c82f5933f0de33"></a>
## `ChartSmoothingLegend`

**ID:** `SYMBOL-b6c82f5933f0de33` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:33–87`.

```dart
class ChartSmoothingLegend extends StatelessWidget {
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `text` | `String` | required; hotový popisek |
| `style` | `TextStyle` | required; vzhled textu a barva ikony |

**Účel:** Zobrazí dodaný popisek cíle a režimu křivky s nápovědou.

**Vstupy a typy:** String text a TextStyle style; optional Key.

**Výstup:** ChartSmoothingLegend.

**Postup a větve:** Kompozit vlastní constructor, dialogovou metodu, builder, Rozumím callback, build a tap callback. Text vytváří caller z cíle a smoothing flagu. Třída sama nevyhlazuje řadu.

**Vedlejší účinky:** Vytvoření jen drží pole; pozdější tap může otevřít dialog.

**Chyby a meze:** Nápis Vyhlazeno sám nepotvrzuje živá data, správnost grafu nebo alarm. Bez lokalizace nemá vlastní fallback.

**Volající a návaznosti:** DashboardPage pod CGM grafem v ExpandedHitArea.

**Čas a souběh:** Stateless popis, bez vlastního timeru či odběru.

**Konkrétní příklad — NOT_EXECUTED:** Caller předá text Cíl 3,9–10,0 · Surová data.

**Očekávaný výsledek podle zdroje:** Widget jej pouze zobrazí s info ikonou; změna textu neprovede převod ani výpočet řady.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-b9323619f54f3304"></a>
## `ChartSmoothingLegend.new`

**ID:** `SYMBOL-b9323619f54f3304` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:34–38`.

```dart
const ChartSmoothingLegend({
    super.key,
    required this.text,
    required this.style,
  });
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
const ChartSmoothingLegend({Key? key, required String text, required TextStyle style});
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `text` | `String` | required; hotový popisek |
| `style` | `TextStyle` | required; vzhled textu a barva ikony |

**Účel:** Vytvoří popis legendy s povinným textem a stylem.

**Vstupy a typy:** Key? key; required String text, required TextStyle style.

**Výstup:** ChartSmoothingLegend.

**Postup a větve:** Const field-formal constructor, bez parsování obsahu textu.

**Vedlejší účinky:** Bez I/O nebo dialogu při konstrukci.

**Chyby a meze:** Prázdný text není odmítnut a style se neposuzuje na kontrast či čitelnost.

**Volající a návaznosti:** DashboardPage.

**Čas a souběh:** Bez mutable interního stavu.

**Konkrétní příklad — NOT_EXECUTED:** Předá se prázdný text a libovolný TextStyle.

**Očekávaný výsledek podle zdroje:** Constructor je uchová; info ikona a nápověda mají samostatné vykreslení.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-4cb46b9885eacb2a"></a>
## `ChartSmoothingLegend._vysvetlit`

**ID:** `SYMBOL-4cb46b9885eacb2a` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:44–61`.

```dart
Future<void> _vysvetlit(BuildContext context) {
```

**Účel:** Otevře vysvětlení vyhlazování v dialogu.

**Vstupy a typy:** BuildContext s lokalizací a Navigator kontextem.

**Výstup:** `Future<void>` delegovaná `showDialog<void>`.

**Postup a větve:** Přečte lokalizaci z vnějšího contextu a vrátí showDialog s AlertDialog builderem, posuvným textem a Rozumím akcí.

**Vedlejší účinky:** Pokus o vložení dialogové route; žádná změna preference smoothing.

**Chyby a meze:** Chybějící lokalizace/Navigator nemají vlastní catch. Vrácená Future není potvrzení změněného nastavení.

**Volající a návaznosti:** Tap callback legendy.

**Čas a souběh:** Žádný busy guard; opakované tapy nejsou touto metodou serializované.

**Konkrétní příklad — NOT_EXECUTED:** Při platném contextu se zavolá _vysvetlit.

**Očekávaný výsledek podle zdroje:** Připraví se dialog s vysvětlením a Rozumím, nikoli nové načtení nebo vyhlazení CGM.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="ui-29e1c809bb0b07cb"></a>
**Otevření dialogu `UI-29e1c809bb0b07cb`** (`showDialog<void>`, `chart_smoothing_legend.dart:46`, vlastník `ChartSmoothingLegend._vysvetlit`): Vysvětlení vyhlazení grafu po klepnutí na legendu (`showDialog<void>`). Titulek `t1aChartSmoothingInfoTitle`, posuvný text `t1aChartSmoothingInfoBody` a tlačítko OK, které dialog zavře; nic se neukládá.

<a id="symbol-21fe4bf4aaa9dbf5"></a>
## `ChartSmoothingLegend._vysvetlit.@builder:1`

**ID:** `SYMBOL-21fe4bf4aaa9dbf5` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:48–59`.

```dart
builder: (ctx) => AlertDialog(
        title: Text(l10n.t1aChartSmoothingInfoTitle),
        content: SingleChildScrollView(
          child: Text(l10n.t1aChartSmoothingInfoBody),
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(ctx),
            child: Text(l10n.infoButtonOk),
          ),
        ],
      ),
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
Widget Function(BuildContext ctx)
```

**Účel:** Sestaví obsah vysvětlujícího dialogu.

**Vstupy a typy:** BuildContext ctx; zachycená lokalizace l 10 n z volající metody.

**Výstup:** Widget AlertDialog.

**Postup a větve:** Title používá t1aChartSmoothingInfoTitle, body SingleChildScrollView s t1aChartSmoothingInfoBody, actions jeden TextButton s infoButtonOk.

**Vedlejší účinky:** Sestavení tlačítkového callbacku; samo nic neukládá.

**Chyby a meze:** Dlouhý text má posuvný obal, ale toto zdrojové sestavení není provedený test zařízení nebo přístupnosti.

**Volající a návaznosti:** `showDialog<void>` v _vysvetlit.

**Čas a souběh:** Lokalizační objekt je zachycen před vytvořením dialogu.

**Konkrétní příklad — NOT_EXECUTED:** Dialog používá českou lokalizaci.

**Očekávaný výsledek podle zdroje:** V titulku je Vyhlazeno / Surová data a tělo vysvětluje pouze vzhled křivky.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-4e66de27c5662f8a"></a>
## `ChartSmoothingLegend._vysvetlit.@builder:1.@onPressed:1`

**ID:** `SYMBOL-4e66de27c5662f8a` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:55–55`.

```dart
onPressed: () => Navigator.pop(ctx),
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
VoidCallback = void Function()
```

**Účel:** Zavře dialog tlačítkem Rozumím.

**Vstupy a typy:** Bez argumentů; zachycený dialogový BuildContext ctx.

**Výstup:** Cílový VoidCallback = void Function().

**Postup a větve:** Zavolá Navigator.pop(ctx), bez výsledkové hodnoty či zápisu.

**Vedlejší účinky:** Požadavek na pop aktuální route daného Navigatoru.

**Chyby a meze:** Nepřepíná smoothing a nepotvrzuje správnost čísel. Neobsahuje vlastní kontrolu, zda route stále existuje.

**Volající a návaznosti:** TextButton v AlertDialog.

**Čas a souběh:** Synchronní delegace navigátoru, bez timeru.

**Konkrétní příklad — NOT_EXECUTED:** Uživatel klepne Rozumím ve vysvětlujícím dialogu.

**Očekávaný výsledek podle zdroje:** Provede pop; nastavení vyhlazování zůstává touto akcí nedotčené.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-83aeb60131ccd2ba"></a>
## `ChartSmoothingLegend.build`

**ID:** `SYMBOL-83aeb60131ccd2ba` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:64–86`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vykreslí klikací text legendy a význam pro čtečku.

**Vstupy a typy:** BuildContext, povinná pole text/style a lokalizace.

**Výstup:** Semantics s InkWell, Padding a kompaktním Row.

**Postup a větve:** Semantics má button=true a lokalizovaný info label. InkWell key t1a_legenda_vyhlazeni, radius 6; text následovaný mezerou 4 a info ikonou 13 ve style.color.

**Vedlejší účinky:** Registruje onTap; build sám dialog neotevře.

**Chyby a meze:** Text je dodaný callerem, nikoli odvozený z naměřené řady. Samotné Semantics není úplné ověření čtečky či ovládací plochy.

**Volající a návaznosti:** Flutter při renderování legendy v CGM kartě.

**Čas a souběh:** Bez vlastního debounce nebo uloženého stavu dialogu.

**Konkrétní příklad — NOT_EXECUTED:** Caller změní pouze text na Vyhlazeno.

**Očekávaný výsledek podle zdroje:** Build změní zobrazený text; nastavení a měření nemění.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-b7dc3304181f3413"></a>
## `ChartSmoothingLegend.build.@onTap:1`

**ID:** `SYMBOL-b7dc3304181f3413` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:72–72`.

```dart
onTap: () => _vysvetlit(context),
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
GestureTapCallback = void Function(); delegated _vysvetlit returns Future<void>, UI does not await
```

**Účel:** Předá klepnutí otevření vysvětlení.

**Vstupy a typy:** Bez argumentů; zachycený context a instance.

**Výstup:** Cílový GestureTapCallback = void Function(); delegovanou `Future<void>` UI nečeká.

**Postup a větve:** Zavolá _vysvetlit(context), neobsahuje await/catch nebo busy gate.

**Vedlejší účinky:** Delegovaný dialog může být otevřen.

**Chyby a meze:** Nejde o přesně analyzérem odvozený typ closure ani potvrzení dokončení dialogu.

**Volající a návaznosti:** InkWell.onTap legendy.

**Čas a souběh:** Více tapů není lokálně blokováno.

**Konkrétní příklad — NOT_EXECUTED:** Dojde ke dvěma rychlým klepnutím před uzavřením prvního dialogu.

**Očekávaný výsledek podle zdroje:** Callback pro každé deleguje otevření; sám nemá zámek jediného dialogu.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-35573724e2b5edb1"></a>
## `ExpandedHitArea`

**ID:** `SYMBOL-35573724e2b5edb1` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:100–124`.

```dart
class ExpandedHitArea extends SingleChildRenderObjectWidget {
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `minHeight` | `double` | default kMinInteractiveDimension; cílová výška hit oblasti |
| `extendBelow` | `double` | default 0; část přídavku dolů |

**Účel:** Rozšíří svislé přijímání dotyku bez zvětšování layoutu dítěte.

**Vstupy a typy:** Widget child, double minHeight, double extendBelow a optional Key.

**Výstup:** SingleChildRenderObjectWidget ExpandedHitArea.

**Postup a větve:** Kompozit vlastní constructor a create/update render object. Výpočet hit region deleguje privátnímu RenderProxyBox.

**Vedlejší účinky:** Vznik a aktualizace renderového objektu; žádné CGM výpočty.

**Chyby a meze:** Rozšířený region musí povolit hit-test rodiče a přijmout dítě. Není vodorovné rozšíření ani záruka dostupnosti mimo rodiče.

**Volající a návaznosti:** DashboardPage obaluje celý řádek pod grafem; jiné části řádku jsou IgnorePointer.

**Čas a souběh:** Konfigurace se promítá při frameworkovém create/update, bez timeru.

**Konkrétní příklad — NOT_EXECUTED:** Dashboard předá extendBelow=10 a kompaktní Row legendy.

**Očekávaný výsledek podle zdroje:** Layout dítěte zůstane kompaktní; render může přijmout okolní svislý pás za podmínek rodiče a dítěte.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-6bde4b8cd3ba757e"></a>
## `ExpandedHitArea.new`

**ID:** `SYMBOL-6bde4b8cd3ba757e` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:101–106`.

```dart
const ExpandedHitArea({
    super.key,
    this.minHeight = kMinInteractiveDimension,
    this.extendBelow = 0,
    required Widget super.child,
  });
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
const ExpandedHitArea({Key? key, double minHeight = kMinInteractiveDimension, double extendBelow = 0, required Widget child});
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `minHeight` | `double` | default kMinInteractiveDimension; cílová výška hit oblasti |
| `extendBelow` | `double` | default 0; část přídavku dolů |

**Účel:** Vytvoří konfiguraci rozšířeného hit regionu.

**Vstupy a typy:** Key? key, double minHeight=kMinInteractiveDimension, double extendBelow=0, required Widget child.

**Výstup:** ExpandedHitArea.

**Postup a větve:** Const constructor přiřadí dvě pole a předá child/key základu.

**Vedlejší účinky:** Bez vlastního layoutu nebo hit testu při konstrukci.

**Chyby a meze:** Nekontroluje finite/nezápornost parametrů. Výchozí interaktivní rozměr není důkaz reálné 48 dp použitelnosti v každém rodiči.

**Volající a návaznosti:** DashboardPage a framework SingleChildRenderObjectWidget.

**Čas a souběh:** Bez mutable stavu.

**Konkrétní příklad — NOT_EXECUTED:** Zadá se child a vynechají se oba double parametry.

**Očekávaný výsledek podle zdroje:** Použije minHeight=kMinInteractiveDimension a extendBelow=0.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-969fb5f327582af1"></a>
## `ExpandedHitArea.createRenderObject`

**ID:** `SYMBOL-969fb5f327582af1` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:115–116`.

```dart
RenderObject createRenderObject(BuildContext context) =>
      _RenderExpandedHitArea(minHeight: minHeight, extendBelow: extendBelow);
```

**Účel:** Vytvoří konkrétní renderový obal.

**Vstupy a typy:** BuildContext, minHeight a extendBelow z widgetu.

**Výstup:** RenderObject, konkrétně _RenderExpandedHitArea.

**Postup a větve:** Vrátí nový privátní render s oběma parametry; child není argumentem tohoto privátního constructoru.

**Vedlejší účinky:** Alokuje renderový objekt, ne měření nebo dialog.

**Chyby a meze:** Nevaliduje konfiguraci a nemá vlastní fallback.

**Volající a návaznosti:** Flutter createRenderObject pro ExpandedHitArea.

**Čas a souběh:** Nová instance při potřebném vytvoření renderu.

**Konkrétní příklad — NOT_EXECUTED:** Widget má minHeight 48 a extendBelow 10.

**Očekávaný výsledek podle zdroje:** Nový render uchová 48 a 10; layout/hit bude řešit až jeho použití.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-33a231c171fbf1d1"></a>
## `ExpandedHitArea.updateRenderObject`

**ID:** `SYMBOL-33a231c171fbf1d1` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:119–123`.

```dart
void updateRenderObject(BuildContext context, RenderObject renderObject) {
```

**Účel:** Přenese novou konfiguraci do existujícího renderu.

**Vstupy a typy:** BuildContext a RenderObject očekávaného privátního typu.

**Výstup:** void.

**Postup a větve:** Provede cast na _RenderExpandedHitArea a kaskádou přiřadí minHeight a extendBelow přes settery.

**Vedlejší účinky:** Změní dvě privátní pole renderu.

**Chyby a meze:** Chybný typ renderObject nemá vlastní catch. Settery zde nevolají markNeedsLayout/markNeedsPaint.

**Volající a návaznosti:** Framework updateRenderObject.

**Čas a souběh:** Synchronní assignment; hitRect čte hodnoty při dalším vyhodnocení.

**Konkrétní příklad — NOT_EXECUTED:** Dosavadní render dostane widget s extendBelow 5.

**Očekávaný výsledek podle zdroje:** Pole extendBelow bude 5; žádné explicitní zvýšení velikosti layoutu se nevolá.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-29f915096e9b7d7d"></a>
## `_RenderExpandedHitArea`

**ID:** `SYMBOL-29f915096e9b7d7d` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:126–157`.

```dart
class _RenderExpandedHitArea extends RenderProxyBox {
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `_minHeight` | `double` | mutable; required constructor minHeight |
| `_extendBelow` | `double` | mutable; required constructor extendBelow |

**Účel:** Implementuje geometrii a přesměrování rozšířeného hit testu.

**Vstupy a typy:** Dvě mutable double pole konfigurace, aktuální size a požadovaná poloha.

**Výstup:** RenderProxyBox _RenderExpandedHitArea.

**Postup a větve:** Kompozit obsahuje constructor, dva settery, hitRect a hitTest. Nemá vlastní layout override; svislé rozšíření patří jen hit regionu.

**Vedlejší účinky:** Při hit testu deleguje zápis do BoxHitTestResult super třídě.

**Chyby a meze:** Žádná validace extrémních/NaN nebo záporných parametrů a žádná automatická změna rozměru dítěte.

**Volající a návaznosti:** ExpandedHitArea.create/updateRenderObject.

**Čas a souběh:** Geometrie se odvozuje z aktuální size a polí při čtení.

**Konkrétní příklad — NOT_EXECUTED:** Rozměr dítěte je 100 × 20, minHeight 48, extendBelow 10.

**Očekávaný výsledek podle zdroje:** Hit obal může mít region(0,-18,100,30); původní layout zůstává 100 × 20, pokud jej framework takto rozložil.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-a5085b47b21beb82"></a>
## `_RenderExpandedHitArea.new`

**ID:** `SYMBOL-a5085b47b21beb82` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:127–131`.

```dart
_RenderExpandedHitArea({
    required double minHeight,
    required double extendBelow,
  })  : _minHeight = minHeight,
        _extendBelow = extendBelow;
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
_RenderExpandedHitArea({required double minHeight, required double extendBelow});
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `_minHeight` | `double` | mutable; required constructor minHeight |
| `_extendBelow` | `double` | mutable; required constructor extendBelow |

**Účel:** Uloží konfiguraci privátního renderu.

**Vstupy a typy:** Required named double minHeight a extendBelow.

**Výstup:** _RenderExpandedHitArea.

**Postup a větve:** Inicializuje _minHeight a _extendBelow přímo z argumentů.

**Vedlejší účinky:** Bez výpočtu size, layoutu nebo hit testu.

**Chyby a meze:** Nemá clamp nebo assert pro argumenty.

**Volající a návaznosti:** ExpandedHitArea.createRenderObject.

**Čas a souběh:** Jednorázová inicializace; pozdější settery mohou hodnoty změnit.

**Konkrétní příklad — NOT_EXECUTED:** Předá se minHeight 48 a extendBelow 10.

**Očekávaný výsledek podle zdroje:** Pole jsou 48 a 10; zatím nebyl ověřen žádný dotyk.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-90f809bbacb5974f"></a>
## `_RenderExpandedHitArea.minHeight`

**ID:** `SYMBOL-90f809bbacb5974f` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:134–134`.

```dart
set minHeight(double v) => _minHeight = v;
```

**Účel:** Změní cílovou výšku hit regionu.

**Vstupy a typy:** double v.

**Výstup:** Setter bez návratové hodnoty.

**Postup a větve:** Prosté _minHeight=v, bez porovnání nebo invalidace layoutu.

**Vedlejší účinky:** Změna privátního pole.

**Chyby a meze:** Nevaliduje v; nevolá markNeedsLayout/markNeedsPaint.

**Volající a návaznosti:** ExpandedHitArea.updateRenderObject.

**Čas a souběh:** Nová hodnota je čtena dalším hitRect.

**Konkrétní příklad — NOT_EXECUTED:** Setter dostane 60 místo 48.

**Očekávaný výsledek podle zdroje:** Pole se změní na 60; setter sám nemění size dítěte.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-a39dfa7742d39444"></a>
## `_RenderExpandedHitArea.extendBelow`

**ID:** `SYMBOL-a39dfa7742d39444` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:137–137`.

```dart
set extendBelow(double v) => _extendBelow = v;
```

**Účel:** Změní část svislého rozšíření umístěnou pod dítě.

**Vstupy a typy:** double v.

**Výstup:** Setter bez návratové hodnoty.

**Postup a větve:** Prosté _extendBelow=v. Getter později používá min(v,extra), nikoli obecný clamp od 0.

**Vedlejší účinky:** Změna privátního pole.

**Chyby a meze:** Záporný v není zde odmítnut; nejde o validovaný podíl nebo automatickou ochranu geometrie.

**Volající a návaznosti:** ExpandedHitArea.updateRenderObject.

**Čas a souběh:** Synchronní, bez vlastní fronty nebo timeru.

**Konkrétní příklad — NOT_EXECUTED:** Setter dostane 0 místo 10.

**Očekávaný výsledek podle zdroje:** Příští getter při kladném extra přiřadí vše nad dítě, nikoli pod něj.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-c88f7b3b6057bf79"></a>
## `_RenderExpandedHitArea.hitRect`

**ID:** `SYMBOL-c88f7b3b6057bf79` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:140–145`.

```dart
Rect get hitRect {
```

**Účel:** Vypočítá rozšířený obdélník v lokálních souřadnicích.

**Vstupy a typy:** Aktuální size, _minHeight a _extendBelow.

**Výstup:** Rect.

**Postup a větve:** extra=max(0,minHeight-height), below=min(extendBelow,extra), above=extra-below; vrátí Rect.fromLTRB(0,-above,width,height+below). Šířka zůstává beze změny.

**Vedlejší účinky:** Bez mutace size nebo uložených hodnot.

**Chyby a meze:** ExtendBelow se neomezuje na nejméně 0; hodnoty nejsou obecně validované. Rodič může vnější hit odmítnout ještě před tímto renderem.

**Volající a návaznosti:** hitTest při bodu mimo původní size.

**Čas a souběh:** Přepočet při každém čtení, bez cache.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická size 100 × 20, minHeight 48, extendBelow 10.

**Očekávaný výsledek podle zdroje:** extra 28, below 10, above 18, obdélník(0,-18,100,30).

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-6c0ad56889b6c09b"></a>
## `_RenderExpandedHitArea.hitTest`

**ID:** `SYMBOL-6c0ad56889b6c09b` · **Zdroj:** `mobile/lib/presentation/pages/dashboard/chart_smoothing_legend.dart:148–156`.

```dart
bool hitTest(BoxHitTestResult result, {required Offset position}) {
```

**Účel:** Otestuje původní nebo rozšířenou svislou oblast.

**Vstupy a typy:** BoxHitTestResult result a required Offset position.

**Výstup:** bool podle výsledku delegovaného super.hitTest nebo false.

**Postup a větve:** Uvnitř původní size deleguje beze změny. Jinak mimo hitRect nebo při empty size vrací false. Ve vnějším přijatém pásu ponechá dx a nastaví dy=height/2, potom deleguje super.

**Vedlejší účinky:** Případné hit entries přidá delegovaný super; neodesílá přímo tap callback.

**Chyby a meze:** Žádný horizontální růst; pokud child/IgnorePointer hit nepřijme, render sám úspěch nevynutí. Nejde o provedený test zařízení.

**Volající a návaznosti:** Flutter hit-testing přes ExpandedHitArea.

**Čas a souběh:** Synchronní výpočet z aktuální geometrie.

**Konkrétní příklad — NOT_EXECUTED:** Size 100 × 20 a přijatý rozšířený bod(80,-5).

**Očekávaný výsledek podle zdroje:** Při zahrnutí do hitRect se super testuje v(80,10). Bod s x 150 se tímto svislým rozšířením nestane platným.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-5a471b945d10e581"></a>
## `TirBar`

**ID:** `SYMBOL-5a471b945d10e581` · **Zdroj:** `mobile/lib/presentation/widgets/ds/tir_bar.dart:10–123`.

```dart
class TirBar extends StatelessWidget {
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `inPct` | `double` | required; dodaná procenta v cíli |
| `lowPct` | `double` | required; dodaná procenta pod cílem |
| `highPct` | `double` | required; dodaná procenta nad cílem |
| `height` | `double` | default 14; logická výška |
| `showLegend` | `bool` | defaulttrue; řídí i TITR řádek |
| `labelIn` | `String?` | null=lokalizační fallback |
| `labelLow` | `String?` | null=lokalizační fallback |
| `labelHigh` | `String?` | null=lokalizační fallback |
| `titrPct` | `double?` | null=skrýt;0 je zadaná hodnota |

**Účel:** Zobrazí již dodané podíly glykémie v cíli, pod a nad cílem.

**Vstupy a typy:** Tři required double procenta, height, showLegend,3 nullablelabels anullable titrPct.

**Výstup:** StatelessWidget TirBar.

**Postup a větve:** Kompozit vlastní constructor, build a _fmt, používá privátní _LegendItem. Neodvozuje procenta z měření, coverage ani algoritmus TIR.

**Vedlejší účinky:** Žádné I/O, DB nebo výpočet zdravotní metriky.

**Chyby a meze:** Nekontroluje součet 100 ani interval 0–100 a nevynucuje skutečná data. Barvy jsou prezentační tokeny.

**Volající a návaznosti:** Dashboard _TirCard a tirBarStatistik v inzulinových Statistikách s jiným původem vstupů.

**Čas a souběh:** Bez timeru nebo stáří dat.

**Konkrétní příklad — NOT_EXECUTED:** Předá se inPct 0,lowPct 0,highPct 0 a titrPct 0.

**Očekávaný výsledek podle zdroje:** Widget sám ukáže neutrální bar a při legendě i TITR 0; dashboardový rodič může místo celého widgetu zobrazit Bez dat.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-c3a7bd709ac733ec"></a>
## `TirBar.new`

**ID:** `SYMBOL-c3a7bd709ac733ec` · **Zdroj:** `mobile/lib/presentation/widgets/ds/tir_bar.dart:11–22`.

```dart
const TirBar({
    super.key,
    required this.inPct,
    required this.lowPct,
    required this.highPct,
    this.height = 14,
    this.showLegend = true,
    this.labelIn,
    this.labelLow,
    this.labelHigh,
    this.titrPct,
  });
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
const TirBar({Key? key, required double inPct, required double lowPct, required double highPct, double height = 14, bool showLegend = true, String? labelIn, String? labelLow, String? labelHigh, double? titrPct});
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `inPct` | `double` | required; dodaná procenta v cíli |
| `lowPct` | `double` | required; dodaná procenta pod cílem |
| `highPct` | `double` | required; dodaná procenta nad cílem |
| `height` | `double` | default 14; logická výška |
| `showLegend` | `bool` | defaulttrue; řídí i TITR řádek |
| `labelIn` | `String?` | null=lokalizační fallback |
| `labelLow` | `String?` | null=lokalizační fallback |
| `labelHigh` | `String?` | null=lokalizační fallback |
| `titrPct` | `double?` | null=skrýt;0 je zadaná hodnota |

**Účel:** Vytvoří konfiguraci pruhu a legendy procent.

**Vstupy a typy:** Key? key, required double inPct/lowPct/highPct; height 14,showLegendtrue,nullableString labels a double? titrPct.

**Výstup:** TirBar.

**Postup a větve:** Const field-formal přiřazení. Null label znamená pozdější lokalizační default; prázdný string jej nenahradí.

**Vedlejší účinky:** Žádné formátování, vykreslení nebo výpočet procent při konstrukci.

**Chyby a meze:** Nevaliduje konečnost, nezápornost,height ani sum 100. TITRnull se liší od 0.

**Volající a návaznosti:** Oba vlastní aplikační callery pruhu.

**Čas a souběh:** Bez mutable stavu a datové historie.

**Konkrétní příklad — NOT_EXECUTED:** Předá se titrPct 0 a showLegendfalse.

**Očekávaný výsledek podle zdroje:** Argument 0 se uchová, ale build kvůli vypnuté legendě nezobrazí řádek TITR.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-304bbbc12d5f1cf3"></a>
## `TirBar.build`

**ID:** `SYMBOL-304bbbc12d5f1cf3` · **Zdroj:** `mobile/lib/presentation/widgets/ds/tir_bar.dart:43–116`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestaví segmentový bar a případnou legendu.

**Vstupy a typy:** BuildContext a uložená procenta/options.

**Výstup:** ClipRRect bar nebo Column s barem a legendou.

**Postup a větve:** hasData je OR tří pct>0. Bez něj surface2; jinak pozitivní segmenty v pořadí in-low-high, flex=(pct*10).round().clamp(1,1000). showLegendfalse vrátí bar před čtením lokalizace. Jinak 3 legenditems a při titrPct!=null řádek TITR s neutrální `gb.text3`.

**Vedlejší účinky:** Pouze widget tree.

**Chyby a meze:** Flex relativně rozděluje šířku, není ověřený součet 100. Nepozitivní segment chybí v baru, jeho raw číslo ale může být v legendě. Nedefinuje klinický cíl TITR.

**Volající a návaznosti:** Flutter při vykreslení TirBar.

**Čas a souběh:** Synchronní, bez obnovy nebo zdrojové kontroly.

**Konkrétní příklad — NOT_EXECUTED:** Procenta jsou 0,-10,0 a showLegendtrue.

**Očekávaný výsledek podle zdroje:** hasData=false a bar je neutrální, legenda přesto formátuje i -10%; widget číslo neopraví nebo neprokáže platný TIR.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-6c49269285386e9f"></a>
## `TirBar._fmt`

**ID:** `SYMBOL-6c49269285386e9f` · **Zdroj:** `mobile/lib/presentation/widgets/ds/tir_bar.dart:119–122`.

```dart
static String _fmt(double v, AppLocalizations l10n) =>
      v == v.roundToDouble()
          ? v.toStringAsFixed(0)
          : mmolText(v, l10n.localeName.split('_').first);
```

**Účel:** Formátuje procentní číslo do legendy.

**Vstupy a typy:** double v a AppLocalizations l 10 n.

**Výstup:** String bez znaku procenta.

**Postup a větve:** Pokud v==v.roundToDouble(), použije fixed 0. Jinak mmolText s jednou desetinou a language částí localeName.split(_).first. Procentní znak přidává caller.

**Vedlejší účinky:** Jen textový výstup.

**Chyby a meze:** Nepřepočítává procenta, jednotky nebo denominátor; sám nevaliduje rozsah/konečnost. Závisí na přesném rozdělení locale stringu.

**Volající a návaznosti:** Tři položky legendy a volitelný TITR řádek.

**Čas a souběh:** Synchronní, bez cache.

**Konkrétní příklad — NOT_EXECUTED:** v=65.7 a localeName=cs_CZ; druhý vstup v=66.0.

**Očekávaný výsledek podle zdroje:** První výstup 65,7, druhý 66; znak% tato metoda nepřipojí.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-f54513b199f5089e"></a>
## `_LegendItem`

**ID:** `SYMBOL-f54513b199f5089e` · **Zdroj:** `mobile/lib/presentation/widgets/ds/tir_bar.dart:125–152`.

```dart
class _LegendItem extends StatelessWidget {
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `color` | `Color` | required; barva tečky |
| `text` | `String` | required; již hotový text |

**Účel:** Zobrazí jednu barevnou tečku a hotový text legendy.

**Vstupy a typy:** Color color a String text.

**Výstup:** Privátní StatelessWidget _LegendItem.

**Postup a větve:** Kompozit constructor+build. Vstupní color nevybírá podle dat a text neparsuje.

**Vedlejší účinky:** Bez I/O, kliknutí nebo výpočtu metrik.

**Chyby a meze:** Tečka sama není klinické posouzení; prázdný text není odmítnut.

**Volající a návaznosti:** TirBar pro in/low/high a případný neutrální TITR.

**Čas a souběh:** Bez vlastního stavu.

**Konkrétní příklad — NOT_EXECUTED:** Předá se DT.text3 a text TITR 0%.

**Očekávaný výsledek podle zdroje:** Zobrazí neutrálně dodaný text, nevypočítá hodnocení TITR.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-696eba7301844c37"></a>
## `_LegendItem.new`

**ID:** `SYMBOL-696eba7301844c37` · **Zdroj:** `mobile/lib/presentation/widgets/ds/tir_bar.dart:126–126`.

```dart
const _LegendItem({required this.color, required this.text});
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
const _LegendItem({required Color color, required String text});
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `color` | `Color` | required; barva tečky |
| `text` | `String` | required; již hotový text |

**Účel:** Uloží barvu a text položky legendy.

**Vstupy a typy:** Required named Color color a String text.

**Výstup:** _LegendItem.

**Postup a větve:** Const field-formal přiřazení bez transformace.

**Vedlejší účinky:** Žádné I/O nebo layout v constructoru.

**Chyby a meze:** Nevyhodnocuje dostupnost dat ani kontrast.

**Volající a návaznosti:** TirBar.build.

**Čas a souběh:** Bez mutable stavu.

**Konkrétní příklad — NOT_EXECUTED:** Předá se prázdný text a barva.

**Očekávaný výsledek podle zdroje:** Vstupy jsou uchovány, neodvodí se náhradní lokalizovaný popisek.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-00598f1aa7c9a2c6"></a>
## `_LegendItem.build`

**ID:** `SYMBOL-00598f1aa7c9a2c6` · **Zdroj:** `mobile/lib/presentation/widgets/ds/tir_bar.dart:132–151`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vykreslí tečku a text položky.

**Vstupy a typy:** BuildContext a uložená color/text.

**Výstup:** Row(mainAxisSize:min).

**Postup a větve:** Kontejner 9 × 9 s radius 3, mezera 6 a Text ve fontu 12.5/`gb.text2` z tématu.

**Vedlejší účinky:** Pouze vykreslovací popis.

**Chyby a meze:** Nemá vlastní click, procentní formátovač nebo ochranu délky textu.

**Volající a návaznosti:** TirBar.build pro všechny legendové položky.

**Čas a souběh:** Synchronní.

**Konkrétní příklad — NOT_EXECUTED:** Předá se text V cíli 70% a zelená barva.

**Očekávaný výsledek podle zdroje:** Vznikne tečka+text; text se nepřepočítá z jiné řady ani se nepotvrdí zdraví dat.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-a97bde2554269f7f"></a>
## `BigGlucoseReadout`

**ID:** `SYMBOL-a97bde2554269f7f` · **Zdroj:** `mobile/lib/presentation/widgets/ds/big_glucose_readout.dart:10–113`.

```dart
class BigGlucoseReadout extends StatelessWidget {
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `value` | `double` | required; canonical mmol/L |
| `trendText` | `String?` | null=skrýt; předaná Unicode šipka/text |
| `unit` | `String` | default 'mmol/L'; pouhý popisek |
| `sourceLine` | `String?` | null=skrýt; hotový text původu/stáří |
| `targetLow` | `double` | default DT.targetLow |
| `targetHigh` | `double` | default DT.targetHigh |
| `color` | `Color?` | null=barva ze zóny; jinak explicitní override |

**Účel:** Zobrazí velké číslo glykémie, šipku a vedlejší popisek.

**Vstupy a typy:** Required double value v mmol/L, nullable trend/source/color,unitstring,targetLow/High.

**Výstup:** StatelessWidget BigGlucoseReadout.

**Postup a větve:** Kompozit constructor+build. Formátuje číslo a deleguje barvu sdílenému zónovému helperu, pokud není override.

**Vedlejší účinky:** Bez čtení senzoru, DB, alarmu nebo zápisu.

**Chyby a meze:** Nemá timestamp nebo dostupnostní gate. Jednotka je text, ne převod hodnoty.

**Volající a návaznosti:** DashboardPage v jediné readout větvi po nadřazených datech/stáří.

**Čas a souběh:** Bez vlastního timeru, zpracování čerstvosti nebo historie.

**Konkrétní příklad — NOT_EXECUTED:** Český lokalizovaný context; zadá se value=7.2 a unit=mg/dL.

**Očekávaný výsledek podle zdroje:** Zobrazí formát 7,2 s textem mg/dL; widget sám nezmění číslo na 129.6 nebo 130. Jde o kontrakt argumentu, ne běžný caller v Přehledu.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-659b4b53054a23af"></a>
## `BigGlucoseReadout.new`

**ID:** `SYMBOL-659b4b53054a23af` · **Zdroj:** `mobile/lib/presentation/widgets/ds/big_glucose_readout.dart:11–20`.

```dart
const BigGlucoseReadout({
    super.key,
    required this.value,
    this.trendText,
    this.unit = 'mmol/L',
    this.sourceLine,
    this.targetLow = DT.targetLow,
    this.targetHigh = DT.targetHigh,
    this.color,
  });
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
const BigGlucoseReadout({Key? key, required double value, String? trendText, String unit = 'mmol/L', String? sourceLine, double targetLow = DT.targetLow, double targetHigh = DT.targetHigh, Color? color});
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `value` | `double` | required; canonical mmol/L |
| `trendText` | `String?` | null=skrýt; předaná Unicode šipka/text |
| `unit` | `String` | default 'mmol/L'; pouhý popisek |
| `sourceLine` | `String?` | null=skrýt; hotový text původu/stáří |
| `targetLow` | `double` | default DT.targetLow |
| `targetHigh` | `double` | default DT.targetHigh |
| `color` | `Color?` | null=barva ze zóny; jinak explicitní override |

**Účel:** Uloží vstupy velkého zobrazení glykémie.

**Vstupy a typy:** Key? key, required double value, String? trendText, String unit=mmol/L, String? sourceLine, double targetLow/High=DT defaults, Color? color.

**Výstup:** BigGlucoseReadout.

**Postup a větve:** Const constructor uloží hodnotu i texty, defaulty cílů DT jsou 3.9/10.0.

**Vedlejší účinky:** Žádné měření nebo převod při konstrukci.

**Chyby a meze:** Prázdný String není null; konstruktor nevaliduje intervaly ani odpovídající jednotku.

**Volající a návaznosti:** DashboardPage předává canonical reading.value, osobní cíle a podle stáří šedý color/trendnull.

**Čas a souběh:** Bez mutable stavu.

**Konkrétní příklad — NOT_EXECUTED:** Předá se trendText prázdný string a sourceLine null.

**Očekávaný výsledek podle zdroje:** TrendText zůstane nenull a jeho větev může zabrat místo; source řádek se skryje.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-cbc572ed60c8611d"></a>
## `BigGlucoseReadout.build`

**ID:** `SYMBOL-cbc572ed60c8611d` · **Zdroj:** `mobile/lib/presentation/widgets/ds/big_glucose_readout.dart:39–112`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestaví číslo, volitelný nadcílový symbol, trend a zdroj.

**Vstupy a typy:** BuildContext a pole readoutu.

**Výstup:** Row s velkým Text a pravým Column jednotky/zdroje.

**Postup a větve:** c=`color ?? gb.forGlucose(value, low: targetLow, high: targetHigh)` (barva zóny z tématu, prahy beze změny). nadCilem pouze color==null a glucoseZone==high. Číslo mmolUi má jednu desetinu; při nadCilem ▲ s key u14_readout_nad_cilem. TrendText/sourceLine se zobrazí jen když nenull, i při prázdném stringu.

**Vedlejší účinky:** Pouze widget tree.

**Chyby a meze:** Nezkoumá čerstvost ani available data. Explicitní color vypne ▲ i při hodnotě nad high, bez ohledu na shodnou výslednou barvu. Při konečné hodnotě a správně seřazených konečných mezích rovnost cíli v helperu není high.

**Volající a návaznosti:** Flutter přes Dashboard readout větev; caller pro příliš staré měření volí jiný panel.

**Čas a souběh:** Synchronní; stárnutí a opakované buildy řídí okolí.

**Konkrétní příklad — NOT_EXECUTED:** Value 11.0,high 10.0 a explicit `color: DT.text3`.

**Očekávaný výsledek podle zdroje:** Číslo je šedé a ▲ se nezobrazí; widget z override neodvodí čas nebo bezpečnost měření.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-47402d55a335b006"></a>
## `StatusBadgeKind`

**ID:** `SYMBOL-47402d55a335b006` · **Zdroj:** `mobile/lib/presentation/widgets/ds/status_badge.dart:8–8`.

```dart
enum StatusBadgeKind { good, warn, bad, neutral, info }
```

**Účel:** Vyjmenuje pět prezentačních variant štítku.

**Vstupy a typy:** Bez vstupů; good,warn,bad,neutral,info.

**Výstup:** StatusBadgeKind.

**Postup a větve:** Enum je klíč pro switch barev, bez rozhodování ze senzorových dat.

**Vedlejší účinky:** Žádné I/O nebo kontrola dostupnosti.

**Chyby a meze:** good není lékařský závěr, online probe nebo vlastní validace aplikace.

**Volající a návaznosti:** StatusBadge.kind, defaultneutral.

**Čas a souběh:** Konstantní metadata, bez časových přechodů.

**Konkrétní příklad — NOT_EXECUTED:** Caller zvolí StatusBadgeKind.good pro libovolný text.

**Očekávaný výsledek podle zdroje:** Volba určí tokeny barev, ne ověření správnosti textu nebo dat.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-f135a541652e92d0"></a>
## `StatusBadge`

**ID:** `SYMBOL-f135a541652e92d0` · **Zdroj:** `mobile/lib/presentation/widgets/ds/status_badge.dart:10–60`.

```dart
class StatusBadge extends StatelessWidget {
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `label` | `String` | required; hotový text |
| `kind` | `StatusBadgeKind` | default neutral |
| `icon` | `IconData?` | defaultnull; bez ikony |

**Účel:** Představuje obecný barevný štítek s volitelnou ikonou.

**Vstupy a typy:** Required String label, kindneutral a IconData? icon; optionalKey.

**Výstup:** StatelessWidget StatusBadge.

**Postup a větve:** Kompozit constructor+build. Exportovaný v ds.dart; omezený mobile/lib literal search nezjistil současný instanční caller mimo constructor.

**Vedlejší účinky:** Bez I/O, click callbacku nebo timestampu.

**Chyby a meze:** Export/reusable existence neprokazuje aktivní trasu uživatele. Význam labelu a kindu dodává caller.

**Volající a návaznosti:** Barrel ds.dart; žádnou konkrétní současnou obrazovku pro tento typ nedokládáme.

**Čas a souběh:** Bez vlastního stavu a refresh.

**Konkrétní příklad — NOT_EXECUTED:** Vytvoří se StatusBadge(label:Synchronizuji,kind:info).

**Očekávaný výsledek podle zdroje:** Vznikne prezentační objekt, ne nový sync nebo potvrzené spojení.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-2731f0ee970763cd"></a>
## `StatusBadge.new`

**ID:** `SYMBOL-2731f0ee970763cd` · **Zdroj:** `mobile/lib/presentation/widgets/ds/status_badge.dart:11–16`.

```dart
const StatusBadge({
    super.key,
    required this.label,
    this.kind = StatusBadgeKind.neutral,
    this.icon,
  });
```

**Rozšířený typový kontrakt konstruktoru nebo cílové rozhraní callbacku:**

```text
const StatusBadge({Key? key, required String label, StatusBadgeKind kind = StatusBadgeKind.neutral, IconData? icon});
```

**Vlastněná pole:**

| Pole | Typ | Význam a default |
|---|---|---|
| `label` | `String` | required; hotový text |
| `kind` | `StatusBadgeKind` | default neutral |
| `icon` | `IconData?` | defaultnull; bez ikony |

**Účel:** Uloží text, variantu a případnou ikonu štítku.

**Vstupy a typy:** Key? key, required String label, StatusBadgeKind kind=neutral, IconData? icon.

**Výstup:** StatusBadge.

**Postup a větve:** Const field-formal přiřazení.

**Vedlejší účinky:** Žádná změna služby nebo aplikace.

**Chyby a meze:** Prázdný label není odmítnut; defaultneutral nevypovídá o dostupnosti dat.

**Volající a návaznosti:** Případný budoucí/reusable caller přes ds.dart; současný instanční caller není doložen.

**Čas a souběh:** Bez mutable stavu.

**Konkrétní příklad — NOT_EXECUTED:** Předá se pouze label Test.

**Očekávaný výsledek podle zdroje:** Kind bude neutral,iconnull; konstruktor nic nekontroluje na síti.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

<a id="symbol-c8050e896d175b26"></a>
## `StatusBadge.build`

**ID:** `SYMBOL-c8050e896d175b26` · **Zdroj:** `mobile/lib/presentation/widgets/ds/status_badge.dart:23–59`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Vykreslí štítek podle předaného kindu.

**Vstupy a typy:** BuildContext a label/kind/icon.

**Výstup:** Container s pill dekorací a kompaktním Row.

**Postup a větve:** Switch: good=(gluInTint,good),warn=(gluHighTint,warn),bad=(gluLowTint,bad),neutral=(surface3,text 2),info=(infoTint,info). Padding 10/4, radiusrPill, volitelná ikona 13+mezera 5, textfont 11.5/700 a letterSpacing 0.2.

**Vedlejší účinky:** Pouze widget tree, bez interakčního callbacku.

**Chyby a meze:** Žádná datová brána, výpočet alarmu nebo vlastní Semantics button. Zelená/tónované pozadí je převzatá vizuální volba.

**Volající a návaznosti:** Flutter při použití StatusBadge; dnešní instanční caller v omezeném lib hledání není doložen.

**Čas a souběh:** Synchronní.

**Konkrétní příklad — NOT_EXECUTED:** Label Test,kindneutral,iconnull.

**Očekávaný výsledek podle zdroje:** Použije surface3/text 2 a pouze text, bez ikonové mezery nebo spuštění akce.

**Souvislosti:** [Souvislé vysvětlení](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md) · [Obrazovka a callerové](prehled-reference.md) · [Pravidla hodnot](../../medicina/zobrazeni-prehledu.md).

