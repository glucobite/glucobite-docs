# Palety pro světlý vzhled: čtyři zdrojové role

[Technický výklad](../../technika/palety-pro-svetly-vzhled.md) · [Původní karty vzhledu](vzhled-a-notifier.md)

Datovaný zdrojový doplněk k 5. 11. 2026 popisuje pět nových konstant společně pod existující třídou, změněný enum, jeho konstruktor a jednu novou metodu. Nejde o čtyři nové funkce ani o nový přezkum celé třídy nebo vykreslené aplikace. Všechny příklady mají stav **NOT_EXECUTED**.

Zdrojem je `mobile/lib/core/theme/accent_palette.dart`. Barevné ARGB hodnoty jsou pevná softwarová data. Kontrast, přístupnost, viditelnost na telefonu ani klinický význam barev zde nebyly měřeny nebo schváleny.

<a id="symbol-889a42d623e62d32"></a>
## `AccentPalette`

**ID:** `SYMBOL-889a42d623e62d32` · **Role:** `class` · **Vlastněný rozsah:** `116–163`

Doslovná vybraná deklarace; její řádek může ležet mimo ostrov nových konstant.

```dart
class AccentPalette extends ThemeExtension<AccentPalette> {
```

| Pole | Typ | Deklarace |
|---|---|---|
| `copperLight` | `AccentPalette` | `static const` |
| `lavenderLight` | `AccentPalette` | `static const` |
| `blueLight` | `AccentPalette` | `static const` |
| `tealLight` | `AccentPalette` | `static const` |
| `roseLight` | `AccentPalette` | `static const` |

Pět nových členů jsou konstantní hodnoty, nikoli callbacky nebo funkce. Každá z následujících deklarací je úplná; zbytek staré třídy zde znovu popsán není.

```dart
  static const AccentPalette copperLight = AccentPalette(
    accent: Color(0xFF96501A),
    accentStrong: Color(0xFFA85E24),
    accentPress: Color(0xFF7E4214),
    accentTint: Color(0x1F96501A),
    accentTint2: Color(0x3396501A),
    onAccent: Color(0xFFFFFFFF),
  );
```

```dart
  static const AccentPalette lavenderLight = AccentPalette(
    accent: Color(0xFF6A4BC0),
    accentStrong: Color(0xFF7757CC),
    accentPress: Color(0xFF583AA8),
    accentTint: Color(0x1F6A4BC0),
    accentTint2: Color(0x336A4BC0),
    onAccent: Color(0xFFFFFFFF),
  );
```

```dart
  static const AccentPalette blueLight = AccentPalette(
    accent: Color(0xFF3354BD),
    accentStrong: Color(0xFF3F60C9),
    accentPress: Color(0xFF2945A3),
    accentTint: Color(0x1F3354BD),
    accentTint2: Color(0x333354BD),
    onAccent: Color(0xFFFFFFFF),
  );
```

```dart
  static const AccentPalette tealLight = AccentPalette(
    accent: Color(0xFF0C6F6B),
    accentStrong: Color(0xFF107B77),
    accentPress: Color(0xFF085D5A),
    accentTint: Color(0x1F0C6F6B),
    accentTint2: Color(0x330C6F6B),
    onAccent: Color(0xFFFFFFFF),
  );
```

```dart
  static const AccentPalette roseLight = AccentPalette(
    accent: Color(0xFFAA3A73),
    accentStrong: Color(0xFFB6467F),
    accentPress: Color(0xFF923062),
    accentTint: Color(0x1FAA3A73),
    accentTint2: Color(0x33AA3A73),
    onAccent: Color(0xFFFFFFFF),
  );
```

**Účel:** Doplněk existující třídy: pět pojmenovaných statických palet pro světlý vzhled. Popisuje pouze nový ostrov konstant.

**Vstupy:** Žádné parametry ani údaje uživatele. Každá static const deklarace předává šest explicitních Color argumentů konstruktoru AccentPalette.

**Výstup:** Pět hodnot typu AccentPalette: copperLight, lavenderLight, blueLight, tealLight a roseLight. Přesné ARGB argumenty jsou UI data zdroje, nikoli měření.

**Postup a větve:** Přímé konstantní deklarace bez výpočtové větve. Pět stejných sad názvů accent/accentStrong/accentPress/accentTint/accentTint2/onAccent má pro každou variantu vlastní pevné Color hodnoty.

**Vedlejší účinky:** V nových deklaracích není zápis předvoleb, volání sítě, listener ani vykreslení. Nejde o pět nových funkcí.

**Chyby a meze:** Deklarace neobsahují vlastní throw/catch ani kontrolu kontrastu. Chování frameworkového Color nebo celé staré třídy se nově neposuzuje.

**Volající a návaznosti:** Třetí argument pěti variant AccentPreset je odkaz na odpovídající Light konstantu; lightPalette čtou vymezené enum/UI/theme návaznosti.

**Životní cyklus:** Pevné static const hodnoty nejsou detekcí jasu nebo změnou běžícího tématu. Starý konstruktor, of/copyWith/lerp/==/hashCode zůstávají mimo obnovené posouzení.

**Příklad / kontrola — `ACCENT-LIGHT-NR-01`, NOT_EXECUTED:** Zdrojový odkaz AccentPalette.blueLight, bez vytvoření obrazovky. Pojmenovaná static const paleta má šest Color argumentů accent/accentStrong/accentPress/accentTint/accentTint2/onAccent; jejich ARGB jsou pevná UI data tohoto zdroje. Žádný kontrast se neměří.

<a id="symbol-8811a56b9a432bc0"></a>
## `AccentPreset`

**ID:** `SYMBOL-8811a56b9a432bc0` · **Role:** `enum` · **Vlastněný rozsah:** `232–265`

Doslovná vybraná deklarace; její řádek může ležet mimo ostrov nových konstant.

```dart
enum AccentPreset {
```

| Pole | Typ | Deklarace |
|---|---|---|
| `id` | `String` | `final` |
| `palette` | `AccentPalette` | `final` |
| `lightPalette` | `AccentPalette` | `final` |
| `defaultPreset` | `AccentPreset` | `static const` |

Vybrané současné deklarace variant a jejich tří polí; nejde o výpis celého těla enumu.

```dart
enum AccentPreset {
  copper('copper', AccentPalette.copper, AccentPalette.copperLight),
  lavender('lavender', AccentPalette.lavender, AccentPalette.lavenderLight),
  blue('blue', AccentPalette.blue, AccentPalette.blueLight),
  teal('teal', AccentPalette.teal, AccentPalette.tealLight),
  rose('rose', AccentPalette.rose, AccentPalette.roseLight);

  const AccentPreset(this.id, this.palette, this.lightPalette);
```

```dart
  final String id;
```

```dart
  final AccentPalette palette;
```

```dart
  final AccentPalette lightPalette;
```

Stávající `fromId` zůstává [samostatnou přijatou kartou](vzhled-a-notifier.md#symbol-bfb368ff10bced26). Jeho shodný výběrový kód není v tomto doplňku znovu kontrolován.

**Účel:** Pět stálých předvoleb nyní sdružuje ID, základní paletu a paletu pro světlý vzhled.

**Vstupy:** Deklarace variant copper/lavender/blue/teal/rose. Tři final pole mají typy String id, AccentPalette palette a AccentPalette lightPalette; žádné volitelné nebo nullable pole.

**Výstup:** Každá varianta odkazuje na svou základní AccentPalette a odpovídající novou Light paletu. Existující výchozí varianta zůstává copper.

**Postup a větve:** Seznam pěti variant předává konstruktoru tři argumenty. Volbu mezi poli dělá samostatná metoda paletteFor; již přijaté fromId se zde algoritmicky neobnovuje.

**Vedlejší účinky:** Enum pouze drží hodnoty a odkazy. Sám nečte uložené ID, nezapisuje předvolbu a nespouští změnu aplikace.

**Chyby a meze:** Není zde vlastní validace vstupního textu nebo důkaz vhodnosti barev. Nullable/unknown ID řeší oddělený dříve přijatý fromId.

**Volající a návaznosti:** Nastavení vykresluje ukázky přes paletteFor; app_theme lightAccentFor přímo používá lightPalette. Čteny byly pouze vymezené reference, nikoli úplné okolní toky.

**Životní cyklus:** Konstantní výčet není důkaz aktuálně uložené volby, systémového jasu nebo vykresleného výsledku. Shodné staré tělo fromId nepředstavuje nové schválení celého enumu či importů.

**Příklad / kontrola — `ACCENT-LIGHT-NR-02`, NOT_EXECUTED:** Zdrojová varianta AccentPreset.blue. Varianta nese id blue, stávající palette blue a novou lightPalette blueLight. Enum a pole samy nezapisují předvolby ani nevykreslují aplikaci.

<a id="symbol-6cde069b5f3852e3"></a>
## `AccentPreset.new`

**ID:** `SYMBOL-6cde069b5f3852e3` · **Role:** `constructor` · **Vlastněný rozsah:** `239–239`

Doslovná vybraná deklarace; její řádek může ležet mimo ostrov nových konstant.

```dart
  const AccentPreset(this.id, this.palette, this.lightPalette);
```

| Parametr | Typ | Povinnost a výchozí hodnota |
|---|---|---|
| `id` | `String` | Povinný poziční, nenulovatelný, bez výchozí hodnoty. |
| `palette` | `AccentPalette` | Povinný poziční, nenulovatelný, bez výchozí hodnoty. |
| `lightPalette` | `AccentPalette` | Povinný poziční, nenulovatelný, bez výchozí hodnoty. |

**Účel:** Rozšířený const konstruktor přiřazuje každé variantě kromě ID a základní palety i světlou paletu.

**Vstupy:** Tři povinné poziční parametry this.id: String, this.palette: AccentPalette a this.lightPalette: AccentPalette. Typy pocházejí z příslušných deklarovaných polí, v podpisu jsou this-parametry.

**Výstup:** Vyplněná tři final pole konkrétní deklarované varianty; konstruktor nemá samostatně zapsaný návratový typ.

**Postup a větve:** Přímé this-parametry bez těla, větve, kopírování nebo převodu palety. V přečteném zdroji jej používá pět deklarací variant.

**Vedlejší účinky:** Žádné vlastní I/O, zjišťování jasu ani oznámení změny. Konstruktor sám nevybírá paletu podle Brightness.

**Chyby a meze:** Neobsahuje vlastní throw/catch, null fallback ani runtime validaci barev. Všechny tři deklarované parametry jsou nenulovatelné.

**Volající a návaznosti:** Pět řádků variant AccentPreset233–237 předává explicitně ID, základní a světlou paletu.

**Životní cyklus:** Jde o součást konstantních deklarací enumu, nikoli o načtení skutečných uložených předvoleb. Starý dvouargumentový podpis zůstává pouze v historické vrstvě.

**Příklad / kontrola — `ACCENT-LIGHT-NR-03`, NOT_EXECUTED:** Přečtený řádek varianty blue volá interní const konstruktor se třemi pozičními argumenty. Parametry this.id/this.palette/this.lightPalette vyplní tři final pole. Nejde o veřejně libovolně vytvářené instance enumu nebo o načtení uložené předvolby.

<a id="symbol-c6a54d7c753cedc3"></a>
## `AccentPreset.paletteFor`

**ID:** `SYMBOL-c6a54d7c753cedc3` · **Role:** `method` · **Vlastněný rozsah:** `251–252`

Doslovná vybraná deklarace; její řádek může ležet mimo ostrov nových konstant.

```dart
  AccentPalette paletteFor(Brightness brightness) =>
```

| Parametr | Typ | Povinnost a výchozí hodnota |
|---|---|---|
| `brightness` | `Brightness` | Povinný poziční, nenulovatelný, bez výchozí hodnoty. |

Úplné dvouřádkové tělo nové metody:

```dart
  AccentPalette paletteFor(Brightness brightness) =>
      brightness == Brightness.light ? lightPalette : palette;
```

**Účel:** Vrátí jednu ze dvou palet předvolby podle předaného Brightness.

**Vstupy:** Povinný poziční parametr brightness: Brightness, nenulovatelný a bez výchozí hodnoty; příjemcem je konkrétní AccentPreset.

**Výstup:** Nenulovatelný AccentPalette. Pro Brightness.light je to pole lightPalette, pro ostatní větev pole palette. Výsledkem je přímý odkaz na pole, nikoli nová složená paleta.

**Postup a větve:** Jediný ternární výraz brightness == Brightness.light ? lightPalette : palette. Není zde system režim, hledání uložené předvolby ani časová podmínka.

**Vedlejší účinky:** Žádná mutace, kopie palety, callback, úložiště, await nebo vlastní listener. Metoda sama nic nevykresluje.

**Chyby a meze:** Metoda nemá vlastní throw/catch ani validaci kontrastu. Null nebo jiný typ neleží v deklarované smlouvě; jejich chování se zde nepřislibuje.

**Volající a návaznosti:** AccentColorTile používá aktuální Theme.of(context).brightness pro vzorek; showAccentPicker používá vymezenou proměnnou jas pro vzorky a zaškrtnutí. Celé UI akce nejsou předmětem tohoto posouzení.

**Životní cyklus:** Jas dodává volající; metoda neměří prostředí ani neřídí preference. Návrat Light palety je zdrojová volba dat, ne potvrzení viditelnosti, kontrastu nebo klinického významu.

**Příklad / kontrola — `ACCENT-LIGHT-NR-04`, NOT_EXECUTED:** Přímé zdrojové větve AccentPreset.rose.paletteFor(Brightness.light) a s Brightness.dark. Porovnání s Brightness.light vybírá pole lightPalette, ostatní větev pole palette; pro rose tedy source reference roseLight, respektive rose. Není to měření viditelnosti či kontrastu.

## Hranice přijetí

Existující třída AccentPalette má v hlavní evidenci pouze nové datované pole pro ostrov konstant. Její starý konstruktor a metody se tím neobnovují. Enum a konstruktor mají současné vlastní smlouvy s uchovaným otiskem původního posudku. Jedinou novou identitou volatelné deklarace je `AccentPreset.paletteFor`; seskupené konstanty nedostávají samostatné identity funkcí.

Tato kapitola není důkaz instalace, nastavení uložené předvolby, výsledku vykreslení ani úspěchu testu.
