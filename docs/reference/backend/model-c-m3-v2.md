# Model C: úplná reference vývoje kalibrace M3-v2

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-m3-v2.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 54 úspěšných kontrol původních numerických funkcí, skutečných malých sklearn/SciPy fitů, čtyř celých modelů a 160 pokusů nad vymyšlenými kohortami. Loader se ověřoval s explicitně syntetickými očekávanými otisky až po ověření odmítnutí skutečnou lineage. Skutečné cache, dvojitý run, main, produkce ani klinická validace použity nebyly.


## `backend/scripts/model_c_m3_v2_calibration_research.py` — celý modul


<a id="symbol-130cd5d142857978"></a>

### `_logit`

Identita `SYMBOL-130cd5d142857978`.

```python
_logit(values: np.ndarray) -> np.ndarray
```

Převede pravděpodobnosti do float, omezí na 1e−7 až 1−1e−7 a vrátí log(p/(1−p)).

**Účinky, chyby a čas:** Čisté, NaN zůstává NaN; hodnoty mimo rozsah klipuje, neodmítá.

**Návaznosti a ověření:** Všechny kalibrační převody; skutečně ověřeny konečné krajní hodnoty.


<a id="symbol-170a36d883e4036a"></a>

### `_sigmoid`

Identita `SYMBOL-170a36d883e4036a`.

```python
_sigmoid(values: np.ndarray) -> np.ndarray
```

Pro nezáporné a záporné vstupy odděleně vypočte stabilní logistickou funkci.

**Účinky, chyby a čas:** Čisté, zachová tvar ndarray; NaN propaguje, velké absolutní hodnoty nepřetečou zbytečným exp.

**Návaznosti a ověření:** Kalibrátory; ověřeno −1000/0/+1000.


<a id="symbol-d30207527a34aaa4"></a>

### `_subject_balanced_weights`

Identita `SYMBOL-d30207527a34aaa4`.

```python
_subject_balanced_weights(subjects: np.ndarray) -> np.ndarray
```

Každému řádku dá 1 / počet řádků osoby a přenásobí váhy na celkový součet N.

**Účinky, chyby a čas:** Čisté, stringová identita osoby; prázdný vstup nemá zvláštní validaci součtu.

**Návaznosti a ověření:** Cílová recalibrace; ověřeno dvěma osobám po 2/1 řádku váhy .75/.75/1.5.


<a id="symbol-5a91e6f95e676acc"></a>

### `_domain_balanced_weights`

Identita `SYMBOL-5a91e6f95e676acc`.

```python
_domain_balanced_weights(domains: np.ndarray) -> np.ndarray
```

Stejný převrácený počet normalizuje po zdrojových studiích místo osob.

**Účinky, chyby a čas:** Čisté; vyrovnává součet vah studií, ne současně všech osob.

**Návaznosti a ověření:** Zdrojový domain Platt; skutečně ověřen explicitní výpočet vah.


<a id="symbol-173a81127742e723"></a>

### `fit_platt`

Identita `SYMBOL-173a81127742e723`.

```python
fit_platt(raw_probabilities: np.ndarray, labels: np.ndarray, *, weights: np.ndarray | None=None) -> dict[str, float]
```

Sklearn logistika nad logitem surového rizika fitne intercept a sklon s C=1e6, lbfgs a 1 000 iterací; přijme volitelné váhy.

**Účinky, chyby a čas:** Učení v paměti, vrací dva float parametry. Jedna třída/chybné vstupy propagují chyby sklearn.

**Návaznosti a ověření:** Source row/domain kalibrace. Skutečný malý fit a odmítnutí jedné třídy ověřeny.


<a id="symbol-fbaaea0470f17870"></a>

### `apply_calibrator`

Identita `SYMBOL-fbaaea0470f17870`.

```python
apply_calibrator(parameters: Mapping[str, float], raw_probabilities: np.ndarray) -> np.ndarray
```

Na raw pravděpodobnost aplikuje sigmoid(intercept+slope×logit(p)).

**Účinky, chyby a čas:** Čisté; povinné klíče, bez vlastní kontroly konečnosti/směru sklonu.

**Návaznosti a ověření:** Source i target profile. Identita(0,1) skutečně ověřena.


<a id="symbol-08d5990a2dcb47cf"></a>

### `fit_intercept_offset`

Identita `SYMBOL-08d5990a2dcb47cf`.

```python
fit_intercept_offset(base_probabilities: np.ndarray, labels: np.ndarray, *, weights: np.ndarray, ridge_lambda: float, prior: float=0.0) -> float
```

Newtonem upravuje jediný posun logitu podle vážených labelů a ridge penalizace k předchozí hodnotě; nejvýše 100 kroků, tolerance 1e−12.

**Účinky, chyby a čas:** Čisté numerické učení bez I/O, při Hessianu≤1e−12 skončí. Neověřuje nezápornou lambda/váhy ani konečnou konvergenci.

**Návaznosti a ověření:** Cílové n4/n8/n16 a zdrojový minimax. Ověřeno proti nezávisle odvozenému poměru šancí a zmenšení posunu ridge.


<a id="symbol-bc9a7d1c5f0b20d3"></a>

### `fit_ridge_platt`

Identita `SYMBOL-bc9a7d1c5f0b20d3`.

```python
fit_ridge_platt(base_probabilities: np.ndarray, labels: np.ndarray, *, weights: np.ndarray, ridge_lambda: float) -> dict[str, float]
```

Dvourozměrným Newtonem od(0,1) upraví intercept a sklon, penalizuje odchylku od původního převodu.

**Účinky, chyby a čas:** Do 100 kroků, solve Hessian; singulární matice LinAlgError. Neomezuje sklon ani neověřuje celkovou konvergenci.

**Návaznosti a ověření:** Cílová varianta slope+intercept. Skutečně ověřena nulová výsledná derivace i singulární případ.


<a id="symbol-e2790a576849e8e7"></a>

### `minimax_source_intercept`

Identita `SYMBOL-e2790a576849e8e7`.

```python
minimax_source_intercept(base_probabilities: np.ndarray, labels: np.ndarray, domains: np.ndarray) -> float
```

Najde posuny jednotlivých domén bez ridge a bounded SciPy minimalizací mezi min−.5/max+.5 vybere posun pro nejmenší nejhorší průměrný bias.

**Účinky, chyby a čas:** Numerické učení; prázdné domény/chyby optimalizátoru propaguje, result.success=False vyvolá RuntimeError. Neoptimalizuje individuální AUPRC.

**Návaznosti a ověření:** Zdrojová robustní varianta; původní SciPy skutečně ověřilo symetrický příklad s očekávaným posunem 0.


<a id="symbol-79db49494455b6c1"></a>

### `minimax_source_intercept.objective`

Identita `SYMBOL-79db49494455b6c1`.

```python
objective(offset: float) -> float
```

Pro daný posun vrátí nejhorší absolutní rozdíl průměrného rizika a četnosti domény plus 1e−8 násobek průměru chyb.

**Účinky, chyby a čas:** Čistý callback nad uzavřenými source poli; minimum není fittingem cílové studie.

**Návaznosti a ověření:** Vnitřní optimalizace minimax; skutečně provedena.


<a id="symbol-fdddc430f1f33faf"></a>

### `deterministic_subject_order`

Identita `SYMBOL-fdddc430f1f33faf`.

```python
deterministic_subject_order(study: str, subjects: Sequence[str], *, role: str, repeat: int=0) -> tuple[str, ...]
```

Seřadí stringová ID podle SHA verze/role/studie/opakování/ID a následně ID.

**Účinky, chyby a čas:** Čisté, bez labelů a deduplikace.

**Návaznosti a ověření:** Source/target role; ověřeno pořadí nezávislé na vstupu i ponechání duplicit.


<a id="symbol-43483d4267c1d062"></a>

### `deterministic_subject_order.lambda#1`

Identita `SYMBOL-43483d4267c1d062`.

```python
lambda subject
```

Vrátí dvojici hex SHA a string ID jako deterministický klíč.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Různý role/repeat má jiný ranking, shodu hashe rozliší ID.


<a id="symbol-0a5e4c1fb4b79264"></a>

### `source_subject_split`

Identita `SYMBOL-0a5e4c1fb4b79264`.

```python
source_subject_split(study: str, subjects: Sequence[str]) -> tuple[tuple[str, ...], tuple[str, ...]]
```

Z deterministického pořadí vybere max(8,round(.2N)) kalibračních osob a zbytek fit.

**Účinky, chyby a čas:** Čisté; malá množina může celá spadnout do kalibrace bez fitu, žádný fallback.

**Návaznosti a ověření:** Leave-cohort-out source role; ověřeno N8 a N40.


<a id="symbol-4be7291956561ec3"></a>

### `target_subject_split`

Identita `SYMBOL-4be7291956561ec3`.

```python
target_subject_split(study: str, subjects: Sequence[str], *, repeat: int) -> tuple[tuple[str, ...], tuple[str, ...]]
```

Prvních 16 osob deterministického pořadí pro dané opakování vyhradí kalibraci, zbytek hodnocení.

**Účinky, chyby a čas:** Čisté, pro N≤16 může být evaluace prázdná.

**Návaznosti a ověření:** Všichni kandidáti používají stejnou evaluaci, i když n0/n4/n8 nevyužijí všech 16. Ověřeno N16/N40.


<a id="symbol-408b5318e739ec54"></a>

### `_load_cache`

Identita `SYMBOL-408b5318e739ec54`.

```python
_load_cache(path: Path) -> dict[str, np.ndarray]
```

Načte NPZ s allow_pickle=False a zkopíruje pole kromě cache_key.

**Účinky, chyby a čas:** Čtení disku; neověřuje původ před načtením, strukturální chyby propaguje.

**Návaznosti a ověření:** Vstup do hledání podle logického otisku; skutečně použito jen nově vytvořené NPZ.


<a id="symbol-8c20ecc4dd31a412"></a>

### `_find_verified_cache`

Identita `SYMBOL-8c20ecc4dd31a412`.

```python
_find_verified_cache(cache_dir: Path, expected_logical_sha: str) -> tuple[Path, dict[str, np.ndarray]]
```

Postupně načte všechny NPZ kromě jmen obsahujících -part-, porovná logický hash a vyžaduje právě jednu shodu.

**Účinky, chyby a čas:** Read-only, ale kandidátní obsah otevírá před zjištěním shody. Poškozený kandidát může běh ukončit;nula/dvě shody vyvolají RuntimeError.

**Návaznosti a ověření:** Správný development adresář je předpoklad. Synteticky ověřena chybějící a nejednoznačná cache.


<a id="symbol-de7a55b3a22caeb8"></a>

### `load_development_inputs`

Identita `SYMBOL-de7a55b3a22caeb8`.

```python
load_development_inputs(args: argparse.Namespace) -> tuple[dict, dict]
```

Ověřítři pevné historické otisky původu, neotevřený M1 manifest, čtyři cache otisky, příkladové osoby pouze development a mimo sealed, šířku 51; vrátí pole a provenienci.

**Účinky, chyby a čas:** Čte manifesty/cache, při nesouladu RuntimeError. Nevyžaduje přesnou summary množinu. Neprovádí nový builder ani labelguard, čte původní labely z cache.

**Návaznosti a ověření:** Původní lineage odmítla syntetické podklady. Celý loader poté ověřen s explicitními očekávanými otisky vymyšlené čtveřice; žádné reálné cache.


<a id="symbol-dcca619c6d19e04f"></a>

### `_fit_discriminator`

Identita `SYMBOL-dcca619c6d19e04f`.

```python
_fit_discriminator(features: np.ndarray, labels: np.ndarray)
```

Fitne pipeline medianimputer(keep_empty), StandardScaler a vyváženou logistiku C=1, lbfgs a 1 000 iterací nad všemi 51 sloupci.

**Účinky, chyby a čas:** Učení v paměti, chyby sklearn propaguje. Fit řádkově sdružuje tři source kohorty, bez vah rovných domén.

**Návaznosti a ověření:** Skutečné malé čtyři modely vytvořeny; žádný LightGBM v tomto skriptu.


<a id="symbol-2907ebcfd2a24cf7"></a>

### `_select_arrays`

Identita `SYMBOL-2907ebcfd2a24cf7`.

```python
_select_arrays(arrays: Mapping[str, np.ndarray], subject_ids: Sequence[str]) -> tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]
```

Maskou členství subjektů vybere zarovnané features/labels/subjects/decisiontimes.

**Účinky, chyby a čas:** Čisté nové vybrané matice, bez validace jejich původního zarovnání.

**Návaznosti a ověření:** Příprava source fit a kalibrace. Osoby, nikoli jednotlivá náhodná okna, tvoří role.


<a id="symbol-2b4320d44494bf70"></a>

### `build_leave_cohort_out_surfaces`

Identita `SYMBOL-2b4320d44494bf70`.

```python
build_leave_cohort_out_surfaces(arrays_by_study: Mapping[str, Mapping[str, np.ndarray]]) -> dict[str, dict]
```

Pro každou cílovou studii fitne logistiku na třech jiných source fit skupinách, zdrojové kalibrační osoby využije pro row/domain/minimax profily a predikuje celou cílovou matici.

**Účinky, chyby a čas:** Čtyři skutečné fity v paměti, bez uložených vah. Neprovádí nový scan/zápis cache. Předpokládá dostatečné role a obě třídy.

**Návaznosti a ověření:** Skutečně provedeno na čtyřech vymyšlených kohortách po 40 × 40 řádcích; zdrojový fit 3 840 / kalibrace 960, target není ve source split.


<a id="symbol-2c0a8fbfe6e52d15"></a>

### `_risk_band_panel`

Identita `SYMBOL-2c0a8fbfe6e52d15`.

```python
_risk_band_panel(labels: np.ndarray, probabilities: np.ndarray) -> dict
```

Po pěti pevných rizikových pásmech spočte podporu≥200/20 a chyby≤3pp, maxima podporovaných chyb a průchod všech podporovaných při alespoň jednom.

**Účinky, chyby a čas:** Čisté, unsupported má passes_safety_gateFalse a chybějící maximaNone. Mimo 0–1/NaN nezařazuje.

**Návaznosti a ověření:** Vývojová kalibrace; skutečně ověřeny hrany a odlišnost None/False proti M3.


<a id="symbol-fa65a37456b01053"></a>

### `_metric_panel`

Identita `SYMBOL-fa65a37456b01053`.

```python
_metric_panel(labels: np.ndarray, probabilities: np.ndarray) -> dict
```

Spočte AUPRC/AUROC, sdílenou calibration_summary a pásma; brána má pouze bias≤1pp/ECE≤1.5pp/safebands.

**Účinky, chyby a čas:** Čisté metriky bez Brier-vs-base-rate nebo bootstrap-superiority podmínky. Nemá vlastní prázdný/jednotřídní guard.

**Návaznosti a ověření:** 160 pokusů; ověřeny tři kontroly a kalibrovaný syntetický případ.


<a id="symbol-461ee0bf6278622e"></a>

### `_candidate_probabilities`

Identita `SYMBOL-461ee0bf6278622e`.

```python
_candidate_probabilities(*, candidate: Mapping, surface: Mapping, calibration_selected: np.ndarray, evaluation_selected: np.ndarray) -> tuple[np.ndarray, dict]
```

Podle kandidáta použije row/domain/minimax source profil nebo cílový intercept/sklon učící se jen z prvních 4/8/16 kalibračních ID; vrátí jen hodnoticí predikce a parametry.

**Účinky, chyby a čas:** Numerické učení bez I/O. calibration_selected má v signatuře ndarray, ale skutečně očekává dict se subject_ids. Neznámá struktura může selhat před výslovnou neznámého kandidáta chybou.

**Návaznosti a ověření:** Celý kandidátní katalog skutečně proveden; změna hodnoticích labelů nezměnila cílový fit/predikce.


<a id="symbol-9a6c4504dec727b4"></a>

### `causal_relative_score`

Identita `SYMBOL-9a6c4504dec727b4`.

```python
causal_relative_score(probabilities: np.ndarray, subjects: np.ndarray, decision_times_ns: np.ndarray, *, prior_mean: float, prior_count: int=RELATIVE_PRIOR_EXAMPLE_COUNT) -> np.ndarray
```

Pro osobu řadí časy a riziko dělí průběžný průměr předchozích predikcí s vahou předchozího průměru 32; aktuální predikci přičte až po výstupu.

**Účinky, chyby a čas:** Čisté, bez labelů. Stejný čas používá stable vstupní pořadí a druhý řádek už první zahrne; prior_count=0 vyvolá první dělení nulou. Baseline omezen nejméně na 1e−6.

**Návaznosti a ověření:** Pouze relativní pořadový signál. Ověřena explicitní odvozená hodnota, izolace osob, časová shoda a nula prior.


<a id="symbol-2ccbcb0be54395a9"></a>

### `_relative_panel`

Identita `SYMBOL-2ccbcb0be54395a9`.

```python
_relative_panel(labels: np.ndarray, scores: np.ndarray) -> dict
```

Rozdělí skóre do 0/.5/1/2/inf pásem, spočte pozorovaný lift vůči cílovému průměru a monotonicitu neprázdných četností.

**Účinky, chyby a čas:** Čisté, bez podpůrného minima/CI;nula/jedno neprázdné pásmo může monotonic=True. Tvrzení o absolutním procentu vždy False.

**Návaznosti a ověření:** 20 relativních pokusů, nikoli nový modelový verdikt. Ověřeno jediné pásmo i nepovolený absolutní procentní výklad.


<a id="symbol-485a17c3bcc06d85"></a>

### `evaluate_surfaces`

Identita `SYMBOL-485a17c3bcc06d85`.

```python
evaluate_surfaces(surfaces: Mapping[str, Mapping]) -> dict
```

Pro 4targets×5repeat×8metod vytvoří 160 pokusů a20relative panelů; agreguje průměry po targetu, vybírá minworstnormalizederror/Brier/complexity/name a vrátí souhrny.

**Účinky, chyby a čas:** Numerické targetfity a metriky. Winner existuje i bez PASS. Žádná podporovaná pásma → průměr prázdna NaN; nevaliduje univerzálně malá/jednotřídní data.

**Návaznosti a ověření:** Celá funkce skutečně provedena,160/20 výstupů a stejných 24 hodnoticích osob ověřeno. Nejde o potvrzení nové kohorty.


<a id="symbol-b2647239ac82cb45"></a>

### `evaluate_surfaces.lambda#1`

Identita `SYMBOL-b2647239ac82cb45`.

```python
lambda candidate
```

Vrátí řadicí klíč kandidáta: nejhorší cílová průměrná normalizovaná chyba, meanBrier, složitost a název.

**Účinky, chyby a čas:** Čisté, nepřidává podmínku PASS. Nejde o maximum jednotlivých opakování.

**Návaznosti a ověření:** Výběr hypotézy, nikoli produkční schválení.


<a id="symbol-9f860d158b12fd71"></a>

### `_surface_summary`

Identita `SYMBOL-9f860d158b12fd71`.

```python
_surface_summary(surfaces: Mapping[str, Mapping]) -> dict
```

Za target hashuje jen labels/subjects/times/targetraw a přidá počty/source split souhrn.

**Účinky, chyby a čas:** Čisté. Logickýhash neobsahuje zdrojové kalibrátory/minimax posun/prior, ačkoli ovlivňují analýzu.

**Návaznosti a ověření:** Druhá reprodukční kontrola run. Skutečně ověřeno, že změna zdrojového kalibrátoru tento hash nezmění.


<a id="symbol-29b4aab80db7ec5c"></a>

### `_hypothesis`

Identita `SYMBOL-29b4aab80db7ec5c`.

```python
_hypothesis(result: Mapping, provenance: Mapping) -> dict
```

Z vítěze vytvoří strukturu budoucího testu, metodu, počty osob/penalizaci, zákazy vstupů a vývojový výsledek; verdikt M3 a serving nemění.

**Účinky, chyby a čas:** Čisté. Zdrojovou kalibraci obecně tvrdí domainbalanced i pro vítěze rowPlatt; popis nové závazné hypotézy vyžaduje kontrolu.

**Návaznosti a ověření:** Skutečně ověřena serving=False / M3 beze změny a nesoulad při source_row vítězi.


<a id="symbol-f7e02354b095da8f"></a>

### `_hypothesis_markdown`

Identita `SYMBOL-f7e02354b095da8f`.

```python
_hypothesis_markdown(hypothesis: Mapping, sha: str) -> str
```

Vykreslí vybranou hypotézu a SHA, zdrojovou kalibraci a povolenou cílovou úpravu.

**Účinky, chyby a čas:** Čisté s LF. Text vždy říká domainbalanced a cílový posun interceptu i pro nula cílových osob.

**Návaznosti a ověření:** Skutečně vykreslen syntetický nulový target případ; obecný text není přesný prováděcí protokol každého kandidáta.


<a id="symbol-299e08bc30fb7999"></a>

### `_report_markdown`

Identita `SYMBOL-299e08bc30fb7999`.

```python
_report_markdown(report: Mapping) -> str
```

Zobrazí všech osm metod, vybraný souhrn po čtyřech cílech a relative výsledky, freeze a meze výzkumu.

**Účinky, chyby a čas:** Čisté s LF; průměrnýlift ≥2× s hodnotou None formátuje jako číslo a vyvolá TypeError. Pevné datum a tvrzení o disciplíně nejsou samostatný důkaz.

**Návaznosti a ověření:** Skutečný syntetický report vykreslen, chybějící nejvyšší pásmo skutečně selhal očekávanou chybou.


<a id="symbol-873ca57da9fddf3d"></a>

### `run`

Identita `SYMBOL-873ca57da9fddf3d`.

```python
run(args: argparse.Namespace) -> tuple[dict, dict, bytes, bytes, bytes, bytes]
```

Načte ověřené vývojové vstupy, dvakrát nezávisle fitne čtyři zdrojové modely a vyhodnotí 160 pokusů, porovná kanonické analýzy/souhrny a vrátí report/hypotézu a čtyři bajtové výstupy.

**Účinky, chyby a čas:** Nefinální zápis; fity/načtení probíhají, neshoda RuntimeError. Kanonizace/formátování mohou odmítnout neúplný výsledek. Vybere hypotézu i při neúspěšných kontrolách kvality.

**Návaznosti a ověření:** Celé tělo přečteno, dvojitý celek nespouštěn; jeho podřízený jeden běh čtyř fitů a 160 pokusů skutečně ověřen. Novou klinickou kohortu nepotvrzuje.


<a id="symbol-83f653d75d25fae8"></a>

### `main`

Identita `SYMBOL-83f653d75d25fae8`.

```python
main() -> int
```

Přijme pouze vývojové cesty, při nondry odmítne existenci pěti cílů, provede celý run, v dry režimu jen vypíše hashe, jinak atomicky jednotlivě uloží report/hypotézu/manifest.

**Účinky, chyby a čas:** Dryrun stále provede dva celé trénovací běhy. Pět výstupů není transakce, žádný registr/produkce/serving; 0 značí dokončení, ne schválení Modelu C. Datum je konstanta.

**Návaznosti a ověření:** Celá orchestrace staticky prověřena, main nespouštěn. Skutečné soubory aplikace se neměnily.
