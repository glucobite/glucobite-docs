# Testy backendu: texty reportu, desetinná čárka, formát čísel, jazyk profilu a verze formátu darování

[Reference](../README.md) · [Formát čísel reportu](../backend/report-format-cisel.md#symbol-44488da716381e5f) · [Souvislosti v reportu](../backend/report-souvislosti.md) · [Jazyk reportu](../backend/jazyk-reportu.md#symbol-eb2daf908dd90a85)

Osm testových modulů backendu z 27. 10. až 5. 11. 2026 hlídá texty a formát čísel zprávy pro lékaře: desetinnou čárku v českém a tečku v anglickém reportu, nezlomitelnou mezeru v tisících, štítky, poznámky a nadpisy, jednotnou barvu odznaku a úpravy textů proti zlatým souborům. Dva moduly patří k textům ze serveru obecně: jazyk profilu „sk“ se ukládá jako čeština a verze formátu balíčku darování se po změně převodního faktoru zvýšila. Data reportů v testech jsou syntetická.

**Platnost:** Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; všechny testové soubory této stránky jsou v této revizi shodné s HEAD `60cfb7572`.

Stránka popisuje 55 definic: 36 testových funkcí (73 případů po rozepsání parametrizace), pomocné funkce a dvě fixtures. Vnořené a anonymní funkce jsou součástí karty rodiče. Zdroje byly přečteny celé na HEAD `60cfb7572` přes git bez importu a spuštění; hranice definic určil modul `ast` nad textem souboru, křížově ověřené odsazením. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`).

## Soubor `backend/tests/test_b1_slovenstina_na_cestinu_2026_11_05.py`

Soubor má 39 řádků (SHA-256 obsahu v LF `c12a260eef125965cc90b951f7657ffd88a4151815c543f247566c3aadc5cf9a`) a přidal ho commit `557e91709` (5. 11. 2026). Hlídá, že jazyk profilu „sk“ (slovenština, kterou server neumí) se uloží jako čeština, ne jako angličtina ani prázdná hodnota, a že výčet jazyků serveru zůstává `cs` a `en`. Modul nemá konstanty. Testů: 3, po rozepsání parametrizace 15 případů; definic na stránce: 3.

**Platnost:** Testový kód repozitáře od `557e91709` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-b1c32b3023f765a0"></a>
### `test_b1_profil_sk_se_ulozi_jako_cs_2026_11_05`

**ID:** `SYMBOL-b1c32b3023f765a0` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b1_slovenstina_na_cestinu_2026_11_05.py:24–25`

```python
def test_b1_profil_sk_se_ulozi_jako_cs_2026_11_05(vstup, ocekavam):
```

**Dekorátory:** `@pytest.mark.parametrize("vstup, ocekavam", […])`

**Účel:** Hlídá, že jazyk profilu „sk“ se uloží jako čeština a nepodporované hodnoty jako `None`.

**Vstupy:** `vstup`, `ocekavam`: 13 dvojic parametrizace – pět zápisů slovenštiny (malá a velká písmena, s oblastí přes podtržítko a pomlčku, s mezerami) → `cs`; `cs` a `cs_CZ` → `cs`; `en` a `en-GB` → `en`; `de`, prázdný řetězec, mezery a `None` → `None`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `ProfileUpdateRequest(locale=vstup).locale` musí být rovno očekávané hodnotě.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, 13 případů parametrizace.

<a id="symbol-e39044bc6428de68"></a>
### `test_b1_pomocnik_jazyka_profilu_2026_11_05`

**ID:** `SYMBOL-e39044bc6428de68` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b1_slovenstina_na_cestinu_2026_11_05.py:28–33`

```python
def test_b1_pomocnik_jazyka_profilu_2026_11_05():
```

**Účel:** Hlídá pomocnou funkci `jazyk_profilu` pro normalizaci jazyka profilu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `jazyk_profilu` musí vrátit `cs` pro `sk` i `cs`, `en` pro `en_US` a `None` pro `pl` a `None`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-30eb004e4e57eca4"></a>
### `test_b1_server_dal_umi_jen_cs_en_2026_11_05`

**ID:** `SYMBOL-30eb004e4e57eca4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b1_slovenstina_na_cestinu_2026_11_05.py:36–39`

```python
def test_b1_server_dal_umi_jen_cs_en_2026_11_05():
```

**Účel:** Hlídá, že server dál podporuje jen češtinu a angličtinu a slovenštinu převádí na češtinu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** `i18n.SUPPORTED_LOCALES` musí být přesně `{"cs", "en"}` a `normalize_locale("sk")` musí vrátit `cs`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py`

Soubor má 275 řádků (SHA-256 obsahu v LF `924961c766b8fd019852eb042cf27f58cac47f43f1e30a5ae8a0a40405db56c5`) a přidal ho commit `774dc9433` (5. 11. 2026). Hlídá poslední úpravy textů zprávy pro lékaře z 5. 11. 2026 (jedna věta o probrání s lékařem u stravovacího okna a u záchranných sacharidů, interval a síla korelace stravovacího okna, bez obecné věty o typu zátěže) proti zlatým souborům HTML vyrenderovaným před úpravou. Podle docstringu se čísla ani výpočty nemění; jediná nová čísla jsou meze 95% intervalu. Commit `953ed8ec6` (5. 11. 2026) přidal pevnou verzi v patičce, commit `8bb0fbf2c` (5. 11. 2026) přešel na nekomprimované zlaté soubory. Konstanty modulu: `GOLDEN` (složka zlatých souborů), `LOCALES`, `SCENARE` (čtyři scénáře), `_TED`, `_VERZE_GOLDEN`, `_CACHE`, `_SUP`, `ZMENY_TEXT`, `_NEJISTE`, `_SMER`, `_DNI` a `_SILA`. Modul běží bez databáze. Testů: 5, po rozepsání parametrizace 22 případů; definic na stránce: 15.

**Platnost:** Testový kód repozitáře od `774dc9433` (5. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-9497a2e020460809"></a>
### `_rescue`

**ID:** `SYMBOL-9497a2e020460809` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:51–59`

```python
def _rescue(adv: dict) -> None:
```

**Účel:** Doplní do modelu reportu data o účinnosti záchranných sacharidů. Úprava syntetického modelu dat reportu pro scénáře zlatých souborů.

**Vstupy:** `adv`: slovník `advanced` modelu.

**Výstup:** Bez návratové hodnoty; mění `adv`.

**Postup:** Nastaví `rescue_efficacy`: tři syntetické body (množství v kostkách, doba zotavení, nejnižší hodnota), počet 3, dostatek dat, jednotku `ks`, sklon a průsečík přímky a průměry dvou košů.

**Vedlejší účinky:** Změna předaného slovníku.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `SCENARE` a `_ma`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b935a45a8c12d191"></a>
### `_zatez`

**ID:** `SYMBOL-b935a45a8c12d191` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:62–74`

```python
def _zatez(adv: dict) -> None:
```

**Účel:** Doplní do modelu reportu data o glykémii při aktivitě podle typu zátěže. Úprava syntetického modelu dat reportu pro scénáře zlatých souborů.

**Vstupy:** `adv`: slovník `advanced` modelu.

**Výstup:** Bez návratové hodnoty; mění `adv`.

**Postup:** Nastaví `activity_glucose`: tři hodnotitelné aktivity, časová okna, práh a počty hypo v průběhu, po aktivitě a později (jedna pozdní noční) a rozpad `by_load` na aerobní (2) a anaerobní (1) zátěž.

**Vedlejší účinky:** Změna předaného slovníku.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `SCENARE` a `_ma`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-f513ea72c22046f7"></a>
### `_box_d86`

**ID:** `SYMBOL-f513ea72c22046f7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:77–78`

```python
def _box_d86(adv: dict) -> None:
```

**Účel:** Zapne v modelu reportu box o pozdním jídle a noční hyperglykémii. Úprava syntetického modelu dat reportu pro scénáře zlatých souborů.

**Vstupy:** `adv`: slovník `advanced` modelu.

**Výstup:** Bez návratové hodnoty; mění `adv`.

**Postup:** Do `eating_window` doplní počet dnů s pozdním jídlem a procento nocí s hyperglykémií po pozdním jídle.

**Vedlejší účinky:** Změna předaného slovníku.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `SCENARE` a `_ma`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b312f6057636b054"></a>
### `_ew_r`

**ID:** `SYMBOL-b312f6057636b054` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:81–84`

```python
def _ew_r(r: float, n: int = 14):
```

**Účel:** Vytvoří úpravu modelu, která nastaví korelaci času posledního jídla s noční glykémií.

**Vstupy:** `r`: koeficient korelace; `n`: počet dnů (výchozí 14).

**Výstup:** Vnořená funkce `_u(adv)`, která do `eating_window` zapíše `night_cgm_correlation_r` a `night_cgm_correlation_n`.

**Postup:** Vrací uzávěr nad `r` a `n`; vnořená funkce je součástí této karty.

**Vedlejší účinky:** Žádné (vrácená funkce mění předaný slovník).

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `SCENARE` (tři scénáře s korelací).

**Čas a životní cyklus:** Synchronní.

<a id="symbol-60402bb7d2d8f1be"></a>
### `render`

**ID:** `SYMBOL-60402bb7d2d8f1be` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:109–112`

```python
def render(scenar: str, locale: str) -> str:
```

**Účel:** Vrátí HTML reportu pro scénář a jazyk, každou kombinaci vyrenderuje jen jednou.

**Vstupy:** `scenar`: klíč `SCENARE`; `locale`: `cs` nebo `en`.

**Výstup:** Text HTML.

**Postup:** Výsledek `_render` si uloží do slovníku `_CACHE` modulu a při dalším volání ho vrátí.

**Vedlejší účinky:** Plní `_CACHE` po dobu běhu procesu.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu.

**Čas a životní cyklus:** Synchronní; mezipaměť platí pro celý běh pytestu.

<a id="symbol-6fc9534b11971f04"></a>
### `_render`

**ID:** `SYMBOL-6fc9534b11971f04` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:115–130`

```python
def _render(scenar: str, locale: str) -> str:
```

**Účel:** Vyrenderuje report pro scénář s pevným časem a pevnou verzí v patičce, aby výstup nezávisel na dni běhu a na verzi backendu.

**Vstupy:** `scenar`; `locale`.

**Výstup:** Text HTML z `report_html._build_html`.

**Postup:** Vezme hlubokou kopii modelu `standard` ze sanity testu renderu (`s._model`) a použije na `data.advanced` úpravy scénáře. Dočasně nahradí `rh._report_now_local` anonymní funkcí s pevným časem 6. 10. 2026 9:30 (Praha) a `rh.BACKEND_VERSION` pevnou verzí `1.54.0` (komentář: zlaté soubory vznikly pod touto verzí a změna verze by je jinak rozbila). Zavolá `_build_html` bez snímků a v `finally` obě hodnoty vrátí.

**Vedlejší účinky:** Dočasná změna dvou atributů modulu `report_html`.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `render`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-3166280a5784609c"></a>
### `_golden`

**ID:** `SYMBOL-3166280a5784609c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:133–136`

```python
def _golden(scenar: str, locale: str) -> str:
```

**Účel:** Načte zlatý soubor HTML reportu pro scénář a jazyk.

**Vstupy:** `scenar`; `locale`.

**Výstup:** Text souboru `tests/golden_b4_2026_11_05/<scénář>_<jazyk>.html` v UTF-8.

**Postup:** Přečte bajty souboru a dekóduje je. Komentář uvádí, že soubory byly dřív komprimované a commit `8bb0fbf2c` (5. 11. 2026) je rozbalil na čisté `.html` se stejnými bajty.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Chybějící soubor skončí výjimkou `FileNotFoundError`.

**Volající a návaznosti:** `ocekavany_render` a `test_b4_cisla_beze_zmeny_krome_intervalu_2026_11_05`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-0d01de9782cf74d2"></a>
### `_ma`

**ID:** `SYMBOL-0d01de9782cf74d2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:184–186`

```python
def _ma(scenar: str, co: str) -> bool:
```

**Účel:** Zjistí, zda scénář obsahuje danou úpravu modelu.

**Vstupy:** `scenar`; `co`: `box`, `rescue` nebo `zatez`.

**Výstup:** Logická hodnota.

**Postup:** Přeloží `co` na funkci `_box_d86`, `_rescue` nebo `_zatez` a zjistí, zda je v n-tici scénáře.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Jiné `co` skončí výjimkou `KeyError`.

**Volající a návaznosti:** `ocekavany_render` a `test_b4_cisla_beze_zmeny_krome_intervalu_2026_11_05`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b597d3fcc606a29a"></a>
### `ocekavany_render`

**ID:** `SYMBOL-b597d3fcc606a29a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:189–219`

```python
def ocekavany_render(scenar: str, locale: str) -> str:
```

**Účel:** Sestaví očekávaný report po úpravě textů: zlatý soubor z doby před úpravou plus přesně vyjmenované textové změny.

**Vstupy:** `scenar`; `locale`; konstanty `ZMENY_TEXT` (čtyři náhrady pro češtinu, tři pro angličtinu), `_NEJISTE`, `_SMER`, `_DNI` a `_SILA`.

**Výstup:** Očekávaný text HTML.

**Postup:** Na zlatý soubor použije každou náhradu z `ZMENY_TEXT` (věta o časování večeře v boxu, věta o postupu léčby hypa v popisu grafu i s citací, obecná věta o aerobní a anaerobní zátěži i s citací, chybějící mezera); každá se musí použít právě jednou, pokud scénář danou úpravu má, jinak vůbec. Pak z modelu scénáře vezme `r` a `n` korelace, spočte 95% interval funkcí `export_report.interval_korelace` a za text „(n dnů s daty)“, který musí být v souboru právě jednou, doplní meze intervalu (v češtině s desetinnou čárkou). Podle `sila_korelace` buď nahradí větu o směru souvislosti větou „zatím nejisté“, nebo v ní přepíše sílu souvislosti podle intervalu; obojí právě jednou. Od commitu `98361b77b` (20. 11. 2026, backend 1.56.3) jsou české náhrady, věty a zlaté soubory s diakritikou a slovo síly v závorce se hledá vzorem `[^\W\d_]+` (písmena včetně diakritiky) místo `[a-z]+`; čísla ve zlatých souborech se nezměnila.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Každý nesoulad počtu náhrad skončí `AssertionError` s popisem scénáře.

**Volající a návaznosti:** Hlavní test zlatých souborů.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-3525bd3bb1590227"></a>
### `test_b4_golden_lisi_se_jen_dotcene_texty_2026_11_05`

**ID:** `SYMBOL-3525bd3bb1590227` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:228–235`

```python
def test_b4_golden_lisi_se_jen_dotcene_texty_2026_11_05(scenar, locale):
```

**Dekorátory:** `@pytest.mark.parametrize("locale", LOCALES)` · `@pytest.mark.parametrize("scenar", list(SCENARE))`

**Účel:** Hlídá, že report se od zlatého souboru z doby před úpravou liší jen vyjmenovanými texty a mezemi intervalu korelace.

**Vstupy:** `scenar`, `locale`: parametrizace 4 scénáře × 2 jazyky = 8 případů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Porovná `render` s `ocekavany_render`. Při rozdílu najde první odlišný znak a vyhodí `AssertionError` s okolím v obou textech.

**Vedlejší účinky:** Viz `_render` a `_golden`.

**Chyby a meze:** Liší-li se texty jen délkou (jeden je začátkem druhého), `next` vyhodí `StopIteration` místo zprávy s místem rozdílu; test i tak neprojde. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, osm případů.

<a id="symbol-868a018e06e3a3ca"></a>
### `_cisla`

**ID:** `SYMBOL-868a018e06e3a3ca` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:238–239`

```python
def _cisla(markup: str) -> list[str]:
```

**Účel:** Vytáhne z viditelného textu reportu všechna čísla.

**Vstupy:** `markup`: HTML.

**Výstup:** Seznam řetězců čísel (celá i s desetinnou tečkou nebo čárkou).

**Postup:** Viditelný text získá `s._txt` ze sanity testu (bez skriptů a stylů, značky nahradí mezerou, seznamy citací v hranatých závorkách vyprázdní) a najde čísla regulárním výrazem.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_b4_cisla_beze_zmeny_krome_intervalu_2026_11_05`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b6b9af7f5752bb8d"></a>
### `test_b4_cisla_beze_zmeny_krome_intervalu_2026_11_05`

**ID:** `SYMBOL-b6b9af7f5752bb8d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:244–256`

```python
def test_b4_cisla_beze_zmeny_krome_intervalu_2026_11_05(scenar, locale):
```

**Dekorátory:** `@pytest.mark.parametrize("locale", LOCALES)` · `@pytest.mark.parametrize("scenar", list(SCENARE))`

**Účel:** Druhý pohled na tutéž změnu: čísla viditelného textu zůstanou stejná, přibudou jen čísla intervalu a ubudou jen čísla zrušených citací.

**Vstupy:** `scenar`, `locale`: parametrizace 4 scénáře × 2 jazyky = 8 případů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Porovná čísla zlatého souboru a nového renderu jako multimnožiny. Navíc smějí být 3 nebo 5 čísel (95, dvě meze, u věty „zatím nejisté“ i čísla v ní). Ubýt smí nejvýš tolik čísel, kolik z úprav `rescue` a `zatez` (každá ruší jednu citaci) scénář má, plus 3.

**Vedlejší účinky:** Viz `_render` a `_golden`.

**Chyby a meze:** Hlídá počty, ne polohu čísel. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, osm případů.

<a id="symbol-71951441908b5b1d"></a>
### `test_b4_stravovaci_okno_jedna_veta_probrat_pri_boxu_2026_11_05`

**ID:** `SYMBOL-71951441908b5b1d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:260–263`

```python
def test_b4_stravovaci_okno_jedna_veta_probrat_pri_boxu_2026_11_05(locale):
```

**Dekorátory:** `@pytest.mark.parametrize("locale", LOCALES)`

**Účel:** Hlídá, že v oddílu stravovacího okna s boxem pozdního jídla zůstane jen jedna věta o probrání s lékařem.

**Vstupy:** `locale`: 2 případy (`cs`, `en`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Z renderu scénáře `box_d86_r055` vezme podsekci grafu stravovacího okna (`s._podsekce`), převede ji na viditelný text bez diakritiky a výraz pro „probrat s lékařem“ nebo anglický ekvivalent v ní musí být právě jednou.

**Vedlejší účinky:** Viz `_render`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-0f22bb72102edb73"></a>
### `test_b4_zachranne_sacharidy_probrat_jednou_2026_11_05`

**ID:** `SYMBOL-0f22bb72102edb73` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:267–271`

```python
def test_b4_zachranne_sacharidy_probrat_jednou_2026_11_05(locale):
```

**Dekorátory:** `@pytest.mark.parametrize("locale", LOCALES)`

**Účel:** Hlídá, že věta o probrání postupu léčby hypa s lékařem je v reportu se záchrannými sacharidy jen jednou.

**Vstupy:** `locale`: 2 případy.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V textu renderu scénáře `r_minus080` musí být česká nebo anglická věta právě jednou.

**Vedlejší účinky:** Viz `_render`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-5c4d40b106c37693"></a>
### `test_b4_box_typ_zateze_bez_obecne_vety_2026_11_05`

**ID:** `SYMBOL-5c4d40b106c37693` · **Druh:** funkce · **Zdroj:** `backend/tests/test_b4_texty_reportu_golden_2026_11_05.py:275–280`

```python
def test_b4_box_typ_zateze_bez_obecne_vety_2026_11_05(locale):
```

**Dekorátory:** `@pytest.mark.parametrize("locale", LOCALES)`

**Účel:** Hlídá, že box „Podle typu zátěže“ nemá obecnou větu o účinku aerobní a anaerobní zátěže a zůstala v něm věta o hrubém zjednodušení.

**Vstupy:** `locale`: 2 případy.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V HTML scénáře `box_d86_r055` nesmí být „anaerobní ji naopak“ ani „on the contrary“; musí tam být věta o hrubém zjednodušení (v češtině i s tučným zvýrazněním) a nesmí tam zůstat slepené „obojí.Slouží“.

**Vedlejší účinky:** Viz `_render`.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, dva případy.


## Soubor `backend/tests/test_f9_format_verze_po_konstante_2026_11_03.py`

Soubor má 27 řádků (SHA-256 obsahu v LF `76af146207c7c85de38278918d9aeb49bd926eaec391fc60409e5ca162ba09ac`) a přidal ho commit `73b8b3e05` (3. 11. 2026). Hlídá, že změna povinného převodního faktoru v kontraktu darování zvýšila vedlejší verzi formátu balíčku (hlavní zůstává 1). Konstanta modulu: `KONTRAKTY` (složka kontraktu darování v1). Testů: 2, bez parametrizace; definic na stránce: 2.

**Platnost:** Testový kód repozitáře od `73b8b3e05` (3. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-5165252e1a225665"></a>
### `test_format_verze_zvysena_po_zmene_konstanty_2026_11_03`

**ID:** `SYMBOL-5165252e1a225665` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f9_format_verze_po_konstante_2026_11_03.py:19–22`

```python
def test_format_verze_zvysena_po_zmene_konstanty_2026_11_03():
```

**Účel:** Hlídá, že po změně povinné hodnoty v kontraktu darování se zvýšila vedlejší verze formátu.

**Vstupy:** Bez parametrů; `FORMAT_VERSION` ze `services.donation`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Verzi rozdělí podle teček; hlavní číslo musí být 1 a vedlejší aspoň 2.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f94da606b98a55e4"></a>
### `test_kontrakt_meta_konstanta_rovna_backendu_2026_11_03`

**ID:** `SYMBOL-f94da606b98a55e4` · **Druh:** funkce · **Zdroj:** `backend/tests/test_f9_format_verze_po_konstante_2026_11_03.py:25–27`

```python
def test_kontrakt_meta_konstanta_rovna_backendu_2026_11_03():
```

**Účel:** Hlídá, že převodní faktor v kontraktu metadat darování odpovídá konstantě backendu.

**Vstupy:** Bez parametrů; soubor `backend/contracts/donation/v1/meta.schema.json` a `MGDL_PER_MMOL` ze `services.glucose_stats`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Načte schéma jako JSON; `properties.conversion_factor.const` se musí rovnat `MGDL_PER_MMOL` a obojí musí být 18,0.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py`

Soubor má 91 řádků (SHA-256 obsahu v LF `a68c67b5f920e6904d0859b52e6fdf088c2f32923772fa6e6583eadaad15dbe8`) a přidal ho commit `d0e4e8741` (29. 10. 2026). Hlídá, že český report nemá ve viditelném textu desetinnou tečku a anglický nemá desetinnou čárku. Viditelný text je report bez skriptů, stylů a značek jako v sanity testu renderu; výjimky jsou jen ve výčtu. Commit `b4d21da06` (29. 10. 2026) přidal kontrolu desetinné čárky v angličtině. Konstanty modulu: `_POVOLENE`, `_ZDROJE`, `_TECKA` a `_CARKA_EN`. Testů: 6, po rozepsání parametrizace 12 případů; definic na stránce: 8.

**Platnost:** Testový kód repozitáře od `d0e4e8741` (29. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-22e29d1e4ad2d490"></a>
### `_zbytky`

**ID:** `SYMBOL-22e29d1e4ad2d490` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py:34–39`

```python
def _zbytky(text: str) -> list[str]:
```

**Účel:** Najde ve viditelném textu českého reportu desetinná čísla s tečkou, která nejsou povolenou výjimkou.

**Vstupy:** `text`: viditelný text reportu; konstanty `_ZDROJE`, `_POVOLENE` a `_TECKA`.

**Výstup:** Seznam úseků okolí (40 znaků před, 20 za) každé nalezené tečky mezi číslicemi.

**Postup:** Odřízne text od nadpisu seznamu literatury (citace cizích prací se nepřekládají), každý povolený vzor (kalendářní datum, číslo verze, řadová číslovka nebo konec věty, den a měsíc před časem, DOI) nahradí mezerou a najde zbylé výskyty číslice, tečky a číslice.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Výjimky jsou jen ve výčtu `_POVOLENE`; komentář žádá rozšiřovat ho vědomě.

**Volající a návaznosti:** Testy českého reportu v modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-a3cb7a3e082c8fab"></a>
### `test_cesky_report_bez_desetinne_tecky_2026_10_29`

**ID:** `SYMBOL-a3cb7a3e082c8fab` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py:43–46`

```python
def test_cesky_report_bez_desetinne_tecky_2026_10_29(nastaveni):
```

**Dekorátory:** `@pytest.mark.parametrize("nastaveni", [n for n, _, _ in san.NASTAVENI])`

**Účel:** Hlídá, že český report se syntetickými daty nemá ve viditelném textu desetinnou tečku.

**Vstupy:** `nastaveni`: tři nastavení cíle ze sanity testu renderu (`san.NASTAVENI`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyrenderuje český report (`san._render`), převede ho na viditelný text a `_zbytky` musí být prázdné.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez databáze. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, tři případy.

<a id="symbol-889eab6e96acfdf1"></a>
### `test_bohaty_cesky_report_bez_desetinne_tecky_2026_10_29`

**ID:** `SYMBOL-889eab6e96acfdf1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py:50–55`

```python
def test_bohaty_cesky_report_bez_desetinne_tecky_2026_10_29(lo, hi):
```

**Dekorátory:** `@pytest.mark.parametrize("lo,hi", [(3.6, 9.0), (3.9, 10.0)])`

**Účel:** Hlídá totéž nad bohatšími syntetickými daty (Oura, Garmin, jídla a další) z modulu drobností reportu.

**Vstupy:** `lo`, `hi`: dvě nastavení mezí cíle.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyrenderuje český report funkcí `_r2d_bohata` z `tests.test_r2_drobnosti_2026_10_07` a `_zbytky` musí být prázdné.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-b442627c9a3136e1"></a>
### `test_anglicky_report_dal_s_teckou_2026_10_29`

**ID:** `SYMBOL-b442627c9a3136e1` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py:58–60`

```python
def test_anglicky_report_dal_s_teckou_2026_10_29():
```

**Účel:** Hlídá, že anglický report desetinnou tečku dál má.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve viditelném textu anglického reportu nastavení `standard` musí být aspoň jeden výskyt číslice, tečky a číslice.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-214a6f4b1f225f28"></a>
### `_zbytky_en`

**ID:** `SYMBOL-214a6f4b1f225f28` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py:69–70`

```python
def _zbytky_en(text: str) -> list[str]:
```

**Účel:** Najde ve viditelném textu anglického reportu desetinné čárky.

**Vstupy:** `text`; konstanta `_CARKA_EN` (čárka mezi číslicemi, za níž nenásledují právě tři číslice).

**Výstup:** Seznam úseků okolí nálezů.

**Postup:** Pro každý nález vzoru vrátí 40 znaků před a 20 za; oddělovač tisíců vzor nezachytí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy anglického reportu v modulu.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-9a2f43431cc58397"></a>
### `test_anglicky_report_bez_desetinne_carky_2026_10_29`

**ID:** `SYMBOL-9a2f43431cc58397` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py:74–76`

```python
def test_anglicky_report_bez_desetinne_carky_2026_10_29(nastaveni):
```

**Dekorátory:** `@pytest.mark.parametrize("nastaveni", [n for n, _, _ in san.NASTAVENI])`

**Účel:** Hlídá, že do anglického reportu neunikla desetinná čárka.

**Vstupy:** `nastaveni`: tři nastavení cíle.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Vyrenderuje anglický report a `_zbytky_en` musí být prázdné.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, tři případy.

<a id="symbol-3881632930c52734"></a>
### `test_bohaty_anglicky_report_bez_desetinne_carky_2026_10_29`

**ID:** `SYMBOL-3881632930c52734` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py:80–84`

```python
def test_bohaty_anglicky_report_bez_desetinne_carky_2026_10_29(lo, hi):
```

**Dekorátory:** `@pytest.mark.parametrize("lo,hi", [(3.6, 9.0), (3.9, 10.0)])`

**Účel:** Hlídá totéž nad bohatšími syntetickými daty v angličtině.

**Vstupy:** `lo`, `hi`: dvě nastavení mezí cíle.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Report z `_r2d_bohata` v angličtině; `_zbytky_en` musí být prázdné.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, dva případy.

<a id="symbol-c0edaddd513b9362"></a>
### `test_carka_en_vzor_tisice_ok_desetinna_chyba_2026_10_29`

**ID:** `SYMBOL-c0edaddd513b9362` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_bez_desetinne_tecky_2026_10_29.py:87–91`

```python
def test_carka_en_vzor_tisice_ok_desetinna_chyba_2026_10_29():
```

**Účel:** Hlídá samotný vzor `_CARKA_EN`.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Text s oddělovači tisíců vzoru nevyhovuje; text s desetinnou čárkou (jedna i dvě desetinná místa) vyhovuje.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_report_cs_carka_z7_2026_10_29.py`

Soubor má 79 řádků (SHA-256 obsahu v LF `4276eb838294e503275b7979a03e7b678ac54f8d8c5f108b3194c49cfca291d3`) a přidal ho commit `aaa535a83` (29. 10. 2026). Hlídá desetinnou čárku na místech, která syntetický render nepokrývá a našla je zkušebna: tabulka trendu metrik mezi reporty, medián a IQR v dokumentaci AGP a TDD ve srovnání období. Konstanta modulu: `_SNAPY`. Testů: 4, bez parametrizace; definic na stránce: 6.

**Platnost:** Testový kód repozitáře od `aaa535a83` (29. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-cffd00c0e69fb35c"></a>
### `_snap`

**ID:** `SYMBOL-cffd00c0e69fb35c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_carka_z7_2026_10_29.py:21–22`

```python
def _snap(d: date, metrics: dict, period_days: int = 30):
```

**Účel:** Vytvoří náhradu uloženého snímku reportu pro tabulku trendu metrik.

**Vstupy:** `d`: datum; `metrics`: slovník metrik; `period_days` (výchozí 30).

**Výstup:** Objekt `SimpleNamespace` s atributy `generated_at`, `metrics` a `period_days`.

**Postup:** Jen sestaví objekt.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Konstanta `_SNAPY` (dva snímky z 3. a 4. 10. 2026 se syntetickými metrikami).

**Čas a životní cyklus:** Synchronní.

<a id="symbol-cefb8e51aa5a831f"></a>
### `_tabulka`

**ID:** `SYMBOL-cefb8e51aa5a831f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_carka_z7_2026_10_29.py:33–34`

```python
def _tabulka(html: str) -> str:
```

**Účel:** Vrátí část HTML od těla tabulky.

**Vstupy:** `html`.

**Výstup:** Podřetězec od `<tbody>` do konce.

**Postup:** Najde index `<tbody>` a vrátí zbytek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez `<tbody>` skončí výjimkou `ValueError`.

**Volající a návaznosti:** Testy tabulky trendu metrik.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-74f5b2006274a555"></a>
### `test_trend_metrik_cesky_carka_2026_10_29`

**ID:** `SYMBOL-74f5b2006274a555` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_carka_z7_2026_10_29.py:37–46`

```python
def test_trend_metrik_cesky_carka_2026_10_29():
```

**Účel:** Hlídá, že tabulka „Trend metrik mezi reporty“ v češtině píše hodnoty desetinnou čárkou.

**Vstupy:** Bez parametrů; konstanta `_SNAPY`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Nastaví kontextovou proměnnou `_DESETINNA_CARKA_D89` na `True`, sestaví oddíl `_build_snapshot_trend_section(_SNAPY)` a proměnnou v `finally` vrátí. V těle tabulky musí být šest hodnot snímků s čárkou a žádná z nich s tečkou.

**Vedlejší účinky:** Dočasná změna kontextové proměnné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-3713e4ecddeff7e9"></a>
### `test_trend_metrik_anglicky_dal_tecka_2026_10_29`

**ID:** `SYMBOL-3713e4ecddeff7e9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_carka_z7_2026_10_29.py:49–55`

```python
def test_trend_metrik_anglicky_dal_tecka_2026_10_29():
```

**Účel:** Hlídá, že tatáž tabulka bez české čárky dál píše tečku.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S proměnnou `False` musí tabulka obsahovat dvě hodnoty s tečkou a první z nich ne s čárkou.

**Vedlejší účinky:** Dočasná změna kontextové proměnné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a0b7d8b1616409c6"></a>
### `test_agp_a_tdd_cesky_carka_ve_zdroji_2026_10_29`

**ID:** `SYMBOL-a0b7d8b1616409c6` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_carka_z7_2026_10_29.py:58–65`

```python
def test_agp_a_tdd_cesky_carka_ve_zdroji_2026_10_29():
```

**Účel:** Hlídá ve zdroji reportu, že medián a IQR v dokumentaci AGP a TDD ve srovnání období jdou přes převod na čárku.

**Vstupy:** Bez parametrů; zdroj modulu `report_html` (`inspect.getsource`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve zdroji nesmí být starý zápis mediánu bez převodu a musí tam být zápis mediánu a IQR přes `_cislo_cz_raw_be4`. Do 200 znaků za voláním `_diff_delta` pro TDD musí být `cz_cislo=True`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Hlídá text zdroje, ne vyrenderovaný report. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a40c13d387f57ad2"></a>
### `test_raw_be4_hodnota_beze_zmeny_2026_10_29`

**ID:** `SYMBOL-a40c13d387f57ad2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_cs_carka_z7_2026_10_29.py:68–79`

```python
def test_raw_be4_hodnota_beze_zmeny_2026_10_29():
```

**Účel:** Hlídá, že `_cislo_cz_raw_be4` mění jen oddělovač, ne hodnotu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S českou čárkou převede desetinné číslo na zápis s čárkou a nulu na „0“; bez ní nechá tečku. Kontextová proměnná se vždy vrátí v `finally`.

**Vedlejší účinky:** Dočasná změna kontextové proměnné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_report_kosmetika_formatu_2026_10_28.py`

Soubor má 157 řádků (SHA-256 obsahu v LF `2f863b36409e5879ab50e1797e35438be93cf499558d46ff07f8b21044e00b00`) a přidal ho commit `0549c00df` (27. 10. 2026). Hlídá kosmetiku formátu reportu z 28. 10. 2026: práh u štítku kroků, nezlomitelnou mezeru v tisících, desetinnou čárku na dlaždicích koeficientu r, v popiscích pásem a v poznámkách TIR a CV a věcný nadpis doplňkové analýzy. Docstring uvádí, že čísla, prahy ani výpočty se nemění. Konstanty modulu: `UTC` a `_SRC` (zdroj `report_html`). Testů: 10, po rozepsání parametrizace 12 případů; definic na stránce: 12.

**Platnost:** Testový kód repozitáře od `0549c00df` (27. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-d8fc6a152935f141"></a>
### `_render_detail`

**ID:** `SYMBOL-d8fc6a152935f141` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:33–39`

```python
def _render_detail(locale: str) -> str:
```

**Účel:** Vyrenderuje report s jedním detailem dne nad cílem při pohybu, aby se ukázal štítek spouštěče.

**Vstupy:** `locale`.

**Výstup:** Text HTML z `_build_html`.

**Postup:** Vezme kopii modelu `standard` ze sanity testu a do `exercise_tar.tar_details` vloží jeden záznam (datum 1. 10. 2026, okno 14–17, spouštěče `kroky` a `relativni`, spolehlivost `standardni`).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy štítku kroků.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-2db791d227eb78fb"></a>
### `test_1428_tisice_nezlomitelnou_mezerou_2026_10_28`

**ID:** `SYMBOL-2db791d227eb78fb` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:44–55`

```python
def test_1428_tisice_nezlomitelnou_mezerou_2026_10_28():
```

**Účel:** Hlídá, že tisíce se v češtině oddělují nezlomitelnou mezerou a v angličtině čárkou.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** S českou čárkou musí `_tisice_r18(7500)` vrátit „7&#160;500“ (entita nezlomitelné mezery) a `999` beze změny; bez ní „7,500“.

**Vedlejší účinky:** Dočasná změna kontextové proměnné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-0b19b7e7ac71cb80"></a>
### `test_1431_stitek_kroky_s_prahem_cs_2026_10_28`

**ID:** `SYMBOL-0b19b7e7ac71cb80` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:60–65`

```python
def test_1431_stitek_kroky_s_prahem_cs_2026_10_28():
```

**Účel:** Hlídá, že štítek spouštěče „kroky“ v českém reportu nese práh.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V HTML z `_render_detail("cs")` musí být datum detailu a štítek „kroky nad 7&#160;500“; holý štítek „kroky“ být nesmí a vedlejší štítek s procentem průměru zůstává.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-b66d5f7240d92e3f"></a>
### `test_1431_stitek_kroky_s_prahem_en_2026_10_28`

**ID:** `SYMBOL-b66d5f7240d92e3f` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:68–71`

```python
def test_1431_stitek_kroky_s_prahem_en_2026_10_28():
```

**Účel:** Hlídá štítek s prahem v anglickém reportu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V HTML z `_render_detail("en")` musí být „steps above 7,500“ a nesmí tam být český štítek.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-5d78d7f01695ecc5"></a>
### `test_1431_katalog_cs_en_2026_10_28`

**ID:** `SYMBOL-5d78d7f01695ecc5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:74–76`

```python
def test_1431_katalog_cs_en_2026_10_28():
```

**Účel:** Hlídá texty štítku v katalozích jazyků.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Klíč `report.r1.kroky_nad_prah` musí mít v `locales.cs` hodnotu „kroky nad “ a v `locales.en` „steps above “.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-481394677a0a9ba7"></a>
### `test_1423_dlazdice_r_pres_carku_2026_10_28`

**ID:** `SYMBOL-481394677a0a9ba7` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:86–87`

```python
def test_1423_dlazdice_r_pres_carku_2026_10_28(radek):
```

**Dekorátory:** `@pytest.mark.parametrize("radek", […])`

**Účel:** Hlídá ve zdroji, že koeficienty r na dlaždicích stresu, pohybu a spánku jdou přes převod na čárku.

**Vstupy:** `radek`: tři řádky zdroje s voláním `_carka_d89`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Každý řádek musí být ve zdroji modulu `report_html`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Hlídá doslovný text zdroje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test, tři případy.

<a id="symbol-c50dec41633d66aa"></a>
### `test_1423_carka_jen_v_cestine_2026_10_28`

**ID:** `SYMBOL-c50dec41633d66aa` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:90–100`

```python
def test_1423_carka_jen_v_cestine_2026_10_28():
```

**Účel:** Hlídá, že `_carka_d89` mění tečku na čárku jen v češtině.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Záporné číslo se třemi desetinnými místy musí mít s českou čárkou čárku, bez ní tečku.

**Vedlejší účinky:** Dočasná změna kontextové proměnné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-f1c05b17ac9baeea"></a>
### `test_1432_popisky_pasem_cs_carkou_2026_10_28`

**ID:** `SYMBOL-f1c05b17ac9baeea` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:105–111`

```python
def test_1432_popisky_pasem_cs_carkou_2026_10_28():
```

**Účel:** Hlídá, že popisky pásem pod cílem, nad cílem a v cíli mají v českém reportu desetinnou čárku.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** V českém renderu nastavení `vlastni_3_6` musí být popisky „Pod cílem“ a „Nad cílem“ s mezemi s čárkou a žádný z popisků „Pod cílem“, „Nad cílem“ ani „V cíli“ nesmí mít mez s tečkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-a6197baa4b40f606"></a>
### `test_1432_poznamky_a_cv_v_sablone_2026_10_28`

**ID:** `SYMBOL-a6197baa4b40f606` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:114–118`

```python
def test_1432_poznamky_a_cv_v_sablone_2026_10_28():
```

**Účel:** Hlídá ve zdroji, že poznámky TIR, nízké glykémie a CV už nepoužívají formát s tečkou.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Šest starých úseků f-řetězců (TIR splňuje cíl nebo je pod cílem, nízká glykémie, CV) nesmí být ve zdroji modulu `report_html`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-64ea2876ca9e9fcd"></a>
### `_render_poznamky`

**ID:** `SYMBOL-64ea2876ca9e9fcd` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:121–136`

```python
def _render_poznamky(locale: str, *, tir: float, tbr1: float, cv: float) -> str:
```

**Účel:** Vyrenderuje minimální report s danými procenty TIR, času pod cílem a CV.

**Vstupy:** `locale`; pojmenované `tir`, `tbr1`, `cv`.

**Výstup:** Text HTML z `_build_html`.

**Postup:** Sestaví `ReportDataResponse` za 14 dní s pevným časem 5. 10. 2026 22:00 UTC: CGM data z parametrů (nad cílem dopočtené na 100 %), pevný počet měření, průměr a aktivita senzoru, prázdné odhady ISF, výchozí kvalita a profil s mezemi cíle.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `test_1432_poznamky_cs_carkou_en_teckou_2026_10_28`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-b12992d22da89b9c"></a>
### `test_1432_poznamky_cs_carkou_en_teckou_2026_10_28`

**ID:** `SYMBOL-b12992d22da89b9c` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:139–146`

```python
def test_1432_poznamky_cs_carkou_en_teckou_2026_10_28():
```

**Účel:** Hlídá poznámky TIR, nízké glykémie a CV v češtině s čárkou a v angličtině s tečkou.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český render musí obsahovat poznámku TIR „pod cílem“, poznámku nízké glykémie „nad cílem“ a CV s cílem, všechny s desetinnou čárkou; anglický render TIR s tečkou a tatáž hodnota TIR s čárkou v něm být nesmí.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-fa945ff5eea36e1a"></a>
### `test_1420_vecny_nadpis_2026_10_28`

**ID:** `SYMBOL-fa945ff5eea36e1a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_report_kosmetika_formatu_2026_10_28.py:151–157`

```python
def test_1420_vecny_nadpis_2026_10_28():
```

**Účel:** Hlídá věcný nadpis „Doplňková analýza“ místo dřívějšího „Unikatni GlucoBite analyza“.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ze zdroje `report_html` vynechá řádky komentářů. Starý nadpis tam být nesmí a „Doplňková analýza {EB}“ musí být právě třikrát. Klíč `report.p3b.unique_glucobite_analysis` musí mít v češtině „Doplňková analýza“ a v angličtině „Supplementary analysis“.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py`

Soubor má 91 řádků (SHA-256 obsahu v LF `7ad620c5dd64a5afa339e182df10fe32c80136c39fa246a178cccd746758101d`) a přidal ho commit `b4d21da06` (29. 10. 2026). Hlídá zbytky desetinné tečky v českém reportu mimo viditelný text sanity testu: večerní bolus před hypem, tooltipy heatmapy, účinnosti léčby hypa a TIR den po dni a skript denních karet. Konstanta modulu: `rh` (modul `report_html` přes modul drobností reportu). Testů: 5, bez parametrizace; definic na stránce: 8.

**Platnost:** Testový kód repozitáře od `b4d21da06` (29. 10. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-93640dfd00912df2"></a>
### `_render`

**ID:** `SYMBOL-93640dfd00912df2` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py:20–34`

```python
def _render(locale: str) -> str:
```

**Účel:** Vyrenderuje report s večerním bolusem před hypem a s účinností záchranných sacharidů v gramech.

**Vstupy:** `locale`.

**Výstup:** Text HTML z `_build_html`.

**Postup:** Vezme data `_data` z `tests.test_r2_drobnosti_2026_10_07` s mezemi cíle a doplní `night_bolus_hypo_pattern` (pět výskytů, varování, jeden výskyt s večerním bolusem a nočním hypem) a `rescue_efficacy` (tři shodné body v gramech).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Fixtures `html_cs` a `html_en`.

**Čas a životní cyklus:** Synchronní.

<a id="symbol-205a5444f7be31f3"></a>
### `html_cs`

**ID:** `SYMBOL-205a5444f7be31f3` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py:38–39`

```python
def html_cs() -> str:
```

**Dekorátory:** `@pytest.fixture(scope="module")`

**Účel:** Fixture s českým renderem reportu.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture(scope="module")`.

**Výstup:** Text HTML `_render("cs")`.

**Postup:** Vyrenderuje jednou pro celý modul.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu s parametrem `html_cs`.

**Čas a životní cyklus:** Jedna instance na modul.

<a id="symbol-967b53c2090d0f7d"></a>
### `html_en`

**ID:** `SYMBOL-967b53c2090d0f7d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py:43–44`

```python
def html_en() -> str:
```

**Dekorátory:** `@pytest.fixture(scope="module")`

**Účel:** Fixture s anglickým renderem reportu.

**Vstupy:** Bez parametrů. Dekorátor `@pytest.fixture(scope="module")`.

**Výstup:** Text HTML `_render("en")`.

**Postup:** Vyrenderuje jednou pro celý modul.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** Testy modulu s parametrem `html_en`.

**Čas a životní cyklus:** Jedna instance na modul.

<a id="symbol-6000740da70281df"></a>
### `test_vecerni_bolus_carka_v_cestine_2026_10_29`

**ID:** `SYMBOL-6000740da70281df` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py:47–50`

```python
def test_vecerni_bolus_carka_v_cestine_2026_10_29(html_cs, html_en):
```

**Účel:** Hlídá, že večerní bolus před hypem má v češtině desetinnou čárku.

**Vstupy:** Fixtures `html_cs`, `html_en`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český render musí obsahovat bolus s čárkou a časem a ne s tečkou; anglický s tečkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-7a114834148c68ac"></a>
### `test_tooltip_heatmapy_carka_v_cestine_2026_10_29`

**ID:** `SYMBOL-7a114834148c68ac` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py:53–61`

```python
def test_tooltip_heatmapy_carka_v_cestine_2026_10_29():
```

**Účel:** Hlídá ve zdroji, že tooltip serverového náhledu heatmapy jde přes převod na čárku.

**Vstupy:** Bez parametrů; soubor modulu `report_html`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Docstring uvádí, že náhled heatmapy se do reportu nevkládá, proto test čte zdroj: zápis průměru přes `_cislo_cz_raw_be4` tam být musí, starý zápis bez převodu ne.

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** Hlídá jen text zdroje. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-fd41c19cd87a341d"></a>
### `test_tooltip_ucinnosti_lecby_carka_v_cestine_2026_10_29`

**ID:** `SYMBOL-fd41c19cd87a341d` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py:64–67`

```python
def test_tooltip_ucinnosti_lecby_carka_v_cestine_2026_10_29(html_cs, html_en):
```

**Účel:** Hlídá tooltip účinnosti léčby hypa: gramy a nejnižší hodnota s čárkou v češtině a s tečkou v angličtině.

**Vstupy:** Fixtures `html_cs`, `html_en`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český render musí mít obě čísla s čárkou a ne s tečkou; anglický s tečkou.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-e0a0b9754f9511e9"></a>
### `test_js_denni_karty_cisla_podle_jazyka_2026_10_29`

**ID:** `SYMBOL-e0a0b9754f9511e9` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py:70–81`

```python
def test_js_denni_karty_cisla_podle_jazyka_2026_10_29(html_cs, html_en):
```

**Účel:** Hlídá skript denních karet: čísla do viditelného textu jdou přes funkci `nc` podle jazyka, šířka pruhu TIR zůstává číslem s tečkou.

**Vstupy:** Fixtures `html_cs`, `html_en`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Český render musí obsahovat definici `nc`, která mění tečku na čárku, anglický definici bez náhrady; žádný nesmí mít definici druhého jazyka. Oba musí volat `nc` u průměru glykémie, bolusu a popisku dávky, nesmí mít starý popisek osy s `toFixed(1)` a šířka pruhu TIR musí zůstat přímo `d.tir_percent`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.

<a id="symbol-d29cd73f17de9f7a"></a>
### `test_tooltip_tir_den_po_dni_carka_v_cestine_2026_10_30`

**ID:** `SYMBOL-d29cd73f17de9f7a` · **Druh:** funkce · **Zdroj:** `backend/tests/test_run3_report_tecky_r2_11_2026_10_29.py:84–91`

```python
def test_tooltip_tir_den_po_dni_carka_v_cestine_2026_10_30():
```

**Účel:** Hlídá ve zdroji, že tooltip „TIR den po dni“ jde přes převod na čárku.

**Vstupy:** Bez parametrů; soubor modulu `report_html`.

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Ve zdroji musí být atribut `title` s `_cislo_cz_raw_be4(_tp)` a nesmí tam být starý zápis bez převodu. Test přidal commit `c06bf9909` (30. 10. 2026).

**Vedlejší účinky:** Jen čtení souboru.

**Chyby a meze:** V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.


## Soubor `backend/tests/test_z1_odznak_exploratorni_jedna_barva_2026_11_03.py`

Soubor má 19 řádků (SHA-256 obsahu v LF `69662ad78b42822cd166d5dae9669ac2ef6ab26f709d1d330fb00cacfc41a389`) a přidal ho commit `c297cf509` (3. 11. 2026). Hlídá jednotnou žlutou barvu odznaku „Exploratorní“. Konstanta modulu: `_SRC` (zdroj `report_html`). Testů: 1, bez parametrizace; definic na stránce: 1.

**Platnost:** Testový kód repozitáře od `c297cf509` (3. 11. 2026); testy se při nasazení nespouštějí. Soubory testů jsou v obrazu backendu (`docker/Dockerfile` kopíruje celou složku `backend/` a `.dockerignore` složku `tests/` nevylučuje). Obraz je ale nespouští: spouští server `uvicorn` a pytest neinstaluje, protože pytest je jen v `requirements-dev.txt`. Hlídané chování má backend 1.56.0, nasazený 18. 11. 2026 z revize `1dae80729`; testový soubor je v této revizi shodný s HEAD `60cfb7572`.

<a id="symbol-66a9853277d468f5"></a>
### `test_z1_zadny_zeleny_odznak_exploratorni_2026_11_03`

**ID:** `SYMBOL-66a9853277d468f5` · **Druh:** funkce · **Zdroj:** `backend/tests/test_z1_odznak_exploratorni_jedna_barva_2026_11_03.py:14–19`

```python
def test_z1_zadny_zeleny_odznak_exploratorni_2026_11_03():
```

**Účel:** Hlídá, že odznak „Exploratorní“ v reportu není zelený, protože zelená v reportu znamená „v pořádku“.

**Vstupy:** Bez parametrů; konstanta modulu `_SRC` (zdroj `report_html`).

**Výstup:** Výsledek assert; test projde, nebo selže.

**Postup:** Regulárním výrazem najde styly prvků `span` s odznakem „Exploratorní“; musí jich být aspoň tři. Žádný styl nesmí obsahovat zelené barvy `#2E7D32` a `#E8F5E9` a každý musí obsahovat žlutou `#F57F17`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Odznak zapsaný jinak než ve tvaru vzoru test nevidí. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Pytest při sběru testů modulu.

**Čas a životní cyklus:** Synchronní test.
