# Místní DAO jídel a kategorií

[Reference](../README.md) · [Technický tok a companion pole](../../technika/jidelni-dao.md) · [Katalog jídel](../../uzivatel/potraviny-a-katalog.md) · [Datový model](../../technika/data/jidlo.md)

Vlastník: mobilní datová vrstva. Stav: celý vlastní zdroj a potřebné callee byly přečtené, následovala nezávislá kontrola. Aktuální popis je zdrojově ověřený, **NOT_EXECUTED**; není zkouškou DB nebo telefonu.

Reference obsahuje všech **48 zachovaných jednotek**: 27 tříd/konstruktorů/metod a 21 vlastních query/order callbacků. Callback má vlastní ID, ale jeho událostní role se nepočítá ještě jednou. Generovaný Drift kód a 26 companion polí jsou podpůrný kontrakt, nikoli další vlastní funkce.

Tabulková DSL instance `t` v callbacku není datový řádek. `where` a `orderBy` ji použijí synchronně ke konstrukci SQL podmínky/řazení; SQL a čtení dat řeší až vlastník spolu s knihovnou. U `watch` se vrací stream a skutečné čtení souvisí s odběrem nebo invalidací. Čisté prototypy níže oddělují hlavičku od těla arrow výrazu.

<a id="symbol-02f3aacc91270ddc"></a>
### `MealCategoryDao`

**ID:** `SYMBOL-02f3aacc91270ddc` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:7`–`58`

```dart
class MealCategoryDao extends DatabaseAccessor<AppDatabase> with _$MealCategoryDaoMixin
```

**Účel:** DAO místních kategorií jídel.

**Vstupy:** AppDatabase a argumenty metod.

**Výsledek:** Instance query/write API.

**Postup:** Drift accessor pro MealCategoriesTable.

**Vedlejší účinky:** Metody čtou/sledují/mění lokální DB.

**Chyby a meze:** Neřeší integritu jídel vůči kategorii ani sync orchestrace.

**Volající a návaznosti:** AppDatabase, MealRepositoryImpl, SyncService.

**Čas a souběh:** Bez vlastního zámku.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-16b0b2ae6a6a53a2"></a>
### `MealCategoryDao.new`

**ID:** `SYMBOL-16b0b2ae6a6a53a2` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:10`–`10`

```dart
MealCategoryDao(super.db)
```

**Účel:** Naváže kategoriální DAO na DB.

**Vstupy:** AppDatabase.

**Výsledek:** MealCategoryDao.

**Postup:** Předání super.db.

**Vedlejší účinky:** Bez query.

**Chyby a meze:** DB lifecycle spravuje okolí.

**Volající a návaznosti:** Generovaný AppDatabase.mealCategoryDao.

**Čas a souběh:** Sdílí DB připojení.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-57898016be84d8ac"></a>
### `MealCategoryDao.watchAll`

**ID:** `SYMBOL-57898016be84d8ac` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:12`–`16`

```dart
Stream<List<MealCategoriesTableData>> watchAll()
```

**Účel:** Sleduje všechny kategorie.

**Vstupy:** Bez parametrů.

**Výsledek:** Stream řádků podle sortOrder ASC.

**Postup:** SELECT bez filtru, ORDER BY sortOrder, watch.

**Vedlejší účinky:** Sestaví lokální SQL SELECT a vrátí reaktivní stream. Samotná konstrukce filtrů/řazení nečte řádky a neprovádí síť; čtení a mapování výsledků zajišťuje Drift při odběru a invalidaci.

**Chyby a meze:** Shodné sortOrder nemá druhotné řazení; neskrývá žádný stav. SQL, otevření DB a mapování mohou selhat; DAO chybu nepřevádí na prázdný seznam. Stream předá chybu, nejsou to síťové retry ani garance čerstvosti serveru.

**Volající a návaznosti:** MealRepositoryImpl.watchCategories; MealsCatalogPage; testy.

**Čas a souběh:** Query výrazy vznikají synchronně nyní, včetně zachycených ID a limitu. Po přihlášení odběratele Drift může načíst výsledek nebo sdílený snapshot; na příslušné oznámení změny tabulky dotaz obnoví. DAO nemá vlastní hodiny, timer ani zámek a nenastavuje životnost odběratele.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-bb1c147605f1f03e"></a>
### `MealCategoryDao.watchAll.@callback:1`

**ID:** `SYMBOL-bb1c147605f1f03e` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:14`–`14`

```dart
(t)
```

**Zdrojový výraz:** `(t) => OrderingTerm.asc(t.sortOrder)`.

**Účel:** Sestaví vzestupné řazení kategorií podle sortOrder.

**Vstupy:** t je Drift tabulkový alias MealCategoriesTable předaný orderBy; zachycené hodnoty: žádné.

**Výsledek:** OrderingTerm.asc(t.sortOrder).

**Postup:** Bez větvení; vybere sloupec sortOrder a vytvoří ASC ordering term.

**Vedlejší účinky:** Při volání pouze vytvoří výraz řazení; sama nečte DB ani nemění data.

**Chyby a meze:** Spoléhá na platný alias/sloupec; neurčuje sekundární řazení při shodě.

**Volající a návaznosti:** Přímo ji vyvolá Drift orderBy sestavovaný uvnitř MealCategoryDao.watchAll; role se nepočítá znovu jako další jednotka.

**Čas a souběh:** OrderingTerm vznikne synchronně při orderBy, bez čtení řádků. Následné watch vytvoří SQL/stream; skutečné čtení/SQL řazení nastane v režii Driftu při odběru nebo obnově výsledku.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-3793ab3276825706"></a>
### `MealCategoryDao.getAll`

**ID:** `SYMBOL-3793ab3276825706` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:18`–`22`

```dart
Future<List<MealCategoriesTableData>> getAll()
```

**Účel:** Jednorázově načte všechny kategorie.

**Vstupy:** Bez parametrů.

**Výsledek:** Seznam podle sortOrder ASC.

**Postup:** SELECT + ORDER + get.

**Vedlejší účinky:** SELECT.

**Chyby a meze:** Bez filtru/limitu; shody pořadí neurčené. DB/otevírací/mapovací chyby se propagují jako neúspěch Future. get vrací seznam; pokud dotazu neodpovídá žádný řádek, je seznam prázdný. Tato metoda nepoužívá getSingleOrNull a nevrací null místo seznamu.

**Volající a návaznosti:** MealRepositoryImpl.getCategories a seedIfEmpty; testy.

**Čas a souběh:** Volání get/getSingleOrNull zahájí asynchronní jednorázové čtení; Future dokončí až výsledek executorů a mapování. Snapshot není okamžitá synchronní návratová hodnota ani rezervace dat proti souběžnému zápisu. Žádné vlastní hodiny nebo opakované obnovování. Kde caller kombinuje kontrolu a zápis, musí potřebnou transakci řešit sám.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-80145957fe7b5f42"></a>
### `MealCategoryDao.getAll.@callback:1`

**ID:** `SYMBOL-80145957fe7b5f42` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:20`–`20`

```dart
(t)
```

**Zdrojový výraz:** `(t) => OrderingTerm.asc(t.sortOrder)`.

**Účel:** Sestaví vzestupné řazení jednorázového seznamu kategorií podle sortOrder.

**Vstupy:** t je Drift tabulkový alias; nic nezachycuje.

**Výsledek:** OrderingTerm.asc(t.sortOrder).

**Postup:** Bez větvení; vytvoří ASC term pro sortOrder.

**Vedlejší účinky:** Jen vytvoří výraz; DB nečte ani nezapisuje.

**Chyby a meze:** Bez sekundárního klíče není pořadí shodných sortOrder určeno tímto callbackem.

**Volající a návaznosti:** Drift orderBy v MealCategoryDao.getAll; tatáž role zůstává u tohoto raw ID.

**Čas a souběh:** Synchronně při stavbě query; SQL až následným get().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-b7f19a384da3b2a2"></a>
### `MealCategoryDao.getById`

**ID:** `SYMBOL-b7f19a384da3b2a2` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:24`–`27`

```dart
Future<MealCategoriesTableData?> getById(int id)
```

**Účel:** Najde kategorii podle lokálního PK.

**Vstupy:** id.

**Výsledek:** Řádek nebo null.

**Postup:** WHERE id, getSingleOrNull.

**Vedlejší účinky:** SELECT.

**Chyby a meze:** Neověřuje použití kategorií. DB/otevírací/mapovací chyby se propagují jako neúspěch Future. Samotný getSingleOrNull vrací null při prázdném výsledku, jinak list.single; DAO chybu netlumí na null.

**Volající a návaznosti:** SyncService při převodu lokální kategorie.

**Čas a souběh:** Volání get/getSingleOrNull zahájí asynchronní jednorázové čtení; Future dokončí až výsledek executorů a mapování. Snapshot není okamžitá synchronní návratová hodnota ani rezervace dat proti souběžnému zápisu. Žádné vlastní hodiny nebo opakované obnovování. Kde caller kombinuje kontrolu a zápis, musí potřebnou transakci řešit sám.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-26efa8cd96fdbf79"></a>
### `MealCategoryDao.getById.@where:1`

**ID:** `SYMBOL-26efa8cd96fdbf79` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:25`–`25`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.id.equals(id)`.

**Účel:** Sestaví predikát kategorie s primárním klíčem id.

**Vstupy:** t je tabulkový alias; zachytí int id z getById.

**Výsledek:** `Expression<bool>` t.id.equals(id).

**Postup:** Bez větvení; porovnání sloupce id se zachycenou hodnotou.

**Vedlejší účinky:** Jen sestaví WHERE výraz; dotaz nespouští.

**Chyby a meze:** Neřeší absenci ani násobnost; ty vyhodnotí getSingleOrNull a schéma.

**Volající a návaznosti:** where uvnitř MealCategoryDao.getById; nepřidává další jednotku nad callback ID.

**Čas a souběh:** Volán synchronně při stavbě selectu; DB přístup až getSingleOrNull().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-08e132060f4fce8c"></a>
### `MealCategoryDao.insertCategory`

**ID:** `SYMBOL-08e132060f4fce8c` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:29`–`31`

```dart
Future<int> insertCategory(MealCategoriesTableCompanion entry)
```

**Účel:** Vloží kategorii.

**Vstupy:** Typovaný companion pro kategorie; při insertu jsou dle generované integrity povinné name, nameNormalized, createdAtLocal, updatedAtLocal. ID může být absent pro autoIncrement, nebo explicitně přítomné. Nullable Value(null), známá nula a Value.absent jsou různé stavy; přehled všech polí uvádí doplňkový companion kontrakt.

**Výsledek:** `Future<int>` s lokálním rowid, zde autoIncrement PK. Při explicitním ID v companionu není nutné tvrdit, že bylo ID nově vygenerováno. Není to serverové ID ani potvrzení synchronizace.

**Postup:** Předá companion standardnímu Drift insert bez onConflict/upsert režimu. Generated validace a SQL defaulty určí přijatá pole; běžný insert chybějící jméno/časy sám nevytváří.

**Vedlejší účinky:** Zápis a invalidace streamu.

**Chyby a meze:** DB omezení/konflikty propaguje.

**Volající a návaznosti:** MealRepositoryImpl seed v transakci; SyncService pull; testy.

**Čas a souběh:** Asynchronní dokončení SQL INSERT, bez vlastních hodin a časových doplnění. Může běžet uvnitř transakce callera (seed); sám nezaloží transakci pro více operací a neposílá požadavek serveru.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-a755be895aa79f04"></a>
### `MealCategoryDao.updateCategory`

**ID:** `SYMBOL-a755be895aa79f04` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:33`–`35`

```dart
Future<bool> updateCategory(MealCategoriesTableCompanion entry)
```

**Účel:** Nahradí kategorii podle PK companionu.

**Vstupy:** Companion s přítomným lokálním id pro výběr PK a s položkami požadovanými vkládací validací: name, nameNormalized, createdAtLocal a updatedAtLocal. Samotný částečný companion se změnou názvu nemusí projít touto validací; pro patch slouží write wrappery.

**Výsledek:** `Future<bool>`: true přesně při nenulovém počtu zasažených řádků, false při žádném. Není to vložení při absenci ani doklad serverového úspěchu.

**Postup:** Drift replace sestaví UPDATE podle PK, vyžádá insert-validaci companionu a vynechá PK ze SET. Absent defaultované položky nahradí SQL defaulty (color=#888888, icon=🍽️ a sortOrder=0). Tento generated companion při toColumns(false) přesto vynechává absent položky; nullable položka bez defaultu se proto automaticky nemaže na NULL. Přítomné Value(null) se předává explicitně.

**Vedlejší účinky:** Jeden lokální UPDATE s knihovní invalidací při zasažených řádcích; bez nové sítě, insertu nebo automatického časového razítka. Název replace neznamená INSERT OR REPLACE ani univerzální přepsání všech sloupců.

**Chyby a meze:** Chyby integrity a SQL se propagují; chybějící PK nelze považovat za výběr všech řádků nebo bezpečný no-op. Zdrojová whereSamePrimaryKey vyžaduje použitelný PK. Přímý produkční caller nebyl v omezeném textovém hledání mobile/lib nalezen.

**Volající a návaznosti:** Žádný přímý caller v mobile/lib.

**Čas a souběh:** Validační/konstrukční kroky proběhnou před awaitovaným UPDATE; Future dokončí asynchronní zápis nebo chybu. Žádný compare-and-set, vlastní zámek nebo automatický updatedAt; případnou širší transakci poskytne caller.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-434d7d4f0c30bc48"></a>
### `MealCategoryDao.deleteAll`

**ID:** `SYMBOL-434d7d4f0c30bc48` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:37`–`39`

```dart
Future<void> deleteAll()
```

**Účel:** Fyzicky smaže všechny kategorie.

**Vstupy:** Bez parametrů.

**Výsledek:** `Future<void>` umožní await dokončení nebo chyby. Vnitřní počet z delete.go() se v tomto rozhraní zahodí; nejde o synchronní void.

**Postup:** Neomezený DELETE.

**Vedlejší účinky:** Hromadný výmaz kategorií.

**Chyby a meze:** Neřeší reference jídel ani potvrzení; produkční caller nenalezen. DB chyby se propagují; podle skutečného schématu mohou zahrnovat integritu. DAO neposkytuje vlastní undo ani úklid souborů nebo ostatních tabulek.

**Volající a návaznosti:** Žádný přímý caller v mobile/lib.

**Čas a souběh:** WHERE a statement vzniknou při volání; SQL dokončí asynchronní Future v kontextu DB/callera. Žádné vlastní hodiny nebo víceoperacní transakce. Metoda nečeká na serverové potvrzení a nevrací záznam o fyzickém provedení mimo lokální DB.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-6a7708c2743bec43"></a>
### `MealCategoryDao.findByServerId`

**ID:** `SYMBOL-6a7708c2743bec43` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:41`–`47`

```dart
Future<MealCategoriesTableData?> findByServerId(int serverId)
```

**Účel:** Najde první kategorii podle serverového ID.

**Vstupy:** serverId.

**Výsledek:** Řádek nebo null.

**Postup:** WHERE serverId, LIMIT 1, getSingleOrNull.

**Vedlejší účinky:** SELECT.

**Chyby a meze:** Při duplicitách bez ORDER neurčeno. DB/otevírací/mapovací chyby se propagují jako neúspěch Future. Samotný getSingleOrNull vrací null při prázdném výsledku, jinak list.single; DAO chybu netlumí na null.

**Volající a návaznosti:** SyncService mapování serverové kategorie.

**Čas a souběh:** Volání get/getSingleOrNull zahájí asynchronní jednorázové čtení; Future dokončí až výsledek executorů a mapování. Snapshot není okamžitá synchronní návratová hodnota ani rezervace dat proti souběžnému zápisu. Žádné vlastní hodiny nebo opakované obnovování. Kde caller kombinuje kontrolu a zápis, musí potřebnou transakci řešit sám.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-3c20e07b79c08eae"></a>
### `MealCategoryDao.findByServerId.@where:1`

**ID:** `SYMBOL-3c20e07b79c08eae` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:44`–`44`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.serverId.equals(serverId)`.

**Účel:** Sestaví filtr kategorie podle serverového ID.

**Vstupy:** t je tabulkový alias; zachytí int serverId.

**Výsledek:** `Expression<bool>` t.serverId.equals(serverId).

**Postup:** Bez větvení; rovnost serverId.

**Vedlejší účinky:** Pouze sestavení WHERE výrazu.

**Chyby a meze:** SQL NULL v serverId není shoda s konkrétním int argumentem. Argument může být i 0; DAO jej jako chybějící neodmítá. Limit(1) přidává až vlastník.

**Volající a návaznosti:** where v MealCategoryDao.findByServerId.

**Čas a souběh:** Synchronní stavba výrazu; SQL až getSingleOrNull().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-6de69eab2b2007e8"></a>
### `MealCategoryDao.updateByServerId`

**ID:** `SYMBOL-6de69eab2b2007e8` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:49`–`57`

```dart
Future<int> updateByServerId(int serverId, MealCategoriesTableCompanion companion)
```

**Účel:** Částečně aktualizuje kategorie podle serverového ID.

**Vstupy:** int serverId je serverové ID uložené v lokálním sloupci serverId. Není lokálním primárním klíčem; DAO je nepřevádí na jinou identitu. MealCategoriesTableCompanion zapisuje pouze present pole. Value.absent je vynecháno, zatímco Value(null) u nullable sloupce je explicitní zápis NULL; známá nula není absence.

**Výsledek:** `Future<int>` s počtem přímo zasažených řádků dle executorů. Nula není důkaz samotné absence: také prázdný companion končí knihovně 0 ještě před SQL.

**Postup:** UPDATE WHERE serverId, write. Drift validuje přítomné hodnoty, vezme companion.toColumns(true) a při prázdné mapě ihned dokončí 0. Jinak provede WHERE UPDATE z přítomných polí; nepřidává insert, čas ani normalizaci názvu.

**Vedlejší účinky:** Lokální UPDATE.

**Chyby a meze:** Bez LIMIT; duplicity změní všechny; absent/null podle companion. Otevírací, validační a SQL chyby nejsou catchovány; žádný řádek nebo prázdný patch nejsou výjimka samy o sobě.

**Volající a návaznosti:** SyncService pull.

**Čas a souběh:** Filtr vznikne synchronně. write je asynchronní; neprázdný patch provede SQL v aktuálním transakčním kontextu, prázdný dokončí 0 bez statementu. DAO nemá vlastní hodiny, compare-and-set ani víceoperacní transakci; časová pole mění jen pokud je caller výslovně předá.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-564b947ca0984d9b"></a>
### `MealCategoryDao.updateByServerId.@where:1`

**ID:** `SYMBOL-564b947ca0984d9b` · **Zdroj:** `mobile/lib/data/local/dao/meal_category_dao.dart:55`–`55`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.serverId.equals(serverId)`.

**Účel:** Sestaví filtr řádků kategorií aktualizovaných podle serverId.

**Vstupy:** t je tabulkový alias; zachytí int serverId.

**Výsledek:** `Expression<bool>` t.serverId.equals(serverId).

**Postup:** Bez větvení; rovnost serverId.

**Vedlejší účinky:** Callback sám nezapisuje; jen omezuje pozdější update.

**Chyby a meze:** Neomezuje počet shod; počet změn vrací až write vlastní metody.

**Volající a návaznosti:** where v MealCategoryDao.updateByServerId.

**Čas a souběh:** Synchronní stavba filtru; zápis až při write(companion), v kontextu volajícího DB spojení.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-02113879f63352c8"></a>
### `MealDao`

**ID:** `SYMBOL-02113879f63352c8` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:7`–`124`

```dart
class MealDao extends DatabaseAccessor<AppDatabase> with _$MealDaoMixin
```

**Účel:** DAO přístup k místní tabulce jídel.

**Vstupy:** AppDatabase přes konstruktor a argumenty metod.

**Výsledek:** Instance s query/write metodami.

**Postup:** Drift accessor pro MealsTable; logiku deleguje metodám.

**Vedlejší účinky:** Při volání metod může číst, sledovat nebo měnit lokální DB.

**Chyby a meze:** Sama neřeší sync, transakci ani doménovou validaci.

**Volající a návaznosti:** AppDatabase generuje mealDao; repository, sync a UI jej používají.

**Čas a souběh:** Životnost podle AppDatabase; bez vlastního zámku.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-b27ebd789d05fb0b"></a>
### `MealDao.new`

**ID:** `SYMBOL-b27ebd789d05fb0b` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:9`–`9`

```dart
MealDao(super.db)
```

**Účel:** Naváže DAO na databázi.

**Vstupy:** AppDatabase db.

**Výsledek:** MealDao.

**Postup:** Předá db nadřazenému DatabaseAccessor.

**Vedlejší účinky:** Bez query při konstrukci.

**Chyby a meze:** Platnost a otevření DB spravuje okolí.

**Volající a návaznosti:** Generovaný getter AppDatabase.mealDao.

**Čas a souběh:** Bez hodin; sdílí připojení AppDatabase.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-bf729dae81d7cd13"></a>
### `MealDao.watchAll`

**ID:** `SYMBOL-bf729dae81d7cd13` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:20`–`26`

```dart
Stream<List<MealsTableData>> watchAll({int? limit})
```

**Účel:** Sleduje aktivní jídla podle názvu.

**Vstupy:** Nullable limit; null znamená bez LIMIT.

**Výsledek:** Reaktivní stream seznamů.

**Postup:** isActive=true, name ASC, volitelný limit, watch.

**Vedlejší účinky:** Sestaví lokální SQL SELECT a vrátí reaktivní stream. Samotná konstrukce filtrů/řazení nečte řádky a neprovádí síť; čtení a mapování výsledků zajišťuje Drift při odběru a invalidaci.

**Chyby a meze:** Neaktivní řádky chybí; záporný/neplatný limit DAO nevaliduje. SQL, otevření DB a mapování mohou selhat; DAO chybu nepřevádí na prázdný seznam. Stream předá chybu, nejsou to síťové retry ani garance čerstvosti serveru.

**Volající a návaznosti:** MealRepositoryImpl.watchMeals; MealsCatalogPage; testy.

**Čas a souběh:** Query výrazy vznikají synchronně nyní, včetně zachycených ID a limitu. Po přihlášení odběratele Drift může načíst výsledek nebo sdílený snapshot; na příslušné oznámení změny tabulky dotaz obnoví. DAO nemá vlastní hodiny, timer ani zámek a nenastavuje životnost odběratele.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-9145e46f2e91574b"></a>
### `MealDao.watchAll.@where:1`

**ID:** `SYMBOL-9145e46f2e91574b` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:22`–`22`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.isActive.equals(true)`.

**Účel:** Sestaví filtr pouze aktivních jídel pro celkový stream.

**Vstupy:** t je alias MealsTable; zachycené hodnoty: žádné, konstanta true.

**Výsledek:** `Expression<bool>` t.isActive.equals(true).

**Postup:** Bez větvení; rovnost isActive s true.

**Vedlejší účinky:** Jen sestaví filtr; stream ani SQL nespouští.

**Chyby a meze:** Vyloučí false; chování NULL určuje nenulovost sloupce/schéma.

**Volající a návaznosti:** where v MealDao.watchAll.

**Čas a souběh:** Synchronně při sestavení query; DB se čte při odběru a obnovách watch().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-4f94a8fca68d6f27"></a>
### `MealDao.watchAll.@callback:1`

**ID:** `SYMBOL-4f94a8fca68d6f27` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:23`–`23`

```dart
(t)
```

**Zdrojový výraz:** `(t) => OrderingTerm.asc(t.name)`.

**Účel:** Sestaví vzestupné řazení aktivních jídel podle name.

**Vstupy:** t je alias MealsTable; nic nezachycuje.

**Výsledek:** OrderingTerm.asc(t.name).

**Postup:** Bez větvení; ASC nad name.

**Vedlejší účinky:** Jen vytvoří ordering výraz.

**Chyby a meze:** Kolaci a pořadí shodných názvů určuje DB, sekundární klíč zde není.

**Volající a návaznosti:** orderBy v MealDao.watchAll.

**Čas a souběh:** OrderingTerm vznikne synchronně při orderBy, bez čtení řádků. Následné watch vytvoří SQL/stream; skutečné čtení/SQL řazení nastane v režii Driftu při odběru nebo obnově výsledku.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-cc7cb72c074e5c50"></a>
### `MealDao.getAll`

**ID:** `SYMBOL-cc7cb72c074e5c50` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:28`–`34`

```dart
Future<List<MealsTableData>> getAll({int? limit})
```

**Účel:** Jednorázově načte aktivní jídla.

**Vstupy:** Nullable limit.

**Výsledek:** Future seznamu podle name ASC.

**Postup:** Stejný filtr jako watchAll, get místo watch.

**Vedlejší účinky:** Jeden lokální SELECT.

**Chyby a meze:** Null bez stropu může vrátit velký katalog; nevrací tombstones. DB/otevírací/mapovací chyby se propagují jako neúspěch Future. get vrací seznam; pokud dotazu neodpovídá žádný řádek, je seznam prázdný. Tato metoda nepoužívá getSingleOrNull a nevrací null místo seznamu.

**Volající a návaznosti:** Přímo SyncService._pushLocalMeals a exportní příprava importní stránky. MealRepositoryImpl zde nemá přímé volání getAll jídel; jeho streamové cesty používají watch metody.

**Čas a souběh:** Volání get/getSingleOrNull zahájí asynchronní jednorázové čtení; Future dokončí až výsledek executorů a mapování. Snapshot není okamžitá synchronní návratová hodnota ani rezervace dat proti souběžnému zápisu. Žádné vlastní hodiny nebo opakované obnovování. Kde caller kombinuje kontrolu a zápis, musí potřebnou transakci řešit sám.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-6b8d8399e32ecdb8"></a>
### `MealDao.getAll.@where:1`

**ID:** `SYMBOL-6b8d8399e32ecdb8` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:30`–`30`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.isActive.equals(true)`.

**Účel:** Sestaví filtr aktivních jídel pro jednorázové čtení.

**Vstupy:** t je alias MealsTable; konstanta true, nic nezachycuje.

**Výsledek:** `Expression<bool>` t.isActive.equals(true).

**Postup:** Bez větvení.

**Vedlejší účinky:** Jen vytvoří WHERE výraz.

**Chyby a meze:** Neřeší volitelný limit; ten aplikuje vlastník mimo callback.

**Volající a návaznosti:** where v MealDao.getAll.

**Čas a souběh:** Synchronně při sestavení; SQL až get().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-7ae5f7b2e4bd2ca8"></a>
### `MealDao.getAll.@callback:1`

**ID:** `SYMBOL-7ae5f7b2e4bd2ca8` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:31`–`31`

```dart
(t)
```

**Zdrojový výraz:** `(t) => OrderingTerm.asc(t.name)`.

**Účel:** Sestaví vzestupné řazení jednorázového seznamu jídel podle name.

**Vstupy:** t je alias MealsTable; nic nezachycuje.

**Výsledek:** OrderingTerm.asc(t.name).

**Postup:** Bez větvení.

**Vedlejší účinky:** Jen vytvoří ordering výraz.

**Chyby a meze:** Bez sekundárního řazení; kolaci určuje DB.

**Volající a návaznosti:** orderBy v MealDao.getAll.

**Čas a souběh:** Synchronní tvorba výrazu; SQL až get().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-aa160fd5eb1c1d32"></a>
### `MealDao.watchByCategory`

**ID:** `SYMBOL-aa160fd5eb1c1d32` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:36`–`44`

```dart
Stream<List<MealsTableData>> watchByCategory(int categoryId, {int? limit})
```

**Účel:** Sleduje aktivní jídla jedné kategorie.

**Vstupy:** categoryId a nullable limit.

**Výsledek:** Stream seřazených řádků.

**Postup:** isActive=true AND categoryId=hodnota, name ASC, volitelný limit.

**Vedlejší účinky:** Sestaví lokální SQL SELECT a vrátí reaktivní stream. Samotná konstrukce filtrů/řazení nečte řádky a neprovádí síť; čtení a mapování výsledků zajišťuje Drift při odběru a invalidaci.

**Chyby a meze:** Nullable categoryId řádky se neshodují; existenci kategorie nekontroluje. SQL, otevření DB a mapování mohou selhat; DAO chybu nepřevádí na prázdný seznam. Stream předá chybu, nejsou to síťové retry ani garance čerstvosti serveru.

**Volající a návaznosti:** MealRepositoryImpl.watchByCategory; MealsCatalogPage; testy.

**Čas a souběh:** Query výrazy vznikají synchronně nyní, včetně zachycených ID a limitu. Po přihlášení odběratele Drift může načíst výsledek nebo sdílený snapshot; na příslušné oznámení změny tabulky dotaz obnoví. DAO nemá vlastní hodiny, timer ani zámek a nenastavuje životnost odběratele.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-e8e4df9b6b5f6ba0"></a>
### `MealDao.watchByCategory.@where:1`

**ID:** `SYMBOL-e8e4df9b6b5f6ba0` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:39`–`39`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.isActive.equals(true) & t.categoryId.equals(categoryId)`.

**Účel:** Sestaví konjunkci aktivního jídla a požadované kategorie.

**Vstupy:** t je alias MealsTable; zachytí int categoryId; používá konstantu true.

**Výsledek:** `Expression<bool>` AND z isActive=true a categoryId=categoryId.

**Postup:** Bez větvení; spojí dva predikáty operátorem &.

**Vedlejší účinky:** Jen sestaví WHERE výraz.

**Chyby a meze:** Existenci kategorie neověřuje. SQL NULL v categoryId se s konkrétním int neshoduje; int 0 ale není NULL a s nulovým sloupcem se rovnat může.

**Volající a návaznosti:** where v MealDao.watchByCategory.

**Čas a souběh:** Synchronně při stavbě query; SQL při odběru a obnovách watch().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-4e8d107cd0f2c05a"></a>
### `MealDao.watchByCategory.@callback:1`

**ID:** `SYMBOL-4e8d107cd0f2c05a` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:41`–`41`

```dart
(t)
```

**Zdrojový výraz:** `(t) => OrderingTerm.asc(t.name)`.

**Účel:** Sestaví vzestupné řazení jídel kategorie podle name.

**Vstupy:** t je alias MealsTable; nic nezachycuje.

**Výsledek:** OrderingTerm.asc(t.name).

**Postup:** Bez větvení.

**Vedlejší účinky:** Jen vytvoří ordering výraz.

**Chyby a meze:** Kolaci a shodné názvy řeší DB; limit patří vlastníkovi.

**Volající a návaznosti:** orderBy v MealDao.watchByCategory.

**Čas a souběh:** OrderingTerm vznikne synchronně při orderBy, bez čtení řádků. Následné watch vytvoří SQL/stream; skutečné čtení/SQL řazení nastane v režii Driftu při odběru nebo obnově výsledku.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-ffccbdf233a9ab6e"></a>
### `MealDao.watchFavorites`

**ID:** `SYMBOL-ffccbdf233a9ab6e` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:46`–`54`

```dart
Stream<List<MealsTableData>> watchFavorites({int limit = 50})
```

**Účel:** Sleduje aktivní oblíbená jídla.

**Vstupy:** Volitelný pojmenovaný nenull int limit s výchozí hodnotou 50. DAO neověřuje jeho znaménko ani rozsah; nejde o parametr vyžadovaný od callera.

**Výsledek:** `Stream<List<MealsTableData>>` s SQL limitem předaným jako limit. Tvrzení nejvýše limit řádků platí pro běžnou nezápornou doménu, kterou ale DAO samo nevynucuje.

**Postup:** isActive=true AND isFavorite=true, name ASC, LIMIT.

**Vedlejší účinky:** Sestaví lokální SQL SELECT a vrátí reaktivní stream. Samotná konstrukce filtrů/řazení nečte řádky a neprovádí síť; čtení a mapování výsledků zajišťuje Drift při odběru a invalidaci.

**Chyby a meze:** Tvrdý výchozí strop 50; DAO nevaliduje limit. SQL, otevření DB a mapování mohou selhat; DAO chybu nepřevádí na prázdný seznam. Stream předá chybu, nejsou to síťové retry ani garance čerstvosti serveru.

**Volající a návaznosti:** MealRepositoryImpl.watchFavorites; testy.

**Čas a souběh:** Query výrazy vznikají synchronně nyní, včetně zachycených ID a limitu. Po přihlášení odběratele Drift může načíst výsledek nebo sdílený snapshot; na příslušné oznámení změny tabulky dotaz obnoví. DAO nemá vlastní hodiny, timer ani zámek a nenastavuje životnost odběratele.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-e30292ec38c3eaae"></a>
### `MealDao.watchFavorites.@where:1`

**ID:** `SYMBOL-e30292ec38c3eaae` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:49`–`49`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.isActive.equals(true) & t.isFavorite.equals(true)`.

**Účel:** Sestaví filtr aktivních oblíbených jídel.

**Vstupy:** t je alias MealsTable; dvě konstanty true, nic nezachycuje.

**Výsledek:** `Expression<bool>` AND z isActive=true a isFavorite=true.

**Postup:** Bez větvení; spojí dva predikáty.

**Vedlejší účinky:** Jen sestaví WHERE výraz.

**Chyby a meze:** Limit výsledků ani jeho validaci neřeší; limit aplikuje vlastník.

**Volající a návaznosti:** where v MealDao.watchFavorites.

**Čas a souběh:** Synchronně při stavbě query; SQL při odběru a obnovách watch().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-5aaa014f958b561e"></a>
### `MealDao.watchFavorites.@callback:1`

**ID:** `SYMBOL-5aaa014f958b561e` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:51`–`51`

```dart
(t)
```

**Zdrojový výraz:** `(t) => OrderingTerm.asc(t.name)`.

**Účel:** Sestaví vzestupné řazení oblíbených jídel podle name.

**Vstupy:** t je alias MealsTable; nic nezachycuje.

**Výsledek:** OrderingTerm.asc(t.name).

**Postup:** Bez větvení.

**Vedlejší účinky:** Jen vytvoří ordering výraz.

**Chyby a meze:** Sekundární pořadí není určeno; limit je mimo callback.

**Volající a návaznosti:** orderBy v MealDao.watchFavorites.

**Čas a souběh:** OrderingTerm vznikne synchronně při orderBy, bez čtení řádků. Následné watch vytvoří SQL/stream; skutečné čtení/SQL řazení nastane v režii Driftu při odběru nebo obnově výsledku.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-fe4e7df643e380a1"></a>
### `MealDao.getById`

**ID:** `SYMBOL-fe4e7df643e380a1` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:56`–`59`

```dart
Future<MealsTableData?> getById(int id)
```

**Účel:** Najde jídlo podle lokálního PK včetně neaktivního.

**Vstupy:** int id.

**Výsledek:** Jeden řádek nebo null.

**Postup:** id=hodnota, getSingleOrNull.

**Vedlejší účinky:** Jednorázový SELECT.

**Chyby a meze:** Neaplikuje isActive; duplicita PK není očekávána. DB/otevírací/mapovací chyby se propagují jako neúspěch Future. Samotný getSingleOrNull vrací null při prázdném výsledku, jinak list.single; DAO chybu netlumí na null.

**Volající a návaznosti:** Repository, event repository, sync, detail/historie, AI původ, restore a testy.

**Čas a souběh:** Volání get/getSingleOrNull zahájí asynchronní jednorázové čtení; Future dokončí až výsledek executorů a mapování. Snapshot není okamžitá synchronní návratová hodnota ani rezervace dat proti souběžnému zápisu. Žádné vlastní hodiny nebo opakované obnovování. Kde caller kombinuje kontrolu a zápis, musí potřebnou transakci řešit sám.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-020374b63d04c285"></a>
### `MealDao.getById.@where:1`

**ID:** `SYMBOL-020374b63d04c285` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:57`–`57`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.id.equals(id)`.

**Účel:** Sestaví filtr jídla podle lokálního primárního klíče.

**Vstupy:** t je alias MealsTable; zachytí int id.

**Výsledek:** `Expression<bool>` t.id.equals(id).

**Postup:** Bez větvení.

**Vedlejší účinky:** Pouze vytvoří WHERE výraz.

**Chyby a meze:** Absenci převede na null až getSingleOrNull; callback ji neřeší.

**Volající a návaznosti:** where v MealDao.getById.

**Čas a souběh:** Synchronní tvorba; SQL až getSingleOrNull().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-4b1810bf64f53e9b"></a>
### `MealDao.insertMeal`

**ID:** `SYMBOL-4b1810bf64f53e9b` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:61`–`63`

```dart
Future<int> insertMeal(MealsTableCompanion entry)
```

**Účel:** Vloží místní řádek jídla.

**Vstupy:** Typovaný companion pro jídla; při insertu jsou dle generované integrity povinné name, createdAtLocal, updatedAtLocal. ID může být absent pro autoIncrement, nebo explicitně přítomné. Nullable Value(null), známá nula a Value.absent jsou různé stavy; přehled všech polí uvádí doplňkový companion kontrakt.

**Výsledek:** `Future<int>` s lokálním rowid, zde autoIncrement PK. Při explicitním ID v companionu není nutné tvrdit, že bylo ID nově vygenerováno. Není to serverové ID ani potvrzení synchronizace.

**Postup:** Předá companion standardnímu Drift insert bez onConflict/upsert režimu. Generated validace a SQL defaulty určí přijatá pole; běžný insert chybějící jméno/časy sám nevytváří.

**Vedlejší účinky:** INSERT a invalidace dotčených streamů.

**Chyby a meze:** DB omezení/konflikty propaguje; sync příznaky určuje companion/defaulty.

**Volající a návaznosti:** MealRepositoryImpl.seedIfEmpty v transakci, UI, sync pull, quick-add a další služby/testy.

**Čas a souběh:** Asynchronní dokončení SQL INSERT, bez vlastních hodin a časových doplnění. Může běžet uvnitř transakce callera (seed); sám nezaloží transakci pro více operací a neposílá požadavek serveru.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-0569882c0bdf5ab0"></a>
### `MealDao.updateMeal`

**ID:** `SYMBOL-0569882c0bdf5ab0` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:65`–`67`

```dart
Future<bool> updateMeal(MealsTableCompanion entry)
```

**Účel:** Nahradí řádek podle PK obsaženého v companion.

**Vstupy:** Companion s přítomným lokálním id pro výběr PK a s položkami požadovanými vkládací validací: name, createdAtLocal a updatedAtLocal. Samotný částečný companion se změnou názvu nemusí projít touto validací; pro patch slouží write wrappery.

**Výsledek:** `Future<bool>`: true přesně při nenulovém počtu zasažených řádků, false při žádném. Není to vložení při absenci ani doklad serverového úspěchu.

**Postup:** Drift replace sestaví UPDATE podle PK, vyžádá insert-validaci companionu a vynechá PK ze SET. Absent defaultované položky nahradí SQL defaulty (defaultPortionUnit=porce, defaultPortionValue=1.0, isFavorite=false a isActive=true). Tento generated companion při toColumns(false) přesto vynechává absent položky; nullable položka bez defaultu se proto automaticky nemaže na NULL. Přítomné Value(null) se předává explicitně.

**Vedlejší účinky:** Jeden lokální UPDATE s knihovní invalidací při zasažených řádcích; bez nové sítě, insertu nebo automatického časového razítka. Název replace neznamená INSERT OR REPLACE ani univerzální přepsání všech sloupců.

**Chyby a meze:** Chyby integrity a SQL se propagují; chybějící PK nelze považovat za výběr všech řádků nebo bezpečný no-op. Zdrojová whereSamePrimaryKey vyžaduje použitelný PK. Přímý produkční caller nebyl v omezeném textovém hledání mobile/lib nalezen.

**Volající a návaznosti:** Žádný přímý caller v mobile/lib; pouze veřejná DAO metoda.

**Čas a souběh:** Validační/konstrukční kroky proběhnou před awaitovaným UPDATE; Future dokončí asynchronní zápis nebo chybu. Žádný compare-and-set, vlastní zámek nebo automatický updatedAt; případnou širší transakci poskytne caller.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-e3e153183d68922b"></a>
### `MealDao.updateMealById`

**ID:** `SYMBOL-e3e153183d68922b` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:69`–`73`

```dart
Future<int> updateMealById(int id, MealsTableCompanion companion)
```

**Účel:** Částečně aktualizuje jídlo podle lokálního PK.

**Vstupy:** int id je místní primární klíč sloupce id. Není serverovým ID; DAO je nepřevádí na jinou identitu. MealsTableCompanion zapisuje pouze present pole. Value.absent je vynecháno, zatímco Value(null) u nullable sloupce je explicitní zápis NULL; známá nula není absence.

**Výsledek:** `Future<int>` s počtem přímo zasažených řádků dle executorů. Nula není důkaz samotné absence: také prázdný companion končí knihovně 0 ještě před SQL.

**Postup:** UPDATE WHERE id, write(companion). Drift validuje přítomné hodnoty, vezme companion.toColumns(true) a při prázdné mapě ihned dokončí 0. Jinak provede WHERE UPDATE z přítomných polí; nepřidává insert, čas ani normalizaci názvu.

**Vedlejší účinky:** Lokální UPDATE a invalidace.

**Chyby a meze:** neřeší sync konflikt ani updatedAt automaticky. Otevírací, validační a SQL chyby nejsou catchovány; žádný řádek nebo prázdný patch nejsou výjimka samy o sobě.

**Volající a návaznosti:** Sync servis a AI původ; testy.

**Čas a souběh:** Filtr vznikne synchronně. write je asynchronní; neprázdný patch provede SQL v aktuálním transakčním kontextu, prázdný dokončí 0 bez statementu. DAO nemá vlastní hodiny, compare-and-set ani víceoperacní transakci; časová pole mění jen pokud je caller výslovně předá.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-0b598ac5a51910f1"></a>
### `MealDao.updateMealById.@where:1`

**ID:** `SYMBOL-0b598ac5a51910f1` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:71`–`71`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.id.equals(id)`.

**Účel:** Sestaví filtr částečné aktualizace jídla podle lokálního ID.

**Vstupy:** t je alias MealsTable; zachytí int id.

**Výsledek:** `Expression<bool>` t.id.equals(id).

**Postup:** Bez větvení.

**Vedlejší účinky:** Sám nezapisuje; omezuje pozdější write(companion).

**Chyby a meze:** Počet změněných řádků a chyby zápisu vznikají až ve vlastníkovi.

**Volající a návaznosti:** where v MealDao.updateMealById.

**Čas a souběh:** Synchronní tvorba filtru; DB zápis až write().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-38c43979566a5092"></a>
### `MealDao.deleteMeal`

**ID:** `SYMBOL-38c43979566a5092` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:75`–`80`

```dart
Future<int> deleteMeal(int id)
```

**Účel:** Vytvoří soft-delete stav jídla.

**Vstupy:** Lokální id.

**Výsledek:** Počet změněných řádků.

**Postup:** UPDATE id SET isActive=false.

**Vedlejší účinky:** Tombstone skryje řádek z aktivních streamů, ale fyzicky jej zachová.

**Chyby a meze:** Nenastavuje sync flag/serverId/čas; 0 při absenci. DB chyby se propagují; podle skutečného schématu mohou zahrnovat integritu. DAO neposkytuje vlastní undo ani úklid souborů nebo ostatních tabulek.

**Volající a návaznosti:** MealsCatalogPage.

**Čas a souběh:** WHERE a statement vzniknou při volání; SQL dokončí asynchronní Future v kontextu DB/callera. Žádné vlastní hodiny nebo víceoperacní transakce. Metoda nečeká na serverové potvrzení a nevrací záznam o fyzickém provedení mimo lokální DB.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-ed6af34e9e384881"></a>
### `MealDao.deleteMeal.@where:1`

**ID:** `SYMBOL-ed6af34e9e384881` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:77`–`77`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.id.equals(id)`.

**Účel:** Sestaví filtr jídla určeného pro soft delete.

**Vstupy:** t je alias MealsTable; zachytí int id.

**Výsledek:** `Expression<bool>` t.id.equals(id).

**Postup:** Bez větvení.

**Vedlejší účinky:** Callback nezapisuje; následný vlastník nastaví isActive=false.

**Chyby a meze:** Neověřuje existenci řádku; počet změn vrací write.

**Volající a návaznosti:** where v MealDao.deleteMeal.

**Čas a souběh:** Synchronní tvorba filtru; tombstone zápis až write().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-cb96f03edc4476e6"></a>
### `MealDao.hardDeleteMeal`

**ID:** `SYMBOL-cb96f03edc4476e6` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:82`–`85`

```dart
Future<int> hardDeleteMeal(int id)
```

**Účel:** Fyzicky odstraní jídlo podle lokálního PK.

**Vstupy:** id.

**Výsledek:** Počet smazaných řádků.

**Postup:** DELETE WHERE id.

**Vedlejší účinky:** Trvalý lokální delete a invalidace.

**Chyby a meze:** Neověřuje potvrzení serveru; FK/DB chyby propaguje. DB chyby se propagují; podle skutečného schématu mohou zahrnovat integritu. DAO neposkytuje vlastní undo ani úklid souborů nebo ostatních tabulek.

**Volající a návaznosti:** Sync po potvrzeném/404 server delete; MealRestoreDecisionService.

**Čas a souběh:** WHERE a statement vzniknou při volání; SQL dokončí asynchronní Future v kontextu DB/callera. Žádné vlastní hodiny nebo víceoperacní transakce. Metoda nečeká na serverové potvrzení a nevrací záznam o fyzickém provedení mimo lokální DB.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-c1a2aec549ced7da"></a>
### `MealDao.hardDeleteMeal.@where:1`

**ID:** `SYMBOL-c1a2aec549ced7da` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:84`–`84`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.id.equals(id)`.

**Účel:** Sestaví filtr jídla určeného k fyzickému odstranění.

**Vstupy:** t je alias MealsTable; zachytí int id.

**Výsledek:** `Expression<bool>` t.id.equals(id).

**Postup:** Bez větvení.

**Vedlejší účinky:** Callback nemaže; pouze omezuje následné delete.go().

**Chyby a meze:** Neověřuje potvrzení serveru ani existenci; to je odpovědnost callera/vlastníka.

**Volající a návaznosti:** where v MealDao.hardDeleteMeal.

**Čas a souběh:** Synchronní tvorba filtru; fyzický delete až go().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-db3fb03304a764d3"></a>
### `MealDao.getDeletedWithServerId`

**ID:** `SYMBOL-db3fb03304a764d3` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:87`–`93`

```dart
Future<List<MealsTableData>> getDeletedWithServerId()
```

**Účel:** Načte neaktivní řádky s nenull serverId jako kandidáty synchronizačního DELETE; neověřuje skutečnou způsobilost serverového ID.

**Vstupy:** Bez parametrů. Podmínka serverId IS NOT NULL neodmítá 0 ani neověřuje kladnost identity; výběr není doklad existence serverového jídla.

**Výsledek:** Seznam isActive=false a serverId non-null.

**Postup:** Filtrovaný SELECT bez order/limit.

**Vedlejší účinky:** Čtení lokální DB.

**Chyby a meze:** Nezahrne lokálně smazané bez serverId; pořadí neurčeno. DB/otevírací/mapovací chyby se propagují jako neúspěch Future. get vrací seznam; pokud dotazu neodpovídá žádný řádek, je seznam prázdný. Tato metoda nepoužívá getSingleOrNull a nevrací null místo seznamu.

**Volající a návaznosti:** SyncService push mazání.

**Čas a souběh:** Volání get/getSingleOrNull zahájí asynchronní jednorázové čtení; Future dokončí až výsledek executorů a mapování. Snapshot není okamžitá synchronní návratová hodnota ani rezervace dat proti souběžnému zápisu. Žádné vlastní hodiny nebo opakované obnovování. Kde caller kombinuje kontrolu a zápis, musí potřebnou transakci řešit sám.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-a03b9623af925bce"></a>
### `MealDao.getDeletedWithServerId.@where:1`

**ID:** `SYMBOL-a03b9623af925bce` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:91`–`91`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.isActive.equals(false) & t.serverId.isNotNull()`.

**Účel:** Sestaví filtr lokálních tombstonů, které mají serverové ID pro synchronizační retry.

**Vstupy:** t je alias MealsTable; konstanta false, nic nezachycuje.

**Výsledek:** `Expression<bool>` AND z isActive=false a serverId IS NOT NULL.

**Postup:** Bez větvení; spojí dva predikáty.

**Vedlejší účinky:** Jen sestaví filtr; nic nemaže ani nesynchronizuje.

**Chyby a meze:** Neověřuje platnost serverId ani stav serveru. ServerId=0 není SQL NULL, proto jej tento predikát sám nevyřazuje.

**Volající a návaznosti:** where v MealDao.getDeletedWithServerId.

**Čas a souběh:** Synchronně při sestavení selectu; SQL až get().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-6da2a1d7b354339b"></a>
### `MealDao.deleteAll`

**ID:** `SYMBOL-6da2a1d7b354339b` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:95`–`97`

```dart
Future<void> deleteAll()
```

**Účel:** Smaže všechny řádky jídel.

**Vstupy:** Bez parametrů.

**Výsledek:** `Future<void>` umožní await dokončení nebo chyby. Vnitřní počet z delete.go() se v tomto rozhraní zahodí; nejde o synchronní void.

**Postup:** Neomezený DELETE.

**Vedlejší účinky:** Hromadný fyzický výmaz lokální tabulky.

**Chyby a meze:** Bez filtru, potvrzení či vlastní transakce; produkční caller nenalezen. DB chyby se propagují; podle skutečného schématu mohou zahrnovat integritu. DAO neposkytuje vlastní undo ani úklid souborů nebo ostatních tabulek.

**Volající a návaznosti:** Žádný přímý caller v mobile/lib.

**Čas a souběh:** WHERE a statement vzniknou při volání; SQL dokončí asynchronní Future v kontextu DB/callera. Žádné vlastní hodiny nebo víceoperacní transakce. Metoda nečeká na serverové potvrzení a nevrací záznam o fyzickém provedení mimo lokální DB.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-7b578c694cfd8895"></a>
### `MealDao.findByServerId`

**ID:** `SYMBOL-7b578c694cfd8895` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:99`–`105`

```dart
Future<MealsTableData?> findByServerId(int serverId)
```

**Účel:** Najde první lokální jídlo se serverovým ID.

**Vstupy:** serverId.

**Výsledek:** Řádek nebo null.

**Postup:** serverId=hodnota, LIMIT 1, getSingleOrNull.

**Vedlejší účinky:** SELECT.

**Chyby a meze:** Neomezuje isActive; při duplicitách bez ORDER je volba neurčená. DB/otevírací/mapovací chyby se propagují jako neúspěch Future. Samotný getSingleOrNull vrací null při prázdném výsledku, jinak list.single; DAO chybu netlumí na null.

**Volající a návaznosti:** Sync pull/lookup a historie; testy.

**Čas a souběh:** Volání get/getSingleOrNull zahájí asynchronní jednorázové čtení; Future dokončí až výsledek executorů a mapování. Snapshot není okamžitá synchronní návratová hodnota ani rezervace dat proti souběžnému zápisu. Žádné vlastní hodiny nebo opakované obnovování. Kde caller kombinuje kontrolu a zápis, musí potřebnou transakci řešit sám.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-1fe2f906d64607b5"></a>
### `MealDao.findByServerId.@where:1`

**ID:** `SYMBOL-1fe2f906d64607b5` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:102`–`102`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.serverId.equals(serverId)`.

**Účel:** Sestaví filtr jídla podle serverového ID.

**Vstupy:** t je alias MealsTable; zachytí int serverId.

**Výsledek:** `Expression<bool>` t.serverId.equals(serverId).

**Postup:** Bez větvení.

**Vedlejší účinky:** Jen vytvoří WHERE výraz.

**Chyby a meze:** Nullable serverId bez shody vypadne; limit(1) a null výsledek řeší vlastník.

**Volající a návaznosti:** where v MealDao.findByServerId.

**Čas a souběh:** Synchronní tvorba; SQL až getSingleOrNull().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-fc162046e73076b1"></a>
### `MealDao.updateByServerId`

**ID:** `SYMBOL-fc162046e73076b1` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:107`–`114`

```dart
Future<int> updateByServerId(int serverId, MealsTableCompanion companion)
```

**Účel:** Částečně aktualizuje všechna jídla se serverovým ID.

**Vstupy:** int serverId je serverové ID uložené v lokálním sloupci serverId. Není lokálním primárním klíčem; DAO je nepřevádí na jinou identitu. MealsTableCompanion zapisuje pouze present pole. Value.absent je vynecháno, zatímco Value(null) u nullable sloupce je explicitní zápis NULL; známá nula není absence.

**Výsledek:** `Future<int>` s počtem přímo zasažených řádků dle executorů. Nula není důkaz samotné absence: také prázdný companion končí knihovně 0 ještě před SQL.

**Postup:** UPDATE WHERE serverId, write. Drift validuje přítomné hodnoty, vezme companion.toColumns(true) a při prázdné mapě ihned dokončí 0. Jinak provede WHERE UPDATE z přítomných polí; nepřidává insert, čas ani normalizaci názvu.

**Vedlejší účinky:** Lokální UPDATE.

**Chyby a meze:** Bez LIMIT; případné duplicity změní všechny; absent/null rozlišuje companion. Otevírací, validační a SQL chyby nejsou catchovány; žádný řádek nebo prázdný patch nejsou výjimka samy o sobě.

**Volající a návaznosti:** Sync pull.

**Čas a souběh:** Filtr vznikne synchronně. write je asynchronní; neprázdný patch provede SQL v aktuálním transakčním kontextu, prázdný dokončí 0 bez statementu. DAO nemá vlastní hodiny, compare-and-set ani víceoperacní transakci; časová pole mění jen pokud je caller výslovně předá.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-fd5e08a0047d0631"></a>
### `MealDao.updateByServerId.@where:1`

**ID:** `SYMBOL-fd5e08a0047d0631` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:112`–`112`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.serverId.equals(serverId)`.

**Účel:** Sestaví filtr aktualizace jídel podle serverového ID.

**Vstupy:** t je alias MealsTable; zachytí int serverId.

**Výsledek:** `Expression<bool>` t.serverId.equals(serverId).

**Postup:** Bez větvení.

**Vedlejší účinky:** Callback nezapisuje; omezuje následný write.

**Chyby a meze:** Neobsahuje limit; při nekonzistentní duplicitě může vlastník změnit více řádků.

**Volající a návaznosti:** where v MealDao.updateByServerId.

**Čas a souběh:** Synchronní tvorba filtru; DB zápis až write().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-455fe3cca7b50893"></a>
### `MealDao.updateByLocalId`

**ID:** `SYMBOL-455fe3cca7b50893` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:116`–`123`

```dart
Future<int> updateByLocalId(int localId, MealsTableCompanion companion)
```

**Účel:** Částečně aktualizuje jídlo podle lokálního ID.

**Vstupy:** int localId je místní primární klíč sloupce id. Není serverovým ID; DAO je nepřevádí na jinou identitu. MealsTableCompanion zapisuje pouze present pole. Value.absent je vynecháno, zatímco Value(null) u nullable sloupce je explicitní zápis NULL; známá nula není absence.

**Výsledek:** `Future<int>` s počtem přímo zasažených řádků dle executorů. Nula není důkaz samotné absence: také prázdný companion končí knihovně 0 ještě před SQL.

**Postup:** UPDATE WHERE id, write. Drift validuje přítomné hodnoty, vezme companion.toColumns(true) a při prázdné mapě ihned dokončí 0. Jinak provede WHERE UPDATE z přítomných polí; nepřidává insert, čas ani normalizaci názvu.

**Vedlejší účinky:** Lokální UPDATE.

**Chyby a meze:** caller musí správně nastavit sync/tombstone pole. Otevírací, validační a SQL chyby nejsou catchovány; žádný řádek nebo prázdný patch nejsou výjimka samy o sobě.

**Volající a návaznosti:** SyncService a MealRestoreDecisionService; testy.

**Čas a souběh:** Filtr vznikne synchronně. write je asynchronní; neprázdný patch provede SQL v aktuálním transakčním kontextu, prázdný dokončí 0 bez statementu. DAO nemá vlastní hodiny, compare-and-set ani víceoperacní transakci; časová pole mění jen pokud je caller výslovně předá.

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

<a id="symbol-69374d9b87b0a5e0"></a>
### `MealDao.updateByLocalId.@where:1`

**ID:** `SYMBOL-69374d9b87b0a5e0` · **Zdroj:** `mobile/lib/data/local/dao/meal_dao.dart:121`–`121`

```dart
(t)
```

**Zdrojový výraz:** `(t) => t.id.equals(localId)`.

**Účel:** Sestaví filtr aktualizace jídla podle lokálního primárního klíče.

**Vstupy:** t je alias MealsTable; zachytí int localId.

**Výsledek:** `Expression<bool>` t.id.equals(localId).

**Postup:** Bez větvení.

**Vedlejší účinky:** Callback nezapisuje; pouze omezuje write(companion).

**Chyby a meze:** Neověřuje existenci; počet změn a DB chyby patří write.

**Volající a návaznosti:** where v MealDao.updateByLocalId.

**Čas a souběh:** Synchronní tvorba filtru; zápis až write().

**Ověření:** pouze čtení zdrojů, `NOT_EXECUTED`.

