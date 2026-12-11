# Repository osobního katalogu jídel — 16 zdrojových jednotek

[Reference](../README.md) · [Datový tok](../../technika/detail-jidla-repository-tok.md) · [DAO katalogu](jidelni-dao.md) · [Katalog pro uživatele](../../uzivatel/potraviny-a-katalog.md)

`MealRepositoryImpl` převádí lokální DAO řádky na doménové entity a zpřístupňuje streamy jídel a kategorií. Tento modul není repository výskytů jídel (`MealEventRepositoryImpl`) a nezakládá druhou identitu existujícího jídelního repozitáře událostí.

## Čtení a streamy

`watchMeals` předává nullable limit: `null` znamená, že DAO nepřidá strop. `watchByCategory` navíc předá lokální `categoryId`. `watchFavorites` má nenulový výchozí limit 50. Každá emise se mapuje na nový seznam `MealEntity`. `getById` vrací `null` při absenci řádku; `getCategories` je jednorázové čtení. Kategorie mají také živý stream.

Mapování jídla zachová lokální a serverové ID, název, kategorii, výchozí porci a jednotku, oblíbenost, nullable `carbsGrams`, `kcal`, `proteinG`, `fatG`, `fiberG`, `portionGrams` a `source`. Nullable nebo nulová výživa se zde nedopočítává ani neinterpretuje; pouze se přenese. Fotografie se v tomto repository vůbec nečtou ani nezapisují.

## Výchozí data

`seedIfEmpty` nejprve načte kategorie. Pokud existuje alespoň jedna, skončí bez zápisu. Jinak v jedné lokální transakci sekvenčně vloží seed kategorie, zapamatuje jejich lokální ID podle názvu a vloží seed jídla. Neznámá či chybějící kategorie jídla vede k nullable `categoryId`. Tato metoda neřeší sync příznaky ani síťové potvrzení. V `configureDependencies` je její dřívější volání výslovně zakomentované, takže aktivní startovní caller nebyl nalezen.

## Dosažitelnost a čas

`configureDependencies` vytvoří repository nad `AppDatabase` a registruje je jako singleton `MealRepository`. Quick Add odebírá stream všech jídel/kategorií a podle volby přepíná oblíbené nebo kategorii. Výchozí katalogový tok v `JidloSAiPage` vezme první emisi `watchMeals`. Streamové mapovací callbacky běží pro každou emisi; jednorázové metody čekají na DAO. Seed inserty jsou uvnitř transakce čekány po jednom.

## Syntetické příklady — NEPROVEDENO

- `watchMeals(limit: null)` by předal DAO nestropovaný požadavek; žádná databáze ani stream nebyly spuštěny.
- Řádek s `carbsGrams: null` by vytvořil entitu s `null`, nikoli s nulou; mapování nebylo vykonáno.
- Jedna existující kategorie by zabránila celému seedu, i kdyby tabulka jídel byla prázdná; transakce nebyla spuštěna.

`NOT_EXECUTED`: parser, aplikace, DB, síť, preference, fotografie ani skutečný katalog nebyly spuštěny.

## Přesné hranice čtení a výchozích dat

DAO streamy jídel vracejí aktivní záznamy, kategorie řadí podle `sortOrder`, jídla podle názvu. Repository zachová pořadí DAO, samo nefiltruje ani netřídí. `getById` používá lokální primární klíč a může vrátit i neaktivní jídlo; absence řádku je `null`, ne prázdná entita. Případná chyba DAO/transformace není nahrazena prázdným výsledkem.

Streamová metoda sestaví transformovaný stream; teprve odběr spouští čtení DAO. Její callback dostane celý seznam řádků jedné emise a synchronně vytvoří nový seznam entit. Nevyrábí další stream a není SQL predikátem. Kategorie a nullable výživa se kopírují bez přepočtu: `null` je neznámá hodnota, nula zůstane nulou. Do `MealEntity` se přenáší přesně 14 polí, do kategorie sedm; entity zde nepřenášejí příznak `isActive` a časová metadata řádku.

Kontrola prázdnosti kategorií leží před transakcí. Jedna existující kategorie zabrání celému seedu i při prázdných jídlech; dvě souběžná explicitní volání mohou před touto kontrolou závodit. Samotný transakční callback kontrolu už neopakuje. Aktuální statický seznam obsahuje šest kategorií a deset jídel; všech šestnáct insertů používá stejný `now`, čeká se na ně postupně a chyba ruší transakční skupinu. Chybějící nebo neznámý název kategorie dává `null`. Seed jídlům se nepředávají živiny ani `source`, takže je nelze vydávat za nutričně doplněný uživatelský katalog.

## Individuální reference pod zachovanými ID

<a id="symbol-d830ae241a05c346"></a>

### SYMBOL-d830ae241a05c346 — MealRepositoryImpl

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 8:128, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `class`. Nové spuštění: **NEPROVEDENO**.

```dart
class MealRepositoryImpl implements MealRepository
```

**Účel:** Lokální adaptér katalogu.

**Vstupy a zachycené hodnoty:** AppDatabase _db z konstruktoru.

**Výstup:** Implementace MealRepository.

**Postup a větve:** Samotná deklarace nic nenačítá; jednotlivé metody delegují DAO.

**Účinky:** Žádné samostatné I/O; instance drží odkaz na sdílenou DB.

**Chyby a meze:** Není vlastníkem DB ani synchronizačním klientem.

**Skuteční volající:** configureDependencies (injection 103–104) vytvoří instanci a registruje MealRepository.

**Čas a souběh:** Deklarace sama se nevykonává; životnost DB vlastní injekce.

Vlastní pole a konstanty, doplňkové deklarace:

| Pole | Typ / počáteční stav | Význam a čtení/zápis |
|---|---|---|
| `_db` (ř. 9) | `AppDatabase`; required constructor db, bez defaultu | Sdílená lokální databáze pro všechna DAO volání; final odkaz, repo ji nezavírá. constructor přiřadí, všechny repository metody čtou |

<a id="symbol-e74fbafd1d08670b"></a>

### SYMBOL-e74fbafd1d08670b — MealRepositoryImpl.new

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 11:11, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `constructor`. Nové spuštění: **NEPROVEDENO**.

```dart
MealRepositoryImpl({required AppDatabase db})
```

**Účel:** Uloží předanou databázi.

**Vstupy a zachycené hodnoty:** Povinný AppDatabase db.

**Výstup:** MealRepositoryImpl s _db=db.

**Postup a větve:** Synchronní konstrukce, bez seedování.

**Účinky:** Přiřadí _db, neotevírá ani neplní databázi.

**Chyby a meze:** Neotevírá ani nezavírá vlastní databázi.

**Skuteční volající:** configureDependencies (injection 103).

**Čas a souběh:** Synchronně při vytvoření singletonu.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `db` | `AppDatabase` | Povinná sdílená databáze; pouze se uloží do _db, vlastnictví zůstává injekci. |

<a id="symbol-839f591f2b386e1c"></a>

### SYMBOL-839f591f2b386e1c — MealRepositoryImpl.watchMeals

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 13:18, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Stream<List<MealEntity>> watchMeals({int? limit})
```

**Účel:** Sleduje aktivní katalog.

**Vstupy a zachycené hodnoty:** int? limit, null bez limitu DAO.

**Výstup:** Stream<List\<MealEntity>>.

**Postup a větve:** Vrací mapovaný DAO stream; SQL čtení odběrem, mapování každou emisí.

**Účinky:** Vzniká transformovaný stream; žádný vlastní zápis či síť.

**Chyby a meze:** Nejde o jednorázový Future ani serverový fetch. Chyby DAO nebo transformace se zde nezachycují ani nemění na prázdný seznam; limit se samostatně nevaliduje.

**Skuteční volající:** QuickAddCubit._subscribeToMeals/_updateMealStream; JidloSAiPage._katalogVychozi.

**Čas a souběh:** Sestavení streamu synchronní; DAO čte po odběru a při invalidacích; mapper zpracuje každou emisi.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `limit` | `int?` | Nepovinný, default null; DAO pak nepřidá limit. Není provedena vlastní validace záporných hodnot. |

<a id="symbol-40005bef4df60279"></a>

### SYMBOL-40005bef4df60279 — MealRepositoryImpl.watchMeals.@map:1

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 16:16, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
List<MealEntity> Function(List<MealsTableData> rows)
```

**Účel:** Převede emisi katalogu.

**Vstupy a zachycené hodnoty:** List\<MealsTableData> rows; zachytí this pro _mealFromRow.

**Výstup:** Nový List\<MealEntity>.

**Postup a větve:** Synchronní Stream.map callback pro každou emisi; vnitřní map materializuje toList.

**Účinky:** Alokuje výsledný seznam a entity; sám nevytváří další stream ani SQL.

**Chyby a meze:** Nemění řádky, nevrací bool SQL predikátu.

**Skuteční volající:** Stream.map v watchMeals; lexikálně patří watchMeals.

**Čas a souběh:** Synchronně pro každou datovou emisi, vnitřní Iterable.map se spotřebuje toList.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `rows` | `List<MealsTableData>` | Jedna datová emise DAO; každý řádek se převede _mealFromRow a výsledek se materializuje. |

<a id="symbol-20faac61fc60a509"></a>

### SYMBOL-20faac61fc60a509 — MealRepositoryImpl.watchByCategory

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 20:28, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Stream<List<MealEntity>> watchByCategory( int categoryId, { int? limit})
```

**Účel:** Sleduje kategorii.

**Vstupy a zachycené hodnoty:** int categoryId a int? limit.

**Výstup:** Stream<List\<MealEntity>>.

**Postup a větve:** Předá stejné argumenty mealDao.watchByCategory a připojí transformaci.

**Účinky:** Deleguje čtení filtrované kategorie, bez zápisů.

**Chyby a meze:** Neověřuje existenci kategorie. Chyby DAO nebo transformace se zde nezachycují ani nemění na prázdný seznam; limit se samostatně nevaliduje.

**Skuteční volající:** QuickAddCubit._updateMealStream při vybrané kategorii.

**Čas a souběh:** Stream se vrací ihned; emise přicházejí až odběrateli.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `categoryId` | `int` | Povinný poziční lokální klíč kategorie, předá se do rovnostního filtru DAO; není to serverId. |
| `limit` | `int?` | Nepovinný default null; stejné delegované limitování jako watchMeals. |

<a id="symbol-95d231064440994d"></a>

### SYMBOL-95d231064440994d — MealRepositoryImpl.watchByCategory.@map:1

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 27:27, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
List<MealEntity> Function(List<MealsTableData> rows)
```

**Účel:** Převede emisi kategorie.

**Vstupy a zachycené hodnoty:** List\<MealsTableData> rows; this._mealFromRow.

**Výstup:** Nový List\<MealEntity>.

**Postup a větve:** Při emisi upstream streamu synchronně materializuje všechny řádky.

**Účinky:** Nový seznam mapovaných entit; žádný nový DB dotaz v callbacku.

**Chyby a meze:** Callback kategorii nefiltruje sám.

**Skuteční volající:** Stream.map v watchByCategory; lexikálně patří watchByCategory.

**Čas a souběh:** Při každé datové emisi synchronně prochází všechny řádky.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `rows` | `List<MealsTableData>` | Jedna emise již DAO filtrované kategorie; callback kategorii znovu neověřuje. |

<a id="symbol-d1cb47651981f511"></a>

### SYMBOL-d1cb47651981f511 — MealRepositoryImpl.watchFavorites

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 30:35, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Stream<List<MealEntity>> watchFavorites({int limit = 50})
```

**Účel:** Sleduje oblíbená jídla.

**Vstupy a zachycené hodnoty:** int limit=50.

**Výstup:** Stream<List\<MealEntity>>.

**Postup a větve:** Delegace active+favorite DAO streamu s uvedeným limitem.

**Účinky:** DAO čtení oblíbených, bez zápisu favorite příznaku.

**Chyby a meze:** Padesát je výchozí omezení, ne celkový počet katalogu. Chyby DAO nebo transformace se zde nezachycují ani nemění na prázdný seznam; limit se samostatně nevaliduje.

**Skuteční volající:** QuickAddCubit._updateMealStream při showFavorites.

**Čas a souběh:** Ihned sestaví stream, data přijdou odběrem.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `limit` | `int` | Nepovinný default 50; na rozdíl od watchMeals nemůže být null a ve výchozí volbě ořízne oblíbené. |

<a id="symbol-1403e9318b211220"></a>

### SYMBOL-1403e9318b211220 — MealRepositoryImpl.watchFavorites.@map:1

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 34:34, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
List<MealEntity> Function(List<MealsTableData> rows)
```

**Účel:** Převede emisi oblíbených.

**Vstupy a zachycené hodnoty:** List\<MealsTableData> rows a this._mealFromRow.

**Výstup:** Nový List\<MealEntity>.

**Postup a větve:** Transformace každé upstream emise.

**Účinky:** Alokace entit/seznamu, bez vlastního streamu či SQL.

**Chyby a meze:** Neprovádí další favorite filtr.

**Skuteční volající:** Stream.map v watchFavorites; lexikálně patří watchFavorites.

**Čas a souběh:** Synchronně pro každou upstream datovou emisi.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `rows` | `List<MealsTableData>` | Jedna emise oblíbených, už filtrovaná a omezená DAO. |

<a id="symbol-dcae37db63aa66ee"></a>

### SYMBOL-dcae37db63aa66ee — MealRepositoryImpl.getById

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 37:41, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Future<MealEntity?> getById(int id)
```

**Účel:** Vyhledá lokální primární klíč.

**Vstupy a zachycené hodnoty:** int id.

**Výstup:** Future<MealEntity?>.

**Postup a větve:** Await mealDao.getById; null projde, jinak mapování.

**Účinky:** Jednorázové místní čtení bez zápisu, null není chyba.

**Chyby a meze:** DAO PK lookup není filtrován isActive; id není serverId.

**Skuteční volající:** Rozhraní MealRepository nabízí metodu; v cíleném scanu vlastních mobile/lib callerů nebylo nalezeno přímé užití této repository metody.

**Čas a souběh:** DAO Future se awaituje, teprve pak synchronní mapování nebo null.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `id` | `int` | Povinný lokální primární klíč jídla; neshoda vrací null, lookup zahrnuje i inactive záznam. |

<a id="symbol-4912aa63b8fd2302"></a>

### SYMBOL-4912aa63b8fd2302 — MealRepositoryImpl.watchCategories

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 43:48, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Stream<List<MealCategoryEntity>> watchCategories()
```

**Účel:** Sleduje kategorie.

**Vstupy a zachycené hodnoty:** Bez argumentů, _db.

**Výstup:** Stream<List\<MealCategoryEntity>>.

**Postup a větve:** Deleguje DAO watchAll, transformuje jednotlivé emise.

**Účinky:** Sledování kategorií, žádný nový zápis.

**Chyby a meze:** Pořadí a změny pocházejí z DAO. Chyby DAO nebo transformace se nezachycují ani nenahrazují prázdným seznamem.

**Skuteční volající:** QuickAddCubit._subscribeToCategories.

**Čas a souběh:** Sestavení streamu ihned; mapper reaguje na data po odběru.

<a id="symbol-92a9de1c2c641ab5"></a>

### SYMBOL-92a9de1c2c641ab5 — MealRepositoryImpl.watchCategories.@map:1

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 46:46, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
List<MealCategoryEntity> Function(List<MealCategoriesTableData> rows)
```

**Účel:** Převede emisi kategorií.

**Vstupy a zachycené hodnoty:** List\<MealCategoriesTableData> rows a this._categoryFromRow.

**Výstup:** Nový List\<MealCategoryEntity>.

**Postup a větve:** Stream.map callback synchronně materializuje výsledek.

**Účinky:** Alokuje seznam kategorií, nemění upstream stream ani DB.

**Chyby a meze:** Nemění DB ani pořadí.

**Skuteční volající:** Stream.map v watchCategories; lexikálně patří watchCategories.

**Čas a souběh:** Synchronně při každé datové emisi.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `rows` | `List<MealCategoriesTableData>` | Jedna emise všech kategorií v pořadí DAO, kopíruje se do entit. |

<a id="symbol-4e94812343657408"></a>

### SYMBOL-4e94812343657408 — MealRepositoryImpl.getCategories

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 50:54, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Future<List<MealCategoryEntity>> getCategories()
```

**Účel:** Jednorázově přečte kategorie.

**Vstupy a zachycené hodnoty:** Bez argumentů, _db.

**Výstup:** Future<List\<MealCategoryEntity>>.

**Postup a větve:** Await getAll, pak mapování řádků.

**Účinky:** Jednorázové čtení kategorií.

**Chyby a meze:** Nepřihlašuje dlouhodobý stream.

**Skuteční volající:** Rozhraní MealRepository nabízí metodu; přímý aktivní caller nebyl v cíleném scanu nalezen.

**Čas a souběh:** Await getAll, potom synchronní mapování; žádné další emise.

<a id="symbol-d2542499c4a563a4"></a>

### SYMBOL-d2542499c4a563a4 — MealRepositoryImpl.seedIfEmpty

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 56:99, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
Future<void> seedIfEmpty()
```

**Účel:** Podmíněně vloží ukázkový katalog.

**Vstupy a zachycené hodnoty:** Bez argumentů; SeedData.categories a meals.

**Výstup:** Future\<void>.

**Postup a větve:** Nejdřív getAll kategorií mimo transakci, při neprázdnu return; jinak await transaction.

**Účinky:** Podmíněné lokální zápisy; žádná síť ani startup provedení tímto auditem.

**Chyby a meze:** Startup caller je zakomentovaný; kontrola před transakcí není souběžně atomická.

**Skuteční volající:** Žádný nalezený aktivní caller; injection 118 je komentář.

**Čas a souběh:** Kontrola kategorií před transakcí, pak await transakce; inserty sekvenční.

<a id="symbol-b74b21a10c6989df"></a>

### SYMBOL-b74b21a10c6989df — MealRepositoryImpl.seedIfEmpty.@transaction:1

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 61:98, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `callback`. Nové spuštění: **NEPROVEDENO**.

```dart
Future<void> Function()
```

**Účel:** Vloží ukázkové kategorie a jídla uvnitř transakce, jejíž spuštění už schválila nadřazená kontrola prázdnosti.

**Vstupy a zachycené hodnoty:** Bez parametrů; zachytí _db, SeedData.

**Výstup:** Future\<void>.

**Postup a větve:** Jednou získá DateTime.now. Postupně vloží šest kategorií a zapamatuje jejich lokální ID podle názvu; potom deset jídel s přímým či null categoryId. Každý insert awaituje a používá společný createdAtLocal/updatedAtLocal. Makra ani source do seed jídel nepředává.

**Účinky:** Vkládá řádky v transakční skupině; při chybě rollback knihovny; žádný vlastní předběžný getAll.

**Chyby a meze:** Kontrola prázdnosti se odehrála ve vlastníkovi před transakcí; tento callback ji znovu neprovádí. Povinné klíče map ! a as mohou selhat. Výjimka z těla je důvodem rollbacku, při chybě neexistuje potvrzené dokončení seedu.

**Skuteční volající:** AppDatabase.transaction ve seedIfEmpty; lexikálně patří seedIfEmpty.

**Čas a souběh:** Asynchronní callback uvnitř transakce: jeden now, await 6 kategorií, pak await 10 jídel.

<a id="symbol-bc438f5ecfe339f7"></a>

### SYMBOL-bc438f5ecfe339f7 — MealRepositoryImpl._mealFromRow

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 101:116, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
MealEntity _mealFromRow(MealsTableData row)
```

**Účel:** Mapuje katalogový řádek.

**Vstupy a zachycené hodnoty:** MealsTableData row.

**Výstup:** MealEntity.

**Postup a větve:** Kopíruje přímo 14 polí: id, serverId, name, categoryId, defaultPortionUnit, defaultPortionValue, isFavorite, carbsGrams, kcal, proteinG, fatG, fiberG, portionGrams a source. Null i nula zůstávají rozlišeny; timestamps a isActive do entity nepatří.

**Účinky:** Nová MealEntity se 14 poli; bez změn řádku.

**Chyby a meze:** Žádný přepočet porce; entity neobsahuje isActive ani timestamps.

**Skuteční volající:** watchMeals/watchByCategory/watchFavorites (tear-off v Iterable.map), getById.

**Čas a souběh:** Synchronně pro každý řádek během toList nebo po getById await.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `row` | `MealsTableData` | Nenulový řádek; všech 14 entity polí se kopíruje přímo. Nullable živiny ani nula se nepřepočítají. |

<a id="symbol-e734a7edd92a8709"></a>

### SYMBOL-e734a7edd92a8709 — MealRepositoryImpl._categoryFromRow

Zdroj: `mobile/lib/data/repositories/meal_repository_impl.dart`, rozsah 118:127, SHA-256 `8740bf26f4d8995f31fe27a18415fc0a94ec570d7f3c7f77e3203d14acc89662`. Druh: `method`. Nové spuštění: **NEPROVEDENO**.

```dart
MealCategoryEntity _categoryFromRow(MealCategoriesTableData row)
```

**Účel:** Mapuje řádek kategorie.

**Vstupy a zachycené hodnoty:** MealCategoriesTableData row.

**Výstup:** MealCategoryEntity.

**Postup a větve:** Přímo kopíruje id, serverId, name, nameNormalized, color, icon a sortOrder. Neprovádí normalizaci ani třídění.

**Účinky:** Nová MealCategoryEntity se 7 poli; bez normalizace či I/O.

**Chyby a meze:** Nevytváří normalizovaný název, pouze jej přebírá.

**Skuteční volající:** watchCategories/getCategories (tear-off v Iterable.map).

**Čas a souběh:** Synchronně při materializaci výsledného seznamu.

Parametry tohoto kontraktu:

| Parametr | Typ | Význam |
|---|---|---|
| `row` | `MealCategoriesTableData` | Nenulový řádek; sedm entity polí se přebírá, nameNormalized se znovu nevyrábí. |

Související [technický tok](../../technika/detail-jidla-repository-tok.md) a [starší detail výskytu](detail-vyskytu-jidla-cgm-iob.md).

