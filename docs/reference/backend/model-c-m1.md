# Model C: úplná reference M1 a M1-v2

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-m1.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Dokumentační ověření má 76 úspěšných kontrol. Původní scannery, cache, obě celé evaluace a renderery byly provedeny nad vymyšlenými vstupy; scikit-learn a LightGBM skutečně fitovaly pět oddělených průchodů. Další chybové větve mají explicitní náhrady predikce či intervalu. Main, procesní pool a skutečné kohorty spuštěny nebyly.


## `backend/scripts/model_c_m1_risk_backtest.py` — celý modul


<a id="symbol-a0caa6f83e1133e1"></a>

### `_sha`

Identita `SYMBOL-a0caa6f83e1133e1`.

```python
_sha(payload: bytes) -> str
```

Z bajtů vrací malý hex SHA-256 s prefixem sha256:.

**Účinky, chyby a čas:** Čisté; neověřuje původ ani platnost reportu.

**Návaznosti a ověření:** Manifest výsledkových artefaktů.


<a id="symbol-02c9ec705e31f392"></a>

### `_logical_array_hash`

Identita `SYMBOL-02c9ec705e31f392`.

```python
_logical_array_hash(arrays: Mapping[str, np.ndarray]) -> str
```

V abecedním pořadí názvů hashuje jméno, datový typ, JSON rozměry a souvislé bajty každého pole.

**Účinky, chyby a čas:** Čisté; pořadí klíčů slovníku neovlivní hash, typ a tvar ano. Není to hash ZIP obalu NPZ.

**Návaznosti a ověření:** Dataset provenance; skutečně ověřeno řazení klíčů, odlišný tvar a roundtrip cache.


<a id="symbol-b9e4a2e9fa32f221"></a>

### `_scan_subject_batch`

Identita `SYMBOL-b9e4a2e9fa32f221`.

```python
_scan_subject_batch(parquet_path: str, study: str, subject_ids: tuple[str, ...]) -> dict[str, np.ndarray]
```

Arrow filtrem vybere studii a požadovaná ID, po souvislých osobách vytvoří původní rizikové příklady a vrátí šest příkladových polí i pět osobních souhrnů.

**Účinky, chyby a čas:** Čte Parquet, implicitně vyžaduje schema a souvislé ID. Chybějící osoba nebo opakovaný ukončený blok vyvolá RuntimeError; prázdný seznam u zkušebního Arrow vyvolal ArrowTypeError. Float32/uint8/int64/U64 nejsou bezztrátově neomezené formáty.

**Návaznosti a ověření:** Příprava M1; skutečný scanner i builder ověřeny na novém syntetickém Parquet, sealed osoba není vybrána. Počty scan a evaluable se liší.


<a id="symbol-bd278833277e0a82"></a>

### `_scan_subject_batch.flush`

Identita `SYMBOL-bd278833277e0a82`.

```python
flush() -> None
```

Pro právě otevřenou osobu sloučí časové/CGM/dávkové bloky, zavolá build_subject_risk_dataset a uloží výsledek, completed ID a prázdné další bloky.

**Účinky, chyby a čas:** Mění uzavřené seznamy a nonlocal chunks; při current_id None nic neprovede. Builder může vrátit nula příkladů, osoba zůstává v souhrnu.

**Návaznosti a ověření:** Přechod ID a konec Arrow scanneru; ověřeno nepřímo skutečným čtením syntetické tabulky.


<a id="symbol-0c66968b3d7bb1d0"></a>

### `_merge_batches`

Identita `SYMBOL-0c66968b3d7bb1d0`.

```python
_merge_batches(values: Sequence[Mapping[str, np.ndarray]]) -> dict[str, np.ndarray]
```

Spojí pole přes první osu, šest příkladových polí seřadí podle osoby a času, ostatní podle summary_subjects.

**Účinky, chyby a čas:** Čisté, ale vyžaduje konzistentní schema/rozměry všech vstupů; prázdný seznam IndexError. Duplicitní příklady neodstraňuje.

**Návaznosti a ověření:** Sloučení přípravy po dvaceti osobách; logická stabilita datasetu.


<a id="symbol-ac43855eb2079bc4"></a>

### `_cache_key`

Identita `SYMBOL-ac43855eb2079bc4`.

```python
_cache_key(*, study: str, source_sha: str, split_sha: str) -> str
```

Hashem spojí verze M1, příznaků, kontraktu a labelu, studii, source SHA a split SHA.

**Účinky, chyby a čas:** Čisté; explicitní subject_ids nejsou argumentem. Vrací 64 znaků bez prefixu.

**Návaznosti a ověření:** Názvy cache a ochrana proti jiné tabulce nebo splitu. Ověřena změna klíče po změně source a odlišení v2.


<a id="symbol-663150c900dc9aa5"></a>

### `_save_cache`

Identita `SYMBOL-663150c900dc9aa5`.

```python
_save_cache(path: Path, arrays: Mapping[str, np.ndarray], key: str) -> None
```

Uloží komprimované pole a U64 klíč do dočasného NPZ, flush/fsync a os.replace do cíle.

**Účinky, chyby a čas:** Vytvoří rodiče a zapisuje soubory. Nemá následné čtení, retry ani úklid všech variant selhání; souběžný stejný cíl sdílí dočasné jméno.

**Návaznosti a ověření:** Dílčí a finální cache. Skutečný roundtrip pouze v přidělené dokumentační složce.


<a id="symbol-50e76ce51e9163ec"></a>

### `_load_cache`

Identita `SYMBOL-50e76ce51e9163ec`.

```python
_load_cache(path: Path, key: str) -> dict[str, np.ndarray] | None
```

U existujícího NPZ s allow_pickle=False porovná uložený klíč, ostatní pole zkopíruje a vrátí bez cache_key.

**Účinky, chyby a čas:** Čte soubor; chybějící/jiný klíč vrátí None, strukturální chyby souboru propaguje. Nevaliduje obsahové rozměry ani seznam osob.

**Návaznosti a ověření:** Zásah cache není nové datové ověření. Skutečně ověřeno načtení a zamítnutí jiného klíče.


<a id="symbol-cf3bc6ea048b9ced"></a>

### `_load_or_build_study`

Identita `SYMBOL-cf3bc6ea048b9ced`.

```python
_load_or_build_study(*, parquet: Path, study: str, subject_ids: Sequence[str], source_sha: str, split_sha: str, cache_dir: Path, rebuild: bool) -> tuple[dict[str, np.ndarray], bool]
```

Nejprve zkusí celou cache; jinak po 20 ID načte nebo v jediném dětském procesu vytvoří dílčí bloky, sloučí je a vrátí pole plus příznak použití finální cache.

**Účinky, chyby a čas:** Disk a ProcessPoolExecutor(max_workers=1,max_tasks_per_child=1). Finální cache neporovná s předanými ID; all-partial reuse stále vrací False pro finální cache. Rebuild přeskočí obě cache.

**Návaznosti a ověření:** Main následně kontroluje průnik se sealed osobami. Skutečně ověřena cached větev včetně jiného předaného seznamu; pool a celý rebuild nespouštěny.


<a id="symbol-aac6da0e244f7322"></a>

### `_calibration_pass`

Identita `SYMBOL-aac6da0e244f7322`.

```python
_calibration_pass(candidate: Mapping[str, object], base_rate: Mapping[str, object]) -> tuple[bool, dict[str, bool]]
```

Vrátí celkové AND a tři kontroly: absolutní bias nejvýše 1 pp, ECE nejvýše 1,5 pp a Brier nejvýše base-rate.

**Účinky, chyby a čas:** Čisté, čte povinné vnořené metriky; rovnosti procházejí, chybějící/nečíselná struktura může vyvolat chybu.

**Návaznosti a ověření:** Povinná součást M1; všech pět kombinací přesné hranice a překročení ověřeno.


<a id="symbol-fe9ca434ae16a77a"></a>

### `_metric_panel`

Identita `SYMBOL-fe9ca434ae16a77a`.

```python
_metric_panel(labels: np.ndarray, predictions: Mapping[str, np.ndarray], subjects: np.ndarray) -> dict[str, object]
```

Pro každý pojmenovaný predikční vektor zavolá společný metric_summary nad stejnými labely a osobami.

**Účinky, chyby a čas:** Čisté výpočty metrik, validace a případné chyby sdíleného helperu. Nevynucuje vlastní pevný seznam modelů.

**Návaznosti a ověření:** OOF výsledky a citlivostní podmnožina. Skutečně provedeno nad syntetickými predikcemi knihoven.


<a id="symbol-95c367264f54afc0"></a>

### `_sensitivity_panel`

Identita `SYMBOL-95c367264f54afc0`.

```python
_sensitivity_panel(*, labels: np.ndarray, predictions: Mapping[str, np.ndarray], subjects: np.ndarray, eligible: np.ndarray) -> dict[str, object]
```

Podle masky vybere původní OOF predikce; prázdný/jednotřídní výběr označí NOT_EVALUABLE, jinak přepočte metriky a bootstrap LightGBM proti třem základům.

**Účinky, chyby a čas:** Nefituje nové modely. Nezmění hlavní bránu; maska a pole musí být zarovnané.

**Návaznosti a ověření:** Vyloučení následných dávek alespoň 2 U. Skutečně ověřena jednotřídní podmnožina a její počty.


<a id="symbol-91fc959d5c512005"></a>

### `_evaluate_study`

Identita `SYMBOL-91fc959d5c512005`.

```python
_evaluate_study(*, study: str, arrays: Mapping[str, np.ndarray]) -> tuple[dict, dict]
```

Na 22 příznacích provede pět deterministických subject-disjoint fit/calibration/validation průchodů, sestaví čtyři OOF vektory, metriky, bootstrap, pevnou osmikrokovou bránu, sedmikrokovou diagnostiku a manifest osob.

**Účinky, chyby a čas:** Skutečný fit sklearn/LightGBM v paměti. Prázdná validace/jediná třída/neúplné konečné predikce RuntimeError. RS08 ponechá každé chybějící povinné srovnání jako False. Citlivostní vyřazení nemění gate.

**Návaznosti a ověření:** Celá funkce provedena se skutečnými knihovnami nad 40 vymyšlenými osobami. Další chybové větve mají označené náhradní prediktory/CI; není to reálný klinický výsledek.


<a id="symbol-0d784accd1e6e95e"></a>

### `_report_markdown`

Identita `SYMBOL-0d784accd1e6e95e`.

```python
_report_markdown(report: Mapping) -> str
```

Z výsledků vytvoří per-study metriky, tři CI srovnání, kalibraci, následné dávky, licence a interpretaci.

**Účinky, chyby a čas:** Čisté formátování s koncovým LF. Některé věty jsou konstanty: M2/M4/M5 NO-GO se neodvozují ze vstupního status. Neúplná struktura může KeyError nebo chyba formátu.

**Návaznosti a ověření:** Celý renderer skutečně spuštěn nad výhradně syntetickým výsledkem. Závazný verdict se čte z dat, nikoli pevné závěrečné věty.


<a id="symbol-aff575837156cf4f"></a>

### `main`

Identita `SYMBOL-aff575837156cf4f`.

```python
main() -> int
```

Načte M0 split/report a source hashe, odmítne průnik development/sealed před scannerem i po načtení, vyhodnotí zvolené studie, spočte alespoň dvě canonical PASS a zapíše report/Markdown/split/manifest.

**Účinky, chyby a čas:** Čte veřejná výzkumná data, může spouštět pool a trénink, čtyři jednotlivé atomické zápisy. M0 GO výslovně nevyžaduje. Osobní data pouze souhrnem z M0; pevný text šest pozitivních a RUN_DATE nejsou dynamická evidence. Vrací 0 i NO-GO.

**Návaznosti a ověření:** Celé tělo přečteno, main/kohorta nespouštěny. Žádné váhy pro registry, serving false. Časová evidence RS08 je oddělena od historických reportů.


## `backend/scripts/model_c_m1_v2_risk_backtest.py` — celý modul


<a id="symbol-46b2d0b78a561ae4"></a>

### `_verify_frozen_spec`

Identita `SYMBOL-46b2d0b78a561ae4`.

```python
_verify_frozen_spec(path: Path) -> dict
```

Porovná celý SHA specifikace, přesné pořadí základního i rozšířeného katalogu a označení freeze před prvním outcome během; vrátí JSON.

**Účinky, chyby a čas:** Čte soubor; jakýkoli explicitní nesoulad RuntimeError, strukturální chyby propouští. Freeze flag sám nezávisle nedokládá čas události.

**Návaznosti a ověření:** Závora před studiemi; skutečně ověřena platná specifikace a jiný hash. Další constants jsou ve sdíleném současném kódu.


<a id="symbol-ec443d390d2726df"></a>

### `_scan_subject_batch_v2`

Identita `SYMBOL-ec443d390d2726df`.

```python
_scan_subject_batch_v2(parquet_path: str, study: str, subject_ids: tuple[str, ...]) -> dict[str, np.ndarray]
```

Filtruje Arrow podle studie a ID jako M1, ale používá 51sloupcový builder s delší historií a interakcemi; vrací shodná ostatní pole.

**Účinky, chyby a čas:** Čtení Parquet, kontrola souvislosti a přítomnosti osob; float32/U64 a stejné strukturální chyby. Prázdný seznam v ověřené knihovně ArrowTypeError.

**Návaznosti a ověření:** Skutečný scanner a původní v2 builder provedly syntetickou tabulku; sealed osoba filtrována, šířka 51 i chybové větve ověřeny.


<a id="symbol-1e3939f248d973e9"></a>

### `_scan_subject_batch_v2.flush`

Identita `SYMBOL-1e3939f248d973e9`.

```python
flush() -> None
```

Sloučí tři bloky aktuální osoby, zavolá build_subject_risk_dataset_v2, zaznamená completed a vynuluje chunks.

**Účinky, chyby a čas:** Mění uzavřené seznamy a nonlocal chunks; None je no-op. Výsledek nula oken není totéž jako chybějící osoba.

**Návaznosti a ověření:** Přechod ID/konec čtení; nepřímo ověřeno původním scannerem.


<a id="symbol-f2f0206de73909a1"></a>

### `_cache_key`

Identita `SYMBOL-f2f0206de73909a1`.

```python
_cache_key(*, study: str, source_sha: str, split_sha: str) -> str
```

Vytvoří SHA verze v2, příznaků, frozen-spec SHA, kontraktu, labelu, studie a source/split SHA.

**Účinky, chyby a čas:** Čisté; seznam ID není samostatnou složkou. Odděluje v1/v2 cache.

**Návaznosti a ověření:** Finální a dílčí soubory; skutečně ověřeno odlišení variant a zdrojů.


<a id="symbol-62019a5832cacc6e"></a>

### `_load_or_build_study`

Identita `SYMBOL-62019a5832cacc6e`.

```python
_load_or_build_study(*, parquet: Path, study: str, subject_ids: Sequence[str], source_sha: str, split_sha: str, cache_dir: Path, rebuild: bool) -> dict[str, np.ndarray]
```

Zkusí finální cache, jinak po 20 osobách s vlastním ID hashem v názvu sestaví dílčí cache, sloučí a uloží celek.

**Účinky, chyby a čas:** Pool jeden proces/jeden úkol, disk. Vrací přímo pole bez reused flagu. Finální zásah nevaliduje požadovanou množinu osob ani tvar polí.

**Návaznosti a ověření:** Main odmítá sealed osoby. Ověřena finální cached větev s jinými ID; pool/rebuild nespouštěny.


<a id="symbol-0076d1da302d2820"></a>

### `_calibration_checks`

Identita `SYMBOL-0076d1da302d2820`.

```python
_calibration_checks(primary: Mapping[str, object], base_rate: Mapping[str, object]) -> dict[str, bool]
```

Vrátí tři booleany pro absolutní bias ≤1 pp, ECE ≤1,5 pp a Brier nehorší base-rate.

**Účinky, chyby a čas:** Čisté; povinné metriky musí být přítomné a číselné; rovnosti projdou.

**Návaznosti a ověření:** Sedmikroková v2 brána. Hrany skutečně ověřeny jako v M1.


<a id="symbol-379dff7f3ed7af2d"></a>

### `_metric_panel`

Identita `SYMBOL-379dff7f3ed7af2d`.

```python
_metric_panel(labels: np.ndarray, predictions: Mapping[str, np.ndarray], subjects: np.ndarray) -> dict[str, object]
```

Pro každý predikční vektor přepočte společný metric_summary na shodných osobách/labelu.

**Účinky, chyby a čas:** Čisté, chyby metrik propaguje; hlavní model pojmenovává volající.

**Návaznosti a ověření:** OOF a citlivostní rozbor. Skutečně provedeno nad malými fity.


<a id="symbol-1015177f439148c9"></a>

### `_comparison_panel`

Identita `SYMBOL-1015177f439148c9`.

```python
_comparison_panel(*, labels: np.ndarray, predictions: Mapping[str, np.ndarray], subjects: np.ndarray) -> dict[str, object]
```

Předá bootstrapu primární logistiku proti base-rate, pravidlu a sekundárnímu LightGBM, ve stejných osobách.

**Účinky, chyby a čas:** Čistý výpočet s pevným sdíleným seed/replicates. Výsledek může být prázdný pro nedostatek osob s oběma třídami.

**Návaznosti a ověření:** Třetí srovnání je reportované, nikoli povinná brána. Skutečný bootstrap na syntetických výsledcích.


<a id="symbol-5090a75aef370fd6"></a>

### `_sensitivity_panel`

Identita `SYMBOL-5090a75aef370fd6`.

```python
_sensitivity_panel(*, labels: np.ndarray, predictions: Mapping[str, np.ndarray], subjects: np.ndarray, eligible: np.ndarray) -> dict[str, object]
```

Vybere podle masky již vytvořené predikce a vrátí NOT_EVALUABLE pro prázdnou/jednotřídní množinu, jinak v2 metriky i tři srovnání.

**Účinky, chyby a čas:** Žádné nové učení ani změna hlavní brány. Zarovnání vstupních polí předpokládá.

**Návaznosti a ověření:** Vyloučení následných ≥2 U; skutečně ověřen jednotřídní výběr.


<a id="symbol-7d28c15aa6f19c1c"></a>

### `_coefficient_summary`

Identita `SYMBOL-7d28c15aa6f19c1c`.

```python
_coefficient_summary(values: Sequence[np.ndarray]) -> list[dict]
```

Z koeficientů všech průchodů vytvoří po příznacích průměr, průměr absolutní hodnoty, min/max a větší podíl kladných/záporných znamének; řadí velikostí a jménem.

**Účinky, chyby a čas:** Čisté; np.stack prázdného vstupu ValueError. Nuly nejsou ani kladný, ani záporný hlas. Formát neznamená kauzální význam.

**Návaznosti a ověření:** JSON všech 51 řádků, Markdown top10; ověřeno 51 koeficientů i směrová shoda s nulami.


<a id="symbol-49d5756cb7649444"></a>

### `_coefficient_summary.lambda#1`

Identita `SYMBOL-49d5756cb7649444`.

```python
lambda item
```

Vrátí záporný průměr absolutní velikosti koeficientu a název příznaku jako řadicí klíč.

**Účinky, chyby a čas:** Čistý callback; velikost řadí sestupně a shody abecedně.

**Návaznosti a ověření:** Deterministické pořadí celého JSON a prvních deseti řádků Markdown.


<a id="symbol-274a48292f1aaace"></a>

### `_evaluate_study`

Identita `SYMBOL-274a48292f1aaace`.

```python
_evaluate_study(*, study: str, arrays: Mapping[str, np.ndarray]) -> tuple[dict, dict]
```

Fitne pět oddělených rolí s primární logistikou a sekundárním LightGBM, ověří úplné OOF a 51 koeficientů, sestaví sedm povinných podmínek, coverage dlouhé historie a citlivost.

**Účinky, chyby a čas:** Skutečné učení v paměti. Prázdná/jednotřídní role, špatná šířka koeficientů či neúplná predikce RuntimeError. Chybějící interval KeyError, None mez TypeError; nevytvoří vždy NO-GO report. LightGBM není veto.

**Návaznosti a ověření:** Celá funkce skutečně provedena nad 40 vymyšlenými osobami; poté explicitní stubs ověřily chyby a nepovinnou sekundární výhru.


<a id="symbol-5ed0b0c314237c38"></a>

### `_report_markdown`

Identita `SYMBOL-5ed0b0c314237c38`.

```python
_report_markdown(report: Mapping) -> str
```

Sestaví tabulky výsledků logistiky, všech tří bootstrap srovnání, kalibrace, dostupnosti dlouhé historie, top10 koeficientů, následných dávek a licencí.

**Účinky, chyby a čas:** Čisté formátování s koncovým LF; očekává úplné číselné položky. Neprovádí fit, kontrolu licence ani historického zmrazení.

**Návaznosti a ověření:** Skutečně vykreslen syntetický report. Servingu nic nepovoluje.


<a id="symbol-160177d1a6ae78ac"></a>

### `main`

Identita `SYMBOL-160177d1a6ae78ac`.

```python
main() -> int
```

Před outcome ověří specifikaci, převezme M0 vývojová ID, kontroluje sealed průniky, spočte v2 výsledky a alespoň dvě PASS studie, zapíše report/split/manifest.

**Účinky, chyby a čas:** Čtení a případný pool/trénink; čtyři jednotlivé atomické výstupy nejsou transakce. Nepožaduje M0 GO. Pevné datum a osobní fráze šest pozitivních nejsou univerzální čísla. Vrací 0 i při NO-GO.

**Návaznosti a ověření:** Celé tělo staticky prověřeno, hlavní běh neproveden. Zapisuje současnou calibration_metric_version, žádné produkční váhy a serving false; historický report není nový aktuální výsledek.
