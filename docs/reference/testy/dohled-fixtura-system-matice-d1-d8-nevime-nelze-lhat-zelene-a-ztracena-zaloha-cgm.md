# Testy dohledu: zdravotní blok fixtury, matice verzí D1–D8, „nevíme“ v nálezech, dohled nelže zeleně a ztracená záloha CGM

**Vlastník oblasti:** vývoj dohledu / testy dohledu: zdravotní blok `/system` v atrapě, matice verzí vydání D1 až D8, důvody „nevíme“ v nálezech pacientů, karty a poplach toku dat a ztracená záloha CGM ve dvou tabulkách stránky Systém.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `admin-dashboard/tests/test_conftest_hermeticky_dohled_2026_09_23.py` | `fb3a3fd0db4e2c1090ab4ddeff8ff8806fb310b5e00da40235c9d16c613c0d78` | 167 |
| `admin-dashboard/tests/test_d1_matice_2026_10_03.py` | `308ad042259466518486121774c0ea5a9aab0102043328cb9593e74cf7d64b5c` | 39 |
| `admin-dashboard/tests/test_d2_matice_2026_10_04.py` | `0e428d85be0672a28cdc1ae564905b6b7cddf4f77b6a02194102d381275acca0` | 39 |
| `admin-dashboard/tests/test_d3_matice_2026_10_05.py` | `08344d139e91b4e675a09eb00daf43ae7e71384b0fbc428a12b3418c01c340c1` | 39 |
| `admin-dashboard/tests/test_d4_matice_2026_10_05.py` | `1e42cba126002ce5ce1fe49da24d2dab676b1ce3f6d6ce0c47f07c81d69ff3aa` | 39 |
| `admin-dashboard/tests/test_d6_matice_2026_10_06.py` | `a7cadec2c453cb413b79102add0ae5fd3d5ee8eecffe4cdd0a638f5e74175a6e` | 39 |
| `admin-dashboard/tests/test_d7d8_matice_2026_10_06.py` | `054523dba48691425fcf9dc76092e94e36310bbb952f157876b4416929d86130` | 40 |
| `admin-dashboard/tests/test_dnd_unknown_je_v_nalezech_2026_09_21.py` | `bbc3c293aba68609b59d99601cdef95b4cf641d29c8c4c52ad246618a89a447d` | 120 |
| `admin-dashboard/tests/test_dohled_nelze_lhat_zelene_2026_09_07.py` | `438803561842dd8b33f036c5e012fd63e80eb805bbc302c4b7c83e9e5d63a00d` | 411 |
| `admin-dashboard/tests/test_druha_tabulka_nebarvi_ztracenou_zalohu_2026_09_18.py` | `dd962e81bb22bdf4bea08acef78970a6449976b55c2b7bfbf7878dbd8b010d12` | 157 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla dohledu](../dohled/pravidla.md) · [Hlídač](../dohled/hlidac.md) · [Stránka Systém](../dohled/system-stranka.md) · [Stránka pacientů](../dohled/patients-stranka.md) · [Verze](../dohled/verze.md) · [Starší testy matice verzí](starsi-matice.md) · [Backendová půlka „dohled nelže zeleně“](backend-dohled-bez-falesne-zelene-diagnostika-chybovy-log-fotky-a-aktivity-garmin.md)

Deset testových modulů dohledu (`admin-dashboard/tests`) ze září a října 2026: atrapa backendu s celým zdravotním blokem `/system`, šest matic verzí vydání D1 až D8, důvody „nevíme“ v nálezech pacientů, soubor „dohled nesmí lhát zeleně“ (karty čerstvosti a toku dat a poplach `ingest_pipeline`) a ztracená záloha CGM ve dvou tabulkách stránky Systém. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o dohledu

Testy nedokládají, že dohled v provozu ukazuje pravdivý stav serveru. Dokládají jen, co aplikace dohledu, pravidla a hlídač vrátí nad syntetickými daty atrapy backendu z `conftest.py` nebo nad daty, která si případ složí sám; několik případů čte místo běhu zdrojový text šablony, conftestu nebo backendu. Příklady:

- [Modul 1, případ 5](#symbol-3870e1af1275a991): karta migrací s `current` různým od `head` není zelená, ale `degraded`.
- [Modul 7, případ 1](#symbol-f6c009d4decf908a): řádek backendu 1.37.6 v matici má verdikt `VERDICT_OK` a poznámku s `0102`, `gb024-v23`, `1.24.0` a `1.15.15`.
- [Modul 8, případ 4](#symbol-a049a688a0e8229c): šablona stránky pacientů a `PATIENT_REASON_LABELS` znají stejné klíče důvodů.
- [Modul 9, případ 2](#symbol-1a0b56116cb64c23): při jednom připojeném účtu karta čerstvosti přizná, že „agregát“ je hodnota jednoho člověka.
- [Modul 9, případ 10](#symbol-e1fa6fad292ef882): když Oura 3 dny neteče a karta je celá `suppressed`, sonda toku vyhlásí poplach `ingest_pipeline`.
- [Modul 9, případ 18](#symbol-835a05f229f0a68a): celý cyklus hlídače pošle právě jednu kritickou zprávu, která jmenuje Ouru.
- [Modul 10, případ 1](#symbol-ecf1bd65a1427dcf): mlčící Libre při tekoucím Dexcomu je tichá poznámka, ne poplach.
- [Modul 10, případ 7](#symbol-64bd8e8330945ab1): v šabloně stojí větev ztracené zálohy před větví `unknown`.

Produkční pravidla, hlídač, šablony a backend se zde nečetly (kromě řetězce volání obsluhy `/system` pro vazbu na výpočetní karty); odkazy vedou na jejich přijaté reference. Tvrzení docstringů o tom, co platilo před opravou, test nedokládá.

V souborech je 81 evidovaných identit: 51 terminálních test cases, 19 vlastních pomocných definic (14 definic nejvyšší úrovně, 3 metody třídy `_Client` a 2 pojmenované vnořené definice: asynchronní funkce `sender` v helperu `_watcher` a třída `_Client` v případu 9.18), 1 vnořená lambda (v helperu `_watcher`) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Stáří a lhůty jsou v sekundách (`age_seconds`, `INGEST_EXPECTED_WITHIN_SECONDS`, medián a 90. percentil stáří, práh čerstvosti); vykreslené texty stránky používají hodiny a minuty (`72.0 h`, `5 min`). Podíl čerstvých účtů je v %, práh k-anonymity je počet účtů (5), verze jsou trojice čísel. Hodnoty glykémie ani inzulinu tyto testy nepoužívají. Čísla jsou syntetická data atrap nebo očekávané texty; dokládají, co dohled podle testu vypíše nebo vyhodnotí, nikoli skutečný stav serveru. Výpočet dávky, IOB ani alarmů aplikace tato stránka nemění ani nehodnotí.


- [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md) a [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md) — případy, které vykreslí stránku `/system` (modul 1, případy 4–6; modul 9, případy 1–8). Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` volá čtení potvrzenek včetně certifikátu a čtení testovací brány a šablona `system.html` souhrn úspěšnosti upozornění; případy jejich výsledek nekontrolují.

Žádný jiný volaný ani čtený produkční symbol (`classify_ingest`, `ingest_group_summary`, `patient_reason_text`, `evaluate_sources`, metody `HAAlertWatcher`, konstanty `app.policy` a `app.versions`) není v `symbol_names` výpočetních karet ve `vypocty-vyznam.json`; build to ověřuje strojově. Ostatní případy proto uvádějí důvod bez karty. Komentáře, docstringy a názvy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář, docstring nebo název odporuje kódu, platí kód.

## Modul 1: `test_conftest_hermeticky_dohled_2026_09_23.py`

**Zdroj:** `admin-dashboard/tests/test_conftest_hermeticky_dohled_2026_09_23.py`

Modul (23. 9. 2026) hlídá podle docstringu, že atrapa backendu v conftestu dohledu posílá v odpovědi `/system` celý zdravotní blok `database`, `migrations`, `schedulers` a `storage` a že `migrations` má tvar sondy nad tabulkou `alembic_version` (`current`, `head`, `match`), jak ho podle docstringu skládá backend [`get_system`](../dohled/server-system.md#symbol-810cfb6939e5e94b) a [`_migrations_state`](../dohled/server-jadro.md#symbol-1c5169787fd06073). Podle docstringu se bez toho čtyři karty nahoře na stránce Systém kreslily v každém testu jako `unknown`. Oddíl A čte data atrapy, oddíl B vykreslení stránky `/system` (stránku popisuje [Reference stránky Systém](../dohled/system-stranka.md)), oddíl C zdrojový text `conftest.py`. Data `/system` z atrapy vrací helper [`_system_data`](#symbol-e879c71b2515df72), HTML jedné karty vyřízne helper [`_karta`](#symbol-a0558f28c3d639f9); konstanta `_KARTY` má čtyři klíče karet. Příprava závisí na fixture `fake_api` a `admin_client` z `admin-dashboard/tests/conftest.py`. Conftest dohledu patří do dávky W2-46 a při sestavení této stránky neměl přijatou referenci; zde je čten jako text jen v rozsahu, který tyto testy používají. Fixture `fake_api` vrací novou atrapu klienta backendu `FakeApiClient` s výchozími odpověďmi podle endpointu (slovník `responses`) a s provozním přehledem pacientů (`patient_ops`). `admin_client` je testovací klient aplikace dohledu z [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) nad touto atrapou, přihlášený přes `/login` (přihlašovací údaje fixture se zde neopisují). V jednom případu jde o tutéž atrapu, takže změna `fake_api.responses` nebo `fake_api.patient_ops` se projeví ve vykreslené stránce. Případy jsou synchronní, bez asynchronních funkcí. Docstring zmiňuje volbu `-q` v `addopts` souboru `admin-dashboard/pyproject.toml`; ten ji má spolu s `-p no:cacheprovider` (kontext sběru, případy ho nečtou).

### Dohledatelné test cases

<a id="symbol-2813bbae1dc60e32"></a>
#### 1. Atrapa posílá všechny čtyři bloky zdravotního stavu ve stavu ok

**ID:** `SYMBOL-2813bbae1dc60e32` · **Funkce:** `66–72` · **Dekorátor:** ř. 65 · **Původní název:** `test_fixtura_posila_cely_zdravotni_blok`

**Příprava:** Parametr `klic` ze čtyř klíčů `_KARTY` (`database`, `migrations`, `schedulers`, `storage`); data `/system` z [`_system_data`](#symbol-e879c71b2515df72) nad fixture `fake_api`.

**Požadovaný assert contract:** Klíč je v datech a jeho blok má `state` rovno `ok`.

**Meze:** Kontroluje jen data atrapy, ne backend ani vykreslení. Vazba: bez CALC karty (případ kontroluje tvar dat atrapy nebo zdrojový text, ne výpočet).

<a id="symbol-466cb58164438825"></a>
#### 2. Blok migrací má tvar sondy nad `alembic_version`

**ID:** `SYMBOL-466cb58164438825` · **Funkce:** `75–82` · **Původní název:** `test_fixtura_nese_sondu_alembic_version`

**Příprava:** Blok `migrations` z [`_system_data`](#symbol-e879c71b2515df72) nad fixture `fake_api`.

**Požadovaný assert contract:** Klíče bloku obsahují aspoň `state`, `current`, `head` a `match`; `current` i `head` jsou seznamy a `match` je `True`.

**Meze:** Konkrétní revize v seznamech test nečte. Vazba: bez CALC karty (případ kontroluje tvar dat atrapy nebo zdrojový text, ne výpočet).

<a id="symbol-859db9b680206428"></a>
#### 3. Klíče atrapy odpovídají zdrojovému textu backendu

**ID:** `SYMBOL-859db9b680206428` · **Funkce:** `85–98` · **Původní název:** `test_tvar_odpovida_backendu`

**Příprava:** Zdrojový text `backend/services/admin_dashboard_service.py` (cesta od kořene repozitáře) čtený jako soubor. Fixture `fake_api` je mezi parametry, tělo případu ji nepoužívá.

**Požadovaný assert contract:** Pro každý ze čtyř klíčů `_KARTY` obsahuje text řetězec tvaru `"database": {`; dále obsahuje `"current": sorted(db_revs), "head": sorted(heads), "match": ok` a `SELECT version_num FROM alembic_version`.

**Meze:** Řetězce hledá kdekoli v souboru; neověřuje, že leží v [`get_system`](../dohled/server-system.md#symbol-810cfb6939e5e94b) nebo [`_migrations_state`](../dohled/server-jadro.md#symbol-1c5169787fd06073), ani že jde o vykonávaný kód. Backend se neimportuje a databáze se nečte; produkční soubor se zde nečetl. Vazba: bez CALC karty (případ kontroluje tvar dat atrapy nebo zdrojový text, ne výpočet).

<a id="symbol-0d59bbebba870078"></a>
#### 4. Stránka Systém kreslí čtyři zdravé karty jako ok

**ID:** `SYMBOL-0d59bbebba870078` · **Funkce:** `104–109` · **Původní název:** `test_stranka_kresli_zdrave_migrace_a_ne_otaznik`

**Příprava:** Fixture `admin_client`; HTML stránky `/system` s výchozími daty atrapy; pro každý klíč `_KARTY` karta z [`_karta`](#symbol-a0558f28c3d639f9).

**Požadovaný assert contract:** Každá ze čtyř karet obsahuje `state-ok` a neobsahuje `state-unknown`.

**Meze:** Karta se hledá jako blok `article` s třídou `metric-card`, který obsahuje kód karty mezi znaky `>` a `<`; když chybí, helper vyvolá `AssertionError`. Bloky karet v šabloně se zde nečetly. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-3870e1af1275a991"></a>
#### 5. Rozjetá migrace není zelená

**ID:** `SYMBOL-3870e1af1275a991` · **Funkce:** `112–128` · **Původní název:** `test_rozjeta_migrace_se_netvari_jako_poradek`

**Příprava:** Fixtures `fake_api` a `admin_client`; odpověď `/system` v atrapě nahrazena kopií, jejíž `data` z [`_system_data`](#symbol-e879c71b2515df72) mají `migrations` se `state` `degraded`, `current` `["0079"]`, `head` `["0080"]` a `match` `False`.

**Požadovaný assert contract:** Karta `migrations` z [`_karta`](#symbol-a0558f28c3d639f9) neobsahuje `state-ok` a obsahuje `state-degraded`.

**Meze:** Ostatní karty test nečte. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-b4866d23fd1cd41b"></a>
#### 6. Spadlá sonda migrací je „nevíme“, ne zelená

**ID:** `SYMBOL-b4866d23fd1cd41b` · **Funkce:** `131–143` · **Původní název:** `test_spadla_sonda_je_otaznik_a_ne_zelena`

**Příprava:** Fixtures `fake_api` a `admin_client`; `migrations` v kopii dat z [`_system_data`](#symbol-e879c71b2515df72) se `state` `unknown` a s `current`, `head` i `match` rovnými `None`.

**Požadovaný assert contract:** Karta `migrations` z [`_karta`](#symbol-a0558f28c3d639f9) neobsahuje `state-ok` a obsahuje `state-unknown`.

**Meze:** Podle docstringu backend tento tvar posílá, když sonda spadne; test to nedokládá. Ostatní karty nečte. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-4465e82da943540d"></a>
#### 7. Conftest má blok migrací napevno

**ID:** `SYMBOL-4465e82da943540d` · **Funkce:** `149–151` · **Původní název:** `test_conftest_ma_blok_migraci_natvrdo`

**Příprava:** Zdrojový text souboru importovaného modulu `tests.conftest`.

**Požadovaný assert contract:** Text obsahuje `"migrations": {"state": "ok", "current": ["0080"]`.

**Meze:** Pozici ani použití řetězce v atrapě test neověřuje; `head` a `match` v hledaném řetězci nejsou. Vazba: bez CALC karty (případ kontroluje tvar dat atrapy nebo zdrojový text, ne výpočet).

<a id="symbol-73207db7925d1c9b"></a>
#### 8. Atrapa záměrně neposílá verzi backendu

**ID:** `SYMBOL-73207db7925d1c9b` · **Funkce:** `154–162` · **Původní název:** `test_conftest_zamerne_neposila_verzi_backendu`

**Příprava:** Data `/system` z [`_system_data`](#symbol-e879c71b2515df72) nad fixture `fake_api`.

**Požadovaný assert contract:** Klíč `backend` v datech není.

**Meze:** Podle docstringu na nepřítomnosti stojí `test_versions_2026_09_02.py::test_system_page_admits_unknown_backend_version` (zde nečten). Vazba: bez CALC karty (případ kontroluje tvar dat atrapy nebo zdrojový text, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-conftest-hermeticky-dohled-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_conftest_hermeticky_dohled_2026_09_23.py` · **Umístění:** `1–167` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: 23. 9. 2026, zdravotní blok `/system` v atrapě dohledu a mutace, na které má soubor zčervenat (vyhodit blok `migrations` nebo ho zploštit na samotný `state`). Importuje `re`, `Path`, `pytest` a modul `tests.conftest`. Konstanty `_REPO_ROOT`, `_BACKEND_SERVICE` a `_KARTY` nemají vlastní identitu.

<a id="symbol-e879c71b2515df72"></a>
#### `_system_data`

**ID:** `SYMBOL-e879c71b2515df72` · **Umístění:** `50–51` · **Role:** pomocná definice

Vstup: atrapa `fake_api`. Vrátí `data` odpovědi `/system` ze slovníku `responses` atrapy. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1, 2, 5, 6, 8).

<a id="symbol-a0558f28c3d639f9"></a>
#### `_karta`

**ID:** `SYMBOL-a0558f28c3d639f9` · **Umístění:** `54–59` · **Role:** pomocná definice

Vstupy: HTML stránky a kód karty. Projde bloky `article` s třídou `metric-card` (regulární výraz i přes konce řádků) a vrátí první, který obsahuje kód karty mezi znaky `>` a `<`; jinak vyvolá `AssertionError` se zprávou, že karta na stránce není. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 4, 5, 6).

## Modul 2: `test_d1_matice_2026_10_03.py`

**Zdroj:** `admin-dashboard/tests/test_d1_matice_2026_10_03.py`

Matice verzí vydání D1 (3. 10. 2026): podle docstringu má backend 1.37.1 řádek v matici (bez migrace, schéma 0102, výpočet dávky beze změny) a dohled je 1.15.10, nejnovější APK dál 1.24.0. Modul importuje `app.versions` jako `v` a slovník `BACKEND_COMPATIBILITY`; matici popisuje [Reference verzí a kompatibility dohledu](../dohled/verze.md) a [Známé verze v aktuální matici dohledu](../dohled/matice-verzi.md). Verzi jako n-tici celých čísel skládá helper [`_verze`](#symbol-0254fb5553db2632). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-c0e8b266421793e0"></a>
#### 1. Řádek backendu 1.37.1 v matici a dolní mez očekávané verze

**ID:** `SYMBOL-c0e8b266421793e0` · **Funkce:** `20–29` · **Původní název:** `test_backend_1_37_1_d1_2026_10_03`

**Příprava:** Konstanty `v.BACKEND_VERSION_EXPECTED` a `v.VERDICT_OK` a řádek `BACKEND_COMPATIBILITY["1.37.1"]`; verze převedená přes [`_verze`](#symbol-0254fb5553db2632).

**Požadovaný assert contract:** `BACKEND_VERSION_EXPECTED` je jako n-tice aspoň (1, 37, 1); `verdict` řádku se rovná `VERDICT_OK`; `note` obsahuje `0102`, `BEZ migrace`, `beze změny`, `metodika` a `1.24.0`.

**Meze:** Komentář na ř. 21–22 (D2 (4. 10. 2026, schválil majitel)) říká, že přesné „teď“ hlídá `test_d2_matice_2026_10_04.py` a tento modul jen řádek 1.37.1 a dolní mez. Poznámku test prohledává jen na uvedené řetězce; docstring uvádí „`metric-trend` metodika“. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

<a id="symbol-eb7d050c5b1eef79"></a>
#### 2. Dohled aspoň 1.15.10 a APK aspoň 1.24.0

**ID:** `SYMBOL-eb7d050c5b1eef79` · **Funkce:** `32–34` · **Původní název:** `test_dohled_1_15_10_apk_beze_zmeny_2026_10_03`

**Příprava:** Konstanty `v.DASHBOARD_VERSION` a `v.CURRENT_APP_VERSION` převedené přes [`_verze`](#symbol-0254fb5553db2632).

**Požadovaný assert contract:** `DASHBOARD_VERSION` je jako n-tice aspoň (1, 15, 10) a `CURRENT_APP_VERSION` aspoň (1, 24, 0).

**Meze:** Komentáře u obou asercí (ř. 33 a 34) uvádějí „ne starší než“; docstring jmenuje stav vydání (dohled 1.15.10, APK 1.24.0), kód porovnává jen dolní mez. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-d1-matice-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_d1_matice_2026_10_03.py` · **Umístění:** `1–39` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: vydání D1 (3. 10. 2026), matice verzí backend 1.37.1 a dohled 1.15.10, APK beze změny 1.24.0, a seznam „CO SE HLÍDÁ“. Importuje `app.versions` jako `v` a `BACKEND_COMPATIBILITY`.

<a id="symbol-0254fb5553db2632"></a>
#### `_verze`

**ID:** `SYMBOL-0254fb5553db2632` · **Umístění:** `16–17` · **Role:** pomocná definice

Vstup: verze jako text s tečkami. Vrátí n-tici celých čísel jednotlivých částí; část, která není celé číslo (například přípona sestavení), vyvolá `ValueError`. Podle výskytu jména ve zdroji ho používají oba případy modulu.

## Modul 3: `test_d2_matice_2026_10_04.py`

**Zdroj:** `admin-dashboard/tests/test_d2_matice_2026_10_04.py`

Matice verzí vydání D2 (4. 10. 2026): podle docstringu má backend 1.37.2 řádek v matici (bez migrace, schéma 0102, výpočet dávky beze změny) a dohled je 1.15.11, nejnovější APK dál 1.24.0. Modul importuje `app.versions` jako `v` a slovník `BACKEND_COMPATIBILITY`; matici popisuje [Reference verzí a kompatibility dohledu](../dohled/verze.md) a [Známé verze v aktuální matici dohledu](../dohled/matice-verzi.md). Verzi jako n-tici celých čísel skládá helper [`_verze`](#symbol-52d5dbf282b1e1f9). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-ae2e7aa22493aa8a"></a>
#### 1. Řádek backendu 1.37.2 v matici a dolní mez očekávané verze

**ID:** `SYMBOL-ae2e7aa22493aa8a` · **Funkce:** `20–29` · **Původní název:** `test_backend_1_37_2_d2_2026_10_04`

**Příprava:** Konstanty `v.BACKEND_VERSION_EXPECTED` a `v.VERDICT_OK` a řádek `BACKEND_COMPATIBILITY["1.37.2"]`; verze převedená přes [`_verze`](#symbol-52d5dbf282b1e1f9).

**Požadovaný assert contract:** `BACKEND_VERSION_EXPECTED` je jako n-tice aspoň (1, 37, 2); `verdict` řádku se rovná `VERDICT_OK`; `note` obsahuje `0102`, `BEZ migrace`, `beze změny`, `gb024-v19` a `1.24.0`.

**Meze:** Komentář na ř. 21–22 (D3 (5. 10. 2026, schválil majitel)) říká, že přesné „teď“ hlídá `test_d3_matice_2026_10_05.py` a tento modul jen řádek 1.37.2 a dolní mez. Poznámku test prohledává jen na uvedené řetězce; docstring řetězec `gb024-v19` nezmiňuje. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

<a id="symbol-72380053b7fc20f8"></a>
#### 2. Dohled aspoň 1.15.11 a APK aspoň 1.24.0

**ID:** `SYMBOL-72380053b7fc20f8` · **Funkce:** `32–34` · **Původní název:** `test_dohled_1_15_11_apk_beze_zmeny_2026_10_04`

**Příprava:** Konstanty `v.DASHBOARD_VERSION` a `v.CURRENT_APP_VERSION` převedené přes [`_verze`](#symbol-52d5dbf282b1e1f9).

**Požadovaný assert contract:** `DASHBOARD_VERSION` je jako n-tice aspoň (1, 15, 11) a `CURRENT_APP_VERSION` aspoň (1, 24, 0).

**Meze:** Komentáře u obou asercí (ř. 33 a 34) uvádějí „ne starší než“; docstring jmenuje stav vydání (dohled 1.15.11, APK 1.24.0), kód porovnává jen dolní mez. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-d2-matice-2026-10-04"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_d2_matice_2026_10_04.py` · **Umístění:** `1–39` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: vydání D2 (4. 10. 2026), matice verzí backend 1.37.2 a dohled 1.15.11, APK beze změny 1.24.0, a seznam „CO SE HLÍDÁ“. Importuje `app.versions` jako `v` a `BACKEND_COMPATIBILITY`.

<a id="symbol-52d5dbf282b1e1f9"></a>
#### `_verze`

**ID:** `SYMBOL-52d5dbf282b1e1f9` · **Umístění:** `16–17` · **Role:** pomocná definice

Vstup: verze jako text s tečkami. Vrátí n-tici celých čísel jednotlivých částí; část, která není celé číslo (například přípona sestavení), vyvolá `ValueError`. Podle výskytu jména ve zdroji ho používají oba případy modulu.

## Modul 4: `test_d3_matice_2026_10_05.py`

**Zdroj:** `admin-dashboard/tests/test_d3_matice_2026_10_05.py`

Matice verzí vydání D3 (5. 10. 2026): podle docstringu má backend 1.37.3 řádek v matici (bez migrace, schéma 0102, výpočet dávky beze změny) a dohled je 1.15.12, nejnovější APK dál 1.24.0. Modul importuje `app.versions` jako `v` a slovník `BACKEND_COMPATIBILITY`; matici popisuje [Reference verzí a kompatibility dohledu](../dohled/verze.md) a [Známé verze v aktuální matici dohledu](../dohled/matice-verzi.md). Verzi jako n-tici celých čísel skládá helper [`_verze`](#symbol-f68f0a4c3e43f516). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-1d84d466b2081848"></a>
#### 1. Řádek backendu 1.37.3 v matici a dolní mez očekávané verze

**ID:** `SYMBOL-1d84d466b2081848` · **Funkce:** `20–29` · **Původní název:** `test_backend_1_37_3_d3_2026_10_05`

**Příprava:** Konstanty `v.BACKEND_VERSION_EXPECTED` a `v.VERDICT_OK` a řádek `BACKEND_COMPATIBILITY["1.37.3"]`; verze převedená přes [`_verze`](#symbol-f68f0a4c3e43f516).

**Požadovaný assert contract:** `BACKEND_VERSION_EXPECTED` je jako n-tice aspoň (1, 37, 3); `verdict` řádku se rovná `VERDICT_OK`; `note` obsahuje `0102`, `BEZ migrace`, `beze změny`, `gb024-v20` a `1.24.0`.

**Meze:** Komentář na ř. 21–22 (D4 (5. 10. 2026, schválil majitel)) říká, že přesné „teď“ hlídá `test_d4_matice_2026_10_05.py` a tento modul jen řádek 1.37.3 a dolní mez. Poznámku test prohledává jen na uvedené řetězce; docstring řetězec `gb024-v20` nezmiňuje. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

<a id="symbol-51bdb4d79d7367c8"></a>
#### 2. Dohled aspoň 1.15.12 a APK aspoň 1.24.0

**ID:** `SYMBOL-51bdb4d79d7367c8` · **Funkce:** `32–34` · **Původní název:** `test_dohled_1_15_12_apk_beze_zmeny_2026_10_05`

**Příprava:** Konstanty `v.DASHBOARD_VERSION` a `v.CURRENT_APP_VERSION` převedené přes [`_verze`](#symbol-f68f0a4c3e43f516).

**Požadovaný assert contract:** `DASHBOARD_VERSION` je jako n-tice aspoň (1, 15, 12) a `CURRENT_APP_VERSION` aspoň (1, 24, 0).

**Meze:** Komentáře u obou asercí (ř. 33 a 34) uvádějí „ne starší než“; docstring jmenuje stav vydání (dohled 1.15.12, APK 1.24.0), kód porovnává jen dolní mez. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-d3-matice-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_d3_matice_2026_10_05.py` · **Umístění:** `1–39` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: vydání D3 (5. 10. 2026), matice verzí backend 1.37.3 a dohled 1.15.12, APK beze změny 1.24.0, a seznam „CO SE HLÍDÁ“. Importuje `app.versions` jako `v` a `BACKEND_COMPATIBILITY`.

<a id="symbol-f68f0a4c3e43f516"></a>
#### `_verze`

**ID:** `SYMBOL-f68f0a4c3e43f516` · **Umístění:** `16–17` · **Role:** pomocná definice

Vstup: verze jako text s tečkami. Vrátí n-tici celých čísel jednotlivých částí; část, která není celé číslo (například přípona sestavení), vyvolá `ValueError`. Podle výskytu jména ve zdroji ho používají oba případy modulu.

## Modul 5: `test_d4_matice_2026_10_05.py`

**Zdroj:** `admin-dashboard/tests/test_d4_matice_2026_10_05.py`

Matice verzí vydání D4 (5. 10. 2026): podle docstringu má backend 1.37.4 řádek v matici (bez migrace, schéma 0102, výpočet dávky beze změny) a dohled je 1.15.13, nejnovější APK dál 1.24.0. Modul importuje `app.versions` jako `v` a slovník `BACKEND_COMPATIBILITY`; matici popisuje [Reference verzí a kompatibility dohledu](../dohled/verze.md) a [Známé verze v aktuální matici dohledu](../dohled/matice-verzi.md). Verzi jako n-tici celých čísel skládá helper [`_verze`](#symbol-11533ad480240e8b). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-8d844bf38de05a5d"></a>
#### 1. Řádek backendu 1.37.4 v matici a dolní mez očekávané verze

**ID:** `SYMBOL-8d844bf38de05a5d` · **Funkce:** `20–29` · **Původní název:** `test_backend_1_37_4_d4_2026_10_05`

**Příprava:** Konstanty `v.BACKEND_VERSION_EXPECTED` a `v.VERDICT_OK` a řádek `BACKEND_COMPATIBILITY["1.37.4"]`; verze převedená přes [`_verze`](#symbol-11533ad480240e8b).

**Požadovaný assert contract:** `BACKEND_VERSION_EXPECTED` je jako n-tice aspoň (1, 37, 4); `verdict` řádku se rovná `VERDICT_OK`; `note` obsahuje `0102`, `BEZ migrace`, `beze změny`, `gb024-v21` a `1.24.0`.

**Meze:** Komentář na ř. 21–22 (D6 (6. 10. 2026, schválil majitel)) říká, že přesné „teď“ hlídá `test_d6_matice_2026_10_06.py` a tento modul jen řádek 1.37.4 a dolní mez. Poznámku test prohledává jen na uvedené řetězce; docstring řetězec `gb024-v21` nezmiňuje. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

<a id="symbol-ec87252075b627c6"></a>
#### 2. Dohled aspoň 1.15.13 a APK aspoň 1.24.0

**ID:** `SYMBOL-ec87252075b627c6` · **Funkce:** `32–34` · **Původní název:** `test_dohled_1_15_13_apk_beze_zmeny_2026_10_05`

**Příprava:** Konstanty `v.DASHBOARD_VERSION` a `v.CURRENT_APP_VERSION` převedené přes [`_verze`](#symbol-11533ad480240e8b).

**Požadovaný assert contract:** `DASHBOARD_VERSION` je jako n-tice aspoň (1, 15, 13) a `CURRENT_APP_VERSION` aspoň (1, 24, 0).

**Meze:** Komentáře u obou asercí (ř. 33 a 34) uvádějí „ne starší než“; docstring jmenuje stav vydání (dohled 1.15.13, APK 1.24.0), kód porovnává jen dolní mez. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-d4-matice-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_d4_matice_2026_10_05.py` · **Umístění:** `1–39` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: vydání D4 (5. 10. 2026), matice verzí backend 1.37.4 a dohled 1.15.13, APK beze změny 1.24.0, a seznam „CO SE HLÍDÁ“. Importuje `app.versions` jako `v` a `BACKEND_COMPATIBILITY`.

<a id="symbol-11533ad480240e8b"></a>
#### `_verze`

**ID:** `SYMBOL-11533ad480240e8b` · **Umístění:** `16–17` · **Role:** pomocná definice

Vstup: verze jako text s tečkami. Vrátí n-tici celých čísel jednotlivých částí; část, která není celé číslo (například přípona sestavení), vyvolá `ValueError`. Podle výskytu jména ve zdroji ho používají oba případy modulu.

## Modul 6: `test_d6_matice_2026_10_06.py`

**Zdroj:** `admin-dashboard/tests/test_d6_matice_2026_10_06.py`

Matice verzí vydání D6 (6. 10. 2026): podle docstringu má backend 1.37.5 řádek v matici (bez migrace, schéma 0102, výpočet dávky beze změny) a dohled je 1.15.14, nejnovější APK dál 1.24.0. Modul importuje `app.versions` jako `v` a slovník `BACKEND_COMPATIBILITY`; matici popisuje [Reference verzí a kompatibility dohledu](../dohled/verze.md) a [Známé verze v aktuální matici dohledu](../dohled/matice-verzi.md). Verzi jako n-tici celých čísel skládá helper [`_verze`](#symbol-ce3a68e8c56d87b6). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-26699da4f6e27500"></a>
#### 1. Řádek backendu 1.37.5 v matici a dolní mez očekávané verze

**ID:** `SYMBOL-26699da4f6e27500` · **Funkce:** `20–29` · **Původní název:** `test_backend_1_37_5_d6_2026_10_06`

**Příprava:** Konstanty `v.BACKEND_VERSION_EXPECTED` a `v.VERDICT_OK` a řádek `BACKEND_COMPATIBILITY["1.37.5"]`; verze převedená přes [`_verze`](#symbol-ce3a68e8c56d87b6).

**Požadovaný assert contract:** `BACKEND_VERSION_EXPECTED` je jako n-tice aspoň (1, 37, 5); `verdict` řádku se rovná `VERDICT_OK`; `note` obsahuje `0102`, `BEZ migrace`, `beze změny`, `gb024-v22` a `1.24.0`.

**Meze:** Komentář na ř. 21–22 (V-1 (D7 + D8, 6. 10. 2026)) říká, že přesné „teď“ hlídá `test_d7d8_matice_2026_10_06.py` a tento modul jen řádek 1.37.5 a dolní mez. Poznámku test prohledává jen na uvedené řetězce; docstring řetězec `gb024-v22` nezmiňuje. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

<a id="symbol-3822ddad65e87084"></a>
#### 2. Dohled aspoň 1.15.14 a APK aspoň 1.24.0

**ID:** `SYMBOL-3822ddad65e87084` · **Funkce:** `32–34` · **Původní název:** `test_dohled_1_15_14_apk_beze_zmeny_2026_10_06`

**Příprava:** Konstanty `v.DASHBOARD_VERSION` a `v.CURRENT_APP_VERSION` převedené přes [`_verze`](#symbol-ce3a68e8c56d87b6).

**Požadovaný assert contract:** `DASHBOARD_VERSION` je jako n-tice aspoň (1, 15, 14) a `CURRENT_APP_VERSION` aspoň (1, 24, 0).

**Meze:** Komentáře u obou asercí (ř. 33 a 34) uvádějí „ne starší než“; docstring jmenuje stav vydání (dohled 1.15.14, APK 1.24.0), kód porovnává jen dolní mez. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-d6-matice-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_d6_matice_2026_10_06.py` · **Umístění:** `1–39` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: vydání D6 (6. 10. 2026), matice verzí backend 1.37.5 a dohled 1.15.14, APK beze změny 1.24.0, a seznam „CO SE HLÍDÁ“. Importuje `app.versions` jako `v` a `BACKEND_COMPATIBILITY`.

<a id="symbol-ce3a68e8c56d87b6"></a>
#### `_verze`

**ID:** `SYMBOL-ce3a68e8c56d87b6` · **Umístění:** `16–17` · **Role:** pomocná definice

Vstup: verze jako text s tečkami. Vrátí n-tici celých čísel jednotlivých částí; část, která není celé číslo (například přípona sestavení), vyvolá `ValueError`. Podle výskytu jména ve zdroji ho používají oba případy modulu.

## Modul 7: `test_d7d8_matice_2026_10_06.py`

**Zdroj:** `admin-dashboard/tests/test_d7d8_matice_2026_10_06.py`

Matice verzí vydání D7 + D8 (6. 10. 2026): podle docstringu má backend 1.37.6 řádek v matici (bez migrace, schéma 0102, výpočet dávky beze změny) a dohled je 1.15.15, nejnovější APK dál 1.24.0. Modul importuje `app.versions` jako `v` a slovník `BACKEND_COMPATIBILITY`; matici popisuje [Reference verzí a kompatibility dohledu](../dohled/verze.md) a [Známé verze v aktuální matici dohledu](../dohled/matice-verzi.md). Verzi jako n-tici celých čísel skládá helper [`_verze`](#symbol-8e0feb2354ec0e24). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-f6c009d4decf908a"></a>
#### 1. Řádek backendu 1.37.6 v matici a dolní mez očekávané verze

**ID:** `SYMBOL-f6c009d4decf908a` · **Funkce:** `20–30` · **Původní název:** `test_backend_1_37_6_d7d8_2026_10_06`

**Příprava:** Konstanty `v.BACKEND_VERSION_EXPECTED` a `v.VERDICT_OK` a řádek `BACKEND_COMPATIBILITY["1.37.6"]`; verze převedená přes [`_verze`](#symbol-8e0feb2354ec0e24).

**Požadovaný assert contract:** `BACKEND_VERSION_EXPECTED` je jako n-tice aspoň (1, 37, 6); `verdict` řádku se rovná `VERDICT_OK`; `note` obsahuje `0102`, `BEZ migrace`, `beze změny`, `gb024-v23` a `1.24.0`; navíc obsahuje `1.15.15`.

**Meze:** Komentář na ř. 21–22 (V-1 (R-1, 7. 10. 2026)) říká, že přesné „teď“ hlídá `test_r1_matice_2026_10_07.py` a tento modul jen řádek 1.37.6 a dolní mez. Poznámku test prohledává jen na uvedené řetězce; docstring uvádí cache `gb024-v23`. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

<a id="symbol-349362aa07da2c84"></a>
#### 2. Dohled aspoň 1.15.15 a APK aspoň 1.24.0

**ID:** `SYMBOL-349362aa07da2c84` · **Funkce:** `33–35` · **Původní název:** `test_dohled_1_15_15_apk_beze_zmeny_2026_10_06`

**Příprava:** Konstanty `v.DASHBOARD_VERSION` a `v.CURRENT_APP_VERSION` převedené přes [`_verze`](#symbol-8e0feb2354ec0e24).

**Požadovaný assert contract:** `DASHBOARD_VERSION` je jako n-tice aspoň (1, 15, 15) a `CURRENT_APP_VERSION` aspoň (1, 24, 0).

**Meze:** Komentáře u obou asercí (ř. 34 a 35) uvádějí „ne starší než“; docstring jmenuje stav vydání (dohled 1.15.15, APK 1.24.0), kód porovnává jen dolní mez. Vazba: bez CALC karty (případ kontroluje řádek a konstanty matice verzí, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-d7d8-matice-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_d7d8_matice_2026_10_06.py` · **Umístění:** `1–40` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: vydání D7 + D8 (6. 10. 2026), matice verzí backend 1.37.6 a dohled 1.15.15, APK beze změny 1.24.0, a seznam „CO SE HLÍDÁ“. Importuje `app.versions` jako `v` a `BACKEND_COMPATIBILITY`.

<a id="symbol-8e0feb2354ec0e24"></a>
#### `_verze`

**ID:** `SYMBOL-8e0feb2354ec0e24` · **Umístění:** `16–17` · **Role:** pomocná definice

Vstup: verze jako text s tečkami. Vrátí n-tici celých čísel jednotlivých částí; část, která není celé číslo (například přípona sestavení), vyvolá `ValueError`. Podle výskytu jména ve zdroji ho používají oba případy modulu.

## Modul 8: `test_dnd_unknown_je_v_nalezech_2026_09_21.py`

**Zdroj:** `admin-dashboard/tests/test_dnd_unknown_je_v_nalezech_2026_09_21.py`

Modul (21. 9. 2026, balíček B4 „dohled“) hlídá podle docstringu pět bodů: důvody „nevíme“ `dnd_unknown` a `monitoring_unknown` mají český popisek pro zprávu i obrazovku, `dnd_unknown` se na stránce `/patients` vykreslí jako nález s textem, mapa popisků v šabloně `patients.html` a `PATIENT_REASON_LABELS` v `app/policy.py` mají stejné klíče, popisky jsou holý text a popisek `heartbeat_never` ve zprávě netvrdí příčinu. Text zprávy dává [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) z [pravidel dohledu](../dohled/pravidla.md); stránku pacientů popisuje [Reference stránky pacientů](../dohled/patients-stranka.md). Klíče inline mapy šablony čte helper [`_template_reason_keys`](#symbol-1039d21d32f2f35c). Z conftestu importuje funkce `envelope`, `patient` a `patient_ops_data`. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`. Conftest dohledu patří do dávky W2-46 a při sestavení této stránky neměl přijatou referenci; zde je čten jako text jen v rozsahu, který tyto testy používají. Fixture `fake_api` vrací novou atrapu klienta backendu `FakeApiClient` s výchozími odpověďmi podle endpointu (slovník `responses`) a s provozním přehledem pacientů (`patient_ops`). `admin_client` je testovací klient aplikace dohledu z [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) nad touto atrapou, přihlášený přes `/login` (přihlašovací údaje fixture se zde neopisují). V jednom případu jde o tutéž atrapu, takže změna `fake_api.responses` nebo `fake_api.patient_ops` se projeví ve vykreslené stránce. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-8e4ef997f78d9b88"></a>
#### 1. Důvod `dnd_unknown` má ve zprávě český text

**ID:** `SYMBOL-8e4ef997f78d9b88` · **Funkce:** `53–57` · **Původní název:** `test_dnd_unknown_ma_cesky_popisek_pro_zpravu`

**Příprava:** [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) s klíčem `dnd_unknown`.

**Požadovaný assert contract:** Text se nerovná `dnd_unknown` a obsahuje `Nerušit` a `nevíme`.

**Meze:** Celé znění popisku test nekontroluje. Vazba: bez CALC karty (případ kontroluje text nebo popisek dohledu, ne výpočet).

<a id="symbol-6b91b503fe590ac6"></a>
#### 2. Důvod `monitoring_unknown` má ve zprávě český text

**ID:** `SYMBOL-6b91b503fe590ac6` · **Funkce:** `60–64` · **Původní název:** `test_monitoring_unknown_ma_cesky_popisek_pro_zpravu`

**Příprava:** [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) s klíčem `monitoring_unknown`.

**Požadovaný assert contract:** Text se nerovná `monitoring_unknown` a obsahuje `nevíme`.

**Meze:** Podle docstringu backend tento důvod posílá od 31. 8.; test to nedokládá. Vazba: bez CALC karty (případ kontroluje text nebo popisek dohledu, ne výpočet).

<a id="symbol-fe0080935085d286"></a>
#### 3. Na stránce pacientů je `dnd_unknown` nález s textem

**ID:** `SYMBOL-fe0080935085d286` · **Funkce:** `69–81` · **Původní název:** `test_dnd_unknown_je_na_strance_pacienta_jako_nalez`

**Příprava:** Fixtures `admin_client` a `fake_api`; řádek pacienta z `patient` (conftest) se stavem `unknown`, důvodem `dnd_unknown` a `permissions.dnd_bypass_active` rovným `None`; `fake_api.patient_ops` nahrazen obálkou `envelope` s daty z `patient_ops_data` (nejhorší stav `unknown`); HTML stránky `/patients`.

**Požadovaný assert contract:** HTML obsahuje `telefon neřekl, jestli hypo alarm přebíjí režim Nerušit` a `nevíme, jestli přebíjí Nerušit`; neobsahuje `Nerušit může hypo alarm umlčet` ani `hypo alarm přebíjí Nerušit</span>`.

**Meze:** Že se na stránce neobjeví syrový klíč `dnd_unknown` (docstring: „ne syrový klíč“), test samostatně nekontroluje; hledá jen uvedené věty v celé stránce. Vazba: bez CALC karty (případ kontroluje vykreslený text stránky dohledu, ne výpočet).

<a id="symbol-a049a688a0e8229c"></a>
#### 4. Šablona a `policy` znají stejné důvody

**ID:** `SYMBOL-a049a688a0e8229c` · **Funkce:** `86–94` · **Původní název:** `test_sablona_a_policy_znaji_stejne_duvody`

**Příprava:** Klíče z [`_template_reason_keys`](#symbol-1039d21d32f2f35c) a klíče slovníku `PATIENT_REASON_LABELS`.

**Požadovaný assert contract:** Oba rozdíly množin klíčů jsou prázdné a klíče šablony obsahují `dnd_unknown` a `monitoring_unknown`.

**Meze:** Porovnává jen klíče, ne texty popisků. Vazba: bez CALC karty (případ kontroluje zdrojový text šablony, ne výpočet).

<a id="symbol-80db4c0777f31c6a"></a>
#### 5. Popisky důvodů jsou holý text

**ID:** `SYMBOL-80db4c0777f31c6a` · **Funkce:** `99–108` · **Původní název:** `test_popisky_duvodu_jsou_holy_text_bez_markdownu`

**Příprava:** Popisky `PATIENT_REASON_LABELS` a dvojice klíč a popisek z bloku šablony `patients.html` mezi `{% for reason in p.reasons %}` a `.get(reason, reason)` (regulární výraz po řádcích, popisek v jednoduchých uvozovkách).

**Požadovaný assert contract:** Žádný popisek ve slovníku ani v šabloně neobsahuje hvězdičku ani zpětný apostrof.

**Meze:** Blok šablony vyhledá samo stejným postupem jako helper `_template_reason_keys`, který nevolá. Jiné značky Markdownu test nehledá. Vazba: bez CALC karty (případ kontroluje zdrojový text šablony, ne výpočet).

<a id="symbol-cce7987cc32013ee"></a>
#### 6. Zpráva o `heartbeat_never` nehádá příčinu

**ID:** `SYMBOL-cce7987cc32013ee` · **Funkce:** `113–120` · **Původní název:** `test_heartbeat_never_ve_zprave_nehada_pricinu`

**Příprava:** [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) s klíčem `heartbeat_never`.

**Požadovaný assert contract:** Text převedený na malá písmena neobsahuje `starší` ani `apk` a původní text obsahuje `nevíme`.

**Meze:** Podle docstringu obrazovku hlídá `test_patients_ops_2026_08_31` (zde nečten). Vazba: bez CALC karty (případ kontroluje text nebo popisek dohledu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-dnd-unknown-je-v-nalezech-2026-09-21"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_dnd_unknown_je_v_nalezech_2026_09_21.py` · **Umístění:** `1–120` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: 21. 9. 2026, BACKLOG přibližně ř. 2746, balíček B4 „dohled“, pět hlídaných bodů. Importuje `re`, `Path`, z `app.policy` `PATIENT_REASON_LABELS` a `patient_reason_text` a z `tests.conftest` `envelope`, `patient` a `patient_ops_data`. Konstanta `_TEMPLATE` nemá vlastní identitu.

<a id="symbol-1039d21d32f2f35c"></a>
#### `_template_reason_keys`

**ID:** `SYMBOL-1039d21d32f2f35c` · **Umístění:** `36–48` · **Role:** pomocná definice

Bez vstupů. Přečte šablonu `app/templates/patients.html` (cesta od složky `admin-dashboard`), vezme blok od `{% for reason in p.reasons %}` po nejbližší další `.get(reason, reason)` a vrátí množinu klíčů z řádků tvaru `'klíč': '` (jen malá písmena a podtržítko). Prázdná množina vyvolá `AssertionError` se zprávou, že inline mapa nebyla nalezena. Podle výskytu jména ve zdroji ho používá 1 ze 6 případů modulu (č. 4).

## Modul 9: `test_dohled_nelze_lhat_zelene_2026_09_07.py`

**Zdroj:** `admin-dashboard/tests/test_dohled_nelze_lhat_zelene_2026_09_07.py`

Modul hlídá podle docstringu, že dohled neukazuje zelenou, když backend nedostává data: 1.–4. 9. 2026 podle docstringu Oura nestahovala a dohled svítil zeleně; rozbor `docs/AUDIT-DOHLED-2026-09-04-*.md` se zde nečetl. Oddíl 1 kontroluje kartu čerstvosti ingestů na stránce `/system` (bez `None`, s poctivou větou o počtu účtů), oddíl 2 nápovědu plánovaných úloh na stránkách `/system` a `/`, oddíl 3 vykreslení sondy `data.ingest` (tabulka toku dat ze zdrojů) a oddíl 4 poplach `ingest_pipeline` hlídače [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a funkci [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) z [reference hlídače](../dohled/hlidac.md). Řádky zdrojů skládají helpery [`_suppressed_source`](#symbol-e635ca35c12abb55), [`_ok_source`](#symbol-9df00a99c858128a) a [`_flow`](#symbol-da5cb813f5560ea0), odpovědi pro hlídač helper [`_sources`](#symbol-dab42e8f94dead00) a hlídač s pevným časem helper [`_watcher`](#symbol-77bcb490955243d3). Z conftestu importuje `envelope` a `suppressed_k_responses`. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`. Conftest dohledu patří do dávky W2-46 a při sestavení této stránky neměl přijatou referenci; zde je čten jako text jen v rozsahu, který tyto testy používají. Fixture `fake_api` vrací novou atrapu klienta backendu `FakeApiClient` s výchozími odpověďmi podle endpointu (slovník `responses`) a s provozním přehledem pacientů (`patient_ops`). `admin_client` je testovací klient aplikace dohledu z [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) nad touto atrapou, přihlášený přes `/login` (přihlašovací údaje fixture se zde neopisují). V jednom případu jde o tutéž atrapu, takže změna `fake_api.responses` nebo `fake_api.patient_ops` se projeví ve vykreslené stránce. Výchozí data atrapy podle `conftest.py`: v sondě `/system` Dexcom teče (stáří 300 s), Oura je zastaralá (259 200 s, tedy 72 h) a Health Connect sem nic nedodal (`not_instrumented`); na kartě `/system/ingest-health` mají Dexcom, Garmin i Oura po jednom připojeném účtu (Oura s `pipeline_state` `stale`) a Libre ani Health Connect nikdo připojené nemá (`not_configured`). Případy jsou synchronní; poslední volá asynchronní metodu hlídače přes `asyncio.run`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-bd6a4a9594e81eeb"></a>
#### 1. Karta čerstvosti pod k-prahem nevypíše `None` a řekne proč

**ID:** `SYMBOL-bd6a4a9594e81eeb` · **Funkce:** `66–85` · **Původní název:** `test_suppressed_ingest_rika_proc_a_nevypisuje_none`

**Příprava:** Fixtures `admin_client` a `fake_api`; odpovědi atrapy doplněné o tvar se zapnutou k-suppression ze `suppressed_k_responses` (conftest: pět zdrojů ve stavu `suppressed` s důvodem `cohort_below_k` a prahem 5 účtů); stránka `/system`.

**Požadovaný assert contract:** Stav odpovědi je 200; text neobsahuje `připojeno None` ani `medián None`; obsahuje `cohort_below_k`, `Neukazujeme to — připojených účtů je míň než 5` a `AGGREGATE_K_SUPPRESSION`.

**Meze:** Podle docstringu tento tvar od 18. 9. 2026 posílá jen starší backend nebo backend s vrácenou suppression, proto ho test dosazuje výslovně. Pomlčku ani nulu za měření, které docstring také zakazuje, test nehledá. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-1a0b56116cb64c23"></a>
#### 2. Bez k-prahu karta ukazuje čísla a přizná jeden účet

**ID:** `SYMBOL-1a0b56116cb64c23` · **Funkce:** `88–108` · **Původní název:** `test_prah_sundan_karta_ukazuje_cisla_a_nevypisuje_none`

**Příprava:** Fixture `admin_client`; výchozí data atrapy bez suppression; stránka `/system`.

**Požadovaný assert contract:** Stav 200; text neobsahuje `připojeno None` ani `medián None`; obsahuje `připojen 1 účet`, `je JEDEN, takže „agregát“ je ve skutečnosti hodnota jednoho člověka` a `nikdo ho nemá připojený`; neobsahuje `sonda tohohle zdroje selhala`.

**Meze:** Ke kterému zdroji se věty vážou, test neurčuje; hledá je v celé stránce. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-8466b4c6782891f4"></a>
#### 3. Smíšený stav: čísla u jednoho zdroje, závora u druhého

**ID:** `SYMBOL-8466b4c6782891f4` · **Funkce:** `111–131` · **Původní název:** `test_smiseny_stav_ukaze_cisla_i_poctivou_zavoru`

**Příprava:** Fixtures `admin_client` a `fake_api`; odpověď `/system/ingest-health` nahrazena obálkou ve stavu `ok` s prahem 5 a dvěma zdroji: Dexcom z [`_ok_source`](#symbol-9df00a99c858128a) (8 připojených, 7 čerstvých, 87,5 %, medián stáří 300 s) a Oura z [`_suppressed_source`](#symbol-e635ca35c12abb55).

**Požadovaný assert contract:** Stav 200; text obsahuje `připojeno 8 · čerstvých 87.5 % · medián 300 s` a `neukazujeme — připojených účtů je míň než 5` a neobsahuje `připojeno None`.

**Meze:** Čísla se tisknou s desetinnou tečkou (`87.5`); test hlídá přesné řetězce, ne jejich umístění u zdroje. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-3dda1048fa4f05d1"></a>
#### 4. Selhaná sonda zdroje říká „nevíme“

**ID:** `SYMBOL-3dda1048fa4f05d1` · **Funkce:** `134–146` · **Původní název:** `test_selhana_sonda_zdroje_rika_nevime_ne_none`

**Příprava:** Fixtures `admin_client` a `fake_api`; odpověď `/system/ingest-health` ve stavu `ok` s prahem 5 a jediným zdrojem Libre ve stavu `unknown` (`connected_users` `None`, `pipeline_state` `unknown`); stránka `/system`.

**Požadovaný assert contract:** Text obsahuje `sonda tohohle zdroje selhala — nevíme` a neobsahuje `připojeno None`.

**Meze:** Stavový kód odpovědi test nečte. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-51f608b11d9ff776"></a>
#### 5. Nápověda plánovaných úloh neslibuje tok dat

**ID:** `SYMBOL-51f608b11d9ff776` · **Funkce:** `153–169` · **Původní název:** `test_napoveda_planovanych_uloh_nelze_o_toku_dat`

**Příprava:** Fixtures `admin_client` a `fake_api`; odpověď `/overview` nahrazena daty se `system.schedulers` `ok` a `privacy.clinical_cards` `None`; stránky `/system` a `/` (podle docstringu Systém a Přehled).

**Požadovaný assert contract:** Na obou stránkách text obsahuje `⏰ Plánované úlohy` a `NEŘÍKÁ, ŽE TEČOU DATA` a neobsahuje `Když stojí, přestanou téct data.`

**Meze:** Celé znění nápovědy test nekontroluje. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-20d4fbaa8dab05f8"></a>
#### 6. Sonda toku dat je vidět i se stářím

**ID:** `SYMBOL-20d4fbaa8dab05f8` · **Funkce:** `176–184` · **Původní název:** `test_sonda_toku_zdroju_je_videt_i_s_duvodem`

**Příprava:** Fixture `admin_client`; výchozí sonda `data.ingest` atrapy; stránka `/system`.

**Požadovaný assert contract:** Text obsahuje `🚰 Tok dat ze zdrojů`, `system.ingest[oura]`, `naposledy před 72.0 h` a `naposledy před 5 min`.

**Meze:** Podle komentářů odpovídá 72 h Ouře (v atrapě 259 200 s) a 5 min Dexcomu (300 s); přiřazení textu k řádkům test neověřuje. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-85209d6fc2702bfd"></a>
#### 7. Nepoužívaný zdroj nedostane odznak stavu

**ID:** `SYMBOL-85209d6fc2702bfd` · **Funkce:** `187–205` · **Původní název:** `test_nepouzivany_zdroj_nebarvi_platformu`

**Příprava:** Fixture `admin_client`; výchozí data atrapy (Health Connect `not_instrumented`); stránka `/system`.

**Požadovaný assert contract:** `not_instrumented` je ve `WARNING_STATES` (podle komentáře pojistka proti bezzubému testu); text obsahuje `tenhle zdroj sem nikdy nic nedodal`; úsek od `system.ingest[health_connect]` zkrácený na první `<div class="metric-row` a potom na první `</section>` neobsahuje `status-badge`.

**Meze:** Že by `dashboard.js` z odznaku barvil platformu, říká docstring; skript se nečte. Když hranice v úseku chybí, zůstane úsek až do konce stránky. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-c74292f87811c19f"></a>
#### 8. Sonda bez dat je „nevíme“, ne prázdno

**ID:** `SYMBOL-c74292f87811c19f` · **Funkce:** `208–215` · **Původní název:** `test_sonda_bez_dat_je_nevime_ne_prazdno`

**Příprava:** Fixtures `admin_client` a `fake_api`; odpověď `/system` nahrazena kopií, jejíž data mají jen `ingest` jako prázdný seznam.

**Požadovaný assert contract:** Text stránky `/system` obsahuje `Sonda toku zdrojů nic neposlala`.

**Meze:** Docstring mluví o starším backendu, který pole `ingest` neposílá; test posílá prázdný seznam a chybějící pole samo nezkouší. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-d56235e46e0990ba"></a>
#### 9. Karta čerstvosti vyhlásí poplach i na `stale`

**ID:** `SYMBOL-d56235e46e0990ba` · **Funkce:** `266–275` · **Původní název:** `test_kanon_karta_alarmuje_i_na_stale`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad odpověďmi `overview` (prázdný `system`), `system` (prázdná data) a `ingest` s jediným zdrojem s `pipeline_state` `stale`, každou v obálce `envelope`.

**Požadovaný assert contract:** Výsledek má `ingest_pipeline` `True` a `stale` je v `INGEST_FLOW_ALERT_STATES`.

**Meze:** Jiné stavy ani jiné klíče výsledku test nečte. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-e1fa6fad292ef882"></a>
#### 10. Pod k-prahem vyhlásí poplach sonda toku

**ID:** `SYMBOL-e1fa6fad292ef882` · **Funkce:** `278–288` · **Původní název:** `test_pod_prahem_k_vyhlasi_poplach_platformni_sonda`

**Příprava:** Hlídač z [`_watcher`](#symbol-77bcb490955243d3) s prázdným seznamem zpráv; [`_apply_ingest_flow`](../dohled/hlidac.md#symbol-c5eb7e94bc48670a) nad odpověďmi z [`_sources`](#symbol-dab42e8f94dead00) pro tok Oura `stale` se stářím 3 × 86 400 s (3 dny) a Dexcom `ok` se stářím 300 s z [`_flow`](#symbol-da5cb813f5560ea0), s kartou celou ve stavu `suppressed` (výchozí `kanon_state`); prázdný slovník `observed`.

**Požadovaný assert contract:** `observed["ingest_pipeline"]` je `True`.

**Meze:** Docstring mluví o dvou osobách; počet osob v datech není, karta je jen ve stavu `suppressed`. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-3a0f7a731d1e53a9"></a>
#### 11. Dlouho nepoužívaný zdroj nezvoní

**ID:** `SYMBOL-3a0f7a731d1e53a9` · **Funkce:** `291–301` · **Původní název:** `test_zdroj_ktery_se_uz_nepouziva_nezvoni`

**Příprava:** Hlídač z [`_watcher`](#symbol-77bcb490955243d3); tok jen Libre `stale` se stářím `INGEST_EXPECTED_WITHIN_SECONDS` + 86 400 s (o den víc než lhůta očekávání) z [`_flow`](#symbol-da5cb813f5560ea0) a [`_sources`](#symbol-dab42e8f94dead00); prázdný `observed`.

**Požadovaný assert contract:** `observed["ingest_pipeline"]` je `False`.

**Meze:** Hodnotu `INGEST_EXPECTED_WITHIN_SECONDS` test nečte; podle docstringu jde o zdroj, který se měsíce nepoužívá. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-cd7044171d2d8212"></a>
#### 12. Stárnoucí data ještě nezvoní

**ID:** `SYMBOL-cd7044171d2d8212` · **Funkce:** `304–310` · **Původní název:** `test_stárnouci_data_jeste_nezvoni`

**Příprava:** Hlídač z [`_watcher`](#symbol-77bcb490955243d3); tok Oura `degraded` se stářím 40 × 3600 s (40 h) z [`_flow`](#symbol-da5cb813f5560ea0) a [`_sources`](#symbol-dab42e8f94dead00).

**Požadovaný assert contract:** `observed["ingest_pipeline"]` je `False`.

**Meze:** Jen jeden stav `degraded` s jedním stářím. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-af33aff0434d473f"></a>
#### 13. Zdroj, který nikdy nic nedodal, nezvoní

**ID:** `SYMBOL-af33aff0434d473f` · **Funkce:** `313–318` · **Původní název:** `test_zdroj_ktery_nikdy_nic_nedodal_nezvoni`

**Příprava:** Hlídač z [`_watcher`](#symbol-77bcb490955243d3); tok Health Connect `not_instrumented` se stářím `None` z [`_flow`](#symbol-da5cb813f5560ea0) a [`_sources`](#symbol-dab42e8f94dead00).

**Požadovaný assert contract:** `observed["ingest_pipeline"]` je `False`.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-7c992776d040ba65"></a>
#### 14. Západka nedovolí falešné zotavení

**ID:** `SYMBOL-7c992776d040ba65` · **Funkce:** `321–335` · **Původní název:** `test_zapadka_nedovoli_falesne_zotaveni`

**Příprava:** Jeden hlídač z [`_watcher`](#symbol-77bcb490955243d3): první volání [`_apply_ingest_flow`](../dohled/hlidac.md#symbol-c5eb7e94bc48670a) s Ourou `ok` (3600 s), druhé s novým `observed` a Ourou `stale` se stářím `INGEST_EXPECTED_WITHIN_SECONDS` + 86 400 s (o den víc než lhůta očekávání); obě odpovědi z [`_sources`](#symbol-dab42e8f94dead00) a [`_flow`](#symbol-da5cb813f5560ea0).

**Požadovaný assert contract:** Po prvním volání je `ingest_pipeline` `False`, po druhém `True`.

**Meze:** Že výsledek druhého volání závisí na prvním, test sám neporovnává; obdobný vstup bez předchozího volání má případ 11 (jiný zdroj, Libre). Okno 30 dní z docstringu test nečte. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-e8d9b4d8d5dd52a7"></a>
#### 15. Sonda toku poplach karty neruší

**ID:** `SYMBOL-e8d9b4d8d5dd52a7` · **Funkce:** `338–343` · **Původní název:** `test_sonda_nikdy_nerusi_poplach_z_kanon_karty`

**Příprava:** Hlídač z [`_watcher`](#symbol-77bcb490955243d3); `observed` předem s `ingest_pipeline` `True`; [`_apply_ingest_flow`](../dohled/hlidac.md#symbol-c5eb7e94bc48670a) s Ourou `ok` (3600 s) z [`_flow`](#symbol-da5cb813f5560ea0) a [`_sources`](#symbol-dab42e8f94dead00).

**Požadovaný assert contract:** Po volání zůstává `ingest_pipeline` `True`.

**Meze:** Docstring říká, že metoda smí poplach jen přidat; test zkouší jen tento vstup. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-f116142ca6a909cc"></a>
#### 16. Zpráva jmenuje zdroj, který neteče

**ID:** `SYMBOL-f116142ca6a909cc` · **Funkce:** `346–357` · **Původní název:** `test_zprava_rekne_KTERY_zdroj_neteče`

**Příprava:** Hlídač z [`_watcher`](#symbol-77bcb490955243d3); [`_apply_ingest_flow`](../dohled/hlidac.md#symbol-c5eb7e94bc48670a) s Ourou `stale` (3 dny) z [`_flow`](#symbol-da5cb813f5560ea0) a [`_sources`](#symbol-dab42e8f94dead00), potom [`_payload`](../dohled/hlidac.md#symbol-dd89887c18014098) pro `ingest_pipeline` se závažností `critical` a časem 4. 9. 2026 00:00 UTC.

**Požadovaný assert contract:** `message` obsahuje `Oura`, `component` je `ingest_pipeline` a `url` končí `/system`.

**Meze:** Celé znění zprávy test nekontroluje. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-a8399143717045dc"></a>
#### 17. Zpráva o zotavení má pravdivý text

**ID:** `SYMBOL-a8399143717045dc` · **Funkce:** `360–368` · **Původní název:** `test_zotaveni_pouziva_pravdivy_text`

**Příprava:** Definice `ALERTS["ingest_pipeline"]` ([`AlertDefinition`](../dohled/hlidac.md#symbol-2f3ec51dbb2bd3bb)); hlídač z [`_watcher`](#symbol-77bcb490955243d3) a [`_payload`](../dohled/hlidac.md#symbol-dd89887c18014098) pro `ingest_pipeline` se stavem `recovery` a časem 4. 9. 2026 00:00 UTC.

**Požadovaný assert contract:** `recovery` definice se rovná `GlucoBite dohled: data ze zdrojů zase přitékají` a `message` zprávy se rovná tomuto textu.

**Meze:** Jen zpráva o zotavení. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-835a05f229f0a68a"></a>
#### 18. Celý cyklus hlídače pošle jednu zprávu o nepřitékajících datech

**ID:** `SYMBOL-835a05f229f0a68a` · **Funkce:** `371–406` · **Původní název:** `test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech`

**Příprava:** Seznam `sent`; tok Oura `stale` (3 dny) a Dexcom `ok` (300 s) z [`_flow`](#symbol-da5cb813f5560ea0), odpovědi z [`_sources`](#symbol-dab42e8f94dead00). Vnořená třída [`test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech._Client`](#symbol-c4ff96554ba9a22f) vrací podle endpointu připravené odpovědi; hlídač z [`_watcher`](#symbol-77bcb490955243d3) se seznamem `sent` dostane její instanci jako `_client` a [`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) běží přes `asyncio.run`.

**Požadovaný assert contract:** Mezi odeslanými zprávami je právě jedna s `component` `ingest_pipeline`; její `message` obsahuje `Oura` a `severity` je `critical`.

**Meze:** Jiné zprávy cyklu test nepočítá. Podle komentáře vrací `/accounts-consents` data bez pole `sber_bez_souhlasu` (stav `ok`, prázdná data), takže poplach o souhlasech nevznikne. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-dohled-nelze-lhat-zelene-2026-09-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_dohled_nelze_lhat_zelene_2026_09_07.py` · **Umístění:** `1–411` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: „LŽE ZELENĚ“, výpadek Oury 1.–4. 9. 2026, čtyři cesty, kterými to mělo vyjít ven, proč to testy nechytily a příkaz pro ruční běh. Importuje `asyncio`, `datetime`, `timezone`, z `app.alerting` `ALERTS`, `HAAlertWatcher` a `evaluate_sources`, z `app.api_client` `BackendCredentials`, z `app.policy` `INGEST_EXPECTED_WITHIN_SECONDS`, `INGEST_FLOW_ALERT_STATES` a `WARNING_STATES` a z `tests.conftest` `envelope` a `suppressed_k_responses`.

<a id="symbol-e635ca35c12abb55"></a>
#### `_suppressed_source`

**ID:** `SYMBOL-e635ca35c12abb55` · **Umístění:** `49–54` · **Role:** pomocná definice

Vstupy: klíč zdroje a druh (výchozí `daily`). Vrátí řádek karty čerstvosti ve stavu `suppressed` s důvodem `cohort_below_k`, prahem 5 účtů a `connected_users` `None` (podle docstringu jako `get_ingest_health` pod prahem k ≥ 5). Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 3); dále helper [`_sources`](#symbol-dab42e8f94dead00).

<a id="symbol-9df00a99c858128a"></a>
#### `_ok_source`

**ID:** `SYMBOL-9df00a99c858128a` · **Umístění:** `57–63` · **Role:** pomocná definice

Vstupy: klíč zdroje a druh (výchozí `realtime`). Vrátí řádek karty ve stavu `ok`: 8 připojených a 7 čerstvých účtů, 87,5 %, medián stáří 300 s, 90. percentil 900 s, `pipeline_state` `ok` a práh čerstvosti 1800 s. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 3).

<a id="symbol-da5cb813f5560ea0"></a>
#### `_flow`

**ID:** `SYMBOL-da5cb813f5560ea0` · **Umístění:** `222–225` · **Role:** pomocná definice

Vstupy: klíč zdroje, stav a stáří v sekundách. Vrátí řádek sondy toku s druhem `daily`, `freshness` rovným stavu a posledním příjmem 1. 9. 2026 05:00 UTC. Podle výskytu jména ve zdroji ho používá 8 z 18 případů modulu (č. 10, 11, 12, 13, 14, 15, 16, 18).

<a id="symbol-dab42e8f94dead00"></a>
#### `_sources`

**ID:** `SYMBOL-dab42e8f94dead00` · **Umístění:** `228–246` · **Role:** pomocná definice

Vstupy: seznam řádků toku a jménem `kanon_state` (výchozí `suppressed`). Pro `suppressed` složí řádky karty z [`_suppressed_source`](#symbol-e635ca35c12abb55), jinak řádky jen s klíčem a `pipeline_state`. Vrátí slovník odpovědí pro hlídač (`overview`, `system` s tokem v `ingest`, `models`, `ingest` s kartou, `model_a`, `shadow`, `errors` a `patients` s prázdným seznamem pacientů a nejhorším stavem `ok`), každou v obálce `envelope`. Jiné místo modulu `kanon_state` nepředává, takže druhá větev se v modulu nepoužije. Podle výskytu jména ve zdroji ho používá 8 z 18 případů modulu (č. 10, 11, 12, 13, 14, 15, 16, 18).

<a id="symbol-77bcb490955243d3"></a>
#### `_watcher`

**ID:** `SYMBOL-77bcb490955243d3` · **Umístění:** `249–263` · **Role:** pomocná definice

Vstup: seznam pro odeslané zprávy. Vrátí [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) bez klienta, se syntetickým přihlašovacím jménem a heslem, adresou webhooku a adresou dohledu (hodnoty se zde neopisují), intervalem 1 s, připomínkou po 3 h, odesílačem [`_watcher.sender`](#symbol-720d37045b822cd3) a lambdou pro aktuální čas (tabulka vnořených funkcí). Podle výskytu jména ve zdroji ho používá 9 z 18 případů modulu (č. 10, 11, 12, 13, 14, 15, 16, 17, 18).

<a id="symbol-720d37045b822cd3"></a>
#### `_watcher.sender` (vnořená funkce)

**ID:** `SYMBOL-720d37045b822cd3` · **Umístění:** `250–251` · **Role:** pomocná definice · **Vlastník:** [`_watcher`](#symbol-77bcb490955243d3)

Asynchronní; vstupy adresa a obsah zprávy. Obsah připojí do seznamu předaného vlastníkovi, adresu nepoužije. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_watcher`) na ř. 261.

<a id="symbol-c4ff96554ba9a22f"></a>
#### `test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech._Client` (vnořená třída)

**ID:** `SYMBOL-c4ff96554ba9a22f` · **Umístění:** `377–397` · **Role:** pomocná definice · **Vlastník:** [případ 9.18 `test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech`](#symbol-835a05f229f0a68a)

Atrapa klienta backendu pro celý cyklus hlídače se třemi metodami; odpovědi bere ze slovníku `payloads` případu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 18) na ř. 400.

<a id="symbol-f46c07a08322d07e"></a>
#### `test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech._Client.login` (metoda)

**ID:** `SYMBOL-f46c07a08322d07e` · **Umístění:** `378–379` · **Role:** pomocná definice · **Vlastník:** [`test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech._Client`](#symbol-c4ff96554ba9a22f)

Vstupy: jméno a heslo (nepoužité). Vrátí [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) se dvěma syntetickými hodnotami tokenů (neopisují se).

<a id="symbol-350245eb24c488d7"></a>
#### `test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech._Client.get` (metoda)

**ID:** `SYMBOL-350245eb24c488d7` · **Umístění:** `381–394` · **Role:** pomocná definice · **Vlastník:** [`test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech._Client`](#symbol-c4ff96554ba9a22f)

Vstupy: endpoint, token a jménem `window`. Vrátí odpověď podle endpointu: `/overview`, `/system`, `/models`, `/system/ingest-health`, `/model-a/status`, `/model-a/shadow` a `/errors/top` ze slovníku `payloads` případu a `/accounts-consents` jako stav `ok` s prázdnými daty; neznámý endpoint vyvolá `KeyError`.

<a id="symbol-459fd7b4a2eeef3a"></a>
#### `test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech._Client.get_patient_ops` (metoda)

**ID:** `SYMBOL-459fd7b4a2eeef3a` · **Umístění:** `396–397` · **Role:** pomocná definice · **Vlastník:** [`test_cely_cyklus_posle_jednu_zpravu_o_neprivadenych_datech._Client`](#symbol-c4ff96554ba9a22f)

Vstup: token (nepoužitý). Vrátí odpověď `patients` ze slovníku `payloads` případu.

## Modul 10: `test_druha_tabulka_nebarvi_ztracenou_zalohu_2026_09_18.py`

**Zdroj:** `admin-dashboard/tests/test_druha_tabulka_nebarvi_ztracenou_zalohu_2026_09_18.py`

Modul (18. 9. 2026) hlídá podle docstringu, že vyměněný senzor CGM není porucha: když jeden CGM zdroj mlčí a jiný teče čerstvě, jde o tichou poznámku `cgm_backup_lost`, ne o poplach, a musí to vědět obě tabulky stránky `/system` (tok dat ze zdrojů i čerstvost ingestů). Oddíl 1 volá [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) z [pravidel dohledu](../dohled/pravidla.md) a čte konstantu `CGM_INGEST_SOURCES`; oddíl 2 čte zdrojový text šablony `app/templates/system.html` (stránku popisuje [Reference stránky Systém](../dohled/system-stranka.md)). Docstring vysvětluje, proč se rozhoduje faktem „jiný CGM zdroj teče“, ne záměrem uživatele. Pomocné funkce ani třídy modul nemá; mezi pomocnými definicemi je jen registrační kořen. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-ecf1bd65a1427dcf"></a>
#### 1. Mlčící CGM při tekoucím druhém je tichá poznámka

**ID:** `SYMBOL-ecf1bd65a1427dcf` · **Funkce:** `52–60` · **Původní název:** `test_mlcici_cgm_pri_tekoucim_druhem_je_TICHA_POZNAMKA`

**Příprava:** [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) nad dvojicemi (`dexcom`, `ok`) a (`libre`, `stale`).

**Požadovaný assert contract:** `glucose_flowing` je `True`, `libre` je v `cgm_backup_lost` a není v `alerting`.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-d32f7d42d4427df5"></a>
#### 2. Když mlčí oba CGM zdroje, poplach jde ven

**ID:** `SYMBOL-d32f7d42d4427df5` · **Funkce:** `63–76` · **Původní název:** `test_kdyz_mlci_OBA_CGM_zdroje_poplach_JDE_VEN`

**Příprava:** [`classify_ingest`](../dohled/pravidla.md#symbol-ba826f29649ecb48) nad dvojicemi (`dexcom`, `stale`) a (`libre`, `stale`).

**Požadovaný assert contract:** `glucose_flowing` je `False`, `cgm_backup_lost` je prázdná n-tice a `dexcom` i `libre` jsou v `alerting`.

**Meze:** Variantu se záměrem uživatele, o které mluví docstring, test nezkouší. Vazba: bez CALC karty (volaná pravidla dohledu a hlídače nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-bd5954b9bb6a9f0f"></a>
#### 3. Skupina CGM zdrojů: Dexcom, Libre a Syai

**ID:** `SYMBOL-bd5954b9bb6a9f0f` · **Funkce:** `79–87` · **Zmrazený rozsah (historie):** `79–82` · **Původní název:** `test_cgm_skupina_zna_prave_dexcom_a_libre`

**Příprava:** Konstanta `CGM_INGEST_SOURCES`.

**Požadovaný assert contract:** Konstanta se rovná `frozenset({"dexcom", "libre", "syai"})`.

**Meze:** Název případu říká „právě Dexcom a Libre“, aserce na ř. 87 ale vyžaduje tři zdroje včetně `syai`; podle docstringu byla skupina vědomě rozšířena 27. 10. 2026 (protějšek `test_syai_cgm_skupina_2026_10_27.py`, zde nečten). Platí kód. Vazba: bez CALC karty (případ kontroluje konstantu dohledu, ne výpočet).

<a id="symbol-e8335680aef00821"></a>
#### 4. Obě tabulky stránky Systém znají ztracenou zálohu

**ID:** `SYMBOL-e8335680aef00821` · **Funkce:** `94–112` · **Zmrazený rozsah (historie):** `89–107` · **Původní název:** `test_OBE_tabulky_na_system_znaji_ztracenou_zalohu`

**Příprava:** Zdrojový text šablony `system.html` (cesta od složky `admin-dashboard`).

**Požadovaný assert contract:** Text obsahuje `item.key in skupina.backup_lost` i `item.source_key in skupina_ing.backup_lost`.

**Meze:** Hledá řetězce kdekoli v šabloně; neověřuje, ve které tabulce nebo větvi leží, ani vykreslení. Vazba: bez CALC karty (případ kontroluje zdrojový text šablony, ne výpočet).

<a id="symbol-78c8970c1842c735"></a>
#### 5. Druhá tabulka počítá týž verdikt

**ID:** `SYMBOL-78c8970c1842c735` · **Funkce:** `115–126` · **Zmrazený rozsah (historie):** `110–121` · **Původní název:** `test_druha_tabulka_pocita_TYZ_verdikt_a_neopisuje_ho`

**Příprava:** Zdrojový text šablony `system.html`.

**Požadovaný assert contract:** Text obsahuje `{% set skupina_ing = ingest_group_summary(flow) %}` a řetězec `ingest_group_summary(flow)` je v něm právě dvakrát.

**Meze:** Že každé volání patří k jedné tabulce, test neověřuje; funkce [`ingest_group_summary`](../dohled/pravidla.md#symbol-1d91a9a636a34c26) se nevolá. Vazba: bez CALC karty (případ kontroluje zdrojový text šablony, ne výpočet).

<a id="symbol-7d34b8049d84f520"></a>
#### 6. Řádek vyměněného senzoru nedostane odznak

**ID:** `SYMBOL-7d34b8049d84f520` · **Funkce:** `129–145` · **Zmrazený rozsah (historie):** `124–140` · **Původní název:** `test_radek_vymeneneho_senzoru_NEDOSTANE_odznak`

**Příprava:** Úsek šablony `system.html` dlouhý 1200 znaků od prvního výskytu `item.source_key in skupina_ing.backup_lost`.

**Požadovaný assert contract:** Úsek obsahuje `{% set radek_state = none %}` a `glykémie teče`; neobsahuje `⚠️ porucha`, `⚠️ NEFUNGUJE` ani `⚠️ selhal`.

**Meze:** Délka úseku je pevná, takže test neověřuje, že nalezený text leží právě v této větvi. Zakázaná slova hledá jen ve tvaru s výstražným znakem a mezerou před slovem. Vazba: bez CALC karty (případ kontroluje zdrojový text šablony, ne výpočet).

<a id="symbol-64bd8e8330945ab1"></a>
#### 7. Větev ztracené zálohy stojí před obecnými větvemi

**ID:** `SYMBOL-64bd8e8330945ab1` · **Funkce:** `148–157` · **Zmrazený rozsah (historie):** `143–152` · **Původní název:** `test_vetev_stoji_PRED_obecnym_stale`

**Příprava:** Pozice prvního výskytu `item.source_key in skupina_ing.backup_lost` v šabloně `system.html` a prvního výskytu `{% elif item.state == 'unknown' %}` hledaného od 3000 znaků před ní.

**Požadovaný assert contract:** Větev ztracené zálohy stojí před nalezenou větví `unknown`; když se větev `unknown` nenajde, `index` vyvolá `ValueError`.

**Meze:** Název a docstring mluví o obecné větvi `stale`; kód porovnává pozici s větví `unknown`, ne se `stale`. Pořadí dalších větví test neověřuje. Vazba: bez CALC karty (případ kontroluje zdrojový text šablony, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-druha-tabulka-nebarvi-ztracenou-zalohu-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_druha_tabulka_nebarvi_ztracenou_zalohu_2026_09_18.py` · **Umístění:** `1–157` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: 18. 9. 2026, vyměněný senzor není porucha, pravidlo „dva seznamy téhož se vždycky rozejdou“ a zamítnutí rozhodování podle záměru uživatele (`user_data_sources`). Importuje `Path` a z `app.policy` `CGM_INGEST_SOURCES` a `classify_ingest`. Konstanta `_SABLONY` nemá vlastní identitu.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené definice a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vlastníkem je vždy nejbližší obalující případ, helper, metoda, lokální funkce nebo registrace, nikdy jiná anonymní funkce; build to ověřuje i podle rozsahů řádků. Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-f93c007170816900"></a>`SYMBOL-f93c007170816900` · 262 | `_watcher.lambda#1`, parametr `now` konstruktoru `HAAlertWatcher` | [helper modulu 9 `_watcher`](#symbol-77bcb490955243d3) | Bez vstupů vrátí pevný čas 4. 9. 2026 08:00 UTC. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „OBĚ“ nebo „nesmí“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Případy nad stránkami hledají řetězce v celém HTML; umístění v konkrétní kartě nebo řádku ověřují jen tam, kde to výslovně uvádějí. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém kódu (bez řetězců, docstringů a komentářů) opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 81 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi ani síť. `admin-dashboard/tests/conftest.py` byl přečten jako text jen v rozsahu fixture a funkcí, které tyto moduly volají. Produkční `app/policy.py`, `app/alerting.py`, `app/api_client.py`, `app/versions.py`, `app/main.py`, šablony `system.html` a `patients.html`, `dashboard.js`, `backend/services/admin_dashboard_service.py` ani cizí testové moduly a dokumenty zmíněné v docstringách se zde nečetly; odkazy vedou na jejich přijaté reference, kde existují. U šablony `system.html` autor jen vyhledal řádky větví pro orientaci; stránka z nich nic netvrdí. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
