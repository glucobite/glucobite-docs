# Téma aplikace, design tokeny a typografické helpery

[Reference](../README.md) · [Technický výklad](../../technika/tema-a-design-tokeny.md) · [Volba vzhledu a notifier](vzhled-a-notifier.md) · [Uživatelské Nastavení](../../uzivatel/nastaveni.md)

**Historický rozsah původních karet:** Následující přehled 21 jednotek odpovídá dříve přijatému snímku zdroje. Doplněk k 6. 11. 2026 přidává jen jednu samostatnou roli; ostatní původní těla a jejich zdrojové pozice se zde znovu neověřují. **Stav k 13. 11. 2026:** karty `AppTheme`, `AppTheme.light` a `AppTheme.dark` popisují kód po RUN8 B9 (`87e2b6589`, 5. 11. 2026) na HEAD `9b636bf08`. Přibyla karta [`AppTheme._build`](#symbol-7c0ca7fa28b86ee0) a jeho šesti callbacků. Šest karet `AppTheme.dark.@resolveWith:1–6` je vyřazeno a odkazuje na nástupce (FIND-D3-2290).

Reference popisuje všechny skutečné jednotky `app_theme.dart` a `design_tokens.dart`: dvě třídy s privátními konstruktory, deset metod (včetně `AppTheme.lightAccentFor` a `AppTheme._build`), dvě volné funkce, šest resolver callbacků v `AppTheme._build` a enum. Celkem 23 platných karet; dalších šest karet vyřazených callbacků zůstává kvůli dohledatelnosti. Deset kompatibilních aliasů a 44 statických tokenů se dokumentuje pod skutečnými vlastníky, bez vymyšlených dalších funkcí.

Tyto moduly sestavují styl a téma. Nečtou zdravotní data, nepřihlašují účet a neprovádějí lokální uložení volby akcentu. Historické komentáře o kontrastu a testech nejsou nová měření. Každá karta má konkrétní příklad **NOT_EXECUTED**; neproběhl widget, render, font test, výpočet kontrastu, klinické posouzení nebo kontrola obsahu vydaného APK.

<a id="symbol-7c67c195f2ef8df6"></a>
## `AppTheme.lightAccentFor`: výběr světlé palety

**Doplněk k 6. 11. 2026:** `SYMBOL-7c67c195f2ef8df6`, zdroj `mobile/lib/core/theme/app_theme.dart:46–53`.

```dart
static AccentPalette lightAccentFor(AccentPalette accent)
```

Vybere světlou katalogovou paletu odpovídající předané paletě, případně pevnou náhradní měděnou paletu.

**Vstup a výsledek:** Jediný povinný poziční parametr `accent` typu `AccentPalette` bez možnosti null a bez výchozí hodnoty. Lze předat běžnou nebo světlou paletu; shoda je určena existujícím operátorem `==`, nikoli názvem barvy. `AccentPalette`: existující `p.lightPalette` prvního odpovídajícího prvku, nebo `AccentPalette.copperLight`. Nevytváří novou paletu a neslibuje vrácení totožné vstupní instance.

**Postup:** Prochází `AccentPreset.values` ve zdrojovém pořadí `copper, lavender, blue, teal, rose`. Pro každý prvek `p` testuje zkráceným OR `p.palette == accent` nebo `p.lightPalette == accent`. Při první shodě ihned vrátí `p.lightPalette`. Po vyčerpání katalogu vrátí `AccentPalette.copperLight`.

**Stav a účinky:** Čte katalogové `final` palety a statickou konstantu. Vlastní tělo nepřiřazuje pole ani nezjišťuje aktuální jas systému či uloženou uživatelskou volbu. V samotném těle je pouze průchod katalogu, porovnání a návrat existující palety. Nevolá úložiště, oznamování ani barevný výpočet. Přijatý operátor `==` je oddělená závislost svázaná shodným zdrojovým regionem.

**Chyby a čas:** Nemá vlastní `catch`, validaci ani větev s výjimkou pro nenalezenou paletu. Hodnota `null` není deklarovaný vstup. Podrobnosti a případné účinky existujícího operátoru rovnosti se tímto tělem neobnovují. Synchronní metoda bez `await` a bez vlastního zámku. Nejvýše prochází pět nynějších katalogových prvků; pořadí první shody je rozhodující. Nejde o měření výkonu nebo potvrzení vykreslení.

**Souvislosti:** Přímý omezeně přečtený kontext `AppTheme.light` na řádcích 42–43 předává výsledek do `_build(GbColors.light, lightAccentFor(accent))`. Tělo `_build` a další změny tématu nejsou touto dávkou posouzeny. Současné tělo popisuje karta [`AppTheme._build`](#symbol-7c0ca7fa28b86ee0). [Vysvětlení shody a náhradní palety](../../technika/tema-a-design-tokeny.md#light-accent-selector) odděluje tento helper od celého sestavení tématu.

**Ruční příklady — NOT_EXECUTED:**

- **LIGHT-SELECT-01 — U prvního odpovídajícího prvku je `p.palette == accent` pravda.** Druhý operand OR nemusí být vyhodnocen; vrátí se `p.lightPalette` tohoto prvku, nikoli vypočtený odstín.
- **LIGHT-SELECT-02 — `p.palette == accent` je nepravda a `p.lightPalette == accent` je pravda.** Vrátí se katalogová `p.lightPalette`. Nejde o záruku vrácení totožné vstupní instance; rovnost je samostatný existující operátor.
- **LIGHT-SELECT-03 — Pro všechny prvky jsou obě porovnání operátorem `==` nepravdivá.** Po průchodu smyčkou vrátí `AccentPalette.copperLight`. Bez výjimky pro nepodporovanou paletu, bez úpravy jednotlivých barev.
- **LIGHT-SELECT-04 — Pokud by podle `==` odpovídalo více prvků katalogu.** Rozhoduje první shoda v pořadí `AccentPreset.values`; v těle není výběr nejbližší barvy ani další preference. Jde o podmíněnou hranici algoritmu, nikoli tvrzení, že nynější katalog má duplicity.

Žádná metoda, UI, paleta nebo SDK se v tomto dokumentačním přezkumu nespustily. Příklady nejsou měření kontrastu ani klinické schválení.

<a id="tokeny-dt"></a>
## Vlastněné statické položky `DT`

| Jméno | Typ | Doslovná hodnota nebo vazba | Skupina a význam |
|---|---|---|---|
| `bg` | `Color` | `Color(0xFF131009)` | Plochy a rámečky: Pevný token tmavé palety, nikoli dynamický akcent. |
| `surface` | `Color` | `Color(0xFF1E1810)` | Plochy a rámečky: Pevný token tmavé palety, nikoli dynamický akcent. |
| `surface2` | `Color` | `Color(0xFF2A2117)` | Plochy a rámečky: Pevný token tmavé palety, nikoli dynamický akcent. |
| `surface3` | `Color` | `Color(0xFF352A1D)` | Plochy a rámečky: Pevný token tmavé palety, nikoli dynamický akcent. |
| `border` | `Color` | `Color(0xFF34291C)` | Plochy a rámečky: Pevný token tmavé palety, nikoli dynamický akcent. |
| `border2` | `Color` | `Color(0xFF463726)` | Plochy a rámečky: Pevný token tmavé palety, nikoli dynamický akcent. |
| `accent` | `Color` | `Color(0xFFE0954E)` | Výchozí měděný akcent: Statická výchozí paleta; uživatelův akcent se bere zvlášť z AccentPalette. |
| `accentStrong` | `Color` | `Color(0xFFEBA45E)` | Výchozí měděný akcent: Statická výchozí paleta; uživatelův akcent se bere zvlášť z AccentPalette. |
| `accentPress` | `Color` | `Color(0xFFC47F3E)` | Výchozí měděný akcent: Statická výchozí paleta; uživatelův akcent se bere zvlášť z AccentPalette. |
| `accentTint` | `Color` | `Color(0x24E0954E)` | Výchozí měděný akcent: Statická výchozí paleta; uživatelův akcent se bere zvlášť z AccentPalette. |
| `accentTint2` | `Color` | `Color(0x38E0954E)` | Výchozí měděný akcent: Statická výchozí paleta; uživatelův akcent se bere zvlášť z AccentPalette. |
| `onAccent` | `Color` | `Color(0xFF221604)` | Výchozí měděný akcent: Statická výchozí paleta; uživatelův akcent se bere zvlášť z AccentPalette. |
| `gluIn` | `Color` | `Color(0xFF5BC97C)` | Zóny glykémie: Pevná prezentační barva; ne test správnosti nebo čerstvosti čísla. |
| `gluLow` | `Color` | `Color(0xFFEA6C64)` | Zóny glykémie: Pevná prezentační barva; ne test správnosti nebo čerstvosti čísla. R6 (6. 11. 2026, kontrast): dřív `Color(0xFFE85F57)`. |
| `gluHigh` | `Color` | `Color(0xFFF2D35B)` | Zóny glykémie: Pevná prezentační barva; ne test správnosti nebo čerstvosti čísla. |
| `gluInTint` | `Color` | `Color(0x245BC97C)` | Zóny glykémie: Pevná prezentační barva; ne test správnosti nebo čerstvosti čísla. |
| `gluLowTint` | `Color` | `Color(0x21EA6C64)` | Zóny glykémie: Pevná prezentační barva; ne test správnosti nebo čerstvosti čísla. R6: tón nového `gluLow`, dřív `Color(0x21E85F57)`. |
| `gluHighTint` | `Color` | `Color(0x29F2D35B)` | Zóny glykémie: Pevná prezentační barva; ne test správnosti nebo čerstvosti čísla. |
| `text` | `Color` | `Color(0xFFF4EEE6)` | Text: Pevná role hierarchie textu; aktuální kontrast nebyl měřen. |
| `text2` | `Color` | `Color(0xFFB8AC9E)` | Text: Pevná role hierarchie textu; aktuální kontrast nebyl měřen. |
| `text3` | `Color` | `Color(0xFFA09383)` | Text: Pevná role hierarchie textu; aktuální kontrast nebyl měřen. |
| `good` | `Color` | `Color(0xFF5BC97C)` | Stav a informace: Role zobrazení, její klinický nebo provozní význam určuje caller. |
| `warn` | `Color` | `Color(0xFFE6A93E)` | Stav a informace: Role zobrazení, její klinický nebo provozní význam určuje caller. |
| `bad` | `Color` | `Color(0xFFEA6C64)` | Stav a informace: Role zobrazení, její klinický nebo provozní význam určuje caller. R6: rovná se `gluLow`, dřív `Color(0xFFE85F57)`. |
| `info` | `Color` | `Color(0xFF5AA6E0)` | Stav a informace: Role zobrazení, její klinický nebo provozní význam určuje caller. |
| `infoTint` | `Color` | `Color(0x295AA6E0)` | Stav a informace: Role zobrazení, její klinický nebo provozní význam určuje caller. |
| `infoBg` | `Color` | `Color(0xFF13212D)` | Stav a informace: Role zobrazení, její klinický nebo provozní význam určuje caller. |
| `infoText` | `Color` | `Color(0xFFD6E8F7)` | Stav a informace: Role zobrazení, její klinický nebo provozní význam určuje caller. |
| `infoLine` | `Color` | `Color(0xFF8EC5F0)` | Stav a informace: Role zobrazení, její klinický nebo provozní význam určuje caller. |
| `rCard` | `double` | `18` | Zaoblení: Požadovaný poloměr v logických rozměrech, ne naměřený pixelový výsledek. |
| `rBtn` | `double` | `14` | Zaoblení: Požadovaný poloměr v logických rozměrech, ne naměřený pixelový výsledek. |
| `rChip` | `double` | `11` | Zaoblení: Požadovaný poloměr v logických rozměrech, ne naměřený pixelový výsledek. |
| `rPill` | `double` | `999` | Zaoblení: Požadovaný poloměr v logických rozměrech, ne naměřený pixelový výsledek. |
| `s1` | `double` | `4` | Rozestupy: Statická stupnice rozestupů; s7 není deklarováno. |
| `s2` | `double` | `8` | Rozestupy: Statická stupnice rozestupů; s7 není deklarováno. |
| `s3` | `double` | `12` | Rozestupy: Statická stupnice rozestupů; s7 není deklarováno. |
| `s4` | `double` | `16` | Rozestupy: Statická stupnice rozestupů; s7 není deklarováno. |
| `s5` | `double` | `20` | Rozestupy: Statická stupnice rozestupů; s7 není deklarováno. |
| `s6` | `double` | `24` | Rozestupy: Statická stupnice rozestupů; s7 není deklarováno. |
| `s8` | `double` | `32` | Rozestupy: Statická stupnice rozestupů; s7 není deklarováno. |
| `targetLow` | `double` | `3.9` | Výchozí cíle: Kanonický programový default mmol/L; osobní cíl dodává caller, nejde o osobní léčebné doporučení. |
| `targetHigh` | `double` | `10.0` | Výchozí cíle: Kanonický programový default mmol/L; helper nevynucuje správné pořadí mezí. |
| `tnumFeatures` | `List<FontFeature>` | `[FontFeature.tabularFigures()]` | Typografie: Požadavek na tabulkové číslice, ne měření skutečných glyphů nebo licence. |
| `fontFamily` | `String` | `'HankenGrotesk'` | Typografie: Rodina deklarovaná v pubspec; žádná nová kontrola obsahu APK. |

<a id="aliasy-apptheme"></a>
## Vlastněné statické položky `AppTheme`

| Jméno | Typ | Doslovná hodnota nebo vazba | Skupina a význam |
|---|---|---|---|
| `accentOrange` | `Color` | `DT.accent` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `accentGreen` | `Color` | `DT.gluIn` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `errorRed` | `Color` | `DT.bad` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `bgMain` | `Color` | `DT.bg` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `bgCard` | `Color` | `DT.surface` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `bgElement` | `Color` | `DT.surface2` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `border` | `Color` | `DT.border` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `textPrimary` | `Color` | `DT.text` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `textSecondary` | `Color` | `DT.text2` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |
| `navBar` | `Color` | `DT.bg` | Kompatibilní alias: Pevný alias DT, ne automaticky uživatelem zvolená AccentPalette. |

<a id="komponentni-role"></a>
## Vlastní komponentní role `AppTheme.dark`

Od RUN8 B9 (5. 11. 2026) tyto role nastavuje [`AppTheme._build`](#symbol-7c0ca7fa28b86ee0) pro obě témata. Tabulka uvádí tmavé hodnoty: `DT.x` zde znamená `c.x` sady `GbColors.dark` se stejnou hodnotou, světlé téma bere tutéž roli z `GbColors.light`. Jezdec vypnutého přepínače je `c.knobOff`, tedy tmavě `Color(0xFFCFC3B4)` a světle `Color(0xFF7A6C5D)`. Nadpis si kvůli stabilní kotvě ponechává původní jméno. Tato mapa popisuje deklarace, nikoli naměřené pixely nebo úplné chování frameworku. Neuvedené property mohou používat frameworkové defaulty.

| Oblast | Explicitní konfigurace |
|---|---|
| `AppBar` | Pozadí DT.bg, obsah DT.text, elevation=0, tint transparent. Titulek HankenGrotesk: fontSize=21, w800, letterSpacing=-0.3. |
| `Card` | DT.surface, elevation=0, tint transparent, radius DT.rCard, BorderSide(DT.border,width:1). |
| `BottomNavigationBar` | DT.bg; selectedItemColor=accent.accent, unselectedItemColor=DT.text3; oba labely fontSize 11/w600, typ fixed. |
| `NavigationBar` | DT.bg, indicatorColor=accent.accentTint, tint transparent. |
| `Drawer` | DT.bg a transparentní tint. |
| `InputDecoration` | filled=true, fillColor=DT.surface2. Běžné okraje DT.border; fokus accent.accent/width 1.5; radius DT.rBtn; hintStyle DT.text3, labelStyle DT.text2. |
| `FilledButton` | accent.accent/accent.onAccent, padding horizontal 18/vertical 15, HankenGrotesk 15.5/w700, radius DT.rBtn. |
| `ElevatedButton` | accent.accent/accent.onAccent, elevation 0, padding horizontal 18/vertical 15, HankenGrotesk 15.5/w700, radius DT.rBtn. |
| `OutlinedButton` | foreground accent.accent, side DT.border2, padding horizontal 18/vertical 15, fontSize 15.5/w700, radius DT.rBtn. |
| `TextButton` | foregroundColor=accent.accent; ostatní vlastnosti zde explicitně neurčuje. |
| `SegmentedButton` | Selected background DT.surface3, jinak transparent; selected foreground DT.text, jinak DT.text2; side DT.border/width 1. |
| `Switch` | Selected track accent.accent, jinak DT.surface3; thumb white, jinak Color(0xFFCFC3B4); outline accent.accent, jinak DT.border2. |
| `BottomSheet` | Pozadí i modal pozadí DT.surface, transparentní tint, horní radius 26. |
| `SnackBar` | DT.surface3; text HankenGrotesk 13.5/w600/DT.text; radius DT.rBtn a DT.border2, floating. |
| `ProgressIndicator` | Color=accent.accent. |
| `ListTile` | IconColor=accent.accent, textColor=DT.text. |
| `Divider` | DT.border, thickness 1. |
| `PopupMenu` | DT.surface2, transparentní tint, radius DT.rBtn a side DT.border. |
| `Chip` | Pozadí DT.surface, selected accent.accent, checkmark accent.onAccent/show=true, side DT.border2. Label HankenGrotesk 13.5/w600, selected accent.onAccent, jinak DT.text2; radius DT.rPill. |

## Rozcestník jednotek

- [`AppTheme`](#symbol-74fcf177c0c06e81)
- [`AppTheme._`](#symbol-5e778fe076f8eecb)
- [`AppTheme.light`](#symbol-6e2e50cc99217fa6)
- [`AppTheme.dark`](#symbol-43c852572d7c88c4)
- [`AppTheme._build`](#symbol-7c0ca7fa28b86ee0)
- [`AppTheme._build.@resolveWith:1`](#symbol-7ace42b8757287c6)
- [`AppTheme._build.@resolveWith:2`](#symbol-440c7e10c087fc7a)
- [`AppTheme._build.@resolveWith:3`](#symbol-1d76b224ef06045f)
- [`AppTheme._build.@resolveWith:4`](#symbol-a1c1cd514353d722)
- [`AppTheme._build.@resolveWith:5`](#symbol-f038f1774eb8d79d)
- [`AppTheme._build.@resolveWith:6`](#symbol-a49ce228dc922e26)
- [`AppTheme.dark.@resolveWith:1`](#symbol-5c2dcf4b68ff6922) (vyřazeno)
- [`AppTheme.dark.@resolveWith:2`](#symbol-53bf847122b117cf) (vyřazeno)
- [`AppTheme.dark.@resolveWith:3`](#symbol-363883d56286065e) (vyřazeno)
- [`AppTheme.dark.@resolveWith:4`](#symbol-67da64015ee64672) (vyřazeno)
- [`AppTheme.dark.@resolveWith:5`](#symbol-64337e5717ce8812) (vyřazeno)
- [`AppTheme.dark.@resolveWith:6`](#symbol-bda26fdde2fe0bd3) (vyřazeno)
- [`DT`](#symbol-ca074adae9f28f4d)
- [`DT._`](#symbol-5fd373cad2ec0c30)
- [`DT.font`](#symbol-45b8b75b0f59f3e6)
- [`DT.display`](#symbol-d97cdf7ae1bb909e)
- [`DT.title`](#symbol-dabacebda7d26ce8)
- [`DT.body`](#symbol-027ba22307577656)
- [`DT.label`](#symbol-75ed5083765b0039)
- [`DT.numStyle`](#symbol-7bf20d49235a25c4)
- [`GluZone`](#symbol-46f0e54a1da9fcaa)
- [`glucoseZone`](#symbol-404be87c9df9827c)
- [`glucoseColor`](#symbol-08ef3bce7db35cc8)

<a id="symbol-74fcf177c0c06e81"></a>
## `AppTheme`

**ID:** `SYMBOL-74fcf177c0c06e81` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:16–356`.

```dart
class AppTheme {
```

Úplná tabulka všech 10 [vlastněných statických tokenů a aliasů](#aliasy-apptheme) uvádí typ i doslovnou hodnotu; nejde o další callable identity.

**Účel:** Sdružuje továrny Material tématu (světlé i tmavé), výběr světlé varianty akcentu a starší barevné aliasy.

**Vstupy a typy:** Deset static const Color aliasů na DT; metody light a dark s pojmenovaným AccentPalette accent, lightAccentFor a privátní builder _build(GbColors, AccentPalette).

**Výstup:** AppTheme jako statický jmenný prostor, nikoli samostatný widget nebo ThemeExtension.

**Postup a větve:** Kompozit: privátní konstruktor AppTheme._, deset aliasů, light, lightAccentFor, dark a _build se šesti resolvery. Od RUN8 B9 (87e2b6589, 5. 11. 2026) light i dark jen delegují na _build: light s barvami GbColors.light a světlou variantou akcentu, dark s GbColors.dark. Alias accentOrange zůstává pevný DT.accent, ne aktuální uživatelská paleta.

**Vedlejší účinky:** Samotná třída preference nečte a nic neukládá.

**Chyby a meze:** Aliasy nesou jen tmavé hodnoty DT a ve světlém tématu se nepřepínají. Komentované historické kontrastní poměry nejsou nové měření.

**Volající a návaznosti:** GlucoBiteApp pro normální i force-update MaterialApp (theme = light, darkTheme = dark); aliasy čtou starší widgety přímo.

**Čas a souběh:** Bez vlastní cache, notifieru nebo timeru; ThemeData vzniká při každém volání metody.

**Konkrétní příklad — NOT_EXECUTED:** Uživatel změní akcent na jinou předvolbu a GlucoBiteApp předá její paletu do light i dark.

**Očekávaný výsledek podle zdroje:** Obě témata dostanou nový akcent, světlé jeho světlou variantu. AppTheme.accentOrange zůstane alias pevné měděné DT.accent.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-5e778fe076f8eecb"></a>
## `AppTheme._`

**ID:** `SYMBOL-5e778fe076f8eecb` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:17–17`.

```dart
AppTheme._();
```

**Účel:** Brání veřejnému výchozímu vytváření instance statického kontejneru.

**Vstupy a typy:** Bez argumentů; privátní pojmenovaný constructor AppTheme._.

**Výstup:** AppTheme při použití uvnitř stejné knihovny.

**Postup a větve:** Prázdný constructor; nevytváří ThemeData ani nepouští load nastavení.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Není veřejná aplikační továrna pro změnu vzhledu; používají se statické metody.

**Volající a návaznosti:** Vlastní třída; současný instanční caller není pro statické použití potřebný.

**Čas a souběh:** Bez asynchronní práce.

**Konkrétní příklad — NOT_EXECUTED:** Volající potřebuje téma pro MaterialApp.

**Očekávaný výsledek podle zdroje:** Použije AppTheme.dark/light, nikoli veřejný AppTheme() nebo změnu uloženého režimu.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-6e2e50cc99217fa6"></a>
## `AppTheme.light`

**ID:** `SYMBOL-6e2e50cc99217fa6` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:42–43`.

```dart
static ThemeData light({AccentPalette accent = AccentPalette.copper}) =>
      _build(GbColors.light, lightAccentFor(accent));
```

**Účel:** Sestaví světlé Material3 téma z barev GbColors.light a světlé varianty zvoleného akcentu.

**Vstupy a typy:** Pojmenovaný AccentPalette accent s výchozí AccentPalette.copper. Očekává se tmavá předvolba z Nastavení (notifier.accent.palette); projde i světlá paleta.

**Výstup:** Nová ThemeData z _build s Brightness.light (podle GbColors.light.brightness).

**Postup a větve:** lightAccentFor(accent) vybere světlou paletu téže předvolby (neznámá paleta → AccentPalette.copperLight). Výsledek předá s GbColors.light do _build. Vlastní větev ani ColorScheme metoda nemá.

**Vedlejší účinky:** Jen vytvoření ThemeData v _build; nic nečte z úložiště a nic neukládá.

**Chyby a meze:** Komentář nad metodou (ř. 36–37) tvrdí, že aplikace světlý režim nezapne, protože AppSettingsNotifier.effectiveThemeMode vrací vždy tmavý. GlucoBiteApp ale bere themeMode z AppSettingsNotifier.themeMode, tedy z volby Tmavý / Světlý / Podle systému (AppearanceStore, výchozí tmavý); effectiveThemeMode je jen @visibleForTesting převod starého klíče theme_mode (FIND-D3-2420). Převod obrazovek z pevných DT.* barev na GbColors podle komentáře hotový není; vzhled světlého tématu se zde neověřuje.

**Volající a návaznosti:** MaterialApp.theme a MaterialApp.router.theme v GlucoBiteApp (obě větve, akcent notifier.accent.palette). Podle kontraktu ThemeMode ho framework použije v režimu light, nebo v režimu system při světlém jasu zařízení.

**Čas a souběh:** Synchronní, bez cache a bez čtení uložené volby.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se light(accent: AccentPalette.lavender).

**Očekávaný výsledek podle zdroje:** lightAccentFor vrátí AccentPalette.lavenderLight a _build sestaví světlé téma s ColorScheme.light. Tmavé téma, které metoda vracela před RUN8 B9, se už nevrací.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-43c852572d7c88c4"></a>
## `AppTheme.dark`

**ID:** `SYMBOL-43c852572d7c88c4` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:59–60`.

```dart
static ThemeData dark({AccentPalette accent = AccentPalette.copper}) =>
      _build(GbColors.dark, accent);
```

[Mapa 19 komponentních rolí](#komponentni-role) doplňuje konfiguraci každé vlastní Material části; sestavuje ji [`AppTheme._build`](#symbol-7c0ca7fa28b86ee0).

**Účel:** Sestaví tmavé Material3 téma z barev GbColors.dark a zvoleného akcentu.

**Vstupy a typy:** Pojmenovaný AccentPalette accent s výchozí AccentPalette.copper; tmavá sada GbColors.dark (barvy 1 : 1 z DT, vlastní onGood a onBad).

**Výstup:** Nová ThemeData z _build s Brightness.dark a v extensions [accent, GbColors.dark].

**Postup a větve:** Předá GbColors.dark a beze změny akcent do _build. ColorScheme, textové téma a 19 komponentních rolí sestavuje _build.

**Vedlejší účinky:** Jen vytvoření ThemeData a resolver closure v _build; samo neprovádí render, úložiště ani síť.

**Chyby a meze:** Proti revizi před RUN8 B9 se tmavé hodnoty nemění s výjimkou onError: dřív Colors.white, nyní GbColors.dark.onBad Color(0xFF2A0B08) (R6, 6. 11. 2026). ThemeData není ověření kontrastu, fontů v APK ani správnosti klinické barvy. AppBar title má velikost 21; komentářových 23 není hodnota stylu.

**Volající a návaznosti:** MaterialApp.darkTheme a MaterialApp.router.darkTheme v GlucoBiteApp s notifier.accent.palette; widgetové testy, které staví tmavé téma.

**Čas a souběh:** Synchronní konstrukce při každém rebuildu MaterialApp; bez lokálního I/O a memoizace.

**Konkrétní příklad — NOT_EXECUTED:** Předá se AccentPalette.blue.

**Očekávaný výsledek podle zdroje:** Primary a explicitní akcentní komponenty použijí modrou; gluIn, gluLow, gluHigh, plochy a texty zůstanou z GbColors.dark (= DT).

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-7c0ca7fa28b86ee0"></a>
## `AppTheme._build`

**ID:** `SYMBOL-7c0ca7fa28b86ee0` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:62–355`.

```dart
static ThemeData _build(GbColors c, AccentPalette accent) {
```

[Mapa 19 komponentních rolí](#komponentni-role) uvádí tmavé hodnoty; světlé téma bere tytéž role z `GbColors.light`.

**Účel:** Jediný builder obou témat: z barevné sady GbColors a akcentu sestaví celé Material3 ThemeData.

**Vstupy a typy:** Poziční GbColors c (GbColors.dark nebo GbColors.light) a AccentPalette accent (u světlého tématu už světlá varianta z lightAccentFor). Privátní statická metoda bez výchozích hodnot.

**Výstup:** Nová ThemeData: useMaterial3, colorScheme, extensions [accent, c], brightness = c.brightness, scaffoldBackgroundColor c.bg, cardColor c.surface, dividerColor c.border, textTheme a 19 komponentních témat.

**Postup a větve:** brightness = c.brightness; primaryContainer = Color.alphaBlend(accent.accentTint, c.surface). Při Brightness.dark vznikne ColorScheme.dark, jinak ColorScheme.light, obojí s 21 explicitními argumenty: primary a onPrimary z akcentu, secondary gluIn s onGood, error bad s onBad, tertiary info s kontejnery infoBg a infoText, outline border2 a outlineVariant border. Větve se liší jen v surfaceContainerLowest a surfaceContainerLow: u tmavé bg a surface, u světlé surface a bg. TextTheme vznikne z ThemeData(brightness, useMaterial3: true).textTheme.apply s DT.fontFamily a barvou c.text. thumbOff = c.knobOff. Komponenty od AppBar po Chip berou barvy z c a z akcentu; poloměry (DT.rCard, DT.rBtn, DT.rPill), písmo a velikosti zůstávají pevné z DT. Šest resolverů @resolveWith:1–6 leží v segmentedButtonTheme, switchTheme a chipTheme.

**Vedlejší účinky:** Tvoří konfiguraci a resolver closure, které zachytí c, accent a thumbOff; samo neprovádí render, úložiště ani síť.

**Chyby a meze:** Větev určuje jen c.brightness, ne jméno volající metody. Vstup se nevaliduje. Nejde o měřený kontrast, dostupnost fontu v APK ani klinickou správnost barev. Obrazovky, které berou pevné DT.* přímo, se světlou sadou nemění.

**Volající a návaznosti:** Jen AppTheme.light (GbColors.light, lightAccentFor(accent)) a AppTheme.dark (GbColors.dark, accent).

**Čas a souběh:** Synchronní; při každém volání nové objekty, bez cache.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se _build(GbColors.light, AccentPalette.copperLight).

**Očekávaný výsledek podle zdroje:** ColorScheme.light, kde surfaceContainerLowest je plocha surface Color(0xFFFFFFFF) a surfaceContainerLow je bg Color(0xFFF7F3EE). Extensions obsahují copperLight a GbColors.light; vypnutý jezdec přepínače má Color(0xFF7A6C5D).

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-7ace42b8757287c6"></a>
## `AppTheme._build.@resolveWith:1`

**ID:** `SYMBOL-7ace42b8757287c6` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:263–268`.

```dart
backgroundColor: WidgetStateProperty.resolveWith((states) {
            if (states.contains(WidgetState.selected)) {
              return c.surface3;
            }
            return Colors.transparent;
          }),
```

Nahrazuje vyřazenou identitu [`AppTheme.dark.@resolveWith:1`](#symbol-5c2dcf4b68ff6922).

**Cílový kontrakt callbacku podle čtené primární frameworkové deklarace:**

```text
Color? Function(Set<WidgetState> states) — expected target WidgetStateProperty<Color?>; source returns a concrete Color
```

**Účel:** Vybere pozadí segmentového tlačítka podle selected stavu.

**Vstupy a typy:** `Set<WidgetState>` states; zachycená sada c.

**Výstup:** Vlastní větev vrací Color; cílová property připouští Color?.

**Postup a větve:** Je-li selected, c.surface3; jinak Colors.transparent. Ostatní stavy se samostatně nerozlišují.

**Vedlejší účinky:** Bez mutace nebo I/O.

**Chyby a meze:** Nevyjadřuje platnost zvolené hodnoty a není úplným popisem disabled nebo focus renderu celého widgetu.

**Volající a návaznosti:** ButtonStyle.backgroundColor v segmentedButtonTheme z AppTheme._build.

**Čas a souběh:** Vyhodnotí aktuální předanou množinu stavů.

**Konkrétní příklad — NOT_EXECUTED:** Světlé téma; množina obsahuje selected i disabled.

**Očekávaný výsledek podle zdroje:** Vrátí c.surface3 světlé sady, Color(0xFFEBE3D9); v tmavém tématu DT.surface3. Closure testuje pouze selected.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-440c7e10c087fc7a"></a>
## `AppTheme._build.@resolveWith:2`

**ID:** `SYMBOL-440c7e10c087fc7a` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:269–274`.

```dart
foregroundColor: WidgetStateProperty.resolveWith((states) {
            if (states.contains(WidgetState.selected)) {
              return c.text;
            }
            return c.text2;
          }),
```

Nahrazuje vyřazenou identitu [`AppTheme.dark.@resolveWith:2`](#symbol-53bf847122b117cf).

**Cílový kontrakt callbacku podle čtené primární frameworkové deklarace:**

```text
Color? Function(Set<WidgetState> states) — expected target WidgetStateProperty<Color?>; source returns a concrete Color
```

**Účel:** Vybere barvu obsahu segmentového tlačítka.

**Vstupy a typy:** `Set<WidgetState>` states; zachycená sada c.

**Výstup:** Color v cílovém Color? kontraktu.

**Postup a větve:** Selected vrací c.text, jinak c.text2; hover, pressed ani disabled se zvlášť netestují.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Výběr barvy není nové měření čitelnosti nebo kontrastu.

**Volající a návaznosti:** ButtonStyle.foregroundColor v segmentedButtonTheme z AppTheme._build.

**Čas a souběh:** Synchronní podle předané množiny.

**Konkrétní příklad — NOT_EXECUTED:** Ve světlém tématu je množina stavů prázdná.

**Očekávaný výsledek podle zdroje:** Vrátí c.text2 světlé sady, Color(0xFF54493E), ne akcent.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-1d76b224ef06045f"></a>
## `AppTheme._build.@resolveWith:3`

**ID:** `SYMBOL-1d76b224ef06045f` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:281–284`.

```dart
trackColor: WidgetStateProperty.resolveWith((states) =>
            states.contains(WidgetState.selected)
                ? accent.accent
                : c.surface3,),
```

Nahrazuje vyřazenou identitu [`AppTheme.dark.@resolveWith:3`](#symbol-363883d56286065e).

**Cílový kontrakt callbacku podle čtené primární frameworkové deklarace:**

```text
Color? Function(Set<WidgetState> states) — expected target WidgetStateProperty<Color?>; source returns a concrete Color
```

**Účel:** Vybere barvu dráhy přepínače.

**Vstupy a typy:** `Set<WidgetState>` states; zachycené c a AccentPalette accent.

**Výstup:** Color v cílovém Color? kontraktu.

**Postup a větve:** Selected vrací accent.accent, jinak c.surface3.

**Vedlejší účinky:** Bez změny skutečné hodnoty přepínače.

**Chyby a meze:** Barva sama přepínač nezapíná a neověřuje službu, kterou přepínač ovládá.

**Volající a návaznosti:** SwitchThemeData.trackColor v AppTheme._build.

**Čas a souběh:** Čte paletu zachycenou při konkrétní konstrukci ThemeData.

**Konkrétní příklad — NOT_EXECUTED:** Selected s modrou paletou.

**Očekávaný výsledek podle zdroje:** Vrátí její accent; nevytvoří zápis nastavení.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-a1c1cd514353d722"></a>
## `AppTheme._build.@resolveWith:4`

**ID:** `SYMBOL-a1c1cd514353d722` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:285–288`.

```dart
thumbColor: WidgetStateProperty.resolveWith((states) =>
            states.contains(WidgetState.selected)
                ? Colors.white
                : thumbOff,),
```

Nahrazuje vyřazenou identitu [`AppTheme.dark.@resolveWith:4`](#symbol-67da64015ee64672).

**Cílový kontrakt callbacku podle čtené primární frameworkové deklarace:**

```text
Color? Function(Set<WidgetState> states) — expected target WidgetStateProperty<Color?>; source returns a concrete Color
```

**Účel:** Vybere barvu jezdce přepínače.

**Vstupy a typy:** `Set<WidgetState>` states; zachycený thumbOff (= c.knobOff).

**Výstup:** Color v cílovém Color? kontraktu.

**Postup a větve:** Selected vrací Colors.white, jinak thumbOff: tmavá sada Color(0xFFCFC3B4), světlá Color(0xFF7A6C5D).

**Vedlejší účinky:** Bez I/O nebo interakce.

**Chyby a meze:** Barva není odvozena z datového ani klinického stavu; další WidgetState nemají vlastní větev.

**Volající a návaznosti:** SwitchThemeData.thumbColor v AppTheme._build.

**Čas a souběh:** Synchronní.

**Konkrétní příklad — NOT_EXECUTED:** Světlé téma; množina obsahuje disabled bez selected.

**Očekávaný výsledek podle zdroje:** Vrátí Color(0xFF7A6C5D); v tmavém tématu Color(0xFFCFC3B4). Tím se netvrdí veškeré chování disabled přepínače.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-f038f1774eb8d79d"></a>
## `AppTheme._build.@resolveWith:5`

**ID:** `SYMBOL-f038f1774eb8d79d` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:289–292`.

```dart
trackOutlineColor: WidgetStateProperty.resolveWith((states) =>
            states.contains(WidgetState.selected)
                ? accent.accent
                : c.border2,),
```

Nahrazuje vyřazenou identitu [`AppTheme.dark.@resolveWith:5`](#symbol-64337e5717ce8812).

**Cílový kontrakt callbacku podle čtené primární frameworkové deklarace:**

```text
Color? Function(Set<WidgetState> states) — expected target WidgetStateProperty<Color?>; source returns a concrete Color
```

**Účel:** Vybere obrys dráhy přepínače.

**Vstupy a typy:** `Set<WidgetState>` states; zachycené c a akcent.

**Výstup:** Color v cílovém Color? kontraktu.

**Postup a větve:** Selected vrací accent.accent, jinak c.border2.

**Vedlejší účinky:** Bez změny stavu, úložiště nebo služby.

**Chyby a meze:** Nevyhodnocuje povolení nebo platnost přepínače, pouze selected.

**Volající a návaznosti:** SwitchThemeData.trackOutlineColor v AppTheme._build.

**Čas a souběh:** Synchronní nad předanou množinou.

**Konkrétní příklad — NOT_EXECUTED:** Ve světlém tématu chybí selected.

**Očekávaný výsledek podle zdroje:** Vrátí c.border2 světlé sady, Color(0xFFB9A895), bez ohledu na hover nebo focus.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-a49ce228dc922e26"></a>
## `AppTheme._build.@resolveWith:6`

**ID:** `SYMBOL-a49ce228dc922e26` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:345–347`.

```dart
(states) => states.contains(WidgetState.selected)
                ? accent.onAccent
                : c.text2,
```

Nahrazuje vyřazenou identitu [`AppTheme.dark.@resolveWith:6`](#symbol-bda26fdde2fe0bd3).

**Cílový kontrakt callbacku podle čtené primární frameworkové deklarace:**

```text
Color Function(Set<WidgetState> states) — expected WidgetStateColor.resolveWith callback
```

**Účel:** Vybere barvu textu čipu pro selected a ostatní stavy.

**Vstupy a typy:** `Set<WidgetState>` states; zachycené c a akcent.

**Výstup:** Color; WidgetStateColor.resolveWith vyžaduje nonnull callback.

**Postup a větve:** Selected vrací accent.onAccent, jinak c.text2. Vybrané pozadí čipu je zvlášť accent.accent a checkmark je v tématu zapnutý.

**Vedlejší účinky:** Bez nové interakce nebo datového rozhodnutí.

**Chyby a meze:** Barva ani checkmark neprokazují uložení volby; kontrastní test se neprovádí.

**Volající a návaznosti:** TextStyle.color v ChipThemeData.labelStyle z AppTheme._build.

**Čas a souběh:** Vyhodnocuje předanou množinu; prázdná má nonnull barvu.

**Konkrétní příklad — NOT_EXECUTED:** Prázdná množina nebo jen pressed.

**Očekávaný výsledek podle zdroje:** Vrátí c.text2. Selected vrátí onAccent předané palety.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-5c2dcf4b68ff6922"></a>
## `AppTheme.dark.@resolveWith:1`

**ID:** `SYMBOL-5c2dcf4b68ff6922` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:213–218` (revize `b529456df`; na HEAD neexistuje).

Vyřazená jednotka: kvalifikované jméno `AppTheme.dark.@resolveWith:1` v repozitáři od RUN8 B9 (`87e2b6589`, 5. 11. 2026) není, protože `AppTheme.dark` jen deleguje na `AppTheme._build`.

**Nástupce:** [`AppTheme._build.@resolveWith:1`](#symbol-7ace42b8757287c6) na `mobile/lib/core/theme/app_theme.dart:263–268`. Pořadí resolverů je stejné a tělo se liší jen zdrojem barvy (řádky revize → HEAD: `return DT.surface3;`; `return c.surface3;`). U tmavé sady `GbColors.dark` je hodnota stejná, ve světlém tématu se bere ze `GbColors.light`. ID zůstává kvůli dohledatelnosti (FIND-D3-2290).

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-53bf847122b117cf"></a>
## `AppTheme.dark.@resolveWith:2`

**ID:** `SYMBOL-53bf847122b117cf` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:219–224` (revize `b529456df`; na HEAD neexistuje).

Vyřazená jednotka: kvalifikované jméno `AppTheme.dark.@resolveWith:2` v repozitáři od RUN8 B9 (`87e2b6589`, 5. 11. 2026) není, protože `AppTheme.dark` jen deleguje na `AppTheme._build`.

**Nástupce:** [`AppTheme._build.@resolveWith:2`](#symbol-440c7e10c087fc7a) na `mobile/lib/core/theme/app_theme.dart:269–274`. Pořadí resolverů je stejné a tělo se liší jen zdrojem barvy (řádky revize → HEAD: `return DT.text;`; `return c.text;`; `return DT.text2;`; `return c.text2;`). U tmavé sady `GbColors.dark` je hodnota stejná, ve světlém tématu se bere ze `GbColors.light`. ID zůstává kvůli dohledatelnosti (FIND-D3-2290).

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-363883d56286065e"></a>
## `AppTheme.dark.@resolveWith:3`

**ID:** `SYMBOL-363883d56286065e` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:231–234` (revize `b529456df`; na HEAD neexistuje).

Vyřazená jednotka: kvalifikované jméno `AppTheme.dark.@resolveWith:3` v repozitáři od RUN8 B9 (`87e2b6589`, 5. 11. 2026) není, protože `AppTheme.dark` jen deleguje na `AppTheme._build`.

**Nástupce:** [`AppTheme._build.@resolveWith:3`](#symbol-1d76b224ef06045f) na `mobile/lib/core/theme/app_theme.dart:281–284`. Pořadí resolverů je stejné a tělo se liší jen zdrojem barvy (řádky revize → HEAD: `: DT.surface3,),`; `: c.surface3,),`). U tmavé sady `GbColors.dark` je hodnota stejná, ve světlém tématu se bere ze `GbColors.light`. ID zůstává kvůli dohledatelnosti (FIND-D3-2290).

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-67da64015ee64672"></a>
## `AppTheme.dark.@resolveWith:4`

**ID:** `SYMBOL-67da64015ee64672` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:235–238` (revize `b529456df`; na HEAD neexistuje).

Vyřazená jednotka: kvalifikované jméno `AppTheme.dark.@resolveWith:4` v repozitáři od RUN8 B9 (`87e2b6589`, 5. 11. 2026) není, protože `AppTheme.dark` jen deleguje na `AppTheme._build`.

**Nástupce:** [`AppTheme._build.@resolveWith:4`](#symbol-a1c1cd514353d722) na `mobile/lib/core/theme/app_theme.dart:285–288`. Pořadí resolverů je stejné a tělo se liší jen zdrojem barvy (řádky revize → HEAD: `: const Color(0xFFCFC3B4),),`; `: thumbOff,),`). U tmavé sady `GbColors.dark` je hodnota stejná, ve světlém tématu se bere ze `GbColors.light`. ID zůstává kvůli dohledatelnosti (FIND-D3-2290).

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-64337e5717ce8812"></a>
## `AppTheme.dark.@resolveWith:5`

**ID:** `SYMBOL-64337e5717ce8812` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:239–242` (revize `b529456df`; na HEAD neexistuje).

Vyřazená jednotka: kvalifikované jméno `AppTheme.dark.@resolveWith:5` v repozitáři od RUN8 B9 (`87e2b6589`, 5. 11. 2026) není, protože `AppTheme.dark` jen deleguje na `AppTheme._build`.

**Nástupce:** [`AppTheme._build.@resolveWith:5`](#symbol-f038f1774eb8d79d) na `mobile/lib/core/theme/app_theme.dart:289–292`. Pořadí resolverů je stejné a tělo se liší jen zdrojem barvy (řádky revize → HEAD: `: DT.border2,),`; `: c.border2,),`). U tmavé sady `GbColors.dark` je hodnota stejná, ve světlém tématu se bere ze `GbColors.light`. ID zůstává kvůli dohledatelnosti (FIND-D3-2290).

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-bda26fdde2fe0bd3"></a>
## `AppTheme.dark.@resolveWith:6`

**ID:** `SYMBOL-bda26fdde2fe0bd3` · **Zdroj:** `mobile/lib/core/theme/app_theme.dart:294–296` (revize `b529456df`; na HEAD neexistuje).

Vyřazená jednotka: kvalifikované jméno `AppTheme.dark.@resolveWith:6` v repozitáři od RUN8 B9 (`87e2b6589`, 5. 11. 2026) není, protože `AppTheme.dark` jen deleguje na `AppTheme._build`.

**Nástupce:** [`AppTheme._build.@resolveWith:6`](#symbol-a49ce228dc922e26) na `mobile/lib/core/theme/app_theme.dart:345–347`. Pořadí resolverů je stejné a tělo se liší jen zdrojem barvy (řádky revize → HEAD: `: DT.text2,`; `: c.text2,`). U tmavé sady `GbColors.dark` je hodnota stejná, ve světlém tématu se bere ze `GbColors.light`. ID zůstává kvůli dohledatelnosti (FIND-D3-2290).

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-ca074adae9f28f4d"></a>
## `DT`

**ID:** `SYMBOL-ca074adae9f28f4d` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:11–216`.

```dart
class DT {
```

Úplná tabulka všech 44 [vlastněných statických tokenů a aliasů](#tokeny-dt) uvádí typ i doslovnou hodnotu; nejde o další callable identity.

**Účel:** Sdružuje pevné design tokeny a typografické továrny.

**Vstupy a typy:** 44 static const položek a šest static TextStyle helperů, bez vlastní instance nebo uložené volby.

**Výstup:** DT jako jmenný prostor tokenů; úplná tabulka uvádí přesné hodnoty a typy.

**Postup a větve:** Kompozit vlastní privátní constructor, font a pět odvozených stylů. Tři zónové tokeny jsou pevné, stejně jako plochy/text/spacing/radii a výchozí měděná.

**Vedlejší účinky:** Sama třída neprovádí I/O, font download nebo změnu dat.

**Chyby a meze:** Pevný DT.accent není automaticky aktuální uživatelský akcent. Historické WCAG/kontrastní komentáře nejsou novým měřením; token sám negarantuje chování každého calleru.

**Volající a návaznosti:** AppTheme, UI31 komponenty a další widgety, které role čtou přímo.

**Čas a souběh:** Static const hodnoty bez mutable úložiště a bez účtového scope.

**Konkrétní příklad — NOT_EXECUTED:** Aplikace zvolí levandulový akcent přes AccentPalette.

**Očekávaný výsledek podle zdroje:** DT.accent zůstane Color(0xFFE0954E); dynamickou paletu musí caller číst z tématu, nikoli ze statické konstanty.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-5fd373cad2ec0c30"></a>
## `DT._`

**ID:** `SYMBOL-5fd373cad2ec0c30` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:12–12`.

```dart
DT._();
```

**Účel:** Odděluje statické tokeny od veřejné konstrukce objektu.

**Vstupy a typy:** Bez argumentů, privátní DT._().

**Výstup:** DT uvnitř stejné knihovny, pokud by byl výslovně použit.

**Postup a větve:** Prázdný constructor, žádné načítání tokenů ze souboru nebo serveru.

**Vedlejší účinky:** Žádné I/O ani tvorba widgetu.

**Chyby a meze:** Veřejný DT() není deklarovaná továrna; používají se static členy.

**Volající a návaznosti:** Vlastní jmenný prostor; pro běžné používání není instance potřeba.

**Čas a souběh:** Synchronní bez lifecycle.

**Konkrétní příklad — NOT_EXECUTED:** Widget potřebuje barvu DT.text.

**Očekávaný výsledek podle zdroje:** Čte static const přímo; nevytvoří se nastavení, ThemeData nebo font loader.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-45b8b75b0f59f3e6"></a>
## `DT.font`

**ID:** `SYMBOL-45b8b75b0f59f3e6` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:130–147`.

```dart
static TextStyle font({
    double fontSize = 14,
    FontWeight fontWeight = FontWeight.w400,
    Color color = text,
    double? letterSpacing,
    double? height,
    bool tnum = false,
  }) {
    return TextStyle(
      fontFamily: fontFamily,
      fontSize: fontSize,
      fontWeight: fontWeight,
      color: color,
      letterSpacing: letterSpacing,
      height: height,
      fontFeatures: tnum ? tnumFeatures : null,
    );
  }
```

**Účel:** Sestaví základní TextStyle podle explicitních parametrů.

**Vstupy a typy:** Named double fontSize=14, FontWeight.w400, Color=text, nullable letterSpacing/height, bool tnum=false.

**Výstup:** TextStyle s family HankenGrotesk.

**Postup a větve:** Přímo předá všechny argumenty. tnum=true nastaví tnumFeatures s tabularFigures, jinak fontFeatures=null. Není zde kopírování rodičovského TextStyle ani převod čísla na text.

**Vedlejší účinky:** Pouze konfigurace stylu, žádné síťové stažení nebo změna zdravotních dat.

**Chyby a meze:** Vlastní helper neověřuje rozsah/konečnost rozměrů nebo skutečnou dostupnost glyphů; framework může mít další pravidla. TabularFigures je požadavek, ne měření šířky nebo licence.

**Volající a návaznosti:** Ostatní DT helpery, AppTheme a konkrétní UI komponenty včetně legendy/TIR.

**Čas a souběh:** Synchronní nová hodnota stylu; žádná cache nebo timer.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se font(fontSize:16,tnum:true,height:1.2).

**Očekávaný výsledek podle zdroje:** Styl má family HankenGrotesk, size 16, height 1.2 a tnumFeatures. tnum:false předá fontFeatures=null, nikoli výsledek ověření fontu.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-d97cdf7ae1bb909e"></a>
## `DT.display`

**ID:** `SYMBOL-d97cdf7ae1bb909e` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:150–157`.

```dart
static TextStyle display({Color color = text, double fontSize = 58}) => font(
        fontSize: fontSize,
        fontWeight: FontWeight.w800,
        color: color,
        letterSpacing: -2,
        height: 0.92,
        tnum: true,
      );
```

**Účel:** Připraví velký numerický styl readoutu.

**Vstupy a typy:** Named Color color=text a double fontSize=58.

**Výstup:** TextStyle delegovaný font helperem.

**Postup a větve:** Předá zadanou barvu/velikost, pevný weight 800, letterSpacing=-2,height=0.92,tnum=true.

**Vedlejší účinky:** Jen konfigurace textu.

**Chyby a meze:** Nezaokrouhluje glykémii, neurčuje její barvu z hodnoty a nehlídá stáří. Skutečné zobrazení závisí na calleru/frameworku.

**Volající a návaznosti:** BigGlucoseReadout přes DT.display(color:c).

**Čas a souběh:** Synchronní, bez měření nebo odběru.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se display(color:DT.gluHigh,fontSize:60).

**Očekávaný výsledek podle zdroje:** Vrátí styl se size 60 a předanou barvou, weight 800/height 0.92/tnum; nevyhodnotí, zda měření skutečně patří nad cíl.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-dabacebda7d26ce8"></a>
## `DT.title`

**ID:** `SYMBOL-dabacebda7d26ce8` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:160–170`.

```dart
static TextStyle title({
    double fontSize = 20,
    Color color = text,
    FontWeight fontWeight = FontWeight.w800,
  }) =>
      font(
        fontSize: fontSize,
        fontWeight: fontWeight,
        color: color,
        letterSpacing: -0.3,
      );
```

**Účel:** Připraví titulkový styl.

**Vstupy a typy:** Named fontSize=20, Color=text, FontWeight.w800.

**Výstup:** TextStyle.

**Postup a větve:** Deleguje font se zadanými třemi argumenty a pevnou letterSpacing=-0.3; ostatní parametry zůstanou defaultní.

**Vedlejší účinky:** Jen tvorba stylu.

**Chyby a meze:** Titulkový helper není automatický titulek AppBar; ten má v AppTheme vlastní explicitní styl.

**Volající a návaznosti:** Například nadpisy Menu/Nastavení a další Text callery.

**Čas a souběh:** Synchronní bez vlastní lokalizace.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se title(fontSize:22,fontWeight:FontWeight.w600).

**Očekávaný výsledek podle zdroje:** Styl má size 22,weight 600 a spacing -0.3; sám nesestaví text ani titulek route.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-027ba22307577656"></a>
## `DT.body`

**ID:** `SYMBOL-027ba22307577656` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:173–184`.

```dart
static TextStyle body({
    double fontSize = 14,
    Color color = text,
    FontWeight fontWeight = FontWeight.w400,
    double? height,
  }) =>
      font(
        fontSize: fontSize,
        fontWeight: fontWeight,
        color: color,
        height: height,
      );
```

**Účel:** Připraví běžný textový styl.

**Vstupy a typy:** Named fontSize=14, Color=text, FontWeight.w400, double? height.

**Výstup:** TextStyle.

**Postup a větve:** Předá argumenty do font; tnum zůstane false a letterSpacing default null.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Nemění jazyk textu a nevyhodnocuje stav či kontrast. Nemá vlastní letterSpacing parametr.

**Volající a návaznosti:** Například vysvětlení v SyaiZapnutiKarta a další textové widgety.

**Čas a souběh:** Synchronní.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se body(fontSize:12,height:1.35,color:DT.text2).

**Očekávaný výsledek podle zdroje:** Vytvoří přesně tento styl, nevyvolá nové měření ani systémové nastavení velikosti písma.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-75ed5083765b0039"></a>
## `DT.label`

**ID:** `SYMBOL-75ed5083765b0039` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:187–198`.

```dart
static TextStyle label({
    double fontSize = 12,
    Color color = text2,
    FontWeight fontWeight = FontWeight.w600,
    double? letterSpacing,
  }) =>
      font(
        fontSize: fontSize,
        fontWeight: fontWeight,
        color: color,
        letterSpacing: letterSpacing,
      );
```

**Účel:** Připraví styl krátkých popisků.

**Vstupy a typy:** Named fontSize=12, Color=text2, FontWeight.w600, double? letterSpacing.

**Výstup:** TextStyle.

**Postup a větve:** Deleguje font s danými argumenty; výchozí height a tnum se nemění.

**Vedlejší účinky:** Bez I/O nebo sestavení významu labelu.

**Chyby a meze:** Není sémantickou klasifikací údaje, barvu může caller přepsat.

**Volající a návaznosti:** Například instrukční nadpisy SyaiZapnutiKarta a štítky dalších částí UI.

**Čas a souběh:** Synchronní.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se label(letterSpacing:0.5).

**Očekávaný výsledek podle zdroje:** Má default size 12,text2,weight 600 a spacing 0.5; žádný vlastník dat není ověřen.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-7bf20d49235a25c4"></a>
## `DT.numStyle`

**ID:** `SYMBOL-7bf20d49235a25c4` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:201–215`.

```dart
static TextStyle numStyle({
    double fontSize = 15,
    Color color = text,
    FontWeight fontWeight = FontWeight.w700,
    double? letterSpacing,
    double? height,
  }) =>
      font(
        fontSize: fontSize,
        fontWeight: fontWeight,
        color: color,
        letterSpacing: letterSpacing,
        height: height,
        tnum: true,
      );
```

**Účel:** Připraví číselný styl s požadavkem tabulkových číslic.

**Vstupy a typy:** Named fontSize=15, Color=text, FontWeight.w700, nullable letterSpacing/height.

**Výstup:** TextStyle.

**Postup a větve:** Deleguje font a vždy tnum=true. Hodnotu čísla nepřijímá a neprovádí její locale/unit formát.

**Vedlejší účinky:** Jen vytvoření stylu.

**Chyby a meze:** Požadavek tabularFigures není důkaz skutečné stejné šířky na konkrétním zařízení. Font nebo jeho práva se neověřují.

**Volající a návaznosti:** StatTile a pravé hodnoty list_rows, dále číselné texty Přehledu.

**Čas a souběh:** Synchronní bez ukládání.

**Konkrétní příklad — NOT_EXECUTED:** Zavolá se numStyle(fontSize:18,color:DT.text3).

**Očekávaný výsledek podle zdroje:** Styl požádá o tabulkové číslice, ale číslo neformátuje ani nenahradí chybějící údaj nulou.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-46f0e54a1da9fcaa"></a>
## `GluZone`

**ID:** `SYMBOL-46f0e54a1da9fcaa` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:219–219`.

```dart
enum GluZone { low, inRange, high }
```

**Účel:** Pojmenuje tři zóny zobrazení pomocníků DT.

**Vstupy a typy:** Bez vstupů; low,inRange,high.

**Výstup:** GluZone.

**Postup a větve:** Enum je výstupem glucoseZone a vstupem mapování glucoseColor. Není totožný s odlišným GlucoseZone typem z mock_cgm_service s dalšími critical variantami.

**Vedlejší účinky:** Žádný výpočet nebo I/O.

**Chyby a meze:** Samotná hodnota inRange není klinické posouzení nebo důkaz živé glykémie.

**Volající a návaznosti:** glucoseZone, glucoseColor a nadcílový symbol BigGlucoseReadout.

**Čas a souběh:** Bez timestampu a historie.

**Konkrétní příklad — NOT_EXECUTED:** Caller dostane GluZone.high.

**Očekávaný výsledek podle zdroje:** Jde o jednu z tří prezentačních kategorií, nikoli automatickou diagnózu nebo criticalHigh z jiného enumu.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-404be87c9df9827c"></a>
## `glucoseZone`

**ID:** `SYMBOL-404be87c9df9827c` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:222–230`.

```dart
GluZone glucoseZone(
  double mmol, {
  double low = DT.targetLow,
  double high = DT.targetHigh,
}) {
  if (mmol < low) return GluZone.low;
  if (mmol > high) return GluZone.high;
  return GluZone.inRange;
}
```

**Související pravidlo:** [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation); samostatný zdrojový kontrakt prezentace, nikoli klinické schválení.

**Účel:** Zařadí číslo do tří prezentačních zón vůči předaným cílům.

**Vstupy a typy:** double mmol; named double low=DT.targetLow a high=DT.targetHigh.

**Výstup:** GluZone.

**Postup a větve:** Nejprve `mmol < low` → low, pak `mmol > high` → high, jinak inRange. U konečných správně seřazených mezí jsou obě rovnosti uvnitř. Vlastní finite/order guard chybí.

**Vedlejší účinky:** Bez měření, zápisu nebo změny cíle.

**Chyby a meze:** NaN value nebo obě NaN meze mohou nechat default inRange. Jediná NaN mez však nevylučuje druhou relaci: low=NaN/high=10/value=11 je high. Obrácené meze řídí pořadí if, ne validátor.

**Volající a návaznosti:** glucoseColor, BigGlucoseReadout a grafové zónové callery; technické UI CALC pravidlo je samostatná vazba.

**Čas a souběh:** Synchronní čistá klasifikace bez stáří nebo akcentu.

**Konkrétní příklad — NOT_EXECUTED:** Předá se mmol=11,low=NaN,high=10; druhá situace finite mmol=10,low=3.9,high=10.

**Očekávaný výsledek podle zdroje:** První případ vybere high přes druhý if; druhý je inRange. Oba jsou ruční zdrojová očekávání, ne klinická či runtime validace.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

<a id="symbol-08ef3bce7db35cc8"></a>
## `glucoseColor`

**ID:** `SYMBOL-08ef3bce7db35cc8` · **Zdroj:** `mobile/lib/core/theme/design_tokens.dart:233–246`.

```dart
Color glucoseColor(
  double mmol, {
  double low = DT.targetLow,
  double high = DT.targetHigh,
}) {
  switch (glucoseZone(mmol, low: low, high: high)) {
    case GluZone.low:
      return DT.gluLow;
    case GluZone.high:
      return DT.gluHigh;
    case GluZone.inRange:
      return DT.gluIn;
  }
}
```

**Související pravidlo:** [CALC-UI-GLUCOSE-PRESENTATION](../../technika/prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation); samostatný zdrojový kontrakt prezentace, nikoli klinické schválení.

**Účel:** Převede prezentační zónu glykémie na pevný barevný token.

**Vstupy a typy:** double mmol a named low/high cíle se stejnými defaulty jako glucoseZone.

**Výstup:** Color z DT.gluLow/gluHigh/gluIn.

**Postup a větve:** Deleguje glucoseZone s nezměněnými parametry; switch mapuje low→gluLow,high→gluHigh,inRange→gluIn. Nenese vlastní Color override.

**Vedlejší účinky:** Bez měření, alarmu, sítě nebo změny palety.

**Chyby a meze:** Nedoplňuje finite/ordering validaci. Je nezávislý na uživatelském akcentu; override a▲ řeší až BigGlucoseReadout.

**Volající a návaznosti:** BigGlucoseReadout, CGM graf a další barevné callery.

**Čas a souběh:** Synchronní bez čerstvosti.

**Konkrétní příklad — NOT_EXECUTED:** Předá se finite mmol=11,low=3.9,high=10 a uživatel má modrý akcent.

**Očekávaný výsledek podle zdroje:** Vrátí pevnou DT.gluHigh, nikoli accent.accent. Barva neprokazuje klinickou vhodnost prahu nebo aktuální měření.

**Souvislosti:** [Sestavení tématu a tokeny](../../technika/tema-a-design-tokeny.md) · [Již popsaná volba akcentu a notifier](vzhled-a-notifier.md).

