# Serverové testy: společný conftest, ADRR, telemetrie chyb, audity, AUC jídel a report B20

**Vlastník oblasti:** vývoj / společné fixture backendové sady a testy ADRR, diagnostické telemetrie chyb, AUC a pokrytí jídel, bezpečnostních a regresních oprav auditu a reportu B20 (noc, vysoká glykémie, zotavení z hypa, semafory bloků).  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_b20_2_noc_2026_10_03.py`, `test_b20_5_hyper_epizody_2026_10_03.py`, `test_b20_6_zotaveni_2026_10_03.py` a `test_b20_7_semafory_2026_10_03.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/conftest.py` | `65f9ce2b80f5d36101c0e1943fd33f639b66ec31179490f50aae0205e3d4c03f` | 594 |
| `backend/tests/test_adrr.py` | `074fabe6001620c105db952c3d5f48b99eb46a3fa731f0f96ceb0f9a85c8f0e6` | 167 |
| `backend/tests/test_app_error_telemetry_2026_08.py` | `abf4fab0e9ffba38198a77458e22d27a876918deba81707d09fa8d45ed01892b` | 906 |
| `backend/tests/test_auc_pokryti_2026_09_2x.py` | `a48f275b1d0fcc6dbb838d38ae1328005d780819dfa558ce6e1f5e69e12993da` | 431 |
| `backend/tests/test_audit_codex2_security_2026_07.py` | `4f127cddaaef1af60452454cc7d0dd15f7f83301915c10cf594f418a90fe7b05` | 111 |
| `backend/tests/test_audit_fixes_2026_06.py` | `f90a61112b8eca1d0bcedcef453d60569a83848cc7bf603e3f12c8bf256490fc` | 343 |
| `backend/tests/test_b20_2_noc_2026_10_03.py` | `8f2026c3ecc8cf436d8a872dd190ea7c8ed32824a83fd22166e7b77aaf4528c6` | 265 |
| `backend/tests/test_b20_5_hyper_epizody_2026_10_03.py` | `5efe08bbba09b3293e7b8851e24f72dd36cf3e8af1de3edda3f148c34217150b` | 294 |
| `backend/tests/test_b20_6_zotaveni_2026_10_03.py` | `8603a47d304b03c60a3cc883e0349c373e51c2d3a5e4390c1a1496a51d7036ad` | 208 |
| `backend/tests/test_b20_7_semafory_2026_10_03.py` | `5897a6f531b927857c1aff1b8c6697779bc14bda2e100c09880dbf2fd363dbd3` | 282 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Příprava bran](../provoz/priprava-bran.md) · [Diagnostika: příjem](../backend/diagnostika-prijem.md) · [Bezpečnost](../backend/bezpecnost-zaklad.md) · [Glykemická knihovna](../backend/glykemicka-knihovna.md) · [Protokoly jídel](../backend/protokoly-jidel.md) · [Denní okna](../backend/denni-okna.md) · [Semafory reportu](../backend/report-semafory.md)

Deset serverových modulů: společný `conftest.py` celé backendové sady, ADRR, diagnostická telemetrie chyb aplikace, AUC jídel a pokrytí okna, bezpečnostní nálezy auditu (klíč rate limitu, otisky tokenů, šifrování tokenů Oura), regresní opravy auditu (návrh dávky, reset hesla) a čtyři moduly reportu B20 (noc, epizody vysoké glykémie, zotavení z hypa, semafory bloků). Dávka je zařadila do domény backend. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

Modul 6 se dotýká návrhu dávky a modul 8 souvislostí s dávkou a IOB; moduly 7, 9 a 10 popisují hypoglykemické epizody a prahy semaforů reportu. Výpočty dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; jen popisuje, co testy požadují. Testovací hesla, tokeny, klíče, e-maily, připojovací řetězec a syntetické osobní údaje a identifikátory zařízení se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

Modul 1 (`conftest.py`) není testový modul, ale společná příprava sady; ostatní moduly na jeho fixture odkazují sem. Jeho tři automatické fixture se uplatní pro testy celé sady, session fixture `setup_schema` ale moduly 2, 3, 6 a 8 přepisují vlastní prázdnou verzí.

V souborech je 263 evidovaných identit: 132 terminálních test cases, 108 vlastních pomocných definic (funkce, fixture, třídy, jejich metody a pojmenované vnořené funkce), 10 registračních kořenů (každý modul jako celek), 12 lambd a 1 místo čtení konfigurace. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují. Mimo zmrazený inventář jsou 2 současné symboly; mají vlastní kotvu, ale nejsou klíči C1.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, sacharidy v gramech, AUC v mmol/l·min, čas v minutách nebo hodinách podle testu, podíly a pokrytí v %. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost.

- [CALC-RISK-INDICES](../../medicina/statistiky.md) — ADRR, LBGI a HBGI (modul 2).
- [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md) a [CALC-POTVRZENI](../../medicina/davka.md) — návrh dávky, jeho omezení a přijetí návrhu (modul 6; jen vazba, bez hodnocení).
- [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md), [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md) a [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md) — AUC, epizody a trend vyhodnocení jídla a pokrytí okna AUC (modul 4).
- [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md) — detekce druhé dávky u jídla s pizza efektem (modul 4, případ 12; jen vazba, bez hodnocení).
- [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md) a [CALC-CGM-EPISODES](../../medicina/epizody.md) — okna noci a pozdního večera a hypoglykemické epizody (moduly 7, 9 a 10).
- [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md) a [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md) — epizody vysoké glykémie dvěma měřítky a jejich souvislosti (modul 8).
- [CALC-REPORT-BLOKY](../../medicina/report-semafory.md) — semafory bloků dne (moduly 7, 8 a 10; prahy se nehodnotí).
- [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md) — graf záchranných sacharidů a doby zotavení (modul 9, případ 11).

Případy bez glykemických hodnot (telemetrie chyb, bezpečnostní nálezy, reset hesla) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `conftest.py`

**Zdroj:** `backend/tests/conftest.py`

Společný `conftest.py` backendové sady. Nejde o testový modul (`backend/pytest.ini` sbírá jen `test_*.py`); pytest ho načte jako lokální plugin adresáře `tests/` dřív než testové moduly, takže jeho kód modulu a importy proběhnou při každém běhu sady. Připraví prostředí a databázi (kontrola jména testovací DB, proměnné prostředí, dočasné úložiště souborů), definuje osm fixture na vyžádání (DB, HTTP klient, testovací uživatel, kategorie, jídlo, přihlašovací hlavička, commitující session a úklid poolu aplikačního enginu) a tři automatické fixture (schéma DB, izolace rate limitu, úlohy na pozadí). Hodnoty testovacích hesel, klíčů, e-mailů a připojovacího řetězce se neopisují. Testové moduly této dávky žádají jménem jen `db`, `test_user` a `test_meal` (moduly 4 a 5). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-conftest"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/conftest.py` · **Umístění:** `1–594` · **Role:** registrační kořen

Lokální plugin pytest pro adresář `tests/`, ne testový modul. Docstring stanoví pravidla sady: uživatele zakládat přímo v DB, ne registrací; izolace DB rollbackem; skutečná PostgreSQL; jméno DB musí být `glucobite_test`, jinak se sada zastaví před připojením. Kód modulu mimo definice při načtení: přečte `TEST_DATABASE_URL` (místo čtení konfigurace níže) a výsledek ověří helperem [`_proc_neni_testovaci_db`](#symbol-5600622267dbce30); při odmítnutí ukončí běh `pytest.exit` s kódem 2 (komentář: pytest 8.1 skončí kódem 4). Natvrdo nastaví `DATABASE_URL`, `JWT_SECRET_KEY` (konstanta `TEST_JWT_SECRET_KEY`), prázdné `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_HOST` a `CRASH_REPORT_EMAIL_TO` a `ENVIRONMENT` na `test`; odstraní proměnné začínající `DONATION_` (blok popisuje přijatá stránka [G5: izolace darování v testech](../backend/testy-f9/g5-izolace-darovani-2026-11-12.md)); přes `setdefault` doplní `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `DATA_ENCRYPTION_KEY` a `CREDENTIALS_ENCRYPTION_KEY`; `UPLOAD_DIR` nastaví natvrdo na podadresář `uploads` soukromého dočasného adresáře, který při ukončení procesu smaže `atexit`. Potom importuje `database`, `get_db`, `main.app`, `Base`, modely `Meal`, `MealCategory` a `User`, `hash_password` a `settings` a tvrdou asercí zastaví sadu, pokud `settings.upload_dir` začíná `/app/data`. Vytvoří testovací engine s `NullPool` a `async_sessionmaker` bez expirace po commitu. Konstanty `POVOLENE_TEST_DB`, `ULOHY_NA_POZADI_UKLID_S` (5,0 s), `_VLN_RUSENI` (5) a `_PUJCENA_PRED_DISPOSE` nemají vlastní identitu. Komentáře zdůvodňují jednotlivé kroky incidenty z bran (produkční prostředí kontejneru, odeslané e-maily, zapnuté darování, ostrý adresář uploadů); to jsou tvrzení autora, zde neověřená.

<a id="symbol-5600622267dbce30"></a>
#### `_proc_neni_testovaci_db`

**ID:** `SYMBOL-5600622267dbce30` · **Umístění:** `49–66` · **Role:** pomocná definice

Vstup: URL databáze. Vrátí `None`, když URL jde rozložit `urlsplit`, schéma začíná `postgresql`, nemá parametry za `?` ani fragment a jméno DB z cesty je v `POVOLENE_TEST_DB` (jen `glucobite_test`); jinak vrátí český důvod odmítnutí. Docstring: důvod nikdy nenese celou URL. Komentář uvádí, že jde o kopii logiky benchmarku `scripts/bench_report_90d.py` a shodu hlídá jiný testový modul (obojí nečteno). Podle výskytu jména ve zdroji ho používá kód modulu mimo definice na ř. 69.

<a id="symbol-de53196d6bc1c367"></a>
#### `setup_schema`

**ID:** `SYMBOL-de53196d6bc1c367` · **Umístění:** `203–226` · **Dekorátor:** ř. 202 · **Zmrazený rozsah (historie):** `193–216` · **Role:** pomocná definice

Automatická session fixture (`pytest_asyncio.fixture`, `scope="session"`, `autouse=True`). Před sadou nad testovacím enginem ukončí cizí spojení téže DB (`pg_terminate_backend` mimo vlastní), smaže a znovu založí tabulky podle `Base.metadata`; po sadě znovu ukončí cizí spojení, smaže tabulky a zavře engine (`dispose`). Moduly 2, 3, 6 a 8 ji přepisují prázdnou verzí. Podle argumentů případů ji v této dávce jménem nežádá žádný případ. V conftestu ji jménem žádají fixture [`committed_db`](#symbol-bf90c95ca258e5c7) a [`db`](#symbol-497fe0f6123ae3d9).

<a id="symbol-c3d751cc039ee203"></a>
#### `_rate_limit_isolated`

**ID:** `SYMBOL-c3d751cc039ee203` · **Umístění:** `231–277` · **Dekorátor:** ř. 230 · **Zmrazený rozsah (historie):** `221–267` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) s parametry `request` a `monkeypatch` pro testy celé sady. Nastaví `middleware.rate_limit._ENABLED` na pravdu jen tehdy, když test nese marker `rate_limit_on`, a dá testu prázdný slovník `_buckets`; stejně vyprázdní seznam `_off_product_times` ve `services.food_lookup_service` (komentář U7-1). Po testu vrátí `monkeypatch` původní hodnoty. Docstring popisuje vznik (testy si na serveru 3. 9. 2026 vyčerpaly limit přihlášení) a tvrdí, že `ENVIRONMENT` se v conftestu nastavuje přes `setdefault`. Kód modulu ji ale nastavuje natvrdo (ř. 125, komentář ř. 118), platí kód (FIND-D3-1600). Podle argumentů případů ji v této dávce jménem nežádá žádný případ.

<a id="symbol-c57f71c0f4905cd1"></a>
#### `fresh_engine_pool`

**ID:** `SYMBOL-c57f71c0f4905cd1` · **Umístění:** `282–311` · **Dekorátor:** ř. 281 · **Zmrazený rozsah (historie):** `272–301` · **Role:** pomocná definice

Fixture bez `autouse` (`pytest_asyncio.fixture`). Před testem a po něm zavolá `database.engine.dispose()`, tedy zavře spojení odložená v poolu aplikačního enginu, ne testovacího. Docstring: část kódu (úlohy úklidu a `GET /api/health/live`) si otevírá session přímo nad aplikačním enginem a spojení z poolu by jinak přešlo do smyčky jiného testu. Podle argumentů případů ji v této dávce jménem nežádá žádný případ.

<a id="symbol-3d14ced7a00a649a"></a>
#### `_popis_ulohy`

**ID:** `SYMBOL-3d14ced7a00a649a` · **Umístění:** `349–356` · **Zmrazený rozsah (historie):** `339–346` · **Role:** pomocná definice

Vstup: úloha `asyncio`. Vrátí jméno pro hlášení: lokální proměnnou `name` z rámce korutiny (u úloh `fire_and_forget`), jinak jméno úlohy; chybu při čtení rámce spolkne. Podle výskytu jména ve zdroji ho používá helper [`_zrus_ulohy_na_pozadi`](#symbol-e9a221840c9eb855).

<a id="symbol-e9a221840c9eb855"></a>
#### `_zrus_ulohy_na_pozadi`

**ID:** `SYMBOL-e9a221840c9eb855` · **Umístění:** `359–395` · **Zmrazený rozsah (historie):** `349–362` · **Role:** pomocná definice

Asynchronní; vstup: limit v sekundách (výchozí `ULOHY_NA_POZADI_UKLID_S`, 5,0). Ve vlnách (nejvýš `_VLN_RUSENI`, 5) zruší nedoběhnuté úlohy aktuální smyčky kromě sebe a čeká na ně do vyčerpání limitu; další vlna proběhne, jen když přibyly nové úlohy (komentář K-R5B-1, 3. 11. 2026). Před `database.engine.dispose()` uloží do `_PUJCENA_PRED_DISPOSE` počet půjčených spojení z [`_pujcena_spojeni_aplikace`](#novy-symbol-conftest-pujcena-spojeni-aplikace). Vrátí seřazené popisy ([`_popis_ulohy`](#symbol-3d14ced7a00a649a)) úloh, které ani po zrušení neskončily. Podle výskytu jména ve zdroji ho používá helper [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce).

<a id="symbol-df1df20e9c8f3727"></a>
#### `_vycisti_fronty_prepoctu`

**ID:** `SYMBOL-df1df20e9c8f3727` · **Umístění:** `421–429` · **Zmrazený rozsah (historie):** `365–373` · **Role:** pomocná definice

Bez vstupu. V `services.recalc_invalidation` vyprázdní (`clear()`) objekty `_running_recalculations`, `_pending_recalculations`, `_pending_isf`, `_isf_worker`, `_pending_meals` a `_meals_worker`, pokud existují a nejsou `None`. Docstring: fronty přepočtů C21 IOB a K1 ISF a jídel do výchozího stavu. Výpočet IOB ani ISF se zde nehodnotí. Podle výskytu jména ve zdroji ho používá helper [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce).

<a id="symbol-02d604b66c0659ce"></a>
#### `_ulohy_na_pozadi_nepreziji_test`

**ID:** `SYMBOL-02d604b66c0659ce` · **Umístění:** `433–464` · **Dekorátor:** ř. 432 · **Zmrazený rozsah (historie):** `377–398` · **Role:** pomocná definice

Synchronní automatická fixture (`autouse=True`) s parametrem `request`. Pokud test nemá fixture `event_loop`, jen předá řízení. Jinak si smyčku vyžádá a po testu, pokud smyčka není zavřená ani neběží, v ní spustí [`_zrus_ulohy_na_pozadi`](#symbol-e9a221840c9eb855), vyčistí fronty [`_vycisti_fronty_prepoctu`](#symbol-df1df20e9c8f3727) a při nedoběhlých úlohách vydá `RuntimeWarning` (B4); při nenulovém počtu z [`pujcena_pred_dispose`](#novy-symbol-conftest-pujcena-pred-dispose) vydá druhé `RuntimeWarning` s identifikátorem testu (K-R5B-1). Blokový komentář nad helpery (ř. 314–341) popisuje zamrzlou bránu G5 z 29. 9. 2026 a odkazuje na hlídací testový modul (nečten). Podle argumentů případů ji v této dávce jménem nežádá žádný případ.

<a id="symbol-497fe0f6123ae3d9"></a>
#### `db`

**ID:** `SYMBOL-497fe0f6123ae3d9` · **Umístění:** `469–482` · **Dekorátor:** ř. 468 · **Zmrazený rozsah (historie):** `403–416` · **Role:** pomocná definice

Fixture (`pytest_asyncio.fixture`), žádá `setup_schema`. Otevře spojení testovacího enginu, zahájí transakci, vytvoří `AsyncSession` bez expirace po commitu a zahájí vnořenou transakci (`begin_nested`), aby test mohl commitovat bez trvalého zápisu. Po testu session zavře, vnější transakci vrátí (`rollback`) a spojení zavře. Podle argumentů případů ji v této dávce jménem žádá modul 4 (15 z 17 případů: č. 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16); modul 5 (1 z 7 případů: č. 5). V conftestu ji jménem žádají fixture [`client`](#symbol-43f23c43db8fda42), [`test_category`](#symbol-11a619401b8e5a01), [`test_meal`](#symbol-5e348a790e236eab) a [`test_user`](#symbol-08c681e23b77613f).

<a id="symbol-43f23c43db8fda42"></a>
#### `client`

**ID:** `SYMBOL-43f23c43db8fda42` · **Umístění:** `487–498` · **Dekorátor:** ř. 486 · **Zmrazený rozsah (historie):** `421–432` · **Role:** pomocná definice

Fixture (`pytest_asyncio.fixture`), žádá [`db`](#symbol-497fe0f6123ae3d9). V `app.dependency_overrides` nahradí [`get_db`](../backend/zivotni-cyklus.md#symbol-a9f89997e42fcb3f) vnořenou funkcí [`client._override_get_db`](#symbol-531877a0b0f55e6f), vrátí `httpx.AsyncClient` nad `ASGITransport` aplikace se základní adresou `https://test` a po testu přepisy závislostí vymaže celé (`clear()`). Podle argumentů případů ji v této dávce jménem nežádá žádný případ. V conftestu ji jménem žádá fixture [`auth_headers`](#symbol-e0a63e89b6b01072).

<a id="symbol-531877a0b0f55e6f"></a>
#### `client._override_get_db`

**ID:** `SYMBOL-531877a0b0f55e6f` · **Umístění:** `490–491` · **Zmrazený rozsah (historie):** `424–425` · **Role:** pomocná definice · **Vlastník:** [`client`](#symbol-43f23c43db8fda42)

Vnořená asynchronní generátorová funkce bez vstupu; vrátí (`yield`) session z fixture [`db`](#symbol-497fe0f6123ae3d9). Používá ji jen vlastník [`client`](#symbol-43f23c43db8fda42) jako náhradu závislosti `get_db`.

<a id="symbol-08c681e23b77613f"></a>
#### `test_user`

**ID:** `SYMBOL-08c681e23b77613f` · **Umístění:** `503–528` · **Dekorátor:** ř. 502 · **Zmrazený rozsah (historie):** `437–462` · **Role:** pomocná definice

Fixture (`pytest_asyncio.fixture`), žádá [`db`](#symbol-497fe0f6123ae3d9). Docstring: administrátorský testový uživatel založený přímo v DB, nikdy registrací. Vytvoří `User` s testovacím e-mailem, jménem `testuser`, otiskem testovacího hesla z [`hash_password`](../backend/bezpecnost-zaklad.md#symbol-01977355222ec082) (hodnoty se neopisují), `is_active` a `is_admin`; po `flush` přidá řádky `UserIobSetting` podle `PARAMETRY_PRED_B7` ze `services.iob_parametry` (DIA, vrchol, zdroj `migrace`, poznámka `MIGRACE_POZNAMKA`), znovu provede `flush` a vrátí uživatele. Komentář (B7, 2. 10. 2026): bez těchto řádků by DB testy počítaly s jiným modelem IOB. Hodnoty parametrů IOB se zde nečetly ani nehodnotí. Jméno začíná `test_`, jde ale o fixture: `conftest.py` pytest nesbírá jako testový modul, proto je identita pomocná definice, ne test case. Podle argumentů případů ji v této dávce jménem žádá modul 4 (15 z 17 případů: č. 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16); modul 5 (1 z 7 případů: č. 5). V conftestu ji jménem žádají fixture [`auth_headers`](#symbol-e0a63e89b6b01072), [`test_category`](#symbol-11a619401b8e5a01) a [`test_meal`](#symbol-5e348a790e236eab).

<a id="symbol-e0a63e89b6b01072"></a>
#### `auth_headers`

**ID:** `SYMBOL-e0a63e89b6b01072` · **Umístění:** `533–540` · **Dekorátor:** ř. 532 · **Zmrazený rozsah (historie):** `467–474` · **Role:** pomocná definice

Fixture (`pytest_asyncio.fixture`), žádá [`client`](#symbol-43f23c43db8fda42) a [`test_user`](#symbol-08c681e23b77613f). Přihlásí se `POST /api/v1/auth/login` testovacím e-mailem a heslem (hodnoty se neopisují), aserce vyžaduje stav 200 (jinak zpráva s textem odpovědi) a vrátí hlavičku `Authorization` s `Bearer` a `access_token` z odpovědi. Podle argumentů případů ji v této dávce jménem nežádá žádný případ.

<a id="symbol-11a619401b8e5a01"></a>
#### `test_category`

**ID:** `SYMBOL-11a619401b8e5a01` · **Umístění:** `545–557` · **Dekorátor:** ř. 544 · **Zmrazený rozsah (historie):** `479–491` · **Role:** pomocná definice

Fixture (`pytest_asyncio.fixture`), žádá [`db`](#symbol-497fe0f6123ae3d9) a [`test_user`](#symbol-08c681e23b77613f). Založí aktivní `MealCategory` uživatele se jménem „Testovací“, normalizovaným jménem `testovaci`, barvou, ikonou a pořadím 99, provede `flush` a vrátí ji. Jméno začíná `test_`, jde ale o fixture (viz [`test_user`](#symbol-08c681e23b77613f)). Podle argumentů případů ji v této dávce jménem nežádá žádný případ. V conftestu ji jménem žádá fixture [`test_meal`](#symbol-5e348a790e236eab).

<a id="symbol-bf90c95ca258e5c7"></a>
#### `committed_db`

**ID:** `SYMBOL-bf90c95ca258e5c7` · **Umístění:** `562–572` · **Dekorátor:** ř. 561 · **Zmrazený rozsah (historie):** `496–506` · **Role:** pomocná definice

Fixture (`pytest_asyncio.fixture`), žádá [`setup_schema`](#symbol-de53196d6bc1c367). Vrátí session z `_TestSessionLocal` bez vnořené transakce, tedy se skutečnými commity; po testu provede jen `rollback` necommitnutých změn. Docstring uvádí použití jen pro testy úklidu a tvrdí, že po testu uklidí data vytvořená testem. Kód a komentář ř. 571 ale ponechávají commitnuté řádky do další fixture, platí kód (FIND-D3-1601). Podle argumentů případů ji v této dávce jménem nežádá žádný případ.

<a id="symbol-5e348a790e236eab"></a>
#### `test_meal`

**ID:** `SYMBOL-5e348a790e236eab` · **Umístění:** `577–594` · **Dekorátor:** ř. 576 · **Zmrazený rozsah (historie):** `511–528` · **Role:** pomocná definice

Fixture (`pytest_asyncio.fixture`), žádá [`db`](#symbol-497fe0f6123ae3d9), [`test_user`](#symbol-08c681e23b77613f) a [`test_category`](#symbol-11a619401b8e5a01). Založí aktivní `Meal` v kategorii z fixture se snímkem jména kategorie, klíčem `test_pizza`, jménem „Testovací Pizza“, výchozí porcí 1,0 `porce`, ne oblíbené, provede `flush` a vrátí ho. Jméno začíná `test_`, jde ale o fixture (viz [`test_user`](#symbol-08c681e23b77613f)). Podle argumentů případů ji v této dávce jménem žádá modul 4 (15 z 17 případů: č. 1, 2, 3, 4, 5, 6, 7, 9, 10, 11, 12, 13, 14, 15, 16).

<a id="novy-symbol-conftest-pujcena-pred-dispose"></a>
#### Nový symbol mimo zmrazený inventář: `pujcena_pred_dispose`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `403–405` · **Původní název:** `pujcena_pred_dispose`

Veřejná funkce bez vstupu (ř. 403–405), od RUN8 A18 / K6-6 (5. 11. 2026). Vrátí hodnotu `_PUJCENA_PRED_DISPOSE`, tedy počet půjčených spojení aplikačního enginu změřený v posledním úklidu před `dispose()`. Používá ji fixture [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) pro varování K-R5B-1. Symbol není ve zmrazeném inventáři a na této stránce má jen popis.

<a id="novy-symbol-conftest-pujcena-spojeni-aplikace"></a>
#### Nový symbol mimo zmrazený inventář: `_pujcena_spojeni_aplikace`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `412–418` · **Původní název:** `_pujcena_spojeni_aplikace`

Funkce bez vstupu (ř. 412–418). Vrátí `database.engine.pool.checkedout()` jako celé číslo, při chybě 0 (jen diagnostika). Docstring: spojení, která po úklidu zůstala půjčená. Používá ji [`_zrus_ulohy_na_pozadi`](#symbol-e9a221840c9eb855). Symbol není ve zmrazeném inventáři a na této stránce má jen popis.

### Místo čtení konfigurace

<a id="cfg-3b603cadbd7558f6"></a>
#### Proměnná prostředí `TEST_DATABASE_URL`

**ID:** `CFG-3b603cadbd7558f6` · **Čtení:** ř. 22 · **Role:** místo čtení konfigurace · **Vlastník:** [modul 1 jako celek](#pymodule-backend-tests-conftest)

Původní ID místa čtení konfigurace z inventáře přímých čtení (klíč `TEST_DATABASE_URL`, mechanismus `os.getenv`, volání na ř. 22–25, klíč na ř. 23). Čtení je v kódu modulu mimo definice, proto je vlastníkem registrační kořen modulu. Výchozí hodnota je testovací připojovací řetězec na lokální DB `glucobite_test`; hodnota s přihlašovacími údaji se neopisuje. Výsledek ověří [`_proc_neni_testovaci_db`](#symbol-5600622267dbce30); jen povolená DB se zapíše do `DATABASE_URL` a použije pro testovací engine. Skutečná hodnota prostředí se při dokumentaci nezjišťovala. Nejde o funkci ani o test.

## Modul 2: `test_adrr.py`

**Zdroj:** `backend/tests/test_adrr.py`

Serverový modul AUDIT-FIX 2026-07 (kap. 3) hlídá ADRR podle Kovatchev 2006 ve funkci [`adrr`](../backend/glykemicka-knihovna.md#symbol-05b5f1736720444a) ze `services.glucose_stats`: průměr denních součtů maximálního rizika hypo a hyper přes pražské dny s nejméně 3 čteními, kategorii podle prahů 20 a 40 a nezměněné LBGI a HBGI z [`calculate_lbgi_hbgi`](../backend/glykemicka-knihovna.md#symbol-0041543ec434e3f6). Očekávání počítá zrcadlovým vzorcem [`_f_r`](#symbol-6ac9d81acce50306) a ručními kontrolními hodnotami. Glykémie je v mmol/l. Modul přepisuje session fixture `setup_schema` prázdnou verzí [`setup_schema`](#symbol-4d1464d2c9d6e359). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Případy jsou synchronní a bez dekorátorů. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-e8765e794865f5ed"></a>
#### 2.1. Dva dny s ručně spočteným ADRR kolem 27,45 a kategorií „stredni“

**ID:** `SYMBOL-e8765e794865f5ed` · **Funkce:** `62–77` · **Původní název:** `test_adrr_hand_computed_two_days`

**Příprava:** Den 13. 7. 2026 s hodnotami 3,0, 10,0 a 6,0 mmol/l a den 14. 7. s 5,0, 15,0 a 7,0 ([`_day_rows`](#symbol-2ba9bd004f4f37d8)); `gs.adrr` nad oběma dny.

**Požadovaný assert contract:** `adrr` se rovná průměru dvou denních součtů z [`_expected_day_sum`](#symbol-0d6cd55fcd2ff0b7) zaokrouhlenému na 2 desetinná místa (tolerance 1e-9) a zároveň 27,45 ± 0,15; `n_days` je 2 a `category` je `stredni`.

**Meze:** Zrcadlový vzorec je kopie v testu; nezávislou referenční implementaci test nevolá. Klinický význam kategorie se nehodnotí. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-0f5e971de59c598e"></a>
#### 2.2. Přidání 50 neutrálních čtení 6,2 mmol/l hodnotu ADRR nezmění

**ID:** `SYMBOL-0f5e971de59c598e` · **Funkce:** `80–92` · **Původní název:** `test_adrr_daily_max_not_average`

**Příprava:** Den 13. 7. s hodnotami 3,0, 15,0 a 6,2 a den 14. 7. se stejnými hodnotami a dalšími 50 čteními 6,2; ADRR zvlášť pro oba dny.

**Požadovaný assert contract:** ADRR obou výpočtů se shoduje s tolerancí 0,01.

**Meze:** Docstring tvrdí, že LBGI a HBGI by se ředěním změnily; to test nevolá. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-082f4574f8339eff"></a>
#### 2.3. Stabilní dny dají ADRR pod 20 a kategorii „nizke“

**ID:** `SYMBOL-082f4574f8339eff` · **Funkce:** `99–105` · **Původní název:** `test_adrr_category_nizke`

**Příprava:** Dva dny s hodnotami 5,5, 7,5 a 6,5.

**Požadovaný assert contract:** `adrr` je menší než 20 a `category` je `nizke`.

**Meze:** Hranici 20 přesně nezkouší. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-0b25619e6e95a2eb"></a>
#### 2.4. Rozkymácené dny dají ADRR kolem 66,4 a kategorii „vysoke“

**ID:** `SYMBOL-0b25619e6e95a2eb` · **Funkce:** `108–116` · **Původní název:** `test_adrr_category_vysoke`

**Příprava:** Dva dny s hodnotami 3,0, 20,0 a 6,0.

**Požadovaný assert contract:** `adrr` je 66,4 ± 0,5 a nejméně 40; `category` je `vysoke`.

**Meze:** Hranici 40 přesně nezkouší. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-fdc887c664203045"></a>
#### 2.5. Den se dvěma čteními se do ADRR nepočítá

**ID:** `SYMBOL-fdc887c664203045` · **Funkce:** `123–130` · **Původní název:** `test_day_with_fewer_than_3_readings_excluded`

**Příprava:** Den 13. 7. se třemi čteními 3,0, 10,0 a 6,0 a den 14. 7. se dvěma čteními 2,5 a 18,0.

**Požadovaný assert contract:** `n_days` je 1 a `adrr` se rovná součtu z [`_expected_day_sum`](#symbol-0d6cd55fcd2ff0b7) pro první den zaokrouhlenému na 2 místa (tolerance 1e-9).

**Meze:** Docstring odkazuje na pravidlo Kovatchev 2006; zde se nehodnotí. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-e3e026736de86e36"></a>
#### 2.6. Tři čtení jednoho dne UTC rozdělená pražskou půlnocí nedají žádný den

**ID:** `SYMBOL-e3e026736de86e36` · **Funkce:** `133–147` · **Původní název:** `test_adrr_groups_by_prague_day_not_utc`

**Příprava:** Čtení 15. 7. 2026 ve 21:00, 21:30 a 23:30 UTC s hodnotami 3,0, 10,0 a 6,0.

**Požadovaný assert contract:** Výsledek je přesně `{"adrr": None, "n_days": 0, "category": None}`.

**Meze:** Docstring popisuje rozdělení na pražské dny (23:00, 23:30 a 1:30); test kontroluje jen výsledek. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-029dab7996eac87e"></a>
#### 2.7. Prázdný vstup vrátí ADRR bez hodnoty

**ID:** `SYMBOL-029dab7996eac87e` · **Funkce:** `150–151` · **Původní název:** `test_adrr_empty_input`

**Příprava:** Prázdný seznam čtení.

**Požadovaný assert contract:** `gs.adrr([])` vrátí `{"adrr": None, "n_days": 0, "category": None}`.

**Meze:** Bez docstringu. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

<a id="symbol-8aa3dcc9a5fd80db"></a>
#### 2.8. LBGI a HBGI pro jedno čtení 2,0 a devět čtení 10,0 odpovídají zrcadlovému vzorci

**ID:** `SYMBOL-8aa3dcc9a5fd80db` · **Funkce:** `158–167` · **Původní název:** `test_lbgi_hbgi_values_unchanged_by_adrr_rework`

**Příprava:** `gs.calculate_lbgi_hbgi` nad seznamem s jednou hodnotou 2,0 a devíti hodnotami 10,0; [`_f_r`](#symbol-6ac9d81acce50306) pro 2,0 a 10,0.

**Požadovaný assert contract:** f(2,0) je záporné a f(10,0) kladné; LBGI se rovná r(2,0)/10 a HBGI 9 × r(10,0)/10, obojí zaokrouhlené na 2 místa (tolerance 1e-9).

**Meze:** Docstring odkazuje na stejné očekávání v `tests/test_glucose_stats.py`; ten modul se zde nečetl. Vazba: [CALC-RISK-INDICES](../../medicina/statistiky.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-adrr"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_adrr.py` · **Umístění:** `1–167` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje opravu: dřívější ADRR jako součet LBGI a HBGI byl podle autora testu chybná definice; referenční implementací je `iglu::adrr()`. Importuje `services.glucose_stats` jako `gs`. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-4d1464d2c9d6e359"></a>
#### `setup_schema`

**ID:** `SYMBOL-4d1464d2c9d6e359` · **Umístění:** `24–26` · **Dekorátor:** ř. 23 · **Role:** pomocná definice

Session fixture bez `autouse`; jen předá řízení (`yield`). Stejným jménem jako automatická session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) ji pro tento modul přepisuje, takže se schéma testovací DB nezakládá. Docstring: testy modulu DB nepotřebují. Případy ji jménem nežádají.

<a id="symbol-6ac9d81acce50306"></a>
#### `_f_r`

**ID:** `SYMBOL-6ac9d81acce50306` · **Umístění:** `30–34` · **Role:** pomocná definice

Vstup: glykémie v mmol/l. Převede ji na mg/dl násobkem 18,0 (komentář: jedna konstanta, 27. 10. 2026) a vrátí dvojici (f, r): f = 1,509 × (ln(mg/dl)^1,084 − 5,381), r = 10 × f². Zrcadlí vzorec rizika jednoho čtení. Podle výskytu jména ve zdroji ho používá 1 z 8 případů modulu (č. 8); dále helper [`_expected_day_sum`](#symbol-0d6cd55fcd2ff0b7).

<a id="symbol-2ba9bd004f4f37d8"></a>
#### `_day_rows`

**ID:** `SYMBOL-2ba9bd004f4f37d8` · **Umístění:** `37–42` · **Role:** pomocná definice

Vstupy: datum a seznam hodnot (mmol/l). Vrátí `SimpleNamespace` s `timestamp` od 10:00 UTC daného dne po 5 min a `value`; docstring: celý den leží v jednom pražském dni. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-0d6cd55fcd2ff0b7"></a>
#### `_expected_day_sum`

**ID:** `SYMBOL-0d6cd55fcd2ff0b7` · **Umístění:** `45–55` · **Role:** pomocná definice

Vstup: seznam hodnot. Z hodnot se záporným f vezme největší r jako LR, z hodnot s kladným f největší r jako HR (0, když chybí) a vrátí LR + HR. Podle výskytu jména ve zdroji ho používá 2 z 8 případů modulu (č. 1, 5).

## Modul 3: `test_app_error_telemetry_2026_08.py`

**Zdroj:** `backend/tests/test_app_error_telemetry_2026_08.py`

Serverový modul diagnostické telemetrie chyb aplikace (`app_error_log`, migrace 0065, srpen 2026) hlídá podle docstringu tyto vlastnosti příjmu: v uloženém řádku nesmí zůstat citlivé údaje (A), allowlist pole `detail` (B), normalizace endpointu (C), otisk počítaný serverem (D), brána souhlasu `analytics_diagnostics` (E), dávky, idempotence a opakování (F), šifrování `detail` (G) a rate limit (H); navíc kontrakt s mobilem (I) a kontext zařízení bez identifikátoru (J). Testuje [`AppErrorService`](../backend/diagnostika-prijem.md#symbol-e905dc4b2e7ceaef), [`sanitize_detail`](../backend/diagnostika-prijem.md#symbol-ab2514296c3e2a22), [`normalize_endpoint`](../backend/diagnostika-prijem.md#symbol-f59d1d543f782f94), [`normalize_screen`](../backend/diagnostika-prijem.md#symbol-b96af7bf3c7a64fa), [`compute_fingerprint`](../backend/diagnostika-prijem.md#symbol-d264e4cc7ad0d946), [`redact_technical`](../backend/logovani-a-redakce.md#symbol-42ad135aa580f95d), [`require_diagnostics_consent`](../backend/souhlasy-brany.md#symbol-271eec15b058de15), [`AppErrorLogRepository`](../backend/diagnostika-vymaz.md#symbol-b1340e0b1f81fda8) a schémata [`AppErrorItem`](../backend/diagnostika-prijem.md#symbol-968a62dca37d2a15), [`AppErrorsBatchCreate`](../backend/diagnostika-prijem.md#symbol-928aa40232490d97) a [`AppErrorDeviceContext`](../backend/diagnostika-prijem.md#symbol-4c3cd428c79f4fc3). DB nahrazuje [`FakeDb`](#symbol-508d9e9760f486dd). Modul přepisuje session fixture `setup_schema` prázdnou verzí [`setup_schema`](#symbol-80e4310b9d6a66e4). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Dvanáct případů žádá jménem vestavěnou fixture `monkeypatch`. Asynchronní případy (9) mají dekorátor `@pytest.mark.asyncio`. Dva případy čtou za běhu mobilní zdroj Dart jako text a bez mobilního stromu se přeskočí (`pytest.skip`); jeden čte zdroj routeru `routers/app_errors.py` a jeden zdroj brány souhlasu. Syntetické e-maily, tokeny, rodné číslo, telefon, sériová čísla a identifikátory zařízení se neopisují. Výpočet dávky ani alarmů modul neověřuje. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-6c9409f22ef35893"></a>
#### 3.1. Položka s glykémií, dávkou, e-mailem, rodným číslem, telefonem a sériovým číslem nezanechá stopu v řádku připraveném k uložení

**ID:** `SYMBOL-6c9409f22ef35893` · **Funkce:** `134–174` · **Původní název:** `test_a_phi_never_reaches_the_stored_row`

**Příprava:** [`FakeDb`](#symbol-508d9e9760f486dd) a `build_row` nad [`_item`](#symbol-72e50b1216019cc0) s druhem chyby a kódem obsahujícími hodnotu glykémie, endpointem s tokenem a e-mailem v dotazu, modelem zařízení se sériovým číslem a `detail` se zprávou, stackem, výňatkem odpovědi a kontextem s osobními údaji (hodnoty se neopisují); uživatel 1.

**Požadovaný assert contract:** Řádek není `None`. Z řádku bez polí `occurred_at` a `fingerprint` se udělá JSON a otisky tvaru `sn#…` se nahradí zástupcem; žádná ze sedmi hodnot `PHI_NEEDLES` v něm není. Text obsahuje `insulin_repo.dart:120:5` a `endpoint` je `/api/v1/glucose/readings/`.

**Meze:** Docstring tvrdí, že se kontroluje celý serializovaný řádek; kód vyřazuje `occurred_at` a `fingerprint` (komentář to zdůvodňuje náhodnou shodou krátkých hodnot) a před hledáním nahradí otisky `sn#…` zástupcem (komentář: výsledek redakce sériového čísla), platí kód (FIND-D3-1602). Kontrola hledá jen sedm vyjmenovaných řetězců jako podřetězce; token z dotazu endpointu mezi nimi není, jeho odstranění dokládá jen rovnost `endpoint`. Test volá jen `build_row`; zápis do DB ani šifrování `detail` neprobíhá. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-e0ca9a9819ab68d3"></a>
#### 3.2. Redakce zachová čísla řádků ve stacku i u souborů s klinickým názvem

**ID:** `SYMBOL-e0ca9a9819ab68d3` · **Funkce:** `177–188` · **Původní název:** `test_a_stack_trace_survives_redaction`

**Příprava:** [`redact_technical`](../backend/logovani-a-redakce.md#symbol-42ad135aa580f95d) nad dvouřádkovým stackem s odkazy `insulin_dose_repository.dart:120:5` a `glucose_bloc.dart:42:11`.

**Požadovaný assert contract:** Výstup obsahuje oba řetězce souboru s řádkem a sloupcem.

**Meze:** Jen dva řádky stacku. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-eeb1cf641c3d9e03"></a>
#### 3.3. Česká hláška z těla odpovědi 422 zůstane, číslo glykémie ne

**ID:** `SYMBOL-eeb1cf641c3d9e03` · **Funkce:** `191–200` · **Původní název:** `test_a_http_error_body_with_czech_message_is_kept_but_values_are_not`

**Příprava:** [`sanitize_detail`](../backend/diagnostika-prijem.md#symbol-ab2514296c3e2a22) s `response_excerpt` obsahujícím JSON s českou hláškou a hodnotou 3,2 mmol/L.

**Požadovaný assert contract:** Výsledek není `None`; `response_excerpt` obsahuje `mimo povolený rozsah` a neobsahuje `3.2`.

**Meze:** Jen jedna hláška a jedna hodnota. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-c7953ce72c98106d"></a>
#### 3.4. Pole `detail` mimo allowlist se zahodí

**ID:** `SYMBOL-c7953ce72c98106d` · **Funkce:** `207–219` · **Původní název:** `test_b_detail_drops_everything_outside_allowlist`

**Příprava:** `sanitize_detail` se zprávou `ok` a poli `glucose`, `meal_name`, `note` a `user_email`.

**Požadovaný assert contract:** Výsledek je přesně `{"message": "ok"}`.

**Meze:** Seznam povolených klíčů test sám nevypisuje; vyplývá z docstringu modulu. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-c67ee7d48f830c29"></a>
#### 3.5. Dlouhý stack se ořízne a vnořená zpráva převede na text

**ID:** `SYMBOL-c67ee7d48f830c29` · **Funkce:** `222–226` · **Původní název:** `test_b_detail_values_are_coerced_and_capped`

**Příprava:** `sanitize_detail` se stackem z 50 000 znaků `x` a zprávou jako vnořeným slovníkem.

**Požadovaný assert contract:** Délka `stack` je nejvýš 4000 a `message` je `str`.

**Meze:** Přesnou délku ani tvar převodu test nekontroluje. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-5178395f813f4b08"></a>
#### 3.6. Prázdný nebo neznámý `detail` dá `None`

**ID:** `SYMBOL-5178395f813f4b08` · **Funkce:** `229–232` · **Původní název:** `test_b_empty_detail_becomes_none`

**Příprava:** Tři volání `sanitize_detail` bez další přípravy.

**Požadovaný assert contract:** `sanitize_detail({})`, `sanitize_detail(None)` i `sanitize_detail({"unknown": "x"})` vrátí `None`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-44b104436d4954a4"></a>
#### 3.7. Endpoint bez dotazu a s ID nahrazeným `{id}`

**ID:** `SYMBOL-44b104436d4954a4` · **Funkce:** `253–256` · **Dekorátor:** ř. 239–252 · **Původní název:** `test_c_endpoint_is_templated_and_query_is_dropped`

**Příprava:** Parametrizace `raw, expected` se sedmi instancemi: číselné ID, absolutní URL s dotazem `since`, UUID, 24 hexadecimálních znaků, cesta bez úvodního lomítka, `None` a prázdný řetězec.

**Požadovaný assert contract:** [`normalize_endpoint`](../backend/diagnostika-prijem.md#symbol-f59d1d543f782f94) vrátí postupně `/api/v1/meal-events/{id}`, `/api/v1/glucose/readings/`, `/api/v1/report/{id}`, `/report/{id}`, `/api/v1/foo`, `None` a `None`.

**Meze:** Jen sedm vyjmenovaných tvarů. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-b0466d96e213a7d4"></a>
#### 3.8. Název obrazovky se převede na malá písmena s podtržítky

**ID:** `SYMBOL-b0466d96e213a7d4` · **Funkce:** `259–262` · **Původní název:** `test_c_screen_is_slugified`

**Příprava:** Tři volání [`normalize_screen`](../backend/diagnostika-prijem.md#symbol-b96af7bf3c7a64fa).

**Požadovaný assert contract:** `Bolus Calculator` dá `bolus_calculator`; `Deník / jídla` s okrajovými mezerami dá `den_k_j_dla` (znaky s diakritikou nahradí podtržítko); `None` dá `None`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-3eeb5072903f334d"></a>
#### 3.9. Stejná chyba dá stejný otisk, jiná jiný

**ID:** `SYMBOL-3eeb5072903f334d` · **Funkce:** `269–274` · **Původní název:** `test_d_fingerprint_groups_same_error_and_splits_different_one`

**Příprava:** Tři volání [`compute_fingerprint`](../backend/diagnostika-prijem.md#symbol-d264e4cc7ad0d946) (druh, kód, stav, endpoint, obrazovka); dvě shodná, třetí s kódem `http_500` a stavem 500.

**Požadovaný assert contract:** Shodné vstupy dají stejný otisk, třetí jiný; otisk má 32 znaků.

**Meze:** Algoritmus otisku test nekontroluje. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-8f20d864b07294a9"></a>
#### 3.10. Otisk počítá server ze sloupců řádku

**ID:** `SYMBOL-8f20d864b07294a9` · **Funkce:** `277–286` · **Původní název:** `test_d_fingerprint_is_computed_by_server_not_client`

**Příprava:** Pole schématu `AppErrorItem`; řádek z [`build_row`](../backend/diagnostika-prijem.md#symbol-5507bafe14a22bea) nad [`_item`](#symbol-72e50b1216019cc0).

**Požadovaný assert contract:** `fingerprint` není mezi `AppErrorItem.model_fields`; `fingerprint` řádku se rovná `compute_fingerprint` z jeho `error_kind`, `error_code`, `http_status`, `endpoint` a `screen`.

**Meze:** Docstring tvrdí, že otisk poslaný klientem server ignoruje; test otisk od klienta neposílá, jen ověřuje, že ho schéma nemá. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-d1b420d246319f74"></a>
#### 3.11. Klíč účelu souhlasu je přesně `analytics_diagnostics`

**ID:** `SYMBOL-d1b420d246319f74` · **Funkce:** `293–298` · **Původní název:** `test_e_purpose_key_is_exactly_analytics_diagnostics`

**Příprava:** Import `ANALYTICS_DIAGNOSTICS_PURPOSE` z `utils.diagnostics_consent`.

**Požadovaný assert contract:** Konstanta se rovná `analytics_diagnostics`.

**Meze:** Kontroluje jen hodnotu konstanty. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-1b849f32c6b81ab6"></a>
#### 3.12. Bez souhlasu brána vrátí 403

**ID:** `SYMBOL-1b849f32c6b81ab6` · **Funkce:** `302–321` · **Dekorátor:** ř. 301 · **Původní název:** `test_e_gate_blocks_when_consent_missing`

**Příprava:** `monkeypatch` nahradí `ConsentService` lokální třídou [`test_e_gate_blocks_when_consent_missing.FakeConsentService`](#symbol-80a48a74ba0d0cd7); [`require_diagnostics_consent`](../backend/souhlasy-brany.md#symbol-271eec15b058de15) s uživatelem 1 a `db=object()`.

**Požadovaný assert contract:** Vyhodí `HTTPException` se stavem 403 a `detail` `consent_required:analytics_diagnostics`.

**Meze:** Docstring tvrdí, že se nic neuloží; test ukládání neověřuje, volá jen bránu. Aserce účelu `analytics_diagnostics` uvnitř atrapy účel fakticky neověřuje: její `AssertionError` by [`has_diagnostics_consent`](../backend/souhlasy-brany.md#symbol-7b363895fceb0e53) zachytila jako každou výjimku (`except Exception` → `False`, fail-closed) a brána by vrátila stejnou 403 (zdroj `backend/utils/diagnostics_consent.py`, SHA `66ec965f18550e5a…`; FIND-D3-2180). Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-248a1bc541461588"></a>
#### 3.13. Neznámý stav souhlasu bránu zavře

**ID:** `SYMBOL-248a1bc541461588` · **Funkce:** `325–343` · **Dekorátor:** ř. 324 · **Původní název:** `test_e_gate_is_fail_closed_when_consent_state_is_unknown`

**Příprava:** Náhrada [`test_e_gate_is_fail_closed_when_consent_state_is_unknown.ExplodingConsentService`](#symbol-1f7fc1c2ac6b1b53), jejíž dotaz vyhodí `RuntimeError`.

**Požadovaný assert contract:** [`has_diagnostics_consent`](../backend/souhlasy-brany.md#symbol-7b363895fceb0e53) vrátí `False` a `require_diagnostics_consent` vyhodí `HTTPException`.

**Meze:** Stavový kód výjimky test nekontroluje. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-c7e629b1503f8384"></a>
#### 3.14. Se souhlasem brána projde

**ID:** `SYMBOL-c7e629b1503f8384` · **Funkce:** `347–363` · **Dekorátor:** ř. 346 · **Původní název:** `test_e_gate_passes_when_consent_granted`

**Příprava:** Náhrada [`test_e_gate_passes_when_consent_granted.GrantedConsentService`](#symbol-9dba9395ba5ba0d7).

**Požadovaný assert contract:** `require_diagnostics_consent` vrátí `None`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-9de7f3dc30e5ae44"></a>
#### 3.15. Route příjmu chyb má bránu souhlasu mezi závislostmi

**ID:** `SYMBOL-9de7f3dc30e5ae44` · **Funkce:** `366–378` · **Původní název:** `test_e_ingest_route_is_wired_to_the_gate`

**Příprava:** Router `routers.app_errors.router` a funkce brány.

**Požadovaný assert contract:** Existuje route s metodou `POST` a cestou `/app-errors` a `require_diagnostics_consent` je mezi `call` závislostí první z nich.

**Meze:** Statická kontrola definice routy; HTTP volání neprobíhá. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-02cec859fa7a7327"></a>
#### 3.16. Kód brány se neptá na globální přepínač `consent_enforced`

**ID:** `SYMBOL-02cec859fa7a7327` · **Funkce:** `381–389` · **Původní název:** `test_e_gate_does_not_depend_on_consent_enforced_flag`

**Příprava:** `inspect.getsource` modulu `utils.diagnostics_consent`.

**Požadovaný assert contract:** Text za druhým výskytem trojitých uvozovek (tedy za docstringem modulu) neobsahuje `consent_enforced`.

**Meze:** Textová kontrola zdroje; kdyby modul nezačínal docstringem, dělení by vzalo jiný úsek. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-9bf6a122cd16f62e"></a>
#### 3.17. Dávka dvou položek se přijme a commitne jednou

**ID:** `SYMBOL-9bf6a122cd16f62e` · **Funkce:** `397–408` · **Dekorátor:** ř. 396 · **Původní název:** `test_f_batch_accepts_and_counts`

**Příprava:** [`FakeDb`](#symbol-508d9e9760f486dd) s `inserted=2`; `monkeypatch` nahradí `create_batch_bulk` lambdou vracející počet řádků; [`create_batch`](../backend/diagnostika-prijem.md#symbol-3479031fd4886670) se dvěma položkami s klíči `a` a `b`.

**Požadovaný assert contract:** Výsledek je `(2, 0, [])` a `commits` je 1.

**Meze:** Skutečný zápis do DB se nezkouší. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-5b998c1cd62b698a"></a>
#### 3.18. Dvě položky se stejným klíčem: jedna přijatá, jedna duplicitní

**ID:** `SYMBOL-5b998c1cd62b698a` · **Funkce:** `412–423` · **Dekorátor:** ř. 411 · **Původní název:** `test_f_duplicate_keys_are_duplicates_not_errors`

**Příprava:** Náhrada `create_batch_bulk` lambdou vracející počet řádků; dvě položky s klíčem `same`.

**Požadovaný assert contract:** Přijato 1, duplicit 1, odmítnuto `[]`.

**Meze:** Docstring mluví o opakovaném odeslání celé dávky; test posílá dvě položky v jedné dávce. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-075ebc5410b2f5c3"></a>
#### 3.19. Méně vložených řádků než položek se počítá jako duplicita

**ID:** `SYMBOL-075ebc5410b2f5c3` · **Funkce:** `427–436` · **Dekorátor:** ř. 426 · **Původní název:** `test_f_conflict_in_db_is_reported_as_duplicate`

**Příprava:** Náhrada `create_batch_bulk` lambdou vracející 1; dvě položky s různými klíči.

**Požadovaný assert contract:** Přijato 1, duplicit 1, odmítnuto `[]`.

**Meze:** Docstring popisuje `ON CONFLICT DO NOTHING`; SQL se tu nespouští, počet určuje lambda. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-8a30f2e7c5b9da90"></a>
#### 3.20. Selhání dávky ji celou odmítne a vrátí transakci

**ID:** `SYMBOL-8a30f2e7c5b9da90` · **Funkce:** `440–454` · **Dekorátor:** ř. 439 · **Původní název:** `test_f_failed_batch_rolls_back_and_rejects_all`

**Příprava:** Náhrada `create_batch_bulk` vnořenou funkcí [`test_f_failed_batch_rolls_back_and_rejects_all._boom`](#symbol-38a16876275de28f); dvě položky.

**Požadovaný assert contract:** Přijato 0, odmítnuté položky 2, `rollbacks` 1 a `commits` 0.

**Meze:** Skutečná chyba šifrování se nesimuluje, jen výjimka s jejím jménem v textu. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-2a2cb34ebda0bac6"></a>
#### 3.21. Dávka s 201 položkami neprojde schématem

**ID:** `SYMBOL-2a2cb34ebda0bac6` · **Funkce:** `457–460` · **Původní název:** `test_f_batch_size_is_capped`

**Příprava:** `AppErrorsBatchCreate` s 201 položkami z [`_item`](#symbol-72e50b1216019cc0).

**Požadovaný assert contract:** Vyhodí výjimku libovolného typu.

**Meze:** Hranici 200 položek test přímo nezkouší a typ výjimky nekontroluje. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-08ac0071a227eba7"></a>
#### 3.22. Počet opakování se drží v `occurrence_count` se stropem schématu

**ID:** `SYMBOL-08ac0071a227eba7` · **Funkce:** `463–471` · **Původní název:** `test_f_repeated_error_is_coalesced_by_occurrence_count`

**Příprava:** `build_row` s `occurrence_count` 10 000; vytvoření [`_item`](#symbol-72e50b1216019cc0) s 999 999.

**Požadovaný assert contract:** Řádek má `occurrence_count` 10 000; položka s 999 999 vyhodí výjimku.

**Meze:** Strop schématu ani serveru test nejmenuje číslem. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-113ed5af4eac9847"></a>
#### 3.23. Čas z budoucnosti se přišpendlí na současnost

**ID:** `SYMBOL-113ed5af4eac9847` · **Funkce:** `474–480` · **Původní název:** `test_f_broken_clock_does_not_hide_the_row`

**Příprava:** Položka s časem o 365 dní v budoucnosti; parametr `monkeypatch` test nepoužije.

**Požadovaný assert contract:** `occurred_at` řádku je nejvýš o 1 minutu po aktuálním čase.

**Meze:** Docstring tvrdí, že řádek se nezahodí; samostatnou aserci na to test nemá, ověřuje to jen nepřímo (čtení `occurred_at` by u `None` selhalo). Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-56efb43f3c2e67e2"></a>
#### 3.24. Neznámé hodnoty výčtů se nahradí výchozími

**ID:** `SYMBOL-56efb43f3c2e67e2` · **Funkce:** `483–494` · **Původní název:** `test_f_unknown_enums_fall_back_instead_of_500`

**Příprava:** Položka se zdrojem `martian`, závažností `critical`, platformou `symbian` a metodou `TRACE`.

**Požadovaný assert contract:** `source` je `manual`, `severity` `error`, `platform` `unknown` a `http_method` `None`.

**Meze:** Jen jedna kombinace hodnot. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-ee01fea5c92648fb"></a>
#### 3.25. Prázdný druh chyby se neuloží

**ID:** `SYMBOL-ee01fea5c92648fb` · **Funkce:** `497–499` · **Původní název:** `test_f_empty_error_kind_is_rejected_not_stored`

**Příprava:** Položka s druhem chyby ze tří mezer.

**Požadovaný assert contract:** `build_row` vrátí `None`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-84c807d13932a082"></a>
#### 3.26. Pole `detail` jde do vkládacího příkazu přes šifrování

**ID:** `SYMBOL-84c807d13932a082` · **Funkce:** `507–531` · **Dekorátor:** ř. 506 · **Původní název:** `test_g_detail_is_encrypted_before_insert`

**Příprava:** Náhrada `encrypt_json` v modulu repozitáře vnořenou funkcí [`test_g_detail_is_encrypted_before_insert.fake_encrypt`](#symbol-7ec2b1e48ff62b65); [`FakeDb`](#symbol-508d9e9760f486dd) s `inserted=1`; řádek z `build_row` a [`create_batch_bulk`](../backend/diagnostika-vymaz.md#symbol-df153ff23c8b2517) repozitáře.

**Požadovaný assert contract:** Počet je 1; první zachycená hodnota má `message` `boom`; zkompilovaný první příkaz obsahuje `app_error_log` a `ON CONFLICT` (bez ohledu na velikost písmen).

**Meze:** Docstring tvrdí, že typované sloupce zůstávají nešifrované; test to nekontroluje. Šifrování samo je nahrazené. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-92642d319ed6187d"></a>
#### 3.27. Šifrovaná obálka pole se dešifruje zpět

**ID:** `SYMBOL-92642d319ed6187d` · **Funkce:** `534–544` · **Původní název:** `test_g_field_crypto_roundtrip`

**Příprava:** Fernet s novým klíčem; `_fernet` nahrazen lambdou; [`encrypt_json`](../backend/bezpecnost-zaklad.md#symbol-64b0be91a65592cc) nad slovníkem se zprávou a stackem.

**Požadovaný assert contract:** Obálka má jediný klíč `_enc`, jeho hodnota začíná `gAAAAA` a [`decrypt_json`](../backend/bezpecnost-zaklad.md#symbol-d3f897b287c6d45a) vrátí původní slovník.

**Meze:** Klíč z konfigurace se nepoužije. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-a0d9ff7d99635edd"></a>
#### 3.28. Doslovný tvar dávky z mobilu projde schématem i službou

**ID:** `SYMBOL-a0d9ff7d99635edd` · **Funkce:** `551–591` · **Původní název:** `test_i_payload_from_mobile_is_accepted_as_is`

**Příprava:** Slovník dávky s jednou chybou (tvar `ErrorTelemetry._buildEntry` podle docstringu): `warning`, `DioException.badResponse.422`, metoda `POST`, obrazovka `bolus_calculator`, 3 výskyty a `detail` se čtyřmi poli.

**Požadovaný assert contract:** `AppErrorsBatchCreate` dávku přijme; řádek není `None`, `http_status` je 422, `screen` `bolus_calculator`, `occurrence_count` 3 a `detail.context` `path=fgs`.

**Meze:** Mobilní kód se nečte; tvar je opsaný v testu. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-1c6d1fda4748c8da"></a>
#### 3.29. Dávka bez obrazovky, endpointu a `detail` projde

**ID:** `SYMBOL-1c6d1fda4748c8da` · **Funkce:** `594–613` · **Původní název:** `test_i_payload_without_optional_fields_is_accepted`

**Příprava:** Dávka s jednou chybou ze zdroje `background` bez volitelných polí.

**Požadovaný assert contract:** Řádek má `screen`, `endpoint` i `detail` rovné `None`.

**Meze:** Bez kontroly ostatních polí. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-096a22fb73b3f475"></a>
#### 3.30. Třinácté volání v řadě dostane 429

**ID:** `SYMBOL-096a22fb73b3f475` · **Funkce:** `620–635` · **Původní název:** `test_h_rate_limit_stops_a_looping_client`

**Příprava:** `rl._ENABLED` přes `monkeypatch` na pravdu; požadavek s `x-forwarded-for` a hostitelem klienta z dokumentačního rozsahu adres (hodnota se neopisuje); 12 volání [`app_errors_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-e8e2ab825c3d2064).

**Požadovaný assert contract:** Třinácté volání vyhodí `HTTPException` se stavem 429.

**Meze:** Docstring uvádí 12 dávek za minutu; časové okno test nemění ani neměří. Prázdné kbelíky dává testu automatická fixture [`_rate_limit_isolated`](#symbol-c3d751cc039ee203); hodnotu `_ENABLED` test přepisuje sám. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-6e293d245e53a295"></a>
#### 3.31. Kontext zařízení z dávky se zapíše do řádku

**ID:** `SYMBOL-6e293d245e53a295` · **Funkce:** `693–707` · **Původní název:** `test_j_batch_device_context_lands_in_every_row`

**Příprava:** Položka s verzí `unknown` a bez systému a modelu; kontext [`_device`](#symbol-223ae01ea6d3b033).

**Požadovaný assert contract:** Řádek má model `samsung SM-S911B`, výrobce `samsung`, systém `Android 15 (SDK 35)`, SDK 35, verzi `1.2.3+45` a platformu `android`.

**Meze:** Jen jedna položka. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-1c36296975e414be"></a>
#### 3.32. Verze aplikace z položky má přednost před verzí z dávky

**ID:** `SYMBOL-1c36296975e414be` · **Funkce:** `710–718` · **Původní název:** `test_j_item_app_version_wins_over_batch_context`

**Příprava:** Položka s verzí `1.0.0+1`, kontext s verzí `1.2.3+45`.

**Požadovaný assert contract:** Řádek má `app_version` `1.0.0+1`.

**Meze:** Bez docstringové meze. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-54f3a404d8f328bc"></a>
#### 3.33. Chybějící kontext zařízení řádek nezastaví

**ID:** `SYMBOL-54f3a404d8f328bc` · **Funkce:** `721–730` · **Původní název:** `test_j_missing_device_context_is_not_an_error`

**Příprava:** Položka bez modelu a systému, bez kontextu.

**Požadovaný assert contract:** Řádek není `None`; model, výrobce a SDK jsou `None` a platforma `android`.

**Meze:** Bez docstringové meze. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-d908dc8a857d956f"></a>
#### 3.34. Identifikátory zařízení v kontextu se zahodí

**ID:** `SYMBOL-d908dc8a857d956f` · **Funkce:** `733–766` · **Původní název:** `test_j_device_identifier_cannot_reach_the_row`

**Příprava:** Kontext ze slovníku se šesti povolenými poli a osmi poli identifikátorů zařízení (Android ID dvakrát, sériové číslo, IMEI, IDFV, jméno hostitele, jméno zařízení, reklamní ID; hodnoty se neopisují).

**Požadovaný assert contract:** `model_dump()` kontextu má přesně pole `app_version`, `platform`, `os_version`, `os_sdk`, `device_manufacturer` a `device_model`; JSON řádku s tímto kontextem neobsahuje sedm vyjmenovaných hodnot nebo jejich částí.

**Meze:** Ověřuje zahození polí schématem; hledá jen vyjmenované hodnoty. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-4d4e00789c887fa2"></a>
#### 3.35. Pole kontextu projdou redakcí, normalizací a stropem délky

**ID:** `SYMBOL-4d4e00789c887fa2` · **Funkce:** `769–788` · **Původní název:** `test_j_device_fields_go_through_redaction_and_caps`

**Příprava:** Kontext přes `model_construct` bez validace schématu: systém `Android 15 ` a 200 znaků `x`, výrobce `GOOGLE`, model se sériovým číslem; položka bez modelu.

**Požadovaný assert contract:** Model řádku neobsahuje sériové číslo, výrobce je `google` a délka `os_version` je nejvýš 60.

**Meze:** Konkrétní tvar redakce test nekontroluje. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-f3b67b8478bea317"></a>
#### 3.36. Nesmyslné SDK se zahodí

**ID:** `SYMBOL-f3b67b8478bea317` · **Funkce:** `791–800` · **Původní název:** `test_j_nonsense_sdk_is_dropped_not_stored`

**Příprava:** Pro SDK 0, −5 a 100 000 kopie kontextu [`_device`](#symbol-223ae01ea6d3b033) přes `model_copy`.

**Požadovaný assert contract:** Pro tyto tři hodnoty je `os_sdk` řádku `None`; `AppErrorDeviceContext(os_sdk=100_000)` vyhodí výjimku.

**Meze:** Platné meze SDK test nejmenuje. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-69a08e8e0e5fb4a5"></a>
#### 3.37. Služba předá kontext zařízení do řádků celé dávky

**ID:** `SYMBOL-69a08e8e0e5fb4a5` · **Funkce:** `804–819` · **Dekorátor:** ř. 803 · **Původní název:** `test_j_create_batch_passes_device_to_every_row`

**Příprava:** Náhrada `create_batch_bulk` vnořenou funkcí [`test_j_create_batch_passes_device_to_every_row._capture`](#symbol-33e8e3e0b7ef7f05); `create_batch` se dvěma položkami a kontextem [`_device`](#symbol-223ae01ea6d3b033).

**Požadovaný assert contract:** Zachycené jsou 2 řádky a oba mají výrobce `samsung`.

**Meze:** Kontroluje jen výrobce. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-159719061d76beb8"></a>
#### 3.38. Agregační klíče pokrývají zařízení a router je pustí

**ID:** `SYMBOL-159719061d76beb8` · **Funkce:** `822–831` · **Původní název:** `test_j_aggregation_keys_cover_device_questions`

**Příprava:** `GROUP_COLUMNS` z repozitáře a text `routers/app_errors.py` (cesta od `_BACKEND`).

**Požadovaný assert contract:** Klíče `device`, `manufacturer`, `os`, `os_sdk` a `platform` jsou v `GROUP_COLUMNS`; pro klíče z `GROUP_COLUMNS` obsahuje zdroj routeru řetězec `|klíč` nebo `^(klíč`.

**Meze:** Textová kontrola regulárního výrazu v routeru; validace parametru za běhu se neověřuje. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-d105a380a90a5994"></a>
#### 3.39. Mobilní kontext zařízení nevolá API identifikátorů

**ID:** `SYMBOL-d105a380a90a5994` · **Funkce:** `836–852` · **Původní název:** `test_j_mobile_device_context_never_reads_an_identifier`

**Příprava:** `mobile/lib/core/services/device_context.dart` přes [`_dart_code`](#symbol-10ab185a09566b60); bez souboru `pytest.skip`.

**Požadovaný assert contract:** Kód neobsahuje pět názvů `DEVICE_ID_NEEDLES`, slovo `imei` (bez ohledu na velikost písmen) ani šest názvů `NOT_PROMISED_NEEDLES`.

**Meze:** Textová kontrola; koncové a blokové komentáře zůstávají a mohou dát falešnou shodu. Mobilní zdroj se zde nečetl. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-3aa7275eb969bcf8"></a>
#### 3.40. Mobil posílá kontext zařízení u dávky

**ID:** `SYMBOL-3aa7275eb969bcf8` · **Funkce:** `855–865` · **Původní název:** `test_j_mobile_sends_device_context_per_batch_not_per_error`

**Příprava:** `mobile/lib/core/services/error_telemetry.dart` přes [`_dart_code`](#symbol-10ab185a09566b60); bez souboru `pytest.skip`.

**Požadovaný assert contract:** Kód obsahuje `'device': device` a `DeviceContext` a neobsahuje názvy `DEVICE_ID_NEEDLES`.

**Meze:** Textová kontrola; mobilní zdroj se zde nečetl. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

<a id="symbol-dca84e06c0b3981e"></a>
#### 3.41. Doslovná dávka z mobilu s kontextem zařízení projde

**ID:** `SYMBOL-dca84e06c0b3981e` · **Funkce:** `868–901` · **Původní název:** `test_j_mobile_payload_with_device_is_accepted_as_is`

**Příprava:** Slovník dávky s jednou chybou `fgs_service_died` ze zdroje `background` a kontextem `device`.

**Požadovaný assert contract:** Dávka projde schématem; řádek má model `samsung SM-S911B`, SDK 35 a verzi `1.0.0+1`.

**Meze:** Tvar je opsaný v testu; mobilní kód se nečte. Vazba: bez CALC karty (případ kontroluje redakci, schéma, souhlas nebo ukládání telemetrie chyb, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-app-error-telemetry-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_app_error_telemetry_2026_08.py` · **Umístění:** `1–906` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje kategorie A až H, zdůvodňuje sadu zkušeností s únikem sériových čísel pera a hodnot CGM do logů (AUD8-024) a uvádí, že testy nepotřebují PostgreSQL. Importuje `middleware.rate_limit` jako `rl`, z `repositories.app_error_log_repo` `GROUP_COLUMNS` a `AppErrorLogRepository`, schémata `AppErrorDeviceContext`, `AppErrorItem` a `AppErrorsBatchCreate`, ze služby `AppErrorService`, `compute_fingerprint`, `normalize_endpoint`, `normalize_screen` a `sanitize_detail` a z `utils.log_redaction` `redact_technical`. Konstanty `_BACKEND` a `_MOBILE` (cesty odvozené od souboru testu), `PHI_NEEDLES` (7 syntetických hodnot), `DEVICE_ID_NEEDLES` (5 názvů API identifikátorů) a `NOT_PROMISED_NEEDLES` (6 názvů API) nemají vlastní identitu. Komentář u `NOT_PROMISED_NEEDLES` odkazuje na případ, který podle vyhledání jména leží v modulu `test_consent_analytics_diagnostics_2026_08.py` (nečten). Jeden případ má parametrizaci (7 instancí); `pytestmark` modul nemá.

<a id="symbol-80e4310b9d6a66e4"></a>
#### `setup_schema`

**ID:** `SYMBOL-80e4310b9d6a66e4` · **Umístění:** `57–59` · **Dekorátor:** ř. 56 · **Role:** pomocná definice

Session fixture bez `autouse`; jen předá řízení (`yield`). Stejným jménem jako automatická session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) ji pro tento modul přepisuje, takže se schéma testovací DB nezakládá. Docstring: testy modulu DB nepotřebují. Případy ji jménem nežádají.

<a id="symbol-94872d1c25ac5bf0"></a>
#### `FakeResult`

**ID:** `SYMBOL-94872d1c25ac5bf0` · **Umístění:** `63–68` · **Role:** pomocná definice

Atrapa výsledku dotazu: drží seznam řádků a vydá ho přes `fetchall`. Podle výskytu jména ve zdroji ho žádný z 41 případů modulu nevolá přímo; používá ho helper [`FakeDb`](#symbol-508d9e9760f486dd).

<a id="symbol-596b18cb282525fe"></a>
#### `FakeResult.__init__`

**ID:** `SYMBOL-596b18cb282525fe` · **Umístění:** `64–65` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-94872d1c25ac5bf0)

Vstup: řádky (výchozí prázdný seznam); uloží je.

<a id="symbol-ba17e470ffe95f96"></a>
#### `FakeResult.fetchall`

**ID:** `SYMBOL-ba17e470ffe95f96` · **Umístění:** `67–68` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-94872d1c25ac5bf0)

Vrátí kopii seznamu řádků.

<a id="symbol-508d9e9760f486dd"></a>
#### `FakeDb`

**ID:** `SYMBOL-508d9e9760f486dd` · **Umístění:** `71–91` · **Role:** pomocná definice

Docstring: minimální náhrada `AsyncSession` pro cestu příjmu. Podle výskytu jména ve zdroji ho používá 21 z 41 případů modulu (č. 1, 10, 17, 18, 19, 20, 22, 23, 24, 25, 26, 28, 29, 31, 32, 33, 34, 35, 36, 37, 41).

<a id="symbol-aaeda16571247192"></a>
#### `FakeDb.__init__`

**ID:** `SYMBOL-aaeda16571247192` · **Umístění:** `74–79` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-508d9e9760f486dd)

Vstupy jen jménem: `inserted` (výchozí 1) a `raise_on_execute` (výchozí `None`). Uloží je a založí prázdný seznam `executed` a čítače `commits` a `rollbacks` na 0.

<a id="symbol-d34d43fad4885de9"></a>
#### `FakeDb.execute`

**ID:** `SYMBOL-d34d43fad4885de9` · **Umístění:** `81–85` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-508d9e9760f486dd)

Asynchronní; je-li nastavená výjimka, vyhodí ji, jinak příkaz přidá do `executed` a vrátí [`FakeResult`](#symbol-94872d1c25ac5bf0) s `inserted` řádky tvaru `(i,)`.

<a id="symbol-e5536edc40943274"></a>
#### `FakeDb.commit`

**ID:** `SYMBOL-e5536edc40943274` · **Umístění:** `87–88` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-508d9e9760f486dd)

Asynchronní; zvýší `commits` o 1.

<a id="symbol-c094674f668f21a7"></a>
#### `FakeDb.rollback`

**ID:** `SYMBOL-c094674f668f21a7` · **Umístění:** `90–91` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-508d9e9760f486dd)

Asynchronní; zvýší `rollbacks` o 1.

<a id="symbol-72e50b1216019cc0"></a>
#### `_item`

**ID:** `SYMBOL-72e50b1216019cc0` · **Umístění:** `94–114` · **Role:** pomocná definice

Vstupy: přepisy polí. Vrátí `AppErrorItem` s výchozími hodnotami: čas teď (UTC), zdroj `http`, závažnost `error`, druh `DioException.badResponse`, kód `http_422`, stav 422, metoda `post`, endpoint `/api/v1/insulin/doses/`, obrazovka `Bolus Calculator`, verze `1.0.0+1`, platforma `android`, systém Android 15 (API 35), model `Pixel 8`, počet výskytů 1, `detail` se zprávou `boom` a jedním řádkem stacku a klíč idempotence `idem-1`. Podle výskytu jména ve zdroji ho používá 19 z 41 případů modulu (č. 1, 10, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 31, 32, 33, 34, 35, 36, 37).

<a id="symbol-80a48a74ba0d0cd7"></a>
#### `test_e_gate_blocks_when_consent_missing.FakeConsentService`

**ID:** `SYMBOL-80a48a74ba0d0cd7` · **Umístění:** `307–313` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_blocks_when_consent_missing`](#symbol-1b849f32c6b81ab6)

Lokální náhrada `ConsentService` v případu [`test_e_gate_blocks_when_consent_missing`](#symbol-1b849f32c6b81ab6): konstruktor přijme `db` a nic neuloží, metoda `has_consent` má aserci účelu `analytics_diagnostics` (její selhání by brána zachytila, viz případ 3.12) a vrátí nepravdu. Používá ji jen vlastník, který jí přes `monkeypatch` nahradí `ConsentService` v modulu `utils.diagnostics_consent`.

<a id="symbol-5a53baadc2d3a1d6"></a>
#### `test_e_gate_blocks_when_consent_missing.FakeConsentService.__init__`

**ID:** `SYMBOL-5a53baadc2d3a1d6` · **Umístění:** `308–309` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_blocks_when_consent_missing.FakeConsentService`](#symbol-80a48a74ba0d0cd7)

Konstruktor; přijme `db` a nic nedělá.

<a id="symbol-de01090f881ac431"></a>
#### `test_e_gate_blocks_when_consent_missing.FakeConsentService.has_consent`

**ID:** `SYMBOL-de01090f881ac431` · **Umístění:** `311–313` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_blocks_when_consent_missing.FakeConsentService`](#symbol-80a48a74ba0d0cd7)

Asynchronní; vstupy uživatel a účel. Aserce: účel je `analytics_diagnostics` (selhání by brána zachytila jako výjimku a vrátila 403, viz případ 3.12); vrátí `False`.

<a id="symbol-1f7fc1c2ac6b1b53"></a>
#### `test_e_gate_is_fail_closed_when_consent_state_is_unknown.ExplodingConsentService`

**ID:** `SYMBOL-1f7fc1c2ac6b1b53` · **Umístění:** `331–336` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_is_fail_closed_when_consent_state_is_unknown`](#symbol-248a1bc541461588)

Lokální náhrada `ConsentService` v případu [`test_e_gate_is_fail_closed_when_consent_state_is_unknown`](#symbol-248a1bc541461588): konstruktor přijme `db` a nic neuloží, metoda `has_consent` vyhodí `RuntimeError` s textem „db down“. Používá ji jen vlastník, který jí přes `monkeypatch` nahradí `ConsentService` v modulu `utils.diagnostics_consent`.

<a id="symbol-2f0eb6adaa9f6eb1"></a>
#### `test_e_gate_is_fail_closed_when_consent_state_is_unknown.ExplodingConsentService.__init__`

**ID:** `SYMBOL-2f0eb6adaa9f6eb1` · **Umístění:** `332–333` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_is_fail_closed_when_consent_state_is_unknown.ExplodingConsentService`](#symbol-1f7fc1c2ac6b1b53)

Konstruktor; přijme `db` a nic nedělá.

<a id="symbol-4a99b8013b0242da"></a>
#### `test_e_gate_is_fail_closed_when_consent_state_is_unknown.ExplodingConsentService.has_consent`

**ID:** `SYMBOL-4a99b8013b0242da` · **Umístění:** `335–336` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_is_fail_closed_when_consent_state_is_unknown.ExplodingConsentService`](#symbol-1f7fc1c2ac6b1b53)

Asynchronní; vstupy uživatel a účel. Vyhodí `RuntimeError` s textem „db down“.

<a id="symbol-9dba9395ba5ba0d7"></a>
#### `test_e_gate_passes_when_consent_granted.GrantedConsentService`

**ID:** `SYMBOL-9dba9395ba5ba0d7` · **Umístění:** `350–355` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_passes_when_consent_granted`](#symbol-c7e629b1503f8384)

Lokální náhrada `ConsentService` v případu [`test_e_gate_passes_when_consent_granted`](#symbol-c7e629b1503f8384): konstruktor přijme `db` a nic neuloží, metoda `has_consent` vrátí pravdu. Používá ji jen vlastník, který jí přes `monkeypatch` nahradí `ConsentService` v modulu `utils.diagnostics_consent`.

<a id="symbol-37aa2e136aefb194"></a>
#### `test_e_gate_passes_when_consent_granted.GrantedConsentService.__init__`

**ID:** `SYMBOL-37aa2e136aefb194` · **Umístění:** `351–352` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_passes_when_consent_granted.GrantedConsentService`](#symbol-9dba9395ba5ba0d7)

Konstruktor; přijme `db` a nic nedělá.

<a id="symbol-2e22e3dba751aa1c"></a>
#### `test_e_gate_passes_when_consent_granted.GrantedConsentService.has_consent`

**ID:** `SYMBOL-2e22e3dba751aa1c` · **Umístění:** `354–355` · **Role:** pomocná definice · **Vlastník:** [`test_e_gate_passes_when_consent_granted.GrantedConsentService`](#symbol-9dba9395ba5ba0d7)

Asynchronní; vstupy uživatel a účel. Vrátí `True`.

<a id="symbol-38a16876275de28f"></a>
#### `test_f_failed_batch_rolls_back_and_rejects_all._boom`

**ID:** `SYMBOL-38a16876275de28f` · **Umístění:** `443–444` · **Role:** pomocná definice · **Vlastník:** [`test_f_failed_batch_rolls_back_and_rejects_all`](#symbol-8a30f2e7c5b9da90)

Vstupy `self` a řádky; vyhodí `RuntimeError` s textem `FieldCryptoError`. Používá ji jen vlastník, který jí přes `monkeypatch` nahradí `AppErrorLogRepository.create_batch_bulk`.

<a id="symbol-7ec2b1e48ff62b65"></a>
#### `test_g_detail_is_encrypted_before_insert.fake_encrypt`

**ID:** `SYMBOL-7ec2b1e48ff62b65` · **Umístění:** `515–517` · **Role:** pomocná definice · **Vlastník:** [`test_g_detail_is_encrypted_before_insert`](#symbol-84c807d13932a082)

Vstup: hodnota. Přidá ji do seznamu `seen` vlastníka a vrátí `None` pro `None`, jinak obálku s klíčem `_enc` a zástupným řetězcem (neopisuje se). Používá ji jen vlastník, který jí nahradí `encrypt_json` v modulu repozitáře.

<a id="symbol-10ab185a09566b60"></a>
#### `_dart_code`

**ID:** `SYMBOL-10ab185a09566b60` · **Umístění:** `670–677` · **Role:** pomocná definice

Vstup: cesta. Vrátí text souboru (UTF-8) bez řádků, které po odříznutí mezer začínají `//`; docstring: hledají se volání, ne dokumentace. Koncové a blokové komentáře neodstraňuje. Podle výskytu jména ve zdroji ho používá 2 z 41 případů modulu (č. 39, 40).

<a id="symbol-223ae01ea6d3b033"></a>
#### `_device`

**ID:** `SYMBOL-223ae01ea6d3b033` · **Umístění:** `680–690` · **Role:** pomocná definice

Vstupy: přepisy. Vrátí `AppErrorDeviceContext` s verzí `1.2.3+45`, platformou `android`, systémem `Android 15 (SDK 35)`, SDK 35, výrobcem `samsung` a modelem `samsung SM-S911B`. Podle výskytu jména ve zdroji ho používá 4 z 41 případů modulu (č. 31, 32, 36, 37).

<a id="symbol-33e8e3e0b7ef7f05"></a>
#### `test_j_create_batch_passes_device_to_every_row._capture`

**ID:** `SYMBOL-33e8e3e0b7ef7f05` · **Umístění:** `807–809` · **Role:** pomocná definice · **Vlastník:** [`test_j_create_batch_passes_device_to_every_row`](#symbol-69a08e8e0e5fb4a5)

Vstupy `self` a řádky; přidá řádky do seznamu `seen` vlastníka a vrátí korutinu [`_async`](#symbol-0191b0f8a7d2aa5a) s počtem řádků. Používá ji jen vlastník jako náhradu `create_batch_bulk`.

<a id="symbol-0191b0f8a7d2aa5a"></a>
#### `_async`

**ID:** `SYMBOL-0191b0f8a7d2aa5a` · **Umístění:** `905–906` · **Role:** pomocná definice

Asynchronní; vrátí předanou hodnotu. Slouží jako výsledek náhrad `create_batch_bulk`, které musí vrátit korutinu. Podle výskytu jména ve zdroji ho používá 4 z 41 případů modulu (č. 17, 18, 19, 37).

## Modul 4: `test_auc_pokryti_2026_09_2x.py`

**Zdroj:** `backend/tests/test_auc_pokryti_2026_09_2x.py`

Serverový modul V3-D (září 2026) hlídá AUC jídla a epizody nad a pod rozmezím počítané časem v [`vyhodnot_protokol`](../backend/protokoly-jidel.md#symbol-62272870c6267a09) a pokrytí okna AUC v `meal_auc_service` ([`pokryti_okna_casem`](../backend/meal-auc.md#symbol-bcf0a09044d34d74), [`je_okno_srovnatelne`](../backend/meal-auc.md#symbol-a4eae695b6158e6b), [`run_daily_meal_calculations`](../backend/meal-auc.md#symbol-eda58282ed9358eb)). Podle docstringu se tím úspěch jídla, a tedy ani dávka, nemění a uložené `cgm_before` zůstává, protože ho čte detekce pizza efektu [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b). Čísla jsou podle docstringu testovací, ne doporučení dávky. Glykémie je v mmol/l, AUC v mmol/l·min, čas v minutách. Jménem žádá fixture [`db`](#symbol-497fe0f6123ae3d9), [`test_user`](#symbol-08c681e23b77613f) a [`test_meal`](#symbol-5e348a790e236eab) z `backend/tests/conftest.py`; ty jsou popsané v modulu 1 této stránky. Data zapisuje do skutečné testovací DB (helpery [`_jidlo`](#symbol-a7531afe3d2318b8), [`_davka`](#symbol-0a397d917a4372c5), [`_cgm`](#symbol-88febaae13effc6a), [`_priorita`](#symbol-629c53529035ae66)) a protokol sestavuje [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c). Session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) se uplatní (modul ji nemění). Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Asynchronní případy (15) mají dekorátor `@pytest.mark.asyncio`; dva případy jsou synchronní a DB nepoužívají. Výpočet dávky ani IOB se nehodnotí.

### Dohledatelné test cases

<a id="symbol-75b19cfd437f87cf"></a>
#### 4.1. Stejná křivka po 5 a po 1 minutě dá stejné AUC 240

**ID:** `SYMBOL-75b19cfd437f87cf` · **Funkce:** `124–137` · **Dekorátor:** ř. 123 · **Původní název:** `test_c06_stejna_krivka_1_a_5_min_stejne_auc`

**Příprava:** Dva obědy ([`_obed`](#symbol-8aedded9a1fe4b21)): body [`_trojuhelnik`](#symbol-69ceb21f0662d20e) po 5 min ze zdroje `DEXCOM` (2 dny zpět) a po 1 min ze zdroje `LIBRE` (3 dny zpět), minuty 0–240; [`vyhodnot_protokol`](../backend/protokoly-jidel.md#symbol-62272870c6267a09) u obou.

**Požadovaný assert contract:** AUC obou protokolů je 240,0 ± 1,0.

**Meze:** Docstring popisuje chování před opravou; to se zde nespouští. Medicínská správnost plochy se nehodnotí. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-7246d4d9ebf65233"></a>
#### 4.2. Nepravidelné body dají AUC podle skutečných časů

**ID:** `SYMBOL-7246d4d9ebf65233` · **Funkce:** `141–153` · **Dekorátor:** ř. 140 · **Původní název:** `test_c06_nepravidelne_body_auc_podle_casu`

**Příprava:** Bod `LIBRE` 6,0 ve −3. minutě, 9,0 po 5 min od 5. do 60. minuty a po 15 min od 75. do 240. minuty.

**Požadovaný assert contract:** Stav vyhodnocení je `USPECH` nebo `NEUSPECH` a AUC je 705,0 ± 1,0.

**Meze:** Výsledek úspěchu konkrétně nekontroluje. Výpočet úspěchu jídla a dávky se nehodnotí. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-42d2d4ad8327ece1"></a>
#### 4.3. Deset minut minutového CGM nad rozmezím není epizoda

**ID:** `SYMBOL-42d2d4ad8327ece1` · **Funkce:** `161–167` · **Dekorátor:** ř. 160 · **Původní název:** `test_c06_tar_10_minut_minutoveho_cgm_neni_epizoda`

**Příprava:** [`_libre_s_vykyvem`](#symbol-9a4d63c80e1b9fd4) s hodnotou 11,0 od 60. do 70. minuty.

**Požadovaný assert contract:** `tar_episode` je `False`.

**Meze:** Délku 30 min, od které by šlo o epizodu, test přímo nejmenuje. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-7d4240b9c414fd20"></a>
#### 4.4. Třicet minut nad rozmezím je epizoda při kadenci 1 i 5 min, 25 min ne

**ID:** `SYMBOL-7d4240b9c414fd20` · **Funkce:** `171–186` · **Dekorátor:** ř. 170 · **Původní název:** `test_c06_tar_30_minut_je_epizoda_pri_1_i_5_min`

**Příprava:** Tři obědy: `LIBRE` 11,0 od 60. do 89. minuty (den 2), `DEXCOM` po 5 min 11,0 od 60. do 85. minuty (den 3) a od 60. do 80. minuty (den 4), jinak 7,0.

**Požadovaný assert contract:** První dva protokoly mají `tar_episode` pravdivé, třetí nepravdivé.

**Meze:** Docstring: 30 min je epizoda, 25 min při pětiminutové kadenci ne. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-a4972f959bd29f7d"></a>
#### 4.5. Pět minut minutového CGM pod rozmezím není epizoda, úspěch zůstane neúspěch

**ID:** `SYMBOL-a4972f959bd29f7d` · **Funkce:** `190–198` · **Dekorátor:** ř. 189 · **Původní název:** `test_c06_tbr_5_minut_minutoveho_cgm_neni_epizoda`

**Příprava:** [`_libre_s_vykyvem`](#symbol-9a4d63c80e1b9fd4) s hodnotou 3,5 od 60. do 65. minuty, jinak 7,0.

**Požadovaný assert contract:** Stav je `NEUSPECH`, `success` nepravda a `tbr_episode` nepravda.

**Meze:** Docstring: neúspěch plyne z nadiru pod 3,9 před opravou i po ní. Výpočet úspěchu jídla a dávky se nehodnotí. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md), [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-0e6610bc4f98c67a"></a>
#### 4.6. Tři pětiminutové body pod rozmezím jsou epizoda

**ID:** `SYMBOL-0e6610bc4f98c67a` · **Funkce:** `202–208` · **Dekorátor:** ř. 201 · **Původní název:** `test_c06_tbr_15_minut_je_epizoda_pri_5_min`

**Příprava:** `DEXCOM` po 5 min s hodnotou 3,5 v minutách 60, 65 a 70, jinak 7,0.

**Požadovaný assert contract:** `tbr_episode` je pravda.

**Meze:** Úspěch jídla test nekontroluje. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-c2edd228b273a91c"></a>
#### 4.7. Mezera nad 20 min přeruší epizodu nad rozmezím

**ID:** `SYMBOL-c2edd228b273a91c` · **Funkce:** `212–228` · **Dekorátor:** ř. 211 · **Původní název:** `test_c06_mezera_nad_20_min_preruzi_epizodu`

**Příprava:** `DEXCOM` po 5 min: 11,0 v minutách 60–80 a 110–125, bez bodů v minutách 85–105, jinak 7,0.

**Požadovaný assert contract:** Stav je `USPECH` nebo `NEUSPECH` a `tar_episode` nepravda.

**Meze:** Docstring: dva úseky 25 a 20 min, žádný 30min. Výpočet úspěchu jídla a dávky se nehodnotí. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-3bace5cd277437fb"></a>
#### 4.8. Čisté funkce AUC a epizody počítají časem a mezera se shoduje s `meal_auc_service`

**ID:** `SYMBOL-3bace5cd277437fb` · **Funkce:** `231–244` · **Původní název:** `test_c06_ciste_funkce`

**Příprava:** Body 9,0 po 5 min a po 1 min od 12:00 1. 9. 2026 do 60. minuty; dvojice bodů 9,0 vzdálených 30 min.

**Požadovaný assert contract:** [`auc_nad_baseline`](../backend/protokoly-jidel.md#symbol-9640c99e077e82f0) nad 6,0 dá 180,0 pro obě kadence a 0,0 pro dvojici s mezerou 30 min; `METRIKY_MAX_MEZERA_MIN` se rovná `MAX_AUC_GAP_MIN`; [`ma_epizodu`](../backend/protokoly-jidel.md#symbol-bbe2865c2a4e542d) s podmínkou nad 8,0 a délkou 30,0 je pravda pro prvních 30 minutových bodů a nepravda pro 29.

**Meze:** Hodnotu mezery číslem test nejmenuje, jen shodu konstant (docstring uvádí 20 min). Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-7a8f86ed6259b7d2"></a>
#### 4.9. AUC a epizoda se počítají jen z prioritního senzoru

**ID:** `SYMBOL-7a8f86ed6259b7d2` · **Funkce:** `252–267` · **Dekorátor:** ř. 251 · **Původní název:** `test_v2c4_auc_a_epizody_jen_z_vybraneho_senzoru`

**Příprava:** Preference `dexcom_share` ([`_priorita`](#symbol-629c53529035ae66)); v minutě 0 dvakrát 6,0 (`DEXCOM` i `LIBRE`), `DEXCOM` 7,0 po 5 min od 5. do 235. minuty a `LIBRE` 10,5 po 1 min od 1. do 239. minuty.

**Požadovaný assert contract:** Stav je `USPECH` a `success` pravda; AUC je 232,5 ± 3,0 a `tar_episode` nepravda.

**Meze:** Docstring: test by prošel i na kódu před V3-D; rozdíl dělá jen lichoběžník. Výpočet úspěchu jídla a dávky se nehodnotí. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md), [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-dbadd6cbb8c32d34"></a>
#### 4.10. Výchozí hodnota pro AUC je ze senzoru, ne z ručního měření, a `cgm_before` zůstane

**ID:** `SYMBOL-dbadd6cbb8c32d34` · **Funkce:** `271–285` · **Dekorátor:** ř. 270 · **Původní název:** `test_v2c4_vychozi_hodnota_auc_bez_rucniho_mereni`

**Příprava:** `DEXCOM` 6,0 po 5 min od −25. do −5. minuty, ruční měření 12,0 v minutě 0 (zdroj `manual`) a `DEXCOM` 9,0 po 5 min od 6. do 236. minuty.

**Požadovaný assert contract:** Po sestavení je `cgm_before` 12,0; po vyhodnocení je AUC 690,0 ± 1,0 a `cgm_before` stále 12,0.

**Meze:** Docstring: `cgm_before` čte detekce pizza efektu; tu test nespouští. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-02203adf16957df6"></a>
#### 4.11. Trend před jídlem se počítá jen z prioritního senzoru

**ID:** `SYMBOL-02203adf16957df6` · **Funkce:** `289–302` · **Dekorátor:** ř. 288 · **Původní název:** `test_v2c4_trend_jen_z_vybraneho_senzoru`

**Příprava:** Preference `dexcom_share`; `DEXCOM` 6,0 po 5 min od −25. do 0. minuty, `LIBRE` po 1 min od −25. do −1. minuty stoupající z 5,0 o 4,0/24 za minutu a `DEXCOM` 7,0 po 5 min od 5. minuty.

**Požadovaný assert contract:** `cgm_trend` je `stable` po sestavení i po vyhodnocení a `cgm_trend_rate` je 0,0 ± 1e-6.

**Meze:** Výpočet trendu se nehodnotí. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-2cf45123e5899a8f"></a>
#### 4.12. Detekce pizzy na čisté křivce jednoho senzoru dá stejný výsledek jako před V3-D

**ID:** `SYMBOL-2cf45123e5899a8f` · **Funkce:** `306–353` · **Dekorátor:** ř. 305 · **Původní název:** `test_v2c4_detekce_pizzy_nedotcena`

**Příprava:** Tři večeře v 18:00 (2, 3 a 4 dny zpět) s dávkou 5,0 U k jídlu a 2,0 U o 75 min později ([`_davka`](#symbol-0a397d917a4372c5)), CGM po 10 min z vnořené [`test_v2c4_detekce_pizzy_nedotcena.krivka`](#symbol-4f530fe724db2741) (zdroj `DEXCOM`); protokol se sestaví, nastaví se `outcome_evaluated` a u každé večeře se ověří `cgm_before` 6,0; nakonec `_detect_from_protocols` pro jídlo.

**Požadovaný assert contract:** `protocol_count` 3, `protocols_with_second_dose` 3, `avg_second_dose` 2,0, `detected` pravda, `frequency` `3/3`, `avg_second_rise_time_min` 180 a `suggested_notification_delay_min` 75.

**Meze:** Docstring je vědomě přepsaná stráž (O94 B, O103 B) s citací majitele, která se zde neopisuje. Detekce pizzy ani nabídka druhé dávky se nehodnotí. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-5f0163e19388feab"></a>
#### 4.13. 36 minutových bodů v prvních 35 minutách dá pokrytí kolem 19 %

**ID:** `SYMBOL-5f0163e19388feab` · **Funkce:** `376–383` · **Dekorátor:** ř. 375 · **Původní název:** `test_c13_36_minutovych_bodu_v_prvnich_35_min`

**Příprava:** [`_meal_response`](#symbol-1fa01bdedeb87717) s body 8,0 po 1 min v minutách 0–35.

**Požadovaný assert contract:** Řádek existuje, `cgm_coverage_pct` je 19,4 ± 0,5 a `je_okno_srovnatelne` vrátí nepravdu.

**Meze:** Délku okna 180 min uvádí docstring; test ji nečte. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md), [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-f45ecd6233bad060"></a>
#### 4.14. 34 minutových bodů v jedné části okna dá nízké pokrytí

**ID:** `SYMBOL-f45ecd6233bad060` · **Funkce:** `387–395` · **Dekorátor:** ř. 386 · **Původní název:** `test_c13_libre_34_bodu_pokryti_nizke`

**Příprava:** [`_meal_response`](#symbol-1fa01bdedeb87717) s body 8,0 po 1 min v minutách 100–133.

**Požadovaný assert contract:** Řádek existuje, `cgm_coverage_pct` je pod 25,0 a okno není srovnatelné.

**Meze:** Přesnou hodnotu (docstring kolem 18 %) test nekontroluje. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-079460dad4bd3867"></a>
#### 4.15. Body po 15 minutách přes celé okno dají plné pokrytí

**ID:** `SYMBOL-079460dad4bd3867` · **Funkce:** `399–406` · **Dekorátor:** ř. 398 · **Původní název:** `test_c13_historie_libre_15_min_je_plne_pokryta`

**Příprava:** [`_meal_response`](#symbol-1fa01bdedeb87717) s body 8,0 po 15 min v minutách 0–180 (13 bodů).

**Požadovaný assert contract:** Řádek existuje, `cgm_coverage_pct` je 100,0 ± 0,1 a okno je srovnatelné.

**Meze:** Bez další meze. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-a1a5dd6ea09172bc"></a>
#### 4.16. Díra 40 min se do pokrytí nepočítá

**ID:** `SYMBOL-a1a5dd6ea09172bc` · **Funkce:** `410–417` · **Dekorátor:** ř. 409 · **Původní název:** `test_c13_dira_nad_20_min_se_do_pokryti_nepocita`

**Příprava:** [`_meal_response`](#symbol-1fa01bdedeb87717) s body 8,0 po 5 min v minutách 0–180 kromě 65–95.

**Požadovaný assert contract:** Řádek existuje, `cgm_coverage_pct` je 77,8 ± 0,1 a okno je srovnatelné.

**Meze:** Docstring uvádí, že AUC přes díru se neintegruje; AUC test nečte. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-36eda5ea0a2a178b"></a>
#### 4.17. Práh a podmínka srovnatelnosti okna jsou na jednom místě

**ID:** `SYMBOL-36eda5ea0a2a178b` · **Funkce:** `420–431` · **Původní název:** `test_c13_kontrakt_pro_report`

**Příprava:** Přímá volání funkcí `meal_auc_service`; 36 minutových časů od 12:00 1. 9. 2026.

**Požadovaný assert contract:** `MIN_POKRYTI_SROVNANI_PCT` je 70,0; [`je_okno_srovnatelne`](../backend/meal-auc.md#symbol-a4eae695b6158e6b) je nepravda pro `None` a 69,9 a pravda pro 70,0; [`pokryti_okna_casem`](../backend/meal-auc.md#symbol-bcf0a09044d34d74) dá 19,44 ± 0,01; text [`srovnatelne_okno_clause`](../backend/meal-auc.md#symbol-4a231c80cc66c6a7) obsahuje `cgm_coverage_pct`.

**Meze:** Docstring odkazuje na DK11 a kontrakt pro report V3-A; ten se zde nečetl. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-auc-pokryti-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_auc_pokryti_2026_09_2x.py` · **Umístění:** `1–431` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring shrnuje rozhodnutí C06, O55, O85 a C13 s odkazy na `docs/audit-realizace-2026-09-25/` (nečteno) a hvězdičkou značí případy, které podle autora testu na kódu před opravou spadly; to je tvrzení autora testu, ne zde provedený běh. Importuje `meal_auc_service` jako `mas`, `meal_protocol_service` jako `mps`, `select` a modely `GlucoseReading`, `InsulinDose`, `MealEvent`, `MealProtocol`, `MealResponse` a `UserProfile`. Konstanty `DEXCOM` (`dexcom_g7`) a `LIBRE` (`libre3`) jsou zdroje čtení bez vlastní identity. Nemá `pytestmark` ani parametrizaci.

<a id="symbol-e7ce4995294ebb47"></a>
#### `_den`

**ID:** `SYMBOL-e7ce4995294ebb47` · **Umístění:** `46–48` · **Role:** pomocná definice

Vstupy: počet dní zpět, hodina a minuta (výchozí 0). Vrátí aktuální čas UTC posunutý o dny zpět s nastavenou hodinou a minutou a nulovými sekundami. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 12); dále helpery [`_meal_response`](#symbol-1fa01bdedeb87717) a [`_obed`](#symbol-8aedded9a1fe4b21).

<a id="symbol-a7531afe3d2318b8"></a>
#### `_jidlo`

**ID:** `SYMBOL-a7531afe3d2318b8` · **Umístění:** `51–59` · **Role:** pomocná definice

Asynchronní; vstupy `db`, id uživatele, jídlo a čas. Přidá `MealEvent` se jménem ze snímku jídla, náhodným klíčem idempotence, porcí 1,0 `porce` a zdrojem `mobile`, provede `flush` a vrátí ho. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 12); dále helpery [`_meal_response`](#symbol-1fa01bdedeb87717) a [`_obed`](#symbol-8aedded9a1fe4b21).

<a id="symbol-0a397d917a4372c5"></a>
#### `_davka`

**ID:** `SYMBOL-0a397d917a4372c5` · **Umístění:** `62–68` · **Role:** pomocná definice

Asynchronní; vstupy `db`, id uživatele, množství (U), čas a volitelné id jídla. Přidá `InsulinDose` typu `rapid` (NovoRapid, zdroj `novopen6`, ne plnění) a provede `flush`. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 12); dále helper [`_obed`](#symbol-8aedded9a1fe4b21).

<a id="symbol-88febaae13effc6a"></a>
#### `_cgm`

**ID:** `SYMBOL-88febaae13effc6a` · **Umístění:** `71–75` · **Role:** pomocná definice

Vstupy: `db`, id uživatele, čas, hodnota (mmol/l), zdroj (výchozí `DEXCOM`) a další pole. Přidá `GlucoseReading` s hodnotou zaokrouhlenou na 2 místa a náhodným klíčem; `flush` neprovádí. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 12); dále helpery [`_meal_response`](#symbol-1fa01bdedeb87717) a [`_obed`](#symbol-8aedded9a1fe4b21).

<a id="symbol-ee505e85031875f7"></a>
#### `_protokol`

**ID:** `SYMBOL-ee505e85031875f7` · **Umístění:** `78–82` · **Role:** pomocná definice

Asynchronní; vstupy `db` a id jídla. Vrátí `MealProtocol` daného jídla dotazem s `populate_existing` (`scalar_one`). Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 12); dále helper [`_obed`](#symbol-8aedded9a1fe4b21).

<a id="symbol-629c53529035ae66"></a>
#### `_priorita`

**ID:** `SYMBOL-629c53529035ae66` · **Umístění:** `85–92` · **Role:** pomocná definice

Asynchronní; vstupy `db`, id uživatele a preferovaný zdroj. Přidá `UserProfile` (ICR 10,0, ruční ISF 2,0, cíl po jídle 6,0) s preferencí CGM `prefer` a daným zdrojem, nebo `latest` bez zdroje, a provede `flush`. Podle výskytu jména ve zdroji ho používá 2 z 17 případů modulu (č. 9, 11).

<a id="symbol-8aedded9a1fe4b21"></a>
#### `_obed`

**ID:** `SYMBOL-8aedded9a1fe4b21` · **Umístění:** `95–105` · **Role:** pomocná definice

Asynchronní; vstupy `db`, id uživatele, jídlo, body (minuta, hodnota, zdroj) a jménem den zpět (výchozí 2). Ve 12:00 daného dne zapíše jídlo ([`_jidlo`](#symbol-a7531afe3d2318b8)) a dávku 6,0 U k jídlu ([`_davka`](#symbol-0a397d917a4372c5)), body CGM ([`_cgm`](#symbol-88febaae13effc6a)) s posunem v minutách (záporné = před jídlem), provede `flush`, sestaví protokol `build_protocol` a vrátí ho ([`_protokol`](#symbol-ee505e85031875f7)). Podle výskytu jména ve zdroji ho používá 10 z 17 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 9, 10, 11).

<a id="symbol-69ceb21f0662d20e"></a>
#### `_trojuhelnik`

**ID:** `SYMBOL-69ceb21f0662d20e` · **Umístění:** `108–116` · **Role:** pomocná definice

Vstup: minuta. Vrátí 6,0 + 4,0 × m/60 do 60. minuty, potom lineární pokles na 6,0 do 120. minuty a dál 6,0 (mmol/l). Docstring: plocha nad 6,0 je 240 mmol/l·min. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 1).

<a id="symbol-9a4d63c80e1b9fd4"></a>
#### `_libre_s_vykyvem`

**ID:** `SYMBOL-9a4d63c80e1b9fd4` · **Umístění:** `156–157` · **Role:** pomocná definice

Vstupy: od, do, hodnota a ostatní hodnota (výchozí 7,0). Vrátí body po 1 min od 0. do 240. minuty ze zdroje `LIBRE` se zadanou hodnotou v intervalu od (včetně) do (bez), jinak s ostatní hodnotou. Podle výskytu jména ve zdroji ho používá 3 z 17 případů modulu (č. 3, 4, 5).

<a id="symbol-4f530fe724db2741"></a>
#### `test_v2c4_detekce_pizzy_nedotcena.krivka`

**ID:** `SYMBOL-4f530fe724db2741` · **Umístění:** `324–331` · **Role:** pomocná definice · **Vlastník:** [`test_v2c4_detekce_pizzy_nedotcena`](#symbol-2cf45123e5899a8f)

Vnořená funkce; vstup: minuta. Po částech lineární křivka: 6,0 → 9,0 do 40. minuty, pokles na 6,3 do 100. minuty, vzestup na 9,0 do 180. minuty a dál pokles o 1 mmol/l za 60 min. Používá ji jen vlastník pro body CGM po 10 min.

<a id="symbol-1fa01bdedeb87717"></a>
#### `_meal_response`

**ID:** `SYMBOL-1fa01bdedeb87717` · **Umístění:** `360–372` · **Role:** pomocná definice

Asynchronní; vstupy `db`, id uživatele, jídlo a body (minuta, hodnota). Zapíše jídlo ve 12:00 předevčírem, výchozí čtení 6,0 ze zdroje `LIBRE` 10 min před jídlem a body `LIBRE`, provede `flush`, spustí [`run_daily_meal_calculations`](../backend/meal-auc.md#symbol-eda58282ed9358eb) a vrátí řádek `MealResponse` jídla nebo `None`. Podle výskytu jména ve zdroji ho používá 4 z 17 případů modulu (č. 13, 14, 15, 16).

## Modul 5: `test_audit_codex2_security_2026_07.py`

**Zdroj:** `backend/tests/test_audit_codex2_security_2026_07.py`

Serverový modul AUDIT-CODEX-2 (červenec 2026) hlídá tři bezpečnostní nálezy: klíč rate limitu z hlavičky `X-Real-IP`, ne z `X-Forwarded-For` ([`_client_ip`](../backend/bezpecnost-zaklad.md#symbol-212af10a140dbd1b)), ukládání refresh tokenu jen jako otisk SHA-256 ([`hash_token`](../backend/bezpecnost-zaklad.md#symbol-4083fc6709df6aa5), [`RefreshTokenRepository`](../backend/autentizace.md#symbol-0d21797e58c487ce)) a šifrování tokenů Oura ([`_encrypt`](../backend/oura-provider-auth.md#symbol-d754cd99aa997c89), [`_decrypt`](../backend/oura-provider-auth.md#symbol-b4103414cb3dd25b)). Jménem žádá fixture [`db`](#symbol-497fe0f6123ae3d9) a [`test_user`](#symbol-08c681e23b77613f) z `backend/tests/conftest.py`; ty jsou popsané v modulu 1 této stránky. Session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) se uplatní (modul ji nemění); skutečnou testovací DB používá jen případ 5. Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Jeden asynchronní případ má dekorátor `@pytest.mark.asyncio`, ostatní jsou synchronní a dva žádají vestavěnou fixture `monkeypatch`. Syntetické tokeny a adresy IP se neopisují. Výpočet dávky, IOB ani alarmů modul neověřuje.

### Dohledatelné test cases

<a id="symbol-61b558207090f8f3"></a>
#### 5.1. Klíč rate limitu se bere z `X-Real-IP`

**ID:** `SYMBOL-61b558207090f8f3` · **Funkce:** `23–27` · **Původní název:** `test_client_ip_prefers_trusted_real_ip`

**Příprava:** Požadavek [`_fake_request`](#symbol-ed4d97c0a217b894) s hlavičkami `x-real-ip` a `x-forwarded-for` (adresy se neopisují).

**Požadovaný assert contract:** [`_client_ip`](../backend/bezpecnost-zaklad.md#symbol-212af10a140dbd1b) vrátí hodnotu `x-real-ip`.

**Meze:** Hodnoty jsou z dokumentačních rozsahů adres. Vazba: bez CALC karty (případ kontroluje bezpečnostní mechanismus, ne glykemické hodnoty).

<a id="symbol-7eff261e5a562b4c"></a>
#### 5.2. Různé `X-Forwarded-For` při stejné `X-Real-IP` dají stejný klíč

**ID:** `SYMBOL-7eff261e5a562b4c` · **Funkce:** `30–38` · **Původní název:** `test_client_ip_ignores_spoofed_xff_same_bucket`

**Příprava:** Tři požadavky se stejnou `x-real-ip` a dvěma různými nebo chybějící `x-forwarded-for`.

**Požadovaný assert contract:** `_client_ip` vrátí pro všechny tři stejnou hodnotu rovnou `x-real-ip`.

**Meze:** Docstring: dokud nginx nastavuje stejnou hlavičku; nginx se zde nečetl. Vazba: bez CALC karty (případ kontroluje bezpečnostní mechanismus, ne glykemické hodnoty).

<a id="symbol-195fd6070d64093e"></a>
#### 5.3. Bez `X-Real-IP` se použije adresa spojení, bez klienta `unknown`

**ID:** `SYMBOL-195fd6070d64093e` · **Funkce:** `41–46` · **Původní název:** `test_client_ip_falls_back_to_connection_host`

**Příprava:** Požadavek bez hlaviček s hostitelem a požadavek bez klienta.

**Požadovaný assert contract:** První vrátí adresu hostitele, druhý `unknown`.

**Meze:** Komentář: přímý přístup mimo nginx. Vazba: bez CALC karty (případ kontroluje bezpečnostní mechanismus, ne glykemické hodnoty).

<a id="symbol-1dd335a5da970357"></a>
#### 5.4. Otisk tokenu je deterministický hexadecimální SHA-256 a liší se od vstupu

**ID:** `SYMBOL-1dd335a5da970357` · **Funkce:** `50–60` · **Původní název:** `test_hash_token_deterministic_and_not_plaintext`

**Příprava:** [`hash_token`](../backend/bezpecnost-zaklad.md#symbol-4083fc6709df6aa5) dvakrát nad syntetickým tokenem a jednou nad jiným tokenem (hodnoty se neopisují).

**Požadovaný assert contract:** Oba otisky jsou stejné, liší se od vstupu, mají 64 znaků z `0123456789abcdef` a otisk jiného tokenu je jiný.

**Meze:** Algoritmus SHA-256 vyplývá jen z délky a komentáře. Vazba: bez CALC karty (případ kontroluje bezpečnostní mechanismus, ne glykemické hodnoty).

<a id="symbol-ded37375caac1969"></a>
#### 5.5. Refresh token se ukládá jako otisk a hledá i odvolává podle původní hodnoty

**ID:** `SYMBOL-ded37375caac1969` · **Funkce:** `64–86` · **Dekorátor:** ř. 63 · **Původní název:** `test_refresh_token_stored_and_matched_as_hash`

**Příprava:** Fixture [`db`](#symbol-497fe0f6123ae3d9) a [`test_user`](#symbol-08c681e23b77613f); [`RefreshTokenRepository`](../backend/autentizace.md#symbol-0d21797e58c487ce) nad `db`, syntetický refresh token (neopisuje se), platnost 30 dní.

**Požadovaný assert contract:** [`create`](../backend/autentizace.md#symbol-df2a6f1d272a5aec) uloží řádek, jehož `token` se liší od vstupu a rovná se `hash_token` vstupu; [`get_valid`](../backend/autentizace.md#symbol-c7b758004a886dab) s původním tokenem najde řádek se stejným `id`; jiný token vrátí `None`; po [`revoke`](../backend/autentizace.md#symbol-8d4fff2aaaeb92fd) s původním tokenem vrátí `get_valid` `None`.

**Meze:** Pracuje se skutečnou testovací DB (po testu rollback fixture `db`). Vazba: bez CALC karty (případ kontroluje bezpečnostní mechanismus, ne glykemické hodnoty).

<a id="symbol-8c91accde89dd9af"></a>
#### 5.6. Token Oura se zašifruje a dešifruje zpět

**ID:** `SYMBOL-8c91accde89dd9af` · **Funkce:** `90–101` · **Původní název:** `test_oura_token_encrypt_decrypt_roundtrip`

**Příprava:** `monkeypatch` nastaví `settings.credentials_encryption_key` na nový klíč Fernet; syntetický access token Oura (neopisuje se).

**Požadovaný assert contract:** [`_encrypt`](../backend/oura-provider-auth.md#symbol-d754cd99aa997c89) vrátí hodnotu různou od vstupu a [`_decrypt`](../backend/oura-provider-auth.md#symbol-b4103414cb3dd25b) ji vrátí na původní token.

**Meze:** Uložení do DB se nezkouší. Vazba: bez CALC karty (případ kontroluje bezpečnostní mechanismus, ne glykemické hodnoty).

<a id="symbol-b09380cca8a09a58"></a>
#### 5.7. Bez klíče šifrování tokenu Oura selže

**ID:** `SYMBOL-b09380cca8a09a58` · **Funkce:** `104–111` · **Původní název:** `test_oura_encrypt_fails_closed_without_key`

**Příprava:** `monkeypatch` nastaví prázdné `credentials_encryption_key` i `garmin_encryption_key`.

**Požadovaný assert contract:** `_encrypt` vyhodí `ValueError`.

**Meze:** Text chyby test nekontroluje. Vazba: bez CALC karty (případ kontroluje bezpečnostní mechanismus, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-audit-codex2-security-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_audit_codex2_security_2026_07.py` · **Umístění:** `1–111` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje nálezy B1 až B3; podle docstringu se jako otisk ukládá i token pro reset hesla, vlastní případ k tomu modul nemá. Importuje `Headers` ze Starlette; testované funkce importují případy až v těle. Nemá `pytestmark` ani parametrizaci.

<a id="symbol-ed4d97c0a217b894"></a>
#### `_fake_request`

**ID:** `SYMBOL-ed4d97c0a217b894` · **Umístění:** `16–19` · **Role:** pomocná definice

Vstupy: slovník hlaviček a hostitel (výchozí soukromá adresa, hodnota se neopisuje; `None` znamená bez klienta). Vrátí `SimpleNamespace` s `headers` jako `Headers` a `client` s `host`, nebo s `client` rovným `None`. Docstring: minimální napodobenina požadavku pro `_client_ip()`. Podle výskytu jména ve zdroji ho používá 3 z 7 případů modulu (č. 1, 2, 3).

## Modul 6: `test_audit_fixes_2026_06.py`

**Zdroj:** `backend/tests/test_audit_fixes_2026_06.py`

Serverový modul AUDIT-FIX 2026-06 obsahuje cílené regresní testy oprav: reset hesla zapisuje `hashed_password` a odvolá refresh tokeny ([`reset_password`](../backend/autentizace.md#symbol-9d1166440475cf5b)), větev „sníst sacharidy“ návrhu dávky vrátí slovník bez `UnboundLocalError`, blok při nízké glykémii, absolutní strop dávky, blok směsného inzulinu, čerstvost CGM a přijetí návrhu ([`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb), [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02), [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7), [`_is_cgm_stale`](../backend/bolus-pomocne.md#symbol-36f31d29b2acfa85)). Výpočet dávky ani prahy se zde nehodnotí; stránka jen popisuje, co testy požadují. DB nahrazují [`FakeDb`](#symbol-62b370e5e6f0971a) a [`FakeResult`](#symbol-730e3ca75cef93ef), které vracejí připravené výsledky v pořadí volání; serverové IOB nahrazuje [`_fake_server_iob`](#symbol-c219bf28d17ece5e) a detekci zpožděného vstřebávání [`_fake_pizza`](#symbol-e1ea3a28b00e1d97). Modul přepisuje session fixture `setup_schema` prázdnou verzí [`setup_schema`](#symbol-55c8158a5b87cf0d). Z `tests/test_bolus_golden.py` importuje fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791), která se podle komentáře uplatní automaticky a drží vypočtený ISF mimo atrapu DB. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Tři případy žádají vestavěnou fixture `monkeypatch`. Asynchronní případy (8) nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-5de1910d94b03850"></a>
#### 6.1. Glykémie 3,0 vrátí návrh bez dávky s blokem G3 a uloží ho

**ID:** `SYMBOL-5de1910d94b03850` · **Funkce:** `118–137` · **Původní název:** `test_g3_hard_block_below_39`

**Příprava:** [`FakeDb`](#symbol-62b370e5e6f0971a) bez připravených výsledků; [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s uživatelem 1, jídlem 10, porcí 1,0, CGM 3,0, IOB 0,0 a trendem `stable`.

**Požadovaný assert contract:** Výsledek je slovník: `suggested_dose` 0, `eat_carbs_instead` pravda, `G3_hypo_block` v `breakdown.guardrails_applied`, některé varování obsahuje `hypoglykémie` (po převodu na malá písmena), atrapa je commitnutá a přidaný je jeden návrh s dávkou 0 a `G3_hypo_block` v `guardrails_triggered`.

**Meze:** Komentář (13. 10. 2026) zdůvodňuje diakritiku textu varování. Docstring popisuje hranici bloku; výpočet dávky ani prahy tato stránka nehodnotí. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-8947fb361c70c7e4"></a>
#### 6.2. Glykémie 3,9 blok G3 nespustí a návrh skončí na nedostatku dat

**ID:** `SYMBOL-8947fb361c70c7e4` · **Funkce:** `140–155` · **Původní název:** `test_g3_hard_block_boundary_39_not_blocked`

**Příprava:** Náhrada `_compute_server_iob` hodnotou 0,0 ([`_fake_server_iob`](#symbol-c219bf28d17ece5e)); atrapa se čtyřmi výsledky (0, dvakrát prázdné protokoly, 0); CGM 3,9.

**Požadovaný assert contract:** `suggested_dose` je `None` a `G7_insufficient_data` je v `guardrails_applied`.

**Meze:** Test zkouší jen hodnotu 3,9. Výpočet dávky ani prahy tato stránka nehodnotí. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-383fb82058812e70"></a>
#### 6.3. Vysoké IOB vede na větev „sníst sacharidy“, která vrátí slovník

**ID:** `SYMBOL-383fb82058812e70` · **Funkce:** `159–191` · **Původní název:** `test_eat_carbs_branch_returns_dict_no_unbound_local`

**Příprava:** Náhrady `detect_delayed_absorption` ([`_fake_pizza`](#symbol-e1ea3a28b00e1d97)) a serverového IOB 12,0; atrapa: 0, tři protokoly po 6,0 U ([`_protocol`](#symbol-e911f2ff554d638f)), profil ([`_profile_row`](#symbol-74d7593ea08b1ade)), 0, `None` pro TDD a 0; CGM 5,5, IOB 12,0, `cgm_fresh` pravda.

**Požadovaný assert contract:** Slovník s `suggested_dose` 0, `eat_carbs_instead` pravda, `recommended_carbs_g` nejméně 5, `M279_eat_carbs` v `guardrails_applied`, `midi_count` 3, `confidence` `medium` a `breakdown.iob_adjustment` −12,0; atrapa je commitnutá a přidaný návrh má dávku 0.

**Meze:** Komentáře rozepisují složky výpočtu; ty se zde nehodnotí. Pořadí výsledků atrapy je pevné a podle komentářů odpovídá pořadí dotazů služby. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-14c705bd8bcc1b51"></a>
#### 6.4. Bez TDD se dávka omezí absolutním stropem

**ID:** `SYMBOL-14c705bd8bcc1b51` · **Funkce:** `195–220` · **Původní název:** `test_absolute_cap_applied_without_tdd`

**Příprava:** Náhrady jako v předchozím případu se serverovým IOB 0,0; atrapa: 0, pět protokolů po 40,0 U, profil, 0, prázdné TDD, 0 a prázdná historie; CGM 6,0, `cgm_fresh` pravda.

**Požadovaný assert contract:** `suggested_dose` se rovná `bcs.ABSOLUTE_MAX_BOLUS_U`, `G_abs_cap` je v `guardrails_applied` a přidaný návrh má tutéž dávku.

**Meze:** Docstring uvádí strop 30 U (B2, 1. 10. 2026); hodnotu konstanty tento případ nečte. Výpočet dávky ani prahy tato stránka nehodnotí. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-aa8ff0857ebc655a"></a>
#### 6.5. Směsný inzulin návrh dávky zablokuje

**ID:** `SYMBOL-aa8ff0857ebc655a` · **Funkce:** `223–235` · **Původní název:** `test_mixed_insulin_blocks_bolus_recommendation`

**Příprava:** Atrapa s jediným výsledkem 1; CGM 7,0, `cgm_fresh` pravda.

**Požadovaný assert contract:** `suggested_dose` je `None`, `confidence` `low`, `G_mixed_insulin_unsupported` je v `guardrails_applied`, zpráva obsahuje `směsného inzulínu` a nic se nepřidá.

**Meze:** Bez docstringu; význam výsledku 1 vyplývá jen z kódu testu. Výpočet dávky ani prahy tato stránka nehodnotí. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-fba2e1d664bf192e"></a>
#### 6.6. Čas CGM v budoucnosti není nikdy čerstvý

**ID:** `SYMBOL-fba2e1d664bf192e` · **Funkce:** `238–242` · **Původní název:** `test_future_cgm_timestamp_is_never_fresh`

**Příprava:** Čas 12:00 11. 7. 2026 UTC.

**Požadovaný assert contract:** [`_is_cgm_stale`](../backend/bolus-pomocne.md#symbol-36f31d29b2acfa85) s prvním argumentem `True`, časem měření o 1 µs po tomto čase a tímto časem vrátí `True`.

**Meze:** Bez docstringu; význam prvního argumentu se zde nečetl, popis vychází z volání. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-1ad80f89cd54b967"></a>
#### 6.7. Návrh starý 6 minut nejde přijmout

**ID:** `SYMBOL-1ad80f89cd54b967` · **Funkce:** `245–261` · **Původní název:** `test_expired_bolus_suggestion_cannot_be_accepted`

**Příprava:** Návrh vytvořený před 6 minutami bez skutečné dávky; atrapa vrátí návrh; [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) s dávkou 2,0, CGM 6,0 s aktuálním časem a IOB 0,0.

**Požadovaný assert contract:** Výsledek je `{"status": "expired"}` a `actual_dose` návrhu zůstane `None`.

**Meze:** Platnost návrhu v minutách test nejmenuje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-aa94b7600b9728f8"></a>
#### 6.8. Přijetí návrhu bez aktuálních vstupů vyžaduje nové ověření

**ID:** `SYMBOL-aa94b7600b9728f8` · **Funkce:** `264–274` · **Původní název:** `test_bolus_acceptance_requires_current_inputs`

**Příprava:** Čerstvý návrh; `confirm_suggestion` jen s dávkou 2,0, bez CGM a IOB.

**Požadovaný assert contract:** Výsledek je `{"status": "revalidation_required"}` a `actual_dose` zůstane `None`.

**Meze:** Bez docstringu. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-85c9a3b807289c33"></a>
#### 6.9. Společná omezení: absolutní strop platí vždy, podíl TDD jen upozorní

**ID:** `SYMBOL-85c9a3b807289c33` · **Funkce:** `277–302` · **Původní název:** `test_shared_guardrails_absolute_cap_unit`

**Příprava:** Dvě volání [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02): 50,0 U bez TDD; 18,0 U s TDD 30,0, IOB 0,0 a seznamem `limits`.

**Požadovaný assert contract:** První vrátí `ABSOLUTE_MAX_BOLUS_U`, které se rovná 30,0, a `G_abs_cap` je v seznamu omezení. Druhé vrátí 18,0 bez `G2_kombiob_limit` a `G_abs_cap` a `limits` je přesně jeden záznam `G_tdd40_warning` typu `warning` s hodnotami od a do 18,0 a limitem 12,0.

**Meze:** Docstring popisuje přepsaný zamčený test (B2, 1. 10. 2026). Výpočet dávky ani prahy tato stránka nehodnotí. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-041caa7fe6025d3d"></a>
#### 6.10. Při záporné potřebě omezení nepodlažují dávku

**ID:** `SYMBOL-041caa7fe6025d3d` · **Funkce:** `305–313` · **Původní název:** `test_shared_guardrails_icr_no_floor_when_need_negative`

**Příprava:** `_apply_shared_guardrails` s 5,0 U, relativním stropem 10,0, CGM 6,0, IOB 10,0 a TDD 20,0.

**Požadovaný assert contract:** Výsledná dávka je nejvýš 0 a `G2_kombiob_limit` je v seznamu omezení.

**Meze:** Komentář uvádí očekávané −2,0; test kontroluje jen nekladnost. Výpočet dávky ani prahy tato stránka nehodnotí. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-6c56e834b6eca534"></a>
#### 6.11. Reset hesla změní `hashed_password`, spotřebuje token a odvolá refresh tokeny

**ID:** `SYMBOL-6c56e834b6eca534` · **Funkce:** `317–343` · **Původní název:** `test_reset_password_updates_hashed_password_and_revokes_tokens`

**Příprava:** Uživatel 7 s původním otiskem, nepoužitý token platný hodinu a dva neodvolané refresh tokeny; atrapa vrátí token, uživatele a oba refresh tokeny; [`reset_password`](../backend/autentizace.md#symbol-9d1166440475cf5b) s požadavkem s tokenem a novým heslem (hodnoty se neopisují).

**Požadovaný assert contract:** Zpráva odpovědi obsahuje `success`; `hashed_password` se změnil a [`verify_password`](../backend/bezpecnost-zaklad.md#symbol-bc433b802d055403) s novým heslem ho přijme; atribut `password_hash` uživatel nemá; token je použitý; oba refresh tokeny jsou odvolané a atrapa je commitnutá.

**Meze:** Pracuje nad atrapou; skutečnou DB ani odeslání e-mailu nezkouší. Vazba: bez CALC karty (případ kontroluje bezpečnostní mechanismus, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-audit-fixes-2026-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_audit_fixes_2026_06.py` · **Umístění:** `1–343` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje opravy FIX #1, FIX #2/C1, C3 a C6 a uvádí, že testy nepotřebují PostgreSQL. Importuje `services.meal_protocol_service` jako `mps`, `ResetPasswordRequest` a `reset_password`, `services.bolus_calculator_service` jako `bcs`, `verify_password` a z modulu `tests.test_bolus_golden` fixture `bez_vypocteneho_isf` (komentář V2c-B, 25. 9. 2026). Nemá `pytestmark` ani parametrizaci. Odkazy na reference dávky slouží jen k dohledání; hodnoty a prahy se nehodnotí.

<a id="symbol-55c8158a5b87cf0d"></a>
#### `setup_schema`

**ID:** `SYMBOL-55c8158a5b87cf0d` · **Umístění:** `30–32` · **Dekorátor:** ř. 29 · **Role:** pomocná definice

Session fixture bez `autouse`; jen předá řízení (`yield`). Stejným jménem jako automatická session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) ji pro tento modul přepisuje, takže se schéma testovací DB nezakládá. Docstring: testy modulu DB nepotřebují. Případy ji jménem nežádají.

<a id="symbol-730e3ca75cef93ef"></a>
#### `FakeResult`

**ID:** `SYMBOL-730e3ca75cef93ef` · **Umístění:** `36–58` · **Role:** pomocná definice

Atrapa výsledku dotazu s předvyplněnými hodnotami pro `scalars().all()`, `scalar()`, `scalar_one_or_none()`, `fetchone()` a `fetchall()`. Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 2, 3, 4, 5, 7, 8, 11).

<a id="symbol-a6d46e8db58b12e1"></a>
#### `FakeResult.__init__`

**ID:** `SYMBOL-a6d46e8db58b12e1` · **Umístění:** `37–43` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-730e3ca75cef93ef)

Vstupy jen jménem: `scalars_all`, `scalar`, `fetchone`, `scalar_one_or_none` a `fetchall`; chybějící seznamy nahradí prázdnými.

<a id="symbol-f42c882246264266"></a>
#### `FakeResult.scalars`

**ID:** `SYMBOL-f42c882246264266` · **Umístění:** `45–46` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-730e3ca75cef93ef)

Vrátí `SimpleNamespace` s metodou `all` (lambda níže), která vrátí kopii seznamu `scalars_all`.

<a id="symbol-a89362fd58485d07"></a>
#### `FakeResult.scalar`

**ID:** `SYMBOL-a89362fd58485d07` · **Umístění:** `48–49` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-730e3ca75cef93ef)

Vrátí uloženou hodnotu `scalar`.

<a id="symbol-98296de8514228fd"></a>
#### `FakeResult.scalar_one_or_none`

**ID:** `SYMBOL-98296de8514228fd` · **Umístění:** `51–52` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-730e3ca75cef93ef)

Vrátí uloženou hodnotu `scalar_one_or_none`.

<a id="symbol-1310163cb873ced0"></a>
#### `FakeResult.fetchone`

**ID:** `SYMBOL-1310163cb873ced0` · **Umístění:** `54–55` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-730e3ca75cef93ef)

Vrátí uloženou hodnotu `fetchone`.

<a id="symbol-ef638bf0bc4fd7b3"></a>
#### `FakeResult.fetchall`

**ID:** `SYMBOL-ef638bf0bc4fd7b3` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-730e3ca75cef93ef)

Vrátí kopii seznamu `fetchall`.

<a id="symbol-62b370e5e6f0971a"></a>
#### `FakeDb`

**ID:** `SYMBOL-62b370e5e6f0971a` · **Umístění:** `61–85` · **Role:** pomocná definice

Docstring: vrací připravené [`FakeResult`](#symbol-730e3ca75cef93ef) v pořadí volání `db.execute()`. Podle výskytu jména ve zdroji ho používá 8 z 11 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 11).

<a id="symbol-152174313fa65380"></a>
#### `FakeDb.__init__`

**ID:** `SYMBOL-152174313fa65380` · **Umístění:** `64–68` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-62b370e5e6f0971a)

Vstup: seznam výsledků. Uloží jeho kopii, prázdný seznam `added` a příznaky `committed` a `flushed` na nepravdu.

<a id="symbol-58b5c77559dc71f3"></a>
#### `FakeDb.execute`

**ID:** `SYMBOL-58b5c77559dc71f3` · **Umístění:** `70–72` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-62b370e5e6f0971a)

Asynchronní; aserce, že zbývá připravený výsledek (jinak chyba s českým textem), a vrátí první z nich.

<a id="symbol-17b25246eb8e10e6"></a>
#### `FakeDb.add`

**ID:** `SYMBOL-17b25246eb8e10e6` · **Umístění:** `74–75` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-62b370e5e6f0971a)

Přidá objekt do `added`.

<a id="symbol-99a495b40160ef4a"></a>
#### `FakeDb.commit`

**ID:** `SYMBOL-99a495b40160ef4a` · **Umístění:** `77–78` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-62b370e5e6f0971a)

Asynchronní; nastaví `committed`.

<a id="symbol-24b20cfddf782d91"></a>
#### `FakeDb.flush`

**ID:** `SYMBOL-24b20cfddf782d91` · **Umístění:** `80–81` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-62b370e5e6f0971a)

Asynchronní; nastaví `flushed`.

<a id="symbol-2fea59ba5c0db1c4"></a>
#### `FakeDb.refresh`

**ID:** `SYMBOL-2fea59ba5c0db1c4` · **Umístění:** `83–85` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-62b370e5e6f0971a)

Asynchronní; objektu bez `id` nastaví `id` 999.

<a id="symbol-e911f2ff554d638f"></a>
#### `_protocol`

**ID:** `SYMBOL-e911f2ff554d638f` · **Umístění:** `88–92` · **Role:** pomocná definice

Vstup: množství (U). Vrátí `SimpleNamespace` s jedinou akcí bolusu daného množství propojenou na toto jídlo; docstring: úspěšný protokol. Podle výskytu jména ve zdroji ho používá 2 z 11 případů modulu (č. 3, 4).

<a id="symbol-74d7593ea08b1ade"></a>
#### `_profile_row`

**ID:** `SYMBOL-74d7593ea08b1ade` · **Umístění:** `95–99` · **Role:** pomocná definice

Vstupy: ruční ISF (výchozí 2,0) a cíl po jídle (výchozí 6,0). Vrátí řádek profilu s cílem 4,0–8,0 mmol/l. Podle výskytu jména ve zdroji ho používá 2 z 11 případů modulu (č. 3, 4).

<a id="symbol-e1ea3a28b00e1d97"></a>
#### `_fake_pizza`

**ID:** `SYMBOL-e1ea3a28b00e1d97` · **Umístění:** `102–104` · **Role:** pomocná definice

Asynchronní náhrada `detect_delayed_absorption`: přijme `db`, uživatele, jídlo a další argumenty a vrátí `{"detected": False}`. Komentář odkazuje na `_no_pizza` v `tests/test_bolus_golden.py`. Podle výskytu jména ve zdroji ho používá 2 z 11 případů modulu (č. 3, 4).

<a id="symbol-c219bf28d17ece5e"></a>
#### `_fake_server_iob`

**ID:** `SYMBOL-c219bf28d17ece5e` · **Umístění:** `107–114` · **Role:** pomocná definice

Vstup: hodnota IOB (U). Vrátí vnořenou asynchronní funkci [`_fake_server_iob._inner`](#symbol-6dad7b4964520e92), která ji vrací. Docstring: náhrada `_compute_server_iob`, aby pořadí výsledků atrapy DB patřilo výpočtu dávky, ne dotazům na IOB. Výpočet IOB se nehodnotí. Podle výskytu jména ve zdroji ho používá 3 z 11 případů modulu (č. 2, 3, 4).

<a id="symbol-6dad7b4964520e92"></a>
#### `_fake_server_iob._inner`

**ID:** `SYMBOL-6dad7b4964520e92` · **Umístění:** `112–113` · **Role:** pomocná definice · **Vlastník:** [`_fake_server_iob`](#symbol-c219bf28d17ece5e)

Vnořená asynchronní funkce; vstupy `db` a uživatel; vrátí hodnotu předanou vlastníkovi. Používá ji jen vlastník [`_fake_server_iob`](#symbol-c219bf28d17ece5e) jako svůj výsledek.

## Modul 7: `test_b20_2_noc_2026_10_03.py`

**Zdroj:** `backend/tests/test_b20_2_noc_2026_10_03.py`

Serverový modul B20.2 (3. 10. 2026, M-107) hlídá jednu definici noci: noc 00:00–05:59 a pozdní večer 22:00–23:59 v modulu `services.denni_okna` ([`je_noc`](../backend/denni-okna.md#symbol-7b9f92e97b6f3d24), [`blok_dne`](../backend/denni-okna.md#symbol-fb58831516054243), [`okno_epizody`](../backend/denni-okna.md#symbol-e222ca9fb4bdf761)), epizody vždy z [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) a epizodu přes půlnoc v okně jejího začátku. Kontroluje noční kartu [`_calc_night_safety`](../backend/report-jidlo-noc-stacking.md#symbol-137690a1cdc312a7), semafory bloků [`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408) a [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e), TAR epizody [`_detect_tar_episodes`](../backend/report-tar-rebound.md#symbol-193a30827a1ad097), noc po aktivitě [`_is_nocturnal`](../backend/aktivita-glykemie.md#symbol-7cb71d853f400011), štítek okna [`_hypo_okno_label`](../backend/report-popisky.md#symbol-28cbd51eb399ca9a), denní kartu [`_denni_karta_hypo`](../backend/report-epizody-zotaveni-frekvence.md#symbol-bf12f79f3c59b53b) a HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Časy jsou podle docstringu pražské letní (UTC+2). Docstring uvádí „bez DB“; session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) ale modul vlastní verzí nenahrazuje, takže se při běhu se conftestem uplatní. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Z `tests/test_report_en_p3b_2026_09_28.py` importuje [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13). Případy jsou synchronní a bez dekorátorů. Glykémie je v mmol/l. Výpočet alarmů modul neověřuje.

### Dohledatelné test cases

<a id="symbol-1ade663691b13ec5"></a>
#### 7.1. Noc 00–06 a pozdní večer 22–24 platí v definici, semaforech, bazálu, aktivitě i TAR

**ID:** `SYMBOL-1ade663691b13ec5` · **Funkce:** `59–87` · **Původní název:** `test_noc_je_00_az_05_59_vsude_2026_10_03`

**Příprava:** Konstanty a funkce `denni_okna`; semafory s prázdnými vstupy; TAR řada 22:00–23:59 s 12,0 mezi 23:00 a 23:40.

**Požadovaný assert contract:** `NOC` je `(0, 6)` a `POZDNI_VECER` `(22, 24)`; noc jsou hodiny 0–5, pozdní večer 22–23; `blok_dne` dá 6× `noc`, 2× `pozdni_vecer`, 6× `rano`, 6× `odpoledne` a 4× `vecer`; semafor hypo má bloky Noc 00–06, Ráno 06–12, Odpoledne 12–18, Večer 18–22 a Pozdní večer 22–24 a TAR semafor stejné štítky; `NOC_KONEC_HODINA` se rovná konci noci; [`_is_nocturnal`](../backend/aktivita-glykemie.md#symbol-7cb71d853f400011) je nepravda pro 23:30 a pravda pro 0:30; jediná TAR epizoda má `nocturnal` nepravda a `pozdni_vecer` pravda.

**Meze:** Docstring popisuje stav před opravou; ten se nespouští. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-bb71fdae61be3147"></a>
#### 7.2. Hypo ve 23:20 je pozdní večer, ne noc

**ID:** `SYMBOL-bb71fdae61be3147` · **Funkce:** `101–113` · **Původní název:** `test_hypo_23_20_je_pozdni_vecer_ne_noc_2026_10_03`

**Příprava:** Řada [`_model`](#symbol-f53e6bbb2c9c88e1) s hypem 23:20–23:50; [`_okna`](#symbol-b62ecbc768045a36).

**Požadovaný assert contract:** Jedna epizoda s `nocturnal` nepravda, `pozdni_vecer` pravda a `pres_pulnoc` nepravda; noční karta 0 a večerní 1 shluk; semafor: Pozdní večer 1, Noc 0; štítek [`_hypo_okno_label`](../backend/report-popisky.md#symbol-28cbd51eb399ca9a) je `L1 Pozdní večer`.

**Meze:** Docstring popisuje stav před opravou; ten se nespouští. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md), [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-738e2dad4b68ce8f"></a>
#### 7.3. Hypo v 0:10 je noc

**ID:** `SYMBOL-738e2dad4b68ce8f` · **Funkce:** `116–125` · **Původní název:** `test_hypo_00_10_je_noc_2026_10_03`

**Příprava:** Řada 21:00–3:00 s hypem 00:10–00:40 16. 7.; [`_okna`](#symbol-b62ecbc768045a36).

**Požadovaný assert contract:** Jedna noční epizoda; noční karta 1, večerní 0; semafor Noc 1, Pozdní večer 0; štítek `L1 Noc`.

**Meze:** Bez docstringu. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md), [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-0b1fbfc0d99a467e"></a>
#### 7.4. Epizoda přes půlnoc patří do okna svého začátku

**ID:** `SYMBOL-0b1fbfc0d99a467e` · **Funkce:** `128–144` · **Původní název:** `test_epizoda_pres_pulnoc_podle_zacatku_2026_10_03`

**Příprava:** Řada 21:00–3:00 s hypem 23:50–00:30; [`_okna`](#symbol-b62ecbc768045a36).

**Požadovaný assert contract:** Jedna epizoda s `pozdni_vecer` a `pres_pulnoc` pravda a `nocturnal` nepravda; večerní karta 1 shluk a 1 přes půlnoc; noční karta 0 shluků, ale `min_cgm` 3,5; štítek `L1 Pozdní večer (přes půlnoc)`; [`okno_epizody`](../backend/denni-okna.md#symbol-e222ca9fb4bdf761) pro 23:50–00:30 vrátí okno `pozdni_vecer` a `pres_pulnoc` pravda.

**Meze:** Docstring popisuje stav před opravou; ten se nespouští. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md), [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-dc42b1a90ae48bc2"></a>
#### 7.5. Noční karta počítá tytéž epizody jako tabulka hyp

**ID:** `SYMBOL-dc42b1a90ae48bc2` · **Funkce:** `147–157` · **Původní název:** `test_nocni_bezpecnost_epizody_z_jedine_definice_2026_10_03`

**Příprava:** Řada 0:00–4:00 16. 7. s hypem 1:00–1:40 a jedním čtením 4,0 v 1:20.

**Požadovaný assert contract:** Počet shluků noční karty se rovná počtu epizod a je 1.

**Meze:** Docstring popisuje dřívější vlastní shluky; ty se nespouští. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md), [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-ba6ee3168a9cb4dc"></a>
#### 7.6. Karta reportu ukazuje dvě pojmenovaná okna a tabulku epizod podle začátku

**ID:** `SYMBOL-ba6ee3168a9cb4dc` · **Funkce:** `201–224` · **Původní název:** `test_karta_ukazuje_dve_pojmenovana_okna_2026_10_03`

**Příprava:** HTML z [`_render`](#symbol-180a49a56ce7dc13) nad [`_data`](#symbol-8e5961f4025e1c7d) s [`_adv_pres_pulnoc`](#symbol-e2e777b9c6ca2581).

**Požadovaný assert contract:** HTML neobsahuje dřívější texty karty „Noc (22:00–06:00)“ ani „Noční blok 22:00–06:00“; obsahuje nadpisy Pozdní večer 22:00–23:59, Noc 00:00–05:59 (mezinárodní definice) a Den (06:00–21:59) v HTML entitách a větu o mezinárodním konsenzu s citací `sup class="cit"` a číslem; v tabulce epizod má řádek pozdního večera `1×` a `(1× přes půlnoc)` a řádek noci `0×`; HTML obsahuje `L1 Pozdní večer (přes půlnoc)` a `Pozdní večer: <b>1</b>`.

**Meze:** Kontroluje přesné řetězce HTML včetně entit; komentář (D8-2, 6. 10. 2026) vysvětluje citaci. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md).

<a id="symbol-d89c682c0d45484a"></a>
#### 7.7. Anglická karta má obě okna a neobsahuje češtinu

**ID:** `SYMBOL-d89c682c0d45484a` · **Funkce:** `227–236` · **Původní název:** `test_karta_anglicky_bez_cestiny_2026_10_03`

**Příprava:** HTML z [`_render`](#symbol-180a49a56ce7dc13) v jazyce `en`.

**Požadovaný assert contract:** HTML obsahuje `Late evening 22:00&#8211;23:59`, `Night 00:00&#8211;05:59 (international definition)`, větu o konsenzu s citací a `across midnight`; [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) vrátí prázdný seznam.

**Meze:** Detektor češtiny je helper jiného modulu (přijatá stránka), zde se nečetl znovu. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md).

<a id="symbol-29a5254687404d63"></a>
#### 7.8. Data bez `late_evening_stats` ukážou „bez dat“

**ID:** `SYMBOL-29a5254687404d63` · **Funkce:** `239–246` · **Původní název:** `test_starsi_cache_bez_pozdniho_vecera_je_bez_dat_ne_nula_2026_10_03`

**Příprava:** [`_adv_pres_pulnoc`](#symbol-e2e777b9c6ca2581) bez klíče `late_evening_stats`.

**Požadovaný assert contract:** Do 200 znaků za nadpisem pozdního večera je `&#8212; bez dat</div>`.

**Meze:** Docstring odkazuje na DK11; „0,0 %“ test výslovně nehledá. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md).

<a id="symbol-f2a4d3ade9732ae6"></a>
#### 7.9. Denní karta hlásí hypo podle epizody, jednotlivé nízké čtení zvlášť

**ID:** `SYMBOL-f2a4d3ade9732ae6` · **Funkce:** `249–265` · **Původní název:** `test_denni_karta_hypo_podle_epizody_2026_10_03`

**Příprava:** Přímá volání [`_denni_karta_hypo`](../backend/report-epizody-zotaveni-frekvence.md#symbol-bf12f79f3c59b53b) s epizodami a hodnotami; HTML z prázdných `advanced`.

**Požadovaný assert contract:** Bez epizod s jedním čtením 3,5: `has_hypo` a `has_severe_hypo` nepravda a `low_without_episode` pravda; s epizodou úrovně 1 a čtením 2,9: hypo pravda, závažné nepravda a `low_without_episode` nepravda; epizoda úrovně 2 dá závažné pravda; bez epizod s 6,0 je `low_without_episode` nepravda; HTML obsahuje `d.low_without_episode?` a `krátce pod 3,9 (bez epizody)`.

**Meze:** Docstring popisuje stav před opravou; ten se nespouští. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b20-2-noc-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b20_2_noc_2026_10_03.py` · **Umístění:** `1–265` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring obsahuje tabulku tří modelových situací (hypo 23:20–23:50, 00:10–00:40 a 23:50–00:30) se stavem před opravou a po ní a tvrdí, že případy na kódu před opravou spadnou; to je tvrzení autora testu. Importuje `routers.export_report` jako `er`, `routers.report_html` jako `rh`, `services.activity_glucose_service` jako `ags`, `services.denni_okna` a `_czech_hits`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-148c1523a3ef1d6b"></a>
#### `_lokalne`

**ID:** `SYMBOL-148c1523a3ef1d6b` · **Umístění:** `32–34` · **Role:** pomocná definice

Vstupy: hodina, minuta a den července 2026 (výchozí 15). Vrátí okamžik UTC o 2 h dříve než zadaný čas; docstring: pražský letní čas. Podle výskytu jména ve zdroji ho používá 4 z 9 případů modulu (č. 1, 3, 4, 5); dále helpery [`_adv_pres_pulnoc`](#symbol-e2e777b9c6ca2581) a [`_model`](#symbol-f53e6bbb2c9c88e1).

<a id="symbol-2fe5cdef0ee43e6a"></a>
#### `_rada`

**ID:** `SYMBOL-2fe5cdef0ee43e6a` · **Umístění:** `37–46` · **Role:** pomocná definice

Vstupy: od, do, začátek a konec nízkého úseku, nízká hodnota (výchozí 3,5) a jiná hodnota (výchozí 6,0). Vrátí čtení po 5 min od začátku do konce včetně; v nízkém úseku včetně okrajů s nízkou hodnotou. Podle výskytu jména ve zdroji ho používá 4 z 9 případů modulu (č. 1, 3, 4, 5); dále helpery [`_adv_pres_pulnoc`](#symbol-e2e777b9c6ca2581) a [`_model`](#symbol-f53e6bbb2c9c88e1).

<a id="symbol-f53e6bbb2c9c88e1"></a>
#### `_model`

**ID:** `SYMBOL-f53e6bbb2c9c88e1` · **Umístění:** `49–52` · **Role:** pomocná definice

Vstupy: hodina a minuta začátku a konce hypa. Vrátí řadu [`_rada`](#symbol-2fe5cdef0ee43e6a) od 21:00 15. 7. do 3:00 16. 7. s hypem 15. 7. v zadaném čase. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 2).

<a id="symbol-b62ecbc768045a36"></a>
#### `_okna`

**ID:** `SYMBOL-b62ecbc768045a36` · **Umístění:** `94–98` · **Role:** pomocná definice

Vstup: čtení. Vrátí trojici: epizody [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a), noční kartu [`_calc_night_safety`](../backend/report-jidlo-noc-stacking.md#symbol-137690a1cdc312a7) pro okno `NOC` a kartu pro `POZDNI_VECER`, obě se stejnými epizodami a bez dávek. Podle výskytu jména ve zdroji ho používá 4 z 9 případů modulu (č. 2, 3, 4, 5); dále helper [`_adv_pres_pulnoc`](#symbol-e2e777b9c6ca2581).

<a id="symbol-8e5961f4025e1c7d"></a>
#### `_data`

**ID:** `SYMBOL-8e5961f4025e1c7d` · **Umístění:** `164–178` · **Role:** pomocná definice

Vstup: doplňky `advanced`. Vrátí [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s profilem 3,9–10,0 a TIR 70 %, TBR 4,0 a 0,5 %, TAR 26,0 a 3,0 %, 4 032 čteními, průměrem 7,5, aktivitou senzoru 95 % a GMI 6,6 %, prázdnými odhady ISF a kvalitou 14 platných dní. Podle výskytu jména ve zdroji ho používá 4 z 9 případů modulu (č. 6, 7, 8, 9).

<a id="symbol-180a49a56ce7dc13"></a>
#### `_render`

**ID:** `SYMBOL-180a49a56ce7dc13` · **Umístění:** `181–183` · **Role:** pomocná definice

Vstupy: data a jazyk (výchozí `cs`). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez snímků a s pevnými řetězci platnosti `e` a `r`. Podle výskytu jména ve zdroji ho používá 4 z 9 případů modulu (č. 6, 7, 8, 9).

<a id="symbol-e2e777b9c6ca2581"></a>
#### `_adv_pres_pulnoc`

**ID:** `SYMBOL-e2e777b9c6ca2581` · **Umístění:** `186–198` · **Role:** pomocná definice

Bez vstupu. Pro řadu s hypem 23:50–00:30 vrátí `advanced` s `night_stats`, `late_evening_stats` a `day_stats` z [`_calc_block_stats`](../backend/report-korekce-jidla-bloky.md#symbol-d5ab22db28e17d1a) (noční a večerní doplněné kartou z [`_okna`](#symbol-b62ecbc768045a36)), epizodami, jejich počtem, počtem nočních a `hypo_level2` 0. Podle výskytu jména ve zdroji ho používá 3 z 9 případů modulu (č. 6, 7, 8).

## Modul 8: `test_b20_5_hyper_epizody_2026_10_03.py`

**Zdroj:** `backend/tests/test_b20_5_hyper_epizody_2026_10_03.py`

Serverový modul B20.5 a B31.2 (3. 10. 2026, M-123 a M-153) hlídá epizody vysoké glykémie dvěma měřítky ([`hyper_epizody_dve_meritka`](../backend/report-tar-rebound.md#symbol-ce8e8ba98a1de9b1), [`_detect_tar_episodes`](../backend/report-tar-rebound.md#symbol-193a30827a1ad097)), shodu jejich počtu v TAR blocích ([`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e)) a souvislosti epizody jako popis dat, ne příčinu ([`_add_tar_root_cause`](../backend/report-tar-souvislosti.md#symbol-40ae17c4cdc362f2)): jídlo 0–4 h před začátkem, dávku, sacharidy, vzestup, hypo do 3 h, pizza příznak a IOB při jídle; navíc texty HTML reportu česky a anglicky. Docstring odkazuje na runbook `docs/audit-medicinsky-2026-10/RUNBOOK-PRO-AGENTA-2026-09-29.md` (nečten). DB nahrazuje [`_Db`](#symbol-d7315c30961abe3b) s pořadím dotazů podle [`_db`](#symbol-f1b8341241406461). Modul přepisuje session fixture `setup_schema` prázdnou verzí [`setup_schema`](#symbol-3f5a75279305b1d8); docstring navíc uvádí běh s `--noconftest`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Případy jsou synchronní; asynchronní `_add_tar_root_cause` spouštějí přes `asyncio.run`. Glykémie je v mmol/l, dávky v U, sacharidy v g. Výpočet dávky ani IOB se nehodnotí; IOB při jídle je vstup atrapy.

### Dohledatelné test cases

<a id="symbol-ed30a42251ff6627"></a>
#### 8.1. Glykémie 8,5 po 40 min není mezinárodní epizoda, ale je nad cílem pacienta

**ID:** `SYMBOL-ed30a42251ff6627` · **Funkce:** `99–109` · **Původní název:** `test_model_8_5_po_polovicni_porci_mezinarodne_zadna_epizoda_2026_10_03`

**Příprava:** Řada od 10:00 po 5 min: 4× 7,0, 8× 8,5 a 6× 7,0; horní mez cíle 7,8; [`hyper_epizody_dve_meritka`](../backend/report-tar-rebound.md#symbol-ce8e8ba98a1de9b1).

**Požadovaný assert contract:** Mezinárodní sada je prázdná; sada nad cílem pacienta má 1 epizodu s `duration_min` 40, `meritko` `cil` a `tir_high` 7,8.

**Meze:** Docstring popisuje model runbooku a stav před opravou. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md).

<a id="symbol-ffaa8ed9b712862a"></a>
#### 8.2. Se standardní nebo chybějící horní mezí je jen mezinárodní sada

**ID:** `SYMBOL-ffaa8ed9b712862a` · **Funkce:** `112–118` · **Původní název:** `test_standardni_pasmo_jen_jedna_sada_2026_10_03`

**Příprava:** Řada s 8× 12,0 mezi hodnotami 7,0; horní mez 10,0 a `None`.

**Požadovaný assert contract:** V obou případech má mezinárodní sada 1 epizodu a sada nad cílem je `None`.

**Meze:** Bez další meze. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md).

<a id="symbol-b300b155e96b5cad"></a>
#### 8.3. Epizoda 15 min nad 10,0 se počítá z času; jedno čtení nad 13,9 úroveň nezvýší

**ID:** `SYMBOL-b300b155e96b5cad` · **Funkce:** `121–130` · **Původní název:** `test_mezinarodni_epizoda_15_min_a_uroven_2_casem_2026_10_03`

**Příprava:** Řada s hodnotami 12,0, 14,5 a 12,0 mezi hodnotami 7,0; [`_detect_tar_episodes`](../backend/report-tar-rebound.md#symbol-193a30827a1ad097).

**Požadovaný assert contract:** Jedna epizoda s `duration_min` 15, úrovní `TAR1` a `meritko` `mezinarodni`.

**Meze:** Komentář: jedno čtení nad 13,9 úroveň nemění. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md).

<a id="symbol-efad566ae36dee04"></a>
#### 8.4. Počet epizod v TAR blocích se rovná mezinárodním epizodám tabulky

**ID:** `SYMBOL-efad566ae36dee04` · **Funkce:** `133–138` · **Původní název:** `test_tar_bloky_stejny_pocet_jako_tabulka_2026_10_03`

**Příprava:** Řada se 3× 12,0; [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e) s horní mezí 7,8.

**Požadovaný assert contract:** Součet `tar_episode_count` bloků se rovná počtu mezinárodních epizod a je 1.

**Meze:** Docstring popisuje dřívější vlastní úsek. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-5dc94dd6adecbf5f"></a>
#### 8.5. Poloviční porce s poloviční dávkou dá souvislost bez poznámky o dávce

**ID:** `SYMBOL-5dc94dd6adecbf5f` · **Funkce:** `145–166` · **Původní název:** `test_model_2h_po_jidle_30g_2U_bez_poznamky_o_davce_2026_10_03`

**Příprava:** Epizoda ve 12:00; atrapa [`_db`](#symbol-f1b8341241406461): oběd v 10:00 s 30 g, dávka 2,0 U a historie tří jídel po 60 g a 4,0 U; [`_add_tar_root_cause`](../backend/report-tar-souvislosti.md#symbol-40ae17c4cdc362f2) přes `asyncio.run`.

**Požadovaný assert contract:** Příčina `Po jidle`; souvislost má `jidlo_h_pred` 2,0, `sacharidy_g` 30,0 a `davka_u` 2,0 a nemá `u_na_10g`; HTML (horní mez 7,8, epizoda v sadě nad cílem) obsahuje větu o 2 h po jídle se 30 g a dávkou 2 U, `Doplněk: nad cílem pacienta` a `Mezinárodně: žádná epizoda` a neobsahuje `Malá dávka` ani `Nedostatečná dávka`.

**Meze:** Docstring: dávka na 10 g je stejná jako obvykle. Výpočet dávky ani prahy tato stránka nehodnotí. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-1f97c6ee6d0fdaa3"></a>
#### 8.6. Bez sacharidů se o dávce nic neříká a historie se nečte

**ID:** `SYMBOL-1f97c6ee6d0fdaa3` · **Funkce:** `169–177` · **Původní název:** `test_mensi_davka_jen_po_prepoctu_na_sacharidy_2026_10_03`

**Příprava:** Oběd v 11:00 bez sacharidů, dávka 1,0 U; epizoda ve 12:00.

**Požadovaný assert contract:** Příčina `Po jidle`, souvislost bez `u_na_10g` a atrapa dostala jen 4 dotazy.

**Meze:** Komentář: žádný dotaz na historii. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-85be99e6cef2edce"></a>
#### 8.7. „Po hypu“ jen když hypo skončilo do 3 h před epizodou

**ID:** `SYMBOL-85be99e6cef2edce` · **Funkce:** `180–193` · **Původní název:** `test_po_hypu_v_case_jen_do_3h_2026_10_03`

**Příprava:** Dvě varianty CGM: 5× 3,4 od 10:00 a 19× 6,0 od 10:25; 5× 3,4 od 8:00 a 40× 6,0 od 8:25; epizoda ve 12:00.

**Požadovaný assert contract:** První: příčina `Po hypu` a `po_hypu_cas` se rovná [`fmt_time`](../backend/report-cas-a-podane-davky.md#symbol-c720ed9e38eb7761) začátku nízkého úseku. Druhá: příčina `Nezjistena` a bez `po_hypu_cas`.

**Meze:** Mez 3 h test zkouší jen hodnotami 2 h a 4 h. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-490cce6afe9a3b61"></a>
#### 8.8. Místo „vysoký GI“ jen naměřený vzestup

**ID:** `SYMBOL-490cce6afe9a3b61` · **Funkce:** `196–207` · **Původní název:** `test_bez_vysokeho_gi_jen_vzestup_2026_10_03`

**Příprava:** Jídlo `Rohlik` v 11:00 s dávkou 2,0 U; CGM 6× 6,0 a 6× 9,5 od 11:00; epizoda ve 12:00.

**Požadovaný assert contract:** Příčina `Rychly vzestup po jidle` a `vzestup_30min` 3,5; HTML se čtyřmi kopiemi epizody neobsahuje `vysoký GI` a obsahuje `vzestup o 3,5 mmol/l za 30 min po jídle`.

**Meze:** Docstring: jídlo nemá údaj GI. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-1d8029bdf7bd4231"></a>
#### 8.9. Jídlo 2,5 h před epizodou se najde a označí pizza příznakem

**ID:** `SYMBOL-1d8029bdf7bd4231` · **Funkce:** `214–226` · **Původní název:** `test_tar_souvislost_jidlo_do_4h_2026_10_03`

**Příprava:** Pizza v 19:00 s id 7 a dávkou 6,0 U; epizoda ve 21:30 (hodina 23); dotaz na pizza příznak vrátí id 7.

**Požadovaný assert contract:** `jidlo_h_pred` 2,5 a `pizza` pravda; HTML obsahuje `2,5 h po jídle Pizza (pizza příznak)`.

**Meze:** Docstring popisuje model runbooku. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-fbd69776c0182510"></a>
#### 8.10. Pozdní vzestup nastane jen s pizza příznakem

**ID:** `SYMBOL-fbd69776c0182510` · **Funkce:** `229–246` · **Původní název:** `test_tar_pravidlo9_muze_nastat_2026_10_03`

**Příprava:** Stejná pizza s příznakem; potom jídlo `Testoviny` s id 8 bez příznaku.

**Požadovaný assert contract:** S příznakem je příčina `Pozdni vzestup (pizza priznak)`; bez příznaku `Po jidle` a HTML neobsahuje `tučné jídlo` ani `Opožděný peak`.

**Meze:** Docstring: pravidlo 9 pro více než 120 min po jídle. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-ab6d31c717f91554"></a>
#### 8.11. Nízké IOB při jídle se hodnotí v celém okně 30–120 min

**ID:** `SYMBOL-ab6d31c717f91554` · **Funkce:** `249–258` · **Původní název:** `test_tar_pravidlo8_cele_okno_30_az_120_min_2026_10_03`

**Příprava:** Oběd v 10:30 s dávkou 4,0 U a IOB při jídle 0,2 z atrapy; epizoda ve 12:00 (90 min po jídle).

**Požadovaný assert contract:** Příčina `Nizky IOB pri jidle` a `iob_pri_jidle` 0,2.

**Meze:** IOB je vstup atrapy; výpočet IOB se nečte ani nehodnotí. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-f9055222f6383ce2"></a>
#### 8.12. Jídlo po začátku epizody se nepočítá, nejbližší předchozí má přednost

**ID:** `SYMBOL-f9055222f6383ce2` · **Funkce:** `261–270` · **Původní název:** `test_jidlo_po_zacatku_epizody_se_nepocita_2026_10_03`

**Příprava:** Jídla v 8:30, 11:00 a 12:10, dávka v 11:00; epizoda ve 12:00.

**Požadovaný assert contract:** `jidlo_nazev` je `Svačina` a `jidlo_h_pred` 1,0.

**Meze:** Bez další meze. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

<a id="symbol-bc2e253b50c09550"></a>
#### 8.13. Report popisuje souvislost bez verdiktu, escapuje název jídla a anglicky nemá češtinu

**ID:** `SYMBOL-bc2e253b50c09550` · **Funkce:** `282–294` · **Původní název:** `test_report_bez_verdiktu_a_anglicky_2026_10_03`

**Příprava:** Epizoda z [`_tar_radek`](#symbol-c317449f5e861966) s příčinou `Po jidle` a souvislostí s názvem jídla obsahujícím značku (escapování), 2 h, 30 g a 2,0 U; čtyři kopie; HTML česky a anglicky.

**Požadovaný assert contract:** České HTML neobsahuje `Nedostatečná dávka`, `Rebound`, `rule-based`, `Gastropareza` ani `nejčastější příčina` a obsahuje `Souvislost (popis dat, ne příčina)` a escapovaný název jídla; anglické obsahuje `2 h after meal` a `g carbs, dose 2 U` a neobsahuje `h po jídle` ani `Souvislost`.

**Meze:** Bez docstringu. Vazba: [CALC-REPORT-TAR-CONTEXT](../../technika/report-tar-souvislosti.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b20-5-hyper-epizody-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b20_5_hyper_epizody_2026_10_03.py` · **Umístění:** `1–294` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring tvrdí, že případy na kódu před B20.5 spadnou, a popisuje tehdejší definice (vlastní mez pacienta nejméně 30 min, jídlo jen ±60 min, text o nedostatečné dávce bez ohledu na porci); to je tvrzení autora testu. Importuje `asyncio`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC` a `BASE` (15. 9. 2026 0:00 UTC) nemají vlastní identitu. Nemá `pytestmark` ani parametrizaci.

<a id="symbol-3f5a75279305b1d8"></a>
#### `setup_schema`

**ID:** `SYMBOL-3f5a75279305b1d8` · **Umístění:** `29–31` · **Dekorátor:** ř. 28 · **Role:** pomocná definice

Session fixture bez `autouse`; jen předá řízení (`yield`). Stejným jménem jako automatická session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) ji pro tento modul přepisuje, takže se schéma testovací DB nezakládá. Docstring: testy modulu DB nepotřebují. Případy ji jménem nežádají.

<a id="symbol-a6c99aa8adb17e1a"></a>
#### `_ts`

**ID:** `SYMBOL-a6c99aa8adb17e1a` · **Umístění:** `34–35` · **Role:** pomocná definice

Vstup: minuty. Vrátí `BASE` posunutý o minuty. Podle výskytu jména ve zdroji ho používá 9 z 13 případů modulu (č. 5, 6, 7, 8, 9, 10, 11, 12, 13); dále helpery [`_ev`](#symbol-f49114b3251f6bd7) a [`_rada`](#symbol-d539a58022e59f9a).

<a id="symbol-d539a58022e59f9a"></a>
#### `_rada`

**ID:** `SYMBOL-d539a58022e59f9a` · **Umístění:** `38–40` · **Role:** pomocná definice

Vstupy: začátek v minutách, hodnoty a krok (výchozí 5). Vrátí čtení s `timestamp` z [`_ts`](#symbol-a6c99aa8adb17e1a) a `value`. Podle výskytu jména ve zdroji ho používá 6 z 13 případů modulu (č. 1, 2, 3, 4, 7, 8).

<a id="symbol-b17f924e932e8744"></a>
#### `_Res`

**ID:** `SYMBOL-b17f924e932e8744` · **Umístění:** `43–48` · **Role:** pomocná definice

Atrapa výsledku dotazu s metodou `fetchall`. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_Db`](#symbol-d7315c30961abe3b).

<a id="symbol-5eca284a46edff5f"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-5eca284a46edff5f` · **Umístění:** `44–45` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-b17f924e932e8744)

Uloží řádky.

<a id="symbol-655c5d1867055a10"></a>
#### `_Res.fetchall`

**ID:** `SYMBOL-655c5d1867055a10` · **Umístění:** `47–48` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-b17f924e932e8744)

Vrátí kopii řádků.

<a id="symbol-d7315c30961abe3b"></a>
#### `_Db`

**ID:** `SYMBOL-d7315c30961abe3b` · **Umístění:** `51–61` · **Role:** pomocná definice

Docstring: vrací připravené výsledky v pořadí volání `db.execute()`. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_db`](#symbol-f1b8341241406461).

<a id="symbol-52f792134f8f799b"></a>
#### `_Db.__init__`

**ID:** `SYMBOL-52f792134f8f799b` · **Umístění:** `54–56` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-d7315c30961abe3b)

Uloží kopii seznamu výsledků a čítač `calls` na 0.

<a id="symbol-087989f9b6dec294"></a>
#### `_Db.execute`

**ID:** `SYMBOL-087989f9b6dec294` · **Umístění:** `58–61` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-d7315c30961abe3b)

Asynchronní; aserce, že zbývá výsledek, zvýší `calls` o 1 a vrátí [`_Res`](#symbol-b17f924e932e8744) s prvním výsledkem.

<a id="symbol-f1b8341241406461"></a>
#### `_db`

**ID:** `SYMBOL-f1b8341241406461` · **Umístění:** `64–67` · **Role:** pomocná definice

Vstupy: jídla, dávky, stres, IOB a další výsledky. Vrátí [`_Db`](#symbol-d7315c30961abe3b) s výsledky v pořadí jídla, dávky, stres, IOB a pak další (podle komentáře pizza a historie). Podle výskytu jména ve zdroji ho používá 8 z 13 případů modulu (č. 5, 6, 7, 8, 9, 10, 11, 12).

<a id="symbol-f49114b3251f6bd7"></a>
#### `_ev`

**ID:** `SYMBOL-f49114b3251f6bd7` · **Umístění:** `70–71` · **Role:** pomocná definice

Vstupy: začátek v minutách a hodina (výchozí 12). Vrátí slovník epizody s `start` (ISO) a `hour`. Podle výskytu jména ve zdroji ho používá 8 z 13 případů modulu (č. 5, 6, 7, 8, 9, 10, 11, 12).

<a id="symbol-d09ff90fc4f8cebd"></a>
#### `_render`

**ID:** `SYMBOL-d09ff90fc4f8cebd` · **Umístění:** `74–92` · **Role:** pomocná definice

Vstupy: `advanced`, jménem horní mez cíle (výchozí 10,0) a jazyk (výchozí `cs`). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s profilem 3,9 až horní mez, TIR 80 %, TBR 1,0 %, TAR 19,0 %, 4 000 čteními, průměrem 6,5 a aktivitou senzoru 95 %, bez snímků a s pevnými řetězci platnosti `e` a `r`. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 5, 8, 9, 10, 13).

<a id="symbol-c317449f5e861966"></a>
#### `_tar_radek`

**ID:** `SYMBOL-c317449f5e861966` · **Umístění:** `277–279` · **Role:** pomocná definice

Bez vstupu. Vrátí řádek TAR epizody: začátek 14:00 15.09., 40 min, vrchol 11,0, úroveň `TAR1`, ne noční. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 5, 8, 9, 10, 13).

## Modul 9: `test_b20_6_zotaveni_2026_10_03.py`

**Zdroj:** `backend/tests/test_b20_6_zotaveni_2026_10_03.py`

Serverový modul B20.6 (M-128) a NOC-REP-03 (3. 10. 2026) hlídá dobu zotavení z hypa jako rozložení bez hodnocení: zotavení od začátku epizody do potvrzeného konce v [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a), pásma rozložení v [`rozlozeni_zotaveni_b206`](../backend/report-epizody-zotaveni-frekvence.md#symbol-b273bee9f480e1c7), štítek délky po výpadku dat v [`hypo_duration_label`](../backend/report-popisky.md#symbol-efc72c1feee9698e) a texty a graf HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Docstring odkazuje na runbook a na `docs/audit-overeni-2026-10-02/VYSLEDKY.md` (nečteno). Docstring uvádí běh bez DB s `--noconftest`; session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) modul vlastní verzí nenahrazuje, takže se při běhu se conftestem uplatní. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Případy jsou synchronní a bez dekorátorů. Glykémie je v mmol/l, čas v minutách.

### Dohledatelné test cases

<a id="symbol-f1bb2e563f7a65a9"></a>
#### 9.1. Zotavení 20 min od začátku epizody do potvrzeného konce

**ID:** `SYMBOL-f1bb2e563f7a65a9` · **Funkce:** `68–79` · **Původní název:** `test_zotaveni_od_zacatku_epizody_do_potvrzeneho_konce_2026_10_03`

**Příprava:** Čtení po 5 min: 4,6, 4,3, 3,8, 3,5, 3,2 a 3,4 v minutách −10 až 15 a 4,2 od 20. do 60. minuty; [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a).

**Požadovaný assert contract:** Jedna epizoda, `konec_pozorovan` pravda, `zotaveni_min` 20; rozložení [`rozlozeni_zotaveni_b206`](../backend/report-epizody-zotaveni-frekvence.md#symbol-b273bee9f480e1c7): `16_30` 1, `0_15` 0, `s_koncem` 1, `bez_konce` 0.

**Meze:** Docstring zmiňuje snědených 15 g; data je neobsahují. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-4531fc3e244d142f"></a>
#### 9.2. Zotavení se měří od začátku, ne od nadiru

**ID:** `SYMBOL-4531fc3e244d142f` · **Funkce:** `82–89` · **Původní název:** `test_zotaveni_nezavisi_na_nadiru_2026_10_03`

**Příprava:** 4,5 v −5. minutě, 3,0 v minutě 0, 3,6 od 5. do 40. minuty a 4,5 od 45. do 85. minuty.

**Požadovaný assert contract:** Zotavení jediné epizody je 45 a rozložení má `31_60` 1.

**Meze:** Docstring: hypo 40 min. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-d0a07a2d59635852"></a>
#### 9.3. Epizoda bez pozorovaného konce není v rozložení

**ID:** `SYMBOL-d0a07a2d59635852` · **Funkce:** `92–103` · **Původní název:** `test_konec_nepozorovan_neni_kratke_zotaveni_2026_10_03`

**Příprava:** 4,5 v −5. minutě, 3,5 od 0. do 25. minuty, potom 40 min bez dat a 5,0 od 65. do 105. minuty.

**Požadovaný assert contract:** Jedna epizoda s `konec_pozorovan` nepravda a `zotaveni_min` `None`; rozložení má `s_koncem` 0, `bez_konce` 1 a všechna pásma 0.

**Meze:** Bez další meze. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-c488bb632cbee7b5"></a>
#### 9.4. Hranice pásem rozložení 15, 30 a 60 min

**ID:** `SYMBOL-c488bb632cbee7b5` · **Funkce:** `106–112` · **Původní název:** `test_rozlozeni_pasma_hranice_2026_10_03`

**Příprava:** Šest příhod [`_ev`](#symbol-e7ab9fce3b3f0b52) se zotavením 15, 16, 30, 31, 60 a 61, jedna bez konce a jeden starší payload jen s `start`.

**Požadovaný assert contract:** Pásma `0_15`, `16_30`, `31_60` a `nad_60` mají 1, 2, 2 a 1; `s_koncem` 6, `bez_konce` 1 a `nezname` 1.

**Meze:** Bez docstringu. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-0ae0d5da29cb2f20"></a>
#### 9.5. Délka epizody po výpadku dat je dolní mez

**ID:** `SYMBOL-0ae0d5da29cb2f20` · **Funkce:** `117–122` · **Původní název:** `test_noc_rep_03_delka_po_vypadku_je_dolni_mez_2026_10_03`

**Příprava:** Data jako v případu 9.3; první epizoda.

**Požadovaný assert contract:** [`hypo_duration_label`](../backend/report-popisky.md#symbol-efc72c1feee9698e) vrátí `&#8805;&#160;{d}&#160;min (konec nepozorován)` s délkou epizody místo `{d}`.

**Meze:** Bez docstringu. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-2a92748f6152d1cc"></a>
#### 9.6. Štítek dolní meze je v tabulce hyp

**ID:** `SYMBOL-2a92748f6152d1cc` · **Funkce:** `125–128` · **Původní název:** `test_noc_rep_03_stitek_v_tabulce_hyp_2026_10_03`

**Příprava:** HTML z [`_render`](#symbol-14cd51d3810d3ff1) s jednou příhodou bez konce o délce 30 min.

**Požadovaný assert contract:** HTML obsahuje `&#8805;&#160;30&#160;min (konec nepozorován)`.

**Meze:** Bez docstringu. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-558bc85a70e91ca9"></a>
#### 9.7. Pozorovaný konec dá prostou délku, konec dat má přednost

**ID:** `SYMBOL-558bc85a70e91ca9` · **Funkce:** `131–136` · **Původní název:** `test_noc_rep_03_pozorovany_konec_beze_zmeny_2026_10_03`

**Příprava:** Příhody [`_ev`](#symbol-e7ab9fce3b3f0b52) s délkou 25 min.

**Požadovaný assert contract:** S pozorovaným koncem vrátí `hypo_duration_label` `25m`; bez pozorovaného konce a s `ongoing_at_data_end` pravda vrátí `&#8805;&#160;25&#160;min (konec mimo data)`.

**Meze:** Komentář: konec dat má přednost (C11). Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-9a98e32bec1fa725"></a>
#### 9.8. Report ukazuje rozložení bez hodnocení a vyká

**ID:** `SYMBOL-9a98e32bec1fa725` · **Funkce:** `149–163` · **Původní název:** `test_rozlozeni_bez_hodnoceni_v_reportu_2026_10_03`

**Příprava:** HTML z [`_adv_s_rozlozenim`](#symbol-4be1fd84130d8281).

**Požadovaný assert contract:** HTML obsahuje nadpis rozložení se 4 epizodami s potvrzeným koncem, `Bez konce v datech: <b>1</b>`, vykací větu pravidla 15-15 a `Není to cíl pro dobu zotavení.`; neobsahuje tykací tvary, hodnocení „ideální (ADA pravidlo 15-15)“ a „opozdilá léčba“, `možná příčina: nedostatečná nebo opožděná léčba` ani `Distribuce doby zotavení`; obsahuje štítky čtyř pásem.

**Meze:** Komentář (R2-d, 7. 10. 2026): report pro lékaře vyká. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-f863920b97f7fc89"></a>
#### 9.9 Bez uloženého rozložení se spočítá z příhod

**ID:** `SYMBOL-f863920b97f7fc89` · **Funkce:** `166–171` · **Původní název:** `test_rozlozeni_ze_stareho_payloadu_spocita_z_prihod_2026_10_03`

**Příprava:** [`_adv_s_rozlozenim`](#symbol-4be1fd84130d8281) bez klíče `rozlozeni_b206`.

**Požadovaný assert contract:** HTML obsahuje nadpis rozložení se 4 epizodami s potvrzeným koncem.

**Meze:** Docstring: cache reportu. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-803c09496acfbdad"></a>
#### 9.10. Při málo epizodách s koncem report rozložení neukáže a počet bez konce uvede zvlášť

**ID:** `SYMBOL-803c09496acfbdad` · **Funkce:** `174–178` · **Původní název:** `test_malo_dat_bez_konce_zvlast_2026_10_03`

**Příprava:** Dvě příhody: jedna se zotavením 25, jedna bez konce.

**Požadovaný assert contract:** HTML obsahuje větu, že rozložení se ukazuje od 3 epizod s potvrzeným koncem a aktuálně je 1, a `Bez konce v datech: <b>1</b>`.

**Meze:** Bez docstringu. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-820873bc2ecfec4c"></a>
#### 9.11. Graf záchranných sacharidů bez zóny cíle a s jednou neutrální barvou

**ID:** `SYMBOL-820873bc2ecfec4c` · **Funkce:** `181–197` · **Původní název:** `test_scatter_lecby_bez_zony_cil_2026_10_03`

**Příprava:** Tři body rescue (1, 2 a 3 kostky, zotavení 20, 45 a 75 min, nadir 3,2) v `rescue_efficacy` s dostatkem dat.

**Požadovaný assert contract:** HTML obsahuje nadpis „Záchranné sacharidy — zapsaná léčba a doba zotavení“, neobsahuje „Zóna cíl“, zelenou přerušovanou čáru ani body v červené a zelené a obsahuje právě 3 body v barvě `#5C6BC0`.

**Meze:** Komentář (D6-3, 5. 10. 2026) zdůvodňuje nadpis. Vazba: [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md).

<a id="symbol-235a7e1873571bd1"></a>
#### 9.12. Anglický report rozložení bez češtiny

**ID:** `SYMBOL-235a7e1873571bd1` · **Funkce:** `200–208` · **Původní název:** `test_anglicky_report_b206_2026_10_03`

**Příprava:** [`_adv_s_rozlozenim`](#symbol-4be1fd84130d8281), páté příhodě délka 30; HTML v jazyce `en`.

**Požadovaný assert contract:** HTML obsahuje nadpis rozložení se 4 epizodami, `No end in the data: <b>1</b>`, `15-15 rule: eat 15 g` a `(end not observed)`; neobsahuje `konec nepozorován` ani `Rozložení doby`.

**Meze:** Bez docstringu. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b20-6-zotaveni-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b20_6_zotaveni_2026_10_03.py` · **Umístění:** `1–208` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring shrnuje čtyři změny (zotavení od začátku do potvrzeného konce 15 min nad 3,9, konec nepozorován mimo rozložení, graf bez hodnoticích zón, délka po výpadku jako dolní mez) a tvrdí, že případy na kódu před opravou spadnou. Importuje `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC` a `T0` (20. 9. 2026 10:00 UTC) nemají vlastní identitu. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-574f36f23e26696f"></a>
#### `_cteni`

**ID:** `SYMBOL-574f36f23e26696f` · **Umístění:** `29–32` · **Role:** pomocná definice

Vstup: dvojice (minuta od `T0`, mmol/l). Vrátí čtení s `timestamp` a `value`. Podle výskytu jména ve zdroji ho používá 4 z 12 případů modulu (č. 1, 2, 3, 5).

<a id="symbol-14cd51d3810d3ff1"></a>
#### `_render`

**ID:** `SYMBOL-14cd51d3810d3ff1` · **Umístění:** `35–53` · **Role:** pomocná definice

Vstupy: `advanced` a jazyk (výchozí `cs`). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s profilem 3,9–10,0 mmol/l, TIR 80 %, TBR 1,0 %, TAR 19,0 %, 4 000 čteními, průměrem 6,5 a aktivitou senzoru 95 %, prázdnými odhady ISF, bez snímků a s pevnými řetězci platnosti `e` a `r`. Podle výskytu jména ve zdroji ho používá 6 z 12 případů modulu (č. 6, 8, 9, 10, 11, 12).

<a id="symbol-e7ab9fce3b3f0b52"></a>
#### `_ev`

**ID:** `SYMBOL-e7ab9fce3b3f0b52` · **Umístění:** `56–63` · **Role:** pomocná definice

Vstupy: pořadí dne a jménem zotavení, příznak pozorovaného konce (výchozí pravda) a délka (výchozí 20 min). Vrátí slovník příhody hypo: začátek `T0` posunutý o pořadí dní, 12:00, datum ve tvaru `NN.09.`, nadir 3,2, úroveň 1, ne noční, `recovery_time_min` `None`, příčina `Nezjistena`, neprobíhající na konci dat, zadaný konec a `zotaveni_min`. Podle výskytu jména ve zdroji ho používá 5 z 12 případů modulu (č. 4, 6, 7, 10, 11); dále helper [`_adv_s_rozlozenim`](#symbol-4be1fd84130d8281).

<a id="symbol-4be1fd84130d8281"></a>
#### `_adv_s_rozlozenim`

**ID:** `SYMBOL-4be1fd84130d8281` · **Umístění:** `141–146` · **Role:** pomocná definice

Bez vstupu. Vrátí `advanced` s pěti příhodami (zotavení 10, 20, 45 a 90 min a jedna bez pozorovaného konce), jejich počtem a `hypo_recovery_stats` s rozložením z [`rozlozeni_zotaveni_b206`](../backend/report-epizody-zotaveni-frekvence.md#symbol-b273bee9f480e1c7). Podle výskytu jména ve zdroji ho používá 3 z 12 případů modulu (č. 8, 9, 12).

## Modul 10: `test_b20_7_semafory_2026_10_03.py`

**Zdroj:** `backend/tests/test_b20_7_semafory_2026_10_03.py`

Serverový modul B20.7 (M-133) a NOC-REP-02 (3. 10. 2026) hlídá semafory bloků dne s jednou tabulkou prahů: [`hypo_semafor_b207`](../backend/report-semafory.md#symbol-aeca325c06e31ed7) a [`hyper_semafor_b207`](../backend/report-semafory.md#symbol-b7b2ad05e2f1585b), bloky počítané z času v [`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408) a [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e), shodu noční karty [`_calc_night_safety`](../backend/report-jidlo-noc-stacking.md#symbol-137690a1cdc312a7) s epizodami [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) a texty HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Docstring obsahuje tabulku podmínek stavů (hypo, vysoko, v cíli, málo dat); prahy se zde nehodnotí. Docstring tvrdí, že případy na kódu před opravou spadnou, kromě regresního NOC-REP-02. Docstring uvádí „bez DB“; session fixture conftestu [`setup_schema`](#symbol-de53196d6bc1c367) modul vlastní verzí nenahrazuje, takže se při běhu se conftestem uplatní. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Automatické fixture conftestu [`_rate_limit_isolated`](#symbol-c3d751cc039ee203) a [`_ulohy_na_pozadi_nepreziji_test`](#symbol-02d604b66c0659ce) se uplatní. Případy jsou synchronní a bez dekorátorů. Glykémie je v mmol/l, podíly v % času bloku. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-181a11e25d9280fc"></a>
#### 10.1. Semafor hypo podle jedné tabulky prahů

**ID:** `SYMBOL-181a11e25d9280fc` · **Funkce:** `106–113` · **Původní název:** `test_jedna_tabulka_prahu_hypo_2026_10_03`

**Příprava:** Přímá volání [`hypo_semafor_b207`](../backend/report-semafory.md#symbol-aeca325c06e31ed7) s TBR pod 3,9, TBR pod 3,0 a pokrytím v %.

**Požadovaný assert contract:** (3,9; 0,9; 100) dá `low`; (4,0; 0,0; 100) `high`; (2,0; 1,0; 100) `high` s jedinou porušenou metrikou `pod_3_0`; (3,0; 0,5; 69,9) `nodata`; (3,0; 0,5; 70,0) `low`.

**Meze:** Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-a0b86dc29da65144"></a>
#### 10.2. Semafor hyper jen se dvěma stavy a šedou

**ID:** `SYMBOL-a0b86dc29da65144` · **Funkce:** `116–122` · **Původní název:** `test_jedna_tabulka_prahu_hyper_bez_mezistupne_2026_10_03`

**Příprava:** Přímá volání [`hyper_semafor_b207`](../backend/report-semafory.md#symbol-b7b2ad05e2f1585b) s TAR nad 10,0, nad 13,9 a pokrytím 100 %.

**Požadovaný assert contract:** (24,9; 4,9) dá `low`; (25,0; 0,0) `high`; (10,0; 5,0) `high`; (16,0; 0,0) `low`.

**Meze:** Komentář: dřívější mezistupeň 15–25 % zmizel. Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-479d34eb09c53199"></a>
#### 10.3. U seniora je hypo od 1 % pod 3,9

**ID:** `SYMBOL-479d34eb09c53199` · **Funkce:** `125–130` · **Původní název:** `test_senior_65_pod_3_9_od_1_procenta_2026_10_03`

**Příprava:** Volání `hypo_semafor_b207` bez seniora a se seniorem; HTML s blokem Ráno seniora ([`_hypo`](#symbol-2f759f88ce85b922)).

**Požadovaný assert contract:** (2,0; 0,0; 100) je `low` bez seniora a `high` se seniorem; HTML obsahuje `<b>Ráno: pod 3,9: 2,0 % (cíl &lt; 1 % (65+))</b>` a `(65+: pod 3,9 &#8805; 1 %)`.

**Meze:** Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-1ca9daa612fd408e"></a>
#### 10.4. Zelená jen při splnění všech podmínek, chybějící údaj dá šedou

**ID:** `SYMBOL-1ca9daa612fd408e` · **Funkce:** `133–138` · **Původní název:** `test_zelena_jen_kdyz_vse_splneno_2026_10_03`

**Příprava:** Volání `hypo_semafor_b207` s údajem pod 3,0 a bez něj.

**Požadovaný assert contract:** (3,0; 1,0; 100) je `high`; (3,0; `None`; 100) je `nodata` s `duvod_nodata` `chybi_udaj`.

**Meze:** Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-ef81c0789f3491ac"></a>
#### 10.5. Noc s 2 % pod 3,0 je červená s textem

**ID:** `SYMBOL-ef81c0789f3491ac` · **Funkce:** `143–154` · **Původní název:** `test_model_noc_2_procent_vse_pod_3_0_2026_10_03`

**Příprava:** Sedm dní řady [`_rada`](#symbol-5afd9cd2bf72aaeb); 10 čtení 2,8 od 2:00 3. 9. (lambda), jinak 6,0.

**Požadovaný assert contract:** Blok Noc z [`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408) má `tbr_pct` a `tbr2_pct` 2,0, pokrytí 100,0 a riziko `high`; HTML obsahuje `<b>Noc: pod 3,0: 2,0 % (cíl &lt; 1 %)</b>` a neobsahuje `Noční profil v normě`.

**Meze:** Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-50a7a58cf1b1b45e"></a>
#### 10.6. Ráno s 6 % pod 3,9 je červené s textem

**ID:** `SYMBOL-50a7a58cf1b1b45e` · **Funkce:** `157–169` · **Původní název:** `test_model_rano_6_procent_cervena_i_text_2026_10_03`

**Příprava:** Deset dní řady; v 8:00 dnů 1–10 čtyři čtení 3,5, ve dnech 1–3 pět (lambda), jinak 6,0.

**Požadovaný assert contract:** Blok Ráno má `tbr_pct` 6,0 a riziko `high`; HTML obsahuje `<b>Ráno: pod 3,9: 6,0 % (cíl &lt; 4 %)</b>` a neobsahuje `Zvýšené ranní riziko`.

**Meze:** Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-9a8d6449bf572cdc"></a>
#### 10.7. Blok s pokrytím pod 70 % času je šedý

**ID:** `SYMBOL-9a8d6449bf572cdc` · **Funkce:** `172–189` · **Původní název:** `test_minimum_dat_blok_70_procent_casu_2026_10_03`

**Příprava:** 12 minutových čtení 6,0 od 19:00 1. 9.; potom 36 čtení 6,0 po 5 min od 18:00.

**Požadovaný assert contract:** První data: blok Večer má `n` 12, riziko `nodata`, důvod `pokryti` a pokrytí pod 70; druhá data: pokrytí nejméně 70 a riziko `low`; HTML z prvních dat obsahuje `% času bloku za období (potřeba &#8805; 70 %)`.

**Meze:** Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-63c0786078f95f7f"></a>
#### 10.8. Podíl pod 3,9 se počítá z času, ne z počtu čtení

**ID:** `SYMBOL-63c0786078f95f7f` · **Funkce:** `192–200` · **Původní název:** `test_procenta_z_casu_ne_z_poctu_cteni_2026_10_03`

**Příprava:** 60 minutových čtení 3,5 od 0:00 1. 9. a 20 čtení 6,0 po 15 min od 1:15.

**Požadovaný assert contract:** `tbr_pct` bloku Noc je od 15,0 do 25,0.

**Meze:** Docstring: podle počtu čtení by to bylo asi 75 %. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-60b0bbbceb07a621"></a>
#### 10.9. Ráno s 16,7 % nad 10,0 je zelené s čísly

**ID:** `SYMBOL-60b0bbbceb07a621` · **Funkce:** `203–214` · **Původní název:** `test_tar_bloky_z_casu_a_bez_mezistupne_2026_10_03`

**Příprava:** Sedm dní řady; 12 čtení 11,0 od 7:00 (lambda), jinak 6,0.

**Požadovaný assert contract:** Blok Ráno z [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e) má `tar_std_pct` 16,7 a riziko `low`; HTML obsahuje `Ráno: v cíli (nad 10,0: 16,7 %, nad 13,9: 0,0 %)` a neobsahuje `střední riziko`.

**Meze:** Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-69a56e475a76a73d"></a>
#### 10.10. Semafor a text používají stejné prahy

**ID:** `SYMBOL-69a56e475a76a73d` · **Funkce:** `219–237` · **Původní název:** `test_semafor_a_text_stejne_prahy_2026_10_03`

**Příprava:** HTML z [`_adv_vse`](#symbol-1f0b497c4302014a).

**Požadovaný assert contract:** HTML obsahuje texty červených bloků Noc a Večer (hypo) a Noc (TAR) s porušenými podmínkami a cíli, zelené bloky Odpoledne (hypo) a Večer (TAR) s čísly a text šedého bloku s pokrytím 40 %; neobsahuje devět starých textů a mezistupňů a obsahuje větu, že prahy jsou praxe GlucoBite, ne konsenzus.

**Meze:** Kontroluje přesné řetězce s HTML entitami. Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-c9634465ef93efaf"></a>
#### 10.11. Lékařský souhrn uvádí TAR jen u červeného bloku

**ID:** `SYMBOL-c9634465ef93efaf` · **Funkce:** `240–245` · **Původní název:** `test_souhrn_tar_jen_cervene_bloky_2026_10_03`

**Příprava:** HTML s blokem Večer ([`_hyper`](#symbol-9b11e8ea88c95c75)) 16 a 0 a potom 30 a 0.

**Požadovaný assert contract:** S 16 % HTML neobsahuje `&#9651; TAR Večer`, s 30 % ho obsahuje.

**Meze:** Prahy a klinická vhodnost se nehodnotí. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-6ea422dfea67768d"></a>
#### 10.12. Starý payload bloku se přehodnotí tabulkou B20.7

**ID:** `SYMBOL-6ea422dfea67768d` · **Funkce:** `248–253` · **Původní název:** `test_senior_z_reportu_prehodnoti_bloky_2026_10_03`

**Příprava:** Starý payload bloku Ráno bez `porusene` s `tbr_pct` 6,0, `risk` `medium` a 2 epizodami.

**Požadovaný assert contract:** HTML obsahuje `<b>Ráno: pod 3,9: 6,0 % (cíl &lt; 4 %)</b>`.

**Meze:** Název zmiňuje seniora, payload ale příznak seniora nemá; test dokládá jen přehodnocení starého payloadu (podle docstringu cache). Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-80736d4656be4544"></a>
#### 10.13. Karta noci, tabulka epizod a semafor dají shodně 2 epizody

**ID:** `SYMBOL-80736d4656be4544` · **Funkce:** `258–271` · **Původní název:** `test_noc_rep_02_karta_noc_a_tabulka_shodne_2026_10_03`

**Příprava:** Jeden den řady; 3,5 v 1:00–1:20 a 2:05–2:25 (po pěti bodech), jinak 6,0.

**Požadovaný assert contract:** [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) dá 2 epizody; [`_calc_night_safety`](../backend/report-jidlo-noc-stacking.md#symbol-137690a1cdc312a7) dá 2 shluky a nejdelší nejvýš 30 min; blok Noc má `hypo_count` 2.

**Meze:** Docstring: regrese opravená už v B20.2. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md), [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md), [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-a3f0dfacb19f1232"></a>
#### 10.14. Anglický report semaforů bez češtiny

**ID:** `SYMBOL-a3f0dfacb19f1232` · **Funkce:** `276–282` · **Původní název:** `test_anglicky_report_b207_2026_10_03`

**Příprava:** HTML z [`_adv_vse`](#symbol-1f0b497c4302014a) v jazyce `en`.

**Požadovaný assert contract:** HTML neobsahuje 14 vyjmenovaných českých řetězců a obsahuje `Night: below 3.0: 2.0 % (target &lt; 1 %)`.

**Meze:** Bez docstringu. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b20-7-semafory-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b20_7_semafory_2026_10_03.py` · **Umístění:** `1–282` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `ZoneInfo`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `services.denni_okna`. Konstanty `UTC` a `PRAHA` (`Europe/Prague`) nemají vlastní identitu. Nemá `pytestmark`, parametrizaci ani asynchronní případy.

<a id="symbol-637a2a0a65e5928b"></a>
#### `_lok`

**ID:** `SYMBOL-637a2a0a65e5928b` · **Umístění:** `30–32` · **Role:** pomocná definice

Vstupy: den září 2026, hodina a minuta (výchozí 0). Vrátí pražský čas převedený na UTC. Podle výskytu jména ve zdroji ho používá 6 z 14 případů modulu (č. 5, 6, 7, 8, 9, 13); dále helper [`_rada`](#symbol-5afd9cd2bf72aaeb).

<a id="symbol-5afd9cd2bf72aaeb"></a>
#### `_rada`

**ID:** `SYMBOL-5afd9cd2bf72aaeb` · **Umístění:** `35–42` · **Role:** pomocná definice

Vstupy: počet dní a funkce hodnoty podle času (výchozí lambda níže). Vrátí souvislou řadu po 5 min od pražské půlnoci 1. 9. 2026, 288 čtení na den. Podle výskytu jména ve zdroji ho používá 4 z 14 případů modulu (č. 5, 6, 9, 13).

<a id="symbol-58a46a910e110900"></a>
#### `_render`

**ID:** `SYMBOL-58a46a910e110900` · **Umístění:** `45–63` · **Role:** pomocná definice

Vstupy: `advanced` a jazyk (výchozí `cs`). Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s profilem 3,9–10,0 mmol/l, TIR 80 %, TBR 1,0 %, TAR 19,0 %, 4 000 čteními, průměrem 6,5 a aktivitou senzoru 95 %, prázdnými odhady ISF, bez snímků a s pevnými řetězci platnosti `e` a `r`. Podle výskytu jména ve zdroji ho používá 9 z 14 případů modulu (č. 3, 5, 6, 7, 9, 10, 11, 12, 14).

<a id="symbol-e70c7b4350abca4c"></a>
#### `_blok`

**ID:** `SYMBOL-e70c7b4350abca4c` · **Umístění:** `66–69` · **Role:** pomocná definice

Vstupy: štítek a další pole. Vrátí slovník bloku s `hours` `x`, `n` 600 a pokrytím 95 % doplněný o další pole. Podle výskytu jména ve zdroji ho žádný z 14 případů modulu nevolá přímo; používají ho helpery [`_hyper`](#symbol-9b11e8ea88c95c75) a [`_hypo`](#symbol-2f759f88ce85b922).

<a id="symbol-2f759f88ce85b922"></a>
#### `_hypo`

**ID:** `SYMBOL-2f759f88ce85b922` · **Umístění:** `72–75` · **Role:** pomocná definice

Vstupy: štítek, TBR pod 3,9 a pod 3,0 v % a jménem senior a pokrytí. Vrátí blok [`_blok`](#symbol-e70c7b4350abca4c) s těmito hodnotami, jednou epizodou a výsledkem [`hypo_semafor_b207`](../backend/report-semafory.md#symbol-aeca325c06e31ed7) (n 600). Podle výskytu jména ve zdroji ho používá 1 z 14 případů modulu (č. 3); dále helper [`_adv_vse`](#symbol-1f0b497c4302014a).

<a id="symbol-9b11e8ea88c95c75"></a>
#### `_hyper`

**ID:** `SYMBOL-9b11e8ea88c95c75` · **Umístění:** `78–81` · **Role:** pomocná definice

Vstupy: štítek, TAR nad 10,0 a nad 13,9 v % a jménem pokrytí. Vrátí blok s `tar1_pct` a `tar_std_pct` rovnými TAR, jednou epizodou, horní mezí 10,0 a výsledkem [`hyper_semafor_b207`](../backend/report-semafory.md#symbol-b7b2ad05e2f1585b). Podle výskytu jména ve zdroji ho používá 1 z 14 případů modulu (č. 11); dále helper [`_adv_vse`](#symbol-1f0b497c4302014a).

<a id="symbol-1f0b497c4302014a"></a>
#### `_adv_vse`

**ID:** `SYMBOL-1f0b497c4302014a` · **Umístění:** `84–101` · **Role:** pomocná definice

Bez vstupu. Vrátí `advanced` s pěti hypo bloky (Noc 2,0 a 2,0, Ráno 6,0 a 0,0, Odpoledne 1,2 a 0,2, Večer 5,0 a 1,5, Pozdní večer 0 a 0 s pokrytím 40 %) a pěti TAR bloky (30 a 6, 26 a 0, 30 a 1, 16 a 0, 40 a 6); komentáře značí očekávaný stav. Podle výskytu jména ve zdroji ho používá 2 z 14 případů modulu (č. 10, 14).

## Dohledatelnost lambd

Lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Pojmenované vnořené funkce a třídy jsou popsané výše jako pomocné definice s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-a0118e94ffbe01fa"></a>`SYMBOL-a0118e94ffbe01fa` · 402 | `test_f_batch_accepts_and_counts.lambda#1`, náhrada `AppErrorLogRepository.create_batch_bulk` | [případ 3.17 `test_f_batch_accepts_and_counts`](#symbol-9bf6a122cd16f62e) | Vrátí [`_async`](#symbol-0191b0f8a7d2aa5a) s počtem předaných řádků. |
| <a id="symbol-f87c8ecfab11d91b"></a>`SYMBOL-f87c8ecfab11d91b` · 417 | `test_f_duplicate_keys_are_duplicates_not_errors.lambda#1`, náhrada `AppErrorLogRepository.create_batch_bulk` | [případ 3.18 `test_f_duplicate_keys_are_duplicates_not_errors`](#symbol-5b998c1cd62b698a) | Vrátí [`_async`](#symbol-0191b0f8a7d2aa5a) s počtem předaných řádků. |
| <a id="symbol-fc38e030eef90cf3"></a>`SYMBOL-fc38e030eef90cf3` · 430 | `test_f_conflict_in_db_is_reported_as_duplicate.lambda#1`, náhrada `AppErrorLogRepository.create_batch_bulk` | [případ 3.19 `test_f_conflict_in_db_is_reported_as_duplicate`](#symbol-075ebc5410b2f5c3) | Vrátí [`_async`](#symbol-0191b0f8a7d2aa5a) s hodnotou 1 bez ohledu na počet řádků. |
| <a id="symbol-3421a52ba0601d16"></a>`SYMBOL-3421a52ba0601d16` · 541 | `test_g_field_crypto_roundtrip.lambda#1`, náhrada `utils.field_crypto._fernet` | [případ 3.27 `test_g_field_crypto_roundtrip`](#symbol-92642d319ed6187d) | Vrátí instanci `Fernet` s nově vygenerovaným klíčem připravenou v testu. |
| <a id="symbol-4dd17947ac694eea"></a>`SYMBOL-4dd17947ac694eea` · 243 | `test_c06_ciste_funkce.lambda#1`, podmínka epizody pro 30 bodů | [případ 4.8 `test_c06_ciste_funkce`](#symbol-3bace5cd277437fb) | Vrátí pravdu pro hodnotu nad 8,0. |
| <a id="symbol-a5a8a8ef289b8bce"></a>`SYMBOL-a5a8a8ef289b8bce` · 244 | `test_c06_ciste_funkce.lambda#2`, podmínka epizody pro 29 bodů | [případ 4.8 `test_c06_ciste_funkce`](#symbol-3bace5cd277437fb) | Vrátí pravdu pro hodnotu nad 8,0. |
| <a id="symbol-46bf9d1406216873"></a>`SYMBOL-46bf9d1406216873` · 46 | `FakeResult.scalars.lambda#1`, metoda `all` výsledku `scalars()` | [pomocná definice `FakeResult.scalars`](#symbol-f42c882246264266) | Vrátí kopii seznamu `scalars_all`. |
| <a id="symbol-d2083c0c5a0040f9"></a>`SYMBOL-d2083c0c5a0040f9` · 35 | `_rada.lambda#1`, výchozí hodnota parametru `hodnota` | [pomocná definice `_rada`](#symbol-5afd9cd2bf72aaeb) | Vrátí 6,0 pro libovolný čas. |
| <a id="symbol-dd5d39183f329a9a"></a>`SYMBOL-dd5d39183f329a9a` · 147 | `test_model_noc_2_procent_vse_pod_3_0_2026_10_03.lambda#1`, hodnota řady | [případ 10.5 `test_model_noc_2_procent_vse_pod_3_0_2026_10_03`](#symbol-ef81c0789f3491ac) | Vrátí 2,8 pro časy z množiny nízkých, jinak 6,0. |
| <a id="symbol-9c33768d1681aeeb"></a>`SYMBOL-9c33768d1681aeeb` · 164 | `test_model_rano_6_procent_cervena_i_text_2026_10_03.lambda#1`, hodnota řady | [případ 10.6 `test_model_rano_6_procent_cervena_i_text_2026_10_03`](#symbol-50a7a58cf1b1b45e) | Vrátí 3,5 pro časy z množiny nízkých, jinak 6,0. |
| <a id="symbol-6cda42b858a10475"></a>`SYMBOL-6cda42b858a10475` · 209 | `test_tar_bloky_z_casu_a_bez_mezistupne_2026_10_03.lambda#1`, hodnota řady | [případ 10.9 `test_tar_bloky_z_casu_a_bez_mezistupne_2026_10_03`](#symbol-60b0bbbceb07a621) | Vrátí 11,0 pro časy z množiny vysokých, jinak 6,0. |
| <a id="symbol-762b3488816457a3"></a>`SYMBOL-762b3488816457a3` · 264 | `test_noc_rep_02_karta_noc_a_tabulka_shodne_2026_10_03.lambda#1`, hodnota řady | [případ 10.13 `test_noc_rep_02_karta_noc_a_tabulka_shodne_2026_10_03`](#symbol-80736d4656be4544) | Vrátí 3,5 pro časy z množiny nízkých, jinak 6,0. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název nebo docstring. Docstringy s tvrzením, že případ na kódu před opravou spadne, popisují historii autora testu; zde se nic nespouštělo. Několik případů ověřuje produkční kód jen textovou kontrolou zdroje (router telemetrie, brána souhlasu, mobilní Dart), ne během; meze to uvádějí. V modulech 3, 6 a 8 je DB nahrazená atrapou (v modulech 6 a 8 s pevným pořadím výsledků). Tvrzení o produkčním chování vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 263 existujících identit k případům, pomocným definicím, registraci, lambdám a místu čtení konfigurace zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, proměnné prostředí ani zařízení. Produkční moduly služeb, routerů, schémat, middleware a konfigurace se zde nově nečetly; odkazy vedou na jejich přijaté reference. Nečetly se ani testové moduly, ze kterých případy importují nebo na které komentáře odkazují, mobilní zdroje Dart, skripty bran, runbooky a záznamy auditů. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
