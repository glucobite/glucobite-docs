# Model B: úplná reference veřejného a virtuálního timing experimentu

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-timing-track.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 58 úspěšných kontrol původního Arrow scanneru, cache, obou analýz a rendereru na umělých datech. Ověřeny také původní časné ochrany run. Plný run, fyziologie, procesový pool a CLI se nespouštěly. Zde se žádný model neučí.


## `backend/scripts/model_b_timing_public_simulator.py` — celý modul


<a id="symbol-d32ea0fde6d09ee9"></a>

### `_sha`

Identita `SYMBOL-d32ea0fde6d09ee9`.

```python
_sha(payload: bytes) -> str
```

Vrátí SHA-256 bajtů s malými hex písmeny a prefixem sha256:.

**Účinky, chyby a čas:** Čisté.

**Návaznosti a ověření:** Reportové a surface otisky, nikoli validace vědeckého významu.


<a id="symbol-c701d11920f19d03"></a>

### `_file_sha`

Identita `SYMBOL-c701d11920f19d03`.

```python
_file_sha(path: Path) -> str
```

Deleguje čtení souboru do sha256_file a přidá prefix.

**Účinky, chyby a čas:** Čte soubor, chyby propaguje.

**Návaznosti a ověření:** Parquet, split, spec a souborové artefakty.


<a id="symbol-8089ebbc32ee1e0c"></a>

### `_logical_array_hash`

Identita `SYMBOL-8089ebbc32ee1e0c`.

```python
_logical_array_hash(arrays: Mapping[str, np.ndarray]) -> str
```

V pořadí názvů hashne název, dtype, JSON tvar a contiguous bajty pole s oddělovači.

**Účinky, chyby a čas:** Čisté, nezávislé na pořadí mapy, citlivé na dtype/tvar/obsah. Neověřuje schema ani délkovou kompatibilitu polí.

**Návaznosti a ověření:** Logický otisk veřejného datasetu odlišný od bajtů komprimovaného NPZ. Ověřen roundtrip i změna dtype.


<a id="symbol-8d05d2db24135b80"></a>

### `_verify_frozen_spec`

Identita `SYMBOL-8d05d2db24135b80`.

```python
_verify_frozen_spec(path: Path) -> dict[str, object]
```

Vyžádá přesný hash, oba freeze příznaky True a katalog timingů shodný s konstantou; vrátí načtený JSON.

**Účinky, chyby a čas:** Čte soubor; nesoulad RuntimeError, vadný JSON/schema se propaguje. Zbytek spec nepřevádí automaticky na parametry helperů.

**Návaznosti a ověření:** První ochrana run i přípravných příkazů. Ověřen skutečný spec a zamítnutý umělý hash.


<a id="symbol-213a2d42189e93fa"></a>

### `_cache_key`

Identita `SYMBOL-213a2d42189e93fa`.

```python
_cache_key(source_sha: str, split_sha: str) -> str
```

Hashuje verzi timing helperu, frozen hash, zdrojový hash, split hash a Loop.

**Účinky, chyby a čas:** Čisté, vrací 64 hex znaků bez prefixu; explicitní seznam osob ani celý kód ve vstupu není.

**Návaznosti a ověření:** Veřejný finální/dílčí NPZ. Předpokládá, že osoby odpovídají danému splitu.


<a id="symbol-e0a1c7db1d87f989"></a>

### `_save_npz`

Identita `SYMBOL-e0a1c7db1d87f989`.

```python
_save_npz(path: Path, arrays: Mapping[str, np.ndarray], key: str) -> None
```

Uloží pole a cache_key do komprimovaného dočasného NPZ, flush/fsync a replace cíle.

**Účinky, chyby a čas:** Zapisuje adresář/soubor, chyby propaguje. Klíč ukládá U64; bez zpětného readback a retry společného JSON writeru.

**Návaznosti a ověření:** Dílčí i finální veřejná cache. Skutečný zápis/čtení ověřen uvnitř dokumentace.


<a id="symbol-6d80817682eb3900"></a>

### `_load_npz`

Identita `SYMBOL-6d80817682eb3900`.

```python
_load_npz(path: Path, key: str) -> dict[str, np.ndarray] | None
```

Při existenci otevře NPZ bez pickle, porovná klíč a vrátí kopie ostatních polí.

**Účinky, chyby a čas:** Čte soubor; absence nebo jiný klíč None. Poškozený archiv, chybějící klíč či neplatné pole mohou vyvolat chybu, ne cache miss.

**Návaznosti a ověření:** Obnovení veřejné cache; délky a význam polí samostatně nevaliduje.


<a id="symbol-2ae28280bfade4e3"></a>

### `_subject_results_to_arrays`

Identita `SYMBOL-2ae28280bfade4e3`.

```python
_subject_results_to_arrays(results) -> dict[str, np.ndarray]
```

Z epizod a souhrnů osob sestaví patnáct epizodových a sedm souhrnných NumPy polí.

**Účinky, chyby a čas:** Čisté, převod na float32/U64/U32/int16 může ztratit přesnost nebo zkrátit text. Časy a větší počty int64, L1/L2 uint8.

**Návaznosti a ověření:** Kompaktní předání Arrow výsledků a NPZ; následná analýza už pracuje s touto reprezentací.


<a id="symbol-c38462524b58bf87"></a>

### `_scan_loop_subject_batch`

Identita `SYMBOL-c38462524b58bf87`.

```python
_scan_loop_subject_batch(parquet_path: str, subject_ids: tuple[str, ...]) -> dict[str, np.ndarray]
```

Arrow filtrem vybere Loop a předaná ID, čte pět polí po 131072 řádcích bez vláken, seskupí souvislé osoby a vytvoří jejich timing epizody.

**Účinky, chyby a čas:** Čte Parquet, neukládá. Návrat již uzavřeného ID nebo nenalezená vyžádaná osoba RuntimeError. Sám nezná seznam sealed; záleží na předaných ID.

**Návaznosti a ověření:** Skutečně ověřen na umělém Parquetu, včetně filtru, chybějící osoby a nesouvislých ID.


<a id="symbol-1df6e6991b49ee3a"></a>

### `_scan_loop_subject_batch.flush`

Identita `SYMBOL-1df6e6991b49ee3a`.

```python
flush() -> None
```

Pro aktuální osobu spojí čas/CGM/carbs/bolus chunky, zavolá timing helper, označí ID dokončené a vyprázdní buffery.

**Účinky, chyby a čas:** Mění uzávěrové seznamy/set/mapu, nic nezapisuje. Prázdné current_id je no-op.

**Návaznosti a ověření:** Hranice osoby přes Arrow dávky. Ověřeno nepřímo skutečným scannerem.


<a id="symbol-31221edcde7c004e"></a>

### `_merge_public_batches`

Identita `SYMBOL-31221edcde7c004e`.

```python
_merge_public_batches(batches: Sequence[Mapping[str, np.ndarray]]) -> dict[str, np.ndarray]
```

Spojí stejnojmenná pole dávek, epizody řadí podle osoby/času jídla a souhrny podle osoby.

**Účinky, chyby a čas:** Čisté nové pole; prázdné batches IndexError, chybné délky/schema propagují chybu. Duplicitní epizody neodstraňuje.

**Návaznosti a ověření:** Finální veřejná cache a stabilní pořadí. Ověřeno řazení obou skupin polí.


<a id="symbol-4ad2fc64c33c9904"></a>

### `_load_or_build_public`

Identita `SYMBOL-4ad2fc64c33c9904`.

```python
_load_or_build_public(*, parquet: Path, subject_ids: Sequence[str], source_sha: str, split_sha: str, cache_dir: Path, rebuild: bool) -> dict[str, np.ndarray]
```

Zkusí finální NPZ, jinak po dvaceti osobách obnoví/vytvoří díly jedním workerem s max_tasks_per_child 1, sloučí a uloží celek.

**Účinky, chyby a čas:** Čte/zapisuje a při miss spouští pool. Finální cache hit neporovná explicitní subject_ids s obsahem. Prázdný seznam bez cache skončí při merge.

**Návaznosti a ověření:** Ověřena cache-hit větev včetně jiných explicitních ID. Procesový pool se nespouštěl; plný run později samostatně odmítá sealed outcome.


<a id="symbol-2dd35eb87be72b87"></a>

### `_prepare_public_batch`

Identita `SYMBOL-2dd35eb87be72b87`.

```python
_prepare_public_batch(args: argparse.Namespace) -> None
```

Ověří spec, vezme úsek dvaceti development ID od platného startu, hashne zdroje a přímo naskenuje/uloží jeden díl, pokud chybí.

**Účinky, chyby a čas:** Čtení spec/split/Parquet a zápis NPZ. Start mimo seznam ValueError; neověřuje znovu průnik development/sealed jako run.

**Návaznosti a ověření:** Samostatná postupná příprava veřejných dílů. Celé tělo skutečně provedeno na umělém splitu a Parquetu.


<a id="symbol-2c8e80c04f719359"></a>

### `_public_rows`

Identita `SYMBOL-2c8e80c04f719359`.

```python
_public_rows(arrays: Mapping[str, np.ndarray]) -> list[dict[str, object]]
```

Převede paralelní NumPy pole na seznam slovníků a z L1/L2 navíc udělá 0/100 procentní body.

**Účinky, chyby a čas:** Čisté, iteruje podle subjects; chybné délky či typy propagují chybu. Neověřuje znovu platnost epizody.

**Návaznosti a ověření:** Vstup souhrnů a párových rozdílů osob.


<a id="symbol-cce83f2ec46dfccc"></a>

### `_availability_inventory`

Identita `SYMBOL-cce83f2ec46dfccc`.

```python
_availability_inventory(parquet: Path) -> dict[str, dict[str, int]]
```

Pro čtyři studie spočte všechny řádky, kladné carbs/bolus a neprázdný platný meal_label.

**Účinky, chyby a čas:** Čte Parquet přes Arrow count_rows. Není omezeno development ID, nečte analytické CGM outcome. Samotná přítomnost labelu nedokládá validní čas skutečného jídla.

**Návaznosti a ověření:** Inventura dostupnosti před Loop analýzou; synteticky ověřeny dva lidé v celkovém počtu proti jednomu scannovanému.


<a id="symbol-5ccf224359b37d04"></a>

### `_analyse_public`

Identita `SYMBOL-5ccf224359b37d04`.

```python
_analyse_public(*, arrays: Mapping[str, np.ndarray], inventory: Mapping[str, Mapping[str, int]], development_subject_count: int) -> dict[str, object]
```

Pro Loop vytvoří souhrny, čtyři metriky tří kontrastů, bootstrapy, podpůrnou bránu 20 párových osob/200 epizod v obou pásmech, CI mimo nulu a sacharidová strata.

**Účinky, chyby a čas:** Čistý výpočet. Počty 200 jsou z celých pásem, ne pouze z párových osob. cross_study_available odvozuje z přítomnosti carbs/label v inventuře, žádný další study-specific outcome neanalyzuje.

**Návaznosti a ověření:** Celá analýza skutečně ověřena na 400 umělých epizodách. Populační asociace, causal claim False; přítomnost druhého labelu není změřená konzistence studií.


<a id="symbol-e5a68a5fb9aae2df"></a>

### `_iso`

Identita `SYMBOL-e5a68a5fb9aae2df`.

```python
_iso(value: datetime) -> str
```

Převede čas na UTC ISO Z.

**Účinky, chyby a čas:** Čisté, naive čas výslovně neodmítá.

**Návaznosti a ověření:** Serializace virtuálního scénáře a kotvy.


<a id="symbol-901fd99eda04e71e"></a>

### `_episode_id`

Identita `SYMBOL-901fd99eda04e71e`.

```python
_episode_id(patient_name: str, scenario_id: str) -> str
```

Spojí jméno pacienta s nahrazeným # a ID scénáře dvěma podtržítky.

**Účinky, chyby a čas:** Čisté, obecnou sanitizaci cest neprovádí.

**Návaznosti a ověření:** Párování stejných scénářů a stabilní pořadí; vstupem je pevný vlastní katalog.


<a id="symbol-489d60ad486afa1a"></a>

### `_read_patient_therapy`

Identita `SYMBOL-489d60ad486afa1a`.

```python
_read_patient_therapy(patient_name: str) -> tuple[float, float]
```

Z Quest přes BBController(target 110) vybere právě jeden řádek jména a vrátí CR/CF.

**Účinky, chyby a čas:** Import simulátoru a čtení jeho parametrů; nula/více řádků ValueError.

**Návaznosti a ověření:** Virtuální pravidlový komparátor, nikoli skutečný osobní profil. Staticky přečteno, neprovedeno.


<a id="symbol-3ff309d87c709fb0"></a>

### `_basal_rate`

Identita `SYMBOL-3ff309d87c709fb0`.

```python
_basal_rate(patient) -> float
```

Vrátí u2ss krát BW děleno 6000.

**Účinky, chyby a čas:** Čisté nad privátním rozhraním _params; bez validace konečnosti.

**Návaznosti a ověření:** Fyziologický bazál, který se nepočítá jako bolusový IOB příznak.


<a id="symbol-71d643cbcbc6b09e"></a>

### `_history_slope_mmol`

Identita `SYMBOL-71d643cbcbc6b09e`.

```python
_history_slope_mmol(env, at: datetime) -> float
```

Fitne přímku CGM/18 proti minutám za posledních 30 minut včetně hran, při méně dvou bodech 0.

**Účinky, chyby a čas:** Čisté, zip zkrátí nestejné historie, ne-konečné body výslovně neodmítá.

**Návaznosti a ověření:** Trend přípravného bolusu; anchor příznak později dodá společný CGM kontrakt.


<a id="symbol-061a26fa6b9b9c19"></a>

### `_raw_cgm`

Identita `SYMBOL-061a26fa6b9b9c19`.

```python
_raw_cgm(env, episode_id: str) -> tuple[RawCgmReading, ...]
```

Z celé historie prostředí vytvoří RawCgmReading s mmol/l, UTC časy, dostupností rovnou timestamp a vlastní senzorovou identitou.

**Účinky, chyby a čas:** Čisté objekty, bez vlastní filtrace budoucnosti; zip případně zkrátí.

**Návaznosti a ověření:** Převod virtuálního stavu do standardního B kontraktu pro anchor i výsledek.


<a id="symbol-8ba21a29356e5bc9"></a>

### `_subject`

Identita `SYMBOL-8ba21a29356e5bc9`.

```python
_subject(*, env, patient_name: str, episode_id: str, insulin: Sequence[InsulinEvent], coverage_start: datetime, coverage_end: datetime) -> PublicSubject
```

Sestaví veřejný subjekt simulace z CGM, setříděných inzulinů, předaného pokrytí a metadata o vyloučeném fyziologickém bazálu z IOB.

**Účinky, chyby a čas:** Čisté, deklarované pokrytí samostatně neověřuje.

**Návaznosti a ověření:** Příznaky/IOB v kotvě a vyhodnocení běžné větve; žádná DB.


<a id="symbol-c3552c0df58acc2c"></a>

### `_subject.lambda#1`

Identita `SYMBOL-c3552c0df58acc2c`.

```python
lambda event
```

Klíč timestamp/event_id inzulinu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí předaných událostí.


<a id="symbol-fb0316e9b095e6f0"></a>

### `_step`

Identita `SYMBOL-fb0316e9b095e6f0`.

```python
_step(env, *, basal_rate: float, bolus_units: float=0.0) -> bool
```

Předá bazál a bolus/sample_time do Action, vrátí bool done.

**Účinky, chyby a čas:** Mění simulátor; dělení nulovou kadencí či chyby prostředí propaguje.

**Návaznosti a ověření:** Převod podaných U na rychlost daného kroku. Při tvorbě dokumentace staticky přečteno; oddělený dávkový skript má obdobné ověření, nesčítá se podruhé.


<a id="symbol-d768168115d19ba4"></a>

### `_simulate_timing_task`

Identita `SYMBOL-d768168115d19ba4`.

```python
_simulate_timing_task(task: tuple[str, str]) -> dict[str, object]
```

Vytvoří prostředí a kotvu −30 min, spočte jednu dávku a ze stejného deep-copy stavu ji podá v −30/−15/0; každou větev sleduje do +240 a vrátí tři výsledky.

**Účinky, chyby a čas:** Spouští fyziologii/importy, nastavuje runtime env defaults. Chybná kotva/příznaky/IOB/abstinence/přípravný terminal RuntimeError; prázdná safety měření mohou min/max chybovat. Post-anchor terminal dostane TIR 0 a low/high penalizaci.

**Návaznosti a ověření:** Celé tělo přečteno, fyziologie neprovedena. Mění se pouze čas, množství zůstává z kotvy. Makra a klinická účinnost se zde neověřují.


<a id="symbol-6ddd9d481dfdfd3c"></a>

### `_simulator_tasks`

Identita `SYMBOL-6ddd9d481dfdfd3c`.

```python
_simulator_tasks() -> list[tuple[str, str]]
```

Kartézský součin 30 pacientů a čtyř scenario IDs.

**Účinky, chyby a čas:** Čisté, stabilní pořadí.

**Návaznosti a ověření:** 120 úloh a složka cache klíče; počet skutečně ověřen.


<a id="symbol-d18b6ac9f831c9ba"></a>

### `_source_parameter_hashes`

Identita `SYMBOL-d18b6ac9f831c9ba`.

```python
_source_parameter_hashes() -> dict[str, str]
```

Hashne čtyři CSV instalovaného simglucose: Quest, vpatient, sensor, pump.

**Účinky, chyby a čas:** Import a čtení parametrů, bez celé kódové provenience.

**Návaznosti a ověření:** Zde se hashe skutečně zapojují do simulator/task cache klíče. Staticky přečteno, pacientská data nečte.


<a id="symbol-272d4657293c9e0d"></a>

### `_simulator_key`

Identita `SYMBOL-272d4657293c9e0d`.

```python
_simulator_key(source_hashes: Mapping[str, str]) -> str
```

Z kanonického JSON verze, frozen hash, parametrických hashů a celého katalogu úloh odvodí hash.

**Účinky, chyby a čas:** Čisté, vrací bezprefixový SHA.

**Návaznosti a ověření:** Finální surface cache. Ověřena citlivost na změnu parametrů.


<a id="symbol-99b884fc5f1200de"></a>

### `_simulator_task_key`

Identita `SYMBOL-99b884fc5f1200de`.

```python
_simulator_task_key(task: tuple[str, str], source_hashes: Mapping[str, str]) -> str
```

Stejným postupem hashne konkrétní dvojici pacient/scénář a parametry/verzi/spec.

**Účinky, chyby a čas:** Čisté.

**Návaznosti a ověření:** Identita dílčí cache; nehashuje obsah budoucího episode payload.


<a id="symbol-b8576fb022367722"></a>

### `_simulator_task_path`

Identita `SYMBOL-b8576fb022367722`.

```python
_simulator_task_path(cache_dir: Path, index: int, task: tuple[str, str], source_hashes: Mapping[str, str]) -> Path
```

Vytvoří cestu tasks/task-index-krátkýhash.json.

**Účinky, chyby a čas:** Čisté, adresář nevytváří.

**Návaznosti a ověření:** Dílčí zpracování a obnova; index je formátován alespoň třemi číslicemi.


<a id="symbol-588a29de4eb80f08"></a>

### `_load_simulator_task`

Identita `SYMBOL-588a29de4eb80f08`.

```python
_load_simulator_task(path: Path, key: str) -> dict[str, object] | None
```

Načte JSON, při shodném cache_key vrátí episode.

**Účinky, chyby a čas:** Čte soubor, absence/jiný klíč None; vadný JSON nebo chybějící episode propaguje chybu. Obsahové ID a schema neověřuje.

**Návaznosti a ověření:** Ověřeno přijetí úmyslně jiného episode_id při správném klíči.


<a id="symbol-cbe861741492ef68"></a>

### `_prepare_simulator_tasks`

Identita `SYMBOL-cbe861741492ef68`.

```python
_prepare_simulator_tasks(*, cache_dir: Path, indexed_tasks: Sequence[tuple[int, tuple[str, str]]], workers: int, rebuild: bool, source_hashes: Mapping[str, str]) -> list[dict[str, object]]
```

Pro indexované úlohy obnoví cache, chybějící vygeneruje v poolu a atomicky uloží klíč/episode; vrátí vstupní pořadí.

**Účinky, chyby a čas:** Čtení/zápisy a procesový pool při miss, max_workers nejméně 1. Chyby generování propaguje, starší výsledky mohou zůstat.

**Návaznosti a ověření:** Ověřena cache-only větev bez poolu; různé indexy jsou lokální organizační klíč, ne další vědecké rozdělení dat.


<a id="symbol-8554bb2b3a950f97"></a>

### `_load_or_generate_simulator`

Identita `SYMBOL-8554bb2b3a950f97`.

```python
_load_or_generate_simulator(*, cache_dir: Path, workers: int, rebuild: bool, source_hashes: Mapping[str, str]) -> tuple[list[dict[str, object]], str]
```

Při shodě finálního klíče vrátí episodes a hash bajtů, jinak připraví úlohy, setřídí episode_id a zapíše kanonický surface.

**Účinky, chyby a čas:** Čte/zapisuje JSON. Finální cache hit neověří počet úloh ani všechny episode identities. Hash je nad celým souborem včetně formátování.

**Návaznosti a ověření:** Ověřena cache hit i s jedinou umělou epizodou místo katalogu 120; plné generování neprovedeno.


<a id="symbol-bd13bd0dd6b72714"></a>

### `_load_or_generate_simulator.lambda#1`

Identita `SYMBOL-bd13bd0dd6b72714`.

```python
lambda item
```

Klíč episode_id pro seřazení nově sestaveného povrchu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Kanonické pořadí před serializací; při cache hitu se znovu neřadí.


<a id="symbol-aa02d67acd5ff28a"></a>

### `_prepare_simulator_batch`

Identita `SYMBOL-aa02d67acd5ff28a`.

```python
_prepare_simulator_batch(args: argparse.Namespace) -> None
```

Ověří frozen spec a rozsah start/count, načte parametrické hashe, vybere základní či reprodukční cache a připraví daný řez úloh.

**Účinky, chyby a čas:** Čtení a navazující pool/zápisy. Záporný/mimo start nebo count<=0 ValueError; přesah konce řezu se zkrátí.

**Návaznosti a ověření:** Postupná fyziologická příprava. Celé tělo přečteno, nespouštěno.


<a id="symbol-4f1c33bd66eeae58"></a>

### `_analyse_simulator`

Identita `SYMBOL-4f1c33bd66eeae58`.

```python
_analyse_simulator(episodes: Sequence[Mapping[str, object]]) -> dict[str, object]
```

Z větví sestaví timing souhrny, čtyři párové metriky pro −15 a −30 proti 0, scénářové průměry a počty.

**Účinky, chyby a čas:** Čisté bootstrapy; neúplné páry mohou chybovat. scenario_count je len episodes, nikoli počet různých scenario_id. Prázdné skupiny mohou mít NaN.

**Návaznosti a ověření:** Celá analýza ověřena na šesti vymyšlených větvích dvou osob. clinical_evidence False, samostatná makra nedostupná.


<a id="symbol-6b4aafb1555fb530"></a>

### `_direction`

Identita `SYMBOL-6b4aafb1555fb530`.

```python
_direction(value: float | None) -> int
```

Pro None nebo nulu vrátí 0, kladné 1, jinak −1.

**Účinky, chyby a čas:** Čisté; NaN není explicitně odmítnuto a skončí −1.

**Návaznosti a ověření:** Bodové porovnání znamének ve verdiktu, nikoli test významnosti.


<a id="symbol-3886de8b1596a291"></a>

### `_overall_verdict`

Identita `SYMBOL-3886de8b1596a291`.

```python
_overall_verdict(public: Mapping[str, object], simulator: Mapping[str, object]) -> dict[str, object]
```

Mapuje veřejné early/near kontrasty na simulátor −30/−15, vyžaduje stejné nenulové znaménko i podporu/CI téhož veřejného kontrastu; rozhodne supported-but-not-confirmed pouze při cross-study False.

**Účinky, chyby a čas:** Čisté, důvěřuje dodaným metrikám a příznakům. cross-study True v této implementaci vede k inconclusive, ne populačně potvrzenému stavu.

**Návaznosti a ověření:** Aktuální RS02 matched-contrast-support-v2; simulátorový CI významný být nemusí. Doporučená feature, serving i klinika vždy False.


<a id="symbol-bc73c715dbb92b82"></a>

### `_markdown`

Identita `SYMBOL-bc73c715dbb92b82`.

```python
_markdown(report: Mapping[str, object]) -> bytes
```

Vykreslí tabulky veřejných studií/pásem/strat, virtuální srovnání a interpretaci do UTF-8 Markdown.

**Účinky, chyby a čas:** Čisté. Pevné věty o Loop-only, Simpsonově obratu a nezávislém dvojím vzniku surface se podle vstupu nemění; pevné RUN_DATE.

**Návaznosti a ověření:** Původní renderer skutečně ověřen a tvrzení o opačném směru se objevilo i nad umělou kladnou asociací. Čistopis je nepřebírá jako nový výsledek.


<a id="symbol-0f48748890e5f5b4"></a>

### `run`

Identita `SYMBOL-0f48748890e5f5b4`.

```python
run(args: argparse.Namespace) -> dict[str, object]
```

Ověří spec a oddělení ID, načte veřejný zdroj/cache, odmítne sealed outcome, dvakrát analyzuje public, porovná dvě simulator cache a dvakrát jejich analýzu; zapíše JSON/MD/manifest.

**Účinky, chyby a čas:** Čtení, případné procesy/fyziologie a tři atomické zápisy, sada netransakční. Stejná cache cesta či použití staré cache se nevylučuje. Neshoda determinismu RuntimeError. Žádný model netrénuje.

**Návaznosti a ověření:** Ověřeny původní časné guardy překryvu/sealed cache; celý run neproveden. Reportová reprodukce není automaticky důkaz dvou nových nezávislých fyziologických běhů.


<a id="symbol-cb470eda437fe1f3"></a>

### `parse_args`

Identita `SYMBOL-cb470eda437fe1f3`.

```python
parse_args() -> argparse.Namespace
```

Definuje cesty, rebuild flagy, oba přípravné režimy, jejich start/count, reprodukční volbu a workers; parsuje CLI.

**Účinky, chyby a čas:** Čte argumenty procesu, samo nespouští výzkum. workers zde nevaliduje kladně; vnitřní simulator pool ho omezí na nejméně 1.

**Návaznosti a ověření:** Výchozí cesty míří do projektových výzkumných dat/docs. Dokumentace je nepoužila pro zápisy.


<a id="symbol-6e176027e13ebfaa"></a>

### `main`

Identita `SYMBOL-6e176027e13ebfaa`.

```python
main() -> int
```

Převezme argumenty, nejprve obslouží veřejný přípravný režim, potom simulátorový, jinak run; vrací 0.

**Účinky, chyby a čas:** Navazující čtení/zápisy a výpočty; při obou start flags vyhraje veřejný. Výjimky propaguje.

**Návaznosti a ověření:** Nulový exit znamená technické dokončení i při inconclusive verdiktu; žádná produkční aktivace. CLI staticky přečteno.
