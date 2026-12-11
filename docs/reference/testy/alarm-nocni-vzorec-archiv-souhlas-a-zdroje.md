# Testy alarmů: noční vzorec hypoglykémie, archiv notifikací, souhlasy, párování stresu a zdroje CGM

**Vlastník oblasti:** vývoj / testy nočního vzorce, archivu notifikací, výjimky souhlasů pro alarm, smazané predikce hypoglykémie, párování stresu s CGM, inventáře zdrojů a výzkumných skriptů M0 a M3.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_m0_libre_gap_sensitivity.py` | `f6fdcde741e0364def506e98465724fd29e0614d7ab5d51bcd9d527e450b7bc5` | 64 |
| `backend/tests/test_m3_hypo_generalization.py` | `a54255b1df8728f5cc92ddc9b6e32a9cf1d671c749a88112f9632d22ff1276c5` | 69 |
| `backend/tests/test_night_hypo_pattern_smazane_2026_09_26.py` | `0c48d19160872a494dfc5c74bb5d877b5e13537002c73171fb90f07efce0ab03` | 140 |
| `backend/tests/test_notification_archive_2026_08.py` | `5b93b5c4356d8494212e8aff78194f7d9c3ccdb255f5608cab1fdacbd8ff60ed` | 180 |
| `backend/tests/test_predict_hypo_zustava_smazany_2026_09_16.py` | `5c6012c4d4319811e9bfc8b129641f6fbae573db0398bc65e02cf733f39f5bc8` | 272 |
| `backend/tests/test_reconsent_varianta_c_neumlci_alarm_2026_09_18.py` | `f5ccbfb08da99cb95ab7e6e7f317468c7212ba17be3f93b8bb4fb8c28e915d35` | 159 |
| `backend/tests/test_stress_cgm_pairing.py` | `5bebeff693605ebd43d542fdf64c83342125c375877dd6e5622543a7398a3d1f` | 152 |
| `backend/tests/test_t1d_libre_u_dexcom_2026_09_29.py` | `3f3bc64082c483b63e3fefa25bb597a9e3ef5cdb47cc3319b85143ef5bdf7251` | 214 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Rizikové skóre a noční vzorec](../../medicina/rizikove-skore-a-nocni-vzorec.md) · [Archiv notifikací](../backend/notifikace-archiv-historie.md) · [Lhůta obnovy souhlasů](../backend/souhlasy-lhuta.md) · [Pacientské zdroje](../backend/pacientske-zdroje.md) · [Statistiky CGM API](../backend/statistiky-cgm-api.md) · [Testy hlídání CGM a epizod](alarm-cgm-hlidani-data-a-epizody.md) · [Testy priority CGM, reportu a Dexcom](alarm-cgm-priorita-report-a-dexcom.md)

Osm serverových testových modulů pokrývá noční vzorec „večerní bolus → noční hypoglykémie“ bez smazaných a budoucích hodnot, archivaci textu notifikací (schéma, šifrování, retence), výjimku alarmových účelů z pozastavení po lhůtě obnovy souhlasu, trvalé odstranění serverové predikce hypoglykémie, párování stresu s CGM proti naivní implementaci, řádek druhého CGM v inventáři zdrojů pacienta a dva čisté výzkumné skripty (M0 citlivost mezer Libre, M3 výběr a sloučení studií). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 88 evidovaných identit: 53 terminálních test cases, 22 vlastních pomocných definic (včetně čtyř fixture a jedné třídy uvnitř případu), 8 registračních kořenů (každý modul jako celek) a 5 vnořených funkcí. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l (v textech testů `mmol/L`), inzulin v U, čas v minutách, hodinách nebo dnech podle testu, stres v bodech 0–100. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu (noční vzorec jako podklad upozornění, účely souhlasu, kterými teče glykémie k alarmu, zápis o vyvolaném alarmu, inventář zdrojů mimo alarmovou cestu) stránka jen popisuje; prahy, lhůty ani okna nehodnotí.

- [CALC-ALARM](../../medicina/alarmy.md) — vazba na alarm je jen tematická; žádný test zde neověřuje doručení ani spuštění alarmu.
- [CALC-NIGHT-HYPO-PATTERN](../../medicina/rizikove-skore-a-nocni-vzorec.md) — noční vzorec, ze kterého podle docstringu mobil skládá upozornění.
- [CALC-NOTIFICATION-ARCHIVE-PAGINATION](../../technika/notifikace-archiv-historie.md) — stránkování a položky historie notifikací.
- [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md) — serverové párování stresu s CGM pro statistiku.
- [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md) — stavy zdrojů pacienta v inventáři dohledu.

Případy, které kontrolují jen text zdroje, existenci souborů, schéma, šifrování, politiku souhlasů nebo výzkumné skripty, vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy v testech uvádějí, z jakých situací a rozhodnutí očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `test_m0_libre_gap_sensitivity.py`

**Zdroj:** `backend/tests/test_m0_libre_gap_sensitivity.py`

Serverový modul čistě kontroluje výzkumný report citlivosti „Track B“ na skutečných datech (skript M0 o mezerách Libre). Vstup skládá helper `_input` z objektů [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24) do `AuditInput`; report počítá `build_sensitivity_report`. Glykémie je v mmol/l, čas v minutách a hodinách. Modul se alarmu přímo netýká; je v dávce alarmů, protože pracuje s mezerami CGM. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul přepisuje fixture `setup_schema` na prázdnou.

### Dohledatelné test cases

<a id="symbol-f240e2e4160e174c"></a>
#### 1. Citlivost obnoví štítky a oddělí rychlou změnu příznaku od štítku

**ID:** `SYMBOL-f240e2e4160e174c` · **Funkce:** `49–64` · **Původní název:** `test_sensitivity_recovers_labels_and_separates_feature_from_label_rapid`

**Příprava:** Vstup `_input()`; `build_sensitivity_report` s prahy mezery `thresholds=(10, 16, 18, 20)` min. Výsledky `threshold_results` test seřadí do slovníku podle `libre_label_path_gap_minutes`.

**Požadovaný assert contract:** Počet `valid_t30_labels` je 0 při mezeře 10 min a 7 při 16, 18 i 20 min. `spacing.within_batch_intervals == 8`, `spacing.candidate_interval_coverage.le_16m.pct == 100.0` a `data_only_recommendation.libre_label_path_gap_minutes == 16.0`. Při 20 min je `session_day_blocks` 0 u `rapid_feature` i u `rapid_label_delta`.

**Meze:** Klíče slovníku jsou z reportu; dotaz `by_gap[10.0]` se v Pythonu shoduje i s klíčem 10. Proč vychází právě 7 štítků, test nedokládá; kontroluje jen výsledek. Alarm ani mobil se netestuje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (výzkumný skript; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-m0-libre-gap-sensitivity"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_m0_libre_gap_sensitivity.py` · **Umístění:** `1–64` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čisté kontroly reportu citlivosti „Track B“ na skutečných datech. Importuje `AuditInput` ze `scripts.m0_data_audit`, `build_sensitivity_report` ze `scripts.m0_libre_gap_sensitivity` a `RawCgmReading` ze `services.cgm_data_contract`; konstanta `UTC`. Nemá `pytestmark` ani asynchronní případy; jediný případ je synchronní.

<a id="symbol-310eb2f15870f070"></a>
#### `setup_schema`

**ID:** `SYMBOL-310eb2f15870f070` · **Umístění:** `16–17` · **Dekorátor:** ř. 15 · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen vrátí řízení; přepisuje stejnojmennou fixture z nečteného `conftest.py`, aby modul nepotřeboval PostgreSQL. Pytest ji použije podle jména; žádný případ ji nevolá.

<a id="symbol-9517f10eccfba196"></a>
#### `_input`

**ID:** `SYMBOL-9517f10eccfba196` · **Umístění:** `20–46` · **Role:** pomocná definice

Bez vstupů. Vrátí `AuditInput(1, "Europe/Prague", …)` s 18 čteními `libre_api`: 9 „kauzálních“ (`causal-0` až `causal-8`, senzor `causal-sensor`) po 15 min od 1. 1. 2026 0:00 UTC s hodnotou 6,0 + index/10 mmol/l a `available_at` rovným času měření; a 9 „dávkových“ (`batch-…`, senzor `batch-sensor`) po 15 min od 2. 1. 2026 0:00 UTC s hodnotou 6,0 mmol/l, které jsou dostupné až společně 3 h po začátku dávky. Bez účinků. Podle výskytu jména ve zdroji ho používá jediný případ modulu.

## Modul 2: `test_m3_hypo_generalization.py`

**Zdroj:** `backend/tests/test_m3_hypo_generalization.py`

Serverový modul čistě kontroluje dva pomocníky výzkumných skriptů M3: výběrový klíč ladění [`_selection_key`](../backend/m3-ladeni-generalizace.md#symbol-bf8d62a338867fec) a výběr jediné studie při slučování externích potvrzení [`_component_study`](../backend/m3-slouceni-externich-potvrzeni.md#symbol-bee279a19e6b2e88). Kandidáta skládá helper `_candidate`. Hodnoty jsou procenta chyby a pokrytí a šířka intervalu v mmol/l. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul přepisuje fixture `setup_schema` na prázdnou.

### Dohledatelné test cases

<a id="symbol-e2d98493abf25a4c"></a>
#### 1. Výběr upřednostní nižší nejhorší chybu před počtem foldů v pásmu

**ID:** `SYMBOL-e2d98493abf25a4c` · **Funkce:** `38–45` · **Původní název:** `test_dev_selection_prioritizes_worst_fold_error_before_fold_count`

**Příprava:** Dva kandidáti z `_candidate`: `lower_error` s nejhorší chybou 7,0 % a 3 foldy v pásmu a `more_in_band` s chybou 8,0 % a 4 foldy. Klíče počítá [`_selection_key`](../backend/m3-ladeni-generalizace.md#symbol-bf8d62a338867fec) pro metody `asymmetric_falling_low_tail025` a `asymmetric_falling_low_tail010`.

**Požadovaný assert contract:** Klíč kandidáta `lower_error` je menší (řadí se dřív) než klíč kandidáta `more_in_band`.

**Meze:** Kandidáti se liší i jménem metody; test neizoluje, která složka klíče rozhodla. Ostatní pole kandidátů jsou shodná. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (výzkumný skript; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-5b9a2269993864f2"></a>
#### 2. Sloučení odmítne vstup s více studiemi MetaboNet

**ID:** `SYMBOL-5b9a2269993864f2` · **Funkce:** `48–69` · **Původní název:** `test_component_study_rejects_pooled_external_input`

**Příprava:** [`_component_study`](../backend/m3-slouceni-externich-potvrzeni.md#symbol-bee279a19e6b2e88) dostane `study_results` se studiemi `DCLP3` a `ShanghaiT1DM-direct`, podruhé s `DCLP3`, `IOBP2` a `ShanghaiT1DM-direct`; hodnoty jsou prázdné slovníky.

**Požadovaný assert contract:** První volání vrátí `"DCLP3"`. Druhé vyvolá `AssertionError` s textem odpovídajícím `one MetaboNet study`.

**Meze:** Proč se `ShanghaiT1DM-direct` do počtu nezapočte, test nedokládá; kontroluje jen výsledek. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (výzkumný skript; přijatá reference je odkázaná v úvodu modulu).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-m3-hypo-generalization"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_m3_hypo_generalization.py` · **Umístění:** `1–69` · **Role:** registrační kořen

Pytest modul jako kořen sběru, bez docstringu modulu. Importuje `_component_study` ze `scripts.m3_hypo_generalization_merge` a `_selection_key` ze `scripts.m3_hypo_generalization_tune`. Nemá `pytestmark`, konstanty ani asynchronní případy.

<a id="symbol-198eaabc3ae41532"></a>
#### `setup_schema`

**ID:** `SYMBOL-198eaabc3ae41532` · **Umístění:** `8–11` · **Dekorátor:** ř. 7 · **Role:** pomocná definice

Fixture s rozsahem `session` (docstring: přepis fixture PostgreSQL celé sady pro tento čistý modul), která jen vrátí řízení. Pytest ji použije podle jména; žádný případ ji nevolá.

<a id="symbol-d8548b23ed581672"></a>
#### `_candidate`

**ID:** `SYMBOL-d8548b23ed581672` · **Umístění:** `14–35` · **Role:** pomocná definice

Klíčové vstupy `worst_hypo_error` (%) a `in_band` (počet foldů). Vrátí slovník kandidáta: `adaptive_gate` se třemi příznaky `True`; `cross_dev_fixed_robustness` s počtem foldů v pásmu, nejhorší absolutní chybou hypo 90% intervalu a pevnými 12,0 a 80,0 % pro chyby zón; `final_profile_dev_sanity` s pokrytím 90,0 % a průměrnou šířkou 4,0 mmol/l. Bez účinků. Podle výskytu jména ve zdroji ho používá 1 z 2 případů modulu (č. 1).

## Modul 3: `test_night_hypo_pattern_smazane_2026_09_26.py`

**Zdroj:** `backend/tests/test_night_hypo_pattern_smazane_2026_09_26.py`

Serverový modul (V3-OPRAVY, 26. 9. 2026) hlídá endpoint nočního vzorce `GET /api/v1/statistics/night-hypo-pattern` ([`get_night_hypo_pattern`](../backend/statistiky-signaly-trendy.md#symbol-ba2f439dbcd48c94)): do vzorce se nesmí započítat glykémie, kterou uživatel smazal, ani bod s časem z budoucnosti, a skutečná nesmazaná hypoglykémie vzorec dál vytvoří. Podle docstringu výsledek čte mobil na pozadí a při `should_alert` posílá upozornění; tuto alarmovou cestu stránka jen popisuje, testy ověřují jen odpověď endpointu. Noci simuluje helper `_vecer_s_hypem` v místním čase Europe/Prague: bolus 4 U ve 20:30 a glykémie 6,5, 3,2 a 6,5 mmol/l ve 22:30, 22:45 a 23:00. Modul má `pytestmark = pytest.mark.db` (marker reálné PostgreSQL podle `backend/pytest.ini`) a čtyři asynchronní případy bez dekorátoru; pytest je spustí díky `asyncio_mode = auto`. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Případy berou fixture `client`, `auth_headers`, `test_user` a `db` jen podle jména.

### Dohledatelné test cases

<a id="symbol-4c8a5147f87968be"></a>
#### 1. Smazaná chybná 3,2 noční vzorec nevytvoří

**ID:** `SYMBOL-4c8a5147f87968be` · **Funkce:** `66–77` · **Původní název:** `test_smazana_chybna_3_2_vzorec_nevytvori`

**Příprava:** Asynchronní případ. `_vecer_s_hypem` pro večer před 2 dny (skutečná 3,2) a před 4 dny se smazanou 3,2 (`hypo_smazane=True`). Potom `GET` na `_URL` s `auth_headers`.

**Požadovaný assert contract:** Stav 200, `pattern_count == 1` a `should_alert is False`.

**Meze:** Docstring uvádí stav před opravou (2 noci a upozornění); test to neověřuje. Doručení upozornění se netestuje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NIGHT-HYPO-PATTERN](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-957b1eb490c1765b"></a>
#### 2. Skutečná hypoglykémie ve dvou nocích vzorec vytvoří

**ID:** `SYMBOL-957b1eb490c1765b` · **Funkce:** `80–87` · **Původní název:** `test_skutecne_hypo_vzorec_vytvori`

**Příprava:** Asynchronní případ. `_vecer_s_hypem` pro večery před 2 a 4 dny, obě 3,2 nesmazané. Potom `GET` na `_URL`.

**Požadovaný assert contract:** `pattern_count == 2` a `should_alert is True`.

**Meze:** Pojistka DK5 podle docstringu. Stavový kód odpovědi tento případ nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NIGHT-HYPO-PATTERN](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-b055b17b26f409ba"></a>
#### 3. Smazaná normální hodnota hypoglykémii nezakryje

**ID:** `SYMBOL-b055b17b26f409ba` · **Funkce:** `90–104` · **Původní název:** `test_smazana_normalni_hodnota_hypo_nezakryje`

**Příprava:** Asynchronní případ. `_vecer_s_hypem` pro večery před 2 a 3 dny (skutečné 3,2); navíc ve večeru před 3 dny smazaná glykémie 8,0 mmol/l ve 22:45:30 (`dexcom_share`, `is_deleted=True`). Potom `GET` na `_URL`.

**Požadovaný assert contract:** `pattern_count == 2` a `should_alert is True`.

**Meze:** Stavový kód odpovědi se nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NIGHT-HYPO-PATTERN](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-af0c7bbfa24c03b9"></a>
#### 4. Glykémie 3,2 z budoucnosti se do vzorce nezapočte

**ID:** `SYMBOL-af0c7bbfa24c03b9` · **Funkce:** `107–140` · **Původní název:** `test_budouci_3_2_se_nezapocte`

**Příprava:** Asynchronní případ. „Teď“ endpointu je dnes 00:20 místního času: třída `_Zmrazeny` nahradí jméno `datetime` v modulu `routers.statistics` přes `monkeypatch`. Večer před 2 dny vytvoří `_vecer_s_hypem` (skutečná 3,2). Včera ve 21:50 bolus 4 U (`NovoRapid`, `novopen6`) a glykémie 3,2 mmol/l v čase „teď“ + 20 min, tedy 00:40, 170 min po bolusu, nesmazaná.

**Požadovaný assert contract:** `pattern_count == 1` a `should_alert is False`.

**Meze:** Zmrazený je jen `datetime` v modulu routeru; data testu (`_den`) se počítají ze skutečného data stroje. Jiné zdroje času v endpointu test nepokrývá. Stavový kód se nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NIGHT-HYPO-PATTERN](../../medicina/rizikove-skore-a-nocni-vzorec.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-night-hypo-pattern-smazane-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_night_hypo_pattern_smazane_2026_09_26.py` · **Umístění:** `1–140` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (V3-OPRAVY, 26. 9. 2026, O93 → B): do 26. 9. vzorec počítal i smazané glykémie a body z budoucnosti; rozhodnutí majitele je vyřadit jen hodnoty, které uživatel sám smazal, a hodnoty, které se ještě nestaly, a alarm neztišit (DK5); proto pojistka se skutečnou 3,2. Docstring uvádí spuštění přes `scripts/dev-sandbox-postgres.sh`. Importuje `routers.statistics` jako `statistics_router` a modely `GlucoseReading` a `InsulinDose`. Má `pytestmark = pytest.mark.db`, konstanty `_URL` a `_TZ` (Europe/Prague) a čtyři asynchronní případy bez dekorátoru, které pytest spustí podle `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-56c495dc8b31d08b"></a>
#### `_den`

**ID:** `SYMBOL-56c495dc8b31d08b` · **Umístění:** `38–41` · **Role:** pomocná definice

Vstup `offset` ve dnech. Vrátí místní půlnoc (Praha) dne dnes − `offset`; „dnes“ bere ze skutečných hodin stroje přes `datetime.now(_TZ)`. Bez účinků. Podle výskytu jména ve zdroji ho používá 2 z 4 případů modulu (č. 3, 4); dále helpery [`_vecer_s_hypem`](#symbol-c8416feeaa5bccaa).

<a id="symbol-c8416feeaa5bccaa"></a>
#### `_vecer_s_hypem`

**ID:** `SYMBOL-c8416feeaa5bccaa` · **Umístění:** `44–63` · **Role:** pomocná definice

Asynchronní helper; vstupy `db`, `uid`, `offset` a klíčové `hypo_smazane` (výchozí `False`) a `hypo_hodnota` (výchozí 3,2 mmol/l; žádný případ jinou hodnotu nepředává). Do večera dne `_den(offset)` přidá bolus 4,0 U (`rapid`, `NovoRapid`, zdroj `novopen6`, `is_prime=False`) ve 20:30 a tři glykémie zdroje `dexcom_share`: 6,5 ve 22:30, `hypo_hodnota` ve 22:45 se smazáním podle `hypo_smazane` a 6,5 ve 23:00, vše `is_calibration=False` a s náhodným idempotenčním klíčem; časy převede do UTC a zavolá `flush`. Účinek: zápis do testovací databáze z fixture `db`. Podle výskytu jména ve zdroji ho používá všech 4 případů modulu.

<a id="symbol-67b75cb5e6ff2d9e"></a>
#### `test_budouci_3_2_se_nezapocte._Zmrazeny`

**ID:** `SYMBOL-67b75cb5e6ff2d9e` · **Umístění:** `114–117` · **Role:** pomocná definice · **Vlastník:** [`test_budouci_3_2_se_nezapocte`](#symbol-af0c7bbfa24c03b9)

Třída uvnitř případu 4, podtřída `datetime`. Přepisuje jen metodu `now`; případ ji dosadí místo jména `datetime` v modulu `routers.statistics`.

<a id="symbol-7a9dcf6d70aae516"></a>
#### `test_budouci_3_2_se_nezapocte._Zmrazeny.now`

**ID:** `SYMBOL-7a9dcf6d70aae516` · **Umístění:** `116–117` · **Dekorátor:** ř. 115 · **Role:** pomocná definice · **Vlastník:** [`test_budouci_3_2_se_nezapocte._Zmrazeny`](#symbol-67b75cb5e6ff2d9e)

Metoda třídy (`@classmethod`) se vstupem `tz`. S časovou zónou vrátí zmrazené „teď“ (dnes 00:20 místního času) převedené do ní; bez zóny vrátí týž místní čas bez `tzinfo`. Případ ji přímo nevolá; podle docstringu případu z ní endpoint bere „teď“ přes dosazené jméno `datetime` (kód routeru se zde nečetl). Komentář `noqa: D401` jen tlumí kontrolu stylu.

## Modul 4: `test_notification_archive_2026_08.py`

**Zdroj:** `backend/tests/test_notification_archive_2026_08.py`

Serverový modul (0063, srpen 2026) hlídá archivaci celého textu notifikací na serveru: kontrakt pro mobil (nová pole jsou volitelná), šifrování titulku a těla a nešifrované pole `extra`, fail-soft bez šifrovacího klíče a dvoustupňovou retenci. Testuje schémata [`NotificationLogIn`](../backend/notifikace-archiv-historie.md#SYMBOL-aecbd31669bd8941), [`NotificationLogOut`](../backend/notifikace-archiv-historie.md#SYMBOL-fedbb91f112aa492), [`NotificationHistoryItem`](../backend/notifikace-archiv-historie.md#SYMBOL-8830e1e0dee0838d) a [`NotificationHistoryPage`](../backend/notifikace-archiv-historie.md#SYMBOL-22c9de9490bfedf9), model [`NotificationLog`](../backend/modely.md#symbol-6d8277884d59f75c), funkce [`_encrypt_text`](../backend/notifikace-archiv-historie.md#SYMBOL-e8508f27baa6147c) a [`_clip`](../backend/notifikace-archiv-historie.md#SYMBOL-5b1fada9e916bebd) routeru notifikací a konstanty `cleanup_tasks`. Zápis notifikace do databáze ani endpoint test nevolá. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul přepisuje fixture `setup_schema` na prázdnou; docstring doporučuje běh s `--noconftest`.

### Dohledatelné test cases

<a id="symbol-77d6274308ae3cb6"></a>
#### 1. Starý tvar požadavku mobilu stále projde validací

**ID:** `SYMBOL-77d6274308ae3cb6` · **Funkce:** `49–63` · **Původní název:** `test_old_client_payload_still_validates`

**Příprava:** [`NotificationLogIn`](../backend/notifikace-archiv-historie.md#SYMBOL-aecbd31669bd8941) jen s původními poli: `type="low"`, `fired_at`, `cgm_value=3.6`, `trend=-0.05`, `threshold=3.9` a `extra={"kind": "insulin_low"}`.

**Požadovaný assert contract:** Validace projde bez výjimky; `title`, `body`, `channel_id`, `is_actionable` a `idempotency_key` jsou `None`.

**Meze:** Pole `client_notification_id` test nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-0c1da0010f8f3b1d"></a>
#### 2. Nový tvar požadavku nese celý text notifikace

**ID:** `SYMBOL-0c1da0010f8f3b1d` · **Funkce:** `66–78` · **Původní název:** `test_new_client_payload_carries_full_text`

**Příprava:** [`NotificationLogIn`](../backend/notifikace-archiv-historie.md#SYMBOL-aecbd31669bd8941) s `type="low"`, titulkem, tělem, `channel_id="glucose_alarms"`, `client_notification_id`, `is_actionable=True` a `idempotency_key`; bez `fired_at`.

**Požadovaný assert contract:** Titulek se vrátí beze změny, `is_actionable is True` a `idempotency_key` se vrátí beze změny.

**Meze:** Tělo, kanál a `client_notification_id` se po validaci nekontrolují. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-663669cdce9e7b47"></a>
#### 3. Položka historie je nadmnožinou položky logu

**ID:** `SYMBOL-663669cdce9e7b47` · **Funkce:** `81–89` · **Původní název:** `test_history_item_extends_log_item_without_breaking_it`

**Příprava:** Jen pole modelů [`NotificationLogOut`](../backend/notifikace-archiv-historie.md#SYMBOL-fedbb91f112aa492), [`NotificationHistoryItem`](../backend/notifikace-archiv-historie.md#SYMBOL-8830e1e0dee0838d) a [`NotificationHistoryPage`](../backend/notifikace-archiv-historie.md#SYMBOL-22c9de9490bfedf9) (`model_fields`).

**Požadovaný assert contract:** Množina polí `NotificationLogOut` je podmnožinou polí `NotificationHistoryItem`; položka historie má `title`, `body`, `channel_id`, `is_actionable` a `extra`; stránka historie má `items`, `total`, `limit`, `offset` a `has_more`.

**Meze:** Typy polí a endpoint `/history` se nekontrolují. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-ARCHIVE-PAGINATION](../../technika/notifikace-archiv-historie.md).

<a id="symbol-1cf182ccc1bdbba5"></a>
#### 4. Model má sloupce textu a metadat

**ID:** `SYMBOL-1cf182ccc1bdbba5` · **Funkce:** `92–104` · **Původní název:** `test_model_has_text_and_metadata_columns`

**Příprava:** Jen sloupce tabulky [`NotificationLog`](../backend/modely.md#symbol-6d8277884d59f75c) (`__table__.columns`).

**Požadovaný assert contract:** Sloupce `title`, `body`, `channel_id`, `client_notification_id`, `is_actionable` a `idempotency_key` existují; `title`, `body`, `channel_id`, `idempotency_key` a `is_actionable` mají `nullable is True`.

**Meze:** Nulovatelnost `client_notification_id` ani typy sloupců test nekontroluje. Migrace databáze se nečte. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-678520ce51808b11"></a>
#### 5. Idempotenční index je unikátní a částečný

**ID:** `SYMBOL-678520ce51808b11` · **Funkce:** `107–115` · **Původní název:** `test_idempotency_index_is_unique_and_partial`

**Příprava:** Jen indexy tabulky [`NotificationLog`](../backend/modely.md#symbol-6d8277884d59f75c) (`__table__.indexes`).

**Požadovaný assert contract:** Index `ux_notification_log_user_idem` existuje, má `unique is True` a jeho podmínka pro PostgreSQL obsahuje text `idempotency_key IS NOT NULL`. Retenční index `ix_notification_log_created_at` existuje.

**Meze:** Sloupce indexů test nekontroluje; jméno naznačuje uživatele a klíč. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-58b1469487845c4a"></a>
#### 6. Titulek a tělo se ukládají zašifrované

**ID:** `SYMBOL-58b1469487845c4a` · **Funkce:** `120–128` · **Původní název:** `test_title_and_body_are_encrypted_at_rest`

**Příprava:** Fixture `crypto_key` (platný klíč Fernet v nastavení). Čeština s mmol/L a gramy jako prostý text; [`_encrypt_text`](../backend/notifikace-archiv-historie.md#SYMBOL-e8508f27baa6147c) ho zašifruje.

**Požadovaný assert contract:** Token není `None`, prostý text v tokenu není, [`looks_like_token`](../backend/bezpecnost-zaklad.md#symbol-595142ce5d85988b) token pozná a [`decrypt_str`](../backend/bezpecnost-zaklad.md#symbol-1741304a6e9096b1) vrátí původní text.

**Meze:** Ověřuje funkci šifrování, ne skutečný zápis do databáze. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-5d488653ba924692"></a>
#### 7. Staré nešifrované řádky jdou dál číst

**ID:** `SYMBOL-5d488653ba924692` · **Funkce:** `131–135` · **Původní název:** `test_legacy_plaintext_rows_still_read`

**Příprava:** Fixture `crypto_key`. [`decrypt_str`](../backend/bezpecnost-zaklad.md#symbol-1741304a6e9096b1) dostane krátký prostý text a `None`.

**Požadovaný assert contract:** Prostý text se vrátí beze změny a `None` zůstane `None`.

**Meze:** Skutečné staré řádky databáze se nečtou. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-537ed0fd26012d47"></a>
#### 8. Pole extra zůstává nešifrované a dotazovatelné

**ID:** `SYMBOL-537ed0fd26012d47` · **Funkce:** `138–147` · **Původní název:** `test_extra_stays_queryable_plaintext`

**Příprava:** Typ sloupce `extra` modelu [`NotificationLog`](../backend/modely.md#symbol-6d8277884d59f75c) a text zdrojového souboru routeru notifikací (`notif.__file__`).

**Požadovaný assert contract:** Sloupec `extra` je typu `JSONB`; zdroj routeru obsahuje `extra=body.extra`, `_encrypt_text(_clip(body.title))` a `_encrypt_text(_clip(body.body))`. Kontroluje text zdrojového souboru, ne chování za běhu.

**Meze:** Podřetězce mohou stát i v komentáři; test nerozlišuje kód a komentář. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-747ae77bb678e69a"></a>
#### 9. Bez šifrovacího klíče se text zahodí bez výjimky

**ID:** `SYMBOL-747ae77bb678e69a` · **Funkce:** `152–158` · **Původní název:** `test_missing_key_never_kills_the_alarm_record`

**Příprava:** Přes `monkeypatch` prázdné `data_encryption_key_setting`, `credentials_encryption_key` a `garmin_encryption_key` (poslední dva s `raising=False`). [`_encrypt_text`](../backend/notifikace-archiv-historie.md#SYMBOL-e8508f27baa6147c) dostane krátký titulek.

**Požadovaný assert contract:** Volání skončí bez výjimky a vrátí `None` (text se zahodí, neuloží se nezašifrovaný).

**Meze:** Název a docstring mluví o zápisu o vyvolaném alarmu; test ověřuje jen návrat `None` bez výjimky, zápis řádku do databáze nevolá. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-2900f48e4ffa9ab5"></a>
#### 10. Ořez textu normalizuje vstup

**ID:** `SYMBOL-2900f48e4ffa9ab5` · **Funkce:** `161–165` · **Původní název:** `test_clip_normalizes_input`

**Příprava:** [`_clip`](../backend/notifikace-archiv-historie.md#SYMBOL-5b1fada9e916bebd) dostane `None`, tři mezery, text s mezerami okolo a řetězec 9 999 znaků.

**Požadovaný assert contract:** `None` i samé mezery dají `None`, okrajové mezery se odstraní a dlouhý text se zkrátí přesně na `MAX_TEXT_CHARS` znaků (podle reference [`_clip`](../backend/notifikace-archiv-historie.md#SYMBOL-5b1fada9e916bebd) je to 2 000).

**Meze:** Hodnotu konstanty test neuvádí; porovnává jen s ní. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

<a id="symbol-b081c6c64e1eb926"></a>
#### 11. Retence vymaže text, typovaný řádek ponechá

**ID:** `SYMBOL-b081c6c64e1eb926` · **Funkce:** `170–180` · **Původní název:** `test_retention_policy_keeps_typed_signal_but_scrubs_text`

**Příprava:** Konstanty modulu `cleanup_tasks` a text jeho zdrojového souboru.

**Požadovaný assert contract:** `NOTIFICATION_TEXT_RETENTION_DAYS` je větší než 0, `NOTIFICATION_LOG_RETENTION_DAYS == 0`; zdroj obsahuje `await cleanup_notification_log()`. Třetí aserce porovnává [`cleanup_notification_log`](../backend/uklid-dat.md#symbol-d9c1938896cb29c5) s n-ticí, která obsahuje jen ji samu; je pravdivá, pokud atribut existuje.

**Meze:** Docstring uvádí výmaz textu po roce; test kontroluje jen kladnou lhůtu, ne 365 dní. Volání podřetězcem může stát i v komentáři. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje schéma, šifrování nebo retenci, ne výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-notification-archive-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_notification_archive_2026_08.py` · **Umístění:** `1–180` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (0063, srpen 2026): archivace celého textu notifikací na serveru jako podklad pro model a studii; hlídá kontrakt pro mobil, šifrování a fail-soft. Před importy aplikace nastaví `os.environ.setdefault` tři proměnné prostředí na testovací hodnoty (hodnoty se neopisují). Importuje `Fernet`, `cleanup_tasks`, `settings`, `NotificationLog`, router notifikací jako `notif` a `field_crypto`. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-ec121014d71df414"></a>
#### `setup_schema`

**ID:** `SYMBOL-ec121014d71df414` · **Umístění:** `34–36` · **Dekorátor:** ř. 33 · **Role:** pomocná definice

Fixture s rozsahem `session` (docstring: prázdný přepis, modul nepotřebuje PostgreSQL), která jen vrátí řízení. Pytest ji použije podle jména; žádný případ ji nevolá.

<a id="symbol-add5972cc3497f31"></a>
#### `crypto_key`

**ID:** `SYMBOL-add5972cc3497f31` · **Umístění:** `40–44` · **Dekorátor:** ř. 39 · **Role:** pomocná definice

Fixture (docstring: dodá platný klíč Fernet pro šifrování na úrovni aplikace, D-02). Vygeneruje klíč, přes `monkeypatch` ho dosadí do `settings.data_encryption_key_setting` a vrátí ho. Podle jména parametru ji používají případy č. 6 a 7.

## Modul 5: `test_predict_hypo_zustava_smazany_2026_09_16.py`

**Zdroj:** `backend/tests/test_predict_hypo_zustava_smazany_2026_09_16.py`

Serverový modul hlídá, že zrušený endpoint `GET /predict-hypo` a jeho služba `services/hypo_prediction_service.py` zůstanou smazané (AUD-05, rozhodnutí majitele 16. 9. a 23. 9. 2026), dokud se nevrátí s opravou podle mobilního vzoru. Všechny případy čtou jen soubory repozitáře jako text; aplikaci neimportují a predikci nepočítají. Cesty odvozuje od umístění testu (`REPO`, `ROUTER`, `SERVICES`, `SLUZBA`). Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje. Pod `if __name__ == "__main__"` má vlastní spouštění bez pytestu.

### Dohledatelné test cases

<a id="symbol-bef155e01f0fa2d8"></a>
#### 1. Router kalkulačky existuje

**ID:** `SYMBOL-bef155e01f0fa2d8` · **Funkce:** `59–62` · **Původní název:** `test_router_existuje`

**Příprava:** Soubor `ROUTER` = `backend/routers/bolus_calculator.py`.

**Požadovaný assert contract:** Soubor existuje a jeho text obsahuje `bolus-calculator`. Pozitivní kontrola, aby další testy neprošly naprázdno. Kontroluje text zdrojového souboru, ne chování za běhu.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ kontroluje jen soubory a text zdroje).

<a id="symbol-11e1e5e2b9033fb4"></a>
#### 2. Routa /predict-hypo je pryč

**ID:** `SYMBOL-11e1e5e2b9033fb4` · **Funkce:** `65–77` · **Původní název:** `test_routa_predict_hypo_je_pryc`

**Příprava:** Text souboru `ROUTER`.

**Požadovaný assert contract:** Text neobsahuje řetězec `"/predict-hypo"` včetně uvozovek, tedy registraci cesty; zmínka bez uvozovek v komentáři test neshodí. Kontroluje text zdrojového souboru, ne chování za běhu.

**Meze:** Registraci cesty jiným zápisem (bez uvozovek nebo v jiném souboru) tento případ nepozná. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ kontroluje jen soubory a text zdroje).

<a id="symbol-56e282448a8c0f5d"></a>
#### 3. Důvod smazání zůstal v kódu

**ID:** `SYMBOL-56e282448a8c0f5d` · **Funkce:** `80–90` · **Původní název:** `test_duvod_smazani_zustal_v_kodu`

**Příprava:** Text souboru `ROUTER`.

**Požadovaný assert contract:** Text obsahuje `AUD-05` i `predict-hypo`. Kontroluje text zdrojového souboru, ne chování za běhu.

**Meze:** Kde přesně a v jakém kontextu text stojí, test nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ kontroluje jen soubory a text zdroje).

<a id="symbol-e5c409a2ee72f8a6"></a>
#### 4. Adresář služeb existuje a není prázdný

**ID:** `SYMBOL-e5c409a2ee72f8a6` · **Funkce:** `93–108` · **Původní název:** `test_adresar_sluzeb_existuje_a_neni_prazdny`

**Příprava:** Adresář `SERVICES` = `backend/services`.

**Požadovaný assert contract:** Adresář existuje, obsahuje víc než 5 souborů `*.py` a mezi nimi `bolus_calculator_service.py`. Měřidlo pro případ 5, aby „soubor chybí“ neznamenalo „nemám kde hledat“.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ kontroluje jen soubory a text zdroje).

<a id="symbol-5282e7a87860735e"></a>
#### 5. Soubor služby predikce je pryč

**ID:** `SYMBOL-5282e7a87860735e` · **Funkce:** `111–122` · **Původní název:** `test_soubor_sluzby_je_pryc`

**Příprava:** Cesta `SLUZBA` = `backend/services/hypo_prediction_service.py`.

**Požadovaný assert contract:** Soubor neexistuje.

**Meze:** Službu pod jiným jménem nepozná; to pokrývá jen hledání jmen v případě 6. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ kontroluje jen soubory a text zdroje).

<a id="symbol-813d9ac44c0cb98f"></a>
#### 6. Žádný soubor backendu na službu nesahá

**ID:** `SYMBOL-813d9ac44c0cb98f` · **Funkce:** `145–179` · **Původní název:** `test_zadny_backend_soubor_sluzbu_neimportuje`

**Příprava:** Prochází soubory `*.py` pod `backend/` přes `_backend_py_soubory` (bez `.venv*`, `__pycache__` a `node_modules`) kromě tohoto testu; čte je s `errors="ignore"` a soubory s `OSError` přeskočí. Před hledáním zahodí řádky, které po odsazení začínají `#`.

**Požadovaný assert contract:** Prohledaných souborů je víc než 50 a v žádném nezbylo `hypo_prediction_service` ani `predict_hypo`.

**Meze:** Komentář v testu říká, že komentář vysvětlující smazání test neshodí; kód ale zahodí jen celé řádky začínající `#`. Komentář za kódem na témže řádku a text v docstringu se dál prohledává. Platí kód (FIND-D3-1321). Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ kontroluje jen soubory a text zdroje).

<a id="symbol-df25ca614412b859"></a>
#### 7. Endpoint nikdo nevolá z mobilu ani widgetu

**ID:** `SYMBOL-df25ca614412b859` · **Funkce:** `203–242` · **Původní název:** `test_nikdo_endpoint_nevola`

**Příprava:** Prochází `mobile/lib` a `garmin-widget` (chybějící kořen přeskočí), soubory `.dart`, `.mc` a `.xml`; text projde přes `_bez_komentaru`. Složka `docs/` se záměrně neprochází.

**Požadovaný assert contract:** Prohledaných souborů je víc než 50 a v žádném nezbyl řetězec `predict-hypo`.

**Meze:** Docstring říká, že od 17. 9. platí totéž pro komentáře v kódu; `_bez_komentaru` ale zahodí jen celé řádky `//` a bloky `<!-- -->`, komentář za kódem ani blok `/* */` ne. Platí kód (FIND-D3-1321). Spodní mez 50 souborů hlídá neúplnou kopii repozitáře. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ kontroluje jen soubory a text zdroje).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-predict-hypo-zustava-smazany-2026-09-16"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_predict_hypo_zustava_smazany_2026_09_16.py` · **Umístění:** `1–272` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: endpoint `GET /predict-hypo` byl smazán 16. 9. 2026 (AUD-05), protože neměl volajícího a počítal rozbitá čísla (okno bez kontroly stáří, bez filtru smazaných a kalibračních hodnot, predikce bez ořezu, z ní gramy sacharidů); 23. 9. 2026 zmizela i služba. Vrátit se smí jen po opravě podle mobilního vzoru, s kontrolou čerstvosti po zdrojích a se smazáním tohoto testu. Má `from __future__ import annotations` a konstanty `REPO`, `ROUTER`, `SERVICES` a `SLUZBA`. Nemá `pytestmark` ani fixture. Blok `if __name__ == "__main__"` spustí funkce `test_*` seřazené podle jména bez pytestu, vypíše výsledek a skončí kódem 1 při `AssertionError`; jiné výjimky nezachytí. Konec souboru tvoří komentářové řádky.

<a id="symbol-2206a4b536117a16"></a>
#### `_backend_py_soubory`

**ID:** `SYMBOL-2206a4b536117a16` · **Umístění:** `125–142` · **Role:** pomocná definice

Generátor; vstup `koren`. Projde strom přes `os.walk`, vynechá adresáře začínající `.venv` a adresáře `__pycache__` a `node_modules` a vydá cesty souborů s příponou `.py`. Docstring (25. 9. 2026): `rglob` dřív sestupoval do virtuálních prostředí a test nedoběhl v limitu. Bez účinků. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 6).

<a id="symbol-cdfe0cff08133d7c"></a>
#### `_bez_komentaru`

**ID:** `SYMBOL-cdfe0cff08133d7c` · **Umístění:** `182–200` · **Role:** pomocná definice

Vstup: text zdroje. Odstraní bloky `<!-- … -->` (i přes víc řádků) a řádky, které po odsazení začínají `//` (tedy i `///`); ostatní řádky spojí. Docstring (17. 9. 2026): dřív test hlásil jako volajícího komentář, který smazání vysvětloval; ořez smí jen ubrat text. Bez účinků. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 7).

## Modul 6: `test_reconsent_varianta_c_neumlci_alarm_2026_09_18.py`

**Zdroj:** `backend/tests/test_reconsent_varianta_c_neumlci_alarm_2026_09_18.py`

Serverový modul (18. 9. 2026) hlídá variantu C obnovy souhlasu: pozastavení zpracování po lhůtě nesmí zasáhnout účely, kterými teče glykémie k alarmu (`care_analytics`, `third_party_integrations`), seznam zastavitelných účelů je pozitivní výčet, lhůta je 10 dní a celé chování je ve výchozím stavu vypnuté. Testuje [`smi_se_zastavit`](../backend/souhlasy-lhuta.md#symbol-bffcb1f609d6c0a5), [`prehled`](../backend/souhlasy-lhuta.md#symbol-7340cef02b488f9b) a mapy `ZASTAVITELNE_PO_LHUTE` a `NIKDY_NEZASTAVOVAT` modulu `services/reconsent_policy.py` a nastavení [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e). Alarmovou cestu stránka jen popisuje. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-02c429e0760351bf"></a>
#### 1. Alarmový účel se nikdy nesmí zastavit

**ID:** `SYMBOL-02c429e0760351bf` · **Funkce:** `47–63` · **Dekorátor:** ř. 46 · **Původní název:** `test_alarmovy_ucel_se_nikdy_nesmi_zastavit`

**Příprava:** Parametrizace `ucel` přes modulovou konstantu `_ALARMOVA_CESTA`: 2 instance (`care_analytics`, `third_party_integrations`).

**Požadovaný assert contract:** [`smi_se_zastavit`](../backend/souhlasy-lhuta.md#symbol-bffcb1f609d6c0a5) vrátí pro účel nepravdu a účel je klíčem mapy `NIKDY_NEZASTAVOVAT`.

**Meze:** Docstring ho označuje za nejdůležitější test souboru. Že tyto dva účely opravdu nesou data k alarmu, test nedokládá; seznam je zadaný ručně (komentář: jmenovitě, ne odvozeně). Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje politiku souhlasů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-795ec90a0c22c887"></a>
#### 2. Seznam je pozitivní výčet; neznámý účel se nezastaví

**ID:** `SYMBOL-795ec90a0c22c887` · **Funkce:** `66–74` · **Původní název:** `test_seznam_je_pozitivni_vycet_a_neznamy_ucel_se_nezastavi`

**Příprava:** [`smi_se_zastavit`](../backend/souhlasy-lhuta.md#symbol-bffcb1f609d6c0a5) dostane neexistující jméno účelu a prázdný řetězec.

**Požadovaný assert contract:** Obě volání vrátí `False`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje politiku souhlasů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-4bdf300b473db40d"></a>
#### 3. Zastavitelné a zakázané účely existují

**ID:** `SYMBOL-4bdf300b473db40d` · **Funkce:** `77–89` · **Původní název:** `test_kazdy_zastavitelny_ucel_opravdu_existuje`

**Příprava:** Mapy `ZASTAVITELNE_PO_LHUTE` a `NIKDY_NEZASTAVOVAT` a kanonická množina `CONSENT_PURPOSE_SET`.

**Požadovaný assert contract:** Ani jedna mapa nemá klíč mimo `CONSENT_PURPOSE_SET`.

**Meze:** Že se mapy nepřekrývají, test nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje politiku souhlasů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-eb6dbbdb1493d0ff"></a>
#### 4. Ke každému účelu je rozhodnutí a důvod

**ID:** `SYMBOL-eb6dbbdb1493d0ff` · **Funkce:** `92–112` · **Původní název:** `test_kazdy_ucel_ma_rozhodnuti_a_duvod`

**Příprava:** Výsledek [`prehled`](../backend/souhlasy-lhuta.md#symbol-7340cef02b488f9b).

**Požadovaný assert contract:** Klíče přehledu se rovnají `CONSENT_PURPOSE_SET` a u žádného účelu nemá `duvod` v textu „nikdo o tomhle účelu nerozhodl“.

**Meze:** Obsah důvodů se jinak nehodnotí. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje politiku souhlasů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-e79e53393d420301"></a>
#### 5. Lhůta obnovy souhlasu je 10 dní

**ID:** `SYMBOL-e79e53393d420301` · **Funkce:** `115–128` · **Původní název:** `test_lhuta_je_deset_dni_protoze_to_nekdo_rozhodl`

**Příprava:** Uvnitř testu import instance `settings` z `config`.

**Požadovaný assert contract:** `settings.reconsent_lhuta_dnu == 10`.

**Meze:** Kontroluje načtenou instanci nastavení v prostředí testu, ne výchozí hodnotu deklarace [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e). Hláška odkazuje na právní dokument, který se zde nečetl. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje politiku souhlasů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-09f71250eccc198d"></a>
#### 6. Varianta C je ve výchozím stavu vypnutá

**ID:** `SYMBOL-09f71250eccc198d` · **Funkce:** `131–143` · **Původní název:** `test_varianta_c_je_vypnuta_dokud_ji_clovek_nezapne`

**Příprava:** Uvnitř testu import třídy [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) z `config`.

**Požadovaný assert contract:** Výchozí hodnota pole `reconsent_zastavit_po_lhute` v `Settings.model_fields` je `False`.

**Meze:** Kontroluje deklaraci, ne hodnotu v konkrétní instalaci nebo proměnné prostředí. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje politiku souhlasů, ne výpočet nad glykemickými hodnotami).

<a id="symbol-8e301796f1240421"></a>
#### 7. Politika nesahá na alarmovou cestu ani importem

**ID:** `SYMBOL-8e301796f1240421` · **Funkce:** `146–159` · **Původní název:** `test_politika_nesaha_na_alarmovou_cestu_ani_importem`

**Příprava:** Text souboru `backend/services/reconsent_policy.py`; prohledává se jen část za druhým výskytem `"""` (`split('"""', 2)[-1]`), tedy za docstringem modulu.

**Požadovaný assert contract:** V té části není `integrations_disconnect`, `require_consent`, `db.` ani `await `. Kontroluje text zdrojového souboru, ne chování za běhu.

**Meze:** Další docstringy a komentáře v kódu se prohledávají také. Chování při importu se nespouští. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ ověřuje politiku souhlasů, ne výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-reconsent-varianta-c-neumlci-alarm-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_reconsent_varianta_c_neumlci_alarm_2026_09_18.py` · **Umístění:** `1–159` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (18. 9. 2026): majitel zvolil variantu C (po lhůtě 10 dní zastavit zpracování pro daný účel) s výjimkou pro alarmy; alarm nesou dva účely (`care_analytics` zamyká příjem glykémií, `third_party_integrations` připojení a čtení CGM); soubor hlídá čtyři body (výjimka, pozitivní výčet, vypnuto ve výchozím stavu, lhůta 10 dní). Importuje `CONSENT_PURPOSE_SET` z `models.consent_purpose` a `services.reconsent_policy` jako `politika`. Konstanty `_BACKEND` (složka `backend`) a `_ALARMOVA_CESTA` (2 účely, zadané jmenovitě). Nemá `pytestmark`, fixture ani asynchronní případy.

## Modul 7: `test_stress_cgm_pairing.py`

**Zdroj:** `backend/tests/test_stress_cgm_pairing.py`

Serverový modul (AUDIT-FIX 2026-06 a 2026-07) dokládá, že služba [`pair_stress_with_cgm`](../backend/statistiky-cgm-api.md#symbol-6206ff2846553474) páruje stres s nejbližší hodnotou CGM stejně jako původní naivní smyčky, které test opisuje jako orákula: `naive_pair` za smyčku routeru [`get_stress_cgm`](../backend/statistiky-cgm-api.md#symbol-693f19f61fd9c316) (podle orákula okno 7,5 min a CGM zaokrouhlené na 2 místa) a `naive_pair_export_report` za smyčku exportu reportu [`calc_stress_cgm_corr`](../backend/report-vzorce-a-stres.md#symbol-9f0f060b479a825d) (podle orákula okno 450 s a surová hodnota). Čas je v minutách od `BASE` = 1. 6. 2026 12:00 UTC, glykémie v mmol/l, stres 0–100. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje; docstring doporučuje běh s `--noconftest`.

### Dohledatelné test cases

<a id="symbol-5c2a20b797aea331"></a>
#### 1. Prázdné vstupy dají prázdný výsledek

**ID:** `SYMBOL-5c2a20b797aea331` · **Funkce:** `40–43` · **Původní název:** `test_empty_inputs`

**Příprava:** [`pair_stress_with_cgm`](../backend/statistiky-cgm-api.md#symbol-6206ff2846553474) bez stresu i CGM, se stresem bez CGM a s CGM bez stresu.

**Požadovaný assert contract:** Všechna tři volání vrátí prázdný seznam.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-2ba0d0ae782a0d75"></a>
#### 2. Páruje v okně, mimo okno ne

**ID:** `SYMBOL-2ba0d0ae782a0d75` · **Funkce:** `46–53` · **Původní název:** `test_within_and_outside_window`

**Příprava:** CGM v čase 0 min (5,5) a 10 min (7,0). Stres 40,0 v 5 min, podruhé ve 20 min.

**Požadovaný assert contract:** Stres v 5 min dostane 5,5 (oba sousedé jsou 5 min daleko a vyhraje dřívější). Stres ve 20 min nedostane nic (nejbližší je 10 min daleko).

**Meze:** Výchozí okno služby test neuvádí číslem; komentář mluví o 7,5 min. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-b39bea9ef18785ac"></a>
#### 3. Hranice 7,5 min se započítá

**ID:** `SYMBOL-b39bea9ef18785ac` · **Funkce:** `56–59` · **Původní název:** `test_boundary_exactly_7_5_min_inclusive`

**Příprava:** CGM 6,0 v čase 0; stres 50,0 v 7,5 min.

**Požadovaný assert contract:** Výsledek je jeden pár (čas stresu, 50,0, 6,0); hranice je včetně.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-1a5dc0be99962e13"></a>
#### 4. Při remíze vyhraje dřívější CGM

**ID:** `SYMBOL-1a5dc0be99962e13` · **Funkce:** `62–66` · **Původní název:** `test_tie_prefers_earlier_cgm_like_min`

**Příprava:** CGM 4,0 v čase 0 a 9,0 v 10 min; stres 33,0 v 5 min.

**Požadovaný assert contract:** Pár dostane 4,0.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-466d52ff35b38012"></a>
#### 5. Hodnota CGM se zaokrouhlí na 2 místa

**ID:** `SYMBOL-466d52ff35b38012` · **Funkce:** `69–72` · **Původní název:** `test_rounding_matches`

**Příprava:** CGM 5,55555 v čase 0; stres 20,0 v 1 min.

**Požadovaný assert contract:** Pár dostane 5,56.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-99edb32dc598714b"></a>
#### 6. Služba dává totéž co naivní párování

**ID:** `SYMBOL-99edb32dc598714b` · **Funkce:** `77–90` · **Dekorátor:** ř. 76 · **Původní název:** `test_equivalence_with_naive`

**Příprava:** Parametrizace `seed` přes `range(40)`: 40 instancí. `random.Random(seed)`: 1–60 CGM v různých celých minutách 0–599 (seřazeno) s hodnotou 2,5–18,0 zaokrouhlenou na 2 místa a 0–40 stresových bodů v celých minutách −30 až 630 (seřazeno) s hodnotou 0–100 na 1 místo.

**Požadovaný assert contract:** Výsledek [`pair_stress_with_cgm`](../backend/statistiky-cgm-api.md#symbol-6206ff2846553474) se rovná výsledku `naive_pair`.

**Meze:** Shoda platí jen pro vygenerované vstupy; jejich obsah test neuvádí. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-STATISTICS-CGM-API](../../technika/statistiky-cgm-api.md).

<a id="symbol-0ac18dd6a7323934"></a>
#### 7. Bez zaokrouhlení zůstane surová hodnota

**ID:** `SYMBOL-0ac18dd6a7323934` · **Funkce:** `118–125` · **Původní název:** `test_round_none_preserves_raw_values`

**Příprava:** CGM 5,5555555 v čase 0; stres 20,0 v 1 min.

**Požadovaný assert contract:** `_pairs_via_service` (s `round_ndigits=None`) vrátí pár (20,0, 5,5555555); výchozí volání [`pair_stress_with_cgm`](../backend/statistiky-cgm-api.md#symbol-6206ff2846553474) dá u téhož páru 5,56.

**Meze:** Pearsonovo r ani výstup exportu se nepočítá. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (cesta exportu reportu; přijatá reference [`calc_stress_cgm_corr`](../backend/report-vzorce-a-stres.md#symbol-9f0f060b479a825d)).

<a id="symbol-021130985772e5a1"></a>
#### 8. Bez CGM nevznikne žádný pár

**ID:** `SYMBOL-021130985772e5a1` · **Funkce:** `128–130` · **Původní název:** `test_empty_cgm_matches_original_default_none`

**Příprava:** `_pairs_via_service` se stresem 10,0 v čase 0 a prázdným CGM.

**Požadovaný assert contract:** Výsledek je prázdný seznam.

**Meze:** Původní smyčku s `default=None` tento případ nevolá; jen komentář ji popisuje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (cesta exportu reportu; přijatá reference [`calc_stress_cgm_corr`](../backend/report-vzorce-a-stres.md#symbol-9f0f060b479a825d)).

<a id="symbol-3def79916f6c25e4"></a>
#### 9. Páry exportu se shodují s původní smyčkou

**ID:** `SYMBOL-3def79916f6c25e4` · **Funkce:** `134–152` · **Dekorátor:** ř. 133 · **Původní název:** `test_export_report_pairs_byte_stable`

**Příprava:** Parametrizace `seed` přes `range(40)`: 40 instancí. `random.Random(1000 + seed)`: 1–60 CGM v různých celých minutách 0–599 s nezaokrouhlenou hodnotou 2,5–18,0 a 0–40 stresových bodů v celých minutách −30 až 630; ke každé minutě stresu se s pravděpodobností 0,5 přičte 0,5 min. Stres zaokrouhlený na 1 místo.

**Požadovaný assert contract:** `_pairs_via_service` se rovná výsledku `naive_pair_export_report`.

**Meze:** Porovnává rovnost hodnot v Pythonu, ne bajty. Komentář mluví o „vynucených remízách“; kód remízu nevynutí, vznikne jen tam, kde náhodné minuty CGM leží vůči stresu ve stejné vzdálenosti (u bodu posunutého o 0,5 min tehdy, když nejbližší dřívější a nejbližší pozdější CGM leží stejně daleko, např. v minutách m a m + 1 nebo m − 1 a m + 2). Platí kód (FIND-D3-1320). Zda v 40 instancích nějaká remíza nastane, se bez běhu neví. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (cesta exportu reportu; přijatá reference [`calc_stress_cgm_corr`](../backend/report-vzorce-a-stres.md#symbol-9f0f060b479a825d)).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-stress-cgm-pairing"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_stress_cgm_pairing.py` · **Umístění:** `1–152` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (AUDIT-FIX 2026-06): záchranná síť, že nové párování s `bisect` ve službě `services.stress_cgm` dává stejný výsledek jako původní naivní O(n×m) hledání v routeru `statistics.get_stress_cgm`; spouštět bez databáze s `--noconftest`. Druhá část (AUDIT-FIX 2026-07) hlídá přepojení exportu reportu na službu s `round_ndigits=None`. Importuje `random`, `pytest` a `pair_stress_with_cgm`; konstanta `BASE`. Nemá `pytestmark` ani asynchronní případy a fixture `setup_schema` nepřepisuje.

<a id="symbol-2beec6713dcebcf2"></a>
#### `naive_pair`

**ID:** `SYMBOL-2beec6713dcebcf2` · **Umístění:** `19–29` · **Role:** pomocná definice

Orákulum (komentář: doslovná replika původní naivní implementace z routeru). Vstupy: body stresu, body CGM a `max_diff_min` (výchozí 7,5 min). Ke každému stresu najde `min` s klíčem absolutního rozdílu v sekundách (při shodě vyhraje první, tedy dřívější CGM), převede rozdíl na minuty a při rozdílu nejvýš `max_diff_min` přidá trojici (čas stresu, stres, CGM zaokrouhlené na 2 místa). S prázdným CGM by `min` vyvolal `ValueError`; případ 6 má vždy aspoň jedno CGM. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 6).

<a id="symbol-b6f033e51d8983fa"></a>
#### `_ts`

**ID:** `SYMBOL-b6f033e51d8983fa` · **Umístění:** `35–36` · **Role:** pomocná definice

Vstup: minuty (i desetinné nebo záporné). Vrátí `BASE` posunuté o zadané minuty. Bez účinků. Podle výskytu jména ve zdroji ho používá všech 9 případů modulu.

<a id="symbol-f94d3683a9b7c547"></a>
#### `naive_pair_export_report`

**ID:** `SYMBOL-f94d3683a9b7c547` · **Umístění:** `98–108` · **Role:** pomocná definice

Orákulum exportu (docstring: doslovná replika původní smyčky z `export_report.calc_stress_cgm_corr`, bez zaokrouhlení). Vstupy: body Garmin stresu, body CGM a `max_diff_s` (výchozí 450 s). Ke každému stresu najde `min` s `default=None`; když nějaké CGM existuje a rozdíl je nejvýš 450 s, přidá dvojici (stres, surová hodnota CGM). Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 9).

<a id="symbol-3380a60f9f40a570"></a>
#### `_pairs_via_service`

**ID:** `SYMBOL-3380a60f9f40a570` · **Umístění:** `111–115` · **Role:** pomocná definice

Nová cesta exportu podle docstringu: zavolá `pair_stress_with_cgm(stress, cgm, max_diff_min=7.5, round_ndigits=None)` a z trojic ponechá dvojice (stres, CGM). Bez účinků. Podle výskytu jména ve zdroji ho používá 3 z 9 případů modulu (č. 7, 8, 9).

## Modul 8: `test_t1d_libre_u_dexcom_2026_09_29.py`

**Zdroj:** `backend/tests/test_t1d_libre_u_dexcom_2026_09_29.py`

Serverový modul (T1-28, tester 1, 29. 9. 2026) hlídá inventář zdrojů pacienta pro dohled: chybějící Libre u pacienta s Dexcomem (a naopak) má být `not_expected` s detekcí `other_cgm`, ne `unknown`, a nic, co stav zná (selhaná sonda, záměr, data, spojení), se nepřebíjí. Volá [`classify_source`](../backend/pacientske-zdroje.md#symbol-4fa580eda2c8124e), [`collect_for_user`](../backend/pacientske-zdroje.md#symbol-c2a6d553d773893c) a [`apply_other_cgm`](../backend/pacientske-zdroje.md#symbol-74d70d0dcddce2b3) služby `patient_sources_service` vůči pevnému `NOW` = 29. 9. 2026 21:00 UTC. Podle docstringu se alarmová cesta (`policy.CGM_INGEST_SOURCES`) nemění; případ 12 to ověřuje jen textem jedné funkce. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-7daf71bea8b33a62"></a>
#### 1. Libre u pacienta s Dexcom Share není „nevíme“

**ID:** `SYMBOL-7daf71bea8b33a62` · **Funkce:** `84–95` · **Původní název:** `test_libre_u_pacienta_s_dexcom_share_neni_nevime`

**Příprava:** `_collect`: Dexcom očekávaný, data před 4 min, detekce `connection`; Libre `expected=None`, detekce `none`, bez dat.

**Požadovaný assert contract:** Dexcom má stav `ok`. Libre má stav `not_expected`, detekci `other_cgm`, poznámku obsahující `Dexcom` a `expected is False`; `libre` je v seznamu bloku `not_expected`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-4ff277c27c3bccc5"></a>
#### 2. Dexcom u pacienta s Libre není „nevíme“

**ID:** `SYMBOL-4ff277c27c3bccc5` · **Funkce:** `98–106` · **Původní název:** `test_dexcom_u_pacienta_s_libre_neni_nevime`

**Příprava:** `_collect`: Dexcom `expected=None`, detekce `none`; Libre očekávané, data před 2 min, detekce `heartbeat`.

**Požadovaný assert contract:** Dexcom má stav `not_expected`, detekci `other_cgm` a poznámku obsahující `Libre`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-8c61e1c588db9c9b"></a>
#### 3. Dexcom poznaný jen z nedávných dat stačí

**ID:** `SYMBOL-8c61e1c588db9c9b` · **Funkce:** `109–116` · **Původní název:** `test_dexcom_poznany_jen_z_nedavnych_dat_taky_staci`

**Příprava:** `_collect`: Dexcom `expected=None`, data před 5 min, detekce `none`; Libre `expected=None`, detekce `none`.

**Požadovaný assert contract:** Dexcom má detekci `data` a stav `ok`; Libre má stav `not_expected`.

**Meze:** Docstring zmiňuje mez 30 dní; tento případ ji nezkouší (viz případ 10). Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-28deed682483e1bf"></a>
#### 4. Zastaralý Dexcom zůstane vidět

**ID:** `SYMBOL-28deed682483e1bf` · **Funkce:** `119–126` · **Původní název:** `test_dexcom_stale_je_porad_videt_a_libre_nevysvetluje`

**Příprava:** `_collect`: Dexcom očekávaný, data před 3 h, detekce `connection`; Libre `expected=None`, detekce `none`.

**Požadovaný assert contract:** Dexcom má stav `stale`; Libre má stav `not_expected`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-3d54a21fe56d84a4"></a>
#### 5. Bez Dexcomu i Libre zůstává „nevíme“

**ID:** `SYMBOL-3d54a21fe56d84a4` · **Funkce:** `131–138` · **Původní název:** `test_bez_dexcomu_i_libre_zustava_nevime`

**Příprava:** `_collect`: oba zdroje `expected=None`, detekce `none`, bez dat.

**Požadovaný assert contract:** Oba mají stav `unknown`; Libre má detekci `none`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-906194234a5bbddf"></a>
#### 6. Selhaná sonda Libre zůstane neznámá

**ID:** `SYMBOL-906194234a5bbddf` · **Funkce:** `143–149` · **Původní název:** `test_selhana_sonda_libre_zustava_unknown`

**Příprava:** `_collect`: Dexcom očekávaný, data před 4 min, detekce `connection`; sonda Libre vyvolá `RuntimeError`.

**Požadovaný assert contract:** Libre má stav `unknown` a detekci `probe_failed`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-6b8a05607b484334"></a>
#### 7. Libre s vlastními daty se nemění

**ID:** `SYMBOL-6b8a05607b484334` · **Funkce:** `152–158` · **Původní název:** `test_libre_s_vlastnimi_daty_se_nemeni`

**Příprava:** Přímo [`apply_other_cgm`](../backend/pacientske-zdroje.md#symbol-74d70d0dcddce2b3) nad dvěma položkami z `_item`: Dexcom očekávaný, data před 4 min, `connection`; Libre `expected=None`, data před 3 min, `none`.

**Požadovaný assert contract:** Libre má stav `ok` a detekci `data`.

**Meze:** Bez `_collect` a bez `monkeypatch`. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-377c3d38ea57c290"></a>
#### 8. Libre se záměrem uživatele se nemění

**ID:** `SYMBOL-377c3d38ea57c290` · **Funkce:** `161–168` · **Původní název:** `test_libre_se_zamerem_use_se_nemeni`

**Příprava:** Přímo [`apply_other_cgm`](../backend/pacientske-zdroje.md#symbol-74d70d0dcddce2b3): Dexcom jako v případě 7; Libre očekávané s detekcí `intent`, bez dat.

**Požadovaný assert contract:** Libre má stav `no_data`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-d5b99369d9880856"></a>
#### 9. Vypnutý Dexcom chybějící Libre nevysvětlí

**ID:** `SYMBOL-d5b99369d9880856` · **Funkce:** `171–178` · **Původní název:** `test_vypnuty_dexcom_libre_nevysvetluje`

**Příprava:** Přímo [`apply_other_cgm`](../backend/pacientske-zdroje.md#symbol-74d70d0dcddce2b3): Dexcom `expected=False`, data před 4 min, detekce `intent`; Libre `expected=None`, `none`.

**Požadovaný assert contract:** Libre má stav `unknown`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-dd8d0d43c94eadae"></a>
#### 10. Dexcom jen se starými daty Libre nevysvětlí

**ID:** `SYMBOL-dd8d0d43c94eadae` · **Funkce:** `181–189` · **Původní název:** `test_dexcom_jen_se_starymi_daty_libre_nevysvetluje`

**Příprava:** Přímo [`apply_other_cgm`](../backend/pacientske-zdroje.md#symbol-74d70d0dcddce2b3): Dexcom `expected=None`, data před 60 dny, `none`; Libre `expected=None`, `none`.

**Požadovaný assert contract:** Dexcom má stav `not_expected`; Libre má stav `unknown`.

**Meze:** Přesnou mez 30 dní podle docstringu test nezkouší; jen 60 dní. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-5ff12ba96b126438"></a>
#### 11. Jiné zdroje se Dexcomem nevysvětlují

**ID:** `SYMBOL-5ff12ba96b126438` · **Funkce:** `192–199` · **Původní název:** `test_ostatni_zdroje_se_nemeni`

**Příprava:** Přímo [`apply_other_cgm`](../backend/pacientske-zdroje.md#symbol-74d70d0dcddce2b3): Dexcom očekávaný, data před 4 min; `health_connect` `expected=None`, `none`.

**Požadovaný assert contract:** `health_connect` má stav `unknown`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-19e6d64789c7e92a"></a>
#### 12. Úprava nesahá na alarmovou cestu

**ID:** `SYMBOL-19e6d64789c7e92a` · **Funkce:** `204–209` · **Původní název:** `test_modul_na_alarmovou_cestu_nesaha`

**Příprava:** Zdrojový text funkce [`apply_other_cgm`](../backend/pacientske-zdroje.md#symbol-74d70d0dcddce2b3) přes `inspect.getsource`.

**Požadovaný assert contract:** Text neobsahuje `CGM_INGEST_SOURCES`, `record_outcome` ani `task_registry`. Kontroluje text zdrojového souboru, ne chování za běhu.

**Meze:** Kontroluje jen tuto jednu funkci, ne zbytek služby ani alarmovou cestu samotnou. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ kontroluje jen soubory a text zdroje).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-t1d-libre-u-dexcom-2026-09-29"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_t1d_libre_u_dexcom_2026_09_29.py` · **Umístění:** `1–214` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (T1-28, 29. 9. 2026): u testera s Dexcom Share byl řádek Libre na `/patients` jako `unknown`, ačkoli jeho CGM je Dexcom; zamyká pět bodů (jádro, regrese, nepřebíjet známé stavy, vypnuté druhé CGM, alarmová cesta beze změny) a uvádí spuštění přes `scripts/dev-sandbox-postgres.sh`. Importuje `asyncio`, `asynccontextmanager` a `patient_sources_service` jako `pss`; konstanta `NOW`. Nemá `pytestmark` ani asynchronní případy; asynchronní kód spouští helper `_collect` přes `asyncio.run`. Konec souboru tvoří komentářové řádky.

<a id="symbol-80cf9fd107183c21"></a>
#### `_ago`

**ID:** `SYMBOL-80cf9fd107183c21` · **Umístění:** `37–38` · **Role:** pomocná definice

Klíčové argumenty pro `timedelta`. Vrátí `NOW` minus zadaný interval. Bez účinků. Podle výskytu jména ve zdroji ho používá 10 z 12 případů modulu (č. 1, 2, 3, 4, 6, 7, 8, 9, 10, 11).

<a id="symbol-1756851df6b9b6db"></a>
#### `_Db`

**ID:** `SYMBOL-1756851df6b9b6db` · **Umístění:** `41–47` · **Role:** pomocná definice

Náhrada databázové session pro `collect_for_user`: vnořená transakce nic nedělá a jakýkoli dotaz selže, protože sondy se nahrazují. Podle výskytu jména ve zdroji ho žádný z 12 případů modulu nevolá přímo; používají ho helpery [`_collect`](#symbol-d9fc639f34ff72ea).

<a id="symbol-34dda71d9a65242e"></a>
#### `_Db.begin_nested`

**ID:** `SYMBOL-34dda71d9a65242e` · **Umístění:** `43–44` · **Dekorátor:** ř. 42 · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-1756851df6b9b6db)

Asynchronní kontextový manažer (`@asynccontextmanager`), který jen vrátí řízení.

<a id="symbol-ae6b39c66d7354aa"></a>
#### `_Db.execute`

**ID:** `SYMBOL-ae6b39c66d7354aa` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-1756851df6b9b6db)

Asynchronní metoda; vyvolá `AssertionError` s textem neočekávaného dotazu do DB a dotazem. Komentář `pragma: no cover` značí, že se při testu nemá volat.

<a id="symbol-5a192e350b516d3f"></a>
#### `_item`

**ID:** `SYMBOL-5a192e350b516d3f` · **Umístění:** `50–54` · **Role:** pomocná definice

Vstupy: klíč zdroje a klíčové `expected`, `last` a `detection`. Zavolá [`classify_source`](../backend/pacientske-zdroje.md#symbol-4fa580eda2c8124e) s `now=NOW`, `last_data_at=last` a `anchor="data"`, pokud je `last`, jinak `None`; vrátí položku. Podle výskytu jména ve zdroji ho používá 11 z 12 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11); dále helpery [`_collect`](#symbol-d9fc639f34ff72ea).

<a id="symbol-d9fc639f34ff72ea"></a>
#### `_collect`

**ID:** `SYMBOL-d9fc639f34ff72ea` · **Umístění:** `57–79` · **Role:** pomocná definice

Docstring: `collect_for_user` s podstrčenými sondami (souhlas udělen, bez záměrů). Uvnitř importuje `wearable_source_registry` jako `wsr`, přes `monkeypatch` nahradí [`_consent_state`](../backend/pacientske-zdroje.md#symbol-dc4f098775794a14), [`user_source_intents`](../backend/registr-wearables.md#symbol-4d062faecdcf0847) a [`_probe_source`](../backend/pacientske-zdroje.md#symbol-abb2074e88268c4a) vnořenými funkcemi a spustí `asyncio.run(pss.collect_for_user(_Db(), 1, now=NOW))`. Vrátí blok a slovník položek podle klíče. Podle výskytu jména ve zdroji ho používá 6 z 12 případů modulu (č. 1, 2, 3, 4, 5, 6).

## Dohledatelnost vnořených funkcí

Vnořené funkce a lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-2f5955381bcdb0b8"></a>`SYMBOL-2f5955381bcdb0b8` · 24–24 | `naive_pair.lambda#1`, klíč `min` pro výběr nejbližšího CGM | [helper `naive_pair`](#symbol-2beec6713dcebcf2) | Vstup: bod CGM. Vrátí absolutní rozdíl času CGM a času stresu v sekundách. |
| <a id="symbol-9226561d1633a53e"></a>`SYMBOL-9226561d1633a53e` · 104–104 | `naive_pair_export_report.lambda#1`, klíč `min` pro výběr nejbližšího CGM | [helper `naive_pair_export_report`](#symbol-f94d3683a9b7c547) | Vstup: bod CGM. Vrátí absolutní rozdíl času CGM a času Garmin stresu v sekundách. |
| <a id="symbol-9ae4471c36fd03a5"></a>`SYMBOL-9ae4471c36fd03a5` · 61–62 | `_collect.consent`, náhrada `_consent_state` | [helper `_collect`](#symbol-d9fc639f34ff72ea) | Asynchronní; `db` a `uid` ignoruje a vrátí `"granted"`. |
| <a id="symbol-b6db7a6153bc42c8"></a>`SYMBOL-b6db7a6153bc42c8` · 64–65 | `_collect.intents`, náhrada `user_source_intents` | [helper `_collect`](#symbol-d9fc639f34ff72ea) | Asynchronní; `db` a `uid` ignoruje a vrátí prázdný slovník záměrů. |
| <a id="symbol-7b809e4f03f3ae35"></a>`SYMBOL-7b809e4f03f3ae35` · 67–73 | `_collect.probe`, náhrada `_probe_source` | [helper `_collect`](#symbol-d9fc639f34ff72ea) | Asynchronní; vstupy `db`, `key` a další argumenty. Položku pro klíč vezme z mapy případu: výjimku vyvolá, chybějící klíč nahradí `_item(key, expected=False, detection="token")`, jinak vrátí kopii položky. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy jako „nikdy“, „žádný“ nebo „nesahá“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, zadáních auditu a dřívějším stavu kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d` a u všech 88 identit se shodují se zmrazeným rozsahem registru; SHA souborů se shodují se zmrazeným pinem. Přiřazení všech 88 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta ani zařízení. Fixture `backend/tests/conftest.py` (`client`, `auth_headers`, `test_user`, `db`, `setup_schema`) a produkční moduly (routery, služby, modely, `config.py`, `cleanup_tasks.py`, skripty M0 a M3) se zde nově nečetly; odkazy vedou na jejich přijaté reference. Hodnoty produkčních konstant (lhůty, okna, prahy) tato stránka neuvádí, pokud je neuvádí sám test nebo přijatá reference s odkazem. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
