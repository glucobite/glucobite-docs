# Testy soukromí: hesla v archivních dokumentech, odhlášení, ID token, noční token, wearables v reportu, verze widgetu a replay smazané záchrany

**Vlastník oblasti:** vývoj / testy nepřítomnosti hesel v archivních dokumentech a pravidel `.gitignore` pro zvuky alarmu, úklidu záměrů wearables při odhlášení a změně účtu, hlášení vynuceného odhlášení, ověření ID tokenu SIWC, chybějícího backend tokenu v noční smyčce, tří stavů wearables v reportu, verze Garmin widgetu a replaye smazaného záznamu záchrany.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_wearables_report_three_states_2026_09_09.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_v4_opravy_zachrana_smazana_2026_09_26.py` | `9de43e47cc4145db10d94fd0741dfae766da535eb3279ddbdba31b05849a0f0d` | 127 |
| `backend/tests/test_wearables_report_three_states_2026_09_09.py` | `e3e6c027a9dd3185d7312ff6949e83efed57db87c0879f0836cbd56e52329c89` | 555 |
| `backend/tests/test_widget_version_reporting_2026_09_07.py` | `79d6e865db71879e2f9ec75a700ed84693bc55a7ea3c2d38622ea7ce11d184c9` | 275 |
| `backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py` | `34370a091225a7ec7836f904c1c9a48ca910a9a16de2bc0393cd9d787d787dcf` | 220 |
| `mobile/test/auth/auth_wearable_intent_cache_cleanup_test.dart` | `ee6991d43a8ca9381c75f5af86d3a075fe46fe2cf45f423b19df55c2ea53bfdc` | 209 |
| `mobile/test/auth/vynucene_odhlaseni_neni_tiche_test.dart` | `5baa6434187e87865a6f01cb53c5407e88ee58a3b243a6281400800d80e20501` | 239 |
| `mobile/test/core/ai/siwc/siwc_id_token_2026_10_12_test.dart` | `993449b7e6fdd4ef1824ea8f1190b1c13539704c7492856eefdbf076e7c7cfe9` | 150 |
| `mobile/test/core/services/background_auth_night_test.dart` | `83357205f6decf72b64df6f13d65aeff57a395aaa2a26fde1f67547def235ea6` | 279 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Léčba hypo](../backend/lecba-hypo.md) · [Registr wearables](../backend/registr-wearables.md) · [Wellness v reportu](../backend/report-wellness.md) · [Autentizace](../backend/autentizace.md) · [Přihlášení v mobilu](../mobile/prihlaseni.md) · [Odhlášení a chybové hlášky](../mobile/odhlaseni-a-chybove-hlasky.md) · [Ověření ChatGPT](../mobile/chatgpt-overeni.md) · [Pojistka mrtvého muže](../mobile/monitor-watchdog.md)

Čtyři serverové a čtyři mobilní testové moduly hlídají replay smazaného záznamu záchrany, tři stavy nositelné elektroniky v reportu pro lékaře, hlášení verze Garmin widgetu, nepřítomnost skutečných hesel v archivních dokumentech a výjimky `.gitignore` pro zvuky alarmu, úklid uložených záměrů wearables při odhlášení a změně účtu, hlášení vynuceného odhlášení, ověření ID tokenu přihlášení přes ChatGPT a noční smyčku bez použitelného backend tokenu. Dávka je zařadila do domény soukromí. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o soukromí

Žádný z testů nedokládá ochranu soukromí obecně. S ochranou údajů souvisí jen několik konkrétních asercí, většinou nad atrapami nebo nad textem souborů:

- [Modul 4, případ 2](#symbol-996029e67289ced6): žádný soubor `*.md` v `docs/archive-context` nesmí mít u klíče hesla nezástupnou hodnotu; zpráva o selhání nese jen čísla řádků a délky, ne hodnotu. Obsah archivu se tu nečetl.
- [Modul 4, případ 3](#symbol-9a8a11249c60bb2f): obě kopie handoffu mají v ukázce přihlášení zástupný text hesla i e-mailu; test text drží jen v proměnné a před asercí ho zahodí.
- [Modul 4, případ 7](#symbol-69b6b8a483c2199d): detektor zachytí dvě vymyšlené hodnoty a pět zástupných nebo nesouvisejících zápisů nechá být; hodnoty se zde neopisují.
- [Modul 5, případ 1](#symbol-5ba0e47b6be8d7be): odhlášení smaže uloženou volbu „nepoužívám“ pro Garmin z paměti i z předvoleb a nesouvisející klíč nechá; totéž případy 5.2 a 5.3 pro vynucené odhlášení a smazání účtu (atrapy API a úložiště).
- [Modul 5, případ 4](#symbol-99793260c5e1ce0a): přihlášení jiného účtu (jiné `sub` v JWT) volbu předchozího účtu smaže; přihlášení téhož účtu a první běh bez uloženého id ji nechají (případy 5.5 a 5.6).
- [Modul 6, případ 7](#symbol-4c3ec814df7dab9f): kód služby vynuceného odhlášení bez řádkových komentářů neobsahuje `login(`, `tryAutoLogin` ani `refresh(`; je to textová kontrola zdroje, ne běh.
- [Modul 6, případ 11](#symbol-2285e18891a40435): klíč příznaku vynuceného odhlášení je v seznamu osobních předvoleb úklidu při změně účtu.
- [Modul 7, případ 2](#symbol-ea1afff0e2c5415c): ID token podepsaný cizím klíčem se odmítne; případy 7.3–7.10 odmítají změněný obsah, `alg: none`, cizí `aud`, prošlý token, cizí `nonce` a `iss`, neznámé `kid` a nesmysl, vždy s kódem důvodu (falešná JWKS a vlastní RSA klíč).
- [Modul 3, případ 2](#symbol-a061deffbc4e65ff): regulární výraz verze widgetu nepustí volný text, značky ani příkaz SQL; ukotvení na obou koncích hlídá případ 3.3.
- [Modul 3, případ 12](#symbol-b027a1e5bc9f7b82): řez pacienta pro dohled má na nejvyšší úrovni jen klíče z devíti povolených a verzi widgetu nese uvnitř `app`.
- [Modul 2, případ 4](#symbol-3b45991e10576005): detekce Garminu se ptá na `device_tokens` s podmínkou `revoked_at IS NULL` (jen text SQL nad atrapou session).

Modul replaye záchrany (1) ověřuje celistvost smazaného záznamu, modul noční smyčky (8) diagnostiku a texty oznámení a modul wearables (2) kromě detekce zdrojů obsah reportu; soukromí jinak neověřují a patří sem zařazením dávky. Testovací tokeny, hesla, e-maily atrap a identifikátory zařízení se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

V souborech je 212 evidovaných identit: 97 terminálních test cases, 65 vlastních pomocných definic (funkce, třídy a jejich členy, atrapy, lokální a vnořené funkce a jedna fixture), 22 registračních kořenů (čtyři serverové moduly jako celek, čtyři mobilní `main` a jejich skupiny, `setUp`, `setUpAll` a `tearDown`) a 28 vnořených lambd a closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, sacharidy v gramech, čas v sekundách, minutách, hodinách nebo dnech podle testu, TIR a podíly v %, wellness skóre v bodech. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period) — souhrnné wellness skóre bez prstenu, s plnou sestavou, s vynechanými složkami a jeho box v HTML (modul 2, případy 14–18, 25, 27 a 28).
- [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md) — denní wellness skóre bez Garminu a s ním (modul 2, případy 19 a 20).
- [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md) — řádky tabulky „Zdroje dat“ ze `_build_data_sources_used` (modul 2, případy 21–23).
- [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md) — dostupnost sekcí a rad v HTML reportu podle přehledu zdrojů (modul 2, případy 24 a 26).
- [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md) — nasazení pojistky mrtvého muže až při dodání dat (modul 8, případy 4–7).

Případy bez glykemického výpočtu (replay záchrany, registr a přítomnost zdrojů, verze widgetu, archivní dokumenty a `.gitignore`, úklid při odhlášení, vynucené odhlášení, ověření ID tokenu, klasifikace chybějícího tokenu a texty oznámení) vlastní CALC vazbu nemají; u každého je důvod uvedený. Odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_v4_opravy_zachrana_smazana_2026_09_26.py`

**Zdroj:** `backend/tests/test_v4_opravy_zachrana_smazana_2026_09_26.py`

Čtyři asynchronní případy nad HTTP klientem testů a databází ověřují, že opakovaný `POST /api/v1/rescue/log` se stejným idempotenčním klíčem po smazání záznamu vrátí původní záznam s `is_deleted: true` a nový řádek nevytvoří, že živý záznam nese `is_deleted: false` a že `PATCH` smazaného záznamu vrací 404 s textem chyby. Případy nemají značku `asyncio`; sběr spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Příprava závisí na fixture `client`, `auth_headers`, `db` a `test_user` z `backend/tests/conftest.py`; ta se v tomto balíku nečetla. Docstring modulu popisuje i chování mobilu; to se zde neověřuje.

### Dohledatelné test cases

<a id="symbol-675ea0f826c8d17e"></a>
#### 1. Replay smazaného záznamu záchrany nese `is_deleted: true` a záznam nevzkřísí

**ID:** `SYMBOL-675ea0f826c8d17e` · **Funkce:** `50–77` · **Původní název:** `test_replay_smazaneho_zaznamu_nese_is_deleted`

**Příprava:** Asynchronní případ bez značky `asyncio` (sběr podle `asyncio_mode = auto`). Příprava závisí na fixture `client`, `auth_headers`, `db` a `test_user` z `backend/tests/conftest.py`; ta se v tomto balíku nečetla. Tělo požadavku skládá [`_telo`](#symbol-e310d5aa5a23b5f1) s idempotenčním klíčem z konstanty `KLIC` (ř. 28).

**Požadovaný assert contract:** První `POST /api/v1/rescue/log` vrátí 200. `DELETE /api/v1/rescue/{rid}` vrátí 204. Druhý `POST` se stejným klíčem vrátí 200, stejné `id`, `idempotent_replay` `True` a `is_deleted` `True`. Uživatel má podle [`_radky`](#symbol-853feeee8a5127c2) v tabulce `RescueEvent` stále právě jeden řádek a ten má po `db.refresh` `is_deleted` `True`.

**Meze:** Jeden replay jednoho záznamu. Ukončení řádku v mobilu popisuje jen docstring modulu; test ho neověřuje. Docstring případu („Dnes spadne“) je historická poznámka. Produkční router se zde nečetl; viz přijaté reference [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637) a [`delete_rescue`](../backend/lecba-hypo.md#symbol-fa960df661d3dbb5). Vazba: případ ověřuje idempotentní replay a příznak smazání záznamu záchrany; gramáž sacharidů ani jiný výpočet se neověřuje.

<a id="symbol-731f9ece9d22a03d"></a>
#### 2. Nový zápis i replay živého záznamu nesou `is_deleted: false`

**ID:** `SYMBOL-731f9ece9d22a03d` · **Funkce:** `80–89` · **Původní název:** `test_bezny_zapis_i_replay_nesmazaneho_is_deleted_false`

**Příprava:** Asynchronní případ bez značky `asyncio` (sběr podle `asyncio_mode = auto`). Příprava závisí na fixture `client` a `auth_headers` z `backend/tests/conftest.py`; ta se v tomto balíku nečetla. Dva `POST /api/v1/rescue/log` se stejným klíčem `KLIC` a tělem z [`_telo`](#symbol-e310d5aa5a23b5f1).

**Požadovaný assert contract:** Odpověď prvního i druhého požadavku má `is_deleted` `False` (čteno přes `get`). Druhá odpověď má `idempotent_replay` `True`.

**Meze:** Stavové kódy odpovědí případ nekontroluje. Router se nečetl; viz přijatá reference [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637). Vazba: případ ověřuje idempotentní replay a příznak smazání záznamu záchrany; gramáž sacharidů ani jiný výpočet se neověřuje.

<a id="symbol-4562a6b56b24e075"></a>
#### 3. `PATCH` smazaného záznamu vrací 404 s textem chyby

**ID:** `SYMBOL-4562a6b56b24e075` · **Funkce:** `92–106` · **Původní název:** `test_patch_smazaneho_vraci_404_s_textem`

**Příprava:** Asynchronní případ bez značky `asyncio` (sběr podle `asyncio_mode = auto`). Příprava závisí na fixture `client` a `auth_headers` z `backend/tests/conftest.py`; ta se v tomto balíku nečetla. Záznam se založí `POST` s klíčem `KLIC`, smaže `DELETE` a pak se pošle `PATCH` s polem `note`.

**Požadovaný assert contract:** `PATCH /api/v1/rescue/{rid}` vrátí 404 a pole `error` odpovědi je přesně `Rescue event not found`.

**Meze:** Stavové kódy založení a smazání se nekontrolují. Že podle tohoto textu mobil pozná smazaný záznam, uvádí jen docstring; tvar `{"error": …}` popisuje komentář o globálním handleru, který se nečetl. Viz přijatá reference [`update_rescue`](../backend/lecba-hypo.md#symbol-a2550ecebc5405ac). Vazba: případ ověřuje idempotentní replay a příznak smazání záznamu záchrany; gramáž sacharidů ani jiný výpočet se neověřuje.

<a id="symbol-d17bfbd4e1623d87"></a>
#### 4. Seznam záchran za období vrací jen živý záznam s `is_deleted: false`

**ID:** `SYMBOL-d17bfbd4e1623d87` · **Funkce:** `109–127` · **Původní název:** `test_list_nevraci_smazane_a_nese_is_deleted_false`

**Příprava:** Asynchronní případ bez značky `asyncio` (sběr podle `asyncio_mode = auto`). Příprava závisí na fixture `client` a `auth_headers` z `backend/tests/conftest.py`; ta se v tomto balíku nečetla. Dva záznamy s klíči `KLIC` a `KLIC + "x"`; první se smaže. `GET /api/v1/rescue/list` s obdobím od 25. 9. 2026 do 27. 9. 2026 (UTC).

**Požadovaný assert contract:** Seznam vrátí 200, seznam `id` je přesně `[id druhého záznamu]` a první položka má `is_deleted` `False`.

**Meze:** Jedno období a dva záznamy. Viz přijatá reference [`list_rescue`](../backend/lecba-hypo.md#symbol-73407cc2f60f01cf). Vazba: případ ověřuje idempotentní replay a příznak smazání záznamu záchrany; gramáž sacharidů ani jiný výpočet se neověřuje.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-v4-opravy-zachrana-smazana-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v4_opravy_zachrana_smazana_2026_09_26.py` · **Umístění:** `1–127` · **Role:** registrační kořen

Modul jako celek drží docstring s modelovou situací (replay po ztracené odpovědi a smazání na webu), import `RescueEvent`, konstantu `KLIC` (ř. 28) se syntetickým idempotenčním klíčem a dva helpery. Registruje čtyři případy podle `python_functions = test_*`.

<a id="symbol-e310d5aa5a23b5f1"></a>
#### `_telo`

**ID:** `SYMBOL-e310d5aa5a23b5f1` · **Umístění:** `31–40` · **Role:** pomocná definice

Sestaví tělo `POST /api/v1/rescue/log`: čas 26. 9. 2026 03:10 UTC, `unit_type` `tableta`, `amount` 3, `carbs_grams` 15 a `carb_type` `glucose`. Pojmenované argumenty (zde `idempotency_key`) klíče doplní nebo přepíší. Vrací slovník a nemá vedlejší účinky. Podle výskytu jména ve zdroji ho používá všech 4 případů modulu.

<a id="symbol-853feeee8a5127c2"></a>
#### `_radky`

**ID:** `SYMBOL-853feeee8a5127c2` · **Umístění:** `43–47` · **Role:** pomocná definice

Asynchronně spočítá řádky `RescueEvent` daného `user_id` přes předanou session (`select(func.count())`) a vrátí číslo. Smazané řádky nevylučuje. Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 1).

## Modul 2: `test_wearables_report_three_states_2026_09_09.py`

**Zdroj:** `backend/tests/test_wearables_report_three_states_2026_09_09.py`

Dvacet devět synchronních případů ověřuje registr zdrojů nositelné elektroniky, třístavovou přítomnost zdroje (používá, připojeno bez dat, nepoužívá), wellness skóre bez náhradních hodnot, tabulku zdrojů dat a texty HTML reportu. Detekce zdrojů běží nad atrapou session, která podle textu SQL vrací počty; asynchronní funkce registru spouští helper [`_run`](#symbol-8c9c0eda914712b0). Vlastní fixture [`setup_schema`](#symbol-70fb2d3e3997babc) podle komentáře vypíná přípravu PostgreSQL z `conftest.py`; docstring modulu uvádí běh s volbou `--noconftest`. Žádný případ nežádá fixture z `conftest.py` jménem parametru; případ 8 bere vestavěnou fixture `monkeypatch`.

### Dohledatelné test cases

<a id="symbol-3134147cc7584d55"></a>
#### 1. Zdroje registru priorit metrik se shodují s registrem zdrojů

**ID:** `SYMBOL-3134147cc7584d55` · **Funkce:** `123–129` · **Původní název:** `test_registry_and_priority_registry_agree_on_source_keys`

**Příprava:** Bez přípravy; čte jen registry modulů `wearable_source_priority` a `wearable_source_registry`.

**Požadovaný assert contract:** Množina zdrojů ze všech metrik [`metric_registry`](../backend/priorita-wearables.md#symbol-6a325e9de75d9883) se rovná `set(wsr.source_keys())`. Slovník `wsp.SOURCE_LABELS` se rovná slovníku klíč → označení z `wsr.all_sources()`.

**Meze:** Porovnává jen klíče a označení, ne pořadí priorit. Viz přijaté reference [`source_keys`](../backend/registr-wearables.md#symbol-c58fac8fb1f26933) a [`all_sources`](../backend/registr-wearables.md#symbol-1b9138af5c4ff500). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-ce83e88436f142a9"></a>
#### 2. `metrics_for` přiřadí HRV Ouře, stres Garminu a kroky Health Connectu

**ID:** `SYMBOL-ce83e88436f142a9` · **Funkce:** `132–136` · **Původní název:** `test_metrics_for_source_are_derived_not_duplicated`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `hrv` je v `wsr.metrics_for("oura")`, `stress` v metrikách Garminu, `steps` v metrikách Health Connectu a `hrv` v metrikách Garminu není.

**Meze:** Ověřuje čtyři členství. Že metriky jsou odvozené a ne duplikované, tvrdí jen název. Viz přijatá reference [`metrics_for`](../backend/registr-wearables.md#symbol-02e03bdc0a3698ef). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-c549d6eef20994ed"></a>
#### 3. Detekce Oury čte tabulku `oura_tokens`

**ID:** `SYMBOL-c549d6eef20994ed` · **Funkce:** `139–143` · **Původní název:** `test_detect_oura_reads_oura_tokens_table`

**Příprava:** Atrapa [`CountingFakeDb`](#symbol-b66893ef67113e79) s počtem 1 pro `oura_tokens`, `user_id` 7; korutinu spouští [`_run`](#symbol-8c9c0eda914712b0).

**Požadovaný assert contract:** `detect_connected` ze `wsr.spec_for("oura")` vrátí `True` a některý uložený příkaz obsahuje `oura_tokens`. S počtem 0 vrátí `False`.

**Meze:** Jen text SQL nad atrapou, bez databáze. Viz přijatá reference [`spec_for`](../backend/registr-wearables.md#symbol-9076b48708ed9b3e). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-3b45991e10576005"></a>
#### 4. Detekce Garminu se ptá na aktivní záznam v `device_tokens`

**ID:** `SYMBOL-3b45991e10576005` · **Funkce:** `146–153` · **Původní název:** `test_detect_garmin_requires_active_garmin_ciq_device_token`

**Příprava:** Atrapa [`CountingFakeDb`](#symbol-b66893ef67113e79) s počtem 1 pro `device_tokens`, `user_id` 7.

**Požadovaný assert contract:** `detect_connected` Garminu vrátí `True`. Příkaz s `device_tokens` obsahuje `revoked_at IS NULL` a `device_type` a neobsahuje `garmin_connections`.

**Meze:** Kontroluje podřetězce textu SQL, ne hodnotu typu zařízení ani výsledek nad skutečnou tabulkou. Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-4001ca005b7cc210"></a>
#### 5. Detekce Health Connectu vrací `None`

**ID:** `SYMBOL-4001ca005b7cc210` · **Funkce:** `156–158` · **Původní název:** `test_health_connect_has_no_positive_detection_yet`

**Příprava:** Prázdná atrapa [`CountingFakeDb`](#symbol-b66893ef67113e79).

**Požadovaný assert contract:** `detect_connected` Health Connectu vrátí `None`, ne `False`.

**Meze:** Jeden stav prázdné atrapy. Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-067c5bff085b57c3"></a>
#### 6. Chyba dotazu jednoho zdroje dá u Garminu a Health Connectu `connected=None`

**ID:** `SYMBOL-067c5bff085b57c3` · **Funkce:** `161–167` · **Původní název:** `test_user_wearable_sources_is_fail_safe`

**Příprava:** Atrapa [`CountingFakeDb`](#symbol-b66893ef67113e79) s počtem 1 pro `oura_tokens`, která na příkaz s `device_tokens` vyhodí chybu.

**Požadovaný assert contract:** `user_wearable_sources` nevyhodí; Oura má `connected` `True`, Garmin `None` a Health Connect `None`.

**Meze:** Simulovaná chyba jedné tabulky. Viz přijatá reference [`user_wearable_sources`](../backend/registr-wearables.md#symbol-12d9b7a44e3cec24). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-1d5088d9d77a23b5"></a>
#### 7. Dotazy přehledu pro report obsahují osm tabulek a `timezone(`

**ID:** `SYMBOL-1d5088d9d77a23b5` · **Funkce:** `170–185` · **Původní název:** `test_build_report_overview_queries_compile_and_route_per_source`

**Příprava:** Atrapa [`CountingFakeDb`](#symbol-b66893ef67113e79) s počty `oura_tokens` 1, `oura_daily_sleep` 9 a nulou pro `device_tokens` a `garmin_realtime_readings`; období 25. 8. 2026 22:00 až 8. 9. 2026 22:00 UTC, časové pásmo `Europe/Prague`.

**Požadovaný assert contract:** `states_by_key` přehledu z [`build_report_overview`](../backend/registr-wearables.md#symbol-4cfacc07c81eb903) je `oura` `used`, `garmin` `not_used` a `health_connect` `not_used`. Spojený text příkazů obsahuje všech osm vyjmenovaných tabulek a `timezone(`.

**Meze:** Že se dotazy zkompilují, dokládá jen jejich převod na text v atrapě. Viz přijatá reference [`states_by_key`](../backend/registr-wearables.md#symbol-b4cbe10f9742a8a6). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-9ef9983f2039e38a"></a>
#### 8. Nový zdroj doplněný do registru se objeví v přehledu, souhrnu a seznamu chybějících položek

**ID:** `SYMBOL-9ef9983f2039e38a` · **Funkce:** `188–215` · **Původní název:** `test_adding_a_wearable_is_one_registry_entry`

**Příprava:** Fixture `monkeypatch` nahradí `wsr.REGISTRY` registrem rozšířeným o zdroj `whoop` ([`WearableSourceSpec`](../backend/registr-wearables.md#symbol-3d94447015d05b80) s vnořenými [`test_adding_a_wearable_is_one_registry_entry._detect`](#symbol-0b452fc7acae3e85) a [`test_adding_a_wearable_is_one_registry_entry._days`](#symbol-c756e3eefd96c5d5)) a `wsr._BY_KEY` odpovídajícím slovníkem.

**Požadovaný assert contract:** `user_wearable_sources` dá zdroji `whoop` `connected` `True`. `build_overview` s nula dny dat dá stav `PRESENCE_CONNECTED_NO_DATA` a radu k obnovení z definice zdroje; souhrn obsahuje podstatné jméno zařízení a `absent_items` položku zdroje.

**Meze:** Název mluví o jednom záznamu, případ ale nahrazuje dva atributy modulu (`REGISTRY` a `_BY_KEY`). Větu pro lékaře v HTML neověřuje. Viz přijatá reference [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-230fe6dd137e9ab7"></a>
#### 9. `classify_presence` rozliší „používá“, „připojeno bez dat“ a „nepoužívá“

**ID:** `SYMBOL-230fe6dd137e9ab7` · **Funkce:** `230–231` · **Dekorátor:** ř. 222–229 · **Původní název:** `test_classify_presence`

**Příprava:** Parametrizace: 6 instancí dvojic `connected` a počet dnů.

**Požadovaný assert contract:** S pěti dny dat je výsledek `PRESENCE_USED` pro `True`, `None` i `False`. S nula dny je `True` → `PRESENCE_CONNECTED_NO_DATA` a `False` i `None` → `PRESENCE_NOT_USED`.

**Meze:** Jen hodnoty 0 a 5 dnů. Viz přijatá reference [`classify_presence`](../backend/registr-wearables.md#symbol-382b713e47f743e9). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-2feb9f7d8e6d18a5"></a>
#### 10. Přehled bez nositelné elektroniky nemá rady k připojení a vyjmenuje chybějící položky

**ID:** `SYMBOL-2feb9f7d8e6d18a5` · **Funkce:** `234–243` · **Původní název:** `test_overview_without_any_wearable_is_quiet_and_lists_what_is_absent`

**Příprava:** [`_overview`](#symbol-a5bb035930eca418) s Ourou `False`, Garminem `False` a Health Connectem `None`.

**Požadovaný assert contract:** `any_wearable` je `False`, `used` a `connected_no_data` jsou prázdné, `not_used` obsahuje všechny klíče registru. Souhrn obsahuje `nepoužívá žádnou nositelnou elektroniku`, `absent_items` obsahuje `HRV (variabilita tepu)` a `Body Battery` a žádný zdroj nemá `reconnect_hint`.

**Meze:** Jedna kombinace vstupů. Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-4bdb5cc4895b7330"></a>
#### 11. Připojená Oura bez dat dostane stav „připojeno bez dat“ a radu

**ID:** `SYMBOL-4bdb5cc4895b7330` · **Funkce:** `246–251` · **Původní název:** `test_overview_connected_without_data_is_flagged_with_hint`

**Příprava:** [`_overview`](#symbol-a5bb035930eca418) s Ourou `True` a nula dny dat.

**Požadovaný assert contract:** Oura má stav `PRESENCE_CONNECTED_NO_DATA` a neprázdnou `reconnect_hint`; souhrn obsahuje `Připojeno, ale bez dat`.

**Meze:** Text rady se neověřuje. Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-9009f1ef3cf36df0"></a>
#### 12. `metric_has_source` vrací pro HRV a spánek `True`, pro stres `False` a bez přehledu `None`

**ID:** `SYMBOL-9009f1ef3cf36df0` · **Funkce:** `254–259` · **Původní název:** `test_metric_has_source_follows_priority_registry`

**Příprava:** [`_overview`](#symbol-a5bb035930eca418) s Ourou `True` a 10 dny dat.

**Požadovaný assert contract:** `metric_has_source` vrátí `True` pro `hrv` a `sleep_duration`, `False` pro `stress` a `None` pro `hrv` bez přehledu.

**Meze:** Čtyři dotazy. Viz přijatá reference [`metric_has_source`](../backend/registr-wearables.md#symbol-e13f14e29a088804). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-de10dc7e7a2a565c"></a>
#### 13. `row_availability` dá `True`, `False`, `None` a bez přehledu `False`

**ID:** `SYMBOL-de10dc7e7a2a565c` · **Funkce:** `262–267` · **Původní název:** `test_row_availability_three_states`

**Příprava:** [`_overview`](#symbol-a5bb035930eca418) s Garminem `True` a nula dny dat.

**Požadovaný assert contract:** Řádek Garminu se třemi body je `True`, bez bodů `False`. Řádek Oury bez bodů je `None` a bez přehledu `False`.

**Meze:** Čtyři kombinace. Viz přijatá reference [`row_availability`](../backend/registr-wearables.md#symbol-03bba0c3500dd10f). Vazba: registr zdrojů a třístavová přítomnost zdroje nemají vlastní CALC kartu; případ ověřuje klíče, dotazy a stavy, ne výpočet nad měřeními.

<a id="symbol-2c22d2ae19b515ab"></a>
#### 14. Wellness bez hodnot Oury: skóre 100 ze dvou složek, tři složky prstenu `unknown`

**ID:** `SYMBOL-2c22d2ae19b515ab` · **Funkce:** `274–291` · **Původní název:** `test_wellness_without_oura_has_no_phantom_points`

**Příprava:** Výsledek z [`_wellness_no_oura`](#symbol-eb41dc2e6ae46257) (TIR 70 %, 14 dní, bez hypo epizod, bez hodnot Oury, bez přehledu zdrojů).

**Požadovaný assert contract:** `score` je 100 a `partial` `True`. `computed_from` má `included` `["tir", "hypo_free"]`, `excluded` i `unknown` `["readiness", "sleep", "hrv_trend"]`, `weight_total` 50, `n_included` 2, `n_total` 5 a prázdné `not_collected` i `missing_data`. Tři složky prstenu mají `contribution` `None` a `included` `False`; interpretace neobsahuje slovo `recovery`.

**Meze:** Dřívější výpočet 76 bodů uvádí jen docstring. Viz přijatá reference [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b). Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-aa04abedd8f4c5e0"></a>
#### 15. Wellness s plnou sestavou Oury dává 88 bodů

**ID:** `SYMBOL-aa04abedd8f4c5e0` · **Funkce:** `294–303` · **Původní název:** `test_wellness_with_full_oura_formula_unchanged`

**Příprava:** `_calc_gbite_wellness` s TIR 70 %, 14 dny, bez hypo epizod, readiness 80, spánkem 70, trendem HRV `stabilni` a 4 000 měřeními.

**Požadovaný assert contract:** `score` je 88, `partial` `False`, `n_included` 5 a příspěvek readiness 16.

**Meze:** Rozpis 30 + 20 + 16 + 10,5 + 12 = 88,5 → 88 je v komentáři; test kontroluje jen výsledek a příspěvek readiness. Viz přijatá reference [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b). Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-c130cf1cabb2d009"></a>
#### 16. Wellness bez trendu HRV vynechá jeho složku a dá 79 bodů

**ID:** `SYMBOL-c130cf1cabb2d009` · **Funkce:** `306–315` · **Původní název:** `test_wellness_with_oura_but_short_hrv_series_excludes_trend`

**Příprava:** `_calc_gbite_wellness` s TIR 70 %, readiness 50, spánkem 50 a trendem HRV `None`.

**Požadovaný assert contract:** `score` je 79, `excluded` je `["hrv_trend"]` a `weight_total` 85.

**Meze:** Výpočet (30 + 20 + 10 + 7,5) / 85 × 100 je v komentáři. Viz přijatá reference [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b). Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-1e0d477c5c5ec13f"></a>
#### 17. Neznámý text trendu HRV se do skóre nepočítá

**ID:** `SYMBOL-1e0d477c5c5ec13f` · **Funkce:** `318–322` · **Původní název:** `test_wellness_unknown_hrv_trend_label_is_not_scored`

**Příprava:** `_calc_gbite_wellness` s trendem HRV `nedostatek dat` a jinak plnou sestavou.

**Požadovaný assert contract:** `hrv_trend` je v `computed_from.excluded`.

**Meze:** Výsledné skóre se nekontroluje. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-2af608eb3b9d59a7"></a>
#### 18. Wellness s TIR 35 % a sedmi dny s hypo bez Oury dává 50 bodů

**ID:** `SYMBOL-2af608eb3b9d59a7` · **Funkce:** `325–332` · **Původní název:** `test_wellness_partial_score_scales_like_a_ratio`

**Příprava:** Sedm hypo epizod s místním datem 1.–7. 9. 2026, TIR 35 %, 14 dní, bez hodnot Oury.

**Požadovaný assert contract:** `score` je 50.

**Meze:** Jedna kombinace; rozpis 0,5 a 0,5 je v docstringu. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-434a27a7237aac9d"></a>
#### 19. Denní wellness bez Garminu: 57 bodů z maxima 70

**ID:** `SYMBOL-434a27a7237aac9d` · **Funkce:** `390–398` · **Původní název:** `test_daily_wellness_without_garmin_is_rescaled_not_padded`

**Příprava:** Období z [`_daily_period`](#symbol-d3a238f86c53d278), řádky CGM z [`_daily_rows`](#symbol-f569cbe15d4ab66d), atrapa [`RoutingFakeDb`](#symbol-6a6ae35f31857f72) bez řádků Garminu, `user_id` 1.

**Požadovaný assert contract:** První den má `score` 57, `max_points` 70 a `has_wearable` `False`.

**Meze:** Dřívější výpočet 55 bodů uvádí jen docstring. Viz přijatá reference [`calc_wellness_scores`](../backend/report-wellness.md#symbol-8f086452b2f7e1e2). Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-da52faf0eeaac4c2"></a>
#### 20. Denní wellness se dvěma řádky Garminu: 61 bodů z maxima 100

**ID:** `SYMBOL-da52faf0eeaac4c2` · **Funkce:** `401–408` · **Původní název:** `test_daily_wellness_with_garmin_formula_unchanged`

**Příprava:** Jako případ 19 a navíc dva řádky Garminu (Body Battery 80 a stres 20, Body Battery 60 a stres 40) s okamžikem dne z [`_daily_rows`](#symbol-f569cbe15d4ab66d).

**Požadovaný assert contract:** První den má `score` 61, `max_points` 100 a `has_wearable` `True`.

**Meze:** Shodu s jiným testem uvádí jen komentář. Viz přijatá reference [`calc_wellness_scores`](../backend/report-wellness.md#symbol-8f086452b2f7e1e2). Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-d16f3e563d3bd06d"></a>
#### 21. Řádky zdrojů dat bez nositelné elektroniky mají dostupnost `None`

**ID:** `SYMBOL-d16f3e563d3bd06d` · **Funkce:** `423–430` · **Původní název:** `test_data_sources_rows_without_any_wearable_are_none_not_false`

**Příprava:** [`_dsu`](#symbol-af632317c29bd969) nad přehledem bez nositelné elektroniky.

**Požadovaný assert contract:** Osm vyjmenovaných řádků (spánek, tep, stres, Body Battery, kroky a tři řádky Oury) má `available` `None`; `insulin` má `True` a `blood_pressure` `False`.

**Meze:** Viz přijatá reference [`_build_data_sources_used`](../backend/report-zdroje-metadata.md#symbol-567b436e5747be35). Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-0c93551f8ffe196d"></a>
#### 22. Připojený Garmin bez dat dá řádku stresu `False`, chybějící Oura `None`

**ID:** `SYMBOL-0c93551f8ffe196d` · **Funkce:** `433–436` · **Původní název:** `test_data_sources_rows_connected_without_data_are_false`

**Příprava:** [`_dsu`](#symbol-af632317c29bd969) nad přehledem s Garminem `True` a nula dny dat.

**Požadovaný assert contract:** `stress` má `available` `False` a `oura_hrv` `None`.

**Meze:** Dva řádky. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-ece057ed3de4bbe6"></a>
#### 23. Bez přehledu zdrojů mají řádky stresu a HRV Oury `False`

**ID:** `SYMBOL-ece057ed3de4bbe6` · **Funkce:** `439–442` · **Původní název:** `test_data_sources_rows_without_overview_keep_old_behaviour`

**Příprava:** [`_dsu`](#symbol-af632317c29bd969) bez přehledu.

**Požadovaný assert contract:** `stress` i `oura_hrv` mají `available` `False`.

**Meze:** Dva řádky. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-d6f215832810effa"></a>
#### 24. HTML reportu bez nositelné elektroniky nemá výzvy k nošení a řádky bez zdroje

**ID:** `SYMBOL-d6f215832810effa` · **Funkce:** `462–488` · **Původní název:** `test_html_without_wearables_has_no_red_rows_and_no_wear_garmin_calls`

**Příprava:** Render [`_render`](#symbol-063804ba63321d35) s doplňky z [`_adv_no_wearables`](#symbol-928579301df76d35).

**Požadovaný assert contract:** HTML neobsahuje `Není k dispozici`, `Noste Garmin`, `Aktivujte Health Connect` ani `povolte sync přes Health Connect`. Obsahuje `Zdroje dat v tomto reportu`, `nepoužívá žádnou nositelnou elektroniku`, `Co v reportu proto není`, nadpis `Body Battery x hypoglykemie` (a ne starší `Body Battery x Riziko hypoglykemie`), `Tato data pacient nesbírá` a `Nositelná elektronika: nepoužívá`; neobsahuje `Žádné Body Battery data`. Štítky řádků tabulky pro Body Battery, HRV a stres chybí, štítek řádku CGM zůstává. Patička neobsahuje `Garmin CIQ, Health Connect`.

**Meze:** Kontrola podřetězců HTML, ne vzhledu. Rozhodnutí majitele uvádějí jen komentáře. Viz přijatá reference [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-943c15dcc2695b87"></a>
#### 25. Box wellness bez prstenu říká, že se skóre počítá z CGM, a nekreslí náhradní sloupec

**ID:** `SYMBOL-943c15dcc2695b87` · **Funkce:** `491–511` · **Původní název:** `test_html_wellness_box_says_how_many_components_and_draws_no_phantom_bars`

**Příprava:** Doplňky z [`_adv_no_wearables`](#symbol-928579301df76d35), wellness spočtené s `oura_state` `not_used`; render [`_render`](#symbol-063804ba63321d35).

**Požadovaný assert contract:** HTML obsahuje `GlucoBite Wellness Score`, větu o výpočtu z CGM, `nelze srovnávat mezi pacienty`, `tato data pacient nesbírá (nepoužívá prsten Oura)`, `nehodnoceno` a vynechanou složku `—/20` (entita pomlčky); neobsahuje `Skóre je spocitano z`, `z 5 složek`, `neutralni nahrada` ani sloupec `10/20`.

**Meze:** Kontrola podřetězců HTML. Viz přijaté reference [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-307047d26e181a40"></a>
#### 26. Připojený Garmin bez dat dostane v HTML radu s widgetem GlucoBite

**ID:** `SYMBOL-307047d26e181a40` · **Funkce:** `514–522` · **Původní název:** `test_html_garmin_connected_without_data_gets_reconnect_hint`

**Příprava:** Doplňky z [`_adv_no_wearables`](#symbol-928579301df76d35) s přehledem a tabulkou zdrojů pro Garmin `True` a nula dny dat.

**Požadovaný assert contract:** HTML obsahuje `nedorazila žádná data` a `widget GlucoBite`.

**Meze:** Třetí aserce (ř. 522) je po předchozí aserci vždy splněná, protože její druhá větev je právě ověřený podřetězec; nic dalšího nepřidává. Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-9630c73d77bae032"></a>
#### 27. Používaná Oura: plné skóre, sloupec 16/20 a řádek zdroje s počtem dní

**ID:** `SYMBOL-9630c73d77bae032` · **Funkce:** `525–535` · **Původní název:** `test_html_with_oura_used_scores_full_and_keeps_bars`

**Příprava:** Přehled s Ourou `True` a 12 dny dat; wellness s plnou sestavou Oury.

**Požadovaný assert contract:** HTML neobsahuje `Skóre je spocitano z`, obsahuje sloupec `16/20` a řádek prstenu Oura se slovem `používá` a `12 dní s daty`.

**Meze:** Kontrola podřetězců HTML. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-4289fc4c56bf1af0"></a>
#### 28. Bez přehledu zdrojů HTML uvede „nehodnoceno (bez dat z prstenu)“

**ID:** `SYMBOL-4289fc4c56bf1af0` · **Funkce:** `538–546` · **Původní název:** `test_html_without_overview_still_renders_legacy_texts`

**Příprava:** Doplňky jen s wellness z [`_wellness_no_oura`](#symbol-eb41dc2e6ae46257).

**Požadovaný assert contract:** HTML obsahuje `GlucoBite Wellness Score`, `nehodnoceno (bez dat z prstenu)` a větu o výpočtu z CGM; neobsahuje `pacient nesbírá`.

**Meze:** Kontrola podřetězců HTML. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-21b388da1536c2df"></a>
#### 29. Zdroj `report_html` neobsahuje pevný seznam tří zdrojů

**ID:** `SYMBOL-21b388da1536c2df` · **Funkce:** `549–555` · **Původní název:** `test_registry_module_forbids_hardcoded_source_lists_in_report_html`

**Příprava:** Případ přečte text souboru modulu `routers.report_html` (`rh.__file__`).

**Požadovaný assert contract:** Text neobsahuje seznam ani n-tici řetězců `oura`, `garmin`, `health_connect` v tomto pořadí a zápisu.

**Meze:** Textová kontrola dvou přesných zápisů; jiný zápis seznamu by neodhalila. Vazba: textová kontrola zdroje šablony; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-wearables-report-three-states-2026-09-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wearables_report_three_states_2026_09_09.py` · **Umístění:** `1–555` · **Role:** registrační kořen

Modul jako celek drží docstring s pravidly tří stavů, importy registru zdrojů, priorit metrik, exportu a šablony reportu, vlastní fixture, atrapy session a řádků a helpery sestavení reportu. Registruje 29 případů v šesti oddílech.

<a id="symbol-70fb2d3e3997babc"></a>
#### `setup_schema`

**ID:** `SYMBOL-70fb2d3e3997babc` · **Umístění:** `40–41` · **Dekorátor:** ř. 39 · **Role:** pomocná definice

Fixture s `scope="session"`, která jen předá řízení (`yield`). Podle komentáře nahrazuje stejnojmennou fixture z `conftest.py` a vypíná tak přípravu PostgreSQL pro tento modul; uplatní se jen tehdy, když ji podle jména vyžádá `conftest.py` (nečteno). Žádný z 29 případů modulu ji nežádá jménem parametru a nemá `autouse=True`.

<a id="symbol-8c9c0eda914712b0"></a>
#### `_run`

**ID:** `SYMBOL-8c9c0eda914712b0` · **Umístění:** `44–45` · **Role:** pomocná definice

Spustí předanou korutinu přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 8 z 29 případů modulu (č. 3, 4, 5, 6, 7, 8, 19, 20).

<a id="symbol-fa6d56fd5b134408"></a>
#### `_Scalar`

**ID:** `SYMBOL-fa6d56fd5b134408` · **Umístění:** `52–57` · **Role:** třída na oko

Výsledek dotazu na oko s jedinou hodnotou. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nepoužívá přímo; používají ho helper [`CountingFakeDb`](#symbol-b66893ef67113e79).

<a id="symbol-7ac820226989c882"></a>
#### `_Scalar.__init__`

**ID:** `SYMBOL-7ac820226989c882` · **Umístění:** `53–54` · **Role:** člen třídy · **Vlastník:** [`_Scalar`](#symbol-fa6d56fd5b134408)

Uloží předanou hodnotu do `_v`.

<a id="symbol-3ff8deec61f20289"></a>
#### `_Scalar.scalar`

**ID:** `SYMBOL-3ff8deec61f20289` · **Umístění:** `56–57` · **Role:** člen třídy · **Vlastník:** [`_Scalar`](#symbol-fa6d56fd5b134408)

Vrátí uloženou hodnotu. Volá ji testovaný kód registru místo výsledku databáze; v testu se nevolá jménem.

<a id="symbol-b66893ef67113e79"></a>
#### `CountingFakeDb`

**ID:** `SYMBOL-b66893ef67113e79` · **Umístění:** `60–76` · **Role:** třída na oko

Session na oko pro detekci zdrojů: vrací počet podle jména tabulky v textu SQL, ukládá texty příkazů a pro zvolený podřetězec umí vyhodit chybu. Podle výskytu jména ve zdroji ho používá 6 z 29 případů modulu (č. 3, 4, 5, 6, 7, 8).

<a id="symbol-314e82a9b6c6f5a7"></a>
#### `CountingFakeDb.__init__`

**ID:** `SYMBOL-314e82a9b6c6f5a7` · **Umístění:** `63–66` · **Role:** člen třídy · **Vlastník:** [`CountingFakeDb`](#symbol-b66893ef67113e79)

Uloží slovník `counts` (výchozí prázdný), prázdný seznam `stmts` a volitelný podřetězec `raise_for`.

<a id="symbol-33c1969d203cf64e"></a>
#### `CountingFakeDb.execute`

**ID:** `SYMBOL-33c1969d203cf64e` · **Umístění:** `68–76` · **Role:** člen třídy · **Vlastník:** [`CountingFakeDb`](#symbol-b66893ef67113e79)

Převede příkaz na text a uloží ho do `stmts`. Obsahuje-li text `raise_for`, vyhodí `RuntimeError`. Jinak vrátí [`_Scalar`](#symbol-fa6d56fd5b134408) s počtem první tabulky ze `counts`, jejíž jméno text obsahuje, a bez shody s nulou.

<a id="symbol-2c3d8e919d9b6944"></a>
#### `_own`

**ID:** `SYMBOL-2c3d8e919d9b6944` · **Umístění:** `79–81` · **Role:** pomocná definice

Ze jmenovaných argumentů zdroj → `connected` sestaví slovník [`SourceOwnership`](../backend/registr-wearables.md#symbol-7fffe6e9b92d75b5) s označením z [`label_for`](../backend/registr-wearables.md#symbol-43e7a75c2e7727e4). Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nepoužívá přímo; používají ho helper [`_overview`](#symbol-a5bb035930eca418).

<a id="symbol-a5bb035930eca418"></a>
#### `_overview`

**ID:** `SYMBOL-a5bb035930eca418` · **Umístění:** `84–85` · **Role:** pomocná definice

Zavolá `wsr.build_overview` nad [`_own`](#symbol-2c3d8e919d9b6944) pro Ouru, Garmin a Health Connect a nad slovníkem dnů s daty (výchozí prázdný). Podle výskytu jména ve zdroji ho používá 8 z 29 případů modulu (č. 10, 11, 12, 13, 21, 22, 26, 27); dále helper [`_adv_no_wearables`](#symbol-928579301df76d35).

<a id="symbol-063804ba63321d35"></a>
#### `_render`

**ID:** `SYMBOL-063804ba63321d35` · **Umístění:** `88–110` · **Role:** pomocná definice

Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s CGM daty (výchozí TIR 80 %, TBR1 1 %, TAR1 19 %, pod cílem 1 %, 4 000 měření, průměr 6,5 mmol/l, aktivita senzoru 95 %, 14 dní), cílovým pásmem 3,9–10,0 mmol/l v `advanced.user_profile` a doplňky z argumentu `advanced`. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) v češtině bez snímků. Podle výskytu jména ve zdroji ho používá 5 z 29 případů modulu (č. 24, 25, 26, 27, 28).

<a id="symbol-eb41dc2e6ae46257"></a>
#### `_wellness_no_oura`

**ID:** `SYMBOL-eb41dc2e6ae46257` · **Umístění:** `113–116` · **Role:** pomocná definice

Zavolá [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) s TIR 70 %, 14 dny, bez hypo epizod, bez hodnot Oury a s 4 000 měřeními CGM a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 2 z 29 případů modulu (č. 14, 28); dále helper [`_adv_no_wearables`](#symbol-928579301df76d35).

<a id="symbol-0b452fc7acae3e85"></a>
#### `test_adding_a_wearable_is_one_registry_entry._detect`

**ID:** `SYMBOL-0b452fc7acae3e85` · **Umístění:** `191–192` · **Role:** vnořená nebo lokální funkce · **Vlastník:** [`test_adding_a_wearable_is_one_registry_entry`](#symbol-9ef9983f2039e38a)

Vnořená funkce případu 8: detekce zdroje na oko, která vždy vrátí `True`. Předává se jako `detect_connected` definice zdroje.

<a id="symbol-c756e3eefd96c5d5"></a>
#### `test_adding_a_wearable_is_one_registry_entry._days`

**ID:** `SYMBOL-c756e3eefd96c5d5` · **Umístění:** `194–195` · **Role:** vnořená nebo lokální funkce · **Vlastník:** [`test_adding_a_wearable_is_one_registry_entry`](#symbol-9ef9983f2039e38a)

Vnořená funkce případu 8: počet dnů s daty na oko, vždy 0. Předává se jako `count_data_days` definice zdroje.

<a id="symbol-f9f6a19c1b165d7b"></a>
#### `_CgmRow`

**ID:** `SYMBOL-f9f6a19c1b165d7b` · **Umístění:** `339–343` · **Role:** třída na oko

Řádek CGM na oko se sloty `value` a `timestamp`. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nepoužívá přímo; používají ho helper [`_daily_rows`](#symbol-f569cbe15d4ab66d).

<a id="symbol-8496966b9f5ab248"></a>
#### `_CgmRow.__init__`

**ID:** `SYMBOL-8496966b9f5ab248` · **Umístění:** `342–343` · **Role:** člen třídy · **Vlastník:** [`_CgmRow`](#symbol-f9f6a19c1b165d7b)

Uloží hodnotu a čas.

<a id="symbol-245f029a01b52ed8"></a>
#### `_GarminRow`

**ID:** `SYMBOL-245f029a01b52ed8` · **Umístění:** `346–350` · **Role:** třída na oko

Řádek Garminu na oko se sloty `body_battery`, `stress` a `timestamp`. Podle výskytu jména ve zdroji ho používá 1 z 29 případů modulu (č. 20).

<a id="symbol-1d3fce7b552c34d9"></a>
#### `_GarminRow.__init__`

**ID:** `SYMBOL-1d3fce7b552c34d9` · **Umístění:** `349–350` · **Role:** člen třídy · **Vlastník:** [`_GarminRow`](#symbol-245f029a01b52ed8)

Uloží Body Battery, stres a čas.

<a id="symbol-93739f1b64feec51"></a>
#### `_RowsResult`

**ID:** `SYMBOL-93739f1b64feec51` · **Umístění:** `353–358` · **Role:** třída na oko

Výsledek dotazu na oko se seznamem řádků. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nepoužívá přímo; používají ho helper [`RoutingFakeDb`](#symbol-6a6ae35f31857f72).

<a id="symbol-ca44305e149d6db6"></a>
#### `_RowsResult.__init__`

**ID:** `SYMBOL-ca44305e149d6db6` · **Umístění:** `354–355` · **Role:** člen třídy · **Vlastník:** [`_RowsResult`](#symbol-93739f1b64feec51)

Uloží předané řádky.

<a id="symbol-baf9c623998f698c"></a>
#### `_RowsResult.fetchall`

**ID:** `SYMBOL-baf9c623998f698c` · **Umístění:** `357–358` · **Role:** člen třídy · **Vlastník:** [`_RowsResult`](#symbol-93739f1b64feec51)

Vrátí kopii uložených řádků jako seznam. Volá ji testovaný kód denního wellness.

<a id="symbol-6a6ae35f31857f72"></a>
#### `RoutingFakeDb`

**ID:** `SYMBOL-6a6ae35f31857f72` · **Umístění:** `361–371` · **Role:** třída na oko

Session na oko pro denní wellness: podle tabulky v textu SQL vrací řádky CGM nebo Garminu. Podle výskytu jména ve zdroji ho používá 2 z 29 případů modulu (č. 19, 20).

<a id="symbol-6e8d75dea7c8f3bd"></a>
#### `RoutingFakeDb.__init__`

**ID:** `SYMBOL-6e8d75dea7c8f3bd` · **Umístění:** `362–363` · **Role:** člen třídy · **Vlastník:** [`RoutingFakeDb`](#symbol-6a6ae35f31857f72)

Uloží kopii řádků CGM a řádků Garminu (výchozí prázdné).

<a id="symbol-ca0d746fb37314b2"></a>
#### `RoutingFakeDb.execute`

**ID:** `SYMBOL-ca0d746fb37314b2` · **Umístění:** `365–371` · **Role:** člen třídy · **Vlastník:** [`RoutingFakeDb`](#symbol-6a6ae35f31857f72)

Pro text s `glucose_readings` vrátí [`_RowsResult`](#symbol-93739f1b64feec51) s řádky CGM, pro `garmin_realtime_readings` s řádky Garminu; jiný dotaz vyhodí `AssertionError` se začátkem textu.

<a id="symbol-d3a238f86c53d278"></a>
#### `_daily_period`

**ID:** `SYMBOL-d3a238f86c53d278` · **Umístění:** `374–376` · **Role:** pomocná definice

Vrátí jednodenní období: konec je půlnoc 16. 7. 2026 v `er.REPORT_TZ` převedená na UTC, začátek dává [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) s jedním dnem. Podle výskytu jména ve zdroji ho používá 2 z 29 případů modulu (č. 19, 20).

<a id="symbol-f569cbe15d4ab66d"></a>
#### `_daily_rows`

**ID:** `SYMBOL-f569cbe15d4ab66d` · **Umístění:** `379–387` · **Role:** pomocná definice

Vrátí okamžik 15. 7. 2026 10:00 UTC a 280 řádků [`_CgmRow`](#symbol-f9f6a19c1b165d7b) po 5 minutách od místní půlnoci 15. 7.: 224 s hodnotou 5,0 mmol/l a za nimi 56 s hodnotou 3,5 mmol/l. Podle komentáře jde o poměr 8 : 2 při pokrytí CGM nad 70 %. Podle výskytu jména ve zdroji ho používá 2 z 29 případů modulu (č. 19, 20).

<a id="symbol-af632317c29bd969"></a>
#### `_dsu`

**ID:** `SYMBOL-af632317c29bd969` · **Umístění:** `415–420` · **Role:** pomocná definice

Zavolá [`_build_data_sources_used`](../backend/report-zdroje-metadata.md#symbol-567b436e5747be35) bez Garminu a Oury, s nulovými počty dnů, inzulinem, pokrytím CGM 90 %, 10 jídly, 14 dny, zdrojem CGM `dexcom` a předaným přehledem. Podle výskytu jména ve zdroji ho používá 4 z 29 případů modulu (č. 21, 22, 23, 26); dále helper [`_adv_no_wearables`](#symbol-928579301df76d35).

<a id="symbol-928579301df76d35"></a>
#### `_adv_no_wearables`

**ID:** `SYMBOL-928579301df76d35` · **Umístění:** `449–459` · **Role:** pomocná definice

Sestaví doplňky reportu bez nositelné elektroniky: wellness z [`_wellness_no_oura`](#symbol-eb41dc2e6ae46257), přehled z [`_overview`](#symbol-a5bb035930eca418) (Oura `False`, Garmin `False`, Health Connect `None`), tabulku zdrojů z [`_dsu`](#symbol-af632317c29bd969), jeden den denního wellness (57 bodů z 70, TIR 80 %) a prázdnou korelaci stresu. Podle výskytu jména ve zdroji ho používá 4 z 29 případů modulu (č. 24, 25, 26, 27).

## Modul 3: `test_widget_version_reporting_2026_09_07.py`

**Zdroj:** `backend/tests/test_widget_version_reporting_2026_09_07.py`

Patnáct případů hlídá hlášení verze Garmin widgetu: tvar verze, zápis přes atrapu session, volný typ pole v požadavku `/batch`, umístění polí v řezu pacienta pro dohled a textovou podobu migrace 0080. Pět asynchronních případů má značku `@pytest.mark.asyncio`. Soubor nesahá na databázi ani síť a nežádá fixture z `conftest.py`.

### Dohledatelné test cases

<a id="symbol-0f8917a6f7a78e62"></a>
#### 1. Verze tvaru `X.Y.Z` projde regulárním výrazem

**ID:** `SYMBOL-0f8917a6f7a78e62` · **Funkce:** `63–64` · **Dekorátor:** ř. 62 · **Původní název:** `test_plain_semver_passes`

**Příprava:** Parametrizace: 4 instance (`1.17.0`, `0.0.1`, `12.3.45`, `999.999.999`).

**Požadovaný assert contract:** `_WIDGET_VERSION_RE.match` vrátí shodu.

**Meze:** Čtyři hodnoty. Výraz se nečetl; viz přijatá reference [`record_widget_version`](../backend/autentizace.md#symbol-256738755f3078e8). Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-a061deffbc4e65ff"></a>
#### 2. Jedenáct vadných zápisů verze neprojde regulárním výrazem

**ID:** `SYMBOL-a061deffbc4e65ff` · **Funkce:** `83–84` · **Dekorátor:** ř. 67–82 · **Původní název:** `test_junk_is_rejected`

**Příprava:** Parametrizace: 11 instancí; hodnota se před porovnáním ořízne (`strip`).

**Požadovaný assert contract:** `_WIDGET_VERSION_RE.match` nevrátí shodu.

**Meze:** Jedenáct hodnot včetně čtyřmístné složky. Viz přijatá reference [`record_widget_version`](../backend/autentizace.md#symbol-256738755f3078e8). Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-ac217e560a11d761"></a>
#### 3. Regulární výraz verze je ukotvený na začátku i na konci

**ID:** `SYMBOL-ac217e560a11d761` · **Funkce:** `87–96` · **Původní název:** `test_regex_is_anchored_at_both_ends`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** Text vzoru začíná `^` a končí `$`; hodnoty s textem před verzí a za verzí shodu nemají.

**Meze:** Kontroluje text vzoru a dvě hodnoty. Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-98e1047b7991b3e6"></a>
#### 4. Špatná hodnota nebo typ verze nic nezapíše

**ID:** `SYMBOL-98e1047b7991b3e6` · **Funkce:** `107–111` · **Dekorátor:** ř. 103–106 · **Původní název:** `test_bad_value_writes_nothing`

**Příprava:** Asynchronní případ se značkou `@pytest.mark.asyncio`. Parametrizace: 10 instancí (`None`, prázdný text, mezery, text `1.17`, `1.17.0-dev`, číslo `0`, číslo `1.17`, prázdný seznam, slovník, bajty). Atrapa [`_FakeDb`](#symbol-b078a44727248136), syntetické `jti` (neopisuje se).

**Požadovaný assert contract:** Po `record_widget_version` je `db.calls` prázdné; volání nevyhodí výjimku.

**Meze:** Že volání nevyhodí, plyne jen z toho, že případ doběhne. Viz přijatá reference [`record_widget_version`](../backend/autentizace.md#symbol-256738755f3078e8). Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-2c752c729ce1b030"></a>
#### 5. Bez `jti` se platná verze nezapíše

**ID:** `SYMBOL-2c752c729ce1b030` · **Funkce:** `115–120` · **Dekorátor:** ř. 114 · **Původní název:** `test_missing_jti_writes_nothing`

**Příprava:** Asynchronní případ se značkou `@pytest.mark.asyncio`. Atrapa [`_FakeDb`](#symbol-b078a44727248136); dvě volání s `jti` `None` a prázdným textem a platnou verzí.

**Požadovaný assert contract:** `db.calls` zůstane prázdné.

**Meze:** Dvě hodnoty `jti`. Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-f15f85973ce52c93"></a>
#### 6. Platná verze se zapíše jedním příkazem

**ID:** `SYMBOL-f15f85973ce52c93` · **Funkce:** `124–127` · **Dekorátor:** ř. 123 · **Původní název:** `test_good_value_writes_once`

**Příprava:** Asynchronní případ se značkou `@pytest.mark.asyncio`. Atrapa [`_FakeDb`](#symbol-b078a44727248136), syntetické `jti`, verze `1.17.0`.

**Požadovaný assert contract:** `db.calls` má právě jeden příkaz.

**Meze:** Obsah příkazu (tabulka, sloupce, podmínka obnovy) se neověřuje. Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-3d09f393a6076e2b"></a>
#### 7. Verze s mezerami a koncem řádku kolem se zapíše

**ID:** `SYMBOL-3d09f393a6076e2b` · **Funkce:** `131–135` · **Dekorátor:** ř. 130 · **Původní název:** `test_surrounding_whitespace_is_tolerated`

**Příprava:** Asynchronní případ se značkou `@pytest.mark.asyncio`. Atrapa [`_FakeDb`](#symbol-b078a44727248136), verze s mezerami před a zalomením řádku za.

**Požadovaný assert contract:** `db.calls` má právě jeden příkaz.

**Meze:** Že se hodnota ořízne, uvádí docstring; zapsaná hodnota se neověřuje. Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-4babeba41cf58f5c"></a>
#### 8. Chyba databáze při zápisu verze se nepropaguje

**ID:** `SYMBOL-4babeba41cf58f5c` · **Funkce:** `139–150` · **Dekorátor:** ř. 138 · **Původní název:** `test_db_failure_never_propagates`

**Příprava:** Asynchronní případ se značkou `@pytest.mark.asyncio`. Vnořená třída [`test_db_failure_never_propagates._AngryDb`](#symbol-ee98a708ddc52028) vyhodí při `execute` `RuntimeError`.

**Požadovaný assert contract:** `record_widget_version` s platnou verzí doběhne bez výjimky.

**Meze:** Případ nemá `assert`; tvrzení je jen absence výjimky. Ochranu `/batch` popisuje docstring, test ji neověřuje. Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-c58da36ae19c7604"></a>
#### 9. Interval obnovy zápisu verze je delší než hodina a nejvýš sedm dní

**ID:** `SYMBOL-c58da36ae19c7604` · **Funkce:** `153–160` · **Původní název:** `test_refresh_interval_is_a_day_not_every_cycle`

**Příprava:** Bez přípravy; čte konstantu `WIDGET_VERSION_REFRESH`.

**Požadovaný assert contract:** `timedelta(hours=1)` je menší než `WIDGET_VERSION_REFRESH` a ten je nejvýš `timedelta(days=7)`.

**Meze:** Název a docstring mluví o jednom dni; aserce připouští libovolnou hodnotu nad hodinu do sedmi dní včetně. Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-7dbf6bd0bc9aff64"></a>
#### 10. Požadavek `/batch` přijme vadnou verzi libovolného typu beze změny

**ID:** `SYMBOL-7dbf6bd0bc9aff64` · **Funkce:** `167–178` · **Původní název:** `test_batch_request_never_422s_on_a_broken_widget_version`

**Příprava:** Lokální import `BatchRequest`; sedm hodnot (`1.17.0-dev`, 500 znaků `x`, `42`, slovník, prázdný seznam, `None`, `True`).

**Požadovaný assert contract:** `BatchRequest(metrics={}, widget_version=…)` se sestaví a pole má stejnou hodnotu (rovnost nebo identita).

**Meze:** Ověřuje model Pydantic, ne odpověď HTTP 422. Viz přijatá reference [`BatchRequest`](../backend/garmin-ciq-prenos.md#symbol-13fc5be34573a942). Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-f943c63cddf9055b"></a>
#### 11. Požadavek `/batch` bez pole verze má verzi `None`

**ID:** `SYMBOL-f943c63cddf9055b` · **Funkce:** `181–185` · **Původní název:** `test_batch_request_still_works_without_the_field`

**Příprava:** Lokální import `BatchRequest`.

**Požadovaný assert contract:** `BatchRequest(metrics={}).widget_version` je `None`.

**Meze:** Viz přijatá reference [`BatchRequest`](../backend/garmin-ciq-prenos.md#symbol-13fc5be34573a942). Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-b027a1e5bc9f7b82"></a>
#### 12. Řez pacienta má na nejvyšší úrovni jen povolené klíče a verzi uvnitř `app`

**ID:** `SYMBOL-b027a1e5bc9f7b82` · **Funkce:** `206–223` · **Původní název:** `test_widget_fields_live_inside_app_not_at_top_level`

**Příprava:** Řez z [`_patient`](#symbol-a489fd8962465b92) s verzí `1.17.0`.

**Požadovaný assert contract:** Množina klíčů řezu je podmnožinou devíti povolených klíčů (`label`, `state`, `reasons`, `cgm`, `night_window`, `heartbeat`, `permissions`, `watchdog`, `app`) a `app.widget_version` je `1.17.0`.

**Meze:** Seznam povolených klíčů je opsaný v testu, ne načtený z dohledu; allow-list dohledu se nečetl. Viz přijatá reference [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099). Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-c22d51b1a618b476"></a>
#### 13. Bez hodinek jsou `widget_version` a `widget_version_at` přítomné s hodnotou `None`

**ID:** `SYMBOL-c22d51b1a618b476` · **Funkce:** `226–235` · **Původní název:** `test_no_watch_means_none_not_missing_key`

**Příprava:** Řez z [`_patient`](#symbol-a489fd8962465b92) bez verze.

**Požadovaný assert contract:** `app.widget_version` i `app.widget_version_at` jsou `None` (indexace klíčem, tedy klíče existují).

**Meze:** Chování Jinja popisuje jen docstring. Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-62ebbfb9466a0e83"></a>
#### 14. `widget_version_at` je text končící `Z` a verze není `float`

**ID:** `SYMBOL-62ebbfb9466a0e83` · **Funkce:** `238–246` · **Původní název:** `test_widget_version_at_is_an_iso_string_not_a_datetime`

**Příprava:** Řez z [`_patient`](#symbol-a489fd8962465b92) s verzí a okamžikem 7. 9. 2026 11:30 UTC.

**Požadovaný assert contract:** `app.widget_version_at` je `str` a končí `Z`; `app.widget_version` není `float`.

**Meze:** Přesný tvar ISO se neověřuje. Vazba: případ ověřuje tvar a uložení verze widgetu nebo tvar řezu pro dohled; nejde o výpočet.

<a id="symbol-47077389c8f073b6"></a>
#### 15. Migrace 0080 navazuje na 0079, má `downgrade` a v `upgrade` nic nemaže

**ID:** `SYMBOL-47077389c8f073b6` · **Funkce:** `253–270` · **Původní název:** `test_migration_0080_follows_0079_and_is_reversible`

**Příprava:** Případ čte text `backend/migrations/versions/0080_device_token_widget_version.py` od kořene repozitáře.

**Požadovaný assert contract:** Soubor existuje, má řádek `revision = "0080"` a `down_revision = "0079"`, obsahuje `def downgrade` a právě dvě `op.drop_column`. Část mezi `def upgrade` a `def downgrade` neobsahuje `drop_table`, `drop_column`, `alter_column` ani `execute(`.

**Meze:** Textová kontrola; migrace se nespouští ani zde nečetla. Vazba: textová kontrola souboru migrace; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-widget-version-reporting-2026-09-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_widget_version_reporting_2026_09_07.py` · **Umístění:** `1–275` · **Role:** registrační kořen

Modul jako celek drží docstring se třemi riziky hlášení verze, import regulárního výrazu, intervalu obnovy a zápisu ze `services.device_token_service`, konstantu `_REPO_ROOT` (kořen repozitáře), atrapu session a helper řezu pacienta. Registruje 15 případů.

<a id="symbol-b078a44727248136"></a>
#### `_FakeDb`

**ID:** `SYMBOL-b078a44727248136` · **Umístění:** `47–55` · **Role:** třída na oko

Session na oko, která si pamatuje jen to, zda a čím se zapisovalo. Podle výskytu jména ve zdroji ho používá 4 z 15 případů modulu (č. 4, 5, 6, 7).

<a id="symbol-6a98c9afbd156f19"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-6a98c9afbd156f19` · **Umístění:** `50–51` · **Role:** člen třídy · **Vlastník:** [`_FakeDb`](#symbol-b078a44727248136)

Založí prázdný seznam `calls`.

<a id="symbol-0d87576cbf28f044"></a>
#### `_FakeDb.execute`

**ID:** `SYMBOL-0d87576cbf28f044` · **Umístění:** `53–55` · **Role:** člen třídy · **Vlastník:** [`_FakeDb`](#symbol-b078a44727248136)

Přidá příkaz do `calls` a vrátí `None`.

<a id="symbol-ee98a708ddc52028"></a>
#### `test_db_failure_never_propagates._AngryDb`

**ID:** `SYMBOL-ee98a708ddc52028` · **Umístění:** `146–148` · **Role:** vnořená třída · **Vlastník:** [`test_db_failure_never_propagates`](#symbol-4babeba41cf58f5c)

Vnořená třída případu 8: session na oko, jejíž `execute` vždy selže.

<a id="symbol-62561eb29090ee2e"></a>
#### `test_db_failure_never_propagates._AngryDb.execute`

**ID:** `SYMBOL-62561eb29090ee2e` · **Umístění:** `147–148` · **Role:** člen třídy · **Vlastník:** [`test_db_failure_never_propagates._AngryDb`](#symbol-ee98a708ddc52028)

Vyhodí `RuntimeError` s textem o nedostupné databázi.

<a id="symbol-a489fd8962465b92"></a>
#### `_patient`

**ID:** `SYMBOL-a489fd8962465b92` · **Umístění:** `192–203` · **Role:** pomocná definice

Lokálně importuje [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) a zavolá ho s okamžikem 7. 9. 2026 12:00 UTC, pseudonymním štítkem, bez posledního CGM, bez nočních časů a bez heartbeatu; pojmenované argumenty hodnoty doplní nebo přepíší. Vrací řez pacienta. Podle výskytu jména ve zdroji ho používá 3 z 15 případů modulu (č. 12, 13, 14).

## Modul 4: `test_zadne_heslo_v_docs_2026_09_2x.py`

**Zdroj:** `backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py`

Čtyři synchronní případy veřejného souboru čtou jako text `.gitignore` (zvuky alarmu se nesmí ignorovat, jiné nahrávky ano) a zkoušejí, že detektor hesla a parser pravidel umějí spadnout. Tři případy nad archivními dokumenty v `docs/archive-context` (s pomocníkem `_archivni_md`) jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Pro `.gitignore` má soubor vlastní malý parser pravidel. Soubor nežádá fixture z `conftest.py`. Obsah archivu ani `.gitignore` se v tomto balíku nečetl, proto počet ani výsledek instancí parametrizace nad archivem nejsou uvedeny. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

### Dohledatelné test cases

<a id="symbol-4449c3dc00788de1"></a>
#### 1. Přesunuto do soukromé části testu

**ID:** `SYMBOL-4449c3dc00788de1` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_archiv_existuje_a_obsahuje_handoff_z_kvetna`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-996029e67289ced6"></a>
#### 2. Přesunuto do soukromé části testu

**ID:** `SYMBOL-996029e67289ced6` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_archivni_dokument_neobsahuje_heslo`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-9a8a11249c60bb2f"></a>
#### 3. Přesunuto do soukromé části testu

**ID:** `SYMBOL-9a8a11249c60bb2f` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_ukazka_curl_je_nahrazena_zastupnym_textem`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-a767e1e833c31953"></a>
#### 4. Zvuky alarmu v `res/raw` a `assets` pravidla `.gitignore` neignorují

**ID:** `SYMBOL-a767e1e833c31953` · **Funkce:** `170–176` · **Dekorátor:** ř. 169 · **Původní název:** `test_ops09_zvuk_alarmu_v_mobilu_neni_ignorovan`

**Příprava:** Parametrizace: 10 instancí z konstanty `_ZVUKY_KTERE_PATRI_DO_APK` (pět přípon v `res/raw` a pět cest v `mobile/assets`); pravidla z `.gitignore` přes [`_nacti_pravidla`](#symbol-7cb6aafa54ca681f).

**Požadovaný assert contract:** [`_ignorovano`](#symbol-d4c59c26f60e6e34) vrátí `None`.

**Meze:** Používá vlastní parser modulu, ne git; shodu parseru s gitem test neověřuje. Vazba: případ čte soubory repozitáře jako text; nejde o výpočet.

<a id="symbol-54b82d742d6ba201"></a>
#### 5. Jiné nahrávky, `.env` a soubor klíče zůstávají ignorované

**ID:** `SYMBOL-54b82d742d6ba201` · **Funkce:** `191–193` · **Dekorátor:** ř. 179–190 · **Původní název:** `test_ops09_ostatni_nahravky_zustavaji_ignorovane`

**Příprava:** Parametrizace: 7 instancí cest (dvě zvukové nahrávky a video mimo výjimky, video v `mobile/assets` a v `res/raw`, `.env` a soubor klíče).

**Požadovaný assert contract:** [`_ignorovano`](#symbol-d4c59c26f60e6e34) nevrátí `None`.

**Meze:** Vlastní parser, ne git. Vazba: případ čte soubory repozitáře jako text; nejde o výpočet.

<a id="symbol-acc845d5b7e38b3d"></a>
#### 6. Parser pozná výjimku před `*.mp3` a vyloučený rodičovský adresář

**ID:** `SYMBOL-acc845d5b7e38b3d` · **Funkce:** `196–203` · **Původní název:** `test_ops09_parser_umi_spadnout`

**Příprava:** Tři malé sady pravidel v textu případu.

**Požadovaný assert contract:** Pro starý zápis (výjimka před `*.mp3`) vrátí [`_ignorovano`](#symbol-d4c59c26f60e6e34) pro `mobile/assets/a.mp3` pravidlo `*.mp3`, pro nový zápis `None` a pro `tmp/` s výjimkou pod ním pravidlo `tmp/`.

**Meze:** Tři scénáře. Vazba: případ čte soubory repozitáře jako text; nejde o výpočet.

<a id="symbol-69b6b8a483c2199d"></a>
#### 7. Detektor hesel najde vymyšlené hodnoty a zástupné zápisy nechá

**ID:** `SYMBOL-69b6b8a483c2199d` · **Funkce:** `218–220` · **Dekorátor:** ř. 206–217 · **Původní název:** `test_detektor_umi_spadnout`

**Příprava:** Parametrizace: 7 instancí řádku a očekávaného počtu nálezů; dvě vymyšlené hodnoty hesla a vymyšlený e-mail jsou literály testu a neopisují se.

**Požadovaný assert contract:** Počet nálezů [`_nalezy`](#symbol-886016390adf69d5) se rovná očekávání: 1 pro JSON s vymyšleným heslem a pro zápis `heslo: …` s vymyšlenou hodnotou; 0 pro lomené závorky, `[ODSTRANĚNO …]`, prázdnou hodnotu, proměnnou `${DB_PASSWORD}` a text se slovem `password_reset_tokens`.

**Meze:** Sedm řádků. Instance prázdné hodnoty dokládá, že povolené zápisy jsou širší, než uvádí docstring modulu (viz [`_je_zastupna`](#symbol-de9a5424c42f6203)). Instance `DB_PASSWORD=${DB_PASSWORD}` dá 0 už proto, že ji žádný z obou vzorů nezachytí: před `PASSWORD` stojí podtržítko a lookbehind `_PROSTY_PASSWORD` shodu vylučuje; větev proměnných v `_je_zastupna` tedy nevyžaduje. Vazba: případ čte soubory repozitáře jako text; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="pymodule-backend-tests-test-zadne-heslo-v-docs-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py` · **Umístění:** `1–220` · **Role:** registrační kořen

Modul jako celek drží docstring s důvodem a hranicemi testu, cestu `_GITIGNORE` od kořene repozitáře (cestu `_ARCHIV` commit `700456a50` odebral), dva regulární výrazy pro klíč hesla (`_JSON_PASSWORD` pro zápis JSON, `_PROSTY_PASSWORD` pro zápis `klíč=hodnota` nebo `klíč: hodnota`), seznam deseti cest zvuků `_ZVUKY_KTERE_PATRI_DO_APK` a helpery detektoru a parseru `.gitignore`. Registruje čtyři případy; tři případy nad archivem jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód.

<a id="symbol-de9a5424c42f6203"></a>
#### `_je_zastupna`

**ID:** `SYMBOL-de9a5424c42f6203` · **Umístění:** `47–58` · **Role:** pomocná definice

Po ořezu mezer vrátí `True` pro prázdnou hodnotu, hodnotu v lomených závorkách, hodnotu začínající `[ODSTRANĚNO` nebo `[ODSTRANENO` a pro proměnnou shellu nebo šablony z velkých písmen, číslic a podtržítek (`$JMENO`, `${JMENO}`, `{JMENO}`); jinak `False`. Docstring modulu (ř. 13–15) uvádí jako povolené jen lomené závorky nebo `[ODSTRANĚNO …]`; kód povoluje i prázdnou hodnotu, zápis bez diakritiky a proměnné. Případ 4.7 vyžaduje jen prázdnou hodnotu; jeho instanci s proměnnou shellu regulární výrazy nezachytí, takže větev proměnných ani zápis bez diakritiky žádný případ nevyžaduje. Platí kód (FIND-D3-1430). Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho helper [`_nalezy`](#symbol-886016390adf69d5).

<a id="symbol-886016390adf69d5"></a>
#### `_nalezy`

**ID:** `SYMBOL-886016390adf69d5` · **Umístění:** `61–69` · **Role:** pomocná definice

Projde řádky textu a shody obou regulárních výrazů hesla; za hodnotu, kterou [`_je_zastupna`](#symbol-de9a5424c42f6203) nepovolí, přidá dvojici (číslo řádku, délka hodnoty). Hodnotu samu nevrací. Podle výskytu jména ve zdroji ho používá 2 z 7 případů modulu (č. 2, 7).

<a id="symbol-bffb50f3c3fcdabe"></a>
#### `_archivni_md`

**ID:** `SYMBOL-bffb50f3c3fcdabe` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `_archivni_md`

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_zadne_heslo_v_docs_2026_09_2x.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-34c1353cc275dbb4"></a>
#### `_vzor_na_regex`

**ID:** `SYMBOL-34c1353cc275dbb4` · **Umístění:** `88–115` · **Role:** pomocná definice

Převede vzor `.gitignore` na regulární výraz nad cestou od kořene a příznak „jen adresář“ (koncové `/`). Vzor s `/` je ukotvený, úvodní `/` se zahodí; `**/` je libovolná úroveň adresářů, koncové `/**` celý obsah, `**` cokoli, `*` znaky bez `/`, `?` jeden znak bez `/`, ostatní znaky se escapují. Neukotvený vzor dostane předponu libovolných adresářů. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho helper [`_nacti_pravidla`](#symbol-7cb6aafa54ca681f).

<a id="symbol-7cb6aafa54ca681f"></a>
#### `_nacti_pravidla`

**ID:** `SYMBOL-7cb6aafa54ca681f` · **Umístění:** `118–128` · **Role:** pomocná definice

Z textu `.gitignore` vynechá prázdné řádky a komentáře, rozpozná negaci `!` a vrátí seznam čtveřic (řádek, výraz z [`_vzor_na_regex`](#symbol-34c1353cc275dbb4), jen adresář, negace). Podle výskytu jména ve zdroji ho používá 3 z 7 případů modulu (č. 4, 5, 6).

<a id="symbol-0c68ea164bf4176a"></a>
#### `_posledni_shoda`

**ID:** `SYMBOL-0c68ea164bf4176a` · **Umístění:** `131–138` · **Role:** pomocná definice

Projde pravidla a vrátí poslední shodu jako dvojici (řádek, negace); pravidla jen pro adresáře u souboru přeskočí. Bez shody vrátí `None`. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nepoužívá přímo; používají ho helper [`_ignorovano`](#symbol-d4c59c26f60e6e34).

<a id="symbol-d4c59c26f60e6e34"></a>
#### `_ignorovano`

**ID:** `SYMBOL-d4c59c26f60e6e34` · **Umístění:** `141–152` · **Role:** pomocná definice

Postupně pro rodičovské adresáře cesty zjistí poslední shodu; je-li jím nenegované pravidlo, vrátí jeho řádek. Pak totéž udělá pro soubor samotný. Jinak vrátí `None`. Podle výskytu jména ve zdroji ho používá 3 z 7 případů modulu (č. 4, 5, 6).

## Modul 5: `auth_wearable_intent_cache_cleanup_test.dart`

**Zdroj:** `mobile/test/auth/auth_wearable_intent_cache_cleanup_test.dart`

Šest případů nad skutečným [`main.buildRepo`](#symbol-b2fe9bb21234349d) s atrapami API, úložiště a cookie jaru ověřuje, že odhlášení, vynucené odhlášení, smazání účtu a přihlášení jiného účtu smažou cache záměrů wearables a že přihlášení téhož účtu a první běh bez uloženého id ji nechají. Předvolby jsou mockované přes `SharedPreferences.setMockInitialValues`; `AccountScope` je skutečný. Syntetický access token, e-maily a heslo přihlášení jsou literály testu a neopisují se.

### Dohledatelné test cases

<a id="symbol-5ba0e47b6be8d7be"></a>
#### 1. Odhlášení smaže cache záměrů z paměti i z předvoleb a ostatní předvolby nechá

**ID:** `SYMBOL-5ba0e47b6be8d7be` · **Volání:** ř. 117 · **Callback:** `118–128` · **Skupina:** [`main.@group:1`](#symbol-c3a6ca25a69bacd4) · **Původní název:** `logout() → paměť i klíč v prefs pryč, ostatní prefs zůstávají`

**Příprava:** [`main.seedPrefs`](#symbol-9894074a58174aa4) bez uloženého id účtu; repozitář z [`main.buildRepo`](#symbol-b2fe9bb21234349d).

**Požadovaný assert contract:** Po `logout()` platí [`main.expectCacheCleared`](#symbol-b57820dface9c8bc). `clearAll` úložiště a `deleteAll` cookie jaru proběhly každý jednou a `authState.isAuthenticated` je `false`.

**Meze:** Atrapy API, úložiště a cookie jaru. Viz přijaté reference [`AuthRepositoryImpl.logout`](../mobile/prihlaseni.md#symbol-9ed4fb3f173aa78b) a [`_forceCleanup`](../mobile/prihlaseni.md#symbol-4f33f81adfa2a68d). Vazba: případ ověřuje úklid lokální cache při odhlášení nebo změně účtu; nejde o výpočet.

<a id="symbol-ad93ffa8d07f0247"></a>
#### 2. Vynucené odhlášení smaže cache záměrů

**ID:** `SYMBOL-ad93ffa8d07f0247` · **Volání:** ř. 130 · **Callback:** `130–138` · **Skupina:** [`main.@group:1`](#symbol-c3a6ca25a69bacd4) · **Původní název:** `forceLogout() (interceptor po selhání refreshe) → totéž`

**Příprava:** [`main.seedPrefs`](#symbol-9894074a58174aa4) bez uloženého id; repozitář z [`main.buildRepo`](#symbol-b2fe9bb21234349d).

**Požadovaný assert contract:** Po `forceLogout()` platí [`main.expectCacheCleared`](#symbol-b57820dface9c8bc), `clearAll` proběhl jednou a stav není přihlášený.

**Meze:** Interceptor se nevolá; volá se přímo metoda repozitáře. Viz přijatá reference [`AuthRepositoryImpl.forceLogout`](../mobile/prihlaseni.md#symbol-2382fcfbe41a16cb). Vazba: případ ověřuje úklid lokální cache při odhlášení nebo změně účtu; nejde o výpočet.

<a id="symbol-1ac8d8ba42ed8458"></a>
#### 3. Smazání lokálních dat účtu smaže cache záměrů

**ID:** `SYMBOL-1ac8d8ba42ed8458` · **Volání:** ř. 140 · **Callback:** `140–148` · **Skupina:** [`main.@group:1`](#symbol-c3a6ca25a69bacd4) · **Původní název:** `purgeLocalAccountData() (smazání účtu) → totéž`

**Příprava:** [`main.seedPrefs`](#symbol-9894074a58174aa4) bez uloženého id; repozitář z [`main.buildRepo`](#symbol-b2fe9bb21234349d).

**Požadovaný assert contract:** Po `purgeLocalAccountData()` platí [`main.expectCacheCleared`](#symbol-b57820dface9c8bc), `clearAll` proběhl jednou a stav není přihlášený.

**Meze:** Viz přijatá reference [`AuthRepositoryImpl.purgeLocalAccountData`](../mobile/prihlaseni.md#symbol-6a08d9ce9e1c147c). Vazba: případ ověřuje úklid lokální cache při odhlášení nebo změně účtu; nejde o výpočet.

<a id="symbol-99793260c5e1ce0a"></a>
#### 4. Přihlášení jiného účtu (uložené id 1, `sub` 2) smaže cache záměrů

**ID:** `SYMBOL-99793260c5e1ce0a` · **Volání:** ř. 152 · **Callback:** `153–168` · **Skupina:** [`main.@group:2`](#symbol-cc577b6d2a98c4cf) · **Původní název:** `login() jiného účtu (uložené id 1, JWT sub 2) → cache pryč`

**Příprava:** [`main.seedPrefs`](#symbol-9894074a58174aa4) s uloženým id 1; JWT z [`_jwtWithSub`](#symbol-62cec52d9596d6de) se `sub` `2`; atrapa `login` vrátí tento JWT, `saveAccessToken` projde. E-mail a heslo přihlášení jsou syntetické a neopisují se.

**Požadovaný assert contract:** Po `login` platí [`main.expectCacheCleared`](#symbol-b57820dface9c8bc), `saveAccessToken` s tímto JWT proběhl jednou, `active_account_user_id` je 2 a stav je přihlášený.

**Meze:** Porovnání id dělá skutečný `AccountScope`. Viz přijaté reference [`AuthRepositoryImpl.login`](../mobile/prihlaseni.md#symbol-6f20adf4559e0e04) a [`_reconcileAccount`](../mobile/prihlaseni.md#symbol-3c1e924a45972526). Vazba: případ ověřuje úklid lokální cache při odhlášení nebo změně účtu; nejde o výpočet.

<a id="symbol-0cecbcda817c977d"></a>
#### 5. Přihlášení téhož účtu (id 1, `sub` 1) cache záměrů nechá

**ID:** `SYMBOL-0cecbcda817c977d` · **Volání:** ř. 170 · **Callback:** `170–189` · **Skupina:** [`main.@group:2`](#symbol-cc577b6d2a98c4cf) · **Původní název:** `⭐ login() TÉHOŽ účtu (id 1 → sub 1) cache NEMAŽE`

**Příprava:** [`main.seedPrefs`](#symbol-9894074a58174aa4) s uloženým id 1; JWT se `sub` `1`.

**Požadovaný assert contract:** Po `login` má cache `hasCache` `true` a `isDontUse("garmin")` `true`, předvolba cache je stále JSON `{"garmin": "dont_use"}` a `active_account_user_id` je 1.

**Meze:** Viz přijatá reference [`_reconcileAccount`](../mobile/prihlaseni.md#symbol-3c1e924a45972526). Vazba: případ ověřuje úklid lokální cache při odhlášení nebo změně účtu; nejde o výpočet.

<a id="symbol-510ed71fc12bf00f"></a>
#### 6. První přihlášení bez uloženého id cache záměrů nechá a id uloží

**ID:** `SYMBOL-510ed71fc12bf00f` · **Volání:** ř. 191 · **Callback:** `192–207` · **Skupina:** [`main.@group:2`](#symbol-cc577b6d2a98c4cf) · **Původní název:** `první běh featury (uložené id null) NEWIPUJE — jen uloží id`

**Příprava:** [`main.seedPrefs`](#symbol-9894074a58174aa4) bez uloženého id; JWT se `sub` `1`.

**Požadovaný assert contract:** Po `login` má cache `hasCache` `true` a `isDontUse("garmin")` `true` a `active_account_user_id` je 1.

**Meze:** Obsah předvolby cache po přihlášení případ nekontroluje. Vazba: případ ověřuje úklid lokální cache při odhlášení nebo změně účtu; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-2c6e19d3e91f1a9a"></a>
#### `MockAuthApi`

**ID:** `SYMBOL-2c6e19d3e91f1a9a` · **Umístění:** `35` · **Role:** třída na oko

Atrapa `mocktail` implementující [`AuthApi`](../mobile/prihlaseni.md#symbol-0b3ac7e143c1d853). Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-7a1161accde7c527), [`main.@setUp:1`](#symbol-dae1a9f605906d12).

<a id="symbol-dfd92fb3d2426356"></a>
#### `MockAuthStorage`

**ID:** `SYMBOL-dfd92fb3d2426356` · **Umístění:** `37` · **Role:** třída na oko

Atrapa `mocktail` implementující [`AuthStorage`](../mobile/prihlaseni.md#symbol-00cb9db0325115b7). Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-7a1161accde7c527), [`main.@setUp:1`](#symbol-dae1a9f605906d12).

<a id="symbol-7a1d5aee3335256d"></a>
#### `MockCookieJar`

**ID:** `SYMBOL-7a1d5aee3335256d` · **Umístění:** `39` · **Role:** třída na oko

Atrapa `mocktail` implementující `PersistCookieJar`. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-7a1161accde7c527), [`main.@setUp:1`](#symbol-dae1a9f605906d12).

<a id="symbol-62cec52d9596d6de"></a>
#### `_jwtWithSub`

**ID:** `SYMBOL-62cec52d9596d6de` · **Umístění:** `45–51` · **Role:** pomocná definice

Sestaví syntetický JWT: hlavička `{"alg": "HS256", "typ": "JWT"}` a obsah `{"sub": sub}` kódované lokální funkcí [`_jwtWithSub.enc`](#symbol-d33fa6f946c2f7e1) a pevný konec `sig` místo podpisu. Podle doc komentáře repozitář podpis neověřuje a čte jen obsah (viz přijatá reference [`_userIdFromJwt`](../mobile/prihlaseni.md#symbol-571b1b5ee0f6a64b)). Podle výskytu jména ve zdroji ho používá 3 z 6 případů modulu (č. 4, 5, 6).

<a id="symbol-d33fa6f946c2f7e1"></a>
#### `_jwtWithSub.enc`

**ID:** `SYMBOL-d33fa6f946c2f7e1` · **Umístění:** `48–49` · **Role:** vnořená nebo lokální funkce · **Vlastník:** [`_jwtWithSub`](#symbol-62cec52d9596d6de)

Lokální funkce: zakóduje mapu do JSON, UTF-8 a base64url a odstraní znaky `=`.

<a id="symbol-7a1161accde7c527"></a>
#### `main`

**ID:** `SYMBOL-7a1161accde7c527` · **Umístění:** `53–209` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru, vezme jedináčka [`WearableIntentCache`](../mobile/zdroje-cache-a-karty.md#symbol-bf06d4e76116e39d), deklaruje atrapy a stav přihlášení, definuje tři lokální helpery a registruje `setUp`, `tearDown` a dvě skupiny se šesti případy.

<a id="symbol-9894074a58174aa4"></a>
#### `main.seedPrefs`

**ID:** `SYMBOL-9894074a58174aa4` · **Umístění:** `66–77` · **Role:** vnořená nebo lokální funkce · **Vlastník:** [`main`](#symbol-7a1161accde7c527)

Lokální helper: nastaví mockované předvolby s cache záměrů `{"garmin": "dont_use"}`, nesouvisejícím klíčem s hodnotou `keep-me` a volitelně `active_account_user_id`, znovu načte cache ([`WearableIntentCache.reload`](../mobile/zdroje-cache-a-karty.md#symbol-de37ca878049c066) s `force: true`) a sám ověří, že cache existuje a Garmin je „nepoužívám“. Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

<a id="symbol-b2fe9bb21234349d"></a>
#### `main.buildRepo`

**ID:** `SYMBOL-b2fe9bb21234349d` · **Umístění:** `79–87` · **Role:** vnořená nebo lokální funkce · **Vlastník:** [`main`](#symbol-7a1161accde7c527)

Lokální helper: vrátí [`AuthRepositoryImpl`](../mobile/prihlaseni.md#symbol-ad546b398f68c51d) s atrapami API, úložiště a cookie jaru, stavem přihlášení ze `setUp` a skutečným [`AccountScope`](../mobile/ucet-scope.md#symbol-6064875eea134722). Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

<a id="symbol-b57820dface9c8bc"></a>
#### `main.expectCacheCleared`

**ID:** `SYMBOL-b57820dface9c8bc` · **Umístění:** `91–101` · **Role:** vnořená nebo lokální funkce · **Vlastník:** [`main`](#symbol-7a1161accde7c527)

Lokální helper s asercemi: cache nemá `hasCache`, Garmin není „nepoužívám“, `intentFor("garmin")` je `null`, klíč cache v předvolbách je `null`, nesouvisející klíč má stále `keep-me` a ani nové načtení cache neobnoví. Podle výskytu jména ve zdroji ho používá 4 z 6 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-dae1a9f605906d12"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-dae1a9f605906d12` · **Volání:** ř. 103 · **Umístění:** `103–112` · **Role:** registrační kořen

Před každým případem založí nové atrapy a stav přihlášení nastavený na přihlášený a čtyřmi dvojicemi `when`/`thenAnswer` nastaví `clearAll`, `deleteAll`, `getAccessToken` (vrátí syntetický token) a `logout` s tímto tokenem.

<a id="symbol-619a18046f9dd45b"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-619a18046f9dd45b` · **Volání:** ř. 114 · **Umístění:** `114` · **Role:** registrační kořen

Po každém případu vynuluje cache záměrů ([`WearableIntentCache.debugSet`](../mobile/zdroje-cache-a-karty.md#symbol-48b47f679d307a83) s `null`).

<a id="symbol-c3a6ca25a69bacd4"></a>
#### `main.@group:1`

**ID:** `SYMBOL-c3a6ca25a69bacd4` · **Volání:** ř. 116 · **Umístění:** `116–149` · **Role:** registrační kořen

Skupina `🔴 W-5: odhlášení maže cache záměrů` registruje případy 5.1–5.3.

<a id="symbol-cc577b6d2a98c4cf"></a>
#### `main.@group:2`

**ID:** `SYMBOL-cc577b6d2a98c4cf` · **Volání:** ř. 151 · **Umístění:** `151–208` · **Role:** registrační kořen

Skupina `🔴 W-5: přepnutí účtu maže cache záměrů` registruje případy 5.4–5.6.

## Modul 6: `vynucene_odhlaseni_neni_tiche_test.dart`

**Zdroj:** `mobile/test/auth/vynucene_odhlaseni_neni_tiche_test.dart`

Čtrnáct případů ve třech skupinách ověřuje službu [`VynuceneOdhlaseni`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-48d60c0f5d7de846) s bránou oznámení na oko: okamžité oznámení, trvalý příznak, cestu zpět a pojistky. Tři případy skupiny 3 (6.7, 6.13 a 6.14) čtou zdrojové soubory aplikace jako text přes [`_precti`](#symbol-41df422b2a28a0c6) s relativní cestou `lib/…`, tedy z pracovního adresáře `mobile`.

### Dohledatelné test cases

<a id="symbol-7f3eb51fa1b432d9"></a>
#### 1. Vynucené odhlášení zobrazí právě oznámení `notifId`

**ID:** `SYMBOL-7f3eb51fa1b432d9` · **Volání:** ř. 69 · **Callback:** `69–79` · **Skupina:** [`main.@group:1`](#symbol-e39a652e8d707c49) · **Původní název:** `🔴🔴 pošle notifikaci HNED — ⛔ ne za 45 minut`

**Příprava:** Brána [`_Brana`](#symbol-20d90859b8279ac6) a mockované předvolby ze `setUp`.

**Požadovaný assert contract:** Po `VynuceneOdhlaseni.nastalo` je seznam zobrazených ID brány přesně `[VynuceneOdhlaseni.notifId]`.

**Meze:** „Hned“ znamená v rámci volání; čas se neměří. Viz přijatá reference [`VynuceneOdhlaseni.nastalo`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-c6f5c852816a20fd). Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-0b0c6173bbb09eb4"></a>
#### 2. Vynucené odhlášení zapíše příznak s předaným časem

**ID:** `SYMBOL-0b0c6173bbb09eb4` · **Volání:** ř. 81 · **Callback:** `82–91` · **Skupina:** [`main.@group:1`](#symbol-e39a652e8d707c49) · **Původní název:** `⭐ zapíše TRVALÝ příznak (přežije restart appky i telefonu)`

**Příprava:** Čas 16. 9. 2026 3:20 předaný jako `now`.

**Požadovaný assert contract:** `VynuceneOdhlaseni.kdy(prefs)` vrátí přesně tento čas.

**Meze:** Přežití restartu aplikace a telefonu uvádí jen název; ověřuje se čtení z týchž mockovaných předvoleb. Viz přijatá reference [`VynuceneOdhlaseni.kdy`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-dbb2bc9c4cb84fef). Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-5f46d768b3ec526e"></a>
#### 3. Když oznámení selže, příznak se zapíše

**ID:** `SYMBOL-5f46d768b3ec526e` · **Volání:** ř. 93 · **Callback:** `93–107` · **Skupina:** [`main.@group:1`](#symbol-e39a652e8d707c49) · **Původní název:** `🪤 když notifikace selže, příznak se zapíše STEJNĚ`

**Příprava:** Brána s `showSelze` `true` (oznámení vyhodí `StateError`).

**Požadovaný assert contract:** Seznam zobrazených ID je prázdný a `VynuceneOdhlaseni.kdy(prefs)` není `null`.

**Meze:** Simulované selhání brány. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-826778f62997338b"></a>
#### 4. Vynucené odhlášení se selhávajícím oznámením nevyhodí výjimku

**ID:** `SYMBOL-826778f62997338b` · **Volání:** ř. 109 · **Callback:** `109–113` · **Skupina:** [`main.@group:1`](#symbol-e39a652e8d707c49) · **Původní název:** `⛔ nikdy nehází — běží uvnitř onError interceptoru`

**Příprava:** Brána s `showSelze` `true`.

**Požadovaný assert contract:** `VynuceneOdhlaseni.nastalo` doběhne bez výjimky.

**Meze:** Případ nemá `expect`; tvrzení je jen absence výjimky. Běh uvnitř interceptoru uvádí jen název. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-a5cbfb27a29aae54"></a>
#### 5. Po vyřešení příznak zmizí a oznámení se zruší

**ID:** `SYMBOL-a5cbfb27a29aae54` · **Volání:** ř. 117 · **Callback:** `117–125` · **Skupina:** [`main.@group:2`](#symbol-ca39ef41a8652e3a) · **Původní název:** `✅ po přihlášení příznak zmizí a notifikace se zruší`

**Příprava:** `nastalo`, pak `vyreseno` se stejnými předvolbami a bránou.

**Požadovaný assert contract:** Po `nastalo` není příznak `null`; po `vyreseno` je `null` a zrušená ID brány obsahují `notifId`.

**Meze:** Přihlášení samo se nevolá; volá se přímo `vyreseno`. Viz přijatá reference [`VynuceneOdhlaseni.vyreseno`](../mobile/odhlaseni-a-chybove-hlasky.md#symbol-2544f37da3983898). Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-e3c9c2eebd0c4bcc"></a>
#### 6. Bez vynuceného odhlášení je příznak `null`

**ID:** `SYMBOL-e3c9c2eebd0c4bcc` · **Volání:** ř. 127 · **Callback:** `127–129` · **Skupina:** [`main.@group:2`](#symbol-ca39ef41a8652e3a) · **Původní název:** `⭐ bez odhlášení je příznak prázdný (⛔ žádný planý banner)`

**Příprava:** Čerstvé mockované předvolby.

**Požadovaný assert contract:** `VynuceneOdhlaseni.kdy(prefs)` je `null`.

**Meze:** Jen výchozí stav. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-4c3ec814df7dab9f"></a>
#### 7. Kód služby vynuceného odhlášení bez řádkových komentářů neobsahuje volání přihlášení ani obnovy

**ID:** `SYMBOL-4c3ec814df7dab9f` · **Volání:** ř. 133 · **Callback:** `133–157` · **Skupina:** [`main.@group:3`](#symbol-a43e323b881e66a0) · **Původní název:** `🔴 kód ⛔ NESMÍ obsahovat automatický pokus o přihlášení`

**Příprava:** Text `lib/core/services/vynucene_odhlaseni.dart` z [`_precti`](#symbol-41df422b2a28a0c6), očištěný [`_bezKomentaru`](#symbol-68153e8410eb2349).

**Požadovaný assert contract:** Očištěný text neobsahuje žádný ze tří řetězců `login(`, `tryAutoLogin`, `refresh(`.

**Meze:** Textová kontrola tří zápisů v jednom souboru; jiný způsob opakovaného přihlášení by neodhalila. Rozhodnutí majitele uvádí jen komentář. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-f923fff66dd7fb60"></a>
#### 8. Funkce `_bezKomentaru` nechá volání v kódu a zahodí komentář

**ID:** `SYMBOL-f923fff66dd7fb60` · **Volání:** ř. 159 · **Callback:** `159–173` · **Skupina:** [`main.@group:3`](#symbol-a43e323b881e66a0) · **Původní název:** `⭐ měřidlo umí zčervenat (pozitivní kontrola)`

**Příprava:** Vzorek se čtyřmi řádky: doc komentář s `login(`, deklarace funkce, volání `login()` s komentářem na konci a uzavírací závorka.

**Požadovaný assert contract:** Výsledek [`_bezKomentaru`](#symbol-68153e8410eb2349) obsahuje `login(` a neobsahuje `v komentari`.

**Meze:** Jeden vzorek. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-eb845a9be44d510d"></a>
#### 9. ID oznámení vynuceného odhlášení není 43

**ID:** `SYMBOL-eb845a9be44d510d` · **Volání:** ř. 175 · **Callback:** `175–178` · **Skupina:** [`main.@group:3`](#symbol-a43e323b881e66a0) · **Původní název:** `⭐ ID notifikace se ⛔ nesmí krýt s pojistkou mrtvého muže`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `VynuceneOdhlaseni.notifId` není 43.

**Meze:** Že 43 je ID pojistky mrtvého muže, uvádí jen komentář; hodnota pojistky se z kódu nečte. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-9347a96e2ccd012c"></a>
#### 10. Kanál oznámení není kanál pojistky a není prázdný

**ID:** `SYMBOL-9347a96e2ccd012c` · **Volání:** ř. 180 · **Callback:** `180–183` · **Skupina:** [`main.@group:3`](#symbol-a43e323b881e66a0) · **Původní název:** `⭐ vlastní kanál — ⛔ nedá se ztlumit spolu s hypo alarmem`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `VynuceneOdhlaseni.channelId` není `cgm_monitor_watchdog` a není prázdný.

**Meze:** Porovnání s jedním textem kanálu; vztah ke ztlumení hypo alarmu uvádí jen název. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-2285e18891a40435"></a>
#### 11. Klíč příznaku je v osobních předvolbách úklidu při změně účtu

**ID:** `SYMBOL-2285e18891a40435` · **Volání:** ř. 185 · **Callback:** `185–192` · **Skupina:** [`main.@group:3`](#symbol-a43e323b881e66a0) · **Původní název:** `🔴 příznak je zařazený jako OSOBNÍ (⛔ účet B ho nezdědí)`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `AccountSwitchCleanup.prefsOsobni` obsahuje `PrefKeys.vynuceneOdhlaseniAt`.

**Meze:** Samotný úklid se nespouští. Viz přijatá reference [`AccountSwitchCleanup`](../mobile/uklid-uctu.md#symbol-327889e982dbf565). Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-75e0892e3a058270"></a>
#### 12. Text oznámení obsahuje `NEBĚŽÍ` a `hypo`

**ID:** `SYMBOL-75e0892e3a058270` · **Volání:** ř. 194 · **Callback:** `194–198` · **Skupina:** [`main.@group:3`](#symbol-a43e323b881e66a0) · **Původní název:** `⭐ text notifikace říká, že alarmy NEBĚŽÍ`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `VynuceneOdhlaseni.spec.body` obsahuje `NEBĚŽÍ` a `hypo`.

**Meze:** Dva podřetězce. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-cf1dfd20b4439ac5"></a>
#### 13. Zdroj přihlašovací obrazovky obsahuje `VynuceneOdhlaseni.kdy`

**ID:** `SYMBOL-cf1dfd20b4439ac5` · **Volání:** ř. 200 · **Callback:** `200–207` · **Skupina:** [`main.@group:3`](#symbol-a43e323b881e66a0) · **Původní název:** `⭐ přihlašovací obrazovka ten příznak OPRAVDU čte`

**Příprava:** Text `lib/presentation/pages/auth/login_page.dart` z [`_precti`](#symbol-41df422b2a28a0c6).

**Požadovaný assert contract:** Text obsahuje `VynuceneOdhlaseni.kdy`.

**Meze:** Textová přítomnost; komentáře se neodstraňují a vykreslení se neověřuje. Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

<a id="symbol-8bf76f157c2c60ac"></a>
#### 14. Zdroj repozitáře přihlášení obsahuje volání `nastalo` i `vyreseno`

**ID:** `SYMBOL-8bf76f157c2c60ac` · **Volání:** ř. 209 · **Callback:** `209–213` · **Skupina:** [`main.@group:3`](#symbol-a43e323b881e66a0) · **Původní název:** `⭐ příznak maže JEN úspěšný login`

**Příprava:** Text `lib/data/repositories/auth_repository_impl.dart` z [`_precti`](#symbol-41df422b2a28a0c6).

**Požadovaný assert contract:** Text obsahuje `VynuceneOdhlaseni.nastalo` i `VynuceneOdhlaseni.vyreseno`.

**Meze:** Název tvrdí, že příznak maže jen úspěšný login; aserce kontrolují jen přítomnost obou zápisů v textu souboru. Viz přijatá reference [`AuthRepositoryImpl`](../mobile/prihlaseni.md#symbol-ad546b398f68c51d). Vazba: případ ověřuje hlášení a příznak vynuceného odhlášení nebo text zdroje; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-20d90859b8279ac6"></a>
#### `_Brana`

**ID:** `SYMBOL-20d90859b8279ac6` · **Umístění:** `33–56` · **Role:** třída na oko

Brána oznámení na oko implementující [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db): seznamy zobrazených a zrušených ID a přepínač `showSelze` pro simulaci chybějícího oprávnění. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-6557129aedcca543), [`main.@setUp:1`](#symbol-ceadde9d8c37625e).

<a id="symbol-3c2b12719f0022f5"></a>
#### `_Brana.show`

**ID:** `SYMBOL-3c2b12719f0022f5` · **Umístění:** `41–45` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-20d90859b8279ac6)

Při `showSelze` vyhodí `StateError`, jinak přidá ID do seznamu zobrazených.

<a id="symbol-4d41388778b58e01"></a>
#### `_Brana.scheduleExact`

**ID:** `SYMBOL-4d41388778b58e01` · **Umístění:** `47–49` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-20d90859b8279ac6)

Vrátí `true` a nic neplánuje.

<a id="symbol-84ca58bfe90ac2d7"></a>
#### `_Brana.cancel`

**ID:** `SYMBOL-84ca58bfe90ac2d7` · **Umístění:** `51–52` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-20d90859b8279ac6)

Přidá ID do seznamu zrušených.

<a id="symbol-ea6dc0036e7caa02"></a>
#### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-ea6dc0036e7caa02` · **Umístění:** `54–55` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-20d90859b8279ac6)

Vrátí prázdnou množinu.

<a id="symbol-6557129aedcca543"></a>
#### `main`

**ID:** `SYMBOL-6557129aedcca543` · **Umístění:** `58–215` · **Role:** registrační kořen

Registrační kořen: deklaruje předvolby a bránu a registruje `setUp` a tři skupiny se čtrnácti případy. Hlavičkový komentář souboru popisuje rozhodnutí majitele bez tichého opakovaného přihlášení; test ho zamyká jen textovou kontrolou případu 6.7.

<a id="symbol-ceadde9d8c37625e"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-ceadde9d8c37625e` · **Volání:** ř. 62 · **Umístění:** `62–66` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby, získá jejich instanci a založí novou [`_Brana`](#symbol-20d90859b8279ac6).

<a id="symbol-e39a652e8d707c49"></a>
#### `main.@group:1`

**ID:** `SYMBOL-e39a652e8d707c49` · **Volání:** ř. 68 · **Umístění:** `68–114` · **Role:** registrační kořen

Skupina `🔴 odhlášení se OZVE` registruje případy 6.1–6.4.

<a id="symbol-ca39ef41a8652e3a"></a>
#### `main.@group:2`

**ID:** `SYMBOL-ca39ef41a8652e3a` · **Volání:** ř. 116 · **Umístění:** `116–130` · **Role:** registrační kořen

Skupina `⭐ cesta zpátky` registruje případy 6.5 a 6.6.

<a id="symbol-a43e323b881e66a0"></a>
#### `main.@group:3`

**ID:** `SYMBOL-a43e323b881e66a0` · **Volání:** ř. 132 · **Umístění:** `132–214` · **Role:** registrační kořen

Skupina `🪤 pojistky proti tichému zrušení` registruje případy 6.7–6.14.

<a id="symbol-68153e8410eb2349"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-68153e8410eb2349` · **Umístění:** `217–232` · **Role:** pomocná definice

Vrátí text bez řádků, které po odsazení začínají `//` (tedy i `///`), a ostatní řádky ořízne od prvního `//`, i kdyby bylo uvnitř řetězce. Blokové komentáře neodstraňuje; docstring mluví jen o `///` a `//`. Podle výskytu jména ve zdroji ho používá 2 z 14 případů modulu (č. 7, 8).

<a id="symbol-41df422b2a28a0c6"></a>
#### `_precti`

**ID:** `SYMBOL-41df422b2a28a0c6` · **Umístění:** `234–239` · **Role:** pomocná definice

Otevře soubor s relativní cestou vůči pracovnímu adresáři, ověří `existsSync` (s důvodem s cestou) a vrátí celý text. Podle výskytu jména ve zdroji ho používá 3 z 14 případů modulu (č. 7, 13, 14).

## Modul 7: `siwc_id_token_2026_10_12_test.dart`

**Zdroj:** `mobile/test/core/ai/siwc/siwc_id_token_2026_10_12_test.dart`

Deset případů ověřuje [`SiwcIdTokenOverovac.overit`](../mobile/chatgpt-overeni.md#symbol-8785705f76136354) s falešnou JWKS z testového pomocníka a vlastními RSA klíči: platný token projde, devět variant se odmítne s chybou [`SiwcChyba`](../mobile/chatgpt-profil-a-stavy.md#symbol-92fecca4af014c07) a kódem důvodu. Hlavička souboru popisuje stav před vznikem ověřovače; jde o historickou poznámku.

### Dohledatelné test cases

<a id="symbol-8ca02bdcbbc25098"></a>
#### 1. Platný ID token projde a vrátí `sub`, e-mail, plán a příjemce

**ID:** `SYMBOL-8ca02bdcbbc25098` · **Volání:** ř. 37 · **Callback:** `37–44` · **Původní název:** `platny_token_projde_a_vrati_sub_email_plan_2026_10_12`

**Příprava:** Token podepsaný klíčem `klic` ([`RsaKlic.podepsat`](siwc-testovaci-pomocnik.md#symbol-71be8e9615721746)) s obsahem z [`obsahIdTokenu`](siwc-testovaci-pomocnik.md#symbol-3260c40f127aea53) pro `aud` a `nonce` testu.

**Požadovaný assert contract:** `overit` vrátí uživatele, jehož `sub` a e-mail se rovnají pevným syntetickým literálům testu (neopisují se), `plan` je `plus` a `aud` obsahuje ID klienta.

**Meze:** Viz přijatá reference [`SiwcIdTokenOverovac.overit`](../mobile/chatgpt-overeni.md#symbol-8785705f76136354). Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-ea1afff0e2c5415c"></a>
#### 2. Token podepsaný cizím klíčem se stejným `kid` se odmítne s kódem `podpis`

**ID:** `SYMBOL-ea1afff0e2c5415c` · **Volání:** ř. 46 · **Callback:** `46–52` · **Původní název:** `podpis_cizim_klicem_neprojde_2026_10_12`

**Příprava:** Token podepsaný klíčem `cizi`.

**Požadovaný assert contract:** `overit` skončí chybou podle [`_padaNa`](#symbol-43b51d3b3e161bd4) s kódem `podpis`.

**Meze:** Jeden cizí klíč. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-e2d5b9dff3657c36"></a>
#### 3. Změněný obsah po podpisu se odmítne s kódem `podpis`

**ID:** `SYMBOL-e2d5b9dff3657c36` · **Volání:** ř. 54 · **Callback:** `54–72` · **Původní název:** `zmeneny_obsah_po_podpisu_neprojde_2026_10_12`

**Příprava:** Platný token, ve kterém se prostřední část nahradí obsahem s jiným `sub` (kódováno [`b64u`](siwc-testovaci-pomocnik.md#symbol-6e5ba92c4baa4d26)).

**Požadovaný assert contract:** `overit` skončí chybou s kódem `podpis`.

**Meze:** Mění se jen `sub`. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-e7b9c43a388f29f6"></a>
#### 4. Hlavička `alg: none` se odmítne s kódem `alg`

**ID:** `SYMBOL-e7b9c43a388f29f6` · **Volání:** ř. 74 · **Callback:** `74–83` · **Původní název:** `alg_none_se_odmitne_2026_10_12`

**Příprava:** Hlavička `{"alg": "none"}`, platný obsah a prázdný podpis.

**Požadovaný assert contract:** `overit` skončí chybou s kódem `alg`.

**Meze:** Jedna hodnota `alg`. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-be228bdb0bdb0429"></a>
#### 5. Cizí příjemce `aud` se odmítne s kódem `aud`

**ID:** `SYMBOL-be228bdb0bdb0429` · **Volání:** ř. 85 · **Callback:** `85–91` · **Původní název:** `spatny_prijemce_aud_neprojde_2026_10_12`

**Příprava:** Token s jiným `aud`, než je ID klienta.

**Požadovaný assert contract:** `overit` skončí chybou s kódem `aud`.

**Meze:** Jedna cizí hodnota. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-378681a17c606323"></a>
#### 6. Token prošlý před dvěma minutami se odmítne s kódem `exp`

**ID:** `SYMBOL-378681a17c606323` · **Volání:** ř. 93 · **Callback:** `93–105` · **Původní název:** `prosly_token_neprojde_ani_s_toleranci_60_s_2026_10_12`

**Příprava:** Token s `exp` dvě minuty před `DateTime.now()`.

**Požadovaný assert contract:** `overit` skončí chybou s kódem `exp`.

**Meze:** Toleranci 60 s uvádí jen název; hranice tolerance se neověřuje. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-5a7f04500e9accb3"></a>
#### 7. Cizí `nonce` se odmítne s kódem `nonce`

**ID:** `SYMBOL-5a7f04500e9accb3` · **Volání:** ř. 107 · **Callback:** `107–113` · **Původní název:** `spatny_nonce_neprojde_2026_10_12`

**Příprava:** Token s jiným `nonce`, než očekává volání.

**Požadovaný assert contract:** `overit` skončí chybou s kódem `nonce`.

**Meze:** Jedna hodnota. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-08786e2fabd155e8"></a>
#### 8. Cizí vydavatel `iss` se odmítne s kódem `iss`

**ID:** `SYMBOL-08786e2fabd155e8` · **Volání:** ř. 115 · **Callback:** `115–123` · **Původní název:** `spatny_vydavatel_iss_neprojde_2026_10_12`

**Příprava:** Token s cizí adresou `iss`.

**Požadovaný assert contract:** `overit` skončí chybou s kódem `iss`.

**Meze:** Jedna hodnota. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-fe87e5d904d57cd1"></a>
#### 9. Neznámé `kid` vyvolá jedno nové stažení JWKS a chybu `kid`

**ID:** `SYMBOL-fe87e5d904d57cd1` · **Volání:** ř. 125 · **Callback:** `125–142` · **Původní název:** `neznamy_kid_stahne_jwks_jen_jednou_znovu_2026_10_12`

**Příprava:** Dvě ověření platného tokenu a pak token s hlavičkou s neznámým `kid`.

**Požadovaný assert contract:** Po prvním i druhém ověření je [`FalesnaOpenAi.pocetJwks`](siwc-testovaci-pomocnik.md#symbol-eced0f39135dadf7) 1; ověření tokenu s neznámým `kid` skončí chybou s kódem `kid` a počet stažení je 2.

**Meze:** Počítá stažení falešné JWKS, ne síť. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

<a id="symbol-16234daaf8e8fa57"></a>
#### 10. Text, který není token, se odmítne s kódem `format`

**ID:** `SYMBOL-16234daaf8e8fa57` · **Volání:** ř. 144 · **Callback:** `144–149` · **Původní název:** `nesmysl_misto_tokenu_je_chyba_formatu_2026_10_12`

**Příprava:** Krátký syntetický text místo tokenu (neopisuje se).

**Požadovaný assert contract:** `overit` skončí chybou s kódem `format`.

**Meze:** Jedna hodnota. Vazba: případ ověřuje kryptografické a obsahové ověření ID tokenu; nejde o výpočet nad zdravotními daty.

### Vlastní pomocné definice a registrace

<a id="symbol-43b51d3b3e161bd4"></a>
#### `_padaNa`

**ID:** `SYMBOL-43b51d3b3e161bd4` · **Umístění:** `15–19` · **Role:** pomocná definice

Vrátí matcher `throwsA` pro [`SiwcChyba`](../mobile/chatgpt-profil-a-stavy.md#symbol-92fecca4af014c07) s důvodem `SiwcDuvod.neplatnyIdToken` a předaným kódem; obě vlastnosti čtou dvě vnořené closure `having`. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 2, 3, 4, 5, 6, 7, 8, 9, 10).

<a id="symbol-dcae1c1e41a4888c"></a>
#### `main`

**ID:** `SYMBOL-dcae1c1e41a4888c` · **Umístění:** `21–150` · **Role:** registrační kořen

Registrační kořen: deklaruje dva RSA klíče, falešného poskytovatele a ověřovač a registruje `setUpAll`, `setUp` a deset případů bez skupiny.

<a id="symbol-9f20e9db28bb9b07"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-9f20e9db28bb9b07` · **Volání:** ř. 27 · **Umístění:** `27–30` · **Role:** registrační kořen

Jednou pro soubor vytvoří klíč `klic` a klíč `cizi` se stejným `kid`, ale jinou hodnotou ([`RsaKlic.novy`](siwc-testovaci-pomocnik.md#symbol-921156d7ef9b3f5d)).

<a id="symbol-9edb45a1ef8609d4"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-9edb45a1ef8609d4` · **Volání:** ř. 32 · **Umístění:** `32–35` · **Role:** registrační kořen

Před každým případem založí [`FalesnaOpenAi`](siwc-testovaci-pomocnik.md#symbol-feaece275c3ab638) s klíčem `klic` a [`SiwcIdTokenOverovac`](../mobile/chatgpt-overeni.md#symbol-0987ea3869a114f6) nad [`SiwcJwks`](../mobile/chatgpt-overeni.md#symbol-affd018df40d1807) s klientem z [`FalesnaOpenAi.klient`](siwc-testovaci-pomocnik.md#symbol-273bb212d14ee77d); počet stažení JWKS tak začíná znovu.

## Modul 8: `background_auth_night_test.dart`

**Zdroj:** `mobile/test/core/services/background_auth_night_test.dart`

Dvanáct případů ve třech skupinách ověřuje statické funkce `BackgroundCgmService` pro noc bez použitelného backend tokenu: klasifikaci chybějícího tokenu, nasazení pojistky mrtvého muže až při dodání dat a texty oznámení. Předvolby jsou mockované a brána oznámení je atrapa [`_FakeGateway`](#symbol-0fedf3d8a7545453). Smyčka na pozadí ani načítání dat se nespouští.

### Dohledatelné test cases

<a id="symbol-88e2d3d4f7b313d7"></a>
#### 1. Čitelné úložiště bez tokenu má kód `no_backend_token` a nepočítá se jako chyba

**ID:** `SYMBOL-88e2d3d4f7b313d7` · **Volání:** ř. 36 · **Callback:** `37–43` · **Skupina:** [`main.@group:1`](#symbol-6e425d32c4434dab) · **Původní název:** `odhlášený uživatel = konfigurační stav (nezvyšuje počítadlo chyb)`

**Příprava:** Bez přípravy kromě `setUp`.

**Požadovaný assert contract:** `classifyMissingBackendToken(secureReadFailed: false)` vrátí kód `no_backend_token` a `countAsFailure` `false`.

**Meze:** Viz přijatá reference [`BackgroundCgmService.classifyMissingBackendToken`](../mobile/cgm-pristup-a-llu.md#symbol-e4cd40dc516f91d3). Vazba: případ ověřuje kód klasifikace chybějícího tokenu; prahy alarmu se nevyhodnocují.

<a id="symbol-5bd7fee7d795df1b"></a>
#### 2. Nečitelné úložiště má kód `secure_storage_unreadable` a počítá se jako chyba

**ID:** `SYMBOL-5bd7fee7d795df1b` · **Volání:** ř. 45 · **Callback:** `49–60` · **Skupina:** [`main.@group:1`](#symbol-6e425d32c4434dab) · **Původní název:** `⛔ nečitelné úložiště = PORUCHA, ne konfigurace (tohle je ten reálný noční scénář: access i refresh token leží v TÉMŽE úložišti, takže když je nečitelné, je nečitelné obojí)`

**Příprava:** Bez přípravy kromě `setUp`.

**Požadovaný assert contract:** `classifyMissingBackendToken(secureReadFailed: true)` vrátí kód `secure_storage_unreadable` a `countAsFailure` `true`.

**Meze:** Že se chyba počítá do `bg_consecutive_failures`, uvádí jen text důvodu aserce. Vazba: případ ověřuje kód klasifikace chybějícího tokenu; prahy alarmu se nevyhodnocují.

<a id="symbol-31b0367a5944a47e"></a>
#### 3. Oba stavy chybějícího tokenu mají různý kód

**ID:** `SYMBOL-31b0367a5944a47e` · **Volání:** ř. 62 · **Callback:** `62–70` · **Skupina:** [`main.@group:1`](#symbol-6e425d32c4434dab) · **Původní název:** `oba stavy jsou ROZLIŠITELNÉ (dřív obojí = "no_backend_token")`

**Příprava:** Dvě klasifikace s `secureReadFailed` `false` a `true`.

**Požadovaný assert contract:** Kódy se liší.

**Meze:** Jen nerovnost kódů. Vazba: případ ověřuje kód klasifikace chybějícího tokenu; prahy alarmu se nevyhodnocují.

<a id="symbol-20dd18e3f88ea817"></a>
#### 4. Cyklus bez dat pojistku mrtvého muže nenasadí

**ID:** `SYMBOL-20dd18e3f88ea817` · **Volání:** ř. 74 · **Callback:** `75–96` · **Skupina:** [`main.@group:2`](#symbol-c45c45dae78bc996) · **Původní název:** `⛔ REGRESE: cyklus BEZ dat pojistku NEODSOUVÁ (jinak mlčí navěky)`

**Příprava:** Předvolba `bgcgm_enabled` `true`, brána [`_FakeGateway`](#symbol-0fedf3d8a7545453), prázdný seznam měření, čas `t0` (30. 8. 2026 2:15).

**Požadovaný assert contract:** Po `armWatchdogOnDelivery` je počet plánování 0 a `BackgroundMonitorWatchdog.armedFor(prefs)` je `null`.

**Meze:** Volá se jen nasazení pojistky, ne cyklus smyčky. Viz přijaté reference [`BackgroundCgmService.armWatchdogOnDelivery`](../mobile/monitor-watchdog.md#symbol-a693a1d622c668cd) a [`BackgroundMonitorWatchdog.armedFor`](../mobile/monitor-watchdog.md#symbol-6c4abbbe8dee8589). Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md).

<a id="symbol-5db769155a77750e"></a>
#### 5. Cyklus s daty pojistku nasadí na `t0` plus timeout

**ID:** `SYMBOL-5db769155a77750e` · **Volání:** ř. 98 · **Callback:** `99–116` · **Skupina:** [`main.@group:2`](#symbol-c45c45dae78bc996) · **Původní název:** `cyklus S daty pojistku odsune (zdravý stav = žádný poplach)`

**Příprava:** Předvolba `bgcgm_enabled` `true`, brána [`_FakeGateway`](#symbol-0fedf3d8a7545453), jedno měření z konstanty `_readings` (3,4 mmol/l, `dexcom_share`), čas `t0`.

**Požadovaný assert contract:** Počet plánování je 1 a `armedFor(prefs)` je `t0 + BackgroundMonitorWatchdog.timeout`.

**Meze:** Hodnota 3,4 mmol/l je jen dodaný bod; práh se nevyhodnocuje. Hodnota timeoutu se zde nečetla; viz přijatá reference [`BackgroundMonitorWatchdog`](../mobile/monitor-watchdog.md#symbol-4b36828bc3f17172). Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md).

<a id="symbol-ee6a9c2769b1461a"></a>
#### 6. Vypnutý monitoring pojistku nenasadí

**ID:** `SYMBOL-ee6a9c2769b1461a` · **Volání:** ř. 118 · **Callback:** `119–132` · **Skupina:** [`main.@group:2`](#symbol-c45c45dae78bc996) · **Původní název:** `monitoring vypnutý uživatelem → nenasazovat (žádný planý poplach)`

**Příprava:** Předvolba `bgcgm_enabled` `false`, jedno měření, brána [`_FakeGateway`](#symbol-0fedf3d8a7545453).

**Požadovaný assert contract:** Počet plánování je 0.

**Meze:** Značka `armedFor` se v tomto případě nekontroluje. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md).

<a id="symbol-bc3dcf87a72bb0e5"></a>
#### 7. Selhání plánovače nevyhodí výjimku a značku nezapíše

**ID:** `SYMBOL-bc3dcf87a72bb0e5` · **Volání:** ř. 134 · **Callback:** `134–146` · **Skupina:** [`main.@group:2`](#symbol-c45c45dae78bc996) · **Původní název:** `selhání plánovače nesmí shodit smyčku, kterou hlídá`

**Příprava:** Brána [`_FakeGateway`](#symbol-0fedf3d8a7545453) s `throwOnSchedule: true`, monitoring zapnutý, jedno měření.

**Požadovaný assert contract:** `armWatchdogOnDelivery` doběhne bez výjimky a `armedFor(prefs)` je `null`.

**Meze:** Simulované selhání. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md).

<a id="symbol-c9b59bb3f4b57700"></a>
#### 8. Oznámení pro nečitelné úložiště obsahuje `NEFUNGUJÍ` a titulek bez `Senzor není připojený`

**ID:** `SYMBOL-c9b59bb3f4b57700` · **Volání:** ř. 150 · **Callback:** `151–166` · **Skupina:** [`main.@group:3`](#symbol-6d64ab4a98203279) · **Původní název:** `nečitelné úložiště → vlastní hláška, která říká, že alarmy neběží`

**Příprava:** `cgmDisconnectNotice` s `tokenUnavailableAt` 1 a kódem `secure_storage_unreadable`, ostatní příznaky `null`.

**Požadovaný assert contract:** Tělo obsahuje `NEFUNGUJÍ` a `zabezpečené přihlášení`; titulek neobsahuje `Senzor není připojený`.

**Meze:** Podřetězce textu. Viz přijatá reference [`BackgroundCgmService.cgmDisconnectNotice`](../mobile/cgm-pruh-a-oznameni.md#symbol-34eddbeb3fb1abb9). Vazba: případ ověřuje texty oznámení; prahy alarmu se nevyhodnocují.

<a id="symbol-a2cb9043b41a0a52"></a>
#### 9. Oznámení pro odhlášeného uživatele zmíní přihlášení

**ID:** `SYMBOL-a2cb9043b41a0a52` · **Volání:** ř. 168 · **Callback:** `168–177` · **Skupina:** [`main.@group:3`](#symbol-6d64ab4a98203279) · **Původní název:** `odhlášen (čitelné úložiště, jen tam nic není) → jiná hláška`

**Příprava:** `cgmDisconnectNotice` s `tokenUnavailableAt` 1 a kódem `no_backend_token`.

**Požadovaný assert contract:** Tělo obsahuje `NEFUNGUJÍ` a `přihlášen`.

**Meze:** Podřetězce textu. Vazba: případ ověřuje texty oznámení; prahy alarmu se nevyhodnocují.

<a id="symbol-ceb2e967f41fd45a"></a>
#### 10. Příznak tokenu má přednost před resetem úložiště a selháním přihlášení

**ID:** `SYMBOL-ceb2e967f41fd45a` · **Volání:** ř. 179 · **Callback:** `180–188` · **Skupina:** [`main.@group:3`](#symbol-6d64ab4a98203279) · **Původní název:** `token má PŘEDNOST před ostatními příznaky (je přísně horší stav)`

**Příprava:** Všechny tři příznaky 1 a kód `secure_storage_unreadable`.

**Požadovaný assert contract:** Titulek je přesně `Alarmy se nevyhodnocují — otevřete GlucoBite`.

**Meze:** Jedna kombinace. Vazba: případ ověřuje texty oznámení; prahy alarmu se nevyhodnocují.

<a id="symbol-f3564ec35dec7e89"></a>
#### 11. Bez příznaku tokenu zůstávají tři původní texty těla

**ID:** `SYMBOL-f3564ec35dec7e89` · **Volání:** ř. 190 · **Callback:** `190–218` · **Skupina:** [`main.@group:3`](#symbol-6d64ab4a98203279) · **Původní název:** `bez tokenového příznaku zůstávají původní hlášky beze změny`

**Příprava:** Tři volání bez `tokenUnavailableAt`: jen `resetAt`, jen `loginFailedAt`, žádný příznak.

**Požadovaný assert contract:** Těla obsahují postupně `Zabezpečené úložiště bylo resetováno`, `Dexcom` a `Není přihlášený žádný senzor`.

**Meze:** „Beze změny“ znamená jen tyto podřetězce. Vazba: případ ověřuje texty oznámení; prahy alarmu se nevyhodnocují.

<a id="symbol-8281dea7ddecc2c1"></a>
#### 12. Žádná ze šesti kombinací kódu a příznaku tokenu nemá prázdný titulek ani tělo

**ID:** `SYMBOL-8281dea7ddecc2c1` · **Volání:** ř. 220 · **Callback:** `220–237` · **Skupina:** [`main.@group:3`](#symbol-6d64ab4a98203279) · **Původní název:** `žádná varianta nesmí být prázdná (tichá notifikace = ticho)`

**Příprava:** Smyčka přes tři kódy (`null`, `no_backend_token`, `secure_storage_unreadable`) a dvě hodnoty `tokenUnavailableAt` (`null`, 1).

**Požadovaný assert contract:** U všech šesti kombinací jsou oříznutý titulek i tělo neprázdné.

**Meze:** Ostatní příznaky jsou vždy `null`. Vazba: případ ověřuje texty oznámení; prahy alarmu se nevyhodnocují.

### Vlastní pomocné definice a registrace

<a id="symbol-f3787ff9078106c1"></a>
#### `main`

**ID:** `SYMBOL-f3787ff9078106c1` · **Umístění:** `8–239` · **Role:** registrační kořen

Registrační kořen s doc komentářem o noční cestě (ř. 8–24): inicializuje testovací vazbu Flutteru, registruje `setUp`, definuje čas `t0` (30. 8. 2026 2:15) a registruje tři skupiny s dvanácti případy. Komentář tvrdí, že testy hlídají opačné chování u tří popsaných mechanismů; žádný případ ale nevolá načítání dat ani vyhodnocení prahů, které popisuje první mechanismus. Platí kód (FIND-D3-1431).

<a id="symbol-6d6265f89d389e11"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-6d6265f89d389e11` · **Volání:** ř. 28 · **Umístění:** `28–31` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a zavolá `SharedPreferences.resetStatic()`.

<a id="symbol-6e425d32c4434dab"></a>
#### `main.@group:1`

**ID:** `SYMBOL-6e425d32c4434dab` · **Volání:** ř. 35 · **Umístění:** `35–71` · **Role:** registrační kořen

Skupina `klasifikace „nemám použitelný backend token"` registruje případy 8.1–8.3.

<a id="symbol-c45c45dae78bc996"></a>
#### `main.@group:2`

**ID:** `SYMBOL-c45c45dae78bc996` · **Volání:** ř. 73 · **Umístění:** `73–147` · **Role:** registrační kořen

Skupina `pojistka mrtvého muže se nasazuje AŽ PŘI DODÁNÍ dat` registruje případy 8.4–8.7.

<a id="symbol-6d64ab4a98203279"></a>
#### `main.@group:3`

**ID:** `SYMBOL-6d64ab4a98203279` · **Volání:** ř. 149 · **Umístění:** `149–238` · **Role:** registrační kořen

Skupina `uživatel se to MUSÍ mít šanci dozvědět (text notifikace)` registruje případy 8.8–8.12.

<a id="symbol-0fedf3d8a7545453"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-0fedf3d8a7545453` · **Umístění:** `250–279` · **Role:** třída na oko

Brána oznámení na oko implementující [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db): počítá plánování, pamatuje si naplánované časy a zobrazená ID a podle `throwOnSchedule` umí selhat. Podle výskytu jména ve zdroji ho používá 4 z 12 případů modulu (č. 4, 5, 6, 7).

<a id="symbol-6dd0e42da1eac011"></a>
#### `_FakeGateway.new`

**ID:** `SYMBOL-6dd0e42da1eac011` · **Umístění:** `251` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-0fedf3d8a7545453)

Konstruktor s pojmenovaným `throwOnSchedule` (výchozí `false`).

<a id="symbol-93288ce77c34ef76"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-93288ce77c34ef76` · **Umístění:** `259–260` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-0fedf3d8a7545453)

Přidá ID do seznamu zobrazených.

<a id="symbol-3e68f50999d49af9"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-3e68f50999d49af9` · **Umístění:** `262–272` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-0fedf3d8a7545453)

Při `throwOnSchedule` vyhodí `StateError`; jinak zvýší počet plánování, uloží čas pod ID a vrátí `true`.

<a id="symbol-8e372a3a2e7fa781"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-8e372a3a2e7fa781` · **Umístění:** `274–275` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-0fedf3d8a7545453)

Odebere ID z naplánovaných.

<a id="symbol-a15f457d67cf476c"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-a15f457d67cf476c` · **Umístění:** `277–278` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-0fedf3d8a7545453)

Vrátí množinu naplánovaných ID.

## Dohledatelnost vnořených funkcí

Vnořené lambdy a closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Ordinál `lambda#N` (Python) nebo `@štítek:N` (Dart; štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované vnořené funkce a třídy jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-65c87b5a63316d79"></a>`SYMBOL-65c87b5a63316d79` · 81 | `test_archivni_dokument_neobsahuje_heslo.lambda#1`, přesunuto mimo veřejný kód | [případ 4.2 `test_archivni_dokument_neobsahuje_heslo`](#symbol-996029e67289ced6) | Patří ke kontrole, která je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. |
| <a id="symbol-e6cf095dd43416e3"></a>`SYMBOL-e6cf095dd43416e3` · 108 | `main.@setUp:1.@when:1`, stub `when` | [registrace `main.@setUp:1`](#symbol-dae1a9f605906d12) | Zachytí volání `clearAll` atrapy úložiště. |
| <a id="symbol-6db46cee9fd94d74"></a>`SYMBOL-6db46cee9fd94d74` · 108 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dae1a9f605906d12) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-b975234afa77699f"></a>`SYMBOL-b975234afa77699f` · 109 | `main.@setUp:1.@when:2`, stub `when` | [registrace `main.@setUp:1`](#symbol-dae1a9f605906d12) | Zachytí volání `deleteAll` atrapy cookie jaru. |
| <a id="symbol-9510918ccca458d1"></a>`SYMBOL-9510918ccca458d1` · 109 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dae1a9f605906d12) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-9b1849da4d4aa7eb"></a>`SYMBOL-9b1849da4d4aa7eb` · 110 | `main.@setUp:1.@when:3`, stub `when` | [registrace `main.@setUp:1`](#symbol-dae1a9f605906d12) | Zachytí volání `getAccessToken`. |
| <a id="symbol-5d58d41f8fc7dff2"></a>`SYMBOL-5d58d41f8fc7dff2` · 110 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dae1a9f605906d12) | Asynchronně vrátí syntetický access token (neopisuje se). |
| <a id="symbol-5b47cd6ba3095d08"></a>`SYMBOL-5b47cd6ba3095d08` · 111 | `main.@setUp:1.@when:4`, stub `when` | [registrace `main.@setUp:1`](#symbol-dae1a9f605906d12) | Zachytí volání `logout` API se syntetickým tokenem. |
| <a id="symbol-7c6e29df550d5fb5"></a>`SYMBOL-7c6e29df550d5fb5` · 111 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dae1a9f605906d12) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-5430529d88454f5e"></a>`SYMBOL-5430529d88454f5e` · 125 | `main.@group:1.@test:1.@verify:1`, ověření `verify` | [případ 5.1 `main.@group:1.@test:1`](#symbol-5ba0e47b6be8d7be) | Volání `clearAll` úložiště (počet 1). |
| <a id="symbol-e4ff8cfcc9c0b112"></a>`SYMBOL-e4ff8cfcc9c0b112` · 126 | `main.@group:1.@test:1.@verify:2`, ověření `verify` | [případ 5.1 `main.@group:1.@test:1`](#symbol-5ba0e47b6be8d7be) | Volání `deleteAll` cookie jaru (počet 1). |
| <a id="symbol-38cea9a8e76eaab5"></a>`SYMBOL-38cea9a8e76eaab5` · 136 | `main.@group:1.@test:2.@verify:1`, ověření `verify` | [případ 5.2 `main.@group:1.@test:2`](#symbol-ad93ffa8d07f0247) | Volání `clearAll` úložiště (počet 1). |
| <a id="symbol-5cc4b6f0dedfa61f"></a>`SYMBOL-5cc4b6f0dedfa61f` · 146 | `main.@group:1.@test:3.@verify:1`, ověření `verify` | [případ 5.3 `main.@group:1.@test:3`](#symbol-1ac8d8ba42ed8458) | Volání `clearAll` úložiště (počet 1). |
| <a id="symbol-62841fc8c86282bf"></a>`SYMBOL-62841fc8c86282bf` · 156 | `main.@group:2.@test:1.@when:1`, stub `when` | [případ 5.4 `main.@group:2.@test:1`](#symbol-99793260c5e1ce0a) | Zachytí `login` API se syntetickým e-mailem a heslem (neopisují se). |
| <a id="symbol-b5fb81a709d2643e"></a>`SYMBOL-b5fb81a709d2643e` · 157 | `main.@group:2.@test:1.@thenAnswer:1`, odpověď `thenAnswer` | [případ 5.4 `main.@group:2.@test:1`](#symbol-99793260c5e1ce0a) | Asynchronně vrátí JWT účtu se `sub` 2. |
| <a id="symbol-08c283f00144023b"></a>`SYMBOL-08c283f00144023b` · 158 | `main.@group:2.@test:1.@when:2`, stub `when` | [případ 5.4 `main.@group:2.@test:1`](#symbol-99793260c5e1ce0a) | Zachytí `saveAccessToken` s tímto JWT. |
| <a id="symbol-aef2a585820010e0"></a>`SYMBOL-aef2a585820010e0` · 158 | `main.@group:2.@test:1.@thenAnswer:2`, odpověď `thenAnswer` | [případ 5.4 `main.@group:2.@test:1`](#symbol-99793260c5e1ce0a) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-c222efd448d5a47e"></a>`SYMBOL-c222efd448d5a47e` · 164 | `main.@group:2.@test:1.@verify:1`, ověření `verify` | [případ 5.4 `main.@group:2.@test:1`](#symbol-99793260c5e1ce0a) | Volání `saveAccessToken` s tímto JWT (počet 1). |
| <a id="symbol-8c64bcfc0c767efa"></a>`SYMBOL-8c64bcfc0c767efa` · 175 | `main.@group:2.@test:2.@when:1`, stub `when` | [případ 5.5 `main.@group:2.@test:2`](#symbol-0cecbcda817c977d) | Zachytí `login` API se syntetickými údaji. |
| <a id="symbol-12873576147e9714"></a>`SYMBOL-12873576147e9714` · 176 | `main.@group:2.@test:2.@thenAnswer:1`, odpověď `thenAnswer` | [případ 5.5 `main.@group:2.@test:2`](#symbol-0cecbcda817c977d) | Asynchronně vrátí JWT účtu se `sub` 1. |
| <a id="symbol-cda1d4e9152f2d39"></a>`SYMBOL-cda1d4e9152f2d39` · 177 | `main.@group:2.@test:2.@when:2`, stub `when` | [případ 5.5 `main.@group:2.@test:2`](#symbol-0cecbcda817c977d) | Zachytí `saveAccessToken` s tímto JWT. |
| <a id="symbol-63b226628e391a3e"></a>`SYMBOL-63b226628e391a3e` · 177 | `main.@group:2.@test:2.@thenAnswer:2`, odpověď `thenAnswer` | [případ 5.5 `main.@group:2.@test:2`](#symbol-0cecbcda817c977d) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-942f0ab0707f2b11"></a>`SYMBOL-942f0ab0707f2b11` · 197 | `main.@group:2.@test:3.@when:1`, stub `when` | [případ 5.6 `main.@group:2.@test:3`](#symbol-510ed71fc12bf00f) | Zachytí `login` API se syntetickými údaji. |
| <a id="symbol-fd7c50ea8917051d"></a>`SYMBOL-fd7c50ea8917051d` · 198 | `main.@group:2.@test:3.@thenAnswer:1`, odpověď `thenAnswer` | [případ 5.6 `main.@group:2.@test:3`](#symbol-510ed71fc12bf00f) | Asynchronně vrátí JWT účtu se `sub` 1. |
| <a id="symbol-ace74e6eff99ee0b"></a>`SYMBOL-ace74e6eff99ee0b` · 199 | `main.@group:2.@test:3.@when:2`, stub `when` | [případ 5.6 `main.@group:2.@test:3`](#symbol-510ed71fc12bf00f) | Zachytí `saveAccessToken` s tímto JWT. |
| <a id="symbol-e341bb46b072bb53"></a>`SYMBOL-e341bb46b072bb53` · 199 | `main.@group:2.@test:3.@thenAnswer:2`, odpověď `thenAnswer` | [případ 5.6 `main.@group:2.@test:3`](#symbol-510ed71fc12bf00f) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-990cff9e9b83b0b5"></a>`SYMBOL-990cff9e9b83b0b5` · 17 | `_padaNa.@having:1`, projekce `having` | [helper `_padaNa`](#symbol-43b51d3b3e161bd4) | Vrátí `duvod` chyby (očekává se `SiwcDuvod.neplatnyIdToken`). |
| <a id="symbol-f9c5ad51cdfa1b6e"></a>`SYMBOL-f9c5ad51cdfa1b6e` · 18 | `_padaNa.@having:2`, projekce `having` | [helper `_padaNa`](#symbol-43b51d3b3e161bd4) | Vrátí `kod` chyby (očekává se předaný kód). |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“, „JEN“, „hned“ nebo „přežije restart“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností nebo nepřítomností zápisu ve zdrojovém souboru, ne jeho během; meze to uvádějí. Docstringy a komentáře o incidentech, rozhodnutích majitele a stavu před opravou („Dnes spadne“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `472c9978d` a u všech osmi souborů se shodují se zmrazeným pinem. Přiřazení všech 212 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest ani flutter test, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, zařízení, fixture `backend/tests/conftest.py`, archivní dokumenty v `docs/archive-context`, soubor `.gitignore`, migraci 0080, pomocníka `siwc_pomocnik.dart` mimo jeho přijatou referenci ani proměnné prostředí. Produkční moduly routerů, služeb, repozitářů a mobilních služeb a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
