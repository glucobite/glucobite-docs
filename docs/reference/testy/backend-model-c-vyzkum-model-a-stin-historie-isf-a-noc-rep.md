# Testy backendu: výzkum Model C, kostra a stín Model A, historie jídel a ISF a noční nálezy reportu

**Vlastník oblasti:** vývoj / serverové testy výzkumu a reportu: kalibrace a riziko Model C (M3 v2, M1 v2, V6-A), kostra servírování a stínový běh Model A s vysokou čárou po zdrojích, konzistence historie jídel a ISF (N1) a noční nálezy reportu NOC-REP-05, 07, 08 a 09.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testové soubory shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_noc_rep_05_07_08_2026_10_03.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_model_c_m3_v2_calibration_research.py` | `c2cb2c5fda32504e4e3fbb8ce674f2af925cd7710ffaab0443409d195217767c` | 113 |
| `backend/tests/test_model_c_risk.py` | `76a5f2e6421d3318ac418c5f597176b8102c90b525f5c6620ffb7a7fb6047b63` | 115 |
| `backend/tests/test_model_c_risk_v2.py` | `6903b7045f6426a809127de439df0adfa3feb17472437406b2c082de8799e08d` | 128 |
| `backend/tests/test_model_c_v6_2026_09_2x.py` | `23dfc6852b9320dd060b43df277861be2159e147087532c2bfcf5a2cec4aad5a` | 482 |
| `backend/tests/test_model_production_skeleton.py` | `9c4c4f537468cba9ee6445eed6eb0e862f68f1501e9cbd209671c458aef479fe` | 396 |
| `backend/tests/test_model_shadow_watermark_2026_08.py` | `4cf77c7cb7e992106105ecb94c64b49d217f72ac7c915a3b092800049345fca8` | 519 |
| `backend/tests/test_n1_historie_isf_2026_09_28.py` | `5d2297896957b2746578a58002673a25088c0ff6ba593090a06cb3098ad783e1` | 847 |
| `backend/tests/test_nightly_model_c_relative_review.py` | `2808386741b4121b1e3a5b4661f77e64458d62d45c0f11ae353f9e327e7ab098` | 56 |
| `backend/tests/test_noc_rep_05_07_08_2026_10_03.py` | `837db40ff8a3e3f920a31bc1d8d315f2047a99dc1e30342a102290dc6ace032d` | 365 |
| `backend/tests/test_noc_rep_09_2026_10_03.py` | `15849fd8542d71aea84a1931ae8a6805b734d1a9791ddf256e588300bfe07a33` | 17 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Model C – riziko](../backend/model-c-riziko.md) · [Model A](../backend/model-a.md) · [Přestavba jídel](../backend/prestavba-jidel.md) · [ISF](../backend/isf.md) · [Invalidace přepočtů](../backend/invalidace.md) · [Frekvence hyp v reportu](../backend/report-epizody-zotaveni-frekvence.md)

Deset serverových testových modulů hlídá offline výzkum rizika Model C (kalibrace, dělení osob, labely, brány skriptů M0, M1 a nočního přehledu), nepřipojenou produkční kostru a stínový běh Model A, přepočty historie jídel a ISF po změnách dávek, jídel a léčby hypa a noční opravy HTML reportu (GMI, frekvence hyp, krevní tlak, citace). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o výzkumu, stínu a reportu

Testy nedokládají, že modely, přepočty ani report fungují v provozu. Dokládají jen konkrétní hodnoty a texty vrácené funkcemi nad syntetickými daty, nahrazenými funkcemi skriptů a falešnými session; s testovací PostgreSQL a HTTP klientem pracuje jen modul 7. Příklady:

- [Modul 2, případ 1](#symbol-544de22bb18d9eb7): budoucí CGM změní label vzorku Model C, ale ne příznaky v čase rozhodnutí.
- [Modul 4, případ 1](#symbol-c9e779d1335d62e1): hypo, které se celých 15 min potvrdí až za hranicí 240 min, není pozitivní ani v hustém builderu, ani v přísné cestě.
- [Modul 4, případ 10](#symbol-3c4dd6c6356beb0a): chybějící srovnání se základními modely dá v bráně M1 osm kontrol a výsledek NO-GO.
- [Modul 5, případ 2](#symbol-5b954c2a2020d5bb): při konfliktu dvou senzorů Model A číslo nevrátí a náhradní hodnotu nedoplní.
- [Modul 6, případ 11](#symbol-373a481e4d5dafba): pozdě zapsané čtení Dexcomu se díky čáře po zdrojích stane bodem rozhodnutí stínu.
- [Modul 7, případ 1](#symbol-558306554945c4f1): při chybě vyhodnocení zůstane jídlo s novou dávkou nevyhodnocené, ne se starým úspěchem.
- [Modul 7, případ 3](#symbol-15692c42c0a4ef0f): přepočet ISF při obsazeném zámku proběhne po uvolnění právě jednou.
- [Modul 7, případ 13](#symbol-5842df417173a316): pozdě zapsaná léčba hypa vyřadí korekci z ISF.
- [Modul 9, případ 1](#symbol-1e83fe22bfac119b): při 7 dnech dat report neukáže GMI ani srovnání s laboratorním HbA1c.
- [Modul 9, případ 10](#symbol-4a93dface6af1bfe): pod 72 h měření nebo 20 % pokrytí se frekvence hyp nepočítá.

Modul 4 podle docstringu nevstupuje do návrhu dávky, alarmů ani doporučení a modul 5 popisuje kostru Model A jako nepřipojenou; tato stránka to jen přebírá a výpočet dávky, IOB ani alarmů nehodnotí. Testovací hodnoty proměnných prostředí z modulu 9 se zde neopisují.

V souborech je 224 evidovaných identit: 105 terminálních test cases, 94 vlastních pomocných definic (52 definic nejvyšší úrovně včetně fixture a tříd, 20 metod tříd a 22 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 15 vnořených lambd (v případech 0, v pomocných definicích a fixture 15) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v modulech Model C převážně v mg/dL (45 mg/dL = 2,5 mmol/l; osobní řada RS13 a přísná cesta INT07 v modulu 4 v mmol/l), v modulech 5, 7 a 9 v mmol/l; krevní tlak v mmHg; inzulin v jednotkách U; čas v minutách, hodinách a dnech; pravděpodobnosti, percentily a pokrytí jako podíl nebo v %. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost prahů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; IOB je v případu potvrzení návrhu (modul 7) nahrazené konstantou.

- [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md) a [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md) — riziko Model C: vzorky, příznaky, label L2, kalibrace a srovnání (moduly 2, 3 a 4).
- [CALC-MODEL-A](../../medicina/model-a.md), [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md) a [CALC-MODEL-A-INTERVAL](../../medicina/model-a.md) — příznaky, kontrakt vstupů a interval Model A (modul 5).
- [CALC-ISF-KOREKCE](../../medicina/isf.md) a [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md) — korekce a pokrytí ISF a hodnocení jídla (modul 7).
- [CALC-GMI](../../medicina/statistiky.md), [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md), [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md), [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md), [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md) a [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md) — brána GMI, srovnání s laboratoří, měsíční trend, předchozí období, snímek metrik a krevní tlak v reportu (modul 9).

Moduly 1 a 8 a část případů modulu 4 kontrolují výzkumné skripty Model C (M3 v2, M3 cross-cohort, M0, M1 a noční relativní přehled); jejich přijaté reference CALC ID nemají, proto tyto případy uvádějí důvod bez karty. Totéž platí pro orchestraci stínu (modul 6), rollback a registr Model A, plánování a zámky přepočtů v modulu 7, frekvenci hyp a texty reportu v modulu 9 a registr citací (modul 10). Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_model_c_m3_v2_calibration_research.py`

**Zdroj:** `backend/tests/test_model_c_m3_v2_calibration_research.py`

Modul bez docstringu testuje čisté funkce výzkumného skriptu `scripts/model_c_m3_v2_calibration_research.py` (Model C, M3 v2): dělení cílových osob, posun interceptu, minimax přes zdrojové kohorty, kauzální relativní skóre, katalog kandidátů a text hypotézy. Volá je přímo nad poli NumPy; databázi ani soubory nečte. Vlastní [`setup_schema`](#symbol-cdc94ddb8d139027) přepisuje fixture conftestu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-d13b932d8bb09f43"></a>
#### 1. Dělení cílových osob je deterministické, disjunktní a vnořené

**ID:** `SYMBOL-d13b932d8bb09f43` · **Funkce:** `23–35` · **Původní název:** `test_target_subject_split_is_deterministic_disjoint_and_nested`

**Příprava:** Čtyřicet osob `"0"` až `"39"`; [`target_subject_split`](../backend/model-c-m3-v2.md#symbol-4be7291956561ec3) dvakrát s prvním argumentem `"fixture"` a `repeat=2`.

**Požadovaný assert contract:** Oba výsledky jsou shodné; kalibrační část má 16 osob, s vyhodnocovací se nepřekrývá a jejich sjednocení dá všech 40 osob; prvních 8 kalibračních osob je rovno prvním osmi z [`deterministic_subject_order`](../backend/model-c-m3-v2.md#symbol-fdddc430f1f33faf) s rolí `target_calibration` a `repeat=2`.

**Meze:** Ověřuje jednu hodnotu prvního argumentu a jedno opakování; „vnořené“ v názvu kód dokládá jen shodou prvních osmi osob s pořadím. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-f13733168e7606b4"></a>
#### 2. Přepočet interceptu odstraní známé zkreslení

**ID:** `SYMBOL-f13733168e7606b4` · **Funkce:** `38–49` · **Původní název:** `test_intercept_recalibration_reduces_known_bias`

**Příprava:** Tisíc predikcí 0,02 a 50 pozitivních z 1000; [`fit_intercept_offset`](../backend/model-c-m3-v2.md#symbol-08d5990a2dcb47cf) s jednotkovými vahami a `ridge_lambda=0.0`.

**Požadovaný assert contract:** Průměr přepočtených pravděpodobností ([`_sigmoid`](../backend/model-c-m3-v2.md#symbol-170a36d883e4036a) z logitu plus posun) je 0,05 s tolerancí 1e-8.

**Meze:** Jeden syntetický vzorek se stejnou výchozí predikcí. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-c7154ab9c2c313ce"></a>
#### 3. Minimax intercept vyváží chyby zdrojových kohort

**ID:** `SYMBOL-c7154ab9c2c313ce` · **Funkce:** `52–62` · **Původní název:** `test_minimax_intercept_balances_source_cohort_errors`

**Příprava:** Dva tisíce predikcí 0,02; kohorta `a` má 2 % pozitivních, kohorta `b` 8 %; [`minimax_source_intercept`](../backend/model-c-m3-v2.md#symbol-e2790a576849e8e7).

**Požadovaný assert contract:** Průměrná přepočtená pravděpodobnost je 0,05 s tolerancí 0,001.

**Meze:** Kontroluje jen celkový průměr, ne chyby po kohortách zvlášť. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-778e38c9ca02768c"></a>
#### 4. Relativní skóre nehledí na budoucí predikce

**ID:** `SYMBOL-778e38c9ca02768c` · **Funkce:** `65–84` · **Původní název:** `test_relative_score_does_not_look_at_future_predictions`

**Příprava:** Čtyři pravděpodobnosti jedné osoby v časech 1–4; [`causal_relative_score`](../backend/model-c-m3-v2.md#symbol-9a6c4504dec727b4) s `prior_mean=0.02` jednou na původních datech a jednou s poslední hodnotou změněnou na 0,90.

**Požadovaný assert contract:** První tři výstupy obou běhů se shodují (`assert_allclose`).

**Meze:** Změna je jen v posledním bodě jedné osoby. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-e004a54e40d89427"></a>
#### 5. Katalog kandidátů pokrývá požadované rodiny metod

**ID:** `SYMBOL-e004a54e40d89427` · **Funkce:** `87–97` · **Původní název:** `test_candidate_catalog_covers_requested_method_families`

**Příprava:** Konstanta `CANDIDATES` skriptu.

**Požadovaný assert contract:** Množina rodin je přesně `zero_target`, `distributionally_robust` a `target_recalibration` a aspoň jeden kandidát má `target_subject_count` 16.

**Meze:** Obsah ostatních polí kandidátů se nekontroluje. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-da9915d6b637e58a"></a>
#### 6. Zmrazená hypotéza Platt pojmenuje úpravu sklonu i interceptu

**ID:** `SYMBOL-da9915d6b637e58a` · **Funkce:** `100–113` · **Původní název:** `test_frozen_target_platt_hypothesis_names_slope_and_intercept_update`

**Příprava:** Výsledek s vybraným kandidátem `target_platt_ridge20_n16` a minimální lineage; [`_hypothesis`](../backend/model-c-m3-v2.md#symbol-29b4aab80db7ec5c).

**Požadovaný assert contract:** V `method` je `slope_frozen_at_one` nepravda a `target_recalibration` má přesný anglický text o ridge regularizované úpravě sklonu a interceptu na kalibračních cílových osobách.

**Meze:** Kontroluje jen dvě pole slovníku hypotézy. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-c-m3-v2-calibration-research"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_c_m3_v2_calibration_research.py` · **Umístění:** `1–113` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `numpy`, `pytest` a ze skriptu `scripts/model_c_m3_v2_calibration_research.py` konstantu `CANDIDATES` a funkce [`_hypothesis`](../backend/model-c-m3-v2.md#symbol-29b4aab80db7ec5c), [`_sigmoid`](../backend/model-c-m3-v2.md#symbol-170a36d883e4036a), [`causal_relative_score`](../backend/model-c-m3-v2.md#symbol-9a6c4504dec727b4), [`deterministic_subject_order`](../backend/model-c-m3-v2.md#symbol-fdddc430f1f33faf), [`fit_intercept_offset`](../backend/model-c-m3-v2.md#symbol-08d5990a2dcb47cf), [`minimax_source_intercept`](../backend/model-c-m3-v2.md#symbol-e2790a576849e8e7) a [`target_subject_split`](../backend/model-c-m3-v2.md#symbol-4be7291956561ec3).

<a id="symbol-cdc94ddb8d139027"></a>
#### `setup_schema`

**ID:** `SYMBOL-cdc94ddb8d139027` · **Umístění:** `19–20` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse` a bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

## Modul 2: `test_model_c_risk.py`

**Zdroj:** `backend/tests/test_model_c_risk.py`

Modul bez docstringu testuje službu `services/model_c_risk.py` (offline výzkum rizika Model C): vznik vzorku a labelu z řady CGM a dávek, auditní vrstvu pozdější dávky, skóre klinického pravidla a dělení osob do foldů. Syntetickou osobu skládá [`_synthetic_subject`](#symbol-e33c9a059857315e); hodnoty CGM jsou v mg/dL. Vlastní [`setup_schema`](#symbol-8fa9831ba7f845aa) přepisuje fixture conftestu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-544de22bb18d9eb7"></a>
#### 1. Budoucí CGM změní label, ne příznaky v čase rozhodnutí

**ID:** `SYMBOL-544de22bb18d9eb7` · **Funkce:** `36–56` · **Původní název:** `test_future_cgm_changes_label_but_not_decision_time_features`

**Příprava:** Dvě řady z [`_synthetic_subject`](#symbol-e33c9a059857315e): s poklesem na 45 mg/dL 60–80 min po dávce 1,5 U a bez poklesu; obě přes [`build_subject_risk_dataset`](../backend/model-c-riziko.md#symbol-2ad56516c00eb401) pro osobu `subject-1`.

**Požadovaný assert contract:** Labely jsou `[1]` a `[0]`; matice příznaků obou běhů jsou shodné a mají tvar (1, počet `RISK_FEATURE_NAMES`).

**Meze:** Jedna dávka a jeden vzorek; definici labelu ani okna test sám nečte. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-bb6460d316618428"></a>
#### 2. Pozdější dávka je auditní vrstva, ne další okno

**ID:** `SYMBOL-bb6460d316618428` · **Funkce:** `59–74` · **Původní název:** `test_subsequent_dose_is_audit_stratum_not_an_extra_action_window`

**Příprava:** Řada z [`_synthetic_subject`](#symbol-e33c9a059857315e) bez poklesu a s druhou dávkou 2,0 U o 2 h později; [`build_subject_risk_dataset`](../backend/model-c-riziko.md#symbol-2ad56516c00eb401).

**Požadovaný assert contract:** `candidate_dose_count` je 2, `independent_example_count` 1, `later_dose` je `[1]` a `subsequent_insulin_units` `[2.0]`.

**Meze:** Jen jeden případ s jednou pozdější dávkou. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-32666dc9f434f80e"></a>
#### 3. Riziko klinického pravidla je vyhlazené a monotónní

**ID:** `SYMBOL-32666dc9f434f80e` · **Funkce:** `77–92` · **Původní název:** `test_clinical_rule_risk_is_smoothed_and_monotonic`

**Příprava:** Pět řádků příznaků (nuly kromě `cgm_lag_0m`, `causal_iob_units`, `ols_slope_30m` a `dose_units`, nastavených po řádcích); [`clinical_rule_score`](../backend/model-c-riziko.md#symbol-a77eb1c3731fb014) a [`fit_clinical_rule_risks`](../backend/model-c-riziko.md#symbol-61270d7731a02852) s labely 0, 0, 0, 1, 1.

**Požadovaný assert contract:** Skóre jsou přesně 0, 1, 2, 3 a 4; rizika neklesají a všechna leží v otevřeném intervalu (0, 1).

**Meze:** Prahy pravidla test nečte, jen výsledné skóre pěti řádků. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-32ff4bbaff2dc67e"></a>
#### 4. Dělení osob je deterministické a disjunktní

**ID:** `SYMBOL-32ff4bbaff2dc67e` · **Funkce:** `95–115` · **Původní název:** `test_subject_splits_are_deterministic_and_disjoint`

**Příprava:** Čtyřicet osob `subject-000` až `subject-039`; [`deterministic_subject_fold`](../backend/model-c-riziko.md#symbol-80342d76fe8e3b0a) pro studii `DCLP3` dvakrát; pro pět vnějších foldů [`calibration_subjects`](../backend/model-c-riziko.md#symbol-c799b872243a19b5) z trénovacích osob.

**Požadovaný assert contract:** Oba výpočty foldů jsou shodné; v každém foldu se fit, kalibrace a validace navzájem nepřekrývají.

**Meze:** Velikosti částí se nekontrolují. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-c-risk"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_c_risk.py` · **Umístění:** `1–115` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `numpy`, `pytest` a ze `services/model_c_risk.py` konstantu `RISK_FEATURE_NAMES` a funkce [`build_subject_risk_dataset`](../backend/model-c-riziko.md#symbol-2ad56516c00eb401), [`calibration_subjects`](../backend/model-c-riziko.md#symbol-c799b872243a19b5), [`clinical_rule_score`](../backend/model-c-riziko.md#symbol-a77eb1c3731fb014), [`deterministic_subject_fold`](../backend/model-c-riziko.md#symbol-80342d76fe8e3b0a) a [`fit_clinical_rule_risks`](../backend/model-c-riziko.md#symbol-61270d7731a02852).

<a id="symbol-8fa9831ba7f845aa"></a>
#### `setup_schema`

**ID:** `SYMBOL-8fa9831ba7f845aa` · **Umístění:** `17–18` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse` a bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-e33c9a059857315e"></a>
#### `_synthetic_subject`

**ID:** `SYMBOL-e33c9a059857315e` · **Umístění:** `21–33` · **Role:** pomocná definice

Vstupy jen jménem: `low_after_first_dose` a volitelně `second_dose`. Vrátí časy (145 bodů po 5 min od 1. 1. 2026 v ns), CGM 108 mg/dL, při `low_after_first_dose` pět bodů 45 mg/dL od 12. bodu po dávce, a pole dávek s 1,5 U v bodě 72 a případně 2,0 U v bodě 96. Podle výskytu jména ve zdroji ho používají 2 ze 4 případů modulu (č. 1, 2).

## Modul 3: `test_model_c_risk_v2.py`

**Zdroj:** `backend/tests/test_model_c_risk_v2.py`

Modul bez docstringu testuje druhou verzi výzkumu rizika Model C (`services/model_c_risk_v2.py`): shodu zmrazené specifikace s kódem, auditní vrstvu budoucí dávky, kauzální příznaky s delší historií a projekcí IOB a společnou matici pro primární a sekundární model. Syntetickou osobu skládá [`_synthetic`](#symbol-1cf74df2400888f7); konstanta `REPO_ROOT` (kořen repozitáře) nemá vlastní identitu. Vlastní [`setup_schema`](#symbol-f7c5a97c0829e736) přepisuje fixture conftestu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-c36d884b0703dd00"></a>
#### 1. Hash zmrazené specifikace a katalog příznaků odpovídají kódu

**ID:** `SYMBOL-c36d884b0703dd00` · **Funkce:** `42–56` · **Původní název:** `test_frozen_spec_hash_and_feature_catalog_match_code`

**Příprava:** Čte bajty `docs/MODEL-C-M1-V2-FROZEN-SPEC.json` z kořene repozitáře a parsuje je jako JSON.

**Požadovaný assert contract:** `sha256:` plus SHA-256 bajtů souboru se rovná konstantě `FROZEN_SPEC_SHA256`; `base_features` je `RISK_FEATURE_NAMES`, `enhanced_features` je `ENHANCED_FEATURE_NAMES` a `RISK_FEATURE_NAMES_V2` je jejich spojení v tomto pořadí.

**Meze:** Soubor specifikace čte případ za běhu; zde se nečetl. Ověřuje shodu textu a konstant, ne výpočet. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-aac1f81144d1e200"></a>
#### 2. Budoucí dávka změní auditní vrstvu, ne příznaky rozhodnutí

**ID:** `SYMBOL-aac1f81144d1e200` · **Funkce:** `59–79` · **Původní název:** `test_future_dose_changes_audit_stratum_but_not_decision_features`

**Příprava:** Dvě řady z [`_synthetic`](#symbol-1cf74df2400888f7) (bez budoucí dávky a s dávkou 2,0 U v bodě 108); [`build_subject_risk_dataset_v2`](../backend/model-c-riziko.md#symbol-a46a49fd0ab770ac) pro osobu `one`.

**Požadovaný assert contract:** Oba labely jsou `[1]`; příznaky se shodují (`assert_allclose` s `equal_nan`); `later_dose` je `[0]` bez budoucí dávky a `[1]` s ní; `subsequent_insulin_units` je `[2.0]`.

**Meze:** Jeden vzorek; definici labelu test nečte. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-4401ee1bc7a69306"></a>
#### 3. Delší historie a projekce IOB se počítají kauzálně

**ID:** `SYMBOL-4401ee1bc7a69306` · **Funkce:** `82–100` · **Původní název:** `test_long_history_and_iob_projection_are_materialized_causally`

**Příprava:** Řada z [`_synthetic`](#symbol-1cf74df2400888f7) bez budoucí dávky; [`build_subject_risk_dataset_v2`](../backend/model-c-riziko.md#symbol-a46a49fd0ab770ac); řádek prvního vzorku podle indexů `RISK_FEATURE_NAMES_V2`.

**Požadovaný assert contract:** `history_60m_available` a `history_120m_available` jsou 1,0; `ols_slope_60m` je záporný, `fall_rate_30m` kladný, `recent_insulin_30m_units` 0,0 a `projected_iob_30m_no_future_units` leží mezi 0 a 1,5 (obojí vyloučeno).

**Meze:** Kauzalitu případ nedokládá změnou budoucích dat, jen hodnotami jednoho řádku. Projekci IOB tato stránka nehodnotí. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-9ad953a9b7cff132"></a>
#### 4. Primární a sekundární model sdílejí jednu zmrazenou matici

**ID:** `SYMBOL-9ad953a9b7cff132` · **Funkce:** `103–128` · **Původní název:** `test_primary_and_secondary_models_share_one_frozen_matrix`

**Příprava:** Matice 240 × počet `RISK_FEATURE_NAMES_V2` z normálního rozdělení (semínko 20260720), každý sedmý řádek s chybějícím `ols_slope_120m`, každý desátý label 1; [`fit_fold_models_v2`](../backend/model-c-riziko.md#symbol-58685854968c366d) s řádky 0–119 jako první a 120–179 jako druhou dvojicí argumentů a [`predict_fold_models_v2`](../backend/model-c-riziko.md#symbol-a1b93d388b929950) na zbytku.

**Požadovaný assert contract:** Predikce mají právě klíče `base_rate`, `clinical_rule`, `primary_logistic` a `secondary_lightgbm`, každá hodnota je konečná a počet standardizovaných koeficientů logistiky se rovná počtu příznaků.

**Meze:** Kvalitu modelů ani kalibraci nekontroluje. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-c-risk-v2"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_c_risk_v2.py` · **Umístění:** `1–128` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `sha256`, `json`, `Path`, `numpy`, `pytest`, `RISK_FEATURE_NAMES` ze `services/model_c_risk.py` a ze `services/model_c_risk_v2.py` konstanty `ENHANCED_FEATURE_NAMES`, `FROZEN_SPEC_SHA256` a `RISK_FEATURE_NAMES_V2` a funkce [`build_subject_risk_dataset_v2`](../backend/model-c-riziko.md#symbol-a46a49fd0ab770ac), [`fit_fold_models_v2`](../backend/model-c-riziko.md#symbol-58685854968c366d) a [`predict_fold_models_v2`](../backend/model-c-riziko.md#symbol-a1b93d388b929950). Definuje `REPO_ROOT`.

<a id="symbol-f7c5a97c0829e736"></a>
#### `setup_schema`

**ID:** `SYMBOL-f7c5a97c0829e736` · **Umístění:** `25–26` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse` a bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-1cf74df2400888f7"></a>
#### `_synthetic`

**ID:** `SYMBOL-1cf74df2400888f7` · **Umístění:** `29–39` · **Role:** pomocná definice

Vstup jen jménem: `future_dose`. Vrátí 181 časů po 5 min, CGM lineárně 130 → 100 mg/dL s body 108–112 na 45 mg/dL, a dávky s 1,5 U v bodě 96 a při `future_dose` navíc 2,0 U v bodě 108. Podle výskytu jména ve zdroji ho používají 2 ze 4 případů modulu (č. 2, 3).

## Modul 4: `test_model_c_v6_2026_09_2x.py`

**Zdroj:** `backend/tests/test_model_c_v6_2026_09_2x.py`

Docstring modulu označuje testy jako offline výzkum Model C (bloky INT07, RS03, RS07, RS08 a RS13), který nevstupuje do návrhu dávky, alarmů ani doporučení, a jako čisté výpočty bez databáze. INT07 porovnává hustý builder [`build_subject_risk_dataset`](../backend/model-c-riziko.md#symbol-2ad56516c00eb401) s přísnou cestou [`evaluate_dose_action`](../backend/model-bc-kontrakty.md#symbol-37ea7317efeb699d) přes [`_series_with_low`](#symbol-ce8471c6c9799574) a [`_contract_label`](#symbol-d4f98ca7bd33fbb6); RS03 kontroluje [`calibration_summary`](../backend/model-c-riziko.md#symbol-550eceda3de5719e); RS07 skript nočního relativního přehledu ([`_cohort_review`](../backend/model-c-relativni.md#symbol-d706aea199cbf2ce)) nad [`_relative_surface`](#symbol-72a128fc6d29db8c); RS08 bránu skriptu M1 ([`_evaluate_study`](../backend/model-c-m1.md#symbol-91fc959d5c512005)) s náhradami z [`_stub_m1`](#symbol-fae1f73aabd0df04) nad [`_m1_arrays`](#symbol-787e8d50579d7fca); RS13 osobní audit M0 ([`_personal_examples`](../backend/model-c-m0.md#symbol-3fbd7c59540b8fb7)) přes [`_personal_subject`](#symbol-9406732436da0ac4) a [`_run_personal_m0`](#symbol-dedc9286f123c522). Konstanty `UTC`, `NS_MIN` a `_DOSE_INDEX` (dávka v 6:00 jako bod 72) nemají vlastní identitu. Vlastní [`setup_schema`](#symbol-94ace6e62dcc3702) je automatická. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní; náhrady skriptů dělá `monkeypatch`.

### Dohledatelné test cases

<a id="symbol-c9e779d1335d62e1"></a>
#### 1. INT07: hypo potvrzené až za hranicí 240 min není pozitivní

**ID:** `SYMBOL-c9e779d1335d62e1` · **Funkce:** `109–124` · **Původní název:** `test_int07_hypo_potvrzene_az_za_hranici_240_min_neni_pozitivni`

**Příprava:** Řada z [`_series_with_low`](#symbol-ce8471c6c9799574) s nízkými body 235.–255. minutu po dávce; hustý builder [`build_subject_risk_dataset`](../backend/model-c-riziko.md#symbol-2ad56516c00eb401) a přísná cesta [`_contract_label`](#symbol-d4f98ca7bd33fbb6).

**Požadovaný assert contract:** Hustý label je `[0]` a přísný label je nepravda.

**Meze:** Hodnoty CGM jsou v mg/dL (45 = 2,5 mmol/l, 108 = 6,0 mmol/l). Docstring popisuje stav před opravou (label 1); test požaduje stav po ní. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md), [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-ef792d5e636a68c1"></a>
#### 2. INT07: celých 15 min uvnitř okna je pozitivní v obou cestách

**ID:** `SYMBOL-ef792d5e636a68c1` · **Funkce:** `127–137` · **Původní název:** `test_int07_celych_15_min_uvnitr_okna_je_pozitivni_v_obou_cestach`

**Příprava:** Řada z [`_series_with_low`](#symbol-ce8471c6c9799574) s nízkými body 225.–240. minutu; obě cesty jako v předchozím případu.

**Požadovaný assert contract:** Hustý label je `[1]` a přísný label je pravda.

**Meze:** Hodnoty CGM jsou v mg/dL (45 = 2,5 mmol/l, 108 = 6,0 mmol/l). Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md), [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-cc9c767721e5e84b"></a>
#### 3. INT07: nová verze labelu nepřepíše staré výsledky

**ID:** `SYMBOL-cc9c767721e5e84b` · **Funkce:** `140–146` · **Původní název:** `test_int07_nova_verze_labelu_neprepisuje_stare_vysledky`

**Příprava:** Importuje `MODEL_C_LABEL_VERSION` (data contract) a uvnitř případu `MODEL_C_M1_VERSION` ze `services/model_c_risk.py`.

**Požadovaný assert contract:** Verze labelu se liší od `l2-below3-15m-within240-v1` a verze M1 od `model-c-m1-risk-v1`.

**Meze:** Docstring zdůvodňuje, že klíč cache verzi obsahuje; to test neověřuje, kontroluje jen nerovnost dvou řetězců. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md), [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-7326f2a1ef717e32"></a>
#### 4. INT07: historický protokol M3 se s novým labelem nespustí

**ID:** `SYMBOL-7326f2a1ef717e32` · **Funkce:** `149–155` · **Původní název:** `test_int07_historicky_m3_protokol_se_s_novym_labelem_nespusti`

**Příprava:** Uvnitř případu import [`_require_historical_label_lineage`](../backend/model-c-m3.md#symbol-ff4861d245b41e37) ze skriptu `scripts/model_c_m3_cross_cohort.py`.

**Požadovaný assert contract:** Volání bez argumentů vyhodí `RuntimeError` se zprávou obsahující `label`.

**Meze:** Že se nic nepřepíše (docstring), test samostatně neověřuje. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-18693da92ad7854f"></a>
#### 5. RS03: ECE nezávisí na pořadí shodných pravděpodobností

**ID:** `SYMBOL-18693da92ad7854f` · **Funkce:** `163–177` · **Původní název:** `test_rs03_ece_nezavisi_na_poradi_shodnych_pravdepodobnosti`

**Příprava:** Tisíc pravděpodobností 0,1 se stem pozitivních jednou na začátku a jednou rozprostřených po deseti; [`calibration_summary`](../backend/model-c-riziko.md#symbol-550eceda3de5719e) pro oba případy.

**Požadovaný assert contract:** `expected_calibration_error_pp` je v obou stejná a rovná 0 s tolerancí 1e-9; `calibration_metric_version` je `equal-frequency-tie-preserving-v2`.

**Meze:** Hodnoty 18 p. b. před opravou uvádí jen docstring. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-a451614efb94195c"></a>
#### 6. RS03: náhodná permutace nemění metriku

**ID:** `SYMBOL-a451614efb94195c` · **Funkce:** `180–191` · **Původní název:** `test_rs03_nahodna_permutace_nemeni_metriku`

**Příprava:** Pravděpodobnosti 0,02, 0,05, 0,1 a 0,3 po 250, labely losované generátorem se semínkem 7; pět náhodných permutací.

**Požadovaný assert contract:** Po každé permutaci se `expected_calibration_error_pp` i `maximum_bin_error_pp` rovnají výsledku bez permutace.

**Meze:** Pět permutací jednoho vzorku. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-77e622378927b137"></a>
#### 7. RS03: neplatný vstup je chyba

**ID:** `SYMBOL-77e622378927b137` · **Funkce:** `203–205` · **Dekorátor:** ř. 194–202 · **Původní název:** `test_rs03_neplatny_vstup_je_chyba`

**Příprava:** Parametrizace čtyřmi dvojicemi labelů a pravděpodobností: s NaN, s labelem 2, prázdná pole a různé délky.

**Požadovaný assert contract:** Každé volání [`calibration_summary`](../backend/model-c-riziko.md#symbol-550eceda3de5719e) vyhodí `ValueError`.

**Meze:** Text chyby se nekontroluje. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-a5aa1c151e95340a"></a>
#### 8. RS07: L2 mimo srovnávané skupiny nepodpoří obohacení

**ID:** `SYMBOL-a5aa1c151e95340a` · **Funkce:** `241–252` · **Původní název:** `test_rs07_l2_mimo_srovnavane_skupiny_nepodpori_obohaceni`

**Příprava:** Povrch z [`_relative_surface`](#symbol-72a128fc6d29db8c) s variantou `mid` (24 L2, z toho 8 v horní a dolní skupině); uvnitř případu import [`_cohort_review`](../backend/model-c-relativni.md#symbol-d706aea199cbf2ce) a volání pro kohortu `C`.

**Požadovaný assert contract:** Kontrola `minimum_combined_l2_positives` je nepravda, `combined_group_positive_count` je 8, `support_metric_version` je `compared-groups-only-v2`, stav `insufficient_support` a `passes` nepravda.

**Meze:** Minimum 20 L2 uvádí jen docstring; konstantu test nečte. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-eb6c8d4737f5fe9f"></a>
#### 9. RS07: 24 L2 v horní skupině podporu splní

**ID:** `SYMBOL-eb6c8d4737f5fe9f` · **Funkce:** `255–261` · **Původní název:** `test_rs07_24_l2_v_top_skupine_podporu_splni`

**Příprava:** Povrch z [`_relative_surface`](#symbol-72a128fc6d29db8c) s variantou `top`; [`_cohort_review`](../backend/model-c-relativni.md#symbol-d706aea199cbf2ce) pro kohortu `C`.

**Požadovaný assert contract:** Kontrola `minimum_combined_l2_positives` je pravda a `combined_group_positive_count` je 24.

**Meze:** Celkový stav a `passes` se nekontrolují. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-3c4dd6c6356beb0a"></a>
#### 10. RS08: jedna způsobilá osoba dá NO-GO s osmi kontrolami

**ID:** `SYMBOL-3c4dd6c6356beb0a` · **Funkce:** `331–351` · **Původní název:** `test_rs08_jedna_zpusobila_osoba_da_no_go_s_osmi_kontrolami`

**Příprava:** Pole z [`_m1_arrays`](#symbol-787e8d50579d7fca) s jednou osobou s oběma třídami; nejdřív skutečné [`paired_subject_bootstrap_auprc`](../backend/model-c-riziko.md#symbol-abd1a167ce8e5384) s deseti replikacemi; pak náhrady [`_stub_m1`](#symbol-fae1f73aabd0df04) bez srovnání a [`_evaluate_study`](../backend/model-c-m1.md#symbol-91fc959d5c512005) pro studii `FAKE`.

**Požadovaný assert contract:** Skutečné srovnání vrátí prázdný slovník; brána má `required_check_count` 8, `passes_model_c_m1` nepravda a kontroly `lightgbm_ci_low_above_` pro `base_rate`, `clinical_rule` a `logistic_core` jsou nepravda.

**Meze:** Kromě srovnání jsou modely, metriky, citlivost a kalibrace nahrazené pevnými hodnotami. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-96a2d23cbac33807"></a>
#### 11. RS08: dvě způsobilé osoby a kladné CI projdou 8 z 8

**ID:** `SYMBOL-96a2d23cbac33807` · **Funkce:** `354–364` · **Původní název:** `test_rs08_dve_zpusobile_osoby_a_kladne_ci_projdou_8_z_8`

**Příprava:** Srovnání pro tři základní modely s kladným dolním CI (0,01); náhrady [`_stub_m1`](#symbol-fae1f73aabd0df04) včetně srovnání; [`_evaluate_study`](../backend/model-c-m1.md#symbol-91fc959d5c512005) nad [`_m1_arrays`](#symbol-787e8d50579d7fca) se dvěma způsobilými osobami.

**Požadovaný assert contract:** `required_check_count` je 8, `passed_check_count` 8 a `passes_model_c_m1` pravda.

**Meze:** Srovnání je také nahrazené; ověřuje se jen sčítání kontrol brány. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-7cfe1a41fbd37246"></a>
#### 12. RS13: dávka před zámkem si nesáhne do zamčených hodin

**ID:** `SYMBOL-7cfe1a41fbd37246` · **Funkce:** `450–469` · **Původní název:** `test_rs13_davka_pred_zamkem_si_nesahne_do_zamcenych_hodin`

**Příprava:** Den 1. 1. 2026 z [`_personal_subject`](#symbol-9406732436da0ac4) s hypem 12:15–12:35; [`_run_personal_m0`](#symbol-dedc9286f123c522) s dávkou v 11:00 (hranice holdoutu 12:00).

**Požadovaný assert contract:** `positive_clean_example_count` a `clean_example_count` jsou 0, `outcome_crosses_sealed_raw_end_count` je 1 a `boundary_policy` je `feature-and-complete-outcome-before-exclusive-raw-end-v2`.

**Meze:** Hranici `raw_end` 11:30 uvádí jen docstring; test ji nenastavuje ani nečte. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-57de5f754517134f"></a>
#### 13. RS13: dávka s celým oknem před zámkem se hodnotí dál

**ID:** `SYMBOL-57de5f754517134f` · **Funkce:** `472–482` · **Původní název:** `test_rs13_davka_s_celym_oknem_pred_zamkem_se_hodnoti_dal`

**Příprava:** Stejná příprava s hypem 7:00–7:20 a dávkou v 6:00.

**Požadovaný assert contract:** `clean_example_count` a `positive_clean_example_count` jsou 1.

**Meze:** Kontrolní případ k předchozímu. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-c-v6-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_c_v6_2026_09_2x.py` · **Umístění:** `1–482` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `datetime`, `timedelta`, `timezone`, `Path`, `SimpleNamespace`, `numpy`, `pytest`, [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4) a [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24), `MODEL_C_LABEL_VERSION`, [`DoseAction`](../backend/model-bc-kontrakty.md#symbol-0a47cd014626082d) a [`evaluate_dose_action`](../backend/model-bc-kontrakty.md#symbol-37ea7317efeb699d), ze `services/model_c_risk.py` [`build_subject_risk_dataset`](../backend/model-c-riziko.md#symbol-2ad56516c00eb401), `calibration_summary` a [`paired_subject_bootstrap_auprc`](../backend/model-c-riziko.md#symbol-abd1a167ce8e5384) a [`CoverageInterval`](../backend/model-a-data.md#symbol-54e732197fb09685) a [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5). Docstring modulu (ř. 7–8) uvádí, že každý test by na kódu před V6-A spadl a že důvod je u každého testu. Vlastní docstring ani komentář nemají případy 6, 7, 9 a 11; nad nimi je jen společný komentář bloku RS03 (ř. 158–160), RS07 (ř. 208–210) a RS08 (ř. 264–266). Zda testy před opravou padaly, tato reference neověřuje; jde o záměr a historii, ne o doložený výsledek.

<a id="symbol-94ace6e62dcc3702"></a>
#### `setup_schema`

**ID:** `SYMBOL-94ace6e62dcc3702` · **Umístění:** `39–41` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) s rozsahem `session`; docstring: čisté výpočty bez PostgreSQL. Tělo je jen `yield`. Přepisuje stejnojmennou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)). Jménem ji žádný případ nežádá.

<a id="symbol-ce8471c6c9799574"></a>
#### `_series_with_low`

**ID:** `SYMBOL-ce8471c6c9799574` · **Umístění:** `51–60` · **Role:** pomocná definice

Vstupy: první a poslední minuta poklesu po dávce. Vrátí 145 časů po 5 min (0:00–12:00), CGM 108 mg/dL s body 45 mg/dL v daném rozsahu minut (krok 5) a dávky s 1,5 U v bodě `_DOSE_INDEX`. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 1, 2).

<a id="symbol-d4f98ca7bd33fbb6"></a>
#### `_contract_label`

**ID:** `SYMBOL-d4f98ca7bd33fbb6` · **Umístění:** `63–106` · **Role:** pomocná definice

Vstupy: časy a CGM v mg/dL. Sestaví čtení [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24) (hodnota děleno 18, zdroj `dexcom`), osobu [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) s pokrytím inzulinu ±6 h a akci [`DoseAction`](../backend/model-bc-kontrakty.md#symbol-0a47cd014626082d) 1,5 U v bodě dávky; zavolá [`evaluate_dose_action`](../backend/model-bc-kontrakty.md#symbol-37ea7317efeb699d) s [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4), ověří `eligible` (jinak aserce s důvodem) a vrátí `label_l2`. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 1, 2).

<a id="symbol-72a128fc6d29db8c"></a>
#### `_relative_surface`

**ID:** `SYMBOL-72a128fc6d29db8c` · **Umístění:** `213–238` · **Role:** pomocná definice

Vstup: `positive_slot` (`mid` nebo `top`). Vrátí slovník polí pro 8 osob po 40 oknech (15 s percentilem 0,9, 15 s 0,3, 10 s 0,65); na osobu připadají 3 L2, při `top` v horní skupině, jinak 1 v horní a 2 ve střední. Kohorta `C`, `prior_counts` 100. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 8, 9).

<a id="symbol-787e8d50579d7fca"></a>
#### `_m1_arrays`

**ID:** `SYMBOL-787e8d50579d7fca` · **Umístění:** `269–292` · **Role:** pomocná definice

Vstup: počet osob s oběma třídami. Vrátí pole pro 200 osob po 10 příkladech (nulové příznaky 3 sloupců, labely, osoby, počty dávek a nulová pozdější dávka); osoby s oběma třídami mají jednu jedničku, ostatní střídavě samé jedničky nebo nuly. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 10, 11).

<a id="symbol-fae1f73aabd0df04"></a>
#### `_stub_m1`

**ID:** `SYMBOL-fae1f73aabd0df04` · **Umístění:** `295–328` · **Role:** pomocná definice

Vstupy: `monkeypatch` a volitelně `comparisons`. Importuje `scripts.model_c_m1_risk_backtest` a nahradí v něm fit, predikce, panely metrik a citlivosti a kalibraci pevnými hodnotami (vnořená [`_stub_m1.predict`](#symbol-0d4d766adde30bf7) a lambdy v tabulce níže); při zadaném `comparisons` nahradí i `paired_subject_bootstrap_auprc`. Vrátí modul skriptu. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 10, 11).

<a id="symbol-0d4d766adde30bf7"></a>
#### `_stub_m1.predict` (vnořená funkce)

**ID:** `SYMBOL-0d4d766adde30bf7` · **Umístění:** `298–300` · **Role:** pomocná definice · **Vlastník:** [`_stub_m1`](#symbol-fae1f73aabd0df04)

Vstupy: modely (ignoruje) a příznaky. Vrátí pro `base_rate`, `clinical_rule`, `logistic_core` a `lightgbm` stejné lineární skóre 0,05 až 0,95 délky příznaků. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_stub_m1`) na ř. 303.

<a id="symbol-9406732436da0ac4"></a>
#### `_personal_subject`

**ID:** `SYMBOL-9406732436da0ac4` · **Umístění:** `372–399` · **Role:** pomocná definice

Vstupy: začátek dne a okraje poklesu. Vrátí osobu [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) (`personal`, `me`) s čteními [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24) po 5 min 16 h (2,5 mmol/l v okně poklesu, jinak 6,5) a pokrytím inzulinu na celých 16 h. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 12, 13).

<a id="symbol-dedc9286f123c522"></a>
#### `_run_personal_m0`

**ID:** `SYMBOL-dedc9286f123c522` · **Umístění:** `402–447` · **Role:** pomocná definice

Vstupy: `monkeypatch`, osoba a čas dávky. Importuje `scripts.model_c_m0_data_audit`, lambdami (tabulka níže) nahradí načtení osobního exportu, zmrazený split s holdoutem 12:00, čtení dávky 2,0 U v zadaném čase, kontext a jeho dostupnost a zavolá [`_personal_examples`](../backend/model-c-m0.md#symbol-3fbd7c59540b8fb7) s neexistujícími cestami. Vrátí souhrn. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 12, 13).

## Modul 5: `test_model_production_skeleton.py`

**Zdroj:** `backend/tests/test_model_production_skeleton.py`

Docstring: čisté testy nepřipojené produkční kostry Model A. Modul kontroluje shodu příznaků tréninku a servírování ([`build_samples`](../backend/model-a-vyzkum.md#symbol-44bec7795c22c01a), [`cgm_feature_vector`](../backend/model-a.md#symbol-f96bebda3d7d263b), [`features_at`](../backend/model-a.md#symbol-91e15fdaebf40a7b)), odmítnutí čísla v [`ModelAServingService`](../backend/model-a.md#symbol-feea52363ad01b4f), hranici zápisu stínu ([`_coerce_infer_result`](../backend/model-a.md#symbol-06c34dc9f2e1f133)), kotvené párování reality ([`_construct_anchored_label`](../backend/model-a.md#symbol-f060fc6e9610c0c2)), okno pro automatický rollback ([`_record_rollback_sample`](../backend/model-a.md#symbol-ad1b9ce4dfa3c886), [`RollbackPolicy`](../backend/model-a.md#symbol-81f50adb63d6dfda), [`evaluate_rollback`](../backend/model-a.md#symbol-5585fc10e0474738)), načtení neschváleného balíku pro stín ([`infer`](../backend/model-a.md#symbol-2fb7e51d7638c700)) a registr balíků ([`stage_bundle`](../backend/model-a.md#symbol-91245e8d69f708c8)). Čtení CGM skládá [`_readings`](#symbol-400f9834f91072e4); prediktor nahrazují [`FakePredictor`](#symbol-09b828e248bbe9a7) a [`CapturingPredictor`](#symbol-8e26d207d3436564). Konstanta `UTC` nemá vlastní identitu. Vlastní [`setup_schema`](#symbol-33b67b6710d2b36c) přepisuje fixture conftestu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní; `tmp_path` používají dva (č. 12 a 13), `monkeypatch` z nich jen č. 12.

### Dohledatelné test cases

<a id="symbol-84db0980936583e9"></a>
#### 1. Trénink a servírování používají stejné hodnoty příznaků

**ID:** `SYMBOL-84db0980936583e9` · **Funkce:** `85–90` · **Původní název:** `test_training_and_serving_use_byte_equivalent_feature_values`

**Příprava:** Vzorky z [`build_samples`](../backend/model-a-vyzkum.md#symbol-44bec7795c22c01a) nad [`_readings`](#symbol-400f9834f91072e4); první vzorek s neprázdným [`cgm_feature_vector`](../backend/model-a.md#symbol-f96bebda3d7d263b) a [`features_at`](../backend/model-a.md#symbol-91e15fdaebf40a7b) v jeho čase rozhodnutí.

**Požadovaný assert contract:** Servírované příznaky jsou dostupné a jejich hodnoty se rovnají vektoru tréninku.

**Meze:** Rovnost hodnot, ne bajtů; jeden vzorek. Vazba: [CALC-MODEL-A](../../medicina/model-a.md).

<a id="symbol-5b954c2a2020d5bb"></a>
#### 2. Odmítnutí kontraktem vrátí nedostupnost bez náhradního čísla

**ID:** `SYMBOL-5b954c2a2020d5bb` · **Funkce:** `93–99` · **Původní název:** `test_contract_abstain_returns_unavailable_without_fallback_number`

**Příprava:** Čas rozhodnutí 1. 1. 2026 00:30 UTC. [`ModelAServingService`](../backend/model-a.md#symbol-feea52363ad01b4f) s [`FakePredictor`](#symbol-09b828e248bbe9a7) a maximální šířkou intervalu 5,0 mmol/l; čtení z [`_readings`](#symbol-400f9834f91072e4) s konfliktem druhého senzoru v 00:30.

**Požadovaný assert contract:** Stav je `unavailable`, důvod `concurrent_sensor_conflict` a `prediction_mmol` je `None`.

**Meze:** Jeden typ konfliktu. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-ecbba9c32a1fc333"></a>
#### 3. Příliš široký interval vede k odmítnutí

**ID:** `SYMBOL-ecbba9c32a1fc333` · **Funkce:** `102–110` · **Původní název:** `test_too_wide_interval_abstains`

**Příprava:** Čas rozhodnutí 1. 1. 2026 00:30 UTC. Prediktor vrací bod 6,0 a interval 1,0–12,0; maximum šířky 5,0.

**Požadovaný assert contract:** Stav `unavailable`, důvod `prediction_interval_too_wide`, `prediction_mmol` je `None`.

**Meze:** Jedna kombinace bodu a intervalu. Vazba: [CALC-MODEL-A-INTERVAL](../../medicina/model-a.md).

<a id="symbol-42118683f1eb3d95"></a>
#### 4. Interval obalí nezměněný bod

**ID:** `SYMBOL-42118683f1eb3d95` · **Funkce:** `113–129` · **Původní název:** `test_serving_interval_envelopes_unchanged_point_prediction`

**Příprava:** Čas rozhodnutí 1. 1. 2026 00:30 UTC. Prediktor vrací bod 6,0 a interval 6,5–7,0.

**Požadovaný assert contract:** Stav `available`, bod 6,0, dolní mez 6,0, horní 7,0 a bod leží mezi mezemi.

**Meze:** Ukazuje rozšíření dolní meze k bodu; jiný směr se nezkouší. Vazba: [CALC-MODEL-A-INTERVAL](../../medicina/model-a.md).

<a id="symbol-6c0a4f6ab1860e4b"></a>
#### 5. Obálka bodu dál podléhá maximální šířce

**ID:** `SYMBOL-6c0a4f6ab1860e4b` · **Funkce:** `132–142` · **Původní název:** `test_point_envelope_still_obeys_maximum_width_abstain`

**Příprava:** Čas rozhodnutí 1. 1. 2026 00:30 UTC. Prediktor vrací bod 1,0 a interval 6,5–7,0 (po obalení širší než 5,0).

**Požadovaný assert contract:** Stav `unavailable`, důvod `prediction_interval_too_wide`, bod `None`.

**Meze:** Šířku obálky test nepočítá, jen výsledek. Vazba: [CALC-MODEL-A-INTERVAL](../../medicina/model-a.md).

<a id="symbol-973caae8e04557c5"></a>
#### 6. Hranice zápisu stínu odmítne bod mimo interval

**ID:** `SYMBOL-973caae8e04557c5` · **Funkce:** `145–162` · **Původní název:** `test_shadow_write_boundary_rejects_point_outside_interval`

**Příprava:** Odpověď jako `SimpleNamespace` se stavem `available`, bodem 6,0 a intervalem 6,5–7,0; [`_coerce_infer_result`](../backend/model-a.md#symbol-06c34dc9f2e1f133) s latencí 1,0.

**Požadovaný assert contract:** Stav `unavailable`, důvod `point_outside_prediction_interval` a bod i obě meze jsou `None`.

**Meze:** Jen nekoherentní vstup. Vazba: [CALC-MODEL-A-INTERVAL](../../medicina/model-a.md).

<a id="symbol-373768b5e252f011"></a>
#### 7. Hranice zápisu stínu ověří i nativní výsledek

**ID:** `SYMBOL-373768b5e252f011` · **Funkce:** `165–180` · **Původní název:** `test_shadow_write_boundary_also_validates_native_result`

**Příprava:** Nativní [`ModelInferResult`](../backend/model-a.md#symbol-bd8e97a08da04a09) se stavem `ok`, bodem 6,0 a intervalem 6,5–7,0; [`_coerce_infer_result`](../backend/model-a.md#symbol-06c34dc9f2e1f133).

**Požadovaný assert contract:** Stav `unavailable` a důvod `point_outside_prediction_interval`.

**Meze:** Meze výsledku se zde nekontrolují. Vazba: [CALC-MODEL-A-INTERVAL](../../medicina/model-a.md).

<a id="symbol-122bac19826e5e26"></a>
#### 8. Párování reality používá přesný uložený cíl

**ID:** `SYMBOL-122bac19826e5e26` · **Funkce:** `183–224` · **Původní název:** `test_shadow_actual_matching_uses_exact_persisted_target`

**Příprava:** Čas rozhodnutí 1. 1. 2026 00:30 UTC. Cíl o 30 min později; kotva `single_causal_candidate` na čtení `d-30` se [`_sensor_key_sha256`](../backend/model-a.md#symbol-f9aabf217d4628f1) senzoru `dexcom-a`; [`_construct_anchored_label`](../backend/model-a.md#symbol-f060fc6e9610c0c2) nad [`_readings`](#symbol-400f9834f91072e4). Komentář odkazuje na V6-Z a smazanou starší funkci.

**Požadovaný assert contract:** Label má cílový čas, čtení s tímto časem a hodnotu přibližně 6,0; cíl o 5 min posunutý vyhodí `ValueError` s `target_mismatch`; kotva s jiným senzorem dá hodnotu `None` a důvod `anchor_missing_or_changed`.

**Meze:** Smazanou funkci test nekontroluje. Vazba: [CALC-MODEL-A](../../medicina/model-a.md).

<a id="symbol-6787c43739a76f8f"></a>
#### 9. Odmítnutí kontraktem se nepočítá do okna rollbacku

**ID:** `SYMBOL-6787c43739a76f8f` · **Funkce:** `227–262` · **Původní název:** `test_contract_abstain_is_excluded_from_eligible_rollback_window`

**Příprava:** Stav stínu se před případem i po něm vrací přes [`reset_shadow_runtime_state`](../backend/model-a.md#symbol-3288c9e406cbb6f0); 40× [`_record_rollback_sample`](../backend/model-a.md#symbol-ad1b9ce4dfa3c886) s nedostupností `required_cgm_lags_unavailable`, pak 30× s výsledkem `ok`.

**Požadovaný assert contract:** Po prvních 40 je okno `_shadow_state.window` prázdné a rollback neproběhl; po 30 úspěších má okno 30 vzorků a rollback stále neproběhl.

**Meze:** Prahy rollbacku test nečte. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-28cca049faaaa5d6"></a>
#### 10. Chyba běhu dál spustí rollback dostupnosti

**ID:** `SYMBOL-28cca049faaaa5d6` · **Funkce:** `265–287` · **Původní název:** `test_runtime_failure_still_triggers_eligible_availability_rollback`

**Příprava:** Způsobilost přes [`is_eligible_shadow_attempt`](../backend/model-a.md#symbol-188fc21d52777ac9) se stavem `unavailable` a důvodem `model_error`; pak 30× [`_record_rollback_sample`](../backend/model-a.md#symbol-ad1b9ce4dfa3c886) s touto chybou mezi dvěma resety stavu.

**Požadovaný assert contract:** Pokus je způsobilý a po 30 chybách je `rolled_back` pravda.

**Meze:** Počet vzorků potřebný k rollbacku test nečte. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-7aa8f5388dd9aa74"></a>
#### 11. Predikce ignoruje budoucí a dosud nedostupná data

**ID:** `SYMBOL-7aa8f5388dd9aa74` · **Funkce:** `290–327` · **Původní název:** `test_predict_ignores_future_and_not_yet_available_contract_data`

**Příprava:** Čas rozhodnutí 1. 1. 2026 00:30 UTC. Kauzální čtení z [`_readings`](#symbol-400f9834f91072e4) do 00:30 a jejich rozšíření o čtení s budoucím časem a o čtení s budoucí dostupností; dva [`CapturingPredictor`](#symbol-8e26d207d3436564) a dvě služby [`ModelAServingService`](../backend/model-a.md#symbol-feea52363ad01b4f).

**Požadovaný assert contract:** Obě odpovědi jsou shodné, stav `available` a oba prediktory dostaly stejné příznaky.

**Meze:** Dvě konkrétní budoucí čtení. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-83f3a8c27cb3c6ec"></a>
#### 12. Funkce infer načte pro stín neschválený balík

**ID:** `SYMBOL-83f3a8c27cb3c6ec` · **Funkce:** `330–352` · **Původní název:** `test_module_infer_loads_unapproved_bundle_for_shadow`

**Příprava:** Proměnné prostředí `MODEL_A_REGISTRY_ROOT` (`tmp_path`) a `MODEL_A_MODEL_ID`; `from_directory` třídy [`LightGbmPredictorBundle`](../backend/model-a.md#symbol-e242f8b3efb0ff3b) nahrazena vnořenou [`test_module_infer_loads_unapproved_bundle_for_shadow.fake_loader`](#symbol-0cf099ca73cc5dcf); cache [`_shadow_serving_service`](../backend/model-a.md#symbol-0f3907a872c27aab) se vyčistí před a po; [`infer`](../backend/model-a.md#symbol-2fb7e51d7638c700) v 00:30.

**Požadovaný assert contract:** Stav `available` a loader byl volán jednou s adresářem modelu a `require_serving_approved` nepravda.

**Meze:** Skutečný balík ani schválení se nečtou. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-771240cf9260abad"></a>
#### 13. Registr připraví ověřený, neschválený a neměnný balík

**ID:** `SYMBOL-771240cf9260abad` · **Funkce:** `355–377` · **Původní název:** `test_registry_stages_verified_unapproved_immutable_bundle`

**Příprava:** Manifest `model-a-test-v1` s neschváleným servírováním a artefaktem `point.txt`; [`stage_bundle`](../backend/model-a.md#symbol-91245e8d69f708c8) do `tmp_path`.

**Požadovaný assert contract:** Vznikne `manifest.json`; opakované uložení se stejným obsahem vrátí stejný adresář; změněný artefakt vyhodí `FileExistsError`; obrácené pořadí `feature_names` vyhodí `ValueError` s `feature_names`.

**Meze:** Obsah uloženého manifestu se nečte. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-a9e5380204ba2f32"></a>
#### 14. Politika stínu má výslovné spouštěče rollbacku

**ID:** `SYMBOL-a9e5380204ba2f32` · **Funkce:** `380–396` · **Původní název:** `test_shadow_policy_has_explicit_rollback_triggers`

**Příprava:** Čas rozhodnutí 1. 1. 2026 00:30 UTC. Odpověď [`ModelAServingService`](../backend/model-a.md#symbol-feea52363ad01b4f) s [`FakePredictor`](#symbol-09b828e248bbe9a7); [`make_shadow_record`](../backend/model-a.md#symbol-2fad97085b5c859a) s latencí 300 ms a skutečnou hodnotou 9,0; [`evaluate_rollback`](../backend/model-a.md#symbol-5585fc10e0474738) s výchozí [`RollbackPolicy`](../backend/model-a.md#symbol-81f50adb63d6dfda), dvěma způsobilými pokusy a základním MAE 1,0.

**Požadovaný assert contract:** Rollback je požadován a spouštěče obsahují `eligible_availability_below_floor`, `p95_latency_above_limit` a `prospective_mae_degradation`.

**Meze:** Hodnoty prahů výchozí politiky test nečte. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-production-skeleton"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_production_skeleton.py` · **Umístění:** `1–396` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje [`build_samples`](../backend/model-a-vyzkum.md#symbol-44bec7795c22c01a), [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4), [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24), `FEATURE_NAMES`, `FEATURE_VERSION`, [`cgm_feature_vector`](../backend/model-a.md#symbol-f96bebda3d7d263b), [`features_at`](../backend/model-a.md#symbol-91e15fdaebf40a7b), [`stage_bundle`](../backend/model-a.md#symbol-91245e8d69f708c8), modul `model_service` a [`ModelAServingService`](../backend/model-a.md#symbol-feea52363ad01b4f), ze `services/model_shadow.py` [`RollbackPolicy`](../backend/model-a.md#symbol-81f50adb63d6dfda), [`evaluate_rollback`](../backend/model-a.md#symbol-5585fc10e0474738), [`is_eligible_shadow_attempt`](../backend/model-a.md#symbol-188fc21d52777ac9) a [`make_shadow_record`](../backend/model-a.md#symbol-2fad97085b5c859a) a ze `services/model_shadow_service.py` [`ModelInferResult`](../backend/model-a.md#symbol-bd8e97a08da04a09), [`_coerce_infer_result`](../backend/model-a.md#symbol-06c34dc9f2e1f133), [`_construct_anchored_label`](../backend/model-a.md#symbol-f060fc6e9610c0c2), [`_sensor_key_sha256`](../backend/model-a.md#symbol-f9aabf217d4628f1), [`_record_rollback_sample`](../backend/model-a.md#symbol-ad1b9ce4dfa3c886), `_shadow_state` a [`reset_shadow_runtime_state`](../backend/model-a.md#symbol-3288c9e406cbb6f0).

<a id="symbol-33b67b6710d2b36c"></a>
#### `setup_schema`

**ID:** `SYMBOL-33b67b6710d2b36c` · **Umístění:** `35–36` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse` a bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-400f9834f91072e4"></a>
#### `_readings`

**ID:** `SYMBOL-400f9834f91072e4` · **Umístění:** `39–58` · **Role:** pomocná definice

Vstup jen jménem: `conflict`. Vrátí 14 čtení [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24) senzoru Dexcom po 5 min od 1. 1. 2026 00:00 do 01:05 (hodnota 5,0 plus minuty děleno 60); při `conflict` přidá v 00:30 čtení 9,0 z druhého senzoru Libre. Podle výskytu jména ve zdroji ho používá 9 ze 14 případů modulu (č. 1, 2, 3, 4, 5, 8, 11, 12, 14).

<a id="symbol-09b828e248bbe9a7"></a>
#### `FakePredictor`

**ID:** `SYMBOL-09b828e248bbe9a7` · **Umístění:** `61–72` · **Role:** pomocná definice

Náhradní prediktor s atributy `model_id`, `contract_version`, `feature_version` a `feature_names` podle modulu příznaků. Je rodičem třídy [`CapturingPredictor`](#symbol-8e26d207d3436564). Podle výskytu jména ve zdroji ho používá 6 ze 14 případů modulu (č. 2, 3, 4, 5, 12, 14).

<a id="symbol-94f24cc537c2d6a0"></a>
#### `FakePredictor.__init__` (metoda)

**ID:** `SYMBOL-94f24cc537c2d6a0` · **Umístění:** `67–68` · **Role:** pomocná definice · **Vlastník:** [`FakePredictor`](#symbol-09b828e248bbe9a7)

Uloží výstup (výchozí bod 6,0 a interval 5,0–7,0).

<a id="symbol-5c02af15f090b4c7"></a>
#### `FakePredictor.predict` (metoda)

**ID:** `SYMBOL-5c02af15f090b4c7` · **Umístění:** `70–72` · **Role:** pomocná definice · **Vlastník:** [`FakePredictor`](#symbol-09b828e248bbe9a7)

Aserce, že počet příznaků je počet `FEATURE_NAMES`; vrátí uložený výstup.

<a id="symbol-8e26d207d3436564"></a>
#### `CapturingPredictor`

**ID:** `SYMBOL-8e26d207d3436564` · **Umístění:** `75–82` · **Role:** pomocná definice

Potomek [`FakePredictor`](#symbol-09b828e248bbe9a7), který si zapamatuje příznaky každého volání. Podle výskytu jména ve zdroji ho používá 1 ze 14 případů modulu (č. 11).

<a id="symbol-04e6ee153ca54568"></a>
#### `CapturingPredictor.__init__` (metoda)

**ID:** `SYMBOL-04e6ee153ca54568` · **Umístění:** `76–78` · **Role:** pomocná definice · **Vlastník:** [`CapturingPredictor`](#symbol-8e26d207d3436564)

Zavolá rodiče a založí prázdný seznam `feature_calls`.

<a id="symbol-14e851ab91747139"></a>
#### `CapturingPredictor.predict` (metoda)

**ID:** `SYMBOL-14e851ab91747139` · **Umístění:** `80–82` · **Role:** pomocná definice · **Vlastník:** [`CapturingPredictor`](#symbol-8e26d207d3436564)

Přidá n-tici příznaků do `feature_calls` a vrátí výsledek rodiče.

<a id="symbol-0cf099ca73cc5dcf"></a>
#### `test_module_infer_loads_unapproved_bundle_for_shadow.fake_loader` (vnořená funkce)

**ID:** `SYMBOL-0cf099ca73cc5dcf` · **Umístění:** `333–335` · **Role:** pomocná definice · **Vlastník:** [případ 5.12 `test_module_infer_loads_unapproved_bundle_for_shadow`](#symbol-83f3a8c27cb3c6ec)

Vnořená funkce případu: náhrada `from_directory`. Vstupy: adresář modelu a jménem `require_serving_approved` (výchozí pravda). Zapíše dvojici do seznamu `calls` a vrátí nový [`FakePredictor`](#symbol-09b828e248bbe9a7). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 12) na ř. 342.

## Modul 6: `test_model_shadow_watermark_2026_08.py`

**Zdroj:** `backend/tests/test_model_shadow_watermark_2026_08.py`

Docstring modulu (26. 8. 2026) popisuje dvě opravy stínového běhu Model A ve `services/model_shadow_service.py`: vysoká čára (watermark) se vede pro každý zdroj CGM zvlášť, protože globální čára podle času měření tiše přeskakovala zpětně zapsaná čtení Dexcomu (docstring uvádí naměřenou ztrátu asi 25 %), a unikát zápisu obsahuje `sensor_source`. Testy jdou ve čtyřech blocích: čistá logika oken [`plan_source_windows`](../backend/model-a.md#symbol-3c9c98a10e43ed75), férové dělení rozpočtu [`merge_fair_share`](../backend/model-a.md#symbol-a0f2fd78573a21a2) a [`dedupe_triggers`](../backend/model-a.md#symbol-2d02f70fc8ce847b), orchestrace [`run_shadow_cycle`](../backend/model-a.md#symbol-056bc72261f5cf55) s vrstvou DB nahrazenou přes [`_install_fake_db_layer`](#symbol-d2f98993ca75025c) a [`_FakeDb`](#symbol-0e9896f271ae6111) a kontrakt kódu s migrací 0073. Pomocné definice: [`_t`](#symbol-20be62b041acbca8) (čas o zadané minuty dříve), [`_triggers`](#symbol-3f7768b09d161150) a fixture [`frozen_now`](#symbol-69e53c58be56eca3). Konstanty `UTC`, `LIBRE` (`libre_api`) a `DEXCOM` (`dexcom_g7`) nemají vlastní identitu. Podle docstringu běží testy bez databáze a v prostředí bez PostgreSQL se mají pouštět s `--noconftest`; skutečné chování unikátu v PostgreSQL má podle něj ověřovat `tests/test_migrations.py` (nečteno). Modul `setup_schema` nepřepisuje; automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu (přijatá reference W2-01) se při běhu s conftestem uplatní i tady. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní; asynchronní funkce služby spouštějí přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-4b6271e0fb078f0a"></a>
#### 1. Okna se plánují pro každý zdroj, ne globálně

**ID:** `SYMBOL-4b6271e0fb078f0a` · **Funkce:** `55–72` · **Původní název:** `test_plan_source_windows_je_per_zdroj_a_ne_globalni`

**Příprava:** Čas 26. 8. 2026 12:00 UTC, podlaha `now − MAX_BACKFILL`; [`plan_source_windows`](../backend/model-a.md#symbol-3c9c98a10e43ed75) pro Libre (čára před 1 min) a Dexcom (před 20 min).

**Požadovaný assert contract:** Libre má okno od své čáry, Dexcom od své, a čára Dexcomu je dřív než čára Libre.

**Meze:** Hodnotu `MAX_BACKFILL` test nečte. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-72e0857fe0733598"></a>
#### 2. Okna drží podlahu MAX_BACKFILL

**ID:** `SYMBOL-72e0857fe0733598` · **Funkce:** `75–90` · **Původní název:** `test_plan_source_windows_drzi_podlahu_max_backfill`

**Příprava:** Čára Libre před 3 dny, Dexcom před 5 min.

**Požadovaný assert contract:** Libre začíná na podlaze, Dexcom na své čáře.

**Meze:** Docstring uvádí 2 h; konstantu test nečte, porovnává jen s podlahou. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-54bd7448284dd87b"></a>
#### 3. Nový zdroj začíná na podlaze

**ID:** `SYMBOL-54bd7448284dd87b` · **Funkce:** `93–100` · **Původní název:** `test_plan_source_windows_novy_zdroj_startuje_na_podlaze`

**Příprava:** Jen Dexcom, bez čar.

**Požadovaný assert contract:** Výsledek je jediné okno Dexcomu od podlahy.

**Meze:** Jeden zdroj. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-9b883288e84449ad"></a>
#### 4. Prázdné zdroje se ignorují a pořadí je deterministické

**ID:** `SYMBOL-9b883288e84449ad` · **Funkce:** `103–109` · **Původní název:** `test_plan_source_windows_ignoruje_prazdne_zdroje_a_radi_deterministicky`

**Příprava:** Zdroje Libre, prázdný řetězec, Dexcom, znovu Libre a `None`, bez čar.

**Požadovaný assert contract:** Zdroje oken jsou přesně seřazené `dexcom_g7` a `libre_api`.

**Meze:** Časy oken se nekontrolují. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-308f7ffc8f9bed42"></a>
#### 5. Férové dělení nevyhladoví řidší zdroj

**ID:** `SYMBOL-308f7ffc8f9bed42` · **Funkce:** `122–142` · **Původní název:** `test_merge_fair_share_nevyhladovi_ridsi_zdroj`

**Příprava:** 120 spouštěčů Libre a 24 Dexcomu z [`_triggers`](#symbol-3f7768b09d161150); [`merge_fair_share`](../backend/model-a.md#symbol-a0f2fd78573a21a2) s rozpočtem `MAX_DECISIONS_PER_TICK`.

**Požadovaný assert contract:** Vybraných je právě rozpočet a z každého zdroje 15.

**Meze:** Rozpočet 30 vyplývá jen z očekávání 15 + 15; konstantu test nečte. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-0b8e0c17222c3ca0"></a>
#### 6. Nevyužitá místa přetečou

**ID:** `SYMBOL-0b8e0c17222c3ca0` · **Funkce:** `145–159` · **Původní název:** `test_merge_fair_share_nevyuzita_mista_pretecou`

**Příprava:** 100 spouštěčů Libre a 3 Dexcomu; stejné volání.

**Požadovaný assert contract:** Libre dostane 27 a Dexcom 3; celkem rozpočet.

**Meze:** Stejně jako v předchozím případu. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-71b096877e81d756"></a>
#### 7. Ustálený provoz projde celý

**ID:** `SYMBOL-71b096877e81d756` · **Funkce:** `162–172` · **Původní název:** `test_merge_fair_share_ustaleny_provoz_projde_cely`

**Příprava:** 5 spouštěčů Libre a 1 Dexcomu.

**Požadovaný assert contract:** Vybraných je 6.

**Meze:** Docstring uvádí přepočet na hodinové četnosti; test kontroluje jen součet. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-be283f305d592180"></a>
#### 8. Uvnitř zdroje se bere od nejstaršího

**ID:** `SYMBOL-be283f305d592180` · **Funkce:** `175–182` · **Původní název:** `test_merge_fair_share_bere_od_nejstarsiho`

**Příprava:** 10 spouštěčů Libre; rozpočet 3.

**Požadovaný assert contract:** Vybrané časy jsou první tři.

**Meze:** Jeden zdroj. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-385686d78aa3d3ae"></a>
#### 9. Hraniční vstupy férového dělení

**ID:** `SYMBOL-385686d78aa3d3ae` · **Funkce:** `185–189` · **Původní název:** `test_merge_fair_share_hranicni_vstupy`

**Příprava:** Prázdný slovník s rozpočtem 30, pět spouštěčů s rozpočtem 0 a prázdný seznam zdroje s rozpočtem 30.

**Požadovaný assert contract:** Všechny tři výsledky jsou prázdné seznamy.

**Meze:** Záporný rozpočet se nezkouší. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-c433abd38c7234cd"></a>
#### 10. Deduplikace zahodí jen shodný zdroj i čas

**ID:** `SYMBOL-c433abd38c7234cd` · **Funkce:** `192–202` · **Původní název:** `test_dedupe_triggers_zahodi_jen_shodny_zdroj_i_cas`

**Příprava:** Dva stejné spouštěče Libre a jeden Dexcom v témže čase; [`dedupe_triggers`](../backend/model-a.md#symbol-2d02f70fc8ce847b).

**Požadovaný assert contract:** Zdroje výsledku jsou Libre a Dexcom v tomto pořadí.

**Meze:** Časy výsledku se nekontrolují. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-373a481e4d5dafba"></a>
#### 11. Pozdní čtení Dexcomu se musí stát bodem rozhodnutí

**ID:** `SYMBOL-373a481e4d5dafba` · **Funkce:** `277–313` · **Původní název:** `test_pozdni_dexcom_reading_se_MUSI_stat_decision_pointem`

**Příprava:** Čas `now` z [`frozen_now`](#symbol-69e53c58be56eca3) (26. 8. 2026 12:00 UTC); vrstva DB z [`_install_fake_db_layer`](#symbol-d2f98993ca75025c). Čára Libre 11:59, čtení Libre 11:59 a Dexcom 11:50 (zapsané pozdě); pomocná aserce ověří, že stará globální čára by čtení Dexcomu vyloučila; [`run_shadow_cycle`](../backend/model-a.md#symbol-056bc72261f5cf55) s [`_FakeDb`](#symbol-0e9896f271ae6111) pro uživatele 1.

**Požadovaný assert contract:** Vrátí 1 a vložen je jeden řádek se zdrojem Dexcom a `decision_at` 11:50; zachycené `since` je u Dexcomu podlaha a u Libre jeho čára.

**Meze:** Docstring označuje případ za jádro opravy; vrstva DB je nahrazená, SQL se neověřuje. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-ce94eadca9ad2005"></a>
#### 12. Dva zdroje ve stejné vteřině dají dva řádky

**ID:** `SYMBOL-ce94eadca9ad2005` · **Funkce:** `316–338` · **Původní název:** `test_dva_zdroje_ve_stejne_vterine_daji_DVA_radky`

**Příprava:** Čas `now` z [`frozen_now`](#symbol-69e53c58be56eca3) (26. 8. 2026 12:00 UTC); vrstva DB z [`_install_fake_db_layer`](#symbol-d2f98993ca75025c). Bez čar; Libre i Dexcom před 3 min.

**Požadovaný assert contract:** Vrátí 2; vložené řádky mají zdroje Libre a Dexcom, stejný `decision_at` a dva různé klíče (uživatel, čas, zdroj).

**Meze:** Unikát v databázi se zde neověřuje. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-436aed5adcda813b"></a>
#### 13. Stejný čas rozhodnutí volá model jen jednou

**ID:** `SYMBOL-436aed5adcda813b` · **Funkce:** `341–369` · **Původní název:** `test_stejny_decision_at_vola_model_jen_jednou`

**Příprava:** Čas `now` z [`frozen_now`](#symbol-69e53c58be56eca3) (26. 8. 2026 12:00 UTC); vrstva DB z [`_install_fake_db_layer`](#symbol-d2f98993ca75025c). Stejné vstupy jako v předchozím případu; `_call_model` nahrazen vnořenou [`test_stejny_decision_at_vola_model_jen_jednou.counting_call_model`](#symbol-abde7f7402c21ab6).

**Požadovaný assert contract:** Model byl volán jednou se sdíleným časem a vloženy jsou dva řádky.

**Meze:** Vliv na okno rollbacku uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-e2cb7e7c2d6a5c9a"></a>
#### 14. Zdroj bez nových čtení neblokuje druhý

**ID:** `SYMBOL-e2cb7e7c2d6a5c9a` · **Funkce:** `372–387` · **Původní název:** `test_zdroj_bez_novych_readingu_neblokuje_druhy`

**Příprava:** Čas `now` z [`frozen_now`](#symbol-69e53c58be56eca3) (26. 8. 2026 12:00 UTC); vrstva DB z [`_install_fake_db_layer`](#symbol-d2f98993ca75025c). Čáry Libre před 3 min a Dexcom před 4 min; čtení Libre před 2 a 1 min a Dexcom před 9 min.

**Požadovaný assert contract:** Vrátí 2, vložené řádky jsou jen ze zdroje Libre a zalogovaný výběr je `{LIBRE: 2}`.

**Meze:** Opačný směr (umlklé Libre) se nezkouší. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-9fc69f8a12cf33ca"></a>
#### 15. Bez aktivních zdrojů tik nic nedělá

**ID:** `SYMBOL-9fc69f8a12cf33ca` · **Funkce:** `390–397` · **Původní název:** `test_bez_aktivnich_zdroju_tik_nic_nedela`

**Příprava:** Čas `now` z [`frozen_now`](#symbol-69e53c58be56eca3) (26. 8. 2026 12:00 UTC); vrstva DB z [`_install_fake_db_layer`](#symbol-d2f98993ca75025c). Žádná čtení.

**Požadovaný assert contract:** Vrátí 0 a nic se nevložilo.

**Meze:** Prázdný vstup. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-0362a41c29622906"></a>
#### 16. Rozpočet tiku se dodrží i přes zdroje

**ID:** `SYMBOL-0362a41c29622906` · **Funkce:** `400–421` · **Původní název:** `test_rozpocet_tiku_se_dodrzi_i_pres_zdroje`

**Příprava:** Čas `now` z [`frozen_now`](#symbol-69e53c58be56eca3) (26. 8. 2026 12:00 UTC); vrstva DB z [`_install_fake_db_layer`](#symbol-d2f98993ca75025c). 99 čtení Libre a 99 Dexcomu po sekundách od podlahy.

**Požadovaný assert contract:** Vrátí `MAX_DECISIONS_PER_TICK` a výběr je polovina rozpočtu pro každý zdroj.

**Meze:** Lichý rozpočet se nezkouší. Vazba: bez CALC karty (případ kontroluje orchestraci stínového běhu, rollback nebo registr modelu; přijatá reference CALC ID nemá).

<a id="symbol-8561cedc53bb0aa4"></a>
#### 17. ON CONFLICT obsahuje sensor_source

**ID:** `SYMBOL-8561cedc53bb0aa4` · **Funkce:** `427–469` · **Původní název:** `test_on_conflict_obsahuje_sensor_source`

**Příprava:** Vnořená třída [`test_on_conflict_obsahuje_sensor_source._CaptureDb`](#symbol-5bf128a1385f185c) zachytí příkaz; [`_insert_predictions`](../backend/model-a.md#symbol-81ac6f66f1485a5f) s jedním řádkem (Dexcom, stav `unavailable`); příkaz se zkompiluje dialektem PostgreSQL bez připojení.

**Požadovaný assert contract:** SQL obsahuje `on conflict` a část za ním obsahuje `sensor_source`, `decision_at` a `user_id`.

**Meze:** Kontrola textu zkompilovaného SQL; pořadí sloupců ani existenci unikátu v databázi neověřuje. Vazba: bez CALC karty (případ kontroluje text zdroje, verzi nebo tvar modelu, ne výpočet).

<a id="symbol-19622f344e5f1b9a"></a>
#### 18. Model má unikát se sensor_source

**ID:** `SYMBOL-19622f344e5f1b9a` · **Funkce:** `472–496` · **Původní název:** `test_model_ma_unikat_s_sensor_source`

**Příprava:** Uvnitř případu import [`ModelAShadowPrediction`](../backend/modely.md#symbol-8aa61433c9043b15); unikátní omezení z `__table__`.

**Požadovaný assert contract:** Existuje `uq_model_a_shadow_user_decision_source` se sloupci uživatel, čas rozhodnutí a zdroj; první dva jsou `user_id` a `decision_at`; `sensor_source` není nullable.

**Meze:** Kontroluje metadata modelu, ne databázi. Vazba: bez CALC karty (případ kontroluje text zdroje, verzi nebo tvar modelu, ne výpočet).

<a id="symbol-bad3031a0f36b939"></a>
#### 19. Migrace 0073 navazuje na 0072

**ID:** `SYMBOL-bad3031a0f36b939` · **Funkce:** `499–519` · **Původní název:** `test_migrace_0073_navazuje_na_0072`

**Příprava:** Načte `migrations/versions/0073_model_a_shadow_unique_per_source.py` přes `importlib` (spustí kód modulu, ne funkce migrace).

**Požadovaný assert contract:** Revize je `0073`, předchozí `0072`, `upgrade` a `downgrade` jsou volatelné a `UNKNOWN_SOURCE` migrace se rovná `UNKNOWN_SENSOR_SOURCE` služby.

**Meze:** Docstring: existence, ne běh. Migrace se zde nečetla. Vazba: bez CALC karty (případ kontroluje text zdroje, verzi nebo tvar modelu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-shadow-watermark-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_shadow_watermark_2026_08.py` · **Umístění:** `1–519` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `asyncio`, `datetime`, `timedelta`, `timezone`, `pytest`, dialekt `postgresql` ze SQLAlchemy a modul `services.model_shadow_service` jako `svc`.

<a id="symbol-20be62b041acbca8"></a>
#### `_t`

**ID:** `SYMBOL-20be62b041acbca8` · **Umístění:** `48–49` · **Role:** pomocná definice

Vstupy: počet minut a základní čas. Vrátí čas o tolik minut dříve. Podle výskytu jména ve zdroji ho používá 6 z 19 případů modulu (č. 1, 2, 11, 12, 13, 14).

<a id="symbol-3f7768b09d161150"></a>
#### `_triggers`

**ID:** `SYMBOL-3f7768b09d161150` · **Umístění:** `115–119` · **Role:** pomocná definice

Vstupy: zdroj, počet a základní čas. Vrátí seznam [`ShadowTrigger`](../backend/model-a.md#symbol-cbcf24b833f90c0f) daného zdroje po minutách od základního času. Podle výskytu jména ve zdroji ho používá 5 z 19 případů modulu (č. 5, 6, 7, 8, 9).

<a id="symbol-0e9896f271ae6111"></a>
#### `_FakeDb`

**ID:** `SYMBOL-0e9896f271ae6111` · **Umístění:** `208–220` · **Role:** pomocná definice

Docstring: minimální náhrada `AsyncSession`, která zachytává příkazy. Podle výskytu jména ve zdroji ho používá 6 z 19 případů modulu (č. 11, 12, 13, 14, 15, 16).

<a id="symbol-6c20019fcbf73d6b"></a>
#### `_FakeDb.__init__` (metoda)

**ID:** `SYMBOL-6c20019fcbf73d6b` · **Umístění:** `211–213` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-0e9896f271ae6111)

Založí prázdný seznam příkazů a počet commitů 0.

<a id="symbol-f426806f989f4db9"></a>
#### `_FakeDb.execute` (metoda)

**ID:** `SYMBOL-f426806f989f4db9` · **Umístění:** `215–217` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-0e9896f271ae6111)

Asynchronní; příkaz uloží a vyhodí `AssertionError` (žádný neočekávaný SQL dotaz).

<a id="symbol-9c1d677760e6a410"></a>
#### `_FakeDb.commit` (metoda)

**ID:** `SYMBOL-9c1d677760e6a410` · **Umístění:** `219–220` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-0e9896f271ae6111)

Asynchronní; zvýší počet commitů.

<a id="symbol-d2f98993ca75025c"></a>
#### `_install_fake_db_layer`

**ID:** `SYMBOL-d2f98993ca75025c` · **Umístění:** `223–267` · **Role:** pomocná definice

Vstupy: `monkeypatch` a jménem čáry, čtení (dvojice čas a zdroj) a slovník pro zachycení. Docstring: vrstva bez DB, která filtruje `timestamp > since` stejně jako SQL. Nahradí šest funkcí služby (aktivní zdroje, čáry, spouštěče, syrová čtení, vložení předpovědí a log stavu) vnořenými funkcemi níže. Podle výskytu jména ve zdroji ho používá 6 z 19 případů modulu (č. 11, 12, 13, 14, 15, 16).

<a id="symbol-df8aa8a21674fccf"></a>
#### `_install_fake_db_layer.fake_active_sources` (vnořená funkce)

**ID:** `SYMBOL-df8aa8a21674fccf` · **Umístění:** `237–238` · **Role:** pomocná definice · **Vlastník:** [`_install_fake_db_layer`](#symbol-d2f98993ca75025c)

Asynchronní; vrátí seřazenou množinu zdrojů ze čtení. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_install_fake_db_layer`) na ř. 262.

<a id="symbol-6c0d878f3ab70c2d"></a>
#### `_install_fake_db_layer.fake_watermarks` (vnořená funkce)

**ID:** `SYMBOL-6c0d878f3ab70c2d` · **Umístění:** `240–241` · **Role:** pomocná definice · **Vlastník:** [`_install_fake_db_layer`](#symbol-d2f98993ca75025c)

Asynchronní; vrátí kopii zadaných čar. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_install_fake_db_layer`) na ř. 263.

<a id="symbol-c5732c8a72dfcd71"></a>
#### `_install_fake_db_layer.fake_triggers` (vnořená funkce)

**ID:** `SYMBOL-c5732c8a72dfcd71` · **Umístění:** `243–251` · **Role:** pomocná definice · **Vlastník:** [`_install_fake_db_layer`](#symbol-d2f98993ca75025c)

Asynchronní; vstupy session, uživatel, zdroj, `since` a limit. Vybere čtení daného zdroje s časem po `since`, seřadí je podle času (lambda v tabulce níže), uloží `since` zdroje do zachycení a vrátí nejvýš limit spouštěčů. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_install_fake_db_layer`) na ř. 264.

<a id="symbol-2e956e79742b5ce3"></a>
#### `_install_fake_db_layer.fake_raw_readings` (vnořená funkce)

**ID:** `SYMBOL-2e956e79742b5ce3` · **Umístění:** `253–254` · **Role:** pomocná definice · **Vlastník:** [`_install_fake_db_layer`](#symbol-d2f98993ca75025c)

Asynchronní; vrátí prázdný seznam. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_install_fake_db_layer`) na ř. 265.

<a id="symbol-fed15bf6e27e6a2b"></a>
#### `_install_fake_db_layer.fake_insert` (vnořená funkce)

**ID:** `SYMBOL-fed15bf6e27e6a2b` · **Umístění:** `256–257` · **Role:** pomocná definice · **Vlastník:** [`_install_fake_db_layer`](#symbol-d2f98993ca75025c)

Asynchronní; uloží vložené řádky do zachycení pod `inserted`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_install_fake_db_layer`) na ř. 266.

<a id="symbol-26c672e4f35eb541"></a>
#### `_install_fake_db_layer.fake_log_state` (vnořená funkce)

**ID:** `SYMBOL-26c672e4f35eb541` · **Umístění:** `259–260` · **Role:** pomocná definice · **Vlastník:** [`_install_fake_db_layer`](#symbol-d2f98993ca75025c)

Asynchronní; uloží výběr po zdrojích do zachycení pod `picked`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_install_fake_db_layer`) na ř. 267.

<a id="symbol-69e53c58be56eca3"></a>
#### `frozen_now`

**ID:** `SYMBOL-69e53c58be56eca3` · **Umístění:** `271–274` · **Role:** pomocná definice

Fixture bez `autouse`; nahradí `_utcnow` služby lambdou s pevným časem 26. 8. 2026 12:00 UTC (tabulka níže) a vrátí tento čas. Jménem nebo přes `usefixtures` ji žádá 6 z 19 případů modulu (č. 11, 12, 13, 14, 15, 16).

<a id="symbol-5bf128a1385f185c"></a>
#### `test_on_conflict_obsahuje_sensor_source._CaptureDb` (vnořená třída)

**ID:** `SYMBOL-5bf128a1385f185c` · **Umístění:** `433–441` · **Role:** pomocná definice · **Vlastník:** [případ 6.17 `test_on_conflict_obsahuje_sensor_source`](#symbol-8561cedc53bb0aa4)

Vnořená třída případu: zachytí příkaz místo session. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 17) na ř. 443.

<a id="symbol-86051336146da526"></a>
#### `test_on_conflict_obsahuje_sensor_source._CaptureDb.__init__` (metoda)

**ID:** `SYMBOL-86051336146da526` · **Umístění:** `434–435` · **Role:** pomocná definice · **Vlastník:** [`test_on_conflict_obsahuje_sensor_source._CaptureDb`](#symbol-5bf128a1385f185c)

Nastaví zachycený příkaz na `None`.

<a id="symbol-932d1935d3bb1240"></a>
#### `test_on_conflict_obsahuje_sensor_source._CaptureDb.execute` (metoda)

**ID:** `SYMBOL-932d1935d3bb1240` · **Umístění:** `437–438` · **Role:** pomocná definice · **Vlastník:** [`test_on_conflict_obsahuje_sensor_source._CaptureDb`](#symbol-5bf128a1385f185c)

Asynchronní; uloží příkaz.

<a id="symbol-6d7c1e5c628ab7ab"></a>
#### `test_on_conflict_obsahuje_sensor_source._CaptureDb.commit` (metoda)

**ID:** `SYMBOL-6d7c1e5c628ab7ab` · **Umístění:** `440–441` · **Role:** pomocná definice · **Vlastník:** [`test_on_conflict_obsahuje_sensor_source._CaptureDb`](#symbol-5bf128a1385f185c)

Asynchronní; nedělá nic.

<a id="symbol-abde7f7402c21ab6"></a>
#### `test_stejny_decision_at_vola_model_jen_jednou.counting_call_model` (vnořená funkce)

**ID:** `SYMBOL-abde7f7402c21ab6` · **Umístění:** `351–355` · **Role:** pomocná definice · **Vlastník:** [případ 6.13 `test_stejny_decision_at_vola_model_jen_jednou`](#symbol-436aed5adcda813b)

Asynchronní vnořená funkce případu: náhrada `_call_model`. Zapíše čas volání a vrátí [`ModelInferResult`](../backend/model-a.md#symbol-bd8e97a08da04a09) se stavem `unavailable` a důvodem `model_not_deployed`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 13) na ř. 364.

## Modul 7: `test_n1_historie_isf_2026_09_28.py`

**Zdroj:** `backend/tests/test_n1_historie_isf_2026_09_28.py`

Docstring modulu (N1, 28. 9. 2026) cituje rozhodnutí majitele z plánu auditu a vyjmenovává hlídané body: přestavba jídel po dávce v celé době působení inzulinu (Q-A1 B), přepočet ISF a přestavba po zápisu, opravě nebo smazání léčby hypa (Q-A2 A), reset vyhodnocení spolu s novými vstupy (Q-A3 A), přestavba sousedů a přepočet ISF po založení jídla (Q-A4 A), pokrytí ISF jako sjednocení ±2,5 min kolem bodů (Q-A5 A, Q-A5b B), odložený přepočet při obsazeném zámku (Q-A6 A) a přestavba po přiřazení dávky v potvrzení návrhu (Q-A8 A). Podle docstringu se vzorec návrhu, prahy ani matematika ISF nemění; testy hlídají, kdy a co se přepočítá, a metodu pokrytí. Čísla jsou testovací, ne doporučení dávky. Produkční cíle: [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c), [`vyhodnot_protokol`](../backend/protokoly-jidel.md#symbol-62272870c6267a09), [`je_uspesne_podani`](../backend/protokoly-jidel.md#symbol-6c40f20a797534ea), [`prestav_jidla`](../backend/prestavba-jidel.md#symbol-e3bed0a23f6ba24e), [`vyhodnot_cekajici`](../backend/prestavba-jidel.md#symbol-d9eab2bb11315058), [`jidla_zasazena_davkou`](../backend/prestavba-jidel.md#symbol-bc8087bc627101bc), [`_recalc_isf`](../backend/invalidace.md#symbol-a2e36c34b1838346), [`_recalc_meals`](../backend/invalidace.md#symbol-6080d50a69956168), [`invalidate_after_meal_change`](../backend/invalidace.md#symbol-82d330eb1230cb9e), [`invalidate_after_rescue_change`](../backend/invalidace.md#symbol-88a00df5085b22a2), [`calculate_isf_from_corrections`](../backend/isf.md#symbol-ad00b81f7600ce65), [`odhad_isf`](../backend/isf.md#symbol-8451f94727b6eb87), [`_pokryti`](../backend/isf.md#symbol-0bebc204a69e89b8), [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) a skript [`prestavba`](../backend/skript-prestavby.md#symbol-3bd03759e0fadd21); část případů jde přes HTTP klienta na endpointy dávek, jídel, synchronizace a záchrany. Automatická fixture [`_bez_prepoctu_na_pozadi`](#symbol-8fe77b7ae7d00907) tlumí přepočty na pozadí, [`_Tovarna`](#symbol-ac53f58078e4993a) nahrazuje `AsyncSessionLocal`. Konstanty `URL_DAVKY`, `URL_JIDLA` a `URL_ZACHRANA` nemají vlastní identitu. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab), [`fresh_engine_pool`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-c57f71c0f4905cd1), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Modul `setup_schema` nepřepisuje; automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu (přijatá reference W2-01) se při běhu s conftestem uplatní i tady. Asynchronní případy mají dekorátor `pytest.mark.asyncio`; dva případy pokrytí jsou synchronní.

### Dohledatelné test cases

<a id="symbol-558306554945c4f1"></a>
#### 1. SO-CL-01: chyba vyhodnocení nechá jídlo čekat

**ID:** `SYMBOL-558306554945c4f1` · **Funkce:** `217–257` · **Dekorátor:** ř. 216 · **Původní název:** `test_so_cl_01_chyba_vyhodnoceni_necha_jidlo_cekat`

**Příprava:** Oběd včera ve 12:00 (fixture `test_meal`) s plnou CGM v cíli a dávkou 4 U; protokol přes [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) vyhodnocený jako úspěch a commit. Dávka změněna na 8 U; [`vyhodnot_protokol`](../backend/protokoly-jidel.md#symbol-62272870c6267a09) nahrazena vnořenou [`test_so_cl_01_chyba_vyhodnoceni_necha_jidlo_cekat._boom`](#symbol-6def270c8773844d); [`prestav_jidla`](../backend/prestavba-jidel.md#symbol-e3bed0a23f6ba24e).

**Požadovaný assert contract:** Před změnou je vyhodnocení `USPECH` a podání úspěšné. Přestavba hlásí 1 chybu; protokol má vlastní bolus `[8.0]`, `outcome_evaluated` nepravda a `success` `None` a podání není úspěšné. Po vrácení původní funkce [`vyhodnot_cekajici`](../backend/prestavba-jidel.md#symbol-d9eab2bb11315058) vrátí aspoň 1 a protokol je vyhodnocený a úspěšný.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Prahy úspěchu test nečte. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-e45901f1e71c2926"></a>
#### 2. SO-CL-01: bez chyby přestavba vyhodnotí jako dřív

**ID:** `SYMBOL-e45901f1e71c2926` · **Funkce:** `261–271` · **Dekorátor:** ř. 260 · **Původní název:** `test_so_cl_01_bez_chyby_prestavba_vyhodnoti_jako_driv`

**Příprava:** Oběd včera ve 12:00 s CGM v cíli a dávkou 6 U; [`prestav_jidla`](../backend/prestavba-jidel.md#symbol-e3bed0a23f6ba24e).

**Požadovaný assert contract:** Přestavěno 1, vyhodnoceno 1, chyb 0; protokol má vlastní bolus `[6.0]` a je vyhodnocený a úspěšný.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-15692c42c0a4ef0f"></a>
#### 3. K1: přepočet ISF při obsazeném zámku proběhne po uvolnění

**ID:** `SYMBOL-15692c42c0a4ef0f` · **Funkce:** `279–303` · **Dekorátor:** ř. 278 · **Původní název:** `test_k1_isf_pri_obsazenem_zamku_probehne_po_uvolneni`

**Příprava:** Výpočet ISF nahrazen vnořenou [`test_k1_isf_pri_obsazenem_zamku_probehne_po_uvolneni._calc`](#symbol-b1892707b6b7ff73) (zapisuje volání); `database.AsyncSessionLocal` je [`_Tovarna`](#symbol-ac53f58078e4993a) bez session; krok zámku 0,05 s. Případ drží [`user_recalc_lock`](../backend/zivotni-cyklus.md#symbol-b3848fb7d6d49eb6) třídy ISF pro uživatele 912345 a spustí [`_recalc_isf`](../backend/invalidace.md#symbol-a2e36c34b1838346) jako úlohu.

**Požadovaný assert contract:** Zámek je získán; po 0,3 s s drženým zámkem je seznam volání prázdný; po uvolnění úloha do 10 s doběhne a výpočet proběhl právě jednou.

**Meze:** Pracuje se skutečným zámkem v databázi (fixture `fresh_engine_pool`). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-d9a1bdaec6ab1303"></a>
#### 4. K1: přepočet jídel při obsazeném zámku proběhne po uvolnění

**ID:** `SYMBOL-d9a1bdaec6ab1303` · **Funkce:** `307–330` · **Dekorátor:** ř. 306 · **Původní název:** `test_k1_jidla_pri_obsazenem_zamku_probehnou_po_uvolneni`

**Příprava:** Stejně jako případ 3 pro zámek jídel: [`run_full_historical`](../backend/meal-auc.md#symbol-3def3f97df489a66) nahrazena vnořenou [`test_k1_jidla_pri_obsazenem_zamku_probehnou_po_uvolneni._full`](#symbol-668aa0ce08a6c476), uživatel 912346, [`_recalc_meals`](../backend/invalidace.md#symbol-6080d50a69956168).

**Požadovaný assert contract:** Během drženého zámku žádné volání; po uvolnění právě jedno volání s ID uživatele.

**Meze:** Pracuje se skutečným zámkem v databázi. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-d398cfac3bb949d9"></a>
#### 5. K1: požadavky během běhu se sloučí do jednoho

**ID:** `SYMBOL-d398cfac3bb949d9` · **Funkce:** `334–364` · **Dekorátor:** ř. 333 · **Původní název:** `test_k1_pozadavky_behem_behu_se_slouci_do_jednoho`

**Příprava:** Výpočet ISF nahrazen vnořenou [`test_k1_pozadavky_behem_behu_se_slouci_do_jednoho._calc`](#symbol-48e211dc412fedd4), která první volání pozdrží do signálu; první [`_recalc_isf`](../backend/invalidace.md#symbol-a2e36c34b1838346) bez okna jako úloha, pak dva požadavky s okny před 5 dny (2 h) a před 3 dny (1 h), každý do 2 s.

**Požadovaný assert contract:** Proběhnou právě dvě volání: první bez okna, druhé se sloučeným oknem od nejdřívějšího začátku do nejpozdějšího konce.

**Meze:** Fixture `fresh_engine_pool` a `db` z conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-1469485e59027821"></a>
#### 6. CL-NEW-01: meze okna dávky

**ID:** `SYMBOL-1469485e59027821` · **Funkce:** `372–385` · **Dekorátor:** ř. 371 · **Původní název:** `test_cl_new_01_meze_okna_davky`

**Příprava:** Čtyři jídla bez receptu: 240 min před dávkou a 120, 300 a 301 min po ní; [`jidla_zasazena_davkou`](../backend/prestavba-jidel.md#symbol-bc8087bc627101bc) pro čas dávky.

**Požadovaný assert contract:** Vybraná jsou jídla −240, +120 a +300 min, jídlo +301 min ne.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Maximum DIA 300 min uvádí docstring; konstantu test nečte. Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-d12cc52fdbcae54d"></a>
#### 7. CL-NEW-01: oběd 8 U a svačina ve 14:00 mění skupinu IOB

**ID:** `SYMBOL-d12cc52fdbcae54d` · **Funkce:** `389–417` · **Dekorátor:** ř. 388 · **Původní název:** `test_cl_new_01_obed_8u_svacina_14_00_skupina_iob`

**Příprava:** Oběd včera ve 12:00 a svačina ve 14:00; protokol svačiny přes [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) má skupinu IOB `low`. Pak `POST` dávky 8 U ve 12:00 na endpoint dávek a nakonec `DELETE` této dávky.

**Požadovaný assert contract:** `POST` vrátí 201 a protokol svačiny má skupinu `high`; `DELETE` vrátí 204 a skupina je zpět `low`.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Hodnotu IOB kolem 3 U uvádí jen docstring a zpráva aserce. Výpočet ISF, IOB ani dávky se zde nehodnotí. Vazba: bez CALC karty (IOB skupina protokolu jídla nemá v přijatých kartách vlastní CALC ID; výpočet IOB se zde nehodnotí).

<a id="symbol-08928808e6bce18e"></a>
#### 8. SO-CL-02: dezert ve 12:10 vyřadí oběd ze samostatných

**ID:** `SYMBOL-08928808e6bce18e` · **Funkce:** `436–452` · **Dekorátor:** ř. 435 · **Původní název:** `test_so_cl_02_dezert_12_10_vyradi_obed_ze_samostatnych`

**Příprava:** Úspěšný oběd z [`_uspesny_obed`](#symbol-44505e4714c47bc3); `POST` nového jídla ve 12:10 na endpoint jídel.

**Požadovaný assert contract:** Odpověď 201; protokol oběda má sdílený bolus a podání už není úspěšné.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Okno ±15 min uvádí jen zpráva aserce. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-ecf20eaf9f021182"></a>
#### 9. SO-CL-02: synchronizace dezertu vyřadí oběd

**ID:** `SYMBOL-ecf20eaf9f021182` · **Funkce:** `456–472` · **Dekorátor:** ř. 455 · **Původní název:** `test_so_cl_02_sync_push_dezertu_vyradi_obed`

**Příprava:** Úspěšný oběd z [`_uspesny_obed`](#symbol-44505e4714c47bc3); jídlo ve 12:10 přes `POST /api/v1/sync/push/`.

**Požadovaný assert contract:** Odpověď 200 nebo 201; protokol oběda má sdílený bolus a podání není úspěšné.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-0e27ef671cc6acff"></a>
#### 10. SO-CL-02: zopakování jídla přestaví souseda

**ID:** `SYMBOL-0e27ef671cc6acff` · **Funkce:** `476–486` · **Dekorátor:** ř. 475 · **Původní název:** `test_so_cl_02_duplicate_prestavi_souseda`

**Příprava:** Jídlo před 5 min s protokolem bez sdíleného bolusu; `POST` na `…/duplicate` tohoto jídla.

**Požadovaný assert contract:** Odpověď 201 a protokol původního jídla má sdílený bolus.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Čas duplikátu („teď“) uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-137151b817570702"></a>
#### 11. K4: založení, zopakování a synchronizace jídla spustí přepočet ISF

**ID:** `SYMBOL-137151b817570702` · **Funkce:** `490–529` · **Dekorátor:** ř. 489 · **Původní název:** `test_k4_create_duplicate_a_push_spusti_prepocet_isf`

**Příprava:** `invalidate_after_meal_change` v obou modulech nahrazena vnořenou [`test_k4_create_duplicate_a_push_spusti_prepocet_isf._zapis`](#symbol-1005c0799d408893); `POST` jídla včera ve 12:00, jeho zopakování a jídlo o 6 h později přes synchronizaci; 20× předání řízení smyčce.

**Požadovaný assert contract:** Odpovědi 201, 201 a 200 nebo 201; zapsána jsou právě tři volání, všechna pro uživatele testu; čas jídla je mezi `casy_jidel` prvního volání a čas synchronizovaného jídla mezi `casy_jidel` třetího.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Časy druhého volání (zopakování) se nekontrolují. Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-0a361b23626a7cc5"></a>
#### 12. K4: nové jídlo hodinu po korekci ji vyřadí z ISF

**ID:** `SYMBOL-0a361b23626a7cc5` · **Funkce:** `533–554` · **Dekorátor:** ř. 532 · **Původní název:** `test_k4_nove_jidlo_hodinu_po_korekci_vyradi_ji_z_isf`

**Příprava:** Čistá korekce z [`_cista_korekce`](#symbol-7f9b154e178307a2); jídlo 60 min po ní a commit; `monkeypatch.undo()` vrátí skutečnou invalidaci; `AsyncSessionLocal` je [`_Tovarna`](#symbol-ac53f58078e4993a) se session testu; [`_recalc_meals`](../backend/invalidace.md#symbol-6080d50a69956168) nahrazena vnořenou [`test_k4_nove_jidlo_hodinu_po_korekci_vyradi_ji_z_isf._nic`](#symbol-691b7aa4767a60af); [`invalidate_after_meal_change`](../backend/invalidace.md#symbol-82d330eb1230cb9e) s časem jídla.

**Požadovaný assert contract:** V tabulce korekcí ISF uživatele nezůstane žádný řádek.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Výpočet ISF, IOB ani dávky se zde nehodnotí. Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-5842df417173a316"></a>
#### 13. CL-NEW-02: pozdě zapsaná léčba vyřadí korekci z ISF

**ID:** `SYMBOL-5842df417173a316` · **Funkce:** `578–596` · **Dekorátor:** ř. 577 · **Původní název:** `test_cl_new_02_pozde_zapsana_lecba_vyradi_korekci_z_isf`

**Příprava:** Čistá korekce z [`_cista_korekce`](#symbol-7f9b154e178307a2) a commit; `POST` léčby hypa 15 g o 45 min později na `…/rescue/log`; plánování zachytí [`_zachyt_zachrany`](#symbol-a0afa4a629774e56); skutečný hook přes [`_spust_hook`](#symbol-ea9c607a77c8abd0).

**Požadovaný assert contract:** Odpověď 200; zachycené plánování je jedno volání s uživatelem a časem léčby; po hooku nezůstane žádná korekce a [`odhad_isf`](../backend/isf.md#symbol-8451f94727b6eb87) hlásí 0 korekcí za den.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Výpočet ISF, IOB ani dávky se zde nehodnotí. Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-d6ab3d073679f538"></a>
#### 14. CL-NEW-02: oprava času a smazání léčby vrátí korekci

**ID:** `SYMBOL-d6ab3d073679f538` · **Funkce:** `600–635` · **Dekorátor:** ř. 599 · **Původní název:** `test_cl_new_02_oprava_casu_a_smazani_lecby_vrati_korekci`

**Příprava:** Čistá korekce a `POST` léčby o 45 min později s hookem (korekce vyřazena). Pak `PATCH` času léčby o 5 h po korekci, druhý `PATCH` zpět na původní čas a nakonec `DELETE`; po každé změně hook přes [`_spust_hook`](#symbol-ea9c607a77c8abd0).

**Požadovaný assert contract:** Po prvním hooku 0 korekcí. První `PATCH` vrátí 200, plánování dostane starý i nový čas a korekce je zpět (1). Druhý `PATCH` vrátí 200 a korekce je znovu 0. `DELETE` vrátí 204, plánování dostane jen původní čas a korekce je zpět (1).

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Docstring uvádí sled „nový POST a DELETE ⇒ zpět“; kód ale po prvním `PATCH` žádný nový `POST` neposílá, čas léčby vrací druhým `PATCH` (ř. 625) a teprve pak volá `DELETE`; platí kód (FIND-D3-1751). Výpočet ISF, IOB ani dávky se zde nehodnotí. Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-75beb2b5963cbbff"></a>
#### 15. CL-NEW-02: léčba po jídle přepíše úspěch jídla

**ID:** `SYMBOL-75beb2b5963cbbff` · **Funkce:** `639–658` · **Dekorátor:** ř. 638 · **Původní název:** `test_cl_new_02_lecba_po_jidle_prepise_uspech_jidla`

**Příprava:** Úspěšný oběd z [`_uspesny_obed`](#symbol-44505e4714c47bc3) a commit; léčba hypa 15 g ve 13:30 přes `…/rescue/log`; hook přes [`_spust_hook`](#symbol-ea9c607a77c8abd0) s posledním zachyceným časem.

**Požadovaný assert contract:** Odpověď 200; plánování bylo zachyceno; protokol oběda má `rescue_needed` pravda, `success` nepravda a podání není úspěšné.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-8f3502d6ef690d79"></a>
#### 16. CL-NEW-02: idempotentní opakování hook nespustí

**ID:** `SYMBOL-8f3502d6ef690d79` · **Funkce:** `662–673` · **Dekorátor:** ř. 661 · **Původní název:** `test_cl_new_02_idempotentni_opakovani_hook_nespousti`

**Příprava:** Dva stejné `POST` léčby (15 g před hodinou) se stejným klíčem idempotence; plánování zachytí [`_zachyt_zachrany`](#symbol-a0afa4a629774e56).

**Požadovaný assert contract:** Obě odpovědi 200 a plánování je zachyceno jen jednou.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-2434592e635865c4"></a>
#### 17. CL-NEW-02: chyba plánování neshodí uložení

**ID:** `SYMBOL-2434592e635865c4` · **Funkce:** `677–693` · **Dekorátor:** ř. 676 · **Původní název:** `test_cl_new_02_chyba_naplanovani_neshodi_ulozeni`

**Příprava:** Plánování po změně záchrany nahrazeno vnořenou [`test_cl_new_02_chyba_naplanovani_neshodi_ulozeni._boom`](#symbol-cc4389eb06de7dc4), která vyhodí chybu; `POST` léčby 15 g, `PATCH` na 20 g a `DELETE`.

**Požadovaný assert contract:** Odpovědi 200, 200 a 204.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Že se chyba zalogovala, test nekontroluje. Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-48b883b0b25883ac"></a>
#### 18. CL-NEW-05: posun o 1 s nezničí pokrytí

**ID:** `SYMBOL-48b883b0b25883ac` · **Funkce:** `704–710` · **Původní název:** `test_cl_new_05_jitter_1s_neznici_pokryti`

**Příprava:** Okno 3 h od 10. 3. 2026 12:00 UTC; 37 bodů po 300 s se střídavým posunem +1 a −1 s z [`_body`](#symbol-75ebc25dcc7b0d07); [`_pokryti`](../backend/isf.md#symbol-0bebc204a69e89b8).

**Požadovaný assert contract:** Pokrytí je aspoň 0,95.

**Meze:** Hodnotu 50 % před opravou uvádí jen docstring. Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-8c34f521c5be9fa8"></a>
#### 19. CL-NEW-05: strážní případy beze změny

**ID:** `SYMBOL-8c34f521c5be9fa8` · **Funkce:** `713–728` · **Původní název:** `test_cl_new_05_strazni_pripady_beze_zmeny`

**Příprava:** Stejné okno 3 h; [`_pokryti`](../backend/isf.md#symbol-0bebc204a69e89b8) pro pravidelné body po 5 min, body po 15 min, řadu bez bodů v otevřeném intervalu 60–132 min (`dira72`), řadu bez bodů v intervalu 60–100 min (`dira40`), prvních 10 bodů a prázdný vstup.

**Požadovaný assert contract:** Pravidelná řada dá 1,0; řada po 15 min, `dira72` a prvních 10 bodů (45 min) jsou pod `CGM_COVERAGE_MIN`; `dira40` je aspoň na `CGM_COVERAGE_MIN`; prázdný vstup dá 0,0.

**Meze:** Díru 72 min z docstringu kód tvoří vynecháním bodů v otevřeném intervalu 60–132 min (`dira72`, šířka 72 min). Na pětiminutové mřížce jsou nejbližší ponechané body v 60. a 135. minutě, takže mezera mezi body je 75 min (u `dira40` přesně 40 min); mezeru přesně 72 min mezi body případ nezkouší. Hodnotu `CGM_COVERAGE_MIN` test nečte. Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-36185d2fc18dfc23"></a>
#### 20. CL-NEW-05: korekce s posunem bodů se započte

**ID:** `SYMBOL-36185d2fc18dfc23` · **Funkce:** `732–742` · **Dekorátor:** ř. 731 · **Původní název:** `test_cl_new_05_korekce_s_jitterem_se_zapocte`

**Příprava:** Profil z [`_profil`](#symbol-0af361094467141d), dávka 3 U před 2 dny přes [`_davka`](#symbol-252d4c2567bb6c54), CGM z [`_cgm_rada`](#symbol-69d57b335bf79ae8) s průběhem z [`_pokles_3h`](#symbol-eaeaea88f0fff8a6) (12 → 8) a posunem 1 s; [`calculate_isf_from_corrections`](../backend/isf.md#symbol-ad00b81f7600ce65).

**Požadovaný assert contract:** [`odhad_isf`](../backend/isf.md#symbol-8451f94727b6eb87) hlásí 1 korekci za den.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Výpočet ISF, IOB ani dávky se zde nehodnotí. Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-def6f1df6b0b109c"></a>
#### 21. K3: potvrzení s přiřazením dávky přestaví historii

**ID:** `SYMBOL-def6f1df6b0b109c` · **Funkce:** `773–818` · **Dekorátor:** ř. 772 · **Původní název:** `test_k3_confirm_s_prirazenim_davky_prestavi_historii`

**Příprava:** Bez databáze: [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) nahrazena vnořenou [`test_k3_confirm_s_prirazenim_davky_prestavi_historii._iob`](#symbol-dbae7da8a112111d) (vrací 1,5), [`set_dose_meal_link`](../backend/parovani-davek.md#symbol-5cc876f93ce76779) vnořenou [`test_k3_confirm_s_prirazenim_davky_prestavi_historii._link`](#symbol-058498afbbc43b59) a [`prestav_po_zmene_davky`](../backend/prestavba-jidel.md#symbol-d878026d8783ac62) vnořenou [`test_k3_confirm_s_prirazenim_davky_prestavi_historii._prestav`](#symbol-ee5cf1e6283fe505); [`_FakeDb`](#symbol-53a382d351a7dcd0) s pěti připravenými výsledky [`_FakeResult`](#symbol-f01a735486f3745c) (návrh 42, jídlo 77, dávka 555 před 2 min); [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) se skutečnou dávkou 6 U a jídlem 77.

**Požadovaný assert contract:** Stav je `confirmed`; dávka 555 byla navázána; přestavba proběhla jednou pro uživatele 1, čas dávky a jídlo 77 a už po commitu.

**Meze:** Pořadí dotazů falešné session odpovídá jen připraveným výsledkům; SQL se neověřuje. IOB je nahrazené konstantou. Vazba: bez CALC karty (případ kontroluje tok volání, plánování, zámky nebo tvar odpovědi, ne výpočet).

<a id="symbol-66a0ca9cfa193519"></a>
#### 22. Q-A1 B: přestavba nanečisto vypíše změny skupin IOB

**ID:** `SYMBOL-66a0ca9cfa193519` · **Funkce:** `826–847` · **Dekorátor:** ř. 825 · **Původní název:** `test_q_a1_b_nanecisto_vypise_zmeny_iob_skupiny`

**Příprava:** Svačina včera ve 14:00 s protokolem ve skupině `low`; dávka 8 U ve 12:00 bez přestavby a commit; skript [`prestavba`](../backend/skript-prestavby.md#symbol-3bd03759e0fadd21) nanečisto bez zálohy pro uživatele testu s výpisem do seznamu.

**Požadovaný assert contract:** Souhrn hlásí 1 změnu skupiny IOB; některý řádek výpisu obsahuje „IOB skupin“; protokol svačiny zůstal `low`.

**Meze:** Případ pracuje s testovací PostgreSQL přes fixture conftestu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Výpočet ISF, IOB ani dávky se zde nehodnotí. Vazba: bez CALC karty (IOB skupina protokolu jídla nemá v přijatých kartách vlastní CALC ID; výpočet IOB se zde nehodnotí).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-n1-historie-isf-2026-09-28"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_n1_historie_isf_2026_09_28.py` · **Umístění:** `1–847` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `asyncio`, `uuid`, `datetime`, `timedelta`, `timezone`, `SimpleNamespace`, `pytest`, `func` a `select` ze SQLAlchemy, služby `insulin_service`, `meal_event_service`, `meal_protocol_service` (jako `mps`), `isf_service`, `meal_protocol_rebuild` (jako `mpr`) a `recalc_invalidation` (jako `ri`) a modely `GlucoseReading`, `InsulinDose`, `ISFKorekce`, `MealEvent`, `MealProtocol` a `UserProfile`.

<a id="symbol-8fe77b7ae7d00907"></a>
#### `_bez_prepoctu_na_pozadi`

**ID:** `SYMBOL-8fe77b7ae7d00907` · **Umístění:** `55–78` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) s `monkeypatch`. Docstring: přepočty IOB, AUC a ISF na pozadí by testovací transakci neviděly, proto se tlumí; testy, které hook ověřují, si ho nahradí samy. Nahradí invalidaci po změně dávky v routeru a službě inzulinu a invalidaci po změně jídla vnořenou [`_bez_prepoctu_na_pozadi._nic`](#symbol-42fc1fbaffe5e2a5), plánování přepočtu IOB a plánování po změně záchrany lambdami (tabulka níže), vše s `raising=False`, a vyprázdní fronty a pracovníky K1 v `recalc_invalidation`, pokud existují. Jménem ji žádný případ nežádá; uplatní se automaticky.

<a id="symbol-42fc1fbaffe5e2a5"></a>
#### `_bez_prepoctu_na_pozadi._nic` (vnořená funkce)

**ID:** `SYMBOL-42fc1fbaffe5e2a5` · **Umístění:** `61–62` · **Role:** pomocná definice · **Vlastník:** [`_bez_prepoctu_na_pozadi`](#symbol-8fe77b7ae7d00907)

Asynchronní vnořená funkce fixture; pro libovolné argumenty vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_bez_prepoctu_na_pozadi`) na ř. 64, 65, 67, 71.

<a id="symbol-ac53f58078e4993a"></a>
#### `_Tovarna`

**ID:** `SYMBOL-ac53f58078e4993a` · **Umístění:** `81–94` · **Role:** pomocná definice

Docstring: náhrada `AsyncSessionLocal`, která vrací testovací session a nezavírá ji. Podle výskytu jména ve zdroji ho používají 4 z 22 případů modulu (č. 3, 4, 5, 12); dále helper [`_spust_hook`](#symbol-ea9c607a77c8abd0).

<a id="symbol-99a828fb5578edad"></a>
#### `_Tovarna.__init__` (metoda)

**ID:** `SYMBOL-99a828fb5578edad` · **Umístění:** `84–85` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-ac53f58078e4993a)

Uloží session (může být `None`).

<a id="symbol-9f8e8f69454364c1"></a>
#### `_Tovarna.__call__` (metoda)

**ID:** `SYMBOL-9f8e8f69454364c1` · **Umístění:** `87–88` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-ac53f58078e4993a)

Vrátí sebe, takže volání továrny dá kontextový správce.

<a id="symbol-270c8c9793f9f172"></a>
#### `_Tovarna.__aenter__` (metoda)

**ID:** `SYMBOL-270c8c9793f9f172` · **Umístění:** `90–91` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-ac53f58078e4993a)

Asynchronní; vrátí uloženou session.

<a id="symbol-e52e23a4a7b11add"></a>
#### `_Tovarna.__aexit__` (metoda)

**ID:** `SYMBOL-e52e23a4a7b11add` · **Umístění:** `93–94` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-ac53f58078e4993a)

Asynchronní; vrátí `False`.

<a id="symbol-46dbae6d0d8dbbc8"></a>
#### `_obed`

**ID:** `SYMBOL-46dbae6d0d8dbbc8` · **Umístění:** `97–99` · **Role:** pomocná definice

Vstup: počet dní zpět (výchozí 1). Vrátí čas ve 12:00:00 UTC daného dne. Podle výskytu jména ve zdroji ho používá 9 z 22 případů modulu (č. 1, 2, 6, 7, 8, 9, 11, 15, 22).

<a id="symbol-ce7f49675644567f"></a>
#### `_polozka`

**ID:** `SYMBOL-ce7f49675644567f` · **Umístění:** `102–107` · **Role:** pomocná definice

Vstupy: množství, čas, volitelný klíč a další pole. Vrátí slovník položky dávky rychlého inzulinu NovoRapid ze zdroje `novopen6` s klíčem idempotence. Podle výskytu jména ve zdroji ho používá 1 z 22 případů modulu (č. 7).

<a id="symbol-77b7dab7f9d7cf75"></a>
#### `_jidlo`

**ID:** `SYMBOL-77b7dab7f9d7cf75` · **Umístění:** `110–119` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel, recept nebo `None`, čas a porce. Přidá `MealEvent` (zdroj `mobile`), provede `flush` a vrátí ho. Podle výskytu jména ve zdroji ho používá 7 z 22 případů modulu (č. 1, 2, 6, 7, 10, 12, 22); dále helper [`_uspesny_obed`](#symbol-44505e4714c47bc3).

<a id="symbol-252d4c2567bb6c54"></a>
#### `_davka`

**ID:** `SYMBOL-252d4c2567bb6c54` · **Umístění:** `122–130` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel, čas, jednotky a další pole. Přidá `InsulinDose` rychlého inzulinu ze zdroje `novopen6`, provede `flush` a vrátí ji. Podle výskytu jména ve zdroji ho používají 4 z 22 případů modulu (č. 1, 2, 20, 22); dále helpery [`_cista_korekce`](#symbol-7f9b154e178307a2), [`_uspesny_obed`](#symbol-44505e4714c47bc3).

<a id="symbol-d99a5c49572240c4"></a>
#### `_protokol`

**ID:** `SYMBOL-d99a5c49572240c4` · **Umístění:** `133–138` · **Role:** pomocná definice

Asynchronní; vstupy session a ID jídla. Vrátí nejnovější `MealProtocol` jídla s `populate_existing`. Podle výskytu jména ve zdroji ho používá 8 z 22 případů modulu (č. 1, 2, 7, 8, 9, 10, 15, 22); dále helper [`_uspesny_obed`](#symbol-44505e4714c47bc3).

<a id="symbol-99c5a017c2cddd99"></a>
#### `_vlastni`

**ID:** `SYMBOL-99c5a017c2cddd99` · **Umístění:** `141–143` · **Role:** pomocná definice

Vstup: protokol. Vrátí množství akcí typu `bolus` navázaných na toto jídlo. Podle výskytu jména ve zdroji ho používají 2 z 22 případů modulu (č. 1, 2).

<a id="symbol-0a51cce3ce6fcc18"></a>
#### `_cgm_v_cili`

**ID:** `SYMBOL-0a51cce3ce6fcc18` · **Umístění:** `146–153` · **Role:** pomocná definice

Asynchronní; docstring: plná pětiminutová křivka 0–240 min v cíli. Přidá 49 čtení `GlucoseReading` s hodnotou 6,5 (výchozí) ze zdroje `dexcom_share` a provede `flush`. Podle výskytu jména ve zdroji ho používají 2 z 22 případů modulu (č. 1, 2); dále helper [`_uspesny_obed`](#symbol-44505e4714c47bc3).

<a id="symbol-eaeaea88f0fff8a6"></a>
#### `_pokles_3h`

**ID:** `SYMBOL-eaeaea88f0fff8a6` · **Umístění:** `156–166` · **Role:** pomocná definice

Vstupy: začátek a konec (výchozí 12,0 a 8,0). Vrátí funkci minuty [`_pokles_3h.f`](#symbol-6d1f1b2cdf1966d0): podle docstringu 30 min rovně, pak lineárně na konec za 3 h, pak rovně. Podle výskytu jména ve zdroji ho používá 1 z 22 případů modulu (č. 20); dále helper [`_cista_korekce`](#symbol-7f9b154e178307a2).

<a id="symbol-6d1f1b2cdf1966d0"></a>
#### `_pokles_3h.f` (vnořená funkce)

**ID:** `SYMBOL-6d1f1b2cdf1966d0` · **Umístění:** `159–165` · **Role:** pomocná definice · **Vlastník:** [`_pokles_3h`](#symbol-eaeaea88f0fff8a6)

Vnořená funkce: pro minutu od začátku řady vrátí začátek do 30. minuty, konec od 210. minuty a mezi tím lineární přechod. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_pokles_3h`) na ř. 166.

<a id="symbol-69d57b335bf79ae8"></a>
#### `_cgm_rada`

**ID:** `SYMBOL-69d57b335bf79ae8` · **Umístění:** `169–183` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel, od, do, funkce průběhu a jménem krok (300 s), posun a zdroj (`dexcom_g7`). Přidá čtení po kroku se střídavým posunem (sudý bod +, lichý −) a hodnotou zaokrouhlenou na 3 místa; provede `flush`. Podle výskytu jména ve zdroji ho používá 1 z 22 případů modulu (č. 20); dále helper [`_cista_korekce`](#symbol-7f9b154e178307a2).

<a id="symbol-0af361094467141d"></a>
#### `_profil`

**ID:** `SYMBOL-0af361094467141d` · **Umístění:** `186–191` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel a zóna (výchozí Europe/Prague). Pokud uživatel nemá `UserProfile`, přidá ho a provede `flush`. Podle výskytu jména ve zdroji ho používá 1 z 22 případů modulu (č. 20); dále helper [`_cista_korekce`](#symbol-7f9b154e178307a2).

<a id="symbol-f7521f993208b3aa"></a>
#### `_korekci_v_tabulce`

**ID:** `SYMBOL-f7521f993208b3aa` · **Umístění:** `194–196` · **Role:** pomocná definice

Asynchronní; vrátí počet řádků `ISFKorekce` uživatele. Podle výskytu jména ve zdroji ho používají 3 z 22 případů modulu (č. 12, 13, 14); dále helper [`_cista_korekce`](#symbol-7f9b154e178307a2).

<a id="symbol-7f9b154e178307a2"></a>
#### `_cista_korekce`

**ID:** `SYMBOL-7f9b154e178307a2` · **Umístění:** `199–209` · **Role:** pomocná definice

Asynchronní; docstring: čistá korekce 3 U před 2 dny bez jídla s plným Dexcomem a poklesem 12 → 8. Založí profil, dávku a řadu CGM od 30 min před do 4 h po dávce, zavolá [`calculate_isf_from_corrections`](../backend/isf.md#symbol-ad00b81f7600ce65), aserce, že je v tabulce právě 1 korekce, a vrátí čas dávky. Podle výskytu jména ve zdroji ho používají 3 z 22 případů modulu (č. 12, 13, 14).

<a id="symbol-44505e4714c47bc3"></a>
#### `_uspesny_obed`

**ID:** `SYMBOL-44505e4714c47bc3` · **Umístění:** `424–432` · **Role:** pomocná definice

Asynchronní; docstring: oběd s vlastní dávkou 6 U vyhodnocený jako úspěšný a samostatný. Založí jídlo, CGM v cíli a dávku o 5 min později, zavolá [`prestav_jidla`](../backend/prestavba-jidel.md#symbol-e3bed0a23f6ba24e), ověří úspěšné podání bez sdíleného bolusu a vrátí ID jídla. Podle výskytu jména ve zdroji ho používají 3 z 22 případů modulu (č. 8, 9, 15).

<a id="symbol-a0afa4a629774e56"></a>
#### `_zachyt_zachrany`

**ID:** `SYMBOL-a0afa4a629774e56` · **Umístění:** `562–566` · **Role:** pomocná definice

Fixture bez `autouse`; nahradí `naplanuj_po_zmene_zachrany` lambdou, která zapisuje dvojice uživatel a seznam časů (tabulka níže), a vrátí tento seznam. Jménem nebo přes `usefixtures` ji žádají 4 z 22 případů modulu (č. 13, 14, 15, 16).

<a id="symbol-ea9c607a77c8abd0"></a>
#### `_spust_hook`

**ID:** `SYMBOL-ea9c607a77c8abd0` · **Umístění:** `569–574` · **Role:** pomocná definice

Asynchronní; docstring: provede skutečný hook nad testovací session. Nastaví `database.AsyncSessionLocal` na [`_Tovarna`](#symbol-ac53f58078e4993a) se session a zavolá [`invalidate_after_rescue_change`](../backend/invalidace.md#symbol-88a00df5085b22a2). Podle výskytu jména ve zdroji ho používají 3 z 22 případů modulu (č. 13, 14, 15).

<a id="symbol-75ebc25dcc7b0d07"></a>
#### `_body`

**ID:** `SYMBOL-75ebc25dcc7b0d07` · **Umístění:** `700–701` · **Role:** pomocná definice

Vstupy: počátek a seznam sekund. Vrátí dvojice čas a hodnota 8,0. Podle výskytu jména ve zdroji ho používají 2 z 22 případů modulu (č. 18, 19).

<a id="symbol-f01a735486f3745c"></a>
#### `_FakeResult`

**ID:** `SYMBOL-f01a735486f3745c` · **Umístění:** `749–757` · **Role:** pomocná definice

Falešný výsledek dotazu s předem danými hodnotami. Podle výskytu jména ve zdroji ho používá 1 z 22 případů modulu (č. 21).

<a id="symbol-c6424b44ecba3ba0"></a>
#### `_FakeResult.__init__` (metoda)

**ID:** `SYMBOL-c6424b44ecba3ba0` · **Umístění:** `750–751` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-f01a735486f3745c)

Uloží hodnoty pro `scalar` a `scalar_one_or_none`.

<a id="symbol-f927d1faccc55ea7"></a>
#### `_FakeResult.scalar` (metoda)

**ID:** `SYMBOL-f927d1faccc55ea7` · **Umístění:** `753–754` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-f01a735486f3745c)

Vrátí uloženou hodnotu `scalar`.

<a id="symbol-5e38f2f2c3b7c960"></a>
#### `_FakeResult.scalar_one_or_none` (metoda)

**ID:** `SYMBOL-5e38f2f2c3b7c960` · **Umístění:** `756–757` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-f01a735486f3745c)

Vrátí uloženou hodnotu `scalar_one_or_none`.

<a id="symbol-53a382d351a7dcd0"></a>
#### `_FakeDb`

**ID:** `SYMBOL-53a382d351a7dcd0` · **Umístění:** `760–769` · **Role:** pomocná definice

Falešná session, která vrací připravené výsledky v pořadí. Podle výskytu jména ve zdroji ho používá 1 z 22 případů modulu (č. 21).

<a id="symbol-59719a65338e60a2"></a>
#### `_FakeDb.__init__` (metoda)

**ID:** `SYMBOL-59719a65338e60a2` · **Umístění:** `761–763` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-53a382d351a7dcd0)

Uloží seznam výsledků a příznak commitu nepravda.

<a id="symbol-c54fef9413af3e97"></a>
#### `_FakeDb.execute` (metoda)

**ID:** `SYMBOL-c54fef9413af3e97` · **Umístění:** `765–766` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-53a382d351a7dcd0)

Asynchronní; vrátí a odebere první připravený výsledek.

<a id="symbol-e004770927606e21"></a>
#### `_FakeDb.commit` (metoda)

**ID:** `SYMBOL-e004770927606e21` · **Umístění:** `768–769` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-53a382d351a7dcd0)

Asynchronní; nastaví příznak commitu.

<a id="symbol-6def270c8773844d"></a>
#### `test_so_cl_01_chyba_vyhodnoceni_necha_jidlo_cekat._boom` (vnořená funkce)

**ID:** `SYMBOL-6def270c8773844d` · **Umístění:** `239–240` · **Role:** pomocná definice · **Vlastník:** [případ 7.1 `test_so_cl_01_chyba_vyhodnoceni_necha_jidlo_cekat`](#symbol-558306554945c4f1)

Asynchronní vnořená funkce případu: náhrada vyhodnocení protokolu, vyhodí `RuntimeError` (přechodná chyba DB). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 242.

<a id="symbol-b1892707b6b7ff73"></a>
#### `test_k1_isf_pri_obsazenem_zamku_probehne_po_uvolneni._calc` (vnořená funkce)

**ID:** `SYMBOL-b1892707b6b7ff73` · **Umístění:** `288–290` · **Role:** pomocná definice · **Vlastník:** [případ 7.3 `test_k1_isf_pri_obsazenem_zamku_probehne_po_uvolneni`](#symbol-15692c42c0a4ef0f)

Asynchronní vnořená funkce případu: náhrada výpočtu ISF, zapíše uživatele a okno a vrátí 0. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 292.

<a id="symbol-668aa0ce08a6c476"></a>
#### `test_k1_jidla_pri_obsazenem_zamku_probehnou_po_uvolneni._full` (vnořená funkce)

**ID:** `SYMBOL-668aa0ce08a6c476` · **Umístění:** `315–317` · **Role:** pomocná definice · **Vlastník:** [případ 7.4 `test_k1_jidla_pri_obsazenem_zamku_probehnou_po_uvolneni`](#symbol-d9a1bdaec6ab1303)

Asynchronní vnořená funkce případu: náhrada plného přepočtu AUC, zapíše uživatele a vrátí dvojici nul. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 319.

<a id="symbol-48e211dc412fedd4"></a>
#### `test_k1_pozadavky_behem_behu_se_slouci_do_jednoho._calc` (vnořená funkce)

**ID:** `SYMBOL-48e211dc412fedd4` · **Umístění:** `342–346` · **Role:** pomocná definice · **Vlastník:** [případ 7.5 `test_k1_pozadavky_behem_behu_se_slouci_do_jednoho`](#symbol-d398cfac3bb949d9)

Asynchronní vnořená funkce případu: zapíše okno; při prvním volání čeká na signál případu; vrátí 0. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 348.

<a id="symbol-1005c0799d408893"></a>
#### `test_k4_create_duplicate_a_push_spusti_prepocet_isf._zapis` (vnořená funkce)

**ID:** `SYMBOL-1005c0799d408893` · **Umístění:** `498–499` · **Role:** pomocná definice · **Vlastník:** [případ 7.11 `test_k4_create_duplicate_a_push_spusti_prepocet_isf`](#symbol-137151b817570702)

Asynchronní vnořená funkce případu: náhrada invalidace po změně jídla, zapíše uživatele, poziční a pojmenované argumenty. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 11) na ř. 501, 502.

<a id="symbol-691b7aa4767a60af"></a>
#### `test_k4_nove_jidlo_hodinu_po_korekci_vyradi_ji_z_isf._nic` (vnořená funkce)

**ID:** `SYMBOL-691b7aa4767a60af` · **Umístění:** `549–550` · **Role:** pomocná definice · **Vlastník:** [případ 7.12 `test_k4_nove_jidlo_hodinu_po_korekci_vyradi_ji_z_isf`](#symbol-0a361b23626a7cc5)

Asynchronní vnořená funkce případu: náhrada přepočtu jídel, vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 12) na ř. 552.

<a id="symbol-cc4389eb06de7dc4"></a>
#### `test_cl_new_02_chyba_naplanovani_neshodi_ulozeni._boom` (vnořená funkce)

**ID:** `SYMBOL-cc4389eb06de7dc4` · **Umístění:** `681–682` · **Role:** pomocná definice · **Vlastník:** [případ 7.17 `test_cl_new_02_chyba_naplanovani_neshodi_ulozeni`](#symbol-2434592e635865c4)

Vnořená funkce případu: náhrada plánování po změně záchrany, vyhodí `RuntimeError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 17) na ř. 684.

<a id="symbol-dbae7da8a112111d"></a>
#### `test_k3_confirm_s_prirazenim_davky_prestavi_historii._iob` (vnořená funkce)

**ID:** `SYMBOL-dbae7da8a112111d` · **Umístění:** `780–781` · **Role:** pomocná definice · **Vlastník:** [případ 7.21 `test_k3_confirm_s_prirazenim_davky_prestavi_historii`](#symbol-def6f1df6b0b109c)

Asynchronní vnořená funkce případu: náhrada serverového IOB, vrátí 1,5. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 21) na ř. 783.

<a id="symbol-058498afbbc43b59"></a>
#### `test_k3_confirm_s_prirazenim_davky_prestavi_historii._link` (vnořená funkce)

**ID:** `SYMBOL-058498afbbc43b59` · **Umístění:** `786–787` · **Role:** pomocná definice · **Vlastník:** [případ 7.21 `test_k3_confirm_s_prirazenim_davky_prestavi_historii`](#symbol-def6f1df6b0b109c)

Asynchronní vnořená funkce případu: náhrada navázání dávky na jídlo, zapíše ID dávky. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 21) na ř. 789.

<a id="symbol-ee5cf1e6283fe505"></a>
#### `test_k3_confirm_s_prirazenim_davky_prestavi_historii._prestav` (vnořená funkce)

**ID:** `SYMBOL-ee5cf1e6283fe505` · **Umístění:** `792–793` · **Role:** pomocná definice · **Vlastník:** [případ 7.21 `test_k3_confirm_s_prirazenim_davky_prestavi_historii`](#symbol-def6f1df6b0b109c)

Asynchronní vnořená funkce případu: náhrada přestavby po změně dávky, zapíše uživatele, časy, ID jídel a stav commitu session. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 21) na ř. 795.

## Modul 8: `test_nightly_model_c_relative_review.py`

**Zdroj:** `backend/tests/test_nightly_model_c_relative_review.py`

Modul bez docstringu testuje běžící percentil skriptu nočního relativního přehledu Model C ([`_running_percentiles`](../backend/model-c-relativni.md#symbol-ffb43f65bb63a65d) ze `scripts/nightly_model_c_relative_review.py`) a jeho zahřívací počet `WARMUP_WINDOWS`. Vlastní automatická [`setup_schema`](#symbol-67194b90ef8e5495) přepisuje fixture conftestu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-a8518439e7a2ffa1"></a>
#### 1. Běžící percentil používá jen přísně dřívější skóre

**ID:** `SYMBOL-a8518439e7a2ffa1` · **Funkce:** `17–29` · **Původní název:** `test_running_percentile_uses_only_strictly_prior_scores`

**Příprava:** Skóre rovnoměrně 0,01 až 0,99 v počtu `WARMUP_WINDOWS + 2` pro jednu osobu; druhý běh s poslední hodnotou změněnou na −100.

**Požadovaný assert contract:** Prvních `WARMUP_WINDOWS` percentilů je NaN; počet předchozích skóre v bodě `WARMUP_WINDOWS` se mu rovná a percentil v tomto bodě je v obou bězích stejný.

**Meze:** Hodnotu `WARMUP_WINDOWS` test nečte. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-2ff1dfb72cd5e624"></a>
#### 2. Běžící percentil je lokální pro osobu

**ID:** `SYMBOL-2ff1dfb72cd5e624` · **Funkce:** `32–45` · **Původní název:** `test_running_percentile_is_subject_local`

**Příprava:** Dvě osoby po `WARMUP_WINDOWS + 1` bodech se stejnými časy; osoba `a` má rostoucí skóre, osoba `b` klesající.

**Požadovaný assert contract:** Počet předchozích skóre v bodě `WARMUP_WINDOWS` i v posledním bodě je `WARMUP_WINDOWS`; percentil v bodě `WARMUP_WINDOWS` je nad 0,95 a v posledním bodě pod 0,05.

**Meze:** Dvě osoby se stejnou délkou řady. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

<a id="symbol-06ca1d377630b165"></a>
#### 3. Shodná dřívější skóre dostanou střední pořadí bez budoucích shod

**ID:** `SYMBOL-06ca1d377630b165` · **Funkce:** `48–56` · **Původní název:** `test_equal_prior_scores_receive_mid_rank_without_future_ties`

**Příprava:** Samé jedničky v počtu `WARMUP_WINDOWS + 2` pro jednu osobu.

**Požadovaný assert contract:** Percentil v bodě `WARMUP_WINDOWS` se přesně rovná (0,5 + 0,5 · `WARMUP_WINDOWS`) / (`WARMUP_WINDOWS` + 1).

**Meze:** Kontroluje jeden bod. Vazba: bez CALC karty (případ kontroluje výzkumný skript Model C; přijatá reference skriptu CALC ID nemá).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-nightly-model-c-relative-review"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_nightly_model_c_relative_review.py` · **Umístění:** `1–56` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `numpy`, `pytest` a ze skriptu `scripts/nightly_model_c_relative_review.py` konstantu `WARMUP_WINDOWS` a funkci [`_running_percentiles`](../backend/model-c-relativni.md#symbol-ffb43f65bb63a65d).

<a id="symbol-67194b90ef8e5495"></a>
#### `setup_schema`

**ID:** `SYMBOL-67194b90ef8e5495` · **Umístění:** `13–14` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) s rozsahem `session`; tělo tvoří jen docstring: modul pracuje s čistými poli a nesmí vyžadovat PostgreSQL. Přepisuje stejnojmennou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)). Jménem ji žádný případ nežádá.

## Modul 9: `test_noc_rep_05_07_08_2026_10_03.py`

**Zdroj:** `backend/tests/test_noc_rep_05_07_08_2026_10_03.py`

Docstring modulu (3. 10. 2026) shrnuje tři nálezy kontroly noční větve reportu: NOC-REP-05 (při méně než 10 dnech s aspoň 70 % dat se GMI ani verdikt vůči HbA1c nemají ukázat nikde, jedna brána `gs.gmi_stav`), NOC-REP-07 (frekvence hyp za týden měření až od 72 h měření a 20 % pokrytí, jinak „málo dat“ s důvodem; anglický report s desetinnou tečkou) a NOC-REP-08 (rozdíl krevního tlaku s jedním desetinným místem). Případy skládají HTML reportu přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad daty z [`_data`](#symbol-8c84aa1c240dedd0) a [`_gmi_adv`](#symbol-299524ffcb8096d8) (vykreslení [`_render`](#symbol-4fdcef1e686bfb17), výřezy [`_cgm_tabulka`](#symbol-73ce6ac0ee56dcec), [`_klicova_karta`](#symbol-6878367577947172) a [`_sekce_lab`](#symbol-9ca5dcd6bc385a27)), volají [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c), [`snapshot_metrics_payload`](../backend/report-cache-snapshot.md#symbol-1f9326623eb2e0bd), [`blood_pressure_summary`](../backend/report-zdravi-laboratore.md#symbol-8ed6cf7893955664) a [`_bp_delta_txt`](../backend/report-prahy.md#symbol-c24a9e2005e35d53) a dva čtou text `routers/export_report.py`. Před importy modul přes `os.environ.setdefault` nastaví testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Kontrolu češtiny v anglickém HTML dělá importovaný helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13). Konstanty `UTC` a `_BACKEND` nemají vlastní identitu. Modul `setup_schema` nepřepisuje; automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu (přijatá reference W2-01) se při běhu s conftestem uplatní i tady. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-1e83fe22bfac119b"></a>
#### 1. NOC-REP-05: GMI vs. laboratoř při 7 dnech bez verdiktu

**ID:** `SYMBOL-1e83fe22bfac119b` · **Funkce:** `131–140` · **Původní název:** `test_noc_rep_05_gmi_vs_lab_7_dni_bez_verdiktu_2026_10_03`

**Příprava:** [`_render`](#symbol-4fdcef1e686bfb17) nad [`_data`](#symbol-8c84aa1c240dedd0) se 7 dny s daty a [`_gmi_adv`](#symbol-299524ffcb8096d8); výřez tabulky CGM z [`_cgm_tabulka`](#symbol-73ce6ac0ee56dcec).

**Požadovaný assert contract:** V tabulce je řádek `GMI (odh. HbA1c)` s pomlčkou (`&#8212;`) a chybí `GMI&nbsp;6.8%`; v celém HTML chybí „GMI podhodnocuje“ i „GMI nadhodnocuje“; tabulka obsahuje větu, že se srovnání s laboratorním HbA1c neukazuje, protože GMI se nepočítá (méně než 10 dní s aspoň 70 % dat).

**Meze:** Jedna sada dat; prahy brány test nečte. Vazba: [CALC-GMI](../../medicina/statistiky.md), [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-3ef6468b5cedb7b4"></a>
#### 2. NOC-REP-05: GMI vs. laboratoř při 14 dnech

**ID:** `SYMBOL-3ef6468b5cedb7b4` · **Funkce:** `143–152` · **Původní název:** `test_noc_rep_05_gmi_vs_lab_14_dni_beze_zmeny_2026_10_03`

**Příprava:** [`_render`](#symbol-4fdcef1e686bfb17) nad [`_data`](#symbol-8c84aa1c240dedd0) se 14 dny a [`_gmi_adv`](#symbol-299524ffcb8096d8); výřez tabulky CGM.

**Požadovaný assert contract:** Tabulka obsahuje `GMI&nbsp;6,8%&nbsp;vs.&nbsp;HbA1c&nbsp;7,4%` a rozdíl `-0,6` procentního bodu; v HTML chybí verdikt „GMI podhodnocuje HbA1c“ i věta o neukázaném srovnání.

**Meze:** Docstring tvrdí, že při 14 dnech zůstává srovnání i verdikt. Kód na ř. 150 ale požaduje, aby verdikt v HTML nebyl (komentář ř. 148–149: verdikt se od D6-2 netiskne, srovnání zůstává jako rozdíl v procentních bodech); platí kód (FIND-D3-1753). Vazba: [CALC-GMI](../../medicina/statistiky.md), [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-3505e7fd28ad44e2"></a>
#### 3. NOC-REP-05: laboratorní sekce bez GMI a rozdílu

**ID:** `SYMBOL-3505e7fd28ad44e2` · **Funkce:** `155–165` · **Původní název:** `test_noc_rep_05_sekce_lab_bez_gmi_a_rozdilu_2026_10_03`

**Příprava:** [`_render`](#symbol-4fdcef1e686bfb17) nad [`_data`](#symbol-8c84aa1c240dedd0) se 7 dny s daty a [`_gmi_adv`](#symbol-299524ffcb8096d8); výřez laboratorní sekce z [`_sekce_lab`](#symbol-9ca5dcd6bc385a27); pak totéž se 14 dny.

**Požadovaný assert contract:** Při 7 dnech sekce neobsahuje `6.8%`, `-0.6%`, „Rozdíl (GMI“ ani „podhodnocuje“, obsahuje laboratorní HbA1c 7,4 %, datum odběru 01.09.2026 a „GMI se nepočítá“. Při 14 dnech obsahuje `6,8%` a „Rozdíl (GMI &minus; HbA1c)“.

**Meze:** Dvě délky období. Vazba: [CALC-GMI](../../medicina/statistiky.md), [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-4580afc244d23643"></a>
#### 4. NOC-REP-05: šipka proti předchozímu měsíci

**ID:** `SYMBOL-4580afc244d23643` · **Funkce:** `168–186` · **Původní název:** `test_noc_rep_05_sipka_vs_predchozi_mesic_2026_10_03`

**Příprava:** Karta `GMI (odh. HbA1c)` z [`_klicova_karta`](#symbol-6878367577947172) při 7 a 14 dnech; pak 14 dní s GMI minulého měsíce `None`.

**Požadovaný assert contract:** Při 7 dnech karta neobsahuje „vs předchozí kalendářní měsíc“ ani „vs předchozí měsíc“; při 14 dnech obsahuje „↓ -0,7“ a „vs předchozí kalendářní měsíc“, ne však „vs předchozí měsíc“; s GMI minulého měsíce `None` chybí oba texty.

**Meze:** Komentáře R-1.2 popisují změnu textu základu; text karty se kontroluje jen podřetězci. Vazba: [CALC-GMI](../../medicina/statistiky.md), [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-6a49a70fb6b41883"></a>
#### 5. NOC-REP-05: srovnání s předchozím obdobím

**ID:** `SYMBOL-6a49a70fb6b41883` · **Funkce:** `189–206` · **Původní název:** `test_noc_rep_05_srovnani_s_predchozim_obdobim_2026_10_03`

**Příprava:** [`_render`](#symbol-4fdcef1e686bfb17) nad [`_data`](#symbol-8c84aa1c240dedd0) se 7 dny s daty a [`_gmi_adv`](#symbol-299524ffcb8096d8); pak 14 dní; pak 14 dní s GMI předchozího období `None`.

**Požadovaný assert contract:** Při 7 dnech HTML obsahuje „GMI — (méně než 10 dní dat)“ (s `&#8212;`) a ne šipku s `-0.7%`; při 14 dnech obsahuje GMI s neutrální šedou šipkou dolů a `-0,7 p. b.`, ne starý tvar s `-0.7%` ani zelenou barvu; s GMI předchozího období `None` znovu „GMI — (méně než 10 dní dat)“.

**Meze:** Komentáře D7-2 a R2-a popisují pozdější změny barvy a jednotky; kontrolují se přesné řetězce HTML. Vazba: [CALC-GMI](../../medicina/statistiky.md), [CALC-REPORT-PREVIOUS-PERIOD](../../technika/report-historicka-obdobi.md).

<a id="symbol-c1407f6f129ac5db"></a>
#### 6. NOC-REP-05: měsíční trend s None je pomlčka

**ID:** `SYMBOL-c1407f6f129ac5db` · **Funkce:** `209–216` · **Původní název:** `test_noc_rep_05_mesicni_trend_none_je_pomlcka_2026_10_03`

**Příprava:** [`_gmi_adv`](#symbol-299524ffcb8096d8) s GMI druhého měsíce `None`; [`_render`](#symbol-4fdcef1e686bfb17) se 14 dny.

**Požadovaný assert contract:** HTML neobsahuje `None%`, obsahuje buňku trendu s pomlčkou (`&#8212;`) i buňku `7,5%`.

**Meze:** Pořadí buněk se nekontroluje. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-05b7bf6068447727"></a>
#### 7. NOC-REP-05: brána GMI v kódu měsíčního trendu a předchozího období

**ID:** `SYMBOL-05b7bf6068447727` · **Funkce:** `219–227` · **Původní název:** `test_noc_rep_05_mesicni_trend_a_predchozi_obdobi_branou_v_kodu_2026_10_03`

**Příprava:** Čte text `routers/export_report.py`.

**Požadovaný assert contract:** Text obsahuje přiřazení `_gmi_m` přes `gs.gmi_stav(_dny_m)`, klíč `"gmi": _gmi_m` a podmínku `gs.gmi_stav(_dny_prev)`; neobsahuje `"gmi": round(gmi_val, 1)`.

**Meze:** Textová kontrola zdroje, ne jeho běh; zdroj se zde nečetl. Vazba: bez CALC karty (případ kontroluje text zdroje, verzi nebo tvar modelu, ne výpočet).

<a id="symbol-7c214b3d40605994"></a>
#### 8. NOC-REP-05: snímek bez GMI pod 10 dní

**ID:** `SYMBOL-7c214b3d40605994` · **Funkce:** `237–247` · **Původní název:** `test_noc_rep_05_snapshot_bez_gmi_pod_10_dni_2026_10_03`

**Příprava:** Volání [`snapshot_metrics_payload`](../backend/report-cache-snapshot.md#symbol-1f9326623eb2e0bd) nad CGM z [`_fake_cgm`](#symbol-c3fdcc1d13dbddcd) s TDD 40,0 při 7 a 10 dnech a bez počtu dní; pak text `routers/export_report.py`.

**Požadovaný assert contract:** Při 7 dnech payload nemá `gmi_pct`; při 10 dnech i bez počtu dní je `gmi_pct` 6,8; zdroj obsahuje dvě volání s `days_with_data` označená komentářem `NOC-REP-05`.

**Meze:** Část případu je textová kontrola zdroje. Vazba: [CALC-REPORT-SNAPSHOT-PAYLOAD](../../technika/report-datova-cache-a-snapshot.md), [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-397bf552287ddd51"></a>
#### 9. NOC-REP-05: anglický report bez češtiny

**ID:** `SYMBOL-397bf552287ddd51` · **Funkce:** `250–256` · **Původní název:** `test_noc_rep_05_en_bez_cestiny_2026_10_03`

**Příprava:** [`_render`](#symbol-4fdcef1e686bfb17) s lokálou `en` pro 7 a 14 dní a [`_gmi_adv`](#symbol-299524ffcb8096d8).

**Požadovaný assert contract:** Helper [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) v obou HTML nic nenajde; při 7 dnech HTML obsahuje „Comparison with laboratory HbA1c is not shown“ a „(fewer than 10 days of data)“.

**Meze:** Úplnost detekce češtiny závisí na importovaném helperu. Vazba: bez CALC karty (případ kontroluje text, jazyk nebo formát reportu, ne výpočet).

<a id="symbol-4a93dface6af1bfe"></a>
#### 10. NOC-REP-07: pokrytí 5 % znamená málo dat

**ID:** `SYMBOL-4a93dface6af1bfe` · **Funkce:** `263–268` · **Původní název:** `test_noc_rep_07_pokryti_5_procent_malo_dat_2026_10_03`

**Příprava:** Volání [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c) pro 1 hypo, 0 hypo 2. stupně, 14 dní a pokrytí 5 %.

**Požadovaný assert contract:** Obě frekvence jsou `None`, `malo_dat` je pravda a `measured_hours` přibližně 16,8.

**Meze:** Jedna kombinace. Vazba: bez CALC karty (frekvence hyp za týden měření nemá v přijatých kartách vlastní CALC ID; přijatá reference funkce [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)).

<a id="symbol-bb4049fdee2644c5"></a>
#### 11. NOC-REP-07: hranice minim

**ID:** `SYMBOL-bb4049fdee2644c5` · **Funkce:** `271–284` · **Původní název:** `test_noc_rep_07_hranice_minim_2026_10_03`

**Příprava:** Konstanty `HYPO_FREKVENCE_MIN_HODIN` a `HYPO_FREKVENCE_MIN_POKRYTI_PCT`; [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c) pro několik kombinací dní a pokrytí.

**Požadovaný assert contract:** Minima jsou 72,0 h a 20,0 %. Tři dny se 100 % dají frekvenci přibližně 2,3; 14 dní s 19,9 % je málo dat; 14 dní s 22 % dá 2,3 s `orientacni` pravda; 90 dní s 15 % a 2 dny se 100 % jsou málo dat.

**Meze:** Hodiny u jednotlivých kombinací uvádějí komentáře. Vazba: bez CALC karty (frekvence hyp za týden měření nemá v přijatých kartách vlastní CALC ID; přijatá reference funkce [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)).

<a id="symbol-3a524f01677f5cad"></a>
#### 12. NOC-REP-07: report uvede málo dat s důvodem

**ID:** `SYMBOL-3a524f01677f5cad` · **Funkce:** `294–298` · **Původní název:** `test_noc_rep_07_report_malo_dat_s_duvodem_2026_10_03`

**Příprava:** [`_hypo_report`](#symbol-d78406cd6b3a7017) se statistikami z [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c) (1 hypo, 14 dní, 5 %).

**Požadovaný assert contract:** HTML neobsahuje „10,0 za týden měření“ a obsahuje pomlčku a důvod: frekvence od 72 h měření a 20 % pokrytí, senzor měřil 16,8 h, pokrytí 5 %.

**Meze:** Česká verze. Vazba: bez CALC karty (frekvence hyp za týden měření nemá v přijatých kartách vlastní CALC ID; přijatá reference funkce [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)).

<a id="symbol-a037bab85978d02a"></a>
#### 13. NOC-REP-07: stará data bez klíče malo_dat

**ID:** `SYMBOL-a037bab85978d02a` · **Funkce:** `301–308` · **Původní název:** `test_noc_rep_07_stara_data_bez_klice_malo_dat_2026_10_03`

**Příprava:** Statistiky z cache před opravou bez `malo_dat` s frekvencí 10,0 a `measured_weeks` 0,1; [`_hypo_report`](#symbol-d78406cd6b3a7017).

**Požadovaný assert contract:** HTML neobsahuje „10,0 za týden měření“ a obsahuje začátek důvodu o 72 h měření.

**Meze:** Že šablona dopočítá minimum toutéž funkcí, uvádí jen docstring. Vazba: bez CALC karty (frekvence hyp za týden měření nemá v přijatých kartách vlastní CALC ID; přijatá reference funkce [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)).

<a id="symbol-ea5768d234ae2438"></a>
#### 14. NOC-REP-07: anglický report s desetinnou tečkou

**ID:** `SYMBOL-ea5768d234ae2438` · **Funkce:** `311–317` · **Původní název:** `test_noc_rep_07_en_desetinna_tecka_2026_10_03`

**Příprava:** [`_hypo_report`](#symbol-d78406cd6b3a7017) se statistikami pro 2 hypa, 1 hypo 2. stupně, 14 dní a 50 % v lokále `en` i `cs` s pokrytím senzorem 50.

**Požadovaný assert contract:** Anglické HTML obsahuje „2.0 per week of sensor wear (sensor coverage 50 %)“ a ne „2,0 per week“; české obsahuje „2,0 za týden měření (pokrytí senzorem 50 %)“ s pomlčkou a „orientacni“.

**Meze:** Jedna hodnota frekvence. Vazba: bez CALC karty (frekvence hyp za týden měření nemá v přijatých kartách vlastní CALC ID; přijatá reference funkce [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)).

<a id="symbol-7efd8e2802dbbfaf"></a>
#### 15. NOC-REP-07: anglické málo dat bez češtiny

**ID:** `SYMBOL-7efd8e2802dbbfaf` · **Funkce:** `320–324` · **Původní název:** `test_noc_rep_07_en_malo_dat_bez_cestiny_2026_10_03`

**Příprava:** [`_hypo_report`](#symbol-d78406cd6b3a7017) v lokále `en` se statistikami pro 1 hypo, 14 dní a 5 %.

**Požadovaný assert contract:** HTML obsahuje anglický důvod (72 h, 20 %, 16.8 h, 5 %) a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nic nenajde.

**Meze:** Detekce češtiny závisí na importovaném helperu. Vazba: bez CALC karty (frekvence hyp za týden měření nemá v přijatých kartách vlastní CALC ID; přijatá reference funkce [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)).

<a id="symbol-ffa022d47b3f2912"></a>
#### 16. NOC-REP-07: katalog textů sedí s minimy

**ID:** `SYMBOL-ffa022d47b3f2912` · **Funkce:** `327–335` · **Původní název:** `test_noc_rep_07_katalog_sedi_s_minimy_2026_10_03`

**Příprava:** Fragment `report.rep.hf_malo_dat` českého katalogu `REPORT_TEXTS`; [`_hypo_report`](#symbol-d78406cd6b3a7017) pro 1 hypo, 14 dní a 5 %.

**Požadovaný assert contract:** Fragment obsahuje minimum hodin a pokrytí z konstant (bez desetinných míst), je obsažen v HTML a české i anglické katalogy mají neprázdnou a stejnou množinu klíčů `report.rep.`.

**Meze:** Text anglického fragmentu se nekontroluje. Vazba: bez CALC karty (frekvence hyp za týden měření nemá v přijatých kartách vlastní CALC ID; přijatá reference funkce [`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)).

<a id="symbol-e44d510a650d346e"></a>
#### 17. NOC-REP-08: rozdíl TK 5,4 mmHg s jedním desetinným místem

**ID:** `SYMBOL-e44d510a650d346e` · **Funkce:** `349–357` · **Původní název:** `test_noc_rep_08_tk_5_4_mmhg_jedno_desetinne_misto_2026_10_03`

**Příprava:** Souhrn [`blood_pressure_summary`](../backend/report-zdravi-laboratore.md#symbol-8ed6cf7893955664) nad řádky z [`_bp_rows`](#symbol-ab5572f5c04cc311) (5× systolický 125, pak 130, 130, 131, 131 a 130); [`_render`](#symbol-4fdcef1e686bfb17) se 14 dny v lokále `cs` a `en`.

**Požadovaný assert contract:** Trend je `rising` s rozdílem 5,4; české HTML obsahuje „Stoupá (+5,4 mmHg)“ a ne „(+5 mmHg)“; anglické obsahuje „(+5.4 mmHg)“ a ne „+5,4“.

**Meze:** Jedna řada měření. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-c98f2f63f5b7118a"></a>
#### 18. NOC-REP-08: text rozdílu TK

**ID:** `SYMBOL-c98f2f63f5b7118a` · **Funkce:** `360–365` · **Původní název:** `test_noc_rep_08_tk_delta_text_2026_10_03`

**Příprava:** Přímo [`_bp_delta_txt`](../backend/report-prahy.md#symbol-c24a9e2005e35d53) pro několik hodnot a trendů.

**Požadovaný assert contract:** Rozdíl 10,0 při růstu dá `+10`; −5,4 při poklesu `-5,4` a v angličtině `-5.4`; 5,0 při růstu dá `+&gt;5` (komentář: zaokrouhlená delta, skutečně 5,01–5,04).

**Meze:** Čtyři hodnoty. Vazba: bez CALC karty (případ kontroluje text, jazyk nebo formát reportu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-noc-rep-05-07-08-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_noc_rep_05_07_08_2026_10_03.py` · **Umístění:** `1–365` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Před importy nastaví proměnné prostředí (viz úvod modulu; hodnoty se neopisují). Importuje `os`, `datetime`, `timedelta`, `timezone`, `Path`, `SimpleNamespace`, `pytest`, lokály `cs` a `en`, `routers.export_report` (jako `er`), `routers.report_html` (jako `rh`) a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z testového modulu `test_report_en_p3b_2026_09_28`.

<a id="symbol-299524ffcb8096d8"></a>
#### `_gmi_adv`

**ID:** `SYMBOL-299524ffcb8096d8` · **Umístění:** `46–84` · **Role:** pomocná definice

Bez vstupu. Docstring: model NOC-REP-05 s GMI 6,8 %, laboratorním HbA1c 7,4 % (rozdíl −0,6), GMI minulého měsíce 7,5 %, GMI předchozího období 7,5 % a trendem se dvěma měsíci. Vrátí slovník rozšířených dat `gmi_hba1c_delta`, `gmi_lab_hba1c`, `trend` a `prev_period_diff`. Podle výskytu jména ve zdroji ho používá 7 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 9).

<a id="symbol-8c84aa1c240dedd0"></a>
#### `_data`

**ID:** `SYMBOL-8c84aa1c240dedd0` · **Umístění:** `87–104` · **Role:** pomocná definice

Vstupy jménem: počet dní s daty, doplněk rozšířených dat, aktivita senzoru (výchozí 95,0) a délka období (výchozí 7). Vrátí [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s pevnými statistikami CGM (TIR 75 %, GMI 6,8 %), TDD 40,0, kvalitou s daným počtem dní a cílovým rozsahem 3,9–10,0. Podle výskytu jména ve zdroji ho používá 8 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 9, 17); dále helper [`_hypo_report`](#symbol-d78406cd6b3a7017).

<a id="symbol-4fdcef1e686bfb17"></a>
#### `_render`

**ID:** `SYMBOL-4fdcef1e686bfb17` · **Umístění:** `107–109` · **Role:** pomocná definice

Vstupy: data a lokála (výchozí `cs`). Zavolá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez událostí a snímků a vrátí HTML. Podle výskytu jména ve zdroji ho používá 8 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 9, 17); dále helper [`_hypo_report`](#symbol-d78406cd6b3a7017).

<a id="symbol-73ce6ac0ee56dcec"></a>
#### `_cgm_tabulka`

**ID:** `SYMBOL-73ce6ac0ee56dcec` · **Umístění:** `112–114` · **Role:** pomocná definice

Vstup: HTML. Vrátí výřez od „CGM Statistiky“ do konce první následující tabulky. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 1, 2).

<a id="symbol-6878367577947172"></a>
#### `_klicova_karta`

**ID:** `SYMBOL-6878367577947172` · **Umístění:** `117–119` · **Role:** pomocná definice

Vstupy: HTML a název karty. Vrátí výřez od popisku karty do začátku další karty. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 4).

<a id="symbol-9ca5dcd6bc385a27"></a>
#### `_sekce_lab`

**ID:** `SYMBOL-9ca5dcd6bc385a27` · **Umístění:** `122–124` · **Role:** pomocná definice

Vstup: HTML. Vrátí výřez od nadpisu sekce GMI s ikonou zkumavky do začátku další sekce. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 3).

<a id="symbol-c3fdcc1d13dbddcd"></a>
#### `_fake_cgm`

**ID:** `SYMBOL-c3fdcc1d13dbddcd` · **Umístění:** `230–234` · **Role:** pomocná definice

Bez vstupu. Vrátí `SimpleNamespace` se statistikami CGM (mimo jiné GMI 6,8 %, 4000 čtení). Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 8).

<a id="symbol-d78406cd6b3a7017"></a>
#### `_hypo_report`

**ID:** `SYMBOL-d78406cd6b3a7017` · **Umístění:** `287–291` · **Role:** pomocná definice

Vstupy: statistiky hyp, lokála a aktivita senzoru (výchozí 5,0). Vrátí HTML z [`_render`](#symbol-4fdcef1e686bfb17) nad [`_data`](#symbol-8c84aa1c240dedd0) s 0 dny s daty, obdobím 14 dní a jedním hypem v rozšířených datech. Podle výskytu jména ve zdroji ho používá 5 z 18 případů modulu (č. 12, 13, 14, 15, 16).

<a id="symbol-ab5572f5c04cc311"></a>
#### `_bp_rows`

**ID:** `SYMBOL-ab5572f5c04cc311` · **Umístění:** `342–346` · **Role:** pomocná definice

Vstupy: dva seznamy systolických hodnot. Vrátí řádky měření po dnech od 1. 9. 2026 8:00 UTC s diastolickým 78 a pulzem 70. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 17).

## Modul 10: `test_noc_rep_09_2026_10_03.py`

**Zdroj:** `backend/tests/test_noc_rep_09_2026_10_03.py`

Docstring modulu (NOC-REP-09, noc 3. 10. 2026): citace LX3-05 má v `ZDROJE.md` zkrácený název s výpustkou a registr citací reportu (`ZDROJE` ze `services/report_zdroje.py`) ho má převzít přesně; docstring popisuje i dřívější stav registru a uvádí, že modul je bez DB. Případ 2 (shoda se souborem `ZDROJE.md`) je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Modul `setup_schema` nepřepisuje; automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu (přijatá reference W2-01) se při běhu s conftestem uplatní i tady. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

### Dohledatelné test cases

<a id="symbol-7115f11737a4c6ef"></a>
#### 1. LX3-05: zkrácený název s výpustkou

**ID:** `SYMBOL-7115f11737a4c6ef` · **Funkce:** `12–13` · **Původní název:** `test_lx3_05_zkraceny_nazev_s_vypustkou_2026_10_03`

**Příprava:** Záznam `LX3-05` slovníku `ZDROJE`.

**Požadovaný assert contract:** Text záznamu obsahuje „time in range… Diabet Med“ (výpustka jako jeden znak).

**Meze:** Kontroluje jen podřetězec; registr se zde nečetl. Vazba: bez CALC karty (případ kontroluje text, jazyk nebo formát reportu, ne výpočet).

<a id="symbol-6c7aa3f7bf4b523d"></a>
#### 2. Přesunuto do soukromé části testu

**ID:** `SYMBOL-6c7aa3f7bf4b523d` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_lx3_05_sedi_se_zdroje_md_2026_10_03`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_noc_rep_09_2026_10_03.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-noc-rep-09-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_noc_rep_09_2026_10_03.py` · **Umístění:** `1–17` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje slovník `ZDROJE` ze `services/report_zdroje.py` (přijatá reference registru se v tomto balíku nehledala; obsah se nečetl). Import `Path` commit `700456a50` odebral spolu s případem 2.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy (včetně metod tříd) mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce. Všechny lambdy těchto modulů leží v pomocných definicích nebo fixture.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-1a356e265dd22dca"></a>`SYMBOL-1a356e265dd22dca` · 302 | `_stub_m1.lambda#1`, náhrada atributu skriptu přes `monkeypatch.setattr` (`fit_fold_models`) | [helper modulu 4 `_stub_m1`](#symbol-fae1f73aabd0df04) | Pro libovolné argumenty vrátí `None`. |
| <a id="symbol-35a882edd0f2ba1a"></a>`SYMBOL-35a882edd0f2ba1a` · 307 | `_stub_m1.lambda#2`, náhrada atributu skriptu přes `monkeypatch.setattr` (`_metric_panel`) | [helper modulu 4 `_stub_m1`](#symbol-fae1f73aabd0df04) | Pro každý název predikce vrátí prázdný slovník. |
| <a id="symbol-b2b2b003e491b5d9"></a>`SYMBOL-b2b2b003e491b5d9` · 312 | `_stub_m1.lambda#3`, náhrada atributu skriptu přes `monkeypatch.setattr` (`_sensitivity_panel`) | [helper modulu 4 `_stub_m1`](#symbol-fae1f73aabd0df04) | Vrátí slovník se stavem `stub`. |
| <a id="symbol-8a69d614d22c689e"></a>`SYMBOL-8a69d614d22c689e` · 317–324 | `_stub_m1.lambda#4`, náhrada atributu skriptu přes `monkeypatch.setattr` (`_calibration_pass`) | [helper modulu 4 `_stub_m1`](#symbol-fae1f73aabd0df04) | Vrátí pravdu a tři kalibrační kontroly nastavené na pravdu. |
| <a id="symbol-e159bf738c5bb2c6"></a>`SYMBOL-e159bf738c5bb2c6` · 327 | `_stub_m1.lambda#5`, náhrada atributu skriptu přes `monkeypatch.setattr` (`paired_subject_bootstrap_auprc`, jen se zadaným `comparisons`) | [helper modulu 4 `_stub_m1`](#symbol-fae1f73aabd0df04) | Vrátí předané srovnání. |
| <a id="symbol-8448be4ca8472901"></a>`SYMBOL-8448be4ca8472901` · 412 | `_run_personal_m0.lambda#1`, náhrada atributu skriptu přes `monkeypatch.setattr` (`load_personal_model_b_export`) | [helper modulu 4 `_run_personal_m0`](#symbol-dedc9286f123c522) | Vrátí připravený osobní export s osobou bez akcí. |
| <a id="symbol-8b2ed8346a389575"></a>`SYMBOL-8b2ed8346a389575` · 416 | `_run_personal_m0.lambda#2`, náhrada atributu skriptu přes `monkeypatch.setattr` (`_freeze_personal_split`) | [helper modulu 4 `_run_personal_m0`](#symbol-dedc9286f123c522) | Vrátí split s prvním holdoutovým rozhodnutím 12:00 a `None`. |
| <a id="symbol-6648b366bcc3b6c8"></a>`SYMBOL-6648b366bcc3b6c8` · 421–432 | `_run_personal_m0.lambda#3`, náhrada atributu skriptu přes `monkeypatch.setattr` (`_read_rows`) | [helper modulu 4 `_run_personal_m0`](#symbol-dedc9286f123c522) | Vrátí jeden řádek ruční dávky 2,0 U rychlého inzulinu v zadaném čase. |
| <a id="symbol-1023e3fc79456cdc"></a>`SYMBOL-1023e3fc79456cdc` · 434 | `_run_personal_m0.lambda#4`, náhrada atributu skriptu přes `monkeypatch.setattr` (`load_optional_context_export`) | [helper modulu 4 `_run_personal_m0`](#symbol-dedc9286f123c522) | Vrátí `None`. |
| <a id="symbol-5b9eb7f2d4ace80b"></a>`SYMBOL-5b9eb7f2d4ace80b` · 438–440 | `_run_personal_m0.lambda#5`, náhrada atributu skriptu přes `monkeypatch.setattr` (`context_at`) | [helper modulu 4 `_run_personal_m0`](#symbol-dedc9286f123c522) | Vrátí kontext, v němž je každý příznak `CONTEXT_FEATURE_NAMES` nedostupný. |
| <a id="symbol-4b4f841794ea7d39"></a>`SYMBOL-4b4f841794ea7d39` · 249 | `_install_fake_db_layer.fake_triggers.lambda#1`, klíč řazení `rows.sort` | [helper modulu 6 `_install_fake_db_layer.fake_triggers`](#symbol-c5732c8a72dfcd71) | Vrátí čas spouštěče. |
| <a id="symbol-71be0f5a8a79b47e"></a>`SYMBOL-71be0f5a8a79b47e` · 273 | `frozen_now.lambda#1`, náhrada `svc._utcnow` přes `monkeypatch.setattr` | [helper modulu 6 `frozen_now`](#symbol-69e53c58be56eca3) | Bez vstupu vrátí pevný čas fixture. |
| <a id="symbol-8426949a3d21d5ef"></a>`SYMBOL-8426949a3d21d5ef` · 70 | `_bez_prepoctu_na_pozadi.lambda#1`, náhrada `ri.schedule_iob_recalc_after_dose_save` přes `monkeypatch.setattr` | [helper modulu 7 `_bez_prepoctu_na_pozadi`](#symbol-8fe77b7ae7d00907) | Pro libovolné argumenty vrátí `None`. |
| <a id="symbol-790b767163d1fcca"></a>`SYMBOL-790b767163d1fcca` · 72 | `_bez_prepoctu_na_pozadi.lambda#2`, náhrada `ri.naplanuj_po_zmene_zachrany` přes `monkeypatch.setattr` | [helper modulu 7 `_bez_prepoctu_na_pozadi`](#symbol-8fe77b7ae7d00907) | Pro libovolné argumenty vrátí `None`. |
| <a id="symbol-2fb7f80d9f91ee7b"></a>`SYMBOL-2fb7f80d9f91ee7b` · 565 | `_zachyt_zachrany.lambda#1`, náhrada `ri.naplanuj_po_zmene_zachrany` přes `monkeypatch.setattr` | [helper modulu 7 `_zachyt_zachrany`](#symbol-a0afa4a629774e56) | Vstupy uživatel a časy; přidá dvojici uživatel a seznam časů do seznamu fixture. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „jádro opravy“, „musí“, „nikdy“ nebo „dnes spadne“ popisují záměr a historii; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů nahrazuje funkce skriptů a služeb přes `monkeypatch` nebo falešné session, takže ověřuje jen logiku kolem náhrad; několik případů ověřuje produkční kód textovou přítomností výrazu ve zdroji. Tvrzení o produkčním chování (konstanty, prahy, texty) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 224 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta ani prohlížeč. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční moduly (služby Model C a Model A, `model_shadow_service.py`, `meal_protocol_service.py`, `meal_protocol_rebuild.py`, `recalc_invalidation.py`, `isf_service.py`, `bolus_calculator_service.py`, `routers/export_report.py`, `routers/report_html.py`, `services/report_zdroje.py`), výzkumné skripty, migrace 0073, soubor `docs/MODEL-C-M1-V2-FROZEN-SPEC.json`, `docs/audit-medicinsky-2026-10/ZDROJE.md` a testový modul `test_report_en_p3b_2026_09_28.py` se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
