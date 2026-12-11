# Model C: úplná reference potvrzování PSO3/PSO4

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-nocni-pso.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 43 kontrol původních funkcí, syntetických ZIP, skutečného malého zdrojového modelu a kalibrace. Hlavní vstupní bod se ověřoval pouze po ochranu současného labelu s výslovně náhradními výsledky hashování. Skutečné kohorty, původní cache, větev za ochranou ani klinická validace spuštěny nebyly.


## `backend/scripts/nightly_model_c_new_cohorts.py` — celý modul


<a id="symbol-308284e19817d789"></a>

### `_parse_ns`

Identita `SYMBOL-308284e19817d789`.

```python
_parse_ns(value: str) -> int
```

Ořízne text času a přes NumPy datetime64 převede na celé nanosekundy.

**Účinky, chyby a čas:** Čisté; nepřevoditelný čas ValueError, prázdný čas se stane int64 reprezentací NaT, kterou neodmítá.

**Návaznosti a ověření:** Normalizace i kontrola nocí. Ověřeno oříznutí, chyba i prázdný čas.


<a id="symbol-3b23200e3bfc08f4"></a>

### `_pipe_rows`

Identita `SYMBOL-3b23200e3bfc08f4`.

```python
_pipe_rows(archive: zipfile.ZipFile, entry: str) -> Iterable[dict[str, str]]
```

Líně čte pojmenovaný člen ZIP jako Latin-1 tabulku oddělenou svislítkem a vrací slovníky řádků.

**Účinky, chyby a čas:** Čtení archivu; context managery zavírají stream. Chybějící člen, poškozený ZIP a I/O chyby propaguje.

**Návaznosti a ověření:** _read_target_events a adjudikace; skutečné nově vytvořené ZIP ověřeny.


<a id="symbol-eeebbc9f701f1fc2"></a>

### `_read_target_events`

Identita `SYMBOL-eeebbc9f701f1fc2`.

```python
_read_target_events(study: str, config: Mapping[str, object]) -> tuple[dict, dict]
```

Načte CGM v mg/dl a kladné fyzické bolusy v U, spojí osoby s obojím, použije builder v2 a vrátí šest normalizovaných polí a podrobný souhrn.

**Účinky, chyby a čas:** Čte ZIP, nic nezapisuje. Syntaktické chyby počítá odděleně od filtrovaných hodnot; čas NaT explicitně nevylučuje. Prázdný výsledek má features 0 × 51.

**Návaznosti a ověření:** Hlavní normalizace; všechna původní těla skutečně ověřena syntetickým archivem, žádná původní kohorta.


<a id="symbol-762dc84305a86c1f"></a>

### `_read_target_events.lambda#1`

Identita `SYMBOL-762dc84305a86c1f`.

```python
lambda value
```

Řadí průnik osob podle délky ID a jeho textové hodnoty.

**Účinky, chyby a čas:** Čistý řadicí klíč; nejde o obecné numerické parsování ID.

**Návaznosti a ověření:** Ověřeno pořadí 2 před 10; builder řeší vlastní časové pořadí.


<a id="symbol-69d239f4b812e04a"></a>

### `_npz_bytes`

Identita `SYMBOL-69d239f4b812e04a`.

```python
_npz_bytes(arrays: Mapping[str, np.ndarray]) -> bytes
```

Zkomprimuje předaná NumPy pole do NPZ v paměťovém bufferu a vrátí bajty.

**Účinky, chyby a čas:** Bez souborového zápisu; chyby serializace propaguje. Neověřuje klinický význam nebo původ polí.

**Návaznosti a ověření:** _save_normalized; skutečný syntetický zápis a načtení ověřeny.


<a id="symbol-e72a5c17e7853647"></a>

### `_save_normalized`

Identita `SYMBOL-e72a5c17e7853647`.

```python
_save_normalized(path: Path, arrays: Mapping[str, np.ndarray]) -> None
```

Předá bajty normalizovaného NPZ společnému ověřenému atomickému zápisu.

**Účinky, chyby a čas:** Souborový zápis se zálohou při přepsání existujícího cíle; jednotlivý soubor, nikoli transakce celého běhu.

**Návaznosti a ověření:** Primární i chybějící reprodukční cache. Skutečně zapisováno pouze do dokumentační složky.


<a id="symbol-63e355f77484d050"></a>

### `_load_normalized`

Identita `SYMBOL-63e355f77484d050`.

```python
_load_normalized(path: Path) -> dict[str, np.ndarray]
```

Načte všechna pole NPZ s allow_pickle=False a vrátí jejich kopie.

**Účinky, chyby a čas:** Čtení disku; neporovnává souborový ani logický hash se souhrnem, nevyžaduje sadu klíčů. Poškození/zakázaný objekt propaguje chybu.

**Návaznosti a ověření:** Reprodukce; synteticky prokázáno načtení změněných labelů bez samostatné kontroly původu.


<a id="symbol-7a36edffb38ee9a1"></a>

### `_source_surface`

Identita `SYMBOL-7a36edffb38ee9a1`.

```python
_source_surface(arrays_by_study: Mapping[str, Mapping[str, np.ndarray]]) -> dict
```

Oddělí fit a kalibrační osoby každé zdrojové studie, spojí fit řádky do jedné logistické pipeline a fitne jeden Plattův převod s rovnými vahami studií.

**Účinky, chyby a čas:** Skutečné učení v paměti, bez diskového zápisu; prázdné nebo jednotřídní zdrojové role mohou selhat ve společných knihovnách.

**Návaznosti a ověření:** Vrací model, kalibrátor, počty a souhrn rolí. Skutečný malý model na čtyřech vymyšlených zdrojích ověřen.


<a id="symbol-7c955387410fdf87"></a>

### `_evaluate_target`

Identita `SYMBOL-7c955387410fdf87`.

```python
_evaluate_target(study: str, arrays: Mapping[str, np.ndarray], source: Mapping) -> dict
```

Vyhradí šestnáct cílových osob pro ridge úpravu interceptu/sklonu s lambda 20, ostatní pro metriky a podporu nejméně osmi osob a dvaceti pozitivních oken.

**Účinky, chyby a čas:** Výpočet a fit v paměti; méně než šestnáct osob vrací nehodnotitelnost, prázdná/jednotřídní evaluace metriky None a neúspěch. Chyby modelu propaguje.

**Návaznosti a ověření:** Používá společnou kalibrační bránu M3-v2, bez minima 500 oken. Ověřeny hrany 15/16/23/24 osob a neměnnost fitu při změně hodnoticích labelů.


<a id="symbol-43ec7d33f0c8b997"></a>

### `_pso3_adjudication_cross_check`

Identita `SYMBOL-43ec7d33f0c8b997`.

```python
_pso3_adjudication_cross_check(zip_path: Path, arrays: Mapping[str, np.ndarray]) -> dict
```

Z posouzených nocí a relací PSO3 spočte unikátní a mapované kladné noci a pozitivní modelová okna s průnikem dávka až dávka + 240 minut.

**Účinky, chyby a čas:** Čte ZIP. Dotyk hranic se počítá; duplicita relace přepíše interval. Není to nový label ani úplný výpočet senzitivity/specifity.

**Návaznosti a ověření:** Samostatný kontrolní souhrn v main i při reprodukci. Ověřena deduplikace, chybějící relace a přesný dotyk konce okna.


<a id="symbol-6e7058c57dc870e4"></a>

### `_markdown`

Identita `SYMBOL-6e7058c57dc870e4`.

```python
_markdown(report: Mapping) -> bytes
```

Převede výsledkový slovník na český UTF-8 Markdown s tabulkou po studiích, metodickými větami a omezeními.

**Účinky, chyby a čas:** Čisté bajty s koncovým LF; chybějící základní klíče vyvolají chybu. Vnořené metriky používají náhradní hodnoty, pevné věty nejsou důkazem jejich splnění.

**Návaznosti a ověření:** Výsledkový text; skutečně vykreslen hodnotitelný i jednotřídní syntetický výsledek.


<a id="symbol-30c38b3bc76c6934"></a>

### `main`

Identita `SYMBOL-30c38b3bc76c6934`.

```python
main() -> None
```

Ověří SHA specifikace, hypotézy a obou ZIP, zastaví nekompatibilní historický label; za touto ochranou řídí ledger, normalizaci, vývojový model, dvě cílové evaluace a reporty.

**Účinky, chyby a čas:** Dnes oba režimy odmítne po hashování vstupů, před dekódováním a zápisy. Zachovaný ledger není výhradní O_EXCL; reprodukce nekontroluje cache hashe a při chybějící dvojici znovu normalizuje. Jednotlivé zápisy nejsou jedna transakce.

**Návaznosti a ověření:** Celé tělo přečteno. Skutečné spuštění pouze po současné odmítnutí, s explicitně náhradními hash výsledky, bez skutečných ZIP. serving_approved a m4_started zůstávají False.
