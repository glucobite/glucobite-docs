# Reference serverových stavů zdrojů a částečného zápisu

[Reference](../README.md) · [Stavy](../../technika/stavy-zdroju-api.md) · [API](../../api/operace/data_sources.md)

Vlastník: serverové integrace. Celý router a čtyři schémata tvoří 11 karet.55 izolovaných kontrol původních těl a čtecích registrů/modelů ve skutečné RAM SQLite. Zápisová PG závislost nahrazena explicitním SQLite stagingem; autentizace, čas a log také nosiče. [Platnost](../../zmeny/vydani.md).

## Modul `backend/routers/data_sources.py`

<a id="symbol-79d4cde3575a637e"></a>
### `derive_state`

**ID:** `SYMBOL-79d4cde3575a637e` · **Umístění:** `backend/routers/data_sources.py:106`

```python
derive_state(*, intent: Optional[str], connected: Optional[bool], since: Optional[datetime], ever: Optional[bool], stale: Optional[bool], now: datetime) -> str
```

Z faktu připojení, záměru, přítomnosti kotvy a stáří vrací jeden z osmi stavů pro telefon.

**Vstupy, výsledek, účinky a meze:** Pořadí: dont_use, pause, connected=False, connected=None, ever=None, nikdy bez dat podle hranice 7 dní, stale, ok. Přesně 7 dní už není pending; budoucí since stále může být pending. Pure helper nenormalizuje naivní since a ever=True/stale=None skončí ok.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-9ebc7e7a65ce6360"></a>
### `derive_receiving_anyway`

**ID:** `SYMBOL-9ebc7e7a65ce6360` · **Umístění:** `backend/routers/data_sources.py:192`

```python
derive_receiving_anyway(*, intent: Optional[str], updated_at: Optional[datetime], last_data_at: Optional[datetime], stale: Optional[bool]) -> bool
```

Určuje doplňkový rozpor: nehlídaný zdroj má čerstvou kotvu novější než poslední uložená změna volby.

**Vstupy, výsledek, účinky a meze:** Vyžaduje pause/dont_use, obě razítka a stale is False; rovnost času nestačí. Naivní časy bere jako UTC. Nemění stav, watch ani volbu. Porovnává čas kotvy, nikoli obecně okamžik síťového doručení.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-9c417f6a38e7a931"></a>
### `_freshness_verdict`

**ID:** `SYMBOL-9c417f6a38e7a931` · **Umístění:** `backend/routers/data_sources.py:267`

```python
_freshness_verdict(spec: _wsr.WearableSourceSpec, db: AsyncSession, user_id: int, now: datetime) -> tuple[Optional[bool], Optional[bool], Optional[datetime]]
```

Podle FreshnessSpec načte kotvu a vrátí ever,stale,last_data_at.

**Vstupy, výsledek, účinky a meze:** Chybějící specifikace nebo chyba kotvy→trojiceNone; kotvaNone→False,False,None. Stale platí až pro věk větší než násobek intervalu. Budoucí kotva je čerstvá. Druh kotvy data/inserted zahodí; naivní čas doplní UTC.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-26115525a42681ab"></a>
### `_intent_rows`

**ID:** `SYMBOL-26115525a42681ab` · **Umístění:** `backend/routers/data_sources.py:311`

```python
_intent_rows(db: AsyncSession, user_id: int) -> dict[str, UserDataSource]
```

Načte všechny vlastní řádky UserDataSource pro odpověď včetně původu a updated_at.

**Vstupy, výsledek, účinky a meze:** Na rozdíl od tolerantního čtení registru nemá vlastní catch ani SAVEPOINT. Chyba tohoto druhého čtení může shodit GET i sestavení odpovědi po úspěšném PUT.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-1074e5e0deee1999"></a>
### `_build_response`

**ID:** `SYMBOL-1074e5e0deee1999` · **Umístění:** `backend/routers/data_sources.py:324`

```python
_build_response(db: AsyncSession, user_id: int) -> DataSourcesResponse
```

Poskládá seznam zdrojů v pořadí registru z vlastnictví, plných řádků záměru a samostatných kotev.

**Vstupy, výsledek, účinky a meze:** Kotvu čte při connected=True/watch=True i vždy při vypnutém watch. U nehlídaného zdroje ponechá last_data_at jen při receiving_anyway=True, jinak jej skryje. Hint a hint_key posílá společně pouze pro stale/never_arrived; výjimku detekce rozporu loguje a potlačí.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-eb34d9d0ada72db9"></a>
### `get_data_sources`

**ID:** `SYMBOL-eb34d9d0ada72db9` · **Umístění:** `backend/routers/data_sources.py:436`

```python
get_data_sources(db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> DataSourcesResponse
```

Přihlášenému uživateli vrátí aktuální popis vlastních wearable zdrojů.

**Vstupy, výsledek, účinky a meze:** Deleguje _build_response, bez stránkování, těla, commit nebo doplnění implicitních voleb. Autentizace patří get_current_user. Selhání přímo čtených záměrů se propaguje.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-f889e1e9e65a2eb0"></a>
### `put_data_sources`

**ID:** `SYMBOL-f889e1e9e65a2eb0` · **Umístění:** `backend/routers/data_sources.py:454`

```python
put_data_sources(body: DataSourcesPut, db: AsyncSession=Depends(get_db), current_user=Depends(get_current_user)) -> DataSourcesResponse
```

Validuje celou dávku částečných změn a teprve pak zapíše záměry s jedním commit.

**Vstupy, výsledek, účinky a meze:** Maximální délku 32 řeší schéma; handler kontroluje zdroj, intent a klientský set_by user/wizard. Duplicitní key má poslední hodnotu. Prázdná dávka jen čte. Po commit následuje log a nový přehled; jejich selhání může vrátit chybu i po uložené změně.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

## Modul `backend/schemas/data_sources.py`

<a id="symbol-118c499dfb62b9c4"></a>
### `DataSourceIntentIn`

**ID:** `SYMBOL-118c499dfb62b9c4` · **Umístění:** `backend/schemas/data_sources.py:37`

```python
DataSourceIntentIn(BaseModel)
```

Vstup jedné volby: povinný key délky 1–32, povinný intent délky 1–16 a volitelný set_by délky 1–16 neboNone.

**Vstupy, výsledek, účinky a meze:** Zakazuje dodatečná pole; konkrétní hodnoty povoluje až router podle registru. Řetězce netrimuje a neznámý key nebo intent se odmítne před zápisem celé dávky.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-83c155835ad9a64d"></a>
### `DataSourcesPut`

**ID:** `SYMBOL-83c155835ad9a64d` · **Umístění:** `backend/schemas/data_sources.py:59`

```python
DataSourcesPut(BaseModel)
```

Obálka sources s nejvýše 32 vstupními položkami; chybějící seznam znamená prázdný seznam.

**Vstupy, výsledek, účinky a meze:** Extra pole jsou zakázaná. Prázdný požadavek{} je přečtení aktuálního stavu bez commit, nikoli výmaz. Duplicitní klíče schéma samo neodmítá.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-0da38f44a31bdfa2"></a>
### `DataSourceOut`

**ID:** `SYMBOL-0da38f44a31bdfa2` · **Umístění:** `backend/schemas/data_sources.py:75`

```python
DataSourceOut(BaseModel)
```

Výstup obsahuje key,label,intent,set_by,updated_at,connected,state,since,last_data_at,receiving_anyway,hint,hint_key.

**Vstupy, výsledek, účinky a meze:** Connected je trojstav a časy mohou býtNone; receiving_anyway defaultFalse. State je obecný str, nikoli uzavřený enum. Watch se neposílá samostatně. Párovost rady a jejího klíče zajišťuje builder, ne Pydantic validator.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

<a id="symbol-ea1cddcb709f7fe9"></a>
### `DataSourcesResponse`

**ID:** `SYMBOL-ea1cddcb709f7fe9` · **Umístění:** `backend/schemas/data_sources.py:196`

```python
DataSourcesResponse(BaseModel)
```

Povinný seznam sources v pořadí serverového registru.

**Vstupy, výsledek, účinky a meze:** Neobsahuje stránkování ani samostatné server_time. Jde o strukturu odpovědi GET i PUT; schéma samo neodvozuje stavy ani neopravuje rozpor údajů.

**Souvislosti:** [Stavová kapitola](../../technika/stavy-zdroju-api.md) rozlišuje fakta, záměr, sedmidenní čekání, stáří, rozpor a jednotlivé časy. [API](../../api/operace/data_sources.md) obsahuje obě operace, úplné schéma, transakční pořadí a nejistý výsledek po commit. Registry a modely byly ověřeny také samostatně, jejich karty se neopakují.

