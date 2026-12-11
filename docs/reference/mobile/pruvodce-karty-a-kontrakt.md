# Sdílené karty a kontrakt kroků průvodce: všech 26 definic

[Technický tok](../../technika/pruvodce-karty-a-kontrakt.md) · [Navigace](../../technika/pruvodce-navigace.md) · [První nastavení](../../uzivatel/prvni-spusteni.md) · [Baterie a Nerušit](pruvodce-v2-pero-dnd-baterie.md)

Vlastní rozsah tvoří celé `wizard_education.dart` (226 řádků) a `wizard_step.dart` (75 řádků), doslovně čtené 5. listopadu 2026. Mají 26 existujících identit: sedm tříd, sedm konstruktorů, devět metod, dva gettery a enum. Předávaný `VoidCallback` není nová anonymní funkce. Abstraktní deklarace mají smlouvu, nikoli vymyšlené vykonané tělo.

Každá karta rozlišuje vstup, výstup, chyby, životnost, použití a konkrétní očekávání `NOT_EXECUTED`. Tyto komponenty nezjišťují skutečná oprávnění, nevyvolávají nastavení Androidu a neposuzují klinickou nebo právní správnost textů.

## Pole a úplné typy

| Vlastník | Pole | Typ | Požadavek / výchozí hodnota |
|---|---|---|---|
| `WizardHowItWorksCard` | `text` | `String` | povinné |
| `WizardDoDontCard` | `doItems` | `List<String>` | const [] |
| `WizardDoDontCard` | `dontItems` | `List<String>` | const [] |
| `WizardLearnMore` | `title` | `String` | povinné |
| `WizardLearnMore` | `body` | `String` | povinné |
| `WizardPermissionRow` | `icon` | `IconData` | povinné |
| `WizardPermissionRow` | `label` | `String` | povinné |
| `WizardPermissionRow` | `granted` | `bool?` | povinné, smí být null |
| `WizardPermissionRow` | `grantedText` | `String` | povinné |
| `WizardPermissionRow` | `missingText` | `String` | povinné |
| `WizardPermissionRow` | `unknownText` | `String` | povinné |
| `WizardPermissionRow` | `actionLabel` | `String` | povinné |
| `WizardPermissionRow` | `busy` | `bool` | povinné |
| `WizardPermissionRow` | `onPressed` | `VoidCallback` | povinné |
| `WizardDisclaimerFooter` | `text` | `String` | povinné |
| `WizardStepContext` | `isAndroid` | `bool` | povinné |
| `WizardStepContext` | `hasRescueCatalog` | `bool` | false |

Reference polí jsou final; u seznamů to neznamená hlubokou neměnnost předaného seznamu. Widget konstruktory navíc přijímají volitelné `Key? key` přes `super.key`. `WizardStep` nemá vlastní datová pole, enum má tři pojmenované hodnoty.

## Rozcestník

- [`WizardHowItWorksCard`](#symbol-554e68d535b751cf)
- [`WizardHowItWorksCard.new`](#symbol-ba84b837685af47b)
- [`WizardHowItWorksCard.build`](#symbol-217487f73e011002)
- [`WizardDoDontCard`](#symbol-462d2bcbb3655128)
- [`WizardDoDontCard.new`](#symbol-720e86eee6173486)
- [`WizardDoDontCard.build`](#symbol-92a402c7eb6ae40e)
- [`WizardDoDontCard._bullet`](#symbol-f631a9dc27839359)
- [`WizardLearnMore`](#symbol-5bd7a1bca4b03a3f)
- [`WizardLearnMore.new`](#symbol-d98be177515429fd)
- [`WizardLearnMore.build`](#symbol-00594976296fd554)
- [`WizardPermissionRow`](#symbol-09ee22e749afa728)
- [`WizardPermissionRow.new`](#symbol-7ca3fccba82d84f4)
- [`WizardPermissionRow.build`](#symbol-614d139b6c9ca31f)
- [`WizardDisclaimerFooter`](#symbol-a7774e70780ae252)
- [`WizardDisclaimerFooter.new`](#symbol-4267b86073b97437)
- [`WizardDisclaimerFooter.build`](#symbol-bd307e0675fd35f5)
- [`WizardStep`](#symbol-4e0bf87372c9a43a)
- [`WizardStep.new`](#symbol-b8c136a90ade2baa)
- [`WizardStep.id`](#symbol-b643003fc3aecb8f)
- [`WizardStep.title`](#symbol-fe047b1774952d60)
- [`WizardStep.optional`](#symbol-b71e9fb200f73ac6)
- [`WizardStep.showFor`](#symbol-4679decd08dbbf85)
- [`WizardStep.build`](#symbol-e7a5f19e8c5facde)
- [`WizardStepContext`](#symbol-734b6be6e55c63bf)
- [`WizardStepContext.new`](#symbol-c91ad24cc2ebcd40)
- [`StepStatus`](#symbol-899620bbc15ba188)

<a id="symbol-554e68d535b751cf"></a>

## `WizardHowItWorksCard`

**Úplná deklarace / smlouva:** `class WizardHowItWorksCard extends StatelessWidget`

**Parametry a typy:** Jedno pole String text; konstruktor má navíc volitelné Key? key.

**Účel:** Sdílí podobu informační karty mezi kroky.

**Tok a rozhodování:** Konstruktor uloží text; build skládá informativní ikonu a text z dodaného parametru. Lokalizaci vybírá volající.

**Výstup:** StatelessWidget bez výsledku oprávnění či potvrzení úkonu.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Prázdný text se neodmítá ani nenahrazuje. Klinický obsah se zde neposuzuje.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Například kroky battery, dnd, cgm_source, cgm_connect, appointment, rescue, profile, supplies a další aktuální V2 kroky.

**Příklad `WUI-01`, `NOT_EXECUTED`:** Dodaný text Rada A se vykreslí jako obsah karty, nikoli jako zápis splnění kroku.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
class WizardHowItWorksCard extends StatelessWidget {
  const WizardHowItWorksCard({super.key, required this.text});

```

<a id="symbol-ba84b837685af47b"></a>

## `WizardHowItWorksCard.new`

**Úplná deklarace / smlouva:** `const WizardHowItWorksCard({super.key, required this.text});`

**Parametry a typy:** Key? key je volitelný; String text je povinný a nenull.

**Účel:** Vytvoří kartu s textem od volajícího.

**Tok a rozhodování:** Uloží text do final pole a key předá předkovi. Nemá defaultní větu ani překladový lookup.

**Výstup:** Instance WizardHowItWorksCard.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Netrimuje, neověřuje délku a neposkytuje fallback prázdného textu.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Konkrétní kroky při stavbě svého UI.

**Příklad `WUI-02`, `NOT_EXECUTED`:** text="" je platný parametr; konstruktor z něj nevyrobí vysvětlení ani chybu.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  const WizardHowItWorksCard({super.key, required this.text});
```

<a id="symbol-217487f73e011002"></a>

## `WizardHowItWorksCard.build`

**Úplná deklarace / smlouva:** `Widget build(BuildContext context)`

**Parametry a typy:** BuildContext context; čte Theme a vlastní String text.

**Účel:** Sestaví informační panel v aktuálním tématu.

**Tok a rozhodování:** Card má primaryContainer a elevation 0, Padding 14 a Row s ikonou info_outline 20, mezerou 10 a Expanded Text. Text používá bodyMedium s barvou onPrimaryContainer, pokud styl existuje.

**Výstup:** Widget Card; žádný bool o tom, zda čtenář radu pochopil.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Nemá vlastní catch ani kontrolu rozložení dlouhého textu; chybějící nullable textový styl není nahrazen jiným explicitním stylem.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Flutter lifecycle při vykreslení karty v kroku.

**Příklad `WUI-03`, `NOT_EXECUTED`:** Změna předaného textu při novém sestavení změní obsah; build nečte server ani neoznamuje souhlas.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  Widget build(BuildContext context) {
    final scheme = Theme.of(context).colorScheme;
    return Card(
      color: scheme.primaryContainer,
      elevation: 0,
      child: Padding(
        padding: const EdgeInsets.all(14),
        child: Row(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Icon(Icons.info_outline,
                size: 20, color: scheme.onPrimaryContainer,),
            const SizedBox(width: 10),
            Expanded(
              child: Text(
                text,
                style: Theme.of(context).textTheme.bodyMedium?.copyWith(
                      color: scheme.onPrimaryContainer,
                    ),
              ),
            ),
          ],
        ),
      ),
    );
  }
```

<a id="symbol-462d2bcbb3655128"></a>

## `WizardDoDontCard`

**Úplná deklarace / smlouva:** `class WizardDoDontCard extends StatelessWidget`

**Parametry a typy:** Dvě pole `List<String>` doItems a dontItems.

**Účel:** Sjednotí pozitivní a varovné odrážky bez znalosti jejich odborného obsahu.

**Tok a rozhodování:** Build nejprve vypíše doItems s kladnou ikonou, potom dontItems se zápornou; každý řádek deleguje _bullet.

**Výstup:** StatelessWidget; pořadí položek není výsledek jejich validace.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Seznamy se nekopírují, nejsou automaticky hluboce neměnné a položky se nefiltrují.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Například welcome_step, rescue_step, target_range_step, thresholds_step a cgm_connect_step.

**Příklad `WUI-04`, `NOT_EXECUTED`:** Dva pozitivní a jeden záporný text vytvoří tři řádky v tomto pořadí, bez třídění nebo deduplikace.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
class WizardDoDontCard extends StatelessWidget {
  const WizardDoDontCard({
    super.key,
```

<a id="symbol-720e86eee6173486"></a>

## `WizardDoDontCard.new`

**Úplná deklarace / smlouva:** `const WizardDoDontCard({super.key, this.doItems = const [], this.dontItems = const []});`

**Parametry a typy:** Key? key volitelný; `List<String>` doItems = const []; `List<String>` dontItems = const [].

**Účel:** Vytvoří kartu se dvěma samostatnými seznamy.

**Tok a rozhodování:** Omitted argument použije prázdný konstantní seznam; dodaný seznam pouze uloží do final reference.

**Výstup:** Instance WizardDoDontCard.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Final reference nečiní dodaný proměnlivý seznam neměnným; konstruktor nekontroluje položky.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Volající V2 kroky při sestavování edukačních karet.

**Příklad `WUI-05`, `NOT_EXECUTED`:** Bez obou seznamů vznikne karta bez odrážek; konstruktor nepřidává výchozí varování.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  const WizardDoDontCard({
    super.key,
    this.doItems = const [],
    this.dontItems = const [],
  });
```

<a id="symbol-92a402c7eb6ae40e"></a>

## `WizardDoDontCard.build`

**Úplná deklarace / smlouva:** `Widget build(BuildContext context)`

**Parametry a typy:** BuildContext context, dvě pole `List<String>`.

**Účel:** Promítne seznamy do vizuálně odlišených odrážek.

**Tok a rozhodování:** Card používá tertiaryContainer, elevation 0 a Padding 14. Do sloupce vloží všechny doItems s check_circle_outline/onTertiaryContainer a následně všechny dontItems s cancel_outlined/error.

**Výstup:** Widget Card s Column v pořadí seznamů.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Neodstraňuje prázdné nebo duplicitní texty a neověřuje klinickou správnost.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Framework pro WizardDoDontCard; uvnitř skutečně volá _bullet pro každou položku.

**Příklad `WUI-06`, `NOT_EXECUTED`:** Stejný text v doItems i dontItems zůstane dvakrát s odlišnou ikonou.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  Widget build(BuildContext context) {
    final scheme = Theme.of(context).colorScheme;
    return Card(
      color: scheme.tertiaryContainer,
      elevation: 0,
      child: Padding(
        padding: const EdgeInsets.all(14),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            for (final item in doItems)
              _bullet(context, Icons.check_circle_outline, item,
                  scheme.onTertiaryContainer,),
            for (final item in dontItems)
              _bullet(context, Icons.cancel_outlined, item, scheme.error),
          ],
        ),
      ),
    );
  }
```

<a id="symbol-f631a9dc27839359"></a>

## `WizardDoDontCard._bullet`

**Úplná deklarace / smlouva:** `Widget _bullet(BuildContext context, IconData icon, String text, Color color,)`

**Parametry a typy:** Čtyři povinné poziční parametry: BuildContext context, IconData icon, String text, Color color.

**Účel:** Vytvoří jediný řádek odrážky.

**Tok a rozhodování:** Padding vertical 3 obsahuje Row s horním zarovnáním, ikonou 18 v předané barvě, mezerou 8 a Expanded Text se stylem bodySmall. Předaná barva patří ikoně; text nedostane vlastní color argument.

**Výstup:** Widget Padding s jedním řádkem.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Neověřuje prázdnotu, délku nebo význam textu.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Jen WizardDoDontCard.build v obou for větvích.

**Příklad `WUI-07`, `NOT_EXECUTED`:** Barva error změní ikonu odrážky; tato metoda sama explicitně neobarví text stejnou barvou.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  Widget _bullet(
      BuildContext context, IconData icon, String text, Color color,) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 3),
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Icon(icon, size: 18, color: color),
          const SizedBox(width: 8),
          Expanded(
            child: Text(text, style: Theme.of(context).textTheme.bodySmall),
          ),
        ],
      ),
    );
  }
```

<a id="symbol-5bd7a1bca4b03a3f"></a>

## `WizardLearnMore`

**Úplná deklarace / smlouva:** `class WizardLearnMore extends StatelessWidget`

**Parametry a typy:** Dvě pole String title a String body.

**Účel:** Předá delší vysvětlení standardní rozbalovací komponentě.

**Tok a rozhodování:** Konstruktor uchová nadpis a tělo, build použije ExpansionTile. Vlastní třída nemá State, controller ani ukládání rozbalení.

**Výstup:** StatelessWidget s rozbalovacím obsahem řízeným frameworkem.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Nezjišťuje, zda čtenář obsah otevřel nebo přečetl.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** battery_step, dnd_step, pen_step a profilové rozšířené vysvětlení.

**Příklad `WUI-08`, `NOT_EXECUTED`:** Zobrazený nadpis ještě neprokazuje, že je tělo rozbalené nebo odborně schválené.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
class WizardLearnMore extends StatelessWidget {
  const WizardLearnMore({super.key, required this.title, required this.body});

```

<a id="symbol-d98be177515429fd"></a>

## `WizardLearnMore.new`

**Úplná deklarace / smlouva:** `const WizardLearnMore({super.key, required this.title, required this.body});`

**Parametry a typy:** Key? key volitelný; String title a String body povinné, nenull.

**Účel:** Sváže rozbalovací nadpis s dodaným tělem.

**Tok a rozhodování:** Převezme texty beze změny, bez vlastní lokalizace nebo validace.

**Výstup:** Instance WizardLearnMore.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Ani prázdný title/body nemá vlastní fallback.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Volající krok vybírá lokalizované nebo připravené texty.

**Příklad `WUI-09`, `NOT_EXECUTED`:** Prázdné body zůstane prázdné; konstruktor nevygeneruje další návod.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  const WizardLearnMore({super.key, required this.title, required this.body});
```

<a id="symbol-00594976296fd554"></a>

## `WizardLearnMore.build`

**Úplná deklarace / smlouva:** `Widget build(BuildContext context)`

**Parametry a typy:** BuildContext context; čte Theme, title a body.

**Účel:** Sestaví rozbalovací text bez dělení novou stránkou.

**Tok a rozhodování:** Obalí ExpansionTile lokálním Theme s transparentním dividerColor. Tile má tilePadding zero, childrenPadding bottom 8, title v labelLarge a tělo zarovnané vlevo v bodySmall. Nepředává onExpansionChanged, controller ani vlastní perzistenci.

**Výstup:** Widget Theme s ExpansionTile.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Nedokládá skutečné otevření, čitelnost na zařízení ani uložení stavu rozbalení do aplikace.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Flutter při sestavení WizardLearnMore.

**Příklad `WUI-10`, `NOT_EXECUTED`:** Klepnutí a stav rozbalení řeší ExpansionTile; tento build neukládá dokončený krok ani souhlas.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  Widget build(BuildContext context) {
    return Theme(
      data: Theme.of(context).copyWith(dividerColor: Colors.transparent),
      child: ExpansionTile(
        tilePadding: EdgeInsets.zero,
        childrenPadding: const EdgeInsets.only(bottom: 8),
        title: Text(title, style: Theme.of(context).textTheme.labelLarge),
        children: [
          Align(
            alignment: Alignment.centerLeft,
            child: Text(body, style: Theme.of(context).textTheme.bodySmall),
          ),
        ],
      ),
    );
  }
```

<a id="symbol-09ee22e749afa728"></a>

## `WizardPermissionRow`

**Úplná deklarace / smlouva:** `class WizardPermissionRow extends StatelessWidget`

**Parametry a typy:** Devět polí: IconData icon; String label; bool? granted; String grantedText, missingText, unknownText, actionLabel; bool busy; VoidCallback onPressed.

**Účel:** Oddělí prezentaci oprávnění od jeho zjišťování a vyžádání.

**Tok a rozhodování:** Rozlišuje true, false a null předaného granted. Pro false/null může předat akci, busy řídí její dostupnost. Sama žádný systémový stav nezjišťuje.

**Výstup:** StatelessWidget s texty a ovládáním podle parametrů.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Null znamená jiný text než false; není převáděn na povoleno. Povolení notifikací ani doručení alarmu se z karty neprokazuje.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Dva řádky battery_step a řádek dnd_step; volající předávají vlastní výsledky a obsluhy.

**Příklad `WUI-11`, `NOT_EXECUTED`:** granted=null a busy=false nabídne akci s unknownText; nejde o potvrzené zamítnutí ani povolení.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
class WizardPermissionRow extends StatelessWidget {
  const WizardPermissionRow({
    super.key,
```

<a id="symbol-7ca3fccba82d84f4"></a>

## `WizardPermissionRow.new`

**Úplná deklarace / smlouva:** `const WizardPermissionRow({super.key, required this.icon, required this.label, required this.granted, required this.grantedText, required this.missingText, required this.unknownText, required this.actionLabel, required this.busy, required this.onPressed,});`

**Parametry a typy:** Volitelné Key? key; povinné IconData icon, String label, bool? granted, String grantedText, String missingText, String unknownText, String actionLabel, bool busy, VoidCallback onPressed.

**Účel:** Vytvoří řádek s úplně předaným stavem i akcí.

**Tok a rozhodování:** Nullable granted je přesto povinný parametr; null se musí předat výslovně. Všechna pole jsou final, bez výchozích textů nebo vlastního busy cyklu.

**Výstup:** Instance WizardPermissionRow.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Nepovinný výsledek zjištění neznamená nepovinný parametr; onPressed zůstává nenull i při následném skrytí tlačítka.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** battery_step a dnd_step při sestavení řádků.

**Příklad `WUI-12`, `NOT_EXECUTED`:** Explicitní granted=null je platný neznámý stav; vynechání povinného argumentu není jeho náhrada.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  const WizardPermissionRow({
    super.key,
    required this.icon,
    required this.label,
    required this.granted,
    required this.grantedText,
    required this.missingText,
    required this.unknownText,
    required this.actionLabel,
    required this.busy,
    required this.onPressed,
  });
```

<a id="symbol-614d139b6c9ca31f"></a>

## `WizardPermissionRow.build`

**Úplná deklarace / smlouva:** `Widget build(BuildContext context)`

**Parametry a typy:** BuildContext context a všech devět polí; onPressed má typ VoidCallback.

**Účel:** Ukáže správný stavový text a případnou dostupnou akci.

**Tok a rozhodování:** ok je pouze granted==true. Null vybere unknownText, true grantedText a false missingText. True používá kladné ikony/barvy a tlačítko vůbec nevytvoří. False i null používají error ikony/barvy a tlačítko. Busy ve větvi !ok nastaví onPressed=null a spinner, jinak předá onPressed a settings ikonu.

**Výstup:** Widget Card; nejde o nový dotaz na Android.

**Účinky:** Při sestavení nevolá callback. Jen předává nebo potlačuje jeho referenci; žádné úložiště, systémový dialog ani síť.

**Chyby a nepřítomné údaje:** Busy ani vypnutí tlačítka samo neprokazuje běžící nebo úspěšný systémový požadavek. Texty a ikony nejsou sonda připojení.

**Čas a životnost:** Nemá vlastní async/await, catch ani přepínání busy. VoidCallback neposkytuje výsledek Future; životnost a chyby obsluhy patří volajícímu.

**Volající a použití:** Framework; callback předaný volajícím se může spustit až při stisku dostupného tlačítka.

**Příklad `WUI-13`, `NOT_EXECUTED`:** granted=true a busy=true stále nevykreslí tlačítko ani spinner. Null a busy=true má unknownText, vypnutou akci a spinner.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  Widget build(BuildContext context) {
    final scheme = Theme.of(context).colorScheme;
    final ok = granted == true;
    final subtitle = granted == null
        ? unknownText
        : (ok ? grantedText : missingText);
    return Card(
      elevation: 0,
      color: ok ? scheme.primaryContainer : scheme.surfaceContainerHighest,
      child: Padding(
        padding: const EdgeInsets.fromLTRB(12, 8, 12, 8),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            ListTile(
              contentPadding: EdgeInsets.zero,
              leading: Icon(icon, color: ok ? scheme.primary : scheme.error),
              title: Text(label),
              subtitle: Text(subtitle),
              trailing: Icon(
                ok ? Icons.check_circle : Icons.error_outline,
                color: ok ? scheme.primary : scheme.error,
              ),
            ),
            if (!ok)
              SizedBox(
                width: double.infinity,
                child: FilledButton.icon(
                  onPressed: busy ? null : onPressed,
                  icon: busy
                      ? const SizedBox(
                          width: 18,
                          height: 18,
                          child: CircularProgressIndicator(strokeWidth: 2),
                        )
                      : const Icon(Icons.settings),
                  label: Text(actionLabel),
                ),
              ),
          ],
        ),
      ),
    );
  }
```

<a id="symbol-a7774e70780ae252"></a>

## `WizardDisclaimerFooter`

**Úplná deklarace / smlouva:** `class WizardDisclaimerFooter extends StatelessWidget`

**Parametry a typy:** Jedno pole String text; konstruktor přijímá navíc Key? key.

**Účel:** Zobrazí patičku se sdělením dodaným shellem.

**Tok a rozhodování:** Nedrží stav přečtení, checkbox ani logiku souhlasu; build pouze vykreslí text.

**Výstup:** StatelessWidget bez právního nebo klinického schválení.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Název disclaimer ani přítomnost textu nenahrazují souhlas nebo posouzení vhodnosti obsahu.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** wizard_v2_page předává l10n.wizardV2Disclaimer pod PageView.

**Příklad `WUI-14`, `NOT_EXECUTED`:** Viditelná patička neznamená uložené potvrzení uživatele.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
class WizardDisclaimerFooter extends StatelessWidget {
  const WizardDisclaimerFooter({super.key, required this.text});

```

<a id="symbol-4267b86073b97437"></a>

## `WizardDisclaimerFooter.new`

**Úplná deklarace / smlouva:** `const WizardDisclaimerFooter({super.key, required this.text});`

**Parametry a typy:** Key? key volitelný; String text povinný.

**Účel:** Převezme text patičky z volajícího.

**Tok a rozhodování:** Uloží final text a předá key předkovi; nevolá lokalizační službu.

**Výstup:** Instance WizardDisclaimerFooter.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Prázdný obsah nemá vlastní výchozí právní text.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Shell průvodce.

**Příklad `WUI-15`, `NOT_EXECUTED`:** Předaný text v jiném jazyce se sám nepřeloží.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  const WizardDisclaimerFooter({super.key, required this.text});
```

<a id="symbol-bd307e0675fd35f5"></a>

## `WizardDisclaimerFooter.build`

**Úplná deklarace / smlouva:** `Widget build(BuildContext context)`

**Parametry a typy:** BuildContext context a String text.

**Účel:** Sestaví nenápadnou textovou patičku.

**Tok a rozhodování:** Padding horizontal 16 / vertical 8 obsahuje centrovaný Text. Nullable bodySmall styl případně doplní barvu onSurfaceVariant.

**Výstup:** Widget Padding s Text.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Bez catch a bez ověření viditelnosti na konkrétním telefonu či při zvětšeném písmu.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Shellův widget strom při framework buildu patičky.

**Příklad `WUI-16`, `NOT_EXECUTED`:** Build nevytváří tlačítko Přijímám ani zápis do serverových souhlasů.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 8),
      child: Text(
        text,
        textAlign: TextAlign.center,
        style: Theme.of(context).textTheme.bodySmall?.copyWith(
              color: Theme.of(context).colorScheme.onSurfaceVariant,
            ),
      ),
    );
  }
```

<a id="symbol-4e0bf87372c9a43a"></a>

## `WizardStep`

**Úplná deklarace / smlouva:** `abstract class WizardStep`

**Parametry a typy:** Abstraktní kontrakt; žádná vlastní datová pole. Členy: konstruktor, id, title, optional, showFor a build.

**Účel:** Sjednotí rozhraní popisu jednoho kroku pro registry a shell.

**Tok a rozhodování:** Potomek musí doplnit id, title a build. optional má výchozí false, showFor true. Kontrakt neobsahuje uložení formuláře, ICR bránu, navigační controller ani systémová oprávnění.

**Výstup:** Abstraktní základ konkrétních kroků, nikoli samostatná stránka.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Komentář o vždy aktivním Další nepřepisuje skutečné gate shellu; podrobnosti patří přijaté navigační kartě.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** V2 registr, WizardController, shell a konkrétní třídy kroků.

**Příklad `WUI-17`, `NOT_EXECUTED`:** Nový potomek dědící defaults je viditelný a nepovažovaný za optional, dokud to nepřepíše; nejde o vyplněný formulář.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
abstract class WizardStep {
  const WizardStep();

```

<a id="symbol-b8c136a90ade2baa"></a>

## `WizardStep.new`

**Úplná deklarace / smlouva:** `const WizardStep();`

**Parametry a typy:** Žádné argumenty.

**Účel:** Poskytne konstantní základní konstruktor potomkům.

**Tok a rozhodování:** Nemá inicializační práci ani vlastní pole. Abstraktní třídu nelze tímto konstruktorem přímo použít jako konkrétní instanci kroku.

**Výstup:** Základní konstrukce podtřídy.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Neověřuje jedinečnost nebo formát id; to není tělo tohoto konstruktoru.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Implicitní/explicitní super konstrukce konkrétních WizardStep potomků.

**Příklad `WUI-18`, `NOT_EXECUTED`:** const konkrétní krok může využít tento základ, aniž by četl uložený postup.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  const WizardStep();
```

<a id="symbol-b643003fc3aecb8f"></a>

## `WizardStep.id`

**Úplná deklarace / smlouva:** `String get id;`

**Parametry a typy:** Žádné argumenty, nenull String dodává konkrétní implementace.

**Účel:** Vyžaduje stabilní identitu kroku oddělenou od indexu.

**Tok a rozhodování:** Abstraktní getter nemá vlastní návrat ani validaci. Komentář požaduje stabilitu a nečíselné jméno; controller čísla vykládá jako historický index a používá seznam skutečných id.

**Výstup:** String od potomka, nikoli údaj o dokončení.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Zde není runtime assert proti duplicitě nebo číselnosti; normativní komentář se nevydává za vykonaný guard.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Registr/controller pro restore, lookup a ukládání pozice; brána používá aktuální id.

**Příklad `WUI-19`, `NOT_EXECUTED`:** Id appointment označuje pozici, ne existenci uloženého termínu nebo úspěch serverového save.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  String get id;
```

<a id="symbol-fe047b1774952d60"></a>

## `WizardStep.title`

**Úplná deklarace / smlouva:** `String title(BuildContext context);`

**Parametry a typy:** BuildContext context; konkrétní krok vrací nenull String.

**Účel:** Vyžaduje nadpis kroku.

**Tok a rozhodování:** Abstraktní metoda neprovádí vlastní AppLocalizations.of ani fallback. Konkrétní implementace rozhodne o textu.

**Výstup:** String podle potomka.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Zde se nevynucuje překlad nebo neprázdnost.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Kontrakt navigačního názvu; skutečné nadpisy sestavují konkrétní kroky ve svém UI.

**Příklad `WUI-20`, `NOT_EXECUTED`:** Potomek může použít lokalizační klíč; abstraktní title samo žádný jazyk nezjistí.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  String title(BuildContext context);
```

<a id="symbol-b71e9fb200f73ac6"></a>

## `WizardStep.optional`

**Úplná deklarace / smlouva:** `bool get optional => false;`

**Parametry a typy:** Žádné argumenty.

**Účel:** Poskytne výchozí příznak nepovinnosti.

**Tok a rozhodování:** Bez override vrací false. Controller vyhledá první optional krok a od jeho indexu dovoluje časné dokončení; neověřuje vyplnění každého formuláře.

**Výstup:** Bool false pro neoverrideovanou implementaci.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** False není kontrola správných dat ani záruka, že předchozí krok proběhl.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** WizardController.firstOptionalIndex a canFinishHere přes seznam kroků.

**Příklad `WUI-21`, `NOT_EXECUTED`:** Samotný default false neprovede ani neodmítne žádný serverový zápis.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  bool get optional => false;
```

<a id="symbol-4679decd08dbbf85"></a>

## `WizardStep.showFor`

**Úplná deklarace / smlouva:** `bool showFor(WizardStepContext ctx) => true;`

**Parametry a typy:** WizardStepContext ctx, nenull snapshot od volajícího.

**Účel:** Poskytne výchozí viditelnost při sestavení registru.

**Tok a rozhodování:** Ignoruje obsah ctx a vrací true. Potomci mohou přidat vlastní filtr; registr je následně filtruje přes where.

**Výstup:** Bool true.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Není zde dotaz na platformu, DI, přihlášení ani oprávnění.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** buildWizardV2Steps vyhodnocuje showFor pro každý potenciální krok.

**Příklad `WUI-22`, `NOT_EXECUTED`:** I ctx.isAndroid=false dostane od základní metody true; Android-only chování musí mít vlastní override.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  bool showFor(WizardStepContext ctx) => true;
```

<a id="symbol-e7a5f19e8c5facde"></a>

## `WizardStep.build`

**Úplná deklarace / smlouva:** `Widget build(BuildContext context);`

**Parametry a typy:** BuildContext context; konkrétní potomek vrací Widget.

**Účel:** Vyžaduje tělo kroku oddělené od shellu.

**Tok a rozhodování:** Abstraktní metoda nemá implementaci, stav ani I/O. Shell vloží výsledek do scrollovaného obsahu; horní/dolní ovládání a dokončení jsou zvlášť.

**Výstup:** Widget od konkrétního kroku.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Není zde obecná validace, ukládání dat ani catch potomka.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** wizard_v2_page při konstrukci PageView volá step.build(context).

**Příklad `WUI-23`, `NOT_EXECUTED`:** Vrácení formulářového widgetu nepotvrzuje jeho navštívení, uložení nebo splnění gate.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  Widget build(BuildContext context);
```

<a id="symbol-734b6be6e55c63bf"></a>

## `WizardStepContext`

**Úplná deklarace / smlouva:** `class WizardStepContext`

**Parametry a typy:** Dvě final bool pole: isAndroid a hasRescueCatalog.

**Účel:** Přenese jednorázově sestavené podmínky pro filtraci kroků.

**Tok a rozhodování:** Konstruktor pouze uloží bool hodnoty. Nejde o službu, observer nebo DI lookup; změny okolí samy tento objekt nemění.

**Výstup:** Objekt s dvěma bool hodnotami.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Nezaručuje aktuální stav platformy či služby později v běhu.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** Shell sestaví ctx z Platform.isAndroid a getIt.isRegistered; registry a showFor potomků jej čtou.

**Příklad `WUI-24`, `NOT_EXECUTED`:** Po sestavení ctx s hasRescueCatalog=false se jeho pole samo nezmění, i kdyby caller později registroval službu.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
class WizardStepContext {
  const WizardStepContext({
    required this.isAndroid,
```

<a id="symbol-c91ad24cc2ebcd40"></a>

## `WizardStepContext.new`

**Úplná deklarace / smlouva:** `const WizardStepContext({required this.isAndroid, this.hasRescueCatalog = false,});`

**Parametry a typy:** Povinné bool isAndroid; volitelné bool hasRescueCatalog = false.

**Účel:** Vytvoří kontext bez vedlejších účinků.

**Tok a rozhodování:** Převezme isAndroid a explicitní nebo výchozí false pro katalog; neposuzuje skutečný GetIt.

**Výstup:** Instance WizardStepContext.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Vynechání hasRescueCatalog neznamená provedené zjištění nepřítomnosti služby.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** initState shellu V2 před buildWizardV2Steps.

**Příklad `WUI-25`, `NOT_EXECUTED`:** WizardStepContext(isAndroid: true) má hasRescueCatalog=false bez jakéhokoli dotazu na síť nebo DI.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
  const WizardStepContext({
    required this.isAndroid,
    this.hasRescueCatalog = false,
  });
```

<a id="symbol-899620bbc15ba188"></a>

## `StepStatus`

**Úplná deklarace / smlouva:** `enum StepStatus { pending, done, skipped }`

**Parametry a typy:** Tři pojmenované hodnoty enumu, bez vlastních argumentů.

**Účel:** Deklaruje slovník stavů zamýšleného checklistu.

**Tok a rozhodování:** Pouze deklarace hodnot; v aktuálním doslovném hledání mobile/lib se jméno objevilo jen zde. Neexistuje v této jednotce výpočet, přechodový automat nebo persistence.

**Výstup:** Hodnoty pending, done a skipped.

**Účinky:** Sama jednotka nečte soubory, DI, síť, databázi ani oprávnění; lokálně sestavuje data nebo widget.

**Chyby a nepřítomné údaje:** Komentář o checklistu neprokazuje skutečné užití v dnešním shrnutí.

**Čas a životnost:** Synchronní jednotka bez vlastního asynchronního úkolu, timeru, streamu nebo trvalého stavu.

**Volající a použití:** V prohledané aktuální lib není doložen další výskyt; nejde o závěr z běhu celé aplikace.

**Příklad `WUI-26`, `NOT_EXECUTED`:** Existence StepStatus.done sama neoznačí aktuální krok za dokončený ani neuloží takovou hodnotu.

Doslovný aktuální výřez (u třídy začátek, členové mají vlastní karty):

```dart
enum StepStatus { pending, done, skipped }
```

## Neprovedená tabulka oprávnění

| `granted` | `busy` | Text | Tlačítko | Spinner |
|---|---|---|---|---|
| `true` | `false` | `grantedText` | není | není |
| `true` | `true` | `grantedText` | není | není |
| `false` | `false` | `missingText` | dostupné | není |
| `false` | `true` | `missingText` | vypnuté | je |
| `null` | `false` | `unknownText` | dostupné | není |
| `null` | `true` | `unknownText` | vypnuté | je |

Tabulka je ručně odvozená, nikoli vykonaný UI test. False a null mají stejnou zápornou ikonovou větev, ale jiný text. Barvy jsou role tématu; komentář o modré nebo zelené negarantuje RGB, kontrast nebo viditelnost. Text a kladná ikona samy nedokládají doručení oznámení.

[Evidence vydání](../../zmeny/vydani.md) odděluje zdroj od instalace. Neběžel parser, analyzér, aplikace, widgetový test, storage, DB, HTTP, zařízení ani build. Dřívější přijetí navigace a konkrétních kroků se neopakují.
