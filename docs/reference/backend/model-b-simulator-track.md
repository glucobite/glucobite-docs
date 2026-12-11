# Model B: úplná reference dávkového simulátorového běhu

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-simulator-track.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 60 úspěšných kontrol nad umělými response tabulkami, včetně skutečných malých LightGBM fitů, celého _analyse, rendereru a run s výslovně nahrazeným poskytovatelem vstupních surfaces/parametrických hashů. Fyziologie simglucose, procesový pool a CLI nebyly spuštěny.


## `backend/scripts/model_b_simulator_track.py` — celý modul


<a id="symbol-7777d655e150001a"></a>

### `_iso`

Identita `SYMBOL-7777d655e150001a`.

```python
_iso(value: datetime) -> str
```

Převede datetime do UTC ISO a nahradí offset znakem Z.

**Účinky, chyby a čas:** Čisté. Naive čas explicitně neodmítá a astimezone může použít lokální pásmo.

**Návaznosti a ověření:** Kanonické časové údaje scénářů/reportu; běžné scénáře jsou UTC.


<a id="symbol-ff2c0f397ebdc545"></a>

### `_episode_id`

Identita `SYMBOL-ff2c0f397ebdc545`.

```python
_episode_id(patient_name: str, scenario_id: str) -> str
```

Spojí jméno s nahrazeným # za pomlčku, dvě podtržítka a ID scénáře.

**Účinky, chyby a čas:** Čisté, neprovádí obecnou sanitizaci cest.

**Návaznosti a ověření:** Stabilní jméno epizodového JSON. Očekává pevný vlastní katalog jmen/scénářů.


<a id="symbol-03e2104a68e90d68"></a>

### `_read_patient_therapy`

Identita `SYMBOL-03e2104a68e90d68`.

```python
_read_patient_therapy(patient_name: str) -> tuple[float, float]
```

Přes BBController(target=110) načte Quest a pro právě jeden řádek jména vrátí CR a CF.

**Účinky, chyby a čas:** Lazy import simulátoru a čtení jeho parametrů. Nula/více řádků ValueError; konečnost a kladnost se zde neověřuje.

**Návaznosti a ověření:** Parametry virtuální pravidlové kalkulačky; nejsou přímými příznaky modelu. Přečteno staticky, neprovedeno.


<a id="symbol-113f8bc7a38d691d"></a>

### `_basal_rate`

Identita `SYMBOL-113f8bc7a38d691d`.

```python
_basal_rate(patient) -> float
```

Spočte u2ss krát BW děleno 6000 jako bazální rychlost.

**Účinky, chyby a čas:** Čisté, očekává privátní _params rozhraní pacienta, bez kontrol konečnosti.

**Návaznosti a ověření:** Působí ve fyziologii simulátoru, nevkládá se do bolusového IOB. Vzorec ověřen.


<a id="symbol-409452435de8f158"></a>

### `_history_slope_mmol`

Identita `SYMBOL-409452435de8f158`.

```python
_history_slope_mmol(env, at: datetime) -> float
```

Z CGM včetně obou krajů posledních 30 minut fitne přímku mmol/l proti minutám relativně k at.

**Účinky, chyby a čas:** Čisté, méně dvou bodů vrací 0; ne-konečné či stejnočasové vstupy výslovně nefiltruje. zip kratší historie zkrátí.

**Návaznosti a ověření:** Trend pro přípravnou dávku. Cílový trend používá odděleně společný feature kontrakt.


<a id="symbol-41e886dd7fe81c55"></a>

### `_raw_cgm`

Identita `SYMBOL-41e886dd7fe81c55`.

```python
_raw_cgm(env, episode_id: str) -> tuple[RawCgmReading, ...]
```

Celou dvojici časové/CGM historie převede na RawCgmReading, mg/dl dělí 18, čas i dostupnost převádí do UTC a dá epizodovou identitu.

**Účinky, chyby a čas:** Čisté objekty; samo historii v čase neřeže ani nevaliduje hodnoty. zip při rozdílných délkách zkrátí.

**Návaznosti a ověření:** Vstup CgmDataContract i outcome větví; výběr před akcí zajišťuje stav prostředí a kontrakt.


<a id="symbol-4a032017f87f57ab"></a>

### `_subject`

Identita `SYMBOL-4a032017f87f57ab`.

```python
_subject(*, env, patient_name: str, episode_id: str, prior_events: Sequence[InsulinEvent], target_event: InsulinEvent | None, coverage_start: datetime, coverage_end: datetime) -> PublicSubject
```

Sestaví PublicSubject z CGM prostředí, předchozích a případné cílové dávky, deklarovaného pokrytí a metadat simulace.

**Účinky, chyby a čas:** Čisté nad objekty; dávky setřídí a bazál nepřidává. Pokrytí bere jako vstup, neověřuje integritu simulace.

**Návaznosti a ověření:** Převod simulace do běžného B kontraktu a causal_iob; příznaky i outcome tak sdílejí vlastní výpočty aplikace.


<a id="symbol-4f54d5c7ce00ed5e"></a>

### `_subject.lambda#1`

Identita `SYMBOL-4f54d5c7ce00ed5e`.

```python
lambda item
```

Řadicí klíč timestamp a event_id inzulinové události.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí událostí virtuálního subjektu.


<a id="symbol-ed38d225a810fe95"></a>

### `_step`

Identita `SYMBOL-ed38d225a810fe95`.

```python
_step(env, *, basal_rate: float, bolus_units: float=0.0) -> bool
```

Předá bazál a bolus/sample_time do Action a vrátí bool done z env.step.

**Účinky, chyby a čas:** Mění předané prostředí. Nulový sample_time může dělit nulou; validační chyby prostředí propaguje.

**Návaznosti a ověření:** Převod U na rychlost jednoho kroku. Ověřen s jednoduchým Action a umělým prostředím, bez fyziologie.


<a id="symbol-4dedadfdbf068e92"></a>

### `_simulate_surface`

Identita `SYMBOL-4dedadfdbf068e92`.

```python
_simulate_surface(task: tuple[str, dict[str, object]]) -> dict[str, object]
```

Vytvoří pacienta/senzor/pumpu/scénář, provede přípravu, vytvoří kauzální příznaky a osm deep-copy větví s rozdílnou cílovou dávkou; vrátí úplnou response plochu.

**Účinky, chyby a čas:** Spouští fyziologii a importy třetí strany, nastavuje runtime env výchozí cache. Přípravný terminal, nesoulad kadence, chybějící příznaky/IOB, abstinence pravidla nebo neplatný běžný outcome vyvolá RuntimeError. Terminal po akci dostane TIR 0 a low při latentním BG <10, jinak high.

**Návaznosti a ověření:** Celé tělo přečteno, fyziologie nespouštěna. Párový invariant plyne z deepcopy společného snímku; sedm politik plus stres 4. Každý výstup výslovně research/serving False.


<a id="symbol-065e637ac138410c"></a>

### `_tasks`

Identita `SYMBOL-065e637ac138410c`.

```python
_tasks() -> list[tuple[str, dict[str, object]]]
```

Kartézský součin 30 virtuálních pacientů a čtyř dataclass scénářů převedených do dict.

**Účinky, chyby a čas:** Čisté, pořadí pacient potom scénář.

**Návaznosti a ověření:** 120 stabilních úloh; ověřen počet a osobní katalog.


<a id="symbol-4651acfecc638aea"></a>

### `_normalise_surface_schema`

Identita `SYMBOL-4651acfecc638aea`.

```python
_normalise_surface_schema(payload: dict[str, object]) -> dict[str, object]
```

V každém outcome doplní catastrophic flag a sjednotí terminal_direction podle hypo_l2, latentní terminal_bg vždy nastaví None.

**Účinky, chyby a čas:** Mění předaný dict in place. Chybějící mapa či neslovníkový řádek ValueError; jiné povinné outcome položky zde neověřuje.

**Návaznosti a ověření:** Kompatibilita staré a nové cache před hashováním; i nově spočtené latentní BG se při této normalizaci ztratí.


<a id="symbol-ff61a4b7871ddfc5"></a>

### `_load_or_generate_surfaces`

Identita `SYMBOL-ff61a4b7871ddfc5`.

```python
_load_or_generate_surfaces(cache_dir: Path, *, workers: int, force: bool, max_new: int | None=None, require_complete: bool=True) -> tuple[list[dict[str, object]], dict[str, str]]
```

Pro katalog načte cache stejné verze nebo vygeneruje chybějící úlohy, zapisuje epizody/progress, vrací uspořádané surfaces a hashe všech JSON v episodes.

**Účinky, chyby a čas:** Čtení/zápisy, při workers>1 procesový pool. Přijetí cache kontroluje verzi, ne parametry, pacienta, roli či scénář. require_complete odmítne chybějící úlohy. max_new omezuje jen pending, nevynucuje kladnost na helper úrovni.

**Návaznosti a ověření:** Ověřena cache-only větev a partial bez fyziologie, včetně nesouvisejícího JSON v hashi a přijetí změněného pacienta/role. CLI validuje max_new a workers.


<a id="symbol-24ba3af75fadc8ad"></a>

### `_surface_digest`

Identita `SYMBOL-24ba3af75fadc8ad`.

```python
_surface_digest(file_hashes: Mapping[str, str]) -> str
```

Hashuje setříděné názvy souborů, nulový oddělovač, jejich ASCII hashe a LF; přidá sha256 prefix.

**Účinky, chyby a čas:** Čisté, předaná mapa je autoritativní, obsah souborů sám nečte.

**Návaznosti a ověření:** Datasetový otisk a reprodukce. Ověřena nezávislost na pořadí mapy a citlivost na její obsah.


<a id="symbol-a8ae35a0f6abc252"></a>

### `_fit_regressor`

Identita `SYMBOL-a8ae35a0f6abc252`.

```python
_fit_regressor(x: np.ndarray, y: np.ndarray)
```

Vytvoří a fitne LGBMRegressor s L1 ztrátou, 120 stromy, learning rate 0.04, 7 listy, hloubkou 3, minimem 5 v listu, L2 penalizací 1, seedem 20260718 a jedním vláknem.

**Účinky, chyby a čas:** Skutečné učení v paměti, bez samostatného zápisu vah. Číselnou/rozměrovou chybu propouští knihovna. Vstupní názvy bere z 22 feature names.

**Návaznosti a ověření:** Používá se pro behavior i policy. V dokumentaci skutečně fitováno instalovaným LightGBM na umělé matici, bez fyziologických výsledků.


<a id="symbol-e3fdd796d1e73fe4"></a>

### `_arrays`

Identita `SYMBOL-e3fdd796d1e73fe4`.

```python
_arrays(episodes: Sequence[Mapping[str, object]]) -> tuple[np.ndarray, np.ndarray, np.ndarray]
```

Vrátí X příznaků, pravidlové dávky a oracle faktory odvozené ze všech sedmi povolených alternativ každé epizody.

**Účinky, chyby a čas:** Čisté, čte budoucí outcomes i pro tune/confirm. Prázdný X má nestandardní jednorozměrný tvar; chybějící data a faktory propagují chyby.

**Návaznosti a ověření:** Volá se pro všechny tři role ještě před prvními fity. Confirm oracle se později neučí, ale jeho dřívější čtení vyvrací doslovné tvrzení o prvním otevření až po freeze.


<a id="symbol-c3871774999fe48a"></a>

### `_factors_from_prediction`

Identita `SYMBOL-c3871774999fe48a`.

```python
_factors_from_prediction(episodes: Sequence[Mapping[str, object]], predictions: Sequence[float], *, shrinkage: float, prediction_kind: str) -> dict[str, float]
```

U dose vydělí predikci pravidlem, při pravidlu <=0 použije 1; jinak zeslabí odchylku faktoru shrinkage a vybere nejbližší povolený faktor.

**Účinky, chyby a čas:** Čisté; dose větev shrinkage ignoruje. zip tiše zkrátí nestejné délky. Jakýkoli prediction_kind kromě dose jde faktorovou větví.

**Návaznosti a ověření:** Behavior clone versus learned policy. Ověřeno zeslabení na pravidlo a zkrácený vstup.


<a id="symbol-e1a57e510f90e991"></a>

### `_point_metrics`

Identita `SYMBOL-e1a57e510f90e991`.

```python
_point_metrics(episodes: Sequence[Mapping[str, object]], factors: Mapping[str, float]) -> dict[str, float]
```

Vybere outcome dané politiky a faktoru 1, vrátí průměrný TIR, rozdíl v pp a počty L1/L2 obou větví.

**Účinky, chyby a čas:** Čisté, váží epizody stejně. Prázdný seznam může dávat NaN; chybějící faktor KeyError.

**Návaznosti a ověření:** Tune výběr a reportové body confirm. Bootstrap později váží stejně pacienty, což se při nestejném počtu epizod liší.


<a id="symbol-4883755d401b8bb7"></a>

### `_analyse`

Identita `SYMBOL-4883755d401b8bb7`.

```python
_analyse(surfaces: Sequence[Mapping[str, object]], *, dataset_hash: str, source_hashes: Mapping[str, str]) -> tuple[dict[str, object], bytes]
```

Rozdělí podle uložených rolí, fitne behavior a oracle regrese na train, na tune zvolí shrinkage, na confirm spočte páry/CI/zátěž a gate; vrací report a bytes policy modelu.

**Účinky, chyby a čas:** Skutečné fits v paměti. Nevaliduje znovu původ uložených rolí ani tvrzený překryv 0; confirm arrays/oracle načítá před fit/freeze. Role/počty/missing data mohou vyvolat chyby helperů či knihovny.

**Návaznosti a ověření:** Celá funkce skutečně ověřena na 120 vymyšlených response řádcích. Train a tune vstupy nevycházejí z confirm cíle; doslovný sealed-read claim je však silnější než kód. Serving vždy False.


<a id="symbol-9e33efd38bf88021"></a>

### `_analyse.lambda#1`

Identita `SYMBOL-9e33efd38bf88021`.

```python
lambda item
```

Pro tune variantu vrátí lexikografický klíč bezpečnostní noninferiority, TIR rozdílu a záporného shrinkage.

**Účinky, chyby a čas:** Čistý callback; max upřednostní bezpečnou variantu, vyšší TIR a při shodě menší zásah.

**Návaznosti a ověření:** Bodový výběr politiky výhradně z tune, nikoli intervalová confirm brána.


<a id="symbol-1aa96ee07582ac20"></a>

### `_render_report`

Identita `SYMBOL-1aa96ee07582ac20`.

```python
_render_report(result: Mapping[str, object]) -> bytes
```

Z výsledku vykreslí úplný český UTF-8 Markdown: role, baseline/policy, tune, CI, gate, hranice a reprodukce.

**Účinky, chyby a čas:** Čisté, předpokládá úplný report a číselné metriky, sjednotí LF. Obsahuje pevné datum i tvrzení 30 osob/4 scénáře a jednorázové otevření confirm.

**Návaznosti a ověření:** Skutečně vykreslen na umělém výsledku. Pevný prose text není dodatečné ověření průběhu ani klinická evidence.


<a id="symbol-9e7022fb6cbfdac6"></a>

### `_source_parameter_hashes`

Identita `SYMBOL-9e7022fb6cbfdac6`.

```python
_source_parameter_hashes() -> dict[str, str]
```

V instalaci simglucose hashne Quest, vpatient, sensor a pump CSV.

**Účinky, chyby a čas:** Import knihovny a čtení čtyř parametrických souborů; chyby propouští. Nehashuje celý kód knihovny ani vlastní orchestrace.

**Návaznosti a ověření:** Parametrická provenience reportu. Helper přečten, v dokumentačním run nahrazen explicitní syntetickou mapou; hashe se nepoužijí k odmítnutí staré cache.


<a id="symbol-56d9b28a28ccc335"></a>

### `run`

Identita `SYMBOL-56d9b28a28ccc335`.

```python
run(*, cache_dir: Path, reproduction_cache_dir: Path | None, docs_dir: Path, workers: int, force: bool) -> dict[str, object]
```

Získá surfaces a jejich hash, volitelně porovná druhou cache, dvakrát analyzuje/fituje a vyžádá byte shodu; zapíše JSON/MD/manifest a policy weights, znovu přečte tři reporty a vyžádá LF.

**Účinky, chyby a čas:** Rozsáhlé čtení/zápisy a učení; různé reprodukce RuntimeError, změněný výstup OSError. Jednotlivé zápisy atomické, sada nikoli. Druhá cesta nemusí být jiná či čerstvá. Behavior model jen hash, ne samostatně uložené váhy.

**Návaznosti a ověření:** Skutečný run ověřen s nahrazeným poskytovatelem umělých surfaces/parametrických hashů; zbytek dvojího fitu, rendereru a zápisů původní. Výsledek není spuštění fyziologie ani nezávislá studie.


<a id="symbol-5647931a72789af4"></a>

### `main`

Identita `SYMBOL-5647931a72789af4`.

```python
main() -> int
```

Parsuje cache/repro/docs/workers/force/generate-only/max-new, validuje kladné workers a max-new, provede generation nebo run a vytiskne souhrn.

**Účinky, chyby a čas:** CLI s navazujícími procesy/zápisy; max-new se používá pouze s generate-only. Vrací 0 při technicky dokončeném negativním i pozitivním vědeckém verdiktu.

**Návaznosti a ověření:** Celý zdroj staticky přečten, CLI nespouštěno. Žádná produkční integrace, registr modelu nebo API.
