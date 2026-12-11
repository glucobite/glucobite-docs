# Testy backendu: logy bez celého e-mailu, URL schránky, traceback uvicornu a hlášení pádů

[Reference](../README.md) · [Maskování e-mailu](../backend/garmin-parovani.md#symbol-9b0fc9e0f51d02fd) · [Reset hesla: `_bez_emailu`](../backend/autentizace.md#symbol-5eb0bd70f8264392) · [Ztlumení knihoven HTTP](../backend/logovani-a-redakce.md#symbol-24d297e68e961263) · [Redakce logu uvicornu](../backend/redakce-access-url.md) · [Hlášení pádů](../backend/hlaseni-padu.md#symbol-5e68e713cbd86e07)

Pět testových modulů backendu z 27. 10. až 3. 11. 2026 hlídá, aby se do logů serveru nedostaly osobní údaje a tajemství. Neúspěšné přihlášení a reset hesla smějí zapsat jen maskovaný e-mail (první písmeno, tři hvězdičky a doména). Knihovny `httpx` a `httpcore` nesmějí na úrovni info zapsat adresu přijímací schránky darování ani klíč objektu. Traceback v logu uvicornu nesmí nést e-mail z chyby databáze a čistička hlášení pádů z mobilu musí odstranit token reportu, zvací kód a parametry OAuth. Všechny adresy, klíče a tokeny v testech jsou vymyšlené; tato stránka je neuvádí.

**Platnost:** Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; všech pět testových souborů je v této revizi shodných s HEAD `e629a258b`.

Stránka popisuje 29 definic: 17 testů, pomocné funkce a dvě náhradní třídy loggeru s metodami. Vnořené a anonymní funkce jsou součástí karty rodiče. Zdroje byly přečteny celé na HEAD `e629a258b` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_prihlaseni_log_bez_celeho_emailu_2026_10_27.py`

Soubor má 44 řádků (SHA-256 obsahu v LF `991ca2262cf990b9044f8674fbff39783fb25e026d772dc1cec20db754da7e85`) a přidal ho commit `10c4a4e3e` (27. 10. 2026). Hlídá záznam neúspěšného přihlášení. Druhý commit `457871a0e` (27. 10. 2026) upravil očekávání na malá písmena, commit `066e2c391` (31. 10. 2026) nahradil adresu v testu vymyšlenou adresou v doméně `example`. Modul nemá konstanty; vymyšlená adresa je přímo v testu. Testy: 1 případ bez parametrizace; definic na stránce: 5.

**Platnost:** Testový kód repozitáře od `10c4a4e3e` (27. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `e629a258b`.

<a id="symbol-f274d599d3447d83"></a>
### `_ZachytLogu`

**ID:** `SYMBOL-f274d599d3447d83` · **Druh:** třída · **Zdroj:** `backend/tests/test_prihlaseni_log_bez_celeho_emailu_2026_10_27.py:14–22`

```python
class _ZachytLogu:
```

**Účel:** Náhrada loggeru služby přihlášení, která si pamatuje záznamy úrovně warning.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s polem `zaznamy` a metodou `warning`; všechny ostatní metody loggeru nic nedělají.

**Postup:** Ukládá dvojice (událost, pojmenované hodnoty) z `warning`; jiné atributy vrací přes `__getattr__` jako funkci bez účinku.

**Vedlejší účinky:** Žádné mimo paměť objektu.

**Chyby a meze:** Nejde o skutečný logger structlog: zachytí jen `warning`, ostatní úrovně zahodí.

**Volající a návaznosti:** `test_neuspesne_prihlaseni_loguje_jen_maskovany_email_2026_10_27`.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-73776bd57eb92940"></a>
### `_ZachytLogu.__init__`

**ID:** `SYMBOL-73776bd57eb92940` · **Druh:** metoda · **Zdroj:** `backend/tests/test_prihlaseni_log_bez_celeho_emailu_2026_10_27.py:15–16`

```python
def __init__(self):
```

**Účel:** Konstruktor náhradního loggeru.

**Vstupy:** Bez parametrů.

**Výstup:** Instance s prázdným seznamem `zaznamy`.

**Postup:** Nastaví `zaznamy = []`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_neuspesne_prihlaseni_loguje_jen_maskovany_email_2026_10_27`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-a41beb043a0ec3d5"></a>
### `_ZachytLogu.warning`

**ID:** `SYMBOL-a41beb043a0ec3d5` · **Druh:** metoda · **Zdroj:** `backend/tests/test_prihlaseni_log_bez_celeho_emailu_2026_10_27.py:18–19`

```python
def warning(self, event, **kw):
```

**Účel:** Zapíše záznam úrovně warning do seznamu.

**Vstupy:** `event`: jméno události; `**kw`: pojmenované hodnoty záznamu.

**Výstup:** Bez návratové hodnoty.

**Postup:** Připojí dvojici `(event, kw)` na konec `zaznamy`.

**Vedlejší účinky:** Změna seznamu `zaznamy`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba přihlášení přes nahrazený `auth_service.logger`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b831f5616df678e3"></a>
### `_ZachytLogu.__getattr__`

**ID:** `SYMBOL-b831f5616df678e3` · **Druh:** metoda · **Zdroj:** `backend/tests/test_prihlaseni_log_bez_celeho_emailu_2026_10_27.py:21–22`

```python
def __getattr__(self, _name):
```

**Účel:** Pro každou jinou metodu loggeru vrátí funkci, která nic neudělá.

**Vstupy:** `_name`: jméno chybějícího atributu.

**Výstup:** Anonymní funkce `lambda *a, **kw: None`.

**Postup:** Python ji volá jen pro atributy, které objekt nemá; anonymní funkce je součástí této karty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Překlep ve jméně metody se tím neprojeví chybou.

**Volající a návaznosti:** Volání `info`, `error` a dalších metod ze služby přihlášení.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-e771286b53e41e62"></a>
### `test_neuspesne_prihlaseni_loguje_jen_maskovany_email_2026_10_27`

**ID:** `SYMBOL-e771286b53e41e62` · **Druh:** funkce · **Zdroj:** `backend/tests/test_prihlaseni_log_bez_celeho_emailu_2026_10_27.py:26–44`

```python
async def test_neuspesne_prihlaseni_loguje_jen_maskovany_email_2026_10_27(client: AsyncClient, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že neúspěšné přihlášení zapíše do logu jen maskovaný e-mail, ne celé pole. Kdo omylem napíše heslo do pole e-mailu, nemá ho mít v logu serveru.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací a databází ze společného conftestu) a `monkeypatch`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `auth_service.logger` objektem `_ZachytLogu` a pošle `POST /api/v1/auth/login` s vymyšlenou „adresou“, jejíž část před zavináčem vypadá jako heslo, v doméně `example`. Odpověď musí mít stav 401. Mezi zachycenými záznamy musí být právě jeden `auth.login_failed` a jeho pole `email` musí mít tvar „první písmeno, tři hvězdičky, zavináč a doména“. Komentář v testu uvádí, že validátor schématu e-mail před maskováním převede na malá písmena. Část před zavináčem se v textu záznamů nesmí objevit v původním tvaru ani malými písmeny.

**Vedlejší účinky:** Dočasná náhrada loggeru služby; požadavek na testovací aplikaci a databázi.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test.


## Soubor `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py`

Soubor má 111 řádků (SHA-256 obsahu v LF `8654d2bc2703f0d4923c3ff6408e3c995ff0d3a639c49ffd0975ce70a6502fd0`) a přidal ho commit `41e37c7bf` (27. 10. 2026). Commit `700456a50` (19. 11. 2026) nahradil smyšlené e-mailové adresy v testech adresami na vyhrazené doméně `example.com`; tvrzení testů se nezměnila. Hlídá tři záznamy routeru resetu hesla, které podle docstringu dřív nesly celý e-mail: přijetí žádosti (veřejný endpoint, při každém volání), server bez SMTP a chybu odeslání, jejíž text od SMTP serveru adresu obsahuje. Commit `066e2c391` (31. 10. 2026) nahradil adresu v jednom testu vymyšlenou. Konstanty modulu: `TAJNY_LOCAL` (část adresy před zavináčem) a `TAJNY` (celá vymyšlená adresa v doméně `example`). Testy: 4 případy bez parametrizace; definic na stránce: 8.

**Platnost:** Testový kód repozitáře od `41e37c7bf` (27. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `e629a258b`.

<a id="symbol-d407b007f92a6821"></a>
### `_ZachytLogu`

**ID:** `SYMBOL-d407b007f92a6821` · **Druh:** třída · **Zdroj:** `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py:22–32`

```python
class _ZachytLogu:
```

**Účel:** Náhrada loggeru routeru resetu hesla, která si pamatuje záznamy úrovní info, warning a error.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s polem `zaznamy`; atributy třídy `info`, `warning` a `error` ukazují na metodu `_zapis`.

**Postup:** Tři úrovně zapisuje stejně přes `_zapis`; ostatní atributy vrací přes `__getattr__` jako funkci bez účinku.

**Vedlejší účinky:** Žádné mimo paměť objektu.

**Chyby a meze:** Nejde o skutečný logger structlog; úroveň záznamu si nepamatuje.

**Volající a návaznosti:** Testy modulu kromě `test_bez_emailu_zamaskuje_adresu_v_textu_chyby_2026_10_28`.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-eaa155d258039814"></a>
### `_ZachytLogu.__init__`

**ID:** `SYMBOL-eaa155d258039814` · **Druh:** metoda · **Zdroj:** `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py:23–24`

```python
def __init__(self):
```

**Účel:** Konstruktor náhradního loggeru.

**Vstupy:** Bez parametrů.

**Výstup:** Instance s prázdným seznamem `zaznamy`.

**Postup:** Nastaví `zaznamy = []`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu, které nahrazují `pr.logger`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-103c91d36e31c809"></a>
### `_ZachytLogu._zapis`

**ID:** `SYMBOL-103c91d36e31c809` · **Druh:** metoda · **Zdroj:** `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py:26–27`

```python
def _zapis(self, event, **kw):
```

**Účel:** Zapíše záznam do seznamu bez ohledu na úroveň.

**Vstupy:** `event`: jméno události; `**kw`: pojmenované hodnoty záznamu.

**Výstup:** Bez návratové hodnoty.

**Postup:** Připojí dvojici `(event, kw)` na konec `zaznamy`. Atributy třídy `info = warning = error = _zapis` z ní dělají tři metody loggeru.

**Vedlejší účinky:** Změna seznamu `zaznamy`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Router resetu hesla přes nahrazený `pr.logger`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-1aefde9dfe9b93b3"></a>
### `_ZachytLogu.__getattr__`

**ID:** `SYMBOL-1aefde9dfe9b93b3` · **Druh:** metoda · **Zdroj:** `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py:31–32`

```python
def __getattr__(self, _name):
```

**Účel:** Pro každou jinou metodu loggeru vrátí funkci, která nic neudělá.

**Vstupy:** `_name`: jméno chybějícího atributu.

**Výstup:** Anonymní funkce `lambda *a, **kw: None`.

**Postup:** Python ji volá jen pro atributy, které objekt nemá; anonymní funkce je součástí této karty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Překlep ve jméně metody se tím neprojeví chybou.

**Volající a návaznosti:** Volání jiných metod loggeru z routeru resetu hesla.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-d5d61435532e0457"></a>
### `test_bez_emailu_zamaskuje_adresu_v_textu_chyby_2026_10_28`

**ID:** `SYMBOL-d5d61435532e0457` · **Druh:** funkce · **Zdroj:** `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py:39–46`

```python
def test_bez_emailu_zamaskuje_adresu_v_textu_chyby_2026_10_28():
```

**Účel:** Hlídá, že pomocná funkce `_bez_emailu` zamaskuje adresu uvnitř textu chyby SMTP a jiný text nechá beze změny.

**Vstupy:** Bez parametrů; konstanty modulu `TAJNY_LOCAL` a `TAJNY` (vymyšlená adresa v doméně `example`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text ve tvaru odpovědi SMTP serveru „550 … Recipient address rejected“ s adresou `TAJNY` musí po `pr._bez_emailu` ztratit část před zavináčem, obsahovat maskovaný tvar a dál obsahovat „Recipient address rejected“. Text bez adresy („Connection timed out“) a prázdný řetězec se nesmějí změnit.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čistá kontrola funkce bez databáze a sítě. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-dcb56d0fb8f4bae0"></a>
### `test_bez_smtp_loguje_jen_maskovany_email_2026_10_28`

**ID:** `SYMBOL-dcb56d0fb8f4bae0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py:49–61`

```python
def test_bez_smtp_loguje_jen_maskovany_email_2026_10_28(monkeypatch):
```

**Účel:** Hlídá, že server bez nastaveného SMTP zapíše při resetu jen maskovaný e-mail a token nezapíše vůbec.

**Vstupy:** Fixture `monkeypatch`; konstanty `TAJNY_LOCAL` a `TAJNY`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `pr.logger` objektem `_ZachytLogu`, vyprázdní `pr.SMTP_USER` a `pr.SMTP_PASSWORD` a přes `asyncio.run` zavolá `pr._send_reset_email` s adresou `TAJNY` a vymyšleným tokenem. Musí vzniknout právě jeden záznam `password_reset.smtp_not_configured` s maskovaným polem `user_email`. Část adresy před zavináčem ani token se v textu záznamů nesmějí objevit.

**Vedlejší účinky:** Dočasná náhrada loggeru a hodnot SMTP v modulu routeru.

**Chyby a meze:** E-mail se neodesílá, protože SMTP není nastavené. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test se smyčkou `asyncio.run`.

<a id="symbol-9dcf9193235e5939"></a>
### `test_zadost_o_reset_loguje_jen_maskovany_email_2026_10_28`

**ID:** `SYMBOL-9dcf9193235e5939` · **Druh:** funkce · **Zdroj:** `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py:65–79`

```python
async def test_zadost_o_reset_loguje_jen_maskovany_email_2026_10_28(client: AsyncClient, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že přijetí žádosti o reset hesla zapíše jen maskovaný e-mail, i když účet neexistuje a v poli je omylem heslo.

**Vstupy:** Fixture `client` a `monkeypatch`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `pr.logger` objektem `_ZachytLogu` a pošle `POST /api/v1/auth/request-reset` s vymyšlenou „adresou“ ve tvaru hesla v doméně `example`, ke které účet neexistuje. Odpověď musí mít stav 200. Musí vzniknout právě jeden záznam `password_reset.request_received`, jehož pole `email` je po převodu na malá písmena maskované. Část před zavináčem se v textu záznamů nesmí objevit.

**Vedlejší účinky:** Dočasná náhrada loggeru; požadavek na testovací aplikaci a databázi.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test.

<a id="symbol-b7b03a3b3ab60bfb"></a>
### `test_chyba_smtp_neloguje_celou_adresu_2026_10_28`

**ID:** `SYMBOL-b7b03a3b3ab60bfb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_reset_hesla_log_bez_celeho_emailu_2026_10_28.py:83–111`

```python
async def test_chyba_smtp_neloguje_celou_adresu_2026_10_28(client: AsyncClient, db, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že chyba odeslání e-mailu s resetem zapíše text chyby SMTP jen s maskovanou adresou.

**Vstupy:** Fixture `client`, `db` a `monkeypatch`; konstanty `TAJNY_LOCAL` a `TAJNY`. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do testovací databáze přidá aktivního uživatele s adresou `TAJNY` (heslo zahešované `hash_password`) a zavolá `flush`. Nahradí `pr.logger` objektem `_ZachytLogu`. Vnořená asynchronní funkce `_smtp_odmitl`, součást této karty, nahradí `pr._send_reset_email` a vyhodí `RuntimeError` s textem odmítnutí příjemce, který adresu obsahuje. Po `POST /api/v1/auth/request-reset` musí odpověď mít stav 200 a vzniknout právě jeden záznam `password_reset.email_failed` s `error_type` `RuntimeError`, maskovanou adresou a textem „Recipient address rejected“ v poli `error`. Část adresy před zavináčem se v záznamech nesmí objevit.

**Vedlejší účinky:** Zápis uživatele do testovací databáze; dočasná náhrada loggeru a odesílací funkce.

**Chyby a meze:** E-mail se neodesílá; chybu SMTP jen napodobuje vnořená funkce. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test.


## Soubor `backend/tests/test_kf9s2_httpx_neloguje_url_schranky_2026_10_28.py`

Soubor má 64 řádků (SHA-256 obsahu v LF `b7b5d8eb3ceebd117f9edb951c7d803043a892e9012cf8b12383e546c2b25134`) a přidal ho commit `0549c00df` (27. 10. 2026). Hlídá, že knihovny `httpx` a `httpcore` nezapíší na úrovni info adresu přijímací schránky darování a klíč objektu. Podle docstringu je ztlumí `utils.logging.ztlum_http_knihovny`, kterou volá `setup_logging` i import `services/donation_schranka.py`; modul běží bez databáze a bez sítě (`httpx.MockTransport`). Konstanty modulu: `URL`, `KLIC` a `TOKEN` (vymyšlené hodnoty) a `BACKEND` (složka `backend/`). Testy: 4 případy bez parametrizace; definic na stránce: 4.

**Platnost:** Testový kód repozitáře od `0549c00df` (27. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `e629a258b`.

<a id="symbol-8b25b37410947eda"></a>
### `test_httpx_a_httpcore_jsou_ztlumene_na_warning_2026_10_28`

**ID:** `SYMBOL-8b25b37410947eda` · **Druh:** funkce · **Zdroj:** `backend/tests/test_kf9s2_httpx_neloguje_url_schranky_2026_10_28.py:27–29`

```python
def test_httpx_a_httpcore_jsou_ztlumene_na_warning_2026_10_28():
```

**Účel:** Hlídá, že loggery knihoven `httpx` a `httpcore` mají po importu modulů testu účinnou úroveň aspoň warning.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro jména `httpx` a `httpcore` porovná `logging.getLogger(name).getEffectiveLevel()` s `logging.WARNING`; při selhání uvede jméno loggeru.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Úroveň nastaví už import modulů, například `services.donation_schranka` v hlavičce testového modulu; test sám nic nenastavuje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8ff4781e56e18012"></a>
### `test_setup_logging_vola_ztlumeni_2026_10_28`

**ID:** `SYMBOL-8ff4781e56e18012` · **Druh:** funkce · **Zdroj:** `backend/tests/test_kf9s2_httpx_neloguje_url_schranky_2026_10_28.py:32–35`

```python
def test_setup_logging_vola_ztlumeni_2026_10_28():
```

**Účel:** Hlídá, že funkce `setup_logging` v `backend/utils/logging.py` volá `ztlum_http_knihovny()`.

**Vstupy:** Bez parametrů; konstanta `BACKEND` (složka `backend/`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte zdroj `utils/logging.py` jako text, vezme úsek od `def setup_logging` po další definici na začátku řádku a hledá v něm volání `ztlum_http_knihovny()`.

**Vedlejší účinky:** Čtení souboru zdroje.

**Chyby a meze:** Textová kontrola; volání v komentáři by ji také splnilo. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-dc289533dd51f88b"></a>
### `test_ztlumeni_je_idempotentni_2026_10_28`

**ID:** `SYMBOL-dc289533dd51f88b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_kf9s2_httpx_neloguje_url_schranky_2026_10_28.py:38–42`

```python
def test_ztlumeni_je_idempotentni_2026_10_28():
```

**Účel:** Hlídá, že opakované volání `ztlum_http_knihovny` nechá oba loggery přesně na úrovni warning.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `L.ztlum_http_knihovny()` dvakrát a ověří, že vlastní úroveň loggerů `httpx` i `httpcore` je `logging.WARNING`.

**Vedlejší účinky:** Nastavení úrovně dvou loggerů procesu (trvá i po testu).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-81d37dc1af4c047a"></a>
### `test_odeslani_a_smazani_v_logu_bez_url_a_klice_2026_10_28`

**ID:** `SYMBOL-81d37dc1af4c047a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_kf9s2_httpx_neloguje_url_schranky_2026_10_28.py:46–64`

```python
async def test_odeslani_a_smazani_v_logu_bez_url_a_klice_2026_10_28(monkeypatch, caplog):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že nahrání do přijímací schránky darování a smazání v ní nezapíše do logu adresu schránky, klíč objektu ani token.

**Vstupy:** Fixture `monkeypatch` a `caplog`; konstanty `URL` (vymyšlená místní adresa schránky), `KLIC` (vymyšlený klíč objektu) a `TOKEN` (vymyšlený token). Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořená funkce `_h`, součást této karty, odpovídá na PUT stavem 201 s klíčem objektu a na ostatní požadavky stavem 204. Test nastaví `settings.donation_dropbox_url` na `URL`, nahradí `S._transport` objektem `httpx.MockTransport(_h)` a zapne zachytávání logu od úrovně info. Zavolá `S._nahraj` s cestou ke klíči, krátkými daty v hlavičce formátu age a hlavičkou `x-gb-delete-hash`; `S._smaz_ve_schrance(KLIC, TOKEN)` musí vrátit „deleted“. V zachyceném textu nesmí být adresa a port schránky, klíč ani token a žádný záznam loggeru `httpx` nebo `httpcore` nesmí mít úroveň pod warning.

**Vedlejší účinky:** Dočasná změna nastavení a transportu modulu schránky; žádná síť (atrapa transportu).

**Chyby a meze:** Kontroluje jen záznamy, které zachytí `caplog`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test.


## Soubor `backend/tests/test_r3_3_uvicorn_traceback_bez_emailu_2026_11_03.py`

Soubor má 90 řádků (SHA-256 obsahu v LF `c0b10f9ef0512386e4024c984a7214f157fd38e1ae1e3eae5ddeb93d9dd1f75c`) a přidal ho commit `c297cf509` (3. 11. 2026). Hlídá, že traceback, který uvicorn zapíše do loggeru `uvicorn.error` po neošetřené výjimce, nenese e-mail z řádku DETAIL chyby asyncpg ani parametry příkazu INSERT. Podle docstringu předchozí úprava čistila jen vlastní zápis aplikace, zatímco Starlette výjimku vyhodí znovu a uvicorn ji zapíše celou. Modul běží bez databáze. Konstanta modulu: `EMAIL` (vymyšlená adresa v doméně `example`). Testy: 3 případy bez parametrizace; definic na stránce: 6.

**Platnost:** Testový kód repozitáře od `c297cf509` (3. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `e629a258b`.

<a id="symbol-5a252d45f4e7ab8b"></a>
### `_UniqueViolation`

**ID:** `SYMBOL-5a252d45f4e7ab8b` · **Druh:** třída · **Zdroj:** `backend/tests/test_r3_3_uvicorn_traceback_bez_emailu_2026_11_03.py:18–21`

```python
class _UniqueViolation(Exception):
```

**Účel:** Napodobenina výjimky asyncpg pro porušení jedinečnosti, která nese jméno omezení.

**Vstupy:** Text výjimky jako u `Exception`.

**Výstup:** Třída výjimky s atributem třídy `constraint_name` = `uq_users_email`.

**Postup:** Dědí z `Exception`; vlastní metody nemá, jen dokumentační řetězec a atribut.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečnou výjimku asyncpg; filtr ji pozná jen podle tvaru.

**Volající a návaznosti:** `_integrity`.

**Čas a životní cyklus:** Bez stavu.

<a id="symbol-3c3c201435ffb9d5"></a>
### `_integrity`

**ID:** `SYMBOL-3c3c201435ffb9d5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_3_uvicorn_traceback_bez_emailu_2026_11_03.py:24–36`

```python
def _integrity() -> IntegrityError:
```

**Účel:** Sestaví výjimku `IntegrityError` SQLAlchemy se zřetězenou příčinou, jakou dává duplicitní e-mail při INSERT.

**Vstupy:** Bez parametrů; konstanta modulu `EMAIL` (vymyšlená adresa v doméně `example`).

**Výstup:** `IntegrityError` s vyplněnou historií volání.

**Postup:** Vytvoří `_UniqueViolation` s textem porušení omezení a řádkem DETAIL, který obsahuje `Key (email)=` s adresou. Výjimku vyhodí, zachytí a vyhodí `IntegrityError` s příkazem INSERT, parametry (adresa a vymyšlený hash hesla) a příčinou (`from e`). Tu zachytí a vrátí, aby měla traceback jako skutečná chyba.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_r3_3_integrity_traceback_bez_emailu_a_hashe_2026_11_03`.

**Čas a životní cyklus:** Synchronní, nová výjimka při každém volání.

<a id="symbol-5a5a3fc421182b3c"></a>
### `_zaloguj`

**ID:** `SYMBOL-5a5a3fc421182b3c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_3_uvicorn_traceback_bez_emailu_2026_11_03.py:39–58`

```python
def _zaloguj(exc: BaseException, jmeno="uvicorn.error") -> str:
```

**Účel:** Zapíše výjimku do loggeru `uvicorn.error` stejným voláním jako uvicorn a vrátí výsledný text logu.

**Vstupy:** `exc`: výjimka; `jmeno`: jméno loggeru, výchozí `uvicorn.error`.

**Výstup:** Text, který zapsal dočasný handler (`úroveň zpráva` s tracebackem).

**Postup:** Importuje `install_uvicorn_error_redaction` z `utils.access_log`. K loggeru přidá `StreamHandler` do paměti s formátem úrovně a zprávy, uloží původní úroveň a `propagate`, nastaví úroveň error a vypne propagaci. Zavolá `install_uvicorn_error_redaction()` a `log.error("Exception in ASGI application\n", exc_info=exc)`, tedy tvar volání uvicornu. V bloku `finally` handler odebere a úroveň s propagací vrátí.

**Vedlejší účinky:** Dočasná změna loggeru procesu; instalace filtru redakce na `uvicorn.error` zůstane.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy `test_r3_3_integrity_…` a `test_r3_3_obycejna_vyjimka_…`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-bcffccc7449597aa"></a>
### `test_r3_3_integrity_traceback_bez_emailu_a_hashe_2026_11_03`

**ID:** `SYMBOL-bcffccc7449597aa` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_3_uvicorn_traceback_bez_emailu_2026_11_03.py:61–67`

```python
def test_r3_3_integrity_traceback_bez_emailu_a_hashe_2026_11_03():
```

**Účel:** Hlídá, že traceback chyby jedinečnosti e-mailu v logu uvicornu nenese adresu, hash hesla ani úsek `Key (`, ale záznam zůstane.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zaloguje výjimku z `_integrity` přes `_zaloguj`. Text musí dál obsahovat „Exception in ASGI application“, „IntegrityError“ a jméno omezení `uq_users_email`; nesmí obsahovat adresu `EMAIL`, vymyšlený hash ani `Key (`.

**Vedlejší účinky:** Viz `_zaloguj`.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-962bf3cad910072a"></a>
### `test_r3_3_obycejna_vyjimka_traceback_zustava_2026_11_03`

**ID:** `SYMBOL-962bf3cad910072a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_3_uvicorn_traceback_bez_emailu_2026_11_03.py:70–75`

```python
def test_r3_3_obycejna_vyjimka_traceback_zustava_2026_11_03():
```

**Účel:** Hlídá, že filtr redakce nemění traceback běžné výjimky.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyhodí a zachytí `ValueError` s krátkým textem a zaloguje ho přes `_zaloguj`. Výstup musí obsahovat „Traceback“ i text výjimky.

**Vedlejší účinky:** Viz `_zaloguj`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-72f3421d59673358"></a>
### `test_r3_3_instalace_je_idempotentni_a_v_main_2026_11_03`

**ID:** `SYMBOL-72f3421d59673358` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_3_uvicorn_traceback_bez_emailu_2026_11_03.py:78–90`

```python
def test_r3_3_instalace_je_idempotentni_a_v_main_2026_11_03():
```

**Účel:** Hlídá, že dvojí instalace filtru přidá do loggeru `uvicorn.error` jen jeden filtr a že `main.py` instalaci volá.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá `install_uvicorn_error_redaction()` dvakrát. Mezi filtry loggeru `uvicorn.error` musí být právě jeden `UvicornErrorIntegrityRedactionFilter`. Pak přečte `main.py` v nadřazené složce testů jako text a hledá řetězec `install_uvicorn_error_redaction()`.

**Vedlejší účinky:** Instalace filtru na logger procesu; čtení souboru zdroje.

**Chyby a meze:** Kontrola `main.py` je textová. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_r3_4_cisticka_padu_2026_11_03.py`

Soubor má 56 řádků (SHA-256 obsahu v LF `dd1179bd65a3982341b11d84046c870b92180aa15d944b3338c9ca4691e281ed`) a přidal ho commit `c297cf509` (3. 11. 2026). Hlídá čističku hlášení pádů z mobilu: odkaz na report pro lékaře, zvací kód a parametry OAuth `code` a `state` se v záznamu nahradí a záznam nejde do telemetrie. Commit `f1f3820c6` (4. 11. 2026) nahradil hodnotu `TOKEN` zjevně vymyšlenou. Modul běží bez databáze. Konstanta modulu: `TOKEN` (vymyšlená hodnota ve tvaru `token_urlsafe(32)`). Testy: 5 případů bez parametrizace; definic na stránce: 6.

**Platnost:** Testový kód repozitáře od `c297cf509` (3. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `e629a258b`.

<a id="symbol-58dda864df2241b4"></a>
### `_zaznam`

**ID:** `SYMBOL-58dda864df2241b4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_4_cisticka_padu_2026_11_03.py:14–21`

```python
def _zaznam(error="", stack=""):
```

**Účel:** Nechá router hlášení pádů zapsat očištěný záznam a vrátí ho.

**Vstupy:** `error` a `stack`: text chyby a výpis zásobníku, výchozí prázdné řetězce.

**Výstup:** Slovník záznamu s událostí `crash_report.logged_without_email`.

**Postup:** Importuje `routers.crash_report`, sestaví `CrashReportRequest` (verze aplikace `1.42.0`, platforma `android`, zadaná chyba a zásobník) a uvnitř `structlog.testing.capture_logs()` zavolá `_zaloguj_ocistene`. Vrátí první zachycený záznam s touto událostí.

**Vedlejší účinky:** Žádné mimo zachycení logu.

**Chyby a meze:** Když záznam nevznikne, `next` vyhodí `StopIteration` a test selže.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ce3fda19b541b8e7"></a>
### `test_r3_4_odkaz_reportu_bez_tokenu_2026_11_03`

**ID:** `SYMBOL-ce3fda19b541b8e7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_4_cisticka_padu_2026_11_03.py:24–29`

```python
def test_r3_4_odkaz_reportu_bez_tokenu_2026_11_03():
```

**Účel:** Hlídá, že odkaz na report pro lékaře v hlášení pádu ztratí token a zbytek textu zůstane čitelný.

**Vstupy:** Bez parametrů; konstanta `TOKEN` (vymyšlená hodnota ve tvaru `token_urlsafe(32)`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Chyba obsahuje požadavek na PDF reportu s tokenem v cestě `/report/`, zásobník obsahuje rámec souboru Dart a stejnou cestu. Token nesmí zůstat v poli `error` ani `stack_trace`; chyba musí obsahovat `/report/<redacted>/pdf` a „DioException“ a zásobník číslo řádku rámce.

**Vedlejší účinky:** Viz `_zaznam`.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c75027282882e4d4"></a>
### `test_r3_4_zvaci_kod_a_oauth_bez_hodnoty_2026_11_03`

**ID:** `SYMBOL-c75027282882e4d4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_4_cisticka_padu_2026_11_03.py:32–39`

```python
def test_r3_4_zvaci_kod_a_oauth_bez_hodnoty_2026_11_03():
```

**Účel:** Hlídá, že zvací kód, parametry OAuth `code` a `state` a kód za slovem „kod:“ se v hlášení pádu nahradí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Chyba obsahuje odkaz registrace aplikace s parametrem `invite_code`, návrat OAuth s `code` a `state` a text „kod:“ s vymyšleným kódem. Žádná ze čtyř vymyšlených hodnot nesmí v poli `error` zůstat; musí v něm být `invite_code=<redacted>` a „FormatException“.

**Vedlejší účinky:** Viz `_zaznam`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d8c9c607dbd9ac7a"></a>
### `test_r3_4_status_code_v_textu_zustava_2026_11_03`

**ID:** `SYMBOL-d8c9c607dbd9ac7a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_4_cisticka_padu_2026_11_03.py:42–45`

```python
def test_r3_4_status_code_v_textu_zustava_2026_11_03():
```

**Účel:** Hlídá, že čistička nemaže stavové kódy a kódy chyb, které tajemství nejsou.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Chyba „HttpException: status code: 403, error_code=E42“ musí po očištění dál obsahovat „status code: 403“ i `error_code=E42`.

**Vedlejší účinky:** Viz `_zaznam`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a992495f1f8ac880"></a>
### `test_r3_4_varovani_nejde_do_telemetrie_2026_11_03`

**ID:** `SYMBOL-a992495f1f8ac880` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_4_cisticka_padu_2026_11_03.py:48–51`

```python
def test_r3_4_varovani_nejde_do_telemetrie_2026_11_03():
```

**Účel:** Hlídá, že záznam hlášení pádu se do telemetrie neposílá, ale v logu kontejneru zůstane jako varování.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro jednoduchou chybu `StateError` musí mít záznam `telemetry` rovné `False` a `log_level` rovné „warning“.

**Vedlejší účinky:** Viz `_zaznam`.

**Chyby a meze:** Podle docstringu modulu je endpoint anonymní a varování dřív plnilo dohled. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-62613ec25ea16d9f"></a>
### `test_r3_4_assets_reportu_zustavaji_citelne_2026_11_03`

**ID:** `SYMBOL-62613ec25ea16d9f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_4_cisticka_padu_2026_11_03.py:54–56`

```python
def test_r3_4_assets_reportu_zustavaji_citelne_2026_11_03():
```

**Účel:** Hlídá, že cesta ke statickým souborům reportu `/report/_assets/` se nemaže jako token.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Chyba o nenačteném souboru `/report/_assets/chart.js` musí tuto cestu po očištění obsahovat beze změny.

**Vedlejší účinky:** Viz `_zaznam`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
