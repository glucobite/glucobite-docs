# Místní schéma jídel a kategorií — reference 30 deklarací

[Reference](../README.md) · [Technický výklad schématu](../../technika/jidla-kategorie-schema.md) · [DAO a companion](jidelni-dao.md) · [Repository katalogu](katalog-jidel-repository.md) · [Katalog pro uživatele](../../uzivatel/potraviny-a-katalog.md)

Katalogová položka je opakovaně použitelná předloha jídla. Konkrétní snědené jídlo je samostatná událost. Následující dvě tabulkové deklarace určují místní strukturu katalogu a kategorií; neprovádějí zápis, synchronizaci ani výpočet dávky. Dvě třídy a jejich 28 getterů tvoří všech 30 vlastních jednotek: 26 sloupců a dva explicitní názvy tabulek.

Zdrojový výklad odpovídá úplně přečteným deklaracím `mobile/lib/data/local/tables/meals_table.dart` a `mobile/lib/data/local/tables/meal_categories_table.dart`. Drift DSL je předpis pro generovaný kontrakt, nikoli runtime CRUD rozhraní původní třídy. `IntColumn` a další sloupcové návratové typy níže jsou metadata, ne hodnota konkrétního řádku. Příklady jsou syntetické **NOT_EXECUTED**. Databáze, migrace ani generátor nebyly spuštěny.

## Obsah

- [`MealCategoriesTable`](#symbol-ff31d39171d16347).
- [`MealCategoriesTable.tableName`](#symbol-ad7a24d1592c3a92).
- [`MealCategoriesTable.id`](#symbol-870620b6bf9abdf6).
- [`MealCategoriesTable.serverId`](#symbol-39513d9f2c07b149).
- [`MealCategoriesTable.name`](#symbol-37d2288baf84920f).
- [`MealCategoriesTable.nameNormalized`](#symbol-43452eff584a3b15).
- [`MealCategoriesTable.color`](#symbol-62ecf60cd4810a7e).
- [`MealCategoriesTable.icon`](#symbol-fbc723733bfc295c).
- [`MealCategoriesTable.sortOrder`](#symbol-ba39a5184540c902).
- [`MealCategoriesTable.createdAtLocal`](#symbol-c4cb855c9e5bf3df).
- [`MealCategoriesTable.updatedAtLocal`](#symbol-57797d4cb26e6079).
- [`MealsTable`](#symbol-8b96156de45d337d).
- [`MealsTable.tableName`](#symbol-98d0c315979bc1b0).
- [`MealsTable.id`](#symbol-4a35687f8e1ba1e5).
- [`MealsTable.serverId`](#symbol-5f033e980a4459a9).
- [`MealsTable.name`](#symbol-aa38469019c1e907).
- [`MealsTable.categoryId`](#symbol-891bcb46ae0127f9).
- [`MealsTable.defaultPortionUnit`](#symbol-c01377b9ccb88713).
- [`MealsTable.defaultPortionValue`](#symbol-d296312f0687bc74).
- [`MealsTable.carbsGrams`](#symbol-be57ab90d8313536).
- [`MealsTable.isFavorite`](#symbol-babcf1bd4e1902b9).
- [`MealsTable.isActive`](#symbol-f0c62d05762bea38).
- [`MealsTable.createdAtLocal`](#symbol-bfda10259e3c924c).
- [`MealsTable.updatedAtLocal`](#symbol-6339ab52fc8e25ca).
- [`MealsTable.kcal`](#symbol-e4b93845b278a519).
- [`MealsTable.proteinG`](#symbol-55867b40e4b184b8).
- [`MealsTable.fatG`](#symbol-bfb2c24bba2c8f90).
- [`MealsTable.fiberG`](#symbol-f5fd712e4d8cd203).
- [`MealsTable.portionGrams`](#symbol-205b47e3cf2cb0e6).
- [`MealsTable.source`](#symbol-bdc70ae8476a7825).

<a id="symbol-ff31d39171d16347"></a>
### `MealCategoriesTable`

**ID:** `SYMBOL-ff31d39171d16347` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:3`–`16`.

```dart
class MealCategoriesTable extends Table {
```

**Účel:** Definuje místní kategorie katalogu jídel v Driftu.

**Vstupy:** Vlastní tableName a 9 sloupcových getterů; návaznost na AppDatabase a generovaný Drift kontrakt.

**Výsledek:** Deklarativní schéma tabulky `meal_categories`; samotná třída není datový řádek ani samostatná služba synchronizace.

**Postup a invarianty:** Kompozit vlastních getterů pro místní/serverovou identitu, název a předanou normalizaci, barvu, ikonu, pořadí a časy. Nemá příznak isActive ani vlastní mazací algoritmus.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Nedeklaruje další unikátní klíče, references/FK, owner/server scope nebo vlastní obsahové validátory. To je rozsah schématu, nikoli důkaz runtime vady. Generování a otevření databáze nebyly vykonány.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická kategorie Přílohy může být cílem místního categoryId jídla; tabulka ale sama nevytváří referenční omezení ani nemaže navázaná jídla.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-ad7a24d1592c3a92"></a>
### `MealCategoriesTable.tableName`

**ID:** `SYMBOL-ad7a24d1592c3a92` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:4`–`5`.

```dart
String get tableName => 'meal_categories';
```

**Účel:** Určuje explicitní SQL název tabulky.

**Vstupy:** Bez argumentů a závislosti na názvu uživatele, jídla nebo serveru.

**Výsledek:** Pevný řetězec `meal_categories` typu `String`, nikoli seznam řádků.

**Postup a invarianty:** Přímý návrat literálu `meal_categories` v override getteru; název se zde neodvozuje z classname, nepřekládá a nemění podle účtu.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Getter nemá vlastní chybovou větev nebo fallback; správnost tabulky v otevřené DB se tímto návratem neověřuje.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Pro `MealCategoriesTable` je deklarovaný název `meal_categories` i při změně zobrazovaného názvu syntetické kategorie na Večeře.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-870620b6bf9abdf6"></a>
### `MealCategoriesTable.id`

**ID:** `SYMBOL-870620b6bf9abdf6` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:7`–`7`.

```dart
IntColumn get id => integer().autoIncrement()();
```

**Účel:** Místní primární klíč kategorie.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `id`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `int`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. autoIncrement zároveň určuje místní primární klíč. Identita patří místní tabulce, nikoli serverId; autoIncrement deklaruje primární klíč.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická kategorie dostane místní id 3; odkaz jídla categoryId=3 míří na místní identitu, ne serverové číslo.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-39513d9f2c07b149"></a>
### `MealCategoriesTable.serverId`

**ID:** `SYMBOL-39513d9f2c07b149` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:8`–`8`.

```dart
IntColumn get serverId => integer().nullable()();
```

**Účel:** Volitelná serverová identita kategorie.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `server_id`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `int?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Bez UNIQUE, kladnostního CHECK a serverového scope; null není nula.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Dvě místní kategorie se stejným serverId tuto vlastní deklaraci UNIQUE neporušují, protože jej zde nedeklaruje; nejde o prokázaný DB incident.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-37d2288baf84920f"></a>
### `MealCategoriesTable.name`

**ID:** `SYMBOL-37d2288baf84920f` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:9`–`9`.

```dart
TextColumn get name => text()();
```

**Účel:** Zobrazovaný název kategorie.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `name`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `String`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez defaultu, neprázdnostního nebo jedinečnostního omezení; getter název nenormalizuje.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Kategorie s name=Snídaně potřebuje samostatné nameNormalized; název se zde sám nepřepočítá na jiný tvar.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-43452eff584a3b15"></a>
### `MealCategoriesTable.nameNormalized`

**ID:** `SYMBOL-43452eff584a3b15` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:10`–`10`.

```dart
TextColumn get nameNormalized => text()();
```

**Účel:** Předaný normalizovaný tvar názvu kategorie.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `name_normalized`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `String`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Název sloupce neprovádí lower-case, trim ani odstraňování diakritiky; žádné UNIQUE.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Při name=Snídaně a předaném nameNormalized=snidane se uloží dodaná hodnota; tabulka neodvodí normalizaci, pokud caller hodnotu vynechá.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-62ecf60cd4810a7e"></a>
### `MealCategoriesTable.color`

**ID:** `SYMBOL-62ecf60cd4810a7e` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:11`–`11`.

```dart
TextColumn get color => text().withDefault(const Constant('#888888'))();
```

**Účel:** Textový barevný údaj kategorie.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `color`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `String`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě: `"#888888"`. Default #888888; žádný formátový CHECK, parsování Color nebo měření kontrastu.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Při chybějící vložené color je default #888888; libovolný explicitní text zde není tímto getterem ověřen jako platná barva.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-fbc723733bfc295c"></a>
### `MealCategoriesTable.icon`

**ID:** `SYMBOL-fbc723733bfc295c` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:12`–`12`.

```dart
TextColumn get icon => text().withDefault(const Constant('🍽️'))();
```

**Účel:** Textový symbol kategorie.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `icon`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `String`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě: `"🍽️"`. Default 🍽️; neomezuje jediný znak, emoji nebo název assetu a sám ikonu nevykresluje.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Vynechaná icon má default 🍽️; explicitní jiný text je samostatná hodnota, nikoli výsledek systémového pickeru této tabulky.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-ba39a5184540c902"></a>
### `MealCategoriesTable.sortOrder`

**ID:** `SYMBOL-ba39a5184540c902` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:13`–`13`.

```dart
IntColumn get sortOrder => integer().withDefault(const Constant(0))();
```

**Účel:** Pořadí používané při řazení kategorií.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `sort_order`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `int`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě: `0`. Výchozí hodnota 0; není UNIQUE a getter nevytváří navazující řadu ani stabilní rozlišení shodných pořadí.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Dvě syntetické kategorie s vynechaným sortOrder obě mají deklarovanou výchozí hodnotu 0; schéma samo neurčuje, která bude při shodě první.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-c4cb855c9e5bf3df"></a>
### `MealCategoriesTable.createdAtLocal`

**ID:** `SYMBOL-c4cb855c9e5bf3df` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:14`–`14`.

```dart
DateTimeColumn get createdAtLocal => dateTime()();
```

**Účel:** Čas vytvoření kategorie dodaný zapisující vrstvou.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `created_at_local`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `DateTime`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez automatického now a převodu pásma; povinná nenulová hodnota není kontrola správného času.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický insert kategorie předá createdAtLocal výslovně; barva a ikona mají defaulty, tento čas je nemá.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-57797d4cb26e6079"></a>
### `MealCategoriesTable.updatedAtLocal`

**ID:** `SYMBOL-57797d4cb26e6079` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_categories_table.dart:15`–`15`.

```dart
DateTimeColumn get updatedAtLocal => dateTime()();
```

**Účel:** Čas změny kategorie dodaný zapisující vrstvou.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `updated_at_local`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `DateTime`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez on-update, monotónnosti a zámku; změna name jej sama z definice neaktualizuje.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealCategoryDao a MealRepositoryImpl: čtení, zápis, řazení a mapování kategorií.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Při konceptuální změně pouze name se updatedAtLocal neposune automaticky; caller musí nový čas přidat sám.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-8b96156de45d337d"></a>
### `MealsTable`

**ID:** `SYMBOL-8b96156de45d337d` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:3`–`34`.

```dart
class MealsTable extends Table {
```

**Účel:** Definuje místní katalogové předlohy jídel v Driftu.

**Vstupy:** Vlastní tableName a 17 sloupcových getterů; návaznost na AppDatabase a generovaný Drift kontrakt.

**Výsledek:** Deklarativní schéma tabulky `meals`; samotná třída není datový řádek ani samostatná služba synchronizace.

**Postup a invarianty:** Kompozit vlastních getterů pro místní/serverovou identitu, nullable místní kategorii, název, výchozí porci, nullable výživu, oblíbenost, aktivitu, časy a původ. Nepopisuje výskyt snědeného jídla.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Nedeklaruje další unikátní klíče, references/FK, owner/server scope nebo vlastní obsahové validátory. To je rozsah schématu, nikoli důkaz runtime vady. Generování a otevření databáze nebyly vykonány.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická položka Rýže je katalogovou předlohou s výchozí porcí; záznam jejího snědení patří do jiné tabulky událostí. Vytvoření deklarace samo nevloží ani jednu z těchto položek.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-98d0c315979bc1b0"></a>
### `MealsTable.tableName`

**ID:** `SYMBOL-98d0c315979bc1b0` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:4`–`5`.

```dart
String get tableName => 'meals';
```

**Účel:** Určuje explicitní SQL název tabulky.

**Vstupy:** Bez argumentů a závislosti na názvu uživatele, jídla nebo serveru.

**Výsledek:** Pevný řetězec `meals` typu `String`, nikoli seznam řádků.

**Postup a invarianty:** Přímý návrat literálu `meals` v override getteru; název se zde neodvozuje z classname, nepřekládá a nemění podle účtu.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Getter nemá vlastní chybovou větev nebo fallback; správnost tabulky v otevřené DB se tímto návratem neověřuje.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Pro `MealsTable` je deklarovaný název `meals` i při změně zobrazovaného názvu syntetického jídla na Těstoviny.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-4a35687f8e1ba1e5"></a>
### `MealsTable.id`

**ID:** `SYMBOL-4a35687f8e1ba1e5` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:7`–`7`.

```dart
IntColumn get id => integer().autoIncrement()();
```

**Účel:** Místní primární klíč katalogové položky.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `id`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `int`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. autoIncrement zároveň určuje místní primární klíč. Není totožný se serverId; autoIncrement zároveň deklaruje primární klíč. Kladnost vlastního explicitního ID tato deklarace zvlášť nekontroluje.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Při návrhu nového místního jídla je id vynechané: má být přidělen místní klíč; nejde o přidělení serverového ID.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-5f033e980a4459a9"></a>
### `MealsTable.serverId`

**ID:** `SYMBOL-5f033e980a4459a9` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:8`–`8`.

```dart
IntColumn get serverId => integer().nullable()();
```

**Účel:** Volitelná vazba na identitu položky na serveru.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `server_id`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `int?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. NULL značí nepřiřazeno; nula je odlišná hodnota. Sloupec nemá UNIQUE, CHECK kladnosti ani identifikátor konkrétního serveru.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický řádek má místní id 7 a serverId=null: existuje lokálně; serverId=0 by nebylo stejné jako null.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-aa38469019c1e907"></a>
### `MealsTable.name`

**ID:** `SYMBOL-aa38469019c1e907` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:9`–`9`.

```dart
TextColumn get name => text()();
```

**Účel:** Zobrazovaný název položky katalogu.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `name`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `String`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez defaultu, trim, minimální délky a UNIQUE; povinná nenulová hodnota sama nedokládá neprázdný nebo jedinečný název.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Dvě syntetické položky mohou mít stejný name Rýže; tato deklarace neobsahuje zákaz duplicity názvu.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-891bcb46ae0127f9"></a>
### `MealsTable.categoryId`

**ID:** `SYMBOL-891bcb46ae0127f9` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:10`–`10`.

```dart
IntColumn get categoryId => integer().nullable()();
```

**Účel:** Volitelné místní ID kategorie.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `category_id`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `int?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Pouze nullable integer, bez references nebo FK; není to serverové ID a sám getter nezaručuje existenci kategorie.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** categoryId=null označuje položku bez známé kategorie; ručně zadané 42 zde samo neprokazuje existenci kategorie 42.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-c01377b9ccb88713"></a>
### `MealsTable.defaultPortionUnit`

**ID:** `SYMBOL-c01377b9ccb88713` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:11`–`11`.

```dart
TextColumn get defaultPortionUnit => text().withDefault(const Constant('porce'))();
```

**Účel:** Jednotka výchozí porce položky.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `default_portion_unit`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `String`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě: `"porce"`. Default je porce při chybějící vložené hodnotě; žádný enum jednotek ani automatický převod na gramy.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Při vynechaném defaultPortionUnit je deklarovaný default porce; explicitní ks zůstává jinou jednotkou, nejde o přepočet.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-d296312f0687bc74"></a>
### `MealsTable.defaultPortionValue`

**ID:** `SYMBOL-d296312f0687bc74` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:12`–`12`.

```dart
RealColumn get defaultPortionValue => real().withDefault(const Constant(1.0))();
```

**Účel:** Množství výchozí porce v jednotce defaultPortionUnit.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `default_portion_value`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `double`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě: `1.0`. Výchozí hodnota je 1.0; deklarace nehlídá kladnost, konečnost nebo soulad s hmotností portionGrams.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Vynechané množství má výchozí hodnotu 1.0; explicitní 2.0 porce se zde samo nepřevádí na gramy ani na dávku.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-be57ab90d8313536"></a>
### `MealsTable.carbsGrams`

**ID:** `SYMBOL-be57ab90d8313536` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:13`–`13`.

```dart
RealColumn get carbsGrams => real().nullable()(); // M281: optional carbs
```

**Účel:** Sacharidy v gramech na výchozí porci.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `carbs_grams`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `double?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. NULL je neznámý obsah, 0 je známá nulová hodnota. Getter nedoplňuje hodnotu, nepřepočítává 100 g a nevypočítává bolus.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** carbsGrams=null a carbsGrams=0.0 jsou dva různé syntetické stavy; neznámý obsah nelze touto deklarací zaměnit za nulu.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-babcf1bd4e1902b9"></a>
### `MealsTable.isFavorite`

**ID:** `SYMBOL-babcf1bd4e1902b9` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:14`–`14`.

```dart
BoolColumn get isFavorite => boolean().withDefault(const Constant(false))();
```

**Účel:** Příznak oblíbené katalogové položky.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `is_favorite`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `bool`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě: `false`. Default false; příznak nezajišťuje aktivitu, pořadí ani síťovou synchronizaci.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Vynechané isFavorite má výchozí hodnotu false; položka s isFavorite=true a isActive=false přesto nesplňuje aktivní filtr oblíbených DAO.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-f0c62d05762bea38"></a>
### `MealsTable.isActive`

**ID:** `SYMBOL-f0c62d05762bea38` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:15`–`15`.

```dart
BoolColumn get isActive => boolean().withDefault(const Constant(true))();
```

**Účel:** Příznak aktivní položky místního katalogu.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `is_active`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `bool`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě: `true`. Default true; false není fyzické smazání. Soft-delete i serverové potvrzení řídí vyšší vrstvy.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Řádek s isActive=false zůstává v tabulce; běžný aktivní seznam DAO jej filtruje, přímý lookup podle ID tento filtr nemá.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-bfda10259e3c924c"></a>
### `MealsTable.createdAtLocal`

**ID:** `SYMBOL-bfda10259e3c924c` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:16`–`16`.

```dart
DateTimeColumn get createdAtLocal => dateTime()();
```

**Účel:** Čas vytvoření dodaný zapisující vrstvou.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `created_at_local`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `DateTime`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez now defaultu, kontroly pořadí časů a vlastního převodu pásma; název Local není konverze.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický insert musí předat createdAtLocal; čtení schématu ani nepřítomná hodnota nevytvoří dnešní čas.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-6339ab52fc8e25ca"></a>
### `MealsTable.updatedAtLocal`

**ID:** `SYMBOL-6339ab52fc8e25ca` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:17`–`17`.

```dart
DateTimeColumn get updatedAtLocal => dateTime()();
```

**Účel:** Čas poslední změny dodaný zapisující vrstvou.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `updated_at_local`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `DateTime`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez defaultu a automatického on-update; samotná změna jiného sloupce tento čas z deklarace neposune.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Při konceptuálním patchi pouze isFavorite zůstane updatedAtLocal beze změny, pokud ho caller zvlášť nepředá.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-e4b93845b278a519"></a>
### `MealsTable.kcal`

**ID:** `SYMBOL-e4b93845b278a519` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:23`–`23`.

```dart
RealColumn get kcal => real().nullable()();
```

**Účel:** Energetická hodnota v kcal na výchozí porci.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `kcal`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `double?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. NULL je neznámá energie, ne 0; nejde o kilojouly ani automatické odvození ze sacharidů, tuků a bílkovin.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** kcal=null při známých carbsGrams=20.0 zůstává neznámá energie; getter ji nedopočítá.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-55867b40e4b184b8"></a>
### `MealsTable.proteinG`

**ID:** `SYMBOL-55867b40e4b184b8` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:24`–`24`.

```dart
RealColumn get proteinG => real().nullable()();
```

**Účel:** Bílkoviny v gramech na výchozí porci.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `protein_g`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `double?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. NULL a 0 jsou různé; sloupec nemá vlastní výživovou kontrolu ani dávkovací algoritmus.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** proteinG=0.0 je známá nula; proteinG=null je neznámé množství bílkovin pro stejnou výchozí porci.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-bfb2c24bba2c8f90"></a>
### `MealsTable.fatG`

**ID:** `SYMBOL-bfb2c24bba2c8f90` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:25`–`25`.

```dart
RealColumn get fatG => real().nullable()();
```

**Účel:** Tuky v gramech na výchozí porci.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `fat_g`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `double?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Bez defaultu, odhadu a vlastní kontroly nezápornosti; komentář o makrech není léčebné doporučení.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** fatG=5.0 vyjadřuje 5 g na výchozí porci; změna této deklarované hodnoty sama neprovádí přepočet inzulinu.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-f5fd712e4d8cd203"></a>
### `MealsTable.fiberG`

**ID:** `SYMBOL-f5fd712e4d8cd203` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:26`–`26`.

```dart
RealColumn get fiberG => real().nullable()();
```

**Účel:** Vláknina v gramech na výchozí porci.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `fiber_g`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `double?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. NULL je neznámý obsah; getter sám vlákninu neodečítá od carbsGrams.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Při carbsGrams=20.0 a fiberG=3.0 zůstávají oba vstupy uloženými nezávislými údaji, nikoli zde vypočtenými 17 g sacharidů.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-205b47e3cf2cb0e6"></a>
### `MealsTable.portionGrams`

**ID:** `SYMBOL-205b47e3cf2cb0e6` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:28`–`29`.

```dart
RealColumn get portionGrams => real().nullable()();
```

**Účel:** Hmotnost výchozí porce v gramech, zejména pro ks nebo porce.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `portion_grams`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `double?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. NULL je neznámá hmotnost; žádná vazba nevynucuje rovnost s defaultPortionValue ani převod jednotky.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Položka s defaultPortionUnit=ks, defaultPortionValue=1.0 a portionGrams=null nemá tímto schématem dopočtenou hmotnost kusu.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

<a id="symbol-bdc70ae8476a7825"></a>
### `MealsTable.source`

**ID:** `SYMBOL-bdc70ae8476a7825` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meals_table.dart:31`–`33`.

```dart
TextColumn get source => text().nullable()();
```

**Účel:** Volitelný původ katalogové položky.

**Vstupy:** Getter nemá argumenty. Metadata vycházejí z deklarovaného builderu; hodnotu pro insert nebo patch dodává companion a zapisující vrstva.

**Výsledek:** Deklarace sloupce `source`; getter má zdrojový typ z uvedené signatury, typ hodnoty řádku je `String?`. Nevrací zde konkrétní hodnotu jídla.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Komentované hodnoty manual/import/barcode/food_db nejsou vynucený enum nebo CHECK. NULL značí neurčený/starší původ; getter nevykresluje značku importu.

**Vedlejší účinky:** Samotná deklarace nepřistupuje k DB, síti, času ani preferencím. Sestavení dotazu a skutečné zápisy patří DAO/generovanému kontraktu a callerům.

**Chyby a meze:** Deklarace sama nekontroluje obsah doménové hodnoty nad uvedenými omezeními. Nezachytává chyby následného SQL nebo mapování; původní DSL builder není runtime CRUD metoda.

**Volající a návaznosti:** AppDatabase: registrace a definice schématu; MealDao a MealRepositoryImpl: místní čtení, zápis a mapování katalogu.

**Čas a souběh:** Bez vlastního timeru, transakce, zámku či retry. Časová pole neobsahují now/on-update; souběh čtení/zápisů řeší vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** source=import je zdrojový štítek, source=null je neurčený původ; tato textová deklarace sama neodmítá ani jiný řetězec.

**Souvislosti:** [schéma, neznámé hodnoty a hranice zápisu](../../technika/jidla-kategorie-schema.md), [přesné chování companionů a DAO](../../technika/jidelni-dao.md).

