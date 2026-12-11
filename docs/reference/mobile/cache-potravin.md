# Reference místní cache potravin

[Reference](../README.md) · [Datový slovník a chování](../../technika/cache-potravin.md) · [Hledání](../../uzivatel/hledani-potravin.md)

30 vlastních symbolů: 11 v DAO a 19 v definici tabulky. 55 kontrol původního DAO na skutečném Driftu a Windows SQLite v paměti. Tabulkové DSL porovnáno s generovaným schématem; celý Android/SQLCipher a migrace nebyly spuštěny. Vlastník: mobil / úložiště. Platnost dle [matice vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/data/local/dao/food_cache_dao.dart`

<a id="symbol-8604219773d914d3"></a>
### `FoodCacheDao`

**ID:** `SYMBOL-8604219773d914d3` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:7`

```dart
class FoodCacheDao
```

Obsluhuje místní kopie veřejných potravin pro skener a textové hledání.

**Vstupy, výsledek, účinky a meze:** DatabaseAccessor nad AppDatabase používá generovaný getter publicFoodsCacheTable. Poskytuje jednorázové čtení podle kódu/názvu, zápis a nedávné položky. Nemá účet, synchronizační frontu, vlastní transakci, expiraci ani promazávání. Přes GetIt je registrovaná instance db.foodCacheDao. Původní DAO bylo vykonáno na skutečném Driftu s paměťovou syntetickou tabulkou.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-c69759ba06e48e1c"></a>
### `FoodCacheDao.new`

**ID:** `SYMBOL-c69759ba06e48e1c` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:11`

```dart
FoodCacheDao(super.db)
```

Připojí DAO k předané instanci databáze.

**Vstupy, výsledek, účinky a meze:** Konstruktor super.db předá AppDatabase nadřazenému DatabaseAccessor. Nevytváří nové spojení, nepřihlašuje účet a sám nevytváří tabulku. V testu dostal zmenšenou databázovou obálku.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-174f060bdc8b5b4d"></a>
### `FoodCacheDao.getByBarcode`

**ID:** `SYMBOL-174f060bdc8b5b4d` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:13`

```dart
Future<PublicFoodCacheRow?> getByBarcode(String barcode)
```

Načte nejvýše jeden řádek s přesným čárovým kódem.

**Vstupy, výsledek, účinky a meze:** SELECT s barcode.equals(barcode), LIMIT 1 a getSingleOrNull. Vrací nullable PublicFoodCacheRow; shoda není trimovaná ani kontrolovaná EAN součtem. Není zde časový filtr nebo ORDER BY. Při duplicitách výběr není smluvně určen, chyba DB se propouští.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-32bc50f2296319bf"></a>
### `FoodCacheDao.getByBarcode.@where:1`

**ID:** `SYMBOL-32bc50f2296319bf` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:16`

```dart
(t)
```

Vytvoří podmínku přesné rovnosti uloženého a zadaného kódu.

**Vstupy, výsledek, účinky a meze:** Vrací Drift výraz t.barcode.equals(barcode). Hodnota je vázaný parametr, nikoli vložený SQL text. Prázdný kód je platná hledaná hodnota; null sloupce se této řetězcové rovnosti nerovná.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-b38154b648dd8631"></a>
### `FoodCacheDao.searchByName`

**ID:** `SYMBOL-b38154b648dd8631` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:21`

```dart
Future<List<PublicFoodCacheRow>> searchByName(String query, {int limit = 15})
```

Vyhledá část názvu, českého názvu nebo značky.

**Vstupy, výsledek, účinky a meze:** LIKE %query% ve třech sloupcích spojených OR, ORDER BY confidence ASC, LIMIT default 15. Vrací Future<List\<PublicFoodCacheRow>> bez streamu. Dotaz netrimuje, nedělí na slova, neskládá diakritiku a neescapuje LIKE znaky %/_. Nemá kontrolu kladného limitu ani TTL; chyba se předá volajícímu. Mobilní stránka výslovně používá limit 10.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-8f8aa461f5a4928d"></a>
### `FoodCacheDao.searchByName.@where:1`

**ID:** `SYMBOL-8f8aa461f5a4928d` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:24`

```dart
(t)
```

Spojí tři možné textové shody v jeden filtr.

**Vstupy, výsledek, účinky a meze:** Používá name, nameCz a brand, každé s oboustranným wildcardem. Vzor je vázaný parametr, takže apostrof nemění SQL strukturu, ale % a _ zůstávají zástupné znaky vzoru. Chování velikosti písmen závisí na SQLite LIKE; zde není vlastní normalizace.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-92ebebb75be52c3a"></a>
### `FoodCacheDao.searchByName.@callback:1`

**ID:** `SYMBOL-92ebebb75be52c3a` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:26`

```dart
(t)
```

Seřadí místní výsledky vzestupně podle štítku confidence.

**Vstupy, výsledek, účinky a meze:** Vrací OrderingTerm.asc(t.confidence). Nejde o podobnost názvu, čas použití nebo číselnou pravděpodobnost. Pro shodné confidence neexistuje další stabilní řazení.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-3566c4c8f62f95aa"></a>
### `FoodCacheDao.upsert`

**ID:** `SYMBOL-3566c4c8f62f95aa` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:31`

```dart
Future<void> upsert(PublicFoodsCacheTableCompanion entry)
```

Aktualizuje nalezený kód, jinak vloží řádek s režimem insertOrReplace.

**Vstupy, výsledek, účinky a meze:** Čte entry.barcode.value. Při nenull kódu včetně prázdného řetězce await getByBarcode; existující řádek aktualizuje přes jeho localId a vrátí se. Jinak provede INSERT OR REPLACE. Nehledá podle name+source, přestože to tvrdí komentář. Bez localId a bez kódu opakování vytváří další řádek, protože schéma nemá přirozený unikátní klíč. U update se mění jen přítomná pole Companion; Value(null) maže nullable údaj, Value.absent jej zachová. Bez vlastní transakce či retry; chyby nepolyká.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-202f82c8646bda6e"></a>
### `FoodCacheDao.upsert.@where:1`

**ID:** `SYMBOL-202f82c8646bda6e` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:38`

```dart
(t)
```

Zaměří aktualizaci na lokální ID předchozího nálezu.

**Vstupy, výsledek, účinky a meze:** Podmínka t.localId.equals(existing.localId) se použije po lookupu podle kódu. Aktualizuje pouze jeden vybraný řádek, ne všechny případné duplicity kódu. Mezi lookupem a zápisem není v metodě vlastní zámek.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-576a3c6b1d8da58f"></a>
### `FoodCacheDao.getRecent`

**ID:** `SYMBOL-576a3c6b1d8da58f` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:47`

```dart
Future<List<PublicFoodCacheRow>> getRecent({int limit = 10})
```

Vrátí nejnověji uložené kopie pro sekci Nedávné.

**Vstupy, výsledek, účinky a meze:** Řadí cachedAt sestupně a používá LIMIT default 10. Nečte poslední jídlo ani počet použití; čtení samo cachedAt neposouvá. Nemá filtr stáří, kontrolu rozsahu limitu nebo druhý klíč pro shodný čas. Vrací jednorázový seznam, chyby DB se propouštějí.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-d91b1f02e055b6db"></a>
### `FoodCacheDao.getRecent.@callback:1`

**ID:** `SYMBOL-d91b1f02e055b6db` · **Umístění:** `mobile/lib/data/local/dao/food_cache_dao.dart:50`

```dart
(t)
```

Určí sestupné pořadí podle okamžiku uložení kopie.

**Vstupy, výsledek, účinky a meze:** Vrací OrderingTerm.desc(t.cachedAt). Při stejných časech není předepsáno pořadí. Používá getRecent; bez dalšího I/O.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

## Modul `mobile/lib/data/local/tables/public_foods_cache_table.dart`

<a id="symbol-dea998a3b238f9d5"></a>
### `PublicFoodsCacheTable`

**ID:** `SYMBOL-dea998a3b238f9d5` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:3`

```dart
class PublicFoodsCacheTable
```

Definuje sedmnáct sloupců místní cache veřejných potravin.

**Vstupy, výsledek, účinky a meze:** Drift Table s datovou třídou PublicFoodCacheRow a fyzickým názvem public_foods_cache. Jediný primární klíč localId; žádný userId, FK na účet, unikátní barcode nebo kombinace name/source. DSL porovnáno s použitým generovaným schématem. Runtime kontroly vykonávaly jeho generované sloupce, nikoli Flutter či všechny migrace aplikace.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-24d326b7ec820999"></a>
### `PublicFoodsCacheTable.tableName`

**ID:** `SYMBOL-24d326b7ec820999` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:6`

```dart
String get tableName
```

Určí fyzický název tabulky veřejných kopií.

**Vstupy, výsledek, účinky a meze:** Getter vrací public_foods_cache. Název používají generované dotazy, vytvoření ve schématu a výjimka z mazání zdravotních dat při přepnutí účtu. Bez osobního prefixu účtu.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-970b3413bd38a732"></a>
### `PublicFoodsCacheTable.localId`

**ID:** `SYMBOL-970b3413bd38a732` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:9`

```dart
IntColumn get localId
```

Přidělí řádku místní databázovou identitu.

**Vstupy, výsledek, účinky a meze:** INTEGER PRIMARY KEY AUTOINCREMENT, bez medicínské jednotky. Není serverové ID. Běžný insert bez explicitní hodnoty přiděluje nové číslo; shodný výslovně zadaný localId může v režimu insertOrReplace nahradit řádek.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-ede56d9516cce715"></a>
### `PublicFoodsCacheTable.serverId`

**ID:** `SYMBOL-ede56d9516cce715` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:10`

```dart
IntColumn get serverId
```

Uloží volitelné ID potraviny na serveru.

**Vstupy, výsledek, účinky a meze:** Nullable integer; bez FK, unikátního omezení či vlastní synchronizace. Neznámá identita je null. Upsert podle tohoto pole nehledá, a proto není lokálním deduplikačním klíčem.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-4ffd2803a0726693"></a>
### `PublicFoodsCacheTable.barcode`

**ID:** `SYMBOL-4ffd2803a0726693` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:11`

```dart
TextColumn get barcode
```

Uloží volitelný text čárového kódu.

**Vstupy, výsledek, účinky a meze:** Nullable text bez délkové, číselné či kontrolní validace a bez unikátního indexu. Null, prázdný řetězec a řetězec s mezerami jsou odlišné hodnoty. Úvodní nuly se zachovávají.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-37e90a1f8a768cde"></a>
### `PublicFoodsCacheTable.name`

**ID:** `SYMBOL-37e90a1f8a768cde` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:12`

```dart
TextColumn get name
```

Uloží povinný původní název potraviny.

**Vstupy, výsledek, účinky a meze:** Text NOT NULL; prázdný text ale schéma nezakazuje. Čte jej místní hledání a zpětné mapování PublicFood. Jednotky se na název nevztahují.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-22fab058e340cc2b"></a>
### `PublicFoodsCacheTable.nameCz`

**ID:** `SYMBOL-22fab058e340cc2b` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:13`

```dart
TextColumn get nameCz
```

Uloží volitelný český název.

**Vstupy, výsledek, účinky a meze:** Nullable text bez automatického překladu či normalizace. Hledá se v něm samostatným LIKE. Prázdný řetězec a null nejsou stejný stav při následném výběru zobrazovaného názvu.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-6e100f06ea3ac5d8"></a>
### `PublicFoodsCacheTable.brand`

**ID:** `SYMBOL-6e100f06ea3ac5d8` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:14`

```dart
TextColumn get brand
```

Uloží značku nebo výrobce jako volitelný text.

**Vstupy, výsledek, účinky a meze:** Nullable text; místní hledání jej zahrnuje do OR s názvy. Bez vazby na samostatný číselník a bez validačního zkrácení.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-6eedb557d906c383"></a>
### `PublicFoodsCacheTable.carbsPer100g`

**ID:** `SYMBOL-6eedb557d906c383` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:15`

```dart
RealColumn get carbsPer100g
```

Uloží sacharidy vztažené na 100 g potraviny.

**Vstupy, výsledek, účinky a meze:** Nullable REAL, jednotka g/100 g. Null znamená chybějící údaj, nula známou nulovou hodnotu. Tabulka nevyžaduje nezáporné číslo a neukládá příznak, zda zdroj započítal vlákninu. Žádný přepočet na porci.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-e0cf0089fd48df65"></a>
### `PublicFoodsCacheTable.fatPer100g`

**ID:** `SYMBOL-e0cf0089fd48df65` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:16`

```dart
RealColumn get fatPer100g
```

Uloží tuk vztažený na 100 g potraviny.

**Vstupy, výsledek, účinky a meze:** Nullable REAL v g/100 g; null se neinterpretuje jako nula. Schéma neprovádí výživovou kontrolu, součet maker ani výpočet energie.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-4c514ad9f495b929"></a>
### `PublicFoodsCacheTable.proteinPer100g`

**ID:** `SYMBOL-4c514ad9f495b929` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:17`

```dart
RealColumn get proteinPer100g
```

Uloží bílkoviny vztažené na 100 g potraviny.

**Vstupy, výsledek, účinky a meze:** Nullable REAL v g/100 g; bez normalizace či nezáporného CHECK. Význam pochází z mapování veřejné potraviny, ne z nezávislého měření telefonu.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-0260bb40c3c3cd40"></a>
### `PublicFoodsCacheTable.energyKcalPer100g`

**ID:** `SYMBOL-0260bb40c3c3cd40` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:18`

```dart
RealColumn get energyKcalPer100g
```

Uloží dodanou energii na 100 g v kilokaloriích.

**Vstupy, výsledek, účinky a meze:** Nullable REAL v kcal/100 g. Nezaměňuje kcal a kJ a nic nedopočítává z maker. Chybějící údaj zůstává null.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-1e5e028a6dc978f2"></a>
### `PublicFoodsCacheTable.servingSizeG`

**ID:** `SYMBOL-1e5e028a6dc978f2` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:19`

```dart
RealColumn get servingSizeG
```

Uloží volitelnou referenční hmotnost porce.

**Vstupy, výsledek, účinky a meze:** Nullable REAL v gramech. Nejde o hmotnost již snědeného jídla. Schéma nehlídá kladnost ani neskládá údaj z popisu; převod do skutečného záznamu provádí karta.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-be9cfc76295eed05"></a>
### `PublicFoodsCacheTable.servingDescription`

**ID:** `SYMBOL-be9cfc76295eed05` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:20`

```dart
TextColumn get servingDescription
```

Uloží textový popis referenční porce.

**Vstupy, výsledek, účinky a meze:** Nullable text, například syntetické jeden kus. Sám nevyvolává výpočet gramáže a nemusí obsahovat strojově převoditelnou jednotku.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-9e82098b1e2b3804"></a>
### `PublicFoodsCacheTable.source`

**ID:** `SYMBOL-9e82098b1e2b3804` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:21`

```dart
TextColumn get source
```

Uloží povinné označení původu výživových dat.

**Vstupy, výsledek, účinky a meze:** Text NOT NULL bez enum či CHECK. Lze tedy uložit i neznámý nebo prázdný zdroj. Upsert ho může přepsat u stejného kódu; tabulka z něj nevytváří vazbu na externí záznam.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-4ae550c4e2b3b369"></a>
### `PublicFoodsCacheTable.confidence`

**ID:** `SYMBOL-4ae550c4e2b3b369` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:22`

```dart
TextColumn get confidence
```

Uloží štítek důvěryhodnosti dodaný datovou cestou.

**Vstupy, výsledek, účinky a meze:** Text NOT NULL s defaultem C. Schéma nepovoluje pouze A/B/C, protože nemá enum omezení. Místní hledání řadí podle tohoto textu; zobrazení mapuje barvu samostatně. Není číselnou pravděpodobností ani klinickým ověřením.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-3300382c38bce916"></a>
### `PublicFoodsCacheTable.category`

**ID:** `SYMBOL-3300382c38bce916` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:23`

```dart
TextColumn get category
```

Uloží volitelnou kategorii veřejné potraviny.

**Vstupy, výsledek, účinky a meze:** Nullable text bez FK na osobní kategorie jídel. Samotné pole neprovádí překlad, zařazení receptu ani filtr v searchByName.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-94281a81117378f3"></a>
### `PublicFoodsCacheTable.cachedAt`

**ID:** `SYMBOL-94281a81117378f3` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:24`

```dart
DateTimeColumn get cachedAt
```

Uloží okamžik vzniku nebo aktualizace místní kopie.

**Vstupy, výsledek, účinky a meze:** DateTime NOT NULL s databázovým defaultem currentDateAndTime při insertu. Volající může dodat vlastní čas. Běžné čtení ani update bez tohoto přítomného pole jej neposune; potravinaDoCache čas výslovně předává. Není serverovým last_fetched_at a nemá vlastní TTL. Použitý generovaný SQLite nosič ukládal čas jako sekundy epochy.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

<a id="symbol-71d9f530f707e585"></a>
### `PublicFoodsCacheTable.fiberPer100g`

**ID:** `SYMBOL-71d9f530f707e585` · **Umístění:** `mobile/lib/data/local/tables/public_foods_cache_table.dart:26`

```dart
RealColumn get fiberPer100g
```

Uloží vlákninu na 100 g i do místní kopie.

**Vstupy, výsledek, účinky a meze:** Nullable REAL v g/100 g; neznámá hodnota je null, nikoli automatická nula. V aktuálním app_database je přidání sloupce součástí upgrade z verze nižší než 14. Není zde odečet vlákniny ze sacharidů ani výživová validace.

**Souvislosti:** [Místní cache](../../technika/cache-potravin.md), [mobilní hledání](../../technika/hledani-potravin-mobil.md), [mapování a sken](../../technika/skener-potravin.md).

