# M3: ladění generalizace — reference osmi rolí

Jde o vlastní výzkumný/provozní skript, nikoli runtime aplikace, nové výsledky nebo klinické schválení. [Technický přehled](../../technika/m3-ladeni-generalizace.md).

Vlastní čtení zahrnuje řídicí tok a samostatně doadjudikované běžné klíče, enumy a CLI operandy. Pevné osobní popisky, datové cesty, hlavička a další fixed texty zůstávají neprůhledné; přesný celý report není reprodukován. Vstupy ani artefakty se neotvíraly.

Sedm pojmenovaných funkcí a jediná lambda mají existující RAW identity. Lambda zůstává run.lambda#1; nevolatelná module entry je jen kontext bez deváté karty. Dříve přijaté servisní závislosti se přebírají přes shodné otisky; pomocníci z `m3_hypo_recalibration.py` měli v této tehdejší revizi pouze omezený deklarovaný kontext. Následný [samostatný přehled osmi pomocníků](m3-rekalibrace-pomocnici.md) rozlišuje jejich vlastní těla od šesti dosud nepřevzatých jednotek celého skriptu.

<a id="symbol-706444efd761c3bd"></a>
## _fold_robustness

**Identita:** `SYMBOL-706444efd761c3bd`; vlastní řádky 79–111.

**Rozhraní** (bezpečně doložená zdrojová deklarace):

```python
def _fold_robustness(fold_coverages: Sequence[Mapping]) -> dict:
```

**Parametry:** Povinný `fold_coverages: Sequence[Mapping]` — posloupnost map s výsledky jednotlivých foldů.

**Účel:** Shrne coverage odchylky dodaných foldů pro porovnání výzkumných kandidátů.

**Vstupy a parametry:** fold_coverages: Sequence[Mapping]. Vyžaduje hypo_observed/90pct/empirical_coverage_pct a zóny/nominály importované jako ZONES a NOMINAL_COVERAGES.

**Výstup:** dict se sedmi položkami fold_hypo_90pct_coverage_pct, fold_hypo_90pct_in_band_count, fold_hypo_90pct_min_pct, fold_hypo_90pct_max_pct, fold_hypo_90pct_max_absolute_error_pct, all_fold_zone_nominal_max_absolute_error_pct a all_fold_zone_nominal_total_absolute_error_pct.

**Postup:** Hypo 90pct hodnoty převádí float bez kontroly hodnoty None. Ve smyčce zón/nominálů tvoří klíč int(nominal * 100) + pct a přidá abs(float(value) − 100 × nominal), jen pokud value není None. Počítá 85 ≤ value ≤ 95, min/max, max odchylku od 90 a max/součet ostatních chyb; skalární souhrny round(..., 3). Tato pásma nejsou nově schválené klinické cíle.

**Vedlejší účinky:** Nové lokální seznamy a dict; žádný zápis souboru ani změna vstupních map.

**Chyby a meze:** Chybějící klíče či neplatné konverze nezachycuje. Prázdné foldy nebo obecné chyby vedou k min/max bez náhradní hodnoty. None se přeskakuje jen v obecné smyčce; není explicitní finite guard.

**Volající a návaznosti:** Vlastní run při sestavování candidates[method]. Importované pomocné algoritmy se neobnovují.

**Čas a souběh:** Synchronní lokální výpočet bez hodin nebo vlastního zámku.

**Ruční příklad M3-TUNE-01 — NOT_EXECUTED:** Syntetické hypo coverage 85, 90 a 96; ostatní požadovaná pole symbolicky doplněná. Intervalový počet je 2, min 85, max 96 a největší odchylka od 90 je 6; pouze ruční očekávání.


<a id="symbol-bf8d62a338867fec"></a>
## _selection_key

**Identita:** `SYMBOL-bf8d62a338867fec`; vlastní řádky 114–133.

**Rozhraní** (bezpečně doložená zdrojová deklarace):

```python
def _selection_key(method: str, result: Mapping) -> tuple:
```

**Parametry:** Povinné `method: str` — název kandidáta — a `result: Mapping` — jeho připravené výsledky.

**Účel:** Vytvoří pořadový klíč kandidáta pro min.

**Vstupy a parametry:** method: str a result: Mapping; adaptive_gate, cross_dev_fixed_robustness a final_profile_dev_sanity/hypo_observed/90pct.

**Výstup:** Osmiprvkový tuple pro lexikografické porovnání.

**Postup:** Pořadí: 0 pro současné splnění podmínek podle jejich pravdivostní hodnoty primary_80pct_passed/secondary_50pct_reasonable/secondary_90pct_reasonable, jinak 1; fold_hypo_90pct_max_absolute_error_pct; záporný fold_hypo_90pct_in_band_count; all_fold_zone_nominal_max_absolute_error_pct; all_fold_zone_nominal_total_absolute_error_pct; abs(final empirical_coverage_pct − 90); final mean_width_mmol; METHODS.index(method).

**Vedlejší účinky:** Pouze čte mapy a vrací tuple; nevybírá sám vítěze a nemění kandidáta.

**Chyby a meze:** Klíče a porovnatelné hodnoty předpokládá. Neznámá metoda narazí na METHODS.index; chyby ani nonfinite hodnoty neošetřuje. Truthy gate není důkaz skutečného experimentu.

**Volající a návaznosti:** Vlastní run.lambda#1 jako key argument min.

**Čas a souběh:** Synchronní bez sdílené změny nebo vlastní synchronizace.

**Ruční příklad M3-TUNE-02 — NOT_EXECUTED:** Dva syntetické výsledky mají stejné dřívější tuple položky, ale in_band_count 3 a 2. Záporná count položka zvýhodní větší počet; modely nebyly vyhodnoceny.


<a id="symbol-a9d4ef89e9b0f987"></a>
## _apply_final_profile_sanity

**Identita:** `SYMBOL-a9d4ef89e9b0f987`; vlastní řádky 136–159.

**Rozhraní** (bezpečně doložená zdrojová deklarace):

```python
def _apply_final_profile_sanity(
    predictions: Sequence,
    *,
    profile: Mapping,
    sample_set: PublicSampleSet,
) -> tuple[dict, int]:
```

**Parametry:** Povinné `predictions: Sequence`, `profile: Mapping` a `sample_set: PublicSampleSet`. Poslední dva parametry se předávají pouze jménem.

**Účel:** Posoudí coverage a nesting dodaných predikcí po finálním profilu.

**Vstupy a parametry:** predictions: Sequence; keyword-only profile: Mapping a sample_set: PublicSampleSet.

**Výstup:** tuple[dict, int]: fixed coverage a počet nesting violations.

**Postup:** Sestaví group_by_sample přes sample_id a _subject_for. Volá calibrate_with_profile(..., adaptive=False), coverage accumulator, _accumulate_coverage a vrátí _finalize_coverage(..., fixed) s interval_nesting_violations(..., bounds_kind=fixed).

**Vedlejší účinky:** Vytváří lokální dict/accumulator a deleguje helperům; nepíše artefakty.

**Chyby a meze:** Duplicitní sample_id přepíší předchozí hodnotu dict. Chyby atributů a závislostí propouští. Delegovaná kalibrace nemá novou body nebo klinickou aprobaci.

**Volající a návaznosti:** Vlastní run pro každý finální profil z all_oof.

**Čas a souběh:** Synchronní delegace bez scheduleru nebo vlastního paralelismu.

**Ruční příklad M3-TUNE-03 — NOT_EXECUTED:** Dvě symbolické predikce mají stejný klíč SAMPLE_A (symbolicky). Group dict uchová jednu poslední hodnotu; zdroj předává adaptive=False. Žádné predikce nevznikly.


<a id="symbol-fbb6fc8327aa454b"></a>
## run

**Identita:** `SYMBOL-fbb6fc8327aa454b`; vlastní řádky 162–455.

**Rozhraní** (bezpečně doložená zdrojová deklarace):

```python
def run(data_root: Path) -> tuple[dict, dict]:
```

**Parametry:** Povinný `data_root: Path` — kořen vstupních výzkumných dat.

**Účel:** Propojí vývojové foldy a porovnání pěti výzkumných variant rekalibrace.

**Vstupy a parametry:** data_root: Path; zdroj deklaruje loader, PublicSampleSet a split manifest. Data ani pevné cesty se neotvíraly.

**Výstup:** tuple[dict, dict]: report a manifest, nikoli produkční schválení.

**Postup:** Z train_subject_ids vybere calibration subjects; vytvoří train/calibration/validation seznamy a odmítne průnik used s holdout či průniky subject skupin. Deleguje fit_quantile_models a predict_quantiles, sbírá OOF. Pro každou METHODS fitne profily, calibrate adaptive=True, fixed/adaptive coverage a nesting. Nad pooled OOF fitne finální profily a vytvoří adaptive_gate, robustnost a final sanity. min(METHODS,key=lambda...) zvolí metodu; do jejího profilu přidá selection_provenance. internal_pass kombinuje tři gate položky, non_crossing==0 a oba nesting==0. Manifest_content hash používá json.dumps(sort_keys=True,separators=(comma,colon)). Report obsahuje candidate_methods, selected_result, folds, support_assessment, gate a guardrails; dev_profile_freeze_verdict je PASS/FAIL. Ostatní fixed verdiktové a zdrojové štítky zůstávají opaque.

**Vedlejší účinky:** Při skutečném volání by načítal data a spouštěl modelové/kalibrační závislosti; lokálně doplní finální profil. Sám nepíše verified_atomic_write. V tomto auditu nic z toho neběželo.

**Chyby a meze:** Při uvedených průnicích explicitní AssertionError. Další chyby dat/map nebo delegovaných helperů nejsou zachyceny. Literal guardrails nejsou nezávislou kontrolou skutečných vstupů, souhlasů nebo výsledků. Pooled OOF sanity není vnější validace.

**Volající a návaznosti:** Vlastní main; další externí volající nebyl v tomto rozsahu hledán. Dříve přijaté servisní závislosti se přebírají pouze podle shodného otisku. V této tehdejší revizi byli pomocníci z `m3_hypo_recalibration.py` pouze deklarovaným kontextem. Osm vlastních pomocníků nově popisuje [samostatná reference](m3-rekalibrace-pomocnici.md); ostatní části skriptu tím nejsou převzaty.

**Čas a souběh:** Synchronní pořadí foldů a metod; žádný vlastní scheduler nebo zámek. RUN_DATE je opaque fixed zdrojový štítek, nikoli čas auditu.

**Ruční příklad M3-TUNE-04 — NOT_EXECUTED:** Syntetická množina used obsahuje také symbolický klíč z holdout_ids. Zdroj zvedá AssertionError před fit_quantile_models daného foldu; žádná data ani training se nespustily.


<a id="symbol-dd86652694f059f0"></a>
## run.lambda#1

**Identita:** `SYMBOL-dd86652694f059f0`; vlastní řádky 341–343.

**Rozhraní** (popis cíle a zachyceného kontextu; bez samostatné deklarace nebo tvrzení o typu z analyzéru):

```python
lambda method: _selection_key(method, candidates[method])
```

**Parametry:** Povinný `method` bez zdrojové typové anotace; jde o prvek `METHODS`. Přesný typ callbacku nebyl zjišťován analyzérem.

**Účel:** Přizpůsobí metodu funkci _selection_key pro key argument min.

**Vstupy a parametry:** Jediný neanotovaný method; closure zachycuje lokální candidates z run a používá _selection_key.

**Výstup:** Delegovaný tuple z _selection_key(method, candidates[method]); ne tvrzení přesného analyzer callable typu.

**Postup:** Skutečná lambda na řádcích 341–343 deleguje stejný method a candidates[method]. Jde o fyzické pokračování key argumentu, nikoli samostatný def. Existující run.lambda#1 a ID se neodvozují z dnešního řádku.

**Vedlejší účinky:** Lookup/delegace, bez změny candidates, fitování modelu nebo zápisu.

**Chyby a meze:** Chybějící klíč nebo chyba _selection_key se propustí. Bez captured kontextu nejde o samostatné API.

**Volající a návaznosti:** min v run nad METHODS; SYMBOL-dd86652694f059f0 zůstává původní identitou.

**Čas a souběh:** Synchronní callback bez async nebo scheduleru.

**Ruční příklad M3-TUNE-05 — NOT_EXECUTED:** Symbolický method je klíčem připravené candidates mapy. Předá tutéž method a odpovídající result do _selection_key; samo nevybírá vítěze.


<a id="symbol-e4977628f3e855a4"></a>
## _fmt

**Identita:** `SYMBOL-e4977628f3e855a4`; vlastní řádky 458–459.

**Rozhraní** (bezpečně doložená zdrojová deklarace):

```python
def _fmt(value) -> str:
```

**Parametry:** Povinný `value` bez zdrojové typové anotace; přístupné konverze popisuje kontrakt níže.

**Účel:** Převede hodnotu do stručného textu tabulky.

**Vstupy a parametry:** value bez deklarovaného typu; None samostatně, jinak float(value).

**Výstup:** str: N/A pro None; jinak float(value) ve formátu .3f.

**Postup:** Vrací N/A právě pro value is None, jinak f-string float(value):.3f. Nula se nezaměňuje za chybějící hodnotu.

**Vedlejší účinky:** Pouze formátuje novou hodnotu, bez zápisu.

**Chyby a meze:** Neplatnou float konverzi nezachycuje; bez explicitního finite/locale guardu. Text není klinické rozhodnutí.

**Volající a návaznosti:** Vlastní _markdown pro coverage/robustnost buňky.

**Čas a souběh:** Synchronní bez hodin, změny locale nebo sdíleného stavu.

**Ruční příklad M3-TUNE-06 — NOT_EXECUTED:** Syntetické hodnoty None a 0. Očekávané texty N/A a 0.000 jsou odlišné; příklad není provedený.


<a id="symbol-d2f86d3577253fd7"></a>
## _markdown

**Identita:** `SYMBOL-d2f86d3577253fd7`; vlastní řádky 462–542.

**Rozhraní** (bezpečně doložená zdrojová deklarace):

```python
def _markdown(
    report: Mapping,
    *,
    json_sha: str,
    manifest_sha: str,
) -> str:
```

**Parametry:** Povinné `report: Mapping`, `json_sha: str` a `manifest_sha: str`. Oba řetězcové parametry se předávají pouze jménem.

**Účel:** Sestaví Markdown souhrn dodaného výzkumného reportu.

**Vstupy a parametry:** report: Mapping; keyword-only json_sha: str a manifest_sha: str. Vyžaduje candidate_methods, selected_method, selected_result a nested coverage/profile položky.

**Výstup:** Řetězec str vzniklý spojením lines znakem LF, bez přímého diskového zápisu. Poslední prázdná položka přidává jeden koncový LF; main následně připojí další.

**Postup:** Sestaví úvodní fixed řádky a pro METHODS čte pooled_fold_fixed_coverage, pooled_fold_adaptive_coverage a cross_dev_fixed_robustness. Volá _fmt pro číselné buňky; marker výběru závisí na method == report[selected_method]. Pak doplní selected_result/final_profile_dev_sanity, selected_method, final_falling_low_90_profile/lower_miscoverage ve formátu .6f, selection_rule a oba hash argumenty. Pevné lidské a osobní popisky zůstávají opaque; celý přesný výsledný text není reprodukován.

**Vedlejší účinky:** Nový seznam a string; report nemění a soubory nepíše.

**Chyby a meze:** Chybějící klíče či typy pro _fmt/.6f nezachycuje. Strukturální čtení fstring výrazů není full exact literal review všech Markdown šablon.

**Volající a návaznosti:** Vlastní main při tvorbě markdown_payload.

**Čas a souběh:** Synchronní pevné pořadí METHODS. RUN_DATE je fixed opaque module constant.

**Ruční příklad M3-TUNE-07 — NOT_EXECUTED:** Symbolická mapa report nemá selected_result. Po dosažení lookup není zdrojový fallback. Žádný skutečný report nebo renderer nebyl otevřen.


<a id="symbol-2363fd688a04c92d"></a>
## main

**Identita:** `SYMBOL-2363fd688a04c92d`; vlastní řádky 545–601.

**Rozhraní** (bezpečně doložená zdrojová deklarace):

```python
def main() -> int:
```

**Parametry:** Bez formálních Python parametrů; vstupem je příkazový řádek a souborový systém.

**Účel:** Definuje CLI a propojí výpočet se serializací artefaktů.

**Vstupy a parametry:** Bez formálních parametrů. --data-root je Path s required=True; --report-json, --report-md a --manifest jsou Path s fixed opaque default cestami. Skutečné argv nebo env hodnoty se nečetly.

**Výstup:** int 0 po dokončení; při skutečném běhu tři souborové výstupy a JSON na stdout.

**Postup:** parse_args, run(args.data_root), canonical_json(manifest), report[manifest_artifact_sha256] z sha256_hex(manifest_payload), canonical_json(report) a oba hashe. main po volání _markdown normalizuje jeho výsledek přes replace(CRLF, LF), připojí další LF a provede encode(utf-8). verified_atomic_write volá pro manifest/report_json/report_md v tomto pořadí; stdout JSON obsahuje selected_method, dev_freeze_verdict a hashe, sort_keys=True. Vrací 0 bez převodu reportového FAIL na nenulový kód.

**Vedlejší účinky:** Při skutečném volání CLI/data, run, tři zápisy a stdout; audit nic nespustil. Module-level os.environ.setdefault na řádcích 18–27 je oddělený importní kontext, ne provedena změna prostředí.

**Chyby a meze:** Chyby parseru, výpočtu, serializace a zápisu neřeší. Jednotlivé atomic-write helpery neprokazují transakční atomicitu celé trojice. Exit0 není serving nebo klinická aprobace.

**Volající a návaznosti:** Module entry if __name__ sentinel deleguje SystemExit(main()); tato nevolatelná kontextová jednotka není devátá RAW/SEM identita.

**Čas a souběh:** Synchronní sekvence bez vlastního procesního zámku či koordinace běhů.

**Ruční příklad M3-TUNE-08 — NOT_EXECUTED:** Symbolické CLI vynechá --data-root. Zdroj předává required=True parseru. CLI neběželo a vznik výstupů se netvrdí.
