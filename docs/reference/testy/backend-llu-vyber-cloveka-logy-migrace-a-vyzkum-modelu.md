# Testy backendu: výběr člověka v LibreLinkUp, logy, migrace a výzkumné moduly modelů A a B

**Vlastník oblasti:** vývoj / serverové testy: výběr sledovaného člověka v LibreLinkUp, jediný zdroj výjimek ze sběru chyb, souborový log s rotací, migrace Alembic na vlastní databázi a výzkumné moduly modelů A a B (M0 audit, kalibrace M3, MetaboNet, hodnocení M4, ablace nositelné elektroniky, observační kontrakt modelu B).  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_log_noise_rules_single_source_2026_09_23.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_llu_vyber_cloveka_2026_09_25.py` | `c69ddd2582b91ce56cd98eab5deb2b15bbd88472a7828488d3da54ef474cf593` | 341 |
| `backend/tests/test_log_noise_rules_single_source_2026_09_23.py` | `51915d1175d276bf1c8ac22e19f5326bb2c755264ec527ab45b768394562a48d` | 218 |
| `backend/tests/test_logging_file_handler_2026_08_25.py` | `72b9e679aea55e97f8313e7af4f9b5d197325472116eb7d16dc55d6a8aac3d78` | 116 |
| `backend/tests/test_m0_data_audit.py` | `b5d6984736c52ce99d7fea4cc71e169fb6154bc4a6d9cd5671f2a67e10bb8a99` | 112 |
| `backend/tests/test_m3_calibration.py` | `5a60abbe05ca51ad26723506fa63954b41ee49a52289b7aae453252ddc0cc2da` | 152 |
| `backend/tests/test_metabonet_external.py` | `387cfcf100288bb8f79ddb103927ed967bb541507ce45dbd24d7bc7e62b7011d` | 150 |
| `backend/tests/test_migrations.py` | `f57dfa844cdca0b677de52a1ba71e9a1038310f75335ff25c63bba01dd3ea205` | 233 |
| `backend/tests/test_model_a_m4_evaluation.py` | `c9ef66eaf9c05fdac8c1b413a29ba876e04a83754e8233b9d33810c35e0da351` | 234 |
| `backend/tests/test_model_a_v2_wearable_ablation.py` | `1b8176ca08d29f695cada3f7ca61f0402ca8f738149d90479150da96ff48e707` | 135 |
| `backend/tests/test_model_b_data_contract.py` | `96aa92f4a00af90345580c3a5bd64e25bf519132fbfd737139ebb162844c4a53` | 599 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Libre na serveru](../backend/libre-server.md) · [Serverový sběr chyb](../backend/serverovy-sber-chyb.md) · [Logování](../backend/logovani-a-redakce.md) · [Kalibrace modelu A](../backend/model-a-kalibrace.md) · [Hodnocení modelu A](../backend/model-a-hodnoceni.md) · [Kontrakty modelů B a C](../backend/model-bc-kontrakty.md)

Deset serverových testových modulů bez společného tématu: dva provozní (výběr sledovaného člověka u účtu LibreLinkUp a jediný zdroj výjimek ze sběru chyb), dva infrastrukturní (souborový log s rotací a migrace Alembic) a šest výzkumných modulů modelů A a B. Modul výběru člověka potřebuje databázi a HTTP klienta aplikace z fixture sady, modul migrací skutečný PostgreSQL; ostatní moduly pracují nad syntetickými daty, dočasnými soubory a čtením souborů jako textu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o chování

Testy nedokládají klinickou správnost modelů ani spolehlivost provozu. Dokládají konkrétní výstupy nad syntetickými daty, atrapou cloudu nebo dočasnými soubory. Příklady:

- [Modul 1, případ 1](#symbol-828bffa31c0a7e16): při dvou lidech v účtu poller stáhne graf jen pro uložené `patient_id` a uloží jen jeho hodnotu 9,0; jedna modelová situace.
- [Modul 1, případ 6](#symbol-75dc3fbd83fc6820): připojení účtu se dvěma lidmi bez volby vrátí 409 `LLU_MULTIPLE_PATIENTS` se seznamem iniciál a nic neuloží.
- [Modul 2, případ 12](#symbol-44db7303e8c4af57): trubka `grep` složená z pravidel JSON nad ukázkovým logem vyloučí řádek passlib a ponechá 2 skutečné chyby; běží jen s `bash` a `grep`.
- [Modul 3, případ 4](#symbol-4929aa1b6b2d7cc6): soubor místo adresáře logu nevyhodí výjimku, nepřidá handler a zaloguje `logging.file_handler_failed`.
- [Modul 4, případ 1](#symbol-d74f32a90f514fdf): audit nad syntetickými 2 dny počítá 576 způsobilých řádků, 48 nezávislých hodinových oken a 1 hypo L1.
- [Modul 5, případ 6](#symbol-76435fdd924a884e): profil `tail050` má v pásmu `falling_low` pro 90 % dolní nepokrytí 0,005 a horní 0,095.
- [Modul 6, případ 1](#symbol-548d83358c5fc0a0): studie `AZT1D`, `HUPA-UCM` a `OhioT1DM` jsou z externího hodnocení vyloučené, `DCLP3` ne.
- [Modul 7, případ 1](#symbol-f7934400e7c55dc2): upgrade na head založí 7 vyjmenovaných tabulek ve vlastní databázi `glucobite_migtest`.
- [Modul 8, případ 3](#symbol-e3f1895cabd509e7): hodnotitel M4 vrací `NOT_EVALUATED` a `COLLECTING` a nezávisí na pořadí řádků.
- [Modul 9, případ 5](#symbol-6f18eec42eb9901f): brána ablace nositelné elektroniky má tři verdikty podle intervalu zlepšení a rozdílu MAE.
- [Modul 10, případ 6](#symbol-ed10ea55bf5c3200): rekonstrukce CGM z minulosti dá v čase jídla 6,0 mmol/l, ne budoucí hodnotu 30,0.

Atrapy (podvržený cloud Abbott, dočasné soubory, syntetické datasety a exporty) nahrazují skutečné služby a data; případy proto nedokládají chování proti skutečnému LibreLinkUp, skutečnému logu kontejneru ani skutečným výzkumným datům. Citlivé hodnoty (syntetický e-mail, heslo a token atrapy a výchozí adresa testovací databáze s přihlašovacími údaji) se neopisují.

V souborech je 125 evidovaných identit: 79 terminálních test cases, 35 vlastních pomocných definic (31 funkcí a tříd nejvyšší úrovně včetně fixture a 4 pojmenované vnořené funkce: dvě metody třídy `_FakeAbbott` a dvě funkce uvnitř fixture `abbott`), 10 registračních kořenů (každý modul jako celek) a 1 místo čtení konfigurace (`TEST_DATABASE_URL` v modulu 7). Lambdy ani vnořené anonymní callbacky ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, sacharidy v gramech, čas v sekundách, minutách nebo jako datum a čas UTC, velikost logu v bajtech, pokrytí, dostupnost a TIR v %. Čísla v testech jsou syntetická vstupní data nebo očekávané výstupy; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani vhodnost modelů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md) — datový kontrakt CGM `cgm-contract-v2`: vyřazení řádků a štítky t+30 v M0 auditu (modul 4, případ 1).
- [CALC-MODEL-A-CALIBRATION](../../medicina/model-a-kalibrace.md) — konformní kalibrace intervalů M3 a profily rekalibrace (modul 5).
- [CALC-MODEL-A-M4](../../medicina/model-a-hodnoceni.md) — hodnocení postupu M4 proti persistenci, dostupnost a schéma shadow exportu (modul 8).
- [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md) — observační epizoda modelu B, kauzální IOB, rekonstrukce a efektivní velikost (modul 10).

Případy modulů 1, 2, 3, 6, 7 a 9, případy 2 až 6 modulu 4 a případy 11 až 15 modulu 10 vlastní CALC vazbu nemají; u každého je důvod uvedený. Kalibrace a hodnocení se týkají výzkumných intervalů a predikcí modelu A, ne alarmů ani dávky. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_llu_vyber_cloveka_2026_09_25.py`

**Zdroj:** `backend/tests/test_llu_vyber_cloveka_2026_09_25.py`

Serverový modul (25. 9. 2026, INT01, Q16 B) hlídá výběr sledovaného člověka u účtu LibreLinkUp: poller bere data jen pro uložené `patient_id` a nikdy ho nepřepíše jiným; když uložený člověk ze seznamu zmizí, nic se neuloží a stav `patient_missing` je vidět v API. Docstring cituje rozhodnutí majitele a popisuje dřívější chybu: poller bral ze seznamu vždy první položku `data[0]` a jejím ID přepisoval uložené `patient_id`. Podle docstringu jde test přes skutečný poller [`LibreLinkUpPoller`](../backend/libre-server.md#symbol-3dd2ea3a4d06ef0e) včetně [`LibreLinkUpPoller._get_connections`](../backend/libre-server.md#symbol-6f4fbe39c017c382) a přes skutečný handler `HTTPException` v `main.py` ([`http_exception_handler`](../backend/zivotni-cyklus.md#symbol-89498097899a41dc)); podvržená je jen HTTP vrstva Abbottu přes `httpx.MockTransport`. Podvržený cloud tvoří třída [`_FakeAbbott`](#symbol-7810798d92328965), přesměrování klienta polleru fixture [`abbott`](#symbol-d97a0b75919aa3a8). Uložené spojení zakládá [`_stored_connection`](#symbol-1c7bbd868b51d9ff), uložené hodnoty čte [`_values`](#symbol-bece2ac764d77020) a řádek spojení [`_row`](#symbol-2935e6a5d8334bf2). Konstanty `FERNET_KEY` (klíč vygenerovaný při importu), `TY`, `KAMARAD` a `ZMIZELY` (syntetická ID ve tvaru UUID) nemají vlastní identitu. Syntetický e-mail, heslo a token atrapy se neopisují. Příprava závisí na fixture `db`, `test_user`, `client` a `auth_headers` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Všech 11 případů jsou asynchronní funkce bez dekorátoru `@pytest.mark.asyncio` a bez `pytestmark`; spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-828bffa31c0a7e16"></a>
#### 1. Poller bere uloženého člověka, i když je v seznamu druhý

**ID:** `SYMBOL-828bffa31c0a7e16` · **Funkce:** `142–159` · **Původní název:** `test_poller_bere_ulozeneho_cloveka_i_kdyz_je_v_seznamu_druhy`

**Příprava:** Atrapa vrací dva lidi v pořadí kamarád (3,2 mmol/l) a uložený člověk `TY` (9,0 mmol/l); [`_stored_connection`](#symbol-1c7bbd868b51d9ff) založí aktivní spojení s `patient_id` `TY`. Pak se volá [`LibreLinkUpPoller.sync_from_db`](../backend/libre-server.md#symbol-4b7ce0130e05b1d8) pro testovacího uživatele.

**Požadovaný assert contract:** Výsledek má `status` `ok`; atrapa zaznamenala stažení grafu jen pro `TY`; uložené hodnoty uživatele z [`_values`](#symbol-bece2ac764d77020) jsou přesně `[9.0]`; `conn.patient_id` zůstává `TY`.

**Meze:** Jedna modelová situace se dvěma lidmi; že poller ID nepřepíše v jiných situacích, tento případ nedokládá. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-4a25ec8804fb0949"></a>
#### 2. Zmizelý uložený člověk: nic se nebere a hlásí se `patient_missing`

**ID:** `SYMBOL-4a25ec8804fb0949` · **Funkce:** `162–180` · **Původní název:** `test_poller_zmizely_clovek_nebere_nic_a_hlasi_patient_missing`

**Příprava:** Atrapa vrací kamaráda a `TY`; uložené `patient_id` je `ZMIZELY`, který v seznamu není. Volá se [`LibreLinkUpPoller.sync_from_db`](../backend/libre-server.md#symbol-4b7ce0130e05b1d8).

**Požadovaný assert contract:** `status` je `patient_missing` a `patients_count` 2; graf se nestáhl pro nikoho; uložené hodnoty jsou prázdné; `conn.patient_id` zůstává `ZMIZELY`; [`patient_state`](../backend/libre-server.md#symbol-a2ec987b9d91430f) pro uživatele vrací `status` `patient_missing`.

**Meze:** Komentář odkazuje na kontrolu přes API v jiném případě (č. 11); zde se čte jen stav v paměti modulu polleru. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-d07d4627a16706de"></a>
#### 3. Jediný člověk, který odpovídá uloženému ID, funguje beze změny

**ID:** `SYMBOL-d07d4627a16706de` · **Funkce:** `183–195` · **Původní název:** `test_legacy_jeden_clovek_ktery_sedi_je_beze_zmeny`

**Příprava:** Atrapa vrací jen `TY`, uložené ID je `TY`.

**Požadovaný assert contract:** `status` `ok`, graf jen pro `TY`, uložené hodnoty `[9.0]`; [`patient_state`](../backend/libre-server.md#symbol-a2ec987b9d91430f) vrací přesně slovník se `status` `ok`, `patients_count` 1 a klíčem `checked_at`.

**Meze:** Hodnota `checked_at` se porovnává sama se sebou; kontroluje se jen přítomnost klíče, ne čas. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-39f0694710fbccac"></a>
#### 4. Bez uloženého ID si poller jediného člověka převezme

**ID:** `SYMBOL-39f0694710fbccac` · **Funkce:** `198–208` · **Původní název:** `test_legacy_bez_ulozeneho_id_a_jeden_clovek_si_ho_prevezme`

**Příprava:** Atrapa vrací jen `TY`, uložené `patient_id` je `None`.

**Požadovaný assert contract:** `status` `ok`, `conn.patient_id` je po synchronizaci `TY` a uložené hodnoty jsou `[9.0]`.

**Meze:** Stažení grafu se zde nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-a558028a014d4e0b"></a>
#### 5. Bez uloženého ID a se dvěma lidmi poller nehádá

**ID:** `SYMBOL-a558028a014d4e0b` · **Funkce:** `211–224` · **Původní název:** `test_legacy_bez_ulozeneho_id_a_vic_lidi_nehada`

**Příprava:** Atrapa vrací kamaráda a `TY`, uložené `patient_id` je `None`.

**Požadovaný assert contract:** `status` je `patient_selection_required`; graf se nestáhl; uložené hodnoty jsou prázdné; `conn.patient_id` zůstává `None`.

**Meze:** Docstring říká, že se nehádá `data[0]` a čeká se na volbu; jak se volba provede, ukazují případy 6 až 9 přes API. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-75dc3fbd83fc6820"></a>
#### 6. Připojení se dvěma lidmi bez volby vrátí 409 se seznamem

**ID:** `SYMBOL-75dc3fbd83fc6820` · **Funkce:** `238–262` · **Původní název:** `test_connect_se_dvema_lidmi_bez_volby_vrati_409_se_seznamem`

**Příprava:** Atrapa vrací kamaráda (Karel Novák) a `TY` (Jana Černá). Klient s hlavičkami přihlášení pošle `POST /api/v1/libre/connect` se syntetickým e-mailem a heslem, bez `patient_id`. Endpoint je [`connect`](../backend/libre-server.md#symbol-41b5fa0869aa197b).

**Požadovaný assert contract:** Status 409; tělo má `error` `LLU_MULTIPLE_PATIENTS`, `status_code` 409, neprázdnou textovou `message` a `patients` přesně `[{"patient_id": KAMARAD, "initials": "K. N."}, {"patient_id": TY, "initials": "J. Č."}]`; text odpovědi neobsahuje `Karel` ani `Novák`; řádek spojení uživatele z [`_row`](#symbol-2935e6a5d8334bf2) neexistuje.

**Meze:** Že celé jméno do odpovědi nejde, ověřuje jen pro jméno a příjmení kamaráda. Tvar těla vzniká v handleru `HTTPException`, který se zde nečetl. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-e5cfb21c703744e2"></a>
#### 7. S volbou se uloží zvolený člověk, ne první v seznamu

**ID:** `SYMBOL-e5cfb21c703744e2` · **Funkce:** `265–280` · **Původní název:** `test_connect_se_zvolenym_clovekem_ulozi_jeho_patient_id`

**Příprava:** Atrapa vrací kamaráda a `TY`; `POST /api/v1/libre/connect` s `patient_id` `TY`.

**Požadovaný assert contract:** Status 200; řádek spojení z [`_row`](#symbol-2935e6a5d8334bf2) existuje a má `patient_id` `TY`.

**Meze:** Jiné části odpovědi se nekontrolují. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-dc7f709e2929dbd2"></a>
#### 8. Zvolený člověk, který v účtu není, vrátí 422

**ID:** `SYMBOL-dc7f709e2929dbd2` · **Funkce:** `283–297` · **Původní název:** `test_connect_se_zvolenym_ktery_v_uctu_neni_vrati_422`

**Příprava:** Atrapa vrací jen `TY`; `POST` s `patient_id` `ZMIZELY`.

**Požadovaný assert contract:** Status 422; tělo má `error` `LLU_PATIENT_NOT_FOUND`, `status_code` 422 a `patients` přesně `[{"patient_id": TY, "initials": "J. Č."}]`; řádek spojení neexistuje.

**Meze:** Text `message` se nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-f5fb7e52fc4e0751"></a>
#### 9. Jediný člověk bez volby se uloží jako dosud

**ID:** `SYMBOL-f5fb7e52fc4e0751` · **Funkce:** `300–310` · **Původní název:** `test_connect_s_jednim_clovekem_bez_volby_funguje_jako_dnes`

**Příprava:** Atrapa vrací jen `TY`; `POST` bez `patient_id`.

**Požadovaný assert contract:** Status 200 a uložený řádek má `patient_id` `TY`.

**Meze:** Jiné části odpovědi se nekontrolují. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-c233b618794c3e4d"></a>
#### 10. `patient_id` mimo povolený tvar neprojde validací

**ID:** `SYMBOL-c233b618794c3e4d` · **Funkce:** `313–323` · **Původní název:** `test_connect_patient_id_mimo_tvar_neprojde_validaci`

**Příprava:** Atrapa vrací jen `TY`; `POST` s `patient_id` `../admin`. Případ nežádá fixture `db`.

**Požadovaný assert contract:** Status 422.

**Meze:** Docstring uvádí povolené znaky `[A-Za-z0-9-]`, protože ID jde do cesty URL; test zkouší jen jednu hodnotu s tečkami a lomítkem a nekontroluje tělo chyby ani to, že se nic neuložilo. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

<a id="symbol-3a679c73d780737e"></a>
#### 11. Stav připojení hlásí `patient_missing`

**ID:** `SYMBOL-3a679c73d780737e` · **Funkce:** `326–341` · **Původní název:** `test_status_rekne_patient_missing`

**Příprava:** Atrapa vrací jen kamaráda; uložené ID je `ZMIZELY`; jednou proběhne [`LibreLinkUpPoller.sync_from_db`](../backend/libre-server.md#symbol-4b7ce0130e05b1d8). Pak `GET /api/v1/libre/status` ([`get_status`](../backend/libre-server.md#symbol-fcc2fb79451214f3)).

**Požadovaný assert contract:** Status 200; tělo má `connected` `True`, `patient_id` `ZMIZELY`, `patient_status` `patient_missing` a `patients_count` 1.

**Meze:** Výsledek synchronizace se zde nekontroluje; jak stav zobrazí mobil, test nedokládá. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (výběr člověka v serverovém polleru vlastní CALC kartu nemá; karta `CALC-LLU-PATIENT-CHOICE` popisuje výběr v telefonní službě).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-llu-vyber-cloveka-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_llu_vyber_cloveka_2026_09_25.py` · **Umístění:** `1–341` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (25. 9. 2026) cituje rozhodnutí majitele Q16 B, popisuje dřívější chybu s položkou `data[0]` a modelovou situaci: Abbott vrátí kamaráda s 3,2 a uloženého člověka s 9,0, do DB smí jen 9,0. Importuje `httpx`, `pytest`, `Fernet`, `select`, `settings`, modely `GlucoseReading` a `LibreConnection` a `services.libre_link_up_poller` jako `llu`. Konstanty `FERNET_KEY`, `TY`, `KAMARAD` a `ZMIZELY` nemají vlastní identitu. Nemá `pytestmark` ani parametrizaci; případy jsou asynchronní.

<a id="symbol-94cf6b38f0a5dc87"></a>
#### `_now`

**ID:** `SYMBOL-94cf6b38f0a5dc87` · **Umístění:** `41–44` · **Role:** pomocná definice

Bez vstupu. Vrátí aktuální čas v UTC. Komentář: žádné pevné datum, poller se ptá skutečných hodin. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používají ho helpery [`_FakeAbbott`](#symbol-7810798d92328965), [`_person`](#symbol-e94c2c4929c029a9). Ve třídě ho volá metoda [`_FakeAbbott.handler`](#symbol-0ba9a7d2d1cec987).

<a id="symbol-e94c2c4929c029a9"></a>
#### `_person`

**ID:** `SYMBOL-e94c2c4929c029a9` · **Umístění:** `47–56` · **Role:** pomocná definice

Vstupy: ID člověka, jméno, příjmení a glykémie v mmol/l. Vrátí slovník osoby ve tvaru odpovědi `/llu/connections`: `patientId`, `firstName`, `lastName`, senzor se sériovým číslem z prvních čtyř znaků ID a aktivací před 2 dny a `glucoseMeasurement` s hodnotou, jednotkou 0 a časem před 1 minutou bez mikrosekund. Čas bere z [`_now`](#symbol-94cf6b38f0a5dc87). Podle výskytu jména ve zdroji ho používá všech 11 případů modulu.

<a id="symbol-7810798d92328965"></a>
#### `_FakeAbbott`

**ID:** `SYMBOL-7810798d92328965` · **Umístění:** `59–88` · **Role:** pomocná definice

Třída podvrženého cloudu LibreLinkUp (docstring: přihlášení, `/connections` a `/graph`). Drží seznam lidí a seznam ID, pro která se stahoval graf; logiku mají metody [`_FakeAbbott.__init__`](#symbol-46309ad5c35c8920) a [`_FakeAbbott.handler`](#symbol-0ba9a7d2d1cec987). Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používá ho helper [`abbott`](#symbol-d97a0b75919aa3a8).

<a id="symbol-46309ad5c35c8920"></a>
#### `_FakeAbbott.__init__` (vnořená funkce)

**ID:** `SYMBOL-46309ad5c35c8920` · **Umístění:** `62–64` · **Role:** pomocná definice · **Vlastník:** [`_FakeAbbott`](#symbol-7810798d92328965)

Konstruktor. Vstup: seznam lidí. Uloží ho do `people` a založí prázdný seznam `graph_calls`. Instance vznikají ve fixture [`abbott`](#symbol-d97a0b75919aa3a8) a v její vnořené funkci [`abbott._set`](#symbol-1bb10b8a5e192460).

<a id="symbol-0ba9a7d2d1cec987"></a>
#### `_FakeAbbott.handler` (vnořená funkce)

**ID:** `SYMBOL-0ba9a7d2d1cec987` · **Umístění:** `66–88` · **Role:** pomocná definice · **Vlastník:** [`_FakeAbbott`](#symbol-7810798d92328965)

Vstup: `httpx.Request`. Podle cesty vrací: pro `/llu/auth/login` stav 200 s přihlašovacím tiketem (syntetický token, platnost hodinu od teď podle [`_now`](#symbol-94cf6b38f0a5dc87), uživatel `user-1`); pro `/llu/connections` stav 200 se seznamem lidí; pro `/llu/connections/{id}/graph` zapíše ID do `graph_calls` a vrátí 200 s `connection` (ID a `glucoseMeasurement` toho člověka) a prázdným `graphData`, nebo 404, pokud člověk v seznamu není; pro jinou cestu 404. Jako transport ho používá [`abbott._factory`](#symbol-07edb39829c467b2).

<a id="symbol-d97a0b75919aa3a8"></a>
#### `abbott`

**ID:** `SYMBOL-d97a0b75919aa3a8` · **Umístění:** `92–113` · **Role:** pomocná definice

Fixture (rozsah funkce, bez `autouse`), podle docstringu nasměruje httpx klienta polleru na atrapu. Přes `monkeypatch` nahradí `llu.httpx.AsyncClient` továrnou [`abbott._factory`](#symbol-07edb39829c467b2) a nastaví `settings.credentials_encryption_key` na `FERNET_KEY`; vyprázdní `llu._auth_cache` a `llu._patient_state`, pokud existuje. Případům předá funkci [`abbott._set`](#symbol-1bb10b8a5e192460); po testu obě cache znovu vyprázdní. Výchozí atrapa má prázdný seznam lidí. Jménem ji žádá všech 11 případů modulu.

<a id="symbol-07edb39829c467b2"></a>
#### `abbott._factory` (vnořená funkce)

**ID:** `SYMBOL-07edb39829c467b2` · **Umístění:** `97–99` · **Role:** pomocná definice · **Vlastník:** [`abbott`](#symbol-d97a0b75919aa3a8)

Vstupy: libovolné argumenty `httpx.AsyncClient`. Doplní `transport` jako `httpx.MockTransport` s metodou `handler` atrapy, která je právě ve stavu fixture, a vytvoří skutečného klienta původní třídou. Každý HTTP požadavek polleru tak jde na [`_FakeAbbott.handler`](#symbol-0ba9a7d2d1cec987).

<a id="symbol-1bb10b8a5e192460"></a>
#### `abbott._set` (vnořená funkce)

**ID:** `SYMBOL-1bb10b8a5e192460` · **Umístění:** `106–108` · **Role:** pomocná definice · **Vlastník:** [`abbott`](#symbol-d97a0b75919aa3a8)

Vstup: seznam lidí. Vytvoří novou atrapu [`_FakeAbbott`](#symbol-7810798d92328965), uloží ji do stavu fixture a vrátí ji; případy z ní čtou `graph_calls`.

<a id="symbol-1c7bbd868b51d9ff"></a>
#### `_stored_connection`

**ID:** `SYMBOL-1c7bbd868b51d9ff` · **Umístění:** `116–128` · **Role:** pomocná definice

Asynchronní. Vstupy: DB session, ID uživatele a `patient_id` (může být `None`). Vytvoří [`LibreLinkUpPoller`](../backend/libre-server.md#symbol-3dd2ea3a4d06ef0e) s `FERNET_KEY` a aktivní `LibreConnection` se syntetickým e-mailem a heslem zašifrovanými přes [`LibreLinkUpPoller._encrypt`](../backend/libre-server.md#symbol-de92c5fdfabb55c6), regionem `api-eu.libreview.io` a daným `patient_id`; přidá ji do session a provede `flush`. Vrátí dvojici poller a spojení. Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 1, 2, 3, 4, 5, 11).

<a id="symbol-bece2ac764d77020"></a>
#### `_values`

**ID:** `SYMBOL-bece2ac764d77020` · **Umístění:** `131–135` · **Role:** pomocná definice

Asynchronní. Vstupy: DB session a ID uživatele. Vrátí seřazené hodnoty `GlucoseReading.value` uživatele zaokrouhlené na 1 desetinné místo. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-2935e6a5d8334bf2"></a>
#### `_row`

**ID:** `SYMBOL-2935e6a5d8334bf2` · **Umístění:** `231–235` · **Role:** pomocná definice

Asynchronní. Vstupy: DB session a ID uživatele. Vrátí jediný řádek `LibreConnection` uživatele, nebo `None` (`scalar_one_or_none`). Podle výskytu jména ve zdroji ho používají 4 z 11 případů modulu (č. 6, 7, 8, 9).

## Modul 2: `test_log_noise_rules_single_source_2026_09_23.py`

**Zdroj:** `backend/tests/test_log_noise_rules_single_source_2026_09_23.py`

Serverový modul (23. 9. 2026) hlídá, že seznam jmenovitých výjimek ze sběru chyb má jediný zdroj `backend/utils/log_noise_rules.json`. Docstring popisuje dřívější dva opisy (backend `_NOISE_FILTER_RULES` a natvrdo `grep -v` ve `scripts/health-check.ps1`) a pět oblastí A až E: backend čte pravidla z JSON, pravidlo passlib × bcrypt zůstalo, health-check nemá vlastní opis a zůstává ASCII, vadný soubor znamená žádná pravidla s důvodem a tvar `grep` skládaný z JSON funguje. Testy volají [`_load_noise_rules`](../backend/serverovy-sber-chyb.md#symbol-877fb93191c7c885), [`pipeline_status`](../backend/serverovy-sber-chyb.md#symbol-863f7ec5a06421be) a [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) z `utils.logging_telemetry` ([serverový sběr chyb](../backend/serverovy-sber-chyb.md)) a čtou soubor JSON jako text. Oddíl C (tři případy nad skriptem [kontroly zdraví](../provoz/kontrola-zdravi.md) a jejich pomocník `_ps1_kod`) je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Cesty se odvozují od umístění testu (kořen repozitáře o dvě úrovně výš). Konstanty `_KOREN`, `_JSON`, `_PASSLIB` (trojice ID, logger a začátek zprávy) a `_LOG` (ukázkový log se čtyřmi řádky) nemají vlastní identitu. Fixture [`setup_schema`](#symbol-3cabfd9de5545f3f) podle docstringu nahrazuje fixture sady, protože modul nepotřebuje DB. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Jeden případ je parametrizovaný (4 instance) a jeden má dekorátor `@pytest.mark.skipif`.

### Dohledatelné test cases

<a id="symbol-f7a1ca4cb86b37fc"></a>
#### 1. Pravidla v paměti backendu jsou přesně ta ze souboru JSON

**ID:** `SYMBOL-f7a1ca4cb86b37fc` · **Funkce:** `78–82` · **Původní název:** `test_a_backend_rules_equal_the_json_file`

**Příprava:** Pravidla ze souboru čte [`_json_rules`](#symbol-a772b0ee06fac936); z každého se vezme trojice `id`, `logger` a `message_prefix`.

**Požadovaný assert contract:** `tel._NOISE_RULES_ERROR` je `None` a `tel._NOISE_FILTER_RULES` se rovná n-tici těchto trojic ve stejném pořadí.

**Meze:** Případ čte stav modulu po jeho importu; načítání se znovu nespouští. Obsah pravidel neposuzuje. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-40df96db41a6b3b7"></a>
#### 2. Stav pipeline hlásí počet načtených pravidel

**ID:** `SYMBOL-40df96db41a6b3b7` · **Funkce:** `85–90` · **Původní název:** `test_a_pipeline_status_reports_the_source`

**Příprava:** Volá se [`pipeline_status`](../backend/serverovy-sber-chyb.md#symbol-863f7ec5a06421be).

**Požadovaný assert contract:** `noise_rules_loaded` se rovná počtu pravidel v JSON a `noise_rules_error` je `None`.

**Meze:** Docstring zdůvodňuje, proč dohled počet potřebuje; jak ho dohled zobrazí, test nekontroluje. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-01f6040288df9e68"></a>
#### 3. Pravidlo passlib × bcrypt po sjednocení zůstalo

**ID:** `SYMBOL-01f6040288df9e68` · **Funkce:** `97–98` · **Původní název:** `test_b_passlib_rule_survived_the_merge`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** Trojice `_PASSLIB` (`passlib_bcrypt_version`, `passlib.handlers.bcrypt`, `(trapped) error reading bcrypt version`) je v `tel._NOISE_FILTER_RULES`.

**Meze:** Komentář u konstanty uvádí 33 hlášení za 4 dny, kdyby pravidlo zmizelo; jde o tvrzení autora testu, ne o výsledek testu. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-0b52e731ea1d1719"></a>
#### 4. Pravidla v JSON jsou pojmenovaná, konkrétní a zdůvodněná

**ID:** `SYMBOL-0b52e731ea1d1719` · **Funkce:** `101–114` · **Původní název:** `test_b_every_json_rule_is_named_specific_and_justified`

**Příprava:** Pro každé pravidlo z [`_json_rules`](#symbol-a772b0ee06fac936).

**Požadovaný assert contract:** Má aspoň klíče `id`, `logger`, `message_prefix` a `reason`; `id` se neopakuje; `logger` nemá mezeru; `message_prefix` má aspoň 10 znaků, neobsahuje apostrof ani nový řádek a má jen znaky ASCII; `reason` má po oříznutí aspoň 40 znaků.

**Meze:** Docstring mluví o třech tvrdých pravidlech ze záhlaví `logging_telemetry.py`; záhlaví se zde nečetlo a test kontroluje uvedený výčet podmínek. Tvar `id` (malá písmena, podtržítka) tento případ nekontroluje. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-8443cbe8a64de242"></a>
#### 5. Přesunuto do soukromé části testu

**ID:** `SYMBOL-8443cbe8a64de242` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_c_health_check_reads_the_same_file_and_has_no_copy`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_log_noise_rules_single_source_2026_09_23.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-ceb1d8b096192f5e"></a>
#### 6. Přesunuto do soukromé části testu

**ID:** `SYMBOL-ceb1d8b096192f5e` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_c_health_check_stays_pure_ascii`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_log_noise_rules_single_source_2026_09_23.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-f557d5ad9e0e4802"></a>
#### 7. Přesunuto do soukromé části testu

**ID:** `SYMBOL-f557d5ad9e0e4802` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_c_health_check_has_the_fail_safe_branch`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_log_noise_rules_single_source_2026_09_23.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-5c7ad5ba143c1ea1"></a>
#### 8. Chybějící soubor dá žádná pravidla a důvod

**ID:** `SYMBOL-5c7ad5ba143c1ea1` · **Funkce:** `126–129` · **Původní název:** `test_d_missing_file_means_no_rules_and_a_reason`

**Příprava:** [`_load_noise_rules`](../backend/serverovy-sber-chyb.md#symbol-877fb93191c7c885) dostane cestu k neexistujícímu `neexistuje.json` v `tmp_path`.

**Požadovaný assert contract:** Pravidla jsou prázdná n-tice a chyba je neprázdná a obsahuje `FileNotFoundError`.

**Meze:** Jak se chyba zapíše do logu nebo do stavu, tento případ nekontroluje. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-f64b8dff184b98ba"></a>
#### 9. Rozbitý JSON dá žádná pravidla a důvod

**ID:** `SYMBOL-f64b8dff184b98ba` · **Funkce:** `132–137` · **Původní název:** `test_d_broken_json_means_no_rules_and_a_reason`

**Příprava:** Do `rozbity.json` v `tmp_path` se zapíše neplatný JSON `{'rules': [`.

**Požadovaný assert contract:** Pravidla jsou prázdná n-tice a chyba je neprázdná.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-ee03553958613b3f"></a>
#### 10. Jedno vadné pravidlo vypne celý seznam

**ID:** `SYMBOL-ee03553958613b3f` · **Funkce:** `149–156` · **Dekorátor:** ř. 140–148 · **Původní název:** `test_d_one_bad_rule_disables_the_whole_list`

**Příprava:** Parametrizace `rule, duvod` se 4 instancemi: příliš krátký prefix `short`, `id` s mezerou a velkými písmeny, logger s mezerou a prefix s apostrofem. Soubor `r.json` obsahuje pravidlo passlib z [`_rule`](#symbol-97636d6b34d8f443) a jedno vadné pravidlo.

**Požadovaný assert contract:** Pravidla jsou prázdná n-tice a chyba je neprázdná.

**Meze:** Docstring: vadný soubor znamená žádná pravidla, ne jen ta dobrá. Ani pravidlo z [`_rule`](#symbol-97636d6b34d8f443), ani vadná pravidla nemají klíč `reason`; zda loader soubor odmítá kvůli jmenované vadě, nebo z jiného důvodu, test nerozlišuje. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-082e410c18fe0ac9"></a>
#### 11. Načtené pravidlo filtr opravdu použije, jen pro přesný logger

**ID:** `SYMBOL-082e410c18fe0ac9` · **Funkce:** `159–175` · **Původní název:** `test_d_the_filter_itself_still_works_with_loaded_rules`

**Příprava:** Sběrač `tel.collector` ([`ServerErrorCollector`](../backend/serverovy-sber-chyb.md#symbol-d4680c9e5906080c)) se vynuluje metodou [`reset`](../backend/serverovy-sber-chyb.md#symbol-d285e0d9d0a616df). [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) dostane varování z loggeru `passlib.handlers.bcrypt` se zprávou začínající prefixem pravidla a s tracebackem; pak varování se stejným začátkem zprávy z loggeru `services.auth`.

**Požadovaný assert contract:** Po prvním volání vrátí [`pending`](../backend/serverovy-sber-chyb.md#symbol-0299cad5e8d1e424) 0 a [`status`](../backend/serverovy-sber-chyb.md#symbol-c7a82fe66b807f22) má `noise_filter_rules` přesně `{"passlib_bcrypt_version": 1}`; po druhém vrátí [`pending`](../backend/serverovy-sber-chyb.md#symbol-0299cad5e8d1e424) 1. Na konci se sběrač znovu vynuluje.

**Meze:** Závisí na tom, že pravidlo passlib je v načteném seznamu (případ 3). Zkouší se jen úroveň `warning`. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-44db7303e8c4af57"></a>
#### 12. Tvar grep skládaný z JSON vyloučí passlib a nechá skutečné chyby

**ID:** `SYMBOL-44db7303e8c4af57` · **Funkce:** `197–218` · **Dekorátor:** ř. 195–196 · **Původní název:** `test_e_grep_built_from_json_excludes_passlib_and_keeps_real_errors`

**Příprava:** Dekorátor `@pytest.mark.skipif` případ přeskočí, když chybí `bash` nebo `grep`. Do `log.txt` v `tmp_path` se zapíše `_LOG` (řádek passlib s tracebackem, řádek ERROR s tracebackem, řádek INFO a řádek CRITICAL). Z pravidel [`_json_rules`](#symbol-a772b0ee06fac936) se složí přepínače `-e '<prefix>'` a v `bash -c` se spustí trubka `grep -iE 'traceback|critical'` a `grep -vF` s nimi, s počítáním řádků.

**Požadovaný assert contract:** Trubka s vyloučením vypíše `2`; počet zachycených řádků s celým prefixem passlib je `1`; trubka bez vyloučení vypíše `3`.

**Meze:** Docstring: stejná trubka jako ve skriptu kontroly zdraví, jen nad ukázkovým logem; skutečný skript ani `docker compose logs` se nespouštějí. Výsledek závisí na všech pravidlech v JSON. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-log-noise-rules-single-source-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_log_noise_rules_single_source_2026_09_23.py` · **Umístění:** `1–218` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (23. 9. 2026) vysvětluje sjednocení dvou opisů výjimek na delší tvar `(trapped) error reading bcrypt version`, oblasti A až E a to, že testy nevyžadují PostgreSQL. Importuje `json`, `shutil`, `subprocess`, `Path`, `pytest` a `utils.logging_telemetry` jako `tel`. Konstanty `_KOREN`, `_JSON`, `_PASSLIB` a `_LOG` nemají vlastní identitu; konstantu `_PS1` commit `700456a50` odebral spolu s oddílem C. Nemá `pytestmark` ani asynchronní případy; jeden případ je parametrizovaný (4 instance) a jeden se přeskočí bez `bash` nebo `grep`.

<a id="symbol-3cabfd9de5545f3f"></a>
#### `setup_schema`

**ID:** `SYMBOL-3cabfd9de5545f3f` · **Umístění:** `63–65` · **Role:** pomocná definice

Fixture s rozsahem `session`, bez `autouse` v dekorátoru; jen provede `yield`. Docstring: prázdné přepsání, testy modulu nepotřebují DB. Přepisuje stejnojmennou fixture z `backend/tests/conftest.py`, která se zde nečetla. Jménem ji žádný případ nežádá.

<a id="symbol-a772b0ee06fac936"></a>
#### `_json_rules`

**ID:** `SYMBOL-a772b0ee06fac936` · **Umístění:** `68–71` · **Role:** pomocná definice

Bez vstupu. Ověří, že soubor `_JSON` existuje (jinak selže aserce se zprávou o jediném zdroji výjimek), načte ho jako UTF-8 JSON a vrátí seznam `rules`. Podle výskytu jména ve zdroji ho používá 5 z 12 případů modulu (č. 1, 2, 4, 5, 12).

<a id="symbol-52befaa61309b8d7"></a>
#### `_ps1_kod`

**ID:** `SYMBOL-52befaa61309b8d7` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `_ps1_kod`

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_log_noise_rules_single_source_2026_09_23.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-97636d6b34d8f443"></a>
#### `_rule`

**ID:** `SYMBOL-97636d6b34d8f443` · **Umístění:** `178–179` · **Role:** pomocná definice

Vstup: trojice. Vrátí slovník s klíči `id`, `logger` a `message_prefix` (bez `reason`). Ve zdroji je definovaný až za případem, který ho volá; volá se za běhu testu. Podle výskytu jména ve zdroji ho používá 1 z 12 případů modulu (č. 10).

## Modul 3: `test_logging_file_handler_2026_08_25.py`

**Zdroj:** `backend/tests/test_logging_file_handler_2026_08_25.py`

Serverový modul (25. 8. 2026, OPS vlna 0, krok 7) hlídá druhý handler logu do adresáře s rotací (podle docstringu `/app/logs`, bind-mount na hostitele), aby log přežil nové vytvoření kontejneru. Docstring zdůrazňuje dvě věci: nezapisovatelný adresář nesmí shodit logování a selhání se musí ozvat. Případy volají [`_add_file_handler`](../backend/logovani-a-redakce.md#symbol-64c4bd8ad64d7fe9) nad izolovaným loggerem z fixture [`root`](#symbol-77b046d6c394ea8c) s formátem `%(message)s`; fixture [`ciste_prostredi`](#symbol-98f546751ddd161c) s `autouse=True` předtím odstraní čtyři proměnné prostředí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-684bb5734eac7a54"></a>
#### 1. Soubor logu se založí a zapisuje

**ID:** `SYMBOL-684bb5734eac7a54` · **Funkce:** `55–63` · **Původní název:** `test_soubor_se_zalozi_a_zapisuje`

**Příprava:** `LOG_DIR` ukazuje do `logs` v `tmp_path`; po přidání handleru se zaloguje chyba `noční hypo alarm`.

**Požadovaný assert contract:** Soubor `glucobite.log` v tomto adresáři existuje a obsahuje `noční hypo alarm`.

**Meze:** Výchozí adresář bez `LOG_DIR` se nezkouší; text zprávy je jen ukázka. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-b55686657ac3d3df"></a>
#### 2. Rotace je zapnutá, aby log nezaplnil disk

**ID:** `SYMBOL-b55686657ac3d3df` · **Funkce:** `66–76` · **Původní název:** `test_rotace_je_zapnuta_aby_log_nezaplnil_disk`

**Příprava:** `LOG_DIR` do `tmp_path`, `LOG_FILE_MAX_BYTES` je `2048` a `LOG_FILE_BACKUP_COUNT` je `2`.

**Požadovaný assert contract:** První handler loggeru je `RotatingFileHandler` s `maxBytes` 2048 a `backupCount` 2.

**Meze:** Samotná rotace se nespouští; výchozí hodnoty bez proměnných se zde nekontrolují. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-3a0d820ffcfc21b9"></a>
#### 3. Nesmyslná hodnota v prostředí neshodí start

**ID:** `SYMBOL-3a0d820ffcfc21b9` · **Funkce:** `79–87` · **Původní název:** `test_nesmyslna_hodnota_v_env_neshodi_start`

**Příprava:** `LOG_DIR` do `tmp_path`, `LOG_FILE_MAX_BYTES` je `hodne`.

**Požadovaný assert contract:** Logger má aspoň jeden handler a první má `maxBytes` 50 × 1024 × 1024 (50 MiB).

**Meze:** Docstring: překlep v `.env` nesmí shodit backend a použije se výchozí hodnota. Zkouší se jen `LOG_FILE_MAX_BYTES`; nesmyslný počet záloh ne. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-4929aa1b6b2d7cc6"></a>
#### 4. Nezapisovatelný adresář neshodí logování

**ID:** `SYMBOL-4929aa1b6b2d7cc6` · **Funkce:** `90–106` · **Původní název:** `test_nezapisovatelny_adresar_NESHODI_logovani`

**Příprava:** Na místě `logs` v `tmp_path` se vytvoří soubor, takže vytvoření adresáře selže; `LOG_DIR` ukazuje na něj. Přidání handleru proběhne pod `caplog` na úrovni ERROR.

**Požadovaný assert contract:** Volání nevyhodí výjimku (vyhozená výjimka by případ ukončila chybou); logger nemá žádný handler; aspoň jeden zachycený záznam obsahuje `logging.file_handler_failed`.

**Meze:** Skutečná práva bind-mountu se nesimulují; překážkou je soubor místo adresáře. Že backend dál loguje na stdout (docstring), tento případ nekontroluje. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

<a id="symbol-799e34803264d50c"></a>
#### 5. Vypnutí přes prostředí nic nezaloží

**ID:** `SYMBOL-799e34803264d50c` · **Funkce:** `109–116` · **Původní název:** `test_vypnuti_pres_env_nic_nezalozi`

**Příprava:** `LOG_DIR` do `tmp_path`, `LOG_TO_FILE` je `false`.

**Požadovaný assert contract:** Logger nemá žádný handler a soubor `glucobite.log` nevznikl.

**Meze:** Zkouší jen hodnotu `false`. Vazba: bez CALC karty (případ kontroluje provozní logování, filtr výjimek nebo skript, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-logging-file-handler-2026-08-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_logging_file_handler_2026_08_25.py` · **Umístění:** `1–116` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje, proč log uvnitř kontejneru nestačil (25. 8. 2026 vrátil `docker compose logs --since 72h` jen 7 řádků), a jmenuje dvě hlídané věci. Importuje `logging`, `RotatingFileHandler`, `pytest` a `_add_file_handler` z `utils.logging`. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-98f546751ddd161c"></a>
#### `ciste_prostredi`

**ID:** `SYMBOL-98f546751ddd161c` · **Umístění:** `33–41` · **Role:** pomocná definice

Fixture s `autouse=True` (rozsah funkce). Přes `monkeypatch` odstraní proměnné `LOG_TO_FILE`, `LOG_DIR`, `LOG_FILE_MAX_BYTES` a `LOG_FILE_BACKUP_COUNT`, pokud existují. Docstring: při psaní testů spadly tři případy kvůli zděděné proměnné `LOG_TO_FILE=false`. Jménem ji žádný případ nežádá; použije se automaticky u všech pěti.

<a id="symbol-77b046d6c394ea8c"></a>
#### `root`

**ID:** `SYMBOL-77b046d6c394ea8c` · **Umístění:** `45–52` · **Role:** pomocná definice

Fixture (rozsah funkce, parametr `request`). Vytvoří izolovaný logger se jménem z předpony `gb-test-` a jména testu a vyprázdní jeho handlery; po testu handlery zavře a znovu vyprázdní. Jménem ji žádá všech 5 případů modulu.

## Modul 4: `test_m0_data_audit.py`

**Zdroj:** `backend/tests/test_m0_data_audit.py`

Výzkumný modul (docstring: deterministické kontroly M0 audit reportu nezávislé na DB) testuje skript `scripts/m0_data_audit.py` (obecný M0 datový audit): `build_audit`, `render_markdown`, `_parse_datetime` a `_write_outputs`. Syntetický vstup `AuditInput` skládá helper [`_synthetic_input`](#symbol-cdcba30020aadd22) z měření [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24). Fixture [`setup_schema`](#symbol-27c18eca179cde49) nahrazuje stejnojmennou fixture sady. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-d74f32a90f514fdf"></a>
#### 1. Audit počítá efektivní okna a nezávislou hypo epizodu

**ID:** `SYMBOL-d74f32a90f514fdf` · **Funkce:** `55–66` · **Původní název:** `test_audit_counts_effective_windows_and_independent_hypo_episode`

**Příprava:** `build_audit` nad [`_synthetic_input`](#symbol-cdcba30020aadd22) (576 pětiminutových měření za 2 dny, z toho 4 po sobě jdoucí s 3,5 mmol/l, a 4 řádky k vyřazení).

**Požadovaný assert contract:** `filtering.raw_rows` je 580 a `eligible_rows` 576, `hard_exclusion_invariant.passed` je pravdivé; `effective_size.valid_t30_labels` je 570 a `independent_windows_60m` 48; `hypoglycemia.l1_count` je 1 a `l2_count` 0; `contract_decisions.all_decisions_have_reason` je pravdivé; `gate.m1_a1_prediction` je `NO-GO`.

**Meze:** Čísla platí pro tento syntetický vstup; proč je štítků t+30 právě 570 a oken 48, test neodvozuje. `NO-GO` je hodnota brány auditu pro tato malá data, ne hodnocení modelu. Vazba: [CALC-MODEL-A-KONTRAKT](../../medicina/model-a.md).

<a id="symbol-609b9e7603c35214"></a>
#### 2. Audit je pro nezměněný snímek deterministický

**ID:** `SYMBOL-609b9e7603c35214` · **Funkce:** `69–80` · **Původní název:** `test_audit_is_byte_deterministic_for_an_unchanged_snapshot`

**Příprava:** Dvakrát `build_audit` nad stejným vstupem; pak `render_markdown` nad prvním výsledkem.

**Požadovaný assert contract:** Oba výsledky serializované jako JSON se seřazenými klíči jsou shodné; `metadata.dataset_fingerprint` začíná `sha256:`; Markdown obsahuje `M278`, `CGM(t+30)` a `NO-GO`.

**Meze:** Porovnává se text JSON, ne bajty zapsaného souboru (ty kontroluje případ 6). Co znamená `M278`, test neuvádí. Vazba: bez CALC karty (M0 datový audit vlastní CALC kartu nemá; výstupy popisuje obecný M0 datový audit).

<a id="symbol-da2b81528624cfc4"></a>
#### 3. Čas z PostgreSQL COPY s krátkým posunem se načte

**ID:** `SYMBOL-da2b81528624cfc4` · **Funkce:** `83–86` · **Původní název:** `test_parse_datetime_accepts_postgres_copy_short_utc_offset`

**Příprava:** `_parse_datetime` dostane `2026-07-16 09:26:37+00`.

**Požadovaný assert contract:** Výsledek je 16. 7. 2026 9:26:37 UTC s časovou zónou.

**Meze:** Zkouší jen jeden tvar. Vazba: bez CALC karty (M0 datový audit vlastní CALC kartu nemá; výstupy popisuje obecný M0 datový audit).

<a id="symbol-724509007cb2fdeb"></a>
#### 4. Proměnlivý počet desetinných míst sekund se doplní

**ID:** `SYMBOL-724509007cb2fdeb` · **Funkce:** `89–92` · **Původní název:** `test_parse_datetime_pads_variable_postgres_fractional_seconds`

**Příprava:** `_parse_datetime` dostane `2026-07-16 09:26:37.61044+00` (pět číslic zlomku).

**Požadovaný assert contract:** Výsledek má 610440 mikrosekund, UTC.

**Meze:** Zkouší jen pět číslic. Vazba: bez CALC karty (M0 datový audit vlastní CALC kartu nemá; výstupy popisuje obecný M0 datový audit).

<a id="symbol-1476d1bc0fce1c9e"></a>
#### 5. Standardní i kompaktní posun se převede na UTC

**ID:** `SYMBOL-1476d1bc0fce1c9e` · **Funkce:** `95–99` · **Původní název:** `test_parse_datetime_accepts_standard_and_compact_offsets`

**Příprava:** `_parse_datetime` dostane `2026-07-16T09:26:37.1+02:00` a `2026-07-16T09:26:37.100+0200`.

**Požadovaný assert contract:** Oba dají 16. 7. 2026 7:26:37 a 100000 mikrosekund UTC.

**Meze:** Zkouší jen posun +2 h. Vazba: bez CALC karty (M0 datový audit vlastní CALC kartu nemá; výstupy popisuje obecný M0 datový audit).

<a id="symbol-a0d10b5bbf367407"></a>
#### 6. Výstupní soubory mají konce řádků LF nezávisle na platformě

**ID:** `SYMBOL-a0d10b5bbf367407` · **Funkce:** `102–112` · **Původní název:** `test_output_bytes_are_platform_independent_lf`

**Příprava:** Audit nad [`_synthetic_input`](#symbol-cdcba30020aadd22) se zapíše `_write_outputs` do dočasného adresáře jako `report.json` a `report.md`.

**Požadovaný assert contract:** Ani jeden soubor neobsahuje `\r\n` a oba končí `\n`.

**Meze:** Jiný operační systém se nesimuluje; jiný obsah souborů se nekontroluje. Vazba: bez CALC karty (M0 datový audit vlastní CALC kartu nemá; výstupy popisuje obecný M0 datový audit).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-m0-data-audit"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_m0_data_audit.py` · **Umístění:** `1–112` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: deterministické kontroly M0 audit reportu nezávislé na DB. Importuje `json`, `Path`, `tempfile`, `pytest`, pět definic ze `scripts.m0_data_audit` a `RawCgmReading`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-27c18eca179cde49"></a>
#### `setup_schema`

**ID:** `SYMBOL-27c18eca179cde49` · **Umístění:** `24–25` · **Role:** pomocná definice

Fixture s rozsahem `session`, bez `autouse` v dekorátoru a bez docstringu; jen provede `yield`. Přepisuje stejnojmennou fixture z `backend/tests/conftest.py`, která se zde nečetla. Jménem ji žádný případ nežádá.

<a id="symbol-cdcba30020aadd22"></a>
#### `_synthetic_input`

**ID:** `SYMBOL-cdcba30020aadd22` · **Umístění:** `28–52` · **Role:** pomocná definice

Bez vstupu. Vrátí `AuditInput` pro uživatele 1 v pásmu `Europe/Prague` s 576 měřeními [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24) po 5 minutách od 1. 1. 2026 UTC (zdroj `libre_api`, pseudonymní senzor, dostupnost 30 s po měření); měření s indexem 60 až 63 mají 3,5 mmol/l, ostatní 6,0. Přidá 4 řádky: smazaný, ruční, ze zdroje `mock` a kalibrační. Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 1, 2, 6).

## Modul 5: `test_m3_calibration.py`

**Zdroj:** `backend/tests/test_m3_calibration.py`

Výzkumný modul (docstring: čisté testy kalibrace M3 bez databáze a veřejných dat) testuje `services/m3_calibration.py` ([kalibrace modelu A](../backend/model-a-kalibrace.md)). Predikce [`QuantilePrediction`](../backend/model-a-kalibrace.md#symbol-b245d1ae139373d4) skládá helper [`_prediction`](#symbol-91b3579eab6f3f4d) ze vzorku [`_sample`](#symbol-8953cb9812503d78) ([`CgmSample`](../backend/model-a-vyzkum.md#symbol-2f2e8af4293be679) s kotvou a štítkem [`ContractReading`](../backend/model-a.md#symbol-2c00dfbdad570af2)). Fixture [`setup_schema`](#symbol-6d28d1bf071f9594) nahrazuje stejnojmennou fixture sady. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-f4095f3314a20424"></a>
#### 1. Výběr kalibračních osob je deterministický a jde o vlastní podmnožinu

**ID:** `SYMBOL-f4095f3314a20424` · **Funkce:** `56–61` · **Původní název:** `test_inner_calibration_subject_selection_is_deterministic_and_disjoint`

**Příprava:** 16 osob `subject-0` až `subject-15`; [`select_calibration_subjects`](../backend/model-a-kalibrace.md#symbol-68852772d88a0c1a) s `fold_id` `fold-1` pro seznam a pro obrácené pořadí.

**Požadovaný assert contract:** Oba výběry se rovnají a množina výběru je vlastní podmnožinou osob.

**Meze:** Oddělení kalibračních osob od ostatních plyne jen z toho, že jde o vlastní podmnožinu; velikost výběru se nekontroluje. Vazba: [CALC-MODEL-A-CALIBRATION](../../medicina/model-a-kalibrace.md).

<a id="symbol-1d4c97976c189e33"></a>
#### 2. Konformní pořadová statistika je konzervativní

**ID:** `SYMBOL-1d4c97976c189e33` · **Funkce:** `64–65` · **Původní název:** `test_conformal_order_statistic_is_conservative`

**Příprava:** Skóre jsou osm nul, 2,0 a 3,0; nominální hodnota 0,80.

**Požadovaný assert contract:** [`conformal_quantile`](../backend/model-a-kalibrace.md#symbol-4bb4ab58d01e7611) vrátí 3,0.

**Meze:** Jediný příklad; obecnou konzervativnost test nedokládá. Vazba: [CALC-MODEL-A-CALIBRATION](../../medicina/model-a-kalibrace.md).

<a id="symbol-92026a08894ef307"></a>
#### 3. Kalibrace nepoužije štítek před jeho cílovým časem

**ID:** `SYMBOL-92026a08894ef307` · **Funkce:** `68–78` · **Původní název:** `test_calibration_never_uses_label_before_target_time`

**Příprava:** 120 kalibračních predikcí s pozorováním 9,0 a z nich [`base_conformal_offsets`](../backend/model-a-kalibrace.md#symbol-49638b6a272dd2c0). Dvě nové predikce (index 1000 a 1001, pozorování 20,0, o 5 minut od sebe) ve stejné skupině `p`; [`calibrate_predictions`](../backend/model-a-kalibrace.md#symbol-5b505a9fb292e7be) s `adaptive=True`.

**Požadovaný assert contract:** U obou řádků se adaptivní meze rovnají pevným.

**Meze:** Druhá predikce je jen 5 minut po první, takže štítek první (cíl za 30 minut) v jejím rozhodovacím čase ještě není známý. Situaci, kdy štítek už dostupný je, test nezkouší. Vazba: [CALC-MODEL-A-CALIBRATION](../../medicina/model-a-kalibrace.md).

<a id="symbol-0ea54bd2ac754f24"></a>
#### 4. Kontrola nekřížení přijme seřazené kvantily

**ID:** `SYMBOL-0ea54bd2ac754f24` · **Funkce:** `81–82` · **Původní název:** `test_non_crossing_checker_accepts_ordered_quantiles`

**Příprava:** Jedna predikce z [`_prediction`](#symbol-91b3579eab6f3f4d) s kvantily 4,0 až 8,0.

**Požadovaný assert contract:** [`non_crossing_violations`](../backend/model-a-kalibrace.md#symbol-0ef69c71644ed438) vrátí 0.

**Meze:** Křížené kvantily se nezkoušejí. Vazba: [CALC-MODEL-A-CALIBRATION](../../medicina/model-a-kalibrace.md).

<a id="symbol-1c684b4928e3db8c"></a>
#### 5. Profil hybrid dává při servírování stejné meze a vnořené intervaly

**ID:** `SYMBOL-1c684b4928e3db8c` · **Funkce:** `85–118` · **Původní název:** `test_hybrid_profile_is_serving_equivalent_and_nested`

**Příprava:** 20 predikcí s pozorováním 3,0 až 3,95, kotvou 4,8 mmol/l a sklonem −0,08 mmol/l/min; [`fit_recalibration_profile`](../backend/model-a-kalibrace.md#symbol-ec4b75f53f9226a4) metodou `asymmetric_falling_low_hybrid` s `minimum_band_scores=1`; [`calibrate_with_profile`](../backend/model-a-kalibrace.md#symbol-89f18cd66a65a344) s jednou skupinou `subject`, bez adaptace.

**Požadovaný assert contract:** [`fixed_bounds_from_recalibration_profile`](../backend/model-a-kalibrace.md#symbol-ccf33963bf80c5fb) pro první predikci (její kvantily, kotva a sklon) vrátí stejné meze jako kalibrovaný první řádek a [`interval_nesting_violations`](../backend/model-a-kalibrace.md#symbol-a8dc3cc41814dba5) vrátí 0.

**Meze:** Shoda se kontroluje jen pro první řádek a jen pro metodu hybrid. Vazba: [CALC-MODEL-A-CALIBRATION](../../medicina/model-a-kalibrace.md).

<a id="symbol-76435fdd924a884e"></a>
#### 6. Generalizační ocas mění jen dolní přidělení 90% intervalu

**ID:** `SYMBOL-76435fdd924a884e` · **Funkce:** `121–152` · **Původní název:** `test_generalization_tail_changes_only_90pct_lower_allocation`

**Příprava:** 150 predikcí s pozorováním 3,0 až 4,49, kotvou 4,8 a sklonem −0,08; profily metodou `asymmetric_falling_low_hybrid` a `asymmetric_falling_low_tail050`.

**Požadovaný assert contract:** Konzervativní profil má verzi `m3-hypo-generalization-v1`; v pásmu `falling_low` (nominální) má pro 50 % a 80 % stejné hodnoty jako hybrid; pro 90 % je dolní nepokrytí přibližně 0,005 a horní 0,095 (`pytest.approx`).

**Meze:** Hodnoty hybridu pro 90 % se nečtou, takže změnu oproti hybridu test výslovně nesrovnává; jiná pásma než `falling_low` se nekontrolují. Vazba: [CALC-MODEL-A-CALIBRATION](../../medicina/model-a-kalibrace.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-m3-calibration"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_m3_calibration.py` · **Umístění:** `1–152` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čisté testy kalibrace M3 bez databáze a veřejných dat. Importuje `replace`, `pytest`, `CgmSample`, `ContractReading` a deset definic ze `services.m3_calibration`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-6d28d1bf071f9594"></a>
#### `setup_schema`

**ID:** `SYMBOL-6d28d1bf071f9594` · **Umístění:** `28–29` · **Role:** pomocná definice

Fixture s rozsahem `session`, bez `autouse` v dekorátoru a bez docstringu; jen provede `yield`. Přepisuje stejnojmennou fixture z `backend/tests/conftest.py`, která se zde nečetla. Jménem ji žádný případ nežádá.

<a id="symbol-8953cb9812503d78"></a>
#### `_sample`

**ID:** `SYMBOL-8953cb9812503d78` · **Umístění:** `32–46` · **Role:** pomocná definice

Vstupy: index a pozorovaná hodnota (výchozí 6,0). Vrátí [`CgmSample`](../backend/model-a-vyzkum.md#symbol-2f2e8af4293be679) s rozhodnutím 1. 1. 2026 UTC plus 5 minut × index, cílem o 30 minut později, kotvou 6,0 mmol/l a štítkem s pozorovanou hodnotou (oba [`ContractReading`](../backend/model-a.md#symbol-2c00dfbdad570af2) ze zdroje `dexcom`, dostupné v čase měření), historií jen z kotvy a sklonem 0. Podle výskytu jména ve zdroji ho žádný ze 6 případů modulu nevolá přímo; používá ho helper [`_prediction`](#symbol-91b3579eab6f3f4d).

<a id="symbol-91b3579eab6f3f4d"></a>
#### `_prediction`

**ID:** `SYMBOL-91b3579eab6f3f4d` · **Umístění:** `49–53` · **Role:** pomocná definice

Vstupy: index a pozorovaná hodnota. Vrátí [`QuantilePrediction`](../backend/model-a-kalibrace.md#symbol-b245d1ae139373d4) nad [`_sample`](#symbol-8953cb9812503d78) s kvantily 0,05 → 4,0; 0,10 → 4,5; 0,25 → 5,0; 0,50 → 6,0; 0,75 → 7,0; 0,90 → 7,5; 0,95 → 8,0. Podle výskytu jména ve zdroji ho používají 4 ze 6 případů modulu (č. 3, 4, 5, 6).

## Modul 6: `test_metabonet_external.py`

**Zdroj:** `backend/tests/test_metabonet_external.py`

Výzkumný modul bez docstringu testuje pravidla externích dat MetaboNet v `services/metabonet_external.py` ([MetaboNet](../backend/metabonet.md)) a bránu slučování [`_refresh_dataset_gate`](../provoz/m3-metabonet-screening-confirmatory-merge.md#symbol-b9019416c15368c1) ze `scripts/m3_metabonet_merge.py`. Syntetický veřejný dataset [`PublicDataset`](../backend/model-a-data.md#symbol-8dc7278352b86c8c) skládá [`_dataset`](#symbol-e98193b6d34f1c14), vstup brány [`_merge_gate_result`](#symbol-2680f3833fb9c514). Fixture [`setup_schema`](#symbol-9ad7bf32a562cb04) podle svého docstringu nahrazuje fixture celé sady pro PostgreSQL. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Jeden případ je parametrizovaný (4 instance).

### Dohledatelné test cases

<a id="symbol-548d83358c5fc0a0"></a>
#### 1. Politika studií tvrdě vylučuje známý únik a DUA

**ID:** `SYMBOL-548d83358c5fc0a0` · **Funkce:** `55–59` · **Původní název:** `test_study_policy_hard_excludes_known_leakage_and_dua`

**Příprava:** [`policy_for`](../backend/metabonet.md#symbol-2a0eecce073554a9) pro čtyři studie.

**Požadovaný assert contract:** `DCLP3` má `eligible_external` pravdivé; `AZT1D` má roli `excluded_training_leakage`, `HUPA-UCM` `excluded_proxy_leakage` a `OhioT1DM` `excluded_dua_not_authorized`.

**Meze:** Jiné studie a jejich role se nekontrolují. Vazba: bez CALC karty (pravidla externích dat vlastní CALC kartu nemají; výklad je v [externích výzkumných datech](../../vyvoj/externi-vyzkumna-data.md)).

<a id="symbol-85f05dae02e24757"></a>
#### 2. Výběr osob je deterministický a bez výsledků

**ID:** `SYMBOL-85f05dae02e24757` · **Funkce:** `62–75` · **Původní název:** `test_subject_selection_is_deterministic_and_outcome_free`

**Příprava:** Inventář s otiskem souboru a studií `DCLP3` s testovacími ID `5`, `1`, `3`, `2`, `4`; [`select_subject_ids`](../backend/metabonet.md#symbol-8cbce6cf19149c73) s maximem 3, dvakrát.

**Požadovaný assert contract:** Oba výběry se rovnají, mají 3 prvky a jsou podmnožinou ID 1 až 5.

**Meze:** Inventář žádné výsledky nemá, takže nezávislost na výsledcích (název) test přímo nekontroluje; kontroluje jen opakovatelnost při stejném vstupu. Vazba: bez CALC karty (pravidla externích dat vlastní CALC kartu nemají; výklad je v [externích výzkumných datech](../../vyvoj/externi-vyzkumna-data.md)).

<a id="symbol-f5e3935c8e920622"></a>
#### 3. Výběr osob odmítne vyloučenou studii

**ID:** `SYMBOL-f5e3935c8e920622` · **Funkce:** `78–84` · **Původní název:** `test_subject_selection_refuses_excluded_study`

**Příprava:** Inventář se studií `AZT1D`; výběr s maximem 1.

**Požadovaný assert contract:** [`select_subject_ids`](../backend/metabonet.md#symbol-8cbce6cf19149c73) vyhodí `ValueError` se zprávou obsahující `not eligible`.

**Meze:** Zkouší jen jednu vyloučenou studii. Vazba: bez CALC karty (pravidla externích dat vlastní CALC kartu nemají; výklad je v [externích výzkumných datech](../../vyvoj/externi-vyzkumna-data.md)).

<a id="symbol-56f18eb9513b1dec"></a>
#### 4. Zařízení se mapuje na rodinu zdroje

**ID:** `SYMBOL-56f18eb9513b1dec` · **Funkce:** `96–97` · **Dekorátor:** ř. 87–95 · **Původní název:** `test_device_source_family_mapping`

**Příprava:** Parametrizace `device, expected` se 4 instancemi.

**Požadovaný assert contract:** [`_source_for_device`](../backend/metabonet.md#symbol-98992711d11f3352) vrátí `dexcom_public_metabonet` pro `Dexcom G6`, `libre_public_metabonet` pro `Abbott Libre`, `guardian_public_metabonet` pro `Medtronic Guardian 4` a `cgm_public_metabonet` pro `None`.

**Meze:** Jiné názvy zařízení a velikost písmen se nezkoušejí. Vazba: bez CALC karty (pravidla externích dat vlastní CALC kartu nemají; výklad je v [externích výzkumných datech](../../vyvoj/externi-vyzkumna-data.md)).

<a id="symbol-5105bf458b365253"></a>
#### 5. Otisk dne najde kopii přesunutou mezi studiemi

**ID:** `SYMBOL-5105bf458b365253` · **Funkce:** `100–115` · **Původní název:** `test_exact_day_fingerprint_detects_shifted_cross_study_copy`

**Příprava:** Dva datasety z [`_dataset`](#symbol-e98193b6d34f1c14) se shodnými hodnotami (120 měření): `metabonet-dclp3` s osobou `11` od 1. 1. 2020 a `metabonet-loop` s osobou `900` od 7. 5. 2022; [`exact_cross_study_day_duplicates`](../backend/metabonet.md#symbol-62b0bfd05ae454f5) s minimem 100 bodů.

**Požadovaný assert contract:** `checked_day_count` je 2 a `cross_study_exact_duplicate_day_count` 1.

**Meze:** Měření začínají o půlnoci a trvají 10 hodin, takže každý dataset má jediný den. Že se odlišná data nenahlásí, případ nekontroluje. Vazba: bez CALC karty (pravidla externích dat vlastní CALC kartu nemají; výklad je v [externích výzkumných datech](../../vyvoj/externi-vyzkumna-data.md)).

<a id="symbol-89792fe21602ea4e"></a>
#### 6. Brána slučování odmítne screening pod minimem osob

**ID:** `SYMBOL-89792fe21602ea4e` · **Funkce:** `136–140` · **Původní název:** `test_merge_gate_rejects_exploratory_screen_below_subject_floor`

**Příprava:** [`_merge_gate_result`](#symbol-2680f3833fb9c514) se 2 osobami; [`_refresh_dataset_gate`](../provoz/m3-metabonet-screening-confirmatory-merge.md#symbol-b9019416c15368c1) výsledek upraví na místě.

**Požadovaný assert contract:** `subject_support_gate.passed` je `False` a `external_dataset_passed` `False`.

**Meze:** Minimum osob v kódu brány se zde nečetlo; test zkouší jen 2 a 8 osob (případ 7). Vazba: bez CALC karty (pravidla externích dat vlastní CALC kartu nemají; výklad je v [externích výzkumných datech](../../vyvoj/externi-vyzkumna-data.md)).

<a id="symbol-8f2bc454c4004519"></a>
#### 7. Brána přijme studii jen při splnění všech dílčích bran

**ID:** `SYMBOL-8f2bc454c4004519` · **Funkce:** `143–150` · **Původní název:** `test_merge_gate_accepts_supported_study_only_when_all_gates_pass`

**Příprava:** [`_merge_gate_result`](#symbol-2680f3833fb9c514) s 8 osobami; po prvním vyhodnocení se `secondary_90pct_reasonable` nastaví na `False` a brána se vyhodnotí znovu.

**Požadovaný assert contract:** Nejdřív je `external_dataset_passed` `True`, po změně `False`.

**Meze:** Ostatní dílčí brány se jednotlivě nevypínají. Vazba: bez CALC karty (pravidla externích dat vlastní CALC kartu nemají; výklad je v [externích výzkumných datech](../../vyvoj/externi-vyzkumna-data.md)).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-metabonet-external"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_metabonet_external.py` · **Umístění:** `1–150` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Modul nemá docstring. Importuje `pytest`, `_refresh_dataset_gate`, `RawCgmReading`, čtyři funkce ze `services.metabonet_external` a `PublicDataset` s `PublicSubject`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark` ani asynchronní případy; jeden případ je parametrizovaný (4 instance).

<a id="symbol-9ad7bf32a562cb04"></a>
#### `setup_schema`

**ID:** `SYMBOL-9ad7bf32a562cb04` · **Umístění:** `20–23` · **Role:** pomocná definice

Fixture s rozsahem `session`, bez `autouse` v dekorátoru; jen provede `yield`. Docstring: přepsání fixture celé sady pro PostgreSQL, protože modul je čistý. Přepisuje stejnojmennou fixture z `backend/tests/conftest.py`, která se zde nečetla. Jménem ji žádný případ nežádá.

<a id="symbol-e98193b6d34f1c14"></a>
#### `_dataset`

**ID:** `SYMBOL-e98193b6d34f1c14` · **Umístění:** `26–52` · **Role:** pomocná definice

Vstupy: ID datasetu, ID osoby a začátek. Vrátí [`PublicDataset`](../backend/model-a-data.md#symbol-8dc7278352b86c8c) verze `test` s jednou osobou [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) v pásmu `UTC` a 120 měřeními [`RawCgmReading`](../backend/model-a.md#symbol-2cfff8f9d54b8a24) po 5 minutách s hodnotami 5,0 + (index mod 13) / 10 mmol/l, dostupnými v čase měření, ze zdroje `dexcom_public_test`; licence a adresa zdroje jsou zástupné a otisk je 64 nul. Podle výskytu jména ve zdroji ho používá 1 ze 7 případů modulu (č. 5).

<a id="symbol-2680f3833fb9c514"></a>
#### `_merge_gate_result`

**ID:** `SYMBOL-2680f3833fb9c514` · **Umístění:** `118–133` · **Role:** pomocná definice

Vstup: počet osob. Vrátí slovník výsledku brány: vybrané i přispívající osoby rovné vstupu (komentář RS06: brána M3 počítá jen přispěvatele), `support_version` `evaluated-subjects-v2`, splněnou bodovou bránu, kalibrační bránu s 80 % splněným a 50 % i 90 % přiměřeným a nulová porušení nekřížení a vnoření. Podle výskytu jména ve zdroji ho používají 2 ze 7 případů modulu (č. 6, 7).

## Modul 7: `test_migrations.py`

**Zdroj:** `backend/tests/test_migrations.py`

Modul testů migrací Alembic: upgrade na head, downgrade na base a znovu upgrade. Docstring požaduje skutečný PostgreSQL, ne SQLite, a uvádí spuštění s proměnnou `TEST_DATABASE_URL` (ukázková adresa v docstringu se neopisuje). Na úrovni modulu se `TEST_DATABASE_URL` čte přes `os.getenv` s výchozí adresou testovací databáze; výchozí hodnota obsahuje přihlašovací údaje a neopisuje se (místo čtení konfigurace má vlastní kotvu). Z ní se odvozují adresy: synchronní bez `+asyncpg`, adresy vlastní databáze `glucobite_migtest` (`_SYNC_URL`, `_ASYNC_MIG_URL`) a servisní databáze `postgres` (`_ADMIN_URL`). Dlouhý komentář (17. 9. 2026) vysvětluje, proč soubor pracuje na vlastní databázi: dřívější `DROP SCHEMA public CASCADE` nad sdílenou `glucobite_test` čekal na zámek a po přerušení nechal databázi bez schématu. Engine dává [`_make_sync_engine`](#symbol-2980808511603621), konfiguraci Alembicu fixture [`alembic_cfg`](#symbol-c06262bd15f53707) a vlastní databázi fixture [`clean_migration_schema`](#symbol-0f426ba95312dd95). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí. Podle oddělovacího komentáře jsou synchronní záměrně, protože Alembic uvnitř volá `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-f7934400e7c55dc2"></a>
#### 1. Upgrade na head založí očekávané tabulky

**ID:** `SYMBOL-f7934400e7c55dc2` · **Funkce:** `165–191` · **Původní název:** `test_upgrade_head_creates_all_tables`

**Příprava:** Fixture [`alembic_cfg`](#symbol-c06262bd15f53707) a [`clean_migration_schema`](#symbol-0f426ba95312dd95) (nově založená `glucobite_migtest`); `command.upgrade` na `head`; tabulky se čtou přes `inspect` nad enginem z [`_make_sync_engine`](#symbol-2980808511603621).

**Požadovaný assert contract:** Množina tabulek obsahuje `users`, `refresh_tokens`, `meal_categories`, `meals`, `meal_aliases`, `meal_events` a `audit_logs` (7 tabulek).

**Meze:** Docstring mluví o všech 7 očekávaných tabulkách; tabulky z pozdějších migrací test nevyjmenovává. Výsledek závisí na dostupném PostgreSQL a na tom, kterou databázi Alembic skutečně použije (viz fixture [`clean_migration_schema`](#symbol-0f426ba95312dd95)). Vazba: bez CALC karty (případ kontroluje schéma databáze po migraci, ne výpočet).

<a id="symbol-668a469aae9841dd"></a>
#### 2. Downgrade na base odstraní tabulky aplikace

**ID:** `SYMBOL-668a469aae9841dd` · **Funkce:** `194–213` · **Původní název:** `test_downgrade_base_drops_all_tables`

**Příprava:** Upgrade na `head`, pak `command.downgrade` na `base`.

**Požadovaný assert contract:** Po odečtení `alembic_version` nezůstane žádná tabulka.

**Meze:** Fixture mají rozsah modulu, takže při běhu v pořadí souboru nese databáze stav z případu 1; případ ale nejdřív sám provede upgrade. Jiné objekty než tabulky se nekontrolují. Vazba: bez CALC karty (případ kontroluje schéma databáze po migraci, ne výpočet).

<a id="symbol-c6d15b85f1e09b39"></a>
#### 3. Upgrade po downgradu projde znovu

**ID:** `SYMBOL-c6d15b85f1e09b39` · **Funkce:** `216–233` · **Původní název:** `test_upgrade_after_downgrade_is_idempotent`

**Příprava:** Upgrade na `head`, downgrade na `base` a znovu upgrade na `head`.

**Požadovaný assert contract:** Žádný krok nevyhodí výjimku a mezi tabulkami jsou `users` a `meal_events`.

**Meze:** Kontrolují se jen dvě tabulky, ne úplnost schématu. Vazba: bez CALC karty (případ kontroluje schéma databáze po migraci, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-migrations"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_migrations.py` · **Umístění:** `1–233` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (anglicky) varuje před SQLite a popisuje spuštění lokálně a v CI s PostgreSQL 15 (nečteno). Importuje `os`, `pytest`, `command` a `Config` z Alembicu a `create_engine`, `inspect` a `text` ze SQLAlchemy. Konstanty `_ASYNC_URL`, `_BASE_SYNC_URL`, `_MIG_DB`, `_SYNC_URL`, `_ASYNC_MIG_URL` a `_ADMIN_URL` nemají vlastní identitu; čtení `TEST_DATABASE_URL` má vlastní kotvu jako místo čtení konfigurace. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-2980808511603621"></a>
#### `_make_sync_engine`

**ID:** `SYMBOL-2980808511603621` · **Umístění:** `72–79` · **Role:** pomocná definice

Bez vstupu. Pokud jde importovat `psycopg2`, vrátí synchronní engine nad `_SYNC_URL`; jinak vrátí engine nad stejnou adresou s dialektem `postgresql+psycopg2://`. Komentář u větve `ImportError` mluví o návratu k režimu DBAPI `asyncpg`, kód ale znovu použije `psycopg2`; platí kód. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-c06262bd15f53707"></a>
#### `alembic_cfg`

**ID:** `SYMBOL-c06262bd15f53707` · **Umístění:** `83–88` · **Role:** pomocná definice

Fixture s rozsahem `module` (parametr `tmp_path_factory` nepoužije). Načte `Config("alembic.ini")` relativně k pracovnímu adresáři (docstring: `backend/alembic.ini`) a nastaví `sqlalchemy.url` na `_SYNC_URL`, tedy na synchronní adresu vlastní databáze `glucobite_migtest`. Komentář u nastavení (ř. 86: „same DB as tests“) odpovídá stavu před 17. 9. 2026, kdy soubor podle ř. 33–34 pracoval nad sdílenou `glucobite_test` ostatních testů; dnes kód nastaví vlastní databázi (ř. 57–62), komentář je tedy zastaralý; platí kód. Podle komentáře ve fixture [`clean_migration_schema`](#symbol-0f426ba95312dd95) toto nastavení nemá účinek, protože `migrations/env.py` bere adresu ze `settings.database_url` přes [`get_url`](../backend/zivotni-cyklus.md#symbol-c078e04462615a44) (zde nečteno). Jménem ji žádají případy 1, 2 a 3, tedy celý modul.

<a id="symbol-0f426ba95312dd95"></a>
#### `clean_migration_schema`

**ID:** `SYMBOL-0f426ba95312dd95` · **Umístění:** `92–160` · **Role:** pomocná definice

Fixture s rozsahem `module` a `autouse=False`; generátor. Docstring: prázdná databáze jen pro tento soubor, sdílená `glucobite_test` se nedotkne. Před testy dočasně přepíše `settings.database_url` na `_ASYNC_MIG_URL` (při zamčeném modelu přes `object.__setattr__`), protože podle komentáře `env.py` bere adresu ze settings a potřebuje asynchronní ovladač. Přes servisní databázi v režimu AUTOCOMMIT ukončí cizí spojení na `glucobite_migtest`, databázi zahodí příkazem `DROP DATABASE IF EXISTS` a založí znovu. Po testech vrátí původní `database_url`, znovu ukončí spojení a databázi zahodí. Jménem ji žádají případy 1, 2 a 3, tedy celý modul.

### Místo čtení konfigurace

<a id="cfg-c8dae0c400699d77"></a>
#### Proměnná prostředí `TEST_DATABASE_URL`

**ID:** `CFG-c8dae0c400699d77` · **Čtení:** ř. 23–26 · **Role:** místo čtení konfigurace · **Vlastník:** [modul 7 jako celek](#pymodule-backend-tests-test-migrations)

Původní ID místa čtení konfigurace z inventáře přímých čtení (klíč `TEST_DATABASE_URL`, mechanismus `os.getenv`, ř. 23). Ve zdroji je to přiřazení konstanty `_ASYNC_URL` na úrovni modulu: volání `os.getenv` začíná na ř. 23, klíč je na ř. 24, výchozí hodnota na ř. 25 a volání končí na ř. 26. Výchozí hodnota je adresa asynchronní testovací databáze s přihlašovacími údaji; neopisuje se (v `SOURCE-FIRST.json` je jen SHA-256 a kontrola nepřítomnosti). Skutečná hodnota proměnné se při dokumentaci nezjišťovala. Z `_ASYNC_URL` se odvozují další adresy modulu (`_BASE_SYNC_URL`, `_SYNC_URL`, `_ASYNC_MIG_URL` a `_ADMIN_URL`). Nejde o funkci ani o samostatný test; volání neleží v žádné funkci, takže vlastníkem je modul jako registrační kořen.

## Modul 8: `test_model_a_m4_evaluation.py`

**Zdroj:** `backend/tests/test_model_a_m4_evaluation.py`

Výzkumný modul (docstring: testy hodnotitele postupu M4 modelu A jen pro čtení) testuje `services/model_a_m4_evaluation.py` ([hodnocení modelu A](../backend/model-a-hodnoceni.md)): [`build_evaluated_pairs`](../backend/model-a-hodnoceni.md#symbol-cc41fccde6b5493f), [`evaluate_shadow_rows`](../backend/model-a-hodnoceni.md#symbol-6c7c0a7440446219) a [`load_shadow_csv`](../backend/model-a-hodnoceni.md#symbol-b1cbee3ee0fb03ed). Syntetické shadow řádky [`ShadowEvaluationRow`](../backend/model-a-hodnoceni.md#symbol-58bccea48ab6761e) skládá [`_rows`](#symbol-4d6eb14565d087bf), popis schématu [`_schema`](#symbol-607166d8b505cb6c). Fixture [`setup_schema`](#symbol-4c7a62ac1cd1fe11) nahrazuje stejnojmennou fixture sady. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-1ed5f2f293706606"></a>
#### 1. Persistence bere exportované CGM při rozhodnutí, ne budoucí skutečnost

**ID:** `SYMBOL-1ed5f2f293706606` · **Funkce:** `66–72` · **Původní název:** `test_persistence_uses_exported_decision_cgm_not_future_actual`

**Příprava:** [`build_evaluated_pairs`](../backend/model-a-hodnoceni.md#symbol-cc41fccde6b5493f) nad [`_rows`](#symbol-4d6eb14565d087bf); vybere se pár s časem rozhodnutí řádku s indexem 12.

**Požadovaný assert contract:** Hodnota persistence se rovná `decision_cgm` tohoto řádku a liší se od `actual_cgm`.

**Meze:** Jeden pár; glykémie v datech roste lineárně, takže se `decision_cgm` a `actual_cgm` liší vždy. Vazba: [CALC-MODEL-A-M4](../../medicina/model-a-hodnoceni.md).

<a id="symbol-b049eaf1e0f20d44"></a>
#### 2. Budoucí cíl nezmění dřívější persistenci ani sklon

**ID:** `SYMBOL-b049eaf1e0f20d44` · **Funkce:** `75–91` · **Původní název:** `test_future_targets_do_not_change_an_earlier_persistence_or_slope`

**Příprava:** Páry se sestaví dvakrát: z původních řádků a po změně `actual_cgm` posledního řádku na 25,0.

**Požadovaný assert contract:** U předposledního řádku se persistence ani `decision_slope` nezmění.

**Meze:** Kontroluje jen předposlední řádek a změnu skutečnosti, ne změnu jiných polí budoucích řádků. Vazba: [CALC-MODEL-A-M4](../../medicina/model-a-hodnoceni.md).

<a id="symbol-e3f1895cabd509e7"></a>
#### 3. Hodnocení postupu je deterministické a nevydá předčasný verdikt

**ID:** `SYMBOL-e3f1895cabd509e7` · **Funkce:** `94–128` · **Původní název:** `test_progress_evaluation_is_deterministic_and_never_emits_early_verdict`

**Příprava:** [`evaluate_shadow_rows`](../backend/model-a-hodnoceni.md#symbol-6c7c0a7440446219) nad řádky a nad řádky v obráceném pořadí, se stavem vstupu `LOADED`, otiskem z předpony `sha256:` a 64 znaků `a`, schématem z [`_schema`](#symbol-607166d8b505cb6c) a 200 replikacemi bootstrapu.

**Požadovaný assert contract:** Oba výsledky jsou shodné; `m4_verdict` je `NOT_EVALUATED` a `progress_state` `COLLECTING`; počet párů model × persistence je kladný; pro 80 % je empirické pokrytí 100,0 % a nepokrytí 0,0 %; `persisted_row_invariant_pass` je pravdivé a `point_outside_interval_count` 0; `eligible_availability_pct` i `attempt_output_availability_pct` jsou 100,0.

**Meze:** Data jsou malá a bez chyb; proč stav postupu není jiný než `COLLECTING`, test neodvozuje. Vazba: [CALC-MODEL-A-M4](../../medicina/model-a-hodnoceni.md).

<a id="symbol-289d5906dd6d4822"></a>
#### 4. Provoz odděluje dostupnost způsobilých pokusů od výstupu plánovače

**ID:** `SYMBOL-289d5906dd6d4822` · **Funkce:** `131–170` · **Původní název:** `test_operations_separate_eligible_availability_from_scheduler_output`

**Příprava:** První řádek má stav `unavailable` s důvodem `required_cgm_lags_unavailable`, druhý `unavailable` s důvodem `shadow_rolled_back`; oba bez predikce a intervalu. Hodnocení bez bootstrapu.

**Požadovaný assert contract:** `eligible_attempt_count` a `eligible_available_count` jsou 46, `eligible_availability_pct` 100,0, `attempt_output_availability_pct` přibližně 95,8333, `contract_abstain_count` 1 a `shadow_rolled_back_count` 1.

**Meze:** Zkouší jen dva důvody nedostupnosti. Vazba: [CALC-MODEL-A-M4](../../medicina/model-a-hodnoceni.md).

<a id="symbol-dc375479cb7cc6e1"></a>
#### 5. Hodnocení nahlásí nesoudržnou uloženou trojici intervalu

**ID:** `SYMBOL-dc375479cb7cc6e1` · **Funkce:** `173–195` · **Původní název:** `test_progress_reports_incoherent_persisted_interval_tuple`

**Příprava:** U prvního řádku je dolní mez o 0,1 nad predikcí.

**Požadovaný assert contract:** `point_outside_interval_count` je 1, `persisted_row_invariant_pass` `False`, `schema_checks.persisted_interval_tuple_coherent` `False` a `schema_ready` `False`.

**Meze:** Zkouší jen jeden typ nesoudržnosti. Vazba: [CALC-MODEL-A-M4](../../medicina/model-a-hodnoceni.md).

<a id="symbol-ba887901a1d020aa"></a>
#### 6. Chybějící sloupce 90% intervalu nechají schéma nepřipravené

**ID:** `SYMBOL-ba887901a1d020aa` · **Funkce:** `198–210` · **Původní název:** `test_missing_90pct_columns_keep_schema_not_ready`

**Příprava:** Schéma z [`_schema`](#symbol-607166d8b505cb6c) s `has_90=False`; řádky 90% meze mají.

**Požadovaný assert contract:** `schema_checks.90pct_interval_logged` je `False`, `schema_ready` `False` a způsobilých řádků pro 90 % je víc než 0.

**Meze:** Test tak odděluje údaj schématu od obsahu řádků; jiné chybějící sloupce se nezkoušejí. Vazba: [CALC-MODEL-A-M4](../../medicina/model-a-hodnoceni.md).

<a id="symbol-4bc60c44f5c7d84a"></a>
#### 7. Načtení CSV přijme časy ve tvaru PostgreSQL COPY

**ID:** `SYMBOL-4bc60c44f5c7d84a` · **Funkce:** `213–234` · **Původní název:** `test_shadow_loader_accepts_postgres_copy_timestamp_shapes`

**Příprava:** Soubor `shadow.csv` v `tmp_path` s jedním řádkem bez sloupců 90% intervalu a s časy `2026-07-18 12:00:00.61044+00` a `2026-07-18 12:35:00.1+00`; [`load_shadow_csv`](../backend/model-a-hodnoceni.md#symbol-b1cbee3ee0fb03ed).

**Požadovaný assert contract:** Načte se 1 řádek; mikrosekundy času rozhodnutí jsou 610440 a času vyplnění skutečnosti 100000; otisk začíná `sha256:`; schéma hlásí `has_90pct_interval_columns` `False` a `has_decision_cgm_column` `True`.

**Meze:** Jeden řádek; chybné tvary se nezkoušejí. Vazba: [CALC-MODEL-A-M4](../../medicina/model-a-hodnoceni.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-a-m4-evaluation"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_a_m4_evaluation.py` · **Umístění:** `1–234` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: testy hodnotitele postupu M4 modelu A jen pro čtení. Importuje `pytest` a čtyři definice ze `services.model_a_m4_evaluation`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-4c7a62ac1cd1fe11"></a>
#### `setup_schema`

**ID:** `SYMBOL-4c7a62ac1cd1fe11` · **Umístění:** `19–20` · **Role:** pomocná definice

Fixture s rozsahem `session`, bez `autouse` v dekorátoru a bez docstringu; jen provede `yield`. Přepisuje stejnojmennou fixture z `backend/tests/conftest.py`, která se zde nečetla. Jménem ji žádný případ nežádá.

<a id="symbol-4d6eb14565d087bf"></a>
#### `_rows`

**ID:** `SYMBOL-4d6eb14565d087bf` · **Umístění:** `23–53` · **Role:** pomocná definice

Vstup: počet řádků (výchozí 48). Vrátí n-tici [`ShadowEvaluationRow`](../backend/model-a-hodnoceni.md#symbol-58bccea48ab6761e) po 5 minutách od 18. 7. 2026 UTC: uživatel `1`, model `shadow-model`, kontrakt `cgm-contract-v2`, zdroj `libre`, cíl 30 minut po rozhodnutí, glykémie rostoucí o 0,02 mmol/l za minutu od 5,0, predikce o 0,1 pod skutečností, interval ±0,5 a 90% interval ±0,8 kolem skutečnosti, stav `ok`, latence 20 ms plus index a vyplnění skutečnosti 5 minut po cíli. Podle výskytu jména ve zdroji ho používá 6 ze 7 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-607166d8b505cb6c"></a>
#### `_schema`

**ID:** `SYMBOL-607166d8b505cb6c` · **Umístění:** `56–63` · **Role:** pomocná definice

Vstupy: přepínače 90% intervalu a sloupce `decision_cgm` (oba výchozí `True`). Vrátí popis schématu s prázdným seznamem sloupců a 48 vstupními i deduplikovanými řádky. Podle výskytu jména ve zdroji ho používají 4 ze 7 případů modulu (č. 3, 4, 5, 6).

## Modul 9: `test_model_a_v2_wearable_ablation.py`

**Zdroj:** `backend/tests/test_model_a_v2_wearable_ablation.py`

Výzkumný modul bez docstringu testuje skript ablace nositelné elektroniky pro model A v2 `scripts/model_a_v2_wearable_ablation.py` ([model A s nositelnou elektronikou](../backend/model-a-wearable.md)). Fixture [`setup_schema`](#symbol-1064277fd32e4c90) má `autouse=True` a podle svého docstringu tyto deterministické numerické testy PostgreSQL nepotřebují. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-d1c9f40ce6fd03f3"></a>
#### 1. Připojení kontextu je přísně kauzální

**ID:** `SYMBOL-d1c9f40ce6fd03f3` · **Funkce:** `26–35` · **Původní název:** `test_context_join_is_strictly_causal`

**Příprava:** Rozhodnutí v časech 1000 a 1300 s; tep v časech 900, 999, 1001, 1299 a 1301 s s hodnotami 60, 70, 240, 80 a 250; [`_context_from_continuous`](../backend/model-a-wearable.md#symbol-04a26545f1b09d2c).

**Požadovaný assert contract:** `ctx_hr_mean` je `[65.0, 112.5]` a `ctx_hr_available` `[1.0, 1.0]`.

**Meze:** Z čísel plyne, že se pro rozhodnutí 1000 průměrují hodnoty z časů 900 a 999 a pro rozhodnutí 1300 z časů 900 až 1299, ne z pozdějších; délku okna test neuvádí. Vazba: bez CALC karty (výzkumná ablace nositelné elektroniky vlastní CALC kartu nemá; výklad je v [modelu A s nositelnou elektronikou](../../vyvoj/model-a-wearable.md)).

<a id="symbol-49f3766859845174"></a>
#### 2. Pětiminutový stavitel vzorků zachová chybějící kontext

**ID:** `SYMBOL-49f3766859845174` · **Funkce:** `38–57` · **Původní název:** `test_five_minute_sample_builder_keeps_missing_context`

**Příprava:** 16 měření po 300 s s glykémií lineárně od 5,0 do 8,0; numerické kontextové příznaky `CONTEXT_NUMERIC_FEATURES` jsou NaN a příznaky `CONTEXT_FLAGS` nuly; [`_build_subject_samples`](../backend/model-a-wearable.md#symbol-ae297b69516c9fff) pro zdroj `synthetic`, osobu `s1` a kadenci `five_minute`.

**Požadovaný assert contract:** Rámec není prázdný a má 4 řádky; `ctx_hr_mean` je celý NaN a `ctx_hr_available` celý 0; cílový čas je u každého řádku větší než čas rozhodnutí.

**Meze:** Proč vzniknou právě 4 vzorky, test neodvozuje; závisí na specifikaci kadence, která se zde nečetla. Vazba: bez CALC karty (výzkumná ablace nositelné elektroniky vlastní CALC kartu nemá; výklad je v [modelu A s nositelnou elektronikou](../../vyvoj/model-a-wearable.md)).

<a id="symbol-8a2ca1bea4e77aaa"></a>
#### 3. Vnější foldy mají oddělené osoby

**ID:** `SYMBOL-8a2ca1bea4e77aaa` · **Funkce:** `60–70` · **Původní název:** `test_outer_folds_are_subject_disjoint`

**Příprava:** [`_outer_folds`](../backend/model-a-wearable.md#symbol-a4ca8e7d5eb3ff84) pro zdroj `physiocgm` a osoby `s0` až `s9`.

**Požadovaný assert contract:** Foldů je 10; v každém jsou trénovací, kalibrační a validační osoby po dvou disjunktní; sjednocení validačních osob je všech 10 osob.

**Meze:** Zda každá osoba validuje právě jednou, test nekontroluje (jen sjednocení). Vazba: bez CALC karty (výzkumná ablace nositelné elektroniky vlastní CALC kartu nemá; výklad je v [modelu A s nositelnou elektronikou](../../vyvoj/model-a-wearable.md)).

<a id="symbol-8ad9e7aacc6197bb"></a>
#### 4. Hierarchický bootstrap je deterministický

**ID:** `SYMBOL-8ad9e7aacc6197bb` · **Funkce:** `73–86` · **Původní název:** `test_hierarchical_bootstrap_is_deterministic`

**Příprava:** Rámec se 2 osobami a 4 bloky; základní predikce je o 1,0 nad pozorováním, predikce s nositelnou elektronikou o 0,5; [`_hierarchical_bootstrap`](../backend/model-a-wearable.md#symbol-782007f74878d47b) se 100 replikacemi a klíčem semínka `test`, dvakrát.

**Požadovaný assert contract:** Oba výsledky se rovnají a 95% interval párového relativního zlepšení je `[50.0, 50.0]`.

**Meze:** Zlepšení je ve všech blocích stejné (50 %), takže interval je bodový; rozptyl bootstrapu se tím nezkouší. Vazba: bez CALC karty (výzkumná ablace nositelné elektroniky vlastní CALC kartu nemá; výklad je v [modelu A s nositelnou elektronikou](../../vyvoj/model-a-wearable.md)).

<a id="symbol-6f18eec42eb9901f"></a>
#### 5. Brána má předem dané tři výsledky

**ID:** `SYMBOL-6f18eec42eb9901f` · **Funkce:** `89–110` · **Původní název:** `test_gate_predeclares_all_three_outcomes`

**Příprava:** Vstup [`_gate`](../backend/model-a-wearable.md#symbol-a0f01b0760a6e8f2) má 95% interval relativního zlepšení u rychlé změny `[10.0, 20.0]` a celkový interval rozdílu MAE `[-0.02, 0.04]` mmol/l; pak se dolní mez zlepšení změní na −1,0; pak horní mez rozdílu MAE na 0,051.

**Požadovaný assert contract:** Verdikty jsou postupně `PASS`, `INCONCLUSIVE` a `FAIL`.

**Meze:** Hranice brány test neuvádí; čísla jsou po jednom příkladu. `PASS` je zde název verdiktu výzkumné brány, ne výsledek běhu testu. Vazba: bez CALC karty (výzkumná ablace nositelné elektroniky vlastní CALC kartu nemá; výklad je v [modelu A s nositelnou elektronikou](../../vyvoj/model-a-wearable.md)).

<a id="symbol-18212ed71d09d9ed"></a>
#### 6. Převod pro JSON rekurzivně převede skaláry numpy

**ID:** `SYMBOL-18212ed71d09d9ed` · **Funkce:** `113–115` · **Původní název:** `test_json_safe_converts_numpy_scalars_recursively`

**Příprava:** Slovník s `np.int64(7)` a seznamem s `np.float64(1.5)`.

**Požadovaný assert contract:** [`_json_safe`](../backend/model-a-wearable.md#symbol-e68171cd1cc42a1d) vrátí `{"count": 7, "values": [1.5]}`.

**Meze:** Porovnává se jen rovnost hodnot; skalár numpy se rovná stejnému číslu Pythonu, takže typ výsledku tato aserce nerozliší. Vazba: bez CALC karty (výzkumná ablace nositelné elektroniky vlastní CALC kartu nemá; výklad je v [modelu A s nositelnou elektronikou](../../vyvoj/model-a-wearable.md)).

<a id="symbol-20d3b1e880a5cb52"></a>
#### 7. Čtení kontextu RACIAL po částech zachová pořadí v osobě

**ID:** `SYMBOL-20d3b1e880a5cb52` · **Funkce:** `118–135` · **Původní název:** `test_racial_context_chunking_preserves_subject_order`

**Příprava:** Soubor `context.txt` v `tmp_path` se 4 řádky dvou osob (`a`, `b`) v promíchaném pořadí; `RACIAL_CONTEXT` se přes `monkeypatch` přesměruje na něj; [`_racial_context`](../backend/model-a-wearable.md#symbol-e59f8d2bb8f611c5) s velikostí části 2.

**Požadovaný assert contract:** Osoby jsou `a` a `b`; časy osoby `a` jsou `[60.0, 180.0]` a spánek `[0.0, 1.0]`; časy osoby `b` jsou `[60.0, 86520.0]`.

**Meze:** Z čísel plyne čas jako den od zařazení × 86 400 s plus čas dne; test to neformuluje. Teplota kůže, GSR a METs se nekontrolují. Vazba: bez CALC karty (výzkumná ablace nositelné elektroniky vlastní CALC kartu nemá; výklad je v [modelu A s nositelnou elektronikou](../../vyvoj/model-a-wearable.md)).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-a-v2-wearable-ablation"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_a_v2_wearable_ablation.py` · **Umístění:** `1–135` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Modul nemá docstring. Importuje `numpy`, `pandas`, `pytest`, skript `scripts.model_a_v2_wearable_ablation` jako `wearable` a z něj tři konstanty a šest funkcí. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-1064277fd32e4c90"></a>
#### `setup_schema`

**ID:** `SYMBOL-1064277fd32e4c90` · **Umístění:** `22–23` · **Role:** pomocná definice

Fixture s rozsahem `session` a `autouse=True`; tělo je jen docstring (tyto deterministické numerické testy nevyžadují PostgreSQL), funkce není generátor a vrací `None`. Přepisuje stejnojmennou fixture z `backend/tests/conftest.py`, která se zde nečetla. Jménem ji žádný případ nežádá.

## Modul 10: `test_model_b_data_contract.py`

**Zdroj:** `backend/tests/test_model_b_data_contract.py`

Výzkumný modul (docstring: čisté testy observačního kontraktu Model B M0 jen pro čtení) testuje [`evaluate_observed_episode`](../backend/model-bc-kontrakty.md#symbol-705eadf8b4db1a3d), [`causal_iob_at`](../backend/model-bc-kontrakty.md#symbol-62f323daa226d6cd) a [`independent_episode_block_count`](../backend/model-bc-kontrakty.md#symbol-e32ff4f2fb803266) ze `services/model_b_data_contract.py` ([kontrakty modelů B a C](../backend/model-bc-kontrakty.md)), dělení osob [`freeze_subject_split`](../backend/model-b-data.md#symbol-eb6593dd35926213) a [`_freeze_personal_split`](../backend/model-b-m0.md#symbol-c7406ad1f9e0310d) a načítání dat [`load_personal_model_b_export`](../backend/model-b-data.md#symbol-06a4a97d21d624e6) a [`_strict_azt1d_insulin_subject`](../backend/model-b-data.md#symbol-3f84d502c4e86fa7) ([data modelu B](../backend/model-b-data.md)). Syntetickou osobu [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) s CGM, inzulinem a pokrytím skládá [`_subject`](#symbol-e15c3e96551b4d9f), akci jídla [`ObservedMealAction`](../backend/model-bc-kontrakty.md#symbol-c206c7fd89ec1e55) [`_action`](#symbol-7416ac720cd3b970). Fixture [`setup_schema`](#symbol-bfbc4f6678422423) nahrazuje stejnojmennou fixture sady. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Případy jsou synchronní, bez `pytestmark` a bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-1c0a12329b753f73"></a>
#### 1. Kontrakt sestaví čistou observační epizodu s TIR

**ID:** `SYMBOL-1c0a12329b753f73` · **Funkce:** `113–134` · **Původní název:** `test_contract_builds_clean_observational_tir_episode`

**Příprava:** Osoba z [`_subject`](#symbol-e15c3e96551b4d9f) bez hypa; měření se seskupí podle relace přes [`CgmDataContract`](../backend/model-a.md#symbol-1d5d5df08f10f2f4); [`evaluate_observed_episode`](../backend/model-bc-kontrakty.md#symbol-705eadf8b4db1a3d) s akcí z [`_action`](#symbol-7416ac720cd3b970), jediným jídlem, kontraktem příznaků a měřeními po relacích.

**Požadovaný assert contract:** `MODEL_B_CONTRACT_VERSION` je `model-b-contract-v2-causal-reconstruction`; epizoda je způsobilá a čistá observační trojice s důvodem `clean_observational_triple`; TIR výsledku je 100,0 %; hypo L1 ani rychlá změna nejsou; kauzální IOB není `None`.

**Meze:** Hodnota IOB se nekontroluje, jen přítomnost. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-c0dda1a6ee7e655c"></a>
#### 2. Hypo je samostatný bezpečnostní výsledek, ne tvrzení o dávce

**ID:** `SYMBOL-c0dda1a6ee7e655c` · **Funkce:** `137–148` · **Původní název:** `test_hypo_is_separate_safety_outcome_not_a_dose_claim`

**Příprava:** Osoba z [`_subject`](#symbol-e15c3e96551b4d9f) s hypem (2,8 mmol/l v minutách 100 až 120 po jídle).

**Požadovaný assert contract:** Epizoda je způsobilá; hypo L1 i L2 jsou `True`; TIR je pod 100 %.

**Meze:** Název říká, že nejde o tvrzení o dávce; test kontroluje jen příznaky hypa a TIR, nic o dávce. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-fb8183bbe5b39776"></a>
#### 3. Později zjištěná předchozí dávka zablokuje kauzální IOB

**ID:** `SYMBOL-fb8183bbe5b39776` · **Funkce:** `151–160` · **Původní název:** `test_later_discovered_prior_dose_blocks_causal_iob_feature`

**Příprava:** Osoba z [`_subject`](#symbol-e15c3e96551b4d9f) s předchozí dávkou dostupnou až 10 minut po jídle.

**Požadovaný assert contract:** Epizoda není způsobilá s důvodem `causal_iob_stream_not_fully_covered`.

**Meze:** Bez rekonstrukce; rekonstrukci z času podání zkouší případ 5. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-9691fb212f811565"></a>
#### 4. Veřejný vstup kauzálního IOB používá stejná pravidla k času

**ID:** `SYMBOL-9691fb212f811565` · **Funkce:** `163–168` · **Původní název:** `test_public_causal_iob_entry_point_reuses_frozen_point_in_time_rules`

**Příprava:** Osoba z [`_subject`](#symbol-e15c3e96551b4d9f) a osoba s opožděnou dostupností předchozí dávky.

**Požadovaný assert contract:** [`causal_iob_at`](../backend/model-bc-kontrakty.md#symbol-62f323daa226d6cd) v čase jídla vrátí pro první osobu hodnotu (ne `None`) a pro druhou `None`.

**Meze:** Že jde o stejná zmrazená pravidla jako uvnitř epizody, test dokládá jen shodou výsledků s případy 1 a 3, ne porovnáním kódu. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-b76eb508fdde8ab1"></a>
#### 5. Rekonstrukce IOB z času podání zachrání pozdní zápis, ne mezeru v pokrytí

**ID:** `SYMBOL-b76eb508fdde8ab1` · **Funkce:** `171–197` · **Původní název:** `test_iob_delivery_time_reconstruction_rescues_backfill_but_not_coverage_gap`

**Příprava:** Osoba s opožděnou dostupností dávky; [`ModelBContractConfig`](../backend/model-bc-kontrakty.md#symbol-22a8956cff8d7fe5) s `reconstruct_iob_from_delivery_time=True`. Pak táž osoba s pokrytím inzulinu od 299 minut před jídlem místo 300.

**Požadovaný assert contract:** Epizoda je způsobilá, původ IOB je `ai_reconstructed` a příznaky rekonstrukce obsahují `iob_delivery_time`; pro osobu s kratším pokrytím vrátí [`causal_iob_at`](../backend/model-bc-kontrakty.md#symbol-62f323daa226d6cd) se stejnou konfigurací `None`.

**Meze:** Mezera v pokrytí je jen 1 minuta na začátku; potřebnou délku okna test neuvádí. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-ed10ea55bf5c3200"></a>
#### 6. Rekonstrukce CGM bere jen fyzickou minulost a označí původ

**ID:** `SYMBOL-ed10ea55bf5c3200` · **Funkce:** `200–267` · **Původní název:** `test_cgm_reconstruction_uses_only_physical_past_and_marks_provenance`

**Příprava:** Osoba s měřeními Libre po 15 minutách od −52 do 248 minut kolem jídla, všemi dostupnými až 8 h po jídle, a s jednou budoucí hodnotou 30,0 mmol/l minutu po jídle; jedna předchozí dávka. Vyhodnocení přísně a s rekonstrukcí CGM z minulosti a okna výsledku.

**Požadovaný assert contract:** Přísné vyhodnocení není způsobilé s důvodem `no_fresh_available_candidate`; rekonstruované má původ CGM příznaku `ai_reconstructed`, příznak `cgm_past_only` a CGM v čase rozhodnutí 6,0 mmol/l.

**Meze:** Že budoucí hodnota 30,0 do příznaku nevstoupila, dokládá jen výsledná hodnota 6,0 (komentář ř. 214–215). Způsobilost rekonstruované epizody se nekontroluje. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-02dfad6f2b8cb196"></a>
#### 7. Rekonstrukce z minulosti se zdrží přes skutečnou mezeru

**ID:** `SYMBOL-02dfad6f2b8cb196` · **Funkce:** `270–294` · **Původní název:** `test_past_only_cgm_reconstruction_abstains_across_real_gap`

**Příprava:** Z osoby z [`_subject`](#symbol-e15c3e96551b4d9f) se odstraní měření ostře po 20. minutě před jídlem až do času jídla včetně; vyhodnocení s `reconstruct_cgm_from_past_only=True`.

**Požadovaný assert contract:** Epizoda není způsobilá s důvodem `no_physical_past_candidate` nebo `reconstructed_cgm_lag_unavailable`.

**Meze:** Test připouští oba důvody a nerozlišuje je. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-4241ac684b3762ff"></a>
#### 8. Rekonstrukce okna výsledku interpoluje okraje, ale drží minimum skutečných bodů

**ID:** `SYMBOL-4241ac684b3762ff` · **Funkce:** `297–353` · **Původní název:** `test_outcome_reconstruction_interpolates_edges_but_keeps_real_point_minimum`

**Příprava:** Měření osoby se posunou o 4 minuty a doplní se měření 0 až 30 minut před jídlem po 5 minutách; vyhodnocení přísně, s `reconstruct_outcome_window=True` a navíc s minimem 100 skutečných bodů výsledku.

**Požadovaný assert contract:** Přísné není způsobilé s důvodem `outcome_window_edges_uncovered`; rekonstruované je způsobilé, s původem výsledku `ai_reconstructed`, příznakem `outcome_window` a aspoň 8 body výsledku; s minimem 100 bodů není způsobilé s důvodem `outcome_reconstruction_real_points_below_minimum`.

**Meze:** Výchozí minimum skutečných bodů test neuvádí; zkouší jen hodnotu 100. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-db34b6a58489b92f"></a>
#### 9. Další jídlo nebo bolus označí pozorování jako zatížené

**ID:** `SYMBOL-db34b6a58489b92f` · **Funkce:** `356–368` · **Původní název:** `test_followup_meal_or_bolus_marks_observation_confounded`

**Příprava:** Osoba z [`_subject`](#symbol-e15c3e96551b4d9f) s pozdějším bolusem 0,5 U 90 minut po jídle; další jídlo 120 minut po prvním.

**Požadovaný assert contract:** Epizoda je způsobilá, ale není čistá trojice; příznaky dalšího jídla i pozdějšího bolusu jsou nastavené a důvod je `available_confounded`.

**Meze:** Obě rušivé události jsou přítomné současně; každou zvlášť test nezkouší, přestože název mluví o jídle nebo bolusu. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-82d4c8fb2e79042f"></a>
#### 10. Efektivní velikost počítá překrývající se okna jednou

**ID:** `SYMBOL-82d4c8fb2e79042f` · **Funkce:** `371–394` · **Původní název:** `test_effective_size_counts_overlapping_raw_windows_once`

**Příprava:** Dvě epizody téže osoby: jídlo v čase 0 a druhá akce `meal-2` s dávkou `dose-2` o 120 minut později.

**Požadovaný assert contract:** [`independent_episode_block_count`](../backend/model-bc-kontrakty.md#symbol-e32ff4f2fb803266) pro obě epizody vrátí 1.

**Meze:** Nepřekrývající se okna se nezkoušejí. Vazba: [CALC-MODEL-B-OBSERVATIONAL](../../medicina/model-b-kontrakt.md).

<a id="symbol-2e0b443da99bafaf"></a>
#### 11. Odložená skupina osob je deterministická a oddělená

**ID:** `SYMBOL-2e0b443da99bafaf` · **Funkce:** `397–415` · **Původní název:** `test_subject_holdout_is_deterministic_and_disjoint`

**Příprava:** 10 osob `dataset:subject-00` až `dataset:subject-09`; [`freeze_subject_split`](../backend/model-b-data.md#symbol-eb6593dd35926213) s otiskem datasetu a 2 odloženými osobami, pro seznam a obrácené pořadí.

**Požadovaný assert contract:** Oba výsledky se rovnají; vývojové a zapečetěné odložené osoby nemají průnik; `sealed_holdout_outcomes_opened` je `False`.

**Meze:** Počet odložených osob se nekontroluje. Vazba: bez CALC karty (dělení osob a načítání dat nejsou součástí karty observačního kontraktu; výklad je v [data modelu B](../backend/model-b-data.md)).

<a id="symbol-ab3016097cc77023"></a>
#### 12. Opakovaný běh zachová existující zapečetěnou časovou hranici

**ID:** `SYMBOL-ab3016097cc77023` · **Funkce:** `418–461` · **Původní název:** `test_personal_rerun_preserves_existing_sealed_time_boundary`

**Příprava:** 10 osobních akcí `personal:user-1` po dnech od 1. 1. 2026; [`_freeze_personal_split`](../backend/model-b-m0.md#symbol-c7406ad1f9e0310d) s předchozím dělením `SEALED` s hranicí 8. 1. 2026 (7 dní po začátku).

**Požadovaný assert contract:** Stav je `SEALED_PRIOR_BOUNDARY_PRESERVED`; hranice je zachovaná (ve tvaru ISO se `Z` místo `+00:00`); vývojové akce mají dávku před hranicí; `sealed_holdout_outcomes_opened` je `False`. Druhý běh s obráceným pořadím a výsledkem prvního jako předchozím dělením vrátí stejné dělení i stejná vývojová ID.

**Meze:** Situace bez předchozí hranice se nezkouší. Vazba: bez CALC karty (zachování zapečetěné hranice patří ke skriptu M0 auditu modelu B; výklad je v [M0 auditu modelu B](../backend/model-b-m0.md)).

<a id="symbol-ca7a9d20cead4fd9"></a>
#### 13. Osobní adaptér použije offline odhad sacharidů s výslovným původem

**ID:** `SYMBOL-ca7a9d20cead4fd9` · **Funkce:** `464–548` · **Původní název:** `test_personal_adapter_uses_offline_carbs_with_explicit_provenance`

**Příprava:** V `tmp_path` se zapíše pět CSV osobního exportu (meta, jídla, dávky, odezvy, glykémie) a soubor offline odhadů. Jídlo `m1` má `estimated_carbs` 999, porci 2 a 30 g na výchozí porci 1 z katalogu; jídlo `m2` má porci 2 bez katalogových sacharidů. Offline soubor má pro `food1` 999 g a pro `food2` 45 g se spolehlivostí `med`. Dávky `d1` a `d2` jsou navázané na jídla, `d3` není. Volá se [`load_personal_model_b_export`](../backend/model-b-data.md#symbol-06a4a97d21d624e6).

**Požadovaný assert contract:** Akce jsou 2: první má 60,0 g, zdroj `user_entered` a ID akce `d1`; druhá 90,0 g, zdroj `ai_estimate` a spolehlivost `med`. Inventář má 2 navázané a 1 osiřelou platnou rychlou dávku a zdroje sacharidů po 1; uložené odezvy mají jídla `m1` a `m2`; dostupnost druhého jídla se rovná času dávky.

**Meze:** Že 60 g odpovídá porci × katalogu a 90 g porci × offline odhadu, plyne jen z čísel; hodnota 999 se v první akci neprojeví. Proč se dostupnost jídla rovná času dávky, test neuvádí. Vazba: bez CALC karty (dělení osob a načítání dat nejsou součástí karty observačního kontraktu; výklad je v [data modelu B](../backend/model-b-data.md)).

<a id="symbol-fba2bad32e42f4b7"></a>
#### 14. Osobní adaptér vyžaduje soubor offline sacharidů

**ID:** `SYMBOL-fba2bad32e42f4b7` · **Funkce:** `551–568` · **Původní název:** `test_personal_adapter_requires_offline_carbs_file`

**Příprava:** Meta CSV a čtyři zástupné soubory exportu; cesta k offline souboru neexistuje.

**Požadovaný assert contract:** [`load_personal_model_b_export`](../backend/model-b-data.md#symbol-06a4a97d21d624e6) vyhodí `FileNotFoundError` se zprávou obsahující `offline carbs`.

**Meze:** Ostatní soubory jsou jen zástupné; zda by jinak prošly, test neověřuje. Vazba: bez CALC karty (dělení osob a načítání dat nejsou součástí karty observačního kontraktu; výklad je v [data modelu B](../backend/model-b-data.md)).

<a id="symbol-0722d8bb0d9305ff"></a>
#### 15. Vadný bazál AZT1D se potichu nepřepočítá

**ID:** `SYMBOL-0722d8bb0d9305ff` · **Funkce:** `571–599` · **Původní název:** `test_azt1d_malformed_basal_is_not_silently_rescaled`

**Příprava:** CSV `Subject 1.csv` se čtyřmi řádky po 5 minutách: bazál 1,0; 4127,0; 1,0; 1,0 a v posledním řádku bolus 2,0 U. Základem je osoba `azt1d` / `subject-01` v pásmu `America/Phoenix` bez CGM; [`_strict_azt1d_insulin_subject`](../backend/model-b-data.md#symbol-3f84d502c4e86fa7).

**Požadovaný assert contract:** Hygiena hlásí 1 neplatný řádek bazálu a maximální pozorovanou rychlost 4127,0 U/h; osoba má 2 intervaly pokrytí inzulinu; druhy podání jsou přesně `basal_interval` a `bolus`; největší množství je 2,0 U.

**Meze:** Že vadná hodnota nebyla přepočítána, dokládá jen maximum 2,0 U; proč vzniknou 2 intervaly pokrytí, test neuvádí. Vazba: bez CALC karty (dělení osob a načítání dat nejsou součástí karty observačního kontraktu; výklad je v [data modelu B](../backend/model-b-data.md)).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-model-b-data-contract"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_model_b_data_contract.py` · **Umístění:** `1–599` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čisté testy observačního kontraktu Model B M0 jen pro čtení. Importuje `pytest`, `CgmDataContract`, `RawCgmReading` a definice ze `services.model_b_data_contract`, `services.model_b_public_data`, `services.model_b_personal_data`, `services.public_data` a `scripts.model_b_m0_data_audit`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-bfbc4f6678422423"></a>
#### `setup_schema`

**ID:** `SYMBOL-bfbc4f6678422423` · **Umístění:** `29–30` · **Role:** pomocná definice

Fixture s rozsahem `session`, bez `autouse` v dekorátoru a bez docstringu; jen provede `yield`. Přepisuje stejnojmennou fixture z `backend/tests/conftest.py`, která se zde nečetla. Jménem ji žádný případ nežádá.

<a id="symbol-e15c3e96551b4d9f"></a>
#### `_subject`

**ID:** `SYMBOL-e15c3e96551b4d9f` · **Umístění:** `33–96` · **Role:** pomocná definice

Vstupy: přepínače hypa, opožděné dostupnosti předchozí dávky a pozdějšího bolusu (výchozí vypnuté). Jídlo je 1. 1. 2026 ve 12:00 UTC. Vrátí dvojici [`PublicSubject`](../backend/model-a-data.md#symbol-4f60c74f82a58bf5) a čas jídla. Osoba `synthetic-audit` / `subject-1` má CGM po 5 minutách od −300 do +240 minut kolem jídla s hodnotou 6,0 (s hypem 2,8 v minutách 100 až 120), zdroj `dexcom`; předchozí bolus 1,0 U Fiasp 60 minut před jídlem [`InsulinEvent`](../backend/model-a-data.md#symbol-60154583fc6df4d7), dostupný hned, nebo s přepínačem až 10 minut po jídle; s přepínačem pozdější bolus 0,5 U 90 minut po jídle; pokrytí inzulinu [`CoverageInterval`](../backend/model-a-data.md#symbol-54e732197fb09685) od −300 do +240 minut. Podle výskytu jména ve zdroji ho používá 9 z 15 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 9, 10).

<a id="symbol-7416ac720cd3b970"></a>
#### `_action`

**ID:** `SYMBOL-7416ac720cd3b970` · **Umístění:** `99–110` · **Role:** pomocná definice

Vstup: čas jídla. Vrátí [`ObservedMealAction`](../backend/model-bc-kontrakty.md#symbol-c206c7fd89ec1e55) osoby `synthetic-audit:subject-1` s jídlem `meal-1` a akcí `dose-1`, jídlem dostupným a dávkou v čase jídla, 45 g sacharidů a 4,0 U. Podle výskytu jména ve zdroji ho používá 9 z 15 případů modulu (č. 1, 2, 3, 5, 6, 7, 8, 9, 10).

## Dohledatelnost vnořených funkcí

Lambdy ani anonymní vnořené callbacky zmrazený inventář těchto souborů nemá a současný zdroj žádné neobsahuje. Čtyři pojmenované vnořené funkce s vlastní logikou jsou podle `ROOT-UPRESNENI-VNORENE-FUNKCE.json` vedené jako pomocné definice s lexikálním vlastníkem a mají vlastní kotvu v oddílu modulu 1: metody `__init__` a `handler` třídy `_FakeAbbott` a funkce `_factory` a `_set` uvnitř fixture `abbott`. Místo čtení konfigurace `TEST_DATABASE_URL` v modulu 7 leží mimo funkce; jeho vlastníkem je modul jako celek.

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy nepřepíše“, „deterministický“, „bez výsledků“ nebo „všechny tři výsledky“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Většina případů ověřuje jeden nebo několik syntetických příkladů, ne obecnou vlastnost. Případy modulu 1 jdou přes atrapu cloudu Abbott a přes fixture z `conftest.py`, modul 7 potřebuje skutečný PostgreSQL; modul 2 čte skript kontroly zdraví jako text a jeden jeho případ spouští `bash` a `grep`. Tvrzení o produkčním chování se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 125 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, Alembic, `bash`, fixture `backend/tests/conftest.py`, soubory `backend/utils/log_noise_rules.json`, `scripts/health-check.ps1`, `backend/alembic.ini` a `backend/migrations/env.py`, veřejná ani osobní výzkumná data ani zařízení. Produkční moduly (`services/libre_link_up_poller.py`, `routers/libre.py`, `main.py`, `utils/logging_telemetry.py`, `utils/logging.py`, `scripts/m0_data_audit.py`, `services/m3_calibration.py`, `services/metabonet_external.py`, `scripts/m3_metabonet_merge.py`, `services/model_a_m4_evaluation.py`, `scripts/model_a_v2_wearable_ablation.py`, `services/model_b_data_contract.py`, `services/model_b_public_data.py`, `services/model_b_personal_data.py`, `services/public_data.py`, `services/cgm_data_contract.py`, `services/cgm_backtest.py` a `scripts/model_b_m0_data_audit.py`) se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
