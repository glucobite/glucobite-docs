# Model B: úplná reference timing a simulátorových helperů

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/model-b-timing.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 102 syntetických kontrol původních těl s umělými poli a výsledkovými mapami. Ověřen byl i otisk zmrazené timing specifikace. Skutečné kohorty, fyziologický engine simglucose, trénink a klinická validace se nespouštěly. Další souvislosti: [dávkový simulátor](../../medicina/model-b-simulator.md).


## `backend/services/model_b_timing.py` — celý modul


<a id="symbol-f1656b9f163b8d98"></a>

### `TimingEpisode`

Identita `SYMBOL-f1656b9f163b8d98`.

```python
TimingEpisode()
```

Neměnná karta vybraného jídla a dávky: identita, nanosekundové časy, offset/pásmo, sacharidy/vrstva, dávka, CGM a budoucí výsledky.

**Účinky, chyby a čas:** Bez I/O a vlastní validace. Pole postmeal_hypo_l1/l2 jsou logické události, TIR a hyperglykémie procenta bodů.

**Návaznosti a ověření:** Výstup stavby timing epizody. Není kauzálním důkazem pro jiný čas dávky.


<a id="symbol-4346ee4cfbfcdb91"></a>

### `TimingSubjectResult`

Identita `SYMBOL-4346ee4cfbfcdb91`.

```python
TimingSubjectResult()
```

Neměnný obal epizod jedné osoby a šesti počtů kandidátů či důvodů vyřazení.

**Účinky, chyby a čas:** Bez I/O. Počty se vztahují k postupným branám, nelze je zaměnit za počet nezávislých osob.

**Návaznosti a ověření:** Umožňuje reportovat ztráty dat při vytváření epizod bez skrývání neúspěšných kandidátů.


<a id="symbol-1029d1f37de67b0b4"></a>

### `timing_band`

Identita `SYMBOL-1029d1f37de67b0b4`.

```python
timing_band(timing_minutes: float) -> str
```

Zařadí konečný rozdíl čas dávky minus čas jídla do čtyř pásem s hranami −15, 0 a +15 min.

**Účinky, chyby a čas:** Čisté; NaN a nekonečno ValueError. Samotná funkce neomezuje párovací okno −45 až +60 min.

**Návaznosti a ověření:** Referenční at_or_post_0_to_15m zahrnuje obě hrany 0 a 15. Přesné nerovnosti uvádí timing kapitola.


<a id="symbol-d34c70d605128380"></a>

### `carbs_stratum`

Identita `SYMBOL-d34c70d605128380`.

```python
carbs_stratum(carbs_g: float) -> str
```

Zařadí konečné sacharidy alespoň 10 g do 10 až pod 30, 30 až 60 včetně nebo nad 60.

**Účinky, chyby a čas:** Čisté; neplatné množství ValueError.

**Návaznosti a ověření:** Deskriptivní vrstvy podle sacharidů nenahrazují skutečně měřený tuk nebo protein.


<a id="symbol-54b7d47b899c65d7"></a>

### `_deduplicate_grid`

Identita `SYMBOL-54b7d47b899c65d7`.

```python
_deduplicate_grid(*, times_ns: np.ndarray, cgm_values_mgdl: np.ndarray, carbs_g: np.ndarray, bolus_units: np.ndarray) -> tuple[np.ndarray, np.ndarray, np.ndarray, np.ndarray]
```

Ověří délky, stabilně seřadí časy a sloučí duplicity: poslední konečné CGM, součet kladných konečných sacharidů a bolusů.

**Účinky, chyby a čas:** Čistý výpočet polí; nestejné délky ValueError. Neověřuje fyziologické meze CGM ani samostatný čas dostupnosti.

**Návaznosti a ověření:** První krok epizod, před shlukováním sacharidů; pořadí shodných časů rozhoduje o CGM.


<a id="symbol-33ec57afd975bdce"></a>

### `_carb_clusters`

Identita `SYMBOL-33ec57afd975bdce`.

```python
_carb_clusters(times_ns: np.ndarray, carbs_g: np.ndarray) -> list[tuple[int, int, float]]
```

Spojuje kladné sacharidové body s postupnými mezerami nejvýše 30 min; vrací první čas a součet gramů každého shluku.

**Účinky, chyby a čas:** Čisté, očekává časově seřazené pole. Řetěz může celkově přesáhnout 30 min.

**Návaznosti a ověření:** Další jídlo se určuje ze všech shluků, i z těch pod následným minimem 10 g.


<a id="symbol-31ac26b61b5dc6a4"></a>

### `_has_sustained_low`

Identita `SYMBOL-31ac26b61b5dc6a4`.

```python
_has_sustained_low(*, times_ns: np.ndarray, values_mmol: np.ndarray, threshold: float) -> bool
```

Hledá konečné hodnoty ostře pod prahem s mezerami nejvýše 10 min a trváním alespoň 15 min od prvního do posledního nízkého bodu.

**Účinky, chyby a čas:** Čisté; normální/nekonečný bod řadu resetuje, velká mezera zahájí novou. Samo netřídí a nevaliduje délky polí.

**Návaznosti a ověření:** L1/L2 timing outcome v okně 0 až 240 min. Nízká řada smí začít přímo při jídle.


<a id="symbol-effb952688de971e"></a>

### `_outcome`

Identita `SYMBOL-effb952688de971e`.

```python
_outcome(*, times_ns: np.ndarray, cgm_values_mgdl: np.ndarray, meal_at_ns: int) -> tuple[float, float, bool, bool, int] | None
```

Z CGM spočte TIR a hyperglykémii v +60 až +240 min a nízké události v 0 až +240 min.

**Účinky, chyby a čas:** Čisté; po odstranění nekonečných hodnot vyžaduje alespoň 29 hlavních bodů a všechny krajní/vnitřní mezery nejvýše 10 min; jinak None. Převádí mg/dl dělením 18.

**Návaznosti a ověření:** Nevytváří interpolaci a nepočítá časově vážený TIR. Počet výsledných hlavních bodů vrací s metrikami.


<a id="symbol-2123fee6e1b15cff"></a>

### `build_subject_timing_episodes`

Identita `SYMBOL-2123fee6e1b15cff`.

```python
build_subject_timing_episodes(*, subject_id: str, times_ns: np.ndarray, cgm_values_mgdl: np.ndarray, carbs_g: np.ndarray, bolus_units: np.ndarray) -> TimingSubjectResult
```

Po sjednocení a shlukování vybere jídla alespoň 10 g bez dalšího jídla do 240 min, přiřadí největší bolus alespoň 0,5 U v −45 až +60 min a vyhodnotí outcome.

**Účinky, chyby a čas:** Čisté; chyby vstupních polí propouští. Předjídelní CGM nemá maximální stáří; pozdější bolusy se spočtou, automaticky epizodu nevyloučí.

**Návaznosti a ověření:** Veřejné pozorovací timing reporty. Vrací epizody a důvody ztrát, nikoli uživatelské dávkové doporučení.


<a id="symbol-363458f0a1b44788"></a>

### `build_subject_timing_episodes.lambda#1`

Identita `SYMBOL-363458f0a1b44788`.

```python
lambda position
```

Klíč pro min řadí podle záporné velikosti dávky, absolutní vzdálenosti od jídla a času.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Největší dávka vítězí nad nejbližší; úplnou shodu rozhodne dřívější čas.


<a id="symbol-1ef28fc93c245bb4"></a>

### `episode_dict`

Identita `SYMBOL-1ef28fc93c245bb4`.

```python
episode_dict(episode: TimingEpisode) -> dict[str, object]
```

Převede dataclass epizodu na slovník a NumPy skaláry na odpovídající Python skaláry přes item().

**Účinky, chyby a čas:** Čisté, žádný souborový export. NaN se tím neodstraňuje.

**Návaznosti a ověření:** Příprava řádku pro report a souhrnné funkce.


<a id="symbol-372c02eaedd98f63"></a>

### `summarize_timing_bands`

Identita `SYMBOL-372c02eaedd98f63`.

```python
summarize_timing_bands(episodes: Sequence[Mapping[str, object]]) -> dict[str, dict[str, object]]
```

Pro každé pevné pásmo vrátí počty a epizodově vážené průměry offsetu, TIR, hyperglykémie a procento epizod s L1/L2.

**Účinky, chyby a čas:** Čisté, prázdná pásma mají None místo průměrů. Očekává potřebné klíče a nedoplňuje validaci konečnosti vstupních outcome.

**Návaznosti a ověření:** Deskriptivní souhrn; odlišné vážení od porovnání s referencí po osobách.


<a id="symbol-1d10223bbc289c141"></a>

### `within_subject_band_difference`

Identita `SYMBOL-1d10223bbc289c141`.

```python
within_subject_band_difference(episodes: Sequence[Mapping[str, object]], *, band: str, outcome_key: str, seed: int=BOOTSTRAP_SEED, replicates: int=BOOTSTRAP_REPLICATES) -> dict[str, object]
```

Pro osoby s oběma pásmy spočte rozdíl jejich průměrů a potom průměr osob s percentilovým bootstrap intervalem.

**Účinky, chyby a čas:** Čisté; bez párovaných osob chybějící odhad a počet 0. Jedna osoba je dovolena. Výchozí 5000 opakování a seed 20260720; neověřuje všechny vstupní typy nebo počet replikací.

**Návaznosti a ověření:** Veřejné pozorovací srovnání proti pásmu 0 až +15 min. Bootstrap vybírá osoby, nikoli jednotlivá jídla.


<a id="symbol-67cbc3f76a30b95e"></a>

### `patient_paired_timing_difference`

Identita `SYMBOL-67cbc3f76a30b95e`.

```python
patient_paired_timing_difference(rows: Sequence[Mapping[str, object]], *, timing_minutes: int, outcome_key: str, reference_minutes: int=0, seed: int=BOOTSTRAP_SEED, replicates: int=BOOTSTRAP_REPLICATES) -> dict[str, object]
```

Páruje alternativní timing řádky podle episode_id, rozdíly průměruje po pacientovi a provede bootstrap pacientských průměrů.

**Účinky, chyby a čas:** Čisté; bez kompletní dvojice ValueError. Duplicita stejného času přepíše řádek, identita napříč párem se neověřuje. episode_count zahrnuje i neúplné skupiny; jedna osoba může stačit.

**Návaznosti a ověření:** Simulátorové srovnání −30 nebo −15 proti 0; nezaměňovat počet všech skupin s počtem párovaných pokusů.


## `backend/services/model_b_simulator.py` — celý modul


<a id="symbol-0d220c09ea74bf2a"></a>

### `ScenarioSpec`

Identita `SYMBOL-0d220c09ea74bf2a`.

```python
ScenarioSpec()
```

Neměnný popis jednoho virtuálního stavu: cílové jídlo, sacharidy a případné předchozí jídlo s faktorem dávky.

**Účinky, chyby a čas:** Bez I/O a vlastní validace. Deklarace nevynucuje skutečné kroky fyziologického enginu.

**Návaznosti a ověření:** Čtyři scénáře sdílené dávkovými a timing pokusy.


<a id="symbol-5e735bac6adaf09b"></a>

### `ScenarioSpec.start_at`

Identita `SYMBOL-5e735bac6adaf09b`.

```python
start_at(self) -> datetime
```

Vrátí cílový čas minus 480 min.

**Účinky, chyby a čas:** Čistá vlastnost.

**Návaznosti a ověření:** Začátek osmihodinového rozběhu scénáře.


<a id="symbol-6ddbf9ccaedc43e6"></a>

### `ScenarioSpec.prior_at`

Identita `SYMBOL-6ddbf9ccaedc43e6`.

```python
prior_at(self) -> datetime | None
```

Vrátí cílový čas minus prior_minutes, nebo None při absenci předchozího jídla.

**Účinky, chyby a čas:** Čistá vlastnost, nevaliduje kladnost offsetu.

**Návaznosti a ověření:** Orchestrátor použije pro předchozí sacharidy a dávku.


<a id="symbol-5eba7f59f127be8d"></a>

### `patient_names`

Identita `SYMBOL-5eba7f59f127be8d`.

```python
patient_names() -> tuple[str, ...]
```

Vytvoří 30 identit adolescent/adult/child, každá #001 až #010.

**Účinky, chyby a čas:** Čisté, pevné pořadí.

**Návaznosti a ověření:** Jediný katalog, pro který role odpovídají plánovaným velikostem 18/6/6.


<a id="symbol-608766dfb5644384"></a>

### `subject_role`

Identita `SYMBOL-608766dfb5644384`.

```python
subject_role(patient_name: str) -> str
```

Z číselné přípony přidělí train do 6, tune do 8 a confirm nad 8.

**Účinky, chyby a čas:** Čisté; chybějící/nečíselná přípona může chybovat. Neověřuje katalog, prefix ani kladnost čísla.

**Návaznosti a ověření:** Deterministická role nezávisí na outcome; pro cizí jméno není důkazem platného virtuálního pacienta.


<a id="symbol-d52676aa95ce437b"></a>

### `scenario_specs`

Identita `SYMBOL-d52676aa95ce437b`.

```python
scenario_specs() -> tuple[ScenarioSpec, ...]
```

Vrátí čtyři pevné scénáře s ranním, poledním, večerním a nočním jídlem a různou předchozí dávkou.

**Účinky, chyby a čas:** Čisté, časy jsou UTC v lednu 2026. Následující čtyři hodiny bez další akce musí zajistit orchestrátor.

**Návaznosti a ověření:** Přesné gramy, časy a faktory jsou v simulátorové kapitole; nejde o skutečné záznamy uživatele.


<a id="symbol-19ad2c7650479b5f"></a>

### `deterministic_seed`

Identita `SYMBOL-19ad2c7650479b5f`.

```python
deterministic_seed(patient_name: str, scenario_id: str) -> int
```

Převede prvních osm hex znaků SHA verze, identity pacienta a scénáře na celé číslo.

**Účinky, chyby a čas:** Čisté, reprodukovatelné pro stejný řetězec.

**Návaznosti a ověření:** Seed virtuálního pokusu; nejedná se o kryptografické utajení identity.


<a id="symbol-3c371121022e84dfa"></a>

### `calculator_like_rule_dose`

Identita `SYMBOL-3c371121022e84dfa`.

```python
calculator_like_rule_dose(*, carbs_g: float, cgm_mgdl: float, slope_mmol_per_min: float, causal_iob_units: float, icr_g_per_unit: float, isf_mgdl_per_unit: float, target_mgdl: float=110.0) -> float
```

Sestaví výzkumnou sacharidovou dávku, korekci s omezením při klesání, odečet IOB a trend ±0,5 U; výsledek omezí a zaokrouhlí.

**Účinky, chyby a čas:** Čisté; šest hlavních hodnot musí být konečných a carbs/ICR/ISF kladné, jinak ValueError. Pod 70 mg/dl nebo při nekladném součtu vrací 0. Cíl samostatně nevaliduje.

**Návaznosti a ověření:** Srovnávací pravidlo simulátoru. Horní mez min(2×sacharidová dávka,25) předchází dolní mezi 0,5 U; není dokladem parity s produkčním kalkulátorem.


<a id="symbol-dba101a18eef25ed"></a>

### `model_feature_vector`

Identita `SYMBOL-dba101a18eef25ed`.

```python
model_feature_vector(*, carbs_g: float, causal_iob_units: float, cgm_values: Sequence[float], at: datetime) -> tuple[float, ...]
```

Spojí carbs, IOB, 18 CGM příznaků a sinus/kosinus času do 22 čísel.

**Účinky, chyby a čas:** Čisté; nesprávná délka nebo nekonečnost ValueError. Použije hodinu/minutu předaného datetime bez změny pásma a bez sekund.

**Návaznosti a ověření:** Vstup simulátorového učení; skutečný místní čas musí připravit volající.


<a id="symbol-ddea404f0cdfae98"></a>

### `nearest_policy_factor`

Identita `SYMBOL-ddea404f0cdfae98`.

```python
nearest_policy_factor(value: float) -> float
```

Vybere katalogový faktor nejbližší spojitému vstupu.

**Účinky, chyby a čas:** Čisté; při stejné vzdálenosti menší faktor, samostatná konečnost není validována.

**Návaznosti a ověření:** Převod predikce na sedm zmrazených dávkových větví, bez faktoru 4.


<a id="symbol-7497149f19e74a8f"></a>

### `nearest_policy_factor.lambda#1`

Identita `SYMBOL-7497149f19e74a8f`.

```python
lambda factor
```

Klíč tvoří absolutní vzdálenost faktoru od hodnoty a samotný faktor.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Určuje nižší faktor při shodné vzdálenosti.


<a id="symbol-30e2c8db25c55cbf"></a>

### `choose_safe_oracle_factor`

Identita `SYMBOL-30e2c8db25c55cbf`.

```python
choose_safe_oracle_factor(candidates: Mapping[float, Mapping[str, object]]) -> float
```

Vyžádá všech sedm faktorů, preferuje větve bez L1/L2 a vybere nejlepší lexikograficky řazený outcome.

**Účinky, chyby a čas:** Čisté; chybějící faktor ValueError, chybějící pole může KeyError. Jsou-li všechny větve rizikové, přesto vybere jednu; stresový faktor nepoužije.

**Návaznosti a ověření:** Budoucí simulátorové outcomes tvoří trénovací cíl, nikoli dostupný online příznak či klinické doporučení.


<a id="symbol-ad3fa25f66a33e8a"></a>

### `choose_safe_oracle_factor.lambda#1`

Identita `SYMBOL-ad3fa25f66a33e8a`.

```python
lambda item
```

Prioritami jsou bez L2, bez L1, vyšší TIR, vyšší minimum CGM, blíže faktoru 1 a menší faktor.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Úplné pravidlo výběru při shodách, platí i ve fallbacku mezi rizikovými větvemi.


<a id="symbol-ef8a03c04487ebf5"></a>

### `policy_outcome`

Identita `SYMBOL-ef8a03c04487ebf5`.

```python
policy_outcome(episode: Mapping[str, object], factor: float) -> Mapping[str, object]
```

Vyhledá výsledek faktoru pod textovým klíčem se dvěma desetinnými místy.

**Účinky, chyby a čas:** Čisté; chybějící mapa/klíč KeyError, nesprávný typ výsledku TypeError. Neomezuje faktor na katalog.

**Návaznosti a ověření:** Sdílené čtení pravidlové, vybrané i případné zátěžové větve.


<a id="symbol-cfaa5a7f6ae395d5"></a>

### `patient_block_bootstrap`

Identita `SYMBOL-cfaa5a7f6ae395d5`.

```python
patient_block_bootstrap(paired_rows: Sequence[Mapping[str, object]], *, value_key: str, seed: int=BOOTSTRAP_SEED, replicates: int=BOOTSTRAP_REPLICATES) -> dict[str, float]
```

Zprůměruje hodnoty uvnitř pacienta a resampluje pacientské průměry pro bodový odhad a 95% percentilový interval.

**Účinky, chyby a čas:** Čisté; méně než dvě osoby ValueError. Výchozí 5000 opakování se seedem 20260718, výsledky zaokrouhluje na šest míst.

**Návaznosti a ověření:** Každý pacient má stejnou konečnou váhu bez ohledu na počet jídel; vstupem mají být správně spárované rozdíly.


<a id="symbol-8af9503059e4ae71"></a>

### `paired_policy_rows`

Identita `SYMBOL-8af9503059e4ae71`.

```python
paired_policy_rows(episodes: Sequence[Mapping[str, object]], chosen_factors: Mapping[str, float]) -> list[dict[str, object]]
```

Pro každou epizodu odečte outcome faktoru 1 od outcome při zvoleném faktoru.

**Účinky, chyby a čas:** Čisté; chybějící výběr nebo větev propouští jako chybu. TIR je rozdíl procentních bodů, L1/L2 rozdíl bool×100.

**Návaznosti a ověření:** Řádky pro pacientský bootstrap; neprovádí samo rozdělení train/tune/confirm.


<a id="symbol-1025580c6089b9ef5"></a>

### `evaluate_preclinical_gate`

Identita `SYMBOL-1025580c6089b9ef5`.

```python
evaluate_preclinical_gate(*, tir_ci: Mapping[str, float], l1_ci: Mapping[str, float], l2_ci: Mapping[str, float], confirm_subject_count: int, confirm_episode_count: int, stress_l2_episode_count: int) -> dict[str, object]
```

Vyhodnotí šest společných bran podpory, zlepšení TIR, L1/L2 a negativní zátěžové kontroly.

**Účinky, chyby a čas:** Čisté; pouze porovnává dodané počty/hranice intervalů, neověřuje jejich původ. Clinical a serving jsou vždy False.

**Návaznosti a ověření:** Kladný verdikt PROMISING_PRECLINICAL_APPROACH zůstává předklinickým výsledkem, nic nepublikuje ani neaktivuje.
