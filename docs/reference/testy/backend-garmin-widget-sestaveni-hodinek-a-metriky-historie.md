# Testy backendu: Garmin – widget, sestavení hodinek a metriky historie

[Reference](../README.md) · [Přenos Garmin Connect IQ](../backend/garmin-ciq-prenos.md#symbol-f9b2a6ad524a36cb) · [Skript sestavení widgetu](../provoz/build-widget-skript.md) · [Zobrazení na hodinkách](../garmin/zobrazeni.md) · [Sestavení hodinek](../garmin/sestav-hodinky.md)

Pět testových modulů backendu z 26. až 29. 10. 2026 hlídá hodinky Garmin. Filtr metriky v historii Garmin Connect IQ na serveru, adresu serveru z konfigurace místo kódu widgetu, rozvržení glance a patičky na různých displejích, seznam podporovaných modelů a brány skriptů sestavení widgetu a ciferníku. Kromě filtru historie testy kód hodinek nespouštějí: čtou zdroj Monkey C, manifesty a skripty PowerShellu jako text a výpočty rozvržení a brány adresy kontrolují kopiemi v Pythonu. Jediný test chování pustí oddíl skriptu v PowerShellu nad syntetickými soubory. Zobrazení IOB na glance stránka jen popisuje.

Stránka popisuje 53 definic 5 modulů s 49 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Karty jsou definice modulu a metody tříd; vnořené funkce, vnořené třídy a anonymní funkce jsou součástí karty rodiče a konstanty modulů popisuje úvod oddílu souboru. Seznamy případů parametrizace jsou v dekorátorech zkrácené na počet. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`). Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané.

## Soubor `backend/tests/test_1967_garmin_ciq_history_metric_2026_10_28.py`

Soubor má 60 řádků (SHA-256 obsahu v LF `fb9ef6023b21c266a4dad1c6df35fbd9e20e551a1621e1e5ee440acaa8d8e527`). Přidal ho commit `0549c00df` (27. 10. 2026). Hlídá volitelný filtr `metric` u `GET /api/v1/garmin-ciq/history`: bez něj zůstává dotaz stejný jako dřív, s ním se vrátí jen řádky, kde má zvolená metrika hodnotu. Funkce endpointu se volá přímo s náhradní session a kontroluje se text SQL; databáze se nepoužije. Modul nemá konstanty. Definic: 7, z toho 3 testy; testy celkem: 6 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-1d6772c0a011efd6"></a>
### `_FalesnaDB`

**ID:** `SYMBOL-1d6772c0a011efd6` · **Druh:** třída · **Zdroj:** `backend/tests/test_1967_garmin_ciq_history_metric_2026_10_28.py:18–24`

```python
class _FalesnaDB:
```

**Účel:** Náhradní session, která zaznamená dotazy endpointu historie a vrátí prázdný výsledek.

**Vstupy:** Viz `__init__`.

**Výstup:** Objekt s polem `dotazy` a metodou `execute`.

**Postup:** Uloží každý dotaz; výsledek se tváří jako prázdný seznam řádků.

**Vedlejší účinky:** Žádné mimo paměť objektu.

**Chyby a meze:** Nejde o skutečnou session; databáze se nepoužije.

**Volající a návaznosti:** Testy dotazu modulu.

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-c07688a4f02d476e"></a>
### `_FalesnaDB.__init__`

**ID:** `SYMBOL-c07688a4f02d476e` · **Druh:** metoda · **Zdroj:** `backend/tests/test_1967_garmin_ciq_history_metric_2026_10_28.py:19–20`

```python
def __init__(self):
```

**Účel:** Konstruktor náhradní session.

**Vstupy:** Bez parametrů.

**Výstup:** Instance s prázdným seznamem `dotazy`.

**Postup:** Nastaví `dotazy = []`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy dotazu modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ac1a15726b2d0b9b"></a>
### `_FalesnaDB.execute`

**ID:** `SYMBOL-ac1a15726b2d0b9b` · **Druh:** metoda · **Zdroj:** `backend/tests/test_1967_garmin_ciq_history_metric_2026_10_28.py:22–24`

```python
async def execute(self, stmt):
```

**Účel:** Zaznamená dotaz a vrátí prázdný výsledek.

**Vstupy:** `stmt`: dotaz SQLAlchemy.

**Výstup:** Objekt, jehož `scalars().all()` vrátí prázdný seznam.

**Postup:** Připojí dotaz do `dotazy`. Výsledek sestaví ze `SimpleNamespace` a dvou anonymních funkcí, které jsou součástí této karty.

**Vedlejší účinky:** Změna seznamu `dotazy`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Funkce endpointu `get_garmin_ciq_history`.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-2c8e95ba10ed16aa"></a>
### `_sql`

**ID:** `SYMBOL-2c8e95ba10ed16aa` · **Druh:** funkce · **Zdroj:** `backend/tests/test_1967_garmin_ciq_history_metric_2026_10_28.py:27–28`

```python
def _sql(stmt) -> str:
```

**Účel:** Převede dotaz na text SQL malými písmeny.

**Vstupy:** `stmt`: dotaz.

**Výstup:** Text SQL.

**Postup:** Zkompiluje dotaz bez dosazení hodnot parametrů (`literal_binds` `False`) a převede na malá písmena.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy dotazu modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-fd5e23d34abbaf09"></a>
### `test_parametr_metric_je_volitelny_2026_10_28`

**ID:** `SYMBOL-fd5e23d34abbaf09` · **Druh:** funkce · **Zdroj:** `backend/tests/test_1967_garmin_ciq_history_metric_2026_10_28.py:31–38`

```python
def test_parametr_metric_je_volitelny_2026_10_28():
```

**Účel:** Hlídá, že parametr `metric` endpointu historie Garmin Connect IQ je volitelný a povolené hodnoty odpovídají sloupcům odpovědi.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Přečte signaturu `get_garmin_ciq_history` přes `inspect.signature`. Výchozí hodnota parametru `metric` (objekt `Query`) musí mít výchozí `None`. Hodnoty typu `Literal` uvnitř typu parametru se musí rovnat `HISTORY_METRICS` a `HISTORY_METRICS` musí být podmnožinou polí modelu `GarminCIQReadingResponse`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze; čte jen typy a signaturu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ed332d4fc46059dd"></a>
### `test_bez_metric_dotaz_beze_zmeny_2026_10_28`

**ID:** `SYMBOL-ed332d4fc46059dd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_1967_garmin_ciq_history_metric_2026_10_28.py:42–49`

```python
async def test_bez_metric_dotaz_beze_zmeny_2026_10_28():
```

**Dekorátory:** `@pytest.mark.asyncio`

**Účel:** Hlídá zpětnou kompatibilitu: bez `metric` je dotaz stejný jako dřív, bez filtru.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.mark.asyncio`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá funkci endpointu přímo s oknem 24 hodin, `metric=None`, náhradním uživatelem a `_FalesnaDB`. Výsledek musí být prázdný seznam a SQL prvního dotazu nesmí obsahovat „is not null“, ale musí obsahovat „order by“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze; kontroluje text SQL. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test.

<a id="symbol-a870549ba4f84ee5"></a>
### `test_metric_filtruje_jen_radky_s_hodnotou_2026_10_28`

**ID:** `SYMBOL-a870549ba4f84ee5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_1967_garmin_ciq_history_metric_2026_10_28.py:54–60`

```python
async def test_metric_filtruje_jen_radky_s_hodnotou_2026_10_28(metrika):
```

**Dekorátory:** `@pytest.mark.asyncio` · `@pytest.mark.parametrize('metrika', [4 případy])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že zadaná metrika omezí dotaz na řádky, kde má metrika hodnotu.

**Vstupy:** Parametrizace `metrika` (čtyři případy): `heart_rate`, `body_battery`, `stress` a `steps`. Dekorátory `@pytest.mark.asyncio` a parametrizace.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zavolá funkci endpointu s oknem 6 hodin a zadanou metrikou. SQL prvního dotazu musí obsahovat jméno metriky s podmínkou „is not null“ a `user_id`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze; kontroluje text SQL. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test.

## Soubor `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py`

Soubor má 199 řádků (SHA-256 obsahu v LF `39177bc0260ceba22ea06e53b8afab25cd629037342eea202d0dcb7058cfee0d`). Přidal ho commit `9b16d3da2` (26. 10. 2026), později ho upravily commity `f3718f61c` (27. 10. 2026), `ac1074fef` (27. 10. 2026), `3c63b15df` (3. 11. 2026) a `e7efa9159` (5. 11. 2026). Hlídá dvě změny widgetu verze 1.31.0. Adresa serveru už není v kódu napevno: skript `garmin-widget/build-widget.ps1` ji při sestavení vezme z `glucobite.config.json`, ověří a dosadí do šablony `GlucoBiteServer.mc.sablona`; vygenerovaný soubor do gitu nepatří. Glance na vívoactive 6 má na vysoké kartě svislý okraj, aby se spodní řádek neusekl, a nižší glance zůstávají beze změny. Testy čtou zdroj jako text a rozvržení počítají kopií v Pythonu; databázi, síť ani SDK nepoužívají. Konstanty modulu: cesty k souborům, zástupná značka adresy `_ZNACKA` a výšky písma a poslední řádek pilulky změřené v simulátoru SDK 9.2.0. Definic: 12, z toho 8 testů; testy celkem: 8 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídaný zdroj widgetu a ciferníku (složky `garmin-widget/` a `garmin-cifernik/`) je na HEAD `60cfb7572` shodný s revizí `07a4f642c`, ze které je ostré sestavení widgetu 1.31.0 a ciferníku 0.3.0 nainstalované u majitele od 18. 11. 2026. Kontrolovaný řádek `.gitignore` je na HEAD shodný s toutéž revizí.

<a id="symbol-31ec947bfb265ee3"></a>
### `_read`

**ID:** `SYMBOL-31ec947bfb265ee3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:53–56`

```python
def _read(path: Path) -> str:
```

**Účel:** Přečte soubor repozitáře; chybějící soubor je chyba testu, ne přeskočení.

**Vstupy:** `path`: cesta.

**Výstup:** Text v UTF-8.

**Postup:** Když soubor neexistuje, zavolá `pytest.fail` s větou, že se test nesmí přeskočit.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor test shodí.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-405da8932e73be88"></a>
### `_strip_comments`

**ID:** `SYMBOL-405da8932e73be88` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:59–73`

```python
def _strip_comments(src: str) -> str:
```

**Účel:** Odstraní z kódu Monkey C komentáře `//` mimo řetězce.

**Vstupy:** `src`: zdrojový text.

**Výstup:** Text bez komentářů.

**Postup:** Prochází každý řádek po znacích, uvozovka přepíná „uvnitř řetězce“; na `//` mimo řetězec zbytek řádku zahodí. Docstring: stejně jako starší test widgetu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Escapované uvozovky v řetězci nerozlišuje.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b2822bb0cee624d3"></a>
### `_tracked_mc`

**ID:** `SYMBOL-b2822bb0cee624d3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:76–78`

```python
def _tracked_mc() -> list[Path]:
```

**Účel:** Vrátí zdrojové soubory widgetu, které jsou v gitu.

**Vstupy:** Bez parametrů.

**Výstup:** Seřazený seznam cest `.mc`.

**Postup:** Vezme všechny `*.mc` ve složce `source` kromě vygenerovaného `GlucoBiteServer.mc`.

**Vedlejší účinky:** Čtení obsahu složky.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_q6_zadna_adresa_serveru_natvrdo_v_kodu_widgetu_2026_10_26`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-27e71aa0dd2f50fd"></a>
### `test_q6_zadna_adresa_serveru_natvrdo_v_kodu_widgetu_2026_10_26`

**ID:** `SYMBOL-27e71aa0dd2f50fd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:85–92`

```python
def test_q6_zadna_adresa_serveru_natvrdo_v_kodu_widgetu_2026_10_26():
```

**Účel:** Hlídá, že zdroj widgetu v gitu nemá žádnou adresu serveru napevno.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V každém souboru z `_tracked_mc` po odstranění komentářů hledá řetězec, který začíná adresou se schématem `http` nebo `https`; žádný nesmí najít. Docstring: do verze 1.30.1 byla adresa serveru v kódu šestkrát.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-741da1711362814c"></a>
### `test_q6_sablona_doplnuje_modul_parovani_vsemi_peti_adresami_2026_10_26`

**ID:** `SYMBOL-741da1711362814c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:95–111`

```python
def test_q6_sablona_doplnuje_modul_parovani_vsemi_peti_adresami_2026_10_26():
```

**Účel:** Hlídá, že šablona `GlucoBiteServer.mc.sablona` doplní do modulu `GlucoBitePairing` všech pět adres ze zástupné značky a cest API.

**Vstupy:** Bez parametrů; konstanty `_SABLONA` a `_ZNACKA` (zástupná značka adresy).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Šablona musí mít řádek `(:background)` hned před `module GlucoBitePairing {` (komentář: adresy jsou pak v pozadí i v glance). Konstanty `URL_API`, `URL_CURRENT`, `URL_INIT`, `URL_POLL` a `URL_UNPAIR` musí být značka plus cesta API Garmin Connect IQ. Šablona nesmí obsahovat žádnou adresu se schématem `http` ani `https` a musí jít dekódovat jako ASCII.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-aa7f21d9285a6198"></a>
### `test_q6_kod_pouziva_adresy_z_vygenerovaneho_souboru_2026_10_26`

**ID:** `SYMBOL-aa7f21d9285a6198` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:114–127`

```python
def test_q6_kod_pouziva_adresy_z_vygenerovaneho_souboru_2026_10_26():
```

**Účel:** Hlídá, že kód widgetu bere adresy z konstant modulu `GlucoBitePairing` a sám je nedefinuje.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `GlucoBiteBackground.mc` musí skládat `URL_API` s `/batch` a `/current` a nesmí mít `BASE`. `GlucoBiteFetcher.mc` a `GlucoBiteGlanceView.mc` musí používat `URL_CURRENT` bez vlastní konstanty `URL`, `GlucoBitePairingFg.mc` `URL_UNPAIR` a `GlucoBitePairing.mc` `URL_POLL` i `URL_INIT`, aniž by kteroukoli z pěti konstant sám definoval (komentář: dvojí definici by překladač odmítl).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ebfcd73584f2bec3"></a>
### `test_q6_build_widget_generuje_z_konfigurace_pred_otiskem_2026_10_26`

**ID:** `SYMBOL-ebfcd73584f2bec3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:130–149`

```python
def test_q6_build_widget_generuje_z_konfigurace_pred_otiskem_2026_10_26():
```

**Účel:** Hlídá, že `build-widget.ps1` vezme adresu serveru z `glucobite.config.json`, ověří ji a dosadí do šablony dřív, než spočítá otisk zdrojů.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí jít přečíst jako ASCII a obsahovat cestu ke `glucobite.config.json`, cestu k šabloně a pravidlo adresy: jen `https`, jméno hostitele, nepovinný port, bez cesty a s koncem `\z`. Test pravidlo převede do Pythonu a ověří, že dvě vymyšlené adresy v doméně `example` (jedna s portem) projdou a osm chybných (`http`, lomítko na konci, cesta, uvozovka, prázdný hostitel, chybějící schéma, mezera a koncový nový řádek) neprojde. Chybějící konfigurace musí končit `Die` a skript musí porovnávat adresu se vzorovou adresou z příkladu konfigurace. Oddíl `G1b - ADRESA SERVERU` musí být ve skriptu před oddílem `G3c`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a021e86c6e28eac1"></a>
### `test_q6_vygenerovany_soubor_je_v_gitignore_2026_10_26`

**ID:** `SYMBOL-a021e86c6e28eac1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:152–155`

```python
def test_q6_vygenerovany_soubor_je_v_gitignore_2026_10_26():
```

**Účel:** Hlídá, že vygenerovaný `GlucoBiteServer.mc` s adresou serveru jednotlivce je v `.gitignore`.

**Vstupy:** Bez parametrů; konstanta `_GENEROVANY` (cesta k souboru).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Mezi oříznutými řádky `.gitignore` musí být cesta vygenerovaného souboru.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-56d60cc6a8455e66"></a>
### `_rozvrzeni`

**ID:** `SYMBOL-56d60cc6a8455e66` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:162–169`

```python
def _rozvrzeni(h: int, line_h: int) -> dict:
```

**Účel:** Python kopie rozvržení glance z `GlucoBiteGlanceView._draw` (verze 1.31.0).

**Vstupy:** `h`: výška glance v pixelech; `line_h`: výška řádku písma.

**Výstup:** Slovník `inset`, `title`, `top`, `bottomY` a `spodek`.

**Postup:** Svislý okraj `inset` je dvanáctina výšky od výšky 140 výš, jinak 0. Titulek se zobrazí, když se po odečtení okrajů vejdou tři řádky a 8 pixelů. Spodní řádek začíná na `h - inset - line_h`; `spodek` je jeho konec.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kopie může se zdrojem widgetu nesouhlasit; zdroj hlídá samostatný textový test.

**Volající a návaznosti:** Testy rozvržení glance.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b08d6e48500df842"></a>
### `test_18_glance_kod_ma_svisly_okraj_pro_vysoke_glance_2026_10_26`

**ID:** `SYMBOL-b08d6e48500df842` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:172–182`

```python
def test_18_glance_kod_ma_svisly_okraj_pro_vysoke_glance_2026_10_26():
```

**Účel:** Hlídá, že kód glance má svislý okraj pro vysoké karty a anotace `(:glance)` zůstala.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `GlucoBiteGlanceView.mc` bez komentářů musí obsahovat přesné řádky okraje `inset`, podmínky titulku a polohy spodního řádku a kreslení titulku „GlucoBite“ na `padR` a `inset`. Ve zdroji s komentáři musí být právě dva řádky `(:glance)` (komentář: bez anotace by karta tiše zmizela).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2ffd2e7be8441da7"></a>
### `test_18_vivoactive6_spodni_radek_uvnitr_pilulky_2026_10_26`

**ID:** `SYMBOL-2ffd2e7be8441da7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:185–189`

```python
def test_18_vivoactive6_spodni_radek_uvnitr_pilulky_2026_10_26():
```

**Účel:** Hlídá, že na vívoactive 6 končí spodní řádek glance uvnitř viditelné pilulky karty.

**Vstupy:** Bez parametrů; konstanty `_VA6_XTINY_H` (výška písma změřená v simulátoru) a `_VA6_PILULKA_POSLEDNI_RADEK`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_rozvrzeni(146, _VA6_XTINY_H)` musí mít konec spodního řádku nejvýš o řádek pod posledním neprůhledným řádkem pilulky, okraj 12 a začátek spodního řádku 104. Komentář: do 1.30.1 končil řádek 10 pixelů pod okrajem pilulky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-342b14cfb8b7bbae"></a>
### `test_18_venu_sq2_a_fenix_beze_zmeny_2026_10_26`

**ID:** `SYMBOL-342b14cfb8b7bbae` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_adresa_z_konfigurace_a_glance_2026_10_26.py:192–199`

```python
def test_18_venu_sq2_a_fenix_beze_zmeny_2026_10_26():
```

**Účel:** Hlídá, že nižší glance (Venu Sq 2, fēnix 8 47 mm a Solar 47/51 mm) se rozvrhují stejně jako ve verzi 1.30.1.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro výšky 114, 130, 81 a 88 a čtyři výšky písma musí být okraj 0, konec spodního řádku rovný výšce a titulek zobrazený právě tehdy, když se vejdou tři řádky a 8 pixelů.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_widget_matice_hodinek_2026_10_27.py`

Soubor má 155 řádků (SHA-256 obsahu v LF `998b276f93eceff29a3d6b88edb3d2490b1532df3b1727330b350ad9f0aa7c99`). Přidal ho commit `f3718f61c` (27. 10. 2026), později ho upravily commity `ac1074fef` (27. 10. 2026) a `96d2ac5b1` (27. 10. 2026). Hlídá matici hodinek Garmin: widget a ciferník mají stejný seznam 69 modelů shodný s maticí `docs/matice-hodinek-garmin.json`, pravý okraj glance je jen na kulatém displeji, IOB na glance se nikdy neusekne a při nevejití se ukáže krátce vlevo dole, patička hlavní strany je na velkém hranatém displeji výš a ciferník 0.3.0 má záznam v changelogu. Testy čtou zdroj jako text; databázi, síť ani SDK nepoužívají. Konstanty modulu: cesty k manifestům, zdroji a dokumentům a `_VYCHOZI_MAJITELE` (sedm ID modelů výchozí sady). Definic: 11, z toho 7 testů; testy celkem: 7 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídaný zdroj widgetu a ciferníku (složky `garmin-widget/` a `garmin-cifernik/`) je na HEAD `60cfb7572` shodný s revizí `07a4f642c`, ze které je ostré sestavení widgetu 1.31.0 a ciferníku 0.3.0 nainstalované u majitele od 18. 11. 2026. Matice hodinek a changelog ciferníku v `docs/` jsou dokumentace repozitáře, ne součást vydání.

<a id="symbol-4e4f7813e12270a2"></a>
### `_read`

**ID:** `SYMBOL-4e4f7813e12270a2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:47–50`

```python
def _read(path: Path) -> str:
```

**Účel:** Přečte soubor repozitáře; chybějící soubor je chyba testu, ne přeskočení.

**Vstupy:** `path`: cesta.

**Výstup:** Text v UTF-8.

**Postup:** Když soubor neexistuje, zavolá `pytest.fail`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor test shodí.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-e00678496d6a27f1"></a>
### `_strip_comments`

**ID:** `SYMBOL-e00678496d6a27f1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:53–54`

```python
def _strip_comments(src: str) -> str:
```

**Účel:** Odstraní z každého řádku vše od `//`.

**Vstupy:** `src`: zdrojový text.

**Výstup:** Text bez komentářů.

**Postup:** Rozdělí text na řádky a z každého vezme část před prvním `//`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Na rozdíl od stejnojmenné funkce v modulu o adrese serveru nerozlišuje řetězce; `//` uvnitř řetězce zbytek řádku také zahodí.

**Volající a návaznosti:** Testy glance a patičky.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-7749a67228267343"></a>
### `_produkty`

**ID:** `SYMBOL-7749a67228267343` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:57–61`

```python
def _produkty(path: Path) -> list[str]:
```

**Účel:** Vrátí ID hodinek z manifestu Connect IQ bez zakomentovaných řádků.

**Vstupy:** `path`: cesta k `manifest.xml`.

**Výstup:** Seznam ID v pořadí výskytu.

**Postup:** Odstraní komentáře `<!-- … -->` (i víceřádkové) a vybere hodnoty `id` všech `<iq:product … />`. Komentář: zakomentovaný model není podporovaný, stejně jako ve skriptech sestavení.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy seznamu hodinek.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-23f3dd5a86a24991"></a>
### `test_15_widget_a_cifernik_maji_stejny_seznam_hodinek_2026_10_27`

**ID:** `SYMBOL-23f3dd5a86a24991` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:64–72`

```python
def test_15_widget_a_cifernik_maji_stejny_seznam_hodinek_2026_10_27():
```

**Účel:** Hlídá, že widget a ciferník mají stejný seznam 69 modelů hodinek včetně výchozí sady majitele a bez modelů, které se nepřeloží.

**Vstupy:** Bez parametrů; konstanta `_VYCHOZI_MAJITELE` (sedm ID modelů).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Manifest widgetu nesmí mít duplicitní ID, jeho množina se musí rovnat množině ciferníku (komentář: ciferník bez widgetu nemá data) a počet musí být 69. Výchozí sada musí být v seznamu a čtyři modely Instinct 3 Solar a Instinct E v něm nesmějí být (důvod v testu: pozadí 32 kB, widget se nepřeloží).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-268aa2a9dab37f19"></a>
### `test_15_matice_json_odpovida_manifestu_2026_10_27`

**ID:** `SYMBOL-268aa2a9dab37f19` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:75–87`

```python
def test_15_matice_json_odpovida_manifestu_2026_10_27():
```

**Účel:** Hlídá, že matice hodinek v `docs/matice-hodinek-garmin.json` odpovídá manifestu a hlídá limit velikosti pozadí.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Metadata matice musí uvádět widget 1.31.0, ciferník 0.3.0 a slovo „simulátor“ v poli `testovano`. Množina ID s `v_manifestu` se musí rovnat seznamu manifestu widgetu a každý takový model musí mít `pozadi_prg_B` nejvýš 30 500. Lidská verze `docs/MATICE-HODINEK-GARMIN.md` musí obsahovat „Testováno v simulátoru“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f52c526c16123143"></a>
### `test_15_glance_pravy_okraj_jen_na_kulatem_a_iob_nezmizi_2026_10_27`

**ID:** `SYMBOL-f52c526c16123143` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:90–97`

```python
def test_15_glance_pravy_okraj_jen_na_kulatem_a_iob_nezmizi_2026_10_27():
```

**Účel:** Hlídá pravý okraj glance jen na kulatém displeji a anotaci `(:glance)`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj glance bez komentářů musí obsahovat výchozí `padR = pad`, test tvaru displeje na kulatý a výpočet `padR` jako 18 % šířky od 200 pixelů, jinak 16 % (komentář: 9 % useklo číslici na fēnix 7S). Ve zdroji musí být právě dva řádky `(:glance)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-eff94f27110e65de"></a>
### `test_g2_glance_iob_na_kulatem_nikdy_na_w_minus_pad_2026_10_27`

**ID:** `SYMBOL-eff94f27110e65de` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:100–116`

```python
def test_g2_glance_iob_na_kulatem_nikdy_na_w_minus_pad_2026_10_27():
```

**Účel:** Hlídá, že IOB na kulatém glance se nikdy nekreslí k vnějšímu okraji `w - pad`, kde by se číslice usekla.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve zdroji glance nesmí být dřívější výběr okraje a kreslení IOB na `w - pad` nebo `w - iobR`; musí tam být kreslení na `w - padE`, `padE = padR`, výpočet dostupné šířky, zkrácení textu bez jednotky „ j“ pro druhý pokus a spodní řádek končící na `w - padE`. Docstring popisuje dřívější useknutou číslici při IOB od 10 jednotek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** DK11: jen popis zobrazení. Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8822718b48bd8008"></a>
### `test_g6_glance_iob_ktere_se_nevejde_jde_misto_jednotky_2026_10_27`

**ID:** `SYMBOL-8822718b48bd8008` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:119–137`

```python
def test_g6_glance_iob_ktere_se_nevejde_jde_misto_jednotky_2026_10_27():
```

**Účel:** Hlídá, že IOB, které se na glance nevejde, se ukáže krátce vlevo dole místo jednotky a nikdy useknuté.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Úsek od podmínky „IOB se nezobrazilo a krátký text existuje“ po kreslení spodního řádku musí nastavit levý text na krátké IOB v barvě IOB, jinak na samotné „IOB“. Náhrada musí být ve zdroji až po textu načítání. Zdroj musí znát čísla dílů dvou velikostí Instinct 3 AMOLED a pro ně `padE` 40 % šířky. Krátký text začíná jako `null` a naplní se až za podmínkou, že IOB není potvrzená nula (komentář: potvrzená nula se dál neukazuje).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** DK11: jen popis zobrazení. Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d3e81a07076ee2da"></a>
### `_footer_top_hranaty`

**ID:** `SYMBOL-d3e81a07076ee2da` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:140–142`

```python
def _footer_top_hranaty(h: int, row_h: int) -> int:
```

**Účel:** Python kopie `GlucoBiteDrawFg.footerTop` pro hranatý displej.

**Vstupy:** `h`: výška displeje; `row_h`: výška řádku.

**Výstup:** Horní souřadnice patičky.

**Postup:** Od výšky 400 pixelů odečte navíc třicetidvojku výšky, jinak 2 pixely.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kopie; zdroj hlídá textová část testu.

**Volající a návaznosti:** `test_15_paticka_venu_x1_vys_venu_sq2_beze_zmeny_2026_10_27`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-6ade197e97641ed0"></a>
### `test_15_paticka_venu_x1_vys_venu_sq2_beze_zmeny_2026_10_27`

**ID:** `SYMBOL-6ade197e97641ed0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:145–149`

```python
def test_15_paticka_venu_x1_vys_venu_sq2_beze_zmeny_2026_10_27():
```

**Účel:** Hlídá, že patička hlavní strany je na velkém hranatém displeji (Venu X1) výš a na Venu Sq 2 beze změny.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `GlucoBiteDrawFg.mc` bez komentářů musí obsahovat přesný řádek výpočtu pro hranatý displej. Kopie musí pro výšku 360 a řádek 30 dát 328 a pro výšku 486 dát 441.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e6885d415a5cca3d"></a>
### `test_15_cifernik_0_3_0_ma_zaznam_v_changelogu_2026_10_27`

**ID:** `SYMBOL-e6885d415a5cca3d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_widget_matice_hodinek_2026_10_27.py:152–155`

```python
def test_15_cifernik_0_3_0_ma_zaznam_v_changelogu_2026_10_27():
```

**Účel:** Hlídá, že ciferník 0.3.0 má verzi v manifestu i záznam v changelogu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Atribut `version` elementu `<iq:application>` v manifestu ciferníku musí být 0.3.0 a `docs/changelog/CHANGELOG-CIFERNIK.md` musí mít nadpis `# [0.3.0]`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py`

Soubor má 191 řádků (SHA-256 obsahu v LF `8920ba4f0934de594e6f7bdd87170c349e08747ea55c27329517d038c393eadd`). Přidal ho commit `ac1074fef` (27. 10. 2026), později ho upravil commit `23c6a581f` (29. 10. 2026). Hlídá brány skriptů sestavení widgetu a ciferníku: čisté ASCII, mazání starého `.prg` a červené ukončení kódem 1 při částečném selhání, zastavení při velikosti pozadí nad limitem a při delším jménu hostitele, odmítnutí místních adres v bráně adresy, počítání modelů až po odstranění komentářů v manifestu a souhlas s příručkou sestavení. Poslední test hlídá kontrolu lokalizací v `mobile/build-apk.ps1`. Skripty se čtou jako text; nic se nespouští. Konstanty modulu: cesty ke skriptům a příručce a `_APK`. Definic: 16, z toho 12 testů; testy celkem: 22 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané skripty `garmin-widget/build-widget.ps1` a `garmin-cifernik/build-cifernik.ps1` jsou vývojářské nástroje, které se spouštějí z repozitáře na počítači; na HEAD `60cfb7572` je jejich text shodný s revizí `07a4f642c`, ze které je ostré sestavení widgetu 1.31.0 a ciferníku 0.3.0 nainstalované u majitele od 18. 11. 2026. Poslední test čte `mobile/build-apk.ps1`, na HEAD shodný s revizemi `7b0b6e029` (APK 1.46.2+62, nainstalované 17. 11. 2026) a `527494428` (APK 1.47.0+63, nainstalované, instalace nahlášena 19. 11. 2026), a jeden test čte příručku sestavení v `docs/prirucka/`.

<a id="symbol-da7085bf011a1170"></a>
### `_text`

**ID:** `SYMBOL-da7085bf011a1170` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:33–36`

```python
def _text(p: Path) -> str:
```

**Účel:** Přečte skript nebo příručku; chybějící soubor je chyba testu.

**Vstupy:** `p`: cesta.

**Výstup:** Text v UTF-8.

**Postup:** Když soubor neexistuje, zavolá `pytest.fail` s větou, že se test nesmí přeskočit.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor test shodí.

**Volající a návaznosti:** `_kod` a test příručky.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-57875df6f2f115c2"></a>
### `_kod`

**ID:** `SYMBOL-57875df6f2f115c2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:39–41`

```python
def _kod(p: Path) -> str:
```

**Účel:** Vrátí jen vykonávané řádky skriptu PowerShellu, bez řádků komentářů.

**Vstupy:** `p`: cesta ke skriptu.

**Výstup:** Text skriptu bez řádků začínajících `#`.

**Postup:** Vynechá řádky, které po oříznutí mezer začínají `#` (docstring: aby test nechytal dokumentaci).

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Komentář za kódem na řádku zůstane.

**Volající a návaznosti:** Testy skriptů.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-afc6a5c5122f7956"></a>
### `_usek`

**ID:** `SYMBOL-afc6a5c5122f7956` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:44–46`

```python
def _usek(kod: str, od: str, do: str) -> str:
```

**Účel:** Vyřízne úsek textu mezi dvěma značkami.

**Vstupy:** `kod`: text; `od`: začátek; `do`: konec.

**Výstup:** Úsek od první `od` po první `do` za ní (bez `do`).

**Postup:** Použije `str.index`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Chybějící značka vyhodí `ValueError` a test selže.

**Volající a návaznosti:** Testy skriptů.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-f144b8983b395d91"></a>
### `test_ps1_jsou_ciste_ascii_2026_10_28`

**ID:** `SYMBOL-f144b8983b395d91` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:51–53`

```python
def test_ps1_jsou_ciste_ascii_2026_10_28(skript: Path) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize('skript', [2 případy], ids=lambda p: p.name)` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že skripty sestavení widgetu a ciferníku jsou čistě ASCII.

**Vstupy:** Parametrizace `skript` (dva případy: `build-widget.ps1` a `build-cifernik.ps1`, jména případů ze jména souboru přes anonymní funkci v dekorátoru).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý bajt souboru musí být menší než 128.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3c2b8e75e0728140"></a>
### `test_g4_stary_prg_se_maze_pred_monkeyc_2026_10_28`

**ID:** `SYMBOL-3c2b8e75e0728140` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:57–66`

```python
def test_g4_stary_prg_se_maze_pred_monkeyc_2026_10_28() -> None:
```

**Účel:** Hlídá, že skript widgetu smaže starý `.prg` před překladem a chybějící `.prg` po překladu bere jako selhání.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V úseku smyčky přes modely (od `foreach ($m in $modely)` po „Uklid“) musí být `Remove-Item -LiteralPath $outAbs` a volání překladače `& $mcBat.FullName`, mazání dřív než překlad. Úsek musí obsahovat i kontrolu `-not (Test-Path -LiteralPath $outAbs)` (komentář: exit 0 bez `.prg` je také selhání).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2598f99d5bc48020"></a>
### `test_g4_castecne_selhani_je_cervene_a_exit_1_2026_10_28`

**ID:** `SYMBOL-2598f99d5bc48020` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:69–74`

```python
def test_g4_castecne_selhani_je_cervene_a_exit_1_2026_10_28() -> None:
```

**Účel:** Hlídá, že částečné selhání překladu skončí červeně a kódem 1.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Za zápisem evidence vyřízne blok `if ($uspech -lt $vysledky.Count)` po „HOTOVO“. Blok musí mít `-ForegroundColor Red` a samostatný řádek `exit 1`. Docstring: dřív končilo zeleným „HOTOVO … 0/1“ s kódem 0.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0dc893aa2e012f3b"></a>
### `test_cifernik_uz_ma_g4_stejne_2026_10_28`

**ID:** `SYMBOL-0dc893aa2e012f3b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:77–80`

```python
def test_cifernik_uz_ma_g4_stejne_2026_10_28() -> None:
```

**Účel:** Hlídá, že skript ciferníku maže starý výstup a umí skončit kódem 1.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód `build-cifernik.ps1` musí obsahovat smazání výstupu před překladem `if (Test-Path $out) { Remove-Item $out -Force }` a samostatný řádek `exit 1`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-52728b6a0ca98b73"></a>
### `test_g5_g6_nad_limitem_je_die_2026_10_28`

**ID:** `SYMBOL-52728b6a0ca98b73` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:84–90`

```python
def test_g5_g6_nad_limitem_je_die_2026_10_28() -> None:
```

**Účel:** Hlídá, že brána `G6` (velikost pozadí) nad limitem zastaví sestavení, ne jen varuje.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód musí obsahovat `$PrgBgLimit = 30500`. Oddíl od nadpisu `G6 - VELIKOST POZADI` po nadpis `EVIDENCE` nesmí mít varování „POZADI PRILIS VELKE“, musí přidávat model do `$PrgBgPrilisVelke` a při neprázdném seznamu volat `Die`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7cda5a3cb9ffb58a"></a>
### `test_g5_g1b_delka_hostu_max_60_2026_10_28`

**ID:** `SYMBOL-7cda5a3cb9ffb58a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:93–97`

```python
def test_g5_g1b_delka_hostu_max_60_2026_10_28() -> None:
```

**Účel:** Hlídá, že brána `G1b` odmítne jméno hostitele delší než 60 znaků.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód musí obsahovat `$ApiHostMax = 60` a blok podmínky `if ($ApiHost.Length -gt $ApiHostMax)` po první složenou závorku musí obsahovat `Die`. Docstring: délka adresy serveru jde do pozadí widgetu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-05f93ada0ccf2e11"></a>
### `test_g10_g1b_odmitne_lokalni_adresy_a_regex_konci_z_2026_10_28`

**ID:** `SYMBOL-05f93ada0ccf2e11` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:101–108`

```python
def test_g10_g1b_odmitne_lokalni_adresy_a_regex_konci_z_2026_10_28() -> None:
```

**Účel:** Hlídá, že brána `G1b` odmítne místní a zkušební adresy a pravidlo adresy končí `\z`, ne `$`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód musí mít podmínku `-cnotmatch` s pravidlem, které začíná schématem `https` a končí `\z`, a nesmí mít pravidlo končící `$` (docstring: `$` v .NET pustí koncový nový řádek). Musí mít seznam adres porovnaný s `$ApiHostBezPortu` s voláním `Die` a seznam musí obsahovat `localhost`, adresu loopbacku a adresu hostitele v emulátoru Androidu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-69029f64be3eae3f"></a>
### `_host_projde`

**ID:** `SYMBOL-69029f64be3eae3f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:111–119`

```python
def _host_projde(api_base: str) -> bool:
```

**Účel:** Python kopie brány `G1b`: pravidlo adresy, zkušební adresy a délka hostitele.

**Vstupy:** `api_base`: adresa serveru.

**Výstup:** `True`, když adresa bránou projde.

**Postup:** Adresa musí celá odpovídat pravidlu: schéma `https`, hostitel a nepovinný port. Hostitel bez portu malými písmeny nesmí být jednou ze tří zkušebních adres a délka hostitele včetně portu musí být nejvýš 60 znaků.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Kopie může se skriptem nesouhlasit; skript hlídají textové testy.

**Volající a návaznosti:** `test_g10_g5_modelove_adresy_2026_10_28`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-71722382bb78153e"></a>
### `test_g10_g5_modelove_adresy_2026_10_28`

**ID:** `SYMBOL-71722382bb78153e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:136–137`

```python
def test_g10_g5_modelove_adresy_2026_10_28(adresa: str, ocekavam: bool) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize(('adresa', 'ocekavam'), [9 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá kopii brány `G1b` na modelových adresách.

**Vstupy:** Parametrizace `adresa`, `ocekavam` (devět případů): vymyšlená doména bez portu a s portem projdou; `localhost` (i velkými písmeny s portem), loopback a adresa emulátoru s portem neprojdou; koncový nový řádek neprojde; hostitel o 60 znacích projde a o 61 neprojde.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_host_projde(adresa)` musí vrátit očekávanou hodnotu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3a4fbbdd4ff19d75"></a>
### `test_g3_komentare_v_manifestu_se_odstrani_2026_10_28`

**ID:** `SYMBOL-3a4fbbdd4ff19d75` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:142–149`

```python
def test_g3_komentare_v_manifestu_se_odstrani_2026_10_28(skript: Path) -> None:
```

**Dekorátory:** `@pytest.mark.parametrize('skript', [2 případy], ids=lambda p: p.name)` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že skripty sestavení počítají modely z manifestu až po odstranění komentářů.

**Vstupy:** Parametrizace `skript` (dva případy: skript widgetu a ciferníku, jména případů přes anonymní funkci v dekorátoru).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kód musí obsahovat výraz pro odstranění `<!-- … -->` a výraz hledání `<iq:product` až za ním; hledání musí běžet nad proměnnou končící `BezKomentaru`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-61bda255cb85c345"></a>
### `test_g3_regex_komentaru_funguje_na_modelu_2026_10_28`

**ID:** `SYMBOL-61bda255cb85c345` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:152–160`

```python
def test_g3_regex_komentaru_funguje_na_modelu_2026_10_28() -> None:
```

**Účel:** Hlídá, že výraz pro komentáře odstraní jednořádkový i víceřádkový zakomentovaný model.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Na modelovém manifestu se dvěma aktivními a dvěma zakomentovanými modely musí po odstranění komentářů zůstat jen `venusq2` a `vivoactive6`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-391b7a5988acee65"></a>
### `test_prirucka_15_g6_stop_a_g1b_limit_2026_10_28`

**ID:** `SYMBOL-391b7a5988acee65` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:164–168`

```python
def test_prirucka_15_g6_stop_a_g1b_limit_2026_10_28() -> None:
```

**Účel:** Hlídá, že příručka sestavení uvádí bránu `G6` nad 30 500 B jako STOP a limit hostitele 60 znaků.

**Vstupy:** Bez parametrů; konstanta `_PRIRUCKA15` (`docs/prirucka/15-SESTAV-SI-APK-WIDGET-CIFERNIK.md`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text příručky musí obsahovat řádek tabulky s `**G6**`, „30 500 B“ a „| STOP“, dále „60 znaků“ a „N/N“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b21a3f2e7151055e"></a>
### `test_k_a7_1_build_apk_po_gen_l10n_overi_l10n_proti_repu_2026_10_28`

**ID:** `SYMBOL-b21a3f2e7151055e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_brany_g3_g4_g5_g10_2026_10_28.py:175–191`

```python
def test_k_a7_1_build_apk_po_gen_l10n_overi_l10n_proti_repu_2026_10_28() -> None:
```

**Účel:** Hlídá, že `mobile/build-apk.ps1` po generování lokalizací ověří složku `mobile/lib/l10n` proti repozitáři a při rozdílu nebo chybě gitu zastaví.

**Vstupy:** Bez parametrů; konstanta `_APK`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Skript musí být čistě ASCII. Blok mezi kroky `flutter gen-l10n` a `flutter analyze` musí volat `diff --quiet -- mobile/lib/l10n` s `--no-optional-locks`. Ve větvi pro rozdíl musí být nejdřív `diff --quiet -w` (jen rozdíl formátu dostane jinou větu, komentář z 29. 10. 2026) a potom `Die $L10nZamekVeta`; větev pro jinou chybu gitu musí také volat `Die`. Věta `$L10nZamekVeta` musí zmiňovat „chyba 1224“ a „Codex“. Docstring: jde o zámek souboru.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_build_widget_g6_nevim_je_stop_2026_10_29.py`

Soubor má 105 řádků (SHA-256 obsahu v LF `3706c9d6e9f82c93574e857c1bbc92bb8dd9a237e167421b031f19a10684270e`). Přidal ho commit `23c6a581f` (29. 10. 2026). Hlídá bránu `G6` skriptu `garmin-widget/build-widget.ps1`: neznámá velikost pozadí (nečitelná hlavička `.prg` nebo chybějící sekce) zastaví sestavení stejně jako překročený limit, a to až po změření všech modelů. Textové testy čtou skript; test chování vyřízne oddíl brány a pustí ho v PowerShellu nad syntetickými soubory v dočasné složce. Konstanty modulu: cesty ke skriptu a `_STUB` (náhradní funkce výpisu pro PowerShell). Definic: 7, z toho 3 testy; testy celkem: 6 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí APK, serveru ani aplikací hodinek. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané skripty `garmin-widget/build-widget.ps1` a `garmin-cifernik/build-cifernik.ps1` jsou vývojářské nástroje, které se spouštějí z repozitáře na počítači; na HEAD `60cfb7572` je jejich text shodný s revizí `07a4f642c`, ze které je ostré sestavení widgetu 1.31.0 a ciferníku 0.3.0 nainstalované u majitele od 18. 11. 2026.

<a id="symbol-2d85b842e15c6df7"></a>
### `_text`

**ID:** `SYMBOL-2d85b842e15c6df7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_g6_nevim_je_stop_2026_10_29.py:27–30`

```python
def _text() -> str:
```

**Účel:** Přečte `build-widget.ps1`; chybějící soubor je chyba testu.

**Vstupy:** Bez parametrů; konstanta `_WIDGET`.

**Výstup:** Text skriptu.

**Postup:** Když soubor neexistuje, zavolá `pytest.fail`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící soubor test shodí.

**Volající a návaznosti:** `_g6` a test ASCII.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-f4f96324d10718e7"></a>
### `_g6`

**ID:** `SYMBOL-f4f96324d10718e7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_g6_nevim_je_stop_2026_10_29.py:33–36`

```python
def _g6() -> str:
```

**Účel:** Vyřízne ze skriptu widgetu oddíl brány `G6`.

**Vstupy:** Bez parametrů.

**Výstup:** Text od `$PrgBgLimit = 30500` po komentářovou čáru oddílu `EVIDENCE`.

**Postup:** Najde začátek a konec v textu `_text()`.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Chybějící značka vyhodí `ValueError`.

**Volající a návaznosti:** `test_g6_nevim_neni_jen_warn_2026_10_29` a `test_g6_chovani_2026_10_29`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-788be9185a0f5de5"></a>
### `test_g6_nevim_neni_jen_warn_2026_10_29`

**ID:** `SYMBOL-788be9185a0f5de5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_g6_nevim_je_stop_2026_10_29.py:39–46`

```python
def test_g6_nevim_neni_jen_warn_2026_10_29() -> None:
```

**Účel:** Hlídá, že brána `G6` při neznámé velikosti pozadí zastaví sestavení, ne jen varuje.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V oddílu `G6` bez řádků komentářů nesmí být `Warn (`; seznam `$PrgBgNevim` se musí plnit právě na dvou místech (sekce nenalezena a nečitelná hlavička) a při neprázdném seznamu musí následovat `Die`, až za posledním přidáním (komentář: nejdřív se změří všechny modely). Docstring uvádí příklad verze 1.23.0, jejíž pozadí přesáhlo limit a widget padal na nedostatek paměti.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1e3a4dd1d55f2b9e"></a>
### `test_ps1_je_ascii_2026_10_29`

**ID:** `SYMBOL-1e3a4dd1d55f2b9e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_g6_nevim_je_stop_2026_10_29.py:49–51`

```python
def test_ps1_je_ascii_2026_10_29() -> None:
```

**Účel:** Hlídá, že `build-widget.ps1` nemá znak mimo ASCII.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Seznam pozic znaků nad 127 musí být prázdný; zpráva selhání uvede prvních pět.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubor jako text; nic nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3b8ffc1578c718e0"></a>
### `_powershell`

**ID:** `SYMBOL-3b8ffc1578c718e0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_g6_nevim_je_stop_2026_10_29.py:54–55`

```python
def _powershell() -> str | None:
```

**Účel:** Najde PowerShell na stroji.

**Vstupy:** Bez parametrů.

**Výstup:** Cesta k `powershell` nebo `pwsh`, jinak `None`.

**Postup:** Použije `shutil.which`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dekorátor `skipif` a `test_g6_chovani_2026_10_29`.

**Čas a životní cyklus:** Synchronní; volá se už při sběru testů.

<a id="symbol-dd356d005a75f20e"></a>
### `_prg`

**ID:** `SYMBOL-dd356d005a75f20e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_g6_nevim_je_stop_2026_10_29.py:58–61`

```python
def _prg(data: int, kod: int) -> bytes:
```

**Účel:** Sestaví syntetickou hlavičku `.prg` se sekcí velikostí.

**Vstupy:** `data`: velikost dat; `kod`: velikost kódu.

**Výstup:** Bajty hlavičky.

**Postup:** Big-endian: značka sekce `0xD000D00D` a délka sekce, sekce tří 32bitových čísel (0, `data`, `kod`), osm nulových bajtů ukončení a 16 nulových bajtů.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o skutečný překlad; jen tvar, který čte brána.

**Volající a návaznosti:** Parametrizace `test_g6_chovani_2026_10_29`.

**Čas a životní cyklus:** Synchronní; volá se při sběru testů.

<a id="symbol-e22f9ad6c8cafa82"></a>
### `test_g6_chovani_2026_10_29`

**ID:** `SYMBOL-e22f9ad6c8cafa82` · **Druh:** funkce · **Zdroj:** `backend/tests/test_build_widget_g6_nevim_je_stop_2026_10_29.py:85–105`

```python
def test_g6_chovani_2026_10_29(soubory, projde, kus, tmp_path) -> None:
```

**Dekorátory:** `@pytest.mark.skipif(_powershell() is None, reason="PowerShell na stroji není — ověří se na PC")` · `@pytest.mark.parametrize(('soubory', 'projde', 'kus'), [4 případy], ids=['ok', 'sekce-chybi', 'prg-chybi', 'nad-limitem'])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá chování brány `G6` nad modelovými soubory `.prg`: projde jen při změřené velikosti pod limitem.

**Vstupy:** Parametrizace `soubory`, `projde`, `kus` (čtyři případy `ok`, `sekce-chybi`, `prg-chybi`, `nad-limitem`); fixture `tmp_path`. Dekorátor `skipif` test přeskočí, když na stroji není PowerShell.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do dočasné složky `bin` zapíše soubory `GlucoBiteWidget-<model>.prg` podle případu. Sestaví skript `t.ps1` v ASCII: náhrady funkcí `Die`, `Ok`, `Warn`, `Say` a `Head` (konstanta modulu `_STUB`; `Die` vypíše řádek a skončí kódem 1), proměnné složky a dvou modelů, oddíl `G6` ze skutečného skriptu a řádek „KONEC“. Spustí ho PowerShellem bez profilu s limitem 60 sekund. Kód 0 a „KONEC“ ve výstupu musí nastat právě u případu, který má projít, a výstup musí obsahovat očekávaný úryvek: velikost pozadí obou modelů pod limitem, „nevím“ u modelu bez sekce, nečitelná hlavička u chybějícího souboru, nebo překročený limit.

**Vedlejší účinky:** Zápis do dočasné složky; spuštění PowerShellu jako podprocesu.

**Chyby a meze:** Jediný test části, který spouští cizí program. Bez PowerShellu se přeskočí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
