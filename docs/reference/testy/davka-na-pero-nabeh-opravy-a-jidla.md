# Testy dávky: na pero, náběh inzulinu, opravy dávek a jídla

**Vlastník oblasti:** vývoj / testy převodu dávky na krok pera, odhadu náběhu inzulinu nanečisto, opravy dávek z fronty a párování s návrhem, přepočtu odezvy jídla, korekce bez trendu, maxima druhé dávky a API katalogu jídel.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_meal_restore_2026_09_23.py` | `8b709983e458f73cd8bebad802b86a47ad242855a4e13fafa656cbe5ad45967a` | 140 |
| `backend/tests/test_meals.py` | `b3deaea8076e5ac9813ef6a5d3157240765348d01c5baa231454286a655d4f26` | 184 |
| `backend/tests/test_na_pero_2026_10_02.py` | `dd145c2f567da7260a32f0a5d166627ab8e42f52b7c5356129ba9d316d65f406` | 363 |
| `backend/tests/test_nabeh_inzulinu_2026_10_02.py` | `8d537a2601cf90a29e96a0d6036373a23030afe10f4f918b02e04f3f039e0bc5` | 465 |
| `backend/tests/test_oprava_davky_fronta_2026_09_25.py` | `0373fbc4dad9b7312a7d118d1e71775652fd5d506367adff8cddfef8ce21251b` | 317 |
| `backend/tests/test_r1_meal_auc_dny_2026_09_29.py` | `9097f13f6752278c9ce77a8ad3485a4b99e8e8050c70350e7e5dff062d29738e` | 349 |
| `backend/tests/test_r2_korekce_bez_trendu_2026_10_03.py` | `1633e3a1b18c26eae5d77fae084ddb54cac608adea99bea1b2f91410df61d18e` | 65 |
| `backend/tests/test_r4_osobni_max_druhe_davky_2026_10_03.py` | `c6f22450a456fc936fd8ef1770bbd71bbd91bdab7ae39064b99a43aec366baba` | 34 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Testy dávky: golden sada](davka-bolus-golden.md) · [Dávka](../../medicina/davka.md) · [Aktivní inzulin](../../medicina/iob.md) · [Odezva jídla a AUC](../../medicina/auc-odezva-jidla.md) · [Druhá dávka](../../medicina/druha-davka.md)

Osm serverových testových modulů navazuje na [golden sadu bolusové kalkulačky](davka-bolus-golden.md). Hlídají převod návrhu na krok pera, odhad doby náběhu inzulinu z vlastních dat nanečisto, opravu dávky z trvalé fronty mobilu a párování dávky s návrhem, omezený přepočet odezvy jídla, korekci bez trendu, osobní maximum druhé dávky a API katalogu jídel včetně obnovy smazaného jídla. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 155 evidovaných identit: 87 terminálních test cases, 59 vlastních pomocných definic, 8 registračních kořenů (osm pytest modulů jako celek) a 1 vnořený callback. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky a vazba na výpočetní karty

Dávky, IOB a krok pera jsou v jednotkách inzulinu U (TDD v U/den), glykemie a korekční cíl v mmol/l, rychlost změny glykemie v mmol/l/min, ISF v mmol/l/U, ICR v g/U, sacharidy v g a náběh, vrchol a DIA v minutách. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani pojistek tato stránka nemění ani nehodnotí. Případy API bez medicínské hodnoty to uvádějí výslovně.

- [CALC-NA-PERO](../../medicina/davka.md) — převod hotového návrhu na krok pera a důvody zaokrouhlení dolů.
- [CALC-DAVKA](../../medicina/davka.md) — složky doporučené dávky k jídlu i korekce.
- [CALC-KOREKCE-SLOZKA](../../medicina/davka.md) — korekční složka (glykemie − cíl) / ISF a odečet IOB.
- [CALC-IOB-AUTORITA](../../medicina/davka.md) — který IOB vstupuje do dávky (serverový proti klientskému).
- [CALC-DAVKA-GUARDY](../../medicina/davka.md) — ochranná pravidla včetně stropu IOB.
- [CALC-POTVRZENI](../../medicina/davka.md) — uložený návrh, přijaté množství a rozdíl `override_amount`.
- [CALC-ICR](../../medicina/isf.md) — dávka ze sacharidů podle ICR.
- [CALC-IOB](../../medicina/iob.md) — model aktivního inzulinu a podíl, který už zapůsobil.
- [CALC-IOB-PARAMETRY](../../medicina/iob.md) — parametry DIA a vrcholu (peak) podle podtypu inzulinu.
- [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md) — tříhodinová odezva jídla, AUC, příznak čisté odezvy a chybějící bolus.
- [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md) — údaj o historické druhé dávce a její přepočet na porci.
- [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md) — výzva k sacharidům místo inzulinu.

Komentáře a docstringy testů uvádějí záměr a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář nebo název testu odporuje kódu, platí kód; rozpor je uveden v mezích případu.

## Modul 1: `test_meal_restore_2026_09_23.py`

**Zdroj:** `backend/tests/test_meal_restore_2026_09_23.py`

Serverový modul z 23. 9. 2026 hlídá obnovu dříve smazaného jídla v katalogu. Podle docstringu dostane klient při `POST /meals/` na klíč soft-smazaného jídla odpověď 409 s `id` a `is_active: false` a obnova jde přes `PUT /meals/{id}` s `{"is_active": true}`. Endpointy jsou [`create_meal`](../backend/katalog-routery.md#symbol-8bb72500c6456e16), [`update_meal`](../backend/katalog-routery.md#symbol-75591f5bbde89144), [`get_meal`](../backend/katalog-routery.md#symbol-0249efcc69b984c8) a [`delete_meal`](../backend/katalog-routery.md#symbol-46e4576dc4e2bff9); docstring jmenuje [`MealService.update`](../backend/katalog-sluzby.md#symbol-49a4af997e98dfc1) a [`MealService.get_or_404`](../backend/katalog-sluzby.md#symbol-f53fc3f46f8ee91e) jako místo dřívější chyby. Nemá medicínské hodnoty. Příprava závisí na fixture `client`, `auth_headers`, `test_meal` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-e813cf1f21b1f1af"></a>
#### 1. 409 na klíč smazaného jídla nese `id` a `is_active: false`

**ID:** `SYMBOL-e813cf1f21b1f1af` · **Funkce:** `56–80` · **Dekorátory:** ř. 55 · **Původní název:** `test_409_na_smazany_klic_nese_is_active_false`

**Příprava:** Jídlo `test_meal` se smaže přes `_smaz`. Potom `POST /api/v1/meals/` se stejným klíčem a názvem, porce 1,0 „porce“.

**Požadovaný assert contract:** Stav 409. Tělo rozbalené přes `_rozbal_409` má `id` rovné `test_meal.id` a `is_active is False`.

**Meze:** Na kterém klíči tělo leží (`error`, `detail` nebo naplocho), helper nerozlišuje. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-768e289916692866"></a>
#### 2. PUT s `is_active: true` smazané jídlo obnoví

**ID:** `SYMBOL-768e289916692866` · **Funkce:** `84–104` · **Dekorátory:** ř. 83 · **Původní název:** `test_put_is_active_true_obnovi_smazane_jidlo`

**Příprava:** Smazání přes `_smaz`; kontrolní `GET` vrací 404. Potom `PUT /api/v1/meals/{id}` s `{"is_active": true}`.

**Požadovaný assert contract:** `PUT` vrací 200 a `is_active is True`; následný `GET` vrací 200 a stejné `id`.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-71427d434dbc4541"></a>
#### 3. Běžný PUT na smazané jídlo zůstává 404

**ID:** `SYMBOL-71427d434dbc4541` · **Funkce:** `108–128` · **Dekorátory:** ř. 107 · **Původní název:** `test_bezny_put_na_smazane_jidlo_je_dal_404`

**Příprava:** Smazání přes `_smaz`, potom dva `PUT`: přejmenování `{"name": "Přejmenované"}` a `{"is_active": false}`.

**Požadovaný assert contract:** Oba `PUT` vracejí 404.

**Meze:** Docstring: obnova je jen přes výslovné `is_active: true`. Že jídlo zůstalo smazané, test dalším `GET` neověřuje. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-78fc97e93570e74f"></a>
#### 4. Obnova neexistujícího jídla je 404

**ID:** `SYMBOL-78fc97e93570e74f` · **Funkce:** `132–140` · **Dekorátory:** ř. 131 · **Původní název:** `test_obnova_neexistujiciho_jidla_je_404`

**Příprava:** `PUT /api/v1/meals/999999` s `{"is_active": true}` bez předchozího jídla.

**Požadovaný assert contract:** Stav 404.

**Meze:** Test používá neexistující ID 999999, ne jídlo jiného uživatele. Bod D docstringu modulu („Obnova cizího jídla = 404 (izolace uživatelů se nemění)“) proto tento ani jiný případ modulu netestuje; platí kód (FIND-D3-1330). Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-meal-restore-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_meal_restore_2026_09_23.py` · **Umístění:** `1–140` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje kontext (klient se při 409 zeptá uživatele, „Obnovit“ = PUT s `is_active: true`) a čtyři hlídané body A až D. Bod D („Obnova cizího jídla = 404“) žádný případ modulu netestuje, viz FIND-D3-1330 u případu [`test_obnova_neexistujiciho_jidla_je_404`](#symbol-78fc97e93570e74f). Importuje `pytest`, `AsyncClient` a `Meal` jen pro typy. Nemá konstanty modulu ani `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

<a id="symbol-eea900b61ace6d45"></a>
#### `_rozbal_409`

**ID:** `SYMBOL-eea900b61ace6d45` · **Umístění:** `23–47` · **Role:** pomocná definice

Z těla odpovědi 409 vrátí slovník s `id`: nejdřív pod klíčem `error`, potom `detail`, nakonec tělo samo; jinak vyhodí `AssertionError` s celým tělem. Docstring popisuje, že handler v `main.py` zabalí detail jako `{"error": …, "status_code": N}` a že klient dřív čekal jiný tvar; tvar handleru zde nečten, viz přijatou referenci [`http_exception_handler`](../backend/zivotni-cyklus.md#symbol-89498097899a41dc) a [`MealService.create`](../backend/katalog-sluzby.md#symbol-2e4df27b3b193aef). Použití: 1 z 4 případů modulu ([`test_409_na_smazany_klic_nese_is_active_false`](#symbol-e813cf1f21b1f1af)).

<a id="symbol-782a3ffd084e5015"></a>
#### `_smaz`

**ID:** `SYMBOL-782a3ffd084e5015` · **Umístění:** `50–52` · **Role:** pomocná definice

Smaže jídlo přes `DELETE /api/v1/meals/{id}` a asertuje stav 204. Použití: 3 z 4 případů modulu ([`test_409_na_smazany_klic_nese_is_active_false`](#symbol-e813cf1f21b1f1af), [`test_put_is_active_true_obnovi_smazane_jidlo`](#symbol-768e289916692866), [`test_bezny_put_na_smazane_jidlo_je_dal_404`](#symbol-71427d434dbc4541)).

## Modul 2: `test_meals.py`

**Zdroj:** `backend/tests/test_meals.py`

Serverový modul pokrývá CRUD katalogu jídel na `/api/v1/meals/`: vytvoření [`create_meal`](../backend/katalog-routery.md#symbol-8bb72500c6456e16), čtení [`get_meal`](../backend/katalog-routery.md#symbol-0249efcc69b984c8), úpravu [`update_meal`](../backend/katalog-routery.md#symbol-75591f5bbde89144), mazání [`delete_meal`](../backend/katalog-routery.md#symbol-46e4576dc4e2bff9), hledání [`search_meals`](../backend/katalog-routery.md#symbol-fe7b5115f1160a39), výpis [`list_meals`](../backend/katalog-routery.md#symbol-88c8fb69bc531dbd), oblíbená [`get_favorites`](../backend/katalog-routery.md#symbol-832682c15307358c) a nedávná [`get_recent`](../backend/katalog-routery.md#symbol-78b74083f73a8eee) jídla. Nemá medicínské hodnoty; porce je vstup 1,0 „porce“. Příprava závisí na fixture `client`, `auth_headers`, `test_meal`, `test_category` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-fcc735d04f99b09d"></a>
#### 1. Vytvoření jídla v kategorii

**ID:** `SYMBOL-fcc735d04f99b09d` · **Funkce:** `12–30` · **Dekorátory:** ř. 11 · **Původní název:** `test_create_meal`

**Příprava:** `POST /api/v1/meals/` s klíčem `nova_pizza`, názvem „Nová Pizza“, kategorií `test_category` a porcí 1,0 „porce“.

**Požadovaný assert contract:** Stav 201; odpověď nese stejný `key`, `name` a `category_id`.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-587bc558c14850b2"></a>
#### 2. Duplicitní klíč jídla je 409

**ID:** `SYMBOL-587bc558c14850b2` · **Funkce:** `34–47` · **Dekorátory:** ř. 33 · **Původní název:** `test_create_meal_duplicate_key`

**Příprava:** `POST` s klíčem existujícího `test_meal` a názvem „Duplicate Name“.

**Požadovaný assert contract:** Stav 409.

**Meze:** Tvar těla 409 nekontroluje. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-860e03c5e13e48cb"></a>
#### 3. Neplatný formát klíče je 422

**ID:** `SYMBOL-860e03c5e13e48cb` · **Funkce:** `51–65` · **Dekorátory:** ř. 50 · **Původní název:** `test_create_meal_invalid_key_format`

**Příprava:** `POST` s klíčem `Invalid Key!` (velká písmena, mezera, vykřičník).

**Požadovaný assert contract:** Stav 422.

**Meze:** Docstring říká, že klíč s velkými písmeny nebo mezerami odmítne schéma; který znak odmítnutí způsobil, test nerozlišuje. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-b6355db167856887"></a>
#### 4. Čtení jídla

**ID:** `SYMBOL-b6355db167856887` · **Funkce:** `69–74` · **Dekorátory:** ř. 68 · **Původní název:** `test_get_meal`

**Příprava:** `GET /api/v1/meals/{id}` jídla `test_meal`.

**Požadovaný assert contract:** Stav 200; `id` a `name` odpovídají `test_meal`.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-2f4b4504e3402c10"></a>
#### 5. Čtení neexistujícího jídla je 404

**ID:** `SYMBOL-2f4b4504e3402c10` · **Funkce:** `78–80` · **Dekorátory:** ř. 77 · **Původní název:** `test_get_meal_not_found`

**Příprava:** `GET /api/v1/meals/999999`.

**Požadovaný assert contract:** Stav 404.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-e6f7260a64d06ac7"></a>
#### 6. Čtení bez přihlášení je 401

**ID:** `SYMBOL-e6f7260a64d06ac7` · **Funkce:** `84–86` · **Dekorátory:** ř. 83 · **Původní název:** `test_get_meal_unauthenticated`

**Příprava:** `GET` jídla `test_meal` bez hlaviček přihlášení.

**Požadovaný assert contract:** Stav 401.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-eebf148fa017ae48"></a>
#### 7. Přejmenování jídla

**ID:** `SYMBOL-eebf148fa017ae48` · **Funkce:** `90–99` · **Dekorátory:** ř. 89 · **Původní název:** `test_update_meal_name`

**Příprava:** `PUT` jídla `test_meal` s názvem „Updated Pizza“.

**Požadovaný assert contract:** Stav 200 a `name == "Updated Pizza"`.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-f4a0a084e942c75d"></a>
#### 8. Úprava neexistujícího jídla je 404

**ID:** `SYMBOL-f4a0a084e942c75d` · **Funkce:** `103–109` · **Dekorátory:** ř. 102 · **Původní název:** `test_update_meal_not_found`

**Příprava:** `PUT /api/v1/meals/999999` s názvem „Ghost“.

**Požadovaný assert contract:** Stav 404.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-bc098d5716e9670a"></a>
#### 9. Smazání jídla

**ID:** `SYMBOL-bc098d5716e9670a` · **Funkce:** `113–122` · **Dekorátory:** ř. 112 · **Původní název:** `test_delete_meal`

**Příprava:** `DELETE` jídla `test_meal`, potom `GET`.

**Požadovaný assert contract:** `DELETE` vrací 204 a následný `GET` 404.

**Meze:** Zda jde o měkké smazání, test nerozlišuje. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-612e79df1ad411f2"></a>
#### 10. Smazání neexistujícího jídla je 404

**ID:** `SYMBOL-612e79df1ad411f2` · **Funkce:** `126–128` · **Dekorátory:** ř. 125 · **Původní název:** `test_delete_meal_not_found`

**Příprava:** `DELETE /api/v1/meals/999999`.

**Požadovaný assert contract:** Stav 404.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-73925c22abab545d"></a>
#### 11. Hledání najde jídlo

**ID:** `SYMBOL-73925c22abab545d` · **Funkce:** `132–142` · **Dekorátory:** ř. 131 · **Původní název:** `test_search_meal_found`

**Příprava:** `GET /api/v1/meals/search?q=pizza`.

**Požadovaný assert contract:** Stav 200; v seznamu (odpověď jako seznam, nebo pole `items`) je `id` jídla `test_meal`.

**Meze:** Spoléhá, že název `test_meal` z `conftest.py` obsahuje „pizza“; fixture se nečetla. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-0548d93200f8247e"></a>
#### 12. Jednoznakový dotaz je 422

**ID:** `SYMBOL-0548d93200f8247e` · **Funkce:** `146–149` · **Dekorátory:** ř. 145 · **Původní název:** `test_search_too_short`

**Příprava:** `GET /api/v1/meals/search?q=p`.

**Požadovaný assert contract:** Stav 422.

**Meze:** Docstring uvádí `min_length=2`; hodnotu meze test sám nečte. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-cb74504fb3e04cc2"></a>
#### 13. Hledání bez výsledků

**ID:** `SYMBOL-cb74504fb3e04cc2` · **Funkce:** `153–160` · **Dekorátory:** ř. 152 · **Původní název:** `test_search_no_results`

**Příprava:** `GET /api/v1/meals/search?q=xyzunknownfood123`.

**Požadovaný assert contract:** Stav 200 a prázdný seznam položek.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-643cbfe577f835b0"></a>
#### 14. Výpis jídel se stránkováním

**ID:** `SYMBOL-643cbfe577f835b0` · **Funkce:** `164–170` · **Dekorátory:** ř. 163 · **Původní název:** `test_list_meals`

**Příprava:** `GET /api/v1/meals/` s existujícím `test_meal`.

**Požadovaný assert contract:** Stav 200; odpověď má klíče `items` a `total` a `total ≥ 1`.

**Meze:** Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-7f1f913d4a6f4310"></a>
#### 15. Oblíbená jídla jsou seznam

**ID:** `SYMBOL-7f1f913d4a6f4310` · **Funkce:** `174–177` · **Dekorátory:** ř. 173 · **Původní název:** `test_favorites`

**Příprava:** `GET /api/v1/meals/favorites`.

**Požadovaný assert contract:** Stav 200 a odpověď je seznam.

**Meze:** Obsah seznamu nekontroluje. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-4de07859d1ed123c"></a>
#### 16. Nedávná jídla jsou seznam

**ID:** `SYMBOL-4de07859d1ed123c` · **Funkce:** `181–184` · **Dekorátory:** ř. 180 · **Původní název:** `test_recent`

**Příprava:** `GET /api/v1/meals/recent`.

**Požadovaný assert contract:** Stav 200 a odpověď je seznam.

**Meze:** Obsah seznamu nekontroluje. Případ API bez medicínské hodnoty. Fixture z `conftest.py` se nečetly (viz úvod modulu).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-meals"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_meals.py` · **Umístění:** `1–184` · **Role:** registrační kořen

Pytest modul jako kořen sběru s docstringem „Meal CRUD tests“. Importuje `Meal` a `MealCategory` jen pro typy. Nemá vlastní helpery, konstanty ani `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

## Modul 3: `test_na_pero_2026_10_02.py`

**Zdroj:** `backend/tests/test_na_pero_2026_10_02.py`

Serverový modul B6 (M-014) pokrývá kartu dávky „Na pero“: čistou funkci [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed), pole pro návrh [`na_pero_pro_navrh`](../backend/na-pero-kontrakty.md#symbol-c701df37057a7fb1), hodnotu k uložení [`pen_dose_u_k_ulozeni`](../backend/na-pero-kontrakty.md#symbol-4c360ff0de4e8994), router [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) s požadavkem [`SuggestRequest`](../backend/bolus-router.md#symbol-ffabf1dc182090cb), sloupce modelů [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) a [`UserPenConfig`](../backend/modely.md#symbol-3476bd4bec1dccfc), migraci 0099 a schéma [`PenConfigIn`](../backend/pera-konfigurace-a-podtypy.md#symbol-028a6f15fb068064). Návrh dávky jde v jednom případu přes skutečné [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) nad atrapou DB; serverový IOB nahrazuje [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) místo [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8) a [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6) místo [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d). Modul importuje z `tests/test_bolus_golden.py` atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) a náhradu [`setup_schema`](davka-bolus-golden.md#symbol-dc7b604a93a9ce55) (komentář importu: „fixtures + FakeDb“); jejich popis je na přijaté stránce [golden sady bolusové kalkulačky](davka-bolus-golden.md) a zdroj golden modulu se v tomto balíku znovu nečetl. Dávky a krok pera jsou v U, glykemie v mmol/l, rychlost změny v mmol/l/min, ISF v mmol/l/U. Jediný asynchronní test nemá dekorátor; sběr spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Testy routeru volají korutinu synchronně přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-777f835ace52e49c"></a>
#### 1. Runbook: 5,2 U na pero 5 U

**ID:** `SYMBOL-777f835ace52e49c` · **Funkce:** `39–43` · **Původní název:** `test_runbook_5_2_na_5_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s návrhem 5,2 U, krokem 1,0 U, CGM 8,0 mmol/l, trendem `stable`, IOB 0 U a ISF 1,0 mmol/l/U.

**Požadovaný assert contract:** `(stav, davka_u, dolu) == ("davka", 5.0, False)` (5,0 U), `text == "Na pero: 5 U"` a `poznamka is None`.

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-e25733077651cf1c"></a>
#### 2. Runbook: 5,6 U na pero 6 U

**ID:** `SYMBOL-e25733077651cf1c` · **Funkce:** `46–48` · **Původní název:** `test_runbook_5_6_na_6_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 5,6 U, krokem 1,0 U a stejnými vstupy (CGM 8,0 mmol/l, `stable`, IOB 0 U, ISF 1,0 mmol/l/U).

**Požadovaný assert contract:** `(davka_u, dolu) == (6.0, False)` (6,0 U).

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-273c6b3107ab4a47"></a>
#### 3. Runbook: 5,6 U při CGM 5,8 mmol/l dolů na 5 U

**ID:** `SYMBOL-273c6b3107ab4a47` · **Funkce:** `51–54` · **Původní název:** `test_runbook_5_6_pri_cgm_5_8_dolu_na_5_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 5,6 U, krokem 1,0 U, CGM 5,8 mmol/l, `stable`, IOB 0 U, ISF 1,0 mmol/l/U.

**Požadovaný assert contract:** `(davka_u, dolu, duvody) == (5.0, True, ["cgm_pod_6"])` (5,0 U) a `poznamka == "zaokrouhleno dolů — glykémie pod 6,0"`.

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-33a7c5d87685fdf2"></a>
#### 4. Runbook: 0,4 U na pero 0 U

**ID:** `SYMBOL-33a7c5d87685fdf2` · **Funkce:** `57–60` · **Původní název:** `test_runbook_0_4_na_0_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 0,4 U, krokem 1,0 U a CGM 8,0 mmol/l.

**Požadovaný assert contract:** `(stav, davka_u) == ("nula", 0.0)` (0 U) a `text == "Na pero: 0 U — další inzulin není potřeba."`.

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-2fde7d001a489b89"></a>
#### 5. Runbook: 0,7 U je méně než krok 1 U

**ID:** `SYMBOL-2fde7d001a489b89` · **Funkce:** `63–69` · **Původní název:** `test_runbook_0_7_mene_nez_1_u_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 0,7 U, krokem 1,0 U a CGM 8,0 mmol/l.

**Požadovaný assert contract:** `stav == "mene_nez_krok"`, `davka_u is None`, text začíná „Méně než 1 U“ a obsahuje „pero dá nejméně 1 U“ a „klidně 0“.

**Meze:** Komentář: číslo na pero se vědomě neukazuje. Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-ec64142d9327af95"></a>
#### 6. Runbook: krok 0,5 U, 5,3 U na 5,5 U

**ID:** `SYMBOL-ec64142d9327af95` · **Funkce:** `72–76` · **Původní název:** `test_runbook_krok_0_5_z_5_3_na_5_5_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 5,3 U, krokem 0,5 U a CGM 8,0 mmol/l.

**Požadovaný assert contract:** `davka_u == 5.5` (5,5 U), `text == "Na pero: 5,5 U"` a `krok_u == 0.5` (0,5 U).

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-4c48f81cdc0a529e"></a>
#### 7. Polovina kroku nahoru a přesný násobek

**ID:** `SYMBOL-4c48f81cdc0a529e` · **Funkce:** `81–90` · **Původní název:** `test_polovina_nahoru_a_presny_nasobek_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s CGM 8,0 mmol/l pro řadu návrhů a kroků.

**Požadovaný assert contract:** Krok 1,0 U: 5,5 U ⇒ 6,0 U, 4,5 U ⇒ 5,0 U, 1,0 U ⇒ 1,0 U, 0,5 U a 0,99 U ⇒ `mene_nez_krok`. Krok 0,5 U: 0,5 U ⇒ 0,5 U, 0,7 U ⇒ 0,5 U, 0,49 U ⇒ `nula`.

**Meze:** Komentář: zaokrouhlení není bankéřské (6/4). Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-ebb532ceccf36e57"></a>
#### 8. Dolů při klesání podle trendu i rychlosti

**ID:** `SYMBOL-ebb532ceccf36e57` · **Funkce:** `93–101` · **Původní název:** `test_dolu_klesa_trendem_i_rychlosti_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 5,6 U, krokem 1,0 U, CGM 8,0 mmol/l; trendy `falling`, `fallingFast`, `falling_fast`; potom `stable` s rychlostí −0,04 a −0,03 mmol/l/min.

**Požadovaný assert contract:** Pro tři klesající trendy `(davka_u, duvody) == (5.0, ["klesa"])` (5,0 U). Rychlost −0,04: 5,0 U a `poznamka == "zaokrouhleno dolů — glykémie klesá"`. Rychlost přesně −0,03: 6,0 U.

**Meze:** Komentář: podmínka je ostře menší než −0,03. Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-b0d7dbae72a9b5b3"></a>
#### 9. Dolů, když IOB × ISF přesahuje 3

**ID:** `SYMBOL-b0d7dbae72a9b5b3` · **Funkce:** `104–110` · **Původní název:** `test_dolu_aktivni_inzulin_krat_isf_nad_3_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 5,6 U, krokem 1,0 U, CGM 8,0 mmol/l a dvojicemi IOB/ISF.

**Požadovaný assert contract:** IOB 1,5 U × ISF 2,0 mmol/l/U = 3,0 ⇒ 6,0 U. IOB 1,6 U × 2,0 ⇒ `(5.0, ["aktivni_inzulin"])` (5,0 U). IOB 4,0 U s `isf=None` ⇒ 6,0 U.

**Meze:** Komentář mluví o chybějícím ISF nebo IOB; test zkouší jen chybějící ISF. Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-2a48d61ceb1ca9d8"></a>
#### 10. Více důvodů a přesný násobek bez poznámky

**ID:** `SYMBOL-2a48d61ceb1ca9d8` · **Funkce:** `113–120` · **Původní název:** `test_vice_duvodu_a_dolu_bez_zmeny_cisla_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 5,6 U, krokem 1,0 U, CGM 5,0 mmol/l, `falling`, IOB 2,0 U, ISF 2,0 mmol/l/U; potom 5,0 U s CGM 5,0 mmol/l.

**Požadovaný assert contract:** První volání: `duvody == ["cgm_pod_6", "klesa", "aktivni_inzulin"]` a poznámka spojuje všechny tři důvody. Druhé: `(davka_u, dolu, poznamka) == (5.0, False, None)`.

**Meze:** Komentář říká, že u přesného násobku se důvody zjistí; test seznam důvodů u druhého volání nekontroluje. Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-e648facbb0d9ae7b"></a>
#### 11. Neplatný vstup nedá řádek, neplatný krok dá 1,0 U

**ID:** `SYMBOL-e648facbb0d9ae7b` · **Funkce:** `123–129` · **Původní název:** `test_neplatny_vstup_bez_radku_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s návrhy `None`, NaN, nekonečno, −0,1 a textem `"5"`; potom 5,3 U s krokem `None`, 0 a NaN.

**Požadovaný assert contract:** Pro neplatné návrhy vrací `None`. Pro neplatný krok je `krok_u == 1.0` (1,0 U).

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-e854f326ddd4aadd"></a>
#### 12. Anglické texty

**ID:** `SYMBOL-e854f326ddd4aadd` · **Funkce:** `132–136` · **Původní název:** `test_anglicke_texty_2026_10_02`

**Příprava:** [`na_pero`](../backend/na-pero-helper.md#symbol-a40a0955333a1fed) s 5,3 U, krokem 0,5 U, CGM 5,5 mmol/l a `locale="en"`; potom 0,7 U s krokem 1,0 U anglicky.

**Požadovaný assert contract:** `text == "On the pen: 5 U"`, `poznamka == "rounded down — glucose below 6.0"` a druhý text začíná „Less than 1 U“.

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-83481ab28b3b946d"></a>
#### 13. Pole pro návrh nemění návrh

**ID:** `SYMBOL-83481ab28b3b946d` · **Funkce:** `153–164` · **Původní název:** `test_pole_pro_navrh_nemeni_navrh_2026_10_02`

**Příprava:** Návrh z `_navrh()` (5,6 U, z historie 5,6 U, z gramů 4,3 U) a [`na_pero_pro_navrh`](../backend/na-pero-kontrakty.md#symbol-c701df37057a7fb1) s krokem `None`, CGM 8,0 mmol/l, `stable`, rychlostí 0.

**Požadovaný assert contract:** JSON návrhu je beze změny a `suggested_dose == 5.6` (5,6 U). `krok_u == 1.0`, `krok_z_pozadavku is False`, řádky `navrh` 6,0 U, `z_historie` 6,0 U a `z_gramu` 4,0 U; [`pen_dose_u_k_ulozeni`](../backend/na-pero-kontrakty.md#symbol-4c360ff0de4e8994) vrací 6,0 U.

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-9fd882cd3865b132"></a>
#### 14. Kdy se pole „Na pero“ neukáže

**ID:** `SYMBOL-9fd882cd3865b132` · **Funkce:** `167–180` · **Původní název:** `test_pole_pro_navrh_kdy_se_neukaze_2026_10_02`

**Příprava:** [`na_pero_pro_navrh`](../backend/na-pero-kontrakty.md#symbol-c701df37057a7fb1) s krokem 1,0 U, CGM 8,0 mmol/l, `stable`, rychlostí 0 nad variantami `_navrh`.

**Požadovaný assert contract:** Při `eat_carbs_instead` nebo `iob_authority_uncertain` vrací `None`. Při 0,0 U na stropu IOB (`iob_strop.na_strope`) je `navrh is None`, hodnota k uložení `None` a `z_gramu` 4,0 U. Při 0,7 U je `navrh.stav == "mene_nez_krok"` a [`pen_dose_u_k_ulozeni`](../backend/na-pero-kontrakty.md#symbol-4c360ff0de4e8994) vrací `None`; pro `None` vstup také `None`.

**Meze:** Komentář: v DB má zůstat NULL, ne tichá 0; uložení do DB test nevolá. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-bc6cec9bffcbaa17"></a>
#### 15. Golden #1 přes `suggest_dose`: číslo návrhu beze změny

**ID:** `SYMBOL-bc6cec9bffcbaa17` · **Funkce:** `199–225` · **Původní název:** `test_na_pero_nemeni_suggested_dose_golden_2026_10_02`

**Příprava:** `monkeypatch` dosadí [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6) a [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60)(1.5). [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) nad `_midi_db()` pro jídlo 10, 1,0 porce, CGM 8,0 mmol/l, IOB 1,5 U, `stable`, rychlost 0 a čerstvé CGM. Potom [`na_pero_pro_navrh`](../backend/na-pero-kontrakty.md#symbol-c701df37057a7fb1) s krokem 1,0 U a 0,5 U a s klesajícím trendem a rychlostí −0,05 mmol/l/min.

**Požadovaný assert contract:** Odpověď zůstává rovná hluboké kopii pořízené hned po `suggest_dose`, tedy před voláními `na_pero_pro_navrh` (kontrola dvakrát), `suggested_dose == 5.5` (5,5 U) a první přidaný řádek DB má 5,5 U. Na pero s krokem 1 U: 6,0 U, s krokem 0,5 U: 5,5 U, při klesání: 5,0 U.

**Meze:** Docstring: IOB 1,5 U × ISF 2,0 mmol/l/U = 3,0 mmol/l ⇒ ne dolů. Hodnotu 5,5 U test bere jako golden literál, výpočet ji zde nehodnotí. Asynchronní bez dekorátoru (viz úvod modulu). Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-be5e967a826a5979"></a>
#### 16. Router přidá „Na pero“ a uloží `pen_dose_u`

**ID:** `SYMBOL-be5e967a826a5979` · **Funkce:** `257–300` · **Původní název:** `test_router_prida_na_pero_a_ulozi_pen_dose_2026_10_02`

**Příprava:** Náhrada `suggest_dose` vrací kopii `_navrh(suggested_dose=5.3)` (z historie 5,3 U), náhrada upozornění vrací `[]`; [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) přes `asyncio.run` s `pen_step_u=0.5`, CGM 8,0 mmol/l, uživatelem 7 a atrapou `_RouterDb`.

**Požadovaný assert contract:** `suggested_dose == 5.3` (5,3 U), `na_pero.krok_u == 0.5`, `na_pero.navrh.davka_u == 5.5` (5,5 U). Právě jeden dotaz `UPDATE bolus_suggestions` se sloupcem `pen_dose_u` a parametry 5,5, 42 a 7. `historie_nabidka.meal_id_chybi is True`, `meal_not_found is False`; po odebrání šesti nových polí je JSON odpovědi shodný s původním návrhem.

**Meze:** Komentáře U2-1 C a U12 vysvětlují pozdější přidání polí `historie_nabidka` a `meal_not_found`. Vazba: [CALC-NA-PERO](../../medicina/davka.md), [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-515a849efc8970dc"></a>
#### 17. Chyba „Na pero“ neshodí návrh

**ID:** `SYMBOL-515a849efc8970dc` · **Funkce:** `303–324` · **Původní název:** `test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02`

**Příprava:** Náhrady `suggest_dose` (vrací `_navrh()`), upozornění (`[]`) a [`na_pero_pro_navrh`](../backend/na-pero-kontrakty.md#symbol-c701df37057a7fb1) (`_boom` vyhodí `RuntimeError`); router přes `asyncio.run`.

**Požadovaný assert contract:** `suggested_dose == 5.6` (5,6 U), `na_pero is None` a mezi dotazy není žádný `UPDATE`.

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-35fd77c75741d952"></a>
#### 18. Validace kroku pera v požadavku

**ID:** `SYMBOL-35fd77c75741d952` · **Funkce:** `327–336` · **Původní název:** `test_suggest_request_pen_step_2026_10_02`

**Příprava:** [`SuggestRequest`](../backend/bolus-router.md#symbol-ffabf1dc182090cb) s `meal_id=1`, CGM 8,0 mmol/l a různými `pen_step_u`.

**Požadovaný assert contract:** Bez kroku `pen_step_u is None`, krok 0,5 U zůstane 0,5; hodnoty 0, −1, 10 a NaN vyvolají `ValidationError`.

**Meze:** Vazba: [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-9ada29c0a806f8ad"></a>
#### 19. Sloupce a migrace 0099

**ID:** `SYMBOL-9ada29c0a806f8ad` · **Funkce:** `341–354` · **Původní název:** `test_sloupce_a_migrace_0099_2026_10_02`

**Příprava:** Modely [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) a [`UserPenConfig`](../backend/modely.md#symbol-3476bd4bec1dccfc); soubor `migrations/versions/0099_na_pero.py` načtený přes `importlib`.

**Požadovaný assert contract:** Sloupce `pen_dose_u` a `dose_step_u` jsou nullable; migrace má `revision` 0099 a `down_revision` 0098 a `_SLOUPCE` přidává přesně dvojice (`bolus_suggestions`, `pen_dose_u`) a (`user_pen_configs`, `dose_step_u`).

**Meze:** Bez vazby na CALC: kontrola struktury nebo textu bez medicínské hodnoty. Obsah migrace se zde nečetl.

<a id="symbol-717b31b88eb00dc1"></a>
#### 20. Starý klient při záloze per krok nepřepíše

**ID:** `SYMBOL-717b31b88eb00dc1` · **Funkce:** `357–363` · **Původní název:** `test_zaloha_per_stary_klient_krok_neprepise_2026_10_02`

**Příprava:** [`PenConfigIn`](../backend/pera-konfigurace-a-podtypy.md#symbol-028a6f15fb068064) s `pen_id="X1"` bez kroku a s `dose_step_u=0.5`.

**Požadovaný assert contract:** Bez kroku není `dose_step_u` v `model_fields_set`; s krokem v něm je a má hodnotu 0,5.

**Meze:** Bez vazby na CALC: kontrola struktury nebo textu bez medicínské hodnoty. Že router pole mimo `model_fields_set` nepřepíše, test nevolá.

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-na-pero-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_na_pero_2026_10_02.py` · **Umístění:** `1–363` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje B6 (medicínský audit 2026-10, M-014) a NOC-OTAZKY A13 („Na pero“ je jen zobrazení vedle přesného čísla) a tvrdí, že modul `services.na_pero`, pole `na_pero`, `SuggestRequest.pen_step_u`, sloupce a migrace 0099 před B6 neexistovaly („Dnes spadne → po opravě projde“); to je historické tvrzení, ne zde provedený běh. Věta „Golden testy běží beze změny“ je projektové tvrzení. Importuje `asyncio`, `copy`, `importlib.util`, `json`, `Path`, `SimpleNamespace`, `mps`, `bcs`, `na_pero` jako `np_` a atrapy golden modulu. Nemá konstanty modulu ani `pytestmark`. Jediný asynchronní test nemá dekorátor; sběr spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Testy routeru volají korutinu synchronně přes `asyncio.run`.

<a id="symbol-902a14d557dda334"></a>
#### `_navrh`

**ID:** `SYMBOL-902a14d557dda334` · **Umístění:** `141–150` · **Role:** pomocná definice

Vrátí slovník návrhu: `suggestion_id` 42, `suggested_dose` 5,6 U, `primary_source` `midi`, z historie 5,6 U (`high`), z gramů 4,3 U s ICR 10 g/U, rozpis IOB 0 U, ISF 1,0 mmol/l/U a korekce 1,0 U, `iob_strop` `None`; klíčová slova hodnoty přepíší. Vazba: [CALC-NA-PERO](../../medicina/davka.md). Použití: 4 z 20 případů modulu ([`test_pole_pro_navrh_nemeni_navrh_2026_10_02`](#symbol-83481ab28b3b946d), [`test_pole_pro_navrh_kdy_se_neukaze_2026_10_02`](#symbol-9fd882cd3865b132), [`test_router_prida_na_pero_a_ulozi_pen_dose_2026_10_02`](#symbol-be5e967a826a5979), [`test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02`](#symbol-515a849efc8970dc)).

<a id="symbol-a03dde5d03d4efb6"></a>
#### `_midi_db`

**ID:** `SYMBOL-a03dde5d03d4efb6` · **Umístění:** `185–196` · **Role:** pomocná definice

[`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se sedmi výsledky [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) v pořadí podle komentářů: smíšený inzulin 0, pět protokolů s bolusem 6,0 U `this_meal`, profil [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) (komentář: ISF 2,0 mmol/l/U, cíl 6,0 mmol/l), sonda IOB 0, TDD prázdné, G10 0 a prázdná historie. Vazba: [CALC-DAVKA](../../medicina/davka.md). Použití: 1 z 20 případů modulu ([`test_na_pero_nemeni_suggested_dose_golden_2026_10_02`](#symbol-bc6cec9bffcbaa17)).

<a id="symbol-81ab9a8790b1802d"></a>
#### `_Res`

**ID:** `SYMBOL-81ab9a8790b1802d` · **Umístění:** `230–238` · **Role:** pomocná definice

Atrapa výsledku dotazu routeru: drží hodnotu pro `scalar_one_or_none`, `fetchone` vrací vždy `None`. Použití: v definici [`_RouterDb`](#symbol-e1c241ff4e7c6caa).

<a id="symbol-32be176cc8d6d62e"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-32be176cc8d6d62e` · **Umístění:** `231–232` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-81ab9a8790b1802d)

Uloží hodnotu `v` (výchozí `None`). Volá se při vytvoření `_Res` v `_RouterDb.execute`.

<a id="symbol-1022377c4be0760b"></a>
#### `_Res.scalar_one_or_none`

**ID:** `SYMBOL-1022377c4be0760b` · **Umístění:** `234–235` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-81ab9a8790b1802d)

Vrátí uloženou hodnotu. Test ji sám nevolá; volá ji router přes atrapu.

<a id="symbol-81379261a49a02b2"></a>
#### `_Res.fetchone`

**ID:** `SYMBOL-81379261a49a02b2` · **Umístění:** `237–238` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-81ab9a8790b1802d)

Vrátí `None`. Test ji sám nevolá.

<a id="symbol-e1c241ff4e7c6caa"></a>
#### `_RouterDb`

**ID:** `SYMBOL-e1c241ff4e7c6caa` · **Umístění:** `241–254` · **Role:** pomocná definice

Atrapa session routeru: zaznamenává dotazy do `dotazy` a počítá `commity`. Použití: 2 z 20 případů modulu ([`test_router_prida_na_pero_a_ulozi_pen_dose_2026_10_02`](#symbol-be5e967a826a5979), [`test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02`](#symbol-515a849efc8970dc)).

<a id="symbol-8e9cdf16ac3e76a6"></a>
#### `_RouterDb.__init__`

**ID:** `SYMBOL-8e9cdf16ac3e76a6` · **Umístění:** `242–244` · **Role:** pomocná definice · **Vlastník:** [`_RouterDb`](#symbol-e1c241ff4e7c6caa)

Nastaví prázdný seznam `dotazy` a `commity` 0.

<a id="symbol-1312d54f0aa52ff0"></a>
#### `_RouterDb.execute`

**ID:** `SYMBOL-1312d54f0aa52ff0` · **Umístění:** `246–248` · **Role:** pomocná definice · **Vlastník:** [`_RouterDb`](#symbol-e1c241ff4e7c6caa)

Přidá dotaz do `dotazy` a vrátí `_Res(None)`. Volá ji router; případy pak čtou `db.dotazy`.

<a id="symbol-1892eab76990764c"></a>
#### `_RouterDb.commit`

**ID:** `SYMBOL-1892eab76990764c` · **Umístění:** `250–251` · **Role:** pomocná definice · **Vlastník:** [`_RouterDb`](#symbol-e1c241ff4e7c6caa)

Zvýší `commity` o 1. Případy počet commitů neasertují.

<a id="symbol-fcca13e1ed126068"></a>
#### `_RouterDb.rollback`

**ID:** `SYMBOL-fcca13e1ed126068` · **Umístění:** `253–254` · **Role:** pomocná definice · **Vlastník:** [`_RouterDb`](#symbol-e1c241ff4e7c6caa)

Nedělá nic.

<a id="symbol-afa748fcea66c244"></a>
#### `test_router_prida_na_pero_a_ulozi_pen_dose_2026_10_02._fake_suggest`

**ID:** `SYMBOL-afa748fcea66c244` · **Umístění:** `264–265` · **Role:** pomocná definice · **Vlastník:** [`test_router_prida_na_pero_a_ulozi_pen_dose_2026_10_02`](#symbol-be5e967a826a5979)

Náhrada `suggest_dose`: vrátí hlubokou kopii připraveného návrhu `vraceno`. Použití: uvnitř vlastníka na ř. 270.

<a id="symbol-404366343a61dfaf"></a>
#### `test_router_prida_na_pero_a_ulozi_pen_dose_2026_10_02._fake_upoz`

**ID:** `SYMBOL-404366343a61dfaf` · **Umístění:** `267–268` · **Role:** pomocná definice · **Vlastník:** [`test_router_prida_na_pero_a_ulozi_pen_dose_2026_10_02`](#symbol-be5e967a826a5979)

Náhrada `upozorneni_pro_navrh`: vrátí prázdný seznam. Použití: uvnitř vlastníka na ř. 271.

<a id="symbol-a4c7bd5b6ec43426"></a>
#### `test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02._fake_suggest`

**ID:** `SYMBOL-a4c7bd5b6ec43426` · **Umístění:** `306–307` · **Role:** pomocná definice · **Vlastník:** [`test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02`](#symbol-515a849efc8970dc)

Náhrada `suggest_dose`: vrátí nový `_navrh()`. Použití: uvnitř vlastníka na ř. 315.

<a id="symbol-7449ac600584d93c"></a>
#### `test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02._fake_upoz`

**ID:** `SYMBOL-7449ac600584d93c` · **Umístění:** `309–310` · **Role:** pomocná definice · **Vlastník:** [`test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02`](#symbol-515a849efc8970dc)

Náhrada `upozorneni_pro_navrh`: vrátí prázdný seznam. Použití: uvnitř vlastníka na ř. 316.

<a id="symbol-0d008b17c70820eb"></a>
#### `test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02._boom`

**ID:** `SYMBOL-0d008b17c70820eb` · **Umístění:** `312–313` · **Role:** pomocná definice · **Vlastník:** [`test_router_chyba_na_pero_nesmi_shodit_navrh_2026_10_02`](#symbol-515a849efc8970dc)

Náhrada `na_pero_pro_navrh`: vyhodí `RuntimeError("na pero selhalo")`. Použití: uvnitř vlastníka na ř. 317.

## Modul 4: `test_nabeh_inzulinu_2026_10_02.py`

**Zdroj:** `backend/tests/test_nabeh_inzulinu_2026_10_02.py`

Serverový modul B30.2 fáze 1 (O6, NOC-OTAZKY B29 a B30) hlídá odhad doby náběhu inzulinu z vlastních dat nanečisto: výběr čistých korekcí [`ciste_korekce`](../backend/iob-nabeh.md#symbol-5a31389d38b0a0ce), fit vrcholu [`fit_peak`](../backend/iob-nabeh.md#symbol-3c5bb4c5837a7dbe) nad mediány [`mediany`](../backend/iob-nabeh.md#symbol-0560df545510da36) a podíly [`podily_maxima`](../backend/iob-nabeh.md#symbol-b0aa8c0a7c5a754b), model [`model_podil`](../backend/iob-nabeh.md#symbol-86850809e9e7fbb5), mřížku [`mrizka_peaku`](../backend/iob-nabeh.md#symbol-c4543cf90c17ea63), bootstrap [`bootstrap_po_dnech`](../backend/iob-nabeh.md#symbol-285c9b16058da131), návrh [`navrh_podle_runbooku`](../backend/iob-nabeh.md#symbol-1f6126f8c9ac74e5), souhrn [`odhad_nabehu`](../backend/iob-nabeh.md#symbol-055cea2f93832d52) s výsledkem [`OdhadNabehu`](../backend/iob-nabeh.md#symbol-05f48fae08c6bc17), popis pro mobil [`popis_radku`](../backend/iob-nabeh.md#symbol-c3d1de882582280f) a skript [`prepocet`](../backend/iob-nabeh.md#symbol-38835ad4e80d6092) / [`main`](../backend/iob-nabeh.md#symbol-05ee8a93bb8f7d59). Modelová data vznikají z [`_iob_fraction_biexp`](../backend/iob-timeline.md#symbol-fccde6af6cf45ddb), takže fit porovnává dvě cesty se stejným vzorcem. Vrchol (peak), DIA, náběh a krok jsou v minutách, glykemie v mmol/l, dávky v U, ISF v mmol/l/U. Konstanty `BACKEND` (ř. 34) a `T0` = 1. 6. 2026 9:00 UTC (ř. 35) nemají vlastní identitu. Docstring uvádí „Testy BEZ databáze (`--noconftest`)“ jako projektový pokyn. Modul nemá asynchronní testy; korutiny skriptu volá přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-87ec53a413cbe25c"></a>
#### 1. Modelová data: fit najde známý náběh 45 min

**ID:** `SYMBOL-87ec53a413cbe25c` · **Funkce:** `75–87` · **Původní název:** `test_nabeh_modelova_data_fit_najde_znamy_nabeh_2026_10_02`

**Příprava:** `_sada(20, 20, peak=45, sum_=0.05)`; [`odhad_nabehu`](../backend/iob-nabeh.md#symbol-055cea2f93832d52) pro `novorapid`, DIA 300 min, dnešní vrchol 75 min, zdroj `migrace`, 300 iterací.

**Požadovaný assert contract:** `nabeh_fit_min == 45` (45 min) a leží v intervalu; `stav == STAV_NAVRH`, `navrh_min == 65` (65 min, krok nejvýš 10 min od 75), `duvod == "rychlejsi_nabeh"`, 20 korekcí a 20 dní.

**Meze:** Data vznikla stejným modelem, který fit hledá; dokládá shodu dvou cest, ne klinickou správnost. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-3ee7b3628538e345"></a>
#### 2. Fit bez šumu přesně (parametrizace 40, 60, 90 min)

**ID:** `SYMBOL-3ee7b3628538e345` · **Funkce:** `91–94` · **Dekorátory:** ř. 90 · **Původní název:** `test_nabeh_fit_bez_sumu_presne_2026_10_02`

**Příprava:** Parametrizace `peak` 40, 60 a 90 min; `_sada(16, 16, peak, dia=360)`, mediány, podíly maxima.

**Požadovaný assert contract:** [`fit_peak`](../backend/iob-nabeh.md#symbol-3c5bb4c5837a7dbe) s DIA 360 min vrací jako první prvek zadaný vrchol.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-d772730f2f239419"></a>
#### 3. Zkušební podíly z dotazu 2b ⇒ fit 50 min

**ID:** `SYMBOL-d772730f2f239419` · **Funkce:** `97–101` · **Původní název:** `test_nabeh_data_majitele_z_dotazu_2b_2026_10_02`

**Příprava:** Zkušební podíly maxima {30: 0,09, 60: 0,44, 90: 0,73, 120: 0,82, 150: 1,0} (minuty: podíl).

**Požadovaný assert contract:** [`fit_peak`](../backend/iob-nabeh.md#symbol-3c5bb4c5837a7dbe) s DIA 300 min vrací 50 min.

**Meze:** Docstring: rychleji než dnešních 75 min, runbook čekal asi 40 min. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-b55a03ca96423ef1"></a>
#### 4. Model fitu je stejná funkce jako IOB

**ID:** `SYMBOL-b55a03ca96423ef1` · **Funkce:** `104–109` · **Původní název:** `test_nabeh_model_je_stejna_funkce_jako_iob_2026_10_02`

**Příprava:** Časy `nab.CASY_FITU`, DIA 300 min, vrchol 75 min.

**Požadovaný assert contract:** [`model_podil`](../backend/iob-nabeh.md#symbol-86850809e9e7fbb5) se pro každý čas přesně rovná `(1 − biexp(t)) / (1 − biexp(150))` z [`_iob_fraction_biexp`](../backend/iob-timeline.md#symbol-fccde6af6cf45ddb); v čase 150 min je přibližně 1,0.

**Meze:** Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-e940f06f4f9b54e3"></a>
#### 5. Mřížka vrcholů po 5 min a mez A5

**ID:** `SYMBOL-e940f06f4f9b54e3` · **Funkce:** `112–115` · **Původní název:** `test_nabeh_mrizka_5_min_a_a5_2026_10_02`

**Příprava:** [`mrizka_peaku`](../backend/iob-nabeh.md#symbol-c4543cf90c17ea63) pro DIA 240 a 360 min.

**Požadovaný assert contract:** Pro DIA 240 min začíná 25 min, končí 115 min a krok je 5 min; pro DIA 360 min končí 150 min.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-3219d26cf1c42d56"></a>
#### 6. Málo korekcí ⇒ „nevím“, ne nula

**ID:** `SYMBOL-3219d26cf1c42d56` · **Funkce:** `122–128` · **Původní název:** `test_nabeh_malo_dat_nevim_ne_nula_2026_10_02`

**Příprava:** `_sada(10, 10, peak=45)`, [`odhad_nabehu`](../backend/iob-nabeh.md#symbol-055cea2f93832d52) s DIA 300 min, dnes 75 min, 50 iterací.

**Požadovaný assert contract:** `stav == STAV_MALO_DAT`, `duvod == "malo_korekci"`, fit, návrh i oba konce intervalu `None` a `n_korekci == 10`.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-d3dbe8c46197197b"></a>
#### 7. Málo různých dní ⇒ „nevím“

**ID:** `SYMBOL-d3dbe8c46197197b` · **Funkce:** `131–135` · **Původní název:** `test_nabeh_malo_ruznych_dni_2026_10_02`

**Příprava:** `_sada(20, 5, peak=45)` (20 korekcí v 5 dnech), DIA 300 min, dnes 75 min.

**Požadovaný assert contract:** `stav == STAV_MALO_DAT`, `duvod == "malo_dni"`, `navrh_min is None`.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-1a8ed2378df60adf"></a>
#### 8. Bez korekcí ⇒ „nevím“

**ID:** `SYMBOL-1a8ed2378df60adf` · **Funkce:** `138–141` · **Původní název:** `test_nabeh_bez_korekci_nevim_2026_10_02`

**Příprava:** [`odhad_nabehu`](../backend/iob-nabeh.md#symbol-055cea2f93832d52) s prázdným seznamem, `fiasp`, DIA 240 min, dnes 55 min.

**Požadovaný assert contract:** `stav == STAV_MALO_DAT`, `n_korekci == 0` a v křivce je každý `median_pokles_na_u` `None`.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-bef383c8a74cf9f1"></a>
#### 9. Bez poklesu glykemie ⇒ „nevím“

**ID:** `SYMBOL-bef383c8a74cf9f1` · **Funkce:** `144–151` · **Původní název:** `test_nabeh_bez_poklesu_nevim_2026_10_02`

**Příprava:** `_sada(20, 20, peak=45)` přepsaná na nulové poklesy ve všech časech fitu (nové objekty [`Korekce`](../backend/iob-nabeh.md#symbol-eaf645e5070b9f02)).

**Požadovaný assert contract:** `stav == STAV_NEVIM`, `duvod == "bez_poklesu"`, fit a návrh `None`.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-f567cbd70a626efe"></a>
#### 10. Bootstrap: stejný seed, širší interval se šumem

**ID:** `SYMBOL-f567cbd70a626efe` · **Funkce:** `158–168` · **Původní název:** `test_nabeh_bootstrap_interval_deterministicky_a_sirsi_se_sumem_2026_10_02`

**Příprava:** Sada s vrcholem 60 min a šumem 0,02 mmol/l a druhá se šumem 0,6 mmol/l (seed 11); [`bootstrap_po_dnech`](../backend/iob-nabeh.md#symbol-285c9b16058da131) s DIA 300 min, 200 iterací, seed 5.

**Požadovaný assert contract:** Dva běhy se stejným seedem dají stejný výsledek; platných iterací 200; interval čisté sady obsahuje 60 min; interval zašuměné sady je širší.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-e2235985c36e02ff"></a>
#### 11. Bootstrap po celých dnech

**ID:** `SYMBOL-e2235985c36e02ff` · **Funkce:** `171–180` · **Původní název:** `test_nabeh_bootstrap_losuje_cele_dny_2026_10_02`

**Příprava:** `_sada(20, 10, peak=60)`: dvě korekce na den; [`bootstrap_po_dnech`](../backend/iob-nabeh.md#symbol-285c9b16058da131) se 100 iteracemi.

**Požadovaný assert contract:** Každý den má právě 2 korekce; platných iterací 100 a interval je bod 60–60 min.

**Meze:** Docstring tvrdí, že korekce jednoho dne jdou do vzorku vždy spolu; test to ověřuje jen nepřímo (bez šumu je interval bod). Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-5b4f97ee92cadbaa"></a>
#### 12. Interval pokrývá dnešní hodnotu ⇒ beze změny

**ID:** `SYMBOL-5b4f97ee92cadbaa` · **Funkce:** `183–187` · **Původní název:** `test_nabeh_interval_pokryva_dnesni_beze_zmeny_2026_10_02`

**Příprava:** `_sada(20, 20, peak=75, sum_=0.05)`, DIA 300 min, dnes 75 min, 200 iterací.

**Požadovaný assert contract:** `stav == STAV_BEZE_ZMENY`, `duvod == "interval_pokryva_dnesni"`, `navrh_min is None`.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-da43541007ea00ff"></a>
#### 13. Návrh v mezích oref0 a s krokem nejvýš 10 min

**ID:** `SYMBOL-da43541007ea00ff` · **Funkce:** `194–206` · **Původní název:** `test_nabeh_navrh_v_mezich_oref0_a_krok_max_10_min_2026_10_02`

**Příprava:** [`navrh_podle_runbooku`](../backend/iob-nabeh.md#symbol-1f6126f8c9ac74e5) s podtypem, DIA, dnešním vrcholem, fitem a intervalem (vše v minutách).

**Požadovaný assert contract:** Fiasp DIA 360, dnes 40, fit 25 ⇒ (35, `STAV_NAVRH`). NovoRapid DIA 300, dnes 75, fit 30 ⇒ 65. NovoRapid DIA 360, dnes 75, fit 140 ⇒ (85, `STAV_NAVRH`, `pomalejsi_nabeh`). DIA 240, dnes 110, fit 150 ⇒ 115. Fiasp dnes 35, fit 25 ⇒ (`STAV_BEZE_ZMENY`, `mez_oref0`).

**Meze:** Meze 35, 50, 120 a 115 min uvádějí jen komentáře testu; hodnoty mezí v produkci se zde nečetly. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-434469d772117f52"></a>
#### 14. Ruční nastavení se jen označí

**ID:** `SYMBOL-434469d772117f52` · **Funkce:** `209–223` · **Původní název:** `test_nabeh_rucni_nastaveni_jen_ukaze_2026_10_02`

**Příprava:** `_sada(20, 20, peak=45, sum_=0.05)`; [`odhad_nabehu`](../backend/iob-nabeh.md#symbol-055cea2f93832d52) se zdrojem nastavení `uzivatel`, `migrace` a `vychozi_v1`.

**Požadovaný assert contract:** `detail["rucni_nastaveni"]` je `True` pro `uzivatel` i `migrace` a `False` pro `vychozi_v1`.

**Meze:** Komentář R6 (OPR-2, 3. 10. 2026) uvádí, že `migrace` je nově ruční (dřív `False`). Že se nic nepřepíše, test neověřuje. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-d0c28e2554396671"></a>
#### 15. Čisté korekce přesně podle dotazu 2b

**ID:** `SYMBOL-d0c28e2554396671` · **Funkce:** `235–268` · **Původní název:** `test_ciste_korekce_podle_dotazu_2b_2026_10_02`

**Příprava:** Dvanáct dávek [`Davka`](../backend/iob-nabeh.md#symbol-9c5f2fbbd16fa463) v různých dnech od `T0` (2,0 U; výjimky 0,4 U, 20,5 U, 1,0 U k jídlu), dvě jídla, jedna záchrana a rovné CGM 10,0 mmol/l (u dávky 9 jen 6,9 mmol/l) přes `_cgm_rovne`; [`ciste_korekce`](../backend/iob-nabeh.md#symbol-5a31389d38b0a0ce).

**Požadovaný assert contract:** Čisté jsou jen dávky 1, 10 a 12. Počty: `jidlo_3h_pred` 1, `zachrana_3h_pred` 1, `start_pod_limitem` 1, `jina_davka_4h_pred` aspoň 1. Dávka 12 (jídlo v 70. min) má `cisty_min == 70`, poklesy v 30 a 60 min 0,0 mmol/l a v 90 a 150 min `None`.

**Meze:** Komentáře u jednotlivých dávek (pod 0,5 U, nad 20 U, jídlo 3 h před, dávka 4 h před) popisují záměr; test kontroluje jen výsledné ID a uvedené počty. Bez vazby na konkrétní pravidlo CALC; vazba na IOB je tematická. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-080d0067b31a979a"></a>
#### 16. Bez CGM před korekcí korekce vypadne

**ID:** `SYMBOL-080d0067b31a979a` · **Funkce:** `271–274` · **Původní název:** `test_bez_cgm_pred_korekce_vypadne_2026_10_02`

**Příprava:** Jedna dávka 2,0 U v `T0` a CGM až od 5. min.

**Požadovaný assert contract:** Čistých korekcí je 0 a `bez_cgm_pred == 1`.

**Meze:** Bez vazby na CALC: brána dostupnosti dat.

<a id="symbol-5acbd9853f714023"></a>
#### 17. Chybějící CGM v čase je `None`, ne nula

**ID:** `SYMBOL-5acbd9853f714023` · **Funkce:** `277–281` · **Původní název:** `test_chybi_cgm_v_case_je_none_ne_nula_2026_10_02`

**Příprava:** Jedna dávka 2,0 U a rovné CGM bez bodů mezi 75. a 105. min.

**Požadovaný assert contract:** Pokles v 90 min je `None`, v 60 min 0,0 mmol/l.

**Meze:** Bez vazby na CALC: brána dostupnosti dat (DK11).

<a id="symbol-46d5e9148b9d84e9"></a>
#### 18. Jeden senzor na korekci, body se nemíchají

**ID:** `SYMBOL-46d5e9148b9d84e9` · **Funkce:** `284–298` · **Původní název:** `test_nabeh_jeden_senzor_nemicha_body_2026_10_02`

**Příprava:** Řídká data `dexcom_share` 10,0 mmol/l (každý třetí bod) a hustá `libre_linkup` o 1,0 mmol/l nižší; [`ciste_korekce`](../backend/iob-nabeh.md#symbol-5a31389d38b0a0ce) s prioritou `dexcom_share`, bez priority a s prioritou bez bodu před startem.

**Požadovaný assert contract:** S prioritou senzor `dexcom_share` a start 10,0 mmol/l; bez priority `libre_linkup` a start 9,0 mmol/l; prioritní bez startu ⇒ `libre_linkup`.

**Meze:** Bez vazby na CALC: výběr senzoru.

<a id="symbol-a8177c422cd77fb0"></a>
#### 19. Náběh zvlášť pro každý inzulin

**ID:** `SYMBOL-a8177c422cd77fb0` · **Funkce:** `301–311` · **Původní název:** `test_nabeh_zvlast_pro_kazdy_inzulin_2026_10_02`

**Příprava:** 16 korekcí `fiasp` s vrcholem 45 min a 16 korekcí `novorapid` s vrcholem 90 min a DIA 360 min (posunuté ID); [`podle_subtypu`](../backend/iob-nabeh.md#symbol-1d27da051b52bd54) a dva odhady.

**Požadovaný assert contract:** Skupiny jsou přesně `fiasp` a `novorapid`; fit 45 min a 90 min.

**Meze:** Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-eb18b2a47a0f2fb4"></a>
#### 20. Rychlý inzulin podle dotazu 2b

**ID:** `SYMBOL-eb18b2a47a0f2fb4` · **Funkce:** `314–316` · **Původní název:** `test_rychly_inzulin_podle_2b_2026_10_02`

**Příprava:** [`je_rychla_2b`](../backend/iob-nabeh.md#symbol-0b1e7babd0275e4d) s `rapid`, `Lyumjev`, `long` a `None`.

**Požadovaný assert contract:** `rapid` a `Lyumjev` jsou rychlé; `long` a `None` nejsou.

**Meze:** Bez vazby na CALC: kontrola struktury nebo textu bez medicínské hodnoty.

<a id="symbol-20ff2c6559f0f9a8"></a>
#### 21. Přepočet náběhu nemění nastavení ani IOB

**ID:** `SYMBOL-20ff2c6559f0f9a8` · **Funkce:** `358–395` · **Původní název:** `test_vypocet_nabehu_nemeni_nastaveni_ani_iob_2026_10_02`

**Příprava:** Kopie `INSULIN_SUBTYPE_PARAMS` a `ip.SABLONA_V1`; IOB jedné dávky 3,0 U v 90. min přes [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) bez parametrů a s [`parametry_pred_b7`](../backend/iob-parametry.md#symbol-09a3dcbf0ea52bf8). Skript [`prepocet`](../backend/iob-nabeh.md#symbol-38835ad4e80d6092) přes `asyncio.run` s `_FakeSession`, uživatelem 1, 60 dny, 50 iteracemi a vnořenou `nacti` (data z `_data_uzivatele`), jednou nanečisto a jednou s `apply`.

**Požadovaný assert contract:** Oba běhy: první odhad má fit 45 min. S `apply` jsou přidané objekty jen [`IobNabehOdhad`](../backend/modely.md#symbol-e7ab7a6d13743ce3) a první má DIA 300 min a aktuální vrchol 75 min. Nanečisto nic nepřidá a `flush` se nevolá. Parametry, šablona i obě hodnoty IOB jsou po bězích shodné s hodnotami před nimi.

**Meze:** Docstring mluví i o tabulkách; test porovnává jen uvedené struktury a IOB, DB nemá. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-00de5cbbe28f7d1f"></a>
#### 22. Statická pojistka: kód náběhu nezapisuje nastavení

**ID:** `SYMBOL-00de5cbbe28f7d1f` · **Funkce:** `398–414` · **Původní název:** `test_kod_nabehu_nezapisuje_nastaveni_ani_nesaha_na_vypocet_2026_10_02`

**Příprava:** Text souborů `services/iob_nabeh.py` a `scripts/prepocet_nabehu_inzulinu.py` a syntaktické stromy `bolus_calculator_service.py`, `iob_service.py` a `iob_parametry.py`.

**Požadovaný assert contract:** První dva soubory neobsahují žádný ze sedmi zakázaných řetězců (např. `uloz_nastaveni`, `UserIobSetting(`, `.delete(`); importy tří dalších souborů nezmiňují `iob_nabeh`.

**Meze:** Bez vazby na CALC: kontrola struktury nebo textu bez medicínské hodnoty. Hledá jen vyjmenované řetězce.

<a id="symbol-54ca6efff80d081e"></a>
#### 23. Skript registruje modely a odmítne `--apply` s `--dry-run`

**ID:** `SYMBOL-54ca6efff80d081e` · **Funkce:** `417–421` · **Původní název:** `test_skript_vychozi_je_nanecisto_a_registruje_vse_2026_10_02`

**Příprava:** Text skriptu a modul skriptu přes `_nacti_skript`.

**Požadovaný assert contract:** Text obsahuje `pkgutil.iter_modules(_models_pkg.__path__)` a [`main`](../backend/iob-nabeh.md#symbol-05ee8a93bb8f7d59) s `--apply --dry-run` vrací 2.

**Meze:** Bez vazby na CALC: kontrola struktury nebo textu bez medicínské hodnoty. Název slibuje i výchozí nanečisto; to test přímo neověřuje.

<a id="symbol-02e350b9c09e24a1"></a>
#### 24. Migrace 0102 je aditivní

**ID:** `SYMBOL-02e350b9c09e24a1` · **Funkce:** `424–435` · **Původní název:** `test_migrace_0102_aditivni_2026_10_02`

**Příprava:** Soubor `migrations/versions/0102_iob_nabeh_odhady.py` načtený přes `importlib` a jeho syntaktický strom.

**Požadovaný assert contract:** `revision` 0102, `down_revision` 0101; `upgrade` volá `create_table` a žádné z `drop_table`, `drop_column`, `alter_column`, `execute`.

**Meze:** Bez vazby na CALC: kontrola struktury nebo textu bez medicínské hodnoty.

<a id="symbol-10a235b561b66a80"></a>
#### 25. Model a registr vlastněných tabulek

**ID:** `SYMBOL-10a235b561b66a80` · **Funkce:** `438–449` · **Původní název:** `test_model_a_registr_vlastnenych_tabulek_2026_10_02`

**Příprava:** Model [`IobNabehOdhad`](../backend/modely.md#symbol-e7ab7a6d13743ce3) a `OWNED_TABLES` z `data_subject_service`.

**Požadovaný assert contract:** Model je exportovaný z `models`, tabulka je `iob_nabeh_odhady` a je v `OWNED_TABLES`; sloupce `nabeh_fit_min`, `interval_od_min`, `interval_do_min` a `navrh_min` existují a jsou nullable.

**Meze:** Bez vazby na CALC: kontrola struktury nebo textu bez medicínské hodnoty. Komentář: chybějící výsledek je NULL, ne 0 (DK11).

<a id="symbol-e487cc23bab7c05f"></a>
#### 26. Popis řádku pro mobil: „nevím“ je `None`

**ID:** `SYMBOL-e487cc23bab7c05f` · **Funkce:** `452–465` · **Původní název:** `test_popis_radku_pro_mobil_nevim_je_none_2026_10_02`

**Příprava:** [`odhad_nabehu`](../backend/iob-nabeh.md#symbol-055cea2f93832d52) nad `_sada(5, 5, peak=45)` (`fiasp`, DIA 240 min, dnes 55 min, zdroj `migrace`), řádek z [`OdhadNabehu.to_dict`](../backend/iob-nabeh.md#symbol-5c500a7a44a49b67) bez křivky a s časem 2. 10. 2026; [`popis_radku`](../backend/iob-nabeh.md#symbol-c3d1de882582280f).

**Požadovaný assert contract:** `stav == "malo_dat"`, fit a návrh `None`, `min_korekci == 15`, `min_dni == 10`, `spocitano` začíná `2026-10-02` a `rucni_nastaveni is True`.

**Meze:** Komentář R6: zdroj `migrace` je nově ruční nastavení. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-nabeh-inzulinu-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_nabeh_inzulinu_2026_10_02.py` · **Umístění:** `1–465` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje hlavní pojistky (fit najde známý náběh, málo dat ⇒ „nevím“ podle DK11, čisté korekce podle dotazu 2b, jeden senzor na korekci, návrh v mezích oref0 s krokem nejvýš 10 min) a tvrdí, že výpočet nemění `user_iob_settings` ani IOB. Importuje `ast`, `asyncio`, `copy`, `importlib`, `random`, `iob_nabeh` jako `nab`, `iob_parametry` jako `ip` a z `iob_service` `INSULIN_SUBTYPE_PARAMS`, `_iob_fraction_biexp` a `calculate_iob_at_time`. Konstanty `BACKEND` a `T0` (ř. 34–35). Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-3cea649fc9b272ea"></a>
#### `_korekce_modelova`

**ID:** `SYMBOL-3cea649fc9b272ea` · **Umístění:** `40–55` · **Role:** pomocná definice

Vyrobí jednu čistou korekci: dávku [`Davka`](../backend/iob-nabeh.md#symbol-9c5f2fbbd16fa463) (ID 1000 + i, výchozí 2,0 U, podtyp `novorapid`) v čase `T0` + `den` dní + `v_dni` × 6 h a body [`BodCgm`](../backend/iob-nabeh.md#symbol-f487e081371ab7ea) po 5 min od −15 do +165 min. Glykemie začíná 11,0 mmol/l a po dávce klesá o `amount × isf × (1 − biexp(m))` (výchozí ISF 1,5 mmol/l/U, DIA 300 min) z [`_iob_fraction_biexp`](../backend/iob-timeline.md#symbol-fccde6af6cf45ddb), volitelně s gaussovským šumem. Vazba: [CALC-IOB](../../medicina/iob.md). Použití: v definicích [`_sada`](#symbol-af22394f58a91e99), [`_data_uzivatele`](#symbol-e4e1c9ca2a154685).

<a id="symbol-af22394f58a91e99"></a>
#### `_sada`

**ID:** `SYMBOL-af22394f58a91e99` · **Umístění:** `58–68` · **Role:** pomocná definice

Vyrobí `n` modelových korekcí rozložených do `dni` dní (generátor se seedem, výchozí 7) a vrátí čisté korekce z [`ciste_korekce`](../backend/iob-nabeh.md#symbol-5a31389d38b0a0ce) bez jídel a záchran. Použití: 11 z 26 případů modulu ([`test_nabeh_modelova_data_fit_najde_znamy_nabeh_2026_10_02`](#symbol-87ec53a413cbe25c), [`test_nabeh_fit_bez_sumu_presne_2026_10_02`](#symbol-3ee7b3628538e345), [`test_nabeh_malo_dat_nevim_ne_nula_2026_10_02`](#symbol-3219d26cf1c42d56), [`test_nabeh_malo_ruznych_dni_2026_10_02`](#symbol-d3dbe8c46197197b), [`test_nabeh_bez_poklesu_nevim_2026_10_02`](#symbol-bef383c8a74cf9f1), [`test_nabeh_bootstrap_interval_deterministicky_a_sirsi_se_sumem_2026_10_02`](#symbol-f567cbd70a626efe), [`test_nabeh_bootstrap_losuje_cele_dny_2026_10_02`](#symbol-e2235985c36e02ff), [`test_nabeh_interval_pokryva_dnesni_beze_zmeny_2026_10_02`](#symbol-5b4f97ee92cadbaa), [`test_nabeh_rucni_nastaveni_jen_ukaze_2026_10_02`](#symbol-434469d772117f52), [`test_nabeh_zvlast_pro_kazdy_inzulin_2026_10_02`](#symbol-a8177c422cd77fb0), [`test_popis_radku_pro_mobil_nevim_je_none_2026_10_02`](#symbol-e487cc23bab7c05f)).

<a id="symbol-e9654554f1232b9e"></a>
#### `_cgm_rovne`

**ID:** `SYMBOL-e9654554f1232b9e` · **Umístění:** `230–232` · **Role:** pomocná definice

Vrátí rovnou řadu bodů CGM (výchozí 10,0 mmol/l, senzor `libre_linkup`) po 5 min od −30 do 195 min kolem času `ts`. Použití: 4 z 26 případů modulu ([`test_ciste_korekce_podle_dotazu_2b_2026_10_02`](#symbol-d0c28e2554396671), [`test_bez_cgm_pred_korekce_vypadne_2026_10_02`](#symbol-080d0067b31a979a), [`test_chybi_cgm_v_case_je_none_ne_nula_2026_10_02`](#symbol-5acbd9853f714023), [`test_nabeh_jeden_senzor_nemicha_body_2026_10_02`](#symbol-46d5e9148b9d84e9)).

<a id="symbol-f9e075ca72c876b3"></a>
#### `_nacti_skript`

**ID:** `SYMBOL-f9e075ca72c876b3` · **Umístění:** `323–324` · **Role:** pomocná definice

Importuje modul `scripts.prepocet_nabehu_inzulinu`. Použití: 2 z 26 případů modulu ([`test_vypocet_nabehu_nemeni_nastaveni_ani_iob_2026_10_02`](#symbol-20ff2c6559f0f9a8), [`test_skript_vychozi_je_nanecisto_a_registruje_vse_2026_10_02`](#symbol-54ca6efff80d081e)).

<a id="symbol-f26ee85a5e6b563f"></a>
#### `_FakeSession`

**ID:** `SYMBOL-f26ee85a5e6b563f` · **Umístění:** `327–339` · **Role:** pomocná definice

Atrapa session skriptu: sbírá přidané objekty a počet `flush`; `execute` je zakázané. Použití: 1 z 26 případů modulu ([`test_vypocet_nabehu_nemeni_nastaveni_ani_iob_2026_10_02`](#symbol-20ff2c6559f0f9a8)).

<a id="symbol-7c6a9d03c6e7593c"></a>
#### `_FakeSession.__init__`

**ID:** `SYMBOL-7c6a9d03c6e7593c` · **Umístění:** `328–330` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-f26ee85a5e6b563f)

Nastaví prázdný seznam `pridano` a `flush_volani` 0.

<a id="symbol-1d488e7be1c43e9a"></a>
#### `_FakeSession.add`

**ID:** `SYMBOL-1d488e7be1c43e9a` · **Umístění:** `332–333` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-f26ee85a5e6b563f)

Přidá objekt do `pridano`. Volá ji skript.

<a id="symbol-6b2ea70004b9b089"></a>
#### `_FakeSession.flush`

**ID:** `SYMBOL-6b2ea70004b9b089` · **Umístění:** `335–336` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-f26ee85a5e6b563f)

Zvýší `flush_volani` o 1. Volá ji skript.

<a id="symbol-41c64b73db774d56"></a>
#### `_FakeSession.execute`

**ID:** `SYMBOL-41c64b73db774d56` · **Umístění:** `338–339` · **Role:** pomocná definice · **Vlastník:** [`_FakeSession`](#symbol-f26ee85a5e6b563f)

Vyhodí `AssertionError` („skript s nacti_data nesmí sahat do DB“). Komentář `pragma: no cover` říká, že se nesmí volat.

<a id="symbol-e4e1c9ca2a154685"></a>
#### `_data_uzivatele`

**ID:** `SYMBOL-e4e1c9ca2a154685` · **Umístění:** `342–355` · **Role:** pomocná definice

Vyrobí 18 modelových korekcí s vrcholem 45 min a šumem 0,05 mmol/l (seed 3) a vrátí [`DataUzivatele`](../backend/iob-nabeh.md#symbol-966e394bc8aa5e24) ze skriptu: dávky, prázdná jídla a záchrany, bez prioritního senzoru, nastavení z `ip.PARAMETRY_PRED_B7` se zdrojem `migrace` a vnořenou funkci `nacti_cgm`. Parametr `kor_sada` nepoužívá. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md). Použití: 1 z 26 případů modulu ([`test_vypocet_nabehu_nemeni_nastaveni_ani_iob_2026_10_02`](#symbol-20ff2c6559f0f9a8)).

<a id="symbol-ff0fc739b2cc94c1"></a>
#### `_data_uzivatele.nacti_cgm`

**ID:** `SYMBOL-ff0fc739b2cc94c1` · **Umístění:** `350–351` · **Role:** pomocná definice · **Vlastník:** [`_data_uzivatele`](#symbol-e4e1c9ca2a154685)

Vrátí body CGM v intervalu `a` až `b` včetně. Použití: uvnitř vlastníka na ř. 355.

<a id="symbol-b78f6349e4bd12a5"></a>
#### `test_vypocet_nabehu_nemeni_nastaveni_ani_iob_2026_10_02.nacti`

**ID:** `SYMBOL-b78f6349e4bd12a5` · **Umístění:** `375–376` · **Role:** pomocná definice · **Vlastník:** [`test_vypocet_nabehu_nemeni_nastaveni_ani_iob_2026_10_02`](#symbol-20ff2c6559f0f9a8)

Náhrada načtení dat skriptu: ignoruje session, uživatele i období a vrátí `_data_uzivatele(skript, None)`. Použití: uvnitř vlastníka na ř. 381.

## Modul 5: `test_oprava_davky_fronta_2026_09_25.py`

**Zdroj:** `backend/tests/test_oprava_davky_fronta_2026_09_25.py`

Serverový modul V2a-A1 hlídá opravu dávky z trvalé fronty mobilu (M05/M19) přes `POST /api/v1/insulin/doses/` s `update_existing` ([`create_doses_batch`](../backend/insulin.md#symbol-511df6a33776dc40)), `PATCH` dávky ([`update_dose`](../backend/insulin.md#symbol-d3c4f3c01a180f85)) a párování dávky s návrhem podle přijatého množství (C19) přes [`_suggestion_target_amount`](../backend/parovani-davek.md#symbol-a180cd964c15fa2c). Jeden případ počítá IOB přes [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8), [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) a [`_reconcile_iob_authority`](../backend/bolus-pomocne.md#symbol-cdf74a81486e10e5). Docstring cituje rozhodnutí majitele Q2a a Q9 a kontrakt pro mobil (`mutation_ack_version == 1`); záznam `V2a-A1.md` se nečetl. Docstring říká, že modelová čísla jsou testovací, ne doporučení dávky. Dávky jsou v U, sacharidy v g, ICR v g/U. Konstanta `URL` (ř. 39) nemá vlastní identitu. Příprava závisí na fixture `client`, `auth_headers`, `db`, `test_user` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Fixture `monkeypatch` je vestavěná v pytestu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-de9ed39983f33d1e"></a>
#### 1. Oprava 8 U na 3 U: server přepíše, opakování je idempotentní

**ID:** `SYMBOL-de9ed39983f33d1e` · **Funkce:** `87–125` · **Dekorátory:** ř. 86 · **Původní název:** `test_m05_oprava_8_na_3_u_server_prepise_a_opakovani_je_idempotentni`

**Příprava:** Dávka 8,0 U před 70 min přes `_polozka`; potom stejný klíč s 3,0 U a `update_existing=True`, dvakrát.

**Požadovaný assert contract:** Založení 201 a `accepted_count == 1`. Oprava: 201, `mutation_ack_version == 1`, `accepted_count` 0, `duplicate_count` 1, `rejected_items == []`, uložené množství 3,0 U a jedna invalidace s `recompute_iob is True`. Opakování: celé tělo `{"accepted_count": 0, "duplicate_count": 1, "rejected_items": [], "rejected_invalid_count": 0, "mutation_ack_version": 1}`, stále 3,0 U a stále jen jedna invalidace.

**Meze:** Bez vazby na CALC: zápis dávky přes API; množství jsou vstupy v U. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-023fe3ebd3524d04"></a>
#### 2. Oprava času a typu se propíše

**ID:** `SYMBOL-023fe3ebd3524d04` · **Funkce:** `129–144` · **Dekorátory:** ř. 128 · **Původní název:** `test_m05_oprava_casu_a_typu_se_propise`

**Příprava:** Dávka 4,0 U před 3 h; oprava na čas o 40 min dřívější a typ `long`.

**Požadovaný assert contract:** Stav 201; uložený typ `long` a nový čas; první invalidace má jako starý čas nový (dřívější) čas.

**Meze:** Bez vazby na CALC: zápis dávky přes API. Komentář: IOB se přepočítá od dřívějšího z obou časů. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-a805884ff77b0bb7"></a>
#### 3. Oběd 60 g, ICR 10 g/U po opravě 8 U na 3 U ⇒ asi 3,9 U

**ID:** `SYMBOL-a805884ff77b0bb7` · **Funkce:** `148–175` · **Dekorátory:** ř. 147 · **Původní název:** `test_m05_obed_60_g_icr_10_po_oprave_je_navrh_3_9_u`

**Příprava:** Dávka 8,0 U před 70 min opravená na 3,0 U. Serverový IOB z [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8), klientský IOB z [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) nad atrapou 3,0 U a rekonciliace [`_reconcile_iob_authority`](../backend/bolus-pomocne.md#symbol-cdf74a81486e10e5) (nesynchronizovaný IOB 0, jedna dávka za 5 h).

**Požadovaný assert contract:** `round(60 / 10 − IOB, 1)` je 3,9 U s tolerancí ±0,15 U.

**Meze:** Vzorec 60 g / 10 g/U − IOB skládá sám test; `suggest_dose` nevolá. Docstring: dříve asi 0,4 U (IOB z 8 U asi 5,6 U). Čísla jsou testovací. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ICR](../../medicina/isf.md), [CALC-IOB-AUTORITA](../../medicina/davka.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-074fe7a333b201d6"></a>
#### 4. Obyčejné opakování bez `update_existing` množství nevrátí

**ID:** `SYMBOL-074fe7a333b201d6` · **Funkce:** `179–191` · **Dekorátory:** ř. 178 · **Původní název:** `test_m05_obycejny_replay_bez_update_existing_nemeni_mnozstvi`

**Příprava:** Dávka 8,0 U, oprava na 3,0 U, potom znovu 8,0 U bez `update_existing`.

**Požadovaný assert contract:** `duplicate_count == 1` a uložené množství zůstává 3,0 U.

**Meze:** Bez vazby na CALC: zápis dávky přes API. Docstring: ochrana, projde i před opravou. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-bc683b6c7f540057"></a>
#### 5. Oprava před prvním založením rovnou založí

**ID:** `SYMBOL-bc683b6c7f540057` · **Funkce:** `195–205` · **Dekorátory:** ř. 194 · **Původní název:** `test_m05_oprava_pred_prvnim_zalozenim_rovnou_zalozi`

**Příprava:** Nový klíč s 3,0 U před 1 h a `update_existing=True`.

**Požadovaný assert contract:** `accepted_count == 1`, `mutation_ack_version == 1` a uloženo 3,0 U.

**Meze:** Bez vazby na CALC: zápis dávky přes API. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-22379b9dc8bc0e60"></a>
#### 6. Oprava smazané dávky se odmítne

**ID:** `SYMBOL-22379b9dc8bc0e60` · **Funkce:** `209–224` · **Dekorátory:** ř. 208 · **Původní název:** `test_m05_oprava_smazane_davky_se_odmitne`

**Příprava:** Dávka 8,0 U, přímo v DB `is_deleted = True` a `flush`; potom oprava na 3,0 U.

**Požadovaný assert contract:** `rejected_items == [{"index": 0, "reason": "dose_deleted"}]`; dávka má dál 8,0 U a `is_deleted is True`.

**Meze:** Bez vazby na CALC: zápis dávky přes API. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-9343e3e345f5e51a"></a>
#### 7. Změna množství nad 100 U se odmítne celá

**ID:** `SYMBOL-9343e3e345f5e51a` · **Funkce:** `228–248` · **Dekorátory:** ř. 227 · **Původní název:** `test_m05_zmena_mnozstvi_nad_100_u_se_odmitne_cela`

**Příprava:** Dávka 8,0 U; oprava na 100,1 U s časem o 5 min dřív; potom oprava na 100,0 U.

**Požadovaný assert contract:** První oprava: `rejected_items == [{"index": 0, "reason": "edited_amount_exceeds_100_units"}]`, množství 8,0 U a čas beze změny. Druhá: `rejected_items == []` a 100,0 U.

**Meze:** Mez 100 U je mez editace záznamu, ne pojistka návrhu; vazba na CALC je tematická. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-45a9c61c81458b4c"></a>
#### 8. PATCH dávky přijme i prostřik

**ID:** `SYMBOL-45a9c61c81458b4c` · **Funkce:** `252–267` · **Dekorátory:** ř. 251 · **Původní název:** `test_m05_patch_umi_i_prostrik`

**Příprava:** `monkeypatch` nahradí `invalidate_after_dose_mutation` v routeru vnořenou `_nic`; dávka 2,0 U; potom `PATCH` s `{"is_prime": true}` přes [`update_dose`](../backend/insulin.md#symbol-d3c4f3c01a180f85).

**Požadovaný assert contract:** Stav 200, odpověď `is_prime is True` a v DB `is_prime is True`.

**Meze:** Bez vazby na CALC: zápis dávky přes API. Fixture `invalidace` nežádá. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-fe01d80bf2c130e6"></a>
#### 9. Cíl párování je přijaté množství

**ID:** `SYMBOL-fe01d80bf2c130e6` · **Funkce:** `274–283` · **Původní název:** `test_c19_cil_parovani_je_prijate_mnozstvi`

**Příprava:** Čtyři atrapy návrhu 6,0 U: přijato beze změny (6,0 U, rozdíl 0,0), přijato 8,0 U (rozdíl +2,0), jen návrh, rozdíl −1,0 U bez `actual_dose`; [`_suggestion_target_amount`](../backend/parovani-davek.md#symbol-a180cd964c15fa2c).

**Požadovaný assert contract:** Výsledky 6,0 U, 8,0 U, 6,0 U a 5,0 U.

**Meze:** Docstring: `override_amount` je rozdíl `actual − suggested`, ne množství. Synchronní případ bez fixture. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-bc3451c2ec6ac9d4"></a>
#### 10. Návrh 6 U přijatý beze změny se spáruje s dávkou 6 U

**ID:** `SYMBOL-bc3451c2ec6ac9d4` · **Funkce:** `295–304` · **Dekorátory:** ř. 294 · **Původní název:** `test_c19_navrh_6_u_prijaty_beze_zmeny_se_s_davkou_6_u_sparuje`

**Příprava:** Návrh přes `_navrh` (6,0 U, přijato 6,0 U, rozdíl 0,0); dávka 6,0 U před 2 min přes API.

**Požadovaný assert contract:** Dávka má `bolus_suggestion_id` rovné ID návrhu.

**Meze:** Docstring: dříve cíl 0,0 ⇒ nespárováno. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-1e13caad3c9dee14"></a>
#### 11. Potvrzených 8 U z návrhu 6 U se spáruje s dávkou 8 U

**ID:** `SYMBOL-1e13caad3c9dee14` · **Funkce:** `308–317` · **Dekorátory:** ř. 307 · **Původní název:** `test_c19_potvrzenych_8_z_6_se_s_davkou_8_u_sparuje`

**Příprava:** Návrh 6,0 U, přijato 8,0 U, rozdíl +2,0 U; dávka 8,0 U před 2 min.

**Požadovaný assert contract:** Dávka má `bolus_suggestion_id` rovné ID návrhu.

**Meze:** Docstring: dříve cíl 2,0 U ⇒ nespárováno. Toleranci párování test nečte. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-oprava-davky-fronta-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_oprava_davky_fronta_2026_09_25.py` · **Umístění:** `1–317` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí majitele Q2a (M05 + M19) a Q9 (M18 + C19) a kontrakt pro mobil V2a-M2; věta „Každý ⭐ test na kódu před opravou SPADL“ je historické tvrzení, ne zde provedený běh. Importuje `uuid`, `select`, `insulin_service` jako modul, modely `BolusSuggestion` a `InsulinDose`, `bcs`, `_suggestion_target_amount` a `calculate_iob_at_time`. Konstanta `URL` (ř. 39). Nemá `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

<a id="symbol-a94664cccf839d0a"></a>
#### `_now`

**ID:** `SYMBOL-a94664cccf839d0a` · **Umístění:** `44–45` · **Role:** pomocná definice

Vrátí aktuální čas v UTC. Použití: 10 z 11 případů modulu ([`test_m05_oprava_8_na_3_u_server_prepise_a_opakovani_je_idempotentni`](#symbol-de9ed39983f33d1e), [`test_m05_oprava_casu_a_typu_se_propise`](#symbol-023fe3ebd3524d04), [`test_m05_obed_60_g_icr_10_po_oprave_je_navrh_3_9_u`](#symbol-a805884ff77b0bb7), [`test_m05_obycejny_replay_bez_update_existing_nemeni_mnozstvi`](#symbol-074fe7a333b201d6), [`test_m05_oprava_pred_prvnim_zalozenim_rovnou_zalozi`](#symbol-bc683b6c7f540057), [`test_m05_oprava_smazane_davky_se_odmitne`](#symbol-22379b9dc8bc0e60), [`test_m05_zmena_mnozstvi_nad_100_u_se_odmitne_cela`](#symbol-9343e3e345f5e51a), [`test_m05_patch_umi_i_prostrik`](#symbol-45a9c61c81458b4c), [`test_c19_navrh_6_u_prijaty_beze_zmeny_se_s_davkou_6_u_sparuje`](#symbol-bc3451c2ec6ac9d4), [`test_c19_potvrzenych_8_z_6_se_s_davkou_8_u_sparuje`](#symbol-1e13caad3c9dee14)).

<a id="symbol-fe1202a07493572f"></a>
#### `_polozka`

**ID:** `SYMBOL-fe1202a07493572f` · **Umístění:** `48–57` · **Role:** pomocná definice

Vrátí slovník jedné dávky pro API: množství v U, typ (výchozí `rapid`), název (`NovoRapid`), čas ISO, zdroj (`manual`) a klíč idempotence; další klíčová slova (např. `update_existing`) přidá. Bez vazby na CALC: vstup API. Použití: 10 z 11 případů modulu ([`test_m05_oprava_8_na_3_u_server_prepise_a_opakovani_je_idempotentni`](#symbol-de9ed39983f33d1e), [`test_m05_oprava_casu_a_typu_se_propise`](#symbol-023fe3ebd3524d04), [`test_m05_obed_60_g_icr_10_po_oprave_je_navrh_3_9_u`](#symbol-a805884ff77b0bb7), [`test_m05_obycejny_replay_bez_update_existing_nemeni_mnozstvi`](#symbol-074fe7a333b201d6), [`test_m05_oprava_pred_prvnim_zalozenim_rovnou_zalozi`](#symbol-bc683b6c7f540057), [`test_m05_oprava_smazane_davky_se_odmitne`](#symbol-22379b9dc8bc0e60), [`test_m05_zmena_mnozstvi_nad_100_u_se_odmitne_cela`](#symbol-9343e3e345f5e51a), [`test_m05_patch_umi_i_prostrik`](#symbol-45a9c61c81458b4c), [`test_c19_navrh_6_u_prijaty_beze_zmeny_se_s_davkou_6_u_sparuje`](#symbol-bc3451c2ec6ac9d4), [`test_c19_potvrzenych_8_z_6_se_s_davkou_8_u_sparuje`](#symbol-1e13caad3c9dee14)).

<a id="symbol-6c22af2b41c20a1a"></a>
#### `invalidace`

**ID:** `SYMBOL-6c22af2b41c20a1a` · **Umístění:** `61–71` · **Dekorátory:** ř. 60 · **Role:** pomocná definice

Fixture (dekorátor na ř. 60): přes `monkeypatch` nahradí `insulin_service.invalidate_after_dose_mutation` (s `raising=False`) vnořenou `_fake` a vrátí seznam zachycených volání. Docstring: jinak by invalidace šla na ostrý engine na pozadí. Použití: 9 z 11 případů modulu ([`test_m05_oprava_8_na_3_u_server_prepise_a_opakovani_je_idempotentni`](#symbol-de9ed39983f33d1e), [`test_m05_oprava_casu_a_typu_se_propise`](#symbol-023fe3ebd3524d04), [`test_m05_obed_60_g_icr_10_po_oprave_je_navrh_3_9_u`](#symbol-a805884ff77b0bb7), [`test_m05_obycejny_replay_bez_update_existing_nemeni_mnozstvi`](#symbol-074fe7a333b201d6), [`test_m05_oprava_pred_prvnim_zalozenim_rovnou_zalozi`](#symbol-bc683b6c7f540057), [`test_m05_oprava_smazane_davky_se_odmitne`](#symbol-22379b9dc8bc0e60), [`test_m05_zmena_mnozstvi_nad_100_u_se_odmitne_cela`](#symbol-9343e3e345f5e51a), [`test_c19_navrh_6_u_prijaty_beze_zmeny_se_s_davkou_6_u_sparuje`](#symbol-bc3451c2ec6ac9d4), [`test_c19_potvrzenych_8_z_6_se_s_davkou_8_u_sparuje`](#symbol-1e13caad3c9dee14)).

<a id="symbol-ae37d7dc0ff762a3"></a>
#### `invalidace._fake`

**ID:** `SYMBOL-ae37d7dc0ff762a3` · **Umístění:** `65–66` · **Role:** pomocná definice · **Vlastník:** [`invalidace`](#symbol-6c22af2b41c20a1a)

Zapíše do seznamu volání čtveřici uživatel, starý čas, nový čas a `recompute_iob`. Použití: uvnitř vlastníka na ř. 69.

<a id="symbol-517f0cde25a4d2fd"></a>
#### `_davka`

**ID:** `SYMBOL-517f0cde25a4d2fd` · **Umístění:** `74–79` · **Role:** pomocná definice

Načte `InsulinDose` podle uživatele a klíče idempotence s `populate_existing` a vrátí právě jeden řádek. Použití: 9 z 11 případů modulu ([`test_m05_oprava_8_na_3_u_server_prepise_a_opakovani_je_idempotentni`](#symbol-de9ed39983f33d1e), [`test_m05_oprava_casu_a_typu_se_propise`](#symbol-023fe3ebd3524d04), [`test_m05_obycejny_replay_bez_update_existing_nemeni_mnozstvi`](#symbol-074fe7a333b201d6), [`test_m05_oprava_pred_prvnim_zalozenim_rovnou_zalozi`](#symbol-bc683b6c7f540057), [`test_m05_oprava_smazane_davky_se_odmitne`](#symbol-22379b9dc8bc0e60), [`test_m05_zmena_mnozstvi_nad_100_u_se_odmitne_cela`](#symbol-9343e3e345f5e51a), [`test_m05_patch_umi_i_prostrik`](#symbol-45a9c61c81458b4c), [`test_c19_navrh_6_u_prijaty_beze_zmeny_se_s_davkou_6_u_sparuje`](#symbol-bc3451c2ec6ac9d4), [`test_c19_potvrzenych_8_z_6_se_s_davkou_8_u_sparuje`](#symbol-1e13caad3c9dee14)).

<a id="symbol-089618dd96b0092e"></a>
#### `test_m05_patch_umi_i_prostrik._nic`

**ID:** `SYMBOL-089618dd96b0092e` · **Umístění:** `256–257` · **Role:** pomocná definice · **Vlastník:** [`test_m05_patch_umi_i_prostrik`](#symbol-45a9c61c81458b4c)

Náhrada invalidace v routeru; vrátí `None`. Použití: uvnitř vlastníka na ř. 259.

<a id="symbol-2e5c493f1fb8d607"></a>
#### `_navrh`

**ID:** `SYMBOL-2e5c493f1fb8d607` · **Umístění:** `286–291` · **Role:** pomocná definice

Přidá [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) s navrženou a přijatou dávkou, rozdílem `override_amount` a CGM 7,0 mmol/l, provede `flush` a vrátí ho. Vazba: [CALC-POTVRZENI](../../medicina/davka.md). Použití: 2 z 11 případů modulu ([`test_c19_navrh_6_u_prijaty_beze_zmeny_se_s_davkou_6_u_sparuje`](#symbol-bc3451c2ec6ac9d4), [`test_c19_potvrzenych_8_z_6_se_s_davkou_8_u_sparuje`](#symbol-1e13caad3c9dee14)).

## Modul 6: `test_r1_meal_auc_dny_2026_09_29.py`

**Zdroj:** `backend/tests/test_r1_meal_auc_dny_2026_09_29.py`

Serverový modul R-1 (revize N1, Q-N1-1, 29. 9. 2026) hlídá, že po založení jídla se meal AUC přepočítá jen v dotčených UTC dnech: výběr dnů [`dny_po_zalozeni_jidel`](../backend/meal-auc.md#symbol-63407d2eb0f8b78d), omezený přepočet [`run_daily_meal_calculations`](../backend/meal-auc.md#symbol-eda58282ed9358eb) proti plnému [`run_full_historical`](../backend/meal-auc.md#symbol-3def3f97df489a66), frontu [`_recalc_meals`](../backend/invalidace.md#symbol-6080d50a69956168) a hook [`invalidate_after_meal_change`](../backend/invalidace.md#symbol-82d330eb1230cb9e) (ISF přepočet [`_recalc_isf`](../backend/invalidace.md#symbol-a2e36c34b1838346) je ztlumený). Ekvivalenční případ navíc volá [`auto_link_meal_to_dose`](../backend/parovani-davek.md#symbol-7feb817a5e8a2b44) a endpointy [`create_meal_event`](../backend/udalosti-jidel-api.md#symbol-e73f8a0c5d6f8376) a [`duplicate_meal_event`](../backend/udalosti-jidel-api.md#symbol-a5adb04b9f3c57e3). Docstring říká, že výpočet AUC, missed bolus a `is_clean` se nemění, meal AUC do návrhu dávky nevstupuje a čísla jsou testovací. Glykemie je v mmol/l, dávky v U, časy v UTC. Konstanta `URL_JIDLA` (ř. 34) nemá vlastní identitu. Příprava závisí na fixture `client`, `auth_headers`, `db`, `test_user`, `fresh_engine_pool` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Fixture `monkeypatch` je vestavěná v pytestu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-75fe9ca5d4542e9b"></a>
#### 1. Výběr UTC dnů kolem jídla

**ID:** `SYMBOL-75fe9ca5d4542e9b` · **Funkce:** `116–132` · **Původní název:** `test_r1_dny_kolem_jidla`

**Příprava:** [`dny_po_zalozeni_jidel`](../backend/meal-auc.md#symbol-63407d2eb0f8b78d) pro časy kolem 20. 9. 2026 UTC.

**Požadovaný assert contract:** Poledne ⇒ jen ten den; 01:00 ⇒ předchozí i ten den; 22:30 ⇒ ten i následující den; 02:00+03:00 ⇒ předchozí i ten den (UTC); dvě jídla téhož dne a `None` ⇒ jeden den; prázdný vstup ⇒ `[]`.

**Meze:** Okraj ±4 h uvádí docstring modulu; konstanta se zde nečetla. Synchronní případ bez fixture. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-c2da1f81c62d7d33"></a>
#### 2. POST jídla včera přepočítá jen jeho den

**ID:** `SYMBOL-c2da1f81c62d7d33` · **Funkce:** `173–187` · **Dekorátory:** ř. 172 · **Původní název:** `test_r1_post_jidla_vcera_prepocita_jen_jeho_den`

**Příprava:** `_spehove` (náhrady plného a denního přepočtu, ISF a továrny session); `POST /api/v1/meal-events/` včera ve 12:00 UTC; čekání `_pockej_na_frontu`.

**Požadovaný assert contract:** Stav 201; plný přepočet se nevolal a denní přepočet jen pro včerejší půlnoc.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-8dcd9a965df26c57"></a>
#### 3. Duplikace dnešního jídla nepočítá nic

**ID:** `SYMBOL-8dcd9a965df26c57` · **Funkce:** `191–207` · **Dekorátory:** ř. 190 · **Původní název:** `test_r1_duplicate_dnes_nepocita_nic`

**Příprava:** `_spehove`; jídlo před 1 min přes `_jidlo`, `commit`, potom `POST …/{id}/duplicate`.

**Požadovaný assert contract:** Stav 201; plný přepočet se nevolal; denní přepočet je `[]`, nebo jen včerejšek, když je teď méně hodin po půlnoci UTC než `mas.OKRAJ_DNU_PO_ZALOZENI_H`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-1c26249599acd75c"></a>
#### 4. Úprava a smazání zůstávají na plném přepočtu

**ID:** `SYMBOL-1c26249599acd75c` · **Funkce:** `211–219` · **Dekorátory:** ř. 210 · **Původní název:** `test_r1_uprava_a_smazani_zustava_plny`

**Příprava:** `_spehove`; [`invalidate_after_meal_change`](../backend/invalidace.md#symbol-82d330eb1230cb9e) bez `casy_jidel`.

**Požadovaný assert contract:** Plný přepočet jednou pro uživatele a denní žádný.

**Meze:** Docstring jmenuje úklid sirotků a změnu času napříč dny jako důvod; test volá jen hook. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-e8e5c5acbb2cf0d2"></a>
#### 5. Fronta: plný požadavek přebije dny

**ID:** `SYMBOL-e8e5c5acbb2cf0d2` · **Funkce:** `223–247` · **Dekorátory:** ř. 222 · **Původní název:** `test_r1_fronta_plny_pozadavek_prebije_dny`

**Příprava:** `_spehove` a vnořená `_full`, která první volání zdrží do události `pust`; `ZAMEK_KROK_S` 0,05 s. Běžící [`_recalc_meals`](../backend/invalidace.md#symbol-6080d50a69956168), potom požadavek na den před 2 dny a plný požadavek.

**Požadovaný assert contract:** Oba další požadavky vrátí `"queued"`, první běh `"done"`; plný přepočet proběhl dvakrát (běžící a jeden zařazený) a denní žádný.

**Meze:** Docstring „jeden plný, ne obojí“ se týká zařazených požadavků: ze zařazeného požadavku na dny a plného požadavku proběhne jen jeden plný přepočet; druhý záznam v `full` je tento zařazený přepočet, první je běžící první volání. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

<a id="symbol-3cb64e55cd0a6fb6"></a>
#### 6. Omezený přepočet dá stejný stav jako plný

**ID:** `SYMBOL-3cb64e55cd0a6fb6` · **Funkce:** `255–349` · **Dekorátory:** ř. 254 · **Původní název:** `test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`

**Příprava:** CGM Dexcom po 5 min od půlnoci před 5 dny do včerejška podle `_pila` (6 až 12 mmol/l); devět jídel přes `_jidlo`, z nich pět s dávkou 4,0 U po 5 min; volná dávka ve 23:58 před 4 dny. Plný přepočet ⇒ výchozí stav. Dvě nová jídla (před 2 dny 16:00 a před 4 dny 23:52) s [`auto_link_meal_to_dose`](../backend/parovani-davek.md#symbol-7feb817a5e8a2b44). Hook [`invalidate_after_meal_change`](../backend/invalidace.md#symbol-82d330eb1230cb9e) s `casy_jidel` ⇒ stav A, potom plný přepočet ⇒ stav B.

**Požadovaný assert contract:** Volná dávka se navázala na druhé nové jídlo. Hook plný přepočet nezavolal. Stav A = stav B a A se liší od výchozího. Nová jídla mají řádek odezvy; večeře v 18:00 před 2 dny měla `is_clean` předtím `True` a potom `False`.

**Meze:** Glykemie jsou syntetická pila, čísla jsou testovací. Výpočet AUC se zde nehodnotí. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-r1-meal-auc-dny-2026-09-29"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_meal_auc_dny_2026_09_29.py` · **Umístění:** `1–349` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání (dřív `run_full_historical` po každém create, duplicate a `/sync/push`, teď jen UTC dny kolem jídla ±4 h a jen do včerejška), doktrínu beze změny výpočtu a označení ⭐ pro případy, které na kódu před opravou spadly; to je historické tvrzení. Importuje `asyncio`, `uuid`, `select`, `meal_auc_service` jako `mas`, `recalc_invalidation` jako `ri`, modely CGM, dávek, jídel, `MealResponse`, `MissedBolusEvent` a `auto_link_meal_to_dose`. Konstanta `URL_JIDLA` (ř. 34). Nemá `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

<a id="symbol-eedfdba1b4237d1e"></a>
#### `_Tovarna`

**ID:** `SYMBOL-eedfdba1b4237d1e` · **Umístění:** `37–50` · **Role:** pomocná definice

Náhrada `AsyncSessionLocal` (docstring): volání vrátí sebe, asynchronní kontext vrátí testovací session a nezavře ji. Použití: 1 z 6 případů modulu ([`test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`](#symbol-3cb64e55cd0a6fb6)); v definici [`_spehove`](#symbol-d870ce2ec5815a80).

<a id="symbol-b661cd6e752dcfca"></a>
#### `_Tovarna.__init__`

**ID:** `SYMBOL-b661cd6e752dcfca` · **Umístění:** `40–41` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-eedfdba1b4237d1e)

Uloží testovací session.

<a id="symbol-b0b93bc665d2075e"></a>
#### `_Tovarna.__call__`

**ID:** `SYMBOL-b0b93bc665d2075e` · **Umístění:** `43–44` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-eedfdba1b4237d1e)

Vrátí sebe, aby šlo psát `AsyncSessionLocal()`. Volá ji testovaný kód.

<a id="symbol-5d9f68dd66b23243"></a>
#### `_Tovarna.__aenter__`

**ID:** `SYMBOL-5d9f68dd66b23243` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-eedfdba1b4237d1e)

Vrátí uloženou session.

<a id="symbol-3dc2b2096e66cb79"></a>
#### `_Tovarna.__aexit__`

**ID:** `SYMBOL-3dc2b2096e66cb79` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_Tovarna`](#symbol-eedfdba1b4237d1e)

Vrátí `False`; session nezavírá a výjimky nepotlačí.

<a id="symbol-40f165536eaf4a84"></a>
#### `_cista_fronta`

**ID:** `SYMBOL-40f165536eaf4a84` · **Umístění:** `54–59` · **Dekorátory:** ř. 53 · **Role:** pomocná definice

Autouse fixture (dekorátor na ř. 53): před testem vyprázdní stavy fronty `_pending_isf`, `_pending_meals`, `_isf_worker` a `_meals_worker` v `recalc_invalidation`, pokud existují, a předá řízení. Žádný případ ji nežádá jménem; jako autouse fixture se uplatní bez vyžádání.

<a id="symbol-098ccf38c4287c72"></a>
#### `_pulnoc`

**ID:** `SYMBOL-098ccf38c4287c72` · **Umístění:** `62–64` · **Role:** pomocná definice

Vrátí půlnoc UTC dne `dni_zpet` dní před dneškem. Použití: 4 z 6 případů modulu ([`test_r1_post_jidla_vcera_prepocita_jen_jeho_den`](#symbol-c2da1f81c62d7d33), [`test_r1_duplicate_dnes_nepocita_nic`](#symbol-8dcd9a965df26c57), [`test_r1_fronta_plny_pozadavek_prebije_dny`](#symbol-e8e5c5acbb2cf0d2), [`test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`](#symbol-3cb64e55cd0a6fb6)).

<a id="symbol-e46c06f433da5102"></a>
#### `_jidlo`

**ID:** `SYMBOL-e46c06f433da5102` · **Umístění:** `67–74` · **Role:** pomocná definice

Přidá `MealEvent` „Jídlo“ v čase `ts` s 1,0 porce, zdrojem `mobile` a náhodným klíčem; po `flush` ho vrátí. Použití: 2 z 6 případů modulu ([`test_r1_duplicate_dnes_nepocita_nic`](#symbol-8dcd9a965df26c57), [`test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`](#symbol-3cb64e55cd0a6fb6)).

<a id="symbol-a0dfb17daed80933"></a>
#### `_davka`

**ID:** `SYMBOL-a0dfb17daed80933` · **Umístění:** `77–83` · **Role:** pomocná definice

Přidá rychlou dávku NovoRapid 4,0 U se zdrojem `novopen6`, volitelně navázanou na jídlo, a provede `flush`. Bez vazby na CALC: testovací vstup. Použití: 1 z 6 případů modulu ([`test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`](#symbol-3cb64e55cd0a6fb6)).

<a id="symbol-6e3d1156c7cca38a"></a>
#### `_pila`

**ID:** `SYMBOL-6e3d1156c7cca38a` · **Umístění:** `86–90` · **Role:** pomocná definice

Syntetická glykemie s periodou 4 h: 0–180 min roste z 6,0 na 12,0 mmol/l, 180–240 min klesá zpět. Docstring: jídlo na začátku zubu má vzestup 3 mmol/l za 90 min, tedy missed bolus. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md). Použití: 1 z 6 případů modulu ([`test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`](#symbol-3cb64e55cd0a6fb6)).

<a id="symbol-e3a5098c37250562"></a>
#### `_snimek`

**ID:** `SYMBOL-e3a5098c37250562` · **Umístění:** `93–109` · **Role:** pomocná definice

Vrátí stav odvozených tabulek uživatele jako n-tice sloupců: `MealResponse` (jídlo, výchozí hodnota, AUC, vrchol, čas vrcholu, pokrytí, `is_clean`, časování bolusu) a `MissedBolusEvent` (jídlo, čas, vzestup, závažnost), bez `calculated_at`. Docstring: sloupce místo ORM objektů kvůli identity map. Vazba: [CALC-MEAL-AUC](../../medicina/auc-odezva-jidla.md). Použití: 1 z 6 případů modulu ([`test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`](#symbol-3cb64e55cd0a6fb6)).

<a id="symbol-d870ce2ec5815a80"></a>
#### `_spehove`

**ID:** `SYMBOL-d870ce2ec5815a80` · **Umístění:** `139–159` · **Role:** pomocná definice

Přes `monkeypatch` nahradí `run_full_historical`, `run_daily_meal_calculations` a `_recalc_isf` vnořenými špehy a `database.AsyncSessionLocal` objektem `_Tovarna(db)`; vrátí slovník volání `full` a `den`. Použití: 4 z 6 případů modulu ([`test_r1_post_jidla_vcera_prepocita_jen_jeho_den`](#symbol-c2da1f81c62d7d33), [`test_r1_duplicate_dnes_nepocita_nic`](#symbol-8dcd9a965df26c57), [`test_r1_uprava_a_smazani_zustava_plny`](#symbol-1c26249599acd75c), [`test_r1_fronta_plny_pozadavek_prebije_dny`](#symbol-e8e5c5acbb2cf0d2)).

<a id="symbol-f335c3ba8c84b5ba"></a>
#### `_spehove._full`

**ID:** `SYMBOL-f335c3ba8c84b5ba` · **Umístění:** `144–146` · **Role:** pomocná definice · **Vlastník:** [`_spehove`](#symbol-d870ce2ec5815a80)

Špeh plného přepočtu: zapíše uživatele do `full` a vrátí `(0, 0)`. Použití: uvnitř vlastníka na ř. 155.

<a id="symbol-f3b1c1a5e91e3e18"></a>
#### `_spehove._den`

**ID:** `SYMBOL-f3b1c1a5e91e3e18` · **Umístění:** `148–150` · **Role:** pomocná definice · **Vlastník:** [`_spehove`](#symbol-d870ce2ec5815a80)

Špeh denního přepočtu: zapíše `den` do `den` a vrátí `(0, 0)`. Použití: uvnitř vlastníka na ř. 156.

<a id="symbol-f2b0eeccfcf4fb7c"></a>
#### `_spehove._isf`

**ID:** `SYMBOL-f2b0eeccfcf4fb7c` · **Umístění:** `152–153` · **Role:** pomocná definice · **Vlastník:** [`_spehove`](#symbol-d870ce2ec5815a80)

Ztlumený přepočet ISF: vrátí `"done"`. Použití: uvnitř vlastníka na ř. 157.

<a id="symbol-c91b2a6a7838867e"></a>
#### `_pockej_na_frontu`

**ID:** `SYMBOL-c91b2a6a7838867e` · **Umístění:** `162–169` · **Role:** pomocná definice

Čeká po 0,02 s nejvýš `timeout_s` (výchozí 5 s), dokud nepřibude volání a zároveň `ri._meals_worker` je prázdné (žádný běžící pracovník fronty); jinak ještě 0,05 s nechá doběhnout úlohy. Použití: 2 z 6 případů modulu ([`test_r1_post_jidla_vcera_prepocita_jen_jeho_den`](#symbol-c2da1f81c62d7d33), [`test_r1_duplicate_dnes_nepocita_nic`](#symbol-8dcd9a965df26c57)).

<a id="symbol-acdc8126994b072f"></a>
#### `test_r1_fronta_plny_pozadavek_prebije_dny._full`

**ID:** `SYMBOL-acdc8126994b072f` · **Umístění:** `231–235` · **Role:** pomocná definice · **Vlastník:** [`test_r1_fronta_plny_pozadavek_prebije_dny`](#symbol-e8e5c5acbb2cf0d2)

Špeh plného přepočtu, který první volání zdrží do nastavení události `pust`; vrátí `(0, 0)`. Použití: uvnitř vlastníka na ř. 237.

<a id="symbol-1ea2e74918798368"></a>
#### `test_r1_omezeny_prepocet_da_stejny_stav_jako_plny._plny_spion`

**ID:** `SYMBOL-1ea2e74918798368` · **Umístění:** `324–326` · **Role:** pomocná definice · **Vlastník:** [`test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`](#symbol-3cb64e55cd0a6fb6)

Zapíše uživatele do `plne_volani` a zavolá skutečný plný přepočet. Použití: uvnitř vlastníka na ř. 331.

<a id="symbol-d7f641fe5a0da3b1"></a>
#### `test_r1_omezeny_prepocet_da_stejny_stav_jako_plny._isf`

**ID:** `SYMBOL-d7f641fe5a0da3b1` · **Umístění:** `328–329` · **Role:** pomocná definice · **Vlastník:** [`test_r1_omezeny_prepocet_da_stejny_stav_jako_plny`](#symbol-3cb64e55cd0a6fb6)

Ztlumený přepočet ISF: vrátí `"done"`. Použití: uvnitř vlastníka na ř. 332.

## Modul 7: `test_r2_korekce_bez_trendu_2026_10_03.py`

**Zdroj:** `backend/tests/test_r2_korekce_bez_trendu_2026_10_03.py`

Serverový modul R2 (OPR-2, NOC-B10-03, B14 na `/korekce`, 3. 10. 2026) hlídá, že podmínka „0 U — aktivní inzulin pokryje“ na stránce Korekce se vyhodnocuje bez trendu a trend se uplatní jen v kladné dávce. Volá skutečné [`korekce_dose`](../backend/bolus-potvrzeni-korekce.md#symbol-0c0e4afaed85eece) nad atrapou [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) s výsledky [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), profilem [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) a TDD z [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e); serverový IOB nahrazuje [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) místo [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8). Modul importuje autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (komentář: vypočtený ISF mimo FakeDb) a [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a). Popis atrap je na přijaté stránce [golden sady bolusové kalkulačky](davka-bolus-golden.md); golden modul se znovu nečetl. Modul neimportuje náhradu `setup_schema`; zda `conftest.py` pro tento modul něco chystá, se v tomto balíku neověřovalo. Docstring uvádí „Bez DB.“ Glykemie a cíl jsou v mmol/l, ISF v mmol/l/U, IOB a dávky v U. Konstanta `_TR = translator("cs")` (ř. 27) nemá vlastní identitu. Asynchronní testy nemají dekorátor; sběr spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-695b818b2d04b814"></a>
#### 1. IOB pokryje korekci a trend ji neobnoví

**ID:** `SYMBOL-695b818b2d04b814` · **Funkce:** `48–58` · **Původní název:** `test_iob_pokryje_korekci_trend_ji_neobnovi_2026_10_03`

**Příprava:** `monkeypatch` dosadí [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60)(1.5); `_korekce(_db(), cgm=7.0, iob=1.5)` s trendem `rising` a rychlostí 0,08 mmol/l/min (profil ISF 1,0 mmol/l/U, cíl 5,8 mmol/l, TDD 40 U/den za 14 dní).

**Požadovaný assert contract:** Rozpis: korekce 1,2 U, odečet IOB −1,5 U, trend +0,5 U a `vypocet` 0,2 U. `stav == "nula"`, `suggested_dose == 0.0` (0 U), vysvětlení je text `korekce.nula.iob_pokryva` s IOB 1,5 U a `eat_carbs_instead is False`.

**Meze:** Komentáře: dříve `stav` „davka“ a 0,2 U. Asynchronní bez dekorátoru (viz úvod modulu). Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-b9723d8aabede29d"></a>
#### 2. Kladná korekce dál s trendem

**ID:** `SYMBOL-b9723d8aabede29d` · **Funkce:** `61–65` · **Původní název:** `test_kladna_korekce_dal_s_trendem_2026_10_03`

**Příprava:** Stejná náhrada IOB 1,5 U; `_korekce(_db(), cgm=8.0, iob=1.5)` s trendem `rising`.

**Požadovaný assert contract:** `stav == "davka"` a `suggested_dose == 1.2` (1,2 U).

**Meze:** Komentář: 2,2 − 1,5 + 0,5 U. Asynchronní bez dekorátoru. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-r2-korekce-bez-trendu-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r2_korekce_bez_trendu_2026_10_03.py` · **Umístění:** `1–65` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje podmínku B14 bez trendu (`round(korekce + iob_adj, 1) ≤ 0`), modelovou situaci zadání (CGM 7,0 mmol/l, cíl 5,8 mmol/l, ISF 1 mmol/l/U, IOB 1,5 U, roste +0,5 U ⇒ dříve 0,2 U, po změně 0 U) a pojistku pro kladnou korekci (CGM 8,0 mmol/l ⇒ 1,2 U); „Dnes spadne“ je historické tvrzení. Uvádí, že `/suggest` (golden) se nemění. Konstanta `_TR` (ř. 27). Nemá `pytestmark`. Asynchronní testy nemají dekorátor; sběr spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-052a4b2684e4a815"></a>
#### `_db`

**ID:** `SYMBOL-052a4b2684e4a815` · **Umístění:** `30–36` · **Role:** pomocná definice

[`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se čtyřmi výsledky [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) podle komentářů: smíšený inzulin 0, profil [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) s ručním ISF 1,0 mmol/l/U a cílem 5,8 mmol/l, TDD z [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e)(40.0, 14) (40 U/den za 14 dní) a G10 0. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md). Použití: 2 z 2 případů modulu ([`test_iob_pokryje_korekci_trend_ji_neobnovi_2026_10_03`](#symbol-695b818b2d04b814), [`test_kladna_korekce_dal_s_trendem_2026_10_03`](#symbol-b9723d8aabede29d)).

<a id="symbol-749a199bae88094e"></a>
#### `_korekce`

**ID:** `SYMBOL-749a199bae88094e` · **Umístění:** `39–45` · **Role:** pomocná definice

Zavolá [`korekce_dose`](../backend/bolus-potvrzeni-korekce.md#symbol-0c0e4afaed85eece) pro uživatele 1 s CGM a IOB, trendem (výchozí `rising`) a rychlostí (výchozí 0,08 mmol/l/min), čerstvým CGM z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a) a bez nesynchronizovaného IOB. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md). Použití: 2 z 2 případů modulu ([`test_iob_pokryje_korekci_trend_ji_neobnovi_2026_10_03`](#symbol-695b818b2d04b814), [`test_kladna_korekce_dal_s_trendem_2026_10_03`](#symbol-b9723d8aabede29d)).

## Modul 8: `test_r4_osobni_max_druhe_davky_2026_10_03.py`

**Zdroj:** `backend/tests/test_r4_osobni_max_druhe_davky_2026_10_03.py`

Serverový modul R4 (OPR-2, NOC-B8-01, B8.4, 3. 10. 2026) hlídá osobní maximum druhé (pizza) dávky: podle docstringu je to největší skutečně podaná druhá dávka v surových U bez přepočtu na porci, porovnaná s přepočteným návrhem. Volá čistou funkci [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656). Docstring uvádí „Bez DB.“ Dávky jsou v U, porce v násobcích katalogové porce 1,0. Modul nemá asynchronní testy.

### Dohledatelné test cases

<a id="symbol-cc51f6f586a029b7"></a>
#### 1. Dvě porce nad dosavadním maximem

**ID:** `SYMBOL-cc51f6f586a029b7` · **Funkce:** `21–26` · **Původní název:** `test_dve_porce_nad_dosavadnim_maximem_2026_10_03`

**Příprava:** `_norm` s druhými dávkami 8,0, 10,0 a 9,0 U na 1,0 porce a násobkem porce 2,0.

**Požadovaný assert contract:** `avg_second_dose == 18.0` (18 U), `second_dose_usual_max == 10.0` (10 U), `second_dose_above_usual_max is True` a `second_dose_basis == "scaled_above_usual_max"`.

**Meze:** Komentář: dříve maximum 20,0 U. Synchronní případ bez fixture. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-e9a790ff26829b6c"></a>
#### 2. Stejná porce bez upozornění

**ID:** `SYMBOL-e9a790ff26829b6c` · **Funkce:** `29–34` · **Původní název:** `test_stejna_porce_bez_upozorneni_2026_10_03`

**Příprava:** Stejné dávky s násobkem porce 1,0.

**Požadovaný assert contract:** `avg_second_dose == 9.0` (9 U), maximum 10,0 U, `second_dose_above_usual_max is False` a `second_dose_basis == "scaled_to_portion"`.

**Meze:** Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-r4-osobni-max-druhe-davky-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r4_osobni_max_druhe_davky_2026_10_03.py` · **Umístění:** `1–34` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje modelovou situaci (druhé dávky 8, 10 a 9 U vždy na 1 porci, teď 2 porce ⇒ 18 U; dříve maximum přepočtené na porci × 2 = 20 U bez upozornění, po opravě `scaled_above_usual_max` s maximem 10 U, číslo 18 U beze změny) a pojistku pro stejnou porci; „Dnes spadne“ je historické tvrzení. Importuje jen `meal_protocol_service` jako `mps`. Nemá konstanty, `pytestmark` ani asynchronní testy.

<a id="symbol-c5013c8fc0ad5247"></a>
#### `_norm`

**ID:** `SYMBOL-c5013c8fc0ad5247` · **Umístění:** `15–18` · **Role:** pomocná definice

Zavolá [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656) s druhými dávkami, jejich porcemi, katalogovou porcí 1,0 a násobkem porce. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md). Použití: 2 z 2 případů modulu ([`test_dve_porce_nad_dosavadnim_maximem_2026_10_03`](#symbol-cc51f6f586a029b7), [`test_stejna_porce_bez_upozorneni_2026_10_03`](#symbol-e9a790ff26829b6c)).

## Dohledatelnost vnořených callbacků

Vnořený callback není samostatný test case. Má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádek | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-bfeeba5597328226"></a>`SYMBOL-bfeeba5597328226` · `382` | `test_vypocet_nabehu_nemeni_nastaveni_ani_iob_2026_10_02.lambda#1`, argument `vypis` pro `skript.prepocet` | [případ `test_vypocet_nabehu_nemeni_nastaveni_ani_iob_2026_10_02`](#symbol-20ff2c6559f0f9a8) | Spolkne výpis skriptu a vrátí `None`. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy a docstringy jako „ani o setinu“, „bit po bitu“ nebo „dnes spadne → po opravě projde“ popisují záměr nebo historii autora testu; každý případ výše uvádí, co aserce skutečně porovnávají. Kde test vyrábí data stejným modelem, který pak hledá (náběh z křivky IOB), nebo skládá očekávanou dávku z produkčních funkcí IOB, dokládá shodu dvou cest, ne číselnou ani klinickou správnost.

Přiřazení všech 155 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky a lokální helpery mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají.

Četba neobsahovala běh pytest testů, import aplikace do nástroje, databázi, HTTP klienta, fixture `conftest.py`, migrace 0099 a 0102, skript `prepocet_nabehu_inzulinu.py`, záznam `V2a-A1.md` ani golden modul `test_bolus_golden.py`. Produkční implementace, překlady a hodnoty importovaných konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
