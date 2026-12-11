# Mobilní hledání potravin: data, pořadí a souběh

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/hledani-potravin.md) · [Reference všech 39 symbolů](../reference/mobile/hledani-potravin.md)

Vlastník: mobil / potraviny. Platnost: aktuální zdroj v [matici vydání](../zmeny/vydani.md). Ověření: 75 kontrol vybraných původních těl v Dartu s výslovnými paměťovými nosiči; konstrukce widgetů čtena staticky. Nejde o průchod skutečným telefonem ani o důkaz nasazení.

## Úloha a závislosti

FoodSearchPage řeší výběr veřejné potraviny podle názvu. Nespravuje osobní recepty ani vlastní zápis události. Otevírá ji rychlé přidání a prázdný či odfiltrovaný seznam osobního katalogu. Katalog používá obálku otevření přes celou obrazovku. Nenulový NutritionCardResult se vrací volající stránce, která rozpozná zaznamenané jídlo a případně nabídne další postup.

Stav obrazovky přes GetIt získává FoodCacheDao, FoodApiClient a ConnectivityService. DAO obsluhuje tabulku veřejných kopií v telefonu; nejde o osobní katalog jídel. Klient volá [veřejné API potravin](../api/potraviny-hledani.md). Převody cache a ověření kódu sdílí se [skenerem](skener-potravin.md). Teprve [NutritionCard](karta-potraviny.md) vlastní volbu porce a navazující akce.

## Pořadí hledání

1. Změna textu zruší dřívější čekající Timer. Při délce pod dva znaky vymaže pouze výsledky a zdroje. Jinak vytvoří odklad 500 ms. Délka se posuzuje před trimem.
2. Zahájené hledání nastaví loading a smaže chybové texty. Dosavadní výsledky zůstanou.
3. DAO vyhledá nejvýše deset místních položek. Každá se převede na PolozkaHledani s cachedAt.
4. Až po místním čtení se odečte isOnline. Online klient žádá nejvýše dvacet serverových výsledků; jeho přijímací timeout je 15 sekund. Server může mít vlastní výjimku z počtu výsledků při doplnění USDA.
5. DioException se převede na síťovou informaci a použije se místní seznam. Jiná chyba spadne do vnějšího catch. Místní a serverový seznam se sloučí.
6. Všechny způsobilé serverové položky se postupně uloží do cache. Teprve po dokončení těchto zápisů a kontrole mounted se zveřejní nový seznam.
7. Finally při mounted vypne loading konkrétního hledání.

Při připojení se server dotazuje i tehdy, když místní cache už obsahuje shody. Místní seznam se ale nezveřejní jako samostatný mezikrok před síťovou odpovědí. Selhání lokálního čtení zabrání síťové části úplně.

## Identita a sloučení

PolozkaHledani obsahuje PublicFood a nullable ulozenoDne. Datum označuje uložení v telefonu. Neodvozuje se ze serverového času a nepřenáší se na serverový náhradní údaj.

| Situace | Výsledek sloučení |
|---|---|
| Neprázdný kód po trimu | Klíčem je přesný kód. Název ani zdroj identitu dále nerozlišují. |
| Kód chybí nebo je prázdný | Klíč tvoří přesný zdroj a ořezaný název malými písmeny; diakritika zůstává. |
| Místní položka má serverovou shodu | Server ji nahradí na místní pozici; ulozenoDne je null. |
| Místní položka nemá shodu | Zachová se původní objekt i datum. |
| Více stejných místních klíčů | Zůstane první. |
| Více stejných serverových klíčů | Zůstane první serverová hodnota. |
| Nový serverový klíč | Přidá se za místní část, v pořadí odpovědi. |

Zdrojové seznamy se nemění. Merge nepoužívá server.total, nové relevance skóre ani globální přerovnání podle confidence. Pole sourcesUsed obsahuje případné cache a všechny serverové sources bez deduplikace. Je to souhrn použitých cest, ne přímé mapování jeden zdroj na každý konečný řádek.

## Kdy se ukládá do telefonu

Výsledek textového hledání lze hned uložit pouze tehdy, když needsRefresh je false a kód po trimu chybí nebo je prázdný. Výrobek s kódem se touto cestou neukládá, ani při needsRefresh=false. Čeká na samostatný lookup podle kódu při klepnutí nebo skenu.

Sériové zápisy proběhnou před zveřejněním výsledků. Když druhý zápis selže, první již mohl uspět; stránka nemá vlastní transakci ani kompenzaci. Vnější catch uloží chybu a ponechá starý seznam. To se liší od čerstvého lookupu podle kódu: jeho sdílený helper zachytí selhání zápisu a může přesto vrátit čerstvou potravinu.

Konverze do cache nepřenáší všechna serverová pole. Mimo jiné ztrácí cukry, sourceId, needsRefresh a příznaky definice sacharidů; vlákninu už zachovává. Podrobnosti a náhradní text pro USDA jsou v [referenci skeneru](../reference/mobile/skener-potravin.md). Zdejší kontroly používaly DAO jako nosič; skutečný způsob ukládání a případné duplicity určuje samostatná implementace FoodCacheDao.

## Klepnutí na výsledek

Pro neprázdný trimovaný kód se zapne loading a zavolá najdiPotravinuPodleKodu. Online má přednost server; offline se používá lookup telefonu. Nalezený údaj nahradí původní potravinu a přenese datum i příznak serverNenasel.

| Výsledek pomocné funkce | Akce obrazovky |
|---|---|
| Použitelná potravina | Otevře její kartu, případně s datem místní kopie a upozorněním, že ji server nenašel. |
| Bez potraviny, offline=false | Zobrazí odmítnutí ověření a kartu neotevře. |
| Bez potraviny, offline=true, původní needsRefresh=true | Zobrazí odmítnutí při nedostupném spojení. |
| Bez potraviny, offline=true, původní needsRefresh=false | Ponechá původní položku hledání; její datum může být null. |
| Potravina bez kódu | Celý blok ověření i jeho test needsRefresh přeskočí. |

V aktuálním klientovi oba rozpoznané kódy HTTP 503, off_rate_limited a off_unavailable, vedou na náhradní offline větev. Textové hledání nepoužívá příznak pretizeno k samostatné hlášce. Konkrétní kód či status bez požadovaného tvaru těla může mít jiný výsledek; viz [klientský kontrakt](potraviny-mobilni-kontrakt.md).

Catch obklopuje ověření podle kódu. NutritionCard.show je až za ním: jeho výjimka se touto větví nepřevádí na snackBar. Finally vypíná loading ještě před zobrazením karty. Nenulový výsledek karty se při mounted vrací přes Navigator.pop. Skutečný zápis jídla ani nabídka dávky nejsou v této stránce implementovány.

## Životní cyklus a souběh

Nedávné položky se jednou načtou v initState s limitem deset. Chyba se potichu pohltí. Po výsledcích hledání se recent automaticky neobnovuje. Dispose ruší čekající Timer a controller; už zahájené čtení, HTTP nebo zápis nezastaví.

Kontroly mounted brání závěrečnému zápisu stavu nebo otevření karty po odchodu, ale cache se může změnit dříve, než se na mounted dojde. V ověřovacím nosiči bylo doloženo dokončení cache zápisu po dispose bez následného otevření karty.

Každý dotaz pracuje nezávisle; není zde generační číslo požadavku ani kontrola shody s controllerem. Pokud novější dotaz skončí první, starší jej může později přepsat. Každé finally navíc nastavuje loading=false bez znalosti dalších čekajících dotazů. Křížek používá controller.clear a vyprázdnění výsledků, ale neruší debounce ani nevolá _onSearchChanged.

Opakované klepnutí nemá zákaz podle loading. Dvě současná volání mohou vést ke dvěma požadavkům i dvěma voláním NutritionCard.show. Nosič potvrdil tato volání; skutečné pořadí vykreslených dialogů nebo interakce s navigací na telefonu nebyly ověřeny.

## Zobrazení a význam barev

Build nezávisle ukazuje indikátor, chybu a síťovou informaci. Text kratší než dva znaky s existujícím recent upřednostní Nedávné před výsledky. Jinak prázdný stav bez loading a s delším dotazem ukáže nenalezeno; krátký dotaz zobrazí úvodní nápovědu.

Řádek používá displayName, ikonu zdroje a carbsPer100g zaokrouhlené na jedno desetinné místo. Neprovádí převod na porci. A/B/C se barví zeleně/modře/šedě; všechny jiné hodnoty oranžově. Podtitul je značka, nebo u tabulkové průměrné potraviny popis zdroje. Prázdný řetězec značky není null a náhradní popis zablokuje. Datum místní kopie se zobrazí až na kartě.

## Důkaz a meze

75 kontrol pokrývá identitu, duplicity, pořadí, data, způsobilost cache, časovač, chyby čtení/zápisu/sítě, opačné dokončení požadavků, dispose, ověření kódu, oba známé stavy 503 a návrat výsledku karty. Původní vybraná těla pocházejí z otiskem doloženého souboru; Timer byl v nosiči nahrazen řízeným časovačem a závislosti explicitní pamětí.

Nebyl spuštěn Flutter render, skutečný Drift, HTTP ani skutečný účet. Výsledky neprokazují klinickou vhodnost výživových údajů nebo vytvoření dávky. Evidence nálezů odděleně zachycuje souběh, selhání zápisu, bezkódovou položku needsRefresh a nesoulad úvodního textu s více zdroji. [Reference](../reference/mobile/hledani-potravin.md) přiřazuje každému symbolu účel a stav kontroly.

[Datový slovník a ověření skutečného DAO](cache-potravin.md) doplňují zdejší paměťový nosič o 55 kontrol na Drift/SQLite. Sloučení výsledků neodstraňuje duplicitní řádky z databáze.

## Nedostupný vnější zdroj a částečné výsledky

Současný model přebírá source_unavailable a textový reason. Pouze skutečné JSON true znamená nedostupnost; chybějící pole, null, řetězec true či číslo 1 dávají false. Důvod je nezávislý: String se převezme bez trimu a jiné typy dávají null. Verze a skutečné nasazení určuje [evidence vydání](../zmeny/vydani.md).

Důvod off_rate_limited znamená vlastní omezení hledání a vybírá větu „Příliš mnoho hledání najednou — zkuste to za minutu.“ Všechny ostatní důvody včetně chybějícího nebo neznámého používají „Databáze potravin je teď nedostupná — zkuste to za chvíli“. Helper používá přesnou shodu, takže okolní mezery nebo jiná velikost písmen nejsou známým kódem.

Není to HTTP chyba. Prázdný výsledek s příznakem ukáže příslušné vysvětlení místo nenalezení; neprázdný zachová položky a přidá oranžovou informaci. Výpadek internetu telefonu či spojení s backendem má dál samostatné _siteInfo. Samotný reason bez příznaku tuto větev zobrazení nezapne.

Zahájení dalšího skutečného hledání smaže příznak i důvod. Nová metadata se zveřejní až po zápisech cache; jejich chyba může zabránit zveřejnění seznamu i metadat. Krátký dotaz v _onSearchChanged maže jen výsledky a zdroje, předchozí důvod a příznak ponechá. Chybí také generace požadavku: pozdní starší odpověď může přepsat nové výsledky i jejich důvod. Nový kód vysvětlení tyto starší vlastnosti nemění.

Předchozích 75 širších a 25 následných kontrol zůstává samostatnou evidencí. Aktuální sada má další dvě porovnání celých mobilních AST a 19 vykonaných cílených případů modelu, skutečného klienta, původní stavové metody a českých lokalizačních těl s RAM okolím. Konstrukce obou UI větví byla porovnána staticky; nový Flutter render neproběhl. [Doklad a meze](../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac).
