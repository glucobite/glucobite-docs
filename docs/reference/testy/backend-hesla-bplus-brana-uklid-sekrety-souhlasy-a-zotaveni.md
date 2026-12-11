# Testy backendu: hesla, B+ nanečisto, brána sady, úklid, sekrety, conftest, souhlasy a zotavení

**Vlastník oblasti:** vývoj / testy serveru: hashování hesel mimo smyčku událostí, B+ nanečisto, brána na celou sadu, úklid dat, slabé sekrety konfigurace, pojistky `conftest.py`, souhlasy, souhlas s diagnostikou a doba zotavení v reportu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_d1_1_zotaveni_jedna_definice_2026_10_03.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_bcrypt_offload_2026_07.py` | `9443f0a34e2d11a45176af0bae3a0d66dc06dd88d8fd362f4ed57ce9cab9fb35` | 126 |
| `backend/tests/test_bplus_nanecisto_2026_10_02.py` | `619bc4c60d4f6a440f26152bb012e9cc7bd299b2cd5c6ef059241094c924a13c` | 300 |
| `backend/tests/test_brana_cela_sada_2026_09_22.py` | `7b2f033e6fa08f52f19605108fbcc8a0e5e1c98ba7259597b42cffee095cea81` | 241 |
| `backend/tests/test_cleanup.py` | `f63058e3d0b026024e01391c293185655574d7f3ed8f87de00412b692fbe682a` | 233 |
| `backend/tests/test_config_secrets.py` | `aef5af11dd51d93f3fd44395cc1f875d76460b694689554534517ec045d126ff` | 168 |
| `backend/tests/test_conftest_hermeticky_jwt_2026_09_21.py` | `1ab3fa082e4c0383419c826b65b98721fc984bf568d98fab0ce00e10a5ac22c8` | 51 |
| `backend/tests/test_conftest_jen_test_db_2026_09_28.py` | `bf15f5f8563afb51001b5b4b2077cb030c2f08c94f39fb6b37b86c0235e925a4` | 83 |
| `backend/tests/test_consent_acceptance.py` | `ab694540b5dc64a093de15633a154ceb3b03e16a805545e7c2ba10c2ee56ad73` | 430 |
| `backend/tests/test_consent_analytics_diagnostics_2026_08.py` | `8cacf5f09ef2398345ebfafdae08c3a3432308fd9859852d12f620b676e81ba8` | 660 |
| `backend/tests/test_d1_1_zotaveni_jedna_definice_2026_10_03.py` | `75adb34e9dd7828b1c72709b32f483e23a65e4578efd933dee814e892b6e077f` | 260 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Bezpečnost](../backend/bezpecnost-zaklad.md) · [Rozpad historie](../backend/rozpad-historie.md) · [Plná brána](../../provoz/plna-brana.md) · [Úklid dat](../backend/uklid-dat.md) · [Životní cyklus](../backend/zivotni-cyklus.md) · [Souhlasy: brány](../backend/souhlasy-brany.md) · [Souhlasy: služba](../backend/souhlasy-sluzba.md) · [Epizody a zotavení](../backend/report-epizody-zotaveni-frekvence.md)

Deset serverových testových modulů hlídá hashování hesel bcryptem mimo smyčku událostí, výpočet B+ nanečisto vedle nezměněného návrhu dávky, textové pojistky skriptů brány na celou sadu a deploye, úklid měkce smazaných jídel a prošlých tokenů, odmítnutí slabých sekretů v konfiguraci, dvě pojistky `conftest.py` (tajemství pro podpis tokenů a jen testovací databáze), akceptační testy souhlasů, souhlas s diagnostikou chyb a jednu definici doby zotavení v reportu. Dávka je zařadila do domény backendu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy konkrétně dokládají

Žádný z testů nedokládá bezpečnost, ochranu soukromí ani správnost výpočtu obecně. Konkrétní aserce s tímto významem, často nad atrapami nebo jen nad textem skriptu či zdroje:

- [Modul 1, případ 2](#symbol-10d3a162229c2c9d): hash hesla má prefix bcrypt s 12 koly a kontext má jediné schéma.
- [Modul 1, případ 4](#symbol-8237e1c79807e54c): souběžně běží nejvýš tolik ověření hesla, kolik dovolí strop modulu; hodnota stropu se nečetla.
- [Modul 2, případ 6](#symbol-725abd3dde52ea1c): návrh dávky a celá odpověď jsou s výpočtem B+ nanečisto i bez něj stejné; B+ se jen uloží.
- [Modul 2, případ 8](#symbol-483436342cdb33a2): chyba ve výpočtu B+ návrh neshodí.
- [Modul 3, případ 2](#symbol-5119ac1d3b569d53): skript plné brány volá pytest nad celým adresářem `tests` (textová kontrola skriptu).
- [Modul 3, případ 9](#symbol-3c8c32ab3d65b303): ověření pojistky proti odchozí poště stojí ve skriptu před voláním pytest (poloha v textu).
- [Modul 4, případ 1](#symbol-10bbc903dc5d2461): úklid smaže měkce smazané jídlo starší 90 dní a nesmazané ponechá.
- [Modul 5, případ 1](#symbol-bfe726cb416f08d5): v produkci validace nastavení odmítne slabý JWT klíč.
- [Modul 5, případ 16](#symbol-6865ba9e8b917105): varování o slabých sekretech neobsahuje hodnotu klíče.
- [Modul 7, případ 1](#symbol-b247f16687eff6e5): sběr testů s netestovacím jménem DB skončí chybou bez hesla ve výstupu (podproces).
- [Modul 8, případ 5](#symbol-ad8ec1251cf7b062): účet bez souhlasu `model_training` není ve výběru trénovacích dat.
- [Modul 8, případ 14](#symbol-8f61d503fc68345a): odvolání souhlasu smaže evidovanou kopii datasetu a subjekt v novém datasetu není.
- [Modul 9, případ 6](#symbol-b7b039b21cd12317): bez souhlasu brána diagnostiky vrátí 403 (služba souhlasů je atrapa).
- [Modul 9, případ 13](#symbol-d33db185528f4584): odvolání souhlasu diagnostiky zavolá výmaz (atrapa) v jednom commitu.
- [Modul 10, případ 5](#symbol-235dba37d6b2591b): report ukáže 50 min zotavení bez červené barvy a bez hodnoticí věty.

Testovací hesla, klíče, tokeny, e-maily atrap a připojovací řetězce se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

V souborech je 228 evidovaných identit: 115 terminálních test cases, 103 vlastních pomocných definic (funkce, fixture, třídy, jejich metody a pojmenované vnořené funkce a třídy) a 10 registračních kořenů (každý modul jako celek). Každá identita má níže vlastní kotvu a vlastní popis. Jedna zmrazená identita na revizi `472c9978d` neexistuje (modul 5) a dva současné případy jsou mimo zmrazený inventář (moduly 3 a 5); ty mají vlastní kotvu, ale nejsou klíči C1.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, sacharidy v gramech a čas v sekundách, minutách nebo dnech podle testu. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md) a [CALC-DAVKA](../../medicina/davka.md) — B+ nanečisto, rozpad zbytků dávek a návrh dávky (modul 2; hodnoty se zde nehodnotí).
- [CALC-CGM-EPISODES](../../medicina/epizody.md) — epizody hypoglykémie a doba zotavení v reportu (modul 10).
- [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md) a [CALC-REPORT-RESCUE-PAIRING](../../technika/report-rescue.md) — doba od podání léčby k zotavení a přiřazení léčby k epizodě (modul 10).

Případy bez glykemických hodnot (hesla, brána, úklid, konfigurace, pojistky `conftest.py`, souhlasy a diagnostika) vlastní CALC vazbu nemají; u každého je důvod uvedený a odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_bcrypt_offload_2026_07.py`

**Zdroj:** `backend/tests/test_bcrypt_offload_2026_07.py`

Serverový modul AUD8-030 (31. 7. 2026, P2) hlídá, že hashování hesel bcryptem neblokuje smyčku událostí: asynchronní varianty [`hash_password_async`](../backend/bezpecnost-zaklad.md#symbol-abeec8be78d3da19) a [`verify_password_async`](../backend/bezpecnost-zaklad.md#symbol-8b046bb9b0d689b8) vůči synchronním [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082) a [`verify_password`](../backend/bezpecnost-zaklad.md#symbol-bc433b802d055403) z `utils.security`, parametry hashe a strop souběhu. Podle docstringu se synchronní funkce dříve volaly přímo z asynchronních cest a jediný worker po dobu hashe neobsloužil jiný požadavek; to modul neověřuje. Konstanta `PW` je testovací heslo; hodnota se neopisuje. Fixture [`setup_schema`](#symbol-bcbe3137401d4df5) přepisuje přípravu PostgreSQL z `conftest.py`. Případy jsou synchronní a asynchronní kód spouštějí přes [`_run`](#symbol-1ce4cb8e04039ba5). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture `conftest.py` popisuje přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md); v tomto balíku se `conftest.py` nečetl. Docstring uvádí spuštění s `--noconftest`; jde o pokyn, ne o běh.

### Dohledatelné test cases

<a id="symbol-b0838248850b0ad1"></a>
#### 1. Asynchronní a synchronní varianta ověří navzájem své hashe

**ID:** `SYMBOL-b0838248850b0ad1` · **Funkce:** `36–45` · **Původní název:** `test_async_wrappers_are_compatible_with_sync_hashes`

**Příprava:** Synchronní hash testovacího hesla `PW` přes [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082); asynchronní hash přes [`hash_password_async`](../backend/bezpecnost-zaklad.md#symbol-abeec8be78d3da19) spuštěný přes [`_run`](#symbol-1ce4cb8e04039ba5).

**Požadovaný assert contract:** `verify_password_async(PW, sync_hash)` vrátí `True`, pro jiné testovací heslo (hodnota se neopisuje) `False`. Synchronní `verify_password(PW, async_hash)` vrátí `True` a asynchronní hash se liší od synchronního.

**Meze:** Rozdíl hashů komentář zdůvodňuje náhodnou solí; sůl sama se nekontroluje. Kompatibilitu se staršími hashi existujících uživatelů (docstring) test dokládá jen pro hashe vytvořené za běhu. Vazba: bez CALC karty (případ kontroluje hashování hesel a souběh, ne glykemické hodnoty).

<a id="symbol-10d3a162229c2c9d"></a>
#### 2. Hash má prefix bcrypt s 12 koly a kontext hesel má jediné schéma bcrypt

**ID:** `SYMBOL-10d3a162229c2c9d` · **Funkce:** `48–52` · **Původní název:** `test_hashing_parameters_unchanged`

**Příprava:** Hash `PW` přes `hash_password`.

**Požadovaný assert contract:** Hash začíná `$2b$12$` a `security.pwd_context.schemes() == ("bcrypt",)`.

**Meze:** Kontroluje prefix řetězce a seznam schémat; čas výpočtu ani délku hashe ne. Hodnota hashe se neopisuje. Vazba: bez CALC karty (případ kontroluje hashování hesel a souběh, ne glykemické hodnoty).

<a id="symbol-054102e515d59cfa"></a>
#### 3. Během osmi souběžných asynchronních ověření hesla tiká srdce smyčky dál

**ID:** `SYMBOL-054102e515d59cfa` · **Funkce:** `55–95` · **Původní název:** `test_event_loop_stays_responsive_during_password_burst`

**Příprava:** Hash `PW`; vnořená korutina [`test_event_loop_stays_responsive_during_password_burst.scenario`](#symbol-7278351230a7b419) spustí srdce [`test_event_loop_stays_responsive_during_password_burst.scenario.heartbeat`](#symbol-770b8090202944f4) (spánek 5 ms), po 20 ms osm souběžných `verify_password_async` a vrátí počet tiků a dobu ověřování; spouští ji [`_run`](#symbol-1ce4cb8e04039ba5).

**Požadovaný assert contract:** Doba ověřování je větší než 0,05 s. Počet tiků je větší než `max(5, elapsed / 0.005 * 0.2)`, tedy než 5 a než pětina tiků, které by se za dobu ověřování vešly.

**Meze:** Docstring práh popisuje jako záměrně nízký kvůli výkonu stroje; test měří skutečný čas a výsledek závisí na prostředí. Do kterého vlákna se bcrypt přesouvá, test nekontroluje. Vazba: bez CALC karty (případ kontroluje hashování hesel a souběh, ne glykemické hodnoty).

<a id="symbol-8237e1c79807e54c"></a>
#### 4. Počet souběžně běžících ověření hesla nepřekročí strop modulu

**ID:** `SYMBOL-8237e1c79807e54c` · **Funkce:** `98–126` · **Původní název:** `test_concurrency_is_bounded`

**Příprava:** Hash `PW`; `security.verify_password` se přímým přiřazením nahradí špehem [`test_concurrency_is_bounded._spy`](#symbol-10ca3c2ee019fa4a), který počítá souběžná volání; [`test_concurrency_is_bounded.burst`](#symbol-e10624caab9b6dd0) spustí 12 souběžných `verify_password_async`; v `finally` se původní funkce vrátí.

**Požadovaný assert contract:** Nejvyšší počet souběžně běžících volání `peak` je nejvýš `security._BCRYPT_MAX_CONCURRENCY`.

**Meze:** Hodnota stropu se nečetla (konstanta produkčního modulu bez přijaté kotvy). Že byl špeh vůbec zavolán, test nekontroluje; hodnota 0 by aserci také splnila. Náhrada jde mimo `monkeypatch`, závisí proto na tom, že asynchronní varianta volá funkci přes atribut modulu. Vazba: bez CALC karty (případ kontroluje hashování hesel a souběh, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-bcrypt-offload-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_bcrypt_offload_2026_07.py` · **Umístění:** `1–126` · **Role:** registrační kořen

Registrační kořen modulu `test_bcrypt_offload_2026_07.py` (126 řádků). Nemá `pytestmark`. Importuje `asyncio`, `time`, `pytest` a `utils.security`; definuje konstantu `PW` (testovací heslo, hodnota se neopisuje), fixture [`setup_schema`](#symbol-bcbe3137401d4df5), pomocníka [`_run`](#symbol-1ce4cb8e04039ba5) a čtyři synchronní případy; dva z nich obsahují pojmenované vnořené funkce a korutiny. Sběr řídí `python_functions = test_*` v `backend/pytest.ini`. Docstring (AUD8-030) popisuje důvod a pokyn ke spuštění bez PostgreSQL s `--noconftest`; jde o pokyn, ne o běh.

<a id="symbol-bcbe3137401d4df5"></a>
#### `setup_schema`

**ID:** `SYMBOL-bcbe3137401d4df5` · **Umístění:** `24–26` · **Dekorátor:** ř. 23 · **Role:** pomocná definice

Fixture `@pytest.fixture(scope="session")` se jménem session fixture z `backend/tests/conftest.py`. Jen `yield`; pro tento modul nahrazuje přípravu PostgreSQL z `conftest.py` (podle komentáře a docstringu). Co původní fixture dělá, se zde nečetlo. Jako parametr ji nežádá žádný ze 4 případů.

<a id="symbol-1ce4cb8e04039ba5"></a>
#### `_run`

**ID:** `SYMBOL-1ce4cb8e04039ba5` · **Umístění:** `32–33` · **Role:** pomocná definice

Vstup: korutina. Výstup: výsledek `asyncio.run(coro)`; volání tedy pokaždé vytvoří vlastní smyčku událostí. Podle výskytu jména ve zdroji ho používá 3 z 4 případů modulu (č. 1, 3, 4).

<a id="symbol-7278351230a7b419"></a>
#### `test_event_loop_stays_responsive_during_password_burst.scenario`

**ID:** `SYMBOL-7278351230a7b419` · **Umístění:** `64–87` · **Role:** pomocná definice · **Vlastník:** [případ 1.3 `test_event_loop_stays_responsive_during_password_burst`](#symbol-054102e515d59cfa)

Vnořená korutina případu 3. Bez vstupů; z obalujícího případu čte `hashed`. Spustí úlohu srdce, počká 20 ms, změří přes `time.monotonic()` dobu osmi souběžných `verify_password_async(PW, hashed)`, nastaví `stop`, úlohu srdce zruší a `CancelledError` pohltí. Výstup: dvojice počet tiků a doba v sekundách. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 3 na ř. 89.

<a id="symbol-770b8090202944f4"></a>
#### `test_event_loop_stays_responsive_during_password_burst.scenario.heartbeat`

**ID:** `SYMBOL-770b8090202944f4` · **Umístění:** `68–72` · **Role:** pomocná definice · **Vlastník:** [`test_event_loop_stays_responsive_during_password_burst.scenario`](#symbol-7278351230a7b419)

Vnořená korutina srdce. Dokud `stop` není `True`, čeká 5 ms a zvýší nelokální `ticks`. Bez výstupu. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`test_event_loop_stays_responsive_during_password_burst.scenario`](#symbol-7278351230a7b419) na ř. 74.

<a id="symbol-10ca3c2ee019fa4a"></a>
#### `test_concurrency_is_bounded._spy`

**ID:** `SYMBOL-10ca3c2ee019fa4a` · **Umístění:** `105–112` · **Role:** pomocná definice · **Vlastník:** [případ 1.4 `test_concurrency_is_bounded`](#symbol-8237e1c79807e54c)

Vnořený špeh místo `security.verify_password`. Vstupy: heslo a hash. Zvýší nelokální `live`, aktualizuje `peak` maximem, zavolá původní funkci a ve `finally` sníží `live`. Výstup: výsledek původní funkce. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 4 na ř. 120.

<a id="symbol-e10624caab9b6dd0"></a>
#### `test_concurrency_is_bounded.burst`

**ID:** `SYMBOL-e10624caab9b6dd0` · **Umístění:** `114–117` · **Role:** pomocná definice · **Vlastník:** [případ 1.4 `test_concurrency_is_bounded`](#symbol-8237e1c79807e54c)

Vnořená korutina: 12 souběžných `verify_password_async(PW, hashed)` přes `asyncio.gather`; `hashed` čte z obalujícího případu až při spuštění. Bez výstupu. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 4 na ř. 122.

## Modul 2: `test_bplus_nanecisto_2026_10_02.py`

**Zdroj:** `backend/tests/test_bplus_nanecisto_2026_10_02.py`

Serverový modul B30.1 fáze 1 (medicínský audit 2026-10; O3, DK12, M-015) hlídá B+ nanečisto: [`_bplus_nanecisto`](../backend/bolus-omezeni-iob.md#symbol-9e9528ae23461683) ze služby `bolus_calculator_service`, čisté funkce [`bplus_iob_adj`](../backend/rozpad-historie.md#symbol-3c94e21f785ac280), [`iob_jidlo_z_davek`](../backend/rozpad-historie.md#symbol-b6d55c6668b7adb2) a [`podil_jidla_ze_snimku`](../backend/rozpad-historie.md#symbol-5d0eb258f3fadc9f) z `historie_rozpad` a to, že [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) vrací s výpočtem B+ i bez něj stejný návrh. Podle docstringu se B+ ve fázi 1 jen spočítá a uloží do `bolus_suggestions.davka_bplus` (spolu s `iob_jidlo_pouzity` a `iob_korekce_pouzity`) a návrh dávky se nesmí změnit; čísla jsou podle docstringu modelová (runbook B30.1), ne doporučení dávky. Tato stránka výpočet dávky ani B+ nehodnotí. Z přijatého modulu `test_bolus_golden.py` importuje atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) a [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), pomocníky [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_proto`](davka-bolus-golden.md#symbol-161448da39195723) a [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a fixture [`setup_schema`](davka-bolus-golden.md#symbol-dc7b604a93a9ce55) a [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791); importované fixture jsou tím dostupné i v tomto modulu (podle přijaté stránky je `bez_vypocteneho_isf` autouse a `setup_schema` jen přepis přípravy PostgreSQL). Případy jménem žádají jen vestavěnou fixture `monkeypatch`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture `conftest.py` popisuje přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md); v tomto balíku se `conftest.py` nečetl. Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Pracuje bez DB nad atrapami [`_SnimkyDb`](#symbol-0730089780121eef) a [`_FakeDbSeSavepointem`](#symbol-822f450b5310e7b6).

### Dohledatelné test cases

<a id="symbol-e309846c9d5ef260"></a>
#### 1. Modelové situace 1–4: dnešní dávka a B+ podle runbooku B30.1

**ID:** `SYMBOL-e309846c9d5ef260` · **Funkce:** `97–116` · **Původní název:** `test_bplus_modelove_situace_1_az_4_2026_10_02`

**Příprava:** Atrapa [`_SnimkyDb`](#symbol-0730089780121eef) se snímkem návrhu 7 ([`_snimek`](#symbol-7a8c68febb0ed6a8) 6,0 U). Dávka oběda: zbytek 2,7 U s návrhem 7; korekční dávka: zbytek 2,3 U bez návrhu. Volání [`_bplus`](#symbol-c988a266e50d314b) (výchozí základ 2,0 U, cíl 5,8 mmol/l, ISF 1,0) bez dávek („dnes“) a s dávkami.

**Požadovaný assert contract:** Situace 1 (CGM 7,0 mmol/l, IOB 2,7 U): dnes `davka` 0,5 U, B+ 2,0 U; B+ má `iob_jidlo` 2,7 a `iob_korekce` 0,0. Situace 2 (korekční dávka, IOB 2,3 U, CGM 7,0): dnes i B+ 0,9 U a `iob_jidlo` 0,0. Situace 3 (jako 1, CGM 9,0): obojí 2,5 U. Situace 4 (jako 1, CGM 5,0): dnes 0,0 U, B+ 1,2 U.

**Meze:** Komentáře odkazují na runbook B30.1 a u situace 4 na O15 (jen nanečisto). Test dokládá výsledné hodnoty, ne jejich medicínskou správnost. Snímky čte atrapa bez SQL; počet dotazů se zde nekontroluje. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-af0d44bc3d9817e0"></a>
#### 2. Bez IOB z jídla se úprava B+ rovná dnešní úpravě o IOB

**ID:** `SYMBOL-af0d44bc3d9817e0` · **Funkce:** `119–124` · **Původní název:** `test_bplus_bez_iob_jidla_rovno_dnesku_2026_10_02`

**Příprava:** 2 000 náhodných dvojic se semínkem 20261002: IOB 0–12 U (dvě desetinná místa) a korekce −4 až 6 U (jedno desetinné místo).

**Požadovaný assert contract:** Pro každou dvojici `hr.bplus_iob_adj(iob, 0.0, korekce) == -round(iob, 1)`.

**Meze:** Pevné semínko; jiné rozsahy test nezkouší. Funkce [`bplus_iob_adj`](../backend/rozpad-historie.md#symbol-3c94e21f785ac280) je čistá, bez DB. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-063f659fc0f574c9"></a>
#### 3. B+ není menší než dnešní dávka a převýší ji nejvýš o IOB z jídla a 0,1 U

**ID:** `SYMBOL-063f659fc0f574c9` · **Funkce:** `127–144` · **Původní název:** `test_bplus_nikdy_mene_nez_dnes_2026_10_02`

**Příprava:** 600 náhodných situací se semínkem 7: IOB 0–8 U, zbytek dávky s návrhem 5 v rozsahu 0 až IOB, snímek návrhu 1–12 U s korekcí −1 až 4 U, CGM 3,9–16 mmol/l, základ 0,5–12 U, trend −0,5, 0 nebo 0,5 a TDD `None`, 25, 40 nebo 60 U; [`_bplus`](#symbol-c988a266e50d314b) bez dávek a s dávkou.

**Požadovaný assert contract:** Pro každou situaci `bp["davka"] >= dnes["davka"] - 1e-9` a `bp["davka"] - dnes["davka"] <= bp["iob_jidlo"] + 0.1 + 1e-9`.

**Meze:** Název tvrdí „nikdy“; test dokládá 600 situací s pevným semínkem a tolerancí `1e-9`. Komentář uvádí horní mez jako IOB z jídla plus zaokrouhlení na 0,1. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-fd099d6f327f05cd"></a>
#### 4. Dávka bez návrhu, druhá dávka pizzy a návrh mimo snímky jsou korekce; kombinovaná dávka dělí zbytek podílem jídla

**ID:** `SYMBOL-fd099d6f327f05cd` · **Funkce:** `147–168` · **Původní název:** `test_bplus_neprirazena_davka_je_korekce_2026_10_02`

**Příprava:** Snímky: návrh 1 = jídlo 5,0 U s korekcí 1,0 U a úpravou IOB −1,0 U, návrh 2 = 4,0 U; dávky se zbytkem 3,0 U.

**Požadovaný assert contract:** [`iob_jidlo_z_davek`](../backend/rozpad-historie.md#symbol-b6d55c6668b7adb2) vrátí 0,0 pro dávku bez návrhu, pro dávku s návrhem 2 a `pizza_label` „ano“ i pro návrh 99, který ve snímcích není; pro návrh 1 vrátí `pytest.approx(3.0 * 5.0 / 6.0)`. [`podil_jidla_ze_snimku`](../backend/rozpad-historie.md#symbol-5d0eb258f3fadc9f) vrátí 1,0 pro snímek 3,0 U se zápornou korekcí −0,5 U a 0,0 pro snímek 0,0 U i pro prázdný slovník.

**Meze:** Komentáře uvádějí důvody (jiný uživatel nebo smazaný návrh, nesmysl jako fail-safe korekce); test dokládá jen vyjmenované vstupy. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-bb65ec6e78a74495"></a>
#### 5. Neznámé zbytky dávek s inzulinem k jídlu dají `None`; bez inzulinu k jídlu je `iob_jidlo` 0 bez dotazu

**ID:** `SYMBOL-bb65ec6e78a74495` · **Funkce:** `171–177` · **Původní název:** `test_bplus_neznamy_rozpad_iob_je_none_2026_10_02`

**Příprava:** Prázdná atrapa [`_SnimkyDb`](#symbol-0730089780121eef); [`_bplus`](#symbol-c988a266e50d314b) s `davky=None`, IOB 2,0 U, CGM 7,0 mmol/l a `matched` 1,5 U, potom 0,0 U.

**Požadovaný assert contract:** Při `matched` 1,5 je výsledek `None`. Při `matched` 0,0 je `iob_jidlo` 0,0 a atrapa nedostala žádný dotaz (`db.dotazu == 0`).

**Meze:** Docstring: neznámý rozpad je `None`, ne „dnes“. Komentář u druhého volání říká, že B+ se rovná dnešku; test kontroluje jen `iob_jidlo` a počet dotazů, hodnotu `davka` ne. Vazba: [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-725abd3dde52ea1c"></a>
#### 6. Návrh dávky a celá odpověď jsou s výpočtem B+ i bez něj stejné; B+ se jen uloží

**ID:** `SYMBOL-725abd3dde52ea1c` · **Funkce:** `217–244` · **Původní název:** `test_bplus_nanecisto_nemeni_navrh_2026_10_02`

**Příprava:** Přes `monkeypatch`: [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d) nahrazen `_no_pizza`, [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) výsledkem `_server_iob(1.5)` a [`_compute_matched_iob_with_detail`](../backend/bolus-omezeni-iob.md#symbol-ed01edd97122f4f9) výsledkem [`_atribuce`](#symbol-f1ecb6df50d3d2c3). První návrh přes [`_suggest`](#symbol-2b4e12a814b90c26) nad [`_midi_db`](#symbol-9b13e987b0906cbd) s dotazem B+; druhý v `monkeypatch.context()` s `_bplus_nanecisto` nahrazenou [`test_bplus_nanecisto_nemeni_navrh_2026_10_02._vypnuto`](#symbol-28176fcebd150bce) nad DB bez dotazu B+.

**Požadovaný assert contract:** `r_s == r_bez`; `suggested_dose` 5,5 U a `breakdown["iob_adjustment"]` −1,5 U. Uložené návrhy (`added[0]`) mají oba `suggested_dose` 5,5 a `iob_adjustment` −1,5; s výpočtem B+ `davka_bplus` 6,0 U, `iob_jidlo_pouzity` 1,5 a `iob_korekce_pouzity` 0,0; bez něj je `davka_bplus` `None`. Obě atrapy mají `remaining == 0`.

**Meze:** Docstring uvádí uloženou B+ 6,5 U, kód vyžaduje 6,0 U (tak počítá i komentář nad asercí); platí kód. „Bit po bitu“ znamená rovnost slovníků odpovědí; uložené objekty se porovnávají jen ve vyjmenovaných polích. Hodnoty se zde nehodnotí. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-21ad3a8bd789d3b0"></a>
#### 7. Zlatý návrh #1 bez inzulinu k jídlu: B+ se rovná dnešní dávce 5,5 U bez dotazu navíc

**ID:** `SYMBOL-21ad3a8bd789d3b0` · **Funkce:** `247–264` · **Původní název:** `test_bplus_golden_bez_inzulinu_k_jidlu_je_dnesni_davka_2026_10_02`

**Příprava:** `detect_delayed_absorption` nahrazen `_no_pizza` a `_compute_server_iob` výsledkem `_server_iob(1.5)`; atribuce se nenahrazuje. [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se sedmi připravenými výsledky (mimo jiné pět protokolů [`_proto`](davka-bolus-golden.md#symbol-161448da39195723) po 6,0 U a řádek [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18)); návrh přes [`_suggest`](#symbol-2b4e12a814b90c26).

**Požadovaný assert contract:** Odpověď i uložený návrh mají `suggested_dose` 5,5 a `davka_bplus` 5,5; `iob_jidlo_pouzity` 0,0 a `iob_korekce_pouzity` 1,5; `isf_used` 2,0 a `target_used` 6,0 (komentář B3); `db.remaining == 0`.

**Meze:** Docstring: sonda vrací 0, proto B+ odpovídá dnešku. Pořadí sedmi výsledků odpovídá frontě atrapy; co který dotaz znamená, se zde nečetlo. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-483436342cdb33a2"></a>
#### 8. Výjimka ve výpočtu B+ neshodí návrh

**ID:** `SYMBOL-483436342cdb33a2` · **Funkce:** `267–279` · **Původní název:** `test_bplus_chyba_nesmi_shodit_navrh_2026_10_02`

**Příprava:** Stejné náhrady jako v případu 6 včetně [`_atribuce`](#symbol-f1ecb6df50d3d2c3); navíc `hr.bplus_iob_adj` nahrazena [`test_bplus_chyba_nesmi_shodit_navrh_2026_10_02._boom`](#symbol-843f1519b87ef994), která vyhodí `RuntimeError`; [`_midi_db`](#symbol-9b13e987b0906cbd) s dotazem B+.

**Požadovaný assert contract:** `suggested_dose` odpovědi i uloženého návrhu je 5,5 a `davka_bplus` uloženého návrhu je `None`.

**Meze:** Kde se výjimka zachytí, test neověřuje; frontu atrapy (`remaining`) nekontroluje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-d8894010dd6d29c6"></a>
#### 9. V hypo bloku se B+ nepočítá a pole zůstanou `None`

**ID:** `SYMBOL-d8894010dd6d29c6` · **Funkce:** `282–293` · **Původní název:** `test_bplus_hypo_blok_null_2026_10_02`

**Příprava:** Prázdná `FakeDb([])`; [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s CGM 3,5 mmol/l, IOB 0,0 U a stabilním trendem, bez nahrazení služeb.

**Požadovaný assert contract:** `suggested_dose == 0`; uložený návrh má `davka_bplus`, `iob_jidlo_pouzity`, `isf_used` a `midi_avg_new` rovné `None`.

**Meze:** Docstring A11. Že kalkulačka nesáhne na DB, dokládá jen prázdná fronta atrapy; hranici hypo bloku test nečte. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-BPLUS-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-c85881e49a062c0b"></a>
#### 10. Model `BolusSuggestion` má tři sloupce B+ s povoleným `NULL`

**ID:** `SYMBOL-c85881e49a062c0b` · **Funkce:** `296–300` · **Původní název:** `test_bplus_model_ma_sloupce_2026_10_02`

**Příprava:** Import [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) uvnitř testu.

**Požadovaný assert contract:** Sloupce `davka_bplus`, `iob_jidlo_pouzity` a `iob_korekce_pouzity` existují v `BolusSuggestion.__table__.c` a mají `nullable is True`.

**Meze:** Jen metadata SQLAlchemy; migraci ani DB test neověřuje. Vazba: bez CALC karty (případ kontroluje metadata modelu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-bplus-nanecisto-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_bplus_nanecisto_2026_10_02.py` · **Umístění:** `1–300` · **Role:** registrační kořen

Registrační kořen modulu `test_bplus_nanecisto_2026_10_02.py` (300 řádků). Nemá `pytestmark`. Importuje `random`, `SimpleNamespace`, `pytest`, služby `meal_protocol_service`, `bolus_calculator_service` a `historie_rozpad` a z modulu `tests.test_bolus_golden` atrapy, pomocníky a fixture (komentář `noqa: F401 — fixtures + FakeDb`). Definuje atrapy, pomocníky a deset případů, z toho sedm asynchronních bez dekorátoru; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Docstring (B30.1 fáze 1) uvádí pravidlo B+, že návrh dávky se nesmí změnit, a že testy před opravou padaly na `ImportError` / `AttributeError`; jde o tvrzení autora, ne o běh.

<a id="symbol-8d926343170cd0fc"></a>
#### `_Nested`

**ID:** `SYMBOL-8d926343170cd0fc` · **Umístění:** `40–45` · **Role:** pomocná definice

Atrapa savepointu jako asynchronní kontextový manažer. Nic nezaznamenává. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používají ho helpery [`_FakeDbSeSavepointem`](#symbol-822f450b5310e7b6), [`_SnimkyDb`](#symbol-0730089780121eef).

<a id="symbol-1dc732989571e50f"></a>
#### `_Nested.__aenter__`

**ID:** `SYMBOL-1dc732989571e50f` · **Umístění:** `41–42` · **Role:** pomocná definice · **Vlastník:** [`_Nested`](#symbol-8d926343170cd0fc)

Vrátí sám sebe.

<a id="symbol-31eaf53a0d3561cf"></a>
#### `_Nested.__aexit__`

**ID:** `SYMBOL-31eaf53a0d3561cf` · **Umístění:** `44–45` · **Role:** pomocná definice · **Vlastník:** [`_Nested`](#symbol-8d926343170cd0fc)

Přijme informace o výjimce a vrátí `False`, výjimku tedy nepohltí.

<a id="symbol-d3187fe20379d9e3"></a>
#### `_Rows`

**ID:** `SYMBOL-d3187fe20379d9e3` · **Umístění:** `48–53` · **Role:** pomocná definice

Atrapa výsledku dotazu se seznamem řádků. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používají ho helpery [`_SnimkyDb`](#symbol-0730089780121eef), [`_midi_db`](#symbol-9b13e987b0906cbd).

<a id="symbol-7e1c91ac52de62e4"></a>
#### `_Rows.__init__`

**ID:** `SYMBOL-7e1c91ac52de62e4` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-d3187fe20379d9e3)

Uloží předané řádky.

<a id="symbol-6363a0865f469421"></a>
#### `_Rows.all`

**ID:** `SYMBOL-6363a0865f469421` · **Umístění:** `52–53` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-d3187fe20379d9e3)

Vrátí kopii seznamu řádků.

<a id="symbol-0730089780121eef"></a>
#### `_SnimkyDb`

**ID:** `SYMBOL-0730089780121eef` · **Umístění:** `56–68` · **Role:** pomocná definice

Atrapa DB jen pro `_bplus_nanecisto` (podle docstringu savepoint a jeden dotaz na snímky návrhů). Počítá dotazy v `dotazu`. Podle výskytu jména ve zdroji ho používá 3 z 10 případů modulu (č. 1, 3, 5).

<a id="symbol-3d76baaa737f76ff"></a>
#### `_SnimkyDb.__init__`

**ID:** `SYMBOL-3d76baaa737f76ff` · **Umístění:** `59–61` · **Role:** pomocná definice · **Vlastník:** [`_SnimkyDb`](#symbol-0730089780121eef)

Uloží slovník snímků podle ID návrhu a nastaví `dotazu` na 0.

<a id="symbol-6f21c11e0d75dca7"></a>
#### `_SnimkyDb.begin_nested`

**ID:** `SYMBOL-6f21c11e0d75dca7` · **Umístění:** `63–64` · **Role:** pomocná definice · **Vlastník:** [`_SnimkyDb`](#symbol-0730089780121eef)

Vrátí novou instanci `_Nested`.

<a id="symbol-31bbefaf47b971cc"></a>
#### `_SnimkyDb.execute`

**ID:** `SYMBOL-31bbefaf47b971cc` · **Umístění:** `66–68` · **Role:** pomocná definice · **Vlastník:** [`_SnimkyDb`](#symbol-0730089780121eef)

Ignoruje argumenty, zvýší `dotazu` a vrátí `_Rows` se `SimpleNamespace(id=…, **snímek)` pro položky slovníku snímků.

<a id="symbol-822f450b5310e7b6"></a>
#### `_FakeDbSeSavepointem`

**ID:** `SYMBOL-822f450b5310e7b6` · **Umístění:** `71–75` · **Role:** pomocná definice

Podtřída přijaté atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) s metodou `begin_nested` (podle docstringu dotaz B+ běží v savepointu). Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používají ho helpery [`_midi_db`](#symbol-9b13e987b0906cbd).

<a id="symbol-3c370ddf82736968"></a>
#### `_FakeDbSeSavepointem.begin_nested`

**ID:** `SYMBOL-3c370ddf82736968` · **Umístění:** `74–75` · **Role:** pomocná definice · **Vlastník:** [`_FakeDbSeSavepointem`](#symbol-822f450b5310e7b6)

Vrátí novou instanci `_Nested`.

<a id="symbol-7a8c68febb0ed6a8"></a>
#### `_snimek`

**ID:** `SYMBOL-7a8c68febb0ed6a8` · **Umístění:** `78–80` · **Role:** pomocná definice

Vstupy: navržená dávka a volitelně korekce, trend a úprava IOB (výchozí 0,0 U). Výstup: slovník snímku návrhu s klíči `suggested_dose`, `correction_dose`, `trend_adjustment` a `iob_adjustment` v U. Bez účinků. Podle výskytu jména ve zdroji ho používá 3 z 10 případů modulu (č. 1, 3, 4); dále helpery [`_midi_db`](#symbol-9b13e987b0906cbd).

<a id="symbol-c988a266e50d314b"></a>
#### `_bplus`

**ID:** `SYMBOL-c988a266e50d314b` · **Umístění:** `83–92` · **Role:** pomocná definice

Obal [`_bplus_nanecisto`](../backend/bolus-omezeni-iob.md#symbol-9e9528ae23461683). Vstupy: atrapa DB, dávky, IOB a CGM a volitelně základ 2,0 U, cíl 5,8 mmol/l, ISF 1,0, trend 0,0 U, TDD a `matched`. Spočítá `korekce = round((cgm - cil) / isf, 1)` a zavolá službu pro uživatele 1 s `matched_iob` (bez `matched` rovné IOB), `current_iob`, `relative_cap = round(zaklad * 2.0, 1)`, `current_cgm`, `tdd` a `locale="cs"`. Výstup: výsledek služby. Hodnoty se zde nehodnotí. Podle výskytu jména ve zdroji ho používá 3 z 10 případů modulu (č. 1, 3, 5).

<a id="symbol-9b13e987b0906cbd"></a>
#### `_midi_db`

**ID:** `SYMBOL-9b13e987b0906cbd` · **Umístění:** `182–194` · **Role:** pomocná definice

Vstup: příznak `s_bplus_dotazem`. Sestaví [`_FakeDbSeSavepointem`](#symbol-822f450b5310e7b6) se šesti připravenými [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) (podle komentářů: smíšený inzulin 0, pět úspěšných protokolů [`_proto`](davka-bolus-golden.md#symbol-161448da39195723) po 6,0 U, řádek profilu s ISF 2,0 a cílem 6,0, prázdné TDD, G10 0 a prázdná historie protokolů). S příznakem připojí do fronty `_results` ještě `_Rows` s jedním snímkem návrhu 42 (6,0 U). Výstup: atrapa DB. Podle výskytu jména ve zdroji ho používá 2 z 10 případů modulu (č. 6, 8).

<a id="symbol-f1ecb6df50d3d2c3"></a>
#### `_atribuce`

**ID:** `SYMBOL-f1ecb6df50d3d2c3` · **Umístění:** `197–205` · **Role:** pomocná definice

Vstupy: `matched` (výchozí 1,5 U) a ID návrhu (výchozí 42). Výstup: vnořená korutina [`_atribuce._fake`](#symbol-3ed18e43da809699) jako náhrada `_compute_matched_iob_with_detail`. Podle výskytu jména ve zdroji ho používá 2 z 10 případů modulu (č. 6, 8).

<a id="symbol-3ed18e43da809699"></a>
#### `_atribuce._fake`

**ID:** `SYMBOL-3ed18e43da809699` · **Umístění:** `198–204` · **Role:** pomocná definice · **Vlastník:** [`_atribuce`](#symbol-f1ecb6df50d3d2c3)

Vstupy: DB a ID uživatele (ignoruje). Nastaví kontextovou proměnnou `bcs._BPLUS_DAVKY` na seznam s jednou dávkou (zbytek `matched`, návrh `sid`, bez pizzy) a vrátí dvojici `matched` a seznam s jedním záznamem dávky 6,0 U (zbytek `matched`, čas 2. 10. 2026 10:00 UTC, před 120 min). Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_atribuce`](#symbol-f1ecb6df50d3d2c3) na ř. 205.

<a id="symbol-2b4e12a814b90c26"></a>
#### `_suggest`

**ID:** `SYMBOL-2b4e12a814b90c26` · **Umístění:** `208–214` · **Role:** pomocná definice

Zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) pro uživatele 1, jídlo 10, 1,0 porce, CGM 8,0 mmol/l, IOB 1,5 U, stabilní trend s rychlostí 0,0, čas z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a) a `cgm_fresh=True`. Výstup: odpověď návrhu. Podle výskytu jména ve zdroji ho používá 3 z 10 případů modulu (č. 6, 7, 8).

<a id="symbol-28176fcebd150bce"></a>
#### `test_bplus_nanecisto_nemeni_navrh_2026_10_02._vypnuto`

**ID:** `SYMBOL-28176fcebd150bce` · **Umístění:** `227–228` · **Role:** pomocná definice · **Vlastník:** [případ 2.6 `test_bplus_nanecisto_nemeni_navrh_2026_10_02`](#symbol-725abd3dde52ea1c)

Vnořená náhrada `_bplus_nanecisto`: ignoruje argumenty a vrátí `None`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 6 na ř. 230.

<a id="symbol-843f1519b87ef994"></a>
#### `test_bplus_chyba_nesmi_shodit_navrh_2026_10_02._boom`

**ID:** `SYMBOL-843f1519b87ef994` · **Umístění:** `272–273` · **Role:** pomocná definice · **Vlastník:** [případ 2.8 `test_bplus_chyba_nesmi_shodit_navrh_2026_10_02`](#symbol-483436342cdb33a2)

Vnořená náhrada `hr.bplus_iob_adj`: ignoruje argumenty a vyhodí `RuntimeError` se zprávou o selhání B+. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 8 na ř. 274.

## Modul 3: `test_brana_cela_sada_2026_09_22.py`

**Zdroj:** `backend/tests/test_brana_cela_sada_2026_09_22.py`

Serverový modul z 22. 9. 2026 čte jako text skripty brány a deploye a tvrdí o nich čtyři věci (podle docstringu): [plná brána](../../provoz/plna-brana.md) `docker/run-full-gate.sh` pouští celý adresář `tests` a nic nevypíná, brány neobcházejí pojistku proti odchozí poště, `scripts/deploy-backend.ps1` bránu volá a při červené se zastaví dřív, než na serveru cokoli změní, a obě brány mají společnou přípravu `docker/_brana-spolecne.sh`. Cesty skládá od kořene repozitáře (`parents[2]` souboru testu) v konstantách `_KOREN`, `_PLNA`, `_K2` a `_SPOLECNE`. Skripty se nespouštějí a v tomto balíku se nečetly. Komentáře ve skriptech odstraňuje [`_bez_komentaru`](#symbol-7c763bfde45158e5). Šest případů nad skriptem deploye a jejich pomocník `_blok_testu` jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Případy jsou synchronní a jménem nežádají žádnou fixture. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture `conftest.py` popisuje přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md); v tomto balíku se `conftest.py` nečetl. Soubor se od zmrazeného pinu změnil, rozsahy všech zmrazených identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

### Dohledatelné test cases

<a id="symbol-43759bf8a019fcf3"></a>
#### 1. Skript plné brány i společná příprava existují

**ID:** `SYMBOL-43759bf8a019fcf3` · **Funkce:** `72–74` · **Původní název:** `test_brana_na_celou_sadu_existuje`

**Příprava:** Cesty `_PLNA` a `_SPOLECNE`.

**Požadovaný assert contract:** `docker/run-full-gate.sh` i `docker/_brana-spolecne.sh` existují.

**Meze:** Jen existence souborů, obsah ne. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-5119ac1d3b569d53"></a>
#### 2. Plná brána volá pytest jen nad celým adresářem `tests`

**ID:** `SYMBOL-5119ac1d3b569d53` · **Funkce:** `77–98` · **Původní název:** `test_plna_brana_pousti_cely_adresar_tests`

**Příprava:** Text plné brány přes [`_text`](#symbol-f191ce69a9fe36f6) bez komentářů ([`_bez_komentaru`](#symbol-7c763bfde45158e5)).

**Požadovaný assert contract:** Text odpovídá výrazu `python -m pytest\s+\$\*`. Seznam argumentů volání `_pytest "…"` není prázdný a první slovo každého argumentu je `tests`. Text neobsahuje `tests/test_`.

**Meze:** Textová kontrola skriptu; skript se nespouští. Volání jinou cestou než přes `_pytest` regulární výraz nenajde. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-c3a9fb7454d70dc6"></a>
#### 3. Plná brána nepoužívá přepínače, které vypínají část sady

**ID:** `SYMBOL-c3a9fb7454d70dc6` · **Funkce:** `105–114` · **Dekorátor:** ř. 101–104 · **Původní název:** `test_plna_brana_nic_nevypina`

**Příprava:** Parametrizace `vypinac` s pěti hodnotami: `--noconftest`, `--ignore`, `--deselect`, `-m "not ` a `-k ` (pět instancí); text plné brány bez komentářů.

**Požadovaný assert contract:** Žádná z hodnot v textu není.

**Meze:** Jen vyjmenované řetězce; jiné způsoby vynechání testů test nehledá. Docstring uvádí, že `--noconftest` by vyřadil vrstvu 1 pojistky proti poště; to se neověřuje. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-f900b28ccaeb5cd5"></a>
#### 4. Plná brána má časový strop s metodou `thread`

**ID:** `SYMBOL-f900b28ccaeb5cd5` · **Funkce:** `117–127` · **Původní název:** `test_plna_brana_ma_casovy_strop_a_spravnou_metodu`

**Příprava:** Text plné brány bez komentářů.

**Požadovaný assert contract:** Text obsahuje `--timeout=` i `--timeout-method=thread`.

**Meze:** Hodnotu stropu test nekontroluje. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-e0eebde352ca0b6a"></a>
#### 5. Plná brána ukládá a vypisuje jména červených testů

**ID:** `SYMBOL-e0eebde352ca0b6a` · **Funkce:** `130–135` · **Původní název:** `test_plna_brana_hlasi_jmena_cervenych`

**Příprava:** Text plné brány bez komentářů a jednou i s komentáři.

**Požadovaný assert contract:** Text bez komentářů obsahuje `-rf` a `CERVENE=`; celý text obsahuje `JMENOVITĚ`.

**Meze:** `JMENOVITĚ` se hledá i v komentářích; výpis za běhu se neověřuje. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-21a59fe726dbc230"></a>
#### 6. Společná příprava předává do kontejneru prázdné proměnné pošty

**ID:** `SYMBOL-21a59fe726dbc230` · **Funkce:** `150–155` · **Dekorátor:** ř. 147–149 · **Původní název:** `test_brana_posila_prazdne_smtp_do_kontejneru`

**Příprava:** Parametrizace `promenna`: `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_HOST` a `CRASH_REPORT_EMAIL_TO` (čtyři instance); text `_brana-spolecne.sh` bez komentářů s mezerou na konci.

**Požadovaný assert contract:** Text odpovídá výrazu `{promenna}=\s`, tedy proměnná je přiřazena prázdně a následuje bílý znak.

**Meze:** Textová kontrola; co kontejner skutečně dostane, se neověřuje. Docstring to označuje jako vrstvu 3. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-2d8b22099f7334c3"></a>
#### 7. Společná příprava pozitivně ověřuje pojistku proti poště v kopii repozitáře

**ID:** `SYMBOL-2d8b22099f7334c3` · **Funkce:** `158–167` · **Původní název:** `test_brana_overuje_ze_pojistka_v_kopii_je`

**Příprava:** Celý text `_brana-spolecne.sh` přes [`_text`](#symbol-f191ce69a9fe36f6), bez odstranění komentářů.

**Požadovaný assert contract:** Text obsahuje `brana_over_postovni_pojistku`, výraz `os.environ\[_promenna\] = ""` a `def bezi_testy`.

**Meze:** Řetězce se hledají i v komentářích. Druhou vrstvu (`bezi_testy`, podle přijaté reference [`bezi_testy`](../backend/hlaseni-padu.md#symbol-0ff1a26216943793)) test nespouští. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-2fbc3dfd7c32d376"></a>
#### 8. Plná brána i brána K2 volají ověření pojistky proti poště

**ID:** `SYMBOL-2fbc3dfd7c32d376` · **Funkce:** `171–176` · **Dekorátor:** ř. 170 · **Původní název:** `test_obe_brany_pojistku_volaji`

**Příprava:** Parametrizace `skript` s `_PLNA` a `_K2` (id `plna` a `k2`); text bez komentářů.

**Požadovaný assert contract:** Text obsahuje `brana_over_postovni_pojistku`.

**Meze:** Pořadí volání kontroluje jen případ 9 a jen u plné brány. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-3c8c32ab3d65b303"></a>
#### 9. Plná brána ověřuje pojistku před spuštěním pytest

**ID:** `SYMBOL-3c8c32ab3d65b303` · **Funkce:** `179–184` · **Původní název:** `test_pojistka_se_overuje_pred_spustenim_testu`

**Příprava:** Text plné brány bez komentářů.

**Požadovaný assert contract:** První výskyt `brana_over_postovni_pojistku` je před prvním výskytem `python -m pytest`.

**Meze:** Porovnává polohu v textu, ne pořadí za běhu (například uvnitř funkcí). Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-6d0f91171aa908a8"></a>
#### 10. Přesunuto do soukromé části testu

**ID:** `SYMBOL-6d0f91171aa908a8` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_deploy_branu_vola`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_brana_cela_sada_2026_09_22.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-29576b13dcf126a6"></a>
#### 11. Přesunuto do soukromé části testu

**ID:** `SYMBOL-29576b13dcf126a6` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_deploy_se_pri_cervene_zastavi`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_brana_cela_sada_2026_09_22.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-63447c1e39162b31"></a>
#### 12. Přesunuto do soukromé části testu

**ID:** `SYMBOL-63447c1e39162b31` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_brana_bezi_driv_nez_se_na_serveru_cokoli_zmeni`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_brana_cela_sada_2026_09_22.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-78bdf4e9861f3380"></a>
#### 13. Přesunuto do soukromé části testu

**ID:** `SYMBOL-78bdf4e9861f3380` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_force_branu_na_testy_neobchazi`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_brana_cela_sada_2026_09_22.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-9e4df230f786f4f6"></a>
#### 14. Přesunuto do soukromé části testu

**ID:** `SYMBOL-9e4df230f786f4f6` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_preskoceni_sady_se_zapise_do_evidence`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_brana_cela_sada_2026_09_22.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-b53e933e0788c129"></a>
#### 15. Přesunuto do soukromé části testu

**ID:** `SYMBOL-b53e933e0788c129` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_deploy_zustava_ciste_ascii`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_brana_cela_sada_2026_09_22.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-3f933c54387615bd"></a>
#### 16. Plná brána i brána K2 používají společnou přípravu

**ID:** `SYMBOL-3f933c54387615bd` · **Funkce:** `200–207` · **Dekorátor:** ř. 199 · **Původní název:** `test_obe_brany_sdili_pripravu`

**Příprava:** Parametrizace `skript` s `_PLNA` a `_K2`; text bez komentářů.

**Požadovaný assert contract:** Text obsahuje `_brana-spolecne.sh`, `brana_zaloz_testdb`, `brana_zkopiruj_repo` a `brana_over_cerstvost`.

**Meze:** Jen přítomnost jmen; obsah funkcí ani pořadí volání ne. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="symbol-5d3b336545ae4268"></a>
#### 17. Podmínka uznání potvrzenky plné brány obsahuje commit, zelený výsledek a plný režim

**ID:** `SYMBOL-5d3b336545ae4268` · **Funkce:** `210–224` · **Původní název:** `test_potvrzenka_plati_jen_na_tyz_commit`

**Příprava:** Text plné brány bez komentářů; výřez od `POTVRZENKA` do `brana_zaloz_testdb`.

**Požadovaný assert contract:** Výřez obsahuje `${COMMIT}` (první alternativa aserce je ve druhé obsažena), `"zelena": true` a `"rezim": "plna"`.

**Meze:** Docstring uvádí, že sběr (`--jen-sber`) potvrzenku nepíše; to test nekontroluje. Logika podmínky se nespouští. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

<a id="novy-symbol-test-brana-a-overi-jsonschema-v-kontejneru-2026-10-28"></a>
#### Nový symbol mimo zmrazený inventář: Společná příprava pozitivně ověřuje balík `jsonschema` a ten je v `requirements-dev.txt`

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `227–241` · **Původní název:** `test_brana_a_overi_jsonschema_v_kontejneru_2026_10_28`

**Příprava:** Text `_brana-spolecne.sh` bez komentářů; první řádek obsahující `import pytest, pytest_timeout`; text `backend/requirements-dev.txt`.

**Požadovaný assert contract:** Řádek existuje a obsahuje `jsonschema`; `requirements-dev.txt` má řádek začínající `jsonschema==`.

**Meze:** Docstring (brána (a), 28. 10. 2026) zdůvodňuje, že testy darování dat by bez balíku tiše přeskočily přes `pytest.importorskip`; to se neověřuje. Nový případ mimo zmrazený inventář, není klíčem C1. Vazba: bez CALC karty (případ kontroluje text skriptů brány a deploye, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-brana-cela-sada-2026-09-22"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_brana_cela_sada_2026_09_22.py` · **Umístění:** `1–241` · **Role:** registrační kořen

Registrační kořen modulu `test_brana_cela_sada_2026_09_22.py` (241 řádků). Nemá `pytestmark`. Importuje `re`, `Path` a `pytest`; konstanty cest `_KOREN`, `_PLNA`, `_K2` a `_SPOLECNE` se vyhodnotí při importu. Definuje dva pomocníky a 12 synchronních případů ve třech oddílech (celá sada, pojistka pošty, společná příprava); čtyři jsou parametrizované. Oddíl volání z deploye (šest případů, pomocník `_blok_testu` a konstanta `_DEPLOY`) je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Docstring tvrdí, že se kvůli komentářům ve skriptech všude čte [`_bez_komentaru`](#symbol-7c763bfde45158e5); ve skutečnosti dva případy veřejného souboru čtou celý text bez odstranění komentářů (případy 5 a 7); platí kód. Docstring popisuje historii červené sady 19.–21. 9. 2026 a čtyři e-maily z 21. 9. 2026; jde o tvrzení autora testu.

<a id="symbol-f191ce69a9fe36f6"></a>
#### `_text`

**ID:** `SYMBOL-f191ce69a9fe36f6` · **Umístění:** `49–52` · **Role:** pomocná definice

Vstup: cesta. Neexistuje-li soubor, ukončí test přes `pytest.fail` se zprávou s relativní cestou; jinak vrátí text v UTF-8. Podle výskytu jména ve zdroji ho používá 15 z 17 případů modulu (č. 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 16, 17).

<a id="symbol-7c763bfde45158e5"></a>
#### `_bez_komentaru`

**ID:** `SYMBOL-7c763bfde45158e5` · **Umístění:** `55–64` · **Role:** pomocná definice

Vstup: text skriptu. Výstup: řádky, které po odstranění úvodních mezer nezačínají `#` ani `//`, spojené znakem nového řádku. Komentáře na konci řádku ponechá. Docstring: bez toho by test padal na vlastní dokumentaci ve skriptu. Podle výskytu jména ve zdroji ho používá 9 z 17 případů modulu (č. 2, 3, 4, 5, 6, 8, 9, 16, 17); dále helpery [`_blok_testu`](#symbol-9f6d7b96c4f9c4e5). Zmínka v docstringu modulu (ř. 27) není použití.

<a id="symbol-9f6d7b96c4f9c4e5"></a>
#### `_blok_testu`

**ID:** `SYMBOL-9f6d7b96c4f9c4e5` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `_blok_testu`

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_brana_cela_sada_2026_09_22.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

## Modul 4: `test_cleanup.py`

**Zdroj:** `backend/tests/test_cleanup.py`

Serverový modul hlídá úklidové úlohy [`cleanup_deleted_events`](../backend/uklid-dat.md#symbol-2013c11b1feac6ea) a [`cleanup_expired_tokens`](../backend/uklid-dat.md#symbol-8d61936e47386376) z `cleanup_tasks` nad skutečnou testovací databází. Podle docstringu používá fixture `committed_db` se skutečnými commity, protože úklidové funkce si otevírají vlastní session a vidí jen commitnutá data. Příprava závisí na fixture `fresh_engine_pool` a `committed_db` z `backend/tests/conftest.py`; popisuje je přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md) ([`fresh_engine_pool`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-c57f71c0f4905cd1), [`committed_db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-bf90c95ca258e5c7)), v tomto balíku se nečetly. Popis přípravy vychází jen z volání v testu a z docstringu. Vlastní autouse fixture [`_always_fresh_pool`](#symbol-fed8399f92536f7d) jen žádá fixture `fresh_engine_pool`. Uživatele zakládá [`_create_committed_user`](#symbol-8d05605b4ec84466) s testovacím heslem a syntetickým e-mailem; hodnoty se neopisují. Asynchronní případy mají dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 4 ze 4).

### Dohledatelné test cases

<a id="symbol-10bbc903dc5d2461"></a>
#### 1. Úklid smaže měkce smazané jídlo starší 90 dní a ponechá nesmazané

**ID:** `SYMBOL-10bbc903dc5d2461` · **Funkce:** `61–114` · **Dekorátor:** ř. 60 · **Původní název:** `test_cleanup_deleted_events_removes_old`

**Příprava:** Uživatel z [`_create_committed_user`](#symbol-8d05605b4ec84466); dvě jídla `MealEvent` (1,0 porce): jedno s `deleted_at` před 91 dny, druhé bez `deleted_at`; obě commitnutá. Potom [`cleanup_deleted_events`](../backend/uklid-dat.md#symbol-2013c11b1feac6ea) s `days=90` a `expire_all()`.

**Požadovaný assert contract:** Staré měkce smazané jídlo už nejde načíst (`None`), nesmazané ano.

**Meze:** Hranici přesně 90 dní test nezkouší. Úklid záznamů na konci testu proběhne jen po splnění asercí. Úklidová funkce pracuje nad celou testovací DB. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úklid záznamů a tokenů, ne glykemické hodnoty).

<a id="symbol-ae6a2b2edb9f67e5"></a>
#### 2. Úklid ponechá jídlo smazané před 1 dnem

**ID:** `SYMBOL-ae6a2b2edb9f67e5` · **Funkce:** `118–150` · **Dekorátor:** ř. 117 · **Původní název:** `test_cleanup_deleted_events_keeps_recent_soft_deleted`

**Příprava:** Uživatel; jídlo s `deleted_at` před 1 dnem; `cleanup_deleted_events(days=90)` a `expire_all()`.

**Požadovaný assert contract:** Jídlo jde dál načíst (není `None`).

**Meze:** Jedna hodnota uvnitř okna. Úklid na konci testu jen po splnění aserce. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úklid záznamů a tokenů, ne glykemické hodnoty).

<a id="symbol-d493f77c264ab02a"></a>
#### 3. Úklid smaže refresh token prošlý před 10 dny a ponechá platný

**ID:** `SYMBOL-d493f77c264ab02a` · **Funkce:** `156–199` · **Dekorátor:** ř. 155 · **Původní název:** `test_cleanup_expired_tokens_removes_old`

**Příprava:** Uživatel; dva tokeny `RefreshToken` s náhodnou syntetickou hodnotou: prošlý před 10 dny a platný ještě 25 dní; [`cleanup_expired_tokens`](../backend/uklid-dat.md#symbol-8d61936e47386376) s `days_grace=7`.

**Požadovaný assert contract:** Prošlý token už nejde načíst, platný ano.

**Meze:** Hranici přesně 7 dní test nezkouší. Úklid na konci testu jen po splnění asercí. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úklid záznamů a tokenů, ne glykemické hodnoty).

<a id="symbol-415b91b1bb978f03"></a>
#### 4. Úklid ponechá token prošlý před 3 dny (v ochranné lhůtě 7 dní)

**ID:** `SYMBOL-415b91b1bb978f03` · **Funkce:** `203–233` · **Dekorátor:** ř. 202 · **Původní název:** `test_cleanup_expired_tokens_keeps_within_grace`

**Příprava:** Uživatel; token prošlý před 3 dny; `cleanup_expired_tokens(days_grace=7)`.

**Požadovaný assert contract:** Token jde dál načíst.

**Meze:** Jedna hodnota uvnitř lhůty. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úklid záznamů a tokenů, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-cleanup"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_cleanup.py` · **Umístění:** `1–233` · **Role:** registrační kořen

Registrační kořen modulu `test_cleanup.py` (233 řádků). Nemá `pytestmark`. Importuje `uuid`, časové typy, `pytest`, `delete` ze SQLAlchemy, úklidové funkce, modely `MealEvent`, `RefreshToken` a `User` a `hash_password`. Definuje autouse fixture [`_always_fresh_pool`](#symbol-fed8399f92536f7d), pomocníka [`_create_committed_user`](#symbol-8d05605b4ec84466) a čtyři asynchronní případy s `@pytest.mark.asyncio`. Docstring vysvětluje použití `committed_db` a odkazuje na ZADANI.md oddíl 28.3; zadání se nečetlo.

<a id="symbol-fed8399f92536f7d"></a>
#### `_always_fresh_pool`

**ID:** `SYMBOL-fed8399f92536f7d` · **Umístění:** `26–38` · **Dekorátor:** ř. 25 · **Role:** pomocná definice

Autouse fixture `@pytest.fixture(autouse=True)`. Tělo má jen docstring; jejím jediným účinkem je, že žádá fixture `fresh_engine_pool` z `conftest.py`. Docstring vysvětluje past „Task … attached to a different loop“ a odkazuje na vysvětlení u `fresh_engine_pool`, které se zde nečetlo. Jako parametr ji nežádá žádný ze 4 případů; působí jako autouse.

<a id="symbol-8d05605b4ec84466"></a>
#### `_create_committed_user`

**ID:** `SYMBOL-8d05605b4ec84466` · **Umístění:** `43–55` · **Role:** pomocná definice

Vstup: session. Vytvoří `User` s náhodným syntetickým e-mailem a jménem, hashem testovacího hesla přes `hash_password` (hodnoty se neopisují), `is_active=True` a `is_admin=False`, přidá ho, commitne a obnoví. Výstup: uživatel. Podle výskytu jména ve zdroji ho používá všech 4 případů modulu.

## Modul 5: `test_config_secrets.py`

**Zdroj:** `backend/tests/test_config_secrets.py`

Serverový modul AUDIT-FIX 2026-07 (úloha 6.1) hlídá validaci slabých sekretů v [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) bez databáze: v produkci start s pojmenovanou chybou validace, ve vývoji jen varování v logu. Konstanty `STRONG_JWT`, `STRONG_ADMIN`, `STRONG_DB_URL` a `LIVE_WEAK_JWT` jsou testovací hodnoty; neopisují se. Podle komentáře je slabý klíč vymyšlený a nese stejný vzor jako dřívější vývojová hodnota. Nastavení skládá [`make_settings`](#symbol-0c1826319bc11cf4) s `_env_file=None`. Fixture [`setup_schema`](#symbol-e851dbc4b40310b5) přepisuje přípravu PostgreSQL z `conftest.py`. Případy jsou metody tříd [`TestProductionFailFast`](#symbol-5ea9388c6e2d142a) a [`TestDevelopmentWarnsOnly`](#symbol-910b03c5defce4d0), synchronní; jménem žádají jen vestavěnou fixture `caplog`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture `conftest.py` popisuje přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md); v tomto balíku se `conftest.py` nečetl. Zmrazená identita `SYMBOL-49033223d8c462c9` (`TestProductionFailFast.test_prazdne_admin_password`, zmrazený rozsah 82–84) na revizi `472c9978d` neexistuje; zůstává nevyřešená a nemá zde kotvu. Současný případ na jejím místě je popsán níže jako nový symbol mimo zmrazený inventář. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-bfe726cb416f08d5"></a>
#### 1. Produkce odmítne slabý JWT klíč tvaru dřívější vývojové hodnoty

**ID:** `SYMBOL-bfe726cb416f08d5` · **Funkce:** `61–65` · **Zmrazený rozsah (historie):** `59–63` · **Původní název:** `TestProductionFailFast.test_zivy_testovaci_jwt_odmitne_start`

**Příprava:** [`make_settings`](#symbol-0c1826319bc11cf4) s `jwt_secret_key=LIVE_WEAK_JWT` (vymyšlená hodnota delší než 32 znaků se vzory, které komentář jmenuje „lokalni“ a „test“; hodnota se neopisuje).

**Požadovaný assert contract:** Vznikne `ValidationError` a její text odpovídá `JWT_SECRET_KEY`.

**Meze:** Komentář to nazývá akceptačním kritériem úlohy 6.1 (backend nenastartuje); start aplikace se nespouští, jen konstrukce `Settings`. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-e33430d757dbb8ef"></a>
#### 2. Produkce odmítne JWT klíč se vzorem `-TEST-`

**ID:** `SYMBOL-e33430d757dbb8ef` · **Funkce:** `67–69` · **Zmrazený rozsah (historie):** `65–67` · **Původní název:** `TestProductionFailFast.test_jwt_se_vzorem_test`

**Příprava:** `make_settings` s 56znakovým klíčem složeným v testu, který obsahuje `-TEST-`.

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `JWT_SECRET_KEY`.

**Meze:** Jeden vzor; ostatní zakázané vzory se zde nečetly. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-4ed10588d8529b5b"></a>
#### 3. Produkce odmítne prázdný JWT klíč

**ID:** `SYMBOL-4ed10588d8529b5b` · **Funkce:** `71–73` · **Zmrazený rozsah (historie):** `69–71` · **Původní název:** `TestProductionFailFast.test_prazdny_jwt`

**Příprava:** `make_settings(jwt_secret_key="")`.

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `JWT_SECRET_KEY`.

**Meze:** Jen prázdný řetězec. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-73a869574e535c84"></a>
#### 4. Produkce odmítne JWT klíč kratší než 32 znaků

**ID:** `SYMBOL-73a869574e535c84` · **Funkce:** `75–78` · **Zmrazený rozsah (historie):** `73–76` · **Původní název:** `TestProductionFailFast.test_kratky_jwt`

**Příprava:** `make_settings` s vymyšleným 16znakovým klíčem bez zakázaného vzoru (hodnota se neopisuje).

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `32`.

**Meze:** Komentář odkazuje na minimum 32 znaků v `.env.example`, který se nečetl. Hranici 31 a 32 znaků test nezkouší. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-dba78d0485691fef"></a>
#### 5. Produkce odmítne známé slabé heslo správce

**ID:** `SYMBOL-dba78d0485691fef` · **Funkce:** `80–82` · **Zmrazený rozsah (historie):** `78–80` · **Původní název:** `TestProductionFailFast.test_admin_password_admin123`

**Příprava:** `make_settings` se slabým heslem správce ze jména testu (hodnota se zde neopisuje).

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `ADMIN_PASSWORD`.

**Meze:** Jedna hodnota. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-374bc5882f8fa7a0"></a>
#### 6. Produkce odmítne zástupné heslo správce s podtržítky

**ID:** `SYMBOL-374bc5882f8fa7a0` · **Funkce:** `91–95` · **Zmrazený rozsah (historie):** `86–90` · **Původní název:** `TestProductionFailFast.test_changeme_s_podtrzitky_z_env_example`

**Příprava:** `make_settings` se zástupným heslem ve tvaru z `.env.example` s podtržítky (hodnota se neopisuje).

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `changeme`.

**Meze:** Komentář uvádí normalizaci oddělovačů `_` a `-`; test dokládá jen tento jeden tvar. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-e44bffb9062efa28"></a>
#### 7. Produkce odmítne připojovací řetězec se známým výchozím heslem DB

**ID:** `SYMBOL-e44bffb9062efa28` · **Funkce:** `97–102` · **Zmrazený rozsah (historie):** `92–97` · **Původní název:** `TestProductionFailFast.test_db_heslo_znamy_default`

**Příprava:** `make_settings` s připojovacím řetězcem, v němž je heslo DB shodné se jménem uživatele (podle komentáře známý default; hodnota se neopisuje).

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `DATABASE_URL`.

**Meze:** Komentář uvádí, že seznam známých hodnot je od 3. 11. 2026 seznam otisků (F0 E); obsah seznamu se nečetl. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-1a7a2584315a26df"></a>
#### 8. Připojovací řetězec bez hesla validaci nezastaví

**ID:** `SYMBOL-1a7a2584315a26df` · **Funkce:** `104–109` · **Zmrazený rozsah (historie):** `99–104` · **Původní název:** `TestProductionFailFast.test_db_url_bez_hesla_projde`

**Příprava:** `make_settings` s připojovacím řetězcem bez hesla (podle komentáře například peer auth; hodnota se neopisuje).

**Požadovaný assert contract:** Nastavení vznikne a `settings.environment == "production"`.

**Meze:** Kontroluje jen, že nevznikne výjimka. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-2e1172879dfc7a0a"></a>
#### 9. Produkce odmítne slabý klíč stavového API, je-li nastavený

**ID:** `SYMBOL-2e1172879dfc7a0a` · **Funkce:** `111–113` · **Zmrazený rozsah (historie):** `106–108` · **Původní název:** `TestProductionFailFast.test_status_api_key_slaby_kdyz_nastaveny`

**Příprava:** `make_settings` se slabým klíčem stavového API se vzorem `changeme` (hodnota se neopisuje).

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `STATUS_API_KEY`.

**Meze:** Jedna hodnota. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-e9d4999d1743fb75"></a>
#### 10. Prázdný klíč stavového API start neblokuje

**ID:** `SYMBOL-e9d4999d1743fb75` · **Funkce:** `115–119` · **Zmrazený rozsah (historie):** `110–114` · **Původní název:** `TestProductionFailFast.test_status_api_key_prazdny_smi`

**Příprava:** `make_settings(status_api_key="")`.

**Požadovaný assert contract:** `settings.status_api_key == ""`.

**Meze:** Komentář uvádí, že prázdný klíč znamená odmítnutí endpointu (401); to se neověřuje. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-f897098f6187d050"></a>
#### 11. Chyba validace jmenuje oba slabé sekrety najednou

**ID:** `SYMBOL-f897098f6187d050` · **Funkce:** `121–126` · **Zmrazený rozsah (historie):** `116–121` · **Původní název:** `TestProductionFailFast.test_hlaska_vyjmenuje_vsechny_slabe_sekrety`

**Příprava:** `make_settings` se slabým JWT klíčem a slabým heslem správce.

**Požadovaný assert contract:** Text výjimky obsahuje `JWT_SECRET_KEY` i `ADMIN_PASSWORD`.

**Meze:** Název říká „všechny“; test kombinuje dva sekrety. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-f5e4ca6f3b0d66fd"></a>
#### 12. Prostředí `Production` s velkým písmenem se chová jako produkce

**ID:** `SYMBOL-f5e4ca6f3b0d66fd` · **Funkce:** `128–130` · **Zmrazený rozsah (historie):** `123–125` · **Původní název:** `TestProductionFailFast.test_environment_case_insensitive`

**Příprava:** `make_settings(environment="Production", …)` se slabým heslem správce.

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `ADMIN_PASSWORD`.

**Meze:** Jedna varianta zápisu. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-90b0b3e87f9fb055"></a>
#### 13. Prostředí `prod` se chová jako produkce

**ID:** `SYMBOL-90b0b3e87f9fb055` · **Funkce:** `132–134` · **Zmrazený rozsah (historie):** `127–129` · **Původní název:** `TestProductionFailFast.test_environment_prod_alias`

**Příprava:** `make_settings(environment="prod", …)` se slabým heslem správce.

**Požadovaný assert contract:** `ValidationError` s textem odpovídajícím `ADMIN_PASSWORD`.

**Meze:** Jeden alias. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-e1522b480ce93923"></a>
#### 14. Silné výchozí sekrety v produkci projdou

**ID:** `SYMBOL-e1522b480ce93923` · **Funkce:** `136–139` · **Zmrazený rozsah (historie):** `131–134` · **Původní název:** `TestProductionFailFast.test_silne_sekrety_projdou`

**Příprava:** `make_settings()` bez přepisů.

**Požadovaný assert contract:** `settings.environment == "production"` a `settings.jwt_secret_key == STRONG_JWT`.

**Meze:** Hodnoty se neopisují; stav ostatních polí se nekontroluje. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-ac7ae86371e3a9fa"></a>
#### 15. Ve vývoji slabé sekrety nezastaví vznik nastavení, jen varují

**ID:** `SYMBOL-ac7ae86371e3a9fa` · **Funkce:** `146–158` · **Zmrazený rozsah (historie):** `141–153` · **Původní název:** `TestDevelopmentWarnsOnly.test_slabe_sekrety_nespadnou_jen_varuji`

**Příprava:** `caplog` na úrovni WARNING pro logger `glucobite.config`; `make_settings` s `environment="development"`, slabým JWT klíčem a slabým heslem správce.

**Požadovaný assert contract:** `settings.environment == "development"`; text logu obsahuje `SLABE SEKRETY`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD`.

**Meze:** Komentář to přirovnává ke stavu dev serveru; to se neověřuje. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-6865ba9e8b917105"></a>
#### 16. Varování o slabém klíči neobsahuje hodnotu klíče

**ID:** `SYMBOL-6865ba9e8b917105` · **Funkce:** `160–163` · **Zmrazený rozsah (historie):** `155–158` · **Původní název:** `TestDevelopmentWarnsOnly.test_hodnota_sekretu_neunikne_do_logu`

**Příprava:** `caplog` jako v případu 15; `make_settings` ve vývoji se slabým JWT klíčem.

**Požadovaný assert contract:** `LIVE_WEAK_JWT` není v textu logu.

**Meze:** Kontroluje celý řetězec hodnoty; části hodnoty ani jiné loggery ne. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="symbol-9f5bd066b5aa88f0"></a>
#### 17. Silné sekrety ve vývoji nevyvolají varování

**ID:** `SYMBOL-9f5bd066b5aa88f0` · **Funkce:** `165–168` · **Zmrazený rozsah (historie):** `160–163` · **Původní název:** `TestDevelopmentWarnsOnly.test_silne_sekrety_bez_varovani`

**Příprava:** `caplog` jako v případu 15; `make_settings(environment="development")`.

**Požadovaný assert contract:** `SLABE SEKRETY` není v textu logu.

**Meze:** Jen tento řetězec; jiná varování test nekontroluje. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

<a id="novy-symbol-testproductionfailfast-test-prazdne-admin-password-smi-vv-s5"></a>
#### Nový symbol mimo zmrazený inventář: Prázdné heslo správce v produkci start neblokuje

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `84–89` · **Původní název:** `TestProductionFailFast.test_prazdne_admin_password_smi_vv_s5`

**Příprava:** `make_settings(admin_password="")`.

**Požadovaný assert contract:** `settings.admin_password == ""`.

**Meze:** Komentář (VV-S5, 29. 10. 2026, rozhodnutí majitele z 28. 10.) uvádí, že prázdné heslo znamená žádného založeného správce a správcem je první registrovaný účet, a že dřív validace selhala; test kontroluje jen vznik nastavení. Nahrazuje zmrazenou identitu `SYMBOL-49033223d8c462c9` (`test_prazdne_admin_password`), která na HEAD neexistuje; alias se nezakládá. Vazba: bez CALC karty (případ kontroluje validaci konfigurace a slabé sekrety, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-config-secrets"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_config_secrets.py` · **Umístění:** `1–168` · **Role:** registrační kořen

Registrační kořen modulu `test_config_secrets.py` (168 řádků). Nemá `pytestmark`. Importuje `logging`, `pytest`, `ValidationError` a `config.Settings`; definuje fixture [`setup_schema`](#symbol-e851dbc4b40310b5), čtyři konstanty testovacích hodnot (neopisují se), pomocníka [`make_settings`](#symbol-0c1826319bc11cf4) a dvě třídy `Test*` se synchronními případy. Sběr metod tříd řídí `python_classes = Test*` a `python_functions = test_*` v `backend/pytest.ini`. Docstring popisuje běh bez DB; jde o pokyn, ne o běh.

<a id="symbol-e851dbc4b40310b5"></a>
#### `setup_schema`

**ID:** `SYMBOL-e851dbc4b40310b5` · **Umístění:** `25–27` · **Dekorátor:** ř. 24 · **Role:** pomocná definice

Fixture `@pytest.fixture(scope="session")` se jménem session fixture z `backend/tests/conftest.py`. Jen `yield`; podle docstringu modulu nahrazuje přípravu tabulek v testovací DB, aby modul nevyžadoval PostgreSQL. Jako parametr ji nežádá žádný ze 17 případů.

<a id="symbol-0c1826319bc11cf4"></a>
#### `make_settings`

**ID:** `SYMBOL-0c1826319bc11cf4` · **Umístění:** `42–54` · **Zmrazený rozsah (historie):** `40–52` · **Role:** pomocná definice

Vstup: klíčové přepisy. Sestaví argumenty `_env_file=None`, `environment="production"`, silné testovací hodnoty `database_url`, `jwt_secret_key` a `admin_password` (neopisují se) a prázdné `status_api_key` a `garmin_encryption_key`; přepisy je nahradí. Výstup: `Settings(**kwargs)`; výjimka validace projde ven. Docstring: nastavení bez `.env`, argumenty přebijí proměnné prostředí. Podle výskytu jména ve zdroji ho používá všech 17 případů modulu.

<a id="symbol-5ea9388c6e2d142a"></a>
#### `TestProductionFailFast`

**ID:** `SYMBOL-5ea9388c6e2d142a` · **Umístění:** `60–139` · **Zmrazený rozsah (historie):** `58–134` · **Role:** pomocná definice

Třída sběru `Test*` pro produkční prostředí. Seskupuje případy 1–14 a nový symbol `test_prazdne_admin_password_smi_vv_s5`; vlastní stav, `setup` ani fixture nemá.

<a id="symbol-910b03c5defce4d0"></a>
#### `TestDevelopmentWarnsOnly`

**ID:** `SYMBOL-910b03c5defce4d0` · **Umístění:** `145–168` · **Zmrazený rozsah (historie):** `140–163` · **Role:** pomocná definice

Třída sběru `Test*` pro vývojové prostředí. Seskupuje případy 15–17, které žádají vestavěnou fixture `caplog`; vlastní stav nemá.

## Modul 6: `test_conftest_hermeticky_jwt_2026_09_21.py`

**Zdroj:** `backend/tests/test_conftest_hermeticky_jwt_2026_09_21.py`

Serverový modul z 21. 9. 2026 hlídá, že testy podepisují tokeny vždy testovacím tajemstvím z `tests/conftest.py`. Podle docstringu nastavoval `conftest.py` klíč `JWT_SECRET_KEY` přes `setdefault`, takže v produkčním kontejneru brány K2 se testovací tokeny podepisovaly produkčním tajemstvím. Importuje `tests.conftest` jako modul a čte jeho atribut `TEST_JWT_SECRET_KEY` a zdrojový text; `conftest.py` se v tomto balíku nečetl. Příprava závisí na fixture `client` a `test_user` z `backend/tests/conftest.py`; popisuje je přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md) ([`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f)), v tomto balíku se nečetly. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní případ má dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 1 z 1).

### Dohledatelné test cases

<a id="symbol-5a70c65086a9b5bf"></a>
#### 1. Prostředí i nastavení aplikace nesou testovací tajemství z `conftest.py`

**ID:** `SYMBOL-5a70c65086a9b5bf` · **Funkce:** `30–32` · **Původní název:** `test_prostredi_i_settings_nesou_testovaci_tajemstvi`

**Příprava:** Import `tests.conftest` a `config.settings`.

**Požadovaný assert contract:** `os.environ["JWT_SECRET_KEY"] == conftest.TEST_JWT_SECRET_KEY` a `settings.jwt_secret_key == conftest.TEST_JWT_SECRET_KEY`.

**Meze:** Hodnota tajemství se nečetla ani neopisuje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tajemství pro podpis tokenů v testech, ne glykemické hodnoty).

<a id="symbol-e764e686880ac24b"></a>
#### 2. Zdroj `conftest.py` nastavuje tajemství přiřazením, ne přes `setdefault`

**ID:** `SYMBOL-e764e686880ac24b` · **Funkce:** `35–39` · **Původní název:** `test_conftest_nastavuje_tajemstvi_natvrdo_ne_setdefault`

**Příprava:** Text souboru `conftest.__file__` (UTF-8).

**Požadovaný assert contract:** Text obsahuje `os.environ["JWT_SECRET_KEY"] = TEST_JWT_SECRET_KEY` a neobsahuje `setdefault("JWT_SECRET_KEY"`.

**Meze:** Textová kontrola zdroje; komentáře se neodstraňují. Mutaci z docstringu (návrat `setdefault` a jiná hodnota v prostředí) test nespouští. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tajemství pro podpis tokenů v testech, ne glykemické hodnoty).

<a id="symbol-89f5ced85b865a9c"></a>
#### 3. Token z přihlášení jde dekódovat testovacím tajemstvím

**ID:** `SYMBOL-89f5ced85b865a9c` · **Funkce:** `43–51` · **Dekorátor:** ř. 42 · **Původní název:** `test_token_z_loginu_se_overi_testovacim_tajemstvim`

**Příprava:** HTTP klient `client` a uživatel `test_user` z `conftest.py`; POST `/api/v1/auth/login` s e-mailem uživatele a testovacím heslem (hodnota se neopisuje).

**Požadovaný assert contract:** Stav 200; `access_token` dekóduje `jwt.decode` s `conftest.TEST_JWT_SECRET_KEY` a algoritmem `HS256` a `str(claims["sub"]) == str(test_user.id)`.

**Meze:** Že heslo odpovídá uživateli z `conftest.py`, se nečetlo. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tajemství pro podpis tokenů v testech, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-conftest-hermeticky-jwt-2026-09-21"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_conftest_hermeticky_jwt_2026_09_21.py` · **Umístění:** `1–51` · **Role:** registrační kořen

Registrační kořen modulu `test_conftest_hermeticky_jwt_2026_09_21.py` (51 řádků). Nemá `pytestmark`. Importuje `os`, `pytest`, `jwt` z `jose`, `config.settings` a `tests.conftest` jako modul. Vlastní pomocné definice nemá; definuje tři případy, třetí asynchronní s `@pytest.mark.asyncio`. Docstring uvádí mutaci, na kterou má test zčervenat; jde o tvrzení autora, zde se nic nemutuje.

## Modul 7: `test_conftest_jen_test_db_2026_09_28.py`

**Zdroj:** `backend/tests/test_conftest_jen_test_db_2026_09_28.py`

Serverový modul N4 / SO-NEW-06 (28. 9. 2026) hlídá, že `tests/conftest.py` smí mazat jen databázi `glucobite_test`. Podle docstringu dělá session fixture `setup_schema` z `conftest.py` nad DB z `TEST_DATABASE_URL` ukončení spojení, `drop_all` a `create_all` a do 28. 9. 2026 jméno DB nekontrolovala. Pomocník [`_sber`](#symbol-f1c29f517b15437d) spouští v podprocesu `pytest --collect-only` nad malým modulem s nedosažitelnou adresou DB; dva případy čtou zdrojový text `conftest.py`; případ, který porovnával pravidlo s kopií [`_proc_neni_testovaci_db`](../provoz/benchmark-reportu-90-dni.md#symbol-49c4d6625ec78afc) ve skriptu benchmarku reportu, je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Testovací heslo v adrese se neopisuje. Případy jsou synchronní a jménem žádají jen parametry. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture `conftest.py` popisuje přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md); v tomto balíku se `conftest.py` nečetl. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

### Dohledatelné test cases

<a id="symbol-b247f16687eff6e5"></a>
#### 1. Sběr testů s netestovacím jménem DB skončí chybou dřív, než se cokoli sebere

**ID:** `SYMBOL-b247f16687eff6e5` · **Funkce:** `48–56` · **Dekorátor:** ř. 41–47 · **Původní název:** `test_netestovaci_db_se_zastavi_pred_pripojenim`

**Příprava:** Parametrizace `db_cast` s pěti hodnotami (pět instancí): `glucobite`, `postgres`, `glucobite_test_kopie`, `glucobite_test` s parametrem `options` a prázdné jméno; [`_sber`](#symbol-f1c29f517b15437d) v podprocesu.

**Požadovaný assert contract:** Kód ukončení není 0; výstup obsahuje `odmítá TEST_DATABASE_URL`, neobsahuje testovací heslo z adresy ani `collected`.

**Meze:** Docstring uvádí, že s původním `conftest.py` by sběr nad `glucobite` skončil kódem 0; zde se nic nespouští. Podproces čeká nejvýš 150 s; hostitel `127.0.0.1:1` je nedosažitelný záměrně. Vazba: bez CALC karty (případ kontroluje pojistku testovací databáze, ne glykemické hodnoty).

<a id="symbol-824a3f4471f8a4e6"></a>
#### 2. Sběr testů s DB `glucobite_test` projde

**ID:** `SYMBOL-824a3f4471f8a4e6` · **Funkce:** `59–62` · **Původní název:** `test_glucobite_test_projde`

**Příprava:** `_sber("glucobite_test")`.

**Požadovaný assert contract:** Kód ukončení je 0 a výstup neobsahuje `odmítá TEST_DATABASE_URL`.

**Meze:** Jde jen o sběr (`--collect-only`); připojení k DB se nezkouší. Vazba: bez CALC karty (případ kontroluje pojistku testovací databáze, ne glykemické hodnoty).

<a id="symbol-f61389469c27d60a"></a>
#### 3. Kontrola jména DB je v `conftest.py` dřív než přepis adresy, import aplikace a engine

**ID:** `SYMBOL-f61389469c27d60a` · **Funkce:** `65–70` · **Původní název:** `test_kontrola_je_pred_engine_a_importem_app`

**Příprava:** Text `backend/tests/conftest.py`.

**Požadovaný assert contract:** Index řetězce `_duvod_odmitnuti_db = _proc_neni_testovaci_db(_TEST_DB)` je menší než index `os.environ["DATABASE_URL"] = _TEST_DB`, `from main import app` i `_test_engine = create_async_engine(`.

**Meze:** Poloha v textu; řetězce by se našly i v komentářích. `conftest.py` se zde nečetl. Vazba: bez CALC karty (případ kontroluje pojistku testovací databáze, ne glykemické hodnoty).

<a id="symbol-d0d555db89cc57b3"></a>
#### 4. Mezi seznamem povolených DB a přepisem adresy není čtení prostředí

**ID:** `SYMBOL-d0d555db89cc57b3` · **Funkce:** `73–77` · **Původní název:** `test_zadny_unikovy_prepinac`

**Příprava:** Text `conftest.py`; výřez od `POVOLENE_TEST_DB` po `os.environ["DATABASE_URL"] = _TEST_DB`.

**Požadovaný assert contract:** Výřez neobsahuje `getenv` ani `os.environ`.

**Meze:** Jen tento výřez; únikový přepínač mimo něj test nehledá. Vazba: bez CALC karty (případ kontroluje pojistku testovací databáze, ne glykemické hodnoty).

<a id="symbol-360700f3df2f12fe"></a>
#### 5. Přesunuto do soukromé části testu

**ID:** `SYMBOL-360700f3df2f12fe` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_shoda_s_benchmarkem_ops07`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_conftest_jen_test_db_2026_09_28.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-conftest-jen-test-db-2026-09-28"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_conftest_jen_test_db_2026_09_28.py` · **Umístění:** `1–83` · **Role:** registrační kořen

Registrační kořen modulu `test_conftest_jen_test_db_2026_09_28.py` (83 řádků). Nemá `pytestmark`. Importuje `os`, `subprocess`, `sys`, `Path` a `pytest`; konstanty `_BACKEND` (adresář backendu) a `_CIL` (cesta malého modulu ke sběru). Definuje pomocníka [`_sber`](#symbol-f1c29f517b15437d) a čtyři synchronní případy, jeden parametrizovaný. Seznam adres `_URL`, import `tests.conftest` a případ proti benchmarku jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Docstring uvádí, že se nic nepřipojuje, protože podprocesy míří na `127.0.0.1:1`.

<a id="symbol-f1c29f517b15437d"></a>
#### `_sber`

**ID:** `SYMBOL-f1c29f517b15437d` · **Umístění:** `30–38` · **Role:** pomocná definice

Vstup: jméno DB. Zkopíruje prostředí, nastaví `TEST_DATABASE_URL` na adresu s uživatelem `u`, testovacím heslem (neopisuje se), hostitelem `127.0.0.1`, portem 1 a daným jménem DB a spustí `sys.executable -m pytest -q -p no:cacheprovider --collect-only` nad `_CIL` v adresáři backendu se zachyceným textovým výstupem a časovým limitem 150 s. Výstup: `CompletedProcess`. Účinek: podproces pytest. Podle výskytu jména ve zdroji ho používá 2 z 5 případů modulu (č. 1, 2).

## Modul 8: `test_consent_acceptance.py`

**Zdroj:** `backend/tests/test_consent_acceptance.py`

Serverový modul akceptačních testů souhlasů (priorita 1 z 10, koncept 4.3) hlídá přes HTTP klienta a testovací DB příjem dat podle souhlasu `care_analytics` při `consent_enforced=True` (nastavené přes `monkeypatch`), výběr trénovacích dat podle `model_training` ([`eligible_training_user_ids`](../backend/souhlasy-brany.md#symbol-25425b3d816a407a), [`is_training_eligible`](../backend/souhlasy-brany.md#symbol-a18abe023e798138)), ověření verze a otisku textu, opětovný souhlas, export, hlášení pádu, konfigurační pojistku registrace v [`Settings`](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) a odvolání s výmazem artefaktů ([`register_artifact`](../backend/training-suppression.md#symbol-73ad1ff8c44302c1), [`suppress_subject`](../backend/training-suppression.md#symbol-8d6a1ed4cd62af63)). Podle docstringu se neověřuje, že se produkce přepne. Příprava závisí na fixture `db` a `client` z `backend/tests/conftest.py`; popisuje je přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md) ([`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42)), v tomto balíku se nečetly. Popis přípravy vychází jen z volání v testu a z docstringu. Vlastní fixture [`user_a`](#symbol-7312105b31113df9) a [`user_b`](#symbol-2ab2908e70e9b619) zakládají dva účty s testovacím heslem `_PW` a syntetickými e-maily; hodnoty se neopisují. Autouse fixture [`_reset_rate_limit`](#symbol-4dc69453247116d3) maže stav omezovače požadavků. Asynchronní případy mají dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 14 ze 14). Soubor se od zmrazeného pinu změnil, rozsahy všech zmrazených identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-26490b2fa3ff2f9d"></a>
#### 1. Při vynucených souhlasech bez `care_analytics` server odmítne glykémii, dávku i jídlo (403)

**ID:** `SYMBOL-26490b2fa3ff2f9d` · **Funkce:** `92–101` · **Dekorátor:** ř. 91 · **Původní název:** `test_1_ingest_fail_closed_without_consent`

**Příprava:** `settings.consent_enforced` nastaveno na `True`; přihlášení [`user_a`](#symbol-7312105b31113df9) přes [`_login`](#symbol-d003a2518c20b756); POST `/api/v1/glucose/readings/` s [`_reading`](#symbol-ef2aab9c41eaac0e), `/api/v1/insulin/doses/` s [`_dose`](#symbol-a2298c8eeee2d025) a `/api/v1/meal-events/` s [`_meal`](#symbol-40ecca90c8493661).

**Požadovaný assert contract:** Všechny tři odpovědi mají stav 403.

**Meze:** Obsah odpovědi ani to, že se nic neuložilo, test nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-1895bcb355b587bf"></a>
#### 2. Po udělení `care_analytics` server glykémii přijme (201)

**ID:** `SYMBOL-1895bcb355b587bf` · **Funkce:** `105–112` · **Dekorátor:** ř. 104 · **Původní název:** `test_1_ingest_allowed_with_care_analytics`

**Příprava:** Vynucené souhlasy; přihlášení; POST `/api/v1/consents` s účelem `care_analytics`; POST glykémie.

**Požadovaný assert contract:** Udělení má stav 200 nebo 201, glykémie 201.

**Meze:** Jen glykémie; dávku a jídlo případ nezkouší. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-9b1319a9c62c8d59"></a>
#### 3. Bez vynucení souhlasů server přijme glykémii i bez souhlasu

**ID:** `SYMBOL-9b1319a9c62c8d59` · **Funkce:** `116–120` · **Dekorátor:** ř. 115 · **Původní název:** `test_1_ingest_open_when_not_enforced`

**Příprava:** Bez nastavení `consent_enforced`; přihlášení; POST glykémie.

**Požadovaný assert contract:** Stav 201.

**Meze:** Spoléhá na výchozí `consent_enforced` v testovacím nastavení, které se zde nečetlo (docstring: výchozí stav před betou). Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-44108cf08881f791"></a>
#### 4. Bez `model_training` fungují základní funkce (glykémie a dávka 201)

**ID:** `SYMBOL-44108cf08881f791` · **Funkce:** `126–135` · **Dekorátor:** ř. 125 · **Původní název:** `test_2_base_functions_independent_of_model_training`

**Příprava:** Vynucené souhlasy; udělení `care_analytics` (stav se nekontroluje); `model_training` záměrně neudělen.

**Požadovaný assert contract:** POST glykémie i dávky mají stav 201.

**Meze:** Jídlo případ nezkouší. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-ad8ec1251cf7b062"></a>
#### 5. Účet bez souhlasu `model_training` není ve výběru trénovacích dat

**ID:** `SYMBOL-ad8ec1251cf7b062` · **Funkce:** `141–148` · **Dekorátor:** ř. 140 · **Původní název:** `test_3_refusing_account_never_in_training_selection`

**Příprava:** [`user_a`](#symbol-7312105b31113df9) udělí `model_training` přes API (stav se nekontroluje); [`user_b`](#symbol-2ab2908e70e9b619) nic; [`eligible_training_user_ids`](../backend/souhlasy-brany.md#symbol-25425b3d816a407a) nad `db`.

**Požadovaný assert contract:** ID uživatele A ve výběru je, ID uživatele B není.

**Meze:** Název tvrdí „nikdy“; test dokládá jeden účet bez souhlasu. Že API a `db` sdílejí stejnou transakci, se nečetlo. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-2bc98f8314051c5c"></a>
#### 6. Po odvolání `model_training` není účet ve výběru

**ID:** `SYMBOL-2bc98f8314051c5c` · **Funkce:** `152–162` · **Dekorátor:** ř. 151 · **Původní název:** `test_3_revoked_training_excluded`

**Příprava:** Udělení `model_training` a POST `/api/v1/consents/model_training/revoke` (stavy se nekontrolují).

**Požadovaný assert contract:** ID uživatele A není ve výsledku `eligible_training_user_ids(db)` a [`is_training_eligible`](../backend/souhlasy-brany.md#symbol-a18abe023e798138) vrátí `False`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-a65200504adcfa5b"></a>
#### 7. Po udělení `model_training` je účet zařaditelný a stav nese verzi 1

**ID:** `SYMBOL-a65200504adcfa5b` · **Funkce:** `168–185` · **Dekorátor:** ř. 167 · **Původní název:** `test_4_grant_enables_inclusion_with_lineage`

**Příprava:** Udělení `model_training` s `version` 1.

**Požadovaný assert contract:** Udělení 200 nebo 201; `is_training_eligible` `True`; ID ve výběru; GET `/api/v1/consents` má u `model_training` `status` `granted` a `version` 1.

**Meze:** Komentář uvádí plnou historii v `audit_logs`; tu test nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-1009b4fe99486e30"></a>
#### 8. Podvržený otisk textu i neexistující verze souhlasu skončí 409, správná verze projde

**ID:** `SYMBOL-1009b4fe99486e30` · **Funkce:** `191–220` · **Dekorátor:** ř. 190 · **Původní název:** `test_7_forged_or_stale_version_hash_rejected`

**Příprava:** Do `db` přidá aktivní `ConsentVersion` pro `care_analytics`, verze 1, se syntetickým otiskem textu, `cs`; přihlášení.

**Požadovaný assert contract:** Udělení s verzí 1 a otiskem `FORGED` má 409; s verzí 999 má 409; s verzí 1 a správným otiskem 200 nebo 201; GET ukáže `granted` a verzi 1.

**Meze:** Docstring: bez aktivní verze v DB je udělení zpětně kompatibilní; to test nezkouší. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-16eef111925ea039"></a>
#### 9. Export dat ve formátu JSON obsahuje souhlasy uživatele

**ID:** `SYMBOL-16eef111925ea039` · **Funkce:** `226–235` · **Dekorátor:** ř. 225 · **Původní název:** `test_9_export_includes_consent_history`

**Příprava:** Udělení `model_training`; GET `/api/v1/data/export?format=json`.

**Požadovaný assert contract:** Stav 200; text odpovědi obsahuje `user_consents`, `model_training` a `granted`.

**Meze:** Hledání podřetězců v celém textu, ne struktura exportu; „historii“ (víc záznamů) test nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-df401fb6e8d5e0a2"></a>
#### 10. Bez souhlasu `crash_reports` se hlášení pádu potlačí, po udělení přijme

**ID:** `SYMBOL-df401fb6e8d5e0a2` · **Funkce:** `241–258` · **Dekorátor:** ř. 240 · **Původní název:** `test_10_crash_optout_respected`

**Příprava:** Vynucené souhlasy; přihlášení; POST `/api/v1/crash-report` s verzí aplikace a chybou; potom udělení `crash_reports` a druhé hlášení.

**Požadovaný assert contract:** Obě odpovědi mají 200; první zpráva (malými písmeny) obsahuje `suppress`, druhá ne.

**Meze:** Zda se hlášení uložilo nebo odeslalo, test nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-9d3f46c47ea6ba00"></a>
#### 11. Anonymní hlášení pádu bez tokenu projde (200)

**ID:** `SYMBOL-9d3f46c47ea6ba00` · **Funkce:** `262–268` · **Dekorátor:** ř. 261 · **Původní název:** `test_10_crash_anonymous_still_works`

**Příprava:** POST `/api/v1/crash-report` bez autorizace.

**Požadovaný assert contract:** Stav 200.

**Meze:** Obsah odpovědi se nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-85b74c36819838f2"></a>
#### 12. Veřejná registrace bez vynucených souhlasů zastaví vznik nastavení

**ID:** `SYMBOL-85b74c36819838f2` · **Funkce:** `273–303` · **Původní název:** `test_1_config_guard_registration_requires_consent`

**Příprava:** `Settings` ve vývoji se `study_mode=False`: registrace zapnutá bez vynucených souhlasů; registrace s vynucenými souhlasy a ověřením e-mailu; registrace vypnutá.

**Požadovaný assert contract:** První kombinace vyhodí výjimku; druhá a třetí vzniknou bez výjimky.

**Meze:** `pytest.raises(Exception)` přijme libovolnou výjimku a text se nekontroluje. `Settings` se tvoří bez `_env_file=None`, tedy čte prostředí; komentář proto pevně nastavuje `study_mode`. Požadavek na ověření e-mailu testuje podle komentáře jiný modul. Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-f2aa885e52fea921"></a>
#### 13. Vyšší aktivní verze textu vyžádá nový souhlas, opětovné udělení ho zhasne

**ID:** `SYMBOL-f2aa885e52fea921` · **Funkce:** `309–343` · **Dekorátor:** ř. 308 · **Původní název:** `test_8_purpose_change_requires_reconsent`

**Příprava:** Aktivní `ConsentVersion` verze 1 pro `care_analytics`; udělení verze 1; potom přidaná aktivní verze 2 a udělení verze 2 (otisky syntetické).

**Požadovaný assert contract:** Udělení mají 200 nebo 201. `needs_reconsent` je po prvním udělení `False`, po přidání verze 2 `True` a po druhém udělení `False` s `version` 2.

**Meze:** Verze 1 zůstává v testu aktivní vedle verze 2; výběr aktivní verze test dokládá jen tímto stavem. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-8f61d503fc68345a"></a>
#### 14. Odvolání `model_training` smaže evidovanou kopii datasetu a subjekt zmizí z nového datasetu

**ID:** `SYMBOL-8f61d503fc68345a` · **Funkce:** `358–389` · **Dekorátor:** ř. 357 · **Původní název:** `test_5_revocation_purges_persisted_artifacts`

**Příprava:** Udělení `model_training`; jedno měření z [`_cgm_row`](#symbol-72088963caf3f70a); pseudonymní ID subjektu; dataset `build_deid_dataset` zapsaný do `tmp_path` a evidovaný přes [`register_artifact`](../backend/training-suppression.md#symbol-73ad1ff8c44302c1) (`art-test-5`, jeden řádek); POST odvolání.

**Požadovaný assert contract:** Před odvoláním je subjekt v datasetu a soubor existuje; odvolání má 200 nebo 204; soubor už neexistuje a subjekt v novém datasetu není.

**Meze:** Docstring uvádí i označení artefaktu v registru jako smazaného; to test nekontroluje. Lhůtu výmazu (SLA) neměří. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

<a id="symbol-664da1f5b8867a17"></a>
#### 15. Potlačení subjektu drží subjekt mimo dataset i při uděleném souhlasu, dokud ho nový souhlas nevrátí

**ID:** `SYMBOL-664da1f5b8867a17` · **Funkce:** `395–430` · **Dekorátor:** ř. 394 · **Původní název:** `test_6_suppression_je_druha_brana_i_pri_granted_souhlasu`

**Příprava:** Udělení `model_training`; měření z [`_cgm_row`](#symbol-72088963caf3f70a); [`suppress_subject`](../backend/training-suppression.md#symbol-8d6a1ed4cd62af63) pro pseudonymní ID; potom [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) se `source="test"`.

**Požadovaný assert contract:** Uživatel je ve výběru `eligible_training_user_ids`, ale subjekt není v datasetu; po novém udělení subjekt v datasetu je.

**Meze:** Docstring uvádí přejmenování (SECOPS06 / Q23 A): obnovu zálohy test nedělá, kryje ji jiný modul. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje souhlasy a jejich dopad na příjem dat, ne výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-consent-acceptance"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_consent_acceptance.py` · **Umístění:** `1–430` · **Role:** registrační kořen

Registrační kořen modulu `test_consent_acceptance.py` (430 řádků). Nemá `pytestmark`. Importuje `uuid`, časové typy, `pytest`, `pytest_asyncio`, `config.settings`, `User` a `hash_password`; definuje konstantu `_PW` (testovací heslo, neopisuje se), tři fixture, pět pomocníků a 15 případů, z toho 14 asynchronních s `@pytest.mark.asyncio`. Docstring vyjmenuje testy 1–4 a tvrdí, že testy 5–10 jsou další fáze; modul ale obsahuje i testy 5, 6, 7, 8, 9 a 10 (případy 8–11 a 13–15); platí kód. Podle docstringu se ověřuje chování při `consent_enforced=True` v oddělené testovací DB, ne přepnutí produkce.

<a id="symbol-7312105b31113df9"></a>
#### `user_a`

**ID:** `SYMBOL-7312105b31113df9` · **Umístění:** `25–32` · **Dekorátor:** ř. 24 · **Role:** pomocná definice

Fixture `@pytest_asyncio.fixture` žádající `db` z `conftest.py`. Vytvoří aktivního uživatele bez práv správce se syntetickým e-mailem, jménem `consent_iso_a` a hashem `_PW` (hodnoty se neopisují), přidá ho a provede `flush`. Výstup: uživatel. Jménem ji žádá 13 z 15 případů (č. 1–10, 13, 14 a 15).

<a id="symbol-2ab2908e70e9b619"></a>
#### `user_b`

**ID:** `SYMBOL-2ab2908e70e9b619` · **Umístění:** `36–43` · **Dekorátor:** ř. 35 · **Role:** pomocná definice

Fixture `@pytest_asyncio.fixture` jako [`user_a`](#symbol-7312105b31113df9), se jménem `consent_iso_b` a jiným syntetickým e-mailem. Jménem ji žádá jen případ 5.

<a id="symbol-4dc69453247116d3"></a>
#### `_reset_rate_limit`

**ID:** `SYMBOL-4dc69453247116d3` · **Umístění:** `47–51` · **Dekorátor:** ř. 46 · **Role:** pomocná definice

Autouse fixture `@pytest.fixture(autouse=True)`. Importuje `middleware.rate_limit` a vyprázdní `_buckets` před `yield` i po něm. Jako parametr ji nežádá žádný z 15 případů; působí jako autouse.

<a id="symbol-d003a2518c20b756"></a>
#### `_login`

**ID:** `SYMBOL-d003a2518c20b756` · **Umístění:** `54–57` · **Role:** pomocná definice

Vstupy: klient a e-mail. POST `/api/v1/auth/login` s e-mailem a `_PW`; aserce stavu 200 se zprávou s e-mailem a textem odpovědi. Výstup: hlavička `Authorization` s tokenem `Bearer`. Podle výskytu jména ve zdroji ho používá 13 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 13, 14, 15).

<a id="symbol-ef2aab9c41eaac0e"></a>
#### `_reading`

**ID:** `SYMBOL-ef2aab9c41eaac0e` · **Umístění:** `60–66` · **Role:** pomocná definice

Výstup: slovník měření glykémie 6,1 mmol/l s aktuálním časem UTC, zdrojem `manual` a náhodným klíčem idempotence. Podle výskytu jména ve zdroji ho používá 4 z 15 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-a2298c8eeee2d025"></a>
#### `_dose`

**ID:** `SYMBOL-a2298c8eeee2d025` · **Umístění:** `69–77` · **Role:** pomocná definice

Výstup: slovník dávky 5,0 U typu `rapid` (`NovoRapid`) s aktuálním časem, zdrojem `manual` a náhodným klíčem idempotence. Jen vstup HTTP požadavku, ne výpočet. Podle výskytu jména ve zdroji ho používá 2 z 15 případů modulu (č. 1, 4).

<a id="symbol-40ecca90c8493661"></a>
#### `_meal`

**ID:** `SYMBOL-40ecca90c8493661` · **Umístění:** `80–86` · **Role:** pomocná definice

Výstup: slovník jídla s názvem `TestJidlo`, časem o hodinu dřív a 1,0 porce. Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 1).

<a id="symbol-72088963caf3f70a"></a>
#### `_cgm_row`

**ID:** `SYMBOL-72088963caf3f70a` · **Umístění:** `348–354` · **Role:** pomocná definice

Vstup: ID uživatele. Importuje `GlucoseReading` a vrátí jedno měření 6,0 mmol/l s aktuálním časem, zdrojem `libre2` a náhodným klíčem idempotence (podle docstringu, aby subjekt měl co extrahovat do datasetu). Podle výskytu jména ve zdroji ho používá 2 z 15 případů modulu (č. 14, 15).

## Modul 9: `test_consent_analytics_diagnostics_2026_08.py`

**Zdroj:** `backend/tests/test_consent_analytics_diagnostics_2026_08.py`

Serverový modul (2026-08) je regresní sada souhlasu `analytics_diagnostics` (volitelná diagnostika chyb). Docstring ji dělí na části A–G: klíč účelu, výchozí stav vypnuto, nezávislost na `CONSENT_ENFORCED`, výmaz při odvolání, text souhlasu, migrace 0066 a mobilní obrazovka. Pracuje s [`ConsentPurpose`](../backend/darovani-udaje-a-ucely.md#symbol-4c03296a8e85d8c8), [`is_valid_purpose`](../backend/darovani-udaje-a-ucely.md#symbol-834a38acfd5a1936), [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259), [`require_diagnostics_consent`](../backend/souhlasy-brany.md#symbol-271eec15b058de15), [`purge_diagnostics_for_user`](../backend/diagnostika-vymaz.md#symbol-b410c965204f72e4), [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) a [`AppErrorDeviceContext`](../backend/diagnostika-prijem.md#symbol-4c3cd428c79f4fc3). DB vrstvu nahrazují atrapy [`FakeDb`](#symbol-93910cd93ec0f0e9), [`FakeResult`](#symbol-764820225f355896), [`FakeNested`](#symbol-8a641310234eba29) a [`FakeAudit`](#symbol-8b537d116312137e); fixture [`setup_schema`](#symbol-8d220858b0fb5798) přepisuje přípravu PostgreSQL z `conftest.py`. Několik případů čte jako text `backend/consent_texts.json` ([`_texts`](#symbol-1203d74dadb96b58)), migraci 0066 načítá jako modul ([`_migration`](#symbol-bf60a82a502245a7)) a zdrojové soubory čte jako text; v tomto balíku se nečetly (přehled: [katalog souhlasů](../backend/souhlasy-katalog.md), [migrace 0062–0066](../backend/migrace-0062-0066.md)). Případy jménem žádají jen vestavěnou fixture `monkeypatch`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture `conftest.py` popisuje přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md); v tomto balíku se `conftest.py` nečetl. Asynchronní případy mají dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 11 z 11).

### Dohledatelné test cases

<a id="symbol-13ed4db07ca73e85"></a>
#### 1. Účel má přesný klíč `analytics_diagnostics` a je v číselníku

**ID:** `SYMBOL-13ed4db07ca73e85` · **Funkce:** `142–148` · **Původní název:** `test_a_purpose_key_is_exactly_analytics_diagnostics`

**Příprava:** Konstanta `PURPOSE`.

**Požadovaný assert contract:** `ConsentPurpose.ANALYTICS_DIAGNOSTICS.value == PURPOSE`, `PURPOSE in CONSENT_PURPOSES` a `is_valid_purpose(PURPOSE)` je pravdivé.

**Meze:** Docstring jmenuje klíč jako kontrakt s mobilem; mobilní strana se zde neověřuje. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-b1c006002f6f667e"></a>
#### 2. Brána diagnostiky a výčet účelů mají stejný klíč

**ID:** `SYMBOL-b1c006002f6f667e` · **Funkce:** `151–154` · **Původní název:** `test_a_gate_and_enum_agree_on_the_key`

**Příprava:** Import `ANALYTICS_DIAGNOSTICS_PURPOSE` z `utils.diagnostics_consent`.

**Požadovaný assert contract:** Konstanta se rovná `PURPOSE`.

**Meze:** Jen rovnost konstant. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-40b704f5c11049d2"></a>
#### 3. Prvních pět účelů zůstává ve stejném pořadí

**ID:** `SYMBOL-40b704f5c11049d2` · **Funkce:** `157–166` · **Původní název:** `test_a_existing_purposes_untouched`

**Příprava:** `CONSENT_PURPOSES`.

**Požadovaný assert contract:** Prvních pět prvků je `care_analytics`, `model_training`, `labs_docs_processing`, `third_party_integrations` a `crash_reports`.

**Meze:** Další účely za pátým test neomezuje. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-1dcca3b40f6697ce"></a>
#### 4. Diagnostika a hlášení pádu jsou dva různé účely

**ID:** `SYMBOL-1dcca3b40f6697ce` · **Funkce:** `169–173` · **Původní název:** `test_a_diagnostics_is_separate_from_crash_reports`

**Příprava:** Výčet [`ConsentPurpose`](../backend/darovani-udaje-a-ucely.md#symbol-4c03296a8e85d8c8).

**Požadovaný assert contract:** `CRASH_REPORTS.value != ANALYTICS_DIAGNOSTICS.value`.

**Meze:** Nezávislost udělení test neověřuje, jen různé hodnoty. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-71f9aef2f0ad384a"></a>
#### 5. Bez záznamu má účel stav `revoked` a souhlas chybí

**ID:** `SYMBOL-71f9aef2f0ad384a` · **Funkce:** `181–201` · **Dekorátor:** ř. 180 · **Původní název:** `test_b_default_status_is_revoked`

**Příprava:** `ConsentRepository` služby nahrazen [`test_b_default_status_is_revoked.EmptyRepo`](#symbol-9d6641945c81aafa) a `AuditService` [`FakeAudit`](#symbol-8b537d116312137e); `ConsentService(FakeDb())`.

**Požadovaný assert contract:** [`ConsentService.get_status`](../backend/souhlasy-sluzba.md#symbol-47b8e7adebbd7ed0) pro uživatele 42 vrátí u účelu `analytics_diagnostics` `status` `revoked` a `granted_at` `None`; [`ConsentService.has_consent`](../backend/souhlasy-sluzba.md#symbol-e65ab562339f691a) vrátí `False`.

**Meze:** Repozitář i DB jsou atrapy. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-b7b039b21cd12317"></a>
#### 6. Brána diagnostiky bez souhlasu vrátí 403

**ID:** `SYMBOL-b7b039b21cd12317` · **Funkce:** `205–224` · **Dekorátor:** ř. 204 · **Původní název:** `test_b_gate_denies_by_default`

**Příprava:** `ConsentService` v modulu brány nahrazena [`test_b_gate_denies_by_default.NoConsent`](#symbol-7cb5fd49c93a185c); [`require_diagnostics_consent`](../backend/souhlasy-brany.md#symbol-271eec15b058de15) s uživatelem `id=1` a `db=object()`.

**Požadovaný assert contract:** Vznikne `HTTPException` se stavem 403 a `detail` `consent_required:analytics_diagnostics`.

**Meze:** Docstring říká, že se nic neuloží; to test nekontroluje. Služba je atrapa. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-95c097755eb3d247"></a>
#### 7. S uděleným souhlasem brána diagnostiky propustí

**ID:** `SYMBOL-95c097755eb3d247` · **Funkce:** `228–245` · **Dekorátor:** ř. 227 · **Původní název:** `test_b_gate_allows_after_grant`

**Příprava:** Atrapa [`test_b_gate_allows_after_grant.Granted`](#symbol-6b47837a4eeb3281) místo `ConsentService`.

**Požadovaný assert contract:** Volání brány vrátí `None` bez výjimky.

**Meze:** Služba je atrapa. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-7a4789a073d92150"></a>
#### 8. Brána diagnostiky odmítá bez souhlasu při obou polohách `consent_enforced`

**ID:** `SYMBOL-7a4789a073d92150` · **Funkce:** `254–275` · **Dekorátor:** ř. 252–253 · **Původní název:** `test_c_gate_independent_of_consent_enforced`

**Příprava:** Parametrizace `enforced` s `False` a `True` (dvě instance); `settings.consent_enforced` nastaveno přes `monkeypatch` (`raising=False`); atrapa [`test_c_gate_independent_of_consent_enforced.NoConsent`](#symbol-a4fa1ea2673fbd3a).

**Požadovaný assert contract:** Vznikne `HTTPException` se stavem 403.

**Meze:** Docstring mluví i o odlišném vynucování po zapnutí; test dokládá jen odmítnutí bez souhlasu. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-3059c71d114301c9"></a>
#### 9. Brána diagnostiky nepoužívá obecný pomocník `require_consent`

**ID:** `SYMBOL-3059c71d114301c9` · **Funkce:** `278–285` · **Původní název:** `test_c_gate_does_not_use_require_consent_helper`

**Příprava:** Text `backend/utils/diagnostics_consent.py`.

**Požadovaný assert contract:** Text neobsahuje `from utils.consent_gate import` ani `require_consent(`.

**Meze:** Textová kontrola zdroje. Že je [`require_consent`](../backend/souhlasy-brany.md#symbol-528e4272a07b4663) vázaný na `consent_enforced`, tvrdí docstring a popisuje přijatá reference. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-7c53fb09723f2f9d"></a>
#### 10. Výmaz diagnostiky vrátí počet řádků, otevře dva savepointy a zapíše audit

**ID:** `SYMBOL-7c53fb09723f2f9d` · **Funkce:** `293–303` · **Dekorátor:** ř. 292 · **Původní název:** `test_d_purge_deletes_rows_and_audits`

**Příprava:** `AuditService` modulu výmazu nahrazen [`FakeAudit`](#symbol-8b537d116312137e); [`FakeDb`](#symbol-93910cd93ec0f0e9) s `rowcount=7`; [`purge_diagnostics_for_user`](../backend/diagnostika-vymaz.md#symbol-b410c965204f72e4) pro uživatele 42.

**Požadovaný assert contract:** Výsledek 7; `db.nested_opened == 2`; některý auditní záznam má `action` `diagnostics.purged`.

**Meze:** Komentář popisuje dva kroky (mobilní řádky DELETE, serverové UPDATE na `user_id = NULL`); test vidí jen počet savepointů a počet řádků atrapy, SQL ne. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-359cfcf87c51bf2d"></a>
#### 11. Bez řádků výmaz vrátí 0 a nic neaudituje

**ID:** `SYMBOL-359cfcf87c51bf2d` · **Funkce:** `307–313` · **Dekorátor:** ř. 306 · **Původní název:** `test_d_purge_is_idempotent_when_nothing_to_delete`

**Příprava:** `FakeDb(rowcount=0)`.

**Požadovaný assert contract:** Výsledek 0 a `FakeAudit.calls == []`.

**Meze:** Opakované volání (idempotence z názvu) test nespouští. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-10689d4053afc574"></a>
#### 12. Chyba DB při výmazu nevyhodí výjimku, oba savepointy se vrátí

**ID:** `SYMBOL-10689d4053afc574` · **Funkce:** `317–326` · **Dekorátor:** ř. 316 · **Původní název:** `test_d_purge_fail_safe_when_table_missing`

**Příprava:** `FakeDb` s `execute_raises` = `RuntimeError` o chybějící tabulce `app_error_log`.

**Požadovaný assert contract:** Výsledek 0 bez výjimky; `db.nested_rolled_back == 2`; `FakeAudit.calls == []`.

**Meze:** Docstring: vnější transakce odvolání zůstane commitovatelná; to se neověřuje. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-d33db185528f4584"></a>
#### 13. Odvolání souhlasu diagnostiky zavolá výmaz v jednom commitu

**ID:** `SYMBOL-d33db185528f4584` · **Funkce:** `347–360` · **Dekorátor:** ř. 346 · **Původní název:** `test_d_revoke_triggers_purge`

**Příprava:** Služba z [`_consent_service_with_fakes`](#symbol-56a63ab82a1b1e89) s [`test_d_revoke_triggers_purge.fake_purge`](#symbol-f36258d1b7ed137b); [`ConsentService.revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69) pro uživatele 42 a účel `PURPOSE`.

**Požadovaný assert contract:** Výmaz zavolán právě jednou pro 42; vrácený řádek má `status` `revoked`; `db.commits == 1`.

**Meze:** Výmaz je atrapa; atomicitu dokládá jen počet commitů atrapy. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-5f1f10eb78c80159"></a>
#### 14. Odvolání jiného účelu výmaz nezavolá

**ID:** `SYMBOL-5f1f10eb78c80159` · **Funkce:** `364–374` · **Dekorátor:** ř. 363 · **Původní název:** `test_d_revoke_of_other_purpose_does_not_purge`

**Příprava:** Služba s atrapami; odvolání `care_analytics`.

**Požadovaný assert contract:** Výmaz nebyl zavolán.

**Meze:** Opačný směr z docstringu („a naopak“) test nezkouší. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-a4400d9df5285623"></a>
#### 15. Udělení souhlasu diagnostiky nic nemaže

**ID:** `SYMBOL-a4400d9df5285623` · **Funkce:** `378–394` · **Dekorátor:** ř. 377 · **Původní název:** `test_d_grant_does_not_purge`

**Příprava:** Služba s atrapami; [`ConsentService._active_version`](../backend/souhlasy-sluzba.md#symbol-805b9bf851ec8e09) nahrazena [`test_d_grant_does_not_purge.no_active_version`](#symbol-aae1925d85aa4efb); [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) pro 42 a `PURPOSE`.

**Požadovaný assert contract:** Výmaz nebyl zavolán a řádek má `status` `granted`.

**Meze:** Bez aktivní verze textu; ověření verze se tím vypíná. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-b533b4168769c525"></a>
#### 16. Modul výmazu diagnostiky jmenuje jen repozitář chyb aplikace

**ID:** `SYMBOL-b533b4168769c525` · **Funkce:** `397–409` · **Původní název:** `test_d_purge_targets_only_app_error_log`

**Příprava:** Text `backend/services/diagnostics_purge.py`.

**Požadovaný assert contract:** Text obsahuje `AppErrorLogRepository` a neobsahuje `glucose_readings`, `insulin_doses`, `meal_events` ani `app_event_log`.

**Meze:** Textová kontrola jen čtyř jmen tabulek; nepřímé sáhnutí na jiná data test nevidí. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-d12cea4f91892187"></a>
#### 17. Český text souhlasu diagnostiky existuje a není krátký

**ID:** `SYMBOL-d12cea4f91892187` · **Funkce:** `432–435` · **Původní název:** `test_e_text_exists_for_cs`

**Příprava:** [`_texts`](#symbol-1203d74dadb96b58), `locales.cs.analytics_diagnostics`.

**Požadovaný assert contract:** `title` po oříznutí není prázdný a `body` má víc než 400 znaků.

**Meze:** Obsah textu se zde nečetl. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-2bf387117731954f"></a>
#### 18. Text souhlasu výslovně říká, že se neodesílají zdravotní data, a vyjmenuje je

**ID:** `SYMBOL-2bf387117731954f` · **Funkce:** `438–443` · **Původní název:** `test_e_text_says_no_health_data_is_sent`

**Příprava:** `body` malými písmeny.

**Požadovaný assert contract:** Obsahuje `neodesílají se žádná zdravotní data` a slova `glykémie`, `sacharidy`, `jídla`, `dávky inzulinu` a `poznámky`.

**Meze:** Přítomnost řetězců, ne smysl věty. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-187193dd1cec74d4"></a>
#### 19. Text souhlasu vysvětluje proč, výchozí vypnutí, odvolání a výmaz

**ID:** `SYMBOL-187193dd1cec74d4` · **Funkce:** `446–452` · **Původní název:** `test_e_text_explains_why_and_that_it_is_opt_in`

**Příprava:** `body` malými písmeny.

**Požadovaný assert contract:** Obsahuje `proč`, `vypnutý` nebo `vypnuto`, `odvolat` a `smaže`.

**Meze:** Přítomnost slov. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-a7aca3ffb9f5d45b"></a>
#### 20. Migrace 0066 není novější než JSON textů; při shodné verzi nese shodný text

**ID:** `SYMBOL-a7aca3ffb9f5d45b` · **Funkce:** `455–497` · **Původní název:** `test_e_migration_is_a_frozen_snapshot_of_its_own_version`

**Příprava:** Migrace z [`_migration`](#symbol-bf60a82a502245a7) a verze z [`_texts`](#symbol-1203d74dadb96b58).

**Požadovaný assert contract:** `mod.VERSION <= int(texts["version"])`. Při rovnosti se `TITLE` a `BODY` migrace rovnají českému textu JSON; jinak `TITLE` po oříznutí není prázdný a `BODY` má po oříznutí víc než 200 znaků.

**Meze:** Která větev proběhne, závisí na datech, která se nečetla. Docstring uvádí přepis testu 10. 9. 2026 a verzi JSON 4; to se neověřuje. Shodu aktivní verze s DB podle docstringu ověřuje seed skript, ne tento test. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-1961aa4fa33dfcbe"></a>
#### 21. Migrace 0066 počítá otisk ze svého vlastního textu

**ID:** `SYMBOL-1961aa4fa33dfcbe` · **Funkce:** `500–527` · **Původní název:** `test_e_hash_matches_router_and_seed_formula`

**Příprava:** Migrace z [`_migration`](#symbol-bf60a82a502245a7); český text z [`_texts`](#symbol-1203d74dadb96b58).

**Požadovaný assert contract:** `mod.text_hash()` se rovná SHA-256 z `f"{TITLE}\n\n{BODY}".strip()` v UTF-8. Otisk stejným vzorcem nad textem JSON má 64 znaků.

**Meze:** Komentář u druhého kroku tvrdí, že stejný vzorec nad dnešním textem musí dát otisk, který vydává router, a docstring jmenuje i seed skript; kód porovná jen délku 64 znaků a se směrovačem ani se seed skriptem nesrovnává (to dělá případ 22 pro router); platí kód. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-9bb71801cc8bad43"></a>
#### 22. Endpoint textů souhlasů vydá účel s otiskem dnešního textu

**ID:** `SYMBOL-9bb71801cc8bad43` · **Funkce:** `531–550` · **Dekorátor:** ř. 530 · **Původní název:** `test_e_texts_endpoint_exposes_the_purpose`

**Příprava:** [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) s `locale="cs"`; český text z [`_texts`](#symbol-1203d74dadb96b58).

**Požadovaný assert contract:** `PURPOSE` je v `data["purposes"]` a jeho `text_hash` se rovná SHA-256 z `f"{title}\n\n{body}".strip()`.

**Meze:** Volá funkci routeru přímo, bez HTTP. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-e1cead5466e55bca"></a>
#### 23. Pole kontextu zařízení odpovídají slibu v textu souhlasu

**ID:** `SYMBOL-e1cead5466e55bca` · **Funkce:** `553–577` · **Původní název:** `test_e_text_promises_exactly_the_device_context_we_collect`

**Příprava:** [`AppErrorDeviceContext`](../backend/diagnostika-prijem.md#symbol-4c3cd428c79f4fc3) a `body` malými písmeny.

**Požadovaný assert contract:** Množina polí modelu je přesně `app_version`, `platform`, `os_version`, `os_sdk`, `device_manufacturer` a `device_model`; text obsahuje `verze aplikace`, `verze systému` a `model telefonu`.

**Meze:** Shoda jmen polí a slov, ne obsah přenášených dat. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-0177fd954398e3ea"></a>
#### 24. Text souhlasu slibuje, že se neposílají identifikátory

**ID:** `SYMBOL-0177fd954398e3ea` · **Funkce:** `580–586` · **Původní název:** `test_e_text_promises_no_device_identifier`

**Příprava:** `body` malými písmeny.

**Požadovaný assert contract:** Obsahuje `sériová čísla`, `hesla` a `tokeny`.

**Meze:** Přítomnost slov, ne zápor věty. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-6ff93ddf1e7d309d"></a>
#### 25. Každý účel z číselníku má český text

**ID:** `SYMBOL-6ff93ddf1e7d309d` · **Funkce:** `589–593` · **Původní název:** `test_e_every_purpose_has_a_text`

**Příprava:** `CONSENT_PURPOSES` a `locales.cs` z [`_texts`](#symbol-1203d74dadb96b58).

**Požadovaný assert contract:** Seznam účelů bez textu je prázdný.

**Meze:** Jen čeština. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-7e9999c46beca4a6"></a>
#### 26. Migrace 0066 navazuje na 0065

**ID:** `SYMBOL-7e9999c46beca4a6` · **Funkce:** `600–603` · **Původní název:** `test_f_migration_is_chained_after_0065`

**Příprava:** Migrace z [`_migration`](#symbol-bf60a82a502245a7).

**Požadovaný assert contract:** `revision == "0066"` a `down_revision == "0065"`.

**Meze:** Načtení migrace spustí její kód na úrovni modulu. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-0dbc731f18550cfa"></a>
#### 27. Migrace 0066 nevkládá udělené souhlasy

**ID:** `SYMBOL-0dbc731f18550cfa` · **Funkce:** `606–613` · **Původní název:** `test_f_migration_does_not_grant_consent_to_anyone`

**Příprava:** Text souboru migrace 0066.

**Požadovaný assert contract:** Text neobsahuje `INSERT INTO user_consents` ani `'granted'`.

**Meze:** Textová kontrola; jiné formy zápisu test nehledá. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-b84db01cb689e6de"></a>
#### 28. Migrace mají právě jednu hlavu

**ID:** `SYMBOL-b84db01cb689e6de` · **Funkce:** `616–639` · **Původní název:** `test_f_single_alembic_head`

**Příprava:** Soubory `migrations/versions/*.py`; z každého první `revision` a `down_revision` v uvozovkách na začátku řádku.

**Požadovaný assert contract:** Revizí, které nejsou ničí `down_revision`, je právě jedna.

**Meze:** `down_revision` ve tvaru n-tice (sloučení větví) regulární výraz nezachytí. Komentář uvádí stav repozitáře 0082; to se neověřuje. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

<a id="symbol-1e7ddc25cf578d60"></a>
#### 29. Mobilní obrazovka souhlasů nabízí účel diagnostiky

**ID:** `SYMBOL-1e7ddc25cf578d60` · **Funkce:** `646–660` · **Původní název:** `test_g_mobile_consents_page_offers_the_purpose`

**Příprava:** Soubor `mobile/lib/presentation/pages/consents/consents_page.dart`; chybí-li, test se přeskočí (`pytest.skip`).

**Požadovaný assert contract:** Text obsahuje `key: 'analytics_diagnostics'`.

**Meze:** Bez mobilního stromu se nic neověří. Textová kontrola, ne běh aplikace. Vazba: bez CALC karty (případ kontroluje souhlas s diagnostikou, jeho text a migraci, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-consent-analytics-diagnostics-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_consent_analytics_diagnostics_2026_08.py` · **Umístění:** `1–660` · **Role:** registrační kořen

Registrační kořen modulu `test_consent_analytics_diagnostics_2026_08.py` (660 řádků). Nemá `pytestmark`. Importuje `hashlib`, `importlib.util`, `json`, `Path`, `SimpleNamespace`, `pytest` a z `models.consent_purpose` `CONSENT_PURPOSES`, `ConsentPurpose` a `is_valid_purpose`; konstanty `PURPOSE` a `_BACKEND`. Definuje dvě fixture, čtyři třídy atrap, tři pomocníky a 29 případů; 11 asynchronních má `@pytest.mark.asyncio`. Docstring v části E tvrdí, že text souhlasu je totožný v JSON i v migraci 0066; případ 20 ale připouští rozdílné texty, když je verze migrace nižší než verze JSON; platí kód. Docstring uvádí, že testy nevyžadují PostgreSQL.

<a id="symbol-8d220858b0fb5798"></a>
#### `setup_schema`

**ID:** `SYMBOL-8d220858b0fb5798` · **Umístění:** `46–48` · **Dekorátor:** ř. 45 · **Role:** pomocná definice

Fixture `@pytest.fixture(scope="session")` se jménem session fixture z `backend/tests/conftest.py`. Jen `yield`; podle docstringu modul nepotřebuje DB. Jako parametr ji nežádá žádný z 29 případů.

<a id="symbol-764820225f355896"></a>
#### `FakeResult`

**ID:** `SYMBOL-764820225f355896` · **Umístění:** `52–67` · **Role:** pomocná definice

Atrapa výsledku dotazu s řádky a `rowcount`. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nevolá přímo; používají ho helpery [`FakeDb`](#symbol-93910cd93ec0f0e9).

<a id="symbol-d3d373207349fc71"></a>
#### `FakeResult.__init__`

**ID:** `SYMBOL-d3d373207349fc71` · **Umístění:** `53–55` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-764820225f355896)

Uloží kopii řádků (`None` jako prázdný seznam) a `rowcount` (výchozí 0).

<a id="symbol-0695f61620cd777a"></a>
#### `FakeResult.all`

**ID:** `SYMBOL-0695f61620cd777a` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-764820225f355896)

Vrátí kopii řádků.

<a id="symbol-1a40be7569a6aaf2"></a>
#### `FakeResult.scalars`

**ID:** `SYMBOL-1a40be7569a6aaf2` · **Umístění:** `60–61` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-764820225f355896)

Vrátí sám sebe.

<a id="symbol-d3e401c867f45153"></a>
#### `FakeResult.first`

**ID:** `SYMBOL-d3e401c867f45153` · **Umístění:** `63–64` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-764820225f355896)

Vrátí první řádek, nebo `None` při prázdném seznamu.

<a id="symbol-4d77a1657241b980"></a>
#### `FakeResult.fetchall`

**ID:** `SYMBOL-4d77a1657241b980` · **Umístění:** `66–67` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-764820225f355896)

Vrátí kopii řádků.

<a id="symbol-8a641310234eba29"></a>
#### `FakeNested`

**ID:** `SYMBOL-8a641310234eba29` · **Umístění:** `70–83` · **Role:** pomocná definice

Atrapa `AsyncSession.begin_nested` (savepointu), která počítá otevření a návraty v atrapě DB. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nevolá přímo; používají ho helpery [`FakeDb`](#symbol-93910cd93ec0f0e9).

<a id="symbol-01d90aa30a30619b"></a>
#### `FakeNested.__init__`

**ID:** `SYMBOL-01d90aa30a30619b` · **Umístění:** `73–74` · **Role:** pomocná definice · **Vlastník:** [`FakeNested`](#symbol-8a641310234eba29)

Uloží atrapu DB.

<a id="symbol-97484cb47be8c427"></a>
#### `FakeNested.__aenter__`

**ID:** `SYMBOL-97484cb47be8c427` · **Umístění:** `76–78` · **Role:** pomocná definice · **Vlastník:** [`FakeNested`](#symbol-8a641310234eba29)

Zvýší `db.nested_opened` a vrátí sám sebe.

<a id="symbol-7fca8c360bed6a3b"></a>
#### `FakeNested.__aexit__`

**ID:** `SYMBOL-7fca8c360bed6a3b` · **Umístění:** `80–83` · **Role:** pomocná definice · **Vlastník:** [`FakeNested`](#symbol-8a641310234eba29)

Při výjimce zvýší `db.nested_rolled_back`; vrátí `False`, výjimku tedy nepohltí (podle komentáře ji pohlcuje modul výmazu).

<a id="symbol-93910cd93ec0f0e9"></a>
#### `FakeDb`

**ID:** `SYMBOL-93910cd93ec0f0e9` · **Umístění:** `86–116` · **Role:** pomocná definice

Atrapa asynchronní session, která zaznamenává příkazy, přidané objekty, `flush`, commity a savepointy. Podle výskytu jména ve zdroji ho používá 7 z 29 případů modulu (č. 5, 10, 11, 12, 13, 14, 15).

<a id="symbol-5520390e66ab9b7b"></a>
#### `FakeDb.__init__`

**ID:** `SYMBOL-5520390e66ab9b7b` · **Umístění:** `87–95` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-93910cd93ec0f0e9)

Uloží `rowcount` a volitelnou výjimku `execute_raises`; založí prázdné seznamy `executed` a `added` a čítače `commits`, `flushes`, `nested_opened` a `nested_rolled_back` na 0.

<a id="symbol-ec6be91c5327a914"></a>
#### `FakeDb.begin_nested`

**ID:** `SYMBOL-ec6be91c5327a914` · **Umístění:** `97–98` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-93910cd93ec0f0e9)

Vrátí `FakeNested(self)`.

<a id="symbol-cd0446cdb3e58647"></a>
#### `FakeDb.execute`

**ID:** `SYMBOL-cd0446cdb3e58647` · **Umístění:** `100–104` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-93910cd93ec0f0e9)

Přidá příkaz do `executed`; je-li nastavena `execute_raises`, vyhodí ji; jinak vrátí `FakeResult` s `rowcount` atrapy.

<a id="symbol-58e6d4080bd36599"></a>
#### `FakeDb.add`

**ID:** `SYMBOL-58e6d4080bd36599` · **Umístění:** `106–107` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-93910cd93ec0f0e9)

Přidá objekt do `added`.

<a id="symbol-3ac703a2912b9d75"></a>
#### `FakeDb.flush`

**ID:** `SYMBOL-3ac703a2912b9d75` · **Umístění:** `109–110` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-93910cd93ec0f0e9)

Zvýší `flushes`.

<a id="symbol-a9d591ce51cbe787"></a>
#### `FakeDb.commit`

**ID:** `SYMBOL-a9d591ce51cbe787` · **Umístění:** `112–113` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-93910cd93ec0f0e9)

Zvýší `commits`.

<a id="symbol-8eb66edc6013584b"></a>
#### `FakeDb.refresh`

**ID:** `SYMBOL-8eb66edc6013584b` · **Umístění:** `115–116` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-93910cd93ec0f0e9)

Vrátí `None`, objekt nemění.

<a id="symbol-8b537d116312137e"></a>
#### `FakeAudit`

**ID:** `SYMBOL-8b537d116312137e` · **Umístění:** `119–128` · **Role:** pomocná definice

Atrapa `AuditService`: auditní zápisy zachytí do atributu třídy `calls` (podle docstringu přes ni píšou služba souhlasů i modul výmazu). Seznam vrací fixture [`_clear_audit`](#symbol-04839c412091713f). Podle výskytu jména ve zdroji ho používá 4 z 29 případů modulu (č. 5, 10, 11, 12); dále helpery [`_clear_audit`](#symbol-04839c412091713f), [`_consent_service_with_fakes`](#symbol-56a63ab82a1b1e89).

<a id="symbol-5c2284bf2c35e5fd"></a>
#### `FakeAudit.__init__`

**ID:** `SYMBOL-5c2284bf2c35e5fd` · **Umístění:** `124–125` · **Role:** pomocná definice · **Vlastník:** [`FakeAudit`](#symbol-8b537d116312137e)

Přijme DB a ignoruje ji.

<a id="symbol-63186cc90e30e76f"></a>
#### `FakeAudit.log`

**ID:** `SYMBOL-63186cc90e30e76f` · **Umístění:** `127–128` · **Role:** pomocná definice · **Vlastník:** [`FakeAudit`](#symbol-8b537d116312137e)

Přidá klíčové argumenty zápisu do `FakeAudit.calls`.

<a id="symbol-04839c412091713f"></a>
#### `_clear_audit`

**ID:** `SYMBOL-04839c412091713f` · **Umístění:** `132–135` · **Dekorátor:** ř. 131 · **Role:** pomocná definice

Autouse fixture `@pytest.fixture(autouse=True)`. Nastaví `FakeAudit.calls` na prázdný seznam před `yield` i po něm. Jako parametr ji nežádá žádný z 29 případů; působí jako autouse.

<a id="symbol-9d6641945c81aafa"></a>
#### `test_b_default_status_is_revoked.EmptyRepo`

**ID:** `SYMBOL-9d6641945c81aafa` · **Umístění:** `185–193` · **Role:** pomocná definice · **Vlastník:** [případ 9.5 `test_b_default_status_is_revoked`](#symbol-71f9aef2f0ad384a)

Vnořená atrapa `ConsentRepository` bez záznamů. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 5 na ř. 195.

<a id="symbol-44639e018eed0f72"></a>
#### `test_b_default_status_is_revoked.EmptyRepo.__init__`

**ID:** `SYMBOL-44639e018eed0f72` · **Umístění:** `186–187` · **Role:** pomocná definice · **Vlastník:** [`test_b_default_status_is_revoked.EmptyRepo`](#symbol-9d6641945c81aafa)

Přijme DB a ignoruje ji.

<a id="symbol-8873ce4cc2c05efc"></a>
#### `test_b_default_status_is_revoked.EmptyRepo.list_by_user`

**ID:** `SYMBOL-8873ce4cc2c05efc` · **Umístění:** `189–190` · **Role:** pomocná definice · **Vlastník:** [`test_b_default_status_is_revoked.EmptyRepo`](#symbol-9d6641945c81aafa)

Vrátí prázdný seznam.

<a id="symbol-c091ad27c85eb01b"></a>
#### `test_b_default_status_is_revoked.EmptyRepo.get`

**ID:** `SYMBOL-c091ad27c85eb01b` · **Umístění:** `192–193` · **Role:** pomocná definice · **Vlastník:** [`test_b_default_status_is_revoked.EmptyRepo`](#symbol-9d6641945c81aafa)

Vrátí `None`.

<a id="symbol-7cb5fd49c93a185c"></a>
#### `test_b_gate_denies_by_default.NoConsent`

**ID:** `SYMBOL-7cb5fd49c93a185c` · **Umístění:** `210–216` · **Role:** pomocná definice · **Vlastník:** [případ 9.6 `test_b_gate_denies_by_default`](#symbol-b7b039b21cd12317)

Vnořená atrapa `ConsentService` bez souhlasu, která navíc hlídá dotazovaný účel. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 6 na ř. 218.

<a id="symbol-e9cc9b8343fc2267"></a>
#### `test_b_gate_denies_by_default.NoConsent.__init__`

**ID:** `SYMBOL-e9cc9b8343fc2267` · **Umístění:** `211–212` · **Role:** pomocná definice · **Vlastník:** [`test_b_gate_denies_by_default.NoConsent`](#symbol-7cb5fd49c93a185c)

Přijme DB a ignoruje ji.

<a id="symbol-5028060a57603804"></a>
#### `test_b_gate_denies_by_default.NoConsent.has_consent`

**ID:** `SYMBOL-5028060a57603804` · **Umístění:** `214–216` · **Role:** pomocná definice · **Vlastník:** [`test_b_gate_denies_by_default.NoConsent`](#symbol-7cb5fd49c93a185c)

Aserce, že účel je `PURPOSE`; vrátí `False`.

<a id="symbol-6b47837a4eeb3281"></a>
#### `test_b_gate_allows_after_grant.Granted`

**ID:** `SYMBOL-6b47837a4eeb3281` · **Umístění:** `232–237` · **Role:** pomocná definice · **Vlastník:** [případ 9.7 `test_b_gate_allows_after_grant`](#symbol-95c097755eb3d247)

Vnořená atrapa `ConsentService` s uděleným souhlasem diagnostiky. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 7 na ř. 239.

<a id="symbol-4637310631425ec2"></a>
#### `test_b_gate_allows_after_grant.Granted.__init__`

**ID:** `SYMBOL-4637310631425ec2` · **Umístění:** `233–234` · **Role:** pomocná definice · **Vlastník:** [`test_b_gate_allows_after_grant.Granted`](#symbol-6b47837a4eeb3281)

Přijme DB a ignoruje ji.

<a id="symbol-c7fbc6caa95f17e3"></a>
#### `test_b_gate_allows_after_grant.Granted.has_consent`

**ID:** `SYMBOL-c7fbc6caa95f17e3` · **Umístění:** `236–237` · **Role:** pomocná definice · **Vlastník:** [`test_b_gate_allows_after_grant.Granted`](#symbol-6b47837a4eeb3281)

Vrátí `True` právě pro účel `PURPOSE`.

<a id="symbol-a4fa1ea2673fbd3a"></a>
#### `test_c_gate_independent_of_consent_enforced.NoConsent`

**ID:** `SYMBOL-a4fa1ea2673fbd3a` · **Umístění:** `263–268` · **Role:** pomocná definice · **Vlastník:** [případ 9.8 `test_c_gate_independent_of_consent_enforced`](#symbol-7a4789a073d92150)

Vnořená atrapa `ConsentService` bez souhlasu, bez kontroly účelu. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 8 na ř. 270.

<a id="symbol-b0bbf7dc0387aaa9"></a>
#### `test_c_gate_independent_of_consent_enforced.NoConsent.__init__`

**ID:** `SYMBOL-b0bbf7dc0387aaa9` · **Umístění:** `264–265` · **Role:** pomocná definice · **Vlastník:** [`test_c_gate_independent_of_consent_enforced.NoConsent`](#symbol-a4fa1ea2673fbd3a)

Přijme DB a ignoruje ji.

<a id="symbol-73d80d27f5aa28f7"></a>
#### `test_c_gate_independent_of_consent_enforced.NoConsent.has_consent`

**ID:** `SYMBOL-73d80d27f5aa28f7` · **Umístění:** `267–268` · **Role:** pomocná definice · **Vlastník:** [`test_c_gate_independent_of_consent_enforced.NoConsent`](#symbol-a4fa1ea2673fbd3a)

Vrátí `False`.

<a id="symbol-56a63ab82a1b1e89"></a>
#### `_consent_service_with_fakes`

**ID:** `SYMBOL-56a63ab82a1b1e89` · **Umístění:** `329–343` · **Role:** pomocná definice

Vstupy: `monkeypatch` a záznamník výmazu. Importuje `services.consent_service`, nahradí v něm `ConsentRepository` vnořenou třídou [`_consent_service_with_fakes.Repo`](#symbol-ebccedc9f78e51ea), `AuditService` atrapou [`FakeAudit`](#symbol-8b537d116312137e) a `purge_diagnostics_for_user` předaným záznamníkem. Výstup: modul služby. Podle výskytu jména ve zdroji ho používá 3 z 29 případů modulu (č. 13, 14, 15).

<a id="symbol-ebccedc9f78e51ea"></a>
#### `_consent_service_with_fakes.Repo`

**ID:** `SYMBOL-ebccedc9f78e51ea` · **Umístění:** `333–338` · **Role:** pomocná definice · **Vlastník:** [`_consent_service_with_fakes`](#symbol-56a63ab82a1b1e89)

Vnořená atrapa `ConsentRepository`, která žádný záznam nenajde. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_consent_service_with_fakes`](#symbol-56a63ab82a1b1e89) na ř. 340.

<a id="symbol-37b3c3d52916b994"></a>
#### `_consent_service_with_fakes.Repo.__init__`

**ID:** `SYMBOL-37b3c3d52916b994` · **Umístění:** `334–335` · **Role:** pomocná definice · **Vlastník:** [`_consent_service_with_fakes.Repo`](#symbol-ebccedc9f78e51ea)

Přijme DB a ignoruje ji.

<a id="symbol-4af509fb940a9eda"></a>
#### `_consent_service_with_fakes.Repo.get`

**ID:** `SYMBOL-4af509fb940a9eda` · **Umístění:** `337–338` · **Role:** pomocná definice · **Vlastník:** [`_consent_service_with_fakes.Repo`](#symbol-ebccedc9f78e51ea)

Vrátí `None`.

<a id="symbol-f36258d1b7ed137b"></a>
#### `test_d_revoke_triggers_purge.fake_purge`

**ID:** `SYMBOL-f36258d1b7ed137b` · **Umístění:** `351–353` · **Role:** pomocná definice · **Vlastník:** [případ 9.13 `test_d_revoke_triggers_purge`](#symbol-d33db185528f4584)

Vnořený záznamník výmazu: přidá ID uživatele do `calls` případu a vrátí 3. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 13 na ř. 355.

<a id="symbol-2dae42a35dc37cf3"></a>
#### `test_d_revoke_of_other_purpose_does_not_purge.fake_purge`

**ID:** `SYMBOL-2dae42a35dc37cf3` · **Umístění:** `368–370` · **Role:** pomocná definice · **Vlastník:** [případ 9.14 `test_d_revoke_of_other_purpose_does_not_purge`](#symbol-5f1f10eb78c80159)

Vnořený záznamník výmazu: přidá ID uživatele do `calls` a vrátí 0. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 14 na ř. 372.

<a id="symbol-d107b95e02afb879"></a>
#### `test_d_grant_does_not_purge.fake_purge`

**ID:** `SYMBOL-d107b95e02afb879` · **Umístění:** `382–384` · **Role:** pomocná definice · **Vlastník:** [případ 9.15 `test_d_grant_does_not_purge`](#symbol-a4400d9df5285623)

Vnořený záznamník výmazu: přidá ID uživatele do `calls` a vrátí 0. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 15 na ř. 386.

<a id="symbol-aae1925d85aa4efb"></a>
#### `test_d_grant_does_not_purge.no_active_version`

**ID:** `SYMBOL-aae1925d85aa4efb` · **Umístění:** `388–389` · **Role:** pomocná definice · **Vlastník:** [případ 9.15 `test_d_grant_does_not_purge`](#symbol-a4400d9df5285623)

Vnořená náhrada metody `ConsentService._active_version`: vstupy instance, účel a jazyk; vrátí `None`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 15 na ř. 391.

<a id="symbol-1203d74dadb96b58"></a>
#### `_texts`

**ID:** `SYMBOL-1203d74dadb96b58` · **Umístění:** `416–419` · **Role:** pomocná definice

Výstup: obsah `backend/consent_texts.json` načtený jako JSON (UTF-8). Účinek: čtení souboru. Podle výskytu jména ve zdroji ho používá 9 z 29 případů modulu (č. 17, 18, 19, 20, 21, 22, 23, 24, 25).

<a id="symbol-bf60a82a502245a7"></a>
#### `_migration`

**ID:** `SYMBOL-bf60a82a502245a7` · **Umístění:** `422–429` · **Role:** pomocná definice

Načte `backend/migrations/versions/0066_consent_analytics_diagnostics.py` přes `importlib` jako modul `m0066` a spustí jeho kód na úrovni modulu. Výstup: modul migrace. Podle výskytu jména ve zdroji ho používá 3 z 29 případů modulu (č. 20, 21, 26); případ 22 jméno jen zmiňuje v docstringu.

## Modul 10: `test_d1_1_zotaveni_jedna_definice_2026_10_03.py`

**Zdroj:** `backend/tests/test_d1_1_zotaveni_jedna_definice_2026_10_03.py`

Serverový modul D1-1 (3. 10. 2026, N3-B20.6-2) hlídá jednu definici doby zotavení v reportu: průměr, tabulky hypoglykémií, „Vliv léčby s / bez“ a scatter R05 stojí podle docstringu jen na `zotaveni_min` (od začátku epizody k potvrzenému konci), ne na staré `recovery_time_min`, a report nemá hodnoticí barvu, větu „pomalá léčba“ ani pravidlo M189. Volá [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a), [`_add_recovery_times`](../backend/report-epizody-zotaveni-frekvence.md#symbol-d3d589d35f83e7f3), [`statistika_zotaveni_d1`](../backend/report-epizody-zotaveni-frekvence.md#symbol-89456e72b56aa9b7), [`_compute_rescue_efficacy`](../backend/report-rescue.md#symbol-0de77c3f746c175d), [`_enrich_hypo_with_rescue`](../backend/report-rescue.md#symbol-8e137db12ac4e1bd) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a). Glykémie je v mmol/l, čas v minutách, výchozí čas `T0` je 20. 9. 2026 10:00 UTC. Docstring uvádí model: epizoda 50 min od začátku do potvrzeného konce a R05 se začátkem 22:00, léčbou o 10 min později a koncem 22:35, tedy 25 min od podání. Tato stránka výpočty ani prahy nehodnotí. Případy jsou synchronní; asynchronní funkci spouští případ 4 přes `asyncio.run`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture `conftest.py` popisuje přijatá stránka [Serverové testy: společný conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md); v tomto balíku se `conftest.py` nečetl. Docstring uvádí běh s `--noconftest`.

### Dohledatelné test cases

<a id="symbol-15bdd1e22708ff2c"></a>
#### 1. Modelová epizoda má zotavení 50 min a statistika ho převezme

**ID:** `SYMBOL-15bdd1e22708ff2c` · **Funkce:** `93–99` · **Původní název:** `test_model_50_min_zotaveni_od_zacatku_2026_10_03`

**Příprava:** [`_epizoda_50_min`](#symbol-e9a503cf10d6bf14) (jedna epizoda z modelové řady).

**Požadovaný assert contract:** `zotaveni_min == 50`; [`statistika_zotaveni_d1`](../backend/report-epizody-zotaveni-frekvence.md#symbol-89456e72b56aa9b7) nad touto epizodou vrátí `avg_recovery_min` 50,0, `zotaveni_definice` `b206`, `s_koncem` 1 a `bez_konce` 0.

**Meze:** Jedna modelová řada; hodnoty se zde nehodnotí. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-ab2fef40f48c8d9a"></a>
#### 2. Průměr zotavení počítá jen epizody s koncem a nečte starou metriku

**ID:** `SYMBOL-ab2fef40f48c8d9a` · **Funkce:** `102–113` · **Původní název:** `test_prumer_bez_epizod_bez_konce_a_bez_stare_metriky_2026_10_03`

**Příprava:** Tři epizody z [`_ev`](#symbol-d2b72382df5d73ce): zotavení 20 a 40 min se starou metrikou 10 a 90 min a epizoda bez konce se starou metrikou 5 min.

**Požadovaný assert contract:** `avg_recovery_min` 30,0, `max_recovery_min` 40, `bez_konce` 1, `s_koncem` 2, `slow_recoveries` 0 a v `rozlozeni_b206` mají koše `16_30` a `31_60` po jedné epizodě.

**Meze:** Docstring uvádí dřívější průměr 50 ze staré metriky; to se neověřuje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-b63ed75452ce13fd"></a>
#### 3. Doba od podání léčby se počítá od začátku epizody (model 25 min)

**ID:** `SYMBOL-b63ed75452ce13fd` · **Funkce:** `116–135` · **Původní název:** `test_r05_model_od_podani_25_min_2026_10_03`

**Příprava:** Pět záznamů z [`test_r05_model_od_podani_25_min_2026_10_03._h`](#symbol-23caf5f63d709bcf): zotavení 35, 40, 30, 10 a neznámé; léčba 10, 5, 20, 10 a 5 min od začátku; 15, 10, 20, 5 a 5 g; [`_compute_rescue_efficacy`](../backend/report-rescue.md#symbol-0de77c3f746c175d).

**Požadovaný assert contract:** Body scatteru mají `recovery_from_rescue_min` 25, 35 a 10 a `recovery_total_min` 35, 40 a 30; `excluded_after_recovery` je 1.

**Meze:** Komentáře: záznam s léčbou v okamžiku zotavení se vyřadí, záznam bez konce bod nemá a vyřazen není. Dřívější výpočet od nadiru (komentář) se neověřuje. Vazba: [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md).

<a id="symbol-c3722e48bbb33195"></a>
#### 4. „Vliv léčby s / bez“ počítá průměry ze `zotaveni_min`

**ID:** `SYMBOL-c3722e48bbb33195` · **Funkce:** `157–169` · **Původní název:** `test_vliv_lecby_s_bez_ze_zotaveni_min_2026_10_03`

**Příprava:** Tři epizody z [`_ev`](#symbol-d2b72382df5d73ce) (30 a 50 min a jedna bez konce se starými hodnotami 99, 7 a 3 min); jeden záznam léčby 10 min po `T0` (3 kostky, 15 g); [`_enrich_hypo_with_rescue`](../backend/report-rescue.md#symbol-8e137db12ac4e1bd) nad [`_FakeDb`](#symbol-89f050dad8d8c5f8) v období `T0` − 1 den až `T0` + 5 dní, spuštěno přes `asyncio.run`.

**Požadovaný assert contract:** První epizoda má `has_rescue` `True` a `rescue_delta_min` 10; `avg_recovery_with_rescue_min` 30,0 a `avg_recovery_without_rescue_min` 50,0.

**Meze:** DB je atrapa vracející jediný záznam; filtr dotazu se nespouští. Vazba: [CALC-REPORT-RESCUE-PAIRING](../../technika/report-rescue.md).

<a id="symbol-235dba37d6b2591b"></a>
#### 5. Report ukáže modelových 50 min bez červené barvy a bez hodnoticích vět

**ID:** `SYMBOL-235dba37d6b2591b` · **Funkce:** `174–185` · **Původní název:** `test_model_50_min_v_reportu_bez_barvy_a_bez_vety_2026_10_03`

**Příprava:** HTML z [`_render`](#symbol-1f15f4f8aba7b503) nad [`_adv`](#symbol-3858141e2283a59b) s epizodou z [`_epizoda_50_min`](#symbol-e9a503cf10d6bf14).

**Požadovaný assert contract:** HTML obsahuje `<td>50 min</td>` a `Průměrná doba zotavení z hypo: <b>50 min</b>`; neobsahuje `<td style="color:#C62828;font-weight:700">50 min</td>`, `zotavení trvalo &gt;45 min`, `pomalá léčba`, `Dlouhá recovery` ani `Průměrná doba zotavení z hypoglykemie je` (M189).

**Meze:** Hledání řetězců v HTML; vzhled se neověřuje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-9f134bd15ed7de82"></a>
#### 6. Věta M189 nevznikne ani při šesti zotaveních po 90 min

**ID:** `SYMBOL-9f134bd15ed7de82` · **Funkce:** `188–194` · **Původní název:** `test_m189_pryc_ani_pri_dlouhem_zotaveni_2026_10_03`

**Příprava:** Šest epizod z [`_ev`](#symbol-d2b72382df5d73ce) se zotavením 90 min; HTML z [`_render`](#symbol-1f15f4f8aba7b503).

**Požadovaný assert contract:** HTML neobsahuje `Průměrná doba zotavení z hypoglykemie je` ani `trvalo &gt;45 min` či `trvalo >45 min`; obsahuje `Průměrná doba zotavení z hypo: <b>90 min</b>`.

**Meze:** Docstring uvádí dřívější podmínku M189; neověřuje se. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-0126cf419118f18a"></a>
#### 7. Report při starém souhrnu bez značky definice spočítá průměr ze `zotaveni_min`

**ID:** `SYMBOL-0126cf419118f18a` · **Funkce:** `197–204` · **Původní název:** `test_report_necte_starou_metriku_ani_ze_stareho_payloadu_2026_10_03`

**Příprava:** Dvě epizody (20 a 40 min, stará metrika 70 min) a souhrn `{"avg_recovery_min": 70.0, "slow_recoveries": 6}` bez `zotaveni_definice`; HTML z [`_render`](#symbol-1f15f4f8aba7b503).

**Požadovaný assert contract:** HTML obsahuje `Průměrná doba zotavení z hypo: <b>30 min</b>` a neobsahuje `<b>70 min</b>`, `<td>70 min</td>` ani `<td style="">70 min</td>`.

**Meze:** Docstring jmenuje cache jako zdroj starého souhrnu; cache se nespouští. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-fd43889972d70e64"></a>
#### 8. Epizoda bez konce má v tabulkách text místo staré hodnoty a do průměru nepatří

**ID:** `SYMBOL-fd43889972d70e64` · **Funkce:** `207–215` · **Původní název:** `test_tabulky_bez_konce_v_datech_misto_stare_hodnoty_2026_10_03`

**Příprava:** Epizody 25 min a bez konce se starou metrikou 37 min; HTML z [`_render`](#symbol-1f15f4f8aba7b503).

**Požadovaný assert contract:** HTML neobsahuje `37 min</td>`; `<td style="color:#888">bez konce v datech</td>` je v něm nejméně dvakrát; obsahuje `Průměrná doba zotavení z hypo: <b>25 min</b>` a `Bez konce v datech: <b>1</b> (do průměru se nepočítá).`.

**Meze:** Že jde o tabulku hypoglykémií a tabulku pro lékaře, uvádí docstring; test počítá jen výskyty. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-5b289e4dd6c063e7"></a>
#### 9. Tabulka pro lékaře ukáže 50 min bez červené

**ID:** `SYMBOL-5b289e4dd6c063e7` · **Funkce:** `218–222` · **Původní název:** `test_tabulka_pro_lekare_bez_cervene_2026_10_03`

**Příprava:** Jedna epizoda 50 min (stará metrika 50 min); HTML z [`_render`](#symbol-1f15f4f8aba7b503).

**Požadovaný assert contract:** HTML obsahuje `<td style="">50 min</td>` a neobsahuje červenou variantu `<td style="color:#C62828;font-weight:700">50 min</td>`.

**Meze:** Jedna hodnota. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-09518a4a223652d4"></a>
#### 10. Legenda scatteru nemá hodnoticí barvy a uvádí definici doby od podání

**ID:** `SYMBOL-09518a4a223652d4` · **Funkce:** `225–237` · **Původní název:** `test_scatter_legenda_bez_hodnoceni_a_s_definici_2026_10_03`

**Příprava:** Tři body scatteru (1, 2 a 3 kostky; 20, 45 a 75 min); `rescue_efficacy` s dostatkem dat a `recovery_basis` `rescue_to_recovery`; jedna epizoda 20 min; HTML z [`_render`](#symbol-1f15f4f8aba7b503).

**Požadovaný assert contract:** HTML neobsahuje `cíl 30 min`, `<span style="color:#C62828">&gt;60 min</span>` ani `<span style="color:#2E7D32">&lt;30 min</span>`; obsahuje `Doba od podání léčby = doba zotavení`.

**Meze:** Jen vyjmenované řetězce legendy. Vazba: [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md).

<a id="symbol-e4b9f3087cc4b6a5"></a>
#### 11. Anglický report D1-1 má anglické texty zotavení a žádnou češtinu

**ID:** `SYMBOL-e4b9f3087cc4b6a5` · **Funkce:** `240–260` · **Původní název:** `test_anglicky_report_d1_1_bez_cestiny_2026_10_03`

**Příprava:** Epizody z [`_epizoda_50_min`](#symbol-e9a503cf10d6bf14) a bez konce (stará metrika 37 min), `rescue_efficacy` jako v případu 10; [`_render`](#symbol-1f15f4f8aba7b503) s `locale="en"`; [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z přijatého modulu.

**Požadovaný assert contract:** HTML obsahuje `Mean hypo recovery time: <b>50 min</b>`, `(episodes with a confirmed end: <b>1</b>)`, `No end in the data: <b>1</b> (not included in the mean).`, `no end in the data</td>` a `Time from treatment = recovery time`; neobsahuje čtyři české fráze (`bez konce v datech`, `do průměru se nepočítá`, `epizod s potvrzeným koncem`, `Doba od podání léčby`) a `_czech_hits(html) == []`.

**Meze:** Co `_czech_hits` hledá, popisuje přijatá stránka modulu `test_report_en_p3b_2026_09_28.py`. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d1-1-zotaveni-jedna-definice-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d1_1_zotaveni_jedna_definice_2026_10_03.py` · **Umístění:** `1–260` · **Role:** registrační kořen

Registrační kořen modulu `test_d1_1_zotaveni_jedna_definice_2026_10_03.py` (260 řádků). Nemá `pytestmark`. Importuje `asyncio`, časové typy, `SimpleNamespace`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`; konstanty `UTC` a `T0`. Definuje pět pomocníků, dvě třídy atrap a 11 synchronních případů; jeden obsahuje vnořenou funkci. Docstring odkazuje na zadání PROMPT-D1-DENNI-BALIK.md a rozhodnutí majitele 3. 10. 2026 a tvrdí, že každý test před opravou padal; zadání se nečetlo a nic se nespouštělo.

<a id="symbol-efe70edb3632ea37"></a>
#### `_cteni`

**ID:** `SYMBOL-efe70edb3632ea37` · **Umístění:** `35–38` · **Role:** pomocná definice

Vstup: dvojice (minuta od `T0`, glykémie v mmol/l). Výstup: seznam `SimpleNamespace` s `timestamp` a `value`. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používají ho helpery [`_epizoda_50_min`](#symbol-e9a503cf10d6bf14).

<a id="symbol-1f15f4f8aba7b503"></a>
#### `_render`

**ID:** `SYMBOL-1f15f4f8aba7b503` · **Umístění:** `41–59` · **Role:** pomocná definice

Vstupy: slovník rozšířených údajů a jazyk (výchozí `cs`). Doplní profil s cílem 3,9–10,0 mmol/l a `tir_std_pct` 80,0, sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s pevnými údaji CGM (TIR 80 %, 4 000 měření, průměr 6,5 mmol/l, aktivní senzor 95 %), prázdnými odhady ISF a výchozí kvalitou dat a zavolá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez snímků. Výstup: HTML reportu. Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 5, 6, 7, 8, 9, 10, 11).

<a id="symbol-d2b72382df5d73ce"></a>
#### `_ev`

**ID:** `SYMBOL-d2b72382df5d73ce` · **Umístění:** `62–70` · **Role:** pomocná definice

Vstupy: pořadí dne a klíčově `zotaveni`, stará `stara` (výchozí `None`), `konec_pozorovan` (výchozí `True`) a délka 20 min. Výstup: slovník epizody se začátkem `T0` + pořadí dní, místním časem 12:00, nadirem 3,2 mmol/l, úrovní 1, `recovery_time_min` = `stara`, `ongoing_at_data_end` `False` a `zotaveni_min` = `zotaveni`. Podle výskytu jména ve zdroji ho používá 8 z 11 případů modulu (č. 2, 4, 6, 7, 8, 9, 10, 11).

<a id="symbol-e9a503cf10d6bf14"></a>
#### `_epizoda_50_min`

**ID:** `SYMBOL-e9a503cf10d6bf14` · **Umístění:** `73–82` · **Role:** pomocná definice

Bez vstupů. Řada z [`_cteni`](#symbol-efe70edb3632ea37): 4,6 a 4,3 mmol/l před `T0`, 3,5 mmol/l od minuty 0 do 45 po 5 min a 4,5 mmol/l od minuty 50 do 90; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) s asercí právě jedné epizody a potom [`_add_recovery_times`](../backend/report-epizody-zotaveni-frekvence.md#symbol-d3d589d35f83e7f3). Výstup: tato epizoda. Hodnoty se zde nehodnotí. Podle výskytu jména ve zdroji ho používá 3 z 11 případů modulu (č. 1, 5, 11).

<a id="symbol-3858141e2283a59b"></a>
#### `_adv`

**ID:** `SYMBOL-3858141e2283a59b` · **Umístění:** `85–88` · **Role:** pomocná definice

Vstupy: epizody a volitelný souhrn. Výstup: slovník s `hypo_count`, `hypo_events` a `hypo_recovery_stats` (předaný souhrn, jinak [`statistika_zotaveni_d1`](../backend/report-epizody-zotaveni-frekvence.md#symbol-89456e72b56aa9b7) nad epizodami). Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 5, 6, 7, 8, 9, 11).

<a id="symbol-23caf5f63d709bcf"></a>
#### `test_r05_model_od_podani_25_min_2026_10_03._h`

**ID:** `SYMBOL-23caf5f63d709bcf` · **Umístění:** `119–124` · **Role:** pomocná definice · **Vlastník:** [případ 10.3 `test_r05_model_od_podani_25_min_2026_10_03`](#symbol-b63ed75452ce13fd)

Vnořený tvůrce záznamu epizody s léčbou. Vstupy: zotavení, odstup léčby, gramy a volitelně stará metrika 15 min a odstup nadiru 10 min. Výstup: slovník s `has_rescue` `True`, `rescue_amount_raw` = gramy / 5, jednotkou `kostky`, sacharózou a nadirem 3,1 mmol/l. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 3 na ř. 126, 127, 128, 129, 130.

<a id="symbol-c4a7125e0166931e"></a>
#### `_Vysledek`

**ID:** `SYMBOL-c4a7125e0166931e` · **Umístění:** `138–146` · **Role:** pomocná definice

Atrapa výsledku dotazu s řádky. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používají ho helpery [`_FakeDb`](#symbol-89f050dad8d8c5f8).

<a id="symbol-2486164012990697"></a>
#### `_Vysledek.__init__`

**ID:** `SYMBOL-2486164012990697` · **Umístění:** `139–140` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-c4a7125e0166931e)

Uloží řádky.

<a id="symbol-cae73fb0ce35f149"></a>
#### `_Vysledek.scalars`

**ID:** `SYMBOL-cae73fb0ce35f149` · **Umístění:** `142–143` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-c4a7125e0166931e)

Vrátí sám sebe.

<a id="symbol-8d5d26fab24f23fc"></a>
#### `_Vysledek.all`

**ID:** `SYMBOL-8d5d26fab24f23fc` · **Umístění:** `145–146` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-c4a7125e0166931e)

Vrátí kopii řádků.

<a id="symbol-89f050dad8d8c5f8"></a>
#### `_FakeDb`

**ID:** `SYMBOL-89f050dad8d8c5f8` · **Umístění:** `149–154` · **Role:** pomocná definice

Atrapa DB, která na libovolný dotaz vrátí stejné připravené řádky. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 4).

<a id="symbol-c8de3525a3935416"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-c8de3525a3935416` · **Umístění:** `150–151` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-89f050dad8d8c5f8)

Uloží řádky.

<a id="symbol-99a4a0de9354fd19"></a>
#### `_FakeDb.execute`

**ID:** `SYMBOL-99a4a0de9354fd19` · **Umístění:** `153–154` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-89f050dad8d8c5f8)

Ignoruje argumenty a vrátí `_Vysledek` s uloženými řádky.

## Dohledatelnost vnořených definic

Moduly neobsahují lambdy. Pojmenované vnořené funkce a třídy (náhrady služeb, špehové, vnořené korutiny a atrapy repozitářů) nejsou samostatné test cases; podle upřesnění koordinátora mají roli pomocné definice s lexikálním vlastníkem. Každá má výše vlastní kotvu, vlastní popis a odkaz na vlastníka; vlastníkem je nejbližší obalující identita (případ, helper nebo třída). Metody tříd patří své třídě. Případy uvnitř tříd `Test*` vlastní samy sebe, třída je pomocná definice.

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy a docstringy jako „nikdy“, „NESMÍ“, „všude“ nebo „bit po bitu“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Moduly brány, pojistek `conftest.py` a části souhlasu s diagnostikou ověřují skripty, migraci nebo produkční zdroj jen textovou přítomností nebo nepřítomností řetězce, ne jejich během; meze to uvádějí. Služby, repozitáře, audit a databáze jsou v řadě případů atrapy. Tvrzení o produkčním chování (prahy, konstanty, texty souhlasů, obsah skriptů a fixture) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 228 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, podprocesy, fixture `backend/tests/conftest.py`, skripty `docker/*.sh` a `scripts/deploy-backend.ps1`, `backend/consent_texts.json`, migrace, `backend/requirements-dev.txt`, `backend/scripts/bench_report_90d.py` ani mobilní zdroj. Produkční moduly služeb, routerů, modelů a konfigurace a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
