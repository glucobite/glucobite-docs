# Model C: úplná reference historického protokolu M3

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-m3.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 67 úspěšných kontrol původních scannerů, metrik, bootstrapu, pásem, metadat, otisků, syntetických NPZ a Markdown rendereru. Main se skutečně zastavil na historickém label guardu před vstupy. Predikční pomocník měl explicitně vymyšlený prediktor. Reálné M2 soubory, kohorty, fit modelů, SVG renderer a hlavní běh za závorou se neprováděly.


## `backend/scripts/model_c_m3_cross_cohort.py` — celý modul


<a id="symbol-25d29f02b7132a6a"></a>

### `_canonical_value_hash`

Identita `SYMBOL-25d29f02b7132a6a`.

```python
_canonical_value_hash(value: object) -> str
```

Kanonicky serializuje JSON hodnotu a vrátí její SHA s prefixem.

**Účinky, chyby a čas:** Čisté, chyby serializace propaguje.

**Návaznosti a ověření:** Seznam externích osob a shoda s protokolem.


<a id="symbol-ff4861d245b41e37"></a>

### `_require_historical_label_lineage`

Identita `SYMBOL-ff4861d245b41e37`.

```python
_require_historical_label_lineage() -> None
```

Porovná současný label s historickou v1 a při rozdílu vyvolá RuntimeError s požadavkem nové přezkoumané lineage.

**Účinky, chyby a čas:** Žádné I/O, nic neobchází ani nepřepisuje. V dnešním stavu vždy odmítne historický M3 běh.

**Návaznosti a ověření:** Skutečně ověřeno přímo i přes main před čtením vstupů; External data remains closed.


<a id="symbol-68434171c9a0075c"></a>

### `_verify_frozen_spec`

Identita `SYMBOL-68434171c9a0075c`.

```python
_verify_frozen_spec(path: Path) -> dict
```

Kontroluje celý hash specifikace, freeze flag, zákaz surový M2 scan, přesné tři externí studie, otisk Loop modelu a pevné risk bands.

**Účinky, chyby a čas:** Čte JSON, explicitní nesoulad RuntimeError. Historický label nekontroluje zde a neporovnává samostatně každou runtime mez.

**Návaznosti a ověření:** Původní specifikace i odmítnutí jiného hashe skutečně ověřeny; main má předcházející label guard.


<a id="symbol-a2312d6d9d1cc405"></a>

### `_verify_lineage`

Identita `SYMBOL-a2312d6d9d1cc405`.

```python
_verify_lineage(args: argparse.Namespace) -> dict
```

Porovná devět pevných historických SHA a vyžaduje M2 deník OPENED_ONCE_COMPLETE s jedním pokusem, bez druhého scanu/doladění.

**Účinky, chyby a čas:** Čte soubory včetně celého source SHA, strukturální chyby propaguje; nesoulad RuntimeError. Hash bajtů není nové outcome vyhodnocení.

**Návaznosti a ověření:** Celé tělo přečteno, skutečné M2 vstupy/ledger se neotevíraly. Provádí se až za label guardem.


<a id="symbol-dead4e35c3165217"></a>

### `_find_surface_by_hash`

Identita `SYMBOL-dead4e35c3165217`.

```python
_find_surface_by_hash(directory: Path, expected_sha: str) -> Path
```

Setřídí NPZ v daném adresáři, spočte jejich SHA a vyžaduje právě jeden soubor shodný s očekáváním.

**Účinky, chyby a čas:** Čte všechny kandidátní soubory; nula i více shod RuntimeError. Název souboru sám nerozhoduje.

**Návaznosti a ověření:** Původní M2 povrchy podle manifestu; skutečně ověřena nenalezená i dvojitá syntetická shoda.


<a id="symbol-6812dcf7da35820e"></a>

### `_load_npz_surface`

Identita `SYMBOL-6812dcf7da35820e`.

```python
_load_npz_surface(path: Path) -> dict[str, np.ndarray]
```

Načte NPZ s allow_pickle=False, kopíruje všechna pole kromě cache_key.

**Účinky, chyby a čas:** Čte disk, strukturální chyby propaguje, samotný klíč ani vlastní schema nevaliduje.

**Návaznosti a ověření:** Ověření původu zajišťuje vyšší loader file/logical hashem. Syntetické načtení provedeno.


<a id="symbol-450d527db8f5cbf7"></a>

### `_load_verified_m2_surfaces`

Identita `SYMBOL-450d527db8f5cbf7`.

```python
_load_verified_m2_surfaces(*, directory: Path, manifest: Mapping) -> tuple[dict[str, dict[str, np.ndarray]], dict[str, str]]
```

Pro čtyři M2 studie nalezne soubor podle SHA, načte jej a porovná logický hash; vrátí pole a relativní cesty vůči repo root.

**Účinky, chyby a čas:** Read-only; neshoda RuntimeError, cesta mimo repo root může ValueError. Nevytváří nové raw labely.

**Návaznosti a ověření:** Čtyři vymyšlené NPZ skutečně načteny, chybný logický hash odmítnut. Skutečné historické surfaces se nečetly.


<a id="symbol-cab2347676c4169c"></a>

### `_selected_external_subject_ids`

Identita `SYMBOL-cab2347676c4169c`.

```python
_selected_external_subject_ids(parquet: Path, study: str) -> tuple[str, ...]
```

Arrow přečte ID pro studii s platným bolus >0, deduplikuje/setřídí stringy a porovná pevný počet i kanonický hash.

**Účinky, chyby a čas:** Čte metadata z Parquet, nepočítá CGM outcome. Nemá zvláštní kontrolu konečnosti kladné hodnoty ani identity napříč studiemi. Nesoulad RuntimeError.

**Návaznosti a ověření:** Před externími outcomes; původní počet odmítl vymyšlenou tabulku. Samotný výběr ověřen s výslovnou lokální náhradou očekávaných ID/hashů pouze v testu.


<a id="symbol-533332ac990a3288"></a>

### `age_band`

Identita `SYMBOL-533332ac990a3288`.

```python
age_band(age: float | None) -> str
```

Vrátí unknown pro None/nekonečný věk; jinak <18, [18,40), [40,65), ≥65.

**Účinky, chyby a čas:** Čisté, záporný konečný věk spadne pod 18, nevalidní typ může TypeError.

**Návaznosti a ověření:** Pouze reportové skupiny. Hraniční rovnosti a missing skutečně ověřeny.


<a id="symbol-5dbb2bba8389647f"></a>

### `therapy_group`

Identita `SYMBOL-5dbb2bba8389647f`.

```python
therapy_group(*, modalities: Sequence[str], algorithms: Sequence[str], devices: Sequence[str]) -> str
```

Unikátní texty modality/algoritmu/zařízení spojí a převede na malá písmena; prioritně rozpozná AID, pak MDI, pak SAP, jinak unknown.

**Účinky, chyby a čas:** Čisté substring pravidlo, ne lékařská validace. AID/Control-IQ má přednost před MDI/SAP.

**Návaznosti a ověření:** Výsledková skupina osoby, nikoli modelový příznak; priority a chybějící metadata ověřeny.


<a id="symbol-b7a65f91584f149c"></a>

### `_day_fingerprints`

Identita `SYMBOL-b7a65f91584f149c`.

```python
_day_fingerprints(*, study: str, subject_id: str, times_ns: np.ndarray, cgm_mgdl: np.ndarray) -> tuple[tuple[str, str], ...]
```

Z konečného CGM za den vezme nejméně 100 unikátních časů, po řazení ponechá u shodného času minimum a hashuje relativní celé sekundy a hodnoty na 6 míst.

**Účinky, chyby a čas:** Čisté. Nevaliduje rozsah CGM; datum a absolutní začátek do hash nevkládá. Vrátí digest a study:subject, bez přímého ID data.

**Návaznosti a ověření:** Audit přesných denních průběhů; ověřeno minimum 100, pořadí, posun dne a duplicitní minimum.


<a id="symbol-32cc5fbd4b2ce207"></a>

### `_scan_external_once`

Identita `SYMBOL-32cc5fbd4b2ce207`.

```python
_scan_external_once(parquet_path: str, study: str, subject_ids: tuple[str, ...]) -> dict[str, np.ndarray]
```

Po souvislých vybraných osobách načte osm sloupců, sestaví původní v2 příklady, reportové věkové/léčebné skupiny a denní otisky; příklady seřadí osoba/čas.

**Účinky, chyby a čas:** Čte Parquet, odmítá opakovaně dokončená či chybějící ID. Textové a číselné typy mají pevné šířky. Konečný věk bere ze všech unikátních hodnot osoby, nikoli z konkrétního času dávky.

**Návaznosti a ověření:** Skutečný Arrow a builder na nových syntetických datech; šířka 51, metadata, filtrace a chybové větve ověřeny.


<a id="symbol-96f20f0e47f86562"></a>

### `_scan_external_once.flush`

Identita `SYMBOL-96f20f0e47f86562`.

```python
flush() -> None
```

Sloučí čas/CGM/bolus aktuální osoby, vytvoří builder výsledek, medián unikátních věků, prioritní terapii a denní otisky, pak vyprázdní bloky/metadata.

**Účinky, chyby a čas:** Mění uzavřené seznamy a nonlocal mapy. Nekonečné věky vynechá, nečíselný neprázdný text může ValueError. None current_id je no-op.

**Návaznosti a ověření:** Nepřímo provedeno skutečným scannerem. Mnoho věků10 a jeden 70 dalo reportovou skupinu podle mediánu 40.


<a id="symbol-6eefe0ed5bcd511a"></a>

### `_build_external_surface`

Identita `SYMBOL-6eefe0ed5bcd511a`.

```python
_build_external_surface(*, arrays: Mapping[str, np.ndarray], model: Mapping[str, object]) -> dict[str, np.ndarray]
```

Použije již fitnutý Loop model k predikci, zkopíruje všechna vstupní pole kromě features a doplní predikční vektory float64.

**Účinky, chyby a čas:** Žádný nový fit. Na rozdíl od M2 samostatně neověří konečnost predikcí ani množinu osob; NumPy pole nezamkne proti zápisu.

**Návaznosti a ověření:** Ověřeno pouze s výslovným syntetickým prediktorem včetně přeneseného NaN; skutečný model ani kohorta se zde netrénovaly.


<a id="symbol-783632f5eaafecba"></a>

### `_risk_band_panel`

Identita `SYMBOL-783632f5eaafecba`.

```python
_risk_band_panel(labels: np.ndarray, probabilities: np.ndarray) -> dict
```

Rozdělí pravděpodobnosti do pěti pevných pásem, spočte četnosti/průměry/chyby a požaduje alespoň jedno podporované pásmo a průchod všech podporovaných.

**Účinky, chyby a čas:** Čisté. Podpora≥200/20, chyba i podhodnocení≤3pp. Unsupported má gateNone; NaN/mimo 0–1 do pásem nespadnou. Prázdné souhrnyNone.

**Návaznosti a ověření:** Skutečně ověřeny všechny hranice, minimální podpora, prázdné/unsupported a překročení chyby.


<a id="symbol-0ba87648f87c989f"></a>

### `_subset_panel`

Identita `SYMBOL-0ba87648f87c989f`.

```python
_subset_panel(*, labels: np.ndarray, predictions: Mapping[str, np.ndarray], subjects: np.ndarray, selected: np.ndarray) -> dict
```

Nad maskou původních predikcí spočte metriky, bootstrap a dvě CI plus tři kalibrační kontroly; prázdná/jednotřídní podmnožina je NOT_EVALUABLE.

**Účinky, chyby a čas:** Žádný refit. Celé chybějící srovnání False, nečíselná mez může TypeError. Zarovnání polí předpokládá.

**Návaznosti a ověření:** Clean <2 U i tři další následné inzulinové vrstvy; skutečně provedeno na vymyšlených predikcích.


<a id="symbol-cef871e0b9b56899"></a>

### `_subgroup_calibration`

Identita `SYMBOL-cef871e0b9b56899`.

```python
_subgroup_calibration(*, labels: np.ndarray, probabilities: np.ndarray, groups: np.ndarray) -> dict[str, dict]
```

Pro každou stringovou skupinu vypočte počty a podporu ≥500/20; kalibraci vrátí pro neprázdnou směs obou tříd i při nižší podpoře.

**Účinky, chyby a čas:** Čisté. Podporovaná jednotřídní skupina má calibrationNone. Reportové skupiny nemění model ani globální gate.

**Návaznosti a ověření:** Věk a terapie; ověřeno minimum a jednotřídní podporovaná skupina.


<a id="symbol-96c347ae3ab3df18"></a>

### `_prediction_mapping`

Identita `SYMBOL-96c347ae3ab3df18`.

```python
_prediction_mapping(surface: Mapping[str, np.ndarray]) -> dict[str, np.ndarray]
```

Z tabulky vybere čtyři vektory base-rate/pravidlo/logistika/LightGBM.

**Účinky, chyby a čas:** Čisté reference na pole, ne kopie ani validace. Chybějící klíč KeyError.

**Návaznosti a ověření:** Společný vstup metrik M2 i externího panelu.


<a id="symbol-2c6d6c7f4b76b588"></a>

### `_evaluate_m2_surface`

Identita `SYMBOL-2c6d6c7f4b76b588`.

```python
_evaluate_m2_surface(*, study: str, surface: Mapping[str, np.ndarray], m2_report: Mapping) -> dict
```

Znovu spočte metriky i bootstrap a vyžaduje přesnou kanonickou shodu s M2 reportem; přidá risk bands, tři kalibrační kontroly, clean<2U a následná strata.

**Účinky, chyby a čas:** Bez fitu/scanu. Neshoda metrik/CI RuntimeError; předpokládá původní hodnotitelnou strukturu. Kalibrační průchod vyžaduje i podporovaná bezpečná pásma.

**Návaznosti a ověření:** Skutečně provedeno s novým syntetickým reportem a tabulkou; změněná původní metrika odmítnuta. Historický report nepřepočítán.


<a id="symbol-c6461dd3c34103c2"></a>

### `_evaluate_external_surface`

Identita `SYMBOL-c6461dd3c34103c2`.

```python
_evaluate_external_surface(*, study: str, surface: Mapping[str, np.ndarray]) -> dict
```

Pro obě třídy spočte metriky/CI/kalibraci/pásma/podskupiny/následná strata a devět podmínek; prázdná/jednotřídní data označí NOT_EVALUABLE.

**Účinky, chyby a čas:** Čisté hodnocení, bez učení. Podpora≥8 osob/500 oken/20 pozitivních; dvě kladné dolní CI, tři kalibrace a safe bands. LightGBM není veto.

**Návaznosti a ověření:** Skutečně provedeno nad 600 vymyšlenými řádky 10 osob, hranice následných dávek a jednotřídní větev ověřeny.


<a id="symbol-95609abaf34b505d"></a>

### `_duplicate_day_audit`

Identita `SYMBOL-95609abaf34b505d`.

```python
_duplicate_day_audit(surfaces: Mapping[str, Mapping[str, np.ndarray]]) -> dict
```

Sesbírá day hashe a study:subject klíče, hlásí kolize pouze napříč různými názvy studií, seznam zkrátí na 100.

**Účinky, chyby a čas:** Čisté; zip předpokládá stejně dlouhá pole. Počet checked days jsou hashované řádky, ne všechny dny zdroje. M2 raw data sem nevstupují.

**Návaznosti a ověření:** Skutečně ověřena kolize dvou externích studií a nehlášení shody jen uvnitř jedné. Globální gate tento audit nepoužívá jako veto.


<a id="symbol-0943e6fa8ca92a87"></a>

### `_render_curves`

Identita `SYMBOL-0943e6fa8ca92a87`.

```python
_render_curves(path: Path, *, m2_results: Mapping[str, Mapping], external_results: Mapping[str, Mapping]) -> bytes
```

Agg Matplotlib vytvoří 2 × 4 panelů pro 4 M2 a hodnotitelné 3 externí studie; neprázdná pásma vykreslí vůči diagonále, velikost bodu podle počtu, vrátí SVG bajty z dočasného souboru.

**Účinky, chyby a čas:** Změní globální backend/rcParams, vytvoří rodiče a dočasný SVG, ten po čtení smaže. Cílový soubor sám neuloží. Při výjimce nemá úplný finally cleanup. Date metadata None, pevný hashsalt.

**Návaznosti a ověření:** Celé tělo přečteno, renderer grafu se při tvorbě dokumentace nespouštěl. Ukazuje i nepodporovaná neprázdná pásma; obrázek není gatePASS.


<a id="symbol-64a3b2e77407aaf0"></a>

### `_report_markdown`

Identita `SYMBOL-64a3b2e77407aaf0`.

```python
_report_markdown(report: Mapping) -> str
```

Sestaví M2 kalibraci, clean podmnožiny, externí výsledky, podporované podskupiny, audit identit a licenční dispozice.

**Účinky, chyby a čas:** Čisté formátování s LF. Pro EVALUATED tabulky indexuje povinná CI přímo; chybějící srovnání může zhatit renderer. Pevné věty o otevření nejsou samostatný důkaz.

**Návaznosti a ověření:** Skutečně vykreslen syntetický report; licence/dispozice přebírá ze vstupu, neověřuje je online.


<a id="symbol-04788357d1e81c10"></a>

### `_output_paths`

Identita `SYMBOL-04788357d1e81c10`.

```python
_output_paths(args: argparse.Namespace) -> tuple[Path, ...]
```

Vrátí preopen/ledger/reportJSON/MD/manifest/SVG cesty.

**Účinky, chyby a čas:** Čisté, neověřuje vzájemnou odlišnost cest.

**Návaznosti a ověření:** Ochrana proti přepsání jednorázového výstupu.


<a id="symbol-1a43051d5ac59c18"></a>

### `_refuse_existing_outputs`

Identita `SYMBOL-1a43051d5ac59c18`.

```python
_refuse_existing_outputs(args: argparse.Namespace) -> None
```

Odmítne kteroukoli existující výstupní cestu i existující external_surface_dir.

**Účinky, chyby a čas:** Read-only; prázdný adresář stačí k RuntimeError. Nevede globální registr jiných cest a strojů.

**Návaznosti a ověření:** Skutečně ověřena prázdná složka a původní main před guardem.


<a id="symbol-80e59d7d1ab02667"></a>

### `main`

Identita `SYMBOL-80e59d7d1ab02667`.

```python
main() -> int
```

Ověří právě jeden režim a čisté cesty, pak současným label guardem odmítne vstupy. Zachovaný další postup ověřuje historické surfaces, rekonstruuje přesný Loop model, vybere externí ID, zapisuje preopen/ledger, jednou skenuje 3 studie, dvakrát hodnotí a kreslí SVG, zapisuje výsledky a dokončí ledger.

**Účinky, chyby a čas:** Dnes RuntimeError před zdroji i preflight. Pozdější větev má vývojovou cache/fit a více atomických souborů, ne transakci. Gate požaduje 3 kalibrované M2, 2 clean a 2 external a dvě disciplíny; kolize není veto. Pevné datum/dispozice patří tomuto protokolu.

**Návaznosti a ověření:** Celý skript přečten; skutečně spuštěny jen počáteční odmítací větve a izolované původní gate assignments. Žádná reálná kohorta, post-guard main, registry ani serving.
