# Testy backendu: pojistka bezpečnostních funkcí, otisky slabých tajemství a strážních testů a stín Modelu A

[Reference](../README.md) · [Pojistka bezpečnostních funkcí](../backend/kostry-a-dataset.md#SYMBOL-6ca6ed1c97d2ddfa) · [Otisky slabých tajemství](../backend/zivotni-cyklus.md#symbol-dfaba7b668cf1ed3) · [Pomocný modul otisků](../dohled/testy-bez-udaju-majitele-a-vykani.md) · [Pojistka stínu Modelu A](../backend/model-a.md#symbol-ad1b9ce4dfa3c886) · [Tik stínu](../backend/model-a.md#symbol-bcfcda688fdad86b) · [Stav Modelu A v dohledu](../dohled/server-modely.md#symbol-0fbd5db41e3606a2)

Pět testových modulů backendu z 26. 10. až 4. 11. 2026. Hlídají pojistku, že bezpečnostní funkce (alarmy, základní CGM a bezpečnost kalkulačky) nejdou zamknout, a smazání kostry oprávnění. Dál hlídají, že konfigurace a strážní testy nesou slabá tajemství a údaje majitele jen jako osolené otisky, a pojistku stínového běhu Modelu A: abstence modelu ho nevypne a zapnutý stín bez účtu se dohledu ohlásí. Testy alarmových funkcí a předpovědí stránka jen popisuje; hesla, otisky a vymyšlené hodnoty ze zdroje neuvádí.

Stránka popisuje 36 definic 5 modulů s 50 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Karty jsou definice modulu a metody tříd; vnořené funkce a anonymní funkce jsou součástí karty rodiče a konstanty modulů popisuje úvod oddílu souboru. Seznamy případů parametrizace jsou v dekorátorech zkrácené na počet. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_d11_safety_gates_2026_10_28.py`

Soubor má 60 řádků (SHA-256 obsahu v LF `4040be661bfcee95db33eb9da06293ef5ec3e0c1d61b3f45779ef5a417145a1c`). Přidal ho commit `0549c00df` (27. 10. 2026). Hlídá pojistku bezpečnostních funkcí po smazání kostry oprávnění `services/entitlements.py` (rozhodnutí majitele z 20. 10. 2026): seznam `SAFETY_NEVER_GATED` zůstává v neutrálním modulu `services/safety_gates.py`, bezpečnostní funkci nejde zamknout, komfortní funkce kontrolou projde a smazaný modul nikdo neimportuje. Testy se seznamem alarmových funkcí stránka podle DK11 jen popisuje. Databázi nepotřebuje. Konstanty modulu: `BACKEND` (kořen backendu) a `_OCEKAVANE` (osm jmen bezpečnostních funkcí). Soubor volá skript brány K2 `docker/run-k2-gate.sh`. Definic: 5, z toho 5 testů; testy celkem: 5 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-6a7b57f7786ed2e0"></a>
### `test_seznam_bezpecnostnich_funkci_beze_zmeny_2026_10_28`

**ID:** `SYMBOL-6a7b57f7786ed2e0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_d11_safety_gates_2026_10_28.py:25–27`

```python
def test_seznam_bezpecnostnich_funkci_beze_zmeny_2026_10_28():
```

**Účel:** Hlídá, že seznam bezpečnostních funkcí, které nikdy nesmějí být za zámkem, zůstal beze změny. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů; konstanta modulu `_OCEKAVANE` (osm jmen funkcí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `SAFETY_NEVER_GATED` z modulu `services/safety_gates.py` musí být `frozenset` a rovnat se `_OCEKAVANE`: alarmy nízké, vysoké a urgentně nízké glykémie, ztráty signálu a rychlé změny, varování Modelu C, základní CGM a bezpečnost bolusové kalkulačky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7f047652b920f2a7"></a>
### `test_bezpecnostni_funkci_nelze_zamknout_2026_10_28`

**ID:** `SYMBOL-7f047652b920f2a7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_d11_safety_gates_2026_10_28.py:30–34`

```python
def test_bezpecnostni_funkci_nelze_zamknout_2026_10_28():
```

**Účel:** Hlídá, že žádnou bezpečnostní funkci nejde zamknout. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každé jméno z `SAFETY_NEVER_GATED` vrátí `je_bezpecnostni` `True` a `over_ze_neni_bezpecnostni` vyvolá `AssertionError`. Docstring modulu: zachovává to, co dřív hlídal `tests/test_entitlements.py`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c1f9b17c251de997"></a>
### `test_komfortni_funkce_projde_2026_10_28`

**ID:** `SYMBOL-c1f9b17c251de997` · **Druh:** funkce · **Zdroj:** `backend/tests/test_d11_safety_gates_2026_10_28.py:37–39`

```python
def test_komfortni_funkce_projde_2026_10_28():
```

**Účel:** Hlídá, že komfortní funkce bezpečnostní není a kontrolou projde.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro jméno `advanced_report` vrátí `je_bezpecnostni` `False` a `over_ze_neni_bezpecnostni` vrátí totéž jméno.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2ad2fb2384e92742"></a>
### `test_kostra_entitlements_smazana_2026_10_28`

**ID:** `SYMBOL-2ad2fb2384e92742` · **Druh:** funkce · **Zdroj:** `backend/tests/test_d11_safety_gates_2026_10_28.py:42–43`

```python
def test_kostra_entitlements_smazana_2026_10_28():
```

**Účel:** Hlídá, že kostra oprávnění `services/entitlements.py` je z backendu smazaná.

**Vstupy:** Bez parametrů; konstanta `BACKEND` (kořen backendu).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor `services/entitlements.py` pod `BACKEND` nesmí existovat. Docstring: majitel 20. 10. 2026 rozhodl kostru smazat a pojistku přesunout do neutrálního `services/safety_gates.py`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1b7c430e3d6c02e3"></a>
### `test_nikdo_neimportuje_entitlements_2026_10_28`

**ID:** `SYMBOL-1b7c430e3d6c02e3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_d11_safety_gates_2026_10_28.py:46–60`

```python
def test_nikdo_neimportuje_entitlements_2026_10_28():
```

**Účel:** Hlídá, že žádný modul backendu neimportuje smazaný modul `services.entitlements`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Projde všechny soubory `.py` pod kořenem backendu kromě složek začínajících `.venv`, `__pycache__` a `node_modules`. Každý rozebere modulem `ast` (soubor se syntaktickou chybou nebo nečitelným kódováním přeskočí) a ověří, že žádný `from services.entitlements import …`, `from services import entitlements` ani `import services.entitlements` v něm není.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py`

Soubor má 118 řádků (SHA-256 obsahu v LF `e3e1ada63e9def5097162ff44fb9ec49c4be7b3559faaf10c9921af391e1d6d7`). Přidal ho commit `3c63b15df` (3. 11. 2026), později ho upravil commit `f1f3820c6` (4. 11. 2026). Hlídá, že konfigurace serveru nese slabá tajemství jen jako osolené otisky (rozhodnutí majitele z 3. 11. 2026) a server dál odmítá přesně tytéž slabé hodnoty. Hodnoty samy podle docstringu nejsou nikde v testu; stránka neuvádí ani otisky, ani vymyšlené silné a slabé hodnoty konfigurace ze zdroje. Databázi nepotřebuje. Konstanty modulu: `_CONFIG_PY` (cesta ke `config.py`), `_OCEKAVANE_OTISKY` (sedm otisků) a `_SILNE` (vymyšlené silné hodnoty konfigurace). Definic: 8, z toho 6 testů; testy celkem: 12 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-8c30b5d91f8d1b24"></a>
### `setup_schema`

**ID:** `SYMBOL-8c30b5d91f8d1b24` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py:55–57`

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

<a id="symbol-79fff538ce0af620"></a>
### `_retezce_v_hlavicce_configu`

**ID:** `SYMBOL-79fff538ce0af620` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py:60–71`

```python
def _retezce_v_hlavicce_configu() -> list[str]:
```

**Účel:** Vrátí řetězcové konstanty z hlavičky `config.py` před třídou `Settings`, kde dřív stál seznam slabých hodnot.

**Vstupy:** Bez parametrů; konstanta `_CONFIG_PY` (cesta ke `config.py`).

**Výstup:** Seznam řetězců o délce 1 až 64 znaků.

**Postup:** Rozebere `config.py` modulem `ast`, prochází uzly modulu až po definici třídy `Settings` a sbírá všechny řetězcové konstanty v této délce.

**Vedlejší účinky:** Čtení souboru.

**Chyby a meze:** Kód nespouští, jen rozebírá text.

**Volající a návaznosti:** `test_e_v_configu_neni_zadna_slaba_hodnota_doslovne_2026_11_03`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-109681d54ad6f40e"></a>
### `test_e_seznam_doslovnych_hodnot_zmizel_2026_11_03`

**ID:** `SYMBOL-109681d54ad6f40e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py:74–76`

```python
def test_e_seznam_doslovnych_hodnot_zmizel_2026_11_03():
```

**Účel:** Hlídá, že konfigurace už nemá seznam slabých tajemství doslovně, jen seznam jejich otisků.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Modul `config` nesmí mít atribut `_KNOWN_DEFAULT_SECRETS` a musí mít `_KNOWN_DEFAULT_SECRET_HASHES`. Docstring: majitel 3. 11. 2026 schválil ukládat jen osolené otisky a porovnávat podle otisku, chování serveru se nemění.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1861f00deec21427"></a>
### `test_e_v_configu_neni_zadna_slaba_hodnota_doslovne_2026_11_03`

**ID:** `SYMBOL-1861f00deec21427` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py:79–86`

```python
def test_e_v_configu_neni_zadna_slaba_hodnota_doslovne_2026_11_03():
```

**Účel:** Hlídá, že v hlavičce `config.py` není žádná slabá hodnota doslovně.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý řetězec z `_retezce_v_hlavicce_configu` znormalizuje `config._normalize_secret`, spočítá otisk `config._secret_fingerprint` a hledá ho v `_KNOWN_DEFAULT_SECRET_HASHES`. Seznam nálezů musí být prázdný; hláška selhání podle komentáře nese jen pořadí řetězce, ne hodnotu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-49e1e7016358a818"></a>
### `test_e_odmitana_mnozina_je_presne_ta_dnesni_2026_11_03`

**ID:** `SYMBOL-49e1e7016358a818` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py:89–91`

```python
def test_e_odmitana_mnozina_je_presne_ta_dnesni_2026_11_03():
```

**Účel:** Hlídá, že server odmítá přesně stejnou množinu slabých hodnot jako před 3. 11. 2026.

**Vstupy:** Bez parametrů; konstanta `_OCEKAVANE_OTISKY` (sedm otisků SHA-256, zde se neuvádějí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_KNOWN_DEFAULT_SECRET_HASHES` se musí rovnat `_OCEKAVANE_OTISKY` a každý otisk má 64 hexadecimálních znaků. Docstring: shodu staré a nové funkce na všech sedmi hodnotách a jejich variantách ověřili autoři při změně.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e88f03e54b721b98"></a>
### `test_e_obecne_slabe_hodnoty_dal_odmitnuty_2026_11_03`

**ID:** `SYMBOL-e88f03e54b721b98` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py:96–98`

```python
def test_e_obecne_slabe_hodnoty_dal_odmitnuty_2026_11_03(obecna):
```

**Dekorátory:** `@pytest.mark.parametrize('obecna', [7 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že obecná slabá slova (ne údaje majitele) server dál odmítá se stejnou normalizací jako dřív.

**Vstupy:** `obecna`: sedm obecných slov včetně variant s velkými písmeny, mezerami a podtržítkem (seznam v dekorátoru).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro každé slovo vrátí `config._weak_secret_reason` důvod, že jde o známou testovací výchozí hodnotu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e0485f6967157b9f"></a>
### `test_e_server_v_production_dal_odmitne_slabe_db_heslo_2026_11_03`

**ID:** `SYMBOL-e0485f6967157b9f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py:101–105`

```python
def test_e_server_v_production_dal_odmitne_slabe_db_heslo_2026_11_03():
```

**Účel:** Hlídá, že konfigurace v prostředí `production` dál odmítne adresu databáze se slabým heslem.

**Vstupy:** Bez parametrů; konstanta modulu `_SILNE` (vymyšlené silné hodnoty konfigurace bez souboru `.env`; hodnoty se zde neuvádějí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vytvoření `Settings` s adresou databáze, jejíž heslo je slabé, vyvolá `ValidationError` se zmínkou `DATABASE_URL`. `Settings` se silnými hodnotami z `_SILNE` projde a má prostředí `production`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d95b9d3f5808e1b2"></a>
### `test_e_mechanismus_otisku_chyti_podvrzenou_hodnotu_2026_11_03`

**ID:** `SYMBOL-d95b9d3f5808e1b2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_otisky_slabych_tajemstvi_2026_11_03.py:108–118`

```python
def test_e_mechanismus_otisku_chyti_podvrzenou_hodnotu_2026_11_03(monkeypatch):
```

**Účel:** Ověřuje mechanismus otisků na vymyšlené hodnotě: bez otisku v seznamu projde, s ním ne.

**Vstupy:** `monkeypatch`; vymyšlené heslo ze zdroje (zde se neuvádí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vymyšlená hodnota nejdřív `_weak_secret_reason` projde (`None`). Test spočítá její otisk a přes `monkeypatch` ho přidá do `_KNOWN_DEFAULT_SECRET_HASHES`. Potom ji `_weak_secret_reason` označí jako známou výchozí hodnotu a `Settings` s adresou databáze s tímto heslem vyvolá `ValidationError` se zmínkou `DATABASE_URL`.

**Vedlejší účinky:** Dočasně rozšíří množinu otisků v modulu `config` (po testu ji `monkeypatch` vrátí).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py`

Soubor má 113 řádků (SHA-256 obsahu v LF `447bb6c9819ba445f7e873e097df1d6545b14bbbf47daf524c7a0b92501633de`). Přidal ho commit `3c63b15df` (3. 11. 2026), později ho upravil commit `6bb34d150` (4. 11. 2026). Hlídá, že strážní testy, které mají zabránit návratu údajů majitele do kódu, samy žádné údaje nenesou, jen osolené otisky z pomocného modulu `tests/_otisky_majitele.py` (kopie v Pythonu pro backend a dohled a v Dartu pro mobil). Ve veřejném klonu bez soli se ověří opak (sůl chybí) a mechanismus s vymyšlenou solí. Konstanty modulu: `REPO`, `STRAZNI` (osm strážních testů), `POMOCNICI` (tři kopie pomocného modulu), `NOVE_TESTY` (šest testů z 3. 11. 2026), `VSECHNY_OTISKY` a `VEREJNY_KLON`. Definic: 6, z toho 5 testů; testy celkem: 21 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`. Kontrolované soubory dohledu a mobilu jsou testy a pomocné moduly repozitáře, ne součást vydání.

<a id="symbol-051d8d3e245d8c44"></a>
### `test_a_repo_masteru_ma_platnou_sul_2026_11_03`

**ID:** `SYMBOL-051d8d3e245d8c44` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py:53–61`

```python
def test_a_repo_masteru_ma_platnou_sul_2026_11_03():
```

**Účel:** Hlídá, že v soukromém repozitáři pojistka otisků opravdu běží, a ve veřejném klonu, že sůl otisků chybí.

**Vstupy:** Bez parametrů; konstanta `VEREJNY_KLON` (bez značky soukromého repozitáře a bez nástroje exportu `tools/export/export.py`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve veřejném klonu: soubor soli nesmí existovat a pomocný modul `_otisky_majitele` hlásí režim `verejne`. Jinak: značka soukromého repozitáře existuje, režim je `master` a otisk kontrolního řetězce se rovná konstantě `KONTROLA` pomocného modulu. Docstring: tichý veřejný režim v soukromém repozitáři je chyba.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-20472883d49ac329"></a>
### `test_a_strazni_testy_nenesou_udaje_majitele_2026_11_03`

**ID:** `SYMBOL-20472883d49ac329` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py:65–69`

```python
def test_a_strazni_testy_nenesou_udaje_majitele_2026_11_03(rel):
```

**Dekorátory:** `@pytest.mark.parametrize('rel', [17 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že strážní testy, pomocné moduly otisků a nové testy skupiny z 3. 11. 2026 neobsahují žádný údaj majitele.

**Vstupy:** `rel`: cesta souboru z konstant `STRAZNI` (osm strážních testů backendu, dohledu a mobilu), `POMOCNICI` (tři kopie pomocného modulu) a `NOVE_TESTY` (šest testů), celkem 17 případů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Soubor musí existovat; funkce `najdi` pomocného modulu v jeho textu nesmí najít žádný otisk z `VSECHNY_OTISKY` (všechny otisky pomocného modulu). Hláška selhání nese jen popis druhu údaje.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubory jako text. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0322d9a8d24b8f1e"></a>
### `test_a_mechanismus_najde_podvrzenou_hodnotu_2026_11_03`

**ID:** `SYMBOL-0322d9a8d24b8f1e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py:72–85`

```python
def test_a_mechanismus_najde_podvrzenou_hodnotu_2026_11_03(monkeypatch):
```

**Účel:** Ověřuje mechanismus hledání otisků na vymyšleném údaji bez skutečné hodnoty.

**Vstupy:** `monkeypatch`; vymyšlený název serveru ze zdroje (zde se neuvádí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve veřejném klonu nahradí dvě anonymní funkce (`lambda`) sůl vymyšlenou testovací solí a režim hodnotou `master`. Otisk vymyšleného údaje má 64 znaků. Funkce `najdi` ho najde ve čtyřech textech (adresa s portem, e-mailová podoba velkými písmeny, cesta a samotný údaj) a v jiné adrese nenajde nic.

**Vedlejší účinky:** Ve veřejném klonu dočasně přepíše funkce soli a režimu pomocného modulu (`monkeypatch` je po testu vrátí).

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f0694d85382722db"></a>
### `test_a_kousky_mezi_oddelovaci_2026_11_03`

**ID:** `SYMBOL-f0694d85382722db` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py:88–92`

```python
def test_a_kousky_mezi_oddelovaci_2026_11_03():
```

**Účel:** Hlídá dělení textu na kousky mezi oddělovači, které pomocný modul porovnává s otisky.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Funkce `kousky` vrátí pro tečkami oddělený text jednotlivé části i jejich souvislé spojení, text s `@` a pomlčkou rozdělí stejně a převede na malá písmena, z cesty vezme i část mezi lomítky a nevytvoří kousek, který začíná uprostřed slova.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7c44715c8ae6f07d"></a>
### `_hex_konstanty`

**ID:** `SYMBOL-7c44715c8ae6f07d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py:95–96`

```python
def _hex_konstanty(text: str) -> dict[str, str]:
```

**Účel:** Vytáhne z textu Pythonu konstanty velkými písmeny s hodnotou 64 hexadecimálních znaků.

**Vstupy:** `text`: zdrojový text pomocného modulu.

**Výstup:** Slovník jméno konstanty → otisk.

**Postup:** Regulárním výrazem najde přiřazení `JMENO = "…"` s 64 znaky `0-9a-f` v uvozovkách nebo apostrofech.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_a_tri_kopie_pomocnika_sedi_2026_11_03`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-cb707e941ac7e949"></a>
### `test_a_tri_kopie_pomocnika_sedi_2026_11_03`

**ID:** `SYMBOL-cb707e941ac7e949` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f0_strazni_testy_otisky_2026_11_03.py:99–113`

```python
def test_a_tri_kopie_pomocnika_sedi_2026_11_03():
```

**Účel:** Hlídá, že tři kopie pomocného modulu otisků (backend, dohled a mobil) mají stejné otisky a stejný algoritmus.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Kopie pro dohled musí být bajtově shodná s backendovou. Z backendové kopie vytáhne `_hex_konstanty` dvanáct otisků; z kopie v Dartu vytáhne konstanty `const String`, jejich jména převede z velbloudího zápisu na velká písmena s podtržítky a každý otisk se musí shodovat. Dartová kopie musí počítat SHA-256 ze soli, nulového bajtu a hodnoty malými písmeny, mít stejné oddělovače a stejnou cestu souboru soli.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte soubory jako text. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_model_a_rollback_abstence_2026_10_26.py`

Soubor má 220 řádků (SHA-256 obsahu v LF `0c449fb7ac2618eb53abad7512a48cf226744cadde4e81f988edaa13badf9e68`). Přidal ho commit `285a061a8` (26. 10. 2026). Hlídá provozní pojistku stínového běhu Modelu A po úpravě z 26. 10. 2026: vlastní abstence modelu kvůli příliš širokému intervalu předpovědi se v pojistce nepočítá jako selhání, skutečná selhání ano, nová pojistka zastaví stín při víc než polovině abstencí a zmrazená metrika M4 zůstává beze změny. Docstring cituje situaci z 25. 10. 2026, kdy pojistka stín zastavila kvůli čtyřem abstencím. Testy předpovědí glykémie stránka podle DK11 jen popisuje; syntetické hodnoty ze zdroje neuvádí. Databázi nepotřebuje. Konstanty modulu: `UTC` a `TOO_WIDE` (důvod abstence). Definic: 14, z toho 5 testů; testy celkem: 9 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-968215f0c50a02d5"></a>
### `setup_schema`

**ID:** `SYMBOL-968215f0c50a02d5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:47–49`

```python
def setup_schema():
```

**Dekorátory:** `@pytest.fixture(scope="session")`

**Účel:** Přepíše session fixturu `setup_schema` společného conftestu prázdnou fixturou, protože testy jsou čisté a databázi nepotřebují.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture(scope="session")`.

**Výstup:** Generátor, který nic nevrací.

**Postup:** Jen `yield`; schéma testovací databáze se nezakládá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Pytest místo fixtury conftestu pro testy tohoto modulu.

**Čas a životní cyklus:** Jednou za běh pytestu (rozsah session).

<a id="symbol-bd0a6a27e52a0229"></a>
### `_ZachytLogu`

**ID:** `SYMBOL-bd0a6a27e52a0229` · **Druh:** třída · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:52–62`

```python
class _ZachytLogu:
```

**Účel:** Náhrada loggeru služby stínu Modelu A, která zachytí volání `error` s klíči structlogu.

**Vstupy:** Bez parametrů konstruktoru.

**Výstup:** Instance s polem `errors`.

**Postup:** Metoda `error` ukládá událost a klíče; ostatní úrovně logu přes `__getattr__` nic nezapisují.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Fixtura `log` (nahradí jí logger modulu `model_shadow_service`).

**Čas a životní cyklus:** Jedna instance na test.

<a id="symbol-1de1ccd06c8d7300"></a>
### `_ZachytLogu.__init__`

**ID:** `SYMBOL-1de1ccd06c8d7300` · **Druh:** metoda · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:55–56`

```python
def __init__(self):
```

**Účel:** Založí prázdný seznam zachycených chyb.

**Vstupy:** `self`.

**Výstup:** Nic.

**Postup:** Nastaví `self.errors` na prázdný seznam dvojic (událost, klíče).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstruktor `_ZachytLogu`.

**Čas a životní cyklus:** Při vytvoření náhrady.

<a id="symbol-935dac30ba0dbe0e"></a>
### `_ZachytLogu.error`

**ID:** `SYMBOL-935dac30ba0dbe0e` · **Druh:** metoda · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:58–59`

```python
def error(self, event, **kwargs):
```

**Účel:** Zachytí volání `logger.error` pojistky.

**Vstupy:** `event`: jméno události; `**kwargs`: klíče structlogu.

**Výstup:** Nic.

**Postup:** Připojí dvojici (událost, klíče) do `self.errors`.

**Vedlejší účinky:** Rozšíří `self.errors`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba stínu Modelu A při spuštění pojistky; čtou ji `_triggers` a testy.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ec7754825d67fc39"></a>
### `_ZachytLogu.__getattr__`

**ID:** `SYMBOL-ec7754825d67fc39` · **Druh:** metoda · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:61–62`

```python
def __getattr__(self, name):  # info/warning… nic nezapisují
```

**Účel:** Pro ostatní úrovně logu (`info`, `warning` …) vrátí funkci, která nic nedělá.

**Vstupy:** `name`: jméno atributu.

**Výstup:** Anonymní funkce (`lambda`), která přijme libovolné argumenty a vrátí `None`.

**Postup:** Vrátí anonymní funkci bez účinku; volá se jen pro atributy, které instance nemá.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Služba stínu při jiných voláních loggeru.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-ff89243bae06327e"></a>
### `log`

**ID:** `SYMBOL-ff89243bae06327e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:66–71`

```python
def log(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixtura: nahradí logger služby stínu zachytávačem a vynuluje běhový stav stínu před testem i po něm.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture`.

**Výstup:** Generátor, který předá instanci `_ZachytLogu`.

**Postup:** Vytvoří `_ZachytLogu`, nastaví ho jako `model_shadow_service.logger`, zavolá `reset_shadow_runtime_state()`, předá zachytávač testu a po něm stav znovu vynuluje.

**Vedlejší účinky:** Mění logger a stav okna pojistky v paměti procesu; po testu se vrátí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy s parametrem `log`.

**Čas a životní cyklus:** Rozsah jednoho testu.

<a id="symbol-fd78de95c79dc5ca"></a>
### `_ok`

**ID:** `SYMBOL-fd78de95c79dc5ca` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:74–78`

```python
def _ok(latency_ms: float = 5.0) -> ModelInferResult:
```

**Účel:** Vytvoří úspěšný výsledek inference modelu.

**Vstupy:** `latency_ms`: latence (výchozí 5 ms).

**Výstup:** `ModelInferResult` se stavem `ok` a důvodem `model_prediction`.

**Postup:** Sestaví výsledek s vymyšlenou předpovědí, intervalem, jménem modelu `test-model` a verzí kontraktu `cgm-contract-v2`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy pojistky.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-196e33f4fee981c9"></a>
### `_unavailable`

**ID:** `SYMBOL-196e33f4fee981c9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:81–85`

```python
def _unavailable(reason: str, latency_ms: float = 5.0) -> ModelInferResult:
```

**Účel:** Vytvoří výsledek inference ve stavu `unavailable` s daným důvodem.

**Vstupy:** `reason`: důvod; `latency_ms`: latence (výchozí 5 ms).

**Výstup:** `ModelInferResult` bez předpovědi a intervalu.

**Postup:** Sestaví výsledek se stavem `unavailable`, důvodem `reason`, prázdnými hodnotami a týmž modelem a kontraktem jako `_ok`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy pojistky.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-4808c890b0557118"></a>
### `_triggers`

**ID:** `SYMBOL-4808c890b0557118` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:88–91`

```python
def _triggers(log: _ZachytLogu) -> list[str]:
```

**Účel:** Vrátí spouštěče pojistky z jediné zachycené události zastavení stínu.

**Vstupy:** `log`: zachytávač `_ZachytLogu`.

**Výstup:** Seznam spouštěčů (rozdělený text klíče `triggers`).

**Postup:** Vybere události `model_shadow.rollback_triggered`; musí být právě jedna. Její klíč `triggers` rozdělí podle čárky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Více nebo žádná událost test shodí.

**Volající a návaznosti:** Testy, které čekají zastavení stínu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-de15cf2d2507a250"></a>
### `test_too_wide_4_z_30_bez_rollbacku_2026_10_26`

**ID:** `SYMBOL-de15cf2d2507a250` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:94–107`

```python
def test_too_wide_4_z_30_bez_rollbacku_2026_10_26(log):
```

**Účel:** Hlídá, že čtyři abstence modelu kvůli příliš širokému intervalu ve 30 pokusech stín nezastaví. DK11: jen popis, bez hodnocení.

**Vstupy:** `log` (fixtura).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Do pojistky `_record_rollback_sample` pošle 30 vzorků, z toho čtyři proložené abstence `prediction_interval_too_wide` (jako situace 25. 10. 2026), ostatní úspěšné. Okno má 30 vzorků, stín není zastavený a žádná chyba se nezalogovala. Dalších deset úspěšných vzorků na tom nic nezmění. Docstring: abstence modelu je záměrná, ne porucha, a nepočítá se jen v provozní pojistce.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-884a53e8870604a0"></a>
### `test_skutecne_selhani_dal_rollback_2026_10_26`

**ID:** `SYMBOL-884a53e8870604a0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:120–130`

```python
def test_skutecne_selhani_dal_rollback_2026_10_26(log, reason):
```

**Dekorátory:** `@pytest.mark.parametrize('reason', [5 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že skutečná selhání modelu se do pojistky počítají dál a stín zastaví. DK11: jen popis, bez hodnocení.

**Vstupy:** `log`; `reason`: pět důvodů selhání (časový limit, chyba, nečitelný a nekonečný výstup, překřížený interval).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Důvod není mezi vlastními abstencemi modelu a je způsobilým pokusem. Po 28 úspěšných a dvou selhaných vzorcích je stín zastavený a jediný spouštěč je `availability`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a9851ede923cfb1c"></a>
### `test_too_wide_nad_mezi_rollback_2026_10_26`

**ID:** `SYMBOL-a9851ede923cfb1c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:133–145`

```python
def test_too_wide_nad_mezi_rollback_2026_10_26(log):
```

**Účel:** Hlídá novou pojistku „abstencí je příliš mnoho“: nad polovinou abstencí se stín zastaví. DK11: jen popis, bez hodnocení.

**Vstupy:** `log`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Mez `ROLLBACK_MAX_MODEL_ABSTAIN_PCT` je 50 %. Ze 30 vzorků je 16 abstencí `prediction_interval_too_wide` a 14 úspěšných. Stín je zastavený spouštěčem `model_abstain_rate`; zalogovaný počet abstencí je 16, dostupnost je prázdná (neabstenčních vzorků je méně než `ROLLBACK_MIN_SAMPLES`) a okno se rovná `ROLLBACK_MIN_SAMPLES`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-889383de934f6b02"></a>
### `test_too_wide_zustava_ve_zmrazenem_jmenovateli_2026_10_26`

**ID:** `SYMBOL-889383de934f6b02` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:148–199`

```python
def test_too_wide_zustava_ve_zmrazenem_jmenovateli_2026_10_26():
```

**Účel:** Hlídá, že zmrazená definice metriky M4 se nezměnila: abstence kvůli širokému intervalu zůstává způsobilým pokusem. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Množina vlastních abstencí modelu obsahuje jen `prediction_interval_too_wide`, nepřekrývá se s kontraktovými abstencemi a pokus je způsobilý. Test sestaví 30 řádků `ShadowEvaluationRow` po pěti minutách od 25. 10. 2026 se čtyřmi abstencemi (vymyšlené hodnoty) a vyhodnotí je `evaluate_shadow_rows` s 20 replikami bootstrapu. V části `operations` je 30 způsobilých pokusů, 26 dostupných, žádná kontraktová abstence a dostupnost odpovídá podílu 26 ze 30.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-2a2f129e459ad823"></a>
### `test_abstence_se_pocita_do_p95_latence_2026_10_26`

**ID:** `SYMBOL-2a2f129e459ad823` · **Druh:** funkce · **Zdroj:** `backend/tests/test_model_a_rollback_abstence_2026_10_26.py:202–220`

```python
def test_abstence_se_pocita_do_p95_latence_2026_10_26(log):
```

**Účel:** Hlídá, že abstence modelu se nepočítá do dostupnosti, ale počítá se do latence p95. DK11: jen popis, bez hodnocení.

**Vstupy:** `log`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Po 30 rychlých úspěšných vzorcích stín běží. Dvě pomalé abstence (1000 ms) ho zastaví jen spouštěčem `p95_latency`; zalogovaná latence p95 je 1000 ms, dostupnost 100 %, počet abstencí dva a okno 32 vzorků.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_r3_5_shadow_misconfigured_2026_11_03.py`

Soubor má 43 řádků (SHA-256 obsahu v LF `39abcd79caa13d4f9bd86abfce9cb40eb3f5a528efed9d8a2d4e415f98d61485`). Přidal ho commit `c297cf509` (3. 11. 2026). Hlídá stav stínu Modelu A pro dohled: zapnutý stín bez nastaveného účtu (`MODEL_SHADOW_USER_ID`) hlásí `misconfigured` s důvodem a tik úlohy loguje varování, vypnutý stín zůstává `dormant`. Dva testy potřebují session testovací databáze společného conftestu. Modul nemá konstanty. Definic: 3, z toho 3 testy; testy celkem: 3 případy.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-bdf0dc91a218dcf4"></a>
### `test_r3_5_zapnuty_bez_uctu_je_misconfigured_2026_11_03`

**ID:** `SYMBOL-bdf0dc91a218dcf4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_5_shadow_misconfigured_2026_11_03.py:15–22`

```python
async def test_r3_5_zapnuty_bez_uctu_je_misconfigured_2026_11_03(db, monkeypatch):
```

**Účel:** Hlídá, že zapnutý stín Modelu A bez nastaveného účtu hlásí dohledu stav `misconfigured`, ne `dormant`. DK11: jen popis, bez hodnocení.

**Vstupy:** `db` (session testovací databáze), `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `model_shadow_enabled` na `True` a `model_shadow_user_id` na `None`. Funkce `get_model_a_status` služby dohledu vrátí v datech `runtime_state` `misconfigured` a důvod `shadow_user_not_configured`. Docstring: dřív backend hlásil `dormant` (spí, v pořádku) a dohled nedal poplach.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Potřebuje databázi společného conftestu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-91f9abc493ca80ca"></a>
### `test_r3_5_vypnuty_zustava_dormant_2026_11_03`

**ID:** `SYMBOL-91f9abc493ca80ca` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_5_shadow_misconfigured_2026_11_03.py:25–31`

```python
async def test_r3_5_vypnuty_zustava_dormant_2026_11_03(db, monkeypatch):
```

**Účel:** Hlídá, že vypnutý stín bez účtu zůstává ve stavu `dormant`.

**Vstupy:** `db`, `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `model_shadow_enabled` na `False` a účet na `None`; `get_model_a_status` vrátí `runtime_state` `dormant`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Potřebuje databázi společného conftestu. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-bfdd3de671e99c71"></a>
### `test_r3_5_tik_bez_uctu_hlasi_warning_2026_11_03`

**ID:** `SYMBOL-bfdd3de671e99c71` · **Druh:** funkce · **Zdroj:** `backend/tests/test_r3_5_shadow_misconfigured_2026_11_03.py:34–43`

```python
def test_r3_5_tik_bez_uctu_hlasi_warning_2026_11_03(monkeypatch):
```

**Účel:** Hlídá, že tik synchronizace stínu bez účtu zaloguje přeskočení na úrovni `warning`.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapne stín bez účtu a vynuluje příznak `_hlaseno_bez_uctu` úlohy `tasks/model_shadow_sync`. V zachytávání logů `structlog.testing.capture_logs` spustí `asyncio.run(_run_once())`, které vrátí 0. Mezi záznamy je právě jedna událost `model_shadow.skipped` s úrovní `warning`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
