# Výživa v mobilu: hodnoty, snímek a denní součet

**Výpočtová identita:** `CALC-MOBILE-NUTRITION-SNAPSHOT-DAY` — Pět živin skutečné porce a známé součty dne.

[Technika](README.md) · [Matematický výklad](../medicina/vyziva-snimky.md) · [Reference 45 symbolů](../reference/mobile/vyziva-jadro.md) · [Statistiky](../uzivatel/statistiky.md)

Mobil uchovává pět výživových hodnot: sacharidy, energii, bílkoviny, tuky a vlákninu. Hmotnostní údaje jsou v gramech, energie v kcal. Katalog popisuje výchozí porci, událost jídla uchovává snímek pro skutečně zadané množství a souhrn dne sčítá jednotlivé události. Tyto tři úrovně nelze zaměnit.

Soubor nutrition_values.dart obsahuje celou popsanou logiku. Společně s klientem veřejných potravin prošel 93 izolovanými kontrolami původního Dart kódu. Šest dalších kontrol původního serverového modulu ověřilo konkrétní rozdíly obou implementací. Databáze a HTTP byly výslovné paměťové náhrady; nevznikl skutečný jídelní záznam.

## Známé, neznámé a neplatné hodnoty

NutritionValues nese pět nullable čísel. Null znamená „nevíme“, nula je známá nula. Továrny z katalogu, jídelního záznamu a serverového snímku používají platneCislo: přijme pouze číselný typ, konečný a nezáporný. Text „10“, bool, NaN, nekonečno a záporné číslo změní na null. Žádný z těchto neplatných vstupů nenahradí nulou.

Samotný konstruktor toto čištění neprovádí. JePrazdne ověřuje jen pět null; jeUplne jen jejich nepřítomnost. Přímo vytvořený objekt s NaN může proto být označen za úplný. Běžné továrny jej takto nevytvoří. Rovnost porovnává všech pět čísel přímo, bez tolerance; hashCode používá stejná pole.

Vse vrací pořadí sacharidy, kcal, bílkoviny, tuky, vláknina. Souhrnný VyzivaDne má jiné pořadí: kcal jsou první. Kód zobrazující obě struktury musí tento rozdíl respektovat.

DoPayloadu vždy pošle všech pět nutrition_* klíčů, i pokud jsou všechny null. ServerPosilaSnimek naopak pouze zkoumá přítomnost alespoň jednoho klíče. Díky tomu volající rozpozná starý server bez snímku od výslovně neznámých hodnot. Přítomnost klíče sama nepotvrzuje správný typ, úplnost ani platnost.

## Snímek katalogové předlohy

SnimekZKatalogu vyžaduje existující předlohu, výchozí a snědené množství větší než nula a shodnou jednotku po trimu a převodu na malá písmena. NaN odmítne. Při nesplnění podmínky vrací všech pět neznámých hodnot.

Poměr je snědené množství / výchozí množství. Každá platná známá katalogová živina se tímto poměrem násobí a zaokrouhlí na tři desetinná místa. Například 150 g z předlohy 100 g s 40 g sacharidů poskytne 60 g sacharidů. Neznámý tuk zůstane neznámý.

Helper nepřevádí kg na g, kusy na gramy ani porce přes portionGrams. I dva prázdné řetězce jednotky projdou jako stejné. Význam jednotky musí zajistit volající.

Mobilní kontrola porce výslovně neodmítá nekonečno. Při nekonečném základu může vytvořit známou nulu; při nekonečné snědené porci může výsledek zůstat nekonečný. Přímé nasobek navíc nekontroluje faktor a může vytvořit záporné či neplatné hodnoty. Jsou to meze helperu, nikoli důkaz, že běžný formulář takový text přijme: [parser vstupů](cisla-a-vyzivovy-formular.md) má vlastní ochrany.

MealEventRepositoryImpl tento snímek pořizuje při zápisu z aktuálně načtené katalogové položky uvnitř své transakce. Pozdější úprava katalogu tím automaticky nepřepisuje historii. [Rychlé přidání](rychle-pridani.md) však zachytí vstup pro nabídku dávky dříve než repository: nejde o jediný společný okamžik načtení všech dat.

## Místní součet dne

VyzivaDneZeZaznamu vyřadí smazané řádky a pro každou živinu samostatně vybere platná známá čísla. Známou část sečte a zaokrouhlí na jedno desetinné místo. Pokud není známý žádný příspěvek, výsledek je null. Počty znamych a neznamych vždy popisují vybraný seznam.

Úplná jídla mají všech pět platných živin. Celková úplnost znamená uplnychJidel == pocetJidel. Prázdný seznam tak má úplnost true, ale všechny součty null. Neznamená to prokázaný nulový příjem.

**Tento helper sám nevybírá den ani účet.** Datum připojí jako štítek a ze vstupu filtruje pouze isDeleted. Za časový výběr a izolaci účtu odpovídá volající a okolní úložiště. Výchozí DAO denní karty filtruje čas, nikoli userId; izolace spoléhá na úklid databáze při změně účtu. Nejde o bezpečný filtr libovolného souboru jídel více účtů.

Konečné hodnoty nemají v tomto helperu horní mez. Součet extrémně velkých čísel může přetéct do nekonečna; hotový součet se znovu neověřuje. Serverová schémata mají jiné validační hranice popsané v matematické příručce.

## Souhrn přijatý ze serveru

VyzivaDne.zeServeru vyžaduje mapu, mapu nutrients a číselný meal_count. Chybějící struktura vyvolá FormatException; některé špatné typy vyvolají TypeError. Chybějící fully_known_count se změní na nulu. Počty číselného typu se převádějí na celé číslo, tedy i desetinná část se zahodí; záporné počty se samostatně neodmítají.

Chybějící nebo nemapová položka jednotlivé živiny vytvoří součet null a počty 0/0. Parser nezkoumá soulad počtů mezi živinami a celkem. Například úplná jídla 1 z 1 mohou vést k celkové úplnosti, přestože všechny mapy živin chybějí. Neúplná odpověď tedy nemusí vždy vyvolat přechod na místní součet.

Datum se bere z argumentu volajícího. Pole date, timezone a is_complete v odpovědi tento model nepřebírá. Uplne se odvodí z počtu úplných jídel, zatímco SoucetZiviny.uplne z vlastního unknown_count == 0. Při nekonzistentní odpovědi se mohou rozcházet.

## Kalendář a zobrazení

HraniceDne vytvoří místní půlnoc z roku, měsíce a dne argumentu a další místní půlnoc přes den + 1. Nepřičítá pevných 24 hodin. Původní Dart byl ověřen v místní zóně stroje s 23hodinovým jarním a 25hodinovým podzimním dnem.

Před konstrukcí se nevolá toLocal. Předá-li volající UTC čas blízko půlnoci, použijí se jeho kalendářní složky, které se mohou lišit od místního dne. DatumProServer stejně sestaví YYYY-MM-DD přímo ze složek argumentu.

CisloVyzivy používá pro hodnoty od 10 výše celé číslo, pro menší jednu desetinu, odstraní koncovou ,0 a nahradí tečku čárkou. Není to obecný lokalizovaný formátovač: nerozlišuje jazyk, nepřidává oddělovače tisíců a nevaliduje vstup. Zobrazené celé číslo také není nově uložený výživový snímek.

## Shoda se serverem má přesné meze

| Původní helper se syntetickým vstupem | Mobil | Server |
|---|---|---|
| Číselný text „10“ při normalizaci | Neznámé | 10 |
| Hodnota 1,2345, poměr porce 1 | 1,235 | 1,234 |
| Součet 0,25 před zaokrouhlením dne | 0,3 | 0,2 |
| Nekonečný výchozí základ, jinak platné údaje | Může vzniknout známá nula | Snímek nevznikne |
| Nekonečné snědené množství | Může vzniknout nekonečný výsledek | Snímek nevznikne |
| Bool místo živiny | Neznámé | Neznámé |

Dart používá násobení a roundToDouble, Python vlastní round. Při přesných půlkách a reprezentaci desetinných čísel nejsou zaměnitelné. Komentář „zrcadlo serveru“ popisuje účel, nikoli bitovou ani validační shodu. Tyto funkce se týkají výživové evidence; samy nepotvrzují medicínskou vhodnost dávky.

[Denní karta](karta-vyzivy-dne.md) doplňuje skutečného volajícího: limit 500, čtení DB před serverem, izolaci účtů a obnovu při změně dne.
