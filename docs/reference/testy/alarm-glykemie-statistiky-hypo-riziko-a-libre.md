# Testy alarmů a glykémií: příjem a uchování, statistiky CGM, hypo epizody, hypo-risk a Libre poller

**Vlastník oblasti:** vývoj / testy příjmu a uchování glykémií, statistik CGM, detekce hypo epizod, výběru hodnoty pro hypo-risk a alarm a serverového Libre polleru.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_glucose.py` | `48d5efbfcf2a9c03071574fe2392a40d25c9db34dfc5e798177949b499103fb3` | 142 |
| `backend/tests/test_glucose_batch_savepoint.py` | `6309af01af6c84d31476ed90688e5a64bf606d57dcad474ee5af69738f81b54a` | 99 |
| `backend/tests/test_glucose_retention_2026_08.py` | `6d60240b70eeb816aaa5c1a90027fbc2f04e742cb300fb9944cad41b8ca4d02d` | 153 |
| `backend/tests/test_glucose_stats.py` | `62eed1baac0ba2e05351da3a23effff19a61f92ba3d38c292080df30b2afd46f` | 446 |
| `backend/tests/test_hypo_gap_guard.py` | `68284d0bd0367a77936ac6964080637aabe1d1a7be867028b5d267a5ea001123` | 127 |
| `backend/tests/test_hypo_risk_oba_senzory_o1_2026_09_25.py` | `78140c8670224e131c4d4e62b4a2d30c3daa2ad9689b5699a062e2e750cb51d8` | 163 |
| `backend/tests/test_hypo_risk_priorita_2026_09_25.py` | `6e8755382a2d189a4e843375f01ee38ed52b8458e060b6e665dac4517cec5482` | 135 |
| `backend/tests/test_libre_poller_no_sensor_2026_08.py` | `f92567117c33e8d82ce897db3253e924413d602d78e9624dacb20f9bb9ea8978` | 365 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Vstupy, čas a pokrytí CGM](../../medicina/cgm-a-cas.md) · [Statistiky CGM](../../medicina/statistiky.md) · [Epizody](../../medicina/epizody.md) · [Rizikové skóre](../../medicina/rizikove-skore-a-nocni-vzorec.md) · [Příjem glykémií](../backend/glucose-ingest.md) · [Glykemická knihovna](../backend/glykemicka-knihovna.md) · [Úklid dat](../backend/uklid-dat.md) · [CGM zdroje a priorita](../backend/cgm-zdroje.md) · [Libre server](../backend/libre-server.md) · [Testy hlídání CGM a epizod](alarm-cgm-hlidani-data-a-epizody.md)

Osm serverových testových modulů pokrývá příjem dávek glykémií přes API a službu (validace po položkách, idempotence, SAVEPOINT u vadné položky), pojistky proti mazání glykémií v úklidu, sdílenou knihovnu statistik CGM (GMI, pásma, průměr a SD, GRI, LBGI a HBGI, CONGA, AGP a TDD), dělení hypo epizod reportu při výpadku senzoru, výběr hodnoty pro hypo-risk skóre a pro alarm při dvou senzorech a rozlišení chyby a normálního stavu v serverovém Libre polleru. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 141 evidovaných identit: 88 terminálních test cases, 38 vlastních pomocných definic (včetně pěti pomocných tříd, jedenácti metod a čtyř fixture), 8 registračních kořenů (každý modul jako celek) a 7 vnořených funkcí. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l (v textech zdroje `mmol/L`), převod na mg/dl v testech faktorem 18,0; čas v minutách, hodinách, dnech nebo sekundách podle testu; podíly pásem v %; inzulin v U. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu (výběr hodnoty pro hypo-risk a pro alarm, serverový Libre poller jako dodavatel dat) stránka jen popisuje; prahy čerstvosti, epizod, pásem ani skóre nehodnotí.

- [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) — příjem a čtení glykémií přes API a službu.
- [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md) a [CALC-ALARM](../../medicina/alarmy.md) — výběr hodnoty CGM pro hypo-risk skóre a pro alarm; testy neověřují doručení alarmu.
- [CALC-CGM-EPISODES](../../medicina/epizody.md) — hypo epizody reportu a jejich dělení výpadkem.
- [CALC-GMI](../../medicina/statistiky.md), [CALC-BANDS](../../medicina/statistiky.md), [CALC-MEAN-SD-CV](../../medicina/statistiky.md), [CALC-GRI](../../medicina/statistiky.md), [CALC-RISK-INDICES](../../medicina/statistiky.md), [CALC-CONGA-MODD](../../medicina/statistiky.md) a [CALC-AGP](../../medicina/statistiky.md) — sdílená knihovna statistik CGM.
- [CALC-TDD-FALLBACK](../../medicina/isf.md) — denní součty a průměr TDD.

Případy retence, autorizace API, kontextu chyb a stavů Libre polleru vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy v testech uvádějí, z jakých situací a rozhodnutí majitele očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `test_glucose.py`

**Zdroj:** `backend/tests/test_glucose.py`

Serverový modul (M11) testuje přes HTTP klienta endpointy `POST` a `GET /api/v1/glucose/readings/`: přijetí dávky, idempotenci, odmítnutí hodnoty mimo rozsah po položkách, prázdnou dávku, autorizaci a výpis. Obsluhu popisují reference [`create_readings_batch`](../backend/glucose-ingest.md#symbol-9efcd3332d249446) a [`list_readings`](../backend/glucose-ingest.md#symbol-cd94dc81ba56e814), tvar položky a dávky [`GlucoseReadingItem`](../backend/glucose-ingest.md#symbol-4ba293ff5795730a) a [`GlucoseReadingsBatchCreate`](../backend/glucose-ingest.md#symbol-a7e65f7244f3599c). Položky skládá helper `_reading` s časem = skutečný aktuální čas UTC. Příprava závisí na fixture `client` a `auth_headers` z `backend/tests/conftest.py`; ten patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-dc34f3eec2e5f0c6"></a>
#### 1. Platná dávka se přijme celá

**ID:** `SYMBOL-dc34f3eec2e5f0c6` · **Funkce:** `27–38` · **Dekorátor:** ř. 26 · **Původní název:** `test_create_glucose_readings_batch`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `POST` se dvěma položkami `_reading(5.5)` a `_reading(7.2)` (zdroj `mock`) a hlavičkami `auth_headers`.

**Požadovaný assert contract:** Stav 201; v odpovědi `accepted_count == 2`, `duplicate_count == 0` a `rejected_items == []`.

**Meze:** Uložení do databáze test nečte. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-616a0b7c14cf22f8"></a>
#### 2. Opakovaný idempotenční klíč se počítá jako duplicita

**ID:** `SYMBOL-616a0b7c14cf22f8` · **Funkce:** `42–62` · **Dekorátor:** ř. 41 · **Původní název:** `test_glucose_idempotency`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. Jedna položka `_reading(6.0)` s pevným klíčem `uuid4` se pošle dvakrát.

**Požadovaný assert contract:** Oba požadavky vrátí 201; první má `accepted_count == 1`, druhý `accepted_count == 0` a `duplicate_count == 1`.

**Meze:** Odmítnuté položky ani počet řádků v databázi test nečte. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-33f4a5c6d0d92a49"></a>
#### 3. Hodnota mimo rozsah se odmítne po položkách a neuloží

**ID:** `SYMBOL-33f4a5c6d0d92a49` · **Funkce:** `66–86` · **Dekorátor:** ř. 65 · **Původní název:** `test_glucose_validation_out_of_range`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `POST` s jednou položkou `_reading(value=50.0)`, potom `GET` výpisu.

**Požadovaný assert contract:** Stav 201 (ne 422); `accepted_count == 0`; seznam trojic (`index`, `code`, `permanent`) z `rejected_items` je přesně `[(0, "out_of_range", True)]`; následný výpis má `items == []`.

**Meze:** První věta docstringu uvádí, že hodnotu mimo 0,5–40,0 mmol/l odmítne Pydantic; další věty upřesňují, že se od rozhodnutí O138 → B (27. 9. 2026) odmítá po položkách, ne odpovědí 422 na celou dávku. Kdo položku odmítá, test nečte; s kódem testu to v rozporu není. Prázdný výpis předpokládá, že uživatel z fixture nemá jiná čtení. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-225f2b02c5389f42"></a>
#### 4. Prázdná dávka skončí chybou validace

**ID:** `SYMBOL-225f2b02c5389f42` · **Funkce:** `90–97` · **Dekorátor:** ř. 89 · **Původní název:** `test_glucose_empty_batch`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `POST` s `readings` = prázdný seznam.

**Požadovaný assert contract:** Stav 422.

**Meze:** Tělo chyby test nečte. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-035969d60857b716"></a>
#### 5. Zápis bez přihlášení se odmítne

**ID:** `SYMBOL-035969d60857b716` · **Funkce:** `101–107` · **Dekorátor:** ř. 100 · **Původní název:** `test_glucose_requires_auth`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `POST` s jednou položkou `_reading()` bez hlaviček autorizace; fixture `auth_headers` se nepoužije.

**Požadovaný assert contract:** Stav je 401 nebo 403.

**Meze:** Který z obou stavů server vrací, test nerozlišuje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a376dbb07f406869"></a>
#### 6. Výpis vrací položky a čas serveru

**ID:** `SYMBOL-a376dbb07f406869` · **Funkce:** `113–130` · **Dekorátor:** ř. 112 · **Původní název:** `test_list_glucose_readings`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. Nejdřív `POST` dvou položek `_reading(8.1)` a `_reading(4.5)` (stav se nekontroluje), potom `GET` výpisu.

**Požadovaný assert contract:** Stav 200; odpověď obsahuje klíče `items` a `server_time` a aspoň 2 položky.

**Meze:** Hodnoty a pořadí položek test nečte. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-64252dcd3835b2b8"></a>
#### 7. Filtr since z budoucnosti vrátí prázdný výpis

**ID:** `SYMBOL-64252dcd3835b2b8` · **Funkce:** `134–142` · **Dekorátor:** ř. 133 · **Původní název:** `test_list_glucose_readings_since`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `GET` výpisu s parametrem `since` = 1. 1. 2099 0:00 UTC.

**Požadovaný assert contract:** Stav 200 a `items` má délku 0.

**Meze:** Hranici filtru u čtení blízko `since` test neověřuje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-glucose"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_glucose.py` · **Umístění:** `1–142` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: testy endpointů glykémií (M11). Importuje `uuid`, `datetime`, `timezone`, `pytest` a `AsyncClient` z `httpx` (jen typ parametru). Nemá `pytestmark` ani modulové konstanty; sedm asynchronních případů má dekorátor `@pytest.mark.asyncio` a `backend/pytest.ini` nastavuje `asyncio_mode = auto`. Fixture `client` a `auth_headers` pocházejí z nečteného `conftest.py`.

<a id="symbol-6108865aaaca1880"></a>
#### `_reading`

**ID:** `SYMBOL-6108865aaaca1880` · **Umístění:** `12–21` · **Role:** pomocná definice

Vstupy `value` (mmol/l, výchozí 6,5), `source` (výchozí `mock`) a klíčová slova. Vrátí slovník položky: hodnota, čas = skutečný aktuální čas UTC ve formátu ISO, zdroj, `idempotency_key` z klíčových slov nebo nový `uuid4`, `sensor_serial` a `raw_value` z klíčových slov (jinak `None`) a `is_calibration` (výchozí `False`). Bez účinků. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 1, 2, 3, 5, 6).

## Modul 2: `test_glucose_batch_savepoint.py`

**Zdroj:** `backend/tests/test_glucose_batch_savepoint.py`

Serverový modul (AUDIT-FIX 2026-07, kap. 4.1) testuje přímo [`GlucoseService.create_batch`](../backend/glucose-ingest.md#symbol-b4c076ab3474e09c) nad databázovou session: vadná položka dávky se má vrátit jen ona (SAVEPOINT), ostatní projdou, a idempotence funguje dál. Podle docstringu dřív `IntegrityError` jedné položky otrávil session a tiše se ztratila celá dávka. Docstring vyžaduje testovací PostgreSQL a skutečné chování SAVEPOINT, ne mock. Položky skládá `_item` jako [`GlucoseReadingItem`](../backend/glucose-ingest.md#symbol-4ba293ff5795730a) se zdrojem `libre_api`. Příprava závisí na fixture `db` a `test_user` z `backend/tests/conftest.py`; ten patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-63833761916ac010"></a>
#### 1. Vadná položka dávky neshodí ostatní

**ID:** `SYMBOL-63833761916ac010` · **Funkce:** `27–74` · **Původní název:** `test_batch_with_one_invalid_item_keeps_the_rest`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. Služba nad session `db`; čas 1. 7. 2026 12:00 UTC. Položky: `_item(5.5, …, "sp-ok-1")`, vadná položka 99,0 mmol/l v čase +5 min s klíčem `sp-bad-2` vytvořená přes `model_construct` (bez validace Pydantic) a `_item(6.1, …, "sp-ok-3")` v čase +10 min. Komentář: hodnota má narazit až na databázové omezení rozsahu a vyvolat `IntegrityError` při `flush`.

**Požadovaný assert contract:** `create_batch` vrátí 2 přijaté, 0 duplicit a 1 odmítnutou položku s `index == 1` a neprázdným `reason`; pro uživatele jsou v databázi 2 řádky s klíči `sp-ok-1` a `sp-ok-3` a 0 řádků s klíčem `sp-bad-2`.

**Meze:** Počty se čtou stejnou session `db`; test tak sám nerozliší potvrzený commit od zápisu viditelného v téže transakci. Že vadnou položku zastaví právě databázové omezení, uvádí jen komentář. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-6e34a06d4a42c4a0"></a>
#### 2. Idempotence přes SAVEPOINT funguje dál

**ID:** `SYMBOL-6e34a06d4a42c4a0` · **Funkce:** `77–99` · **Původní název:** `test_batch_duplicates_still_detected`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. Čas 1. 7. 2026 13:00 UTC. První dávka: `_item(5.0, base, "sp-dup-1")`. Druhá dávka: tatáž položka a `_item(6.0, base + 5 min, "sp-new-2")`.

**Požadovaný assert contract:** První volání vrátí `(1, 0, [])`; druhé 1 přijatou, 1 duplicitu a prázdný seznam odmítnutých; v databázi jsou pro oba klíče celkem 2 řádky.

**Meze:** Hodnotu uloženého řádku duplicity test nečte. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-glucose-batch-savepoint"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_glucose_batch_savepoint.py` · **Umístění:** `1–99` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (AUDIT-FIX 2026-07, kap. 4.1): před opravou `repo.create()` volal `flush()` a `IntegrityError` jedné položky otrávil session (`PendingRollbackError`), takže se tiše ztratily následující položky i závěrečný commit; po opravě (`begin_nested` v `GlucoseService.create_batch`) se rollback omezí na vadnou položku. Modul vyžaduje testovací PostgreSQL a fixture `db` a `test_user` z nečteného `conftest.py`. Importuje `datetime`, `timedelta`, `timezone`, `func` a `select` ze SQLAlchemy, [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55), `GlucoseReadingItem` a `GlucoseService`. Nemá `pytestmark` ani dekorátory; oba případy jsou asynchronní a spouští je `asyncio_mode = auto` z `backend/pytest.ini`.

<a id="symbol-db7f5ca4c40b5543"></a>
#### `_item`

**ID:** `SYMBOL-db7f5ca4c40b5543` · **Umístění:** `21–24` · **Role:** pomocná definice

Vstupy: hodnota v mmol/l, čas a idempotenční klíč. Vrátí [`GlucoseReadingItem`](../backend/glucose-ingest.md#symbol-4ba293ff5795730a) se zdrojem `libre_api` (s validací Pydantic). Bez účinků. Podle výskytu jména ve zdroji ho používá všech 2 případů modulu.

## Modul 3: `test_glucose_retention_2026_08.py`

**Zdroj:** `backend/tests/test_glucose_retention_2026_08.py`

Serverový modul (B5, srpen 2026) je pojistka, že glykémie v `glucose_readings` nemají retenci: úklid je jen měří a hlásí růst, mazací cesta v něm nesmí vzniknout, režim `dry_run=False` končí výjimkou a jediné místo fyzického mazání je cesta smazání účtu přes [`OWNED_TABLES`](../backend/vlastni-data.md#field-data-subject-e63fc4d22710f099) a [`DataSubjectService.hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca). Většina případů čte zdrojový text produkčních funkcí přes `inspect.getsource` nebo hodnoty konstant modulu `cleanup_tasks`; audit popisuje reference [`audit_glucose_readings_growth`](../backend/uklid-dat.md#symbol-c59be865f60e393c) a [`cleanup_all`](../backend/uklid-dat.md#symbol-66e45c4e57448385). Databázi modul nepotřebuje. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul přepisuje fixture `setup_schema` na prázdnou.

### Dohledatelné test cases

<a id="symbol-570d8c60dfd6166d"></a>
#### 1. Retence glykémií je vypnutá

**ID:** `SYMBOL-570d8c60dfd6166d` · **Funkce:** `40–41` · **Původní název:** `test_retence_glykemii_je_vypnuta`

**Příprava:** Čte konstantu modulu `cleanup_tasks`.

**Požadovaný assert contract:** `GLUCOSE_READINGS_RETENTION_DAYS == 0`.

**Meze:** Jiné cesty mazání tento případ neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-78d7d37d78c8b0d9"></a>
#### 2. Úklid neobsahuje mazání glykémií ani import modelu

**ID:** `SYMBOL-78d7d37d78c8b0d9` · **Funkce:** `44–55` · **Původní název:** `test_cleanup_tasks_nema_delete_na_glucose_readings`

**Příprava:** Zdrojový text celého modulu `cleanup_tasks` přes `inspect.getsource`; vypustí se řádky, které po odstranění úvodních mezer začínají `#`.

**Požadovaný assert contract:** Text neobsahuje `delete(GlucoseReading)`, neodpovídá regulárnímu výrazu `delete\s+from\s+glucose_readings` bez ohledu na velikost písmen a žádný řádek nezačíná `from models.glucose_reading import`.

**Meze:** Jde o textovou kontrolu: docstringy a komentáře za kódem zůstávají v textu, jiné tvary importu nebo mazání (např. přes jiný modul) test nehledá. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-654fab2466badc6f"></a>
#### 3. Režim dry_run=False skončí výjimkou

**ID:** `SYMBOL-654fab2466badc6f` · **Funkce:** `58–64` · **Původní název:** `test_dry_run_false_konci_vyjimkou_ne_mazanim`

**Příprava:** Volá `audit_glucose_readings_growth(dry_run=False)` přes `asyncio.run` uvnitř `pytest.raises(RuntimeError)`.

**Požadovaný assert contract:** Vznikne `RuntimeError` a jeho text obsahuje `GLUCOSE_READINGS_RETENTION_DAYS`.

**Meze:** Co funkce udělá před výjimkou, test nečte; viz reference [`audit_glucose_readings_growth`](../backend/uklid-dat.md#symbol-c59be865f60e393c). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d7cd42c0d71c828e"></a>
#### 4. Parametr dry_run je výchozí True a jen klíčový

**ID:** `SYMBOL-d7cd42c0d71c828e` · **Funkce:** `67–71` · **Původní název:** `test_audit_ma_dry_run_default_true`

**Příprava:** Signatura `audit_glucose_readings_growth` přes `inspect.signature`.

**Požadovaný assert contract:** Parametr `dry_run` má výchozí hodnotu `True` (identita) a druh `KEYWORD_ONLY`.

**Meze:** Chování funkce test nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-f9217b8a6c2b1239"></a>
#### 5. SQL konstanty auditu jsou jen čtecí

**ID:** `SYMBOL-f9217b8a6c2b1239` · **Funkce:** `88–93` · **Dekorátor:** ř. 83 · **Původní název:** `test_sql_konstanty_jsou_read_only`

**Příprava:** Parametrizace `name` přes tři konstanty: `GLUCOSE_GROWTH_COUNTS_SQL`, `GLUCOSE_GROWTH_SIZE_SQL` a `GLUCOSE_RETENTION_PREVIEW_SQL`. Text konstanty se převede na malá písmena.

**Požadovaný assert contract:** Text po ořezu mezer začíná `select` a neodpovídá žádnému ze šesti vzorů `_WRITE_STATEMENTS` (DELETE FROM, UPDATE, INSERT INTO, TRUNCATE, DROP, ALTER).

**Meze:** Kontrola vzorů je textová; vnořené nebo jinak zapsané příkazy mimo šest vzorů test nehledá. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-135b7d01b7c5262e"></a>
#### 6. Náhled retence jen počítá

**ID:** `SYMBOL-135b7d01b7c5262e` · **Funkce:** `96–100` · **Původní název:** `test_nahled_retence_jen_pocita`

**Příprava:** Text `GLUCOSE_RETENTION_PREVIEW_SQL` převedený na malá písmena.

**Požadovaný assert contract:** Obsahuje `count(*)` a parametr `:days`.

**Meze:** Že se parametr skutečně váže a nevkládá do textu, test sám neověřuje; tvrdí to komentář. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-548ed4b98f861be8"></a>
#### 7. Horizonty náhledu jsou seřazené a aspoň rok

**ID:** `SYMBOL-548ed4b98f861be8` · **Funkce:** `103–108` · **Původní název:** `test_horizonty_nahledu_davaji_smysl`

**Příprava:** Konstanta `GLUCOSE_RETENTION_PREVIEW_DAYS`.

**Požadovaný assert contract:** Má aspoň 2 položky, je vzestupně seřazená a nejmenší je aspoň 365 dní.

**Meze:** Konkrétní horizonty test neuvádí. Komentář zdůvodňuje rok ročními pohledy reportu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-40ae8a9bda36061e"></a>
#### 8. Prahy varování o růstu jsou nastavené

**ID:** `SYMBOL-40ae8a9bda36061e` · **Funkce:** `111–113` · **Původní název:** `test_prahy_varovani_jsou_nastavene`

**Příprava:** Konstanty `GLUCOSE_GROWTH_WARN_ROWS` a `GLUCOSE_GROWTH_WARN_BYTES`.

**Požadovaný assert contract:** Počet řádků je větší než 1 000 000 a velikost větší než 1024³ bajtů (1 GiB).

**Meze:** Přesné hodnoty prahů test neuvádí a stránka je nehodnotí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ab4875e67c080a7c"></a>
#### 9. Audit je zapojen v celkovém úklidu

**ID:** `SYMBOL-ab4875e67c080a7c` · **Funkce:** `118–122` · **Původní název:** `test_audit_bezi_v_cleanup_all_a_neshodi_ho`

**Příprava:** Zdrojový text [`cleanup_all`](../backend/uklid-dat.md#symbol-66e45c4e57448385) přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `audit_glucose_readings_growth()` a zároveň `try:` i `except Exception`.

**Meze:** Textová kontrola: že blok `try` obaluje právě volání auditu, test neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e3e33b7108f308e0"></a>
#### 10. Audit loguje stav, ne jen absenci chyby

**ID:** `SYMBOL-e3e33b7108f308e0` · **Funkce:** `125–130` · **Původní název:** `test_audit_loguje_ze_nic_nesmazal`

**Příprava:** Zdrojový text [`audit_glucose_readings_growth`](../backend/uklid-dat.md#symbol-c59be865f60e393c) přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `cleanup.glucose_growth`, `deleted=0` a `would_delete_if_retention`.

**Meze:** Textová kontrola; zda se záznam opravdu zapíše, test nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d0cf0040e8b7b39f"></a>
#### 11. Smazání účtu pokrývá glykémie

**ID:** `SYMBOL-d0cf0040e8b7b39f` · **Funkce:** `135–139` · **Původní název:** `test_gdpr_hard_delete_pokryva_glucose_readings`

**Příprava:** První záznam [`OWNED_TABLES`](../backend/vlastni-data.md#field-data-subject-e63fc4d22710f099) s klíčem `glucose_readings` (bez něj skončí `StopIteration`).

**Požadovaný assert contract:** Záznam má `model is GlucoseReading`, `include_in_hard_delete is True` a `include_in_export is True`.

**Meze:** Samotné mazání ani export test nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-fefc04b00d7a494a"></a>
#### 12. Mazání účtu je omezené na uživatele

**ID:** `SYMBOL-fefc04b00d7a494a` · **Funkce:** `142–145` · **Původní název:** `test_gdpr_delete_je_scopovany_na_uzivatele`

**Příprava:** Zdrojový text [`DataSubjectService.hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `_condition(entry, uid)`.

**Meze:** Textová kontrola; podmínku samotnou test nečte. Docstring: nikdy globální mazání. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c23cceda5a2d4ca2"></a>
#### 13. Měkké mazání zůstává a tabulka je ve change-feedu

**ID:** `SYMBOL-c23cceda5a2d4ca2` · **Funkce:** `150–153` · **Původní název:** `test_soft_delete_sloupec_existuje`

**Příprava:** Model [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) a konstanta `CHANGE_SEQ_TABLES` z `models.change_seq` načtená přes `__import__`.

**Požadovaný assert contract:** Model má atribut `is_deleted` a `glucose_readings` je v `CHANGE_SEQ_TABLES`.

**Meze:** Chování měkkého mazání test nespouští. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-glucose-retention-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_glucose_retention_2026_08.py` · **Umístění:** `1–153` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (B5, 2026-08): glykémie se nemažou (zdravotní dokumentace, trénovací data modelu, roční pohledy reportu); `cleanup_tasks` je jen měří a hlásí růst. Testy mají zabránit, aby vznikla mazací cesta v úklidu, aby `dry_run=False` mazal, aby SQL auditu zapisovalo a aby cesta smazání účtu přestala glykémie pokrývat. Před importem nastaví `os.environ.setdefault` tři proměnné prostředí na testovací hodnoty (hodnoty se neopisují). Importuje `inspect`, `os`, `re`, `pytest`, `cleanup_tasks`, [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) a `services.data_subject_service` jako `dss`. Modulová konstanta `_WRITE_STATEMENTS` (šest regulárních vzorů zapisovacích příkazů; komentář: hledá se příkaz, ne podřetězec). Nemá `pytestmark` ani asynchronní testy. Příkaz s `--noconftest` v docstringu je projektový pokyn, ne zde provedený běh.

<a id="symbol-b233ee791c4fd0b9"></a>
#### `setup_schema`

**ID:** `SYMBOL-b233ee791c4fd0b9` · **Umístění:** `33–35` · **Dekorátor:** ř. 32 · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen vrátí řízení; přepisuje stejnojmennou fixture z nečteného `conftest.py` (docstring: testy nepotřebují PostgreSQL). Žádný případ ji nevolá.

## Modul 4: `test_glucose_stats.py`

**Zdroj:** `backend/tests/test_glucose_stats.py`

Serverový modul (REFACTOR 2026-06) je podle docstringu záchranná síť pro sdílenou knihovnu `services/glucose_stats.py`: očekávání jsou ručně spočítaná a mají zachovat čísla reportu při extrakci výpočtů z routerů. Testy volají čisté funkce knihovny (reference [Glykemická knihovna](../backend/glykemicka-knihovna.md)) a TDD agregaci [`daily_tdd_local`](../backend/isf.md#symbol-03e12726236d3b9d) a [`avg_tdd_from_daily`](../backend/isf.md#symbol-1e6c5a40504cc879). Glykémie je v mmol/l, převod na mg/dl faktorem 18,0, podíly pásem v %, inzulin v U. Řádky a dávky jsou objekty `SimpleNamespace` z helperů. Databázi modul nepotřebuje. Vzorce v komentářích a docstringech jsou ruční výpočty autora testu; stránka je jen přepisuje a nehodnotí. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul přepisuje fixture `setup_schema` na prázdnou.

### Dohledatelné test cases

<a id="symbol-3c22480c6cfde1c6"></a>
#### 1. Převod mmol/l a mg/dl tam a zpět

**ID:** `SYMBOL-3c22480c6cfde1c6` · **Funkce:** `45–50` · **Původní název:** `test_mmol_mgdl_roundtrip`

**Příprava:** Funkce [`mmol_to_mgdl`](../backend/glykemicka-knihovna.md#symbol-4233d6030809afa8) a [`mgdl_to_mmol`](../backend/glykemicka-knihovna.md#symbol-19f176d2cde89553).

**Požadovaný assert contract:** 5,5 mmol/l ≈ 99,0 mg/dl (tolerance 1e-6); 99,0 mg/dl ≈ 5,5 mmol/l (1e-9); 7,3 mmol/l tam a zpět ≈ 7,3 (1e-12).

**Meze:** Komentář: jedna konstanta 18,0. Hodnotu faktoru test přímo nečte, plyne z 5,5 × 18,0 = 99,0. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-d24de50fba4a7e65"></a>
#### 2. GMI z průměru 7,0 mmol/l

**ID:** `SYMBOL-d24de50fba4a7e65` · **Funkce:** `57–62` · **Původní název:** `test_gmi_from_mean_7_mmol`

**Příprava:** Funkce [`gmi_percent`](../backend/glykemicka-knihovna.md#symbol-a94bdb4ef96290f6) s průměrem 7,0 mmol/l.

**Požadovaný assert contract:** GMI ≈ 6,32392 % (tolerance 1e-4) a po zaokrouhlení na 1 desetinné místo 6,3.

**Meze:** Docstring: 7,0 mmol/l = 126,0 mg/dl a GMI = 3,31 + 0,02392 × 126. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-21f925dd3cfc209d"></a>
#### 3. GMI z referenční hodnoty 126 mg/dl

**ID:** `SYMBOL-21f925dd3cfc209d` · **Funkce:** `65–68` · **Původní název:** `test_gmi_from_126_mgdl_exact`

**Příprava:** Průměr `mgdl_to_mmol(126.0)` předaný do [`gmi_percent`](../backend/glykemicka-knihovna.md#symbol-a94bdb4ef96290f6).

**Požadovaný assert contract:** GMI ≈ 6,32392 % s tolerancí 1e-5.

**Meze:** Docstring uvádí 126 mg/dl jako referenční hodnotu zadání. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-78304b4a149ba246"></a>
#### 4. Převod GMI z % na mmol/mol

**ID:** `SYMBOL-78304b4a149ba246` · **Funkce:** `71–77` · **Původní název:** `test_gmi_percent_to_mmolmol`

**Příprava:** Funkce [`gmi_percent_to_mmolmol`](../backend/glykemicka-knihovna.md#symbol-96316988cb81642a) nad `gmi_percent(7.0)` a nad 6,3 %.

**Požadovaný assert contract:** Výsledek ≈ 45,61677 mmol/mol (tolerance 1e-3); z 6,3 % po zaokrouhlení na celé číslo 45.

**Meze:** Docstring: (GMI % − 2,15) × 10,929; komentář popisuje cestu reportu přes zaokrouhlené GMI. Vazba: [CALC-GMI](../../medicina/statistiky.md).

<a id="symbol-0ab91372fea4f6f7"></a>
#### 5. Podíly pásem z deseti hodnot

**ID:** `SYMBOL-0ab91372fea4f6f7` · **Funkce:** `94–101` · **Původní název:** `test_band_percentages_hand_computed`

**Příprava:** Funkce [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) nad `BAND_VALUES` (10 hodnot, každá 10 %) s výchozím cílem.

**Požadovaný assert contract:** `tbr2` ≈ 10, `tbr1` ≈ 20, `tir` ≈ 50, `tar1` ≈ 30, `tar2` ≈ 10 a `titr` ≈ 40 %.

**Meze:** Komentář nad konstantou uvádí ruční rozpis hodnot do pásem. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-a550741d4eb4aa6d"></a>
#### 6. Hraniční hodnoty pásem

**ID:** `SYMBOL-a550741d4eb4aa6d` · **Funkce:** `104–114` · **Původní název:** `test_band_boundaries`

**Příprava:** Funkce [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) nad jednoprvkovými seznamy 3,9; 10,0; 3,0 a 13,9 mmol/l.

**Požadovaný assert contract:** 3,9 a 10,0 dají `tir` ≈ 100 % (3,9 má `tbr1` ≈ 0, 10,0 má `tar1` ≈ 0); 3,0 dá `tbr1` ≈ 100 a `tbr2` ≈ 0; 13,9 dá `tar1` ≈ 100 a `tar2` ≈ 0.

**Meze:** Hodnoty těsně vedle hranic test nezkouší. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-7c9fc8c8d53d8adc"></a>
#### 7. Pod cílem, v cíli a nad cílem dávají 100 % u výchozího cíle

**ID:** `SYMBOL-7c9fc8c8d53d8adc` · **Funkce:** `117–122` · **Původní název:** `test_bands_sum_to_100`

**Příprava:** Funkce [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) nad `BAND_VALUES` s výchozím cílem.

**Požadovaný assert contract:** `tbr1` + `tir` + `tar1` ≈ 100 a `below_target` ≈ `tbr1`.

**Meze:** Docstring: součet platí jen u výchozího cíle s dolní mezí 3,9. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-ed07bfe1051617a3"></a>
#### 8. Pod cílem pacienta, v cíli a nad cílem dávají 100 %

**ID:** `SYMBOL-ed07bfe1051617a3` · **Funkce:** `135–138` · **Dekorátor:** ř. 132 · **Původní název:** `test_below_target_makes_a_real_partition`

**Příprava:** Parametrizace dvojic (`tir_low`, `tir_high`): (3,0; 10,0), (3,5; 10,0), (3,9; 10,0), (4,0; 8,0), (4,5; 9,0) a (5,0; 7,8). Vstup `BAND_VALUES`.

**Požadovaný assert contract:** `below_target` + `tir` + `tar1` ≈ 100 pro každou z šesti dvojic.

**Meze:** Docstring mluví o libovolných mezích; test pokrývá jen těchto šest dvojic. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-96fefed6a2921c72"></a>
#### 9. Cíl od 3,5: klinické TBR a pod cílem se liší

**ID:** `SYMBOL-96fefed6a2921c72` · **Funkce:** `141–155` · **Původní název:** `test_below_target_vs_clinical_tbr_when_target_starts_under_39`

**Příprava:** Deset hodnot (3,1; 3,6; 3,8; šestkrát 6,0; 12,0) s cílem 3,5–10,0.

**Požadovaný assert contract:** `tbr1` ≈ 30, `below_target` ≈ 10, `tir` ≈ 80 a `tar1` ≈ 10; `tbr1` + `tir` + `tar1` ≈ 120 a `below_target` + `tir` + `tar1` ≈ 100.

**Meze:** Komentář před případem popisuje nález z hodinek (součet nad 100 %) z 27. 8. 2026. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-b6bc444c70c2cb7d"></a>
#### 10. Cíl od 4,5: hodnoty 3,9–4,5 nejsou v součtu ztracené

**ID:** `SYMBOL-b6bc444c70c2cb7d` · **Funkce:** `158–166` · **Původní název:** `test_below_target_vs_clinical_tbr_when_target_starts_above_39`

**Příprava:** Deset hodnot (3,5; 4,2; 4,2; šestkrát 6,0; 12,0) s cílem 4,5–9,0.

**Požadovaný assert contract:** `tbr1` ≈ 10, `below_target` ≈ 30; `tbr1` + `tir` + `tar1` ≈ 80 a `below_target` + `tir` + `tar1` ≈ 100.

**Meze:** Hodnoty `tir` a `tar1` test samostatně nekontroluje. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-4ca230c590b2ee2d"></a>
#### 11. Vlastní cíl mění jen TIR a TAR1

**ID:** `SYMBOL-4ca230c590b2ee2d` · **Funkce:** `169–177` · **Původní název:** `test_band_custom_target_range`

**Příprava:** Funkce [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) nad `BAND_VALUES` s cílem 4,0–8,0.

**Požadovaný assert contract:** `tir` ≈ 30 a `tar1` ≈ 40; pevná pásma `tbr1` ≈ 20 a `tar2` ≈ 10.

**Meze:** Docstring (M217) zmiňuje i pevné `titr`; to test nekontroluje. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-ef323c27e42e9c85"></a>
#### 12. Prázdný vstup dá nulová pásma

**ID:** `SYMBOL-ef323c27e42e9c85` · **Funkce:** `180–182` · **Původní název:** `test_bands_empty_input`

**Příprava:** Funkce [`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6) nad prázdným seznamem.

**Požadovaný assert contract:** Každá hodnota výsledku je 0,0.

**Meze:** Které klíče výsledek má, test nekontroluje. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-5e32de54fc38834f"></a>
#### 13. Průměr, výběrová SD a CV

**ID:** `SYMBOL-5e32de54fc38834f` · **Funkce:** `189–195` · **Původní název:** `test_mean_sd_cv_hand_computed`

**Příprava:** Funkce [`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d) nad 4,0; 6,0 a 8,0.

**Požadovaný assert contract:** Průměr ≈ 6,0, SD ≈ 2,0 a CV ≈ 33,33333 % (tolerance 1e-4).

**Meze:** Docstring: výběrová SD s n − 1. Vazba: [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-d5d9548ce2290909"></a>
#### 14. Jedna hodnota a prázdný vstup

**ID:** `SYMBOL-d5d9548ce2290909` · **Funkce:** `198–201` · **Původní název:** `test_mean_sd_cv_single_value_and_empty`

**Příprava:** Funkce [`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d) nad [5,0] a nad prázdným seznamem.

**Požadovaný assert contract:** Pro 5,0 přesně (5,0; 0,0; 0,0); pro prázdný vstup přesně (0,0; 0,0; 0,0).

**Meze:** Porovnání je přesné, bez tolerance. Vazba: [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-5eec45d74ab928f8"></a>
#### 15. SD odpovídá statistics.stdev

**ID:** `SYMBOL-5eec45d74ab928f8` · **Funkce:** `204–209` · **Původní název:** `test_mean_sd_cv_matches_stdlib_sample_sd`

**Příprava:** Sedm hodnot (5,1; 6,7; 4,2; 9,9; 12,3; 3,4; 7,7) do [`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d).

**Požadovaný assert contract:** SD ≈ `statistics.stdev` stejných hodnot s tolerancí 1e-12.

**Meze:** Docstring tvrdí shodu s hlavním reportem a statistikami API; to test nečte. Vazba: [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-a4853f7ff4598dfb"></a>
#### 16. GRI ze složek

**ID:** `SYMBOL-a4853f7ff4598dfb` · **Funkce:** `216–222` · **Původní název:** `test_gri_components_hand_computed`

**Příprava:** Funkce [`glycemia_risk_index`](../backend/glykemicka-knihovna.md#symbol-fd1cc136cc4e74d1) s `tbr1` 20, `tbr2` 10, `tar1` 30 a `tar2` 10 %.

**Požadovaný assert contract:** GRI ≈ 86,0.

**Meze:** Docstring: 3,0 × 10 + 2,4 × 10 + 1,6 × 10 + 0,8 × 20. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-5d2350ae82afb22b"></a>
#### 17. GRI nula a strop 100

**ID:** `SYMBOL-5d2350ae82afb22b` · **Funkce:** `225–229` · **Původní název:** `test_gri_zero_and_cap`

**Příprava:** Funkce [`glycemia_risk_index`](../backend/glykemicka-knihovna.md#symbol-fd1cc136cc4e74d1) s nulami a s `tbr1` = `tbr2` = 40 %.

**Požadovaný assert contract:** Nuly dají přesně 0,0; druhý vstup přesně 100,0.

**Meze:** Komentář: 3,0 × 40 = 120 se omezí na 100. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-55885ddb40b15810"></a>
#### 18. Hypo složka GRI váží víc než hyper

**ID:** `SYMBOL-55885ddb40b15810` · **Funkce:** `232–240` · **Původní název:** `test_gri_hypo_weighted_more_than_hyper`

**Příprava:** Funkce [`glycemia_risk_index`](../backend/glykemicka-knihovna.md#symbol-fd1cc136cc4e74d1) jednou s `tbr1` 10 %, jednou s `tar1` 10 %, ostatní 0.

**Požadovaný assert contract:** Hypo ≈ 24,0, hyper ≈ 8,0 a hypo je větší než hyper.

**Meze:** Docstring odkazuje na váhy Klonoff. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-622bc34b58a4382e"></a>
#### 19. Zóny GRI na hranicích

**ID:** `SYMBOL-622bc34b58a4382e` · **Funkce:** `243–253` · **Původní název:** `test_gri_zones`

**Příprava:** Funkce [`gri_zone`](../backend/glykemicka-knihovna.md#symbol-8dfc623b0b9d4177) nad deseti hodnotami.

**Požadovaný assert contract:** 0,0 a 20,0 → `green`; 20,1 a 40,0 → `yellow`; 40,1 a 60,0 → `orange`; 60,1 a 80,0 → `red`; 80,1 a 100,0 → `dark_red`.

**Meze:** Hodnoty mezi 20,0 a 20,1 (a obdobně u dalších hranic) test nezkouší. Vazba: [CALC-GRI](../../medicina/statistiky.md).

<a id="symbol-7c1b0d4f22c98f4e"></a>
#### 20. LBGI dělí celkovým počtem čtení

**ID:** `SYMBOL-7c1b0d4f22c98f4e` · **Funkce:** `268–282` · **Původní název:** `test_lbgi_divides_by_total_n_not_low_count`

**Příprava:** Funkce [`calculate_lbgi_hbgi`](../backend/glykemicka-knihovna.md#symbol-0041543ec434e3f6) nad jedním čtením 2,0 a devíti 10,0 mmol/l; referenční riziko z helperu `_kovatchev_r`.

**Požadovaný assert contract:** Referenční `f` je pro 2,0 záporné a pro 10,0 kladné; LBGI ≈ `round(r_low / 10, 2)` (tolerance 1e-9), LBGI pod 10,0 a LBGI × 10 ≈ `r_low` s tolerancí 0,05.

**Meze:** Docstring: `r_low` ≈ 44, opravené LBGI ≈ 4,4; dřívější chyba dělila počtem nízkých čtení. HBGI se zde nekontroluje. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-60d3f4804f06c3ea"></a>
#### 21. HBGI dělí celkovým počtem čtení

**ID:** `SYMBOL-60d3f4804f06c3ea` · **Funkce:** `285–291` · **Původní název:** `test_hbgi_divides_by_total_n`

**Příprava:** Funkce [`calculate_lbgi_hbgi`](../backend/glykemicka-knihovna.md#symbol-0041543ec434e3f6) nad jedním čtením 20,0 a devíti 5,0 mmol/l.

**Požadovaný assert contract:** HBGI ≈ `round(r_high / 10, 2)` s referenčním rizikem `_kovatchev_r(20.0)` (tolerance 1e-9).

**Meze:** LBGI se zde nekontroluje. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-638a9b9df3a1b340"></a>
#### 22. Výsledek LBGI a HBGI je dvojice bez ADRR

**ID:** `SYMBOL-638a9b9df3a1b340` · **Funkce:** `294–300` · **Původní název:** `test_calculate_lbgi_hbgi_returns_two_tuple_without_adrr`

**Příprava:** Funkce [`calculate_lbgi_hbgi`](../backend/glykemicka-knihovna.md#symbol-0041543ec434e3f6) nad 2,0; 20,0 a osmi hodnotami 6,0.

**Požadovaný assert contract:** Délka výsledku je 2.

**Meze:** Docstring odkazuje na samostatnou funkci ADRR a testy v `tests/test_adrr.py`; ty se zde nečetly. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-46d6c9d5a9904ea7"></a>
#### 23. Prázdný a neplatný vstup LBGI a HBGI

**ID:** `SYMBOL-46d6c9d5a9904ea7` · **Funkce:** `303–306` · **Původní název:** `test_lbgi_hbgi_empty_and_invalid`

**Příprava:** Funkce [`calculate_lbgi_hbgi`](../backend/glykemicka-knihovna.md#symbol-0041543ec434e3f6) nad prázdným seznamem a nad 0,0 a −1,0.

**Požadovaný assert contract:** Oba vstupy dají přesně (0,0; 0,0).

**Meze:** Komentář: neplatná čtení se přeskočí bez dělení nulou. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-ca40286f97d1a21b"></a>
#### 24. CONGA(1) střídavých hodnot

**ID:** `SYMBOL-ca40286f97d1a21b` · **Funkce:** `319–327` · **Původní název:** `test_conga1_alternating_values`

**Příprava:** Třináct hodinových čtení střídavě 5,0 a 7,0 mmol/l z `_hourly_rows`; funkce [`conga`](../backend/glykemicka-knihovna.md#symbol-b267800cb8f60911) s n = 1.

**Požadovaný assert contract:** `n_pairs == 12`; `conga_value` ≈ `round(statistics.stdev([2, −2] × 6), 3)` (tolerance 1e-9) a ≈ 2,089 (tolerance 0,001).

**Meze:** Docstring: 12 rozdílů ±2 mmol/l. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-678c8cfabeac692a"></a>
#### 25. CONGA konstantního signálu je nula

**ID:** `SYMBOL-678c8cfabeac692a` · **Funkce:** `330–333` · **Původní název:** `test_conga_constant_signal_is_zero`

**Příprava:** Třináct hodinových čtení 6,0 mmol/l; [`conga`](../backend/glykemicka-knihovna.md#symbol-b267800cb8f60911) s n = 1.

**Požadovaný assert contract:** `conga_value` ≈ 0,0.

**Meze:** Počet párů test nekontroluje. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-a951adc5e5f892cd"></a>
#### 26. Málo párů CONGA dá None

**ID:** `SYMBOL-a951adc5e5f892cd` · **Funkce:** `336–341` · **Původní název:** `test_conga_insufficient_pairs_returns_none`

**Příprava:** Pět hodinových čtení (5,0 a 7,0 střídavě); [`conga`](../backend/glykemicka-knihovna.md#symbol-b267800cb8f60911) s n = 1.

**Požadovaný assert contract:** `conga_value is None` a `n_pairs == 4`.

**Meze:** Docstring: pod 10 páry `None`. Hranici 10 párů test přímo nezkouší. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-11d4f89741b91940"></a>
#### 27. Lineární percentil

**ID:** `SYMBOL-11d4f89741b91940` · **Funkce:** `348–356` · **Původní název:** `test_percentile_linear_hand_computed`

**Příprava:** Funkce [`percentile_linear`](../backend/glykemicka-knihovna.md#symbol-750504bf18db05c0) nad [1, 2, 3, 4] a nad 1 až 10.

**Požadovaný assert contract:** p50 z [1, 2, 3, 4] ≈ 2,5; z 1 až 10 p10 ≈ 1,9, p90 ≈ 9,1, p0 ≈ 1,0 a p100 ≈ 10,0.

**Meze:** Docstring: index = p / 100 × (n − 1). Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-6f47a9546d11b80a"></a>
#### 28. Percentily AGP v jednom bloku

**ID:** `SYMBOL-6f47a9546d11b80a` · **Funkce:** `369–381` · **Původní název:** `test_agp_percentiles_hand_computed`

**Příprava:** Funkce [`agp_percentiles`](../backend/glykemicka-knihovna.md#symbol-cf78a637b6ffae25) nad řádky `_agp_rows()` s výchozími percentily.

**Požadovaný assert contract:** Jeden bod s `hour_minute == 0.0` a p5 ≈ 4,2, p25 ≈ 5,0, p50 ≈ 6,0, p75 ≈ 7,0 a p95 ≈ 7,8.

**Meze:** Docstring: blok 12 s jediným čtením se vynechá; test to dokládá jen délkou 1. Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-f5b32efa4c57c359"></a>
#### 29. Vlastní percentily AGP 10 a 90

**ID:** `SYMBOL-f5b32efa4c57c359` · **Funkce:** `384–391` · **Původní název:** `test_agp_percentiles_custom_10_90`

**Příprava:** Funkce [`agp_percentiles`](../backend/glykemicka-knihovna.md#symbol-cf78a637b6ffae25) nad `_agp_rows()` s percentily (10, 25, 50, 75, 90).

**Požadovaný assert contract:** První bod má p10 ≈ 4,4, p90 ≈ 7,6 a p50 ≈ 6,0.

**Meze:** Délku výsledku ani p25 a p75 test zde nekontroluje. Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-bc87f81a73ff8a9f"></a>
#### 30. AGP z prázdného vstupu

**ID:** `SYMBOL-bc87f81a73ff8a9f` · **Funkce:** `394–395` · **Původní název:** `test_agp_percentiles_empty`

**Příprava:** Funkce [`agp_percentiles`](../backend/glykemicka-knihovna.md#symbol-cf78a637b6ffae25) nad prázdným seznamem.

**Požadovaný assert contract:** Výsledek je prázdný seznam.

**Meze:** Bez dalších vstupů. Vazba: [CALC-AGP](../../medicina/statistiky.md).

<a id="symbol-ced44951bb313aea"></a>
#### 31. TDD po místním datu

**ID:** `SYMBOL-ced44951bb313aea` · **Funkce:** `406–417` · **Původní název:** `test_daily_tdd_groups_by_prague_local_date`

**Příprava:** Funkce [`daily_tdd_local`](../backend/isf.md#symbol-03e12726236d3b9d) bez parametru pásma nad třemi dávkami z `_dose`: 5,0 U `rapid` 9. 6. 2026 21:30 UTC, 4,0 U `rapid` 22:30 UTC a 20,0 U `long` 10. 6. 6:00 UTC.

**Požadovaný assert contract:** Výsledek je přesně {9. 6. 2026: 5,0; 10. 6. 2026: 24,0}.

**Meze:** Docstring počítá s pásmem Prague (CEST = UTC+2); výchozí pásmo funkce test nečte, viz reference [`daily_tdd_local`](../backend/isf.md#symbol-03e12726236d3b9d). Vazba: [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-993f295168f6d734"></a>
#### 32. TDD započte mixed, neznámý typ ne

**ID:** `SYMBOL-993f295168f6d734` · **Funkce:** `420–428` · **Původní název:** `test_daily_tdd_includes_mixed_but_excludes_unknown_types`

**Příprava:** Tři dávky 9. 6. 2026: 5,0 U `rapid`, 99,0 U `mixed` a 50,0 U s neznámým typem.

**Požadovaný assert contract:** Výsledek je přesně {9. 6. 2026: 104,0}.

**Meze:** Docstring odkazuje na GB-003. Vazba: [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-745f9ccfb70754a7"></a>
#### 33. Průměr TDD nepřekročí maximum dne

**ID:** `SYMBOL-745f9ccfb70754a7` · **Funkce:** `431–442` · **Původní název:** `test_avg_tdd_leq_max_daily_invariant`

**Příprava:** Tři dny po jedné dávce `rapid` 30,0, 20,0 a 10,0 U; [`daily_tdd_local`](../backend/isf.md#symbol-03e12726236d3b9d) a potom [`avg_tdd_from_daily`](../backend/isf.md#symbol-1e6c5a40504cc879).

**Požadovaný assert contract:** Průměr ≈ 20,0 U a není větší než největší denní součet.

**Meze:** Docstring odkazuje na dřívější chybu průměru vyššího než maximum dne. Vazba: [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-9b9dd348cef1cad4"></a>
#### 34. Průměr TDD z prázdné mapy

**ID:** `SYMBOL-9b9dd348cef1cad4` · **Funkce:** `445–446` · **Původní název:** `test_avg_tdd_empty`

**Příprava:** Funkce [`avg_tdd_from_daily`](../backend/isf.md#symbol-1e6c5a40504cc879) nad prázdným slovníkem.

**Požadovaný assert contract:** Výsledek je přesně 0,0.

**Meze:** Bez dalších vstupů. Vazba: [CALC-TDD-FALLBACK](../../medicina/isf.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-glucose-stats"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_glucose_stats.py` · **Umístění:** `1–446` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (REFACTOR 2026-06): záchranná síť pro `services/glucose_stats.py`; očekávání jsou ručně spočítaná a mají zachytit chování před extrakcí z `routers/export_report.py` a `routers/statistics.py`. Pokrývá GMI a převody jednotek, pásma TIR, TBR, TAR a TITR s hranicemi 3,0; 3,9; 10,0 a 13,9 mmol/l, průměr, výběrovou SD a CV, GRI se stropem 100 a zónami, LBGI a HBGI s celkovým N ve jmenovateli, CONGA, percentily AGP a TDD agregaci podle místního data. Importuje `math`, `statistics` jako `pystats`, `date`, `datetime`, `timezone`, `SimpleNamespace`, `pytest`, `services.glucose_stats` jako `gs` a z `utils.insulin_types` funkce `avg_tdd_from_daily` a `daily_tdd_local`. Modulová konstanta `BAND_VALUES` (10 hodnot v mmol/l) s komentářem ručního rozpisu do pásem. Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-8b70a908aab48a80"></a>
#### `setup_schema`

**ID:** `SYMBOL-8b70a908aab48a80` · **Umístění:** `36–38` · **Dekorátor:** ř. 35 · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen vrátí řízení; přepisuje stejnojmennou fixture z nečteného `conftest.py` (docstring: testy nepotřebují DB). Žádný případ ji nevolá.

<a id="symbol-86912383a154d2b8"></a>
#### `_kovatchev_r`

**ID:** `SYMBOL-86912383a154d2b8` · **Umístění:** `260–265` · **Role:** pomocná definice

Vstup: glykémie v mmol/l. Převede ji na mg/dl faktorem 18,0 a vrátí dvojici (f, r) s f = 1,509 × (ln(mg/dl) na 1,084 − 5,381) a r = 10 × f². Docstring: referenční výpočet podle vzorce z literatury. Bez účinků. Podle výskytu jména ve zdroji ho používá 2 z 34 případů modulu (č. 20, 21).

<a id="symbol-08283af980fc54d1"></a>
#### `_hourly_rows`

**ID:** `SYMBOL-08283af980fc54d1` · **Umístění:** `313–316` · **Role:** pomocná definice

Vstup: seznam hodnot v mmol/l. Vrátí řádky `SimpleNamespace` s časem 1. 6. 2026 v hodinu = index (UTC) a hodnotou; přes `replace(hour=i)` funguje jen pro nejvýš 24 hodnot. Bez účinků. Podle výskytu jména ve zdroji ho používá 3 z 34 případů modulu (č. 24, 25, 26).

<a id="symbol-7f64ef751127e8c1"></a>
#### `_agp_rows`

**ID:** `SYMBOL-7f64ef751127e8c1` · **Umístění:** `359–366` · **Role:** pomocná definice

Bez vstupů vrátí pět řádků 1. 6. 2026 0:00–0:04 UTC s hodnotami 4,0 až 8,0 mmol/l a jeden řádek v 1:00 s 9,9 mmol/l. Docstring: osamocené čtení v bloku 12 se má přeskočit (nejméně 2 čtení na blok). Bez účinků. Podle výskytu jména ve zdroji ho používá 2 z 34 případů modulu (č. 28, 29).

<a id="symbol-2f41120955246f7e"></a>
#### `_dose`

**ID:** `SYMBOL-2f41120955246f7e` · **Umístění:** `402–403` · **Role:** pomocná definice

Vstupy: čas UTC, množství v U a typ inzulinu. Vrátí `SimpleNamespace` s `timestamp`, `amount` a `insulin_type`. Bez účinků. Podle výskytu jména ve zdroji ho používá 3 z 34 případů modulu (č. 31, 32, 33).

## Modul 5: `test_hypo_gap_guard.py`

**Zdroj:** `backend/tests/test_hypo_gap_guard.py`

Serverový modul (AUDIT-FIX 2026-07, kap. 2) testuje dělení hypo epizod reportu v [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) při výpadku senzoru: mezera v datech nesmí spojit dvě hypo epizody do jedné falešně dlouhé. Čtení jsou objekty `SimpleNamespace` z `_r` s časem z `_t` (15. 7. 2026, UTC) a glykémií v mmol/l; trvání epizody je v minutách. Komentáře v případech popisují pozdější změny vážení trvání (B20.1, B21.1, R5, OPR-2, OPR-3). Jde o historii očekávání; prahy epizod stránka nehodnotí. Databázi modul nepotřebuje. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul přepisuje fixture `setup_schema` na prázdnou.

### Dohledatelné test cases

<a id="symbol-08b1ea6ce0b5be13"></a>
#### 1. Konstanta mezery hypo epizod

**ID:** `SYMBOL-08b1ea6ce0b5be13` · **Funkce:** `33–34` · **Původní název:** `test_gap_guard_constant`

**Příprava:** Konstanta `HYPO_GAP_MAX_MIN` z `routers.export_report`.

**Požadovaný assert contract:** `HYPO_GAP_MAX_MIN == 25`.

**Meze:** Jak a kde se konstanta v detekci používá, test neověřuje; případ 5 podle docstringu pracuje s jinou mezí výpadku. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-e36024ccc6f13cd3"></a>
#### 2. Výpadek 150 min nevytvoří jednu dlouhou epizodu

**ID:** `SYMBOL-e36024ccc6f13cd3` · **Funkce:** `37–50` · **Původní název:** `test_sensor_gap_does_not_merge_into_150min_episode`

**Příprava:** Čtení 0:50 5,5; 1:00 3,7; 3:30 3,8 a 3:35 5,0 mmol/l; funkce [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a).

**Požadovaný assert contract:** Seznam epizod je prázdný (a tedy žádná nemá 100 min a víc).

**Meze:** Docstring: obě podprahová čtení jsou osamocené body bez 15 min; dřív vznikla jedna falešná epizoda kolem 150 min. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-c01f498e44fb2691"></a>
#### 3. Výpadek rozdělí dva krátké běhy na dvě epizody

**ID:** `SYMBOL-c01f498e44fb2691` · **Funkce:** `53–79` · **Původní název:** `test_sensor_gap_splits_into_two_short_episodes`

**Příprava:** Dva běhy po čtyřech čteních po 5 min: 1:00–1:15 (3,7; 3,6; 3,7; 3,8) a 3:30–3:45 (3,8; 3,7; 3,6; 3,7), potom 3:50 5,0 mmol/l; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a).

**Požadovaný assert contract:** Dvě epizody; první má `duration_min == 25`, druhá `20`; první má `konec_pozorovan is False`; obě kratší než 60 min; nadir obou je 3,6 mmol/l.

**Meze:** Docstring mluví o dvou epizodách po 15 min, kód požaduje 25 a 20 min; komentáře popisují změnu vážení trvání (B20.1, R5). Platí kód. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-46b0a05feaa744a0"></a>
#### 4. Souvislý běh se detekuje dál

**ID:** `SYMBOL-46b0a05feaa744a0` · **Funkce:** `82–92` · **Původní název:** `test_continuous_15min_episode_still_detected`

**Příprava:** Čtyři čtení 3,7 mmol/l po 5 min od 1:00 a 1:20 5,0; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a).

**Požadovaný assert contract:** Jedna epizoda s `duration_min == 25`, nadirem 3,7 a `level == 1`.

**Meze:** Docstring uvádí epizodu 4 × 5 min = 15 min, kód požaduje trvání 25 min; komentář vysvětluje vážení podle B20.1. Platí kód. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-8d5a95a2128eb9bd"></a>
#### 5. Mezera 20 min je výpadek a krátké části nejsou epizoda

**ID:** `SYMBOL-8d5a95a2128eb9bd` · **Funkce:** `95–114` · **Původní název:** `test_mezera_20min_je_vypadek_a_casti_pod_15min_nejsou_epizoda`

**Příprava:** Čtení 1:00 3,7; 1:20 3,6; 1:25 3,7 a 1:30 5,0 mmol/l; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a).

**Požadovaný assert contract:** Seznam epizod je prázdný.

**Meze:** Docstring: výpadek je mezera nad 16 min (`VYPADEK_MIN`), mezera 20 min proto epizodu rozdělí. Komentář u čtení 1:20 ji ale označuje „v toleranci“. Platí kód. Hodnotu `VYPADEK_MIN` test nečte. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-b1630bf386d19567"></a>
#### 6. Úroveň 2 se určí zvlášť pro každou část

**ID:** `SYMBOL-b1630bf386d19567` · **Funkce:** `117–127` · **Původní název:** `test_level2_episode_after_gap_split`

**Příprava:** Čtyři čtení 3,5 po 5 min od 1:00, čtyři čtení 2,8 po 5 min od 3:00 a 3:20 5,0 mmol/l; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a).

**Požadovaný assert contract:** Dvě epizody; první `level == 1`, druhá `level == 2`.

**Meze:** Docstring: úroveň 2 = nadir pod 3,0. Trvání ani nadir zde test nekontroluje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-hypo-gap-guard"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_hypo_gap_guard.py` · **Umístění:** `1–127` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (AUDIT-FIX 2026-07, kap. 2): výpadek senzoru, tedy mezera nad `HYPO_GAP_MAX_MIN` = 25 min mezi po sobě jdoucími podprahovými čteními, nesmí spojit dvě hypo epizody do jedné falešně dlouhé; akceptační scénář 3,7 v 1:00, výpadek a 3,8 ve 3:30 má dát dvě nebo žádnou epizodu, ne jednu 150minutovou. Importuje `datetime`, `timedelta`, `timezone`, `SimpleNamespace`, `pytest` a z `routers.export_report` konstantu `HYPO_GAP_MAX_MIN` a funkci `detect_hypo_events`. Nemá `pytestmark`, modulové konstanty ani asynchronní testy.

<a id="symbol-7eff266433f57902"></a>
#### `setup_schema`

**ID:** `SYMBOL-7eff266433f57902` · **Umístění:** `20–22` · **Dekorátor:** ř. 19 · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen vrátí řízení; přepisuje stejnojmennou fixture z nečteného `conftest.py` (docstring: testy nepotřebují DB). Žádný případ ji nevolá.

<a id="symbol-68fd06dd54bdaa6a"></a>
#### `_r`

**ID:** `SYMBOL-68fd06dd54bdaa6a` · **Umístění:** `25–26` · **Role:** pomocná definice

Vstupy: čas a hodnota v mmol/l. Vrátí `SimpleNamespace` s `timestamp` a `value`. Bez účinků. Podle výskytu jména ve zdroji ho používá 5 z 6 případů modulu (č. 2, 3, 4, 5, 6).

<a id="symbol-df8064e1a893a952"></a>
#### `_t`

**ID:** `SYMBOL-df8064e1a893a952` · **Umístění:** `29–30` · **Role:** pomocná definice

Vstupy: hodina a minuta. Vrátí 15. 7. 2026 v zadaný čas, UTC. Bez účinků. Podle výskytu jména ve zdroji ho používá 5 z 6 případů modulu (č. 2, 3, 4, 5, 6).

## Modul 6: `test_hypo_risk_oba_senzory_o1_2026_09_25.py`

**Zdroj:** `backend/tests/test_hypo_risk_oba_senzory_o1_2026_09_25.py`

Serverový modul (rozhodnutí O1 → c, 25. 9. 2026) testuje výběr hodnoty CGM pro hypo-risk skóre, když priorita senzoru není nastavená a čerstvá data mají dva senzory: skóre má vidět nejnižší čerstvou hodnotu. S nastavenou prioritou se podle docstringu nic nemění. Čtyři databázové případy volají skutečné [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799), čtyři případy volají čistou funkci [`select_for_alarm`](../backend/cgm-zdroje.md#symbol-6fd7dfff1802899b) s pevným `NOW` = 25. 9. 2026 3:00 UTC. Glykémie je v mmol/l, stáří čtení v minutách. Alarmovou cestu stránka jen popisuje; práh čerstvosti a skóre nehodnotí. Příprava závisí na fixture `db` a `test_user` z `backend/tests/conftest.py`; ten patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-d9492c71d8b2b2b9"></a>
#### 1. Bez priority vezme skóre nižší čerstvou hodnotu

**ID:** `SYMBOL-d9492c71d8b2b2b9` · **Funkce:** `71–84` · **Původní název:** `test_priorita_nenastavena_libre_5_5_dexcom_3_2_skore_bere_3_2`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. `_setup` bez preference (profil uživatele se nevloží) a čtení `_libre_55_dexcom_32`; potom [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799).

**Požadovaný assert contract:** `cgm_value == 3.2`, `cgm_trend` je `falling` nebo `rapidly_falling` a `score` ≥ 35.

**Meze:** Docstring mluví o výchozím profilu; test profil nevkládá vůbec. Trend má podle zprávy aserce pocházet z řady Dexcomu. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-79f2b9b0193a2c4c"></a>
#### 2. Uložený režim latest se chová jako nenastavená priorita

**ID:** `SYMBOL-79f2b9b0193a2c4c` · **Funkce:** `87–94` · **Původní název:** `test_vyslovne_latest_se_chova_stejne`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. Profil s `LATEST` (`mode` = `latest`) a čtení `_libre_55_dexcom_32`; [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799).

**Požadovaný assert contract:** `cgm_value == 3.2`.

**Meze:** Trend ani skóre zde test nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-3fa3d1cda8315414"></a>
#### 3. S prioritou Dexcom bere skóre Dexcom

**ID:** `SYMBOL-3fa3d1cda8315414` · **Funkce:** `97–109` · **Původní název:** `test_s_prioritou_dexcom_beze_zmeny`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. Profil s `PREFER_DEXCOM`; Dexcom 5,5 před 1 a 6 min, Libre 3,2 před 0,5 min a 3,6 před 3 min; [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799).

**Požadovaný assert contract:** `cgm_value == 5.5`.

**Meze:** Docstring: K2-1 beze změny. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-b520eeafed43b92e"></a>
#### 4. Bez priority a s jedním čerstvým senzorem platí ten jeden

**ID:** `SYMBOL-b520eeafed43b92e` · **Funkce:** `112–124` · **Původní název:** `test_priorita_nenastavena_jen_jeden_cerstvy`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. Bez preference; Libre 5,5 před 0,5 min a 5,6 před 2 min, Dexcom 3,2 před 18 min; [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799).

**Požadovaný assert contract:** `cgm_value == 5.5`.

**Meze:** Docstring odkazuje na DK2 bod 3. Práh čerstvosti test nečte. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-b537eda6ce0fbe47"></a>
#### 5. Výběr pro alarm bez priority vrátí minimum

**ID:** `SYMBOL-b537eda6ce0fbe47` · **Funkce:** `139–144` · **Původní název:** `test_select_for_alarm_bez_priority_dva_cerstve_vraci_minimum`

**Příprava:** Čistá funkce [`select_for_alarm`](../backend/cgm-zdroje.md#symbol-6fd7dfff1802899b) s preferencí `None` a `now=NOW`; řádky `_Row` Libre 5,0 před 1 min a Dexcom 3,2 před 4 min.

**Požadovaný assert contract:** Výsledek není `None`, má `value == 3.2` a `source_id == "dexcom_share"`.

**Meze:** `_Row` atribut `source_id` nemá; vrácený objekt tedy vytváří testovaný kód (podle reference [`select_for_alarm`](../backend/cgm-zdroje.md#symbol-6fd7dfff1802899b)). Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-f51e97625ca479c8"></a>
#### 6. Výběr pro alarm přijme jednorázový generátor

**ID:** `SYMBOL-f51e97625ca479c8` · **Funkce:** `147–151` · **Původní název:** `test_select_for_alarm_bez_priority_generator_se_nevycerpa`

**Příprava:** Stejné dva řádky jako v případu 5, ale jako generátor; preference `csp.DEFAULT_PREFERENCE`.

**Požadovaný assert contract:** Výsledek není `None` a má `value == 3.2`.

**Meze:** Název říká „bez priority“, test ale předává `DEFAULT_PREFERENCE`; její hodnotu test nečte. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-e722909c43a2eee5"></a>
#### 7. Výběr pro alarm: starý druhý senzor nerozhoduje

**ID:** `SYMBOL-e722909c43a2eee5` · **Funkce:** `154–157` · **Původní název:** `test_select_for_alarm_bez_priority_stary_druhy_nerozhoduje`

**Příprava:** Preference `None`; Libre 5,0 před 1 min a Dexcom 3,2 před 16 min.

**Požadovaný assert contract:** Výsledek není `None` a má `value == 5.0`.

**Meze:** Práh čerstvosti test nečte; 16 min je jediná zkoušená hodnota. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-2954f0c029b6f44f"></a>
#### 8. Výběr pro alarm s prioritou Dexcom

**ID:** `SYMBOL-2954f0c029b6f44f` · **Funkce:** `160–163` · **Původní název:** `test_select_for_alarm_s_prioritou_beze_zmeny`

**Příprava:** Preference [`CgmSourcePreference`](../backend/cgm-zdroje.md#symbol-ef50f1511d574554) s `mode=csp.MODE_PREFER` a `preferred="dexcom_share"`; Libre 3,2 před 0 min a Dexcom 5,5 před 1 min.

**Požadovaný assert contract:** Hodnota výsledku je 5,5.

**Meze:** Bez kontroly na `None`: prázdný výsledek by skončil chybou atributu. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-hypo-risk-oba-senzory-o1-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_hypo_risk_oba_senzory_o1_2026_09_25.py` · **Umístění:** `1–163` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (O1 → c, 25. 9. 2026): při nenastavené prioritě a dvou čerstvých senzorech vidí hypo-risk nejnižší čerstvou hodnotu jako před V1. Podle docstringu majitel rozhodl, že aplikace při dvou známých senzorech s čerstvými daty (≤ 15 min) bez priority alarmuje z obou (DK5) a zeptá se na prioritu; na backendu bere hypo-risk minimum z čerstvých zdrojů a s nastavenou prioritou se nic nemění (K2-1, DK2). Zdůvodnění: po V1 režim „nejnovější“ bral jen nejnovější bod, takže hypo viditelná jen na Dexcomu se do skóre nedostala. Citace majitele se zde neopisují. Docstring dále uvádí, že `calculate_risk_score` volá i `tasks/risk_monitor.py` a `GET /statistics/hypo-risk`; to se zde nečetlo. Importuje `datetime`, `timedelta`, `timezone`, [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55), `UserProfile`, `calculate_risk_score` a `services.cgm_source_priority` jako `csp`. Modulové konstanty `PREFER_DEXCOM`, `LATEST`, čítač `_seq` a `NOW` (25. 9. 2026 3:00 UTC). Nemá `pytestmark`; čtyři databázové případy jsou asynchronní bez dekorátoru a spouští je `asyncio_mode = auto` z `backend/pytest.ini`.

<a id="symbol-611addf82ee4339c"></a>
#### `_now`

**ID:** `SYMBOL-611addf82ee4339c` · **Umístění:** `30–31` · **Role:** pomocná definice

Vrátí skutečný aktuální čas UTC; výsledek závisí na hodinách stroje. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nevolá přímo; používají ho helpery [`_reading`](#symbol-2b8bbfdc6206c6e9).

<a id="symbol-2b8bbfdc6206c6e9"></a>
#### `_reading`

**ID:** `SYMBOL-2b8bbfdc6206c6e9` · **Umístění:** `37–46` · **Role:** pomocná definice

Vstupy: ID uživatele, hodnota v mmol/l, stáří v minutách a zdroj. Zvýší modulový čítač `_seq` a vrátí neuložený [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) s časem `_now()` minus stáří, `is_calibration=False` a idempotenčním klíčem z předpony `o1-`, prvních šesti znaků zdroje, čítače a stáří v sekundách. Účinek: jen změna čítače modulu. Podle výskytu jména ve zdroji ho používá 2 z 8 případů modulu (č. 3, 4); dále helpery [`_libre_55_dexcom_32`](#symbol-6408e6e69315cae1).

<a id="symbol-18b8267b0dc84fe2"></a>
#### `_setup`

**ID:** `SYMBOL-18b8267b0dc84fe2` · **Umístění:** `49–54` · **Role:** pomocná definice

Asynchronní helper: vstupy session, ID uživatele, preference a čtení. Když preference není `None`, přidá `UserProfile` s `data_source_preferences`; jinak profil nevloží. Přidá čtení a provede `flush` (bez commitu). Účinek: zápis do testovací session. Podle výskytu jména ve zdroji ho používá 4 z 8 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-6408e6e69315cae1"></a>
#### `_libre_55_dexcom_32`

**ID:** `SYMBOL-6408e6e69315cae1` · **Umístění:** `57–66` · **Role:** pomocná definice

Vstup: ID uživatele. Vrátí šest čtení `_reading`: Libre 5,5 mmol/l před 0,5; 2 a 4 min a Dexcom 3,2 před 3 min, 3,8 před 8 min a 4,4 před 13 min. Docstring: modelová noc s Libre „à 1 min“ a klesajícím Dexcomem „à 5 min“. Odstupy čtení Libre jsou ale 1,5 a 2 min. Platí kód. Bez účinků. Podle výskytu jména ve zdroji ho používá 2 z 8 případů modulu (č. 1, 2).

<a id="symbol-0968603ceb124691"></a>
#### `_Row`

**ID:** `SYMBOL-0968603ceb124691` · **Umístění:** `132–136` · **Role:** pomocná definice

Minimální řádek pro čistou funkci `select_for_alarm` s atributy `source`, `value` a `timestamp`. Podle výskytu jména ve zdroji ho používá 4 z 8 případů modulu (č. 5, 6, 7, 8).

<a id="symbol-e3ba990736086c42"></a>
#### `_Row.__init__`

**ID:** `SYMBOL-e3ba990736086c42` · **Umístění:** `133–136` · **Role:** pomocná definice · **Vlastník:** [`_Row`](#symbol-0968603ceb124691)

Vstupy: zdroj, hodnota v mmol/l a stáří v minutách. Uloží zdroj a hodnotu a čas = modulové `NOW` minus stáří.

## Modul 7: `test_hypo_risk_priorita_2026_09_25.py`

**Zdroj:** `backend/tests/test_hypo_risk_priorita_2026_09_25.py`

Serverový modul (25. 9. 2026, rozhodnutí K2-1, K3-1 a DK2) testuje, že hypo-risk skóre (M153) bere hodnotu podle prioritního senzoru a na druhý senzor přejde jen bez čerstvých dat prioritního. Pět databázových případů volá skutečné [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799) nad čteními se stářím vůči skutečnému aktuálnímu času. Glykémie je v mmol/l, stáří v minutách. Alarmovou cestu stránka jen popisuje; práh čerstvosti a skóre nehodnotí. Příprava závisí na fixture `db` a `test_user` z `backend/tests/conftest.py`; ten patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-c71f22ad4f3152a5"></a>
#### 1. Čerstvý prioritní Dexcom: skóre nebere Libre 3,2

**ID:** `SYMBOL-c71f22ad4f3152a5` · **Funkce:** `53–74` · **Původní název:** `test_prioritni_dexcom_cerstvy_skore_nebere_libre_3_2`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. Profil s `PREFER_DEXCOM`; Dexcom 5,5 před 1, 6 a 11 min, Libre 3,2 před 0,5 min, 3,6 před 3 min a 4,0 před 6 min; [`calculate_risk_score`](../backend/statistiky-signaly-trendy.md#symbol-1342e7da0ddd6799).

**Požadovaný assert contract:** `cgm_value == 5.5`, `cgm_trend == "stable"` a žádný z `contributing_factors` neobsahuje text `CGM`.

**Meze:** Docstring případu ho označuje za modelovou situaci K3-1; modulový docstring tutéž situaci (prioritní Dexcom 5,5, Libre 3,2) uvádí u DK2 jako vědomý důsledek. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-57543355a3459abe"></a>
#### 2. Prioritní Dexcom 20 min bez dat: skóre jede podle Libre

**ID:** `SYMBOL-57543355a3459abe` · **Funkce:** `77–92` · **Původní název:** `test_prioritni_dexcom_20_min_stary_skore_bere_libre`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. `PREFER_DEXCOM`; Dexcom 5,5 před 20 a 25 min, Libre 3,2 před 0,5 min, 3,6 před 3 min a 4,0 před 6 min.

**Požadovaný assert contract:** `cgm_value == 3.2`, `cgm_trend` je `falling` nebo `rapidly_falling` a `score` ≥ 35.

**Meze:** Docstring: K3-1, prioritní senzor mlčí přes 15 min. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-af25f9832f74bac4"></a>
#### 3. Prioritní Dexcom 16 min starý už neplatí

**ID:** `SYMBOL-af25f9832f74bac4` · **Funkce:** `95–107` · **Původní název:** `test_prioritni_dexcom_16_min_stary_je_vypadek`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. `PREFER_DEXCOM`; Dexcom 5,5 před 16 min, Libre 3,2 před 0,5 min a 3,4 před 3 min.

**Požadovaný assert contract:** `cgm_value == 3.2`.

**Meze:** Docstring: hranice 15 min a 16 min je ještě v 20minutovém okně dotazu; okno dotazu test nečte. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-a5cfe348bc9a6f57"></a>
#### 4. Jediný senzor platí, i když není prioritní

**ID:** `SYMBOL-a5cfe348bc9a6f57` · **Funkce:** `110–121` · **Původní název:** `test_jen_jeden_senzor_plati_bez_ohledu_na_prioritu`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. `PREFER_DEXCOM`, ale jen Libre 3,1 před 1 min a 3,5 před 4 min.

**Požadovaný assert contract:** `cgm_value == 3.1` a `score` ≥ 35.

**Meze:** Docstring odkazuje na DK2. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

<a id="symbol-2550d9b2eaa28939"></a>
#### 5. Prioritní Libre s hypo se ve skóre projeví

**ID:** `SYMBOL-2550d9b2eaa28939` · **Funkce:** `124–135` · **Původní název:** `test_prioritni_libre_hypo_se_hlasi`

**Příprava:** Asynchronní případ bez dekorátoru; pytest ho spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. Preference `prefer` s `preferred` = `libre_linkup`; Dexcom 5,5 před 1 min, Libre (zdroj `libre_api`) 3,2 před 2 min a 3,6 před 5 min.

**Požadovaný assert contract:** `cgm_value == 3.2`.

**Meze:** Preference nese ID `libre_linkup`, čtení zdroj `libre_api`; převod zdroje na ID provádí [`source_id_for_reading`](../backend/cgm-zdroje.md#symbol-2da24cade9439f8a) (zde nečteno). Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-HYPO-RISK-SCORE](../../medicina/rizikove-skore-a-nocni-vzorec.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-hypo-risk-priorita-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_hypo_risk_priorita_2026_09_25.py` · **Umístění:** `1–135` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (rozhodnutí K2-1, K3-1 a DK2, odkaz na ROZHODNUTI-FINAL.md): hypo-risk skóre (M153, id 11) jede podle prioritního senzoru stejně jako obrazovka; „mám data“ znamená poslední bod nejvýš 15 min starý; prioritní senzor bez dat 15 min znamená přechod na druhý. Docstring uvádí vědomý důsledek DK2: při prioritním Dexcomu 5,5 a Libre 3,2 alarm GlucoBite nepřijde a hlavní alarmy zajišťuje aplikace senzoru (DK1). Dřív (do 25. 9. 2026) skóre bralo nejnižší čerstvou hodnotu napříč senzory (`worst_case_per_source`). Citace majitele se zde neopisují. Importuje `datetime`, `timedelta`, `timezone`, [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55), `UserProfile` a `calculate_risk_score`. Modulové konstanty `PREFER_DEXCOM` a čítač `_seq`. Nemá `pytestmark`; pět případů je asynchronních bez dekorátoru a spouští je `asyncio_mode = auto` z `backend/pytest.ini`.

<a id="symbol-82ed78cbbb15ce9c"></a>
#### `_now`

**ID:** `SYMBOL-82ed78cbbb15ce9c` · **Umístění:** `27–28` · **Role:** pomocná definice

Vrátí skutečný aktuální čas UTC; výsledek závisí na hodinách stroje. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nevolá přímo; používají ho helpery [`_reading`](#symbol-49581e3209af13fb).

<a id="symbol-49581e3209af13fb"></a>
#### `_reading`

**ID:** `SYMBOL-49581e3209af13fb` · **Umístění:** `34–43` · **Role:** pomocná definice

Vstupy: ID uživatele, hodnota v mmol/l, stáří v minutách a zdroj. Zvýší modulový čítač `_seq` a vrátí neuložený [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) s časem `_now()` minus stáří, `is_calibration=False` a idempotenčním klíčem z předpony `hr-`, prvních šesti znaků zdroje, čítače a stáří v sekundách. Účinek: jen změna čítače modulu. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-078803ef17f586e7"></a>
#### `_setup`

**ID:** `SYMBOL-078803ef17f586e7` · **Umístění:** `46–50` · **Role:** pomocná definice

Asynchronní helper: vstupy session, ID uživatele, preference a čtení. Vždy přidá `UserProfile` s `data_source_preferences`, přidá čtení a provede `flush` (bez commitu). Účinek: zápis do testovací session. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

## Modul 8: `test_libre_poller_no_sensor_2026_08.py`

**Zdroj:** `backend/tests/test_libre_poller_no_sensor_2026_08.py`

Serverový modul (16. 8. 2026) testuje v [`LibreLinkUpPoller`](../backend/libre-server.md#symbol-3dd2ea3a4d06ef0e) rozdíl mezi chybou a normálním stavem: bez senzoru a s odpovědí 4xx na `/graph` má poller mlčet, se senzorem nebo při 5xx a chybě sítě hlásit chybu, token cache zahazovat jen u chyb přihlášení. Watchdog [`_check_ingest_health`](../backend/sber-planovane-ulohy.md#symbol-f69ac7b6ff16ff94) v `tasks.libre_sync` má hlásit `libre.ingest_stale`, když senzor je a data netečou. Síť a databázi nahrazují falešné objekty a metody z helperu `_make_poller`; čas se počítá od skutečného aktuálního času UTC. Alarmovou cestu stránka jen popisuje. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-bfeb27c7308053ea"></a>
#### 1. Chyba LibreLinkUp nese fázi a stav

**ID:** `SYMBOL-bfeb27c7308053ea` · **Funkce:** `159–164` · **Původní název:** `test_llu_error_carries_stage_and_status`

**Příprava:** Výjimka [`_LluError`](../backend/libre-server.md#symbol-9ae6eecc9a23505a) s kódem `graph_http_400`, `stage="graph"` a `status=400`.

**Požadovaný assert contract:** `code == "graph_http_400"`, dvojice (`stage`, `status`) == (`graph`, 400) a `str(e) == "graph_http_400"`.

**Meze:** Docstring: bez fáze a stavu nešlo chybu v logu vyšetřit. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3fc8991819c3d647"></a>
#### 2. Bez senzoru a s 4xx na graf poller mlčí

**ID:** `SYMBOL-3fc8991819c3d647` · **Funkce:** `170–184` · **Dekorátor:** ř. 169 · **Původní název:** `test_no_sensor_plus_graph_4xx_is_not_an_error`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `_make_poller` se `sensor=None` a `/graph` vyhazuje `_LluError("graph_http_400", stage="graph", status=400)`; volá [`LibreLinkUpPoller.sync_from_db`](../backend/libre-server.md#symbol-4b7ce0130e05b1d8) pro uživatele 1.

**Požadovaný assert contract:** `status == "no_sensor_no_graph"`, `reason == "graph_http_400"`, `sensor_present is False`; `libre.fetch_failed` není mezi chybovými událostmi a `libre.sync.no_sensor_no_graph` je mezi informačními.

**Meze:** Scénář A z docstringu. Jen falešné síťové metody, žádné skutečné volání Abbott. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d0bab34a26a8e65a"></a>
#### 3. Se senzorem a 4xx na graf poller hlásí chybu

**ID:** `SYMBOL-d0bab34a26a8e65a` · **Funkce:** `190–211` · **Dekorátor:** ř. 189 · **Původní název:** `test_active_sensor_plus_graph_4xx_still_screams`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `_make_poller` se senzorem `sn` = `SN-1` a časem aktivace před 2 dny vůči skutečnému `_now()`; `/graph` vyhazuje `graph_http_400` se stavem 400.

**Požadovaný assert contract:** `status == "error"`, `stage == "graph"`, `sensor_present is True`; `libre.fetch_failed` je mezi chybovými událostmi a první takový záznam má `reason` `graph_http_400`, `stage` `graph` a `status` 400.

**Meze:** Scénář B. Komentář: čas aktivace se počítá od skutečného teď, protože se zmrazeným datem by senzor po zhruba 14 dnech pro kód expiroval. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-8afe716c8a422a0d"></a>
#### 4. Bez senzoru a s 5xx na graf je to chyba

**ID:** `SYMBOL-8afe716c8a422a0d` · **Funkce:** `217–225` · **Dekorátor:** ř. 216 · **Původní název:** `test_no_sensor_plus_graph_5xx_is_still_an_error`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `sensor=None`, `/graph` vyhazuje `graph_http_503` se stavem 503.

**Požadovaný assert contract:** `status == "error"` a `libre.fetch_failed` je mezi chybovými událostmi.

**Meze:** Scénář C. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-4dfa617927df1d03"></a>
#### 5. Bez senzoru a s chybou sítě je to chyba

**ID:** `SYMBOL-4dfa617927df1d03` · **Funkce:** `229–236` · **Dekorátor:** ř. 228 · **Původní název:** `test_no_sensor_plus_network_error_is_still_an_error`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `sensor=None`, `/graph` vyhazuje `OSError("connection reset")`.

**Požadovaný assert contract:** `status == "error"`, `reason == "OSError"` a `libre.fetch_failed` je mezi chybovými událostmi.

**Meze:** Scénář C. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-644a0b1090d85216"></a>
#### 6. Selhání dotazu na spojení se neztiší

**ID:** `SYMBOL-644a0b1090d85216` · **Funkce:** `240–255` · **Dekorátor:** ř. 239 · **Původní název:** `test_connections_failure_is_never_silenced`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `sensor=None`; `_get_connections` instance se nahradí vnořenou funkcí `_boom`, která vyhodí `_LluError("connections_http_400", stage="connections", status=400)`.

**Požadovaný assert contract:** `status == "error"`, `stage == "connections"` a `libre.fetch_failed` je mezi chybovými událostmi.

**Meze:** Docstring: selhání před `/graph` znamená, že o senzoru nic nevíme. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-6231c6b4d4357ad6"></a>
#### 7. Jiná než přihlašovací chyba token cache nezahodí

**ID:** `SYMBOL-6231c6b4d4357ad6` · **Funkce:** `261–269` · **Dekorátor:** ř. 260 · **Původní název:** `test_non_auth_failure_keeps_token_cache`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `sensor=None`, `/graph` vyhazuje `graph_http_400`; po [`LibreLinkUpPoller.sync_from_db`](../backend/libre-server.md#symbol-4b7ce0130e05b1d8) se čte `llu._auth_cache`.

**Požadovaný assert contract:** Uživatel 1 je v `llu._auth_cache`.

**Meze:** Výsledek synchronizace test nečte. Cache vyprázdní předem `_clean_caches`. Docstring: jinak by trvalý 400 vynutil plné přihlášení každých 60 s. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-9401d5b4335b4365"></a>
#### 8. Přihlašovací chyba token cache zahodí

**ID:** `SYMBOL-9401d5b4335b4365` · **Funkce:** `273–280` · **Dekorátor:** ř. 272 · **Původní název:** `test_auth_failure_drops_token_cache`

**Příprava:** Asynchronní případ s dekorátorem `@pytest.mark.asyncio`. `sensor=None`, `/graph` vyhazuje [`_LluAuthError`](../backend/libre-server.md#symbol-aaf92409cedefb75) `graph_http_403` se stavem 403.

**Požadovaný assert contract:** Uživatel 1 není v `llu._auth_cache`.

**Meze:** Výsledek synchronizace test nečte. Komentář: opakování po chybě přihlášení skončí stejnou výjimkou. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b928a1dca2e86637"></a>
#### 9. Watchdog hlásí, když senzor je a data netečou

**ID:** `SYMBOL-b928a1dca2e86637` · **Funkce:** `295–305` · **Původní název:** `test_ingest_stale_fires_when_sensor_is_on_but_nothing_flows`

**Příprava:** `_health`; [`_check_ingest_health`](../backend/sber-planovane-ulohy.md#symbol-f69ac7b6ff16ff94) pro uživatele 1 s výsledkem `ok` v čase `NOW`, potom s chybou (`graph_http_400`, `stage` `graph`, `sensor_present` True) v čase `NOW` + `INGEST_STALE_AFTER_SEC` + 60 s.

**Požadovaný assert contract:** `libre.ingest_stale` je mezi chybovými událostmi `libre_sync.logger`.

**Meze:** Hodnotu `INGEST_STALE_AFTER_SEC` test nečte. Scénář E. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c1d3508d13cf1ff8"></a>
#### 10. Watchdog mlčí bez senzoru

**ID:** `SYMBOL-c1d3508d13cf1ff8` · **Funkce:** `308–318` · **Původní název:** `test_ingest_stale_is_silent_when_no_sensor_is_attached`

**Příprava:** Jako případ 9, ale druhý výsledek je `no_sensor_no_graph` se `sensor_present` False.

**Požadovaný assert contract:** `libre.ingest_stale` mezi chybovými událostmi není.

**Meze:** Docstring: bez senzoru data přijít nemají. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-04364478231ac5ed"></a>
#### 11. Po návratu senzoru běží lhůta watchdogu znovu

**ID:** `SYMBOL-04364478231ac5ed` · **Funkce:** `321–337` · **Původní název:** `test_ingest_stale_clock_restarts_after_sensor_returns`

**Příprava:** `ok` v čase `NOW`; `no_sensor_no_graph` po 7 dnech; chyba se senzorem (`stage` `graph`) o 60 s později.

**Požadovaný assert contract:** `libre.ingest_stale` mezi chybovými událostmi není.

**Meze:** Docstring: po týdnu na Dexcomu nemá watchdog vystřelit hned v první minutě na Libre. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ee601dfcf2f1cfb0"></a>
#### 12. Hlášení watchdogu je omezené

**ID:** `SYMBOL-ee601dfcf2f1cfb0` · **Funkce:** `340–350` · **Původní název:** `test_ingest_stale_is_throttled`

**Příprava:** `ok` v čase `NOW`; potom pětkrát chyba se senzorem po 60 s od `NOW` + `INGEST_STALE_AFTER_SEC` + 60 s.

**Požadovaný assert contract:** `libre.ingest_stale` je mezi chybovými událostmi právě jednou.

**Meze:** Délku omezení test nečte; zkouší jen pět tiků po 60 s. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b994a67c2cec8485"></a>
#### 13. Úspěch spustí novou lhůtu watchdogu

**ID:** `SYMBOL-b994a67c2cec8485` · **Funkce:** `353–365` · **Původní název:** `test_ingest_success_clears_stale_state`

**Příprava:** `ok` v čase `NOW`; chyba se senzorem v čase `late` = `NOW` + `INGEST_STALE_AFTER_SEC` + 60 s; `ok` v `late` + 1 min; znovu chyba v `late` + 2 min.

**Požadovaný assert contract:** Po první chybě je `libre.ingest_stale` jednou a po druhé chybě stále jen jednou.

**Meze:** Komentář: po úspěchu se počítá nová lhůta. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-libre-poller-no-sensor-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_libre_poller_no_sensor_2026_08.py` · **Umístění:** `1–365` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (16. 8. 2026): dohled hlásil `server:libre.fetch_failed`; po přepisu polleru z 5.–6. 8. (guard přes `services/cgm_ingest_guard`) poller i bez aktivního senzoru volá `/graph`. Podle docstringu je tento dotaz záměr (fail-open kvůli alarmům) a odmítnutí 4xx od Abbott pak není vada aplikace. Scénáře: A) bez senzoru a 4xx → `no_sensor_no_graph` s logem INFO; B) se senzorem a 4xx → `error` a `libre.fetch_failed`; C) bez senzoru a 5xx nebo síť → `error`; D) token cache se zahazuje jen u chyb přihlášení; E) `tasks.libre_sync` hlásí `libre.ingest_stale`, když senzor je a data netečou. Žádná DB ani síť. Importuje `datetime`, `timedelta`, `timezone`, `ZoneInfo`, `pytest`, `services.libre_link_up_poller` jako `llu` a `tasks.libre_sync`. Komentář ř. 28–45: pevné datum v testu způsobilo, že od 29. 8. 2026 padal nad zdravým kódem; čas se proto počítá od teď. Modulové konstanty `NOW` (= `_now()` při importu) a `FERNET_KEY` (testovací klíč, hodnota se neopisuje). Komentář u klíče tvrdí, že jde o 32 nulových bajtů v urlsafe base64; řetězec ve zdroji ale dekóduje na 32 nenulových bajtů (použitý znak base64 nekóduje nulu). Platí kód. Sedm asynchronních případů má dekorátor `@pytest.mark.asyncio` a `backend/pytest.ini` nastavuje `asyncio_mode = auto`.

<a id="symbol-aa96cab6df9c1603"></a>
#### `_now`

**ID:** `SYMBOL-aa96cab6df9c1603` · **Umístění:** `46–47` · **Role:** pomocná definice

Vrátí skutečný aktuální čas UTC; výsledek závisí na hodinách stroje. Komentář nad funkcí zakazuje vracet do testu pevné datum. Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 3); dále modulové konstanty.

<a id="symbol-b7e4f3d5017ebcfa"></a>
#### `_FakeConn`

**ID:** `SYMBOL-b7e4f3d5017ebcfa` · **Umístění:** `54–67` · **Role:** pomocná definice

Náhrada řádku `libre_connections` jen s poli, na která poller sahá (docstring). Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používají ho helpery [`_make_poller`](#symbol-d6a1e4734c5508ae).

<a id="symbol-befc22c28984640f"></a>
#### `_FakeConn.__init__`

**ID:** `SYMBOL-befc22c28984640f` · **Umístění:** `57–67` · **Role:** pomocná definice · **Vlastník:** [`_FakeConn`](#symbol-b7e4f3d5017ebcfa)

Nastaví `user_id` 1, `is_active` True, zástupné řetězce šifrovaného e-mailu a hesla (hodnoty se neopisují), region `api-eu.libreview.io`, `patient_id` `patient-1` a `None` pro sériové číslo, aktivaci, expiraci senzoru a poslední synchronizaci.

<a id="symbol-9d1e2ed6834a216a"></a>
#### `_FakeDb`

**ID:** `SYMBOL-9d1e2ed6834a216a` · **Umístění:** `70–79` · **Role:** pomocná definice

Náhrada databázové session s čítači potvrzení a vrácení. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používají ho helpery [`_make_poller`](#symbol-d6a1e4734c5508ae).

<a id="symbol-a7b74a395c7a7180"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-a7b74a395c7a7180` · **Umístění:** `71–73` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-9d1e2ed6834a216a)

Nastaví čítače `commits` a `rollbacks` na 0.

<a id="symbol-ee8737e2e75da318"></a>
#### `_FakeDb.commit`

**ID:** `SYMBOL-ee8737e2e75da318` · **Umístění:** `75–76` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-9d1e2ed6834a216a)

Asynchronní metoda: zvýší `commits` o 1. Volá ji jen testovaný kód; žádný z 13 případů čítač nečte.

<a id="symbol-ac9d3c66193905ee"></a>
#### `_FakeDb.rollback`

**ID:** `SYMBOL-ac9d3c66193905ee` · **Umístění:** `78–79` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-9d1e2ed6834a216a)

Asynchronní metoda: zvýší `rollbacks` o 1. Volá ji jen testovaný kód; žádný z 13 případů čítač nečte.

<a id="symbol-4efa02ecd2781382"></a>
#### `_LogSpy`

**ID:** `SYMBOL-4efa02ecd2781382` · **Umístění:** `82–105` · **Role:** pomocná definice

Zachytávač logu (docstring: co poller zaloguje a na jaké úrovni) se seznamy chyb, informací a varování. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používají ho helpery [`_TaskLogSpy`](#symbol-d2e4de22aecc72c9), [`_make_poller`](#symbol-d6a1e4734c5508ae).

<a id="symbol-1775b8889a0ef619"></a>
#### `_LogSpy.__init__`

**ID:** `SYMBOL-1775b8889a0ef619` · **Umístění:** `85–88` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-4efa02ecd2781382)

Založí prázdné seznamy `errors`, `infos` a `warnings`. Seznam `errors` čte přímo jen případ 3.

<a id="symbol-105a1b426b06e4dc"></a>
#### `_LogSpy.error`

**ID:** `SYMBOL-105a1b426b06e4dc` · **Umístění:** `90–91` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-4efa02ecd2781382)

Vstupy: událost a klíčové argumenty. Připíše dvojici (událost, argumenty) do `errors`.

<a id="symbol-4b36b6257e110221"></a>
#### `_LogSpy.info`

**ID:** `SYMBOL-4b36b6257e110221` · **Umístění:** `93–94` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-4efa02ecd2781382)

Vstupy: událost a klíčové argumenty. Připíše dvojici do `infos`.

<a id="symbol-fe712613f76fda40"></a>
#### `_LogSpy.warning`

**ID:** `SYMBOL-fe712613f76fda40` · **Umístění:** `96–97` · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-4efa02ecd2781382)

Vstupy: událost a klíčové argumenty. Připíše dvojici do `warnings`. Žádný případ varování nečte.

<a id="symbol-c62a80857f02289e"></a>
#### `_LogSpy.error_events`

**ID:** `SYMBOL-c62a80857f02289e` · **Umístění:** `100–101` · **Dekorátor:** ř. 99 · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-4efa02ecd2781382)

Vlastnost (`@property`): seznam událostí z `errors` bez argumentů. Čte ji 10 z 13 případů modulu (č. 2, 3, 4, 5, 6, 9, 10, 11, 12 a 13).

<a id="symbol-3ef0cf6afe865dfb"></a>
#### `_LogSpy.info_events`

**ID:** `SYMBOL-3ef0cf6afe865dfb` · **Umístění:** `104–105` · **Dekorátor:** ř. 103 · **Role:** pomocná definice · **Vlastník:** [`_LogSpy`](#symbol-4efa02ecd2781382)

Vlastnost (`@property`): seznam událostí z `infos`. Čte ji jen případ 2.

<a id="symbol-d6a1e4734c5508ae"></a>
#### `_make_poller`

**ID:** `SYMBOL-d6a1e4734c5508ae` · **Umístění:** `108–143` · **Role:** pomocná definice

Vstupy: fixture `monkeypatch` a klíčová `sensor` (slovník nebo `None`) a `graph_exc`. Docstring: poller s vypnutou DB i sítí, `/graph` vždy vyhodí `graph_exc`. Vytvoří `_LogSpy` a dosadí ho jako `llu.logger`, vytvoří [`LibreLinkUpPoller`](../backend/libre-server.md#symbol-3dd2ea3a4d06ef0e) nad `_FakeDb()` a `FERNET_KEY` a spojení `_FakeConn()`. Na instanci nahradí `_get_connection`, `_user_tz`, `_decrypt` (vnořená lambda), `_login`, `_get_connections` a `_get_graph` vnořenými funkcemi. Vrátí dvojici (poller, spy). Účinek: dočasná změna modulu `llu` a instance přes `monkeypatch`. Podle výskytu jména ve zdroji ho používá 7 z 13 případů modulu (č. 2, 3, 4, 5, 6, 7, 8).

<a id="symbol-57ef1e00830d407a"></a>
#### `_clean_caches`

**ID:** `SYMBOL-57ef1e00830d407a` · **Umístění:** `147–154` · **Dekorátor:** ř. 146 · **Role:** pomocná definice

Fixture s `autouse=True`: před a po případu vyprázdní `llu._auth_cache`, `libre_sync._last_ok` a `libre_sync._last_stale_log`. Pytest ji použije sám pro 13 z 13 případů modulu; jménem ji nikdo nevolá.

<a id="symbol-d2e4de22aecc72c9"></a>
#### `_TaskLogSpy`

**ID:** `SYMBOL-d2e4de22aecc72c9` · **Umístění:** `285–286` · **Role:** pomocná definice

Prázdná podtřída `_LogSpy` (jen `pass`) pro log `libre_sync`. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používají ho helpery [`_health`](#symbol-0770e6b64dc00529).

<a id="symbol-0770e6b64dc00529"></a>
#### `_health`

**ID:** `SYMBOL-0770e6b64dc00529` · **Umístění:** `289–292` · **Role:** pomocná definice

Vstup: fixture `monkeypatch`. Vytvoří `_TaskLogSpy`, dosadí ho jako `libre_sync.logger` a vrátí ho. Účinek: dočasná změna modulu `libre_sync`. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 9, 10, 11, 12, 13).

## Dohledatelnost vnořených funkcí

Vnořené funkce a lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-a1423f988b23b95f"></a>`SYMBOL-a1423f988b23b95f` · 116–117 | `_make_poller._get_connection`, náhrada `_get_connection` | [helper `_make_poller`](#symbol-d6a1e4734c5508ae) | Asynchronní funkce: `user_id` ignoruje a vrátí připravené `_FakeConn`. |
| <a id="symbol-6f74b01c6d79f937"></a>`SYMBOL-6f74b01c6d79f937` · 119–120 | `_make_poller._user_tz`, náhrada `_user_tz` | [helper `_make_poller`](#symbol-d6a1e4734c5508ae) | Asynchronní funkce: vrátí `ZoneInfo("Europe/Prague")`. |
| <a id="symbol-95f0dd8b73a22330"></a>`SYMBOL-95f0dd8b73a22330` · 122–126 | `_make_poller._login`, náhrada `_login` | [helper `_make_poller`](#symbol-d6a1e4734c5508ae) | Asynchronní funkce: vrátí [`_LluSession`](../backend/libre-server.md#symbol-997d1c80c09d1d0e) se zástupným tokenem a účtem (hodnoty se neopisují), zadaným `host`, `patient_id=None` a expirací `NOW` + 3600 s. |
| <a id="symbol-73f2b7c4356930fe"></a>`SYMBOL-73f2b7c4356930fe` · 128–132 | `_make_poller._get_connections`, náhrada `_get_connections` | [helper `_make_poller`](#symbol-d6a1e4734c5508ae) | Asynchronní funkce: vrátí slovník s `patientId` = `patient-1` a s klíčem `sensor`, jen když helper dostal `sensor` různý od `None`. |
| <a id="symbol-67772fdc67cc4314"></a>`SYMBOL-67772fdc67cc4314` · 134–135 | `_make_poller._get_graph`, náhrada `_get_graph` | [helper `_make_poller`](#symbol-d6a1e4734c5508ae) | Asynchronní funkce: vždy vyhodí `graph_exc` z uzávěru. |
| <a id="symbol-9f948de745983b36"></a>`SYMBOL-9f948de745983b36` · 139–139 | `_make_poller.lambda#1`, náhrada `_decrypt` | [helper `_make_poller`](#symbol-d6a1e4734c5508ae) | Vstup ignoruje a vrátí pevný zástupný řetězec místo dešifrovaného údaje (hodnota se neopisuje). |
| <a id="symbol-e4c0428076d079f2"></a>`SYMBOL-e4c0428076d079f2` · 247–248 | `test_connections_failure_is_never_silenced._boom`, náhrada `_get_connections` | [případ 8.6 `test_connections_failure_is_never_silenced`](#symbol-644a0b1090d85216) | Asynchronní funkce: argumenty ignoruje a vyhodí `_LluError` s kódem `connections_http_400`, fází `connections` a stavem 400. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy jako „never_silenced“, „still_screams“ nebo „makes_a_real_partition“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, zadáních auditu a dřívějším stavu kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. U `test_glucose_stats.py` se obsah souboru liší od zmrazeného pinu registru z 23. 10. 2026, počet řádků a rozsahy všech identit jsou ale stejné; u ostatních sedmi souborů pin sedí. Identita stojí na souboru, jménu a druhu. Přiřazení všech 141 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, síť ani zařízení. Fixture `backend/tests/conftest.py` (`client`, `auth_headers`, `db`, `test_user`, `setup_schema`) a produkční moduly routerů, služeb, úloh a modelů se zde nově nečetly; odkazy vedou na jejich přijaté reference. Hodnoty produkčních konstant (prahy čerstvosti, `INGEST_STALE_AFTER_SEC`, SQL konstanty úklidu) tato stránka neuvádí, pokud je neuvádí sám test. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
