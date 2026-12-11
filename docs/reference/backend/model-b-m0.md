# Model B M0 a osobní export: úplná reference

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-m0.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 76 syntetických kontrol splitu, podpory, souhrnů a celé vstupní kontroly exportní hlavičky. Hlavní M0 a jeho Markdown renderer byly celé přečteny, ale nebyly spuštěny nad skutečnými daty. [Výklad exportní hlavičky](../../vyvoj/osobni-vyzkumny-export.md).


## `backend/services/research_export_manifest.py` — celý modul


<a id="symbol-5093034361306cf7"></a>

### `personal_export_user_ids`

Identita `SYMBOL-5093034361306cf7`; zdroj `backend/services/research_export_manifest.py:69–87` (HEAD `aed4a67c6`).

```python
personal_export_user_ids(environ: Mapping[str, str] | None = None) -> frozenset[int]
```

Vrátí čísla účtů, jejichž data osobní výzkumný export nese. Čte je z proměnné prostředí `PERSONAL_EXPORT_USER_IDS` (F0 skupina D, 3. 11. 2026; dřív pevně účet 1).

**Účinky, chyby a čas:** Čte jen předané mapování, jinak `os.environ`. `config.Settings` záměrně nepoužívá, aby kontrola fungovala i u výzkumných skriptů mimo server. Středník bere jako čárku a prázdné položky po oříznutí přeskočí. Každá jiná položka musí být kladné celé číslo zapsané číslicemi, jinak funkce vyvolá `ValueError` s textem neplatné položky; nic tiše nevynechá. Prázdná nebo nenastavená proměnná vrátí prázdnou množinu, tedy „nikdo“. Nic nezapisuje a neověřuje, že účty existují.

**Návaznosti a ověření:** Volá ji `require_personal_export_manifest`, když volající nepředá `expected_user_ids`. `ValueError` tam převede na chybu hlavičky a prázdnou množinu odmítne. Popis vychází z ručního čtení zdroje; funkce ani testy se nespouštěly.


<a id="symbol-8c08a5b677cb7549"></a>

### `ResearchExportManifestError`

Identita `SYMBOL-8c08a5b677cb7549`.

```python
ResearchExportManifestError(ValueError)
```

Specializovaný ValueError označující odmítnutí osobního výzkumného exportu.

**Účinky, chyby a čas:** Vlastní tělo nepřidává konstruktor ani I/O; dědí standardní chování výjimky.

**Návaznosti a ověření:** Skript musí chybu propagovat a nepokračovat k práci s neověřenými CSV.


<a id="symbol-7d40a96270d13cc7"></a>

### `_fail`

Identita `SYMBOL-7d40a96270d13cc7`.

```python
_fail(export_dir: Path, reason: str) -> ResearchExportManifestError
```

Sestaví doménovou výjimku s cestou složky, konkrétním důvodem a odkazem na exportní postup.

**Účinky, chyby a čas:** Pouze vytvoří objekt výjimky, sama jej nevyvolává; cesta ve zprávě může být neveřejná.

**Návaznosti a ověření:** Jednotná diagnostika všech nevyhovujících podmínek hlavičky.


<a id="symbol-26fd9abc9a32778c"></a>

### `export_dir_has_data`

Identita `SYMBOL-26fd9abc9a32778c`.

```python
export_dir_has_data(export_dir: Path) -> bool
```

Vrátí, zda jde o složku obsahující alespoň jednu přímou položku odpovídající *.csv.

**Účinky, chyby a čas:** Čte adresářové metainformace, nikoli tabulkové řádky. Neověřuje úplnost exportu ani samotnou hlavičku.

**Návaznosti a ověření:** M0 rozlišuje povinnou osobní bránu od běhu bez CSV. Jiné skripty mohou hlavičku vyžadovat bez této volitelnosti.


<a id="symbol-b0cb56016db0a893"></a>

### `_parse_aware`

Identita `SYMBOL-b0cb56016db0a893`.

```python
_parse_aware(value: Any) -> datetime | None
```

Přijme neprázdný ISO řetězec s pásmem, normalizuje Z a vrátí UTC datetime; jinak None.

**Účinky, chyby a čas:** Čisté; neplatný formát ani chybějící offset zde samy nevyvolají doménovou chybu.

**Návaznosti a ověření:** Volající promění None v odmítnutí created_at nebo consent_checked_at.


<a id="symbol-9c32e716150c7713"></a>

### `_file_sha256`

Identita `SYMBOL-9c32e716150c7713`.

```python
_file_sha256(path: Path) -> str
```

Po blocích 1 MiB spočte SHA souboru s prefixem sha256: a malými hex znaky.

**Účinky, chyby a čas:** Pouze čte bajty; chyby čtení propouští.

**Návaznosti a ověření:** Porovnání každého CSV s deklarací hlavičky, bez zpracování jeho klinických řádků.


<a id="symbol-c1105039d5062fba"></a>

### `_file_sha256.lambda#1`

Identita `SYMBOL-c1105039d5062fba`.

```python
lambda 
```

Přečte další blok 1 MiB z otevřeného souboru.

**Účinky, chyby a čas:** Posouvá pouze čtecí pozici souboru; prázdné bajty ukončí iterátor.

**Návaznosti a ověření:** Paměťově omezené hashování velkého exportu.


<a id="symbol-038796dd65a6a68f"></a>

### `_check_subject`

Identita `SYMBOL-038796dd65a6a68f`.

```python
_check_subject(export_dir: Path, index: int, subject: Any, created_at: datetime) -> int
```

Vyžádá objekt s kladným int ID, účelem model_training, stavem granted, kontrolou do ±24 h od vytvoření a přesným False potlačení.

**Účinky, chyby a čas:** Čisté; nesplnění vyvolá ResearchExportManifestError. Bool není platné ID; kontrola souhlasu smí být v povoleném okně i po vytvoření. DB ani podpis se neověřuje.

**Návaznosti a ověření:** Vrátí ID pro kontrolu unikátnosti a shody celé očekávané množiny účtů.


<a id="symbol-bbdeee6c81a11ca3"></a>

### `require_personal_export_manifest`

Identita `SYMBOL-bbdeee6c81a11ca3`.

```python
require_personal_export_manifest(export_dir: Path, *, expected_schema_version: str=PERSONAL_EXPORT_SCHEMA_VERSION, now: datetime | None=None, max_age: timedelta=MAX_EXPORT_AGE, expected_user_ids: frozenset[int] | None=None) -> dict
```

Ověří složku, JSON, verze, stáří/čas, účty, přesný seznam CSV a obsahové hashe; vrátí krátký souhrn bez jednotlivých ID.

**Účinky, chyby a čas:** Pouze čtení. Chybné podmínky doménová výjimka, souborové chyby mohou projít samostatně. Výchozí 30 dní/10 min. Očekávané účty bez předaného `expected_user_ids` čte `personal_export_user_ids()` z proměnné prostředí `PERSONAL_EXPORT_USER_IDS` (F0 skupina D, 3. 11. 2026; dřív pevně účet 1). Neplatná položka vede na chybu hlavičky, prázdná nebo nenastavená proměnná na chybu „není nastavené PERSONAL_EXPORT_USER_IDS“. Hlavička je deklarace bez živé DB a elektronického podpisu.

**Návaznosti a ověření:** Vstupní brána výzkumných skriptů. Nečte skutečné ID z každého CSV a nezajišťuje sledování pozdějšího odvolání souhlasu.


## `backend/scripts/model_b_m0_data_audit.py` — celý modul


<a id="symbol-76639ff2795e37e2"></a>

### `_iso`

Identita `SYMBOL-76639ff2795e37e2`.

```python
_iso(value)
```

Vrátí None nebo ISO text času s nahrazením offsetu +00:00 písmenem Z.

**Účinky, chyby a čas:** Čisté; samo neověřuje časové pásmo ani nepřevádí do UTC.

**Návaznosti a ověření:** Serializace epizod a hranic splitu, jejichž časovou správnost musí zajistit předchozí vrstva.


<a id="symbol-f8aaeba64b4aa683"></a>

### `_pct`

Identita `SYMBOL-f8aaeba64b4aa683`.

```python
_pct(numerator: int, denominator: int) -> float
```

Vrátí procentní podíl na čtyři místa, při nulovém jmenovateli 0.

**Účinky, chyby a čas:** Čisté.

**Návaznosti a ověření:** Podíly je nutné číst s počtem; prázdné riziko 0 není důkaz nulového rizika.


<a id="symbol-5c9e1d2dffd4acb2"></a>

### `_sha256_payload`

Identita `SYMBOL-5c9e1d2dffd4acb2`.

```python
_sha256_payload(payload: bytes) -> str
```

Vypočte SHA dodaných bajtů a přidá prefix sha256:.

**Účinky, chyby a čas:** Čisté, žádné čtení souboru.

**Návaznosti a ověření:** Obsahové otisky serializovaného reportu, splitu a offline sacharidů.


<a id="symbol-4b96c1a4956dfe63"></a>

### `_personal_inventory`

Identita `SYMBOL-4b96c1a4956dfe63`.

```python
_personal_inventory(path: Path, offline_carbs_path: Path) -> dict
```

Zkontroluje názvy pěti povinných souborů, verzi meta, vybrané hlavičky dávek a offline sacharidů; doplní legacy diagnostiku a hash odhadů.

**Účinky, chyby a čas:** Čte adresář/CSV/odhady, nic nepíše. Chybějící soubory jsou stav, souborové/parsing chyby mohou vyvolat výjimku. READY ještě nevaliduje všechny řádky adaptéru.

**Návaznosti a ověření:** Hlavní M0 po úplné sadě s nekompatibilitou zastaví; při chybějících souborech osobní audit zůstane nenaplněn.


<a id="symbol-a099d74c60cb33d7"></a>

### `_read_prior_split`

Identita `SYMBOL-a099d74c60cb33d7`.

```python
_read_prior_split(path: Path, *, initialize: bool=False, canonical_path: Path | None=None) -> dict | None
```

Při běžném opakování ověří čitelný kombinovaný manifest, osobní sealed hranici a dvě neprázdné disjunktní veřejné části se zavřenými outcomes.

**Účinky, chyby a čas:** Čtení JSON; chybějící/poškozený/neúplný prior ValueError. Initialize vrátí None jen pokud neexistuje prior ani kanonický manifest. Vyžaduje sealed osobní část i u veřejného opakování.

**Návaznosti a ověření:** Ochrana historie nezávisle na novém output path. PENDING_REQUIRED_EXPORT není přijatelný prior.


<a id="symbol-c7406ad1f9e0310d"></a>

### `_freeze_personal_split`

Identita `SYMBOL-c7406ad1f9e0310d`.

```python
_freeze_personal_split(actions, source_fingerprint: str, *, prior_split: Mapping | None=None, initialize: bool=False) -> tuple[dict, set[str]]
```

Při první explicitní inicializaci seřadí akce a vyhradí posledních ceil 20%; při opakování drží původní UTC hranici a přepočte přítomné role s embargem.

**Účinky, chyby a čas:** Čisté; bez autorizované inicializace nebo s neplatnou/otevřenou historií ValueError. Pod 5 akcí bez prioru vrací nedostatečný stav bez běžných počtů. Nečte outcomes.

**Návaznosti a ověření:** Development vyžaduje meal+240 ostře před cutoff−30. Shrunk export nesmí zahodit sealed hranici, i když aktuálně neobsahuje žádný holdout.


<a id="symbol-93a46d318ab06fc9"></a>

### `_freeze_personal_split.lambda#1`

Identita `SYMBOL-93a46d318ab06fc9`.

```python
lambda item
```

Klíč dose_at a event_id pro osobní akce.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Chronologický split se neurčuje pořadím souboru nebo výsledkem glykémie.


<a id="symbol-3d1607ca87a020fd"></a>

### `_freeze_personal_split.action_token`

Identita `SYMBOL-3d1607ca87a020fd`.

```python
action_token(value: str) -> str
```

Vrátí prvních 20 hex znaků SHA prefixu, aktuálního source_fingerprint a action_id.

**Účinky, chyby a čas:** Čistá vnořená funkce.

**Návaznosti a ověření:** Token se mění i se zdrojovým otiskem. Není důkazem odstranění všech osobních údajů z manifestu.


<a id="symbol-27f8e603191a4045"></a>

### `_episode_dict`

Identita `SYMBOL-27f8e603191a4045`.

```python
_episode_dict(episode: ModelBEpisode) -> dict
```

Převede dataclass epizodu na slovník a pět časových polí na ISO text.

**Účinky, chyby a čas:** Čisté; jiné hodnoty včetně identit ponechá.

**Návaznosti a ověření:** Detailní veřejné development řádky JSON reportu nejsou automaticky publikačním výtahem.


<a id="symbol-3ff0d9e35d978b61"></a>

### `_episode_summary`

Identita `SYMBOL-3ff0d9e35d978b61`.

```python
_episode_summary(episodes: Sequence[ModelBEpisode]) -> dict
```

Oddělí způsobilé/čisté, rekonstrukční vrstvy, zdroje sacharidů, osoby, denní dobu, rizika, bloky a číselná rozdělení.

**Účinky, chyby a čas:** Čisté; clean filtruje příznak přímo, předpokládá konzistenci dataclass. L1/L2/rapid počítá is True. ai_reconstructed zde znamená libovolný reconstruction_flag.

**Návaznosti a ověření:** Základ M0 brány a rekonstrukčního srovnání; počet jídel není počet nezávislých bloků.


<a id="symbol-dccde90f331c4582"></a>

### `_bottleneck_category`

Identita `SYMBOL-dccde90f331c4582`.

```python
_bottleneck_category(episode: ModelBEpisode) -> str | None
```

Mapuje známé důvody na IOB, vstupní CGM nebo outcome/pokrytí; jinak None.

**Účinky, chyby a čas:** Čisté, pořadí pravidel je významové. Outcome kategorie používá také podřetězec v důvodu.

**Návaznosti a ověření:** Porovnání stejné původní překážky před rekonstrukcí a po ní.


<a id="symbol-43315b5613189301"></a>

### `_reconstruction_rescue_analysis`

Identita `SYMBOL-43315b5613189301`.

```python
_reconstruction_rescue_analysis(strict_episodes: Sequence[ModelBEpisode], *, component_runs: Mapping[str, Sequence[ModelBEpisode]], combined_episodes: Sequence[ModelBEpisode]) -> dict
```

Podle action_id porovná striktní, tři jednotlivé a kombinovaný průchod a vykáže odstranění stupně, způsobilost a čistotu.

**Účinky, chyby a čas:** Čisté; očekává stejné identity a povinné názvy komponent, chybějící data KeyError. Duplicitní action_id se v mapě přepíše.

**Návaznosti a ověření:** Odstraněný původní blokátor může odhalit jiný; záchrana stupně se nesmí vydávat za přijatou epizodu.


<a id="symbol-225b42bc7fc01daf"></a>

### `_reconstruction_rescue_analysis.summarize`

Identita `SYMBOL-225b42bc7fc01daf`.

```python
summarize(results: Mapping[str, ModelBEpisode]) -> dict
```

Pro identity původní kategorie spočte změnu kategorie, eligible/clean a zbylé důvody konkrétního průchodu.

**Účinky, chyby a čas:** Čistá vnořená funkce, pracuje s uzavřeným seznamem action_id; chybějící identita KeyError.

**Návaznosti a ověření:** Sdílený výpočet component-only a combined výsledku, bez sčítání vzájemně se překrývajících záchran.


<a id="symbol-65b831df83ae599a"></a>

### `_numeric_summary`

Identita `SYMBOL-65b831df83ae599a`.

```python
_numeric_summary(values: Iterable[float | None]) -> dict
```

Po odstranění None seřadí float hodnoty a vrátí count/min/medián/max na čtyři místa.

**Účinky, chyby a čas:** Čisté; prázdný souhrn má None, NaN/inf zvlášť nefiltruje.

**Návaznosti a ověření:** Dávky, sacharidy, IOB a TIR musejí být předem validovány v kontraktu.


<a id="symbol-41f69792063a5e9a"></a>

### `_personal_bottleneck_analysis`

Identita `SYMBOL-41f69792063a5e9a`.

```python
_personal_bottleneck_analysis(summary: Mapping, inventory: Mapping) -> dict
```

Sestaví průchod od explicitních vazeb po čisté trojice a pořadí zbylých kategorií; připojí pevné historické srovnání 11 kandidátů/0 čistých.

**Účinky, chyby a čas:** Čisté, očekává potřebné klíče. Historický baseline není nově počítán; i při nulových kategoriích první řazená zůstane primary_bottleneck.

**Návaznosti a ověření:** Diagnostický výstup reportu se nesmí automaticky považovat za měření veškerého uvedeného historického textu.


<a id="symbol-495d3ae06155bfc1"></a>

### `_personal_bottleneck_analysis.lambda#1`

Identita `SYMBOL-495d3ae06155bfc1`.

```python
lambda item
```

Klíč záporný počet a název kategorie.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Seřadí překážky sestupně, při shodě lexikograficky; může vybrat primární kategorii i při samých nulách.


<a id="symbol-a0836c48f62aff7d"></a>

### `_outcome_governance`

Identita `SYMBOL-a0836c48f62aff7d`.

```python
_outcome_governance() -> dict
```

Vrátí pevnou metodickou definici TIR, bezpečnostních/rapid vrstev, alternativ a observačního omezení.

**Účinky, chyby a čas:** Čistá konstrukce mapy, nevyhodnocuje data ani neprovádí klinickou validaci.

**Návaznosti a ověření:** Metodická část reportu musí být čtena spolu s aktuálním tělem kontraktu.


<a id="symbol-25048593c9496a59"></a>

### `_feature_catalog`

Identita `SYMBOL-25048593c9496a59`.

```python
_feature_catalog() -> list[dict]
```

Vrátí šest pevných položek: povinné základní příznaky, volitelný pozdější kontext a zakázanou budoucnost.

**Účinky, chyby a čas:** Čisté, označení validated je katalogový stav verze, nikoli nová kontrola.

**Návaznosti a ověření:** M0 samo nepřepíná položky na approved_for_training ani approved_for_serving.


<a id="symbol-53f56e7c9e9f3ce7"></a>

### `_gate`

Identita `SYMBOL-53f56e7c9e9f3ce7`.

```python
_gate(public_summary: Mapping, personal: Mapping) -> dict
```

Sloučí veřejné a auditované osobní počty, vyhodnotí 9 podmínek a vrátí GO/NO_GO pro observační M1.

**Účinky, chyby a čas:** Čisté. První dvě podmínky jsou konstantní True; další vyžadují osobní audit, 300 trojic, 300 bloků, 15 veřejných osob a 20 L1/L2/rapid. Žádný trénink nespustí.

**Návaznosti a ověření:** M0 report rozlišuje vědecký verdikt od procesního návratového kódu 0; GO není serving ani klinický důkaz.


<a id="symbol-d58f6a0e0ed83ff3"></a>

### `_markdown`

Identita `SYMBOL-d58f6a0e0ed83ff3`.

```python
_markdown(report: Mapping) -> str
```

Z komplexního reportu vytvoří český Markdown s počty, metodikou, split informacemi a hashi.

**Účinky, chyby a čas:** Čistý renderer, nic nepíše. Povinné chybějící klíče mohou KeyError; obsahuje pevné datum a historické formulace i pevné osobní označení.

**Návaznosti a ověření:** Interní report, který vyžaduje kontrolu před publikací. Pro osobní split pod 5 akcí očekává početní pole, která nedostatečný split nemá.


<a id="symbol-aa2d12ae204e4988"></a>

### `main`

Identita `SYMBOL-aa2d12ae204e4988`.

```python
main() -> int
```

Zpracuje cesty, ověří osobní manifest a historii splitu, provede osobní rekonstrukční ablace, veřejný development audit a MetaboNet inventuru, sestaví a zapíše tři artefakty.

**Účinky, chyby a čas:** Čte datové soubory a zapisuje výstupy ověřeně atomicky po jednom v pořadí manifest/JSON/Markdown. Nečte aplikační DB a netrénuje; výchozí cesty nejsou dokumentační workspace. Chyby vstupů nebo zápisů propouští, při NO_GO po úspěšném reportu vrací 0.

**Návaznosti a ověření:** Celá funkce staticky přečtena; při této dokumentaci nebyla spuštěna nad skutečnými daty. RUN_DATE je konstantní červencový údaj, surové holdout řádky mohou adaptéry načíst, ale outcome se počítá jen development akcím.


<a id="symbol-26beab0547af74a1"></a>

### `main.evaluate_personal`

Identita `SYMBOL-26beab0547af74a1`.

```python
evaluate_personal(config: ModelBContractConfig) -> list[ModelBEpisode]
```

Se stejnými vývojovými action_id a CGM relacemi zavolá evaluator pro předanou rekonstrukční konfiguraci.

**Účinky, chyby a čas:** Vnořený paměťový výpočet nad již načteným exportem, bez samostatného zápisu či výběru holdoutu.

**Návaznosti a ověření:** Použije se pro striktní, tři component-only a jeden combined průchod; tím je zajištěna porovnatelnost identit mezi ablacemi.
