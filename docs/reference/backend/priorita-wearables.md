# Reference denního výběru zdrojů wearables a API

[Reference](../README.md) · [Výběr a jednotky](../../technika/priorita-wearables.md) · [API](../../api/operace/wearables.md)

Vlastník: serverové integrace. Celá služba a router,21 karet,73 kontrol. Původní čtyři ORM modely běžely ve skutečné SQLite v paměti s přizpůsobením Base/JSONB. Jejich již existující karty nejsou znovu počítány. Registr připojení, identita a časové okolí měly explicitní nosiče. [Platnost](../../zmeny/vydani.md).


**Platnost dotčených modulů:** `backend/services/wearable_source_priority.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022). Popisek spo2_avg zní „průměr měření za den ⚠️ čtěte spolu se spo2_measurements“; toto vykání nemění agregaci ani prioritu zdrojů.

## Modul `backend/services/wearable_source_priority.py`

<a id="symbol-91fb5e5968801ea9"></a>
### `MetricSource`

**ID:** `SYMBOL-91fb5e5968801ea9` · **Umístění:** `backend/services/wearable_source_priority.py:139`

```python
MetricSource()
```

Určuje tabulku a sloupec jednoho zdroje konkrétní metriky.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass se source, modelem a názvem sloupce. Položky tvoří _REGISTRY; není uloženým měřením ani síťovým adaptérem. Resolve_daily podle nich skládá SQL.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-a88331d272d5cb9b"></a>
### `ResolvedPoint`

**ID:** `SYMBOL-a88331d272d5cb9b` · **Umístění:** `backend/services/wearable_source_priority.py:147`

```python
ResolvedPoint()
```

Uchovává vybranou denní hodnotu s původem.

**Vstupy, výsledek, účinky a meze:** Frozen dataclass value Any a source string. Neověřuje číselný rozsah; hodnota pochází z vítězného řádku. Používají report, API a proaktivní služba.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-372213bdc02c440d"></a>
### `ResolvedPoint.to_json`

**ID:** `SYMBOL-372213bdc02c440d` · **Umístění:** `backend/services/wearable_source_priority.py:152`

```python
to_json(self) -> dict
```

Přidá hodnotě a zdroji čitelný název zdroje.

**Vstupy, výsledek, účinky a meze:** Vrací value/source/source_label. Neznámý source_label nahradí původním source, hodnotu nepřevádí na float. Čistá serializace bez zápisu.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-f68daf0626ae32da"></a>
### `known_metrics`

**ID:** `SYMBOL-f68daf0626ae32da` · **Umístění:** `backend/services/wearable_source_priority.py:299`

```python
known_metrics() -> tuple[str, ...]
```

Vrací všechny registrované metriky ve stabilním pořadí.

**Vstupy, výsledek, účinky a meze:** Tuple klíčů _REGISTRY; aktuálně 18. Používá API pro výchozí výběr a filtrování známých query metrik. Neříká, které metriky konkrétní účet skutečně má.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-6a325e9de75d9883"></a>
### `metric_registry`

**ID:** `SYMBOL-6a325e9de75d9883` · **Umístění:** `backend/services/wearable_source_priority.py:304`

```python
metric_registry() -> dict[str, tuple[MetricSource, ...]]
```

Zpřístupňuje mělkou kopii registru metrik.

**Vstupy, výsledek, účinky a meze:** Nový dict s původními tuple frozen specifikací. Změna klíčů kopie nepřepíše registr; určen pro introspekci, dokumentaci a testy. Bez DB.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-2cf941c4274f4240"></a>
### `sources_for`

**ID:** `SYMBOL-2cf941c4274f4240` · **Umístění:** `backend/services/wearable_source_priority.py:309`

```python
sources_for(metric: str) -> tuple[MetricSource, ...]
```

Vrací specifikace podporovaných zdrojů zvolené metriky.

**Vstupy, výsledek, účinky a meze:** Metric string, tuple MetricSource v pořadí registru; neznámá metrika prázdné tuple. Bez preference, připojení či skutečné dostupnosti dat.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-0ee2f3aaa95b22e3"></a>
### `default_priority`

**ID:** `SYMBOL-0ee2f3aaa95b22e3` · **Umístění:** `backend/services/wearable_source_priority.py:313`

```python
default_priority(metric: str) -> tuple[str, ...]
```

Vrací výchozí pořadí ID zdrojů pro metriku.

**Vstupy, výsledek, účinky a meze:** Z _REGISTRY vybere source každé specifikace. Neznámá metrika prázdné tuple. Neověřuje data ani profil.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-7e7e577ab8c40650"></a>
### `parse_preferences`

**ID:** `SYMBOL-7e7e577ab8c40650` · **Umístění:** `backend/services/wearable_source_priority.py:318`

```python
parse_preferences(raw: Any) -> dict[str, str]
```

Normalizuje ploché profilové preference zdrojů.

**Vstupy, výsledek, účinky a meze:** Mapping, jiný vstup prázdný dict. Jen string klíče a string hodnoty známé v SOURCE_KEY_MAP; aliasy oura_ring/garmin_ciq přeloží. Auto/neznámé hodnoty a vnořený CGM slovník vynechá. Název rodiny sám nevaliduje.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-d4fbfe3a72a132f8"></a>
### `priority_for`

**ID:** `SYMBOL-d4fbfe3a72a132f8` · **Umístění:** `backend/services/wearable_source_priority.py:340`

```python
priority_for(metric: str, *, priority: Optional[Sequence[str]]=None, user_prefs: Optional[Mapping[str, Any]]=None) -> tuple[str, ...]
```

Posune požadované podporované zdroje dopředu a ponechá zálohy.

**Vstupy, výsledek, účinky a meze:** Metric, optional explicit priority a user_prefs. Explicitní argument i prázdný seznam předchází profilu; prázdný nakonec vrátí base. Jinak přes PREF_KEY_MAP vybere rodinu a normalizuje preference. Třídí pouze podporované base zdroje; nepřidává neznámé a nevylučuje zálohy. Duplicitní explicitní jméno získá poslední rank.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-a91a2dea9ab914ea"></a>
### `priority_for.lambda#1`

**ID:** `SYMBOL-a91a2dea9ab914ea` · **Umístění:** `backend/services/wearable_source_priority.py:363`

```python
lambda s
```

Vrací pořadí zdroje při stabilním třídění.

**Vstupy, výsledek, účinky a meze:** Z uzávěry čte rank; neuvedený zdroj dostane 99. Shodný rank zachová pořadí base. Nemění preference a nesleduje hodnotu dat.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-07e6ef1654418e52"></a>
### `resolve_daily`

**ID:** `SYMBOL-07e6ef1654418e52` · **Umístění:** `backend/services/wearable_source_priority.py:366`

```python
resolve_daily(db, user_id: int, metric: str, from_date, to_date, *, priority: Optional[Sequence[str]]=None, user_prefs: Optional[Mapping[str, Any]]=None) -> dict[_date, ResolvedPoint]
```

Vybere jednu dostupnou hodnotu pro každý den požadované metriky.

**Vstupy, výsledek, účinky a meze:** DB, vlastník, metrika, obě data včetně a volitelné priority. Načte všechny podporované tabulky, vlastní řádky a případné svědky nuly. None a nedoložené nuly vyřadí; ostatní hodnoty včetně záporných nechá. První hodnota v prioritě vyhraje bez součtu. Vrací mapu date→ResolvedPoint bez garance časového pořadí. Nečte připojení, záměr hlídat nebo profil automaticky. Chyba libovolného dotazu se šíří i při dostupném prvním zdroji.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-d5124b927adc1917"></a>
### `resolve_daily_sleep`

**ID:** `SYMBOL-d5124b927adc1917` · **Umístění:** `backend/services/wearable_source_priority.py:474`

```python
resolve_daily_sleep(db, user_id: int, from_date, to_date, *, priority: Optional[Sequence[str]]=None, user_prefs: Optional[Mapping[str, Any]]=None) -> dict[_date, dict]
```

Vybere společně délku a fáze spánku ze stejného denního řádku.

**Vstupy, výsledek, účinky a meze:** Stejné intervaly a vlastník, priority sleep_duration. Všechny zdroje načte, pak vybere první kladnou délku. None/nula/záporná délka umožní fallback. Deep/rem/light jsou z téhož zdroje, mohou být null; nekontroluje jejich součet a nedoplňuje je z jiných zařízení. Výstup date→duration/deep/rem/light/source v sekundách.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-7a67322eddd6cf7d"></a>
### `source_breakdown`

**ID:** `SYMBOL-7a67322eddd6cf7d` · **Umístění:** `backend/services/wearable_source_priority.py:540`

```python
source_breakdown(resolved: Mapping[_date, ResolvedPoint]) -> dict[str, int]
```

Spočítá počet vybraných dnů podle zdroje.

**Vstupy, výsledek, účinky a meze:** Mapping date→ResolvedPoint. Každý bod přičte 1, nerozhoduje jeho hodnota nebo kalendářní mezera. Prázdný vstup prázdný dict, bez účinků.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-431ab7e1036c6b80"></a>
### `primary_source`

**ID:** `SYMBOL-431ab7e1036c6b80` · **Umístění:** `backend/services/wearable_source_priority.py:551`

```python
primary_source(resolved: Mapping[_date, ResolvedPoint]) -> Optional[str]
```

Vybere zdroj s nejvyšším počtem dodaných dnů.

**Vstupy, výsledek, účinky a meze:** Používá source_breakdown a callback pro tie-break. Bez bodů None. Shoda známých zdrojů podle SOURCE_IDS, nikoli podle priority dané metriky. Výsledek je shrnutí období, ne přepsání denních voleb.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-427211568a3924bf"></a>
### `primary_source.lambda#1`

**ID:** `SYMBOL-427211568a3924bf` · **Umístění:** `backend/services/wearable_source_priority.py:557`

```python
lambda s
```

Vytvoří klíč počtu a pořadí zdroje pro max.

**Vstupy, výsledek, účinky a meze:** Dvojice counts[s] a záporný index v SOURCE_IDS; neznámý zdroj dostane druhou složku 0. Při úplné shodě rozhodne pořadí vstupního slovníku. Běžný resolver vrací známé zdroje.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-f8b626b4aa9f8c91"></a>
### `source_segments`

**ID:** `SYMBOL-f8b626b4aa9f8c91` · **Umístění:** `backend/services/wearable_source_priority.py:561`

```python
source_segments(resolved: Mapping[_date, ResolvedPoint]) -> list[dict]
```

Rozdělí časově seřazené dostupné dny na úseky stejného původu.

**Vstupy, výsledek, účinky a meze:** Vrací from/to/source/days. Stejný zdroj navazuje i přes chybějící datum, days počítá přítomné body. Změna zdroje založí nový úsek. Není detektorem úplného kalendářního pokrytí.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-94baf4a1ad6db4df"></a>
### `to_legacy_dict`

**ID:** `SYMBOL-94baf4a1ad6db4df` · **Umístění:** `backend/services/wearable_source_priority.py:583`

```python
to_legacy_dict(resolved: Mapping[_date, ResolvedPoint]) -> dict
```

Převede nové datové objekty do staršího reportového tvaru.

**Vstupy, výsledek, účinky a meze:** Date klíče zachová, každý bod převede na value/source bez label. Nuly a původ zůstávají, neřadí ani nemění jednotky. Používá obal resolved_daily v reportu.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

## Modul `backend/routers/wearables.py`

<a id="symbol-8ecb50e086a7c45f"></a>
### `WearableValue`

**ID:** `SYMBOL-8ecb50e086a7c45f` · **Umístění:** `backend/routers/wearables.py:47`

```python
WearableValue(BaseModel)
```

Nese jedno číslo s identifikátorem a názvem zdroje.

**Vstupy, výsledek, účinky a meze:** Pydantic model value float, source string a source_label string, vše povinné. Nedefinuje konkrétní jednotku či klinický rozsah; význam určuje metrika a aggregation.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-d222b64ab860e3ed"></a>
### `WearableDay`

**ID:** `SYMBOL-d222b64ab860e3ed` · **Umístění:** `backend/routers/wearables.py:54`

```python
WearableDay(BaseModel)
```

Sdružuje metriky jednoho kalendářního data.

**Vstupy, výsledek, účinky a meze:** Date je povinný string, metrics mapa názvu na WearableValue. Chybějící metriku nevytváří jako nulu. Model sám nepřepočítává pásmo.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-1d2803cadcde3c0c"></a>
### `WearableDailyResponse`

**ID:** `SYMBOL-1d2803cadcde3c0c` · **Umístění:** `backend/routers/wearables.py:59`

```python
WearableDailyResponse(BaseModel)
```

Spojí denní výsledky, provenienci a důvody chybějících metrik.

**Vstupy, výsledek, účinky a meze:** Povinné days, sources, aggregation a missing; not_configured výchozí prázdný seznam. Sources jsou počty vybraných dnů po metrikách. Žádné součty měření napříč zařízeními ani záruka měřicí kvality.

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.

<a id="symbol-a1455eee9b79df67"></a>
### `get_wearable_daily`

**ID:** `SYMBOL-a1455eee9b79df67` · **Umístění:** `backend/routers/wearables.py:91`

```python
get_wearable_daily(days: int=Query(default=14, ge=1, le=MAX_DAYS), metrics: Optional[str]=Query(default=None, description='Čárkou oddělený seznam metrik; prázdné = všechny.'), current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db))
```

Vrátí metriky účtu podle společných priorit a vysvětlí prázdné výsledky.

**Vstupy, výsledek, účinky a meze:** GET days 1–90 default 14 a optional CSV metrics. Jednou určí pásmo účtu resolve_user_timezone; dnešek a první den jsou kalendářní data v tomto pásmu, interval včetně; filtruje známé metriky v pořadí registru. Načte vlastní profil a pomocný overview se stejným pásmem: okno od půlnoci prvního dne do půlnoci po posledním dni v pásmu účtu, tz_name = klíč pásma (bez klíče Europe/Prague). Profil bez platného pásma vede přes výchozí pásmo serveru na Europe/Prague, tedy dřívější okno. Chyba overview vede k None. Pro každou metriku zavolá resolver; prázdnou zařadí not_configured jen při metric_has_source přesně False, jinak missing. Dostupná čísla převede float, chybný převod vynechá. Den řadí vzestupně, zdroje počítá před převodem. Bez commitu a serverové cache; chyby profilového či datového dotazu se šíří. Oprava pomocného okna (revize `7542ac8a`) není v backendu 1.52.0, nasazeném 30. října 2026; obsahují ji nasazené backendy od 1.53.0 (1. listopadu 2026) včetně backendu 1.56.0 (nasazen 18. listopadu 2026).

**Souvislosti:** [Souvislý výklad](../../technika/priorita-wearables.md) obsahuje 18 metrik, nuly, fáze spánku, preference a původ. [API](../../api/operace/wearables.md) vysvětluje filtrování, prázdné výsledky a meze pomocného přehledu. Registry dostupnosti zde byly náhradou, nejde o fyzický průchod hodinek.
