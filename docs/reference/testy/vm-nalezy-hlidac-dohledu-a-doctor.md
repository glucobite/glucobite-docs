# Testy nálezů z auditu serveru ve VM: hlídač dohledu a kontrola doctor

[Reference](../README.md) · [Hlídač dohledu](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) · [Sestavení hlídače](../dohled/hlavni-web.md#symbol-4a553f4e4fe6b6ad) · [Nástroj glucobite.py](../provoz/deploy-glucobite.md#symbol-4b43af256bbae862)

Commit `562be10e6` (17. 11. 2026) opravil nálezy z auditu serveru ve virtuálním stroji ze 16. 11. 2026 a přidal k nim dva testové moduly. Test dohledu hlídá, že hlídač po spuštění pošle jednu zprávu, až prokazatelně vidí data, že při odmítnutém převzatém tokenu se v témže cyklu znovu přihlásí a že `/ready` a `/health` nesou pole `backend_auth`. Test nástroje hlídá rozšířený příkaz `doctor`: složku na místě souboru, prázdný datový šifrovací klíč, volné místo na disku, platnost certifikátu TLS a stav kontejnerů. Výstup `doctor` nesmí obsahovat hodnoty klíčů. Test hlídače popisuje poplachy serveru (provoz), ne glykemické alarmy.

Stránka popisuje 45 definic. Zdroje byly přečteny celé na HEAD `828e9871a` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení.

## Soubor `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py`

Soubor má 280 řádků (SHA-256 obsahu v LF `a59cffe384b04f2d6a789b3551ec94afa4f2976a90dc5ce693fd77892ec9479e`) a přidal ho commit `562be10e6` (17. 11. 2026). Commit `2de86dc6b` (19. 11. 2026) změnil jedno očekávání testu `test_read_failed_zahodi_token_loguje_duvod_a_dalsi_cyklus_se_prihlasi` (`unreachable` místo `unknown`). Modul importuje hlídač `HAAlertWatcher` a `STARTUP_COMPONENT` z `app.alerting`, `ApiError` a `BackendCredentials` z `app.api_client`, `DashboardSettings` z `app.config`, `create_app` z `app.main`, `WATCHER_AUTH_COMPONENT` a `WATCHER_AUTH_CYCLES` z `app.policy` a pomocníky `WatchClient` a `envelope` ze sdíleného testu hlídače. Nové části hlídače (`backend_auth`, zpráva po spuštění, nové přihlášení při odmítnutém převzatém tokenu) přibyly týmž commitem `562be10e6`. Parametrizace nemá.

**Platnost:** Testový kód repozitáře od `562be10e6` (17. 11. 2026); hlídané chování hlídače patří k dohledu 1.18.0, který projekt nasadil 18. 11. 2026 v 09:39 z revize `d47ce4be4`. Dřívější dohled 1.17.19 (`035b7b1a9`) ho neměl.

<a id="symbol-e22ed2761aa91cc6"></a>
### `TokenClient`

**ID:** `SYMBOL-e22ed2761aa91cc6` · **Druh:** třída · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:26–56`

```python
class TokenClient(WatchClient):
```

**Účel:** Testovací klient hlídače, jehož tokeny mohou přestat platit a který počítá přihlášení.

**Vstupy:** Dědí `WatchClient` ze `tests/test_alerting.py` (náhradní odpovědi backendu).

**Výstup:** Třída s metodami níže.

**Postup:** Přepisuje přihlášení a čtení podle platnosti tokenu.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Náhrada, ne skutečný backend.

**Volající a návaznosti:** Všechny testy hlídače v modulu.

**Čas a životní cyklus:** Stav po dobu testu.

<a id="symbol-6b938c1688a32077"></a>
### `TokenClient.__init__`

**ID:** `SYMBOL-6b938c1688a32077` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:29–34`

```python
def __init__(self, **kwargs):
```

**Účel:** Konstruktor: počítadlo přihlášení a množina platných tokenů.

**Vstupy:** `**kwargs` předané `WatchClient` (například stav plánovače).

**Výstup:** Instance.

**Postup:** Nastaví `logins = 0`, prázdné `valid_tokens`, `reject_everything = False` (simulace špatného servisního klíče) a `login_error = None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-32f22d00400acc5f"></a>
### `TokenClient.login`

**ID:** `SYMBOL-32f22d00400acc5f` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:36–42`

```python
def login(self, username, password):
```

**Účel:** Náhradní přihlášení hlídače k backendu.

**Vstupy:** `username`, `password` (v testu se nepoužijí).

**Výstup:** `BackendCredentials` s novým tokenem `jwt-<pořadí>`.

**Postup:** Při nastaveném `login_error` vyhodí `ApiError` s tímto kódem; jinak zvýší počítadlo, vytvoří token a přidá ho mezi platné.

**Vedlejší účinky:** Mění počítadlo a množinu tokenů.

**Chyby a meze:** `ApiError` podle nastavení testu.

**Volající a návaznosti:** Hlídač `HAAlertWatcher`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-7e0998b5ae144270"></a>
### `TokenClient._ok`

**ID:** `SYMBOL-7e0998b5ae144270` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:44–45`

```python
def _ok(self, token):
```

**Účel:** Rozhodne, zda je token přijatý.

**Vstupy:** `token`.

**Výstup:** bool.

**Postup:** Token musí být mezi platnými a `reject_everything` nesmí být zapnuté.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `get`, `get_patient_ops`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-95ab142cd3dc1856"></a>
### `TokenClient.get`

**ID:** `SYMBOL-95ab142cd3dc1856` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:47–51`

```python
def get(self, endpoint, token, *, window=None):
```

**Účel:** Náhradní čtení endpointu backendu.

**Vstupy:** `endpoint`, `token`, pojmenované `window`.

**Výstup:** Obálka odpovědi.

**Postup:** Při nepřijatém tokenu zapíše volání a vrátí obálku se stavem `unknown` a kódem chyby `unauthenticated`; jinak předá čtení rodiči s jeho testovacím tokenem.

**Vedlejší účinky:** Záznam volání.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Hlídač.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ccc8d8565aefbc76"></a>
### `TokenClient.get_patient_ops`

**ID:** `SYMBOL-ccc8d8565aefbc76` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:53–56`

```python
def get_patient_ops(self, token):
```

**Účel:** Náhradní čtení provozu pacientů.

**Vstupy:** `token`.

**Výstup:** Obálka odpovědi.

**Postup:** Stejné rozhodnutí jako `get`: nepřijatý token vrátí `unauthenticated`, jinak čtení rodiče.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Hlídač.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-2b3db4e3f36f1e2d"></a>
### `_watcher`

**ID:** `SYMBOL-2b3db4e3f36f1e2d` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:59–69`

```python
def _watcher(client, sender, *, announce_startup=False):
```

**Účel:** Sestaví hlídač poplachů nad testovacím klientem.

**Vstupy:** `client`, `sender`, pojmenované `announce_startup` (výchozí `False`).

**Výstup:** `HAAlertWatcher`.

**Postup:** Předá klienta, syntetické přihlašovací údaje, syntetickou adresu webhooku a dohledu, interval 1 s, odesílací funkci a příznak zprávy po spuštění.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Údaje jsou smyšlené a v textu se neuvádějí.

**Volající a návaznosti:** Testy hlídače.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-c5cc2c45b1e2584a"></a>
### `_collector`

**ID:** `SYMBOL-c5cc2c45b1e2584a` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:72–78`

```python
def _collector():
```

**Účel:** Vytvoří seznam odeslaných zpráv a odesílací funkci, která do něj zapisuje.

**Vstupy:** Bez parametrů.

**Výstup:** Dvojice `(sent, sender)`.

**Postup:** Vnořená asynchronní funkce `sender(url, payload)` přidá `payload` do seznamu `sent`.

**Vedlejší účinky:** Jen paměť testu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy hlídače.

**Čas a životní cyklus:** Synchronní tvorba.

<a id="symbol-b550c26b3cf7a2c7"></a>
### `test_neplatny_drzeny_token_se_hned_v_cyklu_vymeni_a_poplach_nevznikne`

**ID:** `SYMBOL-b550c26b3cf7a2c7` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:83–95`

```python
def test_neplatny_drzeny_token_se_hned_v_cyklu_vymeni_a_poplach_nevznikne():
```

**Účel:** Hlídá, že po zneplatnění drženého tokenu se hlídač v témže cyklu znovu přihlásí a poplach přihlášení nevznikne.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po prvním cyklu (1 přihlášení, `backend_auth` = `ok`) vymaže platné tokeny a proběhne `WATCHER_AUTH_CYCLES + 1` cyklů. Výsledek: právě 2 přihlášení, `backend_auth` = `ok` a žádná zpráva komponenty `WATCHER_AUTH_COMPONENT`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Test popisuje chování hlídače serveru; neověřuje doručení zpráv. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-09e349c9b9ef09e9"></a>
### `test_odmitnuti_po_cerstvem_prihlaseni_se_neopakuje_a_poplach_prijde`

**ID:** `SYMBOL-09e349c9b9ef09e9` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:98–110`

```python
def test_odmitnuti_po_cerstvem_prihlaseni_se_neopakuje_a_poplach_prijde():
```

**Účel:** Hlídá, že odmítnutí čerstvě získaného tokenu (špatný servisní klíč) se neopakuje a poplach přijde jako dřív.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Se zapnutým `reject_everything` proběhne `WATCHER_AUTH_CYCLES` cyklů: počet přihlášení se rovná počtu cyklů, `backend_auth` = `unauthenticated` a odešla právě jedna zpráva `WATCHER_AUTH_COMPONENT` se závažností `critical`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ddaa68c3a1d2a4b9"></a>
### `test_odmitnuti_prevzateho_i_noveho_tokenu_se_pocita_jako_odmitnuti`

**ID:** `SYMBOL-ddaa68c3a1d2a4b9` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:113–122`

```python
def test_odmitnuti_prevzateho_i_noveho_tokenu_se_pocita_jako_odmitnuti():
```

**Účel:** Hlídá, že odmítnutí převzatého i nového tokenu se počítá jako odmítnutí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po úspěšném cyklu zapne `reject_everything` a proběhne `WATCHER_AUTH_CYCLES` cyklů; zprávy přihlášení musí mít závažnosti přesně `["critical"]`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ea8a8051aa40d346"></a>
### `test_read_failed_zahodi_token_loguje_duvod_a_dalsi_cyklus_se_prihlasi`

**ID:** `SYMBOL-ea8a8051aa40d346` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:125–146`

```python
def test_read_failed_zahodi_token_loguje_duvod_a_dalsi_cyklus_se_prihlasi(caplog):
```

**Účel:** Hlídá chování při výpadku backendu: hlídač zahodí token, zaloguje důvod a po návratu backendu se znovu přihlásí.

**Vstupy:** Fixture `caplog`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po úspěšném cyklu vymaže tokeny a nastaví chybu přihlášení `source_unavailable`. Cyklus musí zapsat varování `alert_watcher.read_failed reason=source_unavailable`, zahodit přihlašovací údaje a nastavit `backend_auth` = `unreachable` (od commitu `2de86dc6b`, verze dohledu 1.18.1; dřív `unknown`). Po zrušení chyby další cyklus už `read_failed` nezaloguje a `backend_auth` je `ok`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5798b9afd6074064"></a>
### `test_odmitnute_prihlaseni_je_unauthenticated`

**ID:** `SYMBOL-5798b9afd6074064` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:149–155`

```python
def test_odmitnute_prihlaseni_je_unauthenticated():
```

**Účel:** Hlídá, že odmítnuté přihlášení dá `backend_auth` = `unauthenticated`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Chyba přihlášení `unauthenticated` a jeden cyklus.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b950f17eee5dad3a"></a>
### `test_vychozi_hlidac_zpravu_po_spusteni_neposila`

**ID:** `SYMBOL-b950f17eee5dad3a` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:160–165`

```python
def test_vychozi_hlidac_zpravu_po_spusteni_neposila():
```

**Účel:** Hlídá, že bez zapnuté zprávy po spuštění hlídač po prvním cyklu nic nepošle.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Hlídač s výchozím `announce_startup=False`, jeden cyklus, seznam odeslaných zpráv musí být prázdný.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3f8593eaef9c5939"></a>
### `test_po_spusteni_jedna_zprava_az_kdyz_hlidac_vidi_data`

**ID:** `SYMBOL-3f8593eaef9c5939` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:168–183`

```python
def test_po_spusteni_jedna_zprava_az_kdyz_hlidac_vidi_data():
```

**Účel:** Hlídá, že zpráva po spuštění odejde jednou a až ve chvíli, kdy hlídač prokazatelně vidí data.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S odmítnutým klíčem první cyklus zprávu `STARTUP_COMPONENT` nepošle. Po opravě dva další cykly pošlou právě jednu, se závažností `recovery`, textem „vidí data“ a „žádný aktivní poplach“ a odkazem končícím `/system`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6e01e47fc94088bd"></a>
### `test_zprava_po_spusteni_vyjmenuje_aktivni_poplachy_a_neni_recovery`

**ID:** `SYMBOL-6e01e47fc94088bd` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:186–194`

```python
def test_zprava_po_spusteni_vyjmenuje_aktivni_poplachy_a_neni_recovery():
```

**Účel:** Hlídá, že zpráva po spuštění vyjmenuje aktivní poplachy a nemá závažnost zotavení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Klient s plánovačem ve stavu `failed`: odejde nejprve poplach `scheduler` (`critical`) a potom zpráva po spuštění se závažností `reminder` a textem „aktivní poplachy: 1 (scheduler)“.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4c0be3c40de9288d"></a>
### `test_nedorucena_zprava_po_spusteni_se_zkusi_znovu`

**ID:** `SYMBOL-4c0be3c40de9288d` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:197–213`

```python
def test_nedorucena_zprava_po_spusteni_se_zkusi_znovu():
```

**Účel:** Hlídá, že nedoručená zpráva po spuštění se pošle znovu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vlastní odesílací funkce nejprve vyhazuje `OSError`; po opravě a dvou dalších cyklech je v odeslaných právě jedna zpráva `STARTUP_COMPONENT`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f3a062feb52b3a4a"></a>
### `test_produkcni_hlidac_ma_zpravu_po_spusteni_zapnutou`

**ID:** `SYMBOL-f3a062feb52b3a4a` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:216–234`

```python
def test_produkcni_hlidac_ma_zpravu_po_spusteni_zapnutou(monkeypatch):
```

**Účel:** Hlídá, že produkční sestavení hlídače má zprávu po spuštění zapnutou.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `main.read_runtime_secret` vnořenou funkcí `fake_secret` se syntetickými tajemstvími (jiný název vyhodí `SecretUnavailable`) a zavolá `main._build_alert_watcher` s povoleným poplachováním; hlídač musí existovat a mít `_startup_pending` = `True`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f4e8855b8cb04dfe"></a>
### `_StubWatcher`

**ID:** `SYMBOL-f4e8855b8cb04dfe` · **Druh:** třída · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:239–246`

```python
class _StubWatcher:
```

**Účel:** Náhrada hlídače pro testy `/ready` a `/health`.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s `backend_auth`, `has_secondary_channel`, `has_deadman_ping` a metodou `run`.

**Postup:** Jen nese hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Náhrada.

**Volající a návaznosti:** `_app`.

**Čas a životní cyklus:** Bez stavu.

<a id="symbol-5b862bf659652c31"></a>
### `_StubWatcher.__init__`

**ID:** `SYMBOL-5b862bf659652c31` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:240–243`

```python
def __init__(self, auth):
```

**Účel:** Konstruktor náhrady hlídače.

**Vstupy:** `auth` (hodnota `backend_auth`).

**Výstup:** Instance.

**Postup:** Nastaví `backend_auth` a oba příznaky kanálů na `False`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy `/ready`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b529e853a02a6932"></a>
### `_StubWatcher.run`

**ID:** `SYMBOL-b529e853a02a6932` · **Druh:** metoda · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:245–246`

```python
async def run(self) -> None:
```

**Účel:** Nekonečná smyčka náhrady hlídače, aby aplikace měla běžící úlohu.

**Vstupy:** Bez parametrů.

**Výstup:** Nevrací se.

**Postup:** Čeká na `asyncio.Event`, který se nikdy nenastaví. Řádek má značku `# pragma: no cover`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Životní cyklus aplikace dohledu v testu.

**Čas a životní cyklus:** Asynchronní; ukončí ho zrušení úlohy.

<a id="symbol-14faff3d7e359928"></a>
### `_app`

**ID:** `SYMBOL-14faff3d7e359928` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:249–254`

```python
def _app(watcher):
```

**Účel:** Sestaví testovacího klienta aplikace dohledu s náhradním hlídačem.

**Vstupy:** `watcher`.

**Výstup:** `TestClient` nad `create_app` s povoleným poplachováním a náhradním API klientem.

**Postup:** Vytvoří aplikaci a klienta.

**Vedlejší účinky:** Žádné mimo paměť.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy `/ready`.

**Čas a životní cyklus:** Klient se používá v bloku `with`.

<a id="symbol-2e2ddf5f75de1159"></a>
### `test_ready_prozradi_odmitnuty_servisni_klic_a_zustane_kompatibilni`

**ID:** `SYMBOL-2e2ddf5f75de1159` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:257–268`

```python
def test_ready_prozradi_odmitnuty_servisni_klic_a_zustane_kompatibilni():
```

**Účel:** Hlídá, že `/ready` a `/health` nesou `backend_auth` a zachovají pole, která čtou skripty nasazení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S náhradou `backend_auth` = `unauthenticated`: `/ready` vrátí 200, `status` = `ready`, `alerting` = `armed` a `backend_auth` = `unauthenticated`; `/health` totéž `backend_auth`. Regulární výrazy jako ve skriptech `health-check.ps1` a `deploy-dashboard.ps1` musí v textu odpovědi najít `"status": "ready"` a `"alerting": "armed"`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-faa140b40a50ae30"></a>
### `test_ready_backend_auth_ok_a_neznamy`

**ID:** `SYMBOL-faa140b40a50ae30` · **Druh:** funkce · **Zdroj:** `admin-dashboard/tests/test_vm_nalezy_hlidac_2026_11_17.py:271–280`

```python
def test_ready_backend_auth_ok_a_neznamy():
```

**Účel:** Hlídá hodnoty `backend_auth` na `/ready`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Náhrada s `ok` dá `ok`, neznámá hodnota dá `unknown` a aplikace bez poplachování (bez hlídače) také `unknown`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `deploy/tests/test_vm_doctor_2026_11_17.py`

Soubor má 241 řádků (SHA-256 obsahu v LF `a2e0644ed0b2d19d406be209005555c8062a4207a20a64d7eb7a58fcf9016aae`) a přidal ho commit `562be10e6` (17. 11. 2026). Modul používá jen standardní knihovnu a pytest (podle záhlaví běží i ve veřejném exportu); `cryptography` je nepovinná a bez ní se test certifikátu přeskočí. Konstanty `_DEPLOY` a `_REPO` určují složku `deploy` a kořen repozitáře. Parametrizace dává 20 případů (2 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 3 + 2 + 1 + 1 + 1 + 1). Hlídané funkce nástroje (`verdikt_disku`, `cesty_certifikatu`, `_cert_vysledek`, `stav_kontejneru`, `vyhodnot_kontejnery`, `_projekt_compose`, `konec_platnosti_z_portu` a další) přibyly týmž commitem v `deploy/glucobite.py`.

**Platnost:** Testový kód repozitáře od `562be10e6` (17. 11. 2026); hlídané kontroly příkazu `doctor` přibyly v `deploy/glucobite.py` týmž commitem. Revize `1dae80729`, ze které byl 18. 11. 2026 nasazen backend 1.56.0, je obsahuje; revize `035b7b1a9` dřívějšího backendu 1.55.3 je neměla.

<a id="symbol-9bd0627e50c92b07"></a>
### `_cli`

**ID:** `SYMBOL-9bd0627e50c92b07` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:22–26`

```python
def _cli():
```

**Účel:** Načte nástroj `deploy/glucobite.py` jako modul pod jménem `glucobite_cli_vm`.

**Vstupy:** Bez parametrů.

**Výstup:** Modul nástroje.

**Postup:** `importlib.util.spec_from_file_location` a `exec_module`.

**Vedlejší účinky:** Spustí kód na úrovni modulu nástroje v procesu testu.

**Chyby a meze:** Každé volání načte nástroj znovu.

**Volající a návaznosti:** Testy modulu a fixture `koren`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-d92869e9cd8867a2"></a>
### `koren`

**ID:** `SYMBOL-d92869e9cd8867a2` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:30–41`

```python
def koren(tmp_path: Path) -> Path:
```

**Dekorátory:** `@pytest.fixture()`

**Účel:** Fixture: připraví dočasný kořen repozitáře s nainstalovanou konfigurací.

**Vstupy:** `tmp_path`. Dekorátor `@pytest.fixture()`.

**Výstup:** Cesta dočasného kořene.

**Postup:** Zkopíruje `.env.example` z repozitáře, spustí `install` nástroje se syntetickým e-mailem správce a doménou na `example.org` (musí vrátit 0) a vytvoří ve složce `deploy` minimální `docker-compose.yml`, `nginx.conf` a dva soubory, které `doctor` kontroluje (`nginx/security_headers.conf`, `nginx/public/reset-password.html`).

**Vedlejší účinky:** Zápis jen do dočasné složky pytestu.

**Chyby a meze:** Příprava selže, když `install` nevrátí 0.

**Volající a návaznosti:** Testy příkazu `doctor`.

**Čas a životní cyklus:** Po dobu jednoho testu.

<a id="symbol-5f23ea57ea3a8718"></a>
### `_doctor`

**ID:** `SYMBOL-5f23ea57ea3a8718` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:44–46`

```python
def _doctor(cli, koren: Path, capsys) -> tuple[int, str]:
```

**Účel:** Spustí `doctor --bez-dockeru` nad dočasným kořenem.

**Vstupy:** `cli`, `koren`, `capsys`.

**Výstup:** Dvojice `(návratový kód, výstup)`.

**Postup:** Zavolá `cli.main(["--koren", …, "doctor", "--bez-dockeru"])` a přečte zachycený výstup.

**Vedlejší účinky:** Výpis do zachyceného výstupu.

**Chyby a meze:** Docker se nespouští.

**Volající a návaznosti:** Testy příkazu `doctor`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-45be29b1e2496a0a"></a>
### `_set_env`

**ID:** `SYMBOL-45be29b1e2496a0a` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:49–52`

```python
def _set_env(koren: Path, klic: str, hodnota: str) -> None:
```

**Účel:** Přepíše jednu proměnnou v dočasném `.env`.

**Vstupy:** `koren`, `klic`, `hodnota`.

**Výstup:** None.

**Postup:** Regulárním výrazem nahradí řádek `KLIC=…` řádkem s novou hodnotou.

**Vedlejší účinky:** Zápis do dočasného `.env`.

**Chyby a meze:** Neexistující klíč nepřidá.

**Volající a návaznosti:** Testy datového klíče.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-84e7539f5af64c44"></a>
### `test_slozka_misto_souboru_je_chyba_s_navodem`

**ID:** `SYMBOL-84e7539f5af64c44` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:58–67`

```python
def test_slozka_misto_souboru_je_chyba_s_navodem(koren, capsys, jmeno):
```

**Dekorátory:** `@pytest.mark.parametrize("jmeno", ["nginx/security_headers.conf", "nginx/public/reset-password.html"])`

**Účel:** Hlídá, že složka na místě očekávaného souboru je chyba s návodem.

**Vstupy:** `koren`, `capsys`, `jmeno`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace dvou cest (`nginx/security_headers.conf`, `nginx/public/reset-password.html`). Soubor nahradí složkou; `doctor` vrátí 1, vypíše „je SLOZKA misto souboru“, zmíní „Is a directory“ a `rmdir`, nevypíše hlášku o chybějícím souboru a hlášku o složce jen jednou.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e142649c570b1746"></a>
### `test_slozka_v_compose_bind_mountu_je_chyba`

**ID:** `SYMBOL-e142649c570b1746` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:70–81`

```python
def test_slozka_v_compose_bind_mountu_je_chyba(koren, capsys):
```

**Účel:** Hlídá, že složka na místě souboru připojeného v `docker-compose.yml` je chyba.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoří složku `nginx/security_headers.conf` v kořeni a compose, který ji připojuje na soubor (plus složku na složku a zakomentovaný řádek). `doctor` vrátí 1 a nahlásí jen první případ.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a5dfd951923ed9af"></a>
### `test_nginx_conf_jako_slozka`

**ID:** `SYMBOL-a5dfd951923ed9af` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:84–89`

```python
def test_nginx_conf_jako_slozka(koren, capsys):
```

**Účel:** Hlídá, že `deploy/nginx.conf` jako složka je chyba.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor nahradí složkou; `doctor` vrátí 1 a vypíše „je SLOZKA misto souboru“.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-eab621e5ea5322a7"></a>
### `test_data_klic_nastaveny_ok_bez_hodnoty`

**ID:** `SYMBOL-eab621e5ea5322a7` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:94–101`

```python
def test_data_klic_nastaveny_ok_bez_hodnoty(koren, capsys):
```

**Účel:** Hlídá, že nastavený `DATA_ENCRYPTION_KEY` je OK a výstup neobsahuje hodnoty klíčů.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `doctor` vrátí 0, vypíše „OK     DATA_ENCRYPTION_KEY je nastaveny“ a hodnoty `DATA_ENCRYPTION_KEY`, `CREDENTIALS_ENCRYPTION_KEY` ani `JWT_SECRET_KEY` z dočasného `.env` ve výstupu nejsou.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-40ddfa4b4617eb7f"></a>
### `test_prazdny_data_klic_je_pozor_a_rekne_nahradu`

**ID:** `SYMBOL-40ddfa4b4617eb7f` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:104–112`

```python
def test_prazdny_data_klic_je_pozor_a_rekne_nahradu(koren, capsys):
```

**Účel:** Hlídá, že prázdný `DATA_ENCRYPTION_KEY` je jen upozornění s vysvětlením náhrady.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyprázdní klíč; `doctor` vrátí 0 a vypíše „POZOR“ s tím, že se místo něj používá `CREDENTIALS_ENCRYPTION_KEY`, zmíní pseudonymy a neprozradí hodnoty klíčů.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-83275147ede19351"></a>
### `test_prazdny_data_i_cred_klic_varuje_pred_jwt`

**ID:** `SYMBOL-83275147ede19351` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:115–121`

```python
def test_prazdny_data_i_cred_klic_varuje_pred_jwt(koren, capsys):
```

**Účel:** Hlídá upozornění, když chybí oba šifrovací klíče.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyprázdní `DATA_ENCRYPTION_KEY` i `CREDENTIALS_ENCRYPTION_KEY`; výstup musí obsahovat větu o obou prázdných klíčích a zmínku o `JWT_SECRET_KEY`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-efc0511fb45e7abf"></a>
### `test_verdikt_disku`

**ID:** `SYMBOL-efc0511fb45e7abf` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:126–132`

```python
def test_verdikt_disku():
```

**Účel:** Hlídá prahy funkce `verdikt_disku`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S jednotkou `GB` nástroje: půl GB volna ze 100 je `chyba`, 3 ze 100 `pozor`, 8 ze 200 (pod 10 %) `pozor` a 50 ze 100 `ok`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1b57d78a27183619"></a>
### `test_doctor_vypise_volne_misto`

**ID:** `SYMBOL-1b57d78a27183619` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:135–137`

```python
def test_doctor_vypise_volne_misto(koren, capsys):
```

**Účel:** Hlídá, že `doctor` vypíše volné místo.

**Vstupy:** `koren`, `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výstup obsahuje „volne misto pro repo“.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6f6881f1e53d7e8e"></a>
### `test_plny_disk_je_chyba`

**ID:** `SYMBOL-6f6881f1e53d7e8e` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:140–145`

```python
def test_plny_disk_je_chyba(koren, capsys, monkeypatch):
```

**Účel:** Hlídá, že téměř plný disk je chyba.

**Vstupy:** `koren`, `capsys`, `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nahradí `shutil.disk_usage` nástroje funkcí, která vrátí 0,2 GB volna ze 100; `doctor` vrátí 1 a vypíše „CHYBA  volne misto“.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1c7c2d2868fd8263"></a>
### `test_cesty_certifikatu_bez_komentaru_a_klice`

**ID:** `SYMBOL-1c7c2d2868fd8263` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:150–155`

```python
def test_cesty_certifikatu_bez_komentaru_a_klice():
```

**Účel:** Hlídá, že `cesty_certifikatu` vrátí jen aktivní cestu certifikátu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Z textu se zakomentovaným řádkem, řádkem `ssl_certificate` a řádkem `ssl_certificate_key` vrátí jen cestu z `ssl_certificate` (syntetická doména `server.example.org`).

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d0b9a9822971101f"></a>
### `test_cert_vysledek`

**ID:** `SYMBOL-d0b9a9822971101f` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:159–164`

```python
def test_cert_vysledek(capsys, dny, slovo):
```

**Dekorátory:** `@pytest.mark.parametrize("dny, slovo", [(-1, "CHYBA"), (5, "POZOR"), (60, "OK")])`

**Účel:** Hlídá slovo výsledku podle zbývající platnosti certifikátu.

**Vstupy:** `capsys`, `dny`, `slovo`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace tří případů: −1 den `CHYBA`, 5 dní `POZOR`, 60 dní `OK`. Volá `_cert_vysledek` s pevným `ted` a kontroluje začátek výstupu.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3efa9200e25293f5"></a>
### `_cert_pem`

**ID:** `SYMBOL-3efa9200e25293f5` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:167–185`

```python
def _cert_pem(tmp_path: Path, dni: int) -> Path:
```

**Účel:** Vyrobí dočasný testovací certifikát s danou platností.

**Vstupy:** `tmp_path`, `dni`.

**Výstup:** Cesta k `fullchain.pem`.

**Postup:** Bez knihovny `cryptography` test přeskočí (`importorskip`). Jinak vytvoří klíč EC, certifikát podepsaný sám sebou pro syntetickou doménu, platný od včerejška do `dni` dní a uloží ho ve formátu PEM do struktury podobné Let’s Encrypt v dočasné složce.

**Vedlejší účinky:** Zápis do dočasné složky.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_doctor_precte_platnost_certifikatu_z_gb_cert_dir`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-9b8a7656ed69b1c0"></a>
### `test_doctor_precte_platnost_certifikatu_z_gb_cert_dir`

**ID:** `SYMBOL-9b8a7656ed69b1c0` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:189–199`

```python
def test_doctor_precte_platnost_certifikatu_z_gb_cert_dir(koren, capsys, monkeypatch, tmp_path, dni, slovo):
```

**Dekorátory:** `@pytest.mark.parametrize("dni, slovo", [(90, "OK     TLS certifikat"), (10, "POZOR  TLS certifikat")])`

**Účel:** Hlídá, že `doctor` přečte platnost certifikátu ze složky v proměnné `GB_CERT_DIR`.

**Vstupy:** `koren`, `capsys`, `monkeypatch`, `tmp_path`, `dni`, `slovo`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace: 90 dní dá „OK     TLS certifikat“, 10 dní „POZOR  TLS certifikat“. Nastaví `GB_CERT_DIR`, zapíše `nginx.conf` s cestami certifikátu a klíče; výstup musí obsahovat očekávané slovo a cestu certifikátu a nesmí zmínit soukromý klíč.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6b88c30b6f6b9c1e"></a>
### `test_neznama_platnost_certifikatu_je_pozor_s_prikazem`

**ID:** `SYMBOL-6b88c30b6f6b9c1e` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:202–211`

```python
def test_neznama_platnost_certifikatu_je_pozor_s_prikazem(koren, capsys, monkeypatch, tmp_path):
```

**Účel:** Hlídá, že neznámá platnost certifikátu je upozornění s příkazem k ruční kontrole.

**Vstupy:** `koren`, `capsys`, `monkeypatch`, `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Neexistující `GB_CERT_DIR` a náhrada `konec_platnosti_z_portu` vracející `None`; `doctor` vrátí 0 a vypíše „POZOR  platnost TLS certifikatu“ s příkazem `openssl x509 -enddate`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-91e0959be7ea6409"></a>
### `test_stav_kontejneru_a_vyhodnoceni`

**ID:** `SYMBOL-91e0959be7ea6409` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:216–229`

```python
def test_stav_kontejneru_a_vyhodnoceni(capsys):
```

**Účel:** Hlídá rozbor výpisu kontejnerů a jejich vyhodnocení.

**Vstupy:** `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Z výpisu čtyř služeb (dvě zdravé, `nginx` se restartuje, dohled běží nezdravý) `vyhodnot_kontejnery` vypíše OK pro běžící službu, CHYBA pro `nginx` s nápovědou „Is a directory“, CHYBA pro nezdravý dohled a napočítá 2 chyby.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-eca295e31c889d0c"></a>
### `test_chybejici_kontejner_je_jen_pozor`

**ID:** `SYMBOL-eca295e31c889d0c` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:232–236`

```python
def test_chybejici_kontejner_je_jen_pozor(capsys):
```

**Účel:** Hlídá, že chybějící kontejnery jsou jen upozornění.

**Vstupy:** `capsys`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Prázdný stav dá 0 chyb a 3 upozornění (tři očekávané služby).

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1388e37c3a03370d"></a>
### `test_projekt_compose_z_name`

**ID:** `SYMBOL-1388e37c3a03370d` · **Druh:** funkce · **Zdroj:** `deploy/tests/test_vm_doctor_2026_11_17.py:239–241`

```python
def test_projekt_compose_z_name(koren):
```

**Účel:** Hlídá, že název projektu compose se čte z klíče `name`.

**Vstupy:** `koren`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_projekt_compose(koren)` vrátí `glucobite`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
