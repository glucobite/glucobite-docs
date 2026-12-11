# Testy oprav serveru z 19. 11. 2026: nedosažitelný backend v dohledu, parametry kontroly zdraví a datum metodiky reportu

[Reference](../README.md) · [Hlídač dohledu](../dohled/hlidac.md#symbol-5a9cff499bead12f) · [Hlavní web dohledu](../dohled/hlavni-web.md#symbol-5bae3c61bb70a3fb) · [Prahy reportu](../backend/report-prahy.md#symbol-db172642053cf77c) · [Kontrola zdraví](../provoz/kontrola-zdravi.md)

Commit `2de86dc6b` (19. 11. 2026) přinesl backend 1.56.1 a dohled 1.18.1 s opravami po kontrole vydání 1.56.0 a po ověření serveru ve virtuálním stroji a přidal k nim tři testové moduly. Test dohledu hlídá novou hodnotu `unreachable` pole `backend_auth`, test backendu úpravu data změny metodiky v reportu pro pravidlo ruff DTZ001 a test skriptu parametry kontroly zdraví a hodnotu `unreachable` v ní.

**Platnost:** Testový kód repozitáře od `2de86dc6b` (19. 11. 2026); testy samy nejsou součástí žádného vydání. Hlídané chování patří k dohledu 1.18.1, k backendu 1.56.1 a ke skriptu `scripts/health-check.ps1` ze stejného commitu.

Stránka popisuje 25 definic tří modulů. Zdroje byly přečteny celé v revizi `e1cd233a8` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru. Vnořené funkce (odesílatel zpráv v `_watcher`) patří ke kartě rodiče. Konstanty modulů samostatnou identitu nemají a popisuje je úvod oddílu souboru. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py`

Soubor má 126 řádků (SHA-256 obsahu v LF `1882fa475a162e4d71c2fba92617da7360be0f46e938e1bb61921c3e15bac61d`) a přidal ho commit `2de86dc6b` (19. 11. 2026). Modul hlídá opravu nálezu VM-56-1 z ověření serveru 1.56.0 ve virtuálním stroji (18. 11. 2026): při sedmiminutovém výpadku backendu hlásil `/ready` celou dobu `backend_auth: ok`, takže kontrola zdraví ukazovala „dohled vidí backend“ zeleně, i když backend neběžel. Hlídač s převzatým tokenem totiž nedostane výjimku: klient vrátí náhradní obálky s `error_code` `source_unavailable` a [`_auth_odmitnuto`](../dohled/hlidac.md#symbol-2dde40e7eb748e32) vyjde `False`. Po opravě dá výpadek (obálky se `source_unavailable` nebo `timeout`, nebo přihlášení se `source_unavailable`) hodnotu `unreachable` ([`HAAlertWatcher.run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe), [`_backend_nedosazitelny`](../dohled/hlidac.md#symbol-5a9cff499bead12f)), odmítnutí 401/403 má dál přednost (`unauthenticated`), úspěšné čtení dá `ok` a jiná chyba přihlášení `unknown`; `/ready` a `/health` hodnotu propustí ([`create_app.backend_auth_status`](../dohled/hlavni-web.md#symbol-5bae3c61bb70a3fb)). Poplachy se tím nemění. Modul importuje `HAAlertWatcher` z `app.alerting`, `WATCHER_AUTH_COMPONENT` z `app.policy`, pomocníka `envelope` ze sdíleného testu hlídače a z testu nálezů ve VM [`TokenClient`](vm-nalezy-hlidac-dohledu-a-doctor.md#symbol-e22ed2761aa91cc6), [`_app`](vm-nalezy-hlidac-dohledu-a-doctor.md#symbol-14faff3d7e359928) a [`_StubWatcher`](vm-nalezy-hlidac-dohledu-a-doctor.md#symbol-f4e8855b8cb04dfe). Účet správce a adresy webhooku a dohledu jsou syntetické. Parametrizace nemá; databázi nepotřebuje. Definic: 11; testů 6.

<a id="symbol-6ad365292b0b75d1"></a>
### `DownClient`

**ID:** `SYMBOL-6ad365292b0b75d1` · **Druh:** třída · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:28–44`

```python
class DownClient(TokenClient):
```

**Účel:** Testovací klient hlídače, kterému jde „vypnout backend“.

**Vstupy:** Dědí `TokenClient` z testu nálezů ve VM.

**Výstup:** Třída s metodami níže.

**Postup:** Při nastaveném `down_code` vrací čtení náhradní obálky se stavem `unknown` a tímto kódem chyby, stejně jako skutečný klient při výpadku backendu.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada, ne skutečný backend.

**Volající a návaznosti:** Všechny testy hlídače v modulu.

**Čas a životní cyklus:** Stav po dobu testu.


<a id="symbol-db3e03df97880c3d"></a>
### `DownClient.__init__`

**ID:** `SYMBOL-db3e03df97880c3d` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:31–33`

```python
def __init__(self, **kwargs):
```

**Účel:** Konstruktor: stav klienta rodiče a vypnutý výpadek.

**Vstupy:** `**kwargs` předané `TokenClient`.

**Výstup:** Instance.

**Postup:** Zavolá konstruktor rodiče a nastaví `down_code = None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.


<a id="symbol-9f848e0e957cb647"></a>
### `DownClient.get`

**ID:** `SYMBOL-9f848e0e957cb647` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:35–39`

```python
def get(self, endpoint, token, *, window=None):
```

**Účel:** Čtení endpointu se simulovaným výpadkem.

**Vstupy:** `endpoint`, `token`, klíčové `window`.

**Výstup:** Obálka zdroje.

**Postup:** Při nastaveném `down_code` zapíše volání a vrátí obálku `envelope(state="unknown", error_code=down_code)`; jinak předá čtení rodiči.

**Vedlejší účinky:** Zápis do seznamu volání testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Hlídač při čtení zdrojů.

**Čas a životní cyklus:** Synchronní.


<a id="symbol-a84fb6c3f01abcb3"></a>
### `DownClient.get_patient_ops`

**ID:** `SYMBOL-a84fb6c3f01abcb3` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:41–44`

```python
def get_patient_ops(self, token):
```

**Účel:** Čtení provozu pacientů se simulovaným výpadkem.

**Vstupy:** `token`.

**Výstup:** Obálka zdroje.

**Postup:** Při nastaveném `down_code` vrátí náhradní obálku s tímto kódem; jinak čtení rodiče.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Hlídač při čtení zdrojů.

**Čas a životní cyklus:** Synchronní.


<a id="symbol-37e410d1211da466"></a>
### `_watcher`

**ID:** `SYMBOL-37e410d1211da466` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:47–62`

```python
def _watcher(client):
```

**Účel:** Sestaví hlídač nad testovacím klientem a zachytí odeslané zprávy.

**Vstupy:** `client`.

**Výstup:** Dvojice (hlídač, seznam odeslaných zpráv).

**Postup:** Vytvoří `HAAlertWatcher` s vymyšleným účtem správce, syntetickými adresami webhooku a dohledu, intervalem 1 s a vlastním odesílatelem, který zprávy jen ukládá do seznamu.

**Vedlejší účinky:** Žádné mimo paměť testu.

**Chyby a meze:** Adresy a údaje jsou syntetické; nic se neodesílá.

**Volající a návaznosti:** Testy hlídače v modulu.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-ef1d0350a223e728"></a>
### `test_vypadek_backendu_s_prevzatym_tokenem_je_unreachable_a_navrat_ok`

**ID:** `SYMBOL-ef1d0350a223e728` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:65–79`

```python
def test_vypadek_backendu_s_prevzatym_tokenem_je_unreachable_a_navrat_ok():
```

**Účel:** Hlídá, že výpadek backendu s převzatým tokenem dá `backend_auth` = `unreachable` a návrat backendu zase `ok`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** První cyklus: `ok`. Po nastavení výpadku `source_unavailable` dva cykly: oba `unreachable`. Po zrušení výpadku: `ok`. Mezi odeslanými zprávami není žádná zpráva komponenty ztráty přístupu (výpadek není ztráta oprávnění).

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test (cykly přes `asyncio.run`).


<a id="symbol-34d8bae4f95d8200"></a>
### `test_timeout_je_taky_unreachable`

**ID:** `SYMBOL-34d8bae4f95d8200` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:82–88`

```python
def test_timeout_je_taky_unreachable():
```

**Účel:** Hlídá, že kód `timeout` v obálkách také dá `unreachable`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po úspěšném cyklu nastaví výpadek `timeout`; další cyklus musí dát `unreachable`.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-8ac221aaefdde3bb"></a>
### `test_prihlaseni_na_lezici_backend_je_unreachable`

**ID:** `SYMBOL-8ac221aaefdde3bb` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:91–96`

```python
def test_prihlaseni_na_lezici_backend_je_unreachable():
```

**Účel:** Hlídá, že přihlášení, které skončí `source_unavailable`, dá `unreachable`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Chyba přihlášení `source_unavailable` a jeden cyklus: `unreachable`.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-eb214717fa1373ea"></a>
### `test_jina_chyba_prihlaseni_zustava_unknown`

**ID:** `SYMBOL-eb214717fa1373ea` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:99–104`

```python
def test_jina_chyba_prihlaseni_zustava_unknown():
```

**Účel:** Hlídá, že jiná chyba přihlášení zůstává `unknown`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Chyba přihlášení `upstream_error` a jeden cyklus: `unknown`.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-866683b5bc8dffd5"></a>
### `test_401_ma_prednost_pred_unreachable`

**ID:** `SYMBOL-866683b5bc8dffd5` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:107–116`

```python
def test_401_ma_prednost_pred_unreachable():
```

**Účel:** Hlídá, že odmítnuté oprávnění má přednost před `unreachable`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Chyba přihlášení `unauthenticated`: `unauthenticated`. Potom bez chyby přihlášení, ale s odmítáním všech tokenů (`reject_everything`): opět `unauthenticated`.

**Vedlejší účinky:** Žádné mimo testovací náhrady.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-acb5c5378ae15dc8"></a>
### `test_ready_a_health_propusti_unreachable`

**ID:** `SYMBOL-acb5c5378ae15dc8` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm56_1_backend_unreachable_2026_11_19.py:119–126`

```python
def test_ready_a_health_propusti_unreachable():
```

**Účel:** Hlídá, že `/ready` a `/health` hodnotu `unreachable` propustí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S náhradním hlídačem `_StubWatcher("unreachable")`: `/ready` vrátí 200, `status` = `ready`, `alerting` = `armed` a `backend_auth` = `unreachable`; `/health` také `backend_auth` = `unreachable`.

**Vedlejší účinky:** Žádné mimo testovací aplikaci.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test s testovacím klientem.


## Soubor `backend/tests/test_ruff_dtz001_report_metodika_2026_11_19.py`

Soubor má 84 řádků (SHA-256 obsahu v LF `dd77c08b57bda0140e4c5b3d5e221867f3e8c26c35120c9ae7a62dd36f900bc8`) a přidal ho commit `2de86dc6b` (19. 11. 2026). Modul hlídá úpravu pro pravidlo ruff DTZ001 v `backend/routers/report_html.py`: veřejná kontrola kódu (ruff) padala mimo jiné na konstantě `_DEN_ZMENY_METODIKY_SNAPSHOTU = datetime(2026, 10, 2).date()` bez časového pásma. Commit `2de86dc6b` doplnil `tzinfo=timezone.utc`; `.date()` vrací tentýž kalendářní den 2. 10. 2026, se kterým [`_metodika_snimku`](../backend/report-prahy.md#symbol-db172642053cf77c) porovnává pražské datum snímku. Testy zamykají, že se v reportu pro lékaře žádné vypočtené číslo nezmění: konstanta je pořád `date(2026, 10, 2)`, výsledky `_metodika_snimku` pro hraniční dny jsou stejné jako dřív a v modulu reportu není žádné volání `datetime(...)` bez pásma (kontrola stromem `ast`, bez závislosti na nainstalovaném ruffu). Modul importuje `routers.report_html` jako `rh`; databázi nepotřebuje (prázdná fixture `setup_schema`). Definic: 6; testů 4.

<a id="symbol-c479b0bc0515661f"></a>
### `setup_schema`

**ID:** `SYMBOL-c479b0bc0515661f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_ruff_dtz001_report_metodika_2026_11_19.py:30–32`

```python
def setup_schema():
```

**Dekorátory:** `@pytest.fixture(scope="session")`

**Účel:** Nahradí stejnojmennou fixture ze společného `backend/tests/conftest.py` prázdnou variantou, aby modul nepotřeboval databázi.

**Vstupy:** Bez parametrů; dekorátor `pytest.fixture(scope="session")`.

**Výstup:** Generátor, který jednou vydá None.

**Postup:** Jen `yield`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Přepis platí jen pro testy tohoto modulu.

**Volající a návaznosti:** Pytest místo fixture z conftestu.

**Čas a životní cyklus:** Fixture relace.


<a id="symbol-9618fe8e0cf26dda"></a>
### `test_konstanta_je_porad_2_10_2026`

**ID:** `SYMBOL-9618fe8e0cf26dda` · **Druh:** funkce · **Zdroj:** `backend/tests/test_ruff_dtz001_report_metodika_2026_11_19.py:35–37`

```python
def test_konstanta_je_porad_2_10_2026():
```

**Účel:** Hlídá, že konstanta dne změny metodiky je pořád přesně 2. 10. 2026 a má typ `date`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_DEN_ZMENY_METODIKY_SNAPSHOTU` se rovná `date(2026, 10, 2)` a její typ je přesně `date`, ne `datetime`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-da4cc44dc886adc7"></a>
### `test_metodika_snimku_beze_zmeny`

**ID:** `SYMBOL-da4cc44dc886adc7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_ruff_dtz001_report_metodika_2026_11_19.py:54–56`

```python
def test_metodika_snimku_beze_zmeny(generated_at, ocekavano):
```

**Dekorátory:** `@pytest.mark.parametrize("generated_at, ocekavano", [...])` (11 případů)

**Účel:** Hlídá, že `_metodika_snimku` dává pro hraniční dny stejné výsledky jako před úpravou konstanty.

**Vstupy:** `generated_at`, `ocekavano` z parametrizace.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace má 11 případů: naivní časy 1. 10. (1), 2. 10. ráno i večer (None) a 3. 10. (2); časy v UTC, kde večer 1. 10. po 22:00 UTC je už pražský 2. 10. (None) a 21:30 UTC ještě 1. 10. (1), a 2. 10. 22:30 UTC = pražský 3. 10. (2); data 1., 2. a 3. 10. (1, None, 2) a chybějící čas (None). Snímek je jednoduchý objekt s atributem `generated_at`, metriky prázdné.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-eb0f2f7841ac3143"></a>
### `test_klic_metodika_ma_prednost`

**ID:** `SYMBOL-eb0f2f7841ac3143` · **Druh:** funkce · **Zdroj:** `backend/tests/test_ruff_dtz001_report_metodika_2026_11_19.py:59–62`

```python
def test_klic_metodika_ma_prednost():
```

**Účel:** Hlídá, že klíč `metodika` v metrikách má přednost před datem.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro snímek z 2. 10. 2026: metriky s `metodika` 2 dají 2; hodnota `True` (bool) se jako číslo nebere a výsledek je None.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-0844e7e49eb2265f"></a>
### `_je_volani_datetime`

**ID:** `SYMBOL-0844e7e49eb2265f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_ruff_dtz001_report_metodika_2026_11_19.py:65–70`

```python
def _je_volani_datetime(uzel: ast.Call) -> bool:
```

**Účel:** Rozpozná ve stromu `ast` volání `datetime(...)` nebo `datetime.datetime(...)`.

**Vstupy:** `uzel: ast.Call`.

**Výstup:** `bool`.

**Postup:** Funkce volání je jméno `datetime`, nebo atribut `datetime` nad jménem `datetime`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jiné aliasy importu nepozná.

**Volající a návaznosti:** `test_report_html_bez_naivniho_datetime_dtz001`.

**Čas a životní cyklus:** Čistá funkce.


<a id="symbol-dd35388f54ebfd24"></a>
### `test_report_html_bez_naivniho_datetime_dtz001`

**ID:** `SYMBOL-dd35388f54ebfd24` · **Druh:** funkce · **Zdroj:** `backend/tests/test_ruff_dtz001_report_metodika_2026_11_19.py:73–84`

```python
def test_report_html_bez_naivniho_datetime_dtz001():
```

**Účel:** Hlídá, že `routers/report_html.py` nevolá `datetime(...)` bez časového pásma (pravidlo ruff DTZ001).

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Rozparsuje text souboru modulem `ast` a projde všechna volání `datetime`; přijme volání s klíčovým `tzinfo` nebo s aspoň osmi pozičními argumenty. Ostatní řádky sbírá; seznam musí být prázdný.

**Vedlejší účinky:** Čtení souboru reportu.

**Chyby a meze:** Nezávisí na nainstalovaném ruffu; kontroluje jen tento soubor. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


## Soubor `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py`

Soubor má 71 řádků (SHA-256 obsahu v LF `997c6ab02c091d95513f02ef78e10719f4d44029a8ed69bc6c9ce2f43bc8f8eb`) a přidal ho commit `2de86dc6b` (19. 11. 2026). Modul hlídá dvě opravy skriptu [`scripts/health-check.ps1`](../provoz/kontrola-zdravi.md) z ověření ve virtuálním stroji: VM-56-2 (skript byl napevno pro server autora, takže na veřejné instalaci ukazoval falešné problémy; teď má parametry cest a jmen kontejnerů s výchozími hodnotami serveru autora) a VM-56-1 (hodnota `unreachable` pole `backend_auth` nesmí být zelená). Testy čtou jen text skriptu; PowerShell se nespouští. Konstanta `_SKRIPT` je cesta ke skriptu. Parametrizace nemá. Popis parametrů pro provoz je na stránce [Kontrola zdraví serveru](../../provoz/kontrola-zdravi.md). Definic: 8; testů 6.

<a id="symbol-43d6924698527f01"></a>
### `_text`

**ID:** `SYMBOL-43d6924698527f01` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py:21–22`

```python
def _text() -> str:
```

**Účel:** Vrátí text `scripts/health-check.ps1`.

**Vstupy:** Bez parametrů.

**Výstup:** Text souboru.

**Postup:** Čte soubor s kódováním `ascii`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Ne-ASCII znak vyvolá výjimku dekódování.

**Volající a návaznosti:** Testy modulu a `_sablona`.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-2e57d6eb9ed92d7f"></a>
### `_sablona`

**ID:** `SYMBOL-2e57d6eb9ed92d7f` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py:25–28`

```python
def _sablona() -> str:
```

**Účel:** Vyřízne ze skriptu vzdálenou šablonu `$sablona`.

**Vstupy:** Bez parametrů.

**Výstup:** Text šablony.

**Postup:** Regulární výraz mezi `$sablona = @'` a zavíracím `'@` přes řádky.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Bez šablony selže assert „vzdálená šablona nenalezena“.

**Volající a návaznosti:** `test_sablona_nema_cesty_serveru_autora_natvrdo`.

**Čas a životní cyklus:** Synchronní pomocník.


<a id="symbol-e96e3e8cdcd8d919"></a>
### `test_soubor_je_cisty_ascii`

**ID:** `SYMBOL-e96e3e8cdcd8d919` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py:31–32`

```python
def test_soubor_je_cisty_ascii():
```

**Účel:** Hlídá, že skript obsahuje jen znaky ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Největší bajt souboru je menší než 128.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-e7fa7e21415dd2b5"></a>
### `test_parametry_s_defaulty_serveru_autora`

**ID:** `SYMBOL-e7fa7e21415dd2b5` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py:35–46`

```python
def test_parametry_s_defaulty_serveru_autora():
```

**Účel:** Hlídá sedm nových parametrů s výchozími hodnotami serveru autora.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text skriptu musí obsahovat deklarace `Repo` (pevná cesta ke složce GlucoBite na serveru autora), `ComposeDir` (`docker`), `ZalohyDir` (`backups/daily`), `KontejnerBackend` (`glucobite`), `KontejnerDb` (`glucobite_db`), `KontejnerNginx` (`glucobite_nginx`) a `KontejnerDohled` (`glucobite-admin-dashboard`).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Textová kontrola, skript se nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-3ceb2680e52b2681"></a>
### `test_sablona_nema_cesty_serveru_autora_natvrdo`

**ID:** `SYMBOL-3ceb2680e52b2681` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py:49–55`

```python
def test_sablona_nema_cesty_serveru_autora_natvrdo():
```

**Účel:** Hlídá, že vzdálená šablona nemá cesty serveru autora napevno.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Šablona nesmí obsahovat pevnou cestu ke složce GlucoBite na serveru autora, `%%SRV_REPO%%/docker` ani `backups/daily` a musí obsahovat `%%SRV_REPO%%/%%COMPOSE_DIR%%` a `%%SRV_REPO%%/%%ZALOHY_DIR%%`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-aa15b6b8325e67fe"></a>
### `test_kontejnery_z_parametru`

**ID:** `SYMBOL-aa15b6b8325e67fe` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py:58–61`

```python
def test_kontejnery_z_parametru():
```

**Účel:** Hlídá, že kontrola kontejnerů bere jména z parametrů.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript obsahuje seznam `$KontejnerBackend, $KontejnerDb, $KontejnerNginx, $CONTAINER` a už ne pevný seznam jmen serveru autora.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-014614ba10a4ddee"></a>
### `test_parametry_do_bashe_jen_bezpecne_znaky`

**ID:** `SYMBOL-014614ba10a4ddee` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py:64–65`

```python
def test_parametry_do_bashe_jen_bezpecne_znaky():
```

**Účel:** Hlídá kontrolu bezpečných znaků hodnot, které jdou do příkazů na serveru.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript obsahuje podmínku `-notmatch` s povolenými znaky písmena, číslice a `_ . / -`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.


<a id="symbol-ff841c562d4ff025"></a>
### `test_unreachable_neni_zelene`

**ID:** `SYMBOL-ff841c562d4ff025` · **Druh:** funkce · **Zdroj:** `scripts/tests/test_vm56_health_check_parametry_2026_11_19.py:68–71`

```python
def test_unreachable_neni_zelene():
```

**Účel:** Hlídá, že hodnota `unreachable` pole `backend_auth` není v kontrole zdraví zelená.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Mezi řádky skriptu musí být aspoň jeden, který obsahuje `"unreachable"` i `backend_auth`, a každý takový řádek musí obsahovat výsledek `'problem'`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest.

**Čas a životní cyklus:** Synchronní test.
