# Model A: reference kvantilů a kalibrace

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/model-a-kalibrace.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření výzkumných modulů má syntetické kontroly původních těl, včetně malých nově vytvořených CSV/ZIP. Náhradní regresor ověřuje datový tok, nikoli přesnost LightGBM. Skutečné datasety, váhy, DB, plný trénink a klinická validace v dokumentačním běhu použity nebyly.


## `backend/services/m3_calibration.py` — celý modul


<a id="symbol-b245d1ae139373d4"></a>

### `QuantilePrediction`

Identita `SYMBOL-b245d1ae139373d4`.

```python
QuantilePrediction()
```

Frozen dvojice CgmSample a mapa nominálníkvantil→predikce v mmol/l.

**Účinky, chyby a čas:** Bez I/O a validace pořadí/rozsahu, mapy nejsou hluboce immutable.

**Návaznosti a ověření:** predict_quantiles a fit/aplikace kalibrace.


<a id="symbol-81632acbc1cab8dc"></a>

### `CalibratedPrediction`

Identita `SYMBOL-81632acbc1cab8dc`.

```python
CalibratedPrediction()
```

Frozen vzorek a tři mapy nominal→(low,high): raw, fixed a adaptive.

**Účinky, chyby a čas:** Bez I/O a vlastní validace vnoření; různí konstruktéři mají různé dodatečné ochrany.

**Návaznosti a ověření:** Souhrn coverage a diagnostika.


<a id="symbol-6c927523a56fea32"></a>

### `_matrix`

Identita `SYMBOL-6c927523a56fea32`.

```python
_matrix(samples: Sequence[CgmSample]) -> tuple[np.ndarray, np.ndarray, list[CgmSample]]
```

Z úplných CGM příznaků vytvoří NumPy matici, vektor observed a seznam vybraných vzorků.

**Účinky, chyby a čas:** Čisté; při nulovém počtu řádků reshape(-1,0) aktuálně vyvolá ValueError. Žádná interpolace.

**Návaznosti a ověření:** Fit i predict kvantilů; prázdná cesta skutečně otestována.


<a id="symbol-68852772d88a0c1a"></a>

### `select_calibration_subjects`

Identita `SYMBOL-68852772d88a0c1a`.

```python
select_calibration_subjects(train_subject_ids: Sequence[str], *, fold_id: str, fraction: float=0.2) -> tuple[str, ...]
```

Unikátní train IDs seřadí deterministickým hashem, vybere max 1/min(n−2,round(n×fraction)), vrátí setříděný tuple.

**Účinky, chyby a čas:** Čisté, při méně 3 osobách ValueError. Fraction nemá vlastní rozsahovou validaci; banker's round Pythonu.

**Návaznosti a ověření:** Skripty M3 používají výběr k oddělení kalibrace od fitu; helper toto oddělení sám neprovádí.


<a id="symbol-03007835f99b32a3"></a>

### `select_calibration_subjects.lambda#1`

Identita `SYMBOL-03007835f99b32a3`.

```python
lambda subject_id
```

SHA verze kalibrace, fold_id a subject_id jako řadicí klíč.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické vyhrazení osob, nezávislé na vstupním pořadí.


<a id="symbol-42f30e8dd5044aff"></a>

### `fit_quantile_models`

Identita `SYMBOL-42f30e8dd5044aff`.

```python
fit_quantile_models(samples: Sequence[CgmSample], *, quantiles: Sequence[float]=QUANTILES) -> tuple[dict[float, object], int]
```

Sestaví úplnou matici, vyžaduje>=100vzorků a fituje každý požadovaný kvantil samostatným LightGBM s objective quantile a alpha=q.

**Účinky, chyby a čas:** Import/výpočet; ValueError při nedostatku, knihovní chyby propouští. Nemá FS zápis v těle.

**Návaznosti a ověření:** M3 skripty a trainer balíku; testována příprava se stub regresorem, ne kvalita reálných stromů.


<a id="symbol-12b6d844b76c27b0"></a>

### `predict_quantiles`

Identita `SYMBOL-12b6d844b76c27b0`.

```python
predict_quantiles(models: Mapping[float, object], samples: Sequence[CgmSample]) -> tuple[QuantilePrediction, ...]
```

Sestaví matici a predikce všech modelů, kvantilové výstupy vzestupně přeuspořádá a vyřadí řádky s nekonečnou hodnotou.

**Účinky, chyby a čas:** Čisté volání modelů, jejich chyby propagují. Zamýšlené prázdné tuple předchází _matrix chyba; žádná explicitní délková kontrola modelového výstupu.

**Návaznosti a ověření:** QuantilePrediction pro kalibraci; křížení a NaN otestovány.


<a id="symbol-7ff88f43ba4bf873"></a>

### `interval_quantiles`

Identita `SYMBOL-7ff88f43ba4bf873`.

```python
interval_quantiles(nominal_coverage: float) -> tuple[float, float]
```

Z nominálního pokrytí p spočte alpha=1−p a kvantily alpha/2 a1−alpha/2, obojí round 10.

**Účinky, chyby a čas:** Čisté, bez vlastní kontroly rozsahu p.

**Návaznosti a ověření:** Pevné 50/80/90% profily, syntetická kontrola 80%=0,1/0,9.


<a id="symbol-23f9ece559066920"></a>

### `conformity_score`

Identita `SYMBOL-23f9ece559066920`.

```python
conformity_score(prediction: QuantilePrediction, nominal_coverage: float) -> float
```

Pro daný nominální interval vrátí max(L−observed,observed−H,0) v mmol/l.

**Účinky, chyby a čas:** Čisté; chybějící kvantil KeyError. Nulový floor odlišuje tuto symetrickou variantu od podepsaných ocasů.

**Návaznosti a ověření:** base_conformal_offsets a fallback profilu; rozšiřuje nebo zachová interval.


<a id="symbol-4bb4ab58d01e7611"></a>

### `conformal_quantile`

Identita `SYMBOL-4bb4ab58d01e7611`.

```python
conformal_quantile(scores: Sequence[float], nominal_coverage: float) -> float
```

Pro neprázdná skóre spočte p=min(1,ceil((n+1)×nominal)/n) a NumPy quantile method higher.

**Účinky, chyby a čas:** Čisté, prázdné ValueError; sama nefiltruje NaN ani nevaliduje nominální rozsah. Výběr nemusí být stejný jako prostý ceil pořadový index.

**Návaznosti a ověření:** Přesný n10 příklad v matematické kartě; pomocník všech posunů.


<a id="symbol-49638b6a272dd2c0"></a>

### `base_conformal_offsets`

Identita `SYMBOL-49638b6a272dd2c0`.

```python
base_conformal_offsets(calibration: Sequence[QuantilePrediction]) -> dict[float, float]
```

Pro 50/80/90% spočte společná skóre a jejich konformní kvantil.

**Účinky, chyby a čas:** Čisté, prázdná kalibrace propaguje ValueError.

**Návaznosti a ověření:** Globální pevná symetrická varianta.


<a id="symbol-5b505a9fb292e7be"></a>

### `calibrate_predictions`

Identita `SYMBOL-5b505a9fb292e7be`.

```python
calibrate_predictions(predictions: Sequence[QuantilePrediction], *, base_offsets: Mapping[float, float], adaptive: bool, group_by_sample: Mapping[str, str] | None=None) -> tuple[CalibratedPrediction, ...]
```

Po skupinách/session chronologicky aplikuje raw a pevné symetrické meze; při adaptive a>=100již cílových výsledcích použije posledních 500skóre.

**Účinky, chyby a čas:** Čisté, vrací tuple seřazený podleID. Aktualizace se řídí target_at, nekontroluje skutečný label.timestamp/available_at. Nevynucuje dodatečně vnoření.

**Návaznosti a ověření:** Starší kalibrační cesta; synteticky potvrzena hranice cíle i oddělení skupin.


<a id="symbol-2c0acf2356a06f6c"></a>

### `calibrate_predictions.lambda#1`

Identita `SYMBOL-2c0acf2356a06f6c`.

```python
lambda item
```

Klíč decision_at a sample_id pro pořadí skupiny.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Chronologie uvolňování pending výsledků.


<a id="symbol-06edf0dea74964e8"></a>

### `calibrate_predictions.lambda#2`

Identita `SYMBOL-06edf0dea74964e8`.

```python
lambda item
```

Klíč sample_id pro konečný výstup.

**Účinky, chyby a čas:** Čistý callback; lexikografické pořadí není nutně časové.

**Návaznosti a ověření:** Deterministická mapovatelnost na vzorky.


<a id="symbol-86bf9e946b8fb996"></a>

### `summarize_coverage`

Identita `SYMBOL-86bf9e946b8fb996`.

```python
summarize_coverage(predictions: Sequence[CalibratedPrediction], *, bounds_kind: str) -> dict
```

Vyžaduje raw/fixed/adaptive, počítá inkluzivní pokrytí a průměršířek pro 50/80/90% a overall/rapid/hypo_observed.

**Účinky, chyby a čas:** Čisté; neznámý druh ValueError. Nevyřazuje překřížený interval zvláštním jmenovatelem jako M4, prázdný řezNone.

**Návaznosti a ověření:** Výzkumné zprávy M3; nominal není empirický výsledek.


<a id="symbol-62c222c21e9d2231"></a>

### `summarize_coverage.lambda#1`

Identita `SYMBOL-62c222c21e9d2231`.

```python
lambda item
```

VždyTrue vybírá všechny predikce.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Overall řez.


<a id="symbol-2e4387fdc14d72a4"></a>

### `summarize_coverage.lambda#2`

Identita `SYMBOL-2e4387fdc14d72a4`.

```python
lambda item
```

Známý abs(slope)>=0,10 vybírá rapid.

**Účinky, chyby a čas:** Čisté, rovnost se započítá.

**Návaznosti a ověření:** Rapid coverage.


<a id="symbol-38faf74d899ad738"></a>

### `summarize_coverage.lambda#3`

Identita `SYMBOL-38faf74d899ad738`.

```python
lambda item
```

Observed<3,9 vybírá budoucí nízké cíle.

**Účinky, chyby a čas:** Čisté; aktuální kotva se pro tento řez nepoužívá.

**Návaznosti a ověření:** Hypo_observed coverage.


<a id="symbol-0ef69c71644ed438"></a>

### `non_crossing_violations`

Identita `SYMBOL-0ef69c71644ed438`.

```python
non_crossing_violations(predictions: Sequence[QuantilePrediction]) -> int
```

Po kvantilovém pořadí spočte vzorky s alespoň jedním sousedním poklesem hodnot.

**Účinky, chyby a čas:** Čisté; počítá vadné vzorky, nikoli počet všech křížení.

**Návaznosti a ověření:** Diagnostika výstupu kvantilových modelů.


<a id="symbol-843ebc468e08f302"></a>

### `_causal_band`

Identita `SYMBOL-843ebc468e08f302`.

```python
_causal_band(prediction: QuantilePrediction, method: str) -> str
```

Předá kotvu a sklon nebo 0 do společného causal_recalibration_band.

**Účinky, chyby a čas:** Čisté, nečte observed.

**Návaznosti a ověření:** Fit i aplikace skupinového profilu.


<a id="symbol-437118d9921ca6a6"></a>

### `causal_recalibration_band`

Identita `SYMBOL-437118d9921ca6a6`.

```python
causal_recalibration_band(*, anchor_value: float, slope_mmol_per_min: float, method: str) -> str
```

Pro mondrian_current_zone rozliší anchor<3,9, >10 nebo střed; pro prefix asymmetric_falling_low vybere falling_low při anchor<5,5 nebo slope<−0,05; jinak global.

**Účinky, chyby a čas:** Čisté, ostré hranice, bez výběru podle budoucího výsledku.

**Návaznosti a ověření:** Profil zařazený výhradně podle aktuálních příznaků.


<a id="symbol-6986904460c93121"></a>

### `_difficulty_scale`

Identita `SYMBOL-6986904460c93121`.

```python
_difficulty_scale(prediction: QuantilePrediction, nominal_coverage: float, *, method: str) -> float
```

Vrátí 1 mimo normalized metodu; jinak max 0,25 z šířky nejméně 0,1, blízkosti kotvy k5,5 a záporného sklonu.

**Účinky, chyby a čas:** Čisté, jednotky/koeficienty vysvětluje matematická karta; bez klinického fitu individuálních parametrů.

**Návaznosti a ověření:** Normalizace skóre při fitu a zpětné škálování posunu.


<a id="symbol-8373b79297faafa4"></a>

### `_signed_conformal_quantile`

Identita `SYMBOL-8373b79297faafa4`.

```python
_signed_conformal_quantile(scores: Sequence[float], *, miscoverage: float) -> float
```

Vyžaduje 0<miscoverage<1 a deleguje conformal_quantile na 1−miscoverage.

**Účinky, chyby a čas:** Čisté, ValueError pro krajní/chybné alpha; záporná skóre zachová.

**Návaznosti a ověření:** Oddělené dolní a horní ocasy mohou zmenšovat interval.


<a id="symbol-0422431fa9a6e991"></a>

### `_tail_allocation`

Identita `SYMBOL-0422431fa9a6e991`.

```python
_tail_allocation(method: str, band: str, nominal_coverage: float) -> tuple[float, float]
```

Podle přesného názvu metody, falling_low pásma a nominal rozděluje alpha na dva ocasy; ostatní půlí.

**Účinky, chyby a čas:** Čisté; všechny varianty/podíly v tabulce matematické karty. Neznámý název zde sám neodmítne.

**Návaznosti a ověření:** fit_recalibration_profile validuje allowlist před použitím; adaptivní profil předpokládá důvěryhodný vstup.


<a id="symbol-ec4b75f53f9226a4"></a>

### `fit_recalibration_profile`

Identita `SYMBOL-ec4b75f53f9226a4`.

```python
fit_recalibration_profile(calibration: Sequence[QuantilePrediction], *, method: str, minimum_band_scores: int=100) -> dict
```

Vyžádá neprázdnou kalibraci a jednu z10metod; vždy tvoří globální fallback, poté pásma s posuny pouze při dostatku skóre, default 100.

**Účinky, chyby a čas:** Čisté serializovatelné dict, žádný modelový fit ani FS. Nepotvrzuje nepřekrytí osob; odpovědnost volajícího.

**Návaznosti a ověření:** Profiler M3 a zmrazený serving balík; metoda/pásma/ocasy v matematické kartě.


<a id="symbol-2b02ca68da7f0ca3"></a>

### `_nested_bounds`

Identita `SYMBOL-2b02ca68da7f0ca3`.

```python
_nested_bounds(values: Mapping[float, tuple[float, float]]) -> dict[float, tuple[float, float]]
```

Překříženou dvojici stáhne na její střed;50% zachová,80% rozšíří o50% a90% o výsledný 80%.

**Účinky, chyby a čas:** Čisté, nový dict; vyžaduje všechny tři nominální klíče, nefiltruje nekonečna.

**Návaznosti a ověření:** Kalibrace a lehký serving; finální konečnost kontroluje vyšší služba.


<a id="symbol-ccf33963bf80c5fb"></a>

### `fixed_bounds_from_recalibration_profile`

Identita `SYMBOL-ccf33963bf80c5fb`.

```python
fixed_bounds_from_recalibration_profile(*, quantile_values: Mapping[float, float], anchor_value: float, slope_mmol_per_min: float, profile: Mapping) -> dict[float, tuple[float, float]]
```

Pro 50/80/90 vybere kvantily a kauzální pásmo, asymetrické posuny nebo symetrický fallback. U normalized_local_difficulty škáluje qhat podle šířky/aktuálního low/sklonu; vrátí vnořené meze.

**Účinky, chyby a čas:** Čisté, klíčové/typové chyby profilu propouští. Matematická karta uvádí přesné konstanty; výběr tohoto helperu nepokrývá fit kalibrace.

**Návaznosti a ověření:** LightGbmPredictorBundle.predict používá 80% dvojici.


<a id="symbol-89f18cd66a65a344"></a>

### `calibrate_with_profile`

Identita `SYMBOL-89f18cd66a65a344`.

```python
calibrate_with_profile(predictions: Sequence[QuantilePrediction], *, profile: Mapping, group_by_sample: Mapping[str, str], adaptive: bool) -> tuple[CalibratedPrediction, ...]
```

Po zadaných skupinách aplikuje pevný profil a volitelně aktualizuje posledních 500 skóre stejného pásma; vynutí nekřížení a vnoření raw/fixed/adaptive mezí.

**Účinky, chyby a čas:** Čisté; pending používá target_at. Asymetrický fallback bez band_values nemá vytvářenou symetrickou historii, sám se nepřepne na asymetrický fit.

**Návaznosti a ověření:** Výzkumná adaptace; serving používá pouze pevný společný helper.


<a id="symbol-7dd94143fac85600"></a>

### `calibrate_with_profile.lambda#1`

Identita `SYMBOL-7dd94143fac85600`.

```python
lambda item
```

Klíč decision_at/sample_id pro skupinu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Chronologické zpracování adaptace.


<a id="symbol-8b41cf2814b72a9f"></a>

### `calibrate_with_profile.lambda#2`

Identita `SYMBOL-8b41cf2814b72a9f`.

```python
lambda item
```

Klíč sample_id pro výstup.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní porovnání výsledků různých metod.


<a id="symbol-a8dc3cc41814dba5"></a>

### `interval_nesting_violations`

Identita `SYMBOL-a8dc3cc41814dba5`.

```python
interval_nesting_violations(predictions: Sequence[CalibratedPrediction], *, bounds_kind: str='adaptive') -> int
```

Počítá vzorky neplnícíL90<=L80<=L50<=H50<=H80<=H90. Jen text adaptive vybírá adaptive, cokoli jiného fixed.

**Účinky, chyby a čas:** Čisté, nevaliduje enum bounds_kind; chybějící klíče propouští.

**Návaznosti a ověření:** Diagnostika vnoření, nikoli empirického pokrytí.
