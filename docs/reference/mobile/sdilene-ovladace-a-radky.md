# Sdílené ovládací prvky a řádky

[Reference](../README.md) · [Technický výklad](../../technika/sdilene-ovladace-a-radky.md) · [Téma a tokeny](tema-a-design-tokeny.md) · [Legenda, TIR a velká hodnota](prehled-ui-legenda-tir-hodnota-stitek.md)

Těchto šest malých modulů tvoří opakovaně použitelné řádky, tlačítko, přepínač, kartu, čip a nadpis sekce. Popis zahrnuje všech 23 skutečných jednotek: sedm tříd, sedm konstruktorů, sedm metod build, enum vzhledů a jeden callback přepínače. Celkem 38 polí je popsáno pod vlastníky; sedm konstruktorů má dohromady 45 parametrů včetně zděděného key. Pole ani barvy nevytvářejí další vlastní funkce.

Každá karta rozlišuje vykreslení od skutečné akce. Widget může být zobrazený a aktivně vybarvený i bez vlastního callbacku. Hodnoty, texty, lokalizace, data a případné asynchronní ukládání dodává volající. Provedené čtení zdroje nenahrazuje render, widget test, zkoušku telefonu, měření kontrastu ani kontrolu klinické správnosti. Všechny konkrétní příklady jsou **NOT_EXECUTED**.

## Typové a společné smlouvy

`VoidCallback` má kontrakt `void Function()`, `ValueChanged<bool>` kontrakt `void Function(bool value)` a cílový `GestureTapCallback` také `void Function()`. Karty popisují očekávaný typ slotu; neprohlašují analyzátorem odvozený typ anonymního výrazu. Pokud volající zahájí asynchronní práci, tyto komponenty nemají vlastní čekání, rušení, timeout nebo rollback.

Každý constructor nabízí zděděný volitelný `Key? key` s výchozím `null`. Jde o identitu widgetu v UI stromu, nikoli identitu zdravotního záznamu, serveru či účtu. Typovaný kontrakt constructorů níže rozepisuje skutečné typy field/super formálů; první blok současně zachovává doslovnou deklaraci ze zdroje.

## Přehled jednotek

| Jednotka | Druh | Karta |
|---|---|---|
| `AppButtonVariant` | `enum` | [Popis](#symbol-1420e2823123b8ca) |
| `AppButton` | `class` | [Popis](#symbol-d807bbe7cd311a53) |
| `AppButton.new` | `constructor` | [Popis](#symbol-f451497c5d02b23d) |
| `AppButton.build` | `method` | [Popis](#symbol-dd424ae0c30601d1) |
| `AppCard` | `class` | [Popis](#symbol-6ca96b8181584f18) |
| `AppCard.new` | `constructor` | [Popis](#symbol-70f8f8041bc39bfd) |
| `AppCard.build` | `method` | [Popis](#symbol-32b7e1c66b909cea) |
| `AppChip` | `class` | [Popis](#symbol-41b9edbf70c37b1d) |
| `AppChip.new` | `constructor` | [Popis](#symbol-12f71fb611908d0e) |
| `AppChip.build` | `method` | [Popis](#symbol-9d136f28f11692ae) |
| `AppToggle` | `class` | [Popis](#symbol-c3e4261a7f75aae1) |
| `AppToggle.new` | `constructor` | [Popis](#symbol-a2b1fece9368c093) |
| `AppToggle.build` | `method` | [Popis](#symbol-f5dfec3f87318074) |
| `AppToggle.build.@callback:1` | `callback` | [Popis](#symbol-ef8f2f01ef7fc4d7) |
| `DsListRow` | `class` | [Popis](#symbol-71f305cab5e318cd) |
| `DsListRow.new` | `constructor` | [Popis](#symbol-ac6470f3372a0351) |
| `DsListRow.build` | `method` | [Popis](#symbol-8790a7545ab00929) |
| `MenuRow` | `class` | [Popis](#symbol-6395bb61245c0848) |
| `MenuRow.new` | `constructor` | [Popis](#symbol-00c9c1323a339883) |
| `MenuRow.build` | `method` | [Popis](#symbol-bf60f3edeb636ab9) |
| `SectionLabel` | `class` | [Popis](#symbol-181bd0c14afa2cff) |
| `SectionLabel.new` | `constructor` | [Popis](#symbol-1367b33230003f18) |
| `SectionLabel.build` | `method` | [Popis](#symbol-0638020ef07409d4) |

<a id="symbol-1420e2823123b8ca"></a>
## `AppButtonVariant`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_button.dart:9–9`.

```dart
enum AppButtonVariant { primary, soft, ghost }
```

**Účel:** Pojmenovává tři vzhledy společného tlačítka.

**Vstupy:** Žádné vlastní parametry; hodnoty primary, soft, ghost.

**Výstup:** Hodnota typu AppButtonVariant.

**Postup a větve:** Tři pojmenované varianty volí odlišné větve AppButton.build. Enum není callback, stav disabled nebo klinická kategorie.

**Volající a souvislosti:** Parametr AppButton.variant a switch v AppButton.build.

**Vedlejší účinky:** Žádné; jde o pojmenovanou hodnotu.

**Čas a souběh:** Nemá čas ani měnitelný stav.

**Chyby a meze:** Enum nemá vlastní konverzi ze String, fallback ani zpracování chyb.

**Příklad / kontrola — NOT_EXECUTED:** Syntetická AppButtonVariant.ghost vybírá transparentní větev; nezakazuje tap ani nevytváří stav busy.

<a id="symbol-d807bbe7cd311a53"></a>
## `AppButton`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_button.dart:11–97`.

```dart
class AppButton extends StatelessWidget {
```

### Konfigurační pole

| Pole | Typ | Povinnost / default | Význam |
|---|---|---|---|
| `label` | `String` | `required` | Hotový text tlačítka. |
| `onPressed` | `VoidCallback?` | `null` | Předá se InkWell.onTap, bez vlastního čekání na async práci. |
| `variant` | `AppButtonVariant` | `AppButtonVariant.primary` | Volí primary, soft nebo ghost vzhled. |
| `icon` | `IconData?` | `null` | Volitelná ikona vlevo. |
| `fullWidth` | `bool` | `true` | Volí max/min mainAxisSize řádku, nikoli pevnou šířku obrazovky. |
| `color` | `Color?` | `null` | Override pozadí primary/soft; ghost jej nepoužívá. |
| `foregroundColor` | `Color?` | `null` | Override textu i ikony, nezávislý na pozadí. |

**Vlastní navazující jednotky:** [`AppButton.new`](#symbol-f451497c5d02b23d), [`AppButton.build`](#symbol-dd424ae0c30601d1).

**Účel:** Sjednocuje tlačítko s textem, ikonou a jednou ze tří vzhledových variant.

**Vstupy:** Neměnná konfigurace: `label: String`, `onPressed: VoidCallback?`, `variant: AppButtonVariant`, `icon: IconData?`, `fullWidth: bool`, `color: Color?`, `foregroundColor: Color?`. Zdrojové položky jsou final, nikoli vlastní řídicí stav.

**Výstup:** StatelessWidget se samostatně popsaným konstruktorem a build.

**Postup a větve:** Kompozice polí, constructoru a build s odkazy na všechny vlastní jednotky. Primary používá color nebo accent.accent a foregroundColor nebo accent.onAccent, bez rámečku. Soft používá color nebo `gb.surface2`, textový override nebo `gb.text` a `gb.border` z tématu. Ghost má transparentní pozadí bez ohledu na color, textový override nebo akcent a `gb.border2`. Row je při fullWidth max, jinak min; ikona 19 s mezerou 9 je podmíněna null. Flexible obsahuje label s ellipsis, písmem 15.5/700, bez maxLines. Material a InkWell mají DT.rBtn; vnitřní odsazení je 18/15.

**Volající a souvislosti:** GarminPairPage předává text Páruji… nebo Spárovat a null onPressed při _claiming nebo neúplném kódu; síťové párování ani jeho chyby toto tlačítko neimplementuje.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Nemá busy, spinner, vlastní stav, opakovaný-tap zámek ani výjimkový catch. Null onPressed vypíná tuto vlastní tap akci, ale nemění zde žádnou paletu disabled/opacity. Override pozadí automaticky nepřepočítá vhodný foreground. FullWidth je volba Row mainAxisSize závislá na rodičovských omezeních. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické tlačítko label="Uložit" bez onPressed nemá vlastní tap akci ani automatický šedý vzhled.

<a id="symbol-f451497c5d02b23d"></a>
## `AppButton.new`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_button.dart:12–21`.

```dart
const AppButton({
    super.key,
    required this.label,
    this.onPressed,
    this.variant = AppButtonVariant.primary,
    this.icon,
    this.fullWidth = true,
    this.color,
    this.foregroundColor,
  });
```

Úplný typovaný kontrakt (rozpis field/super formálů, nikoli další constructor):

```dart
const AppButton({
  Key? key,
  required String label,
  VoidCallback? onPressed,
  AppButtonVariant variant = AppButtonVariant.primary,
  IconData? icon,
  bool fullWidth = true,
  Color? color,
  Color? foregroundColor
});
```

**Účel:** Vytváří konfiguraci AppButton s přesnými defaulty.

**Vstupy:** Úplné typy a výchozí hodnoty všech formálních parametrů uvádí níže typovaný kontrakt. Key? key je volitelný s null; vlastní pole jsou přiřazena beze změny.

**Výstup:** Const-konstruovatelná konfigurace AppButton. Žádná akce se samotnou konstrukcí nespouští.

**Postup a větve:** Předá key předkovi a přiřadí vstupy do final polí. Žádné normalizování textu, callbacku nebo doplnění externího stavu; defaulty platí jen pro vynechané volitelné argumenty.

**Volající a souvislosti:** GarminPairPage předává text Páruji… nebo Spárovat a null onPressed při _claiming nebo neúplném kódu; síťové párování ani jeho chyby toto tlačítko neimplementuje.

**Vedlejší účinky:** Žádné vlastní I/O, callback nebo změna doménových dat.

**Čas a souběh:** Konstrukce nečeká, nespouští timer, neukládá ani nenačítá stav.

**Chyby a meze:** Nemá busy, spinner, vlastní stav, opakovaný-tap zámek ani výjimkový catch. Null onPressed vypíná tuto vlastní tap akci, ale nemění zde žádnou paletu disabled/opacity. Override pozadí automaticky nepřepočítá vhodný foreground. FullWidth je volba Row mainAxisSize závislá na rodičovských omezeních. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické vynechání variant/fullWidth dává primary/true; icon, barvy a callback jsou null, nikoli odvozené ze stavu serveru.

<a id="symbol-dd424ae0c30601d1"></a>
## `AppButton.build`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_button.dart:33–96`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestavuje vzhled AppButton a podmíněné předání ovládání.

**Vstupy:** BuildContext context a konfigurace AppButton; konkrétní pole, nullability a defaulty jsou v tabulce vlastníka.

**Výstup:** Widgetový podstrom; nejde o vypočtený klinický údaj nebo potvrzení akce.

**Postup a větve:** Primary používá color nebo accent.accent a foregroundColor nebo accent.onAccent, bez rámečku. Soft používá color nebo `gb.surface2`, textový override nebo `gb.text` a `gb.border` z tématu. Ghost má transparentní pozadí bez ohledu na color, textový override nebo akcent a `gb.border2`. Row je při fullWidth max, jinak min; ikona 19 s mezerou 9 je podmíněna null. Flexible obsahuje label s ellipsis, písmem 15.5/700, bez maxLines. Material a InkWell mají DT.rBtn; vnitřní odsazení je 18/15.

**Volající a souvislosti:** GarminPairPage předává text Páruji… nebo Spárovat a null onPressed při _claiming nebo neúplném kódu; síťové párování ani jeho chyby toto tlačítko neimplementuje.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Nemá busy, spinner, vlastní stav, opakovaný-tap zámek ani výjimkový catch. Null onPressed vypíná tuto vlastní tap akci, ale nemění zde žádnou paletu disabled/opacity. Override pozadí automaticky nepřepočítá vhodný foreground. FullWidth je volba Row mainAxisSize závislá na rodičovských omezeních. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické ghost s color=Colors.red stále použije transparentní pozadí; foregroundColor=Colors.white ovlivní text i případnou ikonu.

<a id="symbol-6ca96b8181584f18"></a>
## `AppCard`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_card.dart:8–56`.

```dart
class AppCard extends StatelessWidget {
```

### Konfigurační pole

| Pole | Typ | Povinnost / default | Význam |
|---|---|---|---|
| `child` | `Widget` | `required` | Libovolný obsah s vlastními možnými interakcemi. |
| `padding` | `EdgeInsetsGeometry` | `const EdgeInsets.all(DT.s4)` | Vnitřní odsazení obsahu. |
| `margin` | `EdgeInsetsGeometry?` | `null` | Vnější odsazení Containeru. |
| `color` | `Color?` | `null` | Jednolitá plocha jen bez gradientu; null použije `gb.surface` z tématu. |
| `borderColor` | `Color?` | `null` | Barva rámečku; null použije `gb.border` z tématu. |
| `gradient` | `Gradient?` | `null` | Při neprázdném gradientu má dekorace color=null. |
| `onTap` | `VoidCallback?` | `null` | Volitelná akce celé vnitřní karty, bez vypínání child. |

**Vlastní navazující jednotky:** [`AppCard.new`](#symbol-70f8f8041bc39bfd), [`AppCard.build`](#symbol-32b7e1c66b909cea).

**Účel:** Poskytuje společný obal obsahu s plochou, rámečkem, odsazením a volitelným tapem.

**Vstupy:** Neměnná konfigurace: `child: Widget`, `padding: EdgeInsetsGeometry`, `margin: EdgeInsetsGeometry?`, `color: Color?`, `borderColor: Color?`, `gradient: Gradient?`, `onTap: VoidCallback?`. Zdrojové položky jsou final, nikoli vlastní řídicí stav.

**Výstup:** StatelessWidget se samostatně popsaným konstruktorem a build.

**Postup a větve:** Kompozice polí, constructoru a build s odkazy na všechny vlastní jednotky. Container dostane margin, rámeček `borderColor ?? gb.border` a poloměr DT.rCard. `color ?? gb.surface` předá jen při null gradient, jinak nastaví color=null a použije gradient. Uvnitř je průhledný Material. Nenulový onTap přidá InkWell se stejným poloměrem a vnitřním Padding; jinak pouze Padding s child.

**Volající a souvislosti:** MenuPage účetní karta předává context.push(/account); SyaiZapnutiKarta používá stejný obal pro vlastní stavový obsah. Konkrétní text, data a akce patří těmto volajícím.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Gradient má přednost před color. Není zde explicitní clipBehavior ani vlastní velikost/scroll; samotný radius neprokazuje oříznutí dítěte. Margin je vnější. Null callback karty nezakazuje samostatné ovládání uvnitř child, které může mít vlastní vedlejší účinky. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetická karta s child obsahujícím tlačítko a onTap=null neprovádí vlastní tap karty, ale nevypíná tlačítko dítěte.

<a id="symbol-70f8f8041bc39bfd"></a>
## `AppCard.new`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_card.dart:9–18`.

```dart
const AppCard({
    super.key,
    required this.child,
    this.padding = const EdgeInsets.all(DT.s4),
    this.margin,
    this.color,
    this.borderColor,
    this.gradient,
    this.onTap,
  });
```

Úplný typovaný kontrakt (rozpis field/super formálů, nikoli další constructor):

```dart
const AppCard({
  Key? key,
  required Widget child,
  EdgeInsetsGeometry padding = const EdgeInsets.all(DT.s4),
  EdgeInsetsGeometry? margin,
  Color? color,
  Color? borderColor,
  Gradient? gradient,
  VoidCallback? onTap
});
```

**Účel:** Vytváří konfiguraci AppCard s přesnými defaulty.

**Vstupy:** Úplné typy a výchozí hodnoty všech formálních parametrů uvádí níže typovaný kontrakt. Key? key je volitelný s null; vlastní pole jsou přiřazena beze změny.

**Výstup:** Const-konstruovatelná konfigurace AppCard. Žádná akce se samotnou konstrukcí nespouští.

**Postup a větve:** Předá key předkovi a přiřadí vstupy do final polí. Žádné normalizování textu, callbacku nebo doplnění externího stavu; defaulty platí jen pro vynechané volitelné argumenty.

**Volající a souvislosti:** MenuPage účetní karta předává context.push(/account); SyaiZapnutiKarta používá stejný obal pro vlastní stavový obsah. Konkrétní text, data a akce patří těmto volajícím.

**Vedlejší účinky:** Žádné vlastní I/O, callback nebo změna doménových dat.

**Čas a souběh:** Konstrukce nečeká, nespouští timer, neukládá ani nenačítá stav.

**Chyby a meze:** Gradient má přednost před color. Není zde explicitní clipBehavior ani vlastní velikost/scroll; samotný radius neprokazuje oříznutí dítěte. Margin je vnější. Null callback karty nezakazuje samostatné ovládání uvnitř child, které může mít vlastní vedlejší účinky. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické vynechání padding/color/borderColor dává EdgeInsets.all(DT.s4) a null u color/borderColor (build pak použije `gb.surface` a `gb.border` z tématu); margin, gradient a callback zůstávají null.

<a id="symbol-32b7e1c66b909cea"></a>
## `AppCard.build`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_card.dart:31–55`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestavuje vzhled AppCard a podmíněné předání ovládání.

**Vstupy:** BuildContext context a konfigurace AppCard; konkrétní pole, nullability a defaulty jsou v tabulce vlastníka.

**Výstup:** Widgetový podstrom; nejde o vypočtený klinický údaj nebo potvrzení akce.

**Postup a větve:** Container dostane margin, rámeček `borderColor ?? gb.border` a poloměr DT.rCard. `color ?? gb.surface` předá jen při null gradient, jinak nastaví color=null a použije gradient. Uvnitř je průhledný Material. Nenulový onTap přidá InkWell se stejným poloměrem a vnitřním Padding; jinak pouze Padding s child.

**Volající a souvislosti:** MenuPage účetní karta předává context.push(/account); SyaiZapnutiKarta používá stejný obal pro vlastní stavový obsah. Konkrétní text, data a akce patří těmto volajícím.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Gradient má přednost před color. Není zde explicitní clipBehavior ani vlastní velikost/scroll; samotný radius neprokazuje oříznutí dítěte. Margin je vnější. Null callback karty nezakazuje samostatné ovládání uvnitř child, které může mít vlastní vedlejší účinky. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetická karta s gradientem i color=Colors.red předá do dekorace color=null a gradient; bez onTap zvolí přímý Padding.

<a id="symbol-41b9edbf70c37b1d"></a>
## `AppChip`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_chip.dart:10–73`.

```dart
class AppChip extends StatelessWidget {
```

### Konfigurační pole

| Pole | Typ | Povinnost / default | Význam |
|---|---|---|---|
| `label` | `String` | `required` | Hotový popisek filtru. |
| `icon` | `IconData?` | `null` | Ikona neaktivního čipu; active ji nahradí check. |
| `active` | `bool` | `false` | Vstupní stav výběru, bez vlastního přepnutí. |
| `onTap` | `VoidCallback?` | `null` | Akce dodaná volajícím, bez vlastního filtrování. |

**Vlastní navazující jednotky:** [`AppChip.new`](#symbol-12f71fb611908d0e), [`AppChip.build`](#symbol-9d136f28f11692ae).

**Účel:** Zobrazuje popisek filtru a dodaný stav výběru včetně zaškrtnutí.

**Vstupy:** Neměnná konfigurace: `label: String`, `icon: IconData?`, `active: bool`, `onTap: VoidCallback?`. Zdrojové položky jsou final, nikoli vlastní řídicí stav.

**Výstup:** StatelessWidget se samostatně popsaným konstruktorem a build.

**Postup a větve:** Kompozice polí, constructoru a build s odkazy na všechny vlastní jednotky. Získá AccentPalette. Pro paletu rovnou copper použije onActive Color(0xFF231706), jinak palette.onAccent. Active určí foreground, akcentní plochu a rámeček a vždy nahradí vstupní icon za Icons.check. Neaktivní plocha je `gb.surface` s `gb.border2` a text `gb.text2` z tématu. Material/InkWell mají pill radius, Container padding 14/8. Řádek min přidá ikonu 15 a mezeru 6, je-li výsledná ikona nenulová; label má písmo 13.5/600.

**Volající a souvislosti:** RecordHistoryPage předává state.showInsulin/showMeals/showRescue a callback cubit.toggleFilter; vodorovný SingleChildScrollView je součástí stránky, nikoli čipu.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Výběr ani filtr sám nepřepíná, active je vstup. Null onTap nechává vzhled a zaškrtnutí. Label nemá vlastní ellipsis/maxLines a vhodné omezení či posun řeší rodič. Historický zdrojový komentář o kontrastu není nové změřené tvrzení; rovnost s copper není výpočet kontrastu. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický aktivní čip s icon=null ukáže zaškrtnutí, přesto bez onTap neprovádí změnu filtru.

<a id="symbol-12f71fb611908d0e"></a>
## `AppChip.new`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_chip.dart:11–17`.

```dart
const AppChip({
    super.key,
    required this.label,
    this.icon,
    this.active = false,
    this.onTap,
  });
```

Úplný typovaný kontrakt (rozpis field/super formálů, nikoli další constructor):

```dart
const AppChip({
  Key? key,
  required String label,
  IconData? icon,
  bool active = false,
  VoidCallback? onTap
});
```

**Účel:** Vytváří konfiguraci AppChip s přesnými defaulty.

**Vstupy:** Úplné typy a výchozí hodnoty všech formálních parametrů uvádí níže typovaný kontrakt. Key? key je volitelný s null; vlastní pole jsou přiřazena beze změny.

**Výstup:** Const-konstruovatelná konfigurace AppChip. Žádná akce se samotnou konstrukcí nespouští.

**Postup a větve:** Předá key předkovi a přiřadí vstupy do final polí. Žádné normalizování textu, callbacku nebo doplnění externího stavu; defaulty platí jen pro vynechané volitelné argumenty.

**Volající a souvislosti:** RecordHistoryPage předává state.showInsulin/showMeals/showRescue a callback cubit.toggleFilter; vodorovný SingleChildScrollView je součástí stránky, nikoli čipu.

**Vedlejší účinky:** Žádné vlastní I/O, callback nebo změna doménových dat.

**Čas a souběh:** Konstrukce nečeká, nespouští timer, neukládá ani nenačítá stav.

**Chyby a meze:** Výběr ani filtr sám nepřepíná, active je vstup. Null onTap nechává vzhled a zaškrtnutí. Label nemá vlastní ellipsis/maxLines a vhodné omezení či posun řeší rodič. Historický zdrojový komentář o kontrastu není nové změřené tvrzení; rovnost s copper není výpočet kontrastu. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Synteticky vynechané active je false; vlastní label zůstane doslovný a widget si nečte stav filtru z cubitu.

<a id="symbol-9d136f28f11692ae"></a>
## `AppChip.build`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_chip.dart:24–72`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestavuje vzhled AppChip a podmíněné předání ovládání.

**Vstupy:** BuildContext context a konfigurace AppChip; konkrétní pole, nullability a defaulty jsou v tabulce vlastníka.

**Výstup:** Widgetový podstrom; nejde o vypočtený klinický údaj nebo potvrzení akce.

**Postup a větve:** Získá AccentPalette. Pro paletu rovnou copper použije onActive Color(0xFF231706), jinak palette.onAccent. Active určí foreground, akcentní plochu a rámeček a vždy nahradí vstupní icon za Icons.check. Neaktivní plocha je `gb.surface` s `gb.border2` a text `gb.text2` z tématu. Material/InkWell mají pill radius, Container padding 14/8. Řádek min přidá ikonu 15 a mezeru 6, je-li výsledná ikona nenulová; label má písmo 13.5/600.

**Volající a souvislosti:** RecordHistoryPage předává state.showInsulin/showMeals/showRescue a callback cubit.toggleFilter; vodorovný SingleChildScrollView je součástí stránky, nikoli čipu.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Výběr ani filtr sám nepřepíná, active je vstup. Null onTap nechává vzhled a zaškrtnutí. Label nemá vlastní ellipsis/maxLines a vhodné omezení či posun řeší rodič. Historický zdrojový komentář o kontrastu není nové změřené tvrzení; rovnost s copper není výpočet kontrastu. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické active=true/icon=Icons.star zvolí check místo hvězdy; po tapu stav zůstává věcí nadřazeného callbacku.

<a id="symbol-c3e4261a7f75aae1"></a>
## `AppToggle`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_toggle.dart:9–54`.

```dart
class AppToggle extends StatelessWidget {
```

### Konfigurační pole

| Pole | Typ | Povinnost / default | Význam |
|---|---|---|---|
| `value` | `bool` | `required` | Řízený vstup, který widget sám nepřepisuje. |
| `onChanged` | `ValueChanged<bool>?` | `null` | Kontrakt void Function(bool value), předává negaci vstupu. |

**Vlastní navazující jednotky:** [`AppToggle.new`](#symbol-a2b1fece9368c093), [`AppToggle.build`](#symbol-f5dfec3f87318074), [`AppToggle.build.@callback:1`](#symbol-ef8f2f01ef7fc4d7).

**Účel:** Zobrazuje řízený bool přepínač a předává návrh opačné hodnoty.

**Vstupy:** Neměnná konfigurace: `value: bool`, `onChanged: ValueChanged<bool>?`. Zdrojové položky jsou final, nikoli vlastní řídicí stav.

**Výstup:** StatelessWidget se samostatně popsaným konstruktorem a build.

**Postup a větve:** Kompozice polí, constructoru a build s odkazy na všechny vlastní jednotky. GestureDetector dostane null onTap při null onChanged, jinak callback předávající !value. AnimatedContainer a AnimatedAlign mají 200 ms a easeOut. Track je 50 × 30 s pill poloměrem, zapnutý má akcent, vypnutý `gb.surface3` a `gb.border2` z tématu. Knoflík 22 × 22 s vodorovným odsazením 3 se zarovnává vpravo/vlevo a má bílou nebo vypnutou barvu `gb.knobOff` z tématu.

**Volající a souvislosti:** Exportován ds.dart; v literálním prohledání mobile/lib nebyl nalezen externí AppToggle constructor caller. Dokumentuje se sdílený kontrakt, nikoli doložená aktuální obrazovka.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Dvě deklarované animace 200 ms jsou vzhledové, bez důkazu dokončení uložení.

**Chyby a meze:** Vstup value se uvnitř nemění a callback neukládá nastavení. Do nové konstrukce s novou hodnotou mohou opakované tapy odesílat stejnou negaci. Null callback nepřepíná vlastní disabled barvy. Zdroj neobsahuje vlastní Semantics, keyboard/focus nebo nativní Switch; jejich výsledné chování ani rozměry na zařízení nebyly zkoušeny. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický AppToggle(value:false) je řízený vypnutý prvek bez callbacku; existence třídy nedokládá jeho zapojení do Nastavení.

<a id="symbol-a2b1fece9368c093"></a>
## `AppToggle.new`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_toggle.dart:10–14`.

```dart
const AppToggle({
    super.key,
    required this.value,
    this.onChanged,
  });
```

Úplný typovaný kontrakt (rozpis field/super formálů, nikoli další constructor):

```dart
const AppToggle({
  Key? key,
  required bool value,
  ValueChanged<bool>? onChanged
});
```

**Účel:** Vytváří konfiguraci AppToggle s přesnými defaulty.

**Vstupy:** Úplné typy a výchozí hodnoty všech formálních parametrů uvádí níže typovaný kontrakt. Key? key je volitelný s null; vlastní pole jsou přiřazena beze změny.

**Výstup:** Const-konstruovatelná konfigurace AppToggle. Žádná akce se samotnou konstrukcí nespouští.

**Postup a větve:** Předá key předkovi a přiřadí vstupy do final polí. Žádné normalizování textu, callbacku nebo doplnění externího stavu; defaulty platí jen pro vynechané volitelné argumenty.

**Volající a souvislosti:** Exportován ds.dart; v literálním prohledání mobile/lib nebyl nalezen externí AppToggle constructor caller. Dokumentuje se sdílený kontrakt, nikoli doložená aktuální obrazovka.

**Vedlejší účinky:** Žádné vlastní I/O, callback nebo změna doménových dat.

**Čas a souběh:** Konstrukce nečeká, nespouští timer, neukládá ani nenačítá stav.

**Chyby a meze:** Vstup value se uvnitř nemění a callback neukládá nastavení. Do nové konstrukce s novou hodnotou mohou opakované tapy odesílat stejnou negaci. Null callback nepřepíná vlastní disabled barvy. Zdroj neobsahuje vlastní Semantics, keyboard/focus nebo nativní Switch; jejich výsledné chování ani rozměry na zařízení nebyly zkoušeny. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický AppToggle(value:true,onChanged:null) zůstává vizuálně zapnutý; constructor sám hodnotu neukládá ani nepřepíná.

<a id="symbol-f5dfec3f87318074"></a>
## `AppToggle.build`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_toggle.dart:19–53`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestavuje vzhled AppToggle a podmíněné předání ovládání.

**Vstupy:** BuildContext context a konfigurace AppToggle; konkrétní pole, nullability a defaulty jsou v tabulce vlastníka.

**Výstup:** Widgetový podstrom; nejde o vypočtený klinický údaj nebo potvrzení akce.

**Postup a větve:** GestureDetector dostane null onTap při null onChanged, jinak callback předávající !value. AnimatedContainer a AnimatedAlign mají 200 ms a easeOut. Track je 50 × 30 s pill poloměrem, zapnutý má akcent, vypnutý `gb.surface3` a `gb.border2` z tématu. Knoflík 22 × 22 s vodorovným odsazením 3 se zarovnává vpravo/vlevo a má bílou nebo vypnutou barvu `gb.knobOff` z tématu.

**Volající a souvislosti:** Exportován ds.dart; v literálním prohledání mobile/lib nebyl nalezen externí AppToggle constructor caller. Dokumentuje se sdílený kontrakt, nikoli doložená aktuální obrazovka.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Dvě deklarované animace 200 ms jsou vzhledové, bez důkazu dokončení uložení.

**Chyby a meze:** Vstup value se uvnitř nemění a callback neukládá nastavení. Do nové konstrukce s novou hodnotou mohou opakované tapy odesílat stejnou negaci. Null callback nepřepíná vlastní disabled barvy. Zdroj neobsahuje vlastní Semantics, keyboard/focus nebo nativní Switch; jejich výsledné chování ani rozměry na zařízení nebyly zkoušeny. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický vstup false s callbackem připraví levý knoflík a tap předávající true; bez obnovy value nejde o dokončenou změnu stavu.

<a id="symbol-ef8f2f01ef7fc4d7"></a>
## `AppToggle.build.@callback:1`

**Umístění:** `mobile/lib/presentation/widgets/ds/app_toggle.dart:26–26`.

```dart
() => onChanged!(!value)
```

Cílový kontrakt `GestureTapCallback = void Function()`; návratový slot nepředává datový výsledek nadřazenému widgetu.

**Účel:** Předává navrženou opačnou bool hodnotu rodičovskému callbacku.

**Vstupy:** Žádný argument tapu. Zachycené `value: bool` a `onChanged: ValueChanged<bool>?` z konkrétní AppToggle instance.

**Výstup:** Žádný návratový datový výsledek v kontraktu GestureTapCallback; zavolá onChanged s bool !value.

**Postup a větve:** Build vytvoří callback jen v nenulové větvi onChanged. Jeho tělo přímo vyvolá onChanged!(!value); nemění value, nezapisuje úložiště a nečeká na další práci.

**Volající a souvislosti:** GestureDetector.onTap uvnitř AppToggle.build; externí nasazení AppToggle nebylo v mobile/lib nalezeno.

**Vedlejší účinky:** Vyvolání nadřazeného onChanged, jehož další účinky tento callback neurčuje.

**Čas a souběh:** Nemá await, timeout, debounce ani synchronizační zámek. Do nového build se použije stejné zachycené value.

**Chyby a meze:** Vlastní callback nemá try/catch ani převod chyby na stav. Chyby volaného callbacku zde nejsou obslouženy. Kontrakt cíle je void, nikoli důkaz analyzátorem odvozeného odlišného typu.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické value=false a dvě tap události bez nového build předají dvakrát true, nikoli true a false.

<a id="symbol-71f305cab5e318cd"></a>
## `DsListRow`

**Umístění:** `mobile/lib/presentation/widgets/ds/list_rows.dart:9–124`.

```dart
class DsListRow extends StatelessWidget {
```

### Konfigurační pole

| Pole | Typ | Povinnost / default | Význam |
|---|---|---|---|
| `icon` | `IconData` | `required` | Symbol v dlaždici; widget neodvozuje typ záznamu. |
| `title` | `String` | `required` | Předaný nadpis, bez lokalizačního lookupu. |
| `iconColor` | `Color?` | `null` | Null vybírá akcent z tématu. |
| `meta` | `String?` | `null` | Null skryje popisek i jeho mezeru; prázdný text je jiná větev. |
| `rightVal` | `String?` | `null` | Hotový řetězec hodnoty vpravo, bez převodu jednotek. |
| `rightValColor` | `Color?` | `null` | Barva pouze předaného řetězce hodnoty; null použije `gb.text` z tématu. |
| `time` | `String?` | `null` | Hotový časový popisek, bez práce s DateTime. |
| `time2` | `String?` | `null` | Samostatný druhý časový popisek, nezávislý na time. |
| `onTap` | `VoidCallback?` | `null` | Volitelná akce celého řádku. |

**Vlastní navazující jednotky:** [`DsListRow.new`](#symbol-ac6470f3372a0351), [`DsListRow.build`](#symbol-8790a7545ab00929).

**Účel:** Sjednocuje řádek záznamu s ikonou, hlavním textem, metadaty a pravými popisky.

**Vstupy:** Neměnná konfigurace: `icon: IconData`, `title: String`, `iconColor: Color?`, `meta: String?`, `rightVal: String?`, `rightValColor: Color?`, `time: String?`, `time2: String?`, `onTap: VoidCallback?`. Zdrojové položky jsou final, nikoli vlastní řídicí stav.

**Výstup:** StatelessWidget se samostatně popsaným konstruktorem a build.

**Postup a větve:** Kompozice polí, constructoru a build s odkazy na všechny vlastní jednotky. Sestaví Padding 4/14, dlaždici 38 × 38 s ikonou 19 a akcentem nebo iconColor, mezeru 13 a Expanded textovou část. Title používá písmo 15/600 a výšku 1.25; meta přidá jen pro nenulový vstup s mezerou 2 a písmem 12.5. Pravý sloupec má vždy před sebou mezeru 8; jednotlivé rightVal, time a time2 se vkládají nezávisle podle null. RightVal využívá DT.numStyle(15) v barvě `rightValColor ?? gb.text`, časy písmo 12; texty mají barvy z tématu `gb`. Time2 přidá vlastní mezeru 2 i bez time. Při null onTap vrátí holý řádek, jinak jej obalí InkWell.

**Volající a souvislosti:** DashboardPage: dávkový řádek předává lokalizovaný title, složená metadata a již připravené time/time2; další záznamy používají stejný komponentový kontrakt.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Neparsuje číslo, dávku ani čas a nemá vlastní clock/timer. Nula nebo jednotka je jen obsah řetězce. Prázdné řetězce neskrývá. Title/meta mají ellipsis, ale bez vlastního maxLines; konečný layout určuje také rodič. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický řádek s title="Záznam" a time2="před 2 h" pouze zobrazuje tento text; sám nedokládá stáří záznamu.

<a id="symbol-ac6470f3372a0351"></a>
## `DsListRow.new`

**Umístění:** `mobile/lib/presentation/widgets/ds/list_rows.dart:11–22`.

```dart
const DsListRow({
    super.key,
    required this.icon,
    required this.title,
    this.iconColor,
    this.meta,
    this.rightVal,
    this.rightValColor,
    this.time,
    this.time2,
    this.onTap,
  });
```

Úplný typovaný kontrakt (rozpis field/super formálů, nikoli další constructor):

```dart
const DsListRow({
  Key? key,
  required IconData icon,
  required String title,
  Color? iconColor,
  String? meta,
  String? rightVal,
  Color? rightValColor,
  String? time,
  String? time2,
  VoidCallback? onTap
});
```

**Účel:** Vytváří konfiguraci DsListRow s přesnými defaulty.

**Vstupy:** Úplné typy a výchozí hodnoty všech formálních parametrů uvádí níže typovaný kontrakt. Key? key je volitelný s null; vlastní pole jsou přiřazena beze změny.

**Výstup:** Const-konstruovatelná konfigurace DsListRow. Žádná akce se samotnou konstrukcí nespouští.

**Postup a větve:** Předá key předkovi a přiřadí vstupy do final polí. Žádné normalizování textu, callbacku nebo doplnění externího stavu; defaulty platí jen pro vynechané volitelné argumenty.

**Volající a souvislosti:** DashboardPage: dávkový řádek předává lokalizovaný title, složená metadata a již připravené time/time2; další záznamy používají stejný komponentový kontrakt.

**Vedlejší účinky:** Žádné vlastní I/O, callback nebo změna doménových dat.

**Čas a souběh:** Konstrukce nečeká, nespouští timer, neukládá ani nenačítá stav.

**Chyby a meze:** Neparsuje číslo, dávku ani čas a nemá vlastní clock/timer. Nula nebo jednotka je jen obsah řetězce. Prázdné řetězce neskrývá. Title/meta mají ellipsis, ale bez vlastního maxLines; konečný layout určuje také rodič. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické vynechání meta/time/rightVal ponechá null, rightValColor=null (build pak `gb.text`) a onTap=null; žádný převod dávky se neprovádí.

<a id="symbol-8790a7545ab00929"></a>
## `DsListRow.build`

**Umístění:** `mobile/lib/presentation/widgets/ds/list_rows.dart:44–123`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestavuje vzhled DsListRow a podmíněné předání ovládání.

**Vstupy:** BuildContext context a konfigurace DsListRow; konkrétní pole, nullability a defaulty jsou v tabulce vlastníka.

**Výstup:** Widgetový podstrom; nejde o vypočtený klinický údaj nebo potvrzení akce.

**Postup a větve:** Sestaví Padding 4/14, dlaždici 38 × 38 s ikonou 19 a akcentem nebo iconColor, mezeru 13 a Expanded textovou část. Title používá písmo 15/600 a výšku 1.25; meta přidá jen pro nenulový vstup s mezerou 2 a písmem 12.5. Pravý sloupec má vždy před sebou mezeru 8; jednotlivé rightVal, time a time2 se vkládají nezávisle podle null. RightVal využívá DT.numStyle(15) v barvě `rightValColor ?? gb.text`, časy písmo 12; texty mají barvy z tématu `gb`. Time2 přidá vlastní mezeru 2 i bez time. Při null onTap vrátí holý řádek, jinak jej obalí InkWell.

**Volající a souvislosti:** DashboardPage: dávkový řádek předává lokalizovaný title, složená metadata a již připravené time/time2; další záznamy používají stejný komponentový kontrakt.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Neparsuje číslo, dávku ani čas a nemá vlastní clock/timer. Nula nebo jednotka je jen obsah řetězce. Prázdné řetězce neskrývá. Title/meta mají ellipsis, ale bez vlastního maxLines; konečný layout určuje také rodič. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické meta="" a time=null/time2="včera" vloží prázdnou metadatovou větev i druhý čas s mezerou; bez onTap vrací řádek bez vlastního InkWell.

<a id="symbol-6395bb61245c0848"></a>
## `MenuRow`

**Umístění:** `mobile/lib/presentation/widgets/ds/list_rows.dart:126–199`.

```dart
class MenuRow extends StatelessWidget {
```

### Konfigurační pole

| Pole | Typ | Povinnost / default | Význam |
|---|---|---|---|
| `icon` | `IconData` | `required` | Symbol menu. |
| `title` | `String` | `required` | Hotový nadpis položky. |
| `sub` | `String?` | `null` | Volitelný podnadpis, prázdný není null. |
| `iconColor` | `Color?` | `null` | Null použije akcent. |
| `titleColor` | `Color?` | `null` | Barva nadpisu; null použije `gb.text` z tématu. |
| `onTap` | `VoidCallback?` | `null` | Akce dodaná stránkou; null neurčí trasu. |
| `trailing` | `Widget?` | `null` | Vlastní pravá část; null ponechá šipku. |

**Vlastní navazující jednotky:** [`MenuRow.new`](#symbol-00c9c1323a339883), [`MenuRow.build`](#symbol-bf60f3edeb636ab9).

**Účel:** Skládá položku rozcestníku s ikonou, titulkem, podnadpisem a pravou částí.

**Vstupy:** Neměnná konfigurace: `icon: IconData`, `title: String`, `sub: String?`, `iconColor: Color?`, `titleColor: Color?`, `onTap: VoidCallback?`, `trailing: Widget?`. Zdrojové položky jsou final, nikoli vlastní řídicí stav.

**Výstup:** StatelessWidget se samostatně popsaným konstruktorem a build.

**Postup a větve:** Kompozice polí, constructoru a build s odkazy na všechny vlastní jednotky. Vždy vrací InkWell s předaným onTap a Padding 4/15. Ikona 23 použije iconColor nebo akcent, následuje mezera 15 a Expanded Column. Title má písmo 15.5/600 a barvu `titleColor ?? gb.text`. Sub se přidá jen pro nenulovou hodnotu s mezerou 2 a písmem 13. Vpravo vloží trailing, jinak chevron_right o velikosti 20. Title a sub mají ellipsis bez vlastního maxLines.

**Volající a souvislosti:** MenuPage předává lokalizované názvy a callbacky context.push například /profile, /sensor a /insulin-pens; další rozcestníky vlastní své odlišné trasy.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Šipka je přítomná i při null onTap a neprokazuje dosažitelnou trasu. Prázdný sub není null. Libovolný trailing může mít vlastní akci; absence callbacku řádku neprokazuje neaktivitu celého podstromu. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetická položka bez callbacku zůstane položkou s výchozí šipkou; z jejího vzhledu nelze odvodit navigaci.

<a id="symbol-00c9c1323a339883"></a>
## `MenuRow.new`

**Umístění:** `mobile/lib/presentation/widgets/ds/list_rows.dart:128–137`.

```dart
const MenuRow({
    super.key,
    required this.icon,
    required this.title,
    this.sub,
    this.iconColor,
    this.titleColor,
    this.onTap,
    this.trailing,
  });
```

Úplný typovaný kontrakt (rozpis field/super formálů, nikoli další constructor):

```dart
const MenuRow({
  Key? key,
  required IconData icon,
  required String title,
  String? sub,
  Color? iconColor,
  Color? titleColor,
  VoidCallback? onTap,
  Widget? trailing
});
```

**Účel:** Vytváří konfiguraci MenuRow s přesnými defaulty.

**Vstupy:** Úplné typy a výchozí hodnoty všech formálních parametrů uvádí níže typovaný kontrakt. Key? key je volitelný s null; vlastní pole jsou přiřazena beze změny.

**Výstup:** Const-konstruovatelná konfigurace MenuRow. Žádná akce se samotnou konstrukcí nespouští.

**Postup a větve:** Předá key předkovi a přiřadí vstupy do final polí. Žádné normalizování textu, callbacku nebo doplnění externího stavu; defaulty platí jen pro vynechané volitelné argumenty.

**Volající a souvislosti:** MenuPage předává lokalizované názvy a callbacky context.push například /profile, /sensor a /insulin-pens; další rozcestníky vlastní své odlišné trasy.

**Vedlejší účinky:** Žádné vlastní I/O, callback nebo změna doménových dat.

**Čas a souběh:** Konstrukce nečeká, nespouští timer, neukládá ani nenačítá stav.

**Chyby a meze:** Šipka je přítomná i při null onTap a neprokazuje dosažitelnou trasu. Prázdný sub není null. Libovolný trailing může mít vlastní akci; absence callbacku řádku neprokazuje neaktivitu celého podstromu. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické MenuRow s vlastním trailing Text("Nové") ponechá tento widget místo chevronu a výchozí titleColor=null (build pak `gb.text`).

<a id="symbol-bf60f3edeb636ab9"></a>
## `MenuRow.build`

**Umístění:** `mobile/lib/presentation/widgets/ds/list_rows.dart:152–198`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestavuje vzhled MenuRow a podmíněné předání ovládání.

**Vstupy:** BuildContext context a konfigurace MenuRow; konkrétní pole, nullability a defaulty jsou v tabulce vlastníka.

**Výstup:** Widgetový podstrom; nejde o vypočtený klinický údaj nebo potvrzení akce.

**Postup a větve:** Vždy vrací InkWell s předaným onTap a Padding 4/15. Ikona 23 použije iconColor nebo akcent, následuje mezera 15 a Expanded Column. Title má písmo 15.5/600 a barvu `titleColor ?? gb.text`. Sub se přidá jen pro nenulovou hodnotu s mezerou 2 a písmem 13. Vpravo vloží trailing, jinak chevron_right o velikosti 20. Title a sub mají ellipsis bez vlastního maxLines.

**Volající a souvislosti:** MenuPage předává lokalizované názvy a callbacky context.push například /profile, /sensor a /insulin-pens; další rozcestníky vlastní své odlišné trasy.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Build připravuje předání callbacku; jeho skutečné vyvolání závisí na události frameworku a případné akci volajícího.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Šipka je přítomná i při null onTap a neprokazuje dosažitelnou trasu. Prázdný sub není null. Libovolný trailing může mít vlastní akci; absence callbacku řádku neprokazuje neaktivitu celého podstromu. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické sub="" vloží i mezeru 2; onTap=null ponechá InkWell s null callbackem a výchozí šipku.

<a id="symbol-181bd0c14afa2cff"></a>
## `SectionLabel`

**Umístění:** `mobile/lib/presentation/widgets/ds/section_label.dart:9–35`.

```dart
class SectionLabel extends StatelessWidget {
```

### Konfigurační pole

| Pole | Typ | Povinnost / default | Význam |
|---|---|---|---|
| `text` | `String` | `required positional` | Vstupní řetězec pro toUpperCase. |
| `padding` | `EdgeInsetsGeometry` | `const EdgeInsets.fromLTRB(2, 22, 2, 10)` | Odsazení popisku. |

**Vlastní navazující jednotky:** [`SectionLabel.new`](#symbol-1367b33230003f18), [`SectionLabel.build`](#symbol-0638020ef07409d4).

**Účel:** Sjednocuje zvýrazněný nadpis sekce a mění předaný text na velká písmena.

**Vstupy:** Neměnná konfigurace: `text: String`, `padding: EdgeInsetsGeometry`. Zdrojové položky jsou final, nikoli vlastní řídicí stav.

**Výstup:** StatelessWidget se samostatně popsaným konstruktorem a build.

**Postup a větve:** Kompozice polí, constructoru a build s odkazy na všechny vlastní jednotky. Vrací Padding s předaným EdgeInsetsGeometry a Text(text.toUpperCase()). Použije DT.font velikosti 12, váhu w700, aktuální akcent a letterSpacing 1.4. Nemá callback, vlastní maxLines ani ellipsis.

**Volající a souvislosti:** MenuPage předává lokalizované menuSectionHealth a další názvy sekcí; DashboardPage a jiné stránky dodávají své popisky.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Pouze uppercase a sestavení prezentačního podstromu.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Uppercase není překlad nebo vyhledání lokalizace. Prázdný řetězec zůstane prázdný text s Padding. Nejde o navigační sekci, semantickou hierarchii celé obrazovky ani klinický stav. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický nadpis sekce se vstupem "Historie" poskytuje typografický rámec; sám neotevře seznam záznamů.

<a id="symbol-1367b33230003f18"></a>
## `SectionLabel.new`

**Umístění:** `mobile/lib/presentation/widgets/ds/section_label.dart:10–14`.

```dart
const SectionLabel(
    this.text, {
    super.key,
    this.padding = const EdgeInsets.fromLTRB(2, 22, 2, 10),
  });
```

Úplný typovaný kontrakt (rozpis field/super formálů, nikoli další constructor):

```dart
const SectionLabel(String text, {
  Key? key,
  EdgeInsetsGeometry padding = const EdgeInsets.fromLTRB(2, 22, 2, 10)
});
```

**Účel:** Vytváří konfiguraci SectionLabel s přesnými defaulty.

**Vstupy:** Úplné typy a výchozí hodnoty všech formálních parametrů uvádí níže typovaný kontrakt. Key? key je volitelný s null; vlastní pole jsou přiřazena beze změny.

**Výstup:** Const-konstruovatelná konfigurace SectionLabel. Žádná akce se samotnou konstrukcí nespouští.

**Postup a větve:** Předá key předkovi a přiřadí vstupy do final polí. Žádné normalizování textu, callbacku nebo doplnění externího stavu; defaulty platí jen pro vynechané volitelné argumenty.

**Volající a souvislosti:** MenuPage předává lokalizované menuSectionHealth a další názvy sekcí; DashboardPage a jiné stránky dodávají své popisky.

**Vedlejší účinky:** Žádné vlastní I/O, callback nebo změna doménových dat.

**Čas a souběh:** Konstrukce nečeká, nespouští timer, neukládá ani nenačítá stav.

**Chyby a meze:** Uppercase není překlad nebo vyhledání lokalizace. Prázdný řetězec zůstane prázdný text s Padding. Nejde o navigační sekci, semantickou hierarchii celé obrazovky ani klinický stav. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické SectionLabel("Menu") bez padding použije EdgeInsets.fromLTRB(2,22,2,10); text je povinný poziční argument.

<a id="symbol-0638020ef07409d4"></a>
## `SectionLabel.build`

**Umístění:** `mobile/lib/presentation/widgets/ds/section_label.dart:19–34`.

```dart
Widget build(BuildContext context) {
```

**Účel:** Sestavuje vzhled SectionLabel a podmíněné předání ovládání.

**Vstupy:** BuildContext context a konfigurace SectionLabel; konkrétní pole, nullability a defaulty jsou v tabulce vlastníka.

**Výstup:** Widgetový podstrom; nejde o vypočtený klinický údaj nebo potvrzení akce.

**Postup a větve:** Vrací Padding s předaným EdgeInsetsGeometry a Text(text.toUpperCase()). Použije DT.font velikosti 12, váhu w700, aktuální akcent a letterSpacing 1.4. Nemá callback, vlastní maxLines ani ellipsis.

**Volající a souvislosti:** MenuPage předává lokalizované menuSectionHealth a další názvy sekcí; DashboardPage a jiné stránky dodávají své popisky.

**Vedlejší účinky:** Sama neprovádí navigaci, perzistenci nebo léčebný výpočet. Pouze uppercase a sestavení prezentačního podstromu.

**Čas a souběh:** Bez čtení účtu, stáří dat, lokálního času, úložiště, sítě nebo vlastního busy. Obnova vzhledu přichází z nové konfigurace/contextu; neslouží jako potvrzení dokončené akce.

**Chyby a meze:** Uppercase není překlad nebo vyhledání lokalizace. Prázdný řetězec zůstane prázdný text s Padding. Nejde o navigační sekci, semantickou hierarchii celé obrazovky ani klinický stav. Vlastní jednotka neobsahuje catch nebo chybový návrat. Dodaný child/callback a framework mají vlastní kontrakty.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický text "Menu" se předá Text jako "MENU"; prázdný text sám neodstraní vnější Padding.
