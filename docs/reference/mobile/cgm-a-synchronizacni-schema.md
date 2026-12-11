# Místní měření glykémie a fronta synchronizace — 26 deklarací

[Reference](../README.md) · [Technický výklad schématu](../../technika/cgm-a-synchronizacni-schema.md) · [DAO glykémie](glykemie-dao.md) · [DAO fronty](fronta-synchronizace.md) · [Postup synchronizace](../../uzivatel/synchronizace.md)

Tabulka měření uchovává hodnotu, čas a metadata jednoho záznamu glykémie. Obecná synchronizační fronta uchovává záměry a jejich provozní metadata. Nejde o automatickou vazbu jeden záznam glykémie na jednu položku fronty: CGM push má vlastní pending výběr. Tato reference popisuje schéma, nikoli nově vykonané ukládání, generování kódu nebo síťový přenos.

Celé vlastní soubory `glucose_readings_table.dart` a `sync_queue_table.dart` obsahují dvě třídy, dva názvy tabulek a 22 sloupcových getterů. Anotace žádají generované řádkové názvy `GlucoseReadingRow` a `SyncQueueRow`; ty nejsou novými vlastními funkcemi. Návratový typ getteru je sloupcová DSL metadata, ne konkrétní hodnota řádku. Všech 26 příkladů je syntetických **NOT_EXECUTED**. Starší DAO, databáze, migrace a synchronizační přezkumy se tímto blokem neobnovují.

## Obsah

- [`GlucoseReadingsTable`](#symbol-01274e66fa0e7427).
- [`GlucoseReadingsTable.tableName`](#symbol-b993f88c955719ef).
- [`GlucoseReadingsTable.localId`](#symbol-f1296f1d2d172478).
- [`GlucoseReadingsTable.localUuid`](#symbol-274716b0d18c0a7d).
- [`GlucoseReadingsTable.serverId`](#symbol-2890ef54bb3c5555).
- [`GlucoseReadingsTable.userId`](#symbol-8a10482a4244c0a5).
- [`GlucoseReadingsTable.value`](#symbol-df6f792b31d951d8).
- [`GlucoseReadingsTable.timestamp`](#symbol-071ebaa2332125d8).
- [`GlucoseReadingsTable.source`](#symbol-07176e9438b1dc0c).
- [`GlucoseReadingsTable.sensorSerial`](#symbol-6348deb5fb7e5868).
- [`GlucoseReadingsTable.rawValue`](#symbol-ea49980d47301013).
- [`GlucoseReadingsTable.isCalibration`](#symbol-af13c142b9eb00b6).
- [`GlucoseReadingsTable.isDeleted`](#symbol-bffaa6fb7fa5acc8).
- [`GlucoseReadingsTable.syncStatus`](#symbol-785e6b2aaf50df3e).
- [`GlucoseReadingsTable.createdAtLocal`](#symbol-f6c42f12b72700f1).
- [`GlucoseReadingsTable.updatedAtLocal`](#symbol-d1c97c9151514faa).
- [`SyncQueueTable`](#symbol-cc75b40344394d43).
- [`SyncQueueTable.tableName`](#symbol-64aa21e6a65e2379).
- [`SyncQueueTable.id`](#symbol-c3526cc86c1a03e4).
- [`SyncQueueTable.entityType`](#symbol-ecaacca5ef1d8e95).
- [`SyncQueueTable.entityLocalUuid`](#symbol-e3cb2a96341ba8d9).
- [`SyncQueueTable.operation`](#symbol-2d1250835f9530a6).
- [`SyncQueueTable.createdAt`](#symbol-86ad568302754608).
- [`SyncQueueTable.attempts`](#symbol-eb318113032e3826).
- [`SyncQueueTable.lastAttempt`](#symbol-be487c9712fd662a).
- [`SyncQueueTable.lastError`](#symbol-cc976ddf6a56e7cc).

<a id="symbol-01274e66fa0e7427"></a>
### `GlucoseReadingsTable`

**ID:** `SYMBOL-01274e66fa0e7427` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:3`–`26`.

```dart
@DataClassName('GlucoseReadingRow')
class GlucoseReadingsTable extends Table {
```

**Účel:** Definuje místní strukturu řádku glykémie.

**Vstupy:** Vlastní tableName a 14 sloupcových getterů; anotace DataClassName požaduje generovaný název GlucoseReadingRow.

**Výsledek:** Deklarace tabulky `glucose_readings`, nikoli hotový řádek, DAO nebo běžící služba.

**Postup a invarianty:** Kompozit vlastní místní/serverové/uživatelské identity, hodnoty a času měření, zdroje, raw/serial metadat, kalibračního/mazacího flagu, sync stavu a místních časů. Anotace pojmenovává generovaný datový typ, nezavádí další vlastní funkci.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Samotná deklarace neotevírá DB, neřeší migraci, autentizaci nebo serverové potvrzení; generovaný typ a fyzická DB zde nebyly nově ověřeny spuštěním.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický řádek měření s pending stavem nemusí mít odpovídající řádek obecné fronty; přímý CGM push pracuje s vlastní pending selekcí v GlucoseReadingDao.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-b993f88c955719ef"></a>
### `GlucoseReadingsTable.tableName`

**ID:** `SYMBOL-b993f88c955719ef` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:5`–`6`.

```dart
String get tableName => 'glucose_readings';
```

**Účel:** Určuje explicitní SQL název této tabulky.

**Vstupy:** Bez argumentů, účtu, jazyka nebo parametrů sítě.

**Výsledek:** String `glucose_readings`, nikoli datový řádek nebo fronta.

**Postup a invarianty:** Přímý override vrací pevný literál `glucose_readings`. Je oddělený od názvu generovaného typu GlucoseReadingRow určeného anotací.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Žádný vlastní fallback nebo kontrola dostupnosti DB. Návrat literálu nepotvrzuje, že tabulka v zařízení existuje nebo je migrovaná.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Pro syntetickou instanci deklarace `GlucoseReadingsTable` je SQL název `glucose_readings`; název řádkové třídy `GlucoseReadingRow` není náhradou názvu tabulky.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-f1296f1d2d172478"></a>
### `GlucoseReadingsTable.localId`

**ID:** `SYMBOL-f1296f1d2d172478` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:8`–`8`.

```dart
IntColumn get localId => integer().autoIncrement()();
```

**Účel:** Místní primární klíč řádku měření.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `local_id`; typ hodnoty řádku `int`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. AutoIncrement zároveň určuje místní primární klíč; není to literálový SQL default. AutoIncrement zároveň deklaruje PK; není to UUID, serverId ani uživatel.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Vynechaný localId u synteticky připravovaného insertu má přidělit místní klíč; tím nevzniká serverové potvrzení.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-274716b0d18c0a7d"></a>
### `GlucoseReadingsTable.localUuid`

**ID:** `SYMBOL-274716b0d18c0a7d` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:9`–`9`.

```dart
TextColumn get localUuid => text().unique()();
```

**Účel:** Textový místní klíč měření používaný také jako idempotency key při pushi.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `local_uuid`; typ hodnoty řádku `String`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Deklaruje UNIQUE. UNIQUE platí pro tento sloupec tabulky, ne pro složenou dvojici userId/UUID. Getter UUID negeneruje ani neověřuje jeho formát.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Dvě syntetická měření se stejným localUuid mají podle deklarace konflikt jedinečnosti; schéma samo nepřepíše druhou hodnotu nebo nevygeneruje nový klíč.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-2890ef54bb3c5555"></a>
### `GlucoseReadingsTable.serverId`

**ID:** `SYMBOL-2890ef54bb3c5555` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:10`–`10`.

```dart
IntColumn get serverId => integer().nullable()();
```

**Účel:** Volitelná serverová identita měření.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `server_id`; typ hodnoty řádku `int?`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Bez UNIQUE, CHECK kladnosti a serverové adresy. Null je odlišné od 0 a nenulové číslo není důkaz synchronizace.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické serverId=null značí nepřiřazenou identitu; serverId=0 je jiná hodnota a schéma ji samo nepovažuje za null.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-8a10482a4244c0a5"></a>
### `GlucoseReadingsTable.userId`

**ID:** `SYMBOL-8a10482a4244c0a5` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:11`–`11`.

```dart
IntColumn get userId => integer()();
```

**Účel:** Předané uživatelské číslo u řádku měření.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `user_id`; typ hodnoty řádku `int`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Nenulový integer bez defaultu, references/FK nebo vlastní autorizace. Samotný getter nefiltruje dotazy podle aktivního účtu.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Příprava syntetického řádku musí dodat userId; required pole nedokazuje, že číslo odpovídá právě přihlášenému účtu.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-df6f792b31d951d8"></a>
### `GlucoseReadingsTable.value`

**ID:** `SYMBOL-df6f792b31d951d8` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:12`–`12`.

```dart
RealColumn get value => real()(); // mmol/L always
```

**Účel:** Hodnota glykémie v projektovém kanonickém mmol/l.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `value`; typ hodnoty řádku `double`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Komentář říká mmol/L always; getter nepřevádí mg/dL, nepočítá hodnotu z rawValue a neověřuje konečnost nebo fyziologický rozsah.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická value=6.0 představuje 6.0 mmol/l podle smlouvy; tabulka nepřevede explicitní 108 jako mg/dL na 6.0.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-071ebaa2332125d8"></a>
### `GlucoseReadingsTable.timestamp`

**ID:** `SYMBOL-071ebaa2332125d8` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:13`–`13`.

```dart
DateTimeColumn get timestamp => dateTime()();
```

**Účel:** Čas měření, oddělený od místních časů vložení a změny.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `timestamp`; typ hodnoty řádku `DateTime`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez now defaultu, časové freshness brány a převodu UTC/local; není automaticky totožný s createdAtLocal.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Předaný syntetický čas T0 měření může být starší než čas vložení T1; schéma je samo nesjednotí.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-07176e9438b1dc0c"></a>
### `GlucoseReadingsTable.source`

**ID:** `SYMBOL-07176e9438b1dc0c` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:14`–`15`.

```dart
TextColumn get source =>
      text()(); // libre3|libre2|manual|dexcom_g7|mock
```

**Účel:** Textový identifikátor zdroje měření.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `source`; typ hodnoty řádku `String`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez enum/defaultu/CHECK. Výčet v komentáři není uzavřený registr všech současných zdrojů, neprovádí výběr aktivního senzoru.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický řetězec jiny_zdroj zde není odmítnut deklarovaným enumem, protože žádný enum sloupec nemá; server nebo caller může mít vlastní omezení.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-6348deb5fb7e5868"></a>
### `GlucoseReadingsTable.sensorSerial`

**ID:** `SYMBOL-6348deb5fb7e5868` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:16`–`16`.

```dart
TextColumn get sensorSerial => text().nullable()();
```

**Účel:** Volitelný textový údaj o senzoru.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `sensor_serial`; typ hodnoty řádku `String?`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Žádná kontrola délky, MAC/serial formátu nebo jedinečnosti. Null neznamená známý prázdný řetězec.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický sensorSerial=null vyjadřuje chybějící údaj; prázdný text je odlišná explicitně předaná hodnota.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-ea49980d47301013"></a>
### `GlucoseReadingsTable.rawValue`

**ID:** `SYMBOL-ea49980d47301013` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:17`–`17`.

```dart
IntColumn get rawValue => integer().nullable()();
```

**Účel:** Volitelná surová celočíselná hodnota spojená s měřením.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `raw_value`; typ hodnoty řádku `int?`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Vlastní deklarace nestanoví jednotku rawValue a nevypočítává z něj value. Z názvu nelze udělat univerzální senzorový formát.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické rawValue=null a value=6.0 může vyjádřit známou kanonickou hodnotu bez raw údaje; schéma raw hodnotu nedopočítá.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-af13c142b9eb00b6"></a>
### `GlucoseReadingsTable.isCalibration`

**ID:** `SYMBOL-af13c142b9eb00b6` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:18`–`19`.

```dart
BoolColumn get isCalibration =>
      boolean().withDefault(const Constant(false))();
```

**Účel:** Příznak kalibračního měření.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `is_calibration`; typ hodnoty řádku `bool`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě je `false`. Default false při vynechání; flag sám neprovádí kalibraci, korekci hodnoty nebo automatické vynechání ze všech dotazů.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický insert bez isCalibration má deklarované false; explicitní true je metadata, nikoli spuštění kalibrace.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-bffaa6fb7fa5acc8"></a>
### `GlucoseReadingsTable.isDeleted`

**ID:** `SYMBOL-bffaa6fb7fa5acc8` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:20`–`21`.

```dart
BoolColumn get isDeleted =>
      boolean().withDefault(const Constant(false))();
```

**Účel:** Příznak označení řádku za smazaný.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `is_deleted`; typ hodnoty řádku `bool`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě je `false`. Default false; true řádek samo fyzicky neodstraní. Konkrétní filtry a serverové tombstony vlastní DAO a sync.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický řádek s isDeleted=true stále může existovat v tabulce; běžný watchRecent/getPending ho podle vlastních filtrů nevybírá.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-785e6b2aaf50df3e"></a>
### `GlucoseReadingsTable.syncStatus`

**ID:** `SYMBOL-785e6b2aaf50df3e` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:22`–`23`.

```dart
TextColumn get syncStatus =>
      text().withDefault(const Constant('pending'))();
```

**Účel:** Místní stav přenosu měření jako text.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `sync_status`; typ hodnoty řádku `String`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě je `"pending"`. Default pending, bez enum a automatické změny při HTTP. Pending není úspěšný upload, vybraný senzor ani položka obecné sync_queue.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Při vynechaném syncStatus se deklaruje pending; serverový pull může explicitně dodat synced jako vlastní caller, což není jiný SQL default.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-f6c42f12b72700f1"></a>
### `GlucoseReadingsTable.createdAtLocal`

**ID:** `SYMBOL-f6c42f12b72700f1` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:24`–`24`.

```dart
DateTimeColumn get createdAtLocal => dateTime()();
```

**Účel:** Čas místního vytvoření řádku dodaný zapisující vrstvou.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `created_at_local`; typ hodnoty řádku `DateTime`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez defaultu DateTime.now a bez odvození z timestamp. Název Local nepřevádí časové pásmo.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetické měření s timestamp=T0 musí při insertu zvlášť předat createdAtLocal=T1; getter nedoplní T1 automaticky.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-d1c97c9151514faa"></a>
### `GlucoseReadingsTable.updatedAtLocal`

**ID:** `SYMBOL-d1c97c9151514faa` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/glucose_readings_table.dart:25`–`25`.

```dart
DateTimeColumn get updatedAtLocal => dateTime()();
```

**Účel:** Čas místní změny dodaný zapisující vrstvou.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `updated_at_local`; typ hodnoty řádku `DateTime`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez on-update, now defaultu a monotónní kontroly; změna syncStatus sama z definice neposune tento čas.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, GlucoseReadingDao a bounded přímý CGM push/pull SyncService.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický patch pouze source neaktualizuje updatedAtLocal automaticky; nový čas musí dodat konkrétní zapisující cesta.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-cc75b40344394d43"></a>
### `SyncQueueTable`

**ID:** `SYMBOL-cc75b40344394d43` · **Druh:** `class` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:3`–`17`.

```dart
@DataClassName('SyncQueueRow')
class SyncQueueTable extends Table {
```

**Účel:** Definuje metadata obecné synchronizační fronty.

**Vstupy:** Vlastní tableName a 8 sloupcových getterů; anotace DataClassName požaduje generovaný název SyncQueueRow.

**Výsledek:** Deklarace tabulky `sync_queue`, nikoli hotový řádek, DAO nebo běžící služba.

**Postup a invarianty:** Kompozit ID záměru, typu a místního klíče cílové entity, operace, času vytvoření, pokusů a poslední diagnostiky. Neobsahuje snapshot všech dat entity nebo automatický síťový handler. Anotace pojmenovává generovaný datový typ, nezavádí další vlastní funkci.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Samotná deklarace neotevírá DB, neřeší migraci, autentizaci nebo serverové potvrzení; generovaný typ a fyzická DB zde nebyly nově ověřeny spuštěním.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický záměr meal_event/create nese klíč entity a metadata pokusů, ale sám nevytvoří jídlo ani neposílá HTTP.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-64aa21e6a65e2379"></a>
### `SyncQueueTable.tableName`

**ID:** `SYMBOL-64aa21e6a65e2379` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:5`–`6`.

```dart
String get tableName => 'sync_queue';
```

**Účel:** Určuje explicitní SQL název této tabulky.

**Vstupy:** Bez argumentů, účtu, jazyka nebo parametrů sítě.

**Výsledek:** String `sync_queue`, nikoli datový řádek nebo fronta.

**Postup a invarianty:** Přímý override vrací pevný literál `sync_queue`. Je oddělený od názvu generovaného typu SyncQueueRow určeného anotací.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Žádný vlastní fallback nebo kontrola dostupnosti DB. Návrat literálu nepotvrzuje, že tabulka v zařízení existuje nebo je migrovaná.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Pro syntetickou instanci deklarace `SyncQueueTable` je SQL název `sync_queue`; název řádkové třídy `SyncQueueRow` není náhradou názvu tabulky.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-c3526cc86c1a03e4"></a>
### `SyncQueueTable.id`

**ID:** `SYMBOL-c3526cc86c1a03e4` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:8`–`8`.

```dart
IntColumn get id => integer().autoIncrement()();
```

**Účel:** Místní primární klíč položky fronty.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `id`; typ hodnoty řádku `int`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. AutoIncrement zároveň určuje místní primární klíč; není to literálový SQL default. AutoIncrement/PK, nikoli ID cílové entity nebo serverové potvrzení.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická položka fronty s id 7 může mířit na jinou entitu určenou entityLocalUuid; její id 7 není UUID nebo ID této entity.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-ecaacca5ef1d8e95"></a>
### `SyncQueueTable.entityType`

**ID:** `SYMBOL-ecaacca5ef1d8e95` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:9`–`9`.

```dart
TextColumn get entityType => text()();
```

**Účel:** Textový druh entity, na kterou čekající operace odkazuje.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `entity_type`; typ hodnoty řádku `String`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez enum/defaultu a automatického výběru handleru. Nejde o kopii dat entity nebo aktivní server.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický entityType=meal_event je vstup pro vnější dispatcher; getter sám nespustí odeslání jídla.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-e3cb2a96341ba8d9"></a>
### `SyncQueueTable.entityLocalUuid`

**ID:** `SYMBOL-e3cb2a96341ba8d9` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:10`–`10`.

```dart
TextColumn get entityLocalUuid => text()();
```

**Účel:** Textový místní klíč cílové entity.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `entity_local_uuid`; typ hodnoty řádku `String`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez UNIQUE, references/FK a validace UUID. Na rozdíl od glucose_readings.local_uuid je zde prostý required text.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Dvě syntetické položky se stejným entityLocalUuid neporuší zde deklarovaný UNIQUE, protože ho tento sloupec nemá; není to důkaz skutečné duplicity v DB.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-2d1250835f9530a6"></a>
### `SyncQueueTable.operation`

**ID:** `SYMBOL-2d1250835f9530a6` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:11`–`11`.

```dart
TextColumn get operation => text()();
```

**Účel:** Textový druh požadované operace.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `operation`; typ hodnoty řádku `String`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez enum, defaultu nebo provedení operace. Název nevaliduje HTTP metodu, payload nebo oprávnění.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetická hodnota create je jen údaj čekajícího záměru; řádek fronty sám cílovou entitu nevytvoří ani neodešle.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-86ad568302754608"></a>
### `SyncQueueTable.createdAt`

**ID:** `SYMBOL-86ad568302754608` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:12`–`12`.

```dart
DateTimeColumn get createdAt => dateTime()();
```

**Účel:** Čas vytvoření záměru, odlišný od času měření i posledního pokusu.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `created_at`; typ hodnoty řádku `DateTime`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. Bez SQL defaultu. Bez now defaultu a převodu pásma; enqueue caller předává DateTime.now výslovně.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický enqueue má createdAt z callera; pouhé vytvoření tabulkové deklarace žádný čas ani položku fronty nevygeneruje.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-eb318113032e3826"></a>
### `SyncQueueTable.attempts`

**ID:** `SYMBOL-eb318113032e3826` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:13`–`14`.

```dart
IntColumn get attempts =>
      integer().withDefault(const Constant(0))();
```

**Účel:** Čítač pokusů používaný vnější politikou fronty.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `attempts`; typ hodnoty řádku `int`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nenulový sloupec. SQL default při vynechané vložené hodnotě je `0`. Výchozí hodnota je 0, bez schématického minima/maxima a bez automatické inkrementace. Backoff/dead-letter hranice jsou DAO logika.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Nová syntetická položka s vynechaným attempts má 0; samotný další HTTP požadavek tento sloupec bez callerova zápisu nezvýší.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-be487c9712fd662a"></a>
### `SyncQueueTable.lastAttempt`

**ID:** `SYMBOL-be487c9712fd662a` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:15`–`15`.

```dart
DateTimeColumn get lastAttempt => dateTime().nullable()();
```

**Účel:** Volitelný čas posledního zaznamenaného pokusu.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `last_attempt`; typ hodnoty řádku `DateTime?`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Bez now/on-update. Null znamená nezadaný čas, nikoli epochu 0; různé chybové cesty jej zapisují výslovně.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický nový řádek bez lastAttempt ponechá null; pokud caller změní jen lastError, getter času ho sám nedoplní.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

<a id="symbol-cc976ddf6a56e7cc"></a>
### `SyncQueueTable.lastError`

**ID:** `SYMBOL-cc976ddf6a56e7cc` · **Druh:** `getter` · **Umístění:** `mobile/lib/data/local/tables/sync_queue_table.dart:16`–`16`.

```dart
TextColumn get lastError => text().nullable()();
```

**Účel:** Volitelný text chyby nebo důvodu čekání předaný vyšší vrstvou.

**Vstupy:** Getter nemá argumenty. Hodnotu řádku dodává vnější zapisující kód přes generovaný kontrakt; nejde o parametr tabulkového getteru.

**Výsledek:** Deklarace sloupce `last_error`; typ hodnoty řádku `String?`. Návratový sloupcový typ ve zdroji je metadata, nikoli samotná uložená hodnota.

**Postup a invarianty:** Nullable sloupec. Bez SQL defaultu. Není to automatický exception objekt ani pouze HTTP chyba. Nemá enum, maskování, automatický clearing nebo záruku překladu.

**Vedlejší účinky:** Samotný DSL předpis nečte ani nepíše řádky, neodesílá síť a nevolá vlastní hodiny. Generování a databázové operace jsou jiné vrstvy.

**Chyby a meze:** Obsahová kontrola je omezená na skutečně uvedená schématická omezení; getter není validátor celé domény ani chytací vrstva následného SQL/HTTP.

**Volající a návaznosti:** AppDatabase registrace, SyncQueueDao a vnější synchronizační dispatcher/obnova fronty.

**Čas a souběh:** Bez vlastního timeru, zámku, transakce, retry nebo automatické změny časů. Datum a souběh zápisu spravuje vnější vrstva.

**Konkrétní příklad — NOT_EXECUTED:** Syntetický lastError=null se liší od prázdného textu; úspěch jiné operace tento sloupec sám podle schématu nevymaže.

**Souvislosti:** [identity, neznámé údaje a hranice přenosu](../../technika/cgm-a-synchronizacni-schema.md).

