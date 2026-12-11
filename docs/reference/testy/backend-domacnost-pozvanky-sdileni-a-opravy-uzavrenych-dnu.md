# Testy backendu: domácnost a pozvánky, sdílení a opravy z 29. 10. a 3. 11. 2026

[Reference](../README.md) · [Pozvánky domácnosti](../backend/domacnost-pozvanky.md#symbol-780317a61b45a210) · [Ověření e-mailu](../backend/overeni-emailu.md#symbol-64de0b1c08cae966) · [Registrace a obnova hesla](../backend/autentizace.md#symbol-12dbda9af51a2129) · [Hlášení pádů](../backend/hlaseni-padu.md#symbol-5e68e713cbd86e07) · [Router Oura](../backend/oura-router.md#symbol-fe33888498a58d8f) · [Redakce adres v logu](../backend/redakce-access-url.md#SYMBOL-4e5eb7962c002575) · [Desetinná čárka reportu](../backend/jazyk-reportu.md#symbol-23cd16add1dc5e0e) · [TDD](../backend/isf.md#symbol-b22ca0e313435996) · [Protokol jídla](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) · [Zarovnání Dexcom](../backend/dexcom-zarovnani.md#symbol-7489669d822c7526) · [Čtečka Modelu B](../backend/model-b-data.md#symbol-06a4a97d21d624e6) · [Stín Modelu A](../backend/model-a.md#symbol-545cacdf84ccac48)

Pět testových modulů backendu z 28. 10. až 3. 11. 2026 hlídá registraci a domácnost (první správce, pozvánky, ověření e-mailu, výmaz člena) a opravy z kontrol 29. 10. a 3. 11. 2026: podepsaný `state` Oura, redakci access logu, hlášení pádů a chyb bez osobních údajů, výchozí hodnoty bez údajů majitele, formát čísel a uzavřené dny v reportu, TDD z uzavřených dnů, Dexcom Share a čtečku Modelu B. Testy dávek, IOB, glykémie a Dexcomu stránka jen popisuje; testovací e-maily, hesla, jména v poznámkách a syntetické hodnoty ze zdroje neuvádí.

Stránka popisuje 117 definic 5 modulů s 94 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Karty jsou definice modulu a metody tříd; vnořené funkce, vnořené třídy a anonymní funkce jsou součástí karty rodiče a konstanty modulů popisuje úvod oddílu souboru. Seznamy případů parametrizace jsou v dekorátorech zkrácené na počet. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_vv_r1_domacnost_2026_10_28.py`

Soubor má 294 řádků (SHA-256 obsahu v LF `03afead99afbf3b6d54894e91aced3664d2b5b4557f77d7e6a4c39bef8dc34ce`). Přidal ho commit `9c3f65a31` (28. 10. 2026), později ho upravil commit `44fe16bcd` (30. 10. 2026). Hlídá registraci a členy domácnosti (varianta B podle rozhodnutí majitele z 28. 10. 2026): první účet na prázdném serveru je správce, správce vydá jednorázovou pozvánku s platností sedm dní, kterou jde zrušit, pozvaný si založí vlastní účet a cizí člověk bez pozvánky se nezaregistruje. Dva testy jsou čisté funkce, ostatní pracují s testovací aplikací a PostgreSQL společného conftestu. Konstanta modulu: `_PW` (testovací heslo, zde se neuvádí). Definic: 24, z toho 16 testů; testy celkem: 16 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-622931ccfda9cfff"></a>
### `_rezim_tvuj_server`

**ID:** `SYMBOL-622931ccfda9cfff` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:29–37`

```python
def _rezim_tvuj_server(monkeypatch):
```

**Dekorátory:** `@pytest.fixture(autouse=True)`

**Účel:** Fixtura režimu „Tvůj server“: veřejná registrace ani studijní režim nejsou zapnuté.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture(autouse=True)`.

**Výstup:** Generátor bez hodnoty.

**Postup:** Vypne `settings.enable_registration` a `settings.study_mode` a před testem i po něm vyprázdní paměť omezovače `rate_limit._buckets`.

**Vedlejší účinky:** Změna konfigurace a paměti omezovače po dobu testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest automaticky u každého testu modulu.

**Čas a životní cyklus:** Kolem každého testu.

<a id="symbol-bbf8d67482e6d37e"></a>
### `prazdny_server`

**ID:** `SYMBOL-bbf8d67482e6d37e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:41–60`

```python
async def prazdny_server(db, monkeypatch):
```

**Dekorátory:** `@pytest_asyncio.fixture`

**Účel:** Fixtura, která napodobí prázdný server i v testovací databázi s účty z jiných testů.

**Vstupy:** `db`, `monkeypatch`. Dekorátor `@pytest_asyncio.fixture`.

**Výstup:** Instalační kód prvního správce ze `setup_token_service.vytvor()`.

**Postup:** Zapamatuje si ID existujících účtů a funkci `_nejaky_uzivatel` služby pozvánek nahradí vnořenou funkcí `_nejaky_novy`, která za „nějakého uživatele“ považuje jen účet vzniklý v testu. Podle docstringu transakční zámek běží doopravdy. Po testu zavolá `zanikni()`; komentář: první správce se zakládá jen s instalačním kódem z logu serveru.

**Vedlejší účinky:** Změna služby pozvánek po dobu testu; instalační kód v paměti služby.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`).

**Volající a návaznosti:** Testy prvního účtu.

**Čas a životní cyklus:** Asynchronní fixtura na jeden test.

<a id="symbol-e7ea24296bf77828"></a>
### `spravce`

**ID:** `SYMBOL-e7ea24296bf77828` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:64–71`

```python
async def spravce(db) -> User:
```

**Dekorátory:** `@pytest_asyncio.fixture`

**Účel:** Fixtura účtu správce domácnosti.

**Vstupy:** `db`. Dekorátor `@pytest_asyncio.fixture`.

**Výstup:** Objekt `User` s `is_admin` `True`.

**Postup:** Založí aktivní účet s testovacím heslem `_PW` a provede `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`).

**Volající a návaznosti:** Testy pozvánek.

**Čas a životní cyklus:** Asynchronní fixtura na jeden test.

<a id="symbol-60737bfb7b591fa2"></a>
### `clen`

**ID:** `SYMBOL-60737bfb7b591fa2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:75–82`

```python
async def clen(db) -> User:
```

**Dekorátory:** `@pytest_asyncio.fixture`

**Účel:** Fixtura účtu člena domácnosti bez práv správce.

**Vstupy:** `db`. Dekorátor `@pytest_asyncio.fixture`.

**Výstup:** Objekt `User` s `is_admin` `False`.

**Postup:** Založí aktivní účet s testovacím heslem a provede `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`).

**Volající a návaznosti:** Testy oprávnění a neenumerace.

**Čas a životní cyklus:** Asynchronní fixtura na jeden test.

<a id="symbol-400fb7153c2d8b30"></a>
### `_login`

**ID:** `SYMBOL-400fb7153c2d8b30` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:85–88`

```python
async def _login(client, email: str) -> dict:
```

**Účel:** Přihlásí účet a vrátí hlavičku autorizace.

**Vstupy:** `client`, `email`.

**Výstup:** Slovník s hlavičkou `Authorization` typu Bearer.

**Postup:** Pošle `POST /api/v1/auth/login` s testovacím heslem; stav musí být 200.

**Vedlejší účinky:** Požadavek na testovací aplikaci.

**Chyby a meze:** Neúspěšné přihlášení shodí test.

**Volající a návaznosti:** Testy pozvánek.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-c906072189aa961a"></a>
### `_email`

**ID:** `SYMBOL-c906072189aa961a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:91–92`

```python
def _email() -> str:
```

**Účel:** Vytvoří jedinečný testovací e-mail.

**Vstupy:** Bez parametrů.

**Výstup:** Řetězec s náhodnou částí z `uuid4`.

**Postup:** Složí předponu, deset znaků z `uuid4` a testovací doménu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-9755cbede6047d5f"></a>
### `_registruj`

**ID:** `SYMBOL-9755cbede6047d5f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:95–99`

```python
async def _registruj(client, email: str, code=None):
```

**Účel:** Pošle požadavek na registraci.

**Vstupy:** `client`, `email`, nepovinný `code`.

**Výstup:** Odpověď testovací aplikace.

**Postup:** Sestaví tělo s e-mailem a testovacím heslem, s kódem přidá `invite_code` a pošle `POST /api/v1/auth/register`.

**Vedlejší účinky:** Požadavek na testovací aplikaci.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy registrace.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-22fa1f979d9f22de"></a>
### `_uzivatel`

**ID:** `SYMBOL-22fa1f979d9f22de` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:102–103`

```python
async def _uzivatel(db, email: str):
```

**Účel:** Najde účet podle e-mailu.

**Vstupy:** `db`, `email`.

**Výstup:** Objekt `User`, nebo `None`.

**Postup:** Dotaz `select(User)` s podmínkou na e-mail a `scalar_one_or_none`.

**Vedlejší účinky:** Čtení testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy registrace.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-7d02912e69bb1544"></a>
### `test_kod_ma_tvar_a_normalizace_2026_10_28`

**ID:** `SYMBOL-7d02912e69bb1544` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:108–113`

```python
def test_kod_ma_tvar_a_normalizace_2026_10_28():
```

**Účel:** Hlídá tvar kódu pozvánky a jeho normalizaci.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód z `vygeneruj_kod` má 19 znaků se třemi pomlčkami a znaky z `ABECEDA`. `otisk_kodu` dá stejný otisk i pro kód malými písmeny s mezerami místo pomlček a otisk není kód sám.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8bb06a6bc7ca151d"></a>
### `test_odkaz_s_serverem_jen_kdyz_je_nastaven_2026_10_28`

**ID:** `SYMBOL-8bb06a6bc7ca151d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:116–119`

```python
def test_odkaz_s_serverem_jen_kdyz_je_nastaven_2026_10_28():
```

**Účel:** Hlídá odkaz pozvánky s adresou serveru jen tehdy, když je zadaná.

**Vstupy:** Bez parametrů; vymyšlená adresa v doméně `example`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez adresy vrátí `odkaz_pozvanky` odkaz aplikace `glucobite://register?invite_code=…`. S adresou obsahuje odkaz parametr `server` se zakódovanou adresou serveru.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-75e683765f478a1b"></a>
### `test_prvni_ucet_na_prazdnem_serveru_je_spravce_2026_10_28`

**ID:** `SYMBOL-75e683765f478a1b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:125–131`

```python
async def test_prvni_ucet_na_prazdnem_serveru_je_spravce_2026_10_28(client, db, prazdny_server):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že první účet na prázdném serveru je správce.

**Vstupy:** `client`, `db`, `prazdny_server`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zaregistruje účet s instalačním kódem; odpověď 202, účet má `is_admin` `True` a `created_via` `first_admin`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-4f14289222693a73"></a>
### `test_druhy_ucet_bez_kodu_odmitnut_2026_10_28`

**ID:** `SYMBOL-4f14289222693a73` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:135–141`

```python
async def test_druhy_ucet_bez_kodu_odmitnut_2026_10_28(client, db, prazdny_server):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že po prvním účtu se bez pozvánky nikdo další nezaregistruje.

**Vstupy:** `client`, `db`, `prazdny_server`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** První registrace s instalačním kódem vrátí 202. Druhá bez kódu vrátí 404 (komentář: registrace bez pozvánky „neexistuje“) a účet nevznikne.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-24b190e5ad50b0b9"></a>
### `test_cizi_bez_kodu_na_serveru_s_ucty_odmitnut_2026_10_28`

**ID:** `SYMBOL-24b190e5ad50b0b9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:145–149`

```python
async def test_cizi_bez_kodu_na_serveru_s_ucty_odmitnut_2026_10_28(client, db, spravce):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá odmítnutí cizího člověka na serveru, který už účty má.

**Vstupy:** `client`, `db`, `spravce`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Registrace bez kódu vrátí 404 a s neexistujícím kódem 403; účet nevznikne.

**Vedlejší účinky:** Zápis správce do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-dceba3a8963a426e"></a>
### `test_prazdnost_se_overuje_pod_zamkem_2026_10_28`

**ID:** `SYMBOL-dceba3a8963a426e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:152–158`

```python
def test_prazdnost_se_overuje_pod_zamkem_2026_10_28():
```

**Účel:** Hlídá pořadí kontrol při souběhu dvou prvních registrací.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `inspect.getsource` přečte `server_je_prazdny_pod_zamkem`: `_nejaky_uzivatel` se volá před `pg_advisory_xact_lock` a ve zdroji je dvakrát (kontrola, zámek, kontrola znovu).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kontrola zdroje je textová. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e76273316b2ff6c7"></a>
### `test_platna_pozvanka_zalozi_clena_a_spali_se_2026_10_28`

**ID:** `SYMBOL-e76273316b2ff6c7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:164–191`

```python
async def test_platna_pozvanka_zalozi_clena_a_spali_se_2026_10_28(client, db, spravce):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá celý život platné pozvánky: vydání, registraci člena, spálení a nemožnost zrušit použitou.

**Vstupy:** `client`, `db`, `spravce`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Správce vydá pozvánku přes `POST /api/v1/household/invites` (201); odkaz začíná `glucobite://register?invite_code=` a platnost končí víc než za šest dní a 23 hodin a nejvýš za sedm dní. Registrace s kódem malými písmeny vrátí 202, účet není správce, má `created_via` `household_invite` a přihlásí se vlastním heslem. Druhá registrace s týmž kódem vrátí 403, seznam pozvánek ukáže stav `used` a zrušení použité pozvánky vrátí 409.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-2c6737942d63e885"></a>
### `test_prosla_pozvanka_odmitnuta_2026_10_28`

**ID:** `SYMBOL-2c6737942d63e885` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:195–202`

```python
async def test_prosla_pozvanka_odmitnuta_2026_10_28(client, db, spravce):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá odmítnutí prošlé pozvánky.

**Vstupy:** `client`, `db`, `spravce`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pozvánce z `vytvor_pozvanku` posune platnost do minulosti. Registrace vrátí 403, účet nevznikne a `stav_pozvanky` vrátí `STAV_PROSLA`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-50be5ec0bda67e9a"></a>
### `test_zrusena_pozvanka_odmitnuta_2026_10_28`

**ID:** `SYMBOL-50be5ec0bda67e9a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:206–218`

```python
async def test_zrusena_pozvanka_odmitnuta_2026_10_28(client, db, spravce):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá zrušení pozvánky a odmítnutí zrušeného kódu.

**Vstupy:** `client`, `db`, `spravce`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zrušení `DELETE /api/v1/household/invites/{id}` vrátí 204, opakované také (idempotentně). Registrace se zrušeným kódem vrátí 403 a seznam ukáže stav `revoked`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-a7769fd308f1b090"></a>
### `test_ne_spravce_nesmi_zvat_2026_10_28`

**ID:** `SYMBOL-a7769fd308f1b090` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:222–226`

```python
async def test_ne_spravce_nesmi_zvat_2026_10_28(client, spravce, clen):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že pozvánky smí vydávat a číst jen správce.

**Vstupy:** `client`, `spravce`, `clen`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Člen dostane na vydání i seznam pozvánek 403; požadavek bez přihlášení 401.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-b336d4dd73ec7330"></a>
### `test_pozvanka_od_byvaleho_spravce_neplati_2026_10_28`

**ID:** `SYMBOL-b336d4dd73ec7330` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:230–237`

```python
async def test_pozvanka_od_byvaleho_spravce_neplati_2026_10_28(client, db, spravce):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že pozvánka od účtu, který přestal být správcem, neplatí.

**Vstupy:** `client`, `db`, `spravce`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po vydání pozvánky odebere správci `is_admin`. Registrace s kódem vrátí 403 a účet nevznikne.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-7acd100ae9bfd3b8"></a>
### `test_strop_aktivnich_pozvanek_2026_10_28`

**ID:** `SYMBOL-7acd100ae9bfd3b8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:241–248`

```python
async def test_strop_aktivnich_pozvanek_2026_10_28(client, db, spravce, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá strop aktivních pozvánek na jednoho správce.

**Vstupy:** `client`, `db`, `spravce`, `monkeypatch`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `MAX_AKTIVNICH_NA_SPRAVCE` na dvě. Dvě vydání vrátí 201, třetí 409.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-d51b8868f6b12656"></a>
### `test_existujici_email_s_pozvankou_kod_nespali_2026_10_28`

**ID:** `SYMBOL-d51b8868f6b12656` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:252–261`

```python
async def test_existujici_email_s_pozvankou_kod_nespali_2026_10_28(client, db, spravce, clen):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá neenumeraci: registrace existujícího e-mailu s pozvánkou vrátí stejnou odpověď, nezaloží druhý účet a kód nespálí.

**Vstupy:** `client`, `db`, `spravce`, `clen`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Registrace e-mailu člena s platným kódem vrátí 202, pozvánka zůstane bez `used_by_user_id` a s tím e-mailem je dál jen jeden účet.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-54baad2d178dcab5"></a>
### `test_v_db_jen_otisk_kodu_2026_10_28`

**ID:** `SYMBOL-54baad2d178dcab5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:265–270`

```python
async def test_v_db_jen_otisk_kodu_2026_10_28(db, spravce):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že databáze ukládá jen otisk kódu pozvánky.

**Vstupy:** `db`, `spravce`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uložený `code_hash` se rovná `otisk_kodu(kod)` a kód sám v něm není.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-23aa3f3697365213"></a>
### `test_studijni_kod_dal_funguje_2026_10_28`

**ID:** `SYMBOL-23aa3f3697365213` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:274–286`

```python
async def test_studijni_kod_dal_funguje_2026_10_28(client, db, spravce, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že studijní režim se studijním kódem funguje jako dřív.

**Vstupy:** `client`, `db`, `spravce`, `monkeypatch`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapne `study_mode` a vytvoří studijní pozvánku `create_invite`. Registrace s ní vrátí 202 a účet má `created_via` `study_invite` bez práv správce; registrace bez kódu vrátí 403.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-ddb3c627523ed45a"></a>
### `test_version_info_household_invites_2026_10_28`

**ID:** `SYMBOL-ddb3c627523ed45a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_r1_domacnost_2026_10_28.py:289–294`

```python
def test_version_info_household_invites_2026_10_28():
```

**Účel:** Hlídá moduly pozvánek domácnosti ve `version-info`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `server_modules()` má `household_invites` `True` a obsahuje klíč `registration_invite_only`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_run2b_be_opravy_2026_10_29.py`

Soubor má 187 řádků (SHA-256 obsahu v LF `557cd54bdd50d41dca40b737f0d0595c375eb78647961dd52fbc9ec4aac2244e`). Přidal ho commit `03dfd3b5c` (29. 10. 2026). Hlídá čtyři opravy z 29. 10. 2026: skript brány K2 volá jen existující testy a dál hlídá pojistku bezpečnostních funkcí, ne-ASCII nebo špatně tvarovaný `state` Oura se odmítne a návrat z Oura vrátí 400 místo 500, access log rediguje `state` i `code` a spotřebovaný podepsaný `state` se zapíše do tabulky `oauth_states`, a desetinná čísla českého reportu jdou přes `_cislo_cz_d73` (mění se jen formát). Bez PostgreSQL; jednorázovost napříč procesy běží nad SQLite v paměti. Před importy modul nastaví testovací proměnné prostředí (hodnoty se zde neuvádějí). Konstanty modulu: `BACKEND` a `REPO` (cesty). Definic: 16, z toho 11 testů; testy celkem: 17 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`. Skripty bran v `docker/` jsou nástroje repozitáře spouštěné ručně na serveru; od revize `1dae80729` jsou beze změny.

<a id="symbol-57038558169d2b6d"></a>
### `setup_schema`

**ID:** `SYMBOL-57038558169d2b6d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:34–36`

```python
def setup_schema():
```

**Dekorátory:** `@pytest.fixture(scope="session")`

**Účel:** Přepíše session fixturu `setup_schema` společného conftestu prázdnou fixturou, protože modul databázi nepotřebuje.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture(scope="session")`.

**Výstup:** Generátor, který nic nevrací.

**Postup:** Jen `yield`; schéma testovací databáze se nezakládá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest místo fixtury conftestu pro testy tohoto modulu.

**Čas a životní cyklus:** Jednou za běh pytestu (rozsah session).

<a id="symbol-eb0c9f75871e5f64"></a>
### `test_k2_brana_vola_jen_existujici_testy_2026_10_29`

**ID:** `SYMBOL-eb0c9f75871e5f64` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:41–46`

```python
def test_k2_brana_vola_jen_existujici_testy_2026_10_29():
```

**Účel:** Hlídá, že skript brány `docker/run-k2-gate.sh` volá jen existující testové soubory.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Regulárním výrazem najde ve skriptu jména `tests/test_*.py`; aspoň jedno musí být a každé musí existovat v `backend/tests/`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c79c123b34bf0faf"></a>
### `test_k2_brana_dal_hlida_pojistku_bezpecnostnich_funkci_2026_10_29`

**ID:** `SYMBOL-c79c123b34bf0faf` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:49–53`

```python
def test_k2_brana_dal_hlida_pojistku_bezpecnostnich_funkci_2026_10_29():
```

**Účel:** Hlídá, že brána K2 volá nástupce smazaného testu oprávnění.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript nesmí jmenovat `tests/test_entitlements.py` a musí jmenovat [`tests/test_d11_safety_gates_2026_10_28.py`](backend-pojistka-bezpecnostnich-funkci-otisky-tajemstvi-a-stin-modelu-a.md). Docstring: nástupce hlídá, že bezpečnostní funkce nejsou za placenou branou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-30d645a717499f8c"></a>
### `oura`

**ID:** `SYMBOL-30d645a717499f8c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:59–64`

```python
def oura():
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixtura, která vrátí modul `routers.oura` s vyprázdněnou pamětí spotřebovaných podpisů.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture`.

**Výstup:** Modul `routers.oura`.

**Postup:** Před testem a po něm zavolá `_spotrebovane_podpisy.clear()`.

**Vedlejší účinky:** Změna paměti modulu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy podepsaného `state` v modulu.

**Čas a životní cyklus:** Kolem každého testu.

<a id="symbol-cf074e0a9f88b3b8"></a>
### `_podvrhni_podpis`

**ID:** `SYMBOL-cf074e0a9f88b3b8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:67–69`

```python
def _podvrhni_podpis(oura, znak: str) -> str:
```

**Účel:** Vytvoří podepsaný `state` s podvrženým prvním znakem podpisu.

**Vstupy:** `oura`: modul routeru; `znak`: náhradní znak.

**Výstup:** Řetězec `state`.

**Postup:** Rozdělí platný `state` na pět částí a první znak podpisu nahradí zadaným znakem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy ne-ASCII podpisu a callbacku.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-664acfcf92883b85"></a>
### `test_ne_ascii_podpis_neni_typeerror_2026_10_29`

**ID:** `SYMBOL-664acfcf92883b85` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:73–74`

```python
def test_ne_ascii_podpis_neni_typeerror_2026_10_29(oura, znak):
```

**Dekorátory:** `@pytest.mark.parametrize('znak', [4 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že ne-ASCII znak v podpisu se odmítne, nikoli chybou `TypeError`.

**Vstupy:** `oura`; parametrizace `znak` (čtyři případy): dvě česká písmena, arabská číslice a emoji.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_pop_state_user_id_signed` musí vrátit `None`. Docstring modulu: dřív `hmac.compare_digest` vyvolal `TypeError` a server vrátil 500.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d09085107c14d1ac"></a>
### `test_spatny_tvar_state_odmitnut_2026_10_29`

**ID:** `SYMBOL-d09085107c14d1ac` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:83–84`

```python
def test_spatny_tvar_state_odmitnut_2026_10_29(oura, state):
```

**Dekorátory:** `@pytest.mark.parametrize('state', [4 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá odmítnutí `state` se špatným tvarem jednotlivých částí.

**Vstupy:** `oura`; parametrizace `state` (čtyři případy): ne-ASCII číslice v ID, ne-ASCII nonce, koncový znak nového řádku a ne-hex znak v podpisu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_pop_state_user_id_signed` musí vrátit `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ba5df877ef65e6f6"></a>
### `test_callback_ne_ascii_state_vrati_400_ne_500_2026_10_29`

**ID:** `SYMBOL-ba5df877ef65e6f6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:87–103`

```python
async def test_callback_ne_ascii_state_vrati_400_ne_500_2026_10_29(oura, monkeypatch):
```

**Účel:** Hlídá, že návrat z Oura s ne-ASCII `state` vrátí 400, ne 500.

**Vstupy:** `oura`, `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uvnitř definuje vnořenou třídu `_RozbitaDB` s metodami `execute`, `commit`, `rollback` a `add` (databáze bez tabulky `oauth_states`; mimo `rollback` vyvolají `RuntimeError`). `je_nakonfigurovana` nahradí anonymní funkcí, která vrátí `True`. `oura_callback` s podvrženým podpisem vrátí stav 400.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-7b31e266081a9c77"></a>
### `test_access_log_rediguje_state_i_code_2026_10_29`

**ID:** `SYMBOL-7b31e266081a9c77` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:108–113`

```python
def test_access_log_rediguje_state_i_code_2026_10_29():
```

**Účel:** Hlídá, že access log rediguje `code` i `state` v adrese návratu z Oura.

**Vstupy:** Bez parametrů; vymyšlené hodnoty.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `redact_url_path` nahradí obě hodnoty značkou `REDACTED`; výsledek je přesně cesta s oběma parametry redigovanými.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-063ae4f1f16959c0"></a>
### `sqlite_db`

**ID:** `SYMBOL-063ae4f1f16959c0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:119–133`

```python
async def sqlite_db():
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixtura session nad SQLite v paměti jen s tabulkou `oauth_states`.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture` (asynchronní generátor; `asyncio_mode = auto`).

**Výstup:** Asynchronní session SQLAlchemy.

**Postup:** Vytvoří engine `sqlite+aiosqlite` v paměti, založí tabulku `OAuthState` a vrátí session; po testu ji zavře a engine uvolní.

**Vedlejší účinky:** Databáze v paměti procesu.

**Chyby a meze:** Potřebuje balíček `aiosqlite`.

**Volající a návaznosti:** Testy jednorázovosti napříč procesy.

**Čas a životní cyklus:** Asynchronní fixtura na jeden test.

<a id="symbol-92ef219226e97a3a"></a>
### `test_podepsany_state_nejde_znovu_ani_po_restartu_2026_10_29`

**ID:** `SYMBOL-92ef219226e97a3a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:136–140`

```python
async def test_podepsany_state_nejde_znovu_ani_po_restartu_2026_10_29(oura, sqlite_db):
```

**Účel:** Hlídá jednorázovost podepsaného `state` i po restartu nebo na jiném workeru.

**Vstupy:** `oura`, `sqlite_db`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** První `_pop_state_user_id` vrátí číslo uživatele. Po vyprázdnění paměti podpisů vrátí druhé volání `None`, protože spotřeba je zapsaná v databázi.

**Vedlejší účinky:** Zápis do SQLite v paměti.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-f1b34e7186714cf3"></a>
### `test_zaznam_spotreby_neni_platny_state_a_v_db_jen_hash_2026_10_29`

**ID:** `SYMBOL-f1b34e7186714cf3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:143–155`

```python
async def test_zaznam_spotreby_neni_platny_state_a_v_db_jen_hash_2026_10_29(oura, sqlite_db):
```

**Účel:** Hlídá podobu záznamu o spotřebovaném podpisu v tabulce `oauth_states`.

**Vstupy:** `oura`, `sqlite_db`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po spotřebě je v tabulce jeden řádek s poskytovatelem `oura_signed_used` (ne `oura`) a podpis v něm není doslova, jen otisk. `consume_state` služby `oauth_state_service` pro poskytovatele `oura` vrátí `None`, takže záznam nejde použít jako platný `state`.

**Vedlejší účinky:** Zápis do SQLite v paměti.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-06cd00c14e514338"></a>
### `_report_src`

**ID:** `SYMBOL-06cd00c14e514338` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:160–161`

```python
def _report_src() -> str:
```

**Účel:** Přečte zdroj `routers/report_html.py`.

**Vstupy:** Bez parametrů.

**Výstup:** Text souboru.

**Postup:** Čte soubor v UTF-8.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Textové testy formátu čísel reportu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-3185114281304dc7"></a>
### `test_predformatovana_desetinna_cisla_jdou_pres_cislo_cz_2026_10_29`

**ID:** `SYMBOL-3185114281304dc7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:164–166`

```python
def test_predformatovana_desetinna_cisla_jdou_pres_cislo_cz_2026_10_29():
```

**Účel:** Hlídá, že předformátovaná desetinná čísla reportu nemají natvrdo tečku.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Regulárním výrazem hledá přiřazení `_fmt_…` přímo z f-řetězce s formátem desetinných míst; seznam musí být prázdný.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c94b22c8eca893ca"></a>
### `test_pruh_a_dlazdice_tir_pres_cislo_cz_2026_10_29`

**ID:** `SYMBOL-c94b22c8eca893ca` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:169–175`

```python
def test_pruh_a_dlazdice_tir_pres_cislo_cz_2026_10_29():
```

**Účel:** Hlídá, že čtyři proměnné pruhu a dlaždic TIR jdou přes `_cislo_cz_d73`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj musí obsahovat přiřazení `_fmt_tir_1f`, `_fmt_below_1f`, `_fmt_tar1_1f` a `_fmt_tbr1_1f` přes `_cislo_cz_d73` a nesmí obsahovat tři starší formátování s tečkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d4334b81d241817e"></a>
### `test_cislo_cz_cs_carka_en_tecka_hodnota_stejna_2026_10_29`

**ID:** `SYMBOL-d4334b81d241817e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run2b_be_opravy_2026_10_29.py:178–187`

```python
def test_cislo_cz_cs_carka_en_tecka_hodnota_stejna_2026_10_29():
```

**Účel:** Hlídá, že `_cislo_cz_d73` mění jen oddělovač desetinných míst, ne hodnotu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V českém reportu vrací čárku a pro dvě desetinná místa stejný text jako formát Pythonu s čárkou místo tečky. Po přepnutí `_DESETINNA_CARKA_D89` na `False` (anglický report) vrací tečku; přepínač se v `finally` vrátí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_run3_be_sdileni_2026_10_29.py`

Soubor má 504 řádků (SHA-256 obsahu v LF `d9613dc5448d29c51d9245dd7d71a0ecc3058118a7491a0cd1103404b689f98e`). Přidal ho commit `b4d21da06` (29. 10. 2026), později ho upravily commity `44fe16bcd` (30. 10. 2026) a `3c63b15df` (3. 11. 2026). Hlídá opravy sdílení a účtů z 29. 10. 2026 bez PostgreSQL: redakci kódu pozvánky v access logu, událost odeslání e-mailu obnovy hesla jen při skutečném odeslání, očištěné hlášení pádu v logu, popis chyby `IntegrityError` bez e-mailu a otisku hesla, vlastní větu studijní registrace bez kódu, anonymizaci pozvánek po výmazu účtu, prázdné výchozí hodnoty účtů a potvrzení soukromí, `FIRST_ADMIN_EMAIL` pro prvního správce, ověření e-mailu pozvaného člena a štítek šablony IOB bez jména osoby. Pozvánky běží nad SQLite v paměti. Před importy modul nastaví testovací proměnné prostředí (hodnoty se zde neuvádějí); konstanty `BACKEND` a `REPO` jsou cesty. Testovací e-maily, hesla a poznámky pozvánek ze zdroje stránka neuvádí. Definic: 40, z toho 25 testů; testy celkem: 28 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`. Vzorový soubor `.env.example` v kořeni repozitáře je šablona konfigurace, ne součást vydání; od revize `1dae80729` se v něm změnil jen komentář.

<a id="symbol-c1d6f108a4f0f8ae"></a>
### `setup_schema`

**ID:** `SYMBOL-c1d6f108a4f0f8ae` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:40–42`

```python
def setup_schema():
```

**Dekorátory:** `@pytest.fixture(scope="session")`

**Účel:** Přepíše session fixturu `setup_schema` společného conftestu prázdnou fixturou, protože modul databázi nepotřebuje.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture(scope="session")`.

**Výstup:** Generátor, který nic nevrací.

**Postup:** Jen `yield`; schéma testovací databáze se nezakládá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest místo fixtury conftestu pro testy tohoto modulu.

**Čas a životní cyklus:** Jednou za běh pytestu (rozsah session).

<a id="symbol-156ad8f83a2abebd"></a>
### `test_r2_4_invite_code_v_access_logu_redigovany_2026_10_29`

**ID:** `SYMBOL-156ad8f83a2abebd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:47–52`

```python
def test_r2_4_invite_code_v_access_logu_redigovany_2026_10_29():
```

**Účel:** Hlídá, že access log rediguje kód pozvánky v adrese registrace.

**Vstupy:** Bez parametrů; vymyšlený kód.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `redact_url_path` nahradí hodnotu `invite_code` značkou `REDACTED` a ostatní parametr ponechá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a49d29685a17416e"></a>
### `_Vysledek`

**ID:** `SYMBOL-a49d29685a17416e` · **Druh:** třída · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:57–62`

```python
class _Vysledek:
```

**Účel:** Náhradní výsledek dotazu s jednou hodnotou.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s metodou `scalar_one_or_none`.

**Postup:** Jen nese hodnotu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_FakeDb`.

**Čas a životní cyklus:** Jedna instance na dotaz.

<a id="symbol-7d363ee60960ba68"></a>
### `_Vysledek.__init__`

**ID:** `SYMBOL-7d363ee60960ba68` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:58–59`

```python
def __init__(self, hodnota):
```

**Účel:** Konstruktor náhradního výsledku.

**Vstupy:** `hodnota`.

**Výstup:** Instance.

**Postup:** Uloží hodnotu do `_h`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_FakeDb`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-6e1f8b74ba9c44f8"></a>
### `_Vysledek.scalar_one_or_none`

**ID:** `SYMBOL-6e1f8b74ba9c44f8` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:61–62`

```python
def scalar_one_or_none(self):
```

**Účel:** Vrátí uloženou hodnotu.

**Vstupy:** Bez parametrů.

**Výstup:** Hodnota `_h`.

**Postup:** Vrátí ji.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Endpoint obnovy hesla v testu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-cea83b18af76871d"></a>
### `_FakeDb`

**ID:** `SYMBOL-cea83b18af76871d` · **Druh:** třída · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:65–76`

```python
class _FakeDb:
```

**Účel:** Náhradní session pro žádost o obnovu hesla: první dotaz najde uživatele, druhý nic.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s metodami `execute`, `add` a `commit`.

**Postup:** Vrací výsledky z fronty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečnou session.

**Volající a návaznosti:** Testy e-mailu obnovy hesla.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-7c9dfb1cbfb53940"></a>
### `_FakeDb.__init__`

**ID:** `SYMBOL-7c9dfb1cbfb53940` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:66–67`

```python
def __init__(self, user):
```

**Účel:** Konstruktor náhradní session.

**Vstupy:** `user`: náhradní uživatel.

**Výstup:** Instance s frontou dvou výsledků.

**Postup:** Nastaví frontu `_Vysledek(user)` a `_Vysledek(None)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy e-mailu obnovy hesla.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ccf5a3f80ace4a95"></a>
### `_FakeDb.execute`

**ID:** `SYMBOL-ccf5a3f80ace4a95` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:69–70`

```python
async def execute(self, *_a, **_k):
```

**Účel:** Vrátí další výsledek z fronty.

**Vstupy:** Libovolné argumenty.

**Výstup:** Objekt `_Vysledek`.

**Postup:** Odebere první položku fronty.

**Vedlejší účinky:** Změna fronty.

**Chyby a meze:** Třetí dotaz vyvolá `IndexError`.

**Volající a návaznosti:** Endpoint obnovy hesla.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-e5c5f01a734f484b"></a>
### `_FakeDb.add`

**ID:** `SYMBOL-e5c5f01a734f484b` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:72–73`

```python
def add(self, _o):
```

**Účel:** Přidání objektu, které nic neudělá.

**Vstupy:** `_o`.

**Výstup:** `None`.

**Postup:** Nic nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Endpoint obnovy hesla.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b94603147b74a7ae"></a>
### `_FakeDb.commit`

**ID:** `SYMBOL-b94603147b74a7ae` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:75–76`

```python
async def commit(self):
```

**Účel:** Potvrzení, které nic neudělá.

**Vstupy:** Bez parametrů.

**Výstup:** `None`.

**Postup:** Nic nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Endpoint obnovy hesla.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-71090486d9ae72da"></a>
### `_request`

**ID:** `SYMBOL-71090486d9ae72da` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:79–80`

```python
def _request():
```

**Účel:** Náhradní požadavek HTTP s adresou klienta a prázdnými hlavičkami.

**Vstupy:** Bez parametrů.

**Výstup:** Objekt `SimpleNamespace` s atributy `client.host` a `headers`.

**Postup:** Vrátí pevný objekt s adresou zpětné smyčky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy e-mailu obnovy hesla.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-30c7ece2e6e03f1d"></a>
### `test_r2_7_bez_smtp_neni_email_sent_2026_10_29`

**ID:** `SYMBOL-30c7ece2e6e03f1d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:83–93`

```python
def test_r2_7_bez_smtp_neni_email_sent_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že bez SMTP se událost `password_reset.email_sent` nezapíše.

**Vstupy:** `monkeypatch`; náhradní uživatel s vymyšleným e-mailem.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `smtp_nastaveno` nahradí anonymní funkcí, která vrátí `False`. Zavolá `request_reset` s `_FakeDb` a zachytí logy (`structlog.testing.capture_logs`). Mezi událostmi je `password_reset.smtp_not_configured` a není `password_reset.email_sent`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-ad1b3cdbd36d54df"></a>
### `test_r2_7_s_smtp_email_sent_2026_10_29`

**ID:** `SYMBOL-ad1b3cdbd36d54df` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:96–111`

```python
def test_r2_7_s_smtp_email_sent_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že s SMTP se e-mail odešle a událost `password_reset.email_sent` se zapíše.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `smtp_nastaveno` nahradí anonymní funkcí, která vrátí `True`, a odeslání vnořenou funkcí `_send`, která zaznamená adresáta. Po `request_reset` je zaznamenán jeden adresát a v logu je `password_reset.email_sent`.

**Vedlejší účinky:** Žádné; nic se neodesílá.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-c9406fbe83c04317"></a>
### `test_r2_7_send_vraci_bool_2026_10_29`

**ID:** `SYMBOL-c9406fbe83c04317` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:114–118`

```python
def test_r2_7_send_vraci_bool_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že `_send_reset_email` vrací logickou hodnotu.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `smtp_nastaveno` nahradí anonymní funkcí, která vrátí `False`; `_send_reset_email` musí vrátit `False`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-3823ab91c04356d3"></a>
### `test_r2_6_bez_emailu_ocisteny_obsah_v_logu_2026_10_29`

**ID:** `SYMBOL-3823ab91c04356d3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:123–142`

```python
def test_r2_6_bez_emailu_ocisteny_obsah_v_logu_2026_10_29():
```

**Účel:** Hlídá, že bez e-mailu pro pády se do logu zapíše očištěné hlášení a zpráva klientovi nelže.

**Vstupy:** Bez parametrů; vymyšlené hlášení s e-mailem, tokenem, dlouhým zásobníkem a volným textem.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `_zaloguj_ocistene` a najde událost `crash_report.logged_without_email`. Chyba v ní nemá e-mail ani token, ale má typ chyby; zásobník je zkrácený na nejvýš `LOG_MAX_STACK` a zachová místo v souboru; pole `device` a `extra` chybí. Zpráva `ZPRAVA_BEZ_EMAILU` neříká „only logged“ a zmiňuje log serveru.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ac80edf16d3d09ee"></a>
### `test_r2_8_integrity_error_bez_emailu_a_hashe_2026_10_29`

**ID:** `SYMBOL-ac80edf16d3d09ee` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:147–170`

```python
def test_r2_8_integrity_error_bez_emailu_a_hashe_2026_10_29():
```

**Účel:** Hlídá, že popis neošetřené chyby `IntegrityError` pro log nenese e-mail ani otisk hesla.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uvnitř definuje vnořenou třídu `_Asyncpg` s atributem `constraint_name`, nastaví ji jako příčinu původní chyby a sestaví `IntegrityError` s vymyšleným e-mailem a otiskem hesla v parametrech. `main._popis_neosetrene_chyby` vrátí pole bez e-mailu a otisku, s typem `IntegrityError`, jménem omezení a bez `exc_info`. Pro `ValueError` vrátí text chyby, typ a `exc_info` `True`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9adf5e68c008a1b6"></a>
### `test_r2_8_engine_skryva_parametry_2026_10_29`

**ID:** `SYMBOL-9adf5e68c008a1b6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:173–175`

```python
def test_r2_8_engine_skryva_parametry_2026_10_29():
```

**Účel:** Hlídá, že engine databáze skrývá parametry dotazů v chybách.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `database.py` musí obsahovat `hide_parameters=True`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8d1fa079acc132ae"></a>
### `test_z7_4_study_bez_kodu_vlastni_veta_2026_10_29`

**ID:** `SYMBOL-8d1fa079acc132ae` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:180–204`

```python
def test_z7_4_study_bez_kodu_vlastni_veta_2026_10_29():
```

**Účel:** Hlídá, že registrace ve studijním režimu bez kódu vrátí 403 s vlastní větou, ne „Neplatný kód“.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uvnitř definuje vnořené třídy `_Audit` (`__init__` založí seznam akcí, `create` zapíše akci) a `_Db` (`commit` nic nedělá). Sestaví `AuthService` přes `__new__` s těmito náhradami a zavolá `register_study` s kódem z mezer. Očekává `HTTPException` 403 se zprávou `ZPRAVA_BEZ_KODU`, která neobsahuje „Neplatný“, a jedinou auditní akci `auth.register_study_missing_invite`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-3277cd9503d68a8a"></a>
### `sqlite_db`

**ID:** `SYMBOL-3277cd9503d68a8a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:210–224`

```python
async def sqlite_db():
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixtura session nad SQLite v paměti jen s tabulkou pozvánek domácnosti.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture` (asynchronní generátor; `asyncio_mode = auto`).

**Výstup:** Asynchronní session SQLAlchemy.

**Postup:** Vytvoří engine `sqlite+aiosqlite` v paměti, založí tabulku `HouseholdInvite` a vrátí session; po testu ji zavře a engine uvolní.

**Vedlejší účinky:** Databáze v paměti procesu.

**Chyby a meze:** Potřebuje balíček `aiosqlite`.

**Volající a návaznosti:** `test_r2_5_smazani_clena_a_spravce_pozvanky_2026_10_29`.

**Čas a životní cyklus:** Asynchronní fixtura na jeden test.

<a id="symbol-b4c91769fad38178"></a>
### `test_r2_5_smazani_clena_a_spravce_pozvanky_2026_10_29`

**ID:** `SYMBOL-b4c91769fad38178` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:227–260`

```python
async def test_r2_5_smazani_clena_a_spravce_pozvanky_2026_10_29(sqlite_db):
```

**Účel:** Hlídá anonymizaci pozvánek domácnosti po výmazu účtu.

**Vstupy:** `sqlite_db`; čtyři vymyšlené pozvánky.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uloží pozvánku použitou mazaným účtem, aktivní pozvánku, kterou účet vydal, cizí pozvánku a pozvánku, kterou účet zrušil. `anonymizuj_po_vymazu_uctu` vrátí po jedné u každé ze čtyř kategorií. Žádný řádek se nesmaže; použitá ztratí odkaz na člena a poznámku, ale zůstane použitá; vydaná ztratí vydavatele a poznámku a je zrušená; cizí zůstane beze změny; u zrušené zmizí, kdo ji zrušil.

**Vedlejší účinky:** Zápis do SQLite v paměti.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-b8a2bdd516319fb5"></a>
### `test_r2_5_hard_delete_vola_anonymizaci_a_darovani_rozhodnuto_2026_10_29`

**ID:** `SYMBOL-b8a2bdd516319fb5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:263–270`

```python
def test_r2_5_hard_delete_vola_anonymizaci_a_darovani_rozhodnuto_2026_10_29():
```

**Účel:** Hlídá pořadí anonymizace pozvánek při tvrdém výmazu účtu a rozhodnutí darování pro pozvánky.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve zdroji `services/data_subject_service.py` stojí volání `anonymizuj_po_vymazu_uctu` před smazáním řádku `users` (komentář: ve stejné transakci). V `services.donation.kategorie.ROZHODNUTO` má `household_invites` hodnotu `nikdy`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kontrola pořadí je textová. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2bff650de050d1f0"></a>
### `test_vychozi_hodnoty_bez_udaju_majitele_2026_10_29`

**ID:** `SYMBOL-2bff650de050d1f0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:275–285`

```python
def test_vychozi_hodnoty_bez_udaju_majitele_2026_10_29():
```

**Účel:** Hlídá prázdné výchozí hodnoty polí konfigurace, která dřív nesla údaje majitele.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V `Settings.model_fields` mají `patient_ops_service_accounts`, `privacy_review_confirmed_on`, `privacy_review_confirmed_ref` a `first_admin_email` prázdný řetězec, `status_user_id` a `model_shadow_user_id` `None` a `privacy_review_confirmed_for` nulu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-65aa2156637070ce"></a>
### `test_vv_s3_prazdne_env_je_nenastaveno_2026_10_29`

**ID:** `SYMBOL-65aa2156637070ce` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:289–295`

```python
def test_vv_s3_prazdne_env_je_nenastaveno_2026_10_29(monkeypatch, hodnota, cekam):
```

**Dekorátory:** `@pytest.mark.parametrize('hodnota,cekam', [4 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že prázdná proměnná prostředí účtu znamená „nenastaveno“.

**Vstupy:** `monkeypatch`; parametrizace `hodnota,cekam` (čtyři případy): prázdný text, mezery a dvě čísla.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `STATUS_USER_ID` a `MODEL_SHADOW_USER_ID` a sestaví `Settings(_env_file=None)`; obě pole mají očekávanou hodnotu (`None`, nebo číslo).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e503b87460f71532"></a>
### `test_vv_s3_shadow_bez_uctu_nic_nedela_2026_10_29`

**ID:** `SYMBOL-e503b87460f71532` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:298–308`

```python
def test_vv_s3_shadow_bez_uctu_nic_nedela_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že stín modelu bez nastaveného účtu nic nedělá.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S `model_shadow_user_id` `None` vrátí `shadow_user_id()` `None` a `run_shadow_cycle` i `run_actual_fill` nulu. S nastaveným účtem vrátí jeho číslo. Služba nesmí mít konstantu `SHADOW_USER_ID`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-212e017cf29e068c"></a>
### `test_vv_s3_tik_bez_uctu_rekne_proc_jednou_2026_10_29`

**ID:** `SYMBOL-212e017cf29e068c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:311–322`

```python
def test_vv_s3_tik_bez_uctu_rekne_proc_jednou_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že úloha stínu modelu bez účtu jednou zaloguje důvod a nic nespustí.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapne stín, vyprázdní účet a vynuluje příznak `_hlaseno_bez_uctu`. Dva běhy `_run_once` vrátí nulu a v logu je právě jedna událost `model_shadow.skipped` s důvodem `shadow_user_not_configured`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-406997727b0854ef"></a>
### `test_vv_s3_nikde_natvrdo_uzivatel_1_2026_10_29`

**ID:** `SYMBOL-406997727b0854ef` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:325–330`

```python
def test_vv_s3_nikde_natvrdo_uzivatel_1_2026_10_29():
```

**Účel:** Hlídá, že čtyři moduly stínu modelu a dohledu nemají účet stínu napevno.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroje `tasks/model_shadow_sync.py`, `services/model_shadow_service.py`, `routers/model_shadow.py` a `services/admin_dashboard_service.py` nesmí obsahovat přiřazení ani porovnání s `SHADOW_USER_ID`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4bc1e69f51959aa2"></a>
### `test_env_example_zna_nove_promenne_2026_10_29`

**ID:** `SYMBOL-4bc1e69f51959aa2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:333–340`

```python
def test_env_example_zna_nove_promenne_2026_10_29():
```

**Účel:** Hlídá, že `.env.example` zná nové proměnné účtů a prvního správce a nemá údaje majitele.

**Vstupy:** Bez parametrů; otisky z `tests/_otisky_majitele.py`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor má zakomentované řádky `MODEL_SHADOW_USER_ID`, `STATUS_USER_ID`, `FIRST_ADMIN_EMAIL`, `PATIENT_OPS_SERVICE_ACCOUNTS` a `PRIVACY_REVIEW_CONFIRMED_FOR`. Funkce `najdi` nesmí najít otisk adresy v místní síti majitele a soubor nesmí obsahovat jednu starší vzorovou adresu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-fad3aedce3695a9b"></a>
### `_AuditSpy`

**ID:** `SYMBOL-fad3aedce3695a9b` · **Druh:** třída · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:345–350`

```python
class _AuditSpy:
```

**Účel:** Náhradní repozitář auditu, který zaznamenává akce.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt se seznamem `akce` a metodou `create`.

**Postup:** Viz metody.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_sluzba_prazdny_server`.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-d09240252bfff1d9"></a>
### `_AuditSpy.__init__`

**ID:** `SYMBOL-d09240252bfff1d9` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:346–347`

```python
def __init__(self):
```

**Účel:** Konstruktor náhradního auditu.

**Vstupy:** Bez parametrů.

**Výstup:** Instance s prázdným seznamem `akce`.

**Postup:** Nastaví seznam.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_sluzba_prazdny_server`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-f5f638131cffb615"></a>
### `_AuditSpy.create`

**ID:** `SYMBOL-f5f638131cffb615` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:349–350`

```python
async def create(self, **kw):
```

**Účel:** Zaznamená auditní akci.

**Vstupy:** Klíčové argumenty; použije `action`.

**Výstup:** `None`.

**Postup:** Připojí `kw["action"]` do `akce`.

**Vedlejší účinky:** Změna seznamu.

**Chyby a meze:** Bez `action` vyvolá `KeyError`.

**Volající a návaznosti:** `AuthService` v testu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-9922c5f5cc3da514"></a>
### `_sluzba_prazdny_server`

**ID:** `SYMBOL-9922c5f5cc3da514` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:353–384`

```python
def _sluzba_prazdny_server(monkeypatch):
```

**Účel:** Sestaví `AuthService` pro registraci prvního správce na prázdném serveru bez databáze.

**Vstupy:** `monkeypatch`.

**Výstup:** Trojice: služba, seznam založených účtů a instalační kód.

**Postup:** `server_je_prazdny_pod_zamkem` nahradí vnořenou funkcí `_prazdny`, která vrátí `True`. Službu sestaví přes `__new__` s vnořenou třídou `_Db` (metoda `commit` počítá potvrzení) a `_AuditSpy`. `_zaloz_ucet` nahradí vnořenou funkcí `_zaloz`, která zaznamená e-mail a argumenty. Vytvoří instalační kód `setup_token_service.vytvor()`; komentář: první správce se zakládá jen s instalačním kódem z logu a testy e-mailu ho posílají v `invite_code`.

**Vedlejší účinky:** Instalační kód v paměti služby; změny se po testu vrátí přes `monkeypatch`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy prvního správce.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-c097317b06d2bfbf"></a>
### `test_r2_3_jiny_email_na_prazdnem_serveru_403_2026_10_29`

**ID:** `SYMBOL-c097317b06d2bfbf` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:387–403`

```python
def test_r2_3_jiny_email_na_prazdnem_serveru_403_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že s nastaveným `FIRST_ADMIN_EMAIL` jiný e-mail prvním správcem nebude.

**Vstupy:** `monkeypatch`; vymyšlené e-maily.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `register_first_admin` s jiným e-mailem a platným kódem vyvolá `HTTPException` 403 se zprávou `ZPRAVA_PRVNI_SPRAVCE_JINY_EMAIL`, která vyhrazený e-mail neprozradí. Žádný účet se nezaloží a audit zapíše `auth.register_first_admin_rejected`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-d16c1e5081f0e91d"></a>
### `test_r2_3_vyhrazeny_email_zalozi_spravce_2026_10_29`

**ID:** `SYMBOL-d16c1e5081f0e91d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:406–414`

```python
def test_r2_3_vyhrazeny_email_zalozi_spravce_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že vyhrazený e-mail založí správce i s jinou velikostí písmen a mezerami.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `register_first_admin` vrátí `True` a účet se založí s `is_admin` `True`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-4d850215888b1665"></a>
### `test_r2_3_bez_nastaveni_dosavadni_chovani_2026_10_29`

**ID:** `SYMBOL-4d850215888b1665` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:417–424`

```python
def test_r2_3_bez_nastaveni_dosavadni_chovani_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že bez `FIRST_ADMIN_EMAIL` se první správce zakládá jako dřív.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `register_first_admin` s libovolným e-mailem a platným kódem vrátí `True`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-5f7ea167327af570"></a>
### `test_r2_3_start_varuje_bez_ochrany_2026_10_29`

**ID:** `SYMBOL-5f7ea167327af570` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:427–439`

```python
def test_r2_3_start_varuje_bez_ochrany_2026_10_29(monkeypatch):
```

**Účel:** Hlídá varování při startu, když první správce nemá žádnou ochranu.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez hesla správce a bez `FIRST_ADMIN_EMAIL` zapíše `seed._seed` událost `seed.first_admin_unprotected`; s nastaveným e-mailem ne.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-61cf6ba681604ee2"></a>
### `test_r2_2_pozvany_zacina_neovereny_2026_10_29`

**ID:** `SYMBOL-61cf6ba681604ee2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:444–448`

```python
def test_r2_2_pozvany_zacina_neovereny_2026_10_29():
```

**Účel:** Hlídá, že účet z pozvánky domácnosti začíná s neověřeným e-mailem a dostane ověření.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `services/auth_service.py` zakládá účet z pozvánky s `email_verified=False` (ne `True`) a volá `naplanuj_overeni(user.id, user.email)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1279ddb06656c9a6"></a>
### `test_r2_2_token_overeni_neni_prihlaseni_2026_10_29`

**ID:** `SYMBOL-1279ddb06656c9a6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:451–468`

```python
def test_r2_2_token_overeni_neni_prihlaseni_2026_10_29():
```

**Účel:** Hlídá ověřovací token e-mailu: platí jen pro daný účet a e-mail, prochází a nefunguje jako přihlášení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Token z `vytvor_token` platí pro týž účet a e-mail bez ohledu na velikost písmen, neplatí pro jiný e-mail ani účet a token s časem nula je prošlý. `rozeber_token` odmítne nesmyslný text. `get_current_user_from_token` s ověřovacím tokenem vyvolá 401, protože nejde o JWT.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-3eea571bbb5d6272"></a>
### `test_r2_2_bez_smtp_rekne_proc_2026_10_29`

**ID:** `SYMBOL-3eea571bbb5d6272` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:471–479`

```python
def test_r2_2_bez_smtp_rekne_proc_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že bez SMTP služba ověření e-mailu vrátí důvod a zaloguje ho bez e-mailu.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `smtp_nastaveno` nahradí anonymní funkcí, která vrátí `False`. `posli_overeni` vrátí `DUVOD_SMTP` a v logu je událost `auth.email_verification_not_sent` s tímto důvodem a bez pole `email`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-f8698467fc45c382"></a>
### `test_r2_2_overeni_nic_neblokuje_2026_10_29`

**ID:** `SYMBOL-f8698467fc45c382` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:482–488`

```python
def test_r2_2_overeni_nic_neblokuje_2026_10_29():
```

**Účel:** Hlídá, že přihlášení ani přístup k datům na ověření e-mailu nečekají.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve zdrojích `services/auth_service.py`, `routers/auth.py` a `utils/consent_gate.py` po vynechání jednoho povoleného bloku (nastavení ověření) nesmí být podmínka `if not user.email_verified`. Docstring: alarmy jsou v telefonu; pojistka proti tiché blokaci.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0634f89c55cc1a2d"></a>
### `test_stitek_iob_bez_jmena_osoby_2026_10_29`

**ID:** `SYMBOL-0634f89c55cc1a2d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_be_sdileni_2026_10_29.py:493–504`

```python
def test_stitek_iob_bez_jmena_osoby_2026_10_29():
```

**Účel:** Hlídá, že štítek schválení šablony parametrů IOB nenese jméno osoby (DK11: jen popis, bez hodnocení).

**Vstupy:** Bez parametrů; otisky z `tests/_otisky_majitele.py`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Funkce `najdi` nesmí v `SABLONA_V1_SCHVALIL` najít otisk jména ani příjmení majitele a štítek začíná „provozovatel instance“. `SABLONA_V1` se musí rovnat pevnému slovníku šesti typů inzulinu s hodnotami `dia` a `peak` (hodnoty se zde neuvádějí).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_run3_db_zkusebna_2026_10_29.py`

Soubor má 164 řádků (SHA-256 obsahu v LF `90fca48e6991e5e0b8a3e8fde086f15be166d3e1b71ef48fee98686e560e155c`). Přidal ho commit `b4d21da06` (29. 10. 2026), později ho upravily commity `44fe16bcd` (30. 10. 2026), `f1f3820c6` (4. 11. 2026) a `f4b4c2a2f` (5. 11. 2026). Ověřuje tytéž opravy z 29. 10. 2026 přes celou cestu API s PostgreSQL společného conftestu (docstring: lokálně bez databáze nepoběží): ověření e-mailu pozvaného člena, `FIRST_ADMIN_EMAIL`, vynulování pozvánky po výmazu člena, větu studijní registrace bez kódu a důvod stavového endpointu posledního jídla bez účtu. Konstanta modulu: `_PW` (testovací heslo, zde se neuvádí). Definic: 11, z toho 5 testů; testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-4ed9619eea1256c9"></a>
### `_rezim`

**ID:** `SYMBOL-4ed9619eea1256c9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:28–36`

```python
def _rezim(monkeypatch):
```

**Dekorátory:** `@pytest.fixture(autouse=True)`

**Účel:** Fixtura výchozího režimu registrace pro testy modulu.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture(autouse=True)`.

**Výstup:** Generátor bez hodnoty.

**Postup:** Vypne veřejnou registraci a studijní režim, vyprázdní `first_admin_email` a před testem i po něm vyprázdní paměť omezovače.

**Vedlejší účinky:** Změna konfigurace a paměti omezovače po dobu testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest automaticky u každého testu modulu.

**Čas a životní cyklus:** Kolem každého testu.

<a id="symbol-5966e1e9fc47a054"></a>
### `_email`

**ID:** `SYMBOL-5966e1e9fc47a054` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:39–40`

```python
def _email() -> str:
```

**Účel:** Vytvoří jedinečný testovací e-mail.

**Vstupy:** Bez parametrů.

**Výstup:** Řetězec s náhodnou částí z `uuid4`.

**Postup:** Složí předponu, deset znaků z `uuid4` a testovací doménu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-c99db1a9ded44034"></a>
### `spravce`

**ID:** `SYMBOL-c99db1a9ded44034` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:44–49`

```python
async def spravce(db) -> User:
```

**Dekorátory:** `@pytest_asyncio.fixture`

**Účel:** Fixtura účtu správce s jedinečným e-mailem.

**Vstupy:** `db`. Dekorátor `@pytest_asyncio.fixture`.

**Výstup:** Objekt `User` s `is_admin` `True`.

**Postup:** Založí aktivní účet s testovacím heslem `_PW` a provede `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`).

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Asynchronní fixtura na jeden test.

<a id="symbol-10d380685d5c60c5"></a>
### `prazdny_server`

**ID:** `SYMBOL-10d380685d5c60c5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:53–66`

```python
async def prazdny_server(db, monkeypatch):
```

**Dekorátory:** `@pytest_asyncio.fixture`

**Účel:** Fixtura prázdného serveru (vzor jako v testu domácnosti) s instalačním kódem.

**Vstupy:** `db`, `monkeypatch`. Dekorátor `@pytest_asyncio.fixture`.

**Výstup:** Instalační kód prvního správce.

**Postup:** Zapamatuje si ID existujících účtů a `_nejaky_uzivatel` nahradí vnořenou funkcí `_nejaky_novy`, která počítá jen účty vzniklé v testu. Vytvoří instalační kód a po testu zavolá `zanikni()`.

**Vedlejší účinky:** Změna služby pozvánek po dobu testu.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`).

**Volající a návaznosti:** `test_r2_3_first_admin_email_jiny_odmitnut_2026_10_29`.

**Čas a životní cyklus:** Asynchronní fixtura na jeden test.

<a id="symbol-d4ff83f0f2db3a4f"></a>
### `_registruj`

**ID:** `SYMBOL-d4ff83f0f2db3a4f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:69–73`

```python
async def _registruj(client, email, code=None):
```

**Účel:** Pošle požadavek na registraci.

**Vstupy:** `client`, `email`, nepovinný `code`.

**Výstup:** Odpověď testovací aplikace.

**Postup:** Tělo s e-mailem a testovacím heslem, s kódem i `invite_code`; `POST /api/v1/auth/register`.

**Vedlejší účinky:** Požadavek na testovací aplikaci.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-78ba796e4a446154"></a>
### `_uzivatel`

**ID:** `SYMBOL-78ba796e4a446154` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:76–77`

```python
async def _uzivatel(db, email):
```

**Účel:** Najde účet podle e-mailu.

**Vstupy:** `db`, `email`.

**Výstup:** Objekt `User`, nebo `None`.

**Postup:** Dotaz `select(User)` s podmínkou na e-mail.

**Vedlejší účinky:** Čtení testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-1d9a5ae63f4bc9fc"></a>
### `test_r2_2_pozvany_neovereny_a_odkaz_overi_2026_10_29`

**ID:** `SYMBOL-1d9a5ae63f4bc9fc` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:81–108`

```python
async def test_r2_2_pozvany_neovereny_a_odkaz_overi_2026_10_29(client, db, spravce):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že pozvaný člen začíná s neověřeným e-mailem, smí se přihlásit a odkaz z e-mailu ho ověří až potvrzením.

**Vstupy:** `client`, `db`, `spravce`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Registrace s pozvánkou vrátí 202 a účet má `email_verified` `False`. Přihlášení vrátí 200 a `GET /api/v1/auth/me` ukáže neověřený e-mail. `GET /api/v1/auth/verify-email` s nesmyslným tokenem vrátí 400, s platným 200, ale e-mail neověří (komentář: GET jen ukáže tlačítko). Až `POST` s platným tokenem vrátí 200 a e-mail ověří.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-840784c0c736bceb"></a>
### `test_r2_3_first_admin_email_jiny_odmitnut_2026_10_29`

**ID:** `SYMBOL-840784c0c736bceb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:112–124`

```python
async def test_r2_3_first_admin_email_jiny_odmitnut_2026_10_29(client, db, prazdny_server, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá `FIRST_ADMIN_EMAIL` přes celou cestu registrace.

**Vstupy:** `client`, `db`, `prazdny_server`, `monkeypatch`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví vyhrazený e-mail velkými písmeny. Registrace cizího e-mailu se správným kódem vrátí 403, odpověď vyhrazený e-mail neprozradí a účet nevznikne. Registrace vyhrazeného e-mailu vrátí 202 a účet je správce s `created_via` `first_admin`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-bc87a8b437435849"></a>
### `test_r2_5_smazani_clena_vynuluje_pozvanku_2026_10_29`

**ID:** `SYMBOL-bc87a8b437435849` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:128–145`

```python
async def test_r2_5_smazani_clena_vynuluje_pozvanku_2026_10_29(client, db, spravce):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že tvrdý výmaz člena vynuluje odkaz a poznámku v pozvánce, pozvánka zůstane použitá a neoživne.

**Vstupy:** `client`, `db`, `spravce`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Člen se zaregistruje s pozvánkou a pozvánka na něj ukazuje. Po `DataSubjectService.hard_delete` nemá pozvánka `used_by_user_id` ani poznámku, `used_at` zůstane a stav je `STAV_POUZITA`. Nová registrace s týmž kódem vrátí 403 a řádek pozvánky dál existuje.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-58c8013d11d3149f"></a>
### `test_z7_4_study_bez_kodu_vlastni_veta_2026_10_29`

**ID:** `SYMBOL-58c8013d11d3149f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:149–155`

```python
async def test_z7_4_study_bez_kodu_vlastni_veta_2026_10_29(client, db, spravce, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá vlastní větu při registraci ve studijním režimu bez kódu přes celou cestu.

**Vstupy:** `client`, `db`, `spravce`, `monkeypatch`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapne `study_mode`; registrace bez kódu vrátí 403 s textem `ZPRAVA_BEZ_KODU` a bez věty o neplatném nebo použitém kódu.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-e0f6a64b63d5f6e8"></a>
### `test_vv_s3_last_meal_bez_uctu_rekne_proc_2026_10_29`

**ID:** `SYMBOL-e0f6a64b63d5f6e8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_db_zkusebna_2026_10_29.py:159–164`

```python
async def test_vv_s3_last_meal_bez_uctu_rekne_proc_2026_10_29(client, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že stavový endpoint posledního jídla bez nastaveného účtu vrátí důvod.

**Vstupy:** `client`, `monkeypatch`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví zkušební klíč stavového API a vyprázdní `status_user_id`. `GET /api/v1/status/last-meal` s klíčem v hlavičce vrátí 200 s `last_meal` `None` a důvodem `status_user_not_configured`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

## Soubor `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py`

Soubor má 451 řádků (SHA-256 obsahu v LF `bb2a7d547d31135d4c9e8d132eb543551812544473bd0cd1818bbdb5db9cb003`). Přidal ho commit `9c177df01` (3. 11. 2026). Hlídá sedm rozhodnutí majitele z 3. 11. 2026 v backendu: průměrnou denní dávku jen z 14 uzavřených místních dnů, glykémii před jídlem bez smazaného ručního měření, spánek, Oura a kroky v reportu jen za uzavřené dny, šedý box s nulou dní, kvalitu dat reportu do včerejška s mobilem beze změny, nejvýš dva pokusy navíc na meškající hodnotu Dexcom Share a dávku s prázdným podtypem mimo rekonstrukci IOB v čtečce Modelu B. Testy dávek, IOB, glykémie a Dexcomu stránka podle DK11 jen popisuje. Pět testů má značku `db` a potřebuje PostgreSQL. Modul přebírá `FakeDb` a `FakeResult` z `test_bolus_golden`; konstanty `BACKEND_ROOT`, `PRAHA`, `UTC` a `_OKAMZIKY_TDD` (devět okamžiků pro TDD). Definic: 26, z toho 20 testů; testy celkem: 28 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-ac95ee346e0b81c1"></a>
### `_ZmrazenyCas`

**ID:** `SYMBOL-ac95ee346e0b81c1` · **Druh:** třída · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:35–40`

```python
class _ZmrazenyCas(datetime):
```

**Účel:** Podtřída `datetime` se zmrazeným okamžikem pro kalkulačku dávek.

**Vstupy:** Atribut třídy `okamzik` (výchozí 3. 11. 2026 v poledne UTC).

**Výstup:** Třída s přepsanou metodou `now`.

**Postup:** Viz `now`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Fixtura `zmrazit`.

**Čas a životní cyklus:** Platí, dokud ji `monkeypatch` drží v modulu kalkulačky.

<a id="symbol-888474dce7eb41ae"></a>
### `_ZmrazenyCas.now`

**ID:** `SYMBOL-888474dce7eb41ae` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:39–40`

```python
def now(cls, tz=None):  # noqa: D102
```

**Dekorátory:** `@classmethod`

**Účel:** Vrátí zmrazený okamžik.

**Vstupy:** `tz`: nepovinné časové pásmo. Dekorátor `@classmethod`.

**Výstup:** Okamžik převedený do pásma, nebo bez pásma.

**Postup:** S pásmem vrátí `okamzik.astimezone(tz)`, bez něj okamžik bez informace o pásmu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Kalkulačka dávek přes `datetime.now`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-63c5f2486f4acd01"></a>
### `zmrazit`

**ID:** `SYMBOL-63c5f2486f4acd01` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:44–48`

```python
def zmrazit(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixtura, která vrátí funkci pro zmrazení času kalkulačky dávek.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture`.

**Výstup:** Vnořená funkce `_nastav(okamzik)`.

**Postup:** `_nastav` uloží okamžik do `_ZmrazenyCas` a nahradí `datetime` v modulu `services.bolus_calculator_service`.

**Vedlejší účinky:** Změna modulu kalkulačky po dobu testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy TDD.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-af67541def122152"></a>
### `_davky_40_u_denne`

**ID:** `SYMBOL-af67541def122152` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:55–67`

```python
def _davky_40_u_denne(do: datetime, dni_zpet: int = 20):
```

**Účel:** Sestaví syntetické dávky se stejným denním součtem ve čtyřech časech pražského dne (DK11: jen popis, bez hodnocení).

**Vstupy:** `do`: horní mez času; `dni_zpet`: počet dní zpět (výchozí 20).

**Výstup:** Seznam objektů `SimpleNamespace` s typem, množstvím a časem dávky.

**Postup:** Pro každý den od `dni_zpet` po dnešek vytvoří dávky ve čtyřech pevných hodinách pražského času, jen pokud nejsou pozdější než `do`; rozjetý dnešek tak má součet menší.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy TDD.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-0d7f00e7d221d239"></a>
### `test_tdd_cele_dny_2026_11_03`

**ID:** `SYMBOL-0d7f00e7d221d239` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:86–93`

```python
async def test_tdd_cele_dny_2026_11_03(zmrazit, okamzik):
```

**Dekorátory:** `@pytest.mark.parametrize('okamzik', [9 případů], ids=lambda o: o.isoformat())` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že průměrná denní dávka (TDD) se počítá jen z 14 uzavřených místních dnů v kteroukoli hodinu i přes přechod času (DK11: jen popis, bez hodnocení).

**Vstupy:** `zmrazit`; parametrizace `okamzik` z konstanty `_OKAMZIKY_TDD` (devět případů: pět hodin 3. 11. 2026 a dny kolem jarního a podzimního přechodu času 2026), `ids` z anonymní funkce, která okamžik převede na text ISO.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zmrazí čas, náhradní session `FakeDb` z modulu `test_bolus_golden` vrátí syntetické dávky a `_get_tdd_stats` musí vrátit stejný průměr ze 14 dnů. Session musí být spotřebovaná jedním dotazem. Docstring popisuje dřívější okno „teď minus 14 × 24 h“, které bralo rozjetý dnešek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-4c95e35128faf3a2"></a>
### `test_tdd_cele_dny_dny_bez_davek_mimo_jmenovatel_2026_11_03`

**ID:** `SYMBOL-4c95e35128faf3a2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:96–103`

```python
async def test_tdd_cele_dny_dny_bez_davek_mimo_jmenovatel_2026_11_03(zmrazit):
```

**Účel:** Hlídá, že dny bez dávek zůstávají mimo jmenovatel průměru (DK11: jen popis, bez hodnocení).

**Vstupy:** `zmrazit`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Se třemi uzavřenými dny dávek a dnešní dávkou vrátí `_get_tdd_stats` průměr ze tří dnů; dnešní dávka se nepočítá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-49a50c511951537e"></a>
### `test_uzavrene_dny_hranice_2026_11_03`

**ID:** `SYMBOL-49a50c511951537e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:106–113`

```python
def test_uzavrene_dny_hranice_2026_11_03():
```

**Účel:** Hlídá hranice výběru uzavřených dnů.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Funkce `uzavrene_dny` z `utils.insulin_types` vybere ze 17 dní přesně 14 dnů před dneškem; dnešek ani patnáctý den zpět ve výsledku nejsou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e14a681ac2f728fd"></a>
### `test_tdd_cele_dny_skutecna_db_2026_11_03`

**ID:** `SYMBOL-e14a681ac2f728fd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:117–131`

```python
async def test_tdd_cele_dny_skutecna_db_2026_11_03(db, test_user, zmrazit):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá výpočet TDD z uzavřených dnů přes skutečný dotaz SQL a pásmo pacienta (DK11: jen popis, bez hodnocení).

**Vstupy:** `db`, `test_user`, `zmrazit`. Značka `@pytest.mark.db`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uloží profil s pražským pásmem a syntetické dávky `InsulinDose`; `_get_tdd_stats` vrátí stejný průměr ze 14 dnů jako bez databáze.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL, bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-4c2acabebb154181"></a>
### `test_cgm_before_ignoruje_smazane_rucni_mereni_2026_11_03`

**ID:** `SYMBOL-4c2acabebb154181` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:139–167`

```python
async def test_cgm_before_ignoruje_smazane_rucni_mereni_2026_11_03(db, test_user, test_meal):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že glykémie před jídlem v protokolu jídla se nebere ze smazaného ručního měření (DK11: jen popis, bez hodnocení).

**Vstupy:** `db`, `test_user`, `test_meal`. Značka `@pytest.mark.db`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uloží smazané ruční měření přesně v čase jídla a platný bod CGM o pět minut později, k tomu jídlo. Po `build_protocol` musí mít protokol `cgm_before` z platného bodu.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL, bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-a33a7b85e79d26f6"></a>
### `test_cgm_before_dotaz_ma_filtr_is_deleted_2026_11_03`

**ID:** `SYMBOL-a33a7b85e79d26f6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:170–174`

```python
def test_cgm_before_dotaz_ma_filtr_is_deleted_2026_11_03():
```

**Účel:** Hlídá filtr smazaných měření v dotazu glykémie před jídlem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve zdroji `services/meal_protocol_service.py` vyřízne blok od komentáře o CGM před jídlem po přiřazení `cgm_before`; blok musí obsahovat `GlucoseReading.is_deleted.is_(False)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-540213376627d357"></a>
### `test_kroky_x_glykemie_horni_mez_vcera_2026_11_03`

**ID:** `SYMBOL-540213376627d357` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:181–198`

```python
async def test_kroky_x_glykemie_horni_mez_vcera_2026_11_03(monkeypatch):
```

**Účel:** Hlídá, že korelace kroků a glykémie v reportu končí včerejškem.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uvnitř definuje vnořenou výjimku `_Stop` a vnořenou funkci `_resolve`, která zaznamená meze a výjimku vyvolá; nahradí jí `resolve_daily`. `calculate_activity_cgm` skončí výjimkou `_Stop` a zaznamenaná horní mez je včerejší místní datum.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-4699f629d0fa4104"></a>
### `test_spanek_a_oura_volani_s_uzavrenymi_dny_2026_11_03`

**ID:** `SYMBOL-4699f629d0fa4104` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:201–207`

```python
def test_spanek_a_oura_volani_s_uzavrenymi_dny_2026_11_03():
```

**Účel:** Hlídá, že analýzy spánku a blok Oura v reportu mají horní mez včera.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `routers/export_report.py` volá `calc_sleep_cgm_corr` a `calc_sleep_phases` s mezí `_r2a_vcera` a nastavuje `_oura_to_date` na dnešek minus den, ne na dnešek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d60b0aa29fd716a4"></a>
### `test_report_n_analyz_spanku_a_kroku_jen_uzavrene_dny_2026_11_03`

**ID:** `SYMBOL-d60b0aa29fd716a4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:211–230`

```python
async def test_report_n_analyz_spanku_a_kroku_jen_uzavrene_dny_2026_11_03(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá v hotovém reportu, že počty analýz spánku a kroků nepřekročí 14 dní.

**Vstupy:** `db`, `test_user`. Značka `@pytest.mark.db`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykreslí český report pomocnými funkcemi modulu `test_r1_sanity_renderu_2026_10_06` nad daty až do teď a v textu najde počty analýz; aspoň jeden musí být a největší nesmí přesáhnout `_DNI`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL, bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-72a168bfc08227f4"></a>
### `test_posledni_jidlo_do_cile_nula_sede_2026_11_03`

**ID:** `SYMBOL-72a168bfc08227f4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:237–245`

```python
def test_posledni_jidlo_do_cile_nula_sede_2026_11_03():
```

**Účel:** Hlídá, že box „Poslední jídlo do vašeho cíle: 0 z N dní“ je šedý, ne zelený.

**Vstupy:** Bez parametrů; pomocné funkce `_render` a `_ew` modulu `test_r1_7_rady_drobnosti_2026_10_06`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykreslí report, kde jídlo je vždy po cíli, najde větu s nulou a obal `div` před ní. Obal nesmí mít zelené barvy a musí mít šedé pozadí s šedým levým okrajem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2889a44f25c2c2e0"></a>
### `test_posledni_jidlo_do_cile_vic_nez_nula_zelene_2026_11_03`

**ID:** `SYMBOL-2889a44f25c2c2e0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:248–255`

```python
def test_posledni_jidlo_do_cile_vic_nez_nula_zelene_2026_11_03():
```

**Účel:** Hlídá, že box s nenulovým počtem dní zůstává zelený.

**Vstupy:** Bez parametrů; tytéž pomocné funkce.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vykreslí report, kde jídlo je vždy do cíle; obal věty má zelené pozadí a zelený levý okraj.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b4d8268dd17cb12b"></a>
### `test_kvalita_jidel_report_uzavrene_dny_mobil_beze_zmeny_2026_11_03`

**ID:** `SYMBOL-b4d8268dd17cb12b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:263–297`

```python
async def test_kvalita_jidel_report_uzavrene_dny_mobil_beze_zmeny_2026_11_03(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že kvalita dat v reportu počítá jídla do včerejška a mobil zůstává beze změny.

**Vstupy:** `db`, `test_user`. Značka `@pytest.mark.db`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Naplní data funkcí `_seed_rich_dataset` (modul `test_report_builder_parity_l05`) s jedním jídlem v uzavřených dnech a přidá pět dnešních jídel. `build_report_data` za 14 dní: pole pro mobil (`has_meal_data`, `warnings`) počítají s dneškem a varování o málo jídlech nemají; pole reportu mají jedno jídlo v uzavřených dnech, varování o málo jídlech a nižší kompletnost. Ostatní varování reportu jsou ve stejném pořadí jako pro mobil.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL, bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-2f9708f8cad0275f"></a>
### `test_report_html_cte_report_pole_kvality_2026_11_03`

**ID:** `SYMBOL-2f9708f8cad0275f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:300–303`

```python
def test_report_html_cte_report_pole_kvality_2026_11_03():
```

**Účel:** Hlídá, že HTML report čte pole kvality určená reportu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `routers/report_html.py` obsahuje `data.quality.report_warnings` a `data.quality.report_completeness_pct`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a9135c259eb095f5"></a>
### `_simuluj_dexcom`

**ID:** `SYMBOL-a9135c259eb095f5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:310–324`

```python
def _simuluj_dexcom(zpozdeni_s: int):
```

**Účel:** Nasimuluje smyčku Dexcom Share, která čeká na opožděnou hodnotu (DK11: jen popis, bez hodnocení).

**Vstupy:** `zpozdeni_s`: o kolik sekund se další hodnota opozdí.

**Výstup:** Čtveřice: seznam spánků, čas konce, čas příchodu hodnoty a modul `tasks.dexcom_sync`.

**Postup:** Od zarovnaného tiku opakovaně volá `next_sleep_seconds` se stavem a posouvá čas o vrácený spánek, dokud nepřijde další hodnota.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy pokusů navíc.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-a1157a369f33cc95"></a>
### `test_dexcom_meska_10_min_nejvys_2_navic_2026_11_03`

**ID:** `SYMBOL-a1157a369f33cc95` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:327–336`

```python
def test_dexcom_meska_10_min_nejvys_2_navic_2026_11_03():
```

**Účel:** Hlídá, že na jednu meškající hodnotu Dexcom Share jsou nejvýš dva pokusy navíc (DK11: jen popis, bez hodnocení).

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Při zpoždění deset minut jsou první dva spánky `ALIGN_RETRY_SEC`, `ALIGN_MAX_EXTRA_POLLS` je 2 a další spánky jsou běžný `CHECK_INTERVAL_SEC`. Opožděná hodnota se nezahodí: přijde nejpozději dalším běžným tikem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d6fe2d268d4a05a9"></a>
### `test_dexcom_kratke_zpozdeni_porad_chyceno_minutovym_pokusem_2026_11_03`

**ID:** `SYMBOL-d6fe2d268d4a05a9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:339–343`

```python
def test_dexcom_kratke_zpozdeni_porad_chyceno_minutovym_pokusem_2026_11_03():
```

**Účel:** Hlídá, že krátce opožděnou hodnotu chytí druhý pokus navíc jako dřív.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Při zpoždění 110 sekund jsou spánky právě dva pokusy navíc a hodnota se zachytí do jednoho intervalu pokusu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-13e8fdb1976b3090"></a>
### `test_dexcom_nova_hodnota_nuluje_pocitadlo_2026_11_03`

**ID:** `SYMBOL-13e8fdb1976b3090` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:346–359`

```python
def test_dexcom_nova_hodnota_nuluje_pocitadlo_2026_11_03():
```

**Účel:** Hlídá, že nová hodnota vynuluje počítadlo pokusů navíc.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro starou hodnotu vrátí `next_sleep_seconds` dvakrát pokus navíc a potom běžný interval. Pro novou hodnotu vrátí znovu pokus navíc a klíč staré hodnoty ze stavu zmizí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-421c19aef2aaf967"></a>
### `test_dexcom_pocitadlo_per_uzivatel_2026_11_03`

**ID:** `SYMBOL-421c19aef2aaf967` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:362–372`

```python
def test_dexcom_pocitadlo_per_uzivatel_2026_11_03():
```

**Účel:** Hlídá, že počítadlo pokusů navíc je pro každého uživatele zvlášť.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po vyčerpání pokusů prvního uživatele má druhý se stejně starou hodnotou vlastní pokus; stav ukazuje dva pokusy prvního a jeden druhého.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-663eda1ca0dad32b"></a>
### `_export_model_b`

**ID:** `SYMBOL-663eda1ca0dad32b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:379–409`

```python
def _export_model_b(tmp_path, subtyp_d3: str):
```

**Účel:** Zapíše minimální osobní export Modelu B do dočasné složky a načte ho čtečkou (DK11: jen popis, bez hodnocení).

**Vstupy:** `tmp_path`; `subtyp_d3`: podtyp inzulinu třetí dávky.

**Výstup:** Datová sada z `load_personal_model_b_export`.

**Postup:** Zapíše soubory CSV metadat, jídla, tří dávek, prázdných odezev, jednoho čtení CGM a prázdného offline odhadu sacharidů a zavolá čtečku `services.model_b_personal_data`.

**Vedlejší účinky:** Zápis souborů do dočasné složky.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy čtečky Modelu B.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-9f9736371750afe7"></a>
### `test_model_b_prazdny_subtyp_mimo_iob_a_spocitano_2026_11_03`

**ID:** `SYMBOL-9f9736371750afe7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:412–426`

```python
def test_model_b_prazdny_subtyp_mimo_iob_a_spocitano_2026_11_03(tmp_path):
```

**Účel:** Hlídá, že dávka s prázdným podtypem inzulinu jde mimo rekonstrukci IOB a je spočítaná v inventáři (DK11: jen popis, bez hodnocení).

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S prázdným podtypem třetí dávky obsahuje `subject.insulin` jen první dvě dávky a žádná nemá vymyšlený podtyp. Inventář i metadata uvádějí jednu vyloučenou dávku a její ID, rekonstrukce má dvě dávky, platných rychlých dávek jsou tři a akce jídla zůstává jedna.

**Vedlejší účinky:** Zápis souborů do dočasné složky.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e78dd557338b48f1"></a>
### `test_model_b_znamy_subtyp_beze_zmeny_2026_11_03`

**ID:** `SYMBOL-e78dd557338b48f1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:429–432`

```python
def test_model_b_znamy_subtyp_beze_zmeny_2026_11_03(tmp_path):
```

**Účel:** Hlídá, že se známým podtypem jdou do IOB všechny tři dávky.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Se známým podtypem jsou v `subject.insulin` všechny tři dávky a počet vyloučených je nula.

**Vedlejší účinky:** Zápis souborů do dočasné složky.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-415e4f7cfafb7a04"></a>
### `test_model_b_ctecka_neni_v_zive_kalkulacce_2026_11_03`

**ID:** `SYMBOL-415e4f7cfafb7a04` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run6_backend_rozhodnuti_2026_11_03.py:435–451`

```python
def test_model_b_ctecka_neni_v_zive_kalkulacce_2026_11_03():
```

**Účel:** Hlídá, že živá kalkulačka ani IOB čtečku Modelu B neimportují.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projde soubory `.py` ve složkách `services`, `routers` a `tasks` (bez čtečky samé) a regulárním výrazem najde importy `services.model_b_personal_data`. Jediný povolený je import konstanty verze schématu v `research_export_manifest.py`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
