# Zástupná stránka: stres, kroky a spánek

[Reference](../README.md) · [Technický výklad](../../technika/zastupne-telesne-udaje.md) · [Registrace stránek](../../technika/smerovani-aplikace.md)

`BodyStatsPlaceholderPage` je společná informativní plocha. Tři cesty mají rozdílné titulky, ale stejné tělo s konstrukční ikonou, coming-soon texty a seznamem názvů plánovaných integrací. Tato stránka nezobrazuje měření, graf, stav zařízení nebo konektoru a sama nic neukládá.

Reference popisuje čtyři jednotky: třídu, constructor, build a neinteraktivní map callback. Title je jediné vlastní pole. Čtyři pevné názvy v build jsou lokální data pro textové řádky, nikoli další funkce, konfigurace nebo seznam skutečně připojených účtů. Příklady jsou **NOT_EXECUTED**; aplikace, navigace, locale render nebo zdravotní služba se nespouštěly.

## Pole, konstrukce a skupinová data

| Položka | Typ | Povinnost / default | Význam |
|---|---|---|---|
| `title` | `String` | Povinný named argument, bez defaultu | Doslovný Text v AppBar, bez vlastní validace nebo lokalizace |
| Zděděný `key` | `Key?` | Volitelný named, `null` | Identita widgetu ve stromu |
| Seznam názvů v build | `List<String>` | Pevné čtyři položky ve zdroji | `Garmin`, `Apple Health`, `Google Fit / Health Connect`, `Strava`; pouze popisky |

Titulek není enum metriky. Předání jiného String nezmění algoritmus těla na jinou zdravotní funkci. Řádky s názvy nemají onTap nebo onPressed.

## Přehled karet

| Jednotka | Druh | Karta |
|---|---|---|
| `BodyStatsPlaceholderPage` | `class` | [Popis](#symbol-12aafb9b8ebbd26d) |
| `BodyStatsPlaceholderPage.new` | `constructor` | [Popis](#symbol-bb54c81a697d2541) |
| `BodyStatsPlaceholderPage.build` | `method` | [Popis](#symbol-14ec6db242af9ed3) |
| `BodyStatsPlaceholderPage.build.@map:1` | `callback` | [Popis](#symbol-a81ee4fb569d5ac1) |

<a id="symbol-12aafb9b8ebbd26d"></a>
## `BodyStatsPlaceholderPage`

**Umístění:** `mobile/lib/presentation/pages/body_stats/body_stats_placeholder_page.dart:6–71`.

```dart
class BodyStatsPlaceholderPage extends StatelessWidget {
```

**Účel:** Zobrazuje sdílenou zástupnou stránku pro tři registrované tělesné metriky.

**Vstupy a typy:** Jediné vlastní final pole `String title`; zděděný volitelný `Key? key`. Žádná měřená hodnota, jednotka, datum, účet nebo konektor.

**Výstup:** `StatelessWidget` se stejným placeholder tělem pro různá title.

**Postup a větve:** Deklaruje constructor a build. Cílovou metriku neparsuje a podle title nemění obsah. Registrovaná routa vede na tuto plochu, nikoli tím sama na hotový datový tok.

**Volající a souvislosti:** AppRouter: tři buildery pro /body-stats/stress, /body-stats/steps a /body-stats/sleep. Obecné navigační brány zůstávají samostatné.

**Vedlejší účinky:** Samotná deklarace nemá vedlejší účinek. Konstrukce konfigurace a build mají vlastní oddělené smlouvy; žádná služba se deklarací nepřipojuje.

**Čas a souběh:** Nemá vlastní hodiny, předplatné, cache, await, busy, rušení nebo účetní generaci. Tělo je statická konfigurace, nikoli důkaz běhu zdravotní služby.

**Chyby a meze:** Třída nemá vlastní načítací/chybový stav, validátor metrik nebo náhradní data.

**Vlastní navazující karty:** [`BodyStatsPlaceholderPage.new`](#symbol-bb54c81a697d2541), [`BodyStatsPlaceholderPage.build`](#symbol-14ec6db242af9ed3), [`BodyStatsPlaceholderPage.build.@map:1`](#symbol-a81ee4fb569d5ac1).

**Příklad / kontrola — NOT_EXECUTED:** Syntetické otevření kterékoli registrované metrikové cesty konstruuje stejný placeholder s jiným title; nevzniká měření, graf nebo DB požadavek.

<a id="symbol-bb54c81a697d2541"></a>
## `BodyStatsPlaceholderPage.new`

**Umístění:** `mobile/lib/presentation/pages/body_stats/body_stats_placeholder_page.dart:7–10`.

```dart
const BodyStatsPlaceholderPage({
    super.key,
    required this.title,
  });
```

Úplný typový rozpis (callback je popisné rozhraní String→Widget, tělo vrací Padding; netvrdí se analyzátorem odvozené generic E):

```dart
const BodyStatsPlaceholderPage({
  Key? key,
  required String title,
});
```

**Účel:** Přijímá titulek společné zástupné stránky.

**Vstupy a typy:** Povinný named `String title` bez defaultu a volitelný named `Key? key` s null defaultem.

**Výstup:** Const-konstruovatelný `BodyStatsPlaceholderPage`.

**Postup a větve:** Přiřadí title beze změny a předá key předkovi. Nevybírá typ metriky, lokalizaci, API nebo textové body.

**Volající a souvislosti:** Router předává pevné české title Stres, Kroky a Spánek; tato cesta neposílá extra, parametry měření nebo přístupovou akci.

**Vedlejší účinky:** Pouze konfigurace nové instance a předání key, bez build potomků, načítání nebo navigace.

**Čas a souběh:** Nemá vlastní hodiny, předplatné, cache, await, busy, rušení nebo účetní generaci. Tělo je statická konfigurace, nikoli důkaz běhu zdravotní služby.

**Chyby a meze:** Prázdný řetězec je přípustný typový argument, nemá vlastní fallback. Chybějící povinný title není vlastní null návratová větev.

**Příklad / kontrola — NOT_EXECUTED:** Hypotetický prázdný String title zůstane prázdným titulkem; constructor neodvozuje náhradní metriku ani nevaliduje název.

<a id="symbol-14ec6db242af9ed3"></a>
## `BodyStatsPlaceholderPage.build`

**Umístění:** `mobile/lib/presentation/pages/body_stats/body_stats_placeholder_page.dart:15–70`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestavuje informativní coming-soon plochu a pevný seznam plánovaných názvů.

**Vstupy a typy:** Povinný `BuildContext context`, vlastní title, `AppLocalizations.of(context)!` a `Theme.of(context)`.

**Výstup:** `Widget`: Scaffold s AppBar a centrovaným statickým obsahem.

**Postup a větve:** AppBar použije doslovný title. Tělo má Center/Padding 32 a Column mainAxisSize.min: construction ikonu 64 s onSurface alpha 0.3, mezeru 16, comingSoon text v headlineSmall, mezeru 8 a comingSoonDesc v nullable bodyMedium s onSurface alpha 0.6, mezeru 24 a plannedIntegrations v titleSmall. Potom mezera 8 a spread mapování čtyř pevných String názvů do řádků. Texty comingSoon/description jsou centrované; vlastní maxLines, ellipsis nebo scroll obal není.

**Volající a souvislosti:** Framework build registrované stránky; skutečné společné auth/wizard/forceupdate chování patří routeru a hostující aplikaci, ne tomuto tělu.

**Vedlejší účinky:** Čte zděděné lokalizace/téma a sestaví widgetový podstrom. Neprovádí HTTP, DB, měření, připojení, zápis, vlastní navigaci ani akční callback.

**Čas a souběh:** Nemá vlastní hodiny, předplatné, cache, await, busy, rušení nebo účetní generaci. Tělo je statická konfigurace, nikoli důkaz běhu zdravotní služby.

**Chyby a meze:** Nonnull assertion na localizations může selhat bez správného hostujícího kontextu. Žádný catch, retry, error panel nebo vlastní loading. Deklarace alpha není měření kontrastu; dlouhý text a malé constraints nebyly vykreslené. Formulace UI o příští verzi není doklad vydání nebo záruka termínu.

**Vlastní navazující karty:** [`BodyStatsPlaceholderPage.build.@map:1`](#symbol-a81ee4fb569d5ac1).

**Příklad / kontrola — NOT_EXECUTED:** Syntetický anglický locale má deklarované Coming soon texty, ale router stále předává pevný český title Stres/Kroky/Spánek. Jazyk UI není důkaz dokončené funkce.

<a id="symbol-a81ee4fb569d5ac1"></a>
## `BodyStatsPlaceholderPage.build.@map:1`

**Umístění:** `mobile/lib/presentation/pages/body_stats/body_stats_placeholder_page.dart:54–63`.

```dart
(name) => Padding(
```

Úplný typový rozpis (callback je popisné rozhraní String→Widget, tělo vrací Padding; netvrdí se analyzátorem odvozené generic E):

```dart
Widget Function(String name) // body returns Padding
```

**Účel:** Převádí jeden pevný název na prostý odrážkový řádek.

**Vstupy a typy:** `String name` z lokálního seznamu; zachycený `ThemeData theme`. Kontrakt String→Widget popisuje tělo, nikoli nový závěr analyzátoru o generic E.

**Výstup:** `Padding`, použitelný jako `Widget`, se svislým odsazením 2 a Row mainAxisSize.min.

**Postup a větve:** Vloží const Text s odrážkou a Text(name,style:theme.textTheme.bodyMedium). V těle není test jména, routing, tlačítko nebo stav připojení.

**Volající a souvislosti:** Iterable map uvnitř build a jeho spread do children. Čtyři současné vstupy jsou statické, nikoli skutečný seznam účtů nebo služeb.

**Vedlejší účinky:** Vytvoří Padding/Row/Text konfiguraci. Žádný tap nebo externí účinek; řádek nemá onPressed/onTap.

**Čas a souběh:** Nemá vlastní hodiny, předplatné, cache, await, busy, rušení nebo účetní generaci. Tělo je statická konfigurace, nikoli důkaz běhu zdravotní služby.

**Chyby a meze:** Prázdný hypotetický String by se předal textu; vlastní validace nebo error wrapper není. Zobrazený název není úspěch, dostupnost nebo aktivace integrace.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický vstup Garmin vytvoří pouze řádek s bullet a textem Garmin; není to tlačítko, připojení nebo test integrace.
