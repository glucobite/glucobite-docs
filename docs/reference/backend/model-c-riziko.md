# Model C: úplná reference příznaků, klasifikátorů a metrik

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/model-c-riziko.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Proběhlo 104 kontrol původních těl na syntetických polích, včetně skutečného malého logistického učení ve scikit-learn 1.7.2. LightGBM byl výslovně nahrazen konstantním klasifikátorem pro kontrolu toku. Skutečné kohorty, kompletní backtest, DB, produkční nasazení a klinická validace neproběhly.


## `backend/services/model_c_risk.py` — celý modul


<a id="symbol-7036d5115ed09aad"></a>

### `SubjectRiskDataset`

Identita `SYMBOL-7036d5115ed09aad`.

```python
SubjectRiskDataset()
```

Neměnný obal matice příznaků, binárních cílů, nanosekundových časů, pozdějšího inzulinu a počtů jednotlivých stupňů výběru osoby.

**Účinky, chyby a čas:** Bez I/O a vlastní kontroly rozměrů. Pole NumPy zůstávají uvnitř měnitelná; frozen chrání přiřazení atributu, nikoli všechny jeho prvky.

**Návaznosti a ověření:** Builder M1 a M1-v2 vytvářejí; výzkumné skripty skládají osoby a vyhodnocují foldy. Pozdější inzulin patří k hodnoticí vrstvě, ne mezi vstupy predikce.


<a id="symbol-f80459494bc10de3"></a>

### `_deduplicate_cgm`

Identita `SYMBOL-f80459494bc10de3`.

```python
_deduplicate_cgm(times_ns: np.ndarray, values_mgdl: np.ndarray) -> tuple[np.ndarray, np.ndarray]
```

Převede čas na int64 a hodnotu na float, vyřadí NaT a neplatné CGM mimo 9–720 mg/dl, stabilně seřadí a pro každý čas vybere nejmenší hodnotu.

**Účinky, chyby a čas:** Čistý výpočet NumPy; prázdný výsledek vrací rovnou. Nesoulad polí není samostatně ošetřen a chybu indexování propouští.

**Návaznosti a ověření:** M1 a M1-v2 i veřejné noční audity B. Pravidlo minima není shodné s výběrem vícezdrojové CGM kotvy A.


<a id="symbol-4216fe2cb9e0ab92"></a>

### `_deduplicate_doses`

Identita `SYMBOL-4216fe2cb9e0ab92`.

```python
_deduplicate_doses(times_ns: np.ndarray, amounts: np.ndarray) -> tuple[np.ndarray, np.ndarray]
```

Vyřadí NaT a nekonečné či nekladné U, stabilně seřadí a dávky se stejným časem sečte.

**Účinky, chyby a čas:** Čistý výpočet; neověřuje samostatnou identitu dávek ani to, zda stejný čas představuje duplicitu přenosu. Vyžaduje správně připravená odpovídající pole.

**Návaznosti a ověření:** Builder používá sloučené U jako akci i jako minulý inzulin. Rozhodnutí o významu zdrojového sloupce musí udělat adaptér.


<a id="symbol-f6724ac1289cc43b"></a>

### `_causal_nearest_indices`

Identita `SYMBOL-f6724ac1289cc43b`.

```python
_causal_nearest_indices(cgm_times: np.ndarray, targets: np.ndarray, latest_allowed: np.ndarray, tolerance_ns: int) -> tuple[np.ndarray, np.ndarray]
```

Pro každý cílový čas porovná levý a pravý bod, vyžádá vzdálenost nejvýše tolerance a čas nejvýše latest_allowed. Při stejné vzdálenosti preferuje pravý.

**Účinky, chyby a čas:** Čistý výpočet; vrací index i masku dostupnosti. Index u False masky není platný příznak. Neprázdný seřazený CGM vstup předpokládá volající.

**Návaznosti a ověření:** Sedm lagů základního builderu; brání použití CGM za kotvou, nemá informaci o ingest času.


<a id="symbol-b4d2c3c194a7dfa5"></a>

### `_iob_fraction_array`

Identita `SYMBOL-b4d2c3c194a7dfa5`.

```python
_iob_fraction_array(age_minutes: np.ndarray, *, dia: float, peak: float) -> np.ndarray
```

Vektorově vyhodnotí exponenciální zbytkovou frakci při dané DIA a vrcholu pro věky v minutách; aktivní výsledek ořízne na [0,1].

**Účinky, chyby a čas:** Čistý NumPy výpočet bez vlastní validace parametrů. Při žádném věku ostře mezi 0 a DIA se vrátí samé nuly; při alespoň jednom aktivním prvku následně věk <=0 přepíše na 1. Tato okrajová závislost na obsahu pole je synteticky ověřena.

**Návaznosti a ověření:** Minulý a projektovaný IOB používají kladné věky; kontrola pomocníka není důkaz reálného dopadu věku 0 na builder.


<a id="symbol-2d036eac09a8b227"></a>

### `_causal_iob_values`

Identita `SYMBOL-2d036eac09a8b227`.

```python
_causal_iob_values(selected_times: np.ndarray, dose_times: np.ndarray, dose_amounts: np.ndarray) -> np.ndarray
```

Pro každé rozhodnutí sečte U dávek ostře mezi t−300 a t násobené zbytkovou frakcí. Vždy použije globální novorapid a uloží float32.

**Účinky, chyby a čas:** Čistý výpočet; prázdná historie znamená 0. Neověřuje podtypy, intervaly úplnosti ani available_at, protože je nepřijímá.

**Návaznosti a ověření:** Předchozí IOB základní matice; aktuální dávka patří do samostatného sloupce.


<a id="symbol-2cba27383d2f78c9"></a>

### `_independent_indices`

Identita `SYMBOL-2cba27383d2f78c9`.

```python
_independent_indices(candidate_indices: np.ndarray, dose_times: np.ndarray) -> np.ndarray
```

Projde kandidátní indexy v předaném pořadí a ponechá první, potom další s časem nejméně 240 min po posledním vybraném.

**Účinky, chyby a čas:** Čistý výběr; předpokládá chronologické dávky. Rovnost hranici přijímá.

**Návaznosti a ověření:** Builder volá před čtením cílů. Pozdější vyřazení při příznacích již nepřepočte tento výběr.


<a id="symbol-d4129e41d779fcba"></a>

### `_model_a_feature_row`

Identita `SYMBOL-d4129e41d779fcba`.

```python
_model_a_feature_row(*, at_ns: int, anchor_index: int, lag_indices: np.ndarray, cgm_times: np.ndarray, cgm_mmol: np.ndarray) -> tuple[float, ...] | None
```

Z historie [t−30 min, kotva] ověří alespoň tři body, rozpětí 10 min a mezery nejvýše 10 min; spočte 18 příznaků ve společném pořadí A.

**Účinky, chyby a čas:** Čistý výpočet; při nedostatku nebo nekladném OLS jmenovateli vrací None. Lags používají již vybrané indexy, časovou dostupnost znovu neověřuje.

**Návaznosti a ověření:** M1 builder. Průměr a SD jsou bodové, maximální mezera je v minutách, sklon v mmol/l/min; přesný katalog je v matematické kartě.


<a id="symbol-2ad56516c00eb401"></a>

### `build_subject_risk_dataset`

Identita `SYMBOL-2ad56516c00eb401`.

```python
build_subject_risk_dataset(*, subject_id: str, times_ns: np.ndarray, cgm_values_mgdl: np.ndarray, dose_amounts: np.ndarray) -> SubjectRiskDataset
```

Z hustých řádků jedné osoby sestaví dávkové kandidáty, filtry historie a výhledu, časově oddělené akce, cíle L2, předchozí IOB a 22 příznaků.

**Účinky, chyby a čas:** Bez souborového I/O a DB. CGM filtruje a deduplikuje, aktuální dávku zachová, pozdější dávky přidá jen k hodnoticí diagnostice. IOB úplnost zastupuje pouze stáří první CGM. Neplatné obecné typy a rozměry mohou vyvolat chybu NumPy.

**Návaznosti a ověření:** Základ obou M1 variant a navazujících kohortních skriptů. Úplné kroky, hranice, výstupní počty a rozdíl od přísného kontraktu C popisuje karta rizika.


<a id="symbol-80342d76fe8e3b0a"></a>

### `deterministic_subject_fold`

Identita `SYMBOL-80342d76fe8e3b0a`.

```python
deterministic_subject_fold(study: str, subject_id: str, *, fold_count: int=OUTER_FOLDS) -> int
```

Hashuje verzi splitu, studii a identitu osoby, z prvních osmi bajtů vezme modulo fold_count, výchozí 5.

**Účinky, chyby a čas:** Čistá funkce; nula foldů vyvolá ZeroDivisionError. Neslibuje vyvážené nebo neprázdné části.

**Návaznosti a ověření:** Vnější dělení M1 po osobách. Stejné ID v jiné studii může mít jiný fold.


<a id="symbol-c799b872243a19b5"></a>

### `calibration_subjects`

Identita `SYMBOL-c799b872243a19b5`.

```python
calibration_subjects(study: str, outer_fold: int, training_subjects: Sequence[str]) -> tuple[str, ...]
```

Osoby seřadí podle SHA zahrnujícího studii a vnější fold a vybere omezených 20 % podle vzorce v kartě.

**Účinky, chyby a čas:** Čistý výběr; identifikátory nededuplikuje a u jediného vstupu vybere tuto osobu. Neověřuje, že po odebrání zůstává použitelný trénink.

**Návaznosti a ověření:** M1 orchestrace musí následně oddělit vybrané osoby od fit množiny a zkontrolovat podporu.


<a id="symbol-5d8a09b5fb1624b9"></a>

### `calibration_subjects.lambda#1`

Identita `SYMBOL-5d8a09b5fb1624b9`.

```python
lambda subject_id
```

Vytvoří digest split verze, kalibrační role, studie, vnějšího foldu a osoby jako řadicí klíč.

**Účinky, chyby a čas:** Čistý callback; shodné ID má shodný klíč.

**Návaznosti a ověření:** Deterministické pořadí kalibračních osob, nikoli jejich náhodné přidělování podle výsledků.


<a id="symbol-a77eb1c3731fb014"></a>

### `clinical_rule_score`

Identita `SYMBOL-a77eb1c3731fb014`.

```python
clinical_rule_score(features: np.ndarray) -> np.ndarray
```

Pro každý řádek vrátí 0–4 body za CGM <5,5 mmol/l, IOB >=0,5 U, sklon <−0,05 mmol/l/min a dávku >=2 U.

**Účinky, chyby a čas:** Čistý výpočet bez vlastní kontroly šířky a konečnosti. Samotný název není důkaz klinické validace; NaN porovnání bod nepřidá.

**Návaznosti a ověření:** Srovnávací pravidlo obou variant. V M1-v2 čte původní sloupce na začátku širší matice.


<a id="symbol-61270d7731a02852"></a>

### `fit_clinical_rule_risks`

Identita `SYMBOL-61270d7731a02852`.

```python
fit_clinical_rule_risks(scores: np.ndarray, labels: np.ndarray) -> np.ndarray
```

Pro skóre 0–4 odhadne (pozitivní+1)/(počet+2), potom vrátí kumulativní maximum pětice.

**Účinky, chyby a čas:** Čistý výpočet, nevaliduje obecně binární labely. Prázdná kategorie začíná na 0,5; může zvednout vyšší skóre.

**Návaznosti a ověření:** Trénovací vyhlazení jednoduché baseline. Není to logistický fit ani izotonická regrese knihovny.


<a id="symbol-8105ba30709f4887"></a>

### `_fit_platt`

Identita `SYMBOL-8105ba30709f4887`.

```python
_fit_platt(raw_probabilities: np.ndarray, labels: np.ndarray)
```

Ořízne pravděpodobnosti na [10⁻⁶,1−10⁻⁶], spočte logit a fituje jednorozměrnou logistickou regresi s C=10⁶ na kalibračních cílech.

**Účinky, chyby a čas:** Učení pouze v paměti, bez souborů. Chyby knihovny včetně jediné třídy propouští; neověřuje oddělení osob od tréninku.

**Návaznosti a ověření:** Každý klasifikátor má vlastní instanci kalibrátoru. Skutečný malý fit ověřen na umělých datech.


<a id="symbol-7e3da519663beb4e"></a>

### `apply_platt`

Identita `SYMBOL-7e3da519663beb4e`.

```python
apply_platt(calibrator, raw_probabilities: np.ndarray) -> np.ndarray
```

Stejně ořízne a převede vstup na logit; z předaného kalibrátoru vrátí predict_proba sloupec 1.

**Účinky, chyby a čas:** Čistá aplikace již naučeného objektu; chyby tvaru či nenaučeného modelu propouští.

**Návaznosti a ověření:** Výstupy logistického i stromového klasifikátoru v obou variantách.


<a id="symbol-7f067d064b1d2376"></a>

### `fit_fold_models`

Identita `SYMBOL-7f067d064b1d2376`.

```python
fit_fold_models(fit_features: np.ndarray, fit_labels: np.ndarray, calibration_features: np.ndarray, calibration_labels: np.ndarray) -> dict[str, object]
```

Na fit části naučí standardizovanou logistickou regresi se šesti základními vstupy a LightGBM nad 22 sloupci; na kalibrační části naučí dva kalibrátory. Připojí pravidlovou baseline a prevalenci fit části.

**Účinky, chyby a čas:** Učení v paměti, lokální import LightGBM, žádný export artefaktu. Rozměry, konečnost a třídy předpokládá; chyby knihoven propouští. Neprovádí testové hodnocení ani schvalovací bránu.

**Návaznosti a ověření:** model_c_m1_risk_backtest.py vytváří datové role a používá výsledek pro validaci. Dokumentační kontrola měla skutečnou logistiku a výslovnou náhradu LightGBM.


<a id="symbol-92ae1445b661ed36"></a>

### `predict_fold_models`

Identita `SYMBOL-92ae1445b661ed36`.

```python
predict_fold_models(models: Mapping[str, object], features: np.ndarray) -> dict[str, np.ndarray]
```

Aplikuje vybrané sloupce logistické větve, plnou matici stromové větve a jejich kalibrátory; vrátí pole base_rate, clinical_rule, logistic_core a lightgbm.

**Účinky, chyby a čas:** Bez učení a I/O. Chybějící klíče nebo nekompatibilní model propouštějí chybu. Konstantní prevalence i tabulka skóre pocházejí z fit části.

**Návaznosti a ověření:** M1 validace a metriky. Nevytváří upozornění ani dávkové rozhodnutí.


<a id="symbol-550eceda3de5719e"></a>

### `calibration_summary`

Identita `SYMBOL-550eceda3de5719e`.

```python
calibration_summary(labels: np.ndarray, probabilities: np.ndarray, *, bins: int=10) -> dict[str, object]
```

Z validních binárních cílů a konečných odhadů vytvoří přibližně stejně četné skupiny bez rozdělení shodných pravděpodobností. Vrátí bias, ECE, maximální chybu skupiny, Brier a tabulku.

**Účinky, chyby a čas:** Čistý výpočet; prázdné, nestejné či nejednorozměrné vstupy, nebinární cíle a nekonečná p vyvolají ValueError. Konečná p mimo [0,1] se oříznou. Počet skupin může být menší než požadavek.

**Návaznosti a ověření:** M1 i M3 kalibrační výzkum. Přesné jednotky, zaokrouhlení a referenční příklad v kartě; verze metriky je součástí výsledku.


<a id="symbol-a51aa49c0c91ac7f"></a>

### `metric_summary`

Identita `SYMBOL-a51aa49c0c91ac7f`.

```python
metric_summary(labels: np.ndarray, probabilities: np.ndarray, subjects: np.ndarray) -> dict[str, object]
```

Vrátí počty, prevalenci, společné AP a ROC AUC, makro AP osob se dvěma třídami a úplný kalibrační souhrn.

**Účinky, chyby a čas:** Čistý výpočet; obecné validační chyby či varování knihoven propouští. Cíle nejprve převádí na uint8; sama tato funkce nemá stejně přísný vstupní guard jako calibration_summary. Prázdný seznam způsobilých osob může vést k NaN makro průměru.

**Návaznosti a ověření:** M1 srovnání. positive_subject_count vynechává také osoby se samými pozitivními cíli; název neznamená každou osobu s alespoň jedním L2.


<a id="symbol-abd1a167ce8e5384"></a>

### `paired_subject_bootstrap_auprc`

Identita `SYMBOL-abd1a167ce8e5384`.

```python
paired_subject_bootstrap_auprc(*, labels: np.ndarray, candidate: np.ndarray, baselines: Mapping[str, np.ndarray], subjects: np.ndarray, replicates: int=BOOTSTRAP_REPLICATES, seed: int=BOOTSTRAP_SEED) -> dict[str, dict[str, float | int]]
```

Po osobách s pozitivními i negativními cíli spočte párové rozdíly AP kandidáta a každé baseline; losuje osoby s vracením a vrátí průměr a 95% interval rozdílu.

**Účinky, chyby a čas:** Čistý výpočet s lokálním NumPy RNG, výchozí 4 000 replikací a seed 20260720. Při méně než dvou způsobilých osobách vrátí {}. Obecné nesoulady nebo neplatný počet replikací nemají vlastní ochranu.

**Návaznosti a ověření:** M1 brány porovnávají dolní mez absolutního makro AP rozdílu. Nejde o procentní relativní zlepšení ani bootstrap jednotlivých oken.


## `backend/services/model_c_risk_v2.py` — celý modul


<a id="symbol-0f7068211eab89e6"></a>

### `_long_history_features`

Identita `SYMBOL-0f7068211eab89e6`.

```python
_long_history_features(*, decision_at_ns: int, cgm_times_ns: np.ndarray, cgm_values_mmol: np.ndarray, window_minutes: int) -> tuple[float, ...]
```

Vybere historii do okamžiku rozhodnutí za zadané minuty. Při alespoň třech bodech, rozpětí >=75 % okna a mezeře <=10 min vrátí sklon, průměr, SD, rozsah, změnu, počet, mezeru a dostupnost.

**Účinky, chyby a čas:** Čistý výpočet. Nedostatek vrací jako sedm NaN a příznak 0; platný výsledek končí 1. Předpokládá seřazené předem vyčištěné hodnoty.

**Návaznosti a ověření:** M1-v2 volá pro 60 a 120 min. Chybějící delší historie nevyřadí základní příklad; doplní ji trénovací imputace.


<a id="symbol-7eccad7f4d98f3ae"></a>

### `_recent_insulin_units`

Identita `SYMBOL-7eccad7f4d98f3ae`.

```python
_recent_insulin_units(*, decision_at_ns: int, dose_times_ns: np.ndarray, dose_amounts: np.ndarray, window_minutes: int) -> float
```

Sečte skutečné U v intervalu ostře po t−window a ostře před t.

**Účinky, chyby a čas:** Čistý výpočet nad seřazenými dávkami, bez kontroly dobové dostupnosti a pokrytí.

**Návaznosti a ověření:** Tři rozšířené příznaky za 30, 60 a 120 min. Aktuální dávka je jinde, proto ji tento součet vynechá.


<a id="symbol-a9d50c0e31ec8882"></a>

### `_projected_iob_30m_no_future`

Identita `SYMBOL-a9d50c0e31ec8882`.

```python
_projected_iob_30m_no_future(*, decision_at_ns: int, dose_times_ns: np.ndarray, dose_amounts: np.ndarray) -> float
```

Promítne známé fyzické dávky do t+30 min, zahrne aktuální dávku, vyloučí všechny pozdější a použije globální novorapid křivku.

**Účinky, chyby a čas:** Čistý výpočet; prázdná relevantní historie dává 0. Nemá vstup s časem dostupnosti ani budoucí skutečnou dávkou.

**Návaznosti a ověření:** Příznak projektovaného IOB a jeho poklesu; není předpokladem, že uživatel za 30 min další dávku opravdu nepodá.


<a id="symbol-a46a49fd0ab770ac"></a>

### `build_subject_risk_dataset_v2`

Identita `SYMBOL-a46a49fd0ab770ac`.

```python
build_subject_risk_dataset_v2(*, subject_id: str, times_ns: np.ndarray, cgm_values_mgdl: np.ndarray, dose_amounts: np.ndarray) -> SubjectRiskDataset
```

Zavolá základní builder, zachová jeho příklady a připojí 29 delších CGM a inzulinových příznaků v pevném pořadí.

**Účinky, chyby a čas:** Bez DB a souborů. Prázdnou matici vrátí jako 0×51. Nesoulad konečné šířky vyvolá RuntimeError; NaN delší historie jsou zamýšlené. Počty a cíle přebírá beze změny.

**Návaznosti a ověření:** M1-v2, M2/M3 a potvrzovací skripty používají společný builder. Jejich samostatné pojistky verze cíle zůstávají nutné.


<a id="symbol-58685854968c366d"></a>

### `fit_fold_models_v2`

Identita `SYMBOL-58685854968c366d`.

```python
fit_fold_models_v2(fit_features: np.ndarray, fit_labels: np.ndarray, calibration_features: np.ndarray, calibration_labels: np.ndarray) -> dict[str, object]
```

Fit částí naučí hlavní logistickou pipeline s mediánovou imputací, standardizací a L2 regresí nad 51 sloupci. Sekundární LightGBM použije stejnou matici; oba dostanou oddělený logistický kalibrátor.

**Účinky, chyby a čas:** Učení v paměti, bez artefaktového zápisu. Zachová prázdné příznaky pomocí keep_empty_features. Chyby tříd a knihoven propouští. Vrací také koeficienty standardizované logistické regrese.

**Návaznosti a ověření:** M1-v2 výzkum a další přenosové protokoly. Koeficient je asociace na standardizované škále, nikoli účinek intervence inzulinem.


<a id="symbol-a1b93d388b929950"></a>

### `predict_fold_models_v2`

Identita `SYMBOL-a1b93d388b929950`.

```python
predict_fold_models_v2(models: Mapping[str, object], features: np.ndarray) -> dict[str, np.ndarray]
```

Vrátí čtyři pole: prevalenci fit části, tabulkovou baseline pravidla a kalibrované pravděpodobnosti hlavní logistiky a sekundárního LightGBM.

**Účinky, chyby a čas:** Bez učení a I/O; hlavní pipeline doplní chybějící hodnoty výhradně naučenou transformací. Chyby nekompatibilní šířky nebo chybějících modelů propouští.

**Návaznosti a ověření:** Výzkumné hodnocení rizika na validaci či externí kohortě; funkce nerozhoduje o serving_approved.
