# Jídelní repozitář — reference všech 17 definic

[Reference](../README.md) · [Doménová smlouva a zápis](../../technika/jidelni-repozitar.md) · [Tabulka a DAO](../../technika/jidelni-udalosti-uloziste.md) · [Návod](../../uzivatel/jidlo-a-navrh.md)

Úplný současný kód tří vlastních souborů, přezkoumaný 24. října 2026: implementace 10 definic, abstraktní rozhraní 5 a entita 2. Každá má individuální účel, vstupy, výsledek, účinky, chyby a návaznosti. Všech 17 ID je původních; tři callbacky navíc nesou stálé funkční role.

**Rozsah důkazu:** přesná syntaxe a individuální čtení. Abstraktní deklarace není vykonaným algoritmem. Nové SQL/Drift, logovací, síťové či telefonní případy tomuto bloku připsány nejsou.

## Zdrojové otisky

| Soubor | SHA-256 |
|---|---|
| `mobile/lib/data/repositories/meal_event_repository_impl.dart` | `8ccbf1503b4feaf53f067f4a740b535acf668a3bbaa3a5af0c8a95fd3ade6c08` |
| `mobile/lib/domain/entities/meal_event_entity.dart` | `bd48319dbb627ab28a8658f4d8911844cddb8c1df3b41e056ab67616235b1a5e` |
| `mobile/lib/domain/repositories/meal_event_repository.dart` | `d28ece35ebd27d99feaed95ac357d47e5c6391b9414f7302892f15876cb397cc` |

## Obsah

- [`MealEventRepositoryImpl`](#symbol-c79346749d40a5a8).
- [`MealEventRepositoryImpl.new`](#symbol-4690a3f83a8f3d98).
- [`MealEventRepositoryImpl.watchRecent`](#symbol-85f6c2fe27b5216c).
- [`@event:mealEvent.mapRecentRowsToEntities`](#symbol-ffbf23f1872463e9).
- [`MealEventRepositoryImpl.watchByDateRange`](#symbol-bc9859aec3c32a33).
- [`@event:mealEvent.mapRangeRowsToEntities`](#symbol-73f50e4deb2ab96d).
- [`MealEventRepositoryImpl.getByLocalUuid`](#symbol-4c2924acdf2c6b54).
- [`MealEventRepositoryImpl.addMealEvent`](#symbol-bc50fb6beea111e3).
- [`@event:mealEvent.commitSnapshotEventAndCreateIntent`](#symbol-434fbfab39d80089).
- [`MealEventRepositoryImpl._fromRow`](#symbol-31f5fa37e6319aba).
- [`MealEventRepository`](#symbol-a85746e01c13656f).
- [`MealEventRepository.watchRecent`](#symbol-c28e8d88890e2705).
- [`MealEventRepository.watchByDateRange`](#symbol-9a7367c37c16b1c3).
- [`MealEventRepository.getByLocalUuid`](#symbol-313071ab6c4288a5).
- [`MealEventRepository.addMealEvent`](#symbol-9f34ec4e5abcf514).
- [`MealEventEntity`](#symbol-289127cbc9e40b67).
- [`MealEventEntity.new`](#symbol-dcdae6a0da6aeb40).

<a id="symbol-c79346749d40a5a8"></a>
### `MealEventRepositoryImpl`

**ID:** `SYMBOL-c79346749d40a5a8` · **Druh:** `class` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:11`.

```dart
class MealEventRepositoryImpl implements MealEventRepository
```

Propojuje doménové události s místním DAO a vytvořením trvalého záměru odeslání.

**Vstupy:** AppDatabase; doménové požadavky přes MealEventRepository.

**Výsledek:** Konkrétní implementace čtyř doménových metod a soukromého mapování.

**Postup a invarianty:** Čtené řádky převádí na entity. Vytvoření spojuje katalogový snapshot,insert události a enqueue create v jedné db.transaction. Po jejím dokončení může odděleně zaznamenat app událost meal_logged.

**Vedlejší účinky:** DB čtení/zápisy a případný AppEventLogger.

**Chyby a zotavení:** Nevykonává sám okamžitý sync ani obecnou validaci vstupů; není univerzální vrstvou všech jídelních zápisů v aplikaci.

**Volající a závislosti:** injection.dart vytvoří s AppDatabase a zaregistruje pod MealEventRepository; QuickAddCubit a DashboardBloc jej dostávají přes DI.

**Čas a souběh:** Lokální transakce a následný provozní log nejsou jeden společný commit. Skutečný SQL průchod zde nebyl proveden.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-4690a3f83a8f3d98"></a>
### `MealEventRepositoryImpl.new`

**ID:** `SYMBOL-4690a3f83a8f3d98` · **Druh:** `constructor` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:14`.

```dart
MealEventRepositoryImpl({required AppDatabase db}) : _db = db
```

Uloží databázi pro pozdější čtení a transakce.

**Vstupy:** required AppDatabase db.

**Výsledek:** Instance s final _db.

**Postup a invarianty:** Přiřadí referenci; neotevírá zde DB nebo stream.

**Vedlejší účinky:** Pouze paměť.

**Chyby a zotavení:** Bez vlastní kontroly účtu nebo dostupnosti databáze; chyby pozdějších metod nejsou výsledkem tohoto konstruktoru.

**Volající a závislosti:** injection.dart.

**Čas a souběh:** Databázi sdílí s ostatními DAO;nepřebírá její migrace nebo uzavření.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-85f6c2fe27b5216c"></a>
### `MealEventRepositoryImpl.watchRecent`

**ID:** `SYMBOL-85f6c2fe27b5216c` · **Druh:** `method` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:17`.

```dart
Stream<List<MealEventEntity>> watchRecent({int limit = 50})
```

Převede proud posledních viditelných DAO řádků na doménové entity.

**Vstupy:** int limit=50.

**Výsledek:** Stream<List\<MealEventEntity>>.

**Postup a invarianty:** Deleguje watchRecent(limit:limit) na mealEventDao a mapuje každý vydaný seznam přes _fromRow do nového List.

**Vedlejší účinky:** Založení navazujícího proudu nad místní DB, nikoli HTTP.

**Chyby a zotavení:** Nemá vlastní catch nebo další filtr; chyby proudů/mapování nepřevádí na prázdný seznam.

**Volající a závislosti:** DashboardBloc odebírá watchRecent(limit:50);mapovací callback mealEvent.mapRecentRowsToEntities.

**Čas a souběh:** Viditelnost,řazení a limit vlastní DAO; žádný nový datumový rozsah zde nepřidá.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-ffbf23f1872463e9"></a>
### `@event:mealEvent.mapRecentRowsToEntities`

**ID:** `SYMBOL-ffbf23f1872463e9` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:19`.

```dart
(rows)
```

Mapuje jednu vydanou dávku recent řádků na entity.

**Zdrojová vazba:** `MealEventRepositoryImpl.watchRecent.@map:1`; stabilní role `mealEvent.mapRecentRowsToEntities`.

**Vstupy:** List\<MealEventRow> rows.

**Výsledek:** Nový List\<MealEventEntity>.

**Postup a invarianty:** rows.map(_fromRow).toList;počet a pořadí ponechá podle zdroje.

**Vedlejší účinky:** Alokace entit a výsledného seznamu.

**Chyby a zotavení:** Nevynechává null,položky s chybou nebo smazané řádky dodatečně; platnost vstupní sady vlastní DAO.

**Volající a závislosti:** Stream.map ve watchRecent.

**Čas a souběh:** Stabilní role mealEvent.mapRecentRowsToEntities;jen převod snapshotu, bez přepočtu výživy.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-bc9859aec3c32a33"></a>
### `MealEventRepositoryImpl.watchByDateRange`

**ID:** `SYMBOL-bc9859aec3c32a33` · **Druh:** `method` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:24`.

```dart
Stream<List<MealEventEntity>> watchByDateRange({
    required DateTime from,
    required DateTime to,
    int limit = 100,
  })
```

Převede proud DAO událostí intervalu na doménovou sadu.

**Vstupy:** required DateTime from,to; int limit=100.

**Výsledek:** Stream<List\<MealEventEntity>>.

**Postup a invarianty:** Předá from/to/limit beze změny do DAO watchByDateRange a mapuje vydané řádky přes _fromRow. Netřídí ani nerozšiřuje interval znovu.

**Vedlejší účinky:** Odběr místního streamu,nikoli serverový request.

**Chyby a zotavení:** Bez lokální validace nebo catch; prázdné/chybové stavy nelze směšovat jen z návratového typu.

**Volající a závislosti:** Rozhraní MealEventRepository; callback mealEvent.mapRangeRowsToEntities. Dohledaný DashboardBloc používá recent odběr,nikoli tuto intervalovou variantu.

**Čas a souběh:** DAO meze jsou inkluzivní; doménová metoda nijak neořezává časy na kalendářní dny.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-73f50e4deb2ab96d"></a>
### `@event:mealEvent.mapRangeRowsToEntities`

**ID:** `SYMBOL-73f50e4deb2ab96d` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:31`.

```dart
(rows)
```

Převede jednu dávku intervalového proudu na entity.

**Zdrojová vazba:** `MealEventRepositoryImpl.watchByDateRange.@map:1`; stabilní role `mealEvent.mapRangeRowsToEntities`.

**Vstupy:** Seznam rows z DAO.

**Výsledek:** Nový List\<MealEventEntity>.

**Postup a invarianty:** Mapuje každou položku _fromRow, toList zachová pořadí i počet.

**Vedlejší účinky:** Pouze alokace datových objektů.

**Chyby a zotavení:** Žádný další filtr poznámky, účtu, jména nebo čerstvosti.

**Volající a závislosti:** Stream.map ve watchByDateRange.

**Čas a souběh:** Stabilní role mealEvent.mapRangeRowsToEntities;nevytváří další databázový snapshot.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-4c2924acdf2c6b54"></a>
### `MealEventRepositoryImpl.getByLocalUuid`

**ID:** `SYMBOL-4c2924acdf2c6b54` · **Druh:** `method` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:35`.

```dart
Future<MealEventEntity?> getByLocalUuid(String localUuid)
```

Dohledá místní řádek UUID a případně jej převede do domény.

**Vstupy:** String localUuid.

**Výsledek:** Future<MealEventEntity?>.

**Postup a invarianty:** Awaituje DAO getByLocalUuid. Null vrátí přímo, jinak vytvoří entity přes _fromRow. Nevyřazuje dodatečně isDeleted=true.

**Vedlejší účinky:** DB lookup a případná alokace.

**Chyby a zotavení:** Výjimku DAO nemění na null. Nalezená smazaná/sync čekající entita je stále platná odpověď na identitní otázku.

**Volající a závislosti:** Čtenáři MealEventRepository vyžadující konkrétní UUID.

**Čas a souběh:** Jeden aktuální výsledek; není to živý stream nebo záruka serverového stavu.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-bc50fb6beea111e3"></a>
### `MealEventRepositoryImpl.addMealEvent`

**ID:** `SYMBOL-bc50fb6beea111e3` · **Druh:** `method` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:41`.

```dart
Future<void> addMealEvent({
    required String localUuid,
    required int userId,
    required int mealId,
    required String mealNameSnapshot,
    String? categorySnapshot,
    required double portionValue,
    required String portionUnit,
    required DateTime eventTime,
    String? note,
  })
```

Atomicky předá místní vytvoření události a frontové operace a poté nabídne samostatný provozní log.

**Vstupy:** UUID,userId,katalogové mealId,název,kategorie,porce,jednotka,eventTime a note.

**Výsledek:** Future\<void> čekající na místní db.transaction;nečeká na další fire-and-forget log ani server.

**Postup a invarianty:** Zachytí jedno now pro oba místní časy. Awaituje transakční callback se snapshotem,insert a enqueue. Potom v try zkontroluje registraci AppEventLogger; pokud je, unawaited log meal_logged s meal_id,portion_value,portion_unit,has_note a event_time v UTC ISO.

**Vedlejší účinky:** Lokální událost a fronta;volitelně app_event_log mimo první transakci.

**Chyby a zotavení:** Chyba transakce se propaguje a do logovací části se nepřejde. Log je oddělený;aktuální AppEventLogger.log své async chyby sám zachytává. Repository nevaliduje kladnost porce, budoucí čas ani účetní generaci a nepřiděluje UUID za volajícího.

**Volající a závislosti:** QuickAddCubit.save po připravení snapshotu a kontrole opakovaného odeslání;přímý nutrition/quick food zápis může mít vlastní odlišnou cestu.

**Čas a souběh:** createdAt/updatedAt sdílí zachycené now,eventTime je argument. has_note používá isNotEmpty bez trim,na rozdíl od poznámkového filtru Deníku.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-434fbfab39d80089"></a>
### `@event:mealEvent.commitSnapshotEventAndCreateIntent`

**ID:** `SYMBOL-434fbfab39d80089` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:53`.

```dart
()
```

Spojí výživový snapshot,novou událost a záměr create do jedné místní transakce.

**Zdrojová vazba:** `MealEventRepositoryImpl.addMealEvent.@transaction:1`; stabilní role `mealEvent.commitSnapshotEventAndCreateIntent`.

**Vstupy:** Uzavřením zachycené argumenty addMealEvent a now;výsledek mealDao.getById(mealId).

**Výsledek:** Future\<void> pro _db.transaction.

**Postup a invarianty:** Načte katalogový řádek a zavolá původní snimekZKatalogu s porcí/jednotkou. InsertEvent předá identitu,vlastníka,snapshoty,časy a pět hodnot snímku;isDeleted a syncStatus nechá na výchozí deklaraci. Potom enqueue entityType meal_event,stejné UUID a operation create.

**Vedlejší účinky:** DAO čtení,insert a frontová položka v jedné transakční hranici volajícího.

**Chyby a zotavení:** Callback nemá catch. Selhání kteréhokoli awaitu propustí do transakční vrstvy;skutečný commit/rollback SQL zde nebyl vykonán. Chybějící/neslučitelný katalog neznamená automaticky 0 živin, příslušný helper vrací neznámý snapshot.

**Volající a závislosti:** Jediný db.transaction uvnitř addMealEvent.

**Čas a souběh:** Stabilní role mealEvent.commitSnapshotEventAndCreateIntent;pozdější provozní log není uvnitř tohoto callbacku.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-31f5fa37e6319aba"></a>
### `MealEventRepositoryImpl._fromRow`

**ID:** `SYMBOL-31f5fa37e6319aba` · **Druh:** `method` · **Umístění:** `mobile/lib/data/repositories/meal_event_repository_impl.dart:109`.

```dart
MealEventEntity _fromRow(MealEventRow row)
```

Přenese všech dvacet uložených polí řádku do doménové entity.

**Vstupy:** MealEventRow row.

**Výsledek:** MealEventEntity.

**Postup a invarianty:** Přímo předá identifikátory,vlastníka,katalog,název/kategorii,porci/jednotku,eventTime,note,isDeleted,syncStatus,createdAtLocal,updatedAtLocal a pět nutričních snapshotů. Žádné pole nepřepočítá ani nedoplňuje z dnešního katalogu.

**Vedlejší účinky:** Pouze alokace.

**Chyby a zotavení:** Nesanitizuje znovu živiny nebo časy,nepřekládá ID a nekontroluje účet. Zachová také tombstone a nullable hodnoty.

**Volající a závislosti:** Oba mapovací callbacky a getByLocalUuid.

**Čas a souběh:** Stejné časové a jednotkové hodnoty jako ve vstupním řádku;není to nový fyzický příjem nebo souhlas serveru.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-a85746e01c13656f"></a>
### `MealEventRepository`

**ID:** `SYMBOL-a85746e01c13656f` · **Druh:** `class` · **Umístění:** `mobile/lib/domain/repositories/meal_event_repository.dart:3`.

```dart
abstract class MealEventRepository
```

Vymezuje doménový přístup k jídelním událostem bez přímého zveřejnění Drift řádků.

**Vstupy:** Volání seznamů,lookupu UUID a vytvoření události.

**Výsledek:** Abstraktní rozhraní se čtyřmi metodami.

**Postup a invarianty:** Odděluje entity od konkrétního DAO. Nenabízí obecnou editaci, mazání, serverové hledání ani potvrzení odeslání; jiné cesty je řeší přímo jinými službami.

**Vedlejší účinky:** Samotná deklarace nic nevykonává.

**Chyby a zotavení:** Chyby a transakční záruky neurčuje tělem; skutečný kontrakt současné implementace je třeba číst samostatně.

**Volající a závislosti:** injection.dart registruje MealEventRepositoryImpl; používají QuickAddCubit a DashboardBloc.

**Čas a souběh:** Rozhraní neukládá stav,čekací frontu nebo vlastní životní cyklus.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-c28e8d88890e2705"></a>
### `MealEventRepository.watchRecent`

**ID:** `SYMBOL-c28e8d88890e2705` · **Druh:** `method` · **Umístění:** `mobile/lib/domain/repositories/meal_event_repository.dart:4`.

```dart
Stream<List<MealEventEntity>> watchRecent({int limit = 50})
```

Slibuje proud nejnovějších doménových jídelních událostí.

**Vstupy:** int limit=50.

**Výsledek:** Stream<List\<MealEventEntity>>.

**Postup a invarianty:** Abstraktní signatura; konkrétní filtr a řazení provádí implementace a DAO.

**Vedlejší účinky:** Žádné v deklaraci.

**Chyby a zotavení:** Sama neodchytává chyby a nedokládá síťové načtení.

**Volající a závislosti:** Implementuje MealEventRepositoryImpl.watchRecent; doménový odběratel může sledovat místní změny.

**Čas a souběh:** Proud má jiný životní cyklus než jednorázový Future; odhlášení odběru řídí vlastník subscription.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-9a7367c37c16b1c3"></a>
### `MealEventRepository.watchByDateRange`

**ID:** `SYMBOL-9a7367c37c16b1c3` · **Druh:** `method` · **Umístění:** `mobile/lib/domain/repositories/meal_event_repository.dart:6`.

```dart
Stream<List<MealEventEntity>> watchByDateRange({
    required DateTime from,
    required DateTime to,
    int limit = 100,
  })
```

Slibuje proud doménových událostí předaného intervalu.

**Vstupy:** required DateTime from,to a int limit=100.

**Výsledek:** Stream<List\<MealEventEntity>>.

**Postup a invarianty:** Pouze deklaruje vstupy a výstup; nepřevádí data na kalendářní dny a nemá vlastní query builder.

**Vedlejší účinky:** Žádné v rozhraní.

**Chyby a zotavení:** Pořadí mezí, limity a databázové chyby musí posoudit implementace/volající.

**Volající a závislosti:** MealEventRepositoryImpl.watchByDateRange. Dohledaný aktuální DashboardBloc používá jinou metodu watchRecent.

**Čas a souběh:** Konkrétní aktuální DAO zahrnuje obě meze; samotná abstraktní deklarace není samostatné vykonání tohoto pravidla.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-313071ab6c4288a5"></a>
### `MealEventRepository.getByLocalUuid`

**ID:** `SYMBOL-313071ab6c4288a5` · **Druh:** `method` · **Umístění:** `mobile/lib/domain/repositories/meal_event_repository.dart:12`.

```dart
Future<MealEventEntity?> getByLocalUuid(String localUuid)
```

Definuje jednorázové dohledání doménové události podle lokální identity.

**Vstupy:** String localUuid.

**Výsledek:** Future<MealEventEntity?>.

**Postup a invarianty:** Abstraktní metoda; null vyjadřuje chybějící výsledek, nikoli potvrzení serveru.

**Vedlejší účinky:** Žádné v deklaraci.

**Chyby a zotavení:** Rozhraní samo neříká, že smazaná událost je vyřazena; současné DAO ji do identitního lookupu zahrnuje.

**Volající a závislosti:** MealEventRepositoryImpl.getByLocalUuid; další doménoví čtenáři lokální identity.

**Čas a souběh:** Výsledek je jednorázový snapshot; další změny samy Future znovu nevydají.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-9f34ec4e5abcf514"></a>
### `MealEventRepository.addMealEvent`

**ID:** `SYMBOL-9f34ec4e5abcf514` · **Druh:** `method` · **Umístění:** `mobile/lib/domain/repositories/meal_event_repository.dart:14`.

```dart
Future<void> addMealEvent({
    required String localUuid,
    required int userId,
    required int mealId,
    required String mealNameSnapshot,
    String? categorySnapshot,
    required double portionValue,
    required String portionUnit,
    required DateTime eventTime,
    String? note,
  })
```

Definuje vytvoření konkrétního příjmu jídla v doménové vrstvě.

**Vstupy:** UUID, userId, místní katalogové mealId, snapshot názvu, porce/jednotka a eventTime;volitelně kategorie a poznámka.

**Výsledek:** Future\<void>;nemá návratový serverId nebo potvrzení HTTP.

**Postup a invarianty:** Abstraktní signatura neobsahuje přímé nutriční argumenty; současná implementace je odvozuje z katalogu uvnitř místní transakce.

**Vedlejší účinky:** Samotná deklarace nic neukládá.

**Chyby a zotavení:** Hodnota Future sama neslibuje dokončení serverové synchronizace,notifikace nebo fotografie.

**Volající a závislosti:** QuickAddCubit.save volá rozhraní; konkrétní data předává MealEventRepositoryImpl.addMealEvent.

**Čas a souběh:** eventTime je předaný okamžik příjmu,nikoli automaticky čas místního vytvoření.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-289127cbc9e40b67"></a>
### `MealEventEntity`

**ID:** `SYMBOL-289127cbc9e40b67` · **Druh:** `class` · **Umístění:** `mobile/lib/domain/entities/meal_event_entity.dart:1`.

```dart
class MealEventEntity
```

Přenáší doménovou podobu jedné uložené jídelní události.

**Vstupy:** Dvacet final polí včetně tří identit,vlastníka,katalogové identity,snapshotů, porce, časů, poznámky, tombstone a syncStatus.

**Výsledek:** Datový objekt bez databázových metod nebo serializátoru.

**Postup a invarianty:** Odděluje doménový kontrakt od generovaného MealEventRow. Pět nullable živin uchovává za snědenou porci;null není nula. Nevypočítává živiny,IOB ani návrh.

**Vedlejší účinky:** Pouze paměť.

**Chyby a zotavení:** Neobsahuje validaci, přepočet času,copyWith, toJson nebo vlastní porovnání hodnot; final pole nejsou důkazem synchronizace s DB.

**Volající a závislosti:** MealEventRepositoryImpl._fromRow vytváří; seznamy a přehledy ji čtou.

**Čas a souběh:** Jde o zachycenou hodnotu řádku v okamžiku mapování,ne o aktivní odběr všech jeho pozdějších změn.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).


<a id="symbol-dcdae6a0da6aeb40"></a>
### `MealEventEntity.new`

**ID:** `SYMBOL-dcdae6a0da6aeb40` · **Druh:** `constructor` · **Umístění:** `mobile/lib/domain/entities/meal_event_entity.dart:25`.

```dart
const MealEventEntity({
    required this.localId,
    required this.localUuid,
    this.serverId,
    required this.userId,
    required this.mealId,
    required this.mealNameSnapshot,
    this.categorySnapshot,
    required this.portionValue,
    required this.portionUnit,
    required this.eventTime,
    this.note,
    required this.isDeleted,
    required this.syncStatus,
    required this.createdAtLocal,
    required this.updatedAtLocal,
    this.nutritionCarbsG,
    this.nutritionKcal,
    this.nutritionProteinG,
    this.nutritionFatG,
    this.nutritionFiberG,
  })
```

Sestaví doménový nosič již připravených údajů události.

**Vstupy:** Povinné localId,localUuid,userId,mealId,mealNameSnapshot,portionValue,portionUnit,eventTime,isDeleted,syncStatus,createdAtLocal,updatedAtLocal;volitelné serverId,categorySnapshot,note a pět živin.

**Výsledek:** Const MealEventEntity.

**Postup a invarianty:** Argumenty přímo přiřadí do final polí bez odvození nebo normalizace.

**Vedlejší účinky:** Pouze alokace.

**Chyby a zotavení:** Nevaliduje kladnost porce,typ ID,logický soulad smazání a sync stavu nebo správné jednotky. Typová správnost není klinická platnost.

**Volající a závislosti:** MealEventRepositoryImpl._fromRow; případné přímé testovací/datové konstrukce.

**Čas a souběh:** Časy se nepřevádějí mezi místním pásmem a UTC; zůstávají předané hodnoty.

**Ověření:** individuální čtení přesného současného těla nebo abstraktní smlouvy a konkrétních vazeb. Žádný nový vykonaný databázový případ.

**Souvislosti:** [místní transakce, snapshot, fronta a oddělený provozní signál](../../technika/jidelni-repozitar.md).
