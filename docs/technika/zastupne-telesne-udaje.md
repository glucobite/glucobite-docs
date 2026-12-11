# Tělesné údaje: registrovaný placeholder a hranice funkce

[Technická příručka](README.md) · [Čtyři úplné kontrakty](../reference/mobile/zastupne-telesne-udaje.md) · [Centrální směrování](smerovani-aplikace.md)

## Co je dnes ve vlastním těle

Tato stránka poskytuje pouze informativní zástupný obsah. Má AppBar s dodaným title a stejné tělo pro stres, kroky i spánek. Nezískává zdravotní metriku, nepřipojuje službu, nečte data a nevytváří graf. Nemá chybový nebo loading stav skutečného měření, protože žádný takový tok ve vlastním zdroji není.

Tento závěr se týká přesně `BodyStatsPlaceholderPage`. Neznamená, že Garmin, Health Connect nebo jiné zdravotní části nefungují jinde v GlucoBite. Stejně tak pevný seznam názvů v této ploše není ověření všech jiných integrací. Jednotlivé zdroje dat, Health hub a jejich obrazovky mají samostatné podklady.

## Tři skutečné konstrukční cesty

| Registrovaná cesta | Jméno GoRoute | Předaný title | Cíl |
|---|---|---|---|
| `/body-stats/stress` | `body-stats-stress` | `Stres` | Stejný `BodyStatsPlaceholderPage` |
| `/body-stats/steps` | `body-stats-steps` | `Kroky` | Stejný `BodyStatsPlaceholderPage` |
| `/body-stats/sleep` | `body-stats-sleep` | `Spánek` | Stejný `BodyStatsPlaceholderPage` |

Router do těchto builderů neposílá naměřenou hodnotu, timestamp, výsledek služby nebo extra metriky. Registrace je doložená, ale není sama zkouškou spuštěné navigace nebo příslibem hotové funkce. Obecné auth/wizard a force-update brány patří [samostatně popsanému směrování](smerovani-aplikace.md). Tento malý přezkum je celé znovu neověřuje.

Při doslovném hledání tří cest a jmen v presentation nebyl nalezen současný přímý UI odkaz. To není důkaz proti dynamicky složené, externí nebo jiné navigaci; nevymýšlí se proto nové tlačítko Menu ani obecné tvrzení, že se stránka nikdy nedá otevřít. Doložené jsou tři router konstrukce.

## Titulek, jazyk a formulace „příští verze“

Constructor má povinné `String title`, které se přímo vloží do AppBar. Tři routery používají pevné české texty, takže title se v této cestě nepřekládá podle locale. Vlastní body používá `AppLocalizations.of(context)!` pro klíče `comingSoon`, `comingSoonDesc` a `plannedIntegrations`.

| Locale ve zdrojových ARB | comingSoon | comingSoonDesc | plannedIntegrations |
|---|---|---|---|
| Česky | slovo oznamující, že se funkce připravuje | Tato funkce bude dostupná v příští verzi GlucoBite. | Plánujeme napojení na: |
| Anglicky | Coming soon | This feature will be available in the next version of GlucoBite. | Planned integrations: |
| Slovensky | Pripravujeme | Táto funkcia bude dostupná v ďalšej verzii GlucoBite. | Plánujeme napojenie na: |

Tabulka dokládá deklarované textové zdroje. Jejich zobrazení na telefonu nebylo zkoušeno. V tagu `sestava-1.0.0` jsou tři cesty i tyto texty beze změny a z obrazovek aplikace na stránku nevede přímý odkaz; samotné slovo `comingSoon` aplikace používá ještě jako popisek zašedlého řádku dalších zařízení v Health hubu. Formulace o příští verzi je obsah placeholderu; neposkytuje datum, release potvrzenku ani důkaz, že je funkce připravená. Dokumentace proto nepřebírá tuto větu jako garantovaný termín vydání.

Pevné názvy `Garmin`, `Apple Health`, `Google Fit / Health Connect` a `Strava` nejsou lokalizované getterem a nezávisí na přihlášených účtech. Jsou vždy stejným textovým seznamem. Nejde o detekci dostupných zařízení, výběr konektoru, stav synchronizace nebo klikací nabídku.

## Skladba a interakce

Build získá Theme a lokalizace a vytvoří Scaffold. Obsah je centrovaný, má Padding 32 a Column s `mainAxisSize.min`. Construction ikona má velikost 64 a barvu `onSurface.withValues(alpha:0.3)`. Nadpis používá `headlineSmall`, popis nullable `bodyMedium?.copyWith` s alpha 0.6 a nadpis seznamu `titleSmall`. Jde o deklarovaný styl, nikoli změřený kontrast nebo význam zdravotního stavu.

Map callback pro každý String vytvoří Padding se svislým odsazením 2 a Row s minimální velikostí. Řádek obsahuje odrážku a jméno v `bodyMedium`. Tělo vrací Padding, který je Widget; popisné rozhraní callbacku nepředstírá výstup analyzátoru generic inference. Není zde podmínka podle poskytovatele, callback tlačítka nebo integrace.

Stránka nemá vlastní navigační příkaz ani vlastní onPressed/onTap. Standardní chování AppBar, včetně případného návratu podle navigačního zásobníku, řeší hostující framework/router; nemá se zaměnit za zde implementované měření nebo akci. Není zde scroll, maxLines či ellipsis. Vhodnost pro dlouhé texty, malou výšku a konkrétní asistenční ovládání nebyla fyzicky prověřena.

## Chyby a ověření

Bez platných zděděných lokalizací může non-null assertion selhat; stránka nemá vlastní fallback nebo catch. Prázdný title nevyvolá vlastní náhradní popis metriky. To jsou kontrakty komponenty, nikoli nové pozorované incidenty.

Čtyři konkrétní individuální příklady jsou **NOT_EXECUTED**. Nepoužila se skutečná měření, účty, zařízení, API, DB nebo síť. Žádný widget render, navigační test, locale build, měření kontrastu či aplikace se nespustily.

Existující [směrovací kapitola](smerovani-aplikace.md) již výslovně odlišuje placeholder od hotového grafu a zpracování dat. Není důvod přepisovat její doménový stav nebo znovu obnovovat celý router review. Rozměry, barvy a mapování pevných textů nevytvářejí nový CALC.
