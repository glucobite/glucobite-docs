# Testy backendu: ověření e-mailu tlačítkem, limit opakovaného odeslání, úklid omezovače a obnova hesla správcem

[Reference](../README.md) · [Ověření e-mailu](../backend/overeni-emailu.md#symbol-128e9f2ec9be1d63) · [Bezpečnostní základ a omezovač](../backend/bezpecnost-zaklad.md#symbol-7e729e3d62374437) · [Obnova hesla správcem](../backend/obnova-hesla-a-verze-serveru.md#symbol-7befb9282adc076d) · [Autentizace](../backend/autentizace.md)

Šest testových modulů backendu z 3. až 9. 11. 2026 hlídá účty po registraci: ověření e-mailu až tlačítkem „Potvrdit“ a konfiguraci nginx pro něj, neplatný odkaz s příliš velkým `uid`, opětovné poslání ověřovacího odkazu a jeho limit podle účtu, úklid omezovače požadavků podle okna klíče a obnovu hesla jednorázovým kódem od správce na serveru bez pošty. Adresy, hesla, kódy, adresy IP a adresy serverů v testech jsou vymyšlené nebo dokumentační a tato stránka je neuvádí.

**Platnost:** Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; všechny testové soubory této stránky jsou v této revizi shodné s HEAD `60cfb7572`.

Stránka popisuje 47 definic: 31 testových funkcí (35 případů po rozepsání parametrizace, ve veřejném kódu 34), 11 pomocných funkcí (z toho čtyři v pomocném modulu `backend/tests/_cesty_repa.py`) a 5 fixtures. Vnořené funkce, vnořené třídy a anonymní funkce jsou součástí karty rodiče. Zdroje byly přečteny celé na HEAD `60cfb7572` (`test_k_run3_1_overeni_tlacitkem_2026_11_05.py` a `_cesty_repa.py` v revizi `aae0f183f`) přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py`

Soubor má 187 řádků (SHA-256 obsahu v LF `130674c866a914b1bfeb8518e0d20ae1d01bfa0d2126bef5baa9a1af35887c2c`) a přidal ho commit `f4b4c2a2f` (5. 11. 2026). Hlídá, že odkaz v ověřovacím e-mailu jen otevře stránku s tlačítkem „Potvrdit“ a e-mail ověří až odeslání tlačítka (POST se stejným tokenem). Podle docstringu dřív odkaz ověřil už otevřením, takže účet mohl „ověřit“ skener pošty nebo náhled odkazu bez člověka. Další testy hlídají neplatný a už použitý odkaz, token mimo log, text e-mailu a to, že konfigurace nginx odeslání tlačítka pustí. Konstanty modulu: `URL` a `_NGINXY` (konfigurační soubory nginx z pomocníka [`nginx_konfigurace`](#symbol-35083c3716ecf563)). Commit `700456a50` (19. 11. 2026) nahradil pevnou dvojici souborů pomocným modulem `backend/tests/_cesty_repa.py` (popsaný níže na této stránce): v úplném repozitáři autora jsou to produkční konfigurace i veřejný vzor `deploy/nginx.example.conf`, ve veřejném kódu jen vzor. Přidal i test, který to hlídá. Testů: 9, po rozepsání parametrizace 10 případů (ve veřejném kódu 9); definic na stránce: 14.

**Platnost:** Testový kód repozitáře od `f4b4c2a2f` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`. Test nginx čte soubory `nginx/nginx.conf` a `deploy/nginx.example.conf`, které v obrazu backendu nejsou; v revizi `1dae80729` jsou shodné s HEAD. Zda server běží právě s touto konfigurací nginx, tato stránka nedokládá.

<a id="symbol-4475423656bb347b"></a>
### `neovereny`

**ID:** `SYMBOL-4475423656bb347b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:24–30`

```python
async def neovereny(db):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture založí v testovací databázi účet s neověřeným e-mailem.

**Vstupy:** Fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí).

**Výstup:** Objekt `User` s přiděleným `id`, `email_verified=False` a `is_active=True`.

**Postup:** Vytvoří uživatele s vymyšlenou adresou, uživatelským jménem a otiskem hesla z `hash_password`, přidá ho do relace a zavolá `flush`.

**Vedlejší účinky:** Zápis řádku do testovací databáze (v transakci testu).

**Chyby a meze:** Žádné vlastní ošetření chyb.

**Volající a návaznosti:** Testy modulu, které potřebují neověřený účet.

**Čas a životní cyklus:** Asynchronní fixture s rozsahem jednoho testu.

<a id="symbol-ca6087021bf5012e"></a>
### `_token`

**ID:** `SYMBOL-ca6087021bf5012e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:33–36`

```python
def _token(u):
```

**Účel:** Pomocná funkce vytvoří platný ověřovací token pro daný účet.

**Vstupy:** `u`: uživatel s `id` a `email`.

**Výstup:** Text tokenu z `email_verification_service.vytvor_token`.

**Postup:** Importuje službu ověření e-mailu a vrátí `ev.vytvor_token(u.id, u.email)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné vlastní ošetření chyb.

**Volající a návaznosti:** Testy stránky ověření a logu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-0df9faef5e408ea1"></a>
### `test_k_run3_1_get_jen_ukaze_tlacitko_nic_neoveri_2026_11_05`

**ID:** `SYMBOL-0df9faef5e408ea1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:39–56`

```python
async def test_k_run3_1_get_jen_ukaze_tlacitko_nic_neoveri_2026_11_05(client, db, neovereny):
```

**Účel:** Hlídá, že otevření odkazu z e-mailu (GET) jen ukáže stránku s tlačítkem „Potvrdit“ a účet neověří.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `neovereny`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `GET /api/v1/auth/verify-email` s platným tokenem musí mít stav 200 a účet po `refresh` musí mít dál `email_verified` `False`. Stránka musí obsahovat „Potvrdit“ i „Confirm“ a formulář s `method="post"`, `enctype="text/plain"` (nginx podle komentáře testu odmítá na `/api/` tělo `application/x-www-form-urlencoded`) a cílem s tokenem v dotazu. Stránka musí mít metaznačku `referrer` s hodnotou `no-referrer` a žádný prvek `<script`.

**Vedlejší účinky:** Čtení testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-d66e7fec410418db"></a>
### `test_k_run3_1_post_overi_a_je_idempotentni_2026_11_05`

**ID:** `SYMBOL-d66e7fec410418db` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:59–69`

```python
async def test_k_run3_1_post_overi_a_je_idempotentni_2026_11_05(client, db, neovereny):
```

**Účel:** Hlídá, že ověří až odeslání tlačítka (POST) a že opakované odeslání dá stejnou odpověď.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `neovereny`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `POST` na tutéž adresu s tokenem v dotazu a hlavičkou `Content-Type: text/plain` musí mít stav 200 a text „ověřený“; účet má potom `email_verified` `True`. Druhý stejný `POST` (podle komentáře dvojklik nebo návrat zpět) musí mít znovu stav 200 a text „ověřený“.

**Vedlejší účinky:** Zápis do testovací databáze (příznak ověření).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-a915cd8b79a25612"></a>
### `test_k_run3_1_post_neplatny_token_400_2026_11_05`

**ID:** `SYMBOL-a915cd8b79a25612` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:72–77`

```python
async def test_k_run3_1_post_neplatny_token_400_2026_11_05(client, db, neovereny):
```

**Účel:** Hlídá, že POST s neplatným tokenem vrátí 400 a účet neověří.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `neovereny`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `POST` s tokenem ve špatném tvaru musí mít stav 400 a text „neplatný“; účet má dál `email_verified` `False`.

**Vedlejší účinky:** Čtení testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-fab7e95e73d3c3d3"></a>
### `test_k_run3_1_get_neplatny_token_bez_tlacitka_2026_11_05`

**ID:** `SYMBOL-fab7e95e73d3c3d3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:80–83`

```python
async def test_k_run3_1_get_neplatny_token_bez_tlacitka_2026_11_05(client):
```

**Účel:** Hlídá, že stránka pro neplatný token tlačítko nenabídne.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `GET` s tokenem ve špatném tvaru musí mít stav 400 a odpověď nesmí obsahovat `<form`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-8c944ea79b4c57e5"></a>
### `test_k_run3_1_get_uz_overeny_bez_tlacitka_2026_11_05`

**ID:** `SYMBOL-8c944ea79b4c57e5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:86–92`

```python
async def test_k_run3_1_get_uz_overeny_bez_tlacitka_2026_11_05(client, db, neovereny):
```

**Účel:** Hlídá, že u už ověřeného účtu stránka tlačítko nenabídne a rovnou oznámí ověření.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `neovereny`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví účtu `email_verified` `True` a zavolá `flush`. `GET` s platným tokenem musí mít stav 200, žádný `<form` a text „ověřený“.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-713fd197a5bf8590"></a>
### `test_k_run3_1_stranka_nenese_token_do_logu_2026_11_05`

**ID:** `SYMBOL-713fd197a5bf8590` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:95–101`

```python
async def test_k_run3_1_stranka_nenese_token_do_logu_2026_11_05(client, db, neovereny, capsys):
```

**Účel:** Hlídá podle docstringu, že token se nezapíše do logu aplikace při GET ani při POST.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí), fixture `neovereny` a vestavěná fixture `capsys` (zachycený standardní výstup a chybový výstup).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoří token, pošle s ním `GET` a `POST` a z `capsys` přečte zachycený výstup. Třetí část tokenu (za druhou tečkou, podpis) se v zachyceném výstupu ani chybovém výstupu nesmí objevit.

**Vedlejší účinky:** Zápis do testovací databáze (POST účet ověří).

**Chyby a meze:** Kontroluje jen výstup zachycený `capsys`; logy zapsané jinam nevidí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-10140cd69b202fb1"></a>
### `test_k_run3_1_e_mail_rika_stisknete_potvrdit_2026_11_05`

**ID:** `SYMBOL-10140cd69b202fb1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:104–121`

```python
async def test_k_run3_1_e_mail_rika_stisknete_potvrdit_2026_11_05(monkeypatch):
```

**Účel:** Hlídá podle docstringu, že text ověřovacího e-mailu říká, že po otevření odkazu je třeba stisknout „Potvrdit“.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `proc_nelze_poslat` (vrací `None`, tedy odeslat lze), `_verejna_adresa` (vymyšlená adresa serveru) a `aiosmtplib.send` vnořenou asynchronní funkcí `_falesne_send`, která zprávu jen uloží do seznamu. `posli_overeni` s vymyšleným `id` a adresou musí vrátit `None`; tělo první uložené zprávy musí obsahovat „Potvrdit“ i „Confirm“.

**Vedlejší účinky:** Dočasné náhrady funkcí ve službě ověření a v knihovně `aiosmtplib`; žádná pošta neodchází.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-a6ee2e5c7817cf3e"></a>
### `test_k_run3_1_nginx_konfigurace_v_repu_2026_11_19`

**ID:** `SYMBOL-a6ee2e5c7817cf3e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:132–135`

```python
def test_k_run3_1_nginx_konfigurace_v_repu_2026_11_19():
```

**Účel:** Hlídá, že seznam konfigurací nginx pro test tlačítka vždy obsahuje veřejný vzor a v úplném repozitáři autora i produkční konfiguraci, aby se žádná kontrola tiše nevynechala.

**Vstupy:** Bez parametrů; konstanta `_NGINXY` a hodnoty `NGINX_VZOR`, `NGINX_PRODUKCE` a `SOUKROME_REPO` z modulu `tests._cesty_repa`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `NGINX_VZOR` musí být v `_NGINXY`. Když `SOUKROME_REPO` je pravda, musí tam být i `NGINX_PRODUKCE`.

**Vedlejší účinky:** Žádné; hodnoty určil pomocný modul při importu (existence souborů).

**Chyby a meze:** Ve veřejném kódu kontroluje jen vzor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test bez parametrizace.

<a id="symbol-b5ed2111ecc43462"></a>
### `_map`

**ID:** `SYMBOL-b5ed2111ecc43462` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:138–148`

```python
def _map(text: str, hlavicka: str) -> list[tuple[str, str]]:
```

**Účel:** Pomocná funkce vytáhne z textu konfigurace nginx pravidla jednoho bloku `map`.

**Vstupy:** `text`: obsah konfiguračního souboru; `hlavicka`: začátek řádku bloku `map`.

**Výstup:** Seznam dvojic (klíč bez uvozovek, hodnota).

**Postup:** Najde první výskyt hlavičky, vezme text mezi nejbližší následující `{` a `}`, po řádcích odřízne komentář za `#`, mezery a středník, prázdné řádky přeskočí a zbytek rozdělí podle poslední mezery na klíč a hodnotu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící hlavička skončí výjimkou `ValueError` z `str.index`. Vnořené složené závorky v bloku nerozliší.

**Volající a návaznosti:** `_blokovano`.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-ef8670bb3d6ea6e0"></a>
### `_vyhodnot`

**ID:** `SYMBOL-ef8670bb3d6ea6e0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:151–166`

```python
def _vyhodnot(pravidla, vstup: str) -> str:
```

**Účel:** Pomocná funkce zjednodušeně vyhodnotí pravidla `map` nginx pro jeden vstup.

**Vstupy:** `pravidla`: dvojice z `_map`; `vstup`: hodnota proměnné.

**Výstup:** Hodnota prvního shodného pravidla, jinak výchozí hodnota (bez řádku `default` je to `"0"`).

**Postup:** Projde pravidla v pořadí: řádek `default` jen zapamatuje výchozí hodnotu; klíč s předponou `~*` porovná jako regulární výraz bez ohledu na velikost písmen, s předponou `~` jako regulární výraz, jinak jako přesnou shodu. Vrátí hodnotu první shody.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Podle docstringu jde o zjednodušení nginx `map` (bez proměnných v hodnotách a dalších voleb).

**Volající a návaznosti:** `_blokovano`.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-0c0312bc0f486a8d"></a>
### `_blokovano`

**ID:** `SYMBOL-0c0312bc0f486a8d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:169–172`

```python
def _blokovano(text: str, content_type: str, metoda: str) -> str:
```

**Účel:** Pomocná funkce zjistí, zda by nginx odmítl požadavek na ověření e-mailu s daným typem obsahu a metodou.

**Vstupy:** `text`: obsah konfigurace; `content_type`; `metoda`.

**Výstup:** Hodnota proměnné `$gb_api_form_blocked` jako text (`"0"` nebo `"1"`).

**Postup:** Přes `_map` a `_vyhodnot` nejdřív vyhodnotí blok `map $http_content_type $gb_ct_urlencoded` pro typ obsahu a výsledek spojí s metodou a cestou `/api/v1/auth/verify-email` do vstupu bloku, který nastavuje `$gb_api_form_blocked`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vyhodnocuje jen tyto dva bloky `map`; skutečný běh nginx nenahrazuje.

**Volající a návaznosti:** `test_k_run3_1_nginx_pusti_post_tlacitka_2026_11_05`.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-285bd269fb4d7eaa"></a>
### `test_k_run3_1_nginx_pusti_post_tlacitka_2026_11_05`

**ID:** `SYMBOL-285bd269fb4d7eaa` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k_run3_1_overeni_tlacitkem_2026_11_05.py:176–187`

```python
def test_k_run3_1_nginx_pusti_post_tlacitka_2026_11_05(conf):
```

**Dekorátory:** `@pytest.mark.parametrize("conf", _NGINXY, ids=lambda p: p.name)`

**Účel:** Hlídá, že konfigurace nginx pustí odeslání tlačítka (POST s `text/plain`) i otevření odkazu a že zachová redakci tokenu v access logu.

**Vstupy:** Parametr `conf`: soubory z konstanty `_NGINXY`; od commitu `700456a50` (19. 11. 2026) je to v úplném repozitáři autora `nginx/nginx.conf` a `deploy/nginx.example.conf`, ve veřejném kódu jen `deploy/nginx.example.conf`. Případy jsou pojmenované jménem souboru.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro `text/plain` s POST, prázdný typ s POST a prázdný typ s GET musí `_blokovano` vrátit `"0"`; pro `application/x-www-form-urlencoded` s POST `"1"`. Blok `location = /api/v1/auth/verify-email` (do první `}` po `proxy_pass`) nesmí obsahovat `limit_except` ani `return 405` a musí obsahovat `glucobite_verify_redacted`.

**Vedlejší účinky:** Jen čtení souborů.

**Chyby a meze:** Kontrola je textová nad konfigurací, nginx se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/_cesty_repa.py`

Soubor má 57 řádků (SHA-256 obsahu v LF `1fec7353a3d59f4c0e583a27f7d6e0694456550b1b2ad49d31ee4a0840f34197`) a přidal ho commit `700456a50` (19. 11. 2026). Je to pomocný modul testů, ne test. Testy, které čtou konfiguraci nginx nebo Docker Compose, mají běžet v úplném repozitáři autora i ve veřejném kódu. Úplný repozitář má produkční konfiguraci (`nginx/nginx.conf`, `nginx/public/`, `docker/docker-compose.yml`) i veřejné vzory (`deploy/nginx.example.conf`, `deploy/docker-compose.example.yml`); ve veřejném kódu jsou jen vzory a soubory `security_headers.conf` a `reset-password.html` leží ve složce `deploy/nginx/`. Modul proto vrací vždy každý z těchto souborů, který v repozitáři je: v úplném repozitáři produkci i vzor, ve veřejném kódu vzor. Podle docstringu se tím žádná kontrola neoslabuje. Konstanta `KOREN` je kořen repozitáře; `SOUKROME_REPO` je pravda, když v repozitáři je nástroj exportu, kterým se veřejný kód vytváří (veřejný kód ho nemá). Konstanty `NGINX_PRODUKCE`, `NGINX_VZOR`, `COMPOSE_PRODUKCE`, `COMPOSE_VZOR` a slovník `_COMPOSE_MOUNT` samostatnou identitu nemají. Modul nic nespouští a jen se dívá, které soubory existují. Definic: 4, všechny pomocné funkce.

<a id="symbol-35083c3716ecf563"></a>
### `nginx_konfigurace`

**ID:** `SYMBOL-35083c3716ecf563` · **Druh:** funkce · **Zdroj:** `backend/tests/_cesty_repa.py:34–36`

```python
def nginx_konfigurace() -> tuple[Path, ...]:
```

**Účel:** Vrátí konfigurace nginx, které v repozitáři opravdu jsou.

**Vstupy:** Bez parametrů; konstanty `NGINX_PRODUKCE` (`nginx/nginx.conf`) a `NGINX_VZOR` (`deploy/nginx.example.conf`).

**Výstup:** N-tice cest v pořadí produkce, vzor; jen ty, které jsou soubor (`Path.is_file`).

**Postup:** Projde obě cesty a ponechá existující. V úplném repozitáři autora vrátí obě, ve veřejném kódu jen vzor.

**Vedlejší účinky:** Jen dotaz na souborový systém.

**Chyby a meze:** Chybějící soubor tiše vynechá; to, že povinné soubory nechybí, hlídá [`povinne_chybi`](#symbol-ad46e49e426af1f9) a test [`test_k_run3_1_nginx_konfigurace_v_repu_2026_11_19`](#symbol-a6ee2e5c7817cf3e).

**Volající a návaznosti:** Konstanta `_NGINXY` v `test_k_run3_1_overeni_tlacitkem_2026_11_05.py` a parametrizace konfigurací nginx v `test_provoz_backend_2026_09_2x.py` a `test_url_secret_redaction_aud8_020.py`.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-361c8ee05aaa38df"></a>
### `compose_s_mountem`

**ID:** `SYMBOL-361c8ee05aaa38df` · **Druh:** funkce · **Zdroj:** `backend/tests/_cesty_repa.py:39–41`

```python
def compose_s_mountem() -> tuple[tuple[Path, str], ...]:
```

**Účel:** Vrátí soubory Docker Compose, které v repozitáři jsou, spolu s očekávaným připojením složky `nginx/public`.

**Vstupy:** Bez parametrů; slovník `_COMPOSE_MOUNT`: `docker/docker-compose.yml` s připojením `../nginx/public:/etc/nginx/public:ro` a `deploy/docker-compose.example.yml` s `./nginx/public:/etc/nginx/public:ro`.

**Výstup:** N-tice dvojic (cesta, očekávané připojení) jen pro existující soubory.

**Postup:** Projde slovník a ponechá dvojice, jejichž soubor existuje. Produkční soubor běží ze složky `docker/`, vzor ze složky `deploy/`, proto se relativní cesty liší.

**Vedlejší účinky:** Jen dotaz na souborový systém.

**Chyby a meze:** Chybějící soubor tiše vynechá (povinnost hlídá `povinne_chybi`).

**Volající a návaznosti:** `test_rate_limit_jeden_worker_2026_09_23.py` a `test_url_secret_redaction_aud8_020.py` (parametrizace souborů Compose a kontrola připojení).

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-4eb000cd74342723"></a>
### `nginx_soubor`

**ID:** `SYMBOL-4eb000cd74342723` · **Druh:** funkce · **Zdroj:** `backend/tests/_cesty_repa.py:44–49`

```python
def nginx_soubor(rel: str) -> Path:
```

**Účel:** Najde soubor ze složky nginx tam, kde v daném repozitáři je.

**Vstupy:** `rel` – relativní cesta uvnitř složky nginx (například `security_headers.conf`).

**Výstup:** Cesta `nginx/<rel>`, pokud existuje, jinak `deploy/nginx/<rel>`.

**Postup:** Zkusí nejdřív `nginx/<rel>` (úplný repozitář autora), potom `deploy/nginx/<rel>` (veřejný kód, kam export některé soubory nginx přesouvá). Vrátí první existující.

**Vedlejší účinky:** Jen dotaz na souborový systém.

**Chyby a meze:** Když neexistuje ani jedna cesta, vyhodí `AssertionError` se jménem obou míst; test tak nespadne tiše na chybějícím souboru.

**Volající a návaznosti:** `test_url_secret_redaction_aud8_020.py` (stránka `public/reset-password.html`).

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-ad46e49e426af1f9"></a>
### `povinne_chybi`

**ID:** `SYMBOL-ad46e49e426af1f9` · **Druh:** funkce · **Zdroj:** `backend/tests/_cesty_repa.py:52–57`

```python
def povinne_chybi() -> list[str]:
```

**Účel:** Vrátí soubory, které by v repozitáři být měly, a nejsou.

**Vstupy:** Bez parametrů; `NGINX_VZOR` a `COMPOSE_VZOR` vždy, v úplném repozitáři autora (`SOUKROME_REPO`) navíc `NGINX_PRODUKCE` a `COMPOSE_PRODUKCE`.

**Výstup:** Seznam relativních cest (oddělovač `/`) chybějících povinných souborů; prázdný seznam znamená, že nic nechybí.

**Postup:** Sestaví seznam povinných cest podle druhu repozitáře a vrátí ty, které nejsou soubor.

**Vedlejší účinky:** Jen dotaz na souborový systém.

**Chyby a meze:** Sama nic nevyhazuje; rozhodnutí nechává volajícímu testu.

**Volající a návaznosti:** `test_url_secret_redaction_aud8_020.py`, který vyžaduje prázdný výsledek.

**Čas a životní cyklus:** Synchronní pomocná funkce.


## Soubor `backend/tests/test_r3_7_overeni_emailu_velke_uid_2026_11_03.py`

Soubor má 30 řádků (SHA-256 obsahu v LF `90172992dc0c5daf2b98c79d8562554086aa7467a9b5bf1eca9a92bf5a7b3d43`) a přidal ho commit `c297cf509` (3. 11. 2026). Hlídá, že odkaz ověření e-mailu s `uid` nad rozsahem typu INTEGER databáze skončí stránkou „odkaz je neplatný“ (400), a ne chybou serveru (500). Konstanta modulu: `_SIG` (syntetický podpis). Testů: 2, bez parametrizace; definic na stránce: 3.

**Platnost:** Testový kód repozitáře od `c297cf509` (3. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-b7781159f92a4480"></a>
### `_token`

**ID:** `SYMBOL-b7781159f92a4480` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_7_overeni_emailu_velke_uid_2026_11_03.py:16–17`

```python
def _token(uid: int) -> str:
```

**Účel:** Pomocná funkce složí token ověření ve tvaru „uid.expirace.podpis“ pro libovolné `uid`.

**Vstupy:** `uid`: celé číslo.

**Výstup:** Text tokenu: `uid`, čas za hodinu (Unix) a podpis 64 znaků `a` z konstanty `_SIG`.

**Postup:** Vrátí `f"{uid}.{int(time.time()) + 3600}.{_SIG}"`. Podpis není platný; testy hlídají jen tvar.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Oba testy modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-84dea51b2be5a697"></a>
### `test_r3_7_uid_nad_int32_neni_platny_tvar_2026_11_03`

**ID:** `SYMBOL-84dea51b2be5a697` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_7_overeni_emailu_velke_uid_2026_11_03.py:20–23`

```python
def test_r3_7_uid_nad_int32_neni_platny_tvar_2026_11_03():
```

**Účel:** Hlídá, že token s `uid` nad rozsahem typu INTEGER databáze nemá platný tvar.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `rozeber_token` musí vrátit `None` pro `uid` 2^31 i pro jedenáctimístné číslo; pro 2^31 − 1 (hranice) nesmí vrátit `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-594ccb4194cf94ea"></a>
### `test_r3_7_endpoint_vraci_400_ne_500_2026_11_03`

**ID:** `SYMBOL-594ccb4194cf94ea` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_7_overeni_emailu_velke_uid_2026_11_03.py:26–30`

```python
async def test_r3_7_endpoint_vraci_400_ne_500_2026_11_03(client):
```

**Účel:** Hlídá podle docstringu, že odkaz s příliš velkým `uid` skončí stránkou o neplatném odkazu (400), ne chybou serveru (500).

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `GET /api/v1/auth/verify-email` s tokenem s jedenáctimístným `uid` musí mít stav 400 a text „neplatný“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).


## Soubor `backend/tests/test_r3_9_znovu_poslat_overeni_2026_11_03.py`

Soubor má 63 řádků (SHA-256 obsahu v LF `1e9225446da04d2ec8bb85c09d78b6cc68f4b753db6518ce06d1dbee70974794`) a přidal ho commit `c297cf509` (3. 11. 2026). Hlídá endpoint `POST /api/v1/auth/resend-verification`, kterým si přihlášený uživatel nechá poslat nový ověřovací odkaz: neověřený dostane odkaz, ověřený nic, bez nastavené pošty vrátí důvod a nepřihlášený nesmí. Pod pytestem se pošta neposílá. Konstanta modulu: `URL`. Testů: 4, bez parametrizace; definic na stránce: 5.

**Platnost:** Testový kód repozitáře od `c297cf509` (3. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-a87e30f4c167d3f3"></a>
### `zachyceno`

**ID:** `SYMBOL-a87e30f4c167d3f3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_9_znovu_poslat_overeni_2026_11_03.py:13–18`

```python
def zachyceno(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture zachytí plánování ověřovacího e-mailu, aby pod pytestem neodešla pošta.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Seznam dvojic (`uid`, e-mail), do kterého se zapisuje každé volání.

**Postup:** Nahradí `email_verification_service.naplanuj_overeni` anonymní funkcí, která jen připíše dvojici do seznamu, a seznam vrátí.

**Vedlejší účinky:** Dočasná náhrada funkce ve službě ověření.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Fixture s rozsahem jednoho testu.

<a id="symbol-3a502fcb7566d154"></a>
### `test_r3_9_neovereny_dostane_novy_odkaz_2026_11_03`

**ID:** `SYMBOL-3a502fcb7566d154` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_9_znovu_poslat_overeni_2026_11_03.py:21–32`

```python
async def test_r3_9_neovereny_dostane_novy_odkaz_2026_11_03(client, db, test_user, auth_headers, zachyceno, monkeypatch):
```

**Účel:** Hlídá, že přihlášený uživatel s neověřeným e-mailem si nechá poslat nový odkaz.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí), fixture `test_user` (testovací uživatel založený přímo v databázi), fixture `auth_headers` (hlavičky přihlášeného testovacího uživatele), fixture `zachyceno` a `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `proc_nelze_poslat` (odeslat lze), nastaví `email_verified` `False` a zavolá `flush`. `POST /api/v1/auth/resend-verification` s hlavičkami přihlášení musí mít stav 200 a `status` `scheduled`; zachycené volání musí být právě jedno, s `id` a e-mailem testovacího uživatele.

**Vedlejší účinky:** Zápis do testovací databáze; dočasná náhrada funkce.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-6321c54522146164"></a>
### `test_r3_9_overeny_nic_neposila_2026_11_03`

**ID:** `SYMBOL-6321c54522146164` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_9_znovu_poslat_overeni_2026_11_03.py:35–43`

```python
async def test_r3_9_overeny_nic_neposila_2026_11_03(client, db, test_user, auth_headers, zachyceno):
```

**Účel:** Hlídá, že u ověřeného účtu se nic neposílá.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí), fixture `test_user` (testovací uživatel založený přímo v databázi), fixture `auth_headers` (hlavičky přihlášeného testovacího uživatele) a fixture `zachyceno`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `email_verified` `True`. `POST` musí mít stav 200, `status` `already_verified` a žádné zachycené volání.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-420ca5b3132357a8"></a>
### `test_r3_9_bez_smtp_rekne_proc_2026_11_03`

**ID:** `SYMBOL-420ca5b3132357a8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_9_znovu_poslat_overeni_2026_11_03.py:46–57`

```python
async def test_r3_9_bez_smtp_rekne_proc_2026_11_03(client, db, test_user, auth_headers, zachyceno, monkeypatch):
```

**Účel:** Hlídá, že bez nastavené pošty endpoint vrátí 503 s důvodem a nic nenaplánuje.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí), fixture `test_user` (testovací uživatel založený přímo v databázi), fixture `auth_headers` (hlavičky přihlášeného testovacího uživatele), fixture `zachyceno` a `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `proc_nelze_poslat` funkcí, která vrací `DUVOD_SMTP`, a nastaví neověřený e-mail. `POST` musí mít stav 503, v poli `reason` hodnotu `smtp_not_configured` a žádné zachycené volání. Komentář testu: odpověď říká proč, bez hodnot nastavení.

**Vedlejší účinky:** Zápis do testovací databáze; dočasná náhrada funkce.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-f984e3f4f20f4687"></a>
### `test_r3_9_anonym_nesmi_2026_11_03`

**ID:** `SYMBOL-f984e3f4f20f4687` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_9_znovu_poslat_overeni_2026_11_03.py:60–63`

```python
async def test_r3_9_anonym_nesmi_2026_11_03(client, zachyceno):
```

**Účel:** Hlídá, že nepřihlášený požadavek odkaz poslat nesmí.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi) a fixture `zachyceno`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `POST` bez hlaviček přihlášení musí mít stav 401 nebo 403 a žádné zachycené volání.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).


## Soubor `backend/tests/test_k6_7_limit_overeni_podle_uctu_2026_11_05.py`

Soubor má 111 řádků (SHA-256 obsahu v LF `b8c925a23a14f1b6d4d53031f92535b8fc3df3c7bf1933e0e1fbfa8d34ac2de4`) a přidal ho commit `0c5797bd4` (5. 11. 2026). Hlídá, že opětovné poslání ověřovacího e-mailu je omezené nejen podle adresy IP, ale i podle účtu a e-mailu: podle docstringu nejvýš tři odeslání za hodinu na účet, i když každý požadavek přijde z jiné adresy. Jiný účet tím omezen není, odpověď „už ověřeno“ limit nespotřebuje a klíče omezovače nesou e-mail jen jako otisk. Adresy IP v testu jsou dokumentační a stránka je neuvádí. Konstanta modulu: `URL`. Testů: 4, bez parametrizace; definic na stránce: 7.

**Platnost:** Testový kód repozitáře od `0c5797bd4` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-18f6ab1fc08dcecf"></a>
### `zachyceno`

**ID:** `SYMBOL-18f6ab1fc08dcecf` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k6_7_limit_overeni_podle_uctu_2026_11_05.py:21–27`

```python
def zachyceno(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture zachytí plánování ověřovacího e-mailu a nastaví, že poslat lze.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Seznam dvojic (`uid`, e-mail) zachycených volání.

**Postup:** Nahradí `naplanuj_overeni` anonymní funkcí, která dvojici připíše do seznamu, a `proc_nelze_poslat` anonymní funkcí vracející `None`. Vrátí seznam.

**Vedlejší účinky:** Dočasné náhrady funkcí ve službě ověření.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu s endpointem.

**Čas a životní cyklus:** Fixture s rozsahem jednoho testu.

<a id="symbol-27b21fce2447b1e1"></a>
### `limit_zapnuty`

**ID:** `SYMBOL-27b21fce2447b1e1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k6_7_limit_overeni_podle_uctu_2026_11_05.py:31–39`

```python
def limit_zapnuty(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture vrátí funkci, která omezovač požadavků zapne až v těle testu.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Vnořená funkce `zapni` bez parametrů.

**Postup:** Docstring: omezovač je pod `ENVIRONMENT=test` vypnutý. Vnořená funkce `zapni` nastaví v `middleware.rate_limit` `_ENABLED` na `True` a `_buckets` na prázdný slovník; test ji volá až po přípravě účtů, aby se přihlášení do limitu nepočítalo.

**Vedlejší účinky:** Dočasná náhrada stavu modulu omezovače.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu s endpointem.

**Čas a životní cyklus:** Fixture s rozsahem jednoho testu.

<a id="symbol-9701799b8c9fefb3"></a>
### `_prihlas`

**ID:** `SYMBOL-9701799b8c9fefb3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k6_7_limit_overeni_podle_uctu_2026_11_05.py:42–45`

```python
async def _prihlas(client, email, heslo):
```

**Účel:** Pomocná funkce přihlásí účet a vrátí hlavičku s přístupovým tokenem.

**Vstupy:** `client`; `email`; `heslo`.

**Výstup:** Slovník s hlavičkou `Authorization: Bearer …`.

**Postup:** `POST /api/v1/auth/login` s e-mailem a heslem; stav musí být 200, jinak assert s textem odpovědi. Z odpovědi vezme `access_token`.

**Vedlejší účinky:** Přihlášení vytvoří v testovací databázi sezení.

**Chyby a meze:** Neúspěšné přihlášení skončí assertem.

**Volající a návaznosti:** `test_k6_7_jiny_ucet_neni_omezen_2026_11_05`.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-4de885b18809c846"></a>
### `test_k6_7_jiny_ip_kazdy_pozadavek_ucet_presto_omezen_2026_11_05`

**ID:** `SYMBOL-4de885b18809c846` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k6_7_limit_overeni_podle_uctu_2026_11_05.py:48–62`

```python
async def test_k6_7_jiny_ip_kazdy_pozadavek_ucet_presto_omezen_2026_11_05(client, db, test_user, auth_headers, zachyceno, limit_zapnuty):
```

**Účel:** Hlídá, že opětovné poslání ověření je omezené na účet, i když každý požadavek přijde z jiné adresy IP.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí), fixture `test_user` (testovací uživatel založený přímo v databázi), fixture `auth_headers` (hlavičky přihlášeného testovacího uživatele), fixtures `zachyceno` a `limit_zapnuty`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví neověřený e-mail, zapne omezovač a pošle pět požadavků `POST /api/v1/auth/resend-verification`, každý s jinou dokumentační adresou v hlavičce `X-Real-IP`. První tři musí mít stav 200, další dva 429; zachycená volání musí být tři.

**Vedlejší účinky:** Zápis do testovací databáze; stav omezovače v paměti.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-a3300eadb32298b5"></a>
### `test_k6_7_jiny_ucet_neni_omezen_2026_11_05`

**ID:** `SYMBOL-a3300eadb32298b5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k6_7_limit_overeni_podle_uctu_2026_11_05.py:65–84`

```python
async def test_k6_7_jiny_ucet_neni_omezen_2026_11_05(client, db, test_user, auth_headers, zachyceno, limit_zapnuty):
```

**Účel:** Hlídá, že vyčerpaný limit jednoho účtu neomezí jiný účet.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí), fixture `test_user` (testovací uživatel založený přímo v databázi), fixture `auth_headers` (hlavičky přihlášeného testovacího uživatele), fixtures `zachyceno` a `limit_zapnuty`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Založí druhý neověřený účet (vymyšlená adresa a heslo) a přihlásí ho přes `_prihlas`. Zapne omezovač, pošle čtyři požadavky za testovacího uživatele z různých adres a pak jeden za druhý účet z další adresy. Ten musí mít stav 200 a mezi zachycenými voláními musí být dvojice druhého účtu.

**Vedlejší účinky:** Zápis do testovací databáze (druhý účet, sezení).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-14854a00931ec767"></a>
### `test_k6_7_overeny_ucet_limit_nespotrebuje_2026_11_05`

**ID:** `SYMBOL-14854a00931ec767` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k6_7_limit_overeni_podle_uctu_2026_11_05.py:87–100`

```python
async def test_k6_7_overeny_ucet_limit_nespotrebuje_2026_11_05(client, db, test_user, auth_headers, zachyceno, limit_zapnuty):
```

**Účel:** Hlídá podle docstringu, že odpověď „už ověřeno“ nic neposílá a limit účtu nespotřebuje.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí), fixture `test_user` (testovací uživatel založený přímo v databázi), fixture `auth_headers` (hlavičky přihlášeného testovacího uživatele), fixtures `zachyceno` a `limit_zapnuty`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví ověřený e-mail, zapne omezovač a pošle pět požadavků z různých adres. Každý musí mít stav 200 a `status` `already_verified`; zachycené volání nesmí být žádné.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (pytest.ini: `asyncio_mode = auto`).

<a id="symbol-aea69e1f5e4ba7ae"></a>
### `test_k6_7_klic_limitu_nenese_e_mail_v_citelne_podobe_2026_11_05`

**ID:** `SYMBOL-aea69e1f5e4ba7ae` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k6_7_limit_overeni_podle_uctu_2026_11_05.py:103–111`

```python
def test_k6_7_klic_limitu_nenese_e_mail_v_citelne_podobe_2026_11_05():
```

**Účel:** Hlídá podle docstringu, že klíče omezovače nesou e-mail jen jako otisk, protože žijí v paměti a mohou skončit v diagnostice.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `rate_limit.klice_limitu_overeni` s `id` 42 a vymyšlenou adresou s velkými písmeny vrátí klíče; aspoň jeden musí obsahovat „42“, žádný nesmí obsahovat místní část ani doménu adresy (bez ohledu na velikost písmen). Stejná adresa malými písmeny musí dát tytéž klíče.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_r8_b2_rate_limit_okno_ke_klici_2026_11_06.py`

Soubor má 56 řádků (SHA-256 obsahu v LF `faf1f068be26e642a88525bbf05af612561e2d06dd70dcdb3966ff36d817dad6`) a přidal ho commit `70947ca01` (5. 11. 2026). Hlídá, že úklid omezovače požadavků v paměti se řídí oknem každého klíče, a ne největším oknem, jaké se kdy objevilo: podle docstringu dřív jediný endpoint s hodinovým oknem držel v paměti i klíče s oknem 60 a 900 sekund. Hodinový čítač se přitom nesmí vynulovat dřív. Modul běží bez databáze a nemá konstanty kromě aliasu modulu `rl`. Testů: 3, bez parametrizace; definic na stránce: 4.

**Platnost:** Testový kód repozitáře od `70947ca01` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-5de26532973669e5"></a>
### `cisty`

**ID:** `SYMBOL-5de26532973669e5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_b2_rate_limit_okno_ke_klici_2026_11_06.py:16–24`

```python
def cisty(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture připraví zapnutý omezovač s prázdným stavem a ovladatelnými hodinami.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Slovník `{"t": …}` s aktuálním časem, který test posouvá.

**Postup:** V `middleware.rate_limit` nastaví `_ENABLED` na `True`, `_buckets` na prázdný slovník, `_okno_klice` na prázdný slovník (jen když modul tento atribut má) a `_last_purge` na nulu. `rl.time.time` nahradí anonymní funkcí, která vrací hodnotu ze slovníku. Vrátí slovník.

**Vedlejší účinky:** Dočasné náhrady stavu modulu omezovače a jeho hodin.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Všechny testy modulu.

**Čas a životní cyklus:** Fixture s rozsahem jednoho testu.

<a id="symbol-291676fa0fa93af0"></a>
### `test_r8_b2_kratka_okna_se_uklidi_i_po_hodinovem_okne_2026_11_06`

**ID:** `SYMBOL-291676fa0fa93af0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_b2_rate_limit_okno_ke_klici_2026_11_06.py:27–36`

```python
def test_r8_b2_kratka_okna_se_uklidi_i_po_hodinovem_okne_2026_11_06(cisty):
```

**Účel:** Hlídá, že úklid omezovače odstraní klíče s krátkým oknem, i když v paměti je klíč s hodinovým oknem.

**Vstupy:** Fixture `cisty`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `_check` pro klíč s oknem 3 600 s, klíč s oknem 900 s a klíč s oknem 60 s, posune hodiny o 1 000 s a pod zámkem `_lock` zavolá `_purge_stale`. V `_buckets` musí zůstat jen hodinový klíč.

**Vedlejší účinky:** Stav omezovače v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c7259178773f574f"></a>
### `test_r8_b2_hodinovy_citac_se_neresetuje_drive_2026_11_06`

**ID:** `SYMBOL-c7259178773f574f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_b2_rate_limit_okno_ke_klici_2026_11_06.py:39–47`

```python
def test_r8_b2_hodinovy_citac_se_neresetuje_drive_2026_11_06(cisty):
```

**Účel:** Hlídá, že úklid nevynuluje hodinový čítač dřív, než okno uplyne.

**Vstupy:** Fixture `cisty`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Třikrát zavolá `_check` pro hodinový klíč s limitem 3, posune hodiny o 1 800 s a provede úklid. Čtvrté volání musí skončit výjimkou `HTTPException` se stavem 429.

**Vedlejší účinky:** Stav omezovače v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9c260c4c319f933b"></a>
### `test_r8_b2_po_uklidu_nezustane_okno_bez_klice_2026_11_06`

**ID:** `SYMBOL-9c260c4c319f933b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_b2_rate_limit_okno_ke_klici_2026_11_06.py:50–56`

```python
def test_r8_b2_po_uklidu_nezustane_okno_bez_klice_2026_11_06(cisty):
```

**Účel:** Hlídá, že po úklidu nezůstane v paměti okno klíče, který už neexistuje.

**Vstupy:** Fixture `cisty`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `_check` pro klíč s oknem 60 s, posune hodiny o 61 s a provede úklid. `_buckets` musí být prázdné a `_okno_klice` (pokud modul atribut má) také.

**Vedlejší účinky:** Stav omezovače v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py`

Soubor má 174 řádků (SHA-256 obsahu v LF `920f3a0ede7c6b4b23a29e599a4b839ae1f523e01ac56b11ee936ae4cb884f40`) a přidal ho commit `66685f65e` (9. 11. 2026). Hlídá obnovu zapomenutého hesla správcem na serveru bez pošty: správce spustí příkaz, dostane do terminálu jednorázový kód s krátkou platností a předá uživateli odkaz; heslo si uživatel nastaví sám přes existující `POST /api/v1/auth/reset-password`. Testy hlídají otisk kódu v databázi, platnost a její rozsah, zneplatnění starších kódů, audit bez kódu, celý průchod endpointem, chybu pro neexistující a neaktivní účet a text pro správce. Commit `0cc18ceba` (10. 11. 2026) změnil výchozí platnost na 60 minut. Konstanta modulu: `NOVE_HESLO` (syntetické heslo). Testů: 9, po rozepsání parametrizace 12 případů; definic na stránce: 10.

**Platnost:** Testový kód repozitáře od `66685f65e` (9. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-d3bf79236306e197"></a>
### `_tokeny`

**ID:** `SYMBOL-d3bf79236306e197` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:32–35`

```python
async def _tokeny(db, user_id):
```

**Účel:** Pomocná funkce vrátí všechny kódy obnovy hesla uživatele z databáze.

**Vstupy:** `db`; `user_id`.

**Výstup:** Seznam objektů `PasswordResetToken`.

**Postup:** Dotaz `select(PasswordResetToken).where(PasswordResetToken.user_id == user_id)`, `scalars().all()`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy výdeje kódu.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-124ed89cc27f2192"></a>
### `test_vyda_kod_jen_jako_otisk_s_kratkou_platnosti_2026_11_09`

**ID:** `SYMBOL-124ed89cc27f2192` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:39–47`

```python
async def test_vyda_kod_jen_jako_otisk_s_kratkou_platnosti_2026_11_09(db, test_user):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že správcovský příkaz vydá dlouhý kód s výchozí platností 60 minut a do databáze uloží jen jeho otisk.

**Vstupy:** Fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `test_user` (testovací uživatel založený přímo v databázi).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `reset_heslo.vydej_kod` s e-mailem testovacího uživatele a pevným časem `ted`. Výsledek musí nést `user_id` uživatele, kód dlouhý aspoň 64 znaků a `plati_do` = `ted` + 60 minut. V databázi musí být právě jeden záznam, jehož `token` je `hash_token(kód)` (ne kód sám) a `used` je `False`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-8dd85a6f89a6ff6f"></a>
### `test_starsi_kody_zneplatni_a_audit_bez_kodu_2026_11_09`

**ID:** `SYMBOL-8dd85a6f89a6ff6f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:51–65`

```python
async def test_starsi_kody_zneplatni_a_audit_bez_kodu_2026_11_09(db, test_user):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že nový kód zneplatní starší a že audit nenese kód ani e-mail.

**Vstupy:** Fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `test_user` (testovací uživatel založený přímo v databázi).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vydá první kód s výchozí platností a druhý pro tentýž e-mail velkými písmeny s platností 15 minut. Druhý výdej musí hlásit jeden zneplatněný předchozí kód; první kód má v databázi `used` `True`, druhý `False`. Záznamy auditu akce `AKCE_AUDITU` uživatele musí být dva, žádný nesmí v `new_value` obsahovat kód ani e-mail a hodnoty `platnost_minut` musí být 15 a 60.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-be6f24da736ecdd3"></a>
### `test_cely_pruchod_pres_existujici_endpoint_2026_11_09`

**ID:** `SYMBOL-be6f24da736ecdd3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:69–83`

```python
async def test_cely_pruchod_pres_existujici_endpoint_2026_11_09(client, db, test_user):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá celý průchod: kód od správce nastaví nové heslo přes existující endpoint, zruší stará sezení a podruhé neplatí.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `test_user` (testovací uživatel založený přímo v databázi).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uloží uživateli obnovovací token sezení s platností 7 dní a vydá kód. `POST /api/v1/auth/reset-password` s kódem a novým heslem z konstanty `NOVE_HESLO` musí mít stav 200; nové heslo musí sedět na otisk v databázi a všechna sezení uživatele musí být zrušená (`is_revoked`). Druhý pokus s týmž kódem musí mít stav 400.

**Vedlejší účinky:** Zápis do testovací databáze (heslo, sezení, kód).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-2cfefbe59e220685"></a>
### `test_prosly_kod_neplati_2026_11_09`

**ID:** `SYMBOL-2cfefbe59e220685` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:87–91`

```python
async def test_prosly_kod_neplati_2026_11_09(client, db, test_user):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že kód po uplynutí platnosti nastavit heslo nedovolí.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `test_user` (testovací uživatel založený přímo v databázi).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vydá kód s platností 5 minut a časem `ted` o 10 minut v minulosti (kód je tedy prošlý). `POST /api/v1/auth/reset-password` s ním musí mít stav 400.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-7810c00264e53849"></a>
### `test_neexistujici_a_deaktivovany_ucet_bez_kodu_2026_11_09`

**ID:** `SYMBOL-7810c00264e53849` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:95–106`

```python
async def test_neexistujici_a_deaktivovany_ucet_bez_kodu_2026_11_09(db, test_user):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že pro neexistující a deaktivovaný účet příkaz skončí chybou a žádný kód nevydá.

**Vstupy:** Fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `test_user` (testovací uživatel založený přímo v databázi).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `vydej_kod` s neexistující adresou musí vyhodit `ResetHeslaChyba` s `kod` 2. Pak založí neaktivní účet; `vydej_kod` pro něj musí vyhodit `ResetHeslaChyba` s `kod` 3 a v databázi pro něj nesmí být žádný kód.

**Vedlejší účinky:** Zápis do testovací databáze (neaktivní účet).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-24534cb476c2c1ca"></a>
### `test_r3_vychozi_platnost_60_minut_rozsah_beze_zmeny_2026_11_10`

**ID:** `SYMBOL-24534cb476c2c1ca` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:109–112`

```python
def test_r3_vychozi_platnost_60_minut_rozsah_beze_zmeny_2026_11_10():
```

**Účel:** Hlídá podle docstringu rozhodnutí majitele z 10. 11. 2026: výchozí platnost kódu 60 minut, rozsah 5 až 120 minut zůstává.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `PLATNOST_VYCHOZI_MIN` musí být 60 a dvojice (`PLATNOST_MIN_MIN`, `PLATNOST_MAX_MIN`) musí být (5, 120).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bb0062fbe4e80bd4"></a>
### `test_platnost_mimo_rozsah_stop_2026_11_09`

**ID:** `SYMBOL-bb0062fbe4e80bd4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:116–120`

```python
def test_platnost_mimo_rozsah_stop_2026_11_09(minuty):
```

**Dekorátory:** `@pytest.mark.parametrize("minuty", [0, 4, 121, 1440])`

**Účel:** Hlídá, že platnost mimo povolený rozsah příkaz zastaví.

**Vstupy:** Parametr `minuty`: 0, 4, 121 a 1 440.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `over_platnost(minuty)` musí vyhodit `ResetHeslaChyba` s `kod` 2 a `main` s vymyšlenou adresou a volbou `--platnost-minut` musí vrátit 2.

**Vedlejší účinky:** Žádné (příkaz skončí před přístupem k databázi).

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-eb55709773ad35ca"></a>
### `test_vypis_pro_spravce_nese_odkazy_2026_11_09`

**ID:** `SYMBOL-eb55709773ad35ca` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:123–131`

```python
def test_vypis_pro_spravce_nese_odkazy_2026_11_09():
```

**Účel:** Hlídá text, který příkaz vypíše správci: odkaz na webovou stránku obnovy, odkaz do aplikace, platnost a upozornění na jednorázovost.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Sestaví `VydanyKod` se syntetickým kódem a pevnou platností. `text_pro_spravce` s vymyšlenou veřejnou adresou serveru musí obsahovat odkaz na stránku `reset-password` s kódem, odkaz do aplikace (vlastní schéma) s kódem, čas platnosti ve tvaru UTC a slovo „JEDNOU“. Bez veřejné adresy nesmí text obsahovat žádný webový odkaz, odkaz do aplikace ale ano.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-eba81e355e6586b3"></a>
### `test_prikaz_vypise_kod_jen_do_terminalu_2026_11_09`

**ID:** `SYMBOL-eba81e355e6586b3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_p1_reset_hesla_spravcem_2026_11_09.py:135–174`

```python
async def test_prikaz_vypise_kod_jen_do_terminalu_2026_11_09(committed_db, capsys, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá podle docstringu skutečný vstup příkazu s vlastním spojením do databáze: kód se vypíše jen do terminálu a log nese jen uživatele a platnost.

**Vstupy:** Fixture `committed_db` ze společného conftestu (relace testovací databáze se skutečným potvrzováním změn, ne jen v transakci testu), vestavěná `capsys` a `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořená třída `_Log` zachytává volání `info` (událost a pojmenované argumenty) a pro ostatní metody vrací anonymní funkci, která nic nedělá; `utils.logging.get_logger` se nahradí funkcí, která ji vrací. Test založí a potvrdí účet. `_main_async` s jeho adresou a platností 20 minut musí vrátit 0; kód vyčtený ze zachyceného výstupu (za odkazem do aplikace) musí mít otisk rovný uloženému `token`, výstup musí obsahovat „Plati do:“. Událost logu `password_reset.admin_code_issued` musí být právě jedna s `user_id` účtu a zachycený log nesmí obsahovat kód ani místní část adresy. `_main_async` s neexistující adresou musí vrátit 2 a vypsat „STOP:“. V bloku `finally` vrátí rozpracovanou transakci a smaže audit, kódy a účet.

**Vedlejší účinky:** Potvrzený zápis do testovací databáze, na konci smazaný; dočasná náhrada získání loggeru.

**Chyby a meze:** Když úklid v `finally` selže, zůstanou řádky v testovací databázi. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.
