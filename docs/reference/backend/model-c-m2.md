# Model C: úplná reference chráněného protokolu M2

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-m2.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 58 úspěšných kontrol. Současný main byl spuštěn jen po skutečné odmítnutí historického labelu před vstupy. Samostatné původní helpery provedly malé skutečné sklearn/LightGBM fity, predikce a opakované hodnocení výhradně vymyšlených dat. Žádný skutečný holdout ani hlavní běh za závorou se neprováděl.


## `backend/scripts/model_c_m2_sealed_holdout.py` — celý modul


<a id="symbol-e7531935bc51e565"></a>

### `_canonical_value_hash`

Identita `SYMBOL-e7531935bc51e565`.

```python
_canonical_value_hash(value: object) -> str
```

Předá libovolnou hodnotu kanonické JSON serializaci a vrátí její SHA s prefixem.

**Účinky, chyby a čas:** Čisté; ne-JSON hodnoty nebo nepovolené nečíselné hodnoty podléhají chybám serializátoru.

**Návaznosti a ověření:** Otisky seznamů osob, katalogu příznaků a protokolu.


<a id="symbol-0c538b290e211e0b"></a>

### `final_calibration_subjects`

Identita `SYMBOL-0c538b290e211e0b`.

```python
final_calibration_subjects(study: str, development_subjects: Sequence[str]) -> tuple[str, ...]
```

Seřadí stringová ID podle SHA protokolu/studie/osoby a vybere min(max(2,ceil(0,2N)),max(1,N−2)) prvních.

**Účinky, chyby a čas:** Čisté, bez labelů, bez deduplikace. Pro malé N neplatí vždy minimum dvou; prázdný vstup vrátí prázdno.

**Návaznosti a ověření:** Finální oddělená vývojová kalibrace. Ověřeno N0–5/10/11, permutace vstupu a duplicity.


<a id="symbol-3dfc36826a73910f"></a>

### `final_calibration_subjects.lambda#1`

Identita `SYMBOL-3dfc36826a73910f`.

```python
lambda subject
```

Pro osobu vrátí bajtový SHA klíč zahrnující pevný final-calibration prefix a studii.

**Účinky, chyby a čas:** Čistý callback; deterministické pořadí nevybírá osoby podle výsledku.

**Návaznosti a ověření:** Pořadí finální kalibrační role a jejích otisků.


<a id="symbol-cc36abff2142188a"></a>

### `_verify_lineage`

Identita `SYMBOL-cc36abff2142188a`.

```python
_verify_lineage(args: argparse.Namespace) -> dict
```

Spočte sedm otisků M0/M1-v2/zdrojové tabulky a porovná s pevně očekávaným historickým původem.

**Účinky, chyby a čas:** Čte všechny uvedené soubory, nesoulad RuntimeError; není obecný validátor libovolně nových dat. Nekontroluje label sám.

**Návaznosti a ověření:** V main až za současnou závorou labelu. Ověřeno odmítnutí vymyšlených souborů, skutečné výzkumné vstupy se nečetly.


<a id="symbol-c1b4534767039375"></a>

### `_verify_frozen_spec`

Identita `SYMBOL-c1b4534767039375`.

```python
_verify_frozen_spec(path: Path) -> dict
```

Zkontroluje celý SHA JSON, implementační hash katalogu 51, shodu katalogu v JSON, C logistiky, vyjmenované LightGBM parametry, bootstrap počet/seed, minimum studií a freeze flag.

**Účinky, chyby a čas:** Čte specifikaci; nesoulad RuntimeError. Neprovádí require_historical_label_lineage a neporovnává všechny sdílené konstanty, např. kalibrační meze či final-calibration fraction.

**Návaznosti a ověření:** Skutečně ověřena historická platná specifikace, chybný hash/C a nezachycení změny lokální kopie kalibračních mezí. Původní aplikace beze změny.


<a id="symbol-4f9b0bbd81766b71"></a>

### `_model_logical_hash`

Identita `SYMBOL-4f9b0bbd81766b71`.

```python
_model_logical_hash(models: Mapping[str, object]) -> str
```

Hashem spojí median imputer, standardizaci, koeficienty/intercept/třídy logistiky, obě Platt kalibrace, text LightGBM stromů, rizika pravidla a base-rate.

**Účinky, chyby a čas:** Čisté čtení fit objektů; chybějící atributy/klíče propaguje. Nevytváří registry bundle ani obecnou serializaci všech parametrů.

**Návaznosti a ověření:** Pre-open identita fitu; skutečně provedeno na malém reálném fitu knihoven a ověřena změna při jiné base-rate.


<a id="symbol-7a180fdb47f46be1"></a>

### `_model_logical_hash.update`

Identita `SYMBOL-7a180fdb47f46be1`.

```python
update(name: str, value: object) -> None
```

Přidá do uzavřeného digest jméno, oddělovač a buď dtype/shape/bajty ndarray, nebo string jiného objektu.

**Účinky, chyby a čas:** Mění pouze lokální hash. Pořadí volání je součástí identity.

**Návaznosti a ověření:** Pomocník logického otisku, ne diskový zápis.


<a id="symbol-9803a673e67bc494"></a>

### `_fit_final_models`

Identita `SYMBOL-9803a673e67bc494`.

```python
_fit_final_models(*, study: str, arrays: Mapping[str, np.ndarray], development_subject_ids: Sequence[str]) -> tuple[dict[str, object], dict]
```

Vyžaduje přesnou množinu summary vývojových osob, deterministicky oddělí finální fit/kalibraci, ověří neprázdné obě třídy a fitne v2 modely; vrátí modely a split s hashi.

**Účinky, chyby a čas:** Učení v paměti, RuntimeError pro nesoulad osob, neplatné role, prázdno či jedinou třídu. Předpokládá konzistenci summary a příkladových osob; cizí příklady mimo obě masky samy nefitují.

**Návaznosti a ověření:** Skutečný malý sklearn/LightGBM fit 20 vymyšlených osob:16 fit/4 kalibrace. Nejde o opakování historického holdoutu.


<a id="symbol-c5a584d7f33fd326"></a>

### `_exclusive_write_ledger`

Identita `SYMBOL-c5a584d7f33fd326`.

```python
_exclusive_write_ledger(path: Path, payload: bytes) -> None
```

Vytvoří nový deník přes O_CREAT/O_EXCL, zapíše bajty, flush/fsync, zavře descriptor a porovná readback.

**Účinky, chyby a čas:** Diskový zápis, existující cíl FileExistsError, nesoulad readback RuntimeError. Při chybě může nový soubor zůstat; neodstraňuje doklad pokusu.

**Návaznosti a ověření:** Před první raw scan; skutečně ověřeno první vytvoření a odmítnutí druhého při zachování obsahu v DOC.


<a id="symbol-d078e2932cb0113a"></a>

### `_surface_key`

Identita `SYMBOL-d078e2932cb0113a`.

```python
_surface_key(*, study: str, source_sha: str, holdout_subject_ids: Sequence[str], model_hash: str) -> str
```

Hashem spojí verziM2, spec SHA, studii, source SHA, kanonický uspořádaný seznam holdout ID, modelový hash a label.

**Účinky, chyby a čas:** Čisté; pořadí stejných ID mění klíč. Není nový důkaz, že seznam nebyl dříve otevřen.

**Návaznosti a ověření:** Pojmenování NPZ s predikcemi; ověřena citlivost na model a pořadí ID.


<a id="symbol-fc10c05d162f4481"></a>

### `_build_prediction_surface`

Identita `SYMBOL-fc10c05d162f4481`.

```python
_build_prediction_surface(*, study: str, arrays: Mapping[str, np.ndarray], holdout_subject_ids: Sequence[str], models: Mapping[str, object]) -> dict[str, np.ndarray]
```

Vyžaduje přesnou summary množinu holdout ID a příkladové osoby jen z této množiny; predikuje čtyři modely, odmítne nekonečné/NaN výstupy a sestaví labely, predikce, časy, osoby a auditní strata.

**Účinky, chyby a čas:** Predikce bez fitu, RuntimeError pro porušení množin/konečnosti. Vrací nová pole, ale neoznačí je nezapisovatelná. Neobsahuje vstupní features ani modely.

**Návaznosti a ověření:** Skutečně provedeno s malým fit objektem na vymyšlených testovacích ID; dtype 64 a chybové větve ověřeny.


<a id="symbol-63c070326ed31e21"></a>

### `_evaluate_surface`

Identita `SYMBOL-63c070326ed31e21`.

```python
_evaluate_surface(*, study: str, surface: Mapping[str, np.ndarray]) -> dict
```

Z pevné predikční tabulky spočte metriky, CI proti třem základům, šest povinných kontrol a citlivostní rozbor; prázdný/jednotřídní label vrací NOT_EVALUABLE_ONE_CLASS.

**Účinky, chyby a čas:** Žádné učení ani načítání kohorty. Celé chybějící CI=False; existující None mez vyvolá TypeError. One-class holdout_subject_count bere osoby z příkladů, běžná větev ze summary.

**Návaznosti a ověření:** Dvě původní evaluace syntetické tabulky byly byte-identické. Skutečně ověřeno chybějící CI, jedna třída, prázdno, ≥2 U a šest podmínek.


<a id="symbol-ed6b0164e7606435"></a>

### `_evaluate_all_surfaces`

Identita `SYMBOL-ed6b0164e7606435`.

```python
_evaluate_all_surfaces(surfaces: Mapping[str, Mapping[str, np.ndarray]]) -> dict[str, dict]
```

Ve fixním pořadí čtyř studií zavolá _evaluate_surface pro každou předanou tabulku.

**Účinky, chyby a čas:** Čisté výpočty; chybějící studie KeyError. Nepooluje a nedělá nový scan.

**Návaznosti a ověření:** Hlavní srovnání dvou vyhodnocení stejných polí; skutečně ověřeny všechny čtyři i chybějící vstup.


<a id="symbol-c75380c0731f7e51"></a>

### `_report_markdown`

Identita `SYMBOL-c75380c0731f7e51`.

```python
_report_markdown(report: Mapping) -> str
```

Vytvoří per-study výsledek i větev jediné třídy, bootstrap, kalibraci, citlivost, freeze a licence.

**Účinky, chyby a čas:** Čisté formátování s koncovým LF; obecné věty o jediném otevření a reprodukovatelnosti nejsou samostatným auditem. Sekundární srovnání není gate.

**Návaznosti a ověření:** Obě větve skutečně vykresleny nad vymyšleným reportem. Renderer sám nic nepovoluje.


<a id="symbol-ad3621012678bcdd"></a>

### `_output_paths`

Identita `SYMBOL-ad3621012678bcdd`.

```python
_output_paths(args: argparse.Namespace) -> tuple[Path, ...]
```

Vrátí šest cest: pre-open, ledger, reportJSON/MD, split a manifest.

**Účinky, chyby a čas:** Čisté čtení args, bez validace odlišnosti cest či obsahu.

**Návaznosti a ověření:** Prvotní ochrana proti přepsání jednorázového výsledku; počet a pořadí staticky/za běhu ověřeny.


<a id="symbol-335f703b14ee8fb0"></a>

### `_refuse_existing_outputs`

Identita `SYMBOL-335f703b14ee8fb0`.

```python
_refuse_existing_outputs(args: argparse.Namespace) -> None
```

Odmítne existenci kterékoli ze šesti výstupních cest nebo samotného surface_dir.

**Účinky, chyby a čas:** Read-only existence; i prázdný adresář vyvolá RuntimeError. Platí pro předané místní cesty, ne pro globální historii všech běhů.

**Návaznosti a ověření:** Před kontrolou labelu. Skutečně ověřeny čisté cesty, existující ledger a prázdný surface adresář.


<a id="symbol-ba1871435c7354fd"></a>

### `main`

Identita `SYMBOL-ba1871435c7354fd`.

```python
main() -> int
```

Vyžaduje právě jeden režim, odmítne existující výstupy a dnešním require_historical_label_lineage zastaví protokol před vstupy. Zachovaný další postup ověřuje původ/GO, fitne development, zapisuje pre-open a exklusivní ledger, jednou skenuje čtyři holdouty, dvakrát hodnotí jednu surface a dokončuje reporty/ledger.

**Účinky, chyby a čas:** Dnes RuntimeError i preflight kvůli jinému labelu. Za závorou je vývojová cache, fit, soukromá NPZ a více jednotlivých atomických výstupů, bez transakce/resume. Preflight kandidát manifestu jen vypíše, cache by zapisovat mohl.

**Návaznosti a ověření:** Skutečně provedeny jen původní počáteční odmítací větve a ověřen přesný důvod lineage; zbytek úplně přečten. Pojistka nebyla obcházena, žádný reálný holdout otevřen, serving false.
