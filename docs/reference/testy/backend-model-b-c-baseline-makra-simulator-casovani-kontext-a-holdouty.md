# Testy backendu: výzkum Modelu B a C – baseline, makra, L2 audit, simulátor, časování, kontext a holdouty

**Vlastník oblasti:** vývoj / serverové testy výzkumných modelů: baseline M1 a makro prior Modelu B, bezpečnostní L2 audit, preklinický simulátor, časování bolusu, varianty okna a kontext v2, opravy V6-B (RS01–RS12), kontrakt Modelu C, zamčený holdout M2 a mezikohortní potvrzení M3.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_model_b_m1_baselines.py` | `4c9566719778fb67001907d1a173deb701b4ee721b379ff1ddffc22d4766e16d` | 75 |
| `backend/tests/test_model_b_macro_prior.py` | `359f04c81b832d55027be7ab76ad9df9aedc17550a733429b727c0400a78bfde` | 112 |
| `backend/tests/test_model_b_safety_audit.py` | `0977f2be7891f860a5c74c6fd51e9e18603b771875b7d3147b9c57a653b9b2dc` | 107 |
| `backend/tests/test_model_b_simulator.py` | `4065b2b44dd1292168035abcf3f49385004e75531001969153989e17e7b262c2` | 151 |
| `backend/tests/test_model_b_timing.py` | `dcb1d40cff611225f0f968f0247307f7febbbb7a0bbd1e0b3df2f3ec640e8bfb` | 151 |
| `backend/tests/test_model_b_v2_analysis.py` | `b8dce2cbe57b05450c60d1b5e05fa326da9c71427f3cc8942a500cfe30afb75b` | 365 |
| `backend/tests/test_model_b_v6_2026_09_2x.py` | `8e53438d500f2db6b3f5cf278040707cb81f08f1ae27e9a31f7073d9622d02ea` | 541 |
| `backend/tests/test_model_c_data_contract.py` | `975d906bb4f0117ce2ab735d5219e3614fca91556e6a81760a638a8240f0f682` | 141 |
| `backend/tests/test_model_c_m2_sealed_holdout.py` | `47b647e73425d653def32369b06f832732760a6b104f7a85c58d510f41495a8b` | 129 |
| `backend/tests/test_model_c_m3_cross_cohort.py` | `3510d0855f9bfe810a26fac4d020687a98f1a2b3624c0bde3a4628bc6a47c4c9` | 105 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Kontrakty Modelů B a C](../backend/model-bc-kontrakty.md) · [Explorace Modelu B](../backend/model-b-explorace.md) · [Časování a simulátor](../backend/model-b-timing-simulator.md) · [Kontext Modelu B](../backend/model-b-kontext.md) · [Model C M2](../backend/model-c-m2.md) · [Model C M3](../backend/model-c-m3.md)

Deset serverových testových modulů hlídá offline výzkumné Modely B a C: deterministické baseline a makro prior, audit nízkých úseků a kauzálního IOB, preklinický simulátor, časování bolusu vůči jídlu, varianty výsledkového okna a volitelný kontext z nositelných zařízení, opravy výzkumných skriptů V6-B, kontrakt Modelu C bez sacharidů a skripty zamčeného holdoutu a mezikohortního potvrzení. Podle docstringů nic z toho nemění návrh dávky, alarmy ani doporučení v aplikaci. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o výzkumných modelech

Testy nedokládají, že modely fungují na skutečných datech ani že jsou klinicky vhodné. Dokládají jen konkrétní výstupy funkcí nad malými syntetickými daty, atrapami a soubory v `tmp_path`; čtyři případy čtou zmrazené specifikace nebo uložený manifest z repozitáře. Příklady:

- [Modul 1, případ 1](#symbol-1c1e946920b49221): výzkumné pravidlo podobné kalkulačce vrátí při CGM 3,8 mmol/l nulu a s kauzálním IOB menší hodnotu.
- [Modul 3, případ 5](#symbol-4080e17defcb44e2): bolus 240 min před epizodou se počítá, v jejím začátku ani 241 min předem ne.
- [Modul 4, případ 3](#symbol-8aac09bb088526c0): bezpečné orákulum zvolí faktor bez hypa, i když jiný faktor s hypem má vyšší TIR.
- [Modul 4, případ 5](#symbol-374a1e1a3f065804): preklinická brána při horní mezi rizika L1 2,0 neprojde a výslovně neschvaluje nasazení ani klinický důkaz.
- [Modul 5, případ 1](#symbol-687fffcb2176f059): otisk zmrazené specifikace časování se rovná souboru v repozitáři.
- [Modul 6, případ 5](#symbol-afa9b473087d8014): kontext v okamžiku rozhodnutí bere jen řádky, které už byly dostupné.
- [Modul 7, případ 1](#symbol-02e198777a924a07): nízký Dexcom při normálním Libre je rozpor zdrojů, ne čisté hypo.
- [Modul 7, případ 6](#symbol-18a3102294ecc032): dvě veřejné osoby neodemknou M1 ani s 300 příklady a skript se zastaví před fitem.
- [Modul 7, případ 22](#symbol-3f912a247ba51bcc): bazál `NaN` znamená neznámé IOB, ne nulu.
- [Modul 8, případ 2](#symbol-cee2d4e3c17a5522): akce Modelu C se vyhodnotí bez sacharidů a dostane štítek L2.
- [Modul 9, případ 3](#symbol-b24c86a121a1948a): záznam otevření zamčeného holdoutu nejde zapsat podruhé.
- [Modul 10, případ 2](#symbol-84ea3d61b4df883c): věková pásma M3 mají hranice 18, 40 a 65 let.

Případy volají funkce služeb a výzkumných skriptů přímo; skripty se při běhu importují, ale jejich soubory se zde nečetly. Výzkumná pravidla podobná kalkulačce nejsou produkční kalkulačka dávky.

V souborech je 121 evidovaných identit: 70 terminálních test cases, 26 vlastních pomocných definic (24 definic nejvyšší úrovně včetně fixture a tříd, 1 metoda třídy a 1 pojmenovaná vnořená funkce nebo třída uvnitř případů nebo helperů), 15 vnořených lambd (6 v případech, 9 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l nebo mg/dL podle jména parametru nebo klíče ve zdroji (např. `cgm_mmol`, `cgm_mgdl`, `cgm_values_mgdl`, `terminal_bg_mgdl`); kde zdroj jednotku neuvádí, stránka ji nedoplňuje. Čas je v minutách, hodinách, dnech a nanosekundách, sacharidy, tuk a bílkoviny v gramech, inzulin a IOB v jednotkách U, TIR v %. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md) — baseline M1 a kauzální IOB z kontraktu Modelu B (moduly 1 a 7).
- [CALC-MODEL-B-MACRO-PRIOR](../../medicina/model-b-makroziviny.md) — výzkumný prior makroživin (modul 2).
- [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md) — nízké úseky, IOB z bolusů a varianty výsledkového okna (moduly 3 a 6).
- [CALC-MODEL-B-SIMULATOR](../../medicina/model-b-simulator.md) a [CALC-MODEL-B-TIMING](../../medicina/model-b-timing.md) — preklinický simulátor a časování bolusu (moduly 4, 5 a 7).
- [CALC-MODEL-B-CONTEXT](../../medicina/model-b-kontext.md) — volitelný kontext k okamžiku dávky (modul 6).
- [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md) a [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md) — kontrakt Modelu C a katalog příznaků rizika (moduly 8 a 9).

Případy nad pomocnými funkcemi výzkumných skriptů (L2 audit, simulátorová stopa, M0, M1, TN12, M2 a M3) karty nemají a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_model_b_m1_baselines.py`

**Zdroj:** `backend/tests/test_model_b_m1_baselines.py`

Serverový výzkumný modul podle docstringu hlídá deterministické srovnávací baseline Modelu B (M1): pravidlo podobné kalkulačce [`calculator_like_dose`](../backend/model-bc-kontrakty.md#symbol-d8fdf585b9acb532), ridge regresi [`fit_ridge`](../backend/model-bc-kontrakty.md#symbol-5acded8b12702c4a) a [`predict_ridge`](../backend/model-bc-kontrakty.md#symbol-e960dd609359555b) a párový blokový bootstrap [`paired_block_bootstrap_improvement`](../backend/model-bc-kontrakty.md#symbol-1b572c92fa1901a3). Případy volají funkce přímo nad syntetickými čísly. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-cef3662362c6b43c) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-1c1e946920b49221"></a>
#### 1. Pravidlo podobné kalkulačce blokuje při hypu a odečítá kauzální IOB

**ID:** `SYMBOL-1c1e946920b49221` · **Funkce:** `19–46` · **Původní název:** `test_calculator_like_rule_has_hypo_block_and_causal_iob_subtraction`

**Příprava:** Tři volání [`calculator_like_dose`](../backend/model-bc-kontrakty.md#symbol-d8fdf585b9acb532) se 30 g sacharidů, sklonem 0, ICR 10 g/U a ISF 2 mmol/l/U: CGM 3,8 mmol/l bez IOB, CGM 7 bez IOB a CGM 7 s kauzálním IOB 1 U.

**Požadovaný assert contract:** Při CGM 3,8 je výsledek přesně 0; výsledek s IOB 1 U je menší než výsledek bez IOB.

**Meze:** Konkrétní hodnoty dávek bez IOB a s IOB test neověřuje, jen jejich pořadí; práh blokace se zde nečte. Výzkumná baseline, ne produkční kalkulačka. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-b9dfb189abe61ef3"></a>
#### 2. Ridge doplní chybějící hodnoty jen z trénovacích dat

**ID:** `SYMBOL-b9dfb189abe61ef3` · **Funkce:** `49–56` · **Původní název:** `test_ridge_imputes_missing_values_from_training_only`

**Příprava:** Matice 4×2 s jedním `NaN` ve druhém sloupci, cíle 1–4; [`fit_ridge`](../backend/model-bc-kontrakty.md#symbol-5acded8b12702c4a) s `l2=0.1` a [`predict_ridge`](../backend/model-bc-kontrakty.md#symbol-e960dd609359555b) pro řádek `[4.0, NaN]`.

**Požadovaný assert contract:** Predikce má tvar `(1,)` a je konečné číslo.

**Meze:** Že se doplňuje právě z trénovacích dat, test přímo nečte; ověřuje jen tvar a konečnost výsledku. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-6e45fd4367543bb6"></a>
#### 3. Blokový bootstrap je párový a deterministický

**ID:** `SYMBOL-6e45fd4367543bb6` · **Funkce:** `59–74` · **Původní název:** `test_block_bootstrap_is_paired_and_deterministic`

**Příprava:** Pozorování 0–3, baseline o 1 výš, kandidát o 0,5 výš, bloky `a`, `a`, `b`, `b`, 200 replikací a seed 7; [`paired_block_bootstrap_improvement`](../backend/model-bc-kontrakty.md#symbol-1b572c92fa1901a3) se volá dvakrát se stejnými argumenty.

**Požadovaný assert contract:** Oba výsledky jsou si rovny, `improvement_pct` je 50,0 a `block_count` 2.

**Meze:** Párovost se ověřuje jen nepřímo přes počet bloků a odhad; intervaly bootstrapu test nečte. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-b-m1-baselines"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_b_m1_baselines.py` · **Umístění:** `1–75` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: regresní testy deterministických baseline M1 Modelu B. Importuje `numpy`, `pytest` a čtyři funkce ze `services.model_b_m1_baselines`.

<a id="symbol-cef3662362c6b43c"></a>
#### `setup_schema`

**ID:** `SYMBOL-cef3662362c6b43c` · **Umístění:** `15–16` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá.

## Modul 2: `test_model_b_macro_prior.py`

**Zdroj:** `backend/tests/test_model_b_macro_prior.py`

Serverový výzkumný modul hlídá výzkumný prior makroživin Modelu B: normalizaci českého názvu jídla [`normalize_meal_name`](../backend/model-b-explorace.md#symbol-5ca7f2b5af63c697), načtení referenčních tabulek [`load_nutrition_references`](../backend/model-b-explorace.md#symbol-673b34361cd7d346) a odhad tuku a bílkovin [`estimate_macros`](../backend/model-b-explorace.md#symbol-01172f4110534e29). Malé tabulky ve formátu oddělovaném svislítkem zapisuje do `tmp_path` helper [`_write_tables`](#symbol-5950d056f52128d5). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-3b168442e9ac7789) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-b21731a644cf0b44"></a>
#### 1. Normalizace českého názvu je deterministická

**ID:** `SYMBOL-b21731a644cf0b44` · **Funkce:** `47–52` · **Původní název:** `test_czech_name_normalization_is_deterministic`

**Příprava:** Dvakrát [`normalize_meal_name`](../backend/model-b-explorace.md#symbol-5ca7f2b5af63c697) se stejným českým názvem kuřecího řízku (s háčky a čárkami).

**Požadovaný assert contract:** Oba výsledky jsou shodné a obsahují podřetězce `chicken` a `schnitzel`.

**Meze:** Úplný tvar normalizovaného textu test neověřuje. Vazba: [CALC-MODEL-B-MACRO-PRIOR](../../medicina/model-b-makroziviny.md).

<a id="symbol-72b32b808631ac9d"></a>
#### 2. Použije se potravina nejvyšší úrovně, komponenta jen pro audit

**ID:** `SYMBOL-72b32b808631ac9d` · **Funkce:** `55–66` · **Původní název:** `test_top_level_food_is_used_and_component_is_audit_only`

**Příprava:** Tabulky z [`_write_tables`](#symbol-5950d056f52128d5) v `tmp_path` a [`load_nutrition_references`](../backend/model-b-explorace.md#symbol-673b34361cd7d346) s potravinami, jídly a komponentami (cesta komponent jako `component_path`).

**Požadovaný assert contract:** Inventář má `source_row_count` 3, `usable_source_row_count` 2 a `component_source_row_count` 1; reference je jedna a jmenuje se `pizza, cheese`.

**Meze:** Řádek se zvláštním `ParentFoodFileID` se nepoužije; proč přesně, test neříká, ověřuje jen počty. Vazba: [CALC-MODEL-B-MACRO-PRIOR](../../medicina/model-b-makroziviny.md).

<a id="symbol-7000c7fec978cf9a"></a>
#### 3. Odhad se škáluje podle nezávislých sacharidů a je opakovatelný

**ID:** `SYMBOL-7000c7fec978cf9a` · **Funkce:** `69–94` · **Původní název:** `test_estimate_scales_from_independent_carbs_and_is_reproducible`

**Příprava:** Tabulky z [`_write_tables`](#symbol-5950d056f52128d5) v `tmp_path` a [`load_nutrition_references`](../backend/model-b-explorace.md#symbol-673b34361cd7d346) s potravinami, jídly a komponentami; dvakrát [`estimate_macros`](../backend/model-b-explorace.md#symbol-01172f4110534e29) pro `Pizza` s osobními sacharidy 50,0 g.

**Požadovaný assert contract:** Oba odhady jsou shodné; `available` je `True`, `scale` 2,0, `fat_g` 21,0 a `protein_g` 17,0.

**Meze:** Hodnoty vycházejí ze dvou syntetických řádků pizzy (25 g sacharidů); medicínská správnost odhadu se neověřuje. Vazba: [CALC-MODEL-B-MACRO-PRIOR](../../medicina/model-b-makroziviny.md).

<a id="symbol-06c12c66c1c4eee9"></a>
#### 4. Nejistý název zůstane bez odhadu

**ID:** `SYMBOL-06c12c66c1c4eee9` · **Funkce:** `97–112` · **Původní název:** `test_uncertain_name_remains_unavailable`

**Příprava:** Tabulky z [`_write_tables`](#symbol-5950d056f52128d5) v `tmp_path` a [`load_nutrition_references`](../backend/model-b-explorace.md#symbol-673b34361cd7d346) s potravinami, jídly a komponentami; [`estimate_macros`](../backend/model-b-explorace.md#symbol-01172f4110534e29) pro nesouvisející název s osobními sacharidy 20,0 g.

**Požadovaný assert contract:** `available` je `False` a `fat_g` i `protein_g` jsou `None`.

**Meze:** Práh shody názvu se zde nečte. Vazba: [CALC-MODEL-B-MACRO-PRIOR](../../medicina/model-b-makroziviny.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-b-macro-prior"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_b_macro_prior.py` · **Umístění:** `1–112` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring modul nemá. Importuje `Path`, `pytest` a tři funkce ze `services.model_b_macro_prior`.

<a id="symbol-3b168442e9ac7789"></a>
#### `setup_schema`

**ID:** `SYMBOL-3b168442e9ac7789` · **Umístění:** `15–18` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá. Docstring: čisté testy makro prioru nepotřebují fixture PostgreSQL.

<a id="symbol-5950d056f52128d5"></a>
#### `_write_tables`

**ID:** `SYMBOL-5950d056f52128d5` · **Umístění:** `21–44` · **Role:** pomocná definice

Vstup: kořenová složka. Zapíše tři textové tabulky v UTF-8 se svislítkem jako oddělovačem: potraviny (dva řádky `pizza, cheese` se 150 a 160 g a 25 g sacharidů a jeden řádek omáčky s rodičem `parent`), komponenty (jeden řádek omáčky) a jídla (dva řádky). Vrátí trojici cest potravin, komponent a jídel. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 2, 3, 4).

## Modul 3: `test_model_b_safety_audit.py`

**Zdroj:** `backend/tests/test_model_b_safety_audit.py`

Serverový výzkumný modul podle docstringu hlídá pomocné funkce bezpečnostního auditu Modelu B: hledání nízkých úseků [`detect_low_runs`](../backend/model-b-explorace.md#symbol-d6a3e326b9d59c53), kauzální IOB z bolusů [`causal_iob_from_boluses`](../backend/model-b-explorace.md#symbol-1aec3e3010f6b62f), okno předchozího bolusu [`has_prior_bolus`](../backend/model-b-explorace.md#symbol-d102b7723003343f) a otisk dne [`_day_fingerprints`](../backend/model-b-l2-audit.md#symbol-ce2b91aedca2f34e) ze skriptu L2 auditu. Časy od 1. 1. 2026 12:00 UTC skládá helper [`_times`](#symbol-0f97d0a70fd0cfce). Čas je v minutách; jednotku glykémie zdroj neuvádí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-33e767d19cfd238c) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-e0e423d2c742c8f0"></a>
#### 1. Najde zmrazenou patnáctiminutovou epizodu L2

**ID:** `SYMBOL-e0e423d2c742c8f0` · **Funkce:** `31–41` · **Původní název:** `test_detects_frozen_fifteen_minute_l2_episode`

**Příprava:** [`detect_low_runs`](../backend/model-b-explorace.md#symbol-d6a3e326b9d59c53) s časy 0, 5, 10, 15 a 20 min a hodnotami 4,5, 2,9, 2,8, 2,7 a 2,6.

**Požadovaný assert contract:** Potvrzená epizoda je jedna, trvá 15,0 min a má 4 body; krátké fragmenty nejsou a `ambiguous_short_fragments` je prázdná n-tice.

**Meze:** Práh L2 a minimální délka se zde nečtou; test dokládá jen tento vstup. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-b43907a3a9cf7163"></a>
#### 2. Mezera přeruší nízký úsek a krátké fragmenty jsou nejednoznačné

**ID:** `SYMBOL-b43907a3a9cf7163` · **Funkce:** `44–53` · **Původní název:** `test_gap_breaks_low_run_and_marks_short_fragments_ambiguous`

**Příprava:** [`detect_low_runs`](../backend/model-b-explorace.md#symbol-d6a3e326b9d59c53) s časy 0, 5, 25 a 30 min (mezera 20 min) a hodnotami 2,9 až 2,6.

**Požadovaný assert contract:** Potvrzená epizoda není; krátké i nejednoznačné fragmenty jsou dva a u obou je `boundary_truncated` pravdivé.

**Meze:** Výchozí maximální mezera se zde nečte. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-1a1706ddb6a5c09b"></a>
#### 3. Nativní patnáctiminutový krok Libre projde při nastavení

**ID:** `SYMBOL-1a1706ddb6a5c09b` · **Funkce:** `56–64` · **Původní název:** `test_libre_native_fifteen_minute_step_is_accepted_when_configured`

**Příprava:** [`detect_low_runs`](../backend/model-b-explorace.md#symbol-d6a3e326b9d59c53) s poli NumPy `datetime64[ns]` pro časy 0 a 15 min, hodnotami 2,9 a 2,8 a `maximum_gap` 16 min.

**Požadovaný assert contract:** Potvrzená epizoda je jedna a trvá 15,0 min.

**Meze:** Ověřuje jen variantu s polem NumPy a výslovnou mezerou. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-5a8cd679c2ec4fd7"></a>
#### 4. Kauzální IOB vynechá bolus v okamžiku kotvy a po ní

**ID:** `SYMBOL-5a8cd679c2ec4fd7` · **Funkce:** `67–75` · **Původní název:** `test_causal_iob_excludes_bolus_at_or_after_anchor`

**Příprava:** [`causal_iob_from_boluses`](../backend/model-b-explorace.md#symbol-1aec3e3010f6b62f) s bolusy 2,0 U 30 min před kotvou, 100,0 U v kotvě a 100,0 U 5 min po ní.

**Požadovaný assert contract:** IOB je větší než 0 a menší než 2,0.

**Meze:** Přesnou hodnotu IOB ani křivku působení test neověřuje; že velké bolusy nevstoupí, plyne jen z horní meze. IOB se zde nehodnotí. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-4080e17defcb44e2"></a>
#### 5. Okno předchozího bolusu je přísně před epizodou

**ID:** `SYMBOL-4080e17defcb44e2` · **Funkce:** `78–83` · **Původní název:** `test_prior_bolus_window_is_strictly_before_episode`

**Příprava:** [`has_prior_bolus`](../backend/model-b-explorace.md#symbol-d102b7723003343f) pro bolus 240 min před kotvou, v kotvě a 241 min před kotvou.

**Požadovaný assert contract:** Bolus 240 min před kotvou se počítá; bolus v kotvě a bolus 241 min před ní ne.

**Meze:** Ověřuje jen tyto tři hranice. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-4fe3c7862f3403b8"></a>
#### 6. Otisk dne pro duplicity převede nanosekundy před zaokrouhlením na den

**ID:** `SYMBOL-4fe3c7862f3403b8` · **Funkce:** `86–107` · **Původní název:** `test_duplicate_day_fingerprint_converts_nanoseconds_before_day_floor`

**Příprava:** Tři časy ve dvou dnech jako `datetime64[ns]` převedené na `int64`, hodnoty 100,0 až 102,0; [`_day_fingerprints`](../backend/model-b-l2-audit.md#symbol-ce2b91aedca2f34e) pro dataset `TEST` a subjekt `subject`.

**Požadovaný assert contract:** Otisky jsou dva a třetí složka původu je postupně `2026-01-01` a `2026-01-02`.

**Meze:** Obsah otisku kromě data test nečte. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-b-safety-audit"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_b_safety_audit.py` · **Umístění:** `1–107` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: regresní testy pomocných funkcí auditu jen pro bezpečnost Modelu B. Importuje `datetime`, `numpy`, `pytest`, `_day_fingerprints` ze `scripts.model_b_l2_safety_audit` a tři funkce ze `services.model_b_safety_audit`. Konstanta `UTC` nemá vlastní identitu.

<a id="symbol-33e767d19cfd238c"></a>
#### `setup_schema`

**ID:** `SYMBOL-33e767d19cfd238c` · **Umístění:** `20–23` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá. Docstring: testy jsou čisté a integrační databázi nesmějí vyžadovat.

<a id="symbol-0f97d0a70fd0cfce"></a>
#### `_times`

**ID:** `SYMBOL-0f97d0a70fd0cfce` · **Umístění:** `26–28` · **Role:** pomocná definice

Vstup: libovolný počet minut. Vrátí seznam časů 1. 1. 2026 12:00 UTC plus dané minuty. Bez vedlejších účinků. Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 1, 2, 3).

## Modul 4: `test_model_b_simulator.py`

**Zdroj:** `backend/tests/test_model_b_simulator.py`

Serverový výzkumný modul podle docstringu hlídá čisté funkce preklinického kontrafaktuálního prostředí Modelu B: rozdělení 30 virtuálních pacientů [`patient_names`](../backend/model-b-timing-simulator.md#symbol-5eba7f59f127be8d) a [`subject_role`](../backend/model-b-timing-simulator.md#symbol-608766dfb5644384), srovnávací pravidlo [`calculator_like_rule_dose`](../backend/model-b-timing-simulator.md), výběr bezpečného faktoru [`choose_safe_oracle_factor`](../backend/model-b-timing-simulator.md#symbol-30e2c8db25c55cbf), blokový bootstrap [`patient_block_bootstrap`](../backend/model-b-timing-simulator.md#symbol-cfaa5a7f6ae395d5), preklinickou bránu [`evaluate_preclinical_gate`](../backend/model-b-timing-simulator.md) a kanonizaci mezipaměti [`_normalise_surface_schema`](../backend/model-b-simulator-track.md#symbol-4651acfecc638aea) ze skriptu simulátorové stopy. Glykémie je zde v mg/dL, čas v minutách. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-9b2d9b0ff5198a0c) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-b70264cbbe00cac4"></a>
#### 1. Zmrazené rozdělení použije 30 pacientů a vyvažuje věkové skupiny

**ID:** `SYMBOL-b70264cbbe00cac4` · **Funkce:** `22–36` · **Původní název:** `test_frozen_split_uses_all_30_patients_and_balances_age_groups`

**Příprava:** Role [`subject_role`](../backend/model-b-timing-simulator.md#symbol-608766dfb5644384) pro jména z [`patient_names`](../backend/model-b-timing-simulator.md#symbol-5eba7f59f127be8d).

**Požadovaný assert contract:** Rolí `train` je 18, `tune` 6 a `confirm` 6; ve skupinách `adolescent`, `adult` a `child` (podle začátku jména) je to vždy 6, 2 a 2.

**Meze:** Že jmen je právě 30, plyne jen ze součtu rolí; konkrétní přiřazení jmen test nečte. Vazba: [CALC-MODEL-B-SIMULATOR](../../medicina/model-b-simulator.md).

<a id="symbol-c98734eb74e87e54"></a>
#### 2. Pravidlo podobné kalkulačce odečte IOB a zmenší korekci při poklesu

**ID:** `SYMBOL-c98734eb74e87e54` · **Funkce:** `39–58` · **Původní název:** `test_calculator_like_rule_subtracts_iob_and_scales_falling_correction`

**Příprava:** [`calculator_like_rule_dose`](../backend/model-b-timing-simulator.md) se 60 g sacharidů, CGM 180 mg/dL, ICR 10 g/U a ISF 40 mg/dL/U: stabilně bez IOB a při sklonu −0,1 mmol/l/min s IOB 2 U.

**Požadovaný assert contract:** Stabilní výsledek je přesně 7,8; výsledek při poklesu s IOB je menší.

**Meze:** Výpočet dávky se zde nehodnotí; výzkumné pravidlo, ne produkční kalkulačka. Hodnotu při poklesu test neověřuje, jen pořadí. Vazba: [CALC-MODEL-B-SIMULATOR](../../medicina/model-b-simulator.md).

<a id="symbol-8aac09bb088526c0"></a>
#### 3. Orákulum nevymění hypo za vyšší TIR, pokud existuje bezpečná volba

**ID:** `SYMBOL-8aac09bb088526c0` · **Funkce:** `61–84` · **Původní název:** `test_oracle_never_trades_hypo_for_higher_tir_when_safe_action_exists`

**Příprava:** Kandidáti pro faktory z `POLICY_FACTORS` s TIR 70 % bez hypa a minimem 4,5 mmol/l; faktor 1,5 má TIR 100 % s hypem L1 a minimem 3,5, faktor 1,15 TIR 80 % bez hypa a minimem 4,2.

**Požadovaný assert contract:** [`choose_safe_oracle_factor`](../backend/model-b-timing-simulator.md#symbol-30e2c8db25c55cbf) vrátí 1,15.

**Meze:** Ověřuje jeden scénář; slovo „nikdy“ v názvu je záměr autora. Že 1,5 a 1,15 patří do `POLICY_FACTORS`, test nekontroluje. Vazba: [CALC-MODEL-B-SIMULATOR](../../medicina/model-b-simulator.md).

<a id="symbol-1f1f5e632dbc8d6f"></a>
#### 4. Bootstrap po blocích pacientů je deterministický, ne po řádcích

**ID:** `SYMBOL-1f1f5e632dbc8d6f` · **Funkce:** `87–109` · **Původní název:** `test_patient_block_bootstrap_is_deterministic_and_not_row_bootstrap`

**Příprava:** Tři řádky (pacient `a` s rozdíly 1,0 a 3,0, pacient `b` s 5,0); [`patient_block_bootstrap`](../backend/model-b-timing-simulator.md#symbol-cfaa5a7f6ae395d5) se seedem 7 a 200 replikacemi pro řádky a pro jejich obrácené pořadí.

**Požadovaný assert contract:** Oba výsledky jsou shodné, `estimate` je 3,5 a `subject_block_count` 2.

**Meze:** Odhad 3,5 odpovídá průměru průměrů pacientů (2,0 a 5,0), ne průměru řádků (3,0); intervaly test nečte. Vazba: [CALC-MODEL-B-SIMULATOR](../../medicina/model-b-simulator.md).

<a id="symbol-374a1e1a3f065804"></a>
#### 5. Brána neschválí zisk výsledku při horším hypu

**ID:** `SYMBOL-374a1e1a3f065804` · **Funkce:** `112–125` · **Původní název:** `test_gate_never_approves_outcome_gain_with_worse_hypo`

**Příprava:** [`evaluate_preclinical_gate`](../backend/model-b-timing-simulator.md) s dolní mezí TIR 5,0, horní mezí L1 2,0, horní mezí L2 0,0, 6 potvrzovacími subjekty, 24 epizodami a 12 stresovými epizodami L2.

**Požadovaný assert contract:** `passed` je nepravdivé, kontrola `l1_risk_upper_95_no_more_than_plus_1pp` nepravdivá a `serving_approved` i `clinical_evidence` jsou `False`.

**Meze:** Ostatní kontroly brány test nečte. Vazba: [CALC-MODEL-B-SIMULATOR](../../medicina/model-b-simulator.md).

<a id="symbol-0a85ead807ab6124"></a>
#### 6. Obnovitelná mezipaměť kanonizuje terminální řádky bez skryté glykémie

**ID:** `SYMBOL-0a85ead807ab6124` · **Funkce:** `128–151` · **Původní název:** `test_resumable_cache_canonicalises_terminal_rows_without_latent_bg`

**Příprava:** Payload se dvěma kontrafaktuály `4.00` (terminální, L2, směr `low`, 8,2 mg/dL) a `0.50` (terminální, směr `high`, 601,0 mg/dL); [`_normalise_surface_schema`](../backend/model-b-simulator-track.md#symbol-4651acfecc638aea).

**Požadovaný assert contract:** Směry `low` a `high` zůstanou a `terminal_bg_mgdl` je u obou `None`.

**Meze:** Ostatní pole po normalizaci test nečte. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-b-simulator"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_b_simulator.py` · **Umístění:** `1–151` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čisté testy preklinického kontrafaktuálního prostředí Modelu B. Importuje `pytest`, `_normalise_surface_schema` ze `scripts.model_b_simulator_track` a ze `services.model_b_simulator` konstantu `POLICY_FACTORS` a šest funkcí.

<a id="symbol-9b2d9b0ff5198a0c"></a>
#### `setup_schema`

**ID:** `SYMBOL-9b2d9b0ff5198a0c` · **Umístění:** `18–19` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá.

## Modul 5: `test_model_b_timing.py`

**Zdroj:** `backend/tests/test_model_b_timing.py`

Serverový výzkumný modul hlídá časování bolusu vůči jídlu v Modelu B: zmrazenou specifikaci `docs/MODEL-B-TIMING-FROZEN-SPEC.json` a pásma [`timing_band`](../backend/model-b-timing-simulator.md), párování veřejných dat [`build_subject_timing_episodes`](../backend/model-b-timing-simulator.md#symbol-2123fee6e1b15cff) a párová srovnání [`within_subject_band_difference`](../backend/model-b-timing-simulator.md) a [`patient_paired_timing_difference`](../backend/model-b-timing-simulator.md#symbol-67cbc3f76a30b95e). Časovou mřížku po 5 min se CGM 108 mg/dL skládá helper [`_grid`](#symbol-96daea1955a79c76). Konstanty `REPO_ROOT` a `MINUTE_NS` nemají vlastní identitu. Docstring modul nemá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-f83629979a62a62c) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-687fffcb2176f059"></a>
#### 1. Otisk zmrazené specifikace a pásma se znaménkem

**ID:** `SYMBOL-687fffcb2176f059` · **Funkce:** `42–52` · **Původní název:** `test_frozen_spec_hash_and_signed_band_definition`

**Příprava:** Čte bajty `docs/MODEL-B-TIMING-FROZEN-SPEC.json` z kořene repozitáře; volá [`timing_band`](../backend/model-b-timing-simulator.md) pro −30, −15, 0, 15 a 20 min.

**Požadovaný assert contract:** `FROZEN_SPEC_SHA256` se rovná `sha256:` plus SHA-256 souboru; ve specifikaci je `freeze_status.frozen_before_public_outcome_scan` pravdivé; pásma jsou `pre_more_than_15m`, `pre_0_to_15m`, dvakrát `REFERENCE_TIMING_BAND` (0 a 15 min) a `post_more_than_15m`.

**Meze:** Čte skutečný soubor z repozitáře (při běhu); obsah specifikace se zde nečetl. Hodnota `REFERENCE_TIMING_BAND` se nečte. Vazba: [CALC-MODEL-B-TIMING](../../medicina/model-b-timing.md).

<a id="symbol-6fc880b1c8be4c89"></a>
#### 2. Párování veřejných dat sestaví čistou epizodu s předstihovým bolusem

**ID:** `SYMBOL-6fc880b1c8be4c89` · **Funkce:** `55–75` · **Původní název:** `test_public_pairing_builds_clean_prebolus_episode`

**Příprava:** Mřížka [`_grid`](#symbol-96daea1955a79c76) na 360 min; jídlo 40 g na pozici 12 (60 min), bolusy 1,0 U o 15 min a 2,5 U o 10 min dříve; [`build_subject_timing_episodes`](../backend/model-b-timing-simulator.md#symbol-2123fee6e1b15cff) pro `subject-1`.

**Požadovaný assert contract:** Epizoda je jedna: časování −10,0 min, dávka 2,5 U, pásmo `pre_0_to_15m`, TIR po jídle 100,0 %, bez hypa L1 a 37 bodů výsledku.

**Meze:** Proč se počítá jen pozdější bolus, test neříká; ověřuje jen výsledek. Vazba: [CALC-MODEL-B-TIMING](../../medicina/model-b-timing.md).

<a id="symbol-6e7f49137647b8f9"></a>
#### 3. Pozdější sacharidy matou i pod minimem jídla

**ID:** `SYMBOL-6e7f49137647b8f9` · **Funkce:** `78–91` · **Původní název:** `test_any_later_carb_cluster_confounds_even_when_below_meal_minimum`

**Příprava:** Mřížka [`_grid`](#symbol-96daea1955a79c76); jídlo 40 g a bolus 2,0 U na pozici 12, dalších 5 g na pozici 36 (o 120 min později).

**Požadovaný assert contract:** Epizody nejsou a `next_meal_confounder_count` je 1.

**Meze:** Minimum jídla se zde nečte; ověřuje jen 5 g. Vazba: [CALC-MODEL-B-TIMING](../../medicina/model-b-timing.md).

<a id="symbol-72ec93ef130a293d"></a>
#### 4. Bootstrapy po subjektech a po pacientech jsou párové a deterministické

**ID:** `SYMBOL-72ec93ef130a293d` · **Funkce:** `94–151` · **Původní název:** `test_subject_and_patient_block_bootstraps_are_paired_and_deterministic`

**Příprava:** 25 subjektů s veřejnými řádky v pásmu `pre_more_than_15m` (TIR 80 % plus index/100) a v referenčním pásmu (70 % plus index/100) a simulátorové řádky dvou scénářů na subjekt s časováním −30 (TIR 82 %) a 0 min (72 %).

**Požadovaný assert contract:** Dvakrát [`within_subject_band_difference`](../backend/model-b-timing-simulator.md) dá shodný výsledek s odhadem 10,0 a 25 párovými subjekty; [`patient_paired_timing_difference`](../backend/model-b-timing-simulator.md#symbol-67cbc3f76a30b95e) pro −30 min dá odhad 10,0 a 25 bloků pacientů.

**Meze:** Intervaly bootstrapu test nečte; deterministickost se ověřuje jen u prvního srovnání. Vazba: [CALC-MODEL-B-TIMING](../../medicina/model-b-timing.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-b-timing"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_b_timing.py` · **Umístění:** `1–151` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `datetime`, `hashlib`, `json`, `Path`, `numpy`, `pytest` a ze `services.model_b_timing` dvě konstanty a čtyři funkce.

<a id="symbol-f83629979a62a62c"></a>
#### `setup_schema`

**ID:** `SYMBOL-f83629979a62a62c` · **Umístění:** `26–27` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá.

<a id="symbol-96daea1955a79c76"></a>
#### `_grid`

**ID:** `SYMBOL-96daea1955a79c76` · **Umístění:** `30–39` · **Role:** pomocná definice

Vstup: délka v minutách (výchozí 360). Vrátí čtyři pole: časy v ns od 20. 7. 2026 00:00 UTC po 5 min včetně konce, CGM 108,0 mg/dL a nulové sacharidy a bolusy stejné délky. Podle výskytu jména ve zdroji ho používají 2 ze 4 případů modulu (č. 2, 3).

## Modul 6: `test_model_b_v2_analysis.py`

**Zdroj:** `backend/tests/test_model_b_v2_analysis.py`

Serverový výzkumný modul podle docstringu hlídá přípravu Modelu B v2 jen pro vývoj: varianty výsledkového okna [`evaluate_variant`](../backend/model-b-explorace.md#symbol-90454a4f300ed04d) (zmrazené, zkrácené, segmentované, s příznakem matoucího jídla a s tolerancí pozdního bolusu) a volitelný kontext z nositelných zařízení a Oury [`context_at`](../backend/model-b-kontext.md#symbol-1f5ced6023e6942f) a [`load_optional_context_export`](../backend/model-b-kontext.md#symbol-82082b767b5b1375). Syntetického subjekta s jedním jídlem sestaví [`_fixture`](#symbol-29f3fff40bafca6a), variantu vyhodnotí [`_variant`](#symbol-d62f1db4c8dbefd1). Čas je v minutách; jednotku CGM zdroj neuvádí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-f86cb54e9864e522) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-37708b4e5744d933"></a>
#### 1. Zkrácený a segmentovaný pohled zachrání epizodu bez změny zmrazeného

**ID:** `SYMBOL-37708b4e5744d933` · **Funkce:** `112–124` · **Původní název:** `test_short_and_segmented_views_rescue_without_changing_frozen_view`

**Příprava:** Helper [`_variant`](#symbol-d62f1db4c8dbefd1) (jídlo 1. 1. 2026 12:00 UTC, 40 g, dávka 4,0 U) s dalším jídlem po 150 min pro varianty `frozen_60_240`, `short_60_120` a `segmented_first_confounder_min60`.

**Požadovaný assert contract:** Zmrazená varianta není přijata k exploraci; zkrácená ano s efektivním oknem 60,0 min; segmentovaná ano s 90,0 min.

**Meze:** Důvod odmítnutí zmrazené varianty test nečte. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-f03aec5f4f78c9b4"></a>
#### 2. Segment se odmítne, když první matoucí jídlo nechá méně než 60 minut

**ID:** `SYMBOL-f03aec5f4f78c9b4` · **Funkce:** `127–134` · **Původní název:** `test_segment_rejects_when_first_confounder_leaves_under_60_minutes`

**Příprava:** Helper [`_variant`](#symbol-d62f1db4c8dbefd1) (jídlo 1. 1. 2026 12:00 UTC, 40 g, dávka 4,0 U) s dalším jídlem po 100 min pro `segmented_first_confounder_min60`.

**Požadovaný assert contract:** Varianta není přijata a `acceptance_reason` je `segment_below_minimum_60m`.

**Meze:** Ověřuje jen 100 min. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-4f43fb02396d0edf"></a>
#### 3. Příznak budoucího matoucího jídla není tichý příznak v okamžiku rozhodnutí

**ID:** `SYMBOL-4f43fb02396d0edf` · **Funkce:** `137–145` · **Původní název:** `test_future_confounder_flag_is_never_silent_decision_time_feature`

**Příprava:** Helper [`_variant`](#symbol-d62f1db4c8dbefd1) (jídlo 1. 1. 2026 12:00 UTC, 40 g, dávka 4,0 U) s dalším jídlem po 90 min pro `confounder_adjustment_feature_60_120`.

**Požadovaný assert contract:** Varianta je přijata, `future_information_feature` je pravdivé a `acceptance_reason` obsahuje `retrospective_adjustment_only`.

**Meze:** Že se příznak nedostane do modelu, test přímo neověřuje; slovo „nikdy“ v názvu je záměr autora. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-aa13ea92e90d0e27"></a>
#### 4. Tolerance vyžaduje pozdní malý bolus

**ID:** `SYMBOL-aa13ea92e90d0e27` · **Funkce:** `148–153` · **Původní název:** `test_grace_requires_late_small_bolus`

**Příprava:** Helper [`_variant`](#symbol-d62f1db4c8dbefd1) (jídlo 1. 1. 2026 12:00 UTC, 40 g, dávka 4,0 U) pro `grace_tail30_small_bolus1u` s pozdějším bolusem 0,5 U po 220 a po 180 min.

**Požadovaný assert contract:** Při 220 min je varianta přijata, při 180 min ne.

**Meze:** Ověřuje jen velikost 0,5 U a tyto dva časy. Vazba: [CALC-MODEL-B-SAFETY-V2](../../medicina/model-b-explorace.md).

<a id="symbol-afa9b473087d8014"></a>
#### 5. Kontext je volitelný a ignoruje budoucí nebo pozdě dostupné řádky

**ID:** `SYMBOL-afa9b473087d8014` · **Funkce:** `156–220` · **Původní název:** `test_context_is_optional_and_ignores_future_or_late_available_rows`

**Příprava:** [`ContextBundle`](../backend/model-b-kontext.md#symbol-7ba014204195c2a6) se třemi záznamy [`ContextObservation`](../backend/model-b-kontext.md#symbol-5367bf17e66d18bb) z Garminu (10 min před okamžikem a dostupný 9 min před ním; 1 min před a dostupný 1 min po; 1 min po), nocí [`NightlyContext`](../backend/model-b-kontext.md#symbol-669fd92c21a107ca) (konec 4 h před, dostupná 3 h před, spánek 28 800 s, HRV 42) a připraveností [`ReadinessContext`](../backend/model-b-kontext.md#symbol-96afccb6cebff0fa); [`context_at`](../backend/model-b-kontext.md#symbol-1f5ced6023e6942f) v UTC.

**Požadovaný assert contract:** Poslední tep je 80,0 a stres 40,0 (z prvního záznamu); spánek předchozí noci 8,0 h a HRV 42,0; `readiness_score` je dostupné; `steps_rate_30m_per_min` je `NaN`; délka `model_vector()` se rovná délce `CONTEXT_FEATURE_NAMES`.

**Meze:** Proč je rychlost kroků `NaN`, test neříká; ověřuje jen výsledek. Vazba: [CALC-MODEL-B-CONTEXT](../../medicina/model-b-kontext.md).

<a id="symbol-b28425832a0c7ad8"></a>
#### 6. Prázdný kontext vrátí NaN bez odmítnutí akce

**ID:** `SYMBOL-b28425832a0c7ad8` · **Funkce:** `223–233` · **Původní název:** `test_empty_context_returns_nan_without_rejecting_action`

**Příprava:** [`context_at`](../backend/model-b-kontext.md#symbol-1f5ced6023e6942f) nad prázdným [`ContextBundle`](../backend/model-b-kontext.md#symbol-7ba014204195c2a6).

**Požadovaný assert contract:** Žádný příznak není dostupný a hodnoty `model_vector()` jsou samé `NaN`.

**Meze:** Že akce není odmítnuta, plyne jen z toho, že volání neselže. Vazba: [CALC-MODEL-B-CONTEXT](../../medicina/model-b-kontext.md).

<a id="symbol-d77a573bf15c6c6b"></a>
#### 7. Stará noc a připravenost se berou jako chybějící

**ID:** `SYMBOL-d77a573bf15c6c6b` · **Funkce:** `236–276` · **Původní název:** `test_stale_nightly_and_readiness_context_is_missing`

**Příprava:** Okamžik 4. 1. 2026 12:00 UTC; noc [`NightlyContext`](../backend/model-b-kontext.md#symbol-669fd92c21a107ca) i připravenost [`ReadinessContext`](../backend/model-b-kontext.md#symbol-96afccb6cebff0fa) (místní datum 1. 1.) dostupné 3 dny předem.

**Požadovaný assert contract:** Skóre a délka spánku, HRV, `readiness_score` a `readiness_hrv_balance` nejsou dostupné.

**Meze:** Hranice stáří se zde nečte; ověřuje jen 3 dny. Vazba: [CALC-MODEL-B-CONTEXT](../../medicina/model-b-kontext.md).

<a id="symbol-7562ac9106d57812"></a>
#### 8. Štítky stavu Oury se mapují na jednoho poskytovatele

**ID:** `SYMBOL-7562ac9106d57812` · **Funkce:** `279–300` · **Původní název:** `test_oura_state_labels_are_mapped_to_one_provider`

**Příprava:** Soubor `model_b_oura_heartrate.csv` v `tmp_path` se dvěma tepy (70 se štítkem `awake` a 80 se štítkem `rest`); [`load_optional_context_export`](../backend/model-b-kontext.md#symbol-82082b767b5b1375) a [`context_at`](../backend/model-b-kontext.md#symbol-1f5ced6023e6942f) ve 12:00 UTC.

**Požadovaný assert contract:** Zdroj realtime záznamů je jen `oura`; průměrný tep za 30 min je 75,0 a trend tepu za 60 min je dostupný.

**Meze:** Ověřuje jen soubor tepu. Vazba: [CALC-MODEL-B-CONTEXT](../../medicina/model-b-kontext.md).

<a id="symbol-2866af5290fa6d5a"></a>
#### 9. Zpětné načtení denních dat Oury bere fyzický konec noci, ne čas zápisu do DB

**ID:** `SYMBOL-2866af5290fa6d5a` · **Funkce:** `303–365` · **Původní název:** `test_oura_daily_backfill_uses_physical_night_completion_not_db_created_at`

**Příprava:** Soubory `model_b_oura_daily_sleep.csv` (14. 4. 2026, konec spánku 03:20:25 UTC, zapsáno 3. 7. 2026, skóre 72, 28 800 s, HRV 31) a `model_b_oura_daily_readiness.csv` (skóre 68) v `tmp_path`; [`context_at`](../backend/model-b-kontext.md#symbol-1f5ced6023e6942f) 14. 4. 12:00 UTC v zóně Europe/Prague.

**Požadovaný assert contract:** Skóre spánku 72,0, HRV 31,0 a připravenost 68,0; původ skóre spánku má základ `physical_period_end`, dostupnost `2026-04-14T03:20:25Z` a čas načtení `2026-07-03T14:43:36Z`; připravenost má základ `matched_sleep_period_end`; diagnostika spojení `oura_daily_sleep` má jeden zápis o více než 36 h po konci, jedno místní datum a nula duplicit.

**Meze:** Ověřuje jeden den; pravidlo 36 h se zde nečte. Vazba: [CALC-MODEL-B-CONTEXT](../../medicina/model-b-kontext.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-b-v2-analysis"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_b_v2_analysis.py` · **Umístění:** `1–365` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čisté regresní testy přípravy Modelu B v2 jen pro vývoj. Importuje `datetime`, `math`, `pytest`, [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4) a [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24), ze `services.model_b_context` konstantu `CONTEXT_FEATURE_NAMES` a šest symbolů, [`ModelBContractConfig`](../backend/model-bc-kontrakty.md#symbol-22a8956cff8d7fe5) a [`ObservedMealAction`](../backend/model-bc-kontrakty.md#symbol-c206c7fd89ec1e55), [`evaluate_variant`](../backend/model-b-explorace.md#symbol-90454a4f300ed04d) a [`CoverageInterval`](../backend/model-a-data.md#symbol-54e732197fb09685), [`InsulinEvent`](../backend/model-a-data.md#symbol-60154583fc6df4d7) a [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5). Konstanta `UTC` nemá vlastní identitu.

<a id="symbol-f86cb54e9864e522"></a>
#### `setup_schema`

**ID:** `SYMBOL-f86cb54e9864e522` · **Umístění:** `27–30` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá. Docstring: testy jsou čisté a integrační databázi nesmějí vyžadovat.

<a id="symbol-29f3fff40bafca6a"></a>
#### `_fixture`

**ID:** `SYMBOL-29f3fff40bafca6a` · **Umístění:** `33–93` · **Role:** pomocná definice

Vstup: nepovinná minuta pozdějšího bolusu. Sestaví syntetického subjekta [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) (dataset `synthetic`, zóna UTC) s CGM 6,0 po 5 min od −300 do 240 min kolem jídla 1. 1. 2026 12:00 UTC ([`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24), zdroj `dexcom`), bolusem 1,0 U 60 min před jídlem, případným pozdějším bolusem 0,5 U a pokrytím inzulinem [`CoverageInterval`](../backend/model-a-data.md#symbol-54e732197fb09685) přes celé okno; akci [`ObservedMealAction`](../backend/model-bc-kontrakty.md#symbol-c206c7fd89ec1e55) se 40 g a 4,0 U v čase jídla; kontrakt [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4) a slovník čtení podle `session_id`. Vrátí subjekta, akci, kontrakt a relace. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nevolá přímo; používá ho helper [`_variant`](#symbol-d62f1db4c8dbefd1).

<a id="symbol-d62f1db4c8dbefd1"></a>
#### `_variant`

**ID:** `SYMBOL-d62f1db4c8dbefd1` · **Umístění:** `96–109` · **Role:** pomocná definice

Vstupy: jméno varianty, nepovinná minuta dalšího jídla a nepovinná minuta pozdějšího bolusu. Sestaví data přes [`_fixture`](#symbol-29f3fff40bafca6a), doplní případné další jídlo a vrátí výsledek [`evaluate_variant`](../backend/model-b-explorace.md#symbol-90454a4f300ed04d) s výchozí konfigurací [`ModelBContractConfig`](../backend/model-bc-kontrakty.md#symbol-22a8956cff8d7fe5). Podle výskytu jména ve zdroji ho používají 4 z 9 případů modulu (č. 1, 2, 3, 4).

## Modul 7: `test_model_b_v6_2026_09_2x.py`

**Zdroj:** `backend/tests/test_model_b_v6_2026_09_2x.py`

Serverový výzkumný modul V6-B (26. 9. 2026) hlídá šest oprav výzkumných skriptů Modelu B: RS01 rozpor dvou senzorů v L2 auditu ([`_personal_source_conflict`](../backend/model-b-l2-audit.md#symbol-ab0080ab4f995757), [`_audit_personal`](../backend/model-b-l2-audit.md#symbol-56d08903fc48c73a)), RS02 směr a podporu ve verdiktu časování [`_overall_verdict`](../backend/model-b-timing-track.md#symbol-3886de8b1596a291), RS09 bránu M1 před fitem ([`_current_support`](../backend/model-b-m1.md#symbol-d224523a4f8037ad), [`_gate`](../backend/model-b-m1.md#symbol-24375bc96063a1be), [`_require_current_support`](../backend/model-b-m1.md#symbol-e1b3fb5f3fac3b54)), RS10 deduplikaci jídel v [`_analyze`](../backend/model-b-nove-kohorty.md#symbol-37c6a7ef8a85cfdb), RS11 zamčené rozdělení dat ([`_freeze_personal_split`](../backend/model-b-m0.md#symbol-c7406ad1f9e0310d), [`_read_prior_split`](../backend/model-b-m0.md#symbol-a099d74c60cb33d7), [`freeze_subject_split`](../backend/model-b-data.md#symbol-eb6593dd35926213)) a RS12 `NaN` v bazálu a bolusu ([`_float_or_none`](../backend/model-b-data.md#symbol-53b3ba76e7685b89), [`_strict_azt1d_insulin_subject`](../backend/model-b-data.md#symbol-3f84d502c4e86fa7), [`causal_iob_at`](../backend/model-bc-kontrakty.md#symbol-62f323daa226d6cd)). Docstring uvádí, že jde jen o offline výzkumné skripty, které nemění návrh dávky, alarmy ani doporučení, a že data jsou syntetická; dále značku DK7 „dnes spadne, po opravě projde“. Skripty se importují jako moduly `l2`, `m0`, `m1`, `timing`, `three_phase` a `tn12`; náhrady jejich funkcí jsou lambdy v tabulce vnořených funkcí. Konstanty `UTC`, `REPO_ROOT`, `T0`, `HOLDOUT` a `AT` nemají vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` modul nemá, takže se při běhu se conftestem uplatní automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-02e198777a924a07"></a>
#### 1. RS01: druhý senzor v normálu je rozpor, ne čisté hypo

**ID:** `SYMBOL-02e198777a924a07` · **Funkce:** `123–135` · **Původní název:** `test_rs01_druhy_senzor_v_normalu_je_rozpor_ne_cista_hypo`

**Příprava:** Čtení [`_two_sensor_readings`](#symbol-45c43c1fe2a83b81) (Dexcom 2,5, Libre 6,0 mmol/l souběžně), atrapa kontraktu s těmito čteními a epizoda s rodinou zdrojů jen `dexcom` od `T0` do `T0` plus 20 min; [`_personal_source_conflict`](../backend/model-b-l2-audit.md#symbol-ab0080ab4f995757).

**Požadovaný assert contract:** Rozpor je `True` a rozdíl přibližně 3,5.

**Meze:** Ověřuje jednu epizodu. Docstring uvádí stav před opravou (`False`, `None`); assert contract požaduje opak. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

<a id="symbol-0727f8542c1ac83a"></a>
#### 2. RS01: jeden senzor zůstává neznámo

**ID:** `SYMBOL-0727f8542c1ac83a` · **Funkce:** `138–141` · **Původní název:** `test_rs01_jeden_senzor_zustava_neznamo`

**Příprava:** Jen čtení Dexcomu z [`_two_sensor_readings`](#symbol-45c43c1fe2a83b81) a stejná epizoda; [`_personal_source_conflict`](../backend/model-b-l2-audit.md#symbol-ab0080ab4f995757).

**Požadovaný assert contract:** Výsledek je `(False, None)`.

**Meze:** Ověřuje jen chybějící druhý zdroj. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

<a id="symbol-093238e4e56a5ee0"></a>
#### 3. RS01: audit vyřadí kandidáta a počítá neznámo

**ID:** `SYMBOL-093238e4e56a5ee0` · **Funkce:** `144–161` · **Původní název:** `test_rs01_audit_vyradi_kandidata_a_pocita_neznamo`

**Příprava:** Třikrát [`_audit_synthetic`](#symbol-5bed58a66d6ff96f) (atrapy a náhrady funkcí skriptu přes `monkeypatch`): Dexcom 2,5 a Libre 6,0, oba nízko 1,5 a 2,9 a jen Dexcom.

**Požadovaný assert contract:** V prvním běhu má první epizoda rodiny `["dexcom"]`, aktivní IOB nad 0,1 U, rozpor nad 1 mmol/l a není kandidátem bezpečnostní brány; neznámých rozdílů je 0. Při 1,5 a 2,9 je rozpor stále `True`. Jen s Dexcomem je `maximum_concurrent_source_delta_mmol` `None` a neznámý rozdíl má 1 epizoda.

**Meze:** Výpočet IOB se zde nehodnotí; komentáře v testu odpovídají kódu. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

<a id="symbol-deeb649da9ea4255"></a>
#### 4. RS02: pozdní kontrast nepodpoří předstihový bolus

**ID:** `SYMBOL-deeb649da9ea4255` · **Funkce:** `199–206` · **Původní název:** `test_rs02_pozdni_kontrast_nepodpori_predstihovy_bolus`

**Příprava:** Souhrny [`_timing_fixture`](#symbol-033764a0586f8a5e) s `early_supported=False`; [`_overall_verdict`](../backend/model-b-timing-track.md#symbol-3886de8b1596a291).

**Požadovaný assert contract:** Stav je `TIMING_EFFECT_INCONCLUSIVE` a `supported_mapped_direction` je `{"early_prebolus": False, "near_prebolus": False}`.

**Meze:** Ověřuje jednu kombinaci souhrnů. Vazba: [CALC-MODEL-B-TIMING](../../medicina/model-b-timing.md).

<a id="symbol-a7a9f4aa79798583"></a>
#### 5. RS02: podpořený časný kontrast je podpořený směr

**ID:** `SYMBOL-a7a9f4aa79798583` · **Funkce:** `209–216` · **Původní název:** `test_rs02_podporeny_casny_kontrast_je_supported`

**Příprava:** Souhrny [`_timing_fixture`](#symbol-033764a0586f8a5e) s `early_supported=True`; [`_overall_verdict`](../backend/model-b-timing-track.md#symbol-3886de8b1596a291).

**Požadovaný assert contract:** Stav je `TIMING_EFFECT_DIRECTION_SUPPORTED_BUT_NOT_POPULATION_CONFIRMED`, `model_b_v2_timing_feature_recommended` i `serving_approved` jsou `False`.

**Meze:** Ověřuje jednu kombinaci souhrnů. Vazba: [CALC-MODEL-B-TIMING](../../medicina/model-b-timing.md).

<a id="symbol-18a3102294ecc032"></a>
#### 6. RS09: dvě osoby neodemknou M1 ani s 300 příklady

**ID:** `SYMBOL-18a3102294ecc032` · **Funkce:** `249–264` · **Původní název:** `test_rs09_dve_osoby_neodemknou_m1_ani_s_300_priklady`

**Příprava:** Veřejné varianty [`_variant`](#symbol-655403f69ea6fcff) pro 2 osoby po 150 příkladech a jedna nepřijatá varianta osoby 99; osobní prázdné.

**Požadovaný assert contract:** [`_current_support`](../backend/model-b-m1.md#symbol-d224523a4f8037ad) má 300 přijatých příkladů a 2 veřejné subjekty; [`_gate`](../backend/model-b-m1.md#symbol-24375bc96063a1be) má kontrolu `public_development_subjects_at_least_15` nepravdivou a verdikt `NO_GO_MODEL_B_M1`; [`_require_current_support`](../backend/model-b-m1.md#symbol-e1b3fb5f3fac3b54) vyhodí `RuntimeError` s textem `before fitting`.

**Meze:** Docstring zmiňuje i 300 bloků; počet bloků test nečte. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-de3f8def5fc0ccf4"></a>
#### 7. RS09: patnáct osob a 300 příkladů je GO

**ID:** `SYMBOL-de3f8def5fc0ccf4` · **Funkce:** `267–274` · **Původní název:** `test_rs09_patnact_osob_a_300_prikladu_je_go`

**Příprava:** Veřejné varianty [`_variant`](#symbol-655403f69ea6fcff) pro 15 osob po 20 příkladech; [`_require_current_support`](../backend/model-b-m1.md#symbol-e1b3fb5f3fac3b54).

**Požadovaný assert contract:** Verdikt je `GO_MODEL_B_M1` a veřejných subjektů je 15.

**Meze:** Ostatní kontroly brány test nečte. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-fd748e5beadee3c5"></a>
#### 8. RS09: hlavní funkce nebere bránu ze staré zprávy F1

**ID:** `SYMBOL-fd748e5beadee3c5` · **Funkce:** `277–283` · **Původní název:** `test_rs09_main_nebere_branu_ze_stare_f1_zpravy`

**Příprava:** Text zdroje [`main`](../backend/model-b-m1.md#symbol-0a44679f0036334e) přes `inspect.getsource`.

**Požadovaný assert contract:** Text neobsahuje `_gate(f1_artifact` ani `f1_artifact["variants"]` a `_require_current_support` je v něm dřív než `_public_predictions(`.

**Meze:** Textová kontrola zdroje, ne běh; pořadí v textu nemusí odpovídat pořadí volání. Vazba: bez CALC karty (případ kontroluje zmrazenou specifikaci, otisk nebo text zdroje, ne výpočet).

<a id="symbol-0913f209bc7b552a"></a>
#### 9. RS10: osmdesát jídel zapsaných čtyřikrát zůstane osmdesát

**ID:** `SYMBOL-0913f209bc7b552a` · **Funkce:** `327–332` · **Původní název:** `test_rs10_osmdesat_jidel_ctyrikrat_zapsanych_zustane_osmdesat`

**Příprava:** [`_tn12_fixture`](#symbol-7ad2c4a6cf9c7e31) se čtyřmi kopiemi řádků jídel (20 osob po 4 jídlech).

**Požadovaný assert contract:** Čistých nezávislých trojic je 80, M1 není odemčené, verdikt je `STOP_AT_M0_NO_M1_M2_PROMOTION` a důvod `duplicate_meal_rows` má 240 řádků.

**Meze:** Popisné statistiky jsou nahrazené atrapou (komentář v helperu). Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

<a id="symbol-3936f50d01ef2cf9"></a>
#### 10. RS10: unikátní vstup beze změny

**ID:** `SYMBOL-3936f50d01ef2cf9` · **Funkce:** `335–339` · **Původní název:** `test_rs10_unikatni_vstup_beze_zmeny`

**Příprava:** [`_tn12_fixture`](#symbol-7ad2c4a6cf9c7e31) s jednou kopií.

**Požadovaný assert contract:** Čistých trojic je 80, fyzických kladných bolusů 80 a důvod `duplicate_meal_rows` mezi vyřazeními není.

**Meze:** Ověřuje jen tento vstup. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

<a id="symbol-35f5407385767450"></a>
#### 11. RS10: stejný čas s různým obsahem se vyřadí

**ID:** `SYMBOL-35f5407385767450` · **Funkce:** `342–359` · **Původní název:** `test_rs10_stejny_cas_ruzny_obsah_se_vyradi`

**Příprava:** Vlastní tabulky: dvě jídla osoby `s` ve stejném čase s 50 a 20 g sacharidů a jeden bolus 4 U; CGM dva dny po 5 min s hodnotou 110; čtyři náhrady funkcí [`_load_cgm`](../backend/model-b-nove-kohorty.md#symbol-241ba114d5d3aed2), [`_read_pipe`](../backend/model-b-nove-kohorty.md#symbol-47017667ac3c7b66), [`_bootstrap_fat_contrast`](../backend/model-b-nove-kohorty.md#symbol-f47cd9d010b38066) a [`_adjusted_macro_regression`](../backend/model-b-nove-kohorty.md#symbol-56001e613abedbd7) lambdami přes `monkeypatch`; [`_analyze`](../backend/model-b-nove-kohorty.md#symbol-37c6a7ef8a85cfdb).

**Požadovaný assert contract:** Čistých trojic je 0 a důvod `ambiguous_same_time_meal_rows` má 2 řádky.

**Meze:** Ověřuje jednu osobu. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

<a id="symbol-8bef2bfa19212244"></a>
#### 12. RS11: osobní rozdělení bez prioru nevznikne potichu

**ID:** `SYMBOL-8bef2bfa19212244` · **Funkce:** `380–382` · **Původní název:** `test_rs11_osobni_split_bez_prioru_nevznikne_potichu`

**Příprava:** [`_freeze_personal_split`](../backend/model-b-m0.md#symbol-c7406ad1f9e0310d) pro 20 akcí z [`_actions`](#symbol-4decdbb2d3fa7aba) bez prioru a bez inicializace.

**Požadovaný assert contract:** Vyhodí `ValueError` s textem `explicit`.

**Meze:** Ověřuje jen chybu. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-8961da74e0f724b4"></a>
#### 13. RS11: rostoucí i zmenšený export drží hranici

**ID:** `SYMBOL-8961da74e0f724b4` · **Funkce:** `385–396` · **Původní název:** `test_rs11_rostouci_a_zmenseny_export_drzi_hranici`

**Příprava:** První rozdělení z 10 akcí s `initialize=True`; zamčené akce = prvních 10 minus vývojové. Pak 20 akcí a 2 akce s prvním rozdělením jako priorem.

**Požadovaný assert contract:** V obou případech zůstane `first_holdout_decision_at` stejný a žádná dříve zamčená akce není ve vývojové množině.

**Meze:** Ověřuje dvě změny velikosti. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-2dffffa770990cfe"></a>
#### 14. RS11: neplatný nebo otevřený prior se odmítne

**ID:** `SYMBOL-2dffffa770990cfe` · **Funkce:** `409–411` · **Dekorátor:** ř. 399–408 · **Původní název:** `test_rs11_neplatny_nebo_otevreny_prior_se_odmitne`

**Příprava:** Parametrizace `invalid` s pěti priory: prázdný, jen `SEALED`, `INSUFFICIENT_ACTIONS_TO_SEAL`, `SEALED` s otevřenými výsledky a `SEALED` s časem bez `Z`; [`_freeze_personal_split`](../backend/model-b-m0.md#symbol-c7406ad1f9e0310d) pro 20 akcí.

**Požadovaný assert contract:** Pro každý z pěti priorů vyhodí `ValueError`.

**Meze:** Text chyby test nečte. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-d3db43563145ba04"></a>
#### 15. RS11: veřejné rozdělení drží role při změně otisku

**ID:** `SYMBOL-d3db43563145ba04` · **Funkce:** `414–425` · **Původní název:** `test_rs11_verejny_split_drzi_role_pri_zmene_sha`

**Příprava:** Dvacet syntetických subjektů; [`freeze_subject_split`](../backend/model-b-data.md#symbol-eb6593dd35926213) s otiskem `synthetic-source-v1` a 5 zamčenými, pak s `synthetic-source-v2` a prvním rozdělením jako priorem.

**Požadovaný assert contract:** Zamčené i vývojové subjekty jsou stejné a `prior_sealed_boundary_preserved` je `True`.

**Meze:** Ověřuje jednu změnu otisku. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-3debe09b90bf5c28"></a>
#### 16. RS11: nová nebo chybějící osoba je chyba

**ID:** `SYMBOL-3debe09b90bf5c28` · **Funkce:** `428–436` · **Původní název:** `test_rs11_nova_nebo_chybejici_osoba_je_chyba`

**Příprava:** První rozdělení 20 subjektů; pak seznam bez posledního a seznam s novou osobou, a dále prior prázdný a prior s otevřenými výsledky.

**Požadovaný assert contract:** Ve čtyřech voláních [`freeze_subject_split`](../backend/model-b-data.md#symbol-eb6593dd35926213) vyhodí `ValueError`.

**Meze:** Text chyby test nečte. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-e87f2f2753ac6c57"></a>
#### 17. RS11: chybějící nebo poškozený prior zastaví běh

**ID:** `SYMBOL-e87f2f2753ac6c57` · **Funkce:** `454–465` · **Původní název:** `test_rs11_chybejici_nebo_poskozeny_prior_zastavi_beh`

**Příprava:** Soubory v `tmp_path`: chybějící, čtyři poškozené obsahy (`{`, `[]`, `{}` a manifest s prázdným `public_subject_split`) a platný manifest z [`_valid_manifest`](#symbol-77efd502967c870f); [`_read_prior_split`](../backend/model-b-m0.md#symbol-a099d74c60cb33d7).

**Požadovaný assert contract:** Chybějící a poškozené soubory vyhodí `ValueError`; platný se načte shodně s [`_valid_manifest`](#symbol-77efd502967c870f).

**Meze:** Ověřuje tyto vzory poškození. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-f8127b059c9b4c70"></a>
#### 18. RS11: inicializace nepřepíše existující linii

**ID:** `SYMBOL-f8127b059c9b4c70` · **Funkce:** `468–478` · **Původní název:** `test_rs11_inicializace_neprepise_existujici_linii`

**Příprava:** Existující kanonický manifest z [`_valid_manifest`](#symbol-77efd502967c870f) v `tmp_path`; [`_read_prior_split`](../backend/model-b-m0.md#symbol-a099d74c60cb33d7) pro jiný soubor s `initialize=True`.

**Požadovaný assert contract:** S existující kanonickou cestou vyhodí `ValueError`; s neexistující kanonickou cestou vrátí `None`.

**Meze:** Ověřuje jen tyto dvě cesty. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-eed23bf7f9c81574"></a>
#### 19. RS11: uložený manifest projde novou kontrolou

**ID:** `SYMBOL-eed23bf7f9c81574` · **Funkce:** `481–486` · **Původní název:** `test_rs11_ulozeny_manifest_projde_novou_kontrolou`

**Příprava:** Uložený `docs/MODEL-B-M0-SPLIT-MANIFEST.json` z kořene repozitáře; když chybí, případ se za běhu přeskočí (`pytest.skip`, text „manifest není v checkoutu“).

**Požadovaný assert contract:** [`_read_prior_split`](../backend/model-b-m0.md#symbol-a099d74c60cb33d7) manifest přijme a `public_subject_split.sealed_holdout_outcomes_opened` je `False`.

**Meze:** Čte skutečný soubor repozitáře, nikoli data v paměti nebo v `tmp_path`; docstring modulu tvrdí, že data jsou jen syntetická v paměti nebo v `tmp_path`, platí kód (FIND-D3-1741). Obsah manifestu se zde nečetl. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-d212df4b57ae9102"></a>
#### 20. RS11: tři fáze předávají prior veřejnému rozdělení

**ID:** `SYMBOL-d212df4b57ae9102` · **Funkce:** `489–493` · **Původní název:** `test_rs11_tri_faze_predava_prior_verejnemu_splitu`

**Příprava:** Text zdroje [`_load_development`](../backend/model-b-tri-faze.md#symbol-b787eb2dda16ee49) přes `inspect.getsource`; výřez od `freeze_subject_split(` po první `)` na konci řádku.

**Požadovaný assert contract:** Výřez obsahuje `prior_split=`.

**Meze:** Textová kontrola prvního volání, ne běh. Vazba: bez CALC karty (případ kontroluje zmrazenou specifikaci, otisk nebo text zdroje, ne výpočet).

<a id="symbol-c7f04c0ce9b13802"></a>
#### 21. RS12: převod na číslo nebere NaN ani nekonečno

**ID:** `SYMBOL-c7f04c0ce9b13802` · **Funkce:** `520–524` · **Původní název:** `test_rs12_float_or_none_nebere_nan_ani_inf`

**Příprava:** [`_float_or_none`](../backend/model-b-data.md#symbol-53b3ba76e7685b89) pro `NaN`, `nan`, `inf`, `-inf`, `0` a prázdný text.

**Požadovaný assert contract:** Pro čtyři nečíselné texty a prázdný text vrátí `None`; pro `0` vrátí 0,0.

**Meze:** Ověřuje jen tyto texty. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

<a id="symbol-3f912a247ba51bcc"></a>
#### 22. RS12: bazál NaN znamená IOB None

**ID:** `SYMBOL-3f912a247ba51bcc` · **Funkce:** `527–530` · **Původní název:** `test_rs12_bazal_nan_je_iob_none`

**Příprava:** [`_iob`](#symbol-4e1f40229ddeaf05) s bazálem `NaN` (61 řádků CSV).

**Požadovaný assert contract:** IOB je `None` a `invalid_basal_rate_row_count` je 61.

**Meze:** IOB se zde nehodnotí. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-31717637d88cd7c9"></a>
#### 23. RS12: kontroly – prázdný bazál None, nula je nula

**ID:** `SYMBOL-31717637d88cd7c9` · **Funkce:** `533–535` · **Původní název:** `test_rs12_kontroly_prazdny_none_nula_nula`

**Příprava:** [`_iob`](#symbol-4e1f40229ddeaf05) s prázdným bazálem a s bazálem `0`.

**Požadovaný assert contract:** Prázdný bazál dá IOB `None`, nulový 0,0.

**Meze:** IOB se zde nehodnotí. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-a38868ff5d68a20f"></a>
#### 24. RS12: bolus NaN přeruší pokrytí

**ID:** `SYMBOL-a38868ff5d68a20f` · **Funkce:** `538–541` · **Původní název:** `test_rs12_bolus_nan_prerusi_pokryti`

**Příprava:** [`_iob`](#symbol-4e1f40229ddeaf05) s bazálem `0` a bolusem `NaN`.

**Požadovaný assert contract:** IOB je `None` a `invalid_bolus_row_count` je 61.

**Meze:** IOB se zde nehodnotí. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-b-v6-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_b_v6_2026_09_2x.py` · **Umístění:** `1–541` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `inspect`, `json`, `datetime`, `Path`, `SimpleNamespace`, `numpy`, `pytest`, šest výzkumných skriptů jako moduly, [`causal_iob_at`](../backend/model-bc-kontrakty.md#symbol-62f323daa226d6cd), čtyři funkce ze `services.model_b_public_data` a [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5). Oddíly RS01 až RS12 odděluje komentářem.

<a id="symbol-45c43c1fe2a83b81"></a>
#### `_two_sensor_readings`

**ID:** `SYMBOL-45c43c1fe2a83b81` · **Umístění:** `48–62` · **Role:** pomocná definice

Vstupy: nízká hodnota, druhá hodnota a nepovinné rodiny senzorů (výchozí `dexcom` a `libre`). Pro každou rodinu vytvoří čtení `SimpleNamespace` po 5 min od `T0` minus 30 do `T0` plus 50 min; v intervalu `T0` až `T0` plus 20 min má rodina svou hodnotu, jinak 6,0 mmol/l; relace a rodina jsou v atributech. Vrátí seznam. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 1, 2, 3).

<a id="symbol-5bed58a66d6ff96f"></a>
#### `_audit_synthetic`

**ID:** `SYMBOL-5bed58a66d6ff96f` · **Umístění:** `65–120` · **Role:** pomocná definice

Vstupy: `monkeypatch` a čtení. Sestaví pět syntetických akcí den před `T0` a jednu v `HOLDOUT`, atrapu kontraktu, atrapu osobního exportu a řádek dávky 3 U 60 min před `T0`; přes `monkeypatch.setattr` nahradí ve skriptu `load_personal_model_b_export`, `CgmDataContract`, [`_personal_accepted_segmented_rows`](../backend/model-b-l2-audit.md#symbol-47e3f691a9c544cd) a [`_read_rows`](../backend/model-b-l2-audit.md#symbol-4b5d3470437cd8a6) lambdami (tabulka vnořených funkcí) a zavolá [`_audit_personal`](../backend/model-b-l2-audit.md#symbol-56d08903fc48c73a) s nikdy neotvíranými cestami a zamčeným rozdělením. Vrátí zprávu auditu. Účinek: náhrady platí do konce případu. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 3).

<a id="symbol-033764a0586f8a5e"></a>
#### `_timing_fixture`

**ID:** `SYMBOL-033764a0586f8a5e` · **Umístění:** `169–196` · **Role:** pomocná definice

Vstup: `early_supported`. Sestaví veřejný souhrn s třemi pásmy přes vnořenou funkci [`_timing_fixture.band`](#symbol-c186dc0c9483e67d): časné pásmo s odhadem 1,0 a podporou podle vstupu, blízké bez odhadu a podpory a pozdní s odhadem −10,0 a podporou; a souhrn simulátoru pro −30 a −15 min. Vrátí dvojici. Komentář u časného pásma (ř. 180) uvádí „bez podpory“, kód ale podporu přebírá ze vstupu, takže při `early_supported=True` podpora je; platí kód (FIND-D3-1740). Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 4, 5).

<a id="symbol-c186dc0c9483e67d"></a>
#### `_timing_fixture.band` (vnořená funkce)

**ID:** `SYMBOL-c186dc0c9483e67d` · **Umístění:** `170–175` · **Role:** pomocná definice · **Vlastník:** [`_timing_fixture`](#symbol-033764a0586f8a5e)

Vstupy: odhad, podpora a příznak intervalu. Vrátí slovník s `tir_difference_pp.estimate`, `support_gate` a `tir_ci_excludes_zero`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_timing_fixture`) na ř. 181, 182, 184.

<a id="symbol-655403f69ea6fcff"></a>
#### `_variant`

**ID:** `SYMBOL-655403f69ea6fcff` · **Umístění:** `226–246` · **Role:** pomocná definice

Vstupy: osoba, index a příznak přijetí (výchozí ano). Vrátí atrapu varianty `SimpleNamespace` s epizodou osoby `fake:` (okno od 30 min před do 240 min po dni indexu, způsobilá, hypo L1, rychlá změna, TIR 80) a s přijetím, důvodem `synthetic` a efektivním oknem 240 min. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 6, 7).

<a id="symbol-7ad2c4a6cf9c7e31"></a>
#### `_tn12_fixture`

**ID:** `SYMBOL-7ad2c4a6cf9c7e31` · **Umístění:** `291–324` · **Role:** pomocná definice

Vstupy: `monkeypatch` a počet kopií. Sestaví 20 syntetických osob s CGM 110 po 5 min na 5 dní, čtyřmi jídly po 50 g sacharidů v 8:00 (tuk střídavě 10 a 40 g) a bolusy 4 U s předstihem 30, 10, −10 a −20 min; řádky jídel znásobí počtem kopií. Přes `monkeypatch.setattr` nahradí čtyři funkce [`_load_cgm`](../backend/model-b-nove-kohorty.md#symbol-241ba114d5d3aed2), [`_read_pipe`](../backend/model-b-nove-kohorty.md#symbol-47017667ac3c7b66), [`_bootstrap_fat_contrast`](../backend/model-b-nove-kohorty.md#symbol-f47cd9d010b38066) a [`_adjusted_macro_regression`](../backend/model-b-nove-kohorty.md#symbol-56001e613abedbd7) lambdami (komentář: popisné statistiky do brány nevstupují). Vrátí výsledek [`_analyze`](../backend/model-b-nove-kohorty.md#symbol-37c6a7ef8a85cfdb). Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 9, 10).

<a id="symbol-4decdbb2d3fa7aba"></a>
#### `_actions`

**ID:** `SYMBOL-4decdbb2d3fa7aba` · **Umístění:** `367–377` · **Role:** pomocná definice

Vstup: počet. Vrátí syntetické akce `SimpleNamespace` s ID akce a události a s časem dávky i jídla od 1. 1. 2020 UTC po dnech. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 12, 13, 14).

<a id="symbol-77efd502967c870f"></a>
#### `_valid_manifest`

**ID:** `SYMBOL-77efd502967c870f` · **Umístění:** `439–451` · **Role:** pomocná definice

Bez vstupu. Vrátí platný manifest: osobní časové rozdělení `SEALED` s prvním rozhodnutím 8. 1. 2020 a neotevřenými výsledky a veřejné rozdělení s jedním vývojovým a jedním zamčeným subjektem. Podle výskytu jména ve zdroji ho používají 2 z 24 případů modulu (č. 17, 18).

<a id="symbol-c4d220f55f1e888b"></a>
#### `_basal_csv`

**ID:** `SYMBOL-c4d220f55f1e888b` · **Umístění:** `501–510` · **Role:** pomocná definice

Vstupy: `tmp_path`, text bazálu a text bolusu (výchozí `0`). Zapíše CSV s hlavičkou `EventDateTime,Basal,TotalBolusInsulinDelivered` a 61 řádky po 5 min od 1. 1. 2020 00:00 do souboru se jménem z otisku vstupů a vrátí cestu. Podle výskytu jména ve zdroji ho žádný z 24 případů modulu nevolá přímo; používá ho helper [`_iob`](#symbol-4e1f40229ddeaf05).

<a id="symbol-4e1f40229ddeaf05"></a>
#### `_iob`

**ID:** `SYMBOL-4e1f40229ddeaf05` · **Umístění:** `513–517` · **Role:** pomocná definice

Vstupy: `tmp_path`, bazál a bolus. Sestaví syntetického subjekta [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) v zóně America/Phoenix, načte inzulin přes [`_strict_azt1d_insulin_subject`](../backend/model-b-data.md#symbol-3f84d502c4e86fa7) z CSV od [`_basal_csv`](#symbol-c4d220f55f1e888b) a vrátí IOB [`causal_iob_at`](../backend/model-bc-kontrakty.md#symbol-62f323daa226d6cd) v 5:00 (čas přes [`_azt1d_timestamp`](../backend/model-b-data.md#symbol-956d0757a15f8adb)) spolu s hygienou načtení. IOB se zde nehodnotí. Podle výskytu jména ve zdroji ho používají 3 z 24 případů modulu (č. 22, 23, 24).

## Modul 8: `test_model_c_data_contract.py`

**Zdroj:** `backend/tests/test_model_c_data_contract.py`

Serverový výzkumný modul podle docstringu hlídá kontrakt Modelu C bez sacharidů: štítek L2 s ohledem na mezery [`detect_low_runs`](../backend/model-bc-kontrakty.md#symbol-86103ce8ee8fe728), vyhodnocení dávky [`evaluate_dose_action`](../backend/model-bc-kontrakty.md#symbol-37ea7317efeb699d) s akcí [`DoseAction`](../backend/model-bc-kontrakty.md#symbol-0a47cd014626082d) a hustý audit dávkových oken veřejných dat [`audit_dense_dose_windows`](../backend/model-bc-kontrakty.md#symbol-8839c3e3d3652779). Hustý audit má glykémii v mg/dL (podle jmen parametrů); u ostatních hodnot CGM zdroj jednotku neuvádí. Konstanta `UTC` nemá vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-04af442d7692545e) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-95d6d906a470c050"></a>
#### 1. Štítek L2 s ohledem na mezery patří Modelu C

**ID:** `SYMBOL-95d6d906a470c050` · **Funkce:** `26–34` · **Původní název:** `test_gap_aware_l2_label_is_owned_by_model_c`

**Příprava:** [`detect_low_runs`](../backend/model-bc-kontrakty.md#symbol-86103ce8ee8fe728) z `services.model_c_data_contract` s časy 0, 5, 10 a 15 min a hodnotami 2,9 až 2,6.

**Požadovaný assert contract:** Potvrzená epizoda je jedna a trvá 15,0 min.

**Meze:** Že funkce patří Modelu C, dokládá jen import modulu. Vazba: [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-cee2d4e3c17a5522"></a>
#### 2. Akce Modelu C nepotřebuje sacharidy a používá jen kauzální příznaky

**ID:** `SYMBOL-cee2d4e3c17a5522` · **Funkce:** `37–95` · **Původní název:** `test_model_c_action_requires_no_carbs_and_uses_only_causal_features`

**Příprava:** Subjekt [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) s CGM 6,0 po 5 min od −360 do 240 min (2,8 mezi 60 a 75 min), bolusem 2,0 U 60 min předem a pokrytím ±10 h; akce [`DoseAction`](../backend/model-bc-kontrakty.md#symbol-0a47cd014626082d) 1,0 U `novorapid` bez sacharidů; [`evaluate_dose_action`](../backend/model-bc-kontrakty.md#symbol-37ea7317efeb699d) s kontraktem [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4) a dávkami v okamžiku a po 20 min.

**Požadovaný assert contract:** Výsledek je způsobilý, `label_l2` je `True`, kladná epizoda je jedna, kauzální IOB i hodnoty příznaků CGM nejsou `None` a `later_dose_confounder` je `True`.

**Meze:** Že příznaky jsou jen kauzální, test přímo neověřuje; kontroluje jen jejich přítomnost. IOB se zde nehodnotí. Vazba: [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-aca881962c125e70"></a>
#### 3. Hustý veřejný audit oddělí kladné a záporné příklady

**ID:** `SYMBOL-aca881962c125e70` · **Funkce:** `98–121` · **Původní název:** `test_dense_public_audit_separates_positive_and_negative_examples`

**Příprava:** CGM 110 mg/dL po 5 min na 24 h; dávky 1,0 U ve 4:00 a 12:00 s maskou kladného okna `[True, False]`; [`audit_dense_dose_windows`](../backend/model-bc-kontrakty.md#symbol-8839c3e3d3652779).

**Požadovaný assert contract:** Čistý příklad je jeden, kladných čistých 0, záporných čistých 1 a důvod `causal_iob_stream_not_fully_covered` má 1 výskyt.

**Meze:** Ostatní důvody test nečte. Vazba: [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

<a id="symbol-29ac5afc6d6548c0"></a>
#### 4. Hustý audit zachová diagnostické schéma i bez dávek

**ID:** `SYMBOL-29ac5afc6d6548c0` · **Funkce:** `124–141` · **Původní název:** `test_dense_public_audit_keeps_diagnostic_schema_for_empty_dose_stream`

**Příprava:** Jedno čtení CGM 100,0 mg/dL a prázdná pole dávek a masky; [`audit_dense_dose_windows`](../backend/model-bc-kontrakty.md#symbol-8839c3e3d3652779).

**Požadovaný assert contract:** Čistých příkladů je 0, `negative_to_positive_ratio` je `None` a důvody vyřazení jsou přesně pět klíčů `invalid_dose`, `required_model_a_cgm_lags_unavailable`, `causal_iob_stream_not_fully_covered`, `outcome_window_not_fully_observed` a `cgm_or_dose_stream_empty`, všechny s hodnotou 0.

**Meze:** Ověřuje jen prázdný proud dávek. Vazba: [CALC-MODEL-C-DOSE-L2](../../medicina/model-c-kontrakt.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-c-data-contract"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_c_data_contract.py` · **Umístění:** `1–141` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čisté regresní testy kontraktu Modelu C bez sacharidů. Importuje `datetime`, `numpy`, `pytest`, [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4) a [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24), čtyři symboly ze `services.model_c_data_contract` a [`CoverageInterval`](../backend/model-a-data.md#symbol-54e732197fb09685), [`InsulinEvent`](../backend/model-a-data.md#symbol-60154583fc6df4d7) a [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5).

<a id="symbol-04af442d7692545e"></a>
#### `setup_schema`

**ID:** `SYMBOL-04af442d7692545e` · **Umístění:** `22–23` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá.

## Modul 9: `test_model_c_m2_sealed_holdout.py`

**Zdroj:** `backend/tests/test_model_c_m2_sealed_holdout.py`

Serverový výzkumný modul hlídá skript zamčeného holdoutu Modelu C M2: zmrazenou specifikaci `docs/MODEL-C-M2-FROZEN-SPEC.json` přes [`_verify_frozen_spec`](../backend/model-c-m2.md#symbol-c1b4534767039375) a otisk katalogu příznaků [`_canonical_value_hash`](../backend/model-c-m2.md#symbol-e7531935bc51e565), deterministické kalibrační rozdělení [`final_calibration_subjects`](../backend/model-c-m2.md#symbol-0c538b290e211e0b), jednorázový záznam otevření [`_exclusive_write_ledger`](../backend/model-c-m2.md#symbol-c5a584d7f33fd326) a plochu predikcí [`_build_prediction_surface`](../backend/model-c-m2.md#symbol-fc10c05d162f4481) a její vyhodnocení [`_evaluate_all_surfaces`](../backend/model-c-m2.md#symbol-ed6b0164e7606435). Atrapu modelů nese třída [`_PredictionStub`](#symbol-f8c4cf5fc4b44b7e). Konstanty `ROOT` a `SPEC` nemají vlastní identitu. Docstring modul nemá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-bca07847d4383260) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-9194893fc6d0b705"></a>
#### 1. Otisk zmrazené specifikace a katalog příznaků odpovídají kódu

**ID:** `SYMBOL-9194893fc6d0b705` · **Funkce:** `31–45` · **Původní název:** `test_frozen_spec_hash_and_feature_catalog_match_code`

**Příprava:** [`_verify_frozen_spec`](../backend/model-c-m2.md#symbol-c1b4534767039375) nad `docs/MODEL-C-M2-FROZEN-SPEC.json` z kořene repozitáře.

**Požadovaný assert contract:** Verze specifikace je `model-c-m2-sealed-holdout-frozen-spec-v1`; `FROZEN_SPEC_SHA256` končí 64znakovým otiskem uvedeným v testu; [`_canonical_value_hash`](../backend/model-c-m2.md#symbol-e7531935bc51e565) seznamu `RISK_FEATURE_NAMES_V2` se rovná `EXPECTED_FEATURE_NAMES_SHA256`; `raw_scan_count_per_study` je 1 a `post_open_model_or_gate_changes_allowed` je `False`.

**Meze:** Čte skutečný soubor repozitáře; obsah specifikace se zde nečetl. Co přesně ověřuje [`_verify_frozen_spec`](../backend/model-c-m2.md#symbol-c1b4534767039375), se zde nečetlo; popisuje to přijatá reference. Vazba: [CALC-MODEL-C-RISK](../../medicina/model-c-riziko.md).

<a id="symbol-53cdef484a20f196"></a>
#### 2. Konečné kalibrační rozdělení je deterministické a disjunktní po subjektech

**ID:** `SYMBOL-53cdef484a20f196` · **Funkce:** `48–58` · **Původní název:** `test_final_calibration_split_is_deterministic_and_subject_disjoint`

**Příprava:** [`final_calibration_subjects`](../backend/model-c-m2.md#symbol-0c538b290e211e0b) pro studii `DCLP3` a 25 subjektů v pořadí a obráceně.

**Požadovaný assert contract:** Oba výsledky jsou shodné, kalibračních subjektů je 5, zbytek pro fit není prázdný a s kalibračními se nepřekrývá.

**Meze:** Které subjekty se vyberou, test nečte. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-b24c86a121a1948a"></a>
#### 3. Jednorázový záznam odmítne druhé otevření

**ID:** `SYMBOL-b24c86a121a1948a` · **Funkce:** `61–68` · **Původní název:** `test_one_time_ledger_refuses_a_second_open`

**Příprava:** [`_exclusive_write_ledger`](../backend/model-c-m2.md#symbol-c5a584d7f33fd326) dvakrát do stejného souboru v `tmp_path` s obsahem `{"open_attempt_count":1}`.

**Požadovaný assert contract:** Po prvním zápisu má soubor přesně tyto bajty; druhý zápis vyhodí `FileExistsError`.

**Meze:** Ověřuje jen souborovou výlučnost. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-366c50ee30de8e8b"></a>
#### 4. Plocha predikcí neobsahuje matici příznaků

**ID:** `SYMBOL-366c50ee30de8e8b` · **Funkce:** `76–111` · **Původní název:** `test_prediction_surface_contains_no_feature_matrix`

**Příprava:** Predikce čtyř modelů (`base_rate`, `clinical_rule`, `primary_logistic`, `secondary_lightgbm`) pro dva řádky; `monkeypatch` nahradí `scripts.model_c_m2_sealed_holdout.predict_fold_models_v2` lambdou; pole se dvěma řádky včetně nulové matice `features`; [`_build_prediction_surface`](../backend/model-c-m2.md#symbol-fc10c05d162f4481) pro `DCLP3` s atrapou [`_PredictionStub`](#symbol-f8c4cf5fc4b44b7e).

**Požadovaný assert contract:** Plocha nemá klíč `features`, `labels` jsou `[0, 1]` a `primary_logistic` se rovná zadaným predikcím.

**Meze:** Ostatní klíče plochy test nečte. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-a60818509e7a97d9"></a>
#### 5. Stejná neměnná plocha se vyhodnotí bajtově shodně

**ID:** `SYMBOL-a60818509e7a97d9` · **Funkce:** `114–129` · **Původní název:** `test_same_immutable_surface_evaluates_byte_identically`

**Příprava:** Stejná plocha pro studie `DCLP3`, `DCLP5`, `Flair` a `Loop`; `monkeypatch` nahradí `scripts.model_c_m2_sealed_holdout._evaluate_surface` lambdou; dvakrát [`_evaluate_all_surfaces`](../backend/model-c-m2.md#symbol-ed6b0164e7606435).

**Požadovaný assert contract:** Výsledky serializované `json.dumps` se seřazenými klíči jsou shodné.

**Meze:** Skutečné vyhodnocení [`_evaluate_surface`](../backend/model-c-m2.md#symbol-63c070326ed31e21) je nahrazené; ověřuje se jen skládání výsledků. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-c-m2-sealed-holdout"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_c_m2_sealed_holdout.py` · **Umístění:** `1–129` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `json`, `Path`, `numpy`, `pytest`, ze `scripts.model_c_m2_sealed_holdout` dvě konstanty a šest funkcí a `RISK_FEATURE_NAMES_V2` ze `services.model_c_risk_v2`.

<a id="symbol-bca07847d4383260"></a>
#### `setup_schema`

**ID:** `SYMBOL-bca07847d4383260` · **Umístění:** `27–28` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá.

<a id="symbol-f8c4cf5fc4b44b7e"></a>
#### `_PredictionStub`

**ID:** `SYMBOL-f8c4cf5fc4b44b7e` · **Umístění:** `71–73` · **Role:** pomocná definice

Třída atrapy modelů: nese jen slovník predikcí v atributu `predictions`. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 4).

<a id="symbol-df1e1ef5837cc79f"></a>
#### `_PredictionStub.__init__` (metoda)

**ID:** `SYMBOL-df1e1ef5837cc79f` · **Umístění:** `72–73` · **Role:** pomocná definice · **Vlastník:** [`_PredictionStub`](#symbol-f8c4cf5fc4b44b7e)

Vstup: slovník predikcí podle jména modelu. Uloží ho do `predictions`.

## Modul 10: `test_model_c_m3_cross_cohort.py`

**Zdroj:** `backend/tests/test_model_c_m3_cross_cohort.py`

Serverový výzkumný modul hlídá skript mezikohortního potvrzení Modelu C M3: zmrazenou specifikaci `docs/MODEL-C-M3-FROZEN-SPEC.json` přes [`_verify_frozen_spec`](../backend/model-c-m3.md#symbol-68434171c9a0075c), věková pásma [`age_band`](../backend/model-c-m3.md#symbol-533332ac990a3288), mapování terapie [`therapy_group`](../backend/model-c-m3.md#symbol-5dbb2bba8389647f), panel rizikových pásem [`_risk_band_panel`](../backend/model-c-m3.md#symbol-783632f5eaafecba) a otisky dnů [`_day_fingerprints`](../backend/model-c-m3.md#symbol-b7a65f91584f149c). Konstanty `ROOT` a `SPEC` nemají vlastní identitu. Docstring modul nemá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní fixture [`setup_schema`](#symbol-b5bc2d073c8c79b0) přepisuje automatickou session fixture conftestu, takže se schéma testovací databáze pro modul nezakládá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-da8fd85a64d166ec"></a>
#### 1. Zmrazená specifikace M3 odpovídá implementaci

**ID:** `SYMBOL-da8fd85a64d166ec` · **Funkce:** `28–39` · **Původní název:** `test_frozen_m3_spec_matches_implementation`

**Příprava:** [`_verify_frozen_spec`](../backend/model-c-m3.md#symbol-68434171c9a0075c) nad `docs/MODEL-C-M3-FROZEN-SPEC.json` z kořene repozitáře.

**Požadovaný assert contract:** Verze je `model-c-m3-cross-cohort-frozen-spec-v1`; `FROZEN_SPEC_SHA256` končí 64znakovým otiskem uvedeným v testu; studie externího potvrzení jsou v pořadí `EXPECTED_EXTERNAL`; `raw_m2_parquet_scan_allowed` je `False` a `no_external_recalibration` je `True`.

**Meze:** Čte skutečný soubor repozitáře; obsah specifikace ani hodnota `EXPECTED_EXTERNAL` se zde nečetly. Vazba: bez CALC karty (případ kontroluje zmrazenou specifikaci, otisk nebo text zdroje, ne výpočet).

<a id="symbol-84ea3d61b4df883c"></a>
#### 2. Věková pásma jsou zmrazená na očekávaných hranicích

**ID:** `SYMBOL-84ea3d61b4df883c` · **Funkce:** `42–47` · **Původní název:** `test_age_bands_are_frozen_at_expected_boundaries`

**Příprava:** [`age_band`](../backend/model-c-m3.md#symbol-533332ac990a3288) pro `None`, 17,99, 18,0, 40,0 a 65,0 let.

**Požadovaný assert contract:** Výsledky jsou `unknown`, `lt_18`, `18_to_lt_40`, `40_to_lt_65` a `ge_65`.

**Meze:** Ověřuje jen tyto hranice. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-2224dd937ecf2e97"></a>
#### 3. Mapování terapie má zmrazenou prioritu

**ID:** `SYMBOL-2224dd937ecf2e97` · **Funkce:** `50–74` · **Původní název:** `test_therapy_mapping_has_frozen_priority`

**Příprava:** [`therapy_group`](../backend/model-c-m3.md#symbol-5dbb2bba8389647f) pro AID s Control-IQ a pumpou t:slim X2; pro modality SAP a MDI se zařízením Multiple Daily Injections; pro SAP s pumpou OmniPod.

**Požadovaný assert contract:** Výsledky jsou `AID`, `MDI` a `SAP`.

**Meze:** Ověřuje tři kombinace; úplnou tabulku priorit test nečte. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-dc7ca72e456aeadd"></a>
#### 4. Brána rizikových pásem vyžaduje podpořené bezpečné pásmo

**ID:** `SYMBOL-dc7ca72e456aeadd` · **Funkce:** `77–88` · **Původní název:** `test_risk_band_gate_requires_supported_safe_band`

**Příprava:** Štítky 220× 0 a 20× 1; predikce konstantně 20/240 a konstantně 0,01; [`_risk_band_panel`](../backend/model-c-m3.md#symbol-783632f5eaafecba).

**Požadovaný assert contract:** Oba panely mají jedno podpořené pásmo; panel s 20/240 projde, panel s 0,01 ne.

**Meze:** Pravidlo brány se zde nečte; ověřuje dva vstupy. Vazba: bez CALC karty (případ kontroluje bránu, rozdělení nebo záznam výzkumného skriptu, ne výpočet popsaný kartou).

<a id="symbol-7ebeddde8f99e3ec"></a>
#### 5. Otisk dne přijme celočíselné časy v nanosekundách

**ID:** `SYMBOL-7ebeddde8f99e3ec` · **Funkce:** `91–105` · **Původní název:** `test_day_fingerprint_accepts_integer_nanosecond_timestamps`

**Příprava:** Den 20. 7. 2026 po 5 min (288 bodů) jako `int64`, glykémie lineárně 90 až 180 mg/dL; [`_day_fingerprints`](../backend/model-c-m3.md#symbol-b7a65f91584f149c) pro studii `fixture` a subjekt `subject-1`.

**Požadovaný assert contract:** Otisk je jeden a jeho druhá složka je `fixture:subject-1`.

**Meze:** Ostatní složky otisku test nečte. Vazba: bez CALC karty (případ kontroluje pomocnou funkci výzkumného skriptu, kterou žádná karta nepopisuje).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-c-m3-cross-cohort"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_c_m3_cross_cohort.py` · **Umístění:** `1–105` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `Path`, `numpy`, `pytest` a ze `scripts.model_c_m3_cross_cohort` dvě konstanty a pět funkcí.

<a id="symbol-b5bc2d073c8c79b0"></a>
#### `setup_schema`

**ID:** `SYMBOL-b5bc2d073c8c79b0` · **Umístění:** `24–25` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže modul nezakládá schéma testovací databáze. Jménem ji žádný případ nežádá.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-dc68e0799ab7c0fb"></a>`SYMBOL-dc68e0799ab7c0fb` · 84 | `_audit_synthetic.lambda#1`, atribut `path_gap_for` atrapy konfigurace kontraktu | [helper modulu 7 `_audit_synthetic`](#symbol-5bed58a66d6ff96f) | Pro libovolnou rodinu senzoru vrátí mezeru 10 min. |
| <a id="symbol-ae749ba367ed0cf1"></a>`SYMBOL-ae749ba367ed0cf1` · 103 | `_audit_synthetic.lambda#2`, náhrada `l2.load_personal_model_b_export` přes `monkeypatch.setattr` | [helper modulu 7 `_audit_synthetic`](#symbol-5bed58a66d6ff96f) | Bez ohledu na argumenty vrátí atrapu osobního exportu. |
| <a id="symbol-13cc98f4149a679e"></a>`SYMBOL-13cc98f4149a679e` · 104 | `_audit_synthetic.lambda#3`, náhrada `l2.CgmDataContract` přes `monkeypatch.setattr` | [helper modulu 7 `_audit_synthetic`](#symbol-5bed58a66d6ff96f) | Vrátí atrapu kontraktu s čteními helperu. |
| <a id="symbol-330f4edad1bfd2cd"></a>`SYMBOL-330f4edad1bfd2cd` · 105 | `_audit_synthetic.lambda#4`, náhrada `l2._personal_accepted_segmented_rows` přes `monkeypatch.setattr` | [helper modulu 7 `_audit_synthetic`](#symbol-5bed58a66d6ff96f) | Vrátí prázdný seznam přijatých segmentovaných řádků. |
| <a id="symbol-2de05c7807415062"></a>`SYMBOL-2de05c7807415062` · 109 | `_audit_synthetic.lambda#5`, náhrada `l2._read_rows` přes `monkeypatch.setattr` | [helper modulu 7 `_audit_synthetic`](#symbol-5bed58a66d6ff96f) | Pro soubor `model_b_insulin_doses.csv` vrátí jeden řádek dávky, jinak prázdný seznam. |
| <a id="symbol-bf8b1f5d97fc2839"></a>`SYMBOL-bf8b1f5d97fc2839` · 319 | `_tn12_fixture.lambda#1`, náhrada `tn12._load_cgm` přes `monkeypatch.setattr` | [helper modulu 7 `_tn12_fixture`](#symbol-7ad2c4a6cf9c7e31) | Vrátí CGM syntetických osob a inventář s příznakem `synthetic_only`. |
| <a id="symbol-1a53ecab0ece53cd"></a>`SYMBOL-1a53ecab0ece53cd` · 320 | `_tn12_fixture.lambda#2`, náhrada `tn12._read_pipe` přes `monkeypatch.setattr` | [helper modulu 7 `_tn12_fixture`](#symbol-7ad2c4a6cf9c7e31) | Vrátí připravenou tabulku podle jména souboru. |
| <a id="symbol-3db616724d6dd2f4"></a>`SYMBOL-3db616724d6dd2f4` · 322 | `_tn12_fixture.lambda#3`, náhrada `tn12._bootstrap_fat_contrast` přes `monkeypatch.setattr` | [helper modulu 7 `_tn12_fixture`](#symbol-7ad2c4a6cf9c7e31) | Vrátí atrapu `{"stub": True}` místo bootstrapu. |
| <a id="symbol-6a458baa6581b7e4"></a>`SYMBOL-6a458baa6581b7e4` · 323 | `_tn12_fixture.lambda#4`, náhrada `tn12._adjusted_macro_regression` přes `monkeypatch.setattr` | [helper modulu 7 `_tn12_fixture`](#symbol-7ad2c4a6cf9c7e31) | Vrátí atrapu `{"stub": True}` místo regrese. |
| <a id="symbol-8d44d800f77854ca"></a>`SYMBOL-8d44d800f77854ca` · 353 | `test_rs10_stejny_cas_ruzny_obsah_se_vyradi.lambda#1`, náhrada `tn12._load_cgm` přes `monkeypatch.setattr` | [případ 7.11 `test_rs10_stejny_cas_ruzny_obsah_se_vyradi`](#symbol-35f5407385767450) | Vrátí CGM osoby `s` a prázdný inventář. |
| <a id="symbol-5060c51e2ef94c8b"></a>`SYMBOL-5060c51e2ef94c8b` · 354 | `test_rs10_stejny_cas_ruzny_obsah_se_vyradi.lambda#2`, náhrada `tn12._read_pipe` přes `monkeypatch.setattr` | [případ 7.11 `test_rs10_stejny_cas_ruzny_obsah_se_vyradi`](#symbol-35f5407385767450) | Vrátí tabulku případu podle jména souboru. |
| <a id="symbol-8b0ae8da02059f78"></a>`SYMBOL-8b0ae8da02059f78` · 355 | `test_rs10_stejny_cas_ruzny_obsah_se_vyradi.lambda#3`, náhrada `tn12._bootstrap_fat_contrast` přes `monkeypatch.setattr` | [případ 7.11 `test_rs10_stejny_cas_ruzny_obsah_se_vyradi`](#symbol-35f5407385767450) | Vrátí atrapu `{"stub": True}`. |
| <a id="symbol-f1035578b16d31b3"></a>`SYMBOL-f1035578b16d31b3` · 356 | `test_rs10_stejny_cas_ruzny_obsah_se_vyradi.lambda#4`, náhrada `tn12._adjusted_macro_regression` přes `monkeypatch.setattr` | [případ 7.11 `test_rs10_stejny_cas_ruzny_obsah_se_vyradi`](#symbol-35f5407385767450) | Vrátí atrapu `{"stub": True}`. |
| <a id="symbol-619a7643f33d4ca8"></a>`SYMBOL-619a7643f33d4ca8` · 86 | `test_prediction_surface_contains_no_feature_matrix.lambda#1`, náhrada `predict_fold_models_v2` přes `monkeypatch.setattr` | [případ 9.4 `test_prediction_surface_contains_no_feature_matrix`](#symbol-366c50ee30de8e8b) | Pro modely a příznaky vrátí připravený slovník predikcí případu. |
| <a id="symbol-958bc8aed34aabc9"></a>`SYMBOL-958bc8aed34aabc9` · 123 | `test_same_immutable_surface_evaluates_byte_identically.lambda#1`, náhrada `_evaluate_surface` přes `monkeypatch.setattr` | [případ 9.5 `test_same_immutable_surface_evaluates_byte_identically`](#symbol-a60818509e7a97d9) | Pro studii a plochu vrátí slovník se jménem studie a počtem štítků. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „deterministický“ nebo „bajtově shodný“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Dva případy modulu 7 ověřují produkční kód jen textem zdroje (`inspect.getsource`), ne během; meze to uvádějí. Náhrady funkcí skriptů přes `monkeypatch` obcházejí čtení skutečných exportů. Tvrzení o produkčním chování se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 121 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, síť ani skutečné exporty. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční moduly `services/model_b_*.py`, `services/model_c_*.py`, `services/cgm_data_contract.py`, `services/public_data.py` a výzkumné skripty `scripts/model_b_*.py`, `scripts/nightly_model_b_tn12.py`, `scripts/model_c_m2_sealed_holdout.py` a `scripts/model_c_m3_cross_cohort.py`, zmrazené specifikace v `docs/` ani manifest rozdělení se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
