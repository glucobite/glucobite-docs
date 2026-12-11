# Model B: úplná reference experimentu s makro prior odhadem

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-makro-experiment.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 42 syntetických kontrol původních helperů, skutečných malých regresí, rolling foldů a přesných gate assignments z main. Výběr senzorové session pro izolovaný late-target test byl nahrazen jednoduchým selektorem. Celý main, renderer a skutečné kohorty se nespouštěly.


## `backend/scripts/model_b_macro_prior_experiment.py` — celý modul


<a id="symbol-25b82ce98dc1a086"></a>

### `_sha`

Identita `SYMBOL-25b82ce98dc1a086`.

```python
_sha(payload: bytes) -> str
```

Vrátí SHA-256 bajtů s prefixem sha256: a velkými hex písmeny.

**Účinky, chyby a čas:** Čisté, bez I/O. Velikost písmen se liší od některých ostatních B reportů.

**Návaznosti a ověření:** Manifest a zobrazené otisky reportu; porovnání musí respektovat formát daného kontraktu.


<a id="symbol-7529d2eefefe4e75"></a>

### `_file_sha`

Identita `SYMBOL-7529d2eefefe4e75`.

```python
_file_sha(path: Path) -> str
```

Převezme skutečný obsahový hash souboru, převede na uppercase a přidá prefix.

**Účinky, chyby a čas:** Čte soubor; chybějící/nečitelný vstup propaguje chybu.

**Návaznosti a ověření:** Otisk frozen spec v reportu a manifestu.


<a id="symbol-714297406835556c"></a>

### `_pct`

Identita `SYMBOL-714297406835556c`.

```python
_pct(numerator: int, denominator: int) -> float
```

Vrátí podíl v procentech na čtyři místa, při nulovém jmenovateli 0.

**Účinky, chyby a čas:** Čisté, bez validace rozsahu.

**Návaznosti a ověření:** Coverage statického prioru v katalogu a osobních epizodách.


<a id="symbol-96cb290adba0990f"></a>

### `_load_catalog`

Identita `SYMBOL-96cb290adba0990f`.

```python
_load_catalog(path: Path) -> tuple[dict[str, dict[str, object]], list[dict[str, str]]]
```

Načte CSV, řádky s neprázdným meal_id a carbs odhadem převede do mapy; vrací i původní řádky.

**Účinky, chyby a čas:** Čtení souboru, desetinná čárka povolena. Duplicitní ID přepíše poslední řádek; NaN/inf ani záporné číslo sama neodmítá, nečíselný text vyvolá ValueError.

**Návaznosti a ověření:** Názvy a nezávislý carbs odhad pro Nutrition prior. Ověřena duplicita, čárka i ne-konečná hodnota.


<a id="symbol-f21652bebda74f31"></a>

### `_personal_action_meal_ids`

Identita `SYMBOL-f21652bebda74f31`.

```python
_personal_action_meal_ids(root: Path) -> dict[str, str]
```

Přes meal_event_id propojí dávkový dose_id s katalogovým meal_id.

**Účinky, chyby a čas:** Čte dva CSV soubory. Nevyřazuje smazané/prostřik/mock řádky; výběr skutečně přijatých akcí je upstream. Duplicity v mapách vyhraje poslední řádek.

**Návaznosti a ověření:** Vazba názvu k osobní development akci; helper sám není audit způsobilosti dávky.


<a id="symbol-9cb9c9f44c1cf43a"></a>

### `_macro_vector`

Identita `SYMBOL-9cb9c9f44c1cf43a`.

```python
_macro_vector(row: Mapping) -> list[float]
```

Pro dostupný odhad vrátí tuk, protein, oba poměry k max(1,carbs), flag fat>=20, protein>=25 a dostupnost 1. Bez dostupného odhadu šest NaN a 0.

**Účinky, chyby a čas:** Čisté; available=True předpokládá číselné fat/protein. Chybějící prior epizodu nevyřazuje.

**Návaznosti a ověření:** Sedm přídavných vstupů. GI/GL, podobnost, confidence ani wearable kontext se sem nepřidávají.


<a id="symbol-3bcabbf854bd4503"></a>

### `_candidate_vector`

Identita `SYMBOL-3bcabbf854bd4503`.

```python
_candidate_vector(row: Mapping, rule_dose: float) -> list[float]
```

Ke stejnému devítiprvkovému outcome core M1 připojí sedm macro hodnot.

**Účinky, chyby a čas:** Čisté, běžně 16 čísel. Typová anotace nevynucuje schéma řádku.

**Návaznosti a ověření:** Porovnání core versus makra při shodném modelu a targetu, ne nová optimalizace dávky.


<a id="symbol-bc786173d097665c"></a>

### `_fit_predict_target_fold`

Identita `SYMBOL-bc786173d097665c`.

```python
_fit_predict_target_fold(train: Sequence[Mapping], validation: Sequence[Mapping], *, target_name: str, clip: tuple[float, float]) -> list[dict]
```

Na train odvodí kalkulačku a dva ridge modely, predikuje shodnou validation sadu a ořízne oba výsledky podle clip.

**Účinky, chyby a čas:** Paměťový fit, bez zápisu vah. Parametry kalkulačky počítá dvakrát ze stejného train; validace se neučí. Prázdné/nekompatibilní matice propagují chyby helperu.

**Návaznosti a ověření:** Cíl volí target_name. TIR clip 0–100, pozdní delta −15..15 mmol/l. Skutečné malé ridge fits a oddělení targetů ověřeny.


<a id="symbol-6852abcc263cd70e"></a>

### `_fit_rule_parameters`

Identita `SYMBOL-6852abcc263cd70e`.

```python
_fit_rule_parameters(rows: Sequence[Mapping]) -> Mapping[str, float]
```

Lazy importem deleguje na původní M1 výběr ICR/ISF podle chyby historické dávky.

**Účinky, chyby a čas:** Výpočet nad train, bez FS zápisu v těle. Návrat jsou parametry výzkumné kalkulačky, ne ověřený osobní profil.

**Návaznosti a ověření:** Stejný komparátor jako M1; dokumentační import nasměrován na původní již načtené tělo bez startu aplikace.


<a id="symbol-4504a5469aa2c079"></a>

### `_personal_rolling_predictions`

Identita `SYMBOL-4504a5469aa2c079`.

```python
_personal_rolling_predictions(personal: Sequence[Mapping], public: Sequence[Mapping], *, target_name: str, clip: tuple[float, float]) -> tuple[list[dict], list[dict]]
```

Seřadí osobní akce, první čtvrtinu nechá jako počáteční historii a tři další části validuje; trénuje ze všech public plus osobní historie ostře před 540min embargem.

**Účinky, chyby a čas:** Paměťové fits, žádný soubor. Fold bez validation nebo train přeskočí. Výstup obsahuje predikce a počty/časový manifest. Raw overlap 0 je deklarace časové konstrukce, ne kontrola všech intervalů.

**Návaznosti a ověření:** Validace je pouze osobní; public slouží jako trénink bez makro prioru. Rozdělení se zvlášť odvozuje pro TIR a late podmnožinu.


<a id="symbol-630d035874d0f6b9"></a>

### `_personal_rolling_predictions.lambda#1`

Identita `SYMBOL-630d035874d0f6b9`.

```python
lambda row
```

Klíč decision_at a action_id.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministická chronologie před čtvrtinami a embargem.


<a id="symbol-b2fd95ebd0858706"></a>

### `_prediction_metrics`

Identita `SYMBOL-b2fd95ebd0858706`.

```python
_prediction_metrics(predictions: Sequence[Mapping], target_name: str) -> Mapping
```

Předá pozorování/core/macro a block_id do párovaného bootstrapu relativního zlepšení MAE.

**Účinky, chyby a čas:** Čisté, 4000 opakování se seed 20260722. Prázdné predikce vrátí None metriky; block IDs pocházejí z pevných 4h košů M1.

**Návaznosti a ověření:** Výzkumná primární a TIR metrika; kladné zlepšení znamená menší chybu, nikoli klinický přínos dávky.


<a id="symbol-32581a427d75cc81"></a>

### `_late_target`

Identita `SYMBOL-32581a427d75cc81`.

```python
_late_target(item, data) -> tuple[float, float] | None
```

Ve zdroji zvoleném v čase rozhodnutí spočte průměrný a maximální rozdíl okna +180..240 proti +60..120 min, obě okna včetně hran.

**Účinky, chyby a čas:** Čisté čtení předané session. Bez zdroje nebo méně třemi body v některém okně None; žádná interpolace ani nová kontrola mezer. Volající předem vybírá frozen-clean.

**Návaznosti a ověření:** Hlavní cíl je rozdíl průměrů; rozdíl maxim se uchová v řádku, ale není targetem modelu ani primární gate. Odlišné od F3 proxy.


<a id="symbol-10a66ff378321206"></a>

### `_association`

Identita `SYMBOL-10a66ff378321206`.

```python
_association(rows: Sequence[Mapping]) -> Mapping
```

Na všech předaných full-window osobních řádcích porovná průměr late delta pro odhad tuku>=20 proti <=10; střed vynechá a bootstrapuje bloky.

**Účinky, chyby a čas:** Čisté, předpokládá dostupný odhad. 4000 výběrů, replikát bez obou skupin zahodí. Bez podpory vrátí None, příčinný výklad vždy False.

**Návaznosti a ověření:** Asociace celé development podmnožiny, ne pouze out-of-sample predikcí. Není upravená o další rozdíly jídel/osob.


<a id="symbol-cc3301e77f6fae15"></a>

### `_confidence_counts`

Identita `SYMBOL-cc3301e77f6fae15`.

```python
_confidence_counts(estimates: Sequence[MacroEstimate]) -> Mapping[str, int]
```

Spočítá confidence nebo náhradní unavailable a vrátí seřazenou mapu.

**Účinky, chyby a čas:** Čisté. Prvek None není očekávaný; main předem vynechává chybějící objekty odhadu.

**Návaznosti a ověření:** Osobní confidence counts proto nemusejí sečtením dát všechny epizody bez katalogové vazby.


<a id="symbol-0ffa182c0b19a213"></a>

### `_report_markdown`

Identita `SYMBOL-0ffa182c0b19a213`.

```python
_report_markdown(report: Mapping) -> str
```

Vykreslí coverage, dvě predikční metriky, asociaci, gate a interpretaci do českého Markdown.

**Účinky, chyby a čas:** Čisté, formátování očekává číselné metriky; None může způsobit TypeError. Počty 697/166/531 a část reprodukčních vět jsou konstanty, ne nový běh.

**Návaznosti a ověření:** Renderer celý staticky přečten, při tvorbě dokumentace nespuštěn. Věta o druhém běhu uvádí očekávání, ne porovnání dvou hashů.


<a id="symbol-3622e3321eaf1941"></a>

### `main`

Identita `SYMBOL-3622e3321eaf1941`.

```python
main() -> int
```

Ověří exportní hlavičku a přesných pět vstupních hashů proti spec, vytvoří statické prior odhady, načte development, fituje dvě target ablace, vyhodnotí 11 bran a zapíše JSON/Markdown/manifest.

**Účinky, chyby a čas:** Čte výzkumné soubory, učí v paměti, bez uloženého serving modelu. Sada tří zápisů není transakce; prázdné metriky mohou TypeError ještě v gate. Vrací 0 i po negativním vědeckém statusu. Některé podmínky jsou kódové konstanty, nikoli pole spec.

**Návaznosti a ověření:** Main staticky přečten; původní gate assignments skutečně ověřeny na syntetických metrikách. Nutrition zdroje ani osobní/public kohorta neotevřeny. M2 zůstává STOP a serving False i při slibném signálu.


<a id="symbol-af071abff3957368"></a>

### `main.personal_row`

Identita `SYMBOL-af071abff3957368`.

```python
personal_row(item) -> dict
```

Vytvoří společný M1 řádek, dohledá meal_id a název a odhadne makra z Nutrition reference škálovaná sacharidy této konkrétní epizody.

**Účinky, chyby a čas:** Čisté nad již načtenými mapami; bez vazby estimate None, jinak může být available False. Přidá block_id a název, který se nepoužije jako číselný target.

**Návaznosti a ověření:** Nesmí zaměnit katalogový odhad na default porci za odhad konkrétní epizody. Vrstva outcome není vstupem odhadu maker.


<a id="symbol-e48a051b115b934a"></a>

### `main.public_row`

Identita `SYMBOL-e48a051b115b934a`.

```python
public_row(item) -> dict
```

Vytvoří společný M1 řádek, meal_id/name/macro_estimate nastaví None a doplní block_id.

**Účinky, chyby a čas:** Čisté, public makra jsou nedostupná, ne nula gramů.

**Návaznosti a ověření:** AZT přispívá trénovacími řádky se šestinásobným NaN a dostupností 0, osobní validaci nerozšiřuje.


<a id="symbol-0ef733c126e0b2a6"></a>

### `main.lambda#1`

Identita `SYMBOL-0ef733c126e0b2a6`.

```python
lambda item
```

Řadí katalogové estimate položky dle číselného ID, nebo náhradního 10^9 pro nečíselný text, následně dle textu ID.

**Účinky, chyby a čas:** Čistý callback; nečíselná ID nejsou bezpodmínečně až za všemi číselnými ID většími než 10^9.

**Návaznosti a ověření:** Deterministické pořadí serializovaných katalogových odhadů.
