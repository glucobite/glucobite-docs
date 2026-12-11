# Testy backendu: ruční glykémie – úprava, smazání, vyloučení z výpočtů a audit

[Reference](../README.md) · [Úprava a smazání ruční glykémie](../backend/rucni-glykemie-uprava-smazani.md#symbol-2b6a11793a50beaf) · [Léčba hypa](../backend/lecba-hypo.md) · [Export CSV](../backend/report-export-tokeny-csv.md) · [Vlastní data a výmaz účtu](../backend/vlastni-data.md)

Čtyři testové moduly backendu z 5. a 6. 11. 2026 hlídají ruční glykémii, kterou uživatel opraví nebo smaže: úpravu a měkké smazání přes endpoint s auditem, ochranu glykémie ze senzoru, vyloučení smazané hodnoty ze seznamu, exportu, párování léčby hypa, skóre rizika hypa, upozornění po jídle a časové osy IOB a smazání auditu ruční glykémie se smazáním účtu. Karty popisují, co testy ověřují; výpočty dávky, IOB a upozornění ani jejich prahy se zde nehodnotí. Hodnoty glykémie, adresy a heslo z testů jsou vymyšlené a tato stránka je neuvádí.

**Platnost:** Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; všechny testové soubory této stránky jsou v této revizi shodné s HEAD `60cfb7572`.

Stránka popisuje 39 definic: 25 testových funkcí (29 případů po rozepsání parametrizace), pomocné funkce a jednu fixture. Vnořené a anonymní funkce jsou součástí karty rodiče. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py`

Soubor má 282 řádků (SHA-256 obsahu v LF `005c6a94987e4119008f8034ec125591e0dd10e9fdfe37f0df48c1f0da7e3720`) a přidal ho commit `85720ba58` (5. 11. 2026). Hlídá úpravu a smazání ruční glykémie přes `PATCH` a `DELETE /api/v1/glucose/readings/manual/{klíč}` (klíč záznamu je `idempotency_key` z mobilu). Podle docstringu jde upravit a smazat jen vlastní záznam se zdrojem `manual`, smazání je měkké a opakovatelné, každá změna se zapíše do auditu a nic se zpětně nepřepočítává. Konstanty modulu: `BACKEND` (složka `backend/`), `UTC` a `URL` (cesta endpointu). Testů: 10, bez parametrizace; definic na stránce: 13.

**Platnost:** Testový kód repozitáře od `85720ba58` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-cadf804f92b1357b"></a>
### `_rucni`

**ID:** `SYMBOL-cadf804f92b1357b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:38–50`

```python
async def _rucni(db, user_id, hodnota=6.2, *, zdroj="manual", kdy=None, klic=None, smazana=False):
```

**Účel:** Pomocná funkce vloží do testovací databáze jeden řádek glykémie, standardně ruční zadání.

**Vstupy:** `db`: relace testovací databáze; `user_id`; `hodnota` (výchozí syntetická hodnota); pojmenované `zdroj` (výchozí `"manual"`), `kdy` (výchozí před hodinou v UTC), `klic` (výchozí náhodné UUID) a `smazana` (výchozí `False`).

**Výstup:** Uložený objekt `GlucoseReading` s přiděleným `id`.

**Postup:** Vytvoří `GlucoseReading` s danou hodnotou, časem, zdrojem, `is_calibration=False`, příznakem `is_deleted` a klíčem `idempotency_key`, přidá ho do relace a zavolá `flush`.

**Vedlejší účinky:** Zápis řádku do testovací databáze (v transakci testu).

**Chyby a meze:** Hodnotu nekontroluje; rozsah hlídá až endpoint.

**Volající a návaznosti:** Testy modulu s databází.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-c1d84a3c7629b202"></a>
### `_nacti`

**ID:** `SYMBOL-c1d84a3c7629b202` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:53–58`

```python
async def _nacti(db, rid):
```

**Účel:** Načte řádek glykémie podle `id` znovu z databáze, ne z paměti relace.

**Vstupy:** `db`; `rid`: id řádku.

**Výstup:** Objekt `GlucoseReading` (právě jeden, jinak výjimka `scalar_one`).

**Postup:** Dotaz `select(GlucoseReading).where(GlucoseReading.id == rid)` s volbou `populate_existing=True`, aby se načetl stav po zásahu endpointu.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Chybějící řádek skončí výjimkou SQLAlchemy.

**Volající a návaznosti:** Testy úpravy, smazání a ochrany senzorových dat.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-4dddf3e2fe51ea8a"></a>
### `_audity`

**ID:** `SYMBOL-4dddf3e2fe51ea8a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:61–66`

```python
async def _audity(db, user_id, akce):
```

**Účel:** Vrátí auditní záznamy uživatele pro jednu akci.

**Vstupy:** `db`; `user_id`; `akce`: jméno akce auditu.

**Výstup:** Seznam objektů `AuditLog` seřazený podle `id`.

**Postup:** Dotaz na `AuditLog` s podmínkou na `user_id` a `action`, řazení podle `id`, `scalars().all()`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy úpravy a smazání (počet a obsah záznamů `glucose.manual_updated` a `glucose.manual_deleted`).

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-0697337ea8d0670d"></a>
### `test_b11_audit_akce_jsou_v_seznamu_2026_11_05`

**ID:** `SYMBOL-0697337ea8d0670d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:71–75`

```python
def test_b11_audit_akce_jsou_v_seznamu_2026_11_05():
```

**Účel:** Hlídá, že obě nové akce auditu ruční glykémie jsou v seznamu povolených akcí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `models.audit_log.AUDIT_ACTIONS` musí obsahovat `glucose.manual_updated` a `glucose.manual_deleted`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2f251b1edfedf0ba"></a>
### `test_b11_router_ani_sluzba_nesahaji_na_vypocet_davky_2026_11_05`

**ID:** `SYMBOL-2f251b1edfedf0ba` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:78–93`

```python
def test_b11_router_ani_sluzba_nesahaji_na_vypocet_davky_2026_11_05():
```

**Účel:** Hlídá podle docstringu, že úprava ani smazání ruční glykémie nevolá kalkulačku dávky, IOB ani přestavbu protokolů jídel. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Bez parametrů; čte zdroj `routers/glucose.py` a `services/glucose_service.py` ze složky backendu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Oba soubory rozparsuje modulem `ast` a posbírá jména importovaných modulů i importovaných jmen. Žádné z nich nesmí obsahovat `bolus_calculator_service`, `iob_service`, `meal_protocol_service`, `recalc_invalidation`, `prestav_po_zmene_jidla` ani `prestav_po_zmene_davky` (shoda části jména).

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Kontroluje jen importy v těchto dvou souborech; nepřímé volání přes jiný modul nezachytí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-02ef0eb9888d9921"></a>
### `test_b11_davka_pro_stejne_vstupy_stejna_2026_11_05`

**ID:** `SYMBOL-02ef0eb9888d9921` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:96–136`

```python
async def test_b11_davka_pro_stejne_vstupy_stejna_2026_11_05(monkeypatch):
```

**Účel:** Hlídá, že návrh dávky vyjde pro stejné vstupy stejně i po načtení routeru s úpravami glykémie. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixture `monkeypatch`. Pomocné objekty ze zlaté sady `tests.test_bolus_golden` (`FakeDb`, `FakeResult`, `_fresh_cgm_ts`, `_no_pizza`, `_profile_row`, `_proto`, `_server_iob`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Importuje `routers.glucose`, aby byly nové endpointy načtené. Nahradí detekci zpožděné absorpce, serverový IOB (nulový), párovaný IOB (vnořená funkce `_bez_atribuce` vrací nulu a prázdný rozpis) a výpočet B+ nanečisto (vnořená `_bez_bplus` vrací `None`). Vnořená funkce `jednou` sestaví `FakeDb` se šesti připravenými výsledky dotazů a zavolá `suggest_dose` s pevnými vstupy (jídlo, jedna porce, čerstvá glykémie se stabilním trendem). Dva běhy musí dát shodný výsledek včetně `suggested_dose`. Docstring odkazuje na první případ zlaté sady; test hodnotu dávky sám neověřuje, porovnává jen oba běhy.

**Vedlejší účinky:** Dočasné náhrady funkcí v modulech kalkulačky a protokolu jídel.

**Chyby a meze:** Bez skutečné databáze (FakeDb). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-7567d43fe2f3708a"></a>
### `test_b11_uprava_rucni_hodnoty_s_auditem_2026_11_05`

**ID:** `SYMBOL-7567d43fe2f3708a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:142–154`

```python
async def test_b11_uprava_rucni_hodnoty_s_auditem_2026_11_05(client, auth_headers, db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá úpravu hodnoty ruční glykémie přes endpoint a její auditní záznam.

**Vstupy:** Fixtures `client` (testovací klient HTTP nad aplikací), `auth_headers` (hlavičky přihlášeného testovacího uživatele), `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží ruční glykémii s klíčem `rucni-1` a pošle `PATCH /api/v1/glucose/readings/manual/rucni-1` s novou hodnotou. Odpověď musí mít stav 200, novou hodnotu a týž `idempotency_key`; řádek v databázi musí mít novou hodnotu. Musí vzniknout právě jeden záznam `glucose.manual_updated` s `entity_type` `glucose_reading`, `entity_id` řádku, původní hodnotou v `old_value`, novou v `new_value` a vyplněným `created_at`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-44c64b4c60f4dfb4"></a>
### `test_b11_uprava_casu_jen_ne_do_budoucna_2026_11_05`

**ID:** `SYMBOL-44c64b4c60f4dfb4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:158–167`

```python
async def test_b11_uprava_casu_jen_ne_do_budoucna_2026_11_05(client, auth_headers, db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že čas ruční glykémie jde posunout do minulosti, ale ne do budoucnosti.

**Vstupy:** Fixtures `client` (testovací klient HTTP nad aplikací), `auth_headers` (hlavičky přihlášeného testovacího uživatele), `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží ruční glykémii s klíčem `rucni-cas`. `PATCH` s časem o tři hodiny dřív musí mít stav 200; `PATCH` s časem o dvě hodiny později než teď musí mít stav 422.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Mez „teď“ bere z hodin běhu testu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-98a5dcd0a6cd308e"></a>
### `test_b11_smazani_mekke_idempotentni_s_auditem_2026_11_05`

**ID:** `SYMBOL-98a5dcd0a6cd308e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:171–182`

```python
async def test_b11_smazani_mekke_idempotentni_s_auditem_2026_11_05(client, auth_headers, db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá měkké smazání ruční glykémie: řádek zůstane s příznakem, opakované smazání projde a audit vznikne jen jednou.

**Vstupy:** Fixtures `client` (testovací klient HTTP nad aplikací), `auth_headers` (hlavičky přihlášeného testovacího uživatele), `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží ruční glykémii s klíčem `rucni-2` a pošle `DELETE`. Odpověď 204; řádek má `is_deleted` `True` a původní hodnotu. Druhé `DELETE` musí mít také stav 204 (zpráva testu: opakování z fronty mobilu). Záznam `glucose.manual_deleted` musí být právě jeden a nést původní hodnotu v `old_value`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-d1ec0dc6e2680d69"></a>
### `test_b11_cgm_ze_senzoru_upravit_ani_smazat_nejde_2026_11_05`

**ID:** `SYMBOL-d1ec0dc6e2680d69` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:186–194`

```python
async def test_b11_cgm_ze_senzoru_upravit_ani_smazat_nejde_2026_11_05(client, auth_headers, db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že glykémii ze senzoru nejde přes endpoint ruční glykémie upravit ani smazat.

**Vstupy:** Fixtures `client` (testovací klient HTTP nad aplikací), `auth_headers` (hlavičky přihlášeného testovacího uživatele), `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží řádek se zdrojem `libre_api` a klíčem `cgm-1`. `PATCH` musí mít stav 403 a v poli `error` hodnotu `not_manual`; `DELETE` stav 403. Řádek musí zůstat s původní hodnotou a bez příznaku smazání.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-fff9ac964f78fdef"></a>
### `test_b11_neznamy_cizi_smazany_a_mimo_rozsah_2026_11_05`

**ID:** `SYMBOL-fff9ac964f78fdef` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:198–221`

```python
async def test_b11_neznamy_cizi_smazany_a_mimo_rozsah_2026_11_05(client, auth_headers, db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá odpovědi endpointu ruční glykémie pro neznámý klíč, cizí záznam, smazaný záznam a hodnotu mimo rozsah.

**Vstupy:** Fixtures `client` (testovací klient HTTP nad aplikací), `auth_headers` (hlavičky přihlášeného testovacího uživatele), `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `PATCH` i `DELETE` s neznámým klíčem musí mít stav 404. Test založí druhého uživatele (vymyšlená adresa v místní doméně) s ruční glykémií; `PATCH` jejího klíče musí mít stav 404 jako u neexistujícího záznamu. `PATCH` smazané ruční glykémie musí mít stav 409 a v poli `error` hodnotu `reading_deleted`. Hodnota těsně pod dolní mezí, těsně nad horní mezí rozsahu z docstringu modulu a `None` musí dát 422; prázdné tělo také 422.

**Vedlejší účinky:** Zápis do testovací databáze (druhý uživatel a řádky glykémie).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-2b5f6010a1de5256"></a>
### `test_b11_smazana_neni_v_seznamu_ani_jako_cgm_before_2026_11_05`

**ID:** `SYMBOL-2b5f6010a1de5256` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:225–256`

```python
async def test_b11_smazana_neni_v_seznamu_ani_jako_cgm_before_2026_11_05(client, auth_headers, db, test_user, test_meal):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že smazaná ruční glykémie zmizí ze seznamu glykémií a protokol jídla ji nevezme jako glykémii před jídlem. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `client` (testovací klient HTTP nad aplikací), `auth_headers` (hlavičky přihlášeného testovacího uživatele), `db` a `test_user` a `test_meal` (testovací jídlo) ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Na včerejší 11:00 UTC vloží ruční glykémii s klíčem `pred-jidlem` a o pět minut později senzorovou hodnotu ze zdroje `dexcom`. Ruční smaže (`DELETE`, stav 204). `GET /api/v1/glucose/readings/` od hodiny předtím musí mít stav 200 a klíč `pred-jidlem` mezi položkami nesmí být. Pak vytvoří událost jídla ve stejný čas a zavolá `build_protocol`; protokol jídla musí vzniknout a jeho `cgm_before` musí být senzorová hodnota.

**Vedlejší účinky:** Zápis do testovací databáze (glykémie, událost jídla, protokol).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-2f6755b298ebd4ae"></a>
### `test_b11_nic_se_zpetne_neprepocita_2026_11_05`

**ID:** `SYMBOL-2f6755b298ebd4ae` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11_rucni_glykemie_uprava_smazani_2026_11_05.py:260–282`

```python
async def test_b11_nic_se_zpetne_neprepocita_2026_11_05(client, auth_headers, db, test_user, test_meal):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že úprava ani smazání ruční glykémie nezmění už uložený návrh dávky. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `client` (testovací klient HTTP nad aplikací), `auth_headers` (hlavičky přihlášeného testovacího uživatele), `db` a `test_user` a `test_meal` (testovací jídlo) ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží ruční glykémii s klíčem `v-navrhu` a uložený návrh dávky `BolusSuggestion` s pevnými hodnotami. Zapamatuje si hodnoty všech sloupců návrhu, pošle `PATCH` (200) a `DELETE` (204) ruční glykémie, návrh načte znovu z databáze a všechny sloupce musí být stejné.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Návrh není s ruční glykémií v databázi nijak propojený; test ověřuje jen, že ho endpointy nezmění. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).


## Soubor `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py`

Soubor má 247 řádků (SHA-256 obsahu v LF `0382888f0e1afe36ccbb19ba7262d45c0dbae2ecd0e7374c0d15aa8eab7e0b06`) a přidal ho commit `b73f71c51` (5. 11. 2026). Hlídá, že smazaná ruční glykémie se nevrátí do exportu ani do párování léčby hypa a že každý dotaz produkčního kódu na tabulku glykémií smazané řádky vylučuje, nebo je ve výčtu vědomých výjimek s důvodem. Commit `0a80d5898` (5. 11. 2026) odebral z výjimek tři výpočty (skóre rizika hypa, upozornění po jídle, časovou osu IOB), commit `e09cfc537` (5. 11. 2026) rozšířil strážce o nepřímé tvary dotazu a o složku `scripts`. Konstanty modulu: `BACKEND`, `UTC`, `HLIDANE_SLOZKY`, `ZNACKY`, `VYJIMKY`, `_SQL_TABULKA` a `_VZORKY_BEZ_FILTRU`. Testů: 7, po rozepsání parametrizace 11 případů; definic na stránce: 10.

**Platnost:** Testový kód repozitáře od `b73f71c51` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-6a973ba2bf1eb1c1"></a>
### `_dotazy_v_kodu`

**ID:** `SYMBOL-6a973ba2bf1eb1c1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:75–145`

```python
def _dotazy_v_kodu(rel: str, src: str):
```

**Účel:** Najde v jednom zdrojovém souboru Pythonu dotazy na tabulku glykémií a vrátí je jako úseky kódu.

**Vstupy:** `rel`: relativní cesta souboru (jen do výsledku); `src`: text souboru.

**Výstup:** Generátor čtveřic (cesta, řádek, jméno obklopující funkce nebo `<modul>`, úsek kódu dotazu).

**Postup:** Rozparsuje text modulem `ast` a sestaví mapu rodičů uzlů. Vnořená funkce `funkce` najde nejbližší obklopující funkci, `koren` kořenové jméno řetězu atributů a `jmena` množinu jmen, která v oblasti (funkce nebo modul) znamenají glykémii: `GlucoseReading`, alias z `aliased(GlucoseReading)` a proměnné, do kterých se přiřadil atribut takového jména (opakuje do ustálení, výsledek si pamatuje). Za dotaz považuje volání `select(...)` s takovým jménem v argumentech, `.select_from(...)`, `.join(...)` a `.outerjoin(...)` s takovým jménem v prvním argumentu a `text("…")` s řetězcem, v němž je slovo `glucose_readings`. U syrového SQL vrátí přímo řetězec; jinak vystoupá po řetězu volání a atributů a vrátí zdroj celého výrazu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Rozbor je jen syntaktický: dotaz sestavený jinak než přes tato volání, přiřazení do atributu nebo více cílů najednou nevidí. Syntaktická chyba v souboru skončí výjimkou `SyntaxError`.

**Volající a návaznosti:** `_dotazy_na_glykemii` a testy vzorků strážce.

**Čas a životní cyklus:** Synchronní generátor.

<a id="symbol-ba325d8f4a60e87c"></a>
### `_dotazy_na_glykemii`

**ID:** `SYMBOL-ba325d8f4a60e87c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:148–154`

```python
def _dotazy_na_glykemii():
```

**Účel:** Projde produkční kód backendu a vrátí všechny dotazy na glykémii.

**Vstupy:** Bez parametrů; konstanta `HLIDANE_SLOZKY` (`routers`, `services`, `tasks`, `repositories`, `scripts`).

**Výstup:** Generátor čtveřic jako `_dotazy_v_kodu`.

**Postup:** Ve složkách z `HLIDANE_SLOZKY` projde seřazeně všechny soubory `*.py`, přeskočí ty, v nichž není `GlucoseReading` ani `glucose_readings`, a ostatní předá `_dotazy_v_kodu` s relativní cestou ve tvaru POSIX.

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Soubory mimo vyjmenované složky neprochází.

**Volající a návaznosti:** `test_b11f_kazdy_dotaz_na_glykemii_vylucuje_smazane_2026_11_05` a `test_b11f_vyjimky_stale_existuji_2026_11_05`.

**Čas a životní cyklus:** Synchronní generátor.

<a id="symbol-38f1a7e933a3ef97"></a>
### `test_r8_b3_strazce_vidi_i_neprime_dotazy_2026_11_06`

**ID:** `SYMBOL-38f1a7e933a3ef97` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:168–171`

```python
def test_r8_b3_strazce_vidi_i_neprime_dotazy_2026_11_06(druh):
```

**Dekorátory:** `@pytest.mark.parametrize("druh", sorted(_VZORKY_BEZ_FILTRU))`

**Účel:** Hlídá, že strážce najde i nepřímé tvary dotazu na glykémii.

**Vstupy:** `druh`: jeden z pěti vzorků v konstantě `_VZORKY_BEZ_FILTRU` (`select_from`, `join`, `aliased`, sloupec v proměnné, syrové SQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro text vzorku zavolá `_dotazy_v_kodu`. Musí najít aspoň jeden úsek a žádný z úseků nesmí obsahovat značku filtru z konstanty `ZNACKY`, protože vzorky jsou záměrně bez filtru.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, pět případů parametrizace.

<a id="symbol-95e68616921d7f07"></a>
### `test_r8_b3_vzorek_s_filtrem_projde_2026_11_06`

**ID:** `SYMBOL-95e68616921d7f07` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:174–178`

```python
def test_r8_b3_vzorek_s_filtrem_projde_2026_11_06():
```

**Účel:** Hlídá, že dotaz s filtrem smazaných strážce najde a filtr pozná.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vzorek s aliasem `aliased(GlucoseReading)` a podmínkou `is_deleted.is_(False)` musí dát aspoň jeden úsek a každý úsek musí obsahovat značku z `ZNACKY`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a889b391355916a1"></a>
### `test_b11f_kazdy_dotaz_na_glykemii_vylucuje_smazane_2026_11_05`

**ID:** `SYMBOL-a889b391355916a1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:181–184`

```python
def test_b11f_kazdy_dotaz_na_glykemii_vylucuje_smazane_2026_11_05():
```

**Účel:** Hlídá, že každý dotaz produkčního kódu na glykémii vylučuje smazané řádky, nebo je ve vyjmenovaných výjimkách.

**Vstupy:** Bez parametrů; konstanty `ZNACKY` (šest značek filtru, přímo `is_deleted` nebo sdílený pomocník, který ho obsahuje) a `VYJIMKY` (sedm dvojic soubor a funkce s důvodem).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Z `_dotazy_na_glykemii` vybere dotazy, jejichž úsek neobsahuje žádnou značku a jejichž dvojice (soubor, funkce) není ve `VYJIMKY`. Seznam musí být prázdný; zpráva vyjmenuje soubor, řádek a funkci.

**Vedlejší účinky:** Jen čtení zdroje.

**Chyby a meze:** Značku pozná jen podle textu úseku; filtr přidaný jinde než ve výrazu dotazu nevidí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2e0300b387d9412f"></a>
### `test_b11f_vyjimky_stale_existuji_2026_11_05`

**ID:** `SYMBOL-2e0300b387d9412f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:187–195`

```python
def test_b11f_vyjimky_stale_existuji_2026_11_05():
```

**Účel:** Hlídá, že seznam výjimek není zastaralý ani zbytečný.

**Vstupy:** Bez parametrů; konstanty `VYJIMKY` a `ZNACKY`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Posbírá úseky dotazů podle dvojice (soubor, funkce). Každá výjimka musí mít v kódu aspoň jeden dotaz a žádná výjimka nesmí mít všechny dotazy už se značkou filtru.

**Vedlejší účinky:** Jen čtení zdroje.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bee1821c4506d5e7"></a>
### `test_b11f_chranene_soubory_beze_zmeny_2026_11_05`

**ID:** `SYMBOL-bee1821c4506d5e7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:198–203`

```python
def test_b11f_chranene_soubory_beze_zmeny_2026_11_05():
```

**Účel:** Hlídá, že seznam chráněných souborů výpočtu IOB a dávky dál obsahuje oba soubory. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Bez parametrů; konstanta `CHRANENE` z modulu `tests.test_f9_nesaha_na_matematiku_2026_10_23`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `CHRANENE` musí obsahovat `services/iob_service.py` a `services/bolus_calculator_service.py`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Ověřuje jen přítomnost v seznamu, ne obsah souborů. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bb96c789649cfb2f"></a>
### `_glykemie`

**ID:** `SYMBOL-bb96c789649cfb2f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:208–219`

```python
async def _glykemie(db, user_id, hodnota, kdy, *, zdroj="manual", smazana=False, klic=None):
```

**Účel:** Pomocná funkce vloží do testovací databáze jeden řádek glykémie s daným časem.

**Vstupy:** `db`; `user_id`; `hodnota`; `kdy`: čas; pojmenované `zdroj` (výchozí `"manual"`), `smazana` (výchozí `False`) a `klic` (výchozí náhodné UUID).

**Výstup:** Uložený objekt `GlucoseReading`.

**Postup:** Vytvoří `GlucoseReading` s `is_calibration=False`, přidá ho do relace a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy exportu CSV a párování léčby hypa.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-48d65b25c3957bf8"></a>
### `test_b11f_csv_export_bez_smazane_rucni_2026_11_05`

**ID:** `SYMBOL-48d65b25c3957bf8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:223–233`

```python
async def test_b11f_csv_export_bez_smazane_rucni_2026_11_05(client, auth_headers, db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že export glykémií do CSV vynechá smazanou ruční hodnotu a ostatní ponechá.

**Vstupy:** Fixtures `client` (testovací klient HTTP nad aplikací), `auth_headers` (hlavičky přihlášeného testovacího uživatele), `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Před dvěma hodinami vloží smazanou ruční hodnotu, o deset minut později nesmazanou ruční a o dalších deset minut hodnotu ze zdroje `dexcom_share`; všechny tři hodnoty jsou různé. `GET /api/v1/export/csv/cgm` s `days=1` musí mít stav 200; text smazané hodnoty v odpovědi být nesmí, obě další ano.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Kontroluje text hodnoty v celé odpovědi, ne sloupce CSV. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-8cc97a34bd31b3e2"></a>
### `test_b11f_lecba_hypa_nesparuje_smazanou_rucni_2026_11_05`

**ID:** `SYMBOL-8cc97a34bd31b3e2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b11f_smazane_rucni_glykemie_vyloucene_2026_11_05.py:237–247`

```python
async def test_b11f_lecba_hypa_nesparuje_smazanou_rucni_2026_11_05(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že záznam léčby hypa se nespáruje se smazanou nízkou ruční hodnotou, ale s nesmazanou ano. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Čas léčby je před hodinou. Vloží smazanou nízkou ruční hodnotu 30 minut před ním a nenízkou hodnotu ze zdroje `dexcom_share` 20 minut před ním; `_find_hypo_pairing` musí vrátit `None`. Po vložení nesmazané nízké ruční hodnoty 10 minut před léčbou musí vrátit 1 (příznak spárování).

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).


## Soubor `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py`

Soubor má 181 řádků (SHA-256 obsahu v LF `9a38a6f79a250e22d0444f173cca11bae8281db8c37cbd439e30a00776754fb8`) a přidal ho commit `0a80d5898` (5. 11. 2026). Hlídá, že smazaná ruční glykémie nevstupuje do skóre rizika hypa, do upozornění po jídle ani do přiřazení glykémie k bodům časové osy IOB a že výsledek je stejný, jako by hodnota nikdy nebyla zadána. Nesmazaná ruční glykémie se počítá dál. Docstring uvádí, že vzorce, prahy ani zaokrouhlení se nemění. Konstanta modulu: `UTC`. Testů: 6, bez parametrizace; definic na stránce: 11.

**Platnost:** Testový kód repozitáře od `0a80d5898` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-e8fc041a4542cf72"></a>
### `_glykemie`

**ID:** `SYMBOL-e8fc041a4542cf72` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:36–46`

```python
async def _glykemie(db, user_id, hodnota, kdy, *, zdroj="manual", smazana=False):
```

**Účel:** Pomocná funkce vloží do testovací databáze jeden řádek glykémie s daným časem.

**Vstupy:** `db`; `user_id`; `hodnota`; `kdy`; pojmenované `zdroj` (výchozí `"manual"`) a `smazana` (výchozí `False`).

**Výstup:** Uložený objekt `GlucoseReading`.

**Postup:** Vytvoří `GlucoseReading` s `is_calibration=False` a náhodným klíčem, přidá ho do relace a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Všechny testy modulu.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-a8894f4653ded651"></a>
### `_nikdy_nezadana`

**ID:** `SYMBOL-a8894f4653ded651` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:49–52`

```python
async def _nikdy_nezadana(db, radek):
```

**Účel:** Odstraní řádek z databáze úplně, aby šlo porovnat výsledek se stavem, kdy hodnota nikdy nebyla zadána.

**Vstupy:** `db`; `radek`: objekt glykémie.

**Výstup:** Bez návratové hodnoty.

**Postup:** Zavolá `db.delete(radek)` a `flush`.

**Vedlejší účinky:** Smazání řádku v testovací databázi.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy se smazanou hodnotou.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-7ef235caa7b8f814"></a>
### `_skore`

**ID:** `SYMBOL-7ef235caa7b8f814` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:55–57`

```python
def _skore(r):
```

**Účel:** Vytáhne z výsledku skóre rizika hypa pole, která se porovnávají.

**Vstupy:** `r`: výsledek `calculate_risk_score`.

**Výstup:** N-tice (`score`, `risk_level`, `cgm_value`, `cgm_trend`, `iob_value`, seznam `contributing_factors`).

**Postup:** Sestaví n-tici z atributů.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_r1_skore_hypa_bez_smazane_rucni_2026_11_05`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-2a3e61ca25f1c70d"></a>
### `test_r1_skore_hypa_bez_smazane_rucni_2026_11_05`

**ID:** `SYMBOL-2a3e61ca25f1c70d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:63–77`

```python
async def test_r1_skore_hypa_bez_smazane_rucni_2026_11_05(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že skóre rizika hypa nepoužije smazanou ruční glykémii. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží nesmazanou ruční hodnotu před deseti minutami a novější smazanou nižší ruční hodnotu před dvěma minutami. `calculate_risk_score` musí vzít jako `cgm_value` nesmazanou hodnotu. Pak smazaný řádek odstraní úplně (`_nikdy_nezadana`) a nový výsledek musí mít v polích `_skore` totéž.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-d10b5a972a9474a0"></a>
### `test_r1_skore_hypa_nesmazana_rucni_se_pocita_dal_2026_11_05`

**ID:** `SYMBOL-d10b5a972a9474a0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:81–91`

```python
async def test_r1_skore_hypa_nesmazana_rucni_se_pocita_dal_2026_11_05(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že nesmazaná ruční glykémie do skóre rizika hypa dál vstupuje. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Spočte skóre se starší ruční hodnotou, pak přidá novější nižší nesmazanou ruční hodnotu. Nové skóre musí mít `cgm_value` rovnou novější hodnotě a `score` vyšší než předtím.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-36e07768c4def858"></a>
### `test_r1_upozorneni_po_jidle_bez_smazane_rucni_2026_11_05`

**ID:** `SYMBOL-36e07768c4def858` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:97–112`

```python
async def test_r1_upozorneni_po_jidle_bez_smazane_rucni_2026_11_05(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že upozornění po jídle nebere jako poslední glykémii smazanou ruční hodnotu. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží nesmazanou ruční hodnotu před deseti minutami a novější smazanou vyšší před minutou. `_get_latest_cgm` musí vrátit dvojici se starší nesmazanou hodnotou. Po úplném odstranění smazaného řádku musí vrátit totéž a `_classify` s pevným horním prahem musí pro obě hodnoty dát stejnou úroveň.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-b3ec6338f038d295"></a>
### `test_r1_upozorneni_po_jidle_nesmazana_rucni_se_pocita_dal_2026_11_05`

**ID:** `SYMBOL-b3ec6338f038d295` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:116–124`

```python
async def test_r1_upozorneni_po_jidle_nesmazana_rucni_se_pocita_dal_2026_11_05(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že nesmazaná novější ruční glykémie je pro upozornění po jídle poslední hodnotou. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží dvě nesmazané ruční hodnoty; `_get_latest_cgm` musí vrátit novější z nich.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-c7d9566173c8f9c3"></a>
### `_davka`

**ID:** `SYMBOL-c7d9566173c8f9c3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:129–139`

```python
async def _davka(db, uid, kdy):
```

**Účel:** Pomocná funkce vloží do testovací databáze jednu dávku rychlého inzulinu.

**Vstupy:** `db`; `uid`; `kdy`: čas dávky.

**Výstup:** Uložený objekt `InsulinDose`.

**Postup:** Vytvoří `InsulinDose` s pevným množstvím, typem `rapid`, názvem a podtypem inzulinu, zdrojem `novopen6` a náhodným klíčem; přidá ji a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy časové osy IOB.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-86fcf84d7928e506"></a>
### `_osa`

**ID:** `SYMBOL-86fcf84d7928e506` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:142–151`

```python
async def _osa(db, uid, od, do):
```

**Účel:** Přepočítá časovou osu IOB pro úsek a vrátí její body.

**Vstupy:** `db`; `uid`; `od` a `do`: začátek a konec úseku.

**Výstup:** Seznam čtveřic (`timestamp`, `iob_value`, `cgm_value`, `active_doses`) seřazený podle času.

**Postup:** Zavolá `recalculate_iob_timeline(db, uid, from_time=od, to_time=do)` a načte řádky `IOBTimeline` uživatele s volbou `populate_existing=True`.

**Vedlejší účinky:** Přepočet zapisuje body časové osy do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy časové osy IOB.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-75e19076e64bbbaa"></a>
### `test_r1_iob_osa_bez_smazane_rucni_2026_11_05`

**ID:** `SYMBOL-75e19076e64bbbaa` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:155–170`

```python
async def test_r1_iob_osa_bez_smazane_rucni_2026_11_05(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že časová osa IOB nepřiřadí k bodu smazanou ruční glykémii. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Čas zaokrouhlí na minutu, úsek začíná před třiceti minutami. Vloží dávku před hodinou, hodnotu ze zdroje `dexcom_share` 20 minut po začátku úseku a smazanou ruční hodnotu 10 minut po začátku. Bod v desáté minutě musí mít `cgm_value` `None`, bod ve dvacáté minutě senzorovou hodnotu. Po úplném odstranění smazaného řádku musí přepočet dát totožnou osu.

**Vedlejší účinky:** Zápis do testovací databáze (dávka, glykémie, body osy).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-e04bb5a817e8d9fa"></a>
### `test_r1_iob_osa_nesmazana_rucni_se_pocita_dal_2026_11_05`

**ID:** `SYMBOL-e04bb5a817e8d9fa` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r1_smazane_rucni_glykemie_mimo_vypocty_2026_11_05.py:174–181`

```python
async def test_r1_iob_osa_nesmazana_rucni_se_pocita_dal_2026_11_05(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že nesmazaná ruční glykémie se k bodu časové osy IOB dál přiřadí. Karta jen popisuje, co test ověřuje; výpočet ani jeho prahy nehodnotí. 

**Vstupy:** Fixtures `db` a `test_user` ze společného conftestu; značka `@pytest.mark.db` (test potřebuje skutečnou testovací databázi PostgreSQL).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Se stejnou dávkou vloží nesmazanou ruční hodnotu 10 minut po začátku úseku; bod v desáté minutě musí mít `cgm_value` rovnou této hodnotě.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).


## Soubor `backend/tests/test_r8_d2_audit_rucni_glykemie_smazani_uctu_2026_11_06.py`

Soubor má 95 řádků (SHA-256 obsahu v LF `9caf6cc78459500f33d97a2f2d2112ee12276c8487be9b83b268bed0fb8cf1e3`) a přidal ho commit `395262dbc` (5. 11. 2026). Hlídá, že trvalé smazání účtu smaže i auditní záznamy úpravy a smazání ruční glykémie (nesou hodnotu, čas, adresu IP a user-agent), ale jen tyto dvě akce a jen u mazaného účtu; jiný audit se jako dřív jen odpojí. Modul nemá konstanty. Testů: 2, bez parametrizace; definic na stránce: 5.

**Platnost:** Testový kód repozitáře od `395262dbc` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-9e7d3bda9d054e1d"></a>
### `_user`

**ID:** `SYMBOL-9e7d3bda9d054e1d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_d2_audit_rucni_glykemie_smazani_uctu_2026_11_06.py:23–32`

```python
async def _user(db, jmeno: str) -> User:
```

**Účel:** Pomocná funkce založí v testovací databázi aktivního uživatele.

**Vstupy:** `db`; `jmeno`: uživatelské jméno, z něhož se složí i vymyšlená adresa v místní doméně.

**Výstup:** Uložený objekt `User`.

**Postup:** Vytvoří `User` s adresou, jménem, hashem vymyšleného hesla (`hash_password`) a `is_active=True`; přidá ho a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_r8_d2_smazani_uctu_smaze_audit_rucni_glykemie_jen_toho_uctu`.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-81630975a7ebfe90"></a>
### `_audit`

**ID:** `SYMBOL-81630975a7ebfe90` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_d2_audit_rucni_glykemie_smazani_uctu_2026_11_06.py:35–48`

```python
async def _audit(db, uid: int, akce: str, *, hodnota: float | None = None) -> int:
```

**Účel:** Pomocná funkce zapíše jeden auditní záznam a vrátí jeho id.

**Vstupy:** `db`; `uid`; `akce`; pojmenovaná `hodnota` (výchozí `None`).

**Výstup:** Celé číslo: `id` nového záznamu `AuditLog`.

**Postup:** Vytvoří `AuditLog` s `entity_type` `glucose_reading` u akcí začínajících `glucose.`, jinak `user`, a `entity_id` 1. `old_value` nese hodnotu a pevný čas jen při zadané hodnotě, `new_value` je `{"is_deleted": True}` jen u akcí končících `_deleted`. Adresa IP je dokumentační a user-agent pevný řetězec; záznam přidá a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Nulová hodnota by se vyhodnotila jako nezadaná (`old_value` `None`).

**Volající a návaznosti:** Test smazání účtu.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-045d3c1c589ad009"></a>
### `denik`

**ID:** `SYMBOL-045d3c1c589ad009` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_d2_audit_rucni_glykemie_smazani_uctu_2026_11_06.py:52–57`

```python
def denik(monkeypatch, tmp_path):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture přesměruje deník výmazů do dočasné složky testu.

**Vstupy:** Fixtures `monkeypatch` a `tmp_path`. Dekorátor `@pytest.fixture`.

**Výstup:** Cesta k souboru `erasure_ledger.jsonl` v dočasné složce.

**Postup:** Nahradí `services.erasure_ledger.cesta_deniku` funkcí, která vrací tuto cestu.

**Vedlejší účinky:** Dočasná náhrada funkce modulu; deník se nezapisuje do skutečného umístění.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_r8_d2_smazani_uctu_smaze_audit_rucni_glykemie_jen_toho_uctu`.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-5f2ab17817971633"></a>
### `test_r8_d2_smazani_uctu_smaze_audit_rucni_glykemie_jen_toho_uctu`

**ID:** `SYMBOL-5f2ab17817971633` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_d2_audit_rucni_glykemie_smazani_uctu_2026_11_06.py:61–87`

```python
async def test_r8_d2_smazani_uctu_smaze_audit_rucni_glykemie_jen_toho_uctu(db, denik):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že trvalé smazání účtu smaže auditní záznamy ruční glykémie jen tohoto účtu, ostatní audit jen odpojí a stopu výmazu ponechá.

**Vstupy:** Fixtures `db` a `denik`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Založí mazaného uživatele A a cizího uživatele B. A dostane záznamy `glucose.manual_updated`, `glucose.manual_deleted` a `auth.login`, B dva záznamy ruční glykémie. Zavolá `DataSubjectService(db).hard_delete(a)`. Oba záznamy ruční glykémie A musí zmizet; `auth.login` A musí zůstat s `user_id` `None`; musí zůstat právě jeden záznam `account.deleted` s `entity_id` A; oba záznamy B musí zůstat s `user_id` B.

**Vedlejší účinky:** Zápis a mazání v testovací databázi; deník výmazů v dočasné složce.

**Chyby a meze:** Test nemá značku `@pytest.mark.db`; fixture `db` ze společného conftestu pracuje s testovací databází. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test.

<a id="symbol-43cbd3d328c46280"></a>
### `test_r8_d2_mazane_akce_jsou_jen_rucni_glykemie`

**ID:** `SYMBOL-43cbd3d328c46280` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_d2_audit_rucni_glykemie_smazani_uctu_2026_11_06.py:90–95`

```python
def test_r8_d2_mazane_akce_jsou_jen_rucni_glykemie():
```

**Účel:** Hlídá, že se smazáním účtu mažou jen dvě akce auditu ruční glykémie a obě jsou platné akce.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Množina `AUDIT_AKCE_MAZANE_SE_SMAZANIM_UCTU` ze `services.data_subject_service` musí být přesně `glucose.manual_updated` a `glucose.manual_deleted` a musí být podmnožinou `AUDIT_ACTIONS`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
