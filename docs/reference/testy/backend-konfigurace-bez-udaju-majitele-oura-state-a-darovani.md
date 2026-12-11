# Testy backendu: konfigurace bez údajů majitele, podepsaný state Oura, Oura bez nastavení a darování

[Reference](../README.md) · [Konfigurace serveru](../backend/zivotni-cyklus.md#symbol-5bbae51ccda0a80e) · [Kontakt](../backend/kontakt-a-adresy.md#symbol-c296282867bec0f6) · [Hlášení pádů](../backend/hlaseni-padu.md#symbol-d5ade1ccaa947e0b) · [Obnova hesla](../backend/autentizace.md#symbol-1d7dba0482fbe664) · [Výzkumný export](../backend/model-b-m0.md#symbol-5093034361306cf7) · [Darování: věková pásma](../backend/darovani-udaje-a-ucely.md#symbol-7fda0f96a5b77f86) · [Darování: nastavení](../backend/darovani-dat-modely.md#symbol-71a24ec6236f3cf1) · [Převod jednotek](../backend/glykemicka-knihovna.md#symbol-19f176d2cde89553) · [Router Oura](../backend/oura-router.md#symbol-d3d3600043e1df4f) · [Konfigurace Oura](../backend/oura-provider-auth.md#symbol-92d906000f68b0ca)

Devět testových modulů backendu z 27. 10. až 5. 11. 2026 hlídá konfiguraci serveru, kterou si každý provozuje sám. Vzorový `.env.example` zná všechna pole a nenese tajemství, výchozí hodnoty neobsahují údaje ani server majitele, účty výzkumného exportu nejsou v kódu napevno a darování dat má výchozí interval jeden den a zůstává vypnuté. Dále záložní podepsaný `state` přihlášení Oura, chování Oura bez nastavení na serveru, jedna konstanta převodu jednotek glykémie, strážce češtiny v anglickém reportu a diagnostika spojení v conftestu. Test převodu glykémie stránka jen popisuje; e-maily, adresy, hesla, klíče a hodnoty ze zdroje neuvádí.

Stránka popisuje 77 definic 9 modulů s 81 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Karty jsou definice modulu a metody tříd; vnořené funkce, vnořené třídy a anonymní funkce jsou součástí karty rodiče a konstanty modulů popisuje úvod oddílu souboru. Seznamy případů parametrizace jsou v dekorátorech zkrácené na počet. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_env_example_ma_vsechna_pole_settings_2026_10_28.py`

Soubor má 73 řádků (SHA-256 obsahu v LF `d7876741f5556865775b0ffe4eb8573dc6002c64583d9de613bf065dd789558b`). Přidal ho commit `0549c00df` (27. 10. 2026), později ho upravil commit `59f6a6623` (13. 11. 2026). Hlídá vzorový soubor `.env.example` v kořeni repozitáře: zná každé pole konfigurace `config.Settings` (i zakomentovaným řádkem), tajemství v něm nemají skutečnou hodnotu a zrušený přepínač oprávnění v něm není. Skutečný `.env` test nečte. Před importem konfigurace modul nastaví testovací proměnné prostředí pro databázi, klíč JWT, heslo správce a prostředí (hodnoty se zde neuvádějí), aby šel spustit i bez conftestu. Konstanty modulu: `ROOT`, `EXAMPLE` (cesta k vzorovému souboru) a regulární výrazy `_RADEK` a `_TAJEMSTVI`. Definic: 6, z toho 4 testy; testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`. Vzorový soubor `.env.example` v kořeni repozitáře je šablona konfigurace, ne součást vydání; od revize `1dae80729` se v něm změnil jen komentář.

<a id="symbol-9b94a2fc05cc30d3"></a>
### `_env_nazvy`

**ID:** `SYMBOL-9b94a2fc05cc30d3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_env_example_ma_vsechna_pole_settings_2026_10_28.py:32–37`

```python
def _env_nazvy() -> dict[str, str]:
```

**Účel:** Sestaví jména proměnných prostředí všech polí konfigurace `config.Settings`.

**Vstupy:** Bez parametrů; čte `Settings.model_fields`.

**Výstup:** Slovník: jméno proměnné velkými písmeny → jméno pole.

**Postup:** U každého pole vezme textový `validation_alias`, jinak jméno pole, a převede na velká písmena.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_kazde_pole_settings_ma_radek_v_example_2026_10_28` a `test_tajemstvi_bez_skutecne_hodnoty_2026_10_28`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-4859c9f68e453c40"></a>
### `_example`

**ID:** `SYMBOL-4859c9f68e453c40` · **Druh:** funkce · **Zdroj:** `backend/tests/test_env_example_ma_vsechna_pole_settings_2026_10_28.py:40–47`

```python
def _example() -> dict[str, list[str]]:
```

**Účel:** Přečte vzorový soubor `.env.example` v kořeni repozitáře a vrátí jeho klíče s hodnotami.

**Vstupy:** Bez parametrů; konstanta `EXAMPLE` a regulární výraz `_RADEK`.

**Výstup:** Slovník: klíč → seznam hodnot (klíč se může opakovat).

**Postup:** Každý řádek tvaru `KLIC=hodnota` porovná s `_RADEK`, který bere i zakomentovaný řádek `# KLIC=`; z hodnoty odřízne komentář za `#` a okraje.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor vyvolá výjimku čtení.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-7d08972209e0fbcd"></a>
### `test_example_existuje_v_koreni_2026_10_28`

**ID:** `SYMBOL-7d08972209e0fbcd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_env_example_ma_vsechna_pole_settings_2026_10_28.py:50–51`

```python
def test_example_existuje_v_koreni_2026_10_28():
```

**Účel:** Hlídá, že vzorový soubor `.env.example` je v kořeni repozitáře.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ověří `EXAMPLE.is_file()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-42b0c95201016ed4"></a>
### `test_kazde_pole_settings_ma_radek_v_example_2026_10_28`

**ID:** `SYMBOL-42b0c95201016ed4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_env_example_ma_vsechna_pole_settings_2026_10_28.py:54–57`

```python
def test_kazde_pole_settings_ma_radek_v_example_2026_10_28():
```

**Účel:** Hlídá, že `.env.example` zná každé pole konfigurace serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Porovná jména z `_env_nazvy` s klíči z `_example`; seznam chybějících musí být prázdný. Podle docstringu stačí i zakomentovaný řádek, který znamená výchozí hodnotu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte jen vzorový soubor, skutečný `.env` ne. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-21c386a141a30683"></a>
### `test_tajemstvi_bez_skutecne_hodnoty_2026_10_28`

**ID:** `SYMBOL-21c386a141a30683` · **Druh:** funkce · **Zdroj:** `backend/tests/test_env_example_ma_vsechna_pole_settings_2026_10_28.py:60–69`

```python
def test_tajemstvi_bez_skutecne_hodnoty_2026_10_28():
```

**Účel:** Hlídá, že tajemství ve vzorovém souboru nemají skutečnou hodnotu.

**Vstupy:** Bez parametrů; regulární výraz `_TAJEMSTVI` (jména se `SECRET`, `PASSWORD` nebo koncovkou `_KEY`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každé jméno pole, které odpovídá `_TAJEMSTVI`, projde jeho hodnoty v `.env.example`. Hodnota musí být prázdná nebo začínat `CHANGE_ME`. Komentář nad výrazem uvádí, že adresa schránky darování od 13. 11. 2026 mezi tajemství nepatří.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-44ccd02f9efe4714"></a>
### `test_zruseny_entitlements_flag_neni_v_example_2026_10_28`

**ID:** `SYMBOL-44ccd02f9efe4714` · **Druh:** funkce · **Zdroj:** `backend/tests/test_env_example_ma_vsechna_pole_settings_2026_10_28.py:72–73`

```python
def test_zruseny_entitlements_flag_neni_v_example_2026_10_28():
```

**Účel:** Hlídá, že zrušený přepínač `ENTITLEMENTS_ENFORCED` už ve vzorovém souboru není.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ověří, že klíč chybí ve výsledku `_example`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py`

Soubor má 150 řádků (SHA-256 obsahu v LF `e637dce71672c94fa113bd46103084565dddb4d0bdd46927c58a3793ac181abb`). Přidal ho commit `9c3f65a31` (28. 10. 2026), později ho upravil commit `3c63b15df` (3. 11. 2026). Hlídá, že server nemá jako výchozí hodnoty osobní údaje ani server majitele: provozní kód bez domény, poskytovatele SMTP a e-mailu majitele, prázdné výchozí hodnoty kontaktu, SMTP, adresáta hlášení pádů a veřejné adresy serveru. Prázdná hodnota podle docstringu znamená vypnutou funkci s vysvětlením: hlášení pádu bez adresáta vrátí 200 se zprávou, e-mail obnovy hesla bez veřejné adresy nese jen kód a odkaz aplikace a kontakt bez konfigurace řekne proč. Údaje majitele jsou v testech jen jako osolené otisky z pomocného modulu `tests/_otisky_majitele.py` (konstanta `_VLASTNI_HODNOTY`); do hlášek selhání se nepíšou. Definic: 9, z toho 8 testů; testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-131278d91e0911d1"></a>
### `_kod_bez_komentaru`

**ID:** `SYMBOL-131278d91e0911d1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:28–33`

```python
def _kod_bez_komentaru(text: str) -> str:
```

**Účel:** Hrubě odstraní z textu Pythonu docstringy a řádky komentářů.

**Vstupy:** `text`: zdrojový text.

**Výstup:** Text bez trojitých uvozovek s obsahem a bez řádků začínajících `#`.

**Postup:** Regulárním výrazem vymaže bloky v trojitých uvozovkách a vynechá řádky, které po odsazení začínají `#`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Komentář za kódem na témže řádku nechá; jde o hrubý filtr.

**Volající a návaznosti:** `test_backend_kod_nema_vychozi_udaje_majitele_2026_10_28`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-394a2980a7453c30"></a>
### `test_backend_kod_nema_vychozi_udaje_majitele_2026_10_28`

**ID:** `SYMBOL-394a2980a7453c30` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:36–51`

```python
def test_backend_kod_nema_vychozi_udaje_majitele_2026_10_28():
```

**Účel:** Hlídá, že provozní kód backendu nemá jako výchozí hodnotu doménu, poskytovatele SMTP ani e-mail majitele.

**Vstupy:** Bez parametrů; konstanta `_VLASTNI_HODNOTY` (osolené otisky z pomocného modulu `tests/_otisky_majitele.py`, hodnoty v testu nejsou).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projde soubory `.py` v kořeni backendu a ve složkách `routers`, `services`, `repositories`, `models`, `utils`, `tasks`, `middleware`, `schemas` a `scripts` (bez `__pycache__`). Každý řádek kódu bez komentářů porovná funkcí `najdi` pomocného modulu s otisky. Do hlášky selhání zapíše jen soubor, řádek a druh údaje, ne obsah řádku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-375f22653b397c95"></a>
### `test_vychozi_hodnoty_jsou_prazdne_2026_10_28`

**ID:** `SYMBOL-375f22653b397c95` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:54–64`

```python
def test_vychozi_hodnoty_jsou_prazdne_2026_10_28():
```

**Účel:** Hlídá prázdné výchozí hodnoty kontaktu, SMTP, adresáta hlášení pádů a veřejné adresy serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pole `support_contact_email` v `Settings` má výchozí prázdný řetězec. Zdroje `routers/crash_report.py` a `routers/password_reset.py` čtou `SMTP_HOST` a `SMTP_FROM` s prázdnou výchozí hodnotou; `crash_report.py` stejně `CRASH_REPORT_EMAIL_TO` a `password_reset.py` `PUBLIC_BASE_URL`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kontrola zdroje je textová. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-aa7a23601e5d04f6"></a>
### `test_crash_bez_adresata_je_vypnuto_2026_10_28`

**ID:** `SYMBOL-aa7a23601e5d04f6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:67–78`

```python
def test_crash_bez_adresata_je_vypnuto_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že e-mail o pádu aplikace je zapnutý jen s adresátem a serverem SMTP.

**Vstupy:** `monkeypatch`; vymyšlené hodnoty SMTP a adresáta v doméně `example`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví modulové konstanty `routers.crash_report`. Bez adresáta vrátí `email_nastaven()` `False`, s adresátem `True` a bez `SMTP_HOST` znovu `False`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ee74855293968769"></a>
### `test_crash_endpoint_bez_emailu_rekne_proc_2026_10_28`

**ID:** `SYMBOL-ee74855293968769` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:82–94`

```python
async def test_crash_endpoint_bez_emailu_rekne_proc_2026_10_28(client, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že hlášení pádu bez nastaveného adresáta vrátí 200 s vysvětlující zprávou a nic neodešle.

**Vstupy:** `client` (testovací aplikace společného conftestu), `monkeypatch`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyprázdní adresáta a funkci odeslání `aiosmtplib.send` nahradí vnořenou funkcí `_zakazano`, která by test shodila. Pošle `POST /api/v1/crash-report` s verzí a krátkou chybou. Odpověď musí mít stav 200 a zprávu `ZPRAVA_BEZ_EMAILU`. Docstring: 200 proto, aby klient hlášení neopakoval.

**Vedlejší účinky:** Žádné mimo testovací aplikaci.

**Chyby a meze:** Odeslání e-mailu test shodí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-90800ea8ae13c0b7"></a>
### `test_version_info_crash_report_email_2026_10_28`

**ID:** `SYMBOL-90800ea8ae13c0b7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:97–102`

```python
def test_version_info_crash_report_email_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že modul `crash_report_email` ve `version-info` je bez adresáta vypnutý.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyprázdní adresáta a ověří, že `server_modules()["crash_report_email"]` je `False`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-24a12440b2dd163f"></a>
### `test_reset_bez_public_base_url_jen_kod_a_custom_scheme_2026_10_28`

**ID:** `SYMBOL-24a12440b2dd163f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:105–122`

```python
def test_reset_bez_public_base_url_jen_kod_a_custom_scheme_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že e-mail pro obnovu hesla bez veřejné adresy serveru nevymýšlí webový odkaz.

**Vstupy:** `monkeypatch`; vymyšlené hodnoty SMTP a příjemce v doméně `example`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví SMTP, vyprázdní `PUBLIC_BASE_URL` a odeslání nahradí vnořenou funkcí `_fake_send`, která zprávu jen zachytí. Spustí `_send_reset_email` přes `asyncio.run`. Tělo zprávy nesmí obsahovat odkaz `https`, musí obsahovat odkaz aplikace `glucobite://reset-password?token=…` s kódem a pokyn k ručnímu zadání kódu.

**Vedlejší účinky:** Žádné; nic se neodesílá.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-c3226e75aee9dc62"></a>
### `test_reset_bez_smtp_host_neodesila_2026_10_28`

**ID:** `SYMBOL-c3226e75aee9dc62` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:125–137`

```python
def test_reset_bez_smtp_host_neodesila_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že bez `SMTP_HOST` se e-mail pro obnovu hesla neodesílá.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyprázdní `SMTP_HOST` a odeslání nahradí vnořenou funkcí `_zakazano`, která by test shodila. `smtp_nastaveno()` musí vrátit `False` a volání `_send_reset_email` musí doběhnout bez odeslání.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Odeslání test shodí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-1358e1e885456438"></a>
### `test_kontakt_bez_konfigurace_rekne_proc_2026_10_28`

**ID:** `SYMBOL-1358e1e885456438` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s1_s2_bez_udaju_majitele_2026_10_28.py:140–150`

```python
async def test_kontakt_bez_konfigurace_rekne_proc_2026_10_28(monkeypatch):
```

**Účel:** Hlídá odpověď endpointu kontaktu, když správce kontakt nenastavil.

**Vstupy:** `monkeypatch`; náhradní uživatel `SimpleNamespace`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyprázdní `settings.support_contact_email` a zavolá funkci `app_kontakt` přímo. Výsledek má `email` `None`, `reason` `not_configured` a větu „Správce serveru nenastavil kontakt.“

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

## Soubor `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py`

Soubor má 91 řádků (SHA-256 obsahu v LF `a77b5adddb6b4dd7899d46dbba1d52e4ab3fb2866fff03e6f1742b64fd2cd06a`). Přidal ho commit `3c63b15df` (3. 11. 2026). Hlídá, že účty osobního výzkumného exportu nejsou v kódu napevno, ale v proměnné `PERSONAL_EXPORT_USER_IDS`: bez konfigurace žádný účet a kontrola manifestu řekne proč, neplatná položka seznamu export zastaví. Druhá část hlídá, že skripty bran `docker/run-full-gate.sh` a `docker/run-k2-gate.sh` nemají cestu projektu ani jméno uživatele majitele. Modul přebírá `NOW`, `_export` a `_subject` z testu hlavičky exportu `test_o147_hlavicka_exportu_2026_09_27`. Konstanty modulu: `BACKEND` a `REPO` (cesty). Definic: 8, z toho 7 testů; testy celkem: 16 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`. Vzorový soubor `.env.example` v kořeni repozitáře je šablona konfigurace, ne součást vydání; od revize `1dae80729` se v něm změnil jen komentář. Skripty bran v `docker/` jsou nástroje repozitáře spouštěné ručně na serveru; od revize `1dae80729` jsou beze změny.

<a id="symbol-1092745c3cd08718"></a>
### `bez_env`

**ID:** `SYMBOL-1092745c3cd08718` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py:29–31`

```python
def bez_env(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixtura, která odstraní proměnnou `PERSONAL_EXPORT_USER_IDS` z prostředí testu.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture`.

**Výstup:** Objekt `monkeypatch`, aby test mohl proměnnou sám nastavit.

**Postup:** Zavolá `delenv` s `raising=False`.

**Vedlejší účinky:** Změna prostředí jen po dobu testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy čtení konfigurace výzkumného exportu.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-6ef700696564ae47"></a>
### `test_d_uzivatel_1_neni_natvrdo_2026_11_03`

**ID:** `SYMBOL-6ef700696564ae47` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py:34–38`

```python
def test_d_uzivatel_1_neni_natvrdo_2026_11_03():
```

**Účel:** Hlídá, že účty osobního výzkumného exportu nejsou v kódu napevno.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `services/research_export_manifest.py` nesmí obsahovat `frozenset({1})`, modul nesmí mít atribut `PERSONAL_EXPORT_USER_IDS` a konstanta `PERSONAL_EXPORT_USER_IDS_ENV` má hodnotu `PERSONAL_EXPORT_USER_IDS`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kontrola zdroje je textová. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ccd70b9df613b358"></a>
### `test_d_bez_konfigurace_nikdo_a_rekne_proc_2026_11_03`

**ID:** `SYMBOL-ccd70b9df613b358` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py:41–46`

```python
def test_d_bez_konfigurace_nikdo_a_rekne_proc_2026_11_03(bez_env, tmp_path):
```

**Účel:** Hlídá, že bez konfigurace nemá osobní výzkumný export žádný účet a kontrola manifestu řekne proč.

**Vstupy:** `bez_env`, `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `personal_export_user_ids()` vrátí prázdnou množinu. Nad vzorovým exportem z pomocné funkce `_export` (modul `test_o147_hlavicka_exportu_2026_09_27`) vyvolá `require_personal_export_manifest` chybu `ResearchExportManifestError` se zprávou, že proměnná není nastavená.

**Vedlejší účinky:** Zápis vzorového exportu do dočasné složky.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-baabe4afaeb9ae49"></a>
### `test_d_s_konfiguraci_dnesni_chovani_2026_11_03`

**ID:** `SYMBOL-baabe4afaeb9ae49` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py:49–57`

```python
def test_d_s_konfiguraci_dnesni_chovani_2026_11_03(bez_env, tmp_path):
```

**Účel:** Hlídá, že s nastaveným účtem se kontrola manifestu chová jako před změnou.

**Vstupy:** `bez_env`, `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví proměnnou na jeden účet. Kontrola vzorového exportu vrátí souhrn s `manifest_version` rovnou `MANIFEST_VERSION`. Export s jiným účtem (`_subject(user_id=2)`) v podsložce vyvolá chybu se zprávou o ověřeném souhlasu.

**Vedlejší účinky:** Zápis vzorových exportů do dočasné složky.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0743f607a8942564"></a>
### `test_d_cteni_cisel_uctu_2026_11_03`

**ID:** `SYMBOL-0743f607a8942564` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py:63–64`

```python
def test_d_cteni_cisel_uctu_2026_11_03(raw, ocekavane):
```

**Dekorátory:** `@pytest.mark.parametrize('raw, ocekavane', [6 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá čtení seznamu čísel účtů z proměnné prostředí.

**Vstupy:** Parametrizace `raw, ocekavane` (šest případů): jedno číslo, čísla s mezerami oddělená čárkou, oddělovač středník, prázdný text, jen mezery a koncové čárky.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `personal_export_user_ids` se slovníkem prostředí a porovná výsledek s očekávanou množinou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-394cfbb8628eae1e"></a>
### `test_d_neplatne_cislo_uctu_je_stop_2026_11_03`

**ID:** `SYMBOL-394cfbb8628eae1e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py:68–74`

```python
def test_d_neplatne_cislo_uctu_je_stop_2026_11_03(bez_env, tmp_path, raw):
```

**Dekorátory:** `@pytest.mark.parametrize('raw', [5 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že neplatná položka seznamu účtů zastaví export a tiše se nevynechá.

**Vstupy:** `bez_env`, `tmp_path`; parametrizace `raw` (pět případů): písmeno, číslo s písmeny, nula, záporné číslo a desetinné číslo.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Čtení seznamu vyvolá `ValueError` se zprávou o neplatném čísle účtu. Po nastavení proměnné vyvolá kontrola manifestu `ResearchExportManifestError` se stejnou zprávou. Docstring: chybějící hodnota není nula.

**Vedlejší účinky:** Zápis vzorového exportu do dočasné složky.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bdb0abde44c11dcf"></a>
### `test_d_env_example_vysvetluje_promennou_2026_11_03`

**ID:** `SYMBOL-bdb0abde44c11dcf` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py:77–80`

```python
def test_d_env_example_vysvetluje_promennou_2026_11_03():
```

**Účel:** Hlídá, že `.env.example` proměnnou vysvětluje.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor musí obsahovat zakomentovaný řádek `# PERSONAL_EXPORT_USER_IDS=` a text „PRAZDNE = nikdo“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-eb6799eee9eae3c3"></a>
### `test_d_brany_g5_k2_bez_cesty_a_jmena_majitele_2026_11_03`

**ID:** `SYMBOL-eb6799eee9eae3c3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_d_konfigurace_misto_majitele_2026_11_03.py:83–91`

```python
def test_d_brany_g5_k2_bez_cesty_a_jmena_majitele_2026_11_03():
```

**Účel:** Hlídá, že skripty bran `docker/run-full-gate.sh` a `docker/run-k2-gate.sh` nemají cestu projektu ani jméno uživatele majitele.

**Vstupy:** Bez parametrů; otisky z `tests/_otisky_majitele.py`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V obou skriptech funkce `najdi` nesmí najít otisk cesty projektu na serveru ani provozního uživatele a skript musí volat `bash ${GB_HOME}/docker/`. Skript plné brány musí měnit vlastníka stavového souboru brány na `${_GB_VLASTNIK}` a vlastníka zjišťovat příkazy `stat` a `id`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_b8_darovani_interval_pasma_2026_11_05.py`

Soubor má 91 řádků (SHA-256 obsahu v LF `083cea3b5d74419a3f5f26b76cbb1fb92735217df4681b39f905f370a3063dfd`). Přidal ho commit `49b2d90b6` (5. 11. 2026). Hlídá výchozí interval darování dat jeden den (model, databáze i migrace 0109, která stávající řádky nemění), věková pásma po pěti letech shodná v kódu a kontraktu `subject.schema.json` a vypnuté darování ve výchozí konfiguraci. Jeden test zapisuje do testovací databáze conftestu. Konstanty modulu: `_BACKEND` a `_MIGRACE` (cesty). Definic: 6, z toho 6 testů; testy celkem: 16 případů. Kontrola specifikace darování ve složce `docs/` je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`. Implementační specifikace v `docs/` je dokumentace repozitáře, ne součást vydání.

<a id="symbol-1bd925c6af0e591e"></a>
### `test_b8_model_server_default_1_den_2026_11_05`

**ID:** `SYMBOL-1bd925c6af0e591e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b8_darovani_interval_pasma_2026_11_05.py:29–34`

```python
def test_b8_model_server_default_1_den_2026_11_05():
```

**Účel:** Hlídá výchozí interval darování dat jeden den v modelu i v databázi.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Sloupec `interval_days` modelu `DonationSettings` má `server_default` „1“ i výchozí hodnotu ORM 1. Komentář uvádí, že před změnou byl `server_default` sedm dní.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a9480caa9488e31e"></a>
### `test_b8_migrace_0109_meni_jen_vychozi_hodnotu_2026_11_05`

**ID:** `SYMBOL-a9480caa9488e31e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b8_darovani_interval_pasma_2026_11_05.py:37–46`

```python
def test_b8_migrace_0109_meni_jen_vychozi_hodnotu_2026_11_05():
```

**Účel:** Hlídá, že migrace 0109 mění jen výchozí hodnotu sloupce a stávající řádky nepřepisuje.

**Vstupy:** Bez parametrů; konstanta `_MIGRACE` (cesta k migraci).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor migrace musí existovat, mít `revision = "0109"` a obsahovat `server_default` „1“ (upgrade) i „7“ (downgrade). V kódu bez komentářů a docstringu nesmí být `UPDATE` ani `op.execute`. Podle docstringu se volba dárce nepřepisuje.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6e161e1d22116952"></a>
### `test_b8_radek_bez_intervalu_dostane_1_den_2026_11_05`

**ID:** `SYMBOL-6e161e1d22116952` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b8_darovani_interval_pasma_2026_11_05.py:50–56`

```python
async def test_b8_radek_bez_intervalu_dostane_1_den_2026_11_05(db, test_user):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že řádek vložený mimo ORM bez intervalu dostane jeden den.

**Vstupy:** `db`, `test_user` (fixtury conftestu). Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vloží surovým SQL řádek `donation_settings` jen s `user_id` a přečte `interval_days`; hodnota musí být 1.

**Vedlejší účinky:** Zápis do testovací databáze v transakci testu.

**Chyby a meze:** Potřebuje testovací PostgreSQL společného conftestu (fixtury `client` a `db`). V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test s dekorátorem `@pytest.mark.asyncio`.

<a id="symbol-5321ba462b651f5d"></a>
### `test_b8_vekova_pasma_po_5_letech_podle_kodu_2026_11_05`

**ID:** `SYMBOL-5321ba462b651f5d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b8_darovani_interval_pasma_2026_11_05.py:63–68`

```python
def test_b8_vekova_pasma_po_5_letech_podle_kodu_2026_11_05(vek, pasmo):
```

**Dekorátory:** `@pytest.mark.parametrize('vek,pasmo', [11 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá věková pásma darování po pěti letech.

**Vstupy:** Parametrizace `vek,pasmo` (11 případů): věky na hranicích pásem od nezletilého po pásmo `70+`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** K pevnému datu 5. 11. 2026 sestaví datum narození o daný počet let dřív a ověří, že `pasmo_veku` vrátí dvojici (pásmo, `None`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ce8de2eb10808ece"></a>
### `test_b8_pasma_kod_kontrakt_shodne_2026_11_05`

**ID:** `SYMBOL-ce8de2eb10808ece` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b8_darovani_interval_pasma_2026_11_05.py:71–81`

```python
def test_b8_pasma_kod_kontrakt_shodne_2026_11_05():
```

**Účel:** Hlídá, že věková pásma v kódu a v kontraktu darování jsou shodná.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výčet `age_band_at_start` ve `contracts/donation/v1/subject.schema.json` se musí rovnat `PASMA_VEKU`. Každé střední pásmo (bez `<18`, `18-24` a `70+`) má rozpětí čtyři roky a začíná násobkem pěti. Komentář: první dospělé pásmo je delší podle rozhodnutí podle kódu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6f0fae350354c17e"></a>
### `test_b8_dokument_darovani_ukazuje_1_den_2026_11_05`

**ID:** `SYMBOL-6f0fae350354c17e` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026)

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_b8_darovani_interval_pasma_2026_11_05.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-0b665b5ae6f9b64b"></a>
### `test_b8_darovani_dal_vypnute_2026_11_05`

**ID:** `SYMBOL-0b665b5ae6f9b64b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b8_darovani_interval_pasma_2026_11_05.py:88–91`

```python
def test_b8_darovani_dal_vypnute_2026_11_05():
```

**Účel:** Hlídá, že darování dat je ve výchozí konfiguraci vypnuté.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výchozí hodnota pole `donation_enabled` v `Settings` musí být `False`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py`

Soubor má 93 řádků (SHA-256 obsahu v LF `a8d3c50a47151e4aabb2defe99f070ca0d8b7ed633c5d2524a8d0fb5f617c851`). Přidal ho commit `10c4a4e3e` (27. 10. 2026). Hlídá jedinou konstantu převodu mezi mg/dL a mmol/L v celém backendu: tentýž objekt v LibreLinkUp, Garmin Connect IQ a darování přes Nightscout, převod hodnot z LibreLinkUp a Dexcom Share naším faktorem a žádný jiný faktor v provozním kódu. Docstring cituje rozhodnutí majitele z 27. 10. 2026. Testy převodu hodnot glykémie stránka podle DK11 jen popisuje; syntetické hodnoty ze zdroje neuvádí. Modul nemá konstanty a databázi nepotřebuje. Definic: 8, z toho 5 testů; testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-f75ae19f68ce28a5"></a>
### `setup_schema`

**ID:** `SYMBOL-f75ae19f68ce28a5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py:26–28`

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

<a id="symbol-2a01b4a356008839"></a>
### `test_jedina_konstanta_je_18_2026_10_27`

**ID:** `SYMBOL-2a01b4a356008839` · **Druh:** funkce · **Zdroj:** `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py:31–33`

```python
def test_jedina_konstanta_je_18_2026_10_27():
```

**Účel:** Hlídá jedinou konstantu převodu mezi mg/dL a mmol/L s hodnotou 18 (DK11: jen popis, bez hodnocení).

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ověří `MGDL_PER_MMOL` v `services/glucose_stats.py` a jeden převod funkcí `mgdl_to_mmol` s absolutní tolerancí `1e-12`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4ce9b028c67d188a"></a>
### `test_vsechny_moduly_pouzivaji_tutez_konstantu_2026_10_27`

**ID:** `SYMBOL-4ce9b028c67d188a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py:36–43`

```python
def test_vsechny_moduly_pouzivaji_tutez_konstantu_2026_10_27():
```

**Účel:** Hlídá, že LibreLinkUp, Garmin Connect IQ a darování přes Nightscout používají tentýž objekt konstanty.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Konstanty v `services.libre_link_up_poller`, `routers.garmin_ciq` a `services.donation.nightscout` musí být identické (`is`) s `glucose_stats.MGDL_PER_MMOL`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a0afb8dc574a1fe7"></a>
### `test_libre_72_mgdl_je_presne_4_0_i_v_jednotce_mmol_2026_10_27`

**ID:** `SYMBOL-a0afb8dc574a1fe7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py:46–59`

```python
def test_libre_72_mgdl_je_presne_4_0_i_v_jednotce_mmol_2026_10_27():
```

**Účel:** Hlídá převod hodnoty z LibreLinkUp naším faktorem (DK11: jen popis, bez hodnocení).

**Vstupy:** Bez parametrů; tři syntetické odpovědi Abbottu.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `_parse_glucose_value` pro uživatele v mg/dL, pro uživatele v mmol/L s doplněnou hodnotou v mg/dL a pro odpověď jen v mmol/L. V prvních dvou případech se hodnota přepočte naším faktorem, ve třetím zůstane hodnota Abbottu. Docstring modulu popisuje okrajový případ, kvůli kterému se konstanty sjednotily.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-62eeb0df395ff307"></a>
### `_CteniDexcom`

**ID:** `SYMBOL-62eeb0df395ff307` · **Druh:** třída · **Zdroj:** `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py:62–67`

```python
class _CteniDexcom:
```

**Účel:** Náhradní čtení z knihovny Dexcom Share s hodnotou v mg/dL a hodnotou mmol/L, kterou by vrátila knihovna.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s atributy `datetime`, `value`, `mmol_l` a `trend_direction`.

**Postup:** Jen nese data.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_dexcom_pocita_z_mgdl_nasim_faktorem_2026_10_27`.

**Čas a životní cyklus:** Jedna instance na čtení.

<a id="symbol-3e8352869e9b293a"></a>
### `_CteniDexcom.__init__`

**ID:** `SYMBOL-3e8352869e9b293a` · **Druh:** metoda · **Zdroj:** `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py:63–67`

```python
def __init__(self, mgdl: int, mmol_z_knihovny: float):
```

**Účel:** Konstruktor náhradního čtení.

**Vstupy:** `mgdl`: hodnota v mg/dL; `mmol_z_knihovny`: zaokrouhlená hodnota knihovny.

**Výstup:** Instance.

**Postup:** Čas nastaví na pět minut před teď (UTC), uloží obě hodnoty a trend `Flat`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_dexcom_pocita_z_mgdl_nasim_faktorem_2026_10_27`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ad087226b6167115"></a>
### `test_dexcom_pocita_z_mgdl_nasim_faktorem_2026_10_27`

**ID:** `SYMBOL-ad087226b6167115` · **Druh:** funkce · **Zdroj:** `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py:70–79`

```python
def test_dexcom_pocita_z_mgdl_nasim_faktorem_2026_10_27():
```

**Účel:** Hlídá, že Dexcom Share počítá hodnotu v mmol/L z mg/dL naším faktorem, ne zaokrouhlenou hodnotu knihovny (DK11: jen popis, bez hodnocení).

**Vstupy:** Bez parametrů; dvě instance `_CteniDexcom`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `DexcomShareService._readings_to_items` a porovná hodnoty položek s podílem mg/dL a faktoru 18 bez zaokrouhlení. Komentář: stejně jako mobil.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-db74e4807459dcbe"></a>
### `test_zadne_vlastni_osmnactky_v_kodu_2026_10_27`

**ID:** `SYMBOL-db74e4807459dcbe` · **Druh:** funkce · **Zdroj:** `backend/tests/test_jedna_konstanta_prevodu_glukozy_2026_10_27.py:82–93`

```python
def test_zadne_vlastni_osmnactky_v_kodu_2026_10_27():
```

**Účel:** Hlídá, že provozní kód backendu nemá jiný faktor převodu než import z `glucose_stats`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projde soubory `.py` ve složkách `services`, `routers`, `tasks`, `utils` a `schemas` a v kódu bez komentáře za `#` hledá regulárním výrazem čtyři starší podoby faktoru. Seznam nálezů musí být prázdný.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_oura_podepsany_state_2026_10_28.py`

Soubor má 100 řádků (SHA-256 obsahu v LF `7b555f139d15036996da92b927eac306914de03ced1f2133528a799f63de2b5e`). Přidal ho commit `0549c00df` (27. 10. 2026). Hlídá záložní `state` přihlášení Oura bez databáze: je podepsaný (klíč odvozený z tajemství JWT, bez nového tajemství), projde i po restartu procesu, jde použít jen jednou, platí deset minut a upravený nebo nesmyslný `state` se odmítne. Docstring: dřív byla záloha slovník v paměti procesu, takže se po restartu nebo na jiném workeru rozdělané přihlášení ztratilo. Databáze se nepoužije. Modul nemá konstanty. Definic: 14, z toho 8 testů; testy celkem: 16 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-5dbd2c0afb0415e0"></a>
### `_cisto`

**ID:** `SYMBOL-5dbd2c0afb0415e0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:21–24`

```python
def _cisto():
```

**Dekorátory:** `@pytest.fixture(autouse=True)`

**Účel:** Fixtura, která před testem a po něm vyprázdní paměť spotřebovaných podpisů `_spotrebovane_podpisy` routeru Oura.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture(autouse=True)`.

**Výstup:** Generátor bez hodnoty.

**Postup:** Zavolá `clear()`, předá řízení testu a znovu `clear()`.

**Vedlejší účinky:** Změna paměti modulu `routers.oura`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest automaticky u každého testu modulu.

**Čas a životní cyklus:** Kolem každého testu.

<a id="symbol-7369c7ae9032e0d3"></a>
### `_RozbitaDB`

**ID:** `SYMBOL-7369c7ae9032e0d3` · **Druh:** třída · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:27–38`

```python
class _RozbitaDB:
```

**Účel:** Náhradní session, která se chová jako databáze bez tabulky `oauth_states`.

**Vstupy:** Bez parametrů.

**Výstup:** Objekt s metodami `execute`, `commit`, `rollback` a `add`.

**Postup:** Všechny metody kromě `rollback` vyvolají `RuntimeError`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečnou session.

**Volající a návaznosti:** `test_zaloha_pri_rozbite_db_je_podepsana_2026_10_28`.

**Čas a životní cyklus:** Jedna instance na volání.

<a id="symbol-e12a2f38dcb335da"></a>
### `_RozbitaDB.execute`

**ID:** `SYMBOL-e12a2f38dcb335da` · **Druh:** metoda · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:28–29`

```python
async def execute(self, *a, **kw):
```

**Účel:** Napodobí chybějící tabulku.

**Vstupy:** Libovolné argumenty.

**Výstup:** Nevrací; vyvolá výjimku.

**Postup:** Vyvolá `RuntimeError` s textem, že relace `oauth_states` neexistuje.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vždy výjimka.

**Volající a návaznosti:** Kód routeru Oura v testu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-c1f5e66cb62c6f8d"></a>
### `_RozbitaDB.commit`

**ID:** `SYMBOL-c1f5e66cb62c6f8d` · **Druh:** metoda · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:31–32`

```python
async def commit(self):
```

**Účel:** Napodobí nedostupnou databázi při potvrzení.

**Vstupy:** Bez parametrů.

**Výstup:** Nevrací; vyvolá výjimku.

**Postup:** Vyvolá `RuntimeError`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vždy výjimka.

**Volající a návaznosti:** Kód routeru Oura v testu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-240b4b4db473ae33"></a>
### `_RozbitaDB.rollback`

**ID:** `SYMBOL-240b4b4db473ae33` · **Druh:** metoda · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:34–35`

```python
async def rollback(self):
```

**Účel:** Vrácení transakce, které projde.

**Vstupy:** Bez parametrů.

**Výstup:** `None`.

**Postup:** Nic nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Kód routeru Oura v testu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-616146d17dfb8b60"></a>
### `_RozbitaDB.add`

**ID:** `SYMBOL-616146d17dfb8b60` · **Druh:** metoda · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:37–38`

```python
def add(self, *a, **kw):
```

**Účel:** Napodobí nedostupnou databázi při přidání objektu.

**Vstupy:** Libovolné argumenty.

**Výstup:** Nevrací; vyvolá výjimku.

**Postup:** Vyvolá `RuntimeError`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vždy výjimka.

**Volající a návaznosti:** Kód routeru Oura v testu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-11b60bdad9aec5ef"></a>
### `test_dict_v_pameti_uz_neni_2026_10_28`

**ID:** `SYMBOL-11b60bdad9aec5ef` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:41–43`

```python
def test_dict_v_pameti_uz_neni_2026_10_28():
```

**Účel:** Hlídá, že záloha stavu přihlášení Oura už není slovník v paměti procesu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Modul `routers.oura` nesmí mít atributy `_pending_states` ani `_create_state_in_memory`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d589fd887b43940a"></a>
### `test_platny_state_projde_i_po_restartu_2026_10_28`

**ID:** `SYMBOL-d589fd887b43940a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:46–50`

```python
def test_platny_state_projde_i_po_restartu_2026_10_28():
```

**Účel:** Hlídá, že platný podepsaný `state` projde i po vyprázdnění paměti procesu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_create_state_signed` vytvoří `state` s předponou `s1.` a pěti částmi oddělenými tečkou. Po vyprázdnění `_spotrebovane_podpisy` (napodobení restartu nebo jiného workeru) vrátí `_pop_state_user_id_signed` původní číslo uživatele.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d5c8e80f1e35c8e4"></a>
### `test_state_jde_pouzit_jen_jednou_2026_10_28`

**ID:** `SYMBOL-d5c8e80f1e35c8e4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:53–56`

```python
def test_state_jde_pouzit_jen_jednou_2026_10_28():
```

**Účel:** Hlídá jednorázovost podepsaného `state` v témže procesu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** První volání `_pop_state_user_id_signed` vrátí číslo uživatele, druhé `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a9abbcc4468430b4"></a>
### `test_podvrzeny_state_odmitnut_2026_10_28`

**ID:** `SYMBOL-a9abbcc4468430b4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:60–72`

```python
def test_podvrzeny_state_odmitnut_2026_10_28(uprava):
```

**Dekorátory:** `@pytest.mark.parametrize('uprava', [5 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá odmítnutí upraveného `state`.

**Vstupy:** Parametrizace `uprava` (pět případů): jiný uživatel, jiná platnost, změněný nonce, změněný podpis a jiná předpona.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Rozdělí platný `state` na pět částí, změní jednu z nich a složí zpět. `_pop_state_user_id_signed` musí vrátit `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-37b1005cd569c778"></a>
### `test_nesmyslny_state_odmitnut_2026_10_28`

**ID:** `SYMBOL-37b1005cd569c778` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:78–79`

```python
def test_nesmyslny_state_odmitnut_2026_10_28(nesmysl):
```

**Dekorátory:** `@pytest.mark.parametrize('nesmysl', [5 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá odmítnutí `state`, který nemá správný tvar.

**Vstupy:** Parametrizace `nesmysl` (pět případů): prázdný text, dlouhý text bez teček, nečíselné části, méně částí a nečíselná platnost.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_pop_state_user_id_signed` musí vrátit `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f493b3043627b4bc"></a>
### `test_prosly_state_odmitnut_2026_10_28`

**ID:** `SYMBOL-f493b3043627b4bc` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:82–86`

```python
def test_prosly_state_odmitnut_2026_10_28():
```

**Účel:** Hlídá platnost podepsaného `state` deset minut.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `state` vytvořený před 11 minutami se odmítne, `state` vytvořený před 9 minutami projde.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b987f5050c168a34"></a>
### `test_jine_jwt_tajemstvi_podpis_neuzna_2026_10_28`

**ID:** `SYMBOL-b987f5050c168a34` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:89–92`

```python
def test_jine_jwt_tajemstvi_podpis_neuzna_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že podpis závisí na tajemství JWT serveru.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po změně `settings.jwt_secret_key` se dříve vytvořený `state` odmítne. Docstring modulu: klíč se odvozuje z tajemství JWT, nové tajemství nevzniká.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-de01ff5976024b3e"></a>
### `test_zaloha_pri_rozbite_db_je_podepsana_2026_10_28`

**ID:** `SYMBOL-de01ff5976024b3e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_podepsany_state_2026_10_28.py:95–100`

```python
async def test_zaloha_pri_rozbite_db_je_podepsana_2026_10_28():
```

**Účel:** Hlídá, že při nedostupné databázi router vydá podepsaný `state` a ten jde použít jen jednou.

**Vstupy:** Bez parametrů; `_RozbitaDB`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_create_state` vrátí `state` s předponou `s1.`. Po vyprázdnění paměti podpisů vrátí `_pop_state_user_id` číslo uživatele, další volání `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

## Soubor `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py`

Soubor má 137 řádků (SHA-256 obsahu v LF `2731734ba983989cdc47c22141255693675d28f2eb1e71c76a5a3ee2e99eca9c`). Přidal ho commit `0549c00df` (27. 10. 2026). Hlídá chování routeru Oura, když server nemá nastavené klientské ID a tajemství: přihlášení a synchronizace vrátí 503 s kódem `oura_not_configured`, návrat z přihlášení `state` nespotřebuje, stav endpointu řekne `configured` a odpojení i stav fungují dál. Stav konfigurace se shoduje s modulem `oura` ve `version-info`. Endpointy se volají přímo nad náhradními session; databáze se nepoužije. Konstanta modulu: `UZIVATEL` (náhradní uživatel). Definic: 14, z toho 8 testů; testy celkem: 11 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-5da08c08e54eb283"></a>
### `_nastav`

**ID:** `SYMBOL-5da08c08e54eb283` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:24–26`

```python
def _nastav(monkeypatch, client_id: str, secret: str) -> None:
```

**Účel:** Nastaví testu klientské ID a tajemství Oura v konfiguraci.

**Vstupy:** `monkeypatch`, `client_id`, `secret`.

**Výstup:** `None`.

**Postup:** Nastaví `settings.oura_client_id` a `settings.oura_client_secret`.

**Vedlejší účinky:** Změna konfigurace jen po dobu testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-45faebf5c158409d"></a>
### `_DB`

**ID:** `SYMBOL-45faebf5c158409d` · **Druh:** třída · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:29–36`

```python
class _DB:
```

**Účel:** Náhradní session bez tokenu Oura.

**Vstupy:** Bez parametrů.

**Výstup:** Objekt s metodami `execute` a `rollback`.

**Postup:** Viz metody.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečnou session.

**Volající a návaznosti:** Testy endpointů Oura.

**Čas a životní cyklus:** Jedna instance na volání.

<a id="symbol-ef31210e12a49abc"></a>
### `_DB.execute`

**ID:** `SYMBOL-ef31210e12a49abc` · **Druh:** metoda · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:32–33`

```python
async def execute(self, *a, **kw):
```

**Účel:** Vrátí výsledek dotazu bez tokenu.

**Vstupy:** Libovolné argumenty.

**Výstup:** Objekt, jehož `scalar()` vrátí `None`.

**Postup:** Sestaví `SimpleNamespace` s anonymní funkcí `scalar`, která je součástí této karty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Endpointy Oura v testu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-4747861953a5c2c4"></a>
### `_DB.rollback`

**ID:** `SYMBOL-4747861953a5c2c4` · **Druh:** metoda · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:35–36`

```python
async def rollback(self):
```

**Účel:** Vrácení transakce, které projde.

**Vstupy:** Bez parametrů.

**Výstup:** `None`.

**Postup:** Nic nedělá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Endpointy Oura v testu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-8616b45d18269b92"></a>
### `_DBsTokenem`

**ID:** `SYMBOL-8616b45d18269b92` · **Druh:** třída · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:39–41`

```python
class _DBsTokenem(_DB):
```

**Účel:** Náhradní session, ve které uživatel token Oura má.

**Vstupy:** Bez parametrů.

**Výstup:** Podtřída `_DB`.

**Postup:** Přepíše jen `execute`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečnou session.

**Volající a návaznosti:** `test_sync_if_stale_bez_konfigurace_200_s_duvodem_2026_10_28`.

**Čas a životní cyklus:** Jedna instance na volání.

<a id="symbol-3aab24e9bf59851b"></a>
### `_DBsTokenem.execute`

**ID:** `SYMBOL-3aab24e9bf59851b` · **Druh:** metoda · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:40–41`

```python
async def execute(self, *a, **kw):
```

**Účel:** Vrátí výsledek dotazu s nalezeným tokenem.

**Vstupy:** Libovolné argumenty.

**Výstup:** Objekt, jehož `scalar()` vrátí nenulové číslo.

**Postup:** Sestaví `SimpleNamespace` s anonymní funkcí `scalar`, která je součástí této karty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Endpointy Oura v testu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-ebe171810490d886"></a>
### `test_konfigurace_sedi_s_version_info_2026_10_28`

**ID:** `SYMBOL-ebe171810490d886` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:47–50`

```python
def test_konfigurace_sedi_s_version_info_2026_10_28(monkeypatch, cid, sec, cekam):
```

**Dekorátory:** `@pytest.mark.parametrize('cid, sec, cekam', [4 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že stav konfigurace Oura a modul `oura` ve `version-info` se shodují.

**Vstupy:** `monkeypatch`; parametrizace `cid, sec, cekam` (čtyři případy): nic, jen ID, jen tajemství, obojí.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `oura_auth_service.je_nakonfigurovana()` i `server_modules()["oura"]` musí vrátit očekávanou hodnotu; zapnuto jen s ID i tajemstvím.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-66d78821cd976274"></a>
### `test_zamek_konfigurace_vraci_503_s_duvodem_2026_10_28`

**ID:** `SYMBOL-66d78821cd976274` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:53–61`

```python
def test_zamek_konfigurace_vraci_503_s_duvodem_2026_10_28(monkeypatch):
```

**Účel:** Hlídá závislost `_vyzaduj_konfiguraci`.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez konfigurace vyvolá `HTTPException` se stavem 503, kódem důvodu `oura_not_configured` a zprávou, která jmenuje `OURA_CLIENT_ID`. S konfigurací vrátí `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c88923eb57112a33"></a>
### `test_login_routy_maji_zamek_konfigurace_2026_10_28`

**ID:** `SYMBOL-c88923eb57112a33` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:64–71`

```python
def test_login_routy_maji_zamek_konfigurace_2026_10_28():
```

**Účel:** Hlídá, které cesty routeru Oura mají zámek konfigurace.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Cesty `/oura/login` a `/oura/login-url` mají `_vyzaduj_konfiguraci` mezi závislostmi; `/oura/disconnect`, `/oura/status` a `/oura/callback` ne. Docstring modulu: odpojení a stav se nezamykají.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5a855b044cc0c7a7"></a>
### `test_sync_a_full_bez_konfigurace_503_2026_10_28`

**ID:** `SYMBOL-5a855b044cc0c7a7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:74–86`

```python
async def test_sync_a_full_bez_konfigurace_503_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že synchronizace Oura bez konfigurace vrátí 503 a Ouru nevolá.

**Vstupy:** `monkeypatch`; `_DB`, náhradní uživatel `UZIVATEL`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Funkci `sync_oura_data` nahradí vnořenou funkcí `_nesmi`, která by test shodila. Pro `oura_sync` a `oura_sync_full` (90 dní) očekává `HTTPException` 503 s kódem `oura_not_configured`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání Oury test shodí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-279087751043ea65"></a>
### `test_callback_bez_konfigurace_vysvetli_a_nespotrebuje_state_2026_10_28`

**ID:** `SYMBOL-279087751043ea65` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:89–101`

```python
async def test_callback_bez_konfigurace_vysvetli_a_nespotrebuje_state_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že návrat z přihlášení Oura bez konfigurace vysvětlí důvod a nespotřebuje `state`.

**Vstupy:** `monkeypatch`; `_DB`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `_pop_state_user_id` vnořenou funkcí `_pop`, která zaznamená volání. `oura_callback` vrátí odpověď 503, jejíž tělo jmenuje `OURA_CLIENT_ID`, a záznam volání zůstane prázdný.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-7a57a7ba0992afd9"></a>
### `test_status_rika_configured_2026_10_28`

**ID:** `SYMBOL-7a57a7ba0992afd9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:104–111`

```python
async def test_status_rika_configured_2026_10_28(monkeypatch):
```

**Účel:** Hlídá pole `configured` v odpovědi stavu Oura.

**Vstupy:** `monkeypatch`; `_DB`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez konfigurace vrátí `oura_status` slovník s `connected` `False`, `configured` `False` a kódem důvodu `oura_not_configured`; s konfigurací jen `connected` `False` a `configured` `True`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-f140572e47a695fd"></a>
### `test_disconnect_funguje_i_bez_konfigurace_2026_10_28`

**ID:** `SYMBOL-f140572e47a695fd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:114–123`

```python
async def test_disconnect_funguje_i_bez_konfigurace_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že odpojení Oura funguje i bez konfigurace serveru.

**Vstupy:** `monkeypatch`; `_DB`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `oura_auth_service.disconnect` vnořenou funkcí `_disc`, která zaznamená číslo uživatele. Po `oura_disconnect` musí záznam obsahovat uživatele.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-b6c872b4d5278fd5"></a>
### `test_sync_if_stale_bez_konfigurace_200_s_duvodem_2026_10_28`

**ID:** `SYMBOL-b6c872b4d5278fd5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s7_oura_nenastavena_2026_10_28.py:126–137`

```python
async def test_sync_if_stale_bez_konfigurace_200_s_duvodem_2026_10_28(monkeypatch):
```

**Účel:** Hlídá odpověď synchronizace „když je stará“ bez konfigurace.

**Vstupy:** `monkeypatch`; `_DBsTokenem` a `_DB`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `sync_oura_data` vnořenou funkcí `_nesmi`. S tokenem vrátí `oura_sync_if_stale` stav `error` s důvodem `oura_not_configured`, bez tokenu stav `not_connected`. Komentář: bez tokenu beze změny, aby server bez Oury nehlásil nic navíc.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Volání Oury test shodí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

## Soubor `backend/tests/test_r2_strazce_holych_slov_2026_11_03.py`

Soubor má 21 řádků (SHA-256 obsahu v LF `af74072279cfb951f90028511f2d9f8f52a6b7e4bd35484d3f9992f9d8c436c4`). Přidal ho commit `c297cf509` (3. 11. 2026). Hlídá strážce češtiny v anglickém reportu `_czech_hits` (z modulu `test_report_en_p3b_2026_09_28`): chytí i česká slova bez diakritiky a neoznačí běžné anglické výrazy. Modul nemá konstanty. Definic: 3, z toho 2 testy; testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-42a4fe2f6882a2fb"></a>
### `_html`

**ID:** `SYMBOL-42a4fe2f6882a2fb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r2_strazce_holych_slov_2026_11_03.py:8–9`

```python
def _html(text: str) -> str:
```

**Účel:** Obalí text do minimální stránky HTML.

**Vstupy:** `text`: text odstavce.

**Výstup:** Řetězec HTML s jedním odstavcem.

**Postup:** Vrátí f-řetězec se značkami `html`, `body` a `p`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-c8baeda4ef81cd5d"></a>
### `test_r2_strazce_chyti_hola_ceska_slova_2026_11_03`

**ID:** `SYMBOL-c8baeda4ef81cd5d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r2_strazce_holych_slov_2026_11_03.py:12–15`

```python
def test_r2_strazce_chyti_hola_ceska_slova_2026_11_03():
```

**Účel:** Hlídá, že strážce češtiny v anglickém reportu chytí i česká slova bez diakritiky.

**Vstupy:** Bez parametrů; funkce `_czech_hits` z modulu `test_report_en_p3b_2026_09_28`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro tři krátké anglické věty s českým slovem bez diakritiky musí `_czech_hits` vrátit neprázdný výsledek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d2e6110a2108f4e5"></a>
### `test_r2_strazce_nechyta_anglictinu_2026_11_03`

**ID:** `SYMBOL-d2e6110a2108f4e5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r2_strazce_holych_slov_2026_11_03.py:18–21`

```python
def test_r2_strazce_nechyta_anglictinu_2026_11_03():
```

**Účel:** Hlídá, že strážce neoznačí běžné anglické výrazy.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro šest anglických výrazů, které obsahují samostatná písmena nebo zkratky, musí `_czech_hits` vrátit prázdný seznam.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py`

Soubor má 64 řádků (SHA-256 obsahu v LF `21ee92c54fd77bf31529b80fd9a92c70c4b9d5e5430535626003717be87f24dd`). Přidal ho commit `1e99fdfe0` (5. 11. 2026). Hlídá diagnostiku půjčených spojení aplikačního enginu ve společném conftestu: počet se měří před `engine.dispose()`, protože `dispose()` vymění pool za nový a měření po něm by ukázalo vždy nulu. Testy používají náhradní engine a pool. Modul nemá konstanty. Definic: 8, z toho 2 testy; testy celkem: 2 případy.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-eed8292ea519ccfe"></a>
### `_Pool`

**ID:** `SYMBOL-eed8292ea519ccfe` · **Druh:** třída · **Zdroj:** `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py:21–26`

```python
class _Pool:
```

**Účel:** Náhradní pool spojení s pevným počtem půjčených spojení.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s metodou `checkedout`.

**Postup:** Jen nese počet.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_Engine`.

**Čas a životní cyklus:** Jedna instance na engine.

<a id="symbol-97691778b57fd5a7"></a>
### `_Pool.__init__`

**ID:** `SYMBOL-97691778b57fd5a7` · **Druh:** metoda · **Zdroj:** `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py:22–23`

```python
def __init__(self, n: int) -> None:
```

**Účel:** Konstruktor náhradního poolu.

**Vstupy:** `n`: počet půjčených spojení.

**Výstup:** Instance.

**Postup:** Uloží `n`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_Engine`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-e308246529aca045"></a>
### `_Pool.checkedout`

**ID:** `SYMBOL-e308246529aca045` · **Druh:** metoda · **Zdroj:** `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py:25–26`

```python
def checkedout(self) -> int:
```

**Účel:** Vrátí počet půjčených spojení.

**Vstupy:** Bez parametrů.

**Výstup:** Celé číslo `n`.

**Postup:** Vrátí uložený počet.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Diagnostika conftestu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-5756915df326ddc2"></a>
### `_Engine`

**ID:** `SYMBOL-5756915df326ddc2` · **Druh:** třída · **Zdroj:** `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py:29–36`

```python
class _Engine:
```

**Účel:** Napodobí `AsyncEngine`: `dispose()` vymění pool za prázdný.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s atributem `pool` a metodou `dispose`.

**Postup:** Viz metody.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_a18_meri_se_pred_dispose_2026_11_05`.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-562846a67968c3a0"></a>
### `_Engine.__init__`

**ID:** `SYMBOL-562846a67968c3a0` · **Druh:** metoda · **Zdroj:** `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py:32–33`

```python
def __init__(self, n: int) -> None:
```

**Účel:** Konstruktor náhradního enginu.

**Vstupy:** `n`: počet půjčených spojení.

**Výstup:** Instance s `pool = _Pool(n)`.

**Postup:** Vytvoří pool.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Test modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-7eed2a5d620888dd"></a>
### `_Engine.dispose`

**ID:** `SYMBOL-7eed2a5d620888dd` · **Druh:** metoda · **Zdroj:** `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py:35–36`

```python
async def dispose(self) -> None:
```

**Účel:** Napodobí uvolnění enginu.

**Vstupy:** Bez parametrů.

**Výstup:** `None`.

**Postup:** Nahradí pool novým `_Pool(0)`.

**Vedlejší účinky:** Změna atributu `pool`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Úklid conftestu `_zrus_ulohy_na_pozadi`.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-9f90d1a9a6a63b97"></a>
### `test_a18_meri_se_pred_dispose_2026_11_05`

**ID:** `SYMBOL-9f90d1a9a6a63b97` · **Druh:** funkce · **Zdroj:** `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py:39–52`

```python
def test_a18_meri_se_pred_dispose_2026_11_05(monkeypatch):
```

**Účel:** Hlídá, že diagnostika půjčených spojení v conftestu měří před `engine.dispose()`.

**Vstupy:** `monkeypatch`; `_Engine` se dvěma půjčenými spojeními.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `database.engine` a ve vlastní smyčce událostí spustí `conftest._zrus_ulohy_na_pozadi` s limitem půl sekundy. Seznam visících úloh je prázdný, pool po `dispose` je prázdný a `conftest.pujcena_pred_dispose()` vrátí dvě spojení změřená před ním.

**Vedlejší účinky:** Vytvoří a zavře vlastní smyčku událostí.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8da4017b0b5460a4"></a>
### `test_a18_fixtura_hlasi_pocet_z_mereni_pred_dispose_2026_11_05`

**ID:** `SYMBOL-8da4017b0b5460a4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_a18_k6_6_diagnostika_pred_dispose_2026_11_05.py:55–64`

```python
def test_a18_fixtura_hlasi_pocet_z_mereni_pred_dispose_2026_11_05():
```

**Účel:** Hlídá, že fixtura conftestu hlásí počet z měření před `dispose()`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes `inspect.getsource` přečte fixturu `_ulohy_na_pozadi_nepreziji_test`: musí volat `pujcena_pred_dispose()` a nesmí volat `_pujcena_spojeni_aplikace()`. V úklidu `_zrus_ulohy_na_pozadi` musí měření stát před `engine.dispose()`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kontrola zdroje conftestu je textová. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
