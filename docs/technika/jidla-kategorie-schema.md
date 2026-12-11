# Místní struktura katalogu jídel a kategorií

[Technická příručka](README.md) · [Všech 30 deklarací](../reference/mobile/jidla-kategorie-schema.md) · [DAO a companion](jidelni-dao.md) · [Repository katalogu](detail-jidla-repository-tok.md) · [Katalog pro uživatele](../uzivatel/potraviny-a-katalog.md)

Katalog uchovává předlohy jídel, které lze opakovaně vybírat. Kategorie pomáhají tyto předlohy seskupovat. Samotné snědení jídla je jiná událost s vlastními údaji a historií; řádek katalogu není důkazem příjmu jídla ani podání inzulinu.

`MealsTable` určuje tabulku `meals` a 17 jejích sloupců. `MealCategoriesTable` určuje `meal_categories` a devět sloupců. Obě deklarace jsou registrované v `AppDatabase`. Přístup k řádkům zajišťují `MealDao` a `MealCategoryDao`; `MealRepositoryImpl` převádí jejich výsledky na doménové entity. Reference jednotlivě popisuje dvě třídy, dva názvy tabulek a všech 26 sloupcových getterů. Companion je objekt, kterým zapisující kód předává přítomná a vynechaná pole pro insert nebo změnu řádku. DAO je rozhraní pro přístup k datům. Generované companiony a DAO operace mají [vlastní přijatý kontrakt](jidelni-dao.md), který zde není znovu přezkoumáván jako nový celek.

## Deklarace není provedený zápis

Zápis `IntColumn get id => integer().autoIncrement()();` je DSL předpis pro Drift generátor. `IntColumn` je typ sloupcových metadat, nikoli místní ID konkrétního jídla. Původní DSL buildery nejsou runtime CRUD rozhraní; lokální primární Drift 2.31.0 označuje jejich přímé volání jako nepodporované a používá `_isGenerated()` s `UnsupportedError`. Běžná datová cesta používá generovaný kontrakt přes registrovanou databázi a DAO.

Výklad vychází z ručně přečtených zdrojových deklarací a omezených návazností. Neověřuje otevřenou databázi, proběhlou migraci, obsah telefonu ani konkrétní APK. Žádná tabulka nebo migrace nebyla kvůli dokumentaci spuštěna.

## Identita a vazby

`id` je místní autoincrement primární klíč. `serverId` je oddělená nullable identita na serveru. `null` znamená, že přiřazení není známo; není to číslo 0. Deklarace serverId nemá `UNIQUE` ani kontrolu kladnosti. Z názvu DAO helperu pro lookup proto nelze domýšlet databázovou jedinečnost.

`MealsTable.categoryId` je nullable místní ID kategorie. Schéma zde nevolá `references`, a tedy touto deklarací nevytváří cizí klíč, kaskádové mazání nebo zákaz neexistující kategorie. Chybějící kategorie může být vyjádřená jako `null`; samotné předání celého čísla existenci řádku neověřuje.

Ani jedna ze dvou tabulek nemá vlastní sloupec uživatele nebo adresy serveru. Hranice účtu a serveru musí zajistit vlastník databáze a vyšší datové toky. Absence takového sloupce v tomto schématu sama nedokládá pozorovaný únik či incident. Deklarace také nemá vlastní zámek, retry, transakci nebo synchronizační frontu.

## Výchozí porce a neznámá výživa

`defaultPortionValue` a `defaultPortionUnit` tvoří dvojici: například množství 1.0 a jednotka `porce`. Výchozí hodnoty při chybějícím vloženém údaji jsou právě 1.0 a `porce`. Nejde o obecný převod na gramy ani o kontrolu přiměřenosti porce. Hmotnost výchozí porce v gramech je samostatný nullable `portionGrams`; zejména u `ks` nebo `porce` může zůstat neznámá.

`carbsGrams`, `kcal`, `proteinG`, `fatG` a `fiberG` se vztahují k výchozí porci. Sacharidy, bílkoviny, tuky a vláknina mají jednotku g; energie má jednotku kcal. `null` znamená neznámý údaj, zatímco 0 je známá nulová hodnota. Tento rozdíl se při mapování repository neztrácí a schéma žádný chybějící údaj nedopočítává. Například známé sacharidy a neznámá energie nevedou k odvození kcal. Vláknina se zde neodečítá od sacharidů.

Komentář zdroje vymezuje makra jako katalogová metadata a odlišuje je od vstupů bolusového výpočtu. Tato deklarace sama žádnou dávku nepočítá, nemění algoritmus kalkulačky a není klinickým posouzením výživových údajů. Nemá ani vlastní kontrolu nezápornosti, konečnosti nebo vzájemného souladu čísel.

`source` je nullable text o původu položky. Komentář uvádí `manual`, `import`, `barcode` a `food_db`; sloupec ale není vynucený enum ani `CHECK`. Starší nebo neurčený původ může být `null`. Vykreslení značky importu řeší čtenář údaje, nikoli getter tabulky.

## Výchozí hodnoty, null a změna řádku

`withDefault` určuje hodnotu při vložení, jestliže ji zapisující požadavek vynechá. Default není náhradou každé neplatné hodnoty a neznamená automatickou opravu explicitního `null`. `nullable()` připouští neznámý údaj a je odlišné od defaultu. Rozdíl mezi absent polem, `Value(null)`, částečným `write` a úplnějším `replace` je popsán v [kontraktu companionů](jidelni-dao.md). Nelze jej zkrátit na tvrzení, že každý vynechaný údaj při každém zápisu dostane default.

`isFavorite` má default `false`, `isActive` má default `true`. Neaktivní katalogový řádek není fyzicky smazaný. Běžný aktivní seznam DAO jej filtruje, přímý lookup místního ID ale filtr aktivity nemá. Soft-delete, případné serverové potvrzení a fyzické smazání mají samostatné callery; samotné bool sloupce nic neodesílají.

Oba časy v obou tabulkách mají typ `DateTime`, jsou nenulové a nemají default. Musí je dodat zapisující vrstva. Název `createdAtLocal` nebo `updatedAtLocal` nepřevádí časové pásmo, nekontroluje pořadí a nevolá `DateTime.now()`. Změna jiného sloupce sama nezpůsobí aktualizaci `updatedAtLocal`.

## Kategorie a jejich vzhled

Kategorie má zvlášť `name` a `nameNormalized`. Obě hodnoty jsou nenulové a bez defaultu, ale schéma samo neprovádí trim, převod velikosti písmen ani odstraňování diakritiky. Není zde deklarovaná jedinečnost ani jednoho názvu. Povinný nenulový text není totéž jako kontrola neprázdnosti.

Barva je text s defaultem `#888888`; ikona je text s defaultem `🍽️`. Getter nekontroluje formát barvy, kontrast, počet znaků ani dostupnost assetu. Kreslení a případné parsování patří uživatelskému rozhraní. `sortOrder` má default 0 a DAO jej používá k vzestupnému řazení. Schéma nevytváří unikátní pořadí ani nerozlišuje shodné hodnoty dalším klíčem. Kategorie nemají vlastní `isActive` sloupec.

## Přehled všech sloupců

Názvy SQL jsou deklarované názvy odvozené podle lokálního Drift pravidla camelCase → snake_case; nejde o výpis z otevřené DB. Sloupec nullable se ve hodnotě řádku projeví otazníkem typu. Návratový typ getteru je samostatně uveden v referenční kartě.

| Tabulka a sloupec | Typ hodnoty řádku | Deklarovaný default | Význam |
| --- | --- | --- | --- |
| `meals.id` | `int` | `autoIncrement / PK` | Místní primární klíč katalogové položky. |
| `meals.server_id` | `int?` | `bez defaultu` | Volitelná vazba na identitu položky na serveru. |
| `meals.name` | `String` | `bez defaultu` | Zobrazovaný název položky katalogu. |
| `meals.category_id` | `int?` | `bez defaultu` | Volitelné místní ID kategorie. |
| `meals.default_portion_unit` | `String` | `"porce"` | Jednotka výchozí porce položky. |
| `meals.default_portion_value` | `double` | `1.0` | Množství výchozí porce v jednotce defaultPortionUnit. |
| `meals.carbs_grams` | `double?` | `bez defaultu` | Sacharidy v gramech na výchozí porci. |
| `meals.is_favorite` | `bool` | `false` | Příznak oblíbené katalogové položky. |
| `meals.is_active` | `bool` | `true` | Příznak aktivní položky místního katalogu. |
| `meals.created_at_local` | `DateTime` | `bez defaultu` | Čas vytvoření dodaný zapisující vrstvou. |
| `meals.updated_at_local` | `DateTime` | `bez defaultu` | Čas poslední změny dodaný zapisující vrstvou. |
| `meals.kcal` | `double?` | `bez defaultu` | Energetická hodnota v kcal na výchozí porci. |
| `meals.protein_g` | `double?` | `bez defaultu` | Bílkoviny v gramech na výchozí porci. |
| `meals.fat_g` | `double?` | `bez defaultu` | Tuky v gramech na výchozí porci. |
| `meals.fiber_g` | `double?` | `bez defaultu` | Vláknina v gramech na výchozí porci. |
| `meals.portion_grams` | `double?` | `bez defaultu` | Hmotnost výchozí porce v gramech, zejména pro ks nebo porce. |
| `meals.source` | `String?` | `bez defaultu` | Volitelný původ katalogové položky. |
| `meal_categories.id` | `int` | `autoIncrement / PK` | Místní primární klíč kategorie. |
| `meal_categories.server_id` | `int?` | `bez defaultu` | Volitelná serverová identita kategorie. |
| `meal_categories.name` | `String` | `bez defaultu` | Zobrazovaný název kategorie. |
| `meal_categories.name_normalized` | `String` | `bez defaultu` | Předaný normalizovaný tvar názvu kategorie. |
| `meal_categories.color` | `String` | `"#888888"` | Textový barevný údaj kategorie. |
| `meal_categories.icon` | `String` | `"🍽️"` | Textový symbol kategorie. |
| `meal_categories.sort_order` | `int` | `0` | Pořadí používané při řazení kategorií. |
| `meal_categories.created_at_local` | `DateTime` | `bez defaultu` | Čas vytvoření kategorie dodaný zapisující vrstvou. |
| `meal_categories.updated_at_local` | `DateTime` | `bez defaultu` | Čas změny kategorie dodaný zapisující vrstvou. |

## Ručně odvozené situace

Příklady **NOT_EXECUTED** nejsou databázovým testem:

- Nová předloha s vynechanou jednotkou a množstvím má deklarované defaulty `porce` a 1.0. Neznámé `carbsGrams` zůstává `null`; nevznikne známá nula ani návrh dávky.
- Změna jména kategorie sama nepřepočítá `nameNormalized` a neposune `updatedAtLocal`. Tyto hodnoty musí zahrnout konkrétní zapisující cesta.
- Položka s místním ID 7, `serverId=null` a `categoryId=null` může být místní předlohou bez známého serverového přiřazení nebo kategorie. Tato trojice není důkazem úspěšné synchronizace.
- Nastavení `isActive=false` označí řádek, ale samo jej neodstraní. Kategorie podobný sloupec nemá; chování mazání obou druhů řádků nelze zaměňovat.

Každá z 30 deklarací má navíc [vlastní konkrétní příklad v referenci](../reference/mobile/jidla-kategorie-schema.md). Dřívější ověření DAO, companionů, repository a migrací se tímto novým výkladem schématu neobnovuje.
