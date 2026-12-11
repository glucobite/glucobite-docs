# Jídelní události: reference 32 definic DAO a 22 definic tabulky

[Reference](../README.md) · [Identita, výběry a zápisy](../../technika/jidelni-udalosti-uloziste.md) · [Datový řadič Deníku](../../technika/denik-cubit.md) · [Návod](../../uzivatel/denik.md)

Všech 54 definic přesně dvou vlastních zdrojů má individuální výklad. Sedmnáct callbacků má stabilní jméno podle účelu, všechna původní ID z inventury zůstala zachována. Platnost čtení: 24. října 2026.

**Rozsah důkazu:** celý kód DAO a tabulky byl přečten, syntaxe prošla bez chyby a konkrétní volající byli prověřeni. Nové vykonané SQL, Drift, síťové nebo telefonní případy zde nejsou. Předchozí RAM DAO v testech řadiče není vykonání skutečné databázové vrstvy.

## Zdrojové otisky

| Zdroj | SHA-256 |
|---|---|
| `mobile/lib/data/local/dao/meal_event_dao.dart` | `590310666651a2a0b29af462a0f5743cc62984a60af0833aac5b49e516eb1e38` |
| `mobile/lib/data/local/tables/meal_events_table.dart` | `ad46fd0b60978c2c1c153140bb839a1c5c9a8eb900446995eb4b785b0196acfd` |

## Obsah

- [`MealEventDao`](#symbol-82a2af917fa17de3).
- [`MealEventDao.new`](#symbol-2ef798404687221f).
- [`MealEventDao.watchRecent`](#symbol-840ca73edb96b270).
- [`@event:mealEvent.watchRecentVisible`](#symbol-197f0b7578d9c667).
- [`@event:mealEvent.watchRecentNewest`](#symbol-fae141019a6b8e2a).
- [`MealEventDao.getRecent`](#symbol-7f0e469458e56205).
- [`@event:mealEvent.getRecentVisible`](#symbol-749919746a5c57fa).
- [`@event:mealEvent.getRecentNewest`](#symbol-39ebb0dc385239e3).
- [`MealEventDao.watchByDateRange`](#symbol-f2f86c8fd8032479).
- [`@event:mealEvent.watchByDateRangeVisibleInclusiveRange`](#symbol-0ba5a70ce66a85d0).
- [`@event:mealEvent.watchByDateRangeNewest`](#symbol-43438ecf361fba5a).
- [`MealEventDao.getByDateRange`](#symbol-56d451097e1472a4).
- [`@event:mealEvent.getByDateRangeVisibleInclusiveRange`](#symbol-115bb16b5cfa1e2b).
- [`@event:mealEvent.getByDateRangeNewest`](#symbol-9379512bc7735ba9).
- [`MealEventDao.getByLocalUuid`](#symbol-071b5c00f2aa1e5f).
- [`@event:mealEvent.identityUuid`](#symbol-3eabfc92acf72081).
- [`MealEventDao.findByServerId`](#symbol-176a7a44efcb4df3).
- [`@event:mealEvent.strictServerIdentity`](#symbol-ad9a16abb06d9ba2).
- [`MealEventDao.firstByServerId`](#symbol-4153fa03075db18c).
- [`@event:mealEvent.tolerantServerIdentity`](#symbol-958e6aece7e2a055).
- [`MealEventDao.insertEvent`](#symbol-753ce2e361ec5269).
- [`MealEventDao.updateEvent`](#symbol-62f2804269adc8a3).
- [`MealEventDao.updateFieldsByLocalId`](#symbol-19b05bd65264dbd9).
- [`@event:mealEvent.patchLocalIdentity`](#symbol-00093b33dbfb78c5).
- [`MealEventDao.markSynced`](#symbol-a7eb7f37d97ee678).
- [`@event:mealEvent.syncAckLocalIdentity`](#symbol-d3e6ba89ded8d776).
- [`MealEventDao.getPending`](#symbol-b80d157baf6bc570).
- [`@event:mealEvent.pendingStatus`](#symbol-0e4f252289e352a3).
- [`@event:mealEvent.pendingOldestCreated`](#symbol-612cc06bfad45b9a).
- [`MealEventDao.getUnsyncedWithoutServerId`](#symbol-fba2017dc5c4cf00).
- [`@event:mealEvent.orphanCandidate`](#symbol-4abde34b204ce357).
- [`@event:mealEvent.orphanOldestCreated`](#symbol-7e5027a3cbf26ce9).
- [`MealEventsTable`](#symbol-f1ccbbd2e91bd7c4).
- [`MealEventsTable.tableName`](#symbol-7f48376cde38d00b).
- [`MealEventsTable.localId`](#symbol-f24d7fad1d1eef96).
- [`MealEventsTable.localUuid`](#symbol-72c5f838beb0df02).
- [`MealEventsTable.serverId`](#symbol-65c9ab6905e89e7c).
- [`MealEventsTable.userId`](#symbol-d271054a770e1e63).
- [`MealEventsTable.mealId`](#symbol-a2cbbfebc965332a).
- [`MealEventsTable.mealNameSnapshot`](#symbol-2a32653474a1fb77).
- [`MealEventsTable.categorySnapshot`](#symbol-6a3fc1fb9932e415).
- [`MealEventsTable.portionValue`](#symbol-dd3292e233b8e378).
- [`MealEventsTable.portionUnit`](#symbol-5fe578855445a436).
- [`MealEventsTable.eventTime`](#symbol-68a5b62e75acf553).
- [`MealEventsTable.note`](#symbol-4f3a377b3be68b53).
- [`MealEventsTable.isDeleted`](#symbol-0e93e996bfe61d81).
- [`MealEventsTable.syncStatus`](#symbol-2fc98504b2322f9e).
- [`MealEventsTable.createdAtLocal`](#symbol-ecde371efa27957d).
- [`MealEventsTable.updatedAtLocal`](#symbol-ea515f8263decacf).
- [`MealEventsTable.nutritionCarbsG`](#symbol-d47d74837fbf0ec5).
- [`MealEventsTable.nutritionKcal`](#symbol-8431751e69b04e51).
- [`MealEventsTable.nutritionProteinG`](#symbol-a780320448c21a5d).
- [`MealEventsTable.nutritionFatG`](#symbol-cf38d53783231942).
- [`MealEventsTable.nutritionFiberG`](#symbol-e8971195e5360c55).

<a id="symbol-82a2af917fa17de3"></a>
### `MealEventDao`

**ID:** `SYMBOL-82a2af917fa17de3` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:8`.

```dart
class MealEventDao extends DatabaseAccessor<AppDatabase>
    with _$MealEventDaoMixin
```

Odděluje dotazy na jídelní události od katalogových receptů a vyšší synchronizace.

**Vstupy:** AppDatabase a generovaný přístup k mealEventsTable.

**Výsledek:** DAO s proudy, jednorázovými výběry a nízkoúrovňovými zápisy.

**Postup a invarianty:** Viditelné seznamy filtrují isDeleted=false. Identitní lookupy UUID/serverId tombstony naopak zahrnují. Zápisy pouze delegují Driftu; samy nevytvářejí frontu, připomínku nebo HTTP request.

**Vedlejší účinky:** Čtení/zápis DB a streamy při skutečném použití; v tomto bloku zdroj nebyl spuštěn.

**Chyby a zotavení:** Nemá místní catch, účetní parametr nebo WHERE userId. Izolace účtu závisí na vyšší vrstvě, ne na této třídě.

**Volající a závislosti:** MealEventRepositoryImpl, RecordHistoryCubit/Page, synchronizace, zápis rychlého jídla, výživová karta, detail výskytu a panel pozornosti.

**Čas a souběh:** Tyto metody samy netvoří jednu společnou transakci. Generovaný mixin a skutečné schema běžící DB jsou jiné vrstvy než deklarace zde.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-2ef798404687221f"></a>
### `MealEventDao.new`

**ID:** `SYMBOL-2ef798404687221f` · **Druh:** `constructor` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:10`.

```dart
MealEventDao(super.db)
```

Připojí DAO k dodané databázi.

**Vstupy:** AppDatabase db přes super parametr.

**Výsledek:** Nový DatabaseAccessor s generovaným mixinem.

**Postup a invarianty:** Předá db předkovi; neotevírá zde vlastní soubor, nespouští migraci ani úvodní dotaz.

**Vedlejší účinky:** Pouze inicializace přístupového objektu.

**Chyby a zotavení:** Výjimky předka neodchytává; nevytváří účetní izolaci nebo testovací DB.

**Volající a závislosti:** AppDatabase accessor a DI/volající nad databází.

**Čas a souběh:** DAO sdílí životní cyklus a executor dodané DB; nemá zde vlastní close.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-840ca73edb96b270"></a>
### `MealEventDao.watchRecent`

**ID:** `SYMBOL-840ca73edb96b270` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:12`.

```dart
Stream<List<MealEventRow>> watchRecent({int limit = 50})
```

Sleduje nejnovější viditelné jídelní události.

**Vstupy:** int limit s výchozí hodnotou 50; mealEventsTable.

**Výsledek:** Stream<List\<MealEventRow>>

**Postup a invarianty:** Požaduje isDeleted=false. Řadí sestupně podle eventTime a aplikuje předaný limit. Vrací .watch().

**Vedlejší účinky:** Databázový výběr; streamová verze předává změny odběrateli, nikoli síťové synchronizaci.

**Chyby a zotavení:** Žádná místní validace limitu či catch. Dotaz nevkládá WHERE userId. Shodné časy nemají druhý řadicí klíč.

**Volající a závislosti:** MealEventRepositoryImpl.watchRecent, který mapuje řádky na entity.

**Čas a souběh:** Jde o omezený výřez; prázdný výsledek sám neprokazuje úplnost serverové historie.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-197f0b7578d9c667"></a>
### `@event:mealEvent.watchRecentVisible`

**ID:** `SYMBOL-197f0b7578d9c667` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:14`.

```dart
(t)
```

Vyloučí smazané řádky z tohoto seznamu.

**Zdrojová vazba:** `MealEventDao.watchRecent.@where:1`; stabilní role `mealEvent.watchRecentVisible`.

**Vstupy:** Alias tabulky t;žádný další klinický vstup.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.isDeleted.equals(false).

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.watchRecent.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-fae141019a6b8e2a"></a>
### `@event:mealEvent.watchRecentNewest`

**ID:** `SYMBOL-fae141019a6b8e2a` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:15`.

```dart
(t)
```

Určí pořadí výsledků konkrétního výběru.

**Zdrojová vazba:** `MealEventDao.watchRecent.@callback:1`; stabilní role `mealEvent.watchRecentNewest`.

**Vstupy:** Alias tabulky t.

**Výsledek:** OrderingTerm.desc(t.eventTime).

**Postup a invarianty:** Předá sloupec eventTime do desc; další řadicí klíč nepřidá.

**Vedlejší účinky:** Pouze konstrukce řazení dotazu.

**Chyby a zotavení:** Nevytváří stabilní sekundární pořadí pro stejné časy; nerozlišuje účet.

**Volající a závislosti:** MealEventDao.watchRecent.

**Čas a souběh:** eventTime je čas příjmu; createdAtLocal je místní vytvoření. Tato dvě pořadí nejsou zaměnitelná.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-7f0e469458e56205"></a>
### `MealEventDao.getRecent`

**ID:** `SYMBOL-7f0e469458e56205` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:20`.

```dart
Future<List<MealEventRow>> getRecent({int limit = 50})
```

Jednorázově načte nejnovější viditelné události.

**Vstupy:** int limit s výchozí hodnotou 50; mealEventsTable.

**Výsledek:** Future<List\<MealEventRow>>

**Postup a invarianty:** Požaduje isDeleted=false. Řadí sestupně podle eventTime a aplikuje předaný limit. Vrací .get().

**Vedlejší účinky:** Databázový výběr; streamová verze předává změny odběrateli, nikoli síťové synchronizaci.

**Chyby a zotavení:** Žádná místní validace limitu či catch. Dotaz nevkládá WHERE userId. Shodné časy nemají druhý řadicí klíč.

**Volající a závislosti:** Volající požadující omezený snapshot; nejde o současný identitní helper synchronizace, který používá firstByServerId.

**Čas a souběh:** Jde o omezený výřez; prázdný výsledek sám neprokazuje úplnost serverové historie.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-749919746a5c57fa"></a>
### `@event:mealEvent.getRecentVisible`

**ID:** `SYMBOL-749919746a5c57fa` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:22`.

```dart
(t)
```

Vyloučí smazané řádky z tohoto seznamu.

**Zdrojová vazba:** `MealEventDao.getRecent.@where:1`; stabilní role `mealEvent.getRecentVisible`.

**Vstupy:** Alias tabulky t;žádný další klinický vstup.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.isDeleted.equals(false).

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.getRecent.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-39ebb0dc385239e3"></a>
### `@event:mealEvent.getRecentNewest`

**ID:** `SYMBOL-39ebb0dc385239e3` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:23`.

```dart
(t)
```

Určí pořadí výsledků konkrétního výběru.

**Zdrojová vazba:** `MealEventDao.getRecent.@callback:1`; stabilní role `mealEvent.getRecentNewest`.

**Vstupy:** Alias tabulky t.

**Výsledek:** OrderingTerm.desc(t.eventTime).

**Postup a invarianty:** Předá sloupec eventTime do desc; další řadicí klíč nepřidá.

**Vedlejší účinky:** Pouze konstrukce řazení dotazu.

**Chyby a zotavení:** Nevytváří stabilní sekundární pořadí pro stejné časy; nerozlišuje účet.

**Volající a závislosti:** MealEventDao.getRecent.

**Čas a souběh:** eventTime je čas příjmu; createdAtLocal je místní vytvoření. Tato dvě pořadí nejsou zaměnitelná.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-f2f86c8fd8032479"></a>
### `MealEventDao.watchByDateRange`

**ID:** `SYMBOL-f2f86c8fd8032479` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:28`.

```dart
Stream<List<MealEventRow>> watchByDateRange({
    required DateTime from,
    required DateTime to,
    int limit = 100,
  })
```

Sleduje viditelné události uvnitř předaného časového intervalu.

**Vstupy:** required from/to a int limit s výchozí hodnotou 100; mealEventsTable.

**Výsledek:** Stream<List\<MealEventRow>>

**Postup a invarianty:** Spojí isDeleted=false AND eventTime>=from AND eventTime<=to. Řadí sestupně podle eventTime a aplikuje předaný limit. Vrací .watch().

**Vedlejší účinky:** Databázový výběr; streamová verze předává změny odběrateli, nikoli síťové synchronizaci.

**Chyby a zotavení:** Žádná místní validace limitu či pořadí from/to, žádný catch. Dotaz nevkládá WHERE userId. Shodné časy nemají druhý řadicí klíč.

**Volající a závislosti:** MealEventRepositoryImpl.watchByDateRange mapuje řádky na entity; současný RecordHistoryCubit používá jednorázovou getByDateRange.

**Čas a souběh:** Včetně obou mezí původních předaných časů; datum se zde neořezává na dny. Jde o omezený výřez; prázdný výsledek sám neprokazuje úplnost serverové historie.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-0ba5a70ce66a85d0"></a>
### `@event:mealEvent.watchByDateRangeVisibleInclusiveRange`

**ID:** `SYMBOL-0ba5a70ce66a85d0` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:35`.

```dart
(t)
```

Spojí viditelnost a obě inkluzivní časové meze.

**Zdrojová vazba:** `MealEventDao.watchByDateRange.@where:1`; stabilní role `mealEvent.watchByDateRangeVisibleInclusiveRange`.

**Vstupy:** Alias tabulky t;zachycené argumenty nadřazené metody.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.isDeleted=false AND t.eventTime>=from AND t.eventTime<=to.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.watchByDateRange.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-43438ecf361fba5a"></a>
### `@event:mealEvent.watchByDateRangeNewest`

**ID:** `SYMBOL-43438ecf361fba5a` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:40`.

```dart
(t)
```

Určí pořadí výsledků konkrétního výběru.

**Zdrojová vazba:** `MealEventDao.watchByDateRange.@callback:1`; stabilní role `mealEvent.watchByDateRangeNewest`.

**Vstupy:** Alias tabulky t.

**Výsledek:** OrderingTerm.desc(t.eventTime).

**Postup a invarianty:** Předá sloupec eventTime do desc; další řadicí klíč nepřidá.

**Vedlejší účinky:** Pouze konstrukce řazení dotazu.

**Chyby a zotavení:** Nevytváří stabilní sekundární pořadí pro stejné časy; nerozlišuje účet.

**Volající a závislosti:** MealEventDao.watchByDateRange.

**Čas a souběh:** eventTime je čas příjmu; createdAtLocal je místní vytvoření. Tato dvě pořadí nejsou zaměnitelná.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-56d451097e1472a4"></a>
### `MealEventDao.getByDateRange`

**ID:** `SYMBOL-56d451097e1472a4` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:46`.

```dart
Future<List<MealEventRow>> getByDateRange({
    required DateTime from,
    required DateTime to,
    int limit = 500,
  })
```

Načte viditelné události období pro Deník, výběr vazby a detail výskytu.

**Vstupy:** required from/to a int limit s výchozí hodnotou 500; mealEventsTable.

**Výsledek:** Future<List\<MealEventRow>>

**Postup a invarianty:** Spojí isDeleted=false AND eventTime>=from AND eventTime<=to. Řadí sestupně podle eventTime a aplikuje předaný limit. Vrací .get().

**Vedlejší účinky:** Databázový výběr; streamová verze předává změny odběrateli, nikoli síťové synchronizaci.

**Chyby a zotavení:** Žádná místní validace limitu či pořadí from/to, žádný catch. Dotaz nevkládá WHERE userId. Shodné časy nemají druhý řadicí klíč.

**Volající a závislosti:** RecordHistoryCubit.loadData (500/5000), výběr jídla ±4h v Page a MealOccurrenceView.

**Čas a souběh:** Včetně obou mezí původních předaných časů; datum se zde neořezává na dny. Jde o omezený výřez; prázdný výsledek sám neprokazuje úplnost serverové historie.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-115bb16b5cfa1e2b"></a>
### `@event:mealEvent.getByDateRangeVisibleInclusiveRange`

**ID:** `SYMBOL-115bb16b5cfa1e2b` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:53`.

```dart
(t)
```

Spojí viditelnost a obě inkluzivní časové meze.

**Zdrojová vazba:** `MealEventDao.getByDateRange.@where:1`; stabilní role `mealEvent.getByDateRangeVisibleInclusiveRange`.

**Vstupy:** Alias tabulky t;zachycené argumenty nadřazené metody.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.isDeleted=false AND t.eventTime>=from AND t.eventTime<=to.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.getByDateRange.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-9379512bc7735ba9"></a>
### `@event:mealEvent.getByDateRangeNewest`

**ID:** `SYMBOL-9379512bc7735ba9` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:58`.

```dart
(t)
```

Určí pořadí výsledků konkrétního výběru.

**Zdrojová vazba:** `MealEventDao.getByDateRange.@callback:1`; stabilní role `mealEvent.getByDateRangeNewest`.

**Vstupy:** Alias tabulky t.

**Výsledek:** OrderingTerm.desc(t.eventTime).

**Postup a invarianty:** Předá sloupec eventTime do desc; další řadicí klíč nepřidá.

**Vedlejší účinky:** Pouze konstrukce řazení dotazu.

**Chyby a zotavení:** Nevytváří stabilní sekundární pořadí pro stejné časy; nerozlišuje účet.

**Volající a závislosti:** MealEventDao.getByDateRange.

**Čas a souběh:** eventTime je čas příjmu; createdAtLocal je místní vytvoření. Tato dvě pořadí nejsou zaměnitelná.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-071b5c00f2aa1e5f"></a>
### `MealEventDao.getByLocalUuid`

**ID:** `SYMBOL-071b5c00f2aa1e5f` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:63`.

```dart
Future<MealEventRow?> getByLocalUuid(String localUuid)
```

Dohledá událost podle lokálního idempotentního klíče včetně smazané.

**Vstupy:** String localUuid.

**Výsledek:** Future<MealEventRow?> přes getSingleOrNull.

**Postup a invarianty:** Vybere localUuid==argument, bez isDeleted filtru a bez limit 1. Deklarace tabulky označuje localUuid jako unique.

**Vedlejší účinky:** DB lookup.

**Chyby a zotavení:** Žádný místní catch;0 řádků vrací null, více výsledků podléhá přísné kardinalitě knihovny. Shoda UUID sama neznamená viditelnou/synchronizovanou událost.

**Volající a závislosti:** Repository, fronta a idempotentní párování SyncService, ruční vazba dávky, panel pozornosti.

**Čas a souběh:** Čte aktuální místní stav, ne historický snapshot z vytvoření frontové položky.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-3eabfc92acf72081"></a>
### `@event:mealEvent.identityUuid`

**ID:** `SYMBOL-3eabfc92acf72081` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:65`.

```dart
(t)
```

Vybere identitu pro tuto konkrétní čtecí nebo zapisovací operaci.

**Zdrojová vazba:** `MealEventDao.getByLocalUuid.@where:1`; stabilní role `mealEvent.identityUuid`.

**Vstupy:** Alias tabulky t;zachycené argumenty nadřazené metody.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.localUuid.equals(localUuid); bez isDeleted filtru.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.getByLocalUuid.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-176a7a44efcb4df3"></a>
### `MealEventDao.findByServerId`

**ID:** `SYMBOL-176a7a44efcb4df3` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:99`.

```dart
Future<MealEventRow?> findByServerId(int serverId)
```

Přísně ověří existenci místního řádku pro serverovou identitu.

**Vstupy:** int serverId.

**Výsledek:** Future<MealEventRow?>,0 → null, 1 → řádek, více → knihovní chyba.

**Postup a invarianty:** Where pouze serverId==argument a getSingleOrNull bez limitu; zahrnuje tombstony. Vyhledávání Deníku díky nenull výsledku znovu nevloží lokálně smazanou událost.

**Vedlejší účinky:** DB lookup bez změny dat.

**Chyby a zotavení:** Nezajišťuje SQL unikátní constraint serverId; pouze nepřekryje duplicitní výsledek. DAO výjimku neodchytává. Není to seznam viditelných jídel.

**Volající a závislosti:** RecordHistoryCubit._upsertSearchResult. Rozlišení 0/1/více ověřeno čtením nainstalovaného Drift 2.31.0, nikoli zdejší novou SQL zkouškou.

**Čas a souběh:** Existující tombstone je známá identita, ne důvod pro nový insert. Find+insert se zde nespojuje do atomické operace.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-ad9a16abb06d9ba2"></a>
### `@event:mealEvent.strictServerIdentity`

**ID:** `SYMBOL-ad9a16abb06d9ba2` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:101`.

```dart
(t)
```

Vybere identitu pro tuto konkrétní čtecí nebo zapisovací operaci.

**Zdrojová vazba:** `MealEventDao.findByServerId.@where:1`; stabilní role `mealEvent.strictServerIdentity`.

**Vstupy:** Alias tabulky t;zachycené argumenty nadřazené metody.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.serverId.equals(serverId); bez isDeleted filtru.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.findByServerId.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-4153fa03075db18c"></a>
### `MealEventDao.firstByServerId`

**ID:** `SYMBOL-4153fa03075db18c` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:116`.

```dart
Future<MealEventRow?> firstByServerId(int serverId)
```

Vrátí nejvýše jeden místní řádek serverového ID i při starších duplicitách.

**Vstupy:** int serverId.

**Výsledek:** Future<MealEventRow?>.

**Postup a invarianty:** Použije stejnou podmínku serverId jako findByServerId, ale přidá limit 1 před getSingleOrNull. IsDeleted nefiltruje ani tato větev.

**Vedlejší účinky:** DB lookup.

**Chyby a zotavení:** Limit řeší více výsledků, ne všechny možné databázové chyby. Staré komentářové nikdy nehází proto není úplný kontrakt. Neurčuje orderBy, tedy nevybírá výslovně nejnovější nebo nesmazaný duplikát.

**Volající a závislosti:** SyncService._findMealEventByServerId pro legacy i změnový upsert.

**Čas a souběh:** Toleruje existenci duplicit při lookupu, ale neodstraní je a nedoloží jejich původ.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-958e6aece7e2a055"></a>
### `@event:mealEvent.tolerantServerIdentity`

**ID:** `SYMBOL-958e6aece7e2a055` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:118`.

```dart
(t)
```

Vybere identitu pro tuto konkrétní čtecí nebo zapisovací operaci.

**Zdrojová vazba:** `MealEventDao.firstByServerId.@where:1`; stabilní role `mealEvent.tolerantServerIdentity`.

**Vstupy:** Alias tabulky t;zachycené argumenty nadřazené metody.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.serverId.equals(serverId); bez isDeleted filtru.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.firstByServerId.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-753ce2e361ec5269"></a>
### `MealEventDao.insertEvent`

**ID:** `SYMBOL-753ce2e361ec5269` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:123`.

```dart
Future<int> insertEvent(MealEventsTableCompanion entry)
```

Předá nový záznam k vložení do tabulky jídelních událostí.

**Vstupy:** MealEventsTableCompanion entry.

**Výsledek:** Future\<int> z into(table).insert(entry).

**Postup a invarianty:** Bez další úpravy předá companion Driftu. UUID, účet, snapshoty, validace a fronta jsou odpovědností volajícího a deklarace tabulky.

**Vedlejší účinky:** Jeden DB insert při vykonání.

**Chyby a zotavení:** Neodchytává chyby constraintů/executoru; neprovádí vlastní deduplikaci serverId, sync ani notifikaci.

**Volající a závislosti:** Repository v místní transakci, rychlé jídlo/výživová karta, serverové hledání a synchronizační upsert.

**Čas a souběh:** Úspěch tohoto Future potvrzuje jen lokální databázový krok, nikoli server nebo správnost fyzického příjmu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-62f2804269adc8a3"></a>
### `MealEventDao.updateEvent`

**ID:** `SYMBOL-62f2804269adc8a3` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:127`.

```dart
Future<bool> updateEvent(MealEventsTableCompanion entry)
```

Předá kompletní náhradní podobu již existujícího řádku do Drift update.replace.

**Vstupy:** MealEventsTableCompanion entry s identitou a požadovanými daty.

**Výsledek:** Future\<bool> z replace(entry).

**Postup a invarianty:** Použije update(table).replace(entry). Čtený Drift 2.31.0 určí WHERE z primárního klíče, validuje vložitelnou podobu, neaktualizuje samotný primární klíč a u nepředaných defaultovaných polí může dosadit default.

**Vedlejší účinky:** DB update; nevytváří nový řádek při nenalezeném primárním klíči.

**Chyby a zotavení:** Není INSERT OR REPLACE ani totéž co částečné write. Pole se nesmějí svévolně vynechávat jako by šlo o patch. Chyby validace/executoru propouští; bool vyjadřuje knihovní výsledek změněných řádků.

**Volající a závislosti:** SyncService._upsertMealEventFromServer předává údaje existujícího řádku.

**Čas a souběh:** DAO samo nechrání čekající místní editaci proti starší serverové verzi; příslušný guard a transakci musí zajistit vyšší sync cesta.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-19b05bd65264dbd9"></a>
### `MealEventDao.updateFieldsByLocalId`

**ID:** `SYMBOL-19b05bd65264dbd9` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:132`.

```dart
Future<int> updateFieldsByLocalId(
    int localId,
    MealEventsTableCompanion companion,
  )
```

Zapíše jen přítomná pole opravy podle místního primárního klíče.

**Vstupy:** int localId a MealEventsTableCompanion companion.

**Výsledek:** Future\<int> z write(companion).

**Postup a invarianty:** Update omezí localId==argument a předá write. Konkrétní čas, pending stav, porci nebo tombstone dodává volající; Value.absent a výslovná nullable hodnota mají odlišný účel.

**Vedlejší účinky:** DB update vybraného řádku.

**Chyby a zotavení:** Žádná validace porce/času ani automatické createdAt/updatedAt/syncStatus mimo companion. Nenalezený klíč a DB chyby vyhodnocuje knihovní vrstva a volající.

**Volající a závislosti:** Helper ulozitUpravuJidla v transakci s frontou; potvrzené mazání jídla v Page.

**Čas a souběh:** Není to univerzální účetní guard nebo atomická frontová operace sama o sobě.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-00093b33dbfb78c5"></a>
### `@event:mealEvent.patchLocalIdentity`

**ID:** `SYMBOL-00093b33dbfb78c5` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:137`.

```dart
(t)
```

Vybere identitu pro tuto konkrétní čtecí nebo zapisovací operaci.

**Zdrojová vazba:** `MealEventDao.updateFieldsByLocalId.@where:1`; stabilní role `mealEvent.patchLocalIdentity`.

**Vstupy:** Alias tabulky t;zachycené argumenty nadřazené metody.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.localId.equals(localId); bez isDeleted filtru.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.updateFieldsByLocalId.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-a7eb7f37d97ee678"></a>
### `MealEventDao.markSynced`

**ID:** `SYMBOL-a7eb7f37d97ee678` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:141`.

```dart
Future<int> markSynced({
    required String localUuid,
    required int serverId,
  })
```

Připojí serverové ID a označí lokální událost jako synced.

**Vstupy:** required localUuid a serverId.

**Výsledek:** Future\<int> po update.write.

**Postup a invarianty:** Where podle localUuid; nastaví serverId, syncStatus=synced a updatedAtLocal=now. Nevyžaduje isDeleted=false a nemění isDeleted.

**Vedlejší účinky:** DB zápis tří polí.

**Chyby a zotavení:** Nevytváří ani neověřuje skutečné serverové potvrzení. Správný okamžik volání musí zajistit nadřazený tok; neodstraňuje zde frontu nebo chybu.

**Volající a závislosti:** Volající, který již zná potvrzenou serverovou identitu; obecná pomocná metoda DAO, ne automatický krok každého insertu.

**Čas a souběh:** updatedAtLocal je čas místního označení, nikoli původní eventTime nebo serverové updated_at.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-d3e6ba89ded8d776"></a>
### `@event:mealEvent.syncAckLocalIdentity`

**ID:** `SYMBOL-d3e6ba89ded8d776` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:146`.

```dart
(t)
```

Vybere identitu pro tuto konkrétní čtecí nebo zapisovací operaci.

**Zdrojová vazba:** `MealEventDao.markSynced.@where:1`; stabilní role `mealEvent.syncAckLocalIdentity`.

**Vstupy:** Alias tabulky t;žádný další klinický vstup.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.localUuid.equals(localUuid); bez isDeleted filtru.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.markSynced.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-b80d157baf6bc570"></a>
### `MealEventDao.getPending`

**ID:** `SYMBOL-b80d157baf6bc570` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:156`.

```dart
Future<List<MealEventRow>> getPending()
```

Vybere nejstarší řádky označené pending.

**Vstupy:** Bez argumentů; pevný limit 100 a mealEventsTable.

**Výsledek:** Future<List\<MealEventRow>>

**Postup a invarianty:** Požaduje pouze syncStatus=pending; výslovně nevyřazuje isDeleted a nepožaduje serverId=null. Řadí vzestupně podle createdAtLocal a aplikuje pevný limit 100. Vrací .get().

**Vedlejší účinky:** Databázový výběr; streamová verze předává změny odběrateli, nikoli síťové synchronizaci.

**Chyby a zotavení:** Žádný vlastní catch ani WHERE userId. Limit nelze touto metodou přepsat argumentem. Shodné časy nemají druhý řadicí klíč.

**Volající a závislosti:** Pomocná pending cesta; obnovu osiřelých nových jídel provádí zvláštní getUnsyncedWithoutServerId.

**Čas a souběh:** Jde o omezený výřez; prázdný výsledek sám neprokazuje úplnost serverové historie.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-0e4f252289e352a3"></a>
### `@event:mealEvent.pendingStatus`

**ID:** `SYMBOL-0e4f252289e352a3` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:158`.

```dart
(t)
```

Vybere doslovný stav pending bez dalších podmínek.

**Zdrojová vazba:** `MealEventDao.getPending.@where:1`; stabilní role `mealEvent.pendingStatus`.

**Vstupy:** Alias tabulky t;žádný další klinický vstup.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.syncStatus.equals('pending'); není zde isDeleted ani serverId guard.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.getPending.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-612cc06bfad45b9a"></a>
### `@event:mealEvent.pendingOldestCreated`

**ID:** `SYMBOL-612cc06bfad45b9a` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:159`.

```dart
(t)
```

Určí pořadí výsledků konkrétního výběru.

**Zdrojová vazba:** `MealEventDao.getPending.@callback:1`; stabilní role `mealEvent.pendingOldestCreated`.

**Vstupy:** Alias tabulky t.

**Výsledek:** OrderingTerm.asc(t.createdAtLocal).

**Postup a invarianty:** Předá sloupec createdAtLocal do asc; další řadicí klíč nepřidá.

**Vedlejší účinky:** Pouze konstrukce řazení dotazu.

**Chyby a zotavení:** Nevytváří stabilní sekundární pořadí pro stejné časy; nerozlišuje účet.

**Volající a závislosti:** MealEventDao.getPending.

**Čas a souběh:** eventTime je čas příjmu; createdAtLocal je místní vytvoření. Tato dvě pořadí nejsou zaměnitelná.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-fba2017dc5c4cf00"></a>
### `MealEventDao.getUnsyncedWithoutServerId`

**ID:** `SYMBOL-fba2017dc5c4cf00` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:169`.

```dart
Future<List<MealEventRow>> getUnsyncedWithoutServerId({int limit = 200})
```

Vybere nové neodeslané aktivní události pro obnovu chybějících frontových položek.

**Vstupy:** int limit s výchozí hodnotou 200; mealEventsTable.

**Výsledek:** Future<List\<MealEventRow>>

**Postup a invarianty:** Spojí isDeleted=false AND serverId IS NULL AND syncStatus=pending. Řadí vzestupně podle createdAtLocal a aplikuje předaný limit. Vrací .get().

**Vedlejší účinky:** Databázový výběr; streamová verze předává změny odběrateli, nikoli síťové synchronizaci.

**Chyby a zotavení:** Žádná místní validace limitu či catch. Dotaz nevkládá WHERE userId. Shodné časy nemají druhý řadicí klíč.

**Volající a závislosti:** SyncService._pushMealEvents: vyšší vrstva navíc porovnává již existující položky fronty včetně zastavených.

**Čas a souběh:** Jde o omezený výřez; prázdný výsledek sám neprokazuje úplnost serverové historie.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-4abde34b204ce357"></a>
### `@event:mealEvent.orphanCandidate`

**ID:** `SYMBOL-4abde34b204ce357` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:172`.

```dart
(t)
```

Vybere podmínky nového neodeslaného aktivního kandidáta obnovy fronty.

**Zdrojová vazba:** `MealEventDao.getUnsyncedWithoutServerId.@where:1`; stabilní role `mealEvent.orphanCandidate`.

**Vstupy:** Alias tabulky t;zachycené argumenty nadřazené metody.

**Výsledek:** Drift booleovský výraz.

**Postup a invarianty:** t.isDeleted=false AND t.serverId IS NULL AND t.syncStatus='pending'. Samotný dotaz neověřuje, zda už ve frontě položka existuje.

**Vedlejší účinky:** Sám nic nevykoná; předá podmínku builderu dotazu.

**Chyby a zotavení:** Žádný vlastní catch, normalizace nebo účetní podmínka nad uvedený výraz.

**Volající a závislosti:** MealEventDao.getUnsyncedWithoutServerId.

**Čas a souběh:** Vyhodnocuje výraz proti tabulkovým sloupcům při sestavení dotazu; nejde o klientský filtr už staženého seznamu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-7e5027a3cbf26ce9"></a>
### `@event:mealEvent.orphanOldestCreated`

**ID:** `SYMBOL-7e5027a3cbf26ce9` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/meal_event_dao.dart:177`.

```dart
(t)
```

Určí pořadí výsledků konkrétního výběru.

**Zdrojová vazba:** `MealEventDao.getUnsyncedWithoutServerId.@callback:1`; stabilní role `mealEvent.orphanOldestCreated`.

**Vstupy:** Alias tabulky t.

**Výsledek:** OrderingTerm.asc(t.createdAtLocal).

**Postup a invarianty:** Předá sloupec createdAtLocal do asc; další řadicí klíč nepřidá.

**Vedlejší účinky:** Pouze konstrukce řazení dotazu.

**Chyby a zotavení:** Nevytváří stabilní sekundární pořadí pro stejné časy; nerozlišuje účet.

**Volající a závislosti:** MealEventDao.getUnsyncedWithoutServerId.

**Čas a souběh:** eventTime je čas příjmu; createdAtLocal je místní vytvoření. Tato dvě pořadí nejsou zaměnitelná.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-f1ccbbd2e91bd7c4"></a>
### `MealEventsTable`

**ID:** `SYMBOL-f1ccbbd2e91bd7c4` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:4`.

```dart
class MealEventsTable extends Table
```

Deklaruje místní uloženou událost jídla se snapshoty a stavem synchronizace.

**Vstupy:** Drift Table deklarace a generování AppDatabase.

**Výsledek:** Tabulka meal_events, generovaný řádek pojmenovaný MealEventRow.

**Postup a invarianty:** Odděluje lokální primární klíč, unikátní UUID a volitelné neunikátní serverId. Povinné příjmové údaje doplňují nullable poznámka/kategorie a pět nullable snapshotů výživy. Defaulty mají pouze isDeleted=false a syncStatus=pending.

**Vedlejší účinky:** Deklarace sama nevytváří skutečný soubor nebo migraci; to provádí AppDatabase.

**Chyby a zotavení:** Tento zdroj nepřidává cizí klíč mealId ani kontrolu kladnosti/klinických mezí. Existující zařízení může mít jiné schema, pokud migrace neproběhla; nic takového se zde neinspektovalo.

**Volající a závislosti:** MealEventDao, AppDatabase schemaVersion14 a vyšší zápisové/synchronizační cesty.

**Čas a souběh:** Snapshot má zachovat údaje z události, ne automaticky promítat každou pozdější změnu katalogového receptu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-7f48376cde38d00b"></a>
### `MealEventsTable.tableName`

**ID:** `SYMBOL-7f48376cde38d00b` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:6`.

```dart
String get tableName
```

Určí doslovný SQL název tabulky.

**Vstupy:** Žádný argument.

**Výsledek:** String meal_events.

**Postup a invarianty:** Vrátí pevný název místo spoléhání na odvozený název třídy.

**Vedlejší účinky:** Žádný dotaz.

**Chyby a zotavení:** Neověřuje existenci skutečné tabulky nebo migraci.

**Volající a závislosti:** Drift schema/generátor a databázové operace.

**Čas a souběh:** Název není název souboru DB ani cesta serverového endpointu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-f24d7fad1d1eef96"></a>
### `MealEventsTable.localId`

**ID:** `SYMBOL-f24d7fad1d1eef96` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:8`.

```dart
IntColumn get localId
```

Deklaruje místní primární identitu události.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** integer().autoIncrement()().

**Postup a invarianty:** Bez ručně dodaného defaultu; automatické přidělení místního klíče. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Lokální opravy a primární klíč update.replace; nezaměňovat se serverId.

**Čas a souběh:** Číslo klíče není čas ani pořadí serverových událostí.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-72c5f838beb0df02"></a>
### `MealEventsTable.localUuid`

**ID:** `SYMBOL-72c5f838beb0df02` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:9`.

```dart
TextColumn get localUuid
```

Deklaruje místní idempotentní identifikátor.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** text().unique()().

**Postup a invarianty:** Povinný unikátní text; UUID vytváří volající. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Fronta, připomínky, návrat ztracené odpovědi a lookup getByLocalUuid.

**Čas a souběh:** Opakované odeslání má navazovat na původní klíč, ne vytvářet nový při každém retry.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-65c9ab6905e89e7c"></a>
### `MealEventsTable.serverId`

**ID:** `SYMBOL-65c9ab6905e89e7c` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:10`.

```dart
IntColumn get serverId
```

Deklaruje volitelnou serverovou identitu.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** integer().nullable()().

**Postup a invarianty:** Bez unique constraintu v této deklaraci. Sloupec je nullable.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Párování změn, rozlišení insert/patch a strict/tolerant lookup.

**Čas a souběh:** Null zde znamená dosud neznámou identitu, ne prokazatelně neexistující událost na serveru.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-d271054a770e1e63"></a>
### `MealEventsTable.userId`

**ID:** `SYMBOL-d271054a770e1e63` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:11`.

```dart
IntColumn get userId
```

Deklaruje identitu vlastníka události.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** integer()().

**Postup a invarianty:** Bez defaultu nebo zdejšího FK/checku. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Volající ji dodává; DAO dotazy podle ní automaticky nefiltrují.

**Čas a souběh:** Izolaci účtu je nutné doložit ve vyšší vrstvě, ne z přítomnosti tohoto sloupce.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-a2cbbfebc965332a"></a>
### `MealEventsTable.mealId`

**ID:** `SYMBOL-a2cbbfebc965332a` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:12`.

```dart
IntColumn get mealId
```

Deklaruje místní odkaz na katalogové jídlo nebo jeho náhradní značku.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** integer()().

**Postup a invarianty:** Bez references nebo kontroly znaménka v tomto getteru. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Katalogová identita a serverový překlad; není to serverové ID jídelní události.

**Čas a souběh:** Serverové katalogové ID se nesmí bez překladu vydávat za lokální primární klíč.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-2a32653474a1fb77"></a>
### `MealEventsTable.mealNameSnapshot`

**ID:** `SYMBOL-2a32653474a1fb77` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:13`.

```dart
TextColumn get mealNameSnapshot
```

Deklaruje název jídla zachycený při události.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** text()().

**Postup a invarianty:** Povinný text bez zdejšího trim/délkové validace. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Název v Deníku, místní hledání a výskyty.

**Čas a souběh:** Pozdější přejmenování receptu samo nepřepisuje tento snapshot.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-6a3fc1fb9932e415"></a>
### `MealEventsTable.categorySnapshot`

**ID:** `SYMBOL-6a3fc1fb9932e415` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:14`.

```dart
TextColumn get categorySnapshot
```

Deklaruje volitelnou zachycenou kategorii.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** text().nullable()().

**Postup a invarianty:** Null je dovolený; bez odvození z katalogu v deklaraci. Sloupec je nullable.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Import a výklad příjmu podle uloženého snapshotu.

**Čas a souběh:** Nejde o živý join na současnou kategorii receptu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-dd3292e233b8e378"></a>
### `MealEventsTable.portionValue`

**ID:** `SYMBOL-dd3292e233b8e378` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:15`.

```dart
RealColumn get portionValue
```

Deklaruje zapsané množství porce.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** real()().

**Postup a invarianty:** Povinné číslo bez checku >0 v tomto getteru. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Zápis/opravný formulář a přepočet nutričního snapshotu.

**Čas a souběh:** Vhodnost porce a normalizaci čísla musí řešit konkrétní zapisovací cesta.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-5fe578855445a436"></a>
### `MealEventsTable.portionUnit`

**ID:** `SYMBOL-5fe578855445a436` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:16`.

```dart
TextColumn get portionUnit
```

Deklaruje uloženou jednotku porce.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** text()().

**Postup a invarianty:** Povinný text bez pevného enumu nebo defaultu. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Výživa a odeslání události; ks/g či vlastní jednotka mají různý význam.

**Čas a souběh:** Číslo porce nelze samo převádět mezi jednotkami bez podkladu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-68a5b62e75acf553"></a>
### `MealEventsTable.eventTime`

**ID:** `SYMBOL-68a5b62e75acf553` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:17`.

```dart
DateTimeColumn get eventTime
```

Deklaruje čas konkrétního příjmu.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** dateTime()().

**Postup a invarianty:** Povinný čas bez zdejší kontroly budoucnosti. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Časové rozsahy a řazení Deníku, vazby a připomínky.

**Čas a souběh:** Není to createdAtLocal ani čas posledního uploadu; převod z JSON vlastní zapisující vrstva.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-4f3a377b3be68b53"></a>
### `MealEventsTable.note`

**ID:** `SYMBOL-4f3a377b3be68b53` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:18`.

```dart
TextColumn get note
```

Deklaruje volitelnou poznámku události.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** text().nullable()().

**Postup a invarianty:** Null je odlišné od uloženého prázdného textu/mezer; getter je nenormalizuje. Sloupec je nullable.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Filtr Poznámka vyšší vrstvy používá trim a text v dlaždici.

**Čas a souběh:** Tabulka neprohledává text a nesynchronizuje sama jeho změnu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-0e93e996bfe61d81"></a>
### `MealEventsTable.isDeleted`

**ID:** `SYMBOL-0e93e996bfe61d81` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:19`.

```dart
BoolColumn get isDeleted
```

Deklaruje značku měkkého smazání.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** boolean().withDefault(const Constant(false))().

**Postup a invarianty:** Default false, ne fyzické odstranění řádku. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Viditelné seznamy vyřazují true; identitní lookupy jej záměrně zahrnou.

**Čas a souběh:** Tombstone brání vzkříšení lokálního odstranění, ale konkrétní odeslání/deletion kontrakt patří synchronizaci.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-2fc98504b2322f9e"></a>
### `MealEventsTable.syncStatus`

**ID:** `SYMBOL-2fc98504b2322f9e` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:21`.

```dart
TextColumn get syncStatus
```

Deklaruje místní pracovní stav odeslání.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** text().withDefault(const Constant('pending'))().

**Postup a invarianty:** Default pending; getter neomezuje hodnoty enumem. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Výběr pending, úpravy a zpracování fronty.

**Čas a souběh:** Doslovný synced sám není ověření serveru; správný stav nastavuje vyšší tok.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-ecde371efa27957d"></a>
### `MealEventsTable.createdAtLocal`

**ID:** `SYMBOL-ecde371efa27957d` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:23`.

```dart
DateTimeColumn get createdAtLocal
```

Deklaruje čas místního vytvoření řádku.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** dateTime()().

**Postup a invarianty:** Povinný čas, bez automatického now v getteru. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Vzestupné pořadí pending a kandidátů obnovy fronty.

**Čas a souběh:** Import starého příjmu může vytvořit čerstvý lokální řádek; createdAt není eventTime.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-ea515f8263decacf"></a>
### `MealEventsTable.updatedAtLocal`

**ID:** `SYMBOL-ea515f8263decacf` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:24`.

```dart
DateTimeColumn get updatedAtLocal
```

Deklaruje čas místní aktualizace.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** dateTime()().

**Postup a invarianty:** Povinný čas, getter sám nezřizuje update trigger. Sloupec je povinný.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Zápisové cesty a markSynced jej předávají podle konkrétní operace.

**Čas a souběh:** Nejde automaticky o serverové updated_at nebo důkaz, že se změnil původní čas příjmu.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-d47d74837fbf0ec5"></a>
### `MealEventsTable.nutritionCarbsG`

**ID:** `SYMBOL-d47d74837fbf0ec5` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:29`.

```dart
RealColumn get nutritionCarbsG
```

Deklaruje snapshot gramů sacharidů za snědenou porci.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** real().nullable()().

**Postup a invarianty:** Null=neznámé,0 může být známá hodnota; bez výpočtu v getteru. Sloupec je nullable.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Výživové souhrny, změna porce a synchronizace.

**Čas a souběh:** Uchovává se už přepočtená snědená porce, nikoli automaticky hodnota na 100 g.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-8431751e69b04e51"></a>
### `MealEventsTable.nutritionKcal`

**ID:** `SYMBOL-8431751e69b04e51` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:30`.

```dart
RealColumn get nutritionKcal
```

Deklaruje snapshot energie v kcal za snědenou porci.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** real().nullable()().

**Postup a invarianty:** Null=neznámé,nikoli nula; getter nepřevádí kJ. Sloupec je nullable.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Výživové souhrny a přepočet snapshotu.

**Čas a souběh:** Pozdější změna receptu se sem sama nepromítá.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-a780320448c21a5d"></a>
### `MealEventsTable.nutritionProteinG`

**ID:** `SYMBOL-a780320448c21a5d` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:31`.

```dart
RealColumn get nutritionProteinG
```

Deklaruje snapshot gramů bílkovin za snědenou porci.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** real().nullable()().

**Postup a invarianty:** Nullable reálné číslo; konečnost/nezápornost hlídá zapisující helper, ne tento getter. Sloupec je nullable.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Výživový přehled a zachování historie.

**Čas a souběh:** Nezaměňovat s katalogovou výchozí porcí nebo klinickým doporučením.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-cf38d53783231942"></a>
### `MealEventsTable.nutritionFatG`

**ID:** `SYMBOL-cf38d53783231942` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:32`.

```dart
RealColumn get nutritionFatG
```

Deklaruje snapshot gramů tuků za snědenou porci.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** real().nullable()().

**Postup a invarianty:** Nullable reálné číslo bez vlastního přepočtu. Sloupec je nullable.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Výživa, import a historie události.

**Čas a souběh:** Null nesmí být vydáváno za 0 g; 0 má jiný význam.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).


<a id="symbol-e8971195e5360c55"></a>
### `MealEventsTable.nutritionFiberG`

**ID:** `SYMBOL-e8971195e5360c55` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/meal_events_table.dart:33`.

```dart
RealColumn get nutritionFiberG
```

Deklaruje snapshot gramů vlákniny za snědenou porci.

**Vstupy:** Žádné argumenty; Drift builder při sestavování schematu.

**Výsledek:** real().nullable()().

**Postup a invarianty:** Nullable reálné číslo; není automaticky odečítáno od sacharidů. Sloupec je nullable.

**Vedlejší účinky:** Pouze deklarace sloupce; sama nezapisuje událost nebo síťovou operaci.

**Chyby a zotavení:** Tento getter nevaliduje celý obchodní kontrakt ani stav existujícího souboru DB. Konkrétní integrační chyby má řešit zapisující cesta a migrace.

**Volající a závislosti:** Výživový snapshot a souhrny.

**Čas a souběh:** Význam sacharidů a vlákniny musí zachovat zdroj dat; samotný sloupec neurčuje léčebný výpočet.

**Ověření:** individuální čtení tohoto těla, přesná syntaxe a prověření konkrétních návazností. Zde není nový vykonaný databázový případ.

**Souvislosti:** [identita, tombstone, indexy, zápisy a přesné výběry](../../technika/jidelni-udalosti-uloziste.md).

[Dalších 17 definic doménového repozitáře a entity](jidelni-repozitar.md) má vlastní referenci; nepřičítají se k výše uvedeným 54 definicím DAO a tabulky.
