# Serverová konfigurace per a mapování podtypů: úplná reference

[Reference](../README.md) · [Šest API operací](../../api/pera.md) · [Mobilní záloha](../../technika/pera-zaloha-a-barvy.md)

Všech 16 symbolů dvou celých routerů. Původní Pydantic, SQLAlchemy a endpointy vykonány nad syntetickou RAM SQLite; HTTP směrování uvnitř procesu s náhradou autentizace.

## Modul `backend/routers/pen_configs.py`

<a id="symbol-01bc2c35d25a5e6b"></a>
### `_as_utc`

**ID:** `SYMBOL-01bc2c35d25a5e6b` · **Umístění:** `backend/routers/pen_configs.py:54`

```python
_as_utc(dt: Optional[datetime]) -> Optional[datetime]
```

Připraví čas výměny náplně nebo jehly pro databázový sloupec s pásmem.

**Vstupy, výsledek, účinky a meze:** None zachová. Naivní datetime označí UTC bez posunu hodin, vědomý převede do UTC. Neodvozuje pásmo účtu ani neověřuje budoucnost.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-028a6f15fb068064"></a>
### `PenConfigIn`

**ID:** `SYMBOL-028a6f15fb068064` · **Umístění:** `backend/routers/pen_configs.py:68`

```python
PenConfigIn(FiniteFloatModel)
```

Vymezuje jeden kompletní stav pera přijímaný serverovou zálohou.

**Vstupy, výsledek, účinky a meze:** Povinné pen_id1–100 znaků; další pole mají defaulty nebo null. FiniteFloatModel odmítá NaN/Inf. Objemy/práh0–10000U, počet použití 0–100000, limit jehly 1–1000, krok>0 a≤5U. Neověřuje remaining≤full ani seznam typů/podtypů; model pera a neznámá pole ignoruje.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-cb984100868e806f"></a>
### `PenConfigIn._norm_type`

**ID:** `SYMBOL-cb984100868e806f` · **Umístění:** `backend/routers/pen_configs.py:95`

```python
_norm_type(cls, v: str) -> str
```

Normalizuje text typu inzulinu v záložní konfiguraci.

**Vstupy, výsledek, účinky a meze:** Ořízne a převede na malá písmena, prázdné nahradí rapid. Nepoužívá whitelist, protože pole je kopie pro obnovu; není klasifikátorem dávky pro IOB.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-a78ca6533a7002d7"></a>
### `PenConfigIn._norm_subtype`

**ID:** `SYMBOL-a78ca6533a7002d7` · **Umístění:** `backend/routers/pen_configs.py:101`

```python
_norm_subtype(cls, v: Optional[str]) -> Optional[str]
```

Normalizuje volitelný podtyp v kopii konfigurace.

**Vstupy, výsledek, účinky a meze:** None zachová; neprázdný text ořízne a sníží velikost písmen, prázdný vrátí jako None. Přijímá i neznámý podtyp. Samostatnou tabulku názvového mapování tím nemění.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-c7071f0b7c3718d8"></a>
### `PenConfigsPut`

**ID:** `SYMBOL-c7071f0b7c3718d8` · **Umístění:** `backend/routers/pen_configs.py:110`

```python
PenConfigsPut(BaseModel)
```

Obaluje seznam konfigurací pro dávkový PUT.

**Vstupy, výsledek, účinky a meze:** Pole pens je povinné, maximálně 50 validovaných položek; prázdný seznam povolen. Jeden neplatný řádek odmítne celé HTTP tělo před zápisem. Duplicitní pen_id v seznamu se nezakazují.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-55369a780eadf965"></a>
### `PenConfigResponse`

**ID:** `SYMBOL-55369a780eadf965` · **Umístění:** `backend/routers/pen_configs.py:114`

```python
PenConfigResponse(BaseModel)
```

Definuje veřejnou podobu jedné serverové kopie pera.

**Vstupy, výsledek, účinky a meze:** Vrací identitu a konfigurační pole včetně volitelného kroku a updated_at. Neobsahuje interní id, user_id, tombstone, model pera ani stav synchronizace telefonu. Null není nula U.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-a41be65af55fc872"></a>
### `_to_response`

**ID:** `SYMBOL-a41be65af55fc872` · **Umístění:** `backend/routers/pen_configs.py:133`

```python
_to_response(row: UserPenConfig) -> PenConfigResponse
```

Převede ORM řádek na odpověď a doplní historicky prázdné popisky/přepínače.

**Vstupy, výsledek, účinky a meze:** Name→prázdný text, type→rapid, color→none, bool pole přes bool a počitadlo přes int s default 0. Čísla a časy náplně přenese. Řádek neukládá a neověřuje vlastnictví; to zajišťuje výběr routeru.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-b434cbe6920956e1"></a>
### `list_pen_configs`

**ID:** `SYMBOL-b434cbe6920956e1` · **Umístění:** `backend/routers/pen_configs.py:160`

```python
list_pen_configs(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> List[PenConfigResponse]
```

Vrátí nesmazané záložní konfigurace pouze přihlášeného uživatele.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/pens/configs; SQL omezuje user_id a is_deleted=false, řadí pen_id. HTTP 200 se seznamem, případně prázdným; bez stránkování a bez vedlejšího zápisu. Nenahrazuje aktuální fyzický stav náplně.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-940909aff5b993ef"></a>
### `upsert_pen_configs`

**ID:** `SYMBOL-940909aff5b993ef` · **Umístění:** `backend/routers/pen_configs.py:181`

```python
upsert_pen_configs(body: PenConfigsPut, current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> List[PenConfigResponse]
```

Nahradí serverová konfigurační pole každého uvedeného pera stavem zaslaným klientem.

**Vstupy, výsledek, účinky a meze:** Klíč user_id+pen_id; načte i tombstony, nové vloží a uvedené označí nesmazané. Většinu neposlaných polí nahradí defaulty/null modelu. Výjimkou dose_step_u: nepřítomné zachová, explicitní null vymaže. Chybějící pera nemaže. Prázdná sada necommitne. Commit celé sady, refresh dotčených a HTTP 200; duplicity téhož ID sdílejí poslední hodnoty a mohou být v odpovědi opakovaně. Přepočet IOB ani názvové mapování nespouští.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-9568435438d919e7"></a>
### `delete_pen_config`

**ID:** `SYMBOL-9568435438d919e7` · **Umístění:** `backend/routers/pen_configs.py:252`

```python
delete_pen_config(pen_id: str=Path(..., min_length=1, max_length=100), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Označí vlastní serverovou konfiguraci jako smazanou pro budoucí obnovu.

**Vstupy, výsledek, účinky a meze:** DELETE s pen_id1–100 znaků, SQL omezuje i uživatele. Neexistující/cizí/již smazané pero vrátí 204 bez nového commitu. Existující nastaví is_deleted a updated_at, commitne; fyzickou dávku, historické dávky ani mapování podle názvu nemaže.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

## Modul `backend/routers/pens.py`

<a id="symbol-185e179e4ea82471"></a>
### `PenSubtypeResponse`

**ID:** `SYMBOL-185e179e4ea82471` · **Umístění:** `backend/routers/pens.py:47`

```python
PenSubtypeResponse(BaseModel)
```

Vrací dvojici názvu inzulinu/pera a jeho uloženého podtypu IOB.

**Vstupy, výsledek, účinky a meze:** Oba řetězce povinné; neobsahuje sériové číslo, ID účtu ani čas účinnosti. Jde o současné mapování, nikoli časovou historii parametrů křivky.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-2dd67a983b1880af"></a>
### `PenSubtypeRequest`

**ID:** `SYMBOL-2dd67a983b1880af` · **Umístění:** `backend/routers/pens.py:52`

```python
PenSubtypeRequest(BaseModel)
```

Vymezuje požadavek na konkrétní podtyp pro jméno v cestě.

**Vstupy, výsledek, účinky a meze:** Povinné insulin_subtype; validátor normalizuje a odmítá nepodporovaný výčet. Neobsahuje user_id, DIA, vrchol ani identitu pera; název přichází z path.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-d39a59cbbe62f89a"></a>
### `PenSubtypeRequest.validate_subtype`

**ID:** `SYMBOL-d39a59cbbe62f89a` · **Umístění:** `backend/routers/pens.py:57`

```python
validate_subtype(cls, v: str) -> str
```

Ověří podporovaný podtyp nebo jeho alias.

**Vstupy, výsledek, účinky a meze:** Ořízne a sníží písmena; přijímá novorapid/aspart, humalog/lispro, apidra/glulisine, fiasp, lyumjev, other. Nepodporovaná hodnota vyvolá Pydantic validační chybu a HTTP 422. Alias zatím zůstane aliasem; kanonizuje až endpoint.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-14c8097c27d21852"></a>
### `get_pen_subtypes`

**ID:** `SYMBOL-14c8097c27d21852` · **Umístění:** `backend/routers/pens.py:71`

```python
get_pen_subtypes(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vypíše současná mapování podle názvu pro přihlášený účet.

**Vstupy, výsledek, účinky a meze:** GET /api/v1/pens/subtypes, HTTP 200 seznam seřazený podle insulin_name. Dotaz má user_id; žádné stránkování, soft-delete filtr ani zápis. Prázdný seznam neznamená, že uživatel nemá dávky.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-765b08bcb7829d8b"></a>
### `upsert_pen_subtype`

**ID:** `SYMBOL-765b08bcb7829d8b` · **Umístění:** `backend/routers/pens.py:93`

```python
upsert_pen_subtype(insulin_name: str=Path(..., max_length=200, description='Název pera z insulin_doses.insulin_name'), body: PenSubtypeRequest=..., current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Založí nebo změní mapování jednoho názvu na kanonický podtyp.

**Vstupy, výsledek, účinky a meze:** Cesta insulin_name do 200 znaků se sama neořezává; přiřazený subtype přeloží aspart→novorapid, lispro→humalog, glulisine→apidra. Vyhledá user_id+jméno, vloží nebo upraví řádek, commit/refresh a HTTP 200. Opakování nevytvoří další řádek, ale může aktualizovat čas. Nepřepisuje subtype již uložený u dávky ani neplánuje přepočet historie.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

<a id="symbol-aaa6b2b7f0e1c7ca"></a>
### `delete_pen_subtype`

**ID:** `SYMBOL-aaa6b2b7f0e1c7ca` · **Umístění:** `backend/routers/pens.py:143`

```python
delete_pen_subtype(insulin_name: str=Path(..., max_length=200), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Fyzicky odstraní názvové mapování přihlášeného účtu.

**Vstupy, výsledek, účinky a meze:** DELETE podle user_id+insulin_name; commit provede i při chybějícím záznamu a vrací 204. Nevytváří tombstone, nemaže konfiguraci ani dávky. Následné výpočty bez zachyceného subtype mohou přejít na další pravidla detekce podle názvu.

**Souvislosti:** [API smlouva a datové účinky](../../api/pera.md), [mobilní klienti a obnova](../../technika/pera-zaloha-a-barvy.md).

