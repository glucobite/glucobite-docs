# Testy backendu: Oura, registr tabulek, dávky po položkách, dohled pacientů, CONGA, pizza a BLS

**Vlastník oblasti:** vývoj / serverové testy: zápis SpO2 z Oury a pořadí úložišť OAuth `state`, registr tabulek uživatele a tombstone po smazání účtu, odmítání glykémií a dávek po položkách, per-pacientský dohled, rovnocennost CONGA a okna jídla, druhá (pizza) dávka a kontext porce a český výběr potravin z BLS.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_patient_ops_2026_08.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_oura_spo2_autoflush_2026_07.py` | `c81ea1898f0942e6be4265fb832bd2c47ab6923d613ef9abde5fd6b4df0f2536` | 196 |
| `backend/tests/test_oura_state_v_pameti_je_jen_zaloha_2026_09_23.py` | `f5d3789b798eb77e071c7c734f31a4d60905c0da380855cedd247380ad4aca27` | 123 |
| `backend/tests/test_owned_tables_registry_2026_08.py` | `a83e4096524fd2065e46e4268507d6a4cd617b804feebcc67f190b2038f68206` | 189 |
| `backend/tests/test_pa_p1_po_polozkach_2026_09_27.py` | `abf6441438b5d66dba36beb25eccbd77af0df18c83808f86215629521eb33fc8` | 492 |
| `backend/tests/test_patient_ops_2026_08.py` | `40b00d5a3aa04ff948fce60d4ad64fb8fd4529eb2e94e91cd1745cb996e56f27` | 689 |
| `backend/tests/test_perf_conga_eating_2026_07.py` | `6a9d68aa1a9bd0c98790e4cc4ebc1aca21a577ac5078c904e7f5f7694cce11f5` | 351 |
| `backend/tests/test_pizza_b8_2026_10_02.py` | `f18ddf24ace57c7ab424bc32a6fd4aa2e75674db6673d2f442eb224c0c90741e` | 361 |
| `backend/tests/test_pizza_detekce_protokoly_2026_10_02.py` | `4afd326cf265fd6b2de3cf847f98a82051bf4b9275d10c532f72a864cfcd268a` | 173 |
| `backend/tests/test_pizza_requery_portion_2026_09_22.py` | `19880e49e959d8039e3316e1fe0feb447cc4fcc381b5b342867325c53087d54e` | 213 |
| `backend/tests/test_potraviny_bls_2026_10_01.py` | `947c934e9fe7c961e4a436e03c18777f062f65798da491c113402174ed16a1aa` | 312 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Oura – sběr](../backend/oura-sber.md) · [Oura – router](../backend/oura-router.md) · [Vlastní data](../backend/vlastni-data.md) · [Příjem glykémií](../backend/glucose-ingest.md) · [Inzulin](../backend/insulin.md) · [Dohled pacientů](../backend/dohled-pacientu.md) · [Protokoly jídel](../backend/protokoly-jidel.md) · [Katalog BLS](../backend/bls-katalog.md)

Deset serverových testových modulů z července až října 2026 hlídá zápis SpO2 z Oury a záložní vrstvu OAuth `state`, úplnost registru tabulek uživatele a tombstone při smazání účtu, odmítání vadných glykémií a dávek inzulinu po položkách, rozhodovací funkce per-pacientského dohledu, shodu zrychlené CONGA a okna jídla s původním algoritmem, klasifikaci a velikost druhé (pizza) dávky s kontextem porce a český výběr potravin z BLS. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o těchto částech serveru

Testy nedokládají, že sběr z Oury, dohled ani výpočty reportu fungují v provozu. Dokládají jen konkrétní hodnoty, texty SQL a zdrojů a odpovědi funkcí nad syntetickými daty, atrapami session a in-memory SQLite; moduly 3, 4 a 8 počítají s databází testovacího prostředí. Příklady:

- [Modul 1, případ 1](#symbol-071f98a0e4ea3b09): SpO2 se zapíše i na spánkový řádek, který vznikl ve stejném běhu a session ho v `SELECT` nevidí.
- [Modul 2, případ 3](#symbol-4301f8426893c85f): při rozbité databázi vznikne podepsaný `state`, který projde jen jednou.
- [Modul 3, případ 1](#symbol-8821f1aab4f3d6f4): každá tabulka modelů se sloupcem `user_id` je v registru `OWNED_TABLES`.
- [Modul 4, případ 7](#symbol-0acc99358cbabbf2): vadná dávka 500 U se odmítne sama a ostatní dávky se uloží.
- [Modul 5, případ 23](#symbol-ce51e75fa97e4830): noční díra v CGM je ráno vidět jako `degraded`, ne `critical`.
- [Modul 6, případ 4](#symbol-c8df2357bad1279f): zrychlená CONGA dá pro husté pětiminutové řady totéž co původní algoritmus.
- [Modul 7, případ 1](#symbol-8d7e9214950896c9): jediná dávka v +47 min je první, ne druhá dávka.
- [Modul 9, případ 12](#symbol-6b1eba1a1d9606f5): násobitel porce pro druhou dávku je přesně tentýž jako v kalkulačce první dávky.
- [Modul 10, případ 11](#symbol-c0b0bb0bcb414585): chybějící živiny jsou v datech BLS `null`, ne nula.

Část případů volá funkce endpointů a služeb přímo, bez HTTP klienta; moduly 3, 4 a 8 žádají fixture conftestu s databází (modul 4 navíc s HTTP klientem). E-maily, hesla, klíče a DSN ze zdroje se na této stránce neopisují.

V souborech je 263 evidovaných identit: 152 terminálních test cases, 95 vlastních pomocných definic (54 definic nejvyšší úrovně včetně fixture a tříd, 34 metod tříd a 7 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 6 vnořených lambd (3 v případech, 3 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, porce v gramech nebo násobcích porce, SpO2 v %, čas v minutách, hodinách a dnech, živiny na 100 g. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost prahů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md) a [CALC-OURA-OAUTH-STATE](../../technika/oura-provider-auth.md) — zápis SpO2 na spánkový řádek a pořadí úložišť OAuth `state` (moduly 1 a 2).
- [CALC-CONGA-MODD](../../medicina/statistiky.md) a [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md) — CONGA a okno jídla v reportu (modul 6).
- [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md) — klasifikace, velikost a stropy druhé dávky jídla a kontext porce (moduly 7, 8 a 9).
- [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md) — živiny, null versus nula a confidence položek BLS (modul 10).

Moduly 3, 4 a 5 kontrolují registr tabulek, odmítání položek a stavy dohledu; přijaté reference těchto oblastí CALC ID nemají, proto tyto případy uvádějí důvod bez karty. Totéž platí pro textové kontroly zdroje, schémat a modelů. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_oura_spo2_autoflush_2026_07.py`

**Zdroj:** `backend/tests/test_oura_spo2_autoflush_2026_07.py`

Serverový modul podle docstringu hlídá nález AUD8-026: [`_sync_spo2`](../backend/oura-provider-auth.md#symbol-b78ffad92f154586) zapisuje SpO2 na řádek spánku téhož dne, který typicky vytvořil [`_sync_sleep`](../backend/oura-provider-auth.md#symbol-4bd86b6560b9054e) ve stejném běhu, a session s `autoflush=False` takový čekající řádek v `SELECT` nevidí. Atrapa [`FakeSession`](#symbol-e4cb4daa534d16e0) proto na každý `execute` vrací prázdný výsledek a objekty z `add` drží jen v seznamu `added`. Odpovědi Oury nahrazuje [`FakeClient`](#symbol-02f71723a8a3d3ab) podle koncovky URL, trasy staví [`_routes`](#symbol-89533dbdebc8822c) a náhrady modulu `oura_sync_service` nastavuje [`_patch`](#symbol-a6693811e767517b); korutiny spouští [`_run`](#symbol-89b40d0144778001) přes `asyncio.run`. Den `DAY` (20. 7. 2026) nemá vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; [`setup_schema`](#symbol-650cf9a0b10be5e2) přepisuje session fixture conftestu. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-071f98a0e4ea3b09"></a>
#### 1. SpO2 se zapíše na spánkový řádek vzniklý ve stejném běhu

**ID:** `SYMBOL-071f98a0e4ea3b09` · **Funkce:** `147–158` · **Původní název:** `test_spo2_lands_on_sleep_record_created_in_same_run`

**Příprava:** Náhrady přes [`_patch`](#symbol-a6693811e767517b) s trasami z [`_routes`](#symbol-89533dbdebc8822c); prázdná [`FakeSession`](#symbol-e4cb4daa534d16e0); [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) s `user_id=1`, `days_back=1` a `force=True`.

**Požadovaný assert contract:** Mezi přidanými objekty je právě jeden [`OuraDailySleep`](../backend/modely.md#symbol-9ffe8b196db982be); jeho `spo2_average` je 96,5; souhrn má `spo2` 1 a `status` `completed`.

**Meze:** Session je atrapa: `SELECT` nikdy nevidí přidané objekty, takže případ ověřuje jen to, že služba řádek najde i bez dotazu do databáze. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-a9cc7a7354a812f6"></a>
#### 2. SpO2 bez spánkového řádku se nezapíše, ale ozve se varováním

**ID:** `SYMBOL-a9cc7a7354a812f6` · **Funkce:** `161–172` · **Původní název:** `test_spo2_without_sleep_record_is_counted_not_silent`

**Příprava:** Náhrady přes [`_patch`](#symbol-a6693811e767517b) s trasami z [`_routes`](#symbol-89533dbdebc8822c); den SpO2 posunutý o 5 dní před `DAY`; `logger.warning` služby nahrazený vnořenou lambdou, která ukládá událost do seznamu.

**Požadovaný assert contract:** Souhrn má `spo2` 0 a mezi varováními je událost `oura.spo2_skipped_no_sleep_record`.

**Meze:** Počítadlo `skipped` ani `status` případ nečte. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-d4a401379149dcee"></a>
#### 3. Dny mimo aktuální běh se hledají dál v databázi

**ID:** `SYMBOL-d4a401379149dcee` · **Funkce:** `175–196` · **Původní název:** `test_spo2_falls_back_to_db_for_days_not_synced_now`

**Příprava:** Náhrady přes [`_patch`](#symbol-a6693811e767517b) s trasami z [`_routes`](#symbol-89533dbdebc8822c); existující [`OuraDailySleep`](../backend/modely.md#symbol-9ffe8b196db982be) pro den o 3 dny před `DAY`; vnořená třída [`test_spo2_falls_back_to_db_for_days_not_synced_now.DbWithRow`](#symbol-a0672c447e1b0b59) vrací na každý `execute` tento řádek; trasa SpO2 nese jen starý den (94,0) a `httpx.AsyncClient` se znovu nahradí lambdou s upravenými trasami.

**Požadovaný assert contract:** Existující řádek má `spo2_average` 94,0 a souhrn `spo2` 1.

**Meze:** Atrapa vrací tentýž řádek na každý dotaz bez ohledu na jeho obsah. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-oura-spo2-autoflush-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_oura_spo2_autoflush_2026_07.py` · **Umístění:** `1–196` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález AUD8-026 a spuštění s `--noconftest`. Importuje `asyncio`, `date`, `timedelta`, `pytest`, [`OuraDailySleep`](../backend/modely.md#symbol-9ffe8b196db982be) a modul `oura_sync_service`.

<a id="symbol-650cf9a0b10be5e2"></a>
#### `setup_schema`

**ID:** `SYMBOL-650cf9a0b10be5e2` · **Umístění:** `25–27` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-36611f3cdab6d908"></a>
#### `_Result`

**ID:** `SYMBOL-36611f3cdab6d908` · **Umístění:** `30–53` · **Role:** pomocná definice

Atrapa výsledku dotazu nad seznamem řádků. Podle výskytu jména ve zdroji ho používá 1 z 3 případů modulu (č. 3); dále helper [`FakeSession`](#symbol-e4cb4daa534d16e0).

<a id="symbol-3fbc67d654911d20"></a>
#### `_Result.__init__` (metoda)

**ID:** `SYMBOL-3fbc67d654911d20` · **Umístění:** `31–32` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-36611f3cdab6d908)

Uloží předané řádky.

<a id="symbol-25c884596aed7f34"></a>
#### `_Result.scalar` (metoda)

**ID:** `SYMBOL-25c884596aed7f34` · **Umístění:** `34–35` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-36611f3cdab6d908)

Vrátí první řádek, nebo `None` při prázdném seznamu.

<a id="symbol-bae45ed733fd1a78"></a>
#### `_Result.scalar_one_or_none` (metoda)

**ID:** `SYMBOL-bae45ed733fd1a78` · **Umístění:** `37–44` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-36611f3cdab6d908)

Vrátí první řádek, nebo `None`. Komentář (TZ-PACIENT, 22. 9. 2026) vysvětluje, že služba nově zjišťuje zónu pacienta a prázdný výsledek znamená pražský fail-safe.

<a id="symbol-31e456bc46bdce0b"></a>
#### `_Result.scalars` (metoda)

**ID:** `SYMBOL-31e456bc46bdce0b` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-36611f3cdab6d908)

Vrátí sám sebe.

<a id="symbol-c9c7e47c12a254ad"></a>
#### `_Result.all` (metoda)

**ID:** `SYMBOL-c9c7e47c12a254ad` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-36611f3cdab6d908)

Vrátí kopii seznamu řádků.

<a id="symbol-a963dd5915842487"></a>
#### `_Result.fetchall` (metoda)

**ID:** `SYMBOL-a963dd5915842487` · **Umístění:** `52–53` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-36611f3cdab6d908)

Vrátí kopii seznamu řádků.

<a id="symbol-e4cb4daa534d16e0"></a>
#### `FakeSession`

**ID:** `SYMBOL-e4cb4daa534d16e0` · **Umístění:** `56–75` · **Role:** pomocná definice

Atrapa session s chováním `autoflush=False`: `SELECT` vidí jen „uložené“ řádky, nikdy objekty přidané v běhu. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-adef1ddd2542646e"></a>
#### `FakeSession.__init__` (metoda)

**ID:** `SYMBOL-adef1ddd2542646e` · **Umístění:** `60–63` · **Role:** pomocná definice · **Vlastník:** [`FakeSession`](#symbol-e4cb4daa534d16e0)

Založí seznamy `stored` a `added` a počítadlo `commits`.

<a id="symbol-0490524073883c31"></a>
#### `FakeSession.execute` (metoda)

**ID:** `SYMBOL-0490524073883c31` · **Umístění:** `65–66` · **Role:** pomocná definice · **Vlastník:** [`FakeSession`](#symbol-e4cb4daa534d16e0)

Asynchronní; na jakýkoli dotaz vrátí prázdný [`_Result`](#symbol-36611f3cdab6d908).

<a id="symbol-16d531ef0367cafd"></a>
#### `FakeSession.add` (metoda)

**ID:** `SYMBOL-16d531ef0367cafd` · **Umístění:** `68–69` · **Role:** pomocná definice · **Vlastník:** [`FakeSession`](#symbol-e4cb4daa534d16e0)

Připojí objekt do `added`.

<a id="symbol-42527188c431086d"></a>
#### `FakeSession.flush` (metoda)

**ID:** `SYMBOL-42527188c431086d` · **Umístění:** `71–72` · **Role:** pomocná definice · **Vlastník:** [`FakeSession`](#symbol-e4cb4daa534d16e0)

Asynchronní; nedělá nic.

<a id="symbol-d6b720582f3d36c3"></a>
#### `FakeSession.commit` (metoda)

**ID:** `SYMBOL-d6b720582f3d36c3` · **Umístění:** `74–75` · **Role:** pomocná definice · **Vlastník:** [`FakeSession`](#symbol-e4cb4daa534d16e0)

Asynchronní; zvýší `commits`.

<a id="symbol-eec1f89a7892acca"></a>
#### `FakeResponse`

**ID:** `SYMBOL-eec1f89a7892acca` · **Umístění:** `78–84` · **Role:** pomocná definice

Atrapa odpovědi HTTP se stavovým kódem a JSON tělem. Podle výskytu jména ve zdroji ho žádný z 3 případů modulu nevolá přímo; používá ho helper [`FakeClient`](#symbol-02f71723a8a3d3ab).

<a id="symbol-620688a614ef8c86"></a>
#### `FakeResponse.__init__` (metoda)

**ID:** `SYMBOL-620688a614ef8c86` · **Umístění:** `79–81` · **Role:** pomocná definice · **Vlastník:** [`FakeResponse`](#symbol-eec1f89a7892acca)

Uloží tělo a stavový kód (výchozí 200).

<a id="symbol-1a2356bed41307a4"></a>
#### `FakeResponse.json` (metoda)

**ID:** `SYMBOL-1a2356bed41307a4` · **Umístění:** `83–84` · **Role:** pomocná definice · **Vlastník:** [`FakeResponse`](#symbol-eec1f89a7892acca)

Vrátí uložené tělo.

<a id="symbol-02f71723a8a3d3ab"></a>
#### `FakeClient`

**ID:** `SYMBOL-02f71723a8a3d3ab` · **Umístění:** `87–103` · **Role:** pomocná definice

Náhrada `httpx.AsyncClient`, která vybírá odpověď podle koncovky URL. Podle výskytu jména ve zdroji ho používá 1 z 3 případů modulu (č. 3); dále helper [`_patch`](#symbol-a6693811e767517b).

<a id="symbol-8086c45cd6b0d17f"></a>
#### `FakeClient.__init__` (metoda)

**ID:** `SYMBOL-8086c45cd6b0d17f` · **Umístění:** `90–91` · **Role:** pomocná definice · **Vlastník:** [`FakeClient`](#symbol-02f71723a8a3d3ab)

Uloží slovník tras; další argumenty ignoruje.

<a id="symbol-15565ed45967dcdb"></a>
#### `FakeClient.__aenter__` (metoda)

**ID:** `SYMBOL-15565ed45967dcdb` · **Umístění:** `93–94` · **Role:** pomocná definice · **Vlastník:** [`FakeClient`](#symbol-02f71723a8a3d3ab)

Asynchronní; vrátí sám sebe.

<a id="symbol-79a84ccb52ff1922"></a>
#### `FakeClient.__aexit__` (metoda)

**ID:** `SYMBOL-79a84ccb52ff1922` · **Umístění:** `96–97` · **Role:** pomocná definice · **Vlastník:** [`FakeClient`](#symbol-02f71723a8a3d3ab)

Asynchronní; vrátí `False`.

<a id="symbol-52f9a56cc8a5e5d2"></a>
#### `FakeClient.get` (metoda)

**ID:** `SYMBOL-52f9a56cc8a5e5d2` · **Umístění:** `99–103` · **Role:** pomocná definice · **Vlastník:** [`FakeClient`](#symbol-02f71723a8a3d3ab)

Asynchronní; vrátí [`FakeResponse`](#symbol-eec1f89a7892acca) s tělem první trasy, jejíž koncovka odpovídá URL, jinak tělo s prázdným `data`.

<a id="symbol-89533dbdebc8822c"></a>
#### `_routes`

**ID:** `SYMBOL-89533dbdebc8822c` · **Umístění:** `109–125` · **Role:** pomocná definice

Vstup: den SpO2 (výchozí `DAY`). Vrátí trasy `/sleep` (jeden dlouhý spánek dne `DAY`), prázdné `/daily_readiness` a `/heartrate` a `/daily_spo2` s průměrem 96,5 pro zadaný den. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-a6693811e767517b"></a>
#### `_patch`

**ID:** `SYMBOL-a6693811e767517b` · **Umístění:** `128–140` · **Role:** pomocná definice

Vstupy `monkeypatch` a trasy. Nahradí `get_valid_token` vnořenou funkcí [`_patch._token`](#symbol-ee852c2f4c4009bb), `httpx.AsyncClient` lambdou vracející [`FakeClient`](#symbol-02f71723a8a3d3ab) a `today_prague` lambdou vracející `DAY`; vyprázdní `_last_sync_ts`. Komentář (TZ-PACIENT) vysvětluje novou signaturu `today_prague(tz)`. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-ee852c2f4c4009bb"></a>
#### `_patch._token` (vnořená funkce)

**ID:** `SYMBOL-ee852c2f4c4009bb` · **Umístění:** `129–130` · **Role:** pomocná definice · **Vlastník:** [`_patch`](#symbol-a6693811e767517b)

Asynchronní náhrada získání tokenu; vrátí pevný syntetický řetězec. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_patch`) na ř. 132.

<a id="symbol-89b40d0144778001"></a>
#### `_run`

**ID:** `SYMBOL-89b40d0144778001` · **Umístění:** `143–144` · **Role:** pomocná definice

Spustí korutinu přes `asyncio.run`. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

<a id="symbol-a0672c447e1b0b59"></a>
#### `test_spo2_falls_back_to_db_for_days_not_synced_now.DbWithRow` (vnořená třída)

**ID:** `SYMBOL-a0672c447e1b0b59` · **Umístění:** `181–183` · **Role:** pomocná definice · **Vlastník:** [případ 1.3 `test_spo2_falls_back_to_db_for_days_not_synced_now`](#symbol-d4a401379149dcee)

Vnořená třída případu, potomek [`FakeSession`](#symbol-e4cb4daa534d16e0). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 185.

<a id="symbol-bf29e0a0e6c5b441"></a>
#### `test_spo2_falls_back_to_db_for_days_not_synced_now.DbWithRow.execute` (metoda)

**ID:** `SYMBOL-bf29e0a0e6c5b441` · **Umístění:** `182–183` · **Role:** pomocná definice · **Vlastník:** [`test_spo2_falls_back_to_db_for_days_not_synced_now.DbWithRow`](#symbol-a0672c447e1b0b59)

Asynchronní; na jakýkoli dotaz vrátí [`_Result`](#symbol-36611f3cdab6d908) s existujícím spánkovým řádkem případu.

## Modul 2: `test_oura_state_v_pameti_je_jen_zaloha_2026_09_23.py`

**Zdroj:** `backend/tests/test_oura_state_v_pameti_je_jen_zaloha_2026_09_23.py`

Serverový modul hlídá pořadí úložišť OAuth `state` pro Ouru: [`_create_state`](../backend/oura-router.md#symbol-848deb7a1bc4764b) má `state` vydat primárně do tabulky `oauth_states` a záložní vrstvu použít jen při selhání databáze; [`_pop_state_user_id`](../backend/oura-router.md#symbol-fe33888498a58d8f) má nejdřív zkusit databázi. Docstring z 23. 9. 2026 mluví o paměťové mapě `_pending_states`; dodatek z 28. 10. 2026 uvádí, že zálohou je už podepsaný `state` (HMAC, expirace) a odkazuje na samostatný test podepsaného `state` (nečteno). Fixture [`db`](#symbol-89da7b02df5bbdd6) staví in-memory SQLite jen s tabulkou [`OAuthState`](../backend/modely.md#symbol-46265aaf6d710764), automatická fixture [`cista_pamet`](#symbol-af696917b1f1c9e2) čistí slovník `_spotrebovane_podpisy` routeru (otisky spotřebovaných podpisů) a [`setup_schema`](#symbol-de658eeb9885ee5a) přepisuje session fixture conftestu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-7270507c2d941a3b"></a>
#### 1. Se zdravou databází se záložní vrstva nepoužije

**ID:** `SYMBOL-7270507c2d941a3b` · **Funkce:** `66–76` · **Zmrazený rozsah (historie):** `62–72` · **Původní název:** `test_stastna_cesta_se_pameti_vubec_nedotkne`

**Příprava:** SQLite z fixture [`db`](#symbol-89da7b02df5bbdd6); [`_create_state`](../backend/oura-router.md#symbol-848deb7a1bc4764b) pro uživatele 7.

**Požadovaný assert contract:** `state` nezačíná předponou `s1.`; [`_pop_state_user_id`](../backend/oura-router.md#symbol-fe33888498a58d8f) vrátí 7 a slovník `_spotrebovane_podpisy` zůstane prázdný.

**Meze:** Že `state` leží v tabulce, případ nečte přímo; pozná to jen podle chybějící předpony podepsané zálohy. Vazba: [CALC-OURA-OAUTH-STATE](../../technika/oura-provider-auth.md).

<a id="symbol-8e7af87444d7f985"></a>
#### 2. `state` z databáze projde i po vyprázdnění paměti

**ID:** `SYMBOL-8e7af87444d7f985` · **Funkce:** `79–83` · **Zmrazený rozsah (historie):** `75–79` · **Původní název:** `test_state_z_db_prezije_vyprazdneni_pameti`

**Příprava:** SQLite z fixture [`db`](#symbol-89da7b02df5bbdd6); `state` pro uživatele 42; potom se vyprázdní `_spotrebovane_podpisy` (komentář: „restart procesu“).

**Požadovaný assert contract:** [`_pop_state_user_id`](../backend/oura-router.md#symbol-fe33888498a58d8f) vrátí 42.

**Meze:** Skutečný restart procesu se nesimuluje; vyprázdní se jen jeden slovník v paměti. Vazba: [CALC-OURA-OAUTH-STATE](../../technika/oura-provider-auth.md).

<a id="symbol-4301f8426893c85f"></a>
#### 3. Záloha se použije, až když databáze selže

**ID:** `SYMBOL-4301f8426893c85f` · **Funkce:** `86–105` · **Zmrazený rozsah (historie):** `82–100` · **Původní název:** `test_zaloha_se_pouzije_jen_kdyz_db_selze`

**Příprava:** Vnořená třída [`test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession`](#symbol-dece77570810d4ad), jejíž `execute`, `commit` a `add` vyhodí `RuntimeError`; [`_create_state`](../backend/oura-router.md#symbol-848deb7a1bc4764b) pro uživatele 9 s touto session.

**Požadovaný assert contract:** `state` začíná předponou `s1.`; první [`_pop_state_user_id`](../backend/oura-router.md#symbol-fe33888498a58d8f) s novou rozbitou session vrátí 9, druhý se stejným `state` vrátí `None` (jednorázovost i v záloze).

**Meze:** Docstring případu říká, že se bez databáze „spadne do paměti“; kód ověřuje podepsaný `state` s předponou `s1.` a jeho jednorázovost. Platí kód. Že by záloha nebyla použita dřív než databáze, případ přímo neměří. Vazba: [CALC-OURA-OAUTH-STATE](../../technika/oura-provider-auth.md).

<a id="symbol-7256a76f7115d106"></a>
#### 4. Pořadí „databáze, potom záloha“ je vidět ve zdroji

**ID:** `SYMBOL-7256a76f7115d106` · **Funkce:** `108–118` · **Zmrazený rozsah (historie):** `103–113` · **Původní název:** `test_poradi_je_DB_pak_pamet_a_je_to_v_kodu_videt`

**Příprava:** `inspect.getsource` funkce [`_pop_state_user_id`](../backend/oura-router.md#symbol-fe33888498a58d8f) a celého modulu routeru.

**Požadovaný assert contract:** Ve zdroji funkce leží `oauth_state_service.consume_state` ([`consume_state`](../backend/oura-provider-auth.md#symbol-52bdf5bfcae990cc)) dřív než volání `_pop_state_user_id_signed` ([`_pop_state_user_id_signed`](../backend/oura-router.md#symbol-1e816ad8f3b70c56)); zdroj modulu po převodu na velká písmena obsahuje text `JEN JAKO FAIL-SAFE`.

**Meze:** Jen textová kontrola pořadí a komentáře ve zdroji, ne běh. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-oura-state-v-pameti-je-jen-zaloha-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_oura_state_v_pameti_je_jen_zaloha_2026_09_23.py` · **Umístění:** `1–123` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Rozsáhlý docstring vysvětluje, proč se po měření z 23. 9. 2026 nic neopravovalo, a uvádí mutace, na které má soubor zčervenat. Importuje `pytest`, `pytest_asyncio`, `async_sessionmaker` a `create_async_engine`, `Base`, [`OAuthState`](../backend/modely.md#symbol-46265aaf6d710764) a router `oura`.

<a id="symbol-de658eeb9885ee5a"></a>
#### `setup_schema`

**ID:** `SYMBOL-de658eeb9885ee5a` · **Umístění:** `40–42` · **Zmrazený rozsah (historie):** `36–38` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-89da7b02df5bbdd6"></a>
#### `db`

**ID:** `SYMBOL-89da7b02df5bbdd6` · **Umístění:** `46–55` · **Zmrazený rozsah (historie):** `42–51` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`), která přepisuje stejnojmennou fixture conftestu: založí engine `sqlite+aiosqlite` v paměti, vytvoří jen tabulku [`OAuthState`](../backend/modely.md#symbol-46265aaf6d710764), vydá session a nakonec ji zavře a engine uvolní. Jménem nebo přes `usefixtures` ji žádají 2 ze 4 případů modulu (č. 1, 2).

<a id="symbol-af696917b1f1c9e2"></a>
#### `cista_pamet`

**ID:** `SYMBOL-af696917b1f1c9e2` · **Umístění:** `59–63` · **Zmrazený rozsah (historie):** `55–59` · **Role:** pomocná definice

Automatická fixture (`autouse=True`): před i po případu vyprázdní slovník `_spotrebovane_podpisy` routeru. Jménem ji žádný případ nežádá; uplatní se automaticky u čtyř případů modulu.

<a id="symbol-dece77570810d4ad"></a>
#### `test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession` (vnořená třída)

**ID:** `SYMBOL-dece77570810d4ad` · **Umístění:** `88–99` · **Zmrazený rozsah (historie):** `84–95` · **Role:** pomocná definice · **Vlastník:** [případ 2.3 `test_zaloha_se_pouzije_jen_kdyz_db_selze`](#symbol-4301f8426893c85f)

Vnořená třída případu: session, která simuluje chybějící tabulku a nedostupnou databázi. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 101, 103, 105.

<a id="symbol-a388cc1ba46bb00e"></a>
#### `test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession.execute` (metoda)

**ID:** `SYMBOL-a388cc1ba46bb00e` · **Umístění:** `89–90` · **Zmrazený rozsah (historie):** `85–86` · **Role:** pomocná definice · **Vlastník:** [`test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession`](#symbol-dece77570810d4ad)

Asynchronní; vyhodí `RuntimeError` se zprávou o neexistující tabulce `oauth_states`.

<a id="symbol-b065e4ce40a55ae9"></a>
#### `test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession.rollback` (metoda)

**ID:** `SYMBOL-b065e4ce40a55ae9` · **Umístění:** `92–93` · **Zmrazený rozsah (historie):** `88–89` · **Role:** pomocná definice · **Vlastník:** [`test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession`](#symbol-dece77570810d4ad)

Asynchronní; vrátí `None`.

<a id="symbol-8d01a02e8cd14b38"></a>
#### `test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession.commit` (metoda)

**ID:** `SYMBOL-8d01a02e8cd14b38` · **Umístění:** `95–96` · **Zmrazený rozsah (historie):** `91–92` · **Role:** pomocná definice · **Vlastník:** [`test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession`](#symbol-dece77570810d4ad)

Asynchronní; vyhodí `RuntimeError`.

<a id="symbol-6de2b991b82f3af8"></a>
#### `test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession.add` (metoda)

**ID:** `SYMBOL-6de2b991b82f3af8` · **Umístění:** `98–99` · **Zmrazený rozsah (historie):** `94–95` · **Role:** pomocná definice · **Vlastník:** [`test_zaloha_se_pouzije_jen_kdyz_db_selze.RozbitaSession`](#symbol-dece77570810d4ad)

Vyhodí `RuntimeError`.

## Modul 3: `test_owned_tables_registry_2026_08.py`

**Zdroj:** `backend/tests/test_owned_tables_registry_2026_08.py`

Serverový modul podle docstringu zavírá dva nálezy: registr `OWNED_TABLES` služby [`DataSubjectService`](../backend/vlastni-data.md#symbol-9a29688e8ad8a79c) zaostával za modely (chybělo jedenáct tabulek, export podle čl. 20 GDPR je tiše vynechával) a [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) nezapisoval tombstone do tabulky [`TrainingSuppression`](../backend/modely.md#symbol-d0da16f2b2a6f9da). Úplnost registru se ověřuje přes metadata SQLAlchemy po naimportování všech modulů balíku `models` pomocí [`_import_all_models`](#symbol-570fcf69b8fd2467) (podle docstringu je `models/__init__` neúplný). Pět případů je synchronních bez databáze, dva asynchronní pracují s databází. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Modul nepřepisuje `setup_schema`, takže při běhu pod conftestem platí automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-8821f1aab4f3d6f4"></a>
#### 1. Každá tabulka se sloupcem `user_id` je v registru

**ID:** `SYMBOL-8821f1aab4f3d6f4` · **Funkce:** `52–64` · **Původní název:** `test_every_table_with_user_id_is_in_the_registry`

**Příprava:** [`_import_all_models`](#symbol-570fcf69b8fd2467); množina `__tablename__` z položek `OWNED_TABLES` a množina tabulek metadat se sloupcem `user_id`.

**Požadovaný assert contract:** Rozdíl „tabulky s `user_id` minus registr“ je prázdný; chybová zpráva by jmenovala chybějící tabulky.

**Meze:** Ověřuje jen přítomnost v registru, ne příznaky exportu a mazání. Vazba: bez CALC karty (případ kontroluje registr tabulek nebo mazání účtu, ne výpočet).

<a id="symbol-f800e2afd03fc81f"></a>
#### 2. Registr odkazuje jen na existující tabulky

**ID:** `SYMBOL-f800e2afd03fc81f` · **Funkce:** `67–72` · **Původní název:** `test_registry_only_references_real_tables`

**Příprava:** [`_import_all_models`](#symbol-570fcf69b8fd2467); klíče položek registru, jejichž tabulka v metadatech chybí.

**Požadovaný assert contract:** Seznam neznámých klíčů je prázdný.

**Meze:** Jen porovnání jmen s metadaty, ne s databází. Vazba: bez CALC karty (případ kontroluje registr tabulek nebo mazání účtu, ne výpočet).

<a id="symbol-b3912cb546ca621e"></a>
#### 3. Klíče registru jsou jedinečné a rovnají se jménům tabulek

**ID:** `SYMBOL-b3912cb546ca621e` · **Funkce:** `75–79` · **Původní název:** `test_registry_keys_match_table_names_and_are_unique`

**Příprava:** Klíče všech položek `OWNED_TABLES` (bez importu dalších modelů).

**Požadovaný assert contract:** Klíče jsou bez duplicit a žádný se neliší od `__tablename__` svého modelu.

**Meze:** Případ nevolá [`_import_all_models`](#symbol-570fcf69b8fd2467); pracuje jen s položkami registru. Vazba: bez CALC karty (případ kontroluje registr tabulek nebo mazání účtu, ne výpočet).

<a id="symbol-f6d8a89cf7cbba39"></a>
#### 4. Rozsah přes jídla jen u tabulek bez `user_id`

**ID:** `SYMBOL-f6d8a89cf7cbba39` · **Funkce:** `82–94` · **Původní název:** `test_scope_via_meals_only_for_tables_without_user_id`

**Příprava:** [`_import_all_models`](#symbol-570fcf69b8fd2467); položky registru se `scope` rovným `SCOPE_VIA_MEALS`.

**Požadovaný assert contract:** Žádná taková tabulka nemá v metadatech vlastní sloupec `user_id`.

**Meze:** Docstring jmenuje výjimku `meal_aliases`; to, že jde právě o ni, případ nekontroluje. Vazba: bez CALC karty (případ kontroluje registr tabulek nebo mazání účtu, ne výpočet).

<a id="symbol-4c68ff2b03e02aae"></a>
#### 5. Nově doplněné zdravotní tabulky se exportují i mažou

**ID:** `SYMBOL-4c68ff2b03e02aae` · **Funkce:** `97–121` · **Původní název:** `test_newly_added_health_tables_are_exported_not_just_deleted`

**Příprava:** Slovník položek registru podle klíče.

**Požadovaný assert contract:** Sedm tabulek (`garmin_ciq_samples`, `garmin_activities`, `sensor_sessions`, `app_error_log`, `user_pen_configs`, `model_a_shadow_predictions`, `libre_connections`) je v registru s `include_in_export` i `include_in_hard_delete`; tři (`device_tokens`, `garmin_pair_codes`, `oauth_states`) jsou v registru s mazáním, ale bez exportu.

**Meze:** Kontroluje deset z jedenácti tabulek jmenovaných v docstringu modulu; `garmin_ciq_agg_state` mezi nimi není. Vazba: bez CALC karty (případ kontroluje registr tabulek nebo mazání účtu, ne výpočet).

<a id="symbol-c73e2752ff0fb08a"></a>
#### 6. Smazání účtu zapíše tombstone pro trénovací data

**ID:** `SYMBOL-c73e2752ff0fb08a` · **Funkce:** `127–168` · **Dekorátor:** ř. 126 · **Původní název:** `test_hard_delete_writes_training_suppression_tombstone`

**Příprava:** Uživatel s testovacím e-mailem a heslem (hodnoty se neopisují) přidaný do session `db`; `subject_id` z [`pseudonymous_subject_id`](../backend/denik-odvolani.md#symbol-81eb007ef46457f6); před smazáním žádný [`TrainingSuppression`](../backend/modely.md#symbol-d0da16f2b2a6f9da) pro tento subjekt.

**Požadovaný assert contract:** Po [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) existuje řádek [`TrainingSuppression`](../backend/modely.md#symbol-d0da16f2b2a6f9da) s `superseded` False a `reason` `account_deleted`; výsledek má `training_suppressed` True a uživatel už v tabulce není.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Obnovu zálohy, o které mluví docstring, případ nesimuluje. Vazba: bez CALC karty (případ kontroluje registr tabulek nebo mazání účtu, ne výpočet).

<a id="symbol-dab549347f25a427"></a>
#### 7. Smazaný subjekt je vyloučený z de-identifikované datové sady

**ID:** `SYMBOL-dab549347f25a427` · **Funkce:** `172–189` · **Dekorátor:** ř. 171 · **Původní název:** `test_deleted_subject_is_excluded_from_deid_dataset`

**Příprava:** Druhý syntetický uživatel v session `db`; [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca).

**Požadovaný assert contract:** `subject_id` uživatele je ve výsledku [`active_suppressed_subject_ids`](../backend/training-suppression.md#symbol-c36e80c150f484a2).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Samotné sestavení datové sady se nespouští. Vazba: bez CALC karty (případ kontroluje registr tabulek nebo mazání účtu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-owned-tables-registry-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_owned_tables_registry_2026_08.py` · **Umístění:** `1–189` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje oba nálezy (registr pozadu za modely a chybějící tombstone). Importuje `importlib`, `pkgutil`, `pytest`, `select`, balík `models`, `Base`, [`TrainingSuppression`](../backend/modely.md#symbol-d0da16f2b2a6f9da), `User`, `OWNED_TABLES`, [`pseudonymous_subject_id`](../backend/denik-odvolani.md#symbol-81eb007ef46457f6) a `hash_password`.

<a id="symbol-570fcf69b8fd2467"></a>
#### `_import_all_models`

**ID:** `SYMBOL-570fcf69b8fd2467` · **Umístění:** `44–47` · **Role:** pomocná definice

Bez vstupu; přes `pkgutil.iter_modules` naimportuje jednotlivé moduly balíku `models`, aby byla metadata úplná. Podle výskytu jména ve zdroji ho používají 3 ze 7 případů modulu (č. 1, 2, 4).

## Modul 4: `test_pa_p1_po_polozkach_2026_09_27.py`

**Zdroj:** `backend/tests/test_pa_p1_po_polozkach_2026_09_27.py`

Serverový modul PA-P1 hlídá odmítání vadných položek dávky glykémií ([`create_readings_batch`](../backend/glucose-ingest.md#symbol-9efcd3332d249446), `POST /api/v1/glucose/readings/`) a dávek inzulinu ([`create_doses_batch`](../backend/insulin.md#symbol-511df6a33776dc40), `POST /api/v1/insulin/doses/`) po jednotlivých položkách místo odpovědi 422 na celý požadavek (rozhodnutí O48 a O138 podle docstringu): vadná položka se neuloží a vrátí se v `rejected_items` s `index`, `code` a `permanent`, ostatní se uloží. Kontrakt staré APK 1.16.0 ověřuje [`_kontrakt_stare_apk`](#symbol-198961c00f14f5db), položky staví [`_g`](#symbol-2b50802cea93e99f) a [`_d`](#symbol-d141ab7051411d4a), databázi čtou [`_pocet_g`](#symbol-954616ad974b46a1) a [`_davky`](#symbol-a9574af42b98b36a) a log zachytává [`_SpionLog`](#symbol-6f805aa1693d0a45). Fixture [`bez_prepoctu`](#symbol-17783bbbe1be9734) zachytí plánování přepočtu IOB po uložení dávky. Výpočet IOB ani dávky modul nemění; případy s inzulinem jen ověřují, které dávky se uloží. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-137c352cd962732a"></a>
#### 1. Šedesát nočních glykémií, jedna z budoucnosti

**ID:** `SYMBOL-137c352cd962732a` · **Funkce:** `127–149` · **Dekorátor:** ř. 126 · **Původní název:** `test_o138_60_nocnich_jedna_z_budoucnosti`

**Příprava:** Šedesát položek po 5 min (hodnoty 5,5 až 6,7 mmol/l); položka 37 má čas o 20 min v budoucnosti; odeslání přes `client` s `auth_headers`.

**Požadovaný assert contract:** Stav 201; `accepted_count` 59, `duplicate_count` 0; jediná odmítnutá položka má `index` 37, `code` `future_timestamp` a `permanent` False; `rejected_invalid_count` 1, `rejected_unknown_source_count` 0. Kontrakt staré APK ([`_kontrakt_stare_apk`](#symbol-198961c00f14f5db)) platí a v databázi je 59 glykémií uživatele.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-022622766f43d331"></a>
#### 2. Hodnoty 50 a 0,2 mmol/l jsou trvale odmítnuté, zbytek se uloží

**ID:** `SYMBOL-022622766f43d331` · **Funkce:** `153–179` · **Dekorátor:** ř. 152 · **Původní název:** `test_o138_hodnota_50_mmol_trvale_odmitnuta_zbytek_ulozen`

**Příprava:** Čtyři položky: 6,2; 50,0; 0,2 a 5,9 mmol/l v minulosti.

**Požadovaný assert contract:** Stav 201; `accepted_count` 2; odmítnuté jsou indexy 1 a 2 s `out_of_range` a `permanent` True; `rejected_invalid_count` 2. Kontrakt staré APK ([`_kontrakt_stare_apk`](#symbol-198961c00f14f5db)) platí, v databázi jsou 2 glykémie a všechny uložené hodnoty leží v rozsahu 0,5 až 40,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Název zmiňuje jen 50 mmol/l, odmítá se i 0,2. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-27db52b1bf02b19d"></a>
#### 3. Rozbitá položka glykémie je `invalid_item`

**ID:** `SYMBOL-27db52b1bf02b19d` · **Funkce:** `183–206` · **Dekorátor:** ř. 182 · **Původní název:** `test_o138_rozbita_polozka_je_invalid_item`

**Příprava:** Pět položek: platná, bez `idempotency_key`, se zdrojem o 51 znacích, řetězec místo objektu a platná.

**Požadovaný assert contract:** Stav 201; `accepted_count` 2; indexy 1, 2 a 3 mají `invalid_item` a `permanent` True. Kontrakt staré APK ([`_kontrakt_stare_apk`](#symbol-198961c00f14f5db)) platí a v databázi jsou 2 glykémie.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-0cdb57816fa059a4"></a>
#### 4. Glykémie o rok v budoucnosti je trvale odmítnutá

**ID:** `SYMBOL-0cdb57816fa059a4` · **Funkce:** `210–227` · **Dekorátor:** ř. 209 · **Původní název:** `test_glykemie_roky_v_budoucnosti_je_trvala_a_neulozi_se`

**Příprava:** Dvě položky: platná a s časem o 365 dní napřed.

**Požadovaný assert contract:** Stav 201; jediná odmítnutá položka je index 1 s `future_timestamp` a `permanent` True; v databázi je 1 glykémie a nejnovější uložený čas není v budoucnosti.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-187b86f2c530d4e2"></a>
#### 5. Neznámý zdroj a vadná hodnota mají oddělené kódy

**ID:** `SYMBOL-187b86f2c530d4e2` · **Funkce:** `231–244` · **Dekorátor:** ř. 230 · **Původní název:** `test_glykemie_neznamy_zdroj_a_vadna_hodnota_spolu`

**Příprava:** Tři položky: zdroj `juggluco_bridge`, hodnota 45,0 a platná.

**Požadovaný assert contract:** Stav 201; odmítnuté jsou index 0 s `unknown_source` a index 1 s `out_of_range`; `rejected_unknown_source_count` 1, `rejected_invalid_count` 1 a `accepted_count` 1. Kontrakt staré APK ([`_kontrakt_stare_apk`](#symbol-198961c00f14f5db)) platí.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Počet řádků v databázi případ nečte. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-2acb9c3eea0632aa"></a>
#### 6. Přechodně odmítnutá glykémie projde po posunu tolerance

**ID:** `SYMBOL-2acb9c3eea0632aa` · **Funkce:** `248–264` · **Dekorátor:** ř. 247 · **Původní název:** `test_glykemie_prechodna_polozka_projde_po_zestarnuti`

**Příprava:** Položka s časem 20 min v budoucnosti; první odeslání; potom `monkeypatch` nastaví `MAX_FUTURE_GLUCOSE_SKEW` schématu glykémie na 30 min (komentář: simulace „za 10 minut“) a stejná položka se pošle znovu.

**Požadovaný assert contract:** První odpověď má u odmítnuté položky `permanent` False; druhá má stav 201 a `accepted_count` 1 a v databázi je 1 glykémie.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Plynutí času se nesimuluje; posouvá se jen tolerance. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-0acc99358cbabbf2"></a>
#### 7. Jedna vadná dávka inzulinu neblokuje ostatní

**ID:** `SYMBOL-0acc99358cbabbf2` · **Funkce:** `272–296` · **Dekorátor:** ř. 271 · **Původní název:** `test_o48_jedna_vadna_davka_neblokuje_ostatni`

**Příprava:** Fixture [`bez_prepoctu`](#symbol-17783bbbe1be9734); tři dávky 4,0 U, 500,0 U a 2,0 U v minulosti.

**Požadovaný assert contract:** Stav 201; `accepted_count` 2, `mutation_ack_version` 1; jediná odmítnutá je index 1 s `out_of_range` a `permanent` True; `rejected_invalid_count` 1. Kontrakt staré APK ([`_kontrakt_stare_apk`](#symbol-198961c00f14f5db)) platí; v databázi jsou dávky 4,0 a 2,0 a přepočet IOB ([`schedule_iob_recalc_after_dose_save`](../backend/invalidace.md#symbol-638d34968f926d52)) se naplánoval jednou pro dva časy.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Přepočet IOB se nespouští, jen zachytí. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-87bb8b4a377b30f4"></a>
#### 8. Dávka z budoucnosti se neuloží, ostatní ano

**ID:** `SYMBOL-87bb8b4a377b30f4` · **Funkce:** `300–321` · **Dekorátor:** ř. 299 · **Původní název:** `test_o48_gb002_davka_z_budoucnosti_se_neulozi_ostatni_ano`

**Příprava:** Fixture [`bez_prepoctu`](#symbol-17783bbbe1be9734); dávky 3,0 U v minulosti, 1,0 U o hodinu napřed a 1,5 U o tři dny napřed.

**Požadovaný assert contract:** Stav 201; odmítnuté jsou index 1 s `future_timestamp` a `permanent` False a index 2 s `future_timestamp` a `permanent` True. Kontrakt staré APK ([`_kontrakt_stare_apk`](#symbol-198961c00f14f5db)) platí; v databázi je jen dávka 3,0 a žádná uložená dávka není víc než 2 min v budoucnosti.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-94646a7821464bb6"></a>
#### 9. Neznámý typ a rozbitá dávka jsou `invalid_item`

**ID:** `SYMBOL-94646a7821464bb6` · **Funkce:** `325–351` · **Dekorátor:** ř. 324 · **Původní název:** `test_o48_neznamy_typ_a_rozbita_davka_jsou_invalid_item`

**Příprava:** Fixture [`bez_prepoctu`](#symbol-17783bbbe1be9734); pět položek: typ `novorapid`, prázdné jméno inzulinu, chybějící množství, číslo místo objektu a platná dávka 5,0 U.

**Požadovaný assert contract:** Stav 201; `accepted_count` 1; indexy 0 až 3 mají `invalid_item` a `permanent` True. Kontrakt staré APK ([`_kontrakt_stare_apk`](#symbol-198961c00f14f5db)) platí a v databázi je jen dávka 5,0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-b82dfb8faa1204b4"></a>
#### 10. Vadná oprava nezmění uloženou dávku

**ID:** `SYMBOL-b82dfb8faa1204b4` · **Funkce:** `355–383` · **Dekorátor:** ř. 354 · **Původní název:** `test_o48_vadna_oprava_nezmeni_ulozenou_davku`

**Příprava:** Fixture [`bez_prepoctu`](#symbol-17783bbbe1be9734); `invalidate_after_dose_mutation` nahrazená vnořenou funkcí [`test_o48_vadna_oprava_nezmeni_ulozenou_davku._nic`](#symbol-7f8b3cf48a9a82b2); uloží se dávky 8,0 a 2,0 U se dvěma klíči; potom se pošlou opravy (`update_existing`): první na 3,0 U s časem o 2 h napřed, druhá na 2,5 U.

**Požadovaný assert contract:** Úvodní uložení má `accepted_count` 2. Odpověď na opravy má stav 201, `mutation_ack_version` 1, jedinou odmítnutou položku index 0 s `future_timestamp` a `duplicate_count` 1; první dávka zůstala 8,0 U s původním časem a druhá má 2,5 U.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Proč je `duplicate_count` právě 1, případ nevysvětluje; ověřuje jen hodnotu. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-d1b529dce160e960"></a>
#### 11. Odmítnutá dávka je varování v logu a počet v souhrnu

**ID:** `SYMBOL-d1b529dce160e960` · **Funkce:** `387–410` · **Dekorátor:** ř. 386 · **Původní název:** `test_o48_odmitnuti_je_warning_v_logu_a_souhrn`

**Příprava:** Fixture [`bez_prepoctu`](#symbol-17783bbbe1be9734); logger služby inzulinu i modulu `batch_polozky` nahrazený instancí [`_SpionLog`](#symbol-6f805aa1693d0a45); dávky 4,0 U, 500,0 U a 1,0 U o hodinu napřed.

**Požadovaný assert contract:** Stav 201; události `insulin.batch_item_rejected` jsou dvě varování s indexy 1 (`out_of_range`) a 2 (`future_timestamp`); jejich argumenty neobsahují text 500 ani klíč `error`; první souhrn `insulin.batch_processed` má `rejected` 2 a `rejected_invalid` 2.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Uložení do databáze případ nečte. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-0874492aced4d040"></a>
#### 12. Odmítnutá glykémie je varování v logu

**ID:** `SYMBOL-0874492aced4d040` · **Funkce:** `414–428` · **Dekorátor:** ř. 413 · **Původní název:** `test_glykemie_odmitnuti_je_warning_v_logu`

**Příprava:** Logger služby glykémií i modulu `batch_polozky` nahrazený instancí [`_SpionLog`](#symbol-6f805aa1693d0a45); položky 6,0 a 55,0 mmol/l.

**Požadovaný assert contract:** Stav 201; právě jedna událost `glucose.batch_item_rejected` na úrovni `warning` s `error_code` `out_of_range` a `index` 1; první souhrn `glucose.batch_processed` má `rejected_invalid` 1.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-cb95edb4486fab70"></a>
#### 13. Nové klíče logu jsou na allowlistu

**ID:** `SYMBOL-cb95edb4486fab70` · **Funkce:** `431–438` · **Původní název:** `test_nove_klice_logu_jsou_na_allowlistu`

**Příprava:** `LOG_CONTEXT_ALLOWLIST` z `utils.log_redaction`.

**Požadovaný assert contract:** Klíče `index`, `error_code`, `transient`, `rejected` a `rejected_invalid` jsou na allowlistu a `user_id` na něm není.

**Meze:** Jen obsah konstanty; skutečnou redakci logu případ nespouští. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-2a6bda49580d0927"></a>
#### 14. NaN a nekonečno jsou `invalid_item`

**ID:** `SYMBOL-2a6bda49580d0927` · **Funkce:** `460–477` · **Původní název:** `test_nan_a_nekonecno_jsou_invalid_item`

**Příprava:** Přímé volání [`rozdel_polozky`](../backend/glucose-ingest.md#symbol-29df3c3d06645141) se schématem [`GlucoseReadingIngestItem`](../backend/glucose-ingest.md#symbol-9cb40839f45a180e) pro glykémie NaN, 6,0 a nekonečno a se schématem [`InsulinDoseItem`](../backend/insulin.md#symbol-f9bc84ed45ab17f3) pro dávku s nekonečným množstvím.

**Požadovaný assert contract:** U glykémií je platný jen index 1 a odmítnuté jsou indexy 0 a 2 s `invalid_item` a `permanent` True; u dávky není nic platného a první odmítnutí má `invalid_item`.

**Meze:** Jednotkový test bez HTTP a databáze. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-724f90e6e702cd3a"></a>
#### 15. Vadný tvar celého požadavku zůstává 422

**ID:** `SYMBOL-724f90e6e702cd3a` · **Funkce:** `486–492` · **Dekorátor:** ř. 484–485 · **Původní název:** `test_pojistka_tvar_pozadavku_zustava_422`

**Příprava:** Parametrizace přes obě URL: glykémie s klíčem `readings` a stropem 1440, inzulin s klíčem `doses` a stropem 500.

**Požadovaný assert contract:** Stav 422 vrátí prázdný seznam, tělo bez klíče, řetězec místo seznamu a seznam o jednu položku delší než strop.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-pa-p1-po-polozkach-2026-09-27"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_pa_p1_po_polozkach_2026_09_27.py` · **Umístění:** `1–492` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring shrnuje sedm hlídaných bodů a odkazuje na záznam auditu (nečteno). Importuje `math`, `uuid`, `datetime`, `pytest`, `func` a `select`, modul `insulin_service`, [`GlucoseReading`](../backend/modely.md#symbol-76121462a7e72b55) a [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7). Konstanty `URL_G` a `URL_I` nemají vlastní identitu.

<a id="symbol-4a60e9aa89ee80c2"></a>
#### `_now`

**ID:** `SYMBOL-4a60e9aa89ee80c2` · **Umístění:** `54–55` · **Role:** pomocná definice

Vrátí aktuální čas v UTC. Podle výskytu jména ve zdroji ho používá 9 z 15 případů modulu (č. 1, 2, 3, 4, 6, 7, 8, 10, 11); dále helpery [`_d`](#symbol-d141ab7051411d4a), [`_g`](#symbol-2b50802cea93e99f).

<a id="symbol-2b50802cea93e99f"></a>
#### `_g`

**ID:** `SYMBOL-2b50802cea93e99f` · **Umístění:** `58–65` · **Role:** pomocná definice

Vstupy hodnota (výchozí 6,0), čas, zdroj (výchozí `libre_api`) a klíč. Vrátí položku glykémie; bez času použije čas před 5 min, bez klíče náhodné UUID. Podle výskytu jména ve zdroji ho používá 9 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 12, 14, 15).

<a id="symbol-d141ab7051411d4a"></a>
#### `_d`

**ID:** `SYMBOL-d141ab7051411d4a` · **Umístění:** `68–78` · **Role:** pomocná definice

Vstupy množství (výchozí 4,0), čas, klíč a další pole. Vrátí položku dávky (výchozí typ `rapid`, jméno `NovoRapid`, zdroj `manual`); bez času čas před 10 min, bez klíče náhodné UUID. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 7, 8, 9, 10, 11, 14, 15).

<a id="symbol-954616ad974b46a1"></a>
#### `_pocet_g`

**ID:** `SYMBOL-954616ad974b46a1` · **Umístění:** `81–84` · **Role:** pomocná definice

Asynchronní; vrátí počet glykémií uživatele v databázi. Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 1, 2, 3, 4, 6).

<a id="symbol-a9574af42b98b36a"></a>
#### `_davky`

**ID:** `SYMBOL-a9574af42b98b36a` · **Umístění:** `87–90` · **Role:** pomocná definice

Asynchronní; vrátí dávky uživatele seřazené podle času. Podle výskytu jména ve zdroji ho používají 4 z 15 případů modulu (č. 7, 8, 9, 10).

<a id="symbol-198961c00f14f5db"></a>
#### `_kontrakt_stare_apk`

**ID:** `SYMBOL-198961c00f14f5db` · **Umístění:** `93–105` · **Role:** pomocná definice

Vstupy tělo odpovědi a počet odeslaných položek. Ověří, že přijaté + duplicitní + odmítnuté = odeslané, indexy jsou jedinečné, seřazené a v rozsahu, `reason` je neprázdný řetězec a nikdy není `dose_deleted` ani `edited_amount_exceeds_100_units`. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 1, 2, 3, 5, 7, 8, 9).

<a id="symbol-7f8b3cf48a9a82b2"></a>
#### `test_o48_vadna_oprava_nezmeni_ulozenou_davku._nic` (vnořená funkce)

**ID:** `SYMBOL-7f8b3cf48a9a82b2` · **Umístění:** `361–362` · **Role:** pomocná definice · **Vlastník:** [případ 4.10 `test_o48_vadna_oprava_nezmeni_ulozenou_davku`](#symbol-b82dfb8faa1204b4)

Asynchronní náhrada invalidace po změně dávky; argumenty ignoruje a vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 364.

<a id="symbol-17783bbbe1be9734"></a>
#### `bez_prepoctu`

**ID:** `SYMBOL-17783bbbe1be9734` · **Umístění:** `109–119` · **Role:** pomocná definice

Fixture: nahradí [`schedule_iob_recalc_after_dose_save`](../backend/invalidace.md#symbol-638d34968f926d52) vnořenou funkcí [`bez_prepoctu._fake`](#symbol-18809eca28a9eccf) a vrátí seznam zachycených volání (uživatel, časy). Jménem nebo přes `usefixtures` ji žádá 5 z 15 případů modulu (č. 7, 8, 9, 10, 11).

<a id="symbol-18809eca28a9eccf"></a>
#### `bez_prepoctu._fake` (vnořená funkce)

**ID:** `SYMBOL-18809eca28a9eccf` · **Umístění:** `113–114` · **Role:** pomocná definice · **Vlastník:** [`bez_prepoctu`](#symbol-17783bbbe1be9734)

Připojí do seznamu fixture dvojici (uživatel, seznam časů). Podle výskytu jména ve zdroji ji používá jen vlastník (helper `bez_prepoctu`) na ř. 118.

<a id="symbol-6f805aa1693d0a45"></a>
#### `_SpionLog`

**ID:** `SYMBOL-6f805aa1693d0a45` · **Umístění:** `441–453` · **Role:** pomocná definice

Zachytávač logu: ukládá trojice (úroveň, událost, klíčové argumenty). Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 11, 12).

<a id="symbol-e137fa12f1517a16"></a>
#### `_SpionLog.__init__` (metoda)

**ID:** `SYMBOL-e137fa12f1517a16` · **Umístění:** `442–443` · **Role:** pomocná definice · **Vlastník:** [`_SpionLog`](#symbol-6f805aa1693d0a45)

Založí prázdný seznam `udalosti`.

<a id="symbol-6bedcb7f81f34ebe"></a>
#### `_SpionLog._zapis` (metoda)

**ID:** `SYMBOL-6bedcb7f81f34ebe` · **Umístění:** `445–448` · **Role:** pomocná definice · **Vlastník:** [`_SpionLog`](#symbol-6f805aa1693d0a45)

Vstup úroveň; vrátí vnořenou funkci [`_SpionLog._zapis.f`](#symbol-d3f26fb469b67935) pro tuto úroveň.

<a id="symbol-d3f26fb469b67935"></a>
#### `_SpionLog._zapis.f` (vnořená funkce)

**ID:** `SYMBOL-d3f26fb469b67935` · **Umístění:** `446–447` · **Role:** pomocná definice · **Vlastník:** [`_SpionLog._zapis`](#symbol-6bedcb7f81f34ebe)

Vstupy událost a klíčové argumenty; připojí záznam do `udalosti`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_SpionLog._zapis`) na ř. 448.

<a id="symbol-819d9bbf300d898c"></a>
#### `_SpionLog.__getattr__` (metoda)

**ID:** `SYMBOL-819d9bbf300d898c` · **Umístění:** `450–453` · **Role:** pomocná definice · **Vlastník:** [`_SpionLog`](#symbol-6f805aa1693d0a45)

Pro jména `warning`, `info`, `error`, `debug` a `exception` vrátí zapisovač dané úrovně, jinak vyhodí `AttributeError`.

## Modul 5: `test_patient_ops_2026_08.py`

**Zdroj:** `backend/tests/test_patient_ops_2026_08.py`

Serverový modul testuje čisté funkce per-pacientského dohledu (`services/patient_ops_service`) bez databáze. Docstring jmenuje čtyři hlídané věci: do dohledu nesmí projít zdravotní údaj (kontrola reflexí schématu, modelu a výstupu), stavy se nesmí splést mezi pacienty, chybějící tep telefonu je nález a krátký výpadek nebudí, dlouhý noční ano. Hodnocení dělá [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s prahy [`Thresholds`](../backend/dohled-pacientu.md#symbol-136af499dd447ac6) (konstanta `TH`) a pražskou zónou `PRAGUE`; zdravý tep staví [`_healthy_hb`](#symbol-ce327bc7eaf68860), hustou řadu časů [`_series`](#symbol-3c166e18f34bce30), čas v UTC [`_utc`](#symbol-720ff4fe53e16df8), průchod výstupem [`_walk`](#symbol-f474241863615869) a hodnocení se Health Connect [`_hc`](#symbol-f1a4359c1722785b). Konstanty `PRAGUE`, `TH` a seznam servisních e-mailů `SERVICE` nemají vlastní identitu. Před importy aplikace nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Případy jsou synchronní. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-aebd9b872831be36"></a>
#### 1. Schéma tepu nemá desetinné pole

**ID:** `SYMBOL-aebd9b872831be36` · **Funkce:** `124–133` · **Původní název:** `test_heartbeat_schema_has_no_float_fields`

**Příprava:** Pole schématu `MonitorHeartbeatIn` (`model_fields`).

**Požadovaný assert contract:** Žádné pole nemá v anotaci text `float`.

**Meze:** Kontrola anotací, ne jmen polí; jiný desetinný typ než `float` by neodhalila. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-5fbb9d9dc23243cb"></a>
#### 2. Tabulka tepu nemá desetinný sloupec

**ID:** `SYMBOL-5fbb9d9dc23243cb` · **Funkce:** `136–142` · **Původní název:** `test_heartbeat_model_has_no_float_columns`

**Příprava:** Sloupce tabulky modelu [`DeviceMonitorHeartbeat`](../backend/modely.md#symbol-aa90eb36cd5cb31e).

**Požadovaný assert contract:** Žádný sloupec nemá typ `float`, `numeric`, `real` ani `double` (podle jména třídy typu).

**Meze:** Jen tvar modelu, ne databáze. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-6245e494c23d527b"></a>
#### 3. Tep s neznámým polem se odmítne

**ID:** `SYMBOL-6245e494c23d527b` · **Funkce:** `145–150` · **Původní název:** `test_heartbeat_rejects_unknown_field`

**Příprava:** `MonitorHeartbeatIn` se syntetickým `device_id` a navíc polem `glucose_value` 5,4.

**Požadovaný assert contract:** Vznikne `ValidationError`.

**Meze:** Jen validace schématu; odpověď endpointu 422 zmíněnou v docstringu případ nevolá. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-44a6ae603fbc0429"></a>
#### 4. Tep s časem bez zóny se odmítne

**ID:** `SYMBOL-44a6ae603fbc0429` · **Funkce:** `153–155` · **Původní název:** `test_heartbeat_rejects_naive_timestamp`

**Příprava:** `MonitorHeartbeatIn` se syntetickým `device_id` a `sent_at` bez časové zóny.

**Požadovaný assert contract:** Vznikne `ValidationError`.

**Meze:** Jen validace schématu. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-41091b1c4fcda38a"></a>
#### 5. Výstup hodnocení pacienta neobsahuje desetinné číslo

**ID:** `SYMBOL-41091b1c4fcda38a` · **Funkce:** `169–187` · **Původní název:** `test_patient_payload_has_no_floats`

**Příprava:** Čas 31. 8. 2026 03:00 UTC; [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s CGM před 6 min, nocí z [`_series`](#symbol-3c166e18f34bce30) za 300 min a zdravým tepem z [`_healthy_hb`](#symbol-ce327bc7eaf68860); průchod výstupem přes [`_walk`](#symbol-f474241863615869).

**Požadovaný assert contract:** Žádná listová hodnota výstupu není `float`.

**Meze:** Jeden syntetický vstup; jiné cesty hodnocení se zde neprocházejí. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-84094fc3e686e69b"></a>
#### 6. Pseudonym je stabilní a skrývá ID uživatele

**ID:** `SYMBOL-84094fc3e686e69b` · **Funkce:** `190–195` · **Původní název:** `test_pseudonym_is_stable_and_hides_user_id`

**Příprava:** [`pseudonym`](../backend/dohled-pacientu.md#symbol-1096197f59a7090b) pro uživatele 1 a 2 se solí `s` a pro uživatele 1 s jinou solí.

**Požadovaný assert contract:** Stejný vstup dá stejný pseudonym, různí uživatelé různé, jiná sůl jiný; pseudonym začíná `P-` a má 8 znaků.

**Meze:** Neprověřuje odolnost proti zpětnému odvození. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-b79b069e41ec7009"></a>
#### 7. Noční okno se počítá v místním čase

**ID:** `SYMBOL-b79b069e41ec7009` · **Funkce:** `203–209` · **Původní název:** `test_night_window_uses_local_time_not_utc`

**Příprava:** [`night_window`](../backend/dohled-pacientu.md#symbol-5dd52d8edc16b98a) v 9:00 UTC 31. 8. 2026 (11:00 v Praze) s hodinami 22 a 8.

**Požadovaný assert contract:** Začátek je 30. 8. 20:00 UTC a konec 31. 8. 06:00 UTC (22:00 a 08:00 letního času).

**Meze:** Jen letní čas. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-1b3f7ef0442e5eb8"></a>
#### 8. Běžící noc je oříznutá na současnost

**ID:** `SYMBOL-1b3f7ef0442e5eb8` · **Funkce:** `212–218` · **Původní název:** `test_night_window_is_clipped_while_night_is_still_running`

**Příprava:** [`night_window`](../backend/dohled-pacientu.md#symbol-5dd52d8edc16b98a) v 31. 8. 2026 01:00 UTC (03:00 v Praze) s výchozími hodinami.

**Požadovaný assert contract:** Začátek je 30. 8. 20:00 UTC a konec je přesně zadaný okamžik.

**Meze:** Výchozí hodiny okna případ nepředává; ověřuje jen výsledné časy. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-9c10e75cbfed86d8"></a>
#### 9. Noc přechází přes půlnoc

**ID:** `SYMBOL-9c10e75cbfed86d8` · **Funkce:** `221–224` · **Původní název:** `test_is_night_wraps_around_midnight`

**Příprava:** [`is_night`](../backend/dohled-pacientu.md#symbol-f39e99c092c9c029) v Praze pro 03:00, 14:00 a 23:00 místního času.

**Požadovaný assert contract:** 03:00 a 23:00 jsou noc, 14:00 není.

**Meze:** Tři body, bez hran okna. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-763d235ab1049920"></a>
#### 10. Největší díra počítá i okraje okna

**ID:** `SYMBOL-763d235ab1049920` · **Funkce:** `227–236` · **Původní název:** `test_max_gap_counts_edges_not_just_spacing`

**Příprava:** Okno 30. 8. 20:00 až 31. 8. 06:00 UTC; [`max_gap_seconds`](../backend/dohled-pacientu.md#symbol-07afa0a11cabea36) pro prázdný seznam, pro jediný bod na začátku a pro body začátek, 02:00 a konec.

**Požadovaný assert contract:** Prázdný seznam i jediný bod na začátku dají 10 h; tři body dají 6 h.

**Meze:** Celé sekundy jsou dané syntetickými časy. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-eb8ebf24ba97f2e2"></a>
#### 11. Zdravý tep z helperu nemá žádný nález

**ID:** `SYMBOL-eb8ebf24ba97f2e2` · **Funkce:** `244–275` · **Původní název:** `test_zdrava_fixtura_zna_VSECHNA_tristavova_pole`

**Příprava:** Čas 31. 8. 2026 01:00 UTC (03:00 v Praze); [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s CGM před 4 min, nocí z [`_series`](#symbol-3c166e18f34bce30) za 180 min a tepem z [`_healthy_hb`](#symbol-ce327bc7eaf68860).

**Požadovaný assert contract:** Seznam `reasons` je prázdný a `state` je `ok`; chybová zpráva by vypsala nalezené důvody.

**Meze:** Pojistka, že [`_healthy_hb`](#symbol-ce327bc7eaf68860) zná všechna třístavová pole; neověřuje, že pole jsou v helperu všechna, ale jen výsledek hodnocení. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-c41ed8a181ea0ad7"></a>
#### 12. Udělená oprávnění Health Connect nedávají nález

**ID:** `SYMBOL-c41ed8a181ea0ad7` · **Funkce:** `300–316` · **Původní název:** `test_hc_TRUE_nedava_zadny_nalez`

**Příprava:** [`_hc`](#symbol-f1a4359c1722785b) s `hc_permissions_granted` True v 31. 8. 2026 01:00 UTC (03:00 v Praze).

**Požadovaný assert contract:** Mezi důvody není `hc_permissions_unknown` ani `hc_permissions_missing` a `state` je `ok`.

**Meze:** Docstring popisuje chybu z 22. 9. 2026 (`elif` bez `is None`); případ ověřuje jen výsledek. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-e7c2f3bd4402b1e3"></a>
#### 13. Chybějící oprávnění Health Connect jsou `degraded`

**ID:** `SYMBOL-e7c2f3bd4402b1e3` · **Funkce:** `319–324` · **Původní název:** `test_hc_FALSE_je_degraded`

**Příprava:** [`_hc`](#symbol-f1a4359c1722785b) s `hc_permissions_granted` False.

**Požadovaný assert contract:** Mezi důvody je `hc_permissions_missing`, není `hc_permissions_unknown` a `state` je `degraded`.

**Meze:** Že se nebudí notifikací, ukazuje jen stav `degraded`. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-19ab54109619c60b"></a>
#### 14. Neodeslané oprávnění na nové aplikaci je „nevíme“

**ID:** `SYMBOL-19ab54109619c60b` · **Funkce:** `327–331` · **Původní název:** `test_hc_NONE_na_nove_appce_je_NEVIME`

**Příprava:** [`_hc`](#symbol-f1a4359c1722785b) s `hc_permissions_granted` None a výchozí verzí aplikace 1.42.0+142.

**Požadovaný assert contract:** Mezi důvody je `hc_permissions_unknown` a `state` je `unknown`.

**Meze:** Jedna verze aplikace. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-baf18743bfd0315b"></a>
#### 15. Neodeslané oprávnění na staré aplikaci nedává nález

**ID:** `SYMBOL-baf18743bfd0315b` · **Funkce:** `334–346` · **Původní název:** `test_hc_NONE_na_STARE_appce_MLCI`

**Příprava:** [`_hc`](#symbol-f1a4359c1722785b) s `hc_permissions_granted` None a verzí 1.9.0+15.

**Požadovaný assert contract:** Seznam `reasons` je prázdný a `state` je `ok`.

**Meze:** Jedna stará verze; hranici verzí případ neprochází. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-f30c33bad4339691"></a>
#### 16. Dva pacienti nesdílejí stav

**ID:** `SYMBOL-f30c33bad4339691` · **Funkce:** `354–381` · **Původní název:** `test_two_patients_do_not_share_state`

**Příprava:** Čas 31. 8. 2026 01:00 UTC (03:00 v Praze); zdravý pacient (CGM před 4 min, noc za 180 min) a pacient s CGM, nocí i přijatým tepem před 5 h.

**Požadovaný assert contract:** Zdravý má `ok` a prázdné důvody; druhý má `critical` s důvody `cgm_gap_night_now` a `heartbeat_stale`; [`worst_state`](../backend/dohled-pacientu.md#symbol-c4aac865adc22a5a) z obou vrátí `critical`.

**Meze:** Dvě nezávislá volání čisté funkce; dotaz bez filtru na uživatele z docstringu se zde nepoužívá. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-1fba3720d71d4bdc"></a>
#### 17. Chybějící tep je nález

**ID:** `SYMBOL-1fba3720d71d4bdc` · **Funkce:** `389–401` · **Původní název:** `test_missing_heartbeat_is_a_finding_not_a_blank`

**Příprava:** Čas 31. 8. 2026 01:00 UTC (03:00 v Praze); [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s CGM před 4 min, nocí z [`_series`](#symbol-3c166e18f34bce30) za 180 min a tepem `None` (komentář: starší APK bez hlášení).

**Požadovaný assert contract:** `state` je `degraded`, mezi důvody je `heartbeat_never` a `heartbeat.supported` je False.

**Meze:** Jeden vstup. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-7ce8a2788db8a51d"></a>
#### 18. Starý tep je kritický, i když CGM teče

**ID:** `SYMBOL-7ce8a2788db8a51d` · **Funkce:** `404–418` · **Původní název:** `test_stale_heartbeat_is_critical_even_when_cgm_flows`

**Příprava:** Čas 31. 8. 2026 01:00 UTC (03:00 v Praze); [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s CGM před 4 min, nocí z [`_series`](#symbol-3c166e18f34bce30) za 180 min a tepem z [`_healthy_hb`](#symbol-ce327bc7eaf68860) přijatým před 4 h.

**Požadovaný assert contract:** `state` je `critical` a mezi důvody je `heartbeat_stale`.

**Meze:** Hranici stáří tepu případ neprochází. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-decfcb03aa1728b9"></a>
#### 19. Nezahájený dohled není poplach

**ID:** `SYMBOL-decfcb03aa1728b9` · **Funkce:** `421–428` · **Původní název:** `test_never_started_is_not_an_alarm`

**Příprava:** [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) bez CGM, bez nočních časů a bez tepu.

**Požadovaný assert contract:** `state` je `not_started` a důvody jsou přesně `never_reported`.

**Meze:** Jeden vstup. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-c08e77e90656b045"></a>
#### 20. Krátký výpadek nebudí

**ID:** `SYMBOL-c08e77e90656b045` · **Funkce:** `436–450` · **Původní název:** `test_short_outage_does_not_raise_alarm`

**Příprava:** Čas 31. 8. 2026 01:00 UTC (03:00 v Praze); CGM před 40 min, noc z [`_series`](#symbol-3c166e18f34bce30) končící před 40 min, zdravý tep.

**Požadovaný assert contract:** `state` je `degraded`, mezi důvody je `cgm_gap_short` a není `cgm_gap_night_now`.

**Meze:** Hranici prahu případ neprochází. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-76f02e8556750300"></a>
#### 21. Dlouhý noční výpadek je kritický

**ID:** `SYMBOL-76f02e8556750300` · **Funkce:** `453–464` · **Původní název:** `test_long_night_outage_raises_alarm`

**Příprava:** Čas 31. 8. 2026 01:00 UTC (03:00 v Praze); CGM i jediný noční čas před 4 h, zdravý tep.

**Požadovaný assert contract:** `state` je `critical` a mezi důvody je `cgm_gap_night_now`.

**Meze:** Samotné odeslání notifikace se netestuje. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-50cd843a5ea3d99c"></a>
#### 22. Stejná díra ve dne je jen `degraded`

**ID:** `SYMBOL-50cd843a5ea3d99c` · **Funkce:** `467–481` · **Původní název:** `test_same_gap_in_daytime_is_only_degraded`

**Příprava:** Čas 31. 8. 2026 12:00 UTC (14:00 v Praze); CGM před 4 h, noc z [`_series`](#symbol-3c166e18f34bce30) končící 06:00 UTC, zdravý tep.

**Požadovaný assert contract:** `state` je `degraded`, mezi důvody je `cgm_gap_short` a není `cgm_gap_now`.

**Meze:** Jeden denní čas. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-ce51e75fa97e4830"></a>
#### 23. Noční díra je ráno vidět, ale nebudí

**ID:** `SYMBOL-ce51e75fa97e4830` · **Funkce:** `484–503` · **Původní název:** `test_last_night_gap_is_visible_in_the_morning_but_does_not_page`

**Příprava:** Čas 31. 8. 2026 07:00 UTC (09:00 v Praze); CGM před 4 min; noční časy jen 20:00 až 21:00 UTC předchozího dne; zdravý tep.

**Požadovaný assert contract:** `state` je `degraded`, mezi důvody je `cgm_gap_last_night`, `cgm.night_max_gap_seconds` je aspoň 3 h a konec nočního okna je 31. 8. 06:00 UTC ve tvaru se `Z`.

**Meze:** Jeden ranní scénář. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-442d7ab0180e1821"></a>
#### 24. Stavy blokující alarm jsou kritické

**ID:** `SYMBOL-442d7ab0180e1821` · **Funkce:** `520–531` · **Dekorátor:** ř. 511–519 · **Původní název:** `test_alarm_blocking_states_are_critical`

**Příprava:** Parametrizace čtyř přepisů zdravého tepu: vypnuté notifikace, vypnutý monitoring, vypnutý alarm nízké hodnoty a porucha backendového tokenu `no_token`; čas 31. 8. 2026 01:00 UTC (03:00 v Praze).

**Požadovaný assert contract:** `state` je `critical` a mezi důvody je očekávaný důvod (`notifications_denied`, `monitoring_disabled`, `low_alarm_off`, `backend_token_fault`).

**Meze:** Jeden přepis na běh; kombinace se nezkoušejí. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-6e66793e5ee4d10c"></a>
#### 25. Zhoršující stavy jsou vidět, ale nebudí

**ID:** `SYMBOL-6e66793e5ee4d10c` · **Funkce:** `544–555` · **Dekorátor:** ř. 534–543 · **Původní název:** `test_degrading_states_are_visible_but_do_not_page`

**Příprava:** Parametrizace pěti přepisů: zakázané přesné alarmy, optimalizace baterie, režim Nerušit bez výjimky, neběžící služba v popředí a nenastavený watchdog.

**Požadovaný assert contract:** `state` je `degraded` a mezi důvody je očekávaný důvod (`exact_alarms_denied`, `battery_optimized`, `dnd_may_silence`, `fgs_not_running`, `watchdog_not_armed`).

**Meze:** Jeden přepis na běh. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-b166705fc4052f24"></a>
#### 26. Vystřelený watchdog se hlásí

**ID:** `SYMBOL-b166705fc4052f24` · **Funkce:** `558–571` · **Původní název:** `test_watchdog_fired_is_reported`

**Příprava:** Čas 31. 8. 2026 07:00 UTC; noc za 600 min; tep s watchdogem vystřeleným před 5 h a počtem 1.

**Požadovaný assert contract:** Mezi důvody je `watchdog_fired_recently` a `watchdog.fired_count` je 1.

**Meze:** Stav `state` případ nečte. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-1a3e6cf9fc3532c0"></a>
#### 27. Neznámý tep není zdravý

**ID:** `SYMBOL-1a3e6cf9fc3532c0` · **Funkce:** `574–586` · **Původní název:** `test_unknown_is_never_reported_as_healthy`

**Příprava:** Tep jen s časem přijetí před 5 min (ostatní pole chybí); jinak jako zdravý pacient.

**Požadovaný assert contract:** `state` není `ok`.

**Meze:** Konkrétní výsledný stav ani důvody případ nepožaduje. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-967d673251603461"></a>
#### 28. Účet ze seedu je pacient, pokud není výslovně servisní

**ID:** `SYMBOL-967d673251603461` · **Funkce:** `605–612` · **Původní název:** `test_seed_account_is_a_patient_unless_explicitly_listed`

**Příprava:** [`is_service_account`](../backend/dohled-pacientu.md#symbol-3c62c5b7881738c7) se `created_via` `seed` pro syntetický e-mail pacienta a pro e-mail ze seznamu `SERVICE` (e-maily se neopisují).

**Požadovaný assert contract:** První účet není servisní, druhý je.

**Meze:** Dva syntetické e-maily. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-31ae6104f4f52eff"></a>
#### 29. Příznak `service` stačí bez konfigurace

**ID:** `SYMBOL-31ae6104f4f52eff` · **Funkce:** `615–619` · **Původní název:** `test_created_via_service_needs_no_config_change`

**Příprava:** [`is_service_account`](../backend/dohled-pacientu.md#symbol-3c62c5b7881738c7) se `created_via` `service` a prázdným seznamem servisních e-mailů.

**Požadovaný assert contract:** Účet je servisní.

**Meze:** Jeden vstup. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-9a03838a70530ab0"></a>
#### 30. Neznámý účet je pacient

**ID:** `SYMBOL-9a03838a70530ab0` · **Funkce:** `622–632` · **Původní název:** `test_unknown_account_is_treated_as_a_patient`

**Příprava:** [`is_service_account`](../backend/dohled-pacientu.md#symbol-3c62c5b7881738c7) pro `None`, prázdné řetězce, pozvaný účet a e-mail, který servisní adresu jen obsahuje jako předponu.

**Požadovaný assert contract:** Ani jeden účet není servisní.

**Meze:** Čtyři syntetické vstupy. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-fff84339348c2917"></a>
#### 31. Seznam z konfigurace snese mezery a velká písmena

**ID:** `SYMBOL-fff84339348c2917` · **Funkce:** `635–643` · **Původní název:** `test_config_list_tolerates_spaces_and_capitals`

**Příprava:** [`service_account_emails`](../backend/dohled-pacientu.md#symbol-6ab15829d511f628) pro řetězec se dvěma adresami, mezerami, velkými písmeny a prázdnými položkami a pro prázdný řetězec.

**Požadovaný assert contract:** Výsledek je množina dvou adres malými písmeny bez mezer; prázdný řetězec dá prázdnou množinu; [`is_service_account`](../backend/dohled-pacientu.md#symbol-3c62c5b7881738c7) pozná servisní adresu i s mezerami a velkými písmeny.

**Meze:** Adresy se na stránce neopisují. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-84fe80dd987a52ed"></a>
#### 32. Rozdělení ponechá majitele a vyřadí servisní účet

**ID:** `SYMBOL-84fe80dd987a52ed` · **Funkce:** `646–656` · **Původní název:** `test_split_keeps_owner_and_drops_the_service_account`

**Příprava:** [`split_service_accounts`](../backend/dohled-pacientu.md#symbol-704d6045fd8ce509) pro čtyři řádky: pacient (`seed`), servisní adresa (`seed`), pozvaný tester a účet se `service`.

**Požadovaný assert contract:** Pacienti jsou 1 a 3 a vyřazené jsou 2 účty.

**Meze:** Jeden syntetický seznam. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-752c3db34eabb17e"></a>
#### 33. Vyřazený servisní účet neovlivní stav platformy

**ID:** `SYMBOL-752c3db34eabb17e` · **Funkce:** `659–669` · **Původní název:** `test_excluded_service_account_cannot_affect_platform_state`

**Příprava:** [`split_service_accounts`](../backend/dohled-pacientu.md#symbol-704d6045fd8ce509) pro pacienta a servisní účet; [`worst_state`](../backend/dohled-pacientu.md#symbol-c4aac865adc22a5a) pro stavy `ok` a `not_started` a pro samotné `ok`.

**Požadovaný assert contract:** Účet 2 mezi pacienty není a vyřazený je 1; `ok` + `not_started` dá `not_started`; samotné `ok` dá `ok`.

**Meze:** Druhá část jen ukazuje, co by servisní účet způsobil; propojení se skutečným přehledem se netestuje. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-f750e4ff76b7f254"></a>
#### 34. Skutečný nález dál vyhrává

**ID:** `SYMBOL-f750e4ff76b7f254` · **Funkce:** `672–676` · **Původní název:** `test_real_finding_still_wins`

**Příprava:** [`worst_state`](../backend/dohled-pacientu.md#symbol-c4aac865adc22a5a) pro `ok`, `degraded` a `critical`.

**Požadovaný assert contract:** Výsledek je `critical`.

**Meze:** Jen pořadí stavů. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

<a id="symbol-6d4577dc7d77f705"></a>
#### 35. Prázdný seznam nikoho nevyřadí

**ID:** `SYMBOL-6d4577dc7d77f705` · **Funkce:** `679–684` · **Původní název:** `test_empty_config_excludes_nothing`

**Příprava:** [`split_service_accounts`](../backend/dohled-pacientu.md#symbol-704d6045fd8ce509) pro dva účty se `seed` a prázdný seznam servisních e-mailů.

**Požadovaný assert contract:** Pacienti jsou 1 a 2 a vyřazeno je 0.

**Meze:** Jeden vstup. Vazba: bez CALC karty (přijatá reference dohledu pacientů CALC ID nemá; případ kontroluje stavy a důvody hodnocení).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-patient-ops-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_patient_ops_2026_08.py` · **Umístění:** `1–689` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje čtyři hlídané věci. Před importy aplikace nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Importuje `pytest`, `ValidationError`, `ZoneInfo`, [`DeviceMonitorHeartbeat`](../backend/modely.md#symbol-aa90eb36cd5cb31e), `MonitorHeartbeatIn` a funkce [`Thresholds`](../backend/dohled-pacientu.md#symbol-136af499dd447ac6), [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099), [`is_night`](../backend/dohled-pacientu.md#symbol-f39e99c092c9c029), [`is_service_account`](../backend/dohled-pacientu.md#symbol-3c62c5b7881738c7), [`max_gap_seconds`](../backend/dohled-pacientu.md#symbol-07afa0a11cabea36), [`night_window`](../backend/dohled-pacientu.md#symbol-5dd52d8edc16b98a), [`pseudonym`](../backend/dohled-pacientu.md#symbol-1096197f59a7090b), [`service_account_emails`](../backend/dohled-pacientu.md#symbol-6ab15829d511f628), [`split_service_accounts`](../backend/dohled-pacientu.md#symbol-704d6045fd8ce509) a [`worst_state`](../backend/dohled-pacientu.md#symbol-c4aac865adc22a5a). Komentářový blok před případy servisních účtů popisuje produkční situaci se dvěma účty `seed`.

<a id="symbol-720ff4fe53e16df8"></a>
#### `_utc`

**ID:** `SYMBOL-720ff4fe53e16df8` · **Umístění:** `55–56` · **Role:** pomocná definice

Vrátí `datetime` z předaných složek se zónou UTC. Podle výskytu jména ve zdroji ho používá 22 z 35 případů modulu (č. 5, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27).

<a id="symbol-ce327bc7eaf68860"></a>
#### `_healthy_hb`

**ID:** `SYMBOL-ce327bc7eaf68860` · **Umístění:** `59–108` · **Role:** pomocná definice

Vstupy čas a přepisy. Vrátí slovník zdravého tepu telefonu (přijetí před 5 min, běžící služba, cykly, poslední čtení a odeslání před 4 min, nulové chyby, nastavený watchdog, udělená oprávnění a aktivní alarmy, připojený zdroj `dexcom`, `hc_permissions_granted` True, verze aplikace 1.42.0+142, Android SDK 36) a přepíše ho předanými hodnotami. Dlouhý komentář vysvětluje doplnění `hc_permissions_granted` 22. 9. 2026. Podle výskytu jména ve zdroji ho používá 11 z 35 případů modulu (č. 5, 11, 16, 18, 20, 21, 22, 23, 24, 25, 26); dále helper [`_hc`](#symbol-f1a4359c1722785b).

<a id="symbol-3c166e18f34bce30"></a>
#### `_series`

**ID:** `SYMBOL-3c166e18f34bce30` · **Umístění:** `111–116` · **Role:** pomocná definice

Vstupy konec, počet minut zpět a krok (výchozí 5). Vrátí seznam časů od konce zpět po kroku včetně obou okrajů. Podle výskytu jména ve zdroji ho používá 12 z 35 případů modulu (č. 5, 11, 16, 17, 18, 20, 22, 23, 24, 25, 26, 27); dále helper [`_hc`](#symbol-f1a4359c1722785b).

<a id="symbol-f474241863615869"></a>
#### `_walk`

**ID:** `SYMBOL-f474241863615869` · **Umístění:** `158–166` · **Role:** pomocná definice

Generátor: rekurzivně projde slovníky a seznamy a vydá dvojice (cesta, listová hodnota). Podle výskytu jména ve zdroji ho používá 1 z 35 případů modulu (č. 5).

<a id="symbol-f1a4359c1722785b"></a>
#### `_hc`

**ID:** `SYMBOL-f1a4359c1722785b` · **Umístění:** `283–297` · **Role:** pomocná definice

Vstupy čas, `hc_permissions_granted` a verze aplikace (výchozí 1.42.0+142). Vrátí výsledek [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) se zdravým tepem s dosazenými hodnotami a `hc_expected=True` (docstring: bez něj nálezy Health Connect nevznikají). Podle výskytu jména ve zdroji ho používají 4 z 35 případů modulu (č. 12, 13, 14, 15).

## Modul 6: `test_perf_conga_eating_2026_07.py`

**Zdroj:** `backend/tests/test_perf_conga_eating_2026_07.py`

Serverový modul hlídá rovnocennost dvou zrychlení reportu (PERF-FIX 2026-07): [`_calc_conga`](../backend/report-numerika-a-bloky.md#symbol-f9e175a9c63b985e) s bisectem nad předpočítaným seznamem časů a [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) s předpočtem nočních hodnot. Jako orákulum slouží podle docstringu původní algoritmy zkopírované z dřívější revize: [`_orig_conga`](#symbol-6755b4662046374b), [`_orig_night_vals`](#symbol-2a4a455cd7a67aa1) a [`_orig_late_hyper_pct`](#symbol-a9473eebac28b7e3). Shodu CONGA pro n = 1, 2 a 4 se sdíleným seznamem časů i bez něj ověřuje [`_assert_conga_equiv`](#symbol-8aec168437b40bfc); řádky CGM staví [`_row`](#symbol-d00cd8cc21090b51) a [`_series`](#symbol-cf0891a22ef61642), snídani mimo noční okno [`_breakfast`](#symbol-15acb24712e2cd5c) a klíč výsledku čte [`_late_hyper_from_result`](#symbol-017c1008ec0cb696). Glykémie v mmol/l jsou syntetické. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; [`setup_schema`](#symbol-0a13e0560f401531) přepisuje session fixture conftestu. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-c69f7bf1705b7b47"></a>
#### 1. CONGA pro prázdná data

**ID:** `SYMBOL-c69f7bf1705b7b47` · **Funkce:** `144–145` · **Původní název:** `test_conga_empty`

**Příprava:** Prázdný seznam řádků.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Konkrétní hodnotu výsledku nepožaduje. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-6df3486201919986"></a>
#### 2. CONGA pro jediný řádek

**ID:** `SYMBOL-6df3486201919986` · **Funkce:** `148–150` · **Původní název:** `test_conga_single_row`

**Příprava:** Jeden řádek 6,0 mmol/l.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Konkrétní hodnotu nepožaduje. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-1033dda50d50faa6"></a>
#### 3. CONGA při méně než deseti párech

**ID:** `SYMBOL-1033dda50d50faa6` · **Funkce:** `153–158` · **Původní název:** `test_conga_below_10_pairs_returns_none`

**Příprava:** Pět řádků po 60 min (5,0 až 9,0); komentář uvádí 4 páry pro n = 1.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Název a docstring slibují `conga_value` `None`; kód ověřuje jen shodu nové a původní cesty, `None` přímo nevyžaduje. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-c8df2357bad1279f"></a>
#### 4. CONGA pro hustá pětiminutová data jednoho dne

**ID:** `SYMBOL-c8df2357bad1279f` · **Funkce:** `161–165` · **Původní název:** `test_conga_dense_5min_one_day`

**Příprava:** 288 řádků po 5 min s pilovitým průběhem od 6,0 do 8,875 (perioda 24 řádků).

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Jeden syntetický průběh. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-1efe3d4b9d83aa09"></a>
#### 5. CONGA pro střídavé hodnoty

**ID:** `SYMBOL-1efe3d4b9d83aa09` · **Funkce:** `168–172` · **Původní název:** `test_conga_alternating_values`

**Příprava:** 120 řádků po 5 min střídavě 4,0 a 12,0.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Jeden syntetický průběh. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-5ffb00e92adf3d6b"></a>
#### 6. CONGA při nepravidelných mezerách

**ID:** `SYMBOL-5ffb00e92adf3d6b` · **Funkce:** `175–186` · **Původní název:** `test_conga_irregular_gaps`

**Příprava:** Řádky s kroky z dvacetiprvkového seznamu (5 až 65 min) opakovaného třikrát a hodnotami 5,0 až 11,0.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Které páry padnou na hranu tolerance ±7,5 min, případ samostatně nekontroluje. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-649b600f8c05e63d"></a>
#### 7. CONGA s partnery přesně na hranách okna

**ID:** `SYMBOL-649b600f8c05e63d` · **Funkce:** `189–199` · **Původní název:** `test_conga_exact_window_boundaries`

**Příprava:** Šestnáct řádků s odstupy 52,5 / 60 / 67,5 min od celých hodin; seřazení přes vnořenou lambdu podle času.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Docstring mluví o shodném výběru partnera a inkluzi hranic; kód to ověřuje jen shodou s orákulem. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-bc74107f7895d595"></a>
#### 8. CONGA přes podzimní změnu času

**ID:** `SYMBOL-bc74107f7895d595` · **Funkce:** `202–207` · **Původní název:** `test_conga_dst_autumn_times`

**Příprava:** 200 řádků po 5 min od 25. 10. 2026 00:00 UTC.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Časy jsou v UTC; místní čas se nepočítá. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-9d59eb1159322800"></a>
#### 9. CONGA přes jarní změnu času

**ID:** `SYMBOL-9d59eb1159322800` · **Funkce:** `210–214` · **Původní název:** `test_conga_dst_spring_times`

**Příprava:** 200 řádků po 5 min od 29. 3. 2026 00:00 UTC.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Časy jsou v UTC. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-56ed1857cd748127"></a>
#### 10. CONGA přes několik dní

**ID:** `SYMBOL-56ed1857cd748127` · **Funkce:** `217–221` · **Původní název:** `test_conga_multi_day_span`

**Příprava:** 4 × 288 řádků po 5 min.

**Požadovaný assert contract:** Shoda nové a původní CONGA přes [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

**Meze:** Jeden syntetický průběh. Vazba: [CALC-CONGA-MODD](../../medicina/statistiky.md).

<a id="symbol-bda74e09b9ea59e4"></a>
#### 11. Okno jídla bez jídel

**ID:** `SYMBOL-bda74e09b9ea59e4` · **Funkce:** `232–235` · **Původní název:** `test_eating_empty_meals`

**Příprava:** [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) s prázdnými jídly i CGM.

**Požadovaný assert contract:** Výsledek je přesně `{"days_with_data": 0}`.

**Meze:** Docstring uvádí „obě cesty“; kód volá jen novou funkci, orákulum ne. Platí kód. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-55443927d37a9d40"></a>
#### 12. Pozdní den bez nočních dat

**ID:** `SYMBOL-55443927d37a9d40` · **Funkce:** `248–255` · **Původní název:** `test_eating_single_late_day_no_night_data`

**Příprava:** Snídaně z [`_breakfast`](#symbol-15acb24712e2cd5c) a jídlo 13. 7. 18:00 UTC (20:00 v Praze), bez CGM.

**Požadovaný assert contract:** Hodnota je `None` a rovná se orákulu.

**Meze:** Jeden den. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-99d5fdae97a1f509"></a>
#### 13. Pozdní den s vysokou nocí

**ID:** `SYMBOL-99d5fdae97a1f509` · **Funkce:** `258–268` · **Původní název:** `test_eating_late_day_with_night_hyper`

**Příprava:** Jídlo 13. 7. 19:00 UTC; 60 nočních hodnot 11,5 od 20:00 UTC.

**Požadovaný assert contract:** Hodnota `late_meal_night_hyper_pct` z [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) (přes [`_late_hyper_from_result`](#symbol-017c1008ec0cb696)) se rovná orákulu [`_orig_late_hyper_pct`](#symbol-a9473eebac28b7e3) a je 100,0.

**Meze:** Jeden den. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-078c7bc9ad03507b"></a>
#### 14. Pozdní den s nocí v rozsahu

**ID:** `SYMBOL-078c7bc9ad03507b` · **Funkce:** `271–279` · **Původní název:** `test_eating_late_day_night_in_range`

**Příprava:** Jídlo 13. 7. 19:00 UTC; 60 nočních hodnot 6,0.

**Požadovaný assert contract:** Hodnota `late_meal_night_hyper_pct` z [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) (přes [`_late_hyper_from_result`](#symbol-017c1008ec0cb696)) se rovná orákulu [`_orig_late_hyper_pct`](#symbol-a9473eebac28b7e3) a je 0,0.

**Meze:** Jeden den. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-77e915d4f37420e7"></a>
#### 15. Čtení přesně na hranách 22:00 a 04:00

**ID:** `SYMBOL-77e915d4f37420e7` · **Funkce:** `282–296` · **Původní název:** `test_eating_boundary_exact_2200_and_0400`

**Příprava:** Jídlo 13. 7. 18:30 UTC; čtení 12,0 ve 22:00, 01:00 a 03:59 pražského času a 3,0 ve 04:00.

**Požadovaný assert contract:** Hodnota `late_meal_night_hyper_pct` z [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) (přes [`_late_hyper_from_result`](#symbol-017c1008ec0cb696)) se rovná orákulu [`_orig_late_hyper_pct`](#symbol-a9473eebac28b7e3).

**Meze:** Docstring říká, že 22:00 do noci patří a 04:00 už ne; kód to ověřuje jen shodou s orákulem. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-bca4dc2ea3a3442f"></a>
#### 16. Více pozdních dnů se smíšenými nocemi

**ID:** `SYMBOL-bca4dc2ea3a3442f` · **Funkce:** `299–312` · **Původní název:** `test_eating_multi_late_days_mixed`

**Příprava:** Pět dnů od 10. 7. s jídlem 19:00 UTC; sudé noci 11,0, liché 6,0 (60 hodnot).

**Požadovaný assert contract:** Hodnota `late_meal_night_hyper_pct` z [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) (přes [`_late_hyper_from_result`](#symbol-017c1008ec0cb696)) se rovná orákulu [`_orig_late_hyper_pct`](#symbol-a9473eebac28b7e3).

**Meze:** Konkrétní procento nepožaduje. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-a32a40803d7ac513"></a>
#### 17. Čtení po půlnoci patří noci předchozího dne

**ID:** `SYMBOL-a32a40803d7ac513` · **Funkce:** `315–324` · **Původní název:** `test_eating_night_readings_spill_previous_day`

**Příprava:** Jídlo 13. 7. 19:00 UTC; 18 čtení 10,5 po 10 min od 22:30 UTC.

**Požadovaný assert contract:** Hodnota `late_meal_night_hyper_pct` z [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) (přes [`_late_hyper_from_result`](#symbol-017c1008ec0cb696)) se rovná orákulu [`_orig_late_hyper_pct`](#symbol-a9473eebac28b7e3).

**Meze:** Konkrétní procento nepožaduje. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-80f048bfc9fa55ac"></a>
#### 18. Noc přes podzimní změnu času

**ID:** `SYMBOL-80f048bfc9fa55ac` · **Funkce:** `327–336` · **Původní název:** `test_eating_dst_autumn_night`

**Příprava:** Jídlo 24. 10. 18:00 UTC; 90 čtení po 5 min od 20:00 UTC s hodnotami 10,0 až 14,0.

**Požadovaný assert contract:** Hodnota `late_meal_night_hyper_pct` z [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6) (přes [`_late_hyper_from_result`](#symbol-017c1008ec0cb696)) se rovná orákulu [`_orig_late_hyper_pct`](#symbol-a9473eebac28b7e3).

**Meze:** Konkrétní procento nepožaduje. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-d81ad0c6e0c1ced6"></a>
#### 19. Smíšený vstup s časy bez zóny

**ID:** `SYMBOL-d81ad0c6e0c1ced6` · **Funkce:** `339–351` · **Původní název:** `test_eating_full_result_matches_oracle_hyper`

**Příprava:** Čtyři jídla 11. a 12. 7. s časy bez zóny; dvě noci po 50 čteních (11,0 a 6,5).

**Požadovaný assert contract:** Klíč `late_meal_night_hyper_pct` výsledku se rovná orákulu.

**Meze:** Ostatní klíče výsledku případ neporovnává. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-perf-conga-eating-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_perf_conga_eating_2026_07.py` · **Umístění:** `1–351` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje oba refaktory a orákula. Importuje `statistics`, `datetime`, `SimpleNamespace`, `ZoneInfo`, `pytest` a funkce [`_calc_conga`](../backend/report-numerika-a-bloky.md#symbol-f9e175a9c63b985e) a [`_calc_eating_window`](../backend/report-jidlo-noc-stacking.md#symbol-47f99d03f88588f6). Konstanta `_TZ` (Europe/Prague) nemá vlastní identitu.

<a id="symbol-0a13e0560f401531"></a>
#### `setup_schema`

**ID:** `SYMBOL-0a13e0560f401531` · **Umístění:** `36–38` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-6755b4662046374b"></a>
#### `_orig_conga`

**ID:** `SYMBOL-6755b4662046374b` · **Umístění:** `45–65` · **Role:** pomocná definice

Orákulum: u jednotlivých řádků hledá zpětně předchozí řádek ve vzdálenosti n hodin ±7,5 min, sbírá rozdíly a při méně než 10 párech vrátí `conga_value` `None`, jinak výběrovou SD zaokrouhlenou na 3 místa; vrací i `n_pairs`. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_assert_conga_equiv`](#symbol-8aec168437b40bfc).

<a id="symbol-2a4a455cd7a67aa1"></a>
#### `_orig_night_vals`

**ID:** `SYMBOL-2a4a455cd7a67aa1` · **Umístění:** `68–82` · **Role:** pomocná definice

Orákulum: hodnoty řádků, jejichž pražský čas leží v [D 22:00, D+1 04:00); čas bez zóny bere jako UTC. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_orig_late_hyper_pct`](#symbol-a9473eebac28b7e3).

<a id="symbol-a9473eebac28b7e3"></a>
#### `_orig_late_hyper_pct`

**ID:** `SYMBOL-a9473eebac28b7e3` · **Umístění:** `85–109` · **Role:** pomocná definice

Orákulum procenta pozdních dnů s vysokou nocí: den s posledním jídlem po 19:00 a aspoň třemi nočními hodnotami je vysoký, když průměr noci přesáhne 9,0 nebo maximum 11,0; bez jídel nebo bez hodnocených dnů vrátí `None`, jinak procento na 1 místo. Podle výskytu jména ve zdroji ho používá 8 z 19 případů modulu (č. 12, 13, 14, 15, 16, 17, 18, 19).

<a id="symbol-d00cd8cc21090b51"></a>
#### `_row`

**ID:** `SYMBOL-d00cd8cc21090b51` · **Umístění:** `114–115` · **Role:** pomocná definice

Vrátí `SimpleNamespace` s časem a hodnotou. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 2, 6, 7, 15); dále helper [`_series`](#symbol-cf0891a22ef61642).

<a id="symbol-cf0891a22ef61642"></a>
#### `_series`

**ID:** `SYMBOL-cf0891a22ef61642` · **Umístění:** `118–121` · **Role:** pomocná definice

Vstupy začátek v UTC, krok v minutách a hodnoty; vrátí řádky přes [`_row`](#symbol-d00cd8cc21090b51). Podle výskytu jména ve zdroji ho používá 12 z 19 případů modulu (č. 3, 4, 5, 8, 9, 10, 13, 14, 16, 17, 18, 19).

<a id="symbol-3a8afa51da76b9f9"></a>
#### `_meal`

**ID:** `SYMBOL-3a8afa51da76b9f9` · **Umístění:** `124–125` · **Role:** pomocná definice

Vrátí předaný čas beze změny. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu ani jiná definice nevolá.

<a id="symbol-8aec168437b40bfc"></a>
#### `_assert_conga_equiv`

**ID:** `SYMBOL-8aec168437b40bfc` · **Umístění:** `132–141` · **Role:** pomocná definice

Pro n = 1, 2 a 4 ověří, že [`_calc_conga`](../backend/report-numerika-a-bloky.md#symbol-f9e175a9c63b985e) se sdíleným seznamem časů i bez něj vrátí totéž co [`_orig_conga`](#symbol-6755b4662046374b). Podle výskytu jména ve zdroji ho používá 10 z 19 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10).

<a id="symbol-017c1008ec0cb696"></a>
#### `_late_hyper_from_result`

**ID:** `SYMBOL-017c1008ec0cb696` · **Umístění:** `228–229` · **Role:** pomocná definice

Vrátí z výsledku klíč `late_meal_night_hyper_pct`. Podle výskytu jména ve zdroji ho používá 7 z 19 případů modulu (č. 12, 13, 14, 15, 16, 17, 18).

<a id="symbol-15acb24712e2cd5c"></a>
#### `_breakfast`

**ID:** `SYMBOL-15acb24712e2cd5c` · **Umístění:** `238–245` · **Role:** pomocná definice

Vrátí snídani v 07:00 UTC daného dne. Docstring vysvětluje, že obchází pád ladicího logu při chybějícím prvním jídle a že leží mimo noční okno. Podle výskytu jména ve zdroji ho používá 7 z 19 případů modulu (č. 12, 13, 14, 15, 16, 17, 18).

## Modul 7: `test_pizza_b8_2026_10_02.py`

**Zdroj:** `backend/tests/test_pizza_b8_2026_10_02.py`

Serverový modul B8 (medicínský audit 2026-10, implementace 2. 10. 2026) testuje bez databáze čisté části druhé dávky jídla v `meal_protocol_service`: klasifikaci první a druhé dávky (B8.1), filtr protokolů v dotazu (B8.1b), dotaz „Byla to pizza dávka?“ s migrací 0097 (B8.2) a stropy a upozornění velikosti (B8.4). Akce jídla staví [`_b`](#symbol-02f261d2501dbc4e) a [`_jidlo`](#symbol-72bd969a4b40cf13), minimální dávku [`_D`](#symbol-d99bf16743c2c17e), zachycení SQL [`_ZachytDb`](#symbol-d6c422574a46207c) s [`_PrazdnyVysledek`](#symbol-16b40f01039eb264) a normalizaci druhé dávky volá [`_norm`](#symbol-803cb42587b7e78c). Podle docstringu jsou čísla testovací, ne doporučení dávky; výpočet dávky stránka nehodnotí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Modul nepřepisuje `setup_schema`, takže při běhu pod conftestem platí automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-8d7e9214950896c9"></a>
#### 1. Jediná dávka v +47 min není druhá dávka

**ID:** `SYMBOL-8d7e9214950896c9` · **Funkce:** `49–52` · **Původní název:** `test_b81_jedina_davka_v_plus_47_neni_pizza_2026_10_02`

**Příprava:** Jídlo s jedinou dávkou 6,0 U v +47 min přiřazenou k jídlu.

**Požadovaný assert contract:** [`druhe_davky_pizzy`](../backend/protokoly-jidel.md#symbol-a819217035777df2) vrátí prázdný seznam.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-4102ba865f87a60d"></a>
#### 2. Dávky 12 U v +2 a 10 U v +90 dají druhou dávku 10 U

**ID:** `SYMBOL-4102ba865f87a60d` · **Funkce:** `55–58` · **Původní název:** `test_b81_12u_v_plus2_a_10u_v_plus90_je_pizza_10u_2026_10_02`

**Příprava:** Dávka 12,0 U v +2 min k jídlu a nepřiřazená 10,0 U v +90 min.

**Požadovaný assert contract:** Množství druhých dávek jsou přesně [10,0].

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-16b2419b606d9984"></a>
#### 3. Dávka v −15 a +90 min dá druhou dávku v +90

**ID:** `SYMBOL-16b2419b606d9984` · **Funkce:** `61–63` · **Původní název:** `test_b81_davka_minus15_a_plus90_je_pizza_2026_10_02`

**Příprava:** Dávka 6,0 U v −15 min k jídlu a 3,0 U v +90 min.

**Požadovaný assert contract:** Časy druhých dávek jsou přesně [90].

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-8bdacd059d5a82af"></a>
#### 4. Korekce v +130 se štítkem „ne“ není druhá dávka

**ID:** `SYMBOL-8bdacd059d5a82af` · **Funkce:** `66–70` · **Původní název:** `test_b81_korekce_plus130_s_label_ne_neni_pizza_2026_10_02`

**Příprava:** Dávka 6,0 U v 0 k jídlu a nepřiřazená 2,0 U v +130 se `pizza_label` `ne`.

**Požadovaný assert contract:** [`druhe_davky_pizzy`](../backend/protokoly-jidel.md#symbol-a819217035777df2) vrátí prázdný seznam.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-6434bcfec5fc9b97"></a>
#### 5. Štítek „ano“ se počítá

**ID:** `SYMBOL-6434bcfec5fc9b97` · **Funkce:** `73–75` · **Původní název:** `test_b81_label_ano_se_pocita_2026_10_02`

**Příprava:** Dávka 6,0 U v 0 k jídlu a 2,0 U v +130 se `pizza_label` `ano`.

**Požadovaný assert contract:** Množství druhých dávek jsou přesně [2,0].

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-7952036a68a55883"></a>
#### 6. Dávka k jinému jídlu není první ani druhá

**ID:** `SYMBOL-7952036a68a55883` · **Funkce:** `78–82` · **Původní název:** `test_b81_davka_k_jinemu_jidlu_neni_prvni_ani_druha_2026_10_02`

**Příprava:** Dávka 2,0 U v +5 s `linked_to` `other_meal` a nepřiřazená 4,0 U v +60.

**Požadovaný assert contract:** [`druhe_davky_pizzy`](../backend/protokoly-jidel.md#symbol-a819217035777df2) vrátí prázdný seznam (podle docstringu je +60 první, pozdní dávka).

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-7b87ee9d94517321"></a>
#### 7. Prostřik není první dávka

**ID:** `SYMBOL-7b87ee9d94517321` · **Funkce:** `85–87` · **Původní název:** `test_b81_prostrik_neni_prvni_davka_2026_10_02`

**Příprava:** Prostřik 2,0 U v 0 (`is_prime`) a 5,0 U v +75.

**Požadovaný assert contract:** [`druhe_davky_pizzy`](../backend/protokoly-jidel.md#symbol-a819217035777df2) vrátí prázdný seznam.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-252937e3133d9ddd"></a>
#### 8. Dávka před oknem −30 min není první

**ID:** `SYMBOL-252937e3133d9ddd` · **Funkce:** `90–95` · **Původní název:** `test_b81_davka_pred_oknem_minus30_neni_prvni_2026_10_02`

**Příprava:** Dávky 1,0 U v −60, 6,0 U v +2 k jídlu a 3,0 U v +90.

**Požadovaný assert contract:** [`prvni_davka_jidla`](../backend/protokoly-jidel.md#symbol-dc811db81a48efc8) ukáže na akci v +2 a časy druhých dávek jsou [90].

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-11c435a5b99f1b1c"></a>
#### 9. Bez dávky v okně není druhá dávka

**ID:** `SYMBOL-11c435a5b99f1b1c` · **Funkce:** `98–102` · **Původní název:** `test_b81_bez_davky_v_okne_zadna_druha_2026_10_02`

**Příprava:** Jídlo jen s dávkou v −60; prázdný seznam a `None`.

**Požadovaný assert contract:** [`prvni_davka_jidla`](../backend/protokoly-jidel.md#symbol-dc811db81a48efc8) vrátí `None`; [`druhe_davky_pizzy`](../backend/protokoly-jidel.md#symbol-a819217035777df2) vrátí prázdný seznam pro jídlo, prázdný seznam i `None`.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-fe07c56fd3570852"></a>
#### 10. Stará funkce potlačení z křivky se nemění

**ID:** `SYMBOL-fe07c56fd3570852` · **Funkce:** `105–110` · **Původní název:** `test_b21_potlaceni_z_krivky_ctete_starou_funkci_beze_zmeny_2026_10_02`

**Příprava:** [`je_druha_davka_pizzy`](../backend/protokoly-jidel.md#symbol-a313ec418b1e5623) pro jednotlivé dávky v +47 (k jídlu), +130 se štítkem `ne` a +47 k jinému jídlu.

**Požadovaný assert contract:** První dvě jsou pro ni „druhá dávka“, třetí ne.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-88edaa9703410bd3"></a>
#### 11. Ptát se u druhé dávky

**ID:** `SYMBOL-88edaa9703410bd3` · **Funkce:** `117–119` · **Původní název:** `test_b82_ptat_se_u_druhe_davky_2026_10_02`

**Příprava:** Dávka 6,0 U v 0 k jídlu a 3,0 U v +90 označená jako tato dávka.

**Požadovaný assert contract:** [`pizza_dotaz_pro_davku`](../backend/protokoly-jidel.md#symbol-8387b59a5be25eb4) pro +90 vrátí True.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-14b21ff4a8ec9c6d"></a>
#### 12. Neptat se u první dávky

**ID:** `SYMBOL-14b21ff4a8ec9c6d` · **Funkce:** `122–124` · **Původní název:** `test_b82_neptat_se_u_prvni_davky_2026_10_02`

**Příprava:** Jediná dávka 6,0 U v +47 označená jako tato dávka.

**Požadovaný assert contract:** [`pizza_dotaz_pro_davku`](../backend/protokoly-jidel.md#symbol-8387b59a5be25eb4) pro +47 vrátí False.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-9bb3adba0fafff30"></a>
#### 13. Neptat se u označené dávky ani po 6 h

**ID:** `SYMBOL-9bb3adba0fafff30` · **Funkce:** `127–133` · **Původní název:** `test_b82_neptat_se_u_oznacene_ani_po_6h_2026_10_02`

**Příprava:** Tři jídla: druhá dávka v +90 se štítkem `ano`, totéž se štítkem `ne` a druhá dávka v +370.

**Požadovaný assert contract:** [`pizza_dotaz_pro_davku`](../backend/protokoly-jidel.md#symbol-8387b59a5be25eb4) vrátí ve všech třech případech False.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-17a6af2ca4b6732b"></a>
#### 14. Neptat se do 30 min

**ID:** `SYMBOL-17a6af2ca4b6732b` · **Funkce:** `136–138` · **Původní název:** `test_b82_neptat_se_do_30_min_2026_10_02`

**Příprava:** Dávka 6,0 U v 0 a 1,0 U v +25 označená jako tato dávka.

**Požadovaný assert contract:** [`pizza_dotaz_pro_davku`](../backend/protokoly-jidel.md#symbol-8387b59a5be25eb4) pro +25 vrátí False.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-df20c1ba1966a9d1"></a>
#### 15. Povolené hodnoty štítku

**ID:** `SYMBOL-df20c1ba1966a9d1` · **Funkce:** `141–142` · **Původní název:** `test_b82_hodnoty_labelu_2026_10_02`

**Příprava:** Konstanta `PIZZA_LABELS`.

**Požadovaný assert contract:** Rovná se dvojici `ano`, `ne`.

**Meze:** Jen konstanta. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-f20a0d1a8dd0de09"></a>
#### 16. Vyřazené dávky nevedou na dotaz do databáze

**ID:** `SYMBOL-f20a0d1a8dd0de09` · **Funkce:** `161–163` · **Dekorátor:** ř. 156–160 · **Původní název:** `test_b82_dotaz_k_davce_vyradi_bez_dotazu_do_db_2026_10_02`

**Příprava:** Parametrizace pěti dávek [`_D`](#symbol-d99bf16743c2c17e): prostřik, smazaná, typ `long`, štítek `ano` a štítek `ne`; [`pizza_dotaz_k_davce`](../backend/protokoly-jidel.md#symbol-452355e4ecde5c42) se session `None`.

**Požadovaný assert contract:** Výsledek je `None`.

**Meze:** Že se databáze nečte, plyne jen z toho, že session `None` nevyvolá chybu. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-f6b62b207aadaff8"></a>
#### 17. Migrace 0097 navazuje na 0096 a je aditivní

**ID:** `SYMBOL-f6b62b207aadaff8` · **Funkce:** `166–176` · **Původní název:** `test_b82_migrace_0097_navazuje_na_0096_a_je_aditivni_2026_10_02`

**Příprava:** Načtení souboru migrace `0097_pizza_label.py` přes `importlib` a jeho text.

**Požadovaný assert contract:** `revision` je 0097 a `down_revision` 0096; text obsahuje `add_column` a `nullable=True` a právě jeden výskyt `drop_column`.

**Meze:** Komentář říká „jen v downgrade“; kód umístění `drop_column` nekontroluje, jen počet. Migrace se na databázi nespouští. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-50d8fab605f5d2cd"></a>
#### 18. Model dávky má sloupec `pizza_label`

**ID:** `SYMBOL-50d8fab605f5d2cd` · **Funkce:** `179–184` · **Původní název:** `test_b82_model_ma_pizza_label_2026_10_02`

**Příprava:** Sloupec `pizza_label` tabulky [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7).

**Požadovaný assert contract:** Sloupec je `nullable` a délka typu je 4.

**Meze:** Jen tvar modelu. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-00575f450a71f996"></a>
#### 19. Dotaz na protokoly vyřadí sdílený bolus a duplicity

**ID:** `SYMBOL-00575f450a71f996` · **Funkce:** `212–220` · **Dekorátor:** ř. 211 · **Původní název:** `test_b81b_dotaz_vyradi_sdileny_bolus_a_duplicity_2026_10_02`

**Příprava:** [`_ZachytDb`](#symbol-d6c422574a46207c); [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b) pro uživatele 1 a jídlo 10; první zachycený dotaz zkompilovaný s literály.

**Požadovaný assert contract:** Výsledek má `reason` `insufficient_data`; SQL obsahuje `shared_bolus` a podmínku `meal_protocols_1.id > meal_protocols.id`.

**Meze:** Jen text SQL; jeho výsledek nad databází ověřuje modul 8. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-7c8df76222fb2c83"></a>
#### 20. Druhá dávka 10,5 U se ukáže

**ID:** `SYMBOL-7c8df76222fb2c83` · **Funkce:** `236–242` · **Původní název:** `test_b84_10_5u_se_ukaze_2026_10_02`

**Příprava:** [`_norm`](#symbol-803cb42587b7e78c) pro tři dávky 10,5 při porci 1,0, katalogu 1,0 a násobku 1,0.

**Požadovaný assert contract:** `avg_second_dose` 10,5, `second_dose_basis` `scaled_to_portion`, `second_dose_usual_max` 10,5 a `second_dose_above_usual_max` False.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-17d8d0726b7a07dc"></a>
#### 21. Druhá dávka 31 U se skryje

**ID:** `SYMBOL-17d8d0726b7a07dc` · **Funkce:** `245–248` · **Původní název:** `test_b84_31u_skryto_2026_10_02`

**Příprava:** [`_norm`](#symbol-803cb42587b7e78c) pro tři dávky 31,0 s porcemi, katalogem i násobkem 1,0.

**Požadovaný assert contract:** `avg_second_dose` je `None` a `second_dose_basis` `hidden_above_absolute_max`.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-6892a3b580ae38e1"></a>
#### 22. Strop 30 U platí i bez přepočtu na porci

**ID:** `SYMBOL-6892a3b580ae38e1` · **Funkce:** `256–260` · **Dekorátor:** ř. 251–255 · **Původní název:** `test_b84_unscaled_31u_skryto_2026_10_02`

**Příprava:** Parametrizace tří kombinací kontextu (bez ničeho, jen násobek, násobek s katalogem); [`_norm`](#symbol-803cb42587b7e78c) pro tři dávky 31,0.

**Požadovaný assert contract:** `avg_second_dose` je `None` a `second_dose_basis` `hidden_above_absolute_max`.

**Meze:** Komentáře u parametrů jmenují větve `unscaled_*`; kód ověřuje jen výsledek. Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-d7f98ca58a00637e"></a>
#### 23. Bez kontextu porce pod stropem zůstane průměr

**ID:** `SYMBOL-d7f98ca58a00637e` · **Funkce:** `263–268` · **Původní název:** `test_b84_unscaled_pod_stropem_beze_zmeny_cisla_2026_10_02`

**Příprava:** [`_norm`](#symbol-803cb42587b7e78c) pro dávky 2,0, 3,0 a 1,0 bez kontextu.

**Požadovaný assert contract:** `avg_second_dose` 2,0, `second_dose_basis` `unscaled_no_portion_context`, `second_dose_usual_max` 3,0 a `second_dose_above_usual_max` False.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-beb3cbaf3f18c8c7"></a>
#### 24. Osobní maximum je největší skutečně podaná dávka

**ID:** `SYMBOL-beb3cbaf3f18c8c7` · **Funkce:** `271–279` · **Původní název:** `test_b84_osobni_max_prepoctene_na_porci_2026_10_02`

**Příprava:** [`_norm`](#symbol-803cb42587b7e78c) pro dávky 2,0 a 3,0 s porcemi 1,0 a 1,5, katalogem 1,0 a násobkem 2,0.

**Požadovaný assert contract:** `avg_second_dose` 4,0, `second_dose_usual_max` 3,0 a `second_dose_basis` `scaled_above_usual_max`.

**Meze:** Docstring označuje změnu testu (R4, 3. 10. 2026) jako čekající na potvrzení. Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-489b3890d4a1d052"></a>
#### 25. Vydaných 12 U nad osobním maximem 10 U se ukáže s upozorněním

**ID:** `SYMBOL-489b3890d4a1d052` · **Funkce:** `282–291` · **Původní název:** `test_b84_osobni_max_10_vydane_12_nad_maximem_2026_10_02`

**Příprava:** Kopie `_SECOND_DOSE_EMPTY` s `avg_second_dose` 12,0; [`_unscaled_se_stropy`](../backend/protokoly-jidel.md#symbol-e4bb48b5100d3e20) s větví `unscaled_no_portion_context` a dávkami [10,0].

**Požadovaný assert contract:** `avg_second_dose` zůstane 12,0, `second_dose_usual_max` 10,0 a `second_dose_above_usual_max` True.

**Meze:** Volá pomocnou funkci přímo; docstring uvádí, že z průměru týchž dávek tato situace nastat nemůže. Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-bc98646c00676bbf"></a>
#### 26. Přepočet na dvě porce nad osobním maximem

**ID:** `SYMBOL-bc98646c00676bbf` · **Funkce:** `294–302` · **Původní název:** `test_b84_scaled_above_usual_max_vetev_2026_10_02`

**Příprava:** [`_norm`](#symbol-803cb42587b7e78c) pro dávky 8,0, 10,0 a 9,0 při porci 1,0, katalogu 1,0 a násobku 2,0.

**Požadovaný assert contract:** `avg_second_dose` 18,0, `second_dose_usual_max` 10,0, `second_dose_basis` `scaled_above_usual_max` a `second_dose_above_usual_max` True.

**Meze:** Docstring označuje změnu testu (R4) jako čekající na potvrzení. Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-5a6586ccb2bc808c"></a>
#### 27. Tvar klíčů je stejný ve všech větvích

**ID:** `SYMBOL-5a6586ccb2bc808c` · **Funkce:** `305–308` · **Původní název:** `test_b84_tvar_klicu_stejny_ve_vsech_vetvich_2026_10_02`

**Příprava:** [`_norm`](#symbol-803cb42587b7e78c) pro prázdný seznam, [2,0] bez kontextu, [2,0] s kontextem a [31,0].

**Požadovaný assert contract:** Množina klíčů každého výsledku se rovná klíčům `_SECOND_DOSE_EMPTY`.

**Meze:** Hodnoty klíčů nekontroluje. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-0f413f8313a6ad0e"></a>
#### 28. Při TDD 40 upozorní dávka 17 U

**ID:** `SYMBOL-0f413f8313a6ad0e` · **Funkce:** `311–319` · **Původní název:** `test_b84_tdd40_17u_pri_tdd_40_upozorni_2026_10_02`

**Příprava:** [`pizza_tdd40`](../backend/protokoly-jidel.md#symbol-020f814584c111be) pro 17,0 a 40,0 a pro 16,0 a 40,0.

**Požadovaný assert contract:** První výsledek je přesně TDD 40,0, mez 16,0 U a `second_dose_above_tdd40` True; u 16,0 je příznak False.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-5098e4e9eca6b169"></a>
#### 29. Bez TDD nebo bez čísla se neupozorní

**ID:** `SYMBOL-5098e4e9eca6b169` · **Funkce:** `322–325` · **Původní název:** `test_b84_tdd40_bez_tdd_nebo_bez_cisla_2026_10_02`

**Příprava:** [`pizza_tdd40`](../backend/protokoly-jidel.md#symbol-020f814584c111be) pro 17,0 bez TDD a pro chybějící číslo s TDD 40,0.

**Požadovaný assert contract:** Bez TDD je `second_dose_tdd_avg` `None` a příznak False; bez čísla je příznak False.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-8695f80481d53c0d"></a>
#### 30. Přidání upozornění TDD nemění číslo ani vstup

**ID:** `SYMBOL-8695f80481d53c0d` · **Funkce:** `328–333` · **Původní název:** `test_b84_pridej_tdd40_nemeni_cislo_2026_10_02`

**Příprava:** [`pridej_tdd40`](../backend/protokoly-jidel.md#symbol-66e0c0176f759b28) pro detekci s `avg_second_dose` 17,0 a TDD 40,0.

**Požadovaný assert contract:** Výsledek má `avg_second_dose` 17,0 a `second_dose_above_tdd40` True; vstupní slovník zůstal beze změny.

**Meze:** Syntetická čísla; jde o kontrakt funkce, ne o doporučení dávky. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-d62e31c5dabce2c0"></a>
#### 31. Schéma odpovědi u dávky přijme jen `ano`, `ne` nebo null

**ID:** `SYMBOL-d62e31c5dabce2c0` · **Funkce:** `340–352` · **Původní název:** `test_b82_api_schema_odpovedi_2026_10_02`

**Příprava:** Model [`PizzaLabelUpdate`](../backend/insulin.md#symbol-7a09b6de9432460c) routeru inzulinu.

**Požadovaný assert contract:** Hodnoty `ano`, `ne` a `None` projdou; `mozna` i chybějící pole vyvolají `ValidationError`.

**Meze:** Jen schéma, bez HTTP. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-a642088098f1c54c"></a>
#### 32. Cesty API pro dotaz a štítek existují

**ID:** `SYMBOL-a642088098f1c54c` · **Funkce:** `355–361` · **Původní název:** `test_b82_api_cesty_existuji_2026_10_02`

**Příprava:** Trasy routeru inzulinu (cesta a metody).

**Požadovaný assert contract:** Existují `GET /insulin/pizza-dotazy`, `GET` a `PATCH /insulin/doses/{dose_id}/pizza-label`.

**Meze:** Jen registrace tras, bez volání. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-pizza-b8-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_pizza_b8_2026_10_02.py` · **Umístění:** `1–361` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na runbook a odpovědi majitele (nečteno) a uvádí, že testy s databází jsou v modulu 8. Importuje `importlib.util`, `Path`, `pytest` a `meal_protocol_service`. Konstanta `_MEAL` (jídlo v čase 0 s porcí 1,0) nemá vlastní identitu.

<a id="symbol-02f261d2501dbc4e"></a>
#### `_b`

**ID:** `SYMBOL-02f261d2501dbc4e` · **Umístění:** `32–33` · **Role:** pomocná definice

Vstupy časový posun, množství (výchozí 1,0) a další pole. Vrátí akci bolusu. Podle výskytu jména ve zdroji ho používá 14 z 32 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14).

<a id="symbol-72bd969a4b40cf13"></a>
#### `_jidlo`

**ID:** `SYMBOL-72bd969a4b40cf13` · **Umístění:** `39–42` · **Role:** pomocná definice

Vrátí seznam předaných bolusů s jídlem `_MEAL` seřazený vnořenou lambdou podle časového posunu. Podle výskytu jména ve zdroji ho používá 13 z 32 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 12, 13, 14).

<a id="symbol-d99bf16743c2c17e"></a>
#### `_D`

**ID:** `SYMBOL-d99bf16743c2c17e` · **Umístění:** `145–153` · **Role:** pomocná definice

Minimální dávka pro [`pizza_dotaz_k_davce`](../backend/protokoly-jidel.md#symbol-452355e4ecde5c42) bez databáze. Podle výskytu jména ve zdroji ho používá 1 z 32 případů modulu (č. 16).

<a id="symbol-4fc321d2b8e3d72e"></a>
#### `_D.__init__` (metoda)

**ID:** `SYMBOL-4fc321d2b8e3d72e` · **Umístění:** `148–153` · **Role:** pomocná definice · **Vlastník:** [`_D`](#symbol-d99bf16743c2c17e)

Nastaví výchozí `is_deleted` a `is_prime` False, typ `rapid` a `pizza_label` `None` a přepíše je předanými hodnotami.

<a id="symbol-16b40f01039eb264"></a>
#### `_PrazdnyVysledek`

**ID:** `SYMBOL-16b40f01039eb264` · **Umístění:** `191–199` · **Role:** pomocná definice

Atrapa prázdného výsledku dotazu. Podle výskytu jména ve zdroji ho žádný z 32 případů modulu nevolá přímo; používá ho helper [`_ZachytDb`](#symbol-d6c422574a46207c).

<a id="symbol-3098a2440c381ac9"></a>
#### `_PrazdnyVysledek.scalars` (metoda)

**ID:** `SYMBOL-3098a2440c381ac9` · **Umístění:** `192–193` · **Role:** pomocná definice · **Vlastník:** [`_PrazdnyVysledek`](#symbol-16b40f01039eb264)

Vrátí sám sebe.

<a id="symbol-bd3e01544bdd9b87"></a>
#### `_PrazdnyVysledek.all` (metoda)

**ID:** `SYMBOL-bd3e01544bdd9b87` · **Umístění:** `195–196` · **Role:** pomocná definice · **Vlastník:** [`_PrazdnyVysledek`](#symbol-16b40f01039eb264)

Vrátí prázdný seznam.

<a id="symbol-ec4d0f7eaf888686"></a>
#### `_PrazdnyVysledek.scalar` (metoda)

**ID:** `SYMBOL-ec4d0f7eaf888686` · **Umístění:** `198–199` · **Role:** pomocná definice · **Vlastník:** [`_PrazdnyVysledek`](#symbol-16b40f01039eb264)

Vrátí `None`.

<a id="symbol-d6c422574a46207c"></a>
#### `_ZachytDb`

**ID:** `SYMBOL-d6c422574a46207c` · **Umístění:** `202–208` · **Role:** pomocná definice

Atrapa session, která ukládá dotazy. Podle výskytu jména ve zdroji ho používá 1 z 32 případů modulu (č. 19).

<a id="symbol-462ce019df65b84e"></a>
#### `_ZachytDb.__init__` (metoda)

**ID:** `SYMBOL-462ce019df65b84e` · **Umístění:** `203–204` · **Role:** pomocná definice · **Vlastník:** [`_ZachytDb`](#symbol-d6c422574a46207c)

Založí prázdný seznam `dotazy`.

<a id="symbol-9cda19b7b50a53fb"></a>
#### `_ZachytDb.execute` (metoda)

**ID:** `SYMBOL-9cda19b7b50a53fb` · **Umístění:** `206–208` · **Role:** pomocná definice · **Vlastník:** [`_ZachytDb`](#symbol-d6c422574a46207c)

Asynchronní; uloží dotaz a vrátí [`_PrazdnyVysledek`](#symbol-16b40f01039eb264).

<a id="symbol-803cb42587b7e78c"></a>
#### `_norm`

**ID:** `SYMBOL-803cb42587b7e78c` · **Umístění:** `227–233` · **Role:** pomocná definice

Vstupy dávky, porce, katalogová porce a násobek. Volá [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656); bez porcí předá seznam `None` stejné délky. Podle výskytu jména ve zdroji ho používá 7 z 32 případů modulu (č. 20, 21, 22, 23, 24, 26, 27).

## Modul 8: `test_pizza_detekce_protokoly_2026_10_02.py`

**Zdroj:** `backend/tests/test_pizza_detekce_protokoly_2026_10_02.py`

Serverový modul ověřuje B8.1, B8.1b a B8.2 nad databází: podle docstringu potřebuje PostgreSQL a lokálně v nočním běhu neběží. Jídla zakládá [`_jidlo`](#symbol-ac1c8f89355eb2af) ([`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92)), dávky [`_davka`](#symbol-fab3d7511cde6556) ([`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7)), nejnovější protokol čte [`_protokol`](#symbol-50e234b0e3d47ebe) ([`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec)), celý večer s první a druhou dávkou, sestavením protokolu přes [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) a označením výsledku staví [`_vecer`](#symbol-d4ce5fe0fd582d56) a časy dní zpět dává [`_den`](#symbol-5c723959dd5a6275). Detekci volá přes [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b). Čísla jsou testovací, ne doporučení dávky. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Modul nepřepisuje `setup_schema`, takže při běhu pod conftestem platí automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-e4f57187b7cf68fd"></a>
#### 1. Jediná dávka v +47 min se nepočítá jako druhá

**ID:** `SYMBOL-e4f57187b7cf68fd` · **Funkce:** `78–88` · **Dekorátor:** ř. 77 · **Původní název:** `test_b81_jedina_davka_plus47_se_nepocita_jako_druha_2026_10_02`

**Příprava:** Tři večery (2 až 4 dny zpět) přes [`_vecer`](#symbol-d4ce5fe0fd582d56) bez první dávky a s jedinou dávkou 6,0 U v +47 min.

**Požadovaný assert contract:** Výsledek [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b) má `protocols_with_second_dose` 0 a `avg_second_dose` `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-1e8dadb5b51437c7"></a>
#### 2. Nápoj se sdíleným bolusem nemá pizza efekt

**ID:** `SYMBOL-1e8dadb5b51437c7` · **Funkce:** `92–119` · **Dekorátor:** ř. 91 · **Původní název:** `test_b81b_napoj_se_sdilenym_bolusem_bez_pizza_efektu_2026_10_02`

**Příprava:** Tři večery: pizza bez katalogu s dávkou 6,0 U a nepřiřazenou 2,0 U v +90; nápoj (`test_meal`) v +5 min; protokol nápoje.

**Požadovaný assert contract:** Každý protokol nápoje má `shared_bolus` True; detekce pro nápoj má `protocol_count` 0 a `detected` False.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-f79af90d8d438fcd"></a>
#### 3. Ze dvou protokolů téhož jídla se počítá jen nejnovější

**ID:** `SYMBOL-f79af90d8d438fcd` · **Funkce:** `123–141` · **Dekorátor:** ř. 122 · **Původní název:** `test_b81b_dva_protokoly_tehoz_jidla_jen_nejnovejsi_2026_10_02`

**Příprava:** Tři večery přes [`_vecer`](#symbol-d4ce5fe0fd582d56); k prvnímu jídlu ručně druhý protokol se stejnými akcemi a časem vzniku o sekundu dřív.

**Požadovaný assert contract:** Detekce má `protocol_count` 3.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vyžaduje databázi. Který ze dvou protokolů se vybral, případ nečte. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-a504c996739340d5"></a>
#### 4. Štítek „ne“ vyřadí dávku i po přestavbě protokolu

**ID:** `SYMBOL-a504c996739340d5` · **Funkce:** `145–155` · **Dekorátor:** ř. 144 · **Původní název:** `test_b82_label_ne_vyradi_davku_po_prestavbe_2026_10_02`

**Příprava:** Tři večery přes [`_vecer`](#symbol-d4ce5fe0fd582d56) s druhou dávkou 2,0 U v +90 a `pizza_label` `ne`.

**Požadovaný assert contract:** Každý protokol má aspoň jednu akci se štítkem `ne`; detekce má `protocols_with_second_dose` 0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-4def43787e59c765"></a>
#### 5. Dotaz „Byla to pizza dávka?“ jen u druhé dávky

**ID:** `SYMBOL-4def43787e59c765` · **Funkce:** `159–173` · **Dekorátor:** ř. 158 · **Původní název:** `test_b82_dotaz_jen_u_druhe_davky_2026_10_02`

**Příprava:** Jídlo před 2 h, první dávka 6,0 U k jídlu a nepřiřazená 3,0 U v +90 min.

**Požadovaný assert contract:** [`pizza_dotaz_k_davce`](../backend/protokoly-jidel.md#symbol-452355e4ecde5c42) u první dávky vrátí `None`, u druhé dotaz s `meal_event_id` jídla; [`pizza_dotazy`](../backend/protokoly-jidel.md#symbol-bfa37e2ad32cca1a) vrátí jen druhou dávku; po nastavení štítku `ano` vrátí prázdný seznam.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vyžaduje databázi. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-pizza-detekce-protokoly-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_pizza_detekce_protokoly_2026_10_02.py` · **Umístění:** `1–173` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring uvádí potřebu PostgreSQL a odkazuje na čisté části v modulu 7. Importuje `uuid`, `datetime`, `pytest`, `select`, `meal_protocol_service`, [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7), [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) a [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec).

<a id="symbol-5c723959dd5a6275"></a>
#### `_den`

**ID:** `SYMBOL-5c723959dd5a6275` · **Umístění:** `29–31` · **Role:** pomocná definice

Vstupy počet dní zpět a hodina (výchozí 18). Vrátí čas v UTC zaokrouhlený na celou hodinu. Podle výskytu jména ve zdroji ho používají 4 z 5 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-ac1c8f89355eb2af"></a>
#### `_jidlo`

**ID:** `SYMBOL-ac1c8f89355eb2af` · **Umístění:** `34–42` · **Role:** pomocná definice

Asynchronní; založí [`MealEvent`](../backend/modely.md#symbol-438ec91ae7db6b92) katalogového jídla s porcí (výchozí 1,0) a zdrojem `mobile` a provede `flush`. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 2, 5); dále helper [`_vecer`](#symbol-d4ce5fe0fd582d56).

<a id="symbol-fab3d7511cde6556"></a>
#### `_davka`

**ID:** `SYMBOL-fab3d7511cde6556` · **Umístění:** `45–52` · **Role:** pomocná definice

Přidá do session dávku [`InsulinDose`](../backend/modely.md#symbol-2827e324fbefd7e7) typu `rapid` ze zdroje `novopen6` s volitelným jídlem a štítkem (bez `flush`) a vrátí ji. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 2, 5); dále helper [`_vecer`](#symbol-d4ce5fe0fd582d56).

<a id="symbol-50e234b0e3d47ebe"></a>
#### `_protokol`

**ID:** `SYMBOL-50e234b0e3d47ebe` · **Umístění:** `55–60` · **Role:** pomocná definice

Asynchronní; vrátí nejnovější [`MealProtocol`](../backend/modely.md#symbol-afe5bcc1e6b946ec) jídla s obnovením načtených objektů. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 2); dále helper [`_vecer`](#symbol-d4ce5fe0fd582d56).

<a id="symbol-d4ce5fe0fd582d56"></a>
#### `_vecer`

**ID:** `SYMBOL-d4ce5fe0fd582d56` · **Umístění:** `63–74` · **Role:** pomocná definice

Asynchronní; založí jídlo, volitelnou první dávku k jídlu (výchozí 5,0 U v 0) a druhou nepřiřazenou (výchozí 2,0 U v +90, volitelný štítek), sestaví protokol, označí ho `outcome_evaluated` a vrátí jídlo a protokol. Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 1, 3, 4).

## Modul 9: `test_pizza_requery_portion_2026_09_22.py`

**Zdroj:** `backend/tests/test_pizza_requery_portion_2026_09_22.py`

Serverový modul hlídá rozhodnutí majitele z 16. 9. 2026: po změně porce se aplikace znovu zeptá na druhou dávku přes volitelný parametr `portions` endpointu [`get_meal_delayed_absorption`](../backend/katalog-routery.md#symbol-fdd18a097a37f6f6) (`GET /meals/{id}/delayed-absorption`). Kontext porce počítá [`_second_dose_portion_context`](../backend/katalog-routery.md#symbol-59ed7026b70a7246); podle docstringu musí vést na tentýž násobitel jako [`_resolve_portion_multiplier`](../backend/bolus-pomocne.md#symbol-cbd34be7226a3a4e) a při nejistotě vrátit (`None`, `None`). Katalogovou porci 300 g (konstanta `CAT`, bez vlastní identity) nese atrapa jídla [`_Meal`](#symbol-d5d359c446a2ef37); endpoint se volá přímo s atrapami [`_User`](#symbol-0a4441f498fab4cb) a [`_Service`](#symbol-f2608ab021b9cf77) a výpočet zachytí [`_spy_detect`](#symbol-16c417f2491915b1). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; [`setup_schema`](#symbol-06dd16d5abbf0f04) přepisuje session fixture conftestu. Asynchronní případy mají dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-318952bd77e01af3"></a>
#### 1. Bez porce je kontext prázdný

**ID:** `SYMBOL-318952bd77e01af3` · **Funkce:** `59–61` · **Původní název:** `test_bez_portions_je_kontext_prazdny`

**Příprava:** [`_second_dose_portion_context`](../backend/katalog-routery.md#symbol-59ed7026b70a7246) pro [`_Meal`](#symbol-d5d359c446a2ef37) a `None`.

**Požadovaný assert contract:** Výsledek je (`None`, `None`).

**Meze:** Jeden vstup. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-5c324ea401c58af0"></a>
#### 2. Bez kontextu zůstane původní průměr

**ID:** `SYMBOL-5c324ea401c58af0` · **Funkce:** `64–72` · **Původní název:** `test_bez_kontextu_zustava_puvodni_prumer`

**Příprava:** [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656) pro dávky 2,0 a 4,0 s porcemi `CAT` bez katalogu a násobku.

**Požadovaný assert contract:** `avg_second_dose` 3,0 a `second_dose_basis` `unscaled_no_portion_context`.

**Meze:** Syntetická čísla. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-3d5ae7e2af5a56ac"></a>
#### 3. Dvojnásobná porce dá dvojnásobný násobitel

**ID:** `SYMBOL-3d5ae7e2af5a56ac` · **Funkce:** `78–81` · **Původní název:** `test_dvojnasobna_porce_da_dvojnasobny_nasobitel`

**Příprava:** [`_second_dose_portion_context`](../backend/katalog-routery.md#symbol-59ed7026b70a7246) pro porci 2 × `CAT`.

**Požadovaný assert contract:** Násobitel je přibližně 2,0 a katalogová porce `CAT`.

**Meze:** Jeden vstup. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-fc095fe755c2c957"></a>
#### 4. Kontext z endpointu vede na přepočet na porci

**ID:** `SYMBOL-fc095fe755c2c957` · **Funkce:** `84–98` · **Původní název:** `test_kontext_z_endpointu_vede_na_scaled_to_portion`

**Příprava:** Kontext pro 2 × `CAT`; [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656) pro dávky 2,0 a 4,0 s porcemi `CAT`.

**Požadovaný assert contract:** `second_dose_basis` `scaled_above_usual_max`, `second_dose_usual_max` 4,0 a `avg_second_dose` přibližně 6,0.

**Meze:** Název a docstring mluví o `scaled_to_portion`; komentář R4 (3. 10. 2026) vysvětluje, že kvůli osobnímu maximu je výsledkem `scaled_above_usual_max`. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-378340e4469ae314"></a>
#### 5. Porce mimo naměřený rozsah číslo neukáže

**ID:** `SYMBOL-378340e4469ae314` · **Funkce:** `101–111` · **Původní název:** `test_porce_mimo_namereny_rozsah_cislo_neukaze`

**Příprava:** Kontext pro 5 × `CAT`; [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656) pro dávky 2,0 a 4,0 s porcemi `CAT`.

**Požadovaný assert contract:** `avg_second_dose` je `None` a `second_dose_basis` `hidden_out_of_measured_range`.

**Meze:** Jeden vstup. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-ee058500d5e386be"></a>
#### 6. Bez katalogové porce se nevrací nic

**ID:** `SYMBOL-ee058500d5e386be` · **Funkce:** `118–123` · **Dekorátor:** ř. 117 · **Původní název:** `test_bez_katalogove_porce_nevraci_nic`

**Příprava:** Parametrizace katalogové porce `None`, 0 a −1,0; porce 600,0.

**Požadovaný assert contract:** Výsledek je (`None`, `None`).

**Meze:** Tři vadné hodnoty katalogu. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-dcae5cee9de6522e"></a>
#### 7. Poměr nad stropem nevrací nic

**ID:** `SYMBOL-dcae5cee9de6522e` · **Funkce:** `126–128` · **Původní název:** `test_pomer_nad_stropem_nevraci_nic`

**Příprava:** Porce `CAT` × (`PORTION_MULTIPLIER_MAX` + 1).

**Požadovaný assert contract:** Výsledek je (`None`, `None`).

**Meze:** Hodnota stropu se zde nečetla. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-c5729dfaee57c2f1"></a>
#### 8. Obě složky kontextu jdou vždy spolu

**ID:** `SYMBOL-c5729dfaee57c2f1` · **Funkce:** `131–135` · **Původní název:** `test_obe_slozky_jdou_vzdy_spolu`

**Příprava:** Porce `None`, 600,0 a 99 × `CAT`.

**Požadovaný assert contract:** U každé je násobitel `None` právě tehdy, když je `None` katalogová porce.

**Meze:** Tři vstupy. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-bab3e0916b27ab02"></a>
#### 9. Endpoint má volitelný parametr `portions`

**ID:** `SYMBOL-bab3e0916b27ab02` · **Funkce:** `169–172` · **Původní název:** `test_endpoint_ma_volitelny_parametr_portions`

**Příprava:** `inspect.signature` endpointu [`get_meal_delayed_absorption`](../backend/katalog-routery.md#symbol-fdd18a097a37f6f6).

**Požadovaný assert contract:** Výchozí hodnota parametru `portions` (uvnitř deklarace parametru) je `None`.

**Meze:** Jen signatura, bez volání. Vazba: bez CALC karty (případ kontroluje text zdroje, schéma nebo tvar modelu, ne výpočet).

<a id="symbol-e5c4822ccb8c58e2"></a>
#### 10. Endpoint předá kontext porce výpočtu

**ID:** `SYMBOL-e5c4822ccb8c58e2` · **Funkce:** `176–183` · **Dekorátor:** ř. 175 · **Původní název:** `test_endpoint_predava_kontext_porce`

**Příprava:** [`_spy_detect`](#symbol-16c417f2491915b1); přímé volání endpointu s `portions` 2 × `CAT`, `db` `None`, [`_User`](#symbol-0a4441f498fab4cb) a [`_Service`](#symbol-f2608ab021b9cf77).

**Požadovaný assert contract:** Zachycený násobitel je přibližně 2,0 a katalogová porce `CAT`.

**Meze:** Volání bez HTTP a bez závislostí FastAPI. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-f7d19d3d6103541c"></a>
#### 11. Endpoint bez porce nic nepředá

**ID:** `SYMBOL-f7d19d3d6103541c` · **Funkce:** `187–195` · **Dekorátor:** ř. 186 · **Původní název:** `test_endpoint_bez_portions_nic_nepredava`

**Příprava:** [`_spy_detect`](#symbol-16c417f2491915b1); přímé volání endpointu s `portions` `None`.

**Požadovaný assert contract:** Zachycený násobitel i katalogová porce jsou `None`.

**Meze:** Volání bez HTTP. Vazba: bez CALC karty (případ kontroluje tok zápisu, odmítnutí položek nebo tvar odpovědi, ne výpočet).

<a id="symbol-6b1eba1a1d9606f5"></a>
#### 12. Násobitel je tentýž jako u první dávky

**ID:** `SYMBOL-6b1eba1a1d9606f5` · **Funkce:** `202–213` · **Dekorátor:** ř. 201 · **Původní název:** `test_nasobitel_je_tentyz_jako_u_prvni_davky`

**Příprava:** Parametrizace porcí `CAT` / 2, `CAT`, 1,5 × `CAT` a 2 × `CAT`; [`_resolve_portion_multiplier`](../backend/bolus-pomocne.md#symbol-cbd34be7226a3a4e) s katalogovou jednotkou `g` a hodnotou `CAT`.

**Požadovaný assert contract:** Násobitel kontextu se přesně rovná násobiteli kalkulačky a katalogová porce je `CAT`.

**Meze:** Čtyři porce v měřeném rozsahu. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-pizza-requery-portion-2026-09-22"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_pizza_requery_portion_2026_09_22.py` · **Umístění:** `1–213` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring shrnuje čtyři hlídané body A až D. Importuje `inspect`, `pytest`, `meal_protocol_service`, [`_second_dose_portion_context`](../backend/katalog-routery.md#symbol-59ed7026b70a7246), [`get_meal_delayed_absorption`](../backend/katalog-routery.md#symbol-fdd18a097a37f6f6), `PORTION_MULTIPLIER_MAX` a [`_resolve_portion_multiplier`](../backend/bolus-pomocne.md#symbol-cbd34be7226a3a4e).

<a id="symbol-06dd16d5abbf0f04"></a>
#### `setup_schema`

**ID:** `SYMBOL-06dd16d5abbf0f04` · **Umístění:** `39–41` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-d5d359c446a2ef37"></a>
#### `_Meal`

**ID:** `SYMBOL-d5d359c446a2ef37` · **Umístění:** `48–53` · **Role:** pomocná definice

Atrapa řádku jídla s výchozí porcí a jednotkou. Podle výskytu jména ve zdroji ho používá 10 z 12 případů modulu (č. 1, 3, 4, 5, 6, 7, 8, 10, 11, 12).

<a id="symbol-9f3d2850af0019b0"></a>
#### `_Meal.__init__` (metoda)

**ID:** `SYMBOL-9f3d2850af0019b0` · **Umístění:** `51–53` · **Role:** pomocná definice · **Vlastník:** [`_Meal`](#symbol-d5d359c446a2ef37)

Nastaví `default_portion_value` (výchozí `CAT`) a `default_portion_unit` (výchozí `g`).

<a id="symbol-0a4441f498fab4cb"></a>
#### `_User`

**ID:** `SYMBOL-0a4441f498fab4cb` · **Umístění:** `141–142` · **Role:** pomocná definice

Atrapa uživatele s `id` 7 (atribut třídy). Podle výskytu jména ve zdroji ho používají 2 z 12 případů modulu (č. 10, 11).

<a id="symbol-f2608ab021b9cf77"></a>
#### `_Service`

**ID:** `SYMBOL-f2608ab021b9cf77` · **Umístění:** `145–152` · **Role:** pomocná definice

Atrapa služby jídel, která vrací předané jídlo a nic neukládá. Podle výskytu jména ve zdroji ho používají 2 z 12 případů modulu (č. 10, 11).

<a id="symbol-297200b3ef7e5c78"></a>
#### `_Service.__init__` (metoda)

**ID:** `SYMBOL-297200b3ef7e5c78` · **Umístění:** `148–149` · **Role:** pomocná definice · **Vlastník:** [`_Service`](#symbol-f2608ab021b9cf77)

Uloží jídlo.

<a id="symbol-69e2cd0ed5aab1f1"></a>
#### `_Service.get_or_404` (metoda)

**ID:** `SYMBOL-69e2cd0ed5aab1f1` · **Umístění:** `151–152` · **Role:** pomocná definice · **Vlastník:** [`_Service`](#symbol-f2608ab021b9cf77)

Asynchronní; vrátí uložené jídlo bez ohledu na ID.

<a id="symbol-16c417f2491915b1"></a>
#### `_spy_detect`

**ID:** `SYMBOL-16c417f2491915b1` · **Umístění:** `155–166` · **Role:** pomocná definice

Vstup `monkeypatch`; nahradí [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d) vnořenou funkcí [`_spy_detect._fake`](#symbol-c796cd11048f3b98) a vrátí slovník zachycených hodnot. Podle výskytu jména ve zdroji ho používají 2 z 12 případů modulu (č. 10, 11).

<a id="symbol-c796cd11048f3b98"></a>
#### `_spy_detect._fake` (vnořená funkce)

**ID:** `SYMBOL-c796cd11048f3b98` · **Umístění:** `159–163` · **Role:** pomocná definice · **Vlastník:** [`_spy_detect`](#symbol-16c417f2491915b1)

Asynchronní; zapíše předaný násobitel a katalogovou porci do slovníku helperu a vrátí `detected` False. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_spy_detect`) na ř. 165.

## Modul 10: `test_potraviny_bls_2026_10_01.py`

**Zdroj:** `backend/tests/test_potraviny_bls_2026_10_01.py`

Serverový modul POTRAVINY-BLS (1. 10. 2026) statickými testy bez databáze hlídá český výběr z BLS 4.0 v katalogu potravin: datový soubor `services/data_bls/bls_4_0_cz_vyber.json` načítaný přes [`nacti`](../backend/bls-katalog.md#symbol-916dd7f789c4d6a5), atribuci CC BY 4.0, rozlišení „chybí“ a 0, generátor `scripts/bls_sestav_vyber.py`, hledání bez diakritiky a podle synonym a hranici, že data katalogu čte jen katalog potravin. Položky vrací [`_polozky`](#symbol-0b83cc5a84dd031b), slovník podle kódu [`_podle_kodu`](#symbol-94ba2563e6001eb3) a kontrolu jednoho souboru dělá [`_over_soubor`](#symbol-76f535ea8af7d085). Docstring odkazuje na záznam testera (neotevřeno) a na samostatné testy s databází (nečteno). Před importy aplikace nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá. Modul nepřepisuje `setup_schema`, takže při běhu pod conftestem platí automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-0110033817ea6fe8"></a>
#### 1. Datový soubor je v repozitáři a je malý

**ID:** `SYMBOL-0110033817ea6fe8` · **Funkce:** `50–55` · **Původní název:** `test_datovy_soubor_je_v_repu_a_je_maly`

**Příprava:** `DATA_PATH` modulu `bls_katalog`.

**Požadovaný assert contract:** Soubor existuje, má méně než 1 000 000 B, cesta obsahuje složku `data_bls` a ta leží ve složce `services`.

**Meze:** Komentář vysvětluje, proč ne v `backend/data/`. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-f887acac9f7c8225"></a>
#### 2. Atribuce CC BY je v datech

**ID:** `SYMBOL-f887acac9f7c8225` · **Funkce:** `58–66` · **Původní název:** `test_atribuce_cc_by_v_datech`

**Příprava:** Načtená data přes [`nacti`](../backend/bls-katalog.md#symbol-916dd7f789c4d6a5).

**Požadovaný assert contract:** Atribuce má přesný text o BLS 4.0, Max Rubner-Institutu a CC BY 4.0 s poznámkou o úpravě a překladu; `licence` je `CC BY 4.0`, URL licence obsahuje adresu licence, zdroj jmenuje Max Rubner-Institut, `zmeny` je neprázdné a konstanta `ATRIBUCE` se rovná atribuci v datech.

**Meze:** Jen obsah souboru. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-a9afeb672bc06d04"></a>
#### 3. Počet položek je v rozumném rozsahu

**ID:** `SYMBOL-a9afeb672bc06d04` · **Funkce:** `69–72` · **Původní název:** `test_pocet_polozek_rozumny`

**Příprava:** Načtená data.

**Požadovaný assert contract:** Počet položek je 600 až 1500 a pole `pocet` se mu rovná.

**Meze:** Rozsah, ne přesný počet. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-f3a372791a86d21f"></a>
#### 4. Kódy a české názvy jsou jedinečné

**ID:** `SYMBOL-f3a372791a86d21f` · **Funkce:** `75–82` · **Původní název:** `test_kody_a_ceske_nazvy_jsou_jedinecne`

**Příprava:** Kódy a názvy malými písmeny bez okrajových mezer z [`_polozky`](#symbol-0b83cc5a84dd031b).

**Požadovaný assert contract:** Kódy i názvy jsou bez duplicit a kód má tvar velké písmeno a šest číslic nebo velkých písmen.

**Meze:** Docstring odůvodňuje jedinečnost deduplikací v mobilu. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-2723655ff6ba19f2"></a>
#### 5. Položka má kategorii, confidence a sacharidy

**ID:** `SYMBOL-2723655ff6ba19f2` · **Funkce:** `85–91` · **Původní název:** `test_kazda_polozka_ma_kategorii_confidence_a_sacharidy`

**Příprava:** Každá položka z [`_polozky`](#symbol-0b83cc5a84dd031b).

**Požadovaný assert contract:** Má neprázdný název a kategorii, `confidence` A nebo B a číselné `sacharidy` a `kcal`.

**Meze:** Ostatní živiny nekontroluje. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-24ed7a4e1c62e855"></a>
#### 6. Receptury a nejisté překlady mají confidence B

**ID:** `SYMBOL-24ed7a4e1c62e855` · **Funkce:** `94–101` · **Původní název:** `test_receptury_a_nejiste_preklady_maji_b`

**Příprava:** Každá položka z [`_polozky`](#symbol-0b83cc5a84dd031b).

**Požadovaný assert contract:** Kód začínající D, X nebo Y nebo příznak `overit` znamená `confidence` B, jinak A.

**Meze:** Konvenci popisuje docstring. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-ccf0697fe6b3fc0d"></a>
#### 7. Běžná jídla jsou v češtině

**ID:** `SYMBOL-ccf0697fe6b3fc0d` · **Funkce:** `104–112` · **Původní název:** `test_bezna_jidla_jsou_v_cestine`

**Příprava:** Slovník z [`_podle_kodu`](#symbol-94ba2563e6001eb3).

**Požadovaný assert contract:** Položka E608032 má český a německý název houskového knedlíku a sacharidy 25,33 (±0,01); položka B511000 začíná „Rohlík“ a má synonymum `rohlík`; kódy X981662, X673042, Y1A1000, X634012 a C352032 existují.

**Meze:** Výběrové položky. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-e9b2572d63191128"></a>
#### 8. Syrový a vařený stav je odlišený

**ID:** `SYMBOL-e9b2572d63191128` · **Funkce:** `115–123` · **Původní název:** `test_syrovy_a_vareny_stav_je_odliseny`

**Příprava:** Pět dvojic kódů syrový / vařený.

**Požadovaný assert contract:** Syrový název obsahuje „syrov“, vařený „vařen“ a syrová položka má víc sacharidů.

**Meze:** Pět dvojic. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-f8c5949de412f1a9"></a>
#### 9. Generátor převede chybějící hodnotu na null

**ID:** `SYMBOL-f8c5949de412f1a9` · **Funkce:** `131–133` · **Dekorátor:** ř. 130 · **Původní název:** `test_generator_chybejici_hodnota_je_null`

**Příprava:** Parametrizace osmi vstupů (`-`, `TR`, `<LOD`, `<LOQ`, `<LOD or <LOQ`, `None`, prázdný řetězec, True); [`cislo`](../backend/bls-katalog.md#symbol-dc9fe8b4abcd90c6).

**Požadovaný assert contract:** Výsledek je `None`.

**Meze:** Jen převodní funkce. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-a6e2371cbeca7466"></a>
#### 10. Generátor zachová čísla a skutečnou nulu

**ID:** `SYMBOL-a6e2371cbeca7466` · **Funkce:** `136–140` · **Původní název:** `test_generator_cisla_a_skutecna_nula`

**Příprava:** [`cislo`](../backend/bls-katalog.md#symbol-dc9fe8b4abcd90c6) pro 0, 25,333 a 272.

**Požadovaný assert contract:** 0 dá 0,0 (ne `None`), 25,333 dá 25,33 a 272 dá 272,0.

**Meze:** Tři hodnoty. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-c0b0bb0bcb414585"></a>
#### 11. V datech je null, ne nula

**ID:** `SYMBOL-c0b0bb0bcb414585` · **Funkce:** `143–153` · **Původní název:** `test_v_datech_jsou_null_ne_nula`

**Příprava:** Položky z [`_polozky`](#symbol-0b83cc5a84dd031b) a slovník z [`_podle_kodu`](#symbol-94ba2563e6001eb3).

**Požadovaný assert contract:** Aspoň jedna položka má některou ze živin vláknina, tuky, bílkoviny nebo cukry `None`; H151000 a M032100 nemají vlákninu, N310400 nemá bílkoviny a F301100 vlákninu má.

**Meze:** Čtyři výběrové položky. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-3858b12289b8672d"></a>
#### 12. Převod položky na řádek drží null

**ID:** `SYMBOL-3858b12289b8672d` · **Funkce:** `156–164` · **Původní název:** `test_polozka_na_radek_drzi_null`

**Příprava:** [`polozka_na_radek`](../backend/bls-katalog.md#symbol-bc65ff5489a4c46d) pro syntetickou položku Z000001 se sacharidy 0 a chybějícími cukry, vlákninou a tuky.

**Požadovaný assert contract:** Vláknina, cukry a tuky na 100 g jsou `None`, sacharidy 0,0, `source` `bls`, `source_id` `bls:Z000001` a `name` i `name_cs` jsou „Test“.

**Meze:** Jedna položka. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-61e94e1ec4ab5c73"></a>
#### 13. Generátor určí confidence a odmítne duplicity

**ID:** `SYMBOL-61e94e1ec4ab5c73` · **Funkce:** `167–185` · **Původní název:** `test_generator_sestav_confidence_a_duplicity`

**Příprava:** [`sestav`](../backend/bls-katalog.md#symbol-dd65bf7d58b031a1) pro dvě syntetické položky (B a X) a jejich překlady; potom s duplicitním kódem a s duplicitním názvem lišícím se jen velikostí písmen.

**Požadovaný assert contract:** První položka má `confidence` A, druhá B; cukry a vláknina první jsou `None`; atribuce se rovná `ATRIBUCE`; oba vadné překlady vyvolají `SystemExit`.

**Meze:** Jen funkce generátoru, ne skutečný soubor XLSX. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-436330a45eb71c93"></a>
#### 14. Skládání bez diakritiky

**ID:** `SYMBOL-436330a45eb71c93` · **Funkce:** `192–194` · **Původní název:** `test_slozit_bez_diakritiky`

**Příprava:** [`slozit`](../backend/bls-katalog.md#symbol-92684d18ddc6bac3) pro dva české řetězce s mezerami a velkými písmeny.

**Požadovaný assert contract:** Výsledky jsou malými písmeny bez diakritiky s jednoduchými mezerami.

**Meze:** Dva vstupy. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-f2ebf209f3ec5f06"></a>
#### 15. SQL `translate` skládá stejně jako Python

**ID:** `SYMBOL-f2ebf209f3ec5f06` · **Funkce:** `197–207` · **Původní název:** `test_sql_translate_odpovida_pythonu`

**Příprava:** Řetězce `SQL_DIAKRITIKA_Z` a `SQL_DIAKRITIKA_NA` a znaky nad ASCII v názvech položek.

**Požadovaný assert contract:** Řetězce mají stejnou délku, [`slozit`](../backend/bls-katalog.md#symbol-92684d18ddc6bac3) každého znaku dá odpovídající znak malými písmeny a žádný znak názvů s diakritikou v SQL řetězci nechybí.

**Meze:** Porovnává řetězce, SQL nespouští. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-50e0e47ed61a409d"></a>
#### 16. Synonyma najdou slovosled a hovorové tvary

**ID:** `SYMBOL-50e0e47ed61a409d` · **Funkce:** `210–219` · **Původní název:** `test_synonyma_najdou_slovosled_a_hovorove_tvary`

**Příprava:** [`source_ids_podle_synonym`](../backend/bls-katalog.md#symbol-57dd9a5287cc0055) pro několik dotazů.

**Požadovaný assert contract:** Houskový knedlík najdou dva tvary dotazu, chléb hovorový tvar a rohlík tvar bez diakritiky; dotaz `x` vrátí prázdný seznam; dotaz `ry` vrátí méně než 5 výsledků, všechny s předponou `bls:`.

**Meze:** Výběrové dotazy. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-e425a4301620027e"></a>
#### 17. Synonyma neobsahují značky

**ID:** `SYMBOL-e425a4301620027e` · **Funkce:** `222–230` · **Původní název:** `test_synonyma_bez_znacek`

**Příprava:** Množina 21 obchodních značek a synonyma položek.

**Požadovaný assert contract:** Žádná položka nemá mezi synonymy značku z množiny.

**Meze:** Jen vyjmenované značky. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-aa5fbdcce0333e0e"></a>
#### 18. Lokální hledání v SQL bez diakritiky a s pořadím

**ID:** `SYMBOL-aa5fbdcce0333e0e` · **Funkce:** `233–245` · **Původní název:** `test_lokalni_hledani_sql_bez_diakritiky_a_s_poradim`

**Příprava:** [`_lokalni_hledani`](../backend/potraviny-hledani.md#symbol-d0427a367b26832b) pro „houskový knedlík“ a limit 15, zkompilované v dialektu PostgreSQL.

**Požadovaný assert contract:** SQL obsahuje `translate(`, `lower(`, `CASE`, `ORDER BY`, `public_foods.source_id IN` a `LIMIT` a aspoň tři `ILIKE`.

**Meze:** Jen text SQL, bez databáze. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

<a id="symbol-df71be7f9156d6fe"></a>
#### 19. BLS nese příznak sacharidů bez vlákniny

**ID:** `SYMBOL-df71be7f9156d6fe` · **Funkce:** `248–261` · **Původní název:** `test_bls_nese_priznak_bez_vlakniny`

**Příprava:** [`_carbs_include_fiber`](../backend/potraviny-hledani.md#symbol-4eb1f38174a22a91) pro `bls`, `usda` a `off`; [`food_to_dict`](../backend/potraviny-hledani.md#symbol-255e586eb756ccfe) pro [`PublicFood`](../backend/modely.md#symbol-6f83780430ce849d) rohlíku ze zdroje `bls`.

**Požadovaný assert contract:** Pro `bls` je příznak False, pro `usda` True a pro `off` `None`; slovník má `carbs_include_fiber` False, `carbs_note` `None`, `needs_refresh` False a zachová zdroj a `source_id`.

**Meze:** Jedna položka. Vazba: [CALC-BLS-NUTRIENTS-CONFIDENCE](../../technika/bls-katalog.md).

<a id="symbol-3f47a5f1b140c71d"></a>
#### 20. Data BLS a katalogu se nečtou jinde než v katalogu potravin

**ID:** `SYMBOL-3f47a5f1b140c71d` · **Funkce:** `268–289` · **Původní název:** `test_bls_a_katalog_potravin_nikde_jinde`

**Příprava:** Průchod `os.walk` souborů `.py` v `backend` bez složek `tests`, `__pycache__`, `static`, `locales` a složek s tečkou; každý soubor kontroluje [`_over_soubor`](#symbol-76f535ea8af7d085) se seznamy povolených souborů.

**Požadovaný assert contract:** Žádný soubor mimo povolené nezmiňuje `bls_katalog` ani `PublicFood`, `public_foods` nebo `food_lookup_service`; prohledalo se víc než 100 souborů a mezi nimi je soubor se jménem obsahujícím `bolus`.

**Meze:** Textové hledání jmen, ne analýza volání. Komentář jmenuje vyloučení virtualenvu; kód vylučuje jen složky začínající tečkou a vyjmenované složky. Vazba: bez CALC karty (případ kontroluje datový soubor, hledání nebo hranice přístupu ke katalogu, ne výpočet živin).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-potraviny-bls-2026-10-01"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_potraviny_bls_2026_10_01.py` · **Umístění:** `1–312` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje statické testy a spuštění s `--noconftest`. Před importy aplikace nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen když v prostředí chybí); hodnoty se neopisují. Importuje `os`, `re`, `Path`, `pytest` a `bls_katalog`. Konstanty `BACKEND` a `_JEN_MERENI_NENALEZENO` (dva soubory dohledu, které smějí z hledání potravin číst jen agregát „nenalezeno“) nemají vlastní identitu.

<a id="symbol-0b83cc5a84dd031b"></a>
#### `_polozky`

**ID:** `SYMBOL-0b83cc5a84dd031b` · **Umístění:** `38–39` · **Role:** pomocná definice

Vrátí seznam položek z [`nacti`](../backend/bls-katalog.md#symbol-916dd7f789c4d6a5). Podle výskytu jména ve zdroji ho používá 6 z 20 případů modulu (č. 4, 5, 6, 11, 15, 17); dále helper [`_podle_kodu`](#symbol-94ba2563e6001eb3).

<a id="symbol-94ba2563e6001eb3"></a>
#### `_podle_kodu`

**ID:** `SYMBOL-94ba2563e6001eb3` · **Umístění:** `42–43` · **Role:** pomocná definice

Vrátí slovník položek z [`_polozky`](#symbol-0b83cc5a84dd031b) podle kódu. Podle výskytu jména ve zdroji ho používají 3 z 20 případů modulu (č. 7, 8, 11).

<a id="symbol-76f535ea8af7d085"></a>
#### `_over_soubor`

**ID:** `SYMBOL-76f535ea8af7d085` · **Umístění:** `300–312` · **Role:** pomocná definice

Vstupy cesta a dvě množiny povolených souborů. U dvou souborů dohledu ze `_JEN_MERENI_NENALEZENO` vyžaduje, aby nezmiňovaly `PublicFood`, `public_foods` ani `bls_katalog` a aby řádky s `food_lookup_service` jmenovaly `nenalezeno_prehled`; jinak soubor zmiňující `bls_katalog` musí být mezi povolenými pro BLS a soubor zmiňující `PublicFood`, `public_foods` nebo `food_lookup_service` mezi povolenými pro katalog. Podle výskytu jména ve zdroji ho používá 1 z 20 případů modulu (č. 20).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy (včetně metod tříd) mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-03c9105c2117bac0"></a>`SYMBOL-03c9105c2117bac0` · 134 | `_patch.lambda#1`, náhrada `oura_sync_service.httpx.AsyncClient` přes `monkeypatch.setattr` | [helper modulu 1 `_patch`](#symbol-a6693811e767517b) | Libovolné argumenty ignoruje a vrátí [`FakeClient`](#symbol-02f71723a8a3d3ab) s trasami předanými helperu. |
| <a id="symbol-a43a5328910b08a3"></a>`SYMBOL-a43a5328910b08a3` · 139 | `_patch.lambda#2`, náhrada `oura_sync_service.today_prague` přes `monkeypatch.setattr` | [helper modulu 1 `_patch`](#symbol-a6693811e767517b) | Volitelnou zónu ignoruje a vrátí pevný `DAY`. |
| <a id="symbol-2a3e131bf287bfc1"></a>`SYMBOL-2a3e131bf287bfc1` · 167 | `test_spo2_without_sleep_record_is_counted_not_silent.lambda#1`, náhrada `oura_sync_service.logger.warning` | [případ 1.2 `test_spo2_without_sleep_record_is_counted_not_silent`](#symbol-a9cc7a7354a812f6) | Připojí dvojici (událost, klíčové argumenty) do seznamu varování případu. |
| <a id="symbol-b22cba23bdf6fe5e"></a>`SYMBOL-b22cba23bdf6fe5e` · 191 | `test_spo2_falls_back_to_db_for_days_not_synced_now.lambda#1`, náhrada `oura_sync_service.httpx.AsyncClient` přes `monkeypatch.setattr` | [případ 1.3 `test_spo2_falls_back_to_db_for_days_not_synced_now`](#symbol-d4a401379149dcee) | Vrátí [`FakeClient`](#symbol-02f71723a8a3d3ab) s upravenými trasami případu. |
| <a id="symbol-167e760f7d04f3b1"></a>`SYMBOL-167e760f7d04f3b1` · 198 | `test_conga_exact_window_boundaries.lambda#1`, klíč řazení `rows.sort` | [případ 6.7 `test_conga_exact_window_boundaries`](#symbol-649b600f8c05e63d) | Vrátí čas řádku. |
| <a id="symbol-9eeb13a37bf50df5"></a>`SYMBOL-9eeb13a37bf50df5` · 41 | `_jidlo.lambda#1`, klíč řazení `akce.sort` | [helper modulu 7 `_jidlo`](#symbol-72bd969a4b40cf13) | Vrátí časový posun akce. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „všechny“ nebo „bitově tentýž“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů ověřuje produkční kód jen textovou přítomností výrazu ve zdroji nebo v SQL (`inspect.getsource`, kompilace dotazu, čtení migrace), ne jeho během; meze to uvádějí. Session jsou často atrapy; skutečný plán dotazů ani chování PostgreSQL se tím neověřují. Tvrzení o produkčním chování (konstanty, prahy, seznamy) se zde nově nečetla a vedou na přijaté reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 263 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč ani zařízení. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční moduly (služby Oury a router Oury, `data_subject_service`, `training_suppression`, příjem glykémií a inzulinu, `patient_ops_service`, `routers/export_report.py`, `meal_protocol_service`, `routers/meals.py`, `bolus_calculator_service`, `bls_katalog`, `food_lookup_service` a generátor BLS), migrace 0097, datový soubor BLS ani související testové moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
