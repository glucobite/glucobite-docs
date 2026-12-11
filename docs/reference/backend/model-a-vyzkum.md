# Model A: reference vzorků, baseline a populačních bran

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/model-a-vyzkum.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření výzkumných modulů má syntetické kontroly původních těl, včetně malých nově vytvořených CSV/ZIP. Náhradní regresor ověřuje datový tok, nikoli přesnost LightGBM. Skutečné datasety, váhy, DB, plný trénink a klinická validace v dokumentačním běhu použity nebyly.


## `backend/services/cgm_backtest.py` — celý modul


<a id="symbol-90076801e21b1b41"></a>

### `_iso`

Identita `SYMBOL-90076801e21b1b41`.

```python
_iso(value: datetime) -> str
```

Převede datetime na UTC ISO s koncovkou Z.

**Účinky, chyby a čas:** Čisté; naive čas výslovně neodmítá, očekává validovaný kontrakt.

**Návaznosti a ověření:** Časové hranice manifestu a identita vzorku.


<a id="symbol-403fcf1f5a84328a"></a>

### `_digest_lines`

Identita `SYMBOL-403fcf1f5a84328a`.

```python
_digest_lines(values: Iterable[str]) -> str
```

Seřadí textové hodnoty, hash průběžně krmí UTF-8 a LF, vrátí sha256:hex.

**Účinky, chyby a čas:** Čisté; zachovává případnou násobnost, není hash všech CGM hodnot.

**Návaznosti a ověření:** Otisky množin identit ve splitu.


<a id="symbol-41b0551c31c7f08d"></a>

### `_percent`

Identita `SYMBOL-41b0551c31c7f08d`.

```python
_percent(numerator: int | float, denominator: int | float) -> float
```

Vrátí 100×numerator/denominator zaokrouhlené na 4místa, při nulovém jmenovateli 0.

**Účinky, chyby a čas:** Čisté, nevaliduje záporné počty.

**Návaznosti a ověření:** Dostupnost predikcí, nikoli intervalové coverage.


<a id="symbol-2f2e8af4293be679"></a>

### `CgmSample`

Identita `SYMBOL-2f2e8af4293be679`.

```python
CgmSample()
```

Frozen vzorek s ID, rozhodnutím/cílem, kotvou, skutečným labelem, historií a sklonem mmol/l/min.

**Účinky, chyby a čas:** Bez I/O a vlastní validace; drží i budoucí label pro offline hodnocení.

**Návaznosti a ověření:** build_samples vytváří, baselines čtou pouze dovolené vstupy.


<a id="symbol-1c6e9cac22475442"></a>

### `CgmSample.session_id`

Identita `SYMBOL-1c6e9cac22475442`.

```python
session_id(self) -> str
```

Vrátí session_id kotvy.

**Účinky, chyby a čas:** Čistá property.

**Návaznosti a ověření:** Dělení, skupiny a bootstrap.


<a id="symbol-48d19e4238bb8a7c"></a>

### `CgmSample.source`

Identita `SYMBOL-48d19e4238bb8a7c`.

```python
source(self) -> str
```

Vrátí přesný zdroj kotvy.

**Účinky, chyby a čas:** Čistá property.

**Návaznosti a ověření:** Statistiky session a zdroje.


<a id="symbol-b92cf5dee0c4f63e"></a>

### `CgmSample.source_family`

Identita `SYMBOL-b92cf5dee0c4f63e`.

```python
source_family(self) -> str
```

Vrátí normalizovanou rodinu zdroje kotvy.

**Účinky, chyby a čas:** Čistá property.

**Návaznosti a ověření:** Zastoupení zdrojů a řezy metrik.


<a id="symbol-7a2800b954af3ce0"></a>

### `CgmSample.observed`

Identita `SYMBOL-7a2800b954af3ce0`.

```python
observed(self) -> float
```

Vrátí label.value v mmol/l.

**Účinky, chyby a čas:** Čistá property; jde o budoucí pozorování, nikoli vstup povolený při rozhodnutí.

**Návaznosti a ověření:** Trénovací cíl a chyba predikce.


<a id="symbol-a10ba2e53a6f05f4"></a>

### `CgmSample.feature_start`

Identita `SYMBOL-a10ba2e53a6f05f4`.

```python
feature_start(self) -> datetime
```

Vrátí timestamp prvního bodu historie.

**Účinky, chyby a čas:** Čisté; prázdná historie vyvolá IndexError, řazení zajišťuje builder.

**Návaznosti a ověření:** Časová hranice splitu a embarga.


<a id="symbol-4e730b3c4ca668a8"></a>

### `CgmSample.raw_refs`

Identita `SYMBOL-4e730b3c4ca668a8`.

```python
raw_refs(self) -> frozenset[str]
```

Vrátí frozenset textových dvojic session/reading_id pro historii i label.

**Účinky, chyby a čas:** Čisté; nesleduje všechny mezilehlé body cesty labelu, které nebyly historií ani labelem.

**Návaznosti a ověření:** Kontrola opakovaného použití reprezentovaných CGM bodů.


<a id="symbol-9da5d720207af849"></a>

### `Prediction`

Identita `SYMBOL-9da5d720207af849`.

```python
Prediction()
```

Frozen výsledek baseline, fold, CgmSample a predicted v mmol/l.

**Účinky, chyby a čas:** Bez I/O a kontroly konečnosti; evaluator ji provede před vytvořením.

**Návaznosti a ověření:** Párové metriky a bootstrap.


<a id="symbol-5f8da80cf9af0155"></a>

### `_sample_id`

Identita `SYMBOL-5f8da80cf9af0155`.

```python
_sample_id(decision_at: datetime, anchor: ContractReading, label: ContractReading, history: Sequence[ContractReading]) -> str
```

Z verze, času rozhodnutí, session, IDs kotvy/labelu/historie vytvoří prvních 24hex SHA.

**Účinky, chyby a čas:** Čisté, čísla hodnot nejsou součástí payloadu.

**Návaznosti a ověření:** build_samples doplní kontrolu unikátnosti; dataset potřebuje vlastní obsahový otisk.


<a id="symbol-478a4583a03072fa"></a>

### `_history_is_continuous`

Identita `SYMBOL-478a4583a03072fa`.

```python
_history_is_continuous(history: Sequence[ContractReading], *, max_gap: timedelta=timedelta(minutes=10)) -> bool
```

Vrátí False pro prázdnou historii, jinak zda každá sousední mezera<=max_gap default 10min.

**Účinky, chyby a čas:** Čisté; neřadí a nekontroluje záporné mezery. Očekává chronologii.

**Návaznosti a ověření:** linear_slope; pro příznaky nejde o Libre label limit 16min.


<a id="symbol-05beea693ff990fe"></a>

### `linear_slope`

Identita `SYMBOL-05beea693ff990fe`.

```python
linear_slope(history: Sequence[ContractReading], *, minimum_points: int=3, minimum_span: timedelta=timedelta(minutes=10)) -> float | None
```

Vyžaduje minimum 3, kontinuitu a rozpětí>=10min. Centruje minutové časy i hodnoty, vrací kovarianční součet/časový čtvercový součet, při nekladném jmenovateli None.

**Účinky, chyby a čas:** Čisté NumPy; jednotka mmol/l/min, chybné typy se propouštějí.

**Návaznosti a ověření:** Sdílený sklon Modelu A, shadow rapid a další backtest; celý cgm_backtest tímto výběrem není zdokumentován.


<a id="symbol-44bec7795c22c01a"></a>

### `build_samples`

Identita `SYMBOL-44bec7795c22c01a`.

```python
build_samples(raw_readings: Iterable[RawCgmReading], *, config: ContractConfig | None=None) -> tuple[CgmDataContract, tuple[CgmSample, ...], dict]
```

Přes společný kontrakt vytvoří rozhodnutí/labely, kauzální historii stejné session za 30min a sklon; neplatnou kotvu či label vynechá. Vrátí kontrakt, tuple vzorků a důvody labelů.

**Účinky, chyby a čas:** Bez DB/FS, source selection může logovat. Jiný horizont než 30min ValueError; chybějící kotva v historii nebo kolize ID AssertionError.

**Návaznosti a ověření:** Osobní M1 i public builder; lagově neúplný vzorek ještě může být platný pro persistenci.


<a id="symbol-b0a54d821fc56583"></a>

### `build_samples.lambda#1`

Identita `SYMBOL-b0a54d821fc56583`.

```python
lambda item
```

Klíč timestamp a str(reading_id) pro pořadí bodů jedné session.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Umožní časovou bisekci historie.


<a id="symbol-4aa66e6453042832"></a>

### `build_samples.lambda#2`

Identita `SYMBOL-4aa66e6453042832`.

```python
lambda item
```

Klíč decision_at a sample_id pro konečné pořadí vzorků.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministický split a výstup.


<a id="symbol-144d61f9313218a7"></a>

### `lag_vector`

Identita `SYMBOL-144d61f9313218a7`.

```python
lag_vector(sample: CgmSample) -> tuple[float, ...] | None
```

Vrátí sedm hodnot 0..30min po 5; nultá kotva, ostatní nejbližší body v toleranci±2:30. Při absenci kteréhokoli None.

**Účinky, chyby a čas:** Čisté, nepřidává interpolaci ani neprovádí novou filtraci dostupnosti.

**Návaznosti a ověření:** Ridge AR a diagnostika; staví na kauzální historii builderu.


<a id="symbol-a237aa4470a54897"></a>

### `lag_vector.lambda#1`

Identita `SYMBOL-a237aa4470a54897`.

```python
lambda item
```

Klíč vzdálenost od lagu, záporný timestamp a textové ID.

**Účinky, chyby a čas:** Čisté; při shodě vybírá pozdější měření.

**Návaznosti a ověření:** Deterministická volba nenulových lagů.


<a id="symbol-01169064e526a645"></a>

### `_session_stats`

Identita `SYMBOL-01169064e526a645`.

```python
_session_stats(samples: Sequence[CgmSample]) -> dict[str, dict]
```

Seskupí vzorky podle session a vrátí počty, zdroj, nejstarší feature_start, rozpětí rozhodnutí a nejpozdější label timestamp.

**Účinky, chyby a čas:** Čisté, očekává neprázdné historie.

**Návaznosti a ověření:** Uzavření holdoutu a odříznutí celých trénovacích session.


<a id="symbol-c797b9ae3047e5e7"></a>

### `_session_stats.lambda#1`

Identita `SYMBOL-c797b9ae3047e5e7`.

```python
lambda item
```

Klíč decision_at pro chronologii skupiny.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Zdroj/první/poslední rozhodnutí ve statistikách.


<a id="symbol-9b1c2a85099e6baf"></a>

### `_contiguous_partitions`

Identita `SYMBOL-9b1c2a85099e6baf`.

```python
_contiguous_partitions(session_ids: Sequence[str], stats: Mapping[str, dict], requested: int) -> list[list[str]]
```

Rozdělí již uspořádané session do nejvýše requested neprázdných souvislých bloků přibližně vyvážených počtem vzorků.

**Účinky, chyby a čas:** Čisté, pracuje s kopií seznamu; prázdný vstup vrací[], nevaliduje kladné requested.

**Návaznosti a ověření:** Čtyři rolling validační bloky; celé session zůstanou spolu.


<a id="symbol-9482d755b0cf392d"></a>

### `_raw_ref_union`

Identita `SYMBOL-9482d755b0cf392d`.

```python
_raw_ref_union(samples: Sequence[CgmSample]) -> set[str]
```

Sjednotí raw_refs všech vzorků do set.

**Účinky, chyby a čas:** Čisté.

**Návaznosti a ověření:** Test neprůniku tréninku a validace.


<a id="symbol-b266d728afadb68c"></a>

### `build_split_manifest`

Identita `SYMBOL-b266d728afadb68c`.

```python
build_split_manifest(samples: Sequence[CgmSample], *, dataset_fingerprint: str) -> dict
```

Uzavře koncových 20%časového rozpětí do celých překrývajících session, purguje60min embargo a vytváří postupné validační bloky s30d tréninkem. Vrací manifest s otiskem bez label hodnot.

**Účinky, chyby a čas:** Bez I/O. Prázdný/no-development/méně2foldů ValueError, průnik AssertionError. Holdout data již mohou být v paměti; funkce pouze rozděluje role.

**Návaznosti a ověření:** Osobní M1 a per-subject public cesta; detail kroků a invariantů v matematické kartě.


<a id="symbol-04e3df224b283e5b"></a>

### `build_split_manifest.lambda#1`

Identita `SYMBOL-04e3df224b283e5b`.

```python
lambda item
```

Klíč decision_at/sample_id pro vstupní pořadí.

**Účinky, chyby a čas:** Čistý callback, nemění předaný seznam.

**Návaznosti a ověření:** Časové percento a determinismus splitu.


<a id="symbol-444ab9372936a5a7"></a>

### `build_split_manifest.lambda#2`

Identita `SYMBOL-444ab9372936a5a7`.

```python
lambda item
```

Klíč začátek rozhodnutí session a session ID pro vývojové statistiky.

**Účinky, chyby a čas:** Čisté.

**Návaznosti a ověření:** Chronologie kandidátů validačních bloků.


<a id="symbol-cf8ee90fa920862a"></a>

### `persistence_prediction`

Identita `SYMBOL-cf8ee90fa920862a`.

```python
persistence_prediction(sample: CgmSample) -> float
```

Vrátí aktuální anchor.value jako odhad cíle.

**Účinky, chyby a čas:** Čisté; bez clampu a bez fitu.

**Návaznosti a ověření:** Párový komparátor dostupný pro všechny platné vzorky.


<a id="symbol-1b5f034bb1e6bd88"></a>

### `trend_prediction`

Identita `SYMBOL-1b5f034bb1e6bd88`.

```python
trend_prediction(sample: CgmSample) -> float | None
```

Při známém sklonu vrátí anchor.value+slope×minuty od kotvy k cíli, jinak None.

**Účinky, chyby a čas:** Čisté; bere skutečný čas kotvy, ne automaticky 30min od decision.

**Návaznosti a ověření:** Lineární baseline, může být mimo fyziologický rozsah.


<a id="symbol-794e9a9011576987"></a>

### `RidgeModel`

Identita `SYMBOL-794e9a9011576987`.

```python
RidgeModel()
```

Frozen držitel trénovacích průměrů/SD, koeficientů, průměru cíle a alpha.

**Účinky, chyby a čas:** NumPy pole nejsou hluboce immutable; bez I/O.

**Návaznosti a ověření:** fit_ridge a predict.


<a id="symbol-f5ba1a59fe8f375d"></a>

### `RidgeModel.predict`

Identita `SYMBOL-f5ba1a59fe8f375d`.

```python
predict(self, vector: Sequence[float]) -> float
```

Standardizuje vstupní vektor uloženými parametry a vrátí mean_y+dot(standardized,coefficients).

**Účinky, chyby a čas:** Čisté, nevaliduje rozměr či konečnost; chyby NumPy propouští.

**Návaznosti a ověření:** Evaluator jej volá pouze při dostupném lagu a modelu.


<a id="symbol-39ada93cb44678a3"></a>

### `fit_ridge`

Identita `SYMBOL-39ada93cb44678a3`.

```python
fit_ridge(samples: Sequence[CgmSample], *, alpha: float=1.0) -> RidgeModel | None
```

Vybere úplné 7lagové řádky, potřebuje>=30; standardizuje, centruje cíle a řeší L2 systém, při LinAlgError least squares. Vrátí model nebo None.

**Účinky, chyby a čas:** Výpočet v paměti, žádná DB/FS; jiné chyby propouští. SD<1e−9 nahradí 1.

**Návaznosti a ověření:** Fit jen na train IDs konkrétního foldu; konstantní vstup numericky ověřen.


<a id="symbol-4de3d55511f398ef"></a>

### `kalman_prediction`

Identita `SYMBOL-4de3d55511f398ef`.

```python
kalman_prediction(sample: CgmSample, *, process_variance: float=0.001, measurement_variance: float=0.09) -> float | None
```

Přes alespoň 3 spojité body vede dvoustavový filtr hodnoty/rychlosti s pevnými kovariancemi a predikuje k target_at.

**Účinky, chyby a čas:** Čisté; nekladný dt nebo nedostatek vrací None. Neprovádí fit parametrů ani clamp.

**Návaznosti a ověření:** Rovnice/matice a parametry v kartě, konstantní řada a hrany otestovány.


<a id="symbol-ea6439cdb1c3252c"></a>

### `server_m278_prediction`

Identita `SYMBOL-ea6439cdb1c3252c`.

```python
server_m278_prediction(sample: CgmSample, *, point_in_time_iob: float | None) -> float | None
```

Na posledních 5bodech vyžádá pokles přes okno,2jednotlivé poklesy a IOB>=1; vrátí zaokrouhlený odhad za 30min pouze pod 3,9.

**Účinky, chyby a čas:** Čisté, chybějící IOB se bere jako 0. Bez dobové ISF nepřičítá inzulinový trendový člen.

**Návaznosti a ověření:** Zmrazená podmíněná alert baseline, není celá dnešní serverová alarmová logika.


<a id="symbol-23d1acea6fdbdc3f"></a>

### `server_m278_prediction.lambda#1`

Identita `SYMBOL-23d1acea6fdbdc3f`.

```python
lambda item
```

Timestamp klíč pro sestupný sort historie.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Výběr posledních nejvýše 5 bodů.


<a id="symbol-df8c242adf6771f1"></a>

### `mobile_m278_prediction`

Identita `SYMBOL-df8c242adf6771f1`.

```python
mobile_m278_prediction(sample: CgmSample, *, point_in_time_iob: float | None) -> float | None
```

Z posledních 2bodů bere celočíselné minuty 1..29, vyžaduje>=3body a2poklesy ze 4přechodů; vrací nezaokrouhlenou predikci<3,9 při neznámém nebo>=1IOB.

**Účinky, chyby a čas:** Čisté, jinak None. Neznámé IOB se chová odlišně od serverové baseline.

**Návaznosti a ověření:** Zmrazená mobilní alert větev; syntetická odlišnost potvrzena.


<a id="symbol-235a17e598418725"></a>

### `mobile_m278_prediction.lambda#1`

Identita `SYMBOL-235a17e598418725`.

```python
lambda item
```

Timestamp klíč pro sestupný sort.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Poslední dva body a nejvýše čtyři přechody.


<a id="symbol-f4a4e1c08a677791"></a>

### `evaluate_folds`

Identita `SYMBOL-f4a4e1c08a677791`.

```python
evaluate_folds(samples: Sequence[CgmSample], manifest: Mapping, *, point_in_time_iob: Mapping[str, float] | None=None) -> tuple[dict[str, tuple[Prediction, ...]], dict]
```

Odmítne holdout v train/validation IDs; fituje ridge na train, počítá 6baseline pro validation a uloží jen konečné predikce s diagnostikou foldů.

**Účinky, chyby a čas:** Čistý offline výpočet, AssertionError při porušení holdoutu, KeyError při neznámém ID. Nespravuje DB ani deployment.

**Návaznosti a ověření:** Osobní a populační M1; skutečné datasetové hodnocení při dokumentování neprovedeno.


<a id="symbol-56be24125833f745"></a>

### `_quantile`

Identita `SYMBOL-56be24125833f745`.

```python
_quantile(values: Sequence[float], probability: float) -> float | None
```

Seřadí čísla a interpoluje pozici(n−1)×probability; prázdné None.

**Účinky, chyby a čas:** Čisté, žádná vlastní rozsahová validace probability.

**Návaznosti a ověření:** Percentily bootstrapu, odlišné od kalibračního higher helperu.


<a id="symbol-108626b3ec0e15de"></a>

### `_clarke_zone`

Identita `SYMBOL-108626b3ec0e15de`.

```python
_clarke_zone(observed_mmol: float, predicted_mmol: float) -> str
```

Převede mmol/l×18 a v pořadí A/E/C/D/B klasifikuje geometrické podmínky uvedené pod referencí.

**Účinky, chyby a čas:** Čisté, žádná fyziologická validace; hranice jsou implementační geometrie, nikoli klinické schválení predikce.

**Návaznosti a ověření:** _metric_summary; synteticky zkoušen zástupce každé zóny.


<a id="symbol-dbca70c29ddb25ea"></a>

### `_block_key`

Identita `SYMBOL-dbca70c29ddb25ea`.

```python
_block_key(sample: CgmSample, timezone_info: ZoneInfo) -> str
```

Vrátí session_id a lokální datum decision_at v předaném ZoneInfo.

**Účinky, chyby a čas:** Čisté.

**Návaznosti a ověření:** Osobní bootstrap a M2 podpora; ne UTC implicitně.


<a id="symbol-d4424c45c4e38a83"></a>

### `_bootstrap_metrics`

Identita `SYMBOL-d4424c45c4e38a83`.

```python
_bootstrap_metrics(predictions: Sequence[Prediction], persistence_by_id: Mapping[str, Prediction], *, timezone_info: ZoneInfo, replicates: int, seed_key: str) -> dict
```

Seskupí predikce do session-day bloků, losuje bloky s vracením a vrací 95%CI MAE a párového zlepšení. Seed je SHA předaného klíče.

**Účinky, chyby a čas:** Čisté lokální RNG; chybějící párová persistence KeyError. Prázdno nebo 0 replikací nemá CI; jeden blok může mít degenerovaný CI.

**Návaznosti a ověření:** _metric_summary; neprokazuje nezávislost řádků ani dostatečnou klinickou podporu.


<a id="symbol-99c5b6effd3f4ac2"></a>

### `_metric_summary`

Identita `SYMBOL-99c5b6effd3f4ac2`.

```python
_metric_summary(predictions: Sequence[Prediction], persistence_by_id: Mapping[str, Prediction], *, timezone_info: ZoneInfo, bootstrap_replicates: int, seed_key: str) -> dict
```

Z chyb predikce−pozorování spočte MAE/RMSE/bias, persistenci na stejnýchIDs, zlepšení, zóny Clarke a bootstrap.

**Účinky, chyby a čas:** Čisté; prázdný výběr vrací None metriky. Zaokrouhluje až výstup.

**Návaznosti a ověření:** Jednotky mmol/l a procenta; formule v matematické kartě.


<a id="symbol-9b48380c12b798a8"></a>

### `_speed_band`

Identita `SYMBOL-9b48380c12b798a8`.

```python
_speed_band(sample: CgmSample) -> str
```

None sklon→unknown; <=−0,1rapid_fall, >=0,1rapid_rise, jinak stable_or_moderate.

**Účinky, chyby a čas:** Čisté; obě hranice inkluzivní.

**Návaznosti a ověření:** Rozpad metrik a společný rapid řez.


<a id="symbol-715038051984cd33"></a>

### `_glucose_zone`

Identita `SYMBOL-715038051984cd33`.

```python
_glucose_zone(sample: CgmSample) -> str
```

Budoucí observed<3,9low, >10high, jinak včetně obou mezí in_range.

**Účinky, chyby a čas:** Čisté, neříká nic o aktuální hodnotě při rozhodnutí.

**Návaznosti a ověření:** Řez metrik a zmrazení nízké brány.


<a id="symbol-a24baf1d9c32d123"></a>

### `_time_block`

Identita `SYMBOL-a24baf1d9c32d123`.

```python
_time_block(sample: CgmSample, timezone_info: ZoneInfo) -> str
```

Lokální hodinu zařadí do 00–06,06–12,12–18,18–24 s dolní mezí včetně.

**Účinky, chyby a čas:** Čisté, používá předané pásmo.

**Návaznosti a ověření:** Časové řezy výzkumné chyby.


<a id="symbol-354fd15a3f87d337"></a>

### `summarize_predictions`

Identita `SYMBOL-354fd15a3f87d337`.

```python
summarize_predictions(predictions: Mapping[str, Sequence[Prediction]], manifest: Mapping, *, timezone_name: str, bootstrap_replicates: int=2000, baseline_names: Sequence[str] | None=None) -> dict
```

Ověří přesné pokrytí všech validation IDs persistencí a její přítomnost mezi názvy; pro každou baseline vytvoří dostupnost, celkové a dílčí metriky.

**Účinky, chyby a čas:** Bez I/O, AssertionError/ValueError při chybě komparátoru, neplatné pásmo ZoneInfo chyba.

**Návaznosti a ověření:** decide_m1, freeze_m2_gates i public agregace; podmíněné alerty nejsou globální vítězové.


<a id="symbol-b2dfeb96a002cf0f"></a>

### `summarize_predictions.summarize`

Identita `SYMBOL-b2dfeb96a002cf0f`.

```python
summarize(group: Sequence[Prediction], suffix: str) -> dict
```

Lokální obálka _metric_summary s párovou persistencí, pásmem a SHA seedem manifest/baseline/řez/replikace.

**Účinky, chyby a čas:** Čistý vnořený helper.

**Návaznosti a ověření:** Stejné chování pro všechny řezy a foldy.


<a id="symbol-637f367a845de898"></a>

### `_fold_stability`

Identita `SYMBOL-637f367a845de898`.

```python
_fold_stability(baseline_report: Mapping) -> dict
```

Vybere neprázdná procentní zlepšení foldů, vrátí jejich počet, počet>0 a seznam.

**Účinky, chyby a čas:** Čisté, nula není vítězství.

**Návaznosti a ověření:** M1 stabilita napříč časovými bloky.


<a id="symbol-ee550eb97808d2f9"></a>

### `decide_m1`

Identita `SYMBOL-ee550eb97808d2f9`.

```python
decide_m1(metrics: Mapping[str, Mapping]) -> dict
```

Z trend/ridge/Kalman s>=80%dostupností a metrikami vybere nejmenší MAE; GO vyžaduje dolníCI>0 a vítězství v>=max(2,ceil 75%foldů). Jinak STOP.

**Účinky, chyby a čas:** Čisté rozhodnutí výzkumné brány; nepovoluje serving. Chybějící očekávané klíče chybu propustí.

**Návaznosti a ověření:** freeze_m2_gates; není automatická osobní léčebná instrukce.


<a id="symbol-86c5ca4f4078c0ca"></a>

### `freeze_m2_gates`

Identita `SYMBOL-86c5ca4f4078c0ca`.

```python
freeze_m2_gates(metrics: Mapping[str, Mapping], decision: Mapping) -> dict
```

Zmrazí rapid delta+10% a nízkou mez z CI zvolené baseline: >=20bloků ořez půlšířky0,30..0,60;10–19bloků0,60; jinak blokace.

**Účinky, chyby a čas:** Čisté. Text důvodu u blokace zmiňuje 20, reálná větev10–19je povolena; klinická review flagTrue.

**Návaznosti a ověření:** Před dalším M2 výzkumem, nerozšiřovat pravidlo podle výsledků holdoutu.


<a id="symbol-f0e2171a3414692e"></a>

### `assess_m2_readiness`

Identita `SYMBOL-f0e2171a3414692e`.

```python
assess_m2_readiness(all_samples: Sequence[CgmSample], validation_samples: Sequence[CgmSample], *, timezone_name: str, baseline_decision: Mapping, frozen_gates: Mapping) -> dict
```

Kontroluje stabilní M1,>=20rapidbloků, zmrazenou nízkou bránu a>=30validačních vzorků každé rodiny s>=30vcelém souboru. Vrátí checks/reasons a GO nebo NO_GO.

**Účinky, chyby a čas:** Čisté; příznak harness PASS je pevné pole reportu, funkce nespouští testy. Nesahá na holdout.

**Návaznosti a ověření:** Osobní M2 měřitelnost, nikoli obecný populační gate.


## `backend/services/public_backtest.py` — celý modul


<a id="symbol-3059729f01416a5e"></a>

### `PublicSampleSet`

Identita `SYMBOL-3059729f01416a5e`.

```python
PublicSampleSet()
```

Frozen obálka všech vzorků, jejich mapy podle osoby, osob, kontextu ID→dataset/osoba a diagnostiky.

**Účinky, chyby a čas:** Vnitřní mappingy nejsou hluboce immutable; bez I/O.

**Návaznosti a ověření:** Společný vstup populačního dělení a modelů.


<a id="symbol-04a57053abb41cf0"></a>

### `_digest_lines`

Identita `SYMBOL-04a57053abb41cf0`.

```python
_digest_lines(values: Iterable[str]) -> str
```

SHA seřazených UTF-8 textů s LF, formát sha256:hex.

**Účinky, chyby a čas:** Čisté, nehashuje celé hodnoty vzorků.

**Návaznosti a ověření:** ID otisky a per-subject fingerprint.


<a id="symbol-a421bbf370753172"></a>

### `_manifest_hash`

Identita `SYMBOL-a421bbf370753172`.

```python
_manifest_hash(manifest: Mapping) -> str
```

Kanonický JSON se seřazenými klíči a bez mezer převede na sha256:hex.

**Účinky, chyby a čas:** Čisté, typové serializační chyby propouští.

**Návaznosti a ověření:** Otisk manifestu před vložením vlastního hashe.


<a id="symbol-6fb6cd29b0b3177b"></a>

### `combined_dataset_fingerprint`

Identita `SYMBOL-6fb6cd29b0b3177b`.

```python
combined_dataset_fingerprint(datasets: Sequence[PublicDataset]) -> str
```

Seřadí datasety, vezme jejich identity/původní fingerprint a verze kontraktu/backtestu, vrátí SHA kanonického JSON.

**Účinky, chyby a čas:** Čisté; nepoužívá content_fingerprint.

**Návaznosti a ověření:** Seed populačního splitu; změna otisku může změnit odložené osoby.


<a id="symbol-ba516622693b65ac"></a>

### `combined_dataset_fingerprint.lambda#1`

Identita `SYMBOL-ba516622693b65ac`.

```python
lambda item
```

Klíč dataset_id pro stabilní pořadí.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Výpočet společného otisku.


<a id="symbol-9d33a8a0fb3cba31"></a>

### `build_public_samples`

Identita `SYMBOL-9d33a8a0fb3cba31`.

```python
build_public_samples(datasets: Sequence[PublicDataset], *, contract_config: ContractConfig | None=None) -> PublicSampleSet
```

Pro setříděné datasety/osoby volá build_samples, tvoří mapy kontextu a počty platných/lagových/rapid vzorků; vrátí PublicSampleSet.

**Účinky, chyby a čas:** Bez FS/DB; zdrojový kontrakt může logovat. Duplicitní person key nebo sample ID AssertionError.

**Návaznosti a ověření:** Adaptéry→populačníM1/M2/M3; každá osoba má oddělený kontrakt.


<a id="symbol-c5e125259ad6dce7"></a>

### `build_public_samples.lambda#1`

Identita `SYMBOL-c5e125259ad6dce7`.

```python
lambda item
```

Klíč dataset_id pro vnější pořadí.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Determinismus diagnostiky.


<a id="symbol-f2365695c884b09d"></a>

### `build_public_samples.lambda#2`

Identita `SYMBOL-f2365695c884b09d`.

```python
lambda item
```

Klíč subject_key pro pořadí osob.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Determinismus map a kolizních kontrol.


<a id="symbol-66325d23ac0b10c3"></a>

### `build_public_samples.lambda#3`

Identita `SYMBOL-66325d23ac0b10c3`.

```python
lambda item
```

Klíč decision_at/sample_id pro společné vzorky.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Konečné chronologické pořadí napříč osobami.


<a id="symbol-6abeb6a87c74640a"></a>

### `_subject_rank`

Identita `SYMBOL-6abeb6a87c74640a`.

```python
_subject_rank(subject_key: str, dataset_fingerprint: str) -> str
```

SHA verze splitu, dataset_fingerprint a subject_key určí lexikografické pořadí osoby.

**Účinky, chyby a čas:** Čisté, nebere glykémie přímo, ale závisí na vstupním otisku.

**Návaznosti a ověření:** Výběr holdout/development, neměnit otisk bez uvážení rolí osob.


<a id="symbol-2e34499af2a773d5"></a>

### `build_population_split_manifest`

Identita `SYMBOL-2e34499af2a773d5`.

```python
build_population_split_manifest(sample_set: PublicSampleSet, *, dataset_fingerprint: str, requested_folds: int=POPULATION_FOLDS, holdout_fraction: float=POPULATION_HOLDOUT_FRACTION) -> dict
```

Potřebuje>=6neprázdných osob; posledníceil20%hashpořadí oddělí, zbytek>=4rozdělí do nejvýše 5foldů. Kontroluje person/session/rawref disjunktnost a vrátí manifest.

**Účinky, chyby a čas:** Bez I/O, ValueError při nedostatku a AssertionError při průniku. requested_folds0 může vytvořit 0 foldů, vlastní obecná validace rozsahu chybí.

**Návaznosti a ověření:** Populační train/validation; sealed znamená role, ne neexistenci labelů v paměti.


<a id="symbol-11ad52602558c819"></a>

### `build_population_split_manifest.lambda#1`

Identita `SYMBOL-11ad52602558c819`.

```python
lambda key
```

Klíč _subject_rank a subject key jako tie-break.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Pevné pořadí neprázdných osob.


<a id="symbol-bbd77a06ee037799"></a>

### `build_per_subject_split_manifests`

Identita `SYMBOL-bbd77a06ee037799`.

```python
build_per_subject_split_manifests(sample_set: PublicSampleSet, *, dataset_fingerprint: str) -> tuple[dict[str, dict], dict[str, str]]
```

Pro každou osobu vytvoří fingerprint z datasetu/osoby/sampleIDs a zavolá osobní rolling split; prázdné či ValueError uloží do failures.

**Účinky, chyby a čas:** Čisté, jiné chyby nepolyká.

**Návaznosti a ověření:** Oddělená osobní větev nad veřejnými daty; neplete se s leave-subjects-out.


<a id="symbol-5b7506de61392533"></a>

### `_fit_lightgbm`

Identita `SYMBOL-5b7506de61392533`.

```python
_fit_lightgbm(samples: Sequence[CgmSample], *, iob_by_sample: Mapping[str, float] | None=None, require_iob: bool=False)
```

Vybere úplných 18CGMpříznaků a při require_iob i přítomné IOB, přidá19.sloupec; >=100řádků fituje pevný regresorL1, jinak(None,count).

**Účinky, chyby a čas:** Import LightGBM/výpočet paměti; chyby importu/fit propagují. Nemá FS zápisy v tomto těle.

**Návaznosti a ověření:** Populační CGM a párová IOB ablace; testována příprava s náhradním regresorem.


<a id="symbol-7e87588a020c048e"></a>

### `_predict_lightgbm`

Identita `SYMBOL-7e87588a020c048e`.

```python
_predict_lightgbm(model, samples: Sequence[CgmSample], *, name: str, fold_id: str, iob_by_sample: Mapping[str, float] | None=None, require_iob: bool=False) -> list[Prediction]
```

Stejným filtrem sestaví matici, zavolá model.predict a vytvoří Prediction pro konečné výsledky.

**Účinky, chyby a čas:** Bez FS/DB; prázdné řádky[], délka výsledku se zipuje bez explicitní kontroly shody.

**Návaznosti a ověření:** Výstupy pojmenované modelem/foldem, ne runtime služba.


<a id="symbol-1e4d46de76de7345"></a>

### `evaluate_population_models`

Identita `SYMBOL-1e4d46de76de7345`.

```python
evaluate_population_models(sample_set: PublicSampleSet, manifest: Mapping, *, point_in_time_iob: Mapping[str, float]) -> tuple[dict[str, tuple[Prediction, ...]], dict]
```

Spustí 6baseline, pak v každém development foldu CGM-only a párové control/CGM+IOB modely; kontroluje holdout IDs, vrátí tuple predikcí a diagnostiku.

**Účinky, chyby a čas:** Offline fit/inference; importní/modelové chyby propouští. Žádné nasazení.

**Návaznosti a ověření:** public_data_m1m2, skutečný trénink při dokumentování nespouštěn.


<a id="symbol-cae1ed5da3f513f7"></a>

### `_block_key`

Identita `SYMBOL-cae1ed5da3f513f7`.

```python
_block_key(prediction: Prediction, subject_key: str, timezone_name: str) -> str
```

Spojí subject key, senzorovou session a lokální den osoby.

**Účinky, chyby a čas:** Čisté, neplatné pásmo ZoneInfo chyba.

**Návaznosti a ověření:** Populační paired bootstrap; liší se od M4 user/source/UTCdate.


<a id="symbol-546767df42143564"></a>

### `paired_block_comparison`

Identita `SYMBOL-546767df42143564`.

```python
paired_block_comparison(candidate: Sequence[Prediction], comparator: Sequence[Prediction], *, context_by_sample: Mapping[str, tuple[str, str]], timezone_by_subject: Mapping[str, str], bootstrap_replicates: int, seed_key: str, rapid_only: bool=False, low_only: bool=False) -> dict
```

Na průniku sampleIDs kandidáta/komparátoru volitelně vybere rapid/low, spočte párovéMAE, zlepšení a bootstrapCI procent/rozdíluMAE.

**Účinky, chyby a čas:** Čisté lokální RNG;1blok také může dát degenerovanýCI,0replikacíNone. Opakované IDs kandidáta se samostatně nededuplikují, komparátor dict drží poslední.

**Návaznosti a ověření:** Primární gate a IOB ablace; context/timezone musí pokrýt každý pár.


<a id="symbol-e7cf43c7bf1b1abb"></a>

### `paired_block_comparison.quantile`

Identita `SYMBOL-e7cf43c7bf1b1abb`.

```python
quantile(values: Sequence[float], probability: float) -> float | None
```

Prázdné valuesNone, jinak NumPy lineární quantile na požadované probability.

**Účinky, chyby a čas:** Čistý lokální helper.

**Návaznosti a ověření:** 2,5/97,5percentily bootstrapových metrik.


<a id="symbol-56b0b7da5009dfa4"></a>

### `_predictions_for_subject`

Identita `SYMBOL-56b0b7da5009dfa4`.

```python
_predictions_for_subject(predictions: Sequence[Prediction], context_by_sample: Mapping[str, tuple[str, str]], subject_key: str) -> tuple[Prediction, ...]
```

Vybere predikce, jejichž kontext má požadovaný subject key.

**Účinky, chyby a čas:** Čisté, chybějící context KeyError.

**Návaznosti a ověření:** Individuální rozpad populační validace.


<a id="symbol-2b5af32718ce7980"></a>

### `summarize_public_models`

Identita `SYMBOL-2b5af32718ce7980`.

```python
summarize_public_models(predictions: Mapping[str, Sequence[Prediction]], manifest: Mapping, sample_set: PublicSampleSet, *, bootstrap_replicates: int) -> dict
```

Spojí pooled osobnímetriky, párovérapid/low/IOB výzvy a per-subject výstupy; aplikuje vlastníM2pravidla+10%,20bloků,0,60mmol/l a vítězství proti všem baseline.

**Účinky, chyby a čas:** Čisté výzkumné rozhodnutí, ne serving approval. Pooled časovéřezyUTC, párovébloky mají pásma osob.

**Návaznosti a ověření:** Matematická karta odděluje GO_PUBLIC_METHOD a APPROVE_IOB od klinického schválení.


<a id="symbol-432a2fad5b3fa9d8"></a>

### `train_development_prior`

Identita `SYMBOL-432a2fad5b3fa9d8`.

```python
train_development_prior(sample_set: PublicSampleSet, manifest: Mapping) -> tuple[bytes, dict] | None
```

Sjednotí train/validation IDs, odmítne holdout průnik, fitujeCGMregresor a vrátí LFUTF-8modelbytes+metadata sSHA,approvedFalse/clinicalFalse.

**Účinky, chyby a čas:** Import/modelový výpočet, samo soubor nezapisuje; při nedostatečném fituNone, při průnikuAssertionError.

**Návaznosti a ověření:** Volající může stagedbytes uložit; prior je nehodnocený vývojový artefakt.


## Přesné podmínky pomocné Clarke klasifikace

Po převodu obou hodnot násobením 18 označme pozorování x a predikci y v mg/dl. První splněná podmínka určuje výsledek:

1. A: oba <70 nebo abs(y−x)≤0,2x.
2. E: x≥180 a y≤70, nebo x≤70 a y≥180.
3. C: 70≤x≤290 a y≥x+110, nebo 130≤x≤180 a y≤(7/5)x−182.
4. D: x≥240 a70≤y≤180, nebo x≤175/3 a70≤y≤180, nebo 175/3≤x≤70 a y≥(6/5)x.
5. B: vše ostatní.

Jde o přepis přesných větví vlastní implementace, včetně jejich pořadí a rovností. Odkaz na původní klinický grid nezastupuje validaci použití na budoucí CGM či dávkovém doporučení.
