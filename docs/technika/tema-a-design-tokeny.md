# Sestavení tmavého tématu a pevné design tokeny

[Sdílené ovládací prvky a řádky](sdilene-ovladace-a-radky.md) používají zdejší tokeny a akcent jako kontext pro své vlastní prezentační smlouvy.

[Technická příručka](README.md) · [21 úplných karet a 54 tokenů](../reference/mobile/tema-a-design-tokeny.md) · [Volba akcentu, jazyk a ukládání](vzhled-aplikace.md) · [Uživatelské Nastavení](../uzivatel/nastaveni.md)

## Co tato část připravuje

`AppTheme` vytváří konfiguraci Material vzhledu a `DT` poskytuje pevné tokeny a typografické továrny. Ani jeden modul nečte senzor, nesynchronizuje účet, neukládá nastavení a nepočítá léčebnou dávku. Zónové pomocníky v témže tokenovém souboru je nutné chápat jako prezentační převod čísla a cíle na zónu/barvu.

**Historický rozsah:** Celé dva soubory mají 21 vlastních jednotek: dvě třídy s privátními konstruktory, osm metod, dvě volné funkce, šest resolverů a enum. Statické položky jsou popsány pod skutečnou třídou: 44 tokenů DT a deset starších aliasů AppTheme. Přesnou hodnotu každého tokenu a typ uvádí [úplná tabulka reference](../reference/mobile/tema-a-design-tokeny.md#tokeny-dt). Z barevné konstanty nevzniká samostatná uživatelská funkce.

<a id="light-accent-selector"></a>
## Výběr světlé palety z katalogu

Doplněk k 6. 11. 2026 se týká pouze `AppTheme.lightAccentFor` na řádcích 46–53. Helper nepřepočítává odstíny vstupních barev. Prochází předvolby v pořadí katalogu a porovná vstup operátorem `==` s běžnou i světlou paletou každé předvolby. Vrátí světlou paletu první shody. Pokud nenajde žádnou shodu, použije pevnou `AccentPalette.copperLight`.

Rovnost zde neznamená hledání nejbližší barvy ani porovnání podle názvu. Tělo existujícího operátoru palety se v této dávce znovu nepřezkoumává; zachován je jeho přijatý výklad s doloženou shodou zdrojového regionu. Návrat katalogové palety také není zárukou návratu totožné vstupní instance.

`AppTheme.light` předá vybranou paletu do `_build(GbColors.light, ...)`. Sestavení světlého i tmavého tématu popisuje karta [`AppTheme._build`](../reference/mobile/tema-a-design-tokeny.md#symbol-7c0ca7fa28b86ee0) a oddíly níže; kontrast ani stav konkrétního APK se tím neověřuje. [Přesný kontrakt a čtyři neprovedené příklady](../reference/mobile/tema-a-design-tokeny.md#symbol-7c67c195f2ef8df6) uvádějí podmínky obou větví.

**Stav k 13. 11. 2026:** Oddíly „Tmavé téma a skutečná cesta volby“, „Vlastní role ColorScheme“ a „Komponenty a rozhodování podle selected“ popisují kód po RUN8 B9 (`87e2b6589`, 5. 11. 2026) a RUN8 R6 (`2fd6d2ed2`) na HEAD `d11b6634b` ve shodě s kartami reference. Název stránky zůstává kvůli stabilním odkazům, přestože jeden builder dnes sestavuje tmavé i světlé téma. Ostatní oddíly zůstávají výkladem historického snímku 21 jednotek; jejich úplný nový přezkum se neprovedl.

## Tmavé téma a skutečná cesta volby

`GlucoBiteApp` poslouchá `AppSettingsNotifier`. V normální i blokující force-update větvi předává MaterialApp `theme: AppTheme.light(...)` a `darkTheme: AppTheme.dark(...)`, obě s `notifier.accent.palette`, a `themeMode: notifier.themeMode`. Od RUN8 B9 obě témata staví jediný builder `_build`: `light` ze sady `GbColors.light` a světlé varianty akcentu (`lightAccentFor`), `dark` ze sady `GbColors.dark`. Jas tématu určuje sada barev; světlá větev má vlastní `ColorScheme.light`.

`notifier.themeMode` vychází z volby **Tmavý / Světlý / Podle systému** (`AppearanceMode`). Volbu nabízí dlaždice `AppearanceModeTile` v Nastavení a ukládá ji jen v telefonu přes `AppearanceStore` (klíč `app_vzhled_rezim`). Výchozí hodnota i náhrada při chybě čtení je tmavý režim. Starý klíč `theme_mode` se pro téma nečte: `effectiveThemeMode` je jen `@visibleForTesting` převod, který pro jakoukoli starou hodnotu vrací tmavý režim a uloženou hodnotu nepřepisuje. Komentář nad `AppTheme.light`, podle kterého aplikace světlý režim nezapne, proto neodpovídá skutečné cestě volby (FIND-D3-2420). Pět akcentních předvoleb nabízí samostatná dlaždice **Vzhled**. Obrazovky, které berou barvy přímo z pevných `DT.*`, se světlou sadou nemění; převod obrazovek na `GbColors` podle komentáře v kódu hotový není a vzhled světlého tématu se zde neověřoval.

Výběrový panel nejprve zavře svou route, potom spustí změnu akcentu v notifieru bez čekání na dokončení. Ten při odlišné volbě změní paměť a oznámí posluchačům dříve než dokončí lokální zápis. Toto není práce AppTheme. Trvalé uložení, neúspěch a návrat k měděné popisuje již přijatý [tok vzhledu a notifieru](vzhled-aplikace.md); tento okruh jeho původní plný přezkum neobnovuje.

## Dynamický akcent oproti pevnému tokenu

`AccentPalette` je vložen do `ThemeData.extensions` jako rozšíření tématu. AppTheme z něj výslovně bere role akcentu: primary/onPrimary, barvu některých tlačítek, vybrané navigace, fokus polí, části přepínače, progress/list ikony a vybraný čip. Primární kontejner vzniká voláním `Color.alphaBlend(accent.accentTint, c.surface)` a jeho obsah je `c.text` (v tmavém tématu DT.surface a DT.text). Nejde o nový vlastní výpočet kontrastního poměru.

DT je naopak statický. Plochy, textové role, glu/status barvy a jeho výchozí měděné `accent*` se samotnou změnou uživatelovy palety nepřepisují. Stejně tak `AppTheme.accentOrange` zůstává alias DT.accent. Widget, který barvu bere přímo z této konstanty, ji nezíská automaticky z `AccentPalette`. Nelze tedy slibovat, že volba akcentu přebarví každé místo celé aplikace.

Názvy good/bad nebo zelený token jsou role UI, nikoli diagnóza nebo důkaz funkčních alarmů. Tento rozbor nepřevádí historické komentáře o WCAG, kontrastních poměrech či testových souborech na nové měření. Konkrétní barvy jsou uvedené doslovně v ARGB; skutečný kontrast, render a čitelnost v zařízení se nezkoušely.

## Vlastní role ColorScheme

Toto je všech 21 argumentů, které kód výslovně předává do ColorScheme.dark. Od RUN8 B9 je předává `_build` ze sady `GbColors.dark`, jejíž barvy jsou 1 : 1 tokeny DT; tabulka proto uvádí tokeny. Jedinou odlišnou hodnotou je `onError` (R6). Světlá větev předává do `ColorScheme.light` tytéž role ze sady `GbColors.light`, jen `surfaceContainerLowest` a `surfaceContainerLow` mají prohozené plochy (surface a bg). Ostatní role mohou používat výchozí chování frameworku; zde se nepředstírá úplný soupis interních defaultů Flutter.

| Role | Hodnota |
|---|---|
| `primary` | `accent.accent` |
| `onPrimary` | `accent.onAccent` |
| `primaryContainer` | `Color.alphaBlend(accent.accentTint, DT.surface)` |
| `onPrimaryContainer` | `DT.text` |
| `secondary` | `DT.gluIn` |
| `onSecondary` | `Color(0xFF0E2316)` |
| `surface` | `DT.surface` |
| `onSurface` | `DT.text` |
| `onSurfaceVariant` | `DT.text2` |
| `surfaceContainerLowest` | `DT.bg` |
| `surfaceContainerLow` | `DT.surface` |
| `surfaceContainer` | `DT.surface2` |
| `surfaceContainerHigh` | `DT.surface2` |
| `surfaceContainerHighest` | `DT.surface3` |
| `error` | `DT.bad` |
| `onError` | `c.onBad`, tmavě `Color(0xFF2A0B08)` (do R6 `Colors.white`) |
| `outline` | `DT.border2` |
| `outlineVariant` | `DT.border` |
| `tertiary` | `DT.info` |
| `tertiaryContainer` | `DT.infoBg` |
| `onTertiaryContainer` | `DT.infoText` |

## Komponenty a rozhodování podle selected

Úplná [mapa 19 komponent](../reference/mobile/tema-a-design-tokeny.md#komponentni-role) ukazuje AppBar, karty, navigace, drawer, inputy, tlačítka, segmenty, switch, bottomSheet, snackbar, progress, list, divider, popup a čip. Karty například používají pevný povrch a rámeček, zatímco akcent má vlastní konkrétní role. Skutečný AppBar titleTextStyle má velikost 21 a váhu 800; starší komentář zmiňující 23 není hodnota, kterou kód předává.

Šest callbacků `AppTheme._build.@resolveWith:1–6` (nástupci vyřazených `AppTheme.dark.@resolveWith:1–6`) řeší pouze `WidgetState.selected`. Barvy berou ze sady `c` (`GbColors.dark` nebo `GbColors.light`) a z akcentu; v tmavém tématu jsou hodnoty `c.*` shodné s tokeny DT. Každá karta uvádí vlastní cílový typový kontrakt podle čtené lokální primární deklarace Flutter. Pět property resolverů má cíl `Color? Function(Set<WidgetState>)`; jejich vlastní tělo však vrací konkrétní nenull Color. Šestý `WidgetStateColor.resolveWith` očekává `Color Function(Set<WidgetState>)`. Nejde o tvrzení o přesném analyzérem odvozeném typu closure.

| Resolver | Selected | Bez selected |
|---|---|---|
| Segment background | c.surface3 | Colors.transparent |
| Segment foreground | c.text | c.text2 |
| Switch track | accent.accent | c.surface3 |
| Switch thumb | Colors.white | c.knobOff: tmavě Color(0xFFCFC3B4), světle Color(0xFF7A6C5D) |
| Switch outline | accent.accent | c.border2 |
| Chip label | accent.onAccent | c.text2 |

Přítomnost disabled, hover, focus nebo pressed zde nevytvoří jinou vlastní větev. Například set selected+disabled v prvním resolveru vrací selected pozadí; není to ale úplné ověření chování zakázaného widgetu, frameworku nebo dotyku. Barvový resolver sám skutečnou volbu nezapíná, neukládá a nepotvrzuje její platnost.

Čip má samostatně zapnuté showCheckmark a onAccent barvu zaškrtnutí. Výběr je tak v deklaraci nesen i znakem, avšak tento fakt není nový průchod čtečkou nebo test všech přístupnostních podmínek.

## Fonty a typografické továrny

`DT.fontFamily` je HankenGrotesk. Pubspec deklaruje tuto family a pět assetů s váhami 400/500/600/700/800: Regular, Medium, SemiBold, Bold a ExtraBold. Cesty jsou v současném stromu přítomné, ale metadata existence nejsou parser fontu, provedený build nebo důkaz stejného obsahu vydaného APK. Práva/licence ani skutečné glyphy nebyly tímto blokem znovu posouzeny.

`DT.font` pouze tvoří TextStyle. Má velikost 14, váhu 400 a barvu DT.text jako defaulty; přímo předá případné letterSpacing/height. Volba tnum=true připojí `FontFeature.tabularFigures()`, false nastaví fontFeatures=null. Jde o požadavek na fontovou feature; z něj samotného nelze slíbit naměřenou šířku číslic na telefonu. Helper hodnotu čísla ani jazyk nepřijímá, a proto není formátovačem glykémie nebo jednotek.

| Helper | Výchozí velikost/váha/barva | Další nastavení |
|---|---|---|
| `font` | 14 / w400 / DT.text | nullable spacing/height, tnum=false |
| `display` | 58 / w800 / DT.text | spacing−2, height 0.92, tnum=true |
| `title` | 20 / w800 / DT.text | spacing−0.3; size/color/weight lze předat |
| `body` | 14 / w400 / DT.text | volitelná height; nemá vlastní spacing parametr |
| `label` | 12 / w600 / DT.text2 | volitelná spacing |
| `numStyle` | 15 / w700 / DT.text | nullable spacing/height, tnum=true |

Konkrétní omezené callery dokládají odlišné role: BigGlucoseReadout používá display s vypočtenou či předanou barvou, StatTile a pravá hodnota seznamu používají numStyle a SyaiZapnutiKarta volá title/body/label s vlastními parametry. Tyto UI algoritmy se znovu nepřebírají jako celek. Veškeré velikosti v této tabulce jsou požadavky stylu, nikoli nové pixelové měření nebo zásah do uživatelova systémového zvětšení textu.

## Zóny glykémie: čistý prezentační pomocník

`GluZone` obsahuje pouze low/inRange/high. Je to jiný enum než GlucoseZone z `mock_cgm_service.dart`, který má také critical varianty. `glucoseZone` bere canonical mmol/L a dvě double meze. Nejprve testuje `mmol < low`, potom `mmol > high`, jinak vrací inRange. Při konečné hodnotě a správně seřazených konečných mezích jsou obě rovnosti uvnitř. `glucoseColor` pouze mapuje tři výsledky na pevné DT.gluLow/DT.gluHigh/DT.gluIn.

Pomocník nemá finite/ordering validaci. Pokud je hodnota NaN nebo obě meze NaN, mohou obě relace vyjít false a zůstane inRange. Samotná jedna NaN mez ale nevylučuje druhý test: při value=11, low=NaN, high=10 druhá podmínka vybere high. Obrácené meze se zpracují podle pořadí if, ne jako validovaný osobní cíl. To jsou syntetické hranice smlouvy bez tvrzení o konkrétním incidentu nebo klinické bezpečnosti výstupu.

Helper nezná timestamp, uživatelský akcent ani barevný override. Ten spolu se symbolem▲ řeší až BigGlucoseReadout, jak přesně popisuje [CALC-UI-GLUCOSE-PRESENTATION](prehled-ui-legenda-tir-hodnota-stitek.md#calc-ui-glucose-presentation). Tato kapitola doplňuje jednotlivé významy skutečných helperů, nevytváří další duplicitní CALC nebo nové léčebné pravidlo.

## Stav ověření

Všech 21 karet má vlastní konkrétní příklad **NOT_EXECUTED**. Jde o úplné doslovné čtení dvou vlastních zdrojů a omezené callery, deklarace fontů a frameworkové typové kontrakty. Nebyl proveden widget, render, kontrastní výpočet, Flutter test, build, APK inspekce, zařízení, síť, databáze nebo algoritmus dávky. Existující provozní, klinické a přístupnostní podmínky se tímto lokálním zdrojovým rozsahem neuzavírají.
