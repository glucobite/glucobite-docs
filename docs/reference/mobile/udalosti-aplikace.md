# Události aplikace: logger, DAO a místní tabulka

[Reference](../README.md) · [Události aplikace](../../technika/udalosti-aplikace.md) · [API](../../api/operace/app_events.md)

Úplné karty uvedených modulů. Celé dokumentační ověření:46nových symbolů,37serverových a30mobilních izolovaných kontrol. Lokální tabulka a migrace 0049 mají statický přezkum; mobilní DAO běželo s paměťovým výrazovým nosičem, nikoli se skutečným Drift. Vybraná push větev SyncService je ověřena zvlášť a neuzavírá přezkum celého měnícího se souboru.

## Modul `mobile/lib/core/services/app_event_logger.dart`

<a id="symbol-fd75fadbd9478e7f"></a>
### `AppEventLogger`

**ID:** `SYMBOL-fd75fadbd9478e7f` · **Umístění:** `mobile/lib/core/services/app_event_logger.dart:10`

```dart
class AppEventLogger
```

Zapisuje doplňkové události používání do místní databázové fronty.

**Vstupy, výsledek, účinky a meze:** Singleton je registrován v hlavním isolátu. Události vznikají jen na zapojených volajících místech; název catch-all neznamená automatické sledování všech obrazovek. Payload se JSON serializuje bez filtrů tajemství nebo klinických údajů.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-ee02d5f5258c2eb3"></a>
### `AppEventLogger.new`

**ID:** `SYMBOL-ee02d5f5258c2eb3` · **Umístění:** `mobile/lib/core/services/app_event_logger.dart:24`

```dart
AppEventLogger(this._db)
```

Přijme existující AppDatabase pro následné lokální zápisy.

**Vstupy, výsledek, účinky a meze:** Neotevírá síť a nezjišťuje souhlas. Životní cyklus databáze a účtu zajišťuje DI/aplikační infrastruktura.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-87b795d26663af73"></a>
### `AppEventLogger._dao`

**ID:** `SYMBOL-87b795d26663af73` · **Umístění:** `mobile/lib/core/services/app_event_logger.dart:29`

```dart
AppEventLogDao get _dao
```

Vrátí appEventLogDao z předané databáze.

**Vstupy, výsledek, účinky a meze:** Bez samostatné cache nebo vytváření DAO pro každý event; getter sám nic neukládá.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-6d0e911182af82fe"></a>
### `AppEventLogger.log`

**ID:** `SYMBOL-6d0e911182af82fe` · **Umístění:** `mobile/lib/core/services/app_event_logger.dart:31`

```dart
Future<void> log(String eventType, {Map<String, dynamic>? payload})
```

Vytvoří UUID, UTC čas eventu a místní auditní časy a awaituje vložení do fronty.

**Vstupy, výsledek, účinky a meze:** Payload null zachová, jinak jsonEncode libovolné mapy. Chybu serializace či DAO loguje do debug a potlačí; není retry. Budoucí volající může Future čekat, současní typičtí volající jej používají unawaited. Lokální zápis nepředstavuje odeslání ani souhlas na serveru.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

## Modul `mobile/lib/data/local/dao/app_event_log_dao.dart`

<a id="symbol-dfa1328d0e56d1d0"></a>
### `AppEventLogDao`

**ID:** `SYMBOL-dfa1328d0e56d1d0` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:7`

```dart
class AppEventLogDao
```

Zprostředkuje vložení, výběr čekajících, potvrzení a místní úklid eventů.

**Vstupy, výsledek, účinky a meze:** Pracuje s aktuální AppDatabase. Tabulka nemá vlastní user_id; oddělení účtů závisí na širší správě místní DB. Není to DAO technické ErrorTelemetry fronty v preferencích.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-5c9fa54023e4baa4"></a>
### `AppEventLogDao.new`

**ID:** `SYMBOL-5c9fa54023e4baa4` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:12`

```dart
AppEventLogDao(super.db)
```

Naváže DAO na předanou databázi přes DatabaseAccessor.

**Vstupy, výsledek, účinky a meze:** Generovaný mixin zpřístupní tabulku. Konstruktor neprovádí přenos nebo vlastní mazání.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-85522beaf0ff583e"></a>
### `AppEventLogDao.insertEvent`

**ID:** `SYMBOL-85522beaf0ff583e` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:14`

```dart
Future<int> insertEvent(AppEventLogsTableCompanion entry)
```

Vloží předaný companion a vrátí localId.

**Vstupy, výsledek, účinky a meze:** Používá běžný insert, bez conflict replacement a bez vlastní catch. AppEventLogger chybu zachytí o vrstvu výš.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-fd561028c82832be"></a>
### `AppEventLogDao.getPending`

**ID:** `SYMBOL-fd561028c82832be` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:19`

```dart
Future<List<AppEventLogRow>> getPending({int limit = 200})
```

Vybere nejstarší pending eventy, výchozí limit 200.

**Vstupy, výsledek, účinky a meze:** Řadí eventTs vzestupně, další pořadí při shodě není určeno. Limit parametr dále nevaliduje. Nevybírá synced a neoznačuje nic jako právě odesílané; bez samostatného zámku může další čtení vidět stejné řádky.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-a92694f8181f0b8b"></a>
### `AppEventLogDao.getPending.@where:1`

**ID:** `SYMBOL-a92694f8181f0b8b` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:22`

```dart
(t)
```

Omezí výběr na přesný syncStatus pending.

**Vstupy, výsledek, účinky a meze:** Jiné textové hodnoty ani synced se neodešlou touto cestou. Predikát nemá vlastníka účtu.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-2d989b69f29e893f"></a>
### `AppEventLogDao.getPending.@callback:1`

**ID:** `SYMBOL-2d989b69f29e893f` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:23`

```dart
(t)
```

Určí rostoucí řazení podle eventTs.

**Vstupy, výsledek, účinky a meze:** Použije klientský čas události, nikoli createdAtLocal nebo localId. Srovnání s přesným pořadím událostí při shodném čase není zaručeno.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-d58a5e67aff2e0f0"></a>
### `AppEventLogDao.markSynced`

**ID:** `SYMBOL-d58a5e67aff2e0f0` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:28`

```dart
Future<int> markSynced({required int localId, int? serverId})
```

Označí konkrétní localId jako synced a nastaví serverId a updatedAtLocal.

**Vstupy, výsledek, účinky a meze:** ServerId default null je přítomná Value, takže může dřívější hodnotu vymazat. Vrátí počet aktualizovaných řádků; nula není automatickou výjimkou. Jednotlivé ACK zápisy SyncService nejsou jednou společnou transakcí.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-4cc279f59a113542"></a>
### `AppEventLogDao.markSynced.@where:1`

**ID:** `SYMBOL-4cc279f59a113542` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:31`

```dart
(t)
```

Vybere lokální řádek pouze podle localId.

**Vstupy, výsledek, účinky a meze:** Neověřuje předchozí pending stav ani idempotency_key. Širší oddělení účtu musí zajistit aktuální DB a synchronizační cyklus.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-ad14ba74a47889ad"></a>
### `AppEventLogDao.pruneSyncedOlderThan`

**ID:** `SYMBOL-ad14ba74a47889ad` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:41`

```dart
Future<int> pruneSyncedOlderThan(DateTime cutoff)
```

Fyzicky smaže starší již potvrzené události podle eventTs.

**Vstupy, výsledek, účinky a meze:** Přísné <cutoff; pending ponechá bez ohledu na stáří. Cutoff zadává volající, běžný push používá 14 dnů a chybu úklidu potlačí. Není samostatný pravidelný timer této metody.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-7e6ba064dd1b336d"></a>
### `AppEventLogDao.pruneSyncedOlderThan.@where:1`

**ID:** `SYMBOL-7e6ba064dd1b336d` · **Umístění:** `mobile/lib/data/local/dao/app_event_log_dao.dart:46`

```dart
(t)
```

Spojí podmínku synced s časem události před cutoff.

**Vstupy, výsledek, účinky a meze:** Obě podmínky musí platit. Přesně hraniční event i velmi starý pending řádek zůstávají.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

## Modul `mobile/lib/data/local/tables/app_event_logs_table.dart`

<a id="symbol-03d8d28488660fd2"></a>
### `AppEventLogsTable`

**ID:** `SYMBOL-03d8d28488660fd2` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:3`

```dart
class AppEventLogsTable
```

Definuje lokální frontu doplňkových eventů s JSON payloadem.

**Vstupy, výsledek, účinky a meze:** Přítomnost generovaného Drift schématu není důkazem serverového přijetí. Nemá user_id ani deklarovanou jedinečnost přenosového klíče. Tyto deklarace byly při tvorbě dokumentace přezkoumány staticky; skutečná Drift migrace se zde nespouštěla.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-d0bb0824e9af07d5"></a>
### `AppEventLogsTable.tableName`

**ID:** `SYMBOL-d0bb0824e9af07d5` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:12`

```dart
String get tableName
```

Určí SQL název app_event_logs.

**Vstupy, výsledek, účinky a meze:** Odlišuje místní tabulku od serverového app_event_log; není veřejnou API cestou.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-30ea84ca10b720e5"></a>
### `AppEventLogsTable.localId`

**ID:** `SYMBOL-30ea84ca10b720e5` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:15`

```dart
IntColumn get localId
```

Definuje automaticky rostoucí místní primární klíč.

**Vstupy, výsledek, účinky a meze:** Používá jej markSynced. Nemá význam serverového ID ani identity účtu.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-b46bd8c8e8d86a79"></a>
### `AppEventLogsTable.serverId`

**ID:** `SYMBOL-b46bd8c8e8d86a79` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:16`

```dart
IntColumn get serverId
```

Definuje nullable číselný serverový identifikátor.

**Vstupy, výsledek, účinky a meze:** Batch response jednotlivá ID nevrací, takže běžné markSynced ponechá null. Null zde neznamená nesynchronizováno; rozhoduje syncStatus.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-ce95f74ad079966c"></a>
### `AppEventLogsTable.eventType`

**ID:** `SYMBOL-ce95f74ad079966c` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:18`

```dart
TextColumn get eventType
```

Omezuje název události na 1–60 znaků.

**Vstupy, výsledek, účinky a meze:** Textový sloupec bez enum allowlistu. Význam payloadu je dán volajícím, nikoli validátorem této tabulky.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-d986a43a624f0d49"></a>
### `AppEventLogsTable.eventTs`

**ID:** `SYMBOL-d986a43a624f0d49` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:22`

```dart
DateTimeColumn get eventTs
```

Uchovává klientský okamžik události jako DateTime.

**Vstupy, výsledek, účinky a meze:** Logger zapisuje UTC. Používá se pro pořadí čekajících a místní retenci; datum vložení je samostatné.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-2329906955a6ae59"></a>
### `AppEventLogsTable.payload`

**ID:** `SYMBOL-2329906955a6ae59` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:25`

```dart
TextColumn get payload
```

Uchovává volitelný JSON v textovém sloupci.

**Vstupy, výsledek, účinky a meze:** Deklarace neověřuje syntaxi JSON ani tvar objektu. Logger zapisuje mapu, ale jiný nebo poškozený zdroj může vložit jiný text; přenos se jej pokusí dekódovat.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-f6001c5c97c532fc"></a>
### `AppEventLogsTable.idempotencyKey`

**ID:** `SYMBOL-f6001c5c97c532fc` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:28`

```dart
TextColumn get idempotencyKey
```

Uchovává UUID vytvořený při místním logování.

**Vstupy, výsledek, účinky a meze:** Lokální textový sloupec sám nevyhlašuje unique ani limit 64. Server deduplikuje dvojici účtu a tohoto klíče; při retry se klíč nemění.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-6b61653b1517e386"></a>
### `AppEventLogsTable.syncStatus`

**ID:** `SYMBOL-6b61653b1517e386` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:31`

```dart
TextColumn get syncStatus
```

Nastaví nové události do textového stavu pending.

**Vstupy, výsledek, účinky a meze:** Synced nastavuje DAO po posouzení odpovědi. Nejde o enum constraint, počet retry nebo garanci dokončení celého synchronizačního cyklu.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-3bc42dcb160a1e2f"></a>
### `AppEventLogsTable.createdAtLocal`

**ID:** `SYMBOL-3bc42dcb160a1e2f` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:35`

```dart
DateTimeColumn get createdAtLocal
```

Uchovává místní čas vytvoření řádku dodaný volajícím.

**Vstupy, výsledek, účinky a meze:** Bez serverového defaultu v této deklaraci. Logger jej získává samostatným DateTime.now(), proto nemusí být bitově shodný s eventTs.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-8ccf5f31e112f1a5"></a>
### `AppEventLogsTable.updatedAtLocal`

**ID:** `SYMBOL-8ccf5f31e112f1a5` · **Umístění:** `mobile/lib/data/local/tables/app_event_logs_table.dart:36`

```dart
DateTimeColumn get updatedAtLocal
```

Uchovává místní čas poslední změny stavu řádku.

**Vstupy, výsledek, účinky a meze:** Dodává jej logger při vytvoření a DAO při markSynced. Serverová retence jej nepoužívá.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

