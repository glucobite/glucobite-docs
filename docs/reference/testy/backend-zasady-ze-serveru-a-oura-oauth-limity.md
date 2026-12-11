# Testy backendu: zásady ochrany dat ze serveru a limity připojení Oura

[Reference](../README.md) · [Endpoint zásad](../backend/zasady-ochrany-dat-ze-serveru.md) · [Router Oura](../backend/oura-router.md#symbol-4e17a60a98a87ac9) · [Omezovač požadavků](../backend/bezpecnost-zaklad.md)

Dva testové moduly z commitu `ff281cb91` (17. 11. 2026). První hlídá endpoint zásad ochrany osobních údajů: tvar odpovědi pro mobil, shodu tří jazyků, obsah textů, výběr jazyka, náhradu češtinou, odpověď 503, přístup bez přihlášení a kontakt na správce. Druhý hlídá nové limity připojení prstenu Oura: nejvýš 20 vydaných stavů OAuth za 10 minut na účet pro `/oura/login` a `/oura/login-url` dohromady, nejvýš 30 návratů `/oura/callback` za minutu na adresu klienta a tvrdý strop paměti spotřebovaných podpisů. Limity jsou podle zprávy commitu záměrně volné.

**Platnost:** Testový kód repozitáře od `ff281cb91` (17. 11. 2026); testy samy nejsou součástí nasazení; chování, které hlídají, má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729` (dřívější backend 1.55.3, `035b7b1a9`, ho neměl).

Stránka popisuje 29 definic. Zdroje byly přečteny celé na HEAD `828e9871a` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení.

## Soubor `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py`

Soubor má 231 řádků (SHA-256 obsahu v LF `e82361113934e3fd2f71ee98b8d999b9d073b8819154a90890c51133da765498`) a přidal ho commit `ff281cb91` (17. 11. 2026). Commit `2de86dc6b` (19. 11. 2026) změnil očekávanou verzi textů na `1.0.1` a přidal test oddílu „Šifrování“. Konstanty modulu: `SLOZKA` (složka textů vedle balíku `backend`), `KLICE` (sedm klíčů odpovědi) a `ZAKAZANE` (seznam regulárních výrazů zakázaných a zastaralých formulací) a od `2de86dc6b` `SIFROVANI_VOLNY_TEXT` (pro každý jazyk nadpis oddílu „Šifrování“, povinná a zakázaná formulace). Parametrizace dává dohromady 29 případů (3 + 1 + 1 + 3 + 3 + 1 + 1 + 3 + 6 + 1 + 1 + 1 + 1 + 1 + 1 + 1), z toho jeden s databází.

**Platnost:** Testový kód repozitáře od `ff281cb91` (17. 11. 2026); testy samy nejsou součástí nasazení; chování, které hlídají, má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729` (dřívější backend 1.55.3, `035b7b1a9`, ho neměl).

<a id="symbol-87b39a190395fbb3"></a>
### `_app`

**ID:** `SYMBOL-87b39a190395fbb3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:39–42`

```python
def _app() -> FastAPI:
```

**Účel:** Sestaví minimální aplikaci FastAPI jen s routerem zásad.

**Vstupy:** Bez parametrů.

**Výstup:** `FastAPI` s routerem `app_privacy.router` pod prefixem `/api/v1`.

**Postup:** Vytvoří aplikaci a připojí router.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o celou aplikaci backendu: chybí ostatní routery a middleware.

**Volající a návaznosti:** `_get`.

**Čas a životní cyklus:** Nová aplikace při každém volání.

<a id="symbol-435d52d644ade721"></a>
### `_get`

**ID:** `SYMBOL-435d52d644ade721` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:45–50`

```python
def _get(path: str) -> httpx.Response:
```

**Účel:** Pošle požadavek GET na testovací aplikaci bez sítě.

**Vstupy:** `path: str`.

**Výstup:** `httpx.Response`.

**Postup:** Vnořená asynchronní funkce `_go` otevře `httpx.AsyncClient` nad `ASGITransport` aplikace z `_app` a pošle GET; `asyncio.run` ji spustí synchronně.

**Vedlejší účinky:** Žádné mimo paměť procesu.

**Chyby a meze:** Nelze volat z běžící smyčky asyncio.

**Volající a návaznosti:** Testy kontraktu, fallbacku, chyby 503 a správce.

**Čas a životní cyklus:** Synchronní obal asynchronního volání.

<a id="symbol-44fd4af95b01fcf5"></a>
### `_vse_textem`

**ID:** `SYMBOL-44fd4af95b01fcf5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:53–57`

```python
def _vse_textem(data: dict) -> str:
```

**Účel:** Spojí název a všechny nadpisy a texty oddílů do jednoho řetězce.

**Vstupy:** `data: dict` ve tvaru odpovědi.

**Výstup:** Text oddělený novými řádky.

**Postup:** Seznam z `title`, pak `heading` a `body` každého oddílu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Klíče ani kontakt správce nezahrnuje.

**Volající a návaznosti:** Testy obsahu textů.

**Čas a životní cyklus:** Čistá funkce.

<a id="symbol-b17860c9a8e9b945"></a>
### `bez_spravce`

**ID:** `SYMBOL-b17860c9a8e9b945` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:61–63`

```python
def bez_spravce(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture: vyprázdní jméno a e-mail správce v konfiguraci.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture`.

**Výstup:** Bez návratové hodnoty.

**Postup:** Nastaví `settings.donation_controller_name` a `donation_controller_email` na prázdný řetězec; monkeypatch je po testu vrátí.

**Vedlejší účinky:** Dočasná změna konfigurace procesu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_tvar_odpovedi_podle_kontraktu`.

**Čas a životní cyklus:** Po dobu jednoho testu.

<a id="symbol-15039d74614cc982"></a>
### `test_tvar_odpovedi_podle_kontraktu`

**ID:** `SYMBOL-15039d74614cc982` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:69–83`

```python
def test_tvar_odpovedi_podle_kontraktu(lang, bez_spravce):
```

**Dekorátory:** `@pytest.mark.parametrize("lang", ["cs", "en", "sk"])`

**Účel:** Hlídá přesný tvar odpovědi pro mobil ve třech jazycích.

**Vstupy:** `lang`, fixture `bez_spravce`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `lang` = `cs`, `en`, `sk` (3 případy). Odpověď musí mít stav 200, přesně sedm klíčů `KLICE`, `lang` shodný s dotazem, verzi `1.0.1`, datum ve tvaru `RRRR-MM-DD`, neprázdný název a neprázdný seznam oddílů s klíči `heading` a `body` a neprázdným obsahem. Se správcem vyprázdněným fixture `bez_spravce` musí být oba kontakty `None`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Pevná verze `1.0.1` (od commitu `2de86dc6b`; dřív `1.0.0`) v testu znamená, že nová verze textů změní i test. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f1aefdd563d563fe"></a>
### `test_tri_jazyky_stejny_pocet_oddilu_verze_a_datum`

**ID:** `SYMBOL-f1aefdd563d563fe` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:88–94`

```python
def test_tri_jazyky_stejny_pocet_oddilu_verze_a_datum():
```

**Účel:** Hlídá, že tři soubory textů mají stejný počet oddílů, stejnou verzi a stejné datum.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte `cs.json`, `en.json` a `sk.json` ze složky `contracts/privacy/texts` a porovná počty oddílů, hodnoty `version` a `updated`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Obsah překladů ani pořadí nadpisů neporovnává. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7fa39713c7170ea2"></a>
### `test_soubory_lf_a_utf8`

**ID:** `SYMBOL-7fa39713c7170ea2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:97–101`

```python
def test_soubory_lf_a_utf8():
```

**Účel:** Hlídá, že soubory textů mají konce řádků LF a jsou v UTF-8.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každý jazyk načte bajty, zkontroluje nepřítomnost CRLF a dekóduje je jako UTF-8.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-be7a3a9740a7baee"></a>
### `test_zadna_zakazana_slova_ani_zastarala_tvrzeni`

**ID:** `SYMBOL-be7a3a9740a7baee` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:117–120`

```python
def test_zadna_zakazana_slova_ani_zastarala_tvrzeni(lang):
```

**Dekorátory:** `@pytest.mark.parametrize("lang", ["cs", "en", "sk"])`

**Účel:** Hlídá, že texty zásad neobsahují výrazy zakázané pravidly textu projektu ani zastaralá tvrzení starého textu v aplikaci (vývoj vlastního modelu, šifrování, které se teprve připravuje).

**Vstupy:** `lang`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace podle jazyka (3 případy). Text z `pp.zasady(lang)` převede na malá písmena a pro každý vzor seznamu `ZAKAZANE` (regulární výrazy v češtině, angličtině a slovenštině) ověří, že se nevyskytuje.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Seznam vzorů je pevný; jiné formulace téhož významu test nepozná. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e304e50321eaef29"></a>
### `test_zadny_email_ani_adresa_natvrdo`

**ID:** `SYMBOL-e304e50321eaef29` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:124–127`

```python
def test_zadny_email_ani_adresa_natvrdo(lang):
```

**Dekorátory:** `@pytest.mark.parametrize("lang", ["cs", "en", "sk"])`

**Účel:** Hlídá, že v textech zásad není natvrdo e-mail ani webová adresa (kontakt jde jen z konfigurace).

**Vstupy:** `lang`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace podle jazyka (3 případy). Text nesmí obsahovat znak zavináče ani `http://` či `https://`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-996358ab6822cc1a"></a>
### `test_cesky_vykani_bez_tykani`

**ID:** `SYMBOL-996358ab6822cc1a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:130–134`

```python
def test_cesky_vykani_bez_tykani():
```

**Účel:** Hlídá vykání v české verzi.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V českém textu (malými písmeny) hledá vybrané tvary tykání jako celá slova a vyžaduje výskyt slova „vaše“.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Kontrola je jen podle pevného seznamu tvarů. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c39b362f3f3bb340"></a>
### `test_obsah_odpovida_kodu`

**ID:** `SYMBOL-c39b362f3f3bb340` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:137–143`

```python
def test_obsah_odpovida_kodu():
```

**Účel:** Hlídá, že česká verze obsahuje klíčová tvrzení, která autor ověřil proti kódu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyžaduje výskyt textů „Moje data a účet“, „Darovat data pro výzkum“, „end-to-end“, „pseudonymizovan“, „fotky jídel“, „zdravotní dokumenty“, „SQLCipher“ a „Hlášení pádů“.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Test kontroluje přítomnost slov, ne pravdivost celých vět. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e3dd3de41d3d2a42"></a>
### `test_v5_sifrovani_jen_volny_text_technickych_zaznamu`

**ID:** `SYMBOL-e3dd3de41d3d2a42` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:159–166`

```python
def test_v5_sifrovani_jen_volny_text_technickych_zaznamu(lang):
```

**Dekorátory:** `@pytest.mark.parametrize("lang", ["cs", "en", "sk"])`

**Účel:** Hlídá, že oddíl „Šifrování“ slibuje šifrování jen volného textu technických záznamů, ne celých záznamů.

**Vstupy:** `lang`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace `lang` = `cs`, `en`, `sk` (3 případy). Z konstanty `SIFROVANI_VOLNY_TEXT` vezme nadpis oddílu, povinnou a zakázanou formulaci jazyka, načte texty službou `zasady` a najde oddíl s tímto nadpisem. Jeho text musí obsahovat formulaci o volném textu technických záznamů a nesmí obsahovat starší formulaci o technických záznamech událostí a chyb celých. Verze textů musí být `1.0.1` a datum `2026-11-19`.

**Vedlejší účinky:** Žádné; čte jen soubory textů.

**Chyby a meze:** Kontroluje přítomnost a nepřítomnost formulací, ne pravdivost celé věty ani kód šifrování. Komentář testu odkazuje na model chybového záznamu, kde jsou druh chyby, endpoint, obrazovka, verze a čas samostatné sloupce. Chybí-li oddíl s nadpisem, selže `next` výjimkou `StopIteration`. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu. Hlídá soubory textů popsané na stránce [endpointu zásad](../backend/zasady-ochrany-dat-ze-serveru.md).

**Čas a životní cyklus:** Synchronní test; od commitu `2de86dc6b` (19. 11. 2026).

<a id="symbol-495def093e6cd785"></a>
### `test_fallback_a_normalizace_jazyka`

**ID:** `SYMBOL-495def093e6cd785` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:174–177`

```python
def test_fallback_a_normalizace_jazyka(dotaz, ocekavany):
```

**Účel:** Hlídá výběr jazyka endpointem.

**Vstupy:** `dotaz`, `ocekavany`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Parametrizace šesti dotazů: bez parametru, `de`, prázdný `lang` a `cs-CZ` vrátí `cs`, `SK` vrátí `sk` a `en_US` vrátí `en`; vždy se stavem 200.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c393f941abae607c"></a>
### `test_chybejici_soubor_jazyka_spadne_na_cs`

**ID:** `SYMBOL-c393f941abae607c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:180–183`

```python
def test_chybejici_soubor_jazyka_spadne_na_cs(tmp_path):
```

**Účel:** Hlídá, že chybějící soubor požadovaného jazyka vede na češtinu.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do dočasné složky zkopíruje jen `cs.json` a `pp.zasady("en", slozka=tmp_path)` musí vrátit `lang` = `cs`.

**Vedlejší účinky:** Zápis do dočasné složky pytestu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a81e6013667a7c4b"></a>
### `test_vadny_soubor_jazyka_spadne_na_cs`

**ID:** `SYMBOL-a81e6013667a7c4b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:186–189`

```python
def test_vadny_soubor_jazyka_spadne_na_cs(tmp_path):
```

**Účel:** Hlídá, že vadný soubor požadovaného jazyka vede na češtinu.

**Vstupy:** `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vedle platného `cs.json` zapíše `en.json` s verzí a prázdným seznamem oddílů; výsledek pro `en` musí mít `lang` = `cs`.

**Vedlejší účinky:** Zápis do dočasné složky pytestu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-df998fe875c67835"></a>
### `test_vadne_i_cs_je_503_s_duvodem`

**ID:** `SYMBOL-df998fe875c67835` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:192–197`

```python
def test_vadne_i_cs_je_503_s_duvodem(monkeypatch, tmp_path):
```

**Účel:** Hlídá, že když nejde načíst ani češtinu, endpoint vrátí 503 s důvodem.

**Vstupy:** `monkeypatch`, `tmp_path`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do dočasné složky zapíše neplatný JSON jako `cs.json`, přesměruje `pp.SLOZKA_TEXTU` a ověří stav 503 a `reason` = `privacy_unavailable`.

**Vedlejší účinky:** Zápis do dočasné složky a dočasná změna konstanty modulu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b3e977b41fac6d00"></a>
### `test_endpoint_nema_zadnou_zavislost_na_prihlaseni`

**ID:** `SYMBOL-b3e977b41fac6d00` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:202–205`

```python
def test_endpoint_nema_zadnou_zavislost_na_prihlaseni():
```

**Účel:** Hlídá, že endpoint nemá závislost na přihlášení ani souhlasu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Najde trasu `/app/privacy` v routeru a zkontroluje, že žádná závislost nemá v názvu `user`, `auth` ani `consent`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Kontrola jen podle názvů funkcí závislostí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9e0314ca6a4f231c"></a>
### `test_v_cele_aplikaci_bez_tokenu_200`

**ID:** `SYMBOL-9e0314ca6a4f231c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:210–213`

```python
async def test_v_cele_aplikaci_bez_tokenu_200(client):
```

**Dekorátory:** `@pytest.mark.db`, `@pytest.mark.asyncio`

**Účel:** Hlídá, že v celé aplikaci backendu endpoint odpoví bez tokenu.

**Vstupy:** Fixture `client`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přes fixture `client` (celá aplikace) pošle `GET /api/v1/app/privacy?lang=en` a čeká stav 200 a `lang` = `en`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Značky `@pytest.mark.db` a `@pytest.mark.asyncio`; fixture `client` dodává sdílený conftest backendu a test patří mezi testy s databází. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest (asynchronní test s databází).

**Čas a životní cyklus:** Asynchronní test.

<a id="symbol-174982f8dee09578"></a>
### `test_spravce_z_konfigurace`

**ID:** `SYMBOL-174982f8dee09578` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:218–223`

```python
def test_spravce_z_konfigurace(monkeypatch):
```

**Účel:** Hlídá převzetí správce z konfigurace včetně oříznutí mezer.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví jméno s mezerami kolem a syntetickou adresu na doméně `example.org`; odpověď pro `sk` musí vrátit oříznuté jméno a stejnou adresu.

**Vedlejší účinky:** Dočasná změna konfigurace procesu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9f08c8c49be6b6c9"></a>
### `test_spravce_jen_mezery_je_null`

**ID:** `SYMBOL-9f08c8c49be6b6c9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_app_privacy_zasady_ze_serveru_2026_11_17.py:226–231`

```python
def test_spravce_jen_mezery_je_null(monkeypatch):
```

**Účel:** Hlídá, že jméno jen z mezer a prázdný e-mail dávají `null`.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví jméno na mezery a e-mail na prázdný řetězec; oba kontakty odpovědi musí být `None`.

**Vedlejší účinky:** Dočasná změna konfigurace procesu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_oura_oauth_limity_2026_11_17.py`

Soubor má 87 řádků (SHA-256 obsahu v LF `b4a36851627004fc7f839e217d85770fa687a6f7fc0d8de8bdcd937a5250f3f3`) a přidal ho commit `ff281cb91` (17. 11. 2026). Modul importuje `middleware.rate_limit` jako `rl` a `routers.oura`. Parametrizace nemá; databázi nepotřebuje. Hlídané funkce `oura_oauth_start_user_limit` a `oura_callback_rate_limit` a strop `_MAX_SPOTREBOVANYCH` přibyly týmž commitem `ff281cb91` v existujících souborech.

**Platnost:** Testový kód repozitáře od `ff281cb91` (17. 11. 2026); testy samy nejsou součástí nasazení; chování, které hlídají, má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729` (dřívější backend 1.55.3, `035b7b1a9`, ho neměl).

<a id="symbol-fbdad6734a093c5d"></a>
### `limiter`

**ID:** `SYMBOL-fbdad6734a093c5d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:25–28`

```python
def limiter(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixture: zapne omezovač požadavků a vyprázdní jeho stav.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture`.

**Výstup:** Bez návratové hodnoty.

**Postup:** Nastaví `rate_limit._ENABLED` na `True` a `_buckets` i `_okno_klice` na prázdné slovníky.

**Vedlejší účinky:** Dočasná změna stavu modulu `middleware.rate_limit`.

**Chyby a meze:** V testovacím prostředí je omezovač jinak vypnutý; fixture ho zapne jen pro daný test.

**Volající a návaznosti:** Testy limitů na účet a na IP.

**Čas a životní cyklus:** Po dobu jednoho testu.

<a id="symbol-bda4627f91256dad"></a>
### `_Req`

**ID:** `SYMBOL-bda4627f91256dad` · **Druh:** třída · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:31–34`

```python
class _Req:
```

**Účel:** Náhrada požadavku pro omezovač s hlavičkou adresy klienta.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s `headers` a `client`.

**Postup:** Jen nese hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečný `Request` Starlette.

**Volající a návaznosti:** `test_callback_limit_na_ip`.

**Čas a životní cyklus:** Bez stavu.

<a id="symbol-90b9697c6c3215a5"></a>
### `_Req.__init__`

**ID:** `SYMBOL-90b9697c6c3215a5` · **Druh:** metoda · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:32–34`

```python
def __init__(self, ip: str):
```

**Účel:** Konstruktor náhradního požadavku.

**Vstupy:** `ip: str`.

**Výstup:** Instance.

**Postup:** Nastaví `headers = {"x-real-ip": ip}` a `client = None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_callback_limit_na_ip`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-6ea04614ba9d62b8"></a>
### `test_start_oauth_limit_na_ucet`

**ID:** `SYMBOL-6ea04614ba9d62b8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:37–44`

```python
def test_start_oauth_limit_na_ucet(limiter):
```

**Účel:** Hlídá limit startu připojení Oura na účet.

**Vstupy:** Fixture `limiter`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro účet 7 zavolá `oura_oauth_start_user_limit` tolikrát, kolik povoluje `OURA_OAUTH_START_MAX_ZA_10_MIN`; další volání musí vyhodit `HTTPException` se stavem 429. Jiný účet (8) má vlastní limit a projde.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-46529e236618487b"></a>
### `test_start_oauth_limit_je_volny`

**ID:** `SYMBOL-46529e236618487b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:47–49`

```python
def test_start_oauth_limit_je_volny():
```

**Účel:** Hlídá, že limity jsou záměrně volné.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Obě konstanty `OURA_OAUTH_START_MAX_ZA_10_MIN` a `OURA_CALLBACK_MAX_ZA_MINUTU` musí být aspoň 10.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e740c2a7809fcd1f"></a>
### `test_callback_limit_na_ip`

**ID:** `SYMBOL-e740c2a7809fcd1f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:52–58`

```python
def test_callback_limit_na_ip(limiter):
```

**Účel:** Hlídá limit návratu z přihlášení Oura na adresu klienta.

**Vstupy:** Fixture `limiter`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro jednu syntetickou adresu z dokumentačního rozsahu zavolá `oura_callback_rate_limit` tolikrát, kolik povoluje `OURA_CALLBACK_MAX_ZA_MINUTU`; další volání musí vrátit 429. Jiná adresa projde.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-9d58e599d9259b27"></a>
### `test_endpointy_limit_opravdu_volaji`

**ID:** `SYMBOL-9d58e599d9259b27` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:61–66`

```python
def test_endpointy_limit_opravdu_volaji():
```

**Účel:** Hlídá, že endpointy limity skutečně používají.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdrojový text funkcí `oura_login` a `oura_login_url` musí obsahovat volání `oura_oauth_start_user_limit` (`inspect.getsource`) a závislosti trasy končící `/callback` musí obsahovat `oura_callback_rate_limit`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** Kontrola je textová a podle seznamu závislostí; samotné požadavky neposílá. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b8df2a98379d8676"></a>
### `test_spotrebovane_podpisy_maji_strop`

**ID:** `SYMBOL-b8df2a98379d8676` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:69–78`

```python
def test_spotrebovane_podpisy_maji_strop(monkeypatch):
```

**Účel:** Hlídá strop paměti spotřebovaných podpisů stavu OAuth.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyprázdní `_spotrebovane_podpisy`, nastaví `_MAX_SPOTREBOVANYCH` na 3 a pro pět uživatelů vytvoří podepsaný stav a hned ho spotřebuje; každá spotřeba musí vrátit správného uživatele a velikost paměti nesmí přesáhnout 3. Na konci paměť vyprázdní.

**Vedlejší účinky:** Dočasná změna konstanty a paměti modulu `routers.oura`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bf6a847973488f87"></a>
### `test_report_token_ma_limit_dal`

**ID:** `SYMBOL-bf6a847973488f87` · **Druh:** funkce · **Zdroj:** `backend/tests/test_oura_oauth_limity_2026_11_17.py:81–87`

```python
def test_report_token_ma_limit_dal():
```

**Účel:** Kotva: veřejná trasa reportu `/report/{token}` má dál svůj limit.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V routeru `report_html` najde trasu `/report/{token}` a ověří, že mezi závislostmi je `public_report_rate_limit`.

**Vedlejší účinky:** Žádné mimo testovací náhrady popsané v postupu.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
