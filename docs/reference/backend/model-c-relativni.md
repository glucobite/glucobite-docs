# Model C: úplná reference relativního hodnocení

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-relativni.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 48 kontrol včetně původních bootstrapů se 4 000 opakováními a celého syntetického preflight/primary/reproduce se skutečným malým zdrojovým učením. Výslovně byly nahrazeny dvě SHA odpovědi, cílové cache a development loader; všechny soubory nově vznikly v dokumentaci. Původní výzkumná data, produkce ani klinická validace použity nebyly.


## `backend/scripts/nightly_model_c_relative_review.py` — celý modul


<a id="symbol-94250e1ff6716070"></a>

### `_relative`

Identita `SYMBOL-94250e1ff6716070`.

```python
_relative(path: Path) -> str
```

Vrátí cestu relativní ke kořenu repozitáře se slash oddělovači.

**Účinky, chyby a čas:** Čisté; cesta mimo kořen ValueError, bez scrubování obsahu.

**Návaznosti a ověření:** Cílová metadata a manifest; skutečné dokumentační cesty pod repozitářem ověřeny.


<a id="symbol-8aaa1a1cf249aacf"></a>

### `_verify_frozen_inputs`

Identita `SYMBOL-8aaa1a1cf249aacf`.

```python
_verify_frozen_inputs(args: argparse.Namespace) -> None
```

Ověří SHA specifikace, rodiče a sedmi NPZ, zakáže serving a vyžaduje čtyři jména polí v ZIP seznamu.

**Účinky, chyby a čas:** Čte celé soubory pro hash a seznam členů NPZ, neověřuje jejich obsah/typ/tvar. Neshody RuntimeError, chybné ZIP/JSON propaguje.

**Návaznosti a ověření:** Všechny tři režimy; skutečné syntetické cache hashe a chybějící pole ověřeny s explicitně náhradními dvěma SHA a konfigurací cílů.


<a id="symbol-c38d2dcdf58ee5e8"></a>

### `_load_normalized`

Identita `SYMBOL-c38d2dcdf58ee5e8`.

```python
_load_normalized(path: Path) -> dict[str, np.ndarray]
```

Zkopíruje všechna NPZ pole při allow_pickle=False.

**Účinky, chyby a čas:** Čtení, bez vlastní kontroly hashů a strukturálních invariantů.

**Návaznosti a ověření:** Primární tvorba skóre; celé původní načtení nových cache provedeno.


<a id="symbol-9d1633c1b053fddd"></a>

### `_npz_bytes`

Identita `SYMBOL-9d1633c1b053fddd`.

```python
_npz_bytes(arrays: Mapping[str, np.ndarray]) -> bytes
```

Vrátí komprimované NPZ bajty předaných NumPy polí.

**Účinky, chyby a čas:** Bez diskového zápisu a bez validace významu.

**Návaznosti a ověření:** Odvozená skórová tabulka; skutečná syntetická serializace/reprodukce.


<a id="symbol-6bf0fe3aba5010ba"></a>

### `_source_surface`

Identita `SYMBOL-6bf0fe3aba5010ba`.

```python
_source_surface(arrays_by_study: Mapping[str, Mapping[str, np.ndarray]]) -> dict
```

Oddělí osoby vývojových studií do fit/kalibrace, naučí sdruženou logistiku a zdrojový Platt s rovnou celkovou vahou studií.

**Účinky, chyby a čas:** Učení v paměti; nevyhovující zdrojové role mohou selhat, žádné cílové učení.

**Návaznosti a ověření:** Primární main. Skutečný malý fit proveden nad výslovně vymyšlenou vývojovou čtveřicí; reproduce jej nevolá.


<a id="symbol-ffb43f65bb63a65d"></a>

### `_running_percentiles`

Identita `SYMBOL-ffb43f65bb63a65d`.

```python
_running_percentiles(scores: np.ndarray, subjects: np.ndarray, decision_times_ns: np.ndarray) -> tuple[np.ndarray, np.ndarray]
```

Po osobách seřadí čas/index a po třiceti předchozích řádcích vypočte mid-rank aktuálního skóre vůči historii, potom jej připojí.

**Účinky, chyby a čas:** Čisté, vrací float64 percentily a int32 prior counts. Stejný čas zahrne dřívější index; NaN skóre není odmítnuto a může dát konečný nízký rank.

**Návaznosti a ověření:** _build_surface. Ověřeny warm-up, shody, izolace osob, neměnnost vůči budoucímu skóre a obě hranice času/NaN.


<a id="symbol-82ab9d4f4e17b0bc"></a>

### `_build_surface`

Identita `SYMBOL-82ab9d4f4e17b0bc`.

```python
_build_surface(source: Mapping[str, object]) -> tuple[dict[str, np.ndarray], dict]
```

Načte sedm cílových cache, ověří délky základních polí a 2D features, předpoví zdrojové skóre a percentily a spojí sedm odvozených polí s metadaty vstupů.

**Účinky, chyby a čas:** Čte cache a počítá, nic nezapisuje. Hashe znovu nekontroluje, vlastní kontrola šířky 51 chybí; model může odmítnout tvar. Labely pouze přenáší.

**Návaznosti a ověření:** Celá původní funkce provedena uvnitř syntetického main, 6 720 řádků ze sedmi nových cache.


<a id="symbol-d4f4a7de9047d70d"></a>

### `_seed`

Identita `SYMBOL-d4f4a7de9047d70d`.

```python
_seed(cohort: str, role: str) -> int
```

Ze SHA verze, specifikace, kohorty a role vezme prvních osm bajtů jako nezáporné big-endian číslo.

**Účinky, chyby a čas:** Čisté deterministické semínko; jiná role odděluje bootstrapové sekvence.

**Návaznosti a ověření:** Makro AUROC a poměr četností; rozdílné role skutečně ověřeny.


<a id="symbol-46cf66fce42ee53c"></a>

### `_round`

Identita `SYMBOL-46cf66fce42ee53c`.

```python
_round(value: float, digits: int=8) -> float
```

Převede hodnotu na float a zaokrouhlí, výchozí přesnost osm míst.

**Účinky, chyby a čas:** Čisté, NaN/inf obecně nevaliduje.

**Návaznosti a ověření:** Souhrny AUROC, CI, parametrů a četností; zaokrouhlení ověřeno.


<a id="symbol-34259fc8572d0135"></a>

### `_ci`

Identita `SYMBOL-34259fc8572d0135`.

```python
_ci(values: Sequence[float]) -> list[float]
```

Vrátí zaokrouhlené kvantily 2,5 % a 97,5 % z numerické sekvence.

**Účinky, chyby a čas:** Čisté; prázdné nebo neplatné vstupy nemají vlastní ochranu. CI je zaokrouhleno před porovnáním prahu.

**Návaznosti a ověření:** Bootstrapové panely; ověřeno proti explicitním kvantilům dvou bodů.


<a id="symbol-2a1df4aedd4605ef"></a>

### `_smoothed_rate_ratio`

Identita `SYMBOL-2a1df4aedd4605ef`.

```python
_smoothed_rate_ratio(top_y: np.ndarray, low_y: np.ndarray) -> float
```

Vydělí Jeffreysovsky vyhlazenou horní četnost dolní četností, každé přidá 0,5 pozitivního a jedno okno do jmenovatele.

**Účinky, chyby a čas:** Čisté; pro dvě prázdné skupiny vrátí 1, ne nedostatek podpory. Nevaliduje binární labely.

**Návaznosti a ověření:** Bodový i bootstrapový poměr. Ověřen explicitní výpočet i prázdná hranice; podporu posuzuje volající.


<a id="symbol-d706aea199cbf2ce"></a>

### `_cohort_review`

Identita `SYMBOL-d706aea199cbf2ce`.

```python
_cohort_review(surface: Mapping[str, np.ndarray], cohort: str) -> dict
```

Oddělí warm a způsobilé osoby, ověří kohortní podporu, spočte osobní makro AUROC a 4 000 bootstrapů, potom horní/dolní RR a další 4 000 osobních bootstrapů.

**Účinky, chyby a čas:** Čisté výpočty. Při nedostatečné kohortě oba panely None; při nedostatečných skupinách status insufficient_support i s panely. RS07 počítá pozitivní jen v porovnávaných skupinách; prázdné nevážené četnosti mohou být NaN.

**Návaznosti a ověření:** Původní plné bootstrapy skutečně provedly PASS, chybějící kohortu a případ pozitivních pouze uprostřed. Přísná CI hranice 0,60 ověřena původní podmínkou.


<a id="symbol-da8cdbd47aedcb4b"></a>

### `_north_star_requirements`

Identita `SYMBOL-da8cdbd47aedcb4b`.

```python
_north_star_requirements(cohort_results: Mapping[str, Mapping]) -> dict
```

Vrátí aritmetické minimum 16 osob/48 pozitivních pro dva panely, plánovací rezervu 20/60 a nezáporné deficity osob/oken/pozitivních podle kohort.

**Účinky, chyby a čas:** Čisté, nepočítá statistickou sílu ani úplný deficit enrichment skupin.

**Návaznosti a ověření:** Plánovací souhrn v reportu; minimum, rezerva a chybějících osm osob skutečně ověřeny.


<a id="symbol-1451dcd6d4696807"></a>

### `_evaluate`

Identita `SYMBOL-1451dcd6d4696807`.

```python
_evaluate(surface: Mapping[str, np.ndarray], metadata: Mapping) -> dict
```

Vyhodnotí všech sedm názvů kohort a při nejméně dvou PASS vrátí podporu budoucího návrhu, jinak WAIT_FOR_NORTH_STAR; přidá scope, pravidla a plán sběru.

**Účinky, chyby a čas:** Čistý výsledek bez serving/M4. Neověřuje nezávislost osob mezi různými kohortami ani neprovádí nový externí test.

**Návaznosti a ověření:** Skutečně provedeno na syntetických dvou PASS a pěti nepodporovaných kohortách; full main měl syntetický WAIT.


<a id="symbol-e868070890af5609"></a>

### `_markdown`

Identita `SYMBOL-e868070890af5609`.

```python
_markdown(report: Mapping) -> bytes
```

Vytvoří český UTF-8 výklad verdiktu, podpory, AUROC/CI, RR/CI, interpretace a plánovacích čísel.

**Účinky, chyby a čas:** Čisté bajty s LF; chybějící klíče chybují. Pevné tvrzení strictly earlier přehlíží shodné timestampy a metodické věty nejsou nově provedeným auditem.

**Návaznosti a ověření:** Skutečné kladné i WAIT syntetické texty vykresleny a bajtově reprodukovány.


<a id="symbol-eb14e3b8c10725c6"></a>

### `_artifact_manifest`

Identita `SYMBOL-eb14e3b8c10725c6`.

```python
_artifact_manifest(args: argparse.Namespace, metadata: Mapping) -> dict
```

Hashuje a změří spec/reporty/surface/metadata, přidá SHA skriptu a deklarované cílové vstupy.

**Účinky, chyby a čas:** Read-only, cesty musejí ležet pod kořenem; chybějící soubory chybují. Ledger/rodič nejsou samostatnými položkami pětice.

**Návaznosti a ověření:** Původní manifest skutečně vytvořen a porovnán při syntetické reprodukci.


<a id="symbol-83ed9a03ec537662"></a>

### `main`

Identita `SYMBOL-83ed9a03ec537662`.

```python
main() -> None
```

Preflight ověří vstupy; primary zapíše ledger, fitne zdroj, vytvoří odvozená skóre/metadata a reporty; reproduce hodnotí uloženou surface bez nového fitu a porovná reporty i manifest.

**Účinky, chyby a čas:** Nemá historical-label guard a nebuduje labely. Reprodukce znovu hashově čte sedm vstupních NPZ, kontroluje ledger/script a surface SHA; jednotlivé zápisy nejsou transakce ani O_EXCL.

**Návaznosti a ověření:** Celý původní preflight/primary/reproduce skutečně proveden s explicitně syntetickými cache, development loaderem a dvěma SHA stuby. Odmítnuta opakovaná primary i změněný Markdown, ověřeno žádné nové učení při reproduce. Žádná původní výzkumná data.
