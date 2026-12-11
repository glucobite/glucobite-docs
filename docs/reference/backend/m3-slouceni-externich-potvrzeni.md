# M3: sloučení externích potvrzení — reference funkcí

[Reference](../README.md) · [Technický tok](../../technika/m3-slouceni-externich-potvrzeni.md) · [Kalibrace Modelu A](../../medicina/model-a-kalibrace.md)

Tento výzkumný a provozní nástroj skládá čtyři již vytvořené externí reporty. Jeho výstup slouží k vyhodnocení výzkumné brány, nikoli k léčebnému doporučení nebo běžnému zobrazení glykemie. Zdroj: `backend/scripts/m3_hypo_generalization_merge.py`; ruční čtení současných osmi vlastních funkcí 5. listopadu 2026. Skript, vstupní reporty ani skutečné kohorty se při dokumentování nespouštěly a neotevíraly. Jedna soukromá pevná položka v šabloně zůstává mimo výňatky; rozhraní a tok jsou popsány bez jejího obsahu.

Výpočty kalibrace a coverage mají vlastní [přijatou kartu](../../medicina/model-a-kalibrace.md). Zde se jejich číselné výsledky přebírají a zobrazují; text kontrolního pravidla v reportu není důkaz nového výpočtu. Pro importované adaptéry a souborové helpery platí jejich [reference dat](metabonet.md) a [reference Modelu A](model-a.md), v rozsahu již doložených stejných zdrojových otisků. Importované `_cross_study_duplicates` a `_svg` mají v tomto rozboru pouze omezený deklarovaný kontext, nikoli nově prověřené celé tělo.

## Přehled odpovědností

| Funkce | Odpovědnost |
|---|---|
| [`_sha`](#symbol-c034f5273fa9b9cb) | Označí otisk přesných vstupních bajtů jednotným textovým prefixem. |
| [`_independent_confirmation_groups`](#symbol-a146d619284b0012) | Sloučí známé překryvy potvrzujících studií do propojených skupin, které omezí konečný počet potvrzení. |
| [`_component_study`](#symbol-bee279a19e6b2e88) | Určí jedinou potvrzující studii v jednom komponentním reportu. |
| [`compose`](#symbol-b525fd9482cf76b2) | Složí čtyři externí reporty při zachování zmrazeného vývojového profilu a přepočítá výzkumnou bránu podle známých překryvů. |
| [`_fmt`](#symbol-4ba9a1956a427810) | Připraví třídesetinný text hodnoty nebo explicitní chybějící údaj. |
| [`_coverage_triplet`](#symbol-b76d51864f009bde) | Zobrazí tři již vypočtené coverage hodnoty v pevném pořadí. |
| [`_markdown`](#symbol-155830603f55c4a8) | Vytvoří Markdown report z dodaného výsledku a statické šablony. |
| [`main`](#symbol-fed9884649dc4640) | Řídí argumenty CLI, připraví čtyři výstupy a postupně je zapíše. |

<a id="symbol-c034f5273fa9b9cb"></a>

## `_sha`

Identita `SYMBOL-c034f5273fa9b9cb`; zdrojové řádky 43–44.

```python
def _sha(payload: bytes) -> str:
```

Označí otisk přesných vstupních bajtů jednotným textovým prefixem.

### Vstupy

| Parametr | Typ ve zdroji | Výchozí hodnota a význam |
|---|---|---|
| `payload` | `bytes` | Povinný: Přesný obsah, nikoli cesta nebo automaticky kanonizovaný JSON. |

**Výstup:** str ve tvaru sha256: a 64 malých hexadecimálních znaků SHA-256.

### Postup a větve

Volá sha256(payload).hexdigest() a připojí prefix. Nepřidává konec řádku, nepřekóduje text a nezaměňuje obsahový otisk za hash cesty.

**Vedlejší účinky:** Bez souborového I/O, změny předaných dat nebo sdíleného stavu; vytváří nový řetězec.

**Chyby a meze:** Nemá vlastní catch ani validaci proti typu bytes. Nevhodný objekt může odmítnout standardní hashovací funkce; shodný hash zde není právní či obsahové schválení.

**Návaznosti:** compose: dev report, dev manifest a komponentní soubory. Odlišné artifact_io.sha256_hex a kanonizace souborových payloadů se přebírají jako přijatá závislost.

**Čas a souběh:** Synchronní výpočet z dodaného obsahu, bez hodin, cache, retry a vlastního souběhu.

**Příklad / kontrola — NOT_EXECUTED:** U syntetického prázdného bytes vstupu se ručně očekává prefix sha256: a 64 hex znaků. Změna bajtů včetně koncového LF mění hashovaný vstup. Aplikační helper se nespouštěl.

<a id="symbol-a146d619284b0012"></a>

## `_independent_confirmation_groups`

Identita `SYMBOL-a146d619284b0012`; zdrojové řádky 47–74.

```python
def _independent_confirmation_groups(
    passing: Sequence[str],
    fingerprints: Sequence[Mapping],
) -> list[list[str]]:
```

Sloučí známé překryvy potvrzujících studií do propojených skupin, které omezí konečný počet potvrzení.

### Vstupy

| Parametr | Typ ve zdroji | Výchozí hodnota a význam |
|---|---|---|
| `passing` | `Sequence[str]` | Povinný: Názvy studií s truthy výsledkem external_dataset_passed. |
| `fingerprints` | `Sequence[Mapping]` | Povinný: Položky confirmation_study a fingerprint_sha256; nejde o záznamy skutečných osob v této dokumentaci. |

**Výstup:** list[list[str]]: seřazené neprázdné skupiny prošlých očekávaných studií. Vnitřní i vnější řazení dává stabilní výstup.

### Postup a větve

Začíná čtyřmi singletony EXPECTED_STUDIES. Z položek s očekávaným confirmation_study seskupí názvy podle fingerprint_sha256. Každý otisk sdílený alespoň dvěma studiemi sjednotí všechny protínající se skupiny. Teprve nakonec protne komponenty s množinou passing, prázdné odstraní a ostatní seřadí. Proto může neprošlá očekávaná studie propojit dvě prošlé. Neznámá studie v passing se nepřidá; neznámý confirmation_study se ignoruje.

**Vedlejší účinky:** Buduje vlastní množiny a slovník, nepřepisuje vstupní Mapping nebo Sequence a neprovádí I/O.

**Chyby a meze:** U očekávané studie chybějící fingerprint_sha256 vyvolá KeyError; nehashovatelné hodnoty nebo nevhodné typy mohou selhat. Prázdný passing vede k prázdnému seznamu. Nekontroluje, že nulový průnik dnů znamená nezávislé osoby; takový závěr nelze odvodit.

**Návaznosti:** compose po opětovném získání denních otisků. Přijatý subject_day_fingerprints dodává otisky, ale nevstupuje zde nová revize jeho algoritmu.

**Čas a souběh:** Čistě synchronní práce nad již dodanými záznamy, bez časového okna či čekání. Konektivita je transitivní a není omezena na aktuální PASS dvojice.

**Příklad / kontrola — NOT_EXECUTED:** Synteticky mají DCLP3/DCLP5 stejný otisk A a DCLP5/Flair otisk B. Pokud passing obsahuje jen DCLP3 a Flair, ručně vznikne jediná skupina [DCLP3, Flair]. DCLP5 je mostem, i když sama neprošla. Bez spuštění.

<a id="symbol-bee279a19e6b2e88"></a>

## `_component_study`

Identita `SYMBOL-bee279a19e6b2e88`; zdrojové řádky 77–87.

```python
def _component_study(report: Mapping) -> str:
```

Určí jedinou potvrzující studii v jednom komponentním reportu.

### Vstupy

| Parametr | Typ ve zdroji | Výchozí hodnota a význam |
|---|---|---|
| `report` | `Mapping` | Povinný: Objekt s mapou study_results. Přímý Shanghai klíč má zvláštní roli. |

**Výstup:** str, jediný seřazený klíč study_results jiný než ShanghaiT1DM-direct.

### Postup a větve

Vybere a seřadí všechny klíče kromě ShanghaiT1DM-direct a požaduje právě jeden. Sám neověřuje příslušnost do EXPECTED_STUDIES; to dělá následný compose.

**Vedlejší účinky:** Bez zápisu do reportu a bez I/O; vytváří seznam názvů.

**Chyby a meze:** Nula nebo více než jeden zbylý klíč znamená AssertionError. Chybějící study_results znamená KeyError; neřaditelné nebo jinak nevhodné typy mohou selhat. Typová anotace není validátor JSON schématu.

**Návaznosti:** compose při rozlišení každého ze čtyř reportů před kontrolou celé očekávané čtveřice.

**Čas a souběh:** Synchronní výběr bez hodin, cache nebo retry.

**Příklad / kontrola — NOT_EXECUTED:** Syntetická mapa s DCLP3 a ShanghaiT1DM-direct ručně vrací DCLP3. Přidání Flair vede k AssertionError; odstranění obou potvrzujících klíčů rovněž. Bez spuštění.

<a id="symbol-b525fd9482cf76b2"></a>

## `compose`

Identita `SYMBOL-b525fd9482cf76b2`; zdrojové řádky 90–382.

```python
def compose(
    *,
    external_data_root: Path,
    dev_report_path: Path,
    dev_manifest_path: Path,
    component_json_paths: Sequence[Path],
    component_manifest_paths: Sequence[Path],
) -> tuple[dict, dict]:
```

Složí čtyři externí reporty při zachování zmrazeného vývojového profilu a přepočítá výzkumnou bránu podle známých překryvů.

### Vstupy

| Parametr | Typ ve zdroji | Výchozí hodnota a význam |
|---|---|---|
| `external_data_root` | `Path` | Povinný, zadává se jménem: Kořen očekávaného metabonet_public.parquet a podcesty data/2022.11/Shanghai_T1DM. |
| `dev_report_path` | `Path` | Povinný, zadává se jménem: JSON vývojového reportu; raw bytes mají vlastní otisk. |
| `dev_manifest_path` | `Path` | Povinný, zadává se jménem: JSON vývojového manifestu; musí se dát parsovat, jeho obsah se dále významově neověřuje. |
| `component_json_paths` | `Sequence[Path]` | Povinný, zadává se jménem: Přesně čtyři reporty, jeden pro každou EXPECTED_STUDIES. |
| `component_manifest_paths` | `Sequence[Path]` | Povinný, zadává se jménem: Stejný počet cest; páry se tvoří zip podle pozice před řazením studií. |

**Výstup:** tuple[dict, dict] v pořadí report, manifest. Report vzniká jako hluboká kopie prvního seřazeného reportu; manifest obdobně. Souborové artefakty vytváří až main.

### Postup a větve

Počet reportů musí být čtyři a počet manifestů stejný. Načte raw vývojové report/manifest bytes a oba JSONy. Vyžaduje dev_profile_freeze_verdict rovné PASS a falsey confirming_external_sources_loaded, external_outcomes_used_for_candidate_selection a azt1d_sealed_holdout_opened. Komponenty rozliší přes _component_study, zaznamená jejich raw SHA a požaduje přesně DCLP3, DCLP5, Flair a IOBP2. Seřadí dvojice podle studie.

První report určuje source_inventory.file_sha256 a celý frozen_recalibration_profile. Jeho source_report_sha256 se musí rovnat otisku raw dev reportu. Všechny komponenty musejí mít stejné source SHA i celý profil, falsey external_outcomes_used_for_fit_calibration_or_selection, contributing_subject_count typu int mimo bool a nejméně 8, přesnou subject_support_gate.support_version převzatou z importované konstanty a falsey adaptive_external_recalibration_used. Formální Mapping neposkytuje další automatické schéma.

Do kopie prvního reportu vloží výsledky čtyř studií; ShanghaiT1DM-direct vezme pouze z první komponenty. Nastaví verze, dispozice, statické evaluation_design/guardrails a nejprve bránu podle počtu truthy external_dataset_passed. Metriky, intervaly ani pravidla uvedená ve statickém rule řetězci zde znovu nepočítá.

Znovu inventarizuje Parquet a požaduje stejný zdrojový SHA. Pro každou studii delegovaně načte selected_subject_ids a denní otisky s minimum_points=80; přidá confirmation_study. Načte i Shanghai a jeho otisky, provede audit duplicit a _independent_confirmation_groups. Konečná brána přepíše passing_external_study_count počtem neprázdných skupin, uchová raw_passing_external_study_count a seznam raw PASS studií. GO vyžaduje nejméně dvě skupiny a již přijatou vývojovou freeze podmínku; m4_m5_authorized zůstává False.

Manifest kopíruje z první komponenty, doplní expected external_selections z odpovídajících manifestů, Shanghai pouze z prvního, vývojové a komponentní raw otisky a invarianty. Obsahový manifest hash vypočte bez starého manifest_content_sha256 přes json.dumps(sort_keys=True, separators=(",", ":")) s výchozím ensure_ascii=True, UTF-8 a bez LF; potom prefix sha256:. Report odkáže tento hash a odstraní staré manifest_artifact_sha256. Další souborový hash vzniká až v main.

**Vedlejší účinky:** Při skutečném volání čte JSON soubory i externí datové zdroje přes adaptéry, vytváří kopie a kolekce, uvolňuje dataset proměnné a volá gc.collect. Sám nezapisuje cílové soubory. Tato dokumentace žádné skutečné reporty, kohorty ani data neotevírala.

**Chyby a meze:** ValueError pro počty, AssertionError pro vymezené guardy, jinak propagované chyby I/O, JSON, chybějících polí, typů a importovaných loaderů. Bez catch/retry/lock/časového limitu. Falsey guard nevyžaduje striktní boolean False; naopak contributing count bool výslovně odmítá. Neověřuje všechny interní věty manifestů, jiná Shanghai opakování, platnost licencí ani skutečný předchozí běh. Statické výzkumné/serving/privacy věty nejsou důkazem jejich faktického splnění.

**Návaznosti:** main; _sha, _component_study, _independent_confirmation_groups; přijaté adaptéry MetaboNet/Shanghai a jejich otisky. Importované _cross_study_duplicates je omezený kontext bez nové úplné revize těla.

**Čas a souběh:** Synchronní sekvence. Párování report/manifest je poziční, výběr první šablony až po deterministickém řazení. Žádná sdílená transakce, snapshot souborů proti souběžné změně ani vlastní deadline.

**Příklad / kontrola — NOT_EXECUTED:** Syntetický contributing_subject_count=True ručně nesplní int-mimo-bool guard. Ve druhé nezávislé variantě dvě raw PASS studie spojené přes společný den dávají jen jednu skupinu a konečný NO_GO. Nikdy se zde nenačítaly soubory ani data pro vykonání příkladu.

<a id="symbol-4ba9a1956a427810"></a>

## `_fmt`

Identita `SYMBOL-4ba9a1956a427810`; zdrojové řádky 385–386.

```python
def _fmt(value) -> str:
```

Připraví třídesetinný text hodnoty nebo explicitní chybějící údaj.

### Vstupy

| Parametr | Typ ve zdroji | Výchozí hodnota a význam |
|---|---|---|
| `value` | ve zdroji neuveden | Povinný: None nebo objekt přijatelný pro float(value); zdroj neuvádí přesnější typ. |

**Výstup:** str: přesně N/A pro None, jinak výsledek formátu float(value):.3f.

### Postup a větve

Pouze None má zvláštní větev. Ostatní hodnoty převádí přes float; nejde o procentní přepočet, konverzi glykemie ani validaci jednotek.

**Vedlejší účinky:** Bez I/O nebo změny vstupu.

**Chyby a meze:** Nečíselný text může vyvolat ValueError, nevhodný objekt TypeError; konečnost se nekontroluje. Bool není zvlášť zakázán. Nula není chybějící údaj.

**Návaznosti:** _coverage_triplet a _markdown při zobrazení dodaných reportových čísel.

**Čas a souběh:** Synchronní formátování, bez hodin a cache.

**Příklad / kontrola — NOT_EXECUTED:** Ručně None→N/A a 0→0.000; nečíselný text neskončí N/A, ale chybou převodu. Příklad je NOT_EXECUTED.

<a id="symbol-b76d51864f009bde"></a>

## `_coverage_triplet`

Identita `SYMBOL-b76d51864f009bde`; zdrojové řádky 389–395.

```python
def _coverage_triplet(result: Mapping, nominal: int) -> str:
```

Zobrazí tři již vypočtené coverage hodnoty v pevném pořadí.

### Vstupy

| Parametr | Typ ve zdroji | Výchozí hodnota a význam |
|---|---|---|
| `result` | `Mapping` | Povinný: Výsledek studie s transferred_fixed_recalibration a jeho zónami. |
| `nominal` | `int` | Povinný: Použije se v textovém klíči např. 90pct; povolené nominály funkce nekontroluje. |

**Výstup:** str obsahující overall/rapid_change/hypo_observed oddělené lomítky, každá hodnota přes _fmt.

### Postup a větve

Čte transferred_fixed_recalibration[zone][f"{nominal}pct"]["empirical_coverage_pct"] v pořadí overall, rapid_change, hypo_observed a spojí texty. Neodhaduje coverage a nemění procenta na zlomek.

**Vedlejší účinky:** Bez zápisu do mapy a bez I/O.

**Chyby a meze:** Chybějící klíč nebo nečekaná struktura selže; None je N/A až u konkrétní hodnoty. Nevynucuje rozsah procent ani nominálů, nepřevádí chybu na nulu.

**Návaznosti:** _markdown pro 50, 80 a 90. Výpočet kalibrace zůstává v přijaté kartě Model A.

**Čas a souběh:** Synchronní výběr tří hodnot, žádné časové vážení ani čerstvost.

**Příklad / kontrola — NOT_EXECUTED:** Syntetické 90pct hodnoty 0, None, 90.5 se ručně zobrazí 0.000/N/A/90.500. Chybějící hypo_observed je chyba struktury, nikoli 0. Bez spuštění.

<a id="symbol-155830603f55c4a8"></a>

## `_markdown`

Identita `SYMBOL-155830603f55c4a8`; zdrojové řádky 398–511.

```python
def _markdown(
    report: Mapping,
    *,
    json_sha: str,
    manifest_sha: str,
) -> str:
```

Vytvoří Markdown report z dodaného výsledku a statické šablony.

### Vstupy

| Parametr | Typ ve zdroji | Výchozí hodnota a význam |
|---|---|---|
| `report` | `Mapping` | Povinný: Výstup compose s profilem, branou, studiemi a metrikami. |
| `json_sha` | `str` | Povinný, zadává se jménem: Text otisku reportového JSON artefaktu, vložený do výsledku. |
| `manifest_sha` | `str` | Povinný, zadává se jménem: Text otisku souborového manifestu, vložený do výsledku. |

**Výstup:** `str` s LF mezi řádky a jedním koncovým LF, protože seznam `lines` končí prázdnou položkou. `main` po nahrazení CRLF přidá další LF; současný Markdown payload proto končí dvěma LF.

### Postup a větve

Sestaví úvod s pevným RUN_DATE, kontraktem, metodou a verdiktem, rolovou tabulku, studijní tabulku, statické historické/metodické pasáže a odkazy/otisky. Studijní tabulka čte selected_subject_count, strict_feature_prediction_count, rapid block count, improvement, spodní CI mez, coverage 50/80/90 a truthy PASS. Neprovádí validaci klinických výsledků ani přepočet metrik. Úvodní počet „nezávislých studií“ čte počet skupin, který nemusí být počet jednotlivých studií. Soukromý pevný štítek v jednom řádku šablony je v dokumentačním zachycení vynechán; jeho obsah se zde nereprodukuje.

**Vedlejší účinky:** Bez souborového zápisu, vytvoří nový řetězec. Vložená pole samostatně neescapuje pro Markdown.

**Chyby a meze:** Chybějící pole, index CI nebo nečíselná hodnota mohou propagovat chybu. Pevné datum 2026-07-17 a věty o opakovaných bězích, přípustnosti dat, licencích, prod/serving stavu nejsou nezávislý důkaz. Nejde o současné schválení výzkumu, práv nebo klinického použití.

**Návaznosti:** main; uvnitř _fmt a _coverage_triplet. Odkaz na SVG má pevný název a není ztotožněním s libovolným CLI --calibration-svg cílem.

**Čas a souběh:** Žádné čtení systémových hodin. Obsah může nést starý pevný datový štítek i při pozdějším hypotetickém vyvolání; samotný název reportu neprokazuje datum běhu.

**Příklad / kontrola — NOT_EXECUTED:** U hypotetického reportu s NO_GO se ručně očekává vložený NO_GO, ale stále pevný RUN_DATE. Změna skutečného času počítače sem sama nevstupuje. Příklad nebyl vykonán.

<a id="symbol-fed9884649dc4640"></a>

## `main`

Identita `SYMBOL-fed9884649dc4640`; zdrojové řádky 514–595.

```python
def main() -> int:
```

Řídí argumenty CLI, připraví čtyři výstupy a postupně je zapíše.

### Vstupy

Bez formálních parametrů. Okolním vstupem je CLI argumentový seznam a souborový systém; podrobná tabulka argumentů je v [technickém toku](../../technika/m3-slouceni-externich-potvrzeni.md#argumenty-a-vystupy).

**Výstup:** int 0 při dokončení bez výjimky, včetně reportového NO_GO. Argparse nebo nechycená chyba mohou běh ukončit jinak; verdict není návratový kód.

### Postup a větve

Načte argumenty Path/nargs=4, zavolá compose. Přes canonical_json připraví manifest bytes, vloží jeho souborový sha256_hex do report.manifest_artifact_sha256 a připraví report JSON. Přes _markdown vytvoří text, nahradí CRLF za LF a přidá LF; _svg(report) připraví SVG bytes. Teprve po vytvoření všech payloadů zapíše manifest, JSON, Markdown a SVG přes verified_atomic_write v tomto pořadí. Vytiskne sort_keys=True JSON souhrnu s verdictem, raw passing_external_studies a dvěma artifact otisky. Nakonec vrací 0.

**Vedlejší účinky:** Při skutečném běhu čte argumenty a vstupy compose, zapisuje čtyři cíle a stdout. Per-file atomic helper je převzatý kontext; čtyři volání nejsou společná transakce. Tato dokumentace CLI nevyvolala a žádné výstupy aplikace nevytvořila.

**Chyby a meze:** Žádný vlastní catch/retry/rollback/dry-run/lock nebo timeout. Argparse má vlastní SystemExit pro chybné argumenty/help. Pozdější write chyba neodstraňuje dřívější dokončené soubory. Kolize výstupních cest se zde zvlášť nevaliduje. Import _svg má pouze omezený deklarovaný kontrakt, nikoli novou úplnou kontrolu jeho těla.

**Návaznosti:** Module entry598–599 s raise SystemExit(main()); přímé volání main by mělo stejné argumentové a I/O účinky. compose a render/atomic závislosti; žádná doložená běžná mobilní UI cesta.

**Čas a souběh:** Vlastní sekvence je synchronní: nejprve všechny čtyři payloady, potom čtyři oddělené zápisy a stdout. Souběžný druhý proces či změna vstupů nejsou tímto tělem zamčené.

**Příklad / kontrola — NOT_EXECUTED:** V ručně odvozené variantě uspějí první dva zápisy a třetí selže: první dva mohou zůstat, SVG se nezapíše a souhrn se nevytiskne. Jiná varianta NO_GO bez chyb přesto vrací 0. Žádné I/O se pro příklad neprovádělo.

## Stav ověření

Příklady jsou ruční očekávání ze zdroje. Nejde o spuštěné testy, skutečné výzkumné výsledky, ověření soukromí nebo licencí ani klinické schválení. Výzkumný verdikt a návratový kód CLI mají různé významy; podrobnosti rozlišuje [technická příručka](../../technika/m3-slouceni-externich-potvrzeni.md).
