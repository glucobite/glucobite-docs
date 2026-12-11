# Prázdný stav: zobrazení, layout a předané akce

[Technická příručka](README.md) · [Pět úplných kontraktů](../reference/mobile/prazdny-stav-a-akce.md) · [Zásoby](zasoby-stranka.md) · [Deník](denik-zaznamy.md)

## Co komponenta znamená

Prázdná část obrazovky potřebuje vysvětlení a někdy další krok. `Day1EmptyState` pro ně poskytuje jednotný obal. Dostane text, ikonu a případné akce, sestaví odpovídající widgety a nic dalšího s daty neprovádí. Nenajde první den používání, nevykoná dotaz do databáze, nespočítá počet měření a neposoudí dostupnost celého účtu. Zobrazení může být důsledkem filtru nad neprázdnými daty.

Zdrojové komentáře vysvětlují historický důvod změny prázdných stavů. Jejich datované auditní počty a tvrzení o používání nejsou v této dokumentaci vydávána za nové měření UX. Vlastní chování dokládá současná implementace a omezené skutečné caller výřezy.

## Šest skutečných míst použití

| Obrazovka a zdroj | Doložená podmínka v okolí konstrukce | Dodaný obsah a akce |
|---|---|---|
| Hledání potravin, `food_search_page.dart:401–407` | Hint větev pro `_results.isEmpty && !_loading`, za předchozími větvemi stránky | Lokalizovaný hledací nadpis a vysvětlení; žádné vlastní tlačítko |
| Zásoby, `supplies_page.dart:247–256` | Prázdný místní seznam `_supplies`, po předchozím zpracování chyby | Text zásob a primární callback `_openForm` |
| Katalog jídel, `meals_catalog_page.dart:488–509` | Prázdný výsledný `meals`; rozlišení hledání/kategorie mění ikonu a text | Primární dialog vlastního jídla, sekundární hledání potravin |
| Pera, `insulin_pens_page.dart:380–390` | `state.penConfigs.isEmpty` | Text nastavení per a primární otevření přidávacího průvodce |
| Historie, `record_history_page.dart:668–684` | Loading má vlastní větev, potom `filtered.isEmpty` | Hledání mění ikonu/nadpis a používá `body=null`; žádné vlastní tlačítko |
| Rychlé přidání, `quick_add_page.dart:297–322` | `state.filteredMeals.isEmpty`; `_isFiltering` volí texty/ikonu | Primární předání do hledacího calleru, sekundární navigace na katalog jídel |

Tabulka není novým úplným přezkumem šesti obrazovek. Jejich síťové načítání, přesné filtrování, formuláře, účtové podmínky a výsledky akcí mají vlastní odpovědnosti. Komponenta si lokalizované řetězce nevyhledává sama: `title`, `body` a popisky jsou obyčejné vstupní řetězce.

## Kdy je tlačítko vidět

Primární tlačítko se vytvoří jen při současně nenulových `primaryLabel` a `onPrimary`. Sekundární zcela nezávisle testuje svůj label a callback. Chybí-li jeden člen páru, celé příslušné tlačítko i jeho přidaná mezera se vynechají. Nejde o tlačítko zobrazené v disabled stavu.

| Konfigurace | Výsledek vlastní komponenty |
|---|---|
| Oba páry null | Jen ikona, title a případný body |
| Jen callback bez label | Odpovídající tlačítko nevznikne |
| Jen label bez callbacku | Odpovídající tlačítko nevznikne |
| Prázdný nenulový label a callback | Tlačítko vznikne i s prázdným textem |
| Jen úplný sekundární pár | Sekundární tlačítko vznikne bez primárního, s vlastní mezerou 8 |

Ikony tlačítek se nedoplňují v constructoru. Teprve při zobrazení se pro null `primaryIcon` použije `Icons.add`, pro null `secondaryIcon` `Icons.search`. Oba button symboly mají velikost 18. Tlačítka mají stabilní klíče `day1_empty_primary` a `day1_empty_secondary`.

Widget callback pouze předá do standardního `FilledButton.icon` nebo `OutlinedButton.icon`. Neobsahuje navigační trasu, vlastní formulář, await, progress indikátor, zámek opakovaných tapů, try/catch nebo rollback. Pokud volající spustí delší práci, její stav a neúspěch musí zpracovat on. Název předaného helperu ani přítomnost tlačítka nejsou dokladem dokončené akce nebo výpočtu dávky.

## Kdy vzniká scroll obal

Build získá současný Theme a tlumenou roli `onSurface.withValues(alpha:0.6)`. LayoutBuilder dostane kontextově typovaný callback se vstupy `BuildContext` a `BoxConstraints`. Vlastní callback nepoužívá svůj context pro nové hledání tématu; využívá zachycené hodnoty z build.

Obsah má Padding 32 vodorovně a 24 svisle. Přesná podmínka je `constraints.maxHeight == double.infinity`. V takové větvi se vrátí `Center(child:content)` bez SingleChildScrollView. Jinak vznikne `Center` se `SingleChildScrollView` kolem stejného obsahu. Zdroj vysvětluje tuto větev použitím také v seznamech s neomezenou výškou; nejde o zde provedenou zkoušku všech constraints nebo fyzického přetečení.

Vnitřní Column má `mainAxisSize.min`. Hlavní ikona má velikost 56 a volá `muted.withValues(alpha:0.5)`; tato deklarace není měřením kontrastu. Mezera k title je 16, k nenulovému body 8, před primární akcí 20 a před sekundární 8. Title je centrovaný a používá nullable `titleMedium?.copyWith(fontWeight:w600)`, body nullable `bodyMedium?.copyWith(color:muted)`. Není zde vlastní maxLines, ellipsis nebo zkracování. Výsledek dlouhého textu a přístupnost musí posoudit skutečné UI prostředí.

## Null, chyba a stav ověření

Null body vynechá vysvětlení i jeho mezeru. Prázdné nenulové body projde větví a není samo podmínkou skrytí. Stejné rozlišení platí pro label a callback páry. Title a icon jsou povinné; komponenta nevymýšlí náhradní text pro nesprávně popsaný stav dat.

Vlastní widget nemá chybový návrat nebo obsluhu selhání dodané akce. Neznamená to obecnou záruku, že libovolná konfigurace či celý framework nikdy nevyhodí chybu. Layout, font, čtečka obrazovky, klávesové ovládání, tap oblast ani telefon nebyly zkoušeny. Pět konkrétních individuálních scénářů je **NOT_EXECUTED**.

Podmínky přítomnosti polí a layout obalu jsou plně popsané u [vlastních karet](../reference/mobile/prazdny-stav-a-akce.md). Pro samotné rozměry, barvy nebo běžnou rendering větev nevzniká další CALC. Žádný nový datový, časový nebo klinický validátor tato komponenta neimplementuje.
