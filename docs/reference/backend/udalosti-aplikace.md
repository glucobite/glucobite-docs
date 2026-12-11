# Události aplikace: server, schémata, SQL a retenční index

[Reference](../README.md) · [Události aplikace](../../technika/udalosti-aplikace.md) · [API](../../api/operace/app_events.md)

Úplné karty uvedených modulů. Celé dokumentační ověření:46nových symbolů,37serverových a30mobilních izolovaných kontrol. Lokální tabulka a migrace 0049 mají statický přezkum; mobilní DAO běželo s paměťovým výrazovým nosičem, nikoli se skutečným Drift. Vybraná push větev SyncService je ověřena zvlášť a neuzavírá přezkum celého měnícího se souboru.

## Modul `backend/services/app_event_service.py`

<a id="symbol-ae280c9b32f2d350"></a>
### `AppEventService`

**ID:** `SYMBOL-ae280c9b32f2d350` · **Umístění:** `backend/services/app_event_service.py:13`

```python
AppEventService()
```

Řídí dávkové ukládání doplňkových událostí aplikace a deleguje jejich čtení.

**Vstupy, výsledek, účinky a meze:** Vlastní session/repository, nepřidává samostatný audit každé dávky. Události mohou obsahovat zdravotní kontext; nejde o automaticky redigovanou technickou diagnostiku app-errors.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-a22d2f20f45e6c99"></a>
### `AppEventService.__init__`

**ID:** `SYMBOL-a22d2f20f45e6c99` · **Umístění:** `backend/services/app_event_service.py:29`

```python
__init__(self, db: AsyncSession) -> None
```

Naváže repository na předanou session.

**Vstupy, výsledek, účinky a meze:** Bez dotazu, přihlášení či souhlasu. Vlastníka dodává route podle ověřeného účtu.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-0a0e3a71805fc053"></a>
### `AppEventService.create_batch`

**ID:** `SYMBOL-0a0e3a71805fc053` · **Umístění:** `backend/services/app_event_service.py:33`

```python
create_batch(self, items: list[AppEventItem], user_id: int) -> tuple[int, int, list[RejectedItem]]
```

Vybere první položku každého klíče v dávce a pokusí se o jeden hromadný INSERT.

**Vstupy, výsledek, účinky a meze:** Duplicitní klíče v dávce počítá jako duplicate, původní indexy ponechá pro rejected. SQL konflikty doplní duplicate_count. Chyba insertu rollbackne a vrátí plný str(exc) pro každý pending index; i to vede z route k201. Commit jen při accepted>0, jeho chyba je mimo catch. Neprovádí normalizaci klinického payloadu ani redakci důvodu odmítnutí.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-d30da5f5a4566cf7"></a>
### `AppEventService.list_since`

**ID:** `SYMBOL-d30da5f5a4566cf7` · **Umístění:** `backend/services/app_event_service.py:102`

```python
list_since(self, user_id: int, since: Optional[datetime]=None, limit: int=500)
```

Předá vlastníka, volitelný čas a limit do repository.

**Vstupy, výsledek, účinky a meze:** Žádné doplňující stránkování, časová normalizace nebo dešifrování; výsledek může obsahovat šifrovaný payload až do routeru.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

## Modul `backend/repositories/app_event_log_repo.py`

<a id="symbol-206b48d978028bc0"></a>
### `AppEventLogRepository`

**ID:** `SYMBOL-206b48d978028bc0` · **Umístění:** `backend/repositories/app_event_log_repo.py:15`

```python
AppEventLogRepository()
```

Soustřeďuje SQL čtení a zápis uživatelského app_event_log.

**Vstupy, výsledek, účinky a meze:** Šifruje payload na hranici zápisu. Commit patří službě; get/list jsou scoped předaným user_id. Sám neověřuje, kdo smí dané ID předat.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-222e2a769e4d08d7"></a>
### `AppEventLogRepository.__init__`

**ID:** `SYMBOL-222e2a769e4d08d7` · **Umístění:** `backend/repositories/app_event_log_repo.py:18`

```python
__init__(self, db: AsyncSession) -> None
```

Uloží databázovou session pro pozdější dotazy.

**Vstupy, výsledek, účinky a meze:** Bez I/O, vlastní transakce nebo konfigurace šifrování.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-15d4e12dd0bf69bf"></a>
### `AppEventLogRepository.get_by_idempotency_key`

**ID:** `SYMBOL-15d4e12dd0bf69bf` · **Umístění:** `backend/repositories/app_event_log_repo.py:21`

```python
get_by_idempotency_key(self, user_id: int, idempotency_key: str) -> Optional[AppEventLog]
```

Najde řádek podle dvojice vlastníka a přenosového klíče.

**Vstupy, výsledek, účinky a meze:** Vrátí ORM záznam nebo None; scalar_one_or_none spoléhá na unikátní omezení. Payload zde nedešifruje. Hromadná cesta již před každým řádkem tento dotaz nevolá.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-7660690e7fb68672"></a>
### `AppEventLogRepository.create`

**ID:** `SYMBOL-7660690e7fb68672` · **Umístění:** `backend/repositories/app_event_log_repo.py:32`

```python
create(self, user_id: int, event_type: str, event_ts: datetime, idempotency_key: str, payload: Optional[dict]=None) -> AppEventLog
```

Vloží jeden ORM event po zašifrování payloadu a načte serverové hodnoty.

**Vstupy, výsledek, účinky a meze:** Přidá objekt, awaituje flush a refresh, vrátí ORM. Neprovádí commit ani vlastní conflict handling; chyba šifrování nastane před add. None payload předá šifrovací funkci stejně jako ostatní hodnoty.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-330317c57950562c"></a>
### `AppEventLogRepository.create_batch_bulk`

**ID:** `SYMBOL-330317c57950562c` · **Umístění:** `backend/repositories/app_event_log_repo.py:56`

```python
create_batch_bulk(self, rows: list[dict]) -> int
```

Zašifruje payloady a vloží dávku s DO NOTHING při konfliktu vlastníka a klíče.

**Vstupy, výsledek, účinky a meze:** Prázdno vrátí 0 bez dotazu. Kopíruje vstupní slovníky, všechny encrypt operace proběhnou před execute. RETURNING id určuje počet nových řádků. Duplicitní payload nepřepíše starý. Nemá commit, per-item flush/refresh ani samostatnou redakci textu.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-49e865c59ba5ab5e"></a>
### `AppEventLogRepository.list_since`

**ID:** `SYMBOL-49e865c59ba5ab5e` · **Umístění:** `backend/repositories/app_event_log_repo.py:94`

```python
list_since(self, user_id: int, since: Optional[datetime]=None, limit: int=500) -> list[AppEventLog]
```

Vrátí nejvýše limit vlastních řádků v rostoucím klientském event_ts.

**Vstupy, výsledek, účinky a meze:** Since je striktní event_ts>since, ne >=. Pořadí nemá druhý klíč ID. Časový kurzor proto může přeskočit další řádky se shodným event_ts, pokud shoda přesáhne limit. Bez časového omezení začíná od nejstaršího dostupného záznamu.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

## Modul `backend/routers/app_events.py`

<a id="symbol-d23447b1317e800b"></a>
### `_service`

**ID:** `SYMBOL-d23447b1317e800b` · **Umístění:** `backend/routers/app_events.py:31`

```python
_service(db: AsyncSession=Depends(get_db)) -> AppEventService
```

Dodá AppEventService nad session od get_db.

**Vstupy, výsledek, účinky a meze:** FastAPI dependency bez samostatné práce s účtem; route používá get_current_user.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-d663490f3ec35680"></a>
### `create_events_batch`

**ID:** `SYMBOL-d663490f3ec35680` · **Umístění:** `backend/routers/app_events.py:47`

```python
create_events_batch(data: AppEventsBatchCreate, current_user=Depends(get_current_user), service: AppEventService=Depends(_service)) -> AppEventsBatchResponse
```

Přijme dávku událostí a vrátí 201 s počty přijetí a odmítnutými indexy.

**Vstupy, výsledek, účinky a meze:** Povinný AppEventsBatchCreate, vlastník z tokenu, brána care_analytics podle společného require_consent a režimu vynucování. Stav 201 se nemění podle počtu odmítnutí. Samostatný app-errors limiter zde není připojen.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-7921fb49b86f1b54"></a>
### `list_events`

**ID:** `SYMBOL-7921fb49b86f1b54` · **Umístění:** `backend/routers/app_events.py:68`

```python
list_events(since: Optional[datetime]=Query(None, description='ISO8601 timestamp'), limit: int=Query(default=500, ge=1, le=1440), current_user=Depends(get_current_user), service: AppEventService=Depends(_service)) -> AppEventsCursorResponse
```

Vrátí vlastní události a dešifruje payload mimo ORM.

**Vstupy, výsledek, účinky a meze:** Since je Optional datetime, nikoli AwareDatetime, tedy samotná query validace přijme i čas bez pásma. Limit 1–1440, default 500. Každý řádek převede na AppEventRead a dešifruje; jedna chyba může přerušit celý výpis. Next_cursor vždy None, přestože popis kontraktu uvádí kurzorovou paginaci.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

## Modul `backend/schemas/app_event.py`

<a id="symbol-448c66d22b3727f4"></a>
### `AppEventItem`

**ID:** `SYMBOL-448c66d22b3727f4` · **Umístění:** `backend/schemas/app_event.py:6`

```python
AppEventItem(BaseModel)
```

Validuje krátký typ, čas, volitelný objekt a přenosový klíč jedné události.

**Vstupy, výsledek, účinky a meze:** Event_type1–60 a klíč 1–64 znaků, event_ts povinně s pásmem. Payload může být null nebo libovolný vnořený dict bez diagnostického allowlistu. Whitespace typ projde minimální délkou. Schéma neurčuje jednotky v payloadu; význam závisí na konkrétním event_type.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-5a7b1a5fd460371e"></a>
### `AppEventsBatchCreate`

**ID:** `SYMBOL-5a7b1a5fd460371e` · **Umístění:** `backend/schemas/app_event.py:15`

```python
AppEventsBatchCreate(BaseModel)
```

Vyžaduje neprázdný seznam nejvýše 500 platných událostí.

**Vstupy, výsledek, účinky a meze:** Jediná schema-invalid položka odmítne celý požadavek před servisním rejected_items. Mobilní DAO vybírá default 200 čekajících, tedy méně než API maximum.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-f4f9849e7aef73b5"></a>
### `RejectedItem`

**ID:** `SYMBOL-f4f9849e7aef73b5` · **Umístění:** `backend/schemas/app_event.py:21`

```python
RejectedItem(BaseModel)
```

Označí odmítnutou položku původního pole jejím indexem a důvodem.

**Vstupy, výsledek, účinky a meze:** Index je int, reason String; model sám neomezuje rozsah indexu ani délku důvodu. Sdílí se s app-errors a dalšími dávkovými kontrakty. Správný význam indexu musí zajistit handler/služba.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-79b61cb9ce8a5cd0"></a>
### `AppEventsBatchResponse`

**ID:** `SYMBOL-79b61cb9ce8a5cd0` · **Umístění:** `backend/schemas/app_event.py:26`

```python
AppEventsBatchResponse(BaseModel)
```

Předá počty nových a duplicitních řádků a seznam odmítnutí.

**Vstupy, výsledek, účinky a meze:** Accepted_count a duplicate_count počítají řádky, rejected_items používá indexy původní dávky od nuly. Ve schématu nejsou nezáporné meze čítačů. Přijetí 201 neznamená kladné accepted_count; mobil zde na rozdíl od ErrorTelemetry výsledek čte.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-895ce05572a7e7f7"></a>
### `AppEventRead`

**ID:** `SYMBOL-895ce05572a7e7f7` · **Umístění:** `backend/schemas/app_event.py:32`

```python
AppEventRead(BaseModel)
```

Definuje zobrazení jednoho uloženého eventu včetně přenosového klíče.

**Vstupy, výsledek, účinky a meze:** Id, typ, timezone-aware event_ts/created_at, volitelný payload a idempotency_key. From_attributes podporuje oddělený model z ORM. Vlastník se nevystavuje; router dešifruje payload až v tomto modelu.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-91e987558abda406"></a>
### `AppEventsCursorResponse`

**ID:** `SYMBOL-91e987558abda406` · **Umístění:** `backend/schemas/app_event.py:43`

```python
AppEventsCursorResponse(BaseModel)
```

Obaluje čtené položky, volitelný textový kurzor a serverový čas.

**Vstupy, výsledek, účinky a meze:** Původní route nastavuje next_cursor vždy None i při naplněném limitu. Model tedy umožňuje více než současná implementace. Prázdné items neříkají nic o dřívějších datech mimo since nebo již odstraněné retenci.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

## Modul `backend/migrations/versions/0049_app_event_log_retention_index.py`

<a id="symbol-30c0cd757dfb427b"></a>
### `upgrade`

**ID:** `SYMBOL-30c0cd757dfb427b` · **Umístění:** `backend/migrations/versions/0049_app_event_log_retention_index.py:24`

```python
upgrade() -> None
```

V migraci 0049 vytvoří index app_event_log.created_at pro retenční dotaz.

**Vstupy, výsledek, účinky a meze:** Předchůdce0048; index ix_app_event_log_created_at. Nemění payload, unikátní klíč ani data. Migrace byla čtena, nebyla provedena nad žádnou databází.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

<a id="symbol-800c621832f87741"></a>
### `downgrade`

**ID:** `SYMBOL-800c621832f87741` · **Umístění:** `backend/migrations/versions/0049_app_event_log_retention_index.py:30`

```python
downgrade() -> None
```

Odstraní index vytvořený migrací 0049.

**Vstupy, výsledek, účinky a meze:** Neobnovuje již smazaná data a nevypíná úklidovou funkci. Nemá vlastní kontrolu existence indexu; běží v režii Alembic.

**Souvislosti:** [Průchod události](../../technika/udalosti-aplikace.md) spojuje volající UI, lokální frontu, přenos, šifrování, idempotenci a retenci. [API](../../api/operace/app_events.md) rozlišuje odmítnutí a limitované čtení; [souhlasy](../../technika/souhlasy-server.md) vysvětlují care_analytics.

