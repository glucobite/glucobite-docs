# Léčba hypo: reference všech 33 definic DAO a 18 definic tabulky

[Reference](../README.md) · [Datový tok a potvrzení](../../technika/lecba-hypo-uloziste.md) · [Pravidla](../../medicina/lecba-hypo-ukladani.md) · [Návod](../../uzivatel/lecba-hypo.md)

Přezkum 24. října 2026 zahrnuje celý DAO a tabulku: 51 původních ID a 17 stabilních callbackových rolí. Samostatné vysvětlení níže nepředstírá, že každý getter nebo abstraktní okolí má novou vykonanou zkoušku.

44 nových případů vykonalo původní DAO nad skutečným Driftem a SQLite v nové paměťové DB. Přesné generované nosiče nepředstavují celou produkční databázi, šifrování, migrace, HTTP, účet nebo telefon. Původní sloupcové gettery mají statické ověření; generovaná tabulka je při běhu přepisuje.

Tři vynucené ACK scénáře nevolají obsahové porovnání. Níže uvedené vazby proto používají upřesněné skutečné definice, zatímco první výsledky a jejich SHA zůstávají zachované. Případy přímého volání mimo běžnou smlouvu jsou pojmenované a nejsou dokladem běžné produkční události.

## Zdrojové otisky

| Vlastní zdroj | SHA-256 |
|---|---|
| `mobile/lib/data/local/dao/rescue_event_dao.dart` | `a515220a0fad0112ac5bbc4c3e5cf4cc8aeb0de2f3c5532ec57e7d1544700573` |
| `mobile/lib/data/local/tables/rescue_events_table.dart` | `2ead77c9110b548145bfcc204d7e9afa12d5602a443292f7ad83dcd52e3384e7` |

## Obsah

- [`RescueEventDao`](#symbol-b76ba0e60323999d).
- [`RescueEventDao.new`](#symbol-5f0c1816687469e0).
- [`RescueEventDao.getByTimeRange`](#symbol-37990106ab69cf5a).
- [`@event:rescue.visibleInclusiveRange`](#symbol-355db42446a95445).
- [`@event:rescue.rangeNewest`](#symbol-e725b76c0dff15cb).
- [`RescueEventDao.getLatestSince`](#symbol-e2830cb1c1102540).
- [`@event:rescue.latestLowerBound`](#symbol-6e57d06834749572).
- [`@event:rescue.latestNewest`](#symbol-6487bdd60beb91c7).
- [`RescueEventDao.findByLocalId`](#symbol-39b43bdbfb437634).
- [`@event:rescue.localIdentityRead`](#symbol-eda2f8f753379692).
- [`RescueEventDao.findByServerId`](#symbol-25d3580c5bfe3580).
- [`@event:rescue.serverIdentityRead`](#symbol-877bcb1174e2a275).
- [`RescueEventDao.insertRescue`](#symbol-b8ba70f2e6cfede9).
- [`RescueEventDao.updateByLocalId`](#symbol-85e1443304973041).
- [`@event:rescue.localIdentityPatch`](#symbol-e2808a965dc4c221).
- [`RescueEventDao.updateByServerId`](#symbol-9b53f038e4896318).
- [`@event:rescue.serverIdentityPatch`](#symbol-dbb7fa47b8963d6c).
- [`RescueEventDao.potvrditOdeslaniPokudNezmeneno`](#symbol-53aca20dd5e2e859).
- [`@event:rescue.ackTransaction`](#symbol-debb0a7667c9d0c9).
- [`@event:rescue.attachServerIdOnlyWhenMissing`](#symbol-dbc85d15d2a92a8a).
- [`@event:rescue.confirmMatchingSnapshot`](#symbol-86f134db1d118793).
- [`@event:rescue.keepPendingCorrection`](#symbol-b1a9e83b0e8ec3a1).
- [`RescueEventDao._stejnyObsah`](#symbol-35b914cb5e16f875).
- [`RescueEventDao._shodne`](#symbol-1f150e00db529fc6).
- [`RescueEventDao.markDeleted`](#symbol-577c66e41fc5f538).
- [`@event:rescue.localDeleteIntent`](#symbol-3ff700ecc609ab28).
- [`RescueEventDao.getPending`](#symbol-a2116d824a685303).
- [`@event:rescue.pendingThreeStates`](#symbol-7e1ff7626795777b).
- [`@event:rescue.pendingOldestCreated`](#symbol-05b3421ca0cb924d).
- [`RescueEventDao.hardDelete`](#symbol-0937575bfac15c36).
- [`@event:rescue.physicalLocalDelete`](#symbol-7863eadf492b0895).
- [`RescueEventDao.hardDeleteByServerId`](#symbol-7c814732aced1f1a).
- [`@event:rescue.physicalServerDelete`](#symbol-cf6a61dde3b7bf6d).
- [`RescueEventsTable`](#symbol-6acd8ebedb179e2c).
- [`RescueEventsTable.tableName`](#symbol-1e3ebfabd1abadd8).
- [`RescueEventsTable.localId`](#symbol-28f6cf2ffea26310).
- [`RescueEventsTable.serverId`](#symbol-ff476c6a5574cb64).
- [`RescueEventsTable.userId`](#symbol-0be4323bfeb0f59f).
- [`RescueEventsTable.timestamp`](#symbol-75f23da54a25a174).
- [`RescueEventsTable.unitType`](#symbol-d847b68a9ddf63b6).
- [`RescueEventsTable.amount`](#symbol-7f7083542ccee18d).
- [`RescueEventsTable.note`](#symbol-770d8cd282850bf0).
- [`RescueEventsTable.carbsGrams`](#symbol-cde16a5cf570b9f8).
- [`RescueEventsTable.carbsSource`](#symbol-05ea946f598a2b28).
- [`RescueEventsTable.carbType`](#symbol-1ac2f67f1b5fb3b6).
- [`RescueEventsTable.rescueItemKey`](#symbol-ed3464d1e6d12df0).
- [`RescueEventsTable.hypoEventId`](#symbol-b4f488f4115e56bd).
- [`RescueEventsTable.paired`](#symbol-e39f6e00c6a0506c).
- [`RescueEventsTable.syncStatus`](#symbol-17769ec12486edc0).
- [`RescueEventsTable.createdAtLocal`](#symbol-8f57440847c89af1).
- [`RescueEventsTable.updatedAtLocal`](#symbol-eca941357e7c6b3f).

<a id="symbol-b76ba0e60323999d"></a>
### `RescueEventDao`

**ID:** `SYMBOL-b76ba0e60323999d` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:9`.

```dart
class RescueEventDao extends DatabaseAccessor<AppDatabase>
    with _$RescueEventDaoMixin
```

Spravuje místní záznamy léčby hypo, jejich čekající změny a podmíněné potvrzení odeslání.

**Vstupy:** AppDatabase a generovaný přístup k rescueEventsTable.

**Výsledek:** DAO s výběry, insertem, patchem, potvrzením a odstraněním.

**Postup a invarianty:** Viditelnost určuje stav deleted, nikoli samostatný isDeleted sloupec. POST/PATCH ACK porovnává uložený obsah se snímkem. Serverový tombstone se může aplikovat fyzickým odstraněním.

**Vedlejší účinky:** Při skutečném použití DB operace; vybrané větve byly ověřeny skutečným Drift/SQLite pouze v nové paměťové DB.

**Chyby a zotavení:** Žádný obecný účtový filtr, validace sacharidů nebo síťový klient. Samotná třída není validátorem všech vstupů a neslibuje klinickou vhodnost.

**Volající a závislosti:** Dialog léčby, RecordHistoryCubit, informativní bolusový banner a SyncService.

**Čas a souběh:** Jednotlivé DB operace nejsou celá synchronizace; generační ochranu účtu a transport vlastní vyšší tok.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-5f0c1816687469e0"></a>
### `RescueEventDao.new`

**ID:** `SYMBOL-5f0c1816687469e0` · **Druh:** `constructor` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:11`.

```dart
RescueEventDao(super.db)
```

Připojí přístupový objekt k dodané DB.

**Vstupy:** AppDatabase db přes super parametr.

**Výsledek:** RescueEventDao.

**Postup a invarianty:** Předá databázi DatabaseAccessor; sám neotevírá produkční soubor a nenačítá preference nebo klíče.

**Vedlejší účinky:** Pouze inicializace reference.

**Chyby a zotavení:** Nemá vlastní migraci ani kontrolu účtu.

**Volající a závislosti:** AppDatabase/DI; izolovaný test používal výslovnou malou fixture databázi, nikoli produkční konstruktor.

**Čas a souběh:** Životní cyklus skutečného executoru vlastní předaná databáze.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-37990106ab69cf5a"></a>
### `RescueEventDao.getByTimeRange`

**ID:** `SYMBOL-37990106ab69cf5a` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:14`.

```dart
Future<List<RescueEventRow>> getByTimeRange({
    required DateTime from,
    required DateTime to,
    int limit = 500,
  })
```

Vybere nesmazané léčby v předaném časovém intervalu.

**Vstupy:** required from,to a int limit=500.

**Výsledek:** Future<List\<RescueEventRow>>.

**Postup a invarianty:** WHERE syncStatus NOT IN [deleted] AND timestamp>=from AND timestamp<=to; ORDER timestamp DESC, předaný limit. Nemění kalendářní meze.

**Vedlejší účinky:** Jednorázový DB dotaz.

**Chyby a zotavení:** Žádný catch, userId podmínka, prohození obrácených mezí nebo validace limitu. Nevyžaduje synced; čekající i jiné nesmazané stavy mohou být viditelné.

**Volající a závislosti:** RecordHistoryCubit.loadData a jiné intervalové čtení událostí.

**Čas a souběh:** Obě časové meze inkluzivní, stejné časy bez druhého klíče. Skutečná paměťová SQLite zkouška ověřila konce intervalu i omezení 500 nad 501 syntetickými řádky jako jeden případ.

**Přesně navázané vykonané případy:** `range-includes-both-ends-excludes-deleted-and-outside`, `range-explicit-limit-newest-first`, `soft-delete-hidden-but-still-pending-removal`, `range-default-cap500-over501-synthetic-rows`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-355db42446a95445"></a>
### `@event:rescue.visibleInclusiveRange`

**ID:** `SYMBOL-355db42446a95445` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:21`.

```dart
(t)
```

Vybere nesmazané události uzavřeného intervalu.

**Zdrojová vazba:** `RescueEventDao.getByTimeRange.@where:1`; stabilní role `rescue.visibleInclusiveRange`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** status NOT IN ['deleted'] AND timestamp>=from AND timestamp<=to.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** getByTimeRange

**Čas a souběh:** Stabilní role rescue.visibleInclusiveRange.

**Přesně navázané vykonané případy:** `range-includes-both-ends-excludes-deleted-and-outside`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-e725b76c0dff15cb"></a>
### `@event:rescue.rangeNewest`

**ID:** `SYMBOL-e725b76c0dff15cb` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:26`.

```dart
(t)
```

Určí pořadí této konkrétní výsledkové sady.

**Zdrojová vazba:** `RescueEventDao.getByTimeRange.@callback:1`; stabilní role `rescue.rangeNewest`.

**Vstupy:** Tabulkový alias t.

**Výsledek:** OrderingTerm.desc(t.timestamp).

**Postup a invarianty:** Použije desc podle timestamp, bez druhého klíče.

**Vedlejší účinky:** Pouze sestavení ORDER BY.

**Chyby a zotavení:** Při shodném čase není výslovně další pořadí; nefiltruje účty nebo stav.

**Volající a závislosti:** getByTimeRange

**Čas a souběh:** Stabilní role rescue.rangeNewest.

**Přesně navázané vykonané případy:** `range-includes-both-ends-excludes-deleted-and-outside`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-e2830cb1c1102540"></a>
### `RescueEventDao.getLatestSince`

**ID:** `SYMBOL-e2830cb1c1102540` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:37`.

```dart
Future<RescueEventRow?> getLatestSince(DateTime since)
```

Dohledá nejnovější nesmazaný záznam od zadaného okamžiku.

**Vstupy:** DateTime since.

**Výsledek:** Future<RescueEventRow?>.

**Postup a invarianty:** WHERE status není deleted a timestamp>=since, sestupný čas, limit 1, getSingleOrNull. Nemá horní mez nynějšího času.

**Vedlejší účinky:** DB lookup.

**Chyby a zotavení:** Nepřítomnost vrací null, chyby DB propouští. Budoucí čas může být výsledkem; validační podmínku zobrazení vlastní volající.

**Volající a závislosti:** BolusCalculatorCubit._recentRescueMinutesAgo pro informativní údaj o poslední léčbě; tato DAO metoda sama žádnou dávku nepočítá.

**Čas a souběh:** Caller předává okno vlastního UI pravidla. Jeho kontrola záporných celých minut není zdejší SQL horní časová podmínka.

**Přesně navázané vykonané případy:** `latest-since-includes-equality`, `latest-query-has-no-upper-time-bound`, `latest-missing-is-null`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-6e57d06834749572"></a>
### `@event:rescue.latestLowerBound`

**ID:** `SYMBOL-6e57d06834749572` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:40`.

```dart
(t)
```

Vybere nesmazané události od dolní meze.

**Zdrojová vazba:** `RescueEventDao.getLatestSince.@where:1`; stabilní role `rescue.latestLowerBound`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** status NOT IN ['deleted'] AND timestamp>=since, bez horní meze.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** getLatestSince

**Čas a souběh:** Stabilní role rescue.latestLowerBound.

**Přesně navázané vykonané případy:** `latest-query-has-no-upper-time-bound`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-6487bdd60beb91c7"></a>
### `@event:rescue.latestNewest`

**ID:** `SYMBOL-6487bdd60beb91c7` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:44`.

```dart
(t)
```

Určí pořadí této konkrétní výsledkové sady.

**Zdrojová vazba:** `RescueEventDao.getLatestSince.@callback:1`; stabilní role `rescue.latestNewest`.

**Vstupy:** Tabulkový alias t.

**Výsledek:** OrderingTerm.desc(t.timestamp).

**Postup a invarianty:** Použije desc podle timestamp, bez druhého klíče.

**Vedlejší účinky:** Pouze sestavení ORDER BY.

**Chyby a zotavení:** Při shodném čase není výslovně další pořadí; nefiltruje účty nebo stav.

**Volající a závislosti:** getLatestSince

**Čas a souběh:** Stabilní role rescue.latestNewest.

**Přesně navázané vykonané případy:** `latest-query-has-no-upper-time-bound`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-39b43bdbfb437634"></a>
### `RescueEventDao.findByLocalId`

**ID:** `SYMBOL-39b43bdbfb437634` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:54`.

```dart
Future<RescueEventRow?> findByLocalId(int localId)
```

Načte aktuální místní stav jedné identity včetně deleted.

**Vstupy:** int localId.

**Výsledek:** Future<RescueEventRow?>.

**Postup a invarianty:** Where místní primární klíč a limit 1; nevyřazuje stav deleted.

**Vedlejší účinky:** DB čtení.

**Chyby a zotavení:** Chybějící řádek je null, jiné chyby nejsou ztišené. Nalezený řádek nemusí být viditelný nebo odeslaný.

**Volající a závislosti:** Doplnění poznámky po zápisu, editace v RecordHistoryCubit a synchronizační párování/odesílání.

**Čas a souběh:** Čerstvý řádek se může lišit od dříve odeslaného snímku; právě tento rozdíl musí ACK zachovat.

**Přesně navázané vykonané případy:** `insert-and-local-read-preserve-content`, `local-lookup-can-see-deleted`, `missing-identity-returns-null`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-eda2f8f753379692"></a>
### `@event:rescue.localIdentityRead`

**ID:** `SYMBOL-eda2f8f753379692` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:56`.

```dart
(t)
```

Vybere přesnou identitu pro tuto operaci.

**Zdrojová vazba:** `RescueEventDao.findByLocalId.@where:1`; stabilní role `rescue.localIdentityRead`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localId.equals(localId), bez filtru deleted.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** findByLocalId

**Čas a souběh:** Stabilní role rescue.localIdentityRead.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-25d3580c5bfe3580"></a>
### `RescueEventDao.findByServerId`

**ID:** `SYMBOL-25d3580c5bfe3580` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:62`.

```dart
Future<RescueEventRow?> findByServerId(int serverId)
```

Dohledá nejvýše jednu místní kopii serverové identity.

**Vstupy:** int serverId.

**Výsledek:** Future<RescueEventRow?>.

**Postup a invarianty:** Where serverId, limit 1, getSingleOrNull; zahrne i deleted. Nepřidá řazení nebo vlastní deduplikaci.

**Vedlejší účinky:** DB čtení.

**Chyby a zotavení:** Toleruje více shod pouze omezením výsledku; neurčuje preferovaný duplikát a nechrání před všemi DB chybami.

**Volající a závislosti:** SyncService pull/upsert a odstranění čistého dvojníka po idempotentním POST.

**Čas a souběh:** Serverová identita není v této deklaraci unikátní; aktuální stav vybrané kopie musí posoudit volající.

**Přesně navázané vykonané případy:** `server-lookup-duplicate-tolerant-includes-tombstone`, `missing-identity-returns-null`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-877bcb1174e2a275"></a>
### `@event:rescue.serverIdentityRead`

**ID:** `SYMBOL-877bcb1174e2a275` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:64`.

```dart
(t)
```

Vybere přesnou identitu pro tuto operaci.

**Zdrojová vazba:** `RescueEventDao.findByServerId.@where:1`; stabilní role `rescue.serverIdentityRead`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.serverId.equals(serverId), bez filtru deleted.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** findByServerId

**Čas a souběh:** Stabilní role rescue.serverIdentityRead.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-b8ba70f2e6cfede9"></a>
### `RescueEventDao.insertRescue`

**ID:** `SYMBOL-b8ba70f2e6cfede9` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:70`.

```dart
Future<int> insertRescue(RescueEventsTableCompanion entry)
```

Vloží předaný companion léčby.

**Vstupy:** RescueEventsTableCompanion entry.

**Výsledek:** Future\<int> vloženého klíče.

**Postup a invarianty:** Deleguje do into(table).insert(entry), bez doplnění pending nebo fronty v tomto těle.

**Vedlejší účinky:** DB insert.

**Chyby a zotavení:** Default tabulky je synced, nikoli pending. Místní zapisující cesta musí úmyslně předat svůj pracovní stav. Neprovádí vlastní validaci množství/gramů.

**Volající a závislosti:** Dialog místního zápisu a synchronizační import.

**Čas a souběh:** Lokální úspěch není přijetí serverem; chyby constraintu/executoru se předají výše.

**Přesně navázané vykonané případy:** `schema-defaults-synced-pairedfalse-unknown-grams`, `insert-and-local-read-preserve-content`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-85e1443304973041"></a>
### `RescueEventDao.updateByLocalId`

**ID:** `SYMBOL-85e1443304973041` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:75`.

```dart
Future<int> updateByLocalId(int localId, RescueEventsTableCompanion data)
```

Zapíše přítomná pole podle místního klíče.

**Vstupy:** int localId a RescueEventsTableCompanion data.

**Výsledek:** Future\<int> změněných řádků.

**Postup a invarianty:** Update WHERE localId, write(data). Nepřítomné pole a výslovná null hodnota companionu mají odlišný účinek.

**Vedlejší účinky:** Částečný DB zápis.

**Chyby a zotavení:** Sám nenastavuje updatedAtLocal, pending, gramáž ani síťový pokus; záleží na obsahu data. Chybu neodchytává.

**Volající a závislosti:** Oprava/doplnění poznámky, RecordHistoryCubit a synchronizační párování.

**Čas a souběh:** Změna během letu requestu zůstává místní změnou; pozdější ACK má vlastní porovnání snímku.

**Přesně navázané vykonané případy:** `partial-local-write-preserves-omitted-amount`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-e2808a965dc4c221"></a>
### `@event:rescue.localIdentityPatch`

**ID:** `SYMBOL-e2808a965dc4c221` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:77`.

```dart
(t)
```

Vybere přesnou identitu pro tuto operaci.

**Zdrojová vazba:** `RescueEventDao.updateByLocalId.@where:1`; stabilní role `rescue.localIdentityPatch`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localId.equals(localId), bez filtru deleted.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** updateByLocalId

**Čas a souběh:** Stabilní role rescue.localIdentityPatch.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-9b53f038e4896318"></a>
### `RescueEventDao.updateByServerId`

**ID:** `SYMBOL-9b53f038e4896318` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:82`.

```dart
Future<int> updateByServerId(int serverId, RescueEventsTableCompanion data)
```

Zapíše přítomná pole všem řádkům shodného serverového ID.

**Vstupy:** int serverId a companion data.

**Výsledek:** Future\<int>.

**Postup a invarianty:** Update WHERE serverId, write(data), bez limit 1. Při duplicitách tedy může upravit více řádků.

**Vedlejší účinky:** DB zápis.

**Chyby a zotavení:** Není to insert/upsert, nevytvoří chybějící událost a sám nekontroluje vlastníka. Chyby propouští.

**Volající a závislosti:** Synchronizační pull/upsert léčby.

**Čas a souběh:** Od tolerantního findByServerId se liší kardinalitou: zápis není omezen na jednu vybranou kopii.

**Přesně navázané vykonané případy:** `server-update-affects-all-matching-duplicates`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-dbb7fa47b8963d6c"></a>
### `@event:rescue.serverIdentityPatch`

**ID:** `SYMBOL-dbb7fa47b8963d6c` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:84`.

```dart
(t)
```

Vybere přesnou identitu pro tuto operaci.

**Zdrojová vazba:** `RescueEventDao.updateByServerId.@where:1`; stabilní role `rescue.serverIdentityPatch`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.serverId.equals(serverId), bez filtru deleted.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** updateByServerId

**Čas a souběh:** Stabilní role rescue.serverIdentityPatch.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-53aca20dd5e2e859"></a>
### `RescueEventDao.potvrditOdeslaniPokudNezmeneno`

**ID:** `SYMBOL-53aca20dd5e2e859` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:111`.

```dart
Future<bool> potvrditOdeslaniPokudNezmeneno(
    RescueEventRow snimek, {
    int? serverId,
    bool vynutitDorovnani = false,
  })
```

Potvrdí POST/PATCH snímek, nebo ponechá novější místní práci pro další odeslání.

**Vstupy:** RescueEventRow snimek; volitelně serverId a vynutitDorovnani=false.

**Výsledek:** Future\<bool>: true pouze pokud větev zapsala synced; false není obecná záruka konkrétního výsledného stavu.

**Postup a invarianty:** V transakci nejprve doplní serverId jen do stejného localId s NULL serverId. Pokud není vynucené dorovnání, pokusí se nastavit synced při shodě deseti porovnání _stejnyObsah; změněný počet>0 vrátí true. Jinak nastaví pending_update jen stejnému localId s nenull serverId a stavem pending/pending_update, poté false.

**Vedlejší účinky:** Až tři podmíněné DB updaty v jedné transakci; nevykonává HTTP.

**Chyby a zotavení:** Předpoklad normálního volání je snímek POST/PATCH v pending nebo pending_update. Snímek původně deleted sem nepatří: přímé zavolání může při shodě napsat synced. Bez známého serverId může nevhodné přímé volání také potvrdit synced/null. Není zde kontrola uživatele; tu vlastní vyšší tok.

**Volající a závislosti:** SyncService._pushRescueEvents po POST s ID nebo úspěšném PATCH. DELETE větev místo toho používá hardDelete.

**Čas a souběh:** Smazání, které nastalo po pořízení pending snímku, nezapadne do shody jeho starého stavu a zůstane deleted. SQL zkouška doložila i rollback dřívějšího přiřazení ID při chybě ACK. Celý síťový závod se neprováděl.

**Přesně navázané vykonané případy:** `ack-new-unchanged-all-null-content`, `ack-patch-unchanged-known-server`, `ack-does-not-overwrite-server-id-attached-by-other-path`, `ack-forced-replay-requires-patch`, `ack-changed-timestamp-not-confirmed`, `ack-changed-status-not-confirmed`, `ack-changed-nullable-unit-preserved`, `ack-changed-nullable-amount-preserved`, `ack-changed-nullable-note-preserved`, `ack-changed-nullable-grams-preserved`, `ack-changed-nullable-source-preserved`, `ack-changed-nullable-carbType-preserved`, `ack-changed-nullable-item-preserved`, `ack-deletion-during-pending-post-remains-deleted`, `forced-ack-also-preserves-new-deletion`, `ack-missing-row-does-not-reinsert`, `ack-ignores-updated-local-time-only`, `ack-ignores-and-preserves-pairing-metadata`, `ack-helper-has-no-user-identity-guard`, `ack-direct-call-without-known-server-id-precondition`, `ack-direct-deleted-snapshot-is-outside-current-caller-contract`, `forced-ack-false-does-not-guarantee-row-became-pending`, `ack-transaction-rolls-back-earlier-server-id-on-sql-failure`, `ack-all-seven-nullable-fields-known-unchanged`, `ack-changed-known-nullable-to-null-not-confirmed`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-debb0a7667c9d0c9"></a>
### `@event:rescue.ackTransaction`

**ID:** `SYMBOL-debb0a7667c9d0c9` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:116`.

```dart
()
```

Udrží přiřazení serverového ID a potvrzení/dorovnání v jedné lokální transakční hranici.

**Zdrojová vazba:** `RescueEventDao.potvrditOdeslaniPokudNezmeneno.@transaction:1`; stabilní role `rescue.ackTransaction`.

**Vstupy:** Zachycený snimek, serverId a příznak vynucení.

**Výsledek:** Future\<bool> pro transaction.

**Postup a invarianty:** Po podmíněném doplnění ID přeskočí potvrzovací porovnání při vynutitDorovnani=true. Jinak zkusí update synced podle _stejnyObsah a při úspěchu skončí true. Zbývající větev jen přepne způsobilé pending stavy na pending_update a vrátí false.

**Vedlejší účinky:** Podmíněné SQL zápisy, commit nebo rollback databázové vrstvy.

**Chyby a zotavení:** Bez vlastního catch. Skutečná SQLite zkouška s dočasným RAM triggerem vyvolala chybu druhého zápisu a ověřila vrácení prvního přiřazení ID.

**Volající a závislosti:** transaction v potvrditOdeslaniPokudNezmeneno; stabilní role rescue.ackTransaction.

**Čas a souběh:** Vyhodnocuje současný uložený stav proti dřívějšímu snímku, nikoli jen updatedAtLocal. Vynucené větve _stejnyObsah ani _shodne nevolají.

**Přesně navázané vykonané případy:** `ack-new-unchanged-all-null-content`, `ack-patch-unchanged-known-server`, `ack-does-not-overwrite-server-id-attached-by-other-path`, `ack-forced-replay-requires-patch`, `ack-changed-timestamp-not-confirmed`, `ack-changed-status-not-confirmed`, `ack-changed-nullable-unit-preserved`, `ack-changed-nullable-amount-preserved`, `ack-changed-nullable-note-preserved`, `ack-changed-nullable-grams-preserved`, `ack-changed-nullable-source-preserved`, `ack-changed-nullable-carbType-preserved`, `ack-changed-nullable-item-preserved`, `ack-deletion-during-pending-post-remains-deleted`, `forced-ack-also-preserves-new-deletion`, `ack-missing-row-does-not-reinsert`, `ack-ignores-updated-local-time-only`, `ack-ignores-and-preserves-pairing-metadata`, `ack-helper-has-no-user-identity-guard`, `ack-direct-call-without-known-server-id-precondition`, `ack-direct-deleted-snapshot-is-outside-current-caller-contract`, `forced-ack-false-does-not-guarantee-row-became-pending`, `ack-transaction-rolls-back-earlier-server-id-on-sql-failure`, `ack-all-seven-nullable-fields-known-unchanged`, `ack-changed-known-nullable-to-null-not-confirmed`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-dbc85d15d2a92a8a"></a>
### `@event:rescue.attachServerIdOnlyWhenMissing`

**ID:** `SYMBOL-dbc85d15d2a92a8a` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:120`.

```dart
(t)
```

Připojí odpovězené ID jen tam, kde ještě není známé.

**Zdrojová vazba:** `RescueEventDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:1`; stabilní role `rescue.attachServerIdOnlyWhenMissing`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localId==snimek.localId AND serverId IS NULL.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** ACK serverId update

**Čas a souběh:** Stabilní role rescue.attachServerIdOnlyWhenMissing.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-86f134db1d118793"></a>
### `@event:rescue.confirmMatchingSnapshot`

**ID:** `SYMBOL-86f134db1d118793` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:126`.

```dart
(t)
```

Omezí synced update na shodu snímku.

**Zdrojová vazba:** `RescueEventDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:2`; stabilní role `rescue.confirmMatchingSnapshot`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** Deleguje _stejnyObsah(t,snimek); tato větev existuje pouze při nevynuceném potvrzení.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** ACK matching update

**Čas a souběh:** Stabilní role rescue.confirmMatchingSnapshot.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-b1a9e83b0e8ec3a1"></a>
### `@event:rescue.keepPendingCorrection`

**ID:** `SYMBOL-b1a9e83b0e8ec3a1` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:136`.

```dart
(t)
```

Ponechá způsobilou místní práci pro další PATCH.

**Zdrojová vazba:** `RescueEventDao.potvrditOdeslaniPokudNezmeneno.@transaction:1.@where:3`; stabilní role `rescue.keepPendingCorrection`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** localId==snimek.localId AND serverId IS NOT NULL AND syncStatus IN ['pending','pending_update']; deleted nevybere.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** ACK fallback update

**Čas a souběh:** Stabilní role rescue.keepPendingCorrection.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-35b914cb5e16f875"></a>
### `RescueEventDao._stejnyObsah`

**ID:** `SYMBOL-35b914cb5e16f875` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:150`.

```dart
static Expression<bool> _stejnyObsah(
    $RescueEventsTableTable t,
    RescueEventRow s,
  )
```

Sestaví SQL porovnání obsahu a stavu s odeslaným snímkem.

**Vstupy:** $RescueEventsTableTable t a RescueEventRow s.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** Spojí localId, syncStatus a timestamp se shodou sedmi nullable polí: unitType, amount, note, carbsGrams, carbsSource, carbType, rescueItemKey. Nullable hodnoty deleguje _shodne.

**Vedlejší účinky:** Jen konstrukce výrazu pro potvrzovací update.

**Chyby a zotavení:** Nezahrnuje serverId, userId, paired, hypoEventId, createdAtLocal ani updatedAtLocal. Není všeobecným testem totožnosti všech polí nebo izolace účtu.

**Volající a závislosti:** Potvrzovací where větev ACK pouze při !vynutitDorovnani.

**Čas a souběh:** Porovnání timestamp podléhá skutečné serializaci času Drift/SQLite; neporovnává zvlášť metadata času aktualizace.

**Přesně navázané vykonané případy:** `ack-new-unchanged-all-null-content`, `ack-patch-unchanged-known-server`, `ack-does-not-overwrite-server-id-attached-by-other-path`, `ack-changed-timestamp-not-confirmed`, `ack-changed-status-not-confirmed`, `ack-changed-nullable-unit-preserved`, `ack-changed-nullable-amount-preserved`, `ack-changed-nullable-note-preserved`, `ack-changed-nullable-grams-preserved`, `ack-changed-nullable-source-preserved`, `ack-changed-nullable-carbType-preserved`, `ack-changed-nullable-item-preserved`, `ack-deletion-during-pending-post-remains-deleted`, `ack-missing-row-does-not-reinsert`, `ack-ignores-updated-local-time-only`, `ack-ignores-and-preserves-pairing-metadata`, `ack-helper-has-no-user-identity-guard`, `ack-direct-call-without-known-server-id-precondition`, `ack-direct-deleted-snapshot-is-outside-current-caller-contract`, `ack-transaction-rolls-back-earlier-server-id-on-sql-failure`, `ack-all-seven-nullable-fields-known-unchanged`, `ack-changed-known-nullable-to-null-not-confirmed`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-1f150e00db529fc6"></a>
### `RescueEventDao._shodne`

**ID:** `SYMBOL-1f150e00db529fc6` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:165`.

```dart
static Expression<bool> _shodne<D extends Object>(
    Expression<D> sloupec,
    D? hodnota,
  )
```

Vyjádří SQL shodu nullable hodnoty bez záměny NULL s běžnou rovností.

**Vstupy:** Expression\<D> sloupec a D? hodnota, D extends Object.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** Při hodnotě null použije sloupec.isNull, jinak sloupec.equals(hodnota).

**Vedlejší účinky:** Jen konstrukce části query.

**Chyby a zotavení:** Neprovádí toleranci čísel, normalizaci textu nebo dopočet množství. Vynucené ACK větve tento helper přeskočí.

**Volající a závislosti:** Sedm volání z _stejnyObsah.

**Čas a souběh:** Skutečné SQL případy ověřily nezměněné null/nenull hodnoty i oba směry změny poznámky; nejde o klinickou ekvivalenci údajů.

**Přesně navázané vykonané případy:** `ack-new-unchanged-all-null-content`, `ack-patch-unchanged-known-server`, `ack-does-not-overwrite-server-id-attached-by-other-path`, `ack-changed-timestamp-not-confirmed`, `ack-changed-status-not-confirmed`, `ack-changed-nullable-unit-preserved`, `ack-changed-nullable-amount-preserved`, `ack-changed-nullable-note-preserved`, `ack-changed-nullable-grams-preserved`, `ack-changed-nullable-source-preserved`, `ack-changed-nullable-carbType-preserved`, `ack-changed-nullable-item-preserved`, `ack-deletion-during-pending-post-remains-deleted`, `ack-missing-row-does-not-reinsert`, `ack-ignores-updated-local-time-only`, `ack-ignores-and-preserves-pairing-metadata`, `ack-helper-has-no-user-identity-guard`, `ack-direct-call-without-known-server-id-precondition`, `ack-direct-deleted-snapshot-is-outside-current-caller-contract`, `ack-transaction-rolls-back-earlier-server-id-on-sql-failure`, `ack-all-seven-nullable-fields-known-unchanged`, `ack-changed-known-nullable-to-null-not-confirmed`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-577c66e41fc5f538"></a>
### `RescueEventDao.markDeleted`

**ID:** `SYMBOL-577c66e41fc5f538` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:172`.

```dart
Future<int> markDeleted(int localId)
```

Označí místní léčbu jako čekající odstranění.

**Vstupy:** int localId.

**Výsledek:** Future\<int>.

**Postup a invarianty:** WHERE localId zapíše syncStatus=deleted a updatedAtLocal=now. Nevytváří jiný isDeleted sloupec.

**Vedlejší účinky:** DB update; záznam se skryje z viditelných výběrů, ale zůstane dostupný identitně a v pending sadě.

**Chyby a zotavení:** Neprovádí fyzické smazání ani HTTP DELETE. Při nulovém počtu změn řádek nevytvoří a DB chybu předá výše.

**Volající a závislosti:** RecordHistoryCubit.deleteRescue a další potvrzené místní odstranění.

**Čas a souběh:** Pozdější odesílání rozliší serverové ID a nepřítomnou identitu; samotný tombstone není potvrzení serveru.

**Přesně navázané vykonané případy:** `soft-delete-hidden-but-still-pending-removal`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-3ff700ecc609ab28"></a>
### `@event:rescue.localDeleteIntent`

**ID:** `SYMBOL-3ff700ecc609ab28` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:174`.

```dart
(t)
```

Vybere přesnou identitu pro tuto operaci.

**Zdrojová vazba:** `RescueEventDao.markDeleted.@where:1`; stabilní role `rescue.localDeleteIntent`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localId.equals(localId), bez filtru deleted.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** markDeleted

**Čas a souběh:** Stabilní role rescue.localDeleteIntent.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-a2116d824a685303"></a>
### `RescueEventDao.getPending`

**ID:** `SYMBOL-a2116d824a685303` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:182`.

```dart
Future<List<RescueEventRow>> getPending()
```

Vybere tři pracovní stavy léčby pro sync.

**Vstupy:** Bez argumentů, pevný limit 100.

**Výsledek:** Future<List\<RescueEventRow>>.

**Postup a invarianty:** WHERE syncStatus IN [pending,pending_update,deleted], řazení createdAtLocal ASC, limit 100.

**Vedlejší účinky:** DB čtení.

**Chyby a zotavení:** Nefiltruje userId, serverId nebo čas události. Není to tabulka obecných sync_queue položek a nevybírá synced či neznámé jiné stavy.

**Volající a závislosti:** SyncService._pushRescueEvents.

**Čas a souběh:** Nejstarší místní vytvoření se liší od nejstaršího času léčby. Cap100 nad 101 řádky byl jediný parametrický SQL případ.

**Přesně navázané vykonané případy:** `pending-selects-three-states-oldest-first`, `pending-fixed-cap100-over101-synthetic-rows`, `soft-delete-hidden-but-still-pending-removal`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-7e1ff7626795777b"></a>
### `@event:rescue.pendingThreeStates`

**ID:** `SYMBOL-7e1ff7626795777b` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:185`.

```dart
(t)
```

Vybere konkrétní pracovní stavy.

**Zdrojová vazba:** `RescueEventDao.getPending.@where:1`; stabilní role `rescue.pendingThreeStates`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** syncStatus IN ['pending','pending_update','deleted'].

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** getPending

**Čas a souběh:** Stabilní role rescue.pendingThreeStates.

**Přesně navázané vykonané případy:** `pending-selects-three-states-oldest-first`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-05b3421ca0cb924d"></a>
### `@event:rescue.pendingOldestCreated`

**ID:** `SYMBOL-05b3421ca0cb924d` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:187`.

```dart
(t)
```

Určí pořadí této konkrétní výsledkové sady.

**Zdrojová vazba:** `RescueEventDao.getPending.@callback:1`; stabilní role `rescue.pendingOldestCreated`.

**Vstupy:** Tabulkový alias t.

**Výsledek:** OrderingTerm.asc(t.createdAtLocal).

**Postup a invarianty:** Použije asc podle createdAtLocal, bez druhého klíče.

**Vedlejší účinky:** Pouze sestavení ORDER BY.

**Chyby a zotavení:** Při shodném čase není výslovně další pořadí; nefiltruje účty nebo stav.

**Volající a závislosti:** getPending

**Čas a souběh:** Stabilní role rescue.pendingOldestCreated.

**Přesně navázané vykonané případy:** `pending-selects-three-states-oldest-first`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-0937575bfac15c36"></a>
### `RescueEventDao.hardDelete`

**ID:** `SYMBOL-0937575bfac15c36` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:193`.

```dart
Future<int> hardDelete(int localId)
```

Fyzicky odstraní místní identitu léčby.

**Vstupy:** int localId.

**Výsledek:** Future\<int> odstraněných řádků.

**Postup a invarianty:** DELETE WHERE localId, go().

**Vedlejší účinky:** Fyzické odstranění řádku, nikoli nové označení pending.

**Chyby a zotavení:** Sám neověřuje oprávněnost nebo serverovou odpověď a neumožní undo. Chyby se propagují.

**Volající a závislosti:** SyncService po potvrzeném odstranění nebo při úklidu doložené čisté duplicitní kopie.

**Čas a souběh:** Následný ACK nad již chybějícím localId tento helper nevzkřísí; konkrétní ověřený případ skončil false bez nového řádku.

**Přesně navázané vykonané případy:** `hard-delete-local-removes-row`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-7863eadf492b0895"></a>
### `@event:rescue.physicalLocalDelete`

**ID:** `SYMBOL-7863eadf492b0895` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:195`.

```dart
(t)
```

Vybere přesnou identitu pro tuto operaci.

**Zdrojová vazba:** `RescueEventDao.hardDelete.@where:1`; stabilní role `rescue.physicalLocalDelete`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.localId.equals(localId), bez filtru deleted.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** hardDelete

**Čas a souběh:** Stabilní role rescue.physicalLocalDelete.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-7c814732aced1f1a"></a>
### `RescueEventDao.hardDeleteByServerId`

**ID:** `SYMBOL-7c814732aced1f1a` · **Druh:** `method` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:205`.

```dart
Future<int> hardDeleteByServerId(int serverId)
```

Aplikuje serverový tombstone odstraněním všech místních shod ID.

**Vstupy:** int serverId.

**Výsledek:** Future\<int>.

**Postup a invarianty:** DELETE WHERE serverId bez limitu; opakování bez shod vrátí 0.

**Vedlejší účinky:** Fyzické odstranění jedné nebo více kopií.

**Chyby a zotavení:** Neřeší účet nebo ochranu rozpracovaných údajů sám; správnou příležitost určuje vyšší synchronizační tok. Není jen soft delete.

**Volající a závislosti:** SyncService._applyRescueChangeV2 při serverovém is_deleted.

**Čas a souběh:** Místní tabulka nemá samostatné isDeleted, proto se serverový tombstone liší od lokálního čekajícího stavu deleted.

**Přesně navázané vykonané případy:** `hard-delete-server-removes-all-matches`, `repeat-hard-delete-server-is-zero`.

Jde o původní DAO v izolované skutečné SQL vrstvě s výslovnou fixture DB. Výsledek charakterizuje zadané vstupy, nikoli celou síťovou relaci nebo klinickou bezpečnost.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-cf6a61dde3b7bf6d"></a>
### `@event:rescue.physicalServerDelete`

**ID:** `SYMBOL-cf6a61dde3b7bf6d` · **Druh:** `callback` · **Umístění:** `mobile/lib/data/local/dao/rescue_event_dao.dart:207`.

```dart
(t)
```

Vybere přesnou identitu pro tuto operaci.

**Zdrojová vazba:** `RescueEventDao.hardDeleteByServerId.@where:1`; stabilní role `rescue.physicalServerDelete`.

**Vstupy:** Tabulkový alias t a zachycené argumenty nadřazeného volání.

**Výsledek:** Expression\<bool>.

**Postup a invarianty:** t.serverId.equals(serverId), bez filtru deleted.

**Vedlejší účinky:** Pouze sestaví WHERE výraz, samotný SQL krok provádí nadřazená metoda.

**Chyby a zotavení:** Nepřidává jiné podmínky včetně userId; chyby DSL nezachytává.

**Volající a závislosti:** hardDeleteByServerId

**Čas a souběh:** Stabilní role rescue.physicalServerDelete.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-6acd8ebedb179e2c"></a>
### `RescueEventsTable`

**ID:** `SYMBOL-6acd8ebedb179e2c` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:5`.

```dart
class RescueEventsTable extends Table
```

Deklaruje místní záznam léčby hypo s množstvím, gramovým snapshotem a pracovním stavem.

**Vstupy:** Drift Table deklarace; generovaný row má jméno RescueEventRow.

**Výsledek:** Tabulka rescue_events se 16 sloupci.

**Postup a invarianty:** Odděluje místní/serverové ID, vlastníka, čas, nullable jednotku/množství/poznámku, čtyři gramové a katalogové snapshoty, vazbu hypo a stav. Má paired=false a syncStatus=synced jako defaulty. Nemá lokální UUID ani samostatné isDeleted.

**Vedlejší účinky:** Deklarace sama neotevírá ani nemění existující DB. Skutečné testy použily přesné generované třídy v nové SQLite :memory: DB.

**Chyby a zotavení:** Sloupce samy nemají enumové kontroly popisků, kladnosti, klinických mezí nebo obecný účtový filtr. Runtime test tabulky není vykonání všech původních getterů, které generovaná třída přepisuje.

**Volající a závislosti:** RescueEventDao, AppDatabase a místní/synchronizační zápisy.

**Čas a souběh:** Aktuální produkční AppDatabase má schema 14; zkouška měla záměrně malou vlastní fixture se schema 1 a neprověřovala historické migrace telefonu.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-1e3ebfabd1abadd8"></a>
### `RescueEventsTable.tableName`

**ID:** `SYMBOL-1e3ebfabd1abadd8` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:7`.

```dart
String get tableName
```

Určí doslovné jméno místní tabulky.

**Vstupy:** Žádné argumenty.

**Výsledek:** String rescue_events.

**Postup a invarianty:** Vrátí pevný název pro Drift schema.

**Vedlejší účinky:** Žádné I/O.

**Chyby a zotavení:** Není to cesta souboru, serverového endpointu ani průkaz existence tabulky v zařízení.

**Volající a závislosti:** Drift schema/generované propojení.

**Čas a souběh:** Název se nesměšuje s číslem schemaVersion nebo verzí APK.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-28f6cf2ffea26310"></a>
### `RescueEventsTable.localId`

**ID:** `SYMBOL-28f6cf2ffea26310` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:9`.

```dart
IntColumn get localId
```

Deklaruje místní primární klíč.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** integer().autoIncrement()().

**Postup a invarianty:** Automaticky přidělená lokální identita, bez záruky globální unikátnosti napříč instalacemi. Povinný sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Find/update/delete a vnější skládání idempotentního klíče.

**Čas a souběh:** Není to serverové ID nebo čas příjmu.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-ff476c6a5574cb64"></a>
### `RescueEventsTable.serverId`

**ID:** `SYMBOL-ff476c6a5574cb64` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:10`.

```dart
IntColumn get serverId
```

Deklaruje volitelnou serverovou identitu.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** integer().nullable()().

**Postup a invarianty:** Bez deklarovaného unique constraintu. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Lookup, volba POST/PATCH/DELETE a podmíněné připojení ACK.

**Čas a souběh:** Nenull hodnota sama není důkaz, že nejnovější místní obsah už server přijal.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-0be4323bfeb0f59f"></a>
### `RescueEventsTable.userId`

**ID:** `SYMBOL-0be4323bfeb0f59f` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:11`.

```dart
IntColumn get userId
```

Deklaruje identitu vlastníka.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** integer()().

**Postup a invarianty:** Povinný údaj bez zdejšího defaultu nebo vlastní validační podmínky. Povinný sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Zapisující vrstvy a idempotentní klíč synchronizace.

**Čas a souběh:** DAO výběry ani porovnání ACK zde userId automaticky nezahrnují; izolace patří vyššímu toku.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-75f23da54a25a174"></a>
### `RescueEventsTable.timestamp`

**ID:** `SYMBOL-75f23da54a25a174` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:12`.

```dart
DateTimeColumn get timestamp
```

Deklaruje čas události léčby.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** dateTime()().

**Postup a invarianty:** Povinný čas, bez automatického now nebo kontroly budoucnosti v getteru. Povinný sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Výběr Deníku, poslední léčby a porovnání odeslaného snímku.

**Čas a souběh:** Není to createdAtLocal ani čas potvrzení serveru.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-d847b68a9ddf63b6"></a>
### `RescueEventsTable.unitType`

**ID:** `SYMBOL-d847b68a9ddf63b6` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:16`.

```dart
TextColumn get unitType
```

Deklaruje volitelný popisek jednotky.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** text().nullable()().

**Postup a invarianty:** U novějšího zápisu katalogový popisek, u legacy záznamu mohou být kostky/lzicky. Getter sám žádné množství nepřepočítává. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Dialog, Deník, serializace a případná kompatibilní výživová cesta.

**Čas a souběh:** Nesmí se univerzálně tvrdit, že popisek v žádné legacy cestě nemá význam; tuto tabulku tvoří jen deklarace.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-7f7083542ccee18d"></a>
### `RescueEventsTable.amount`

**ID:** `SYMBOL-7f7083542ccee18d` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:19`.

```dart
RealColumn get amount
```

Deklaruje volitelný počet kusů či množství v uložené jednotce.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** real().nullable()().

**Postup a invarianty:** Samostatné pole od carbsGrams; bez checku kladnosti nebo konečnosti v tomto getteru. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Zápis, zobrazení, serializace a porovnání ACK.

**Čas a souběh:** Číslo 2 kusy není automaticky 2 gramy; převod vlastní konkrétní výživová pravidla.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-770d8cd282850bf0"></a>
### `RescueEventsTable.note`

**ID:** `SYMBOL-770d8cd282850bf0` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:20`.

```dart
TextColumn get note
```

Deklaruje volitelnou poznámku.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** text().nullable()().

**Postup a invarianty:** Getter neořezává mezery a nenahrazuje prázdný text za null. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Doplnění po zápisu, editor, poznámkový filtr a podmíněné ACK.

**Čas a souběh:** Změna poznámky proti snímku zabrání potvrzení starého obsahu; to bylo ověřeno v obou směrech null/nenull.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-cde16a5cf570b9f8"></a>
### `RescueEventsTable.carbsGrams`

**ID:** `SYMBOL-cde16a5cf570b9f8` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:27`.

```dart
RealColumn get carbsGrams
```

Deklaruje známé gramy sacharidů za tuto léčbu.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** real().nullable()().

**Postup a invarianty:** Null znamená neznámou gramáž, nikoli 0. Getter nesanitizuje ani nedopočítává. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Výživový zápis/import, retrospektivní výklad a ACK porovnání.

**Čas a souběh:** Uložené gramy nejsou klinickým doporučením, kolik má člověk příště přijmout.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-05ea946f598a2b28"></a>
### `RescueEventsTable.carbsSource`

**ID:** `SYMBOL-05ea946f598a2b28` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:29`.

```dart
TextColumn get carbsSource
```

Deklaruje původ gramového údaje.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** text().nullable()().

**Postup a invarianty:** Očekávaná označení declared/catalog/estimated, ale getter nemá enumový constraint. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Rozlišení známého/odhadovaného původu v UI, payload a ACK.

**Čas a souběh:** Tvrzení o přesnosti musí vycházet z původu a okolního kódu, ne jen přítomnosti čísla.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-1ac2f67f1b5fb3b6"></a>
### `RescueEventsTable.carbType`

**ID:** `SYMBOL-1ac2f67f1b5fb3b6` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:32`.

```dart
TextColumn get carbType
```

Deklaruje označení typu sacharidu.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** text().nullable()().

**Postup a invarianty:** Komentář uvádí glucose/sucrose/mixed/other; schema je nekontroluje enumem. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Katalogový snapshot, přenos a ACK porovnání.

**Čas a souběh:** Samotný popisek tabulky není ověřená rychlost vstřebání konkrétního člověka.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-ed3464d1e6d12df0"></a>
### `RescueEventsTable.rescueItemKey`

**ID:** `SYMBOL-ed3464d1e6d12df0` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:35`.

```dart
TextColumn get rescueItemKey
```

Deklaruje zachycený klíč katalogové položky.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** text().nullable()().

**Postup a invarianty:** Snapshot, bez references/FK v tomto getteru. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Zápis a přenos původu, ACK porovnání.

**Čas a souběh:** Pozdější změna katalogu nesmí být vydávána za původní obsah uložené léčby.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-b4f488f4115e56bd"></a>
### `RescueEventsTable.hypoEventId`

**ID:** `SYMBOL-b4f488f4115e56bd` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:36`.

```dart
IntColumn get hypoEventId
```

Deklaruje volitelné označení navázané hypo události.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** integer().nullable()().

**Postup a invarianty:** Nullable vazebný údaj bez FK deklarace v getteru. Nullable sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Retrospektivní párování a synchronizační řádek.

**Čas a souběh:** ACK obsahové porovnání jej nezkoumá; skutečný SQL případ ověřil zachování této změny.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-e39f6e00c6a0506c"></a>
### `RescueEventsTable.paired`

**ID:** `SYMBOL-e39f6e00c6a0506c` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:37`.

```dart
BoolColumn get paired
```

Deklaruje příznak navázání léčby.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** boolean().withDefault(const Constant(false))().

**Postup a invarianty:** Default false, bez odvozeného hledání epizody v getteru. Povinný sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Retrospektivní párování a importovaný stav.

**Čas a souběh:** False není automaticky důkaz, že epizoda nikdy neexistovala; getter nic takového nevyšetřuje.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-17769ec12486edc0"></a>
### `RescueEventsTable.syncStatus`

**ID:** `SYMBOL-17769ec12486edc0` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:40`.

```dart
TextColumn get syncStatus
```

Deklaruje pracovní stav místního odeslání.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** text().withDefault(const Constant('synced'))().

**Postup a invarianty:** Default synced; používané stavy pending/pending_update/deleted nejsou schema enumem vynucené. Povinný sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Viditelnost, pending výběr, editace a ACK.

**Čas a souběh:** Nový místní insert musí výslovně předat správný čekající stav; default se nesmí zaměnit s defaultem jídelní tabulky.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-8f57440847c89af1"></a>
### `RescueEventsTable.createdAtLocal`

**ID:** `SYMBOL-8f57440847c89af1` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:42`.

```dart
DateTimeColumn get createdAtLocal
```

Deklaruje čas místního vytvoření.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** dateTime()().

**Postup a invarianty:** Povinný čas bez automatického now v getteru. Povinný sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Pořadí odesílání a vnější klíč tvořený z vlastníka, localId a UTC epochových sekund vytvoření.

**Čas a souběh:** Lokální datum vytvoření nemusí odpovídat času historické události; složený klíč není UUID sloupec.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).


<a id="symbol-eca941357e7c6b3f"></a>
### `RescueEventsTable.updatedAtLocal`

**ID:** `SYMBOL-eca941357e7c6b3f` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/rescue_events_table.dart:43`.

```dart
DateTimeColumn get updatedAtLocal
```

Deklaruje čas místní aktualizace.

**Vstupy:** Bez argumentů; Drift schema builder.

**Výsledek:** dateTime()().

**Postup a invarianty:** Povinný čas bez automatického update triggeru v getteru. Povinný sloupec.

**Vedlejší účinky:** Pouze definice sloupce. Samotný původní getter zde není vydáván za vykonaný SQL test.

**Chyby a zotavení:** Validaci konkrétního vstupu a logický soulad ostatních polí musí řešit příslušná zapisovací vrstva a constraints skutečného schematu.

**Volající a závislosti:** Zápisové cesty a soft delete.

**Čas a souběh:** Porovnání ACK se na toto pole nespoléhá; mění-li se jen metadata tohoto času, může se obsah nadále potvrdit.

**Ověření:** individuální čtení a přesná syntaxe. Zde není připsán samostatný nový runtime případ; souvislost s rodičovskou metodou je popsaná výše.

**Souvislosti:** [uložení, mazání, potvrzení a jeho předpoklady](../../technika/lecba-hypo-uloziste.md); [rozhodovací karty](../../medicina/lecba-hypo-ukladani.md).
