# Porovnání CGM v reportu: úplná reference

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/porovnani-cgm.md)

Vlastník: reportová analýza CGM. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

66 kontrol vykonalo původní aritmetiku a SQL na syntetických datech s minimálním modelem v RAM SQLite. Bezprostřední asynchronní adaptér a CPU záznamník byly explicitní náhrady. Celý report, produkční DB a klinická data se nespouštěly.


## `backend/services/cgm_source_comparison.py` — celý modul


<a id="symbol-13528b69caf99a14"></a>

### `discordance_threshold`

Identita `SYMBOL-13528b69caf99a14`.

```python
discordance_threshold(lower_value: float) -> float
```

Vrátí max(1,7 mmol/L; 15 % předané nižší hodnoty), s konstantami převzatými z aktuálních priorit CGM.

**Účinky, chyby a čas:** Čistý výpočet, neověřuje fyziologický rozsah a nekalibruje senzor.

**Návaznosti a ověření:** Rozhodnutí rozporu každého páru; ověřena absolutní i relativní větev.


<a id="symbol-8dd46febcb8ef447"></a>

### `sensor_source_values`

Identita `SYMBOL-8dd46febcb8ef447`.

```python
sensor_source_values() -> tuple[str, ...]
```

Spojí aliasy všech registrovaných rodin a odstraní duplicity při zachování pořadí.

**Účinky, chyby a čas:** Čisté čtení registru, bez DB.

**Návaznosti a ověření:** Oba SQL dotazy vyloučí zdroje mimo tuto množinu; samotné doplnění rodiny však může ovlivnit společný překryv všech zdrojů.


<a id="symbol-9049ca00da6cac46"></a>

### `_aware`

Identita `SYMBOL-9049ca00da6cac46`.

```python
_aware(ts: Optional[datetime]) -> Optional[datetime]
```

Vrátí datetime, naive opatří UTC; ostatní typy vrátí jako None.

**Účinky, chyby a čas:** Čisté, existující pásmo zachová.

**Návaznosti a ověření:** Normalizace detailních bodů a agregačních hranic.


<a id="symbol-fd0fb61630103221"></a>

### `_label`

Identita `SYMBOL-fd0fb61630103221`.

```python
_label(source_id: str) -> str
```

Vrátí štítek známého adaptéru, jinak původní ID.

**Účinky, chyby a čas:** Čisté čtení registru.

**Návaznosti a ověření:** Popis zdroje i dvojice ve výsledku, žádný nový uživatelský název se neodvozuje z dat.


<a id="symbol-925a2618f29cd5a4"></a>

### `_pair_nearest`

Identita `SYMBOL-925a2618f29cd5a4`.

```python
_pair_nearest(anchors: Sequence[tuple[datetime, float]], dense: Sequence[tuple[datetime, float]], window: timedelta=PAIR_WINDOW) -> list[tuple[datetime, float, float, float]]
```

Pro časově seřazené kotvy postupně hledá nepoužitého nejbližšího partnera do 150 s mezi čtyřmi sousedními pozicemi a vrací čas kotvy, obě hodnoty a vzdálenost.

**Účinky, chyby a čas:** Čisté, neinterpoluje, vstupní řazení předpokládá. Není globální maximum počtu párů; může minout volný bod mimo čtyři pozice i uvnitř okna.

**Návaznosti a ověření:** Jádro párování; skutečně ověřena rovnost 150 s, dřívější partner při shodě, nepoužití dvakrát a omezení lokálního hledání.


<a id="symbol-733edab3530d1377"></a>

### `_source_summary`

Identita `SYMBOL-733edab3530d1377`.

```python
_source_summary(source_id: str, points: Sequence[tuple[datetime, float]]) -> dict
```

Z neprázdné seřazené řady sestaví počet, krajní časy, rozpětí a četnost za den podle vlastního rozpětí.

**Účinky, chyby a čas:** Čisté; nepočítá časové pokrytí. Četnost až od skutečné jedné hodiny, přesto se 59 min může zobrazit jako span_hours 1,0.

**Návaznosti a ověření:** Souhrn všech načtených bodů rodiny, nejen spárovaných; prázdný seznam není samostatně podporován.


<a id="symbol-e7ec51dec3a5396c"></a>

### `_compare_one_pair`

Identita `SYMBOL-e7ec51dec3a5396c`.

```python
_compare_one_pair(a_id: str, a_points: Sequence[tuple[datetime, float]], b_id: str, b_points: Sequence[tuple[datetime, float]]) -> Optional[dict]
```

Zvolí méně početnou kotvu, spáruje a při alespoň 30 párech vrátí orientované rozdíly A−B, výběrovou SD, absolutní souhrny, relativní rozdíl, rozpory a neshody pod 3,9.

**Účinky, chyby a čas:** Čisté bez časových vah. P90 je pořadový výběr s round, nikoli interpolace; konečnost neověřuje. Pod minimum vrací None.

**Návaznosti a ověření:** Matematická karta uvádí všechny vzorce a rounding. Synteticky ověřeny orientace B kotvy, SD, kvantil i hrany prahů.


<a id="symbol-ad26e2cb1d710f06"></a>

### `compare_rows`

Identita `SYMBOL-ad26e2cb1d710f06`.

```python
compare_rows(rows: Sequence[Any]) -> dict
```

Sloučí známé aliasy do rodin, převede hodnoty a časy, seřadí a pro každou dvojici vytvoří dostupné porovnání, případně důvod nedostupnosti.

**Účinky, chyby a čas:** Čisté; nefiltruje kvalitu, smazání, kalibraci ani šestihodinový překryv. Chybějící value a některé nekonečné hodnoty mohou vyvolat chybu; duplicitní časy neslučuje.

**Návaznosti a ověření:** DB vrstva dodává další ochrany. Vrací single_source nebo not_enough_pairs a souhrny zdrojů; samostatně může uspět i pro kratší rozpětí.


<a id="symbol-81199a581aeff0f7"></a>

### `compare_rows.lambda#1`

Identita `SYMBOL-81199a581aeff0f7`.

```python
lambda p
```

Klíč timestamp pro chronologické řazení bodů jedné rodiny.

**Účinky, chyby a čas:** Čistý callback, stabilní pro stejné časy.

**Návaznosti a ověření:** Předpoklad binárního hledání partnerů; neprovádí deduplikaci.


<a id="symbol-9e05a8240a16d9d4"></a>

### `compare_rows.lambda#2`

Identita `SYMBOL-9e05a8240a16d9d4`.

```python
lambda s
```

Klíč pořadí rodiny v registru, neznámá pozice 99.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stálé A/B pořadí a znaménko rozdílu napříč výstupy.


<a id="symbol-240c045c7f1d0189"></a>

### `_base_filters`

Identita `SYMBOL-240c045c7f1d0189`.

```python
_base_filters(user_id: int, start: datetime, end: datetime) -> list
```

Sestaví účet, polootevřené období, nesmazání, nekalibraci, statistický filtr kvality a známé aliasy.

**Účinky, chyby a čas:** Konstrukce SQL bez vykonání; nepoužívá volbu jediného preferovaného zdroje.

**Návaznosti a ověření:** Oba dotazy používají stejný filtr; původní výraz vykonán na syntetické RAM SQLite.


<a id="symbol-37f5bbb25f5a03a4"></a>

### `build_cgm_source_comparison`

Identita `SYMBOL-37f5bbb25f5a03a4`.

```python
build_cgm_source_comparison(db, user_id: int, period_from: datetime, period_to: datetime, *, cpu: Optional[Callable]=None) -> dict
```

Nejprve agreguje rozsahy podle aliasů a rodin, vyžádá společný překryv všech rodin alespoň 6 h, načte posledních nejvýše 30 dní překryvu a provede výpočet přímo nebo přes cpu.

**Účinky, chyby a čas:** Jeden či dva čtecí dotazy, log při dostupném výsledku; bez zápisu/commitu. Chyby propouští do nadřazeného reportu. Detail vylučuje poslední bod určující pravý okraj.

**Návaznosti a ověření:** Report ukládá výsledek do advanced; HTML vykreslí jen dostupné pairs. SQL a CPU předání skutečně ověřeny s minimálním modelem a explicitním async adaptérem.
