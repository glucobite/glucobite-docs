# Modely B/C: reference datových kontraktů a observačních baseline

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/model-b-kontrakt.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 95 syntetických kontrol původních těl s umělými měřeními a skutečnými malými NumPy výpočty. Skutečné datasety, váhy, DB, celý výzkumný trénink a klinická validace v dokumentačním běhu použity nebyly. [Model C má samostatný výklad](../../medicina/model-c-kontrakt.md).


## `backend/services/model_b_data_contract.py` — celý modul


<a id="symbol-22a8956cff8d7fe5"></a>

### `ModelBContractConfig`

Identita `SYMBOL-22a8956cff8d7fe5`.

```python
ModelBContractConfig()
```

Frozen pravidla: historie CGM 30 min / IOB 300 min, outcome 60–240 min od jídla, safety 0–240 min, cíle 3,9/10 mmol/l, L2 pod 3,0 mmol/l, trvání 15 min, coverage 75 % nebo rekonstruované 60 % a 8/10 skutečných bodů.

**Účinky, chyby a čas:** Bez I/O a validace hodnot. Tři rekonstrukční přepínače default False; změna instance sama nezmění řetězec verze kontraktu.

**Návaznosti a ověření:** evaluate_observed_episode; přesné hranice v kartě B.


<a id="symbol-c206c7fd89ec1e55"></a>

### `ObservedMealAction`

Identita `SYMBOL-c206c7fd89ec1e55`.

```python
ObservedMealAction()
```

Frozen explicitní pár jídla a podané dávky s identitami, časy, sacharidy g, dávkou U, původem a volitelným rozdělením dávky.

**Účinky, chyby a čas:** Bez I/O a vlastní validace párování/časů. Podaná akce není optimální kontrafaktuální dávka.

**Návaznosti a ověření:** Datové adaptéry B vytvářejí; evaluator validuje jen uvedené podmínky.


<a id="symbol-8492e0d875761038"></a>

### `ModelBEpisode`

Identita `SYMBOL-8492e0d875761038`.

```python
ModelBEpisode()
```

Frozen výsledek měřitelnosti, vstupního CGM/IOB, TIR/pokrytí, hypo/rapid a confounderů včetně původu a rekonstrukčních flagů.

**Účinky, chyby a čas:** Bez I/O a vlastní konzistence polí; None znamená chybějící výsledek, ne 0 nebo False.

**Návaznosti a ověření:** Statistiky M0/M1 a další výzkum; clean flag není důkaz účinku dávky.


<a id="symbol-0b0286c73c8f4702"></a>

### `_time_of_day`

Identita `SYMBOL-0b0286c73c8f4702`.

```python
_time_of_day(at: datetime, timezone_name: str) -> str
```

Lokální hodinu podle pásma osoby rozliší 04–10 morning, 10–16 midday, 16–22 evening, jinak night.

**Účinky, chyby a čas:** Čisté s importem ZoneInfo; chybu pásma propouští, naive čas sám nevylučuje.

**Návaznosti a ověření:** Zařazuje meal_at, nikoli nutně dose_at.


<a id="symbol-b38ab11ba2b6c607"></a>

### `_causal_iob_at`

Identita `SYMBOL-b38ab11ba2b6c607`.

```python
_causal_iob_at(subject: PublicSubject, at: datetime, *, config: ModelBContractConfig) -> float | None
```

Vyžaduje úplné pokrytí historie; přísně při jakékoli pozdě dostupné minulé dávce vrátí None. Jinak sečte globální subtype IOB událostí ostře mezi začátkem a rozhodnutím, zaokrouhlení na šest míst.

**Účinky, chyby a čas:** Čisté; rekonstrukční flag dovolí ignorovat dostupnost, nikoli pokrytí. Aktuální dávka se nezapočte, amount znovu nevaliduje.

**Návaznosti a ověření:** Strict/reconstructed IOB modelu B; rozdíl od C i běžného osobního IOB.


<a id="symbol-62f323daa226d6cd"></a>

### `causal_iob_at`

Identita `SYMBOL-62f323daa226d6cd`.

```python
causal_iob_at(subject: PublicSubject, at: datetime, *, config: ModelBContractConfig | None=None) -> float | None
```

Veřejná obálka _causal_iob_at s předaným nebo defaultním config.

**Účinky, chyby a čas:** Bez vlastního I/O, dědí omezení a chyby pomocníka.

**Návaznosti a ověření:** Přímí výzkumní volající nemusejí vytvářet celou epizodu.


<a id="symbol-2114ebef6c8a0617"></a>

### `_cadence`

Identita `SYMBOL-2114ebef6c8a0617`.

```python
_cadence(readings: Sequence[ContractReading], maximum_gap: timedelta) -> timedelta | None
```

Z kladných sousedních mezer nejvýše maximum_gap vrátí medián jako timedelta, jinak None.

**Účinky, chyby a čas:** Čisté, neřadí vstup a dlouhé mezery neovlivní medián.

**Návaznosti a ověření:** Počtové pokrytí outcome, nikoli časové váhy.


<a id="symbol-c92654121cb09353"></a>

### `_WindowResult`

Identita `SYMBOL-c92654121cb09353`.

```python
_WindowResult()
```

Frozen interní cesta měření, procento pokrytí, reason, skutečný počet bodů a reconstructed False.

**Účinky, chyby a čas:** Bez I/O a vlastní validace.

**Návaznosti a ověření:** Přísná i rekonstruovaná okna sdílejí výsledkový tvar.


<a id="symbol-683c74bcd98cd047"></a>

### `_continuous_window`

Identita `SYMBOL-683c74bcd98cd047`.

```python
_continuous_window(readings: Sequence[ContractReading], *, start: datetime, end: datetime, maximum_gap: timedelta) -> _WindowResult
```

Vybere body v uzavřeném okně, odvodí kadenci, vyžádá hrany do půl kadence a mezery<=limit. Spočte počet/expected, jinak vrátí důvod a nulové coverage.

**Účinky, chyby a čas:** Čisté, očekává časové pořadí; kadence se bere z celého předaného seznamu.

**Návaznosti a ověření:** Přísná cesta safety i outcome; všechny hlavní důvody zapsané v matematické kartě.


<a id="symbol-8a287a0e5069723d"></a>

### `_interpolated_boundary`

Identita `SYMBOL-8a287a0e5069723d`.

```python
_interpolated_boundary(readings: Sequence[ContractReading], *, at: datetime, maximum_gap: timedelta) -> ContractReading | None
```

Najde poslední bod vlevo a první vpravo; přesný vrátí, jinak při kladné mezeře<=limitu lineárně interpoluje nový ContractReading.

**Účinky, chyby a čas:** Čisté, bez ohraničení nebo při velké mezeřeNone. Dostupnost nové hrany=max obou bodů; source/session bere z levého.

**Návaznosti a ověření:** Pouze labelové hrany, volající předává stejnou session.


<a id="symbol-4535d1d34b7ec608"></a>

### `_interpolated_boundary.lambda#1`

Identita `SYMBOL-4535d1d34b7ec608`.

```python
lambda item
```

Klíč timestamp/textID pro maximum vlevo.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministický bod před hranou.


<a id="symbol-c499b1674c454e19"></a>

### `_interpolated_boundary.lambda#2`

Identita `SYMBOL-c499b1674c454e19`.

```python
lambda item
```

Klíč timestamp/textID pro minimum vpravo.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministický bod za hranou.


<a id="symbol-96692c83b6f05400"></a>

### `_reconstructed_window`

Identita `SYMBOL-96692c83b6f05400`.

```python
_reconstructed_window(readings: Sequence[ContractReading], *, start: datetime, end: datetime, maximum_gap: timedelta, minimum_real_points: int) -> _WindowResult
```

Seřadí body, vyžádá minimum skutečných v okně, lokální kadenci a ohraničené hrany; přidá hranice, deduplikuje podle time/ID a zkontroluje mezery.

**Účinky, chyby a čas:** Čisté, vrací konkrétní důvod neúspěchu. Coverage počítá pouze skutečné body, vrácená cesta může mít více bodů.

**Návaznosti a ověření:** Volitelná rekonstrukce safety/outcome; příklad dvou skutečných a čtyř výsledných bodů v kartě.


<a id="symbol-031bf7249143e7f1"></a>

### `_reconstructed_window.lambda#1`

Identita `SYMBOL-031bf7249143e7f1`.

```python
lambda item
```

Klíč timestamp/textID pro vstupní sort.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Lokální kadence a výběr okna.


<a id="symbol-f7aee3a486ffd76a"></a>

### `_reconstructed_window.lambda#2`

Identita `SYMBOL-f7aee3a486ffd76a`.

```python
lambda item
```

Stejný klíč pro výslednou cestu po přidání hran.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Následné mezery, TIR a detektory.


<a id="symbol-85fc0e0f118079ab"></a>

### `_window_with_optional_reconstruction`

Identita `SYMBOL-85fc0e0f118079ab`.

```python
_window_with_optional_reconstruction(readings: Sequence[ContractReading], *, start: datetime, end: datetime, maximum_gap: timedelta, config: ModelBContractConfig, minimum_real_points: int) -> _WindowResult
```

Nejprve přísné okno; při dostupnosti a pokrytí >= 75 % jej vrátí. Bez flagu vrátí i neúspěšné přísné, s flagem zkusí rekonstrukci.

**Účinky, chyby a čas:** Čisté; konečnou bránu 60/75 % aplikuje až evaluator.

**Návaznosti a ověření:** Společný dispatch obou budoucích oken.


<a id="symbol-4985808762551b3a"></a>

### `_physical_source_decision`

Identita `SYMBOL-4985808762551b3a`.

```python
_physical_source_decision(contract: CgmDataContract, at: datetime) -> SourceDecision
```

V minulosti podle fyzických timestamps vybere čerstvé kandidáty session, odmítne konflikt a vrátí nejnovějšího nebo abstenci.

**Účinky, chyby a čas:** Čisté čtení vnitřních indexů kontraktu; available_at ignoruje a nepoužívá jeho běžný logovací select_source.

**Návaznosti a ověření:** Náhradní CGM rekonstrukce; není důkaz tehdejší online dostupnosti.


<a id="symbol-d75c18e8a80778c1"></a>

### `_physical_source_decision.lambda#1`

Identita `SYMBOL-d75c18e8a80778c1`.

```python
lambda item
```

Klíč timestamp/source/session/textID pro kandidáty.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní pořadí fyzických kandidátů.


<a id="symbol-0e7b6d7d00c386d4"></a>

### `_physical_source_decision.lambda#2`

Identita `SYMBOL-0e7b6d7d00c386d4`.

```python
lambda item
```

Stejný klíč pro maximum po kontrole konfliktu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Vybraná fyzická kotva.


<a id="symbol-7f24b5b0640cb82b"></a>

### `_past_only_value`

Identita `SYMBOL-7f24b5b0640cb82b`.

```python
_past_only_value(readings: Sequence[ContractReading], *, wanted: datetime, decision_at: datetime, maximum_gap: timedelta) -> tuple[float, str] | None
```

Z bodů nejvýše při rozhodnutí vybere přesnou hodnotu, interpolaci s přípustnou mezerou nebo carry-forward od posledního bodu do limitu.

**Účinky, chyby a čas:** Čisté, bez pokrytí None; available_at samostatně nezkoumá. Nikdy nebere timestamp za rozhodnutím.

**Návaznosti a ověření:** Sedm rekonstruovaných lagů; Dexcom/Libre s 15minutovou mezerou příklad zkoušen zvlášť.


<a id="symbol-f779250924104778"></a>

### `_past_only_value.lambda#1`

Identita `SYMBOL-f779250924104778`.

```python
lambda item
```

Klíč timestamp/textID pro poslední bod před wanted.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Pozorování a carry-forward.


<a id="symbol-2bd5ce3244f7c9ab"></a>

### `_past_only_value.lambda#2`

Identita `SYMBOL-2bd5ce3244f7c9ab`.

```python
lambda item
```

Stejný klíč pro první bod za wanted, nejvýše při rozhodnutí.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Ohraničená interpolace historického lagu.


<a id="symbol-10341e2ea90ddbae"></a>

### `_reconstructed_cgm_features`

Identita `SYMBOL-10341e2ea90ddbae`.

```python
_reconstructed_cgm_features(contract: CgmDataContract, at: datetime, *, lookback: timedelta) -> FeatureResult
```

Vybere fyzickou kotvu, nejméně dva skutečné body v lookback a sestaví pětiminutovou syntetickou historii 0..30 min; volá společný helper s 18 příznaky.

**Účinky, chyby a čas:** Čisté; při nedostatku vrátí FeatureResult s None a důvodem. Každému novému bodu dostupnost=at, označení ai_reconstructed vzniká výše.

**Návaznosti a ověření:** Fallback po neúspěchu přísných příznaků; ani při jiném lookback se pevná sedmilagová mřížka sama nemění.


<a id="symbol-0643a83ce984a069"></a>

### `_reconstructed_cgm_features.lambda#1`

Identita `SYMBOL-0643a83ce984a069`.

```python
lambda item
```

Klíč timestamp/textID pro sedm syntetických bodů.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Poslední bod je nová kotva pro příznaky.


<a id="symbol-1ffa7748a070c353"></a>

### `_has_hypo_episode`

Identita `SYMBOL-1ffa7748a070c353`.

```python
_has_hypo_episode(readings: Sequence[ContractReading], *, threshold: float, minimum_duration: timedelta, maximum_gap: timedelta) -> bool
```

Sestavuje souvislé body ostře pod prahem; při návratu nad práh/velké mezeře nebo na konci vyžaduje rozpětí>=minimum_duration.

**Účinky, chyby a čas:** Čisté, očekává seřazenou konečnou řadu. Nepočítá délku mezi normálním a prvním nízkým bodem.

**Návaznosti a ověření:** L1/L2 v safety, nejde o dávkovou instrukci nebo stupeň potřeby pomoci.


<a id="symbol-71f31bc2ceefcc2d"></a>

### `_has_rapid_change`

Identita `SYMBOL-71f31bc2ceefcc2d`.

```python
_has_rapid_change(readings: Sequence[ContractReading], *, threshold: float) -> bool
```

Pro každou kotvu sestaví minulých 30 min z téže předané cesty a vrátí True při jediném známém absolutním OLS sklonu>=threshold.

**Účinky, chyby a čas:** Čisté, OLS má vlastní maximální 10minutovou mezeru bez Libre výjimky.

**Návaznosti a ověření:** Postmeal rapid flag, ne runtime alarm.


<a id="symbol-705eadf8b4db1a3d"></a>

### `evaluate_observed_episode`

Identita `SYMBOL-705eadf8b4db1a3d`.

```python
evaluate_observed_episode(action: ObservedMealAction, subject: PublicSubject, *, all_meal_times: Sequence[datetime], config: ModelBContractConfig | None=None, feature_contract: CgmDataContract | None=None, readings_by_session: Mapping[str, Sequence[ContractReading]] | None=None) -> ModelBEpisode
```

Validuje částky/dostupnost sacharidů, získá přísné či povolené rekonstruované CGM/IOB, ověří safety a outcome, spočte bodové TIR/hypo/rapid a označí rušivé další jídlo/bolus.

**Účinky, chyby a čas:** Bez DB/FS; source selection může logovat. Vrací první selhání s částečnými údaji; jiné typové chyby propouští. Reconstruction flag sám nebrání clean=True.

**Návaznosti a ověření:** Výzkumná měřitelnost trojice; kroky, časové hranice a čísla v kartě B.


<a id="symbol-d19aa521a5c91563"></a>

### `evaluate_observed_episode.unavailable`

Identita `SYMBOL-d19aa521a5c91563`.

```python
unavailable(reason: str, **values) -> ModelBEpisode
```

Základ epizody doplní eligible False / clean False, None ukazatele,nulový počet a předané částečné výsledky.

**Účinky, chyby a čas:** Čistý vnořený konstruktor, **values může přepsat defaulty.

**Návaznosti a ověření:** Jednotný výstup všech odmítacích větví.


<a id="symbol-e32ff4f2fb803266"></a>

### `independent_episode_block_count`

Identita `SYMBOL-e32ff4f2fb803266`.

```python
independent_episode_block_count(episodes: Sequence[ModelBEpisode]) -> int
```

Po osobách sloučí překrývající a dotýkající se feature-to-outcome úseky, vrátí počet propojených komponent.

**Účinky, chyby a čas:** Čisté; sám nefiltruje eligible ani clean. Použitý soubor určuje volající.

**Návaznosti a ověření:** Podpora výzkumných epizod, nepředstavuje důkaz statistické nezávislosti.


<a id="symbol-3c8cb10614d9d244"></a>

### `independent_episode_block_count.lambda#1`

Identita `SYMBOL-3c8cb10614d9d244`.

```python
lambda item
```

Klíč feature_window_start/event_id pro chronologii.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Greedy sjednocení intervalů.


## `backend/services/model_b_m1_baselines.py` — celý modul


<a id="symbol-416492cf48c807c5"></a>

### `RidgeState`

Identita `SYMBOL-416492cf48c807c5`.

```python
RidgeState()
```

Frozen trénovací mediány, průměry, škály, koeficienty a intercept v tuple.

**Účinky, chyby a čas:** Bez I/O; constructor nevaliduje shodné délky.

**Návaznosti a ověření:** fit_ridge/predict_ridge drží transformaci ze stejného tréninku.


<a id="symbol-d8fdf585b9acb532"></a>

### `calculator_like_dose`

Identita `SYMBOL-d8fdf585b9acb532`.

```python
calculator_like_dose(*, carbs_g: float, cgm_mmol: float, slope_mmol_per_min: float, causal_iob_units: float, icr_g_per_unit: float, isf_mmol_per_unit: float, target_mmol: float=TARGET_CGM_MMOL) -> float
```

Z carbs/ICR, korekce/ISF, předchozího IOB a pevné trendové úpravy ±0,5 U vytvoří offline dávkovou baseline, s nulou při hypoglykémii, poklesovou korekcí a stropy.

**Účinky, chyby a čas:** Čisté; šest vstupů konečných, carbs/ICR/ISF kladné; target není v této sadě validace. Přesné pořadí dolní meze, stropu a zaokrouhlení v kartě.

**Návaznosti a ověření:** Komparátor historicky podané dávky, není úplná parita nynějšího dávkovacího API.


<a id="symbol-34ea13a5e1da0abd"></a>

### `fit_calculator_parameters`

Identita `SYMBOL-34ea13a5e1da0abd`.

```python
fit_calculator_parameters(rows: Sequence[Mapping[str, float]]) -> dict[str, float]
```

Na předaných trénovacích řádcích prohledá 621 kombinací ICR 4..30 po 1 a ISF 0,5..6 po 0,25; minimalizuje MAE dávky, při shodě menší ICR/ISF.

**Účinky, chyby a čas:** Čisté výpočetně náročnější; prázdný vstup vyvolá ValueError, chyby řádků propouští. Sám neověřuje příslušnost k trénovací části.

**Návaznosti a ověření:** M1 s chybějícím dobovým profilem; výsledek není doporučení osobního ICR/ISF.


<a id="symbol-d7fd40ed9928e0c4"></a>

### `_prepare_matrix`

Identita `SYMBOL-d7fd40ed9928e0c4`.

```python
_prepare_matrix(values: np.ndarray, *, medians: np.ndarray | None=None, means: np.ndarray | None=None, scales: np.ndarray | None=None) -> tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]
```

Vyžaduje dvourozměrnou matici, nekonečné příznaky imputuje dodanými nebo trénovacími mediány, zcela chybějící sloupec nulou; centruje a škáluje směrodatnou odchylkou; odchylku <= 1e−9 nahradí jedničkou.

**Účinky, chyby a čas:** Čisté NumPy; nevaliduje obecně prázdné řádky či délku externích parametrů. Vrací matici i transformace.

**Návaznosti a ověření:** Fit vytváří transformace, predict je přebírá beze změny.


<a id="symbol-5acded8b12702c4a"></a>

### `fit_ridge`

Identita `SYMBOL-5acded8b12702c4a`.

```python
fit_ridge(values: np.ndarray, target: np.ndarray, *, l2: float=RIDGE_L2) -> RidgeState
```

Vyžádá neprázdný odpovídající cíl, přidá intercept, vyřeší normální rovnice s penalizací L2 (výchozí 10), bez penalizace interceptu; vrátí RidgeState.

**Účinky, chyby a čas:** Čisté; ValueError při rozměrovém nesouladu, LinAlgError propustí bez fallbacku. Konečnost cíle sám neověřuje.

**Návaznosti a ověření:** Observační regresní baseline dávky nebo outcome podle volajícího.


<a id="symbol-e960dd609359555b"></a>

### `predict_ridge`

Identita `SYMBOL-e960dd609359555b`.

```python
predict_ridge(state: RidgeState, values: np.ndarray) -> np.ndarray
```

Použije uloženou imputaci/standardizaci a vrátí intercept+maticový součin.

**Účinky, chyby a čas:** Čisté, žádné nové učení z validace, žádný clamp dávky/outcome.

**Návaznosti a ověření:** Vlastní výstupní omezení musí provést konkrétní volající.


<a id="symbol-1b572c92fa1901a3"></a>

### `paired_block_bootstrap_improvement`

Identita `SYMBOL-1b572c92fa1901a3`.

```python
paired_block_bootstrap_improvement(*, observed: Sequence[float], baseline: Sequence[float], candidate: Sequence[float], block_ids: Sequence[str], replicates: int=BOOTSTRAP_REPLICATES, seed: int=BOOTSTRAP_SEED) -> dict[str, float | int | None]
```

Vyžádá čtyři odpovídající pole, párové absolutní chyby seskupí podle textových identit bloků a losuje celé bloky. Vrátí MAE, zlepšení a 95% interval spolehlivosti.

**Účinky, chyby a čas:** Čisté lokální generátor náhodných čísel NumPy. Prázdný vstupNone metriky; nulový počet replikací u neprázdného vstupu aktuálně IndexError. Konečnost polí sama nekontroluje.

**Návaznosti a ověření:** Výchozí počet je 4 000 replikací, seed 20260720; nulová chyba baseline zde dává 0 % oprotiNone v modelu A.


<a id="symbol-89c85ea71220745d"></a>

### `paired_block_bootstrap_improvement.improvement`

Identita `SYMBOL-89c85ea71220745d`.

```python
improvement(indices: np.ndarray) -> float
```

Pro vybrané indexy vrátí 100×(baselineMAE−candidateMAE)/baselineMAE, při baselineMAE<=0 vrátí 0.

**Účinky, chyby a čas:** Čistý lokální helper, nula může skrýt nezlepšitelný nebo horší kandidát vůči perfektní baseline.

**Návaznosti a ověření:** Bodový i bootstrapový výsledek používá totožnou konvenci.


<a id="symbol-e7e3b1a224d8e76e"></a>

### `deterministic_fold`

Identita `SYMBOL-e7e3b1a224d8e76e`.

```python
deterministic_fold(subject_key: str, *, fold_count: int=5) -> int
```

Z prvních 8 bajtů SHA verze M1 a subject_key spočte modulo fold_count (výchozí 5).

**Účinky, chyby a čas:** Čisté;fold_count 0 vyvolá ZeroDivisionError, nemá obecný validační ochranu.

**Návaznosti a ověření:** Stejná osoba dostane stejný fold, nezaručuje vyváženost nebo naplnění všech foldů.


## `backend/services/model_c_data_contract.py` — celý modul


<a id="symbol-57b45056d072249e"></a>

### `require_historical_label_lineage`

Identita `SYMBOL-57b45056d072249e`.

```python
require_historical_label_lineage(protocol: str) -> None
```

Porovná aktuální verzi cílového označení s historickou v1. Při rozdílu vyvolá RuntimeError s názvem protokolu.

**Účinky, chyby a čas:** Čistá kontrola, žádná data neotevírá. Současná v2 tuto chybu vyvolává záměrně.

**Návaznosti a ověření:** Skripty M2 sealed a vybrané potvrzovací či noční skripty ji volají před otevřením dat. Novou datovou linii nelze schválit pouhým přepsáním verze.


<a id="symbol-c94f56f70c8cf253"></a>

### `ModelCContractConfig`

Identita `SYMBOL-c94f56f70c8cf253`.

```python
ModelCContractConfig()
```

Neměnné parametry: historie CGM 30 min, IOB 300 min, výhled 240 min, L2 pod 3,0 mmol/l po nejméně 15 min; hustý audit používá mezery 10 min, hrany 3 min a odstup 240 min.

**Účinky, chyby a čas:** Bez I/O a vlastní validace. Přísná cesta některé parametry hustého auditu nepoužívá.

**Návaznosti a ověření:** Konfigurace evaluatoru, IOB a samostatného hustého auditu; skutečné použití vysvětluje karta C.


<a id="symbol-0a47cd014626082d"></a>

### `DoseAction`

Identita `SYMBOL-0a47cd014626082d`.

```python
DoseAction()
```

Neměnný záznam identity osoby a dávky, fyzického času podání, času dostupnosti, množství v U, podtypu inzulinu a datasetu.

**Účinky, chyby a čas:** Bez I/O a vlastní validace.

**Návaznosti a ověření:** Přísný evaluator kontroluje množství a dostupnost aktuální dávky.


<a id="symbol-c259402b994305c2"></a>

### `LowRun`

Identita `SYMBOL-c259402b994305c2`.

```python
LowRun()
```

Neměnný popis nízkého úseku: začátek, konec, délka, minimum v mmol/l, počet bodů, mezery před a za úsekem a příznaky zkrácení hranic.

**Účinky, chyby a čas:** Bez I/O; může představovat potvrzený i krátký úsek.

**Návaznosti a ověření:** detect_low_runs rozděluje úseky podle délky a nejistých hranic.


<a id="symbol-ea7a6743a328642e"></a>

### `LowRun.boundary_truncated`

Identita `SYMBOL-ea7a6743a328642e`.

```python
boundary_truncated(self) -> bool
```

Vrátí, zda je zkrácená levá nebo pravá hranice úseku.

**Účinky, chyby a čas:** Čistá vlastnost objektu.

**Návaznosti a ověření:** Krátký úsek s takovou hranicí patří také mezi nejednoznačné.


<a id="symbol-f248eeae51aefa63"></a>

### `LowRunAudit`

Identita `SYMBOL-f248eeae51aefa63`.

```python
LowRunAudit()
```

Neměnné trojice seznamů potvrzených, krátkých a nejednoznačných krátkých úseků.

**Účinky, chyby a čas:** Bez I/O a vlastní kontroly konzistence seznamů.

**Návaznosti a ověření:** Detektor poskytuje podrobnější diagnostiku než samotný binární cíl trénovacího příkladu.


<a id="symbol-22856d55a44066c7"></a>

### `ModelCExample`

Identita `SYMBOL-22856d55a44066c7`.

```python
ModelCExample()
```

Neměnný příklad dávky s časem, horizontem, množstvím v U, způsobilostí, důvodem, volitelným cílem L2, příznaky CGM, IOB a příznakem další dávky.

**Účinky, chyby a čas:** Bez I/O a vlastní validace. Cíl None znamená nezpůsobilost; False je dostupný negativní výsledek.

**Návaznosti a ověření:** Vstup výzkumného tréninku a auditu, nikoli vypočtená pravděpodobnost nebo pacientské varování.


<a id="symbol-0dd200861a813270"></a>

### `_aware_utc`

Identita `SYMBOL-0dd200861a813270`.

```python
_aware_utc(value: datetime) -> datetime
```

Vyžaduje časové pásmo a převede čas do UTC.

**Účinky, chyby a čas:** Čistá funkce; bez pásma vyvolá ValueError. Očekává objekt datetime.

**Návaznosti a ověření:** Normalizuje rozhodnutí, aktuální dávku a seznam dalších dávek.


<a id="symbol-d286ba85353720d5"></a>

### `_to_utc_datetime`

Identita `SYMBOL-d286ba85353720d5`.

```python
_to_utc_datetime(value: np.datetime64) -> datetime
```

Převede NumPy datetime64 přes nanosekundy a desetinné sekundy na datetime s pásmem UTC.

**Účinky, chyby a čas:** Čistá funkce; výsledek má přesnost datetime, tedy mikrosekundy.

**Návaznosti a ověření:** Časy ve výsledných záznamech nízkých úseků.


<a id="symbol-86103ce8ee8fe728"></a>

### `detect_low_runs`

Identita `SYMBOL-86103ce8ee8fe728`.

```python
detect_low_runs(timestamps: Sequence[datetime] | np.ndarray, values_mmol: Sequence[float] | np.ndarray, *, threshold_mmol: float=L2_THRESHOLD_MMOL, minimum_duration: timedelta=MINIMUM_L2_DURATION, maximum_gap: timedelta=DEFAULT_MAXIMUM_GAP) -> LowRunAudit
```

Ověří stejné délky polí, odstraní nekonečné hodnoty a NaT, vyžádá neklesající čas a rozdělí řadu změnou podprahového stavu nebo dlouhou mezerou. Vrátí potvrzené, krátké a nejednoznačné úseky.

**Účinky, chyby a čas:** Čistý výpočet NumPy. Při neshodě délek, časech bez pásma nebo sestupném pořadí vyvolá ValueError. Rovnost prahu není nízká hodnota; délka rovná 15 min stačí. Duplicitní časy neslučuje.

**Návaznosti a ověření:** Používají přísné i husté cesty označování dat. Čas překročení prahu neinterpoluje.


<a id="symbol-2c4af939ccbe5cd9"></a>

### `causal_iob_at`

Identita `SYMBOL-2c4af939ccbe5cd9`.

```python
causal_iob_at(subject: PublicSubject, at: datetime, *, config: ModelCContractConfig | None=None) -> float | None
```

Vyžaduje pokrytí celé historie a sečte globální IOB podle podtypu z dávek ostře mezi t−lookback a t. Výsledek v U zaokrouhlí na šest míst.

**Účinky, chyby a čas:** Čistý výpočet; historickou available_at neověřuje. Aktuální dávku nepřičte, bez pokrytí vrátí None.

**Návaznosti a ověření:** Fyzická rekonstrukce C se liší od přísného B i od uživatelského IOB.


<a id="symbol-37ea7317efeb699d"></a>

### `evaluate_dose_action`

Identita `SYMBOL-37ea7317efeb699d`.

```python
evaluate_dose_action(action: DoseAction, subject: PublicSubject, *, cgm_contract: CgmDataContract | None=None, all_dose_times: Sequence[datetime]=(), config: ModelCContractConfig | None=None) -> ModelCExample
```

Ověří aktuální dávku, vyžádá příznaky A a IOB, celé následné okno ze stejné relace senzoru a hledá L2 dokončenou uvnitř 240 min, se začátkem ostře po dávce.

**Účinky, chyby a čas:** Bez DB a souborového I/O; výběr zdroje může logovat. První odmítnutí vrací s částečnými údaji. Další dávku označí, ale příklad nevyřadí.

**Návaznosti a ověření:** Přísná výzkumná cesta. Krátký fragment u hranice může při jinak pokrytém okně dát False, nikoli None.


<a id="symbol-7a9f1f883a014e02"></a>

### `evaluate_dose_action.unavailable`

Identita `SYMBOL-7a9f1f883a014e02`.

```python
unavailable(reason: str, **values) -> ModelCExample
```

Sestaví nezpůsobilý příklad s důvodem, cílem None a prázdnými příznaky, IOB a počty; potom doplní předané částečné hodnoty.

**Účinky, chyby a čas:** Čistý vnořený konstruktor.

**Návaznosti a ověření:** Jednotný výstup odmítacích větví evaluatoru.


<a id="symbol-ebee1acffdace719"></a>

### `_nearest_indices`

Identita `SYMBOL-ebee1acffdace719`.

```python
_nearest_indices(sorted_times_ns: np.ndarray, targets_ns: np.ndarray) -> tuple[np.ndarray, np.ndarray]
```

V seřazené neprázdné nanosekundové řadě najde nejbližší indexy k cílovým časům; při shodě vybere levý bod. Vrací indexy a vzdálenosti.

**Účinky, chyby a čas:** Čistý výpočet NumPy; prázdný vstup nemá vlastní ochranu. Výběr neomezuje na minulost.

**Návaznosti a ověření:** Hustý audit může pro nulové zpoždění vybrat měření po dávce.


<a id="symbol-9085a771b3b1738b"></a>

### `_greedy_independent_count`

Identita `SYMBOL-9085a771b3b1738b`.

```python
_greedy_independent_count(times_ns: np.ndarray, window_ns: int) -> int
```

V předaném pořadí vybírá časy nejméně window po posledním vybraném čase a vrátí jejich počet.

**Účinky, chyby a čas:** Čistá funkce; očekává seřazený vstup. Rovnost hranici přijímá, kladnost window nekontroluje.

**Návaznosti a ověření:** Podpora 240minutových oken; jiné pravidlo než spojování intervalů B.


<a id="symbol-8839c3e3d3652779"></a>

### `audit_dense_dose_windows`

Identita `SYMBOL-8839c3e3d3652779`.

```python
audit_dense_dose_windows(*, cgm_times_ns: np.ndarray, cgm_values_mgdl: np.ndarray, dose_times_ns: np.ndarray, dose_amounts: np.ndarray, positive_window_mask: np.ndarray, config: ModelCContractConfig | None=None) -> dict[str, object]
```

Na polích jedné osoby vytvoří masky platné dávky, sedmi nejbližších CGM bodů, dostatečného stáří první CGM a časově pokrytého výhledu. Z dodané pozitivní masky spočte počty, další dávky a pásma CGM.

**Účinky, chyby a čas:** Čistý výpočet NumPy. Neshoda dávkových polí vyvolá ValueError. Konečnost CGM, dostupnost, relaci senzoru ani skutečné pokrytí inzulinových záznamů znovu neověřuje; vstupy musejí být připravené.

**Návaznosti a ověření:** Rychlý datový audit. Nenahrazuje přísnou validaci kontraktu a sám nedetekuje L2. Rozdíly vůči přísné cestě mají syntetické kontroly.
