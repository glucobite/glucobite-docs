# Garmin: dohledová čerstvost a čítač odmítnutí

[Reference](../README.md) · [Technický výklad](../../technika/garmin-dohledove-metriky.md) · [Systém](../../dohled/system.md)

Vlastník: vývoj Garmin integrace a provozního dohledu. Dva celé moduly, 22 symbolů, 82 kontrol. [Platnost vydání](../../zmeny/vydani.md).

## Modul `backend/services/garmin_metric_freshness.py`

<a id="symbol-57e5c25823a47257"></a>
### `_as_utc`

**ID:** `SYMBOL-57e5c25823a47257` · **Umístění:** `backend/services/garmin_metric_freshness.py:117`

```python
_as_utc(dt: Optional[datetime]) -> Optional[datetime]
```

Doplní UTC pásmo k času, který nemá informaci o pásmu.

**Vstupy, výsledek, účinky a meze:** Optional datetime → None nebo datetime. Naivnímu času přidá timezone.utc bez posunu hodin. Vědomý čas vrací beze změny v jeho pásmu, přes název jej zde nepřevádí do UTC. Používají jej ISO, metrické řádky a SQL maxima. Nemění vstupní objekt ani úložiště.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-8bd35daccdd9d42a"></a>
### `_iso`

**ID:** `SYMBOL-8bd35daccdd9d42a` · **Umístění:** `backend/services/garmin_metric_freshness.py:123`

```python
_iso(dt: Optional[datetime]) -> Optional[str]
```

Převede známý čas do ISO textu v UTC pro dohled.

**Vstupy, výsledek, účinky a meze:** Použije _as_utc, None vrátí None; jinak astimezone UTC a isoformat. Offset vědomého vstupu se skutečně normalizuje zde. Používá metric_rows pro last_ingest_at. Chybný typ není validovaný.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-7b4015afe97cef42"></a>
### `metric_keys`

**ID:** `SYMBOL-7b4015afe97cef42` · **Umístění:** `backend/services/garmin_metric_freshness.py:128`

```python
metric_keys() -> tuple[str, ...]
```

Zpřístupní pevnou posloupnost jedenácti sledovaných Garmin metrik.

**Vstupy, výsledek, účinky a meze:** Bez argumentů vrací tuple klíčů METRIC_KIND v pořadí registru. Obsah sadou odpovídá BATCH_METRICS routeru, pořadí je vlastní. Volající může ověřit úplnost nebo vykreslit metriky; nemění registr. SpO2 je daily, ostatní realtime.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-bf770698b93a9a83"></a>
### `classify_metric`

**ID:** `SYMBOL-bf770698b93a9a83` · **Umístění:** `backend/services/garmin_metric_freshness.py:136`

```python
classify_metric(age_sec: Optional[float], kind: str) -> tuple[str, str]
```

Přiřadí jedné známé metrice čerstvost a provozní stav podle její kadence.

**Vstupy, výsledek, účinky a meze:** Vstupy age_sec v sekundách nebo None, kind realtime/daily. None→unknown/unknown_metric ještě před čtením kind. Prahy realtime 5400/10800 s, daily 129600/259200 s. Přísné age>stale→stale/stale, jinak >aging→aging/degraded, jinak fresh/ok. Rovnost zůstává v nižší kategorii. Neznámý kind se známým věkem vyhodí KeyError; samotný helper nekontroluje záporné, NaN nebo nekonečné číslo. V běžné cestě věk připravuje metric_rows. Provozní heuristika, ne klinické hodnocení hodnoty metriky.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-50975530d2a4fc5e"></a>
### `metric_rows`

**ID:** `SYMBOL-50975530d2a4fc5e` · **Umístění:** `backend/services/garmin_metric_freshness.py:148`

```python
metric_rows(last_by_metric: Mapping[str, Optional[datetime]], now: datetime) -> list[dict]
```

Vytvoří úplný rozpis stáří a stavů jedenácti metrik v pevném pořadí.

**Vstupy, výsledek, účinky a meze:** Přijímá mapu metrika→poslední čas a rozhodný now. Oba časy normalizuje pro naivní UTC; age=max(0,(now-last).total_seconds()). Chybějící klíč i None vytvoří viditelný unknown_metric, cizí klíč se ignoruje. Klasifikuje neokrácený věk, až poté ukládá zaokrouhlený na jedno desetinné místo, a ISO posledního času. Proto 10800,04 s může zobrazit 10800,0 s při stale. Budoucí čas má věk 0, ale původní budoucí last_ingest_at zachová. Volají platformní a pacientské sondy; nečte DB ani nehodnotí klinickou normalitu.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-32ef6cb42d55c646"></a>
### `row_state`

**ID:** `SYMBOL-32ef6cb42d55c646` · **Umístění:** `backend/services/garmin_metric_freshness.py:172`

```python
row_state(metrics: Iterable[Mapping]) -> tuple[str, str, Optional[float], Optional[str]]
```

Spojí nejhorší známý stav s časem nejnovější známé metriky.

**Vstupy, výsledek, účinky a meze:** Vstup iterable map z metric_rows. Vyřadí unknown_metric a chybějící age_seconds. Bez známé položky vrací not_instrumented/unknown/None/None. Max podle severity určí state/freshness, min podle age_seconds určí age a last_ingest_at; mohou pocházet z různých metrik. Rovnosti vybírají první prvek. Neznámý stav mimo kontrakt má implicitní severity 0; potřebná pole známé položky nejsou dále validována a může vzniknout KeyError. Volají platformní a pacientské sondy; nevytváří samo poplach.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-e29891bd748643ce"></a>
### `row_state.lambda#1`

**ID:** `SYMBOL-e29891bd748643ce` · **Umístění:** `backend/services/garmin_metric_freshness.py:188`

```python
lambda m
```

Vybere pořadovou závažnost známé metriky pro nejhorší stav řádku.

**Vstupy, výsledek, účinky a meze:** Callback max čte m.state přes _SEVERITY ok0/degraded2/stale3, neznámé názvy mají 0. unknown_metric byl v rodiči odfiltrován. Žádné účinky; rovnost ponechá první položku vstupní posloupnosti.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-69d1c2a0ffa01c9b"></a>
### `row_state.lambda#2`

**ID:** `SYMBOL-69d1c2a0ffa01c9b` · **Umístění:** `backend/services/garmin_metric_freshness.py:189`

```python
lambda m
```

Vybere metrické stáří pro nejnovější čas řádku.

**Vstupy, výsledek, účinky a meze:** Callback min vrací m[age_seconds]; rodič už odstranil None. Nejnižší stáří znamená nejnovější metriku a neurčuje výslednou závažnost. Chybějící klíč by vyhodil KeyError.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-a71ed44483c97944"></a>
### `stale_metric_keys`

**ID:** `SYMBOL-a71ed44483c97944` · **Umístění:** `backend/services/garmin_metric_freshness.py:193`

```python
stale_metric_keys(metrics: Iterable[Mapping]) -> tuple[str, ...]
```

Vrátí názvy konkrétních metrik ve stavu stale pro vysvětlení.

**Vstupy, výsledek, účinky a meze:** Iterable map → tuple m[key] jen při přesném state=stale, pořadí i případné duplicity zachovává. Degraded a unknown_metric nejsou zahrnuty. Používá pacientská sonda; chybějící key u stale vyhodí KeyError. Bez zápisu a bez odeslání.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-8cc25251c610436a"></a>
### `_device_pairs`

**ID:** `SYMBOL-8cc25251c610436a` · **Umístění:** `backend/services/garmin_metric_freshness.py:202`

```python
_device_pairs(db, user_ids: Optional[list[int]], now: datetime) -> set[tuple[int, str]]
```

Najde dvojice účtu a zařízení, přes které lze hledat poslední Garmin vzorky.

**Vstupy, výsledek, účinky a meze:** Async DB, seznam user_ids nebo None a now. Dva SELECT DISTINCT: všechny tokeny device_type garmin_ciq včetně odvolaných, potom dvojice ze vzorků timestamp >= now−30 dní. Token s vlastníkem vždy přidá legacy; pravdivé device_id převede na text a ořízne 64 znaků. Nedávný pisatel přidá jen neprázdné device_id, bez dalšího oříznutí. Množina odstraňuje duplicity. None owner se vynechá; volitelný filtr ID platí v obou dotazech. Bez horní meze budoucnosti. Nejde o seznam dnešních připojení. Starý osiřelý device_id bez tokenu a bez posledního 30d zápisu není nalezen. Výjimky propouští, savepoint obstará volající.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-cf420433851ab307"></a>
### `last_by_metric`

**ID:** `SYMBOL-cf420433851ab307` · **Umístění:** `backend/services/garmin_metric_freshness.py:240`

```python
last_by_metric(db, *, user_ids: Optional[Iterable[int]]=None, now: Optional[datetime]=None) -> dict[str, Optional[datetime]]
```

Najde nejnovější čas každé metriky napříč objevenými zařízeními a starší tabulkou.

**Vstupy, výsledek, účinky a meze:** Async DB, keyword user_ids iterable nebo None=celá platforma, now nebo aktuální UTC. ID převede int; prázdný seznam vrátí jedenáct None bez SQL. Pro každý pár z _device_pairs a každou metriku SELECT max(timestamp) s rovností user/device/metric, bez časového omezení. Aktualizuje nejvyšší známý čas; pak čtyři legacy metriky z GarminRealtimeReading, kde jejich sloupec není NULL, případně user_id in IDs. Nula hodnoty je známá. V1 může přebít v2 i naopak. SQL chyby a neplatné ID propaguje; vlastní _probe nemá. Složitost počtem dotazů 2 + 11×počet párů +4, výkonnost skutečného PostgreSQL nebyla měřena. Do maxima mohou vstoupit budoucí časy a data dříve odvolaných tokenů. Unknown znamená v této sondě nedohledáno, nikoli univerzální důkaz absence historie. Volají admin_dashboard_service a patient_sources_service. Žádný zápis, cache ani vlastní připojení k DB.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

## Modul `backend/services/garmin_ciq_reject_stats.py`

<a id="symbol-387b9bc30647ef2e"></a>
### `_Counter`

**ID:** `SYMBOL-387b9bc30647ef2e` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:64`

```python
_Counter()
```

Vlastní paměťový stav odmítnutí Garmin dávek v jednom backendovém procesu.

**Vstupy, výsledek, účinky a meze:** Obsahuje since, batches, poslední dávku/odmítnutí a mapy důvodů a neznámých metrik. Instance sama nemá zámek; veřejné module record/snapshot/reset používají sdílený threading.Lock. Konstrukce a reset mapy vyprázdní. Žádná databáze, síť nebo per-user historie; restart procesu stav ztratí.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-190f888ff8a224b4"></a>
### `_Counter.__init__`

**ID:** `SYMBOL-190f888ff8a224b4` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:65`

```python
__init__(self, now: Optional[datetime]=None) -> None
```

Inicializuje prázdný čítač přes reset.

**Vstupy, výsledek, účinky a meze:** Volitelný now datetime se použije jako since, jinak _utcnow. Nemá vlastní zámek ani registraci v aplikaci; jediná modulová instance vzniká až po definici _utcnow. Žádné externí účinky.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-d0c8041356f9dca6"></a>
### `_Counter.reset`

**ID:** `SYMBOL-d0c8041356f9dca6` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:68`

```python
reset(self, now: Optional[datetime]=None) -> None
```

Vymaže vnitřní historii jednoho čítače a nastaví začátek období.

**Vstupy, výsledek, účinky a meze:** Since=now nebo aktuální UTC, batches 0, oba poslední časyNone, obě mapy{}. Přímá metoda není zamčená; veřejný reset zámek zajistí. Není uživatelskou akcí v dohledu, používá se pro životní cyklus a testy.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-de774824db62ca3a"></a>
### `_utcnow`

**ID:** `SYMBOL-de774824db62ca3a` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:77`

```python
_utcnow() -> datetime
```

Dodá vědomý aktuální UTC čas čítači.

**Vstupy, výsledek, účinky a meze:** Bez vstupů vrátí datetime.now(timezone.utc); používají inicializace a record bez explicitního času. Čtení hodin není databázová historie ani synchronizace zařízení.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-ced65b4a2015bf19"></a>
### `_iso`

**ID:** `SYMBOL-ced65b4a2015bf19` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:90`

```python
_iso(dt: Optional[datetime]) -> Optional[str]
```

Zapíše čas čítače do ISO textu bez převodu pásma.

**Vstupy, výsledek, účinky a meze:** None nebo jiná nepravdivá hodnota→None, jinak dt.isoformat. Běžně dostává UTC, explicitně předaný jiný offset nebo naivní čas však zachová. Používá snapshot pro tři časová pole.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-86c1ee26f85ffd63"></a>
### `_clean_name`

**ID:** `SYMBOL-86c1ee26f85ffd63` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:94`

```python
_clean_name(name: object) -> str
```

Zkrátí technické jméno důvodu nebo neznámé metriky pro agregát.

**Vstupy, výsledek, účinky a meze:** String ponechá jako text, jiný objekt repr; strip, prázdné jméno→?, nejvýše 40 znaků. Dvě odlišná dlouhá jména se mohou sloučit. Není to úplná anonymizace nebo HTML sanitizer; jde o technická jména z parseru, šablona má vlastní escaping.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-6889184c4137cc56"></a>
### `record`

**ID:** `SYMBOL-6889184c4137cc56` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:100`

```python
record(rejected: Mapping[str, int], *, unknown_metrics: Optional[Mapping[object, int]]=None, now: Optional[datetime]=None) -> None
```

Přičte výsledek jedné parsované dávky do paměťové diagnostiky.

**Vstupy, výsledek, účinky a meze:** Rejected mapa důvod→počet, volitelná mapa unknown_metrics a čas. Pod module lock nejprve zvýší batches a uloží last_batch_at. Každý počet převede int, TypeError/ValueError přeskočí, <=0 přeskočí. Jméno zkrátí, by_reason zvýší; activity_dup_in_batch je informativní a neovlivňuje ztrátu ani last_rejected_at. Unknown jména mají 50 konkrétních položek, další nová se přičítají do _other, takže výsledná mapa může mít 51 klíčů; známé klíče lze dál přičítat. By_reason tento limit nemá. Unknown_metrics sama nezvyšuje total. Při ztrátovém důvodu aktualizuje last_rejected_at. Vadná mapa/OverflowError nejsou uvnitř zachyceny a dávka může být už přičtená; router má vnější try/except. Volá batch endpoint po parsování před zápisem; čítač proto není důkaz DB commitu. Jediný zápis je procesní paměť.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-2f933a9c566dbac6"></a>
### `total_lossy`

**ID:** `SYMBOL-2f933a9c566dbac6` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:146`

```python
total_lossy(by_reason: Mapping[str, int]) -> int
```

Sečte důvody ztrát s vyloučením informativní deduplikace aktivit.

**Vstupy, výsledek, účinky a meze:** Vstup mapa důvod→int, sum všech kromě activity_dup_in_batch. Samostatný helper nečistí typy nebo záporné hodnoty; běžný snapshot používá mapu udržovanou record. Výsledek je počet odmítnutých vzorků podle parseru, ne počet lidí ani HTTP chyb.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-56c0e55c531b336e"></a>
### `snapshot`

**ID:** `SYMBOL-56c0e55c531b336e` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:151`

```python
snapshot(now: Optional[datetime]=None) -> dict
```

Vrátí konzistentní kopii čítače pro řádek Garminu v systémovém dohledu.

**Vstupy, výsledek, účinky a meze:** Pod zámkem zkopíruje by_reason abecedně a unknown_metrics podle sestupného počtu a jména. Total přes total_lossy. Batches0→unknown; jinak total>0→rejecting; jinak ok. Vrátí since, batches, dva poslední časy, total a obě mapy. Argument now se nepoužívá, žádná expirace nebo časové okno; jediné odmítnutí zůstává rejecting do resetu/restartu. Vráčené mapy jsou kopie. Volá platformní sonda; tento modul ani připojení rejected nebarví vlastní čerstvost Garminu.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-d80b2a3775964212"></a>
### `snapshot.lambda#1`

**ID:** `SYMBOL-d80b2a3775964212` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:162`

```python
lambda kv
```

Seřadí neznámé metriky podle četnosti a při shodě abecedně.

**Vstupy, výsledek, účinky a meze:** Callback sorted nad (jméno,počet) vrací (−počet,jméno). Nemění původní mapu; snapshot tvoří kopii pod stejným zámkem jako record.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

<a id="symbol-6a4e48111dc95147"></a>
### `reset`

**ID:** `SYMBOL-6a4e48111dc95147` · **Umístění:** `backend/services/garmin_ciq_reject_stats.py:182`

```python
reset(now: Optional[datetime]=None) -> None
```

Bezpečně vyprázdní modulový čítač pod jeho zámkem.

**Vstupy, výsledek, účinky a meze:** Volitelný now předá _counter.reset. Slouží testům a životnímu cyklu, nikoli HTTP ovládání dohledu. Maže pouze paměť této instance, nikoli již uložené vzorky nebo serverové logy.

**Souvislosti:** [Čerstvost a odmítnutí](../../technika/garmin-dohledove-metriky.md), [pacientské zdroje](dohled-pacientu.md), [platformní sondy](../dohled/server-system.md), [procento čerstvých účtů](../dohled/server-ingest-chyby.md).

