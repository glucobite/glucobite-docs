# Model B: úplná reference makroživin, bezpečnostního auditu a v2 analýzy

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/model-b-explorace.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Společné dokumentační ověření má 100 syntetických kontrol původních těl s novými malými nutričními tabulkami a umělými CGM/bolusovými událostmi. Používá původní B kontrakt; skutečná kohorta, pacientské exporty, trénink a klinická validace se nespouštěly. [Výklad makroživin](../../medicina/model-b-makroziviny.md).


## `backend/services/model_b_macro_prior.py` — celý modul


<a id="symbol-d7dbebf1c7bc679a"></a>

### `NutritionReference`

Identita `SYMBOL-d7dbebf1c7bc679a`.

```python
NutritionReference()
```

Neměnná agregovaná reference názvu, počtu vzorků, hmotnosti, makroživin a GI/GL.

**Účinky, chyby a čas:** Bez I/O a vlastní validace. Jednotlivé mediány mohou pocházet z různých řádků.

**Návaznosti a ověření:** Loader vytváří jednu referenci na normalizovaný název; estimate_macros používá počty vzorků při vážení.


<a id="symbol-3b5c2bd0adc6b7f6"></a>

### `MacroEstimate`

Identita `SYMBOL-3b5c2bd0adc6b7f6`.

```python
MacroEstimate()
```

Neměnná karta dostupnosti odhadu, gramů, GI/GL, podobnosti, měřítka, kotev a nejvýše pěti sousedů.

**Účinky, chyby a čas:** Bez I/O. Neobsahuje vlastní čas dostupnosti ani hash zdrojových souborů, confidence není kalibrovaná pravděpodobnost.

**Návaznosti a ověření:** Výsledek statického prioru pro další výzkum; chybějící odhad není automaticky neplatná základní epizoda B.


<a id="symbol-30aaed91ddc31f71"></a>

### `NutritionInventory`

Identita `SYMBOL-30aaed91ddc31f71`.

```python
NutritionInventory()
```

Neměnné počty řádků tří nutričních tabulek a dva 99. percentily jídel.

**Účinky, chyby a čas:** Bez I/O a validace konstruktorem.

**Návaznosti a ověření:** Percentily tvoří horní limity výsledného tuku a bílkovin; prázdná platná tabulka dává nulové limity.


<a id="symbol-8da1acab28a6a1e2"></a>

### `_repair_mojibake`

Identita `SYMBOL-8da1acab28a6a1e2`.

```python
_repair_mojibake(value: str) -> str
```

Až dvakrát zkusí převést cp1252 bajty chybně dekódovaného textu do UTF-8.

**Účinky, chyby a čas:** Čisté; chyba převodu zastaví pokus a ponechá dosavadní text, nikoli chybu pro celý odhad.

**Návaznosti a ověření:** Předchází odstranění diakritiky a lokálním překladovým pravidlům.


<a id="symbol-5ca7f2b5af63c697"></a>

### `normalize_meal_name`

Identita `SYMBOL-5ca7f2b5af63c697`.

```python
normalize_meal_name(value: str) -> str
```

Opraví možné kódování, sjednotí velikost písmen a diakritiku, povolené znaky, vybrané české fráze/slova a stop slova.

**Účinky, chyby a čas:** Čisté, není obecný překladač. Pořadí frází je pevné; opakovaná slova v výsledném textu zůstávají.

**Návaznosti a ověření:** Stejná normalizace dotazu a potravinové reference. Prázdný výsledek vede na nedostupný odhad.


<a id="symbol-21e634f80051c30b"></a>

### `_float`

Identita `SYMBOL-21e634f80051c30b`.

```python
_float(value: str | None) -> float | None
```

Převede text s možnou desetinnou čárkou na konečný float; ostatní vrací None.

**Účinky, chyby a čas:** Čistý parser, odmítá NaN/inf.

**Návaznosti a ověření:** Povinné makroživiny a volitelné GI/GL v souborech.


<a id="symbol-e9acb22f36b88a8b"></a>

### `_median`

Identita `SYMBOL-e9acb22f36b88a8b`.

```python
_median(values: Iterable[float]) -> float
```

Vrátí běžný medián konečných čísel po převodu na float, nebo 0 bez hodnot.

**Účinky, chyby a čas:** Čisté; nečíselný objekt může vyvolat chybu převodu.

**Návaznosti a ověření:** Agregace hmotnosti a makroživin stejného názvu.


<a id="symbol-3dfd709277c428c3"></a>

### `_optional_positive_median`

Identita `SYMBOL-3dfd709277c428c3`.

```python
_optional_positive_median(values: Iterable[float | None]) -> float | None
```

Vrátí medián hodnot různých od None a ostře kladných, nebo None.

**Účinky, chyby a čas:** Čisté; samostatnou konečnost zde nekontroluje, standardní parser ji kontroloval dříve.

**Návaznosti a ověření:** GI/GL: nulová hodnota se nepovažuje za platný záznam pro agregaci.


<a id="symbol-87cfd0d898cdd548"></a>

### `_quantile`

Identita `SYMBOL-87cfd0d898cdd548`.

```python
_quantile(values: Sequence[float], fraction: float) -> float
```

Z konečných seřazených čísel lineárně interpoluje kvantil na indexu fraction×(n−1); bez hodnot vrací 0.

**Účinky, chyby a čas:** Čisté; fraction samostatně neomezuje na 0 až 1.

**Návaznosti a ověření:** P99 jídel pro limity tuku/bílkovin; pro 20 a 40 g vrací při .99 hodnotu 39,8 g.


<a id="symbol-673b34361cd7d346"></a>

### `load_nutrition_references`

Identita `SYMBOL-673b34361cd7d346`.

```python
load_nutrition_references(food_path: Path, meal_path: Path, component_path: Path | None=None) -> tuple[tuple[NutritionReference, ...], NutritionInventory]
```

Načte tři tabulky s oddělovačem svislá čára, z rodičovských potravin vytvoří reference, ze složek inventuru a z jídel limitní percentily.

**Účinky, chyby a čas:** Pouze čte UTF-8-sig. Souborové chyby propouští; chybějící pole často vyřadí řádek. Hustotní filtry platí pro potraviny, nikoli stejně pro složky/jídla.

**Návaznosti a ověření:** Přesná pole, meze, seskupení a rozdíly tabulek vysvětluje kapitola makroživin. Nečte pacientské CGM ani dávky.


<a id="symbol-3445bc6341f17cdb"></a>

### `_tokens`

Identita `SYMBOL-3445bc6341f17cdb`.

```python
_tokens(value: str) -> frozenset[str]
```

Vytvoří množinu slov délky alespoň tři znaky.

**Účinky, chyby a čas:** Čisté, krátká i opakovaná slova se nezapočítávají vícekrát.

**Návaznosti a ověření:** Slovní Jaccardovo skóre názvu.


<a id="symbol-282d061f151e7854"></a>

### `_ngrams`

Identita `SYMBOL-282d061f151e7854`.

```python
_ngrams(value: str) -> frozenset[str]
```

Přidá dvě mezery z obou stran a vytvoří množinu všech znakových úseků délky 3, 4 a 5.

**Účinky, chyby a čas:** Čisté, pracuje i s mezerami uvnitř názvu.

**Návaznosti a ověření:** Znaková podobnost tvoří 65 % základního skóre.


<a id="symbol-8ec86c69a4b7b932"></a>

### `_cosine_sets`

Identita `SYMBOL-8ec86c69a4b7b932`.

```python
_cosine_sets(left: frozenset[str], right: frozenset[str]) -> float
```

Vrátí velikost průniku / odmocnina součinu velikostí; při prázdné straně 0.

**Účinky, chyby a čas:** Čisté, množinová obdoba kosinové podobnosti bez počtů výskytů.

**Návaznosti a ověření:** Znakové n-gramy dotazu a reference.


<a id="symbol-3557cb7c270bcf05"></a>

### `_jaccard`

Identita `SYMBOL-3557cb7c270bcf05`.

```python
_jaccard(left: frozenset[str], right: frozenset[str]) -> float
```

Vrátí podíl velikosti průniku a sjednocení, při prázdném sjednocení 0.

**Účinky, chyby a čas:** Čisté.

**Návaznosti a ověření:** Slovní složka skóre vážená 0,35.


<a id="symbol-42798eaaff8d5399"></a>

### `_anchors`

Identita `SYMBOL-42798eaaff8d5399`.

```python
_anchors(value: str) -> tuple[str, ...]
```

Vrátí v pořadí pevného katalogu všechny kotvy obsažené jako podřetězec v názvu.

**Účinky, chyby a čas:** Čisté, nekontroluje hranice slov; meat se najde také v meatless.

**Návaznosti a ověření:** Neslučitelné neprázdné sady kotev kandidáta vyřadí; společné přidávají bonus skóre.


<a id="symbol-c8beaf80ea9de15a"></a>

### `_weighted_median`

Identita `SYMBOL-c8beaf80ea9de15a`.

```python
_weighted_median(values: Sequence[tuple[float, float]]) -> float | None
```

Seřadí hodnoty s kladnou vahou a vrátí první dosažení alespoň poloviny celkové váhy.

**Účinky, chyby a čas:** Čisté; bez kladných vah None. Při dvou shodných vahách vrací nižší hodnotu, ne jejich průměr; nevynucuje konečnost všeho.

**Návaznosti a ověření:** Samostatně agreguje tuk, protein, sacharidy, GI a GL vybraných sousedů.


<a id="symbol-01172f4110534e29"></a>

### `estimate_macros`

Identita `SYMBOL-01172f4110534e29`.

```python
estimate_macros(meal_name: str, *, personal_carbs_g: float, references: Sequence[NutritionReference], inventory: NutritionInventory, minimum_similarity: float=MINIMUM_SIMILARITY, neighbor_count: int=NEIGHBOR_COUNT) -> MacroEstimate
```

Z normalizovaného názvu vybere až 25 sousedů od skóre .28, provede vážené mediány a upraví tuk/protein podle sacharidů s limity porce a P99.

**Účinky, chyby a čas:** Čisté. Prázdný název/neexistující soused vrací nedostupnou kartu. Nevaliduje samostatně personal_carbs_g; nulové P99 mohou dostupný odhad oříznout na nulu. GI/GL se neškálují.

**Návaznosti a ověření:** Volitelný výzkumný příznak bez dávky, CGM a outcomes. Názvové confidence high/med/low není přesnost gramů.


<a id="symbol-15e96cdd61562ce9"></a>

### `estimate_macros.lambda#1`

Identita `SYMBOL-15e96cdd61562ce9`.

```python
lambda item
```

Klíč záporné skóre a normalizovaný název.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilně seřadí kandidáty před omezením jejich počtu.


<a id="symbol-ec8d36fecc55457d"></a>

### `estimate_to_dict`

Identita `SYMBOL-ec8d36fecc55457d`.

```python
estimate_to_dict(estimate: MacroEstimate) -> Mapping[str, object]
```

Převede odhad na slovník včetně seznamu kotev a map jméno/podobnost u nejvýše pěti referencí.

**Účinky, chyby a čas:** Čisté, samo nepíše JSON ani neanonymizuje název jídla.

**Návaznosti a ověření:** Podoba reportu; seznam sousedů neobsahuje všech až 25 přispěvatelů mediánu.


## `backend/services/model_b_safety_audit.py` — celý modul


<a id="symbol-0aad20e8d4200b3a"></a>

### `LowRun`

Identita `SYMBOL-0aad20e8d4200b3a`.

```python
LowRun()
```

Neměnná karta jednoho nízkého úseku s časy, délkou, minimem, počtem bodů, okolními mezerami a oříznutými hranicemi.

**Účinky, chyby a čas:** Bez I/O a vlastní validace.

**Návaznosti a ověření:** Potvrzená i krátká řada používají stejný typ; význam určuje seznam výsledného auditu.


<a id="symbol-0b0e3a1d6c2c972c"></a>

### `LowRun.boundary_truncated`

Identita `SYMBOL-0b0e3a1d6c2c972c`.

```python
boundary_truncated(self) -> bool
```

Logické OR levého a pravého hraničního příznaku.

**Účinky, chyby a čas:** Čistá vlastnost.

**Návaznosti a ověření:** Krátké oříznuté řady navíc vstupují do ambiguous_short_fragments.


<a id="symbol-5698a5543f6c7674"></a>

### `LowRunAudit`

Identita `SYMBOL-5698a5543f6c7674`.

```python
LowRunAudit()
```

Neměnný obal potvrzených řad, všech krátkých fragmentů a jejich nejasné podmnožiny.

**Účinky, chyby a čas:** Bez I/O a vlastní kontroly konzistence mezi seznamy.

**Návaznosti a ověření:** Výstup detect_low_runs, bez dávkového doporučení.


<a id="symbol-e8c12a40c5c2828e"></a>

### `_aware_utc`

Identita `SYMBOL-e8c12a40c5c2828e`.

```python
_aware_utc(value: datetime) -> datetime
```

Vyžádá skutečné časové pásmo a převede datetime na UTC.

**Účinky, chyby a čas:** Čisté; bez pásma či platného offsetu ValueError.

**Návaznosti a ověření:** Časy Python CGM a bolusů; NumPy větev má vlastní nanosekundový převod.


<a id="symbol-ea0b4a4c57992614"></a>

### `_to_utc_datetime`

Identita `SYMBOL-ea0b4a4c57992614`.

```python
_to_utc_datetime(value: np.datetime64) -> datetime
```

Převede NumPy datetime64 přes int64 nanosekundy a epochové sekundy na UTC datetime.

**Účinky, chyby a čas:** Čisté; nemá vlastní filtr NaT. Detektor jej odstraňuje dříve.

**Návaznosti a ověření:** Časy hran výsledné řady; původní místní pásmo NumPy neuchovává.


<a id="symbol-d6a3e326b9d59c53"></a>

### `detect_low_runs`

Identita `SYMBOL-d6a3e326b9d59c53`.

```python
detect_low_runs(timestamps: Sequence[datetime] | np.ndarray, values_mmol: Sequence[float] | np.ndarray, *, threshold_mmol: float=L2_THRESHOLD_MMOL, minimum_duration: timedelta=MINIMUM_L2_DURATION, maximum_gap: timedelta=DEFAULT_MAXIMUM_GAP) -> LowRunAudit
```

Odstraní neplatné body, ověří pořadí a rozdělí nízké řady podle prahu a mezer, potom délky a hraničního okolí.

**Účinky, chyby a čas:** Čisté; různé délky, sestupné časy či bezpásmový Python čas ValueError. Duplicitní časy ponechá. NaN odstraněný předem může propojit body s výslednou mezerou do 10 min.

**Návaznosti a ověření:** Výchozí L2 je pod 3,0 po alespoň 15 min; potvrzení při hranici dat zůstává potvrzením. Vlastní label nového začátku po dávce zde není.


<a id="symbol-1aec3e3010f6b62f"></a>

### `causal_iob_from_boluses`

Identita `SYMBOL-1aec3e3010f6b62f`.

```python
causal_iob_from_boluses(bolus_timestamps: Sequence[datetime], bolus_amounts: Sequence[float], at: datetime, *, insulin_subtype: str='novorapid', lookback: timedelta=IOB_LOOKBACK) -> float
```

Sečte fyzicky podané konečné kladné bolusy ostře před hodnocením a uvnitř 300minutového lookbacku s podtypovou křivkou.

**Účinky, chyby a čas:** Čisté; různé délky a neplatná časová pásma vyvolají chybu. Nečte available_at, pokrytí ani bazál. Výsledek na šest míst, globální parametry i po B7.

**Návaznosti a ověření:** Zpětný bezpečnostní audit; kladný součet není důkaz kompletního online IOB.


<a id="symbol-d102b7723003343f"></a>

### `has_prior_bolus`

Identita `SYMBOL-d102b7723003343f`.

```python
has_prior_bolus(bolus_timestamps: Sequence[datetime], at: datetime, *, horizon: timedelta=DOSE_SAFETY_HORIZON) -> bool
```

Zjistí existenci časové značky včetně levé hrany 240 min, ale ostře před hodnocením.

**Účinky, chyby a čas:** Čisté, validuje pásmo časů při vyhodnocení; částky ani dostupnost nemá jako vstup.

**Návaznosti a ověření:** Podpora vazby nízké události na minulý bolus, odlišná hrana od IOB a žádný test účinného množství.


## `backend/services/model_b_v2_analysis.py` — celý modul


<a id="symbol-90d2625e29ba038b"></a>

### `ConfounderEvent`

Identita `SYMBOL-90d2625e29ba038b`.

```python
ConfounderEvent()
```

Neměnná událost času, druhu next_meal/later_bolus a případné částky U.

**Účinky, chyby a čas:** Bez I/O a vlastní validace.

**Návaznosti a ověření:** Jednotná reprezentace pozdějších zásahů pro šest průzkumných variant.


<a id="symbol-a0cfcbe559b62a73"></a>

### `VariantEpisode`

Identita `SYMBOL-a0cfcbe559b62a73`.

```python
VariantEpisode()
```

Neměnný obal původní epizody, názvu varianty, průzkumného přijetí/důvodu, budoucího příznaku, délky a confounderů.

**Účinky, chyby a čas:** Bez I/O. Epizoda může zůstat označena confounded a přesto být přijata pro výslovnou retrospektivní variantu.

**Návaznosti a ověření:** Nezaměňovat accepted_for_exploration s čistou hlavní epizodou B.


<a id="symbol-d324e55ce5b7b3f2"></a>

### `confounder_events`

Identita `SYMBOL-d324e55ce5b7b3f2`.

```python
confounder_events(action: ObservedMealAction, subject: PublicSubject, all_meal_times: Sequence[datetime], *, until: datetime) -> tuple[ConfounderEvent, ...]
```

Sebere další jídla po původním jídle a bolusy po původní dávce do předaného konce včetně.

**Účinky, chyby a čas:** Čisté; nevaliduje částky/ingest a neodstraňuje duplicity. Časovou kompatibilitu musí zajistit vstupní datové typy.

**Návaznosti a ověření:** V2 nejprve sbírá události do +240 min i pro kratší varianty, aby zachovala audit původního okna.


<a id="symbol-f138762c045eebd5"></a>

### `confounder_events.lambda#1`

Identita `SYMBOL-f138762c045eebd5`.

```python
lambda item
```

Klíč čas, druh a množství; chybějící množství se řadí jako −1.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní pořadí při shodném čase jídla a bolusu.


<a id="symbol-90454a4f300ed04d"></a>

### `evaluate_variant`

Identita `SYMBOL-90454a4f300ed04d`.

```python
evaluate_variant(variant: str, action: ObservedMealAction, subject: PublicSubject, *, all_meal_times: Sequence[datetime], base_config: ModelBContractConfig, feature_contract: CgmDataContract, readings_by_session: Mapping[str, Sequence[ContractReading]]) -> VariantEpisode
```

Vyhodnotí jednu ze šesti variant nad původním B kontraktem: plná/kratší okna, segment, retrospektivní budoucí příznak nebo grace.

**Účinky, chyby a čas:** Čisté; neznámá varianta ValueError. Žádná výjimka neobejde episode.eligible. Segment kratší 60 min vrátí původní epizodu a samostatnou zamítnutou délku. Koncový bod v čase confounderu se zahrnuje.

**Návaznosti a ověření:** Přesná okna a meze uvádí průzkumná kapitola. Výstup není změnou zmrazeného labelu ani přípravou online příznaku z budoucnosti.


<a id="symbol-8dbcaf0589a532cc"></a>

### `_pct`

Identita `SYMBOL-8dbcaf0589a532cc`.

```python
_pct(numerator: int, denominator: int) -> float
```

Počet vydělí jmenovatelem, násobí 100 a zaokrouhlí na čtyři místa; při nule vrátí 0.

**Účinky, chyby a čas:** Čisté, vlastní kontrola nezáporných počtů není.

**Návaznosti a ověření:** Prázdné procento se musí interpretovat s podporou, ne jako prokázané nulové riziko.


<a id="symbol-a3033f98efbcf4d3"></a>

### `_summary`

Identita `SYMBOL-a3033f98efbcf4d3`.

```python
_summary(values: Sequence[float]) -> Mapping[str, float | int | None]
```

Z konečných hodnot vytvoří počet, minimum, medián, aritmetický průměr a maximum na čtyři místa.

**Účinky, chyby a čas:** Čisté; prázdná množina má count=0 a ostatní None. Nečíselné typy mohou chybovat.

**Návaznosti a ověření:** Souhrn TIR a efektivních délek mezi přijatými epizodami.


<a id="symbol-c1c3df25e8d554b7"></a>

### `summarize_variant`

Identita `SYMBOL-c1c3df25e8d554b7`.

```python
summarize_variant(rows: Sequence[VariantEpisode]) -> dict
```

Spočte kandidáty, měřitelné/přijaté, propojené nezávislé bloky, budoucí příznaky, confoundery, L1/L2, prudké změny a statistiky.

**Účinky, chyby a čas:** Čisté; události testuje is True. Důvody počítá ze všech řádků a řadí je. Chybějící procentní jmenovatel vede na 0.

**Návaznosti a ověření:** Deskriptivní porovnání výběru šesti variant. Nevytváří klinickou inferenci ani automatickou schvalovací bránu.


<a id="symbol-735cd3f76792be63"></a>

### `_ranks`

Identita `SYMBOL-735cd3f76792be63`.

```python
_ranks(values: Sequence[float]) -> list[float]
```

Seřadí hodnoty, shodám přidělí průměr pořadí a vrátí pořadí v původním uspořádání.

**Účinky, chyby a čas:** Čisté; NaN předem neodstraní, takže pro neplatná data není statistickou validací.

**Návaznosti a ověření:** Podklad Spearmanova koeficientu. Hodnoty 2,2,4 mají pořadí 1,5;1,5;3.


<a id="symbol-33ed34b1028f2403"></a>

### `_ranks.lambda#1`

Identita `SYMBOL-33ed34b1028f2403`.

```python
lambda item
```

Klíč hodnota a původní index.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí shod při přípravě průměrných pořadí.


<a id="symbol-a71a53481a429b94"></a>

### `pearson`

Identita `SYMBOL-a71a53481a429b94`.

```python
pearson(x: Sequence[float], y: Sequence[float]) -> float | None
```

Vypočte součet součinů odchylek dělený odmocninami součtů čtverců odchylek.

**Účinky, chyby a čas:** Čisté; různé délky, méně než tři páry či nulový rozptyl dávají None. Neodstraňuje nekonečné hodnoty, výsledek může NaN.

**Návaznosti a ověření:** Lineární popisná souvislost, bez p-hodnoty, intervalu nebo zohlednění opakovaných osob.


<a id="symbol-3c732150f2bd0958"></a>

### `correlation`

Identita `SYMBOL-3c732150f2bd0958`.

```python
correlation(x: Sequence[float], y: Sequence[float]) -> dict
```

Vrátí délku, Pearsonovo r a Pearsonovo r pořadí jako Spearmanovo rho na čtyři místa.

**Účinky, chyby a čas:** Čisté; různé délky ValueError. n je počet vstupních párů, ne ověřený počet konečných párů.

**Návaznosti a ověření:** Souhrnné retrospektivní vztahy. NaN filtrování ve _summary se zde automaticky neopakuje.
