# Model B M1: úplná reference observačního srovnání

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-m1.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 47 syntetických kontrol včetně skutečných malých NumPy regresí, train-only parametrů kalkulačky, foldů a současné podpůrné brány. Hlavní kohortní běh a renderer byly přečteny, skutečné osobní/public datasety ani modelové vydání se nespouštěly.


## `backend/scripts/model_b_m1_baseline_backtest.py` — celý modul


<a id="symbol-0a5ea418659acd16"></a>

### `_sha`

Identita `SYMBOL-0a5ea418659acd16`.

```python
_sha(payload: bytes) -> str
```

Vrátí SHA dodaných bajtů s prefixem sha256:.

**Účinky, chyby a čas:** Čisté, bez čtení souboru.

**Návaznosti a ověření:** Otisky serializovaných reportů, splitu a manifestu.


<a id="symbol-e604d80014d04615"></a>

### `_file_sha`

Identita `SYMBOL-e604d80014d04615`.

```python
_file_sha(path: Path) -> str
```

Převezme skutečný souborový hash z public_data.sha256_file a přidá prefix.

**Účinky, chyby a čas:** Čtení souboru; chybějící/nečitelný vstup propouští jako chybu.

**Návaznosti a ověření:** Manifest M1 požaduje také pevný F1 soubor, i když jeho výsledky již nevstupují do aktuální brány.


<a id="symbol-5acaf8d284b960d3"></a>

### `_time_features`

Identita `SYMBOL-5acaf8d284b960d3`.

```python
_time_features(value) -> tuple[float, float]
```

Vrátí sinus/kosinus denního úhlu z hodiny až mikrosekundy předaného času.

**Účinky, chyby a čas:** Čisté; nepřevádí pásmo. U běžných UTC epizod tak používá UTC hodinu.

**Návaznosti a ověření:** Dvě ze sedmi základních vstupních hodnot; odlišné od výběru readiness podle místního dne.


<a id="symbol-bd2776f6d4929bdc"></a>

### `_block_id`

Identita `SYMBOL-bd2776f6d4929bdc`.

```python
_block_id(row: Mapping) -> str
```

Spojí zdroj, osobu a čtyřhodinový epochový koš z celých sekund rozhodnutí.

**Účinky, chyby a čas:** Čisté, nevypočítává překryv skutečných feature/outcome oken.

**Návaznosti a ověření:** Bloky pro metrický bootstrap. Nejsou totožné s propojenými nezávislými bloky podpůrné brány.


<a id="symbol-c53e0a19c44d5ab6"></a>

### `_row_from_variant`

Identita `SYMBOL-c53e0a19c44d5ab6`.

```python
_row_from_variant(item, *, context_snapshot=None) -> dict
```

Převede epizodu na numerický řádek se základním stavem, skutečnou dávkou/TIR, časem a volitelnými 19 kontextovými hodnotami.

**Účinky, chyby a čas:** Čisté; chybějící TIR ValueError, jiné chybějící číselné vstupy mohou TypeError. Bez kontextu NaN, block_id zatím None. Znaménko času je jídlo minus dávka.

**Návaznosti a ověření:** Hlavní průchod vybírá před voláním jen přijaté segmentované epizody; helper sám accepted_for_exploration nekontroluje.


<a id="symbol-5503245b23bbd992"></a>

### `_base_behavior_vector`

Identita `SYMBOL-5503245b23bbd992`.

```python
_base_behavior_vector(row: Mapping) -> list[float]
```

Vrátí sedm hodnot v pořadí carbs, IOB, CGM, sklon, sinus, kosinus a přesný příznak personal.

**Účinky, chyby a čas:** Čisté, chybějící klíč KeyError.

**Návaznosti a ověření:** Společný základ napodobení akce i predikce pozorovaného outcome.


<a id="symbol-48f1a9112842e075"></a>

### `_behavior_vector`

Identita `SYMBOL-48f1a9112842e075`.

```python
_behavior_vector(row: Mapping) -> list[float]
```

Ke společnému základu připojí všechny context_values.

**Účinky, chyby a čas:** Čisté, předpokládá správnou délku kontextu.

**Návaznosti a ověření:** Běžně 26 příznaků pro behavior clone; časový odstup jídla sem nevstupuje.


<a id="symbol-a5019cf479df09d0"></a>

### `_outcome_core_vector`

Identita `SYMBOL-a5019cf479df09d0`.

```python
_outcome_core_vector(row: Mapping, rule_dose: float) -> list[float]
```

K sedmi základním hodnotám přidá skutečnou dávku a předanou dávku komparátoru.

**Účinky, chyby a čas:** Čisté, běžně devět čísel.

**Návaznosti a ověření:** Model vysvětluje TIR pozorovaný při skutečné akci, netvoří výsledek jiné dávky.


<a id="symbol-13f6a0c90ec90e11"></a>

### `_outcome_context_vector`

Identita `SYMBOL-13f6a0c90ec90e11`.

```python
_outcome_context_vector(row: Mapping, rule_dose: float) -> list[float]
```

Ke core přidá pozorovaný odstup jídla od dávky a 19 kontextových hodnot.

**Účinky, chyby a čas:** Čisté, běžně 29 příznaků.

**Návaznosti a ověření:** Rozšířený outcome model se porovnává s core na stejném pozorovaném cíli.


<a id="symbol-486da67465f39351"></a>

### `_rule_predictions`

Identita `SYMBOL-486da67465f39351`.

```python
_rule_predictions(rows: Sequence[Mapping], parameters: Mapping[str, float]) -> np.ndarray
```

Pro všechny řádky vyhodnotí výzkumnou kalkulačku s ICR/ISF předaného foldu a vrátí NumPy pole.

**Účinky, chyby a čas:** Čisté; validace/abstence kalkulačky se uplatní pro každý řádek. Parametry sám neodhaduje.

**Návaznosti a ověření:** Komparátor akce i další vstup outcome modelů, s parametry odvozenými pouze z train části.


<a id="symbol-bc50670d3d9bda56"></a>

### `_fit_predict_fold`

Identita `SYMBOL-bc50670d3d9bda56`.

```python
_fit_predict_fold(train: Sequence[Mapping], validation: Sequence[Mapping]) -> list[dict]
```

Na train vybere ICR/ISF a naučí tři ridge modely, potom predikuje validation a ořízne dávku/TIR.

**Účinky, chyby a čas:** Paměťové učení, žádný modelový soubor. Prázdný/nekonzistentní vstup propouští chyby nižších helperů. Dávka se ořízne na 0–25, TIR na 0–100.

**Návaznosti a ověření:** Skutečné malé NumPy fits ověřeny: validační dávka/TIR se neúčastní fitu parametrů. Vrací řádky, čtyři predikce a parametry kalkulačky.


<a id="symbol-d8b1a5872ec9ce67"></a>

### `_public_predictions`

Identita `SYMBOL-d8b1a5872ec9ce67`.

```python
_public_predictions(rows: Sequence[Mapping]) -> tuple[list[dict], list[dict]]
```

Rozdělí veřejné osoby do deterministických hashových foldů, každý neprázdný fold validuje proti ostatním.

**Účinky, chyby a čas:** Paměťové učení. Fold bez train/validation přeskočí; průnik identit vyvolá RuntimeError. Vrací predikce a početní manifest.

**Návaznosti a ověření:** Oddělení osob se týká vnitřní vývojové validace; původní sealed kohorta do tohoto vstupu nemá přijít.


<a id="symbol-cd211dfe82936fb4"></a>

### `_personal_predictions`

Identita `SYMBOL-cd211dfe82936fb4`.

```python
_personal_predictions(personal: Sequence[Mapping], public: Sequence[Mapping]) -> tuple[list[dict], list[dict]]
```

Rozdělí chronologické osobní řádky na počáteční čtvrtinu a tři validační části; učí z veřejných dat a osobní historie ostře před 540min embargem.

**Účinky, chyby a čas:** Paměťové učení; prázdné části nebo prázdný trénink přeskočí, porušení časové kontroly RuntimeError. Manifest připouští dřívější stejného člověka.

**Návaznosti a ověření:** Není to subject-disjoint osobní test. Velikost počáteční historie závisí na N, nikoli pevně 41.


<a id="symbol-c1a1f1de9f01fe26"></a>

### `_personal_predictions.lambda#1`

Identita `SYMBOL-c1a1f1de9f01fe26`.

```python
lambda row
```

Klíč decision_at a action_id.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní časové pořadí před čtvrtinovým rozdělením.


<a id="symbol-4089851f741de79e"></a>

### `_metrics`

Identita `SYMBOL-4089851f741de79e`.

```python
_metrics(predictions: Sequence[Mapping]) -> dict
```

Vyhodnotí párované relativní zlepšení MAE behavior proti kalkulačce a context outcome proti core.

**Účinky, chyby a čas:** Čisté statistické výpočty; 4000 bootstrapů, druhý má seed 20260721. Prázdné predikce dávají None metriky podle helperu.

**Návaznosti a ověření:** Bloky jsou dodané block_id z pevných čtyřhodinových košů; výsledek není klinická účinnost dávky.


<a id="symbol-d224523a4f8037ad"></a>

### `_current_support`

Identita `SYMBOL-d224523a4f8037ad`.

```python
_current_support(variants: Mapping) -> dict
```

Ze současných osobních a veřejných VariantEpisode spočte kombinovanou podporu a počet přijatých veřejných osob.

**Účinky, chyby a čas:** Čisté, vyžaduje oba vstupní klíče. Osoby počítá jen mezi accepted_for_exploration.

**Návaznosti a ověření:** Autorita pro aktuální gate v3, bez čtení starých F1 počtů.


<a id="symbol-e1b3fb5f3fac3b54"></a>

### `_require_current_support`

Identita `SYMBOL-e1b3fb5f3fac3b54`.

```python
_require_current_support(variants: Mapping) -> tuple[dict, dict]
```

Sestaví aktuální podporu a gate; při NO_GO vyvolá RuntimeError s jejím JSON popisem.

**Účinky, chyby a čas:** Čisté, žádný fit. Kladná větev vrací podporu a gate.

**Návaznosti a ověření:** Hlavní funkce volá před kontextovými řádky a jakýmkoli modelem, takže nedostatečná aktuální data nemají nejprve projít tréninkem.


<a id="symbol-24375bc96063a1be"></a>

### `_gate`

Identita `SYMBOL-24375bc96063a1be`.

```python
_gate(current_summary: Mapping) -> dict
```

Vyhodnotí devět položek současné M1 brány: pět měřených limitů a čtyři pevné deklarace; minimum L2 nevyžaduje.

**Účinky, chyby a čas:** Čisté. Měří 300 epizod/300 bloků/15 veřejných osob/20 L1/20 rapid; chybějící veřejný počet je 0. Úplnost osobního exportu je zde True, musí ji zajistit dřívější hlavní průchod.

**Návaznosti a ověření:** Oddělená brána od M0, odpovědnost L2 je deklarována modelu C. GO dovoluje vymezený offline fit, ne serving.


<a id="symbol-8051ba2bef1b92ff"></a>

### `_report_markdown`

Identita `SYMBOL-8051ba2bef1b92ff`.

```python
_report_markdown(report: Mapping) -> str
```

Vykreslí pozorované metriky, souhrn rozdělení a interpretační meze do českého Markdown řetězce.

**Účinky, chyby a čas:** Čisté, žádný zápis. Formátování očekává číselné combined metriky; prázdné mohou TypeError. Datum a věta o 41 počátečních akcích jsou pevný text.

**Návaznosti a ověření:** Interní report potřebuje ověřit pro konkrétní běh; pevný historický počet nesmí nahrazovat aktuální split manifest.


<a id="symbol-0a44679f0036334e"></a>

### `main`

Identita `SYMBOL-0a44679f0036334e`.

```python
main() -> int
```

Ověří export, zachová development role, spočte aktuální podporu, kontext, veřejné/osobní predikce a metriky, vyhodnotí dvě CI a zapíše čtyři artefakty.

**Účinky, chyby a čas:** Čte výzkumné soubory a učí v paměti, bez produkčního zápisu a uložených vah. Zapisuje jednotlivě JSON/Markdown/split/manifest. Povinný hash pevného F1 souboru vzniká až po fitech; jeho absence běh přeruší. Vrací 0 i při vědeckém STOP po úspěšném reportu.

**Návaznosti a ověření:** Celá hlavní funkce staticky přečtena, skutečný cohort run neproveden. GO_M2 vyžaduje obě dolní CI ostře nad 0, serving vždy False, datum reportu konstantní. Volitelný kontext nemá vlastní plný source hash v tomto manifestu.
