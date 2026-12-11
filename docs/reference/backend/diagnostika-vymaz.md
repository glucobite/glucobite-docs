# Úložiště diagnostiky a výmaz při odvolání

[Reference](../README.md) · [Výmaz a počty diagnostiky](../../technika/diagnostika-vymaz.md) · [Souhlasy](../../technika/souhlasy-server.md)

Úplná reference tří modulů: model, repository a dvoufázový úklid. Sedmnáct symbolů je vysvětleno v kontextu souhlasu a provozních přehledů.

## Modul `backend/models/app_error_log.py`

<a id="symbol-dbae11fcb6d862a1"></a>
### `AppErrorLog`

**ID:** `SYMBOL-dbae11fcb6d862a1` · **Umístění:** `backend/models/app_error_log.py:62`

```python
AppErrorLog(Base)
```

ORM model jedné uložené skupiny diagnostických událostí: technické třídicí sloupce a volitelný zašifrovaný detail. Vlastní user_id je nullable; stejná tabulka obsahuje mobilní i serverové zdroje.

**Vstupy, výsledek, účinky a meze:** Čas occurred_at patří události, created_at přijetí do DB a retenci. occurrence_count je počet událostí v řádku, nikoli počet uživatelů. Typované technické údaje jsou nešifrované; validaci a redakci provádí služba před repository. FK users.id má CASCADE, idempotence vlastníka je UNIQUE(user_id,idempotency_key), systémových řádků parciální UNIQUE(idempotency_key) WHERE user_id IS NULL. Model deklaruje indexy pro vlastníka/čas, retenci, fingerprint a zdroj/čas; nenahrazuje provedenou migraci. Používají repository, služba a úklid. SQLite nosič ověřil dotazy, ne PostgreSQL migrace ani právní anonymitu.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

## Modul `backend/repositories/app_error_log_repo.py`

<a id="symbol-b1340e0b1f81fda8"></a>
### `AppErrorLogRepository`

**ID:** `SYMBOL-b1340e0b1f81fda8` · **Umístění:** `backend/repositories/app_error_log_repo.py:53`

```python
AppErrorLogRepository()
```

Sdružuje SQL nad AppErrorLog: dávkové vložení, slučování serverových událostí, uživatelský výpis, agregace, smazání mobilních řádků a odstranění vazby serverových řádků na účet.

**Vstupy, výsledek, účinky a meze:** Přebírá session od služby/volajícího a nevlastní commit. Vrácené počty rozlišují řádky a výskyty. Validaci klientského obsahu zajišťuje AppErrorService, řízení souhlasu jiné vrstvy; repository sama není autorizační branou. Používá ji AppErrorService, diagnostics_purge, admin_dashboard_service a flush telemetrie.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-4efef80a1d039533"></a>
### `AppErrorLogRepository.__init__`

**ID:** `SYMBOL-4efef80a1d039533` · **Umístění:** `backend/repositories/app_error_log_repo.py:54`

```python
__init__(self, db: AsyncSession) -> None
```

Uchová předanou databázovou session v self.db pro všechny následné operace.

**Vstupy, výsledek, účinky a meze:** Bez dotazu, ověření souhlasu nebo vytvoření nové transakce. Životní cyklus a commit zůstávají volajícímu.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-df153ff23c8b2517"></a>
### `AppErrorLogRepository.create_batch_bulk`

**ID:** `SYMBOL-df153ff23c8b2517` · **Umístění:** `backend/repositories/app_error_log_repo.py:57`

```python
create_batch_bulk(self, rows: list[dict]) -> int
```

Prázdnou dávku vrátí jako 0; u každého vstupního slovníku vytvoří kopii se zašifrovaným detail a sestaví jeden PostgreSQL INSERT s DO NOTHING při konfliktu dvojice user_id/idempotency_key.

**Vstupy, výsledek, účinky a meze:** Vrací počet skutečně vrácených ID, tedy nových řádků; opakování klíče nezvyšuje occurrence_count. Vstupní slovníky nemění. Chyba encrypt_json nastane před execute a šíří se; chybějící detail předává jako None. Bez commitu a bez rozdělení řádků podle vlastníka. Určeno pro mobilní ingest; PostgreSQL příkaz byl pouze kompilován, šifrovací závislost byla explicitní náhrada.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-5848511053a16320"></a>
### `AppErrorLogRepository.upsert_system_rows`

**ID:** `SYMBOL-5848511053a16320` · **Umístění:** `backend/repositories/app_error_log_repo.py:85`

```python
upsert_system_rows(self, rows: list[dict]) -> int
```

Rozdělí serverovou dávku na řádky s user_id=None a s nenulovým vlastníkem; každou neprázdnou skupinu předá _upsert s odpovídajícím arbitrem konfliktu.

**Vstupy, výsledek, účinky a meze:** Vrací součet vložených a aktualizovaných řádků z RETURNING, ne součet výskytů. Neznámé/chybějící user_id patří podle get do systémové skupiny. Vykoná nejvýše dva INSERTy, nejprve anonymní skupinu; pokud druhý selže, vlastní rollback neprovádí. Volá flush telemetrie; samotné rozdělení neověřuje souhlas ani povolený source.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-ca6d158b6a57f460"></a>
### `AppErrorLogRepository._upsert`

**ID:** `SYMBOL-ca6d158b6a57f460` · **Umístění:** `backend/repositories/app_error_log_repo.py:127`

```python
_upsert(self, rows: list[dict], *, system: bool) -> int
```

Zašifruje detail každého řádku a sestaví serverový INSERT s DO UPDATE: přičte occurrence_count, ponechá dřívější occurred_at a první nenulový detail.

**Vstupy, výsledek, účinky a meze:** system=True používá parciální index klíče pro user_id IS NULL. system=False používá pojmenovanou vazbu uq_app_error_log_idem a UPDATE dovolí pouze existujícím serverovým zdrojům; kolidující mobilní řádek nepřepíše. Ostatní sloupce včetně created_at se při konfliktu neaktualizují. Šifrování se volá i pro kandidáta, jehož detail pak COALESCE nepřevezme. Vlastní SQL chyby se šíří, bez commitu; ověřena struktura PostgreSQL příkazu, nikoli jeho vykonání.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-789e09dbc63b00a3"></a>
### `AppErrorLogRepository.list_recent`

**ID:** `SYMBOL-789e09dbc63b00a3` · **Umístění:** `backend/repositories/app_error_log_repo.py:162`

```python
list_recent(self, user_id: int, since: Optional[datetime]=None, limit: int=100) -> list[AppErrorLog]
```

Vybere řádky konkrétního vlastníka a zároveň vyloučí server_exception, server_log a server_task; volitelně omezí occurred_at >= since, řadí sestupně a uplatní limit (výchozí 100).

**Vstupy, výsledek, účinky a meze:** Vrací ORM objekty v seznamu; detail zde nedešifruje. Tím ani serverový řádek se stejným user_id nepronikne do výpisu mobilních chyb. Při shodném occurred_at není dodatečné pořadí určeno. Samotná metoda neověřuje rozsah limitu/dnů; HTTP jej omezuje jinde. Používá GET app-errors/recent.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-fb790dbf5249da79"></a>
### `AppErrorLogRepository.aggregate`

**ID:** `SYMBOL-fb790dbf5249da79` · **Umístění:** `backend/repositories/app_error_log_repo.py:185`

```python
aggregate(self, group_by: str, since: datetime, *, user_id: Optional[int]=None, limit: int=25, sources: Optional[set]=None, exclude_sources: Optional[set]=None) -> list[tuple]
```

Seskupí řádky od včetně since podle jedné z 12 povolených kategorií; vrátí klíč, počet řádků, součet výskytů, první/poslední čas, šest nezávislých minimálních vzorků a počet různých modelů zařízení.

**Vstupy, výsledek, účinky a meze:** Výsledek je seznam 12prvkových n-tic, řazený podle SUM(occurrence_count) sestupně, výchozí limit 25. user_id=None znamená všechny vlastníky. Neprázdné sources a exclude_sources přidávají IN/NOT IN; prázdná množina filtr nepřidá. Neznámý group_by vyvolá KeyError před SQL. MIN vzorky nemusí pocházet ze stejného záznamu; device_variants počítá odlišné nenulové modely, nikoli osoby nebo kusy telefonů. Volají diagnostická služba a dohled; žádný zápis.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-8a188789705d1c4f"></a>
### `AppErrorLogRepository.totals`

**ID:** `SYMBOL-8a188789705d1c4f` · **Umístění:** `backend/repositories/app_error_log_repo.py:242`

```python
totals(self, since: datetime, *, user_id: Optional[int]=None, sources: Optional[set]=None, exclude_sources: Optional[set]=None) -> tuple[int, int]
```

Vrátí dvojici počet řádků a součet occurrence_count od včetně since s volitelným vlastníkem a zdrojovými filtry.

**Vstupy, výsledek, účinky a meze:** Prázdný výběr i nulové agregované hodnoty normalizuje na int 0. user_id=None je platformní součet; prázdné sources/exclude_sources neomezují. Bez vylučovacího filtru se započítají i serverové řádky, včetně řádků se jmenovkou. Nekontroluje souhlas; rozsah volí služba/dohled.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-3fcd9122b56de6b9"></a>
### `AppErrorLogRepository.delete_for_user`

**ID:** `SYMBOL-3fcd9122b56de6b9` · **Umístění:** `backend/repositories/app_error_log_repo.py:267`

```python
delete_for_user(self, user_id: int) -> int
```

DELETE omezuje na konkrétní user_id a zdroje mimo tři serverové kategorie; vrací int(rowcount or 0).

**Vstupy, výsledek, účinky a meze:** Odstraní vlastní mobilní diagnostiku, ne serverové provozní řádky ani data jiného účtu. Opakování po úspěšném výmazu vrací 0. SQL chyby se šíří a commit/savepoint musí zajistit volající: buď consent purge, nebo samostatná DELETE route.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-bc56102721dd39ee"></a>
### `AppErrorLogRepository.unlink_server_rows_for_user`

**ID:** `SYMBOL-bc56102721dd39ee` · **Umístění:** `backend/repositories/app_error_log_repo.py:289`

```python
unlink_server_rows_for_user(self, user_id: int) -> int
```

UPDATE vyhledá serverové zdroje konkrétního user_id a nastaví user_id=None i idempotency_key=concat(anon:,id). Vrací počet změněných řádků.

**Vstupy, výsledek, účinky a meze:** Nový klíč je jedinečný podle primárního ID a neobsahuje původní suffix uživatele. Nezruší výskyty, fingerprint ani detail a neslučuje řádky. Opakování vrací 0, protože user_id už neodpovídá. Bez vlastní transakční ochrany/commitu. Volají purge před i po commitu odvolání a samostatný výmaz diagnostiky; jde o odstranění těchto identifikátorů, nikoli důkaz úplné anonymity celého obsahu.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

## Modul `backend/services/diagnostics_purge.py`

<a id="symbol-b410c965204f72e4"></a>
### `purge_diagnostics_for_user`

**ID:** `SYMBOL-b410c965204f72e4` · **Umístění:** `backend/services/diagnostics_purge.py:51`

```python
purge_diagnostics_for_user(db: AsyncSession, user_id: int) -> int
```

Při odvolání analytics_diagnostics nejprve invaliduje paměťovou vazbu přes on_consent_revoked, potom ve dvou samostatných savepointech smaže vlastní mobilní řádky a odpojí vlastní serverové řádky.

**Vstupy, výsledek, účinky a meze:** Vrací jen počet smazaných mobilních řádků. Každý databázový krok samostatně zachytává Exception; druhý pokračuje i po selhání prvního. Při nenulovém výsledku kteréhokoli kroku zapisuje audit diagnostics.purged s oběma počty. Tento audit je mimo zachytávací blok a jeho chyba se šíří před commitem ConsentService.revoke. Bez vlastního commitu; komentář o zachycení každé chyby proto není absolutní zárukou.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-254d2db48fdcf3aa"></a>
### `purge_diagnostics_for_user.lambda#1`

**ID:** `SYMBOL-254d2db48fdcf3aa` · **Umístění:** `backend/services/diagnostics_purge.py:75`

```python
lambda repo
```

Uzávěr předaný prvnímu _run_step vyvolá repo.delete_for_user pro zachycené user_id.

**Vstupy, výsledek, účinky a meze:** Vrací awaitable s počtem mobilních smazaných řádků. Session a ochranu savepointu přidá _run_step; callback sám chyby nezachytí.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-9284ab04034d1cb3"></a>
### `purge_diagnostics_for_user.lambda#2`

**ID:** `SYMBOL-9284ab04034d1cb3` · **Umístění:** `backend/services/diagnostics_purge.py:81`

```python
lambda repo
```

Uzávěr druhého _run_step vyvolá repo.unlink_server_rows_for_user pro stejného vlastníka.

**Vstupy, výsledek, účinky a meze:** Vrací awaitable s počtem serverových řádků zbavených vazby a uživatelského klíče. Je nezávislý na úspěchu předchozího smazání, ochranu doplňuje _run_step.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-ea314abd59576e02"></a>
### `after_revoke_committed`

**ID:** `SYMBOL-ea314abd59576e02` · **Umístění:** `backend/services/diagnostics_purge.py:104`

```python
after_revoke_committed(db: AsyncSession, user_id: int) -> int
```

Po potvrzeném odvolání znovu invaliduje paměťový souhlas/buffer a provede další odpojení serverových řádků, které mohly dosednout v mezidobí.

**Vstupy, výsledek, účinky a meze:** Nenulový počet z _run_step commitne a vrátí; nula další commit nevyvolá. Chyby hooku ignoruje, chybu odpojovacího kroku zachytí _run_step. Chybu následného commitu zachytí, zkusí rollback, ignoruje i jeho chybu, varuje a vrátí 0. Běžné selhání SQL tedy nepřerušuje revoke před deníkem; dřívější test celé závislosti byl umělou řídicí poruchou. Logování není zvlášť chráněné a úplný souběh collector/DB se tímto nosičem neověřil.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-30cdf66e0daa1024"></a>
### `after_revoke_committed.lambda#1`

**ID:** `SYMBOL-30cdf66e0daa1024` · **Umístění:** `backend/services/diagnostics_purge.py:133`

```python
lambda repo
```

Uzávěr dodatečného kroku po commitu znovu volá unlink_server_rows_for_user pro daný účet.

**Vstupy, výsledek, účinky a meze:** Stejná idempotentní operace jako před commitem; výsledek určuje, zda nadřazený helper provede ještě jeden commit. Nemění samotný řádek souhlasu.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

<a id="symbol-81335ddf12e98a27"></a>
### `_run_step`

**ID:** `SYMBOL-81335ddf12e98a27` · **Umístění:** `backend/services/diagnostics_purge.py:153`

```python
_run_step(step: str, user_id: int, db: AsyncSession, action) -> int
```

Otevře begin_nested a zavolá předanou async akci nad novým AppErrorLogRepository stejné session.

**Vstupy, výsledek, účinky a meze:** Úspěch vrací počet akce; Exception z vytvoření savepointu, akce i ukončení bloku loguje pod diagnostics.purge_failed s krokem a vrátí 0. Chyba loggeru není obalena. Představuje lokální transakční hranici, nikoli vlastní commit celého odvolání. SQLite ověření zahrnulo savepointy a rollback vnější transakce, PostgreSQL integrace zůstává samostatná.

**Souvislosti:** [Kontext diagnostického úložiště a výmazu](../../technika/diagnostika-vymaz.md) spojuje ingest/slučování, výpis, dohled a odvolání. [Brány](../../technika/souhlasove-brany.md) rozhodují o přijetí nových dat; tato vrstva vlastní dotazy a úklid již uložených řádků. Přesné meze SQLite/kompilace SQL a náhrad závislostí jsou uvedeny v kapitole ověření.

