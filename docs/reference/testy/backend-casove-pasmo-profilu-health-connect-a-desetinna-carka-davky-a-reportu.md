# Testy backendu: časové pásmo profilu, Health Connect a desetinná čárka v textech dávky a reportu

[Reference](../README.md) · [Pásmo uživatele](../backend/health-connect-ingest-cas.md#SYMBOL-7f2ba91e0c618b5d) · [Úsek dne ISF](../backend/isf.md#symbol-3ec284ae3f32b276) · [TDD](../backend/isf.md#symbol-b22ca0e313435996) · [Denní přehled wearables](../backend/priorita-wearables.md#symbol-a1455eee9b79df67) · [Protokol jídla](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) · [Arbitráž zdrojů CGM](../backend/statistiky-cgm-api.md#symbol-43629f40f885a235) · [Jméno v reportu](../backend/report-jadro-zaklad.md#symbol-33b55bdd7b504fcb) · [Dny Health Connect](../backend/registr-wearables.md#symbol-4f91510ed5fb4697) · [Příjem Health Connect](../backend/health-connect-ingest-cas.md#SYMBOL-54518f00831d5266) · [Desetinná čárka](../backend/jazyk-reportu.md#symbol-339d972b3862e474) · [Společné stropy dávky](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02)

Čtyři testové moduly backendu z 31. 10. a 3. 11. 2026 hlídají časové pásmo z profilu pacienta (hranice dne, úsek dne pro ISF, průměr TDD, historie jídla, Statistiky a denní přehled wearables kolem změny času), jméno pacienta v reportu, den Health Connect bez hodnot a desetinnou čárku v českých textech karty dávky, korekce a reportu. Testy dávek, ISF, TDD a glykémie stránka jen popisuje; syntetické dávky, hodnoty, jména a e-maily ze zdroje neuvádí.

Stránka popisuje 62 definic 4 modulů s 52 případy testů. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. Karty jsou definice modulu a metody tříd; vnořené funkce a anonymní funkce jsou součástí karty rodiče a konstanty modulů popisuje úvod oddílu souboru. Seznamy případů parametrizace jsou v dekorátorech zkrácené na počet. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py`

Soubor má 238 řádků (SHA-256 obsahu v LF `86d5f84517da9c82ce5fdf1bd34c5c76f8099a2e8c08683c180c8fe18f34027e`). Přidal ho commit `7542ac8a3` (31. 10. 2026). Hlídá časové pásmo z profilu pacienta (31. 10. 2026): jediný zdroj pásma je sloupec `user_profiles.timezone` přes `resolve_user_timezone`, výchozí pásmo konfigurace je Praha, hranice dne a úsek dne pro ISF se řídí pásmem profilu i kolem změny času a denní přehled wearables skládá okno ve stejném pásmu jako řádky. Docstring: výpočet dávky se tu nemění; test jen pozoruje, který úsek ISF se pro okamžik vybere. Testy úseku ISF stránka podle DK11 jen popisuje. Čtyři testy mají značku `db`. Konstanty modulu: `BACKEND_ROOT`, `PRAHA` a `NEW_YORK`. Definic: 20, z toho 14 testů; testy celkem: 24 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-8d62bd5fdfe36ea4"></a>
### `_utc`

**ID:** `SYMBOL-8d62bd5fdfe36ea4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:40–41`

```python
def _utc(y, m, d, hh, mm=0) -> datetime:
```

**Účel:** Zkratka pro okamžik v UTC.

**Vstupy:** `y`, `m`, `d`, `hh`, `mm` (výchozí 0).

**Výstup:** `datetime` s pásmem UTC.

**Postup:** Sestaví `datetime(y, m, d, hh, mm, tzinfo=timezone.utc)`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy a parametrizace modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-0d6c0694e282b2a0"></a>
### `_ZmrazenyCas`

**ID:** `SYMBOL-0d6c0694e282b2a0` · **Druh:** třída · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:44–51`

```python
class _ZmrazenyCas(datetime):
```

**Účel:** Podtřída `datetime` se zmrazeným „teď“ jen pro modul `utils.time_utils`.

**Vstupy:** Bez parametrů; atribut třídy `okamzik` (výchozí 25. 10. 2026 v noci UTC).

**Výstup:** Třída.

**Postup:** Přepisuje jen třídní metodu `now`; fixtura `zmrazit` ji dosadí do `utils.time_utils` místo `datetime`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Fixtura `zmrazit`.

**Čas a životní cyklus:** Atribut `okamzik` mění fixtura před testem.

<a id="symbol-3960ff5ceb3efbcc"></a>
### `_ZmrazenyCas.now`

**ID:** `SYMBOL-3960ff5ceb3efbcc` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:50–51`

```python
def now(cls, tz=None):  # noqa: D102
```

**Dekorátory:** `@classmethod`

**Účel:** Vrátí zmrazený okamžik, případně převedený do zadaného pásma.

**Vstupy:** `tz`: pásmo nebo `None`.

**Výstup:** `datetime`.

**Postup:** S pásmem vrátí `okamzik.astimezone(tz)`, bez něj `okamzik`. Dekorátor `@classmethod`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Funkce `utils.time_utils` po dosazení třídy fixturou.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-dba2438837599ea0"></a>
### `zmrazit`

**ID:** `SYMBOL-dba2438837599ea0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:55–59`

```python
def zmrazit(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixtura: vrátí funkci, která zmrazí „teď“ v modulu `utils.time_utils`.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture`.

**Výstup:** Vnořená funkce `_nastav(okamzik)`.

**Postup:** Vnořená funkce `_nastav` nastaví `_ZmrazenyCas.okamzik` a přes `monkeypatch` dosadí `_ZmrazenyCas` jako `datetime` modulu `utils.time_utils`.

**Vedlejší účinky:** Po zavolání mění `datetime` v modulu `utils.time_utils`; `monkeypatch` ho po testu vrátí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_dnes_v_new_yorku_kdyz_v_praze_uz_je_zitra_2026_10_31` a `test_dnes_v_praze_v_noci_zmeny_casu_2026_10_31`.

**Čas a životní cyklus:** Rozsah jednoho testu.

<a id="symbol-accd0c3794f61ae7"></a>
### `test_vychozi_pasmo_konfigurace_je_praha_2026_10_31`

**ID:** `SYMBOL-accd0c3794f61ae7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:66–71`

```python
def test_vychozi_pasmo_konfigurace_je_praha_2026_10_31():
```

**Účel:** Hlídá, že výchozí časové pásmo konfigurace serveru je `Europe/Prague`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Výchozí hodnota pole `tz` v `Settings.model_fields` je `Europe/Prague`. Docstring: bez toho by nová instance nebo server bez `TZ` mohly tiše počítat dny v jiném pásmu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-6bbe39d9ebea7270"></a>
### `test_profil_bez_platneho_pasma_pocita_v_praze_2026_10_31`

**ID:** `SYMBOL-6bbe39d9ebea7270` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:75–77`

```python
def test_profil_bez_platneho_pasma_pocita_v_praze_2026_10_31(hodnota):
```

**Dekorátory:** `@pytest.mark.parametrize('hodnota', [5 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá, že prázdné nebo neplatné pásmo profilu se nahradí Prahou bez výjimky.

**Vstupy:** `hodnota`: `None`, prázdný řetězec, mezery, neexistující pásmo a `Europe/Prague` (pět případů).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `safe_zoneinfo(hodnota, default=PRAHA)` vrátí vždy pásmo Prahy.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0502ca546118ea2c"></a>
### `test_jediny_zdroj_pravdy_resolve_user_timezone_cte_profil_2026_10_31`

**ID:** `SYMBOL-0502ca546118ea2c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:80–85`

```python
def test_jediny_zdroj_pravdy_resolve_user_timezone_cte_profil_2026_10_31():
```

**Účel:** Hlídá, že pásmo uživatele má jediný zdroj: sloupec `timezone` profilu přes `resolve_user_timezone`.

**Vstupy:** Bez parametrů; konstanta `BACKEND_ROOT`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `utils/time_utils.py` obsahuje výběr `select(UserProfile.timezone)` a výchozí hodnotu `default=safe_zoneinfo(settings.tz)`. Docstring: brání vzniku druhého mechanismu pásma.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ba64e929d6881194"></a>
### `test_jana_v_new_yorku_v_7_rano_dostane_ranni_usek_2026_10_31`

**ID:** `SYMBOL-ba64e929d6881194` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:92–98`

```python
def test_jana_v_new_yorku_v_7_rano_dostane_ranni_usek_2026_10_31():
```

**Účel:** Hlídá, že úsek dne pro ISF se vybírá v pásmu profilu: snídaně v 7:00 v New Yorku je ranní úsek. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů (modelová pacientka v New Yorku).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `isf_service.blok_dne` vrátí pro 7:00 newyorského času s pásmem New Yorku `rano` a s pásmem Prahy (tam je odpoledne) `odpoledne`. Docstring: výběr podle pásma existuje od dřívějších úprav, test jen hlídá, že platí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-fdba38558c218725"></a>
### `test_usek_dne_kolem_zmeny_casu_podle_mistnich_hodin_2026_10_31`

**ID:** `SYMBOL-fdba38558c218725` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:117–122`

```python
def test_usek_dne_kolem_zmeny_casu_podle_mistnich_hodin_2026_10_31(popis, okamzik_utc, pasmo, cekany_blok):
```

**Dekorátory:** `@pytest.mark.parametrize(('popis', 'okamzik_utc', 'pasmo', 'cekany_blok'), [7 případů])` (hodnoty případů shrnuje pole Vstupy)

**Účel:** Hlídá výběr úseku dne podle místních hodin kolem změny času v Praze a v New Yorku. DK11: jen popis, bez hodnocení.

**Vstupy:** `popis`, `okamzik_utc`, `pasmo`, `cekany_blok`: sedm případů kolem změn času 25. 10. 2026 a 28. 3. 2027 v Praze a 1. 11. 2026 a 14. 3. 2027 v New Yorku.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `isf_service.blok_dne(okamzik_utc, pasmo)` vrátí očekávaný úsek (`noc` nebo `rano`). Docstring: s pevným posunem by se kolem změny času hodinu vybíral špatný úsek ISF.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-ec9923d2f955a4a6"></a>
### `test_dnes_v_new_yorku_kdyz_v_praze_uz_je_zitra_2026_10_31`

**ID:** `SYMBOL-ec9923d2f955a4a6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:129–134`

```python
def test_dnes_v_new_yorku_kdyz_v_praze_uz_je_zitra_2026_10_31(zmrazit):
```

**Účel:** Hlídá „dnes“ v pásmu profilu: v Praze už je další den, v New Yorku ještě ne.

**Vstupy:** `zmrazit` (fixtura).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zmrazí čas na 25. 10. 2026 v noci UTC. `today_prague()` bez pásma vrátí 25. 10. 2026, s pásmem New Yorku 24. 10. 2026.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0723a1d34ceb9acb"></a>
### `test_den_zmeny_casu_v_new_yorku_ma_25_hodin_2026_10_31`

**ID:** `SYMBOL-0723a1d34ceb9acb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:137–143`

```python
def test_den_zmeny_casu_v_new_yorku_ma_25_hodin_2026_10_31():
```

**Účel:** Hlídá, že den konce letního času v New Yorku má 25 hodin.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `prague_date_range_to_utc` pro 1. 11. 2026 s pásmem New Yorku vrátí začátek a konec v UTC a jejich rozdíl je 25 hodin bez jedné sekundy.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a9eeff1de12848a8"></a>
### `test_den_skoku_casu_v_praze_ma_23_hodin_beze_zmeny_2026_10_31`

**ID:** `SYMBOL-a9eeff1de12848a8` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:146–150`

```python
def test_den_skoku_casu_v_praze_ma_23_hodin_beze_zmeny_2026_10_31():
```

**Účel:** Hlídá, že den přechodu na letní čas v Praze má bez zadaného pásma 23 hodin jako dřív.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `prague_date_range_to_utc` pro 28. 3. 2027 bez pásma vrátí začátek 27. 3. 2027 ve 23:00 UTC a konec 28. 3. 2027 ve 21:59:59 UTC.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-4e2378bdd47a8944"></a>
### `test_dnes_v_praze_v_noci_zmeny_casu_2026_10_31`

**ID:** `SYMBOL-4e2378bdd47a8944` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:153–158`

```python
def test_dnes_v_praze_v_noci_zmeny_casu_2026_10_31(zmrazit):
```

**Účel:** Hlídá „dnes“ v Praze v noci změny času, kdy se hodina opakuje.

**Vstupy:** `zmrazit` (fixtura).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zmrazí čas na druhé opakování půl třetí v noci 25. 10. 2026 v Praze. `today_prague()` bez pásma i s pásmem Prahy vrátí 25. 10. 2026.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-61255aa9f06018e1"></a>
### `test_wearables_prehled_zdroju_bez_natvrdo_prahy_2026_10_31`

**ID:** `SYMBOL-61255aa9f06018e1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:165–171`

```python
def test_wearables_prehled_zdroju_bez_natvrdo_prahy_2026_10_31():
```

**Účel:** Hlídá, že okno přehledu zdrojů v `/wearables/daily` se skládá ze stejného pásma jako řádky tabulky.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `routers/wearables.py` nesmí obsahovat pražské pásmo napevno (ani jako `_Zi(…)`, ani jako `tz_name=…`) a musí obsahovat přiřazení `_tz = _user_tz`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-497d562323708e81"></a>
### `_profil`

**ID:** `SYMBOL-497d562323708e81` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:174–178`

```python
async def _profil(db, uid: int, pasmo):
```

**Účel:** Založí profil uživatele s daným pásmem.

**Vstupy:** `db`: session; `uid`: ID uživatele; `pasmo`: jméno pásma nebo `None`.

**Výstup:** Nic.

**Postup:** Přidá `UserProfile(user_id=uid, timezone=pasmo)` a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy se značkou `db`.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-c1ed417cd6d6f2b7"></a>
### `_okno_prehledu`

**ID:** `SYMBOL-c1ed417cd6d6f2b7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:181–193`

```python
async def _okno_prehledu(client, auth_headers, monkeypatch):
```

**Účel:** Zavolá `GET /api/v1/wearables/daily?days=3` a zachytí okno, se kterým router volá přehled zdrojů.

**Vstupy:** `client`, `auth_headers`, `monkeypatch`.

**Výstup:** Slovník `od`, `do`, `tz` z volání přehledu.

**Postup:** Vnořená asynchronní funkce `_zaznam` nahradí `build_report_overview` služby zdrojů wearables, uloží začátek, konec a jméno pásma a vrátí prázdný slovník. Odpověď endpointu musí mít stav 200.

**Vedlejší účinky:** Volá testovací aplikaci.

**Chyby a meze:** Jiný stav než 200 test shodí.

**Volající a návaznosti:** Dva testy okna přehledu.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-8aa78a432821ea1e"></a>
### `test_wearables_okno_prehledu_podle_new_yorku_2026_10_31`

**ID:** `SYMBOL-8aa78a432821ea1e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:197–208`

```python
async def test_wearables_okno_prehledu_podle_new_yorku_2026_10_31(db, client, test_user, auth_headers, monkeypatch):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že okno přehledu zdrojů u pacienta v New Yorku začíná newyorskou půlnocí.

**Vstupy:** `db`, `client`, `test_user`, `auth_headers`, `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Založí profil s pásmem New Yorku. Zachycené okno má pásmo `America/New_York`, začíná v 0:00 newyorského času a končí dnem po dnešku v New Yorku. Docstring: dřív začínalo pražskou půlnocí, i když řádky tabulky byly podle dnů pacienta.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-f281f7de60e73887"></a>
### `test_wearables_okno_prehledu_bez_pasma_beze_zmeny_praha_2026_10_31`

**ID:** `SYMBOL-f281f7de60e73887` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:212–220`

```python
async def test_wearables_okno_prehledu_bez_pasma_beze_zmeny_praha_2026_10_31(db, client, test_user, auth_headers, monkeypatch):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že u profilu bez pásma okno začíná pražskou půlnocí jako dřív.

**Vstupy:** `db`, `client`, `test_user`, `auth_headers`, `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Založí profil bez pásma; okno má pásmo `Europe/Prague` a začíná v 0:00 pražského času.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-94695731d0006485"></a>
### `test_resolve_user_timezone_new_york_a_bez_profilu_2026_10_31`

**ID:** `SYMBOL-94695731d0006485` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:224–228`

```python
async def test_resolve_user_timezone_new_york_a_bez_profilu_2026_10_31(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá `resolve_user_timezone`: bez profilu Praha, s profilem New Yorku New York.

**Vstupy:** `db`, `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Bez profilu vrátí pásmo Prahy; po založení profilu s pásmem New Yorku vrátí New York.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-bc84aa90d7a896c9"></a>
### `test_blok_dne_pacienta_podle_profilu_kolem_zmeny_casu_2026_10_31`

**ID:** `SYMBOL-bc84aa90d7a896c9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run4_tz_pasmo_profilu_2026_10_31.py:232–238`

```python
async def test_blok_dne_pacienta_podle_profilu_kolem_zmeny_casu_2026_10_31(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že server vybírá úsek ISF pacienta podle pásma profilu. DK11: jen popis, bez hodnocení.

**Vstupy:** `db`, `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro 1. 11. 2026 v 11:00 UTC vrátí `isf_service.blok_dne_pacienta` bez profilu `odpoledne` (v Praze poledne) a po založení profilu s pásmem New Yorku `rano` (tam je šest ráno).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

## Soubor `backend/tests/test_run5_nal_tz_backend_2026_10_31.py`

Soubor má 425 řádků (SHA-256 obsahu v LF `431fd18d523b89323d4cc6fe4b7cf7ab69c44b8331740e91ffc31b489e011206`). Přidal ho commit `b8523e44d` (31. 10. 2026), později ho upravily commity `246f4a2d7` (31. 10. 2026) a `f1f3820c6` (4. 11. 2026). Hlídá backendové opravy z 31. 10. 2026, které majitel schválil: průměr TDD po dnech v pásmu pacienta, záložní pásmo úseku ISF z konfigurace, denní dobu v historii jídla z místního času, pásmo arbitráže zdrojů CGM ve Statistikách, jméno pacienta v reportu z profilu, desetinnou čárku v českých textech korekce a karty dávky a den Health Connect bez hodnot, který není dnem s daty. Docstring: změna vstupu dávky je schválená jen pro dny průměru TDD a záložní pásmo ISF. Testy TDD, ISF, korekce a dávky stránka podle DK11 jen popisuje; syntetické dávky, hodnoty glykémie, jména a e-maily ze zdroje neuvádí. Testy se značkou `db` potřebují PostgreSQL. Konstanty modulu: `BACKEND_ROOT`, `PRAHA` a `NEW_YORK`. Definic: 34, z toho 20 testů; testy celkem: 20 případů.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-52e0c93c8131eab6"></a>
### `_utc`

**ID:** `SYMBOL-52e0c93c8131eab6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:41–42`

```python
def _utc(y, m, d, hh, mm=0) -> datetime:
```

**Účel:** Zkratka pro okamžik v UTC.

**Vstupy:** `y`, `m`, `d`, `hh`, `mm` (výchozí 0).

**Výstup:** `datetime` s pásmem UTC.

**Postup:** Sestaví `datetime` s `timezone.utc`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-39779fa81d6e8c87"></a>
### `_ny`

**ID:** `SYMBOL-39779fa81d6e8c87` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:45–46`

```python
def _ny(y, m, d, hh, mm=0) -> datetime:
```

**Účel:** Zkratka pro místní okamžik v New Yorku.

**Vstupy:** `y`, `m`, `d`, `hh`, `mm` (výchozí 0).

**Výstup:** `datetime` s pásmem `America/New_York`.

**Postup:** Sestaví `datetime` s pásmem `NEW_YORK`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_den_jany` a test historie jídla.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-6da8e555f278ec1e"></a>
### `_ZmrazenyCas`

**ID:** `SYMBOL-6da8e555f278ec1e` · **Druh:** třída · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:49–56`

```python
class _ZmrazenyCas(datetime):
```

**Účel:** Podtřída `datetime` se zmrazeným „teď“ jen pro modul bolusové kalkulačky.

**Vstupy:** Bez parametrů; atribut třídy `okamzik` (výchozí 3. 11. 2026 v poledne UTC).

**Výstup:** Třída.

**Postup:** Přepisuje jen třídní metodu `now`; fixtura `zmrazit` ji dosadí do `services.bolus_calculator_service`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Fixtura `zmrazit`.

**Čas a životní cyklus:** Atribut `okamzik` mění fixtura.

<a id="symbol-08b59b6f6378818c"></a>
### `_ZmrazenyCas.now`

**ID:** `SYMBOL-08b59b6f6378818c` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:55–56`

```python
def now(cls, tz=None):  # noqa: D102
```

**Dekorátory:** `@classmethod`

**Účel:** Vrátí zmrazený okamžik, případně převedený do zadaného pásma.

**Vstupy:** `tz`: pásmo nebo `None`.

**Výstup:** `datetime`.

**Postup:** S pásmem vrátí `okamzik.astimezone(tz)`, bez něj `okamzik`. Dekorátor `@classmethod`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Kód kalkulačky po dosazení třídy fixturou.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-8664de28171bc61e"></a>
### `zmrazit`

**ID:** `SYMBOL-8664de28171bc61e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:60–64`

```python
def zmrazit(monkeypatch):
```

**Dekorátory:** `@pytest.fixture`

**Účel:** Fixtura: vrátí funkci, která zmrazí „teď“ v modulu bolusové kalkulačky.

**Vstupy:** `monkeypatch`. Dekorátor `@pytest.fixture`.

**Výstup:** Vnořená funkce `_nastav(okamzik)`.

**Postup:** Vnořená funkce `_nastav` nastaví `_ZmrazenyCas.okamzik` a dosadí třídu jako `datetime` modulu `services.bolus_calculator_service`.

**Vedlejší účinky:** Mění `datetime` v modulu kalkulačky; `monkeypatch` ho po testu vrátí.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_tdd_new_york_kolem_konce_letniho_casu_zmrazeny_cas_2026_10_31`.

**Čas a životní cyklus:** Rozsah jednoho testu.

<a id="symbol-f16b6e7ef63686a4"></a>
### `_profil`

**ID:** `SYMBOL-f16b6e7ef63686a4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:67–71`

```python
async def _profil(db, uid: int, pasmo, **kw):
```

**Účel:** Založí profil uživatele s daným pásmem a případně dalšími poli.

**Vstupy:** `db`, `uid`, `pasmo`, `**kw`.

**Výstup:** Nic.

**Postup:** Přidá `UserProfile(user_id=uid, timezone=pasmo, **kw)` a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy se značkou `db`.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-456a007bfacdcf5c"></a>
### `_davka`

**ID:** `SYMBOL-456a007bfacdcf5c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:74–85`

```python
async def _davka(db, uid, ts, jednotek, typ="rapid"):
```

**Účel:** Zapíše do testovací databáze jednu dávku inzulinu.

**Vstupy:** `db`, `uid`, `ts` (okamžik), `jednotek`, `typ` (výchozí `rapid`).

**Výstup:** Uložený záznam `InsulinDose`.

**Postup:** Sestaví dávku s ručním zdrojem, náhodným klíčem idempotence a jménem inzulinu podle typu (dlouhodobý nebo rychlý), okamžik převede na UTC a zavolá `flush`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_den_jany`.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-32b9ef22c66f76a9"></a>
### `_den_jany`

**ID:** `SYMBOL-32b9ef22c66f76a9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:88–91`

```python
async def _den_jany(db, uid, y, m, d):
```

**Účel:** Zapíše modelový den pacientky v New Yorku: ranní rychlou dávku a večerní bazál v místním čase.

**Vstupy:** `db`, `uid`, `y`, `m`, `d`.

**Výstup:** Nic.

**Postup:** Dvakrát zavolá `_davka`: v 7:00 a ve 20:00 newyorského času (druhá dávka typu `long`). Syntetické množství jednotek ze zdroje se zde neuvádí.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy TDD.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-aaa8b53548164156"></a>
### `test_tdd_zona_z_davek_bez_vyrazu_je_vychozi_praha_2026_10_31`

**ID:** `SYMBOL-aaa8b53548164156` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:98–108`

```python
def test_tdd_zona_z_davek_bez_vyrazu_je_vychozi_praha_2026_10_31():
```

**Účel:** Hlídá výběr pásma pacienta z načtených dávek pro průměr TDD. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů; náhradní objekty `SimpleNamespace`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_zona_pacienta_z_davek` vrátí Prahu pro náhradní dávku bez atributu pásma (jako v golden testech) i pro prázdný seznam, New York pro dávku s `tz_pacienta` New Yorku a Prahu pro neplatné pásmo. Docstring: golden testy tak počítají jako dřív.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-09923e76a637aef5"></a>
### `test_tdd_jana_v_new_yorku_dva_dny_ne_tri_2026_10_31`

**ID:** `SYMBOL-09923e76a637aef5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:112–121`

```python
async def test_tdd_jana_v_new_yorku_dva_dny_ne_tri_2026_10_31(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že průměr TDD dělí dávky do dnů v pásmu pacienta: dva modelové dny v New Yorku jsou dva dny, ne tři. DK11: jen popis, bez hodnocení.

**Vstupy:** `db`, `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Založí profil s pásmem New Yorku a dva modelové dny `_den_jany` před pěti a čtyřmi dny. `_get_tdd_stats` vrátí počet dnů 2 a průměr odpovídající součtu jednoho modelového dne. Docstring: podle pražských dnů by večerní bazál padl do dalšího dne a vyšly by tři dny s nižším průměrem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-8f0337a595ffa219"></a>
### `test_tdd_prazsky_pacient_beze_zmeny_2026_10_31`

**ID:** `SYMBOL-8f0337a595ffa219` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:125–142`

```python
async def test_tdd_prazsky_pacient_beze_zmeny_2026_10_31(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že u pražského pacienta nebo bez profilu se průměr TDD počítá přesně jako dřív. DK11: jen popis, bez hodnocení.

**Vstupy:** `db`, `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zapíše dva modelové dny bez profilu, načte dávky a spočítá očekávaný výsledek dřívějším způsobem (`daily_tdd_local` bez pásma, tedy Praha, a `avg_tdd_from_daily`): vyjdou tři pražské dny. `_get_tdd_stats` bez profilu i s profilem `Europe/Prague` vrátí totéž.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-f553d0a6f1d06e4c"></a>
### `test_tdd_new_york_kolem_konce_letniho_casu_zmrazeny_cas_2026_10_31`

**ID:** `SYMBOL-f553d0a6f1d06e4c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:146–157`

```python
async def test_tdd_new_york_kolem_konce_letniho_casu_zmrazeny_cas_2026_10_31(db, test_user, zmrazit):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá dny TDD v New Yorku kolem konce letního času se zmrazeným „teď“. DK11: jen popis, bez hodnocení.

**Vstupy:** `db`, `test_user`, `zmrazit`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zmrazí „teď“ kalkulačky na 3. 11. 2026 v poledne UTC, založí profil New Yorku a modelové dny 31. 10., 1. 11. a 2. 11. 2026. `_get_tdd_stats` vrátí tři dny. Docstring: podle pražských dnů by vyšly čtyři.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-6f65f99696b8afdf"></a>
### `test_tdd_davky_uz_nactene_v_session_maji_pasmo_2026_10_31`

**ID:** `SYMBOL-6f65f99696b8afdf` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:161–173`

```python
async def test_tdd_davky_uz_nactene_v_session_maji_pasmo_2026_10_31(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že dávky, které session už načetla dřív, dostanou pásmo pacienta také. DK11: jen popis, bez hodnocení.

**Vstupy:** `db`, `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Založí profil New Yorku a jeden modelový den, dávky předem načte do session (jako výpočet IOB). `_get_tdd_stats` vrátí jeden den. Docstring: díky `populate_existing` se výpočet tiše nevrátí k Praze.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-eb2f9a07d5d49a35"></a>
### `_FakeDbSavepoint`

**ID:** `SYMBOL-eb2f9a07d5d49a35` · **Druh:** třída · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:180–188`

```python
class _FakeDbSavepoint:
```

**Účel:** Náhradní session, která umí jen vnořenou transakci jako asynchronní kontextový manažer.

**Vstupy:** Bez parametrů.

**Výstup:** Instance.

**Postup:** Metoda `begin_nested` vrací sebe; `__aenter__` vrací sebe a `__aexit__` nic nepotlačí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `_blok_pri_chybe_profilu`.

**Čas a životní cyklus:** Jedna instance na volání.

<a id="symbol-00548facd615c32b"></a>
### `_FakeDbSavepoint.begin_nested`

**ID:** `SYMBOL-00548facd615c32b` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:181–182`

```python
def begin_nested(self):
```

**Účel:** Vrátí sebe jako vnořenou transakci.

**Vstupy:** `self`.

**Výstup:** Tatáž instance.

**Postup:** Jen `return self`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Načtení ISF v kalkulačce.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-3b59367df44d624c"></a>
### `_FakeDbSavepoint.__aenter__`

**ID:** `SYMBOL-3b59367df44d624c` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:184–185`

```python
async def __aenter__(self):
```

**Účel:** Vstup do asynchronního kontextu vnořené transakce.

**Vstupy:** `self`.

**Výstup:** Tatáž instance.

**Postup:** Jen `return self`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Příkaz `async with` v kalkulačce.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-10d8a41a678e052f"></a>
### `_FakeDbSavepoint.__aexit__`

**ID:** `SYMBOL-10d8a41a678e052f` · **Druh:** metoda · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:187–188`

```python
async def __aexit__(self, *a):
```

**Účel:** Výstup z asynchronního kontextu bez potlačení výjimky.

**Vstupy:** `self`, `*a`.

**Výstup:** `False`.

**Postup:** Vrátí `False`, takže výjimka uvnitř bloku pokračuje dál.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Příkaz `async with` v kalkulačce.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-f71f70120294dd34"></a>
### `_blok_pri_chybe_profilu`

**ID:** `SYMBOL-f71f70120294dd34` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:191–204`

```python
async def _blok_pri_chybe_profilu(monkeypatch, okamzik):
```

**Účel:** Zjistí, jaký úsek ISF kalkulačka vybere, když čtení pásma profilu selže.

**Vstupy:** `monkeypatch`, `okamzik`.

**Výstup:** Jméno úseku dne.

**Postup:** Vnořená funkce `_boom` nahradí `isf_service.blok_dne_pacienta` a vyvolá `RuntimeError`; vnořená funkce `_odhad` nahradí `odhad_isf` a vrátí `None`. Pak zavolá `_nacti_vypocteny_isf` kalkulačky s `_FakeDbSavepoint` a vrátí první část výsledku.

**Vedlejší účinky:** Dočasně nahradí dvě funkce služby ISF.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dva testy záložního pásma.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-5c9b82b53f5c5bcf"></a>
### `test_isf_zalozni_pasmo_je_settings_tz_2026_10_31`

**ID:** `SYMBOL-5c9b82b53f5c5bcf` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:207–212`

```python
async def test_isf_zalozni_pasmo_je_settings_tz_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že při chybě čtení profilu se úsek ISF vybírá v pásmu konfigurace `settings.tz`. DK11: jen popis, bez hodnocení.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `settings.tz` na New York; pro 31. 10. 2026 v 11:00 UTC vrátí `_blok_pri_chybe_profilu` `rano`. Docstring: dřív se vybíral napevno v Praze.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-7c1720664109e8eb"></a>
### `test_isf_zalozni_pasmo_vychozi_praha_beze_zmeny_2026_10_31`

**ID:** `SYMBOL-7c1720664109e8eb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:215–219`

```python
async def test_isf_zalozni_pasmo_vychozi_praha_beze_zmeny_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že s výchozím pásmem Prahy zůstává záložní úsek stejný jako dřív. DK11: jen popis, bez hodnocení.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví `settings.tz` na `Europe/Prague`; pro týž okamžik vrátí `_blok_pri_chybe_profilu` `odpoledne`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test (backend má v `pytest.ini` volbu `asyncio_mode = auto`, dekorátor není potřeba).

<a id="symbol-7416ccd451e83b39"></a>
### `test_isf_zalozni_pasmo_bez_natvrdo_prahy_2026_10_31`

**ID:** `SYMBOL-7416ccd451e83b39` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:222–225`

```python
def test_isf_zalozni_pasmo_bez_natvrdo_prahy_2026_10_31():
```

**Účel:** Hlídá, že kalkulačka nemá pražské pásmo napevno. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `services/bolus_calculator_service.py` nesmí obsahovat `ZoneInfo("Europe/Prague")`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0dc1e3b4ccd8a8f5"></a>
### `_protokol_jidla`

**ID:** `SYMBOL-0dc1e3b4ccd8a8f5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:232–249`

```python
async def _protokol_jidla(db, uid, meal, ts):
```

**Účel:** Zapíše jídlo a sestaví k němu protokol, jak ho staví server.

**Vstupy:** `db`, `uid`, `meal` (jídlo katalogu), `ts` (okamžik jídla).

**Výstup:** Nejnovější `MealProtocol` jídla načtený znovu z databáze.

**Postup:** Uloží `MealEvent` (jedna porce, zdroj `mobile`, náhodný klíč idempotence), zavolá `build_protocol` služby protokolů jídel a protokol načte s `populate_existing`.

**Vedlejší účinky:** Zápis do testovací databáze.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Dva testy historie jídla.

**Čas a životní cyklus:** Asynchronní.

<a id="symbol-2956e60f445fdd9f"></a>
### `test_historie_jidla_vecere_v_new_yorku_2026_10_31`

**ID:** `SYMBOL-2956e60f445fdd9f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:253–258`

```python
async def test_historie_jidla_vecere_v_new_yorku_2026_10_31(db, test_user, test_meal):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že denní doba a druh dne v historii jídla se určují z místního času pacienta.

**Vstupy:** `db`, `test_user`, `test_meal`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Založí profil New Yorku a jídlo v pátek 30. 10. 2026 ve 20:30 newyorského času. Protokol má denní dobu `evening` a druh dne `workday`. Docstring: podle UTC by vyšla noc a víkend.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-fcb2e5a47c8c8fde"></a>
### `test_historie_jidla_obed_v_praze_2026_10_31`

**ID:** `SYMBOL-fcb2e5a47c8c8fde` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:262–266`

```python
async def test_historie_jidla_obed_v_praze_2026_10_31(db, test_user, test_meal):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá denní dobu oběda u pacienta bez profilu (Praha).

**Vstupy:** `db`, `test_user`, `test_meal`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Jídlo 28. 10. 2026 v 11:30 UTC (v Praze půl jedné odpoledne) má v protokolu denní dobu `afternoon`. Docstring: podle UTC by vyšlo dopoledne.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-6edab4bb83462f7f"></a>
### `test_arbitraz_zdroju_prebira_pasmo_2026_10_31`

**ID:** `SYMBOL-6edab4bb83462f7f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:273–288`

```python
def test_arbitraz_zdroju_prebira_pasmo_2026_10_31(monkeypatch):
```

**Účel:** Hlídá, že výběr jednoho zdroje CGM ve Statistikách předává pásmo do arbitráže zdrojů.

**Vstupy:** `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořená funkce `_spy` nahradí `_resolve_cgm_sources` modulu exportu reportu a zaznamená pásmo. Dvě náhradní hodnoty ze dvou senzorů projdou `_jeden_zdroj_v_kazdem_okamziku` s pásmem New Yorku a bez pásma; zaznamenaná pásma jsou New York a Praha.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1f52f552f780cc6a"></a>
### `test_statistiky_arbitraz_v_pasmu_pacienta_2026_10_31`

**ID:** `SYMBOL-1f52f552f780cc6a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:292–315`

```python
async def test_statistiky_arbitraz_v_pasmu_pacienta_2026_10_31(db, test_user, monkeypatch):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že Statistiky s daty ze dvou senzorů předají arbitráži pásmo pacienta. DK11: jen popis, bez hodnocení.

**Vstupy:** `db`, `test_user`, `monkeypatch`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vnořená funkce `_spy` zaznamená pásmo arbitráže. Test založí profil New Yorku a dvě syntetické hodnoty glykémie ze dvou zdrojů (hodnoty se zde neuvádějí), zavolá `_cgm_radky_pro_statistiky` za poslední den a zaznamenané pásmo je jen New York. Docstring: dřív dostala arbitráž napevno Prahu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-e5d0cf72a19e75c3"></a>
### `test_jmeno_reportu_z_profilu_s_diakritikou_2026_10_31`

**ID:** `SYMBOL-e5d0cf72a19e75c3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:322–328`

```python
def test_jmeno_reportu_z_profilu_s_diakritikou_2026_10_31():
```

**Účel:** Hlídá, že jméno pacienta v reportu se bere z profilu včetně diakritiky, ne z e-mailu.

**Vstupy:** Bez parametrů; vymyšlená jména a e-maily ze zdroje (zde se neuvádějí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `_jmeno_pacienta_reportu` z modulu exportu reportu vrátí z profilu jméno a příjmení bez okrajových mezer; s profilem jen se jménem vrátí jen jméno.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0ce0fc22b92780c6"></a>
### `test_jmeno_reportu_bez_jmena_dosavadni_chovani_2026_10_31`

**ID:** `SYMBOL-0ce0fc22b92780c6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:331–337`

```python
def test_jmeno_reportu_bez_jmena_dosavadni_chovani_2026_10_31():
```

**Účel:** Hlídá dosavadní chování bez jména v profilu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Profil s prázdným jménem i chybějící profil: jméno se odvodí z části e-mailu před zavináčem (slova s velkým počátečním písmenem). Bez profilu i e-mailu vrátí `Pacient`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-c5229a7867d4d2b7"></a>
### `test_jmeno_reportu_se_v_html_escapuje_2026_10_31`

**ID:** `SYMBOL-c5229a7867d4d2b7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:340–346`

```python
def test_jmeno_reportu_se_v_html_escapuje_2026_10_31():
```

**Účel:** Hlídá, že jméno pacienta jde do HTML reportu jen escapované.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Zdroj `routers/report_html.py` nesmí vkládat `data.patient_name` přímo a musí ho třikrát vkládat přes `_esc`. Zdroj `routers/export_report.py` nesmí jméno odvozovat přímo z e-mailu přihlášeného uživatele. Docstring: jméno teď píše člověk.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Čte zdrojový soubor jako text; kód nespouští. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-363541594421d151"></a>
### `test_korekce_pod_cilem_desetinna_carka_2026_10_31`

**ID:** `SYMBOL-363541594421d151` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:353–361`

```python
def test_korekce_pod_cilem_desetinna_carka_2026_10_31():
```

**Účel:** Hlídá desetinnou čárku v českých textech korekce a karty dávky. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český překladač vrátí text `korekce.nula.pod_cilem` s čísly s čárkou a bez tečky, text `korekce.nula.iob_pokryva` s IOB s čárkou a text `bolus.relative_cap` se stropem s čárkou. Syntetické hodnoty ze zdroje se zde neuvádějí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-54b6d9f5c22235a4"></a>
### `test_anglictina_a_cela_cisla_beze_zmeny_2026_10_31`

**ID:** `SYMBOL-54b6d9f5c22235a4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:364–371`

```python
def test_anglictina_a_cela_cisla_beze_zmeny_2026_10_31():
```

**Účel:** Hlídá, že angličtina zůstává s tečkou a že text předaný jako hotový řetězec se nemění. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Anglický text `korekce.nula.pod_cilem` má desetinnou tečku. Český text `korekce.nula.iob_pokryva` s celým číslem vypíše číslo s jedním desetinným místem a čárkou (šablona má formát `:.1f`). Čas předaný jako text v `korekce.upozorneni.N1` zůstane s tečkou, jak přišel.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7eacdfa94fb71124"></a>
### `test_hc_metriky_odpovidaji_schematu_2026_10_31`

**ID:** `SYMBOL-7eacdfa94fb71124` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:378–384`

```python
def test_hc_metriky_odpovidaji_schematu_2026_10_31():
```

**Účel:** Hlídá, že seznam denních metrik Health Connect odpovídá schématu příjmu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Množina `HC_DAILY_METRIKY` z modelu se rovná polím `HealthConnectDailyCreate` bez `date`, `data_sources` a `source`. Docstring: nová metrika ve schématu musí přibýt i do seznamu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bc7074b60c731b66"></a>
### `test_hc_prazdny_den_se_neulozi_2026_10_31`

**ID:** `SYMBOL-bc7074b60c731b66` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:388–402`

```python
async def test_hc_prazdny_den_se_neulozi_2026_10_31(db, client, test_user, auth_headers):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že den Health Connect bez jediné hodnoty se neuloží.

**Vstupy:** `db`, `client`, `test_user`, `auth_headers`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `POST /api/v1/health-connect/daily` jen s datem a prázdným seznamem zdrojů vrátí 200 se stavem `empty` a v tabulce `HealthConnectDaily` uživatele není žádný řádek. Totéž s nulovým počtem kroků vrátí `saved`: nula kroků je hodnota, ne chybějící údaj. Docstring: dřív telefon bez oprávnění uložil prázdný řádek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

<a id="symbol-566b201007c1fe78"></a>
### `test_hc_prazdny_radek_neni_den_s_daty_2026_10_31`

**ID:** `SYMBOL-566b201007c1fe78` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal_tz_backend_2026_10_31.py:406–425`

```python
async def test_hc_prazdny_radek_neni_den_s_daty_2026_10_31(db, test_user):
```

**Dekorátory:** `@pytest.mark.db`

**Účel:** Hlídá, že starý prázdný řádek Health Connect se nepočítá jako den s daty.

**Vstupy:** `db`, `test_user`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Uloží prázdný řádek před třemi dny. Funkce registru wearables `_days_health_connect` za posledních sedm dní vrátí 0 a `_volume_health_connect` prázdný slovník. Po přidání řádku s počtem kroků vrátí jeden den a objem jen pro ten den.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Asynchronní test se značkou `db` (potřebuje testovací PostgreSQL společného conftestu; bez ní se vynechá volbou `-m "not db"`).

## Soubor `backend/tests/test_n10_bolus_desetinna_carka_2026_10_31.py`

Soubor má 62 řádků (SHA-256 obsahu v LF `33d9622f6ef1d779276ec44df02b3187186d919a2ad8d93db9d9791c7af4d84d`). Přidal ho commit `246f4a2d7` (31. 10. 2026). Hlídá desetinnou čárku v českých textech karty dávky (`bolus.*`) stejně jako u korekce; podle docstringu ji projekt schválil 31. 10. 2026 a mění se jen zápis čísla v textu, dávka, stropy a strojové záznamy `limits` a `guardrails` ne. Angličtina zůstává s tečkou. Testy textů dávky a stropů stránka podle DK11 jen popisuje; syntetické hodnoty ze zdroje neuvádí. Databázi nepotřebuje. Modul nemá konstanty. Definic: 4, z toho 4 testy; testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-cf988793b26a8e9b"></a>
### `test_cs_text_karty_davky_ma_desetinnou_carku_2026_10_31`

**ID:** `SYMBOL-cf988793b26a8e9b` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n10_bolus_desetinna_carka_2026_10_31.py:18–28`

```python
def test_cs_text_karty_davky_ma_desetinnou_carku_2026_10_31():
```

**Účel:** Hlídá desetinnou čárku v českých textech karty dávky (`bolus.*`). DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů; syntetické hodnoty a popisky ze zdroje (zde se neuvádějí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český překladač vrátí s čárkou a bez tečky texty `bolus.relative_cap` (strop), `bolus.dose_limited.v1` (dávka omezená z původní na konečnou) a `bolus.portion_basis.v1` (násobek porce). Pevná čísla přímo v české šabloně mají čárku také: `bolus.hypo_block.v1` (práh CGM) a `bolus.falling_dose` (snížení dávky). Docstring: mění se jen zápis čísla v textu, ne dávka ani strojová čísla; schválil majitel 31. 10. 2026.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-1e478dc284eab9d0"></a>
### `test_en_text_karty_davky_zustava_s_teckou_2026_10_31`

**ID:** `SYMBOL-1e478dc284eab9d0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n10_bolus_desetinna_carka_2026_10_31.py:31–36`

```python
def test_en_text_karty_davky_zustava_s_teckou_2026_10_31():
```

**Účel:** Hlídá, že anglické texty karty dávky zůstávají s desetinnou tečkou. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Anglický překladač vrátí `bolus.relative_cap`, `bolus.hypo_block.v1` a `bolus.falling_dose` s tečkou a text stropu neobsahuje čárku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f69a615b320cd91e"></a>
### `test_cs_cela_cisla_a_text_beze_zmeny_2026_10_31`

**ID:** `SYMBOL-f69a615b320cd91e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n10_bolus_desetinna_carka_2026_10_31.py:39–44`

```python
def test_cs_cela_cisla_a_text_beze_zmeny_2026_10_31():
```

**Účel:** Hlídá, že celé číslo bez formátu a předem naformátovaný text zůstávají v češtině beze změny. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text `bolus.insufficient_history` vypíše celý počet výskytů beze změny, `bolus.na_pero.davka` vrátí předaný text dávky doslova a `bolus.eat_carbs_reason` vypíše celé gramy sacharidů beze změny.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-bc98f6428e24af4e"></a>
### `test_cisla_davky_stejna_v_cs_i_en_2026_10_31`

**ID:** `SYMBOL-bc98f6428e24af4e` · **Druh:** funkce · **Zdroj:** `backend/tests/test_n10_bolus_desetinna_carka_2026_10_31.py:47–62`

```python
def test_cisla_davky_stejna_v_cs_i_en_2026_10_31():
```

**Účel:** Hlídá, že strojová čísla dávky (dávka, `limits`, `guardrails`) se jazykem nemění. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů; syntetická dávka, strop, glykémie a IOB ze zdroje (zde se neuvádějí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Pro `cs` a `en` zavolá `_apply_shared_guardrails` kalkulačky se stejnými vstupy a se seznamy `guardrails`, `warnings` a `limits`. Výsledná dávka je v obou jazycích stejná a rovná se stropu, seznamy `guardrails` a `limits` jsou shodné. České varování má číslo s čárkou, anglické s tečkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

## Soubor `backend/tests/test_run5_nal4_report_carka_2026_11_03.py`

Soubor má 31 řádků (SHA-256 obsahu v LF `15b02a0328e5370a277c975dd38342297acd40d9fd7f73737a115799d3fdbda1`). Přidal ho commit `c297cf509` (3. 11. 2026). Hlídá desetinnou čárku v českých textech reportu (`report.*`) s formáty `:.1f` a `:.2f` z 3. 11. 2026: vzorec heatmapy, koeficient souvislosti a malé korekce. Angličtina zůstává s tečkou. Texty s glykémií a korekcemi stránka podle DK11 jen popisuje; syntetické hodnoty ze zdroje neuvádí. Modul nemá konstanty. Definic: 4, z toho 4 testy; testy celkem: 4 případy.

**Platnost:** Testový kód repozitáře; testy nejsou součástí žádného vydání a při nasazení se nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-8cf3578a23fc99ba"></a>
### `test_nal4_vzorec_heatmapy_cesky_carkou_2026_11_03`

**ID:** `SYMBOL-8cf3578a23fc99ba` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal4_report_carka_2026_11_03.py:11–14`

```python
def test_nal4_vzorec_heatmapy_cesky_carkou_2026_11_03():
```

**Účel:** Hlídá desetinnou čárku v českém textu vzorce heatmapy reportu. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů; syntetická průměrná glykémie a počty ze zdroje (zde se neuvádějí).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český text `report.hm_pattern.hypo_cluster` vypíše průměr s jedním desetinným místem s čárkou a bez tečky. Docstring: české texty reportu s formáty `:.1f` a `:.2f` dřív psaly tečku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f9e6ee2afb598af9"></a>
### `test_nal4_souvislost_r_cesky_carkou_2026_11_03`

**ID:** `SYMBOL-f9e6ee2afb598af9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal4_report_carka_2026_11_03.py:17–19`

```python
def test_nal4_souvislost_r_cesky_carkou_2026_11_03():
```

**Účel:** Hlídá desetinnou čárku u koeficientu souvislosti v českém textu reportu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český text `report.pattern.steps.text` vypíše koeficient se dvěma desetinnými místy s čárkou a bez tečky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-8453f10410645c61"></a>
### `test_nal4_male_korekce_cesky_carkou_2026_11_03`

**ID:** `SYMBOL-8453f10410645c61` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal4_report_carka_2026_11_03.py:22–26`

```python
def test_nal4_male_korekce_cesky_carkou_2026_11_03():
```

**Účel:** Hlídá desetinnou čárku v českém textu reportu o malých korekcích. DK11: jen popis, bez hodnocení.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český text `report.d8.male_korekce_text` vypíše průměrnou korekci zaokrouhlenou na jedno místo s čárkou (připouští obě možnosti zaokrouhlení) a bez tečky.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a81507705d4d3a99"></a>
### `test_nal4_anglicky_dal_teckou_2026_11_03`

**ID:** `SYMBOL-a81507705d4d3a99` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run5_nal4_report_carka_2026_11_03.py:29–31`

```python
def test_nal4_anglicky_dal_teckou_2026_11_03():
```

**Účel:** Hlídá, že anglický text reportu zůstává s tečkou.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Anglický text `report.pattern.steps.text` vypíše koeficient s desetinnou tečkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
