# Místní měření glykémie a synchronizační metadata

[Technická příručka](README.md) · [Všech 26 tabulkových deklarací](../reference/mobile/cgm-a-synchronizacni-schema.md) · [Úložiště glykémie](glykemie-uloziste-a-odmitnuti.md) · [Fronta a opakování](fronta-a-opakovani.md) · [Synchronizace pro uživatele](../uzivatel/synchronizace.md)

Uložené měření glykémie a čekající synchronizační záměr mají rozdílný účel. Měření obsahuje hodnotu a čas. Obecná fronta obsahuje odkaz na entitu, druh požadované operace a průběh pokusů; úplná data entity leží v její vlastní tabulce. Obě schémata jsou registrovaná v `AppDatabase`, ale jejich přítomnost nevytváří automatickou vazbu jednoho měření na jednu frontovou položku.

`GlucoseReadingsTable` deklaruje SQL tabulku `glucose_readings` se 14 sloupci. `SyncQueueTable` deklaruje `sync_queue` s osmi sloupci. Dvě třídy a 24 getterů (22 sloupců a dva názvy tabulek) tvoří celý vlastní rozsah. Anotace `DataClassName` požadují generované názvy řádku `GlucoseReadingRow` a `SyncQueueRow`. To je pojmenování předpisu pro generátor, nikoli další vlastní služba, nová funkce nebo doklad, že byl generátor nyní spuštěn.

## Co znamená deklarace sloupce

Drift DSL je zdrojový předpis, z něhož se připravuje databázový kontrakt. Například `TextColumn get localUuid => text().unique()();` popisuje sloupec a jeho omezení; nevrací konkrétní UUID a nesmí se vykládat jako provedený INSERT. Návratové typy `IntColumn`, `RealColumn`, `TextColumn`, `BoolColumn` a `DateTimeColumn` jsou sloupcová metadata. Typ hodnoty načteného řádku je jiná vrstva uvedená níže a v referenci.

Nenulový sloupec nemá implicitně validní doménový obsah. Text může potřebovat jiný validátor formátu, číslo jinou kontrolu rozsahu nebo konečnosti a čas jiný filtr stáří. `nullable()` výslovně připouští chybějící údaj; `null` se nezaměňuje za známou nulu, prázdný text nebo datum epochy. `withDefault` určuje hodnotu při vynechaném vloženém údaji. Není to automatická oprava explicitního null ani univerzální pravidlo pro každý partial update nebo replace.

Čtení a zápis přes DAO používá generované řádky a companiony. Companion předává zapisující vrstvě přítomná a vynechaná pole; jeho chování nelze odvodit pouze z názvu getteru tabulky. V tomto rozsahu nebyl generovaný CRUD, DB, SQL ani migrace spuštěný nebo nově plošně přezkoumaný. Deklarované SQL názvy více slov vychází z pravidla camelCase → snake_case; nejde o výpis otevřené databáze telefonu.

## Tři různé identity měření

`localId` je místní autoincrement primární klíč. `localUuid` je required text s vlastním `UNIQUE`, který běžný CGM push předává jako `idempotency_key`. Getter UUID negeneruje, nevaliduje jeho syntaxi a nededuplikuje časové řady. Jedinečnost je na samotném sloupci tabulky, nikoli na složené dvojici uživatel/UUID. Kontroly timestamp/source v jiných metodách jsou další aplikační pravidla, nikoli zde deklarovaný složený index.

`serverId` je nullable integer bez UNIQUE nebo kontroly kladnosti. Null není 0 a ani nenulová hodnota sama nezaručuje serverové přijetí. Uvedený bounded push může předat místnímu potvrzovacímu DAO serverId 0; to je callerova hodnota, ne SQL default nebo náhrada null v deklaraci. `userId` je další required integer bez vlastní autentizace nebo references/FK. Jeho přítomnost nedokazuje, že libovolný dotaz automaticky filtruje aktivní účet.

Životní cyklus účtové databáze, přepnutí účtu, výběr serveru a autorizace patří vyšším vrstvám. Samotná tabulka neslibuje tuto orchestraci. `SyncQueueTable` nemá vlastní user nebo serverový sloupec; předpis se opírá o vnější vlastnictví a úklid. Toto vymezení sloupců není tvrzení o pozorovaném úniku nebo bezpečnostním incidentu.

## Hodnota, čas a kvalifikační metadata

`value` je required `double` s kanonickou projektovou jednotkou mmol/l. Zdrojový komentář říká mmol/L always; neprovádí se zde převod mg/dL ani výpočet z `rawValue`. Hodnotový sloupec nemá vlastní konečnostní, fyziologický nebo kvalitativní guard. Nullable `rawValue` je samostatný integer a vlastní deklarace neurčuje jeho jednotku nebo univerzální senzorový formát.

`timestamp` označuje čas měření. `createdAtLocal` a `updatedAtLocal` označují místní vytvoření a změnu řádku. Všechny tři hodnoty jsou nenulové a bez defaultu. Getter nevolá `DateTime.now()`, nepřevádí pásmo a nehlídá vzájemné pořadí. Název Local není operací konverze. Jiný caller může mít explicitní fallback nebo převod; například serverový pull předává časy a výchozí hodnoty vlastním kódem. Takový fallback se nesmí popsat jako default tabulky.

`source` je required volný text bez defaultu nebo enum omezení. Historický komentář s několika zdroji není úplný registr současných implementací a jeho výčet nepřidává SQL validátor. `sensorSerial` je nullable text bez kontroly formátu nebo jedinečnosti. Pole nevybírají aktivní senzor ani nepotvrzují důvěryhodný původ záznamu.

`isCalibration` a `isDeleted` mají výchozí false. Kalibrační flag sám neprovádí kalibraci nebo úpravu hodnoty a nefiltruje automaticky všechny čtenáře. Mazací flag sám fyzicky neodstraní řádek. Skutečné čtení, tombstony a potvrzení mají [vlastní DAO kontrakty](../reference/mobile/glykemie-dao.md); různé účely používají rozdílné filtry.

## Stav glykémie není obecná frontová položka

`syncStatus` má při vynechání vloženého údaje default `pending`. Je to text, ne enum nebo automaticky přepínaný síťový stav. `pending` znamená místní stav čekajícího měření, nikoli serverové potvrzení. Bounded `GlucoseReadingDao.getPending` vybírá nesmazané řádky se stavem pending, může vynechat historické zdroje a řadí podle místního vytvoření. Přesné limity a další filtry zůstávají v přijaté DAO/synchronizační dokumentaci.

Běžný `_pushGlucoseReadings` čte z tohoto doménového pending výběru a připraví value, UTC timestamp, source, serial, raw, calibration a idempotency key. Nepotřebuje proto obecný předpoklad, že každé čekající měření má ještě jeden řádek `sync_queue`. Naopak obecná položka fronty může představovat například záměr s jídlem nebo vazbou a není měřením glykémie. Počet jejích řádků nelze automaticky sečíst nebo zaměnit s počtem nezdařených CGM hodnot.

Odeslání, potvrzení, odmítnutí a opakování řídí vnější služba. Schéma neprovádí HTTP ani nemění stav při úspěchu. Stejně tak vložený `syncStatus='synced'` ze serverového pullu je výslovný vstup callera, nikoli odlišný SQL default tabulky.

## Metadata obecné synchronizační fronty

`id` je místní autoincrement PK záměru. `entityType`, `entityLocalUuid` a `operation` jsou required texty bez defaultu, enum, references nebo UNIQUE. Tabulka neověřuje existenci cílové entity, nedává záměru automatický handler a nepřidává payload celé entity. Na rozdíl od `glucose_readings.local_uuid` má `sync_queue.entity_local_uuid` prostý textový kontrakt; stejné slovo UUID nezaručuje stejná omezení.

`createdAt` je required čas bez defaultu; skutečný `enqueue` jej dodává jako `DateTime.now()`. `attempts` má default 0, ale schéma čítač samo nezvyšuje ani neomezuje maximem. `lastAttempt` je nullable čas, `lastError` nullable text. Nemají automatický now, clearing nebo chybový handler. Text může nést chybu i strojový důvod čekání; jeho obsah neprochází zde žádným maskováním nebo překladem.

Backoff, hranice dead-letter, různé chyby a výslovné vrácení do fronty jsou [vlastní přijatá pravidla DAO a SyncService](fronta-a-opakovani.md). Tato kapitola je znovu netestuje. Důležitý rozdíl je, že je mění konkrétní zapisující metody: samotný HTTP pokus schéma nijak nepozná. Null posledního pokusu neznamená automaticky bezchybný server a nenull lastError zase nemusí být poslední HTTP exception.

## Přehled 22 sloupců

| Tabulka a deklarovaný SQL sloupec | Typ hodnoty řádku | Default nebo PK | Vlastní omezení a význam |
| --- | --- | --- | --- |
| `glucose_readings.local_id` | `int` | `autoIncrement / PK` | Místní primární klíč řádku měření. |
| `glucose_readings.local_uuid` | `String` | `bez defaultu` | `UNIQUE`. Textový místní klíč měření používaný také jako idempotency key při pushi. |
| `glucose_readings.server_id` | `int?` | `bez defaultu` | Volitelná serverová identita měření. |
| `glucose_readings.user_id` | `int` | `bez defaultu` | Předané uživatelské číslo u řádku měření. |
| `glucose_readings.value` | `double` | `bez defaultu` | Hodnota glykémie v projektovém kanonickém mmol/l. |
| `glucose_readings.timestamp` | `DateTime` | `bez defaultu` | Čas měření, oddělený od místních časů vložení a změny. |
| `glucose_readings.source` | `String` | `bez defaultu` | Textový identifikátor zdroje měření. |
| `glucose_readings.sensor_serial` | `String?` | `bez defaultu` | Volitelný textový údaj o senzoru. |
| `glucose_readings.raw_value` | `int?` | `bez defaultu` | Volitelná surová celočíselná hodnota spojená s měřením. |
| `glucose_readings.is_calibration` | `bool` | `false` | Příznak kalibračního měření. |
| `glucose_readings.is_deleted` | `bool` | `false` | Příznak označení řádku za smazaný. |
| `glucose_readings.sync_status` | `String` | `"pending"` | Místní stav přenosu měření jako text. |
| `glucose_readings.created_at_local` | `DateTime` | `bez defaultu` | Čas místního vytvoření řádku dodaný zapisující vrstvou. |
| `glucose_readings.updated_at_local` | `DateTime` | `bez defaultu` | Čas místní změny dodaný zapisující vrstvou. |
| `sync_queue.id` | `int` | `autoIncrement / PK` | Místní primární klíč položky fronty. |
| `sync_queue.entity_type` | `String` | `bez defaultu` | Textový druh entity, na kterou čekající operace odkazuje. |
| `sync_queue.entity_local_uuid` | `String` | `bez defaultu` | Textový místní klíč cílové entity. |
| `sync_queue.operation` | `String` | `bez defaultu` | Textový druh požadované operace. |
| `sync_queue.created_at` | `DateTime` | `bez defaultu` | Čas vytvoření záměru, odlišný od času měření i posledního pokusu. |
| `sync_queue.attempts` | `int` | `0` | Čítač pokusů používaný vnější politikou fronty. |
| `sync_queue.last_attempt` | `DateTime?` | `bez defaultu` | Volitelný čas posledního zaznamenaného pokusu. |
| `sync_queue.last_error` | `String?` | `bez defaultu` | Volitelný text chyby nebo důvodu čekání předaný vyšší vrstvou. |

## Syntetické situace a meze ověření

Každá [individuální deklarace](../reference/mobile/cgm-a-synchronizacni-schema.md) má vlastní konkrétní **NOT_EXECUTED** případ. Pro společný tok platí například:

- Známá kanonická value 6.0 mmol/l a neznámý rawValue nebo sensorSerial nejsou rozpor ve schématu. Chybějící metadata se zde nedopočítávají a číslo není klinickým doporučením.
- Dvě předložené stejné hodnoty localUuid mají deklarovanou unikátní kolizi. Dva záměry fronty se stejným entityLocalUuid ale stejný sloupcový UNIQUE nemají. To není prokázaný výskyt duplicity v živé DB.
- Smazané měření může fyzicky zůstat v tabulce. Jeho další viditelnost nebo přenos závisí na konkrétním čtenáři, ne na bool getteru samotném.
- Nový záměr má při vynechaném attempts default 0 a nezadaný lastAttempt zůstane null. Další čas a chyba vzniknou jen z výslovného zápisu callera.

Byly ručně přečtené celé dvě vlastní deklarace a omezené návaznosti. Nevznikl nový DB, SQL, migrace, generator, Flutter, app, HTTP, telefonní nebo renderovaný případ. Starší úspěšné kontroly DAO a synchronizace zůstávají ve svém původním rozsahu a neopakují se. Nepřibývá výpočet glykémie, dávky, IOB ani klinické schválení.
