# Testy backendu: první správce – instalační kód, prázdné heslo správce, jazyk vět, slovenština jako čeština a migrace bez jména

[Reference](../README.md) · [Instalační kód](../backend/instalacni-kod.md#symbol-f98217f6154b0886) · [Domácnost a pozvánky](../backend/domacnost-pozvanky.md#symbol-08227180102a5112) · [Jazyk reportu a výběr jazyka](../backend/jazyk-reportu.md#symbol-3a2ffc08d56a8782) · [Životní cyklus a seed](../backend/zivotni-cyklus.md)

Šest testových modulů backendu z 29. 10. až 5. 11. 2026 hlídá vznik prvního správce na novém serveru: jednorázový instalační kód z logu (bez databáze i přes skutečný endpoint), prázdné heslo správce, které nechá správcem prvního registrovaného, věty odmítnutí v češtině, angličtině a slovenštině, slovenštinu jako češtinu při výběru jazyka a migraci 0101 bez jména majitele. Adresy, hesla, kódy, klíče a připojovací řetězce v testech jsou vymyšlené a tato stránka je neuvádí.

**Platnost:** Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; všechny testové soubory této stránky jsou v této revizi shodné s HEAD `60cfb7572`.

Stránka popisuje 71 definic: 36 testových funkcí (46 případů po rozepsání parametrizace), 11 pomocných funkcí, 4 fixtures a 6 pomocných tříd s 14 metodami. Vnořené funkce, vnořené třídy a anonymní funkce jsou součástí karty rodiče. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_r3_8_setup_token_2026_10_31.py`

Soubor má 299 řádků (SHA-256 obsahu v LF `4c45eb1c469cf3f09f5968ed431f54a8d7c0ebf1b316ec0311be76fb3ce3b056`) a přidal ho commit `44fe16bcd` (30. 10. 2026). Hlídá jednorázový instalační kód prvního správce bez databáze: start prázdného serveru (žádný účet a prázdné heslo správce) vytvoří kód a jednou ho vypíše do logu a první účet se správcem stane jen s tímto kódem v poli `invite_code`, pak kód zanikne. Na serveru s účty se registrace nemění. Docstring uvádí, že modul běží bez databáze (`--noconftest`) a že databázová varianta je v samostatném modulu. Konstanta modulu: `_PW` (syntetické heslo). Testů: 13, po rozepsání parametrizace 14 případů; definic na stránce: 27.

**Platnost:** Testový kód repozitáře od `44fe16bcd` (30. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-1cf4d6b4526d0dfd"></a>
### `_AuditSpy`

**ID:** `SYMBOL-1cf4d6b4526d0dfd` · **Druh:** třída · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:28–33`

```python
class _AuditSpy:
```

**Účel:** Pomocná třída nahradí repozitář auditu a zapamatuje si zapsané akce.

**Vstupy:** Bez parametrů konstruktoru.

**Výstup:** Objekt s atributem `akce` (seznam jmen akcí).

**Postup:** Metody `__init__` a `create` (samostatné karty).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_sluzba`.

**Čas a životní cyklus:** Objekt žije po dobu jednoho testu.

<a id="symbol-4fcbd954d649293e"></a>
### `_AuditSpy.__init__`

**ID:** `SYMBOL-4fcbd954d649293e` · **Druh:** metoda · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:29–30`

```python
def __init__(self):
```

**Účel:** Konstruktor připraví prázdný seznam akcí.

**Vstupy:** `self`.

**Výstup:** Žádný (`None`).

**Postup:** Nastaví `self.akce = []`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Vytvoření `_AuditSpy` v `_sluzba`.

**Čas a životní cyklus:** Synchronní metoda.

<a id="symbol-cbc0bd6a8bd50b29"></a>
### `_AuditSpy.create`

**ID:** `SYMBOL-cbc0bd6a8bd50b29` · **Druh:** metoda · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:32–33`

```python
async def create(self, **kw):
```

**Účel:** Náhrada zápisu do auditu: uloží jen jméno akce.

**Vstupy:** Pojmenované argumenty zápisu auditu; povinné je `action`.

**Výstup:** Žádný (`None`).

**Postup:** Připíše `kw["action"]` do `self.akce`.

**Vedlejší účinky:** Změna seznamu v paměti.

**Chyby a meze:** Chybějící `action` skončí výjimkou `KeyError`.

**Volající a návaznosti:** `AuthService.register_first_admin` při testech.

**Čas a životní cyklus:** Asynchronní metoda.

<a id="symbol-6b229d42b7f48460"></a>
### `_sluzba`

**ID:** `SYMBOL-6b229d42b7f48460` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:36–60`

```python
def _sluzba(monkeypatch, *, prazdny: bool = True):
```

**Účel:** Pomocná funkce sestaví `AuthService` bez databáze s nastavitelnou prázdností serveru a zachycením zakládání účtu.

**Vstupy:** `monkeypatch`; pojmenovaný `prazdny` (výchozí `True`).

**Výstup:** Dvojice (služba, seznam `zalozeno`).

**Postup:** Nahradí `household_invite_service.server_je_prazdny_pod_zamkem` vnořenou funkcí `_prazdnost`, která vrací `prazdny`. Vnořená třída `_Db` počítá volání `commit` v atributu třídy `commits`. Službu vytvoří přes `AuthService.__new__` bez konstruktoru, nastaví jí `db` (instance `_Db`) a `audit_repo` (`_AuditSpy`) a metodu `_zaloz_ucet` nahradí vnořenou funkcí `_zaloz`, která připíše (e-mail, pojmenované argumenty) do `zalozeno` a vrátí objekt s `id` 1.

**Vedlejší účinky:** Dočasná náhrada funkce ve službě pozvánek domácnosti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy služby v modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-2ec2289b198f9ea5"></a>
### `_cisty_stav`

**ID:** `SYMBOL-2ec2289b198f9ea5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:64–72`

```python
def _cisty_stav(monkeypatch):
```

**Dekorátory:** `@pytest.fixture(autouse=True)`

**Účel:** Fixture pro každý test modulu vypne první správce z e-mailu, veřejnou i studijní registraci a smaže instalační kód před testem i po něm.

**Vstupy:** Fixture `monkeypatch`; automaticky použitá (`autouse=True`).

**Výstup:** Generátor; testu nic nepředává.

**Postup:** V `settings` nastaví `first_admin_email` na prázdný text a `enable_registration` a `study_mode` na `False`; zavolá `setup_token_service.zanikni()`, předá řízení testu a po něm zavolá `zanikni()` znovu.

**Vedlejší účinky:** Dočasné náhrady nastavení; smazání kódu v paměti procesu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest před a po každém testu modulu.

**Čas a životní cyklus:** Fixture s rozsahem jednoho testu.

<a id="symbol-a79e511229a4f8e4"></a>
### `_req`

**ID:** `SYMBOL-a79e511229a4f8e4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:75–76`

```python
def _req(email="kdokoli@example.test", kod=None):
```

**Účel:** Pomocná funkce sestaví zjednodušený požadavek registrace.

**Vstupy:** `email` (výchozí vymyšlená adresa v doméně `example.test`); `kod` (výchozí `None`).

**Výstup:** Objekt `SimpleNamespace` s poli `email`, `password` (konstanta `_PW`) a `invite_code`.

**Postup:** Vrátí `SimpleNamespace(email=email, password=_PW, invite_code=kod)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy služby v modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-4806b04699b6f110"></a>
### `test_verejna_registrace_bez_tokenu_neni_spravce_2026_10_31`

**ID:** `SYMBOL-4806b04699b6f110` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:80–90`

```python
def test_verejna_registrace_bez_tokenu_neni_spravce_2026_10_31(monkeypatch, flag):
```

**Dekorátory:** `@pytest.mark.parametrize("flag", ["enable_registration", "study_mode"])`

**Účel:** Hlídá podle docstringu, že na prázdném serveru se zapnutou veřejnou nebo studijní registrací se bez instalačního kódu správcem nikdo nestane.

**Vstupy:** Fixture `monkeypatch`; parametr `flag`: `enable_registration` a `study_mode`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapne příslušné nastavení, vytvoří instalační kód a sestaví službu. `register_first_admin` s jiným kódem (studijním) musí vrátit `False` (běžná cesta registrace), žádný účet ani záznam auditu nevznikne a instalační kód zůstane aktivní.

**Vedlejší účinky:** Dočasné náhrady nastavení; kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b54371999ef6f9db"></a>
### `test_bez_tokenu_spravce_nevznikne_2026_10_31`

**ID:** `SYMBOL-b54371999ef6f9db` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:95–106`

```python
def test_bez_tokenu_spravce_nevznikne_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že bez instalačního kódu první správce nevznikne a kód se neprozradí.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoří kód a sestaví službu. `register_first_admin` bez kódu musí vyhodit `HTTPException` 403, jejíž `detail` kód neobsahuje; účet nevznikne, audit má jedinou akci `auth.register_first_admin_rejected` a kód zůstane aktivní (chybný pokus ho nespálí).

**Vedlejší účinky:** Kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-94ffaf790d5c74bf"></a>
### `test_spatny_token_spravce_nevznikne_2026_10_31`

**ID:** `SYMBOL-94ffaf790d5c74bf` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:109–119`

```python
def test_spatny_token_spravce_nevznikne_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že se špatným instalačním kódem první správce nevznikne.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoří kód a zvolí jiný kód stejného tvaru (pro případ shody náhodného kódu má náhradní). `register_first_admin` s ním musí vyhodit 403 bez kódu v `detail` a účet nevznikne.

**Vedlejší účinky:** Kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2b25eac8b5de9171"></a>
### `test_bez_vygenerovaneho_tokenu_spravce_nevznikne_2026_10_31`

**ID:** `SYMBOL-2b25eac8b5de9171` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:122–132`

```python
def test_bez_vygenerovaneho_tokenu_spravce_nevznikne_2026_10_31(monkeypatch):
```

**Účel:** Hlídá podle docstringu, že prázdný server bez kódu v paměti (například po smazání všech účtů za běhu) odmítne prvního správce s větou, jak kód získat.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód nevytvoří. `register_first_admin` s kódem musí vyhodit 403 s `detail` rovným `ZPRAVA_PRVNI_SPRAVCE_KOD_NEPLATI` a účet nevznikne.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c4ccb99a3cb8a660"></a>
### `test_spravny_token_zalozi_spravce_a_zanikne_2026_10_31`

**ID:** `SYMBOL-c4ccb99a3cb8a660` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:135–146`

```python
def test_spravny_token_zalozi_spravce_a_zanikne_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že správný instalační kód, i opsaný malými písmeny s mezerami, založí správce a pak zanikne.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoří kód a převede ho na malá písmena s mezerami místo pomlček. `register_first_admin` s ním musí vrátit `True`; zachycené založení musí mít `is_admin` `True` a `created_via` `first_admin`. Kód potom nesmí být aktivní a `over(kód)` musí vrátit `False`.

**Vedlejší účinky:** Kód v paměti zanikne.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1146fd8abfa5558f"></a>
### `test_token_a_first_admin_email_plati_oba_2026_10_31`

**ID:** `SYMBOL-1146fd8abfa5558f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:149–160`

```python
def test_token_a_first_admin_email_plati_oba_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že při nastaveném e-mailu prvního správce musí sedět kód i e-mail.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `first_admin_email` na vymyšlenou adresu s velkými písmeny a vytvoří kód. Se správným kódem a jiným e-mailem musí `register_first_admin` vyhodit výjimku s `detail` rovným `ZPRAVA_PRVNI_SPRAVCE_JINY_EMAIL`, účet nevznikne a kód zůstane aktivní. Se správným kódem a nastaveným e-mailem malými písmeny musí vrátit `True`.

**Vedlejší účinky:** Dočasná náhrada nastavení; kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c561eb236c7672f3"></a>
### `test_server_s_ucty_token_nehraje_roli_2026_10_31`

**ID:** `SYMBOL-c561eb236c7672f3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:165–172`

```python
def test_server_s_ucty_token_nehraje_roli_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že na serveru, kde už účty jsou, cesta prvního správce nic nedělá.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Sestaví službu s `prazdny=False`. `register_first_admin` bez kódu i s libovolným kódem musí vrátit `False`; účet ani záznam auditu nevznikne a žádný kód není aktivní.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-44d5673dc0aba1a6"></a>
### `_Vysledek`

**ID:** `SYMBOL-44d5673dc0aba1a6` · **Druh:** třída · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:175–180`

```python
class _Vysledek:
```

**Účel:** Pomocná třída nahradí výsledek dotazu databáze s jednou předanou hodnotou.

**Vstupy:** Konstruktor s parametrem `hodnota`.

**Výstup:** Objekt s metodou `scalar_one_or_none`.

**Postup:** Metody `__init__` a `scalar_one_or_none` (samostatné karty).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_Session.execute`.

**Čas a životní cyklus:** Objekt žije po dobu jednoho testu.

<a id="symbol-2bc8c124a6ee2af6"></a>
### `_Vysledek.__init__`

**ID:** `SYMBOL-2bc8c124a6ee2af6` · **Druh:** metoda · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:176–177`

```python
def __init__(self, hodnota):
```

**Účel:** Konstruktor uloží hodnotu výsledku.

**Vstupy:** `self`; `hodnota`.

**Výstup:** Žádný (`None`).

**Postup:** Nastaví `self._h = hodnota`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_Session.execute`.

**Čas a životní cyklus:** Synchronní metoda.

<a id="symbol-64d8c6c7dd97e7bf"></a>
### `_Vysledek.scalar_one_or_none`

**ID:** `SYMBOL-64d8c6c7dd97e7bf` · **Druh:** metoda · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:179–180`

```python
def scalar_one_or_none(self):
```

**Účel:** Vrátí uloženou hodnotu jako výsledek dotazu.

**Vstupy:** `self`.

**Výstup:** Uložená hodnota (`None` znamená žádný řádek).

**Postup:** Vrátí `self._h`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `seed.run_seed_if_empty` při testech startu.

**Čas a životní cyklus:** Synchronní metoda.

<a id="symbol-c8c5c297ae7d8ce1"></a>
### `_Session`

**ID:** `SYMBOL-c8c5c297ae7d8ce1` · **Druh:** třída · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:183–194`

```python
class _Session:
```

**Účel:** Pomocná třída nahradí relaci databáze pro start serveru: jako asynchronní správce kontextu vrátí na každý dotaz předaného uživatele.

**Vstupy:** Konstruktor s parametrem `uzivatel` (objekt znamená „účet existuje“, `None` prázdný server).

**Výstup:** Objekt použitelný v `async with` s metodou `execute`.

**Postup:** Metody `__init__`, `__aenter__`, `__aexit__` a `execute` (samostatné karty).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy startu serveru přes náhradu `seed.AsyncSessionLocal`.

**Čas a životní cyklus:** Objekt žije po dobu jednoho testu.

<a id="symbol-edc4d7bb59639071"></a>
### `_Session.__init__`

**ID:** `SYMBOL-edc4d7bb59639071` · **Druh:** metoda · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:184–185`

```python
def __init__(self, uzivatel):
```

**Účel:** Konstruktor uloží uživatele, kterého vrátí dotazy.

**Vstupy:** `self`; `uzivatel`.

**Výstup:** Žádný (`None`).

**Postup:** Nastaví `self._u = uzivatel`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Anonymní funkce nahrazující `AsyncSessionLocal`.

**Čas a životní cyklus:** Synchronní metoda.

<a id="symbol-46da76d7b173f85b"></a>
### `_Session.__aenter__`

**ID:** `SYMBOL-46da76d7b173f85b` · **Druh:** metoda · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:187–188`

```python
async def __aenter__(self):
```

**Účel:** Vstup do kontextu vrátí samotnou relaci.

**Vstupy:** `self`.

**Výstup:** Tentýž objekt.

**Postup:** Vrátí `self`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `async with` v kódu startu serveru.

**Čas a životní cyklus:** Asynchronní metoda.

<a id="symbol-f0caa6857b8eb676"></a>
### `_Session.__aexit__`

**ID:** `SYMBOL-f0caa6857b8eb676` · **Druh:** metoda · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:190–191`

```python
async def __aexit__(self, *a):
```

**Účel:** Výstup z kontextu nic neuklízí a výjimky nepotlačí.

**Vstupy:** `self`; argumenty výjimky.

**Výstup:** `False`.

**Postup:** Vrátí `False`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Výjimka z bloku se šíří dál.

**Volající a návaznosti:** `async with` v kódu startu serveru.

**Čas a životní cyklus:** Asynchronní metoda.

<a id="symbol-81465d4912a5ec6c"></a>
### `_Session.execute`

**ID:** `SYMBOL-81465d4912a5ec6c` · **Druh:** metoda · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:193–194`

```python
async def execute(self, _q):
```

**Účel:** Náhrada dotazu: vrátí výsledek s uloženým uživatelem, ať je dotaz jakýkoli.

**Vstupy:** `self`; `_q`: dotaz (nečte se).

**Výstup:** Objekt `_Vysledek` s uloženým uživatelem.

**Postup:** Vrátí `_Vysledek(self._u)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `seed.run_seed_if_empty` při testech startu.

**Čas a životní cyklus:** Asynchronní metoda.

<a id="symbol-056da9feb77c8e85"></a>
### `test_start_serveru_s_ucty_token_nevytvori_2026_10_31`

**ID:** `SYMBOL-056da9feb77c8e85` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:197–208`

```python
def test_start_serveru_s_ucty_token_nevytvori_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že start serveru, kde účet existuje, instalační kód nevytvoří.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví prázdné `admin_password` a `seed.AsyncSessionLocal` nahradí anonymní funkcí vracející `_Session` s existujícím uživatelem. Při zachytávání logu (`structlog.testing.capture_logs`) spustí `run_seed_if_empty`. V událostech musí být `seed.skipped`, nesmí být `seed.first_admin_setup_token` a kód nesmí být aktivní.

**Vedlejší účinky:** Dočasné náhrady nastavení a továrny relací.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-768be5b95c70dc37"></a>
### `test_start_s_admin_password_token_nevytvori_2026_10_31`

**ID:** `SYMBOL-768be5b95c70dc37` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:211–224`

```python
def test_start_s_admin_password_token_nevytvori_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že s nastaveným heslem správce start instalační kód nevytvoří ani na prázdném serveru.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `admin_password` na neprázdné vymyšlené heslo, `AsyncSessionLocal` na `_Session` bez uživatele a `seed._seed` na vnořenou funkci `_seed_nic`, která nic nedělá. Po `run_seed_if_empty` nesmí být v událostech logu `seed.first_admin_setup_token` a kód nesmí být aktivní.

**Vedlejší účinky:** Dočasné náhrady nastavení a funkcí modulu `seed`.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5836117af47afdd9"></a>
### `test_start_prazdneho_serveru_vypise_token_jednou_2026_10_31`

**ID:** `SYMBOL-5836117af47afdd9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:229–246`

```python
def test_start_prazdneho_serveru_vypise_token_jednou_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že start prázdného serveru bez hesla správce vytvoří instalační kód a vypíše ho do logu právě jednou a bez příznaku chyby.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví prázdné `admin_password` a `_Session` bez uživatele a spustí `run_seed_if_empty` se zachytáváním logu. Událost `seed.first_admin_setup_token` musí být právě jedna; její `setup_kod` musí být aktivní a `over` ho musí přijmout. Řádek nesmí nést žádný ze značek chyby `_WARNING_ERROR_MARKERS` (podle komentáře, aby nešel do telemetrie chyb) a kód se nesmí objevit v žádném jiném řádku logu.

**Vedlejší účinky:** Dočasné náhrady nastavení a továrny relací; kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c42e43353ad687ff"></a>
### `test_router_s_kodem_zkusi_prvniho_spravce_2026_10_31`

**ID:** `SYMBOL-c42e43353ad687ff` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:251–270`

```python
def test_router_s_kodem_zkusi_prvniho_spravce_2026_10_31():
```

**Účel:** Hlídá, že router registrace s kódem v poli „Kód pozvánky“ nejdřív zkusí cestu prvního správce a kód nevrátí v odpovědi.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořená třída `_Sluzba` má metody `register_first_admin` a `register_household`, které zapíšou jméno cesty a kód do seznamu a vrátí `True`. `routers.auth.register` se zavolá s `RegisterRequest` (vymyšlená adresa, syntetický kód). Seznam musí obsahovat jen volání cesty prvního správce s kódem a textová podoba odpovědi nesmí kód obsahovat.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4548b4cc8c05bfe4"></a>
### `test_router_server_s_ucty_kod_jde_na_pozvanku_jako_driv_2026_10_31`

**ID:** `SYMBOL-4548b4cc8c05bfe4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:273–291`

```python
def test_router_server_s_ucty_kod_jde_na_pozvanku_jako_driv_2026_10_31():
```

**Účel:** Hlídá, že na serveru s účty router kód předá pozvánce domácnosti jako dřív.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořená třída `_Sluzba`: `register_first_admin` zapíše své jméno a vrátí `False` (server s účty), `register_household` zapíše své jméno a vrátí `True`. Po zavolání `register` musí seznam obsahovat obě cesty v tomto pořadí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bb22dbdadb268639"></a>
### `test_access_log_maskuje_invite_code_2026_10_31`

**ID:** `SYMBOL-bb22dbdadb268639` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_2026_10_31.py:296–299`

```python
def test_access_log_maskuje_invite_code_2026_10_31():
```

**Účel:** Hlídá, že kód v parametru `invite_code` adresy se v access logu maskuje.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `utils.access_log._redact_query` s dotazem obsahujícím `invite_code` a další parametr nesmí vrátit text se začátkem kódu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_r3_8_setup_token_db_2026_10_31.py`

Soubor má 150 řádků (SHA-256 obsahu v LF `980b3fe3efc47f30e9bf3949ce30479b309e0eb446b7d8ab40b6cf35551c249c`) a přidal ho commit `44fe16bcd` (30. 10. 2026). Hlídá tentýž instalační kód přes skutečný endpoint `POST /api/v1/auth/register` a databázi PostgreSQL (podle docstringu se tak uplatní i transakční zámek). Docstring uvádí, že bez databáze modul lokálně nepoběží. Konstanta modulu: `_PW`. Testů: 5, bez parametrizace; definic na stránce: 10.

**Platnost:** Testový kód repozitáře od `44fe16bcd` (30. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-03c2808ea348f313"></a>
### `_rezim`

**ID:** `SYMBOL-03c2808ea348f313` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:23–34`

```python
def _rezim(monkeypatch):
```

**Dekorátory:** `@pytest.fixture(autouse=True)`

**Účel:** Fixture pro každý test modulu vypne veřejnou a studijní registraci a první správce z e-mailu a vyčistí omezovač a instalační kód.

**Vstupy:** Fixture `monkeypatch`; automaticky použitá (`autouse=True`).

**Výstup:** Generátor; testu nic nepředává.

**Postup:** V `settings` nastaví `enable_registration` a `study_mode` na `False` a `first_admin_email` na prázdný text, vyprázdní `rate_limit._buckets` a zavolá `setup_token_service.zanikni()`. Po testu znovu `zanikni()` a vyprázdnění `_buckets`.

**Vedlejší účinky:** Dočasné náhrady nastavení; stav omezovače a kódu v paměti procesu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest před a po každém testu modulu.

**Čas a životní cyklus:** Fixture s rozsahem jednoho testu.

<a id="symbol-5dbb726c9b749e7b"></a>
### `_email`

**ID:** `SYMBOL-5dbb726c9b749e7b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:37–38`

```python
def _email() -> str:
```

**Účel:** Pomocná funkce vytvoří jedinečnou vymyšlenou adresu pro test.

**Vstupy:** Bez parametrů.

**Výstup:** Text adresy s náhodnou částí z `uuid4` v místní testovací doméně.

**Postup:** Složí předponu, prvních deset znaků `uuid4().hex` a místní doménu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-853f9bf86e2332a0"></a>
### `prazdny_server`

**ID:** `SYMBOL-853f9bf86e2332a0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:42–50`

```python
async def prazdny_server(db, monkeypatch):
```

**Dekorátory:** `@pytest_asyncio.fixture`

**Účel:** Fixture podle docstringu nasimuluje prázdný server i v testovací databázi, kde už jsou jiné účty.

**Vstupy:** Fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a `monkeypatch`.

**Výstup:** Nic (`None`).

**Postup:** Zapamatuje si `id` všech účtů, které v databázi už jsou. `household_invite_service._nejaky_uzivatel` nahradí vnořenou funkcí `_nejaky_novy`, která vrátí `True`, jen když v databázi přibyl účet mimo zapamatované.

**Vedlejší účinky:** Dočasná náhrada funkce ve službě pozvánek domácnosti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy prázdného serveru v modulu.

**Čas a životní cyklus:** Asynchronní fixture (`pytest_asyncio.fixture`) s rozsahem jednoho testu.

<a id="symbol-9f039961442c6cb3"></a>
### `_registruj`

**ID:** `SYMBOL-9f039961442c6cb3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:53–57`

```python
async def _registruj(client, email, code=None):
```

**Účel:** Pomocná funkce pošle registraci přes skutečný endpoint.

**Vstupy:** `client`; `email`; `code` (výchozí `None`).

**Výstup:** Odpověď HTTP.

**Postup:** Sestaví tělo s e-mailem a heslem z konstanty `_PW`, s kódem jen když je zadaný (`invite_code`), a pošle `POST /api/v1/auth/register`.

**Vedlejší účinky:** Registrace může v testovací databázi založit účet.

**Chyby a meze:** Žádné vlastní ošetření chyb.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-9ed07fda770edd55"></a>
### `_uzivatel`

**ID:** `SYMBOL-9ed07fda770edd55` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:60–61`

```python
async def _uzivatel(db, email):
```

**Účel:** Pomocná funkce najde účet podle e-mailu.

**Vstupy:** `db`; `email`.

**Výstup:** Objekt `User`, nebo `None`.

**Postup:** Dotaz `select(User).where(User.email == email)`, `scalar_one_or_none()`.

**Vedlejší účinky:** Jen čtení.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Asynchronní pomocná funkce.

<a id="symbol-1b86a4a20bb04920"></a>
### `test_db_bez_tokenu_spravce_nevznikne_2026_10_31`

**ID:** `SYMBOL-1b86a4a20bb04920` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:65–76`

```python
async def test_db_bez_tokenu_spravce_nevznikne_2026_10_31(client, db, prazdny_server):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá přes skutečný endpoint a databázi, že bez kódu ani se špatným kódem první správce nevznikne.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `prazdny_server`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoří kód. Registrace bez kódu musí mít stav 403, odpověď kód neobsahuje a účet nevznikne. Registrace se špatným kódem musí mít stav 403 bez kódu v odpovědi a účet nevznikne.

**Vedlejší účinky:** Kód v paměti; čtení testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-ef0b9d0c2f7995d8"></a>
### `test_db_bez_vygenerovaneho_tokenu_spravce_nevznikne_2026_10_31`

**ID:** `SYMBOL-ef0b9d0c2f7995d8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:80–86`

```python
async def test_db_bez_vygenerovaneho_tokenu_spravce_nevznikne_2026_10_31(client, db, prazdny_server):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že bez kódu v paměti registrace s kódem nezaloží účet.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `prazdny_server`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Registrace s kódem, který server nevytvořil, musí mít stav 403 a účet nevznikne.

**Vedlejší účinky:** Čtení testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-6742930afd185f36"></a>
### `test_db_s_tokenem_vznikne_spravce_a_token_zanikne_2026_10_31`

**ID:** `SYMBOL-6742930afd185f36` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:90–107`

```python
async def test_db_s_tokenem_vznikne_spravce_a_token_zanikne_2026_10_31(client, db, prazdny_server):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá, že se správným kódem vznikne správce, kód zanikne a podruhé už nikoho nezaloží.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a fixture `prazdny_server`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoří kód a zaregistruje s ním novou adresu: stav 202, odpověď kód neobsahuje, účet má `is_admin` `True` a `created_via` `first_admin` a kód už není aktivní. Registrace jiné adresy s týmž kódem musí mít stav 403 (server už prázdný není a kód není pozvánka) a účet nevznikne.

**Vedlejší účinky:** Zápis do testovací databáze (správce).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-01db06c72b6ca942"></a>
### `test_db_server_se_spravcem_registrace_jako_driv_2026_10_31`

**ID:** `SYMBOL-01db06c72b6ca942` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:111–133`

```python
async def test_db_server_se_spravcem_registrace_jako_driv_2026_10_31(client, db):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá podle docstringu, že na serveru se správcem se registrace nemění: bez kódu 404, s pozvánkou domácnosti běžný účet.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi) a fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Založí správce a přes `vytvor_pozvanku` mu vytvoří pozvánku domácnosti. Registrace bez kódu musí mít stav 404 a účet nevznikne. Registrace s kódem pozvánky musí mít stav 202 a účet bez práv správce; instalační kód není aktivní.

**Vedlejší účinky:** Zápis do testovací databáze (správce, pozvánka, člen).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.

<a id="symbol-ac1bf6ae16ff5c17"></a>
### `test_db_verejna_registrace_bez_tokenu_neni_spravce_2026_10_31`

**ID:** `SYMBOL-ac1bf6ae16ff5c17` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_8_setup_token_db_2026_10_31.py:137–150`

```python
async def test_db_verejna_registrace_bez_tokenu_neni_spravce_2026_10_31(client, db, prazdny_server, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá podle docstringu, že na prázdném serveru se zapnutou veřejnou registrací vznikne bez kódu jen běžný účet (dřív správce).

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí), fixture `prazdny_server` a `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapne `enable_registration` a vytvoří kód. Registrace bez kódu musí mít stav 202 a vzniklý účet nesmí mít práva správce ani `created_via` `first_admin`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.


## Soubor `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py`

Soubor má 154 řádků (SHA-256 obsahu v LF `6c44272c0fda3aaad953bb8d525e010a515f62e0d501610d513258499d8a61cc`) a přidal ho commit `03dfd3b5c` (29. 10. 2026). Hlídá, že prázdné heslo správce (`ADMIN_PASSWORD`) znamená, že správcem se stane první registrovaný: start v produkčním prostředí projde, seed správce nezaloží a první registrace s instalačním kódem vytvoří správce. S nastaveným heslem seed správce založí jako dřív a slabé nastavené heslo start dál zastaví. Modul na začátku doplní do proměnných prostředí syntetické výchozí hodnoty pro testy. Commit `44fe16bcd` (30. 10. 2026) doplnil do databázového testu instalační kód. Konstanty modulu: `_JWT`, `_DB_URL` a `_PW` (syntetické hodnoty, stránka je neuvádí). Testů: 6, bez parametrizace; definic na stránce: 12.

**Platnost:** Testový kód repozitáře od `03dfd3b5c` (29. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-8523f3fb76ed0f8b"></a>
### `_nastaveni`

**ID:** `SYMBOL-8523f3fb76ed0f8b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:35–42`

```python
def _nastaveni(**kw):
```

**Účel:** Pomocná funkce sestaví `Settings` pro produkční prostředí se syntetickými hodnotami a dovolí je přepsat.

**Vstupy:** Pojmenované argumenty, které přepíšou výchozí hodnoty.

**Výstup:** Objekt `Settings`, nebo výjimka validace.

**Postup:** Výchozí slovník: bez souboru `.env` (`_env_file=None`), `environment` `production`, syntetický připojovací řetězec databáze z konstanty `_DB_URL`, klíč JWT z konstanty `_JWT`, silné vymyšlené heslo správce a prázdné klíče pro stav a Garmin. Doplní předané hodnoty a vrátí `Settings(**base)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neplatné hodnoty skončí `ValidationError`.

**Volající a návaznosti:** Testy konfigurace v modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-d4cc7d609e65ee8a"></a>
### `_FalesnaDB`

**ID:** `SYMBOL-d4cc7d609e65ee8a` · **Druh:** třída · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:45–63`

```python
class _FalesnaDB:
```

**Účel:** Pomocná třída podle docstringu zapisuje, co by seed vložil, bez PostgreSQL.

**Vstupy:** Bez parametrů konstruktoru.

**Výstup:** Objekt s atributy `pridano`, `_id` a `commitnuto`.

**Postup:** Metody `__init__`, `add`, `flush` a `commit` (samostatné karty).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy seedu v modulu.

**Čas a životní cyklus:** Objekt žije po dobu jednoho testu.

<a id="symbol-03992268de4b7371"></a>
### `_FalesnaDB.__init__`

**ID:** `SYMBOL-03992268de4b7371` · **Druh:** metoda · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:48–51`

```python
def __init__(self):
```

**Účel:** Konstruktor připraví prázdný seznam vložených objektů, čítač `id` a příznak potvrzení.

**Vstupy:** `self`.

**Výstup:** Žádný (`None`).

**Postup:** Nastaví `pridano` na prázdný seznam, `_id` na 0 a `commitnuto` na `False`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Vytvoření `_FalesnaDB`.

**Čas a životní cyklus:** Synchronní metoda.

<a id="symbol-d9b2916fcf2e57fb"></a>
### `_FalesnaDB.add`

**ID:** `SYMBOL-d9b2916fcf2e57fb` · **Druh:** metoda · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:53–54`

```python
def add(self, obj):
```

**Účel:** Náhrada `add`: objekt jen připíše do seznamu.

**Vstupy:** `self`; `obj`.

**Výstup:** Žádný (`None`).

**Postup:** Připíše `obj` do `pridano`.

**Vedlejší účinky:** Změna seznamu v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `seed._seed` při testech.

**Čas a životní cyklus:** Synchronní metoda.

<a id="symbol-5f7acdf285068aae"></a>
### `_FalesnaDB.flush`

**ID:** `SYMBOL-5f7acdf285068aae` · **Druh:** metoda · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:56–60`

```python
async def flush(self):
```

**Účel:** Náhrada `flush`: objektům bez `id` přidělí pořadová čísla.

**Vstupy:** `self`.

**Výstup:** Žádný (`None`).

**Postup:** Projde `pridano` a každému objektu, jehož `id` chybí nebo je `None`, zvýší čítač a přiřadí ho jako `id`.

**Vedlejší účinky:** Změna objektů v paměti.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `seed._seed` při testech.

**Čas a životní cyklus:** Asynchronní metoda.

<a id="symbol-74800eff251bb7c6"></a>
### `_FalesnaDB.commit`

**ID:** `SYMBOL-74800eff251bb7c6` · **Druh:** metoda · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:62–63`

```python
async def commit(self):
```

**Účel:** Náhrada `commit`: jen nastaví příznak potvrzení.

**Vstupy:** `self`.

**Výstup:** Žádný (`None`).

**Postup:** Nastaví `commitnuto` na `True`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `seed._seed` při testech.

**Čas a životní cyklus:** Asynchronní metoda.

<a id="symbol-79dc7f4c38ef54ba"></a>
### `test_prazdne_heslo_neblokuje_start_v_production_2026_10_29`

**ID:** `SYMBOL-79dc7f4c38ef54ba` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:68–69`

```python
def test_prazdne_heslo_neblokuje_start_v_production_2026_10_29():
```

**Účel:** Hlídá, že prázdné heslo správce v produkčním prostředí nezastaví načtení nastavení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_nastaveni(admin_password="")` musí projít a mít `admin_password` prázdné.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-dbd392112384a769"></a>
### `test_nastavene_slabe_heslo_dal_blokuje_production_2026_10_29`

**ID:** `SYMBOL-dbd392112384a769` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:72–74`

```python
def test_nastavene_slabe_heslo_dal_blokuje_production_2026_10_29():
```

**Účel:** Hlídá, že nastavené slabé heslo správce v produkčním prostředí načtení nastavení dál zastaví.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_nastaveni` se zástupným heslem ze šablony musí vyhodit `ValidationError` se zprávou obsahující `ADMIN_PASSWORD`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-93d27242718a0745"></a>
### `test_prazdne_heslo_seed_spravce_nezaklada_2026_10_29`

**ID:** `SYMBOL-93d27242718a0745` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:79–85`

```python
def test_prazdne_heslo_seed_spravce_nezaklada_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že s prázdným heslem seed správce nezaloží a server zůstane prázdný.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `admin_password` na prázdný text. `admin_seed_vypnut()` musí vrátit `True`; `seed._seed` nad `_FalesnaDB` nesmí nic vložit ani potvrdit.

**Vedlejší účinky:** Dočasná náhrada nastavení.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-33f88ea5f010c18d"></a>
### `test_heslo_z_mezer_je_prazdne_2026_10_29`

**ID:** `SYMBOL-33f88ea5f010c18d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:88–90`

```python
def test_heslo_z_mezer_je_prazdne_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že heslo jen z mezer se bere jako prázdné.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `admin_password` na tři mezery; `admin_seed_vypnut()` musí vrátit `True`.

**Vedlejší účinky:** Dočasná náhrada nastavení.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bc59902db7fa8924"></a>
### `test_nastavene_heslo_seed_zalozi_spravce_jako_driv_2026_10_29`

**ID:** `SYMBOL-bc59902db7fa8924` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:93–106`

```python
def test_nastavene_heslo_seed_zalozi_spravce_jako_driv_2026_10_29(monkeypatch):
```

**Účel:** Hlídá, že s nastaveným heslem seed založí správce jako dřív.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `admin_password` na konstantu `_PW` a `admin_email` na vymyšlenou adresu s velkými písmeny. `admin_seed_vypnut()` musí vrátit `False`. Po `seed._seed` nad `_FalesnaDB` musí být vložen právě jeden `User` s `is_admin` `True`, uživatelským jménem `admin`, adresou převedenou na malá písmena a otiskem hesla, který není heslem samým; změny musí být potvrzené.

**Vedlejší účinky:** Dočasné náhrady nastavení.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f27b432a6894b8ae"></a>
### `test_db_prazdne_heslo_bez_seedu_prvni_registrace_spravce_2026_10_29`

**ID:** `SYMBOL-f27b432a6894b8ae` · **Druh:** funkce · **Zdroj:** `backend/tests/test_vv_s5_admin_heslo_prazdne_2026_10_29.py:112–154`

```python
async def test_db_prazdne_heslo_bez_seedu_prvni_registrace_spravce_2026_10_29(client, db, monkeypatch):
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá v databázi, že s prázdným heslem seed nic nezaloží a první registrace s instalačním kódem z logu vytvoří správce.

**Vstupy:** Fixture `client` (testovací klient HTTP nad aplikací napojený na testovací databázi), fixture `db` (relace testovací databáze PostgreSQL, na konci testu se transakce vrátí) a `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví prázdné `admin_password`, vypne veřejnou a studijní registraci a vyprázdní `rate_limit._buckets`. Zapamatuje si existující účty a `_nejaky_uzivatel` nahradí vnořenou funkcí `_nejaky_novy` (jako fixture `prazdny_server` v modulu databázových testů instalačního kódu). `seed._seed(db)` nesmí přidat žádný účet. Při zachytávání logu zavolá `vypis_instalacni_kod()` a z události `seed.first_admin_setup_token` vezme `setup_kod`. Registrace nové adresy s tímto kódem v `invite_code` musí mít stav 202 a účet musí mít `is_admin` `True` a `created_via` `first_admin`. Po registraci test zavolá `zanikni()` a na konci znovu vyprázdní `_buckets`.

**Vedlejší účinky:** Zápis do testovací databáze; kód a stav omezovače v paměti.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `@pytest.mark.asyncio`.


## Soubor `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py`

Soubor má 143 řádků (SHA-256 obsahu v LF `10c32472ff4f65ddf49f0ef141b28cfa248eaa2de5032c87eee67e11998474cd`) a přidal ho commit `c297cf509` (3. 11. 2026). Hlídá, že věty „server ještě nemá správce“ jsou i anglicky a slovensky podle jazyka v těle požadavku nebo hlavičky `Accept-Language`, a že bez jazyka zůstává věta přesně česká, aby ji aplikace dál poznala. Podle docstringu modul běží bez databáze (`--noconftest`). Konstanta modulu: `_PW`. Testů: 8, po rozepsání parametrizace 11 případů; definic na stránce: 17.

**Platnost:** Testový kód repozitáře od `c297cf509` (3. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-8e1cff41deb8476a"></a>
### `_AuditSpy`

**ID:** `SYMBOL-8e1cff41deb8476a` · **Druh:** třída · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:22–24`

```python
class _AuditSpy:
```

**Účel:** Pomocná třída nahradí repozitář auditu, který nic nezapisuje.

**Vstupy:** Bez konstruktoru.

**Výstup:** Objekt s metodou `create`.

**Postup:** Metoda `create` (samostatná karta).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_sluzba`.

**Čas a životní cyklus:** Objekt žije po dobu jednoho testu.

<a id="symbol-ce6bbdfc1bff8787"></a>
### `_AuditSpy.create`

**ID:** `SYMBOL-ce6bbdfc1bff8787` · **Druh:** metoda · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:23–24`

```python
async def create(self, **kw):
```

**Účel:** Náhrada zápisu do auditu, která nic nedělá.

**Vstupy:** Pojmenované argumenty zápisu.

**Výstup:** `None`.

**Postup:** Vrátí `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthService.register_first_admin` při testech.

**Čas a životní cyklus:** Asynchronní metoda.

<a id="symbol-b4892dba9fee1afd"></a>
### `_Db`

**ID:** `SYMBOL-b4892dba9fee1afd` · **Druh:** třída · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:27–29`

```python
class _Db:
```

**Účel:** Pomocná třída nahradí relaci databáze služby.

**Vstupy:** Bez konstruktoru.

**Výstup:** Objekt s metodou `commit`.

**Postup:** Metoda `commit` (samostatná karta).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_sluzba`.

**Čas a životní cyklus:** Objekt žije po dobu jednoho testu.

<a id="symbol-9ea8312e8333b797"></a>
### `_Db.commit`

**ID:** `SYMBOL-9ea8312e8333b797` · **Druh:** metoda · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:28–29`

```python
async def commit(self):
```

**Účel:** Náhrada `commit`, která nic nedělá.

**Vstupy:** `self`.

**Výstup:** `None`.

**Postup:** Vrátí `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `AuthService.register_first_admin` při testech.

**Čas a životní cyklus:** Asynchronní metoda.

<a id="symbol-9066d032cef0f46c"></a>
### `_sluzba`

**ID:** `SYMBOL-9066d032cef0f46c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:32–47`

```python
def _sluzba(monkeypatch):
```

**Účel:** Pomocná funkce sestaví `AuthService` bez databáze pro prázdný server, na kterém účet nesmí vzniknout.

**Vstupy:** `monkeypatch`.

**Výstup:** Objekt služby.

**Postup:** Nahradí `server_je_prazdny_pod_zamkem` vnořenou funkcí `_prazdnost` (vrací `True`). Službu vytvoří přes `AuthService.__new__`, nastaví jí `_Db` a `_AuditSpy` a `_zaloz_ucet` nahradí vnořenou funkcí `_zaloz`, která vyhodí `AssertionError` („účet nesmí vzniknout“).

**Vedlejší účinky:** Dočasná náhrada funkce ve službě pozvánek domácnosti.

**Chyby a meze:** Když by služba účet zakládala, test skončí `AssertionError`.

**Volající a návaznosti:** `_detail` a testy modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-ea5b99bbae4d15ef"></a>
### `_cisty_stav`

**ID:** `SYMBOL-ea5b99bbae4d15ef` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:51–59`

```python
def _cisty_stav(monkeypatch):
```

**Dekorátory:** `@pytest.fixture(autouse=True)`

**Účel:** Fixture pro každý test modulu vypne první správce z e-mailu, veřejnou i studijní registraci a smaže instalační kód před testem i po něm.

**Vstupy:** Fixture `monkeypatch`; automaticky použitá (`autouse=True`).

**Výstup:** Generátor; testu nic nepředává.

**Postup:** Stejný postup jako stejnojmenná fixture v modulu instalačního kódu bez databáze: tři nastavení v `settings`, `zanikni()` před testem a po něm.

**Vedlejší účinky:** Dočasné náhrady nastavení; smazání kódu v paměti procesu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest před a po každém testu modulu.

**Čas a životní cyklus:** Fixture s rozsahem jednoho testu.

<a id="symbol-488229e5301ec06d"></a>
### `_req`

**ID:** `SYMBOL-488229e5301ec06d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:62–63`

```python
def _req(locale=None, email="kdokoli@example.test", kod=None):
```

**Účel:** Pomocná funkce sestaví zjednodušený požadavek registrace s volitelným jazykem.

**Vstupy:** `locale` (výchozí `None`); `email` (výchozí vymyšlená adresa v doméně `example.test`); `kod` (výchozí `None`).

**Výstup:** Objekt `SimpleNamespace` s poli `email`, `password` (konstanta `_PW`), `invite_code` a `locale`.

**Postup:** Vrátí `SimpleNamespace` s danými hodnotami.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-67f978950619cc88"></a>
### `_request`

**ID:** `SYMBOL-67f978950619cc88` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:66–68`

```python
def _request(accept_language=None):
```

**Účel:** Pomocná funkce sestaví zjednodušený požadavek HTTP s volitelnou hlavičkou `accept-language`.

**Vstupy:** `accept_language` (výchozí `None`).

**Výstup:** Objekt `SimpleNamespace` s `headers` a `client=None`.

**Postup:** Bez jazyka prázdné hlavičky, jinak slovník s klíčem `accept-language`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-a2176e9e679110c6"></a>
### `_detail`

**ID:** `SYMBOL-a2176e9e679110c6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:71–79`

```python
def _detail(monkeypatch, req, request):
```

**Účel:** Pomocná funkce vrátí text odmítnutí prvního správce pro daný požadavek a hlavičky.

**Vstupy:** `monkeypatch`; `req`; `request`.

**Výstup:** Text `detail` výjimky.

**Postup:** Vytvoří instalační kód, sestaví službu přes `_sluzba` a v `asyncio.run` zavolá `register_first_admin`. Očekává `HTTPException` se stavem 403 a vrátí její `detail`.

**Vedlejší účinky:** Kód v paměti.

**Chyby a meze:** Jiný výsledek než výjimka 403 skončí selháním testu.

**Volající a návaznosti:** Testy jazyka v modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-9ed130dbce874ac8"></a>
### `test_n7_bez_jazyka_cesky_beze_zmeny_2026_11_03`

**ID:** `SYMBOL-9ed130dbce874ac8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:82–87`

```python
def test_n7_bez_jazyka_cesky_beze_zmeny_2026_11_03(monkeypatch):
```

**Účel:** Hlídá, že bez jazyka zůstává věta „server ještě nemá správce“ přesně česká.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Odmítnutí bez požadavku HTTP i s požadavkem bez hlavičky musí být rovné `ZPRAVA_PRVNI_SPRAVCE_BEZ_KODU` a ta musí obsahovat „nemá správce“ (podle docstringu podle ní aplikace větu pozná).

**Vedlejší účinky:** Kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-664795b0addf03a6"></a>
### `test_n7_anglicky_podle_accept_language_2026_11_03`

**ID:** `SYMBOL-664795b0addf03a6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:91–94`

```python
def test_n7_anglicky_podle_accept_language_2026_11_03(monkeypatch, hlavicka):
```

**Dekorátory:** `@pytest.mark.parametrize("hlavicka", ["en", "en-US,en;q=0.9", "en_GB"])`

**Účel:** Hlídá anglickou větu podle hlavičky `Accept-Language`.

**Vstupy:** Fixture `monkeypatch`; parametr `hlavicka`: tři anglické tvary (krátký, s kvalitami a s podtržítkem).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text odmítnutí musí začínat anglickou větou o chybějícím správci a obsahovat jméno události logu `seed.first_admin_setup_token`.

**Vedlejší účinky:** Kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3fe0e85c83f9756a"></a>
### `test_n7_slovensky_podle_accept_language_2026_11_03`

**ID:** `SYMBOL-3fe0e85c83f9756a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:98–100`

```python
def test_n7_slovensky_podle_accept_language_2026_11_03(monkeypatch, hlavicka):
```

**Dekorátory:** `@pytest.mark.parametrize("hlavicka", ["sk", "sk-SK,sk;q=0.9,cs;q=0.8"])`

**Účel:** Hlídá slovenskou větu podle hlavičky `Accept-Language`.

**Vstupy:** Fixture `monkeypatch`; parametr `hlavicka`: dva slovenské tvary.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text odmítnutí musí začínat slovenskou větou o chybějícím správci.

**Vedlejší účinky:** Kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-af33e0506b19a551"></a>
### `test_n7_locale_v_tele_ma_prednost_pred_hlavickou_2026_11_03`

**ID:** `SYMBOL-af33e0506b19a551` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:103–105`

```python
def test_n7_locale_v_tele_ma_prednost_pred_hlavickou_2026_11_03(monkeypatch):
```

**Účel:** Hlídá, že jazyk v těle požadavku má přednost před hlavičkou.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S `locale` `en` v těle a hlavičkou `cs` musí text odmítnutí začínat anglickou větou.

**Vedlejší účinky:** Kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3f21487e177a36ad"></a>
### `test_n7_neznamy_jazyk_cesky_2026_11_03`

**ID:** `SYMBOL-3f21487e177a36ad` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:108–112`

```python
def test_n7_neznamy_jazyk_cesky_2026_11_03(monkeypatch):
```

**Účel:** Hlídá, že neznámý jazyk dá českou větu.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S hlavičkou s němčinou a francouzštinou musí být text odmítnutí rovný `ZPRAVA_PRVNI_SPRAVCE_BEZ_KODU`.

**Vedlejší účinky:** Kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3cc470a5998a9b97"></a>
### `test_n7_jiny_email_anglicky_bez_ozveny_2026_11_03`

**ID:** `SYMBOL-3cc470a5998a9b97` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:115–126`

```python
def test_n7_jiny_email_anglicky_bez_ozveny_2026_11_03(monkeypatch):
```

**Účel:** Hlídá anglickou větu pro jiný e-mail a že věta neopakuje nastavený e-mail ani kód.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `first_admin_email` na vymyšlenou adresu a vytvoří kód. `register_first_admin` se správným kódem, jiným e-mailem a hlavičkou `en` musí vyhodit výjimku, jejíž text začíná anglickou větou o chybějícím správci a nesprávném e-mailu a neobsahuje nastavenou adresu (bez ohledu na velikost písmen) ani kód.

**Vedlejší účinky:** Dočasná náhrada nastavení; kód v paměti.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-41c416fff6847124"></a>
### `test_n7_kod_neplati_slovensky_2026_11_03`

**ID:** `SYMBOL-41c416fff6847124` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:129–134`

```python
def test_n7_kod_neplati_slovensky_2026_11_03(monkeypatch):
```

**Účel:** Hlídá slovenskou větu pro neplatný instalační kód.

**Vstupy:** Fixture `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód v paměti není. `register_first_admin` se syntetickým kódem a hlavičkou `sk` musí vyhodit výjimku, jejíž text začíná slovenskou větou o chybějícím správci a instalačním kódu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e98168baebfeccd1"></a>
### `test_n7_vsechny_vety_maji_tri_jazyky_a_neopakuji_kod_2026_11_03`

**ID:** `SYMBOL-e98168baebfeccd1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n7_prvni_spravce_jazyk_2026_11_03.py:137–143`

```python
def test_n7_vsechny_vety_maji_tri_jazyky_a_neopakuji_kod_2026_11_03():
```

**Účel:** Hlídá, že každá věta prvního správce má češtinu, angličtinu a slovenštinu a žádná nemá nedosazený zástupný znak.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každou položku `_ZPRAVY_PRVNI_SPRAVCE` musí být jazyky přesně `cs`, `en` a `sk`; žádný text nesmí obsahovat `{` a nesmí mít mezery na začátku ani na konci.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_r8_b4_sk_accept_language_2026_11_06.py`

Soubor má 28 řádků (SHA-256 obsahu v LF `4b49085594853e507c850faead80afb0bd16da2f75f005a0da98f0995328db56`) a přidal ho commit `f7059ca3a` (5. 11. 2026). Hlídá, že slovenština v hlavičce `Accept-Language` vybere češtinu i ve funkci `normalize_locale`, a že výčet jazyků serveru se nemění. Modul nemá konstanty. Testů: 2, po rozepsání parametrizace 8 případů; definic na stránce: 2.

**Platnost:** Testový kód repozitáře od `f7059ca3a` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-76198531a6ff4977"></a>
### `test_r8_b4_slovenstina_v_accept_language_je_cestina_2026_11_06`

**ID:** `SYMBOL-76198531a6ff4977` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_b4_sk_accept_language_2026_11_06.py:23–24`

```python
def test_r8_b4_slovenstina_v_accept_language_je_cestina_2026_11_06(hlavicka, ocekavam):
```

**Dekorátory:** `@pytest.mark.parametrize("hlavicka, ocekavam", […])`

**Účel:** Hlídá, že slovenština v hlavičce `Accept-Language` vybere češtinu, ale jazyk s vyšší prioritou, který server umí, zůstane.

**Vstupy:** Parametry `hlavicka` a `ocekavam`: sedm dvojic. Slovenština sama, s regionem, s podtržítkem, za nepodporovanou němčinou i s `q=0` dávají `cs`; angličtina před slovenštinou a polština s angličtinou dávají `en`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `i18n.normalize_locale(hlavicka)` musí vrátit očekávaný jazyk.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-fdf47916d8b7c940"></a>
### `test_r8_b4_jazyky_serveru_beze_zmeny_2026_11_06`

**ID:** `SYMBOL-fdf47916d8b7c940` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r8_b4_sk_accept_language_2026_11_06.py:27–28`

```python
def test_r8_b4_jazyky_serveru_beze_zmeny_2026_11_06():
```

**Účel:** Hlídá, že výčet jazyků serveru zůstává čeština a angličtina.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `i18n.SUPPORTED_LOCALES` musí být `frozenset({"cs", "en"})`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_k7_27_migrace_0101_bez_jmena_2026_11_05.py`

Soubor má 39 řádků (SHA-256 obsahu v LF `759c747419b5349a6dd9786808ae8719d91f9f35997f39f07ba7903834182a44`) a přidal ho commit `01c922338` (4. 11. 2026). Hlídá, že konstanta `SABLONA_V1_SCHVALIL` v migraci 0101 nenese jméno majitele, jen označení „autor projektu“, a že hodnoty šablony se tím nezměnily. Podle docstringu modul běží bez databáze (jen načte soubor migrace). Konstanta modulu: `_MIGRACE`; pomocný modul `tests._otisky_majitele`. Testů: 2, bez parametrizace; definic na stránce: 3.

**Platnost:** Testový kód repozitáře od `01c922338` (4. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-e579b44e451792ba"></a>
### `_m`

**ID:** `SYMBOL-e579b44e451792ba` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k7_27_migrace_0101_bez_jmena_2026_11_05.py:19–23`

```python
def _m():
```

**Účel:** Pomocná funkce načte soubor migrace 0101 jako samostatný modul.

**Vstupy:** Bez parametrů; konstanta `_MIGRACE` (cesta k `migrations/versions/0101_iob_parametry.py`).

**Výstup:** Načtený modul migrace.

**Postup:** Přes `importlib.util.spec_from_file_location` a `module_from_spec` vytvoří modul a provede jeho kód (`exec_module`).

**Vedlejší účinky:** Provede kód souboru migrace (definice konstant a funkcí, bez spuštění migrace nad databází).

**Chyby a meze:** Chyba v souboru migrace se projeví výjimkou při načtení.

**Volající a návaznosti:** Oba testy modulu.

**Čas a životní cyklus:** Synchronní pomocná funkce.

<a id="symbol-9c40309ce7fc8ef5"></a>
### `test_schvalil_bez_jmena_2026_11_05`

**ID:** `SYMBOL-9c40309ce7fc8ef5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k7_27_migrace_0101_bez_jmena_2026_11_05.py:26–32`

```python
def test_schvalil_bez_jmena_2026_11_05():
```

**Účel:** Hlídá, že konstanta `SABLONA_V1_SCHVALIL` v migraci 0101 nenese jméno, jen označení „autor projektu“.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `SABLONA_V1_SCHVALIL` musí být rovná textu s označením „autor projektu“, kolem a datem a vejít se do 100 znaků (podle komentáře délka sloupce `approved_by`). Pomocný modul `tests._otisky_majitele` (funkce `najdi` a `popis`) nesmí v textu souboru migrace najít otisky jména, příjmení ani provozního uživatele.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Podle docstringu už aplikovaná migrace se znovu nespouští, takže produkční databáze zůstává, jak je; test hlídá jen soubor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-73fde581fab75bef"></a>
### `test_hodnoty_sablony_beze_zmeny_2026_11_05`

**ID:** `SYMBOL-73fde581fab75bef` · **Druh:** funkce · **Zdroj:** `backend/tests/test_k7_27_migrace_0101_bez_jmena_2026_11_05.py:35–39`

```python
def test_hodnoty_sablony_beze_zmeny_2026_11_05():
```

**Účel:** Hlídá, že hodnoty šablony v migraci odpovídají šabloně služby parametrů IOB a revize migrace se nezměnila.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Převede `SABLONA_V1` migrace (dvojice hodnot) na slovník s klíči `dia` a `peak` a porovná ho s `services.iob_parametry.SABLONA_V1`; revize a předchozí revize migrace musí být `0101` a `0100`. Karta hodnoty parametrů IOB nehodnotí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
