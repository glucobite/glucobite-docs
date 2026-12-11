# Testy backendu: kategorie nového účtu a opravy V1-Z až V4 – backfill výsledků, výběr pacienta LibreLinkUp, přepočet IOB, prostřik, duplicitní protokoly, noční ISF, strop G2, trend reportu, Oura a pizza efekt

**Vlastník oblasti:** vývoj / serverové testy koordinačních a opravných vln V1-Z až V4 z 25. a 26. září 2026 a „den 1“ nového účtu: kategorie jídel, backfill výsledků bolusu, výběr pacienta LibreLinkUp, přepočet IOB po uložení dávky, prostřik, duplicitní protokoly a fronta vyhodnocení historie jídel, noční ISF a čisté korekce, výzva k sacharidům, strop G2, trend reportu, ranní zátěž a Oura, senzor Libre „není“ a pizza efekt.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_v3_opravy_2026_09_26.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_user_bootstrap_day1.py` | `e5079df2387b8dae6f45809c9f08d8b7e89154f84720a38e61b91276c15210d0` | 163 |
| `backend/tests/test_v1z_koordinace_2026_09_25.py` | `c71af921d34f86050e59ed06389fae6174d5902d5a821f2daed0a5a512f63f3a` | 146 |
| `backend/tests/test_v2a_z_prostrik_a_prepocet_2026_09_25.py` | `95ac9574d141e6abb2809143c6877f453b65d9c5136158983d1bc9b9348bd1a3` | 185 |
| `backend/tests/test_v2b_opravy_2026_09_25.py` | `0395cae7878113a4a551797919a4b872beb09213e91525b84e18bf713b9e8f0b` | 407 |
| `backend/tests/test_v2b_z_koordinace_2026_09_25.py` | `5eb213b8b887173dde06a9e8812b4d8b1c7e9199fe37643d6f595e0cebcf60d5` | 540 |
| `backend/tests/test_v2c_opravy_2026_09_26.py` | `06932e513bbb53c9c3e1867257c1dbafa8d3b2225b5ca32fadf1fb597aee02b0` | 383 |
| `backend/tests/test_v2c_opravy_2_2026_09_26.py` | `926a6f5ad4ef78e71572e40bdf5ed9e3049dae40a9fcdae11ef18ec9fdedb8a0` | 178 |
| `backend/tests/test_v3_opravy_2026_09_26.py` | `94f33e9200be69f2f1ca30a7a4516ca2b82916e90659403623fa51356bd259d9` | 251 |
| `backend/tests/test_v4_20_rozhodnuti_2026_09_26.py` | `f88dfaeba13213f7aa8db48324d71483b44d4d6c9aa7d8294b4af18ae90daedd` | 514 |
| `backend/tests/test_v4_pizza_o102_o103_2026_09_26.py` | `ea85e476656d964d2f09715a5f6fceec9412927f7a5569d17beb1c7fc855cc32` | 350 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [ISF](../../medicina/isf.md) · [Porce a historie dávky](../../medicina/porce-a-historie-davky.md) · [Hodnocení jídla](../../medicina/hodnoceni-jidla.md) · [Druhá dávka](../../medicina/druha-davka.md) · [Omezení bolusu a IOB](../../technika/bolus-omezeni-iob.md)

Deset serverových testových modulů hlídá nový účet („den 1“) a koordinační a opravné vlny V1-Z, V2a-Z, V2b, V2b-Z, V2c, V3 a V4 z 25. a 26. září 2026. Podle docstringů jen provádějí projektová rozhodnutí a vzorce výpočtu dávky, IOB a alarmů nemění; tato stránka je nehodnotí. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o opravách

Testy nedokládají klinickou správnost dávek ani ISF. Dokládají jen, co by služby, skripty a API vrátily nad syntetickými daty v testovací databázi nebo nad atrapami. Příklady:

- [Modul 1, případ 2](#symbol-e4311e28a173f880): nový účet nemá žádná předvyplněná jídla, jen kategorie.
- [Modul 2, případ 4](#symbol-3bad85c391f65300): při více lidech v LibreLinkUp bez zvoleného ID skript nikoho nevybere.
- [Modul 3, případ 3](#symbol-1c4900ec8035a2d8): označený prostřik se odpojí od jídla i návrhu a protokol jídla se přestaví.
- [Modul 4, případ 7](#symbol-4886eddc471b8106): třicet novějších protokolů bez vlastní dávky nevytlačí pět platných podání z historie.
- [Modul 5, případ 3](#symbol-3169dc82e3f84ef8): protokol s 20 minutami CGM se při přehodnocení stane „nelze posoudit“.
- [Modul 6, případ 1](#symbol-f11454d69610df3e): v noci pod cílem se použije ISF, který odečet nezmenší.
- [Modul 7, případ 1](#symbol-8690647dcfe117bd): rada k jídlu v noci pod cílem vychází z většího ISF (13 g).
- [Modul 8, případ 4](#symbol-a6055b6713c51bd3): nová jednodotazová cesta trendu dá stejný výsledek jako původní.
- [Modul 9, případ 16](#symbol-48667765fd95c42b): hypoglykémie se po „senzor není“ neoznačí jako neaktivní senzor.
- [Modul 10, případ 5](#symbol-e2ea4ef19af33ead): připomínka druhé dávky pizzy bere obvyklý čas druhých dávek před vrcholem CGM.

Případy volají služby, routery a skripty přímo; produkční kód se zde nečetl a odkazy vedou na přijaté výpočetní karty a reference cizích testových helperů. Tvrzení docstringů o tom, co „dnes spadne“ nebo dřív selhalo, popisují stav před opravou; test ho nedokládá.

V souborech je 243 evidovaných identit: 100 terminálních test cases, 118 vlastních pomocných definic (65 definic nejvyšší úrovně včetně fixture a tříd, 20 metod tříd a 33 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 15 vnořených lambd (10 v případech, 5 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, sacharidy v gramech, ISF v mmol/l na U, ICR v gramech na U, pokrytí a TIR v %, čas v minutách, hodinách a dnech. Čísla v testech jsou syntetická vstupní data nebo očekávané výsledky; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md) — výsledek bolusu a pokrytí okna při backfillu (modul 2).
- [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md) — výběr pacienta LibreLinkUp (modul 2).
- [CALC-IOB](../../medicina/iob.md) — přepočet IOB po uložení nebo opravě dávky (moduly 3 a 5).
- [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md) — historie dávek jídla, podání a strop třiceti (moduly 3 a 4).
- [CALC-DAVKA](../../medicina/davka.md) — výsledný návrh dávky (moduly 4 a 7).
- [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md) — vyhodnocení protokolu jídla a fronta (modul 5).
- [CALC-ISF-NOC](../../medicina/isf.md) a [CALC-ISF-VYBER](../../medicina/isf.md) — noční ISF a výběr úrovně ISF (moduly 6 a 7).
- [CALC-ISF-KOREKCE](../../medicina/isf.md) — čisté korekce pro odhad ISF (modul 6).
- [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md) — stropy G1, G2 a G4 a text omezení (moduly 6 a 7).
- [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md) — výzva k sacharidům (modul 7).
- [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md) — práh pokrytí srovnání jídel (modul 8).
- [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md) — měsíční trend reportu (modul 8).
- [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md) — ranní zátěž a chybějící složky (modul 9).
- [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md) — starší skóre spánku a připravenost (modul 9).
- [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) — příznak neaktivního senzoru Libre (modul 9).
- [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md) — druhá dávka a čas připomínky pizza efektu (modul 10).

Případy nad registrací, izolací dat, strukturou kódu, migracemi, zámky, plánováním úloh, texty a výpisy skriptů karty nemají a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_user_bootstrap_day1.py`

**Zdroj:** `backend/tests/test_user_bootstrap_day1.py`

Serverový modul hlídá podle docstringu „den 1“ nového účtu: registrace má založit výchozí kategorie jídel, ale žádná jídla. Kategorie jsou podle docstringu jen štítek bez sacharidů; jídla se nepředvyplňují, protože jejich `carbs_grams` vstupuje do výpočtu bolusu. Případy registrují účet přes `POST /api/v1/auth/register` (helper [`_register`](#symbol-24fd861a69b56463)), čtou kategorie a jídla z testovací databáze a volají `ensure_default_meal_categories` ze `services/user_bootstrap_service.py`; produkční kód se zde nečetl. Testovací heslo a e-mailové adresy (hodnoty se neopisují) jsou syntetické. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Všech šest případů je asynchronních se značkou `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-3a396a45f4d3efe8"></a>
#### 1. Nový účet dostane výchozí kategorie jídel

**ID:** `SYMBOL-3a396a45f4d3efe8` · **Funkce:** `49–67` · **Dekorátor:** ř. 48 · **Původní název:** `test_new_user_gets_default_meal_categories`

**Příprava:** Přes `monkeypatch` zapne `settings.enable_registration`; účet zaregistruje [`_register`](#symbol-24fd861a69b56463) a načte [`_user_by_email`](#symbol-93e89c7e4770bdfb); kategorie se čtou dotazem na `MealCategory` daného uživatele.

**Požadovaný assert contract:** Počet kategorií se rovná délce `DEFAULT_MEAL_CATEGORIES`; mezi jmény jsou `Snídaně`, `Oběd` a `Večeře` a všechny kategorie mají `is_active`.

**Meze:** Ostatní jména výchozí sady ani pořadí test nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

<a id="symbol-e4311e28a173f880"></a>
#### 2. Nový účet nemá žádná předvyplněná jídla

**ID:** `SYMBOL-e4311e28a173f880` · **Funkce:** `71–81` · **Dekorátor:** ř. 70 · **Původní název:** `test_new_user_gets_no_seeded_meals`

**Příprava:** Zapnutá registrace, nový účet přes [`_register`](#symbol-24fd861a69b56463) a [`_user_by_email`](#symbol-93e89c7e4770bdfb).

**Požadovaný assert contract:** Dotaz na `Meal` daného uživatele vrátí prázdný seznam.

**Meze:** Kontroluje jen tabulku jídel, ne aliasy ani jiné katalogy. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

<a id="symbol-347a4aaff1231541"></a>
#### 3. Dva nové účty mají oddělené sady kategorií

**ID:** `SYMBOL-347a4aaff1231541` · **Funkce:** `85–112` · **Dekorátor:** ř. 84 · **Původní název:** `test_categories_are_tenant_isolated`

**Příprava:** Zapnutá registrace; dva účty přes [`_register`](#symbol-24fd861a69b56463), oba načtené [`_user_by_email`](#symbol-93e89c7e4770bdfb).

**Požadovaný assert contract:** Účty mají různé `id`; obě množiny `id` kategorií jsou neprázdné a nemají společný prvek.

**Meze:** Jména kategorií test neporovnává. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

<a id="symbol-3d4b581692d251ff"></a>
#### 4. Starý účet bez kategorií je dostane při prvním GET

**ID:** `SYMBOL-3d4b581692d251ff` · **Funkce:** `116–129` · **Dekorátor:** ř. 115 · **Původní název:** `test_get_meal_categories_backfills_old_account`

**Příprava:** Fixture `test_user`; jeho kategorie se smažou (`delete` a `commit`) a zavolá se `GET /api/v1/meal-categories/` s `auth_headers`.

**Požadovaný assert contract:** Odpověď má stav 200 a seznam o délce `DEFAULT_MEAL_CATEGORIES`.

**Meze:** Obsah položek ani zápis do databáze po GET test nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

<a id="symbol-6edaa7d8deede094"></a>
#### 5. Doplnění kategorií je idempotentní

**ID:** `SYMBOL-6edaa7d8deede094` · **Funkce:** `133–138` · **Dekorátor:** ř. 132 · **Původní název:** `test_backfill_is_idempotent`

**Příprava:** Dvakrát po sobě volá `ensure_default_meal_categories` pro `test_user`.

**Požadovaný assert contract:** Druhé volání vrátí 0, první vrátí číslo aspoň 0.

**Meze:** Docstring zmiňuje i stav po soft-delete všech kategorií; tento případ žádné kategorie neskrývá ani nemaže, to pokrývá až případ 6. Kolik kategorií vrátilo první volání, test neurčuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

<a id="symbol-37816b10954d6c11"></a>
#### 6. Kdo si kategorie skryje, nedostane je zpět

**ID:** `SYMBOL-37816b10954d6c11` · **Funkce:** `142–163` · **Dekorátor:** ř. 141 · **Původní název:** `test_backfill_respects_user_deleting_all_categories`

**Příprava:** Smaže kategorie `test_user`, doplní je `ensure_default_meal_categories`, pak je hromadně nastaví `is_active=False` a zavolá `GET /api/v1/meal-categories/`.

**Požadovaný assert contract:** Odpověď má stav 200 a prázdný seznam.

**Meze:** Neaktivní kategorie zůstávají v tabulce; test kontroluje jen odpověď API. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-user-bootstrap-day1"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_user_bootstrap_day1.py` · **Umístění:** `1–163` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: „den 1“ – kategorie ano, jídla ne; uvádí historii do srpna 2026 a mobil s jediným GET na `/meal-categories`. Importuje `pytest`, `select`, `settings`, modely `Meal`, `MealCategory` a `User` a z `services.user_bootstrap_service` `DEFAULT_MEAL_CATEGORIES` a `ensure_default_meal_categories`. Konstanta `_PW` (testovací heslo, hodnota se neopisuje) nemá vlastní identitu. Modul definuje automatickou fixture `_reset_rate_limit` a dva asynchronní helpery; asynchronní případy mají značku `pytest.mark.asyncio`.

<a id="symbol-85071811947d174d"></a>
#### `_reset_rate_limit`

**ID:** `SYMBOL-85071811947d174d` · **Umístění:** `27–32` · **Role:** pomocná definice

Automatická fixture (`autouse=True`): před případem a po něm vyprázdní `rate_limit._buckets` z `middleware.rate_limit`, aby opakované registrace nenarazily na limit požadavků. Jménem ji žádný případ nežádá.

<a id="symbol-24fd861a69b56463"></a>
#### `_register`

**ID:** `SYMBOL-24fd861a69b56463` · **Umístění:** `35–39` · **Role:** pomocná definice

Vstupy: testovací klient a e-mail. Pošle `POST /api/v1/auth/register` s e-mailem a testovacím heslem a ověří stav 202 (jinak selže s textem odpovědi). Nic nevrací. Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 1, 2, 3).

<a id="symbol-93e89c7e4770bdfb"></a>
#### `_user_by_email`

**ID:** `SYMBOL-93e89c7e4770bdfb` · **Umístění:** `42–45` · **Role:** pomocná definice

Vstupy: session a e-mail. Vrátí jediného uživatele s tímto e-mailem (`scalar_one`). Podle výskytu jména ve zdroji ho používají 3 ze 6 případů modulu (č. 1, 2, 3).

## Modul 2: `test_v1z_koordinace_2026_09_25.py`

**Zdroj:** `backend/tests/test_v1z_koordinace_2026_09_25.py`

Serverový modul V1-Z z 25. 9. 2026 hlídá dva koordinační doplňky. Za prvé skript `scripts/backfill_bolus_outcomes.py` (import `bf`) má podle docstringu používat stejnou kontrolu pokrytí okna jako monitor výsledků bolusu po C16: osm čtení nahromaděných v prvních 35 minutách ze čtyř hodin výsledek nevytvoří. Za druhé `_verify` ze `scripts/seed_libre_connection.py` (import `seed`) dostává od V1-G1 seznam lidí z LibreLinkUp a při více lidech bez zvoleného `patient_id` nesmí nikoho vybrat. Produkční kód se zde nečetl. Síť nahrazuje třída [`_FakePoller`](#symbol-43cf8767a45ad923). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy bez značky `pytest.mark.asyncio` spouští pytest díky `asyncio_mode = auto` v `backend/pytest.ini`; bez tohoto nastavení by korutinu nespustil.

### Dohledatelné test cases

<a id="symbol-3af15d5fe3a975d1"></a>
#### 1. Backfill: osm čtení na začátku okna výsledek nevytvoří

**ID:** `SYMBOL-3af15d5fe3a975d1` · **Funkce:** `63–73` · **Původní název:** `test_backfill_8_cteni_na_zacatku_okna_je_null`

**Příprava:** Dávka 30 dní zpět (podle komentáře mimo 14denní lookback monitoru) s návrhem z [`_bolus`](#symbol-45faca990159bd2a); [`_rada`](#symbol-62247d737d91bd0d) přidá glykémie 7,0 v minutách 0 až 35 po pěti (osm čtení). Volá `bf._outcome_user` pro `test_user`.

**Požadovaný assert contract:** Vrácená dvojice je 1 kandidát a 0 spočtených; `outcome` návrhu podle [`_outcome`](#symbol-c261f44828589a58) zůstane `None`.

**Meze:** Kde přesně leží mez pokrytí, test neurčuje; pokrývá jen tento rozklad čtení. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-6d8e29ad6430322c"></a>
#### 2. Backfill: plně pokryté okno se spočítá

**ID:** `SYMBOL-6d8e29ad6430322c` · **Funkce:** `76–86` · **Původní název:** `test_backfill_plne_pokryti_se_spocita`

**Příprava:** Stejná dávka a návrh z [`_bolus`](#symbol-45faca990159bd2a); [`_rada`](#symbol-62247d737d91bd0d) přidá glykémie 7,0 v minutách 0 až 240 po pěti (49 čtení). Volá `bf._outcome_user`.

**Požadovaný assert contract:** Dvojice je (1, 1); `outcome` z [`_outcome`](#symbol-c261f44828589a58) není `None` a má `n_readings` 49.

**Meze:** Další pole výsledku test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-3a210647ec10d16b"></a>
#### 3. Jeden člověk v seznamu se vybere sám

**ID:** `SYMBOL-3a210647ec10d16b` · **Funkce:** `118–122` · **Původní název:** `test_verify_jeden_clovek_se_vybere_sam`

**Příprava:** Atrapa [`_FakePoller`](#symbol-43cf8767a45ad923) se seznamem o jednom člověku z [`_clovek`](#symbol-1dd77b35ab908976) (`p-1`); `seed._verify` s náhradními přihlašovacími údaji a hostitelem `api-eu.libreview.io`.

**Požadovaný assert contract:** Vrácené `patient_id` je `p-1` a hostitel `api-eu.libreview.io`.

**Meze:** Příznak aktivního senzoru a informace o něm test nečte. Vazba: [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md).

<a id="symbol-3bad85c391f65300"></a>
#### 4. Více lidí bez volby: nic se nevybere

**ID:** `SYMBOL-3bad85c391f65300` · **Funkce:** `125–133` · **Původní název:** `test_verify_vic_lidi_bez_volby_nehada_prvniho`

**Příprava:** Atrapa [`_FakePoller`](#symbol-43cf8767a45ad923) se dvěma lidmi z [`_clovek`](#symbol-1dd77b35ab908976) (`p-1`, `p-2`); `seed._verify` bez `patient_id`.

**Požadovaný assert contract:** Vyhodí `seed.PatientChoiceNeeded` s `reason` `multiple_patients` a seznamem `patients`, jehož `patient_id` jsou `p-1` a `p-2`; pole `initials` u žádné položky neobsahuje celé křestní jméno druhé osoby (podle komentáře jen iniciály).

**Meze:** Jména se kontrolují jen pro jedno křestní jméno; tvar iniciál test neurčuje. Docstring popisuje i dřívější `AttributeError`; to test nedokládá. Vazba: [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md).

<a id="symbol-142b34ad750845e9"></a>
#### 5. Více lidí se zvoleným ID: vezme se zvolený

**ID:** `SYMBOL-142b34ad750845e9` · **Funkce:** `136–139` · **Původní název:** `test_verify_vic_lidi_s_patient_id_vezme_zvoleneho_i_kdyz_neni_prvni`

**Příprava:** Atrapa [`_FakePoller`](#symbol-43cf8767a45ad923) se dvěma lidmi z [`_clovek`](#symbol-1dd77b35ab908976); `seed._verify` s `patient_id` `p-2`.

**Požadovaný assert contract:** Vrácené `patient_id` je `p-2`.

**Meze:** Ostatní vrácené hodnoty test nečte. Vazba: [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md).

<a id="symbol-4f6cf1a9f2eff2fc"></a>
#### 6. Zvolené ID mimo seznam se odmítne

**ID:** `SYMBOL-4f6cf1a9f2eff2fc` · **Funkce:** `142–146` · **Původní název:** `test_verify_patient_id_mimo_seznam_se_odmitne`

**Příprava:** Atrapa [`_FakePoller`](#symbol-43cf8767a45ad923) s jedním člověkem z [`_clovek`](#symbol-1dd77b35ab908976) (`p-1`); `seed._verify` s `patient_id` `p-9`.

**Požadovaný assert contract:** Vyhodí `seed.PatientChoiceNeeded` s `reason` `patient_not_found`.

**Meze:** Obsah seznamu `patients` v této výjimce test nečte. Vazba: [CALC-LLU-PATIENT-CHOICE](../../technika/librelinkup-sluzba.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v1z-koordinace-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v1z_koordinace_2026_09_25.py` · **Umístění:** `1–146` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V1-Z (25. 9. 2026), body 1 (backfill a pokrytí okna, C16) a 2 (`_verify` a seznam lidí, INT01, Q16 B). Importuje `uuid`, `datetime`, `pytest`, `select`, modely `BolusSuggestion`, `GlucoseReading` a `InsulinDose`, skripty `backfill_bolus_outcomes` jako `bf` a `seed_libre_connection` jako `seed` a třídu `LibreLinkUpPoller`. Fixture modul nedefinuje; asynchronní případy nemají značku `pytest.mark.asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-6afddfe6a1c033fe"></a>
#### `_now`

**ID:** `SYMBOL-6afddfe6a1c033fe` · **Umístění:** `31–32` · **Role:** pomocná definice

Vrátí aktuální čas v UTC. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2).

<a id="symbol-45faca990159bd2a"></a>
#### `_bolus`

**ID:** `SYMBOL-45faca990159bd2a` · **Umístění:** `35–45` · **Role:** pomocná definice

Vstupy: session, uživatel a čas dávky. Založí `BolusSuggestion` (návrh 3,0 U při CGM 7,0) a k němu `InsulinDose` 3,0 U rychlého inzulinu se zdrojem `manual`, náhodným klíčem idempotence a vazbou na návrh; po každém kroku `flush`. Vrátí návrh. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2).

<a id="symbol-62247d737d91bd0d"></a>
#### `_rada`

**ID:** `SYMBOL-62247d737d91bd0d` · **Umístění:** `48–54` · **Role:** pomocná definice

Vstupy: session, uživatel, začátek, iterovatelné minuty a hodnota. Pro každou minutu přidá `GlucoseReading` s danou hodnotou, zdrojem `dexcom_share` a náhodným klíčem; nakonec `flush`. Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2).

<a id="symbol-c261f44828589a58"></a>
#### `_outcome`

**ID:** `SYMBOL-c261f44828589a58` · **Umístění:** `57–60` · **Role:** pomocná definice

Vstupy: session a návrh. Vrátí sloupec `outcome` daného návrhu (`scalar_one`). Podle výskytu jména ve zdroji ho používají 2 ze 6 případů modulu (č. 1, 2).

<a id="symbol-1dd77b35ab908976"></a>
#### `_clovek`

**ID:** `SYMBOL-1dd77b35ab908976` · **Umístění:** `93–96` · **Role:** pomocná definice

Vstupy: ID, křestní jméno a příjmení. Vrátí slovník s klíči `patientId`, `firstName` a `lastName`, bez objektu `sensor` (podle komentáře pak `_sensor_active` vrátí neaktivní senzor, což výběru nevadí). Podle výskytu jména ve zdroji ho používají 4 ze 6 případů modulu (č. 3, 4, 5, 6).

<a id="symbol-ac22e2db032e16ea"></a>
#### `_Sess`

**ID:** `SYMBOL-ac22e2db032e16ea` · **Umístění:** `99–100` · **Role:** pomocná definice

Atrapa přihlášené relace s jediným atributem třídy `host` = `api-eu.libreview.io`. Podle výskytu jména ve zdroji ho žádný ze 6 případů modulu nevolá přímo; používá ho helper [`_FakePoller`](#symbol-43cf8767a45ad923).

<a id="symbol-43cf8767a45ad923"></a>
#### `_FakePoller`

**ID:** `SYMBOL-43cf8767a45ad923` · **Umístění:** `103–115` · **Role:** pomocná definice

Atrapa polleru bez sítě (podle docstringu). Ukládá připravený seznam lidí; metody `_login` a `_get_connections` vracejí připravená data a atribut třídy `_sensor_active` je převzatý z `LibreLinkUpPoller._sensor_active` (produkční metoda, zde nečtená). Podle výskytu jména ve zdroji ho používají 4 ze 6 případů modulu (č. 3, 4, 5, 6).

<a id="symbol-8a22dc082a1acd1e"></a>
#### `_FakePoller.__init__` (metoda)

**ID:** `SYMBOL-8a22dc082a1acd1e` · **Umístění:** `106–107` · **Role:** pomocná definice · **Vlastník:** [`_FakePoller`](#symbol-43cf8767a45ad923)

Uloží předaný seznam lidí do `_connections`.

<a id="symbol-62a506a60b73c2a5"></a>
#### `_FakePoller._login` (metoda)

**ID:** `SYMBOL-62a506a60b73c2a5` · **Umístění:** `109–110` · **Role:** pomocná definice · **Vlastník:** [`_FakePoller`](#symbol-43cf8767a45ad923)

Ignoruje vstupy a vrátí novou instanci [`_Sess`](#symbol-ac22e2db032e16ea).

<a id="symbol-58b5800b42c0bd35"></a>
#### `_FakePoller._get_connections` (metoda)

**ID:** `SYMBOL-58b5800b42c0bd35` · **Umístění:** `112–113` · **Role:** pomocná definice · **Vlastník:** [`_FakePoller`](#symbol-43cf8767a45ad923)

Ignoruje vstupy a vrátí uložený seznam `_connections`.

## Modul 3: `test_v2a_z_prostrik_a_prepocet_2026_09_25.py`

**Zdroj:** `backend/tests/test_v2a_z_prostrik_a_prepocet_2026_09_25.py`

Serverový modul V2a-Z (25. 9. 2026) dorovnává podle docstringu dvě rozhodnutí majitele. Q13 A (C21): uložení dávky přes skutečnou cestu mobilu `POST /api/v1/insulin/doses/` má spustit přepočet IOB, ale jeho chyba nesmí uložení zablokovat. DK3 (C18): prostřik se přes starší cestu `POST /api/v1/sync/push/` má tvrdě označit, odpojit od jídla i od návrhu a protokol jídla se má přestavět. Výpočet IOB nahrazuje atrapa [`_FakeIob`](iob-parametry-prepocet-atribuce.md#symbol-153b535e4b9dd834) s instalací [`_install_fake`](iob-parametry-prepocet-atribuce.md#symbol-0672a7cc9baf5e04), čekáním [`_wait_for`](iob-parametry-prepocet-atribuce.md#symbol-e375f4f6250bade3) a mutexem [`_mutex`](iob-parametry-prepocet-atribuce.md#symbol-44eb060cf7331c94) z `tests.test_iob_prepocet_neblokuje_2026_09_25`; odtud se importuje i automatická fixture [`_cisty_mutex`](iob-parametry-prepocet-atribuce.md#symbol-f972896716b28b98). Jídlo, čas oběda, dávka, protokol a výčet bolusů pocházejí z `tests.test_prostrik_nikam_2026_09_25` ([`_jidlo`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-eef1b4ef74a5d2ab), [`_obed`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-709b2b18866f6757), [`_davka`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-27c7014d370ba39d), [`_protokol`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-65b008acf87f676e), [`_bolusy`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-f7c7bc4fd92c07f1)). Produkční kód se zde nečetl. Čísla jsou podle docstringu testovací, ne doporučení dávky. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`fresh_engine_pool`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-c57f71c0f4905cd1) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy C21 nemají značku `pytest.mark.asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`; případy C18 značku mají.

### Dohledatelné test cases

<a id="symbol-13a6db8161307a28"></a>
#### 1. Uložení dávky přes /insulin/doses/ spustí přepočet; jeho chyba dávku neblokuje

**ID:** `SYMBOL-13a6db8161307a28` · **Funkce:** `58–83` · **Původní název:** `test_c21_insulin_doses_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`

**Příprava:** Atrapa [`_FakeIob`](iob-parametry-prepocet-atribuce.md#symbol-153b535e4b9dd834) s `always_fail=True` nainstalovaná [`_install_fake`](iob-parametry-prepocet-atribuce.md#symbol-0672a7cc9baf5e04). `POST /api/v1/insulin/doses/` s jednou dávkou 6,0 U před 30 minutami z [`_polozka`](#symbol-58b4dbf760f1b82d).

**Požadovaný assert contract:** Odpověď 201 s `accepted_count` 1; po čekání [`_wait_for`](iob-parametry-prepocet-atribuce.md#symbol-e375f4f6250bade3) má atrapa aspoň jedno volání a jeho `from_time` není pozdější než čas dávky. V databázi je jediná dávka 6,0 U a po dalším čekání uživatel není v [`_mutex`](iob-parametry-prepocet-atribuce.md#symbol-44eb060cf7331c94).

**Meze:** Docstring popisuje stav před opravou (přepočet se neplánoval); test ho nedokládá. Kolikrát se přepočet zkoušel, test neurčuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-1a0071283bcf5704"></a>
#### 2. Selhání naplánování přepočtu dávku neblokuje

**ID:** `SYMBOL-1a0071283bcf5704` · **Funkce:** `86–107` · **Původní název:** `test_c21_insulin_doses_selhani_naplanovani_davku_neblokuje`

**Příprava:** `recalc_invalidation.schedule_iob_recalc_after_dose_save` nahradí vnořená funkce [`test_c21_insulin_doses_selhani_naplanovani_davku_neblokuje._boom`](#symbol-57629fb2fea755b1), která volání zapíše a vyhodí `RuntimeError`. `POST /api/v1/insulin/doses/` s dávkou 4,0 U z [`_polozka`](#symbol-58b4dbf760f1b82d).

**Požadovaný assert contract:** Odpověď 201; náhrada byla zavolána; v databázi je jediná dávka.

**Meze:** Množství dávky test v databázi neporovnává. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje plánování, pořadí kroků nebo odolnost proti chybě, ne výpočet).

<a id="symbol-1c4900ec8035a2d8"></a>
#### 3. Označení prostřiku přes /sync/push/ ho odpojí a přestaví protokol

**ID:** `SYMBOL-1c4900ec8035a2d8` · **Funkce:** `131–163` · **Dekorátor:** ř. 130 · **Původní název:** `test_c18_sync_push_oznaceni_prostriku_odpoji_a_prestavi_protokol`

**Příprava:** Fixture [`bez_prepoctu`](#symbol-d00b13136dab810f) vypne přepočty. Oběd z [`_obed`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-709b2b18866f6757) a [`_jidlo`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-eef1b4ef74a5d2ab), návrh 6,0 U. První `POST /api/v1/sync/push/` pošle 2,0 U dvě minuty před obědem s klíčem a vazbou na návrh a 6,0 U dvě minuty po (obojí z [`_polozka`](#symbol-58b4dbf760f1b82d)); protokol se postaví `mps.build_protocol`. Druhý push pošle tutéž 2,0 U s `is_prime=True`.

**Požadovaný assert contract:** Po prvním pushi je dávka 2,0 U (podle [`_davka`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-27c7014d370ba39d)) navázaná na jídlo i návrh a bolusy protokolu ([`_bolusy`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-f7c7bc4fd92c07f1) nad [`_protokol`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-65b008acf87f676e)) jsou po seřazení 2,0 a 6,0 U. Po druhém pushi má dávka `is_prime` True, `meal_event_id`, `meal_carbs_snapshot` i `bolus_suggestion_id` jsou `None` a bolusy protokolu jsou jen 6,0 U.

**Meze:** Stavy odpovědí se kontrolují jen v rozmezí 200 až 299. Seznam invalidací z fixture test nečte. Docstring popisuje i stav před opravou; test ho nedokládá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-1207f59b9092ad04"></a>
#### 4. Nový prostřik přes /sync/push/ si neuloží návrh

**ID:** `SYMBOL-1207f59b9092ad04` · **Funkce:** `167–185` · **Dekorátor:** ř. 166 · **Původní název:** `test_c18_sync_push_novy_prostrik_si_neulozi_navrh`

**Příprava:** Fixture [`bez_prepoctu`](#symbol-d00b13136dab810f); oběd z [`_obed`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-709b2b18866f6757) a [`_jidlo`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-eef1b4ef74a5d2ab), návrh 6,0 U. Jediný push dávky 2,0 U dvě minuty před obědem s `is_prime=True` a vazbou na návrh z [`_polozka`](#symbol-58b4dbf760f1b82d).

**Požadovaný assert contract:** Dávka podle [`_davka`](backend-potraviny-anonymizace-nulova-davka-prestavba-historie-provoz-a-verejna-data.md#symbol-27c7014d370ba39d) má `is_prime` True, `meal_event_id` `None` a `bolus_suggestion_id` `None`.

**Meze:** Protokol jídla tento případ nestaví ani nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v2a-z-prostrik-a-prepocet-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v2a_z_prostrik_a_prepocet_2026_09_25.py` · **Umístění:** `1–185` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V2a-Z (25. 9. 2026), rozhodnutí Q13 A (C21) a DK3 (C18); vzorec IOB se nemění a výpočet nahrazuje atrapa. Importuje `uuid`, `datetime`, `pytest`, `select`, `services.meal_protocol_service` jako `mps`, modely `BolusSuggestion` a `InsulinDose` a helpery dvou cizích testových modulů (včetně automatické fixture `_cisty_mutex`). Konstanty `URL_DOSES` a `URL_PUSH` nemají vlastní identitu. Vlastní fixture `bez_prepoctu`; případy C21 bez značky asyncio (`asyncio_mode = auto`), případy C18 se značkou.

<a id="symbol-58b4dbf760f1b82d"></a>
#### `_polozka`

**ID:** `SYMBOL-58b4dbf760f1b82d` · **Umístění:** `46–51` · **Role:** pomocná definice

Vstupy: množství, čas, volitelný klíč a další pole. Vrátí slovník dávky pro API: rychlý inzulin, zdroj `novopen6`, čas v ISO, klíč idempotence (předaný, jinak náhodný) a připojená další pole. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

<a id="symbol-57629fb2fea755b1"></a>
#### `test_c21_insulin_doses_selhani_naplanovani_davku_neblokuje._boom` (vnořená funkce)

**ID:** `SYMBOL-57629fb2fea755b1` · **Umístění:** `93–95` · **Role:** pomocná definice · **Vlastník:** [případ 3.2 `test_c21_insulin_doses_selhani_naplanovani_davku_neblokuje`](#symbol-1a0071283bcf5704)

Náhrada plánování přepočtu: zapíše poziční argumenty do seznamu `volano` a vyhodí `RuntimeError` se zprávou o simulované chybě fronty. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 98.

<a id="symbol-d00b13136dab810f"></a>
#### `bez_prepoctu`

**ID:** `SYMBOL-d00b13136dab810f` · **Umístění:** `115–127` · **Role:** pomocná definice

Fixture (podle docstringu: přepočty na pozadí se tu netestují a nesmí sahat do testovací DB). Přes `monkeypatch` nahradí `invalidate_after_dose_mutation` vnořenou funkcí `_inv` a `schedule_iob_recalc_after_dose_save` lambdou bez účinku; vrátí seznam zaznamenaných invalidací. Jménem nebo přes `usefixtures` ji žádají 2 ze 4 případů modulu (č. 3, 4).

<a id="symbol-5352fd38c460dac3"></a>
#### `bez_prepoctu._inv` (vnořená funkce)

**ID:** `SYMBOL-5352fd38c460dac3` · **Umístění:** `121–122` · **Role:** pomocná definice · **Vlastník:** [`bez_prepoctu`](#symbol-d00b13136dab810f)

Náhrada invalidace po změně dávky: zapíše n-tici uživatele, starého a nového času a příznaku přepočtu IOB do seznamu `invalidace`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `bez_prepoctu`) na ř. 124.

## Modul 4: `test_v2b_opravy_2026_09_25.py`

**Zdroj:** `backend/tests/test_v2b_opravy_2026_09_25.py`

Serverový modul V2b-OPRAVY opravuje podle docstringu logické problémy z nezávislé revize vlny V2b (body 1, 5, 6 a 8 zadání) a jen provádí rozhodnutí majitele bez změny výpočtu: K2-2 B (historie jídla bere jen dávky přiřazené k jídlu), K5-3 (počítají se úspěšná podání, ne řádky) a DK11 (duplicitní aliasy se nemažou, duplicitní protokoly se před odstraněním archivují). Případy volají `build_protocol` a skutečný `suggest_dose` nad testovací databází, modul přestavby `meal_protocol_rebuild.prestav_okno` a skripty `prestavba_historie_jidel` a `sloucit_tvaroh_34_do_11`. Produkční kód se zde nečetl. Čísla jsou podle docstringu testovací, ne doporučení dávky. Příprava závisí na fixture [`committed_db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-bf90c95ca258e5c7), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy mají značku `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-60a85d86fb5b9a37"></a>
#### 1. Souběh dvou přestaveb založí jediný protokol

**ID:** `SYMBOL-60a85d86fb5b9a37` · **Funkce:** `105–158` · **Dekorátor:** ř. 104 · **Původní název:** `test_bod1_soubeh_dvou_prestaveb_zalozi_jeden_protokol`

**Příprava:** Fixture `committed_db`; vlastní továrna session nad jejím spojením. `mps._iob_pred_jidlem_z_davek` nahradí vnořená funkce [`test_bod1_soubeh_dvou_prestaveb_zalozi_jeden_protokol._pomalu`](#symbol-1b2077dd9ff2e280) (spánek 0,3 s a volání původní funkce). V samostatné session se uloží uživatel, jídlo a jeho událost den zpět; [`test_bod1_soubeh_dvou_prestaveb_zalozi_jeden_protokol._prestav`](#symbol-93eb6935b6c4f7db) se pustí dvakrát souběžně přes `asyncio.gather`.

**Požadovaný assert contract:** Počet protokolů události podle [`_pocet`](#symbol-c5c0bf4d2bc7052b) je 1 a obě přestavby vrátí totéž.

**Meze:** Okno souběhu zvětšuje jen umělý spánek; test nedokládá chování při jiném časování. V bloku `finally` maže protokoly, události, jídlo i uživatele. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje plánování, pořadí kroků nebo odolnost proti chybě, ne výpočet).

<a id="symbol-6b3491069586ad04"></a>
#### 2. Přestavba aktualizuje nejnovější z duplicitních protokolů

**ID:** `SYMBOL-6b3491069586ad04` · **Funkce:** `162–171` · **Dekorátor:** ř. 161 · **Původní název:** `test_bod1_build_aktualizuje_nejnovejsi_z_duplicit`

**Příprava:** Událost jídla z [`_jidlo`](#symbol-2a0d90a4b9bf565b) dva dny zpět; dva protokoly z [`_protokol_primo`](#symbol-11af77914683b95e) s vlastní dávkou 6,0 U z [`_vlastni`](#symbol-ffcc591cbff36871), druhý založený později. Volá `mps.build_protocol`.

**Požadovaný assert contract:** Vrácené ID je ID novějšího protokolu, ne staršího; událost má podle [`_pocet`](#symbol-c5c0bf4d2bc7052b) dál dva protokoly (podle komentáře builder nic nemaže).

**Meze:** Oba protokoly mají stejný posun `dni_zpet`; pořadí určuje jen čas vložení. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

<a id="symbol-70dff7e8ae95f2b5"></a>
#### 3. Jídlo se dvěma protokoly je jedno podání

**ID:** `SYMBOL-70dff7e8ae95f2b5` · **Funkce:** `175–194` · **Dekorátor:** ř. 174 · **Původní název:** `test_bod1_duplicitni_protokol_je_jedno_podani`

**Příprava:** Profil z [`_profil`](#symbol-747ba2f283af66b9) (ICR 10, ISF 2, cíl 6). Jídlo A s protokolem 4,0 U, jídlo B se starším protokolem 6,0 U a novějším 4,0 U (vše přes [`_jidlo`](#symbol-2a0d90a4b9bf565b), [`_protokol_primo`](#symbol-11af77914683b95e) a [`_vlastni`](#symbol-ffcc591cbff36871)). Návrh z [`_navrh`](#symbol-ac4e2316bf41e8f3) pro 60 g.

**Požadovaný assert contract:** `midi_suggestion.count` je 2, `primary_source` `icr`, `suggested_dose` 6,0 U, `midi_suggestion.dose` 4,0 U a `midi_suggestion.informativni` True.

**Meze:** Podle docstringu by dříve vznikla tři podání; test to nedokládá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-f5209a48ed6139c3"></a>
#### 4. Zastaralá duplicita nenahradí nevyhodnocený nejnovější protokol

**ID:** `SYMBOL-f5209a48ed6139c3` · **Funkce:** `198–211` · **Dekorátor:** ř. 197 · **Původní název:** `test_bod1_zastarala_duplicita_nepropadne_filtrem`

**Příprava:** Profil z [`_profil`](#symbol-747ba2f283af66b9) (ICR 10, ISF 2, cíl 6). Tři jídla 2, 3 a 4 dny zpět; první dvě mají protokol 4,0 U, třetí zastaralý úspěšný protokol 6,0 U a novější nevyhodnocený 4,0 U (`success=None`, `outcome_evaluated=False`). Návrh z [`_navrh`](#symbol-ac4e2316bf41e8f3) pro 60 g.

**Požadovaný assert contract:** `midi_suggestion.count` je 2 a `midi_suggestion.dose` 4,0 U.

**Meze:** `primary_source` ani výslednou dávku test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-7bd17f84f909345f"></a>
#### 5. Skript nanečisto duplicity vypíše a nic nezmění

**ID:** `SYMBOL-7bd17f84f909345f` · **Funkce:** `226–243` · **Dekorátor:** ř. 225 · **Původní název:** `test_bod1_skript_nanecisto_duplicity_vypise_a_nezmeni`

**Příprava:** Scénář z [`_duplicity_scenar`](#symbol-b64b193074230e27) (starší protokol 6,0 U, novější 4,0 U, návrh dávky ukazující na starší). `skript.prestavba` nad spojením session s `ostre=False`, `zaloha=False` a sběrem výpisu.

**Požadovaný assert contract:** Souhrn uživatele má `duplicity` s jedinou položkou (událost, ponechaný novější, odstraněný starší) a `pred.jidel_s_vice_protokoly` 1; některý řádek výpisu obsahuje slovo `duplicita` a ID novějšího protokolu. Událost má dál dva protokoly ([`_pocet`](#symbol-c5c0bf4d2bc7052b)) a `archiv_duplicit` je `None`.

**Meze:** Přesné znění výpisu test nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výpis nebo zálohu jednorázového skriptu, ne výpočet).

<a id="symbol-c0e168fc8e222c2b"></a>
#### 6. Skript ostře sloučí do nejnovějšího a archivuje starší

**ID:** `SYMBOL-c0e168fc8e222c2b` · **Funkce:** `247–282` · **Dekorátor:** ř. 246 · **Původní název:** `test_bod1_skript_ostre_slouci_do_nejnovejsiho_s_archivem`

**Příprava:** Scénář z [`_duplicity_scenar`](#symbol-b64b193074230e27); `skript.prestavba` s `ostre=True`, `zaloha=True` a zahozeným výpisem, pak druhý běh se stejnými parametry.

**Požadovaný assert contract:** Po prvním běhu má událost jeden protokol ([`_pocet`](#symbol-c5c0bf4d2bc7052b)) a je to novější. `archiv_duplicit` je neprázdné jméno tabulky začínající `meal_protocols_duplicity_`; jediný řádek archivu má ID staršího protokolu, událost, `sloucen_do` = novější, `bolus_suggestions_ids` = [ID návrhu] a v `actions` první dávku 6,0 U. Návrh dávky ukazuje na novější protokol a `po.jidel_s_vice_protokoly` je 0. Druhý běh má prázdné `duplicity` a `archiv_duplicit` `None`.

**Meze:** Obsah ostatních sloupců archivu test nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výpis nebo zálohu jednorázového skriptu, ne výpočet).

<a id="symbol-4886eddc471b8106"></a>
#### 7. Třicet protokolů bez vlastní dávky nevytlačí platná podání

**ID:** `SYMBOL-4886eddc471b8106` · **Funkce:** `290–307` · **Dekorátor:** ř. 289 · **Původní název:** `test_bod5_30_protokolu_bez_davky_nevytlaci_podani`

**Příprava:** Profil z [`_profil`](#symbol-747ba2f283af66b9) (ICR 10, ISF 2, cíl 6). Třicet úspěšných protokolů 1 až 30 dní zpět jen s cizí dávkou 2,0 U ([`_cizi`](#symbol-b12ffc223a466203)) a pět starších 40 až 44 dní zpět s vlastní dávkou 9,0 U ([`_vlastni`](#symbol-ffcc591cbff36871)), vše bez události jídla ([`_protokol_primo`](#symbol-11af77914683b95e)). Návrh z [`_navrh`](#symbol-ac4e2316bf41e8f3) pro 60 g.

**Požadovaný assert contract:** `midi_suggestion` není `None`, má `count` 5; `primary_source` je `midi` a `suggested_dose` 9,0 U.

**Meze:** Podle docstringu by bez opravy historie zmizela; test to nedokládá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-12c96c2a06241189"></a>
#### 8. Strop třiceti podání zůstává

**ID:** `SYMBOL-12c96c2a06241189` · **Funkce:** `311–318` · **Dekorátor:** ř. 310 · **Původní název:** `test_bod5_strop_30_podani_zustava`

**Příprava:** Profil z [`_profil`](#symbol-747ba2f283af66b9) (ICR 10, ISF 2, cíl 6). Třicet pět protokolů 1 až 35 dní zpět s vlastní dávkou 9,0 U. Návrh z [`_navrh`](#symbol-ac4e2316bf41e8f3) pro 60 g.

**Požadovaný assert contract:** `midi_suggestion.count` je 30.

**Meze:** Že jde o třicet nejnovějších, test nerozliší (dávky jsou stejné). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-e4ee799b3719cadf"></a>
#### 9. Ke smazanému jídlu protokol nevznikne

**ID:** `SYMBOL-e4ee799b3719cadf` · **Funkce:** `326–333` · **Dekorátor:** ř. 325 · **Původní název:** `test_bod8_smazane_jidlo_protokol_nezalozi`

**Příprava:** Událost jídla z [`_jidlo`](#symbol-2a0d90a4b9bf565b) den zpět s nastaveným `deleted_at`; volá `mps.build_protocol`.

**Požadovaný assert contract:** Přestavba vrátí `None` a událost nemá žádný protokol ([`_pocet`](#symbol-c5c0bf4d2bc7052b)).

**Meze:** Souběh se smazáním test nesimuluje; smazání proběhne před přestavbou. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

<a id="symbol-6d189b2e633f294c"></a>
#### 10. Přestavba zneplatní protokol smazaného jídla

**ID:** `SYMBOL-6d189b2e633f294c` · **Funkce:** `337–363` · **Dekorátor:** ř. 336 · **Původní název:** `test_bod8_prestavba_zneplatni_protokol_smazaneho_jidla`

**Příprava:** Událost z [`_jidlo`](#symbol-2a0d90a4b9bf565b) den zpět s protokolem z [`_protokol_primo`](#symbol-11af77914683b95e) (vlastní dávka 6,0 U, TIR 100 %); potom se události nastaví `deleted_at`. Dvakrát volá `prestav_okno` pro uživatele bez mezí okna.

**Požadovaný assert contract:** První volání vrátí `zneplatneno` 1; protokol znovu načtený z databáze existuje, má `meal_id` `None`, `success` `None`, `outcome_evaluated` True a `time_in_range_pct` `None`. Druhé volání vrátí `zneplatneno` 0.

**Meze:** Že protokol nevidí historie návrhu a statistiky katalogu, tvrdí docstring; test kontroluje jen sloupce protokolu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje uložení, vazby nebo izolaci záznamů, ne výpočet).

<a id="symbol-7a4bd08692bfe91d"></a>
#### 11. Duplicitní alias tvarohu se nemaže

**ID:** `SYMBOL-7a4bd08692bfe91d` · **Funkce:** `371–407` · **Dekorátor:** ř. 370 · **Původní název:** `test_bod6_tvaroh_duplicitni_alias_se_nemaze`

**Příprava:** Dvě položky katalogu se stejným názvem (cíl a zdroj); zdroj má aliasy `tvaroh` a `snídaně tvaroh`, cíl alias `tvaroh`. `skript.proved` v režimu `ostre` se zálohou do `tmp_path`, pak `skript._vypis` a druhý běh.

**Požadovaný assert contract:** `aliasy_duplicitni` obsahuje jen ID duplicitního aliasu zdroje; ten v databázi zůstal u zdroje. Normalizované aliasy cíle jsou `snidane tvaroh` a `tvaroh`. Výpis obsahuje `PŘESKOČENY`. Druhý běh vrátí `zmeneno` 0 a `zaloha` `None`.

**Meze:** Obsah zálohy test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výpis nebo zálohu jednorázového skriptu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v2b-opravy-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v2b_opravy_2026_09_25.py` · **Umístění:** `1–407` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V2b-OPRAVY, zdroj `V2b-REVIZE.md`, rozhodnutí K2-2 B, K5-3 a DK11; hvězdička značí případy, které podle záznamu `V2b-OPRAVY.md` (nečteno) na kódu před opravou spadly. Importuje `asyncio`, `uuid`, `datetime`, `pytest`, SQL konstrukce, `meal_protocol_service` jako `mps`, modely jídel, protokolů, uživatele a profilu a `bolus_calculator_service` jako `bcs`. Fixture modul nedefinuje; asynchronní případy mají značku `pytest.mark.asyncio`.

<a id="symbol-c4f0e965f574a421"></a>
#### `_ted`

**ID:** `SYMBOL-c4f0e965f574a421` · **Umístění:** `40–41` · **Role:** pomocná definice

Vrátí aktuální čas v UTC. Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 1, 2, 3, 4, 9, 10); dále helpery [`_duplicity_scenar`](#symbol-b64b193074230e27), [`_navrh`](#symbol-ac4e2316bf41e8f3), [`_protokol_primo`](#symbol-11af77914683b95e).

<a id="symbol-ffcc591cbff36871"></a>
#### `_vlastni`

**ID:** `SYMBOL-ffcc591cbff36871` · **Umístění:** `44–45` · **Role:** pomocná definice

Vstup: jednotky. Vrátí akci bolusu navázanou na toto jídlo (`linked_to` `this_meal`, posun 5 min). Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 2, 3, 4, 7, 8, 10); dále helper [`_duplicity_scenar`](#symbol-b64b193074230e27).

<a id="symbol-b12ffc223a466203"></a>
#### `_cizi`

**ID:** `SYMBOL-b12ffc223a466203` · **Umístění:** `48–49` · **Role:** pomocná definice

Vstup: jednotky. Vrátí akci bolusu nenavázanou na jídlo (`linked_to` `unlinked`, posun −60 min). Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 7).

<a id="symbol-747ba2f283af66b9"></a>
#### `_profil`

**ID:** `SYMBOL-747ba2f283af66b9` · **Umístění:** `52–55` · **Role:** pomocná definice

Vstupy: session, uživatel a ICR (výchozí 10,0). Uloží `UserProfile` s ICR, ručním ISF 2,0 a cílem po jídle 6,0 (podle docstringu je při CGM 6,0 korekce nulová). Podle výskytu jména ve zdroji ho používají 4 z 11 případů modulu (č. 3, 4, 7, 8).

<a id="symbol-2a0d90a4b9bf565b"></a>
#### `_jidlo`

**ID:** `SYMBOL-2a0d90a4b9bf565b` · **Umístění:** `58–66` · **Role:** pomocná definice

Vstupy: session, uživatel, položka katalogu a čas. Uloží `MealEvent` s jednou porcí, zdrojem `mobile` a náhodným klíčem a vrátí ji. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 2, 3, 4, 9, 10); dále helper [`_duplicity_scenar`](#symbol-b64b193074230e27).

<a id="symbol-11af77914683b95e"></a>
#### `_protokol_primo`

**ID:** `SYMBOL-11af77914683b95e` · **Umístění:** `69–79` · **Role:** pomocná definice

Vstupy: session, uživatel, položka, událost (může být `None`), seznam bolusů, počet dní zpět a další pole. Uloží `MealProtocol` s akcemi bolusů plus akcí jídla, `success` a `outcome_evaluated` (výchozí True), skupinou IOB `low` a `created_at` posunutým o dny zpět; vrátí ho. Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 2, 3, 4, 7, 8, 10); dále helper [`_duplicity_scenar`](#symbol-b64b193074230e27).

<a id="symbol-ac4e2316bf41e8f3"></a>
#### `_navrh`

**ID:** `SYMBOL-ac4e2316bf41e8f3` · **Umístění:** `82–91` · **Role:** pomocná definice

Vstupy: session, uživatel, položka a gramy. Zavolá skutečný `bcs.suggest_dose` s jednou porcí, CGM 6,0 (čerstvé, 2 min staré), IOB 0, stabilním trendem a jednotkou `porce`; vrátí výsledek. Podle výskytu jména ve zdroji ho používají 4 z 11 případů modulu (č. 3, 4, 7, 8).

<a id="symbol-c5c0bf4d2bc7052b"></a>
#### `_pocet`

**ID:** `SYMBOL-c5c0bf4d2bc7052b` · **Umístění:** `94–97` · **Role:** pomocná definice

Vstupy: session a událost jídla. Vrátí počet protokolů této události jako celé číslo. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 1, 2, 5, 6, 9).

<a id="symbol-1b2077dd9ff2e280"></a>
#### `test_bod1_soubeh_dvou_prestaveb_zalozi_jeden_protokol._pomalu` (vnořená funkce)

**ID:** `SYMBOL-1b2077dd9ff2e280` · **Umístění:** `117–119` · **Role:** pomocná definice · **Vlastník:** [případ 4.1 `test_bod1_soubeh_dvou_prestaveb_zalozi_jeden_protokol`](#symbol-60a85d86fb5b9a37)

Náhrada výpočtu IOB před jídlem: počká 0,3 s a vrátí výsledek původní funkce. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 121.

<a id="symbol-93eb6935b6c4f7db"></a>
#### `test_bod1_soubeh_dvou_prestaveb_zalozi_jeden_protokol._prestav` (vnořená funkce)

**ID:** `SYMBOL-93eb6935b6c4f7db` · **Umístění:** `142–144` · **Role:** pomocná definice · **Vlastník:** [případ 4.1 `test_bod1_soubeh_dvou_prestaveb_zalozi_jeden_protokol`](#symbol-60a85d86fb5b9a37)

Otevře vlastní session z testovací továrny a vrátí výsledek `mps.build_protocol` pro uloženou událost. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 147.

<a id="symbol-b64b193074230e27"></a>
#### `_duplicity_scenar`

**ID:** `SYMBOL-b64b193074230e27` · **Umístění:** `214–222` · **Role:** pomocná definice

Vstupy: session, uživatel a položka. Založí událost jídla dva dny zpět ([`_jidlo`](#symbol-2a0d90a4b9bf565b)), starší protokol 6,0 U a novější 4,0 U ([`_protokol_primo`](#symbol-11af77914683b95e), [`_vlastni`](#symbol-ffcc591cbff36871)) a návrh dávky 6,0 U ukazující na starší protokol; vrátí událost, oba protokoly a návrh. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 5, 6).

## Modul 5: `test_v2b_z_koordinace_2026_09_25.py`

**Zdroj:** `backend/tests/test_v2b_z_koordinace_2026_09_25.py`

Serverový modul V2b-Z hlídá podle docstringu šest technických propojení po V2b-A1, V2b-A2 a V2b-B; pravidla historie jídla ani výpočet dávky se podle něj nemění: (1) zámek č. 12 týdenní přestavby historie a jeho použití ve smyčce úlohy, (2) `POST /api/v1/bolus-calculator/reevaluate-protocols` přes jednotný modul přestavby (pravidla C03), (3) `backfill_protocols` jako delegace na modul přestavby, (4) přestavba historie po přepočtu IOB timeline bez shození při chybě (Q13 A), (5) příznaky katalogu v `GET /api/v1/foods/{id}` a (6) stabilní řazení a posun fronty v `evaluate_pending_outcomes`. Případy volají `meal_protocol_service` (`mps`), `recalc_invalidation`, úlohu `meal_protocol_rebuild_monitor` a API přímo. Produkční kód se zde nečetl. Automatická fixture [`_cisty_posun`](#symbol-119a28f17e083f33) mezi případy nuluje posun fronty. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy mají značku `pytest.mark.asyncio`; první případ je synchronní.

### Dohledatelné test cases

<a id="symbol-f5fd25e0745f23ba"></a>
#### 1. Zámek týdenní přestavby má číslo 12 a čísla jsou jedinečná

**ID:** `SYMBOL-f5fd25e0745f23ba` · **Funkce:** `124–130` · **Původní název:** `test_zamek_tydenni_prestavby_ma_cislo_12_a_je_jedinecny`

**Příprava:** Importuje `TASK_MEAL_PROTOCOL_REBUILD` z `tasks.task_registry` a `SCHEDULER_LOCK_IDS` z `utils.db_locks`.

**Požadovaný assert contract:** Zámek úlohy má číslo 12 a hodnoty slovníku zámků jsou navzájem různé.

**Meze:** Že je 12 „další volné“ číslo, test nekontroluje. Vazba: bez CALC karty (případ kontroluje strukturu kódu, migraci, zámek nebo konfiguraci, ne výpočet).

<a id="symbol-79f39db7c4461eb9"></a>
#### 2. Smyčka týdenní přestavby si bere zámek

**ID:** `SYMBOL-79f39db7c4461eb9` · **Funkce:** `134–163` · **Dekorátor:** ř. 133 · **Původní název:** `test_smycka_tydenni_prestavby_bere_zamek`

**Příprava:** Přes `monkeypatch` nahradí `scheduler_lock` vnořeným správcem kontextu [`test_smycka_tydenni_prestavby_bere_zamek._zamek`](#symbol-1a4a454a89f9d91e), `jeden_tik` funkcí [`test_smycka_tydenni_prestavby_bere_zamek._tik`](#symbol-5a3b6ded0883d596), `scheduler_sleep` funkcí [`test_smycka_tydenni_prestavby_bere_zamek._spi`](#symbol-93a6e92de9f4752d) a `scheduler_stopping` lambdou, která postupně vrátí False a True. Spustí `schedule_meal_protocol_rebuild_monitor`.

**Požadovaný assert contract:** Zámek byl vzat jednou se jménem `mon.TASK_NAME` a tik proběhl právě jednou.

**Meze:** Že se zámek bere před tikem, test z pořadí nekontroluje; ověřuje jen jména a počty. Vazba: bez CALC karty (případ kontroluje strukturu kódu, migraci, zámek nebo konfiguraci, ne výpočet).

<a id="symbol-3169dc82e3f84ef8"></a>
#### 3. Přehodnocení `reset_all` vyhodnotí podle C03

**ID:** `SYMBOL-3169dc82e3f84ef8` · **Funkce:** `197–213` · **Dekorátor:** ř. 196 · **Původní název:** `test_reevaluate_reset_all_vyhodnoti_podle_c03`

**Příprava:** Protokol z [`_stary_uspech_z_20_minut`](#symbol-58f4d8d18b4b1e84) (jen 20 minut CGM, staré vyhodnocení „úspěch“ s TIR 100 %). `POST /api/v1/bolus-calculator/reevaluate-protocols` s `reset_all=true`.

**Požadovaný assert contract:** Stav 200; protokol z [`_protokol`](#symbol-e59dcf2f88e37207) má `outcome_evaluated` True, `success` `None` a `time_in_range_pct` `None`; odpověď obsahuje klíče `reset`, `recalculated`, `reevaluated` a `mode` a `mode` je `smart_all`.

**Meze:** Mez pokrytí C03 (70 % okna, díra do 30 min) uvádí docstring helperu; test pokrývá jen 20 minut dat. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-f43ad173018cf53d"></a>
#### 4. S plnou křivkou zůstane úspěch

**ID:** `SYMBOL-f43ad173018cf53d` · **Funkce:** `217–235` · **Dekorátor:** ř. 216 · **Původní název:** `test_reevaluate_reset_all_plna_krivka_zustane_uspech`

**Příprava:** Oběd tři dny zpět ([`_obed`](#symbol-619fab499b96e01b), [`_jidlo`](#symbol-43644c60657e7e13)), k němu dávka 5,0 U ([`_davka`](#symbol-a80097353383a470)) a protokol přes `mps.build_protocol` (načtený [`_protokol`](#symbol-e59dcf2f88e37207)); CGM 6,5 po pěti minutách 0 až 240 minut ([`_cgm`](#symbol-6e2c7b76d541b603)); protokol označen jako vyhodnocený neúspěch. Přehodnocení s `reset_all=true`.

**Požadovaný assert contract:** Stav 200; protokol má `outcome_evaluated` True a `success` True.

**Meze:** Ostatní metriky protokolu test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-7ec0a92a1b7c54db"></a>
#### 5. Výsledek „nelze posoudit“ se nevrací do fronty

**ID:** `SYMBOL-7ec0a92a1b7c54db` · **Funkce:** `239–273` · **Dekorátor:** ř. 238 · **Původní název:** `test_reevaluate_nelze_posoudit_nevraci_do_fronty`

**Příprava:** Oběd tři dny zpět ([`_obed`](#symbol-619fab499b96e01b), [`_jidlo`](#symbol-43644c60657e7e13)), k němu dávka 5,0 U ([`_davka`](#symbol-a80097353383a470)) a protokol přes `mps.build_protocol` (načtený [`_protokol`](#symbol-e59dcf2f88e37207)); protokol označen jako vyhodnocený se `success` `None`, bez CGM. `mps.evaluate_pending_outcomes` obalí špion [`test_reevaluate_nelze_posoudit_nevraci_do_fronty._spion`](#symbol-e2da318ceec123bc), který před voláním originálu zapíše počet nevyhodnocených protokolů. Přehodnocení bez parametrů.

**Požadovaný assert contract:** Stav 200; špion byl volán jednou a viděl 0 čekajících; `reset` v odpovědi je 0; protokol má `outcome_evaluated` True a `success` `None`.

**Meze:** Výchozí režim `reset_null` uvádí docstring; test parametr neposílá a jméno režimu nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-3e034abf6a3c52c6"></a>
#### 6. Po dorazení dat se „nelze posoudit“ vyhodnotí

**ID:** `SYMBOL-3e034abf6a3c52c6` · **Funkce:** `277–295` · **Dekorátor:** ř. 276 · **Původní název:** `test_reevaluate_nelze_posoudit_s_dorazenymi_daty_se_vyhodnoti`

**Příprava:** Oběd tři dny zpět ([`_obed`](#symbol-619fab499b96e01b), [`_jidlo`](#symbol-43644c60657e7e13)), k němu dávka 5,0 U ([`_davka`](#symbol-a80097353383a470)) a protokol přes `mps.build_protocol` (načtený [`_protokol`](#symbol-e59dcf2f88e37207)); protokol označen jako vyhodnocený se `success` `None`, potom doplněna plná křivka CGM ([`_cgm`](#symbol-6e2c7b76d541b603)). Přehodnocení bez parametrů.

**Požadovaný assert contract:** Stav 200; protokol má `outcome_evaluated` True a `success` True.

**Meze:** Původ dat (Libre historie) je jen v docstringu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-6f0fec8ce90f9bab"></a>
#### 7. `backfill_protocols` jde přes modul přestavby

**ID:** `SYMBOL-6f0fec8ce90f9bab` · **Funkce:** `303–324` · **Dekorátor:** ř. 302 · **Původní název:** `test_backfill_protocols_jde_pres_prestavbu`

**Příprava:** Oběd pět dní zpět ([`_obed`](#symbol-619fab499b96e01b), [`_jidlo`](#symbol-43644c60657e7e13)) s protokolem z `build_protocol` ([`_protokol`](#symbol-e59dcf2f88e37207)) označeným jako vyhodnocený neúspěch; pak dávka 6,0 U navázaná na jídlo o 10 min později ([`_davka`](#symbol-a80097353383a470)) a plná křivka ([`_cgm`](#symbol-6e2c7b76d541b603)). Volá `mps.backfill_protocols` za 30 dní.

**Požadovaný assert contract:** Výsledek má `status` `completed`, `protocols_created` aspoň 1 a klíč `errors`; protokol má mezi bolusy navázanými na jídlo jen 6,0 U a `outcome_evaluated` i `success` True.

**Meze:** Obsah `errors` test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-4f8fabd86d2838a0"></a>
#### 8. Po přepočtu IOB při uložení dávky se historie přestaví

**ID:** `SYMBOL-4f8fabd86d2838a0` · **Funkce:** `370–401` · **Dekorátor:** ř. 369 · **Původní název:** `test_po_prepoctu_iob_se_historie_prestavi_ulozeni_davky`

**Příprava:** Scénář [`_scenar_predstrik`](#symbol-5fcf29cb73dbbed9) (oběd, nepřiřazená dávka 3,0 U o 30 min dříve, bod timeline v čase oběda s IOB 0,0, protokol oběda s `iob_before` 0,0 a druhé jídlo o hodinu později bez protokolu). [`_podvrhni_prepocet`](#symbol-b0d853c7e942eac9) nahradí přepočet IOB (bod timeline nově 2,5) a továrnu session. `asyncio` v `recalc_invalidation` nahradí jmenný prostor, jehož `create_task` je vnořená funkce [`test_po_prepoctu_iob_se_historie_prestavi_ulozeni_davky._create_task`](#symbol-1e35351b516128a4) (úlohu jen uloží). Volá `schedule_iob_recalc_after_dose_save` s časem dávky a uloženou úlohu dočká.

**Požadovaný assert contract:** Vznikla jedna úloha; pořadí kroků je jen `iob`; protokol oběda ([`_protokol`](#symbol-e59dcf2f88e37207)) má `iob_before` 2,5 U a `iob_cluster_bucket` `high`; druhé jídlo protokol nemá.

**Meze:** Úloha se spouští ručně, bez plánovače; čekání na pozadí test nesimuluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-8c8a11d9773a2b05"></a>
#### 9. Po přepočtu IOB při opravě dávky se historie přestaví

**ID:** `SYMBOL-8c8a11d9773a2b05` · **Funkce:** `405–426` · **Dekorátor:** ř. 404 · **Původní název:** `test_po_prepoctu_iob_se_historie_prestavi_oprava_davky`

**Příprava:** Scénář [`_scenar_predstrik`](#symbol-5fcf29cb73dbbed9) (oběd, nepřiřazená dávka 3,0 U o 30 min dříve, bod timeline v čase oběda s IOB 0,0, protokol oběda s `iob_before` 0,0 a druhé jídlo o hodinu později bez protokolu); [`_podvrhni_prepocet`](#symbol-b0d853c7e942eac9) jako výše; `_recalc_meals` a `_recalc_isf` nahradí vnořené funkce [`test_po_prepoctu_iob_se_historie_prestavi_oprava_davky._jidla`](#symbol-d50875cc2182b358) a [`test_po_prepoctu_iob_se_historie_prestavi_oprava_davky._isf`](#symbol-c04b82ff2aeb2927), které jen zapíší krok. Volá `invalidate_after_dose_mutation` s přepočtem IOB.

**Požadovaný assert contract:** Pořadí kroků je `iob`, `jidla`, `isf` a protokol oběda má `iob_before` 2,5 U.

**Meze:** Přepočty jídel a ISF jsou nahrazené; test nedokládá jejich obsah. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-3fd808642d516d91"></a>
#### 10. Chyba přestavby po přepočtu IOB nic neshodí

**ID:** `SYMBOL-3fd808642d516d91` · **Funkce:** `430–460` · **Dekorátor:** ř. 429 · **Původní název:** `test_chyba_prestavby_po_iob_nic_neshodi`

**Příprava:** Přepočet IOB nahradí [`test_chyba_prestavby_po_iob_nic_neshodi._prepocet`](#symbol-f267f03b285b3cf7) (vrátí True), továrnu session instance [`test_chyba_prestavby_po_iob_nic_neshodi._Rozbita`](#symbol-cecd5f6166bbbc16) (při volání vyhodí `RuntimeError`), přepočty jídel a ISF vnořené funkce [`test_chyba_prestavby_po_iob_nic_neshodi._jidla`](#symbol-7bb936a08149795e) a [`test_chyba_prestavby_po_iob_nic_neshodi._isf`](#symbol-f00bb2f1711ecfca). Čas o hodinu zpět ([`_ted`](#symbol-42a7b2209f6964bf)).

**Požadovaný assert contract:** Pokud modul má `_prepocet_po_ulozeni_davek`, vrátí pro čas dávky `done`. Následné `invalidate_after_dose_mutation` doběhne a kroky jsou `jidla` a `isf`.

**Meze:** Kontrola stavu `done` je podmíněná existencí funkce; bez ní se přeskočí. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje plánování, pořadí kroků nebo odolnost proti chybě, ne výpočet).

<a id="symbol-8c7062e1afd2db1b"></a>
#### 11. `GET /foods/{id}` nese příznaky katalogu

**ID:** `SYMBOL-8c7062e1afd2db1b` · **Funkce:** `468–481` · **Dekorátor:** ř. 467 · **Původní název:** `test_food_by_id_nese_priznaky_katalogu`

**Příprava:** Uloží `PublicFood` (zdroj `usda`, 28,0 g sacharidů na 100 g, čerstvě stažené) a zavolá `GET /api/v1/foods/{id}`.

**Požadovaný assert contract:** Stav 200; `carbs_per_100g` 28,0, `carbs_include_fiber` True, `carbs_note` neprázdné a `needs_refresh` False.

**Meze:** Shodu s výstupem hledání a skenu (docstring) test nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje text, příznak nebo tvar odpovědi, ne výpočet).

<a id="symbol-a351f8d854b89cfd"></a>
#### 12. Fronta vyhodnocení neopakuje stále stejnou dvacítku

**ID:** `SYMBOL-a351f8d854b89cfd` · **Funkce:** `489–518` · **Dekorátor:** ř. 488 · **Původní název:** `test_evaluate_pending_neopakuje_stejnou_dvacitku`

**Příprava:** Dvacet jídel s protokolem bez CGM od 16 h zpět po 20 minutách a dvě jídla 6 a 5 h zpět s plnou křivkou (vše [`_jidlo`](#symbol-43644c60657e7e13), `build_protocol`, [`_cgm`](#symbol-6e2c7b76d541b603)). Dvakrát `mps.evaluate_pending_outcomes`.

**Požadovaný assert contract:** Oba protokoly s daty mají `outcome_evaluated` i `success` True; dvacet protokolů bez dat má `outcome_evaluated` False.

**Meze:** Docstring uvádí čekající protokoly „10–16 h“; podle kódu je nejmladší z nich asi 9 h 40 min starý (16 h minus 19 × 20 min). Kolik protokolů zpracuje jedno volání, test výslovně nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-3864cde192ec299b"></a>
#### 13. Fronta vyhodnocení bere nejstarší první

**ID:** `SYMBOL-3864cde192ec299b` · **Funkce:** `522–540` · **Dekorátor:** ř. 521 · **Původní název:** `test_evaluate_pending_nejstarsi_prvni`

**Příprava:** Dvacet jídel s protokolem bez CGM od 10 h zpět po 10 minutách a jedno starší jídlo tři dny zpět s plnou křivkou ([`_obed`](#symbol-619fab499b96e01b), [`_jidlo`](#symbol-43644c60657e7e13), [`_cgm`](#symbol-6e2c7b76d541b603)). Jedno volání `evaluate_pending_outcomes`.

**Požadovaný assert contract:** Protokol staršího jídla má `outcome_evaluated` i `success` True.

**Meze:** Stav dvaceti novějších protokolů test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v2b-z-koordinace-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v2b_z_koordinace_2026_09_25.py` · **Umístění:** `1–540` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V2b-Z, šest propojení po V2b-A1, V2b-A2 a V2b-B; hvězdička značí případy, které podle záznamu `V2b-Z.md` (nečteno) na kódu před úpravou spadly. Importuje `asyncio`, `types`, `uuid`, `asynccontextmanager`, `datetime`, `pytest`, SQL konstrukce, `meal_protocol_service` jako `mps` a modely glykémie, dávky, timeline IOB, události, protokolu a veřejné potraviny. Konstanta `URL_PREHODNOTIT` nemá vlastní identitu. Automatická fixture `_cisty_posun`; asynchronní případy mají značku `pytest.mark.asyncio`.

<a id="symbol-42a7b2209f6964bf"></a>
#### `_ted`

**ID:** `SYMBOL-42a7b2209f6964bf` · **Umístění:** `47–48` · **Role:** pomocná definice

Vrátí aktuální čas v UTC. Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 10, 11, 12, 13); dále helper [`_obed`](#symbol-619fab499b96e01b).

<a id="symbol-619fab499b96e01b"></a>
#### `_obed`

**ID:** `SYMBOL-619fab499b96e01b` · **Umístění:** `51–53` · **Role:** pomocná definice

Vstup: počet dní zpět (výchozí 2). Vrátí čas o tolik dní zpět s hodinou 12:00:00 v UTC. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 4, 5, 6, 7, 13); dále helpery [`_scenar_predstrik`](#symbol-5fcf29cb73dbbed9), [`_stary_uspech_z_20_minut`](#symbol-58f4d8d18b4b1e84).

<a id="symbol-43644c60657e7e13"></a>
#### `_jidlo`

**ID:** `SYMBOL-43644c60657e7e13` · **Umístění:** `56–64` · **Role:** pomocná definice

Vstupy: session, uživatel, položka a čas. Uloží `MealEvent` s jednou porcí a zdrojem `mobile`; vrátí ji. Podle výskytu jména ve zdroji ho používá 6 z 13 případů modulu (č. 4, 5, 6, 7, 12, 13); dále helpery [`_scenar_predstrik`](#symbol-5fcf29cb73dbbed9), [`_stary_uspech_z_20_minut`](#symbol-58f4d8d18b4b1e84).

<a id="symbol-a80097353383a470"></a>
#### `_davka`

**ID:** `SYMBOL-a80097353383a470` · **Umístění:** `67–75` · **Role:** pomocná definice

Vstupy: session, uživatel, množství, čas a volitelná událost jídla. Uloží `InsulinDose` rychlého inzulinu ze zdroje `novopen6` s náhodným klíčem; vrátí ji. Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 4, 5, 6, 7); dále helpery [`_scenar_predstrik`](#symbol-5fcf29cb73dbbed9), [`_stary_uspech_z_20_minut`](#symbol-58f4d8d18b4b1e84).

<a id="symbol-6e2c7b76d541b603"></a>
#### `_cgm`

**ID:** `SYMBOL-6e2c7b76d541b603` · **Umístění:** `78–83` · **Role:** pomocná definice

Vstupy: session, uživatel, začátek, od a do (minuty, výchozí 0 a 240) a hodnota (výchozí 6,5). Přidá `GlucoseReading` po pěti minutách včetně konce se zdrojem `dexcom_g7`; neprovádí `flush`. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 4, 6, 7, 12, 13); dále helper [`_stary_uspech_z_20_minut`](#symbol-58f4d8d18b4b1e84).

<a id="symbol-e59dcf2f88e37207"></a>
#### `_protokol`

**ID:** `SYMBOL-e59dcf2f88e37207` · **Umístění:** `86–90` · **Role:** pomocná definice

Vstupy: session a událost. Vrátí první protokol události znovu načtený z databáze (`populate_existing`), nebo `None`. Podle výskytu jména ve zdroji ho používá 9 z 13 případů modulu (č. 3, 4, 5, 6, 7, 8, 9, 12, 13); dále helpery [`_scenar_predstrik`](#symbol-5fcf29cb73dbbed9), [`_stary_uspech_z_20_minut`](#symbol-58f4d8d18b4b1e84).

<a id="symbol-f7f2846f855c3e0f"></a>
#### `_Tovarna`

**ID:** `SYMBOL-f7f2846f855c3e0f` · **Umístění:** `93–106` · **Role:** pomocná definice

Náhrada `AsyncSessionLocal` (podle docstringu): zavolání vrátí sebe a jako asynchronní správce kontextu vydá testovací session, kterou nezavírá. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používá ho helper [`_podvrhni_prepocet`](#symbol-b0d853c7e942eac9).

<a id="symbol-2c2c2ad5927d3c72"></a>
#### `_Tovarna.__init__` (metoda)

**ID:** `SYMBOL-2c2c2ad5927d3c72` · **Umístění:** `96–97` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-f7f2846f855c3e0f)

Uloží testovací session.

<a id="symbol-c4cff97f45b1d8a7"></a>
#### `_Tovarna.__call__` (metoda)

**ID:** `SYMBOL-c4cff97f45b1d8a7` · **Umístění:** `99–100` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-f7f2846f855c3e0f)

Vrátí sebe (napodobí volání továrny).

<a id="symbol-cdd754abb1c9676f"></a>
#### `_Tovarna.__aenter__` (metoda)

**ID:** `SYMBOL-cdd754abb1c9676f` · **Umístění:** `102–103` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-f7f2846f855c3e0f)

Vrátí uloženou session.

<a id="symbol-db314d572b70cbc6"></a>
#### `_Tovarna.__aexit__` (metoda)

**ID:** `SYMBOL-db314d572b70cbc6` · **Umístění:** `105–106` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-f7f2846f855c3e0f)

Vrátí False; výjimku nepotlačí a session nezavře.

<a id="symbol-119a28f17e083f33"></a>
#### `_cisty_posun`

**ID:** `SYMBOL-119a28f17e083f33` · **Umístění:** `110–117` · **Role:** pomocná definice

Automatická fixture (`autouse=True`): pokud `mps` má `_posun_cekajicich`, vyprázdní ho před případem i po něm. Jménem ji žádný případ nežádá.

<a id="symbol-1a4a454a89f9d91e"></a>
#### `test_smycka_tydenni_prestavby_bere_zamek._zamek` (vnořená funkce)

**ID:** `SYMBOL-1a4a454a89f9d91e` · **Umístění:** `144–146` · **Role:** pomocná definice · **Vlastník:** [případ 5.2 `test_smycka_tydenni_prestavby_bere_zamek`](#symbol-79f39db7c4461eb9)

Asynchronní správce kontextu (dekorátor `asynccontextmanager`): zapíše jméno zámku a vydá True. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 156.

<a id="symbol-5a3b6ded0883d596"></a>
#### `test_smycka_tydenni_prestavby_bere_zamek._tik` (vnořená funkce)

**ID:** `SYMBOL-5a3b6ded0883d596` · **Umístění:** `148–150` · **Role:** pomocná definice · **Vlastník:** [případ 5.2 `test_smycka_tydenni_prestavby_bere_zamek`](#symbol-79f39db7c4461eb9)

Náhrada `jeden_tik`: zapíše tik a vrátí 0. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 157.

<a id="symbol-93a6e92de9f4752d"></a>
#### `test_smycka_tydenni_prestavby_bere_zamek._spi` (vnořená funkce)

**ID:** `SYMBOL-93a6e92de9f4752d` · **Umístění:** `152–153` · **Role:** pomocná definice · **Vlastník:** [případ 5.2 `test_smycka_tydenni_prestavby_bere_zamek`](#symbol-79f39db7c4461eb9)

Náhrada `scheduler_sleep`: nic nedělá a vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 158.

<a id="symbol-58f4d8d18b4b1e84"></a>
#### `_stary_uspech_z_20_minut`

**ID:** `SYMBOL-58f4d8d18b4b1e84` · **Umístění:** `173–193` · **Role:** pomocná definice

Vstupy: session, uživatel a položka. Podle docstringu protokol vyhodnocený starými pravidly: jídlo tři dny zpět v 19:00 ([`_obed`](#symbol-619fab499b96e01b), [`_jidlo`](#symbol-43644c60657e7e13)), dávka 5,0 U ([`_davka`](#symbol-a80097353383a470)), protokol z `build_protocol`, CGM 6,2 jen 0 až 20 minut ([`_cgm`](#symbol-6e2c7b76d541b603)); protokol ([`_protokol`](#symbol-e59dcf2f88e37207)) se ručně označí jako vyhodnocený úspěch se skóre 95, vrcholem a minimem 6,2, TIR 100 % a bez epizod. Vrátí událost. Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 3).

<a id="symbol-e2da318ceec123bc"></a>
#### `test_reevaluate_nelze_posoudit_nevraci_do_fronty._spion` (vnořená funkce)

**ID:** `SYMBOL-e2da318ceec123bc` · **Umístění:** `257–264` · **Role:** pomocná definice · **Vlastník:** [případ 5.5 `test_reevaluate_nelze_posoudit_nevraci_do_fronty`](#symbol-7ec0a92a1b7c54db)

Obal `evaluate_pending_outcomes`: zapíše počet protokolů uživatele s `outcome_evaluated` False a vrátí výsledek původní funkce. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 266.

<a id="symbol-5fcf29cb73dbbed9"></a>
#### `_scenar_predstrik`

**ID:** `SYMBOL-5fcf29cb73dbbed9` · **Umístění:** `331–352` · **Role:** pomocná definice

Vstupy: session, uživatel a položka. Oběd dva dny zpět ([`_obed`](#symbol-619fab499b96e01b), [`_jidlo`](#symbol-43644c60657e7e13)), nepřiřazená dávka 3,0 U o 30 minut dříve ([`_davka`](#symbol-a80097353383a470)), bod `IOBTimeline` v čase oběda s IOB 0,0, protokol přes `build_protocol` s ověřeným `iob_before` 0,0 ([`_protokol`](#symbol-e59dcf2f88e37207)) a druhé jídlo o hodinu později. Docstring vysvětluje změnu V2c-Z (O54 b): dávka je cizí, aby přepočet IOB měl na protokol vliv. Vrátí obě události, čas dávky a bod timeline. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 8, 9).

<a id="symbol-b0d853c7e942eac9"></a>
#### `_podvrhni_prepocet`

**ID:** `SYMBOL-b0d853c7e942eac9` · **Umístění:** `355–366` · **Role:** pomocná definice

Vstupy: `monkeypatch`, session, bod timeline a seznam pořadí. Nahradí `_execute_iob_job` vnořenou funkcí `_prepocet` a `database.AsyncSessionLocal` instancí [`_Tovarna`](#symbol-f7f2846f855c3e0f). Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 8, 9).

<a id="symbol-aaf04b5253db7e3c"></a>
#### `_podvrhni_prepocet._prepocet` (vnořená funkce)

**ID:** `SYMBOL-aaf04b5253db7e3c` · **Umístění:** `359–363` · **Role:** pomocná definice · **Vlastník:** [`_podvrhni_prepocet`](#symbol-b0d853c7e942eac9)

Náhrada přepočtu IOB: zapíše krok `iob`, nastaví bodu timeline IOB 2,5, provede `flush` a vrátí True. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_podvrhni_prepocet`) na ř. 365.

<a id="symbol-1e35351b516128a4"></a>
#### `test_po_prepoctu_iob_se_historie_prestavi_ulozeni_davky._create_task` (vnořená funkce)

**ID:** `SYMBOL-1e35351b516128a4` · **Umístění:** `385–387` · **Role:** pomocná definice · **Vlastník:** [případ 5.8 `test_po_prepoctu_iob_se_historie_prestavi_ulozeni_davky`](#symbol-4f8fabd86d2838a0)

Náhrada `asyncio.create_task`: korutinu uloží do seznamu `ulohy` a vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 8) na ř. 390.

<a id="symbol-d50875cc2182b358"></a>
#### `test_po_prepoctu_iob_se_historie_prestavi_oprava_davky._jidla` (vnořená funkce)

**ID:** `SYMBOL-d50875cc2182b358` · **Umístění:** `415–416` · **Role:** pomocná definice · **Vlastník:** [případ 5.9 `test_po_prepoctu_iob_se_historie_prestavi_oprava_davky`](#symbol-8c8a11d9773a2b05)

Náhrada `_recalc_meals`: zapíše krok `jidla`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 9) na ř. 421.

<a id="symbol-c04b82ff2aeb2927"></a>
#### `test_po_prepoctu_iob_se_historie_prestavi_oprava_davky._isf` (vnořená funkce)

**ID:** `SYMBOL-c04b82ff2aeb2927` · **Umístění:** `418–419` · **Role:** pomocná definice · **Vlastník:** [případ 5.9 `test_po_prepoctu_iob_se_historie_prestavi_oprava_davky`](#symbol-8c8a11d9773a2b05)

Náhrada `_recalc_isf`: zapíše krok `isf`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 9) na ř. 422.

<a id="symbol-f267f03b285b3cf7"></a>
#### `test_chyba_prestavby_po_iob_nic_neshodi._prepocet` (vnořená funkce)

**ID:** `SYMBOL-f267f03b285b3cf7` · **Umístění:** `435–436` · **Role:** pomocná definice · **Vlastník:** [případ 5.10 `test_chyba_prestavby_po_iob_nic_neshodi`](#symbol-3fd808642d516d91)

Náhrada přepočtu IOB: vrátí True. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 450.

<a id="symbol-cecd5f6166bbbc16"></a>
#### `test_chyba_prestavby_po_iob_nic_neshodi._Rozbita` (vnořená třída)

**ID:** `SYMBOL-cecd5f6166bbbc16` · **Umístění:** `438–440` · **Role:** pomocná definice · **Vlastník:** [případ 5.10 `test_chyba_prestavby_po_iob_nic_neshodi`](#symbol-3fd808642d516d91)

Rozbitá továrna session: zavolání instance vyhodí `RuntimeError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 451.

<a id="symbol-647806ebc4d3f9f4"></a>
#### `test_chyba_prestavby_po_iob_nic_neshodi._Rozbita.__call__` (metoda)

**ID:** `SYMBOL-647806ebc4d3f9f4` · **Umístění:** `439–440` · **Role:** pomocná definice · **Vlastník:** [`test_chyba_prestavby_po_iob_nic_neshodi._Rozbita`](#symbol-cecd5f6166bbbc16)

Vyhodí `RuntimeError` se zprávou o nedostupné databázi.

<a id="symbol-7bb936a08149795e"></a>
#### `test_chyba_prestavby_po_iob_nic_neshodi._jidla` (vnořená funkce)

**ID:** `SYMBOL-7bb936a08149795e` · **Umístění:** `444–445` · **Role:** pomocná definice · **Vlastník:** [případ 5.10 `test_chyba_prestavby_po_iob_nic_neshodi`](#symbol-3fd808642d516d91)

Náhrada `_recalc_meals`: zapíše krok `jidla`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 452.

<a id="symbol-f00bb2f1711ecfca"></a>
#### `test_chyba_prestavby_po_iob_nic_neshodi._isf` (vnořená funkce)

**ID:** `SYMBOL-f00bb2f1711ecfca` · **Umístění:** `447–448` · **Role:** pomocná definice · **Vlastník:** [případ 5.10 `test_chyba_prestavby_po_iob_nic_neshodi`](#symbol-3fd808642d516d91)

Náhrada `_recalc_isf`: zapíše krok `isf`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 453.

## Modul 6: `test_v2c_opravy_2026_09_26.py`

**Zdroj:** `backend/tests/test_v2c_opravy_2026_09_26.py`

Serverový modul V2c-OPRAVY provádí podle docstringu rozhodnutí majitele z 26. 9. 2026: noční blok ISF se porovnává podle znaménka korekce (nad cílem větší ISF, pod cílem menší, v noci tedy dávka nikdy vyšší než s další úrovní; K4-1 B, V2c-REVIZE L1), záchranné sacharidy méně než 3 h před korekcí ji vyřadí (O70 b), návrat od minima o více než 2 mmol/l ji vyřadí (O71 c), druhý senzor se vezme celý, pokryje-li sám 80 % okna (O73 b), samotný strop G2 má text o stropu aktivního inzulinu (O80 b) a chyba SQL v pomocných dotazech nesmí shodit přepočet ISF (L4). Případy volají `bcs.vyber_isf`, `bcs._apply_shared_guardrails`, `bcs._build_dose_limited` a `isf_service.calculate_isf_from_corrections`. Produkční kód se zde nečetl. Návrh dávky staví helpery [`_profil`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-c3b2cc21993f7389) (zde `_profil_navrh`), [`_korekce`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-263b21683a6dec7f), [`_navrh`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-21b20936acf8cd6f) a [`_iob`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-9f392291cbe7fe89) z `tests.test_isf_vyber_blok_2026_09_2x`; korekce ISF staví [`_profil`](davka-korekce-isf-historie-a-zaznamy.md#symbol-bd4d7101a043336e) (zde `_profil_tz`), [`_mistni`](davka-korekce-isf-historie-a-zaznamy.md#symbol-0f5e07571c9c101f), [`_zmraz`](davka-korekce-isf-historie-a-zaznamy.md#symbol-a8dfa51eb1e22f9d), [`_davka`](davka-korekce-isf-historie-a-zaznamy.md#symbol-370b564bbd19ecf1), [`_cgm`](davka-korekce-isf-historie-a-zaznamy.md#symbol-c232b3842fbce670), [`_jidlo`](davka-korekce-isf-historie-a-zaznamy.md#symbol-097360d29bbb2efc) a [`_pokles_3h`](davka-korekce-isf-historie-a-zaznamy.md#symbol-9cd4edfad1a1c36c) z `tests.test_isf_ciste_korekce_2026_09_2x`; odhad ISF [`_odhad_isf`](davka-bolus-golden.md#symbol-8b6b2294a686ce31) z `tests.test_bolus_golden`. Konstanta `_TR` (překladač `cs`) se v modulu nikde nepoužije. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Tři první asynchronní případy nemají značku `pytest.mark.asyncio` (`asyncio_mode = auto` v `backend/pytest.ini`), ostatní asynchronní případy ji mají. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-f11454d69610df3e"></a>
#### 1. Noc pod cílem: korekce −0,8 U místo −0,4 U

**ID:** `SYMBOL-f11454d69610df3e` · **Funkce:** `60–71` · **Původní název:** `test_noc_pod_cilem_4_8_noc_3_0_den_1_5_korekce_minus_0_8`

**Příprava:** IOB 0 přes [`_iob`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-9f392291cbe7fe89) (náhrada `_compute_server_iob`), profil [`_profil`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-c3b2cc21993f7389) s blokem `noc`, pět nočních korekcí a deset večerních přes [`_korekce`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-263b21683a6dec7f) (noc ISF 3,0, večer 1,5); návrh [`_navrh`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-21b20936acf8cd6f) při CGM 4,8 a 20 g.

**Požadovaný assert contract:** `breakdown.correction` je −0,8 U; `isf_evidence` má hodnotu 1,5, zdroj `den`, důvod `noc_jen_snizit` a `noc_isf_nepouzit` 3,0.

**Meze:** Že večerní korekce tvoří celodenní odhad, test přímo nekontroluje; vidí jen zdroj `den` v evidenci. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-NOC](../../medicina/isf.md), [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-25a16b20485de38b"></a>
#### 2. Noc pod cílem: nižší noční ISF se použije

**ID:** `SYMBOL-25a16b20485de38b` · **Funkce:** `74–84` · **Původní název:** `test_noc_pod_cilem_nizsi_nocni_isf_se_pouzije`

**Příprava:** IOB 0 přes [`_iob`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-9f392291cbe7fe89) (náhrada `_compute_server_iob`), profil [`_profil`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-c3b2cc21993f7389) s blokem `noc`, pět nočních korekcí a deset večerních přes [`_korekce`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-263b21683a6dec7f) (noc 1,2, večer 1,5); návrh při CGM 4,8 a 20 g.

**Požadovaný assert contract:** `breakdown.correction` je −1,0 U; `isf_evidence` má hodnotu 1,2, zdroj `blok` a důvod `blok`.

**Meze:** Jen tato dvojice ISF. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-NOC](../../medicina/isf.md), [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-00aa94051cd72817"></a>
#### 3. Kontrola nad cílem: korekce 4,0 U

**ID:** `SYMBOL-00aa94051cd72817` · **Funkce:** `87–95` · **Původní název:** `test_kontrola_noc_nad_cilem_12_je_4_0_ne_4_9`

**Příprava:** IOB 0 přes [`_iob`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-9f392291cbe7fe89) (náhrada `_compute_server_iob`), profil [`_profil`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-c3b2cc21993f7389) s blokem `noc`, pět nočních korekcí a deset večerních přes [`_korekce`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-263b21683a6dec7f) (noc 1,23, večer 1,5); návrh při CGM 12,0 bez gramů.

**Požadovaný assert contract:** `breakdown.correction` je 4,0 U a důvod v `isf_evidence` `noc_jen_snizit`.

**Meze:** Hodnotu 4,9 jen zmiňuje název a docstring. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-NOC](../../medicina/isf.md), [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-b816ae8db92979be"></a>
#### 4. Výběr nočního ISF podle znaménka (čistá funkce)

**ID:** `SYMBOL-b816ae8db92979be` · **Funkce:** `98–113` · **Původní název:** `test_vyber_isf_noc_podle_znamenka_cista_funkce`

**Příprava:** Odhady z [`_odhad_isf`](davka-bolus-golden.md#symbol-8b6b2294a686ce31): noc 3,0 a den 1,5, potom noc 1,2 a den 1,5, potom večerní blok 3,0 a den 1,5 (vždy pět a deset korekcí). `bcs.vyber_isf` bez ručního ISF a ISF ze 100/TDD se směrem korekce 6,0 nebo −1,2.

**Požadovaný assert contract:** Noc 3,0 / den 1,5: nad cílem hodnota 3,0 ze zdroje `blok`, pod cílem 1,5 ze zdroje `den`. Noc 1,2 / den 1,5: nad cílem 1,5 `den`, pod cílem 1,2 `blok`. Večerní blok 3,0 se směrem −1,2 dá hodnotu 3,0.

**Meze:** Ostatní úrovně (ruční ISF, 100/TDD) zde nevstupují. Vazba: [CALC-ISF-NOC](../../medicina/isf.md), [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-d011f706f090ce8c"></a>
#### 5. Záchrana 1,5 h před korekcí: korekce se nezapočte

**ID:** `SYMBOL-d011f706f090ce8c` · **Funkce:** `121–136` · **Dekorátor:** ř. 120 · **Původní název:** `test_o70_zachrana_1_5h_pred_korekci_nezapocte_se`

**Příprava:** Profil [`_profil`](davka-korekce-isf-historie-a-zaznamy.md#symbol-bd4d7101a043336e), čas [`_mistni`](davka-korekce-isf-historie-a-zaznamy.md#symbol-0f5e07571c9c101f), zmrazení času [`_zmraz`](davka-korekce-isf-historie-a-zaznamy.md#symbol-a8dfa51eb1e22f9d) o tři dny později, korekce 2,0 U z [`_davka`](davka-korekce-isf-historie-a-zaznamy.md#symbol-370b564bbd19ecf1) ve 21:00, `RescueEvent` 15 g o 90 minut dříve, CGM od −30 min do +4 h podle [`_cgm`](davka-korekce-isf-historie-a-zaznamy.md#symbol-c232b3842fbce670) s průběhem [`_pokles_3h`](davka-korekce-isf-historie-a-zaznamy.md#symbol-9cd4edfad1a1c36c) z 11 na 7. Přepočet `calculate_isf_from_corrections` a uložené korekce z [`_ulozene_korekce`](#symbol-a566b8e5c1817b1a).

**Požadovaný assert contract:** Uložených korekcí je nula.

**Meze:** Mez 3 h test pokrývá jen hodnotami 1,5 h a v případu 6 3,5 h. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-bb2fd4fb819fc608"></a>
#### 6. Kontrola: záchrana 3,5 h před korekcí nevadí

**ID:** `SYMBOL-bb2fd4fb819fc608` · **Funkce:** `140–153` · **Dekorátor:** ř. 139 · **Původní název:** `test_o70_kontrola_zachrana_3_5h_pred_korekci_zapocte_se`

**Příprava:** Profil [`_profil`](davka-korekce-isf-historie-a-zaznamy.md#symbol-bd4d7101a043336e), čas [`_mistni`](davka-korekce-isf-historie-a-zaznamy.md#symbol-0f5e07571c9c101f), zmrazení času [`_zmraz`](davka-korekce-isf-historie-a-zaznamy.md#symbol-a8dfa51eb1e22f9d) o tři dny později, korekce 2,0 U z [`_davka`](davka-korekce-isf-historie-a-zaznamy.md#symbol-370b564bbd19ecf1) ve 21:00, záchrana 15 g o 3 h 30 min dříve, stejná křivka [`_cgm`](davka-korekce-isf-historie-a-zaznamy.md#symbol-c232b3842fbce670) a [`_pokles_3h`](davka-korekce-isf-historie-a-zaznamy.md#symbol-9cd4edfad1a1c36c). Přepočet `calculate_isf_from_corrections` a uložené korekce z [`_ulozene_korekce`](#symbol-a566b8e5c1817b1a).

**Požadovaný assert contract:** Uložená je právě jedna korekce.

**Meze:** Hodnoty uložené korekce test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-164feea00677087c"></a>
#### 7. Návrat od minima o 2,5 mmol/l: korekce se nezapočte

**ID:** `SYMBOL-164feea00677087c` · **Funkce:** `177–191` · **Dekorátor:** ř. 176 · **Původní název:** `test_o71_navrat_od_minima_2_5_nezapocte_se`

**Příprava:** Profil [`_profil`](davka-korekce-isf-historie-a-zaznamy.md#symbol-bd4d7101a043336e), čas [`_mistni`](davka-korekce-isf-historie-a-zaznamy.md#symbol-0f5e07571c9c101f), zmrazení času [`_zmraz`](davka-korekce-isf-historie-a-zaznamy.md#symbol-a8dfa51eb1e22f9d) o tři dny později, korekce 2,0 U z [`_davka`](davka-korekce-isf-historie-a-zaznamy.md#symbol-370b564bbd19ecf1) ve 22:30; CGM přes [`_cgm`](davka-korekce-isf-historie-a-zaznamy.md#symbol-c232b3842fbce670) podle [`_pad_a_navrat`](#symbol-c8b743d2370ae72e) (11,0 → minimum 6,0 → 8,5). Přepočet `calculate_isf_from_corrections` a uložené korekce z [`_ulozene_korekce`](#symbol-a566b8e5c1817b1a).

**Požadovaný assert contract:** Uložených korekcí je nula.

**Meze:** Mez 2 mmol/l test pokrývá hodnotami 2,5 a v případu 8 1,5. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-d70d22a2bf2e65e6"></a>
#### 8. Kontrola: návrat o 1,5 mmol/l se započte z konce okna

**ID:** `SYMBOL-d70d22a2bf2e65e6` · **Funkce:** `195–209` · **Dekorátor:** ř. 194 · **Původní název:** `test_o71_kontrola_navrat_1_5_zapocte_se`

**Příprava:** Profil [`_profil`](davka-korekce-isf-historie-a-zaznamy.md#symbol-bd4d7101a043336e), čas [`_mistni`](davka-korekce-isf-historie-a-zaznamy.md#symbol-0f5e07571c9c101f), zmrazení času [`_zmraz`](davka-korekce-isf-historie-a-zaznamy.md#symbol-a8dfa51eb1e22f9d) o tři dny později, korekce 2,0 U z [`_davka`](davka-korekce-isf-historie-a-zaznamy.md#symbol-370b564bbd19ecf1) ve 22:30; CGM podle [`_pad_a_navrat`](#symbol-c8b743d2370ae72e) (11,0 → 6,0 → 7,5). Přepočet `calculate_isf_from_corrections` a uložené korekce z [`_ulozene_korekce`](#symbol-a566b8e5c1817b1a).

**Požadovaný assert contract:** Uložená je jedna korekce a její `end_cgm` je větší než 7,0 mmol/l (pokles z konce okna, ne z minima).

**Meze:** Přesnou hodnotu `end_cgm` test neurčuje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-a4b78df9aabedd3a"></a>
#### 9. Prioritní Dexcom pokryje 58 %, Libre celé: vezme se Libre

**ID:** `SYMBOL-a4b78df9aabedd3a` · **Funkce:** `226–249` · **Dekorátor:** ř. 225 · **Původní název:** `test_o73_prioritni_58_procent_libre_cele_bere_libre`

**Příprava:** Profil z [`_profil_prioritni`](#symbol-5a5923d8a5bcb164) s preferencí `dexcom_share`; zmrazený čas, korekce ve 23:00. Dexcom (`dexcom_g7`) od −30 min do +55 min a od +2 h 15 min do +4 h (druhý úsek posunutou lambdou); Libre (`libre3`) celé okno o 1,0 výš (lambda); vše [`_cgm`](davka-korekce-isf-historie-a-zaznamy.md#symbol-c232b3842fbce670) s [`_pokles_3h`](davka-korekce-isf-historie-a-zaznamy.md#symbol-9cd4edfad1a1c36c). Přepočet `calculate_isf_from_corrections` a uložené korekce z [`_ulozene_korekce`](#symbol-a566b8e5c1817b1a).

**Požadovaný assert contract:** Uložená je jedna korekce se zdrojem `libre3` a pokrytím aspoň 0,8.

**Meze:** Podle komentáře výpadek 75 min ze 180; 58 % uvádí jen název a docstring. Profil nese preferenci `dexcom_share`, data Dexcomu mají zdroj `dexcom_g7`; jak se tyto klíče párují, popisuje produkce (nečteno). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-5fca73362d912473"></a>
#### 10. Kontrola: oba senzory pod 80 %, korekce se nezapočte

**ID:** `SYMBOL-5fca73362d912473` · **Funkce:** `253–271` · **Dekorátor:** ř. 252 · **Původní název:** `test_o73_kontrola_oba_pod_80_procent_nezapocte_se`

**Příprava:** Stejný profil a Dexcom jako v případu 9; Libre jen od +55 min do +4 h (lambda posunu o 85 min). Přepočet `calculate_isf_from_corrections` a uložené korekce z [`_ulozene_korekce`](#symbol-a566b8e5c1817b1a).

**Požadovaný assert contract:** Uložených korekcí je nula.

**Meze:** Podle komentáře by sjednocení obou senzorů 80 % pokrylo; test kontroluje jen výsledek. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-31c328690c03a48b"></a>
#### 11. Samotný strop G2: text o stropu aktivního inzulinu

**ID:** `SYMBOL-31c328690c03a48b` · **Funkce:** `278–301` · **Původní název:** `test_o80_samotny_g2_text_strop_aktivniho_inzulinu`

**Příprava:** `bcs._apply_shared_guardrails` pro 6,0 U při CGM 8,0, IOB 12,0 a TDD 40,0 česky; potom `bcs._build_dose_limited` se seznamem omezení.

**Požadovaný assert contract:** Výsledek 4,0 U a jediné omezení `G2_kombiob_limit`. Payload má `severity` `critical`, `limited` True, `original_dose` 6,0 U a `message` rovné varování. Varování obsahuje `strop aktivního inzulinu`, `40 % denní dávky` a `4,0 U`, neobsahuje `6,0 U`, `porci` ani `jednotk`.

**Meze:** Podle komentáře se číslo bez stropu ukazuje až po klepnutí (B2.1); test kontroluje jen text a payload. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-f7cbcf811b234198"></a>
#### 12. Kontrola: G1 a G2 nechávají původní text

**ID:** `SYMBOL-f7cbcf811b234198` · **Funkce:** `304–314` · **Původní název:** `test_o80_kontrola_g1_a_g2_zustava_puvodni_text`

**Příprava:** Guardraily pro 50,0 U s relativním stropem 30,0 U, CGM 8,0, IOB 5,0 a TDD 40,0 česky; text z `_build_dose_limited`.

**Požadovaný assert contract:** Varování obsahuje `porci nebo jednotku`.

**Meze:** Která omezení zasáhla, test nečte. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-1b9add4a94f81bed"></a>
#### 13. Anglický text stropu aktivního inzulinu

**ID:** `SYMBOL-1b9add4a94f81bed` · **Funkce:** `317–326` · **Původní název:** `test_o80_anglicky_text_existuje`

**Příprava:** Guardraily jako v případu 11 anglicky; `_build_dose_limited` s konečnou dávkou 4,0 U.

**Požadovaný assert contract:** Varování obsahuje `active-insulin cap` a neobsahuje `portion`.

**Meze:** Výsledek guardrailů test nečte; konečná dávka je zadaná ručně. Vazba: bez CALC karty (případ kontroluje text, příznak nebo tvar odpovědi, ne výpočet).

<a id="symbol-8d1c842c379ac00e"></a>
#### 14. Chyba detekce pizzy neshodí přepočet ISF

**ID:** `SYMBOL-8d1c842c379ac00e` · **Funkce:** `340–361` · **Dekorátor:** ř. 339 · **Původní název:** `test_l4_chyba_detekce_pizzy_neshodi_prepocet`

**Příprava:** `detect_delayed_absorption` nahradí [`_spatny_dotaz`](#symbol-21b4bda2bd2a15fe) (chyba SQL). Korekce A ve 22:00 s jídlem 4 h předem ([`_jidlo`](davka-korekce-isf-historie-a-zaznamy.md#symbol-097360d29bbb2efc)) a korekce B o dva dny později bez jídla, obě 2,0 U s křivkou [`_pokles_3h`](davka-korekce-isf-historie-a-zaznamy.md#symbol-9cd4edfad1a1c36c) z 12 na 8 přes [`_cgm`](davka-korekce-isf-historie-a-zaznamy.md#symbol-c232b3842fbce670); profil [`_profil`](davka-korekce-isf-historie-a-zaznamy.md#symbol-bd4d7101a043336e), čas [`_mistni`](davka-korekce-isf-historie-a-zaznamy.md#symbol-0f5e07571c9c101f), zmrazení [`_zmraz`](davka-korekce-isf-historie-a-zaznamy.md#symbol-a8dfa51eb1e22f9d). Přepočet `calculate_isf_from_corrections` a uložené korekce z [`_ulozene_korekce`](#symbol-a566b8e5c1817b1a).

**Požadovaný assert contract:** Uložená je jen korekce B (časy uložených korekcí jsou přesně [čas B]).

**Meze:** Podle hlášky se jídlo při chybě bere jako pizza; test vidí jen vyřazení A. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-9aae2461a1350b5c"></a>
#### 15. Chyba čtení priority senzoru neshodí přepočet ISF

**ID:** `SYMBOL-9aae2461a1350b5c` · **Funkce:** `365–383` · **Dekorátor:** ř. 364 · **Původní název:** `test_l4_chyba_cteni_priority_neshodi_prepocet`

**Příprava:** Profil [`_profil`](davka-korekce-isf-historie-a-zaznamy.md#symbol-bd4d7101a043336e), čas [`_mistni`](davka-korekce-isf-historie-a-zaznamy.md#symbol-0f5e07571c9c101f), zmrazení času [`_zmraz`](davka-korekce-isf-historie-a-zaznamy.md#symbol-a8dfa51eb1e22f9d) o tři dny později, korekce 2,0 U z [`_davka`](davka-korekce-isf-historie-a-zaznamy.md#symbol-370b564bbd19ecf1) ve 22:00 a křivka [`_pokles_3h`](davka-korekce-isf-historie-a-zaznamy.md#symbol-9cd4edfad1a1c36c) z 12 na 8 přes [`_cgm`](davka-korekce-isf-historie-a-zaznamy.md#symbol-c232b3842fbce670); sloupec `data_source_preferences` v `user_profiles` se v transakci přejmenuje (podle komentáře ho fixture `db` na konci vrátí). Přepočet `calculate_isf_from_corrections` a uložené korekce z [`_ulozene_korekce`](#symbol-a566b8e5c1817b1a).

**Požadovaný assert contract:** Uložená je jedna korekce.

**Meze:** Že ostatní dotazy přepočtu sloupec nečtou, tvrdí jen komentář. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v2c-opravy-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v2c_opravy_2026_09_26.py` · **Umístění:** `1–383` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V2c-OPRAVY, rozhodnutí z 26. 9. 2026 (K4-1 B podle znaménka, O70 b, O71 c, O73 b, O80 b, L4) a příkaz pro sandbox PostgreSQL. Importuje `timedelta`, `pytest`, SQL konstrukce, modely `ISFKorekce`, `RescueEvent` a `UserProfile`, `bolus_calculator_service` jako `bcs`, `isf_service`, `translator` a helpery tří cizích testových modulů. Konstanty `_TR` a `_PREF_DEXCOM` nemají vlastní identitu. Fixture modul nedefinuje; část asynchronních případů má značku `pytest.mark.asyncio`, tři ne (`asyncio_mode = auto`).

<a id="symbol-a566b8e5c1817b1a"></a>
#### `_ulozene_korekce`

**ID:** `SYMBOL-a566b8e5c1817b1a` · **Umístění:** `49–53` · **Role:** pomocná definice

Vstupy: session a uživatel. Vrátí uložené `ISFKorekce` uživatele seřazené podle času dávky vzestupně. Podle výskytu jména ve zdroji ho používá 8 z 15 případů modulu (č. 5, 6, 7, 8, 9, 10, 14, 15).

<a id="symbol-c8b743d2370ae72e"></a>
#### `_pad_a_navrat`

**ID:** `SYMBOL-c8b743d2370ae72e` · **Umístění:** `160–173` · **Role:** pomocná definice

Vstupy: start, minimum a konec. Vrátí funkci minut od 30 min před korekcí: 30 min rovně na startu, 120 min lineárně na minimum, 60 min lineárně na konec, potom rovně (podle docstringu bez vzestupu v prvních 90 min). Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 7, 8).

<a id="symbol-c72a20bfa0ab07c8"></a>
#### `_pad_a_navrat.f` (vnořená funkce)

**ID:** `SYMBOL-c72a20bfa0ab07c8` · **Umístění:** `164–172` · **Role:** pomocná definice · **Vlastník:** [`_pad_a_navrat`](#symbol-c8b743d2370ae72e)

Vlastní průběh: od minuty odečte 30 a podle úseku vrátí start, lineární pokles, lineární návrat nebo konec. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_pad_a_navrat`) na ř. 173.

<a id="symbol-5a5923d8a5bcb164"></a>
#### `_profil_prioritni`

**ID:** `SYMBOL-5a5923d8a5bcb164` · **Umístění:** `219–222` · **Role:** pomocná definice

Vstupy: session a uživatel. Uloží `UserProfile` s časovou zónou `Europe/Prague` a preferencí CGM `prefer` se zdrojem `dexcom_share`. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 9, 10).

<a id="symbol-21b4bda2bd2a15fe"></a>
#### `_spatny_dotaz`

**ID:** `SYMBOL-21b4bda2bd2a15fe` · **Umístění:** `333–336` · **Role:** pomocná definice

Náhrada detekce pizzy: spustí dotaz na neexistující tabulku (chyba SQL; podle docstringu by bez SAVEPOINTu zůstala transakce přerušená). Návrat `{"detected": False}` se po chybě nedosáhne. Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 14).

## Modul 7: `test_v2c_opravy_2_2026_09_26.py`

**Zdroj:** `backend/tests/test_v2c_opravy_2_2026_09_26.py`

Serverový modul V2c-OPRAVY-2 provádí podle docstringu nálezy S1 a S2 nezávislé revize V2c-OPRAVY. S1 (varianta a): výzva „sněz sacharidy“ v noci pod cílem počítá přebytek inzulinu i `carb_factor = max(5, ISF × 3)` z většího z porovnaných ISF kandidátů, takže rada vychází jako před noční opravou; dávka, korekce ani to, kdy výzva vzniká, se nemění. S2: text `bolus.dose_limited.iob_strop` bere číslo z události G2, ne z dávky před G4. Návrh dávky staví helpery [`_profil`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-c3b2cc21993f7389), [`_korekce`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-263b21683a6dec7f), [`_navrh`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-21b20936acf8cd6f) a [`_iob`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-9f392291cbe7fe89) z `tests.test_isf_vyber_blok_2026_09_2x`; případy volají i `bcs._prebytek_pro_radu_k_jidlu`, `bcs._apply_shared_guardrails` a `bcs._build_dose_limited`. Produkční kód se zde nečetl. Konstanta `_JIDLO_0` = 0,4 g podle komentáře udrží větev ICR při nulové dávce k jídlu. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy bez značky `pytest.mark.asyncio` spouští pytest díky `asyncio_mode = auto` v `backend/pytest.ini`; bez tohoto nastavení by korutinu nespustil. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-8690647dcfe117bd"></a>
#### 1. S1: noc 3,0 / den 1,5 – rada 13 g z většího ISF

**ID:** `SYMBOL-8690647dcfe117bd` · **Funkce:** `52–63` · **Původní název:** `test_s1_noc_3_0_den_1_5_rada_k_jidlu_z_vetsiho_isf`

**Příprava:** Výzva z [`_vyzva`](#symbol-052726e3c0414ca1) s nočním blokem ISF 3,0 a večerním 1,5.

**Požadovaný assert contract:** `breakdown.correction` je −0,8 U a hodnota ISF 1,5; `recommended_carbs_g` je aspoň 13 a přesně 13.

**Meze:** Starší hodnoty 16 g a 9 g uvádí jen docstring. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md), [CALC-ISF-NOC](../../medicina/isf.md).

<a id="symbol-bf8cfa4aad434c5c"></a>
#### 2. S1: noc 1,2 / den 3,0 – rada 13 g z většího ISF

**ID:** `SYMBOL-bf8cfa4aad434c5c` · **Funkce:** `66–76` · **Původní název:** `test_s1_noc_1_2_den_3_0_rada_k_jidlu_z_vetsiho_isf`

**Příprava:** Výzva z [`_vyzva`](#symbol-052726e3c0414ca1) s nočním blokem 1,2 a večerním 3,0.

**Požadovaný assert contract:** `breakdown.correction` je −1,0 U; ISF má hodnotu 1,2 a zdroj `blok`; `recommended_carbs_g` je 13.

**Meze:** Starší hodnoty 18 g a 10 g uvádí jen docstring. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md), [CALC-ISF-NOC](../../medicina/isf.md).

<a id="symbol-d34052e19d49d4f8"></a>
#### 3. S1 kontrola: mimo noc beze změny

**ID:** `SYMBOL-d34052e19d49d4f8` · **Funkce:** `79–85` · **Původní název:** `test_s1_kontrola_mimo_noc_beze_zmeny`

**Příprava:** Výzva z [`_vyzva`](#symbol-052726e3c0414ca1) s večerním blokem 1,5 a odpoledním 3,0.

**Požadovaný assert contract:** Hodnota ISF 1,5, `breakdown.correction` −0,8 U a `recommended_carbs_g` 9.

**Meze:** Docstring mluví o celodenním ISF 3,0, test ale zakládá korekce bloku `odpoledne`; jak z nich vzniká celodenní odhad, test nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-576665ed811ede7b"></a>
#### 4. S1a: přebytek pro gramy (čistá funkce)

**ID:** `SYMBOL-576665ed811ede7b` · **Funkce:** `88–115` · **Původní název:** `test_s1a_prebytek_pro_gramy_cista_funkce`

**Příprava:** Volá `bcs._prebytek_pro_radu_k_jidlu` se společnými vstupy CGM 4,8, cíl 6,0, dávka k jídlu 0, úprava IOB −1,0 a trend 0.

**Požadovaný assert contract:** Pro noc (použitý ISF 1,5, větší 3,0, korekce −0,8 U, přebytek 1,8 U) vrátí 1,4 U. Při shodném ISF 1,5 vrátí 1,8 U. Při korekci 0 vrátí vstupní přebytek 1,0 U, resp. 1,8 U bez ISF. Při CGM 4,2 mmol/l (korekce −1,2 U, přebytek 2,0 U) vrátí 1,3 U. Při dávce k jídlu 1,5 U a přebytku 0,3 U vrátí 0,0 U.

**Meze:** Mezikroky z komentářů (−1,4; ×0,8; +0,1) test neověřuje, jen výsledky. Vazba: [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-304fb32031fd3044"></a>
#### 5. S1a kontrola: dávka bez výzvy se nemění

**ID:** `SYMBOL-304fb32031fd3044` · **Funkce:** `118–130` · **Původní název:** `test_s1a_davka_bez_vyzvy_beze_zmeny`

**Příprava:** IOB 0,5 přes [`_iob`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-9f392291cbe7fe89), profil [`_profil`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-c3b2cc21993f7389) s blokem `noc`, korekce [`_korekce`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-263b21683a6dec7f) (noc 3,0, večer 1,5); návrh [`_navrh`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-21b20936acf8cd6f) při CGM 4,8 a 20 g.

**Požadovaný assert contract:** Výzva nevznikne (`eat_carbs_instead` nepravdivé), ISF 1,5, `breakdown.correction` −0,8 U a `suggested_dose` 0,7 U.

**Meze:** Rozpad 2,0 − 0,8 − 0,5 uvádí jen docstring. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-ISF-NOC](../../medicina/isf.md).

<a id="symbol-93de99de09570014"></a>
#### 6. S2: G4 a G2 – text stropu bez čísla před G4

**ID:** `SYMBOL-93de99de09570014` · **Funkce:** `137–164` · **Původní název:** `test_s2_g4_a_g2_text_z_2_4_na_1_0`

**Příprava:** `bcs._apply_shared_guardrails` pro 3,0 U při CGM 4,3, IOB 7,0 a TDD 20,0 česky; text z `_build_dose_limited`.

**Požadovaný assert contract:** Výsledek 1,0 U a omezení `G4_low_glucose_warning` a `G2_kombiob_limit` v tomto pořadí. Varování obsahuje `strop aktivního inzulinu` a `na 1,0 U`; první odstavec neobsahuje `2,4 U` ani `3,0 U`; varování neobsahuje `3,0 U → 2,4 U` a druhý odstavec obsahuje `−20 %`. Payload má `original_dose` 3,0 U a `final_dose` 1,0 U.

**Meze:** Komentář na ř. 153 cituje nový text stropu s desetinnou tečkou („… na 1.0 U.“), assert na ř. 154 ale vyžaduje desetinnou čárku `na 1,0 U`; platí kód. Odstavce se dělí prázdným řádkem. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

<a id="symbol-7bf5fb3174904107"></a>
#### 7. S2 kontrola: samotný G2 beze změny

**ID:** `SYMBOL-7bf5fb3174904107` · **Funkce:** `167–178` · **Původní název:** `test_s2_kontrola_samotny_g2_beze_zmeny`

**Příprava:** Guardraily pro 6,0 U při CGM 8,0, IOB 12,0 a TDD 40,0 česky; text z `_build_dose_limited`.

**Požadovaný assert contract:** Varování obsahuje `na 4,0 U` a neobsahuje `6,0 U`.

**Meze:** Komentář na ř. 177 cituje nový text s desetinnou tečkou („… na 4.0 U.“), assert na ř. 178 ale vyžaduje `na 4,0 U` s čárkou; platí kód. Vazba: [CALC-DAVKA-GUARDY](../../technika/bolus-omezeni-iob.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v2c-opravy-2-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v2c_opravy_2_2026_09_26.py` · **Umístění:** `1–178` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V2c-OPRAVY-2, nálezy S1 a S2, citace rozhodnutí z 26. 9. 2026 a příkaz pro sandbox PostgreSQL. Importuje `bolus_calculator_service` jako `bcs` a helpery `_iob`, `_korekce`, `_navrh` a `_profil` z cizího testového modulu. Konstanta `_JIDLO_0` nemá vlastní identitu. Fixture modul nedefinuje; asynchronní případy nemají značku `pytest.mark.asyncio` (`asyncio_mode = auto`).

<a id="symbol-052726e3c0414ca1"></a>
#### `_vyzva`

**ID:** `SYMBOL-052726e3c0414ca1` · **Umístění:** `36–45` · **Role:** pomocná definice

Vstupy: session, uživatel, `monkeypatch` a pojmenované blok, ISF bloku, další blok a jeho ISF. Nastaví IOB 1,0 přes [`_iob`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-9f392291cbe7fe89), profil [`_profil`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-c3b2cc21993f7389) s daným blokem, pět korekcí bloku a deset dalšího bloku přes [`_korekce`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-263b21683a6dec7f) a zavolá [`_navrh`](backend-garmin-widget-hc-opravneni-vstupy-isf-katalog-a-lhuta-souhlasu.md#symbol-21b20936acf8cd6f) při CGM 4,8, gramech `_JIDLO_0` a IOB 1,0. Ověří `eat_carbs_instead` True a `suggested_dose` 0 a vrátí výsledek. Podle výskytu jména ve zdroji ho používají 3 ze 7 případů modulu (č. 1, 2, 3).

## Modul 8: `test_v3_opravy_2026_09_26.py`

**Zdroj:** `backend/tests/test_v3_opravy_2026_09_26.py`

Serverový modul V3-OPRAVY (26. 9. 2026) provádí podle docstringu opravy z nezávislé revize V3: L6 – věta o nočním ISF v reportu má odpovídat `vyber_isf` (noc se porovnává s další použitelnou úrovní a pod cílem se směr obrací; mění se jen text), L4/C13 – export bere práh pokrytí pro srovnání jídel z `meal_auc_service.MIN_POKRYTI_SROVNANI_PCT`, a L1/R01 – trend reportu čte glykémie jedním dotazem, arbitráž CGM zdrojů běží mimo event loop a výsledek zůstává stejný. Případy volají funkce `routers/export_report.py` (import `er`) přímo; render a odhad ISF pro L6 dodávají [`_render`](soukromi-report-obdobi-kvalita-rebound-snimky-a-texty.md#symbol-bfd1d9a846ddf20e) a [`_isf_odhad_dict`](soukromi-report-obdobi-kvalita-rebound-snimky-a-texty.md#symbol-b71c3768d74e3572) z `tests.test_report_texty_2026_09_2x`. Produkční kód se zde nečetl. Syntetickou historii glykémií skládá [`_synteticka_historie`](#symbol-50aad06f1895040b). Importy části R01 jsou až uprostřed souboru. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy bez značky `pytest.mark.asyncio` spouští pytest díky `asyncio_mode = auto` v `backend/pytest.ini`; bez tohoto nastavení by korutinu nespustil.

### Dohledatelné test cases

<a id="symbol-c5284b35879846e0"></a>
#### 1. L6: věta o nočním ISF podle výběru ISF

**ID:** `SYMBOL-c5284b35879846e0` · **Funkce:** `28–37` · **Původní název:** `test_l6_nocni_isf_text_podle_vyber_isf`

**Příprava:** Render [`_render`](soukromi-report-obdobi-kvalita-rebound-snimky-a-texty.md#symbol-bfd1d9a846ddf20e) s `advanced` obsahujícím `isf_odhad` z [`_isf_odhad_dict`](soukromi-report-obdobi-kvalita-rebound-snimky-a-texty.md#symbol-b71c3768d74e3572).

**Požadovaný assert contract:** HTML neobsahuje `noční blok smi dávku jen snizit proti celodennimu` a obsahuje věty `s další použitelnou úrovní (celodenní, jinak ruční, jinak 100/TDD)`, `nad cílem větší ISF (menší korekce)`, `pod cílem menší ISF (větší odečet)` a `v noci tak výsledná dávka nikdy nevyjde vyšší`.

**Meze:** Hledá jen vyjmenované podřetězce (od commitu `98361b77b` převážně s diakritikou); umístění v reportu neurčuje. Vazba: bez CALC karty (případ kontroluje text, příznak nebo tvar odpovědi, ne výpočet).

<a id="symbol-0cd52a34f1cf6b17"></a>
#### 2. C13: jedna konstanta prahu pokrytí

**ID:** `SYMBOL-0cd52a34f1cf6b17` · **Funkce:** `44–49` · **Původní název:** `test_c13_jedna_konstanta_prahu_pokryti`

**Příprava:** Importuje `meal_auc_service`.

**Požadovaný assert contract:** `er.MEAL_RANKING_MIN_COVERAGE_PCT` je tentýž objekt jako `meal_auc_service.MIN_POKRYTI_SROVNANI_PCT` (operátor `is`).

**Meze:** Hodnotu prahu tento případ nečte. Vazba: bez CALC karty (případ kontroluje strukturu kódu, migraci, zámek nebo konfiguraci, ne výpočet).

<a id="symbol-f94c6142a23f381f"></a>
#### 3. C13: SQL podmínka žebříčku beze změny

**ID:** `SYMBOL-f94c6142a23f381f` · **Funkce:** `52–60` · **Původní název:** `test_c13_sql_podminka_beze_zmeny`

**Příprava:** Podmínky z `er._meal_coverage_ok()` zkompilované pro dialekt PostgreSQL s vloženými literály.

**Požadovaný assert contract:** Seznam je přesně `meal_responses.cgm_coverage_pct IS NOT NULL` a `meal_responses.cgm_coverage_pct >= 70.0`.

**Meze:** Jen textová podoba podmínek, bez dotazu do databáze. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-a6055b6713c51bd3"></a>
#### 4. R01: parita trendu před a po

**ID:** `SYMBOL-a6055b6713c51bd3` · **Funkce:** `150–163` · **Dekorátor:** ř. 149 · **Původní název:** `test_r01_parita_trendu_pred_po`

**Příprava:** Parametr `seed` (1, 7, 42); historie z [`_synteticka_historie`](#symbol-50aad06f1895040b). Měsíční okna `er._calendar_month_windows` za 12 měsíců; segmenty z `er._load_cgm_sources`. Nový trend `er.get_historical_trend` a referenční z [`_trend_referencni`](#symbol-f76a79b659f0dcf0).

**Požadovaný assert contract:** Segmentů jsou aspoň dva; nový trend se rovná referenčnímu; aspoň osm měsíců má `has_data` a aspoň jeden měsíc nenulové `hypo_count`.

**Meze:** Parita je jen proti referenční cestě v testu, ne proti nezávislému výpočtu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-5f3553f95db943f6"></a>
#### 5. R01: parita bez dat a s jedním zdrojem

**ID:** `SYMBOL-5f3553f95db943f6` · **Funkce:** `166–180` · **Původní název:** `test_r01_parita_jediny_zdroj_a_prazdno`

**Příprava:** Bez dat porovná `get_historical_trend` s [`_trend_referencni`](#symbol-f76a79b659f0dcf0); potom vloží 39 999 čtení `dexcom_share` po pěti minutách zpět (každé 97. s příznakem `frozen`) a porovná znovu.

**Požadovaný assert contract:** V obou stavech se nový a referenční trend rovnají.

**Meze:** Obsah trendu test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-c77d77ba078fa40f"></a>
#### 6. R01: trend čte glykémie jedním dotazem

**ID:** `SYMBOL-c77d77ba078fa40f` · **Funkce:** `183–200` · **Původní název:** `test_r01_trend_jeden_dotaz_na_glykemie`

**Příprava:** Historie z [`_synteticka_historie`](#symbol-50aad06f1895040b) (seed 3); `execute` i `stream` session obalí [`test_r01_trend_jeden_dotaz_na_glykemie._pocitadlo`](#symbol-71f0f98d074e636b), které zapíše dotazy obsahující `glucose_readings`. Volá `get_historical_trend`.

**Požadovaný assert contract:** Zapsaný je právě jeden dotaz na glykémie.

**Meze:** Dotazy se rozpoznávají jen podle textu příkazu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje plánování, pořadí kroků nebo odolnost proti chybě, ne výpočet).

<a id="symbol-c69e9a64281c0828"></a>
#### 7. R01: arbitráž běží mimo event loop

**ID:** `SYMBOL-c69e9a64281c0828` · **Funkce:** `203–220` · **Původní název:** `test_r01_arbitraz_bezi_mimo_event_loop`

**Příprava:** Historie z [`_synteticka_historie`](#symbol-50aad06f1895040b) (seed 5); `er._cpu` nahradí záznamník [`test_r01_arbitraz_bezi_mimo_event_loop._zaznam`](#symbol-0405fd2d872d8ee2) (zapíše jméno funkce a zavolá původní). Volá `_load_cgm_sources` a potom `get_historical_trend`.

**Požadovaný assert contract:** Po načtení zdrojů je mezi jmény `_resolve_cgm_sources`; po trendu `_trend_cgm_from_one_query`.

**Meze:** Že `_cpu` běží mimo event loop (přes `run_cpu`), tvrdí jen docstring; test kontroluje, že se funkce volají přes `_cpu`. Čas 0,5 s z docstringu neměří. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje plánování, pořadí kroků nebo odolnost proti chybě, ne výpočet).

<a id="symbol-ff627750ebf7d62d"></a>
#### 8. R01: po trendu platí kontext hlavního reportu

**ID:** `SYMBOL-ff627750ebf7d62d` · **Funkce:** `223–231` · **Původní název:** `test_r01_kontext_hlavniho_reportu_se_vrati`

**Příprava:** Historie z [`_synteticka_historie`](#symbol-50aad06f1895040b) (seed 9); `er._apply_cgm_sources` pro posledních 14 dní; uloží se hodnoty `_cgm_segments_var` a `_cgm_primary_var`; volá `get_historical_trend`.

**Požadovaný assert contract:** Obě kontextové proměnné mají po trendu tytéž objekty jako před ním.

**Meze:** Obsah segmentů test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje plánování, pořadí kroků nebo odolnost proti chybě, ne výpočet).

<a id="symbol-9813df29ec42aa63"></a>
#### 9. R01: výběr řádků odpovídá SQL predikátu (čistá funkce)

**ID:** `SYMBOL-9813df29ec42aa63` · **Funkce:** `234–251` · **Původní název:** `test_r01_vyber_radku_odpovida_sql_predikatu`

**Příprava:** Sedm řádků zdrojů `a` a `b` v hodinách 0, 5, 6 a 7 od 1. 5. 2026 (jeden `frozen`, jeden `trend_unreliable`); segmenty `a` do 5. hodiny a `b` od 5. hodiny (`er._CgmSegment`). Volá `er._cgm_rows_for_sources`.

**Požadovaný assert contract:** Se segmenty a primárním `a`: `a` v 0 h, `b` v 5 h a `b` v 7 h. S primárním `x` a jen prvním segmentem: `a` v 0, 5 a 7 h. Bez segmentů s primárním `b`: tři řádky `b`. Bez segmentů a bez primárního: šest řádků.

**Meze:** Shodu s `_cgm_source_predicate` a `cgm_quality_clause` tvrdí docstring; test porovnává jen s ručně zadaným očekáváním. Vazba: bez CALC karty (případ kontroluje plánování, pořadí kroků nebo odolnost proti chybě, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v3-opravy-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v3_opravy_2026_09_26.py` · **Umístění:** `1–251` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V3-OPRAVY (26. 9. 2026), body L6, L4/C13 a L1/R01 a příkaz pro sandbox PostgreSQL. Importuje `pytest`, `export_report` jako `er`, `_isf_odhad_dict` a `_render` z cizího testového modulu a uprostřed souboru `math`, `random`, `datetime`, `insert`, `GlucoseReading` a `cgm_ingest_guard` jako `cgm_guard`. Konstanta `UTC` nemá vlastní identitu. Fixture modul nedefinuje; asynchronní případy nemají značku `pytest.mark.asyncio` (`asyncio_mode = auto`); parametrizovaný je jeden případ.

<a id="symbol-89c5eb85fcef97d9"></a>
#### `_today_local_midnight`

**ID:** `SYMBOL-89c5eb85fcef97d9` · **Umístění:** `79–80` · **Role:** pomocná definice

Vrátí dnešní půlnoc v časové zóně reportu `er.REPORT_TZ`. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 5); dále helper [`_synteticka_historie`](#symbol-50aad06f1895040b).

<a id="symbol-50aad06f1895040b"></a>
#### `_synteticka_historie`

**ID:** `SYMBOL-50aad06f1895040b` · **Umístění:** `83–137` · **Role:** pomocná definice

Vstupy: session, uživatel a seed. Podle docstringu „ošklivá“ data za asi 10 měsíců: Libre po 15 min 300 až 40 dní zpět s dvoudenní dírou kolem 200. dne, Dexcom po 5 min posledních 60 dní, krátký návrat Libre 10 až 8 dní zpět, náhodné příznaky kvality, smazané a kalibrační body, řádky `manual` (3,0) a `mock` (20,0) a body 3,4 na lokální půlnoci prvního dne měsíců. Řádky vloží hromadně a vrátí konec období (dnešní půlnoc v UTC). Pomocné vnořené funkce `add` a `rada` a lambda `utc`. Podle výskytu jména ve zdroji ho používají 4 z 9 případů modulu (č. 4, 6, 7, 8).

<a id="symbol-a346642970cad037"></a>
#### `_synteticka_historie.add` (vnořená funkce)

**ID:** `SYMBOL-a346642970cad037` · **Umístění:** `100–107` · **Role:** pomocná definice · **Vlastník:** [`_synteticka_historie`](#symbol-50aad06f1895040b)

Přidá řádek glykémie: hodnota je zadaná, jinak sinusovka 7,0 ± 4,0 s náhodným šumem zaokrouhlená na desetiny a zdola omezená na 2,2; nese zdroj, příznaky smazání, kalibrace a kvality a klíč podle seedu a pořadí. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_synteticka_historie`) na ř. 114, 116, 118, 120, 129, 130, 134.

<a id="symbol-fe3f644210e8e592"></a>
#### `_synteticka_historie.rada` (vnořená funkce)

**ID:** `SYMBOL-fe3f644210e8e592` · **Umístění:** `109–121` · **Role:** pomocná definice · **Vlastník:** [`_synteticka_historie`](#symbol-50aad06f1895040b)

Přidá řadu od začátku do konce s krokem v minutách a malým náhodným posunem; asi 2 % bodů dostanou příznak kvality, 1 % smazání (hodnota 2,5) a 0,5 % kalibraci. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_synteticka_historie`) na ř. 124, 125, 126, 127.

<a id="symbol-f76a79b659f0dcf0"></a>
#### `_trend_referencni`

**ID:** `SYMBOL-f76a79b659f0dcf0` · **Umístění:** `140–146` · **Role:** pomocná definice

Vstupy: session, uživatel a konec období. Podle docstringu původní dvoudotazová cesta: 12 měsíčních oken, kontext `er._cgm_sources_for_window` a uvnitř `er._historical_trend_rows`; vrátí výsledek. Podle výskytu jména ve zdroji ho používají 2 z 9 případů modulu (č. 4, 5).

<a id="symbol-71f0f98d074e636b"></a>
#### `test_r01_trend_jeden_dotaz_na_glykemie._pocitadlo` (vnořená funkce)

**ID:** `SYMBOL-71f0f98d074e636b` · **Umístění:** `189–194` · **Role:** pomocná definice · **Vlastník:** [případ 8.6 `test_r01_trend_jeden_dotaz_na_glykemie`](#symbol-c77d77ba078fa40f)

Vstup: původní metoda session. Vrátí obal `_f`, který zaznamenává dotazy na glykémie. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 197, 198.

<a id="symbol-7ec68f3719f23a99"></a>
#### `test_r01_trend_jeden_dotaz_na_glykemie._pocitadlo._f` (vnořená funkce)

**ID:** `SYMBOL-7ec68f3719f23a99` · **Umístění:** `190–193` · **Role:** pomocná definice · **Vlastník:** [`test_r01_trend_jeden_dotaz_na_glykemie._pocitadlo`](#symbol-71f0f98d074e636b)

Obal metody: obsahuje-li text příkazu `glucose_readings`, zapíše ho do seznamu `dotazy`; vrátí výsledek původní metody. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `test_r01_trend_jeden_dotaz_na_glykemie._pocitadlo`) na ř. 194.

<a id="symbol-0405fd2d872d8ee2"></a>
#### `test_r01_arbitraz_bezi_mimo_event_loop._zaznam` (vnořená funkce)

**ID:** `SYMBOL-0405fd2d872d8ee2` · **Umístění:** `210–212` · **Role:** pomocná definice · **Vlastník:** [případ 8.7 `test_r01_arbitraz_bezi_mimo_event_loop`](#symbol-c69e9a64281c0828)

Náhrada `er._cpu`: zapíše jméno předané funkce a vrátí výsledek původního `_cpu`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 214.

## Modul 9: `test_v4_20_rozhodnuti_2026_09_26.py`

**Zdroj:** `backend/tests/test_v4_20_rozhodnuti_2026_09_26.py`

Serverový modul V4-20 provádí podle docstringu schválená rozhodnutí V4 z 26. 9. 2026 (backend): O110 C – ranní predikce zátěže (Oura) se neukáže, chybí-li víc než jedna složka; O111 C – nejdřív přidávající migrace 0093 se záložním sloupcem `oura_daily_sleep.score_legacy_readiness`, pak jednorázový skript `scripts/oprava_oura_skore_spanku.py` (nanečisto, záloha, ostře); O112 B – Libre „senzor není“ označí `sensor_inactive` jen od prvního „není“ (sloupec `libre_connections.sensor_absent_since`), ne zpětně celou historii z `/graph`, a hypoglykémii nikdy. Případy volají `morning_strain_service.calculate_morning_strain`, migraci 0093, skript O111, `oura_sync_service`, `cgm_ingest_guard` (`guard`) a `LibreLinkUpPoller` (`llu`) přímo, většinou s atrapami databáze a sítě. Produkční kód se zde nečetl. Synchronní případy spouštějí korutiny přes `asyncio.run`. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy bez značky `pytest.mark.asyncio` spouští pytest díky `asyncio_mode = auto` v `backend/pytest.ini`; bez tohoto nastavení by korutinu nespustil.

### Dohledatelné test cases

<a id="symbol-94356f4fef517d0d"></a>
#### 1. O110: dvě chybějící složky – predikce se neukáže

**ID:** `SYMBOL-94356f4fef517d0d` · **Funkce:** `100–112` · **Původní název:** `test_o110_dve_chybejici_slozky_predikce_neni`

**Příprava:** Čtyři noci z [`_night`](#symbol-f143bec6bc09d4ca) (dnešní z [`_today`](#symbol-ec4308a7860791f6) bez teploty, tři předchozí úplné), bez připravenosti; výpočet přes [`_strain`](#symbol-5b7b50e896aa3836) nad [`_StrainDb`](#symbol-09a11a99315c2e05).

**Požadovaný assert contract:** `available` je False, `reason` `too_many_unknown_components`, `unknown_components` po seřazení `readiness` a `temperature`, `date` je dnešní datum a výsledek nemá klíče `score` ani `risk_level`.

**Meze:** Podle komentáře stará APK čte jen `available`; to test nedokládá. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-fc6fd4d3315d1892"></a>
#### 2. O110: jedna chybějící složka – predikce zůstává

**ID:** `SYMBOL-fc6fd4d3315d1892` · **Funkce:** `115–123` · **Původní název:** `test_o110_jedna_chybejici_slozka_predikce_zustava`

**Příprava:** Stejné noci z [`_night`](#symbol-f143bec6bc09d4ca) a [`_today`](#symbol-ec4308a7860791f6), navíc dnešní připravenost 85; [`_strain`](#symbol-5b7b50e896aa3836) nad [`_StrainDb`](#symbol-09a11a99315c2e05).

**Požadovaný assert contract:** `available` je True, `unknown_components` je jen `temperature` a `score` je celé číslo.

**Meze:** Hodnotu skóre ani text „Chybí: …“ test nečte. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-2f2d8ff4ec34c982"></a>
#### 3. O110: tři chybějící složky – predikce se neukáže

**ID:** `SYMBOL-2f2d8ff4ec34c982` · **Funkce:** `126–132` · **Původní název:** `test_o110_tri_chybejici_slozky_predikce_neni`

**Příprava:** Dnešní noc z [`_night`](#symbol-f143bec6bc09d4ca) bez teploty i skóre spánku, tři úplné předchozí, bez připravenosti; [`_strain`](#symbol-5b7b50e896aa3836) nad [`_StrainDb`](#symbol-09a11a99315c2e05) ([`_today`](#symbol-ec4308a7860791f6)).

**Požadovaný assert contract:** `available` je False a `unknown_components` po seřazení `readiness`, `sleep` a `temperature`.

**Meze:** `reason` tento případ nečte. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-a3d81847d3465720"></a>
#### 4. O110: router předá výsledek beze změny

**ID:** `SYMBOL-a3d81847d3465720` · **Funkce:** `135–142` · **Původní název:** `test_o110_router_propusti_duvod_beze_zmeny`

**Příprava:** Zdrojový text `routers.oura.oura_morning_strain` přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `return result`.

**Meze:** Kontrola je jen textová; že router `available:false` nepřepíše, test přímo nedokládá. Vazba: bez CALC karty (případ kontroluje strukturu kódu, migraci, zámek nebo konfiguraci, ne výpočet).

<a id="symbol-764a70cfd2bf2f63"></a>
#### 5. Migrace 0093 navazuje na 0092 a je jedinou hlavou

**ID:** `SYMBOL-764a70cfd2bf2f63` · **Funkce:** `158–165` · **Původní název:** `test_migrace_0093_navazuje_na_0092_a_je_jedina_hlava`

**Příprava:** Modul migrace načtený [`_migrace`](#symbol-49b85b37809bffa1); texty souborů `*.py` ve složce verzí.

**Požadovaný assert contract:** Revize jsou `0093` a `0092`; jediný soubor s textem `down_revision = "0092"` je soubor migrace 0093.

**Meze:** Hledá se přesný text s dvojitými uvozovkami; jiný zápis by test nezachytil. Vazba: bez CALC karty (případ kontroluje strukturu kódu, migraci, zámek nebo konfiguraci, ne výpočet).

<a id="symbol-70bc06c0cf73f107"></a>
#### 6. Modely znají nové sloupce

**ID:** `SYMBOL-70bc06c0cf73f107` · **Funkce:** `168–172` · **Původní název:** `test_modely_znaji_nove_sloupce`

**Příprava:** Tabulky modelů `OuraDailySleep` a `LibreConnection`.

**Požadovaný assert contract:** Sloupce `score_legacy_readiness` a `sensor_absent_since` existují a připouštějí NULL.

**Meze:** Typ sloupců test nečte. Vazba: bez CALC karty (případ kontroluje strukturu kódu, migraci, zámek nebo konfiguraci, ne výpočet).

<a id="symbol-a36dfecc795fa0b1"></a>
#### 7. Migrace 0093: downgrade a upgrade jsou idempotentní

**ID:** `SYMBOL-a36dfecc795fa0b1` · **Funkce:** `175–207` · **Původní název:** `test_migrace_0093_upgrade_downgrade_idempotentni`

**Příprava:** Migrace z [`_migrace`](#symbol-49b85b37809bffa1); uloží spánek 20. 9. 2026 se skóre 83. Přes `run_sync` spustí vnořenou [`test_migrace_0093_upgrade_downgrade_idempotentni._beh`](#symbol-fdbe85a572a92ec8) s dvojím `downgrade`, sloupce zjistí [`test_migrace_0093_upgrade_downgrade_idempotentni._sloupce`](#symbol-a0e9e442501fc0f7), pak dvojí `upgrade` a znovu sloupce.

**Požadovaný assert contract:** Po downgradu oba nové sloupce chybí, po upgradu existují; uložený řádek má skóre 83 a `score_legacy_readiness` NULL (podle komentáře žádný backfill).

**Meze:** Podle docstringu se DDL vrátí s transakcí testu. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje strukturu kódu, migraci, zámek nebo konfiguraci, ne výpočet).

<a id="symbol-05360a6d2465d5b9"></a>
#### 8. O111 nanečisto: nic nezmění, ale vypíše

**ID:** `SYMBOL-05360a6d2465d5b9` · **Funkce:** `254–269` · **Původní název:** `test_o111_nanecisto_nic_nemeni_ale_vse_vypise`

**Příprava:** Skript z [`_skript`](#symbol-77b99febfceef570); čtyři dny spánku z [`_seed_oura`](#symbol-8ce61a5de22dd7ce); `fetch` z [`_fetch_ok`](#symbol-4ec23d8f5b4ab9d0) vrací spánek 58, 77 a 74. `s.proved` v režimu `nanecisto` se složkou zálohy `tmp_path`.

**Požadovaný assert contract:** Stav tabulky z [`_stav`](#symbol-48806daab85b8b77) je beze změny, `zaloha` je `None` a složka zálohy prázdná. Den nového kódu mezi změnami není; špatná noc má stará 83, nová 58 a stav `prepsat`; den bez dat má nová `None` a stav `nezname`; shodný den stav `shoda`.

**Meze:** Konkrétní data dnů jsou pevná (20.–23. 9. 2026). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-db5d9caaaf9ae5fd"></a>
#### 9. O111 záloha: jen zapíše JSON

**ID:** `SYMBOL-db5d9caaaf9ae5fd` · **Funkce:** `272–282` · **Původní název:** `test_o111_zaloha_jen_zapise_json`

**Příprava:** Skript z [`_skript`](#symbol-77b99febfceef570), data z [`_seed_oura`](#symbol-8ce61a5de22dd7ce), `fetch` z [`_fetch_ok`](#symbol-4ec23d8f5b4ab9d0) (58 a 77); režim `zaloha`.

**Požadovaný assert contract:** Stav z [`_stav`](#symbol-48806daab85b8b77) je beze změny; JSON zálohy obsahuje v `oura_daily_sleep` pro špatnou noc skóre 83 a pro den bez dat 90.

**Meze:** Ostatní řádky zálohy test nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výpis nebo zálohu jednorázového skriptu, ne výpočet).

<a id="symbol-d20f5a9f49f63dde"></a>
#### 10. O111 ostře: zálohuje a přepíše idempotentně

**ID:** `SYMBOL-d20f5a9f49f63dde` · **Funkce:** `285–302` · **Původní název:** `test_o111_ostre_zalohuje_a_prepise_idempotentne`

**Příprava:** Skript z [`_skript`](#symbol-77b99febfceef570), data z [`_seed_oura`](#symbol-8ce61a5de22dd7ce), `fetch` z [`_fetch_ok`](#symbol-4ec23d8f5b4ab9d0) (58 a 77); režim `ostre`, potom druhý ostrý běh.

**Požadovaný assert contract:** Soubor zálohy existuje. Stav z [`_stav`](#symbol-48806daab85b8b77): špatná noc (58, 83), den bez dat (`None`, 90), shodný den (77, 77), den nového kódu (74, `None`). Druhý běh má `kandidatu` i `zmeneno` 0 a stav se nezmění.

**Meze:** Obsah souboru zálohy tento případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-0c4037020eea93ef"></a>
#### 11. O111: chyba Oury nic nepřepíše

**ID:** `SYMBOL-0c4037020eea93ef` · **Funkce:** `305–318` · **Původní název:** `test_o111_chyba_oury_nic_neprepise`

**Příprava:** Skript z [`_skript`](#symbol-77b99febfceef570), data z [`_seed_oura`](#symbol-8ce61a5de22dd7ce); `fetch` je vnořená [`test_o111_chyba_oury_nic_neprepise.fetch`](#symbol-f917f79c95a06681), která vrátí data a chybu `http_500`. Režim `ostre`.

**Požadovaný assert contract:** Stav z [`_stav`](#symbol-48806daab85b8b77) je beze změny, `zmeneno` 0 a `nelze_overit` obsahuje jen testovacího uživatele.

**Meze:** Jiné druhy chyb test nepokrývá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-5724cb89eba31a6f"></a>
#### 12. O111: opravený řádek už sync nezamyká

**ID:** `SYMBOL-5724cb89eba31a6f` · **Funkce:** `321–330` · **Původní název:** `test_o111_sync_po_oprave_radek_uz_nezamyka`

**Příprava:** Dva záznamy jako `SimpleNamespace`: skóre 77 se zálohou 77 a připraveností 77, a skóre 83 bez zálohy s připraveností 83. Volá `oss._is_legacy_readiness_score`.

**Požadovaný assert contract:** První záznam vrátí False, druhý True.

**Meze:** Jen tyto dva záznamy. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-dbae868f62868f7c"></a>
#### 13. O112: první „není“ teď – zpětně nic neoznačí

**ID:** `SYMBOL-dbae868f62868f7c` · **Funkce:** `356–364` · **Původní název:** `test_o112_senzor_neni_poprve_ted_zpetne_nic_neoznaci`

**Příprava:** Guard `libre_linkup`, 12h graf z [`_graf_12h`](#symbol-80e286edfbb86b47), `SensorState` se senzorem nepřítomným od `NOW`; `guard.evaluate`.

**Požadovaný assert contract:** Příznaků je tolik jako měření a příznaky kromě posledního jsou `None`.

**Meze:** Poslední příznak test nečte. Docstring popisuje stav před opravou. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-85c7f996db7277b7"></a>
#### 14. O112: označí se jen měření od prvního „není“

**ID:** `SYMBOL-85c7f996db7277b7` · **Funkce:** `367–374` · **Původní název:** `test_o112_oznaci_se_jen_mereni_od_prvniho_neni`

**Příprava:** Stejný guard a graf z [`_graf_12h`](#symbol-80e286edfbb86b47); senzor nepřítomný od hodiny před `NOW`.

**Požadovaný assert contract:** Příznak `FLAG_SENSOR_INACTIVE` mají přesně měření s časem od okamžiku „není“ včetně.

**Meze:** Jen jeden okamžik a hodnoty kolem 7,2. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-f62ba19ca8bbb2fb"></a>
#### 15. O112: bez známého okamžiku se zpětně neoznačuje

**ID:** `SYMBOL-f62ba19ca8bbb2fb` · **Funkce:** `377–382` · **Původní název:** `test_o112_bez_znameho_okamziku_se_zpetne_neoznacuje`

**Příprava:** Stav senzoru z `guard.libre_sensor_state` pro prázdný slovník a `NOW`; graf z [`_graf_12h`](#symbol-80e286edfbb86b47).

**Požadovaný assert contract:** `FLAG_SENSOR_INACTIVE` mezi příznaky není.

**Meze:** Co `libre_sensor_state` vrátí, test nečte. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-48667765fd95c42b"></a>
#### 16. O112: hypoglykémie se po „není“ neoznačí

**ID:** `SYMBOL-48667765fd95c42b` · **Funkce:** `385–392` · **Původní název:** `test_o112_hypo_po_prvnim_neni_se_nikdy_neoznaci`

**Příprava:** Dvě měření třídy [`R`](#symbol-808d0208b1ee0f40) po okamžiku „není“: 3,2 a 8,0; senzor nepřítomný od hodiny před `NOW`.

**Požadovaný assert contract:** Příznaky jsou `None` a `FLAG_SENSOR_INACTIVE`.

**Meze:** Jen jedna hypoglykemická hodnota. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-8b5ff32482c32dfa"></a>
#### 17. O112 poller: zapamatuje první „není“ a drží ho

**ID:** `SYMBOL-8b5ff32482c32dfa` · **Funkce:** `470–490` · **Původní název:** `test_o112_poller_zapamatuje_prvni_neni_a_drzi_ho`

**Příprava:** Poller z [`_poller`](#symbol-c8b5f5559ce05c26) nad [`_FakeConn`](#symbol-7f67dbcdcb941842) bez senzoru a se třemi staršími měřeními (6, 3 a 1 h zpět); `sync_from_db` přes `asyncio.run`. Potom druhý poller nad stejným spojením s měřením navíc minutu po prvním „není“.

**Požadovaný assert contract:** První běh vrátí `status` `ok`, `sensor_absent_since` je nastavené a od aktuálního času se liší o méně než 60 s a poslední zápis atrapy [`_FakeGlucoseService`](#symbol-880c4da39dada4a5) má tři příznaky `None`. Po druhém běhu je `sensor_absent_since` stejné a příznaky jsou tři `None` a `FLAG_SENSOR_INACTIVE`.

**Meze:** Komentář na ř. 485 mluví o dalším tiku o 5 min později; kód druhý běh spouští hned bez posunu času. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-b0720a8df77bd290"></a>
#### 18. O112 poller: při chybě /graph 4xx se čas přesto uloží

**ID:** `SYMBOL-b0720a8df77bd290` · **Funkce:** `493–502` · **Původní název:** `test_o112_poller_neni_a_graph_4xx_cas_se_presto_ulozi`

**Příprava:** Poller z [`_poller`](#symbol-c8b5f5559ce05c26) nad [`_FakeConn`](#symbol-7f67dbcdcb941842) bez senzoru, bez měření a s `/graph` vyhazujícím `llu._LluError` (`graph_http_400`).

**Požadovaný assert contract:** `status` je `no_sensor_no_graph`, `sensor_absent_since` je nastavené a atrapa databáze polleru zaznamenala aspoň jeden `commit`.

**Meze:** Že commit proběhl před `/graph`, test z pořadí nekontroluje. Vazba: bez CALC karty (případ kontroluje plánování, pořadí kroků nebo odolnost proti chybě, ne výpočet).

<a id="symbol-a56bdbc071456012"></a>
#### 19. O112 poller: po návratu senzoru se čas smaže

**ID:** `SYMBOL-a56bdbc071456012` · **Funkce:** `505–514` · **Původní název:** `test_o112_poller_senzor_zpet_cas_se_smaze`

**Příprava:** [`_FakeConn`](#symbol-7f67dbcdcb941842) s `sensor_absent_since` den zpět; [`_poller`](#symbol-c8b5f5559ce05c26) se senzorem aktivovaným den zpět a jedním měřením [`R`](#symbol-808d0208b1ee0f40) před 5 min.

**Požadovaný assert contract:** `sensor_absent_since` je po běhu `None` a poslední zápis atrapy [`_FakeGlucoseService`](#symbol-880c4da39dada4a5) má jeden příznak `None`.

**Meze:** Stav běhu test nečte. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v4-20-rozhodnuti-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v4_20_rozhodnuti_2026_09_26.py` · **Umístění:** `1–514` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V4-20, rozhodnutí O110 C, O111 C a O112 B; podle něj případy na kódu před V4-20 spadly (záznam `V4-20.md` nečten). Importuje `asyncio`, `importlib.util`, `json`, `pathlib`, `dataclass`, `datetime`, `SimpleNamespace`, `Optional`, `ZoneInfo`, `pytest`, `sqlalchemy` jako `sa`, modely `LibreConnection` a `OuraDailySleep` a služby `cgm_ingest_guard` (`guard`), `libre_link_up_poller` (`llu`) a `oura_sync_service` (`oss`). Konstanty `UTC`, `_MIGRACE`, `D_SPATNA_NOC`, `D_NOVY`, `D_BEZ_DAILY`, `D_SHODA` a `NOW` nemají vlastní identitu. Fixture modul nedefinuje; asynchronní případy nemají značku `pytest.mark.asyncio` (`asyncio_mode = auto`).

<a id="symbol-14d88a763007120a"></a>
#### `_Rows`

**ID:** `SYMBOL-14d88a763007120a` · **Umístění:** `50–61` · **Role:** pomocná definice

Atrapa výsledku dotazu nad seznamem řádků: `scalars` vrátí sebe, `all` seznam a `scalar` první řádek nebo `None`. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_StrainDb`](#symbol-09a11a99315c2e05).

<a id="symbol-e98a701322e0c53a"></a>
#### `_Rows.__init__` (metoda)

**ID:** `SYMBOL-e98a701322e0c53a` · **Umístění:** `51–52` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-14d88a763007120a)

Uloží seznam řádků.

<a id="symbol-873e29addcbe2bd8"></a>
#### `_Rows.scalars` (metoda)

**ID:** `SYMBOL-873e29addcbe2bd8` · **Umístění:** `54–55` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-14d88a763007120a)

Vrátí sebe.

<a id="symbol-3b9b41983c794aa1"></a>
#### `_Rows.all` (metoda)

**ID:** `SYMBOL-3b9b41983c794aa1` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-14d88a763007120a)

Vrátí uložený seznam.

<a id="symbol-7aec4bb80140bc62"></a>
#### `_Rows.scalar` (metoda)

**ID:** `SYMBOL-7aec4bb80140bc62` · **Umístění:** `60–61` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-14d88a763007120a)

Vrátí první řádek, u prázdného seznamu `None`.

<a id="symbol-09a11a99315c2e05"></a>
#### `_StrainDb`

**ID:** `SYMBOL-09a11a99315c2e05` · **Umístění:** `64–77` · **Role:** pomocná definice

Atrapa databáze pro ranní zátěž (podle docstringu): dotaz na `oura_daily_readiness` vrátí připravenost téhož dne, jiný dotaz spánek od nejnovějšího. Výsledky balí do [`_Rows`](#symbol-14d88a763007120a). Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 1, 2, 3).

<a id="symbol-39e79b0a4dcaf3b8"></a>
#### `_StrainDb.__init__` (metoda)

**ID:** `SYMBOL-39e79b0a4dcaf3b8` · **Umístění:** `67–69` · **Role:** pomocná definice · **Vlastník:** [`_StrainDb`](#symbol-09a11a99315c2e05)

Uloží řádky spánku a seznam řádků připravenosti (výchozí prázdný).

<a id="symbol-73f14248d6431687"></a>
#### `_StrainDb.execute` (metoda)

**ID:** `SYMBOL-73f14248d6431687` · **Umístění:** `71–77` · **Role:** pomocná definice · **Vlastník:** [`_StrainDb`](#symbol-09a11a99315c2e05)

Je-li v textu dotazu `oura_daily_readiness`, vezme první parametr typu `date` a vrátí připravenost toho dne (bez data všechnu); jinak vrátí spánek seřazený podle data sestupně. Obojí v [`_Rows`](#symbol-14d88a763007120a).

<a id="symbol-f143bec6bc09d4ca"></a>
#### `_night`

**ID:** `SYMBOL-f143bec6bc09d4ca` · **Umístění:** `80–82` · **Role:** pomocná definice

Vstupy: datum a pojmenované HRV (45,0), klidový tep (55,0), odchylka teploty (0,1) a skóre (80). Vrátí `SimpleNamespace` noci se jmény polí modelu. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 1, 2, 3).

<a id="symbol-ec4308a7860791f6"></a>
#### `_today`

**ID:** `SYMBOL-ec4308a7860791f6` · **Umístění:** `85–87` · **Role:** pomocná definice

Vrátí dnešní datum v Praze přes `utils.time_utils.today_prague`. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 1, 2, 3).

<a id="symbol-5b7b50e896aa3836"></a>
#### `_strain`

**ID:** `SYMBOL-5b7b50e896aa3836` · **Umístění:** `90–97` · **Role:** pomocná definice

Vstupy: `monkeypatch` a atrapa databáze. Nahradí `resolve_user_timezone` vnořenou funkcí `_tz` a vrátí výsledek `calculate_morning_strain` pro uživatele 1 spuštěný přes `asyncio.run`. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 1, 2, 3).

<a id="symbol-f36ce67f7a028ff0"></a>
#### `_strain._tz` (vnořená funkce)

**ID:** `SYMBOL-f36ce67f7a028ff0` · **Umístění:** `93–94` · **Role:** pomocná definice · **Vlastník:** [`_strain`](#symbol-5b7b50e896aa3836)

Náhrada zóny uživatele: vrátí `Europe/Prague`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_strain`) na ř. 96.

<a id="symbol-49b85b37809bffa1"></a>
#### `_migrace`

**ID:** `SYMBOL-49b85b37809bffa1` · **Umístění:** `149–155` · **Role:** pomocná definice

Chybí-li soubor migrace 0093, případ selže (`pytest.fail`, podle hlášky se nesmí přeskočit); jinak modul migrace načte přes `importlib` a vrátí ho. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 5, 7).

<a id="symbol-fdbe85a572a92ec8"></a>
#### `test_migrace_0093_upgrade_downgrade_idempotentni._beh` (vnořená funkce)

**ID:** `SYMBOL-fdbe85a572a92ec8` · **Umístění:** `187–191` · **Role:** pomocná definice · **Vlastník:** [případ 9.7 `test_migrace_0093_upgrade_downgrade_idempotentni`](#symbol-a36dfecc795fa0b1)

Vstupy: synchronní spojení a seznam kroků. V kontextu Alembic `Operations` postupně zavolá zadané funkce migrace. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 198, 201.

<a id="symbol-a0e9e442501fc0f7"></a>
#### `test_migrace_0093_upgrade_downgrade_idempotentni._sloupce` (vnořená funkce)

**ID:** `SYMBOL-a0e9e442501fc0f7` · **Umístění:** `193–196` · **Role:** pomocná definice · **Vlastník:** [případ 9.7 `test_migrace_0093_upgrade_downgrade_idempotentni`](#symbol-a36dfecc795fa0b1)

Vstup: synchronní spojení. Vrátí množiny jmen sloupců tabulek `oura_daily_sleep` a `libre_connections`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 199, 202.

<a id="symbol-77b99febfceef570"></a>
#### `_skript`

**ID:** `SYMBOL-77b99febfceef570` · **Umístění:** `214–219` · **Role:** pomocná definice

Chybí-li `scripts/oprava_oura_skore_spanku.py`, případ selže; jinak skript importuje a vrátí. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 8, 9, 10, 11).

<a id="symbol-8ce61a5de22dd7ce"></a>
#### `_seed_oura`

**ID:** `SYMBOL-8ce61a5de22dd7ce` · **Umístění:** `228–234` · **Role:** pomocná definice

Vstupy: session a uživatel. Uloží čtyři dny spánku (20.–23. 9. 2026) se skóre 83, 74, 90 a 77 a připraveností 83, 80, 90 a 77 v `raw_json`. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 8, 9, 10, 11).

<a id="symbol-4ec23d8f5b4ab9d0"></a>
#### `_fetch_ok`

**ID:** `SYMBOL-4ec23d8f5b4ab9d0` · **Umístění:** `237–244` · **Role:** pomocná definice

Vstup: slovník skóre podle dne. Vrátí vnořenou funkci `fetch` se seznamem volání v atributu `calls`. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 8, 9, 10).

<a id="symbol-ef66dcdc9852db97"></a>
#### `_fetch_ok.fetch` (vnořená funkce)

**ID:** `SYMBOL-ef66dcdc9852db97` · **Umístění:** `240–242` · **Role:** pomocná definice · **Vlastník:** [`_fetch_ok`](#symbol-4ec23d8f5b4ab9d0)

Zapíše volání (uživatel, začátek, konec) a vrátí kopii slovníku skóre a `None` jako chybu. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_fetch_ok`) na ř. 243, 244.

<a id="symbol-48806daab85b8b77"></a>
#### `_stav`

**ID:** `SYMBOL-48806daab85b8b77` · **Umístění:** `247–251` · **Role:** pomocná definice

Vstupy: session a uživatel. Vrátí slovník den → (skóre, záložní skóre) ze sloupců `oura_daily_sleep` seřazených podle data. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 8, 9, 10, 11).

<a id="symbol-f917f79c95a06681"></a>
#### `test_o111_chyba_oury_nic_neprepise.fetch` (vnořená funkce)

**ID:** `SYMBOL-f917f79c95a06681` · **Umístění:** `312–313` · **Role:** pomocná definice · **Vlastník:** [případ 9.11 `test_o111_chyba_oury_nic_neprepise`](#symbol-0c4037020eea93ef)

Náhrada stažení: vrátí skóre 58 pro špatnou noc a chybu `http_500`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 11) na ř. 315.

<a id="symbol-808d0208b1ee0f40"></a>
#### `R`

**ID:** `SYMBOL-808d0208b1ee0f40` · **Umístění:** `341–344` · **Role:** pomocná definice

Datová třída měření: hodnota, čas a volitelná surová hodnota. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 16, 17, 19); dále helper [`_graf_12h`](#symbol-80e286edfbb86b47).

<a id="symbol-80e286edfbb86b47"></a>
#### `_graf_12h`

**ID:** `SYMBOL-80e286edfbb86b47` · **Umístění:** `347–353` · **Role:** pomocná definice

Vstupy: hodnota (7,2), krok (15 min) a začátek (výchozí 6:00 dne `NOW`). Vrátí měření [`R`](#symbol-808d0208b1ee0f40) od začátku do `NOW` po kroku; hodnoty střídají 7,2 a 7,3 a surové 130 a 131 (podle docstringu modelová situace 6:00–18:00). Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 13, 14, 15).

<a id="symbol-7f67dbcdcb941842"></a>
#### `_FakeConn`

**ID:** `SYMBOL-7f67dbcdcb941842` · **Umístění:** `397–409` · **Role:** pomocná definice

Atrapa spojení LibreLinkUp: uživatel 1, aktivní, náhradní šifrované údaje, region `api-eu.libreview.io`, pacient `patient-1`, pole senzoru a `sensor_absent_since` prázdné. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 17, 18, 19).

<a id="symbol-ff126d701daf229d"></a>
#### `_FakeConn.__init__` (metoda)

**ID:** `SYMBOL-ff126d701daf229d` · **Umístění:** `398–409` · **Role:** pomocná definice · **Vlastník:** [`_FakeConn`](#symbol-7f67dbcdcb941842)

Nastaví popsaná pole instance.

<a id="symbol-45b181cbcc194bb3"></a>
#### `_FakeDb`

**ID:** `SYMBOL-45b181cbcc194bb3` · **Umístění:** `412–420` · **Role:** pomocná definice

Atrapa session: počítá `commit` a `rollback` nic nedělá. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_poller`](#symbol-c8b5f5559ce05c26).

<a id="symbol-08f02013e8f90ab1"></a>
#### `_FakeDb.__init__` (metoda)

**ID:** `SYMBOL-08f02013e8f90ab1` · **Umístění:** `413–414` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-45b181cbcc194bb3)

Nastaví počítadlo `commits` na 0.

<a id="symbol-2e65eba436ca5375"></a>
#### `_FakeDb.commit` (metoda)

**ID:** `SYMBOL-2e65eba436ca5375` · **Umístění:** `416–417` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-45b181cbcc194bb3)

Zvýší počítadlo `commits`.

<a id="symbol-0de94afe20745d9c"></a>
#### `_FakeDb.rollback` (metoda)

**ID:** `SYMBOL-0de94afe20745d9c` · **Umístění:** `419–420` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-45b181cbcc194bb3)

Vrátí `None`.

<a id="symbol-880c4da39dada4a5"></a>
#### `_FakeGlucoseService`

**ID:** `SYMBOL-880c4da39dada4a5` · **Umístění:** `423–431` · **Role:** pomocná definice

Atrapa služby glykémií: atribut třídy `calls` sbírá seznamy příznaků kvality z volání `create_batch`. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 17, 19); dále helper [`_poller`](#symbol-c8b5f5559ce05c26).

<a id="symbol-4c525d3554d06ef9"></a>
#### `_FakeGlucoseService.__init__` (metoda)

**ID:** `SYMBOL-4c525d3554d06ef9` · **Umístění:** `426–427` · **Role:** pomocná definice · **Vlastník:** [`_FakeGlucoseService`](#symbol-880c4da39dada4a5)

Přijme session a nic neuloží.

<a id="symbol-050d4c2764f916fa"></a>
#### `_FakeGlucoseService.create_batch` (metoda)

**ID:** `SYMBOL-050d4c2764f916fa` · **Umístění:** `429–431` · **Role:** pomocná definice · **Vlastník:** [`_FakeGlucoseService`](#symbol-880c4da39dada4a5)

Připojí do `calls` seznam příznaků (nebo prázdný) a vrátí počet položek, 0 a prázdný seznam.

<a id="symbol-c8b5f5559ce05c26"></a>
#### `_poller`

**ID:** `SYMBOL-c8b5f5559ce05c26` · **Umístění:** `434–467` · **Role:** pomocná definice

Vstupy: `monkeypatch`, spojení a pojmenované senzor, položky a volitelná výjimka grafu. Vytvoří `LibreLinkUpPoller` nad [`_FakeDb`](#symbol-45b181cbcc194bb3) s náhradním klíčem a nahradí jeho čtení spojení, zóny, dešifrování, přihlášení, seznamu lidí, grafu a převodu grafu; `llu.GlucoseService` nahradí [`_FakeGlucoseService`](#symbol-880c4da39dada4a5) a vyprázdní cache přihlášení. Vrátí poller. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 17, 18, 19).

<a id="symbol-553d7991c8479cc1"></a>
#### `_poller._get_connection` (vnořená funkce)

**ID:** `SYMBOL-553d7991c8479cc1` · **Umístění:** `437–438` · **Role:** pomocná definice · **Vlastník:** [`_poller`](#symbol-c8b5f5559ce05c26)

Vrátí předané spojení. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_poller`) na ř. 458.

<a id="symbol-a7836b0553fd02b8"></a>
#### `_poller._user_tz` (vnořená funkce)

**ID:** `SYMBOL-a7836b0553fd02b8` · **Umístění:** `440–441` · **Role:** pomocná definice · **Vlastník:** [`_poller`](#symbol-c8b5f5559ce05c26)

Vrátí zónu `Europe/Prague`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_poller`) na ř. 459.

<a id="symbol-aad1f53b388b4e63"></a>
#### `_poller._login` (vnořená funkce)

**ID:** `SYMBOL-aad1f53b388b4e63` · **Umístění:** `443–445` · **Role:** pomocná definice · **Vlastník:** [`_poller`](#symbol-c8b5f5559ce05c26)

Vrátí `llu._LluSession` s náhradním tokenem a účtem, předaným hostitelem a platností o hodinu delší. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_poller`) na ř. 461.

<a id="symbol-60717cc687f5fd65"></a>
#### `_poller._get_connections` (vnořená funkce)

**ID:** `SYMBOL-60717cc687f5fd65` · **Umístění:** `447–451` · **Role:** pomocná definice · **Vlastník:** [`_poller`](#symbol-c8b5f5559ce05c26)

Vrátí slovník s `patientId` `patient-1` a, je-li senzor zadán, s klíčem `sensor`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_poller`) na ř. 462.

<a id="symbol-b8950d3c663161b6"></a>
#### `_poller._get_graph` (vnořená funkce)

**ID:** `SYMBOL-b8950d3c663161b6` · **Umístění:** `453–456` · **Role:** pomocná definice · **Vlastník:** [`_poller`](#symbol-c8b5f5559ce05c26)

Je-li zadaná výjimka grafu, vyhodí ji; jinak vrátí prázdný slovník. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_poller`) na ř. 463.

## Modul 10: `test_v4_pizza_o102_o103_2026_09_26.py`

**Zdroj:** `backend/tests/test_v4_pizza_o102_o103_2026_09_26.py`

Serverový modul V4-PIZZA provádí podle docstringu rozhodnutí O102 B a O103 B k pizza efektu: cesta „z tvých druhých dávek“ počítá každý vyhodnocený večer s druhou dávkou bez ohledu na tvar křivky CGM (dosavadní brána pro tuto cestu zrušena) a čas připomínky bere obvyklý čas druhých dávek bez −15 min; vrchol CGM − 15 platí jen bez druhých dávek. Velikost druhé dávky, prahy detekce, návrh dávky a cesta z čisté křivky (O94 B) se podle něj nemění. Výpis přestavby historie (DK11) má ukázat stav před a po, příčinu a označit změnu čísla druhé dávky. Případy volají `mps._detect_from_protocols` a skript `prestavba_historie_jidel` (`prestavba`, `_zmena_cisla`, `_REZIMY_PIZZY`). Produkční kód se zde nečetl. Večery skládá [`_vecer`](#symbol-32994019ae29f6da) s křivkami [`_vratila_se`](#symbol-040a382c7214c6d5), [`_nevratila_se`](#symbol-01f7b4e1c48a8bec) a [`_pizza_vrchol_150`](#symbol-5c2071c50dfe9596); podle komentáře jsou pomůcky stejné jako v `test_o94_pizza_krivka_2026_09_26` (nečteno). Čísla jsou podle docstringu testovací. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy mají značku `pytest.mark.asyncio`; poslední případ je synchronní.

### Dohledatelné test cases

<a id="symbol-4d692fc7ee48a0dc"></a>
#### 1. O102: pět večerů, tři bez návratu – nabídka 2 U

**ID:** `SYMBOL-4d692fc7ee48a0dc` · **Funkce:** `128–148` · **Dekorátor:** ř. 127 · **Původní název:** `test_o102_pet_vecheru_tri_bez_navratu_nabidka_2u`

**Příprava:** Dva večery s křivkou [`_vratila_se`](#symbol-040a382c7214c6d5) a tři s [`_nevratila_se`](#symbol-01f7b4e1c48a8bec) (2 až 6 dní zpět, [`_den`](#symbol-90abb8d08a014b2b)), druhá dávka v 90. minutě (vše [`_vecer`](#symbol-32994019ae29f6da)), vždy 2,0 U. `_detect_from_protocols` pro položku.

**Požadovaný assert contract:** `protocol_count` 5, `protocols_with_second_dose` 5, `frequency` `5/5`, `detected` True, `avg_second_dose` 2,0 U, `second_dose_sample_count` 5, `avg_second_rise_time_min` `None`, `avg_second_delay_min` 90 a `suggested_notification_delay_min` 90.

**Meze:** Stav před O102 (2/5, bez nabídky) uvádí jen docstring; dokládá ho až případ 7. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-4ba64e13fc448ef2"></a>
#### 2. O102: večer bez CGM se do dávek počítá

**ID:** `SYMBOL-4ba64e13fc448ef2` · **Funkce:** `152–164` · **Dekorátor:** ř. 151 · **Původní název:** `test_o102_vecer_bez_cgm_se_do_davek_pocita`

**Příprava:** Tři večery 2 až 4 dny zpět ([`_den`](#symbol-90abb8d08a014b2b), [`_vecer`](#symbol-32994019ae29f6da)) bez čtení CGM po jídle (prázdné minuty; zůstane jen bod 2 min před jídlem z [`_vratila_se`](#symbol-040a382c7214c6d5)) s druhou dávkou 1,5 U v 75. minutě.

**Požadovaný assert contract:** `protocols_with_second_dose` 3, `detected` True, `avg_second_dose` 1,5 U a `suggested_notification_delay_min` 75.

**Meze:** Docstring popisuje stav před opravou (0/3); test ho nedokládá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-2d3f5804a629543c"></a>
#### 3. O102 stráž: velikost, průměr a porce

**ID:** `SYMBOL-2d3f5804a629543c` · **Funkce:** `168–181` · **Dekorátor:** ř. 167 · **Původní název:** `test_o102_straz_velikost_prumer_a_porce`

**Příprava:** Tři večery s křivkou [`_vratila_se`](#symbol-040a382c7214c6d5) ([`_den`](#symbol-90abb8d08a014b2b), [`_vecer`](#symbol-32994019ae29f6da)) s druhými dávkami 2,0, 3,0 a 1,0 U v 90. minutě. Detekce bez násobku a s `portion_multiplier` 1,5 a `catalog_portion_value` 1,0.

**Požadovaný assert contract:** Bez násobku `protocols_with_second_dose` 3 a `avg_second_dose` 2,0 U; s násobkem `avg_second_dose` 3,0 U a `second_dose_basis` `scaled_to_portion`.

**Meze:** Že případ prošel i před opravou, tvrdí jen docstring. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-b328bbf15ceb800c"></a>
#### 4. O102 stráž: jiné jídlo v okně dávky večer dál vyřadí

**ID:** `SYMBOL-b328bbf15ceb800c` · **Funkce:** `185–197` · **Dekorátor:** ř. 184 · **Původní název:** `test_o102_straz_jine_jidlo_v_okne_davky_dal_vyradi`

**Příprava:** Tři večery 2 až 4 dny zpět: nejdřív svačina 60 minut po večeři ([`_jidlo`](#symbol-c7dd2758db5fb411)), pak večer s křivkou [`_nevratila_se`](#symbol-01f7b4e1c48a8bec) a druhou dávkou 2,0 U v 75. minutě ([`_den`](#symbol-90abb8d08a014b2b), [`_vecer`](#symbol-32994019ae29f6da)).

**Požadovaný assert contract:** `protocols_with_second_dose` 0 a `avg_second_dose` `None`.

**Meze:** Podle komentáře jsou vyhodnocené jen večeře; svačiny protokol nemají. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-e2ea4ef19af33ead"></a>
#### 5. O103: obvyklý čas 60 min má přednost před vrcholem 150

**ID:** `SYMBOL-e2ea4ef19af33ead` · **Funkce:** `205–218` · **Dekorátor:** ř. 204 · **Původní název:** `test_o103_obvykly_cas_60_ma_prednost_pred_vrcholem_150`

**Příprava:** Tři večery s křivkou [`_pizza_vrchol_150`](#symbol-5c2071c50dfe9596), CGM po 10 minutách 0 až 240 a druhou dávkou 2,0 U v 60. minutě ([`_den`](#symbol-90abb8d08a014b2b), [`_vecer`](#symbol-32994019ae29f6da)).

**Požadovaný assert contract:** `avg_second_rise_time_min` 150, `avg_second_delay_min` 60, `avg_second_dose` 2,0 U a `suggested_notification_delay_min` 60.

**Meze:** Medián času, o kterém mluví docstring, se při shodných časech nerozliší od průměru. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-84dc77130d252bcf"></a>
#### 6. O103 stráž: bez druhých dávek vrchol minus 15

**ID:** `SYMBOL-84dc77130d252bcf` · **Funkce:** `222–236` · **Dekorátor:** ř. 221 · **Původní název:** `test_o103_straz_bez_druhych_davek_vrchol_minus_15`

**Příprava:** Tři večery s křivkou [`_pizza_vrchol_150`](#symbol-5c2071c50dfe9596) po 10 minutách bez druhé dávky ([`_den`](#symbol-90abb8d08a014b2b), [`_vecer`](#symbol-32994019ae29f6da)).

**Požadovaný assert contract:** `detected` True, `frequency` `3/3`, `avg_second_rise_time_min` 150, `avg_second_rise_magnitude` 2,7, `protocols_with_second_dose` 0, `avg_second_dose` `None` a `suggested_notification_delay_min` 135.

**Meze:** Jen jeden tvar křivky. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-d4baf12e2adb1402"></a>
#### 7. Režim „před V4-PIZZA“ dává dřívější čísla

**ID:** `SYMBOL-d4baf12e2adb1402` · **Funkce:** `244–258` · **Dekorátor:** ř. 243 · **Původní název:** `test_rezim_pred_v4_pizza_je_dnesni`

**Příprava:** Dva večery s křivkou [`_vratila_se`](#symbol-040a382c7214c6d5) a tři s [`_nevratila_se`](#symbol-01f7b4e1c48a8bec) (2 až 6 dní zpět, [`_den`](#symbol-90abb8d08a014b2b)), druhá dávka v 90. minutě (vše [`_vecer`](#symbol-32994019ae29f6da)), vždy 2,0 U. Detekce s `_brana_davek_z_krivky=True` a `_cas_z_vrcholu_prednost=True`.

**Požadovaný assert contract:** `frequency` `2/5`, `detected` False, `protocols_with_second_dose` 2 a `suggested_notification_delay_min` 75 (podle komentáře 90 − 15).

**Meze:** Model O103 (135) z docstringu tento případ nepočítá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-ce67432ba01c6341"></a>
#### 8. Přestavba nanečisto vypíše O102, O103 a změnu čísla

**ID:** `SYMBOL-ce67432ba01c6341` · **Funkce:** `266–295` · **Dekorátor:** ř. 265 · **Původní název:** `test_prestavba_vypise_o102_o103_a_zmenu_cisla`

**Příprava:** Dva večery s křivkou [`_vratila_se`](#symbol-040a382c7214c6d5) a tři s [`_nevratila_se`](#symbol-01f7b4e1c48a8bec) (2 až 6 dní zpět, [`_den`](#symbol-90abb8d08a014b2b)), druhá dávka v 90. minutě (vše [`_vecer`](#symbol-32994019ae29f6da)); „vrátila se“ s 2,0 U, „bez návratu“ s 3,0 U; `commit`. `skript.prestavba` nanečisto bez zálohy se sběrem výpisu.

**Požadovaný assert contract:** Pod `o94` je jediná změna: před `detected` False, po True, dávka po 2,6 U, zpoždění po 90 min, mezi příčinami `O102`, `pricina_o94` False a `zmena_cisla` existuje s `chyba` False. Výpis obsahuje `O102` a `NE → ANO` a neobsahuje značku zákazu.

**Meze:** Přesné znění výpisu test nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výpis nebo zálohu jednorázového skriptu, ne výpočet).

<a id="symbol-9374e6dcf286ba45"></a>
#### 9. Změna čísla při stejné nabídce se vypíše

**ID:** `SYMBOL-9374e6dcf286ba45` · **Funkce:** `299–325` · **Dekorátor:** ř. 298 · **Původní název:** `test_prestavba_zmena_cisla_pri_stejne_nabidce_se_vypise`

**Příprava:** Tři večery [`_vratila_se`](#symbol-040a382c7214c6d5) s 2,0 U a dva [`_nevratila_se`](#symbol-01f7b4e1c48a8bec) s 4,0 U v 90. minutě ([`_den`](#symbol-90abb8d08a014b2b), [`_vecer`](#symbol-32994019ae29f6da)); `commit`; přestavba nanečisto se sběrem výpisu.

**Požadovaný assert contract:** Jediná změna: dávka před 2,0 U a po 2,8 U, zpoždění před 75 a po 90 min, příčiny zahrnují `O102` i `O103`, `zmena_cisla.chyba` False a text změny obsahuje `3 → 5`. Výpis obsahuje `číslo druhé dávky` a `O102`.

**Meze:** Docstring (ř. 300) říká, že nabídka i čas jsou stejné, assert na ř. 320 ale požaduje změnu zpoždění z 75 na 90 minut a ř. 321 příčinu `O103`; stejnou nabídku uvádí jen název a docstring, `detected` tento případ nekontroluje. Platí kód. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje výpis nebo zálohu jednorázového skriptu, ne výpočet).

<a id="symbol-5ebe125269d70f85"></a>
#### 10. Nevysvětlená změna čísla je ve výpisu chyba (čistá funkce)

**ID:** `SYMBOL-5ebe125269d70f85` · **Funkce:** `328–350` · **Původní název:** `test_vypis_nevysvetlena_zmena_cisla_je_chyba`

**Příprava:** Stavy režimů z vnořené [`test_vypis_nevysvetlena_zmena_cisla_je_chyba.z`](#symbol-cf88ce67e267c530); `skript._zmena_cisla` se stavem před (2,0 U, 3 večery, 75 min).

**Požadovaný assert contract:** Když O102 změní číslo spolu s počtem večerů (3 → 5), `chyba` je False a text obsahuje `3 → 5`. Když číslo změní až vrstva O103, `chyba` je True a text obsahuje `O103`. Když ho O102 změní bez změny počtu večerů, `chyba` je True a text obsahuje `O102`. Při stejných stavech `_REZIMY_PIZZY` vrátí `None`.

**Meze:** Jen tyto čtyři kombinace. Vazba: bez CALC karty (případ kontroluje výpis nebo zálohu jednorázového skriptu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-v4-pizza-o102-o103-2026-09-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v4_pizza_o102_o103_2026_09_26.py` · **Umístění:** `1–350` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V4-PIZZA, rozhodnutí O102 B a O103 B, co zůstává beze změny a výpis DK11; hvězdička značí případy, které na kódu před V4-PIZZA spadly (záznam `V4-PIZZA.md` nečten). Importuje `uuid`, `datetime`, `pytest`, `select`, `meal_protocol_service` jako `mps` a modely glykémie, dávky, události a protokolu. Konstanta `DEXCOM` nemá vlastní identitu. Fixture modul nedefinuje; asynchronní případy mají značku `pytest.mark.asyncio`.

<a id="symbol-90abb8d08a014b2b"></a>
#### `_den`

**ID:** `SYMBOL-90abb8d08a014b2b` · **Umístění:** `47–49` · **Role:** pomocná definice

Vstupy: dny zpět a hodina (výchozí 18). Vrátí čas o tolik dní zpět v dané celé hodině UTC. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-c7dd2758db5fb411"></a>
#### `_jidlo`

**ID:** `SYMBOL-c7dd2758db5fb411` · **Umístění:** `52–60` · **Role:** pomocná definice

Vstupy: session, uživatel, položka, čas a porce (výchozí 1,0). Uloží `MealEvent` se zdrojem `mobile` a vrátí ji. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 4); dále helper [`_vecer`](#symbol-32994019ae29f6da).

<a id="symbol-6e1233926af1aac4"></a>
#### `_davka`

**ID:** `SYMBOL-6e1233926af1aac4` · **Umístění:** `63–68` · **Role:** pomocná definice

Vstupy: session, uživatel, množství, čas a volitelná událost. Přidá `InsulinDose` rychlého inzulinu ze zdroje `novopen6` s `is_prime` False; bez `flush`. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používá ho helper [`_vecer`](#symbol-32994019ae29f6da).

<a id="symbol-dc761ca8b469d6ac"></a>
#### `_cgm`

**ID:** `SYMBOL-dc761ca8b469d6ac` · **Umístění:** `71–75` · **Role:** pomocná definice

Vstupy: session, uživatel, čas, hodnota a zdroj (výchozí `dexcom_g7`). Přidá `GlucoseReading` s hodnotou zaokrouhlenou na dvě desetinná místa; bez `flush`. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používá ho helper [`_vecer`](#symbol-32994019ae29f6da).

<a id="symbol-346a9f0635a155c1"></a>
#### `_lin`

**ID:** `SYMBOL-346a9f0635a155c1` · **Umístění:** `78–82` · **Role:** pomocná definice

Vstupy: minuta a seznam bodů (minuta, hodnota). Vrátí lineární interpolaci v úseku, kam minuta padne; za posledním bodem jeho hodnotu. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používají ho helpery [`_nevratila_se`](#symbol-01f7b4e1c48a8bec), [`_pizza_vrchol_150`](#symbol-5c2071c50dfe9596), [`_vratila_se`](#symbol-040a382c7214c6d5).

<a id="symbol-32994019ae29f6da"></a>
#### `_vecer`

**ID:** `SYMBOL-32994019ae29f6da` · **Umístění:** `85–104` · **Role:** pomocná definice

Vstupy: session, uživatel, položka, čas, křivka, minuty CGM (výchozí 3 až 238 po pěti), volitelná druhá dávka (minuta, U) a porce. Podle docstringu večeře s 5,0 U k jídlu ([`_jidlo`](#symbol-c7dd2758db5fb411), [`_davka`](#symbol-6e1233926af1aac4)), volitelně nepřiřazená druhá dávka, bod CGM 2 min před jídlem a body v zadaných minutách ([`_cgm`](#symbol-dc761ca8b469d6ac)); po `build_protocol` protokol načte, označí `outcome_evaluated` True a vrátí. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-040a382c7214c6d5"></a>
#### `_vratila_se`

**ID:** `SYMBOL-040a382c7214c6d5` · **Umístění:** `109–110` · **Role:** pomocná definice

Křivka přes [`_lin`](#symbol-346a9f0635a155c1): 6,0 → 10,0 (60.) → 6,5 (120.) → 7,0 (240.); podle komentáře se glykémie vrátila k výchozí a druhý vzestup chybí. Podle výskytu jména ve zdroji ho používá 6 z 10 případů modulu (č. 1, 2, 3, 7, 8, 9).

<a id="symbol-01f7b4e1c48a8bec"></a>
#### `_nevratila_se`

**ID:** `SYMBOL-01f7b4e1c48a8bec` · **Umístění:** `114–115` · **Role:** pomocná definice

Křivka přes [`_lin`](#symbol-346a9f0635a155c1): 6,0 → 10,0 (60.) → 8,5 (120.) → 8,0 (240.); podle komentáře glykémie neklesla zpět. Podle výskytu jména ve zdroji ho používá 5 z 10 případů modulu (č. 1, 4, 7, 8, 9).

<a id="symbol-5c2071c50dfe9596"></a>
#### `_pizza_vrchol_150`

**ID:** `SYMBOL-5c2071c50dfe9596` · **Umístění:** `119–120` · **Role:** pomocná definice

Křivka přes [`_lin`](#symbol-346a9f0635a155c1): 6,0 → 9,0 (40.) → 6,3 (100.) → 9,0 (150.) → 8,0 (240.); čistá pizza s druhým vrcholem ve 150. minutě. Podle výskytu jména ve zdroji ho používají 2 z 10 případů modulu (č. 5, 6).

<a id="symbol-cf88ce67e267c530"></a>
#### `test_vypis_nevysvetlena_zmena_cisla_je_chyba.z` (vnořená funkce)

**ID:** `SYMBOL-cf88ce67e267c530` · **Umístění:** `334–336` · **Role:** pomocná definice · **Vlastník:** [případ 10.10 `test_vypis_nevysvetlena_zmena_cisla_je_chyba`](#symbol-5ebe125269d70f85)

Vstupy: dávka, počet večerů, detekce (True) a zpoždění (90). Vrátí slovník stavu režimu s názvem `X`, četností „n/5“ a příznakem ručního zadání False. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 338, 339, 340, 342, 343, 344, 346, 347, 348, 350.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce, vnořené třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; vlastníkem je nejbližší obalující případ, helper nebo metoda (lambda v helperu nebo metodě má roli `NESTED_SETUP_OR_HELPER_CALLBACK`).

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-130cbfb4b4d8dc89"></a>`SYMBOL-130cbfb4b4d8dc89` · 71 | `test_c21_insulin_doses_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje.lambda#1`, podmínka čekání pro `_wait_for` (ř. 71) | [případ 3.1 `test_c21_insulin_doses_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-13a6db8161307a28) | Vrátí, zda atrapa IOB zaznamenala aspoň jedno volání. |
| <a id="symbol-560be38e79353871"></a>`SYMBOL-560be38e79353871` · 82 | `test_c21_insulin_doses_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje.lambda#2`, podmínka čekání pro `_wait_for` (ř. 82) | [případ 3.1 `test_c21_insulin_doses_spusti_prepocet_a_chyba_prepoctu_davku_neblokuje`](#symbol-13a6db8161307a28) | Vrátí, zda uživatel už není v mutexu přepočtu. |
| <a id="symbol-23e58c97b94c618c"></a>`SYMBOL-23e58c97b94c618c` · 126 | `bez_prepoctu.lambda#1`, náhrada `schedule_iob_recalc_after_dose_save` přes `monkeypatch.setattr` | [helper modulu 3 `bez_prepoctu`](#symbol-d00b13136dab810f) | Přijme libovolné argumenty a vrátí `None`, takže se žádný přepočet nenaplánuje. |
| <a id="symbol-bc28f7bfbf46a16a"></a>`SYMBOL-bc28f7bfbf46a16a` · 257 | `test_bod1_skript_ostre_slouci_do_nejnovejsiho_s_archivem.lambda#1`, parametr `vypis` prvního ostrého běhu skriptu (ř. 257) | [případ 4.6 `test_bod1_skript_ostre_slouci_do_nejnovejsiho_s_archivem`](#symbol-c0e168fc8e222c2b) | Přijme libovolné argumenty a vrátí `None`; výpis se zahodí. |
| <a id="symbol-9afa8d4119a3613a"></a>`SYMBOL-9afa8d4119a3613a` · 280 | `test_bod1_skript_ostre_slouci_do_nejnovejsiho_s_archivem.lambda#2`, parametr `vypis` druhého ostrého běhu skriptu (ř. 280) | [případ 4.6 `test_bod1_skript_ostre_slouci_do_nejnovejsiho_s_archivem`](#symbol-c0e168fc8e222c2b) | Přijme libovolné argumenty a vrátí `None`; výpis se zahodí. |
| <a id="symbol-a100c3aa45181aa6"></a>`SYMBOL-a100c3aa45181aa6` · 159 | `test_smycka_tydenni_prestavby_bere_zamek.lambda#1`, náhrada `scheduler_stopping` přes `monkeypatch.setattr` | [případ 5.2 `test_smycka_tydenni_prestavby_bere_zamek`](#symbol-79f39db7c4461eb9) | Vrátí další hodnotu iterátoru `stop`: poprvé False, podruhé True, takže smyčka proběhne jednou. |
| <a id="symbol-66f5ea3bb0fc3412"></a>`SYMBOL-66f5ea3bb0fc3412` · 240 | `test_o73_prioritni_58_procent_libre_cele_bere_libre.lambda#1`, průběh druhého úseku Dexcomu pro `_cgm` (ř. 240) | [případ 6.9 `test_o73_prioritni_58_procent_libre_cele_bere_libre`](#symbol-a4b78df9aabedd3a) | Vrátí hodnotu poklesu posunutou o 165 minut, aby úsek navazoval na společný průběh. |
| <a id="symbol-20205f2c62ce9aef"></a>`SYMBOL-20205f2c62ce9aef` · 242 | `test_o73_prioritni_58_procent_libre_cele_bere_libre.lambda#2`, průběh Libre pro `_cgm` (ř. 242) | [případ 6.9 `test_o73_prioritni_58_procent_libre_cele_bere_libre`](#symbol-a4b78df9aabedd3a) | Vrátí hodnotu poklesu zvýšenou o 1,0 mmol/l (podle komentáře se rozdíl senzorů v poklesu odečte). |
| <a id="symbol-02da9ae98a3d03bc"></a>`SYMBOL-02da9ae98a3d03bc` · 265 | `test_o73_kontrola_oba_pod_80_procent_nezapocte_se.lambda#1`, průběh druhého úseku Dexcomu pro `_cgm` (ř. 265) | [případ 6.10 `test_o73_kontrola_oba_pod_80_procent_nezapocte_se`](#symbol-5fca73362d912473) | Vrátí hodnotu poklesu posunutou o 165 minut. |
| <a id="symbol-7b1473401e7aad12"></a>`SYMBOL-7b1473401e7aad12` · 268 | `test_o73_kontrola_oba_pod_80_procent_nezapocte_se.lambda#2`, průběh Libre pro `_cgm` (ř. 268) | [případ 6.10 `test_o73_kontrola_oba_pod_80_procent_nezapocte_se`](#symbol-5fca73362d912473) | Vrátí hodnotu poklesu posunutou o 85 minut (Libre začíná 55 min po korekci). |
| <a id="symbol-9d7d001bc622a614"></a>`SYMBOL-9d7d001bc622a614` · 123 | `_synteticka_historie.lambda#1`, lokální funkce `utc` (ř. 123) | [helper modulu 8 `_synteticka_historie`](#symbol-50aad06f1895040b) | Vrátí dnešní lokální půlnoc posunutou o daný počet dní zpět, převedenou do UTC. |
| <a id="symbol-7c7f8432dd3c9077"></a>`SYMBOL-7c7f8432dd3c9077` · 239 | `test_r01_vyber_radku_odpovida_sql_predikatu.lambda#1`, lokální funkce `h` (ř. 239) | [případ 8.9 `test_r01_vyber_radku_odpovida_sql_predikatu`](#symbol-9813df29ec42aa63) | Vrátí čas 1. 5. 2026 0:00 UTC posunutý o daný počet hodin. |
| <a id="symbol-962ce5ee6bb702ae"></a>`SYMBOL-962ce5ee6bb702ae` · 77 | `_StrainDb.execute.lambda#1`, klíč řazení spánku (ř. 77) | [helper modulu 9 `_StrainDb.execute`](#symbol-73f14248d6431687) | Vrátí datum řádku; spánek se řadí sestupně. |
| <a id="symbol-f141e222315b9903"></a>`SYMBOL-f141e222315b9903` · 460 | `_poller.lambda#1`, náhrada `_decrypt` přes `monkeypatch.setattr` | [helper modulu 9 `_poller`](#symbol-c8b5f5559ce05c26) | Pro jakýkoli šifrovaný údaj vrátí náhradní řetězec `x`. |
| <a id="symbol-c57e4a57f66d2a1b"></a>`SYMBOL-c57e4a57f66d2a1b` · 464 | `_poller.lambda#2`, náhrada `_graph_to_items` přes `monkeypatch.setattr` | [helper modulu 9 `_poller`](#symbol-c8b5f5559ce05c26) | Přijme libovolné argumenty a vrátí kopii předaných položek. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název nebo docstring. Názvy, komentáře a docstringy popisují záměr autora testu a stav před opravou; co test opravdu požaduje, uvádí vždy assert contract a meze. Odkazy na vlastní helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle (včetně dekorátorů) opravdu volá; odkazy na helpery cizích testových modulů ověřuje podle jména nebo importní zkratky v těle.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 243 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi ani síť. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční služby (`meal_protocol_service`, `meal_protocol_rebuild`, `bolus_calculator_service`, `isf_service`, `recalc_invalidation`, `user_bootstrap_service`, `morning_strain_service`, `oura_sync_service`, `cgm_ingest_guard`, `libre_link_up_poller`, `meal_auc_service`), routery (`export_report`, `oura`), úlohy, migrace 0093, skripty (`backfill_bolus_outcomes`, `seed_libre_connection`, `prestavba_historie_jidel`, `sloucit_tvaroh_34_do_11`, `oprava_oura_skore_spanku`), cizí testové moduly a záznamy vln v `docs/audit-realizace-2026-09-25/` se zde nečetly; odkazy vedou na přijaté karty a reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
